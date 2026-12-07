# Brei: Architecture of a Heterogeneous Robotic Computing Platform

**Britt Ho | Embedded systems · Distributed robotics · Hardware–software co-design**

## Overview

**Problem statement:** Brei is a quadruped robotics platform designed around multiple computing elements rather than a single onboard processor. Its central architectural problem is coordinating sensor acquisition, physical control and computationally intensive perception across heterogeneous devices with different operating systems, accelerator capabilities and resource constraints.

Brei provides a physical testbed to investigate RQs such as:
- How should computational workloads be partitioned across heterogeneous computing platforms?
- Under what conditions do the performance gains of GPU acceleration outweigh communication and data transfer overhead?
- How do workload placement and scheduling affect end-to-end perception and control latency?
- How do memory movement, power budgets, and thermal constraints influence performance and energy efficiency?
- How can asynchronous sensor streams be processed and fused efficiently under temporal misalignment, communication jitter, and sensor dropouts?

## 1. Compute architecture

The distributed ROS 2 graph spans heterogeneous compute platforms, including a Raspberry Pi 5 for hardware interfacing, a Jetson Orin Nano for accelerated inference, and an Apple M1 Max workstation for visualization, development and experimentation.

| Element | Platform | Responsibility |
| --- | --- | --- |
| Embodied sensing and actuation node | Raspberry Pi 5, 16 GB RAM; Ubuntu 24.04; ROS 2 Jazzy | Sensor acquisition, hardware abstraction, actuator interface and local execution |
| Host compute node | Apple M1 Max; macOS; Pixi/RoboStack ROS 2 Jazzy | Development, distributed processing, visualization and experiment orchestration |
| Accelerator node | Jetson Orin Nano; JetPack 6.2.1 / Jetson Linux R36.4.4 | GPU inference and computationally intensive perception; standalone experiments |
| Expansion target | Jetson AGX-class system | Potential higher-capacity accelerator node |

<img width="100%" alt="arch-diagram" src="https://github.com/user-attachments/assets/39e8b031-9129-4944-bfaa-f81de2451667" />

> **Fig 1:** Solid links represent existing communication paths and physical interfaces; dashed links indicate planned expansion. The Raspberry Pi and macOS host communicate via ROS 2 Jazzy using Cyclone DDS as the RMW implementation, with clocks synchronized via chrony (NTP). The Jetson Orin Nano has been independently configured and evaluated.

## 2. Physical and operating-system interfaces

The embodied node uses a PiDog chassis and SunFounder Robot HAT, with camera, inertial, ultrasonic and touch sensing. The platform exposes several fundamentally different data paths:

| Subsystem | Interface and software boundary |
| --- | --- |
| Camera | CSI sensor → capture front end / PiSP → libcamera → GStreamer |
| IMU | I²C → Linux device interface → sensor adapter |
| Ultrasonic and touch | RP1 GPIO → character-device interface → Python hardware adapter |
| Actuation | Robot HAT servo interface → local motion software |
| Audio | I²S soundcard → ALSA PCM/mixer → user-space audio routing |

The operating-system work includes device-tree configuration, non-root device access, source builds of native camera libraries, and adaptation of vendor Python packages to Ubuntu. These interfaces are detailed in [the hardware report](02-embedded-hardware-integration.md) and [camera report](03-camera-pipeline.md).

## 3. Distributed execution model

The Pi and Mac share a ROS 2 Jazzy middleware environment despite different OS package managers. The Pi uses native Ubuntu packages and the Mac uses a Pixi-managed RoboStack environment. DDS provides discovery and topic transport across the Wi-Fi network.

Camera, IMU and ultrasonic publishers provide the acquisition side of the sensor-processing architecture. Keeping acquisition close to the physical interfaces allows remote compute to operate on structured messages rather than depend on direct access to device files.

An intended design principle is to keep time-sensitive hardware actions local and treat remote inference results as asynchronous inputs. This avoids tying basic actuator responsiveness to network delays. Local watchdogs, stale-command handling and physical emergency-stop integration are natural safety requirements for this partition.

## 4. Jetson deployment decision

The Orin Nano runs the JetPack 6.2.1 stack, whose Ubuntu 22.04 userspace aligns with ROS 2 Humble, whereas the Pi runs Ubuntu 24.04 and Jazzy. Rather than force a premature platform-wide choice, I developed and tested the accelerator environment separately.

The main options are a native Humble environment, a compatible Jazzy container, or a custom Jazzy build. Each affects dependency management, GPU driver/runtime compatibility and middleware interoperability. The [Jetson report](05-jetson-accelerator-platform.md) discusses these tradeoffs.

## 5. Research direction: sensor reliability and performance

The distributed architecture supports the [Sensor Fusion PoC](https://github.com/brittho/brei-perf), which investigates missing-data reconstruction using EKF-based estimation and ST-kNN. Heterogeneous sensor rates, timestamp accuracy and missing observations make the problem both statistical and systems-oriented.

A useful experimental design records acquisition time, processing delay, delivery time and inference duration separately. This allows reconstruction accuracy to be analyzed alongside computational cost and sensor freshness rather than as an isolated algorithm metric.

The platform also provides a setting for studying partitioning, transport overhead, GPU execution, energy per inference and thermal constraints. Those measurements can guide decisions about which workloads belong on the embodied node and which should be offloaded to the accelerator.

[Back to overview](../README.md)
