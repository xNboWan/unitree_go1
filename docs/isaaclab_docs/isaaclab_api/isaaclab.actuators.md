# isaaclab.actuators


# isaaclab.actuators


Sub-package for different actuator models.


Actuator models are used to model the behavior of the actuators in an articulation. These
are usually meant to be used in simulation to model different actuator dynamics and delays.


There are two main categories of actuator models that are supported:


- **Implicit**: Motor model with ideal PD from the physics engine. This is similar to having a continuous time PD controller. The motor model is implicit in the sense that the motor model is not explicitly defined by the user.

- **Explicit**: Motor models based on physical drive models.

    - **Physics-based**: Derives the motor models based on first-principles.

    - **Neural Network-based**: Learned motor models from actuator data.


Every actuator model inherits from the
[isaaclab.actuators.ActuatorBase](#isaaclab.actuators.ActuatorBase)
 class,
which defines the common interface for all actuator models. The actuator models are handled
and called by the
[isaaclab.assets.Articulation](isaaclab.assets.html#isaaclab.assets.Articulation)
 class.


Classes


| ActuatorBaseActuatorBase | Base class for actuator models over a collection of actuated joints in an articulation. |

|---|---|

| ActuatorBaseCfgActuatorBaseCfg | Configuration for default actuators in an articulation. |

| ImplicitActuatorImplicitActuator | Implicit actuator model that is handled by the simulation. |

| ImplicitActuatorCfgImplicitActuatorCfg | Configuration for an implicit actuator. |

| IdealPDActuatorIdealPDActuator | Ideal torque-controlled actuator model with a simple saturation model. |

| IdealPDActuatorCfgIdealPDActuatorCfg | Configuration for an ideal PD actuator. |

| DCMotorDCMotor | Direct control (DC) motor actuator model with velocity-based saturation model. |

| DCMotorCfgDCMotorCfg | Configuration for direct control (DC) motor actuator model. |

| DelayedPDActuatorDelayedPDActuator | Ideal PD actuator with delayed command application. |

| DelayedPDActuatorCfgDelayedPDActuatorCfg | Configuration for a delayed PD actuator. |

| RemotizedPDActuatorRemotizedPDActuator | Ideal PD actuator with angle-dependent torque limits. |

| RemotizedPDActuatorCfgRemotizedPDActuatorCfg | Configuration for a remotized PD actuator. |

| ActuatorNetMLPActuatorNetMLP | Actuator model based on multi-layer perceptron and joint history. |

| ActuatorNetMLPCfgActuatorNetMLPCfg | Configuration for MLP-based actuator model. |

| ActuatorNetLSTMActuatorNetLSTM | Actuator model based on recurrent neural network (LSTM). |

| ActuatorNetLSTMCfgActuatorNetLSTMCfg | Configuration for LSTM-based actuator model. |


## Actuator Base


```python
classclassclass isaaclab.actuators.isaaclab.actuators.isaaclab.actuators.ActuatorBaseActuatorBaseActuatorBase[source][source][source]
```

Base class for actuator models over a collection of actuated joints in an articulation.


Actuator models augment the simulated articulation joints with an external drive dynamics model. The model is used to convert the user-provided joint commands (positions, velocities and efforts) into the desired joint positions, velocities and efforts that are applied to the simulated articulation.


The base class provides the interface for the actuator models. It is responsible for parsing the actuator parameters from the configuration and storing them as buffers. It also provides the interface for resetting the actuator state and computing the desired joint commands for the simulation.


For each actuator model, a corresponding configuration class is provided. The configuration class is used to parse the actuator parameters from the configuration. It also specifies the joint names for which the actuator model is applied. These names can be specified as regular expressions, which are matched against the joint names in the articulation.


To see how the class is used, check the isaaclab.assets.Articulationisaaclab.assets.Articulation class.


Attributes:


is_implicit_modelis_implicit_model Flag indicating if the actuator is an implicit or explicit actuator model. effort_limit_simeffort_limit_sim The effort limit for the actuator group in the simulation. velocity_limit_simvelocity_limit_sim The velocity limit for the actuator group in the simulation. stiffnessstiffness The stiffness (P gain) of the PD controller. dampingdamping The damping (D gain) of the PD controller. armaturearmature The armature of the actuator joints. frictionfriction The joint static friction of the actuator joints. dynamic_frictiondynamic_friction The joint dynamic friction of the actuator joints. viscous_frictionviscous_friction The joint viscous friction of the actuator joints. velocity_limitvelocity_limit The velocity limit for the actuator group. effort_limiteffort_limit The effort limit for the actuator group. computed_effortcomputed_effort The computed effort for the actuator group. applied_effortapplied_effort The applied effort for the actuator group. num_jointsnum_joints Number of actuators in the group. joint_namesjoint_names Articulation's joint names that are part of the group. joint_indicesjoint_indices Articulation's joint indices that are part of the group.


Methods:


__init____init__(cfg, joint_names, joint_ids, ...[, ...]) Initialize the actuator. resetreset(env_ids) Reset the internals within the group. computecompute(control_action, joint_pos, joint_vel) Process the actuator group actions and compute the articulation actions.


```python
is_implicit_modelis_implicit_modelis_implicit_model::: ClassVarClassVar[[[boolbool]]] === FalseFalse
```

Flag indicating if the actuator is an implicit or explicit actuator model.


If a class inherits from ImplicitActuatorImplicitActuator, then this flag should be set to TrueTrue.


```python
effort_limit_simeffort_limit_simeffort_limit_sim::: torch.Tensortorch.Tensor
```

The effort limit for the actuator group in the simulation. Shape is (num_envs, num_joints).


For implicit actuators, the effort_limiteffort_limit and effort_limit_simeffort_limit_sim are the same.


- **Explicit actuators**: Typically set to a large value (1.0e9) to avoid double-clipping, since the actuator model already clips efforts using [effort_limit](#isaaclab.actuators.ActuatorBase.effort_limit).

- **Implicit actuators**: Same as [effort_limit](#isaaclab.actuators.ActuatorBase.effort_limit) (both values are synchronized).


```python
velocity_limit_simvelocity_limit_simvelocity_limit_sim::: torch.Tensortorch.Tensor
```

The velocity limit for the actuator group in the simulation. Shape is (num_envs, num_joints).


For implicit actuators, the velocity_limitvelocity_limit and velocity_limit_simvelocity_limit_sim are the same.


```python
stiffnessstiffnessstiffness::: torch.Tensortorch.Tensor
```

The stiffness (P gain) of the PD controller. Shape is (num_envs, num_joints).


```python
dampingdampingdamping::: torch.Tensortorch.Tensor
```

The damping (D gain) of the PD controller. Shape is (num_envs, num_joints).


```python
armaturearmaturearmature::: torch.Tensortorch.Tensor
```

The armature of the actuator joints. Shape is (num_envs, num_joints).


```python
frictionfrictionfriction::: torch.Tensortorch.Tensor
```

The joint static friction of the actuator joints. Shape is (num_envs, num_joints).


```python
dynamic_frictiondynamic_frictiondynamic_friction::: torch.Tensortorch.Tensor
```

The joint dynamic friction of the actuator joints. Shape is (num_envs, num_joints).


```python
viscous_frictionviscous_frictionviscous_friction::: torch.Tensortorch.Tensor
```

The joint viscous friction of the actuator joints. Shape is (num_envs, num_joints).


```python
__init____init____init__((cfgcfgcfg::: ActuatorBaseCfgActuatorBaseCfgActuatorBaseCfg, joint_namesjoint_namesjoint_names::: list[str]listlist[[[strstr]]], joint_idsjoint_idsjoint_ids::: slice | torch.Tensorsliceslice ||| torch.Tensortorch.Tensor, num_envsnum_envsnum_envs::: intintint, devicedevicedevice::: strstrstr, stiffnessstiffnessstiffness::: torch.Tensor | floattorch.Tensortorch.Tensor ||| floatfloat === 0.00.00.0, dampingdampingdamping::: torch.Tensor | floattorch.Tensortorch.Tensor ||| floatfloat === 0.00.00.0, armaturearmaturearmature::: torch.Tensor | floattorch.Tensortorch.Tensor ||| floatfloat === 0.00.00.0, frictionfrictionfriction::: torch.Tensor | floattorch.Tensortorch.Tensor ||| floatfloat === 0.00.00.0, dynamic_frictiondynamic_frictiondynamic_friction::: torch.Tensor | floattorch.Tensortorch.Tensor ||| floatfloat === 0.00.00.0, viscous_frictionviscous_frictionviscous_friction::: torch.Tensor | floattorch.Tensortorch.Tensor ||| floatfloat === 0.00.00.0, effort_limiteffort_limiteffort_limit::: torch.Tensor | floattorch.Tensortorch.Tensor ||| floatfloat === torch.inftorch.inftorch.inf, velocity_limitvelocity_limitvelocity_limit::: torch.Tensor | floattorch.Tensortorch.Tensor ||| floatfloat === torch.inftorch.inftorch.inf))[source][source][source]
```

Initialize the actuator.


The actuator parameters are parsed from the configuration and stored as buffers. If the parameters are not specified in the configuration, then their values provided in the constructor are used.


> **Note** The values in the constructor are typically obtained through the USD values passed from the PhysX API calls corresponding to the joints in the actuator model; these values serve as default values if the parameters are not specified in the cfg.


**Parameters:**
 — cfg – The configuration of the actuator model. joint_names – The joint names in the articulation. joint_ids – The joint indices in the articulation. If slice(None), then all the joints in the articulation are part of the group. num_envs – Number of articulations in the view. device – Device used for processing. stiffness – The default joint stiffness (P gain). Defaults to 0.0. If a tensor, then the shape is (num_envs, num_joints). damping – The default joint damping (D gain). Defaults to 0.0. If a tensor, then the shape is (num_envs, num_joints). armature – The default joint armature. Defaults to 0.0. If a tensor, then the shape is (num_envs, num_joints). friction – The default joint static friction. Defaults to 0.0. If a tensor, then the shape is (num_envs, num_joints). dynamic_friction – The default joint dynamic friction. Defaults to 0.0. If a tensor, then the shape is (num_envs, num_joints). viscous_friction – The default joint viscous friction. Defaults to 0.0. If a tensor, then the shape is (num_envs, num_joints). effort_limit – The default effort limit. Defaults to infinity. If a tensor, then the shape is (num_envs, num_joints). velocity_limit – The default velocity limit. Defaults to infinity. If a tensor, then the shape is (num_envs, num_joints).


```python
velocity_limitvelocity_limitvelocity_limit::: torch.Tensortorch.Tensor
```

The velocity limit for the actuator group. Shape is (num_envs, num_joints).


For implicit actuators, the velocity_limitvelocity_limit and velocity_limit_simvelocity_limit_sim are the same.


```python
effort_limiteffort_limiteffort_limit::: torch.Tensortorch.Tensor
```

The effort limit for the actuator group. Shape is (num_envs, num_joints).


This limit is used differently depending on the actuator type:


- **Explicit actuators**: Used for internal torque clipping within the actuator model (e.g., motor torque limits in DC motor models).

- **Implicit actuators**: Same as [effort_limit_sim](#isaaclab.actuators.ActuatorBase.effort_limit_sim) (aliased for consistency).


```python
computed_effortcomputed_effortcomputed_effort::: torch.Tensortorch.Tensor
```

The computed effort for the actuator group. Shape is (num_envs, num_joints).


```python
applied_effortapplied_effortapplied_effort::: torch.Tensortorch.Tensor
```

The applied effort for the actuator group. Shape is (num_envs, num_joints).


This is the effort obtained after clipping the computed_effortcomputed_effort based on the actuator characteristics.


```python
propertypropertyproperty num_jointsnum_jointsnum_joints::: intint
```

Number of actuators in the group.


```python
propertypropertyproperty joint_namesjoint_namesjoint_names::: listlist[[[strstr]]]
```

Articulation’s joint names that are part of the group.


```python
propertypropertyproperty joint_indicesjoint_indicesjoint_indices::: sliceslice ||| torch.Tensortorch.Tensor
```

Articulation’s joint indices that are part of the group.


> **Note** If slice(None) is returned, then the group contains all the joints in the articulation. We do this to avoid unnecessary indexing of the joints for performance reasons.


```python
abstractmethodabstractmethodabstractmethod resetresetreset((env_idsenv_idsenv_ids::: Sequence[int]SequenceSequence[[[intint]]]))[source][source][source]
```

Reset the internals within the group.


**Parameters:**
 — env_ids – List of environment IDs to reset.


```python
abstractmethodabstractmethodabstractmethod computecomputecompute((control_actioncontrol_actioncontrol_action::: ArticulationActionsArticulationActionsArticulationActions, joint_posjoint_posjoint_pos::: torch.Tensortorch.Tensortorch.Tensor, joint_veljoint_veljoint_vel::: torch.Tensortorch.Tensortorch.Tensor)) → ArticulationActions→→ ArticulationActionsArticulationActionsArticulationActions[source][source][source]
```

Process the actuator group actions and compute the articulation actions.


It computes the articulation actions based on the actuator model type


**Parameters:**
 — control_action – The joint action instance comprising of the desired joint positions, joint velocities and (feed-forward) joint efforts. joint_pos – The current joint positions of the joints in the group. Shape is (num_envs, num_joints). joint_vel – The current joint velocities of the joints in the group. Shape is (num_envs, num_joints).


**Returns:**
 — The computed desired joint positions, joint velocities and joint efforts.


```python
classclassclass isaaclab.actuators.isaaclab.actuators.isaaclab.actuators.ActuatorBaseCfgActuatorBaseCfgActuatorBaseCfg[source][source][source]
```

Configuration for default actuators in an articulation.


Attributes:


joint_names_exprjoint_names_expr Articulation's joint names that are part of the group. effort_limiteffort_limit Force/Torque limit of the joints in the group. velocity_limitvelocity_limit Velocity limit of the joints in the group. effort_limit_simeffort_limit_sim Effort limit of the joints in the group applied to the simulation physics solver. velocity_limit_simvelocity_limit_sim Velocity limit of the joints in the group applied to the simulation physics solver. stiffnessstiffness Stiffness gains (also known as p-gain) of the joints in the group. dampingdamping Damping gains (also known as d-gain) of the joints in the group. armaturearmature Armature of the joints in the group. frictionfriction The static friction coefficient of the joints in the group. dynamic_frictiondynamic_friction The dynamic friction coefficient of the joints in the group. viscous_frictionviscous_friction The viscous friction coefficient of the joints in the group.


```python
joint_names_exprjoint_names_exprjoint_names_expr::: listlist[[[strstr]]]
```

Articulation’s joint names that are part of the group.


> **Note** This can be a list of joint names or a list of regex expressions (e.g. “.*”).


```python
effort_limiteffort_limiteffort_limit::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Force/Torque limit of the joints in the group. Defaults to None.


This limit is used to clip the computed torque sent to the simulation. If None, the limit is set to the value specified in the USD joint prim.


> **Attention** The effort_limit_simeffort_limit_sim attribute should be used to set the effort limit for the simulation physics solver. The effort_limiteffort_limit attribute is used for clipping the effort output of the actuator model only in the case of explicit actuators, such as the IdealPDActuatorIdealPDActuator.


> **Note** For implicit actuators, the attributes effort_limiteffort_limit and effort_limit_simeffort_limit_sim are equivalent. However, we suggest using the effort_limit_simeffort_limit_sim attribute because it is more intuitive.


```python
velocity_limitvelocity_limitvelocity_limit::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Velocity limit of the joints in the group. Defaults to None.


This limit is used by the actuator model. If None, the limit is set to the value specified in the USD joint prim.


> **Attention** The velocity_limit_simvelocity_limit_sim attribute should be used to set the velocity limit for the simulation physics solver. The velocity_limitvelocity_limit attribute is used for clipping the effort output of the actuator model only in the case of explicit actuators, such as the IdealPDActuatorIdealPDActuator.


> **Note** For implicit actuators, the attribute velocity_limitvelocity_limit is not used. This is to stay backwards compatible with previous versions of the Isaac Lab, where this parameter was unused since PhysX did not support setting the velocity limit for the joints using the PhysX Tensor API.


```python
effort_limit_simeffort_limit_simeffort_limit_sim::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Effort limit of the joints in the group applied to the simulation physics solver. Defaults to None.


The effort limit is used to constrain the computed joint efforts in the physics engine. If the computed effort exceeds this limit, the physics engine will clip the effort to this value.


Since explicit actuators (e.g. DC motor), compute and clip the effort in the actuator model, this limit is by default set to a large value to prevent the physics engine from any additional clipping. However, at times, it may be necessary to set this limit to a smaller value as a safety measure.


If None, the limit is resolved based on the type of actuator model:


- For implicit actuators, the limit is set to the value specified in the USD joint prim.

- For explicit actuators, the limit is set to 1.0e9.


```python
velocity_limit_simvelocity_limit_simvelocity_limit_sim::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Velocity limit of the joints in the group applied to the simulation physics solver. Defaults to None.


The velocity limit is used to constrain the joint velocities in the physics engine. The joint will only be able to reach this velocity if the joint’s effort limit is sufficiently large. If the joint is moving faster than this velocity, the physics engine will actually try to brake the joint to reach this velocity.


If None, the limit is set to the value specified in the USD joint prim for both implicit and explicit actuators.


> **Tip** If the velocity limit is too tight, the physics engine may have trouble converging to a solution. In such cases, we recommend either keeping this value sufficiently large or tuning the stiffness and damping parameters of the joint to ensure the limits are not violated.


```python
stiffnessstiffnessstiffness::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Stiffness gains (also known as p-gain) of the joints in the group.


The behavior of the stiffness is different for implicit and explicit actuators. For implicit actuators, the stiffness gets set into the physics engine directly. For explicit actuators, the stiffness is used by the actuator model to compute the joint efforts.


If None, the stiffness is set to the value from the USD joint prim.


```python
dampingdampingdamping::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Damping gains (also known as d-gain) of the joints in the group.


The behavior of the damping is different for implicit and explicit actuators. For implicit actuators, the damping gets set into the physics engine directly. For explicit actuators, the damping gain is used by the actuator model to compute the joint efforts.


If None, the damping is set to the value from the USD joint prim.


```python
armaturearmaturearmature::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Armature of the joints in the group. Defaults to None.


The armature is directly added to the corresponding joint-space inertia. It helps improve the simulation stability by reducing the joint velocities.


It is a physics engine solver parameter that gets set into the simulation.


If None, the armature is set to the value from the USD joint prim.


```python
frictionfrictionfriction::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

The static friction coefficient of the joints in the group. Defaults to None.


The joint static friction is a unitless quantity. It relates the magnitude of the spatial force transmitted from the parent body to the child body to the maximal static friction force that may be applied by the solver to resist the joint motion.


Mathematically, this means that: \(F_{resist} \leq \mu F_{spatial}\), where \(F_{resist}\) is the resisting force applied by the solver and \(F_{spatial}\) is the spatial force transmitted from the parent body to the child body. The simulated static friction effect is therefore similar to static and Coulomb static friction.


If None, the joint static friction is set to the value from the USD joint prim.


Note: In Isaac Sim 4.5, this parameter is modeled as a coefficient. In Isaac Sim 5.0 and later, it is modeled as an effort (torque or force).


```python
dynamic_frictiondynamic_frictiondynamic_friction::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

The dynamic friction coefficient of the joints in the group. Defaults to None.


Note: In Isaac Sim 4.5, this parameter is modeled as a coefficient. In Isaac Sim 5.0 and later, it is modeled as an effort (torque or force).


```python
viscous_frictionviscous_frictionviscous_friction::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

The viscous friction coefficient of the joints in the group. Defaults to None.


## Implicit Actuator


```python
classclassclass isaaclab.actuators.isaaclab.actuators.isaaclab.actuators.ImplicitActuatorImplicitActuatorImplicitActuator[source][source][source]
```

Bases: ActuatorBaseActuatorBase


Implicit actuator model that is handled by the simulation.


This performs a similar function as the IdealPDActuatorIdealPDActuator class. However, the PD control is handled implicitly by the simulation which performs continuous-time integration of the PD control law. This is generally more accurate than the explicit PD control law used in IdealPDActuatorIdealPDActuator when the simulation time-step is large.


The articulation class sets the stiffness and damping parameters from the implicit actuator configuration into the simulation. Thus, the class does not perform its own computations on the joint action that needs to be applied to the simulation. However, it computes the approximate torques for the actuated joint since PhysX does not expose this quantity explicitly.


> **Caution** The class is only provided for consistency with the other actuator models. It does not implement any functionality and should not be used. All values should be set to the simulation directly.


Attributes:


cfgcfg The configuration for the actuator model. is_implicit_modelis_implicit_model Flag indicating if the actuator is an implicit or explicit actuator model. joint_indicesjoint_indices Articulation's joint indices that are part of the group. joint_namesjoint_names Articulation's joint names that are part of the group. num_jointsnum_joints Number of actuators in the group. computed_effortcomputed_effort The computed effort for the actuator group. applied_effortapplied_effort The applied effort for the actuator group. effort_limiteffort_limit The effort limit for the actuator group. effort_limit_simeffort_limit_sim The effort limit for the actuator group in the simulation. velocity_limitvelocity_limit The velocity limit for the actuator group. velocity_limit_simvelocity_limit_sim The velocity limit for the actuator group in the simulation. stiffnessstiffness The stiffness (P gain) of the PD controller. dampingdamping The damping (D gain) of the PD controller. armaturearmature The armature of the actuator joints. frictionfriction The joint static friction of the actuator joints. dynamic_frictiondynamic_friction The joint dynamic friction of the actuator joints. viscous_frictionviscous_friction The joint viscous friction of the actuator joints.


Methods:


__init____init__(cfg, *args, **kwargs) Initialize the actuator. resetreset(*args, **kwargs) Reset the internals within the group. computecompute(control_action, joint_pos, joint_vel) Process the actuator group actions and compute the articulation actions.


```python
cfgcfgcfg::: ImplicitActuatorCfgImplicitActuatorCfg
```

The configuration for the actuator model.


```python
__init____init____init__((cfgcfgcfg::: ImplicitActuatorCfgImplicitActuatorCfgImplicitActuatorCfg, ***argsargsargs, ******kwargskwargskwargs))[source][source][source]
```

Initialize the actuator.


The actuator parameters are parsed from the configuration and stored as buffers. If the parameters are not specified in the configuration, then their values provided in the constructor are used.


> **Note** The values in the constructor are typically obtained through the USD values passed from the PhysX API calls corresponding to the joints in the actuator model; these values serve as default values if the parameters are not specified in the cfg.


**Parameters:**
 — cfg – The configuration of the actuator model. joint_names – The joint names in the articulation. joint_ids – The joint indices in the articulation. If slice(None), then all the joints in the articulation are part of the group. num_envs – Number of articulations in the view. device – Device used for processing. stiffness – The default joint stiffness (P gain). Defaults to 0.0. If a tensor, then the shape is (num_envs, num_joints). damping – The default joint damping (D gain). Defaults to 0.0. If a tensor, then the shape is (num_envs, num_joints). armature – The default joint armature. Defaults to 0.0. If a tensor, then the shape is (num_envs, num_joints). friction – The default joint static friction. Defaults to 0.0. If a tensor, then the shape is (num_envs, num_joints). dynamic_friction – The default joint dynamic friction. Defaults to 0.0. If a tensor, then the shape is (num_envs, num_joints). viscous_friction – The default joint viscous friction. Defaults to 0.0. If a tensor, then the shape is (num_envs, num_joints). effort_limit – The default effort limit. Defaults to infinity. If a tensor, then the shape is (num_envs, num_joints). velocity_limit – The default velocity limit. Defaults to infinity. If a tensor, then the shape is (num_envs, num_joints).


```python
resetresetreset((***argsargsargs, ******kwargskwargskwargs))[source][source][source]
```

Reset the internals within the group.


**Parameters:**
 — env_ids – List of environment IDs to reset.


```python
computecomputecompute((control_actioncontrol_actioncontrol_action::: ArticulationActionsArticulationActionsArticulationActions, joint_posjoint_posjoint_pos::: torch.Tensortorch.Tensortorch.Tensor, joint_veljoint_veljoint_vel::: torch.Tensortorch.Tensortorch.Tensor)) → ArticulationActions→→ ArticulationActionsArticulationActionsArticulationActions[source][source][source]
```

Process the actuator group actions and compute the articulation actions.


In case of implicit actuator, the control action is directly returned as the computed action. This function is a no-op and does not perform any computation on the input control action. However, it computes the approximate torques for the actuated joint since PhysX does not compute this quantity explicitly.


**Parameters:**
 — control_action – The joint action instance comprising of the desired joint positions, joint velocities and (feed-forward) joint efforts. joint_pos – The current joint positions of the joints in the group. Shape is (num_envs, num_joints). joint_vel – The current joint velocities of the joints in the group. Shape is (num_envs, num_joints).


**Returns:**
 — The computed desired joint positions, joint velocities and joint efforts.


```python
is_implicit_modelis_implicit_modelis_implicit_model::: ClassVarClassVar[[[boolbool]]] === FalseFalse
```

Flag indicating if the actuator is an implicit or explicit actuator model.


If a class inherits from ImplicitActuatorImplicitActuator, then this flag should be set to TrueTrue.


```python
propertypropertyproperty joint_indicesjoint_indicesjoint_indices::: sliceslice ||| torch.Tensortorch.Tensor
```

Articulation’s joint indices that are part of the group.


> **Note** If slice(None) is returned, then the group contains all the joints in the articulation. We do this to avoid unnecessary indexing of the joints for performance reasons.


```python
propertypropertyproperty joint_namesjoint_namesjoint_names::: listlist[[[strstr]]]
```

Articulation’s joint names that are part of the group.


```python
propertypropertyproperty num_jointsnum_jointsnum_joints::: intint
```

Number of actuators in the group.


```python
computed_effortcomputed_effortcomputed_effort::: torch.Tensortorch.Tensor
```

The computed effort for the actuator group. Shape is (num_envs, num_joints).


```python
applied_effortapplied_effortapplied_effort::: torch.Tensortorch.Tensor
```

The applied effort for the actuator group. Shape is (num_envs, num_joints).


This is the effort obtained after clipping the computed_effortcomputed_effort based on the actuator characteristics.


```python
effort_limiteffort_limiteffort_limit::: torch.Tensortorch.Tensor
```

The effort limit for the actuator group. Shape is (num_envs, num_joints).


This limit is used differently depending on the actuator type:


- **Explicit actuators**: Used for internal torque clipping within the actuator model (e.g., motor torque limits in DC motor models).

- **Implicit actuators**: Same as [effort_limit_sim](#isaaclab.actuators.ImplicitActuator.effort_limit_sim) (aliased for consistency).


```python
effort_limit_simeffort_limit_simeffort_limit_sim::: torch.Tensortorch.Tensor
```

The effort limit for the actuator group in the simulation. Shape is (num_envs, num_joints).


For implicit actuators, the effort_limiteffort_limit and effort_limit_simeffort_limit_sim are the same.


- **Explicit actuators**: Typically set to a large value (1.0e9) to avoid double-clipping, since the actuator model already clips efforts using [effort_limit](#isaaclab.actuators.ImplicitActuator.effort_limit).

- **Implicit actuators**: Same as [effort_limit](#isaaclab.actuators.ImplicitActuator.effort_limit) (both values are synchronized).


```python
velocity_limitvelocity_limitvelocity_limit::: torch.Tensortorch.Tensor
```

The velocity limit for the actuator group. Shape is (num_envs, num_joints).


For implicit actuators, the velocity_limitvelocity_limit and velocity_limit_simvelocity_limit_sim are the same.


```python
velocity_limit_simvelocity_limit_simvelocity_limit_sim::: torch.Tensortorch.Tensor
```

The velocity limit for the actuator group in the simulation. Shape is (num_envs, num_joints).


For implicit actuators, the velocity_limitvelocity_limit and velocity_limit_simvelocity_limit_sim are the same.


```python
stiffnessstiffnessstiffness::: torch.Tensortorch.Tensor
```

The stiffness (P gain) of the PD controller. Shape is (num_envs, num_joints).


```python
dampingdampingdamping::: torch.Tensortorch.Tensor
```

The damping (D gain) of the PD controller. Shape is (num_envs, num_joints).


```python
armaturearmaturearmature::: torch.Tensortorch.Tensor
```

The armature of the actuator joints. Shape is (num_envs, num_joints).


```python
frictionfrictionfriction::: torch.Tensortorch.Tensor
```

The joint static friction of the actuator joints. Shape is (num_envs, num_joints).


```python
dynamic_frictiondynamic_frictiondynamic_friction::: torch.Tensortorch.Tensor
```

The joint dynamic friction of the actuator joints. Shape is (num_envs, num_joints).


```python
viscous_frictionviscous_frictionviscous_friction::: torch.Tensortorch.Tensor
```

The joint viscous friction of the actuator joints. Shape is (num_envs, num_joints).


```python
classclassclass isaaclab.actuators.isaaclab.actuators.isaaclab.actuators.ImplicitActuatorCfgImplicitActuatorCfgImplicitActuatorCfg[source][source][source]
```

Bases: ActuatorBaseCfgActuatorBaseCfg


Configuration for an implicit actuator.


> **Note** The PD control is handled implicitly by the simulation.


Attributes:


joint_names_exprjoint_names_expr Articulation's joint names that are part of the group. effort_limiteffort_limit Force/Torque limit of the joints in the group. velocity_limitvelocity_limit Velocity limit of the joints in the group. effort_limit_simeffort_limit_sim Effort limit of the joints in the group applied to the simulation physics solver. velocity_limit_simvelocity_limit_sim Velocity limit of the joints in the group applied to the simulation physics solver. stiffnessstiffness Stiffness gains (also known as p-gain) of the joints in the group. dampingdamping Damping gains (also known as d-gain) of the joints in the group. armaturearmature Armature of the joints in the group. frictionfriction The static friction coefficient of the joints in the group. dynamic_frictiondynamic_friction The dynamic friction coefficient of the joints in the group. viscous_frictionviscous_friction The viscous friction coefficient of the joints in the group.


```python
joint_names_exprjoint_names_exprjoint_names_expr::: listlist[[[strstr]]]
```

Articulation’s joint names that are part of the group.


> **Note** This can be a list of joint names or a list of regex expressions (e.g. “.*”).


```python
effort_limiteffort_limiteffort_limit::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Force/Torque limit of the joints in the group. Defaults to None.


This limit is used to clip the computed torque sent to the simulation. If None, the limit is set to the value specified in the USD joint prim.


> **Attention** The effort_limit_simeffort_limit_sim attribute should be used to set the effort limit for the simulation physics solver. The effort_limiteffort_limit attribute is used for clipping the effort output of the actuator model only in the case of explicit actuators, such as the IdealPDActuatorIdealPDActuator.


> **Note** For implicit actuators, the attributes effort_limiteffort_limit and effort_limit_simeffort_limit_sim are equivalent. However, we suggest using the effort_limit_simeffort_limit_sim attribute because it is more intuitive.


```python
velocity_limitvelocity_limitvelocity_limit::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Velocity limit of the joints in the group. Defaults to None.


This limit is used by the actuator model. If None, the limit is set to the value specified in the USD joint prim.


> **Attention** The velocity_limit_simvelocity_limit_sim attribute should be used to set the velocity limit for the simulation physics solver. The velocity_limitvelocity_limit attribute is used for clipping the effort output of the actuator model only in the case of explicit actuators, such as the IdealPDActuatorIdealPDActuator.


> **Note** For implicit actuators, the attribute velocity_limitvelocity_limit is not used. This is to stay backwards compatible with previous versions of the Isaac Lab, where this parameter was unused since PhysX did not support setting the velocity limit for the joints using the PhysX Tensor API.


```python
effort_limit_simeffort_limit_simeffort_limit_sim::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Effort limit of the joints in the group applied to the simulation physics solver. Defaults to None.


The effort limit is used to constrain the computed joint efforts in the physics engine. If the computed effort exceeds this limit, the physics engine will clip the effort to this value.


Since explicit actuators (e.g. DC motor), compute and clip the effort in the actuator model, this limit is by default set to a large value to prevent the physics engine from any additional clipping. However, at times, it may be necessary to set this limit to a smaller value as a safety measure.


If None, the limit is resolved based on the type of actuator model:


- For implicit actuators, the limit is set to the value specified in the USD joint prim.

- For explicit actuators, the limit is set to 1.0e9.


```python
velocity_limit_simvelocity_limit_simvelocity_limit_sim::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Velocity limit of the joints in the group applied to the simulation physics solver. Defaults to None.


The velocity limit is used to constrain the joint velocities in the physics engine. The joint will only be able to reach this velocity if the joint’s effort limit is sufficiently large. If the joint is moving faster than this velocity, the physics engine will actually try to brake the joint to reach this velocity.


If None, the limit is set to the value specified in the USD joint prim for both implicit and explicit actuators.


> **Tip** If the velocity limit is too tight, the physics engine may have trouble converging to a solution. In such cases, we recommend either keeping this value sufficiently large or tuning the stiffness and damping parameters of the joint to ensure the limits are not violated.


```python
stiffnessstiffnessstiffness::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Stiffness gains (also known as p-gain) of the joints in the group.


The behavior of the stiffness is different for implicit and explicit actuators. For implicit actuators, the stiffness gets set into the physics engine directly. For explicit actuators, the stiffness is used by the actuator model to compute the joint efforts.


If None, the stiffness is set to the value from the USD joint prim.


```python
dampingdampingdamping::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Damping gains (also known as d-gain) of the joints in the group.


The behavior of the damping is different for implicit and explicit actuators. For implicit actuators, the damping gets set into the physics engine directly. For explicit actuators, the damping gain is used by the actuator model to compute the joint efforts.


If None, the damping is set to the value from the USD joint prim.


```python
armaturearmaturearmature::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Armature of the joints in the group. Defaults to None.


The armature is directly added to the corresponding joint-space inertia. It helps improve the simulation stability by reducing the joint velocities.


It is a physics engine solver parameter that gets set into the simulation.


If None, the armature is set to the value from the USD joint prim.


```python
frictionfrictionfriction::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

The static friction coefficient of the joints in the group. Defaults to None.


The joint static friction is a unitless quantity. It relates the magnitude of the spatial force transmitted from the parent body to the child body to the maximal static friction force that may be applied by the solver to resist the joint motion.


Mathematically, this means that: \(F_{resist} \leq \mu F_{spatial}\), where \(F_{resist}\) is the resisting force applied by the solver and \(F_{spatial}\) is the spatial force transmitted from the parent body to the child body. The simulated static friction effect is therefore similar to static and Coulomb static friction.


If None, the joint static friction is set to the value from the USD joint prim.


Note: In Isaac Sim 4.5, this parameter is modeled as a coefficient. In Isaac Sim 5.0 and later, it is modeled as an effort (torque or force).


```python
dynamic_frictiondynamic_frictiondynamic_friction::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

The dynamic friction coefficient of the joints in the group. Defaults to None.


Note: In Isaac Sim 4.5, this parameter is modeled as a coefficient. In Isaac Sim 5.0 and later, it is modeled as an effort (torque or force).


```python
viscous_frictionviscous_frictionviscous_friction::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

The viscous friction coefficient of the joints in the group. Defaults to None.


## Ideal PD Actuator


```python
classclassclass isaaclab.actuators.isaaclab.actuators.isaaclab.actuators.IdealPDActuatorIdealPDActuatorIdealPDActuator[source][source][source]
```

Bases: ActuatorBaseActuatorBase


Ideal torque-controlled actuator model with a simple saturation model.


It employs the following model for computing torques for the actuated joint \(j\):


$$
\[\tau_{j, computed} = k_p * (q_{des} - q) + k_d * (\dot{q}_{des} - \dot{q}) + \tau_{ff}\]
$$

where, \(k_p\) and \(k_d\) are joint stiffness and damping gains, \(q\) and \(\dot{q}\) are the current joint positions and velocities, \(q_{des}\), \(\dot{q}_{des}\) and \(\tau_{ff}\) are the desired joint positions, velocities and torques commands.


The clipping model is based on the maximum torque applied by the motor. It is implemented as:


$$
\[\begin{split}\tau_{j, max} & = \gamma \times \tau_{motor, max} \\
\tau_{j, applied} & = clip(\tau_{computed}, -\tau_{j, max}, \tau_{j, max})\end{split}\]
$$

where the clipping function is defined as \(clip(x, x_{min}, x_{max}) = min(max(x, x_{min}), x_{max})\). The parameters \(\gamma\) is the gear ratio of the gear box connecting the motor and the actuated joint ends, and \(\tau_{motor, max}\) is the maximum motor effort possible. These parameters are read from the configuration instance passed to the class.


Attributes:


cfgcfg The configuration for the actuator model. is_implicit_modelis_implicit_model Flag indicating if the actuator is an implicit or explicit actuator model. joint_indicesjoint_indices Articulation's joint indices that are part of the group. joint_namesjoint_names Articulation's joint names that are part of the group. num_jointsnum_joints Number of actuators in the group. computed_effortcomputed_effort The computed effort for the actuator group. applied_effortapplied_effort The applied effort for the actuator group. effort_limiteffort_limit The effort limit for the actuator group. effort_limit_simeffort_limit_sim The effort limit for the actuator group in the simulation. velocity_limitvelocity_limit The velocity limit for the actuator group. velocity_limit_simvelocity_limit_sim The velocity limit for the actuator group in the simulation. stiffnessstiffness The stiffness (P gain) of the PD controller. dampingdamping The damping (D gain) of the PD controller. armaturearmature The armature of the actuator joints. frictionfriction The joint static friction of the actuator joints. dynamic_frictiondynamic_friction The joint dynamic friction of the actuator joints. viscous_frictionviscous_friction The joint viscous friction of the actuator joints.


Methods:


resetreset(env_ids) Reset the internals within the group. computecompute(control_action, joint_pos, joint_vel) Process the actuator group actions and compute the articulation actions. __init____init__(cfg, joint_names, joint_ids, ...[, ...]) Initialize the actuator.


```python
cfgcfgcfg::: IdealPDActuatorCfgIdealPDActuatorCfg
```

The configuration for the actuator model.


```python
resetresetreset((env_idsenv_idsenv_ids::: Sequence[int]SequenceSequence[[[intint]]]))[source][source][source]
```

Reset the internals within the group.


**Parameters:**
 — env_ids – List of environment IDs to reset.


```python
computecomputecompute((control_actioncontrol_actioncontrol_action::: ArticulationActionsArticulationActionsArticulationActions, joint_posjoint_posjoint_pos::: torch.Tensortorch.Tensortorch.Tensor, joint_veljoint_veljoint_vel::: torch.Tensortorch.Tensortorch.Tensor)) → ArticulationActions→→ ArticulationActionsArticulationActionsArticulationActions[source][source][source]
```

Process the actuator group actions and compute the articulation actions.


It computes the articulation actions based on the actuator model type


**Parameters:**
 — control_action – The joint action instance comprising of the desired joint positions, joint velocities and (feed-forward) joint efforts. joint_pos – The current joint positions of the joints in the group. Shape is (num_envs, num_joints). joint_vel – The current joint velocities of the joints in the group. Shape is (num_envs, num_joints).


**Returns:**
 — The computed desired joint positions, joint velocities and joint efforts.


```python
__init____init____init__((cfgcfgcfg::: ActuatorBaseCfgActuatorBaseCfgActuatorBaseCfg, joint_namesjoint_namesjoint_names::: list[str]listlist[[[strstr]]], joint_idsjoint_idsjoint_ids::: slice | torch.Tensorsliceslice ||| torch.Tensortorch.Tensor, num_envsnum_envsnum_envs::: intintint, devicedevicedevice::: strstrstr, stiffnessstiffnessstiffness::: torch.Tensor | floattorch.Tensortorch.Tensor ||| floatfloat === 0.00.00.0, dampingdampingdamping::: torch.Tensor | floattorch.Tensortorch.Tensor ||| floatfloat === 0.00.00.0, armaturearmaturearmature::: torch.Tensor | floattorch.Tensortorch.Tensor ||| floatfloat === 0.00.00.0, frictionfrictionfriction::: torch.Tensor | floattorch.Tensortorch.Tensor ||| floatfloat === 0.00.00.0, dynamic_frictiondynamic_frictiondynamic_friction::: torch.Tensor | floattorch.Tensortorch.Tensor ||| floatfloat === 0.00.00.0, viscous_frictionviscous_frictionviscous_friction::: torch.Tensor | floattorch.Tensortorch.Tensor ||| floatfloat === 0.00.00.0, effort_limiteffort_limiteffort_limit::: torch.Tensor | floattorch.Tensortorch.Tensor ||| floatfloat === torch.inftorch.inftorch.inf, velocity_limitvelocity_limitvelocity_limit::: torch.Tensor | floattorch.Tensortorch.Tensor ||| floatfloat === torch.inftorch.inftorch.inf))
```

Initialize the actuator.


The actuator parameters are parsed from the configuration and stored as buffers. If the parameters are not specified in the configuration, then their values provided in the constructor are used.


> **Note** The values in the constructor are typically obtained through the USD values passed from the PhysX API calls corresponding to the joints in the actuator model; these values serve as default values if the parameters are not specified in the cfg.


**Parameters:**
 — cfg – The configuration of the actuator model. joint_names – The joint names in the articulation. joint_ids – The joint indices in the articulation. If slice(None), then all the joints in the articulation are part of the group. num_envs – Number of articulations in the view. device – Device used for processing. stiffness – The default joint stiffness (P gain). Defaults to 0.0. If a tensor, then the shape is (num_envs, num_joints). damping – The default joint damping (D gain). Defaults to 0.0. If a tensor, then the shape is (num_envs, num_joints). armature – The default joint armature. Defaults to 0.0. If a tensor, then the shape is (num_envs, num_joints). friction – The default joint static friction. Defaults to 0.0. If a tensor, then the shape is (num_envs, num_joints). dynamic_friction – The default joint dynamic friction. Defaults to 0.0. If a tensor, then the shape is (num_envs, num_joints). viscous_friction – The default joint viscous friction. Defaults to 0.0. If a tensor, then the shape is (num_envs, num_joints). effort_limit – The default effort limit. Defaults to infinity. If a tensor, then the shape is (num_envs, num_joints). velocity_limit – The default velocity limit. Defaults to infinity. If a tensor, then the shape is (num_envs, num_joints).


```python
is_implicit_modelis_implicit_modelis_implicit_model::: ClassVarClassVar[[[boolbool]]] === FalseFalse
```

Flag indicating if the actuator is an implicit or explicit actuator model.


If a class inherits from ImplicitActuatorImplicitActuator, then this flag should be set to TrueTrue.


```python
propertypropertyproperty joint_indicesjoint_indicesjoint_indices::: sliceslice ||| torch.Tensortorch.Tensor
```

Articulation’s joint indices that are part of the group.


> **Note** If slice(None) is returned, then the group contains all the joints in the articulation. We do this to avoid unnecessary indexing of the joints for performance reasons.


```python
propertypropertyproperty joint_namesjoint_namesjoint_names::: listlist[[[strstr]]]
```

Articulation’s joint names that are part of the group.


```python
propertypropertyproperty num_jointsnum_jointsnum_joints::: intint
```

Number of actuators in the group.


```python
computed_effortcomputed_effortcomputed_effort::: torch.Tensortorch.Tensor
```

The computed effort for the actuator group. Shape is (num_envs, num_joints).


```python
applied_effortapplied_effortapplied_effort::: torch.Tensortorch.Tensor
```

The applied effort for the actuator group. Shape is (num_envs, num_joints).


This is the effort obtained after clipping the computed_effortcomputed_effort based on the actuator characteristics.


```python
effort_limiteffort_limiteffort_limit::: torch.Tensortorch.Tensor
```

The effort limit for the actuator group. Shape is (num_envs, num_joints).


This limit is used differently depending on the actuator type:


- **Explicit actuators**: Used for internal torque clipping within the actuator model (e.g., motor torque limits in DC motor models).

- **Implicit actuators**: Same as [effort_limit_sim](#isaaclab.actuators.IdealPDActuator.effort_limit_sim) (aliased for consistency).


```python
effort_limit_simeffort_limit_simeffort_limit_sim::: torch.Tensortorch.Tensor
```

The effort limit for the actuator group in the simulation. Shape is (num_envs, num_joints).


For implicit actuators, the effort_limiteffort_limit and effort_limit_simeffort_limit_sim are the same.


- **Explicit actuators**: Typically set to a large value (1.0e9) to avoid double-clipping, since the actuator model already clips efforts using [effort_limit](#isaaclab.actuators.IdealPDActuator.effort_limit).

- **Implicit actuators**: Same as [effort_limit](#isaaclab.actuators.IdealPDActuator.effort_limit) (both values are synchronized).


```python
velocity_limitvelocity_limitvelocity_limit::: torch.Tensortorch.Tensor
```

The velocity limit for the actuator group. Shape is (num_envs, num_joints).


For implicit actuators, the velocity_limitvelocity_limit and velocity_limit_simvelocity_limit_sim are the same.


```python
velocity_limit_simvelocity_limit_simvelocity_limit_sim::: torch.Tensortorch.Tensor
```

The velocity limit for the actuator group in the simulation. Shape is (num_envs, num_joints).


For implicit actuators, the velocity_limitvelocity_limit and velocity_limit_simvelocity_limit_sim are the same.


```python
stiffnessstiffnessstiffness::: torch.Tensortorch.Tensor
```

The stiffness (P gain) of the PD controller. Shape is (num_envs, num_joints).


```python
dampingdampingdamping::: torch.Tensortorch.Tensor
```

The damping (D gain) of the PD controller. Shape is (num_envs, num_joints).


```python
armaturearmaturearmature::: torch.Tensortorch.Tensor
```

The armature of the actuator joints. Shape is (num_envs, num_joints).


```python
frictionfrictionfriction::: torch.Tensortorch.Tensor
```

The joint static friction of the actuator joints. Shape is (num_envs, num_joints).


```python
dynamic_frictiondynamic_frictiondynamic_friction::: torch.Tensortorch.Tensor
```

The joint dynamic friction of the actuator joints. Shape is (num_envs, num_joints).


```python
viscous_frictionviscous_frictionviscous_friction::: torch.Tensortorch.Tensor
```

The joint viscous friction of the actuator joints. Shape is (num_envs, num_joints).


```python
classclassclass isaaclab.actuators.isaaclab.actuators.isaaclab.actuators.IdealPDActuatorCfgIdealPDActuatorCfgIdealPDActuatorCfg[source][source][source]
```

Bases: ActuatorBaseCfgActuatorBaseCfg


Configuration for an ideal PD actuator.


Attributes:


joint_names_exprjoint_names_expr Articulation's joint names that are part of the group. effort_limiteffort_limit Force/Torque limit of the joints in the group. velocity_limitvelocity_limit Velocity limit of the joints in the group. effort_limit_simeffort_limit_sim Effort limit of the joints in the group applied to the simulation physics solver. velocity_limit_simvelocity_limit_sim Velocity limit of the joints in the group applied to the simulation physics solver. stiffnessstiffness Stiffness gains (also known as p-gain) of the joints in the group. dampingdamping Damping gains (also known as d-gain) of the joints in the group. armaturearmature Armature of the joints in the group. frictionfriction The static friction coefficient of the joints in the group. dynamic_frictiondynamic_friction The dynamic friction coefficient of the joints in the group. viscous_frictionviscous_friction The viscous friction coefficient of the joints in the group.


```python
joint_names_exprjoint_names_exprjoint_names_expr::: listlist[[[strstr]]]
```

Articulation’s joint names that are part of the group.


> **Note** This can be a list of joint names or a list of regex expressions (e.g. “.*”).


```python
effort_limiteffort_limiteffort_limit::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Force/Torque limit of the joints in the group. Defaults to None.


This limit is used to clip the computed torque sent to the simulation. If None, the limit is set to the value specified in the USD joint prim.


> **Attention** The effort_limit_simeffort_limit_sim attribute should be used to set the effort limit for the simulation physics solver. The effort_limiteffort_limit attribute is used for clipping the effort output of the actuator model only in the case of explicit actuators, such as the IdealPDActuatorIdealPDActuator.


> **Note** For implicit actuators, the attributes effort_limiteffort_limit and effort_limit_simeffort_limit_sim are equivalent. However, we suggest using the effort_limit_simeffort_limit_sim attribute because it is more intuitive.


```python
velocity_limitvelocity_limitvelocity_limit::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Velocity limit of the joints in the group. Defaults to None.


This limit is used by the actuator model. If None, the limit is set to the value specified in the USD joint prim.


> **Attention** The velocity_limit_simvelocity_limit_sim attribute should be used to set the velocity limit for the simulation physics solver. The velocity_limitvelocity_limit attribute is used for clipping the effort output of the actuator model only in the case of explicit actuators, such as the IdealPDActuatorIdealPDActuator.


> **Note** For implicit actuators, the attribute velocity_limitvelocity_limit is not used. This is to stay backwards compatible with previous versions of the Isaac Lab, where this parameter was unused since PhysX did not support setting the velocity limit for the joints using the PhysX Tensor API.


```python
effort_limit_simeffort_limit_simeffort_limit_sim::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Effort limit of the joints in the group applied to the simulation physics solver. Defaults to None.


The effort limit is used to constrain the computed joint efforts in the physics engine. If the computed effort exceeds this limit, the physics engine will clip the effort to this value.


Since explicit actuators (e.g. DC motor), compute and clip the effort in the actuator model, this limit is by default set to a large value to prevent the physics engine from any additional clipping. However, at times, it may be necessary to set this limit to a smaller value as a safety measure.


If None, the limit is resolved based on the type of actuator model:


- For implicit actuators, the limit is set to the value specified in the USD joint prim.

- For explicit actuators, the limit is set to 1.0e9.


```python
velocity_limit_simvelocity_limit_simvelocity_limit_sim::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Velocity limit of the joints in the group applied to the simulation physics solver. Defaults to None.


The velocity limit is used to constrain the joint velocities in the physics engine. The joint will only be able to reach this velocity if the joint’s effort limit is sufficiently large. If the joint is moving faster than this velocity, the physics engine will actually try to brake the joint to reach this velocity.


If None, the limit is set to the value specified in the USD joint prim for both implicit and explicit actuators.


> **Tip** If the velocity limit is too tight, the physics engine may have trouble converging to a solution. In such cases, we recommend either keeping this value sufficiently large or tuning the stiffness and damping parameters of the joint to ensure the limits are not violated.


```python
stiffnessstiffnessstiffness::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Stiffness gains (also known as p-gain) of the joints in the group.


The behavior of the stiffness is different for implicit and explicit actuators. For implicit actuators, the stiffness gets set into the physics engine directly. For explicit actuators, the stiffness is used by the actuator model to compute the joint efforts.


If None, the stiffness is set to the value from the USD joint prim.


```python
dampingdampingdamping::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Damping gains (also known as d-gain) of the joints in the group.


The behavior of the damping is different for implicit and explicit actuators. For implicit actuators, the damping gets set into the physics engine directly. For explicit actuators, the damping gain is used by the actuator model to compute the joint efforts.


If None, the damping is set to the value from the USD joint prim.


```python
armaturearmaturearmature::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Armature of the joints in the group. Defaults to None.


The armature is directly added to the corresponding joint-space inertia. It helps improve the simulation stability by reducing the joint velocities.


It is a physics engine solver parameter that gets set into the simulation.


If None, the armature is set to the value from the USD joint prim.


```python
frictionfrictionfriction::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

The static friction coefficient of the joints in the group. Defaults to None.


The joint static friction is a unitless quantity. It relates the magnitude of the spatial force transmitted from the parent body to the child body to the maximal static friction force that may be applied by the solver to resist the joint motion.


Mathematically, this means that: \(F_{resist} \leq \mu F_{spatial}\), where \(F_{resist}\) is the resisting force applied by the solver and \(F_{spatial}\) is the spatial force transmitted from the parent body to the child body. The simulated static friction effect is therefore similar to static and Coulomb static friction.


If None, the joint static friction is set to the value from the USD joint prim.


Note: In Isaac Sim 4.5, this parameter is modeled as a coefficient. In Isaac Sim 5.0 and later, it is modeled as an effort (torque or force).


```python
dynamic_frictiondynamic_frictiondynamic_friction::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

The dynamic friction coefficient of the joints in the group. Defaults to None.


Note: In Isaac Sim 4.5, this parameter is modeled as a coefficient. In Isaac Sim 5.0 and later, it is modeled as an effort (torque or force).


```python
viscous_frictionviscous_frictionviscous_friction::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

The viscous friction coefficient of the joints in the group. Defaults to None.


## DC Motor Actuator


```python
classclassclass isaaclab.actuators.isaaclab.actuators.isaaclab.actuators.DCMotorDCMotorDCMotor[source][source][source]
```

Bases: IdealPDActuatorIdealPDActuator


Direct control (DC) motor actuator model with velocity-based saturation model.


It uses the same model as the IdealPDActuatorIdealPDActuator for computing the torques from input commands. However, it implements a saturation model defined by a linear four quadrant DC motor torque-speed curve.


A DC motor is a type of electric motor that is powered by direct current electricity. In most cases, the motor is connected to a constant source of voltage supply, and the current is controlled by a rheostat. Depending on various design factors such as windings and materials, the motor can draw a limited maximum power from the electronic source, which limits the produced motor torque and speed.


A DC motor characteristics are defined by the following parameters:


- No-load speed (\(\dot{q}_{motor, max}\)) : The maximum-rated speed of the motor at zero torque ([velocity_limit](#isaaclab.actuators.DCMotor.velocity_limit)).

- Stall torque (\(\tau_{motor, stall}\)): The maximum-rated torque produced at zero speed (`saturation_effort`).

- Continuous torque (\(\tau_{motor, con}\)): The maximum torque that can be outputted for a short period. This is often enforced on the current drives for a DC motor to limit overheating, prevent mechanical damage, or enforced by electrical limitations ([effort_limit](#isaaclab.actuators.DCMotor.effort_limit)).

- Corner velocity (\(V_{c}\)): The velocity where the torque-speed curve intersects with continuous torque.


Based on these parameters, the instantaneous minimum and maximum torques for velocities between corner velocities (where torque-speed curve intersects with continuous torque) are defined as follows:


$$
\[\begin{split}\tau_{j, max}(\dot{q}) & = clip \left (\tau_{j, stall} \times \left(1 -
    \frac{\dot{q}}{\dot{q}_{j, max}}\right), -∞, \tau_{j, con} \right) \\
\tau_{j, min}(\dot{q}) & = clip \left (\tau_{j, stall} \times \left( -1 -
    \frac{\dot{q}}{\dot{q}_{j, max}}\right), - \tau_{j, con}, ∞ \right)\end{split}\]
$$

where \(\gamma\) is the gear ratio of the gear box connecting the motor and the actuated joint ends, \(\dot{q}_{j, max} = \gamma^{-1} \times \dot{q}_{motor, max}\), \(\tau_{j, con} = \gamma \times \tau_{motor, con}\) and \(\tau_{j, stall} = \gamma \times \tau_{motor, stall}\) are the maximum joint velocity, continuous joint torque and stall torque, respectively. These parameters are read from the configuration instance passed to the class.


Using these values, the computed torques are clipped to the minimum and maximum values based on the instantaneous joint velocity:


$$
\[\tau_{j, applied} = clip(\tau_{computed}, \tau_{j, min}(\dot{q}), \tau_{j, max}(\dot{q}))\]
$$

If the velocity of the joint is outside corner velocities (this would be due to external forces) the applied output torque will be driven to the Continuous Torque (effort_limit).


The figure below demonstrates the clipping action for example (velocity, torque) pairs.


Attributes:


cfgcfg The configuration for the actuator model. is_implicit_modelis_implicit_model Flag indicating if the actuator is an implicit or explicit actuator model. joint_indicesjoint_indices Articulation's joint indices that are part of the group. joint_namesjoint_names Articulation's joint names that are part of the group. num_jointsnum_joints Number of actuators in the group. computed_effortcomputed_effort The computed effort for the actuator group. applied_effortapplied_effort The applied effort for the actuator group. effort_limiteffort_limit The effort limit for the actuator group. effort_limit_simeffort_limit_sim The effort limit for the actuator group in the simulation. velocity_limitvelocity_limit The velocity limit for the actuator group. velocity_limit_simvelocity_limit_sim The velocity limit for the actuator group in the simulation. stiffnessstiffness The stiffness (P gain) of the PD controller. dampingdamping The damping (D gain) of the PD controller. armaturearmature The armature of the actuator joints. frictionfriction The joint static friction of the actuator joints. dynamic_frictiondynamic_friction The joint dynamic friction of the actuator joints. viscous_frictionviscous_friction The joint viscous friction of the actuator joints.


Methods:


__init____init__(cfg, *args, **kwargs) Initialize the actuator. computecompute(control_action, joint_pos, joint_vel) Process the actuator group actions and compute the articulation actions. resetreset(env_ids) Reset the internals within the group.


```python
cfgcfgcfg::: DCMotorCfgDCMotorCfg
```

The configuration for the actuator model.


```python
__init____init____init__((cfgcfgcfg::: DCMotorCfgDCMotorCfgDCMotorCfg, ***argsargsargs, ******kwargskwargskwargs))[source][source][source]
```

Initialize the actuator.


The actuator parameters are parsed from the configuration and stored as buffers. If the parameters are not specified in the configuration, then their values provided in the constructor are used.


> **Note** The values in the constructor are typically obtained through the USD values passed from the PhysX API calls corresponding to the joints in the actuator model; these values serve as default values if the parameters are not specified in the cfg.


**Parameters:**
 — cfg – The configuration of the actuator model. joint_names – The joint names in the articulation. joint_ids – The joint indices in the articulation. If slice(None), then all the joints in the articulation are part of the group. num_envs – Number of articulations in the view. device – Device used for processing. stiffness – The default joint stiffness (P gain). Defaults to 0.0. If a tensor, then the shape is (num_envs, num_joints). damping – The default joint damping (D gain). Defaults to 0.0. If a tensor, then the shape is (num_envs, num_joints). armature – The default joint armature. Defaults to 0.0. If a tensor, then the shape is (num_envs, num_joints). friction – The default joint static friction. Defaults to 0.0. If a tensor, then the shape is (num_envs, num_joints). dynamic_friction – The default joint dynamic friction. Defaults to 0.0. If a tensor, then the shape is (num_envs, num_joints). viscous_friction – The default joint viscous friction. Defaults to 0.0. If a tensor, then the shape is (num_envs, num_joints). effort_limit – The default effort limit. Defaults to infinity. If a tensor, then the shape is (num_envs, num_joints). velocity_limit – The default velocity limit. Defaults to infinity. If a tensor, then the shape is (num_envs, num_joints).


```python
computecomputecompute((control_actioncontrol_actioncontrol_action::: ArticulationActionsArticulationActionsArticulationActions, joint_posjoint_posjoint_pos::: torch.Tensortorch.Tensortorch.Tensor, joint_veljoint_veljoint_vel::: torch.Tensortorch.Tensortorch.Tensor)) → ArticulationActions→→ ArticulationActionsArticulationActionsArticulationActions[source][source][source]
```

Process the actuator group actions and compute the articulation actions.


It computes the articulation actions based on the actuator model type


**Parameters:**
 — control_action – The joint action instance comprising of the desired joint positions, joint velocities and (feed-forward) joint efforts. joint_pos – The current joint positions of the joints in the group. Shape is (num_envs, num_joints). joint_vel – The current joint velocities of the joints in the group. Shape is (num_envs, num_joints).


**Returns:**
 — The computed desired joint positions, joint velocities and joint efforts.


```python
is_implicit_modelis_implicit_modelis_implicit_model::: ClassVarClassVar[[[boolbool]]] === FalseFalse
```

Flag indicating if the actuator is an implicit or explicit actuator model.


If a class inherits from ImplicitActuatorImplicitActuator, then this flag should be set to TrueTrue.


```python
propertypropertyproperty joint_indicesjoint_indicesjoint_indices::: sliceslice ||| torch.Tensortorch.Tensor
```

Articulation’s joint indices that are part of the group.


> **Note** If slice(None) is returned, then the group contains all the joints in the articulation. We do this to avoid unnecessary indexing of the joints for performance reasons.


```python
propertypropertyproperty joint_namesjoint_namesjoint_names::: listlist[[[strstr]]]
```

Articulation’s joint names that are part of the group.


```python
propertypropertyproperty num_jointsnum_jointsnum_joints::: intint
```

Number of actuators in the group.


```python
resetresetreset((env_idsenv_idsenv_ids::: Sequence[int]SequenceSequence[[[intint]]]))
```

Reset the internals within the group.


**Parameters:**
 — env_ids – List of environment IDs to reset.


```python
computed_effortcomputed_effortcomputed_effort::: torch.Tensortorch.Tensor
```

The computed effort for the actuator group. Shape is (num_envs, num_joints).


```python
applied_effortapplied_effortapplied_effort::: torch.Tensortorch.Tensor
```

The applied effort for the actuator group. Shape is (num_envs, num_joints).


This is the effort obtained after clipping the computed_effortcomputed_effort based on the actuator characteristics.


```python
effort_limiteffort_limiteffort_limit::: torch.Tensortorch.Tensor
```

The effort limit for the actuator group. Shape is (num_envs, num_joints).


This limit is used differently depending on the actuator type:


- **Explicit actuators**: Used for internal torque clipping within the actuator model (e.g., motor torque limits in DC motor models).

- **Implicit actuators**: Same as [effort_limit_sim](#isaaclab.actuators.DCMotor.effort_limit_sim) (aliased for consistency).


```python
effort_limit_simeffort_limit_simeffort_limit_sim::: torch.Tensortorch.Tensor
```

The effort limit for the actuator group in the simulation. Shape is (num_envs, num_joints).


For implicit actuators, the effort_limiteffort_limit and effort_limit_simeffort_limit_sim are the same.


- **Explicit actuators**: Typically set to a large value (1.0e9) to avoid double-clipping, since the actuator model already clips efforts using [effort_limit](#isaaclab.actuators.DCMotor.effort_limit).

- **Implicit actuators**: Same as [effort_limit](#isaaclab.actuators.DCMotor.effort_limit) (both values are synchronized).


```python
velocity_limitvelocity_limitvelocity_limit::: torch.Tensortorch.Tensor
```

The velocity limit for the actuator group. Shape is (num_envs, num_joints).


For implicit actuators, the velocity_limitvelocity_limit and velocity_limit_simvelocity_limit_sim are the same.


```python
velocity_limit_simvelocity_limit_simvelocity_limit_sim::: torch.Tensortorch.Tensor
```

The velocity limit for the actuator group in the simulation. Shape is (num_envs, num_joints).


For implicit actuators, the velocity_limitvelocity_limit and velocity_limit_simvelocity_limit_sim are the same.


```python
stiffnessstiffnessstiffness::: torch.Tensortorch.Tensor
```

The stiffness (P gain) of the PD controller. Shape is (num_envs, num_joints).


```python
dampingdampingdamping::: torch.Tensortorch.Tensor
```

The damping (D gain) of the PD controller. Shape is (num_envs, num_joints).


```python
armaturearmaturearmature::: torch.Tensortorch.Tensor
```

The armature of the actuator joints. Shape is (num_envs, num_joints).


```python
frictionfrictionfriction::: torch.Tensortorch.Tensor
```

The joint static friction of the actuator joints. Shape is (num_envs, num_joints).


```python
dynamic_frictiondynamic_frictiondynamic_friction::: torch.Tensortorch.Tensor
```

The joint dynamic friction of the actuator joints. Shape is (num_envs, num_joints).


```python
viscous_frictionviscous_frictionviscous_friction::: torch.Tensortorch.Tensor
```

The joint viscous friction of the actuator joints. Shape is (num_envs, num_joints).


```python
classclassclass isaaclab.actuators.isaaclab.actuators.isaaclab.actuators.DCMotorCfgDCMotorCfgDCMotorCfg[source][source][source]
```

Bases: IdealPDActuatorCfgIdealPDActuatorCfg


Configuration for direct control (DC) motor actuator model.


Attributes:


saturation_effortsaturation_effort Peak motor force/torque of the electric DC motor (in N-m). joint_names_exprjoint_names_expr Articulation's joint names that are part of the group. effort_limiteffort_limit Force/Torque limit of the joints in the group. velocity_limitvelocity_limit Velocity limit of the joints in the group. effort_limit_simeffort_limit_sim Effort limit of the joints in the group applied to the simulation physics solver. velocity_limit_simvelocity_limit_sim Velocity limit of the joints in the group applied to the simulation physics solver. stiffnessstiffness Stiffness gains (also known as p-gain) of the joints in the group. dampingdamping Damping gains (also known as d-gain) of the joints in the group. armaturearmature Armature of the joints in the group. frictionfriction The static friction coefficient of the joints in the group. dynamic_frictiondynamic_friction The dynamic friction coefficient of the joints in the group. viscous_frictionviscous_friction The viscous friction coefficient of the joints in the group.


```python
saturation_effortsaturation_effortsaturation_effort::: floatfloat
```

Peak motor force/torque of the electric DC motor (in N-m).


```python
joint_names_exprjoint_names_exprjoint_names_expr::: listlist[[[strstr]]]
```

Articulation’s joint names that are part of the group.


> **Note** This can be a list of joint names or a list of regex expressions (e.g. “.*”).


```python
effort_limiteffort_limiteffort_limit::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Force/Torque limit of the joints in the group. Defaults to None.


This limit is used to clip the computed torque sent to the simulation. If None, the limit is set to the value specified in the USD joint prim.


> **Attention** The effort_limit_simeffort_limit_sim attribute should be used to set the effort limit for the simulation physics solver. The effort_limiteffort_limit attribute is used for clipping the effort output of the actuator model only in the case of explicit actuators, such as the IdealPDActuatorIdealPDActuator.


> **Note** For implicit actuators, the attributes effort_limiteffort_limit and effort_limit_simeffort_limit_sim are equivalent. However, we suggest using the effort_limit_simeffort_limit_sim attribute because it is more intuitive.


```python
velocity_limitvelocity_limitvelocity_limit::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Velocity limit of the joints in the group. Defaults to None.


This limit is used by the actuator model. If None, the limit is set to the value specified in the USD joint prim.


> **Attention** The velocity_limit_simvelocity_limit_sim attribute should be used to set the velocity limit for the simulation physics solver. The velocity_limitvelocity_limit attribute is used for clipping the effort output of the actuator model only in the case of explicit actuators, such as the IdealPDActuatorIdealPDActuator.


> **Note** For implicit actuators, the attribute velocity_limitvelocity_limit is not used. This is to stay backwards compatible with previous versions of the Isaac Lab, where this parameter was unused since PhysX did not support setting the velocity limit for the joints using the PhysX Tensor API.


```python
effort_limit_simeffort_limit_simeffort_limit_sim::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Effort limit of the joints in the group applied to the simulation physics solver. Defaults to None.


The effort limit is used to constrain the computed joint efforts in the physics engine. If the computed effort exceeds this limit, the physics engine will clip the effort to this value.


Since explicit actuators (e.g. DC motor), compute and clip the effort in the actuator model, this limit is by default set to a large value to prevent the physics engine from any additional clipping. However, at times, it may be necessary to set this limit to a smaller value as a safety measure.


If None, the limit is resolved based on the type of actuator model:


- For implicit actuators, the limit is set to the value specified in the USD joint prim.

- For explicit actuators, the limit is set to 1.0e9.


```python
velocity_limit_simvelocity_limit_simvelocity_limit_sim::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Velocity limit of the joints in the group applied to the simulation physics solver. Defaults to None.


The velocity limit is used to constrain the joint velocities in the physics engine. The joint will only be able to reach this velocity if the joint’s effort limit is sufficiently large. If the joint is moving faster than this velocity, the physics engine will actually try to brake the joint to reach this velocity.


If None, the limit is set to the value specified in the USD joint prim for both implicit and explicit actuators.


> **Tip** If the velocity limit is too tight, the physics engine may have trouble converging to a solution. In such cases, we recommend either keeping this value sufficiently large or tuning the stiffness and damping parameters of the joint to ensure the limits are not violated.


```python
stiffnessstiffnessstiffness::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Stiffness gains (also known as p-gain) of the joints in the group.


The behavior of the stiffness is different for implicit and explicit actuators. For implicit actuators, the stiffness gets set into the physics engine directly. For explicit actuators, the stiffness is used by the actuator model to compute the joint efforts.


If None, the stiffness is set to the value from the USD joint prim.


```python
dampingdampingdamping::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Damping gains (also known as d-gain) of the joints in the group.


The behavior of the damping is different for implicit and explicit actuators. For implicit actuators, the damping gets set into the physics engine directly. For explicit actuators, the damping gain is used by the actuator model to compute the joint efforts.


If None, the damping is set to the value from the USD joint prim.


```python
armaturearmaturearmature::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Armature of the joints in the group. Defaults to None.


The armature is directly added to the corresponding joint-space inertia. It helps improve the simulation stability by reducing the joint velocities.


It is a physics engine solver parameter that gets set into the simulation.


If None, the armature is set to the value from the USD joint prim.


```python
frictionfrictionfriction::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

The static friction coefficient of the joints in the group. Defaults to None.


The joint static friction is a unitless quantity. It relates the magnitude of the spatial force transmitted from the parent body to the child body to the maximal static friction force that may be applied by the solver to resist the joint motion.


Mathematically, this means that: \(F_{resist} \leq \mu F_{spatial}\), where \(F_{resist}\) is the resisting force applied by the solver and \(F_{spatial}\) is the spatial force transmitted from the parent body to the child body. The simulated static friction effect is therefore similar to static and Coulomb static friction.


If None, the joint static friction is set to the value from the USD joint prim.


Note: In Isaac Sim 4.5, this parameter is modeled as a coefficient. In Isaac Sim 5.0 and later, it is modeled as an effort (torque or force).


```python
dynamic_frictiondynamic_frictiondynamic_friction::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

The dynamic friction coefficient of the joints in the group. Defaults to None.


Note: In Isaac Sim 4.5, this parameter is modeled as a coefficient. In Isaac Sim 5.0 and later, it is modeled as an effort (torque or force).


```python
viscous_frictionviscous_frictionviscous_friction::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

The viscous friction coefficient of the joints in the group. Defaults to None.


## Delayed PD Actuator


```python
classclassclass isaaclab.actuators.isaaclab.actuators.isaaclab.actuators.DelayedPDActuatorDelayedPDActuatorDelayedPDActuator[source][source][source]
```

Bases: IdealPDActuatorIdealPDActuator


Ideal PD actuator with delayed command application.


This class extends the IdealPDActuatorIdealPDActuator class by adding a delay to the actuator commands. The delay is implemented using a circular buffer that stores the actuator commands for a certain number of physics steps. The most recent actuation value is pushed to the buffer at every physics step, but the final actuation value applied to the simulation is lagged by a certain number of physics steps.


The amount of time lag is configurable and can be set to a random value between the minimum and maximum time lag bounds at every reset. The minimum and maximum time lag values are set in the configuration instance passed to the class.


Attributes:


cfgcfg The configuration for the actuator model. is_implicit_modelis_implicit_model Flag indicating if the actuator is an implicit or explicit actuator model. joint_indicesjoint_indices Articulation's joint indices that are part of the group. joint_namesjoint_names Articulation's joint names that are part of the group. num_jointsnum_joints Number of actuators in the group. computed_effortcomputed_effort The computed effort for the actuator group. applied_effortapplied_effort The applied effort for the actuator group. effort_limiteffort_limit The effort limit for the actuator group. effort_limit_simeffort_limit_sim The effort limit for the actuator group in the simulation. velocity_limitvelocity_limit The velocity limit for the actuator group. velocity_limit_simvelocity_limit_sim The velocity limit for the actuator group in the simulation. stiffnessstiffness The stiffness (P gain) of the PD controller. dampingdamping The damping (D gain) of the PD controller. armaturearmature The armature of the actuator joints. frictionfriction The joint static friction of the actuator joints. dynamic_frictiondynamic_friction The joint dynamic friction of the actuator joints. viscous_frictionviscous_friction The joint viscous friction of the actuator joints.


Methods:


__init____init__(cfg, *args, **kwargs) Initialize the actuator. resetreset(env_ids) Reset the internals within the group. computecompute(control_action, joint_pos, joint_vel) Process the actuator group actions and compute the articulation actions.


```python
cfgcfgcfg::: DelayedPDActuatorCfgDelayedPDActuatorCfg
```

The configuration for the actuator model.


```python
__init____init____init__((cfgcfgcfg::: DelayedPDActuatorCfgDelayedPDActuatorCfgDelayedPDActuatorCfg, ***argsargsargs, ******kwargskwargskwargs))[source][source][source]
```

Initialize the actuator.


The actuator parameters are parsed from the configuration and stored as buffers. If the parameters are not specified in the configuration, then their values provided in the constructor are used.


> **Note** The values in the constructor are typically obtained through the USD values passed from the PhysX API calls corresponding to the joints in the actuator model; these values serve as default values if the parameters are not specified in the cfg.


**Parameters:**
 — cfg – The configuration of the actuator model. joint_names – The joint names in the articulation. joint_ids – The joint indices in the articulation. If slice(None), then all the joints in the articulation are part of the group. num_envs – Number of articulations in the view. device – Device used for processing. stiffness – The default joint stiffness (P gain). Defaults to 0.0. If a tensor, then the shape is (num_envs, num_joints). damping – The default joint damping (D gain). Defaults to 0.0. If a tensor, then the shape is (num_envs, num_joints). armature – The default joint armature. Defaults to 0.0. If a tensor, then the shape is (num_envs, num_joints). friction – The default joint static friction. Defaults to 0.0. If a tensor, then the shape is (num_envs, num_joints). dynamic_friction – The default joint dynamic friction. Defaults to 0.0. If a tensor, then the shape is (num_envs, num_joints). viscous_friction – The default joint viscous friction. Defaults to 0.0. If a tensor, then the shape is (num_envs, num_joints). effort_limit – The default effort limit. Defaults to infinity. If a tensor, then the shape is (num_envs, num_joints). velocity_limit – The default velocity limit. Defaults to infinity. If a tensor, then the shape is (num_envs, num_joints).


```python
resetresetreset((env_idsenv_idsenv_ids::: Sequence[int]SequenceSequence[[[intint]]]))[source][source][source]
```

Reset the internals within the group.


**Parameters:**
 — env_ids – List of environment IDs to reset.


```python
computecomputecompute((control_actioncontrol_actioncontrol_action::: ArticulationActionsArticulationActionsArticulationActions, joint_posjoint_posjoint_pos::: torch.Tensortorch.Tensortorch.Tensor, joint_veljoint_veljoint_vel::: torch.Tensortorch.Tensortorch.Tensor)) → ArticulationActions→→ ArticulationActionsArticulationActionsArticulationActions[source][source][source]
```

Process the actuator group actions and compute the articulation actions.


It computes the articulation actions based on the actuator model type


**Parameters:**
 — control_action – The joint action instance comprising of the desired joint positions, joint velocities and (feed-forward) joint efforts. joint_pos – The current joint positions of the joints in the group. Shape is (num_envs, num_joints). joint_vel – The current joint velocities of the joints in the group. Shape is (num_envs, num_joints).


**Returns:**
 — The computed desired joint positions, joint velocities and joint efforts.


```python
is_implicit_modelis_implicit_modelis_implicit_model::: ClassVarClassVar[[[boolbool]]] === FalseFalse
```

Flag indicating if the actuator is an implicit or explicit actuator model.


If a class inherits from ImplicitActuatorImplicitActuator, then this flag should be set to TrueTrue.


```python
propertypropertyproperty joint_indicesjoint_indicesjoint_indices::: sliceslice ||| torch.Tensortorch.Tensor
```

Articulation’s joint indices that are part of the group.


> **Note** If slice(None) is returned, then the group contains all the joints in the articulation. We do this to avoid unnecessary indexing of the joints for performance reasons.


```python
propertypropertyproperty joint_namesjoint_namesjoint_names::: listlist[[[strstr]]]
```

Articulation’s joint names that are part of the group.


```python
propertypropertyproperty num_jointsnum_jointsnum_joints::: intint
```

Number of actuators in the group.


```python
computed_effortcomputed_effortcomputed_effort::: torch.Tensortorch.Tensor
```

The computed effort for the actuator group. Shape is (num_envs, num_joints).


```python
applied_effortapplied_effortapplied_effort::: torch.Tensortorch.Tensor
```

The applied effort for the actuator group. Shape is (num_envs, num_joints).


This is the effort obtained after clipping the computed_effortcomputed_effort based on the actuator characteristics.


```python
effort_limiteffort_limiteffort_limit::: torch.Tensortorch.Tensor
```

The effort limit for the actuator group. Shape is (num_envs, num_joints).


This limit is used differently depending on the actuator type:


- **Explicit actuators**: Used for internal torque clipping within the actuator model (e.g., motor torque limits in DC motor models).

- **Implicit actuators**: Same as [effort_limit_sim](#isaaclab.actuators.DelayedPDActuator.effort_limit_sim) (aliased for consistency).


```python
effort_limit_simeffort_limit_simeffort_limit_sim::: torch.Tensortorch.Tensor
```

The effort limit for the actuator group in the simulation. Shape is (num_envs, num_joints).


For implicit actuators, the effort_limiteffort_limit and effort_limit_simeffort_limit_sim are the same.


- **Explicit actuators**: Typically set to a large value (1.0e9) to avoid double-clipping, since the actuator model already clips efforts using [effort_limit](#isaaclab.actuators.DelayedPDActuator.effort_limit).

- **Implicit actuators**: Same as [effort_limit](#isaaclab.actuators.DelayedPDActuator.effort_limit) (both values are synchronized).


```python
velocity_limitvelocity_limitvelocity_limit::: torch.Tensortorch.Tensor
```

The velocity limit for the actuator group. Shape is (num_envs, num_joints).


For implicit actuators, the velocity_limitvelocity_limit and velocity_limit_simvelocity_limit_sim are the same.


```python
velocity_limit_simvelocity_limit_simvelocity_limit_sim::: torch.Tensortorch.Tensor
```

The velocity limit for the actuator group in the simulation. Shape is (num_envs, num_joints).


For implicit actuators, the velocity_limitvelocity_limit and velocity_limit_simvelocity_limit_sim are the same.


```python
stiffnessstiffnessstiffness::: torch.Tensortorch.Tensor
```

The stiffness (P gain) of the PD controller. Shape is (num_envs, num_joints).


```python
dampingdampingdamping::: torch.Tensortorch.Tensor
```

The damping (D gain) of the PD controller. Shape is (num_envs, num_joints).


```python
armaturearmaturearmature::: torch.Tensortorch.Tensor
```

The armature of the actuator joints. Shape is (num_envs, num_joints).


```python
frictionfrictionfriction::: torch.Tensortorch.Tensor
```

The joint static friction of the actuator joints. Shape is (num_envs, num_joints).


```python
dynamic_frictiondynamic_frictiondynamic_friction::: torch.Tensortorch.Tensor
```

The joint dynamic friction of the actuator joints. Shape is (num_envs, num_joints).


```python
viscous_frictionviscous_frictionviscous_friction::: torch.Tensortorch.Tensor
```

The joint viscous friction of the actuator joints. Shape is (num_envs, num_joints).


```python
classclassclass isaaclab.actuators.isaaclab.actuators.isaaclab.actuators.DelayedPDActuatorCfgDelayedPDActuatorCfgDelayedPDActuatorCfg[source][source][source]
```

Bases: IdealPDActuatorCfgIdealPDActuatorCfg


Configuration for a delayed PD actuator.


Attributes:


min_delaymin_delay Minimum number of physics time-steps with which the actuator command may be delayed. max_delaymax_delay Maximum number of physics time-steps with which the actuator command may be delayed. joint_names_exprjoint_names_expr Articulation's joint names that are part of the group. effort_limiteffort_limit Force/Torque limit of the joints in the group. velocity_limitvelocity_limit Velocity limit of the joints in the group. effort_limit_simeffort_limit_sim Effort limit of the joints in the group applied to the simulation physics solver. velocity_limit_simvelocity_limit_sim Velocity limit of the joints in the group applied to the simulation physics solver. stiffnessstiffness Stiffness gains (also known as p-gain) of the joints in the group. dampingdamping Damping gains (also known as d-gain) of the joints in the group. armaturearmature Armature of the joints in the group. frictionfriction The static friction coefficient of the joints in the group. dynamic_frictiondynamic_friction The dynamic friction coefficient of the joints in the group. viscous_frictionviscous_friction The viscous friction coefficient of the joints in the group.


```python
min_delaymin_delaymin_delay::: intint
```

Minimum number of physics time-steps with which the actuator command may be delayed. Defaults to 0.


```python
max_delaymax_delaymax_delay::: intint
```

Maximum number of physics time-steps with which the actuator command may be delayed. Defaults to 0.


```python
joint_names_exprjoint_names_exprjoint_names_expr::: listlist[[[strstr]]]
```

Articulation’s joint names that are part of the group.


> **Note** This can be a list of joint names or a list of regex expressions (e.g. “.*”).


```python
effort_limiteffort_limiteffort_limit::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Force/Torque limit of the joints in the group. Defaults to None.


This limit is used to clip the computed torque sent to the simulation. If None, the limit is set to the value specified in the USD joint prim.


> **Attention** The effort_limit_simeffort_limit_sim attribute should be used to set the effort limit for the simulation physics solver. The effort_limiteffort_limit attribute is used for clipping the effort output of the actuator model only in the case of explicit actuators, such as the IdealPDActuatorIdealPDActuator.


> **Note** For implicit actuators, the attributes effort_limiteffort_limit and effort_limit_simeffort_limit_sim are equivalent. However, we suggest using the effort_limit_simeffort_limit_sim attribute because it is more intuitive.


```python
velocity_limitvelocity_limitvelocity_limit::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Velocity limit of the joints in the group. Defaults to None.


This limit is used by the actuator model. If None, the limit is set to the value specified in the USD joint prim.


> **Attention** The velocity_limit_simvelocity_limit_sim attribute should be used to set the velocity limit for the simulation physics solver. The velocity_limitvelocity_limit attribute is used for clipping the effort output of the actuator model only in the case of explicit actuators, such as the IdealPDActuatorIdealPDActuator.


> **Note** For implicit actuators, the attribute velocity_limitvelocity_limit is not used. This is to stay backwards compatible with previous versions of the Isaac Lab, where this parameter was unused since PhysX did not support setting the velocity limit for the joints using the PhysX Tensor API.


```python
effort_limit_simeffort_limit_simeffort_limit_sim::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Effort limit of the joints in the group applied to the simulation physics solver. Defaults to None.


The effort limit is used to constrain the computed joint efforts in the physics engine. If the computed effort exceeds this limit, the physics engine will clip the effort to this value.


Since explicit actuators (e.g. DC motor), compute and clip the effort in the actuator model, this limit is by default set to a large value to prevent the physics engine from any additional clipping. However, at times, it may be necessary to set this limit to a smaller value as a safety measure.


If None, the limit is resolved based on the type of actuator model:


- For implicit actuators, the limit is set to the value specified in the USD joint prim.

- For explicit actuators, the limit is set to 1.0e9.


```python
velocity_limit_simvelocity_limit_simvelocity_limit_sim::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Velocity limit of the joints in the group applied to the simulation physics solver. Defaults to None.


The velocity limit is used to constrain the joint velocities in the physics engine. The joint will only be able to reach this velocity if the joint’s effort limit is sufficiently large. If the joint is moving faster than this velocity, the physics engine will actually try to brake the joint to reach this velocity.


If None, the limit is set to the value specified in the USD joint prim for both implicit and explicit actuators.


> **Tip** If the velocity limit is too tight, the physics engine may have trouble converging to a solution. In such cases, we recommend either keeping this value sufficiently large or tuning the stiffness and damping parameters of the joint to ensure the limits are not violated.


```python
stiffnessstiffnessstiffness::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Stiffness gains (also known as p-gain) of the joints in the group.


The behavior of the stiffness is different for implicit and explicit actuators. For implicit actuators, the stiffness gets set into the physics engine directly. For explicit actuators, the stiffness is used by the actuator model to compute the joint efforts.


If None, the stiffness is set to the value from the USD joint prim.


```python
dampingdampingdamping::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Damping gains (also known as d-gain) of the joints in the group.


The behavior of the damping is different for implicit and explicit actuators. For implicit actuators, the damping gets set into the physics engine directly. For explicit actuators, the damping gain is used by the actuator model to compute the joint efforts.


If None, the damping is set to the value from the USD joint prim.


```python
armaturearmaturearmature::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Armature of the joints in the group. Defaults to None.


The armature is directly added to the corresponding joint-space inertia. It helps improve the simulation stability by reducing the joint velocities.


It is a physics engine solver parameter that gets set into the simulation.


If None, the armature is set to the value from the USD joint prim.


```python
frictionfrictionfriction::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

The static friction coefficient of the joints in the group. Defaults to None.


The joint static friction is a unitless quantity. It relates the magnitude of the spatial force transmitted from the parent body to the child body to the maximal static friction force that may be applied by the solver to resist the joint motion.


Mathematically, this means that: \(F_{resist} \leq \mu F_{spatial}\), where \(F_{resist}\) is the resisting force applied by the solver and \(F_{spatial}\) is the spatial force transmitted from the parent body to the child body. The simulated static friction effect is therefore similar to static and Coulomb static friction.


If None, the joint static friction is set to the value from the USD joint prim.


Note: In Isaac Sim 4.5, this parameter is modeled as a coefficient. In Isaac Sim 5.0 and later, it is modeled as an effort (torque or force).


```python
dynamic_frictiondynamic_frictiondynamic_friction::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

The dynamic friction coefficient of the joints in the group. Defaults to None.


Note: In Isaac Sim 4.5, this parameter is modeled as a coefficient. In Isaac Sim 5.0 and later, it is modeled as an effort (torque or force).


```python
viscous_frictionviscous_frictionviscous_friction::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

The viscous friction coefficient of the joints in the group. Defaults to None.


## Remotized PD Actuator


```python
classclassclass isaaclab.actuators.isaaclab.actuators.isaaclab.actuators.RemotizedPDActuatorRemotizedPDActuatorRemotizedPDActuator[source][source][source]
```

Bases: DelayedPDActuatorDelayedPDActuator


Ideal PD actuator with angle-dependent torque limits.


This class extends the DelayedPDActuatorDelayedPDActuator class by adding angle-dependent torque limits to the actuator. The torque limits are applied by querying a lookup table describing the relationship between the joint angle and the maximum output torque. The lookup table is provided in the configuration instance passed to the class.


The torque limits are interpolated based on the current joint positions and applied to the actuator commands.


Methods:


__init____init__(cfg, joint_names, joint_ids, ...[, ...]) Initialize the actuator. resetreset(env_ids) Reset the internals within the group. computecompute(control_action, joint_pos, joint_vel) Process the actuator group actions and compute the articulation actions.


Attributes:


is_implicit_modelis_implicit_model Flag indicating if the actuator is an implicit or explicit actuator model. joint_indicesjoint_indices Articulation's joint indices that are part of the group. joint_namesjoint_names Articulation's joint names that are part of the group. num_jointsnum_joints Number of actuators in the group. cfgcfg The configuration for the actuator model. computed_effortcomputed_effort The computed effort for the actuator group. applied_effortapplied_effort The applied effort for the actuator group. effort_limiteffort_limit The effort limit for the actuator group. effort_limit_simeffort_limit_sim The effort limit for the actuator group in the simulation. velocity_limitvelocity_limit The velocity limit for the actuator group. velocity_limit_simvelocity_limit_sim The velocity limit for the actuator group in the simulation. stiffnessstiffness The stiffness (P gain) of the PD controller. dampingdamping The damping (D gain) of the PD controller. armaturearmature The armature of the actuator joints. frictionfriction The joint static friction of the actuator joints. dynamic_frictiondynamic_friction The joint dynamic friction of the actuator joints. viscous_frictionviscous_friction The joint viscous friction of the actuator joints.


```python
__init____init____init__((cfgcfgcfg::: RemotizedPDActuatorCfgRemotizedPDActuatorCfgRemotizedPDActuatorCfg, joint_namesjoint_namesjoint_names::: list[str]listlist[[[strstr]]], joint_idsjoint_idsjoint_ids::: Sequence[int]SequenceSequence[[[intint]]], num_envsnum_envsnum_envs::: intintint, devicedevicedevice::: strstrstr, stiffnessstiffnessstiffness::: torch.Tensor | floattorch.Tensortorch.Tensor ||| floatfloat === 0.00.00.0, dampingdampingdamping::: torch.Tensor | floattorch.Tensortorch.Tensor ||| floatfloat === 0.00.00.0, armaturearmaturearmature::: torch.Tensor | floattorch.Tensortorch.Tensor ||| floatfloat === 0.00.00.0, frictionfrictionfriction::: torch.Tensor | floattorch.Tensortorch.Tensor ||| floatfloat === 0.00.00.0, dynamic_frictiondynamic_frictiondynamic_friction::: torch.Tensor | floattorch.Tensortorch.Tensor ||| floatfloat === 0.00.00.0, viscous_frictionviscous_frictionviscous_friction::: torch.Tensor | floattorch.Tensortorch.Tensor ||| floatfloat === 0.00.00.0, effort_limiteffort_limiteffort_limit::: torch.Tensor | floattorch.Tensortorch.Tensor ||| floatfloat === torch.inftorch.inftorch.inf, velocity_limitvelocity_limitvelocity_limit::: torch.Tensor | floattorch.Tensortorch.Tensor ||| floatfloat === torch.inftorch.inftorch.inf))[source][source][source]
```

Initialize the actuator.


The actuator parameters are parsed from the configuration and stored as buffers. If the parameters are not specified in the configuration, then their values provided in the constructor are used.


> **Note** The values in the constructor are typically obtained through the USD values passed from the PhysX API calls corresponding to the joints in the actuator model; these values serve as default values if the parameters are not specified in the cfg.


**Parameters:**
 — cfg – The configuration of the actuator model. joint_names – The joint names in the articulation. joint_ids – The joint indices in the articulation. If slice(None), then all the joints in the articulation are part of the group. num_envs – Number of articulations in the view. device – Device used for processing. stiffness – The default joint stiffness (P gain). Defaults to 0.0. If a tensor, then the shape is (num_envs, num_joints). damping – The default joint damping (D gain). Defaults to 0.0. If a tensor, then the shape is (num_envs, num_joints). armature – The default joint armature. Defaults to 0.0. If a tensor, then the shape is (num_envs, num_joints). friction – The default joint static friction. Defaults to 0.0. If a tensor, then the shape is (num_envs, num_joints). dynamic_friction – The default joint dynamic friction. Defaults to 0.0. If a tensor, then the shape is (num_envs, num_joints). viscous_friction – The default joint viscous friction. Defaults to 0.0. If a tensor, then the shape is (num_envs, num_joints). effort_limit – The default effort limit. Defaults to infinity. If a tensor, then the shape is (num_envs, num_joints). velocity_limit – The default velocity limit. Defaults to infinity. If a tensor, then the shape is (num_envs, num_joints).


```python
is_implicit_modelis_implicit_modelis_implicit_model::: ClassVarClassVar[[[boolbool]]] === FalseFalse
```

Flag indicating if the actuator is an implicit or explicit actuator model.


If a class inherits from ImplicitActuatorImplicitActuator, then this flag should be set to TrueTrue.


```python
propertypropertyproperty joint_indicesjoint_indicesjoint_indices::: sliceslice ||| torch.Tensortorch.Tensor
```

Articulation’s joint indices that are part of the group.


> **Note** If slice(None) is returned, then the group contains all the joints in the articulation. We do this to avoid unnecessary indexing of the joints for performance reasons.


```python
propertypropertyproperty joint_namesjoint_namesjoint_names::: listlist[[[strstr]]]
```

Articulation’s joint names that are part of the group.


```python
propertypropertyproperty num_jointsnum_jointsnum_joints::: intint
```

Number of actuators in the group.


```python
resetresetreset((env_idsenv_idsenv_ids::: Sequence[int]SequenceSequence[[[intint]]]))
```

Reset the internals within the group.


**Parameters:**
 — env_ids – List of environment IDs to reset.


```python
cfgcfgcfg::: DelayedPDActuatorCfgDelayedPDActuatorCfg
```

The configuration for the actuator model.


```python
computed_effortcomputed_effortcomputed_effort::: torch.Tensortorch.Tensor
```

The computed effort for the actuator group. Shape is (num_envs, num_joints).


```python
applied_effortapplied_effortapplied_effort::: torch.Tensortorch.Tensor
```

The applied effort for the actuator group. Shape is (num_envs, num_joints).


This is the effort obtained after clipping the computed_effortcomputed_effort based on the actuator characteristics.


```python
effort_limiteffort_limiteffort_limit::: torch.Tensortorch.Tensor
```

The effort limit for the actuator group. Shape is (num_envs, num_joints).


This limit is used differently depending on the actuator type:


- **Explicit actuators**: Used for internal torque clipping within the actuator model (e.g., motor torque limits in DC motor models).

- **Implicit actuators**: Same as [effort_limit_sim](#isaaclab.actuators.RemotizedPDActuator.effort_limit_sim) (aliased for consistency).


```python
effort_limit_simeffort_limit_simeffort_limit_sim::: torch.Tensortorch.Tensor
```

The effort limit for the actuator group in the simulation. Shape is (num_envs, num_joints).


For implicit actuators, the effort_limiteffort_limit and effort_limit_simeffort_limit_sim are the same.


- **Explicit actuators**: Typically set to a large value (1.0e9) to avoid double-clipping, since the actuator model already clips efforts using [effort_limit](#isaaclab.actuators.RemotizedPDActuator.effort_limit).

- **Implicit actuators**: Same as [effort_limit](#isaaclab.actuators.RemotizedPDActuator.effort_limit) (both values are synchronized).


```python
velocity_limitvelocity_limitvelocity_limit::: torch.Tensortorch.Tensor
```

The velocity limit for the actuator group. Shape is (num_envs, num_joints).


For implicit actuators, the velocity_limitvelocity_limit and velocity_limit_simvelocity_limit_sim are the same.


```python
velocity_limit_simvelocity_limit_simvelocity_limit_sim::: torch.Tensortorch.Tensor
```

The velocity limit for the actuator group in the simulation. Shape is (num_envs, num_joints).


For implicit actuators, the velocity_limitvelocity_limit and velocity_limit_simvelocity_limit_sim are the same.


```python
stiffnessstiffnessstiffness::: torch.Tensortorch.Tensor
```

The stiffness (P gain) of the PD controller. Shape is (num_envs, num_joints).


```python
dampingdampingdamping::: torch.Tensortorch.Tensor
```

The damping (D gain) of the PD controller. Shape is (num_envs, num_joints).


```python
armaturearmaturearmature::: torch.Tensortorch.Tensor
```

The armature of the actuator joints. Shape is (num_envs, num_joints).


```python
frictionfrictionfriction::: torch.Tensortorch.Tensor
```

The joint static friction of the actuator joints. Shape is (num_envs, num_joints).


```python
dynamic_frictiondynamic_frictiondynamic_friction::: torch.Tensortorch.Tensor
```

The joint dynamic friction of the actuator joints. Shape is (num_envs, num_joints).


```python
viscous_frictionviscous_frictionviscous_friction::: torch.Tensortorch.Tensor
```

The joint viscous friction of the actuator joints. Shape is (num_envs, num_joints).


```python
computecomputecompute((control_actioncontrol_actioncontrol_action::: ArticulationActionsArticulationActionsArticulationActions, joint_posjoint_posjoint_pos::: torch.Tensortorch.Tensortorch.Tensor, joint_veljoint_veljoint_vel::: torch.Tensortorch.Tensortorch.Tensor)) → ArticulationActions→→ ArticulationActionsArticulationActionsArticulationActions[source][source][source]
```

Process the actuator group actions and compute the articulation actions.


It computes the articulation actions based on the actuator model type


**Parameters:**
 — control_action – The joint action instance comprising of the desired joint positions, joint velocities and (feed-forward) joint efforts. joint_pos – The current joint positions of the joints in the group. Shape is (num_envs, num_joints). joint_vel – The current joint velocities of the joints in the group. Shape is (num_envs, num_joints).


**Returns:**
 — The computed desired joint positions, joint velocities and joint efforts.


```python
classclassclass isaaclab.actuators.isaaclab.actuators.isaaclab.actuators.RemotizedPDActuatorCfgRemotizedPDActuatorCfgRemotizedPDActuatorCfg[source][source][source]
```

Bases: DelayedPDActuatorCfgDelayedPDActuatorCfg


Configuration for a remotized PD actuator.


> **Note** The torque output limits for this actuator is derived from a linear interpolation of a lookup table in joint_parameter_lookupjoint_parameter_lookup. This table describes the relationship between joint angles and the output torques.


Attributes:


joint_names_exprjoint_names_expr Articulation's joint names that are part of the group. effort_limiteffort_limit Force/Torque limit of the joints in the group. velocity_limitvelocity_limit Velocity limit of the joints in the group. effort_limit_simeffort_limit_sim Effort limit of the joints in the group applied to the simulation physics solver. velocity_limit_simvelocity_limit_sim Velocity limit of the joints in the group applied to the simulation physics solver. stiffnessstiffness Stiffness gains (also known as p-gain) of the joints in the group. dampingdamping Damping gains (also known as d-gain) of the joints in the group. armaturearmature Armature of the joints in the group. frictionfriction The static friction coefficient of the joints in the group. dynamic_frictiondynamic_friction The dynamic friction coefficient of the joints in the group. viscous_frictionviscous_friction The viscous friction coefficient of the joints in the group. min_delaymin_delay Minimum number of physics time-steps with which the actuator command may be delayed. max_delaymax_delay Maximum number of physics time-steps with which the actuator command may be delayed. joint_parameter_lookupjoint_parameter_lookup Joint parameter lookup table.


```python
joint_names_exprjoint_names_exprjoint_names_expr::: listlist[[[strstr]]]
```

Articulation’s joint names that are part of the group.


> **Note** This can be a list of joint names or a list of regex expressions (e.g. “.*”).


```python
effort_limiteffort_limiteffort_limit::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Force/Torque limit of the joints in the group. Defaults to None.


This limit is used to clip the computed torque sent to the simulation. If None, the limit is set to the value specified in the USD joint prim.


> **Attention** The effort_limit_simeffort_limit_sim attribute should be used to set the effort limit for the simulation physics solver. The effort_limiteffort_limit attribute is used for clipping the effort output of the actuator model only in the case of explicit actuators, such as the IdealPDActuatorIdealPDActuator.


> **Note** For implicit actuators, the attributes effort_limiteffort_limit and effort_limit_simeffort_limit_sim are equivalent. However, we suggest using the effort_limit_simeffort_limit_sim attribute because it is more intuitive.


```python
velocity_limitvelocity_limitvelocity_limit::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Velocity limit of the joints in the group. Defaults to None.


This limit is used by the actuator model. If None, the limit is set to the value specified in the USD joint prim.


> **Attention** The velocity_limit_simvelocity_limit_sim attribute should be used to set the velocity limit for the simulation physics solver. The velocity_limitvelocity_limit attribute is used for clipping the effort output of the actuator model only in the case of explicit actuators, such as the IdealPDActuatorIdealPDActuator.


> **Note** For implicit actuators, the attribute velocity_limitvelocity_limit is not used. This is to stay backwards compatible with previous versions of the Isaac Lab, where this parameter was unused since PhysX did not support setting the velocity limit for the joints using the PhysX Tensor API.


```python
effort_limit_simeffort_limit_simeffort_limit_sim::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Effort limit of the joints in the group applied to the simulation physics solver. Defaults to None.


The effort limit is used to constrain the computed joint efforts in the physics engine. If the computed effort exceeds this limit, the physics engine will clip the effort to this value.


Since explicit actuators (e.g. DC motor), compute and clip the effort in the actuator model, this limit is by default set to a large value to prevent the physics engine from any additional clipping. However, at times, it may be necessary to set this limit to a smaller value as a safety measure.


If None, the limit is resolved based on the type of actuator model:


- For implicit actuators, the limit is set to the value specified in the USD joint prim.

- For explicit actuators, the limit is set to 1.0e9.


```python
velocity_limit_simvelocity_limit_simvelocity_limit_sim::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Velocity limit of the joints in the group applied to the simulation physics solver. Defaults to None.


The velocity limit is used to constrain the joint velocities in the physics engine. The joint will only be able to reach this velocity if the joint’s effort limit is sufficiently large. If the joint is moving faster than this velocity, the physics engine will actually try to brake the joint to reach this velocity.


If None, the limit is set to the value specified in the USD joint prim for both implicit and explicit actuators.


> **Tip** If the velocity limit is too tight, the physics engine may have trouble converging to a solution. In such cases, we recommend either keeping this value sufficiently large or tuning the stiffness and damping parameters of the joint to ensure the limits are not violated.


```python
stiffnessstiffnessstiffness::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Stiffness gains (also known as p-gain) of the joints in the group.


The behavior of the stiffness is different for implicit and explicit actuators. For implicit actuators, the stiffness gets set into the physics engine directly. For explicit actuators, the stiffness is used by the actuator model to compute the joint efforts.


If None, the stiffness is set to the value from the USD joint prim.


```python
dampingdampingdamping::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Damping gains (also known as d-gain) of the joints in the group.


The behavior of the damping is different for implicit and explicit actuators. For implicit actuators, the damping gets set into the physics engine directly. For explicit actuators, the damping gain is used by the actuator model to compute the joint efforts.


If None, the damping is set to the value from the USD joint prim.


```python
armaturearmaturearmature::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Armature of the joints in the group. Defaults to None.


The armature is directly added to the corresponding joint-space inertia. It helps improve the simulation stability by reducing the joint velocities.


It is a physics engine solver parameter that gets set into the simulation.


If None, the armature is set to the value from the USD joint prim.


```python
frictionfrictionfriction::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

The static friction coefficient of the joints in the group. Defaults to None.


The joint static friction is a unitless quantity. It relates the magnitude of the spatial force transmitted from the parent body to the child body to the maximal static friction force that may be applied by the solver to resist the joint motion.


Mathematically, this means that: \(F_{resist} \leq \mu F_{spatial}\), where \(F_{resist}\) is the resisting force applied by the solver and \(F_{spatial}\) is the spatial force transmitted from the parent body to the child body. The simulated static friction effect is therefore similar to static and Coulomb static friction.


If None, the joint static friction is set to the value from the USD joint prim.


Note: In Isaac Sim 4.5, this parameter is modeled as a coefficient. In Isaac Sim 5.0 and later, it is modeled as an effort (torque or force).


```python
dynamic_frictiondynamic_frictiondynamic_friction::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

The dynamic friction coefficient of the joints in the group. Defaults to None.


Note: In Isaac Sim 4.5, this parameter is modeled as a coefficient. In Isaac Sim 5.0 and later, it is modeled as an effort (torque or force).


```python
viscous_frictionviscous_frictionviscous_friction::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

The viscous friction coefficient of the joints in the group. Defaults to None.


```python
min_delaymin_delaymin_delay::: intint
```

Minimum number of physics time-steps with which the actuator command may be delayed. Defaults to 0.


```python
max_delaymax_delaymax_delay::: intint
```

Maximum number of physics time-steps with which the actuator command may be delayed. Defaults to 0.


```python
joint_parameter_lookupjoint_parameter_lookupjoint_parameter_lookup::: listlist[[[listlist[[[floatfloat]]]]]]
```

Joint parameter lookup table. Shape is (num_lookup_points, 3).


This tensor describes the relationship between the joint angle (rad), the transmission ratio (in/out), and the output torque (N*m). The table is used to interpolate the output torque based on the joint angle.


## MLP Network Actuator


```python
classclassclass isaaclab.actuators.isaaclab.actuators.isaaclab.actuators.ActuatorNetMLPActuatorNetMLPActuatorNetMLP[source][source][source]
```

Bases: DCMotorDCMotor


Actuator model based on multi-layer perceptron and joint history.


Many times the analytical model is not sufficient to capture the actuator dynamics, the delay in the actuator response, or the non-linearities in the actuator. In these cases, a neural network model can be used to approximate the actuator dynamics. This model is trained using data collected from the physical actuator and maps the joint state and the desired joint command to the produced torque by the actuator.


This class implements the learned model as a neural network based on the work from Hwangbo et al. [HLD+19HLD+19]. The class stores the history of the joint positions errors and velocities which are used to provide input to the neural network. The model is loaded as a TorchScript.


> **Note** Only the desired joint positions are used as inputs to the network.


Attributes:


cfgcfg The configuration of the actuator model. is_implicit_modelis_implicit_model Flag indicating if the actuator is an implicit or explicit actuator model. joint_indicesjoint_indices Articulation's joint indices that are part of the group. joint_namesjoint_names Articulation's joint names that are part of the group. num_jointsnum_joints Number of actuators in the group. computed_effortcomputed_effort The computed effort for the actuator group. applied_effortapplied_effort The applied effort for the actuator group. effort_limiteffort_limit The effort limit for the actuator group. effort_limit_simeffort_limit_sim The effort limit for the actuator group in the simulation. velocity_limitvelocity_limit The velocity limit for the actuator group. velocity_limit_simvelocity_limit_sim The velocity limit for the actuator group in the simulation. stiffnessstiffness The stiffness (P gain) of the PD controller. dampingdamping The damping (D gain) of the PD controller. armaturearmature The armature of the actuator joints. frictionfriction The joint static friction of the actuator joints. dynamic_frictiondynamic_friction The joint dynamic friction of the actuator joints. viscous_frictionviscous_friction The joint viscous friction of the actuator joints.


Methods:


__init____init__(cfg, *args, **kwargs) Initialize the actuator. resetreset(env_ids) Reset the internals within the group. computecompute(control_action, joint_pos, joint_vel) Process the actuator group actions and compute the articulation actions.


```python
cfgcfgcfg::: ActuatorNetMLPCfgActuatorNetMLPCfg
```

The configuration of the actuator model.


```python
__init____init____init__((cfgcfgcfg::: ActuatorNetMLPCfgActuatorNetMLPCfgActuatorNetMLPCfg, ***argsargsargs, ******kwargskwargskwargs))[source][source][source]
```

Initialize the actuator.


The actuator parameters are parsed from the configuration and stored as buffers. If the parameters are not specified in the configuration, then their values provided in the constructor are used.


> **Note** The values in the constructor are typically obtained through the USD values passed from the PhysX API calls corresponding to the joints in the actuator model; these values serve as default values if the parameters are not specified in the cfg.


**Parameters:**
 — cfg – The configuration of the actuator model. joint_names – The joint names in the articulation. joint_ids – The joint indices in the articulation. If slice(None), then all the joints in the articulation are part of the group. num_envs – Number of articulations in the view. device – Device used for processing. stiffness – The default joint stiffness (P gain). Defaults to 0.0. If a tensor, then the shape is (num_envs, num_joints). damping – The default joint damping (D gain). Defaults to 0.0. If a tensor, then the shape is (num_envs, num_joints). armature – The default joint armature. Defaults to 0.0. If a tensor, then the shape is (num_envs, num_joints). friction – The default joint static friction. Defaults to 0.0. If a tensor, then the shape is (num_envs, num_joints). dynamic_friction – The default joint dynamic friction. Defaults to 0.0. If a tensor, then the shape is (num_envs, num_joints). viscous_friction – The default joint viscous friction. Defaults to 0.0. If a tensor, then the shape is (num_envs, num_joints). effort_limit – The default effort limit. Defaults to infinity. If a tensor, then the shape is (num_envs, num_joints). velocity_limit – The default velocity limit. Defaults to infinity. If a tensor, then the shape is (num_envs, num_joints).


```python
is_implicit_modelis_implicit_modelis_implicit_model::: ClassVarClassVar[[[boolbool]]] === FalseFalse
```

Flag indicating if the actuator is an implicit or explicit actuator model.


If a class inherits from ImplicitActuatorImplicitActuator, then this flag should be set to TrueTrue.


```python
propertypropertyproperty joint_indicesjoint_indicesjoint_indices::: sliceslice ||| torch.Tensortorch.Tensor
```

Articulation’s joint indices that are part of the group.


> **Note** If slice(None) is returned, then the group contains all the joints in the articulation. We do this to avoid unnecessary indexing of the joints for performance reasons.


```python
propertypropertyproperty joint_namesjoint_namesjoint_names::: listlist[[[strstr]]]
```

Articulation’s joint names that are part of the group.


```python
propertypropertyproperty num_jointsnum_jointsnum_joints::: intint
```

Number of actuators in the group.


```python
resetresetreset((env_idsenv_idsenv_ids::: Sequence[int]SequenceSequence[[[intint]]]))[source][source][source]
```

Reset the internals within the group.


**Parameters:**
 — env_ids – List of environment IDs to reset.


```python
computed_effortcomputed_effortcomputed_effort::: torch.Tensortorch.Tensor
```

The computed effort for the actuator group. Shape is (num_envs, num_joints).


```python
applied_effortapplied_effortapplied_effort::: torch.Tensortorch.Tensor
```

The applied effort for the actuator group. Shape is (num_envs, num_joints).


This is the effort obtained after clipping the computed_effortcomputed_effort based on the actuator characteristics.


```python
effort_limiteffort_limiteffort_limit::: torch.Tensortorch.Tensor
```

The effort limit for the actuator group. Shape is (num_envs, num_joints).


This limit is used differently depending on the actuator type:


- **Explicit actuators**: Used for internal torque clipping within the actuator model (e.g., motor torque limits in DC motor models).

- **Implicit actuators**: Same as [effort_limit_sim](#isaaclab.actuators.ActuatorNetMLP.effort_limit_sim) (aliased for consistency).


```python
effort_limit_simeffort_limit_simeffort_limit_sim::: torch.Tensortorch.Tensor
```

The effort limit for the actuator group in the simulation. Shape is (num_envs, num_joints).


For implicit actuators, the effort_limiteffort_limit and effort_limit_simeffort_limit_sim are the same.


- **Explicit actuators**: Typically set to a large value (1.0e9) to avoid double-clipping, since the actuator model already clips efforts using [effort_limit](#isaaclab.actuators.ActuatorNetMLP.effort_limit).

- **Implicit actuators**: Same as [effort_limit](#isaaclab.actuators.ActuatorNetMLP.effort_limit) (both values are synchronized).


```python
velocity_limitvelocity_limitvelocity_limit::: torch.Tensortorch.Tensor
```

The velocity limit for the actuator group. Shape is (num_envs, num_joints).


For implicit actuators, the velocity_limitvelocity_limit and velocity_limit_simvelocity_limit_sim are the same.


```python
velocity_limit_simvelocity_limit_simvelocity_limit_sim::: torch.Tensortorch.Tensor
```

The velocity limit for the actuator group in the simulation. Shape is (num_envs, num_joints).


For implicit actuators, the velocity_limitvelocity_limit and velocity_limit_simvelocity_limit_sim are the same.


```python
stiffnessstiffnessstiffness::: torch.Tensortorch.Tensor
```

The stiffness (P gain) of the PD controller. Shape is (num_envs, num_joints).


```python
dampingdampingdamping::: torch.Tensortorch.Tensor
```

The damping (D gain) of the PD controller. Shape is (num_envs, num_joints).


```python
armaturearmaturearmature::: torch.Tensortorch.Tensor
```

The armature of the actuator joints. Shape is (num_envs, num_joints).


```python
frictionfrictionfriction::: torch.Tensortorch.Tensor
```

The joint static friction of the actuator joints. Shape is (num_envs, num_joints).


```python
dynamic_frictiondynamic_frictiondynamic_friction::: torch.Tensortorch.Tensor
```

The joint dynamic friction of the actuator joints. Shape is (num_envs, num_joints).


```python
viscous_frictionviscous_frictionviscous_friction::: torch.Tensortorch.Tensor
```

The joint viscous friction of the actuator joints. Shape is (num_envs, num_joints).


```python
computecomputecompute((control_actioncontrol_actioncontrol_action::: ArticulationActionsArticulationActionsArticulationActions, joint_posjoint_posjoint_pos::: torch.Tensortorch.Tensortorch.Tensor, joint_veljoint_veljoint_vel::: torch.Tensortorch.Tensortorch.Tensor)) → ArticulationActions→→ ArticulationActionsArticulationActionsArticulationActions[source][source][source]
```

Process the actuator group actions and compute the articulation actions.


It computes the articulation actions based on the actuator model type


**Parameters:**
 — control_action – The joint action instance comprising of the desired joint positions, joint velocities and (feed-forward) joint efforts. joint_pos – The current joint positions of the joints in the group. Shape is (num_envs, num_joints). joint_vel – The current joint velocities of the joints in the group. Shape is (num_envs, num_joints).


**Returns:**
 — The computed desired joint positions, joint velocities and joint efforts.


```python
classclassclass isaaclab.actuators.isaaclab.actuators.isaaclab.actuators.ActuatorNetMLPCfgActuatorNetMLPCfgActuatorNetMLPCfg[source][source][source]
```

Bases: DCMotorCfgDCMotorCfg


Configuration for MLP-based actuator model.


Attributes:


stiffnessstiffness Stiffness gains (also known as p-gain) of the joints in the group. dampingdamping Damping gains (also known as d-gain) of the joints in the group. network_filenetwork_file Path to the file containing network weights. pos_scalepos_scale Scaling of the joint position errors input to the network. joint_names_exprjoint_names_expr Articulation's joint names that are part of the group. effort_limiteffort_limit Force/Torque limit of the joints in the group. velocity_limitvelocity_limit Velocity limit of the joints in the group. effort_limit_simeffort_limit_sim Effort limit of the joints in the group applied to the simulation physics solver. velocity_limit_simvelocity_limit_sim Velocity limit of the joints in the group applied to the simulation physics solver. armaturearmature Armature of the joints in the group. frictionfriction The static friction coefficient of the joints in the group. dynamic_frictiondynamic_friction The dynamic friction coefficient of the joints in the group. viscous_frictionviscous_friction The viscous friction coefficient of the joints in the group. saturation_effortsaturation_effort Peak motor force/torque of the electric DC motor (in N-m). vel_scalevel_scale Scaling of the joint velocities input to the network. torque_scaletorque_scale Scaling of the joint efforts output from the network. input_orderinput_order Order of the inputs to the network. input_idxinput_idx Indices of the actuator history buffer passed as inputs to the network.


```python
stiffnessstiffnessstiffness::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Stiffness gains (also known as p-gain) of the joints in the group.


The behavior of the stiffness is different for implicit and explicit actuators. For implicit actuators, the stiffness gets set into the physics engine directly. For explicit actuators, the stiffness is used by the actuator model to compute the joint efforts.


If None, the stiffness is set to the value from the USD joint prim.


```python
dampingdampingdamping::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Damping gains (also known as d-gain) of the joints in the group.


The behavior of the damping is different for implicit and explicit actuators. For implicit actuators, the damping gets set into the physics engine directly. For explicit actuators, the damping gain is used by the actuator model to compute the joint efforts.


If None, the damping is set to the value from the USD joint prim.


```python
network_filenetwork_filenetwork_file::: strstr
```

Path to the file containing network weights.


```python
pos_scalepos_scalepos_scale::: floatfloat
```

Scaling of the joint position errors input to the network.


```python
joint_names_exprjoint_names_exprjoint_names_expr::: listlist[[[strstr]]]
```

Articulation’s joint names that are part of the group.


> **Note** This can be a list of joint names or a list of regex expressions (e.g. “.*”).


```python
effort_limiteffort_limiteffort_limit::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Force/Torque limit of the joints in the group. Defaults to None.


This limit is used to clip the computed torque sent to the simulation. If None, the limit is set to the value specified in the USD joint prim.


> **Attention** The effort_limit_simeffort_limit_sim attribute should be used to set the effort limit for the simulation physics solver. The effort_limiteffort_limit attribute is used for clipping the effort output of the actuator model only in the case of explicit actuators, such as the IdealPDActuatorIdealPDActuator.


> **Note** For implicit actuators, the attributes effort_limiteffort_limit and effort_limit_simeffort_limit_sim are equivalent. However, we suggest using the effort_limit_simeffort_limit_sim attribute because it is more intuitive.


```python
velocity_limitvelocity_limitvelocity_limit::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Velocity limit of the joints in the group. Defaults to None.


This limit is used by the actuator model. If None, the limit is set to the value specified in the USD joint prim.


> **Attention** The velocity_limit_simvelocity_limit_sim attribute should be used to set the velocity limit for the simulation physics solver. The velocity_limitvelocity_limit attribute is used for clipping the effort output of the actuator model only in the case of explicit actuators, such as the IdealPDActuatorIdealPDActuator.


> **Note** For implicit actuators, the attribute velocity_limitvelocity_limit is not used. This is to stay backwards compatible with previous versions of the Isaac Lab, where this parameter was unused since PhysX did not support setting the velocity limit for the joints using the PhysX Tensor API.


```python
effort_limit_simeffort_limit_simeffort_limit_sim::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Effort limit of the joints in the group applied to the simulation physics solver. Defaults to None.


The effort limit is used to constrain the computed joint efforts in the physics engine. If the computed effort exceeds this limit, the physics engine will clip the effort to this value.


Since explicit actuators (e.g. DC motor), compute and clip the effort in the actuator model, this limit is by default set to a large value to prevent the physics engine from any additional clipping. However, at times, it may be necessary to set this limit to a smaller value as a safety measure.


If None, the limit is resolved based on the type of actuator model:


- For implicit actuators, the limit is set to the value specified in the USD joint prim.

- For explicit actuators, the limit is set to 1.0e9.


```python
velocity_limit_simvelocity_limit_simvelocity_limit_sim::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Velocity limit of the joints in the group applied to the simulation physics solver. Defaults to None.


The velocity limit is used to constrain the joint velocities in the physics engine. The joint will only be able to reach this velocity if the joint’s effort limit is sufficiently large. If the joint is moving faster than this velocity, the physics engine will actually try to brake the joint to reach this velocity.


If None, the limit is set to the value specified in the USD joint prim for both implicit and explicit actuators.


> **Tip** If the velocity limit is too tight, the physics engine may have trouble converging to a solution. In such cases, we recommend either keeping this value sufficiently large or tuning the stiffness and damping parameters of the joint to ensure the limits are not violated.


```python
armaturearmaturearmature::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Armature of the joints in the group. Defaults to None.


The armature is directly added to the corresponding joint-space inertia. It helps improve the simulation stability by reducing the joint velocities.


It is a physics engine solver parameter that gets set into the simulation.


If None, the armature is set to the value from the USD joint prim.


```python
frictionfrictionfriction::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

The static friction coefficient of the joints in the group. Defaults to None.


The joint static friction is a unitless quantity. It relates the magnitude of the spatial force transmitted from the parent body to the child body to the maximal static friction force that may be applied by the solver to resist the joint motion.


Mathematically, this means that: \(F_{resist} \leq \mu F_{spatial}\), where \(F_{resist}\) is the resisting force applied by the solver and \(F_{spatial}\) is the spatial force transmitted from the parent body to the child body. The simulated static friction effect is therefore similar to static and Coulomb static friction.


If None, the joint static friction is set to the value from the USD joint prim.


Note: In Isaac Sim 4.5, this parameter is modeled as a coefficient. In Isaac Sim 5.0 and later, it is modeled as an effort (torque or force).


```python
dynamic_frictiondynamic_frictiondynamic_friction::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

The dynamic friction coefficient of the joints in the group. Defaults to None.


Note: In Isaac Sim 4.5, this parameter is modeled as a coefficient. In Isaac Sim 5.0 and later, it is modeled as an effort (torque or force).


```python
viscous_frictionviscous_frictionviscous_friction::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

The viscous friction coefficient of the joints in the group. Defaults to None.


```python
saturation_effortsaturation_effortsaturation_effort::: floatfloat
```

Peak motor force/torque of the electric DC motor (in N-m).


```python
vel_scalevel_scalevel_scale::: floatfloat
```

Scaling of the joint velocities input to the network.


```python
torque_scaletorque_scaletorque_scale::: floatfloat
```

Scaling of the joint efforts output from the network.


```python
input_orderinput_orderinput_order::: LiteralLiteral[[['pos_vel''pos_vel''pos_vel',,, 'vel_pos''vel_pos''vel_pos']]]
```

Order of the inputs to the network.


The order can be one of the following:


- `"pos_vel"`: joint position errors followed by joint velocities

- `"vel_pos"`: joint velocities followed by joint position errors


```python
input_idxinput_idxinput_idx::: IterableIterable[[[intint]]]
```

Indices of the actuator history buffer passed as inputs to the network.


The index 0 corresponds to current time-step, while n corresponds to n-th time-step in the past. The allocated history length is max(input_idx) + 1.


## LSTM Network Actuator


```python
classclassclass isaaclab.actuators.isaaclab.actuators.isaaclab.actuators.ActuatorNetLSTMActuatorNetLSTMActuatorNetLSTM[source][source][source]
```

Bases: DCMotorDCMotor


Actuator model based on recurrent neural network (LSTM).


Unlike the MLP implementation Hwangbo et al. [HLD+19HLD+19], this class implements the learned model as a temporal neural network (LSTM) based on the work from Rudin et al. [RHRH22RHRH22]. This removes the need of storing a history as the hidden states of the recurrent network captures the history.


> **Note** Only the desired joint positions are used as inputs to the network.


Attributes:


cfgcfg The configuration of the actuator model. is_implicit_modelis_implicit_model Flag indicating if the actuator is an implicit or explicit actuator model. joint_indicesjoint_indices Articulation's joint indices that are part of the group. joint_namesjoint_names Articulation's joint names that are part of the group. num_jointsnum_joints Number of actuators in the group. computed_effortcomputed_effort The computed effort for the actuator group. applied_effortapplied_effort The applied effort for the actuator group. effort_limiteffort_limit The effort limit for the actuator group. effort_limit_simeffort_limit_sim The effort limit for the actuator group in the simulation. velocity_limitvelocity_limit The velocity limit for the actuator group. velocity_limit_simvelocity_limit_sim The velocity limit for the actuator group in the simulation. stiffnessstiffness The stiffness (P gain) of the PD controller. dampingdamping The damping (D gain) of the PD controller. armaturearmature The armature of the actuator joints. frictionfriction The joint static friction of the actuator joints. dynamic_frictiondynamic_friction The joint dynamic friction of the actuator joints. viscous_frictionviscous_friction The joint viscous friction of the actuator joints.


Methods:


__init____init__(cfg, *args, **kwargs) Initialize the actuator. resetreset(env_ids) Reset the internals within the group. computecompute(control_action, joint_pos, joint_vel) Process the actuator group actions and compute the articulation actions.


```python
cfgcfgcfg::: ActuatorNetLSTMCfgActuatorNetLSTMCfg
```

The configuration of the actuator model.


```python
__init____init____init__((cfgcfgcfg::: ActuatorNetLSTMCfgActuatorNetLSTMCfgActuatorNetLSTMCfg, ***argsargsargs, ******kwargskwargskwargs))[source][source][source]
```

Initialize the actuator.


The actuator parameters are parsed from the configuration and stored as buffers. If the parameters are not specified in the configuration, then their values provided in the constructor are used.


> **Note** The values in the constructor are typically obtained through the USD values passed from the PhysX API calls corresponding to the joints in the actuator model; these values serve as default values if the parameters are not specified in the cfg.


**Parameters:**
 — cfg – The configuration of the actuator model. joint_names – The joint names in the articulation. joint_ids – The joint indices in the articulation. If slice(None), then all the joints in the articulation are part of the group. num_envs – Number of articulations in the view. device – Device used for processing. stiffness – The default joint stiffness (P gain). Defaults to 0.0. If a tensor, then the shape is (num_envs, num_joints). damping – The default joint damping (D gain). Defaults to 0.0. If a tensor, then the shape is (num_envs, num_joints). armature – The default joint armature. Defaults to 0.0. If a tensor, then the shape is (num_envs, num_joints). friction – The default joint static friction. Defaults to 0.0. If a tensor, then the shape is (num_envs, num_joints). dynamic_friction – The default joint dynamic friction. Defaults to 0.0. If a tensor, then the shape is (num_envs, num_joints). viscous_friction – The default joint viscous friction. Defaults to 0.0. If a tensor, then the shape is (num_envs, num_joints). effort_limit – The default effort limit. Defaults to infinity. If a tensor, then the shape is (num_envs, num_joints). velocity_limit – The default velocity limit. Defaults to infinity. If a tensor, then the shape is (num_envs, num_joints).


```python
resetresetreset((env_idsenv_idsenv_ids::: Sequence[int]SequenceSequence[[[intint]]]))[source][source][source]
```

Reset the internals within the group.


**Parameters:**
 — env_ids – List of environment IDs to reset.


```python
computecomputecompute((control_actioncontrol_actioncontrol_action::: ArticulationActionsArticulationActionsArticulationActions, joint_posjoint_posjoint_pos::: torch.Tensortorch.Tensortorch.Tensor, joint_veljoint_veljoint_vel::: torch.Tensortorch.Tensortorch.Tensor)) → ArticulationActions→→ ArticulationActionsArticulationActionsArticulationActions[source][source][source]
```

Process the actuator group actions and compute the articulation actions.


It computes the articulation actions based on the actuator model type


**Parameters:**
 — control_action – The joint action instance comprising of the desired joint positions, joint velocities and (feed-forward) joint efforts. joint_pos – The current joint positions of the joints in the group. Shape is (num_envs, num_joints). joint_vel – The current joint velocities of the joints in the group. Shape is (num_envs, num_joints).


**Returns:**
 — The computed desired joint positions, joint velocities and joint efforts.


```python
is_implicit_modelis_implicit_modelis_implicit_model::: ClassVarClassVar[[[boolbool]]] === FalseFalse
```

Flag indicating if the actuator is an implicit or explicit actuator model.


If a class inherits from ImplicitActuatorImplicitActuator, then this flag should be set to TrueTrue.


```python
propertypropertyproperty joint_indicesjoint_indicesjoint_indices::: sliceslice ||| torch.Tensortorch.Tensor
```

Articulation’s joint indices that are part of the group.


> **Note** If slice(None) is returned, then the group contains all the joints in the articulation. We do this to avoid unnecessary indexing of the joints for performance reasons.


```python
propertypropertyproperty joint_namesjoint_namesjoint_names::: listlist[[[strstr]]]
```

Articulation’s joint names that are part of the group.


```python
propertypropertyproperty num_jointsnum_jointsnum_joints::: intint
```

Number of actuators in the group.


```python
computed_effortcomputed_effortcomputed_effort::: torch.Tensortorch.Tensor
```

The computed effort for the actuator group. Shape is (num_envs, num_joints).


```python
applied_effortapplied_effortapplied_effort::: torch.Tensortorch.Tensor
```

The applied effort for the actuator group. Shape is (num_envs, num_joints).


This is the effort obtained after clipping the computed_effortcomputed_effort based on the actuator characteristics.


```python
effort_limiteffort_limiteffort_limit::: torch.Tensortorch.Tensor
```

The effort limit for the actuator group. Shape is (num_envs, num_joints).


This limit is used differently depending on the actuator type:


- **Explicit actuators**: Used for internal torque clipping within the actuator model (e.g., motor torque limits in DC motor models).

- **Implicit actuators**: Same as [effort_limit_sim](#isaaclab.actuators.ActuatorNetLSTM.effort_limit_sim) (aliased for consistency).


```python
effort_limit_simeffort_limit_simeffort_limit_sim::: torch.Tensortorch.Tensor
```

The effort limit for the actuator group in the simulation. Shape is (num_envs, num_joints).


For implicit actuators, the effort_limiteffort_limit and effort_limit_simeffort_limit_sim are the same.


- **Explicit actuators**: Typically set to a large value (1.0e9) to avoid double-clipping, since the actuator model already clips efforts using [effort_limit](#isaaclab.actuators.ActuatorNetLSTM.effort_limit).

- **Implicit actuators**: Same as [effort_limit](#isaaclab.actuators.ActuatorNetLSTM.effort_limit) (both values are synchronized).


```python
velocity_limitvelocity_limitvelocity_limit::: torch.Tensortorch.Tensor
```

The velocity limit for the actuator group. Shape is (num_envs, num_joints).


For implicit actuators, the velocity_limitvelocity_limit and velocity_limit_simvelocity_limit_sim are the same.


```python
velocity_limit_simvelocity_limit_simvelocity_limit_sim::: torch.Tensortorch.Tensor
```

The velocity limit for the actuator group in the simulation. Shape is (num_envs, num_joints).


For implicit actuators, the velocity_limitvelocity_limit and velocity_limit_simvelocity_limit_sim are the same.


```python
stiffnessstiffnessstiffness::: torch.Tensortorch.Tensor
```

The stiffness (P gain) of the PD controller. Shape is (num_envs, num_joints).


```python
dampingdampingdamping::: torch.Tensortorch.Tensor
```

The damping (D gain) of the PD controller. Shape is (num_envs, num_joints).


```python
armaturearmaturearmature::: torch.Tensortorch.Tensor
```

The armature of the actuator joints. Shape is (num_envs, num_joints).


```python
frictionfrictionfriction::: torch.Tensortorch.Tensor
```

The joint static friction of the actuator joints. Shape is (num_envs, num_joints).


```python
dynamic_frictiondynamic_frictiondynamic_friction::: torch.Tensortorch.Tensor
```

The joint dynamic friction of the actuator joints. Shape is (num_envs, num_joints).


```python
viscous_frictionviscous_frictionviscous_friction::: torch.Tensortorch.Tensor
```

The joint viscous friction of the actuator joints. Shape is (num_envs, num_joints).


```python
classclassclass isaaclab.actuators.isaaclab.actuators.isaaclab.actuators.ActuatorNetLSTMCfgActuatorNetLSTMCfgActuatorNetLSTMCfg[source][source][source]
```

Bases: DCMotorCfgDCMotorCfg


Configuration for LSTM-based actuator model.


Attributes:


stiffnessstiffness Stiffness gains (also known as p-gain) of the joints in the group. dampingdamping Damping gains (also known as d-gain) of the joints in the group. network_filenetwork_file Path to the file containing network weights. joint_names_exprjoint_names_expr Articulation's joint names that are part of the group. effort_limiteffort_limit Force/Torque limit of the joints in the group. velocity_limitvelocity_limit Velocity limit of the joints in the group. effort_limit_simeffort_limit_sim Effort limit of the joints in the group applied to the simulation physics solver. velocity_limit_simvelocity_limit_sim Velocity limit of the joints in the group applied to the simulation physics solver. armaturearmature Armature of the joints in the group. frictionfriction The static friction coefficient of the joints in the group. dynamic_frictiondynamic_friction The dynamic friction coefficient of the joints in the group. viscous_frictionviscous_friction The viscous friction coefficient of the joints in the group. saturation_effortsaturation_effort Peak motor force/torque of the electric DC motor (in N-m).


```python
stiffnessstiffnessstiffness::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Stiffness gains (also known as p-gain) of the joints in the group.


The behavior of the stiffness is different for implicit and explicit actuators. For implicit actuators, the stiffness gets set into the physics engine directly. For explicit actuators, the stiffness is used by the actuator model to compute the joint efforts.


If None, the stiffness is set to the value from the USD joint prim.


```python
dampingdampingdamping::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Damping gains (also known as d-gain) of the joints in the group.


The behavior of the damping is different for implicit and explicit actuators. For implicit actuators, the damping gets set into the physics engine directly. For explicit actuators, the damping gain is used by the actuator model to compute the joint efforts.


If None, the damping is set to the value from the USD joint prim.


```python
network_filenetwork_filenetwork_file::: strstr
```

Path to the file containing network weights.


```python
joint_names_exprjoint_names_exprjoint_names_expr::: listlist[[[strstr]]]
```

Articulation’s joint names that are part of the group.


> **Note** This can be a list of joint names or a list of regex expressions (e.g. “.*”).


```python
effort_limiteffort_limiteffort_limit::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Force/Torque limit of the joints in the group. Defaults to None.


This limit is used to clip the computed torque sent to the simulation. If None, the limit is set to the value specified in the USD joint prim.


> **Attention** The effort_limit_simeffort_limit_sim attribute should be used to set the effort limit for the simulation physics solver. The effort_limiteffort_limit attribute is used for clipping the effort output of the actuator model only in the case of explicit actuators, such as the IdealPDActuatorIdealPDActuator.


> **Note** For implicit actuators, the attributes effort_limiteffort_limit and effort_limit_simeffort_limit_sim are equivalent. However, we suggest using the effort_limit_simeffort_limit_sim attribute because it is more intuitive.


```python
velocity_limitvelocity_limitvelocity_limit::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Velocity limit of the joints in the group. Defaults to None.


This limit is used by the actuator model. If None, the limit is set to the value specified in the USD joint prim.


> **Attention** The velocity_limit_simvelocity_limit_sim attribute should be used to set the velocity limit for the simulation physics solver. The velocity_limitvelocity_limit attribute is used for clipping the effort output of the actuator model only in the case of explicit actuators, such as the IdealPDActuatorIdealPDActuator.


> **Note** For implicit actuators, the attribute velocity_limitvelocity_limit is not used. This is to stay backwards compatible with previous versions of the Isaac Lab, where this parameter was unused since PhysX did not support setting the velocity limit for the joints using the PhysX Tensor API.


```python
effort_limit_simeffort_limit_simeffort_limit_sim::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Effort limit of the joints in the group applied to the simulation physics solver. Defaults to None.


The effort limit is used to constrain the computed joint efforts in the physics engine. If the computed effort exceeds this limit, the physics engine will clip the effort to this value.


Since explicit actuators (e.g. DC motor), compute and clip the effort in the actuator model, this limit is by default set to a large value to prevent the physics engine from any additional clipping. However, at times, it may be necessary to set this limit to a smaller value as a safety measure.


If None, the limit is resolved based on the type of actuator model:


- For implicit actuators, the limit is set to the value specified in the USD joint prim.

- For explicit actuators, the limit is set to 1.0e9.


```python
velocity_limit_simvelocity_limit_simvelocity_limit_sim::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Velocity limit of the joints in the group applied to the simulation physics solver. Defaults to None.


The velocity limit is used to constrain the joint velocities in the physics engine. The joint will only be able to reach this velocity if the joint’s effort limit is sufficiently large. If the joint is moving faster than this velocity, the physics engine will actually try to brake the joint to reach this velocity.


If None, the limit is set to the value specified in the USD joint prim for both implicit and explicit actuators.


> **Tip** If the velocity limit is too tight, the physics engine may have trouble converging to a solution. In such cases, we recommend either keeping this value sufficiently large or tuning the stiffness and damping parameters of the joint to ensure the limits are not violated.


```python
armaturearmaturearmature::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

Armature of the joints in the group. Defaults to None.


The armature is directly added to the corresponding joint-space inertia. It helps improve the simulation stability by reducing the joint velocities.


It is a physics engine solver parameter that gets set into the simulation.


If None, the armature is set to the value from the USD joint prim.


```python
frictionfrictionfriction::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

The static friction coefficient of the joints in the group. Defaults to None.


The joint static friction is a unitless quantity. It relates the magnitude of the spatial force transmitted from the parent body to the child body to the maximal static friction force that may be applied by the solver to resist the joint motion.


Mathematically, this means that: \(F_{resist} \leq \mu F_{spatial}\), where \(F_{resist}\) is the resisting force applied by the solver and \(F_{spatial}\) is the spatial force transmitted from the parent body to the child body. The simulated static friction effect is therefore similar to static and Coulomb static friction.


If None, the joint static friction is set to the value from the USD joint prim.


Note: In Isaac Sim 4.5, this parameter is modeled as a coefficient. In Isaac Sim 5.0 and later, it is modeled as an effort (torque or force).


```python
dynamic_frictiondynamic_frictiondynamic_friction::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

The dynamic friction coefficient of the joints in the group. Defaults to None.


Note: In Isaac Sim 4.5, this parameter is modeled as a coefficient. In Isaac Sim 5.0 and later, it is modeled as an effort (torque or force).


```python
viscous_frictionviscous_frictionviscous_friction::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

The viscous friction coefficient of the joints in the group. Defaults to None.


```python
saturation_effortsaturation_effortsaturation_effort::: floatfloat
```

Peak motor force/torque of the electric DC motor (in N-m).


