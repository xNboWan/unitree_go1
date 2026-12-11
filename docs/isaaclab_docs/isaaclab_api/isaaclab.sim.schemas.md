# isaaclab.sim.schemas


# isaaclab.sim.schemas


Sub-module containing utilities for schemas used in Omniverse.


We wrap the USD schemas for PhysX and USD Physics in a more convenient API for setting the parameters from
Python. This is done so that configuration objects can define the schema properties to set and make it easier
to tune the physics parameters without requiring to open Omniverse Kit and manually set the parameters into
the respective USD attributes.


> **Caution** Schema properties cannot be applied on prims that are prototypes as they are read-only prims. This particularly affects instanced assets where some of the prims (usually the visual and collision meshes) are prototypes so that the instancing can be done efficiently. In such cases, it is assumed that the prototypes have sim-ready properties on them that don’t need to be modified. Trying to set properties into prototypes will throw a warning saying that the prim is a prototype and the properties cannot be set.


The schemas are defined in the following links:


- [UsdPhysics schema](https://openusd.org/dev/api/usd_physics_page_front.html)

- [PhysxSchema schema](https://docs.omniverse.nvidia.com/kit/docs/omni_usd_schema_physics/104.2/index.html)


Locally, the schemas are defined in the following files:


- `_isaac_sim/extsPhysics/omni.usd.schema.physics/plugins/UsdPhysics/resources/UsdPhysics/schema.usda`

- `_isaac_sim/extsPhysics/omni.usd.schema.physx/plugins/PhysxSchema/resources/generatedSchema.usda`


Classes


| ArticulationRootPropertiesCfgArticulationRootPropertiesCfg | Properties to apply to the root of an articulation. |

|---|---|

| RigidBodyPropertiesCfgRigidBodyPropertiesCfg | Properties to apply to a rigid body. |

| CollisionPropertiesCfgCollisionPropertiesCfg | Properties to apply to colliders in a rigid body. |

| MassPropertiesCfgMassPropertiesCfg | Properties to define explicit mass properties of a rigid body. |

| JointDrivePropertiesCfgJointDrivePropertiesCfg | Properties to define the drive mechanism of a joint. |

| FixedTendonPropertiesCfgFixedTendonPropertiesCfg | Properties to define fixed tendons of an articulation. |

| DeformableBodyPropertiesCfgDeformableBodyPropertiesCfg | Properties to apply to a deformable body. |


Functions


| define_articulation_root_propertiesdefine_articulation_root_properties(...[, stage]) | Apply the articulation root schema on the input prim and set its properties. |

|---|---|

| modify_articulation_root_propertiesmodify_articulation_root_properties(...[, stage]) | Modify PhysX parameters for an articulation root prim. |

| define_rigid_body_propertiesdefine_rigid_body_properties(prim_path, cfg) | Apply the rigid body schema on the input prim and set its properties. |

| modify_rigid_body_propertiesmodify_rigid_body_properties(prim_path, cfg) | Modify PhysX parameters for a rigid body prim. |

| activate_contact_sensorsactivate_contact_sensors(prim_path[, ...]) | Activate the contact sensor on all rigid bodies under a specified prim path. |

| define_collision_propertiesdefine_collision_properties(prim_path, cfg) | Apply the collision schema on the input prim and set its properties. |

| modify_collision_propertiesmodify_collision_properties(prim_path, cfg) | Modify PhysX properties of collider prim. |

| define_mass_propertiesdefine_mass_properties(prim_path, cfg[, stage]) | Apply the mass schema on the input prim and set its properties. |

| modify_mass_propertiesmodify_mass_properties(prim_path, cfg[, stage]) | Set properties for the mass of a rigid body prim. |

| modify_joint_drive_propertiesmodify_joint_drive_properties(prim_path, cfg) | Modify PhysX parameters for a joint prim. |

| modify_fixed_tendon_propertiesmodify_fixed_tendon_properties(prim_path, cfg) | Modify PhysX parameters for a fixed tendon attachment prim. |

| define_deformable_body_propertiesdefine_deformable_body_properties(prim_path, cfg) | Apply the deformable body schema on the input prim and set its properties. |

| modify_deformable_body_propertiesmodify_deformable_body_properties(prim_path, cfg) | Modify PhysX parameters for a deformable body prim. |


## Articulation Root


```python
classclassclass isaaclab.sim.schemas.isaaclab.sim.schemas.isaaclab.sim.schemas.ArticulationRootPropertiesCfgArticulationRootPropertiesCfgArticulationRootPropertiesCfg[source][source][source]
```

Properties to apply to the root of an articulation.


See modify_articulation_root_properties()modify_articulation_root_properties() for more information.


> **Note** If the values are None, they are not modified. This is useful when you want to set only a subset of the properties and leave the rest as-is.


Attributes:


articulation_enabledarticulation_enabled Whether to enable or disable articulation. enabled_self_collisionsenabled_self_collisions Whether to enable or disable self-collisions. solver_position_iteration_countsolver_position_iteration_count Solver position iteration counts for the body. solver_velocity_iteration_countsolver_velocity_iteration_count Solver velocity iteration counts for the body. sleep_thresholdsleep_threshold Mass-normalized kinetic energy threshold below which an actor may go to sleep. stabilization_thresholdstabilization_threshold The mass-normalized kinetic energy threshold below which an articulation may participate in stabilization. fix_root_linkfix_root_link Whether to fix the root link of the articulation.


```python
articulation_enabledarticulation_enabledarticulation_enabled::: boolbool ||| NoneNone
```

Whether to enable or disable articulation.


```python
enabled_self_collisionsenabled_self_collisionsenabled_self_collisions::: boolbool ||| NoneNone
```

Whether to enable or disable self-collisions.


```python
solver_position_iteration_countsolver_position_iteration_countsolver_position_iteration_count::: intint ||| NoneNone
```

Solver position iteration counts for the body.


```python
solver_velocity_iteration_countsolver_velocity_iteration_countsolver_velocity_iteration_count::: intint ||| NoneNone
```

Solver velocity iteration counts for the body.


```python
sleep_thresholdsleep_thresholdsleep_threshold::: floatfloat ||| NoneNone
```

Mass-normalized kinetic energy threshold below which an actor may go to sleep.


```python
stabilization_thresholdstabilization_thresholdstabilization_threshold::: floatfloat ||| NoneNone
```

The mass-normalized kinetic energy threshold below which an articulation may participate in stabilization.


```python
fix_root_linkfix_root_linkfix_root_link::: boolbool ||| NoneNone
```

Whether to fix the root link of the articulation.


- If set to None, the root link is not modified.

- If the articulation already has a fixed root link, this flag will enable or disable the fixed joint.

- If the articulation does not have a fixed root link, this flag will create a fixed joint between the world frame and the root link. The joint is created with the name “FixedJoint” under the articulation prim.


> **Note** This is a non-USD schema property. It is handled by the modify_articulation_root_properties()modify_articulation_root_properties() function.


```python
isaaclab.sim.schemas.isaaclab.sim.schemas.isaaclab.sim.schemas.define_articulation_root_propertiesdefine_articulation_root_propertiesdefine_articulation_root_properties((prim_pathprim_pathprim_path::: strstrstr, cfgcfgcfg::: schemas_cfg.ArticulationRootPropertiesCfgschemas_cfg.ArticulationRootPropertiesCfgschemas_cfg.ArticulationRootPropertiesCfg, stagestagestage::: Usd.Stage | NoneUsd.StageUsd.Stage ||| NoneNone === NoneNoneNone))[source][source][source]
```

Apply the articulation root schema on the input prim and set its properties.


See modify_articulation_root_properties()modify_articulation_root_properties() for more details on how the properties are set.


**Parameters:**
 — prim_path – The prim path where to apply the articulation root schema. cfg – The configuration for the articulation root. stage – The stage where to find the prim. Defaults to None, in which case the current stage is used.


**Raises:**
 — ValueErrorValueError – When the prim path is not valid. TypeErrorTypeError – When the prim already has conflicting API schemas.


```python
isaaclab.sim.schemas.isaaclab.sim.schemas.isaaclab.sim.schemas.modify_articulation_root_propertiesmodify_articulation_root_propertiesmodify_articulation_root_properties((prim_pathprim_pathprim_path::: strstrstr, cfgcfgcfg::: schemas_cfg.ArticulationRootPropertiesCfgschemas_cfg.ArticulationRootPropertiesCfgschemas_cfg.ArticulationRootPropertiesCfg, stagestagestage::: Usd.Stage | NoneUsd.StageUsd.Stage ||| NoneNone === NoneNoneNone)) → bool→→ boolboolbool[source][source][source]
```

Modify PhysX parameters for an articulation root prim.


The articulation rootarticulation root marks the root of an articulation tree. For floating articulations, this should be on the root body. For fixed articulations, this API can be on a direct or indirect parent of the root joint which is fixed to the world.


The schema comprises of attributes that belong to the ArticulationRootAPIArticulationRootAPI and PhysxArticulationAPIPhysxArticulationAPI. schemas. The latter contains the PhysX parameters for the articulation root.


The properties are applied to the articulation root prim. The common properties (such as solver position and velocity iteration counts, sleep threshold, stabilization threshold) take precedence over those specified in the rigid body schemas for all the rigid bodies in the articulation.


> **Caution** When the attribute schemas_cfg.ArticulationRootPropertiesCfg.fix_root_link is set to True, a fixed joint is created between the root link and the world frame (if it does not already exist). However, to deal with physics parser limitations, the articulation root schema needs to be applied to the parent of the root link.


> **Note** This function is decorated with apply_nested() that set the properties to all the prims (that have the schema applied on them) under the input prim path.


**Parameters:**
 — prim_path – The prim path to the articulation root. cfg – The configuration for the articulation root. stage – The stage where to find the prim. Defaults to None, in which case the current stage is used.


**Returns:**
 — True if the properties were successfully set, False otherwise.


**Raises:**
 — NotImplementedErrorNotImplementedError – When the root prim is not a rigid body and a fixed joint is to be created.


## Rigid Body


```python
classclassclass isaaclab.sim.schemas.isaaclab.sim.schemas.isaaclab.sim.schemas.RigidBodyPropertiesCfgRigidBodyPropertiesCfgRigidBodyPropertiesCfg[source][source][source]
```

Properties to apply to a rigid body.


See modify_rigid_body_properties()modify_rigid_body_properties() for more information.


> **Note** If the values are None, they are not modified. This is useful when you want to set only a subset of the properties and leave the rest as-is.


Attributes:


rigid_body_enabledrigid_body_enabled Whether to enable or disable the rigid body. kinematic_enabledkinematic_enabled Determines whether the body is kinematic or not. disable_gravitydisable_gravity Disable gravity for the actor. linear_dampinglinear_damping Linear damping for the body. angular_dampingangular_damping Angular damping for the body. max_linear_velocitymax_linear_velocity Maximum linear velocity for rigid bodies (in m/s). max_angular_velocitymax_angular_velocity Maximum angular velocity for rigid bodies (in deg/s). max_depenetration_velocitymax_depenetration_velocity Maximum depenetration velocity permitted to be introduced by the solver (in m/s). max_contact_impulsemax_contact_impulse The limit on the impulse that may be applied at a contact. enable_gyroscopic_forcesenable_gyroscopic_forces Enables computation of gyroscopic forces on the rigid body. retain_accelerationsretain_accelerations Carries over forces/accelerations over sub-steps. solver_position_iteration_countsolver_position_iteration_count Solver position iteration counts for the body. solver_velocity_iteration_countsolver_velocity_iteration_count Solver position iteration counts for the body. sleep_thresholdsleep_threshold Mass-normalized kinetic energy threshold below which an actor may go to sleep. stabilization_thresholdstabilization_threshold The mass-normalized kinetic energy threshold below which an actor may participate in stabilization.


```python
rigid_body_enabledrigid_body_enabledrigid_body_enabled::: boolbool ||| NoneNone
```

Whether to enable or disable the rigid body.


```python
kinematic_enabledkinematic_enabledkinematic_enabled::: boolbool ||| NoneNone
```

Determines whether the body is kinematic or not.


A kinematic body is a body that is moved through animated poses or through user defined poses. The simulation still derives velocities for the kinematic body based on the external motion.


For more information on kinematic bodies, please refer to the documentationdocumentation.


```python
disable_gravitydisable_gravitydisable_gravity::: boolbool ||| NoneNone
```

Disable gravity for the actor.


```python
linear_dampinglinear_dampinglinear_damping::: floatfloat ||| NoneNone
```

Linear damping for the body.


```python
angular_dampingangular_dampingangular_damping::: floatfloat ||| NoneNone
```

Angular damping for the body.


```python
max_linear_velocitymax_linear_velocitymax_linear_velocity::: floatfloat ||| NoneNone
```

Maximum linear velocity for rigid bodies (in m/s).


```python
max_angular_velocitymax_angular_velocitymax_angular_velocity::: floatfloat ||| NoneNone
```

Maximum angular velocity for rigid bodies (in deg/s).


```python
max_depenetration_velocitymax_depenetration_velocitymax_depenetration_velocity::: floatfloat ||| NoneNone
```

Maximum depenetration velocity permitted to be introduced by the solver (in m/s).


```python
max_contact_impulsemax_contact_impulsemax_contact_impulse::: floatfloat ||| NoneNone
```

The limit on the impulse that may be applied at a contact.


```python
enable_gyroscopic_forcesenable_gyroscopic_forcesenable_gyroscopic_forces::: boolbool ||| NoneNone
```

Enables computation of gyroscopic forces on the rigid body.


```python
retain_accelerationsretain_accelerationsretain_accelerations::: boolbool ||| NoneNone
```

Carries over forces/accelerations over sub-steps.


```python
solver_position_iteration_countsolver_position_iteration_countsolver_position_iteration_count::: intint ||| NoneNone
```

Solver position iteration counts for the body.


```python
solver_velocity_iteration_countsolver_velocity_iteration_countsolver_velocity_iteration_count::: intint ||| NoneNone
```

Solver position iteration counts for the body.


```python
sleep_thresholdsleep_thresholdsleep_threshold::: floatfloat ||| NoneNone
```

Mass-normalized kinetic energy threshold below which an actor may go to sleep.


```python
stabilization_thresholdstabilization_thresholdstabilization_threshold::: floatfloat ||| NoneNone
```

The mass-normalized kinetic energy threshold below which an actor may participate in stabilization.


```python
isaaclab.sim.schemas.isaaclab.sim.schemas.isaaclab.sim.schemas.define_rigid_body_propertiesdefine_rigid_body_propertiesdefine_rigid_body_properties((prim_pathprim_pathprim_path::: strstrstr, cfgcfgcfg::: schemas_cfg.RigidBodyPropertiesCfgschemas_cfg.RigidBodyPropertiesCfgschemas_cfg.RigidBodyPropertiesCfg, stagestagestage::: Usd.Stage | NoneUsd.StageUsd.Stage ||| NoneNone === NoneNoneNone))[source][source][source]
```

Apply the rigid body schema on the input prim and set its properties.


See modify_rigid_body_properties()modify_rigid_body_properties() for more details on how the properties are set.


**Parameters:**
 — prim_path – The prim path where to apply the rigid body schema. cfg – The configuration for the rigid body. stage – The stage where to find the prim. Defaults to None, in which case the current stage is used.


**Raises:**
 — ValueErrorValueError – When the prim path is not valid. TypeErrorTypeError – When the prim already has conflicting API schemas.


```python
isaaclab.sim.schemas.isaaclab.sim.schemas.isaaclab.sim.schemas.modify_rigid_body_propertiesmodify_rigid_body_propertiesmodify_rigid_body_properties((prim_pathprim_pathprim_path::: strstrstr, cfgcfgcfg::: schemas_cfg.RigidBodyPropertiesCfgschemas_cfg.RigidBodyPropertiesCfgschemas_cfg.RigidBodyPropertiesCfg, stagestagestage::: Usd.Stage | NoneUsd.StageUsd.Stage ||| NoneNone === NoneNoneNone)) → bool→→ boolboolbool[source][source][source]
```

Modify PhysX parameters for a rigid body prim.


A rigid bodyrigid body is a single body that can be simulated by PhysX. It can be either dynamic or kinematic. A dynamic body responds to forces and collisions. A kinematic bodykinematic body can be moved by the user, but does not respond to forces. They are similar to having static bodies that can be moved around.


The schema comprises of attributes that belong to the RigidBodyAPIRigidBodyAPI and PhysxRigidBodyAPIPhysxRigidBodyAPI. schemas. The latter contains the PhysX parameters for the rigid body.


> **Note** This function is decorated with apply_nested() that sets the properties to all the prims (that have the schema applied on them) under the input prim path.


**Parameters:**
 — prim_path – The prim path to the rigid body. cfg – The configuration for the rigid body. stage – The stage where to find the prim. Defaults to None, in which case the current stage is used.


**Returns:**
 — True if the properties were successfully set, False otherwise.


```python
isaaclab.sim.schemas.isaaclab.sim.schemas.isaaclab.sim.schemas.activate_contact_sensorsactivate_contact_sensorsactivate_contact_sensors((prim_pathprim_pathprim_path::: strstrstr, thresholdthresholdthreshold::: floatfloatfloat === 0.00.00.0, stagestagestage::: pxr.Usd.Stagepxr.Usd.Stagepxr.Usd.Stage === NoneNoneNone))[source][source][source]
```

Activate the contact sensor on all rigid bodies under a specified prim path.


This function adds the PhysX contact report API to all rigid bodies under the specified prim path. It also sets the force threshold beyond which the contact sensor reports the contact. The contact reporting API can only be added to rigid bodies.


**Parameters:**
 — prim_path – The prim path under which to search and prepare contact sensors. threshold – The threshold for the contact sensor. Defaults to 0.0. stage – The stage where to find the prim. Defaults to None, in which case the current stage is used.


**Raises:**
 — ValueErrorValueError – If the input prim path is not valid. ValueErrorValueError – If there are no rigid bodies under the prim path.


## Collision


```python
classclassclass isaaclab.sim.schemas.isaaclab.sim.schemas.isaaclab.sim.schemas.CollisionPropertiesCfgCollisionPropertiesCfgCollisionPropertiesCfg[source][source][source]
```

Properties to apply to colliders in a rigid body.


See modify_collision_properties()modify_collision_properties() for more information.


> **Note** If the values are None, they are not modified. This is useful when you want to set only a subset of the properties and leave the rest as-is.


Attributes:


collision_enabledcollision_enabled Whether to enable or disable collisions. contact_offsetcontact_offset Contact offset for the collision shape (in m). rest_offsetrest_offset Rest offset for the collision shape (in m). torsional_patch_radiustorsional_patch_radius Radius of the contact patch for applying torsional friction (in m). min_torsional_patch_radiusmin_torsional_patch_radius Minimum radius of the contact patch for applying torsional friction (in m).


```python
collision_enabledcollision_enabledcollision_enabled::: boolbool ||| NoneNone
```

Whether to enable or disable collisions.


```python
contact_offsetcontact_offsetcontact_offset::: floatfloat ||| NoneNone
```

Contact offset for the collision shape (in m).


The collision detector generates contact points as soon as two shapes get closer than the sum of their contact offsets. This quantity should be non-negative which means that contact generation can potentially start before the shapes actually penetrate.


```python
rest_offsetrest_offsetrest_offset::: floatfloat ||| NoneNone
```

Rest offset for the collision shape (in m).


The rest offset quantifies how close a shape gets to others at rest, At rest, the distance between two vertically stacked objects is the sum of their rest offsets. If a pair of shapes have a positive rest offset, the shapes will be separated at rest by an air gap.


```python
torsional_patch_radiustorsional_patch_radiustorsional_patch_radius::: floatfloat ||| NoneNone
```

Radius of the contact patch for applying torsional friction (in m).


It is used to approximate rotational friction introduced by the compression of contacting surfaces. If the radius is zero, no torsional friction is applied.


```python
min_torsional_patch_radiusmin_torsional_patch_radiusmin_torsional_patch_radius::: floatfloat ||| NoneNone
```

Minimum radius of the contact patch for applying torsional friction (in m).


```python
isaaclab.sim.schemas.isaaclab.sim.schemas.isaaclab.sim.schemas.define_collision_propertiesdefine_collision_propertiesdefine_collision_properties((prim_pathprim_pathprim_path::: strstrstr, cfgcfgcfg::: schemas_cfg.CollisionPropertiesCfgschemas_cfg.CollisionPropertiesCfgschemas_cfg.CollisionPropertiesCfg, stagestagestage::: Usd.Stage | NoneUsd.StageUsd.Stage ||| NoneNone === NoneNoneNone))[source][source][source]
```

Apply the collision schema on the input prim and set its properties.


See modify_collision_properties()modify_collision_properties() for more details on how the properties are set.


**Parameters:**
 — prim_path – The prim path where to apply the rigid body schema. cfg – The configuration for the collider. stage – The stage where to find the prim. Defaults to None, in which case the current stage is used.


**Raises:**
 — ValueErrorValueError – When the prim path is not valid.


```python
isaaclab.sim.schemas.isaaclab.sim.schemas.isaaclab.sim.schemas.modify_collision_propertiesmodify_collision_propertiesmodify_collision_properties((prim_pathprim_pathprim_path::: strstrstr, cfgcfgcfg::: schemas_cfg.CollisionPropertiesCfgschemas_cfg.CollisionPropertiesCfgschemas_cfg.CollisionPropertiesCfg, stagestagestage::: Usd.Stage | NoneUsd.StageUsd.Stage ||| NoneNone === NoneNoneNone)) → bool→→ boolboolbool[source][source][source]
```

Modify PhysX properties of collider prim.


These properties are based on the UsdPhysics.CollisionAPIUsdPhysics.CollisionAPI and PhysxSchema.PhysxCollisionAPIPhysxSchema.PhysxCollisionAPI schemas. For more information on the properties, please refer to the official documentation.


Tuning these parameters influence the contact behavior of the rigid body. For more information on tune them and their effect on the simulation, please refer to the PhysX documentationPhysX documentation.


> **Note** This function is decorated with apply_nested() that sets the properties to all the prims (that have the schema applied on them) under the input prim path.


**Parameters:**
 — prim_path – The prim path of parent. cfg – The configuration for the collider. stage – The stage where to find the prim. Defaults to None, in which case the current stage is used.


**Returns:**
 — True if the properties were successfully set, False otherwise.


## Mass


```python
classclassclass isaaclab.sim.schemas.isaaclab.sim.schemas.isaaclab.sim.schemas.MassPropertiesCfgMassPropertiesCfgMassPropertiesCfg[source][source][source]
```

Properties to define explicit mass properties of a rigid body.


See modify_mass_properties()modify_mass_properties() for more information.


> **Note** If the values are None, they are not modified. This is useful when you want to set only a subset of the properties and leave the rest as-is.


Attributes:


massmass The mass of the rigid body (in kg). densitydensity The density of the rigid body (in kg/m^3).


```python
massmassmass::: floatfloat ||| NoneNone
```

The mass of the rigid body (in kg).


> **Note** If non-zero, the mass is ignored and the density is used to compute the mass.


```python
densitydensitydensity::: floatfloat ||| NoneNone
```

The density of the rigid body (in kg/m^3).


The density indirectly defines the mass of the rigid body. It is generally computed using the collision approximation of the body.


```python
isaaclab.sim.schemas.isaaclab.sim.schemas.isaaclab.sim.schemas.define_mass_propertiesdefine_mass_propertiesdefine_mass_properties((prim_pathprim_pathprim_path::: strstrstr, cfgcfgcfg::: schemas_cfg.MassPropertiesCfgschemas_cfg.MassPropertiesCfgschemas_cfg.MassPropertiesCfg, stagestagestage::: Usd.Stage | NoneUsd.StageUsd.Stage ||| NoneNone === NoneNoneNone))[source][source][source]
```

Apply the mass schema on the input prim and set its properties.


See modify_mass_properties()modify_mass_properties() for more details on how the properties are set.


**Parameters:**
 — prim_path – The prim path where to apply the rigid body schema. cfg – The configuration for the mass properties. stage – The stage where to find the prim. Defaults to None, in which case the current stage is used.


**Raises:**
 — ValueErrorValueError – When the prim path is not valid.


```python
isaaclab.sim.schemas.isaaclab.sim.schemas.isaaclab.sim.schemas.modify_mass_propertiesmodify_mass_propertiesmodify_mass_properties((prim_pathprim_pathprim_path::: strstrstr, cfgcfgcfg::: schemas_cfg.MassPropertiesCfgschemas_cfg.MassPropertiesCfgschemas_cfg.MassPropertiesCfg, stagestagestage::: Usd.Stage | NoneUsd.StageUsd.Stage ||| NoneNone === NoneNoneNone)) → bool→→ boolboolbool[source][source][source]
```

Set properties for the mass of a rigid body prim.


These properties are based on the UsdPhysics.MassAPI schema. If the mass is not defined, the density is used to compute the mass. However, in that case, a collision approximation of the rigid body is used to compute the density. For more information on the properties, please refer to the documentationdocumentation.


> **Caution** The mass of an object can be specified in multiple ways and have several conflicting settings that are resolved based on precedence. Please make sure to understand the precedence rules before using this property.


> **Note** This function is decorated with apply_nested() that sets the properties to all the prims (that have the schema applied on them) under the input prim path.


**Parameters:**
 — prim_path – The prim path of the rigid body. cfg – The configuration for the mass properties. stage – The stage where to find the prim. Defaults to None, in which case the current stage is used.


**Returns:**
 — True if the properties were successfully set, False otherwise.


## Joint Drive


```python
classclassclass isaaclab.sim.schemas.isaaclab.sim.schemas.isaaclab.sim.schemas.JointDrivePropertiesCfgJointDrivePropertiesCfgJointDrivePropertiesCfg[source][source][source]
```

Properties to define the drive mechanism of a joint.


See modify_joint_drive_properties()modify_joint_drive_properties() for more information.


> **Note** If the values are None, they are not modified. This is useful when you want to set only a subset of the properties and leave the rest as-is.


Attributes:


drive_typedrive_type Joint drive type to apply. max_effortmax_effort Maximum effort that can be applied to the joint (in kg-m^2/s^2). max_velocitymax_velocity Maximum velocity of the joint. stiffnessstiffness Stiffness of the joint drive. dampingdamping Damping of the joint drive.


```python
drive_typedrive_typedrive_type::: LiteralLiteral[[['force''force''force',,, 'acceleration''acceleration''acceleration']]] ||| NoneNone
```

Joint drive type to apply.


If the drive type is “force”, then the joint is driven by a force. If the drive type is “acceleration”, then the joint is driven by an acceleration (usually used for kinematic joints).


```python
max_effortmax_effortmax_effort::: floatfloat ||| NoneNone
```

Maximum effort that can be applied to the joint (in kg-m^2/s^2).


```python
max_velocitymax_velocitymax_velocity::: floatfloat ||| NoneNone
```

Maximum velocity of the joint.


The unit depends on the joint model:


- For linear joints, the unit is m/s.

- For angular joints, the unit is rad/s.


```python
stiffnessstiffnessstiffness::: floatfloat ||| NoneNone
```

Stiffness of the joint drive.


The unit depends on the joint model:


- For linear joints, the unit is kg-m/s^2 (N/m).

- For angular joints, the unit is kg-m^2/s^2/rad (N-m/rad).


```python
dampingdampingdamping::: floatfloat ||| NoneNone
```

Damping of the joint drive.


The unit depends on the joint model:


- For linear joints, the unit is kg-m/s (N-s/m).

- For angular joints, the unit is kg-m^2/s/rad (N-m-s/rad).


```python
isaaclab.sim.schemas.isaaclab.sim.schemas.isaaclab.sim.schemas.modify_joint_drive_propertiesmodify_joint_drive_propertiesmodify_joint_drive_properties((prim_pathprim_pathprim_path::: strstrstr, cfgcfgcfg::: schemas_cfg.JointDrivePropertiesCfgschemas_cfg.JointDrivePropertiesCfgschemas_cfg.JointDrivePropertiesCfg, stagestagestage::: Usd.Stage | NoneUsd.StageUsd.Stage ||| NoneNone === NoneNoneNone)) → bool→→ boolboolbool[source][source][source]
```

Modify PhysX parameters for a joint prim.


This function checks if the input prim is a prismatic or revolute joint and applies the joint drive schema on it. If the joint is a tendon (i.e., it has the PhysxTendonAxisAPIPhysxTendonAxisAPI schema applied on it), then the joint drive schema is not applied.


Based on the configuration, this method modifies the properties of the joint drive. These properties are based on the UsdPhysics.DriveAPIUsdPhysics.DriveAPI schema. For more information on the properties, please refer to the official documentation.


> **Caution** We highly recommend modifying joint properties of articulations through the functionalities in the isaaclab.actuatorsisaaclab.actuators module. The methods here are for setting simulation low-level properties only.


**Parameters:**
 — prim_path – The prim path where to apply the joint drive schema. cfg – The configuration for the joint drive. stage – The stage where to find the prim. Defaults to None, in which case the current stage is used.


**Returns:**
 — True if the properties were successfully set, False otherwise.


**Raises:**
 — ValueErrorValueError – If the input prim path is not valid.


## Fixed Tendon


```python
classclassclass isaaclab.sim.schemas.isaaclab.sim.schemas.isaaclab.sim.schemas.FixedTendonPropertiesCfgFixedTendonPropertiesCfgFixedTendonPropertiesCfg[source][source][source]
```

Properties to define fixed tendons of an articulation.


See modify_fixed_tendon_properties()modify_fixed_tendon_properties() for more information.


> **Note** If the values are None, they are not modified. This is useful when you want to set only a subset of the properties and leave the rest as-is.


Attributes:


tendon_enabledtendon_enabled Whether to enable or disable the tendon. stiffnessstiffness Spring stiffness term acting on the tendon's length. dampingdamping The damping term acting on both the tendon length and the tendon-length limits. limit_stiffnesslimit_stiffness Limit stiffness term acting on the tendon's length limits. offsetoffset Length offset term for the tendon. rest_lengthrest_length Spring rest length of the tendon.


```python
tendon_enabledtendon_enabledtendon_enabled::: boolbool ||| NoneNone
```

Whether to enable or disable the tendon.


```python
stiffnessstiffnessstiffness::: floatfloat ||| NoneNone
```

Spring stiffness term acting on the tendon’s length.


```python
dampingdampingdamping::: floatfloat ||| NoneNone
```

The damping term acting on both the tendon length and the tendon-length limits.


```python
limit_stiffnesslimit_stiffnesslimit_stiffness::: floatfloat ||| NoneNone
```

Limit stiffness term acting on the tendon’s length limits.


```python
offsetoffsetoffset::: floatfloat ||| NoneNone
```

Length offset term for the tendon.


It defines an amount to be added to the accumulated length computed for the tendon. This allows the application to actuate the tendon by shortening or lengthening it.


```python
rest_lengthrest_lengthrest_length::: floatfloat ||| NoneNone
```

Spring rest length of the tendon.


```python
isaaclab.sim.schemas.isaaclab.sim.schemas.isaaclab.sim.schemas.modify_fixed_tendon_propertiesmodify_fixed_tendon_propertiesmodify_fixed_tendon_properties((prim_pathprim_pathprim_path::: strstrstr, cfgcfgcfg::: schemas_cfg.FixedTendonPropertiesCfgschemas_cfg.FixedTendonPropertiesCfgschemas_cfg.FixedTendonPropertiesCfg, stagestagestage::: Usd.Stage | NoneUsd.StageUsd.Stage ||| NoneNone === NoneNoneNone)) → bool→→ boolboolbool[source][source][source]
```

Modify PhysX parameters for a fixed tendon attachment prim.


A fixed tendonfixed tendon can be used to link multiple degrees of freedom of articulation joints through length and limit constraints. For instance, it can be used to set up an equality constraint between a driven and passive revolute joints.


The schema comprises of attributes that belong to the PhysxTendonAxisRootAPIPhysxTendonAxisRootAPI schema.


> **Note** This function is decorated with apply_nested() that sets the properties to all the prims (that have the schema applied on them) under the input prim path.


**Parameters:**
 — prim_path – The prim path to the tendon attachment. cfg – The configuration for the tendon attachment. stage – The stage where to find the prim. Defaults to None, in which case the current stage is used.


**Returns:**
 — True if the properties were successfully set, False otherwise.


**Raises:**
 — ValueErrorValueError – If the input prim path is not valid.


## Deformable Body


```python
classclassclass isaaclab.sim.schemas.isaaclab.sim.schemas.isaaclab.sim.schemas.DeformableBodyPropertiesCfgDeformableBodyPropertiesCfgDeformableBodyPropertiesCfg[source][source][source]
```

Properties to apply to a deformable body.


A deformable body is a body that can deform under forces. The configuration allows users to specify the properties of the deformable body, such as the solver iteration counts, damping, and self-collision.


An FEM-based deformable body is created by providing a collision mesh and simulation mesh. The collision mesh is used for collision detection and the simulation mesh is used for simulation. The collision mesh is usually a simplified version of the simulation mesh.


Based on the above, the PhysX team provides APIs to either set the simulation and collision mesh directly (by specifying the points) or to simplify the collision mesh based on the simulation mesh. The simplification process involves remeshing the collision mesh and simplifying it based on the target triangle count.


Since specifying the collision mesh points directly is not a common use case, we only expose the parameters to simplify the collision mesh based on the simulation mesh. If you want to provide the collision mesh points, please open an issue on the repository and we can add support for it.


See modify_deformable_body_properties()modify_deformable_body_properties() for more information.


> **Note** If the values are NoneNone, they are not modified. This is useful when you want to set only a subset of the properties and leave the rest as-is.


Attributes:


deformable_enableddeformable_enabled Enables deformable body. kinematic_enabledkinematic_enabled Enables kinematic body. self_collisionself_collision Whether to enable or disable self-collisions for the deformable body based on the rest position distances. self_collision_filter_distanceself_collision_filter_distance Penetration value that needs to get exceeded before contacts for self collision are generated. settling_thresholdsettling_threshold Threshold vertex velocity (in m/s) under which sleep damping is applied in addition to velocity damping. sleep_dampingsleep_damping Coefficient for the additional damping term if fertex velocity drops below setting threshold. sleep_thresholdsleep_threshold The velocity threshold (in m/s) under which the vertex becomes a candidate for sleeping in the next step. solver_position_iteration_countsolver_position_iteration_count Number of the solver positional iterations per step. vertex_velocity_dampingvertex_velocity_damping Coefficient for artificial damping on the vertex velocity. simulation_hexahedral_resolutionsimulation_hexahedral_resolution The target resolution for the hexahedral mesh used for simulation. collision_simplificationcollision_simplification Whether or not to simplify the collision mesh before creating a soft body out of it. collision_simplification_remeshingcollision_simplification_remeshing Whether or not the collision mesh should be remeshed before simplification. collision_simplification_remeshing_resolutioncollision_simplification_remeshing_resolution The resolution used for remeshing. collision_simplification_target_triangle_countcollision_simplification_target_triangle_count The target triangle count used for the simplification. collision_simplification_force_conformingcollision_simplification_force_conforming Whether or not the simplification should force the output mesh to conform to the input mesh. contact_offsetcontact_offset Contact offset for the collision shape (in m). rest_offsetrest_offset Rest offset for the collision shape (in m). max_depenetration_velocitymax_depenetration_velocity Maximum depenetration velocity permitted to be introduced by the solver (in m/s).


```python
deformable_enableddeformable_enableddeformable_enabled::: boolbool ||| NoneNone
```

Enables deformable body.


```python
kinematic_enabledkinematic_enabledkinematic_enabled::: boolbool
```

Enables kinematic body. Defaults to False, which means that the body is not kinematic.


Similar to rigid bodies, this allows setting user-driven motion for the deformable body. For more information, please refer to the documentationdocumentation.


```python
self_collisionself_collisionself_collision::: boolbool ||| NoneNone
```

Whether to enable or disable self-collisions for the deformable body based on the rest position distances.


```python
self_collision_filter_distanceself_collision_filter_distanceself_collision_filter_distance::: floatfloat ||| NoneNone
```

Penetration value that needs to get exceeded before contacts for self collision are generated.


This parameter must be greater than of equal to twice the rest_offsetrest_offset value.


This value has an effect only if self_collisionself_collision is enabled.


```python
settling_thresholdsettling_thresholdsettling_threshold::: floatfloat ||| NoneNone
```

Threshold vertex velocity (in m/s) under which sleep damping is applied in addition to velocity damping.


```python
sleep_dampingsleep_dampingsleep_damping::: floatfloat ||| NoneNone
```

Coefficient for the additional damping term if fertex velocity drops below setting threshold.


```python
sleep_thresholdsleep_thresholdsleep_threshold::: floatfloat ||| NoneNone
```

The velocity threshold (in m/s) under which the vertex becomes a candidate for sleeping in the next step.


```python
solver_position_iteration_countsolver_position_iteration_countsolver_position_iteration_count::: intint ||| NoneNone
```

Number of the solver positional iterations per step. Range is [1,255]


```python
vertex_velocity_dampingvertex_velocity_dampingvertex_velocity_damping::: floatfloat ||| NoneNone
```

Coefficient for artificial damping on the vertex velocity.


This parameter can be used to approximate the effect of air drag on the deformable body.


```python
simulation_hexahedral_resolutionsimulation_hexahedral_resolutionsimulation_hexahedral_resolution::: intint
```

The target resolution for the hexahedral mesh used for simulation. Defaults to 10.


> **Note** This value is ignored if the user provides the simulation mesh points directly. However, we assume that most users will not provide the simulation mesh points directly. If you want to provide the simulation mesh directly, please set this value to NoneNone.


```python
collision_simplificationcollision_simplificationcollision_simplification::: boolbool
```

Whether or not to simplify the collision mesh before creating a soft body out of it. Defaults to True.


> **Note** This flag is ignored if the user provides the simulation mesh points directly. However, we assume that most users will not provide the simulation mesh points directly. Hence, this flag is enabled by default. If you want to provide the simulation mesh points directly, please set this flag to False.


```python
collision_simplification_remeshingcollision_simplification_remeshingcollision_simplification_remeshing::: boolbool
```

Whether or not the collision mesh should be remeshed before simplification. Defaults to True.


This parameter is ignored if collision_simplificationcollision_simplification is False.


```python
collision_simplification_remeshing_resolutioncollision_simplification_remeshing_resolutioncollision_simplification_remeshing_resolution::: intint
```

The resolution used for remeshing. Defaults to 0, which means that a heuristic is used to determine the resolution.


This parameter is ignored if collision_simplification_remeshingcollision_simplification_remeshing is False.


```python
collision_simplification_target_triangle_countcollision_simplification_target_triangle_countcollision_simplification_target_triangle_count::: intint
```

The target triangle count used for the simplification. Defaults to 0, which means that a heuristic based on the simulation_hexahedral_resolutionsimulation_hexahedral_resolution is used to determine the target count.


This parameter is ignored if collision_simplificationcollision_simplification is False.


```python
collision_simplification_force_conformingcollision_simplification_force_conformingcollision_simplification_force_conforming::: boolbool
```

Whether or not the simplification should force the output mesh to conform to the input mesh. Defaults to True.


The flag indicates that the tretrahedralizer used to generate the collision mesh should produce tetrahedra that conform to the triangle mesh. If False, the simplifier uses the output from the tretrahedralizer used.


This parameter is ignored if collision_simplificationcollision_simplification is False.


```python
contact_offsetcontact_offsetcontact_offset::: floatfloat ||| NoneNone
```

Contact offset for the collision shape (in m).


The collision detector generates contact points as soon as two shapes get closer than the sum of their contact offsets. This quantity should be non-negative which means that contact generation can potentially start before the shapes actually penetrate.


```python
rest_offsetrest_offsetrest_offset::: floatfloat ||| NoneNone
```

Rest offset for the collision shape (in m).


The rest offset quantifies how close a shape gets to others at rest, At rest, the distance between two vertically stacked objects is the sum of their rest offsets. If a pair of shapes have a positive rest offset, the shapes will be separated at rest by an air gap.


```python
max_depenetration_velocitymax_depenetration_velocitymax_depenetration_velocity::: floatfloat ||| NoneNone
```

Maximum depenetration velocity permitted to be introduced by the solver (in m/s).


```python
isaaclab.sim.schemas.isaaclab.sim.schemas.isaaclab.sim.schemas.define_deformable_body_propertiesdefine_deformable_body_propertiesdefine_deformable_body_properties((prim_pathprim_pathprim_path::: strstrstr, cfgcfgcfg::: schemas_cfg.DeformableBodyPropertiesCfgschemas_cfg.DeformableBodyPropertiesCfgschemas_cfg.DeformableBodyPropertiesCfg, stagestagestage::: Usd.Stage | NoneUsd.StageUsd.Stage ||| NoneNone === NoneNoneNone))[source][source][source]
```

Apply the deformable body schema on the input prim and set its properties.


See modify_deformable_body_properties()modify_deformable_body_properties() for more details on how the properties are set.


> **Note** If the input prim is not a mesh, this function will traverse the prim and find the first mesh under it. If no mesh or multiple meshes are found, an error is raised. This is because the deformable body schema can only be applied to a single mesh.


**Parameters:**
 — prim_path – The prim path where to apply the deformable body schema. cfg – The configuration for the deformable body. stage – The stage where to find the prim. Defaults to None, in which case the current stage is used.


**Raises:**
 — ValueErrorValueError – When the prim path is not valid. ValueErrorValueError – When the prim has no mesh or multiple meshes.


```python
isaaclab.sim.schemas.isaaclab.sim.schemas.isaaclab.sim.schemas.modify_deformable_body_propertiesmodify_deformable_body_propertiesmodify_deformable_body_properties((prim_pathprim_pathprim_path::: strstrstr, cfgcfgcfg::: schemas_cfg.DeformableBodyPropertiesCfgschemas_cfg.DeformableBodyPropertiesCfgschemas_cfg.DeformableBodyPropertiesCfg, stagestagestage::: Usd.Stage | NoneUsd.StageUsd.Stage ||| NoneNone === NoneNoneNone))[source][source][source]
```

Modify PhysX parameters for a deformable body prim.


A deformable bodydeformable body is a single body that can be simulated by PhysX. Unlike rigid bodies, deformable bodies support relative motion of the nodes in the mesh. Consequently, they can be used to simulate deformations under applied forces.


PhysX soft body simulation employs Finite Element Analysis (FEA) to simulate the deformations of the mesh. It uses two tetrahedral meshes to represent the deformable body:


1. **Simulation mesh**: This mesh is used for the simulation and is the one that is deformed by the solver.

2. **Collision mesh**: This mesh only needs to match the surface of the simulation mesh and is used for collision detection.


For most applications, we assume that the above two meshes are computed from the “render mesh” of the deformable body. The render mesh is the mesh that is visible in the scene and is used for rendering purposes. It is composed of triangles and is the one that is used to compute the above meshes based on PhysX cookings.


The schema comprises of attributes that belong to the PhysxDeformableBodyAPIPhysxDeformableBodyAPI. schemas containing the PhysX parameters for the deformable body.


> **Caution** The deformable body schema is still under development by the Omniverse team. The current implementation works with the PhysX schemas shipped with Isaac Sim 4.0.0 onwards. It may change in future releases.


> **Note** This function is decorated with apply_nested() that sets the properties to all the prims (that have the schema applied on them) under the input prim path.


**Parameters:**
 — prim_path – The prim path to the deformable body. cfg – The configuration for the deformable body. stage – The stage where to find the prim. Defaults to None, in which case the current stage is used.


**Returns:**
 — True if the properties were successfully set, False otherwise.


