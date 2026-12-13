# Jetson Orin Nano: Accelerator Platform and Runtime Integration

**Relevant topics:** ARM64 Linux · CUDA · TensorRT · ELF linking

## 1. Environment

| Component | Configuration |
| --- | --- |
| Accelerator | NVIDIA Jetson Orin Nano |
| BSP | JetPack 6.2.1 / Jetson Linux R36.4.4 |
| OS | Ubuntu 22.04-based, ARM64 |
| CUDA | 12.6 |
| TensorRT | 10.3.0 (`10.3.0.30-1+cuda12.5`) |
| Profiling | Nsight Systems 2024.5.4; Nsight Compute installed |
| Development | NVMe storage, NVIDIA container runtime, Pixi-managed ONNX tooling |

## 2. Native runtime dependency failure

`trtexec` failed to load `libnvinfer_plugin.so.10` despite TensorRT being installed. ELF dependency inspection identified:

```text
libnvdla_compiler.so => not found
libcudla.so.1       => not found
```
<img width="40%" alt="trtexec-dependency" src="https://github.com/user-attachments/assets/75045f0c-c98c-4723-a170-e2c39cf2c14c" />

## 3. Troubleshooting

| Diagnostic | Finding / action |
| --- | --- |
| BSP and package inspection | Confirmed installed R36.4.4 and TensorRT versions |
| `ldd` on plugin | Identified unresolved DLA and cuDLA dependencies |
| APT simulation | Selected matching packages without a broader BSP upgrade |
| Package installation | `nvidia-l4t-dla-compiler=36.4.4-20250616085344`, `libcudla-12-6` |
| `ldconfig -p` / `sudo ldconfig` | Refreshed loader cache after confirming libraries existed |
| Engine compilation | Baseline and exposed-output ONNX graphs built successfully |

The repair separated package availability, shared-library visibility and executable validation. CUDA execution was subsequently profiled with Nsight Systems.

The graph-topology and operator-fusion results are documented separately in [tensorrt-topology-fusion](https://github.com/brittho/tensorrt-topology-fusion).

## 4. ROS 2 deployment

Jazzy was selected for the Pi–macOS graph as the latest LTS at adoption (support through May 2029 versus Humble's May 2027). JetPack 6.2.1 is Ubuntu 22.04-based, the native Ubuntu target of Humble; Jazzy targets Ubuntu 24.04.

| Candidate | Primary trade-off |
| --- | --- |
| Native Humble | Host OS compatibility vs. mixed-distribution interoperability |
| Containerized Jazzy | Distribution consistency vs. NVIDIA runtime and DDS networking integration |
| Source-built Jazzy | Build flexibility vs. dependency and maintenance complexity |

The accelerator has been configured and evaluated independently. ROS 2 integration remains pending deployment selection and compatibility testing.

[Back to overview](../README.md)
