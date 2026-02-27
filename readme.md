# BeamNG ROS2 Integration — WSL2 + Windows Setup Guide

I (Sam) am happy to help if anybody encounters issues during setup.

This is a step-by-step guide for connecting **BeamNG.tech running on native Windows** to **ROS2 Humble running in WSL2** on the same machine.

> **Note:** Shared memory sensors are not supported in this configuration. Socket-based sensors (camera, lidar, IMU, etc.) work fine over the network bridge.

---

## Prerequisites

- [BeamNG.tech](https://beamng.tech) installed on Windows
- WSL2 with Ubuntu 22.04
- ROS2 Humble installed in WSL2 ([official guide](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html))
- `rosdep` initialized ([guide](https://docs.ros.org/en/humble/Tutorials/Intermediate/Rosdep.html))

---

## Step 1 — Find Your Network IPs

WSL2 runs as a lightweight VM with its own virtual network. You need the Windows host IP as seen from WSL.

**In WSL2**, run:
```bash
cat /etc/resolv.conf
# The "nameserver" value is your Windows host IP (e.g. 172.22.144.1)
```

> ⚠️ This IP **changes on every reboot**. You'll need to re-check it each session.

---

## Step 2 — Start BeamNG Listening on All Interfaces

On **Windows**, open a Command Prompt, navigate to your BeamNG.tech directory, and launch with:

```cmd
Bin64\BeamNG.tech.x64.exe -tcom -console -tcom-listen-ip 0.0.0.0
```

Using `0.0.0.0` tells BeamNG to accept connections on all network interfaces, including the WSL2 virtual adapter.

> ⚠️ The BeamNGpy protocol is **unencrypted and unauthenticated**. Only use `0.0.0.0` on a trusted local network.

---

## Step 3 — Open Windows Firewall for Port 25252

BeamNG.tech communicates over TCP port `25252` by default. Allow it through the Windows firewall.

Open **PowerShell as Administrator** and run:

```powershell
New-NetFirewallRule -DisplayName "BeamNG ROS2 Bridge" -Direction Inbound -Protocol TCP -LocalPort 25252 -Action Allow
```

---

## Step 4 — Set Up the ROS2 Workspace in WSL2

```bash
# Source ROS2
source /opt/ros/humble/setup.bash

# Clone the integration into your workspace
cd ~/ros2_ws/src
git clone https://github.com/BeamNG/beamng-ros2-integration.git

# Install dependencies
cd ~/ros2_ws
rosdep install -i --from-path src --rosdistro humble -y

# Build
colcon build
source install/setup.bash
```

> **Note:** `rosdep` may warn `Cannot locate rosdep definition for [beamng_msgs]` — this is safe to ignore per the BeamNG devs.

---

## Step 5 — Fix NumPy Version Conflict (if needed)

If you see a NumPy error when running the bridge, downgrade NumPy to a compatible version:

```bash
# Install a compatible matplotlib first, then pin NumPy
pip3 install matplotlib --user
pip3 install "numpy<2" --user
```

Verify the version:
```bash
python3 -c "import numpy; print(numpy.__version__)"
# Should show 1.x.x
```

Then rebuild:
```bash
cd ~/ros2_ws
colcon build
source install/setup.bash
```

---

## Step 6 — Auto-Source the Workspace

To avoid having to manually source the workspace in every new terminal:

```bash
echo "source ~/ros2_ws/install/setup.bash" >> ~/.bashrc
```

---

## Step 7 — Run the Bridge

In WSL2, start the bridge node:

```bash
ros2 run beamng_ros2 beamng_bridge
```

In a **second terminal**, point the bridge at your Windows host IP (from Step 1):

```bash
source ~/ros2_ws/install/setup.bash
ros2 param set /beamng_bridge host 172.22.144.1   # replace with YOUR actual IP
```

---

## Step 8 — Launch a Scenario

Find the scenario config path:
```bash
find ~/ros2_ws/install -name "example_tech_ground.json"
```

Then call the service (use the `install/` path, not `src/`):
```bash
ros2 service call /beamng_bridge/start_scenario beamng_msgs/srv/StartScenario \
  "{path_to_scenario_definition: '/home/YOUR_USERNAME/ros2_ws/install/beamng_ros2/share/beamng_ros2/config/scenarios/example_tech_ground.json'}"
```

---

## Available Services

Once the bridge is running, you can list all available services:

```bash
ros2 service list | grep beamng
```

Key services include:

| Service | Description |
|---|---|
| `/beamng_bridge/start_scenario` | Load and start a scenario |
| `/beamng_bridge/get_current_vehicles` | List vehicles in the current scenario |
| `/beamng_bridge/spawn_vehicle` | Spawn a new vehicle |
| `/beamng_bridge/teleport_vehicle` | Move a vehicle to a new position |
| `/beamng_bridge/pause` / `/resume` | Pause or resume the simulation |
| `/beamng_bridge/get_scenario_state` | Get the current scenario state |

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `rosdep: command not found` | Run `sudo apt-get install python3-rosdep && sudo rosdep init && rosdep update` |
| `Duplicate package names` error on build | You cloned into `src/` while already inside it. Run `rm -rf ~/ros2_ws/beamng-ros2-integration` then rebuild |
| `Unknown package 'beamng_msgs'` | Run `source ~/ros2_ws/install/setup.bash` first |
| `The passed service type is invalid` | Same as above — workspace not sourced in current terminal |
| `NumPy 2.x` crash on bridge start | See Step 5 |
| Connection refused / timeout | Check firewall rule; confirm BeamNG started with `-tcom-listen-ip 0.0.0.0` |
| Wrong host IP | Re-check `cat /etc/resolv.conf` in WSL — this IP changes on every reboot |
| `beamngpy` version mismatch | Match pip version exactly to your BeamNG.tech build — check the [compatibility table](https://github.com/BeamNG/beamng-ros2-integration#compatible-versions) |

---

## Useful Links

- [BeamNG ROS2 Integration Repository](https://github.com/BeamNG/beamng-ros2-integration)
- [BeamNG.tech Arguments & Settings](https://documentation.beamng.com/beamng_tech/arguments_and_settings/)
- [BeamNGpy Documentation](https://beamngpy.readthedocs.io/)
- [ROS2 Humble Installation](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html)
- [rosdep Tutorial](https://docs.ros.org/en/humble/Tutorials/Intermediate/Rosdep.html)
