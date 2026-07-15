# ROS 2／AMR・AGV 理論學習文件

> 建立日期：2026-07-15  
> 適用情境：AMR／AGV 應用開發；主題包含 ROS 2、SLAM Toolbox、Nav2、Sensor Fusion  
> 建議環境：Ubuntu 24.04 ARM64、ROS 2 Jazzy、Gazebo Harmonic；先以模擬與 rosbag 為主，不等待實體硬體才開始學習

## 1. 核心結論

你真正要學的不是「如何把 ROS 2 套件跑起來」，而是下面這條因果鏈：

```text
機器人運動與感測模型
        ↓
ROS 2 的資料交換、時間與 QoS
        ↓
TF2 座標系與 URDF 機器人模型
        ↓
里程計、IMU、LiDAR 的校正與不確定性
        ↓
Sensor Fusion：估計 robot 在 odom／map 中的狀態
        ↓
SLAM：同時估計姿態並建立地圖
        ↓
Nav2：定位、代價地圖、路徑規劃、局部控制與恢復行為
        ↓
AMR／AGV 的任務流程、可靠性與現場除錯
```

每一層都要能回答三個問題：

1. 它估計或計算的是什麼？
2. 輸入資料的假設與限制是什麼？
3. 失效時，下一層會看到什麼錯誤？

## 2. AMR／AGV 問題地圖

| 系統問題 | 理論主題 | ROS 2／應用對應 |
|---|---|---|
| 機器人如何移動？ | 剛體運動、差速車運動學、控制 | wheel odometry、`cmd_vel`、base controller |
| 資料來自哪裡？ | 分散式系統、時間戳、資料流 | node、topic、service、action、QoS |
| 感測器裝在哪裡？ | 座標轉換、外參、kinematic tree | TF2、URDF、`robot_state_publisher` |
| 機器人目前在哪裡？ | 狀態估計、Bayes、Kalman filter | `robot_localization`、odom／map |
| 如何建立環境地圖？ | SLAM、scan matching、pose graph、loop closure | SLAM Toolbox |
| 如何到達目標？ | 路徑規劃、碰撞檢查、局部控制 | Nav2 planner、controller、costmap |
| 遇到錯誤怎麼恢復？ | 狀態機、行為樹、故障處理 | lifecycle、Nav2 Behavior Tree、recovery |
| 能否在公司現場穩定運作？ | 校正、可觀測性、測試、資料回放 | rosbag、diagnostics、metrics、CI |

AMR 與 AGV 的差別可以先用系統觀點理解：AGV 常依賴固定路徑或明確導引；AMR 更依賴感知、定位、動態避障與任務決策。兩者都需要同一組底層能力：運動學、座標系、狀態估計、規劃、控制與可靠性工程。

## 3. 第一層：數學與機器人學基礎

### 3.1 必須熟悉的數學

優先順序如下：

1. 向量、矩陣、矩陣乘法、轉置、逆矩陣
2. 座標系、旋轉矩陣、Euler angle、quaternion
3. 齊次轉換矩陣與剛體變換
4. 機率、期望值、變異數、共變異數、Gaussian
5. Bayes rule、maximum likelihood、最小平方法
6. 一階微分、離散時間系統、數值積分

不需要一開始把數學推到研究論文程度，但必須能讀懂下列型態：

```text
x_k = f(x_{k-1}, u_k) + w_k       # 狀態轉移模型
z_k = h(x_k) + v_k                # 感測器觀測模型
P = E[(x - μ)(x - μ)^T]           # 共變異數
```

學習驗收：能用 Python／NumPy 寫出 2D pose 的平移、旋轉與座標轉換，並用圖形檢查轉換方向是否正確。

### 3.2 差速車運動學

對多數室內 AMR／AGV，先掌握 differential drive：

```text
v     = (v_right + v_left) / 2
ω     = (v_right - v_left) / wheel_track

x_dot = v cos(θ)
y_dot = v sin(θ)
θ_dot = ω
```

要理解的不是公式本身，而是它的限制：

- 機器人通常是 non-holonomic，不能直接橫向移動。
- 輪徑誤差、輪距誤差、打滑會造成 odometry drift。
- odom 適合短期連續估計，不適合當作長期全域真值。
- `cmd_vel` 是期望速度，不等於機器人實際速度。

學習驗收：建立一個差速車模擬器，輸入左右輪速度，輸出 `/odom`；測試直走、原地旋轉、圓周運動與輪徑誤差造成的漂移。

### 3.3 控制的最小理論

先掌握三個概念：

- open-loop：送出控制命令但不利用回授修正。
- closed-loop：根據誤差與感測結果持續修正。
- stability／tracking：控制器是否穩定，以及能否追上目標路徑。

在進入 Nav2 controller 前，先理解 PID、純追蹤（Pure Pursuit）與速度／加速度限制。Nav2 的 controller 不只是「把路徑畫出來」，而是根據局部環境與機器人運動限制產生可執行的速度命令。

## 4. 第二層：ROS 2 作為機器人分散式系統

### 4.1 ROS 2 的角色

ROS 2 是機器人軟體的 framework、工具與生態系，不是作業系統，也不是 SLAM 或導航演算法本身。它負責讓感測器、估計器、規劃器、控制器與任務節點能以標準介面協作。

ROS 2 的三種主要介面：

| 介面 | 適合的資料 | AMR 例子 |
|---|---|---|
| Topic | 持續資料流、非同步 | `/scan`、`/imu/data`、`/odom` |
| Service | 短時間 request／response | 清除 costmap、儲存地圖 |
| Action | 長時間任務、feedback、可取消 | 導航到目標點 |

官方 ROS 2 文件也以此三分法說明 topics、services、actions；不要把長時間動作包成 service，否則難以回報進度與取消。

### 4.2 必須掌握的 ROS 2 核心

學習順序：

1. package、workspace、`colcon build`
2. node、namespace、parameter、remapping
3. topic、service、action 與 interface definition
4. launch、lifecycle、component／composition
5. executor、callback group、timer 與 callback
6. logging、rosbag、rqt、CLI introspection
7. DDS discovery、ROS domain、網路與 QoS

必會的觀測問題：

```text
這個資料由誰發布？
頻率是多少？
時間戳是否合理？
frame_id 是什麼？
QoS 是否相容？
資料是否延遲、丟失或重複？
```

### 4.3 QoS 的理論位置

QoS 不是設定檔細節，而是感測器資料的可靠性設計。對 LiDAR、IMU 這類高頻資料，通常要在「每筆都可靠收到」與「優先取得最新資料」之間取捨；ROS 2 的 sensor-data profile 就是針對這類情境設計。Publisher 與 Subscriber 的 QoS 不相容時，兩個節點可能存在但完全收不到資料。

學習驗收：刻意製造 reliable／best-effort 不相容，使用 `ros2 topic info -v`、topic statistics 與 log 找出原因，並寫下修正策略。

## 5. 第三層：TF2、URDF 與時間

### 5.1 TF2 的核心觀念

TF2 是「隨時間管理座標系之間轉換」的系統。任何感測器資料都必須能回答：

```text
這筆資料在哪個 frame？
在什麼時間量到？
如何轉換到我需要的 frame？
```

典型 AMR TF tree：

```text
map
 └── odom
      └── base_link
           ├── base_laser
           ├── imu_link
           └── camera_link
```

REP-105 對 mobile platform 的語意非常重要：

- `base_link`：固定在機器人本體上的基準座標。
- `odom`：短期連續、允許隨時間漂移的座標。
- `map`：長期全域參考、應限制漂移，但允許不連續跳動。

最常見的架構是：

```text
定位／SLAM：map → odom
里程計：    odom → base_link
機器人模型：base_link → sensor frames
```

如果 `map → odom`、`odom → base_link` 或 sensor frame 任一段錯誤，SLAM 與 Nav2 可能表面上啟動，實際卻會漂移、跳動或拒絕工作。

### 5.2 URDF 與 robot_state_publisher

URDF 描述機器人的 link、joint、幾何與部分物理資訊；`robot_state_publisher` 根據 URDF 與 joint state 計算各 link 的 TF。這是機器人模型與演算法之間的共同語言。

學習驗收：

- 能讀懂 wheel、base、laser、imu 的 link／joint。
- 能在 RViz 檢查模型與 TF tree。
- 能故意將 LiDAR 外參平移或旋轉錯誤，說明對 scan matching 與障礙物位置的影響。
- 能用 timestamp 與 TF buffer 解釋 extrapolation error。

## 6. 第四層：感測器與狀態估計

### 6.1 感測器不是「真值」

常見輸入的特性：

| 感測器 | 優點 | 典型問題 |
|---|---|---|
| Wheel encoder | 高頻、短期平滑 | 打滑、輪徑誤差、累積漂移 |
| IMU | 角速度與加速度反應快 | bias、噪聲、安裝方向與重力處理 |
| 2D LiDAR | 幾何結構清楚、適合室內 | 反光、動態物體、對稱環境、遮擋 |
| Camera／Depth | 可取得外觀與深度 | 光線、紋理、計算量、時間同步 |
| UWB／GPS | 可提供絕對位置 | 室內遮蔽、跳點、空間解析度 |

每一個 sensor 都要定義：量測量、frame、timestamp、頻率、噪聲、bias、covariance、有效範圍與失效行為。

### 6.2 Bayes 與 Kalman filter

狀態估計可先用兩個步驟理解：

1. **Prediction**：根據運動模型預測下一個狀態。
2. **Correction／Update**：用感測器觀測修正預測。

```text
prediction：  我依照輪速／IMU，現在應該在哪裡？
correction：  LiDAR／GPS／視覺觀測與預測差多少？
```

Kalman filter 適合線性模型與 Gaussian noise；移動機器人通常是非線性系統，因此會接觸 EKF／UKF。實作時最重要的不是背矩陣，而是知道：

- 狀態向量包含哪些量？
- 每個 sensor 觀測哪些量？
- covariance 是否誠實反映可信度？
- 是否重複融合了同一個資訊來源？
- frame、timestamp、單位是否一致？

### 6.3 `robot_localization` 的學習重點

使用 `robot_localization` 前，先讀 REP-103、REP-105 與輸入 message 的定義。文件特別強調，輸入資料會先轉到估計器使用的座標系，再參與融合；因此 frame 與 covariance 錯誤比參數值未調好更根本。

建議先做兩個估計器：

```text
EKF local：wheel odom + IMU → odom → base_link
EKF global：local estimate + map-based absolute pose → map → odom
```

學習驗收：

- 能畫出融合前後的 trajectory。
- 能解釋為什麼 odom 要連續，而 map 可以跳動。
- 能以 rosbag 回放相同資料，改變 covariance 並比較結果。
- 能區分「sensor 沒資料」、「TF 不存在」、「QoS 不相容」、「估計器拒絕資料」四種問題。

## 7. 第五層：SLAM 理論與 SLAM Toolbox

### 7.1 SLAM 在解什麼問題

SLAM 是 Simultaneous Localization and Mapping：機器人不知道自己精確位置，也不知道環境地圖，因此要同時估計兩者。

2D LiDAR SLAM 的概念資料流可簡化為：

```text
LaserScan + odometry
        ↓
時間與 TF 對齊
        ↓
scan matching／pose estimation
        ↓
加入 pose graph 節點與約束
        ↓
偵測 loop closure
        ↓
pose graph optimization
        ↓
更新 map 與 map → odom
```

必須分清楚：

- **Localization**：已知地圖，估計 robot pose。
- **Mapping**：估計 robot pose 並建立地圖。
- **SLAM**：兩者在同一問題中互相影響。
- **Loop closure**：重新到達已知區域時，利用約束修正累積漂移。

### 7.2 SLAM Toolbox 的理論入口

SLAM Toolbox 的官方說明描述了：它接收 laser scan 與 odometry，透過 scan matching 與 pose graph 處理，並在 loop closure 後最佳化姿態估計與地圖；也支援 mapping、localization、pose graph serialization 與 lifelong mapping。

學習順序：

1. 先用已知 odom，只觀察 scan 與 map 的關係。
2. 再觀察 scan matching 如何修正 odom drift。
3. 再用簡單環境測試 loop closure。
4. 再比較 mapping mode 與 localization mode。
5. 最後才研究 lifelong mapping、多機器人與大地圖效能。

### 7.3 SLAM 失效的理論分類

| 現象 | 優先懷疑 |
|---|---|
| 地圖拉伸或彎曲 | wheel odom、scan matching、時間延遲 |
| 地圖重影 | TF、時間戳、感測器外參、動態物體 |
| 回到原處無法閉環 | 幾何不辨識、scan 品質、速度過快 |
| 地圖整體跳動 | map／odom 語意或定位修正 |
| 地圖局部缺失 | LiDAR 範圍、遮擋、QoS、資料丟失 |

不要把所有問題都叫作「SLAM 參數沒調好」。先用 bag、TF、timestamp、scan frequency 與 covariance 找出是哪一層的假設被破壞。

## 8. 第六層：Nav2 理論與導航分解

### 8.1 Nav2 不是單一演算法

Nav2 是一組可組合的導航伺服器、plugin 與行為樹。完整導航問題至少分成：

```text
定位
  ↓
世界模型／Costmap
  ↓
Global Planner：找全域可行路徑
  ↓
Local Controller：在局部環境中追蹤路徑
  ↓
Velocity Command
  ↓
底盤控制器與回授
```

Nav2 官方概念文件將 planner 定義為計算有效且可能最佳的 path，controller 則根據全域路徑與局部環境產生可執行的控制；兩者要配合機器人的運動學限制，而不是只追求幾何最短路徑。

### 8.2 Costmap 的理論

Costmap 是把環境轉成規劃器與控制器可使用的代價表示。需要理解：

- static layer：來自既有地圖。
- obstacle／voxel layer：來自即時感測器。
- inflation layer：把機器人尺寸與安全距離納入成本。
- filter：表達 keep-out zone、speed zone 等空間規則。

核心問題是：障礙物資料是否在正確 frame、正確時間與正確範圍內進入 costmap？若沒有，換 planner 或 controller 通常不會解決根因。

### 8.3 Behavior Tree 與恢復

導航不是一次成功或失敗；現場會出現定位不確定、路徑被阻擋、機器人卡住、感測器暫時失效等狀態。Behavior Tree 用來表達「嘗試導航、檢查結果、恢復、重試或通知操作員」的流程。

要學會看：

- goal 是否被接受、執行、取消或拒絕。
- planner、controller、behavior server 各自負責什麼。
- recovery 是清除 costmap、旋轉、後退、重定位，還是交給人員處理。
- 重試條件是否可能造成無限循環。

## 9. 24 週理論與實作 Roadmap

以下以每週約 8～10 小時為基準；若每週時間不同，保留順序即可。

| 週次 | 主題 | 必須回答的問題 | 驗收產出 |
|---|---|---|---|
| 1 | Linux、Git、Python、NumPy | 如何觀測一個系統？ | 研究筆記與可重現環境紀錄 |
| 2 | 向量、矩陣、旋轉、齊次轉換 | frame A 的點如何轉到 frame B？ | 2D transform 小程式 |
| 3 | 差速車運動學 | 左右輪速度如何形成 pose？ | 差速車 odom 模擬器 |
| 4 | 控制與回授 | 為什麼 open-loop 會漂移？ | PID／Pure Pursuit 概念實驗 |
| 5 | ROS 2 node、topic、interface | 節點如何交換資料？ | publisher／subscriber package |
| 6 | service、action、parameter、launch | 何時用哪種介面？ | action client／server 小專案 |
| 7 | executor、callback、lifecycle | 為什麼節點有生命週期？ | lifecycle node 狀態圖 |
| 8 | DDS、QoS、rosbag | 為什麼 topic 看得到卻收不到？ | QoS 不相容故障報告 |
| 9 | TF2、時間戳、RViz | 每筆資料在哪裡、何時量到？ | TF tree 與錯誤案例 |
| 10 | URDF、xacro、robot state | 機器人幾何如何進入 TF？ | 差速車 URDF／RViz 模型 |
| 11 | Wheel odometry、IMU、LiDAR | 每個 sensor 的誤差是什麼？ | sensor specification table |
| 12 | covariance、bias、calibration | 如何量化可信度？ | 校正與 covariance 筆記 |
| 13 | Bayes、KF、EKF／UKF | prediction 與 correction 如何合作？ | 1D／2D EKF notebook |
| 14 | robot_localization | 多 sensor 如何融合？ | wheel + IMU fusion bag |
| 15 | pose estimation、scan matching | scan 如何修正 odom？ | scan matching 概念實驗 |
| 16 | SLAM、pose graph、loop closure | 為什麼回到原處能修正漂移？ | pose graph 圖解與實驗 |
| 17 | SLAM Toolbox mapping | 如何建立可重現地圖？ | map、pose graph、參數紀錄 |
| 18 | SLAM Toolbox localization | 已知地圖如何定位？ | localization 對照報告 |
| 19 | map／odom／base_link 架構 | 哪個節點負責哪條 TF？ | TF ownership table |
| 20 | Nav2 costmap | 感測器如何變成障礙物成本？ | costmap layer 實驗 |
| 21 | global planner | 最短、可行、安全有何不同？ | planner comparison |
| 22 | local controller | 路徑如何轉成速度命令？ | controller 與限制分析 |
| 23 | Behavior Tree、recovery | 導航失敗時如何恢復？ | BT failure injection report |
| 24 | 整合與可靠性 | 如何證明系統可運作？ | AMR／AGV capstone report |

## 10. 建議的四個學習專案

### Project A：從數學到 odometry

目標：不依賴 ROS 2 先理解運動模型。

- 輸入：左右輪角速度、輪徑、輪距、時間間隔。
- 輸出：`x、y、yaw` 與軌跡圖。
- 故意加入：輪徑不一致、打滑、timestamp jitter。
- 報告：哪些誤差會累積？哪些誤差可被外部感測器修正？

### Project B：Sensor Fusion 實驗室

目標：理解資料品質比「套上 EKF」更重要。

- 產生 wheel odom 與 IMU synthetic data。
- 分別加入 bias、noise、時間延遲與錯誤 covariance。
- 用 rosbag 回放，對照 fusion 前後 trajectory。
- 每次只改一個因素，留下圖表與結論。

### Project C：SLAM Toolbox 地圖生命週期

目標：理解 mapping、保存、重載、localization 的差異。

- 在固定模擬場景建圖。
- 改變速度、LiDAR 頻率與 odom 品質。
- 測試 loop closure 與 map quality。
- 儲存 map 與 pose graph；重新啟動後做 localization。

### Project D：Nav2 導航故障注入

目標：用工程方式理解 Nav2，而不是只完成一次 2D Nav Goal。

- 正常完成導航。
- 依序注入：障礙物、錯誤 initial pose、TF 延遲、感測器停止、錯誤 footprint。
- 觀察 planner、controller、costmap、BT 與 recovery 的反應。
- 建立「現象 → 假設 → 證據 → 修正 → 回歸測試」紀錄。

## 11. 學習時要避免的順序錯誤

- 還不會解釋 `map → odom → base_link`，就直接調 Nav2 參數。
- 還不會看 timestamp、frame_id、QoS，就判定 SLAM 演算法不好。
- 還不了解 covariance，就複製 `robot_localization` YAML。
- 還不懂 planner／controller 的責任，就把所有問題歸咎於 Nav2。
- 只在 RViz 點一次「2D Nav Goal」，就認為已學會導航。
- 只保存成功畫面，不保存失敗輸入、版本、參數與 rosbag。

## 12. 理論能力 Definition of Done

完成這份理論主線後，應能不看教學逐行複製，回答並實證：

- 為什麼 wheel odometry 會 drift？
- 為什麼 `odom` 要連續，而 `map` 可以跳？
- 為什麼 TF 與 timestamp 錯誤會讓 SLAM／Nav2 失效？
- 為什麼高頻 sensor 不一定使用 reliable QoS？
- EKF 的 prediction 與 correction 各自依賴什麼？
- covariance 錯誤會怎麼改變融合結果？
- SLAM Toolbox 如何利用 scan matching、pose graph 與 loop closure？
- Nav2 的 planner、controller、costmap、Behavior Tree 各自負責什麼？
- 同一個導航故障，如何用 topic、TF、bag、log 與參數逐層定位？

最終產出不應只有「能跑」，而應包含：架構圖、TF tree、資料字典、參數表、誤差模型、測試 bag、失效案例與回歸驗證。

## 13. 官方與一次性參考資料

以下以官方文件、REP 與專案原始文件為主；查閱日期：2026-07-15。

- [ROS 2 Jazzy First Steps](https://docs.ros.org/en/jazzy/First-Steps.html)：ROS 2 基礎學習路徑。
- [ROS 2 Topics, Services and Actions](https://docs.ros.org/en/jazzy/How-To-Guides/Topics-Services-Actions.html)：介面選擇與語意。
- [ROS 2 Quality of Service](https://docs.ros.org/en/rolling/Concepts/About-Quality-of-Service-Settings.html)：QoS policy 與相容性；實作時仍以 Jazzy 安裝版本的文件與套件參數為準。
- [ROS 2 tf2 concepts](https://docs.ros.org/en/rolling/Concepts/Intermediate/About-Tf2.html)：時間化座標轉換的核心概念。
- [Using URDF with robot_state_publisher](https://docs.ros.org/en/jazzy/Tutorials/Intermediate/URDF/Using-URDF-with-Robot-State-Publisher.html)：URDF、joint state 與 TF。
- [REP-103](https://ros.org/reps/rep-0103.html)：單位與座標慣例。
- [REP-105](https://ros.org/reps/rep-0105.html)：mobile platform 的 `map`、`odom`、`base_link` 語意。
- [robot_localization sensor preparation](https://docs.ros.org/melodic/api/robot_localization/html/preparing_sensor_data.html)：sensor data、frame 與 covariance 準備原則。
- [SLAM Toolbox 原始文件](https://github.com/SteveMacenski/slam_toolbox)：2D SLAM、pose graph、loop closure、mapping／localization。
- [Nav2 concepts](https://docs.nav2.org/concepts/index.html)：planner、controller、behavior、costmap 與導航架構。
- [Nav2 mapping and localization](https://docs.nav2.org/setup_guides/sensors/mapping_localization.html)：Nav2 與地圖／定位的整合。

## 14. 與環境文件的關係

環境建立與套件安裝請參考同一 workspace 的 [ROS 2 環境重建與學習啟動計畫](<./ROS2_環境重建與學習啟動計畫.md>)。本文件只定義「為什麼學、先學什麼、如何驗收理論」，不取代環境安裝步驟。

本文件現在作為總覽與索引使用；第一階段的細部學習請從 [01｜韌體到 ROS 2：Mock Base Pipeline](<./01_韌體到ROS2_Mock_Base_Pipeline.md>) 開始。後續會依相同格式拆出 ROS 2 Core／TF2、Sensor Fusion、SLAM Toolbox、Nav2 與整合可靠性文件。

當環境尚未完全完成時，仍可先做 Project A、矩陣／TF2 小程式、sensor error notebook 與閱讀 REP-105；這些工作不依賴完整硬體，也不應被環境建置阻塞。
