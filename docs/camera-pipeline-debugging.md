# Debugging the Raspberry Pi Camera-to-ROS 2 Pipeline

## Context

While developing the Sensor Fusion PoC, I encountered several issues getting a Raspberry Pi camera to stream through a ROS 2 image publisher on Ubuntu.

The pipeline involved multiple hardware and software layers:

`Camera sensor → libcamera → Raspberry Pi ISP → GStreamer → OpenCV/CvBridge → ROS 2`

The publisher was designed to capture frames using OpenCV's GStreamer backend, encode them as JPEG images through CvBridge, and publish them as ROS 2 `sensor_msgs/msg/CompressedImage` messages.

## 1. Camera Discovery and Library Paths

The initial publisher failed to initialize the camera:

```text
CRITICAL: Could not open libcamera pipeline!
No IPA found in '/usr/lib/aarch64-linux-gnu/libcamera'
Could not find any supported camera on this system
```

I began by checking whether the camera was recognized independently of the ROS 2 publisher using `rpicam-hello --list-cameras`.

I also compared the libcamera installation paths between a Raspberry Pi running Raspberry Pi OS and the Ubuntu installation.

The source-built libcamera installation on Ubuntu placed its IPA modules and GStreamer plugin under `/usr/local/lib/aarch64-linux-gnu/`, rather than the paths initially being searched.

I configured the runtime environment to point to the source-built components:

```bash
export LIBCAMERA_IPA_MODULE_PATH=/usr/local/lib/aarch64-linux-gnu/libcamera
export GST_PLUGIN_PATH=/usr/local/lib/aarch64-linux-gnu/gstreamer-1.0:$GST_PLUGIN_PATH
```

After this change, the logs showed that the camera could be registered, configured, and associated with its sensor tuning file. However, the video pipeline still failed to stream frames.

## 2. GStreamer Capability Negotiation

The next failure occurred during stream initialization:

```text
Embedded video playback halted
Internal data stream error
unable to start pipeline
```

I investigated the formats and resolutions being negotiated between `libcamerasrc`, the image-processing pipeline, and the downstream GStreamer elements.

Several configurations were unsuccessful, including attempts to:

- Request the target 640×480 resolution directly from `libcamerasrc`.
- Move resizing into a separate `videoscale` stage.
- Request a sensor resolution explicitly before resizing.
- Experiment with `video/x-bayer` caps.

The logs showed that the camera could select sensor formats and configure streams, but the downstream pipeline still failed.

A key breakthrough came from testing the camera independently of the ROS 2 publisher:

```bash
gst-launch-1.0 libcamerasrc ! \
  video/x-raw,format=NV12,colorimetry=bt709 ! \
  videoconvert ! fakesink
```

This pipeline successfully transitioned to PLAYING. The logs showed an NV12/Rec709 output stream at 1280×1080, with the underlying sensor configured using a raw Bayer format.

This established that a compatible NV12 output could be negotiated through the camera processing pipeline.

## 3. Working Publisher Pipeline

Based on the successful standalone test, I updated the OpenCV GStreamer pipeline to explicitly request NV12, convert the frames into BGR format, and resize them before handing them to OpenCV.

```python
f_width = 640
f_height = 480

pipeline = (
    "libcamerasrc ! "
    "video/x-raw,format=NV12,colorimetry=bt709 ! "
    "videoconvert ! "
    "videoscale ! "
    f"video/x-raw,width={f_width},height={f_height},format=BGR ! "
    "appsink drop=true max-buffers=1 emit-signals=true"
)
```

The publisher subsequently captured and published compressed image frames successfully through ROS 2.

The important distinction was between the raw sensor format and the processed image format exposed to downstream software. Explicit format negotiation made that boundary compatible with the rest of the pipeline.

## 4. Shutdown Handling

After the stream was working, I encountered a separate issue when terminating the publisher with Ctrl+C:

```text
RCLError: failed to shutdown:
rcl_shutdown already called on the given context
```

I added a context-state check before shutting down ROS 2:

```python
finally:
    image_publisher.destroy_node()

    if rclpy.ok():
        rclpy.shutdown()
```

This avoided calling `rclpy.shutdown()` after the context had already been shut down.

## 5. Takeaways

What made this debugging experience challenging was that the failures occurred at different interfaces in the same pipeline.

The initial problem involved locating the correct libcamera components. The subsequent stream failure involved determining which image representations could be negotiated between the camera-processing stack and downstream software.

Rather than treating the failure as a single ROS 2 or OpenCV issue, I had to inspect the behavior of individual stages and test the assumptions made at their boundaries.

The experience reinforced how data representations, hardware interfaces, and software integration constraints can determine whether an otherwise valid processing pipeline executes successfully.
