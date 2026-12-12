<div align="center">

# RE502 — Arsitektur Sistem Robot Cerdas

### ASV-inspired Mobile Robot Simulation

**Autonomous Navigation · Visual Feedback · Differential Drive**

![ROS 2](https://img.shields.io/badge/ROS%202-Jazzy-22314E?logo=ros&logoColor=white)
![Gazebo](https://img.shields.io/badge/Gazebo-Sim-F58220)
![RViz](https://img.shields.io/badge/RViz-2-536A94)
![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-HSV-5C3EE8?logo=opencv&logoColor=white)

**Projek I | RET502 | Teknik Rekayasa Robotika | Politeknik Negeri Batam**

[Overview](#overview) · [Demo](#simulation-preview) · [Architecture](#system-architecture) · [Quick Start](#quick-start) · [Results](#simulation-results) · [Documentation](#documentation)

</div>

---

## Overview

Project praktikum Arsitektur Sistem Robot Cerdas ini mengimplementasikan simulasi robot bergerak berpenggerak diferensial pada arena yang mengadaptasi konsep **Autonomous Surface Vehicle (ASV)**. Robot menggunakan ROS 2 sebagai middleware, Gazebo Sim sebagai simulator, serta RViz2 untuk visualisasi data robot dan persepsi secara real-time.

Target misi adalah melintasi arena dari start menuju finish, melewati koridor penanda merah dan hijau, serta mendeteksi dua balok biru dan satu balok hijau selama perjalanan.

| 16 waypoint | 3 target balok | 3 package ROS 2 | Kamera RGB |
|:---:|:---:|:---:|:---:|
| Navigasi proporsional | 2 biru + 1 hijau | Deskripsi, navigasi, visi | HSV & visual feedback |

## Simulation preview

<table>
<tr>
<td width="50%" align="center"><img src="docs/images/gazebo-arena.png" alt="Arena simulasi Gazebo" width="100%"><br><b>Gazebo — Arena dan robot</b></td>
<td width="50%" align="center"><img src="docs/images/gazebo-rviz.png" alt="Gazebo dan RViz dengan vision debug" width="100%"><br><b>RViz — Pose dan deteksi visual</b></td>
</tr>
</table>

<p align="center"><a href="https://drive.google.com/drive/folders/1b1bNxhKz12XJ2DTIfym-buLeKtnQc2hY?usp=sharing"><b>▶ Video demonstrasi & dokumentasi kelompok</b></a></p>

### Main features

- Model robot differential drive dan arena SDF.
- Navigasi otomatis menggunakan 16 waypoint dan kontrol proporsional.
- Koreksi arah dari penanda merah dan hijau melalui kamera RGB.
- Segmentasi HSV, ekstraksi kontur, bounding box, dan penyimpanan crop JPEG.
- Mode waypoint mapping dengan kendali keyboard.
- Visualisasi pose, marker, dan citra debug menggunakan RViz2.

## System architecture

```mermaid
flowchart TD
    G[Gazebo Sim: robot, arena, kamera] --> B[ros_gz_bridge]
    G <--> D[diff_drive_controller / gz_ros2_control]
    D -->|/odom| P[pose_estimate]
    P -->|/robot_pose| W[waypoint_navigation]
    P -->|/robot_pose| C[controller]
    W -->|/target_path| C
    B -->|/camera/image_raw| V[vision_node]
    V -->|/vision/bbox_center| C
    C -->|/diff_drive_controller/cmd_vel| D
    V -->|image_debug dan ball_markers| R[RViz2]
    W -->|planned_path dan waypoint_markers| R
    V --> J[captures/*.jpg]
```

| Package | Fungsi |
|---|---|
| `robot_description` | URDF, mesh STL, dan dunia simulasi `track.sdf`. |
| `robot_navigation` | Estimasi pose, waypoint navigation, waypoint mapping, controller, launch dan RViz. |
| `robot_vision` | Deteksi objek berbasis warna dan bentuk, visual feedback serta capture. |

## Repository structure

```text
RE502-ATS-Arsitektur-Sistem-Robot-Cerdas/
├── robot_description/
│   ├── meshes/
│   ├── urdf/robot.urdf
│   ├── worlds/track.sdf
│   ├── CMakeLists.txt
│   └── package.xml
├── robot_navigation/
│   ├── config/
│   ├── launch/
│   ├── rviz/
│   ├── src/
│   │   ├── controller.py
│   │   ├── pose_estimate.py
│   │   ├── waypoint_mapping.py
│   │   └── waypoint_navigation.py
│   ├── CMakeLists.txt
│   └── package.xml
├── robot_vision/
│   ├── src/vision_node.py
│   ├── CMakeLists.txt
│   └── package.xml
├── captures/                 # Contoh asli dari repo sumber
├── docs/
│   ├── images/               # Dokumentasi Gazebo dan RViz
│   ├── captures/             # Contoh hasil pengujian kelompok
│   └── testing.md
├── .gitignore
└── README.md
```

## Quick start

Jika workspace sudah berhasil di-build dan ROS 2 Jazzy tersedia, jalankan:

```bash
cd ~/re502_ws
source /opt/ros/jazzy/setup.bash
source install/setup.bash
export ROS_DOMAIN_ID=42
ros2 launch robot_navigation navigation.launch.py
```

Untuk instalasi baru, ikuti langkah di bawah.

## Installation

### Requirements

| Komponen | Keterangan |
|---|---|
| OS | Ubuntu 24.04 LTS (lingkungan standar ROS 2 Jazzy) |
| Middleware | ROS 2 Jazzy Jalisco |
| Simulator | Gazebo Sim (Harmonic merupakan pasangan standar Jazzy) |
| Visualisasi | RViz2 |
| Bahasa / pustaka | Python 3, OpenCV, NumPy, PyYAML |
| Build system | colcon / ament_cmake |

Panduan berikut mengasumsikan ROS 2 Jazzy sudah terpasang. Versi Ubuntu dan Gazebo pada komputer pengujian tidak dicatat secara eksplisit dalam laporan.

```bash
source /opt/ros/jazzy/setup.bash
sudo apt update
sudo apt install -y git python3-colcon-common-extensions python3-rosdep \
  python3-opencv python3-numpy python3-yaml \
  ros-jazzy-ros-gz ros-jazzy-ros2-control ros-jazzy-ros2-controllers \
  ros-jazzy-gz-ros2-control ros-jazzy-cv-bridge \
  ros-jazzy-tf2-geometry-msgs ros-jazzy-teleop-twist-keyboard ros-jazzy-rviz2
```

### Clone and build

Gunakan workspace baru jika `re502_ws` sudah berisi package dengan nama yang sama. Contoh di bawah menggunakan `re502_ws` untuk instalasi baru.

```bash
mkdir -p ~/re502_ws/src
cd ~/re502_ws/src
git clone https://github.com/mikhashintiaa/RE502-ATS-Arsitektur-Sistem-Robot-Cerdas.git

cd ~/re502_ws
source /opt/ros/jazzy/setup.bash
# Jika rosdep belum diinisialisasi: sudo rosdep init
rosdep update
rosdep install --from-paths src --ignore-src -r -y --rosdistro jazzy
colcon build --symlink-install
source install/setup.bash
```

## Running the simulation

### 1. Autonomous navigation

```bash
cd ~/re502_ws
source /opt/ros/jazzy/setup.bash
source install/setup.bash
export ROS_DOMAIN_ID=42
ros2 launch robot_navigation navigation.launch.py
```

Gazebo, RViz, controller roda, estimasi pose, navigasi waypoint dan modul vision akan dijalankan melalui satu launch file. Jalankan dari root workspace agar capture runtime masuk ke `~/re502_ws/captures/`.

Tanpa RViz:

```bash
ros2 launch robot_navigation navigation.launch.py use_rviz:=false
```

### 2. Manual waypoint mapping

Hentikan launch navigasi otomatis terlebih dahulu. Gunakan tiga terminal dengan environment ROS 2, workspace dan `ROS_DOMAIN_ID=42` yang sama.

**Terminal 1 — Simulation**

```bash
ros2 launch robot_navigation mapping.launch.py
```

**Terminal 2 — Keyboard teleoperation**

```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard --ros-args \
  -p stamped:=true -p frame_id:=robot -p use_sim_time:=true \
  -r cmd_vel:=/diff_drive_controller/cmd_vel
```

**Terminal 3 — Waypoint recorder**

```bash
ros2 run robot_navigation waypoint_mapping
```

Tekan `q` untuk merekam waypoint dan `e` untuk menyelesaikan perekaman.

### 3. Monitoring ROS 2

```bash
ros2 node list
ros2 topic list
ros2 control list_controllers
ros2 topic hz /camera/image_raw
ros2 topic hz /vision/image_debug
```

## Navigation and vision parameters

| Parameter | Nilai |
|---|---:|
| Waypoint | 16 titik |
| Waypoint tolerance | 0.15 m |
| Maximum linear speed | 0.18 m/s |
| Maximum angular speed | 0.8 rad/s |
| Wheel radius | 0.034 m |
| Wheel separation | 0.1768 m |
| RGB camera | 640 × 480, nominal 30 Hz |
| Horizontal field of view | 80° |
| Block minimum area | 400 px² |
| Capture threshold | 3 deteksi (tidak harus berturut-turut) |

Nilai berasal dari konfigurasi dan source code pada workspace praktikum, bukan pengukuran performa.

## Simulation results

Evaluasi fungsional berdasarkan log build, screenshot, video demonstrasi, dan source code praktikum.

| Pengujian | Hasil |
|---|---|
| Build tiga package | Berhasil berdasarkan log build kelompok. |
| Navigasi arena | Robot terlihat mengikuti lintasan koridor statis. |
| Vision debug | Kamera memperlihatkan pengamatan dua balok biru dan satu balok hijau. |
| Penyimpanan crop | Contoh JPG tersedia; kode menyimpan maksimal satu citra per warna per sesi. |
| Visualisasi | Pose, marker dan citra debug tampil; RobotModel Error terlihat pada dokumentasi awal. |
| Finish | Misi dilaporkan berjalan lancar; bukti kontak docking atau log waypoint akhir belum tersedia. |

Contoh file crop hasil pengujian (bukan bukti tiga objek unik dalam satu sesi):

| Crop biru | Crop hijau (identitas balok belum pasti) |
|:---:|:---:|
| <img src="docs/captures/blue_1796268817048.jpg" width="180" alt="Crop biru"> | <img src="docs/captures/green_1796268754049.jpg" width="100" alt="Crop hijau"> |

## Documentation

- [Catatan pengujian, topic dan keterbatasan sistem](docs/testing.md)
- [Video dan dokumentasi kelompok (Google Drive)](https://drive.google.com/drive/folders/1b1bNxhKz12XJ2DTIfym-buLeKtnQc2hY?usp=sharing)
- [Dokumentasi ROS 2 Jazzy](https://docs.ros.org/en/jazzy/)
- [Dokumentasi Gazebo Sim](https://gazebosim.org/docs/)
- [Dokumentasi OpenCV](https://docs.opencv.org/4.x/)

## Limitations and future work

Sistem menggunakan waypoint statis, bukan perencanaan ulang jalur atau dynamic obstacle avoidance. Odometri masih open-loop. Penyimpanan citra dikunci berdasarkan warna, sehingga identitas dua balok biru belum dibedakan. Pengembangan berikutnya dapat mencakup closed-loop odometry, identifikasi objek unik, penghindaran rintangan dinamis, dan verifikasi pose docking.

## Project credits

**Mata kuliah:** Arsitektur Sistem Robot Cerdas (RET502) — Projek I  
**Program studi:** Teknik Rekayasa Robotika, Politeknik Negeri Batam.

Repository ini mendokumentasikan pengujian praktikum menggunakan source code dari [zerosugar12/re502-uts-arsitektur-sistem-robot-cerdas](https://github.com/zerosugar12/re502-uts-arsitektur-sistem-robot-cerdas), snapshot commit `be457dc`. Kredit kode dan aset asli tetap kepada kontributor repository sumber. Dokumentasi pengujian, README, dan catatan praktikum disusun untuk repository ini.

Manifest paket upstream menyatakan lisensi MIT, tetapi snapshot yang tersedia tidak menyertakan file LICENSE terpisah. Hak redistribusi kode dan mesh perlu dipastikan kepada pemilik sumber sebelum publikasi; tidak ada lisensi baru yang diklaim oleh repository dokumentasi ini.
