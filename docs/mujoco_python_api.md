# MuJoCo Python API Reference (v3.8.1)

> 来源：本地 conda 环境 `isaaclab` 中安装的 `mujoco==3.8.1` 包
> 官方文档：https://mujoco.readthedocs.io/en/stable/python.html

## 目录

1. [安装与快速入门](#1-安装与快速入门)
2. [核心数据结构](#2-核心数据结构)
3. [仿真循环](#3-仿真循环)
4. [模型构建](#4-模型构建)
5. [运动学与动力学](#5-运动学与动力学)
6. [雅可比与接触](#6-雅可比与接触)
7. [传感器与执行器](#7-传感器与执行器)
8. [渲染与可视化](#8-渲染与可视化)
9. [工具函数](#9-工具函数)
10. [枚举类型](#10-枚举类型)
11. [完整示例](#11-完整示例)

---

## 1. 安装与快速入门

### 安装

```bash
pip install mujoco
```

MuJoCo 库已打包在 PyPI 中，无需额外下载。

### 最简示例

```python
import mujoco
import mujoco.viewer as viewer

XML = """
<mujoco>
  <worldbody>
    <body>
      <freejoint/>
      <geom type="box" name="my_box" size="1 1 1" rgba="1 0 0 1"/>
    </body>
  </worldbody>
</mujoco>
"""

model = mujoco.MjModel.from_xml_string(XML)
data = mujoco.MjData(model)

with viewer.launch_passive(model, data) as v:
    for _ in range(2000):
        mujoco.mj_step(model, data)
        v.sync()
```

### 运行环境注意

- macOS 上 `launch_passive` 需要使用 `mjpython` 启动器（替代 `python`）
- `mjpython my_script.py` 或 `mjpython -m IPython`

---

## 2. 核心数据结构

### 2.1 MjModel — 模型定义

**构造函数：**

```python
# 从 XML 字符串加载
model = mujoco.MjModel.from_xml_string(xml_str)

# 从 XML 文件加载
model = mujoco.MjModel.from_xml_path("robot.xml")

# 从二进制 MJB 文件加载
model = mujoco.MjModel.from_binary_path("robot.mjb")

# 从 MjSpec 编译
model = spec.compile()
```

**关键属性：**

| 属性 | 类型 | 说明 |
|---|---|---|
| `nq` | int | 广义位置维度 |
| `nv` | int | 广义速度维度 |
| `nu` | int | 控制量维度 |
| `na` | int | 执行器维度 |
| `nbody` | int | 刚体数量 |
| `njnt` | int | 关节数量 |
| `ngeom` | int | 几何体数量 |
| `nsite` | int | 站点数量 |
| `nmesh` | int | 网格数量 |
| `nsensor` | int | 传感器数量 |
| `nkey` | int | 关键帧数量 |
| `nconmax` | int | 最大接触数量 |
| `opt` | MjOption | 仿真选项（见 2.3） |
| `stat` | MjStatistic | 模型统计 |
| `body_mass` | (nbody,) float64 | 各刚体质量 |
| `body_inertia` | (nbody,3) float64 | 各刚体惯性 |
| `body_pos` | (nbody,3) float64 | 各刚体位置 |
| `body_quat` | (nbody,4) float64 | 各刚体四元数 |
| `body_parentid` | (nbody,) int32 | 父刚体索引 |
| `jnt_type` | (njnt,) int32 | 关节类型 (mjtJoint) |
| `jnt_qposadr` | (njnt,) int32 | 关节在 qpos 中的起始地址 |
| `jnt_dofadr` | (njnt,) int32 | 关节在 qvel 中的起始地址 |
| `jnt_range` | (njnt,2) float64 | 关节限位 |
| `geom_type` | (ngeom,) int32 | 几何体类型 (mjtGeom) |
| `geom_size` | (ngeom,3) float64 | 几何体尺寸参数 |
| `geom_friction` | (ngeom,3) float64 | 摩擦系数 |
| `geom_rgba` | (ngeom,4) float32 | 颜色 |
| `actuator_ctrlrange` | (na,2) float64 | 控制范围 |
| `actuator_forcerange` | (na,2) float64 | 力范围 |
| `actuator_gear` | (na,6) float64 | 传动比 |
| `actuator_group` | (na,) int32 | 执行器组 |
| `sensor_type` | (nsensor,) int32 | 传感器类型 |
| `sensor_dim` | (nsensor,) int32 | 传感器维度 |
| `names` | bytes | 所有名称字符串（用 `\0` 分隔） |

**名称查询：**

```python
# 名称 → ID
body_id = mujoco.mj_name2id(model, mujoco.mjtObj.mjOBJ_BODY, "torso")
joint_id = mujoco.mj_name2id(model, mujoco.mjtObj.mjOBJ_JOINT, "hip_yaw")

# ID → 名称
name = mujoco.mj_id2name(model, mujoco.mjtObj.mjOBJ_GEOM, 3)

# 读取关节状态
qpos_addr = model.jnt_qposadr[joint_id]  # 在 qpos 中的起始位置
dof_addr = model.jnt_dofadr[joint_id]     # 在 qvel 中的起始位置
```

### 2.2 MjData — 仿真数据（运行时状态）

```python
data = mujoco.MjData(model)  # 必须与配套的 MjModel 一起使用
```

**关键属性：**

| 属性 | shape | 说明 |
|---|---|---|
| `time` | scalar | 仿真时间 |
| `qpos` | (nq,) | 广义位置 |
| `qvel` | (nv,) | 广义速度 |
| `qacc` | (nv,) | 广义加速度 |
| `qacc_warmstart` | (nv,) | 加速度热启动 |
| `qacc_smooth` | (nv,) | 平滑加速度（不含约束力） |
| `ctrl` | (nu,) | 控制信号 |
| `act` | (na,) | 执行器激活状态 |
| `act_dot` | (na,) | 执行器激活变化率 |
| `qfrc_applied` | (nv,) | 施加的广义力 |
| `xfrc_applied` | (nbody,6) | 施加在刚体上的外力/力矩 |
| `qfrc_actuator` | (nv,) | 执行器产生的广义力 |
| `qfrc_passive` | (nv,) | 被动弹簧-阻尼力 |
| `qfrc_bias` | (nv,) | 偏向力 |
| `qfrc_constraint` | (nv,) | 约束力 |
| `qfrc_inverse` | (nv,) | 逆动力学结果 |
| `sensordata` | (nsensordata,) | 传感器数据 |
| `mocap_pos` | (nmocap,3) | 动捕位置 |
| `mocap_quat` | (nmocap,4) | 动捕四元数 |
| `xpos` | (nbody,3) | 刚体全局位置 |
| `xquat` | (nbody,4) | 刚体全局四元数 |
| `xmat` | (nbody,9) | 刚体全局旋转矩阵 |
| `xipos` | (nbody,3) | 刚体惯性坐标系全局位置 |
| `ximat` | (nbody,9) | 刚体惯性坐标系全局旋转矩阵 |
| `geom_xpos` | (ngeom,3) | 几何体全局位置 |
| `geom_xmat` | (ngeom,9) | 几何体全局旋转矩阵 |
| `site_xpos` | (nsite,3) | 站点全局位置 |
| `site_xmat` | (nsite,9) | 站点全局旋转矩阵 |
| `cinert` | (nbody,10) | 基于COM的惯性 |
| `cvel` | (nbody,6) | 基于COM的速度 |
| `cdof` | (nv,6) | 基于COM的DOF运动 |
| `energy` | (2,) | [势能, 动能] |
| `subtree_linvel` | (nbody,3) | 子树线速度 |
| `subtree_angmom` | (nbody,3) | 子树角动量 |
| `ncon` | int | 当前接触数量 |
| `contact` | MjContact list | 接触列表 |
| `nefc` | int | 约束力数量 |
| `efc_force` | (nefc,) | 约束力大小 |
| `efc_vel` | (nefc,) | 约束速度 |
| `efc_aref` | (nefc,) | 约束参考加速度 |
| `efc_AR` | (nefc,) | 逆约束惯性 |
| `efc_D` | (nefc,) | 约束惯性对角 |
| `userdata` | (nuserdata,) | 用户自定义数据 |

**数据重置：**

```python
mujoco.mj_resetData(model, data)            # 重置到默认状态
mujoco.mj_resetDataKeyframe(model, data, 0)  # 重置到第 k 个关键帧
```

### 2.3 MjOption — 仿真选项

通过 `model.opt` 访问：

| 选项 | 默认值 | 说明 |
|---|---|---|
| `timestep` | 0.002 | 仿真时间步长 |
| `integrator` | 0 | 积分器类型 (0=Euler, 1=RK4, 2=implicit) |
| `iterations` | 100 | 求解器最大迭代次数 |
| `tolerance` | 1e-8 | 求解器容差 |
| `solver` | 2 | 求解器 (0=PGS, 1=CG, 2=Newton) |
| `gravity` | [0, 0, -9.81] | 重力矢量 |
| `wind` | [0, 0, 0] | 风 |
| `density` | 0.0 | 介质密度 |
| `viscosity` | 0.0 | 介质粘度 |
| `cone` | 0 | 摩擦锥类型 (0=pyramidal, 1=elliptic) |
| `jacobian` | 2 | 雅可比类型 |
| `enableflags` | 0 | 启用的功能标志 |
| `disableflags` | 0 | 禁用的功能标志 |
| `impratio` | 1.0 | 隐式比率 |
| `o_margin` | 0.0 | 接触边距 |
| `o_solref` | [0.02, 1.0] | 约束求解参考 |
| `o_solimp` | [0.9, 0.95, 0.001, 0.5, 2.0] | 约束求解阻抗 |

**XML 示例：**

```xml
<option timestep="0.002" gravity="0 0 -9.81" integrator="0"/>
```

### 2.4 MjContact — 接触信息

```python
for i in range(data.ncon):
    contact = data.contact[i]
    # contact.dist    — 接触距离（负值表示穿透）
    # contact.pos     — 接触位置 (3,)
    # contact.frame   — 接触坐标系 (9,) 旋转矩阵
    # contact.friction — 摩擦系数 (5,)
    # contact.geom1   — 几何体1索引
    # contact.geom2   — 几何体2索引
    # contact.mu      — 摩擦系数标量
```

**接触力提取：**

```python
force = np.zeros(6)
mujoco.mj_contactForce(model, data, contact_id, force)
# force[:3]  = 接触力
# force[3:]  = 接触力矩
```

### 2.5 MjStatistic — 模型统计

通过 `model.stat` 访问：

| 属性 | 说明 |
|---|---|
| `meanmass` | 平均质量 |
| `meaninertia` | 平均惯性 |
| `meansize` | 平均尺寸 |
| `extent` | 模型范围 |
| `center` | 模型中心 |

---

## 3. 仿真循环

### 3.1 核心仿真函数

```python
# 标准一步仿真（正动力学 + 数值积分）
mujoco.mj_step(model, data)
# 等效于：mj_step1 + (用户设置ctrl/xfrc_applied) + mj_step2

# 多步仿真
mujoco.mj_step(model, data, nstep=10)

# 两步仿真（允许在步骤间设置控制量）
mujoco.mj_step1(model, data)      # 第1步：计算偏向力、执行器力等
data.ctrl[:] = control_signal      # 用户设置控制量
mujoco.mj_step2(model, data)      # 第2步：数值积分

# 仅正动力学（不积分）
mujoco.mj_forward(model, data)     # 更新 qacc, sensordata 等，不推进时间

# 逆动力学（需预先设置 data.qacc）
mujoco.mj_inverse(model, data)     # 计算 qfrc_inverse

# 带跳过的正动力学/逆动力学
mujoco.mj_forwardSkip(model, data, skipstage, skipsensor)
mujoco.mj_inverseSkip(model, data, skipstage, skipsensor)
```

### 3.2 完整仿真循环模板

```python
import mujoco
import numpy as np

# PD控制示例：单摆
XML = """
<mujoco>
  <worldbody>
    <body>
      <joint name="hinge" type="hinge" axis="0 1 0"/>
      <geom type="capsule" size="0.05" fromto="0 0 0 0 0 -0.5"/>
    </body>
  </worldbody>
  <actuator>
    <motor name="m" joint="hinge"/>
  </actuator>
</mujoco>
"""

model = mujoco.MjModel.from_xml_string(XML)
data = mujoco.MjData(model)

# 获取索引
joint_id = mujoco.mj_name2id(model, mujoco.mjtObj.mjOBJ_JOINT, "hinge")
act_id = mujoco.mj_name2id(model, mujoco.mjtObj.mjOBJ_ACTUATOR, "m")
qpos_addr = model.jnt_qposadr[joint_id]
qvel_addr = model.jnt_dofadr[joint_id]

# PD 参数
target = np.deg2rad(45.0)
kp, kd = 15.0, 1.5

# 仿真循环
for step in range(4000):
    q = data.qpos[qpos_addr]
    dq = data.qvel[qvel_addr]
    data.ctrl[act_id] = kp * (target - q) - kd * dq
    mujoco.mj_step(model, data)

    if step % 100 == 0:
        print(f"t={data.time:.3f}, q={np.rad2deg(q):.1f}°")
```

### 3.3 积分器

```python
# Euler 积分器（半隐式）
mujoco.mj_Euler(model, data)

# Runge-Kutta 显式积分器
mujoco.mj_RungeKutta(model, data, N=4)

# 隐式积分器
mujoco.mj_implicit(model, data)
```

### 3.4 状态管理

```python
# 获取状态
state = np.zeros(mujoco.mj_stateSize(model, mujoco.mjtState.mjSTATE_FULLPHYSICS))
mujoco.mj_getState(model, data, state, spec=mujoco.mjtState.mjSTATE_FULLPHYSICS)

# 设置状态
mujoco.mj_setState(model, data, state, spec=mujoco.mjtState.mjSTATE_FULLPHYSICS)

# 复制数据和状态
mujoco.mj_copyData(dest_data, model, src_data)
mujoco.mj_copyState(model, src_data, dest_data, spec=mujoco.mjtState.mjSTATE_FULLPHYSICS)
```

### 3.5 状态验证

```python
mujoco.mj_checkPos(model, data)  # 检查 qpos，重置异常值
mujoco.mj_checkVel(model, data)  # 检查 qvel，重置异常值
mujoco.mj_checkAcc(model, data)  # 检查 qacc，重置异常值
```

---

## 4. 模型构建

### 4.1 从 XML 加载

```python
# 从字符串
model = mujoco.MjModel.from_xml_string(xml_str)

# 从文件
model = mujoco.MjModel.from_xml_path("robot.xml")

# 从二进制（高效）
model = mujoco.MjModel.from_binary_path("robot.mjb")

# 保存为 MJB
mujoco.mj_saveModel(model, "robot.mjb")

# 保存为 MJCF
mujoco.mj_saveLastXML("robot.xml", model)
```

### 4.2 程序化构建 — MjSpec API

```python
from mujoco import MjSpec

# 创建规范
spec = MjSpec()

# 或从文件加载
spec = MjSpec.from_file("robot.xml")
spec = MjSpec.from_string(xml_str)

# 添加子元素
worldbody = spec.worldbody

# 添加刚体
body = worldbody.add_body(name="torso", pos=[0, 0, 0.5])

# 添加关节
body.add_joint(name="hip_yaw", type=mujoco.mjtJoint.mjJNT_HINGE, axis=[0, 0, 1])

# 添加几何体
body.add_geom(name="torso_geom", type=mujoco.mjtGeom.mjGEOM_CAPSULE,
              size=[0.1, 0.5], rgba=[0.8, 0.2, 0.2, 1])

# 添加执行器
spec.add_actuator(name="hip_motor", target="hip_yaw",
                  trntype=mujoco.mjtTrn.mjTRN_JOINT,
                  ctrlrange=[-1, 1], forcerange=[-10, 10])

# 添加传感器
spec.add_sensor(name="joint_pos", type=mujoco.mjtSensor.mjSENS_JOINTPOS,
                objtype=mujoco.mjtObj.mjOBJ_JOINT, objname="hip_yaw")

# 编译为 MjModel
model = spec.compile()

# 重新编译（修改后）
spec.recompile(model, data)
```

**关键 MjSpec 方法：**

| 方法 | 说明 |
|---|---|
| `spec.worldbody` | 获取世界体（根刚体） |
| `spec.body(name)` | 按名称查找刚体 |
| `spec.joint(name)` | 按名称查找关节 |
| `spec.geom(name)` | 按名称查找几何体 |
| `spec.actuator(name)` | 按名称查找执行器 |
| `spec.sensor(name)` | 按名称查找传感器 |
| `spec.compile()` | 编译为 MjModel |
| `spec.copy()` | 深拷贝 |
| `spec.attach(child, prefix, frame)` | 附加另一个模型 |
| `spec.to_xml()` | 导出为 XML 字符串 |

**MjsBody 方法：**

| 方法 | 说明 |
|---|---|
| `add_body(name, pos, quat, ...)` | 添加子刚体 |
| `add_joint(name, type, axis, ...)` | 添加关节 |
| `add_freejoint()` | 添加自由关节 |
| `add_geom(name, type, size, ...)` | 添加几何体 |
| `add_site(name, pos, ...)` | 添加站点 |
| `add_camera(name, pos, ...)` | 添加相机 |
| `add_light(name, pos, ...)` | 添加光源 |
| `add_frame(name, ...)` | 添加框架 |

**MjsJoint 类型：**

| 枚举值 | 说明 |
|---|---|
| `mjJNT_FREE` | 自由关节（6 DOF） |
| `mjJNT_BALL` | 球关节（3 DOF） |
| `mjJNT_HINGE` | 铰链关节（1 DOF） |
| `mjJNT_SLIDE` | 滑动关节（1 DOF） |

**MjsGeom 类型 (mjtGeom)：**

| 枚举值 | 说明 |
|---|---|
| `mjGEOM_PLANE` | 平面 |
| `mjGEOM_SPHERE` | 球体 |
| `mjGEOM_CAPSULE` | 胶囊体 |
| `mjGEOM_CYLINDER` | 圆柱体 |
| `mjGEOM_BOX` | 盒子 |
| `mjGEOM_ELLIPSOID` | 椭球体 |
| `mjGEOM_MESH` | 三角网格 |
| `mjGEOM_HFIELD` | 高度场 |
| `mjGEOM_SDF` | 符号距离场 |

---

## 5. 运动学与动力学

### 5.1 前向运动学

```python
# 正运动学（更新 xpos, xquat, xmat 等全局量）
mujoco.mj_kinematics(model, data)

# 位置相关计算
mujoco.mj_fwdPosition(model, data)

# 速度相关计算（更新 cvel, cdof_dot）
mujoco.mj_fwdVelocity(model, data)
```

### 5.2 前向动力学

```python
# 完整前向动力学管线：
mujoco.mj_fwdAcceleration(model, data)  # 计算 qacc_smooth（非约束力）
mujoco.mj_fwdActuation(model, data)     # 计算 qfrc_actuator（执行器力）
mujoco.mj_fwdConstraint(model, data)    # 求解约束（更新 qfrc_constraint, efc_force）

# 或者一步完成：
mujoco.mj_forward(model, data)  # = fwdPosition + fwdVelocity + fwdAcceleration
```

### 5.3 逆动力学

```python
# 逆动力学：给定 qacc，计算 qfrc_inverse
data.qacc[:] = target_acceleration
mujoco.mj_inverse(model, data)
# 结果在 data.qfrc_inverse 中

# RNE 算法（递归牛顿-欧拉）
mujoco.mj_rne(model, data)
```

### 5.4 被动力和肌腱力

```python
# 被动弹簧阻尼力
mujoco.mj_passive(model, data)

# 肌腱计算
mujoco.mj_tendon(model, data)

# 传动系统
mujoco.mj_transmission(model, data)
```

### 5.5 惯性矩阵

```python
import numpy as np

# 完整惯性矩阵
M = np.zeros((model.nv, model.nv))
mujoco.mj_fullM(model, M, data.qM)
# 或者在新 API 中直接：
mujoco.mj_fullM(model, M, data.qM)

# 稀疏惯性矩阵分解
mujoco.mj_factorM(model, data)

# 矩阵-向量乘法
vec = np.random.randn(model.nv)
res = np.zeros(model.nv)
mujoco.mj_mulM(model, data, res, vec)

# 求解 M*x = y
mujoco.mj_solveM(model, data, x, y)
```

### 5.6 能量计算

```python
mujoco.mj_energyPos(model, data)  # 势能 → data.energy[0]
mujoco.mj_energyVel(model, data)  # 动能 → data.energy[1]
```

### 5.7 COM 计算

```python
mujoco.mj_comPos(model, data)  # 基于COM的运动学
mujoco.mj_comVel(model, data)  # 基于COM的速度
# 结果在 data.subtree_linvel, data.subtree_angmom

# 总质量
total_mass = mujoco.mj_getTotalmass(model)
mujoco.mj_setTotalmass(model, 10.0)  # 缩放到目标总质量
```

---

## 6. 雅可比与接触

### 6.1 雅可比计算

```python
# 端点雅可比 (3×nv 平移 + 3×nv 旋转)
jacp = np.zeros((3, model.nv))  # 平移雅可比
jacr = np.zeros((3, model.nv))  # 旋转雅可比

# 指定 body 上某点的雅可比
mujoco.mj_jac(model, data, jacp, jacr, point=[0, 0, -0.5], body=body_id)

# 刚体坐标系雅可比
mujoco.mj_jacBody(model, data, jacp, jacr, body_id)

# 刚体 COM 雅可比
mujoco.mj_jacBodyCom(model, data, jacp, jacr, body_id)

# 几何体雅可比
mujoco.mj_jacGeom(model, data, jacp, jacr, geom_id)

# 站点雅可比
mujoco.mj_jacSite(model, data, jacp, jacr, site_id)

# 点-轴雅可比
mujoco.mj_jacPointAxis(model, data, jacp, jacr, point, axis, body_id)

# 子树 COM 雅可比
mujoco.mj_jacSubtreeCom(model, data, jacp, body_id)

# 雅可比时间导数
mujoco.mj_jacDot(model, data, jacp, jacr, point, body_id)
```

### 6.2 碰撞检测

```python
# 运行碰撞检测
mujoco.mj_collision(model, data)

# 接触列表
for i in range(data.ncon):
    contact = data.contact[i]

# 添加自定义接触
success = mujoco.mj_addContact(model, data, contact)

# 最大可能接触数
max_contacts = mujoco.mj_maxContact(model, geom1_id, geom2_id, has_margin=-1)
```

### 6.3 约束系统

```python
# 构建约束
mujoco.mj_makeConstraint(model, data)

# 计算约束惯性
mujoco.mj_projectConstraint(model, data)

# 计算参考约束
mujoco.mj_referenceConstraint(model, data)

# 更新约束
mujoco.mj_constraintUpdate(model, data, jar, cost, flg_coneHessian)

# 查找约束岛
mujoco.mj_island(model, data)
```

### 6.4 射线检测

```python
# 单射线
dist = mujoco.mj_ray(model, data, pnt=origin, vec=direction,
                     geomgroup=None, flg_static=1, bodyexclude=-1)

# 多射线（从一个点发出）
dists = np.zeros(n_rays)
mujoco.mj_multiRay(model, data, pnt=origin, vec=directions_flat,
                   geomgroup=None, flg_static=1, bodyexclude=-1,
                   geomid=None, dist=dists, normal=None, nray=n_rays, cutoff=100.0)

# 特定几何体的射线
mujoco.mj_rayHfield(model, data, geomid, pnt, vec)
mujoco.mj_rayMesh(model, data, geomid, pnt, vec)
mujoco.mj_rayFlex(model, data, flex_layer, flg_vert, flg_edge, flg_face, flg_skin,
                  flexid, pnt, vec)
```

### 6.5 坐标系变换

```python
# 局部→全局
xpos = np.zeros(3)
xmat = np.zeros(9)
mujoco.mj_local2Global(data, xpos, xmat, local_pos, local_quat, body_id,
                       sameframe=mujoco.mjtSameFrame.mjSAME_FRAME_BODY)
```

---

## 7. 传感器与执行器

### 7.1 传感器

```python
# 评估传感器（在各阶段）
mujoco.mj_sensorPos(model, data)  # 位置相关传感器
mujoco.mj_sensorVel(model, data)  # 速度相关传感器
mujoco.mj_sensorAcc(model, data)  # 加速度/力相关传感器

# 读取传感器数据
sensor_data = data.sensordata
# 按索引访问：data.sensordata[sensor_adr:sensor_adr + sensor_dim]
```

**常用传感器类型 (mjtSensor)：**

| 类型 | 说明 | 维度 |
|---|---|---|
| `mjSENS_JOINTPOS` | 关节位置 | 1 或 njnt |
| `mjSENS_JOINTVEL` | 关节速度 | 1 或 njnt |
| `mjSENS_ACCELEROMETER` | 加速度计 | 3 |
| `mjSENS_GYRO` | 陀螺仪 | 3 |
| `mjSENS_FORCE` | 力传感器 | 3 |
| `mjSENS_TORQUE` | 力矩传感器 | 3 |
| `mjSENS_TOUCH` | 接触传感器 | 1 |
| `mjSENS_RANGEFINDER` | 测距仪 | 1 |
| `mjSENS_CAMPROJECTION` | 相机投影 | 可配 |

### 7.2 执行器

```python
# 设置控制信号（在 mj_step 之前）
data.ctrl[:] = control_array

# 执行器状态
actuator_force = data.actuator_force   # 执行器力
actuator_length = data.actuator_length  # 执行器长度
actuator_velocity = data.actuator_velocity  # 执行器速度

# 外力施加
data.xfrc_applied[body_id] = [fx, fy, fz, tx, ty, tz]
data.qfrc_applied[dof_addr:dof_addr+nv] = generalized_forces
```

---

## 8. 渲染与可视化

### 8.1 Renderer — 离屏渲染

```python
import mujoco

# 创建渲染器
renderer = mujoco.Renderer(model, height=480, width=640)

# 更新场景
renderer.update_scene(data, camera="my_camera")

# 渲染为像素数组
pixels = renderer.render()  # shape: (480, 640, 3), dtype=uint8

# 深度渲染
renderer.enable_depth_rendering()
depth_pixels = renderer.render()  # shape: (480, 640), dtype=float32

# 分割渲染
renderer.enable_segmentation_rendering()
seg_pixels = renderer.render()  # 每个像素存储 geom_id + 1

# 释放资源
renderer.close()

# 或使用上下文管理器
with mujoco.Renderer(model, 480, 640) as renderer:
    renderer.update_scene(data)
    pixels = renderer.render()
```

### 8.2 Interactive Viewer

```python
from mujoco import viewer

# 模式1：托管模式（阻塞主线程，Simulate 风格）
viewer.launch(model)
viewer.launch(model, data)

# 模式2：被动模式（不阻塞，用户控制仿真循环）
with viewer.launch_passive(model, data) as v:
    while data.time < duration:
        mujoco.mj_step(model, data)
        v.sync()  # 同步 GUI

# 被动模式的高级用法
with viewer.launch_passive(model, data) as v:
    # 访问相机/选项/扰动
    v.cam.azimuth = 45
    v.cam.elevation = -30
    v.cam.distance = 3.0

    # 获取 viewer 锁
    with v.lock():
        data.ctrl[:] = new_control
        mujoco.mj_step(model, data)

    # 仅同步状态
    v.sync(state_only=True)
```

**Handle 属性：**

| 属性/方法 | 说明 |
|---|---|
| `handle.cam` | MjvCamera 相机参数 |
| `handle.opt` | MjvOption 可视化选项 |
| `handle.pert` | MjvPerturb 鼠标扰动参数 |
| `handle.lock()` | 获取互斥锁（上下文管理器） |
| `handle.sync()` | 同步 model/data 到 GUI |
| `handle.is_running()` | 检查窗口是否仍在运行 |

### 8.3 GL Context（原生 OpenGL）

```python
from mujoco import glfw

# 创建 OpenGL 上下文
ctx = glfw.GLContext(model, width=640, height=480)

# ... OpenGL 操作 ...

ctx.close()
```

### 8.4 可视化枚举 (MjvOption / MjvCamera)

**MjvCamera 属性：**

| 属性 | 说明 |
|---|---|
| `azimuth` | 方位角（度） |
| `elevation` | 仰角（度） |
| `distance` | 距离 |
| `lookat` | 注视点 (3,) |

**渲染标志 (mjtRndFlag)：**

| 标志 | 说明 |
|---|---|
| `mjRND_SHADOW` | 阴影 |
| `mjRND_WIREFRAME` | 线框模式 |
| `mjRND_REFLECTION` | 反射 |
| `mjRND_TRANSPARENT` | 透明 |

### 8.5 mjr_* 低级渲染函数

```python
mujoco.mjr_render(rect, scene, context)       # 渲染场景
mujoco.mjr_readPixels(rgb, depth, viewport, context)  # 读取像素
mujoco.mjr_drawPixels(pixels, viewport, ...)  # 绘制像素
mujoco.mjr_overlay(font, gridpos, viewport, text, ...)  # 叠加文字
mujoco.mjr_figure(rect, figure, context)      # 渲染图表
mujoco.mjr_rectangle(rect, ...)               # 矩形
mujoco.mjr_label(rect, font, text, ...)       # 标签
mujoco.mjr_uploadMesh(model, context)         # 上传网格
mujoco.mjr_uploadTexture(model, context)      # 上传纹理
mujoco.mjr_uploadHField(model, context)       # 上传高度场
```

---

## 9. 工具函数

### 9.1 mju_* 数学工具函数

```python
# 四元数
mujoco.mju_axisAngle2Quat(quat, axis, angle)
mujoco.mju_mat2Quat(quat, mat)
mujoco.mju_quat2Mat(mat, quat)
mujoco.mju_mulQuat(res, qa, qb)
mujoco.mju_negQuat(res, q)
mujoco.mju_normalize4(res, q)
mujoco.mju_quatIntegrate(res, q, vel, dt)
mujoco.mju_subQuat(res, qa, qb)
mujoco.mju_quat2Vel(res, q, dt)
mujoco.mju_quatZ2Vec(vec, q)

# 向量运算
mujoco.mju_add3(res, a, b)
mujoco.mju_sub3(res, a, b)
mujoco.mju_cross(res, a, b)
mujoco.mju_dot3(a, b)
mujoco.mju_norm3(v)
mujoco.mju_normalize3(res, v)
mujoco.mju_dist3(a, b)
mujoco.mju_zero3(v)
mujoco.mju_scl3(res, v, s)

# 矩阵运算
mujoco.mju_mulMatVec(res, mat, vec)       # res = M * v
mujoco.mju_mulMatTVec(res, mat, vec)       # res = M^T * v
mujoco.mju_mulMatVec3(res, mat, vec3)      # 3D
mujoco.mju_mulMatMat(res, A, B)            # res = A * B
mujoco.mju_transpose(res, mat)
mujoco.mju_eye(mat, n)

# 欧拉角
mujoco.mju_euler2Quat(quat, euler)

# 杂项
mujoco.mju_clip(x, lo, hi)
mujoco.mju_standardNormal()       # 标准正态分布采样
mujoco.mju_sigmoid(x)
mujoco.mju_isBad(x)               # 检查 NaN/Inf
mujoco.mju_isZero(x, eps=1e-15)
```

### 9.2 模型打印

```python
# 打印到文件
mujoco.mj_printModel(model, "model.txt")
mujoco.mj_printData(model, data, "data.txt")

# 格式化打印
mujoco.mj_printFormattedModel(model, "model.txt", "%.6f")
mujoco.mj_printFormattedData(model, data, "data.txt", "%.6f")
```

### 9.3 版本信息

```python
print(mujoco.__version__)         # "3.8.1"
print(mujoco.mj_version())        # 381 (整数编码)
print(mujoco.mj_versionString())  # "3.8.1"
```

### 9.4 插件和回调

```python
# 加载插件
mujoco.mj_loadPluginLibrary("/path/to/plugin.so")
mujoco.mj_loadAllPluginLibraries("/path/to/plugins/dir")

# 回调函数（设置前重置）
mujoco.mj_resetCallbacks()

# 设置回调
mujoco.set_mjcb_control(my_control_callback)
mujoco.set_mjcb_passive(my_passive_callback)
mujoco.set_mjcb_sensor(my_sensor_callback)
mujoco.set_mjcb_act_dyn(my_actuator_callback)
```

---

## 10. 枚举类型

### mjtObj — 对象类型

| 枚举值 | 说明 |
|---|---|
| `mjOBJ_BODY` | 刚体 |
| `mjOBJ_JOINT` | 关节 |
| `mjOBJ_DOF` | 自由度 |
| `mjOBJ_GEOM` | 几何体 |
| `mjOBJ_SITE` | 站点 |
| `mjOBJ_CAMERA` | 相机 |
| `mjOBJ_LIGHT` | 光源 |
| `mjOBJ_MESH` | 网格 |
| `mjOBJ_HFIELD` | 高度场 |
| `mjOBJ_SENSOR` | 传感器 |
| `mjOBJ_ACTUATOR` | 执行器 |
| `mjOBJ_TENDON` | 肌腱 |
| `mjOBJ_SKIN` | 蒙皮 |
| `mjOBJ_TEXTURE` | 纹理 |
| `mjOBJ_MATERIAL` | 材质 |
| `mjOBJ_EQUALITY` | 等式约束 |
| `mjOBJ_PAIR` | 接触对 |
| `mjOBJ_EXCLUDE` | 接触排除 |
| `mjOBJ_KEY` | 关键帧 |

### mjtJoint — 关节类型

| 枚举值 | 说明 |
|---|---|
| `mjJNT_FREE` | 自由关节 |
| `mjJNT_BALL` | 球关节 |
| `mjJNT_SLIDE` | 滑动关节 |
| `mjJNT_HINGE` | 铰链关节 |

### mjtGeom — 几何体类型

| 枚举值 | 说明 |
|---|---|
| `mjGEOM_PLANE` | 平面 |
| `mjGEOM_HFIELD` | 高度场 |
| `mjGEOM_SPHERE` | 球体 |
| `mjGEOM_CAPSULE` | 胶囊体 |
| `mjGEOM_ELLIPSOID` | 椭球体 |
| `mjGEOM_CYLINDER` | 圆柱体 |
| `mjGEOM_BOX` | 盒子 |
| `mjGEOM_MESH` | 网格 |
| `mjGEOM_SDF` | SDF |
| `mjGEOM_SKIN` | 蒙皮 |
| `mjGEOM_FLEX` | 柔性体 |

### mjtIntegrator — 积分器类型

| 枚举值 | 说明 |
|---|---|
| `mjINT_EULER` | 半隐式 Euler |
| `mjINT_RK4` | 4阶 Runge-Kutta |
| `mjINT_IMPLICIT` | 隐式 |

### mjtSolver — 求解器类型

| 枚举值 | 说明 |
|---|---|
| `mjSOL_PGS` | Projected Gauss-Seidel |
| `mjSOL_CG` | Conjugate Gradient |
| `mjSOL_NEWTON` | Newton |

### mjtStage — 计算阶段

| 枚举值 | 说明 |
|---|---|
| `mjSTAGE_NONE` | 无 |
| `mjSTAGE_POS` | 位置相关 |
| `mjSTAGE_VEL` | 速度相关 |
| `mjSTAGE_ACC` | 加速度相关 |

### mjtDisableBit / mjtEnableBit

控制仿真特性的标志位，通过 `model.opt.disableflags` 和 `model.opt.enableflags` 设置。

| 标志 | 说明 |
|---|---|
| `mjDSBL_CONSTRAINT` | 禁用约束 |
| `mjDSBL_EQUALITY` | 禁用等式约束 |
| `mjDSBL_ACTUATION` | 禁用执行器 |
| `mjDSBL_PASSIVE` | 禁用被动力 |
| `mjDSBL_GRAVITY` | 禁用重力 |
| `mjDSBL_CLAMPCTRL` | 禁用控制量钳制 |
| `mjDSBL_WARMSTART` | 禁用热启动 |
| `mjENBL_MULTICCD` | 启用多步CCD |

---

## 11. 完整示例

### 11.1 无渲染仿真（强化学习风格）

```python
import mujoco
import numpy as np

def make_env(xml_path):
    """创建仿真环境"""
    model = mujoco.MjModel.from_xml_path(xml_path)
    data = mujoco.MjData(model)
    return model, data

def reset(model, data):
    """重置环境"""
    mujoco.mj_resetData(model, data)
    return get_obs(data)

def step(model, data, action):
    """执行一步"""
    data.ctrl[:] = action
    mujoco.mj_step(model, data)
    obs = get_obs(data)
    reward = compute_reward(data)
    done = is_done(data)
    return obs, reward, done

def get_obs(data):
    """获取观测"""
    return np.concatenate([
        data.qpos.copy(),
        data.qvel.copy(),
    ])

def get_joint_qpos(model, data, joint_name):
    """获取特定关节位置"""
    joint_id = mujoco.mj_name2id(model, mujoco.mjtObj.mjOBJ_JOINT, joint_name)
    addr = model.jnt_qposadr[joint_id]
    return data.qpos[addr]

def get_body_pos(model, data, body_name):
    """获取刚体全局位置"""
    body_id = mujoco.mj_name2id(model, mujoco.mjtObj.mjOBJ_BODY, body_name)
    return data.xpos[body_id].copy()

def get_foot_contacts(model, data, geom_names):
    """获取足端接触状态"""
    contacts = np.zeros(len(geom_names))
    for i in range(data.ncon):
        contact = data.contact[i]
        for j, name in enumerate(geom_names):
            geom_id = mujoco.mj_name2id(model, mujoco.mjtObj.mjOBJ_GEOM, name)
            if contact.geom1 == geom_id or contact.geom2 == geom_id:
                contacts[j] = 1.0
    return contacts
```

### 11.2 带渲染的仿真

```python
import mujoco
import mujoco.viewer as viewer
import numpy as np

model = mujoco.MjModel.from_xml_path("robot.xml")
data = mujoco.MjData(model)

# 不阻塞的被动模式
with viewer.launch_passive(model, data) as v:
    # 设置相机
    v.cam.azimuth = 45
    v.cam.elevation = -30
    v.cam.distance = 3.0

    while v.is_running():
        # 计算并施加控制
        data.ctrl[:] = controller(data)

        # 推进仿真
        mujoco.mj_step(model, data)

        # 同步渲染
        v.sync()

        # 控制帧率
        time.sleep(0.002)
```

### 11.3 离屏渲染（录制视频）

```python
import mujoco
import numpy as np
import cv2

model = mujoco.MjModel.from_xml_path("robot.xml")
data = mujoco.MjData(model)

renderer = mujoco.Renderer(model, height=480, width=640)
frames = []

for step in range(1000):
    data.ctrl[:] = controller(data)
    mujoco.mj_step(model, data)

    if step % 4 == 0:  # 每4步渲染一帧
        renderer.update_scene(data, camera="track")
        pixels = renderer.render()
        frames.append(pixels)

# 保存为视频
fourcc = cv2.VideoWriter_fourcc(*'mp4v')
out = cv2.VideoWriter('output.mp4', fourcc, 60, (640, 480))
for frame in frames:
    out.write(cv2.cvtColor(frame, cv2.COLOR_RGB2BGR))
out.release()
renderer.close()
```

### 11.4 有限差分雅可比（用于RL梯度计算）

```python
import numpy as np

def finite_diff_jacobian(model, data, eps=1e-6):
    """计算逆动力学的有限差分雅可比"""
    nv = model.nv
    nsensordata = len(data.sensordata)

    # DfDq: (nv x nv) — qfrc_inverse 对 qpos 的梯度
    DfDq = np.zeros((nv, nv))
    # DsDq: (nv x nsensordata) — sensordata 对 qpos 的梯度
    DsDq = np.zeros((nv, nsensordata))

    mujoco.mjd_inverseFD(model, data, eps, flg_actuation=1,
                         DfDq=DfDq, DsDq=DsDq,
                         DfDv=None, DfDa=None,
                         DsDv=None, DsDa=None,
                         DmDq=None)
    return DfDq, DsDq


def finite_diff_transition(model, data, eps=1e-6):
    """计算状态转移的有限差分雅可比"""
    nv = model.nv
    na = model.na
    nsensordata = len(data.sensordata)

    # A: (2*nv+na x 2*nv+na), B: (2*nv+na x nu)
    # C: (nsensordata x 2*nv+na), D: (nsensordata x nu)
    dim_state = 2 * nv + na
    A = np.zeros((dim_state, dim_state))
    B = np.zeros((dim_state, model.nu))
    C = np.zeros((nsensordata, dim_state))
    D = np.zeros((nsensordata, model.nu))

    mujoco.mjd_transitionFD(model, data, eps, flg_centered=1,
                            A=A, B=B, C=C, D=D)
    return A, B, C, D
```

---

## 附录：与 Isaac Lab 的集成

在 Isaac Lab 的 RL 训练流程中，MuJoCo 的典型使用模式：

```python
# Isaac Lab 内部会这样调用 MuJoCo：
mujoco.mj_step1(model, data)        # 准备
data.ctrl[:] = actions               # 施加控制
mujoco.mj_step2(model, data)        # 完成步进

# 读取观测数据
obs = np.concatenate([
    data.qpos[:],                     # 关节位置
    data.qvel[:],                     # 关节速度
    data.sensordata[:],               # 传感器数据
])
```

---


*文档生成于 2026-05-30，基于 mujoco 3.8.1 Python 包自动提取。*
