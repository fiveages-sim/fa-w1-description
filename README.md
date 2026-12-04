# FiveAges W1 Description

This package contains the description files for **FiveAges W1**: a differential-wheeled humanoid
built from a four-joint torso (3 pitch + 1 yaw), a 2-DoF head with a front camera, and dual
Rokae **AR5** arms. The chassis and torso live in this package; arms come from
[`ar5_ccs_description`](../../../../manipulator/Rokae/ar5_ccs_description/README.md) /
[`ar5_srs_description`](../../../../manipulator/Rokae/ar5_srs_description/README.md), and end
effectors from the CCS `eef_type_resolver.xacro` / `eefs.xacro`.

<details>
<summary>Topology, EEF &amp; WBC</summary>

- **Topology**: wheeled humanoid — chassis + 4-DoF torso + head + dual arms.
  `topology:=full` (default) is the whole robot; `topology:=dual` builds an arms-only tree
  rooted at `arm_base` for split-body planning.
- **Platform slots**: `chassis:=w1`（内置差速底盘，默认）/ `linkhou_q1`（Linkhou Q1 差速）；
  `arms:=ar5_srs`（默认）/ `ar5_ccs`。W1 本身没有 `variant:=` 槽。
- **EEF**: keys are the AR5 CCS set (`rg75`, `rg75_heavy`, `leapmotor`, `ag2f90_c`,
  `ag2f120s`, `linkerhand_o7`, `erg32`, …). Default is **no EEF** (`type` empty, arms end at
  `left_tcp` / `right_tcp`); use `left_type:=… right_type:=…` for asymmetric wrists.
- **WBC**: `config/ocs2/task.info`（`manipulatorModelType 1`，差速虚拟底盘 v/ω + 20 关节；
  Pinocchio 顺序 `body_joint1~4 | left×7 | right×7 | head_joint1~2`，`headInputStart = 20`）。
  `baseFrame "base_footprint"`、`bodyFrame "body_link4"`、`headFrame "head_link2"`，
  `eeFrame left_eef` / `eeFrame1 right_eef`。
- **默认模式**：`bodyMode HM_DUAL_BODY_FREE` + `headMode HEAD_GAZE`。腰部 4 关节在默认模式下
  全部可动（3 pitch + yaw）；需要锁腰时切 `HM_DUAL_CUSTOM_LOCK`，需要腰头耦合时切
  `HEAD_FORWARD`，跟随 head 目标用 `HEAD_TRACKING`，锁头用 `HEAD_DISABLE`。
- **头部相机**：Orbbec **Gemini 435Le**。`head_camera` 帧由 `meshes/body/head2.glb` 中
  `material="camera"` 的网格算出 —— 窗口中心 `head_link2` 下 `xyz=(0.09595, 0, 0.1018)`，
  对窗口顶点拟合出的法向相对 +X **下倾 14.55°**，故 `rpy=(-π/2-0.2538, 0, -π/2)`。
  内参用 depth 流：`1280×800`、`HFOV 90° / VFOV 65°` → `fx=640.0, fy=627.874,
  cx=639.5, cy=399.5`（RGB 流是 94°×68°，`fx≈596.81 / fy≈593.02`）。
  Isaac 侧 `payloads/Sensor/sensors.usda`（`Sensor=sensors`）把相机 prim 直接命名为
  **`head_camera`**（与 URDF 帧同名，ROS 发布的 `frame_id` 就是它）：
  `focalLength=10 mm`、`horizontalAperture=20 mm`、`verticalAperture=12.7414 mm`
  （即 90°×65°），深度范围 `0.31–20 m`。
- **自碰撞**：规划 URDF 里 `body_link1~3` 补了 simple 圆柱碰撞，`selfCollision` 覆盖
  身段 × 双臂、头 × 双臂、左右臂互碰共 36 对。
- **底盘**：`w1` 内置差速图（`wheelDistance 0.3692` / `wheelRadius 0.0842`）；Isaac 侧
  `cmd_vel` → 差速轮、`world→odom` Play 首帧锁存，`odom→base_footprint` 取相对位移。
- **分体**：`config/ocs2/dual_arm.info`（14 关节，root `arm_base`）+ `body_joint_controller` +
  `head_joint_controller`。
- **频率**：CM 与 OCS2 控制器 500 Hz，`mpc_frequency 100`。

</details>

![FiveAges W1](.images/fiveages_w1.png)

## 1. Build

```bash
cd ~/ros2_ws
colcon build --packages-up-to fiveages_w1_description --symlink-install
source ~/ros2_ws/install/setup.bash
```

## 2. Visualize

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch humanoid.launch.py robot:=fiveages_w1 collider:=simple
```

| Argument | Description |
|----------|-------------|
| `type:=<ee_key>` | Symmetric EEF，键名见 [ar5_ccs §2](../../../../manipulator/Rokae/ar5_ccs_description/README.md#2-末端执行器)；默认无末端 |
| `left_type:=… right_type:=…` | Asymmetric EEF；**不要**同时传 `type:=` |
| `chassis:=w1` / `linkhou_q1` | 内置差速底盘（默认）/ Linkhou Q1 |
| `arms:=ar5_srs` / `ar5_ccs` | SRS（默认）/ CCS 代际 |
| `topology:=dual` | Arms-only tree rooted at `arm_base`（分体规划用） |
| `collider:=simple` / `convex` | 简化碰撞 / 原始网格 |
| `chassis_joints_movable:=true` | 底盘轮关节可动（默认 `false`，规划时冻结） |

```bash
ros2 launch robot_common_launch humanoid.launch.py robot:=fiveages_w1 chassis:=linkhou_q1 arms:=ar5_ccs type:=rg75
```

### Component

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch component.launch.py robot:=fiveages_w1 type:=upper_body
```

| `type` | Description |
|--------|-------------|
| `base` | 底盘 + 躯干（`chassis:=w1`/`linkhou_q1` 决定底盘） |
| `linkhou_q1` | 单独 Linkhou Q1 底盘 |
| `upper_body` | 躯干 + 头 + 双臂 |
| `arms` | 仅双臂（含末端） |

部件预览默认 `chassis_joints_movable:=true`、`isaac:=true`（不显示相机等 sensor mesh）。

## 3. Control

* Split body

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch ocs2_arm_controller split_body.launch.py robot:=fiveages_w1
```

* Full-body WBC

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch ocs2_arm_controller full_body.launch.py robot:=fiveages_w1
```

* Full-body WBC + Isaac

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch ocs2_arm_controller full_body.launch.py robot:=fiveages_w1 hardware:=isaac
```

默认 `hardware:=mock_components`。分体：臂 `ocs2_arm_controller`（`topology:=dual`，根
`arm_base`）+ 躯干 `body_joint_controller` + 头 `head_joint_controller`；全身：`ocs2_wbc_controller`
（差速底盘 + 腰 + 双臂 + 头，底盘发 `cmd_vel` 给 Isaac 差速图）。

### 模式切换（全身）

| 关键词 | 作用 |
|--------|------|
| `HM_DUAL_BODY_FREE` / `BODY_FREE` | 腰部自由（默认） |
| `HM_DUAL_BODY_TRACKING` | 腰部跟随 body 目标 |
| `HM_DUAL_CUSTOM_LOCK` / `BODY_CUSTOM_LOCK` | 按 `customJointLock` 锁关节（默认锁 `body_joint1/2`） |
| `HM_DUAL_IDLE` / `BODY_LOCK` | 腰部锁定（竖直保持） |
| `HEAD_GAZE` | 注视双手中点（默认，`headMidpointGaze`） |
| `HEAD_TRACKING` | 跟随 head 目标 |
| `HEAD_FORWARD` | 腰头耦合（`headCoupling`） |
| `HEAD_DISABLE` | 锁头 |

### Home

| Home | 躯干 `body_joint1~4` | 双臂（14 维） | 头 `[yaw, pitch]` |
|------|----------------------|---------------|------------------|
| 1 | `[1.0145, -2.2489, -1.2334, 0]` 前倾预备 | AR5 预备位 | `[0, -0.75]` |
| 2 | `[0.6810, -1.5097, -0.8279, 0]` 下蹲 | 收拢 | `[0, 0]` |
| 3 | 同 1 | 同 1 | `[0, 0]` |
| 4 | 同 2 | 同 2 | `[0, 0]` |

## 4. 真机部署

```bash
cd ~/ros2_ws
colcon build --packages-up-to ocs2_wbc_controller ocs2_arm_controller basic_joint_controller \
  fiveages_w1_description eyou_ros2_control rokae_ros2_control --symlink-install
source ~/ros2_ws/install/setup.bash

ros2 launch ocs2_arm_controller full_body.launch.py robot:=fiveages_w1 hardware:=real
ros2 launch ocs2_arm_controller split_body.launch.py robot:=fiveages_w1 hardware:=real type:=rg75

# 笔记本连真机
ros2 launch ocs2_arm_controller full_body.launch.py robot:=fiveages_w1 hardware:=real-laptop
```

真机 ros2_control 拆成左右臂（`rokae_ros2_control/RokaeHardware`）与腰头
（`eyou_ros2_control/EyouHardware`）；仿真走 `mock_components` / `gz` / `isaac`（topic bridge）/
`isaac_sim`（进程内 `IsaacSimSystem`）。

`robot.local.yaml` 片段：

```yaml
platform:
  chassis: linkhou_q1
  arms: ar5_srs
defaults:
  end_effectors:
    type: rg75
  tcp_offset:
    xyz: "0 0 0"
    rpy: "0 0 0"
```

Launch 参数覆盖 profile，优先级 CLI > profile > xacro 默认。

### 分体控制常用话题（`split_body`）

```bash
# 头
ros2 topic pub /head_joint_controller/target_joint_position std_msgs/msg/Float64MultiArray "{data: [0.0, 0.5]}"
# 腰（仅 split_body）
ros2 topic pub /body_joint_controller/target_joint_position std_msgs/msg/Float64MultiArray \
  "{data: [1.014, -2.249, -1.233, 0.0]}"
# 双臂（14 维）
ros2 topic pub /ocs2_arm_controller/target_joint_position std_msgs/msg/Float64MultiArray \
  "{data: [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0]}"
```

## 5. 导航

```bash
ros2 launch robot_common_launch navigation_isaac_gt.launch.py robot:=fiveages_w1
```

Nav2 / EKF 配置在 `config/nav2/`。
