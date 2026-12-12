# Catatan pengujian

Dokumentasi praktikum RET502, berdasarkan workspace dan rekaman pengujian kelompok. Source code tidak diubah pada penyusunan repository dokumentasi ini.

## Topic utama

| Topic | Tipe / fungsi |
|---|---|
| `/odom` | `nav_msgs/Odometry` — odometri |
| `/robot_pose` | `geometry_msgs/PoseStamped` — estimasi pose |
| `/target_path` | `nav_msgs/Path` — target aktif |
| `/planned_path` | `nav_msgs/Path` — lintasan rencana |
| `/waypoint_markers` | `visualization_msgs/MarkerArray` — waypoint |
| `/diff_drive_controller/cmd_vel` | `geometry_msgs/TwistStamped` — perintah gerak |
| `/camera/image_raw` | `sensor_msgs/Image` — citra RGB |
| `/vision/bbox_center` | `geometry_msgs/PointStamped` — galat visual |
| `/vision/image_debug` | `sensor_msgs/Image` — hasil deteksi |
| `/vision/ball_markers` | `visualization_msgs/MarkerArray` — marker |
| `/imu` | `sensor_msgs/Imu` — data IMU |
| `/clock` | `rosgraph_msgs/Clock` — waktu simulasi |

## Observasi

- Tiga package berhasil dibangun pada log kelompok tanggal 3 Desember 2026.
- Robot bergerak melewati koridor dengan navigasi waypoint dan koreksi visual.
- Citra debug menampilkan pengamatan dua balok biru dan satu balok hijau; folder `docs/captures` berisi dua contoh crop aktual. Crop hijau tidak dapat dipastikan sebagai balok karena bentuk objek melengkung.
- Status `RobotModel Error` terlihat dalam dokumentasi awal RViz. Pose dan data kamera tetap tersedia; penyebab TF/link belum dapat dipastikan tanpa rincian status.
- Tidak tersedia pengukuran clearance, galat docking, atau bukti penyimpanan tiga JPG unik dari satu sesi. Durasi video bukan waktu tempuh terukur.

## Pemeriksaan apabila simulasi tidak berjalan

1. Pastikan ROS 2 Jazzy telah di-source dan semua terminal menggunakan domain yang sama.
2. Periksa controller melalui `ros2 control list_controllers` dan periksa topic kamera.
3. Jika RViz menampilkan RobotModel Error, perluas status RobotModel untuk melihat link atau TF yang gagal. Jangan menganggap galat visualisasi otomatis berarti navigasi gagal.
4. Apabila ingin mengubah waypoint, edit `robot_navigation/config/waypoints.yaml` dan build ulang jika diperlukan.

## Lokasi hasil capture

`vision_node.py` menyimpan citra pada direktori `captures` relatif terhadap direktori kerja launch. Jalankan dari `~/re502_ws` agar hasil tidak bercampur dengan contoh di source repository. File runtime tidak perlu di-commit; dokumentasikan contoh terpilih pada `docs/captures/`.
