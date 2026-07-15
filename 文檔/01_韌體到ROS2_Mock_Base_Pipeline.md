# 01｜韌體到 ROS 2：Mock Base Pipeline

> 文件角色：第一階段獨立學習文件  
> 目標角色：韌體 → ROS 2 系統整合工程師  
> 建議節奏：每週 6～8 小時，預計 4～6 週  
> 實作方式：simulation／mock-first；不依賴實體 MCU、UART、CAN、馬達或感測器

## 1. 這份文件要解決什麼問題

這份文件建立一條可觀測、可回放、可注入故障的最小 AMR／AGV 底盤資料鏈：

```text
ROS 2 cmd_vel
      ↓
差速車 inverse kinematics
      ↓
左右輪目標速度
      ↓
Mock MCU 的低階輪速控制與車體運動模型
      ↓
encoder position／velocity feedback
      ↓
ROS 2 JointState
      ↓
ROS 2 odometry
      ↓
odom → base_link
```

完成後，你不是只會「啟動一個 ROS 2 node」，而是能說明：

- `cmd_vel` 如何變成左右輪命令。
- MCU 應該負責什麼，ROS 2 應該負責什麼。
- wheel feedback 如何形成 odometry。
- 為什麼 timestamp、packet loss、delay、jitter 會影響結果。
- 為什麼整個系統只能有一個 `odom → base_link` TF authority。
- 這條資料鏈之後如何接到 TF2、Sensor Fusion、SLAM Toolbox 與 Nav2。

## 2. 明確範圍

### 本階段包含

- 差速車運動學與離散時間 odometry。
- Python／NumPy 運動模型與誤差注入。
- 簡單 MCU mock 與自訂 protocol 示例。
- 純 C++ protocol parser、CRC、sequence、timestamp 欄位。
- C++／`rclcpp` ROS 2 mock driver。
- `cmd_vel`、`JointState`、`Odometry`、TF 的資料映射。
- MCU timestamp 與 ROS receive time 的區分。
- delay、jitter、packet loss、packet reorder、CRC failure、command timeout。
- rosbag／RViz／ROS 2 CLI 觀測與驗證。

### 本階段不包含

- 實體 MCU、UART、CAN、Ethernet 或硬體 passthrough。
- 真實馬達、PWM、電流迴路與 encoder driver。
- `robot_localization`、SLAM Toolbox、Nav2 的完整啟動。
- 重寫完整 `ros2_control` 或完整底盤驅動框架。

這些不是不重要，而是要等底層資料鏈穩定後，分別放到後續文件。

## 3. 系統責任邊界

| 元件 | 本階段責任 | 不應負責 |
|---|---|---|
| Python motion model | 模擬輪子、車體、noise、delay 與時間 | ROS 2 runtime 介面 |
| Protocol library | encode、decode、CRC、sequence、格式驗證 | 運動學與 TF |
| Mock transport | 傳送、延遲、丟包、重排、損壞 | 計算 odometry |
| ROS 2 driver | 送出命令、解析 feedback、發布標準 message | 低階馬達控制 |
| Mock MCU | 模擬輪速控制、encoder feedback、watchdog | 發布 ROS 2 TF |
| ROS 2 odometry node | wheel feedback → odometry | 直接控制真實馬達 |

### 必須遵守的 ownership

```text
MCU mock：wheel target → wheel response → encoder feedback
ROS 2：   wheel feedback → odometry → odom → base_link
```

不要讓 MCU mock 與 ROS 2 同時發布 `odom → base_link`。這會讓後續 TF2、Sensor Fusion 與 SLAM 的責任邊界失去意義。

## 4. 第一個理論模型：差速車

### 4.1 由左右輪速度得到車體速度

假設：

- 左右輪半徑相同。
- 輪子純滾動，暫時忽略打滑。
- `wheel_track` 是左右輪接觸點間距。
- 左右輪線速度分別為 `v_l`、`v_r`。

```text
v = (v_r + v_l) / 2
ω = (v_r - v_l) / wheel_track
```

### 4.2 車體 pose 的離散更新

最簡單的 Euler integration：

```text
x[k+1]     = x[k] + v cos(θ[k]) Δt
y[k+1]     = y[k] + v sin(θ[k]) Δt
θ[k+1]     = θ[k] + ω Δt
```

實作時要觀察：

- `Δt` 使用固定值與 timestamp 計算值的差異。
- `θ` 是否需要 normalize 到 `[-π, π]`。
- 直行、原地旋轉、圓周運動是否符合預期。
- 左右輪速度不相等時，軌跡半徑是否合理。

### 4.3 必做誤差實驗

一次只加入一種誤差：

1. 左右輪半徑不一致。
2. `wheel_track` 設定錯誤。
3. encoder quantization。
4. wheel slip。
5. 固定延遲。
6. timestamp jitter。
7. 丟失一段 feedback。

每次實驗都要回答：

```text
誤差從哪裡進入？
它是 bias、noise、delay 還是 packet failure？
它會短期影響，還是累積成 drift？
後續哪一層可能修正它？
```

## 5. Mock protocol：先理解欄位，再處理 bytes

### 5.1 MCU → ROS 2：Wheel Feedback

這是教學用的邏輯格式，不是最終工業協定：

```text
WHEEL_FEEDBACK {
    version: 1,
    type: 0x10,
    sequence: 42,
    timestamp_us: 12345678,

    left_position_mrad: 125000,
    right_position_mrad: 126200,
    left_velocity_mrad_s: 3000,
    right_velocity_mrad_s: 3100,

    status: 0x0001,
    crc16: 0xABCD
}
```

欄位意義：

| 欄位 | 用途 |
|---|---|
| `version` | 協定格式演進與相容性 |
| `type` | 區分 wheel feedback、command、diagnostic |
| `sequence` | 偵測遺失、重複與重排 |
| `timestamp_us` | 保留 MCU 真正量測時間 |
| `position` | 計算輪子累積角度 |
| `velocity` | 觀察目前輪速與控制響應 |
| `status` | encoder、motor、watchdog、fault 狀態 |
| `crc16` | 偵測封包內容損壞 |

ROS 2 driver 轉換單位：

```text
mrad     ÷ 1000 → rad
mrad/s   ÷ 1000 → rad/s
```

### 5.2 ROS 2 → MCU：Velocity Command

```text
CMD_VEL {
    version: 1,
    type: 0x20,
    sequence: 108,
    timestamp_us: 22334455,

    linear_velocity_mm_s: 250,
    angular_velocity_mrad_s: 300,

    timeout_ms: 200,
    flags: 0x0000,
    crc16: 0x1234
}
```

若 Mock MCU 超過 `timeout_ms` 沒收到新命令，應停止模擬輪速或進入安全狀態。

### 5.3 Binary framing 概念

邏輯欄位確認後，再用 bytes 表示：

```text
[SOF][Version][Type][Length][Sequence][Timestamp][Payload][CRC]
```

第一輪不追求最省 bytes；先追求：

- 欄位可以驗證。
- parser 可以拒絕錯誤封包。
- 測試可以重現遺失、重排與損壞。
- 單位與 timestamp 不會被遺忘。

## 6. ROS 2 邊界的標準 message

自訂 protocol 只存在於 MCU transport 與 driver 之間；ROS 2 對外使用標準介面：

| 方向 | ROS 2 介面 | 語意 |
|---|---|---|
| ROS 2 → driver | `geometry_msgs/msg/Twist` 或相容的 velocity command interface | 車體期望速度 |
| driver → ROS 2 | `sensor_msgs/msg/JointState` | 左右輪角度與角速度 |
| odometry node → ROS 2 | `nav_msgs/msg/Odometry` | 車體 pose、twist、covariance |
| TF publisher → ROS 2 | `tf2`／`tf2_ros` | `odom → base_link` |
| driver／system → ROS 2 | `diagnostic_msgs` | 狀態與故障資訊 |

### 注意：Twist 與 TwistStamped

不同 ROS 2／Nav2 版本與 controller 配置可能對 velocity command 的 message 型態有差異。第一階段先把「車體速度命令的語意」與資料責任學清楚，實作時以目前安裝的 Jazzy 套件介面為準，必要時加 adapter，不把版本差異混進運動模型。

## 7. 時間模型

### 7.1 必須同時保存兩種時間

```text
MCU timestamp：
  monotonic microseconds since boot
  encoder／wheel feedback 真正量測時間

ROS receive time：
  driver 收到 packet 的時間
  用來觀察傳輸 delay 與 jitter
```

第一版先假設兩個 clock 已經可以對齊，再逐步加入：

- 固定 clock offset。
- clock drift。
- packet delay。
- delay jitter。
- ROS callback scheduling delay。
- feedback 遺失造成的時間間隔變大。

### 7.2 時間故障問題

不要只問「最後 pose 差多少」，還要問：

- odometry 使用哪個時間計算 `Δt`？
- 封包延遲是否被誤認為機器人晚一點才移動？
- jitter 是否讓速度估計變得不穩定？
- clock drift 是否造成長時間逐漸偏離？
- ROS receive time 能否取代 sensor measurement time？為什麼？

## 8. 建議的模組目錄

建議在 Ubuntu ROS 2 workspace 之外，先保留可獨立測試的學習專案：

```text
firmware_ros2_mock_base/
├── README.md
├── python/
│   ├── differential_drive.py
│   ├── motion_model.py
│   └── experiments/
├── protocol_cpp/
│   ├── include/
│   ├── src/
│   └── tests/
├── mock_transport_cpp/
├── ros2_ws/
│   └── src/
│       ├── mock_base_driver/
│       └── mock_base_bringup/
├── bags/
├── plots/
└── notes/
```

責任分離：

- Python 不依賴 ROS 2 也能跑運動模型。
- protocol parser 不依賴 ROS 2 也能做 unit test。
- mock transport 可以單獨注入 delay、loss、reorder、corruption。
- ROS 2 driver 只負責命令／feedback 與 ROS message 的轉換。

## 9. 學習週次

### Week 1：差速車與 odometry

理論：

- non-holonomic constraint
- differential drive kinematics
- discrete integration
- odometry drift

產出：

- Python／NumPy 差速車模型。
- 直行、旋轉、圓周運動圖。
- 至少三種誤差實驗。

驗收問題：

- 為什麼左右輪速度相同時是直行？
- 為什麼 wheel radius bias 會讓直線變成弧線？
- `cmd_vel` 與實際 wheel velocity 的差別是什麼？

### Week 2：Protocol 與資料品質

理論：

- framing
- versioning
- sequence
- CRC
- timeout
- measurement time 與 receive time

產出：

- Python logical packet。
- C++ encode／decode skeleton。
- CRC、sequence 與 malformed packet tests。

驗收問題：

- CRC 能解決什麼，不能解決什麼？
- sequence 與 timestamp 各自解決什麼問題？
- 為什麼 timeout 是安全策略，不只是通訊錯誤處理？

### Week 3：C++ Mock MCU 與 Transport

理論：

- producer／consumer
- buffer 與 backpressure
- packet delay／loss／reorder
- command authority

產出：

- Mock MCU 接收 wheel target。
- 模擬 wheel response 與 encoder feedback。
- 可配置的 delay、loss、reorder、corruption。

驗收問題：

- feedback 遺失時，系統應該保持最後速度、停止，還是標記 stale？
- command timeout 應由哪一層保護？
- 為什麼不能只在 ROS 2 端做安全停止假設？

### Week 4：ROS 2 Mock Driver

理論：

- node、topic、parameter、launch
- publisher／subscriber
- callback 與 executor
- ROS 2 standard message boundary

產出：

- C++／`rclcpp` mock driver。
- `cmd_vel` → wheel target。
- wheel feedback → `JointState`。
- 可從乾淨 shell build、launch、停止與重啟。

驗收問題：

- protocol parser 為什麼不應直接寫在 callback 裡？
- ROS 2 driver 發布的是 raw ticks 還是標準單位？為什麼？
- QoS、queue depth 與 feedback rate 會如何影響資料鏈？

### Week 5：Odometry、TF 與 rosbag

理論：

- wheel state → body velocity
- pose integration
- `nav_msgs/Odometry`
- `odom → base_link` ownership
- TF timestamp

產出：

- odometry node。
- TF tree 可在 RViz 與 CLI 檢查。
- rosbag 可錄製與回放同一條資料鏈。

驗收問題：

- 為什麼 odom 是連續但會 drift？
- 哪個元件發布 `odom → base_link`？
- 如果 TF 由兩個元件發布，會發生什麼問題？

### Week 6：故障注入與回歸驗證

至少注入：

- command timeout
- feedback packet loss
- packet reorder
- CRC failure
- stale timestamp
- clock offset／drift
- wheel radius bias
- wheel slip

產出：

```text
故障現象 → 初始假設 → 觀測證據 → 根因 → 修正策略 → 回歸測試
```

## 10. Quantitative Metrics

每次實驗都要保存輸入條件、版本、參數、故障注入設定與結果，不只保存畫面。

### 10.1 Protocol／transport

至少記錄：

- command rate 與 feedback rate。
- packet loss、duplicate、reorder、CRC failure 數量。
- command-to-feedback latency 的平均值、最大值與 jitter。
- stale feedback 數量與 command timeout stop latency。

### 10.2 Odometry／TF

在 mock ground truth 可取得的情況下比較：

- position error。
- yaw error。
- 每 10 m 或每 60 s 的 drift。
- 固定 wheel radius bias 對 trajectory 的影響。
- TF lookup failure 與 extrapolation error 次數。

### 10.3 Regression record

建議每個案例都輸出一份表格：

```text
case_id
model_version
protocol_version
wheel_radius
wheel_track
command_rate
feedback_rate
delay／jitter／loss settings
position_error
yaw_error
packet_loss_count
timeout_stop_latency
result
```

學習重點不是追求一開始數值完美，而是能說明：改變哪個因素，哪個 metric 變差，以及為什麼。

## 11. Definition of Done

完成本文件必須全部符合：

- [ ] 能用 Python 解釋並實作差速車運動模型。
- [ ] 能說明 wheel target、wheel feedback、odometry 的責任差異。
- [ ] 能使用 mock protocol 傳送 command 與 feedback。
- [ ] protocol parser 有 unit test，能拒絕 CRC、length、version、sequence 錯誤。
- [ ] mock transport 能注入 delay、jitter、loss、reorder、corruption。
- [ ] C++／`rclcpp` driver 能發布標準 ROS 2 message。
- [ ] ROS 2 能將 `cmd_vel` 轉成左右輪目標速度。
- [ ] ROS 2 能由 wheel feedback 計算 `/odom`。
- [ ] 只有一個元件發布 `odom → base_link`。
- [ ] 能用 RViz、`ros2 topic`、`ros2 node`、`ros2 topic hz` 觀測資料鏈。
- [ ] 能錄製並回放 rosbag。
- [ ] 能用「現象 → 證據 → 根因」格式說明至少五種故障。
- [ ] 能記錄 feedback rate、packet loss、latency、jitter 與 timeout stop latency。
- [ ] 能用 mock ground truth 計算 position error、yaw error 與 odometry drift。
- [ ] 能把每次故障實驗保存成可重跑的 regression record。
- [ ] 能說明這條資料鏈如何銜接下一階段的 TF2／URDF 與 Sensor Fusion。

## 12. 下一階段銜接

本階段完成後，下一份文件應處理：

```text
ROS 2 Core、TF2、URDF、時間與 robot_state_publisher
```

下一階段不應重新解釋所有 protocol 細節，而是使用本階段產生的：

- `JointState`
- `Odometry`
- `odom → base_link`
- mock sensor timestamp
- rosbag

再加入：

- `base_link → sensor frame`
- URDF／xacro
- `robot_state_publisher`
- TF lookup、buffer 與 extrapolation
- LiDAR／IMU mock frame

## 13. 官方參考

- [ROS 2 First Steps](https://docs.ros.org/en/jazzy/First-Steps.html)
- [ROS 2 Topics, Services and Actions](https://docs.ros.org/en/jazzy/How-To-Guides/Topics-Services-Actions.html)
- [Using URDF with robot_state_publisher](https://docs.ros.org/en/jazzy/Tutorials/Intermediate/URDF/Using-URDF-with-Robot-State-Publisher.html)
- [REP-103：Units and Coordinate Conventions](https://ros.org/reps/rep-0103.html)
- [REP-105：Coordinate Frames for Mobile Platforms](https://ros.org/reps/rep-0105.html)
- [ROS 2 Quality of Service](https://docs.ros.org/en/rolling/Concepts/About-Quality-of-Service-Settings.html)
