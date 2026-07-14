# MCU Firmware 工程師的 ROS 2 入門與學習 Roadmap

## 1. 文件目的

本文件整理給具備 MCU Firmware 經驗、但尚未接觸 ROS 2 的工程師，作為入門、實作與後續查閱的學習指南。

適用背景：

- 熟悉 C / C++
- 有 MCU、RTOS、Interrupt、Timer、PWM 經驗
- 熟悉 UART、CAN、SPI、I2C、BLE 等通訊
- 有 Sensor、Motor、Encoder 或硬體除錯經驗
- 尚未接觸 Linux Application Development、ROS 2 或機器人軟體架構

核心目標：

> 從 MCU 即時控制端，逐步延伸到 Linux 上的 ROS 2 系統整合、模擬、硬體介接與機器人應用。

---

# 2. ROS 2 是什麼

ROS 2，全名為 Robot Operating System 2，是一套用來開發機器人系統的開源軟體框架與通訊中介層。

ROS 2 並不是 Linux 這類真正的作業系統，而是提供一套標準架構，讓機器人中的不同軟體與硬體模組能夠互相溝通。

典型機器人系統可能包含：

- LiDAR
- Camera
- IMU
- Motor Controller
- Encoder
- SLAM
- Navigation
- UI
- Remote Control
- Cloud Service

ROS 2 會將這些模組拆分成不同的 Node，透過 Topic、Service、Action 等方式交換資料。

```text
LiDAR Node
    ↓ /scan
SLAM Node
    ↓ map / pose
Navigation Node
    ↓ /cmd_vel
Motor Driver Node
    ↓ UART / CAN
MCU Firmware
    ↓
Motor / Encoder
```

---

# 3. ROS 2 常用開發語言

ROS 2 在 Linux 上最常使用兩種語言：

## 3.1 C++

主要 Client Library：

```text
rclcpp
```

適合：

- 硬體介面
- 馬達控制
- LiDAR Driver
- Navigation
- SLAM
- 高頻感測資料
- 高效能處理
- 低延遲系統

對 MCU Firmware 工程師而言，C++ 應作為主要學習語言。

---

## 3.2 Python

主要 Client Library：

```text
rclpy
```

適合：

- 快速原型
- 測試工具
- 自動化腳本
- 任務流程
- AI 模型整合
- 資料分析
- Demo

建議定位：

```text
C++：主力
Python：輔助
```

---

# 4. MCU Firmware 與 ROS 2 的關係

典型架構：

```text
Linux / ROS 2
├── Navigation
├── SLAM
├── Sensor Fusion
├── User Interface
├── Task Planning
└── Hardware Driver
        │
        │ UART / CAN / Ethernet / USB
        ▼
MCU Firmware
├── Motor Control
├── Encoder Capture
├── PWM
├── ADC
├── Hardware Protection
├── Watchdog
└── Real-time Control
```

Linux / ROS 2 比較適合：

- 系統整合
- 高階演算法
- 多節點通訊
- UI
- 規劃
- 資料記錄
- 遠端控制

MCU 比較適合：

- 即時控制
- Motor PWM
- Encoder
- Current Protection
- Emergency Stop
- Hardware Watchdog
- Low-level Protocol

---

# 5. 你已具備的優勢

MCU Firmware 背景通常已具備：

- C / C++
- State Machine
- Interrupt
- Timer
- RTOS
- Peripheral Driver
- UART / CAN / SPI / I2C
- Packet Protocol
- Debugging
- Hardware Failure Analysis
- Watchdog
- Memory Constraint Awareness
- Timing Awareness

這些能力可以直接轉移到：

- ROS 2 Driver Node
- Hardware Interface
- Serial / CAN Bridge
- ros2_control
- micro-ROS
- Sensor Driver
- Motor Driver
- Diagnostics
- Embedded Robotics

主要需要補足：

```text
Linux
Modern C++
CMake
ROS 2
Robot Coordinate System
URDF
TF
Simulation
Navigation
```

---

# 6. 建議學習環境

## 6.1 推薦版本

穩定入門環境：

```text
Ubuntu 24.04
ROS 2 Jazzy
Gazebo Harmonic
C++ 為主
Python 為輔
```

---

## 6.2 不建議一開始做的事

初期先不要：

- 從 ROS 2 Source Code 全部自行編譯
- 深入修改 DDS
- 一開始就上 micro-ROS
- 一開始就碰多機器人
- 一開始就研究 Real-time Linux
- 一開始就研究大型 SLAM
- 一開始就用 Docker 解決所有問題
- 一開始就處理跨網路 DDS Discovery

---

# 7. macOS 是否可以運行 ROS 2

可以，但不建議直接使用原生 macOS 作為第一套 ROS 2 開發環境。

## 7.1 macOS 原生安裝

優點：

- 直接使用 Mac
- 可開發基本 Node
- 可練習 Topic、Service、Action
- 可使用 C++ / Python

缺點：

- 很多教學以 Ubuntu 為主
- 套件相容性較差
- Gazebo、RViz、OpenGL 可能遇到問題
- USB、Serial、CAN 環境與 Linux 不同
- 部分套件需要自行編譯

適合：

- 已熟悉 ROS 2
- 只做部分程式開發
- 不依賴大量硬體與模擬

---

## 7.2 Mac 上使用 Ubuntu VM

建議工具：

- Parallels
- UTM
- VMware Fusion

架構：

```text
macOS
└── Ubuntu VM
    ├── ROS 2
    ├── RViz
    ├── Gazebo
    ├── C++
    └── USB / UART
```

Apple Silicon：

```text
M1 / M2 / M3 / M4 / M5
→ Ubuntu ARM64
→ ROS 2 ARM64
```

Intel Mac：

```text
Intel Mac
→ Ubuntu x86_64
→ ROS 2 amd64
```

建議 VM 規格：

```text
CPU：4 Core 以上
RAM：8 GB 以上
Disk：60 GB 以上
Host RAM：16 GB 以上較佳
```

---

## 7.3 Docker

適合：

- ROS 2 Build
- CI
- 自動測試
- Headless Node
- Package 開發
- 可重現環境

初期不適合：

- Gazebo GUI
- RViz
- USB
- UART
- CAN
- DDS Network Debug
- X11 / Wayland 顯示

---

# 8. 使用 VPS 學 ROS 2

VPS 很適合學習 ROS 2 核心，但不適合作為唯一開發環境。

## 8.1 VPS 適合的工作

- Linux 基礎
- C++
- CMake
- colcon
- ROS 2 Package
- Node
- Topic
- Service
- Action
- Parameter
- Launch
- QoS
- Custom Message
- Unit Test
- CI/CD
- rosbag
- Headless Simulation

開發方式：

```text
Mac
└── VS Code Remote SSH
        ↓
Ubuntu VPS
├── ROS 2
├── C++
├── Python
├── Git
└── colcon
```

---

## 8.2 VPS 的限制

一般 VPS 通常沒有：

- USB Port
- UART
- CAN
- ST-Link
- J-Link
- LiDAR
- IMU
- GPU
- 本地 GUI

因此無法直接接本地 MCU。

---

## 8.3 VPS 與 MCU 的問題

MCU 連接在 Mac 時，VPS 不會直接看到：

```text
/dev/ttyUSB0
/dev/ttyACM0
USB-to-CAN
ST-Link
J-Link
```

理論上可透過：

```text
MCU
 ↓ USB
Mac Serial Bridge
 ↓ TCP / VPN
VPS ROS 2 Node
```

但會增加：

- 網路延遲
- 斷線
- NAT
- VPN
- Packet Reconnect
- Security
- Timing Uncertainty

不適合即時馬達控制。

---

## 8.4 DDS 跨網路注意事項

ROS 2 通常使用 DDS。

DDS Discovery 在區域網路內比較容易，但 VPS 與 Mac 之間通常隔著：

- NAT
- Firewall
- Cloud Security Group
- Public Internet

Mac 與 VPS 上的 ROS 2 Node 不一定能自動發現彼此。

可行方案：

- 所有 Node 都放在 VPS
- 建立 Tailscale / WireGuard / ZeroTier
- 使用 Fast DDS Discovery Server
- 使用特定 ROS 2 Router / Bridge

初學階段建議：

> 所有 ROS 2 Node 先集中在同一台 VPS，避免一開始處理跨網路 DDS。

---

## 8.5 VPS 規格建議

### 純基礎學習

```text
2 vCPU
4 GB RAM
40 GB SSD
Ubuntu 24.04
```

### 較舒適配置

```text
4 vCPU
8 GB RAM
80 GB SSD
Ubuntu 24.04
```

### 大型模擬

```text
8 vCPU 以上
16～32 GB RAM
NVIDIA GPU
100 GB 以上 SSD
```

大型 GPU VPS 成本通常較高，未必比本機 Ubuntu 電腦划算。

---

# 9. 推薦的混合開發方式

```text
Mac
├── VS Code
├── SSH
├── Git
├── Documentation
│
├── VPS
│   ├── Linux
│   ├── ROS 2 Core
│   ├── Build
│   ├── Test
│   └── CI
│
└── Ubuntu VM / Ubuntu PC
    ├── RViz
    ├── Gazebo GUI
    ├── USB
    ├── UART
    ├── CAN
    ├── ST-Link
    ├── J-Link
    └── MCU
```

建議分工：

| 環境 | 適合用途 |
|---|---|
| macOS | 文件、VS Code、SSH、Git |
| VPS | ROS 2 核心、Build、Test、CI |
| Ubuntu VM | RViz、Gazebo、初步硬體測試 |
| 實體 Ubuntu PC | LiDAR、Camera、CAN、MCU、完整機器人 |

---

# 10. 16 週 ROS 2 Roadmap

## Phase 0：環境與 Linux

時間：

```text
第 1 週
```

學習：

- Ubuntu 基本操作
- Terminal
- apt
- SSH
- Process
- Device
- ROS 2 安裝
- ROS 2 CLI

常用 Linux 指令：

```bash
pwd
ls
cd
mkdir
cp
mv
rm
grep
find
ps
top
kill
chmod
apt
systemctl
dmesg
journalctl
ip
ping
ssh
```

MCU 整合常用：

```bash
ls /dev/ttyUSB*
ls /dev/ttyACM*
lsusb
dmesg -w
stty
screen
minicom
candump
cansend
```

驗收：

```bash
ros2 run turtlesim turtlesim_node
ros2 run turtlesim turtle_teleop_key
ros2 node list
ros2 topic list
ros2 topic echo /turtle1/pose
```

---

## Phase 1：Modern C++ 與 Linux Application

時間：

```text
第 2～3 週
```

必學：

- Class
- Constructor / Destructor
- Inheritance
- Virtual Function
- Namespace
- Template 基礎
- Lambda
- auto
- std::vector
- std::string
- std::map
- std::optional
- std::chrono
- std::thread
- std::mutex
- std::condition_variable
- std::shared_ptr
- std::unique_ptr
- std::function
- std::bind

Linux Application：

- File Descriptor
- Serial Port
- Socket
- Thread
- Mutex
- Signal
- Blocking I/O
- Non-blocking I/O

Build System：

```text
g++
CMake
Make
ament_cmake
colcon
package.xml
```

練習專案：

```text
serial_reader
├── main.cpp
├── serial_port.cpp
├── serial_port.hpp
└── CMakeLists.txt
```

功能：

- 開啟 Serial Port
- 設定 Baud Rate
- 接收 Packet
- 驗證 Header
- 驗證 Length
- 驗證 CRC
- Parse Struct
- 印出 Timestamp

---

## Phase 2：ROS 2 核心

時間：

```text
第 4～6 週
```

### Node

一個 Node 通常負責單一功能：

```text
camera_node
lidar_node
motor_driver
localization_node
```

### Topic

適合持續資料流：

```text
/scan
/imu/data
/camera/image
/cmd_vel
/odom
```

模式：

```text
Publisher → Topic → Subscriber
```

### Service

適合短時間 Request / Response：

```text
/reset_encoder
/enable_motor
/get_firmware_version
```

### Action

適合長時間任務：

```text
/move_to_position
/calibrate_motor
/navigate_to_pose
```

具備：

- Goal
- Feedback
- Result
- Cancel

### Parameter

適合執行設定：

```yaml
serial_port: /dev/ttyUSB0
baud_rate: 115200
publish_rate: 50
max_speed: 0.5
```

---

## Phase 3：QoS、Executor 與 Callback

時間：

```text
第 6 週
```

QoS 必學：

- Reliable
- Best Effort
- Volatile
- Transient Local
- History
- Queue Depth
- Deadline
- Lifespan
- Liveliness

典型使用：

```text
Camera / LiDAR
→ Best Effort
→ 小 Queue
→ 優先低延遲

Configuration
→ Reliable
→ Transient Local

Motor Command
→ Reliable 或 Best Effort 視設計而定
→ 必須有 Command Timeout
```

Executor：

- SingleThreadedExecutor
- MultiThreadedExecutor
- Callback Group
- Mutually Exclusive
- Reentrant

避免：

```cpp
void callback()
{
    sleep(5);
}
```

避免在 Callback 中執行長時間阻塞工作。

---

## Phase 4：Package、Launch 與 Interface

時間：

```text
第 7 週
```

Workspace：

```text
robot_ws/
├── src/
│   ├── robot_interfaces/
│   ├── motor_driver/
│   ├── sensor_driver/
│   ├── robot_bringup/
│   └── robot_description/
├── build/
├── install/
└── log/
```

建議分工：

```text
robot_interfaces
→ msg / srv / action

motor_driver
→ UART / CAN / MCU

robot_bringup
→ launch / yaml

robot_description
→ URDF / Xacro
```

驗收：

```bash
ros2 launch robot_bringup robot.launch.py
```

---

## Phase 5：機器人基礎

時間：

```text
第 8～9 週
```

必學：

- Coordinate Frame
- TF2
- URDF
- Xacro
- Joint
- Link
- Odometry
- Differential Drive
- Forward Kinematics
- Encoder Tick
- Wheel Radius
- Wheel Separation

常見 Frame：

```text
map
odom
base_link
base_footprint
laser
camera_link
imu_link
```

常見 TF Tree：

```text
map
 ↓
odom
 ↓
base_link
 ↓
sensor
```

常見 Message：

```text
geometry_msgs/Twist
geometry_msgs/Pose
sensor_msgs/Imu
sensor_msgs/LaserScan
sensor_msgs/JointState
nav_msgs/Odometry
nav_msgs/Path
```

---

## Phase 6：Gazebo 模擬

時間：

```text
第 10 週
```

學習：

- Gazebo World
- Spawn Robot
- Differential Drive
- Simulated LiDAR
- Simulated IMU
- ROS-Gazebo Bridge
- RViz

資料流：

```text
Keyboard
 ↓
/cmd_vel
 ↓
Gazebo Robot
 ↓
/odom
/scan
/joint_states
 ↓
RViz
```

---

## Phase 7：ROS 2 與 MCU 整合

時間：

```text
第 11～12 週
```

建議架構：

```text
ROS 2 Linux
┌──────────────────────────┐
│ base_driver_node         │
│                          │
│ Sub: /cmd_vel            │
│ Pub: /odom               │
│ Pub: /joint_states       │
│ Pub: /diagnostics        │
└────────────┬─────────────┘
             │ UART / CAN
┌────────────▼─────────────┐
│ MCU Firmware             │
│                          │
│ Velocity Control         │
│ PID                      │
│ Encoder                  │
│ Protection               │
│ Watchdog                 │
└──────────────────────────┘
```

Linux 端：

- ROS 2 Node
- Serial / CAN Driver
- Packet Encode / Decode
- Unit Conversion
- Timestamp
- Diagnostics
- Reconnect
- Command Timeout

MCU 端：

- Motor Control
- PWM
- Encoder
- Current Protection
- Temperature Protection
- Watchdog
- Emergency Stop
- Fail-safe

建議 Command：

Linux → MCU：

```text
SET_VELOCITY
ENABLE_MOTOR
DISABLE_MOTOR
RESET_ENCODER
GET_VERSION
HEARTBEAT
```

MCU → Linux：

```text
ENCODER_STATE
MOTOR_STATE
FAULT_STATE
FW_VERSION
HEARTBEAT_ACK
```

Packet 建議欄位：

```text
Header
Protocol Version
Message ID
Sequence
Payload Length
Timestamp / Tick
Payload
CRC
```

必做保護：

- ROS Command Timeout
- Communication Watchdog
- CRC
- Sequence Check
- Duplicate Packet Handling
- Malformed Packet Handling
- Emergency Stop
- Linux Process Crash Fail-safe

---

## Phase 8：ros2_control

時間：

```text
第 13 週
```

架構：

```text
ROS Application
      ↓
Controller Manager
      ↓
Controller
      ↓
Hardware Interface
      ↓
UART / CAN / EtherCAT
      ↓
MCU / Motor Driver
```

學習：

- Controller Manager
- SystemInterface
- SensorInterface
- ActuatorInterface
- State Interface
- Command Interface
- Lifecycle
- pluginlib
- joint_state_broadcaster
- diff_drive_controller

目標：

```text
custom_hardware_interface
        +
diff_drive_controller
        +
joint_state_broadcaster
```

---

## Phase 9：micro-ROS

時間：

```text
第 14 週
```

架構：

```text
ROS 2 Linux
    │
micro-ROS Agent
    │ UART / UDP / Ethernet
    │
micro-ROS Client
    │
RTOS / MCU
```

適合：

- MCU 直接作為 ROS 2 Node
- MCU 具有多個 Publisher / Subscriber
- MCU 資源足夠
- 團隊可維護 micro-ROS Toolchain

不一定適合：

- MCU RAM / Flash 很小
- 現有 Protocol 已穩定
- 僅有少量 Command / Telemetry
- 產品穩定性與認證優先
- Hard Real-time Control 不可依賴 ROS 通訊

原則：

> micro-ROS 不一定比自訂 UART / CAN Protocol 更好，需依產品架構決定。

---

## Phase 10：專業方向

時間：

```text
第 15～16 週以後
```

### 路線 A：AMR / AGV

- LiDAR
- Odometry
- TF
- robot_localization
- SLAM Toolbox
- Nav2
- Costmap
- Planner
- Controller
- Behavior Tree

### 路線 B：機械手臂

- URDF
- ros2_control
- MoveIt 2
- Forward Kinematics
- Inverse Kinematics
- Trajectory
- Gripper
- Collision Planning

### 路線 C：感測器與硬體整合

- Camera Driver
- LiDAR Driver
- IMU Driver
- CAN
- EtherCAT
- Hardware Timestamp
- Time Synchronization
- Diagnostics
- Lifecycle Node

### 路線 D：ROS 2 Middleware

- DDS
- QoS
- Discovery
- ROS Domain
- Composition
- Intra-process Communication
- Zero-copy
- PREEMPT_RT
- SROS 2
- Tracing
- Profiling

---

# 11. 推薦實作專案

## Project 1：MCU Sensor Bridge

```text
MCU
├── ADC
├── IMU
└── UART
        ↓
ROS 2 sensor_bridge
├── /sensor/raw
├── /imu/data
├── Parameters
├── Diagnostics
└── Reconnect
```

驗收：

- Serial 斷線可重連
- CRC 錯誤統計
- Baud Rate 可設定
- Timestamp 正確
- 有單元測試
- 有 Launch File

---

## Project 2：ROS 2 Motor Controller

```text
/cmd_vel
    ↓
ROS 2 base_driver
    ↓ UART / CAN
MCU Motor Controller
    ↓
Encoder Feedback
    ↓
/odom
/joint_states
```

驗收：

- Command Timeout 自動停車
- MCU Watchdog
- Encoder Odometry
- TF 正確
- RViz 可視化
- Launch 一鍵啟動
- Fault 可回報

---

## Project 3：模擬與實機共用介面

```text
ROS 2 Application
        │
        ├── Gazebo Simulated Hardware
        │
        └── Real MCU Hardware
```

共用介面：

```text
/cmd_vel
/odom
/joint_states
/scan
```

目標：

- 相同上層 Node
- 可替換模擬與實機
- 使用 ros2_control
- Hardware Abstraction 清楚

---

# 12. 建議每週投入時間

```text
平日：每天 45～60 分鐘
週末：3～4 小時
每週：約 7～9 小時
```

建議比例：

```text
20% 閱讀
30% 跟著教學
50% 自己實作
```

---

# 13. 第一階段不要學的內容

暫時跳過：

- DDS 原始 API
- 自訂 RMW
- ROS 2 Source Build
- Kubernetes
- 多機器人
- Real-time Linux 深度優化
- 複雜 SLAM 數學
- 大型 AI Vision
- micro-ROS Custom Transport
- ROS 1 Migration
- 大型分散式部署

---

# 14. 最適合 MCU FW 工程師的主線

```text
Ubuntu / Linux
    ↓
Modern C++
    ↓
CMake / colcon
    ↓
ROS 2 rclcpp
    ↓
Node / Topic / Service / Action
    ↓
QoS / Executor
    ↓
Launch / Parameter / Interface
    ↓
TF / URDF / Odometry
    ↓
Gazebo / RViz
    ↓
UART / CAN 接 MCU
    ↓
ros2_control
    ↓
Nav2 / SLAM
    ↓
micro-ROS
```

---

# 15. 建議第一個明確目標

不要把目標設定為：

```text
學完 ROS 2
```

建議設定為：

> 在 12 週內，完成 ROS 2 Linux 主機透過 UART 或 CAN 控制 MCU 雙馬達、接收 Encoder、發布 Odometry，並在 RViz 顯示的完整系統。

完成後，你將具備：

- ROS 2 Node 開發
- Linux Hardware I/O
- UART / CAN 整合
- MCU Protocol Design
- TF
- Odometry
- RViz
- Fault Handling
- System Integration

這會比單純完成 Turtlesim 教學更具實務價值。

---

# 16. 學習進度追蹤

## 基礎環境

- [ ] 安裝 Ubuntu 24.04
- [ ] 安裝 ROS 2 Jazzy
- [ ] 熟悉 Linux Terminal
- [ ] 熟悉 SSH
- [ ] 使用 VS Code Remote SSH
- [ ] 完成 Turtlesim

## C++ 與 Build

- [ ] 熟悉 Modern C++
- [ ] 熟悉 Smart Pointer
- [ ] 熟悉 Thread / Mutex
- [ ] 熟悉 CMake
- [ ] 熟悉 colcon
- [ ] 完成 Linux Serial Reader

## ROS 2 核心

- [ ] Node
- [ ] Publisher
- [ ] Subscriber
- [ ] Service
- [ ] Action
- [ ] Parameter
- [ ] Launch
- [ ] Custom Interface
- [ ] QoS
- [ ] Executor

## 機器人基礎

- [ ] TF2
- [ ] URDF
- [ ] Xacro
- [ ] Joint
- [ ] Odometry
- [ ] Differential Drive
- [ ] RViz
- [ ] Gazebo

## MCU 整合

- [ ] UART Bridge
- [ ] CAN Bridge
- [ ] Packet CRC
- [ ] Sequence Check
- [ ] Reconnect
- [ ] Watchdog
- [ ] Command Timeout
- [ ] Fault Reporting

## 進階

- [ ] ros2_control
- [ ] micro-ROS
- [ ] SLAM Toolbox
- [ ] Nav2
- [ ] Diagnostics
- [ ] rosbag
- [ ] CI/CD

---

# 17. 個人筆記區

## 學習日期

```text
開始日期：
預計完成日期：
每週投入時間：
主要開發環境：
```

## 目前進度

```text
目前階段：
已完成：
遇到問題：
下一步：
```

## 實作紀錄

```text
專案名稱：
硬體平台：
MCU：
通訊介面：
ROS 2 版本：
Ubuntu 版本：
目前成果：
已知問題：
```

## 待研究主題

- [ ] 
- [ ] 
- [ ] 

---

# 18. 版本紀錄

| 日期 | 版本 | 修改內容 |
|---|---|---|
| 2026-07-14 | v1.0 | 建立 MCU Firmware 工程師 ROS 2 學習 Roadmap |
