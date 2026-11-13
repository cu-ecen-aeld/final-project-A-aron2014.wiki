# Project Overview: ROS 2 Lidar Node on Embedded Linux

Oct 31, 2026 · @Aaron

## Overview

This project builds a custom Yocto Linux image for a Raspberry Pi 4 that runs ROS 2 natively, with no container, and publishes 360° scans from an LDROBOT D500 DTOF lidar as `sensor_msgs/LaserScan` messages. A C++ driver node reads the lidar over the Pi's GPIO UART, validates and assembles its packets into full revolutions, and publishes them at the sensor's nominal 10 Hz. systemd starts the node at boot, and a host laptop on the same network views the scans live in RViz2.

**Diagram** 

![[alt](https://github.com/cu-ecen-aeld/final-project-A-aron2014/blob/main/Lidar_Diagram.png)](url)

**Goals**

- A reproducible Yocto image (Wrynose: openembedded-core + meta-raspberrypi + meta-ros) defined entirely in layers and recipes in this repository.
- A userspace lidar driver node: serial reader thread, packet framing and CRC check, full-scan assembly, `LaserScan` publisher.
- Hands-off startup: power on the Pi and scans appear on the host's `/scan` topic with no login or manual commands.
- Host-side unit tests for the packet parser.
- Stretch: move packet parsing into a serdev kernel driver that exposes complete, timestamped scans at `/dev/lidar0`, with the ROS 2 node reading from it instead of the raw UART.
- Stretch: package the same node as a Docker container (ROS 2 Jazzy, arm64), run it on the same Yocto image, and compare native and containerized deployment on boot-to-first-scan time, image size, and scan-to-host latency.

**Motivation**

Production robots increasingly deploy ROS 2 natively on embedded Linux, with the OS image, services, and sensor drivers managed together rather than inside an application container. This project practices that full path for one sensor, including hardware bring-up, a minimal custom distribution, a driver written against the device's binary protocol, and a service that runs unattended. It also builds sensor-driver skills that carry directly into autonomy and GN&C work, where scan timing and data integrity matter greatly.

## Target Build System

**Yocto 6.0 "Wrynose"**, the current LTS release, supported until April 2030 ([announcement](https://www.yoctoproject.org/?p=102509)), with ROS 2 Jazzy from meta-ros. Yocto is chosen over Buildroot because ROS 2 has a maintained Yocto layer, [meta-ros](https://github.com/ros/meta-ros), whose `meta-ros2-jazzy` layer has a [wrynose branch](https://layers.openembedded.org/layerindex/recipe/512902/); Buildroot has no maintained ROS 2 package set.

Wrynose deprecates the poky combo repository. Layers come directly from openembedded-core, BitBake, and meta-yocto, fetched and configured with the new `bitbake-setup` tool.

| Layer / repository | Role |
| --- | --- |
| openembedded-core + BitBake | Core metadata and build engine |
| meta-yocto | Poky reference distro configuration; the image sets `INIT_MANAGER = "systemd"` because Poky still defaults to sysvinit |
| [meta-raspberrypi](https://github.com/agherzan/meta-raspberrypi) | Raspberry Pi 4 BSP: kernel, firmware, `config.txt` overlays, UART enable; wrynose branch |
| [meta-openembedded](https://github.com/openembedded/meta-openembedded) | Dependencies required by meta-ros (meta-oe, meta-python, meta-networking) |
| [meta-ros](https://github.com/ros/meta-ros) (wrynose) | `meta-ros-common`, `meta-ros2`, `meta-ros2-jazzy`: rclcpp, sensor\_msgs, DDS middleware |
| meta-aesd (this project) | Custom image, lidar node recipe, systemd unit, UART config |
| [meta-virtualization](https://git.yoctoproject.org/meta-virtualization) | Stretch only: Docker engine and containerd |

The image uses systemd as its init manager. Application code is cross-compiled on the host with the Yocto SDK (`bitbake <image> -c populate_sdk`), so the Pi only runs and tests the resulting binaries.

Build host: Wrynose lists 32 GB RAM and 140 GB of disk as host requirements, mainly for LLVM ([CNX Software](https://www.cnx-software.com/2026/05/14/yocto-project-6-0-wrynose-released-with-linux-6-18-lts/)). The first full meta-ros build opens Sprint 1, so build-host problems surface early.

## Hardware Platform

One Raspberry Pi 4 Model B and one LDROBOT D500 lidar kit, both sourced by me; no department hardware is needed. The Pi 4 is supported in Yocto through [meta-raspberrypi](https://github.com/agherzan/meta-raspberrypi) ([documentation](https://meta-raspberrypi.readthedocs.io/)), and the course's Yocto platform notes are on the [yocto-assignments-base wiki](https://github.com/cu-ecen-aeld/yocto-assignments-base/wiki).

| Item | Detail |
| --- | --- |
| Raspberry Pi 4 Model B | BCM2711, 64-bit (aarch64); target board |
| [LDROBOT D500 kit](https://www.waveshare.com/wiki/D500_LiDAR_Kit) | STL-19P DTOF lidar, CP2102 USB adapter board, cables |
| Range | 0.03–12 m (80% reflective target) |
| Scan rate / sample rate | 10 Hz typical / 5000 samples per second |
| Interface | UART, 230400 baud, 8N1, no flow control; one-way, streams data on power-up with no commands |
| Power | 5 V, 290 mA |
| Host laptop | Runs RViz2 on the same network as the Pi |

**Wiring (GPIO UART, primary path)**

| Lidar pin | Signal | Raspberry Pi 4 header pin |
| --- | --- | --- |
| 1 | Tx, 3.3 V logic | Pin 10, GPIO15 (RXD) |
| 2 | PWM motor control | Not connected: lidar uses internal 10 Hz speed control |
| 3 | GND | Pin 6, GND |
| 4 | P5V | Pin 2 or 4, 5 V |

The lidar's 3.3 V Tx matches the Pi's GPIO levels, so no level shifter is needed. The Pi 4's full PL011 UART is assigned to Bluetooth by default; the image will move it to GPIO14/15 (`dtoverlay=disable-bt`) so the lidar appears at `/dev/ttyAMA0`. The kit's CP2102 USB adapter (`/dev/ttyUSB0`) is the fallback for early bring-up.

## Open Source Projects Used

The lidar driver node is written from scratch; the projects below are either built into the image or used only as protocol references.

| Project | How it is used |
| --- | --- |
| [meta-ros](https://github.com/ros/meta-ros) | Yocto layers that build ROS 2 Jazzy into the image |
| [ROS 2 Jazzy](https://docs.ros.org/en/jazzy/) (rclcpp, sensor\_msgs) | Node framework and `LaserScan` message type on the target |
| [RViz2](https://github.com/ros2/rviz) | Scan visualization on the host laptop only |
| [meta-raspberrypi](https://github.com/agherzan/meta-raspberrypi) | Raspberry Pi 4 BSP layer |
| [meta-openembedded](https://github.com/openembedded/meta-openembedded) | Dependency layers for meta-ros |
| [ldlidar\_stl\_ros2](https://github.com/ldrobotSensorTeam/ldlidar_stl_ros2) | Vendor ROS 2 driver; protocol reference and output comparison, not linked into this project |
| [ldrobot-lidar-stl](https://github.com/pschatzmann/ldrobot-lidar-stl) | STL-19P / LD19 parser library; protocol reference only |
| [STL-19P datasheet](https://files.waveshare.com/wiki/D500-LiDAR-Kit/LDROBOT_STL-19P_Datasheet_EN_v1.0%281%29.pdf) | Electrical, timing, and packet format specification |
| [meta-virtualization](https://git.yoctoproject.org/meta-virtualization) | Stretch: Docker engine and containerd in the Yocto image |
| [Official ROS Docker images](https://hub.docker.com/_/ros) | Stretch: `ros:jazzy` arm64 base for the container build |

## Previously Discussed Content

The project reuses four pieces of earlier assignment work directly and builds on the course's systems-programming material.

**Reused from assignments**

- **aesd-circular-buffer** (aesdchar assignments): the same fixed-size ring buffer, compiled in userspace, sits between the serial reader thread and the publisher so a slow publish never drops UART bytes. If the stretch kernel driver is built, the buffer moves into the kernel as it did for aesdchar.
- **aesdsocket** daemon practices: syslog logging, clean shutdown on SIGINT/SIGTERM, and a worker pthread sharing data with the main thread under a mutex.
- **Yocto assignment layer pattern**: the custom `meta-aesd` layer, an image recipe, and an application recipe that fetches source from a separate Git repository pinned by `SRCREV`.
- **Unity unit tests** (assignment 1): host-side tests for packet framing, CRC, and scan assembly.

**Course material applied**

- POSIX file I/O on a character device (`/dev/ttyAMA0`) and blocking reads.
- pthreads, mutexes, and condition variables for the reader/publisher handoff.
- Cross-compilation toolchains and target sysroots.
- Kernel versus userspace boundaries: the userspace node uses the kernel's existing PL011 UART driver; the stretch goal moves protocol handling into a kernel driver.

## New Content

**Discussed in class but not used in a previous assignment**

- **systemd service management**: the image uses systemd instead of the SysV init scripts from the assignments; a unit starts the lidar node at boot and restarts it on failure.
- **Device tree overlays and boot configuration**: enabling the PL011 UART on GPIO14/15 through meta-raspberrypi's `config.txt` handling.
- **Yocto SDK cross-development**: building and debugging the node on the host against the image's sysroot with `populate_sdk`, instead of only building inside BitBake.
- **Serial port configuration** with `termios`: raw mode, 230400 baud, 8N1, read timeouts.

**Not yet discussed in class**

- **ROS 2**: nodes, the rclcpp executor, DDS discovery across the network, QoS settings for sensor data, and the `sensor_msgs/LaserScan` message.
- **meta-ros integration**: building a ROS 2 distribution and an ament\_cmake package as Yocto recipes.
- **STL-19P binary protocol**: header sync, fixed-length packets, CRC-8 check, and interpolating per-point angles between each packet's start and end angle.
- **Stretch: serdev kernel driver**: binding a driver to the UART through a device tree node, parsing packets in the kernel, and exposing timestamped scans at `/dev/lidar0` with blocking `read()`, `poll()`, and `ioctl()`.
- **Stretch: containerized deployment**: adding Docker to the image through meta-virtualization, building an arm64 ROS 2 container, passing `/dev/ttyAMA0` into it, configuring host networking and shared memory so DDS discovery and transport behave as in the native build, and starting the container from systemd.

## Shared Material

N/A. This project is not shared with another course, and it uses no components from previous semesters' projects. All driver, node, recipe, and test code is written for this course.

## Source Code Organization

Two code repositories: the course-created final project repository holds the Yocto build, and a second repository holds the ROS 2 node, which the Yocto recipe fetches by `SRCREV` as in the Yocto assignment.

| Repository | Contents |
| --- | --- |
| Final project repo (course-created, link TBD) | This wiki, README, build scripts, a bitbake-setup configuration pinning openembedded-core, BitBake, meta-yocto, meta-raspberrypi, meta-openembedded, meta-ros, and the `meta-aesd` layer |
| `aesd-lidar-node` (link TBD) | ROS 2 ament\_cmake package: driver node, parser library, Unity tests, launch and parameter files |
| GitHub Project for scheduling (link TBD) | Public repository hosting the Projects board |

```
meta-aesd/
├── conf/layer.conf
├── recipes-core/images/aesd-lidar-image.bb
├── recipes-bsp/rpi-config/            # UART enable, disable-bt overlay
├── recipes-ros/aesd-lidar-node/
│   ├── aesd-lidar-node_git.bb         # fetches aesd-lidar-node by SRCREV
│   └── files/aesd-lidar-node.service
└── recipes-kernel/lidar-serdev/       # stretch: out-of-tree kernel module

aesd-lidar-node/
├── src/stl19p_parser.c                # framing, CRC-8, scan assembly
├── src/serial_port.c                  # termios setup, reader thread
├── src/lidar_node.cpp                 # rclcpp node, LaserScan publisher
├── test/                              # Unity tests, host build
└── launch/, config/
```

## Group Overview

Individual project. Aaron ([A-aron2014](https://github.com/A-aron2014)) owns all work: Yocto image and layers, hardware bring-up, the lidar driver node, tests, and the stretch kernel driver.

## Schedule Page

Schedule page and GitHub Project board: link TBD. Work is split across three sprints of roughly 10–15 hours each, with the riskiest item, the first meta-ros build, at the start of Sprint 1.

| Sprint | Deliverables | Done when |
| --- | --- | --- |
| 1. Bring-up | Yocto image with meta-ros building for the Pi 4; GPIO UART enabled; lidar wired; userspace parser prototype; Unity tests for framing and CRC | Pi boots the custom image, `ros2` CLI runs on target, and the prototype prints valid packets from `/dev/ttyAMA0` |
| 2. Driver node | rclcpp node with reader thread, ring buffer, scan assembly, `LaserScan` publisher; recipe in `meta-aesd`; Yocto SDK workflow | RViz2 on the host shows live scans from the Pi at about 10 Hz |
| 3. Integration | systemd unit; parameters and launch file; boot-to-first-scan and CRC-error measurements; documentation and demo video. Stretch: Docker deployment with a native vs. container comparison; serdev kernel driver at `/dev/lidar0` | Power-on to scans on the host with no manual steps; results and demo posted to the wiki |

## Sources

- [D500 LiDAR Kit, Waveshare wiki](https://www.waveshare.com/wiki/D500_LiDAR_Kit): specifications, pinout, UART settings
- [STL-19P datasheet](https://files.waveshare.com/wiki/D500-LiDAR-Kit/LDROBOT_STL-19P_Datasheet_EN_v1.0%281%29.pdf)
- [Yocto Project 6.0 "Wrynose" announcement](https://www.yoctoproject.org/?p=102509): LTS dates, bitbake-setup, poky repository deprecation, init defaults
- [Yocto 6.0 release coverage, CNX Software](https://www.cnx-software.com/2026/05/14/yocto-project-6-0-wrynose-released-with-linux-6-18-lts/): kernel 6.18, host requirements
- [meta-ros2-jazzy, OpenEmbedded layer index](https://layers.openembedded.org/layerindex/recipe/512902/): wrynose branch support
- [AESD Project Overview template](https://github.com/cu-ecen-aeld/final-project-assignment-dwalkes/wiki/Project-Overview)
- [AESD Supported Hardware Platforms](https://github.com/cu-ecen-aeld/aesd-assignments/wiki/Supported-Hardware-Platforms)
