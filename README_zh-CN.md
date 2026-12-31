<!--
  SPDX-FileCopyrightText: 2024-2026 LimX Dynamics Technology Co., Ltd.
  SPDX-License-Identifier: Apache-2.0
-->

<div align="center">

<img src="docs/images/render_banner.jpg" alt="TRON2 机器人描述：由 MuJoCo 模型渲染的 TRON2A WF、DASF、DAM 和 DASF2 型号" width="100%">

[English](README.md) | **中文**

[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-tron2--robot--description-FFD21E?logo=huggingface&logoColor=black)](https://huggingface.co/limxdynamics/tron2-robot-description)
[![在线体验](https://img.shields.io/badge/%E5%9C%A8%E7%BA%BF%E4%BD%93%E9%AA%8C-TRON2%20Teleop-FF9D00?logo=huggingface&logoColor=white)](https://huggingface.co/spaces/limxdynamics/tron2-teleop)
[![微信开发者社区](https://img.shields.io/badge/%E5%BE%AE%E4%BF%A1-%E5%BC%80%E5%8F%91%E8%80%85%E7%A4%BE%E5%8C%BA-07C160?logo=wechat&logoColor=white)](https://github.com/limxdynamics/limxdynamics/blob/main/doc/wechat_qr.png)

<p align="center"><sub>合作采购请联系 <a href="mailto:opensource@limxdynamics.com">opensource@limxdynamics.com</a></sub></p>

[![CI](https://github.com/limxdynamics/tron2-robot-description/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/limxdynamics/tron2-robot-description/actions/workflows/ci.yml)
[![ROS](https://img.shields.io/badge/ROS-1%20%7C%202-22314E?logo=ros)](#ros-包ros-packages)
[![MuJoCo](https://img.shields.io/badge/MuJoCo-MJCF-0A7BBB)](https://mujoco.org/)
[![Isaac Sim](https://img.shields.io/badge/Isaac%20Sim-USD-76B900?logo=nvidia)](https://developer.nvidia.com/isaac/sim)

</div>

# TRON2 机器人描述（TRON2 robot description）

> **TRON2 开源生态的一部分。** 上手路线和其他 TRON2 仓库：[TRON2 快速上手](https://github.com/limxdynamics/limxdynamics/blob/main/doc/quickstart_cn.md#tron2)。

面向 **TRON2A** 与 **TRON2B** 机器人各型号的 URDF / xacro、MuJoCo XML、网格（mesh）以及可选的 USD 资产 —— 同一批九个型号的两个硬件版本，共 18 套模型。本仓库用于仿真、可视化以及下游工具链（ROS 1/2、MuJoCo、Isaac Sim 等）。

## 型号一览（Variants）

每张图均由该型号在本仓库中的 MuJoCo 模型渲染，使用相同的相机角度与灯光。

| | 型号 | 说明 | 驱动自由度 | 格式 |
|:-:|---|---|:-:|---|
| <img src="docs/images/render_DA_TRON2A.jpg" width="320" alt="DA_TRON2A"> | `DA_TRON2A` | 双臂机械手加夹爪；躯干安装 IMU 坐标系。 | 14 | URDF · Xacro · MJCF · USD |
| <img src="docs/images/render_DACH_TRON2A.jpg?v=20261224" width="320" alt="DACH_TRON2A"> | `DACH_TRON2A` | 双臂配置，**加装 2 自由度头部**（yaw / pitch）。 | 16 | URDF · Xacro · MJCF · USD |
| <img src="docs/images/render_WF_TRON2A.jpg" width="320" alt="WF_TRON2A"> | `WF_TRON2A` | **轮式**腿部设计（膝关节 + 轮）；躯干 IMU。 | 10 | URDF · Xacro · MJCF · USD |
| <img src="docs/images/render_SF_TRON2A.jpg" width="320" alt="SF_TRON2A"> | `SF_TRON2A` | **实心足踝**（Sole Ankle）腿部设计（无轮）；躯干 IMU。 | 10 | URDF · Xacro · MJCF · USD |
| <img src="docs/images/render_WFYG_TRON2A.jpg" width="320" alt="WFYG_TRON2A"> | `WFYG_TRON2A` | WF 基础上加装 **上肢外设**（手臂、夹爪、塔杆挂载结构）。 | 18 | URDF · Xacro · MJCF · USD |
| <img src="docs/images/render_SFYG_TRON2A.jpg" width="320" alt="SFYG_TRON2A"> | `SFYG_TRON2A` | SF 基础上加装与 `WFYG_TRON2A` 相同的 **上肢外设** 组件。 | 18 | URDF · Xacro · MJCF · USD |
| <img src="docs/images/render_DASF_TRON2A.jpg" width="320" alt="DASF_TRON2A"> | `DASF_TRON2A` | **上下拼接式人形** — `SF` 踝俯仰腿型通过 `transition_upper_Link` 与 `DACH` 双臂 + 2 自由度头部上肢拼接。 | 26 | URDF · Xacro · MJCF · USD |
| <img src="docs/images/render_DASF2_TRON2A.jpg" width="320" alt="DASF2_TRON2A"> | `DASF2_TRON2A` | **半人马式** 变体 — 两组 `SF` 式腿型（前 `_F`、后 `_B`）搭配 `DACH` 双臂 + 头部上肢。 | 36 | URDF · MJCF · USD |
| <img src="docs/images/render_DAM_TRON2A.jpg" width="320" alt="DAM_TRON2A"> | `DAM_TRON2A` | **双臂移动操作机器人** — `DACH` 双臂 + 2 自由度头部上肢，安装在电动升降立柱上，下接四轮转向移动底盘。 | 25 | URDF · Xacro · MJCF · USD |

**YG** 后缀表示更丰富的上肢 / 塔杆外设布局（手臂、手部及配件结构，详见 [各型号外部传感器](#各型号外部传感器external-sensors-by-variant)）。**DASF** / **DASF2** 变体将此前独立的下肢（`SF`）与上肢（`DACH`）描述拼接为单一人形，每个身体分段各配一路 IMU。

### TRON2A 与 TRON2B 的区别

上表为 `tron2a/` 下的 **TRON2A** 系列。`tron2b/` 是同样九个型号的 **TRON2B** 硬件版本，装配体与文件布局相同。

| | TRON2A（`tron2a/`） | TRON2B（`tron2b/`） |
|---|---|---|
| 型号数量 | 9 | 9 —— 型号相同 |
| 提供的格式 | URDF · Xacro · MJCF · USD（`DASF2` 无 xacro） | URDF · MJCF · USD —— **无 xacro**，URDF/MJCF 直接编写 |
| STL 网格 | 299 | 295 |
| USD 文件 | 45 | 45 |
| URDF 零位 | 实机出厂标定零位 | 膝盖前倾姿态（见 [关节零位约定](#关节零位约定joint-zero-convention)） |
| 模型质量 | 见 [模型质量](#模型质量model-mass) | 见 [模型质量](#模型质量model-mass) |

`docs/images/` 下的渲染图仅覆盖 TRON2A，也可作为 TRON2B 的布局参考（TRON2B 的 **YG** 型号换装了更新的一套传感器）。两棵目录树的逐文件清单见 [`ASSETS.md`](ASSETS.md)。

**选哪个目录：** 需要与出厂状态的 TRON2A 实机、或与 `tron2_rl_lab` 中训练出的 TRON2A 策略对齐时用 `tron2a/`；面向 TRON2B 硬件，或希望训练与查看时直接用膝盖前倾零位（不必再叠加 180° 髋偏航偏置）时用 `tron2b/`。

## 快速开始（Quick start）

无需 ROS，即可在 MuJoCo 中预览任一型号：

```bash
git clone https://github.com/limxdynamics/tron2-robot-description.git
cd tron2-robot-description
pip install "mujoco>=2.3"
python -m mujoco.viewer --mjcf=tron2a/DACH_TRON2A/xml/robot.xml
```

将 `DACH_TRON2A` 替换为 `tron2a/` 或 `tron2b/` 下的任意目录即可（例如 `tron2b/DACH_TRON2B`）。`DASF2_TRON2A` 可加载 `xml/default_pose.xml`，从站立关键帧开始。

## 仓库结构（Repository layout）

每个型号位于 `tron2a/<VARIANT>/`（TRON2A）或 `tron2b/<VARIANT>/`（TRON2B）目录下：

| 路径 | 内容 |
|------|-----------|
| `urdf/` | 生成的或手工维护的 URDF |
| `xacro/` | xacro 源文件（宏 include、碰撞选项）—— 仅 TRON2A |
| `xml/` | 带 IMU site 的 MuJoCo 模型（`robot.xml`）；`DACH_TRON2A` 另有 `robot_vis.xml`（见[型号细节](#型号细节variant-details)） |
| `meshes/` | 模型引用的二进制 STL 网格（视觉 + 碰撞） |
| `usd/` | 用于 Isaac Sim / Omniverse 工作流的 USD 资产 |

参考图片（含上文渲染图）位于 [`docs/images/`](docs/images/)。

**本仓库有意不包含：** 控制策略文件（`.onnx`、`.pt`、`.pth`、`.ckpt`）；SDK 二进制（`.so`、`.dll`、`.dylib`、`.lib`）或 Python wheel；逐机身或全局的出厂标定数值；固件或引导程序产物；运动 / 轨迹数据（rosbag、MCAP、HDF5 记录）；客户或站点特定的配置。部署栈、模型权重与 SDK 请参见 [逐际动力](https://github.com/limxdynamics) 的其他 TRON2 仓库。

## 关节零位约定（Joint zero convention）

- **旋转 / 平动关节：** 在这些模型中，**零角度或零位移** 指导出的 URDF/MuJoCo 关节轴定义与静止中性网格姿态一致时的关节值。请以此作为控制器与仿真器的软件零位。**本仓库不发布任何标定数值** —— URDF 仅编码名义几何零位。
- **浮动基座（Floating base）：** 基座在世界坐标系中为 **浮动**（六自由度：位置 + 姿态）。MuJoCo 通常在根节点使用 **free joint**；URDF 在适用处使用 **floating** 基座关节。变换请以 **`base_Link`** / 文档中约定的根链接为基准；世界位姿来自仿真或你的定位栈。
- **坐标约定：** 除非集成栈另有说明，遵循典型的 ROS 用法：以根链接为基准，**x** 向前、**y** 向左、**z** 向上。
- **TRON2A 与 TRON2B 的零位**（影响 `SF`、`SFYG`、`DASF` 的 `SF` 式腿部，以及 `DASF2` 的前后两组腿）：
  - **`tron2a/`（TRON2A）：** 出厂前每台机器人都会经过 **出厂标定**，使关节零位与 URDF 零位对齐；仅在硬件维修或重大装配变更之后才需要参照维护流程。该零位 **并非** 行走控制所用的膝盖前倾姿态。要获得膝盖前倾姿态，需要在控制器或状态初始化中将每条腿的 **髋关节偏航（hip yaw）** 旋转 **180°**（π rad），例如 `proximal_yaw_L_Joint` / `proximal_yaw_R_Joint`。
  - **`tron2b/`（TRON2B）：** URDF 零位 **直接定义为膝盖前倾姿态**，**与实物机器人出厂零位不一致**。这是有意为之的设计选择，让模型在训练与直观理解上更方便（无需再脑内换算 180° 偏航即可直接看出行走站姿）。**部署到 TRON2B 实机时，必须应用相应的关节偏置**（即 180° 髋偏航旋转的逆变换），以在 URDF/仿真约定与实机出厂零位之间进行转换。

| 零位姿态（TRON2A 名义运动学零位） | 用于控制的膝盖前倾姿态（每腿 yaw 约 180° 后） |
| :---: | :---: |
| <img src="docs/images/render_SF_TRON2A_zero.jpg" alt="SF zero position" width="400" /> | <img src="docs/images/render_SF_TRON2A_knees_forward.jpg" alt="SF knees-forward pose" width="400" /> |

<sub>两张图都加了相同的轻微髋 / 膝 / 踝弯曲，以便看清膝盖朝向；两者唯一的区别是髋关节偏航的 180° 偏置。</sub>

## 各型号外部传感器（External sensors by variant）

以下总结本仓库中所建模的 **躯干安装与塔杆安装外设**。所有型号的 IMU 在 URDF 中均为固定在根节点上的链接，在 MuJoCo 中均为带四元数 / 陀螺 / 加速度计传感器的 site。**Gazebo** 一栏指 URDF 中已附带插件的情况。实物硬件可能包含此处未建模的设备。对于 **YG** 型号，**Mast & auxiliary URDF (YG)** 一列同时列出模型链接名称与机器人实物硬件（所有 LiDAR / RTK / 计算单元 / 手臂侧负载均安装在 **手臂转接支架** 上，对应 URDF 链接 **`transition_Link`**）。

| Variant | Torso IMU | RGB-D / depth (chest, D435-class) | Mast & auxiliary URDF (YG) | Notes |
|--------|-----------|-------------------------------------|------------------------------|--------|
| `DA_TRON2A` | 有 — 链接 `base_imu` | 有 — `d435_Link` + `d435_optical_frame`（仅几何；无 Gazebo depth 插件） | — | MuJoCo：在 site `base_imu` 上提供四元数 / 陀螺 / 加速度计。 |
| `DACH_TRON2A` | 有 — 链接 `base_imu` | 有 — `d435_Link` + `d435_optical_frame`；带 Gazebo depth camera 插件 | — | 本仓库提供完整 URDF/xacro/XML/USD；2 自由度头部（`head_yaw` / `head_pitch`）。MuJoCo IMU 位于 site `base_imu`。 |
| `WF_TRON2A` | 有 — 链接 `base_imu`；Gazebo `base_imu_sensor` | 有 — `d435_Link` + `d435_optical_frame`；带 Gazebo depth camera 插件 | — | |
| `SF_TRON2A` | 有 — 与 WF 相同 | 有 — 与 WF 相同的 D435 Gazebo 配置 | — | |
| `WFYG_TRON2A` | 有 | 有 — 与 WF 相同的胸前 D435 | **URDF（网格 / 运动学）：** `transition_Link`（转接件）、`camera_mount_Link`、`radar_Link`、`antenna_L_Link`、`antenna_R_Link`。**实物硬件**（安装在 `transition_Link` 上）：LiDAR **RoboSense Fairy96**（速腾 Fairy96）；双臂 **AgileX Piper X**（松灵 PiperX）；RTK **Huace M722**（华测 M722）；计算单元 **NVIDIA Jetson Orin NX**。**仿真说明：** URDF 仅提供几何 / 碰撞；本包 **不** 提供 Gazebo 雷达 / RF 传感器插件。 | |
| `SFYG_TRON2A` | 有 | 有 | **与 `WFYG_TRON2A` 相同的 YG 组件** — 相同的 URDF 链接集合、相同的实物硬件（`transition_Link` 上的 Fairy96、Piper X、M722、Orin NX），以及相同的仿真注意事项。 |  |
| `DASF_TRON2A` | 两路 — 下肢 `base_imu`，上肢 `upper_base_imu` | 有 — 上肢 `d435_U_Link` + `d435_optical_frame_U` | — | `SF` 腿型与 `DACH` 双臂 / 头部通过 `transition_upper_Link` 拼接；MuJoCo 在 `base_imu` 与 `upper_base_imu` 两个站点均配置 IMU 传感器。 |
| `DAM_TRON2A` | 有 — 链接 `base_imu` | 有 — 头部 `d455_Link` + `d455_optical_frame`，底盘 `d435_Link` + `d435_optical_frame`（MuJoCo 相机 `d455_depth`、`d435_depth`） | — | 移动操作机器人：底盘前 / 后激光雷达（`lidar_F_Link`、`lidar_B_Link`）与底盘相机（`chassis_camera_Link`），仅几何。MuJoCo IMU 位于 site `base_imu`。 |
| `DASF2_TRON2A` | 三路 — `limx_F_imu`（前腿）、`limx_B_imu`（后腿）、`limx_H_imu`（头部 / 上肢） | 有 — `d435_F_Link`、`d435_B_Link`、`d435_H_Link`（前 / 后 / 头部相机） | — | 半人马式：两组 `SF` 式腿型（经 `transition_middle_Link` 连接前腿，后腿直连）加上通过 `transition_upper_Link` 拼接的 `DACH` 上肢。 |

**图例：** “RGB-D / depth” 沿用 Intel RealSense **D435** 风格的光学坐标系与 Gazebo `depth` 传感器命名（如存在，为 `d435_camera_sensor`）。如需仿真雷达或额外相机，请自行添加驱动或 Gazebo 插件。

## 模型质量（Model mass）

下表为各型号 MuJoCo 模型（`xml/robot.xml`）中机器人本体的总质量，即机器人运动学树内所有 `<inertial>` 质量之和；不含仅用于可视化的 mocap body（`DACH_TRON2A` 中的 `target_left_body` / `target_right_body`）。

| 型号 | TRON2A | TRON2B |
|---|--:|--:|
| `WF` | 34.912 kg | 35.542 kg |
| `SF` | 34.812 kg | 35.662 kg |
| `WFYG` | 41.677 kg | 42.306 kg |
| `SFYG` | 41.577 kg | 42.426 kg |
| `DA` | 59.712 kg ¹ | 60.242 kg ¹ |
| `DACH` | 61.292 kg ¹ | 61.822 kg ¹ |
| `DASF` | 66.843 kg | 68.205 kg |
| `DASF2` | 104.675 kg | 106.875 kg |
| `DAM` | 83.757 kg | 84.287 kg |

¹ `DA` 和 `DACH` 安装在固定支架上，模型里包含这个支架：躯干下方约 1 m 高的立柱 `base_2_Link`（名义质量 10 kg）和 0.72 × 0.72 m 的底板 `base_3_Link`（名义质量 20 kg）。去掉这 30 kg，双臂机器人本体为 29.712 / 30.242 kg（`DA`，TRON2A / TRON2B）和 31.292 / 31.822 kg（`DACH`）。

- **URDF 与 MJCF：** 同一型号的 URDF 通常每个 IMU 多 0.01 kg。原因是 URDF 将 IMU 建为独立的 `base_imu` 链接（0.01 kg），而 MJCF 中为无质量的 site。
- **夹爪模型：** `robot_grasper.*` 总质量不变，只是把集总的夹爪质量分配到了各个铰接夹爪链接上。
- **以上为仿真模型质量，不是实机规格。** 实机包含本仓库未建模的部件（线缆、紧固件、选配外设，以及足式型号的防滚架等）。硬件参数见官方 [TRON 2 产品参数](https://limxdynamics.com/tron2/spec)；实机重量请咨询公司销售。

使用 MuJoCo 复算：

```bash
python -c "import mujoco, sys; m = mujoco.MjModel.from_xml_path(sys.argv[1]); print(round(sum(m.body_subtreemass[i] for i in range(1, m.nbody) if m.body_parentid[i] == 0 and m.body_mocapid[i] < 0), 3))" tron2a/DACH_TRON2A/xml/robot.xml
```

## 型号细节（Variant details）

上文未涵盖、各型号特有的细节。路径以 `tron2a/` 为例；`tron2b/` 布局相同，后缀为 `_TRON2B`。

| 型号 | 特有内容 | 典型文件 |
|---|---|---|
| `DA_TRON2A` | 双足机器人，配 **双臂** 与 **平行夹爪**，适用于面向操作的仿真与控制开发。手臂末端为 `grasper_L_Link` / `grasper_R_Link`（在默认 `robot.urdf` 中固定连接）。 | `urdf/robot.urdf`、`xml/robot.xml` |
| `DACH_TRON2A` | 与 `DA` 相同的双臂组件，另配 **2 自由度头部**（`head_yaw_Joint`、`head_pitch_Joint`）用于感知。`xml/robot_vis.xml` 是同一台机器人的凸分解碰撞模型，含专用的手腕碰撞网格，用于参考动作的碰撞检测；与 `robot.xml` 一样有 16 个执行器。仅 TRON2A 提供。 | `urdf/robot.urdf`、`xml/robot.xml`、`xml/robot_vis.xml`、`usd/`、`meshes/` |
| `WF_TRON2A` | 面向移动：踝部配 **驱动轮**（`wheel_L_Link` / `wheel_R_Link`），并带膝关节（`knee_*`）。 | `urdf/robot.urdf`、`xml/robot.xml` |
| `SF_TRON2A` | 采用 **踝关节俯仰** 而非车轮；髋 / 膝层级的拓扑与 `WF` 相同。 | `urdf/robot.urdf`、`xml/robot.xml` |
| `WFYG_TRON2A` | `WF` 底座加装 **双臂**、夹爪以及 **塔杆挂载的附属几何**（`camera_mount_Link`、嵌套的 `radar_Link`、成对的 `antenna_*` 链接）。MuJoCo 模型中有一个固定的 `gripper_pick` 刚体，标记抓取规划用的夹爪拾取点。 | `urdf/robot.urdf`、`xml/robot.xml` |
| `SFYG_TRON2A` | `SF` 腿型，配与 `WFYG` 相同的 **YG** 上肢、塔杆外设和 `gripper_pick` 刚体。 | `urdf/robot.urdf`、`xml/robot.xml` |
| `DASF_TRON2A` | `SF` 腿型通过 `transition_upper_Link` 与 `DACH` 式双臂 + 2 自由度头部上肢拼接，即把双足腿部与双臂组件上下拼成一个完整人形。 | `urdf/robot_rl.urdf`、`xml/robot.xml` |
| `DAM_TRON2A` | `DACH` 式双臂 + 2 自由度头部，安装在 **直线升降轴**（`lift_Joint`，0–0.611 m）和 **四轮转向移动底盘**（`steering_{L,R}_{F,B}_Joint` + `wheel_{L,R}_{F,B}_Joint`，共 8 个关节）上；底盘几何来自 AgileX Ranger Air（见 [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)）。共 25 个执行器：手臂 14、头部 2、升降 1、转向 4、轮 4。 | `urdf/robot.urdf`、`urdf/robot_rl.urdf`、`xml/robot.xml`、`usd/`、`meshes/` |
| `DASF2_TRON2A` | 两组 `SF` 式腿型前后拼接（`front_base_Link` 与 `back_base_Link` 经 `transition_middle_Link` 连接），并在前腿上方通过 `transition_upper_Link` 拼接 `DACH` 式上肢。 | `urdf/robot.urdf`、`xml/robot.xml`、`xml/default_pose.xml`（站立关键帧，仅 TRON2A） |

**DACH 夹爪型号。** `DACH_TRON2A`（长夹爪）在 [`robot_grasper.urdf`](tron2a/DACH_TRON2A/urdf/robot_grasper.urdf) 中包含腕部相机坐标系。`DACH_TRON2B`（短夹爪）从左到右为[固定](tron2b/DACH_TRON2B/urdf/robot.urdf)、[可开合](tron2b/DACH_TRON2B/urdf/robot_grasper.urdf)、[可开合带腕部相机](tron2b/DACH_TRON2B/urdf/robot_grasper_wristcam.urdf)。MuJoCo 取图用 [`robot_grasper_wristcam.xml`](tron2b/DACH_TRON2B/xml/robot_grasper_wristcam.xml)。

![DACH_TRON2B 夹爪对比，橙色为腕部相机和支架](docs/images/DACH_TRON2B_grippers.jpg)

## ROS 包（ROS packages）

catkin / colcon 的包清单为 [`package.xml`](package.xml)。ROS 包名为 **`robot_description`**。通过提供的 [`CMakeLists.txt`](CMakeLists.txt) 将 `tron2a` / `tron2b` 资产树安装到工作空间的 share 目录。

**ROS 1（Noetic）：**

```bash
cd ~/catkin_ws/src
ln -s /path/to/tron2-robot-description robot_description
cd ..
catkin_make -DCATKIN_WHITELIST_PACKAGES=robot_description
source devel/setup.bash
```

**ROS 2（Humble 或更新版本）：**

```bash
cd ~/ros2_ws/src
ln -s /path/to/tron2-robot-description robot_description
cd ..
colcon build --packages-select robot_description
source install/setup.bash
```

资产将安装至 `$(ros2 pkg prefix robot_description)/share/robot_description/tron2a/<VARIANT>/` 与 `.../tron2b/<VARIANT>/`；`CMakeLists.txt` 会同时安装两棵目录树。

在 Rviz 中预览某个型号：

```bash
ros2 launch urdf_tutorial display.launch.py \
  model:=$(ros2 pkg prefix robot_description)/share/robot_description/tron2a/WF_TRON2A/urdf/robot.urdf
```

## 校验（Verification）

以下命令即 CI 所运行的内容（见 [`.github/workflows/ci.yml`](.github/workflows/ci.yml)），覆盖 `tron2a/` 与 `tron2b/` 两棵目录树。在提 PR 前先在本地跑一遍可以省去多次评审往返。

```bash
# 1. URDF well-formed
for u in tron2a/*/urdf/*.urdf tron2b/*/urdf/*.urdf; do check_urdf "$u"; done

# 2. MuJoCo can load every XML
pip install "mujoco>=2.3"
for x in tron2a/*/xml/*.xml tron2b/*/xml/*.xml; do
  python -c "import mujoco, sys; mujoco.MjModel.from_xml_path(sys.argv[1])" "$x"
done

# 3. xacro expands cleanly (TRON2A only — TRON2B ships no xacro; needs a ROS env for $(find tron2_gazebo))
pip install xacro
for x in tron2a/*/xacro/robot.urdf.xacro; do xacro "$x" > /dev/null; done

# 4. Generic XML sanity
xmllint --noout tron2a/*/urdf/*.urdf tron2b/*/urdf/*.urdf tron2a/*/xml/*.xml tron2b/*/xml/*.xml
```

## 许可与署名（License & attribution）

本项目基于 **Apache License, Version 2.0**（2004 年 1 月）发布。完整许可文本请参见 [`LICENSE`](LICENSE) 文件。SPDX 标识符：`Apache-2.0`。

- [`NOTICE`](NOTICE) — 必要的署名声明。
- [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) — 各资产的出处，以及 YG 和 DAM 型号所引用的外部硬件说明。
- [`SECURITY.md`](SECURITY.md) — 如何上报安全漏洞。
- [`CONTRIBUTING.md`](CONTRIBUTING.md) — 再生成流程、网格策略、DCO 签署说明。
- [`ASSETS.md`](ASSETS.md) — 资产清单与生成流水线。
- [`CHANGELOG.md`](CHANGELOG.md) — 发布说明。

## 引用与支持（Cite & support）

如果你在学术或公开工作中使用了本描述，请按下述方式引用本仓库：

```
@misc{limx_tron2_robot_description_2026,
  title  = {TRON2 robot description},
  author = {LimX Dynamics},
  year   = {2026},
  howpublished = {\url{https://github.com/limxdynamics/tron2-robot-description}}
}
```

- **Bug 反馈、功能需求与集成问题：** [GitHub Issues](https://github.com/limxdynamics/tron2-robot-description/issues)。
- **安全上报：** 邮件 `contact@limxdynamics.com`；另见 [`SECURITY.md`](SECURITY.md)。
