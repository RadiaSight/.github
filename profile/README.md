<!--
  Organization profile: RadiaSight/.github, profile/README.md
  Images live in profile/assets/ (local copy: github_assets/).
  To replace a placeholder, search for "SCREENSHOT" and swap the src below it.
-->

<!-- SCREENSHOT: banner. This is the previous one; replace it if you take a newer capture. -->
<img width="2560" height="1600" alt="RadiaSight ground station showing a radiation overlay on a 3D point cloud" src="https://github.com/user-attachments/assets/2419c7c6-bd5a-4623-beb7-a3dedffff44f" />

<div align="center">

[![Documentation](https://img.shields.io/badge/docs-rimaspec-007EC6?style=for-the-badge&logo=read-the-docs&logoColor=white)](https://docs.rimaspec.upc.edu/books/radiasight)
[![YouTube Playlist](https://img.shields.io/badge/youtube-playlist-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtube.com/playlist?list=PLLIsosutcpWc&si=-Xz_bwcLZ8HVY8PK)

[![C++ 23](https://img.shields.io/badge/C++-23-00599C?style=flat-square&logo=c%2B%2B&logoColor=white)](https://cppreference.com/)
[![Qt 6](https://img.shields.io/badge/Qt-6-41CD52?style=flat-square&logo=qt&logoColor=white)](https://www.qt.io/)
[![Vulkan 1.3](https://img.shields.io/badge/Vulkan-1.3-E6522C?style=flat-square&logo=vulkan&logoColor=white)](https://www.vulkan.org/)
[![ROS 2 Humble](https://img.shields.io/badge/ROS_2-Humble-22314E?style=flat-square&logo=ros&logoColor=white)](https://docs.ros.org/en/humble/)
[![MAVLink 2](https://img.shields.io/badge/Protocol-MAVLink_2-00A4A6?style=flat-square)](https://mavlink.io/)

</div>

We build two real-time 3D mapping systems. Both run LiDAR SLAM on board and stream a live point cloud to a ground station.

| | <img src="https://raw.githubusercontent.com/RadiaSight/.github/main/profile/assets/radiasight-icon.png" width="64" alt=""><br>RadiaSight | <img src="https://raw.githubusercontent.com/RadiaSight/.github/main/profile/assets/minisight-icon.png" width="64" alt=""><br>MiniSight |
|---|---|---|
| **What it is** | A drone that maps radiation | A survey payload carried by another aircraft, currently a DJI Matrice 400 |
| **Sensors** | Livox MID-360 LiDAR, RadiaCode-102 gamma spectrometer, camera | Livox MID-360 LiDAR, u-blox ZED-F9P RTK GNSS, battery monitor |
| **Link** | wfb-ng long-range radio | Private 5G, or the wfb-ng radio |
| **Ground station** | ROG Ally | Linux laptop |
| **Output** | 3D point cloud colored by radiation, with spectra | Georeferenced 3D point cloud, with measurements and LAS export |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/RadiaSight/.github/main/profile/assets/overview-dark.svg">
  <img src="https://raw.githubusercontent.com/RadiaSight/.github/main/profile/assets/overview-light.svg" width="100%" alt="RadiaSight and MiniSight side by side, with the onboard stack, protocol and renderer they share">
</picture>

## RadiaSight

RadiaSight combines LiDAR SLAM with a gamma spectrometer to show where radiation is while the drone is still flying. The ground station displays the radiation field over the point cloud, next to the spectrum, waterfall, time series and live video.

<!-- SCREENSHOT: RadiaSight ground station, live mission with radiation overlay and video -->
<img src="https://raw.githubusercontent.com/RadiaSight/.github/main/profile/assets/placeholder-radiasight-gcs.svg" width="100%" alt="RadiaSight ground station during a live mission">

<p>
  <!-- SCREENSHOT: photo of the RadiaSight drone -->
  <img src="https://raw.githubusercontent.com/RadiaSight/.github/main/profile/assets/placeholder-radiasight-hardware.svg" width="49%" alt="RadiaSight drone">
  <!-- SCREENSHOT: RadiaSight spectrum and waterfall views -->
  <img src="https://raw.githubusercontent.com/RadiaSight/.github/main/profile/assets/placeholder-radiasight-spectrum.svg" width="49%" alt="RadiaSight spectrum and waterfall views">
</p>

### Architecture

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/RadiaSight/.github/main/profile/assets/radiasight-architecture-dark.svg">
  <img src="https://raw.githubusercontent.com/RadiaSight/.github/main/profile/assets/radiasight-architecture-light.svg" width="100%" alt="RadiaSight architecture: sensors on the drone feed ROS 2 nodes, which send signed MAVLink, point clouds and video over one radio link to the ground station">
</picture>

## MiniSight

MiniSight is self-contained: it has its own computer, LiDAR, GNSS receiver and battery, and the aircraft only carries it. The ground station places the live point cloud on an offline basemap using the payload's GNSS track, and sends it RTK corrections.

<!-- SCREENSHOT: MiniSight ground station, live point cloud on the basemap -->
<img src="https://raw.githubusercontent.com/RadiaSight/.github/main/profile/assets/placeholder-minisight-gcs.svg" width="100%" alt="MiniSight ground station with a georeferenced point cloud">

<p>
  <!-- SCREENSHOT: photo of the MiniSight payload on the Matrice 400 -->
  <img src="https://raw.githubusercontent.com/RadiaSight/.github/main/profile/assets/placeholder-minisight-hardware.svg" width="49%" alt="MiniSight payload on the Matrice 400">
  <!-- SCREENSHOT: MiniSight measurements on a finished mission -->
  <img src="https://raw.githubusercontent.com/RadiaSight/.github/main/profile/assets/placeholder-minisight-measure.svg" width="49%" alt="Measurements on a MiniSight mission">
</p>

### Architecture

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/RadiaSight/.github/main/profile/assets/minisight-architecture-dark.svg">
  <img src="https://raw.githubusercontent.com/RadiaSight/.github/main/profile/assets/minisight-architecture-light.svg" width="100%" alt="MiniSight architecture: GNSS, battery and LiDAR on the payload feed ROS 2 nodes, which exchange signed MAVLink and point clouds with the ground station over 5G or radio">
</picture>

## Repositories

These repositories are private, so the links only work for members of the organization.

| Repository | Used by | Purpose |
|---|---|---|
| [GCS_RadiaSight](https://github.com/RadiaSight/GCS_RadiaSight) | RadiaSight | Ground station for the ROG Ally |
| [GCS_MiniSight](https://github.com/RadiaSight/GCS_MiniSight) | MiniSight | Ground station for the laptop |
| [radiasight_messages](https://github.com/RadiaSight/radiasight_messages) | Both | Message definitions shared by every component |
| [mission_manager](https://github.com/RadiaSight/mission_manager) | Both | Mission start and stop, signed telemetry |
| [mission_recorder](https://github.com/RadiaSight/mission_recorder) | Both | Onboard recording to MCAP |
| [cloud_streamer](https://github.com/RadiaSight/cloud_streamer) | Both | Live point cloud preview over UDP |
| [wfb_link](https://github.com/RadiaSight/wfb_link) | Both | Radio and 5G link profiles, deployment |
| [glim_radiasight](https://github.com/RadiaSight/glim_radiasight), [glim_ros2_radiasight](https://github.com/RadiaSight/glim_ros2_radiasight) | Both | LiDAR-inertial SLAM, forked from [GLIM](https://github.com/koide3/glim) |
| [radiacode_node](https://github.com/RadiaSight/radiacode_node) | RadiaSight | RadiaCode gamma spectrometer driver |
| [reality360_node](https://github.com/RadiaSight/reality360_node) | RadiaSight | Camera capture and live video |
| [gnss_node](https://github.com/RadiaSight/gnss_node) | MiniSight | GNSS position and RTK corrections |
| [ups_node](https://github.com/RadiaSight/ups_node) | MiniSight | Battery status |
