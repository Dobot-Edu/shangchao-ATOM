# DOBOT ATOM-W Retail Sorting

[中文](README.zh.md) | [English](README.md)

![Model YOLO](https://img.shields.io/badge/Model-YOLO-1269C7?logo=ultralytics&logoColor=white)
![Vision OpenCV](https://img.shields.io/badge/Vision-OpenCV-5066C7?logo=opencv&logoColor=white)
![Camera RealSense](https://img.shields.io/badge/Camera-RealSense-0068B5?logo=intel&logoColor=white)
![CycloneDDS 0.10.5](https://img.shields.io/badge/CycloneDDS-0.10.5-314669)

# YOLO Vision Development Guide

Version V1.0  
Date 2026-07-30

---

## 1. Objectives

This guide covers vision-guided picking on the DOBOT ATOM-W wheeled humanoid.

2. Identify the main control and detection scripts.
3. Tune waypoints, head angles and grasp poses.
4. Test YOLO detection and grasping together.

---

## 2. Overview

The controller communicates with ATOM-W over DDS. YOLO identifies and locates objects for the robot to grasp.

Main controller

- `robot_dds-develop_new/robot_dds-develop/py_viewer/grap_control_new_tts_copy.py`

Other key scripts

- `robot_dds-develop_new/robot_dds-develop/py_viewer/atom/robot_control_new.py` for upper-body jogging and pose capture
- `yaoshibang/detectBottlelight.py` for YOLO detection
- `yaoshibang/sn.py` for camera serial number discovery

---

## 3. Requirements

Prepare the following hardware and software.

| Type | Item | Purpose |
|---|---|---|
| Hardware | DOBOT ATOM-W wheeled humanoid | Robot, controller, camera and arms |
| Software | DobotEX-APP | Enable, remote control and joint inspection |
| Software | Walle | Mapping and waypoint management |
| Hardware | Shelf and table | Pickup and drop-off stations |
---

## 4. Runtime setup

### 4.1 Connect to PC2

Use Remote Desktop to access the configured environment on PC2.

### 4.2 Vision and control dependencies

Install any missing dependencies.

```bash
conda activate Atom

# Vision
pip install pyrealsense2
pip install opencv-python
pip install pupil-apriltags

# Robot control
pip install ruckig
conda install colorama
conda install pinocchio -c conda-forge
pip install -i https://pypi.tuna.tsinghua.edu.cn/simple roboticstoolbox-python
pip install meshcat
```

The controller requires `ruckig`, `pinocchio`, `roboticstoolbox-python` and `meshcat`. Missing libraries may prevent model loading or control initialization.

### 4.3 Install CycloneDDS

Scripts on PC2 publish DDS topics to control the robot.

Step 1. Install prerequisites. Skip to step 2 if already installed.

```bash
pip install cmake
conda install -c conda-forge cyclonedds
```

Step 2. Extract and install the package

Replace paths with the actual CycloneDDS directory in this project.

```bash
# 1. Extract
unzip cyclonedds.zip
cd cyclonedds

# 2. Create the build directory
rm -rf build
mkdir build
cd build

# 3. Configure CMake
cmake .. -DCMAKE_INSTALL_PREFIX=$CONDA_PREFIX

# 4. Build
make -j$(nproc)

# 5. Install
sudo make install

# 6. Set environment variables
export CYCLONEDDS_HOME=$CONDA_PREFIX
export CMAKE_PREFIX_PATH=$CONDA_PREFIX:$CMAKE_PREFIX_PATH

# 7. Install Python bindings
pip install cyclonedds==0.10.5 --no-binary cyclonedds
```

Step 3. Set runtime variables

```bash
export CYCLONEDDS_URI=/home/dobotpc2/Documents/robot_dds-develop/cyclonedds.xml
```

Use the actual path to `cyclonedds.xml` before starting the controller so DDS can connect.

---

## 5. Key files

| Path | Purpose |
|---|---|
| `robot_dds-develop_new/robot_dds-develop/py_viewer/grap_control_new_tts_copy.py` | Vision-guided grasp sequence |
| `robot_dds-develop_new/robot_dds-develop/py_viewer/atom/robot_control_new.py` | Upper-body jogging and pose capture |
| `yaoshibang/detectBottlelight.py` | YOLO object detection |
| `yaoshibang/sn.py` | Camera serial numbers |
| `yaoshibang/train.py` | Model training |
| `yaoshibang/dataSet.py` | Dataset splitting |

---

## 6. Operation

### 6.1 Prepare the robot

1. Enable the robot in DobotEX-APP.

2. Check for alarms and verify base, upper-body and head movement.

3. Use Walle to map pickup, drop-off and standby points.

   **Mapping procedure**

   1. Open Map Lab in Walle and create a map.

   ![](md_images/map_2.png)

   2. Connect the AMR and verify base communication.

   ![](md_images/map_1.png)

   3. Select 2D online initialization and start scanning.

   ![](md_images/map_3.png)

   4. Finish scanning and save.

   ![](md_images/map_4.png)

   5. Create start, work and standby points in the topology editor.

   ![](md_images/map_5.png)

   6. Assign 1001 to pickup, 1003 to drop-off and 1004 to standby.

### 6.2 Set waypoint IDs

Match waypoint IDs and angles in `robot_dds-develop_new/robot_dds-develop/py_viewer/grap_control_new_tts_copy.py` to the map so the base reaches each destination.

![](md_images/code_7.png)

![](md_images/code_8.png)

![](md_images/code_9.png)

![](md_images/code_10.png)

### 6.3 Tune grasp poses

1. Run `yaoshibang/detectBottlelight.py` and `robot_dds-develop_new/robot_dds-develop/py_viewer/grap_control_new_tts_copy.py` to execute the motion sequence.

2. If the arm misses the shelf height, adjust the lift or the grasp height.

   1. Adjust the lift remotely and copy the joint readings from DobotEX-APP into the code below.

   ![](md_images/code_3.png)

   2. Adjust arm height here.

   ![](md_images/code_4.png)

3. Tune arm X and Y offsets for lateral misalignment.

   ![](md_images/code_5.png)

### 6.4 Tune placement

1. Run `yaoshibang/detectBottlelight.py` and `robot_dds-develop_new/robot_dds-develop/py_viewer/grap_control_new_tts_copy.py` and stop at the placement stage.

2. Launch `robot_dds-develop_new/robot_dds-develop/py_viewer/atom/robot_control_new.py` for upper-body jogging.

   ![](md_images/code_2.png)

3. Jog both arms until the end effectors can place objects reliably.

4. Record both sets of joint angles in `robot_dds-develop_new/robot_dds-develop/py_viewer/grap_control_new_tts_copy.py`.

   ![](md_images/code_1.png)

### 6.5 Start retail sorting

1. Activate Conda.

```bash
conda activate Atom
```

2. Run detection.

```bash
python yaoshibang/detectBottlelight.py
```

3. Start the grasp controller.

   Run the following in a new terminal.

```bash
python robot_dds-develop_new/robot_dds-develop/py_viewer/grap_control_new_tts_copy.py
```

---

## 7. Acceptance checklist

Verify each item after integration.

1. Robot enabled without alarms.
2. Camera connected with live video.
3. YOLO detects targets reliably.
4. `robot_dds-develop_new/robot_dds-develop/py_viewer/grap_control_new_tts_copy.py` starts and runs the motion sequence.
5. Arm joint settings allow grasping.
6. Integrated detection and grasping work together.

---

## 8. Notes

1. `grap_control_new_tts_copy.py` is a debugging version of `grap_control_new_tts.py` with remote task switching removed. No manual task switch is needed during debugging.

2. Full-frame detection may repeatedly detect a bottle already in the gripper. The robot can then stall after picking on one side. Use the region selection feature adapted from the light inspection task to exclude held objects.

   ![](md_images/code_6.png)
