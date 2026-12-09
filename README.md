# Go2 ROS bag visualization

This repository contains a recorded Unitree Go2 joint-state stream, a robot model, and RViz configuration for replaying the robot's motion. It also includes a copy of Unitree's ROS packages under `unitree_ros/`.

## Contents

- `go2_recording_02/` — original SQLite3 ROS 2 bag, approximately 17.4 seconds long. Its metadata lists 8,720 `/joint_states` messages and one `/odom` message.
- `go2_recording_02_mcap/` — the recording converted to MCAP. The metadata reports ROS 2 Jazzy.
- `go2_recording_02.zip` — an archive of the recording.
- `go2_visualization.urdf` — Go2 model used for visualization.
- `go2_view.rviz` — RViz configuration with `base` as the fixed frame.
- `restamp_joint_states.py` — relays `/recorded_joint_states` to `/joint_states`, replacing each header timestamp with the current ROS clock time.
- `convert.yaml` — rosbag2 conversion settings for MCAP output.
- `unitree_ros/` — Unitree robot descriptions and ROS packages; see its [README](unitree_ros/README.md) for its own dependencies and usage.

## Replay in RViz

Install and source a ROS 2 environment with `rosbag2` (including the relevant SQLite3 or MCAP storage plugin), `robot_state_publisher`, `rviz2`, `rclpy`, and `sensor_msgs`. The recording was converted with ROS 2 Jazzy; other versions may require compatible rosbag2 plugins. Run the following commands from this repository's root in separate terminals, sourcing ROS 2 in each terminal.

The Go2 URDF and meshes are provided by the Unitree ROS repository. If the `unitree_ros/` directory is missing, clone it into this folder:

```bash
git clone https://github.com/unitreerobotics/unitree_ros.git unitree_ros
```

The upstream Go2 URDF is at `unitree_ros/robots/go2_description/urdf/go2_description.urdf`; this repository's `go2_visualization.urdf` uses meshes from the same description directory.

The URDF contains absolute mesh paths rooted at `/home/melodse/rosbags`. If your checkout is elsewhere, update those `file://` paths in `go2_visualization.urdf` to point to your checkout before starting RViz.

1. Publish the robot description and transforms:

   ```bash
   ros2 run robot_state_publisher robot_state_publisher --ros-args -p robot_description:="$(cat go2_visualization.urdf)"
   ```

2. Start the timestamp relay:

   ```bash
   python3 restamp_joint_states.py
   ```

3. Open RViz:

   ```bash
   rviz2 -d go2_view.rviz
   ```

4. Play the bag, remapping its joint states to the relay's input:

   ```bash
   ros2 bag play go2_recording_02 --remap /joint_states:=/recorded_joint_states
   ```

   Use `go2_recording_02_mcap` instead to play the MCAP copy. Add `--loop` to repeat playback. The relay uses the current ROS clock, so keep the nodes on a consistent clock configuration.

The RViz configuration displays the robot relative to its `base` frame; it does not reconstruct a world trajectory from the recorded `/odom` message.

## Inspect or convert a bag

```bash
ros2 bag info go2_recording_02
ros2 bag info go2_recording_02_mcap
ros2 bag convert -i go2_recording_02 -o convert.yaml
```

The conversion configuration writes to `go2_recording_02_mcap`, which already exists here. Move it aside or choose a different output URI in `convert.yaml` before converting again. Conversion requires the MCAP storage plugin.
