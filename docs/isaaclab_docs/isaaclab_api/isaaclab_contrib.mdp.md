# isaaclab_contrib.mdp


# isaaclab_contrib.mdp


Sub-package for MDP (Markov Decision Process) components contributed by the community.


## Actions


Action terms for multirotor control.


This module provides action terms specifically designed for controlling multirotor
vehicles through thrust commands. These action terms integrate with Isaac Lab’s
MDP framework and
[Multirotor](isaaclab_contrib.assets.html#isaaclab_contrib.assets.Multirotor)
 assets.


Classes


| ThrustActionCfg | Configuration for the thrust action term. |

|---|---|

| ThrustAction | Thrust action term that applies the processed actions as thrust commands. |


## Thrust Action Configuration


```python
classclassclass isaaclab_contrib.mdp.actions.thrust_actions_cfg.isaaclab_contrib.mdp.actions.thrust_actions_cfg.isaaclab_contrib.mdp.actions.thrust_actions_cfg.ThrustActionCfgThrustActionCfgThrustActionCfg[source][source][source]
```

Bases: ActionTermCfgActionTermCfg


Configuration for the thrust action term.


This configuration class specifies how policy actions are transformed into thruster commands for multirotor control. It provides extensive customization of the action processing pipeline including scaling, offsetting, and clipping.


The action term is designed to work with MultirotorMultirotor assets and uses their thruster configuration to determine which thrusters to control.


```python
Key Configuration Options:
```


- **scale**: Multiplies raw actions to adjust command magnitude

- **offset**: Adds a baseline value (e.g., hover thrust) to actions

- **clip**: Constrains actions to safe operational ranges

- **use_default_offset**: Automatically uses hover thrust as offset


```python
Example Configurations:
```

Normalized thrust control around hover:


thrust_action = ThrustActionCfg( asset_name="robot", scale=2.0, # Actions in [-1,1] become [-2,2] N use_default_offset=True, # Add hover thrust (e.g., 5N) clip={".*": (0.0, 10.0)}, # Final thrust in [0, 10] N )


Direct thrust control with per-thruster scaling:


thrust_action = ThrustActionCfg( asset_name="robot", scale={ "rotor_[0-1]": 8.0, # Front rotors: stronger "rotor_[2-3]": 7.0, # Rear rotors: weaker }, offset=0.0, use_default_offset=False, )


Differential thrust control:


thrust_action = ThrustActionCfg( asset_name="robot", scale=3.0, use_default_offset=True, # Center around hover clip={".*": (-2.0, 8.0)}, # Allow +/-2N deviation )


> **See also** ThrustAction: Implementation of this action term ActionTermCfgActionTermCfg: Base action term configuration


Attributes:


asset_nameasset_name Name or regex expression of the asset that the action will be mapped to. scalescale Scale factor for the action. offsetoffset Offset factor for the action. debug_visdebug_vis Whether to visualize debug information. clipclip Clipping ranges for processed actions. preserve_orderpreserve_order Whether to preserve the order of the asset names in the action output. use_default_offsetuse_default_offset Whether to use default thrust configured in the multirotor asset as offset.


```python
asset_nameasset_nameasset_name::: strstr
```

Name or regex expression of the asset that the action will be mapped to.


This should match the name given to the multirotor asset in the scene configuration. For example, if the robot is defined as robot = MultirotorCfg(...), then asset_name should be "robot".


```python
scalescalescale::: floatfloat ||| dictdict[[[strstr,,, floatfloat]]]
```

Scale factor for the action. Default is 1.0, which means no scaling.


This multiplies the raw action values to adjust the command magnitude. It can be:


- A float: uniform scaling for all thrusters (e.g., `2.0`)

- A dict: per-thruster scaling using regex patterns (e.g., `{"rotor_.*": 2.5}`)


For normalized actions in [-1, 1], the scale determines the maximum deviation from the offset value.


Example


# Uniform scaling scale = 5.0 # Actions of ±1 become ±5N # Per-thruster scaling scale = { "rotor_[0-1]": 8.0, # Front rotors "rotor_[2-3]": 6.0, # Rear rotors }


```python
offsetoffsetoffset::: floatfloat ||| dictdict[[[strstr,,, floatfloat]]]
```

Offset factor for the action. Default is 0.0, which means no offset.


This value is added to the scaled actions to establish a baseline thrust. It can be:


- A float: uniform offset for all thrusters (e.g., `5.0` for 5N hover thrust)

- A dict: per-thruster offset using regex patterns


If use_default_offsetuse_default_offset is True, this value is overwritten by the default thruster RPS from the multirotor configuration.


Example


# Uniform offset (5N baseline thrust) offset = 5.0 # Per-thruster offset offset = { "rotor_0": 5.2, "rotor_1": 4.8, }


```python
debug_visdebug_visdebug_vis::: boolbool
```

Whether to visualize debug information. Defaults to False.


```python
clipclipclip::: dictdict[[[strstr,,, tupletuple[[[floatfloat,,, floatfloat]]]]]] ||| NoneNone
```

Clipping ranges for processed actions. Default is None, which means no clipping.


This constrains the final thrust commands to safe operational ranges after scaling and offset are applied. It must be specified as a dictionary mapping regex patterns to (min, max) tuples.


Example


# Clip all thrusters to [0, 10] N clip = {".*": (0.0, 10.0)} # Different limits for different thrusters clip = { "rotor_[0-1]": (0.0, 12.0), # Front rotors "rotor_[2-3]": (0.0, 8.0), # Rear rotors }


```python
preserve_orderpreserve_orderpreserve_order::: boolbool
```

Whether to preserve the order of the asset names in the action output. Default is False.


If True, the thruster ordering matches the regex pattern order exactly. If False, ordering is determined by the USD scene traversal order.


```python
use_default_offsetuse_default_offsetuse_default_offset::: boolbool
```

Whether to use default thrust configured in the multirotor asset as offset. Default is True.


If True, the offsetoffset value is overwritten with the default thruster RPS values from MultirotorCfg.init_state.rps. This is useful for controlling thrust as deviations from the hover state.


If False, the manually specified offsetoffset value is used.


## Thrust Action Implementation


```python
classclassclass isaaclab_contrib.mdp.actions.thrust_actions.isaaclab_contrib.mdp.actions.thrust_actions.isaaclab_contrib.mdp.actions.thrust_actions.ThrustActionThrustActionThrustAction[source][source][source]
```

Bases: ActionTermActionTerm


Thrust action term that applies the processed actions as thrust commands.


This action term is designed specifically for controlling multirotor vehicles by mapping action inputs to thruster commands. It provides flexible preprocessing of actions through:


- **Scaling**: Multiply actions by a scale factor to adjust command magnitudes

- **Offset**: Add an offset to center actions around a baseline (e.g., hover thrust)

- **Clipping**: Constrain actions to valid ranges to prevent unsafe commands


The action term integrates with Isaac Lab’s ActionManagerActionManager framework and is specifically designed to work with MultirotorMultirotor assets.


```python
Key Features:
```


- Supports per-thruster or uniform scaling and offsets

- Optional automatic offset computation based on hover thrust

- Action clipping for safety and constraint enforcement

- Regex-based thruster selection for flexible control schemes


Example


from isaaclab.envs import ManagerBasedRLEnvCfg from isaaclab_contrib.mdp.actions import ThrustActionCfg @configclass class MyEnvCfg(ManagerBasedRLEnvCfg): # ... other configuration ... @configclass class ActionsCfg: # Direct thrust control (normalized actions) thrust = ThrustActionCfg( asset_name="robot", scale=5.0, # Convert [-1, 1] to [-5, 5] N use_default_offset=True, # Add hover thrust as offset clip={".*": (-2.0, 8.0)}, # Clip to safe thrust range )


Attributes:


cfgcfg The configuration of the action term. devicedevice Device on which to perform computations. export_IO_descriptorexport_IO_descriptor Whether to export the IO descriptor for the action term. has_debug_vis_implementationhas_debug_vis_implementation Whether the action term has a debug visualization implemented. num_envsnum_envs Number of environments. action_dimaction_dim Dimension of the action term. raw_actionsraw_actions The input/raw actions sent to the term. processed_actionsprocessed_actions The actions computed by the term after applying any processing. IO_descriptorIO_descriptor The IO descriptor of the action term.


Methods:


__init____init__(cfg, env) Initialize the action term. serializeserialize() General serialization call. set_debug_visset_debug_vis(debug_vis) Sets whether to visualize the action term data. resetreset([env_ids]) Reset the action term. process_actionsprocess_actions(actions) Process actions by applying scaling, offset, and clipping. apply_actionsapply_actions() Apply the processed actions as thrust commands.


```python
cfgcfgcfg::: thrust_actions_cfg.ThrustActionCfgthrust_actions_cfg.ThrustActionCfg
```

The configuration of the action term.


```python
__init____init____init__((cfgcfgcfg::: thrust_actions_cfg.ThrustActionCfgthrust_actions_cfg.ThrustActionCfgthrust_actions_cfg.ThrustActionCfg, envenvenv::: ManagerBasedEnvManagerBasedEnvManagerBasedEnv)) → None→→ NoneNoneNone[source][source][source]
```

Initialize the action term.


**Parameters:**
 — cfg – The configuration object. env – The environment instance.


```python
propertypropertyproperty devicedevicedevice::: strstr
```

Device on which to perform computations.


```python
propertypropertyproperty export_IO_descriptorexport_IO_descriptorexport_IO_descriptor::: boolbool
```

Whether to export the IO descriptor for the action term.


```python
propertypropertyproperty has_debug_vis_implementationhas_debug_vis_implementationhas_debug_vis_implementation::: boolbool
```

Whether the action term has a debug visualization implemented.


```python
propertypropertyproperty num_envsnum_envsnum_envs::: intint
```

Number of environments.


```python
serializeserializeserialize(()) → dict→→ dictdictdict
```

General serialization call. Includes the configuration dict.


```python
set_debug_visset_debug_visset_debug_vis((debug_visdebug_visdebug_vis::: boolboolbool)) → bool→→ boolboolbool
```

Sets whether to visualize the action term data. :param debug_vis: Whether to visualize the action term data.


**Returns:**
 — Whether the debug visualization was successfully set. False if the action term does not support debug visualization.


```python
propertypropertyproperty action_dimaction_dimaction_dim::: intint
```

Dimension of the action term.


```python
propertypropertyproperty raw_actionsraw_actionsraw_actions::: torch.Tensortorch.Tensor
```

The input/raw actions sent to the term.


```python
propertypropertyproperty processed_actionsprocessed_actionsprocessed_actions::: torch.Tensortorch.Tensor
```

The actions computed by the term after applying any processing.


```python
propertypropertyproperty IO_descriptorIO_descriptorIO_descriptor::: GenericActionIODescriptorGenericActionIODescriptor
```

The IO descriptor of the action term.


```python
resetresetreset((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone)) → None→→ NoneNoneNone[source][source][source]
```

Reset the action term.


This method resets the raw actions to zero for the specified environments. The processed actions will be recomputed during the next process_actions()process_actions() call.


**Parameters:**
 — env_ids – Environment indices to reset. Defaults to None (all environments).


```python
process_actionsprocess_actionsprocess_actions((actionsactionsactions::: torch.Tensortorch.Tensortorch.Tensor))[source][source][source]
```

Process actions by applying scaling, offset, and clipping.


This method transforms raw policy actions into thrust commands through an affine transformation followed by optional clipping. The transformation is:


$$
\[\text{processed} = \text{raw} \times \text{scale} + \text{offset}\]
$$

If clipping is configured, the processed actions are then clamped:


$$
\[\text{processed} = \text{clamp}(\text{processed}, \text{min}, \text{max})\]
$$


**Parameters:**
 — actions – Raw action tensor from the policy. Shape is (num_envs, action_dim). Typically in the range [-1, 1] for normalized policies.


> **Note** The processed actions are stored internally and applied during the next apply_actions()apply_actions() call.


```python
apply_actionsapply_actionsapply_actions(())[source][source][source]
```

Apply the processed actions as thrust commands.


This method sets the processed actions as thrust targets on the multirotor asset. The thrust targets are then used by the thruster actuator models to compute actual thrust forces during the simulation step.


The method calls set_thrust_target()set_thrust_target() on the multirotor asset with the appropriate thruster IDs.


