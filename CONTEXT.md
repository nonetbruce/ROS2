# ROS 2／AMR・AGV 學習 Context

這個 context 定義本 workspace 的學習目標、角色定位與文件分層方式，讓後續 ROS 2、底盤、定位與導航內容使用一致的語言。

## Learning direction

**韌體 → ROS 2 系統整合工程師**：以既有韌體與底層控制能力為起點，學會把 MCU、底盤、感測器與 ROS 2 資料鏈整合起來，再延伸到定位、SLAM 與 Nav2 應用。
_Avoid_: 一開始以 SLAM 演算法研究者或只會套用 Nav2 參數為主要目標

**分階段學習文件**：每個學習目標擁有獨立文件、實作任務與驗收標準；總覽文件只負責說明依賴關係與學習順序。
_Avoid_: 把韌體、ROS 2 core、Sensor Fusion、SLAM 與 Nav2 混成一份無法逐階段驗收的課本

**第一階段交付目標**：先完成 MCU／底盤資料鏈到 ROS 2 的最小閉環，包括 `cmd_vel`、wheel state、odometry 與 `odom → base_link`；SLAM 與 Nav2 等待底層資料鏈可觀測且可回放後再開始。
_Avoid_: 以 RViz 能送出一次導航目標，作為韌體與 ROS 2 已完成整合的判定

**第一階段 odometry ownership**：MCU 提供 encoder ticks、wheel velocity 與 MCU timestamp；ROS 2 負責根據 wheel feedback 計算 odometry，並且是唯一發布 `odom → base_link` 的來源。
_Avoid_: MCU 與 ROS 2 同時發布同一條 odometry TF，或在尚未定義資料責任前直接接入 SLAM／Nav2

**ROS 2 邊界資料合約**：ROS 2 對外優先使用標準 message；MCU 與 driver 之間可使用自訂 transport protocol，並保留 sequence、timestamp、unit、status、CRC 與 version 等可觀測資訊。
_Avoid_: 讓自訂 MCU 封包格式直接滲透到 SLAM／Nav2，或只傳數值而沒有時間、單位與錯誤狀態

**Simulation／mock-first**：目前學習以數學模型、mock MCU、synthetic sensor data、rosbag 與模擬器驗證概念，不以實體 MCU、UART、CAN、馬達或感測器接通作為完成條件。
_Avoid_: 因為尚未接上實體硬體，就延後 protocol、odometry、TF、fusion 與故障分析的學習

**第一份專題語言路徑**：Python／NumPy 用於運動模型、封包實驗與故障注入；C++／`rclcpp` 用於 ROS 2 mock driver、protocol parser 與標準 message 發布。
_Avoid_: 一開始只複製 Python 範例而沒有建立可銜接韌體與 ROS 2 driver 的 C++ 能力

**時間模型**：第一份專題同時保留 MCU monotonic measurement timestamp 與 ROS receive time，並把 clock offset、clock drift、transport delay 與 jitter 視為可注入的資料品質因素。
_Avoid_: 只使用 ROS 收到資料的時間，或把所有時間誤差都歸類成 odometry 演算法問題

**Mock driver 分層**：運動模型、protocol library、mock transport 與 ROS 2 driver 是不同責任；ROS 2 node 不直接承擔所有封包編解碼與故障注入。
_Avoid_: 將運動學、封包格式、傳輸錯誤與 ROS 2 callback 寫在同一個不可獨立測試的節點中

**完整學習範圍**：第一階段從 firmware-to-ROS 2 base pipeline 開始，但最終必須理解 ROS 2 Core、TF2／URDF、Sensor Fusion、SLAM Toolbox、Nav2 與 AMR／AGV 應用整合。
_Avoid_: 把第一階段的 mock driver 誤當成整個學習 roadmap，或只學會啟動 SLAM／Nav2 而不理解底層資料鏈

**演算法學習深度**：核心演算法以簡化模型自行實作；正式 ROS 2 套件以整合、觀測、參數理解與故障診斷為主；不重寫完整 SLAM Toolbox 或 Nav2。
_Avoid_: 只複製套件設定，或把完整重寫大型框架誤當成理解框架的必要條件

**學習文件完成標準**：每份文件都必須包含問題定義、必要理論、簡化模型或演算法、ROS 2 整合、故障注入、理解問題與下一階段前置條件。
_Avoid_: 只有閱讀清單、安裝步驟或一次成功畫面，卻沒有可驗證的理解與失效案例

**學習節奏**：Roadmap 以每週約 6～8 小時設計，分配給理論、Python／C++／ROS 2 實作，以及故障驗證與複習；時間不足時延長週期，不刪除驗收內容。
_Avoid_: 為了維持固定週數而跳過底層理論、失效案例或理解驗收

**ros2_control 的階段定位**：第一階段要理解 `ros2_control`、hardware interface、controller 與 MCU driver 的責任關係，但不要求重寫或完整配置 `ros2_control` 才能通過 mock pipeline 驗收。
_Avoid_: 把 `ros2_control` 當成第一個 mock 專題的必要阻塞條件，或完全跳過它與韌體整合的介面語意

**學習依賴順序**：先完成 ROS 2 Core／TF2／URDF，再處理 Sensor Pipeline、校正與時間，接著學 Sensor Fusion，之後進入 SLAM Toolbox，最後進入 Nav2。
_Avoid_: 在尚未理解 frame、timestamp、odometry 與 covariance 前，直接以 SLAM 或 Nav2 參數調整作為主要學習方式

**SLAM 第一階段範圍**：先以 2D LiDAR、differential-drive、室內靜態／半靜態環境與 SLAM Toolbox 建立 2D mapping／localization 能力；3D LiDAR、VIO、多樓層與多機器人列為後續延伸。
_Avoid_: 在 2D frame、scan matching、pose graph 與 map／odom 語意尚未穩定前，同時展開 3D、視覺與多機器人 SLAM

**Nav2 第一階段範圍**：先以單機器人、已知地圖、定位與點到點導航為主；動態障礙、recovery、waypoint／dock／elevator、任務流程與 fleet integration 列為後續階段。
_Avoid_: 在 planner、controller、costmap 與 localization 責任尚未清楚前，直接把任務管理或車隊調度問題混入導航學習

**量化驗收**：每份學習文件除功能結果外，必須記錄資料品質、延遲、錯誤率、估計誤差、漂移或導航成功率等可比較 metrics，並保留可重跑的 regression record。
_Avoid_: 只用 RViz 畫面、一次成功啟動或主觀感覺判斷系統已學會或已改善
