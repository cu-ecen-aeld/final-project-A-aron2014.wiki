# Project Overview: ROS 2 Lidar Node on Embedded Linux

Oct 31, 2026 · @Aaron

## Overview

This project builds a custom Yocto Linux image for a Raspberry Pi 4 that runs ROS 2 natively, with no container, and publishes 360° scans from an LDROBOT D500 DTOF lidar as `sensor_msgs/LaserScan` messages. A C++ driver node reads the lidar over the kit's CP2102 USB-to-UART adapter, validates and assembles its packets into full revolutions, and publishes them at the sensor's nominal 10 Hz. systemd starts the node at boot, and a host laptop on the same network views the scans live in RViz2 over a Zenoh bridge that tunnels DDS traffic across the link (added to work around Docker Desktop's NAT on the viewer side; see Open Source Projects Used).

As a stretch goal, the same parser also runs *inside* a custom kernel module, reachable at `/dev/lidar0` via blocking `read()`, `poll()`, and an `ioctl()` for stats — proven out standalone against live hardware, with an optional (defaults-off) path for the ROS node to consume it directly instead of parsing the UART itself.

**Diagram**

![alt](https://github.com/cu-ecen-aeld/final-project-A-aron2014/blob/main/Lidar_Diagram.png)

**Goals**

- A reproducible Yocto image (Wrynose: openembedded-core + meta-raspberrypi + meta-ros) defined entirely in layers and recipes in this repository. **Done.**
- A userspace lidar driver node: serial reader thread, packet framing and CRC check, full-scan assembly, `LaserScan` publisher. **Done.**
- Hands-off startup: power on the Pi and scans appear on the host's `/scan` topic with no login or manual commands. **Done and verified**, including across the Zenoh bridge to the host.
- Host-side unit tests for the packet parser. **Written (Unity, covers a valid packet, a bad CRC, resync after garbage, and scan wrap at 360°) but descoped from this submission for time** — the test code exists in the `aesd-lidar-module/test/` tree but isn't committed.
- Stretch: move packet parsing into a serdev kernel driver that exposes complete, timestamped scans at `/dev/lidar0`, with the ROS 2 node reading from it instead of the raw UART. **Partially done** — see "Stretch goal: kernel module" below for the honest breakdown of what landed versus what didn't.
- Stretch: package the same node as a Docker container (ROS 2 Jazzy, arm64), run it on the same Yocto image, and compare native and containerized deployment on boot-to-first-scan time, image size, and scan-to-host latency. **Not attempted** — the project's own schedule only expected one of the two stretch goals to be reached; the kernel module work is the one that was pursued.

**Motivation**

Production robots increasingly deploy ROS 2 natively on embedded Linux, with the OS image, services, and sensor drivers managed together rather than inside an application container. This project practices that full path for one sensor, including hardware bring-up, a minimal custom distribution, a driver written against the device's binary protocol, and a service that runs unattended. It also builds sensor-driver skills that carry directly into autonomy and GN&C work, where scan timing and data integrity matter greatly.

### Stretch goal: kernel module, honestly assessed

The kernel module (`aesdlidar.ko`) reuses the exact same parser/scan-assembly source as the userspace node, compiled a second time for `__KERNEL__`, and exposes `/dev/lidar0` with blocking `read()` (one assembled scan per call), `poll()`, and `ioctl()` for stats/flush — all verified against live hardware with its own test tools, independent of ROS. Two things didn't end up matching the original plan, for reasons worth stating rather than glossing over:

- **Input mechanism**: the plan called for serdev, binding to the UART through a device-tree node on the Pi's own PL011 controller (`/dev/ttyAMA0`, via the GPIO wiring below). That never happened — the GPIO wiring was never completed, and serdev fundamentally can't bind to a USB-serial device like `/dev/ttyUSB0` anyway (serdev controllers are device-tree-described; a USB adapter is discovered dynamically and has no device-tree node to bind through). What's implemented instead is a `tty_ldisc_ops` line discipline (`N_DEVELOPMENT`), attached to `/dev/ttyUSB0` by `ioctl(fd, TIOCSETD, ...)` — the mechanism real in-tree line disciplines (PPP, HDLC, GSM 0710 mux) use, just not the serdev path specifically.
- **ROS node integration**: attempted (a `source` launch parameter switches the node between parsing `ttyUSB0` itself and reading `/dev/lidar0`), but not kept as the default — it proved unreliable in practice (an `ioctl` occasionally returning `EINTR` during startup, and open questions about whether the USB-serial port stays actively transferring data once the attaching process's descriptor closes), and chasing it further traded working demo time for one DoD checkbox on a goal that couldn't be fully met anyway. The architecture argument for leaving it this way, not just the practical one: parsing a device-specific binary protocol in the kernel is itself a policy decision that arguably doesn't belong there (no performance case for it here — the existing userspace parser already keeps up with zero overruns) — so the production path intentionally keeps that parsing in userspace, and the kernel module stands as an independently-demonstrated proof of the mechanics rather than a load-bearing part of the pipeline.

## Target Build System

**Yocto 6.0 "Wrynose"**, the current LTS release, supported until April 2030 ([announcement](https://www.yoctoproject.org/?p=102509)), with **ROS 2 Lyrical** from meta-ros (`meta-ros2-lyrical`) — a deviation from the Jazzy plan below; Lyrical is what's actually pinned and built. Yocto is chosen over Buildroot because ROS 2 has a maintained Yocto layer, [meta-ros](https://github.com/ros/meta-ros), with wrynose branch support; Buildroot has no maintained ROS 2 package set.

Wrynose deprecates the poky combo repository. Layers come directly from openembedded-core, BitBake, and meta-yocto, fetched and configured with the new `bitbake-setup` tool.

| Layer / repository | Role |                                                                                                                                                                                                                                                                                                          | --- | --- |
| openembedded-core + BitBake | Core metadata and build engine |                                                                                                                                                                                                                                                                       | meta-yocto | Poky reference distro configuration; the image sets `INIT_MANAGER = "systemd"` because Poky still defaults to sysvinit |
| [meta-raspberrypi](https://github.com/agherzan/meta-raspberrypi) | Raspberry Pi 4 BSP: kernel, firmware, `config.txt` overlays, UART enable; wrynose branch |                                                                                                                                                                        | [meta-openembedded](https://github.com/openembedded/meta-openembedded) | Dependencies required by meta-ros (meta-oe, meta-python, meta-networking) |
| [meta-ros](https://github.com/ros/meta-ros) (wrynose) | `meta-ros-common`, `meta-ros2`, `meta-ros2-lyrical`: rclcpp, sensor\_msgs, DDS middleware |                                                                                                                                                                                  | **meta-lidar** (this project) | Custom image, lidar node recipe, kernel module recipe, Zenoh bridge recipe, systemd units, static network config |
| meta-aesd (older assignment layer) | Not the project's main layer — kept in the build only for one `rmw-implementation` bbappend that drops `rmw-zenoh-cpp` from the ROS build (avoids pulling in meta-zenoh and a Rust toolchain) |
| [meta-virtualization](https://git.yoctoproject.org/meta-virtualization) | Stretch only, **not pursued**: Docker engine and containerd |
                                                                                                                                                                                                                                                                                                                                       The image uses systemd as its init manager. **Cross-compilation via the Yocto SDK (`populate_sdk`) was planned but not actually exercised** — application chtBake directly rather than via a host SDK workflow; this is a known gap rather than something silently dropped.
                                                                                                                                                                                                                                                                                                                                       Build host: Wrynose lists 32 GB RAM and 140 GB of disk as host requirements, mainly for LLVM ([CNX Software](https://www.cnx-software.com/2026/05/14/yocto-pith-linux-6-18-lts/)).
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
| Host laptop | Runs RViz2, connected via a Zenoh bridge over the network |

**Wiring and interface — GPIO UART was the plan; USB is what's actually used**

| Lidar pin | Signal | Raspberry Pi 4 header pin |
| --- | --- | --- |
| 1 | Tx, 3.3 V logic | Pin 10, GPIO15 (RXD) |
| 2 | PWM motor control | GND: lidar uses internal 10 Hz speed control |
| 3 | GND | Pin 6, GND |
| 4 | P5V | Pin 2 or 4, 5 V |

The lidar's 3.3 V Tx matches the Pi's GPIO levels, so no level shifter would be needed, and the parts for this wiring were ordered. In practice, **the GPIO the project runs entirely on the kit's CP2102 USB adapter (`/dev/ttyUSB0`) throughout, on both the development VM and the Pi. The Pi 4's full PL011 UART wasnever reassigned off Bluetooth; `ENABLE_UART = "1"` is set in the image (giving a debug console on GPIO14/15), but `dtoverlay=disable-bt` and the serial-console-disabling config needed to free that UART for the lidar were not applied. This is a deliberate, time-driven scope cut, not an oversight — see the kernel module section above for how it affects the stretch goal specifically.

## Open Source Projects Used

The lidar driver node is written from scratch; the projects below are either built into the image or used only as protocol references.

| Project | How it is used |
| --- | --- |
| [meta-ros](https://github.com/ros/meta-ros) | Yocto layers that build ROS 2 Lyrical into the image |
| [ROS 2 Lyrical](https://docs.ros.org/en/rolling/) (rclcpp, sensor\_msgs) | Node framework and `LaserScan` message type on the target |
| [RViz2](https://github.com/ros2/rviz) | Scan visualization on the host laptop only |
| [meta-raspberrypi](https://github.com/agherzan/meta-raspberrypi) | Raspberry Pi 4 BSP layer |
| [meta-openembedded](https://github.com/openembedded/meta-openembedded) | Dependency layers for meta-ros |
| [zenoh-bridge-ros2dds](https://github.com/eclipse-zenoh/zenoh-plugin-ros2dds) | Not part of the original plan — added to tunnel DDS between the Pi and the host over a plain TCP connection. Prebuilt aarch64 binary on the Pi (own Yocto recipe, no Rust toolchain needed) and a docker-compose service on the host, sharing the RViz2 container's network namespace. Solves Docker Desktop's NAT getting in the way of plain DDS multicast discovery for the viewer. |
| [ldlidar\_stl\_ros2](https://github.com/ldrobotSensorTeam/ldlidar_stl_ros2) | Vendor ROS 2 driver; protocol reference and output comparison, not linked into this project |
| [ldrobot-lidar-stl](https://github.com/pschatzmann/ldrobot-lidar-stl) | STL-19P / LD19 parser library; protocol reference only |
| [STL-19P datasheet](https://files.waveshare.com/wiki/D500-LiDAR-Kit/LDROBOT_STL-19P_Datasheet_EN_v1.0%281%29.pdf) | Electrical, timing, and packet format specification |
| [meta-virtualization](https://git.yoctoproject.org/meta-virtualization) | Stretch, not pursued: Docker engine and containerd in the Yocto image |
| [Official ROS Docker images](https://hub.docker.com/_/ros) | Stretch, not pursued: `ros:jazzy` arm64 base for the container build |

## Previously Discussed Content

The project reuses pieces of earlier assignment work and builds on the course's systems-programming material; one planned reuse didn't end up matching its original shape.

**Reused from assignments**

- **aesd-circular-buffer** (aesdchar assignments): the plan was to reuse this ring buffer directly, including moving it into the kernel for the stretch driver. In practice, the kernel module's actual data path is a small, purpose-built fixed-depth queue of assembled scans (4 slots, drop-oldest) rather than the original byte-oriented circular
buffer — the old aesdchar-derived buffer code is still physically present in `aesd-lidar-driver/` from the initial scaffold but is dead code at this point,
- **aesdsocket** daemon practices: syslog logging, clean shutdown handling, and a worker pthread sharing data with the main thread under a mutex — used as designed, in the userspace serial reader.
- **Yocto assignment layer pattern**: a custom project layer (`meta-lidar`), an image recipe, and application recipes that fetch source from a separate Git repository pinned by `SRCREV` — three separate recipes in this project follow that pattern (the ROS node, the kernel module, and the Zenoh bridge).
- **Unity unit tests** (assignment 1): written for packet framing, CRC, and scan assembly, but not committed to this submission (see Goals above).

**Course material applied**

- POSIX file I/O on a character device (`/dev/ttyUSB0`) and blocking reads.
- pthreads, mutexes, and condition variables for the reader/publisher handoff.
- Cross-compilation toolchains and target sysroots, via BitBake's own cross-compile machinery (the `populate_sdk` host-SDK workflow specifically was not exercised — see Target Build System).
- Kernel versus userspace boundaries: the userspace node uses the kernel's existing in-tree USB-serial driver (`cp210x.ko`, not the PL011 driver as originally planned, since the UART move never happened); the stretch goal moves protocol handling into a kernel module instead.

## New Content

**Discussed in class but not used in a previous assignment**

- **systemd service management**: the image uses systemd instead of the SysV init scripts from the assignments; units start the lidar node, the Zenoh bridgeot and restart the node on failure.
- **Yocto SDK cross-development**: planned, not done — see Target Build System.
- **Serial port configuration** with `termios`: raw mode, 230400 baud, 8N1, read timeouts.

**Not yet discussed in class**

- **ROS 2**: nodes, the rclcpp executor, DDS discovery across the network, QoS settings for sensor data, and the `sensor_msgs/LaserScan` message.
- **meta-ros integration**: building a ROS 2 distribution and an ament\_cmake package as Yocto recipes.
- **STL-19P binary protocol**: header sync, fixed-length packets, CRC-8 check, and interpolating per-point angles between each packet's start and end angle.
- **Kernel driver mechanics**: a character device (`class_create`/`device_create`, blocking `read()`, `poll()`, `ioctl()`) and a `tty_ldisc_ops` line discipline attached to an existing tty via `TIOCSETD` — see the honest breakdown under Overview for how this differs from the original serdev plan.
- **Zenoh**: used as a DDS-over-TCP bridge between the Pi and the host; not part of any course material, added to solve a specific networking problem (see O

## Shared Material

N/A. This project is not shared with another course, and it uses no components from previous semesters' projects. All driver, node, recipe, and test code is written for this course.

## Source Code Organization

One repository, not the two originally planned — the ROS node and the kernel module both ended up living as subdirectories of this same final-project reposi fetch this repository by `SRCREV` rather than a separate one.

| Repository | Contents |
| --- | --- |
| This repository (`final-project-A-aron2014`) | This wiki, README, build scripts, `meta-lidar` (the Yocto layer: image recipe, ROS node recipe, kernel module recipe, Zenoh bridge recipe, systemd units, network config), `aesd-lidar-module/` (ROS node + parser library + tests), `aesd-lidar-driver/` (kernel module source), `meta-aesd` (older assignment layer, kept for one bbappend) |
| GitHub Project for scheduling ([link](https://github.com/users/A-aron2014/projects/2)) | Public board hosting the sprint schedule and issue tracking |

meta-lidar/
├── conf/layer.conf
├── conf/fragments/                     # static eth0 IP, license flags, GPIO UART (unused)
├── recipes-aesd-lidar/images/aesd-lidar-image.bb
├── recipes-aesd-lidar/aesd-lidar/      # ROS node recipe, fetches aesd-lidar-module/ by SRCREV
y SRCREV
├── recipes-aesd-lidar/zenoh-bridge-ros2dds/   # prebuilt binary + systemd unit
└── recipes-core/lidar-network/         # static eth0 IP via systemd-networkd

aesd-lidar-module/
├── src/ld_parser.c, ld_scan.c          # framing, CRC-8, scan assembly -- also compiled into the kernel module
├── src/ld_serial.c, serial_reader.c    # termios setup, reader thread
├── src/lidar_node.cpp                  # rclcpp node, LaserScan publisher
├── test/                               # Unity tests (written, not committed)
└── launch/, config/

aesd-lidar-driver/
├── main.c, aesdchar.h                  # chardev, scan queue, line discipline
└── lidar_ioctl.h                       # ABI shared between kernel and userspace

## Group Overview

Individual project. Aaron ([A-aron2014](https://github.com/A-aron2014)) owns all work: Yocto image and layers, hardware bring-up, the lidar driver node, thedge, and tests.

## Schedule Page

Schedule page and GitHub Project board: [project schedule](https://github.com/users/A-aron2014/projects/2)

## Sources

- [D500 LiDAR Kit, Waveshare wiki](https://www.waveshare.com/wiki/D500_LiDAR_Kit): specifications, pinout, UART settings
- [STL-19P datasheet](https://files.waveshare.com/wiki/D500-LiDAR-Kit/LDROBOT_STL-19P_Datasheet_EN_v1.0%281%29.pdf)
- [Yocto Project 6.0 "Wrynose" announcement](https://www.yoctoproject.org/?p=102509): LTS dates, bitbake-setup, poky repository deprecation, init defaults
- [Yocto 6.0 release coverage, CNX Software](https://www.cnx-software.com/2026/05/14/yocto-project-6-0-wrynose-released-with-linux-6-18-lts/): kernel 6.18, host requirements
- [zenoh-plugin-ros2dds](https://github.com/eclipse-zenoh/zenoh-plugin-ros2dds): Zenoh bridge used for Pi-to-host DDS tunneling
- [AESD Project Overview template](https://github.com/cu-ecen-aeld/final-project-assignment-dwalkes/wiki/Project-Overview)
- [AESD Supported Hardware Platforms](https://github.com/cu-ecen-aeld/aesd-assignments/wiki/Supported-Hardware-Platforms)