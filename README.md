# Embodied Multi-Agent Navigation

## Map and Save the TurtleBot4 Simulation Environment

This workflow starts the TurtleBot4 simulator, builds a map with SLAM, and
saves the map in this repository.

The current map files are:

```text
maps/warehouse_map.yaml
maps/warehouse_map.pgm
```

Run each long-running command in a separate terminal and leave it running.

### 0. Set Up Every New Terminal

Run this first whenever you open a terminal:

```bash
conda deactivate
source /opt/ros/humble/setup.bash
echo "$ROS_DISTRO"
```

Expected output:

```text
humble
```

### 1. Start the TurtleBot4 Simulation

In Terminal 1:

```bash
cd ~/Desktop/embodied_multi_agent_nav
source /opt/ros/humble/setup.bash
ros2 launch turtlebot4_ignition_bringup turtlebot4_ignition.launch.py
```

This launches the Gazebo environment, TurtleBot4, camera, LiDAR, odometry,
and ROS bridge.

### 2. Check the Robot Topics

In Terminal 2:

```bash
source /opt/ros/humble/setup.bash
ros2 topic list
```

Important topics include:

```text
/cmd_vel
/odom
/scan
/oakd/rgb/preview/image_raw
/tf
/tf_static
```

To show only relevant topics:

```bash
ros2 topic list | grep -E 'cmd_vel|odom|scan|image|tf'
```

### 3. Start SLAM

Keep the simulator running. In Terminal 2:

```bash
source /opt/ros/humble/setup.bash
ros2 launch turtlebot4_navigation slam.launch.py
```

SLAM uses LiDAR data from `/scan`, motion data from `/odom`, and transforms
from `/tf`. It publishes the generated occupancy grid on `/map`.

### 4. Check the Map Topic

In Terminal 3:

```bash
source /opt/ros/humble/setup.bash
ros2 topic list | grep map
ros2 topic echo /map --once
```

The topic list should include `/map`. If the second command prints occupancy
grid data, SLAM is publishing the map.

### 5. Move the Robot

In Terminal 3:

```bash
source /opt/ros/humble/setup.bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

Useful keys:

| Key | Action |
| --- | --- |
| `i` | Move forward |
| `,` | Move backward |
| `j` | Turn left |
| `l` | Turn right |
| `k` | Stop |

Move slowly through the environment and cover each reachable area so SLAM can
build a complete map.

### 6. View the Map in RViz

In Terminal 4:

```bash
source /opt/ros/humble/setup.bash
ros2 launch turtlebot4_viz view_robot.launch.py
```

RViz should display the robot, laser scan, and generated map. If the map is not
visible, add a `Map` display with the topic set to `/map`.

### 7. Save the Map

After mapping is complete, keep the simulator and SLAM running. In Terminal 5:

```bash
cd ~/Desktop/embodied_multi_agent_nav
source /opt/ros/humble/setup.bash
mkdir -p maps
ros2 run nav2_map_server map_saver_cli \
  -f maps/warehouse_map \
  --ros-args -p save_map_timeout:=10.0
```

This creates or replaces:

```text
maps/warehouse_map.yaml
maps/warehouse_map.pgm
```

Verify the files:

```bash
ls -lh maps/warehouse_map.yaml maps/warehouse_map.pgm
```

The YAML file refers to `warehouse_map.pgm` by relative path, so keep both
files together in the `maps/` directory.
