# 将 Isaac Lab 训练的 Go1 策略部署到真机

本文解释一个核心问题：**训练好的策略（`policy.onnx` / `policy.pt`）通过什么步骤才能在真机 Unitree Go1 上运行。**

---

## 1. 核心认知：策略跑在你的电脑上，不是跑在机器人上

训练产出的 `policy.onnx` 只是一个**纯数学函数**（`obs[48] → action[12]`）。它不会“装进” Go1。

- **真正跑这个函数的是你的电脑**（就是现在跑 [deploy/play_mujoco.py](deploy/play_mujoco.py) 回放的那台机器）。
- **Go1 真机在低层控制模式下，对你而言只是一个远程 I/O 设备**：通过一根网线（UDP），每秒 500 次地读它的传感器、写它的电机力矩。
- 机器人板载电脑默认跑的是它自带的“运动模式”控制器，**不跑你的策略**。

> 所以部署的本质 = 写一个循环程序，把真机传感器读数喂进策略，再把策略输出写回真机电机。
> 这个程序就是 [play_mujoco.py](deploy/play_mujoco.py) 的真机版——逻辑一模一样，只是把“读 MuJoCo 状态”换成“读真机 LowState”、把“写 `data.ctrl`”换成“写真机 LowCmd”。

---

## 2. 运行时数据流（真机上每 2ms 循环一遍）

```
你的电脑                                     Go1 真机
  │                                            │
  │ ① 收 LowState（q×12, dq×12, IMU）  ←───────┤  500Hz，UDP 网线
  │                                            │
  │ ② 拼观测向量 obs（与训练同顺序、同维度）      │
  │ ③ 每 10ms(50Hz) 跑一次策略：obs → action   │
  │    target = 默认关节角 + action × 0.25      │
  │ ④ 每 2ms(500Hz) 跑 ActuatorNet：            │
  │    (target − q, dq) → 力矩 tau              │
  │ ⑤ 力矩钳位 ±23.7 N·m                        │
  │                                            │
  │ ⑥ 写 LowCmd（Kp=Kd=0, tau=力矩）  ─────────►│ 电机执行
  │                                            │
  └────────── ⑦ 回到 ①，无限循环 ────────────────┘
```

对照 [play_mujoco.py:269-296](deploy/play_mujoco.py#L269-L296)：②③④⑤ 已经在 MuJoCo 版里实现，真机版只需把 ① 的 `data` 换成 SDK 的 `state`、⑥ 的 `data.ctrl` 换成 `LowCmd`，其余几乎照搬。

**两个文件的职责分工：**

| 文件 | 角色 | 在电脑上由谁跑 |
|---|---|---|
| `policy.onnx` | ②③ 里的策略函数 | onnxruntime |
| `unitree_go1.pt` | ④ 里的 ActuatorNet 力矩模型 | torch |

---

## 3. 为什么不能“拷过去直接跑”（三个缺口）

1. **特权观测 `base_lin_vel`**：48 维观测第一项是基座线速度，真机 IMU 只能测角速度/姿态，测不到线速度 → 需要重训/蒸馏一个去掉该项的策略（第 5 步）。
2. **关节映射/符号/零点不一致**：真机 SDK 的电机顺序是 `FR/FL/RR/RL`（每腿 hip/thigh/calf），Isaac Lab 是 `FL/FR/RL/RR`（髋→大腿→小腿分组）；且真机编码器零点、正负方向与 URDF 默认位姿不同 → 需要逐关节标定（第 4 步）。
3. **执行器模型**：训练用的是 ActuatorNetMLP（力矩），真机必须复现同一网络并 500Hz 下发力矩，否则策略行为对不上。

---

## 4. 从 `.onnx` 到真机跑起来的完整步骤

### 第 1 步：电脑环境（一次性）
- Ubuntu 20.04（**22.04 有坑，见附录**）+ 网线直连 Go1。
- 编译 `unitree_legged_sdk`，拿到 Python 绑定（`robot_interface`）：
  ```bash
  git clone https://github.com/unitreerobotics/unitree_legged_sdk.git
  sudo apt install libboost-all-dev liblcm-dev libmsgpack-dev
  cd unitree_legged_sdk
  mkdir build && cd build
  cmake -DPYTHON_BUILD=TRUE ..   # 必须加，否则只编 C++ 库
  make
  ```
- 依赖：Boost ≥ 1.5.4、CMake ≥ 2.8.3、g++ ≥ 8.3.0、pybind11、msgpack。

### 第 2 步：把机器人切到低层模式
默认开机是“运动模式”。按 Unitree 手册用遥控器切到**低层调试模式**，机器人才会把电机/IMU 开放给你、并接受原始力矩指令。不切这个，任何指令都无效。

### 第 3 步：写那个循环程序（真机版 play_mujoco）
实现第 2 节的 ①–⑦。可以“凭空”写完（不需要真机在场），逻辑与 [play_mujoco.py](deploy/play_mujoco.py) 对仗：
- `robot.py`：封装 SDK 的 `UDP(LOWLEVEL, ...)` + `Safety(Go1)`，读 `LowState`、写 `LowCmd`。
- `observation.py`：构造观测（IMU 四元数→投影重力、陀螺仪→角速度、编码器→关节位置/速度）。
- `actuator_net.py`：复用 [play_mujoco.py:92-136](deploy/play_mujoco.py#L92-L136) 的 `ActuatorNet`，把 200Hz 改成 500Hz 调用。
- `deploy_go1.py`：主循环。

### 第 4 步：标定“翻译表”（最关键、最容易炸）
真机 12 个电机的**序号、正负方向、编码器零点**和 Isaac Lab 定义不一样。上机逐关节标定一张表：

```
sdk 索引 ↔ policy 索引  +  符号(±1)  +  零点偏移
```

填进第 3 步的程序。漏了这步就会像 [issue #386](https://github.com/isaac-sim/IsaacLab/issues/386) 那样**上电就踢腿、触发功率保护**。

SDK 电机序号（来自 `example_torque.py`）：

```
FR_0(髋) FR_1(大腿) FR_2(小腿)  FL_0 FL_1 FL_2  RR_0 RR_1 RR_2  RL_0 RL_1 RL_2
索引    0    1    2          3   4   5      6   7   8     9  10  11
```

### 第 5 步：重训/蒸馏一个“无线速度”的策略（训练侧，可与真机工作并行）
现在 48 维策略含 `base_lin_vel`，真机测不到。在 Isaac Lab 里产出一个 **45 维**（去掉该项）的新策略，重新导出 `policy.onnx`。

- 官方三阶段：① 教师策略（含特权 `base_lin_vel`）→ ② 蒸馏学生策略（只保留 IMU+编码器+动作）→ ③ 学生策略 RL 微调。本仓库 [train.py](scripts/rsl_rl/train.py) 已 import `DistillationRunner`，蒸馏基础设施现成。
- 更简单的 fallback：直接重训 flat，观测去掉 `base_lin_vel`（速度跟踪质量略降但可跑通）。
- 蒸馏 45 维观测 = `[base_ang_vel(3), projected_gravity(3), velocity_commands(3), joint_pos_rel(12), joint_vel(12), last_action(12)]`。

### 第 6 步：渐进联调（真机上按顺序，别跳步）
1. **通信自检**：收到 q/dq/IMU，读数连续无跳变。
2. **零力矩/悬空**：先 `tau=0`，再发小力矩，确认每路电机方向、无踢腿。
3. **逐关节标定**（第 4 步的落地）。
4. **PD 站立锁姿**：先用 Kp/Kd 把机器人锁到站立位姿，验证姿态稳定。
5. **悬空跑策略**：确认无异常力矩。
6. **地面低速小指令** → 逐步放开速度指令。

---

## 5. 附录：Ubuntu 22.04 编译 `unitree_legged_sdk` 的坑

- **C++ 库一般能编，Python 绑定（`robot_interface`）在 22.04 上有已知失败**：[issue #144](https://github.com/unitreerobotics/unitree_legged_sdk/issues/144)（开发机与干净 Docker 均可复现）。
- 常见报错与对策：
  - `ImportError: undefined symbol: PyInstanceMethod_Type` → 静态链接符号问题（[issue #118](https://github.com/unitreerobotics/unitree_legged_sdk/issues/118)）。
  - `Could NOT find pybind11` → 在 `python_wrapper/CMakeLists.txt` 手动加 pybind11 include 路径，或 `-Dpybind11_DIR=.../third-party/pybind11`。
  - `msgpack.hpp not found` → `sudo apt install libmsgpack-dev`。
- 三条出路（从稳到省事）：
  1. **Docker / WSL 里跑 Ubuntu 20.04** 编译（官方与社区均以 20.04 验证，最省心）。
  2. **本机 22.04 硬修**：装 `libmsgpack-dev`、指定 pybind11 路径，再逐个解决静态链接符号问题。
  3. **绕开 SDK，纯 Python 实现 UDP 协议**：Go1 低层 `LowCmd`/`LowState` 是固定大小的 UDP 报文（`struct` 打包 + CRC 校验），自己写收发循环完全可行，彻底不碰编译；代价是要自行核对报文字节布局。

---

## 6. 官方文档地址清单

Go1 是老机型，官方文档未集中在一处，分散如下（按权威/实用排序）：

- [官方下载中心（固件、SDK 更新、手册）](https://www.unitree.com/download/go1/)
- [unitree_legged_sdk（低层控制 SDK，Go1 核心开发文档，兼容版本 v3.8.0）](https://github.com/unitreerobotics/unitree_legged_sdk)
- [unitree_ros_to_real（真机 ROS 接口）](https://github.com/unitreerobotics/unitree_ros_to_real)
- [Unitree 官方 readthedocs（Go1 Edu 页）](https://unitree-docs.readthedocs.io/en/latest/get_started/Go1_Edu.html)
- [宇树文档中心 support.unitree.com（⚠️ 无 Go1 专属低层手册，主要覆盖 Go2/G1 等新机型）](https://support.unitree.com/home/zh/)
- [Trossen Robotics Go1 文档（第三方最完整：低层 SDK / ROS / 上电流程）](https://docs.trossenrobotics.com/unitree_go1_docs/)

实际开发看两个就够：`unitree_legged_sdk` 的 README + `example_torque.py`（协议/结构体/力矩模式），以及 Trossen 文档（上电、进低层模式、调试流程）。

## 7. 参考资料

- [unitree_legged_sdk（官方 SDK）](https://github.com/unitreerobotics/unitree_legged_sdk)
- [example_torque.py（力矩控制范例）](https://atomgit.com/gh_mirrors/un/unitree_legged_sdk/blob/go1/example_py/example_torque.py)
- [Go1-Policy-Deployment（IsaacLab Go1 部署参考）](https://github.com/linchangyi1/Go1-Policy-Deployment)
- [Isaac Lab sim-to-real 指南](https://isaac-sim.github.io/IsaacLab/v2.3.2/source/experimental-features/newton-physics-integration/sim-to-real.html)
- [unitree_sdk2_python 低层控制 DeepWiki](https://deepwiki.com/unitreerobotics/unitree_sdk2_python/4-low-level-control-and-messaging)
- [IsaacLab issue #386（真机 Go1 部署坑）](https://github.com/isaac-sim/IsaacLab/issues/386) / [discussion #3028](https://github.com/isaac-sim/IsaacLab/discussions/3028)
- [unitree_legged_sdk issue #144（22.04 编译失败）](https://github.com/unitreerobotics/unitree_legged_sdk/issues/144) / [issue #118（undefined symbol）](https://github.com/unitreerobotics/unitree_legged_sdk/issues/118)
- [unitree_rl_gym（确认 Go1 需旧 SDK）](https://github.com/unitreerobotics/unitree_rl_gym)
