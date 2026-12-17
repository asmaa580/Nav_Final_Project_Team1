# Falak Safe Run: starter package

ROS 2 Jazzy workspace (Python). It contains only the starter pieces: no simulation world is provided.

| Package | Contents |
|---|---|
| `falak_description` | URDF of Falak (placeholder dimensions, replace from CAD) + `robot_state_publisher` launch |
| `falak_bringup` | ROS skeleton: launch file and `falak.yaml` (YAML parameter file) |
| `falak_localization` | LiDAR scan matching (ICP) fused with the IMU gyro; publishes `/odom` and `odom->base_link` |
| `falak_teleop` | Keyboard teleop publishing `/cmd_vel` (clamped under the velocity cap) |
| `falak_scoring` | Practice scoring node: stage points and run-ending events |

## Build and run
```bash
sudo apt install python3-scipy python3-numpy ros-jazzy-xacro ros-jazzy-robot-state-publisher
colcon build --symlink-install && source install/setup.bash
ros2 launch falak_bringup bringup.launch.py use_sim_time:=true
ros2 run falak_teleop teleop_keyboard
```
Topics: `/scan` (LaserScan) and `/imu/data` (Imu) in, `/cmd_vel` (Twist) out. Your simulation must expose the same ones as the real robot.
Practice scoring: `ros2 topic pub --once /scoring/start std_msgs/msg/Empty`, then `ros2 topic echo /scoring/status`.
