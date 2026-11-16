# Final Project Schedule: ROS 2 Lidar Node

Oct 31, 2026 · @Aaron

Eleven issues across three sprints: four in Sprint 1, three in Sprint 2, two in Sprint 3, plus two stretch goals. All are owned by Aaron. Issue links will be filled in once I create them on GitHub.

## Links

- Project Overview: (https://github.com/cu-ecen-aeld/final-project-A-aron2014/wiki/Project-Overview)
- GitHub Project Schedule/Ticket Tracker!!!!!: (https://github.com/users/A-aron2014/projects/2)
- Final project repository (Yocto build): (https://github.com/cu-ecen-aeld/final-project-A-aron2014)
- `aesd-lidar-node` repository (ROS 2 package): (https://github.com/cu-ecen-aeld/final-project-A-aron2014)

## Status Icons

- ❌ Not started: issue includes its DoD
- ➕ In progress: issue has an up-to-date DoD and status notes
- 🔴 Blocked: issue includes its DoD and links its blocker
- ✔️ Complete: issue describes the implementation; DoD is up to date

## Project Backlog

| Target Milestone | Status | Owner | Issue | Blocked by |
| --- | --- | --- | --- | --- |
| Sprint 1 | ✔️  Completed | Aaron | #1 Yocto Wrynose build with meta-ros ([Yocto Wrynose build with meta-ros](https://github.com/cu-ecen-aeld/final-project-A-aron2014/issues/1)) | None |
| Sprint 1 | ✔️  Completed| Aaron | #2 meta-aesd layer and GPIO UART enable ([meta-aesd layer and GPIO UART enable](https://github.com/cu-ecen-aeld/final-project-A-aron2014/issues/2)) | #1 |
| Sprint 1 | ➕ In Progress | Aaron | #3 Lidar wiring and raw data capture ([Lidar wiring and raw data capture](https://github.com/cu-ecen-aeld/final-project-A-aron2014/issues/3)) | None |
| Sprint 1 | ➕ In Progress| Aaron | #4 STL-19P packet parser and Unity tests ([STL-19P packet parser and Unity tests](https://github.com/cu-ecen-aeld/final-project-A-aron2014/issues/4)) | None |
| Sprint 2 | 🔴 Blocked | Aaron | #5 Serial reader thread and ring buffer ([Serial reader thread and ring buffer](https://github.com/A-aron2014/final-aesd-project-apineda/issues/5)) | #3 |
| Sprint 2 | 🔴 Blocked | Aaron | #6 ROS 2 node publishing LaserScan ([ROS 2 node publishing LaserScan](https://github.com/A-aron2014/final-aesd-project-apineda/issues/6)) | #4, #5 |
| Sprint 2 | 🔴 Blocked | Aaron | #7 Yocto recipe for the node and SDK workflow ([Yocto recipe for the node and SDK workflow](https://github.com/A-aron2014/final-aesd-project-apineda/issues/7)) | #1, #6 |
| Sprint 3 | 🔴 Blocked | Aaron | #8 systemd service and boot-time startup (link TBD) | #2, #7 |
| Sprint 3 | 🔴 Blocked | Aaron | #9 Measurements, documentation, and demo (link TBD) | #8 |
| Stretch | 🔴 Blocked | Aaron | #10 Docker deployment and native vs. container comparison (link TBD) | #8 |
| Stretch | 🔴 Blocked | Aaron | #11 serdev kernel driver at /dev/lidar0 (link TBD) | #2, #4 |

## Sprint 1: Bring-up

Sprint 1 proves the build, the board, and the lidar data path work before any ROS 2 code is written. #1 carries the most schedule risk and starts first.

### #1 Yocto Wrynose build with meta-ros

Set up a reproducible Yocto 6.0 Wrynose build for the Raspberry Pi 4 that includes ROS 2 Lyrical.

Definition of Done:

- [ ] A `bitbake-setup` configuration in the final project repo pins the wrynose branches of openembedded-core, BitBake, meta-yocto, meta-raspberrypi, meta-openembedded, and meta-ros.
- [ ] A build script runs the full build from a clean clone with one command, for `MACHINE = "raspberrypi4-64"`.
- [ ] The image includes the ROS 2 Lyrical core packages and uses systemd as its init manager.
- [ ] The Pi boots the image from SD card, accepts SSH, and runs `ros2 topic list` without errors.
- [ ] Build time, host machine, and any workarounds are recorded in the issue.

### #2 meta-aesd layer and GPIO UART enable

Create the project's own Yocto layer and free the Pi 4's main UART for the lidar. Blocked by #1.

Definition of Done:

- [ ] `meta-aesd` exists with `layer.conf` declaring wrynose compatibility and is listed in the build configuration.
- [ ] An `aesd-lidar-image` recipe in the layer replaces the stock image from #1.
- [ ] The build sets `ENABLE_UART = "1"` and `RPI_EXTRA_CONFIG = "dtoverlay=disable-bt"`.
- [ ] After boot, `/dev/ttyAMA0` exists, maps to GPIO14/15, and has no serial console attached to it.

### #3 Lidar wiring and raw data capture

Connect the D500 to the Pi header and confirm data arrives, using the kit's USB adapter on the host as a reference.

Definition of Done:

- [ ] The lidar is wired per the Project Overview pin table (Tx to GPIO15, 5 V, GND; PWM unconnected) and spins on power-up.
- [ ] A raw capture of at least 10 seconds, taken on the host through the CP2102 adapter at 230400 baud, is committed as a test fixture.
- [ ] On the Pi, `/dev/ttyAMA0` set to 230400 8N1 shows repeating `0x54` packet headers in a hex dump.
- [ ] A photo of the wiring is attached to the issue.

### #4 STL-19P packet parser and Unity tests

Write the protocol parser as plain C so it builds for the host test harness, the ROS 2 node, and, if reached, the kernel driver.

Definition of Done:

- [ ] The parser syncs on the packet header, checks length and CRC-8, and decodes speed, start and end angle, the 12 measurement points, and the timestamp.
- [ ] It assembles packets into full 360° scans and interpolates each point's angle between the packet's start and end angle.
- [ ] Unity tests cover a valid packet, a bad CRC, resync after garbage bytes, and scan wrap at 360°.
- [ ] A test decodes the #3 capture and reports scan count and CRC error count.
- [ ] All tests run on the host with one command.

## Sprint 2: Driver node

Sprint 2 ends with live scans from the Pi showing in RViz2 on the host.

### #5 Serial reader thread and ring buffer

Read the UART on its own thread so publishing never stalls byte intake. Blocked by #3.

Definition of Done:

- [ ] The port is opened in raw mode at 230400 8N1 through `termios`, with the device path configurable.
- [ ] A reader pthread fills a ring buffer adapted from the aesd-circular-buffer assignment; a consumer waits on a condition variable.
- [ ] SIGINT and SIGTERM shut the threads down cleanly; errors and overruns are logged to syslog.
- [ ] On the Pi, a 10-minute run with the #4 parser reports a steady scan rate near 10 Hz and logs any buffer overruns.

### #6 ROS 2 node publishing LaserScan

Wrap the parser and reader in an rclcpp node that publishes standard scan messages. Blocked by #4 and #5.

Definition of Done:

- [ ] The node publishes `sensor_msgs/LaserScan` on `/scan` with sensor-data QoS.
- [ ] Port, `frame_id`, and topic name are ROS parameters with defaults in a YAML file and launch file.
- [ ] Message fields match the sensor: 0.03–12 m range limits, ranges in meters, intensities filled, angles in the ROS convention (counterclockwise) converted from the lidar's clockwise frame.
- [ ] With the node on the Pi, `ros2 topic hz /scan` on the host shows about 10 Hz, and RViz2 shows a scan that matches the room.

### #7 Yocto recipe for the node and SDK workflow

Build the node into the image and set up host cross-development. Blocked by #1 and #6.

Definition of Done:

- [ ] An `aesd-lidar-node` recipe in `meta-aesd` fetches the node repository pinned by `SRCREV` and builds it as an ament\_cmake package.
- [ ] `aesd-lidar-image` includes the node, its launch and parameter files.
- [ ] The SDK from `populate_sdk` installs on the host, cross-compiles the node, and the resulting binary runs on the Pi.
- [ ] The README documents the cross-compile and deploy steps.

## Sprint 3: Integration

Sprint 3 makes the system run unattended and documents the results. Stretch goals start only once #8 is done; realistically one of the two fits.

### #8 systemd service and boot-time startup

Start the node automatically at boot, with no login. Blocked by #2 and #7.

Definition of Done:

- [ ] A systemd unit in `meta-aesd` sources the ROS 2 environment, sets `ROS_DOMAIN_ID`, starts after the network is up, and restarts the node on failure.
- [ ] After a power cycle, scans appear on the host's `/scan` topic with no manual steps.
- [ ] Killing the node process triggers an automatic restart, visible in `journalctl`.

### #9 Measurements, documentation, and demo

Measure the finished system and publish the results. Blocked by #8.

Definition of Done:

- [ ] Measured and recorded on the wiki: time from power-on to first scan, average scan rate, and CRC error rate over a 10-minute run.
- [ ] Project Overview and this schedule are up to date, with every issue's status correct.
- [ ] The README covers build, flash, wiring, and run steps.
- [ ] A demo video showing boot to live RViz2 scans is linked from the wiki.

### #10 Stretch: Docker deployment and native vs. container comparison

Run the same node in a container on the same image and compare the two deployments. Blocked by #8.

Definition of Done:

- [ ] meta-virtualization adds Docker to a variant of `aesd-lidar-image`.
- [ ] An arm64 container built on `ros:jazzy` runs the node with `/dev/ttyAMA0` passed in, host networking, and shared IPC, started by systemd.
- [ ] RViz2 on the host shows scans from the containerized node.
- [ ] A wiki table compares native and container builds on boot-to-first-scan time, image size, and scan-to-host latency.

### #11 Stretch: serdev kernel driver at /dev/lidar0

Move packet parsing into the kernel and expose complete scans as a character device. Blocked by #2 and #4.

Definition of Done:

- [ ] An out-of-tree serdev module, built by a `meta-aesd` recipe, binds to the UART through a device tree overlay.
- [ ] It reuses the #4 parser, timestamps each scan on arrival, and exposes `/dev/lidar0` with blocking `read()`, `poll()`, and an `ioctl()` for scan metadata.
- [ ] The ROS 2 node can read from `/dev/lidar0` instead of the raw UART, selected by a parameter.
- [ ] Module load and unload at boot work without kernel warnings in `dmesg`.

## Dependencies

&#91;embedded content: issue dependencies · 11 issues across 3 sprints and stretch\]

The build track (#1) and the data track (#3 to #6) run in parallel and meet at #7, so a slow first meta-ros build delays everything after it. The line along the bottom carries #2 and #4 into the serdev stretch goal.
