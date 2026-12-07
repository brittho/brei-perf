# Brei: Architecture of a Heterogeneous Robotic Computing Platform

**Britt Ho | Embedded systems · Distributed robotics · Hardware–software co-design**

## Overview

**Problem statement:** Brei is a quadruped robotics platform designed around multiple computing elements rather than a single onboard processor. Its central architectural problem is coordinating sensor acquisition, physical control and computationally intensive perception across heterogeneous devices with different operating systems, accelerator capabilities and resource constraints.

**Compute architecture:** The Raspberry Pi 5 handles the embodied hardware interface, while the Jetson Orin Nano provides a development target for accelerated inference and higher-level computation. An Apple Silicon workstation participates in the distributed ROS environment and supports visualization, development and experimentation.

## 1. Compute architecture

| Element | Platform | Responsibility |
| --- | --- | --- |
| Embodied sensing and actuation node | Raspberry Pi 5, 16 GB RAM; Ubuntu 24.04; ROS 2 Jazzy | Sensor acquisition, hardware abstraction, actuator interface and local execution |
| Accelerator node | Jetson Orin Nano; JetPack 6.2.1 / Jetson Linux R36.4.4 | GPU inference and computationally intensive perception; standalone experiments |
| Host compute node | Apple M1 Max; macOS; Pixi/RoboStack ROS 2 Jazzy | Development, distributed processing, visualization and experiment orchestration |
| Expansion target | Jetson AGX-class system | Potential higher-capacity accelerator node |

```mermaid
flowchart LR
    S["Camera / IMU / ultrasonic / touch"] --> P["Raspberry Pi 5 — embodied node"]
    P --> A["Robot HAT / servo actuators"]
    P <-->|"ROS 2 Jazzy / DDS over Wi-Fi"| M["macOS / M1 Max"]
    P -.->|"Planned ROS integration"| J["Jetson Orin Nano"]
    M -.->|"Planned ROS integration"| J
    J -.-> X["Future AGX-class compute"]
```

Solid links denote the existing robot/host architecture and physical interfaces; dashed links describe the intended expansion. The Pi and macOS host communicate using Jazzy. The Jetson has been configured and exercised independently.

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
