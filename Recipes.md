This page documents various command workflows for tasks.

## Manual drive to build course map/pose

*Start in docker container. Each bullet should be a new terminal/tmux window.*

- `$ roscore`
- `$ roslaunch driver drive.launch`
- `$ roslaunch controls teleop.launch`
- `$ roslaunch systems joystick.launch`
- `$ roslaunch driver serialize_map.launch`
- `$ roslaunch driver serialize_poses.launch`

## Generate waypoints

*Outside of Docker container.*

- `$ docker ps`
- `$ ./racing/waypoints.sh <CONTAINER_ID>`