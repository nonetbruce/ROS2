# MCU Firmware 工程師轉向 ROS 2：完整學習 Roadmap

> 適用對象：具備 MCU Firmware、C/C++、RTOS、UART／CAN／SPI／I2C、Sensor 或 Motor Control 經驗，但尚未系統學習 Linux Application、ROS 2 與機器人軟體架構的工程師。

| 文件資訊 | 內容 |
|---|---|
| 建立日期 | 2026-07-14 |
| 建議主線 | Ubuntu 24.04 + ROS 2 Jazzy + Gazebo Harmonic |
| 主要語言 | C++ 為主、Python 為輔 |
| 核心課程 | 16 週，每週 7～10 小時 |
| 延伸課程 | 8 週，共 24 週 |
| 最終成果 | ROS 2 雙輪底盤：模擬、MCU 實機、Odometry、TF、RViz、ros2_control、Diagnostics |

---

## 1. Roadmap 的最終目標

本 Roadmap 不是以「看完 ROS 2 教學」為完成標準，而是以能獨立完成一套可測試、可除錯、可展示的機器人底層系統為目標。

完成 16 週核心主線後，應能：

- 在 Ubuntu 上建立、編譯、執行與除錯 ROS 2 C++ Package。
- 正確使用 Node、Topic、Service、Action、Parameter、Launch 與 Custom Interface。
- 理解 QoS、Executor、Callback Group、Lifecycle 與 ROS 2 通訊行為。
- 使用 TF2、URDF、Xacro、RViz 與 Gazebo 建立雙輪差速機器人。
- 撰寫 Linux UART／CAN Driver Node，與 MCU Firmware 交換命令及遙測資料。
- 將 `/cmd_vel` 轉為左右輪目標速度，接收 Encoder，計算並發布 `/odom`。
- 實作 CRC、Sequence、Timeout、Watchdog、Reconnect 與 Fault Reporting。
- 使用 `ros2_control` 將模擬硬體和真實 MCU 放在相同上層介面下。
- 建立基本單元測試、整合測試、rosbag 測試與可重現的啟動流程。

完成第 17～24 週延伸後，可依職涯方向進入：

- AMR／AGV：SLAM Toolbox、Nav2、Sensor Fusion。
- 機械手臂：MoveIt 2、Trajectory、Kinematics。
- Embedded Robotics：micro-ROS、時間同步、低延遲與資源分析。
- Hardware Integration：LiDAR、Camera、IMU、CAN、EtherCAT、Diagnostics。

---

## 2. 你已有的能力與需要補足的能力

### 2.1 MCU Firmware 經驗可以直接轉移的部分

| MCU Firmware 能力 | ROS 2 對應能力 |
|---|---|
| State Machine | Node 狀態、Lifecycle、任務流程 |
| ISR／Timer／RTOS Task | Timer Callback、Executor、Callback Group |
| UART／CAN Protocol | ROS 2 Hardware Driver、Serial／CAN Bridge |
| Sensor Driver | Sensor Node、`sensor_msgs`、Diagnostics |
| PWM／Motor／Encoder | `ros2_control` Hardware Interface、Odometry |
| Watchdog／Protection | Command Timeout、Heartbeat、Fault State |
| Packet／CRC／Sequence | Transport Layer、資料完整性與重連 |
| Timing Awareness | QoS、Latency、Timestamp、Clock Domain |
| Hardware Debug | Linux Device、udev、`dmesg`、SocketCAN |
| 量產與穩定性思維 | Bringup、Logging、Recovery、Regression Test |

### 2.2 主要能力缺口

依優先順序補足：

1. Linux 使用、Process、Permission、Device 與 Network。
2. Modern C++、RAII、Smart Pointer、STL、Thread 與 Error Handling。
3. CMake、`ament_cmake`、`colcon`、`package.xml`、`rosdep`。
4. ROS 2 通訊模型、CLI、rclcpp 與 Launch。
5. TF、URDF、Odometry 與機器人座標系。
6. Gazebo、RViz 與模擬／實機抽象化。
7. `ros2_control`、Diagnostics、Testing、Profiling。
8. Nav2、SLAM、MoveIt 2 或 micro-ROS 等專業分支。

---

## 3. 版本與開發環境決策

### 3.1 2026 年建議版本

| 路線 | 作業系統 | ROS 2 | Gazebo | 適合情境 |
|---|---|---|---|---|
| 主線，建議初學者 | Ubuntu 24.04 LTS | Jazzy Jalisco LTS | Harmonic LTS | 教材、套件與硬體整合成熟，適合完整執行本 Roadmap |
| 新版 LTS 路線 | Ubuntu 26.04 LTS | Lyrical Luth LTS | Jetty LTS | 新專案且所需套件都已確認支援 |
| 舊專案維護 | Ubuntu 22.04 LTS | Humble Hawksbill LTS | Fortress LTS | 公司既有 Humble 系統；不建議新手為了舊教材選它 |
| 開發前沿 | 依當期 REP-2000 | Rolling Ridley | 依當期配對 | ROS 2 核心開發者；不適合作為第一套環境 |

本文件以 **Ubuntu 24.04 + ROS 2 Jazzy + Gazebo Harmonic** 為所有指令、套件名稱和成果驗收的基準。不要在同一個 Shell 或 Workspace 中混用兩個 ROS 2 Distribution。

選擇 Jazzy 的原因：

- Jazzy 是仍受支援的 LTS，官方 binary 對應 Ubuntu 24.04 amd64／arm64。
- Gazebo 官方推薦 Jazzy 搭配 Harmonic。
- `ros2_control`、Nav2、Gazebo 與周邊教材較成熟。
- Lyrical 是 2026 年 5 月發布的最新 LTS，支援到 2031 年 5 月，但需搭配 Ubuntu 26.04；可在完成主線後再評估遷移。

### 3.2 主機選擇

| 環境 | ROS 2 Core | RViz／Gazebo | USB／UART | CAN | 建議用途 |
|---|---:|---:|---:|---:|---|
| 實體 Ubuntu PC | 最佳 | 最佳 | 最佳 | 最佳 | 最終實機整合首選 |
| Windows + Ubuntu 雙系統 | 最佳 | 最佳 | 最佳 | 最佳 | 已有 Windows PC，且可切換作業系統 |
| Ubuntu VM | 良好 | 良好 | 視 USB Passthrough | 較麻煩 | 前 10 週與初步 UART 測試 |
| WSL2 | 良好 | 可用但有額外層 | 需 USB/IP 設定 | 較麻煩 | ROS Core、C++、Build；不作為最終硬體環境 |
| macOS + Ubuntu VM | 良好 | 良好 | 視 Passthrough | 較麻煩 | Mac 使用者的入門選擇 |
| Ubuntu VPS | 良好 | 適合 Headless | 無本地硬體 | 無本地硬體 | SSH、Build、Test、CI；不能取代本機實機環境 |

最低建議規格：

- CPU：4 Core。
- RAM：8 GB，Gazebo／Nav2 建議 16 GB。
- Disk：至少 80 GB 可用空間。
- GPU：基本 3D 加速；若 VM 圖形效能不足，先做 Headless Simulation。
- 實機階段：USB-UART；若走 CAN，再準備 USB-to-CAN 或原生 CAN 介面。

### 3.3 第一週前固定環境

```text
Ubuntu 24.04 LTS
ROS_DISTRO=jazzy
ROS 2 Desktop
Gazebo Harmonic
Git
VS Code + C/C++ + ROS extensions
GCC / GDB / CMake
colcon / rosdep / vcstool
clang-format / clang-tidy
```

規則：

- 優先安裝 binary package，不從 ROS 2 Source 開始編譯。
- 專案固定 ROS Distribution，README 清楚記錄版本。
- 不要同時把 Conda、其他 ROS Distribution 和多個 Workspace 全部寫進 `.bashrc`。
- 先學會手動 `source`，理解 Overlay Workspace 後再自動化。

---

## 4. 學習節奏與完成標準

### 4.1 標準節奏

```text
平日 4 天 × 45～60 分鐘：觀念、小練習、除錯
週末 1 天 × 3～5 小時：整合、測試、文件
每週合計：7～10 小時
```

時間不足時：

- 每週 4～5 小時：將 16 週主線延長為 24～28 週。
- 每週 10～14 小時：可維持 16 週並加入更多測試。
- 不要刪除實作與驗收，只延長時程。

### 4.2 每週學習比例

| 類型 | 比例 | 說明 |
|---|---:|---|
| 官方文件與觀念 | 20% | 先理解資料流與設計目的 |
| 跟做範例 | 25% | 快速建立正確操作感 |
| 獨立實作 | 40% | 關掉教學，自己重建 |
| 測試、除錯與筆記 | 15% | 留下可重現的證據 |

### 4.3 每週 Definition of Done

每週只有在下列條件都成立時才算完成：

- [ ] 程式能從乾淨 Terminal 重新 Build。
- [ ] 能用一組明確指令啟動。
- [ ] 至少有一項自動或手動驗收紀錄。
- [ ] 能解釋資料從哪裡來、到哪裡去、何時可能丟失。
- [ ] README 已記錄 Build、Run、Test、Known Issues。
- [ ] Git 有一個可回復的 Commit 或 Tag。

---

## 5. 24 週總覽

前 16 週為核心主線；第 17～24 週為進階與職涯分流。

| 週次 | 主題 | 當週主要產出 | 關鍵驗收 |
|---:|---|---|---|
| 0 | 能力盤點與環境 | Ubuntu／ROS 2／Git 工作環境 | Turtlesim、Build、GDB 都可運作 |
| 1 | Linux 基礎 | Linux 操作與裝置筆記 | 能找 Process、Log、Serial Device |
| 2 | Modern C++ | C++ Packet Parser Library | RAII、STL、單元測試通過 |
| 3 | Linux I/O 與 CMake | 非阻塞 Serial Reader | 可處理斷線、Partial Read、CRC Error |
| 4 | ROS 2 CLI 與 Graph | CLI 實驗紀錄 | 能觀察 Node、Topic、Service、Action |
| 5 | rclcpp Pub/Sub | Sensor Publisher／Subscriber | 可改頻率、看 Rate、測 QoS |
| 6 | Service／Action／Parameter | Device Manager Node | 支援命令、長任務、參數與取消 |
| 7 | Package／Launch／Interface | 多 Package Workspace | 一個 Launch 啟動，Custom msg 可用 |
| 8 | QoS／Executor／Lifecycle | Robust Sensor Node | 模擬慢 Callback、斷線與恢復 |
| 9 | TF2／URDF／Xacro | 雙輪機器人模型 | RViz 無 TF Error，Joint 正常顯示 |
| 10 | Odometry | Differential Drive Odometry | 直走、旋轉、圓弧測試合理 |
| 11 | Gazebo Harmonic | 模擬雙輪車 | `/cmd_vel`、`/odom`、`/scan` 可閉環 |
| 12 | ROS 2 ↔ MCU Protocol | Protocol Spec v1 | CRC、Sequence、Version、Timeout 定義完成 |
| 13 | Sensor Bridge | UART／CAN Sensor Node | 斷線重連、錯包統計、rosbag 可錄 |
| 14 | Motor Driver | `/cmd_vel` 到 MCU | Command Timeout、Watchdog、E-stop 通過 |
| 15 | Diagnostics 與測試 | Fault Injection Test | 可觀測 CRC、Timeout、Reconnect、Fault |
| 16 | ros2_control 與核心專題 | 模擬／實機可替換底盤 | 同一上層命令控制兩種 Hardware |
| 17 | rosbag／Logging／Tracing | 可重播的 Bug Case | 能重現並定位至少一個時序問題 |
| 18 | CI／Code Quality | 自動 Build + Test | 新 Commit 自動執行 Build、Lint、Test |
| 19 | Sensor Fusion | IMU + Wheel Odometry | `robot_localization` 輸出穩定 |
| 20 | SLAM | 模擬地圖 | 地圖可儲存並重新載入 |
| 21 | Nav2 | 模擬自主導航 | 可送 Goal、避障、取消並恢復 |
| 22 | 實機整合或進階模擬 | 實機 Bringup | 冷開機到可控制流程可重現 |
| 23 | micro-ROS 評估或專業分支 | PoC／技術決策紀錄 | 能以數據比較自訂協定與 micro-ROS |
| 24 | 作品集與技術面試 | Demo、架構圖、README | 10 分鐘可完整展示與說明設計取捨 |

---

## 6. Phase 0：能力盤點與環境（第 0 週）

### 6.1 盤點題目

能回答或實作即打勾；未打勾項目放入前 3 週補強。

#### Linux

- [ ] 知道 Process、Thread、File Descriptor 的差異。
- [ ] 能使用 `ps`、`top`、`kill`、`journalctl`、`dmesg`。
- [ ] 知道 Linux Permission、Group 與 udev 的用途。
- [ ] 能找出 `/dev/ttyUSB0` 或 `/dev/ttyACM0` 由哪個裝置建立。
- [ ] 能用 SSH 與 VS Code Remote SSH。

#### C++

- [ ] 能解釋 Stack、Heap、RAII 與物件生命週期。
- [ ] 能正確選用 `unique_ptr`、`shared_ptr` 和 Reference。
- [ ] 熟悉 `std::vector`、`std::string`、`std::optional`、`std::chrono`。
- [ ] 能使用 Thread、Mutex、Condition Variable。
- [ ] 能用 CMake 建立 Library、Executable 與 Test。

#### 機器人與控制

- [ ] 理解 Encoder Tick、Wheel Radius、Gear Ratio。
- [ ] 理解 Position、Velocity、Acceleration、PID。
- [ ] 知道座標系與 Rotation 表示容易出錯。
- [ ] 能設計 MCU Communication Watchdog 與安全停機。

### 6.2 環境驗收

```bash
printenv ROS_DISTRO
ros2 doctor --report
ros2 run turtlesim turtlesim_node
ros2 run turtlesim turtle_teleop_key
ros2 node list
ros2 topic echo /turtle1/pose
```

完成標準：

- `ROS_DISTRO` 顯示 `jazzy`。
- Turtlesim 能接受鍵盤控制。
- 能用 CLI 找到 Node、Topic、Message Type 與 Publish Rate。
- 建立一個空白 Workspace 並成功 `colcon build`。

---

## 7. Phase 1：Linux、Modern C++ 與 I/O（第 1～3 週）

### 第 1 週：Linux Application 基礎

必學：

- Shell、Environment Variable、PATH、Pipe、Redirect。
- Process、Thread、Signal、Permission、Group。
- `/dev`、sysfs、udev、`dmesg`、`journalctl`。
- TCP／UDP 基礎與 `ip`、`ss`、`ping`。
- Git：Branch、Commit、Diff、Tag、`.gitignore`。

練習：

1. 找出 USB-UART 插入前後 `dmesg` 的差異。
2. 使用 `stty` 查看 Serial 設定。
3. 建立固定名稱的 udev Rule，例如 `/dev/robot_mcu`。
4. 撰寫一個 Shell Script 收集版本、Device、Network 與 Process 狀態。

驗收：拔掉再插回 USB-UART 後，程式仍能以穩定裝置名稱找到 MCU。

### 第 2 週：Modern C++

必學：

- Class、Constructor／Destructor、Inheritance、Virtual Function。
- RAII、Rule of Zero／Five、Move Semantics 基礎。
- `const` correctness、Reference、Enum Class。
- STL Container、Algorithm、Lambda。
- `optional`、`variant`、`chrono`、Smart Pointer。
- Exception 與 Error Code 的設計界線。
- GoogleTest 或同等 C++ 單元測試框架。

實作：`packet_codec` Library。

```text
packet_codec/
├── include/packet_codec/
│   ├── encoder.hpp
│   ├── decoder.hpp
│   └── crc.hpp
├── src/
└── test/
```

測試案例：

- 正常 Packet Encode／Decode。
- Zero-length Payload。
- 最大 Payload。
- Header 錯誤、Length 錯誤、CRC 錯誤。
- Byte-by-byte 輸入與多 Packet 連續輸入。
- Noise 後重新同步。

### 第 3 週：Linux Serial／CAN 與 CMake

必學：

- File Descriptor、Blocking／Non-blocking I/O。
- `termios`、Partial Read／Write、Buffering。
- Thread、Mutex、Condition Variable、Atomic。
- Timeout、Reconnect、Shutdown 與 Signal Handling。
- CMake Target、Include、Link、Install、CTest。
- SocketCAN：`ip link`、`candump`、`cansend`。

實作：`serial_reader`。

要求：

- Serial Port 與 Baud Rate 可由 CLI 指定。
- Parser 與 I/O 分離。
- 能處理 Partial Packet、Noise、CRC Error。
- 拔除 Serial 後不 Crash，重新插入可恢復。
- 正常收到 SIGINT 時能結束 Thread 並關閉 FD。
- 有 Fake Transport，沒有 MCU 也能跑測試。

Phase 1 Gate：若 Serial Library 仍會隨機卡死、Memory Ownership 不清楚或無法測試，不要急著包成 ROS 2 Node。

---

## 8. Phase 2：ROS 2 核心（第 4～8 週）

### 第 4 週：ROS Graph 與 CLI

學習：

- Node、Topic、Service、Action、Parameter。
- ROS Graph、Name、Namespace、Remap。
- Message Type、Interface Definition。
- `ros2 node`、`topic`、`service`、`action`、`param`、`interface`。
- `rqt_graph`、`rqt_console`、`ros2 doctor`。

練習：只用 CLI 操作 Turtlesim，完成 Spawn、控制、觀察 Pose、錄製 rosbag 與重播。

### 第 5 週：rclcpp Publisher／Subscriber

實作：

```text
fake_sensor_node
  ├── Pub: /sensor/raw
  ├── Pub: /sensor/status
  ├── Parameter: publish_rate
  └── Parameter: noise_level

sensor_filter_node
  ├── Sub: /sensor/raw
  └── Pub: /sensor/filtered
```

必須理解：

- Node Constructor、Timer、Callback。
- Publisher／Subscription 的生命週期。
- `rclcpp::spin()` 與 Executor。
- ROS Time 與 Steady Clock 的使用情境。
- Header Timestamp 和資料產生時間，不只是發布時間。

驗收：在 10、50、100 Hz 下測量 `ros2 topic hz`，並說明實際頻率誤差。

### 第 6 週：Service、Action、Parameter

實作 `device_manager_node`：

- Service：Enable、Disable、Reset、Get Firmware Version。
- Action：Calibration，支援 Goal、Feedback、Result、Cancel。
- Parameter：Port、Baud、Publish Rate、Frame ID、Timeout。
- Parameter Callback：拒絕非法 Baud Rate、負值 Timeout。

判斷原則：

| 機制 | 適用內容 | 不適合內容 |
|---|---|---|
| Topic | 連續資料流、狀態、命令 | 需要明確回應的設定動作 |
| Service | 短時間 Request／Response | 長時間或需要進度、取消的任務 |
| Action | 長任務、Feedback、Cancel | 高頻 Telemetry |
| Parameter | 啟動或執行設定 | 安全關鍵即時命令 |

### 第 7 週：Workspace、Package、Launch、Custom Interface

建立標準 Workspace：

```text
robot_ws/
└── src/
    ├── robot_interfaces/   # msg / srv / action
    ├── robot_transport/    # 純 C++ UART / CAN Library
    ├── sensor_bridge/      # ROS 2 Driver Node
    ├── base_driver/        # 底盤 Driver
    ├── robot_description/  # URDF / Xacro / RViz
    └── robot_bringup/      # Launch / YAML
```

必學：

- `package.xml` dependency。
- `ament_cmake` 與 `ament_python` 的角色。
- `colcon build --symlink-install`。
- Underlay／Overlay 與 `source install/setup.bash`。
- Python Launch、YAML Parameter、Remap、Namespace。
- Custom `msg`、`srv`、`action`。

驗收：新 Terminal 只需 Source ROS 和 Workspace，一條 Launch 指令即可啟動全部 Node。

### 第 8 週：QoS、Executor、Callback Group、Lifecycle

QoS 必學：

- Reliability：Reliable／Best Effort。
- Durability：Volatile／Transient Local。
- History 與 Depth。
- Deadline、Lifespan、Liveliness 的用途。

Executor 必學：

- SingleThreadedExecutor、MultiThreadedExecutor。
- Mutually Exclusive、Reentrant Callback Group。
- Callback 中阻塞造成的連鎖影響。
- Shared State、Lock Contention、Deadlock。

Lifecycle 必學：

- Unconfigured、Inactive、Active、Finalized。
- Hardware 未就緒時不發布有效資料。
- Configure／Activate 失敗的恢復策略。

故障實驗：

1. 在 Callback 中故意阻塞 2 秒，觀察其他 Timer。
2. Publisher 與 Subscriber 使用不相容 QoS，找出無資料原因。
3. 模擬 Serial 初始化失敗，Lifecycle Node 不得進入 Active。
4. 模擬執行中斷線，Node 發布 Diagnostic 並嘗試恢復。

Phase 2 Gate：能從 `ros2 topic info --verbose`、Graph、Log 與 QoS 設定判斷「Node 存在但收不到資料」的原因。

---

## 9. Phase 3：機器人基礎與模擬（第 9～11 週）

### 第 9 週：TF2、URDF、Xacro

必學：

- Link、Joint、Origin、Axis、Inertial、Collision、Visual。
- Fixed／Continuous／Revolute Joint。
- Static TF、Dynamic TF、TF Tree。
- `map`、`odom`、`base_footprint`、`base_link`、Sensor Frame。
- RPY、Quaternion 與右手座標系。
- Xacro Parameter、Macro 與檔案拆分。

目標 TF Tree：

```text
map
└── odom
    └── base_footprint
        └── base_link
            ├── left_wheel_link
            ├── right_wheel_link
            ├── imu_link
            └── laser_link
```

驗收：

- RViz 顯示完整模型。
- TF Tree 連通，沒有重複 Publisher 或斷裂 Frame。
- 調整 Wheel Radius、Wheel Separation 只需改 Xacro／YAML。

### 第 10 週：Differential Drive 與 Odometry

必學：

- Encoder Tick → Wheel Angle／Velocity。
- 左右輪速度 → Linear／Angular Velocity。
- Pose Integration：`x`、`y`、`yaw`。
- `nav_msgs/Odometry`、`sensor_msgs/JointState`。
- `odom` → `base_link` TF 的責任歸屬。
- Covariance 的意義，不使用全零假裝完全確定。

測試向量：

| 輸入 | 預期 |
|---|---|
| 左右輪同速正轉 | 直線前進，Yaw 近似不變 |
| 左右輪同速反轉 | 直線後退 |
| 左正右負且等速 | 原地旋轉 |
| 左右輪不同正速度 | 圓弧 |
| Encoder 不更新 | 速度歸零或進入 Timeout 狀態 |

### 第 11 週：Gazebo Harmonic 與 RViz

學習：

- Gazebo World、SDF、Spawn Model。
- ROS 2 Launch Gazebo。
- `ros_gz_bridge`。
- Simulated LiDAR、IMU、Joint State、Odometry。
- Headless Server 與 GUI 分離。
- Simulation Time 與 `use_sim_time`。

驗收資料流：

```text
teleop_twist_keyboard
  → /cmd_vel
  → simulated base
  → /odom + /joint_states + /scan
  → robot_state_publisher + TF
  → RViz
```

Phase 3 Gate：可讓模擬車完成直走、原地轉、繞圈；RViz 的 LaserScan 與 Robot Model 對齊，停止後 Odometry 不持續漂移。

---

## 10. Phase 4：ROS 2 與 MCU 實機整合（第 12～15 週）

### 10.1 建議責任分工

| Linux／ROS 2 | MCU Firmware |
|---|---|
| ROS Graph、Topic、Service、Action | Motor PWM、Encoder Capture |
| `cmd_vel` Kinematics | Current／Temperature Protection |
| UART／CAN Transport | 硬體 Watchdog |
| Unit Conversion、Timestamp | Control Loop、PID |
| Odometry、TF、Diagnostics | Emergency Stop、Safe Output |
| Reconnect、System Bringup | 通訊 Timeout、Fault Latch |
| Logging、rosbag、UI | 上電初始化與底層狀態機 |

原則：安全關鍵與硬即時控制不得依賴 Linux Node 或 DDS 正常運作。即使 Linux Process Crash、USB 斷線或 ROS Graph 消失，MCU 也必須自行進入安全狀態。

### 第 12 週：Protocol Spec v1

先寫規格，再寫 Driver。

建議 Frame：

```text
SOF
Protocol Version
Message Type
Flags
Sequence Number
Payload Length
MCU Tick / Timestamp
Payload
CRC
```

Linux → MCU：

- `SET_WHEEL_VELOCITY`
- `ENABLE_MOTOR`
- `DISABLE_MOTOR`
- `RESET_ENCODER`
- `GET_VERSION`
- `GET_CAPABILITY`
- `HEARTBEAT`
- `CLEAR_FAULT`，需明確定義可清除條件。

MCU → Linux：

- `ENCODER_STATE`
- `MOTOR_STATE`
- `POWER_STATE`
- `FAULT_STATE`
- `FW_VERSION`
- `HEARTBEAT_ACK`
- `BOOT_REASON`

規格必須定義：

- Endianness、整數寬度、Signedness、Scaling、Unit。
- 最大 Payload、最大 Frame Rate、Buffer Limit。
- CRC Polynomial 與涵蓋範圍。
- Sequence Wrap-around、Duplicate、Out-of-order 行為。
- 未知 Message、未知 Version、錯誤 Length 的處理。
- MCU Reset、Linux Reconnect、Protocol Version 不符的流程。
- Command Timeout 與 Heartbeat Timeout。
- Tick Wrap-around 與 Host／MCU Timestamp 對應方式。

### 第 13 週：Sensor Bridge

ROS 2 Node：

```text
sensor_bridge
├── Pub: /imu/data 或 /sensor/raw
├── Pub: /diagnostics
├── Service: /get_firmware_version
├── Parameter: port / baud / frame_id / timeout
└── Metrics: rx / crc_error / seq_drop / reconnect
```

驗收：

- 連續運行 30 分鐘無 Crash、無 Memory 持續上升。
- 拔線後 1 秒內回報 Stale／Error。
- 插回後自動重連，不必重啟 Node。
- 注入 CRC Error 不發布錯誤 Sensor Message。
- rosbag 可錄製並重播標準 Topic。

### 第 14 週：Motor Driver 與安全機制

ROS 2 Node：

```text
/cmd_vel
  → command validation
  → differential kinematics
  → wheel velocity command
  → UART / CAN
  → MCU

MCU encoder
  → transport
  → wheel state
  → /joint_states + /odom
```

必做保護：

- ROS Command Timeout。
- MCU Communication Watchdog。
- Maximum Linear／Angular／Wheel Velocity Clamp。
- Acceleration 或 Slew Rate Limit。
- NaN／Inf／非法 Command 拒絕。
- E-stop 狀態不得被一般 Enable Command 清除。
- Process Crash 或 Cable Disconnect 時 MCU 自動停止。
- Restart 後不得使用舊 Command 自動動作。

### 第 15 週：Diagnostics、rosbag 與 Fault Injection

至少監控：

- Connection State。
- Firmware／Protocol Version。
- RX／TX Rate。
- Last Valid Packet Age。
- CRC Error、Length Error、Sequence Drop。
- Command Age、Watchdog State。
- MCU Fault Bit、Voltage、Current、Temperature。
- Reconnect Count、MCU Reset Count。

Fault Injection Matrix：

| 故障 | 預期系統反應 |
|---|---|
| 拔掉 USB／CAN | MCU 安全停止；ROS 回報斷線並重連 |
| Kill Driver Process | MCU Watchdog 停止馬達 |
| 停止 `/cmd_vel` | Command Timeout 停止 |
| CRC 錯誤 | 丟棄 Frame、統計加一、不更新有效狀態 |
| Sequence 跳號 | 統計 Drop；按設計決定是否接受新 Frame |
| MCU Reset | Driver 偵測 Boot／Version，重新同步狀態 |
| Linux 重啟 | MCU 不沿用舊命令；Bringup 後明確 Enable |
| 過流／過溫 | MCU Latch Fault；ROS 顯示具體 Fault |

Phase 4 Gate：即使 Linux、ROS Node、線材或 MCU 任一側異常，馬達都不會維持未受控動作；且故障原因可從 Log 或 Diagnostics 判讀。

---

## 11. Phase 5：ros2_control 與核心專題（第 16 週）

### 11.1 必學架構

```text
ROS Application / Nav2 / Teleop
            ↓
Controller Manager
            ↓
diff_drive_controller
            ↓
Command / State Interfaces
            ↓
Hardware Component Plugin
        ┌───┴────────┐
        ↓            ↓
Gazebo Hardware   MCU Hardware
```

必學：

- Controller Manager、Resource Manager。
- System／Sensor／Actuator Hardware Component。
- Command Interface、State Interface。
- Hardware Lifecycle。
- `pluginlib`。
- `joint_state_broadcaster`。
- `diff_drive_controller`。
- `gz_ros2_control`。

### 11.2 核心專題驗收

專題名稱：**ROS 2 Differential Drive Base with MCU**。

必備成果：

- [ ] `robot_transport` 是不依賴 ROS 的純 C++ Library。
- [ ] `robot_description` 有 URDF／Xacro、Collision、Inertial、Sensor Frame。
- [ ] Gazebo 模擬可接受相同控制介面。
- [ ] MCU Hardware Plugin 可讀 Encoder、寫 Wheel Velocity。
- [ ] `diff_drive_controller` 與 `joint_state_broadcaster` 可啟動。
- [ ] 模擬與實機透過 Launch Argument 切換，不改上層 Application。
- [ ] Command Timeout、MCU Watchdog、Fault Reporting 都已測試。
- [ ] RViz 顯示 Robot、TF、Odometry、Laser／IMU（若有）。
- [ ] 有 Unit Test、Integration Test、Fault Injection Record。
- [ ] 有架構圖、Protocol Spec、Build／Run／Test README。

一鍵啟動目標：

```bash
# 模擬
ros2 launch robot_bringup robot.launch.py hardware:=sim

# 實機
ros2 launch robot_bringup robot.launch.py hardware:=mcu port:=/dev/robot_mcu
```

---

## 12. Phase 6：工程化與職涯分流（第 17～24 週）

### 第 17 週：可觀測性與效能

- rosbag Record／Play／Filter。
- Structured Logging、Log Level、Throttle Log。
- GDB、Core Dump、Backtrace。
- CPU／Memory／Thread／Latency 觀察。
- ROS 2 Tracing 或同類工具入門。

產出：保存一個可重播的 Bug Case，從現象、資料、假設、定位到修正完整記錄。

### 第 18 週：測試與 CI

- C++ Unit Test：Parser、Kinematics、Odometry、Timeout。
- ROS Integration Test：Node、Topic、Service、Lifecycle。
- Fake Transport／MCU Simulator。
- `clang-format`、`clang-tidy`、Compiler Warning。
- CI：Build、Test、Lint。

最低 Quality Gate：

```text
Compiler warning = 0
Unit test pass = 100%
Protocol parser critical paths covered
Launch smoke test pass
README build steps verified
```

### 第 19～21 週：AMR／AGV 主線

第 19 週：

- IMU、Wheel Odometry。
- `robot_localization` 與 EKF 基礎。
- Frame、Timestamp、Covariance 一致性。

第 20 週：

- SLAM Toolbox。
- Occupancy Grid、Map Save／Load。
- LiDAR Frame、Scan Quality、Loop Closure 基礎。

第 21 週：

- Nav2：Planner、Controller、Costmap、Behavior Tree。
- Navigate to Pose Action。
- Goal Cancel、Recovery、Obstacle Avoidance。

驗收：Gazebo 中建立地圖、儲存地圖、重啟 Localization、送出導航 Goal，並完成取消與障礙恢復。

### 第 22 週：實機 Bringup

- 上電順序與啟動依賴。
- udev、Permission、Network、Device Discovery。
- Lifecycle Bringup 與錯誤恢復。
- Sensor Calibration 與參數保存。
- 冷開機、重啟、拔插、低電壓等情境。

驗收：由關機狀態開始，依 README 在 10 分鐘內讓新使用者啟動系統並完成基本控制。

### 第 23 週：micro-ROS 評估

micro-ROS 不是必然取代自訂 UART／CAN Protocol。先完成兩種方案的技術比較：

| 評估項目 | 自訂 Protocol | micro-ROS |
|---|---|---|
| Flash／RAM | 可極小化 | 需實測 Client、Message、Transport 成本 |
| ROS 整合 | 需 Linux Bridge | MCU 可呈現 ROS Entity |
| Toolchain | 可沿用既有 MCU Flow | 需維護 micro-ROS／RTOS 整合 |
| Transport | 自行設計 UART／CAN | 常見為 Serial／UDP；其他需確認支援 |
| 即時性 | 完全由產品設計 | 仍不可把安全關鍵硬即時依賴 ROS Graph |
| 除錯 | 自訂工具 | 可用部分 ROS 2 工具 |
| 版本與長期維護 | 團隊自行維護 | 需跟隨 ROS／micro-ROS 相容性 |

PoC 最少測量：

- Flash、Static RAM、Heap。
- Boot Time。
- Publish／Subscribe Latency 與 Jitter。
- 10、100、500 Hz 下 CPU Load。
- Agent 斷線與重連時間。
- Transport Error 下的安全行為。

Decision Rule：

- 僅少量 Command／Telemetry、既有 Protocol 穩定、認證與可控性優先：保留自訂 Bridge 通常較合理。
- MCU 需要多個 ROS Entity、標準 Message、跨平台重用，且資源與工具鏈可接受：再導入 micro-ROS。

### 第 24 週：作品集與技術面試

作品集應包含：

- 2～4 分鐘 Demo Video。
- 一張系統架構圖與一張資料流圖。
- README：Problem、Architecture、Build、Run、Test、Safety、Known Issues。
- Protocol Specification。
- 測試報告與 Fault Injection Matrix。
- 關鍵設計決策：為何使用 Topic／Service／Action、QoS、ros2_control、自訂 Protocol 或 micro-ROS。
- 模擬與實機切換方式。
- 下一版改善清單。

10 分鐘口頭說明順序：

1. 問題與系統邊界。
2. Linux／ROS 2 與 MCU 的責任分工。
3. 資料流、TF、Odometry。
4. Timeout、Watchdog、E-stop 與故障恢復。
5. 模擬／實機抽象化與測試。
6. 實際遇到的 Bug 與如何定位。

---

## 13. 三個漸進式實作專案

### Project A：MCU Sensor Bridge（第 3～13 週逐步完成）

```text
MCU ADC / IMU
    ↓ UART / CAN
robot_transport
    ↓
sensor_bridge_node
    ├── /sensor/raw
    ├── /imu/data
    └── /diagnostics
```

驗收：CRC、Sequence、Timestamp、Reconnect、Parameter、Diagnostics、Unit Test、rosbag。

### Project B：ROS 2 Motor Base（第 9～15 週）

```text
/cmd_vel
    ↓
base_driver / ros2_control
    ↓ UART / CAN
MCU Motor Control
    ↓ Encoder / Fault
/joint_states + /odom + TF + /diagnostics
```

驗收：直走、倒退、原地旋轉、圓弧、Command Timeout、Watchdog、E-stop、MCU Reset Recovery。

### Project C：Simulation／Real Hardware 共用介面（第 11～16 週）

```text
Teleop / Nav2 / Test
        ↓
ros2_control
    ┌───┴────┐
    ↓        ↓
Gazebo      MCU
```

驗收：上層 Topic 和 Controller 不變，只切換 Hardware Plugin 與 Launch Parameter。

---

## 14. 建議 Repository 結構

```text
ros2_mcu_robot/
├── README.md
├── docs/
│   ├── architecture.md
│   ├── protocol.md
│   ├── safety.md
│   ├── test-plan.md
│   └── troubleshooting.md
├── src/
│   ├── robot_interfaces/
│   ├── robot_transport/
│   ├── sensor_bridge/
│   ├── base_driver/
│   ├── robot_hardware/
│   ├── robot_description/
│   ├── robot_simulation/
│   └── robot_bringup/
├── config/
├── scripts/
├── test/
├── bags/
│   └── README.md
└── .github/workflows/ 或其他 CI 設定
```

設計原則：

- Transport、Protocol、Kinematics 盡可能是純 C++ Library，降低與 ROS 綁定並提高可測試性。
- ROS Node 負責 ROS Interface、Parameter、Lifecycle、Diagnostics。
- Launch／YAML 與 C++ 分離，不把機器型號參數硬編碼。
- `build/`、`install/`、`log/`、大型 rosbag 不進 Git。
- 每個 Package 只承擔明確責任。

---

## 15. 測試策略

### 15.1 測試金字塔

| 層級 | 測試內容 | 是否需要硬體 |
|---|---|---:|
| Unit | CRC、Parser、Kinematics、Odometry、Timeout | 否 |
| Component | Driver + Fake Transport、Lifecycle、Parameter | 否 |
| Integration | 多 Node、Launch、QoS、TF、rosbag | 否 |
| Simulation | Gazebo、Controller、Sensor、Nav2 | 否 |
| Hardware-in-the-loop | UART／CAN、MCU、Motor、Encoder、Fault | 是 |
| System | 冷開機、斷線、重啟、E-stop、長時間運行 | 是 |

### 15.2 必測邊界

- Byte Stream 切在任意位置。
- 多 Frame 黏在同一次 Read。
- 最大／最小 Payload。
- Tick、Sequence、Encoder Counter Wrap-around。
- Timestamp 延遲或倒退。
- 重複、遺失、順序錯誤 Packet。
- Publisher／Subscriber QoS 不相容。
- 多 Thread Shutdown Race。
- Serial 斷線時正在 Write。
- Parameter 在 Active 狀態改變。
- MCU Firmware Version 或 Protocol Version 不相容。

---

## 16. 常見學習陷阱

### 16.1 把 ROS 2 當成大型函式庫

ROS 2 的核心是分散式系統。必須思考 Message Ownership、非同步、延遲、丟包、Node Crash、Clock 與版本相容，而不只是 API 呼叫。

### 16.2 一開始就導入 micro-ROS

若還不熟悉一般 ROS 2 Graph、QoS 與 Linux Driver，很難判斷問題在 MCU、Agent、DDS、Transport 還是 ROS Interface。先完成 Linux Bridge，再做 micro-ROS A/B Comparison。

### 16.3 只會跑 Tutorial，不會從空白建立

每完成一個官方 Tutorial，隔天從空白 Workspace 重建一次，並改一項需求，例如 Topic Name、QoS、Parameter 或 Message Type。

### 16.4 忽略 TF 與 Timestamp

很多「Sensor 資料不對」其實是 Frame、時間或座標定義錯誤。每個 Sensor Message 都要能回答：資料在哪個 Frame、何時量到、誰發布 TF。

### 16.5 把 Safety 交給 ROS 2

ROS 2 可傳送命令與狀態，但 MCU 必須獨立處理 Watchdog、過流、過溫、E-stop 和 Safe Output。

### 16.6 過早追求大型功能

在 `/cmd_vel`、`/odom`、TF、Watchdog 還不穩定時導入 SLAM／Nav2，只會把底層錯誤放大。

### 16.7 混用版本與舊 Gazebo 教學

Jazzy 主線使用 Gazebo Harmonic 與 `ros_gz`。看到 Gazebo Classic、`gazebo_ros_pkgs` 或舊 `ign` 指令時，先確認教學版本，不直接照抄。

---

## 17. 暫緩學習清單

完成 16 週主線前，先不要深入：

- ROS 2 全部 Source Build。
- DDS 原生 API、自訂 RMW。
- 多機器人 Fleet Management。
- Kubernetes、大型 Cloud Robotics。
- PREEMPT_RT 深度調校與 Real-time Linux Kernel。
- Zero-copy、Loaned Message 深度最佳化。
- SROS 2 完整部署。
- 複雜 SLAM 數學推導。
- 大型 AI Vision Pipeline。
- micro-ROS Custom Transport。
- ROS 1 Migration。

這些不是不重要，而是需要先有一套能運作、可量測的基準系統。

---

## 18. 專業分流 Roadmap

### 路線 A：AMR／AGV

```text
TF / URDF / Odometry
→ IMU + robot_localization
→ LiDAR
→ SLAM Toolbox
→ Nav2
→ Costmap / Planner / Controller
→ Behavior Tree / Recovery
→ Real Robot Tuning
```

作品：室內差速 AMR，能建圖、定位、導航、避障與回報底盤 Fault。

### 路線 B：機械手臂

```text
URDF / Xacro
→ ros2_control
→ Joint Trajectory Controller
→ Kinematics
→ MoveIt 2
→ Collision / Planning Scene
→ Gripper / Pick and Place
```

作品：模擬或實機手臂完成規劃與 Pick-and-Place。

### 路線 C：Sensor／Hardware Integration

```text
Linux Driver
→ Lifecycle
→ Timestamp / Time Sync
→ Diagnostics
→ Calibration
→ High-rate Data / Profiling
→ CAN / EtherCAT / Ethernet
```

作品：具備斷線恢復、時間同步、Diagnostics 與測試的 IMU／LiDAR／Motor Driver。

### 路線 D：Embedded Robotics／Middleware

```text
QoS / Executor
→ micro-ROS / rclc
→ DDS-XRCE
→ Memory / Latency Benchmark
→ Tracing
→ PREEMPT_RT
→ SROS 2 / Network Design
```

作品：以量測資料比較 Linux Bridge、micro-ROS 與不同 Transport 的延遲、資源與恢復行為。

---

## 19. 求職準備完成標準

符合下列條件，可將自己定位為「具 MCU 背景的 ROS 2／Embedded Robotics Engineer」：

- [ ] 可獨立建立 ROS 2 C++ Package 與 Launch。
- [ ] 可說明 Topic／Service／Action／Parameter 的選擇。
- [ ] 可設定 QoS 並排查相容性問題。
- [ ] 可解釋 Executor、Callback Group 與 Thread Safety。
- [ ] 可建立 URDF、TF Tree 與 Differential Drive Odometry。
- [ ] 可用 Gazebo 和 RViz 驗證機器人資料流。
- [ ] 可將 UART／CAN MCU 整合為 ROS 2 Driver。
- [ ] 可實作 Timeout、Watchdog、Reconnect、Diagnostics。
- [ ] 可用 `ros2_control` 對接模擬與實機。
- [ ] 可展示測試、故障注入與 Bug 定位紀錄。
- [ ] 可清楚說明為何安全關鍵控制留在 MCU。
- [ ] 有一個可公開或可面試展示的完整專案。

---

## 20. 每週追蹤模板

```markdown
## Week __：________

### 本週目標
- [ ]

### 已完成
- [ ]

### 實作產出
- Commit / Tag：
- Demo：
- Test：

### 我能解釋的觀念
-

### 遇到的問題
- 現象：
- 證據：
- 根因：
- 修正：
- 預防：

### 下週前必須補強
-

### 工時
- 閱讀：__ h
- 實作：__ h
- 測試／筆記：__ h
```

---

## 21. 快速查閱表

### ROS 2 機制選擇

| 需求 | 優先選擇 |
|---|---|
| 持續 Sensor／State | Topic |
| 短時間設定或查詢 | Service |
| 長任務、進度、取消 | Action |
| 啟動與執行設定 | Parameter |
| 多 Node 一鍵啟動 | Launch |
| 硬體狀態機 | Lifecycle Node |
| 標準控制器與硬體抽象 | ros2_control |

### 常用 Topic 與 Message

| Topic | 常用 Message |
|---|---|
| `/cmd_vel` | `geometry_msgs/msg/Twist` |
| `/odom` | `nav_msgs/msg/Odometry` |
| `/joint_states` | `sensor_msgs/msg/JointState` |
| `/imu/data` | `sensor_msgs/msg/Imu` |
| `/scan` | `sensor_msgs/msg/LaserScan` |
| `/tf`、`/tf_static` | TF2 messages |
| `/diagnostics` | `diagnostic_msgs/msg/DiagnosticArray` |

### 常用除錯指令

```bash
ros2 node list
ros2 node info <node>
ros2 topic list -t
ros2 topic info <topic> --verbose
ros2 topic echo <topic>
ros2 topic hz <topic>
ros2 topic delay <topic>
ros2 service list -t
ros2 action list -t
ros2 param list
ros2 doctor --report
ros2 bag record -a
ros2 bag info <bag>
```

Linux 硬體除錯：

```bash
dmesg -w
lsusb
ls -l /dev/ttyUSB* /dev/ttyACM*
stty -F /dev/ttyUSB0 -a
ip -details link show
candump can0
cansend can0 123#11223344
journalctl -f
```

---

## 22. 官方學習資源

版本固定原則：主線使用 Jazzy 文件，不要從搜尋結果混入 Humble、Kilted、Lyrical 或 Rolling 範例。

### ROS 2

- [ROS 2 Jazzy Installation](https://docs.ros.org/en/jazzy/Installation.html)
- [ROS 2 Jazzy Tutorials](https://docs.ros.org/en/jazzy/Tutorials.html)
- [Beginner CLI Tools](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools.html)
- [ROS 2 Jazzy Release Information](https://docs.ros.org/en/jazzy/Releases/Release-Jazzy-Jalisco.html)
- [ROS 2 Lyrical Release Information](https://docs.ros.org/en/lyrical/Releases/Release-Lyrical-Luth.html)

### Gazebo 與 ros2_control

- [Gazebo 與 ROS 版本配對](https://gazebosim.org/docs/latest/ros_installation/)
- [Gazebo Getting Started](https://gazebosim.org/docs/latest/getstarted/)
- [ROS 2 與 Gazebo Integration](https://gazebosim.org/docs/latest/ros2_overview/)
- [ros2_control Jazzy Getting Started](https://control.ros.org/jazzy/doc/getting_started/getting_started.html)
- [ros2_control Demos](https://control.ros.org/jazzy/doc/ros2_control_demos/doc/index.html)

### Navigation、Manipulation、micro-ROS

- [Nav2 Getting Started](https://docs.nav2.org/getting_started/index.html)
- [Nav2 First-Time Robot Setup Guide](https://docs.nav2.org/setup_guides/index.html)
- [MoveIt 2 Documentation](https://moveit.picknik.ai/)
- [micro-ROS Features and Architecture](https://micro.ros.org/docs/overview/features/)
- [micro-ROS Tutorials](https://micro.ros.org/docs/tutorials/core/overview/)

---

## 23. 個人學習紀錄

```text
開始日期：
預計完成核心 16 週日期：
預計完成延伸 24 週日期：
每週可投入時間：
主要主機：
ROS 2 版本：Jazzy
Ubuntu 版本：24.04
MCU 平台：
RTOS：
Transport：UART / CAN / Ethernet
最終方向：AMR / Arm / Hardware Integration / Embedded Robotics
```

目前進度：

```text
目前週次：
已完成里程碑：
目前阻塞：
下一個可驗收成果：
```

---

## 24. 版本紀錄

| 日期 | 版本 | 修改內容 |
|---|---|---|
| 2026-07-14 | v2.0 | 依原始 MCU FW to ROS 2 文件重構為 16 週核心 + 8 週延伸的可執行 Roadmap；新增逐週產出、驗收 Gate、測試策略、作品集與 2026 版本選擇 |

