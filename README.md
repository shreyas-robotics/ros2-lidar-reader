# ROS2 LiDAR Reader

This ROS2 node subscribes to the `/scan` topic and prints the nearest obstacle distance from LiDAR data.

## Features
- Reads LiDAR scan data
- Calculates nearest obstacle distance
- Displays the distance in terminal

## Run the node

source install/setup.bash  
ros2 run lidar_reader lidar_reader_node