# Brei | Heterogeneous Embedded Robotics

**Britt Ho · Independent R&D · 2025–present**

Brei is a distributed robotic computing platform built around a quadruped, with an emphasis on hardware–software co-design for perception, embedded control and accelerated inference. The architecture separates physical I/O from computationally intensive workloads so that sensing, communication and execution can be characterized independently.

The Raspberry Pi 5 (16 GB) serves as the embodied sensing and actuation node. An Apple M1 Max host participates in the ROS 2 Jazzy network through Pixi/RoboStack. The NVIDIA Jetson Orin Nano serves as the accelerator development platform, with integration into the distributed ROS graph planned after selection of the deployment stack.

<img width="60%" height="625" alt="arch" src="https://github.com/user-attachments/assets/8ed9ec90-7bfc-4444-b356-6acf22c6ae23" />

## Engineering reports

| Report | Focus |
| --- | --- |
| [01 — Distributed architecture](docs/01-distributed-architecture.md) | Compute partitioning, hardware interfaces and deployment strategy |
| [02 — Embedded hardware integration](docs/02-embedded-hardware-integration.md) | RP1 GPIO, I²C, device tree, I²S audio and Linux hardware abstraction |
| [03 — Camera acquisition and image transport](docs/03-camera-pipeline.md) | CSI, PiSP, libcamera, GStreamer, native builds and ROS image publication |
| [04 — Distributed middleware and synchronization](docs/04-distributed-middleware.md) | ROS 2, DDS, multicast, ARM64 interoperability and clock synchronization |
| [05 — Jetson accelerator platform](docs/05-jetson-accelerator-platform.md) | JetPack, CUDA, runtime dependencies, ELF linking and deployment options |

> The main Brei implementation is maintained privately. These technical reports describe selected engineering work and interfaces.
## Related research

- [brei-perf](https://github.com/brittho/brei-perf): Sensor Fusion PoC, a benchmarking framework for comparing EKF-based estimation and spatiotemporal k-nearest neighbors (ST-kNN) for missing-data reconstruction across heterogeneous sensor streams.
- [tensorrt-topology-fusion](https://github.com/brittho/tensorrt-topology-fusion): Independent GPU inference study on how graph topology affects TensorRT operator fusion and CUDA execution on Jetson.
