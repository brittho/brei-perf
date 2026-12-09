# Brei architecture

**Objective:** coordinate sensor acquisition, actuation and compute-intensive perception across heterogeneous devices with different hardware capabilities, resource constraints, and software ecosystems.

Brei provides a physical testbed to investigate RQs such as:
- How should workloads be partitioned and scheduled across compute nodes to minimize end-to-end perception and control latency?
- Under what conditions do the performance gains of GPU acceleration outweigh communication and data transfer overhead?
- How do memory movement, power budgets and thermal constraints influence performance and energy efficiency?
- How can asynchronous sensor streams be processed and fused efficiently under temporal misalignment, communication jitter and sensor dropouts?

## 1. Compute architecture

<img width="100%" alt="arch-diagram" src="https://github.com/user-attachments/assets/39e8b031-9129-4944-bfaa-f81de2451667" />

**Fig 1:** Solid links represent existing communication paths and physical interfaces. The Raspberry Pi and macOS host communicate via ROS 2 Jazzy using Cyclone DDS (`rmw_cyclonedds_cpp`), with clocks synchronized via chrony (NTP).

> The Jetson Orin Nano has been independently configured and evaluated.

| Node | Hardware | Software environment | Role |
| --- | --- | --- | --- |
| Embodied | Raspberry Pi 5, 16 GB RAM | Ubuntu 24.04, ROS 2 Jazzy | Hardware interfacing: Sensor acquisition, actuation, local execution |
| Host | Apple M1 Max | macOS, Pixi/RoboStack ROS 2 Jazzy | Workstation: Development, distributed processing, visualization |
| Accelerator | Jetson Orin Nano | JetPack 6.2.1,  L4T R36.4.4 | Accelerated inference: GPU inference, perception, standalone experiments |
| Expansion | Jetson AGX-class | TBD | Potential higher-capacity accelerator node |

## 2. Physical and OS interfaces

<img width="65%" alt="data-paths" src="https://github.com/user-attachments/assets/7cb30db9-8b20-4450-9c80-abbee10a0ed6" />

**Fig. 2:** Interfaces and data paths within the embodied node.

| Subsystem | Hardware–software path |
| --- | --- |
| Camera | MIPI CSI-2 → capture front end (CFE)/ PiSP → libcamera → GStreamer |
| IMU | I²C → `i2c-dev` → sensor adapter |
| Ultrasonic / touch | RP1 GPIO → GPIO character device → Python hardware adapter |
| Servos | Servos ← Robot HAT (I²C) ← `i2c-dev` ← local motion software |
| Audio | I²S soundcard ↔ ALSA PCM/mixer ↔ userspace audio routing |

> Physical testbed: SunFounder PiDog chassis and Robot HAT V5.

The operating-system work includes device-tree configuration, non-root device access, source builds of native camera libraries, and adaptation of vendor Python packages to Ubuntu. These interfaces are detailed in [the hardware report](02-embedded-hardware-integration.md) and [camera report](03-camera-pipeline.md).

## 3. Distributed execution model
**Scope:** workload placement, communication, and local actuation versus remote inference.

DDS provides discovery and topic transport over Wi-Fi across native Ubuntu and Pixi-managed RoboStack environments.

Camera, IMU and ultrasonic publishers abstract physical interfaces into ROS 2 messages, decoupling remote computation from direct hardware access.
> **Sensor Fusion PoC:** [camera](https://github.com/brittho/brei-perf/blob/4e0618682501769e9dffa51283508a6da416a676/brei_sensors/brei_sensors/brei_imgpub.py),
> [IMU](https://github.com/brittho/brei-perf/blob/4e0618682501769e9dffa51283508a6da416a676/brei_sensors/brei_sensors/brei_imu.py),
> [ultrasonic](https://github.com/brittho/brei-perf/blob/4e0618682501769e9dffa51283508a6da416a676/brei_sensors/brei_sensors/brei_ultrasonic.py) publishers (source code).

Time-sensitive hardware actions are intended to remain local, with remote inference results consumed asynchronously. This partition aims to limit dependence on network latency and motivates local watchdogs, stale-command handling and emergency-stop integration.

## 4. Jetson integration

ROS 2 Jazzy was selected as the latest LTS release at the time of adoption (2025), with support through May 2029 compared to Humble's May 2027. The Raspberry Pi 5 running Ubuntu 24.04 supports Jazzy natively, while the macOS host runs Jazzy through Pixi/RoboStack. NVIDIA's JetPack 6.2.1, however, uses an Ubuntu 22.04-based environment, the native target of ROS 2 Humble. The accelerator node (Jetson) was therefore developed and evaluated independently pending a deployment decision.

The main options are a native Humble (JetPack 6), a containerized Jazzy (JetPack 6), or a custom Jazzy build (JetPack 6). Each affects dependency management, GPU driver/runtime compatibility and middleware interoperability. The [Jetson report](05-jetson-accelerator-platform.md) discusses these tradeoffs.

> Update (12.2026): NVIDIA announced [JetPack 7.2.x](https://developer.nvidia.com/embedded/jetpack) in June 2026 which now supports Jetson Orin with Ubuntu 24.04 LTS, making native ROS 2 Jazzy a promising option.

## 5. Sensor fusion and performance evaluation

The distributed architecture supports the [Sensor Fusion PoC](https://github.com/brittho/brei-perf), comparing EKF-based estimation and ST-kNN for missing-data reconstruction across heterogeneous sensor streams.

The evaluation considers reconstruction accuracy, acquisition timestamps, processing latency, delivery latency and sensor freshness under simulated dropouts.

[Back to overview](../README.md)
