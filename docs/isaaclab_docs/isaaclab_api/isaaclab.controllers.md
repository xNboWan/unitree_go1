# isaaclab.controllers


# isaaclab.controllers


Sub-package for different controllers and motion-generators.


Controllers or motion generators are responsible for closed-loop tracking of a given command. The
controller can be a simple PID controller or a more complex controller such as impedance control
or inverse kinematics control. The controller is responsible for generating the desired joint-level
commands to be sent to the robot.


Classes


| DifferentialIKControllerDifferentialIKController | Differential inverse kinematics (IK) controller. |

|---|---|

| DifferentialIKControllerCfgDifferentialIKControllerCfg | Configuration for differential inverse kinematics controller. |

| OperationalSpaceControllerOperationalSpaceController | Operational-space controller. |

| OperationalSpaceControllerCfgOperationalSpaceControllerCfg | Configuration for operational-space controller. |

| pink_ik.PinkIKControllerpink_ik.PinkIKController | Integration of Pink IK controller with Isaac Lab. |

| pink_ik.PinkIKControllerCfgpink_ik.PinkIKControllerCfg | Configuration settings for the Pink IK Controller. |

| pink_ik.NullSpacePostureTaskpink_ik.NullSpacePostureTask | Pink-based task that adds a posture objective that is in the null space projection of other tasks. |


## Differential Inverse Kinematics


```python
classclassclass isaaclab.controllers.isaaclab.controllers.isaaclab.controllers.DifferentialIKControllerDifferentialIKControllerDifferentialIKController[source][source][source]
```

Bases: objectobject


Differential inverse kinematics (IK) controller.


This controller is based on the concept of differential inverse kinematics [1, 2] which is a method for computing the change in joint positions that yields the desired change in pose.


$$
\[\begin{split}\Delta \mathbf{q} &= \mathbf{J}^{\dagger} \Delta \mathbf{x} \\
\mathbf{q}_{\text{desired}} &= \mathbf{q}_{\text{current}} + \Delta \mathbf{q}\end{split}\]
$$

where \(\mathbf{J}^{\dagger}\) is the pseudo-inverse of the Jacobian matrix \(\mathbf{J}\), \(\Delta \mathbf{x}\) is the desired change in pose, and \(\mathbf{q}_{\text{current}}\) is the current joint positions.


To deal with singularity in Jacobian, the following methods are supported for computing inverse of the Jacobian:


- “pinv”: Moore-Penrose pseudo-inverse

- “svd”: Adaptive singular-value decomposition (SVD)

- “trans”: Transpose of matrix

- “dls”: Damped version of Moore-Penrose pseudo-inverse (also called Levenberg-Marquardt)


> **Caution** The controller does not assume anything about the frames of the current and desired end-effector pose, or the joint-space velocities. It is up to the user to ensure that these quantities are given in the correct format.


Reference:


1. [Robot Dynamics Lecture Notes](https://ethz.ch/content/dam/ethz/special-interest/mavt/robotics-n-intelligent-systems/rsl-dam/documents/RobotDynamics2017/RD_HS2017script.pdf) by Marco Hutter (ETH Zurich)

2. [Introduction to Inverse Kinematics](https://www.cs.cmu.edu/~15464-s13/lectures/lecture6/iksurvey.pdf) by Samuel R. Buss (University of California, San Diego)


Methods:


__init____init__(cfg, num_envs, device) Initialize the controller. resetreset([env_ids]) Reset the internals. set_commandset_command(command[, ee_pos, ee_quat]) Set target end-effector pose command. computecompute(ee_pos, ee_quat, jacobian, joint_pos) Computes the target joint positions that will yield the desired end effector pose.


Attributes:


action_dimaction_dim Dimension of the controller's input command.


```python
__init____init____init__((cfgcfgcfg::: DifferentialIKControllerCfgDifferentialIKControllerCfgDifferentialIKControllerCfg, num_envsnum_envsnum_envs::: intintint, devicedevicedevice::: strstrstr))[source][source][source]
```

Initialize the controller.


**Parameters:**
 — cfg – The configuration for the controller. num_envs – The number of environments. device – The device to use for computations.


```python
propertypropertyproperty action_dimaction_dimaction_dim::: intint
```

Dimension of the controller’s input command.


```python
resetresetreset((env_idsenv_idsenv_ids::: torch.Tensortorch.Tensortorch.Tensor === NoneNoneNone))[source][source][source]
```

Reset the internals.


**Parameters:**
 — env_ids – The environment indices to reset. If None, then all environments are reset.


```python
set_commandset_commandset_command((commandcommandcommand::: torch.Tensortorch.Tensortorch.Tensor, ee_posee_posee_pos::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone, ee_quatee_quatee_quat::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set target end-effector pose command.


Based on the configured command type and relative mode, the method computes the desired end-effector pose. It is up to the user to ensure that the command is given in the correct frame. The method only applies the relative mode if the command type is position_rel or pose_rel.


**Parameters:**
 — command – The input command in shape (N, 3) or (N, 6) or (N, 7). ee_pos – The current end-effector position in shape (N, 3). This is only needed if the command type is position_rel or pose_rel. ee_quat – The current end-effector orientation (w, x, y, z) in shape (N, 4). This is only needed if the command type is position_* or pose_rel.


**Raises:**
 — ValueErrorValueError – If the command type is position_* and ee_quat is None. ValueErrorValueError – If the command type is position_rel and ee_pos is None. ValueErrorValueError – If the command type is pose_rel and either ee_pos or ee_quat is None.


```python
computecomputecompute((ee_posee_posee_pos::: torch.Tensortorch.Tensortorch.Tensor, ee_quatee_quatee_quat::: torch.Tensortorch.Tensortorch.Tensor, jacobianjacobianjacobian::: torch.Tensortorch.Tensortorch.Tensor, joint_posjoint_posjoint_pos::: torch.Tensortorch.Tensortorch.Tensor)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Computes the target joint positions that will yield the desired end effector pose.


**Parameters:**
 — ee_pos – The current end-effector position in shape (N, 3). ee_quat – The current end-effector orientation in shape (N, 4). jacobian – The geometric jacobian matrix in shape (N, 6, num_joints). joint_pos – The current joint positions in shape (N, num_joints).


**Returns:**
 — The target joint positions commands in shape (N, num_joints).


```python
classclassclass isaaclab.controllers.isaaclab.controllers.isaaclab.controllers.DifferentialIKControllerCfgDifferentialIKControllerCfgDifferentialIKControllerCfg[source][source][source]
```

Bases: objectobject


Configuration for differential inverse kinematics controller.


Attributes:


command_typecommand_type Type of task-space command to control the articulation's body. use_relative_modeuse_relative_mode Whether to use relative mode for the controller. ik_methodik_method Method for computing inverse of Jacobian. ik_paramsik_params Parameters for the inverse-kinematics method.


```python
command_typecommand_typecommand_type::: LiteralLiteral[[['position''position''position',,, 'pose''pose''pose']]]
```

Type of task-space command to control the articulation’s body.


If “position”, then the controller only controls the position of the articulation’s body. Otherwise, the controller controls the pose of the articulation’s body.


```python
use_relative_modeuse_relative_modeuse_relative_mode::: boolbool
```

Whether to use relative mode for the controller. Defaults to False.


If True, then the controller treats the input command as a delta change in the position/pose. Otherwise, the controller treats the input command as the absolute position/pose.


```python
ik_methodik_methodik_method::: LiteralLiteral[[['pinv''pinv''pinv',,, 'svd''svd''svd',,, 'trans''trans''trans',,, 'dls''dls''dls']]]
```

Method for computing inverse of Jacobian.


```python
ik_paramsik_paramsik_params::: dictdict[[[strstr,,, floatfloat]]] ||| NoneNone
```

Parameters for the inverse-kinematics method. Defaults to None, in which case the default parameters for the method are used.


- Moore-Penrose pseudo-inverse (“pinv”):

- Adaptive Singular Value Decomposition (“svd”):

- Jacobian transpose (“trans”):

- Damped Moore-Penrose pseudo-inverse (“dls”):


## Operational Space controllers


```python
classclassclass isaaclab.controllers.isaaclab.controllers.isaaclab.controllers.OperationalSpaceControllerOperationalSpaceControllerOperationalSpaceController[source][source][source]
```

Bases: objectobject


Operational-space controller.


Reference:


1. [A unified approach for motion and force control of robot manipulators: The operational space formulation](http://dx.doi.org/10.1109/JRA.1987.1087068) by Oussama Khatib (Stanford University)

2. [Robot Dynamics Lecture Notes](https://ethz.ch/content/dam/ethz/special-interest/mavt/robotics-n-intelligent-systems/rsl-dam/documents/RobotDynamics2017/RD_HS2017script.pdf) by Marco Hutter (ETH Zurich)


Methods:


__init____init__(cfg, num_envs, device) Initialize operational-space controller. resetreset() Reset the internals. set_commandset_command(command[, current_ee_pose_b, ...]) Set the task-space targets and impedance parameters. computecompute(jacobian_b[, current_ee_pose_b, ...]) Performs inference with the controller.


Attributes:


action_dimaction_dim Dimension of the action space of controller.


```python
__init____init____init__((cfgcfgcfg::: OperationalSpaceControllerCfgOperationalSpaceControllerCfgOperationalSpaceControllerCfg, num_envsnum_envsnum_envs::: intintint, devicedevicedevice::: strstrstr))[source][source][source]
```

Initialize operational-space controller.


**Parameters:**
 — cfg – The configuration for operational-space controller. num_envs – The number of environments. device – The device to use for computations.


**Raises:**
 — ValueErrorValueError – When invalid control command is provided.


```python
propertypropertyproperty action_dimaction_dimaction_dim::: intint
```

Dimension of the action space of controller.


```python
resetresetreset(())[source][source][source]
```

Reset the internals.


```python
set_commandset_commandset_command((commandcommandcommand::: torch.Tensortorch.Tensortorch.Tensor, current_ee_pose_bcurrent_ee_pose_bcurrent_ee_pose_b::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone, current_task_frame_pose_bcurrent_task_frame_pose_bcurrent_task_frame_pose_b::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set the task-space targets and impedance parameters.


**Parameters:**
 — command (torch.Tensortorch.Tensor) – A concatenated tensor of shape (num_envs, action_dim) containing task-space targets (i.e., pose/wrench) and impedance parameters. current_ee_pose_b (torch.Tensortorch.Tensor, optional) – Current end-effector pose, in root frame, of shape (num_envs, 7), containing position and quaternion (w, x, y, z). Required for relative commands. Defaults to None. current_task_frame_pose_b – Current pose of the task frame, in root frame, in which the targets and the (motion/wrench) control axes are defined. It is a tensor of shape (num_envs, 7), containing position and the quaternion (w, x, y, z). Defaults to None.


```python
Format:
```

Task-space targets, ordered according to ‘command_types’:


Absolute pose: shape (num_envs, 7), containing position and quaternion (w, x, y, z). Relative pose: shape (num_envs, 6), containing delta position and rotation in axis-angle form. Absolute wrench: shape (num_envs, 6), containing force and torque.


Impedance parameters: stiffness for variable_kp, or stiffness, followed by damping ratio for variable:


Stiffness: shape (num_envs, 6) Damping ratio: shape (num_envs, 6)


**Raises:**
 — ValueErrorValueError – When the command dimensions are invalid. ValueErrorValueError – When an invalid impedance mode is provided. ValueErrorValueError – When the current end-effector pose is not provided for the pose_rel command. ValueErrorValueError – When an invalid control command is provided.


```python
computecomputecompute((jacobian_bjacobian_bjacobian_b::: torch.Tensortorch.Tensortorch.Tensor, current_ee_pose_bcurrent_ee_pose_bcurrent_ee_pose_b::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone, current_ee_vel_bcurrent_ee_vel_bcurrent_ee_vel_b::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone, current_ee_force_bcurrent_ee_force_bcurrent_ee_force_b::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone, mass_matrixmass_matrixmass_matrix::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone, gravitygravitygravity::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone, current_joint_poscurrent_joint_poscurrent_joint_pos::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone, current_joint_velcurrent_joint_velcurrent_joint_vel::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone, nullspace_joint_pos_targetnullspace_joint_pos_targetnullspace_joint_pos_target::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Performs inference with the controller.


**Parameters:**
 — jacobian_b – The Jacobian matrix of the end-effector in root frame. It is a tensor of shape (num_envs, 6, num_DoF). current_ee_pose_b – The current end-effector pose in root frame. It is a tensor of shape (num_envs, 7), which contains the position and quaternion (w, x, y, z). Defaults to None. current_ee_vel_b – The current end-effector velocity in root frame. It is a tensor of shape (num_envs, 6), which contains the linear and angular velocities. Defaults to None. current_ee_force_b – The current external force on the end-effector in root frame. It is a tensor of shape (num_envs, 3), which contains the linear force. Defaults to None. mass_matrix – The joint-space mass/inertia matrix. It is a tensor of shape (num_envs, num_DoF, num_DoF). Defaults to None. gravity – The joint-space gravity vector. It is a tensor of shape (num_envs, num_DoF). Defaults to None. current_joint_pos – The current joint positions. It is a tensor of shape (num_envs, num_DoF). Defaults to None. current_joint_vel – The current joint velocities. It is a tensor of shape (num_envs, num_DoF). Defaults to None. nullspace_joint_pos_target – The target joint positions the null space controller is trying to enforce, when possible. It is a tensor of shape (num_envs, num_DoF).


**Raises:**
 — ValueErrorValueError – When motion-control is enabled but the current end-effector pose or velocity is not provided. ValueErrorValueError – When inertial dynamics decoupling is enabled but the mass matrix is not provided. ValueErrorValueError – When the current end-effector pose is not provided for the pose_rel command. ValueErrorValueError – When closed-loop force control is enabled but the current end-effector force is not provided. ValueErrorValueError – When gravity compensation is enabled but the gravity vector is not provided. ValueErrorValueError – When null-space control is enabled but the system is not redundant. ValueErrorValueError – When dynamically consistent pseudo-inverse is enabled but the mass matrix inverse is not provided. ValueErrorValueError – When null-space control is enabled but the current joint positions and velocities are not provided. ValueErrorValueError – When target joint positions are provided for null-space control but their dimensions do not match the current joint positions. ValueErrorValueError – When an invalid null-space control method is provided.


**Returns:**
 — The joint efforts computed by the controller. It is a tensor of shape (num_envs, num_DoF).


**Return type:**
 — Tensor


```python
classclassclass isaaclab.controllers.isaaclab.controllers.isaaclab.controllers.OperationalSpaceControllerCfgOperationalSpaceControllerCfgOperationalSpaceControllerCfg[source][source][source]
```

Bases: objectobject


Configuration for operational-space controller.


Attributes:


target_typestarget_types Type of task-space targets. motion_control_axes_taskmotion_control_axes_task Motion direction to control in task reference frame. contact_wrench_control_axes_taskcontact_wrench_control_axes_task Contact wrench direction to control in task reference frame. inertial_dynamics_decouplinginertial_dynamics_decoupling Whether to perform inertial dynamics decoupling for motion control (inverse dynamics). partial_inertial_dynamics_decouplingpartial_inertial_dynamics_decoupling Whether to ignore the inertial coupling between the translational & rotational motions. gravity_compensationgravity_compensation Whether to perform gravity compensation. impedance_modeimpedance_mode "fixed", "variable", "variable_kp". motion_stiffness_taskmotion_stiffness_task The positional gain for determining operational space command forces based on task-space pose error. motion_damping_ratio_taskmotion_damping_ratio_task The damping ratio is used in-conjunction with positional gain to compute operational space command forces based on task-space velocity error. motion_stiffness_limits_taskmotion_stiffness_limits_task Minimum and maximum values for positional gains. motion_damping_ratio_limits_taskmotion_damping_ratio_limits_task Minimum and maximum values for damping ratios used to compute velocity gains. contact_wrench_stiffness_taskcontact_wrench_stiffness_task The proportional gain for determining operational space command forces for closed-loop contact force control. nullspace_controlnullspace_control "none", "position". nullspace_stiffnessnullspace_stiffness The stiffness for null space control. nullspace_damping_rationullspace_damping_ratio The damping ratio for null space control.


```python
target_typestarget_typestarget_types::: SequenceSequence[[[strstr]]]
```

Type of task-space targets.


```python
It has two sub-strings joined by underscore:
```


- type of task-space target: `"pose"`, `"wrench"`

- reference for the task-space targets: `"abs"` (absolute), `"rel"` (relative, only for pose)


```python
motion_control_axes_taskmotion_control_axes_taskmotion_control_axes_task::: SequenceSequence[[[intint]]]
```

Motion direction to control in task reference frame. Mark as 0/1 for each axis.


```python
contact_wrench_control_axes_taskcontact_wrench_control_axes_taskcontact_wrench_control_axes_task::: SequenceSequence[[[intint]]]
```

Contact wrench direction to control in task reference frame. Mark as 0/1 for each axis.


```python
inertial_dynamics_decouplinginertial_dynamics_decouplinginertial_dynamics_decoupling::: boolbool
```

Whether to perform inertial dynamics decoupling for motion control (inverse dynamics).


```python
partial_inertial_dynamics_decouplingpartial_inertial_dynamics_decouplingpartial_inertial_dynamics_decoupling::: boolbool
```

Whether to ignore the inertial coupling between the translational & rotational motions.


```python
gravity_compensationgravity_compensationgravity_compensation::: boolbool
```

Whether to perform gravity compensation.


```python
impedance_modeimpedance_modeimpedance_mode::: strstr
```

"fixed", "variable", "variable_kp".


**Type:**
 — Type of gains for motion control


```python
motion_stiffness_taskmotion_stiffness_taskmotion_stiffness_task::: floatfloat ||| SequenceSequence[[[floatfloat]]]
```

The positional gain for determining operational space command forces based on task-space pose error.


```python
motion_damping_ratio_taskmotion_damping_ratio_taskmotion_damping_ratio_task::: floatfloat ||| SequenceSequence[[[floatfloat]]]
```

The damping ratio is used in-conjunction with positional gain to compute operational space command forces based on task-space velocity error.


```python
The following math operation is performed for computing velocity gains:
```

\(d_gains = 2 * sqrt(p_gains) * damping_ratio\).


```python
motion_stiffness_limits_taskmotion_stiffness_limits_taskmotion_stiffness_limits_task::: tupletuple[[[floatfloat,,, floatfloat]]]
```

Minimum and maximum values for positional gains.


Note: Used only when impedance_modeimpedance_mode is "variable" or "variable_kp".


```python
motion_damping_ratio_limits_taskmotion_damping_ratio_limits_taskmotion_damping_ratio_limits_task::: tupletuple[[[floatfloat,,, floatfloat]]]
```

Minimum and maximum values for damping ratios used to compute velocity gains.


Note: Used only when impedance_modeimpedance_mode is "variable".


```python
contact_wrench_stiffness_taskcontact_wrench_stiffness_taskcontact_wrench_stiffness_task::: floatfloat ||| SequenceSequence[[[floatfloat]]] ||| NoneNone
```

The proportional gain for determining operational space command forces for closed-loop contact force control.


If None, then open-loop control of desired contact wrench is performed.


Note: since only the linear forces could be measured at the moment, only the first three elements are used for the feedback loop.


```python
nullspace_controlnullspace_controlnullspace_control::: strstr
```

"none", "position".


Note: "position" is used to drive the redundant manipulator to zero configuration by default. If target_joint_pos is provided in the compute() method, it will be driven to this configuration.


**Type:**
 — The null space control method for redundant manipulators


```python
nullspace_stiffnessnullspace_stiffnessnullspace_stiffness::: floatfloat
```

The stiffness for null space control.


```python
nullspace_damping_rationullspace_damping_rationullspace_damping_ratio::: floatfloat
```

The damping ratio for null space control.


## Pink IK Controller


Pink IK controller package for IsaacLab.


This package provides integration between Pink inverse kinematics solver and IsaacLab.


```python
classclassclass isaaclab.controllers.pink_ik.isaaclab.controllers.pink_ik.isaaclab.controllers.pink_ik.PinkIKControllerPinkIKControllerPinkIKController[source][source][source]
```

Bases: objectobject


Integration of Pink IK controller with Isaac Lab.


The Pink IK controller solves differential inverse kinematics through weighted tasks. Each task is defined by a residual function e(q) that is driven to zero (e.g., e(q) = p_target - p_ee(q) for end-effector positioning). The controller computes joint velocities v satisfying J_e(q)v = -αe(q), where J_e(q) is the task Jacobian. Multiple tasks are resolved through weighted optimization, formulating a quadratic program that minimizes weighted task errors while respecting joint velocity limits.


It supports user defined tasks, and we have provided a NullSpacePostureTask for maintaining desired joint configurations.


```python
Reference:
```

Pink IK Solver: stephane-caron/pinkstephane-caron/pink


Methods:


__init____init__(cfg, robot_cfg, device, ...) Initialize the Pink IK Controller. update_null_space_joint_targetsupdate_null_space_joint_targets(curr_joint_pos) Update the null space joint targets. computecompute(curr_joint_pos, dt) Compute the target joint positions based on current state and tasks.


```python
__init____init____init__((cfgcfgcfg::: PinkIKControllerCfgPinkIKControllerCfgPinkIKControllerCfg, robot_cfgrobot_cfgrobot_cfg::: ArticulationCfgArticulationCfgArticulationCfg, devicedevicedevice::: strstrstr, controlled_joint_indicescontrolled_joint_indicescontrolled_joint_indices::: list[int]listlist[[[intint]]]))[source][source][source]
```

Initialize the Pink IK Controller.


**Parameters:**
 — cfg – The configuration for the Pink IK controller containing task definitions, solver parameters, and joint configurations. robot_cfg – The robot articulation configuration containing initial joint positions and robot specifications. device – The device to use for computations (e.g., ‘cuda:0’, ‘cpu’). controlled_joint_indices – A list of joint indices in the USD asset controlled by the Pink IK controller.


**Raises:**
 — ValueErrorValueError – When joint_names or all_joint_names are not provided in the configuration.


```python
update_null_space_joint_targetsupdate_null_space_joint_targetsupdate_null_space_joint_targets((curr_joint_poscurr_joint_poscurr_joint_pos::: ndarrayndarrayndarray))[source][source][source]
```

Update the null space joint targets.


This method updates the target joint positions for null space posture tasks based on the current joint configuration. This is useful for maintaining desired joint configurations when the primary task allows redundancy.


**Parameters:**
 — curr_joint_pos – The current joint positions of shape (num_joints,).


```python
computecomputecompute((curr_joint_poscurr_joint_poscurr_joint_pos::: ndarrayndarrayndarray, dtdtdt::: floatfloatfloat)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Compute the target joint positions based on current state and tasks.


Performs inverse kinematics using the Pink solver to compute target joint positions that satisfy the defined tasks. The solver uses quadratic programming to find optimal joint velocities that minimize task errors while respecting constraints.


**Parameters:**
 — curr_joint_pos – The current joint positions of shape (num_joints,). dt – The time step for computing joint position changes in seconds.


**Returns:**
 — The target joint positions as a tensor of shape (num_joints,) on the specified device. If the IK solver fails, returns the current joint positions unchanged to maintain stability.


```python
classclassclass isaaclab.controllers.pink_ik.isaaclab.controllers.pink_ik.isaaclab.controllers.pink_ik.PinkIKControllerCfgPinkIKControllerCfgPinkIKControllerCfg[source][source][source]
```

Bases: objectobject


Configuration settings for the Pink IK Controller.


The Pink IK controller can be found at: stephane-caron/pinkstephane-caron/pink


Attributes:


urdf_pathurdf_path Path to the robot's URDF file. mesh_pathmesh_path Path to the mesh files associated with the robot. num_hand_jointsnum_hand_joints The number of hand joints in the robot. variable_input_tasksvariable_input_tasks A list of tasks for the Pink IK controller. fixed_input_tasksfixed_input_tasks A list of tasks for the Pink IK controller. joint_namesjoint_names A list of joint names in the USD asset controlled by the Pink IK controller. all_joint_namesall_joint_names A list of joint names in the USD asset. articulation_namearticulation_name The name of the articulation USD asset in the scene. base_link_namebase_link_name The name of the base link in the USD asset. show_ik_warningsshow_ik_warnings Show warning if IK solver fails to find a solution. fail_on_joint_limit_violationfail_on_joint_limit_violation Whether to fail on joint limit violation. xr_enabledxr_enabled If True, the Pink IK controller will send information to the XRVisualization.


```python
urdf_pathurdf_pathurdf_path::: strstr ||| NoneNone
```

Path to the robot’s URDF file. This file is used by Pinocchio’s robot_wrapper.BuildFromURDF to load the robot model.


```python
mesh_pathmesh_pathmesh_path::: strstr ||| NoneNone
```

Path to the mesh files associated with the robot. These files are also loaded by Pinocchio’s robot_wrapper.BuildFromURDF.


```python
num_hand_jointsnum_hand_jointsnum_hand_joints::: intint
```

The number of hand joints in the robot.


The action space for the controller contains the pose_dim(7) * num_controlled_frames + num_hand_joints. The last num_hand_joints values of the action are the hand joint angles.


```python
variable_input_tasksvariable_input_tasksvariable_input_tasks::: listlist[[[pink.tasks.FrameTaskpink.tasks.FrameTask]]]
```

A list of tasks for the Pink IK controller.


These tasks are controllable by the environment action.


These tasks can be used to control the pose of a frame or the angles of joints. For more details, visit: stephane-caron/pinkstephane-caron/pink


```python
fixed_input_tasksfixed_input_tasksfixed_input_tasks::: listlist[[[pink.tasks.FrameTaskpink.tasks.FrameTask]]]
```

A list of tasks for the Pink IK controller. These tasks are fixed and not controllable by the env action.


These tasks can be used to fix the pose of a frame or the angles of joints to a desired configuration. For more details, visit: stephane-caron/pinkstephane-caron/pink


```python
joint_namesjoint_namesjoint_names::: listlist[[[strstr]]] ||| NoneNone
```

A list of joint names in the USD asset controlled by the Pink IK controller.


This is required because the joint naming conventions differ between USD and URDF files. This value is currently designed to be automatically populated by the action term in a manager based environment.


```python
all_joint_namesall_joint_namesall_joint_names::: listlist[[[strstr]]] ||| NoneNone
```

A list of joint names in the USD asset.


This is required because the joint naming conventions differ between USD and URDF files. This value is currently designed to be automatically populated by the action term in a manager based environment.


```python
articulation_namearticulation_namearticulation_name::: strstr
```

The name of the articulation USD asset in the scene.


```python
base_link_namebase_link_namebase_link_name::: strstr
```

The name of the base link in the USD asset.


```python
show_ik_warningsshow_ik_warningsshow_ik_warnings::: boolbool
```

Show warning if IK solver fails to find a solution.


```python
fail_on_joint_limit_violationfail_on_joint_limit_violationfail_on_joint_limit_violation::: boolbool
```

Whether to fail on joint limit violation.


If True, the Pink IK solver will fail and raise an error if any joint limit is violated during optimization. The PinkIKController will handle the error by setting the last joint positions.


If False, the solver will ignore joint limit violations and return the closest solution found.


```python
xr_enabledxr_enabledxr_enabled::: boolbool
```

If True, the Pink IK controller will send information to the XRVisualization.


### Available Pink IK Tasks


```python
classclassclass isaaclab.controllers.pink_ik.isaaclab.controllers.pink_ik.isaaclab.controllers.pink_ik.NullSpacePostureTaskNullSpacePostureTaskNullSpacePostureTask[source][source][source]
```

Pink-based task that adds a posture objective that is in the null space projection of other tasks.


This task implements posture control in the null space of higher priority tasks (typically end-effector pose tasks) within the Pink inverse kinematics framework.


Mathematical Formulation:


For details on Pink Inverse Kinematics optimization formulation visit: stephane-caron/pinkstephane-caron/pink


Null Space Posture Task Implementation:


This task consists of two components:


1. **Error Function**: The posture error is computed as:


$$
\[\mathbf{e}(\mathbf{q}) = \mathbf{M} \cdot (\mathbf{q}^* - \mathbf{q})\]
$$


```python
where:
```


- \(\mathbf{q}^*\) is the target joint configuration

- \(\mathbf{q}\) is the current joint configuration

- \(\mathbf{M}\) is a joint selection mask matrix


1. **Jacobian Matrix**: The task Jacobian is the null space projector:


$$
\[\mathbf{J}_{\text{posture}}(\mathbf{q}) = \mathbf{N}(\mathbf{q}) =
    \mathbf{I} -\mathbf{J}_{\text{primary}}^+ \mathbf{J}_{\text{primary}}\]
$$


```python
where:
```


- \(\mathbf{J}_{\text{primary}}\) is the combined Jacobian of all higher priority tasks

- \(\mathbf{J}_{\text{primary}}^+\) is the pseudoinverse of the primary task Jacobian

- \(\mathbf{N}(\mathbf{q})\) is the null space projector matrix


For example, if there are two frame tasks (e.g., controlling the pose of two end-effectors), the combined Jacobian \(\mathbf{J}_{\text{primary}}\) is constructed by stacking the individual Jacobians for each frame vertically:


$$
\[\begin{split}\mathbf{J}_{\text{primary}} =
\begin{bmatrix}
    \mathbf{J}_1(\mathbf{q}) \\
    \mathbf{J}_2(\mathbf{q})
\end{bmatrix}\end{split}\]
$$

where \(\mathbf{J}_1(\mathbf{q})\) and \(\mathbf{J}_2(\mathbf{q})\) are the Jacobians for the first and second frame tasks, respectively.


The null space projector ensures that joint velocities in the null space produce zero velocity for the primary tasks: \(\mathbf{J}_{\text{primary}} \cdot \dot{\mathbf{q}}_{\text{null}} = \mathbf{0}\).


Task Integration:


When integrated into the Pink framework, this task contributes to the optimization as:


$$
\[\left\|
    \mathbf{N}(\mathbf{q}) \mathbf{v} + \mathbf{M} \cdot (\mathbf{q}^* - \mathbf{q})
\right\|_{W_{\text{posture}}}^2\]
$$

This formulation allows the robot to maintain a desired posture while respecting the constraints imposed by higher priority tasks (e.g., end-effector positioning).


Methods:


__init____init__(cost[, lm_damping, gain, ...]) Initialize the null space posture task. __new____new__(cls, *args, **kwargs)


```python
__init____init____init__((costcostcost::: floatfloatfloat, lm_dampinglm_dampinglm_damping::: floatfloatfloat === 0.00.00.0, gaingaingain::: floatfloatfloat === 1.01.01.0, controlled_framescontrolled_framescontrolled_frames::: list[str] | Nonelistlist[[[strstr]]] ||| NoneNone === NoneNoneNone, controlled_jointscontrolled_jointscontrolled_joints::: list[str] | Nonelistlist[[[strstr]]] ||| NoneNone === NoneNoneNone)) → None→→ NoneNoneNone[source][source][source]
```

Initialize the null space posture task.


This task maintains a desired joint posture in the null space of higher-priority frame tasks. Joint selection allows excluding specific joints (e.g., wrist joints in humanoid manipulation) to prevent large rotational ranges from overwhelming errors in critical joints like shoulders and waist.


**Parameters:**
 — cost – Task weighting factor in the optimization objective. Units: \([\text{cost}] / [\text{rad}]\). lm_damping – Levenberg-Marquardt regularization scale (unitless). Defaults to 0.0. gain – Task gain \(\alpha \in [0, 1]\) for low-pass filtering. Defaults to 1.0 (no filtering). controlled_frames – Frame names whose Jacobians define the primary tasks for null space projection. If None or empty, no projection is applied. controlled_joints – Joint names to control in the posture task. If None or empty, all actuated joints are controlled.


```python
staticstaticstatic __new____new____new__((clsclscls, ***argsargsargs::: AnyAnyAny, ******kwargskwargskwargs::: AnyAnyAny)) → Any→→ AnyAnyAny
```


