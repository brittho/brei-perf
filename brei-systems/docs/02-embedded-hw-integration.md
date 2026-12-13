# Embedded Hardware Integration

**Relevant topics:** Linux device interfaces · RP1 · I²C · I²S

Migrating the PiDog hardware from Raspberry Pi OS to Ubuntu 24.04 required adapting vendor libraries, device permissions and peripheral initialization for ROS 2 userspace processes.

## 1. RP1 GPIO controller selection

<img width="20%" alt="ultrasonic" src="https://github.com/user-attachments/assets/6cd43397-b9d9-44ff-b42f-8ff7819dd272" />
<img width="21.65%" alt="touch-switch" src="https://github.com/user-attachments/assets/db3df25f-aa6f-4edf-88ab-b17fb0d5ef57" />

**Fig. 1:** Ultrasonic Sensor (HC-SR04) and Dual Touch Sensor (2 x `TTP223` touch sensor ICs)

Touch and ultrasonic sensing failed because the `robot_hat` lgpio backend opened the wrong GPIO controller. `gpiodetect` identified SoC controllers at `gpiochip0`–`gpiochip3` and the 54-line RP1 controller at `gpiochip4`.

Direct `pinctrl` and `gpioget` tests confirmed active-low touch inputs:

| Touch state | GPIO27 (RP1) | GPIO22 (RP1) |
| --- | --- | --- |
| Neither | 1 | 1 |
| First pad | 0 | 1 |
| Second pad | 1 | 0 |
| Both | 0 | 0 |

The same offsets on `gpiochip0` remained high. Changing `lgpio.gpiochip_open(0)` to `lgpio.gpiochip_open(4)` addressed the controller mismatch on this image. Controller indices depend on enumeration; identifying RP1 by label would make the fix portable.

## 2. Python module resolution

The initial patch appeared ineffective because Python imported the installed package rather than the edited source.

| Diagnostic | Finding / correction |
| --- | --- |
| `robot_hat.__file__` | Identified the loaded package |
| `sys.path` | Script directory took precedence over the source tree |
| `PYTHONPATH` | Exposed the intended local package |

Touch and ultrasonic operation were restored after correcting module resolution.

## 3. OS integration

| Boundary | Adaptation |
| --- | --- |
| Peripheral configuration | Device-tree configuration for I²C, SPI and audio |
| Device access | User groups and revised udev rules for GPIO, I²C, video and serial |
| Python dependencies | APT-managed native bindings and a Python 3.12 virtual environment with `--system-site-packages` |
| Vendor packages | Local adaptation rather than relying on the Raspberry Pi OS installation workflow |

This preserves access to distribution-provided bindings without requiring system-wide pip overrides. Group membership and device permissions were checked after reboot.

## 4. I²S audio

<img width="90%" alt="image" src="https://github.com/user-attachments/assets/34e13f3c-c155-45d9-8cf1-e385aeb6e424" />

**Fig. 2:** I²S audio stack.

| Layer | Configuration / diagnostic |
| --- | --- |
| Device tree | `googlevoicehat-soundcard` overlay |
| Driver enumeration | `aplay -l`, `arecord -l` |
| ALSA | `robothat` PCM configuration and mixer settings |
| Amplifier | GPIO12 enablement using `pinctrl`, built from source |
| User session | PulseAudio/PipeWire routing and gain |

## 5. Outcome

The adapted hardware interfaces support independent camera, IMU and ultrasonic ROS 2 publishers. Peripheral access can be diagnosed separately from middleware and perception workloads.

[Back to overview](../README.md)
