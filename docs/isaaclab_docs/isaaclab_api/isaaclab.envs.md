# isaaclab.envs


# isaaclab.envs


Sub-package for environment definitions.


Environments define the interface between the agent and the simulation.
In the simplest case, the environment provides the agent with the current
observations and executes the actions provided by the agent. However, the
environment can also provide additional information such as the current
reward, done flag, and information about the current episode.


There are two types of environment designing workflows:


- **Manager-based**: The environment is decomposed into individual components (or managers) for different aspects (such as computing observations, applying actions, and applying randomization. The users mainly configure the managers and the environment coordinates the managers and calls their functions.

- **Direct**: The user implements all the necessary functionality directly into a single class directly without the need for additional managers.


Based on these workflows, there are the following environment classes for single and multi-agent RL:


**
Single-Agent RL:
**


- [ManagerBasedEnv](#isaaclab.envs.ManagerBasedEnv): The manager-based workflow base environment which only provides the agent with the current observations and executes the actions provided by the agent.

- [ManagerBasedRLEnv](#isaaclab.envs.ManagerBasedRLEnv): The manager-based workflow RL task environment which besides the functionality of the base environment also provides additional Markov Decision Process (MDP) related information such as the current reward, done flag, and information.

- [DirectRLEnv](#isaaclab.envs.DirectRLEnv): The direct workflow RL task environment which provides implementations for implementing scene setup, computing dones, performing resets, and computing reward and observation.


**
Multi-Agent RL (MARL):
**


- [DirectMARLEnv](#isaaclab.envs.DirectMARLEnv): The direct workflow MARL task environment which provides implementations for implementing scene setup, computing dones, performing resets, and computing reward and observation.


For more information about the workflow design patterns, see the
[Task Design Workflows](https://docs.isaacsim.omniverse.nvidia.com/latest/introduction/workflows.html)
 section.


Submodules


| mdpmdp | Sub-module with implementation of manager terms. |

|---|---|

| uiui | Sub-module providing UI window implementation for environments. |


Classes


| ManagerBasedEnvManagerBasedEnv | The base environment encapsulates the simulation scene and the environment managers for the manager-based workflow. |

|---|---|

| ManagerBasedEnvCfgManagerBasedEnvCfg | Base configuration of the environment. |

| ManagerBasedRLEnvManagerBasedRLEnv | The superclass for the manager-based workflow reinforcement learning-based environments. |

| ManagerBasedRLEnvCfgManagerBasedRLEnvCfg | Configuration for a reinforcement learning environment with the manager-based workflow. |

| DirectRLEnvDirectRLEnv | The superclass for the direct workflow to design environments. |

| DirectRLEnvCfgDirectRLEnvCfg | Configuration for an RL environment defined with the direct workflow. |

| DirectMARLEnvDirectMARLEnv | The superclass for the direct workflow to design multi-agent environments. |

| DirectMARLEnvCfgDirectMARLEnvCfg | Configuration for a MARL environment defined with the direct workflow. |

| ManagerBasedRLMimicEnvManagerBasedRLMimicEnv | The superclass for the Isaac Lab Mimic environments. |

| MimicEnvCfgMimicEnvCfg | Configuration class for the Mimic environment integration. |

| SubTaskConfigSubTaskConfig | Configuration settings for specifying subtasks used in Mimic environments. |

| SubTaskConstraintConfigSubTaskConstraintConfig | Configuration settings for specifying subtask constraints used in multi-eef Mimic environments. |

| ViewerCfgViewerCfg | Configuration of the scene viewport camera. |


## Manager Based Environment


```python
classclassclass isaaclab.envs.isaaclab.envs.isaaclab.envs.ManagerBasedEnvManagerBasedEnvManagerBasedEnv[source][source][source]
```

The base environment encapsulates the simulation scene and the environment managers for the manager-based workflow.


While a simulation scene or world comprises of different components such as the robots, objects, and sensors (cameras, lidars, etc.), the environment is a higher level abstraction that provides an interface for interacting with the simulation. The environment is comprised of the following components:


- **Scene**: The scene manager that creates and manages the virtual world in which the robot operates. This includes defining the robot, static and dynamic objects, sensors, etc.

- **Observation Manager**: The observation manager that generates observations from the current simulation state and the data gathered from the sensors. These observations may include privileged information that is not available to the robot in the real world. Additionally, user-defined terms can be added to process the observations and generate custom observations. For example, using a network to embed high-dimensional observations into a lower-dimensional space.

- **Action Manager**: The action manager that processes the raw actions sent to the environment and converts them to low-level commands that are sent to the simulation. It can be configured to accept raw actions at different levels of abstraction. For example, in case of a robotic arm, the raw actions can be joint torques, joint positions, or end-effector poses. Similarly for a mobile base, it can be the joint torques, or the desired velocity of the floating base.

- **Event Manager**: The event manager orchestrates operations triggered based on simulation events. This includes resetting the scene to a default state, applying random pushes to the robot at different intervals of time, or randomizing properties such as mass and friction coefficients. This is useful for training and evaluating the robot in a variety of scenarios.

- **Recorder Manager**: The recorder manager that handles recording data produced during different steps in the simulation. This includes recording in the beginning and end of a reset and a step. The recorded data is distinguished per episode, per environment and can be exported through a dataset file handler to a file.


The environment provides a unified interface for interacting with the simulation. However, it does not include task-specific quantities such as the reward function, or the termination conditions. These quantities are often specific to defining Markov Decision Processes (MDPs) while the base environment is agnostic to the MDP definition.


The environment steps forward in time at a fixed time-step. The physics simulation is decimated at a lower time-step. This is to ensure that the simulation is stable. These two time-steps can be configured independently using the ManagerBasedEnvCfg.decimationManagerBasedEnvCfg.decimation (number of simulation steps per environment step) and the ManagerBasedEnvCfg.sim.dt (physics time-step) parameters. Based on these parameters, the environment time-step is computed as the product of the two. The two time-steps can be obtained by querying the physics_dtphysics_dt and the step_dtstep_dt properties respectively.


Methods:


__init____init__(cfg) Initialize the environment. export_IO_descriptorsexport_IO_descriptors([output_dir]) Export the IO descriptors for the environment. load_managersload_managers() Load the managers for the environment. setup_manager_visualizerssetup_manager_visualizers() Creates live visualizers for manager terms. resetreset([seed, env_ids, options]) Resets the specified environments and returns observations. reset_toreset_to(state, env_ids[, seed, is_relative]) Resets specified environments to provided states. stepstep(action) Execute one time-step of the environment's dynamics. seedseed([seed]) Set the seed for the environment. closeclose() Cleanup for the environment.


Attributes:


num_envsnum_envs The number of instances of the environment that are running. physics_dtphysics_dt The physics time-step (in s). step_dtstep_dt The environment stepping time-step (in s). devicedevice The device on which the environment is running. get_IO_descriptorsget_IO_descriptors Get the IO descriptors for the environment.


```python
__init____init____init__((cfgcfgcfg::: ManagerBasedEnvCfgManagerBasedEnvCfgManagerBasedEnvCfg))[source][source][source]
```

Initialize the environment.


**Parameters:**
 — cfg – The configuration object for the environment.


**Raises:**
 — RuntimeErrorRuntimeError – If a simulation context already exists. The environment must always create one since it configures the simulation context and controls the simulation.


```python
propertypropertyproperty num_envsnum_envsnum_envs::: intint
```

The number of instances of the environment that are running.


```python
propertypropertyproperty physics_dtphysics_dtphysics_dt::: floatfloat
```

The physics time-step (in s).


This is the lowest time-decimation at which the simulation is happening.


```python
propertypropertyproperty step_dtstep_dtstep_dt::: floatfloat
```

The environment stepping time-step (in s).


This is the time-step at which the environment steps forward.


```python
propertypropertyproperty devicedevicedevice
```

The device on which the environment is running.


```python
propertypropertyproperty get_IO_descriptorsget_IO_descriptorsget_IO_descriptors
```

Get the IO descriptors for the environment.


**Returns:**
 — A dictionary with keys as the group names and values as the IO descriptors.


```python
export_IO_descriptorsexport_IO_descriptorsexport_IO_descriptors((output_diroutput_diroutput_dir::: str | Nonestrstr ||| NoneNone === NoneNoneNone))[source][source][source]
```

Export the IO descriptors for the environment.


**Parameters:**
 — output_dir – The directory to export the IO descriptors to.


```python
load_managersload_managersload_managers(())[source][source][source]
```

Load the managers for the environment.


This function is responsible for creating the various managers (action, observation, events, etc.) for the environment. Since the managers require access to physics handles, they can only be created after the simulator is reset (i.e. played for the first time).


> **Note** In case of standalone application (when running simulator from Python), the function is called automatically when the class is initialized. However, in case of extension mode, the user must call this function manually after the simulator is reset. This is because the simulator is only reset when the user calls SimulationContext.reset_async() and it isn’t possible to call async functions in the constructor.


```python
setup_manager_visualizerssetup_manager_visualizerssetup_manager_visualizers(())[source][source][source]
```

Creates live visualizers for manager terms.


```python
resetresetreset((seedseedseed::: int | Noneintint ||| NoneNone === NoneNoneNone, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone, optionsoptionsoptions::: dict[str, Any] | Nonedictdict[[[strstr,,, AnyAny]]] ||| NoneNone === NoneNoneNone)) → tuple[Dict[str, torch.Tensor | Dict[str, torch.Tensor]], dict]→→ tuple[Dict[str, torch.Tensor | Dict[str, torch.Tensor]], dict]tupletuple[[[DictDict[[[strstr,,, torch.Tensortorch.Tensor ||| DictDict[[[strstr,,, torch.Tensortorch.Tensor]]]]]],,, dictdict]]][source][source][source]
```

Resets the specified environments and returns observations.


This function calls the _reset_idx() function to reset the specified environments. However, certain operations, such as procedural terrain generation, that happened during initialization are not repeated.


**Parameters:**
 — seed – The seed to use for randomization. Defaults to None, in which case the seed is not set. env_ids – The environment ids to reset. Defaults to None, in which case all environments are reset. options – Additional information to specify how the environment is reset. Defaults to None. Note This argument is used for compatibility with Gymnasium environment definition.


**Returns:**
 — A tuple containing the observations and extras.


```python
reset_toreset_toreset_to((statestatestate::: dict[str, dict[str, dict[str, torch.Tensor]]]dictdict[[[strstr,,, dictdict[[[strstr,,, dictdict[[[strstr,,, torch.Tensortorch.Tensor]]]]]]]]], env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone, seedseedseed::: int | Noneintint ||| NoneNone === NoneNoneNone, is_relativeis_relativeis_relative::: boolboolbool === FalseFalseFalse))[source][source][source]
```

Resets specified environments to provided states.


This function resets the environments to the provided states. The state is a dictionary containing the state of the scene entities. Please refer to InteractiveScene.get_state() for the format.


The function is different from the reset()reset() function as it resets the environments to specific states, instead of using the randomization events for resetting the environments.


**Parameters:**
 — state – The state to reset the specified environments to. Please refer to InteractiveScene.get_state() for the format. env_ids – The environment ids to reset. Defaults to None, in which case all environments are reset. seed – The seed to use for randomization. Defaults to None, in which case the seed is not set. is_relative – If set to True, the state is considered relative to the environment origins. Defaults to False.


```python
stepstepstep((actionactionaction::: torch.Tensortorch.Tensortorch.Tensor)) → tuple[Dict[str, torch.Tensor | Dict[str, torch.Tensor]], dict]→→ tuple[Dict[str, torch.Tensor | Dict[str, torch.Tensor]], dict]tupletuple[[[DictDict[[[strstr,,, torch.Tensortorch.Tensor ||| DictDict[[[strstr,,, torch.Tensortorch.Tensor]]]]]],,, dictdict]]][source][source][source]
```

Execute one time-step of the environment’s dynamics.


The environment steps forward at a fixed time-step, while the physics simulation is decimated at a lower time-step. This is to ensure that the simulation is stable. These two time-steps can be configured independently using the ManagerBasedEnvCfg.decimationManagerBasedEnvCfg.decimation (number of simulation steps per environment step) and the ManagerBasedEnvCfg.sim.dt (physics time-step). Based on these parameters, the environment time-step is computed as the product of the two.


**Parameters:**
 — action – The actions to apply on the environment. Shape is (num_envs, action_dim).


**Returns:**
 — A tuple containing the observations and extras.


```python
staticstaticstatic seedseedseed((seedseedseed::: intintint === -1-1-1)) → int→→ intintint[source][source][source]
```

Set the seed for the environment.


**Parameters:**
 — seed – The seed for random generator. Defaults to -1.


**Returns:**
 — The seed used for random generator.


```python
closecloseclose(())[source][source][source]
```

Cleanup for the environment.


```python
classclassclass isaaclab.envs.isaaclab.envs.isaaclab.envs.ManagerBasedEnvCfgManagerBasedEnvCfgManagerBasedEnvCfg[source][source][source]
```

Base configuration of the environment.


Attributes:


viewerviewer Viewer configuration. simsim Physics simulation configuration. seedseed The seed for the random number generator. decimationdecimation Number of control action updates @ sim dt per policy dt. scenescene Scene settings. recordersrecorders Recorder settings. observationsobservations Observation space settings. actionsactions Action space settings. eventsevents Event settings. rerender_on_resetrerender_on_reset Whether a render step is performed again after at least one environment has been reset. num_rerenders_on_resetnum_rerenders_on_reset Number of render steps to perform after reset. wait_for_textureswait_for_textures True to wait for assets to be loaded completely, False otherwise. xrxr Configuration for viewing and interacting with the environment through an XR device. teleop_devicesteleop_devices Configuration for teleoperation devices. export_io_descriptorsexport_io_descriptors Whether to export the IO descriptors for the environment. log_dirlog_dir Directory for logging experiment artifacts.


Classes:


ui_window_class_typeui_window_class_type alias of BaseEnvWindowBaseEnvWindow


```python
viewerviewerviewer::: ViewerCfgViewerCfg
```

Viewer configuration. Default is ViewerCfg().


```python
simsimsim::: SimulationCfgSimulationCfg
```

Physics simulation configuration. Default is SimulationCfg().


```python
ui_window_class_typeui_window_class_typeui_window_class_type
```

alias of BaseEnvWindowBaseEnvWindow


```python
seedseedseed::: intint ||| NoneNone
```

The seed for the random number generator. Defaults to None, in which case the seed is not set.


> **Note** The seed is set at the beginning of the environment initialization. This ensures that the environment creation is deterministic and behaves similarly across different runs.


```python
decimationdecimationdecimation::: intint
```

Number of control action updates @ sim dt per policy dt.


For instance, if the simulation dt is 0.01s and the policy dt is 0.1s, then the decimation is 10. This means that the control action is updated every 10 simulation steps.


```python
scenescenescene::: InteractiveSceneCfgInteractiveSceneCfg
```

Scene settings.


Please refer to the isaaclab.scene.InteractiveSceneCfgisaaclab.scene.InteractiveSceneCfg class for more details.


```python
recordersrecordersrecorders::: objectobject
```

Recorder settings. Defaults to recording nothing.


Please refer to the isaaclab.managers.RecorderManagerisaaclab.managers.RecorderManager class for more details.


```python
observationsobservationsobservations::: objectobject
```

Observation space settings.


Please refer to the isaaclab.managers.ObservationManagerisaaclab.managers.ObservationManager class for more details.


```python
actionsactionsactions::: objectobject
```

Action space settings.


Please refer to the isaaclab.managers.ActionManagerisaaclab.managers.ActionManager class for more details.


```python
eventseventsevents::: objectobject
```

Event settings. Defaults to the basic configuration that resets the scene to its default state.


Please refer to the isaaclab.managers.EventManagerisaaclab.managers.EventManager class for more details.


```python
rerender_on_resetrerender_on_resetrerender_on_reset::: boolbool
```

Whether a render step is performed again after at least one environment has been reset. Defaults to False, which means no render step will be performed after reset.


- When this is False, data collected from sensors after performing reset will be stale and will not reflect the latest states in simulation caused by the reset.

- When this is True, an extra render step will be performed to update the sensor data to reflect the latest states from the reset. This comes at a cost of performance as an additional render step will be performed after each time an environment is reset.


Deprecated since version 2.3.1: This attribute is deprecated and will be removed in the future. Please use num_rerenders_on_resetnum_rerenders_on_reset instead. To get the same behaviour as setting this parameter to True or False, set num_rerenders_on_resetnum_rerenders_on_reset to 1 or 0, respectively.


```python
num_rerenders_on_resetnum_rerenders_on_resetnum_rerenders_on_reset::: intint
```

Number of render steps to perform after reset. Defaults to 0, which means no render step will be performed after reset.


- When this is 0, no render step will be performed after reset. Data collected from sensors after performing reset will be stale and will not reflect the latest states in simulation caused by the reset.

- When this is greater than 0, the specified number of extra render steps will be performed to update the sensor data to reflect the latest states from the reset. This comes at a cost of performance as additional render steps will be performed after each time an environment is reset.


```python
wait_for_textureswait_for_textureswait_for_textures::: boolbool
```

True to wait for assets to be loaded completely, False otherwise. Defaults to True.


```python
xrxrxr::: XrCfgXrCfg ||| NoneNone
```

Configuration for viewing and interacting with the environment through an XR device.


```python
teleop_devicesteleop_devicesteleop_devices::: DevicesCfgDevicesCfg
```

Configuration for teleoperation devices.


```python
export_io_descriptorsexport_io_descriptorsexport_io_descriptors::: boolbool
```

Whether to export the IO descriptors for the environment. Defaults to False.


```python
log_dirlog_dirlog_dir::: strstr ||| NoneNone
```

Directory for logging experiment artifacts. Defaults to None, in which case no specific log directory is set.


## Manager Based RL Environment


```python
classclassclass isaaclab.envs.isaaclab.envs.isaaclab.envs.ManagerBasedRLEnvManagerBasedRLEnvManagerBasedRLEnv[source][source][source]
```

Bases: ManagerBasedEnvManagerBasedEnv, EnvEnv


The superclass for the manager-based workflow reinforcement learning-based environments.


This class inherits from ManagerBasedEnvManagerBasedEnv and implements the core functionality for reinforcement learning-based environments. It is designed to be used with any RL library. The class is designed to be used with vectorized environments, i.e., the environment is expected to be run in parallel with multiple sub-environments. The number of sub-environments is specified using the num_envs.


Each observation from the environment is a batch of observations for each sub- environments. The method step()step() is also expected to receive a batch of actions for each sub-environment.


While the environment itself is implemented as a vectorized environment, we do not inherit from gym.vector.VectorEnv. This is mainly because the class adds various methods (for wait and asynchronous updates) which are not required. Additionally, each RL library typically has its own definition for a vectorized environment. Thus, to reduce complexity, we directly use the gym.Env over here and leave it up to library-defined wrappers to take care of wrapping this environment for their agents.


> **Note** For vectorized environments, it is recommended to only call the reset()reset() method once before the first call to step()step(), i.e. after the environment is created. After that, the step()step() function handles the reset of terminated sub-environments. This is because the simulator does not support resetting individual sub-environments in a vectorized environment.


Attributes:


is_vector_envis_vector_env Whether the environment is a vectorized environment. metadatametadata Metadata for the environment. cfgcfg Configuration for the environment. max_episode_length_smax_episode_length_s Maximum episode length in seconds. max_episode_lengthmax_episode_length Maximum episode length in environment steps. devicedevice The device on which the environment is running. get_IO_descriptorsget_IO_descriptors Get the IO descriptors for the environment. num_envsnum_envs The number of instances of the environment that are running. physics_dtphysics_dt The physics time-step (in s). step_dtstep_dt The environment stepping time-step (in s).


Methods:


__init____init__(cfg[, render_mode]) Initialize the environment. load_managersload_managers() Load the managers for the environment. setup_manager_visualizerssetup_manager_visualizers() Creates live visualizers for manager terms. stepstep(action) Execute one time-step of the environment's dynamics and reset terminated environments. renderrender([recompute]) Run rendering without stepping through the physics. __new____new__(cls, *args, **kwargs) closeclose() Cleanup for the environment. export_IO_descriptorsexport_IO_descriptors([output_dir]) Export the IO descriptors for the environment. resetreset([seed, env_ids, options]) Resets the specified environments and returns observations. reset_toreset_to(state, env_ids[, seed, is_relative]) Resets specified environments to provided states. seedseed([seed]) Set the seed for the environment.


```python
is_vector_envis_vector_envis_vector_env::: ClassVarClassVar[[[boolbool]]] === TrueTrue
```

Whether the environment is a vectorized environment.


```python
metadatametadatametadata::: ClassVarClassVar[[[dictdict[[[strstr,,, AnyAny]]]]]] === {'render_modes':{'render_modes': [None,[None, 'human','human', 'rgb_array']}'rgb_array']}
```

Metadata for the environment.


```python
cfgcfgcfg::: ManagerBasedRLEnvCfgManagerBasedRLEnvCfg
```

Configuration for the environment.


```python
__init____init____init__((cfgcfgcfg::: ManagerBasedRLEnvCfgManagerBasedRLEnvCfgManagerBasedRLEnvCfg, render_moderender_moderender_mode::: str | Nonestrstr ||| NoneNone === NoneNoneNone, ******kwargskwargskwargs))[source][source][source]
```

Initialize the environment.


**Parameters:**
 — cfg – The configuration for the environment. render_mode – The render mode for the environment. Defaults to None, which is similar to "human".


```python
propertypropertyproperty max_episode_length_smax_episode_length_smax_episode_length_s::: floatfloat
```

Maximum episode length in seconds.


```python
propertypropertyproperty max_episode_lengthmax_episode_lengthmax_episode_length::: intint
```

Maximum episode length in environment steps.


```python
load_managersload_managersload_managers(())[source][source][source]
```

Load the managers for the environment.


This function is responsible for creating the various managers (action, observation, events, etc.) for the environment. Since the managers require access to physics handles, they can only be created after the simulator is reset (i.e. played for the first time).


> **Note** In case of standalone application (when running simulator from Python), the function is called automatically when the class is initialized. However, in case of extension mode, the user must call this function manually after the simulator is reset. This is because the simulator is only reset when the user calls SimulationContext.reset_async() and it isn’t possible to call async functions in the constructor.


```python
setup_manager_visualizerssetup_manager_visualizerssetup_manager_visualizers(())[source][source][source]
```

Creates live visualizers for manager terms.


```python
stepstepstep((actionactionaction::: torch.Tensortorch.Tensortorch.Tensor)) → tuple[Dict[str, torch.Tensor | Dict[str, torch.Tensor]], torch.Tensor, torch.Tensor, torch.Tensor, dict]→→ tuple[Dict[str, torch.Tensor | Dict[str, torch.Tensor]], torch.Tensor, torch.Tensor, torch.Tensor, dict]tupletuple[[[DictDict[[[strstr,,, torch.Tensortorch.Tensor ||| DictDict[[[strstr,,, torch.Tensortorch.Tensor]]]]]],,, torch.Tensortorch.Tensor,,, torch.Tensortorch.Tensor,,, torch.Tensortorch.Tensor,,, dictdict]]][source][source][source]
```

Execute one time-step of the environment’s dynamics and reset terminated environments.


Unlike the ManagerBasedEnv.stepManagerBasedEnv.step class, the function performs the following operations:


1. Process the actions.

2. Perform physics stepping.

3. Perform rendering if gui is enabled.

4. Update the environment counters and compute the rewards and terminations.

5. Reset the environments that terminated.

6. Compute the observations.

7. Return the observations, rewards, resets and extras.


**Parameters:**
 — action – The actions to apply on the environment. Shape is (num_envs, action_dim).


**Returns:**
 — A tuple containing the observations, rewards, resets (terminated and truncated) and extras.


```python
renderrenderrender((recomputerecomputerecompute::: boolboolbool === FalseFalseFalse)) → ndarray | None→→ ndarray | Nonendarrayndarray ||| NoneNone[source][source][source]
```

Run rendering without stepping through the physics.


By convention, if mode is:


- **human**: Render to the current display and return nothing. Usually for human consumption.

- **rgb_array**: Return a numpy.ndarray with shape (x, y, 3), representing RGB values for an x-by-y pixel image, suitable for turning into a video.


**Parameters:**
 — recompute – Whether to force a render even if the simulator has already rendered the scene. Defaults to False.


**Returns:**
 — The rendered image as a numpy array if mode is “rgb_array”. Otherwise, returns None.


**Raises:**
 — RuntimeErrorRuntimeError – If mode is set to “rgb_data” and simulation render mode does not support it. In this case, the simulation render mode must be set to RenderMode.PARTIAL_RENDERING or RenderMode.FULL_RENDERING. NotImplementedErrorNotImplementedError – If an unsupported rendering mode is specified.


```python
staticstaticstatic __new____new____new__((clsclscls, ***argsargsargs::: AnyAnyAny, ******kwargskwargskwargs::: AnyAnyAny)) → Any→→ AnyAnyAny
```


```python
closecloseclose(())[source][source][source]
```

Cleanup for the environment.


```python
propertypropertyproperty devicedevicedevice
```

The device on which the environment is running.


```python
export_IO_descriptorsexport_IO_descriptorsexport_IO_descriptors((output_diroutput_diroutput_dir::: str | Nonestrstr ||| NoneNone === NoneNoneNone))
```

Export the IO descriptors for the environment.


**Parameters:**
 — output_dir – The directory to export the IO descriptors to.


```python
propertypropertyproperty get_IO_descriptorsget_IO_descriptorsget_IO_descriptors
```

Get the IO descriptors for the environment.


**Returns:**
 — A dictionary with keys as the group names and values as the IO descriptors.


```python
propertypropertyproperty num_envsnum_envsnum_envs::: intint
```

The number of instances of the environment that are running.


```python
propertypropertyproperty physics_dtphysics_dtphysics_dt::: floatfloat
```

The physics time-step (in s).


This is the lowest time-decimation at which the simulation is happening.


```python
resetresetreset((seedseedseed::: int | Noneintint ||| NoneNone === NoneNoneNone, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone, optionsoptionsoptions::: dict[str, Any] | Nonedictdict[[[strstr,,, AnyAny]]] ||| NoneNone === NoneNoneNone)) → tuple[Dict[str, torch.Tensor | Dict[str, torch.Tensor]], dict]→→ tuple[Dict[str, torch.Tensor | Dict[str, torch.Tensor]], dict]tupletuple[[[DictDict[[[strstr,,, torch.Tensortorch.Tensor ||| DictDict[[[strstr,,, torch.Tensortorch.Tensor]]]]]],,, dictdict]]]
```

Resets the specified environments and returns observations.


This function calls the _reset_idx() function to reset the specified environments. However, certain operations, such as procedural terrain generation, that happened during initialization are not repeated.


**Parameters:**
 — seed – The seed to use for randomization. Defaults to None, in which case the seed is not set. env_ids – The environment ids to reset. Defaults to None, in which case all environments are reset. options – Additional information to specify how the environment is reset. Defaults to None. Note This argument is used for compatibility with Gymnasium environment definition.


**Returns:**
 — A tuple containing the observations and extras.


```python
reset_toreset_toreset_to((statestatestate::: dict[str, dict[str, dict[str, torch.Tensor]]]dictdict[[[strstr,,, dictdict[[[strstr,,, dictdict[[[strstr,,, torch.Tensortorch.Tensor]]]]]]]]], env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone, seedseedseed::: int | Noneintint ||| NoneNone === NoneNoneNone, is_relativeis_relativeis_relative::: boolboolbool === FalseFalseFalse))
```

Resets specified environments to provided states.


This function resets the environments to the provided states. The state is a dictionary containing the state of the scene entities. Please refer to InteractiveScene.get_state() for the format.


The function is different from the reset()reset() function as it resets the environments to specific states, instead of using the randomization events for resetting the environments.


**Parameters:**
 — state – The state to reset the specified environments to. Please refer to InteractiveScene.get_state() for the format. env_ids – The environment ids to reset. Defaults to None, in which case all environments are reset. seed – The seed to use for randomization. Defaults to None, in which case the seed is not set. is_relative – If set to True, the state is considered relative to the environment origins. Defaults to False.


```python
staticstaticstatic seedseedseed((seedseedseed::: intintint === -1-1-1)) → int→→ intintint
```

Set the seed for the environment.


**Parameters:**
 — seed – The seed for random generator. Defaults to -1.


**Returns:**
 — The seed used for random generator.


```python
propertypropertyproperty step_dtstep_dtstep_dt::: floatfloat
```

The environment stepping time-step (in s).


This is the time-step at which the environment steps forward.


```python
classclassclass isaaclab.envs.isaaclab.envs.isaaclab.envs.ManagerBasedRLEnvCfgManagerBasedRLEnvCfgManagerBasedRLEnvCfg[source][source][source]
```

Bases: ManagerBasedEnvCfgManagerBasedEnvCfg


Configuration for a reinforcement learning environment with the manager-based workflow.


Classes:


ui_window_class_typeui_window_class_type alias of ManagerBasedRLEnvWindowManagerBasedRLEnvWindow


Attributes:


is_finite_horizonis_finite_horizon Whether the learning task is treated as a finite or infinite horizon problem for the agent. episode_length_sepisode_length_s Duration of an episode (in seconds). rewardsrewards Reward settings. viewerviewer Viewer configuration. simsim Physics simulation configuration. seedseed The seed for the random number generator. decimationdecimation Number of control action updates @ sim dt per policy dt. scenescene Scene settings. recordersrecorders Recorder settings. observationsobservations Observation space settings. actionsactions Action space settings. eventsevents Event settings. rerender_on_resetrerender_on_reset Whether a render step is performed again after at least one environment has been reset. num_rerenders_on_resetnum_rerenders_on_reset Number of render steps to perform after reset. wait_for_textureswait_for_textures True to wait for assets to be loaded completely, False otherwise. xrxr Configuration for viewing and interacting with the environment through an XR device. teleop_devicesteleop_devices Configuration for teleoperation devices. export_io_descriptorsexport_io_descriptors Whether to export the IO descriptors for the environment. log_dirlog_dir Directory for logging experiment artifacts. terminationsterminations Termination settings. curriculumcurriculum Curriculum settings. commandscommands Command settings.


```python
ui_window_class_typeui_window_class_typeui_window_class_type
```

alias of ManagerBasedRLEnvWindowManagerBasedRLEnvWindow


```python
is_finite_horizonis_finite_horizonis_finite_horizon::: boolbool
```

Whether the learning task is treated as a finite or infinite horizon problem for the agent. Defaults to False, which means the task is treated as an infinite horizon problem.


This flag handles the subtleties of finite and infinite horizon tasks:


- **Finite horizon**: no penalty or bootstrapping value is required by the the agent for running out of time. However, the environment still needs to terminate the episode after the time limit is reached.

- **Infinite horizon**: the agent needs to bootstrap the value of the state at the end of the episode. This is done by sending a time-limit (or truncated) done signal to the agent, which triggers this bootstrapping calculation.


If True, then the environment is treated as a finite horizon problem and no time-out (or truncated) done signal is sent to the agent. If False, then the environment is treated as an infinite horizon problem and a time-out (or truncated) done signal is sent to the agent.


> **Note** The base ManagerBasedRLEnvManagerBasedRLEnv class does not use this flag directly. It is used by the environment wrappers to determine what type of done signal to send to the corresponding learning agent.


```python
episode_length_sepisode_length_sepisode_length_s::: floatfloat
```

Duration of an episode (in seconds).


Based on the decimation rate and physics time step, the episode length is calculated as:


episode_length_steps = ceil(episode_length_s / (decimation_rate * physics_time_step))


For example, if the decimation rate is 10, the physics time step is 0.01, and the episode length is 10 seconds, then the episode length in steps is 100.


```python
rewardsrewardsrewards::: objectobject
```

Reward settings.


Please refer to the isaaclab.managers.RewardManagerisaaclab.managers.RewardManager class for more details.


```python
viewerviewerviewer::: ViewerCfgViewerCfg
```

Viewer configuration. Default is ViewerCfg().


```python
simsimsim::: SimulationCfgSimulationCfg
```

Physics simulation configuration. Default is SimulationCfg().


```python
seedseedseed::: intint ||| NoneNone
```

The seed for the random number generator. Defaults to None, in which case the seed is not set.


> **Note** The seed is set at the beginning of the environment initialization. This ensures that the environment creation is deterministic and behaves similarly across different runs.


```python
decimationdecimationdecimation::: intint
```

Number of control action updates @ sim dt per policy dt.


For instance, if the simulation dt is 0.01s and the policy dt is 0.1s, then the decimation is 10. This means that the control action is updated every 10 simulation steps.


```python
scenescenescene::: InteractiveSceneCfgInteractiveSceneCfg
```

Scene settings.


Please refer to the isaaclab.scene.InteractiveSceneCfgisaaclab.scene.InteractiveSceneCfg class for more details.


```python
recordersrecordersrecorders::: objectobject
```

Recorder settings. Defaults to recording nothing.


Please refer to the isaaclab.managers.RecorderManagerisaaclab.managers.RecorderManager class for more details.


```python
observationsobservationsobservations::: objectobject
```

Observation space settings.


Please refer to the isaaclab.managers.ObservationManagerisaaclab.managers.ObservationManager class for more details.


```python
actionsactionsactions::: objectobject
```

Action space settings.


Please refer to the isaaclab.managers.ActionManagerisaaclab.managers.ActionManager class for more details.


```python
eventseventsevents::: objectobject
```

Event settings. Defaults to the basic configuration that resets the scene to its default state.


Please refer to the isaaclab.managers.EventManagerisaaclab.managers.EventManager class for more details.


```python
rerender_on_resetrerender_on_resetrerender_on_reset::: boolbool
```

Whether a render step is performed again after at least one environment has been reset. Defaults to False, which means no render step will be performed after reset.


- When this is False, data collected from sensors after performing reset will be stale and will not reflect the latest states in simulation caused by the reset.

- When this is True, an extra render step will be performed to update the sensor data to reflect the latest states from the reset. This comes at a cost of performance as an additional render step will be performed after each time an environment is reset.


Deprecated since version 2.3.1: This attribute is deprecated and will be removed in the future. Please use num_rerenders_on_resetnum_rerenders_on_reset instead. To get the same behaviour as setting this parameter to True or False, set num_rerenders_on_resetnum_rerenders_on_reset to 1 or 0, respectively.


```python
num_rerenders_on_resetnum_rerenders_on_resetnum_rerenders_on_reset::: intint
```

Number of render steps to perform after reset. Defaults to 0, which means no render step will be performed after reset.


- When this is 0, no render step will be performed after reset. Data collected from sensors after performing reset will be stale and will not reflect the latest states in simulation caused by the reset.

- When this is greater than 0, the specified number of extra render steps will be performed to update the sensor data to reflect the latest states from the reset. This comes at a cost of performance as additional render steps will be performed after each time an environment is reset.


```python
wait_for_textureswait_for_textureswait_for_textures::: boolbool
```

True to wait for assets to be loaded completely, False otherwise. Defaults to True.


```python
xrxrxr::: XrCfgXrCfg ||| NoneNone
```

Configuration for viewing and interacting with the environment through an XR device.


```python
teleop_devicesteleop_devicesteleop_devices::: DevicesCfgDevicesCfg
```

Configuration for teleoperation devices.


```python
export_io_descriptorsexport_io_descriptorsexport_io_descriptors::: boolbool
```

Whether to export the IO descriptors for the environment. Defaults to False.


```python
log_dirlog_dirlog_dir::: strstr ||| NoneNone
```

Directory for logging experiment artifacts. Defaults to None, in which case no specific log directory is set.


```python
terminationsterminationsterminations::: objectobject
```

Termination settings.


Please refer to the isaaclab.managers.TerminationManagerisaaclab.managers.TerminationManager class for more details.


```python
curriculumcurriculumcurriculum::: objectobject ||| NoneNone
```

Curriculum settings. Defaults to None, in which case no curriculum is applied.


Please refer to the isaaclab.managers.CurriculumManagerisaaclab.managers.CurriculumManager class for more details.


```python
commandscommandscommands::: objectobject ||| NoneNone
```

Command settings. Defaults to None, in which case no commands are generated.


Please refer to the isaaclab.managers.CommandManagerisaaclab.managers.CommandManager class for more details.


## Direct RL Environment


```python
classclassclass isaaclab.envs.isaaclab.envs.isaaclab.envs.DirectRLEnvDirectRLEnvDirectRLEnv[source][source][source]
```

Bases: EnvEnv


The superclass for the direct workflow to design environments.


This class implements the core functionality for reinforcement learning (RL) environments. It is designed to be used with any RL library. The class is designed to be used with vectorized environments, i.e., the environment is expected to be run in parallel with multiple sub-environments.


While the environment itself is implemented as a vectorized environment, we do not inherit from gym.vector.VectorEnv. This is mainly because the class adds various methods (for wait and asynchronous updates) which are not required. Additionally, each RL library typically has its own definition for a vectorized environment. Thus, to reduce complexity, we directly use the gym.Env over here and leave it up to library-defined wrappers to take care of wrapping this environment for their agents.


> **Note** For vectorized environments, it is recommended to only call the reset()reset() method once before the first call to step()step(), i.e. after the environment is created. After that, the step()step() function handles the reset of terminated sub-environments. This is because the simulator does not support resetting individual sub-environments in a vectorized environment.


Attributes:


is_vector_envis_vector_env Whether the environment is a vectorized environment. metadatametadata Metadata for the environment. num_envsnum_envs The number of instances of the environment that are running. physics_dtphysics_dt The physics time-step (in s). step_dtstep_dt The environment stepping time-step (in s). devicedevice The device on which the environment is running. max_episode_length_smax_episode_length_s Maximum episode length in seconds. max_episode_lengthmax_episode_length The maximum episode length in steps adjusted from s.


Methods:


__init____init__(cfg[, render_mode]) Initialize the environment. resetreset([seed, options]) Resets all the environments and returns observations. stepstep(action) Execute one time-step of the environment's dynamics. seedseed([seed]) Set the seed for the environment. renderrender([recompute]) Run rendering without stepping through the physics. closeclose() Cleanup for the environment. set_debug_visset_debug_vis(debug_vis) Toggles the environment debug visualization. __new____new__(cls, *args, **kwargs)


```python
is_vector_envis_vector_envis_vector_env::: ClassVarClassVar[[[boolbool]]] === TrueTrue
```

Whether the environment is a vectorized environment.


```python
metadatametadatametadata::: ClassVarClassVar[[[dictdict[[[strstr,,, AnyAny]]]]]] === {'render_modes':{'render_modes': [None,[None, 'human','human', 'rgb_array']}'rgb_array']}
```

Metadata for the environment.


```python
__init____init____init__((cfgcfgcfg::: DirectRLEnvCfgDirectRLEnvCfgDirectRLEnvCfg, render_moderender_moderender_mode::: str | Nonestrstr ||| NoneNone === NoneNoneNone, ******kwargskwargskwargs))[source][source][source]
```

Initialize the environment.


**Parameters:**
 — cfg – The configuration object for the environment. render_mode – The render mode for the environment. Defaults to None, which is similar to "human".


**Raises:**
 — RuntimeErrorRuntimeError – If a simulation context already exists. The environment must always create one since it configures the simulation context and controls the simulation.


```python
propertypropertyproperty num_envsnum_envsnum_envs::: intint
```

The number of instances of the environment that are running.


```python
propertypropertyproperty physics_dtphysics_dtphysics_dt::: floatfloat
```

The physics time-step (in s).


This is the lowest time-decimation at which the simulation is happening.


```python
propertypropertyproperty step_dtstep_dtstep_dt::: floatfloat
```

The environment stepping time-step (in s).


This is the time-step at which the environment steps forward.


```python
propertypropertyproperty devicedevicedevice
```

The device on which the environment is running.


```python
propertypropertyproperty max_episode_length_smax_episode_length_smax_episode_length_s::: floatfloat
```

Maximum episode length in seconds.


```python
propertypropertyproperty max_episode_lengthmax_episode_lengthmax_episode_length
```

The maximum episode length in steps adjusted from s.


```python
resetresetreset((seedseedseed::: int | Noneintint ||| NoneNone === NoneNoneNone, optionsoptionsoptions::: dict[str, Any] | Nonedictdict[[[strstr,,, AnyAny]]] ||| NoneNone === NoneNoneNone)) → tuple[Dict[str, torch.Tensor | Dict[str, torch.Tensor]], dict]→→ tuple[Dict[str, torch.Tensor | Dict[str, torch.Tensor]], dict]tupletuple[[[DictDict[[[strstr,,, torch.Tensortorch.Tensor ||| DictDict[[[strstr,,, torch.Tensortorch.Tensor]]]]]],,, dictdict]]][source][source][source]
```

Resets all the environments and returns observations.


This function calls the _reset_idx() function to reset all the environments. However, certain operations, such as procedural terrain generation, that happened during initialization are not repeated.


**Parameters:**
 — seed – The seed to use for randomization. Defaults to None, in which case the seed is not set. options – Additional information to specify how the environment is reset. Defaults to None. Note This argument is used for compatibility with Gymnasium environment definition.


**Returns:**
 — A tuple containing the observations and extras.


```python
stepstepstep((actionactionaction::: torch.Tensortorch.Tensortorch.Tensor)) → tuple[Dict[str, torch.Tensor | Dict[str, torch.Tensor]], torch.Tensor, torch.Tensor, torch.Tensor, dict]→→ tuple[Dict[str, torch.Tensor | Dict[str, torch.Tensor]], torch.Tensor, torch.Tensor, torch.Tensor, dict]tupletuple[[[DictDict[[[strstr,,, torch.Tensortorch.Tensor ||| DictDict[[[strstr,,, torch.Tensortorch.Tensor]]]]]],,, torch.Tensortorch.Tensor,,, torch.Tensortorch.Tensor,,, torch.Tensortorch.Tensor,,, dictdict]]][source][source][source]
```

Execute one time-step of the environment’s dynamics.


The environment steps forward at a fixed time-step, while the physics simulation is decimated at a lower time-step. This is to ensure that the simulation is stable. These two time-steps can be configured independently using the DirectRLEnvCfg.decimationDirectRLEnvCfg.decimation (number of simulation steps per environment step) and the DirectRLEnvCfg.sim.physics_dt (physics time-step). Based on these parameters, the environment time-step is computed as the product of the two.


This function performs the following steps:


1. Pre-process the actions before stepping through the physics.

2. Apply the actions to the simulator and step through the physics in a decimated manner.

3. Compute the reward and done signals.

4. Reset environments that have terminated or reached the maximum episode length.

5. Apply interval events if they are enabled.

6. Compute observations.


**Parameters:**
 — action – The actions to apply on the environment. Shape is (num_envs, action_dim).


**Returns:**
 — A tuple containing the observations, rewards, resets (terminated and truncated) and extras.


```python
staticstaticstatic seedseedseed((seedseedseed::: intintint === -1-1-1)) → int→→ intintint[source][source][source]
```

Set the seed for the environment.


**Parameters:**
 — seed – The seed for random generator. Defaults to -1.


**Returns:**
 — The seed used for random generator.


```python
renderrenderrender((recomputerecomputerecompute::: boolboolbool === FalseFalseFalse)) → ndarray | None→→ ndarray | Nonendarrayndarray ||| NoneNone[source][source][source]
```

Run rendering without stepping through the physics.


By convention, if mode is:


- **human**: Render to the current display and return nothing. Usually for human consumption.

- **rgb_array**: Return a numpy.ndarray with shape (x, y, 3), representing RGB values for an x-by-y pixel image, suitable for turning into a video.


**Parameters:**
 — recompute – Whether to force a render even if the simulator has already rendered the scene. Defaults to False.


**Returns:**
 — The rendered image as a numpy array if mode is “rgb_array”. Otherwise, returns None.


**Raises:**
 — RuntimeErrorRuntimeError – If mode is set to “rgb_data” and simulation render mode does not support it. In this case, the simulation render mode must be set to RenderMode.PARTIAL_RENDERING or RenderMode.FULL_RENDERING. NotImplementedErrorNotImplementedError – If an unsupported rendering mode is specified.


```python
closecloseclose(())[source][source][source]
```

Cleanup for the environment.


```python
set_debug_visset_debug_visset_debug_vis((debug_visdebug_visdebug_vis::: boolboolbool)) → bool→→ boolboolbool[source][source][source]
```

Toggles the environment debug visualization.


**Parameters:**
 — debug_vis – Whether to visualize the environment debug visualization.


**Returns:**
 — Whether the debug visualization was successfully set. False if the environment does not support debug visualization.


```python
staticstaticstatic __new____new____new__((clsclscls, ***argsargsargs::: AnyAnyAny, ******kwargskwargskwargs::: AnyAnyAny)) → Any→→ AnyAnyAny
```


```python
classclassclass isaaclab.envs.isaaclab.envs.isaaclab.envs.DirectRLEnvCfgDirectRLEnvCfgDirectRLEnvCfg[source][source][source]
```

Bases: objectobject


Configuration for an RL environment defined with the direct workflow.


Please refer to the isaaclab.envs.direct_rl_env.DirectRLEnvisaaclab.envs.direct_rl_env.DirectRLEnv class for more details.


Attributes:


viewerviewer Viewer configuration. simsim Physics simulation configuration. seedseed The seed for the random number generator. decimationdecimation Number of control action updates @ sim dt per policy dt. is_finite_horizonis_finite_horizon Whether the learning task is treated as a finite or infinite horizon problem for the agent. episode_length_sepisode_length_s Duration of an episode (in seconds). scenescene Scene settings. eventsevents Event settings. observation_spaceobservation_space Observation space definition. num_observationsnum_observations The dimension of the observation space from each environment instance. state_spacestate_space State space definition. num_statesnum_states The dimension of the state-space from each environment instance. observation_noise_modelobservation_noise_model The noise model to apply to the computed observations from the environment. action_spaceaction_space Action space definition. num_actionsnum_actions The dimension of the action space for each environment. action_noise_modelaction_noise_model The noise model applied to the actions provided to the environment. rerender_on_resetrerender_on_reset Whether a render step is performed again after at least one environment has been reset. num_rerenders_on_resetnum_rerenders_on_reset Number of render steps to perform after reset. wait_for_textureswait_for_textures True to wait for assets to be loaded completely, False otherwise. xrxr Configuration for viewing and interacting with the environment through an XR device. log_dirlog_dir Directory for logging experiment artifacts.


Classes:


ui_window_class_typeui_window_class_type alias of BaseEnvWindowBaseEnvWindow


```python
viewerviewerviewer::: ViewerCfgViewerCfg
```

Viewer configuration. Default is ViewerCfg().


```python
simsimsim::: SimulationCfgSimulationCfg
```

Physics simulation configuration. Default is SimulationCfg().


```python
ui_window_class_typeui_window_class_typeui_window_class_type
```

alias of BaseEnvWindowBaseEnvWindow


```python
seedseedseed::: intint ||| NoneNone
```

The seed for the random number generator. Defaults to None, in which case the seed is not set.


> **Note** The seed is set at the beginning of the environment initialization. This ensures that the environment creation is deterministic and behaves similarly across different runs.


```python
decimationdecimationdecimation::: intint
```

Number of control action updates @ sim dt per policy dt.


For instance, if the simulation dt is 0.01s and the policy dt is 0.1s, then the decimation is 10. This means that the control action is updated every 10 simulation steps.


```python
is_finite_horizonis_finite_horizonis_finite_horizon::: boolbool
```

Whether the learning task is treated as a finite or infinite horizon problem for the agent. Defaults to False, which means the task is treated as an infinite horizon problem.


This flag handles the subtleties of finite and infinite horizon tasks:


- **Finite horizon**: no penalty or bootstrapping value is required by the the agent for running out of time. However, the environment still needs to terminate the episode after the time limit is reached.

- **Infinite horizon**: the agent needs to bootstrap the value of the state at the end of the episode. This is done by sending a time-limit (or truncated) done signal to the agent, which triggers this bootstrapping calculation.


If True, then the environment is treated as a finite horizon problem and no time-out (or truncated) done signal is sent to the agent. If False, then the environment is treated as an infinite horizon problem and a time-out (or truncated) done signal is sent to the agent.


> **Note** The base ManagerBasedRLEnvManagerBasedRLEnv class does not use this flag directly. It is used by the environment wrappers to determine what type of done signal to send to the corresponding learning agent.


```python
episode_length_sepisode_length_sepisode_length_s::: floatfloat
```

Duration of an episode (in seconds).


Based on the decimation rate and physics time step, the episode length is calculated as:


episode_length_steps = ceil(episode_length_s / (decimation_rate * physics_time_step))


For example, if the decimation rate is 10, the physics time step is 0.01, and the episode length is 10 seconds, then the episode length in steps is 100.


```python
scenescenescene::: InteractiveSceneCfgInteractiveSceneCfg
```

Scene settings.


Please refer to the isaaclab.scene.InteractiveSceneCfgisaaclab.scene.InteractiveSceneCfg class for more details.


```python
eventseventsevents::: objectobject ||| NoneNone
```

Event settings. Defaults to None, in which case no events are applied through the event manager.


Please refer to the isaaclab.managers.EventManagerisaaclab.managers.EventManager class for more details.


```python
observation_spaceobservation_spaceobservation_space::: SpaceTypeSpaceType
```

Observation space definition.


The space can be defined either using Gymnasium spacesspaces (when a more detailed specification of the space is desired) or basic Python data types (for simplicity).


Gymnasium space Python data type BoxBox Integer or list of integers (e.g.: 7, [64, 64, 3]) DiscreteDiscrete Single-element set (e.g.: {2}) MultiDiscreteMultiDiscrete List of single-element sets (e.g.: [{2}, {5}]) DictDict Dictionary (e.g.: {"joints": 7, "rgb": [64, 64, 3], "gripper": {2}}) TupleTuple Tuple (e.g.: (7, [64, 64, 3], {2}))


```python
num_observationsnum_observationsnum_observations::: intint ||| NoneNone
```

The dimension of the observation space from each environment instance.


> **Warning** This attribute is deprecated. Use observation_spaceobservation_space instead.


```python
state_spacestate_spacestate_space::: SpaceTypeSpaceType ||| NoneNone
```

State space definition.


This is useful for asymmetric actor-critic and defines the observation space for the critic.


The space can be defined either using Gymnasium spacesspaces (when a more detailed specification of the space is desired) or basic Python data types (for simplicity).


Gymnasium space Python data type BoxBox Integer or list of integers (e.g.: 7, [64, 64, 3]) DiscreteDiscrete Single-element set (e.g.: {2}) MultiDiscreteMultiDiscrete List of single-element sets (e.g.: [{2}, {5}]) DictDict Dictionary (e.g.: {"joints": 7, "rgb": [64, 64, 3], "gripper": {2}}) TupleTuple Tuple (e.g.: (7, [64, 64, 3], {2}))


```python
num_statesnum_statesnum_states::: intint ||| NoneNone
```

The dimension of the state-space from each environment instance.


> **Warning** This attribute is deprecated. Use state_spacestate_space instead.


```python
observation_noise_modelobservation_noise_modelobservation_noise_model::: NoiseModelCfgNoiseModelCfg ||| NoneNone
```

The noise model to apply to the computed observations from the environment. Default is None, which means no noise is added.


Please refer to the isaaclab.utils.noise.NoiseModelisaaclab.utils.noise.NoiseModel class for more details.


```python
action_spaceaction_spaceaction_space::: SpaceTypeSpaceType
```

Action space definition.


The space can be defined either using Gymnasium spacesspaces (when a more detailed specification of the space is desired) or basic Python data types (for simplicity).


Gymnasium space Python data type BoxBox Integer or list of integers (e.g.: 7, [64, 64, 3]) DiscreteDiscrete Single-element set (e.g.: {2}) MultiDiscreteMultiDiscrete List of single-element sets (e.g.: [{2}, {5}]) DictDict Dictionary (e.g.: {"joints": 7, "rgb": [64, 64, 3], "gripper": {2}}) TupleTuple Tuple (e.g.: (7, [64, 64, 3], {2}))


```python
num_actionsnum_actionsnum_actions::: intint ||| NoneNone
```

The dimension of the action space for each environment.


> **Warning** This attribute is deprecated. Use action_spaceaction_space instead.


```python
action_noise_modelaction_noise_modelaction_noise_model::: NoiseModelCfgNoiseModelCfg ||| NoneNone
```

The noise model applied to the actions provided to the environment. Default is None, which means no noise is added.


Please refer to the isaaclab.utils.noise.NoiseModelisaaclab.utils.noise.NoiseModel class for more details.


```python
rerender_on_resetrerender_on_resetrerender_on_reset::: boolbool
```

Whether a render step is performed again after at least one environment has been reset. Defaults to False, which means no render step will be performed after reset.


- When this is False, data collected from sensors after performing reset will be stale and will not reflect the latest states in simulation caused by the reset.

- When this is True, an extra render step will be performed to update the sensor data to reflect the latest states from the reset. This comes at a cost of performance as an additional render step will be performed after each time an environment is reset.


Deprecated since version 2.3.1: This attribute is deprecated and will be removed in the future. Please use num_rerenders_on_resetnum_rerenders_on_reset instead. To get the same behaviour as setting this parameter to True or False, set num_rerenders_on_resetnum_rerenders_on_reset to 1 or 0, respectively.


```python
num_rerenders_on_resetnum_rerenders_on_resetnum_rerenders_on_reset::: intint
```

Number of render steps to perform after reset. Defaults to 0, which means no render step will be performed after reset.


- When this is 0, no render step will be performed after reset. Data collected from sensors after performing reset will be stale and will not reflect the latest states in simulation caused by the reset.

- When this is greater than 0, the specified number of extra render steps will be performed to update the sensor data to reflect the latest states from the reset. This comes at a cost of performance as additional render steps will be performed after each time an environment is reset.


```python
wait_for_textureswait_for_textureswait_for_textures::: boolbool
```

True to wait for assets to be loaded completely, False otherwise. Defaults to True.


```python
xrxrxr::: XrCfgXrCfg ||| NoneNone
```

Configuration for viewing and interacting with the environment through an XR device.


```python
log_dirlog_dirlog_dir::: strstr ||| NoneNone
```

Directory for logging experiment artifacts. Defaults to None, in which case no specific log directory is set.


## Direct Multi-Agent RL Environment


```python
classclassclass isaaclab.envs.isaaclab.envs.isaaclab.envs.DirectMARLEnvDirectMARLEnvDirectMARLEnv[source][source][source]
```

Bases: EnvEnv


The superclass for the direct workflow to design multi-agent environments.


This class implements the core functionality for multi-agent reinforcement learning (MARL) environments. It is designed to be used with any RL library. The class is designed to be used with vectorized environments, i.e., the environment is expected to be run in parallel with multiple sub-environments.


The design of this class is based on the PettingZoo Parallel API. While the environment itself is implemented as a vectorized environment, we do not inherit from pettingzoo.ParallelEnv or gym.vector.VectorEnv. This is mainly because the class adds various attributes and methods that are inconsistent with them.


> **Note** For vectorized environments, it is recommended to only call the reset()reset() method once before the first call to step()step(), i.e. after the environment is created. After that, the step()step() function handles the reset of terminated sub-environments. This is because the simulator does not support resetting individual sub-environments in a vectorized environment.


Attributes:


metadatametadata Metadata for the environment. num_envsnum_envs The number of instances of the environment that are running. num_agentsnum_agents Number of current agents. max_num_agentsmax_num_agents Number of all possible agents the environment can generate. unwrappedunwrapped Get the unwrapped environment underneath all the layers of wrappers. physics_dtphysics_dt The physics time-step (in s). step_dtstep_dt The environment stepping time-step (in s). devicedevice The device on which the environment is running. max_episode_length_smax_episode_length_s Maximum episode length in seconds. max_episode_lengthmax_episode_length The maximum episode length in steps adjusted from s.


Methods:


__init____init__(cfg[, render_mode]) Initialize the environment. observation_spaceobservation_space(agent) Get the observation space for the specified agent. action_spaceaction_space(agent) Get the action space for the specified agent. resetreset([seed, options]) Resets all the environments and returns observations. stepstep(actions) Execute one time-step of the environment's dynamics. statestate() Returns the state for the environment. seedseed([seed]) Set the seed for the environment. renderrender([recompute]) Run rendering without stepping through the physics. closeclose() Cleanup for the environment. set_debug_visset_debug_vis(debug_vis) Toggles the environment debug visualization. __new____new__(cls, *args, **kwargs)


```python
metadatametadatametadata::: ClassVarClassVar[[[dictdict[[[strstr,,, AnyAny]]]]]] === {'render_modes':{'render_modes': [None,[None, 'human','human', 'rgb_array']}'rgb_array']}
```

Metadata for the environment.


```python
__init____init____init__((cfgcfgcfg::: DirectMARLEnvCfgDirectMARLEnvCfgDirectMARLEnvCfg, render_moderender_moderender_mode::: str | Nonestrstr ||| NoneNone === NoneNoneNone, ******kwargskwargskwargs))[source][source][source]
```

Initialize the environment.


**Parameters:**
 — cfg – The configuration object for the environment. render_mode – The render mode for the environment. Defaults to None, which is similar to "human".


**Raises:**
 — RuntimeErrorRuntimeError – If a simulation context already exists. The environment must always create one since it configures the simulation context and controls the simulation.


```python
propertypropertyproperty num_envsnum_envsnum_envs::: intint
```

The number of instances of the environment that are running.


```python
propertypropertyproperty num_agentsnum_agentsnum_agents::: intint
```

Number of current agents.


The number of current agents may change as the environment progresses (e.g.: agents can be added or removed).


```python
propertypropertyproperty max_num_agentsmax_num_agentsmax_num_agents::: intint
```

Number of all possible agents the environment can generate.


This value remains constant as the environment progresses.


```python
propertypropertyproperty unwrappedunwrappedunwrapped::: DirectMARLEnvDirectMARLEnv
```

Get the unwrapped environment underneath all the layers of wrappers.


```python
propertypropertyproperty physics_dtphysics_dtphysics_dt::: floatfloat
```

The physics time-step (in s).


This is the lowest time-decimation at which the simulation is happening.


```python
propertypropertyproperty step_dtstep_dtstep_dt::: floatfloat
```

The environment stepping time-step (in s).


This is the time-step at which the environment steps forward.


```python
propertypropertyproperty devicedevicedevice
```

The device on which the environment is running.


```python
propertypropertyproperty max_episode_length_smax_episode_length_smax_episode_length_s::: floatfloat
```

Maximum episode length in seconds.


```python
propertypropertyproperty max_episode_lengthmax_episode_lengthmax_episode_length
```

The maximum episode length in steps adjusted from s.


```python
observation_spaceobservation_spaceobservation_space((agentagentagent::: AgentIDAgentIDAgentID)) → gymnasium.Space→→ gymnasium.Spacegymnasium.Spacegymnasium.Space[source][source][source]
```

Get the observation space for the specified agent.


**Returns:**
 — The agent’s observation space.


```python
action_spaceaction_spaceaction_space((agentagentagent::: AgentIDAgentIDAgentID)) → gymnasium.Space→→ gymnasium.Spacegymnasium.Spacegymnasium.Space[source][source][source]
```

Get the action space for the specified agent.


**Returns:**
 — The agent’s action space.


```python
resetresetreset((seedseedseed::: int | Noneintint ||| NoneNone === NoneNoneNone, optionsoptionsoptions::: dict[str, Any] | Nonedictdict[[[strstr,,, AnyAny]]] ||| NoneNone === NoneNoneNone)) → tuple[dict[AgentID, ObsType], dict[AgentID, dict]]→→ tuple[dict[AgentID, ObsType], dict[AgentID, dict]]tupletuple[[[dictdict[[[AgentIDAgentID,,, ObsTypeObsType]]],,, dictdict[[[AgentIDAgentID,,, dictdict]]]]]][source][source][source]
```

Resets all the environments and returns observations.


**Parameters:**
 — seed – The seed to use for randomization. Defaults to None, in which case the seed is not set. options – Additional information to specify how the environment is reset. Defaults to None. Note This argument is used for compatibility with Gymnasium environment definition.


**Returns:**
 — A tuple containing the observations and extras (keyed by the agent ID).


```python
stepstepstep((actionsactionsactions::: dict[AgentID, ActionType]dictdict[[[AgentIDAgentID,,, ActionTypeActionType]]])) → tuple[Dict[AgentID, ObsType], Dict[AgentID, torch.Tensor], Dict[AgentID, torch.Tensor], Dict[AgentID, torch.Tensor], Dict[AgentID, dict]]→→ tuple[Dict[AgentID, ObsType], Dict[AgentID, torch.Tensor], Dict[AgentID, torch.Tensor], Dict[AgentID, torch.Tensor], Dict[AgentID, dict]]tupletuple[[[DictDict[[[AgentIDAgentID,,, ObsTypeObsType]]],,, DictDict[[[AgentIDAgentID,,, torch.Tensortorch.Tensor]]],,, DictDict[[[AgentIDAgentID,,, torch.Tensortorch.Tensor]]],,, DictDict[[[AgentIDAgentID,,, torch.Tensortorch.Tensor]]],,, DictDict[[[AgentIDAgentID,,, dictdict]]]]]][source][source][source]
```

Execute one time-step of the environment’s dynamics.


The environment steps forward at a fixed time-step, while the physics simulation is decimated at a lower time-step. This is to ensure that the simulation is stable. These two time-steps can be configured independently using the DirectMARLEnvCfg.decimationDirectMARLEnvCfg.decimation (number of simulation steps per environment step) and the DirectMARLEnvCfg.sim.physics_dt (physics time-step). Based on these parameters, the environment time-step is computed as the product of the two.


This function performs the following steps:


1. Pre-process the actions before stepping through the physics.

2. Apply the actions to the simulator and step through the physics in a decimated manner.

3. Compute the reward and done signals.

4. Reset environments that have terminated or reached the maximum episode length.

5. Apply interval events if they are enabled.

6. Compute observations.


**Parameters:**
 — actions – The actions to apply on the environment (keyed by the agent ID). Shape of individual tensors is (num_envs, action_dim).


**Returns:**
 — A tuple containing the observations, rewards, resets (terminated and truncated) and extras (keyed by the agent ID). Shape of individual tensors is (num_envs, …).


```python
statestatestate(()) → StateType | None→→ StateType | NoneStateTypeStateType ||| NoneNone[source][source][source]
```

Returns the state for the environment.


The state-space is used for centralized training or asymmetric actor-critic architectures. It is configured using the DirectMARLEnvCfg.state_spaceDirectMARLEnvCfg.state_space parameter.


**Returns:**
 — The states for the environment, or None if DirectMARLEnvCfg.state_spaceDirectMARLEnvCfg.state_space parameter is zero.


```python
staticstaticstatic seedseedseed((seedseedseed::: intintint === -1-1-1)) → int→→ intintint[source][source][source]
```

Set the seed for the environment.


**Parameters:**
 — seed – The seed for random generator. Defaults to -1.


**Returns:**
 — The seed used for random generator.


```python
renderrenderrender((recomputerecomputerecompute::: boolboolbool === FalseFalseFalse)) → ndarray | None→→ ndarray | Nonendarrayndarray ||| NoneNone[source][source][source]
```

Run rendering without stepping through the physics.


By convention, if mode is:


- **human**: Render to the current display and return nothing. Usually for human consumption.

- **rgb_array**: Return a numpy.ndarray with shape (x, y, 3), representing RGB values for an x-by-y pixel image, suitable for turning into a video.


**Parameters:**
 — recompute – Whether to force a render even if the simulator has already rendered the scene. Defaults to False.


**Returns:**
 — The rendered image as a numpy array if mode is “rgb_array”. Otherwise, returns None.


**Raises:**
 — RuntimeErrorRuntimeError – If mode is set to “rgb_data” and simulation render mode does not support it. In this case, the simulation render mode must be set to RenderMode.PARTIAL_RENDERING or RenderMode.FULL_RENDERING. NotImplementedErrorNotImplementedError – If an unsupported rendering mode is specified.


```python
closecloseclose(())[source][source][source]
```

Cleanup for the environment.


```python
set_debug_visset_debug_visset_debug_vis((debug_visdebug_visdebug_vis::: boolboolbool)) → bool→→ boolboolbool[source][source][source]
```

Toggles the environment debug visualization.


**Parameters:**
 — debug_vis – Whether to visualize the environment debug visualization.


**Returns:**
 — Whether the debug visualization was successfully set. False if the environment does not support debug visualization.


```python
staticstaticstatic __new____new____new__((clsclscls, ***argsargsargs::: AnyAnyAny, ******kwargskwargskwargs::: AnyAnyAny)) → Any→→ AnyAnyAny
```


```python
classclassclass isaaclab.envs.isaaclab.envs.isaaclab.envs.DirectMARLEnvCfgDirectMARLEnvCfgDirectMARLEnvCfg[source][source][source]
```

Bases: objectobject


Configuration for a MARL environment defined with the direct workflow.


Please refer to the isaaclab.envs.direct_marl_env.DirectMARLEnvisaaclab.envs.direct_marl_env.DirectMARLEnv class for more details.


Attributes:


viewerviewer Viewer configuration. simsim Physics simulation configuration. seedseed The seed for the random number generator. decimationdecimation Number of control action updates @ sim dt per policy dt. is_finite_horizonis_finite_horizon Whether the learning task is treated as a finite or infinite horizon problem for the agent. episode_length_sepisode_length_s Duration of an episode (in seconds). scenescene Scene settings. eventsevents Event settings. observation_spacesobservation_spaces Observation space definition for each agent. num_observationsnum_observations The dimension of the observation space for each agent. state_spacestate_space State space definition. num_statesnum_states The dimension of the state space from each environment instance. observation_noise_modelobservation_noise_model The noise model to apply to the computed observations from the environment. action_spacesaction_spaces Action space definition for each agent. num_actionsnum_actions The dimension of the action space for each agent. action_noise_modelaction_noise_model The noise model applied to the actions provided to the environment. possible_agentspossible_agents A list of all possible agents the environment could generate. xrxr Configuration for viewing and interacting with the environment through an XR device. log_dirlog_dir Directory for logging experiment artifacts.


Classes:


ui_window_class_typeui_window_class_type alias of BaseEnvWindowBaseEnvWindow


```python
viewerviewerviewer::: ViewerCfgViewerCfg
```

Viewer configuration. Default is ViewerCfg().


```python
simsimsim::: SimulationCfgSimulationCfg
```

Physics simulation configuration. Default is SimulationCfg().


```python
ui_window_class_typeui_window_class_typeui_window_class_type
```

alias of BaseEnvWindowBaseEnvWindow


```python
seedseedseed::: intint ||| NoneNone
```

The seed for the random number generator. Defaults to None, in which case the seed is not set.


> **Note** The seed is set at the beginning of the environment initialization. This ensures that the environment creation is deterministic and behaves similarly across different runs.


```python
decimationdecimationdecimation::: intint
```

Number of control action updates @ sim dt per policy dt.


For instance, if the simulation dt is 0.01s and the policy dt is 0.1s, then the decimation is 10. This means that the control action is updated every 10 simulation steps.


```python
is_finite_horizonis_finite_horizonis_finite_horizon::: boolbool
```

Whether the learning task is treated as a finite or infinite horizon problem for the agent. Defaults to False, which means the task is treated as an infinite horizon problem.


This flag handles the subtleties of finite and infinite horizon tasks:


- **Finite horizon**: no penalty or bootstrapping value is required by the the agent for running out of time. However, the environment still needs to terminate the episode after the time limit is reached.

- **Infinite horizon**: the agent needs to bootstrap the value of the state at the end of the episode. This is done by sending a time-limit (or truncated) done signal to the agent, which triggers this bootstrapping calculation.


If True, then the environment is treated as a finite horizon problem and no time-out (or truncated) done signal is sent to the agent. If False, then the environment is treated as an infinite horizon problem and a time-out (or truncated) done signal is sent to the agent.


> **Note** The base ManagerBasedRLEnvManagerBasedRLEnv class does not use this flag directly. It is used by the environment wrappers to determine what type of done signal to send to the corresponding learning agent.


```python
episode_length_sepisode_length_sepisode_length_s::: floatfloat
```

Duration of an episode (in seconds).


Based on the decimation rate and physics time step, the episode length is calculated as:


episode_length_steps = ceil(episode_length_s / (decimation_rate * physics_time_step))


For example, if the decimation rate is 10, the physics time step is 0.01, and the episode length is 10 seconds, then the episode length in steps is 100.


```python
scenescenescene::: InteractiveSceneCfgInteractiveSceneCfg
```

Scene settings.


Please refer to the isaaclab.scene.InteractiveSceneCfgisaaclab.scene.InteractiveSceneCfg class for more details.


```python
eventseventsevents::: objectobject
```

Event settings. Defaults to None, in which case no events are applied through the event manager.


Please refer to the isaaclab.managers.EventManagerisaaclab.managers.EventManager class for more details.


```python
observation_spacesobservation_spacesobservation_spaces::: dictdict[[[AgentIDAgentID,,, SpaceTypeSpaceType]]]
```

Observation space definition for each agent.


The space can be defined either using Gymnasium spacesspaces (when a more detailed specification of the space is desired) or basic Python data types (for simplicity).


Gymnasium space Python data type BoxBox Integer or list of integers (e.g.: 7, [64, 64, 3]) DiscreteDiscrete Single-element set (e.g.: {2}) MultiDiscreteMultiDiscrete List of single-element sets (e.g.: [{2}, {5}]) DictDict Dictionary (e.g.: {"joints": 7, "rgb": [64, 64, 3], "gripper": {2}}) TupleTuple Tuple (e.g.: (7, [64, 64, 3], {2}))


```python
num_observationsnum_observationsnum_observations::: dictdict[[[AgentIDAgentID,,, intint]]] ||| NoneNone
```

The dimension of the observation space for each agent.


> **Warning** This attribute is deprecated. Use observation_spacesobservation_spaces instead.


```python
state_spacestate_spacestate_space::: SpaceTypeSpaceType
```

State space definition.


The following values are supported:


- -1: All the observations from the different agents are automatically concatenated.

- 0: No state-space will be constructed (state_space is None). This is useful to save computational resources when the algorithm to be trained does not need it.

- greater than 0: Custom state-space dimension to be provided by the task implementation.


The space can be defined either using Gymnasium spacesspaces (when a more detailed specification of the space is desired) or basic Python data types (for simplicity).


Gymnasium space Python data type BoxBox Integer or list of integers (e.g.: 7, [64, 64, 3]) DiscreteDiscrete Single-element set (e.g.: {2}) MultiDiscreteMultiDiscrete List of single-element sets (e.g.: [{2}, {5}]) DictDict Dictionary (e.g.: {"joints": 7, "rgb": [64, 64, 3], "gripper": {2}}) TupleTuple Tuple (e.g.: (7, [64, 64, 3], {2}))


```python
num_statesnum_statesnum_states::: intint ||| NoneNone
```

The dimension of the state space from each environment instance.


> **Warning** This attribute is deprecated. Use state_spacestate_space instead.


```python
observation_noise_modelobservation_noise_modelobservation_noise_model::: dictdict[[[AgentIDAgentID,,, NoiseModelCfgNoiseModelCfg ||| NoneNone]]] ||| NoneNone
```

The noise model to apply to the computed observations from the environment. Default is None, which means no noise is added.


Please refer to the isaaclab.utils.noise.NoiseModelisaaclab.utils.noise.NoiseModel class for more details.


```python
action_spacesaction_spacesaction_spaces::: dictdict[[[AgentIDAgentID,,, SpaceTypeSpaceType]]]
```

Action space definition for each agent.


The space can be defined either using Gymnasium spacesspaces (when a more detailed specification of the space is desired) or basic Python data types (for simplicity).


Gymnasium space Python data type BoxBox Integer or list of integers (e.g.: 7, [64, 64, 3]) DiscreteDiscrete Single-element set (e.g.: {2}) MultiDiscreteMultiDiscrete List of single-element sets (e.g.: [{2}, {5}]) DictDict Dictionary (e.g.: {"joints": 7, "rgb": [64, 64, 3], "gripper": {2}}) TupleTuple Tuple (e.g.: (7, [64, 64, 3], {2}))


```python
num_actionsnum_actionsnum_actions::: dictdict[[[AgentIDAgentID,,, intint]]] ||| NoneNone
```

The dimension of the action space for each agent.


> **Warning** This attribute is deprecated. Use action_spacesaction_spaces instead.


```python
action_noise_modelaction_noise_modelaction_noise_model::: dictdict[[[AgentIDAgentID,,, NoiseModelCfgNoiseModelCfg ||| NoneNone]]] ||| NoneNone
```

The noise model applied to the actions provided to the environment. Default is None, which means no noise is added.


Please refer to the isaaclab.utils.noise.NoiseModelisaaclab.utils.noise.NoiseModel class for more details.


```python
possible_agentspossible_agentspossible_agents::: listlist[[[AgentIDAgentID]]]
```

A list of all possible agents the environment could generate.


The contents of the list cannot be modified during the entire training process.


```python
xrxrxr::: XrCfgXrCfg ||| NoneNone
```

Configuration for viewing and interacting with the environment through an XR device.


```python
log_dirlog_dirlog_dir::: strstr ||| NoneNone
```

Directory for logging experiment artifacts. Defaults to None, in which case no specific log directory is set.


## Mimic Environment


```python
classclassclass isaaclab.envs.isaaclab.envs.isaaclab.envs.ManagerBasedRLMimicEnvManagerBasedRLMimicEnvManagerBasedRLMimicEnv[source][source][source]
```

Bases: ManagerBasedRLEnvManagerBasedRLEnv


The superclass for the Isaac Lab Mimic environments.


This class inherits from ManagerBasedRLEnvManagerBasedRLEnv and provides a template for the functions that need to be defined to run the Isaac Lab Mimic data generation workflow. The Isaac Lab data generation pipeline, inspired by the MimicGen system, enables the generation of new datasets based on a few human collected demonstrations. MimicGen is a novel approach designed to automatically synthesize large-scale, rich datasets from a sparse set of human demonstrations by adapting them to new contexts. It manages to replicate the benefits of large datasets while reducing the immense time and effort usually required to gather extensive human demonstrations.


The MimicGen system works by parsing demonstrations into object-centric segments. It then adapts these segments to new scenes by transforming each segment according to the new scene’s context, stitching them into a coherent trajectory for a robotic end-effector to execute. This approach allows learners to train proficient agents through imitation learning on diverse configurations of scenes, object instances, etc.


```python
Key Features:
```


- Efficient Dataset Generation: Utilizes a small set of human demos to produce large scale demonstrations.

- Broad Applicability: Capable of supporting tasks that require a range of manipulation skills, such as pick-and-place and interacting with articulated objects.

- Dataset Versatility: The synthetic data retains a quality that compares favorably with additional human demos.


Methods:


get_robot_eef_poseget_robot_eef_pose(eef_name[, env_ids]) Get current robot end effector pose. target_eef_pose_to_actiontarget_eef_pose_to_action(...[, ...]) Takes a target pose and gripper action for the end effector controller and returns an action (usually a normalized delta pose action) to try and achieve that target pose. action_to_target_eef_poseaction_to_target_eef_pose(action) Converts action (compatible with env.step) to a target pose for the end effector controller. actions_to_gripper_actionsactions_to_gripper_actions(actions) Extracts the gripper actuation part from a sequence of env actions (compatible with env.step). get_object_posesget_object_poses([env_ids]) Gets the pose of each object relevant to Isaac Lab Mimic data generation in the current scene. get_subtask_start_signalsget_subtask_start_signals([env_ids]) Gets a dictionary of start signal flags for each subtask in a task. get_subtask_term_signalsget_subtask_term_signals([env_ids]) Gets a dictionary of termination signal flags for each subtask in a task. serializeserialize() Save all information needed to re-instantiate this environment in a dictionary. get_navigation_stateget_navigation_state([env_ids]) Optional method. __init____init__(cfg[, render_mode]) Initialize the environment. __new____new__(cls, *args, **kwargs) closeclose() Cleanup for the environment. export_IO_descriptorsexport_IO_descriptors([output_dir]) Export the IO descriptors for the environment. load_managersload_managers() Load the managers for the environment. renderrender([recompute]) Run rendering without stepping through the physics. resetreset([seed, env_ids, options]) Resets the specified environments and returns observations. reset_toreset_to(state, env_ids[, seed, is_relative]) Resets specified environments to provided states. seedseed([seed]) Set the seed for the environment. setup_manager_visualizerssetup_manager_visualizers() Creates live visualizers for manager terms. stepstep(action) Execute one time-step of the environment's dynamics and reset terminated environments.


Attributes:


devicedevice The device on which the environment is running. get_IO_descriptorsget_IO_descriptors Get the IO descriptors for the environment. is_vector_envis_vector_env Whether the environment is a vectorized environment. max_episode_lengthmax_episode_length Maximum episode length in environment steps. max_episode_length_smax_episode_length_s Maximum episode length in seconds. metadatametadata Metadata for the environment. num_envsnum_envs The number of instances of the environment that are running. physics_dtphysics_dt The physics time-step (in s). step_dtstep_dt The environment stepping time-step (in s). cfgcfg Configuration for the environment.


```python
get_robot_eef_poseget_robot_eef_poseget_robot_eef_pose((eef_nameeef_nameeef_name::: strstrstr, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Get current robot end effector pose. Should be the same frame as used by the robot end-effector controller.


**Parameters:**
 — eef_name – Name of the end effector. env_ids – Environment indices to get the pose for. If None, all envs are considered.


**Returns:**
 — A torch.Tensor eef pose matrix. Shape is (len(env_ids), 4, 4)


```python
target_eef_pose_to_actiontarget_eef_pose_to_actiontarget_eef_pose_to_action((target_eef_pose_dicttarget_eef_pose_dicttarget_eef_pose_dict::: dictdictdict, gripper_action_dictgripper_action_dictgripper_action_dict::: dictdictdict, action_noise_dictaction_noise_dictaction_noise_dict::: dict | Nonedictdict ||| NoneNone === NoneNoneNone, env_idenv_idenv_id::: intintint === 000)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Takes a target pose and gripper action for the end effector controller and returns an action (usually a normalized delta pose action) to try and achieve that target pose. Noise is added to the target pose action if specified.


**Parameters:**
 — target_eef_pose_dict – Dictionary of 4x4 target eef pose for each end-effector. gripper_action_dict – Dictionary of gripper actions for each end-effector. action_noise_dict – Noise to add to the action. If None, no noise is added. env_id – Environment index to compute the action for.


**Returns:**
 — An action torch.Tensor that’s compatible with env.step().


```python
action_to_target_eef_poseaction_to_target_eef_poseaction_to_target_eef_pose((actionactionaction::: torch.Tensortorch.Tensortorch.Tensor)) → dict[str, torch.Tensor]→→ dict[str, torch.Tensor]dictdict[[[strstr,,, torch.Tensortorch.Tensor]]][source][source][source]
```

Converts action (compatible with env.step) to a target pose for the end effector controller. Inverse of @target_eef_pose_to_action. Usually used to infer a sequence of target controller poses from a demonstration trajectory using the recorded actions.


**Parameters:**
 — action – Environment action. Shape is (num_envs, action_dim).


**Returns:**
 — A dictionary of eef pose torch.Tensor that @action corresponds to.


```python
actions_to_gripper_actionsactions_to_gripper_actionsactions_to_gripper_actions((actionsactionsactions::: torch.Tensortorch.Tensortorch.Tensor)) → dict[str, torch.Tensor]→→ dict[str, torch.Tensor]dictdict[[[strstr,,, torch.Tensortorch.Tensor]]][source][source][source]
```

Extracts the gripper actuation part from a sequence of env actions (compatible with env.step).


**Parameters:**
 — actions – environment actions. The shape is (num_envs, num steps in a demo, action_dim).


**Returns:**
 — A dictionary of torch.Tensor gripper actions. Key to each dict is an eef_name.


```python
get_object_posesget_object_posesget_object_poses((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Gets the pose of each object relevant to Isaac Lab Mimic data generation in the current scene.


**Parameters:**
 — env_ids – Environment indices to get the pose for. If None, all envs are considered.


**Returns:**
 — A dictionary that maps object names to object pose matrix (4x4 torch.Tensor)


```python
get_subtask_start_signalsget_subtask_start_signalsget_subtask_start_signals((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone)) → dict[str, torch.Tensor]→→ dict[str, torch.Tensor]dictdict[[[strstr,,, torch.Tensortorch.Tensor]]][source][source][source]
```

Gets a dictionary of start signal flags for each subtask in a task. The flag is 1 when the subtask has started and 0 otherwise. The implementation of this method is required if intending to enable automatic subtask start signal annotation when running the dataset annotation tool. This method can be kept unimplemented if intending to use manual subtask start signal annotation.


**Parameters:**
 — env_ids – Environment indices to get the start signals for. If None, all envs are considered.


**Returns:**
 — A dictionary start signal flags (False or True) for each subtask.


```python
get_subtask_term_signalsget_subtask_term_signalsget_subtask_term_signals((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone)) → dict[str, torch.Tensor]→→ dict[str, torch.Tensor]dictdict[[[strstr,,, torch.Tensortorch.Tensor]]][source][source][source]
```

Gets a dictionary of termination signal flags for each subtask in a task. The flag is 1 when the subtask has been completed and 0 otherwise. The implementation of this method is required if intending to enable automatic subtask term signal annotation when running the dataset annotation tool. This method can be kept unimplemented if intending to use manual subtask term signal annotation.


**Parameters:**
 — env_ids – Environment indices to get the termination signals for. If None, all envs are considered.


**Returns:**
 — A dictionary termination signal flags (False or True) for each subtask.


```python
serializeserializeserialize(())[source][source][source]
```

Save all information needed to re-instantiate this environment in a dictionary. This is the same as @env_meta - environment metadata stored in hdf5 datasets, and used in utils/env_utils.py.


```python
get_navigation_stateget_navigation_stateget_navigation_state((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone)) → dict[str, torch.Tensor]→→ dict[str, torch.Tensor]dictdict[[[strstr,,, torch.Tensortorch.Tensor]]][source][source][source]
```

Optional method. Only required when using navigation controller locomanipulation data generation.


Gets the navigation state of the robot. Required when use of the navigation controller is enabled. The navigation state includes a boolean flag “is_navigating” to indicate when the robot is under control by the navigation controller, and a boolean flag “navigation_goal_reached” to indicate when the navigation goal has been reached.


**Parameters:**
 — env_ids – The environment index to get the navigation state for. If None, all envs are considered.


**Returns:**
 — A dictionary that of navigation state flags (False or True).


```python
__init____init____init__((cfgcfgcfg::: ManagerBasedRLEnvCfgManagerBasedRLEnvCfgManagerBasedRLEnvCfg, render_moderender_moderender_mode::: str | Nonestrstr ||| NoneNone === NoneNoneNone, ******kwargskwargskwargs))
```

Initialize the environment.


**Parameters:**
 — cfg – The configuration for the environment. render_mode – The render mode for the environment. Defaults to None, which is similar to "human".


```python
staticstaticstatic __new____new____new__((clsclscls, ***argsargsargs::: AnyAnyAny, ******kwargskwargskwargs::: AnyAnyAny)) → Any→→ AnyAnyAny
```


```python
closecloseclose(())
```

Cleanup for the environment.


```python
propertypropertyproperty devicedevicedevice
```

The device on which the environment is running.


```python
export_IO_descriptorsexport_IO_descriptorsexport_IO_descriptors((output_diroutput_diroutput_dir::: str | Nonestrstr ||| NoneNone === NoneNoneNone))
```

Export the IO descriptors for the environment.


**Parameters:**
 — output_dir – The directory to export the IO descriptors to.


```python
propertypropertyproperty get_IO_descriptorsget_IO_descriptorsget_IO_descriptors
```

Get the IO descriptors for the environment.


**Returns:**
 — A dictionary with keys as the group names and values as the IO descriptors.


```python
is_vector_envis_vector_envis_vector_env::: ClassVarClassVar[[[boolbool]]] === TrueTrue
```

Whether the environment is a vectorized environment.


```python
load_managersload_managersload_managers(())
```

Load the managers for the environment.


This function is responsible for creating the various managers (action, observation, events, etc.) for the environment. Since the managers require access to physics handles, they can only be created after the simulator is reset (i.e. played for the first time).


> **Note** In case of standalone application (when running simulator from Python), the function is called automatically when the class is initialized. However, in case of extension mode, the user must call this function manually after the simulator is reset. This is because the simulator is only reset when the user calls SimulationContext.reset_async() and it isn’t possible to call async functions in the constructor.


```python
propertypropertyproperty max_episode_lengthmax_episode_lengthmax_episode_length::: intint
```

Maximum episode length in environment steps.


```python
propertypropertyproperty max_episode_length_smax_episode_length_smax_episode_length_s::: floatfloat
```

Maximum episode length in seconds.


```python
metadatametadatametadata::: ClassVarClassVar[[[dictdict[[[strstr,,, AnyAny]]]]]] === {'render_modes':{'render_modes': [None,[None, 'human','human', 'rgb_array']}'rgb_array']}
```

Metadata for the environment.


```python
propertypropertyproperty num_envsnum_envsnum_envs::: intint
```

The number of instances of the environment that are running.


```python
propertypropertyproperty physics_dtphysics_dtphysics_dt::: floatfloat
```

The physics time-step (in s).


This is the lowest time-decimation at which the simulation is happening.


```python
renderrenderrender((recomputerecomputerecompute::: boolboolbool === FalseFalseFalse)) → ndarray | None→→ ndarray | Nonendarrayndarray ||| NoneNone
```

Run rendering without stepping through the physics.


By convention, if mode is:


- **human**: Render to the current display and return nothing. Usually for human consumption.

- **rgb_array**: Return a numpy.ndarray with shape (x, y, 3), representing RGB values for an x-by-y pixel image, suitable for turning into a video.


**Parameters:**
 — recompute – Whether to force a render even if the simulator has already rendered the scene. Defaults to False.


**Returns:**
 — The rendered image as a numpy array if mode is “rgb_array”. Otherwise, returns None.


**Raises:**
 — RuntimeErrorRuntimeError – If mode is set to “rgb_data” and simulation render mode does not support it. In this case, the simulation render mode must be set to RenderMode.PARTIAL_RENDERING or RenderMode.FULL_RENDERING. NotImplementedErrorNotImplementedError – If an unsupported rendering mode is specified.


```python
resetresetreset((seedseedseed::: int | Noneintint ||| NoneNone === NoneNoneNone, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone, optionsoptionsoptions::: dict[str, Any] | Nonedictdict[[[strstr,,, AnyAny]]] ||| NoneNone === NoneNoneNone)) → tuple[Dict[str, torch.Tensor | Dict[str, torch.Tensor]], dict]→→ tuple[Dict[str, torch.Tensor | Dict[str, torch.Tensor]], dict]tupletuple[[[DictDict[[[strstr,,, torch.Tensortorch.Tensor ||| DictDict[[[strstr,,, torch.Tensortorch.Tensor]]]]]],,, dictdict]]]
```

Resets the specified environments and returns observations.


This function calls the _reset_idx() function to reset the specified environments. However, certain operations, such as procedural terrain generation, that happened during initialization are not repeated.


**Parameters:**
 — seed – The seed to use for randomization. Defaults to None, in which case the seed is not set. env_ids – The environment ids to reset. Defaults to None, in which case all environments are reset. options – Additional information to specify how the environment is reset. Defaults to None. Note This argument is used for compatibility with Gymnasium environment definition.


**Returns:**
 — A tuple containing the observations and extras.


```python
reset_toreset_toreset_to((statestatestate::: dict[str, dict[str, dict[str, torch.Tensor]]]dictdict[[[strstr,,, dictdict[[[strstr,,, dictdict[[[strstr,,, torch.Tensortorch.Tensor]]]]]]]]], env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone, seedseedseed::: int | Noneintint ||| NoneNone === NoneNoneNone, is_relativeis_relativeis_relative::: boolboolbool === FalseFalseFalse))
```

Resets specified environments to provided states.


This function resets the environments to the provided states. The state is a dictionary containing the state of the scene entities. Please refer to InteractiveScene.get_state() for the format.


The function is different from the reset()reset() function as it resets the environments to specific states, instead of using the randomization events for resetting the environments.


**Parameters:**
 — state – The state to reset the specified environments to. Please refer to InteractiveScene.get_state() for the format. env_ids – The environment ids to reset. Defaults to None, in which case all environments are reset. seed – The seed to use for randomization. Defaults to None, in which case the seed is not set. is_relative – If set to True, the state is considered relative to the environment origins. Defaults to False.


```python
staticstaticstatic seedseedseed((seedseedseed::: intintint === -1-1-1)) → int→→ intintint
```

Set the seed for the environment.


**Parameters:**
 — seed – The seed for random generator. Defaults to -1.


**Returns:**
 — The seed used for random generator.


```python
setup_manager_visualizerssetup_manager_visualizerssetup_manager_visualizers(())
```

Creates live visualizers for manager terms.


```python
stepstepstep((actionactionaction::: torch.Tensortorch.Tensortorch.Tensor)) → tuple[Dict[str, torch.Tensor | Dict[str, torch.Tensor]], torch.Tensor, torch.Tensor, torch.Tensor, dict]→→ tuple[Dict[str, torch.Tensor | Dict[str, torch.Tensor]], torch.Tensor, torch.Tensor, torch.Tensor, dict]tupletuple[[[DictDict[[[strstr,,, torch.Tensortorch.Tensor ||| DictDict[[[strstr,,, torch.Tensortorch.Tensor]]]]]],,, torch.Tensortorch.Tensor,,, torch.Tensortorch.Tensor,,, torch.Tensortorch.Tensor,,, dictdict]]]
```

Execute one time-step of the environment’s dynamics and reset terminated environments.


Unlike the ManagerBasedEnv.stepManagerBasedEnv.step class, the function performs the following operations:


1. Process the actions.

2. Perform physics stepping.

3. Perform rendering if gui is enabled.

4. Update the environment counters and compute the rewards and terminations.

5. Reset the environments that terminated.

6. Compute the observations.

7. Return the observations, rewards, resets and extras.


**Parameters:**
 — action – The actions to apply on the environment. Shape is (num_envs, action_dim).


**Returns:**
 — A tuple containing the observations, rewards, resets (terminated and truncated) and extras.


```python
propertypropertyproperty step_dtstep_dtstep_dt::: floatfloat
```

The environment stepping time-step (in s).


This is the time-step at which the environment steps forward.


```python
cfgcfgcfg::: ManagerBasedRLEnvCfgManagerBasedRLEnvCfg
```

Configuration for the environment.


```python
classclassclass isaaclab.envs.isaaclab.envs.isaaclab.envs.MimicEnvCfgMimicEnvCfgMimicEnvCfg[source][source][source]
```

Bases: objectobject


Configuration class for the Mimic environment integration.


This class consolidates various configuration aspects for the Isaac Lab Mimic data generation pipeline.


```python
classclassclass isaaclab.envs.isaaclab.envs.isaaclab.envs.SubTaskConfigSubTaskConfigSubTaskConfig[source][source][source]
```

Bases: objectobject


Configuration settings for specifying subtasks used in Mimic environments.


Attributes:


object_refobject_ref Reference to the object involved in this subtask. subtask_term_signalsubtask_term_signal Subtask termination signal name. selection_strategyselection_strategy Strategy for selecting a subtask segment. selection_strategy_kwargsselection_strategy_kwargs Additional arguments to the selected strategy. first_subtask_start_offset_rangefirst_subtask_start_offset_range Range for start offset of the first subtask. subtask_start_offset_rangesubtask_start_offset_range Range for start offset of the subtask (only used if use_skillgen is True) subtask_term_offset_rangesubtask_term_offset_range Range for offsetting subtask termination. action_noiseaction_noise Amplitude of action noise applied. num_interpolation_stepsnum_interpolation_steps Number of steps for interpolation between waypoints. num_fixed_stepsnum_fixed_steps Number of fixed steps for the subtask. apply_noise_during_interpolationapply_noise_during_interpolation Whether to apply noise during interpolation. descriptiondescription Description of the subtask next_subtask_descriptionnext_subtask_description Instructions for the next subtask


```python
object_refobject_refobject_ref::: strstr
```

Reference to the object involved in this subtask.


Set to None if no object is involved (this is rarely the case).


```python
subtask_term_signalsubtask_term_signalsubtask_term_signal::: strstr
```

Subtask termination signal name.


```python
selection_strategyselection_strategyselection_strategy::: strstr
```

Strategy for selecting a subtask segment.


```python
Can be one of:
```


- ‘random’

- ‘nearest_neighbor_object’

- ‘nearest_neighbor_robot_distance’


> **Note** For ‘nearest_neighbor_object’ and ‘nearest_neighbor_robot_distance’, the subtask needs to have ‘object_ref’ set to a value other than ‘None’. These strategies typically yield higher success rates than the default ‘random’ strategy when object_ref is set.


```python
selection_strategy_kwargsselection_strategy_kwargsselection_strategy_kwargs::: dictdict
```

Additional arguments to the selected strategy. See details on each strategy in source/isaaclab_mimic/isaaclab_mimic/datagen/selection_strategy.py Arguments will be passed through to the select_source_demo method.


```python
first_subtask_start_offset_rangefirst_subtask_start_offset_rangefirst_subtask_start_offset_range::: tupletuple
```

Range for start offset of the first subtask.


```python
subtask_start_offset_rangesubtask_start_offset_rangesubtask_start_offset_range::: tupletuple
```

Range for start offset of the subtask (only used if use_skillgen is True)


Note: This value overrides the first_subtask_start_offset_range when skillgen is enabled


```python
subtask_term_offset_rangesubtask_term_offset_rangesubtask_term_offset_range::: tupletuple
```

Range for offsetting subtask termination.


```python
action_noiseaction_noiseaction_noise::: floatfloat
```

Amplitude of action noise applied.


```python
num_interpolation_stepsnum_interpolation_stepsnum_interpolation_steps::: intint
```

Number of steps for interpolation between waypoints.


```python
num_fixed_stepsnum_fixed_stepsnum_fixed_steps::: intint
```

Number of fixed steps for the subtask.


```python
apply_noise_during_interpolationapply_noise_during_interpolationapply_noise_during_interpolation::: boolbool
```

Whether to apply noise during interpolation.


```python
descriptiondescriptiondescription::: strstr
```

Description of the subtask


```python
next_subtask_descriptionnext_subtask_descriptionnext_subtask_description::: strstr
```

Instructions for the next subtask


```python
classclassclass isaaclab.envs.isaaclab.envs.isaaclab.envs.SubTaskConstraintConfigSubTaskConstraintConfigSubTaskConstraintConfig[source][source][source]
```

Bases: objectobject


Configuration settings for specifying subtask constraints used in multi-eef Mimic environments.


Attributes:


eef_subtask_constraint_tupleeef_subtask_constraint_tuple List of associated subtasks tuples in order. constraint_typeconstraint_type Type of constraint to apply between subtasks. sequential_min_time_diffsequential_min_time_diff Minimum time difference between two sequential subtasks finishing. coordination_schemecoordination_scheme Scheme to use for coordinating subtasks. coordination_scheme_pos_noise_scalecoordination_scheme_pos_noise_scale Scale of position noise to apply during coordination. coordination_scheme_rot_noise_scalecoordination_scheme_rot_noise_scale Scale of rotation noise to apply during coordination. coordination_synchronize_startcoordination_synchronize_start Whether subtasks should start at the same time.


Methods:


generate_runtime_subtask_constraintsgenerate_runtime_subtask_constraints() Populate expanded task constraints dictionary based on the task constraint config.


```python
eef_subtask_constraint_tupleeef_subtask_constraint_tupleeef_subtask_constraint_tuple::: listlist[[[tupletuple[[[strstr,,, intint]]]]]]
```

List of associated subtasks tuples in order.


The first element of the tuple refers to the eef name. The second element of the tuple refers to the subtask index of the eef.


```python
constraint_typeconstraint_typeconstraint_type::: SubTaskConstraintTypeSubTaskConstraintType
```

Type of constraint to apply between subtasks.


```python
sequential_min_time_diffsequential_min_time_diffsequential_min_time_diff::: intint
```

Minimum time difference between two sequential subtasks finishing.


The second subtask will execute until sequential_min_time_diff steps left in its subtask trajectory and wait until the first (preconditioned) subtask is finished to continue executing the rest. If set to -1, the second subtask will start only after the first subtask is finished.


```python
coordination_schemecoordination_schemecoordination_scheme::: SubTaskConstraintCoordinationSchemeSubTaskConstraintCoordinationScheme
```

Scheme to use for coordinating subtasks.


```python
coordination_scheme_pos_noise_scalecoordination_scheme_pos_noise_scalecoordination_scheme_pos_noise_scale::: floatfloat
```

Scale of position noise to apply during coordination.


```python
coordination_scheme_rot_noise_scalecoordination_scheme_rot_noise_scalecoordination_scheme_rot_noise_scale::: floatfloat
```

Scale of rotation noise to apply during coordination.


```python
coordination_synchronize_startcoordination_synchronize_startcoordination_synchronize_start::: boolbool
```

Whether subtasks should start at the same time.


```python
generate_runtime_subtask_constraintsgenerate_runtime_subtask_constraintsgenerate_runtime_subtask_constraints(())[source][source][source]
```

Populate expanded task constraints dictionary based on the task constraint config. The task constraint config contains the configurations set by the user. While the task_constraints_dict contains flags used to implement the constraint logic in this class.


The task_constraint_configs may include the following types: - “sequential” - “coordination”


```python
For a “sequential” constraint:
```


- Data from task_constraint_configs is added to task_constraints_dict as “sequential former” task constraint.

- The opposite constraint, of type “sequential latter”, is also added to task_constraints_dict.

- Additionally, a (“fulfilled”, Bool) key-value pair is added to task_constraints_dict.

- This is used to check if the precondition (i.e., the sequential former task) has been met.

- Until the “fulfilled” flag in “sequential latter” is set by “sequential former”,the “sequential latter” subtask will remain paused.


```python
For a “coordination” constraint:
```


- Data from task_constraint_configs is added to task_constraints_dict.

- The opposite constraint, of type “coordination”, is also added to task_constraints_dict.

- The number of synchronous steps is set to the minimum of subtask_len and concurrent_subtask_len.

- This ensures both concurrent tasks end at the same time step.

- A “selected_src_demo_ind” and “transform” field are used to ensure the transforms used by both subtasks are the same.


## Common


```python
classclassclass isaaclab.envs.isaaclab.envs.isaaclab.envs.ViewerCfgViewerCfgViewerCfg[source][source][source]
```

Configuration of the scene viewport camera.


Attributes:


eyeeye Initial camera position (in m). lookatlookat Initial camera target position (in m). cam_prim_pathcam_prim_path The camera prim path to record images from. resolutionresolution The resolution (width, height) of the camera specified using cam_prim_pathcam_prim_path. origin_typeorigin_type The frame in which the camera position (eye) and target (lookat) are defined in. env_indexenv_index The environment index for frame origin. asset_nameasset_name The asset name in the interactive scene for the frame origin. body_namebody_name The name of the body in asset_nameasset_name in the interactive scene for the frame origin.


```python
eyeeyeeye::: tupletuple[[[floatfloat,,, floatfloat,,, floatfloat]]]
```

Initial camera position (in m). Default is (7.5, 7.5, 7.5).


```python
lookatlookatlookat::: tupletuple[[[floatfloat,,, floatfloat,,, floatfloat]]]
```

Initial camera target position (in m). Default is (0.0, 0.0, 0.0).


```python
cam_prim_pathcam_prim_pathcam_prim_path::: strstr
```

The camera prim path to record images from. Default is “/OmniverseKit_Persp”, which is the default camera in the viewport.


```python
resolutionresolutionresolution::: tupletuple[[[intint,,, intint]]]
```

The resolution (width, height) of the camera specified using cam_prim_pathcam_prim_path. Default is (1280, 720).


```python
origin_typeorigin_typeorigin_type::: LiteralLiteral[[['world''world''world',,, 'env''env''env',,, 'asset_root''asset_root''asset_root',,, 'asset_body''asset_body''asset_body']]]
```

The frame in which the camera position (eye) and target (lookat) are defined in. Default is “world”.


Available options are:


- `"world"`: The origin of the world.

- `"env"`: The origin of the environment defined by [env_index](#isaaclab.envs.ViewerCfg.env_index).

- `"asset_root"`: The center of the asset defined by [asset_name](#isaaclab.envs.ViewerCfg.asset_name) in environment [env_index](#isaaclab.envs.ViewerCfg.env_index).

- `"asset_body"`: The center of the body defined by [body_name](#isaaclab.envs.ViewerCfg.body_name) in asset defined by [asset_name](#isaaclab.envs.ViewerCfg.asset_name) in environment [env_index](#isaaclab.envs.ViewerCfg.env_index).


```python
env_indexenv_indexenv_index::: intint
```

The environment index for frame origin. Default is 0.


This quantity is only effective if origin is set to “env” or “asset_root”.


```python
asset_nameasset_nameasset_name::: strstr ||| NoneNone
```

The asset name in the interactive scene for the frame origin. Default is None.


This quantity is only effective if origin is set to “asset_root”.


```python
body_namebody_namebody_name::: strstr ||| NoneNone
```

The name of the body in asset_nameasset_name in the interactive scene for the frame origin. Default is None.


This quantity is only effective if origin is set to “asset_body”.


