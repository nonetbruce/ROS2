# ROS 2 理論與 AMR/AGV 應用學習 Roadmap：官方資料研究筆記

> 研究日期／來源查閱日期：2026-07-15  
> 研究範圍：ROS 2 core、TF2、URDF／`robot_state_publisher`、sensor pipeline、SLAM Toolbox、Nav2、`robot_localization`／sensor fusion、Gazebo simulation。  
> 來源原則：優先採用 ROS 2、Nav2、SLAM Toolbox、`robot_localization`、ROS REP 與 Gazebo 的官方文件、官方原始碼或官方設定檔。  
> 文件狀態：研究筆記；不是某一台 AMR/AGV 的可直接上線設定檔。

## 1. 先看結論

### 1.1 建議學習主線

```text
ROS 2 graph 與 interfaces
  ↓
TF2、時間戳與 REP-105 frame tree
  ↓
URDF/Xacro + robot_state_publisher + joint states
  ↓
sensor pipeline：LaserScan／PointCloud2／IMU／Odometry + QoS
  ↓
輪速／IMU odometry 與 robot_localization sensor fusion
  ↓
SLAM Toolbox：2D mapping、map→odom、地圖／pose graph 保存
  ↓
Nav2：lifecycle、BT navigator、planner、controller、costmap、recovery
  ↓
Gazebo：robot model、sensor、odometry、ROS 2 bridge、sim time
  ↓
AMR/AGV 整合驗收：定位、避障、導航、失效處理、可重現性
```

**[推論／建議]** 對室內 2D AMR/AGV，最重要的依賴不是先調 Nav2 參數，而是先讓以下資料鏈穩定且可檢查：

```text
sensor driver → sensor_msgs + 正確 timestamp/frame_id/QoS
             → TF2 可查詢的 sensor frame
             → odom→base_link 的連續估計
             → map→odom 的全域定位／SLAM
             → Nav2 costmap → planner/controller → cmd_vel
```

這個順序是從官方文件的介面、frame、感測器、SLAM 與 Nav2 依賴關係綜合出的學習建議，不是 ROS 2 官方規定的課程週次。[S01][S04][S05][S10][S14][S18]

### 1.2 目前最需要避免的誤解

- **[已確認]** `odom` 適合短期、連續的局部運動參考，但會漂移；`map` 適合長期全域參考，但可能發生離散跳變。[S05]
- **[已確認]** `map→odom` 與 `odom→base_link` 的來源責任不同；不能讓多個元件同時爭用同一條 TF authority。[S05][S10]
- **[已確認]** Nav2 的導航不是單一節點，而是由 lifecycle nodes、BT navigator、planner/controller servers、costmaps 與 plugins 組成的可配置 stack。[S10][S11]
- **[已確認]** SLAM Toolbox 是 2D SLAM 工具，會使用 laser scan 與 odometry／TF，並可發布 map 及 map→odom；它不是完整的 3D mapping 或任意感測器融合框架。[S14]
- **[待驗證]** 本機實際要鎖定的 ROS 2 distribution、Nav2、SLAM Toolbox、`robot_localization`、Gazebo／`ros_gz` 版本，以及各版本可用的參數名稱。Rolling 文件是開發版本；不要直接把 Rolling 參數當成已安裝 Jazzy/Kilted/Lyrical 的契約。[S02][S03]

## 2. 官方來源與查閱紀錄

下表的 `[Sxx]` 會附在後文關鍵事實之後。所有來源均於 **2026-07-15** 查閱；GitHub 原始碼／設定檔的 branch、release 與內容可能變動，使用前仍須 pin commit 或 distro package 版本。

| ID | Primary source | 直接 URL | 用途 |
|---|---|---|---|
| S01 | ROS 2 官方文件總覽 | https://docs.ros.org/en/rolling/index.html | ROS 2 概念、版本入口與官方文件索引 |
| S02 | REP-2000：ROS 2 releases and target platforms | https://www.ros.org/reps/rep-2000.html | distribution、支援週期與平台政策 |
| S03 | ROS 2 Rolling installation | https://docs.ros.org/en/rolling/Installation.html | Rolling 是 development version；安裝／平台提示 |
| S04 | ROS 2 interfaces：topics/services/actions | https://docs.ros.org/en/rolling/Concepts/Basic/Interfaces-Topics-Services-Actions.html | ROS graph 的三種主要介面 |
| S05 | REP-105：Coordinate Frames for Mobile Platforms | https://ros.org/reps/rep-0105.html | `map`、`odom`、`base_link`、`earth` 的語意與 TF 拓撲 |
| S06 | ROS 2 QoS settings | https://docs.ros.org/en/rolling/Concepts/About-Quality-of-Service-Settings.html | sensor data QoS、reliability 與 queue 行為 |
| S07 | ROS 2 tf2 concept | https://docs.ros.org/en/rolling/Concepts/Intermediate/About-Tf2.html | 時間緩衝的 frame tree 與 transform lookup |
| S08 | ROS 2 tf2 tutorials | https://docs.ros.org/en/rolling/Tutorials/Intermediate/Tf2/Tf2-Main.html | broadcaster、listener、static transform、time 與 stamped data |
| S09 | ROS 2 URDF concept/tutorial | https://docs.ros.org/en/rolling/Tutorials/Intermediate/URDF/URDF-Main.html | URDF 的 XML robot geometry／organization |
| S10 | `robot_state_publisher` 官方 package docs | https://docs.ros.org/en/ros2_packages/rolling/api/robot_state_publisher/index.html | URDF、`joint_states`、`/tf`、`/tf_static` |
| S11 | Nav2 navigation concepts | https://docs.nav2.org/concepts/index.html | Nav2 architecture、TF、lifecycle、BT、servers、costmaps |
| S12 | Nav2 first-time robot setup | https://docs.nav2.org/setup_guides/index.html | robot、TF、URDF/SDF、sensor、odometry、plugin 的整合順序 |
| S13 | Nav2 sensor setup | https://docs.nav2.org/setup_guides/sensors/setup_sensors_gz.html | `LaserScan`、`PointCloud2`、`Range`、`Image` 與 sensor pipeline |
| S14 | Nav2 mapping/localization | https://docs.nav2.org/setup_guides/sensors/mapping_localization.html | SLAM Toolbox、AMCL、map、scan 與 costmap 關係 |
| S15 | Nav2 costmap configuration | https://docs.nav2.org/configuration/packages/configuring-costmaps.html | layered costmap、obstacle／voxel／inflation plugins、filters |
| S16 | Nav2 SLAM tutorial | https://docs.nav2.org/tutorials/docs/navigation2_with_slam.html | Nav2 + SLAM Toolbox 的實際啟動順序 |
| S17 | SLAM Toolbox official repository | https://github.com/SteveMacenski/slam_toolbox | 2D SLAM、mapping/localization、serialization、topic/service API |
| S18 | SLAM Toolbox official example config | https://github.com/SteveMacenski/slam_toolbox/blob/ros2/config/mapper_params_online_async.yaml | `map_frame`、`odom_frame`、`base_frame`、`scan_topic` 等設定入口 |
| S19 | `robot_localization` rolling docs | https://docs.ros.org/en/rolling/p/robot_localization/ | EKF/UKF、`navsat_transform_node`、輸入訊息與 15-state model |
| S20 | `robot_localization` official EKF example | https://github.com/cra-ros-pkg/robot_localization/blob/ros2/params/ekf.yaml | `world_frame`、輸入選擇、`two_d_mode`、`publish_tf` 等參數語意 |
| S21 | Gazebo ROS 2 integration | https://gazebosim.org/docs/latest/ros2_integration/ | Gazebo 與 ROS 2、RViz、`ros_gz` interoperability |
| S22 | Gazebo ROS 2 simulation interfaces | https://gazebosim.org/docs/latest/ros2_sim_interfaces/ | simulator-agnostic service/message/action、spawn、step、state |
| S23 | Nav2 Gazebo odometry setup | https://docs.nav2.org/setup_guides/odom/setup_odom_gz.html | `nav_msgs/Odometry`、`odom→base_link`、`/joint_states` |
| S24 | ROS 2 `LaserScan` message | https://docs.ros.org/en/rolling/p/sensor_msgs/msg/LaserScan.html | scan timestamp、`frame_id`、角度與 range 欄位 |
| S25 | ROS 2 URDF parser package | https://docs.ros.org/en/rolling/p/urdf/ | URDF XML parser 契約 |

## 3. ROS 2 core：先建立可觀測的 ROS graph

### 3.1 關鍵事實

- **[已確認]** ROS 2 應用通常用三類 interface 溝通：topic 用於連續資料流，service 用於短的同步 request/response，action 用於可回報 feedback、可取消的長時間工作。[S04]
- **[已確認]** interface 定義分別由 `.msg`、`.srv`、`.action` 描述；topic 是非同步 publish/subscribe，service 是 request/response，action 是 goal/feedback/result。[S04]
- **[已確認]** ROS 2 node 是 ROS graph 中可執行並互相通訊的基本單位；官方 publisher/subscriber 教學使用 topic 作為節點間的資料通道。[S01][S04]
- **[已確認]** ROS 2 提供可調整 communication behavior 的 QoS profiles；sensor data profile 偏向及時收到最新資料，通常以 best effort 與較小 queue 換取延遲／流量優勢。[S06]
- **[推論／建議]** AMR/AGV 初期應把 CLI introspection 當作基本功：能查 node、topic type、publisher/subscriber、action、parameter 與 QoS，再開始調整 Nav2。這可把「沒有資料」、「資料格式錯」、「QoS 不相容」與「演算法錯」分開。

### 3.2 學習與驗收

1. 用 C++ 或 Python 完成最小 publisher/subscriber。
2. 讀懂 service 與 action 的 goal/feedback/result/cancel 模型。
3. 能用 `ros2 node info`、`ros2 topic info -v`、`ros2 interface show`、`ros2 action info` 判斷一條資料鏈。
4. 建立一個 sensor-like topic，刻意比較 reliable 與 best-effort 的 subscriber 相容性。
5. **完成條件：** 不看 launch 檔也能回答「誰發布、誰訂閱、型別、frame_id、timestamp、QoS、頻率、失聯時的行為」。

### 3.3 待驗證

- **[待驗證]** 本機使用的 RMW implementation、DDS vendor、預設 QoS 與不同 RMW 間的實際相容性。
- **[待驗證]** 實際 distribution 中 `ros2 topic info -v`、action introspection 與 QoS override 的輸出格式。

## 4. TF2、時間與 REP-105：導航系統的骨架

### 4.1 關鍵事實

- **[已確認]** tf2 是追蹤多個 coordinate frames 的 library；它以時間為索引 buffer transform，允許在指定時間把 points、vectors 等資料轉換到另一 frame。[S07]
- **[已確認]** tf2 可以在 distributed system 中使用；各元件可以建立自己的 transform database／buffer，並查詢系統內的 frame 關係。[S07]
- **[已確認]** 靜態 transform 的關係不隨時間變化，官方 tf2 教學提供 `tf2_ros` 的 `static_transform_publisher` 作為實際工具。[S08]
- **[已確認]** REP-105 定義：`base_link` 固定在 robot base；`odom` 是 world-fixed、短期連續但會漂移；`map` 是 world-fixed、長期較準但允許跳變；`earth` 用於多個 map／多機全域關係。[S05]
- **[已確認]** REP-105 的基本拓撲是 `map → odom → base_link`；sensor frames 應掛在 robot base 的下游。每個 frame 只能有一個 parent。[S05]
- **[已確認]** REP-105 對 authority 的建議是：odometry source 發布 `odom→base_link`；localization component 透過既有 odometry 計算並發布 `map→odom`，而不是直接讓多個元件發布同一條關係。[S05]
- **[已確認]** Nav2 setup guide 把最小可用 TF chain 表達成 `map → odom → base_link → [sensor frames]`，並把 `map→odom` 歸給全域 positioning、`odom→base_link` 歸給 odometry。[S11][S12]

### 4.2 AMR/AGV 實作檢查表

```text
[ ] frame naming 已固定：map / odom / base_link（或明確記錄替代名稱）
[ ] 每一個 lidar/camera/imu frame 有且只有一條靜態關係到 base
[ ] odom→base_link 只有一個 authority，且時間連續
[ ] map→odom 只有一個 global localization/SLAM authority
[ ] sensor message 的 header.frame_id 在 TF2 中可查到
[ ] 對 sensor timestamp 查詢 transform 時不會因 buffer/timestamp 失敗
[ ] 用 view_frames、tf2_echo、RViz 與實際 topic echo 交叉檢查
```

### 4.3 待驗證

- **[待驗證]** `base_link` 與 `base_footprint` 是否都需要；這取決於機器人模型、平面假設與下游套件設定。
- **[待驗證]** sensor 安裝外參、IMU 軸向、雷射安裝角度、時間同步與 TF buffer duration。
- **[待驗證]** 多機 AMR 的 namespace、frame prefix、共享 map/earth frame 與 bridge 方案；REP-105 提供語意，但不替特定 fleet 架構決定實作。

## 5. URDF／Xacro 與 `robot_state_publisher`

### 5.1 關鍵事實

- **[已確認]** URDF 是描述 robot geometry 與 organization 的 XML format；官方 URDF tutorial 涵蓋 visual、movable joint、physical/collision/inertial properties 與 Xacro。[S09]
- **[已確認]** `urdf` package 提供 Unified Robot Description Format 的 C++ parser；因此 URDF 可視為模型輸入格式，不等於完整的 driver、controller 或 navigation configuration。[S25]
- **[已確認]** `robot_state_publisher` 啟動時接收 URDF kinematic tree，訂閱 `sensor_msgs/msg/JointState`，再將 link pose 發布到 tf2。[S10]
- **[已確認]** fixed joints 發布到 transient-local `/tf_static`；movable joints 根據 joint states 發布到 `/tf`。[S10]
- **[已確認]** 官方 `robot_state_publisher` 預設需要 `robot_description` parameter；也可選擇改由 `robot_description` topic 接收。Rolling package docs 列出 `publish_frequency`、`frame_prefix` 等參數。[S10]
- **[推論／建議]** 對 AMR/AGV，URDF 應先服務於「所有 link/sensor frame 可正確定位」；碰撞幾何、慣性、輪距、wheel joint 與 Gazebo plugin 再逐步補齊，不要把漂亮 visual mesh 當成 TF 正確性的替代品。

### 5.2 學習與驗收

1. 以最小 mobile base 建立 `base_link`、左右輪、lidar、IMU 的 link/joint。
2. 用 Xacro 管理尺寸與 sensor mount 參數；輸出 URDF 後再檢查 XML 與 link tree。
3. 用 `robot_state_publisher` + 真實或模擬的 `joint_states`，在 RViz 檢查 robot model 與 TF。
4. 針對每個 sensor，用一個已知點或牆面驗證座標方向與外參。
5. **完成條件：** 任一 sensor message 的 `frame_id` 都能在 TF2 中轉到 `base_link`，且模型、TF、joint state 沒有 duplicated publisher。

### 5.3 待驗證

- **[待驗證]** 實機底盤是 differential、mecanum、機器人牽引車或其他運動學；這會影響 wheel joints、odometry 與 Nav2 controller 選擇。
- **[待驗證]** Gazebo 使用 URDF、SDF 或轉換流程的實際 plugin syntax；不能只由 ROS 2 URDF tutorial 推定 Gazebo world/model 可直接使用。

## 6. Sensor pipeline：從訊息契約到 costmap／SLAM

### 6.1 關鍵事實

- **[已確認]** Nav2 sensor setup 以 `sensor_msgs` 標準介面統一 lidar、radar、RGB/depth camera、IMU、GPS 等來源；常見導航訊息包括 `LaserScan`、`PointCloud2`、`Range`、`Image`。[S13]
- **[已確認]** `sensor_msgs/LaserScan` 的 header timestamp 是第一條 ray 的 acquisition time，`frame_id` 指出 scan 所在 frame；角度以正 Z 軸周圍量測，range 單位是公尺。[S24]
- **[已確認]** Nav2 文件指出 `LaserScan` 可供 SLAM Toolbox、AMCL 與 `nav2_costmap_2d` 使用；`PointCloud2` 可來自 3D lidar、2D lidar 或 depth camera。[S13][S14]
- **[已確認]** costmap 可由 layered plugins 將 static map、obstacle sensor、voxel、inflation 等資訊組合；Nav2 的 global costmap 偏向長距離規劃，local costmap 偏向短期避障與控制。[S14][S15]
- **[已確認]** ROS 2 sensor data QoS 的設計偏向及時性；實際 publisher/subscriber QoS 必須相容，否則 topic 看似存在但資料可能收不到。[S06]
- **[推論／建議]** 每個 sensor pipeline 都應以同一張資料契約表管理：topic、message type、rate、timestamp source、frame_id、TF path、QoS、units、covariance、dropout behavior、下游 consumers。

### 6.2 建議資料契約表

| 資料 | 常見 ROS 2 type | 主要下游 | 必查項目 |
|---|---|---|---|
| 2D lidar | `sensor_msgs/msg/LaserScan` | SLAM、AMCL、obstacle layer | `frame_id`、scan time、range validity、QoS |
| 3D lidar/depth | `sensor_msgs/msg/PointCloud2` | voxel/obstacle layer、perception | point field、座標 frame、height filter、頻率 |
| wheel/visual odometry | `nav_msgs/msg/Odometry` | TF、`robot_localization`、Nav2 | `frame_id`、`child_frame_id`、pose/twist covariance |
| IMU | `sensor_msgs/msg/Imu` | `robot_localization` | ENU/NED、重力、軸向、covariance、時間同步 |
| joint feedback | `sensor_msgs/msg/JointState` | `robot_state_publisher` | joint name、position/velocity、更新率 |

### 6.3 待驗證

- **[待驗證]** 實際 sensor driver 的 topic、message type、QoS、頻率、時間基準與 frame name。
- **[待驗證]** 雷射 scan 是否需要 `LaserScan`↔`PointCloud2` 轉換、deskew、filter、ground removal 或 obstacle height filter。
- **[待驗證]** wireless／CPU 負載下的 queue depth、reliability 與 acceptable packet loss；不能用官方預設值取代量測。

## 7. Odometry、`robot_localization` 與 sensor fusion

### 7.1 關鍵事實

- **[已確認]** `robot_localization` 提供 `ekf_localization_node`、`ukf_localization_node` 與協助 GPS 整合的 `navsat_transform_node`。[S19]
- **[已確認]** state estimation nodes 可融合任意數量的 sensor source，支援 `nav_msgs/Odometry`、`sensor_msgs/Imu`、`PoseWithCovarianceStamped`、`TwistWithCovarianceStamped` 等輸入。[S19]
- **[已確認]** `robot_localization` 的 state model 是 15 維：position、orientation、linear/angular velocity、linear acceleration。[S19]
- **[已確認]** 官方參數說明區分 continuous local data 與可能離散跳變的 global data：若融合 continuous odometry，`world_frame` 通常設為 `odom`；若融合有跳變的 global data，`world_frame` 應設為 `map`，且必須由其他 instance 產生 `odom→base_link`。[S20]
- **[已確認]** `two_d_mode` 可用於平面環境，讓估計忽略 3D 資訊；`publish_tf` 控制是否發布 filter 產生的 TF。[S20]
- **[已確認]** Nav2 odometry setup 要求除了 `odom→base_link` transform，也發布 `nav_msgs/Odometry`，因為其中包含速度資訊供 Nav2 使用。[S23]
- **[推論／建議]** 室內 2D AMR 的第一個 fusion milestone 應是「wheel/visual odom + IMU → local EKF → odom→base_link」，先驗證連續性與 covariance，再接 map-based localization/SLAM 的 global EKF；不要一開始把所有資料全部丟進同一個 filter。

### 7.2 學習與驗收

1. 先理解每個 measurement 的 frame 與 covariance，再寫 EKF YAML。
2. 只融合一個 odometry source，確認輸出與 input 的方向、速度、TF 一致。
3. 加入 IMU，檢查 ENU/NED、重力補償與 yaw 行為。
4. 開啟 `two_d_mode` 前，先確認機器人真的以平面運動為假設，並記錄被忽略的 state。
5. 需要 global correction 時，分清 local `odom` filter 與 global `map` filter 的 authority。
6. **完成條件：** 在 bag replay 或 simulation 中，能解釋每一筆輸入使用了哪些 state、covariance 如何影響權重，以及哪個 node 發布哪條 TF。

### 7.3 待驗證

- **[待驗證]** 輪速／視覺 odometry 的 covariance 是否可信；錯誤 covariance 可能讓 fusion 結果看似平滑但實際不可靠。
- **[待驗證]** IMU 是否已移除重力、是否 ENU、磁偏角與 yaw 是否有絕對參考。
- **[待驗證]** 是否需要單一 EKF、雙 EKF、`navsat_transform_node` 或其他 global localization；這取決於 indoor/outdoor、GPS、landmark 與 SLAM 架構。
- **[待驗證]** 目前 ROS 2 distribution 的 `robot_localization` package version、參數命名與 rolling-devel 設定檔差異。[S19][S20]

## 8. SLAM Toolbox：2D mapping 與 localization

### 8.1 關鍵事實

- **[已確認]** SLAM Toolbox 是 ROS 2 的 2D SLAM 工具，支援一般 mapping、同步／非同步模式、serialized pose graph、lifelong mapping 與 localization mode。[S17]
- **[已確認]** 官方說明的基本輸入包含 laser scan 與從 `odom_frame` 到 `base_frame` 的有效 TF；系統會以 scan、odometry 與 pose graph 進行 scan matching／loop closure，並發布 map 與 map→odom。[S17]
- **[已確認]** 官方 repository 列出 `/scan`、`map`、`pose` 及 serialize／deserialize／save map 等 API；這些名稱與型別可作為學習與整合檢查起點。[S17]
- **[已確認]** Nav2 官方 mapping/localization guide 把 SLAM Toolbox 列為官方支援的 ROS 2 SLAM library，並說明它與 AMCL 都使用 laser scan；SLAM Toolbox 主要在建圖與定位時提供 map 及相關 frame。[S14]
- **[已確認]** Nav2 SLAM tutorial 的整合順序是：先啟動 robot interfaces，再啟動不含 AMCL/map_server 的 Navigation，最後啟動 SLAM，並確認 SLAM 提供 `/map` 與 `map→odom`。[S16]
- **[已確認]** 官方 example config 使用 `map_frame: map`、`odom_frame: odom`、`base_frame: base_footprint`、`scan_topic: /scan`；這是範例，不是所有機器人的通用值。[S18]
- **[推論／建議]** 先用 online async 或 sync 完成可重現的 2D map，再學 localization mode、pose graph serialization、lifelong mapping；每一步都要保存 input bag、參數、TF 檢查結果與地圖品質判定。

### 8.2 SLAM milestone

```text
M1：scan + odom + sensor TF 可在 RViz 看到
M2：SLAM 能持續更新 /map，map→odom 不斷線
M3：回到已走過區域能觀察 loop closure，不產生明顯地圖爆裂
M4：保存 map 與 pose graph，重新啟動後能依指定初始姿態定位
M5：在動態障礙、低紋理、長走廊、輪子打滑等情境記錄失效模式
```

### 8.3 待驗證

- **[待驗證]** Lidar 型號、水平安裝、scan rate、range、odom quality 是否符合 SLAM Toolbox 參數與場景。
- **[待驗證]** `base_frame` 使用 `base_link` 或 `base_footprint`；必須與 URDF、TF、Nav2、實際 footprint 一致。
- **[待驗證]** sync/async、solver、scan queue、minimum travel、loop closure、serialized file compatibility 與 CPU/RAM 需求；版本升級可能改變行為。[S17][S18]
- **[待驗證]** 動態倉儲環境的地圖更新策略；SLAM Toolbox 的 2D 能力不等於完整 dynamic obstacle tracking。

## 9. Nav2：從定位資料到可執行導航

### 9.1 關鍵事實

- **[已確認]** Nav2 使用 ROS 2 middleware；以 `NavigateToPose` 等 action 與 BT navigator 溝通，並以多個 action servers 完成 planner、controller、behavior、smoother 等工作。[S11]
- **[已確認]** Nav2 大量使用 lifecycle／managed nodes，以明確的 configure、activate、deactivate、cleanup、shutdown 狀態管理 bringup 與安全啟停。[S11]
- **[已確認]** planner 負責計算路徑，controller 負責跟隨路徑並輸出可行控制努力，behaviors/recoveries 用於處理卡住或環境／系統異常；各類功能多以 plugin interface 配置。[S11]
- **[已確認]** costmap 是規則網格環境表徵，透過 static、obstacle、voxel、inflation 等 plugin layers 形成供 planner/controller 使用的碰撞／代價資訊；costmap filters 可表達 keepout、speed 等區域規則。[S11][S15]
- **[已確認]** Nav2 setup guide 將 robot setup 拆成 TF/URDF/SDF、odometry、sensor、footprint、planner/controller plugin 與 lifecycle management，並提供 Gazebo 或實機的學習路徑。[S12]
- **[已確認]** 在 Nav2 的 SLAM flow 中，SLAM node 提供 map 與 map→odom；Navigation bringup 不應再同時啟動會競爭同一份 map/localization authority 的 AMCL/map server。[S16]
- **[推論／建議]** AMR/AGV 的 Nav2 學習順序應是：先用靜態 map + 已知定位驗證 planner/controller，再接 live sensor obstacle layer，最後才做 recovery、keepout/speed zones、dock/elevator/fleet 任務。

### 9.2 Nav2 驗收矩陣

| 層次 | 驗收問題 |
|---|---|
| Bringup | lifecycle nodes 是否依序 active？失敗時是否安全停下？ |
| Localization | `map→odom` 是否唯一且穩定？初始 pose／relocalization 如何提供？ |
| Costmap | global/local frame、robot footprint、observation source、marking/clearing 是否正確？ |
| Planning | planner 是否適合底盤運動學、地圖解析度與通道寬度？ |
| Control | controller 是否能跟隨路徑、處理 rotation/curvature/速度限制？ |
| Recovery | 失去 scan、TF timeout、路徑阻塞、controller failure 時的策略？ |
| Operations | goal cancel、pause/resume、低電量／急停／人工接管的上層介面？ |

### 9.3 待驗證

- **[待驗證]** ROS 2 distribution 對應的 Nav2 版本、預設 BT XML、plugin 名稱、parameter schema 與 lifecycle bringup 方式。
- **[待驗證]** 底盤是 differential、omnidirectional 或其他運動學；planner/controller、footprint、速度／加速度限制需實測。
- **[待驗證]** 2D costmap 是否足以處理貨架、棧板、懸空障礙、透明物體與人員；可能需要 voxel、PointCloud2 或額外 perception。
- **[待驗證]** 實機安全層、硬體 watchdog、急停、限速與 `cmd_vel` arbitration；Nav2 文件不能取代產品安全設計與驗證。

## 10. Gazebo simulation：先把資料鏈做成可重播

### 10.1 關鍵事實

- **[已確認]** Gazebo 官方 ROS 2 integration 文件說明可透過 `ros_gz` 與 ROS 2 互通，並可在 RViz 檢查 Gazebo 發布的 TF／sensor data。[S21]
- **[已確認]** ROS 2 Simulation Interfaces 定義 simulator-agnostic 的 service、message、action，用於 simulation control、entity management、state query/update 與 simulator information；Gazebo 已實作這些介面。[S22]
- **[已確認]** Gazebo simulation interfaces 涵蓋 reset、step、play/pause/stop、spawn、delete、state query；這對自動化測試與 deterministic replay 很有用。[S22]
- **[已確認]** Nav2 Gazebo odometry guide 要求模擬 odometry 提供 `nav_msgs/Odometry`、`odom→base_link` TF，並可提供 wheel `JointState`。[S23]
- **[已確認]** Nav2 setup guide 指出 Gazebo Classic 主要對應 Humble 與以前的 distribution，而 Gazebo（Harmonic 或更新）對應 Jazzy 或更新；實際仍應依 ROS distribution 的官方支援頁與套件狀態鎖定。[S12]
- **[推論／建議]** simulation 的目標不是只在 Gazebo 中「看見模型」，而是讓 simulated sensor、TF、odom、SLAM、costmap、Nav2 與 RViz 使用與實機接近的 message/frame 契約，之後才有 sim-to-real 價值。

### 10.2 Simulation milestone

1. **Model：** URDF/SDF 可載入，collision/inertial geometry 不明顯錯誤。
2. **Motion：** cmd_vel 或底盤 controller 可驅動，wheel joint 與 odometry 方向正確。
3. **Sensors：** simulated lidar/IMU/depth 發出標準 ROS 2 messages，`frame_id` 與 TF 正確。
4. **Time：** 對 `/clock`、`use_sim_time`、sensor timestamp、TF buffer 行為完成驗收。
5. **Navigation：** 先跑 map/localization，再跑 SLAM，再跑 local obstacle avoidance。
6. **Automation：** 可 reset world、spawn robot、固定起點、執行 goal、保存 logs/bags 並重跑。

### 10.3 待驗證

- **[待驗證]** 本機實際使用 Gazebo Harmonic、Gazebo Jetty 或其他版本，以及 `ros_gz_sim`／bridge 套件對應版本。
- **[待驗證]** 每個 sensor plugin 的 noise、update rate、latency、frame、QoS、clock behavior 是否接近實機。
- **[待驗證]** simulator reset 後是否清除所有 ROS node state、TF buffer、SLAM pose graph、Nav2 lifecycle state；不能只驗證 Gazebo world 視覺上回到原點。

## 11. 12 週學習 Roadmap（研究後的建議，不是官方課程排程）

| 週次 | 主題 | 實作產出 | Exit criteria |
|---|---|---|---|
| 1–2 | ROS 2 core | package、node、topic、service、action、parameter、launch、CLI 筆記 | 能從 ROS graph 追出一筆資料與一個 goal 的完整流向。[S01][S04] |
| 3 | QoS 與時間 | QoS 對照實驗、topic frequency/timestamp 檢查 | 能解釋 sensor data QoS 與資料收不到的原因。[S06] |
| 4 | TF2／REP-105 | `map→odom→base_link` demo、static/dynamic broadcaster | `tf2_echo`、`view_frames`、RViz 與 message frame 一致。[S05][S07][S08] |
| 5 | URDF/Xacro/RSP | 最小 AMR model、wheel/lidar/IMU frames | `robot_state_publisher` 正確發布 `/tf`／`/tf_static`。[S09][S10] |
| 6 | Sensor pipeline | LaserScan、PointCloud2、IMU、Odometry 契約表 | 每種 message 可查 type、rate、frame、QoS、下游 consumer。[S13][S24] |
| 7 | Odometry fusion | local EKF；必要時再做 global EKF | `odom→base_link` 連續，covariance 與輸入選擇可解釋。[S19][S20][S23] |
| 8 | SLAM mapping | SLAM Toolbox online mapping、保存 map/pose graph | `/map`、`map→odom`、loop closure、map save 可重現。[S14][S16][S17] |
| 9 | Localization | 已存 map + SLAM localization 或 AMCL 比較 | 初始 pose、重定位、漂移與跳變行為已記錄。[S14][S17] |
| 10 | Nav2 architecture | lifecycle、BT、planner/controller、static/local costmap | 可在已知定位下完成 goal、cancel、recovery 基本驗收。[S11][S15] |
| 11 | Nav2 sensor obstacle | obstacle/voxel/inflation、footprint、keepout/speed | 動態障礙能被感知、清除與避開；參數變更有測試紀錄。[S13][S15] |
| 12 | Gazebo integration | simulated AMR、sensor、odom、SLAM、Nav2、reset/replay | simulation 與實機資料契約差異已列出，且能自動重跑。[S12][S21][S22][S23] |

## 12. Capstone：AMR/AGV 最小可用驗收

**[推論／建議]** 以一台室內 2D mobile base 做以下端到端驗收；通過標準需依實機風險與任務需求補成可量測數值。

```text
1. 啟動後：所有 lifecycle/node 狀態可觀測，沒有 duplicated TF authority
2. Sensor：lidar/IMU/odom 的 type、rate、timestamp、frame、QoS 可記錄
3. TF：map→odom→base_link→sensor frames 完整、方向正確、時間可查
4. Localization：起點初始化、短期 odom 連續、全域修正不破壞 local control
5. Mapping：能建立可用 2D map，保存輸入 bag、參數與輸出地圖
6. Navigation：planner/controller/costmap 能到達 goal，動態障礙可避讓
7. Failure：TF timeout、sensor dropout、blocked path、cancel、急停／人工接管有明確結果
8. Simulation：同一組介面可在 Gazebo 重播，差異與限制有紀錄
```

### 必須留下的驗收證據

- ROS 2 distribution、OS、architecture、RMW/DDS 與所有關鍵 package 版本。
- URDF/Xacro、TF frame graph、sensor interface contract、Nav2/SLAM/EKF YAML。
- 每次實驗的起點、地圖、goal、速度限制、環境條件、bag/log、CPU/RAM 與結果。
- 正常、低 QoS／掉包、TF 延遲、輪子打滑、動態障礙、定位遺失與 simulation reset 的 failure record。

## 13. 版本、實作與安全邊界：明確待驗證清單

### 13.1 版本與套件

- **[待驗證]** 本工作區最後採用 Jazzy、Kilted、Lyrical 或其他 distribution；不要混用不同 distro 的 binary、source branch 與參數範例。
- **[待驗證]** ROS 2、Nav2、SLAM Toolbox、`robot_localization`、Gazebo／`ros_gz` 的 package version、release branch、ABI 與依賴。
- **[待驗證]** 研究採用的 Rolling docs 是否與目標 distro 完全一致；ROS 2 官方明確把 Rolling 標為 development version。[S02][S03]
- **[待驗證]** SLAM Toolbox serialized pose graph 是否可跨目前與目標版本直接使用；必要時以固定 container／source commit 保存可重現環境。[S17]

### 13.2 實機資料與演算法

- **[待驗證]** wheel radius、wheel separation、encoder polarity、slip、底盤運動學、最大速度／加速度。
- **[待驗證]** lidar/IMU/camera 的外參、時間同步、noise、covariance、遮擋與動態環境表現。
- **[待驗證]** map resolution、costmap resolution、inflation、footprint 與實體安全距離。
- **[待驗證]** localization、SLAM、EKF、Nav2 是否各自擁有正確且唯一的 TF/map authority。

### 13.3 安全與產品化

- **[待驗證]** 急停、硬體 watchdog、速度上限、碰撞防護、人工接管、電池／充電、失聯策略與安全 PLC。
- **[待驗證]** 本筆記只涵蓋 ROS 2 導航學習鏈；不能把通過 Gazebo 或 RViz 的結果宣稱為實機安全認證。

## 14. 來源使用方式

- 版本與安裝：先看 [S01]、[S02]、[S03]，再改看目標 distribution 的固定文件。
- TF／frame：先看 [S05]、[S07]、[S08]，再對照 [S10]、[S11]、[S20] 的實際 authority。
- robot model：先看 [S09]、[S10]、[S25]，再進入 Gazebo [S21]、[S23]。
- sensor：先看 [S06]、[S13]、[S24]，再以實際 driver 的 topic/QoS/時間量測取代猜測。
- SLAM／Nav2：先看 [S14]、[S16]、[S17]、[S18]，再依目標 distro 固定參數與測試資料。
- sensor fusion：先看 [S19]、[S20]、[S05]，再用 covariance、時間與 frame 的實驗結果調整。

---

**研究結論：** ROS 2 AMR/AGV 的學習主線應從「可觀測的資料與 frame 契約」開始，依序建立 odometry、全域 map/localization、costmap 與 Nav2 控制，最後才把 Gazebo simulation 與實機硬體差異納入驗收。所有版本、參數、感測器校正、底盤運動學與安全行為都必須在目標環境中另行驗證。
