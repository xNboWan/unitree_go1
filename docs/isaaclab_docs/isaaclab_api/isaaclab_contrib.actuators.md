# isaaclab_contrib.actuators


# isaaclab_contrib.actuators


Sub-package for thruster actuator models.


This package provides actuator models specifically designed for multirotor thrusters.
The thruster actuator simulates realistic motor/propeller dynamics including asymmetric
rise and fall time constants, thrust limits, and dynamic response characteristics.


Classes


| ThrusterThruster | Low-level motor/thruster dynamics with separate rise/fall time constants. |

|---|---|

| ThrusterCfgThrusterCfg | Configuration for thruster actuator groups. |


## Thruster Actuator


```python
classclassclass isaaclab_contrib.actuators.isaaclab_contrib.actuators.isaaclab_contrib.actuators.ThrusterThrusterThruster[source][source][source]
```

Bases: objectobject


Low-level motor/thruster dynamics with separate rise/fall time constants.


Integration scheme is Euler or RK4. All internal buffers are shaped (num_envs, num_motors). Units: thrust [N], rates [N/s], time [s].


Attributes:


computed_thrustcomputed_thrust The computed thrust for the actuator group. applied_thrustapplied_thrust The applied thrust for the actuator group. num_thrustersnum_thrusters Number of actuators in the group. thruster_namesthruster_names Articulation's thruster names that are part of the group. thruster_indicesthruster_indices Articulation's thruster indices that are part of the group.


Methods:


__init____init__(cfg, thruster_names, thruster_ids, ...) Construct buffers and sample per-motor parameters. computecompute(control_action) Advance the thruster state one step. reset_idxreset_idx([env_ids]) Re-sample parameters and reinitialize state. resetreset(env_ids) Reset all envs.


```python
computed_thrustcomputed_thrustcomputed_thrust::: torch.Tensortorch.Tensor
```

The computed thrust for the actuator group. Shape is (num_envs, num_thrusters).


```python
applied_thrustapplied_thrustapplied_thrust::: torch.Tensortorch.Tensor
```

The applied thrust for the actuator group. Shape is (num_envs, num_thrusters).


This is the thrust obtained after clipping the computed_thrustcomputed_thrust based on the actuator characteristics.


```python
__init____init____init__((cfgcfgcfg::: ThrusterCfgThrusterCfgThrusterCfg, thruster_namesthruster_namesthruster_names::: list[str]listlist[[[strstr]]], thruster_idsthruster_idsthruster_ids::: slice | torch.Tensorsliceslice ||| torch.Tensortorch.Tensor, num_envsnum_envsnum_envs::: intintint, devicedevicedevice::: strstrstr, init_thruster_rpsinit_thruster_rpsinit_thruster_rps::: torch.Tensortorch.Tensortorch.Tensor))[source][source][source]
```

Construct buffers and sample per-motor parameters.


**Parameters:**
 — cfg – Thruster configuration. thruster_names – List of thruster names belonging to this group. thruster_ids – Slice or tensor of indices into the articulation thruster array. num_envs – Number of parallel/vectorized environments. device – PyTorch device string or device identifier. init_thruster_rps – Initial per-thruster rotations-per-second tensor used when the configuration uses RPM-based thrust modelling.


```python
propertypropertyproperty num_thrustersnum_thrustersnum_thrusters::: intint
```

Number of actuators in the group.


```python
propertypropertyproperty thruster_namesthruster_namesthruster_names::: listlist[[[strstr]]]
```

Articulation’s thruster names that are part of the group.


```python
propertypropertyproperty thruster_indicesthruster_indicesthruster_indices::: sliceslice ||| torch.Tensortorch.Tensor
```

Articulation’s thruster indices that are part of the group.


> **Note** If slice(None) is returned, then the group contains all the thrusters in the articulation. We do this to avoid unnecessary indexing of the thrusters for performance reasons.


```python
computecomputecompute((control_actioncontrol_actioncontrol_action::: MultiRotorActionsMultiRotorActionsMultiRotorActions)) → MultiRotorActions→→ MultiRotorActionsMultiRotorActionsMultiRotorActions[source][source][source]
```

Advance the thruster state one step.


Applies saturation, chooses rise/fall tau per motor, computes mixing factor, and integrates with the selected kernel.


**Parameters:**
 — control_action – (num_envs, num_thrusters) commanded per-thruster thrust [N].


**Returns:**
 — (num_envs, num_thrusters) updated thrust state [N].


```python
reset_idxreset_idxreset_idx((env_idsenv_idsenv_ids===NoneNoneNone)) → None→→ NoneNoneNone[source][source][source]
```

Re-sample parameters and reinitialize state.


**Parameters:**
 — env_ids – Env indices to reset. If None, resets all envs.


```python
resetresetreset((env_idsenv_idsenv_ids::: Sequence[int]SequenceSequence[[[intint]]])) → None→→ NoneNoneNone[source][source][source]
```

Reset all envs.


```python
classclassclass isaaclab_contrib.actuators.isaaclab_contrib.actuators.isaaclab_contrib.actuators.ThrusterCfgThrusterCfgThrusterCfg[source][source][source]
```

Bases: objectobject


Configuration for thruster actuator groups.


This config defines per-actuator-group parameters used by the low-level thruster/motor models (time-constants, thrust ranges, integration scheme, and initial state specifications). Fields left as MISSING are required and must be provided by the user configuration.


Attributes:


dtdt Simulation/integration timestep used by the thruster update [s]. thrust_rangethrust_range values are clipped to this interval. max_thrust_ratemax_thrust_rate Per-motor thrust slew-rate limit applied inside the first-order model [N/s]. thrust_const_rangethrust_const_range Range for thrust coefficient \(k_f\) [N/(rps²)]. tau_inc_rangetau_inc_range Range of time constants when commanded output is increasing (rise dynamics) [s]. tau_dec_rangetau_dec_range Range of time constants when commanded output is decreasing (fall dynamics) [s]. torque_to_thrust_ratiotorque_to_thrust_ratio Yaw-moment coefficient converting thrust to motor torque about +Z [N·m per N]. use_discrete_approximationuse_discrete_approximation Determines how the actuator/motor mixing factor is computed. integration_schemeintegration_scheme Numerical integrator for the first-order model. thruster_names_exprthruster_names_expr Articulation's joint names that are part of the group.


```python
dtdtdt::: floatfloat
```

Simulation/integration timestep used by the thruster update [s].


```python
thrust_rangethrust_rangethrust_range::: tupletuple[[[floatfloat,,, floatfloat]]]
```

values are clipped to this interval.


**Type:**
 — Per-motor thrust clamp range [N]


```python
max_thrust_ratemax_thrust_ratemax_thrust_rate::: floatfloat
```

Per-motor thrust slew-rate limit applied inside the first-order model [N/s].


```python
thrust_const_rangethrust_const_rangethrust_const_range::: tupletuple[[[floatfloat,,, floatfloat]]]
```

Range for thrust coefficient \(k_f\) [N/(rps²)].


```python
tau_inc_rangetau_inc_rangetau_inc_range::: tupletuple[[[floatfloat,,, floatfloat]]]
```

Range of time constants when commanded output is increasing (rise dynamics) [s].


```python
tau_dec_rangetau_dec_rangetau_dec_range::: tupletuple[[[floatfloat,,, floatfloat]]]
```

Range of time constants when commanded output is decreasing (fall dynamics) [s].


```python
torque_to_thrust_ratiotorque_to_thrust_ratiotorque_to_thrust_ratio::: floatfloat
```

Yaw-moment coefficient converting thrust to motor torque about +Z [N·m per N]. Used as tau_z = torque_to_thrust_ratio * thrust_z * direction.


```python
use_discrete_approximationuse_discrete_approximationuse_discrete_approximation::: boolbool
```

Determines how the actuator/motor mixing factor is computed. Defaults to True.


If True, uses the discrete-time factor 1 / (dt + tau), accounting for the control loop timestep. If False, uses the continuous-time factor 1 / tau.


```python
integration_schemeintegration_schemeintegration_scheme::: LiteralLiteral[[['rk4''rk4''rk4',,, 'euler''euler''euler']]]
```

Numerical integrator for the first-order model. Defaults to ‘rk4’.


```python
thruster_names_exprthruster_names_exprthruster_names_expr::: listlist[[[strstr]]]
```

Articulation’s joint names that are part of the group.


