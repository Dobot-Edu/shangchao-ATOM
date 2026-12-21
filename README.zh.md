# DOBOT ATOM-W 轮式人形机器人商超分拣

[中文](README.zh.md) | [English](README.md)

![Model YOLO](https://img.shields.io/badge/Model-YOLO-1269C7?logo=ultralytics&logoColor=white)
![Vision OpenCV](https://img.shields.io/badge/Vision-OpenCV-5066C7?logo=opencv&logoColor=white)
![Camera RealSense](https://img.shields.io/badge/Camera-RealSense-0068B5?logo=intel&logoColor=white)
![CycloneDDS 0.10.5](https://img.shields.io/badge/CycloneDDS-0.10.5-314669)

# （YOLO 视觉模型）开发说明

版本：V1.0  
日期：2026-07-30

---

## 1. 文档目标

本文档用于指导在 DOBOT ATOM-W 轮式人形机器人上完成视觉抓取功能的开发与部署，重点说明以下内容：

2. 项目中实际使用的主控制脚本与视觉检测脚本。
3. 完成机器人点位调试、头部角度调节与抓取动作微调。
4. 通过 YOLO 视觉模型完成目标检测与抓取流程联调。

---

## 2. 项目概述

本项目基于 DOBOT ATOM-W 轮式人形机器人平台，实现视觉抓取能力。控制端通过 DDS 通信与机器人控制接口交互，视觉端使用 YOLO 目标检测模型完成目标识别和定位，最终由机器人执行抓取动作。

当前实际代码中，主控制脚本为：

- `robot_dds-develop_new/robot_dds-develop/py_viewer/grap_control_new_tts_copy.py`

其余关键脚本包括：

- `robot_dds-develop_new/robot_dds-develop/py_viewer/atom/robot_control_new.py`：上肢点动与点位记录工具
- `yaoshibang/detectBottlelight.py`：YOLO 检测主程序
- `yaoshibang/sn.py`：相机序列号检测脚本

---

## 3. 准备清单

在开始部署前，请确认以下设备与软件已准备就绪：

| 类别 | 内容 | 说明 |
|---|---|---|
| 硬件设备 | DOBOT ATOM-W 轮式人形机器人 | 包含机器人本体、控制器、相机及手臂执行系统 |
| 软件工具 | DobotEX-APP | 用于机器人使能、遥控、关节参数查看 |
| 软件工具 | Walle 建图软件 | 用于地图创建和点位管理 |
| 硬件设备 | 货架以及置物台 | 取货点和放置点 |
---

## 4. 运行环境配置

### 4.1 登录机器人 PC2

通过远程桌面连接到机器人 PC2，使用已配置好的环境进行运行。

### 4.2 安装视觉与控制依赖

若运行环境尚未配置完成，请先安装以下依赖：

```bash
conda activate Atom

# 视觉相关
pip install pyrealsense2
pip install opencv-python
pip install pupil-apriltags

# 机器人控制相关
pip install ruckig
conda install colorama
conda install pinocchio -c conda-forge
pip install -i https://pypi.tuna.tsinghua.edu.cn/simple roboticstoolbox-python
pip install meshcat
```

其中 `ruckig`、`pinocchio`、`roboticstoolbox-python` 和 `meshcat` 是当前控制脚本中所依赖的核心库，缺少时可能会导致机器人模型加载或控制接口初始化失败。

### 4.3 安装 CycloneDDS

基于 PC2 进行上位机控制环境部署，实现 DDS 通讯在 PC2 上运行脚本发送话题消息控制机器人。

步骤 1：安装依赖（若已使用安装包完成安装，可直接进行步骤 2）

```bash
pip install cmake
conda install -c conda-forge cyclonedds
```

步骤 2：解压并安装软件包

请将以下命令中的路径替换为当前项目目录下实际存在的 CycloneDDS 目录。

```bash
# 1. 解压
unzip cyclonedds.zip
cd cyclonedds

# 2. 创建构建目录
rm -rf build
mkdir build
cd build

# 3. 配置 CMake
cmake .. -DCMAKE_INSTALL_PREFIX=$CONDA_PREFIX

# 4. 编译
make -j$(nproc)

# 5. 安装
sudo make install

# 6. 设置环境变量
export CYCLONEDDS_HOME=$CONDA_PREFIX
export CMAKE_PREFIX_PATH=$CONDA_PREFIX:$CMAKE_PREFIX_PATH

# 7. 安装 Python 绑定
pip install cyclonedds==0.10.5 --no-binary cyclonedds
```

步骤 3：配置运行环境变量

```bash
export CYCLONEDDS_URI=/home/dobotpc2/Documents/robot_dds-develop/cyclonedds.xml
```

若实际路径不同，请将上述路径替换为当前项目中的 `cyclonedds.xml` 文件位置。完成后再运行控制脚本，确保 DDS 通信能够正常建立。

---

## 5. 关键文件说明

| 文件路径 | 作用 |
|---|---|
| `robot_dds-develop_new/robot_dds-develop/py_viewer/grap_control_new_tts_copy.py` | 视觉抓取主控制脚本，负责机器人动作流程控制 |
| `robot_dds-develop_new/robot_dds-develop/py_viewer/atom/robot_control_new.py` | 上肢点动调试与点位坐标记录工具 |
| `yaoshibang/detectBottlelight.py` | YOLO 目标检测主程序 |
| `yaoshibang/sn.py` | 查看相机序列号 |
| `yaoshibang/train.py` | 模型训练脚本 |
| `yaoshibang/dataSet.py` | 数据集划分脚本 |

---

## 6. 运行步骤

### 6.1 机器人准备

1. 打开 DobotEX-APP，完成机器人上使能。

2. 确保机器人无报警，且底盘、上肢与头部可以正常运动。

3. 使用 Walle 建图软件创建地图并设置点位，配置放料点、取料点和待机点。

   **操作步骤**：

   （1）打开瓦力建图工具，进入地图实验室，点击新建地图。

   ![](md_images/map_2.png)

   （2）连接 AMR，确保建图工具与机器人底盘通信正常。

   ![](md_images/map_1.png)

   （3）点击 2D 在线初始 -> 开始扫图。

   ![](md_images/map_3.png)

   （4）扫图结束后，点击完成扫图并保存。

   ![](md_images/map_4.png)

   （5）在拓扑编辑中选择新建点位，分别为起始点、工作点和待机点。

   ![](md_images/map_5.png)

   （6）将取料点编号设置为 1001，放料点编号设置为 1003，待机点编号设置为1004。

### 6.2 修改点位编号

根据实际创建的地图点位编号，修改脚本 `robot_dds-develop_new/robot_dds-develop/py_viewer/grap_control_new_tts_copy.py` 中的点位编号和角度参数，确保底盘导航到正确的目标位置。

![](md_images/code_7.png)

![](md_images/code_8.png)

![](md_images/code_9.png)

![](md_images/code_10.png)

### 6.3 抓取姿态调整

1. 运行 `yaoshibang/detectBottlelight.py`和`robot_dds-develop_new/robot_dds-develop/py_viewer/grap_control_new_tts_copy.py`，使机器人执行动作流程。

2. 若手臂高度与货架不匹配，可以调整升降高度或手臂抓取点高度。

   （1）升降高度通过遥控实现，记录DobotEX-APP中机器人关节值填入下方代码。

   ![](md_images/code_3.png)

   （2）手臂高度在如下代码处调整

   ![](md_images/code_4.png)

3. 若抓取时位置不匹配，可以调整手臂x、y补偿值。

   ![](md_images/code_5.png)

### 6.4 放料姿态调整

1. 运行`yaoshibang/detectBottlelight.py`和`robot_dds-develop_new/robot_dds-develop/py_viewer/grap_control_new_tts_copy.py`，使机器人执行动作流程，运行到放料动作阶段后停止程序。

2. 运行 `robot_dds-develop_new/robot_dds-develop/py_viewer/atom/robot_control_new.py`，打开上肢点动界面。

   ![](md_images/code_2.png)

3. 通过点动界面调整左右臂姿态，使末端能够稳定完成放料动作。

4. 将调试后的左右臂关节角度值记录下来，填写到 `robot_dds-develop_new/robot_dds-develop/py_viewer/grap_control_new_tts_copy.py` 中对应的位置。

   ![](md_images/code_1.png)

### 6.5 启动商超分拣

1. 激活 Conda 环境：

```bash
conda activate Atom
```

2. 运行视觉检测脚本：

```bash
python yaoshibang/detectBottlelight.py
```

3. 启动抓取控制脚本：

   新建终端，运行如下指令

```bash
python robot_dds-develop_new/robot_dds-develop/py_viewer/grap_control_new_tts_copy.py
```

---

## 7. 最小验收清单

部署与联调完成后，建议逐项确认：

1. 机器人已成功上使能并无报警。
2. 相机已正常连接，并能显示实时视频。
3. YOLO 检测脚本能够稳定识别目标。
4. `robot_dds-develop_new/robot_dds-develop/py_viewer/grap_control_new_tts_copy.py` 可以正常启动并执行动作流程。
5. 手臂关节参数已调整到可抓取状态。
6. 目标检测与机器人抓取动作可以联调成功。

---

## 8. 备注

1. `grap_control_new_tts_copy.py` 为调试版本，相比原版 `grap_control_new_tts.py` 删除了遥控切换任务逻辑，调试时无需手动进行遥控切换操作。

2. 代码中默认对全图进行目标识别，在抓取过程中可能会识别到机械手上的目标物体，导致多次识别到已抓取的物体，代码可能一直识别到某一边，现象上为抓取一边瓶子后不动。已将灯光巡检任务中框定检测区域的逻辑移植到本任务中，可框选检测区域，避免误识别。

   ![](md_images/code_6.png)
