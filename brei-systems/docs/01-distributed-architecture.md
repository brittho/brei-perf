# Brei Architecture

## Overview

**Problem statement:** Coordinating sensor acquisition, physical control and computationally intensive perception across heterogeneous devices with different operating systems, accelerator capabilities and resource constraints.

Brei provides a physical testbed to investigate RQs such as:
- How should workloads be partitioned and scheduled across heterogeneous computing platforms to minimize end-to-end perception and control latency?
- Under what conditions do the performance gains of GPU acceleration outweigh communication and data transfer overhead?
- How do memory movement, power budgets and thermal constraints influence performance and energy efficiency?
- How can asynchronous sensor streams be processed and fused efficiently under temporal misalignment, communication jitter and sensor dropouts?

## 1. Compute architecture

<img width="100%" alt="arch-diagram" src="https://github.com/user-attachments/assets/39e8b031-9129-4944-bfaa-f81de2451667" />

**Fig 1:** Solid links represent existing communication paths and physical interfaces. The Raspberry Pi and macOS host communicate via ROS 2 Jazzy using Cyclone DDS (rmw_cyclonedds_cpp), with clocks synchronized via chrony (NTP).

> The Jetson Orin Nano has been independently configured and evaluated.

| Node | Hardware | Software environment | Role |
| --- | --- | --- | --- |
| Embodied | Raspberry Pi 5, 16 GB RAM | Ubuntu 24.04, ROS 2 Jazzy | Hardware interfacing: Sensor acquisition, actuation, local execution |
| Host | Apple M1 Max | macOS, Pixi/RoboStack ROS 2 Jazzy | Workstation: Development, distributed processing, visualization |
| Accelerator | Jetson Orin Nano | JetPack 6.2.1,  L4T R36.4.4 | Accelerated inference: GPU inference, perception, standalone experiments |
| Expansion | Jetson AGX-class | TBD | Potential higher-capacity accelerator node |

## 2. Physical and operating-system interfaces

The platform exposes several fundamentally different data paths:
<img width="70=%" alt="image" src="https://github.com/user-attachments/assets/eea15886-555a-4c17-9b47-88bc4439ee72" />

| Subsystem | Interface and software boundary |
| --- | --- |
| Camera | CSI sensor → capture front end / PiSP → libcamera → GStreamer |
| IMU | I²C → Linux device interface → sensor adapter |
| Ultrasonic / touch | RP1 GPIO → character-device interface → Python hardware adapter |
| Servos | Robot HAT servo interface → local motion software |
| Audio | I²S soundcard → ALSA PCM/mixer → user-space audio routing |

> Physical testbed: SunFounder PiDog chassis and Robot HAT V5.

The operating-system work includes device-tree configuration, non-root device access, source builds of native camera libraries, and adaptation of vendor Python packages to Ubuntu. These interfaces are detailed in [the hardware report](02-embedded-hardware-integration.md) and [camera report](03-camera-pipeline.md).

## 3. Distributed execution model

DDS provides discovery and topic transport over Wi-Fi across native Ubuntu and Pixi-managed RoboStack environments.

Camera, IMU and ultrasonic publishers abstract physical interfaces into ROS 2 messages, decoupling remote computation from direct hardware access.

Time-sensitive hardware actions are intended to remain local, with remote inference results consumed asynchronously. This partition limits dependence on network latency and motivates local watchdogs, stale-command handling and emergency-stop integration.

## 4. Jetson deployment decision

ROS 2 Jazzy was selected as the latest LTS release at the time of adoption, with support through May 2029 compared to Humble's May 2027. The Raspberry Pi 5 running Ubuntu 24.04 supports Jazzy natively, while the macOS host runs Jazzy through Pixi/RoboStack. NVIDIA's JetPack 6.2.1, however, uses an Ubuntu 22.04-based environment, the native target of ROS 2 Humble. The accelerator node was therefore developed and evaluated independently pending a deployment decision.

The main options are a native Humble, a containerized Jazzy, or a custom Jazzy build. Each affects dependency management, GPU driver/runtime compatibility and middleware interoperability. The [Jetson report](05-jetson-accelerator-platform.md) discusses these tradeoffs.

## 5. Sensor fusion and performance evaluation

The distributed architecture supports the [Sensor Fusion PoC](https://github.com/brittho/brei-perf), comparing EKF-based estimation and ST-kNN for missing-data reconstruction across heterogeneous sensor streams.

The evaluation considers reconstruction accuracy, acquisition timestamps, processing latency, delivery latency and sensor freshness under simulated dropouts.

[Back to overview](../README.md)
