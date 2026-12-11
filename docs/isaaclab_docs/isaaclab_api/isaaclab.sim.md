# isaaclab.sim


# isaaclab.sim


Sub-package containing simulation-specific functionalities.


These include:


- Ability to spawn different objects and materials into Omniverse

- Define and modify various schemas on USD prims

- Converters to obtain USD file from other file formats (such as URDF, OBJ, STL, FBX)

- Utility class to control the simulator


> **Note** Currently, only a subset of all possible schemas and prims in Omniverse are supported. We are expanding the these set of functions on a need basis. In case, there are specific prims or schemas that you would like to include, please open an issue on GitHub as a feature request elaborating on the required application.


To make it convenient to use the module, we recommend importing the module as follows:


```python
import isaaclab.sim as sim_utils

```


Submodules


| convertersconverters | Sub-module containing converters for converting various file types to USD. |

|---|---|

| schemasschemas | Sub-module containing utilities for schemas used in Omniverse. |

| spawnersspawners | Sub-module containing utilities for creating prims in Omniverse. |

| utilsutils | Utilities built around USD operations. |


Classes


| SimulationContextSimulationContext | A class to control simulation-related events such as physics stepping and rendering. |

|---|---|

| SimulationCfgSimulationCfg | Configuration for simulation physics. |

| PhysxCfgPhysxCfg | Configuration for PhysX solver-related parameters. |

| RenderCfgRenderCfg | Configuration for Omniverse RTX Renderer. |


Functions


| simulation_context.build_simulation_contextsimulation_context.build_simulation_context([...]) | Context manager to build a simulation context with the provided settings. |

|---|---|


## Simulation Context


```python
classclassclass isaaclab.sim.isaaclab.sim.isaaclab.sim.SimulationContextSimulationContextSimulationContext[source][source][source]
```

Bases: SimulationContextSimulationContext


A class to control simulation-related events such as physics stepping and rendering.


The simulation context helps control various simulation aspects. This includes:


- configure the simulator with different settings such as the physics time-step, the number of physics substeps, and the physics solver parameters (for more information, see [isaaclab.sim.SimulationCfg](#isaaclab.sim.SimulationCfg))

- playing, pausing, stepping and stopping the simulation

- adding and removing callbacks to different simulation events such as physics stepping, rendering, etc.


This class inherits from the isaacsim.core.api.simulation_context.SimulationContextisaacsim.core.api.simulation_context.SimulationContext class and adds additional functionalities such as setting up the simulation context with a configuration object, exposing other commonly used simulator-related functions, and performing version checks of Isaac Sim to ensure compatibility between releases.


The simulation context is a singleton object. This means that there can only be one instance of the simulation context at any given time. This is enforced by the parent class. Therefore, it is not possible to create multiple instances of the simulation context. Instead, the simulation context can be accessed using the instance() method.


> **Attention** Since we only support the PyTorchPyTorch backend for simulation, the simulation context is configured to use the torch backend by default. This means that all the data structures used in the simulation are torch.Tensor objects.


The simulation context can be used in two different modes of operations:


1. **Standalone python script**: In this mode, the user has full control over the simulation and can trigger stepping events synchronously (i.e. as a blocking call). In this case the user has to manually call [step()](#isaaclab.sim.SimulationContext.step) step the physics simulation and [render()](#isaaclab.sim.SimulationContext.render) to render the scene.

2. **Omniverse extension**: In this mode, the user has limited control over the simulation stepping and all the simulation events are triggered asynchronously (i.e. as a non-blocking call). In this case, the user can only trigger the simulation to start, pause, and stop. The simulation takes care of stepping the physics simulation and rendering the scene.


Based on above, for most functions in this class there is an equivalent function that is suffixed with _async. The _async functions are used in the Omniverse extension mode and the non-_async functions are used in the standalone python script mode.


Classes:


RenderModeRenderMode Different rendering modes for the simulation.


Methods:


__init____init__([cfg]) Creates a simulation context to control the simulator. has_guihas_gui() Returns whether the simulation has a GUI enabled. has_rtx_sensorshas_rtx_sensors() Returns whether the simulation has any RTX-rendering related sensors. is_fabric_enabledis_fabric_enabled() Returns whether the fabric interface is enabled. get_versionget_version() Returns the version of the simulator. set_camera_viewset_camera_view(eye, target[, camera_prim_path]) Set the location and target of the viewport camera in the stage. set_render_modeset_render_mode(mode) Change the current render mode of the simulation. set_settingset_setting(name, value) Set simulation settings using the Carbonite SDK. get_settingget_setting(name) Read the simulation setting using the Carbonite SDK. get_initial_stageget_initial_stage() Returns stage handle used during scene creation. forwardforward() Updates articulation kinematics and fabric for rendering. stepstep([render]) Steps the simulation. renderrender([mode]) Refreshes the rendering components including UI elements and view-ports depending on the render mode.


Attributes:


devicedevice Device used by the simulation.


```python
classclassclass RenderModeRenderModeRenderMode[source][source][source]
```

Bases: IntEnumIntEnum


Different rendering modes for the simulation.


Render modes correspond to how the viewport and other UI elements (such as listeners to keyboard or mouse events) are updated. There are three main components that can be updated when the simulation is rendered:


1. **UI elements and other extensions**: These are UI elements (such as buttons, sliders, etc.) and other extensions that are running in the background that need to be updated when the simulation is running.

2. **Cameras**: These are typically based on Hydra textures and are used to render the scene from different viewpoints. They can be attached to a viewport or be used independently to render the scene.

3. **Viewports**: These are windows where you can see the rendered scene.


Updating each of the above components has a different overhead. For example, updating the viewports is computationally expensive compared to updating the UI elements. Therefore, it is useful to be able to control what is updated when the simulation is rendered. This is where the render mode comes in. There are four different render modes:


- [NO_GUI_OR_RENDERING](#isaaclab.sim.SimulationContext.RenderMode.NO_GUI_OR_RENDERING): The simulation is running without a GUI and off-screen rendering flag is disabled, so none of the above are updated.

- [NO_RENDERING](#isaaclab.sim.SimulationContext.RenderMode.NO_RENDERING): No rendering, where only 1 is updated at a lower rate.

- [PARTIAL_RENDERING](#isaaclab.sim.SimulationContext.RenderMode.PARTIAL_RENDERING): Partial rendering, where only 1 and 2 are updated.

- [FULL_RENDERING](#isaaclab.sim.SimulationContext.RenderMode.FULL_RENDERING): Full rendering, where everything (1, 2, 3) is updated.


Attributes:


NO_GUI_OR_RENDERINGNO_GUI_OR_RENDERING The simulation is running without a GUI and off-screen rendering is disabled. NO_RENDERINGNO_RENDERING No rendering, where only other UI elements are updated at a lower rate. PARTIAL_RENDERINGPARTIAL_RENDERING Partial rendering, where the simulation cameras and UI elements are updated. FULL_RENDERINGFULL_RENDERING Full rendering, where all the simulation viewports, cameras and UI elements are updated.


Methods:


__new____new__(value)


```python
NO_GUI_OR_RENDERINGNO_GUI_OR_RENDERINGNO_GUI_OR_RENDERING === -1-1
```

The simulation is running without a GUI and off-screen rendering is disabled.


```python
NO_RENDERINGNO_RENDERINGNO_RENDERING === 00
```

No rendering, where only other UI elements are updated at a lower rate.


```python
PARTIAL_RENDERINGPARTIAL_RENDERINGPARTIAL_RENDERING === 11
```

Partial rendering, where the simulation cameras and UI elements are updated.


```python
FULL_RENDERINGFULL_RENDERINGFULL_RENDERING === 22
```

Full rendering, where all the simulation viewports, cameras and UI elements are updated.


```python
__new____new____new__((valuevaluevalue))
```


```python
__init____init____init__((cfgcfgcfg::: SimulationCfg | NoneSimulationCfgSimulationCfg ||| NoneNone === NoneNoneNone))[source][source][source]
```

Creates a simulation context to control the simulator.


**Parameters:**
 — cfg – The configuration of the simulation. Defaults to None, in which case the default configuration is used.


```python
propertypropertyproperty devicedevicedevice::: strstr
```

Device used by the simulation.


> **Note** In Omniverse, it is possible to configure multiple GPUs for rendering, while physics engine operates on a single GPU. This function returns the device that is used for physics simulation.


```python
has_guihas_guihas_gui(()) → bool→→ boolboolbool[source][source][source]
```

Returns whether the simulation has a GUI enabled.


True if the simulation has a GUI enabled either locally or live-streamed.


```python
has_rtx_sensorshas_rtx_sensorshas_rtx_sensors(()) → bool→→ boolboolbool[source][source][source]
```

Returns whether the simulation has any RTX-rendering related sensors.


This function returns the value of the simulation parameter "/isaaclab/render/rtx_sensors". The parameter is set to True when instances of RTX-related sensors (cameras or LiDARs) are created using Isaac Lab’s sensor classes.


True if the simulation has RTX sensors (such as USD Cameras or LiDARs).


For more information, please check NVIDIA RTX documentationNVIDIA RTX documentation.


```python
is_fabric_enabledis_fabric_enabledis_fabric_enabled(()) → bool→→ boolboolbool[source][source][source]
```

Returns whether the fabric interface is enabled.


When fabric interface is enabled, USD read/write operations are disabled. Instead all applications read and write the simulation state directly from the fabric interface. This reduces a lot of overhead that occurs during USD read/write operations.


For more information, please check Fabric documentationFabric documentation.


```python
get_versionget_versionget_version(()) → tuple[int, int, int]→→ tuple[int, int, int]tupletuple[[[intint,,, intint,,, intint]]][source][source][source]
```

Returns the version of the simulator.


The returned tuple contains the following information:


- Major version: This is the year of the release (e.g. 2022).

- Minor version: This is the half-year of the release (e.g. 1 or 2).

- Patch version: This is the patch number of the release (e.g. 0).


> **Attention** This function is deprecated and will be removed in the future. We recommend using isaaclab.utils.version.get_isaac_sim_version()isaaclab.utils.version.get_isaac_sim_version() instead of this function.


**Returns:**
 — A tuple containing the major, minor, and patch versions.


Example


>>> sim = SimulationContext() >>> sim.get_version() (2022, 1, 0)


```python
set_camera_viewset_camera_viewset_camera_view((eyeeyeeye::: tuple[float, float, float]tupletuple[[[floatfloat,,, floatfloat,,, floatfloat]]], targettargettarget::: tuple[float, float, float]tupletuple[[[floatfloat,,, floatfloat,,, floatfloat]]], camera_prim_pathcamera_prim_pathcamera_prim_path::: strstrstr === '/OmniverseKit_Persp''/OmniverseKit_Persp''/OmniverseKit_Persp'))[source][source][source]
```

Set the location and target of the viewport camera in the stage.


> **Note** This is a wrapper around the \(isaacsim.core.utils.viewports.set_camera_view\) function. It is provided here for convenience to reduce the amount of imports needed.


**Parameters:**
 — eye – The location of the camera eye. target – The location of the camera target. camera_prim_path – The path to the camera primitive in the stage. Defaults to “/OmniverseKit_Persp”.


```python
set_render_modeset_render_modeset_render_mode((modemodemode::: RenderModeRenderModeRenderMode))[source][source][source]
```

Change the current render mode of the simulation.


Please see RenderModeRenderMode for more information on the different render modes.


> **Note** When no GUI is available (locally or livestreamed), we do not need to choose whether the viewport needs to render or not (since there is no GUI). Thus, in this case, calling the function will not change the render mode.


**Parameters:**
 — mode (RenderModeRenderMode) – The rendering mode. If different than SimulationContext’s rendering mode, mode. (SimulationContext's mode is changed to the new)


**Raises:**
 — ValueErrorValueError – If the input mode is not supported.


```python
set_settingset_settingset_setting((namenamename::: strstrstr, valuevaluevalue::: AnyAnyAny))[source][source][source]
```

Set simulation settings using the Carbonite SDK.


> **Note** If the input setting name does not exist, it will be created. If it does exist, the value will be overwritten. Please make sure to use the correct setting name. To understand the settings interface, please refer to the Carbonite SDKCarbonite SDK documentation.


**Parameters:**
 — name – The name of the setting. value – The value of the setting.


```python
get_settingget_settingget_setting((namenamename::: strstrstr)) → Any→→ AnyAnyAny[source][source][source]
```

Read the simulation setting using the Carbonite SDK.


**Parameters:**
 — name – The name of the setting.


**Returns:**
 — The value of the setting.


```python
get_initial_stageget_initial_stageget_initial_stage(()) → pxr.Usd.Stage→→ pxr.Usd.Stagepxr.Usd.Stagepxr.Usd.Stage[source][source][source]
```

Returns stage handle used during scene creation.


**Returns:**
 — The stage used during scene creation.


```python
forwardforwardforward(()) → None→→ NoneNoneNone[source][source][source]
```

Updates articulation kinematics and fabric for rendering.


```python
stepstepstep((renderrenderrender::: boolboolbool === TrueTrueTrue))[source][source][source]
```

Steps the simulation.


> **Note** This function blocks if the timeline is paused. It only returns when the timeline is playing.


**Parameters:**
 — render – Whether to render the scene after stepping the physics simulation. If set to False, the scene is not rendered and only the physics simulation is stepped.


```python
renderrenderrender((modemodemode::: RenderMode | NoneRenderModeRenderMode ||| NoneNone === NoneNoneNone))[source][source][source]
```

Refreshes the rendering components including UI elements and view-ports depending on the render mode.


This function is used to refresh the rendering components of the simulation. This includes updating the view-ports, UI elements, and other extensions (besides physics simulation) that are running in the background. The rendering components are refreshed based on the render mode.


Please see RenderModeRenderMode for more information on the different render modes.


**Parameters:**
 — mode – The rendering mode. Defaults to None, in which case the current rendering mode is used.


## Simulation Configuration


```python
classclassclass isaaclab.sim.isaaclab.sim.isaaclab.sim.SimulationCfgSimulationCfgSimulationCfg[source][source][source]
```

Bases: objectobject


Configuration for simulation physics.


Attributes:


physics_prim_pathphysics_prim_path The prim path where the USD PhysicsScene is created. devicedevice The device to run the simulation on. dtdt The physics simulation time-step (in seconds). render_intervalrender_interval The number of physics simulation steps per rendering step. gravitygravity The gravity vector (in m/s^2). enable_scene_query_supportenable_scene_query_support Enable/disable scene query support for collision shapes. use_fabricuse_fabric Enable/disable reading of physics buffers directly. physxphysx PhysX solver settings. physics_materialphysics_material Default physics material settings for rigid bodies. renderrender Render settings. create_stage_in_memorycreate_stage_in_memory If stage is first created in memory. logging_levellogging_level The logging level. save_logs_to_filesave_logs_to_file Save logs to a file. log_dirlog_dir The directory to save the logs to.


```python
physics_prim_pathphysics_prim_pathphysics_prim_path::: strstr
```

The prim path where the USD PhysicsScene is created. Default is “/physicsScene”.


```python
devicedevicedevice::: strstr
```

The device to run the simulation on. Default is "cuda:0".


Valid options are:


- `"cpu"`: Use CPU.

- `"cuda"`: Use GPU, where the device ID is inferred from [AppLauncher](isaaclab.app.html#isaaclab.app.AppLauncher)’s config.

- `"cuda:N"`: Use GPU, where N is the device ID. For example, “cuda:0”.


```python
dtdtdt::: floatfloat
```

The physics simulation time-step (in seconds). Default is 0.0167 seconds.


```python
render_intervalrender_intervalrender_interval::: intint
```

The number of physics simulation steps per rendering step. Default is 1.


```python
gravitygravitygravity::: tupletuple[[[floatfloat,,, floatfloat,,, floatfloat]]]
```

The gravity vector (in m/s^2). Default is (0.0, 0.0, -9.81).


If set to (0.0, 0.0, 0.0), gravity is disabled.


```python
enable_scene_query_supportenable_scene_query_supportenable_scene_query_support::: boolbool
```

Enable/disable scene query support for collision shapes. Default is False.


This flag allows performing collision queries (raycasts, sweeps, and overlaps) on actors and attached shapes in the scene. This is useful for implementing custom collision detection logic outside of the physics engine.


If set to False, the physics engine does not create the scene query manager and the scene query functionality will not be available. However, this provides some performance speed-up.


> **Note** This flag is overridden to True inside the SimulationContextSimulationContext class when running the simulation with the GUI enabled. This is to allow certain GUI features to work properly.


```python
use_fabricuse_fabricuse_fabric::: boolbool
```

Enable/disable reading of physics buffers directly. Default is True.


When running the simulation, updates in the states in the scene is normally synchronized with USD. This leads to an overhead in reading the data and does not scale well with massive parallelization. This flag allows disabling the synchronization and reading the data directly from the physics buffers.


It is recommended to set this flag to TrueTrue when running the simulation with a large number of primitives in the scene.


> **Note** When enabled, the GUI will not update the physics parameters in real-time. To enable real-time updates, please set this flag to FalseFalse. When using GPU simulation, it is required to enable Fabric to visualize updates in the renderer. Transform updates are propagated to the renderer through Fabric. If Fabric is disabled with GPU simulation, the renderer will not be able to render any updates in the simulation, although simulation will still be running under the hood.


```python
physxphysxphysx::: PhysxCfgPhysxCfg
```

PhysX solver settings. Default is PhysxCfg().


```python
physics_materialphysics_materialphysics_material::: RigidBodyMaterialCfgRigidBodyMaterialCfg
```

Default physics material settings for rigid bodies. Default is RigidBodyMaterialCfg().


The physics engine defaults to this physics material for all the rigid body prims that do not have any physics material specified on them.


The material is created at the path: {physics_prim_path}/defaultMaterial.


```python
renderrenderrender::: RenderCfgRenderCfg
```

Render settings. Default is RenderCfg().


```python
create_stage_in_memorycreate_stage_in_memorycreate_stage_in_memory::: boolbool
```

If stage is first created in memory. Default is False.


Creating the stage in memory can reduce start-up time.


```python
logging_levellogging_levellogging_level::: LiteralLiteral[[['DEBUG''DEBUG''DEBUG',,, 'INFO''INFO''INFO',,, 'WARNING''WARNING''WARNING',,, 'ERROR''ERROR''ERROR',,, 'CRITICAL''CRITICAL''CRITICAL']]]
```

The logging level. Default is “WARNING”.


```python
save_logs_to_filesave_logs_to_filesave_logs_to_file::: boolbool
```

Save logs to a file. Default is True.


```python
log_dirlog_dirlog_dir::: strstr ||| NoneNone
```

The directory to save the logs to. Default is None.


If save_logs_to_filesave_logs_to_file is True, the logs will be saved to the directory specified by log_dirlog_dir. If None, the logs will be saved to the temp directory.


```python
classclassclass isaaclab.sim.isaaclab.sim.isaaclab.sim.PhysxCfgPhysxCfgPhysxCfg[source][source][source]
```

Bases: objectobject


Configuration for PhysX solver-related parameters.


These parameters are used to configure the PhysX solver. For more information, see the PhysX 5 SDK documentationPhysX 5 SDK documentation.


PhysX 5 supports GPU-accelerated physics simulation. This is enabled by default, but can be disabled by setting the devicedevice to cpu in SimulationCfgSimulationCfg. Unlike CPU PhysX, the GPU simulation feature is unable to dynamically grow all the buffers. Therefore, it is necessary to provide a reasonable estimate of the buffer sizes for GPU features. If insufficient buffer sizes are provided, the simulation will fail with errors and lead to adverse behaviors. The buffer sizes can be adjusted through the gpu_* parameters.


Attributes:


solver_typesolver_type The type of solver to use.Default is 1 (TGS). solve_articulation_contact_lastsolve_articulation_contact_last Changes the ordering inside the articulation solver. min_position_iteration_countmin_position_iteration_count Minimum number of solver position iterations (rigid bodies, cloth, particles etc.). max_position_iteration_countmax_position_iteration_count Maximum number of solver position iterations (rigid bodies, cloth, particles etc.). min_velocity_iteration_countmin_velocity_iteration_count Minimum number of solver velocity iterations (rigid bodies, cloth, particles etc.). max_velocity_iteration_countmax_velocity_iteration_count Maximum number of solver velocity iterations (rigid bodies, cloth, particles etc.). enable_ccdenable_ccd Enable a second broad-phase pass that makes it possible to prevent objects from tunneling through each other. enable_stabilizationenable_stabilization Enable/disable additional stabilization pass in solver. enable_external_forces_every_iterationenable_external_forces_every_iteration Enable/disable external forces every position iteration in the TGS solver. enable_enhanced_determinismenable_enhanced_determinism Enable/disable improved determinism at the expense of performance. bounce_threshold_velocitybounce_threshold_velocity Relative velocity threshold for contacts to bounce (in m/s). friction_offset_thresholdfriction_offset_threshold Threshold for contact point to experience friction force (in m). friction_correlation_distancefriction_correlation_distance Distance threshold for merging contacts into a single friction anchor point (in m). gpu_max_rigid_contact_countgpu_max_rigid_contact_count Size of rigid contact stream buffer allocated in pinned host memory. gpu_max_rigid_patch_countgpu_max_rigid_patch_count Size of the rigid contact patch stream buffer allocated in pinned host memory. gpu_found_lost_pairs_capacitygpu_found_lost_pairs_capacity Capacity of found and lost buffers allocated in GPU global memory. gpu_found_lost_aggregate_pairs_capacitygpu_found_lost_aggregate_pairs_capacity Capacity of found and lost buffers in aggregate system allocated in GPU global memory. gpu_total_aggregate_pairs_capacitygpu_total_aggregate_pairs_capacity Capacity of total number of aggregate pairs allocated in GPU global memory. gpu_collision_stack_sizegpu_collision_stack_size Size of the collision stack buffer allocated in pinned host memory. gpu_heap_capacitygpu_heap_capacity Initial capacity of the GPU and pinned host memory heaps. gpu_temp_buffer_capacitygpu_temp_buffer_capacity Capacity of temp buffer allocated in pinned host memory. gpu_max_num_partitionsgpu_max_num_partitions Limitation for the partitions in the GPU dynamics pipeline. gpu_max_soft_body_contactsgpu_max_soft_body_contacts Size of soft body contacts stream buffer allocated in pinned host memory. gpu_max_particle_contactsgpu_max_particle_contacts Size of particle contacts stream buffer allocated in pinned host memory.


```python
solver_typesolver_typesolver_type::: LiteralLiteral[[[000,,, 111]]]
```

The type of solver to use.Default is 1 (TGS).


Available solvers:


- `0`: PGS (Projective Gauss-Seidel)

- `1`: TGS (Temporal Gauss-Seidel)


```python
solve_articulation_contact_lastsolve_articulation_contact_lastsolve_articulation_contact_last::: boolbool
```

Changes the ordering inside the articulation solver. Default is False.


PhysX employs a strict ordering for handling constraints in an articulation. The outcome of each constraint resolution modifies the joint and associated link speeds. However, the default ordering may not be ideal for gripping scenarios because the solver favours the constraint types that are resolved last. This is particularly true of stiff constraint systems that are hard to resolve without resorting to vanishingly small simulation timesteps.


With dynamic contact resolution being such an important part of gripping, it may make more sense to solve dynamic contact towards the end of the solver rather than at the beginning. This parameter modifies the default ordering to enable this change.


For more information, please check herehere.


Added in version v2.3: This parameter is only available with Isaac Sim 5.1.


```python
min_position_iteration_countmin_position_iteration_countmin_position_iteration_count::: intint
```

Minimum number of solver position iterations (rigid bodies, cloth, particles etc.). Default is 1.


> **Note** Each physics actor in Omniverse specifies its own solver iteration count. The solver takes the number of iterations specified by the actor with the highest iteration and clamps it to the range [min_position_iteration_count, max_position_iteration_count].


```python
max_position_iteration_countmax_position_iteration_countmax_position_iteration_count::: intint
```

Maximum number of solver position iterations (rigid bodies, cloth, particles etc.). Default is 255.


> **Note** Each physics actor in Omniverse specifies its own solver iteration count. The solver takes the number of iterations specified by the actor with the highest iteration and clamps it to the range [min_position_iteration_count, max_position_iteration_count].


```python
min_velocity_iteration_countmin_velocity_iteration_countmin_velocity_iteration_count::: intint
```

Minimum number of solver velocity iterations (rigid bodies, cloth, particles etc.). Default is 0.


> **Note** Each physics actor in Omniverse specifies its own solver iteration count. The solver takes the number of iterations specified by the actor with the highest iteration and clamps it to the range [min_velocity_iteration_count, max_velocity_iteration_count].


```python
max_velocity_iteration_countmax_velocity_iteration_countmax_velocity_iteration_count::: intint
```

Maximum number of solver velocity iterations (rigid bodies, cloth, particles etc.). Default is 255.


> **Note** Each physics actor in Omniverse specifies its own solver iteration count. The solver takes the number of iterations specified by the actor with the highest iteration and clamps it to the range [min_velocity_iteration_count, max_velocity_iteration_count].


```python
enable_ccdenable_ccdenable_ccd::: boolbool
```

Enable a second broad-phase pass that makes it possible to prevent objects from tunneling through each other. Default is False.


```python
enable_stabilizationenable_stabilizationenable_stabilization::: boolbool
```

Enable/disable additional stabilization pass in solver. Default is False.


> **Note** We recommend setting this flag to true only when the simulation step size is large (i.e., less than 30 Hz or more than 0.0333 seconds).


> **Warning** Enabling this flag may lead to incorrect contact forces report from the contact sensor.


```python
enable_external_forces_every_iterationenable_external_forces_every_iterationenable_external_forces_every_iteration::: boolbool
```

Enable/disable external forces every position iteration in the TGS solver. Default is False.


When using the TGS solver (solver_typesolver_type is 1), this flag allows enabling external forces every solver position iteration. This can help improve the accuracy of velocity updates. Consider enabling this flag if the velocities generated by the simulation are noisy. Increasing the number of velocity iterations, together with this flag, can help improve the accuracy of velocity updates.


> **Note** This flag is ignored when using the PGS solver (solver_typesolver_type is 0).


```python
enable_enhanced_determinismenable_enhanced_determinismenable_enhanced_determinism::: boolbool
```

Enable/disable improved determinism at the expense of performance. Defaults to False.


For more information on PhysX determinism, please check herehere.


```python
bounce_threshold_velocitybounce_threshold_velocitybounce_threshold_velocity::: floatfloat
```

Relative velocity threshold for contacts to bounce (in m/s). Default is 0.5 m/s.


```python
friction_offset_thresholdfriction_offset_thresholdfriction_offset_threshold::: floatfloat
```

Threshold for contact point to experience friction force (in m). Default is 0.04 m.


```python
friction_correlation_distancefriction_correlation_distancefriction_correlation_distance::: floatfloat
```

Distance threshold for merging contacts into a single friction anchor point (in m). Default is 0.025 m.


```python
gpu_max_rigid_contact_countgpu_max_rigid_contact_countgpu_max_rigid_contact_count::: intint
```

Size of rigid contact stream buffer allocated in pinned host memory. Default is 2 ** 23.


```python
gpu_max_rigid_patch_countgpu_max_rigid_patch_countgpu_max_rigid_patch_count::: intint
```

Size of the rigid contact patch stream buffer allocated in pinned host memory. Default is 5 * 2 ** 15.


```python
gpu_found_lost_pairs_capacitygpu_found_lost_pairs_capacitygpu_found_lost_pairs_capacity::: intint
```

Capacity of found and lost buffers allocated in GPU global memory. Default is 2 ** 21.


This is used for the found/lost pair reports in the BP.


```python
gpu_found_lost_aggregate_pairs_capacitygpu_found_lost_aggregate_pairs_capacitygpu_found_lost_aggregate_pairs_capacity::: intint
```

Capacity of found and lost buffers in aggregate system allocated in GPU global memory. Default is 2 ** 25.


This is used for the found/lost pair reports in AABB manager.


```python
gpu_total_aggregate_pairs_capacitygpu_total_aggregate_pairs_capacitygpu_total_aggregate_pairs_capacity::: intint
```

Capacity of total number of aggregate pairs allocated in GPU global memory. Default is 2 ** 21.


```python
gpu_collision_stack_sizegpu_collision_stack_sizegpu_collision_stack_size::: intint
```

Size of the collision stack buffer allocated in pinned host memory. Default is 2 ** 26.


```python
gpu_heap_capacitygpu_heap_capacitygpu_heap_capacity::: intint
```

Initial capacity of the GPU and pinned host memory heaps. Additional memory will be allocated if more memory is required. Default is 2 ** 26.


```python
gpu_temp_buffer_capacitygpu_temp_buffer_capacitygpu_temp_buffer_capacity::: intint
```

Capacity of temp buffer allocated in pinned host memory. Default is 2 ** 24.


```python
gpu_max_num_partitionsgpu_max_num_partitionsgpu_max_num_partitions::: intint
```

Limitation for the partitions in the GPU dynamics pipeline. Default is 8.


This variable must be power of 2. A value greater than 32 is currently not supported. Range: (1, 32)


```python
gpu_max_soft_body_contactsgpu_max_soft_body_contactsgpu_max_soft_body_contacts::: intint
```

Size of soft body contacts stream buffer allocated in pinned host memory. Default is 2 ** 20.


```python
gpu_max_particle_contactsgpu_max_particle_contactsgpu_max_particle_contacts::: intint
```

Size of particle contacts stream buffer allocated in pinned host memory. Default is 2 ** 20.


```python
classclassclass isaaclab.sim.isaaclab.sim.isaaclab.sim.RenderCfgRenderCfgRenderCfg[source][source][source]
```

Bases: objectobject


Configuration for Omniverse RTX Renderer.


These parameters are used to configure the Omniverse RTX Renderer.


The defaults for IsaacLab are set in the experience files:


- `apps/isaaclab.python.rendering.kit`: Setting used when running the simulation with the GUI enabled.

- `apps/isaaclab.python.headless.rendering.kit`: Setting used when running the simulation in headless mode.


Setting any value here will override the defaults of the experience files.


For more information, see the Omniverse RTX Renderer documentationOmniverse RTX Renderer documentation.


Attributes:


enable_translucencyenable_translucency Enables translucency for specular transmissive surfaces such as glass at the cost of some performance. enable_reflectionsenable_reflections Enables reflections at the cost of some performance. enable_global_illuminationenable_global_illumination Enables Diffused Global Illumination at the cost of some performance. antialiasing_modeantialiasing_mode Selects the anti-aliasing mode to use. enable_dlssgenable_dlssg "Enables the use of DLSS-G. enable_dl_denoiserenable_dl_denoiser Enables the use of a DL denoiser. dlss_modedlss_mode For DLSS anti-aliasing, selects the performance/quality tradeoff mode. enable_direct_lightingenable_direct_lighting Enable direct light contributions from lights. samples_per_pixelsamples_per_pixel Defines the Direct Lighting samples per pixel. enable_shadowsenable_shadows Enables shadows at the cost of performance. enable_ambient_occlusionenable_ambient_occlusion Enables ambient occlusion at the cost of some performance. dome_light_upper_lower_strategydome_light_upper_lower_strategy Selects how to sample the Dome Light. carb_settingscarb_settings A general dictionary for users to supply all carb rendering settings with native names. rendering_moderendering_mode The rendering mode.


```python
enable_translucencyenable_translucencyenable_translucency::: boolbool ||| NoneNone
```

Enables translucency for specular transmissive surfaces such as glass at the cost of some performance. Default is False.


This is set by the variable: /rtx/translucency/enabled.


```python
enable_reflectionsenable_reflectionsenable_reflections::: boolbool ||| NoneNone
```

Enables reflections at the cost of some performance. Default is False.


This is set by the variable: /rtx/reflections/enabled.


```python
enable_global_illuminationenable_global_illuminationenable_global_illumination::: boolbool ||| NoneNone
```

Enables Diffused Global Illumination at the cost of some performance. Default is False.


This is set by the variable: /rtx/indirectDiffuse/enabled.


```python
antialiasing_modeantialiasing_modeantialiasing_mode::: LiteralLiteral[[['Off''Off''Off',,, 'FXAA''FXAA''FXAA',,, 'DLSS''DLSS''DLSS',,, 'TAA''TAA''TAA',,, 'DLAA''DLAA''DLAA']]] ||| NoneNone
```

Selects the anti-aliasing mode to use. Defaults to DLSS.


- **DLSS**: Boosts performance by using AI to output higher resolution frames from a lower resolution input. DLSS samples multiple lower resolution images and uses motion data and feedback from prior frames to reconstruct native quality images.

- **DLAA**: Provides higher image quality with an AI-based anti-aliasing technique. DLAA uses the same Super Resolution technology developed for DLSS, reconstructing a native resolution image to maximize image quality.


This is set by the variable: /rtx/post/dlss/execMode.


```python
enable_dlssgenable_dlssgenable_dlssg::: boolbool ||| NoneNone
```

“Enables the use of DLSS-G. Default is False.


DLSS Frame Generation boosts performance by using AI to generate more frames. DLSS analyzes sequential frames and motion data to create additional high quality frames.


> **Note** This feature requires an Ada Lovelace architecture GPU. Enabling this feature also enables additional thread-related activities, which can hurt performance.


This is set by the variable: /rtx-transient/dlssg/enabled.


```python
enable_dl_denoiserenable_dl_denoiserenable_dl_denoiser::: boolbool ||| NoneNone
```

Enables the use of a DL denoiser.


The DL denoiser can help improve the quality of renders, but comes at a cost of performance.


This is set by the variable: /rtx-transient/dldenoiser/enabled.


```python
dlss_modedlss_modedlss_mode::: LiteralLiteral[[[000,,, 111,,, 222,,, 333]]] ||| NoneNone
```

For DLSS anti-aliasing, selects the performance/quality tradeoff mode. Default is 0.


Valid values are:


- 0 (Performance)

- 1 (Balanced)

- 2 (Quality)

- 3 (Auto)


This is set by the variable: /rtx/post/dlss/execMode.


```python
enable_direct_lightingenable_direct_lightingenable_direct_lighting::: boolbool ||| NoneNone
```

Enable direct light contributions from lights. Default is False.


This is set by the variable: /rtx/directLighting/enabled.


```python
samples_per_pixelsamples_per_pixelsamples_per_pixel::: intint ||| NoneNone
```

Defines the Direct Lighting samples per pixel. Default is 1.


A higher value increases the direct lighting quality at the cost of performance.


This is set by the variable: /rtx/directLighting/sampledLighting/samplesPerPixel.


```python
enable_shadowsenable_shadowsenable_shadows::: boolbool ||| NoneNone
```

Enables shadows at the cost of performance. Defaults to True.


When disabled, lights will not cast shadows.


This is set by the variable: /rtx/shadows/enabled.


```python
enable_ambient_occlusionenable_ambient_occlusionenable_ambient_occlusion::: boolbool ||| NoneNone
```

Enables ambient occlusion at the cost of some performance. Default is False.


This is set by the variable: /rtx/ambientOcclusion/enabled.


```python
dome_light_upper_lower_strategydome_light_upper_lower_strategydome_light_upper_lower_strategy::: LiteralLiteral[[[000,,, 333,,, 444]]] ||| NoneNone
```

Selects how to sample the Dome Light. Default is 0. For more information, refer to the documentationdocumentation.


Valid values are:


- 0: **Image-Based Lighting (IBL)** - Most accurate even for high-frequency Dome Light textures. Can introduce sampling artifacts in real-time mode.

- 3: **Limited Image-Based Lighting** - Only sampled for reflection and refraction. Fastest, but least accurate. Good for cases where the Dome Light contributes less than other light sources.

- 4: **Approximated Image-Based Lighting** - Fast and artifacts-free sampling in real-time mode but only works well with a low-frequency texture (e.g., a sky with no sun disc where the sun is instead a separate Distant Light). Requires enabling Direct Lighting denoiser.


This is set by the variable: /rtx/domeLight/upperLowerStrategy.


```python
carb_settingscarb_settingscarb_settings::: dictdict[[[strstr,,, AnyAny]]] ||| NoneNone
```

A general dictionary for users to supply all carb rendering settings with native names.


The keys of the dictionary can be formatted like a carb setting, .kit file setting, or python variable. For instance, a key value pair can be:


- `/rtx/translucency/enabled: False` (carb)

- `rtx.translucency.enabled: False` (.kit)

- `rtx_translucency_enabled: False` (python)


```python
rendering_moderendering_moderendering_mode::: LiteralLiteral[[['performance''performance''performance',,, 'balanced''balanced''balanced',,, 'quality''quality''quality']]] ||| NoneNone
```

The rendering mode.


This behaves the same as the passing the CLI arg --rendering_mode to an executable script.


## Simulation Context Builder


```python
simulation_context.simulation_context.simulation_context.build_simulation_contextbuild_simulation_contextbuild_simulation_context((gravity_enabledgravity_enabledgravity_enabled::: boolboolbool === TrueTrueTrue, devicedevicedevice::: strstrstr === 'cuda:0''cuda:0''cuda:0', dtdtdt::: floatfloatfloat === 0.010.010.01, sim_cfgsim_cfgsim_cfg::: SimulationCfg | NoneSimulationCfgSimulationCfg ||| NoneNone === NoneNoneNone, add_ground_planeadd_ground_planeadd_ground_plane::: boolboolbool === FalseFalseFalse, add_lightingadd_lightingadd_lighting::: boolboolbool === FalseFalseFalse, auto_add_lightingauto_add_lightingauto_add_lighting::: boolboolbool === FalseFalseFalse)) → Iterator[SimulationContext]→→ Iterator[SimulationContext]IteratorIterator[[[SimulationContextSimulationContext]]]
```

Context manager to build a simulation context with the provided settings.


This function facilitates the creation of a simulation context and provides flexibility in configuring various aspects of the simulation, such as time step, gravity, device, and scene elements like ground plane and lighting.


If sim_cfg is None, then an instance of SimulationCfgSimulationCfg is created with default settings, with parameters overwritten based on arguments to the function.


An example usage of the context manager function:


with build_simulation_context() as sim: # Design the scene # Play the simulation sim.reset() while sim.is_playing(): sim.step()


**Parameters:**
 — create_new_stage – Whether to create a new stage. Defaults to True. gravity_enabled – Whether to enable gravity in the simulation. Defaults to True. device – Device to run the simulation on. Defaults to “cuda:0”. dt – Time step for the simulation: Defaults to 0.01. sim_cfg – isaaclab.sim.SimulationCfgisaaclab.sim.SimulationCfg to use for the simulation. Defaults to None. add_ground_plane – Whether to add a ground plane to the simulation. Defaults to False. add_lighting – Whether to add a dome light to the simulation. Defaults to False. auto_add_lighting – Whether to automatically add a dome light to the simulation if the simulation has a GUI. Defaults to False. This is useful for debugging tests in the GUI.


**Yields:**
 — The simulation context to use for the simulation.


