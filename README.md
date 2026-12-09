# 🤖 TurtleBot3 Data Collection Process Guide

> If you have not set up the orchestration yet, please set it up first.

[Orchestration setup] => https://github.com/open-SDI/SDI-Orchestration

## 📚 Table of Contents
1. [Repository Structure](#repository-structure)
2. [Environment and Versions](#environment-and-versions)
3. [Process Role](#process-role)
4. [Installation](#installation)
   1. [Install Dependencies](#install-dependencies)
   2. [Initial Configuration](#initial-configuration)
5. [Running the Process](#running-the-process)
   1. [Before Collecting Data](#before-collecting-data)
   2. [Collecting Battery and Pose Data](#collecting-battery-and-pose-data)
6. [Script Guide](#script-guide)
7. [References](#references)

## 🗂️ 1. Repository Structure <a id="repository-structure"></a>

```text
SDR_DEVICE/                      # Directory for the TurtleBot Raspberry Pi side
├── docs/images/                  # Diagrams used in this README
├── src/                          # Source code
│   └── exporter.py               # ↳ ROS ✕ metric-collector bridge (Python 3 node)
├── scripts/                      # Scripts
│   ├── etri-setup/               # ↳ ETRI environment setup scripts
│   │   ├── k3s/                  # ↳ K3s cluster setup and management scripts
│   │   │   ├── 01.sync-time-from-server.sh
│   │   │   ├── 02.k3s-auto-join.sh
│   │   │   ├── 03.load-docker-images.sh
│   │   │   ├── save-docker-images.sh
│   │   │   ├── remove-k3s.sh
│   │   │   ├── k3s-agent-uninstall.sh
│   │   │   ├── k3s-killall.sh
│   │   │   ├── README.md
│   │   │   └── CONFIGURATION.md
│   │   ├── network/              # ↳ Scripts to block and restore external network access
│   │   │   ├── 01.block_network_option.sh
│   │   │   ├── 02.apply_etri_netplan.sh
│   │   │   ├── 03.apply_keti_netplan.sh
│   │   │   ├── 04.restore_network_option.sh
│   │   │   ├── yaml/netplan/         # ↳ netplan configuration files
│   │   │   └── README.md
│   │   └── turtlebot3/           # ↳ TurtleBot3 scripts
│   │       ├── bringup-turtlebot-discovery.sh
│   │       ├── README.md
│   │       └── CONFIGURATION.md
│   └── run_exporter.sh          # ↳ Wrapper: sets ENV, sources ROS setup, runs the exporter
└── README.md                     # ↳ This guide
```

## 🛠️ 2. Environment and Versions <a id="environment-and-versions"></a>


| Item                  | Version / Details                           |
| --------------------- | ------------------------------------------- |
| **ROS 2**             | ros2-jazzy                                  |
| **Operating System**  | Ubuntu 24.04.2 LTS                          |
| **Kernel**            | Linux 6.8.0-1028-raspi                      |
| **Architecture**      | arm64                                       |
| **k3s**               | v1.32.5+k3s1                                |
| **Container Runtime** | containerd://2.0.5-k3s1.32                  |


| Path                               | Type     | Main function                                                                                            |
| ---------------------------------- | -------- | -------------------------------------------------------------------------------------------------------- |
| **src/exporter.py**                | Python 3 | Subscribes to `/battery_state` and `/amcl_pose`, publishes to metric-collector every 5 s (queue: `turtlebot.telemetry`) |
| **scripts/run\_exporter.sh**       | Bash     | Sets the metric-collector and robot ID environment variables and runs `python3 ../src/exporter.py`       |
| **scripts/etri-setup/k3s/**        | Shell    | K3s cluster setup, time synchronization and Docker image management                                     |
| **scripts/etri-setup/network/**    | Shell    | Blocking and restoring external network access                                                          |
| **scripts/etri-setup/turtlebot3/** | Shell    | TurtleBot3 bringup and Discovery Server setup                                                            |
| **README.md**                      | Markdown | Overall guide and script usage                                                                           |

## 3. Process Role <a id="process-role"></a>
- 📡 **run_exporter**: an exporter process that collects the TurtleBot battery state, position, motion, obstacle distance and device resources in real time and sends them to the Metric-Collector

<img src="docs/images/exporter-flow.svg" alt="Exporter data flow: ROS 2 topics and device resources go to ExporterNode, which publishes telemetry to the metric-collector queue every 5 seconds" width="900"/>

```
ROS 2 topics (/battery_state, /odom, /imu, /scan: BEST_EFFORT · /amcl_pose: RELIABLE)
        │
        ▼
            ExporterNode (rclpy)
                ├ battery_callback       ——  stores voltage and percentage
                ├ pose_callback         ——  stores X and Y coordinates
                ├ odom / imu callbacks  ——  store linear/angular velocity and acceleration
                ├ scan_callback         ——  stores the latest LiDAR scan (minimum and front distance)
                └ publish_telemetry()   ——  adds CPU · memory · disk · GPU/NPU info, publishes every 5 s
        ▼
metric-collector queue  ── "turtlebot.telemetry" (durable)
```

- Example message (JSON, `compute` shortened)

```jsonc
{
  "ts": 1719123456789012345,  // epoch-ns
  "bot": "tb3-alpha",
  "type": "telemetry",
  "battery": { "percentage": 0.83, "voltage": 11.8, "wh": 16.58 },
  "pose":    { "x": 4.16, "y": -1.92 },
  "motion":  { "linear_velocity": 0.12, "angular_velocity": 0.05, "acceleration_x": 0.03 },
  "env":     { "obstacle_min": 0.42, "obstacle_front": 1.37 },
  "compute": {
    "cpu":    { "cores": 4, "architecture": "aarch64", "usage_percent": 23.5 },
    "memory": { "usage_percent": 41.2 },
    "disk":   { "type": "SD/eMMC", "usage_percent": 37.8 },
    "gpu":    { "available": false },
    "npu":    { "available": false }
  }
}
```

---
## 4. Installation <a id="installation"></a>

### Install Dependencies <a id="install-dependencies"></a>

```bash
git clone https://github.com/open-SDI/SDR_DEVICE.git
cd SDR_DEVICE
sudo apt install -y python3-pika  # library for the TurtleBot metric data
```

### Initial Configuration <a id="initial-configuration"></a>

```bash
vi scripts/run_exporter.sh  # edit the commented settings for your environment (see the comments)
```


---
## 5. Running the Process <a id="running-the-process"></a>

### Before Collecting Data <a id="before-collecting-data"></a>

⚠️ **Set a 2D Pose Estimate on the TurtleBot3 first. Position topics such as `/tf` and `/amcl_pose` are published only after that.**
<img src="https://github.com/user-attachments/assets/2c3cbdc2-4001-448c-bcc9-4ebeb48377a6" width="600" height="376"/>




> After setting the initial pose in RViz as above and completing the SLAM map, coordinates start to arrive on the `/amcl_pose` topic.

Example result:

<img src="https://github.com/user-attachments/assets/d4d36a0c-2e0a-4367-afcc-348d2e74a3f3" width="600" height="376"/>

---
### Collecting Battery and Pose Data <a id="collecting-battery-and-pose-data"></a>

```bash
# 1) TurtleBot bringup (run on the TurtleBot)
ros2 launch turtlebot3_bringup robot.launch.py

# 2) Build the SLAM map (run on the TurtleBot remote PC)
ros2 launch turtlebot3_cartographer cartographer.launch.py  # see the official guide

# 3) Start navigation (run on the TurtleBot remote PC)
ros2 launch turtlebot3_navigation2 navigation2.launch.py   # see the official guide

# 4) Start the data collection process (run on the TurtleBot)
./scripts/run_exporter.sh # required when using the SDI scheduler
```

Result

![Image](https://github.com/user-attachments/assets/a9cebf17-2d5f-4f56-a9f9-5f15f6ef1c07)

> **Important**: save the map (.pgm and .yaml) created in the SLAM step before starting navigation. Otherwise the position topics are not published correctly.

---
## 6. Script Guide <a id="script-guide"></a>

### 6.1 K3s Setup Scripts

Scripts for setting up and managing the K3s cluster are in `scripts/etri-setup/k3s/`.

**Main scripts:**
- `01.sync-time-from-server.sh`: synchronize time from the server
- `02.k3s-auto-join.sh`: join the K3s cluster automatically
- `03.load-docker-images.sh`: load Docker images
- `save-docker-images.sh`: save Docker images
- `remove-k3s.sh`: remove K3s

See `scripts/etri-setup/k3s/README.md` and `scripts/etri-setup/k3s/CONFIGURATION.md` for details.

### 6.2 Network Scripts

Scripts for blocking and restoring external network access are in `scripts/etri-setup/network/`.

**Main scripts:**
- `01.block_network_option.sh`: block the external network
- `04.restore_network_option.sh`: restore the network

See `scripts/etri-setup/network/README.md` for details.

### 6.3 TurtleBot3 Scripts

TurtleBot3 scripts are in `scripts/etri-setup/turtlebot3/`.

**Main scripts:**
- `bringup-turtlebot-discovery.sh`: TurtleBot3 bringup using a Discovery Server

See `scripts/etri-setup/turtlebot3/README.md` and `scripts/etri-setup/turtlebot3/CONFIGURATION.md` for details.

**⚠️ IP address settings:**
- Check how to set IP addresses in the `CONFIGURATION.md` file of each script directory.
- If a script has a hard-coded IP address, change it for your environment.

### 6.4 Required Binary Files

The following files are excluded by `.gitignore` and are not in the repository. Install them in `scripts/etri-setup/k3s/` before using the K3s scripts.

| Path | Description | How to install |
|------|-------------|----------------|
| `scripts/etri-setup/k3s/k3s` | K3s binary | Download the arm64 build from the [K3s releases](https://github.com/k3s-io/k3s/releases) |
| `scripts/etri-setup/k3s/k3s-airgap-assets-v1.33.4+k3s1-arm64/` | Air-gap installation package | Download the airgap assets from the same release page, or copy them from your internal distribution server |

> **Note**: without these files, the K3s scripts such as `02.k3s-auto-join.sh` and `03.load-docker-images.sh` do not work.

---

## 7. References <a id="references"></a>

| Topic | Link |
|-------|------|
| SLAM setup | <https://emanual.robotis.com/docs/en/platform/turtlebot3/slam/#run-slam-node> |
| Navigation setup | <https://emanual.robotis.com/docs/en/platform/turtlebot3/navigation/#run-navigation-nodes> |
| SDI-Orchestration | <https://github.com/open-SDI/SDI-Orchestration> |
