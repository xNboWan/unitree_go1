# isaaclab.assets


# isaaclab.assets


Sub-package for different assets, such as rigid objects and articulations.


An asset is a physical object that can be spawned in the simulation. The class handles both
the spawning of the asset into the USD stage as well as initialization of necessary physics
handles to interact with the asset.


Upon construction of the asset instance, the prim corresponding to the asset is spawned into the
USD stage if the spawn configuration is not None. The spawn configuration is defined in the

[AssetBaseCfg.spawn](#isaaclab.assets.AssetBaseCfg.spawn)
 attribute. In case the configured
[AssetBaseCfg.prim_path](#isaaclab.assets.AssetBaseCfg.prim_path)
 is
an expression, then the prim is spawned at all the matching paths. Otherwise, a single prim is
spawned at the configured path. For more information on the spawn configuration, see the

[isaaclab.sim.spawners](isaaclab.sim.spawners.html#module-isaaclab.sim.spawners)
 module.


The asset class also registers callbacks for the stage play/stop events. These are used to
construct the physics handles for the asset as the physics engine is only available when the
stage is playing. Additionally, the class registers a callback for debug visualization of the
asset. This can be enabled by setting the
[AssetBaseCfg.debug_vis](#isaaclab.assets.AssetBaseCfg.debug_vis)
 attribute to True.


The asset class follows the following naming convention for its methods:


- **set_xxx()**: These are used to only set the buffers into the `data` instance. However, they do not write the data into the simulator. The writing of data only happens when the `write_data_to_sim()` method is called.

- **write_xxx_to_sim()**: These are used to set the buffers into the `data` instance and write the corresponding data into the simulator as well.

- **update(dt)**: These are used to update the buffers in the `data` instance. This should be called after a simulation step is performed.


The main reason to separate the
`
set
`
 and
`
write
`
 operations is to provide flexibility to the
user when they need to perform a post-processing operation of the buffers before applying them
into the simulator. A common example for this is dealing with explicit actuator models where the
specified joint targets are not directly applied to the simulator but are instead used to compute
the corresponding actuator torques.


Classes


| AssetBaseAssetBase | The base interface class for assets. |

|---|---|

| AssetBaseCfgAssetBaseCfg | The base configuration class for an asset's parameters. |

| RigidObjectRigidObject | A rigid object asset class. |

| RigidObjectDataRigidObjectData | Data container for a rigid object. |

| RigidObjectCfgRigidObjectCfg | Configuration parameters for a rigid object. |

| RigidObjectCollectionRigidObjectCollection | A rigid object collection class. |

| RigidObjectCollectionDataRigidObjectCollectionData | Data container for a rigid object collection. |

| RigidObjectCollectionCfgRigidObjectCollectionCfg | Configuration parameters for a rigid object collection. |

| ArticulationArticulation | An articulation asset class. |

| ArticulationDataArticulationData | Data container for an articulation. |

| ArticulationCfgArticulationCfg | Configuration parameters for an articulation. |

| DeformableObjectDeformableObject | A deformable object asset class. |

| DeformableObjectDataDeformableObjectData | Data container for a deformable object. |

| DeformableObjectCfgDeformableObjectCfg | Configuration parameters for a deformable object. |


## Asset Base


```python
classclassclass isaaclab.assets.isaaclab.assets.isaaclab.assets.AssetBaseAssetBaseAssetBase[source][source][source]
```

The base interface class for assets.


An asset corresponds to any physics-enabled object that can be spawned in the simulation. These include rigid objects, articulated objects, deformable objects etc. The core functionality of an asset is to provide a set of buffers that can be used to interact with the simulator. The buffers are updated by the asset class and can be written into the simulator using the their respective write methods. This allows a convenient way to perform post-processing operations on the buffers before writing them into the simulator and obtaining the corresponding simulation results.


The class handles both the spawning of the asset into the USD stage as well as initialization of necessary physics handles to interact with the asset. Upon construction of the asset instance, the prim corresponding to the asset is spawned into the USD stage if the spawn configuration is not None. The spawn configuration is defined in the AssetBaseCfg.spawnAssetBaseCfg.spawn attribute. In case the configured AssetBaseCfg.prim_pathAssetBaseCfg.prim_path is an expression, then the prim is spawned at all the matching paths. Otherwise, a single prim is spawned at the configured path. For more information on the spawn configuration, see the isaaclab.sim.spawnersisaaclab.sim.spawners module.


Unlike Isaac Sim interface, where one usually needs to call the isaacsim.core.prims.XFormPrim.initialize()isaacsim.core.prims.XFormPrim.initialize() method to initialize the PhysX handles, the asset class automatically initializes and invalidates the PhysX handles when the stage is played/stopped. This is done by registering callbacks for the stage play/stop events.


Additionally, the class registers a callback for debug visualization of the asset if a debug visualization is implemented in the asset class. This can be enabled by setting the AssetBaseCfg.debug_visAssetBaseCfg.debug_vis attribute to True. The debug visualization is implemented through the _set_debug_vis_impl() and _debug_vis_callback() methods.


Methods:


__init____init__(cfg) Initialize the asset base. set_visibilityset_visibility(visible[, env_ids]) Set the visibility of the prims corresponding to the asset. set_debug_visset_debug_vis(debug_vis) Sets whether to visualize the asset data. resetreset([env_ids]) Resets all internal buffers of selected environments. write_data_to_simwrite_data_to_sim() Writes data to the simulator. updateupdate(dt) Update the internal buffers.


Attributes:


is_initializedis_initialized Whether the asset is initialized. num_instancesnum_instances Number of instances of the asset. devicedevice Memory device for computation. datadata Data related to the asset. has_debug_vis_implementationhas_debug_vis_implementation Whether the asset has a debug visualization implemented.


```python
__init____init____init__((cfgcfgcfg::: AssetBaseCfgAssetBaseCfgAssetBaseCfg))[source][source][source]
```

Initialize the asset base.


**Parameters:**
 — cfg – The configuration class for the asset.


**Raises:**
 — RuntimeErrorRuntimeError – If no prims found at input prim path or prim path expression.


```python
propertypropertyproperty is_initializedis_initializedis_initialized::: boolbool
```

Whether the asset is initialized.


Returns True if the asset is initialized, False otherwise.


```python
abstractabstractabstract propertypropertyproperty num_instancesnum_instancesnum_instances::: intint
```

Number of instances of the asset.


This is equal to the number of asset instances per environment multiplied by the number of environments.


```python
propertypropertyproperty devicedevicedevice::: strstr
```

Memory device for computation.


```python
abstractabstractabstract propertypropertyproperty datadatadata::: AnyAny
```

Data related to the asset.


```python
propertypropertyproperty has_debug_vis_implementationhas_debug_vis_implementationhas_debug_vis_implementation::: boolbool
```

Whether the asset has a debug visualization implemented.


```python
set_visibilityset_visibilityset_visibility((visiblevisiblevisible::: boolboolbool, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set the visibility of the prims corresponding to the asset.


This operation affects the visibility of the prims corresponding to the asset in the USD stage. It is useful for toggling the visibility of the asset in the simulator. For instance, one can hide the asset when it is not being used to reduce the rendering overhead.


> **Note** This operation uses the PXR API to set the visibility of the prims. Thus, the operation may have an overhead if the number of prims is large.


**Parameters:**
 — visible – Whether to make the prims visible or not. env_ids – The indices of the object to set visibility. Defaults to None (all instances).


```python
set_debug_visset_debug_visset_debug_vis((debug_visdebug_visdebug_vis::: boolboolbool)) → bool→→ boolboolbool[source][source][source]
```

Sets whether to visualize the asset data.


**Parameters:**
 — debug_vis – Whether to visualize the asset data.


**Returns:**
 — Whether the debug visualization was successfully set. False if the asset does not support debug visualization.


```python
abstractmethodabstractmethodabstractmethod resetresetreset((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Resets all internal buffers of selected environments.


**Parameters:**
 — env_ids – The indices of the object to reset. Defaults to None (all instances).


```python
abstractmethodabstractmethodabstractmethod write_data_to_simwrite_data_to_simwrite_data_to_sim(())[source][source][source]
```

Writes data to the simulator.


```python
abstractmethodabstractmethodabstractmethod updateupdateupdate((dtdtdt::: floatfloatfloat))[source][source][source]
```

Update the internal buffers.


The time step dt is used to compute numerical derivatives of quantities such as joint accelerations which are not provided by the simulator.


**Parameters:**
 — dt – The amount of time passed from last update call.


```python
classclassclass isaaclab.assets.isaaclab.assets.isaaclab.assets.AssetBaseCfgAssetBaseCfgAssetBaseCfg[source][source][source]
```

The base configuration class for an asset’s parameters.


Please see the AssetBaseAssetBase class for more information on the asset class.


Attributes:


prim_pathprim_path Prim path (or expression) to the asset. spawnspawn Spawn configuration for the asset. init_stateinit_state Initial state of the rigid object. collision_groupcollision_group Collision group of the asset. debug_visdebug_vis Whether to enable debug visualization for the asset.


```python
prim_pathprim_pathprim_path::: strstr
```

Prim path (or expression) to the asset.


> **Note** The expression can contain the environment namespace regex {ENV_REGEX_NS} which will be replaced with the environment namespace. Example: {ENV_REGEX_NS}/Robot will be replaced with /World/envs/env_.*/Robot.


```python
spawnspawnspawn::: SpawnerCfgSpawnerCfg ||| NoneNone
```

Spawn configuration for the asset. Defaults to None.


If None, then no prims are spawned by the asset class. Instead, it is assumed that the asset is already present in the scene.


```python
init_stateinit_stateinit_state::: InitialStateCfgInitialStateCfg
```

Initial state of the rigid object. Defaults to identity pose.


```python
collision_groupcollision_groupcollision_group::: LiteralLiteral[[[000,,, ---111]]]
```

Collision group of the asset. Defaults to 0.


- `-1`: global collision group (collides with all assets in the scene).

- `0`: local collision group (collides with other assets in the same environment).


```python
debug_visdebug_visdebug_vis::: boolbool
```

Whether to enable debug visualization for the asset. Defaults to False.


## Rigid Object


```python
classclassclass isaaclab.assets.isaaclab.assets.isaaclab.assets.RigidObjectRigidObjectRigidObject[source][source][source]
```

Bases: AssetBaseAssetBase


A rigid object asset class.


Rigid objects are assets comprising of rigid bodies. They can be used to represent dynamic objects such as boxes, spheres, etc. A rigid body is described by its pose, velocity and mass distribution.


For an asset to be considered a rigid object, the root prim of the asset must have the USD RigidBodyAPIUSD RigidBodyAPI applied to it. This API is used to define the simulation properties of the rigid body. On playing the simulation, the physics engine will automatically register the rigid body and create a corresponding rigid body handle. This handle can be accessed using the root_physx_viewroot_physx_view attribute.


> **Note** For users familiar with Isaac Sim, the PhysX view class API is not the exactly same as Isaac Sim view class API. Similar to Isaac Lab, Isaac Sim wraps around the PhysX view API. However, as of now (2023.1 release), we see a large difference in initializing the view classes in Isaac Sim. This is because the view classes in Isaac Sim perform additional USD-related operations which are slow and also not required.


Attributes:


cfgcfg Configuration instance for the rigid object. datadata Data related to the asset. num_instancesnum_instances Number of instances of the asset. num_bodiesnum_bodies Number of bodies in the asset. body_namesbody_names Ordered names of bodies in the rigid object. root_physx_viewroot_physx_view Rigid body view for the asset (PhysX). instantaneous_wrench_composerinstantaneous_wrench_composer Instantaneous wrench composer. permanent_wrench_composerpermanent_wrench_composer Permanent wrench composer. devicedevice Memory device for computation. has_debug_vis_implementationhas_debug_vis_implementation Whether the asset has a debug visualization implemented. is_initializedis_initialized Whether the asset is initialized.


Methods:


__init____init__(cfg) Initialize the rigid object. resetreset([env_ids]) Resets all internal buffers of selected environments. write_data_to_simwrite_data_to_sim() Write external wrench to the simulation. updateupdate(dt) Update the internal buffers. find_bodiesfind_bodies(name_keys[, preserve_order]) Find bodies in the rigid body based on the name keys. write_root_state_to_simwrite_root_state_to_sim(root_state[, env_ids]) Set the root state over selected environment indices into the simulation. write_root_com_state_to_simwrite_root_com_state_to_sim(root_state[, ...]) Set the root center of mass state over selected environment indices into the simulation. write_root_link_state_to_simwrite_root_link_state_to_sim(root_state[, ...]) Set the root link state over selected environment indices into the simulation. write_root_pose_to_simwrite_root_pose_to_sim(root_pose[, env_ids]) Set the root pose over selected environment indices into the simulation. write_root_link_pose_to_simwrite_root_link_pose_to_sim(root_pose[, env_ids]) Set the root link pose over selected environment indices into the simulation. write_root_com_pose_to_simwrite_root_com_pose_to_sim(root_pose[, env_ids]) Set the root center of mass pose over selected environment indices into the simulation. write_root_velocity_to_simwrite_root_velocity_to_sim(root_velocity[, ...]) Set the root center of mass velocity over selected environment indices into the simulation. write_root_com_velocity_to_simwrite_root_com_velocity_to_sim(root_velocity) Set the root center of mass velocity over selected environment indices into the simulation. write_root_link_velocity_to_simwrite_root_link_velocity_to_sim(root_velocity) Set the root link velocity over selected environment indices into the simulation. set_external_force_and_torqueset_external_force_and_torque(forces, torques) Set external force and torque to apply on the asset's bodies in their local frame. set_debug_visset_debug_vis(debug_vis) Sets whether to visualize the asset data. set_visibilityset_visibility(visible[, env_ids]) Set the visibility of the prims corresponding to the asset.


```python
cfgcfgcfg::: RigidObjectCfgRigidObjectCfg
```

Configuration instance for the rigid object.


```python
__init____init____init__((cfgcfgcfg::: RigidObjectCfgRigidObjectCfgRigidObjectCfg))[source][source][source]
```

Initialize the rigid object.


**Parameters:**
 — cfg – A configuration instance.


```python
propertypropertyproperty datadatadata::: RigidObjectDataRigidObjectData
```

Data related to the asset.


```python
propertypropertyproperty num_instancesnum_instancesnum_instances::: intint
```

Number of instances of the asset.


This is equal to the number of asset instances per environment multiplied by the number of environments.


```python
propertypropertyproperty num_bodiesnum_bodiesnum_bodies::: intint
```

Number of bodies in the asset.


This is always 1 since each object is a single rigid body.


```python
propertypropertyproperty body_namesbody_namesbody_names::: listlist[[[strstr]]]
```

Ordered names of bodies in the rigid object.


```python
propertypropertyproperty root_physx_viewroot_physx_viewroot_physx_view::: omni.physics.tensors.impl.api.RigidBodyViewomni.physics.tensors.impl.api.RigidBodyView
```

Rigid body view for the asset (PhysX).


> **Note** Use this view with caution. It requires handling of tensors in a specific way.


```python
propertypropertyproperty instantaneous_wrench_composerinstantaneous_wrench_composerinstantaneous_wrench_composer::: WrenchComposerWrenchComposer
```

Instantaneous wrench composer.


Returns a WrenchComposer instance. Wrenches added or set to this wrench composer are only valid for the current simulation step. At the end of the simulation step, the wrenches set to this object are discarded. This is useful to apply forces that change all the time, things like drag forces for instance.


```python
propertypropertyproperty permanent_wrench_composerpermanent_wrench_composerpermanent_wrench_composer::: WrenchComposerWrenchComposer
```

Permanent wrench composer.


Returns a WrenchComposer instance. Wrenches added or set to this wrench composer are persistent and are applied to the simulation at every step. This is useful to apply forces that are constant over a period of time, things like the thrust of a motor for instance.


```python
resetresetreset((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Resets all internal buffers of selected environments.


**Parameters:**
 — env_ids – The indices of the object to reset. Defaults to None (all instances).


```python
write_data_to_simwrite_data_to_simwrite_data_to_sim(())[source][source][source]
```

Write external wrench to the simulation.


> **Note** We write external wrench to the simulation here since this function is called before the simulation step. This ensures that the external wrench is applied at every simulation step.


```python
updateupdateupdate((dtdtdt::: floatfloatfloat))[source][source][source]
```

Update the internal buffers.


The time step dt is used to compute numerical derivatives of quantities such as joint accelerations which are not provided by the simulator.


**Parameters:**
 — dt – The amount of time passed from last update call.


```python
find_bodiesfind_bodiesfind_bodies((name_keysname_keysname_keys::: str | Sequence[str]strstr ||| SequenceSequence[[[strstr]]], preserve_orderpreserve_orderpreserve_order::: boolboolbool === FalseFalseFalse)) → tuple[list[int], list[str]]→→ tuple[list[int], list[str]]tupletuple[[[listlist[[[intint]]],,, listlist[[[strstr]]]]]][source][source][source]
```

Find bodies in the rigid body based on the name keys.


Please check the isaaclab.utils.string_utils.resolve_matching_names() function for more information on the name matching.


**Parameters:**
 — name_keys – A regular expression or a list of regular expressions to match the body names. preserve_order – Whether to preserve the order of the name keys in the output. Defaults to False.


**Returns:**
 — A tuple of lists containing the body indices and names.


```python
write_root_state_to_simwrite_root_state_to_simwrite_root_state_to_sim((root_stateroot_stateroot_state::: torch.Tensortorch.Tensortorch.Tensor, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set the root state over selected environment indices into the simulation.


The root state comprises of the cartesian position, quaternion orientation in (w, x, y, z), and linear and angular velocity. All the quantities are in the simulation frame.


**Parameters:**
 — root_state – Root state in simulation frame. Shape is (len(env_ids), 13). env_ids – Environment indices. If None, then all indices are used.


```python
write_root_com_state_to_simwrite_root_com_state_to_simwrite_root_com_state_to_sim((root_stateroot_stateroot_state::: torch.Tensortorch.Tensortorch.Tensor, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set the root center of mass state over selected environment indices into the simulation.


The root state comprises of the cartesian position, quaternion orientation in (w, x, y, z), and linear and angular velocity. All the quantities are in the simulation frame.


**Parameters:**
 — root_state – Root state in simulation frame. Shape is (len(env_ids), 13). env_ids – Environment indices. If None, then all indices are used.


```python
write_root_link_state_to_simwrite_root_link_state_to_simwrite_root_link_state_to_sim((root_stateroot_stateroot_state::: torch.Tensortorch.Tensortorch.Tensor, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set the root link state over selected environment indices into the simulation.


The root state comprises of the cartesian position, quaternion orientation in (w, x, y, z), and linear and angular velocity. All the quantities are in the simulation frame.


**Parameters:**
 — root_state – Root state in simulation frame. Shape is (len(env_ids), 13). env_ids – Environment indices. If None, then all indices are used.


```python
write_root_pose_to_simwrite_root_pose_to_simwrite_root_pose_to_sim((root_poseroot_poseroot_pose::: torch.Tensortorch.Tensortorch.Tensor, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set the root pose over selected environment indices into the simulation.


The root pose comprises of the cartesian position and quaternion orientation in (w, x, y, z).


**Parameters:**
 — root_pose – Root link poses in simulation frame. Shape is (len(env_ids), 7). env_ids – Environment indices. If None, then all indices are used.


```python
write_root_link_pose_to_simwrite_root_link_pose_to_simwrite_root_link_pose_to_sim((root_poseroot_poseroot_pose::: torch.Tensortorch.Tensortorch.Tensor, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set the root link pose over selected environment indices into the simulation.


The root pose comprises of the cartesian position and quaternion orientation in (w, x, y, z).


**Parameters:**
 — root_pose – Root link poses in simulation frame. Shape is (len(env_ids), 7). env_ids – Environment indices. If None, then all indices are used.


```python
write_root_com_pose_to_simwrite_root_com_pose_to_simwrite_root_com_pose_to_sim((root_poseroot_poseroot_pose::: torch.Tensortorch.Tensortorch.Tensor, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set the root center of mass pose over selected environment indices into the simulation.


The root pose comprises of the cartesian position and quaternion orientation in (w, x, y, z). The orientation is the orientation of the principle axes of inertia.


**Parameters:**
 — root_pose – Root center of mass poses in simulation frame. Shape is (len(env_ids), 7). env_ids – Environment indices. If None, then all indices are used.


```python
write_root_velocity_to_simwrite_root_velocity_to_simwrite_root_velocity_to_sim((root_velocityroot_velocityroot_velocity::: torch.Tensortorch.Tensortorch.Tensor, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set the root center of mass velocity over selected environment indices into the simulation.


The velocity comprises linear velocity (x, y, z) and angular velocity (x, y, z) in that order. NOTE: This sets the velocity of the root’s center of mass rather than the roots frame.


**Parameters:**
 — root_velocity – Root center of mass velocities in simulation world frame. Shape is (len(env_ids), 6). env_ids – Environment indices. If None, then all indices are used.


```python
write_root_com_velocity_to_simwrite_root_com_velocity_to_simwrite_root_com_velocity_to_sim((root_velocityroot_velocityroot_velocity::: torch.Tensortorch.Tensortorch.Tensor, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set the root center of mass velocity over selected environment indices into the simulation.


The velocity comprises linear velocity (x, y, z) and angular velocity (x, y, z) in that order. NOTE: This sets the velocity of the root’s center of mass rather than the roots frame.


**Parameters:**
 — root_velocity – Root center of mass velocities in simulation world frame. Shape is (len(env_ids), 6). env_ids – Environment indices. If None, then all indices are used.


```python
write_root_link_velocity_to_simwrite_root_link_velocity_to_simwrite_root_link_velocity_to_sim((root_velocityroot_velocityroot_velocity::: torch.Tensortorch.Tensortorch.Tensor, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set the root link velocity over selected environment indices into the simulation.


The velocity comprises linear velocity (x, y, z) and angular velocity (x, y, z) in that order. NOTE: This sets the velocity of the root’s frame rather than the roots center of mass.


**Parameters:**
 — root_velocity – Root frame velocities in simulation world frame. Shape is (len(env_ids), 6). env_ids – Environment indices. If None, then all indices are used.


```python
set_external_force_and_torqueset_external_force_and_torqueset_external_force_and_torque((forcesforcesforces::: torch.Tensortorch.Tensortorch.Tensor, torquestorquestorques::: torch.Tensortorch.Tensortorch.Tensor, positionspositionspositions::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone, body_idsbody_idsbody_ids::: Sequence[int] | slice | NoneSequenceSequence[[[intint]]] ||| sliceslice ||| NoneNone === NoneNoneNone, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone, is_globalis_globalis_global::: boolboolbool === FalseFalseFalse))[source][source][source]
```

Set external force and torque to apply on the asset’s bodies in their local frame.


For many applications, we want to keep the applied external force on rigid bodies constant over a period of time (for instance, during the policy control). This function allows us to store the external force and torque into buffers which are then applied to the simulation at every step. Optionally, set the position to apply the external wrench at (in the local link frame of the bodies).


> **Caution** If the function is called with empty forces and torques, then this function disables the application of external wrench to the simulation. # example of disabling external wrench asset.set_external_force_and_torque(forces=torch.zeros(0, 3), torques=torch.zeros(0, 3))


> **Note** This function does not apply the external wrench to the simulation. It only fills the buffers with the desired values. To apply the external wrench, call the write_data_to_sim()write_data_to_sim() function right before the simulation step.


**Parameters:**
 — forces – External forces in bodies’ local frame. Shape is (len(env_ids), len(body_ids), 3). torques – External torques in bodies’ local frame. Shape is (len(env_ids), len(body_ids), 3). positions – External wrench positions in bodies’ local frame. Shape is (len(env_ids), len(body_ids), 3). Defaults to None. body_ids – Body indices to apply external wrench to. Defaults to None (all bodies). env_ids – Environment indices to apply external wrench to. Defaults to None (all instances). is_global – Whether to apply the external wrench in the global frame. Defaults to False. If set to False, the external wrench is applied in the link frame of the bodies.


```python
propertypropertyproperty devicedevicedevice::: strstr
```

Memory device for computation.


```python
propertypropertyproperty has_debug_vis_implementationhas_debug_vis_implementationhas_debug_vis_implementation::: boolbool
```

Whether the asset has a debug visualization implemented.


```python
propertypropertyproperty is_initializedis_initializedis_initialized::: boolbool
```

Whether the asset is initialized.


Returns True if the asset is initialized, False otherwise.


```python
set_debug_visset_debug_visset_debug_vis((debug_visdebug_visdebug_vis::: boolboolbool)) → bool→→ boolboolbool
```

Sets whether to visualize the asset data.


**Parameters:**
 — debug_vis – Whether to visualize the asset data.


**Returns:**
 — Whether the debug visualization was successfully set. False if the asset does not support debug visualization.


```python
set_visibilityset_visibilityset_visibility((visiblevisiblevisible::: boolboolbool, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))
```

Set the visibility of the prims corresponding to the asset.


This operation affects the visibility of the prims corresponding to the asset in the USD stage. It is useful for toggling the visibility of the asset in the simulator. For instance, one can hide the asset when it is not being used to reduce the rendering overhead.


> **Note** This operation uses the PXR API to set the visibility of the prims. Thus, the operation may have an overhead if the number of prims is large.


**Parameters:**
 — visible – Whether to make the prims visible or not. env_ids – The indices of the object to set visibility. Defaults to None (all instances).


```python
classclassclass isaaclab.assets.isaaclab.assets.isaaclab.assets.RigidObjectDataRigidObjectDataRigidObjectData[source][source][source]
```

Bases: objectobject


Data container for a rigid object.


This class contains the data for a rigid object in the simulation. The data includes the state of the root rigid body and the state of all the bodies in the object. The data is stored in the simulation world frame unless otherwise specified.


For a rigid body, there are two frames of reference that are used:


- Actor frame: The frame of reference of the rigid body prim. This typically corresponds to the Xform prim with the rigid body schema.

- Center of mass frame: The frame of reference of the center of mass of the rigid body.


Depending on the settings of the simulation, the actor frame and the center of mass frame may be the same. This needs to be taken into account when interpreting the data.


The data is lazily updated, meaning that the data is only updated when it is accessed. This is useful when the data is expensive to compute or retrieve. The data is updated when the timestamp of the buffer is older than the current simulation timestamp. The timestamp is updated whenever the data is updated.


Methods:


updateupdate(dt) Updates the data for the rigid object.


Attributes:


body_namesbody_names Body names in the order parsed by the simulation view. default_root_statedefault_root_state Default root state [pos, quat, lin_vel, ang_vel] in local environment frame. default_massdefault_mass Default mass read from the simulation. default_inertiadefault_inertia Default inertia tensor read from the simulation. root_link_pose_wroot_link_pose_w Root link pose [pos, quat] in simulation world frame. root_link_vel_wroot_link_vel_w Root link velocity [lin_vel, ang_vel] in simulation world frame. root_com_pose_wroot_com_pose_w Root center of mass pose [pos, quat] in simulation world frame. root_com_vel_wroot_com_vel_w Root center of mass velocity [lin_vel, ang_vel] in simulation world frame. root_state_wroot_state_w Root state [pos, quat, lin_vel, ang_vel] in simulation world frame. root_link_state_wroot_link_state_w Root state [pos, quat, lin_vel, ang_vel] in simulation world frame. root_com_state_wroot_com_state_w Root center of mass state [pos, quat, lin_vel, ang_vel] in simulation world frame. body_link_pose_wbody_link_pose_w Body link pose [pos, quat] in simulation world frame. body_link_vel_wbody_link_vel_w Body link velocity [lin_vel, ang_vel] in simulation world frame. body_com_pose_wbody_com_pose_w Body center of mass pose [pos, quat] in simulation world frame. body_com_vel_wbody_com_vel_w Body center of mass velocity [lin_vel, ang_vel] in simulation world frame. body_state_wbody_state_w State of all bodies [pos, quat, lin_vel, ang_vel] in simulation world frame. body_link_state_wbody_link_state_w State of all bodies [pos, quat, lin_vel, ang_vel] in simulation world frame. body_com_state_wbody_com_state_w State of all bodies [pos, quat, lin_vel, ang_vel] in simulation world frame. body_com_acc_wbody_com_acc_w Acceleration of all bodies [lin_acc, ang_acc] in the simulation world frame. body_com_pose_bbody_com_pose_b Center of mass pose [pos, quat] of all bodies in their respective body's link frames. projected_gravity_bprojected_gravity_b Projection of the gravity direction on base frame. heading_wheading_w Yaw heading of the base frame (in radians). root_link_lin_vel_broot_link_lin_vel_b Root link linear velocity in base frame. root_link_ang_vel_broot_link_ang_vel_b Root link angular velocity in base world frame. root_com_lin_vel_broot_com_lin_vel_b Root center of mass linear velocity in base frame. root_com_ang_vel_broot_com_ang_vel_b Root center of mass angular velocity in base world frame. root_link_pos_wroot_link_pos_w Root link position in simulation world frame. root_link_quat_wroot_link_quat_w Root link orientation (w, x, y, z) in simulation world frame. root_link_lin_vel_wroot_link_lin_vel_w Root linear velocity in simulation world frame. root_link_ang_vel_wroot_link_ang_vel_w Root link angular velocity in simulation world frame. root_com_pos_wroot_com_pos_w Root center of mass position in simulation world frame. root_com_quat_wroot_com_quat_w Root center of mass orientation (w, x, y, z) in simulation world frame. root_com_lin_vel_wroot_com_lin_vel_w Root center of mass linear velocity in simulation world frame. root_com_ang_vel_wroot_com_ang_vel_w Root center of mass angular velocity in simulation world frame. body_link_pos_wbody_link_pos_w Positions of all bodies in simulation world frame. body_link_quat_wbody_link_quat_w Orientation (w, x, y, z) of all bodies in simulation world frame. body_link_lin_vel_wbody_link_lin_vel_w Linear velocity of all bodies in simulation world frame. body_link_ang_vel_wbody_link_ang_vel_w Angular velocity of all bodies in simulation world frame. body_com_pos_wbody_com_pos_w Positions of all bodies in simulation world frame. body_com_quat_wbody_com_quat_w Orientation (w, x, y, z) of the principle axis of inertia of all bodies in simulation world frame. body_com_lin_vel_wbody_com_lin_vel_w Linear velocity of all bodies in simulation world frame. body_com_ang_vel_wbody_com_ang_vel_w Angular velocity of all bodies in simulation world frame. body_com_lin_acc_wbody_com_lin_acc_w Linear acceleration of all bodies in simulation world frame. body_com_ang_acc_wbody_com_ang_acc_w Angular acceleration of all bodies in simulation world frame. body_com_pos_bbody_com_pos_b Center of mass position of all of the bodies in their respective link frames. body_com_quat_bbody_com_quat_b Orientation (w, x, y, z) of the principle axis of inertia of all of the bodies in their respective link frames. root_pose_wroot_pose_w Same as root_link_pose_wroot_link_pose_w. root_pos_wroot_pos_w Same as root_link_pos_wroot_link_pos_w. root_quat_wroot_quat_w Same as root_link_quat_wroot_link_quat_w. root_vel_wroot_vel_w Same as root_com_vel_wroot_com_vel_w. root_lin_vel_wroot_lin_vel_w Same as root_com_lin_vel_wroot_com_lin_vel_w. root_ang_vel_wroot_ang_vel_w Same as root_com_ang_vel_wroot_com_ang_vel_w. root_lin_vel_broot_lin_vel_b Same as root_com_lin_vel_broot_com_lin_vel_b. root_ang_vel_broot_ang_vel_b Same as root_com_ang_vel_broot_com_ang_vel_b. body_pose_wbody_pose_w Same as body_link_pose_wbody_link_pose_w. body_pos_wbody_pos_w Same as body_link_pos_wbody_link_pos_w. body_quat_wbody_quat_w Same as body_link_quat_wbody_link_quat_w. body_vel_wbody_vel_w Same as body_com_vel_wbody_com_vel_w. body_lin_vel_wbody_lin_vel_w Same as body_com_lin_vel_wbody_com_lin_vel_w. body_ang_vel_wbody_ang_vel_w Same as body_com_ang_vel_wbody_com_ang_vel_w. body_acc_wbody_acc_w Same as body_com_acc_wbody_com_acc_w. body_lin_acc_wbody_lin_acc_w Same as body_com_lin_acc_wbody_com_lin_acc_w. body_ang_acc_wbody_ang_acc_w Same as body_com_ang_acc_wbody_com_ang_acc_w. com_pos_bcom_pos_b Same as body_com_pos_bbody_com_pos_b. com_quat_bcom_quat_b Same as body_com_quat_bbody_com_quat_b.


```python
updateupdateupdate((dtdtdt::: floatfloatfloat))[source][source][source]
```

Updates the data for the rigid object.


**Parameters:**
 — dt – The time step for the update. This must be a positive value.


```python
body_namesbody_namesbody_names::: listlist[[[strstr]]] === NoneNone
```

Body names in the order parsed by the simulation view.


```python
default_root_statedefault_root_statedefault_root_state::: torch.Tensortorch.Tensor === NoneNone
```

Default root state [pos, quat, lin_vel, ang_vel] in local environment frame. Shape is (num_instances, 13).


The position and quaternion are of the rigid body’s actor frame. Meanwhile, the linear and angular velocities are of the center of mass frame.


```python
default_massdefault_massdefault_mass::: torch.Tensortorch.Tensor === NoneNone
```

Default mass read from the simulation. Shape is (num_instances, 1).


```python
default_inertiadefault_inertiadefault_inertia::: torch.Tensortorch.Tensor === NoneNone
```

Default inertia tensor read from the simulation. Shape is (num_instances, 9).


The inertia tensor should be given with respect to the center of mass, expressed in the rigid body’s actor frame. The values are stored in the order \([I_{xx}, I_{yx}, I_{zx}, I_{xy}, I_{yy}, I_{zy}, I_{xz}, I_{yz}, I_{zz}]\). However, due to the symmetry of inertia tensors, row- and column-major orders are equivalent.


This quantity is parsed from the USD schema at the time of initialization.


```python
propertypropertyproperty root_link_pose_wroot_link_pose_wroot_link_pose_w::: torch.Tensortorch.Tensor
```

Root link pose [pos, quat] in simulation world frame. Shape is (num_instances, 7).


This quantity is the pose of the actor frame of the root rigid body relative to the world. The orientation is provided in (w, x, y, z) format.


```python
propertypropertyproperty root_link_vel_wroot_link_vel_wroot_link_vel_w::: torch.Tensortorch.Tensor
```

Root link velocity [lin_vel, ang_vel] in simulation world frame. Shape is (num_instances, 6).


This quantity contains the linear and angular velocities of the actor frame of the root rigid body relative to the world.


```python
propertypropertyproperty root_com_pose_wroot_com_pose_wroot_com_pose_w::: torch.Tensortorch.Tensor
```

Root center of mass pose [pos, quat] in simulation world frame. Shape is (num_instances, 7).


This quantity is the pose of the center of mass frame of the root rigid body relative to the world. The orientation is provided in (w, x, y, z) format.


```python
propertypropertyproperty root_com_vel_wroot_com_vel_wroot_com_vel_w::: torch.Tensortorch.Tensor
```

Root center of mass velocity [lin_vel, ang_vel] in simulation world frame. Shape is (num_instances, 6).


This quantity contains the linear and angular velocities of the root rigid body’s center of mass frame relative to the world.


```python
propertypropertyproperty root_state_wroot_state_wroot_state_w::: torch.Tensortorch.Tensor
```

Root state [pos, quat, lin_vel, ang_vel] in simulation world frame. Shape is (num_instances, 13).


The position and orientation are of the rigid body’s actor frame. Meanwhile, the linear and angular velocities are of the rigid body’s center of mass frame.


```python
propertypropertyproperty root_link_state_wroot_link_state_wroot_link_state_w::: torch.Tensortorch.Tensor
```

Root state [pos, quat, lin_vel, ang_vel] in simulation world frame. Shape is (num_instances, 13).


The position, quaternion, and linear/angular velocity are of the rigid body root frame relative to the world. The orientation is provided in (w, x, y, z) format.


```python
propertypropertyproperty root_com_state_wroot_com_state_wroot_com_state_w::: torch.Tensortorch.Tensor
```

Root center of mass state [pos, quat, lin_vel, ang_vel] in simulation world frame. Shape is (num_instances, 13).


The position, quaternion, and linear/angular velocity are of the rigid body’s center of mass frame relative to the world. Center of mass frame is the orientation principle axes of inertia.


```python
propertypropertyproperty body_link_pose_wbody_link_pose_wbody_link_pose_w::: torch.Tensortorch.Tensor
```

Body link pose [pos, quat] in simulation world frame. Shape is (num_instances, 1, 7).


This quantity is the pose of the actor frame of the rigid body relative to the world. The orientation is provided in (w, x, y, z) format.


```python
propertypropertyproperty body_link_vel_wbody_link_vel_wbody_link_vel_w::: torch.Tensortorch.Tensor
```

Body link velocity [lin_vel, ang_vel] in simulation world frame. Shape is (num_instances, 1, 6).


This quantity contains the linear and angular velocities of the actor frame of the root rigid body relative to the world.


```python
propertypropertyproperty body_com_pose_wbody_com_pose_wbody_com_pose_w::: torch.Tensortorch.Tensor
```

Body center of mass pose [pos, quat] in simulation world frame. Shape is (num_instances, 1, 7).


This quantity is the pose of the center of mass frame of the rigid body relative to the world. The orientation is provided in (w, x, y, z) format.


```python
propertypropertyproperty body_com_vel_wbody_com_vel_wbody_com_vel_w::: torch.Tensortorch.Tensor
```

Body center of mass velocity [lin_vel, ang_vel] in simulation world frame. Shape is (num_instances, 1, 6).


This quantity contains the linear and angular velocities of the root rigid body’s center of mass frame relative to the world.


```python
propertypropertyproperty body_state_wbody_state_wbody_state_w::: torch.Tensortorch.Tensor
```

State of all bodies [pos, quat, lin_vel, ang_vel] in simulation world frame. Shape is (num_instances, 1, 13).


The position and orientation are of the rigid bodies’ actor frame. Meanwhile, the linear and angular velocities are of the rigid bodies’ center of mass frame.


```python
propertypropertyproperty body_link_state_wbody_link_state_wbody_link_state_w::: torch.Tensortorch.Tensor
```

State of all bodies [pos, quat, lin_vel, ang_vel] in simulation world frame. Shape is (num_instances, 1, 13).


The position, quaternion, and linear/angular velocity are of the body’s link frame relative to the world. The orientation is provided in (w, x, y, z) format.


```python
propertypropertyproperty body_com_state_wbody_com_state_wbody_com_state_w::: torch.Tensortorch.Tensor
```

State of all bodies [pos, quat, lin_vel, ang_vel] in simulation world frame. Shape is (num_instances, num_bodies, 13).


The position, quaternion, and linear/angular velocity are of the body’s center of mass frame relative to the world. Center of mass frame is assumed to be the same orientation as the link rather than the orientation of the principle inertia. The orientation is provided in (w, x, y, z) format.


```python
propertypropertyproperty body_com_acc_wbody_com_acc_wbody_com_acc_w::: torch.Tensortorch.Tensor
```

Acceleration of all bodies [lin_acc, ang_acc] in the simulation world frame. Shape is (num_instances, 1, 6).


This quantity is the acceleration of the rigid bodies’ center of mass frame relative to the world.


```python
propertypropertyproperty body_com_pose_bbody_com_pose_bbody_com_pose_b::: torch.Tensortorch.Tensor
```

Center of mass pose [pos, quat] of all bodies in their respective body’s link frames. Shape is (num_instances, 1, 7).


This quantity is the pose of the center of mass frame of the rigid body relative to the body’s link frame. The orientation is provided in (w, x, y, z) format.


```python
propertypropertyproperty projected_gravity_bprojected_gravity_bprojected_gravity_b::: torch.Tensortorch.Tensor
```

Projection of the gravity direction on base frame. Shape is (num_instances, 3).


```python
propertypropertyproperty heading_wheading_wheading_w::: torch.Tensortorch.Tensor
```

Yaw heading of the base frame (in radians). Shape is (num_instances,).


> **Note** This quantity is computed by assuming that the forward-direction of the base frame is along x-direction, i.e. \((1, 0, 0)\).


```python
propertypropertyproperty root_link_lin_vel_broot_link_lin_vel_broot_link_lin_vel_b::: torch.Tensortorch.Tensor
```

Root link linear velocity in base frame. Shape is (num_instances, 3).


This quantity is the linear velocity of the actor frame of the root rigid body frame with respect to the rigid body’s actor frame.


```python
propertypropertyproperty root_link_ang_vel_broot_link_ang_vel_broot_link_ang_vel_b::: torch.Tensortorch.Tensor
```

Root link angular velocity in base world frame. Shape is (num_instances, 3).


This quantity is the angular velocity of the actor frame of the root rigid body frame with respect to the rigid body’s actor frame.


```python
propertypropertyproperty root_com_lin_vel_broot_com_lin_vel_broot_com_lin_vel_b::: torch.Tensortorch.Tensor
```

Root center of mass linear velocity in base frame. Shape is (num_instances, 3).


This quantity is the linear velocity of the root rigid body’s center of mass frame with respect to the rigid body’s actor frame.


```python
propertypropertyproperty root_com_ang_vel_broot_com_ang_vel_broot_com_ang_vel_b::: torch.Tensortorch.Tensor
```

Root center of mass angular velocity in base world frame. Shape is (num_instances, 3).


This quantity is the angular velocity of the root rigid body’s center of mass frame with respect to the rigid body’s actor frame.


```python
propertypropertyproperty root_link_pos_wroot_link_pos_wroot_link_pos_w::: torch.Tensortorch.Tensor
```

Root link position in simulation world frame. Shape is (num_instances, 3).


This quantity is the position of the actor frame of the root rigid body relative to the world.


```python
propertypropertyproperty root_link_quat_wroot_link_quat_wroot_link_quat_w::: torch.Tensortorch.Tensor
```

Root link orientation (w, x, y, z) in simulation world frame. Shape is (num_instances, 4).


This quantity is the orientation of the actor frame of the root rigid body.


```python
propertypropertyproperty root_link_lin_vel_wroot_link_lin_vel_wroot_link_lin_vel_w::: torch.Tensortorch.Tensor
```

Root linear velocity in simulation world frame. Shape is (num_instances, 3).


This quantity is the linear velocity of the root rigid body’s actor frame relative to the world.


```python
propertypropertyproperty root_link_ang_vel_wroot_link_ang_vel_wroot_link_ang_vel_w::: torch.Tensortorch.Tensor
```

Root link angular velocity in simulation world frame. Shape is (num_instances, 3).


This quantity is the angular velocity of the actor frame of the root rigid body relative to the world.


```python
propertypropertyproperty root_com_pos_wroot_com_pos_wroot_com_pos_w::: torch.Tensortorch.Tensor
```

Root center of mass position in simulation world frame. Shape is (num_instances, 3).


This quantity is the position of the actor frame of the root rigid body relative to the world.


```python
propertypropertyproperty root_com_quat_wroot_com_quat_wroot_com_quat_w::: torch.Tensortorch.Tensor
```

Root center of mass orientation (w, x, y, z) in simulation world frame. Shape is (num_instances, 4).


This quantity is the orientation of the actor frame of the root rigid body relative to the world.


```python
propertypropertyproperty root_com_lin_vel_wroot_com_lin_vel_wroot_com_lin_vel_w::: torch.Tensortorch.Tensor
```

Root center of mass linear velocity in simulation world frame. Shape is (num_instances, 3).


This quantity is the linear velocity of the root rigid body’s center of mass frame relative to the world.


```python
propertypropertyproperty root_com_ang_vel_wroot_com_ang_vel_wroot_com_ang_vel_w::: torch.Tensortorch.Tensor
```

Root center of mass angular velocity in simulation world frame. Shape is (num_instances, 3).


This quantity is the angular velocity of the root rigid body’s center of mass frame relative to the world.


```python
propertypropertyproperty body_link_pos_wbody_link_pos_wbody_link_pos_w::: torch.Tensortorch.Tensor
```

Positions of all bodies in simulation world frame. Shape is (num_instances, 1, 3).


This quantity is the position of the rigid bodies’ actor frame relative to the world.


```python
propertypropertyproperty body_link_quat_wbody_link_quat_wbody_link_quat_w::: torch.Tensortorch.Tensor
```

Orientation (w, x, y, z) of all bodies in simulation world frame. Shape is (num_instances, 1, 4).


This quantity is the orientation of the rigid bodies’ actor frame relative to the world.


```python
propertypropertyproperty body_link_lin_vel_wbody_link_lin_vel_wbody_link_lin_vel_w::: torch.Tensortorch.Tensor
```

Linear velocity of all bodies in simulation world frame. Shape is (num_instances, 1, 3).


This quantity is the linear velocity of the rigid bodies’ center of mass frame relative to the world.


```python
propertypropertyproperty body_link_ang_vel_wbody_link_ang_vel_wbody_link_ang_vel_w::: torch.Tensortorch.Tensor
```

Angular velocity of all bodies in simulation world frame. Shape is (num_instances, 1, 3).


This quantity is the angular velocity of the rigid bodies’ center of mass frame relative to the world.


```python
propertypropertyproperty body_com_pos_wbody_com_pos_wbody_com_pos_w::: torch.Tensortorch.Tensor
```

Positions of all bodies in simulation world frame. Shape is (num_instances, 1, 3).


This quantity is the position of the rigid bodies’ actor frame.


```python
propertypropertyproperty body_com_quat_wbody_com_quat_wbody_com_quat_w::: torch.Tensortorch.Tensor
```

Orientation (w, x, y, z) of the principle axis of inertia of all bodies in simulation world frame.


Shape is (num_instances, 1, 4). This quantity is the orientation of the rigid bodies’ actor frame.


```python
propertypropertyproperty body_com_lin_vel_wbody_com_lin_vel_wbody_com_lin_vel_w::: torch.Tensortorch.Tensor
```

Linear velocity of all bodies in simulation world frame. Shape is (num_instances, 1, 3).


This quantity is the linear velocity of the rigid bodies’ center of mass frame.


```python
propertypropertyproperty body_com_ang_vel_wbody_com_ang_vel_wbody_com_ang_vel_w::: torch.Tensortorch.Tensor
```

Angular velocity of all bodies in simulation world frame. Shape is (num_instances, 1, 3).


This quantity is the angular velocity of the rigid bodies’ center of mass frame.


```python
propertypropertyproperty body_com_lin_acc_wbody_com_lin_acc_wbody_com_lin_acc_w::: torch.Tensortorch.Tensor
```

Linear acceleration of all bodies in simulation world frame. Shape is (num_instances, 1, 3).


This quantity is the linear acceleration of the rigid bodies’ center of mass frame.


```python
propertypropertyproperty body_com_ang_acc_wbody_com_ang_acc_wbody_com_ang_acc_w::: torch.Tensortorch.Tensor
```

Angular acceleration of all bodies in simulation world frame. Shape is (num_instances, 1, 3).


This quantity is the angular acceleration of the rigid bodies’ center of mass frame.


```python
propertypropertyproperty body_com_pos_bbody_com_pos_bbody_com_pos_b::: torch.Tensortorch.Tensor
```

Center of mass position of all of the bodies in their respective link frames. Shape is (num_instances, 1, 3).


This quantity is the center of mass location relative to its body’slink frame.


```python
propertypropertyproperty body_com_quat_bbody_com_quat_bbody_com_quat_b::: torch.Tensortorch.Tensor
```

Orientation (w, x, y, z) of the principle axis of inertia of all of the bodies in their respective link frames. Shape is (num_instances, 1, 4).


This quantity is the orientation of the principles axes of inertia relative to its body’s link frame.


```python
propertypropertyproperty root_pose_wroot_pose_wroot_pose_w::: torch.Tensortorch.Tensor
```

Same as root_link_pose_wroot_link_pose_w.


```python
propertypropertyproperty root_pos_wroot_pos_wroot_pos_w::: torch.Tensortorch.Tensor
```

Same as root_link_pos_wroot_link_pos_w.


```python
propertypropertyproperty root_quat_wroot_quat_wroot_quat_w::: torch.Tensortorch.Tensor
```

Same as root_link_quat_wroot_link_quat_w.


```python
propertypropertyproperty root_vel_wroot_vel_wroot_vel_w::: torch.Tensortorch.Tensor
```

Same as root_com_vel_wroot_com_vel_w.


```python
propertypropertyproperty root_lin_vel_wroot_lin_vel_wroot_lin_vel_w::: torch.Tensortorch.Tensor
```

Same as root_com_lin_vel_wroot_com_lin_vel_w.


```python
propertypropertyproperty root_ang_vel_wroot_ang_vel_wroot_ang_vel_w::: torch.Tensortorch.Tensor
```

Same as root_com_ang_vel_wroot_com_ang_vel_w.


```python
propertypropertyproperty root_lin_vel_broot_lin_vel_broot_lin_vel_b::: torch.Tensortorch.Tensor
```

Same as root_com_lin_vel_broot_com_lin_vel_b.


```python
propertypropertyproperty root_ang_vel_broot_ang_vel_broot_ang_vel_b::: torch.Tensortorch.Tensor
```

Same as root_com_ang_vel_broot_com_ang_vel_b.


```python
propertypropertyproperty body_pose_wbody_pose_wbody_pose_w::: torch.Tensortorch.Tensor
```

Same as body_link_pose_wbody_link_pose_w.


```python
propertypropertyproperty body_pos_wbody_pos_wbody_pos_w::: torch.Tensortorch.Tensor
```

Same as body_link_pos_wbody_link_pos_w.


```python
propertypropertyproperty body_quat_wbody_quat_wbody_quat_w::: torch.Tensortorch.Tensor
```

Same as body_link_quat_wbody_link_quat_w.


```python
propertypropertyproperty body_vel_wbody_vel_wbody_vel_w::: torch.Tensortorch.Tensor
```

Same as body_com_vel_wbody_com_vel_w.


```python
propertypropertyproperty body_lin_vel_wbody_lin_vel_wbody_lin_vel_w::: torch.Tensortorch.Tensor
```

Same as body_com_lin_vel_wbody_com_lin_vel_w.


```python
propertypropertyproperty body_ang_vel_wbody_ang_vel_wbody_ang_vel_w::: torch.Tensortorch.Tensor
```

Same as body_com_ang_vel_wbody_com_ang_vel_w.


```python
propertypropertyproperty body_acc_wbody_acc_wbody_acc_w::: torch.Tensortorch.Tensor
```

Same as body_com_acc_wbody_com_acc_w.


```python
propertypropertyproperty body_lin_acc_wbody_lin_acc_wbody_lin_acc_w::: torch.Tensortorch.Tensor
```

Same as body_com_lin_acc_wbody_com_lin_acc_w.


```python
propertypropertyproperty body_ang_acc_wbody_ang_acc_wbody_ang_acc_w::: torch.Tensortorch.Tensor
```

Same as body_com_ang_acc_wbody_com_ang_acc_w.


```python
propertypropertyproperty com_pos_bcom_pos_bcom_pos_b::: torch.Tensortorch.Tensor
```

Same as body_com_pos_bbody_com_pos_b.


```python
propertypropertyproperty com_quat_bcom_quat_bcom_quat_b::: torch.Tensortorch.Tensor
```

Same as body_com_quat_bbody_com_quat_b.


```python
classclassclass isaaclab.assets.isaaclab.assets.isaaclab.assets.RigidObjectCfgRigidObjectCfgRigidObjectCfg[source][source][source]
```

Bases: AssetBaseCfgAssetBaseCfg


Configuration parameters for a rigid object.


Classes:


InitialStateCfgInitialStateCfg Initial state of the rigid body.


Attributes:


prim_pathprim_path Prim path (or expression) to the asset. spawnspawn Spawn configuration for the asset. collision_groupcollision_group Collision group of the asset. debug_visdebug_vis Whether to enable debug visualization for the asset. init_stateinit_state Initial state of the rigid object.


```python
classclassclass InitialStateCfgInitialStateCfgInitialStateCfg[source][source][source]
```

Bases: InitialStateCfgInitialStateCfg


Initial state of the rigid body.


Attributes:


lin_vellin_vel Linear velocity of the root in simulation world frame. ang_velang_vel Angular velocity of the root in simulation world frame. pospos Position of the root in simulation world frame. rotrot Quaternion rotation (w, x, y, z) of the root in simulation world frame.


```python
lin_vellin_vellin_vel::: tupletuple[[[floatfloat,,, floatfloat,,, floatfloat]]]
```

Linear velocity of the root in simulation world frame. Defaults to (0.0, 0.0, 0.0).


```python
ang_velang_velang_vel::: tupletuple[[[floatfloat,,, floatfloat,,, floatfloat]]]
```

Angular velocity of the root in simulation world frame. Defaults to (0.0, 0.0, 0.0).


```python
pospospos::: tupletuple[[[floatfloat,,, floatfloat,,, floatfloat]]]
```

Position of the root in simulation world frame. Defaults to (0.0, 0.0, 0.0).


```python
rotrotrot::: tupletuple[[[floatfloat,,, floatfloat,,, floatfloat,,, floatfloat]]]
```

Quaternion rotation (w, x, y, z) of the root in simulation world frame. Defaults to (1.0, 0.0, 0.0, 0.0).


```python
prim_pathprim_pathprim_path::: strstr
```

Prim path (or expression) to the asset.


> **Note** The expression can contain the environment namespace regex {ENV_REGEX_NS} which will be replaced with the environment namespace. Example: {ENV_REGEX_NS}/Robot will be replaced with /World/envs/env_.*/Robot.


```python
spawnspawnspawn::: SpawnerCfgSpawnerCfg ||| NoneNone
```

Spawn configuration for the asset. Defaults to None.


If None, then no prims are spawned by the asset class. Instead, it is assumed that the asset is already present in the scene.


```python
collision_groupcollision_groupcollision_group::: LiteralLiteral[[[000,,, ---111]]]
```

Collision group of the asset. Defaults to 0.


- `-1`: global collision group (collides with all assets in the scene).

- `0`: local collision group (collides with other assets in the same environment).


```python
debug_visdebug_visdebug_vis::: boolbool
```

Whether to enable debug visualization for the asset. Defaults to False.


```python
init_stateinit_stateinit_state::: InitialStateCfgInitialStateCfg
```

Initial state of the rigid object. Defaults to identity pose with zero velocity.


## Rigid Object Collection


```python
classclassclass isaaclab.assets.isaaclab.assets.isaaclab.assets.RigidObjectCollectionRigidObjectCollectionRigidObjectCollection[source][source][source]
```

Bases: AssetBaseAssetBase


A rigid object collection class.


This class represents a collection of rigid objects in the simulation, where the state of the rigid objects can be accessed and modified using a batched (env_ids, object_ids) API.


For each rigid body in the collection, the root prim of the asset must have the USD RigidBodyAPIUSD RigidBodyAPI applied to it. This API is used to define the simulation properties of the rigid bodies. On playing the simulation, the physics engine will automatically register the rigid bodies and create a corresponding rigid body handle. This handle can be accessed using the root_physx_viewroot_physx_view attribute.


Rigid objects in the collection are uniquely identified via the key of the dictionary rigid_objectsrigid_objects in the RigidObjectCollectionCfgRigidObjectCollectionCfg configuration class. This differs from the RigidObjectRigidObject class, where a rigid object is identified by the name of the Xform where the USD RigidBodyAPIUSD RigidBodyAPI is applied. This would not be possible for the rigid object collection since the rigid_objectsrigid_objects dictionary could contain the same rigid object multiple times, leading to ambiguity.


Methods:


__init____init__(cfg) Initialize the rigid object collection. resetreset([env_ids, object_ids]) Resets all internal buffers of selected environments and objects. write_data_to_simwrite_data_to_sim() Write external wrench to the simulation. updateupdate(dt) Update the internal buffers. find_objectsfind_objects(name_keys[, preserve_order]) Find objects in the collection based on the name keys. write_object_state_to_simwrite_object_state_to_sim(object_state[, ...]) Set the object state over selected environment and object indices into the simulation. write_object_com_state_to_simwrite_object_com_state_to_sim(object_state) Set the object center of mass state over selected environment indices into the simulation. write_object_link_state_to_simwrite_object_link_state_to_sim(object_state) Set the object link state over selected environment indices into the simulation. write_object_pose_to_simwrite_object_pose_to_sim(object_pose[, ...]) Set the object pose over selected environment and object indices into the simulation. write_object_link_pose_to_simwrite_object_link_pose_to_sim(object_pose[, ...]) Set the object pose over selected environment and object indices into the simulation. write_object_com_pose_to_simwrite_object_com_pose_to_sim(object_pose[, ...]) Set the object center of mass pose over selected environment indices into the simulation. write_object_velocity_to_simwrite_object_velocity_to_sim(object_velocity) Set the object velocity over selected environment and object indices into the simulation. write_object_com_velocity_to_simwrite_object_com_velocity_to_sim(object_velocity) Set the object center of mass velocity over selected environment and object indices into the simulation. write_object_link_velocity_to_simwrite_object_link_velocity_to_sim(...[, ...]) Set the object link velocity over selected environment indices into the simulation. set_external_force_and_torqueset_external_force_and_torque(forces, torques) Set external force and torque to apply on the objects' bodies in their local frame. reshape_view_to_datareshape_view_to_data(data) Reshapes and arranges the data coming from the root_physx_viewroot_physx_view to (num_instances, num_objects, data_dim). reshape_data_to_viewreshape_data_to_view(data) Reshapes and arranges the data to the be consistent with data from the root_physx_viewroot_physx_view. set_debug_visset_debug_vis(debug_vis) Sets whether to visualize the asset data. set_visibilityset_visibility(visible[, env_ids]) Set the visibility of the prims corresponding to the asset.


Attributes:


cfgcfg Configuration instance for the rigid object collection. datadata Data related to the asset. num_instancesnum_instances Number of instances of the collection. num_objectsnum_objects Number of objects in the collection. object_namesobject_names Ordered names of objects in the rigid object collection. root_physx_viewroot_physx_view Rigid body view for the rigid body collection (PhysX). instantaneous_wrench_composerinstantaneous_wrench_composer Instantaneous wrench composer. permanent_wrench_composerpermanent_wrench_composer Permanent wrench composer. devicedevice Memory device for computation. has_debug_vis_implementationhas_debug_vis_implementation Whether the asset has a debug visualization implemented. is_initializedis_initialized Whether the asset is initialized.


```python
__init____init____init__((cfgcfgcfg::: RigidObjectCollectionCfgRigidObjectCollectionCfgRigidObjectCollectionCfg))[source][source][source]
```

Initialize the rigid object collection.


**Parameters:**
 — cfg – A configuration instance.


```python
cfgcfgcfg::: RigidObjectCollectionCfgRigidObjectCollectionCfg
```

Configuration instance for the rigid object collection.


```python
propertypropertyproperty datadatadata::: RigidObjectCollectionDataRigidObjectCollectionData
```

Data related to the asset.


```python
propertypropertyproperty num_instancesnum_instancesnum_instances::: intint
```

Number of instances of the collection.


```python
propertypropertyproperty num_objectsnum_objectsnum_objects::: intint
```

Number of objects in the collection.


This corresponds to the distinct number of rigid bodies in the collection.


```python
propertypropertyproperty object_namesobject_namesobject_names::: listlist[[[strstr]]]
```

Ordered names of objects in the rigid object collection.


```python
propertypropertyproperty root_physx_viewroot_physx_viewroot_physx_view::: omni.physics.tensors.impl.api.RigidBodyViewomni.physics.tensors.impl.api.RigidBodyView
```

Rigid body view for the rigid body collection (PhysX).


> **Note** Use this view with caution. It requires handling of tensors in a specific way.


```python
propertypropertyproperty instantaneous_wrench_composerinstantaneous_wrench_composerinstantaneous_wrench_composer::: WrenchComposerWrenchComposer
```

Instantaneous wrench composer.


Returns a WrenchComposer instance. Wrenches added or set to this wrench composer are only valid for the current simulation step. At the end of the simulation step, the wrenches set to this object are discarded. This is useful to apply forces that change all the time, things like drag forces for instance.


```python
propertypropertyproperty permanent_wrench_composerpermanent_wrench_composerpermanent_wrench_composer::: WrenchComposerWrenchComposer
```

Permanent wrench composer.


Returns a WrenchComposer instance. Wrenches added or set to this wrench composer are persistent and are applied to the simulation at every step. This is useful to apply forces that are constant over a period of time, things like the thrust of a motor for instance.


```python
resetresetreset((env_idsenv_idsenv_ids::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone, object_idsobject_idsobject_ids::: slice | torch.Tensor | Nonesliceslice ||| torch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone))[source][source][source]
```

Resets all internal buffers of selected environments and objects.


**Parameters:**
 — env_ids – The indices of the object to reset. Defaults to None (all instances). object_ids – The indices of the object to reset. Defaults to None (all objects).


```python
write_data_to_simwrite_data_to_simwrite_data_to_sim(())[source][source][source]
```

Write external wrench to the simulation.


> **Note** We write external wrench to the simulation here since this function is called before the simulation step. This ensures that the external wrench is applied at every simulation step.


```python
updateupdateupdate((dtdtdt::: floatfloatfloat))[source][source][source]
```

Update the internal buffers.


The time step dt is used to compute numerical derivatives of quantities such as joint accelerations which are not provided by the simulator.


**Parameters:**
 — dt – The amount of time passed from last update call.


```python
find_objectsfind_objectsfind_objects((name_keysname_keysname_keys::: str | Sequence[str]strstr ||| SequenceSequence[[[strstr]]], preserve_orderpreserve_orderpreserve_order::: boolboolbool === FalseFalseFalse)) → tuple[torch.Tensor, list[str]]→→ tuple[torch.Tensor, list[str]]tupletuple[[[torch.Tensortorch.Tensor,,, listlist[[[strstr]]]]]][source][source][source]
```

Find objects in the collection based on the name keys.


Please check the isaaclab.utils.string_utils.resolve_matching_names() function for more information on the name matching.


**Parameters:**
 — name_keys – A regular expression or a list of regular expressions to match the object names. preserve_order – Whether to preserve the order of the name keys in the output. Defaults to False.


**Returns:**
 — A tuple containing the object indices and names.


```python
write_object_state_to_simwrite_object_state_to_simwrite_object_state_to_sim((object_stateobject_stateobject_state::: torch.Tensortorch.Tensortorch.Tensor, env_idsenv_idsenv_ids::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone, object_idsobject_idsobject_ids::: slice | torch.Tensor | Nonesliceslice ||| torch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set the object state over selected environment and object indices into the simulation.


The object state comprises of the cartesian position, quaternion orientation in (w, x, y, z), and linear and angular velocity. All the quantities are in the simulation frame.


**Parameters:**
 — object_state – Object state in simulation frame. Shape is (len(env_ids), len(object_ids), 13). env_ids – Environment indices. If None, then all indices are used. object_ids – Object indices. If None, then all indices are used.


```python
write_object_com_state_to_simwrite_object_com_state_to_simwrite_object_com_state_to_sim((object_stateobject_stateobject_state::: torch.Tensortorch.Tensortorch.Tensor, env_idsenv_idsenv_ids::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone, object_idsobject_idsobject_ids::: slice | torch.Tensor | Nonesliceslice ||| torch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set the object center of mass state over selected environment indices into the simulation.


The object state comprises of the cartesian position, quaternion orientation in (w, x, y, z), and linear and angular velocity. All the quantities are in the simulation frame.


**Parameters:**
 — object_state – Object state in simulation frame. Shape is (len(env_ids), len(object_ids), 13). env_ids – Environment indices. If None, then all indices are used. object_ids – Object indices. If None, then all indices are used.


```python
write_object_link_state_to_simwrite_object_link_state_to_simwrite_object_link_state_to_sim((object_stateobject_stateobject_state::: torch.Tensortorch.Tensortorch.Tensor, env_idsenv_idsenv_ids::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone, object_idsobject_idsobject_ids::: slice | torch.Tensor | Nonesliceslice ||| torch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set the object link state over selected environment indices into the simulation.


The object state comprises of the cartesian position, quaternion orientation in (w, x, y, z), and linear and angular velocity. All the quantities are in the simulation frame.


**Parameters:**
 — object_state – Object state in simulation frame. Shape is (len(env_ids), len(object_ids), 13). env_ids – Environment indices. If None, then all indices are used. object_ids – Object indices. If None, then all indices are used.


```python
write_object_pose_to_simwrite_object_pose_to_simwrite_object_pose_to_sim((object_poseobject_poseobject_pose::: torch.Tensortorch.Tensortorch.Tensor, env_idsenv_idsenv_ids::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone, object_idsobject_idsobject_ids::: slice | torch.Tensor | Nonesliceslice ||| torch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set the object pose over selected environment and object indices into the simulation.


The object pose comprises of the cartesian position and quaternion orientation in (w, x, y, z).


**Parameters:**
 — object_pose – Object poses in simulation frame. Shape is (len(env_ids), len(object_ids), 7). env_ids – Environment indices. If None, then all indices are used. object_ids – Object indices. If None, then all indices are used.


```python
write_object_link_pose_to_simwrite_object_link_pose_to_simwrite_object_link_pose_to_sim((object_poseobject_poseobject_pose::: torch.Tensortorch.Tensortorch.Tensor, env_idsenv_idsenv_ids::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone, object_idsobject_idsobject_ids::: slice | torch.Tensor | Nonesliceslice ||| torch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set the object pose over selected environment and object indices into the simulation.


The object pose comprises of the cartesian position and quaternion orientation in (w, x, y, z).


**Parameters:**
 — object_pose – Object poses in simulation frame. Shape is (len(env_ids), len(object_ids), 7). env_ids – Environment indices. If None, then all indices are used. object_ids – Object indices. If None, then all indices are used.


```python
write_object_com_pose_to_simwrite_object_com_pose_to_simwrite_object_com_pose_to_sim((object_poseobject_poseobject_pose::: torch.Tensortorch.Tensortorch.Tensor, env_idsenv_idsenv_ids::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone, object_idsobject_idsobject_ids::: slice | torch.Tensor | Nonesliceslice ||| torch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set the object center of mass pose over selected environment indices into the simulation.


The object pose comprises of the cartesian position and quaternion orientation in (w, x, y, z). The orientation is the orientation of the principle axes of inertia.


**Parameters:**
 — object_pose – Object poses in simulation frame. Shape is (len(env_ids), len(object_ids), 7). env_ids – Environment indices. If None, then all indices are used. object_ids – Object indices. If None, then all indices are used.


```python
write_object_velocity_to_simwrite_object_velocity_to_simwrite_object_velocity_to_sim((object_velocityobject_velocityobject_velocity::: torch.Tensortorch.Tensortorch.Tensor, env_idsenv_idsenv_ids::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone, object_idsobject_idsobject_ids::: slice | torch.Tensor | Nonesliceslice ||| torch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set the object velocity over selected environment and object indices into the simulation.


**Parameters:**
 — object_velocity – Object velocities in simulation frame. Shape is (len(env_ids), len(object_ids), 6). env_ids – Environment indices. If None, then all indices are used. object_ids – Object indices. If None, then all indices are used.


```python
write_object_com_velocity_to_simwrite_object_com_velocity_to_simwrite_object_com_velocity_to_sim((object_velocityobject_velocityobject_velocity::: torch.Tensortorch.Tensortorch.Tensor, env_idsenv_idsenv_ids::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone, object_idsobject_idsobject_ids::: slice | torch.Tensor | Nonesliceslice ||| torch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set the object center of mass velocity over selected environment and object indices into the simulation.


**Parameters:**
 — object_velocity – Object velocities in simulation frame. Shape is (len(env_ids), len(object_ids), 6). env_ids – Environment indices. If None, then all indices are used. object_ids – Object indices. If None, then all indices are used.


```python
write_object_link_velocity_to_simwrite_object_link_velocity_to_simwrite_object_link_velocity_to_sim((object_velocityobject_velocityobject_velocity::: torch.Tensortorch.Tensortorch.Tensor, env_idsenv_idsenv_ids::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone, object_idsobject_idsobject_ids::: slice | torch.Tensor | Nonesliceslice ||| torch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set the object link velocity over selected environment indices into the simulation.


The velocity comprises linear velocity (x, y, z) and angular velocity (x, y, z) in that order. NOTE: This sets the velocity of the object’s frame rather than the objects center of mass.


**Parameters:**
 — object_velocity – Object velocities in simulation frame. Shape is (len(env_ids), len(object_ids), 6). env_ids – Environment indices. If None, then all indices are used. object_ids – Object indices. If None, then all indices are used.


```python
set_external_force_and_torqueset_external_force_and_torqueset_external_force_and_torque((forcesforcesforces::: torch.Tensortorch.Tensortorch.Tensor, torquestorquestorques::: torch.Tensortorch.Tensortorch.Tensor, positionspositionspositions::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone, object_idsobject_idsobject_ids::: slice | torch.Tensor | Nonesliceslice ||| torch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone, env_idsenv_idsenv_ids::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone, is_globalis_globalis_global::: boolboolbool === FalseFalseFalse))[source][source][source]
```

Set external force and torque to apply on the objects’ bodies in their local frame.


For many applications, we want to keep the applied external force on rigid bodies constant over a period of time (for instance, during the policy control). This function allows us to store the external force and torque into buffers which are then applied to the simulation at every step.


> **Caution** If the function is called with empty forces and torques, then this function disables the application of external wrench to the simulation. # example of disabling external wrench asset.set_external_force_and_torque(forces=torch.zeros(0, 0, 3), torques=torch.zeros(0, 0, 3))


> **Note** This function does not apply the external wrench to the simulation. It only fills the buffers with the desired values. To apply the external wrench, call the write_data_to_sim()write_data_to_sim() function right before the simulation step.


**Parameters:**
 — forces – External forces in bodies’ local frame. Shape is (len(env_ids), len(object_ids), 3). torques – External torques in bodies’ local frame. Shape is (len(env_ids), len(object_ids), 3). positions – External wrench positions in bodies’ local frame. Shape is (len(env_ids), len(object_ids), 3). object_ids – Object indices to apply external wrench to. Defaults to None (all objects). env_ids – Environment indices to apply external wrench to. Defaults to None (all instances). is_global – Whether to apply the external wrench in the global frame. Defaults to False. If set to False, the external wrench is applied in the link frame of the bodies.


```python
reshape_view_to_datareshape_view_to_datareshape_view_to_data((datadatadata::: torch.Tensortorch.Tensortorch.Tensor)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Reshapes and arranges the data coming from the root_physx_viewroot_physx_view to (num_instances, num_objects, data_dim).


**Parameters:**
 — data – The data coming from the root_physx_viewroot_physx_view. Shape is (num_instances * num_objects, data_dim).


**Returns:**
 — The reshaped data. Shape is (num_instances, num_objects, data_dim).


```python
reshape_data_to_viewreshape_data_to_viewreshape_data_to_view((datadatadata::: torch.Tensortorch.Tensortorch.Tensor)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Reshapes and arranges the data to the be consistent with data from the root_physx_viewroot_physx_view.


**Parameters:**
 — data – The data to be reshaped. Shape is (num_instances, num_objects, data_dim).


**Returns:**
 — The reshaped data. Shape is (num_instances * num_objects, data_dim).


```python
propertypropertyproperty devicedevicedevice::: strstr
```

Memory device for computation.


```python
propertypropertyproperty has_debug_vis_implementationhas_debug_vis_implementationhas_debug_vis_implementation::: boolbool
```

Whether the asset has a debug visualization implemented.


```python
propertypropertyproperty is_initializedis_initializedis_initialized::: boolbool
```

Whether the asset is initialized.


Returns True if the asset is initialized, False otherwise.


```python
set_debug_visset_debug_visset_debug_vis((debug_visdebug_visdebug_vis::: boolboolbool)) → bool→→ boolboolbool
```

Sets whether to visualize the asset data.


**Parameters:**
 — debug_vis – Whether to visualize the asset data.


**Returns:**
 — Whether the debug visualization was successfully set. False if the asset does not support debug visualization.


```python
set_visibilityset_visibilityset_visibility((visiblevisiblevisible::: boolboolbool, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))
```

Set the visibility of the prims corresponding to the asset.


This operation affects the visibility of the prims corresponding to the asset in the USD stage. It is useful for toggling the visibility of the asset in the simulator. For instance, one can hide the asset when it is not being used to reduce the rendering overhead.


> **Note** This operation uses the PXR API to set the visibility of the prims. Thus, the operation may have an overhead if the number of prims is large.


**Parameters:**
 — visible – Whether to make the prims visible or not. env_ids – The indices of the object to set visibility. Defaults to None (all instances).


```python
classclassclass isaaclab.assets.isaaclab.assets.isaaclab.assets.RigidObjectCollectionDataRigidObjectCollectionDataRigidObjectCollectionData[source][source][source]
```

Bases: objectobject


Data container for a rigid object collection.


This class contains the data for a rigid object collection in the simulation. The data includes the state of all the bodies in the collection. The data is stored in the simulation world frame unless otherwise specified. The data is in the order (num_instances, num_objects, data_size), where data_size is the size of the data.


For a rigid body, there are two frames of reference that are used:


- Actor frame: The frame of reference of the rigid body prim. This typically corresponds to the Xform prim with the rigid body schema.

- Center of mass frame: The frame of reference of the center of mass of the rigid body.


Depending on the settings of the simulation, the actor frame and the center of mass frame may be the same. This needs to be taken into account when interpreting the data.


The data is lazily updated, meaning that the data is only updated when it is accessed. This is useful when the data is expensive to compute or retrieve. The data is updated when the timestamp of the buffer is older than the current simulation timestamp. The timestamp is updated whenever the data is updated.


Methods:


updateupdate(dt) Updates the data for the rigid object collection.


Attributes:


object_namesobject_names Object names in the order parsed by the simulation view. default_object_statedefault_object_state Default object state [pos, quat, lin_vel, ang_vel] in local environment frame. default_massdefault_mass Default object mass read from the simulation. default_inertiadefault_inertia Default object inertia tensor read from the simulation. object_link_pose_wobject_link_pose_w Object link pose [pos, quat] in simulation world frame. object_link_vel_wobject_link_vel_w Object link velocity [lin_vel, ang_vel] in simulation world frame. object_com_pose_wobject_com_pose_w Object center of mass pose [pos, quat] in simulation world frame. object_com_vel_wobject_com_vel_w Object center of mass velocity [lin_vel, ang_vel] in simulation world frame. object_state_wobject_state_w Object state [pos, quat, lin_vel, ang_vel] in simulation world frame. object_link_state_wobject_link_state_w Object center of mass state [pos, quat, lin_vel, ang_vel] in simulation world frame. object_com_state_wobject_com_state_w Object state [pos, quat, lin_vel, ang_vel] in simulation world frame. object_com_acc_wobject_com_acc_w Acceleration of all objects. object_com_pose_bobject_com_pose_b Object center of mass pose [pos, quat] in their respective body's link frame. projected_gravity_bprojected_gravity_b Projection of the gravity direction on base frame. heading_wheading_w Yaw heading of the base frame (in radians). object_link_lin_vel_bobject_link_lin_vel_b Object link linear velocity in base frame. object_link_ang_vel_bobject_link_ang_vel_b Object link angular velocity in base world frame. object_com_lin_vel_bobject_com_lin_vel_b Object center of mass linear velocity in base frame. object_com_ang_vel_bobject_com_ang_vel_b Object center of mass angular velocity in base world frame. object_link_pos_wobject_link_pos_w Object link position in simulation world frame. object_link_quat_wobject_link_quat_w Object link orientation (w, x, y, z) in simulation world frame. object_link_lin_vel_wobject_link_lin_vel_w Object link linear velocity in simulation world frame. object_link_ang_vel_wobject_link_ang_vel_w Object link angular velocity in simulation world frame. object_com_pos_wobject_com_pos_w Object center of mass position in simulation world frame. object_com_quat_wobject_com_quat_w Object center of mass orientation (w, x, y, z) in simulation world frame. object_com_lin_vel_wobject_com_lin_vel_w Object center of mass linear velocity in simulation world frame. object_com_ang_vel_wobject_com_ang_vel_w Object center of mass angular velocity in simulation world frame. object_com_lin_acc_wobject_com_lin_acc_w Object center of mass linear acceleration in simulation world frame. object_com_ang_acc_wobject_com_ang_acc_w Object center of mass angular acceleration in simulation world frame. object_com_pos_bobject_com_pos_b Center of mass of all of the bodies in their respective body's link frame. object_com_quat_bobject_com_quat_b Orientation (w,x,y,z) of the principle axis of inertia of all of the bodies in simulation world frame. object_pose_wobject_pose_w Same as object_link_pose_wobject_link_pose_w. object_pos_wobject_pos_w Same as object_link_pos_wobject_link_pos_w. object_quat_wobject_quat_w Same as object_link_quat_wobject_link_quat_w. object_vel_wobject_vel_w Same as object_com_vel_wobject_com_vel_w. object_lin_vel_wobject_lin_vel_w Same as object_com_lin_vel_wobject_com_lin_vel_w. object_ang_vel_wobject_ang_vel_w Same as object_com_ang_vel_wobject_com_ang_vel_w. object_lin_vel_bobject_lin_vel_b Same as object_com_lin_vel_bobject_com_lin_vel_b. object_ang_vel_bobject_ang_vel_b Same as object_com_ang_vel_bobject_com_ang_vel_b. object_acc_wobject_acc_w Same as object_com_acc_wobject_com_acc_w. object_lin_acc_wobject_lin_acc_w Same as object_com_lin_acc_wobject_com_lin_acc_w. object_ang_acc_wobject_ang_acc_w Same as object_com_ang_acc_wobject_com_ang_acc_w. com_pos_bcom_pos_b Same as object_com_pos_bobject_com_pos_b. com_quat_bcom_quat_b Same as object_com_quat_bobject_com_quat_b.


```python
updateupdateupdate((dtdtdt::: floatfloatfloat))[source][source][source]
```

Updates the data for the rigid object collection.


**Parameters:**
 — dt – The time step for the update. This must be a positive value.


```python
object_namesobject_namesobject_names::: listlist[[[strstr]]] === NoneNone
```

Object names in the order parsed by the simulation view.


```python
default_object_statedefault_object_statedefault_object_state::: torch.Tensortorch.Tensor === NoneNone
```

Default object state [pos, quat, lin_vel, ang_vel] in local environment frame. Shape is (num_instances, num_objects, 13).


The position and quaternion are of each object’s rigid body’s actor frame. Meanwhile, the linear and angular velocities are of the center of mass frame.


```python
default_massdefault_massdefault_mass::: torch.Tensortorch.Tensor === NoneNone
```

Default object mass read from the simulation. Shape is (num_instances, num_objects, 1).


```python
default_inertiadefault_inertiadefault_inertia::: torch.Tensortorch.Tensor === NoneNone
```

Default object inertia tensor read from the simulation. Shape is (num_instances, num_objects, 9).


The inertia tensor should be given with respect to the center of mass, expressed in the rigid body’s actor frame. The values are stored in the order \([I_{xx}, I_{yx}, I_{zx}, I_{xy}, I_{yy}, I_{zy}, I_{xz}, I_{yz}, I_{zz}]\). However, due to the symmetry of inertia tensors, row- and column-major orders are equivalent.


This quantity is parsed from the USD schema at the time of initialization.


```python
propertypropertyproperty object_link_pose_wobject_link_pose_wobject_link_pose_w
```

Object link pose [pos, quat] in simulation world frame. Shape is (num_instances, num_objects, 7).


The position and orientation are of the rigid body’s actor frame.


```python
propertypropertyproperty object_link_vel_wobject_link_vel_wobject_link_vel_w
```

Object link velocity [lin_vel, ang_vel] in simulation world frame. Shape is (num_instances, num_objects, 6).


The linear and angular velocities are of the rigid body’s actor frame.


```python
propertypropertyproperty object_com_pose_wobject_com_pose_wobject_com_pose_w
```

Object center of mass pose [pos, quat] in simulation world frame. Shape is (num_instances, num_objects, 7).


The position and orientation are of the rigid body’s center of mass frame.


```python
propertypropertyproperty object_com_vel_wobject_com_vel_wobject_com_vel_w
```

Object center of mass velocity [lin_vel, ang_vel] in simulation world frame. Shape is (num_instances, num_objects, 6).


The linear and angular velocities are of the rigid body’s center of mass frame.


```python
propertypropertyproperty object_state_wobject_state_wobject_state_w
```

Object state [pos, quat, lin_vel, ang_vel] in simulation world frame. Shape is (num_instances, num_objects, 13).


The position and orientation are of the rigid body’s actor frame. Meanwhile, the linear and angular velocities are of the rigid body’s center of mass frame.


```python
propertypropertyproperty object_link_state_wobject_link_state_wobject_link_state_w
```

Object center of mass state [pos, quat, lin_vel, ang_vel] in simulation world frame. Shape is (num_instances, num_objects, 13).


The position, quaternion, and linear/angular velocity are of the rigid body root frame relative to the world.


```python
propertypropertyproperty object_com_state_wobject_com_state_wobject_com_state_w
```

Object state [pos, quat, lin_vel, ang_vel] in simulation world frame. Shape is (num_instances, num_objects, 13).


The position, quaternion, and linear/angular velocity are of the rigid body’s center of mass frame relative to the world. Center of mass frame has the orientation along the principle axes of inertia.


```python
propertypropertyproperty object_com_acc_wobject_com_acc_wobject_com_acc_w
```

Acceleration of all objects. Shape is (num_instances, num_objects, 6).


This quantity is the acceleration of the rigid bodies’ center of mass frame.


```python
propertypropertyproperty object_com_pose_bobject_com_pose_bobject_com_pose_b
```

Object center of mass pose [pos, quat] in their respective body’s link frame. Shape is (num_instances, num_objects, 7).


The position and orientation are of the rigid body’s center of mass frame. The orientation is provided in (w, x, y, z) format.


```python
propertypropertyproperty projected_gravity_bprojected_gravity_bprojected_gravity_b
```

Projection of the gravity direction on base frame. Shape is (num_instances, num_objects, 3).


```python
propertypropertyproperty heading_wheading_wheading_w
```

Yaw heading of the base frame (in radians). Shape is (num_instances, num_objects,).


> **Note** This quantity is computed by assuming that the forward-direction of the base frame is along x-direction, i.e. \((1, 0, 0)\).


```python
propertypropertyproperty object_link_lin_vel_bobject_link_lin_vel_bobject_link_lin_vel_b::: torch.Tensortorch.Tensor
```

Object link linear velocity in base frame. Shape is (num_instances, num_objects, 3).


This quantity is the linear velocity of the actor frame of the root rigid body frame with respect to the rigid body’s actor frame.


```python
propertypropertyproperty object_link_ang_vel_bobject_link_ang_vel_bobject_link_ang_vel_b::: torch.Tensortorch.Tensor
```

Object link angular velocity in base world frame. Shape is (num_instances, num_objects, 3).


This quantity is the angular velocity of the actor frame of the root rigid body frame with respect to the rigid body’s actor frame.


```python
propertypropertyproperty object_com_lin_vel_bobject_com_lin_vel_bobject_com_lin_vel_b::: torch.Tensortorch.Tensor
```

Object center of mass linear velocity in base frame. Shape is (num_instances, num_objects, 3).


This quantity is the linear velocity of the center of mass frame of the root rigid body frame with respect to the rigid body’s actor frame.


```python
propertypropertyproperty object_com_ang_vel_bobject_com_ang_vel_bobject_com_ang_vel_b::: torch.Tensortorch.Tensor
```

Object center of mass angular velocity in base world frame. Shape is (num_instances, num_objects, 3).


This quantity is the angular velocity of the center of mass frame of the root rigid body frame with respect to the rigid body’s actor frame.


```python
propertypropertyproperty object_link_pos_wobject_link_pos_wobject_link_pos_w::: torch.Tensortorch.Tensor
```

Object link position in simulation world frame. Shape is (num_instances, num_objects, 3).


This quantity is the position of the actor frame of the rigid bodies.


```python
propertypropertyproperty object_link_quat_wobject_link_quat_wobject_link_quat_w::: torch.Tensortorch.Tensor
```

Object link orientation (w, x, y, z) in simulation world frame. Shape is (num_instances, num_objects, 4).


This quantity is the orientation of the actor frame of the rigid bodies.


```python
propertypropertyproperty object_link_lin_vel_wobject_link_lin_vel_wobject_link_lin_vel_w::: torch.Tensortorch.Tensor
```

Object link linear velocity in simulation world frame. Shape is (num_instances, num_objects, 3).


This quantity is the linear velocity of the rigid bodies’ actor frame.


```python
propertypropertyproperty object_link_ang_vel_wobject_link_ang_vel_wobject_link_ang_vel_w::: torch.Tensortorch.Tensor
```

Object link angular velocity in simulation world frame. Shape is (num_instances, num_objects, 3).


This quantity is the angular velocity of the rigid bodies’ actor frame.


```python
propertypropertyproperty object_com_pos_wobject_com_pos_wobject_com_pos_w::: torch.Tensortorch.Tensor
```

Object center of mass position in simulation world frame. Shape is (num_instances, num_objects, 3).


This quantity is the position of the center of mass frame of the rigid bodies.


```python
propertypropertyproperty object_com_quat_wobject_com_quat_wobject_com_quat_w::: torch.Tensortorch.Tensor
```

Object center of mass orientation (w, x, y, z) in simulation world frame. Shape is (num_instances, num_objects, 4).


This quantity is the orientation of the center of mass frame of the rigid bodies.


```python
propertypropertyproperty object_com_lin_vel_wobject_com_lin_vel_wobject_com_lin_vel_w::: torch.Tensortorch.Tensor
```

Object center of mass linear velocity in simulation world frame. Shape is (num_instances, num_objects, 3).


This quantity is the linear velocity of the rigid bodies’ center of mass frame.


```python
propertypropertyproperty object_com_ang_vel_wobject_com_ang_vel_wobject_com_ang_vel_w::: torch.Tensortorch.Tensor
```

Object center of mass angular velocity in simulation world frame. Shape is (num_instances, num_objects, 3).


This quantity is the angular velocity of the rigid bodies’ center of mass frame.


```python
propertypropertyproperty object_com_lin_acc_wobject_com_lin_acc_wobject_com_lin_acc_w::: torch.Tensortorch.Tensor
```

Object center of mass linear acceleration in simulation world frame. Shape is (num_instances, num_objects, 3).


This quantity is the linear acceleration of the rigid bodies’ center of mass frame.


```python
propertypropertyproperty object_com_ang_acc_wobject_com_ang_acc_wobject_com_ang_acc_w::: torch.Tensortorch.Tensor
```

Object center of mass angular acceleration in simulation world frame. Shape is (num_instances, num_objects, 3).


This quantity is the angular acceleration of the rigid bodies’ center of mass frame.


```python
propertypropertyproperty object_com_pos_bobject_com_pos_bobject_com_pos_b::: torch.Tensortorch.Tensor
```

Center of mass of all of the bodies in their respective body’s link frame. Shape is (num_instances, num_objects, 3).


This quantity is the center of mass location relative to its body link frame.


```python
propertypropertyproperty object_com_quat_bobject_com_quat_bobject_com_quat_b::: torch.Tensortorch.Tensor
```

Orientation (w,x,y,z) of the principle axis of inertia of all of the bodies in simulation world frame. Shape is (num_instances, num_objects, 4).


This quantity is the orientation of the principles axes of inertia relative to its body link frame. The orientation is provided in (w, x, y, z) format.


```python
propertypropertyproperty object_pose_wobject_pose_wobject_pose_w::: torch.Tensortorch.Tensor
```

Same as object_link_pose_wobject_link_pose_w.


```python
propertypropertyproperty object_pos_wobject_pos_wobject_pos_w::: torch.Tensortorch.Tensor
```

Same as object_link_pos_wobject_link_pos_w.


```python
propertypropertyproperty object_quat_wobject_quat_wobject_quat_w::: torch.Tensortorch.Tensor
```

Same as object_link_quat_wobject_link_quat_w.


```python
propertypropertyproperty object_vel_wobject_vel_wobject_vel_w::: torch.Tensortorch.Tensor
```

Same as object_com_vel_wobject_com_vel_w.


```python
propertypropertyproperty object_lin_vel_wobject_lin_vel_wobject_lin_vel_w::: torch.Tensortorch.Tensor
```

Same as object_com_lin_vel_wobject_com_lin_vel_w.


```python
propertypropertyproperty object_ang_vel_wobject_ang_vel_wobject_ang_vel_w::: torch.Tensortorch.Tensor
```

Same as object_com_ang_vel_wobject_com_ang_vel_w.


```python
propertypropertyproperty object_lin_vel_bobject_lin_vel_bobject_lin_vel_b::: torch.Tensortorch.Tensor
```

Same as object_com_lin_vel_bobject_com_lin_vel_b.


```python
propertypropertyproperty object_ang_vel_bobject_ang_vel_bobject_ang_vel_b::: torch.Tensortorch.Tensor
```

Same as object_com_ang_vel_bobject_com_ang_vel_b.


```python
propertypropertyproperty object_acc_wobject_acc_wobject_acc_w::: torch.Tensortorch.Tensor
```

Same as object_com_acc_wobject_com_acc_w.


```python
propertypropertyproperty object_lin_acc_wobject_lin_acc_wobject_lin_acc_w::: torch.Tensortorch.Tensor
```

Same as object_com_lin_acc_wobject_com_lin_acc_w.


```python
propertypropertyproperty object_ang_acc_wobject_ang_acc_wobject_ang_acc_w::: torch.Tensortorch.Tensor
```

Same as object_com_ang_acc_wobject_com_ang_acc_w.


```python
propertypropertyproperty com_pos_bcom_pos_bcom_pos_b::: torch.Tensortorch.Tensor
```

Same as object_com_pos_bobject_com_pos_b.


```python
propertypropertyproperty com_quat_bcom_quat_bcom_quat_b::: torch.Tensortorch.Tensor
```

Same as object_com_quat_bobject_com_quat_b.


```python
classclassclass isaaclab.assets.isaaclab.assets.isaaclab.assets.RigidObjectCollectionCfgRigidObjectCollectionCfgRigidObjectCollectionCfg[source][source][source]
```

Bases: objectobject


Configuration parameters for a rigid object collection.


Attributes:


rigid_objectsrigid_objects Dictionary of rigid object configurations to spawn.


```python
rigid_objectsrigid_objectsrigid_objects::: dictdict[[[strstr,,, RigidObjectCfgRigidObjectCfg]]]
```

Dictionary of rigid object configurations to spawn.


The keys are the names for the objects, which are used as unique identifiers throughout the code.


## Articulation


```python
classclassclass isaaclab.assets.isaaclab.assets.isaaclab.assets.ArticulationArticulationArticulation[source][source][source]
```

Bases: AssetBaseAssetBase


An articulation asset class.


An articulation is a collection of rigid bodies connected by joints. The joints can be either fixed or actuated. The joints can be of different types, such as revolute, prismatic, D-6, etc. However, the articulation class has currently been tested with revolute and prismatic joints. The class supports both floating-base and fixed-base articulations. The type of articulation is determined based on the root joint of the articulation. If the root joint is fixed, then the articulation is considered a fixed-base system. Otherwise, it is considered a floating-base system. This can be checked using the Articulation.is_fixed_baseArticulation.is_fixed_base attribute.


For an asset to be considered an articulation, the root prim of the asset must have the USD ArticulationRootAPIUSD ArticulationRootAPI. This API is used to define the sub-tree of the articulation using the reduced coordinate formulation. On playing the simulation, the physics engine parses the articulation root prim and creates the corresponding articulation in the physics engine. The articulation root prim can be specified using the AssetBaseCfg.prim_pathAssetBaseCfg.prim_path attribute.


The articulation class also provides the functionality to augment the simulation of an articulated system with custom actuator models. These models can either be explicit or implicit, as detailed in the isaaclab.actuatorsisaaclab.actuators module. The actuator models are specified using the ArticulationCfg.actuatorsArticulationCfg.actuators attribute. These are then parsed and used to initialize the corresponding actuator models, when the simulation is played.


During the simulation step, the articulation class first applies the actuator models to compute the joint commands based on the user-specified targets. These joint commands are then applied into the simulation. The joint commands can be either position, velocity, or effort commands. As an example, the following snippet shows how this can be used for position commands:


# an example instance of the articulation class my_articulation = Articulation(cfg) # set joint position targets my_articulation.set_joint_position_target(position) # propagate the actuator models and apply the computed commands into the simulation my_articulation.write_data_to_sim() # step the simulation using the simulation context sim_context.step() # update the articulation state, where dt is the simulation time step my_articulation.update(dt)


Attributes:


cfgcfg Configuration instance for the articulations. actuatorsactuators Dictionary of actuator instances for the articulation. datadata Data related to the asset. num_instancesnum_instances Number of instances of the asset. is_fixed_baseis_fixed_base Whether the articulation is a fixed-base or floating-base system. num_jointsnum_joints Number of joints in articulation. num_fixed_tendonsnum_fixed_tendons Number of fixed tendons in articulation. num_spatial_tendonsnum_spatial_tendons Number of spatial tendons in articulation. num_bodiesnum_bodies Number of bodies in articulation. joint_namesjoint_names Ordered names of joints in articulation. fixed_tendon_namesfixed_tendon_names Ordered names of fixed tendons in articulation. spatial_tendon_namesspatial_tendon_names Ordered names of spatial tendons in articulation. body_namesbody_names Ordered names of bodies in articulation. root_physx_viewroot_physx_view Articulation view for the asset (PhysX). instantaneous_wrench_composerinstantaneous_wrench_composer Instantaneous wrench composer. permanent_wrench_composerpermanent_wrench_composer Permanent wrench composer. devicedevice Memory device for computation. has_debug_vis_implementationhas_debug_vis_implementation Whether the asset has a debug visualization implemented. is_initializedis_initialized Whether the asset is initialized.


Methods:


__init____init__(cfg) Initialize the articulation. resetreset([env_ids]) Resets all internal buffers of selected environments. write_data_to_simwrite_data_to_sim() Write external wrenches and joint commands to the simulation. updateupdate(dt) Update the internal buffers. find_bodiesfind_bodies(name_keys[, preserve_order]) Find bodies in the articulation based on the name keys. find_jointsfind_joints(name_keys[, joint_subset, ...]) Find joints in the articulation based on the name keys. find_fixed_tendonsfind_fixed_tendons(name_keys[, ...]) Find fixed tendons in the articulation based on the name keys. find_spatial_tendonsfind_spatial_tendons(name_keys[, ...]) Find spatial tendons in the articulation based on the name keys. write_root_state_to_simwrite_root_state_to_sim(root_state[, env_ids]) Set the root state over selected environment indices into the simulation. write_root_com_state_to_simwrite_root_com_state_to_sim(root_state[, ...]) Set the root center of mass state over selected environment indices into the simulation. write_root_link_state_to_simwrite_root_link_state_to_sim(root_state[, ...]) Set the root link state over selected environment indices into the simulation. write_root_pose_to_simwrite_root_pose_to_sim(root_pose[, env_ids]) Set the root pose over selected environment indices into the simulation. write_root_link_pose_to_simwrite_root_link_pose_to_sim(root_pose[, env_ids]) Set the root link pose over selected environment indices into the simulation. write_root_com_pose_to_simwrite_root_com_pose_to_sim(root_pose[, env_ids]) Set the root center of mass pose over selected environment indices into the simulation. write_root_velocity_to_simwrite_root_velocity_to_sim(root_velocity[, ...]) Set the root center of mass velocity over selected environment indices into the simulation. write_root_com_velocity_to_simwrite_root_com_velocity_to_sim(root_velocity) Set the root center of mass velocity over selected environment indices into the simulation. write_root_link_velocity_to_simwrite_root_link_velocity_to_sim(root_velocity) Set the root link velocity over selected environment indices into the simulation. write_joint_state_to_simwrite_joint_state_to_sim(position, velocity) Write joint positions and velocities to the simulation. write_joint_position_to_simwrite_joint_position_to_sim(position[, ...]) Write joint positions to the simulation. write_joint_velocity_to_simwrite_joint_velocity_to_sim(velocity[, ...]) Write joint velocities to the simulation. write_joint_stiffness_to_simwrite_joint_stiffness_to_sim(stiffness[, ...]) Write joint stiffness into the simulation. write_joint_damping_to_simwrite_joint_damping_to_sim(damping[, ...]) Write joint damping into the simulation. write_joint_position_limit_to_simwrite_joint_position_limit_to_sim(limits[, ...]) Write joint position limits into the simulation. write_joint_velocity_limit_to_simwrite_joint_velocity_limit_to_sim(limits[, ...]) Write joint max velocity to the simulation. write_joint_effort_limit_to_simwrite_joint_effort_limit_to_sim(limits[, ...]) Write joint effort limits into the simulation. write_joint_armature_to_simwrite_joint_armature_to_sim(armature[, ...]) Write joint armature into the simulation. write_joint_friction_coefficient_to_simwrite_joint_friction_coefficient_to_sim(...) Write joint friction coefficients into the simulation. set_external_force_and_torqueset_external_force_and_torque(forces, torques) Set external force and torque to apply on the asset's bodies in their local frame. set_joint_position_targetset_joint_position_target(target[, ...]) Set joint position targets into internal buffers. set_joint_velocity_targetset_joint_velocity_target(target[, ...]) Set joint velocity targets into internal buffers. set_joint_effort_targetset_joint_effort_target(target[, joint_ids, ...]) Set joint efforts into internal buffers. set_fixed_tendon_stiffnessset_fixed_tendon_stiffness(stiffness[, ...]) Set fixed tendon stiffness into internal buffers. set_fixed_tendon_dampingset_fixed_tendon_damping(damping[, ...]) Set fixed tendon damping into internal buffers. set_fixed_tendon_limit_stiffnessset_fixed_tendon_limit_stiffness(limit_stiffness) Set fixed tendon limit stiffness efforts into internal buffers. set_fixed_tendon_position_limitset_fixed_tendon_position_limit(limit[, ...]) Set fixed tendon limit efforts into internal buffers. set_fixed_tendon_rest_lengthset_fixed_tendon_rest_length(rest_length[, ...]) Set fixed tendon rest length efforts into internal buffers. set_fixed_tendon_offsetset_fixed_tendon_offset(offset[, ...]) Set fixed tendon offset efforts into internal buffers. write_fixed_tendon_properties_to_simwrite_fixed_tendon_properties_to_sim([...]) Write fixed tendon properties into the simulation. set_spatial_tendon_stiffnessset_spatial_tendon_stiffness(stiffness[, ...]) Set spatial tendon stiffness into internal buffers. set_spatial_tendon_dampingset_spatial_tendon_damping(damping[, ...]) Set spatial tendon damping into internal buffers. set_spatial_tendon_limit_stiffnessset_spatial_tendon_limit_stiffness(...[, ...]) Set spatial tendon limit stiffness into internal buffers. set_spatial_tendon_offsetset_spatial_tendon_offset(offset[, ...]) Set spatial tendon offset efforts into internal buffers. write_spatial_tendon_properties_to_simwrite_spatial_tendon_properties_to_sim([...]) Write spatial tendon properties into the simulation. write_joint_friction_to_simwrite_joint_friction_to_sim(joint_friction) Write joint friction coefficients into the simulation. set_debug_visset_debug_vis(debug_vis) Sets whether to visualize the asset data. set_visibilityset_visibility(visible[, env_ids]) Set the visibility of the prims corresponding to the asset. write_joint_limits_to_simwrite_joint_limits_to_sim(limits[, ...]) Write joint limits into the simulation. set_fixed_tendon_limitset_fixed_tendon_limit(limit[, ...]) Set fixed tendon position limits into internal buffers.


```python
cfgcfgcfg::: ArticulationCfgArticulationCfg
```

Configuration instance for the articulations.


```python
actuatorsactuatorsactuators::: dictdict[[[strstr,,, ActuatorBaseActuatorBase]]]
```

Dictionary of actuator instances for the articulation.


The keys are the actuator names and the values are the actuator instances. The actuator instances are initialized based on the actuator configurations specified in the ArticulationCfg.actuatorsArticulationCfg.actuators attribute. They are used to compute the joint commands during the write_data_to_sim()write_data_to_sim() function.


```python
__init____init____init__((cfgcfgcfg::: ArticulationCfgArticulationCfgArticulationCfg))[source][source][source]
```

Initialize the articulation.


**Parameters:**
 — cfg – A configuration instance.


```python
propertypropertyproperty datadatadata::: ArticulationDataArticulationData
```

Data related to the asset.


```python
propertypropertyproperty num_instancesnum_instancesnum_instances::: intint
```

Number of instances of the asset.


This is equal to the number of asset instances per environment multiplied by the number of environments.


```python
propertypropertyproperty is_fixed_baseis_fixed_baseis_fixed_base::: boolbool
```

Whether the articulation is a fixed-base or floating-base system.


```python
propertypropertyproperty num_jointsnum_jointsnum_joints::: intint
```

Number of joints in articulation.


```python
propertypropertyproperty num_fixed_tendonsnum_fixed_tendonsnum_fixed_tendons::: intint
```

Number of fixed tendons in articulation.


```python
propertypropertyproperty num_spatial_tendonsnum_spatial_tendonsnum_spatial_tendons::: intint
```

Number of spatial tendons in articulation.


```python
propertypropertyproperty num_bodiesnum_bodiesnum_bodies::: intint
```

Number of bodies in articulation.


```python
propertypropertyproperty joint_namesjoint_namesjoint_names::: listlist[[[strstr]]]
```

Ordered names of joints in articulation.


```python
propertypropertyproperty fixed_tendon_namesfixed_tendon_namesfixed_tendon_names::: listlist[[[strstr]]]
```

Ordered names of fixed tendons in articulation.


```python
propertypropertyproperty spatial_tendon_namesspatial_tendon_namesspatial_tendon_names::: listlist[[[strstr]]]
```

Ordered names of spatial tendons in articulation.


```python
propertypropertyproperty body_namesbody_namesbody_names::: listlist[[[strstr]]]
```

Ordered names of bodies in articulation.


```python
propertypropertyproperty root_physx_viewroot_physx_viewroot_physx_view::: omni.physics.tensors.impl.api.ArticulationViewomni.physics.tensors.impl.api.ArticulationView
```

Articulation view for the asset (PhysX).


> **Note** Use this view with caution. It requires handling of tensors in a specific way.


```python
propertypropertyproperty instantaneous_wrench_composerinstantaneous_wrench_composerinstantaneous_wrench_composer::: WrenchComposerWrenchComposer
```

Instantaneous wrench composer.


Returns a WrenchComposer instance. Wrenches added or set to this wrench composer are only valid for the current simulation step. At the end of the simulation step, the wrenches set to this object are discarded. This is useful to apply forces that change all the time, things like drag forces for instance.


> **Note** Permanent wrenches are composed into the instantaneous wrench before the instantaneous wrenches are applied to the simulation.


```python
propertypropertyproperty permanent_wrench_composerpermanent_wrench_composerpermanent_wrench_composer::: WrenchComposerWrenchComposer
```

Permanent wrench composer.


Returns a WrenchComposer instance. Wrenches added or set to this wrench composer are persistent and are applied to the simulation at every step. This is useful to apply forces that are constant over a period of time, things like the thrust of a motor for instance.


> **Note** Permanent wrenches are composed into the instantaneous wrench before the instantaneous wrenches are applied to the simulation.


```python
resetresetreset((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Resets all internal buffers of selected environments.


**Parameters:**
 — env_ids – The indices of the object to reset. Defaults to None (all instances).


```python
write_data_to_simwrite_data_to_simwrite_data_to_sim(())[source][source][source]
```

Write external wrenches and joint commands to the simulation.


If any explicit actuators are present, then the actuator models are used to compute the joint commands. Otherwise, the joint commands are directly set into the simulation.


> **Note** We write external wrench to the simulation here since this function is called before the simulation step. This ensures that the external wrench is applied at every simulation step.


```python
updateupdateupdate((dtdtdt::: floatfloatfloat))[source][source][source]
```

Update the internal buffers.


The time step dt is used to compute numerical derivatives of quantities such as joint accelerations which are not provided by the simulator.


**Parameters:**
 — dt – The amount of time passed from last update call.


```python
find_bodiesfind_bodiesfind_bodies((name_keysname_keysname_keys::: str | Sequence[str]strstr ||| SequenceSequence[[[strstr]]], preserve_orderpreserve_orderpreserve_order::: boolboolbool === FalseFalseFalse)) → tuple[list[int], list[str]]→→ tuple[list[int], list[str]]tupletuple[[[listlist[[[intint]]],,, listlist[[[strstr]]]]]][source][source][source]
```

Find bodies in the articulation based on the name keys.


Please check the isaaclab.utils.string_utils.resolve_matching_names() function for more information on the name matching.


**Parameters:**
 — name_keys – A regular expression or a list of regular expressions to match the body names. preserve_order – Whether to preserve the order of the name keys in the output. Defaults to False.


**Returns:**
 — A tuple of lists containing the body indices and names.


```python
find_jointsfind_jointsfind_joints((name_keysname_keysname_keys::: str | Sequence[str]strstr ||| SequenceSequence[[[strstr]]], joint_subsetjoint_subsetjoint_subset::: list[str] | Nonelistlist[[[strstr]]] ||| NoneNone === NoneNoneNone, preserve_orderpreserve_orderpreserve_order::: boolboolbool === FalseFalseFalse)) → tuple[list[int], list[str]]→→ tuple[list[int], list[str]]tupletuple[[[listlist[[[intint]]],,, listlist[[[strstr]]]]]][source][source][source]
```

Find joints in the articulation based on the name keys.


Please see the isaaclab.utils.string.resolve_matching_names()isaaclab.utils.string.resolve_matching_names() function for more information on the name matching.


**Parameters:**
 — name_keys – A regular expression or a list of regular expressions to match the joint names. joint_subset – A subset of joints to search for. Defaults to None, which means all joints in the articulation are searched. preserve_order – Whether to preserve the order of the name keys in the output. Defaults to False.


**Returns:**
 — A tuple of lists containing the joint indices and names.


```python
find_fixed_tendonsfind_fixed_tendonsfind_fixed_tendons((name_keysname_keysname_keys::: str | Sequence[str]strstr ||| SequenceSequence[[[strstr]]], tendon_subsetstendon_subsetstendon_subsets::: list[str] | Nonelistlist[[[strstr]]] ||| NoneNone === NoneNoneNone, preserve_orderpreserve_orderpreserve_order::: boolboolbool === FalseFalseFalse)) → tuple[list[int], list[str]]→→ tuple[list[int], list[str]]tupletuple[[[listlist[[[intint]]],,, listlist[[[strstr]]]]]][source][source][source]
```

Find fixed tendons in the articulation based on the name keys.


Please see the isaaclab.utils.string.resolve_matching_names()isaaclab.utils.string.resolve_matching_names() function for more information on the name matching.


**Parameters:**
 — name_keys – A regular expression or a list of regular expressions to match the joint names with fixed tendons. tendon_subsets – A subset of joints with fixed tendons to search for. Defaults to None, which means all joints in the articulation are searched. preserve_order – Whether to preserve the order of the name keys in the output. Defaults to False.


**Returns:**
 — A tuple of lists containing the tendon indices and names.


```python
find_spatial_tendonsfind_spatial_tendonsfind_spatial_tendons((name_keysname_keysname_keys::: str | Sequence[str]strstr ||| SequenceSequence[[[strstr]]], tendon_subsetstendon_subsetstendon_subsets::: list[str] | Nonelistlist[[[strstr]]] ||| NoneNone === NoneNoneNone, preserve_orderpreserve_orderpreserve_order::: boolboolbool === FalseFalseFalse)) → tuple[list[int], list[str]]→→ tuple[list[int], list[str]]tupletuple[[[listlist[[[intint]]],,, listlist[[[strstr]]]]]][source][source][source]
```

Find spatial tendons in the articulation based on the name keys.


Please see the isaaclab.utils.string.resolve_matching_names()isaaclab.utils.string.resolve_matching_names() function for more information on the name matching.


**Parameters:**
 — name_keys – A regular expression or a list of regular expressions to match the tendon names. tendon_subsets – A subset of tendons to search for. Defaults to None, which means all tendons in the articulation are searched. preserve_order – Whether to preserve the order of the name keys in the output. Defaults to False.


**Returns:**
 — A tuple of lists containing the tendon indices and names.


```python
write_root_state_to_simwrite_root_state_to_simwrite_root_state_to_sim((root_stateroot_stateroot_state::: torch.Tensortorch.Tensortorch.Tensor, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set the root state over selected environment indices into the simulation.


The root state comprises of the cartesian position, quaternion orientation in (w, x, y, z), and linear and angular velocity. All the quantities are in the simulation frame.


**Parameters:**
 — root_state – Root state in simulation frame. Shape is (len(env_ids), 13). env_ids – Environment indices. If None, then all indices are used.


```python
write_root_com_state_to_simwrite_root_com_state_to_simwrite_root_com_state_to_sim((root_stateroot_stateroot_state::: torch.Tensortorch.Tensortorch.Tensor, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set the root center of mass state over selected environment indices into the simulation.


The root state comprises of the cartesian position, quaternion orientation in (w, x, y, z), and linear and angular velocity. All the quantities are in the simulation frame.


**Parameters:**
 — root_state – Root state in simulation frame. Shape is (len(env_ids), 13). env_ids – Environment indices. If None, then all indices are used.


```python
write_root_link_state_to_simwrite_root_link_state_to_simwrite_root_link_state_to_sim((root_stateroot_stateroot_state::: torch.Tensortorch.Tensortorch.Tensor, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set the root link state over selected environment indices into the simulation.


The root state comprises of the cartesian position, quaternion orientation in (w, x, y, z), and linear and angular velocity. All the quantities are in the simulation frame.


**Parameters:**
 — root_state – Root state in simulation frame. Shape is (len(env_ids), 13). env_ids – Environment indices. If None, then all indices are used.


```python
write_root_pose_to_simwrite_root_pose_to_simwrite_root_pose_to_sim((root_poseroot_poseroot_pose::: torch.Tensortorch.Tensortorch.Tensor, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set the root pose over selected environment indices into the simulation.


The root pose comprises of the cartesian position and quaternion orientation in (w, x, y, z).


**Parameters:**
 — root_pose – Root poses in simulation frame. Shape is (len(env_ids), 7). env_ids – Environment indices. If None, then all indices are used.


```python
write_root_link_pose_to_simwrite_root_link_pose_to_simwrite_root_link_pose_to_sim((root_poseroot_poseroot_pose::: torch.Tensortorch.Tensortorch.Tensor, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set the root link pose over selected environment indices into the simulation.


The root pose comprises of the cartesian position and quaternion orientation in (w, x, y, z).


**Parameters:**
 — root_pose – Root poses in simulation frame. Shape is (len(env_ids), 7). env_ids – Environment indices. If None, then all indices are used.


```python
write_root_com_pose_to_simwrite_root_com_pose_to_simwrite_root_com_pose_to_sim((root_poseroot_poseroot_pose::: torch.Tensortorch.Tensortorch.Tensor, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set the root center of mass pose over selected environment indices into the simulation.


The root pose comprises of the cartesian position and quaternion orientation in (w, x, y, z). The orientation is the orientation of the principle axes of inertia.


**Parameters:**
 — root_pose – Root center of mass poses in simulation frame. Shape is (len(env_ids), 7). env_ids – Environment indices. If None, then all indices are used.


```python
write_root_velocity_to_simwrite_root_velocity_to_simwrite_root_velocity_to_sim((root_velocityroot_velocityroot_velocity::: torch.Tensortorch.Tensortorch.Tensor, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set the root center of mass velocity over selected environment indices into the simulation.


The velocity comprises linear velocity (x, y, z) and angular velocity (x, y, z) in that order. NOTE: This sets the velocity of the root’s center of mass rather than the roots frame.


**Parameters:**
 — root_velocity – Root center of mass velocities in simulation world frame. Shape is (len(env_ids), 6). env_ids – Environment indices. If None, then all indices are used.


```python
write_root_com_velocity_to_simwrite_root_com_velocity_to_simwrite_root_com_velocity_to_sim((root_velocityroot_velocityroot_velocity::: torch.Tensortorch.Tensortorch.Tensor, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set the root center of mass velocity over selected environment indices into the simulation.


The velocity comprises linear velocity (x, y, z) and angular velocity (x, y, z) in that order. NOTE: This sets the velocity of the root’s center of mass rather than the roots frame.


**Parameters:**
 — root_velocity – Root center of mass velocities in simulation world frame. Shape is (len(env_ids), 6). env_ids – Environment indices. If None, then all indices are used.


```python
write_root_link_velocity_to_simwrite_root_link_velocity_to_simwrite_root_link_velocity_to_sim((root_velocityroot_velocityroot_velocity::: torch.Tensortorch.Tensortorch.Tensor, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set the root link velocity over selected environment indices into the simulation.


The velocity comprises linear velocity (x, y, z) and angular velocity (x, y, z) in that order. NOTE: This sets the velocity of the root’s frame rather than the roots center of mass.


**Parameters:**
 — root_velocity – Root frame velocities in simulation world frame. Shape is (len(env_ids), 6). env_ids – Environment indices. If None, then all indices are used.


```python
write_joint_state_to_simwrite_joint_state_to_simwrite_joint_state_to_sim((positionpositionposition::: torch.Tensortorch.Tensortorch.Tensor, velocityvelocityvelocity::: torch.Tensortorch.Tensortorch.Tensor, joint_idsjoint_idsjoint_ids::: Sequence[int] | slice | NoneSequenceSequence[[[intint]]] ||| sliceslice ||| NoneNone === NoneNoneNone, env_idsenv_idsenv_ids::: Sequence[int] | slice | NoneSequenceSequence[[[intint]]] ||| sliceslice ||| NoneNone === NoneNoneNone))[source][source][source]
```

Write joint positions and velocities to the simulation.


**Parameters:**
 — position – Joint positions. Shape is (len(env_ids), len(joint_ids)). velocity – Joint velocities. Shape is (len(env_ids), len(joint_ids)). joint_ids – The joint indices to set the targets for. Defaults to None (all joints). env_ids – The environment indices to set the targets for. Defaults to None (all environments).


```python
write_joint_position_to_simwrite_joint_position_to_simwrite_joint_position_to_sim((positionpositionposition::: torch.Tensortorch.Tensortorch.Tensor, joint_idsjoint_idsjoint_ids::: Sequence[int] | slice | NoneSequenceSequence[[[intint]]] ||| sliceslice ||| NoneNone === NoneNoneNone, env_idsenv_idsenv_ids::: Sequence[int] | slice | NoneSequenceSequence[[[intint]]] ||| sliceslice ||| NoneNone === NoneNoneNone))[source][source][source]
```

Write joint positions to the simulation.


**Parameters:**
 — position – Joint positions. Shape is (len(env_ids), len(joint_ids)). joint_ids – The joint indices to set the targets for. Defaults to None (all joints). env_ids – The environment indices to set the targets for. Defaults to None (all environments).


```python
write_joint_velocity_to_simwrite_joint_velocity_to_simwrite_joint_velocity_to_sim((velocityvelocityvelocity::: torch.Tensortorch.Tensortorch.Tensor, joint_idsjoint_idsjoint_ids::: Sequence[int] | slice | NoneSequenceSequence[[[intint]]] ||| sliceslice ||| NoneNone === NoneNoneNone, env_idsenv_idsenv_ids::: Sequence[int] | slice | NoneSequenceSequence[[[intint]]] ||| sliceslice ||| NoneNone === NoneNoneNone))[source][source][source]
```

Write joint velocities to the simulation.


**Parameters:**
 — velocity – Joint velocities. Shape is (len(env_ids), len(joint_ids)). joint_ids – The joint indices to set the targets for. Defaults to None (all joints). env_ids – The environment indices to set the targets for. Defaults to None (all environments).


```python
write_joint_stiffness_to_simwrite_joint_stiffness_to_simwrite_joint_stiffness_to_sim((stiffnessstiffnessstiffness::: torch.Tensor | floattorch.Tensortorch.Tensor ||| floatfloat, joint_idsjoint_idsjoint_ids::: Sequence[int] | slice | NoneSequenceSequence[[[intint]]] ||| sliceslice ||| NoneNone === NoneNoneNone, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Write joint stiffness into the simulation.


**Parameters:**
 — stiffness – Joint stiffness. Shape is (len(env_ids), len(joint_ids)). joint_ids – The joint indices to set the stiffness for. Defaults to None (all joints). env_ids – The environment indices to set the stiffness for. Defaults to None (all environments).


```python
write_joint_damping_to_simwrite_joint_damping_to_simwrite_joint_damping_to_sim((dampingdampingdamping::: torch.Tensor | floattorch.Tensortorch.Tensor ||| floatfloat, joint_idsjoint_idsjoint_ids::: Sequence[int] | slice | NoneSequenceSequence[[[intint]]] ||| sliceslice ||| NoneNone === NoneNoneNone, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Write joint damping into the simulation.


**Parameters:**
 — damping – Joint damping. Shape is (len(env_ids), len(joint_ids)). joint_ids – The joint indices to set the damping for. Defaults to None (all joints). env_ids – The environment indices to set the damping for. Defaults to None (all environments).


```python
write_joint_position_limit_to_simwrite_joint_position_limit_to_simwrite_joint_position_limit_to_sim((limitslimitslimits::: torch.Tensor | floattorch.Tensortorch.Tensor ||| floatfloat, joint_idsjoint_idsjoint_ids::: Sequence[int] | slice | NoneSequenceSequence[[[intint]]] ||| sliceslice ||| NoneNone === NoneNoneNone, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone, warn_limit_violationwarn_limit_violationwarn_limit_violation::: boolboolbool === TrueTrueTrue))[source][source][source]
```

Write joint position limits into the simulation.


**Parameters:**
 — limits – Joint limits. Shape is (len(env_ids), len(joint_ids), 2). joint_ids – The joint indices to set the limits for. Defaults to None (all joints). env_ids – The environment indices to set the limits for. Defaults to None (all environments). warn_limit_violation – Whether to use warning or info level logging when default joint positions exceed the new limits. Defaults to True.


```python
write_joint_velocity_limit_to_simwrite_joint_velocity_limit_to_simwrite_joint_velocity_limit_to_sim((limitslimitslimits::: torch.Tensor | floattorch.Tensortorch.Tensor ||| floatfloat, joint_idsjoint_idsjoint_ids::: Sequence[int] | slice | NoneSequenceSequence[[[intint]]] ||| sliceslice ||| NoneNone === NoneNoneNone, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Write joint max velocity to the simulation.


The velocity limit is used to constrain the joint velocities in the physics engine. The joint will only be able to reach this velocity if the joint’s effort limit is sufficiently large. If the joint is moving faster than this velocity, the physics engine will actually try to brake the joint to reach this velocity.


**Parameters:**
 — limits – Joint max velocity. Shape is (len(env_ids), len(joint_ids)). joint_ids – The joint indices to set the max velocity for. Defaults to None (all joints). env_ids – The environment indices to set the max velocity for. Defaults to None (all environments).


```python
write_joint_effort_limit_to_simwrite_joint_effort_limit_to_simwrite_joint_effort_limit_to_sim((limitslimitslimits::: torch.Tensor | floattorch.Tensortorch.Tensor ||| floatfloat, joint_idsjoint_idsjoint_ids::: Sequence[int] | slice | NoneSequenceSequence[[[intint]]] ||| sliceslice ||| NoneNone === NoneNoneNone, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Write joint effort limits into the simulation.


The effort limit is used to constrain the computed joint efforts in the physics engine. If the computed effort exceeds this limit, the physics engine will clip the effort to this value.


**Parameters:**
 — limits – Joint torque limits. Shape is (len(env_ids), len(joint_ids)). joint_ids – The joint indices to set the joint torque limits for. Defaults to None (all joints). env_ids – The environment indices to set the joint torque limits for. Defaults to None (all environments).


```python
write_joint_armature_to_simwrite_joint_armature_to_simwrite_joint_armature_to_sim((armaturearmaturearmature::: torch.Tensor | floattorch.Tensortorch.Tensor ||| floatfloat, joint_idsjoint_idsjoint_ids::: Sequence[int] | slice | NoneSequenceSequence[[[intint]]] ||| sliceslice ||| NoneNone === NoneNoneNone, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Write joint armature into the simulation.


The armature is directly added to the corresponding joint-space inertia. It helps improve the simulation stability by reducing the joint velocities.


**Parameters:**
 — armature – Joint armature. Shape is (len(env_ids), len(joint_ids)). joint_ids – The joint indices to set the joint torque limits for. Defaults to None (all joints). env_ids – The environment indices to set the joint torque limits for. Defaults to None (all environments).


```python
write_joint_friction_coefficient_to_simwrite_joint_friction_coefficient_to_simwrite_joint_friction_coefficient_to_sim((joint_friction_coeffjoint_friction_coeffjoint_friction_coeff::: torch.Tensor | floattorch.Tensortorch.Tensor ||| floatfloat, joint_dynamic_friction_coeffjoint_dynamic_friction_coeffjoint_dynamic_friction_coeff::: torch.Tensor | float | Nonetorch.Tensortorch.Tensor ||| floatfloat ||| NoneNone === NoneNoneNone, joint_viscous_friction_coeffjoint_viscous_friction_coeffjoint_viscous_friction_coeff::: torch.Tensor | float | Nonetorch.Tensortorch.Tensor ||| floatfloat ||| NoneNone === NoneNoneNone, joint_idsjoint_idsjoint_ids::: Sequence[int] | slice | NoneSequenceSequence[[[intint]]] ||| sliceslice ||| NoneNone === NoneNoneNone, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Write joint friction coefficients into the simulation.


For Isaac Sim versions below 5.0, only the static friction coefficient is set. This limits the resisting force or torque up to a maximum proportional to the transmitted spatial force: \(\|F_{resist}\| \leq \mu_s \, \|F_{spatial}\|\).


For Isaac Sim versions 5.0 and above, the static, dynamic, and viscous friction coefficients are set. The model combines Coulomb (static & dynamic) friction with a viscous term:


- Static friction \(\mu_s\) defines the maximum effort that prevents motion at rest.

- Dynamic friction \(\mu_d\) applies once motion begins and remains constant during motion.

- Viscous friction \(c_v\) is a velocity-proportional resistive term.


**Parameters:**
 — joint_friction_coeff – Static friction coefficient \(\mu_s\). Shape is (len(env_ids), len(joint_ids)). Scalars are broadcast to all selections. joint_dynamic_friction_coeff – Dynamic (Coulomb) friction coefficient \(\mu_d\). Same shape as above. If None, the dynamic coefficient is not updated. joint_viscous_friction_coeff – Viscous friction coefficient \(c_v\). Same shape as above. If None, the viscous coefficient is not updated. joint_ids – The joint indices to set the friction coefficients for. Defaults to None (all joints). env_ids – The environment indices to set the friction coefficients for. Defaults to None (all environments).


```python
set_external_force_and_torqueset_external_force_and_torqueset_external_force_and_torque((forcesforcesforces::: torch.Tensortorch.Tensortorch.Tensor, torquestorquestorques::: torch.Tensortorch.Tensortorch.Tensor, positionspositionspositions::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone, body_idsbody_idsbody_ids::: Sequence[int] | slice | NoneSequenceSequence[[[intint]]] ||| sliceslice ||| NoneNone === NoneNoneNone, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone, is_globalis_globalis_global::: boolboolbool === FalseFalseFalse))[source][source][source]
```

Set external force and torque to apply on the asset’s bodies in their local frame.


For many applications, we want to keep the applied external force on rigid bodies constant over a period of time (for instance, during the policy control). This function allows us to store the external force and torque into buffers which are then applied to the simulation at every step. Optionally, set the position to apply the external wrench at (in the local link frame of the bodies).


> **Caution** If the function is called with empty forces and torques, then this function disables the application of external wrench to the simulation. # example of disabling external wrench asset.set_external_force_and_torque(forces=torch.zeros(0, 3), torques=torch.zeros(0, 3))


> **Note** This function does not apply the external wrench to the simulation. It only fills the buffers with the desired values. To apply the external wrench, call the write_data_to_sim()write_data_to_sim() function right before the simulation step.


**Parameters:**
 — forces – External forces in bodies’ local frame. Shape is (len(env_ids), len(body_ids), 3). torques – External torques in bodies’ local frame. Shape is (len(env_ids), len(body_ids), 3). positions – Positions to apply external wrench. Shape is (len(env_ids), len(body_ids), 3). Defaults to None. body_ids – Body indices to apply external wrench to. Defaults to None (all bodies). env_ids – Environment indices to apply external wrench to. Defaults to None (all instances). is_global – Whether to apply the external wrench in the global frame. Defaults to False. If set to False, the external wrench is applied in the link frame of the articulations’ bodies.


```python
set_joint_position_targetset_joint_position_targetset_joint_position_target((targettargettarget::: torch.Tensortorch.Tensortorch.Tensor, joint_idsjoint_idsjoint_ids::: Sequence[int] | slice | NoneSequenceSequence[[[intint]]] ||| sliceslice ||| NoneNone === NoneNoneNone, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set joint position targets into internal buffers.


This function does not apply the joint targets to the simulation. It only fills the buffers with the desired values. To apply the joint targets, call the write_data_to_sim()write_data_to_sim() function.


**Parameters:**
 — target – Joint position targets. Shape is (len(env_ids), len(joint_ids)). joint_ids – The joint indices to set the targets for. Defaults to None (all joints). env_ids – The environment indices to set the targets for. Defaults to None (all environments).


```python
set_joint_velocity_targetset_joint_velocity_targetset_joint_velocity_target((targettargettarget::: torch.Tensortorch.Tensortorch.Tensor, joint_idsjoint_idsjoint_ids::: Sequence[int] | slice | NoneSequenceSequence[[[intint]]] ||| sliceslice ||| NoneNone === NoneNoneNone, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set joint velocity targets into internal buffers.


This function does not apply the joint targets to the simulation. It only fills the buffers with the desired values. To apply the joint targets, call the write_data_to_sim()write_data_to_sim() function.


**Parameters:**
 — target – Joint velocity targets. Shape is (len(env_ids), len(joint_ids)). joint_ids – The joint indices to set the targets for. Defaults to None (all joints). env_ids – The environment indices to set the targets for. Defaults to None (all environments).


```python
set_joint_effort_targetset_joint_effort_targetset_joint_effort_target((targettargettarget::: torch.Tensortorch.Tensortorch.Tensor, joint_idsjoint_idsjoint_ids::: Sequence[int] | slice | NoneSequenceSequence[[[intint]]] ||| sliceslice ||| NoneNone === NoneNoneNone, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set joint efforts into internal buffers.


This function does not apply the joint targets to the simulation. It only fills the buffers with the desired values. To apply the joint targets, call the write_data_to_sim()write_data_to_sim() function.


**Parameters:**
 — target – Joint effort targets. Shape is (len(env_ids), len(joint_ids)). joint_ids – The joint indices to set the targets for. Defaults to None (all joints). env_ids – The environment indices to set the targets for. Defaults to None (all environments).


```python
set_fixed_tendon_stiffnessset_fixed_tendon_stiffnessset_fixed_tendon_stiffness((stiffnessstiffnessstiffness::: torch.Tensortorch.Tensortorch.Tensor, fixed_tendon_idsfixed_tendon_idsfixed_tendon_ids::: Sequence[int] | slice | NoneSequenceSequence[[[intint]]] ||| sliceslice ||| NoneNone === NoneNoneNone, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set fixed tendon stiffness into internal buffers.


This function does not apply the tendon stiffness to the simulation. It only fills the buffers with the desired values. To apply the tendon stiffness, call the write_fixed_tendon_properties_to_sim()write_fixed_tendon_properties_to_sim() method.


**Parameters:**
 — stiffness – Fixed tendon stiffness. Shape is (len(env_ids), len(fixed_tendon_ids)). fixed_tendon_ids – The tendon indices to set the stiffness for. Defaults to None (all fixed tendons). env_ids – The environment indices to set the stiffness for. Defaults to None (all environments).


```python
set_fixed_tendon_dampingset_fixed_tendon_dampingset_fixed_tendon_damping((dampingdampingdamping::: torch.Tensortorch.Tensortorch.Tensor, fixed_tendon_idsfixed_tendon_idsfixed_tendon_ids::: Sequence[int] | slice | NoneSequenceSequence[[[intint]]] ||| sliceslice ||| NoneNone === NoneNoneNone, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set fixed tendon damping into internal buffers.


This function does not apply the tendon damping to the simulation. It only fills the buffers with the desired values. To apply the tendon damping, call the write_fixed_tendon_properties_to_sim()write_fixed_tendon_properties_to_sim() function.


**Parameters:**
 — damping – Fixed tendon damping. Shape is (len(env_ids), len(fixed_tendon_ids)). fixed_tendon_ids – The tendon indices to set the damping for. Defaults to None (all fixed tendons). env_ids – The environment indices to set the damping for. Defaults to None (all environments).


```python
set_fixed_tendon_limit_stiffnessset_fixed_tendon_limit_stiffnessset_fixed_tendon_limit_stiffness((limit_stiffnesslimit_stiffnesslimit_stiffness::: torch.Tensortorch.Tensortorch.Tensor, fixed_tendon_idsfixed_tendon_idsfixed_tendon_ids::: Sequence[int] | slice | NoneSequenceSequence[[[intint]]] ||| sliceslice ||| NoneNone === NoneNoneNone, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set fixed tendon limit stiffness efforts into internal buffers.


This function does not apply the tendon limit stiffness to the simulation. It only fills the buffers with the desired values. To apply the tendon limit stiffness, call the write_fixed_tendon_properties_to_sim()write_fixed_tendon_properties_to_sim() method.


**Parameters:**
 — limit_stiffness – Fixed tendon limit stiffness. Shape is (len(env_ids), len(fixed_tendon_ids)). fixed_tendon_ids – The tendon indices to set the limit stiffness for. Defaults to None (all fixed tendons). env_ids – The environment indices to set the limit stiffness for. Defaults to None (all environments).


```python
set_fixed_tendon_position_limitset_fixed_tendon_position_limitset_fixed_tendon_position_limit((limitlimitlimit::: torch.Tensortorch.Tensortorch.Tensor, fixed_tendon_idsfixed_tendon_idsfixed_tendon_ids::: Sequence[int] | slice | NoneSequenceSequence[[[intint]]] ||| sliceslice ||| NoneNone === NoneNoneNone, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set fixed tendon limit efforts into internal buffers.


This function does not apply the tendon limit to the simulation. It only fills the buffers with the desired values. To apply the tendon limit, call the write_fixed_tendon_properties_to_sim()write_fixed_tendon_properties_to_sim() function.


Args:limit: Fixed tendon limit. Shape is (len(env_ids), len(fixed_tendon_ids)). fixed_tendon_ids: The tendon indices to set the limit for. Defaults to None (all fixed tendons). env_ids: The environment indices to set the limit for. Defaults to None (all environments).


```python
set_fixed_tendon_rest_lengthset_fixed_tendon_rest_lengthset_fixed_tendon_rest_length((rest_lengthrest_lengthrest_length::: torch.Tensortorch.Tensortorch.Tensor, fixed_tendon_idsfixed_tendon_idsfixed_tendon_ids::: Sequence[int] | slice | NoneSequenceSequence[[[intint]]] ||| sliceslice ||| NoneNone === NoneNoneNone, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set fixed tendon rest length efforts into internal buffers.


This function does not apply the tendon rest length to the simulation. It only fills the buffers with the desired values. To apply the tendon rest length, call the write_fixed_tendon_properties_to_sim()write_fixed_tendon_properties_to_sim() method.


**Parameters:**
 — rest_length – Fixed tendon rest length. Shape is (len(env_ids), len(fixed_tendon_ids)). fixed_tendon_ids – The tendon indices to set the rest length for. Defaults to None (all fixed tendons). env_ids – The environment indices to set the rest length for. Defaults to None (all environments).


```python
set_fixed_tendon_offsetset_fixed_tendon_offsetset_fixed_tendon_offset((offsetoffsetoffset::: torch.Tensortorch.Tensortorch.Tensor, fixed_tendon_idsfixed_tendon_idsfixed_tendon_ids::: Sequence[int] | slice | NoneSequenceSequence[[[intint]]] ||| sliceslice ||| NoneNone === NoneNoneNone, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set fixed tendon offset efforts into internal buffers.


This function does not apply the tendon offset to the simulation. It only fills the buffers with the desired values. To apply the tendon offset, call the write_fixed_tendon_properties_to_sim()write_fixed_tendon_properties_to_sim() function.


**Parameters:**
 — offset – Fixed tendon offset. Shape is (len(env_ids), len(fixed_tendon_ids)). fixed_tendon_ids – The tendon indices to set the offset for. Defaults to None (all fixed tendons). env_ids – The environment indices to set the offset for. Defaults to None (all environments).


```python
write_fixed_tendon_properties_to_simwrite_fixed_tendon_properties_to_simwrite_fixed_tendon_properties_to_sim((fixed_tendon_idsfixed_tendon_idsfixed_tendon_ids::: Sequence[int] | slice | NoneSequenceSequence[[[intint]]] ||| sliceslice ||| NoneNone === NoneNoneNone, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Write fixed tendon properties into the simulation.


**Parameters:**
 — fixed_tendon_ids – The fixed tendon indices to set the limits for. Defaults to None (all fixed tendons). env_ids – The environment indices to set the limits for. Defaults to None (all environments).


```python
set_spatial_tendon_stiffnessset_spatial_tendon_stiffnessset_spatial_tendon_stiffness((stiffnessstiffnessstiffness::: torch.Tensortorch.Tensortorch.Tensor, spatial_tendon_idsspatial_tendon_idsspatial_tendon_ids::: Sequence[int] | slice | NoneSequenceSequence[[[intint]]] ||| sliceslice ||| NoneNone === NoneNoneNone, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set spatial tendon stiffness into internal buffers.


This function does not apply the tendon stiffness to the simulation. It only fills the buffers with the desired values. To apply the tendon stiffness, call the write_spatial_tendon_properties_to_sim()write_spatial_tendon_properties_to_sim() method.


**Parameters:**
 — stiffness – Spatial tendon stiffness. Shape is (len(env_ids), len(spatial_tendon_ids)). spatial_tendon_ids – The tendon indices to set the stiffness for. Defaults to None (all spatial tendons). env_ids – The environment indices to set the stiffness for. Defaults to None (all environments).


```python
set_spatial_tendon_dampingset_spatial_tendon_dampingset_spatial_tendon_damping((dampingdampingdamping::: torch.Tensortorch.Tensortorch.Tensor, spatial_tendon_idsspatial_tendon_idsspatial_tendon_ids::: Sequence[int] | slice | NoneSequenceSequence[[[intint]]] ||| sliceslice ||| NoneNone === NoneNoneNone, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set spatial tendon damping into internal buffers.


This function does not apply the tendon damping to the simulation. It only fills the buffers with the desired values. To apply the tendon damping, call the write_spatial_tendon_properties_to_sim()write_spatial_tendon_properties_to_sim() method.


**Parameters:**
 — damping – Spatial tendon damping. Shape is (len(env_ids), len(spatial_tendon_ids)). spatial_tendon_ids – The tendon indices to set the damping for. Defaults to None, which means all spatial tendons. env_ids – The environment indices to set the damping for. Defaults to None, which means all environments.


```python
set_spatial_tendon_limit_stiffnessset_spatial_tendon_limit_stiffnessset_spatial_tendon_limit_stiffness((limit_stiffnesslimit_stiffnesslimit_stiffness::: torch.Tensortorch.Tensortorch.Tensor, spatial_tendon_idsspatial_tendon_idsspatial_tendon_ids::: Sequence[int] | slice | NoneSequenceSequence[[[intint]]] ||| sliceslice ||| NoneNone === NoneNoneNone, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set spatial tendon limit stiffness into internal buffers.


This function does not apply the tendon limit stiffness to the simulation. It only fills the buffers with the desired values. To apply the tendon limit stiffness, call the write_spatial_tendon_properties_to_sim()write_spatial_tendon_properties_to_sim() method.


**Parameters:**
 — limit_stiffness – Spatial tendon limit stiffness. Shape is (len(env_ids), len(spatial_tendon_ids)). spatial_tendon_ids – The tendon indices to set the limit stiffness for. Defaults to None, which means all spatial tendons. env_ids – The environment indices to set the limit stiffness for. Defaults to None (all environments).


```python
set_spatial_tendon_offsetset_spatial_tendon_offsetset_spatial_tendon_offset((offsetoffsetoffset::: torch.Tensortorch.Tensortorch.Tensor, spatial_tendon_idsspatial_tendon_idsspatial_tendon_ids::: Sequence[int] | slice | NoneSequenceSequence[[[intint]]] ||| sliceslice ||| NoneNone === NoneNoneNone, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set spatial tendon offset efforts into internal buffers.


This function does not apply the tendon offset to the simulation. It only fills the buffers with the desired values. To apply the tendon offset, call the write_spatial_tendon_properties_to_sim()write_spatial_tendon_properties_to_sim() method.


**Parameters:**
 — offset – Spatial tendon offset. Shape is (len(env_ids), len(spatial_tendon_ids)). spatial_tendon_ids – The tendon indices to set the offset for. Defaults to None (all spatial tendons). env_ids – The environment indices to set the offset for. Defaults to None (all environments).


```python
write_spatial_tendon_properties_to_simwrite_spatial_tendon_properties_to_simwrite_spatial_tendon_properties_to_sim((spatial_tendon_idsspatial_tendon_idsspatial_tendon_ids::: Sequence[int] | slice | NoneSequenceSequence[[[intint]]] ||| sliceslice ||| NoneNone === NoneNoneNone, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Write spatial tendon properties into the simulation.


**Parameters:**
 — spatial_tendon_ids – The spatial tendon indices to set the properties for. Defaults to None, which means all spatial tendons. env_ids – The environment indices to set the properties for. Defaults to None, which means all environments.


```python
write_joint_friction_to_simwrite_joint_friction_to_simwrite_joint_friction_to_sim((joint_frictionjoint_frictionjoint_friction::: torch.Tensor | floattorch.Tensortorch.Tensor ||| floatfloat, joint_idsjoint_idsjoint_ids::: Sequence[int] | slice | NoneSequenceSequence[[[intint]]] ||| sliceslice ||| NoneNone === NoneNoneNone, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Write joint friction coefficients into the simulation.


Deprecated since version 2.1.0: Please use write_joint_friction_coefficient_to_sim()write_joint_friction_coefficient_to_sim() instead.


```python
propertypropertyproperty devicedevicedevice::: strstr
```

Memory device for computation.


```python
propertypropertyproperty has_debug_vis_implementationhas_debug_vis_implementationhas_debug_vis_implementation::: boolbool
```

Whether the asset has a debug visualization implemented.


```python
propertypropertyproperty is_initializedis_initializedis_initialized::: boolbool
```

Whether the asset is initialized.


Returns True if the asset is initialized, False otherwise.


```python
set_debug_visset_debug_visset_debug_vis((debug_visdebug_visdebug_vis::: boolboolbool)) → bool→→ boolboolbool
```

Sets whether to visualize the asset data.


**Parameters:**
 — debug_vis – Whether to visualize the asset data.


**Returns:**
 — Whether the debug visualization was successfully set. False if the asset does not support debug visualization.


```python
set_visibilityset_visibilityset_visibility((visiblevisiblevisible::: boolboolbool, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))
```

Set the visibility of the prims corresponding to the asset.


This operation affects the visibility of the prims corresponding to the asset in the USD stage. It is useful for toggling the visibility of the asset in the simulator. For instance, one can hide the asset when it is not being used to reduce the rendering overhead.


> **Note** This operation uses the PXR API to set the visibility of the prims. Thus, the operation may have an overhead if the number of prims is large.


**Parameters:**
 — visible – Whether to make the prims visible or not. env_ids – The indices of the object to set visibility. Defaults to None (all instances).


```python
write_joint_limits_to_simwrite_joint_limits_to_simwrite_joint_limits_to_sim((limitslimitslimits::: torch.Tensor | floattorch.Tensortorch.Tensor ||| floatfloat, joint_idsjoint_idsjoint_ids::: Sequence[int] | slice | NoneSequenceSequence[[[intint]]] ||| sliceslice ||| NoneNone === NoneNoneNone, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone, warn_limit_violationwarn_limit_violationwarn_limit_violation::: boolboolbool === TrueTrueTrue))[source][source][source]
```

Write joint limits into the simulation.


Deprecated since version 2.1.0: Please use write_joint_position_limit_to_sim()write_joint_position_limit_to_sim() instead.


```python
set_fixed_tendon_limitset_fixed_tendon_limitset_fixed_tendon_limit((limitlimitlimit::: torch.Tensortorch.Tensortorch.Tensor, fixed_tendon_idsfixed_tendon_idsfixed_tendon_ids::: Sequence[int] | slice | NoneSequenceSequence[[[intint]]] ||| sliceslice ||| NoneNone === NoneNoneNone, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set fixed tendon position limits into internal buffers.


Deprecated since version 2.1.0: Please use set_fixed_tendon_position_limit()set_fixed_tendon_position_limit() instead.


```python
classclassclass isaaclab.assets.isaaclab.assets.isaaclab.assets.ArticulationDataArticulationDataArticulationData[source][source][source]
```

Bases: objectobject


Data container for an articulation.


This class contains the data for an articulation in the simulation. The data includes the state of the root rigid body, the state of all the bodies in the articulation, and the joint state. The data is stored in the simulation world frame unless otherwise specified.


An articulation is comprised of multiple rigid bodies or links. For a rigid body, there are two frames of reference that are used:


- Actor frame: The frame of reference of the rigid body prim. This typically corresponds to the Xform prim with the rigid body schema.

- Center of mass frame: The frame of reference of the center of mass of the rigid body.


Depending on the settings, the two frames may not coincide with each other. In the robotics sense, the actor frame can be interpreted as the link frame.


Attributes:


body_namesbody_names Body names in the order parsed by the simulation view. joint_namesjoint_names Joint names in the order parsed by the simulation view. fixed_tendon_namesfixed_tendon_names Fixed tendon names in the order parsed by the simulation view. spatial_tendon_namesspatial_tendon_names Spatial tendon names in the order parsed by the simulation view. default_root_statedefault_root_state Default root state [pos, quat, lin_vel, ang_vel] in the local environment frame. default_joint_posdefault_joint_pos Default joint positions of all joints. default_joint_veldefault_joint_vel Default joint velocities of all joints. default_massdefault_mass Default mass for all the bodies in the articulation. default_inertiadefault_inertia Default inertia for all the bodies in the articulation. default_joint_stiffnessdefault_joint_stiffness Default joint stiffness of all joints. default_joint_dampingdefault_joint_damping Default joint damping of all joints. default_joint_armaturedefault_joint_armature Default joint armature of all joints. default_joint_friction_coeffdefault_joint_friction_coeff Default joint static friction coefficient of all joints. default_joint_dynamic_friction_coeffdefault_joint_dynamic_friction_coeff Default joint dynamic friction coefficient of all joints. default_joint_viscous_friction_coeffdefault_joint_viscous_friction_coeff Default joint viscous friction coefficient of all joints. default_joint_pos_limitsdefault_joint_pos_limits Default joint position limits of all joints. default_fixed_tendon_stiffnessdefault_fixed_tendon_stiffness Default tendon stiffness of all fixed tendons. default_fixed_tendon_dampingdefault_fixed_tendon_damping Default tendon damping of all fixed tendons. default_fixed_tendon_limit_stiffnessdefault_fixed_tendon_limit_stiffness Default tendon limit stiffness of all fixed tendons. default_fixed_tendon_rest_lengthdefault_fixed_tendon_rest_length Default tendon rest length of all fixed tendons. default_fixed_tendon_offsetdefault_fixed_tendon_offset Default tendon offset of all fixed tendons. default_fixed_tendon_pos_limitsdefault_fixed_tendon_pos_limits Default tendon position limits of all fixed tendons. default_spatial_tendon_stiffnessdefault_spatial_tendon_stiffness Default tendon stiffness of all spatial tendons. default_spatial_tendon_dampingdefault_spatial_tendon_damping Default tendon damping of all spatial tendons. default_spatial_tendon_limit_stiffnessdefault_spatial_tendon_limit_stiffness Default tendon limit stiffness of all spatial tendons. default_spatial_tendon_offsetdefault_spatial_tendon_offset Default tendon offset of all spatial tendons. joint_pos_targetjoint_pos_target Joint position targets commanded by the user. joint_vel_targetjoint_vel_target Joint velocity targets commanded by the user. joint_effort_targetjoint_effort_target Joint effort targets commanded by the user. computed_torquecomputed_torque Joint torques computed from the actuator model (before clipping). applied_torqueapplied_torque Joint torques applied from the actuator model (after clipping). joint_stiffnessjoint_stiffness Joint stiffness provided to the simulation. joint_dampingjoint_damping Joint damping provided to the simulation. joint_armaturejoint_armature Joint armature provided to the simulation. joint_friction_coeffjoint_friction_coeff Joint static friction coefficient provided to the simulation. joint_dynamic_friction_coeffjoint_dynamic_friction_coeff Joint dynamic friction coefficient provided to the simulation. joint_viscous_friction_coeffjoint_viscous_friction_coeff Joint viscous friction coefficient provided to the simulation. joint_pos_limitsjoint_pos_limits Joint position limits provided to the simulation. joint_vel_limitsjoint_vel_limits Joint maximum velocity provided to the simulation. joint_effort_limitsjoint_effort_limits Joint maximum effort provided to the simulation. soft_joint_pos_limitssoft_joint_pos_limits Soft joint positions limits for all joints. soft_joint_vel_limitssoft_joint_vel_limits Soft joint velocity limits for all joints. gear_ratiogear_ratio Gear ratio for relating motor torques to applied Joint torques. fixed_tendon_stiffnessfixed_tendon_stiffness Fixed tendon stiffness provided to the simulation. fixed_tendon_dampingfixed_tendon_damping Fixed tendon damping provided to the simulation. fixed_tendon_limit_stiffnessfixed_tendon_limit_stiffness Fixed tendon limit stiffness provided to the simulation. fixed_tendon_rest_lengthfixed_tendon_rest_length Fixed tendon rest length provided to the simulation. fixed_tendon_offsetfixed_tendon_offset Fixed tendon offset provided to the simulation. fixed_tendon_pos_limitsfixed_tendon_pos_limits Fixed tendon position limits provided to the simulation. spatial_tendon_stiffnessspatial_tendon_stiffness Spatial tendon stiffness provided to the simulation. spatial_tendon_dampingspatial_tendon_damping Spatial tendon damping provided to the simulation. spatial_tendon_limit_stiffnessspatial_tendon_limit_stiffness Spatial tendon limit stiffness provided to the simulation. spatial_tendon_offsetspatial_tendon_offset Spatial tendon offset provided to the simulation. root_link_pose_wroot_link_pose_w Root link pose [pos, quat] in simulation world frame. root_link_vel_wroot_link_vel_w Root link velocity [lin_vel, ang_vel] in simulation world frame. root_com_pose_wroot_com_pose_w Root center of mass pose [pos, quat] in simulation world frame. root_com_vel_wroot_com_vel_w Root center of mass velocity [lin_vel, ang_vel] in simulation world frame. root_state_wroot_state_w Root state [pos, quat, lin_vel, ang_vel] in simulation world frame. root_link_state_wroot_link_state_w Root state [pos, quat, lin_vel, ang_vel] in simulation world frame. root_com_state_wroot_com_state_w Root center of mass state [pos, quat, lin_vel, ang_vel] in simulation world frame. body_link_pose_wbody_link_pose_w Body link pose [pos, quat] in simulation world frame. body_link_vel_wbody_link_vel_w Body link velocity [lin_vel, ang_vel] in simulation world frame. body_com_pose_wbody_com_pose_w Body center of mass pose [pos, quat] in simulation world frame. body_com_vel_wbody_com_vel_w Body center of mass velocity [lin_vel, ang_vel] in simulation world frame. body_state_wbody_state_w State of all bodies [pos, quat, lin_vel, ang_vel] in simulation world frame. body_link_state_wbody_link_state_w State of all bodies' link frame`[pos, quat, lin_vel, ang_vel]` in simulation world frame. body_com_state_wbody_com_state_w State of all bodies center of mass [pos, quat, lin_vel, ang_vel] in simulation world frame. body_com_acc_wbody_com_acc_w Acceleration of all bodies center of mass [lin_acc, ang_acc]. body_com_pose_bbody_com_pose_b Center of mass pose [pos, quat] of all bodies in their respective body's link frames. body_incoming_joint_wrench_bbody_incoming_joint_wrench_b Joint reaction wrench applied from body parent to child body in parent body frame. joint_posjoint_pos Joint positions of all joints. joint_veljoint_vel Joint velocities of all joints. joint_accjoint_acc Joint acceleration of all joints. projected_gravity_bprojected_gravity_b Projection of the gravity direction on base frame. heading_wheading_w Yaw heading of the base frame (in radians). root_link_lin_vel_broot_link_lin_vel_b Root link linear velocity in base frame. root_link_ang_vel_broot_link_ang_vel_b Root link angular velocity in base world frame. root_com_lin_vel_broot_com_lin_vel_b Root center of mass linear velocity in base frame. root_com_ang_vel_broot_com_ang_vel_b Root center of mass angular velocity in base world frame. root_link_pos_wroot_link_pos_w Root link position in simulation world frame. root_link_quat_wroot_link_quat_w Root link orientation (w, x, y, z) in simulation world frame. root_link_lin_vel_wroot_link_lin_vel_w Root linear velocity in simulation world frame. root_link_ang_vel_wroot_link_ang_vel_w Root link angular velocity in simulation world frame. root_com_pos_wroot_com_pos_w Root center of mass position in simulation world frame. root_com_quat_wroot_com_quat_w Root center of mass orientation (w, x, y, z) in simulation world frame. root_com_lin_vel_wroot_com_lin_vel_w Root center of mass linear velocity in simulation world frame. root_com_ang_vel_wroot_com_ang_vel_w Root center of mass angular velocity in simulation world frame. body_link_pos_wbody_link_pos_w Positions of all bodies in simulation world frame. body_link_quat_wbody_link_quat_w Orientation (w, x, y, z) of all bodies in simulation world frame. body_link_lin_vel_wbody_link_lin_vel_w Linear velocity of all bodies in simulation world frame. body_link_ang_vel_wbody_link_ang_vel_w Angular velocity of all bodies in simulation world frame. body_com_pos_wbody_com_pos_w Positions of all bodies in simulation world frame. body_com_quat_wbody_com_quat_w Orientation (w, x, y, z) of the principle axis of inertia of all bodies in simulation world frame. body_com_lin_vel_wbody_com_lin_vel_w Linear velocity of all bodies in simulation world frame. body_com_ang_vel_wbody_com_ang_vel_w Angular velocity of all bodies in simulation world frame. body_com_lin_acc_wbody_com_lin_acc_w Linear acceleration of all bodies in simulation world frame. body_com_ang_acc_wbody_com_ang_acc_w Angular acceleration of all bodies in simulation world frame. body_com_pos_bbody_com_pos_b Center of mass position of all of the bodies in their respective link frames. body_com_quat_bbody_com_quat_b Orientation (w, x, y, z) of the principle axis of inertia of all of the bodies in their respective link frames. root_pose_wroot_pose_w Same as root_link_pose_wroot_link_pose_w. root_pos_wroot_pos_w Same as root_link_pos_wroot_link_pos_w. root_quat_wroot_quat_w Same as root_link_quat_wroot_link_quat_w. root_vel_wroot_vel_w Same as root_com_vel_wroot_com_vel_w. root_lin_vel_wroot_lin_vel_w Same as root_com_lin_vel_wroot_com_lin_vel_w. root_ang_vel_wroot_ang_vel_w Same as root_com_ang_vel_wroot_com_ang_vel_w. root_lin_vel_broot_lin_vel_b Same as root_com_lin_vel_broot_com_lin_vel_b. root_ang_vel_broot_ang_vel_b Same as root_com_ang_vel_broot_com_ang_vel_b. body_pose_wbody_pose_w Same as body_link_pose_wbody_link_pose_w. body_pos_wbody_pos_w Same as body_link_pos_wbody_link_pos_w. body_quat_wbody_quat_w Same as body_link_quat_wbody_link_quat_w. body_vel_wbody_vel_w Same as body_com_vel_wbody_com_vel_w. body_lin_vel_wbody_lin_vel_w Same as body_com_lin_vel_wbody_com_lin_vel_w. body_ang_vel_wbody_ang_vel_w Same as body_com_ang_vel_wbody_com_ang_vel_w. body_acc_wbody_acc_w Same as body_com_acc_wbody_com_acc_w. body_lin_acc_wbody_lin_acc_w Same as body_com_lin_acc_wbody_com_lin_acc_w. body_ang_acc_wbody_ang_acc_w Same as body_com_ang_acc_wbody_com_ang_acc_w. com_pos_bcom_pos_b Same as body_com_pos_bbody_com_pos_b. com_quat_bcom_quat_b Same as body_com_quat_bbody_com_quat_b. joint_limitsjoint_limits Deprecated property. default_joint_limitsdefault_joint_limits Deprecated property. joint_velocity_limitsjoint_velocity_limits Deprecated property. joint_frictionjoint_friction Deprecated property. default_joint_frictiondefault_joint_friction Deprecated property. fixed_tendon_limitfixed_tendon_limit Deprecated property. default_fixed_tendon_limitdefault_fixed_tendon_limit Deprecated property.


```python
body_namesbody_namesbody_names::: listlist[[[strstr]]] === NoneNone
```

Body names in the order parsed by the simulation view.


```python
joint_namesjoint_namesjoint_names::: listlist[[[strstr]]] === NoneNone
```

Joint names in the order parsed by the simulation view.


```python
fixed_tendon_namesfixed_tendon_namesfixed_tendon_names::: listlist[[[strstr]]] === NoneNone
```

Fixed tendon names in the order parsed by the simulation view.


```python
spatial_tendon_namesspatial_tendon_namesspatial_tendon_names::: listlist[[[strstr]]] === NoneNone
```

Spatial tendon names in the order parsed by the simulation view.


```python
default_root_statedefault_root_statedefault_root_state::: torch.Tensortorch.Tensor === NoneNone
```

Default root state [pos, quat, lin_vel, ang_vel] in the local environment frame. Shape is (num_instances, 13).


The position and quaternion are of the articulation root’s actor frame. Meanwhile, the linear and angular velocities are of its center of mass frame.


This quantity is configured through the isaaclab.assets.ArticulationCfg.init_stateisaaclab.assets.ArticulationCfg.init_state parameter.


```python
default_joint_posdefault_joint_posdefault_joint_pos::: torch.Tensortorch.Tensor === NoneNone
```

Default joint positions of all joints. Shape is (num_instances, num_joints).


This quantity is configured through the isaaclab.assets.ArticulationCfg.init_stateisaaclab.assets.ArticulationCfg.init_state parameter.


```python
default_joint_veldefault_joint_veldefault_joint_vel::: torch.Tensortorch.Tensor === NoneNone
```

Default joint velocities of all joints. Shape is (num_instances, num_joints).


This quantity is configured through the isaaclab.assets.ArticulationCfg.init_stateisaaclab.assets.ArticulationCfg.init_state parameter.


```python
default_massdefault_massdefault_mass::: torch.Tensortorch.Tensor === NoneNone
```

Default mass for all the bodies in the articulation. Shape is (num_instances, num_bodies).


This quantity is parsed from the USD schema at the time of initialization.


```python
default_inertiadefault_inertiadefault_inertia::: torch.Tensortorch.Tensor === NoneNone
```

Default inertia for all the bodies in the articulation. Shape is (num_instances, num_bodies, 9).


The inertia tensor should be given with respect to the center of mass, expressed in the articulation links’ actor frame. The values are stored in the order \([I_{xx}, I_{yx}, I_{zx}, I_{xy}, I_{yy}, I_{zy}, I_{xz}, I_{yz}, I_{zz}]\). However, due to the symmetry of inertia tensors, row- and column-major orders are equivalent.


This quantity is parsed from the USD schema at the time of initialization.


```python
default_joint_stiffnessdefault_joint_stiffnessdefault_joint_stiffness::: torch.Tensortorch.Tensor === NoneNone
```

Default joint stiffness of all joints. Shape is (num_instances, num_joints).


This quantity is configured through the actuator model’s isaaclab.actuators.ActuatorBaseCfg.stiffnessisaaclab.actuators.ActuatorBaseCfg.stiffness parameter. If the parameter’s value is None, the value parsed from the USD schema, at the time of initialization, is used.


> **Attention** The default stiffness is the value configured by the user or the value parsed from the USD schema. It should not be confused with joint_stiffnessjoint_stiffness, which is the value set into the simulation.


```python
default_joint_dampingdefault_joint_dampingdefault_joint_damping::: torch.Tensortorch.Tensor === NoneNone
```

Default joint damping of all joints. Shape is (num_instances, num_joints).


This quantity is configured through the actuator model’s isaaclab.actuators.ActuatorBaseCfg.dampingisaaclab.actuators.ActuatorBaseCfg.damping parameter. If the parameter’s value is None, the value parsed from the USD schema, at the time of initialization, is used.


> **Attention** The default stiffness is the value configured by the user or the value parsed from the USD schema. It should not be confused with joint_dampingjoint_damping, which is the value set into the simulation.


```python
default_joint_armaturedefault_joint_armaturedefault_joint_armature::: torch.Tensortorch.Tensor === NoneNone
```

Default joint armature of all joints. Shape is (num_instances, num_joints).


This quantity is configured through the actuator model’s isaaclab.actuators.ActuatorBaseCfg.armatureisaaclab.actuators.ActuatorBaseCfg.armature parameter. If the parameter’s value is None, the value parsed from the USD schema, at the time of initialization, is used.


```python
default_joint_friction_coeffdefault_joint_friction_coeffdefault_joint_friction_coeff::: torch.Tensortorch.Tensor === NoneNone
```

Default joint static friction coefficient of all joints. Shape is (num_instances, num_joints).


This quantity is configured through the actuator model’s isaaclab.actuators.ActuatorBaseCfg.frictionisaaclab.actuators.ActuatorBaseCfg.friction parameter. If the parameter’s value is None, the value parsed from the USD schema, at the time of initialization, is used.


> **Note** In Isaac Sim 4.5, this parameter is modeled as a coefficient. In Isaac Sim 5.0 and later, it is modeled as an effort (torque or force).


```python
default_joint_dynamic_friction_coeffdefault_joint_dynamic_friction_coeffdefault_joint_dynamic_friction_coeff::: torch.Tensortorch.Tensor === NoneNone
```

Default joint dynamic friction coefficient of all joints. Shape is (num_instances, num_joints).


This quantity is configured through the actuator model’s isaaclab.actuators.ActuatorBaseCfg.dynamic_frictionisaaclab.actuators.ActuatorBaseCfg.dynamic_friction parameter. If the parameter’s value is None, the value parsed from the USD schema, at the time of initialization, is used.


> **Note** In Isaac Sim 4.5, this parameter is modeled as a coefficient. In Isaac Sim 5.0 and later, it is modeled as an effort (torque or force).


```python
default_joint_viscous_friction_coeffdefault_joint_viscous_friction_coeffdefault_joint_viscous_friction_coeff::: torch.Tensortorch.Tensor === NoneNone
```

Default joint viscous friction coefficient of all joints. Shape is (num_instances, num_joints).


This quantity is configured through the actuator model’s isaaclab.actuators.ActuatorBaseCfg.viscous_frictionisaaclab.actuators.ActuatorBaseCfg.viscous_friction parameter. If the parameter’s value is None, the value parsed from the USD schema, at the time of initialization, is used.


```python
default_joint_pos_limitsdefault_joint_pos_limitsdefault_joint_pos_limits::: torch.Tensortorch.Tensor === NoneNone
```

Default joint position limits of all joints. Shape is (num_instances, num_joints, 2).


The limits are in the order \([lower, upper]\). They are parsed from the USD schema at the time of initialization.


```python
default_fixed_tendon_stiffnessdefault_fixed_tendon_stiffnessdefault_fixed_tendon_stiffness::: torch.Tensortorch.Tensor === NoneNone
```

Default tendon stiffness of all fixed tendons. Shape is (num_instances, num_fixed_tendons).


This quantity is parsed from the USD schema at the time of initialization.


```python
default_fixed_tendon_dampingdefault_fixed_tendon_dampingdefault_fixed_tendon_damping::: torch.Tensortorch.Tensor === NoneNone
```

Default tendon damping of all fixed tendons. Shape is (num_instances, num_fixed_tendons).


This quantity is parsed from the USD schema at the time of initialization.


```python
default_fixed_tendon_limit_stiffnessdefault_fixed_tendon_limit_stiffnessdefault_fixed_tendon_limit_stiffness::: torch.Tensortorch.Tensor === NoneNone
```

Default tendon limit stiffness of all fixed tendons. Shape is (num_instances, num_fixed_tendons).


This quantity is parsed from the USD schema at the time of initialization.


```python
default_fixed_tendon_rest_lengthdefault_fixed_tendon_rest_lengthdefault_fixed_tendon_rest_length::: torch.Tensortorch.Tensor === NoneNone
```

Default tendon rest length of all fixed tendons. Shape is (num_instances, num_fixed_tendons).


This quantity is parsed from the USD schema at the time of initialization.


```python
default_fixed_tendon_offsetdefault_fixed_tendon_offsetdefault_fixed_tendon_offset::: torch.Tensortorch.Tensor === NoneNone
```

Default tendon offset of all fixed tendons. Shape is (num_instances, num_fixed_tendons).


This quantity is parsed from the USD schema at the time of initialization.


```python
default_fixed_tendon_pos_limitsdefault_fixed_tendon_pos_limitsdefault_fixed_tendon_pos_limits::: torch.Tensortorch.Tensor === NoneNone
```

Default tendon position limits of all fixed tendons. Shape is (num_instances, num_fixed_tendons, 2).


The position limits are in the order \([lower, upper]\). They are parsed from the USD schema at the time of initialization.


```python
default_spatial_tendon_stiffnessdefault_spatial_tendon_stiffnessdefault_spatial_tendon_stiffness::: torch.Tensortorch.Tensor === NoneNone
```

Default tendon stiffness of all spatial tendons. Shape is (num_instances, num_spatial_tendons).


This quantity is parsed from the USD schema at the time of initialization.


```python
default_spatial_tendon_dampingdefault_spatial_tendon_dampingdefault_spatial_tendon_damping::: torch.Tensortorch.Tensor === NoneNone
```

Default tendon damping of all spatial tendons. Shape is (num_instances, num_spatial_tendons).


This quantity is parsed from the USD schema at the time of initialization.


```python
default_spatial_tendon_limit_stiffnessdefault_spatial_tendon_limit_stiffnessdefault_spatial_tendon_limit_stiffness::: torch.Tensortorch.Tensor === NoneNone
```

Default tendon limit stiffness of all spatial tendons. Shape is (num_instances, num_spatial_tendons).


This quantity is parsed from the USD schema at the time of initialization.


```python
default_spatial_tendon_offsetdefault_spatial_tendon_offsetdefault_spatial_tendon_offset::: torch.Tensortorch.Tensor === NoneNone
```

Default tendon offset of all spatial tendons. Shape is (num_instances, num_spatial_tendons).


This quantity is parsed from the USD schema at the time of initialization.


```python
joint_pos_targetjoint_pos_targetjoint_pos_target::: torch.Tensortorch.Tensor === NoneNone
```

Joint position targets commanded by the user. Shape is (num_instances, num_joints).


For an implicit actuator model, the targets are directly set into the simulation. For an explicit actuator model, the targets are used to compute the joint torques (see applied_torqueapplied_torque), which are then set into the simulation.


```python
joint_vel_targetjoint_vel_targetjoint_vel_target::: torch.Tensortorch.Tensor === NoneNone
```

Joint velocity targets commanded by the user. Shape is (num_instances, num_joints).


For an implicit actuator model, the targets are directly set into the simulation. For an explicit actuator model, the targets are used to compute the joint torques (see applied_torqueapplied_torque), which are then set into the simulation.


```python
joint_effort_targetjoint_effort_targetjoint_effort_target::: torch.Tensortorch.Tensor === NoneNone
```

Joint effort targets commanded by the user. Shape is (num_instances, num_joints).


For an implicit actuator model, the targets are directly set into the simulation. For an explicit actuator model, the targets are used to compute the joint torques (see applied_torqueapplied_torque), which are then set into the simulation.


```python
computed_torquecomputed_torquecomputed_torque::: torch.Tensortorch.Tensor === NoneNone
```

Joint torques computed from the actuator model (before clipping). Shape is (num_instances, num_joints).


This quantity is the raw torque output from the actuator mode, before any clipping is applied. It is exposed for users who want to inspect the computations inside the actuator model. For instance, to penalize the learning agent for a difference between the computed and applied torques.


```python
applied_torqueapplied_torqueapplied_torque::: torch.Tensortorch.Tensor === NoneNone
```

Joint torques applied from the actuator model (after clipping). Shape is (num_instances, num_joints).


These torques are set into the simulation, after clipping the computed_torquecomputed_torque based on the actuator model.


```python
joint_stiffnessjoint_stiffnessjoint_stiffness::: torch.Tensortorch.Tensor === NoneNone
```

Joint stiffness provided to the simulation. Shape is (num_instances, num_joints).


In the case of explicit actuators, the value for the corresponding joints is zero.


```python
joint_dampingjoint_dampingjoint_damping::: torch.Tensortorch.Tensor === NoneNone
```

Joint damping provided to the simulation. Shape is (num_instances, num_joints)


In the case of explicit actuators, the value for the corresponding joints is zero.


```python
joint_armaturejoint_armaturejoint_armature::: torch.Tensortorch.Tensor === NoneNone
```

Joint armature provided to the simulation. Shape is (num_instances, num_joints).


```python
joint_friction_coeffjoint_friction_coeffjoint_friction_coeff::: torch.Tensortorch.Tensor === NoneNone
```

Joint static friction coefficient provided to the simulation. Shape is (num_instances, num_joints).


Note: In Isaac Sim 4.5, this parameter is modeled as a coefficient. In Isaac Sim 5.0 and later, it is modeled as an effort (torque or force).


```python
joint_dynamic_friction_coeffjoint_dynamic_friction_coeffjoint_dynamic_friction_coeff::: torch.Tensortorch.Tensor === NoneNone
```

Joint dynamic friction coefficient provided to the simulation. Shape is (num_instances, num_joints).


Note: In Isaac Sim 4.5, this parameter is modeled as a coefficient. In Isaac Sim 5.0 and later, it is modeled as an effort (torque or force).


```python
joint_viscous_friction_coeffjoint_viscous_friction_coeffjoint_viscous_friction_coeff::: torch.Tensortorch.Tensor === NoneNone
```

Joint viscous friction coefficient provided to the simulation. Shape is (num_instances, num_joints).


```python
joint_pos_limitsjoint_pos_limitsjoint_pos_limits::: torch.Tensortorch.Tensor === NoneNone
```

Joint position limits provided to the simulation. Shape is (num_instances, num_joints, 2).


The limits are in the order \([lower, upper]\).


```python
joint_vel_limitsjoint_vel_limitsjoint_vel_limits::: torch.Tensortorch.Tensor === NoneNone
```

Joint maximum velocity provided to the simulation. Shape is (num_instances, num_joints).


```python
joint_effort_limitsjoint_effort_limitsjoint_effort_limits::: torch.Tensortorch.Tensor === NoneNone
```

Joint maximum effort provided to the simulation. Shape is (num_instances, num_joints).


```python
soft_joint_pos_limitssoft_joint_pos_limitssoft_joint_pos_limits::: torch.Tensortorch.Tensor === NoneNone
```

Soft joint positions limits for all joints. Shape is (num_instances, num_joints, 2).


The limits are in the order \([lower, upper]\).The soft joint position limits are computed as a sub-region of the joint_pos_limitsjoint_pos_limits based on the soft_joint_pos_limit_factorsoft_joint_pos_limit_factor parameter.


Consider the joint position limits \([lower, upper]\) and the soft joint position limits \([soft_lower, soft_upper]\). The soft joint position limits are computed as:


$$
\[soft\_lower = (lower + upper) / 2 - factor * (upper - lower) / 2
soft\_upper = (lower + upper) / 2 + factor * (upper - lower) / 2\]
$$

The soft joint position limits help specify a safety region around the joint limits. It isn’t used by the simulation, but is useful for learning agents to prevent the joint positions from violating the limits.


```python
soft_joint_vel_limitssoft_joint_vel_limitssoft_joint_vel_limits::: torch.Tensortorch.Tensor === NoneNone
```

Soft joint velocity limits for all joints. Shape is (num_instances, num_joints).


These are obtained from the actuator model. It may differ from joint_vel_limitsjoint_vel_limits if the actuator model has a variable velocity limit model. For instance, in a variable gear ratio actuator model.


```python
gear_ratiogear_ratiogear_ratio::: torch.Tensortorch.Tensor === NoneNone
```

Gear ratio for relating motor torques to applied Joint torques. Shape is (num_instances, num_joints).


```python
fixed_tendon_stiffnessfixed_tendon_stiffnessfixed_tendon_stiffness::: torch.Tensortorch.Tensor === NoneNone
```

Fixed tendon stiffness provided to the simulation. Shape is (num_instances, num_fixed_tendons).


```python
fixed_tendon_dampingfixed_tendon_dampingfixed_tendon_damping::: torch.Tensortorch.Tensor === NoneNone
```

Fixed tendon damping provided to the simulation. Shape is (num_instances, num_fixed_tendons).


```python
fixed_tendon_limit_stiffnessfixed_tendon_limit_stiffnessfixed_tendon_limit_stiffness::: torch.Tensortorch.Tensor === NoneNone
```

Fixed tendon limit stiffness provided to the simulation. Shape is (num_instances, num_fixed_tendons).


```python
fixed_tendon_rest_lengthfixed_tendon_rest_lengthfixed_tendon_rest_length::: torch.Tensortorch.Tensor === NoneNone
```

Fixed tendon rest length provided to the simulation. Shape is (num_instances, num_fixed_tendons).


```python
fixed_tendon_offsetfixed_tendon_offsetfixed_tendon_offset::: torch.Tensortorch.Tensor === NoneNone
```

Fixed tendon offset provided to the simulation. Shape is (num_instances, num_fixed_tendons).


```python
fixed_tendon_pos_limitsfixed_tendon_pos_limitsfixed_tendon_pos_limits::: torch.Tensortorch.Tensor === NoneNone
```

Fixed tendon position limits provided to the simulation. Shape is (num_instances, num_fixed_tendons, 2).


```python
spatial_tendon_stiffnessspatial_tendon_stiffnessspatial_tendon_stiffness::: torch.Tensortorch.Tensor === NoneNone
```

Spatial tendon stiffness provided to the simulation. Shape is (num_instances, num_spatial_tendons).


```python
spatial_tendon_dampingspatial_tendon_dampingspatial_tendon_damping::: torch.Tensortorch.Tensor === NoneNone
```

Spatial tendon damping provided to the simulation. Shape is (num_instances, num_spatial_tendons).


```python
spatial_tendon_limit_stiffnessspatial_tendon_limit_stiffnessspatial_tendon_limit_stiffness::: torch.Tensortorch.Tensor === NoneNone
```

Spatial tendon limit stiffness provided to the simulation. Shape is (num_instances, num_spatial_tendons).


```python
spatial_tendon_offsetspatial_tendon_offsetspatial_tendon_offset::: torch.Tensortorch.Tensor === NoneNone
```

Spatial tendon offset provided to the simulation. Shape is (num_instances, num_spatial_tendons).


```python
propertypropertyproperty root_link_pose_wroot_link_pose_wroot_link_pose_w::: torch.Tensortorch.Tensor
```

Root link pose [pos, quat] in simulation world frame. Shape is (num_instances, 7).


This quantity is the pose of the articulation root’s actor frame relative to the world. The orientation is provided in (w, x, y, z) format.


```python
propertypropertyproperty root_link_vel_wroot_link_vel_wroot_link_vel_w::: torch.Tensortorch.Tensor
```

Root link velocity [lin_vel, ang_vel] in simulation world frame. Shape is (num_instances, 6).


This quantity contains the linear and angular velocities of the articulation root’s actor frame relative to the world.


```python
propertypropertyproperty root_com_pose_wroot_com_pose_wroot_com_pose_w::: torch.Tensortorch.Tensor
```

Root center of mass pose [pos, quat] in simulation world frame. Shape is (num_instances, 7).


This quantity is the pose of the articulation root’s center of mass frame relative to the world. The orientation is provided in (w, x, y, z) format.


```python
propertypropertyproperty root_com_vel_wroot_com_vel_wroot_com_vel_w::: torch.Tensortorch.Tensor
```

Root center of mass velocity [lin_vel, ang_vel] in simulation world frame. Shape is (num_instances, 6).


This quantity contains the linear and angular velocities of the articulation root’s center of mass frame relative to the world.


```python
propertypropertyproperty root_state_wroot_state_wroot_state_w
```

Root state [pos, quat, lin_vel, ang_vel] in simulation world frame. Shape is (num_instances, 13).


The position and quaternion are of the articulation root’s actor frame relative to the world. Meanwhile, the linear and angular velocities are of the articulation root’s center of mass frame.


```python
propertypropertyproperty root_link_state_wroot_link_state_wroot_link_state_w
```

Root state [pos, quat, lin_vel, ang_vel] in simulation world frame. Shape is (num_instances, 13).


The position, quaternion, and linear/angular velocity are of the articulation root’s actor frame relative to the world.


```python
propertypropertyproperty root_com_state_wroot_com_state_wroot_com_state_w
```

Root center of mass state [pos, quat, lin_vel, ang_vel] in simulation world frame. Shape is (num_instances, 13).


The position, quaternion, and linear/angular velocity are of the articulation root link’s center of mass frame relative to the world. Center of mass frame is assumed to be the same orientation as the link rather than the orientation of the principle inertia.


```python
propertypropertyproperty body_link_pose_wbody_link_pose_wbody_link_pose_w::: torch.Tensortorch.Tensor
```

Body link pose [pos, quat] in simulation world frame. Shape is (num_instances, num_bodies, 7).


This quantity is the pose of the articulation links’ actor frame relative to the world. The orientation is provided in (w, x, y, z) format.


```python
propertypropertyproperty body_link_vel_wbody_link_vel_wbody_link_vel_w::: torch.Tensortorch.Tensor
```

Body link velocity [lin_vel, ang_vel] in simulation world frame. Shape is (num_instances, num_bodies, 6).


This quantity contains the linear and angular velocities of the articulation links’ actor frame relative to the world.


```python
propertypropertyproperty body_com_pose_wbody_com_pose_wbody_com_pose_w::: torch.Tensortorch.Tensor
```

Body center of mass pose [pos, quat] in simulation world frame. Shape is (num_instances, num_bodies, 7).


This quantity is the pose of the center of mass frame of the articulation links relative to the world. The orientation is provided in (w, x, y, z) format.


```python
propertypropertyproperty body_com_vel_wbody_com_vel_wbody_com_vel_w::: torch.Tensortorch.Tensor
```

Body center of mass velocity [lin_vel, ang_vel] in simulation world frame. Shape is (num_instances, num_bodies, 6).


This quantity contains the linear and angular velocities of the articulation links’ center of mass frame relative to the world.


```python
propertypropertyproperty body_state_wbody_state_wbody_state_w
```

State of all bodies [pos, quat, lin_vel, ang_vel] in simulation world frame. Shape is (num_instances, num_bodies, 13).


The position and quaternion are of all the articulation links’ actor frame. Meanwhile, the linear and angular velocities are of the articulation links’s center of mass frame.


```python
propertypropertyproperty body_link_state_wbody_link_state_wbody_link_state_w
```

State of all bodies’ link frame`[pos, quat, lin_vel, ang_vel]` in simulation world frame. Shape is (num_instances, num_bodies, 13).


The position, quaternion, and linear/angular velocity are of the body’s link frame relative to the world.


```python
propertypropertyproperty body_com_state_wbody_com_state_wbody_com_state_w
```

State of all bodies center of mass [pos, quat, lin_vel, ang_vel] in simulation world frame. Shape is (num_instances, num_bodies, 13).


The position, quaternion, and linear/angular velocity are of the body’s center of mass frame relative to the world. Center of mass frame is assumed to be the same orientation as the link rather than the orientation of the principle inertia.


```python
propertypropertyproperty body_com_acc_wbody_com_acc_wbody_com_acc_w
```

Acceleration of all bodies center of mass [lin_acc, ang_acc]. Shape is (num_instances, num_bodies, 6).


All values are relative to the world.


```python
propertypropertyproperty body_com_pose_bbody_com_pose_bbody_com_pose_b::: torch.Tensortorch.Tensor
```

Center of mass pose [pos, quat] of all bodies in their respective body’s link frames. Shape is (num_instances, 1, 7).


This quantity is the pose of the center of mass frame of the rigid body relative to the body’s link frame. The orientation is provided in (w, x, y, z) format.


```python
propertypropertyproperty body_incoming_joint_wrench_bbody_incoming_joint_wrench_bbody_incoming_joint_wrench_b::: torch.Tensortorch.Tensor
```

Joint reaction wrench applied from body parent to child body in parent body frame.


Shape is (num_instances, num_bodies, 6). All body reaction wrenches are provided including the root body to the world of an articulation.


For more information on joint wrenches, please check the`PhysX documentation`_ and the underlying PhysX Tensor APIPhysX Tensor API.


```python
propertypropertyproperty joint_posjoint_posjoint_pos
```

Joint positions of all joints. Shape is (num_instances, num_joints).


```python
propertypropertyproperty joint_veljoint_veljoint_vel
```

Joint velocities of all joints. Shape is (num_instances, num_joints).


```python
propertypropertyproperty joint_accjoint_accjoint_acc
```

Joint acceleration of all joints. Shape is (num_instances, num_joints).


```python
propertypropertyproperty projected_gravity_bprojected_gravity_bprojected_gravity_b
```

Projection of the gravity direction on base frame. Shape is (num_instances, 3).


```python
propertypropertyproperty heading_wheading_wheading_w
```

Yaw heading of the base frame (in radians). Shape is (num_instances,).


> **Note** This quantity is computed by assuming that the forward-direction of the base frame is along x-direction, i.e. \((1, 0, 0)\).


```python
propertypropertyproperty root_link_lin_vel_broot_link_lin_vel_broot_link_lin_vel_b::: torch.Tensortorch.Tensor
```

Root link linear velocity in base frame. Shape is (num_instances, 3).


This quantity is the linear velocity of the articulation root’s actor frame with respect to the its actor frame.


```python
propertypropertyproperty root_link_ang_vel_broot_link_ang_vel_broot_link_ang_vel_b::: torch.Tensortorch.Tensor
```

Root link angular velocity in base world frame. Shape is (num_instances, 3).


This quantity is the angular velocity of the articulation root’s actor frame with respect to the its actor frame.


```python
propertypropertyproperty root_com_lin_vel_broot_com_lin_vel_broot_com_lin_vel_b::: torch.Tensortorch.Tensor
```

Root center of mass linear velocity in base frame. Shape is (num_instances, 3).


This quantity is the linear velocity of the articulation root’s center of mass frame with respect to the its actor frame.


```python
propertypropertyproperty root_com_ang_vel_broot_com_ang_vel_broot_com_ang_vel_b::: torch.Tensortorch.Tensor
```

Root center of mass angular velocity in base world frame. Shape is (num_instances, 3).


This quantity is the angular velocity of the articulation root’s center of mass frame with respect to the its actor frame.


```python
propertypropertyproperty root_link_pos_wroot_link_pos_wroot_link_pos_w::: torch.Tensortorch.Tensor
```

Root link position in simulation world frame. Shape is (num_instances, 3).


This quantity is the position of the actor frame of the root rigid body relative to the world.


```python
propertypropertyproperty root_link_quat_wroot_link_quat_wroot_link_quat_w::: torch.Tensortorch.Tensor
```

Root link orientation (w, x, y, z) in simulation world frame. Shape is (num_instances, 4).


This quantity is the orientation of the actor frame of the root rigid body.


```python
propertypropertyproperty root_link_lin_vel_wroot_link_lin_vel_wroot_link_lin_vel_w::: torch.Tensortorch.Tensor
```

Root linear velocity in simulation world frame. Shape is (num_instances, 3).


This quantity is the linear velocity of the root rigid body’s actor frame relative to the world.


```python
propertypropertyproperty root_link_ang_vel_wroot_link_ang_vel_wroot_link_ang_vel_w::: torch.Tensortorch.Tensor
```

Root link angular velocity in simulation world frame. Shape is (num_instances, 3).


This quantity is the angular velocity of the actor frame of the root rigid body relative to the world.


```python
propertypropertyproperty root_com_pos_wroot_com_pos_wroot_com_pos_w::: torch.Tensortorch.Tensor
```

Root center of mass position in simulation world frame. Shape is (num_instances, 3).


This quantity is the position of the actor frame of the root rigid body relative to the world.


```python
propertypropertyproperty root_com_quat_wroot_com_quat_wroot_com_quat_w::: torch.Tensortorch.Tensor
```

Root center of mass orientation (w, x, y, z) in simulation world frame. Shape is (num_instances, 4).


This quantity is the orientation of the actor frame of the root rigid body relative to the world.


```python
propertypropertyproperty root_com_lin_vel_wroot_com_lin_vel_wroot_com_lin_vel_w::: torch.Tensortorch.Tensor
```

Root center of mass linear velocity in simulation world frame. Shape is (num_instances, 3).


This quantity is the linear velocity of the root rigid body’s center of mass frame relative to the world.


```python
propertypropertyproperty root_com_ang_vel_wroot_com_ang_vel_wroot_com_ang_vel_w::: torch.Tensortorch.Tensor
```

Root center of mass angular velocity in simulation world frame. Shape is (num_instances, 3).


This quantity is the angular velocity of the root rigid body’s center of mass frame relative to the world.


```python
propertypropertyproperty body_link_pos_wbody_link_pos_wbody_link_pos_w::: torch.Tensortorch.Tensor
```

Positions of all bodies in simulation world frame. Shape is (num_instances, num_bodies, 3).


This quantity is the position of the articulation bodies’ actor frame relative to the world.


```python
propertypropertyproperty body_link_quat_wbody_link_quat_wbody_link_quat_w::: torch.Tensortorch.Tensor
```

Orientation (w, x, y, z) of all bodies in simulation world frame. Shape is (num_instances, num_bodies, 4).


This quantity is the orientation of the articulation bodies’ actor frame relative to the world.


```python
propertypropertyproperty body_link_lin_vel_wbody_link_lin_vel_wbody_link_lin_vel_w::: torch.Tensortorch.Tensor
```

Linear velocity of all bodies in simulation world frame. Shape is (num_instances, num_bodies, 3).


This quantity is the linear velocity of the articulation bodies’ center of mass frame relative to the world.


```python
propertypropertyproperty body_link_ang_vel_wbody_link_ang_vel_wbody_link_ang_vel_w::: torch.Tensortorch.Tensor
```

Angular velocity of all bodies in simulation world frame. Shape is (num_instances, num_bodies, 3).


This quantity is the angular velocity of the articulation bodies’ center of mass frame relative to the world.


```python
propertypropertyproperty body_com_pos_wbody_com_pos_wbody_com_pos_w::: torch.Tensortorch.Tensor
```

Positions of all bodies in simulation world frame. Shape is (num_instances, num_bodies, 3).


This quantity is the position of the articulation bodies’ actor frame.


```python
propertypropertyproperty body_com_quat_wbody_com_quat_wbody_com_quat_w::: torch.Tensortorch.Tensor
```

Orientation (w, x, y, z) of the principle axis of inertia of all bodies in simulation world frame. Shape is (num_instances, num_bodies, 4).


This quantity is the orientation of the articulation bodies’ actor frame.


```python
propertypropertyproperty body_com_lin_vel_wbody_com_lin_vel_wbody_com_lin_vel_w::: torch.Tensortorch.Tensor
```

Linear velocity of all bodies in simulation world frame. Shape is (num_instances, num_bodies, 3).


This quantity is the linear velocity of the articulation bodies’ center of mass frame.


```python
propertypropertyproperty body_com_ang_vel_wbody_com_ang_vel_wbody_com_ang_vel_w::: torch.Tensortorch.Tensor
```

Angular velocity of all bodies in simulation world frame. Shape is (num_instances, num_bodies, 3).


This quantity is the angular velocity of the articulation bodies’ center of mass frame.


```python
propertypropertyproperty body_com_lin_acc_wbody_com_lin_acc_wbody_com_lin_acc_w::: torch.Tensortorch.Tensor
```

Linear acceleration of all bodies in simulation world frame. Shape is (num_instances, num_bodies, 3).


This quantity is the linear acceleration of the articulation bodies’ center of mass frame.


```python
propertypropertyproperty body_com_ang_acc_wbody_com_ang_acc_wbody_com_ang_acc_w::: torch.Tensortorch.Tensor
```

Angular acceleration of all bodies in simulation world frame. Shape is (num_instances, num_bodies, 3).


This quantity is the angular acceleration of the articulation bodies’ center of mass frame.


```python
propertypropertyproperty body_com_pos_bbody_com_pos_bbody_com_pos_b::: torch.Tensortorch.Tensor
```

Center of mass position of all of the bodies in their respective link frames. Shape is (num_instances, num_bodies, 3).


This quantity is the center of mass location relative to its body’slink frame.


```python
propertypropertyproperty body_com_quat_bbody_com_quat_bbody_com_quat_b::: torch.Tensortorch.Tensor
```

Orientation (w, x, y, z) of the principle axis of inertia of all of the bodies in their respective link frames. Shape is (num_instances, num_bodies, 4).


This quantity is the orientation of the principles axes of inertia relative to its body’s link frame.


```python
propertypropertyproperty root_pose_wroot_pose_wroot_pose_w::: torch.Tensortorch.Tensor
```

Same as root_link_pose_wroot_link_pose_w.


```python
propertypropertyproperty root_pos_wroot_pos_wroot_pos_w::: torch.Tensortorch.Tensor
```

Same as root_link_pos_wroot_link_pos_w.


```python
propertypropertyproperty root_quat_wroot_quat_wroot_quat_w::: torch.Tensortorch.Tensor
```

Same as root_link_quat_wroot_link_quat_w.


```python
propertypropertyproperty root_vel_wroot_vel_wroot_vel_w::: torch.Tensortorch.Tensor
```

Same as root_com_vel_wroot_com_vel_w.


```python
propertypropertyproperty root_lin_vel_wroot_lin_vel_wroot_lin_vel_w::: torch.Tensortorch.Tensor
```

Same as root_com_lin_vel_wroot_com_lin_vel_w.


```python
propertypropertyproperty root_ang_vel_wroot_ang_vel_wroot_ang_vel_w::: torch.Tensortorch.Tensor
```

Same as root_com_ang_vel_wroot_com_ang_vel_w.


```python
propertypropertyproperty root_lin_vel_broot_lin_vel_broot_lin_vel_b::: torch.Tensortorch.Tensor
```

Same as root_com_lin_vel_broot_com_lin_vel_b.


```python
propertypropertyproperty root_ang_vel_broot_ang_vel_broot_ang_vel_b::: torch.Tensortorch.Tensor
```

Same as root_com_ang_vel_broot_com_ang_vel_b.


```python
propertypropertyproperty body_pose_wbody_pose_wbody_pose_w::: torch.Tensortorch.Tensor
```

Same as body_link_pose_wbody_link_pose_w.


```python
propertypropertyproperty body_pos_wbody_pos_wbody_pos_w::: torch.Tensortorch.Tensor
```

Same as body_link_pos_wbody_link_pos_w.


```python
propertypropertyproperty body_quat_wbody_quat_wbody_quat_w::: torch.Tensortorch.Tensor
```

Same as body_link_quat_wbody_link_quat_w.


```python
propertypropertyproperty body_vel_wbody_vel_wbody_vel_w::: torch.Tensortorch.Tensor
```

Same as body_com_vel_wbody_com_vel_w.


```python
propertypropertyproperty body_lin_vel_wbody_lin_vel_wbody_lin_vel_w::: torch.Tensortorch.Tensor
```

Same as body_com_lin_vel_wbody_com_lin_vel_w.


```python
propertypropertyproperty body_ang_vel_wbody_ang_vel_wbody_ang_vel_w::: torch.Tensortorch.Tensor
```

Same as body_com_ang_vel_wbody_com_ang_vel_w.


```python
propertypropertyproperty body_acc_wbody_acc_wbody_acc_w::: torch.Tensortorch.Tensor
```

Same as body_com_acc_wbody_com_acc_w.


```python
propertypropertyproperty body_lin_acc_wbody_lin_acc_wbody_lin_acc_w::: torch.Tensortorch.Tensor
```

Same as body_com_lin_acc_wbody_com_lin_acc_w.


```python
propertypropertyproperty body_ang_acc_wbody_ang_acc_wbody_ang_acc_w::: torch.Tensortorch.Tensor
```

Same as body_com_ang_acc_wbody_com_ang_acc_w.


```python
propertypropertyproperty com_pos_bcom_pos_bcom_pos_b::: torch.Tensortorch.Tensor
```

Same as body_com_pos_bbody_com_pos_b.


```python
propertypropertyproperty com_quat_bcom_quat_bcom_quat_b::: torch.Tensortorch.Tensor
```

Same as body_com_quat_bbody_com_quat_b.


```python
propertypropertyproperty joint_limitsjoint_limitsjoint_limits::: torch.Tensortorch.Tensor
```

Deprecated property. Please use joint_pos_limitsjoint_pos_limits instead.


```python
propertypropertyproperty default_joint_limitsdefault_joint_limitsdefault_joint_limits::: torch.Tensortorch.Tensor
```

Deprecated property. Please use default_joint_pos_limitsdefault_joint_pos_limits instead.


```python
propertypropertyproperty joint_velocity_limitsjoint_velocity_limitsjoint_velocity_limits::: torch.Tensortorch.Tensor
```

Deprecated property. Please use joint_vel_limitsjoint_vel_limits instead.


```python
propertypropertyproperty joint_frictionjoint_frictionjoint_friction::: torch.Tensortorch.Tensor
```

Deprecated property. Please use joint_friction_coeffjoint_friction_coeff instead.


```python
propertypropertyproperty default_joint_frictiondefault_joint_frictiondefault_joint_friction::: torch.Tensortorch.Tensor
```

Deprecated property. Please use default_joint_friction_coeffdefault_joint_friction_coeff instead.


```python
propertypropertyproperty fixed_tendon_limitfixed_tendon_limitfixed_tendon_limit::: torch.Tensortorch.Tensor
```

Deprecated property. Please use fixed_tendon_pos_limitsfixed_tendon_pos_limits instead.


```python
propertypropertyproperty default_fixed_tendon_limitdefault_fixed_tendon_limitdefault_fixed_tendon_limit::: torch.Tensortorch.Tensor
```

Deprecated property. Please use default_fixed_tendon_pos_limitsdefault_fixed_tendon_pos_limits instead.


```python
classclassclass isaaclab.assets.isaaclab.assets.isaaclab.assets.ArticulationCfgArticulationCfgArticulationCfg[source][source][source]
```

Bases: AssetBaseCfgAssetBaseCfg


Configuration parameters for an articulation.


Classes:


InitialStateCfgInitialStateCfg Initial state of the articulation.


Attributes:


prim_pathprim_path Prim path (or expression) to the asset. spawnspawn Spawn configuration for the asset. collision_groupcollision_group Collision group of the asset. debug_visdebug_vis Whether to enable debug visualization for the asset. articulation_root_prim_patharticulation_root_prim_path Path to the articulation root prim under the prim_pathprim_path. init_stateinit_state Initial state of the articulated object. soft_joint_pos_limit_factorsoft_joint_pos_limit_factor Fraction specifying the range of joint position limits (parsed from the asset) to use. actuatorsactuators Actuators for the robot with corresponding joint names. actuator_value_resolution_debug_printactuator_value_resolution_debug_print Print the resolution of actuator final value when input cfg is different from USD value, Defaults to False


```python
classclassclass InitialStateCfgInitialStateCfgInitialStateCfg[source][source][source]
```

Bases: InitialStateCfgInitialStateCfg


Initial state of the articulation.


Attributes:


lin_vellin_vel Linear velocity of the root in simulation world frame. ang_velang_vel Angular velocity of the root in simulation world frame. joint_posjoint_pos Joint positions of the joints. joint_veljoint_vel Joint velocities of the joints. pospos Position of the root in simulation world frame. rotrot Quaternion rotation (w, x, y, z) of the root in simulation world frame.


```python
lin_vellin_vellin_vel::: tupletuple[[[floatfloat,,, floatfloat,,, floatfloat]]]
```

Linear velocity of the root in simulation world frame. Defaults to (0.0, 0.0, 0.0).


```python
ang_velang_velang_vel::: tupletuple[[[floatfloat,,, floatfloat,,, floatfloat]]]
```

Angular velocity of the root in simulation world frame. Defaults to (0.0, 0.0, 0.0).


```python
joint_posjoint_posjoint_pos::: dictdict[[[strstr,,, floatfloat]]]
```

Joint positions of the joints. Defaults to 0.0 for all joints.


```python
joint_veljoint_veljoint_vel::: dictdict[[[strstr,,, floatfloat]]]
```

Joint velocities of the joints. Defaults to 0.0 for all joints.


```python
pospospos::: tupletuple[[[floatfloat,,, floatfloat,,, floatfloat]]]
```

Position of the root in simulation world frame. Defaults to (0.0, 0.0, 0.0).


```python
rotrotrot::: tupletuple[[[floatfloat,,, floatfloat,,, floatfloat,,, floatfloat]]]
```

Quaternion rotation (w, x, y, z) of the root in simulation world frame. Defaults to (1.0, 0.0, 0.0, 0.0).


```python
prim_pathprim_pathprim_path::: strstr
```

Prim path (or expression) to the asset.


> **Note** The expression can contain the environment namespace regex {ENV_REGEX_NS} which will be replaced with the environment namespace. Example: {ENV_REGEX_NS}/Robot will be replaced with /World/envs/env_.*/Robot.


```python
spawnspawnspawn::: SpawnerCfgSpawnerCfg ||| NoneNone
```

Spawn configuration for the asset. Defaults to None.


If None, then no prims are spawned by the asset class. Instead, it is assumed that the asset is already present in the scene.


```python
collision_groupcollision_groupcollision_group::: LiteralLiteral[[[000,,, ---111]]]
```

Collision group of the asset. Defaults to 0.


- `-1`: global collision group (collides with all assets in the scene).

- `0`: local collision group (collides with other assets in the same environment).


```python
debug_visdebug_visdebug_vis::: boolbool
```

Whether to enable debug visualization for the asset. Defaults to False.


```python
articulation_root_prim_patharticulation_root_prim_patharticulation_root_prim_path::: strstr ||| NoneNone
```

Path to the articulation root prim under the prim_pathprim_path. Defaults to None, in which case the class will search for a prim with the USD ArticulationRootAPI on it.


This path should be relative to the prim_pathprim_path of the asset. If the asset is loaded from a USD file, this path should be relative to the root of the USD stage. For instance, if the loaded USD file at prim_pathprim_path contains two articulations, one at /robot1 and another at /robot2, and you want to use robot2, then you should set this to /robot2.


The path must start with a slash (/).


```python
init_stateinit_stateinit_state::: InitialStateCfgInitialStateCfg
```

Initial state of the articulated object. Defaults to identity pose with zero velocity and zero joint state.


```python
soft_joint_pos_limit_factorsoft_joint_pos_limit_factorsoft_joint_pos_limit_factor::: floatfloat
```

Fraction specifying the range of joint position limits (parsed from the asset) to use. Defaults to 1.0.


The soft joint position limits are scaled by this factor to specify a safety region within the simulated joint position limits. This isn’t used by the simulation, but is useful for learning agents to prevent the joint positions from violating the limits, such as for termination conditions.


The soft joint position limits are accessible through the ArticulationData.soft_joint_pos_limitsArticulationData.soft_joint_pos_limits attribute.


```python
actuatorsactuatorsactuators::: dictdict[[[strstr,,, ActuatorBaseCfgActuatorBaseCfg]]]
```

Actuators for the robot with corresponding joint names.


```python
actuator_value_resolution_debug_printactuator_value_resolution_debug_printactuator_value_resolution_debug_print::: boolbool
```

Print the resolution of actuator final value when input cfg is different from USD value, Defaults to False


## Deformable Object


```python
classclassclass isaaclab.assets.isaaclab.assets.isaaclab.assets.DeformableObjectDeformableObjectDeformableObject[source][source][source]
```

Bases: AssetBaseAssetBase


A deformable object asset class.


Deformable objects are assets that can be deformed in the simulation. They are typically used for soft bodies, such as stuffed animals and food items.


Unlike rigid object assets, deformable objects have a more complex structure and require additional handling for simulation. The simulation of deformable objects follows a finite element approach, where the object is discretized into a mesh of nodes and elements. The nodes are connected by elements, which define the material properties of the object. The nodes can be moved and deformed, and the elements respond to these changes.


The state of a deformable object comprises of its nodal positions and velocities, and not the object’s root position and orientation. The nodal positions and velocities are in the simulation frame.


Soft bodies can be partially kinematicpartially kinematic, where some nodes are driven by kinematic targets, and the rest are simulated. The kinematic targets are the desired positions of the nodes, and the simulation drives the nodes towards these targets. This is useful for partial control of the object, such as moving a stuffed animal’s head while the rest of the body is simulated.


> **Attention** This class is experimental and subject to change due to changes on the underlying PhysX API on which it depends. We will try to maintain backward compatibility as much as possible but some changes may be necessary.


Attributes:


cfgcfg Configuration instance for the deformable object. datadata Data related to the asset. num_instancesnum_instances Number of instances of the asset. num_bodiesnum_bodies Number of bodies in the asset. root_physx_viewroot_physx_view Deformable body view for the asset (PhysX). material_physx_viewmaterial_physx_view Deformable material view for the asset (PhysX). max_sim_elements_per_bodymax_sim_elements_per_body The maximum number of simulation mesh elements per deformable body. max_collision_elements_per_bodymax_collision_elements_per_body The maximum number of collision mesh elements per deformable body. max_sim_vertices_per_bodymax_sim_vertices_per_body The maximum number of simulation mesh vertices per deformable body. max_collision_vertices_per_bodymax_collision_vertices_per_body The maximum number of collision mesh vertices per deformable body. devicedevice Memory device for computation. has_debug_vis_implementationhas_debug_vis_implementation Whether the asset has a debug visualization implemented. is_initializedis_initialized Whether the asset is initialized.


Methods:


__init____init__(cfg) Initialize the deformable object. resetreset([env_ids]) Resets all internal buffers of selected environments. write_data_to_simwrite_data_to_sim() Writes data to the simulator. updateupdate(dt) Update the internal buffers. write_nodal_state_to_simwrite_nodal_state_to_sim(nodal_state[, env_ids]) Set the nodal state over selected environment indices into the simulation. write_nodal_pos_to_simwrite_nodal_pos_to_sim(nodal_pos[, env_ids]) Set the nodal positions over selected environment indices into the simulation. write_nodal_velocity_to_simwrite_nodal_velocity_to_sim(nodal_vel[, env_ids]) Set the nodal velocity over selected environment indices into the simulation. write_nodal_kinematic_target_to_simwrite_nodal_kinematic_target_to_sim(targets) Set the kinematic targets of the simulation mesh for the deformable bodies indicated by the indices. transform_nodal_postransform_nodal_pos(nodal_pos[, pos, quat]) Transform the nodal positions based on the pose transformation. set_debug_visset_debug_vis(debug_vis) Sets whether to visualize the asset data. set_visibilityset_visibility(visible[, env_ids]) Set the visibility of the prims corresponding to the asset.


```python
cfgcfgcfg::: DeformableObjectCfgDeformableObjectCfg
```

Configuration instance for the deformable object.


```python
__init____init____init__((cfgcfgcfg::: DeformableObjectCfgDeformableObjectCfgDeformableObjectCfg))[source][source][source]
```

Initialize the deformable object.


**Parameters:**
 — cfg – A configuration instance.


```python
propertypropertyproperty datadatadata::: DeformableObjectDataDeformableObjectData
```

Data related to the asset.


```python
propertypropertyproperty num_instancesnum_instancesnum_instances::: intint
```

Number of instances of the asset.


This is equal to the number of asset instances per environment multiplied by the number of environments.


```python
propertypropertyproperty num_bodiesnum_bodiesnum_bodies::: intint
```

Number of bodies in the asset.


This is always 1 since each object is a single deformable body.


```python
propertypropertyproperty root_physx_viewroot_physx_viewroot_physx_view::: omni.physics.tensors.impl.api.SoftBodyViewomni.physics.tensors.impl.api.SoftBodyView
```

Deformable body view for the asset (PhysX).


> **Note** Use this view with caution. It requires handling of tensors in a specific way.


```python
propertypropertyproperty material_physx_viewmaterial_physx_viewmaterial_physx_view::: physx.SoftBodyMaterialViewphysx.SoftBodyMaterialView ||| NoneNone
```

Deformable material view for the asset (PhysX).


This view is optional and may not be available if the material is not bound to the deformable body. If the material is not available, then the material properties will be set to default values.


> **Note** Use this view with caution. It requires handling of tensors in a specific way.


```python
propertypropertyproperty max_sim_elements_per_bodymax_sim_elements_per_bodymax_sim_elements_per_body::: intint
```

The maximum number of simulation mesh elements per deformable body.


```python
propertypropertyproperty max_collision_elements_per_bodymax_collision_elements_per_bodymax_collision_elements_per_body::: intint
```

The maximum number of collision mesh elements per deformable body.


```python
propertypropertyproperty max_sim_vertices_per_bodymax_sim_vertices_per_bodymax_sim_vertices_per_body::: intint
```

The maximum number of simulation mesh vertices per deformable body.


```python
propertypropertyproperty max_collision_vertices_per_bodymax_collision_vertices_per_bodymax_collision_vertices_per_body::: intint
```

The maximum number of collision mesh vertices per deformable body.


```python
resetresetreset((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Resets all internal buffers of selected environments.


**Parameters:**
 — env_ids – The indices of the object to reset. Defaults to None (all instances).


```python
write_data_to_simwrite_data_to_simwrite_data_to_sim(())[source][source][source]
```

Writes data to the simulator.


```python
updateupdateupdate((dtdtdt::: floatfloatfloat))[source][source][source]
```

Update the internal buffers.


The time step dt is used to compute numerical derivatives of quantities such as joint accelerations which are not provided by the simulator.


**Parameters:**
 — dt – The amount of time passed from last update call.


```python
write_nodal_state_to_simwrite_nodal_state_to_simwrite_nodal_state_to_sim((nodal_statenodal_statenodal_state::: torch.Tensortorch.Tensortorch.Tensor, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set the nodal state over selected environment indices into the simulation.


The nodal state comprises of the nodal positions and velocities. Since these are nodes, the velocity only has a translational component. All the quantities are in the simulation frame.


**Parameters:**
 — nodal_state – Nodal state in simulation frame. Shape is (len(env_ids), max_sim_vertices_per_body, 6). env_ids – Environment indices. If None, then all indices are used.


```python
write_nodal_pos_to_simwrite_nodal_pos_to_simwrite_nodal_pos_to_sim((nodal_posnodal_posnodal_pos::: torch.Tensortorch.Tensortorch.Tensor, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set the nodal positions over selected environment indices into the simulation.


The nodal position comprises of individual nodal positions of the simulation mesh for the deformable body. The positions are in the simulation frame.


**Parameters:**
 — nodal_pos – Nodal positions in simulation frame. Shape is (len(env_ids), max_sim_vertices_per_body, 3). env_ids – Environment indices. If None, then all indices are used.


```python
write_nodal_velocity_to_simwrite_nodal_velocity_to_simwrite_nodal_velocity_to_sim((nodal_velnodal_velnodal_vel::: torch.Tensortorch.Tensortorch.Tensor, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set the nodal velocity over selected environment indices into the simulation.


The nodal velocity comprises of individual nodal velocities of the simulation mesh for the deformable body. Since these are nodes, the velocity only has a translational component. The velocities are in the simulation frame.


**Parameters:**
 — nodal_vel – Nodal velocities in simulation frame. Shape is (len(env_ids), max_sim_vertices_per_body, 3). env_ids – Environment indices. If None, then all indices are used.


```python
write_nodal_kinematic_target_to_simwrite_nodal_kinematic_target_to_simwrite_nodal_kinematic_target_to_sim((targetstargetstargets::: torch.Tensortorch.Tensortorch.Tensor, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set the kinematic targets of the simulation mesh for the deformable bodies indicated by the indices.


The kinematic targets comprise of individual nodal positions of the simulation mesh for the deformable body and a flag indicating whether the node is kinematically driven or not. The positions are in the simulation frame.


> **Note** The flag is set to 0.0 for kinematically driven nodes and 1.0 for free nodes.


**Parameters:**
 — targets – The kinematic targets comprising of nodal positions and flags. Shape is (len(env_ids), max_sim_vertices_per_body, 4). env_ids – Environment indices. If None, then all indices are used.


```python
transform_nodal_postransform_nodal_postransform_nodal_pos((nodal_posnodal_posnodal_pos::: torch.tensortorch.tensortorch.tensor, pospospos::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone, quatquatquat::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Transform the nodal positions based on the pose transformation.


This function computes the transformation of the nodal positions based on the pose transformation. It multiplies the nodal positions with the rotation matrix of the pose and adds the translation. Internally, it calls the isaaclab.utils.math.transform_points()isaaclab.utils.math.transform_points() function.


**Parameters:**
 — nodal_pos – The nodal positions in the simulation frame. Shape is (N, max_sim_vertices_per_body, 3). pos – The position transformation. Shape is (N, 3). Defaults to None, in which case the position is assumed to be zero. quat – The orientation transformation as quaternion (w, x, y, z). Shape is (N, 4). Defaults to None, in which case the orientation is assumed to be identity.


**Returns:**
 — The transformed nodal positions. Shape is (N, max_sim_vertices_per_body, 3).


```python
propertypropertyproperty devicedevicedevice::: strstr
```

Memory device for computation.


```python
propertypropertyproperty has_debug_vis_implementationhas_debug_vis_implementationhas_debug_vis_implementation::: boolbool
```

Whether the asset has a debug visualization implemented.


```python
propertypropertyproperty is_initializedis_initializedis_initialized::: boolbool
```

Whether the asset is initialized.


Returns True if the asset is initialized, False otherwise.


```python
set_debug_visset_debug_visset_debug_vis((debug_visdebug_visdebug_vis::: boolboolbool)) → bool→→ boolboolbool
```

Sets whether to visualize the asset data.


**Parameters:**
 — debug_vis – Whether to visualize the asset data.


**Returns:**
 — Whether the debug visualization was successfully set. False if the asset does not support debug visualization.


```python
set_visibilityset_visibilityset_visibility((visiblevisiblevisible::: boolboolbool, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))
```

Set the visibility of the prims corresponding to the asset.


This operation affects the visibility of the prims corresponding to the asset in the USD stage. It is useful for toggling the visibility of the asset in the simulator. For instance, one can hide the asset when it is not being used to reduce the rendering overhead.


> **Note** This operation uses the PXR API to set the visibility of the prims. Thus, the operation may have an overhead if the number of prims is large.


**Parameters:**
 — visible – Whether to make the prims visible or not. env_ids – The indices of the object to set visibility. Defaults to None (all instances).


```python
classclassclass isaaclab.assets.isaaclab.assets.isaaclab.assets.DeformableObjectDataDeformableObjectDataDeformableObjectData[source][source][source]
```

Bases: objectobject


Data container for a deformable object.


This class contains the data for a deformable object in the simulation. The data includes the nodal states of the root deformable body in the object. The data is stored in the simulation world frame unless otherwise specified.


A deformable object in PhysX uses two tetrahedral meshes to represent the object:


1. **Simulation mesh**: This mesh is used for the simulation and is the one that is deformed by the solver.

2. **Collision mesh**: This mesh only needs to match the surface of the simulation mesh and is used for collision detection.


The APIs exposed provides the data for both the simulation and collision meshes. These are specified by the sim and collision prefixes in the property names.


The data is lazily updated, meaning that the data is only updated when it is accessed. This is useful when the data is expensive to compute or retrieve. The data is updated when the timestamp of the buffer is older than the current simulation timestamp. The timestamp is updated whenever the data is updated.


Methods:


updateupdate(dt) Updates the data for the deformable object.


Attributes:


default_nodal_state_wdefault_nodal_state_w Default nodal state [nodal_pos, nodal_vel] in simulation world frame. nodal_kinematic_targetnodal_kinematic_target Simulation mesh kinematic targets for the deformable bodies. nodal_pos_wnodal_pos_w Nodal positions in simulation world frame. nodal_vel_wnodal_vel_w Nodal velocities in simulation world frame. nodal_state_wnodal_state_w Nodal state [nodal_pos, nodal_vel] in simulation world frame. sim_element_quat_wsim_element_quat_w Simulation mesh element-wise rotations as quaternions for the deformable bodies in simulation world frame. collision_element_quat_wcollision_element_quat_w Collision mesh element-wise rotations as quaternions for the deformable bodies in simulation world frame. sim_element_deform_gradient_wsim_element_deform_gradient_w Simulation mesh element-wise second-order deformation gradient tensors for the deformable bodies in simulation world frame. collision_element_deform_gradient_wcollision_element_deform_gradient_w Collision mesh element-wise second-order deformation gradient tensors for the deformable bodies in simulation world frame. sim_element_stress_wsim_element_stress_w Simulation mesh element-wise second-order Cauchy stress tensors for the deformable bodies in simulation world frame. collision_element_stress_wcollision_element_stress_w Collision mesh element-wise second-order Cauchy stress tensors for the deformable bodies in simulation world frame. root_pos_wroot_pos_w Root position from nodal positions of the simulation mesh for the deformable bodies in simulation world frame. root_vel_wroot_vel_w Root velocity from vertex velocities for the deformable bodies in simulation world frame.


```python
updateupdateupdate((dtdtdt::: floatfloatfloat))[source][source][source]
```

Updates the data for the deformable object.


**Parameters:**
 — dt – The time step for the update. This must be a positive value.


```python
default_nodal_state_wdefault_nodal_state_wdefault_nodal_state_w::: torch.Tensortorch.Tensor === NoneNone
```

Default nodal state [nodal_pos, nodal_vel] in simulation world frame. Shape is (num_instances, max_sim_vertices_per_body, 6).


```python
nodal_kinematic_targetnodal_kinematic_targetnodal_kinematic_target::: torch.Tensortorch.Tensor === NoneNone
```

Simulation mesh kinematic targets for the deformable bodies. Shape is (num_instances, max_sim_vertices_per_body, 4).


The kinematic targets are used to drive the simulation mesh vertices to the target positions. The targets are stored as (x, y, z, is_not_kinematic) where “is_not_kinematic” is a binary flag indicating whether the vertex is kinematic or not. The flag is set to 0 for kinematic vertices and 1 for non-kinematic vertices.


```python
propertypropertyproperty nodal_pos_wnodal_pos_wnodal_pos_w
```

Nodal positions in simulation world frame. Shape is (num_instances, max_sim_vertices_per_body, 3).


```python
propertypropertyproperty nodal_vel_wnodal_vel_wnodal_vel_w
```

Nodal velocities in simulation world frame. Shape is (num_instances, max_sim_vertices_per_body, 3).


```python
propertypropertyproperty nodal_state_wnodal_state_wnodal_state_w
```

Nodal state [nodal_pos, nodal_vel] in simulation world frame. Shape is (num_instances, max_sim_vertices_per_body, 6).


```python
propertypropertyproperty sim_element_quat_wsim_element_quat_wsim_element_quat_w
```

Simulation mesh element-wise rotations as quaternions for the deformable bodies in simulation world frame. Shape is (num_instances, max_sim_elements_per_body, 4).


The rotations are stored as quaternions in the order (w, x, y, z).


```python
propertypropertyproperty collision_element_quat_wcollision_element_quat_wcollision_element_quat_w
```

Collision mesh element-wise rotations as quaternions for the deformable bodies in simulation world frame. Shape is (num_instances, max_collision_elements_per_body, 4).


The rotations are stored as quaternions in the order (w, x, y, z).


```python
propertypropertyproperty sim_element_deform_gradient_wsim_element_deform_gradient_wsim_element_deform_gradient_w
```

Simulation mesh element-wise second-order deformation gradient tensors for the deformable bodies in simulation world frame. Shape is (num_instances, max_sim_elements_per_body, 3, 3).


```python
propertypropertyproperty collision_element_deform_gradient_wcollision_element_deform_gradient_wcollision_element_deform_gradient_w
```

Collision mesh element-wise second-order deformation gradient tensors for the deformable bodies in simulation world frame. Shape is (num_instances, max_collision_elements_per_body, 3, 3).


```python
propertypropertyproperty sim_element_stress_wsim_element_stress_wsim_element_stress_w
```

Simulation mesh element-wise second-order Cauchy stress tensors for the deformable bodies in simulation world frame. Shape is (num_instances, max_sim_elements_per_body, 3, 3).


```python
propertypropertyproperty collision_element_stress_wcollision_element_stress_wcollision_element_stress_w
```

Collision mesh element-wise second-order Cauchy stress tensors for the deformable bodies in simulation world frame. Shape is (num_instances, max_collision_elements_per_body, 3, 3).


```python
propertypropertyproperty root_pos_wroot_pos_wroot_pos_w::: torch.Tensortorch.Tensor
```

Root position from nodal positions of the simulation mesh for the deformable bodies in simulation world frame. Shape is (num_instances, 3).


This quantity is computed as the mean of the nodal positions.


```python
propertypropertyproperty root_vel_wroot_vel_wroot_vel_w::: torch.Tensortorch.Tensor
```

Root velocity from vertex velocities for the deformable bodies in simulation world frame. Shape is (num_instances, 3).


This quantity is computed as the mean of the nodal velocities.


```python
classclassclass isaaclab.assets.isaaclab.assets.isaaclab.assets.DeformableObjectCfgDeformableObjectCfgDeformableObjectCfg[source][source][source]
```

Bases: AssetBaseCfgAssetBaseCfg


Configuration parameters for a deformable object.


Classes:


InitialStateCfgInitialStateCfg Initial state of the asset.


Attributes:


prim_pathprim_path Prim path (or expression) to the asset. spawnspawn Spawn configuration for the asset. init_stateinit_state Initial state of the rigid object. collision_groupcollision_group Collision group of the asset. debug_visdebug_vis Whether to enable debug visualization for the asset. visualizer_cfgvisualizer_cfg The configuration object for the visualization markers.


```python
classclassclass InitialStateCfgInitialStateCfgInitialStateCfg
```

Bases: objectobject


Initial state of the asset.


This defines the default initial state of the asset when it is spawned into the simulation, as well as the default state when the simulation is reset.


After parsing the initial state, the asset class stores this information in the data attribute of the asset class. This can then be accessed by the user to modify the state of the asset during the simulation, for example, at resets.


Attributes:


pospos Position of the root in simulation world frame. rotrot Quaternion rotation (w, x, y, z) of the root in simulation world frame.


```python
pospospos::: tupletuple[[[floatfloat,,, floatfloat,,, floatfloat]]]
```

Position of the root in simulation world frame. Defaults to (0.0, 0.0, 0.0).


```python
rotrotrot::: tupletuple[[[floatfloat,,, floatfloat,,, floatfloat,,, floatfloat]]]
```

Quaternion rotation (w, x, y, z) of the root in simulation world frame. Defaults to (1.0, 0.0, 0.0, 0.0).


```python
prim_pathprim_pathprim_path::: strstr
```

Prim path (or expression) to the asset.


> **Note** The expression can contain the environment namespace regex {ENV_REGEX_NS} which will be replaced with the environment namespace. Example: {ENV_REGEX_NS}/Robot will be replaced with /World/envs/env_.*/Robot.


```python
spawnspawnspawn::: SpawnerCfgSpawnerCfg ||| NoneNone
```

Spawn configuration for the asset. Defaults to None.


If None, then no prims are spawned by the asset class. Instead, it is assumed that the asset is already present in the scene.


```python
init_stateinit_stateinit_state::: InitialStateCfgInitialStateCfg
```

Initial state of the rigid object. Defaults to identity pose.


```python
collision_groupcollision_groupcollision_group::: LiteralLiteral[[[000,,, ---111]]]
```

Collision group of the asset. Defaults to 0.


- `-1`: global collision group (collides with all assets in the scene).

- `0`: local collision group (collides with other assets in the same environment).


```python
debug_visdebug_visdebug_vis::: boolbool
```

Whether to enable debug visualization for the asset. Defaults to False.


```python
visualizer_cfgvisualizer_cfgvisualizer_cfg::: VisualizationMarkersCfgVisualizationMarkersCfg
```

The configuration object for the visualization markers. Defaults to DEFORMABLE_TARGET_MARKER_CFG.


> **Note** This attribute is only used when debug visualization is enabled.


