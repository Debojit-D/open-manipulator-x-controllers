# OpenMANIPULATOR-X Controllers

Advanced ROS 1 controllers for the ROBOTIS OpenMANIPULATOR-X, with C++ implementations of gravity compensation, impedance control, and trajectory-tracking impedance control.

## Controllers

| Controller | Source | Configuration |
| --- | --- | --- |
| Gravity compensation | [C++](advanced_robotics_control/src/gravity_compensation_controller.cpp) | [YAML](advanced_robotics_control/config/gravity_compensation_controller.yaml) |
| Static impedance control | [C++](advanced_robotics_control/src/impedance_control_controller.cpp) | [YAML](advanced_robotics_control/config/impedance_control_controller.yaml) |
| Trajectory-tracking impedance control | [C++](advanced_robotics_control/src/trajectory_tracking_impedance_control_controller.cpp) | [YAML](advanced_robotics_control/config/trajectory_tracking_impedance_control_controller.yaml) |

The controllers are implemented as ROS control plugins. The package also includes launch files, additional publisher interfaces, and historical robot-motion trial scripts.

## Repository structure

```text
advanced_robotics_control/
  config/       Controller parameters
  include/      C++ controller headers
  launch/       ROS launch files
  src/          C++ controller implementations
Trial_Codes/    Historical experimental and motion scripts
```

## Getting started

Use an existing ROS 1 catkin workspace with the compatible ROBOTIS OpenMANIPULATOR hardware and simulation packages installed. The launch files depend on `open_manipulator_hw`.

```bash
cd ~/catkin_ws/src
git clone https://github.com/Debojit-D/open-manipulator-x-controllers.git
cd ..
catkin_make
source devel/setup.bash
```

The original launch files expose a simulation option. For example:

```bash
roslaunch advanced_robotics_control impedance_control_controller.launch sim:=true
```

Review controller gains, robot configuration, hardware interfaces, and safety limits before attempting physical robot execution. The historical setup has not been retested as part of this README update.

## Related research

For the research on geometric transfer of iteratively learned control inputs, see [Geometric ILC Transfer](https://github.com/Debojit-D/geometric-ilc-transfer). It covers robotic cutting, two-finger manipulation, and the reuse of learned inputs across geometrically related tasks. The reorganized research code is currently available on the [consolidation branch](https://github.com/Debojit-D/geometric-ilc-transfer/tree/organize/geometric-ilc).

This repository remains available as a standalone reference for OpenMANIPULATOR-X control implementations.

## Acknowledgements

The ROS package builds on the ROBOTIS OpenMANIPULATOR ecosystem. Original author and license information is retained in the package metadata and source files.
