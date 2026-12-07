# Camera Pipeline

**Camera tested:** OV5647, Sony IMX500, Sony IMX708

## 1. Camera stack on Ubuntu 24.04

Raspberry Pi's `libcamera` fork and `rpicam-apps` were built from source using Meson/Ninja, with PiSP pipeline support and GStreamer enabled.

| Failure | Resolution |
| --- | --- |
| Newer `rpicam-apps` required a newer FFmpeg/libavcodec API | Selected `rpicam-apps` v1.8.1 for the Ubuntu FFmpeg generation |
| libcamera C++ API mismatch | Added explicit `std::string` conversions in camera model handling |
| `Overwriting Request::controls() is not allowed` | Replaced assignment with `ControlList::MergePolicy::OverwriteExisting` merge and cleared staged controls |
| Source-built IPA/plugin discovery | Configured `LIBCAMERA_IPA_MODULE_PATH` and `GST_PLUGIN_PATH` for `/usr/local` installations |

**Pending:** The IMX500 was investigated as an alternative perception architecture, moving neural inference onto the sensor. IMX500 overlay and firmware did not resolve detection on Ubuntu. Ubuntu integration remains pending.
More on IMX500, visit [IMX500 E2E dataflow](https://link.excalidraw.com/readonly/Ouc0piq5ChPQ6IqQzZKg).

**Success:** The IMX708 and OV5647 were detected and tested.

## 2. Capture and publication path (IMX708)

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/0f642725-0910-405a-8531-d255b0b7fd94" />

**Fig. 1:** Camera data-flow diagram.

Unconstrained source caps caused `not-negotiated (-4)` errors. Explicit NV12/BT.709 caps established an ISP-compatible stream before downstream conversion.

A successful standalone GStreamer test logged:

| Boundary | Observed format |
| --- | --- |
| Selected sensor mode | 2304 × 1296 Bayer RAW |
| Configured output | 1280 × 1080 NV12 / Rec.709 |
| Application target | 640 × 480 BGR (publisher configuration) |

## 3. Publisher configuration

```python
pipeline = (
    "libcamerasrc ! "
    "video/x-raw,format=NV12,colorimetry=bt709 ! "
    "videoconvert ! videoscale ! "
    "video/x-raw,width=640,height=480,format=BGR ! "
    "appsink drop=true max-buffers=1 emit-signals=true"
)
```

The bounded appsink queue favors frame freshness over backlog retention. OpenCV captures BGR frames; `cv_bridge` encodes JPEG-backed `sensor_msgs/msg/CompressedImage` messages.

Publisher logs reached frame index 312. A shutdown error was addressed by guarding `rclpy.shutdown()` with `rclpy.ok()` and destroying the node explicitly.

## 4. Data movement

A 640 × 480 BGR frame contains 921,600 bytes before compression. At an illustrative 5 frames/s, the raw payload is 4.61 MB/s (36.9 Mb/s), excluding middleware overhead. JPEG trades encoding/decoding cost for reduced payload. These are calculated estimates, not measured throughput.

The pipeline exposes distinct stages for profiling capture, conversion, compression and transport.

[Back to overview](../README.md)
