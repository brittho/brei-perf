# Distributed ROS 2 Middleware

**Scope:** DDS · Networking · Clock synchronization

## 1. Deployment environments

| Node | ROS 2 Jazzy environment |
| --- | --- |
| Raspberry Pi 5 | Ubuntu 24.04, native ROS APT packages |
| Apple M1 Max | macOS ARM64, Pixi/RoboStack |

Custom Python nodes use `ament_python` and `colcon`. Pixi dependencies were scoped to the Jazzy feature to avoid cross-distribution solver conflicts; workspace underlays and overlays were sourced explicitly. Environment troubleshooting also addressed `rosdep`/`distutils` compatibility.

## 2. Asymmetric discovery

Bidirectional UDP multicast tests isolated the network failure independently of ROS application code.

| Test | Initial observation |
| --- | --- |
| Pi → Mac | Received |
| Mac → Pi | Not received |
| Explicit `ROS_DOMAIN_ID` | Did not resolve asymmetry |
| Ubuntu ingress firewall adjustment | Restored communication |

## 3. Middleware and clock synchronization

Both nodes were configured to use Cyclone DDS (`rmw_cyclonedds_cpp`) and a shared ROS domain.

<img width="65%" alt="RMW" src="https://github.com/user-attachments/assets/28247efc-3136-4f33-858f-376a4247c7e0" />

**Note:** The macOS time client did not serve NTP to the Pi. A Homebrew-installed `chronyd` was configured as the local time server, with the Pi synchronized against it.

## 4. Application validation

| Workload | Observation |
| --- | --- |
| Talker/listener | Cross-platform communication tested |
| Camera publisher | JPEG-backed `CompressedImage` messages published |
| macOS image subscriber | Message receipt confirmed by callback logs |
| IMU and ultrasonic | Separate ROS 2 publishers developed |

The macOS subscriber received image messages but failed at Qt's `cocoa` platform plugin. A per-frame PIL preview workaround also caused responsiveness problems. These were presentation-layer issues, distinct from confirmed message transport.

Clock synchronization establishes a common time reference, not simultaneous acquisition. Timestamp semantics and buffering remain relevant to the [Sensor Fusion PoC](https://github.com/brittho/brei-perf).

[Back to overview](../README.md)
