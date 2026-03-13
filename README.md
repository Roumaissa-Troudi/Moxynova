# Moxynova Pick-and-Place Container

This repository now includes a Dockerized ROS 2 environment for simulation-first pick-and-place work with:

- ROS 2 Jazzy
- Gazebo Harmonic
- MoveIt 2 and MoveIt Task Constructor
- Universal Robots Gazebo simulation packages
- Robotiq gripper description support
- ros2_control, perception, and vision tooling

The GitHub repository you referenced is a ROS 1 / Gazebo Classic project. This setup keeps the same UR pick-and-place direction, but moves the stack to the current ROS 2 + Gazebo combination for new work.

## Quick start

Allow local X11 clients:

```bash
xhost +local:
```

Build the image:

```bash
docker compose build
```

Start an interactive shell with your host UID and GID:

```bash
LOCAL_UID=$(id -u) LOCAL_GID=$(id -g) docker compose run --rm pick-place
```

Inside the container, build any packages you add under `src/`:

```bash
cd /workspaces/moxynova_ws
colcon build --symlink-install
source install/setup.bash
```

Launch a UR5e simulation with MoveIt:

```bash
ros2 launch ur_simulation_gz ur_sim_moveit.launch.py ur_type:=ur5e
```

Try a MoveIt Task Constructor reference demo:

```bash
ros2 launch moveit_task_constructor_demo demo.launch.py
```

When you are done, revoke the X11 permission again:

```bash
xhost -local:
```

## Workspace layout

- Put your custom ROS 2 packages in `src/`
- The container mounts `./src` to `/workspaces/moxynova_ws/src`
- `build/`, `install/`, and `log/` live in named Docker volumes so the source tree stays clean

## Notes

- If you need NVIDIA passthrough, add `gpus: all` to the compose service after the NVIDIA Container Toolkit is installed on the host.
- The compose file already enables X11, host networking, shared memory, and `/dev/dri` for Gazebo and RViz.
