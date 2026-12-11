# isaaclab.scene


# isaaclab.scene


Sub-package containing an interactive scene definition.


A scene is a collection of entities (e.g., terrain, articulations, sensors, lights, etc.) that can be added to the
simulation. However, only a subset of these entities are of direct interest for the user to interact with.
For example, the user may want to interact with a robot in the scene, but not with the terrain or the lights.
For this reason, we integrate the different entities into a single class called
[InteractiveScene](#isaaclab.scene.InteractiveScene)
.


The interactive scene performs the following tasks:


1. It parses the configuration class [InteractiveSceneCfg](#isaaclab.scene.InteractiveSceneCfg) to create the scene. This configuration class is inherited by the user to add entities to the scene.

2. It clones the entities based on the number of environments specified by the user.

3. It clubs the entities into different groups based on their type (e.g., articulations, sensors, etc.).

4. It provides a set of methods to unify the common operations on the entities in the scene (e.g., resetting internal buffers, writing buffers to simulation and updating buffers from simulation).


The interactive scene can be passed around to different modules in the framework to perform different tasks.
For instance, computing the observations based on the state of the scene, or randomizing the scene, or applying
actions to the scene. All these are handled by different “managers” in the framework. Please refer to the

[isaaclab.managers](isaaclab.managers.html#module-isaaclab.managers)
 sub-package for more details.


Classes


| InteractiveSceneInteractiveScene | A scene that contains entities added to the simulation. |

|---|---|

| InteractiveSceneCfgInteractiveSceneCfg | Configuration for the interactive scene. |


## interactive Scene


```python
classclassclass isaaclab.scene.isaaclab.scene.isaaclab.scene.InteractiveSceneInteractiveSceneInteractiveScene[source][source][source]
```

Bases: objectobject


A scene that contains entities added to the simulation.


The interactive scene parses the InteractiveSceneCfgInteractiveSceneCfg class to create the scene. Based on the specified number of environments, it clones the entities and groups them into different categories (e.g., articulations, sensors, etc.).


Cloning can be performed in two ways:


- For tasks where all environments contain the same assets, a more performant cloning paradigm can be used to allow for faster environment creation. This is specified by the `replicate_physics` flag. scene = InteractiveScene(cfg=InteractiveSceneCfg(replicate_physics=True))

- For tasks that require having separate assets in the environments, `replicate_physics` would have to be set to False, which will add some costs to the overall startup time. scene = InteractiveScene(cfg=InteractiveSceneCfg(replicate_physics=False))


Each entity is registered to scene based on its name in the configuration class. For example, if the user specifies a robot in the configuration class as follows:


from isaaclab.scene import InteractiveSceneCfg from isaaclab.utils import configclass from isaaclab_assets.robots.anymal import ANYMAL_C_CFG @configclass class MySceneCfg(InteractiveSceneCfg): # ANYmal-C robot spawned in each environment robot = ANYMAL_C_CFG.replace(prim_path="{ENV_REGEX_NS}/Robot")


Then the robot can be accessed from the scene as follows:


from isaaclab.scene import InteractiveScene # create 128 environments scene = InteractiveScene(cfg=MySceneCfg(num_envs=128)) # access the robot from the scene robot = scene["robot"] # access the robot based on its type robot = scene.articulations["robot"]


If the InteractiveSceneCfgInteractiveSceneCfg class does not include asset entities, the cloning process can still be triggered if assets were added to the stage outside of the InteractiveSceneInteractiveScene class:


scene = InteractiveScene(cfg=InteractiveSceneCfg(num_envs=128, replicate_physics=True)) scene.clone_environments()


> **Note** It is important to note that the scene only performs common operations on the entities. For example, resetting the internal buffers, writing the buffers to the simulation and updating the buffers from the simulation. The scene does not perform any task specific to the entity. For example, it does not apply actions to the robot or compute observations from the robot. These tasks are handled by different modules called “managers” in the framework. Please refer to the isaaclab.managersisaaclab.managers sub-package for more details.


Methods:


__init____init__(cfg) Initializes the scene. clone_environmentsclone_environments([copy_from_source]) Creates clones of the environment /World/envs/env_0. filter_collisionsfilter_collisions([global_prim_paths]) Filter environments collisions. resetreset([env_ids]) Resets the scene entities. write_data_to_simwrite_data_to_sim() Writes the data of the scene entities to the simulation. updateupdate(dt) Update the scene entities. reset_toreset_to(state[, env_ids, is_relative]) Resets the entities in the scene to the provided state. get_stateget_state([is_relative]) Returns the state of the scene entities. keyskeys() Returns the keys of the scene entities.


Attributes:


physics_scene_pathphysics_scene_path The path to the USD Physics Scene. physics_dtphysics_dt The physics timestep of the scene. devicedevice The device on which the scene is created. env_nsenv_ns The namespace /World/envs in which all environments created. env_regex_nsenv_regex_ns The namespace /World/envs/env_.* in which all environments created. num_envsnum_envs The number of environments handled by the scene. env_originsenv_origins The origins of the environments in the scene. terrainterrain The terrain in the scene. articulationsarticulations A dictionary of articulations in the scene. deformable_objectsdeformable_objects A dictionary of deformable objects in the scene. rigid_objectsrigid_objects A dictionary of rigid objects in the scene. rigid_object_collectionsrigid_object_collections A dictionary of rigid object collections in the scene. sensorssensors A dictionary of the sensors in the scene, such as cameras and contact reporters. surface_gripperssurface_grippers A dictionary of the surface grippers in the scene. extrasextras A dictionary of miscellaneous simulation objects that neither inherit from assets nor sensors. statestate A dictionary of the state of the scene entities in the simulation world frame.


```python
__init____init____init__((cfgcfgcfg::: InteractiveSceneCfgInteractiveSceneCfgInteractiveSceneCfg))[source][source][source]
```

Initializes the scene.


**Parameters:**
 — cfg – The configuration class for the scene.


```python
clone_environmentsclone_environmentsclone_environments((copy_from_sourcecopy_from_sourcecopy_from_source::: boolboolbool === FalseFalseFalse))[source][source][source]
```

Creates clones of the environment /World/envs/env_0.


**Parameters:**
 — copy_from_source – (bool): If set to False, clones inherit from /World/envs/env_0 and mirror its changes. True (If) time (clones are independent copies of the source prim and won't reflect its changes (start-up) False. (may increase). Defaults to)


```python
filter_collisionsfilter_collisionsfilter_collisions((global_prim_pathsglobal_prim_pathsglobal_prim_paths::: list[str] | Nonelistlist[[[strstr]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Filter environments collisions.


Disables collisions between the environments in /World/envs/env_.* and enables collisions with the prims in global prim paths (e.g. ground plane).


**Parameters:**
 — global_prim_paths – A list of global prim paths to enable collisions with. Defaults to None, in which case no global prim paths are considered.


```python
propertypropertyproperty physics_scene_pathphysics_scene_pathphysics_scene_path::: strstr
```

The path to the USD Physics Scene.


```python
propertypropertyproperty physics_dtphysics_dtphysics_dt::: floatfloat
```

The physics timestep of the scene.


```python
propertypropertyproperty devicedevicedevice::: strstr
```

The device on which the scene is created.


```python
propertypropertyproperty env_nsenv_nsenv_ns::: strstr
```

The namespace /World/envs in which all environments created.


The environments are present w.r.t. this namespace under “env_{N}” prim, where N is a natural number.


```python
propertypropertyproperty env_regex_nsenv_regex_nsenv_regex_ns::: strstr
```

The namespace /World/envs/env_.* in which all environments created.


```python
propertypropertyproperty num_envsnum_envsnum_envs::: intint
```

The number of environments handled by the scene.


```python
propertypropertyproperty env_originsenv_originsenv_origins::: torch.Tensortorch.Tensor
```

The origins of the environments in the scene. Shape is (num_envs, 3).


```python
propertypropertyproperty terrainterrainterrain::: TerrainImporterTerrainImporter ||| NoneNone
```

The terrain in the scene. If None, then the scene has no terrain.


> **Note** We treat terrain separate from extrasextras since terrains define environment origins and are handled differently from other miscellaneous entities.


```python
propertypropertyproperty articulationsarticulationsarticulations::: dictdict[[[strstr,,, ArticulationArticulation]]]
```

A dictionary of articulations in the scene.


```python
propertypropertyproperty deformable_objectsdeformable_objectsdeformable_objects::: dictdict[[[strstr,,, DeformableObjectDeformableObject]]]
```

A dictionary of deformable objects in the scene.


```python
propertypropertyproperty rigid_objectsrigid_objectsrigid_objects::: dictdict[[[strstr,,, RigidObjectRigidObject]]]
```

A dictionary of rigid objects in the scene.


```python
propertypropertyproperty rigid_object_collectionsrigid_object_collectionsrigid_object_collections::: dictdict[[[strstr,,, RigidObjectCollectionRigidObjectCollection]]]
```

A dictionary of rigid object collections in the scene.


```python
propertypropertyproperty sensorssensorssensors::: dictdict[[[strstr,,, SensorBaseSensorBase]]]
```

A dictionary of the sensors in the scene, such as cameras and contact reporters.


```python
propertypropertyproperty surface_gripperssurface_gripperssurface_grippers::: dictdict[[[strstr,,, SurfaceGripperSurfaceGripper]]]
```

A dictionary of the surface grippers in the scene.


```python
propertypropertyproperty extrasextrasextras::: dictdict[[[strstr,,, XformPrimViewXformPrimView]]]
```

A dictionary of miscellaneous simulation objects that neither inherit from assets nor sensors.


The keys are the names of the miscellaneous objects, and the values are the XformPrimViewXformPrimView instances of the corresponding prims.


As an example, lights or other props in the scene that do not have any attributes or properties that you want to alter at runtime can be added to this dictionary.


> **Note** These are not reset or updated by the scene. They are mainly other prims that are not necessarily handled by the interactive scene, but are useful to be accessed by the user.


```python
propertypropertyproperty statestatestate::: dictdict[[[strstr,,, dictdict[[[strstr,,, dictdict[[[strstr,,, torch.Tensortorch.Tensor]]]]]]]]]
```

A dictionary of the state of the scene entities in the simulation world frame.


Please refer to get_state()get_state() for the format.


```python
resetresetreset((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Resets the scene entities.


**Parameters:**
 — env_ids – The indices of the environments to reset. Defaults to None (all instances).


```python
write_data_to_simwrite_data_to_simwrite_data_to_sim(())[source][source][source]
```

Writes the data of the scene entities to the simulation.


```python
updateupdateupdate((dtdtdt::: floatfloatfloat)) → None→→ NoneNoneNone[source][source][source]
```

Update the scene entities.


**Parameters:**
 — dt – The amount of time passed from last update()update() call.


```python
reset_toreset_toreset_to((statestatestate::: dict[str, dict[str, dict[str, torch.Tensor]]]dictdict[[[strstr,,, dictdict[[[strstr,,, dictdict[[[strstr,,, torch.Tensortorch.Tensor]]]]]]]]], env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone, is_relativeis_relativeis_relative::: boolboolbool === FalseFalseFalse))[source][source][source]
```

Resets the entities in the scene to the provided state.


**Parameters:**
 — state – The state to reset the scene entities to. Please refer to get_state()get_state() for the format. env_ids – The indices of the environments to reset. Defaults to None, in which case all environment instances are reset. is_relative – If set to True, the state is considered relative to the environment origins. Defaults to False.


```python
get_stateget_stateget_state((is_relativeis_relativeis_relative::: boolboolbool === FalseFalseFalse)) → dict[str, dict[str, dict[str, torch.Tensor]]]→→ dict[str, dict[str, dict[str, torch.Tensor]]]dictdict[[[strstr,,, dictdict[[[strstr,,, dictdict[[[strstr,,, torch.Tensortorch.Tensor]]]]]]]]][source][source][source]
```

Returns the state of the scene entities.


Based on the type of the entity, the state comprises of different components.


- For an articulation, the state comprises of the root pose, root velocity, and joint position and velocity.

- For a deformable object, the state comprises of the nodal position and velocity.

- For a rigid object, the state comprises of the root pose and root velocity.


The returned state is a dictionary with the following format:


{ "articulation": { "entity_1_name": { "root_pose": torch.Tensor, "root_velocity": torch.Tensor, "joint_position": torch.Tensor, "joint_velocity": torch.Tensor, }, "entity_2_name": { "root_pose": torch.Tensor, "root_velocity": torch.Tensor, "joint_position": torch.Tensor, "joint_velocity": torch.Tensor, }, }, "deformable_object": { "entity_3_name": { "nodal_position": torch.Tensor, "nodal_velocity": torch.Tensor, } }, "rigid_object": { "entity_4_name": { "root_pose": torch.Tensor, "root_velocity": torch.Tensor, } }, }


where entity_N_name is the name of the entity registered in the scene.


**Parameters:**
 — is_relative – If set to True, the state is considered relative to the environment origins. Defaults to False.


**Returns:**
 — A dictionary of the state of the scene entities.


```python
keyskeyskeys(()) → list[str]→→ list[str]listlist[[[strstr]]][source][source][source]
```

Returns the keys of the scene entities.


**Returns:**
 — The keys of the scene entities.


```python
classclassclass isaaclab.scene.isaaclab.scene.isaaclab.scene.InteractiveSceneCfgInteractiveSceneCfgInteractiveSceneCfg[source][source][source]
```

Configuration for the interactive scene.


The users can inherit from this class to add entities to their scene. This is then parsed by the InteractiveSceneInteractiveScene class to create the scene.


> **Note** The adding of entities to the scene is sensitive to the order of the attributes in the configuration. Please make sure to add the entities in the order you want them to be added to the scene. The recommended order of specification is terrain, physics-related assets (articulations and rigid bodies), sensors and non-physics-related assets (lights).


For example, to add a robot to the scene, the user can create a configuration class as follows:


import isaaclab.sim as sim_utils from isaaclab.assets import AssetBaseCfg from isaaclab.scene import InteractiveSceneCfg from isaaclab.sensors.ray_caster import GridPatternCfg, RayCasterCfg from isaaclab.utils import configclass from isaaclab_assets.robots.anymal import ANYMAL_C_CFG @configclass class MySceneCfg(InteractiveSceneCfg): # terrain - flat terrain plane terrain = TerrainImporterCfg( prim_path="/World/ground", terrain_type="plane", ) # articulation - robot 1 robot_1 = ANYMAL_C_CFG.replace(prim_path="{ENV_REGEX_NS}/Robot_1") # articulation - robot 2 robot_2 = ANYMAL_C_CFG.replace(prim_path="{ENV_REGEX_NS}/Robot_2") robot_2.init_state.pos = (0.0, 1.0, 0.6) # sensor - ray caster attached to the base of robot 1 that scans the ground height_scanner = RayCasterCfg( prim_path="{ENV_REGEX_NS}/Robot_1/base", offset=RayCasterCfg.OffsetCfg(pos=(0.0, 0.0, 20.0)), ray_alignment="yaw", pattern_cfg=GridPatternCfg(resolution=0.1, size=[1.6, 1.0]), debug_vis=True, mesh_prim_paths=["/World/ground"], ) # extras - light light = AssetBaseCfg( prim_path="/World/light", spawn=sim_utils.DistantLightCfg(intensity=3000.0, color=(0.75, 0.75, 0.75)), init_state=AssetBaseCfg.InitialStateCfg(pos=(0.0, 0.0, 500.0)), )


Attributes:


num_envsnum_envs Number of environment instances handled by the scene. env_spacingenv_spacing Spacing between environments. lazy_sensor_updatelazy_sensor_update Whether to update sensors only when they are accessed. replicate_physicsreplicate_physics Enable/disable replication of physics schemas when using the Cloner APIs. filter_collisionsfilter_collisions Enable/disable collision filtering between cloned environments. clone_in_fabricclone_in_fabric Enable/disable cloning in fabric.


```python
num_envsnum_envsnum_envs::: intint
```

Number of environment instances handled by the scene.


```python
env_spacingenv_spacingenv_spacing::: floatfloat
```

Spacing between environments.


This is the default distance between environment origins in the scene. Used only when the number of environments is greater than one.


```python
lazy_sensor_updatelazy_sensor_updatelazy_sensor_update::: boolbool
```

Whether to update sensors only when they are accessed. Default is True.


If true, the sensor data is only updated when their attribute data is accessed. Otherwise, the sensor data is updated every time sensors are updated.


```python
replicate_physicsreplicate_physicsreplicate_physics::: boolbool
```

Enable/disable replication of physics schemas when using the Cloner APIs. Default is True.


If True, the simulation will have the same asset instances (USD prims) in all the cloned environments. Internally, this ensures optimization in setting up the scene and parsing it via the physics stage parser.


If False, the simulation allows having separate asset instances (USD prims) in each environment. This flexibility comes at a cost of slowdowns in setting up and parsing the scene.


> **Note** Optimized parsing of certain prim types (such as deformable objects) is not currently supported by the physics engine. In these cases, this flag needs to be set to False.


```python
filter_collisionsfilter_collisionsfilter_collisions::: boolbool
```

Enable/disable collision filtering between cloned environments. Default is True.


If True, collisions will not occur between cloned environments.


If False, the simulation will generate collisions between environments.


> **Note** Collisions can only be filtered automatically in direct workflows when physics replication is enabled. If replicated_physics is False and collision filtering is desired, make sure to call scene.filter_collisions().


```python
clone_in_fabricclone_in_fabricclone_in_fabric::: boolbool
```

Enable/disable cloning in fabric. Default is False.


Omniverse Fabric is a more optimized method for performing cloning in scene creation. This reduces the time taken to create the scene. However, it limits flexibility in accessing the stage through USD APIs and instead, the stage must be accessed through USDRT.


> **Note** Cloning in fabric can only be enabled if replicated_physics is also enabled. If replicated_physics is False, cloning in Fabric will automatically default to False.


