# ROS 2 環境重建與學習啟動計畫

> 建立日期：2026-07-14  
> 適用主機：Apple M4 Mac + UTM  𑁋 以 Ubuntu ARM64 VM 作為 ROS 2 主環境  
> 主線版本：Ubuntu 24.04 LTS + ROS 2 Jazzy + Gazebo Harmonic  
> 目前狀態：Apple M4／16 GB RAM；第一版不接硬體；VM 放外接碟；Ubuntu 與 ROS 2 Jazzy 已完成安裝，準備進入 ROS 2 基礎驗收與 Docker 階段

## 1. 先看結論

建議依照以下順序建立環境：

```text
確認 Mac 架構、磁碟空間與外接碟
  ↓
確認舊 UTM VM 可刪除
  ↓
重新安裝 UTM App
  ↓
建立全新的 Ubuntu 24.04 VM
  ↓
完成 Ubuntu 更新、網路、剪貼簿與共享資料夾
  ↓
安裝 Git、C++、CMake、VS Code Remote／SSH 工具
  ↓
原生安裝 ROS 2 Jazzy Desktop
  ↓
用 turtlesim、talker/listener、colcon 完成第一輪驗收
  ↓
安裝 Docker Engine
  ↓
用 Docker 建立可重現的 ROS 2 測試環境
  ↓
開始 16 週核心學習 Roadmap
```

第一個可工作的 ROS 2 環境不以 Docker 為入口。RViz、Gazebo 與 DDS 除錯先在 Ubuntu VM 原生環境完成；Docker 放在第二階段，用於固定版本、重建環境、CI 與 headless 測試。第一版不處理 USB／UART／CAN。

## 2. 已確認、建議與待確認

### 2.1 已確認

- 工作區是 `/Volumes/Boyu_128/ROS2`。
- 工作區已有兩份 MCU Firmware 轉 ROS 2 Roadmap。
- 既有 Roadmap 的主線是 Ubuntu 24.04、ROS 2 Jazzy、Gazebo Harmonic。
- 官方 ROS 2 Jazzy 文件支援 Ubuntu 24.04 的 64-bit x86 與 64-bit ARM。
- 官方 Docker 文件支援 Ubuntu 24.04 的 amd64 與 arm64。
- UTM 官方文件說明，直接以新版本覆蓋既有 UTM App 時，虛擬機會保留；本次舊 VM 不需保留，且第一版不做硬體 passthrough。

### 2.2 本計畫的建議

- 本機為 Apple M4：固定使用 Ubuntu 24.04 ARM64，Ubuntu 內預期顯示 `aarch64`；UTM 使用 Apple Virtualization，優先 GUI／Gazebo 效能。
- VM 放在 `/Volumes/Boyu_128/VM/ROS2-Jazzy-Ubuntu2404.utm`，配置 4 vCPU、8 GB RAM、70 GB 動態磁碟。
- ROS 2 先用官方 apt binary package，暫不從 source build。
- Docker 使用 Ubuntu 內的 Docker Engine，不先在 macOS 裝 Docker Desktop。

### 2.3 尚待確認

主機、VM 與 ROS 2 基礎環境已確認；後續只需要確認外接碟仍有足夠空間：

- Mac 為 Apple M4／Apple Silicon。
- Mac 記憶體為 16 GB；系統碟約 26 GB 可用。
- `/Volumes/Boyu_128` 約 109 GiB 可用，作為 VM 存放位置。
- 第一版不接 MCU、USB-UART 或 CAN。

Ubuntu VM 內已驗收：

- `uname -m`：`aarch64`。
- Ubuntu：`24.04.4 LTS (Noble Numbat)`。
- 記憶體：總計約 7.7 GiB，可用約 6.6 GiB，Swap 4 GiB。
- 根磁碟：68 GiB，已使用 16%，可用約 54 GiB。
- 網路：`enp0s1` 已啟用，IPv4 `192.168.64.10/24`。
- Git：`2.43.0`；g++：`13.3.0`；CMake：`3.28.3`。
- ROS 2：`jazzy`；`ros2 --help` 可正常執行。

可在 macOS Terminal 執行：

```bash
system_profiler SPHardwareDataType | egrep 'Chip|Memory'
df -h /Volumes/Boyu_128
df -h /
```

判讀：

| 項目 | 已確認設定 |
|---|---|
| Mac | Apple M4 |
| Ubuntu／UTM | Ubuntu 24.04 ARM64；Apple Virtualization |
| Ubuntu 內架構 | 預期為 `aarch64` |

## 3. 執行前準備

### 3.1 檔案與容量

- [ ] 外接碟或其他位置已有重要檔案備份；舊 UTM VM 不列入保留範圍。
- [ ] 外接碟至少保留 80～100 GiB 可用空間；VM、ISO、Docker image 會持續占用容量。
- [ ] 準備一個只放 ROS 2 的 VM 名稱，例如 `ROS2-Jazzy-Ubuntu2404`。
- [ ] 準備一個 VM 內的工作區：`~/ros2_ws`。
- [ ] 準備一個 host／guest 交換資料夾，例如 `~/ROS2-Share`。

### 3.2 不要先做的事

- 確認舊 UTM VM 不需保留後，才刪除舊 VM；不要誤刪新的 Ubuntu VM。
- 不要同時安裝 ROS 2 Jazzy、Humble、Rolling 並寫入同一個 `.bashrc`。
- 不要把工作區完全放在 UTM 共享資料夾中；ROS 2 build、symlink 與權限在共享掛載點上可能較慢或出錯。
- 不要用 Docker 取代第一輪 Ubuntu、Linux、ROS 2 CLI 基礎學習。
- 不要一開始安裝 ROS 2 source build、micro-ROS、Nav2 全套與硬體驅動。

## 4. 第 1 階段：確認舊資料並重裝 UTM

### 4.1 確認舊 VM 可清除

1. 若重新安裝後 UTM 顯示舊 VM，確認舊 VM 內沒有需要保留的檔案、帳號、金鑰或設定。
2. 正常關閉舊 VM，不要只關閉視窗或強制停止。
3. 在 UTM 中刪除舊 VM，並確認選項是刪除 VM 及其資料。
4. 目前只讀檢查未在 `/Volumes/Boyu_128` 或 UTM 標準 Documents 位置找到 `.utm` VM，因此預期可直接安裝新 UTM。

### 4.2 重裝 UTM

建議流程：

1. 確認沒有需要保留的 UTM VM；若安裝後出現舊 VM，依 4.1 刪除。
2. 完全退出 UTM。
3. 從 [UTM macOS 官方安裝頁](https://docs.getutm.app/installation/macos/) 取得 Mac App Store 版或 GitHub stable 版。
4. 若使用 DMG，將新版 UTM 覆蓋到 `/Applications`。
5. 重新開啟 UTM，確認可建立空白 VM。
6. 在 UTM 的 About／Version 確認版本，並記錄到本文件的「執行紀錄」。

官方文件指出，Mac App Store 是 UTM 官方建議的簡單安裝方式；本次使用 Mac App Store，並不保留任何舊 VM。

### 4.3 UTM 重裝驗收

- [ ] UTM 能正常開啟。
- [ ] 沒有需要保留的舊 VM；若有舊 VM，已完成刪除。
- [ ] UTM 能建立新 VM。
- [ ] UTM 網路模式可使用 Shared Network。
- [ ] UTM 版本與 macOS 版本已記錄。

## 5. 第 2 階段：建立 Ubuntu 24.04 VM

### 5.1 下載正確映像

- [Ubuntu 24.04 Desktop 下載頁](https://ubuntu.com/download/desktop?architecture=amd64&version=24.04)：本機 Apple M4 請選 ARM 64-bit／ARM64 映像，不要下載 amd64。
- [Ubuntu Server 24.04 下載頁](https://ubuntu.com/download/server?distro=server&release=24.04)：若 UTM Desktop ISO 啟動不順，改用 ARM64 Server，再於 VM 內安裝 `ubuntu-desktop`。
- [UTM Ubuntu 建立 VM 指引](https://docs.getutm.app/guides/ubuntu/)：UTM 官方流程是 `+` → `Virtualize` → `Linux` → 選 ISO → 配置資源 → 建立 VM。

不要使用與主機不同架構的映像做第一套環境。不同架構會退回模擬，效能與套件相容性都較差。

### 5.2 UTM VM 設定

建立 VM 時建議：

| 項目 | 建議值 |
|---|---|
| 名稱 | `ROS2-Jazzy-Ubuntu2404` |
| Backend | Apple Virtualization |
| Guest OS | Linux |
| CPU | 4 cores；低記憶體主機先用 2～4 cores |
| RAM | 8 GB；低記憶體主機先用 6 GB |
| Disk | 70 GB 動態磁碟 |
| Network | Shared Network，先求穩定上網 |
| Display | 啟用顯示與硬體加速選項；若畫面不穩再降級 |
| ISO | 與主機相同架構的 Ubuntu 24.04 ISO |
| Shared Directory | Ubuntu 穩定後使用 VirtioFS；不放 ROS 2 build 目錄 |

### 5.3 Ubuntu 安裝選項

安裝時：

1. 選擇語言與鍵盤。
2. 連線到網路。
3. 選擇正常安裝；先不加裝不必要的第三方套件。
4. 建立一般使用者，不要每天用 root。
5. 使用整顆「VM 虛擬磁碟」安裝；這只會影響 VM 磁碟，不會格式化 Mac 實體磁碟。
6. 完成安裝後重新啟動。
7. 若重新啟動卡在安裝 ISO，先關閉 VM，再在 UTM 中卸載 CD/DVD ISO，重新啟動。
8. Ubuntu 首次成功開機後，關閉 VM；在 UTM VM 動作選單執行 Move，將整個 VM 移至 `/Volumes/Boyu_128/VM/ROS2-Jazzy-Ubuntu2404.utm`，再重新啟動。不要把 VM 長期留在系統碟。

### 5.4 Ubuntu 第一次啟動

在 Ubuntu VM Terminal 執行：

```bash
sudo apt update
sudo apt full-upgrade -y
sudo apt install -y curl wget git vim build-essential ca-certificates unzip zip htop tree net-tools openssh-client
sudo reboot
```

重開後驗收：

```bash
uname -m
cat /etc/os-release
free -h
df -h /
ip addr
git --version
g++ --version
cmake --version
```

預期：

- `/etc/os-release` 顯示 Ubuntu 24.04／Noble。
- `uname -m` 顯示 `aarch64`，與 ARM64 ISO 一致。
- 網路可正常連線。
- 根目錄仍有足夠空間。

## 6. 第 3 階段：UTM Guest Tools、剪貼簿與資料夾

### 6.1 剪貼簿與顯示大小

本計畫使用 Apple Virtualization backend；Ubuntu 內先安裝剪貼簿與基本 guest 工具：

```bash
sudo apt update
sudo apt install -y spice-vdagent qemu-guest-agent
sudo systemctl enable --now qemu-guest-agent
sudo reboot
```

`spice-vdagent` 用於剪貼簿與顯示整合；實際支援能力依 UTM／macOS／guest 組合而定。

參考：[UTM Linux Guest Support](https://docs.getutm.app/guest-support/linux/)。

### 6.2 共享資料夾原則

建議分工：

```text
Mac host：備份、下載、文件、ISO
Ubuntu VM：ROS 2 source、build、install、log、Docker workspace
共享資料夾：少量文件、截圖、版本紀錄、匯出結果
```

不要把 `~/ros2_ws` 的主要 build 內容放在共享資料夾。先在 Ubuntu 內建立：

```bash
mkdir -p ~/ros2_ws/src ~/ros2_logs ~/ros2_notes
```

使用 UTM Apple backend 的 VirtioFS，官方掛載概念如下；`[mount point]` 要替換成實際路徑：

```bash
sudo mkdir -p /media/utm-share
sudo mount -t virtiofs share /media/utm-share
```

參考：[UTM Directory Sharing](https://docs.getutm.app/guest-support/sharing/directory/)。

## 7. 第 4 階段：安裝 ROS 2 Jazzy Desktop

### 7.1 先確認 Ubuntu

```bash
source /etc/os-release
echo "$VERSION_ID $VERSION_CODENAME"
uname -m
```

必須是：

```text
24.04 noble
amd64 / x86_64，或 arm64 / aarch64
```

### 7.2 設定 locale 與 ROS repository

依官方 Jazzy Ubuntu deb 安裝流程執行：

```bash
sudo apt update
sudo apt install -y locales software-properties-common curl
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8
sudo add-apt-repository universe
```

加入官方 ROS apt source：

```bash
sudo apt update
sudo apt install -y curl
export ROS_APT_SOURCE_VERSION=$(curl -s https://api.github.com/repos/ros-infrastructure/ros-apt-source/releases/latest | grep -F "tag_name" | awk -F'"' '{print $4}')
curl -L -o /tmp/ros2-apt-source.deb "https://github.com/ros-infrastructure/ros-apt-source/releases/download/${ROS_APT_SOURCE_VERSION}/ros2-apt-source_${ROS_APT_SOURCE_VERSION}.$(. /etc/os-release && echo ${UBUNTU_CODENAME:-${VERSION_CODENAME}})_all.deb"
sudo dpkg -i /tmp/ros2-apt-source.deb
sudo apt update
```

官方文件：[ROS 2 Jazzy Ubuntu deb packages](https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html)。若該頁暫時無法開啟，先不要改用網路上的第三方安裝腳本。

### 7.3 安裝 Desktop 與開發工具

```bash
sudo apt upgrade -y
sudo apt install -y ros-jazzy-desktop ros-dev-tools
```

第一次先手動 source：

```bash
source /opt/ros/jazzy/setup.bash
printenv ROS_DISTRO
ros2 --help
```

確認結果是 `jazzy` 後，再加入目前使用者的 `.bashrc`：

```bash
echo 'source /opt/ros/jazzy/setup.bash' >> ~/.bashrc
source ~/.bashrc
```

先不要把 workspace 的 `install/setup.bash` 寫入 `.bashrc`；等理解 Overlay Workspace 後再做。

### 7.4 ROS 2 第一輪驗收

目前已完成安裝驗收：

- [x] `source /opt/ros/jazzy/setup.bash` 成功。
- [x] `echo $ROS_DISTRO` 顯示 `jazzy`。
- [x] `ros2 --help` 可正常顯示 ROS 2 CLI。

下一步執行通訊與 GUI 驗收：

Terminal A：

```bash
source /opt/ros/jazzy/setup.bash
ros2 run demo_nodes_cpp talker
```

Terminal B：

```bash
source /opt/ros/jazzy/setup.bash
ros2 run demo_nodes_py listener
```

另一組 Terminal：

```bash
source /opt/ros/jazzy/setup.bash
ros2 doctor --report
ros2 pkg list | grep '^demo_nodes'
ros2 node list
```

GUI 驗收：

```bash
sudo apt install -y ros-jazzy-turtlesim
ros2 run turtlesim turtlesim_node
```

再開另一個 Terminal：

```bash
source /opt/ros/jazzy/setup.bash
ros2 run turtlesim turtle_teleop_key
```

完成標準：

- [ ] C++ talker 能發布。
- [ ] Python listener 能收到。
- [ ] `ros2 doctor --report` 沒有阻塞性的錯誤。
- [ ] turtlesim 視窗能開啟並接受鍵盤控制。
- [ ] ROS 2 distribution 是 `jazzy`。

## 8. 第 5 階段：建立第一個 ROS 2 workspace

```bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws
colcon build
source install/setup.bash
echo 'source ~/ros2_ws/install/setup.bash' >> ~/.bashrc
source ~/.bashrc
```

驗收：

```bash
cd ~/ros2_ws
colcon list
printenv ROS_DISTRO
printenv AMENT_PREFIX_PATH
```

此時 `AMENT_PREFIX_PATH` 應包含 `/opt/ros/jazzy` 與 workspace overlay；若 source 順序混亂，開新 Terminal 後重新手動確認。

## 9. 第 6 階段：安裝 VS Code 與遠端開發方式

優先選一種方式，不要同時建立兩套複雜路徑：

### 方案 A：直接在 Ubuntu VM 使用 VS Code

適合先學 Linux、ROS 2 與 GUI。Ubuntu 內安裝 VS Code 後，直接開 `~/ros2_ws`。

### 方案 B：Mac 使用 VS Code，透過 SSH 進 Ubuntu VM

本 VM 使用 Apple Virtualization 的 `Shared Network`。UTM 文件說明此模式會讓 host 與 guest 位於同一個虛擬 VLAN，因此 host 可以直接連線到 guest 的服務；不需要把 SSH 暴露到區域網路或網際網路。[^utm-shared-network]

目前在 macOS 端觀察到：

```text
host bridge100: 192.168.64.1
Ubuntu VM:      192.168.64.10
SSH port 22:    尚未開啟（目前連線結果為 Connection refused）
```

先在 Ubuntu VM 內執行一次：

```bash
sudo apt update
sudo apt install -y openssh-server
sudo systemctl enable --now ssh
sudo systemctl status ssh --no-pager
ss -ltn | grep ':22'
hostname -I
```

若 Ubuntu 啟用了 UFW，再執行：

```bash
sudo ufw allow OpenSSH
sudo ufw status
```

在 macOS host 端測試（將 `<ubuntu使用者>` 替換成安裝 Ubuntu 時建立的帳號）：

```bash
ssh <ubuntu使用者>@192.168.64.10
```

第一次連線確認 host key 後，建議在 macOS 建立 SSH key，之後不必每次輸入 Ubuntu 密碼：

```bash
ssh-keygen -t ed25519 -f ~/.ssh/ros2_vm_ed25519 -C "macOS-to-ROS2-VM"
cat ~/.ssh/ros2_vm_ed25519.pub | ssh <ubuntu使用者>@192.168.64.10 \
  'umask 077; mkdir -p ~/.ssh; cat >> ~/.ssh/authorized_keys; chmod 600 ~/.ssh/authorized_keys'
```

接著在 macOS 的 `~/.ssh/config` 加入：

```sshconfig
Host ros2-vm
    HostName 192.168.64.10
    User <ubuntu使用者>
    IdentityFile ~/.ssh/ros2_vm_ed25519
    IdentitiesOnly yes
```

之後即可使用：

```bash
ssh ros2-vm
```

若 VM 重新啟動後 IP 改變，先在 Ubuntu 執行 `hostname -I`，再更新 `~/.ssh/config` 的 `HostName`。UTM Apple Virtualization backend 不使用 QEMU 的 port forwarding；本方案直接使用 Shared Network 的 guest IP。[^utm-port-forwarding]

Mac VS Code 安裝 Remote - SSH extension 後，直接選取 `ros2-vm` 即可開啟 `~/ros2_ws`。SSH 只負責終端與檔案操作；RViz／Gazebo 這類 GUI 仍建議先在 VM 視窗內執行。

[^utm-shared-network]: [UTM Network — Apple backend](https://docs.getutm.app/settings-apple/devices/network/)
[^utm-port-forwarding]: [UTM Port Forwarding](https://docs.getutm.app/settings-qemu/devices/network/port-forwarding/)，文件指出 port forwarding 僅適用於 QEMU backend 的 Emulated VLAN。

## 10. 第 7 階段：安裝 Docker Engine

### 10.1 Docker 在這套架構的角色

```text
Ubuntu 原生 ROS 2：學習、RViz、Gazebo、DDS
Docker Engine：固定 ROS 2 build 環境、測試、CI、headless node
```

Docker Engine 支援 Ubuntu 24.04 的 amd64 與 arm64。依官方文件使用 Docker apt repository，不使用未檢查的便利安裝腳本。

參考：[Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)。

### 10.2 移除衝突套件前先檢查

```bash
dpkg --get-selections docker.io docker-compose docker-compose-v2 docker-doc podman-docker containerd runc
```

只有確認不需要既有 Docker 資料後，才處理衝突套件。不要為了「乾淨」直接刪除 `/var/lib/docker`；那會刪除 images、containers、volumes。

### 10.3 透過官方 apt repository 安裝

```bash
sudo apt update
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

```bash
sudo tee /etc/apt/sources.list.d/docker.sources > /dev/null <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
```

```bash
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl status docker --no-pager
```

### 10.4 讓一般使用者執行 Docker

Docker 官方提醒，`docker` group 具有接近 root 的權限；這是方便性設定，不是完整的權限隔離。

```bash
sudo groupadd docker 2>/dev/null || true
sudo usermod -aG docker "$USER"
newgrp docker
docker run hello-world
```

若 `newgrp` 後仍無權限，重新登入 Ubuntu 或重新啟動 VM：

```bash
groups
docker version
docker compose version
```

參考：[Docker post-installation steps](https://docs.docker.com/engine/install/linux-postinstall/)。

### 10.5 Docker 驗收與安全設定

```bash
docker run --rm hello-world
docker info
docker image ls
docker system df
```

確認：

- [ ] Docker service 正常運作。
- [ ] `docker run --rm hello-world` 成功。
- [ ] `docker compose version` 成功。
- [ ] 目前架構可正常拉取對應 image。
- [ ] 已理解 `docker` group 的 root-level 風險。
- [ ] 沒有把 Docker daemon 暴露到 TCP port。

### 10.6 Docker 第一個 ROS 2 smoke test

先測試 image 與 CLI，不先做 GUI：

```bash
docker run --rm -it --net=host ros:jazzy-ros-base ros2 --help
```

再測試自己的 workspace 掛載：

```bash
cd ~/ros2_ws
docker run --rm -it \
  -v "$PWD:/workspaces/ros2_ws" \
  -w /workspaces/ros2_ws \
  ros:jazzy-ros-base \
  bash -lc 'source /opt/ros/jazzy/setup.bash && colcon list'
```

若 ARM64 主機遇到某個第三方 image 沒有 ARM64 manifest，先換用官方 `ros:jazzy-*` image 或回到 Ubuntu 原生環境，不要立即強制 `--platform linux/amd64`。跨架構模擬會降低效能並增加問題來源。

## 11. 第 8 階段：Gazebo、RViz 與模擬環境

ROS 2 原生環境驗收完成後才安裝模擬相關套件：

```bash
sudo apt update
sudo apt install -y ros-jazzy-rviz2 ros-jazzy-xacro ros-jazzy-ros-gz-sim ros-jazzy-ros-gz-bridge
```

驗收順序：

1. 先開 RViz2，確認 GUI 能啟動。
2. 再開 Gazebo，確認 3D rendering 不會立即崩潰。
3. 使用官方 demo 或既有 Roadmap 的雙輪機器人模型。
4. 最後才把 Gazebo GUI 放進 Docker；Docker GUI 需要額外處理顯示、GPU 與權限，不列入第一輪環境驗收。

若 VM 的 Gazebo 畫面不穩：

- 先降低解析度與 VM 顯示設定。
- 先完成 headless node、Topic、Service 與 rosbag 學習。
- 不要先判定 ROS 2 安裝失敗；分離「ROS 2 Core」與「3D acceleration」問題。

## 12. 建議的資料夾結構

Ubuntu VM 內：

```text
~
├── ros2_ws/
│   ├── src/
│   ├── build/
│   ├── install/
│   └── log/
├── ros2_notes/
├── ros2_logs/
└── ros2_projects/
```

本工作區：

```text
/Volumes/Boyu_128/ROS2/
├── 文檔/
│   └── ROS2_環境重建與學習啟動計畫.md
├── MCU_FW_to_ROS2_Roadmap.md
└── MCU_FW_to_ROS2_完整學習Roadmap.md
```

第一個實作專案建議：

```text
ros2_projects/mcu_ros2_bridge/
├── README.md
├── protocol/
├── firmware_interface/
├── ros2_ws/src/
└── test_logs/
```

## 13. 完成後的第一週學習任務

### Day 1：Linux 與環境

- [ ] 能使用 Terminal、`apt`、`systemctl`、`ps`、`top`、`dmesg`。
- [ ] 能辨認 `aarch64`／`x86_64`。
- [ ] 能查詢磁碟、記憶體、網路與程序。

### Day 2：ROS 2 CLI

- [ ] `ros2 node list`
- [ ] `ros2 topic list`
- [ ] `ros2 topic echo`
- [ ] `ros2 topic hz`
- [ ] `ros2 interface show`
- [ ] `ros2 service list`
- [ ] `ros2 action list`

### Day 3：第一個 package

- [ ] 建立 C++ package。
- [ ] 使用 `colcon build`。
- [ ] 能從乾淨 Terminal 重新 source 與執行。
- [ ] README 記錄 Build、Run、Test。

### Day 4：Topic 與 QoS

- [ ] 建立 publisher／subscriber。
- [ ] 修改 timer rate。
- [ ] 觀察 `ros2 topic info -v`。
- [ ] 故意使用不相容 QoS，記錄現象與原因。

### Day 5：成果整理

- [ ] 保存 Terminal 輸出或截圖。
- [ ] 建立一個 Git commit。
- [ ] 記錄已確認、推論、待確認與阻塞。
- [ ] 寫下下一週的單一目標：Service、Action、Parameter 或 Launch。

## 14. 故障排除順序

遇到問題時固定由底層往上查：

```text
Mac 磁碟／記憶體
  ↓
UTM VM 是否啟動、架構是否正確
  ↓
Ubuntu 網路、時間、apt
  ↓
Docker 或 ROS apt repository
  ↓
ROS_DISTRO 與 source 順序
  ↓
Package build／runtime
  ↓
GUI、Gazebo、DDS
```

### 常見問題對照

| 現象 | 優先檢查 |
|---|---|
| UTM 開啟但 VM 不見 | 是否誤刪 VM 文件；用 Import／Open 掛回 `.utm` |
| Ubuntu ISO 無法啟動 | ISO 架構、UTM 是否選 Apple Virtualization、ISO 是否仍掛載 |
| Ubuntu 無網路 | UTM Network 是否為 Shared；Ubuntu 的網路介面與 netplan |
| 剪貼簿不能用 | `spice-vdagent`、UTM backend、重新登入／重開機 |
| `ros2: command not found` | `source /opt/ros/jazzy/setup.bash`、確認套件是否安裝 |
| ROS apt 找不到套件 | Ubuntu 是否真的是 24.04 noble、ROS source 是否成功加入 |
| Docker 需要 sudo | 重新登入或 `newgrp docker`；確認使用者在 docker group |
| Docker image 拉不到 | 先看 image 是否支援 `arm64`／`amd64`，不要先強制跨架構 |
| Gazebo 黑畫面／崩潰 | 先區分 GUI／GPU 問題與 ROS 2 Core 問題，改做 headless 驗收 |
| USB／UART 找不到 | 第一版不接硬體；若日後需要 USB passthrough，另建 ARM64 QEMU VM |
| Topic 看不到 | ROS domain、source 順序、network namespace、QoS |

## 15. 最終環境 Definition of Done

只有全部符合才宣稱「環境完成」：

- [ ] UTM 已重新安裝，且沒有需要保留的舊 VM。
- [ ] VM 已移到 `/Volumes/Boyu_128/VM/ROS2-Jazzy-Ubuntu2404.utm`。
- [ ] Ubuntu 24.04 能穩定開機、上網與更新。
- [ ] Ubuntu 架構與 Mac 架構一致。
- [ ] 剪貼簿與基本 VM 操作正常。
- [ ] `g++`、`cmake`、`git`、`colcon` 可用。
- [ ] ROS 2 Jazzy Desktop 已安裝。
- [ ] talker／listener 通訊成功。
- [ ] turtlesim 能啟動與控制。
- [ ] `~/ros2_ws` 能成功 `colcon build`。
- [ ] Docker Engine service 正常。
- [ ] `docker run --rm hello-world` 成功。
- [ ] `ros:jazzy-ros-base` smoke test 成功。
- [ ] 已記錄 VM 配置、Ubuntu 版本、ROS 2 版本、Docker 版本與架構。

## 16. 執行紀錄

### 主機

```text
Mac 型號：
Mac 架構：Apple M4 / arm64
macOS 版本：
總記憶體：
開始前可用磁碟：
```

### VM

```text
UTM 版本：
VM 名稱：
VM backend：Apple Virtualization
Ubuntu 版本：
Guest 架構：aarch64
vCPU：
RAM：
Disk：
VM IP：
硬體 passthrough：第一版不接硬體
```

### 軟體驗收

```text
ROS 2 distribution：
ROS 2 desktop 安裝日期：
Docker Engine 版本：
Docker Compose 版本：
Gazebo／ros-gz 狀態：
第一個 Git commit：
```

### 阻塞紀錄

| 日期 | 現象 | 已確認 | 推論 | 下一步 | 狀態 |
|---|---|---|---|---|---|
|  |  |  |  |  | 待處理 |

### 已完成里程碑

| 日期 | 里程碑 | 證據 | 狀態 |
|---|---|---|---|
| 2026-07-14 | Ubuntu VM 基礎環境 | `aarch64`、Ubuntu 24.04.4、網路、Git、g++、CMake 驗收輸出 | 完成 |
| 2026-07-14 | ROS 2 Jazzy Desktop | `ROS_DISTRO= jazzy`、`ros2 --help` 正常 | 完成 |

## 17. 官方參考資料

- [UTM for macOS 安裝](https://docs.getutm.app/installation/macos/)
- [UTM Ubuntu VM 指引](https://docs.getutm.app/guides/ubuntu/)
- [UTM Linux Guest Support](https://docs.getutm.app/guest-support/linux/)
- [UTM Directory Sharing](https://docs.getutm.app/guest-support/sharing/directory/)
- [Ubuntu 24.04 Desktop 安裝文件](https://documentation.ubuntu.com/desktop/en/24.04/tutorial/install-ubuntu-desktop/)
- [Ubuntu 24.04 Desktop 下載](https://ubuntu.com/download/desktop?architecture=amd64&version=24.04)
- [Ubuntu 24.04 Server 下載](https://ubuntu.com/download/server?distro=server&release=24.04)
- [ROS 2 Jazzy Ubuntu deb 安裝](https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html)
- [ROS 2 Jazzy First Steps](https://docs.ros.org/en/jazzy/First-Steps.html)
- [ROS 2 Jazzy Releases](https://docs.ros.org/en/jazzy/Releases.html)
- [Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)
- [Docker Linux post-installation](https://docs.docker.com/engine/install/linux-postinstall/)

## 18. 版本紀錄

| 日期 | 版本 | 修改內容 |
|---|---|---|
| 2026-07-14 | v1.0 | 建立 UTM → Ubuntu → ROS 2 → Docker 完整重建與學習啟動計畫 |
| 2026-07-14 | v1.1 | 記錄 Ubuntu VM 與 ROS 2 Jazzy 安裝驗收結果 |
