# Mobile robot simulation in ROS and Gazebo

[Browse the final_binh ROS package on Google Drive](https://drive.google.com/drive/folders/1w5ywv_yFIRyHTY76q3gleYQaRKOzopMC)

This university project models a wheeled mobile robot for simulation. The package separates the robot description and geometry from the launch files and Python controller.

## Project guide

| File or directory | What to inspect |
| --- | --- |
| `urdf/` and `meshes/` | Robot links, joints and STL geometry for the chassis, wheels and camera |
| `launch/display.launch` and `launch/rviz.rviz` | Model visualization and RViz configuration |
| `launch/gazebo.launch` | Gazebo simulation setup |
| `scripts/controller.py` | Python controller |
| `package.xml` and `CMakeLists.txt` | Package dependencies and build configuration |

## Reviewing the simulation

Keep the package directory structure intact so mesh references resolve. Check the package name and dependencies in `package.xml` before building in a compatible ROS workspace. Inspect the robot model in RViz first, then open the Gazebo launch file to review how the simulated robot is loaded.

## Scope

This folder documents the robot model and controller. The wider project involved Cartographer mapping and YOLOv8 person tracking in simulation. The linked package alone has not been verified to reproduce those experiments.
