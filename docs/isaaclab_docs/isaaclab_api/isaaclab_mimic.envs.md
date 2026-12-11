# isaaclab_mimic.envs


# isaaclab_mimic.envs


Sub-package with environment wrappers for Isaac Lab Mimic.


Classes


| isaaclab_mimic.envs.franka_stack_ik_rel_mimic_env.FrankaCubeStackIKRelMimicEnvisaaclab_mimic.envs.franka_stack_ik_rel_mimic_env.FrankaCubeStackIKRelMimicEnv | Isaac Lab Mimic environment wrapper class for Franka Cube Stack IK Rel env. |

|---|---|

| isaaclab_mimic.envs.franka_stack_ik_rel_mimic_env_cfg.FrankaCubeStackIKRelMimicEnvCfgisaaclab_mimic.envs.franka_stack_ik_rel_mimic_env_cfg.FrankaCubeStackIKRelMimicEnvCfg | Isaac Lab Mimic environment config class for Franka Cube Stack IK Rel env. |

| isaaclab_mimic.envs.franka_stack_ik_abs_mimic_env.FrankaCubeStackIKAbsMimicEnvisaaclab_mimic.envs.franka_stack_ik_abs_mimic_env.FrankaCubeStackIKAbsMimicEnv | Isaac Lab Mimic environment wrapper class for Franka Cube Stack IK Abs env. |

| isaaclab_mimic.envs.franka_stack_ik_abs_mimic_env_cfg.FrankaCubeStackIKAbsMimicEnvCfgisaaclab_mimic.envs.franka_stack_ik_abs_mimic_env_cfg.FrankaCubeStackIKAbsMimicEnvCfg | Isaac Lab Mimic environment config class for Franka Cube Stack IK Abs env. |

| isaaclab_mimic.envs.galbot_stack_rmp_rel_mimic_env.RmpFlowGalbotCubeStackRelMimicEnvisaaclab_mimic.envs.galbot_stack_rmp_rel_mimic_env.RmpFlowGalbotCubeStackRelMimicEnv | Isaac Lab Mimic environment wrapper class for Galbot Cube Stack RmpFlow Rel env. |

| isaaclab_mimic.envs.galbot_stack_rmp_rel_mimic_env_cfg.RmpFlowGalbotLeftArmGripperCubeStackRelMimicEnvCfgisaaclab_mimic.envs.galbot_stack_rmp_rel_mimic_env_cfg.RmpFlowGalbotLeftArmGripperCubeStackRelMimicEnvCfg | Isaac Lab Mimic environment config class for Galbot Gripper Cube Stack IK Rel env. |

| isaaclab_mimic.envs.galbot_stack_rmp_rel_mimic_env_cfg.RmpFlowGalbotRightArmSuctionCubeStackRelMimicEnvCfgisaaclab_mimic.envs.galbot_stack_rmp_rel_mimic_env_cfg.RmpFlowGalbotRightArmSuctionCubeStackRelMimicEnvCfg | Isaac Lab Mimic environment config class for Galbot Suction Gripper Cube Stack RmpFlow Rel env. |

| isaaclab_mimic.envs.galbot_stack_rmp_abs_mimic_env.RmpFlowGalbotCubeStackAbsMimicEnvisaaclab_mimic.envs.galbot_stack_rmp_abs_mimic_env.RmpFlowGalbotCubeStackAbsMimicEnv | Isaac Lab Mimic environment wrapper class for Galbot Cube Stack RmpFlow Absolute env. |

| isaaclab_mimic.envs.galbot_stack_rmp_abs_mimic_env_cfg.RmpFlowGalbotLeftArmGripperCubeStackAbsMimicEnvCfgisaaclab_mimic.envs.galbot_stack_rmp_abs_mimic_env_cfg.RmpFlowGalbotLeftArmGripperCubeStackAbsMimicEnvCfg | Isaac Lab Mimic environment config class for Galbot Gripper Cube Stack IK Rel env. |

| isaaclab_mimic.envs.galbot_stack_rmp_abs_mimic_env_cfg.RmpFlowGalbotRightArmSuctionCubeStackAbsMimicEnvCfgisaaclab_mimic.envs.galbot_stack_rmp_abs_mimic_env_cfg.RmpFlowGalbotRightArmSuctionCubeStackAbsMimicEnvCfg | Isaac Lab Mimic environment config class for Galbot Suction Gripper Cube Stack RmpFlow Abs env. |

| isaaclab_mimic.envs.pick_place_mimic_env.PickPlaceRelMimicEnvisaaclab_mimic.envs.pick_place_mimic_env.PickPlaceRelMimicEnv | Isaac Lab Mimic environment wrapper class for DiffIK / RmpFlow Relative Pose Control env. |

| isaaclab_mimic.envs.pick_place_mimic_env.PickPlaceAbsMimicEnvisaaclab_mimic.envs.pick_place_mimic_env.PickPlaceAbsMimicEnv | Isaac Lab Mimic environment wrapper class for DiffIK / RmpFlow Absolute Pose Control env. |

| isaaclab_mimic.envs.agibot_place_upright_mug_mimic_env_cfg.RmpFlowAgibotPlaceUprightMugMimicEnvCfgisaaclab_mimic.envs.agibot_place_upright_mug_mimic_env_cfg.RmpFlowAgibotPlaceUprightMugMimicEnvCfg | Isaac Lab Mimic environment config class for Agibot Place Upright Mug env. |

| isaaclab_mimic.envs.agibot_place_toy2box_mimic_env_cfg.RmpFlowAgibotPlaceToy2BoxMimicEnvCfgisaaclab_mimic.envs.agibot_place_toy2box_mimic_env_cfg.RmpFlowAgibotPlaceToy2BoxMimicEnvCfg | Isaac Lab Mimic environment config class for Agibot Place Toy2Box env. |


## Franka Environments


### Franka Cube Stack IK Rel Mimic Env


```python
classclassclass isaaclab_mimic.envs.franka_stack_ik_rel_mimic_env.isaaclab_mimic.envs.franka_stack_ik_rel_mimic_env.isaaclab_mimic.envs.franka_stack_ik_rel_mimic_env.FrankaCubeStackIKRelMimicEnvFrankaCubeStackIKRelMimicEnvFrankaCubeStackIKRelMimicEnv[source][source][source]
```

Bases: ManagerBasedRLMimicEnvManagerBasedRLMimicEnv


Isaac Lab Mimic environment wrapper class for Franka Cube Stack IK Rel env.


Methods:


get_robot_eef_poseget_robot_eef_pose(eef_name[, env_ids]) Get current robot end effector pose. target_eef_pose_to_actiontarget_eef_pose_to_action(...[, ...]) Takes a target pose and gripper action for the end effector controller and returns an action (usually a normalized delta pose action) to try and achieve that target pose. action_to_target_eef_poseaction_to_target_eef_pose(action) Converts action (compatible with env.step) to a target pose for the end effector controller. actions_to_gripper_actionsactions_to_gripper_actions(actions) Extracts the gripper actuation part from a sequence of env actions (compatible with env.step). get_subtask_term_signalsget_subtask_term_signals([env_ids]) Gets a dictionary of termination signal flags for each subtask in a task. get_expected_attached_objectget_expected_attached_object(eef_name, ...) (SkillGen) Return the expected attached object for the given EEF/subtask. __init____init__(cfg[, render_mode]) Initialize the environment. __new____new__(cls, *args, **kwargs) closeclose() Cleanup for the environment. export_IO_descriptorsexport_IO_descriptors([output_dir]) Export the IO descriptors for the environment. get_navigation_stateget_navigation_state([env_ids]) Optional method. get_object_posesget_object_poses([env_ids]) Gets the pose of each object relevant to Isaac Lab Mimic data generation in the current scene. get_subtask_start_signalsget_subtask_start_signals([env_ids]) Gets a dictionary of start signal flags for each subtask in a task. load_managersload_managers() Load the managers for the environment. renderrender([recompute]) Run rendering without stepping through the physics. resetreset([seed, env_ids, options]) Resets the specified environments and returns observations. reset_toreset_to(state, env_ids[, seed, is_relative]) Resets specified environments to provided states. seedseed([seed]) Set the seed for the environment. serializeserialize() Save all information needed to re-instantiate this environment in a dictionary. setup_manager_visualizerssetup_manager_visualizers() Creates live visualizers for manager terms. stepstep(action) Execute one time-step of the environment's dynamics and reset terminated environments.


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
 — target_eef_pose_dict – Dictionary of 4x4 target eef pose for each end-effector. gripper_action_dict – Dictionary of gripper actions for each end-effector. noise – Noise to add to the action. If None, no noise is added. env_id – Environment index to get the action for.


**Returns:**
 — An action torch.Tensor that’s compatible with env.step().


```python
action_to_target_eef_poseaction_to_target_eef_poseaction_to_target_eef_pose((actionactionaction::: torch.Tensortorch.Tensortorch.Tensor)) → dict[str, torch.Tensor]→→ dict[str, torch.Tensor]dictdict[[[strstr,,, torch.Tensortorch.Tensor]]][source][source][source]
```

Converts action (compatible with env.step) to a target pose for the end effector controller. Inverse of @target_eef_pose_to_action. Usually used to infer a sequence of target controller poses from a demonstration trajectory using the recorded actions.


**Parameters:**
 — action – Environment action. Shape is (num_envs, action_dim)


**Returns:**
 — A dictionary of eef pose torch.Tensor that @action corresponds to


```python
actions_to_gripper_actionsactions_to_gripper_actionsactions_to_gripper_actions((actionsactionsactions::: torch.Tensortorch.Tensortorch.Tensor)) → dict[str, torch.Tensor]→→ dict[str, torch.Tensor]dictdict[[[strstr,,, torch.Tensortorch.Tensor]]][source][source][source]
```

Extracts the gripper actuation part from a sequence of env actions (compatible with env.step).


**Parameters:**
 — actions – environment actions. The shape is (num_envs, num steps in a demo, action_dim).


**Returns:**
 — A dictionary of torch.Tensor gripper actions. Key to each dict is an eef_name.


```python
get_subtask_term_signalsget_subtask_term_signalsget_subtask_term_signals((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone)) → dict[str, torch.Tensor]→→ dict[str, torch.Tensor]dictdict[[[strstr,,, torch.Tensortorch.Tensor]]][source][source][source]
```

Gets a dictionary of termination signal flags for each subtask in a task. The flag is 1 when the subtask has been completed and 0 otherwise. The implementation of this method is required if intending to enable automatic subtask term signal annotation when running the dataset annotation tool. This method can be kept unimplemented if intending to use manual subtask term signal annotation.


**Parameters:**
 — env_ids – Environment indices to get the termination signals for. If None, all envs are considered.


**Returns:**
 — A dictionary termination signal flags (False or True) for each subtask.


```python
get_expected_attached_objectget_expected_attached_objectget_expected_attached_object((eef_nameeef_nameeef_name::: strstrstr, subtask_indexsubtask_indexsubtask_index::: intintint, env_cfgenv_cfgenv_cfg)) → str | None→→ str | Nonestrstr ||| NoneNone[source][source][source]
```

(SkillGen) Return the expected attached object for the given EEF/subtask.


Assumes ‘stack’ subtasks place the object grasped in the preceding ‘grasp’ subtask. Returns None for ‘grasp’ (or others) at subtask start.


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
get_navigation_stateget_navigation_stateget_navigation_state((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone)) → dict[str, torch.Tensor]→→ dict[str, torch.Tensor]dictdict[[[strstr,,, torch.Tensortorch.Tensor]]]
```

Optional method. Only required when using navigation controller locomanipulation data generation.


Gets the navigation state of the robot. Required when use of the navigation controller is enabled. The navigation state includes a boolean flag “is_navigating” to indicate when the robot is under control by the navigation controller, and a boolean flag “navigation_goal_reached” to indicate when the navigation goal has been reached.


**Parameters:**
 — env_ids – The environment index to get the navigation state for. If None, all envs are considered.


**Returns:**
 — A dictionary that of navigation state flags (False or True).


```python
get_object_posesget_object_posesget_object_poses((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))
```

Gets the pose of each object relevant to Isaac Lab Mimic data generation in the current scene.


**Parameters:**
 — env_ids – Environment indices to get the pose for. If None, all envs are considered.


**Returns:**
 — A dictionary that maps object names to object pose matrix (4x4 torch.Tensor)


```python
get_subtask_start_signalsget_subtask_start_signalsget_subtask_start_signals((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone)) → dict[str, torch.Tensor]→→ dict[str, torch.Tensor]dictdict[[[strstr,,, torch.Tensortorch.Tensor]]]
```

Gets a dictionary of start signal flags for each subtask in a task. The flag is 1 when the subtask has started and 0 otherwise. The implementation of this method is required if intending to enable automatic subtask start signal annotation when running the dataset annotation tool. This method can be kept unimplemented if intending to use manual subtask start signal annotation.


**Parameters:**
 — env_ids – Environment indices to get the start signals for. If None, all envs are considered.


**Returns:**
 — A dictionary start signal flags (False or True) for each subtask.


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
serializeserializeserialize(())
```

Save all information needed to re-instantiate this environment in a dictionary. This is the same as @env_meta - environment metadata stored in hdf5 datasets, and used in utils/env_utils.py.


```python
setup_manager_visualizerssetup_manager_visualizerssetup_manager_visualizers(())
```

Creates live visualizers for manager terms.


```python
stepstepstep((actionactionaction::: torch.Tensortorch.Tensortorch.Tensor)) → tuple[Dict[str, torch.Tensor | Dict[str, torch.Tensor]], torch.Tensor, torch.Tensor, torch.Tensor, dict]→→ tuple[Dict[str, torch.Tensor | Dict[str, torch.Tensor]], torch.Tensor, torch.Tensor, torch.Tensor, dict]tupletuple[[[DictDict[[[strstr,,, torch.Tensortorch.Tensor ||| DictDict[[[strstr,,, torch.Tensortorch.Tensor]]]]]],,, torch.Tensortorch.Tensor,,, torch.Tensortorch.Tensor,,, torch.Tensortorch.Tensor,,, dictdict]]]
```

Execute one time-step of the environment’s dynamics and reset terminated environments.


Unlike the ManagerBasedEnv.step class, the function performs the following operations:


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


### Franka Cube Stack IK Rel Mimic Env Cfg


```python
classclassclass isaaclab_mimic.envs.franka_stack_ik_rel_mimic_env_cfg.isaaclab_mimic.envs.franka_stack_ik_rel_mimic_env_cfg.isaaclab_mimic.envs.franka_stack_ik_rel_mimic_env_cfg.FrankaCubeStackIKRelMimicEnvCfgFrankaCubeStackIKRelMimicEnvCfgFrankaCubeStackIKRelMimicEnvCfg[source][source][source]
```

Bases: FrankaCubeStackEnvCfg, MimicEnvCfgMimicEnvCfg


Isaac Lab Mimic environment config class for Franka Cube Stack IK Rel env.


Methods:


__init____init__([datagen_config, subtask_configs, ...])


Classes:


ui_window_class_typeui_window_class_type alias of ManagerBasedRLEnvWindowManagerBasedRLEnvWindow


Attributes:


viewerviewer Viewer configuration. simsim Physics simulation configuration. seedseed The seed for the random number generator. decimationdecimation Number of control action updates @ sim dt per policy dt. scenescene Scene settings. recordersrecorders Recorder settings. observationsobservations Observation space settings. actionsactions Action space settings. eventsevents Event settings. rerender_on_resetrerender_on_reset Whether a render step is performed again after at least one environment has been reset. num_rerenders_on_resetnum_rerenders_on_reset Number of render steps to perform after reset. wait_for_textureswait_for_textures True to wait for assets to be loaded completely, False otherwise. xrxr Configuration for viewing and interacting with the environment through an XR device. teleop_devicesteleop_devices Configuration for teleoperation devices. export_io_descriptorsexport_io_descriptors Whether to export the IO descriptors for the environment. log_dirlog_dir Directory for logging experiment artifacts. is_finite_horizonis_finite_horizon Whether the learning task is treated as a finite or infinite horizon problem for the agent. episode_length_sepisode_length_s Duration of an episode (in seconds). rewardsrewards Reward settings. terminationsterminations Termination settings. curriculumcurriculum Curriculum settings. commandscommands Command settings.


```python
__init____init____init__((datagen_config: ~isaaclab.envs.mimic_env_cfg.DataGenConfig = <factory>datagen_config:datagen_config: ~isaaclab.envs.mimic_env_cfg.DataGenConfig~isaaclab.envs.mimic_env_cfg.DataGenConfig == <factory><factory>, subtask_configs: dict[strsubtask_configs:subtask_configs: dict[strdict[str, list[~isaaclab.envs.mimic_env_cfg.SubTaskConfig]] = <factory>list[~isaaclab.envs.mimic_env_cfg.SubTaskConfig]]list[~isaaclab.envs.mimic_env_cfg.SubTaskConfig]] == <factory><factory>, task_constraint_configs: list[~isaaclab.envs.mimic_env_cfg.SubTaskConstraintConfig] = <factory>task_constraint_configs:task_constraint_configs: list[~isaaclab.envs.mimic_env_cfg.SubTaskConstraintConfig]list[~isaaclab.envs.mimic_env_cfg.SubTaskConstraintConfig] == <factory><factory>, mimic_recorder_config: ~isaaclab.managers.recorder_manager.RecorderManagerBaseCfg | None = <factory>mimic_recorder_config:mimic_recorder_config: ~isaaclab.managers.recorder_manager.RecorderManagerBaseCfg~isaaclab.managers.recorder_manager.RecorderManagerBaseCfg || NoneNone == <factory><factory>, viewer: ~isaaclab.envs.common.ViewerCfg = <factory>viewer:viewer: ~isaaclab.envs.common.ViewerCfg~isaaclab.envs.common.ViewerCfg == <factory><factory>, sim: ~isaaclab.sim.simulation_cfg.SimulationCfg = <factory>sim:sim: ~isaaclab.sim.simulation_cfg.SimulationCfg~isaaclab.sim.simulation_cfg.SimulationCfg == <factory><factory>, ui_window_class_type: type | None = <class 'isaaclab.envs.ui.manager_based_rl_env_window.ManagerBasedRLEnvWindow'>ui_window_class_type:ui_window_class_type: typetype || NoneNone == <class<class 'isaaclab.envs.ui.manager_based_rl_env_window.ManagerBasedRLEnvWindow'>'isaaclab.envs.ui.manager_based_rl_env_window.ManagerBasedRLEnvWindow'>, seed: int | None = <factory>seed:seed: intint || NoneNone == <factory><factory>, decimation: int = <factory>decimation:decimation: intint == <factory><factory>, scene: ~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ObjectTableSceneCfg = <factory>scene:scene: ~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ObjectTableSceneCfg~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ObjectTableSceneCfg == <factory><factory>, recorders: object = <factory>recorders:recorders: objectobject == <factory><factory>, observations: ~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ObservationsCfg = <factory>observations:observations: ~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ObservationsCfg~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ObservationsCfg == <factory><factory>, actions: ~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ActionsCfg = <factory>actions:actions: ~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ActionsCfg~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ActionsCfg == <factory><factory>, events: object = <factory>events:events: objectobject == <factory><factory>, rerender_on_reset: bool = <factory>rerender_on_reset:rerender_on_reset: boolbool == <factory><factory>, num_rerenders_on_reset: int = <factory>num_rerenders_on_reset:num_rerenders_on_reset: intint == <factory><factory>, wait_for_textures: bool = <factory>wait_for_textures:wait_for_textures: boolbool == <factory><factory>, xr: ~isaaclab.devices.openxr.xr_cfg.XrCfg = <factory>xr:xr: ~isaaclab.devices.openxr.xr_cfg.XrCfg~isaaclab.devices.openxr.xr_cfg.XrCfg == <factory><factory>, teleop_devices: ~isaaclab.devices.device_base.DevicesCfg = <factory>teleop_devices:teleop_devices: ~isaaclab.devices.device_base.DevicesCfg~isaaclab.devices.device_base.DevicesCfg == <factory><factory>, export_io_descriptors: bool = <factory>export_io_descriptors:export_io_descriptors: boolbool == <factory><factory>, log_dir: str | None = <factory>log_dir:log_dir: strstr || NoneNone == <factory><factory>, is_finite_horizon: bool = <factory>is_finite_horizon:is_finite_horizon: boolbool == <factory><factory>, episode_length_s: float = <factory>episode_length_s:episode_length_s: floatfloat == <factory><factory>, rewards: object = <factory>rewards:rewards: objectobject == <factory><factory>, terminations: ~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.TerminationsCfg = <factory>terminations:terminations: ~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.TerminationsCfg~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.TerminationsCfg == <factory><factory>, curriculum: object | None = <factory>curriculum:curriculum: objectobject || NoneNone == <factory><factory>, commands: object | None = <factory>commands:commands: objectobject || NoneNone == <factory><factory>)) → None→→ NoneNoneNone
```


```python
ui_window_class_typeui_window_class_typeui_window_class_type
```

alias of ManagerBasedRLEnvWindowManagerBasedRLEnvWindow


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
scenescenescene::: ObjectTableSceneCfgObjectTableSceneCfg
```

Scene settings.


Please refer to the isaaclab.scene.InteractiveSceneCfgisaaclab.scene.InteractiveSceneCfg class for more details.


```python
recordersrecordersrecorders::: objectobject
```

Recorder settings. Defaults to recording nothing.


Please refer to the isaaclab.managers.RecorderManagerisaaclab.managers.RecorderManager class for more details.


```python
observationsobservationsobservations::: ObservationsCfgObservationsCfg
```

Observation space settings.


Please refer to the isaaclab.managers.ObservationManagerisaaclab.managers.ObservationManager class for more details.


```python
actionsactionsactions::: ActionsCfgActionsCfg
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
xrxrxr::: XrCfgXrCfg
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
is_finite_horizonis_finite_horizonis_finite_horizon::: boolbool
```

Whether the learning task is treated as a finite or infinite horizon problem for the agent. Defaults to False, which means the task is treated as an infinite horizon problem.


This flag handles the subtleties of finite and infinite horizon tasks:


- **Finite horizon**: no penalty or bootstrapping value is required by the the agent for running out of time. However, the environment still needs to terminate the episode after the time limit is reached.

- **Infinite horizon**: the agent needs to bootstrap the value of the state at the end of the episode. This is done by sending a time-limit (or truncated) done signal to the agent, which triggers this bootstrapping calculation.


If True, then the environment is treated as a finite horizon problem and no time-out (or truncated) done signal is sent to the agent. If False, then the environment is treated as an infinite horizon problem and a time-out (or truncated) done signal is sent to the agent.


> **Note** The base ManagerBasedRLEnv class does not use this flag directly. It is used by the environment wrappers to determine what type of done signal to send to the corresponding learning agent.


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
terminationsterminationsterminations::: TerminationsCfgTerminationsCfg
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


### Franka Cube Stack IK Abs Mimic Env


```python
classclassclass isaaclab_mimic.envs.franka_stack_ik_abs_mimic_env.isaaclab_mimic.envs.franka_stack_ik_abs_mimic_env.isaaclab_mimic.envs.franka_stack_ik_abs_mimic_env.FrankaCubeStackIKAbsMimicEnvFrankaCubeStackIKAbsMimicEnvFrankaCubeStackIKAbsMimicEnv[source][source][source]
```

Bases: ManagerBasedRLMimicEnvManagerBasedRLMimicEnv


Isaac Lab Mimic environment wrapper class for Franka Cube Stack IK Abs env.


Methods:


get_robot_eef_poseget_robot_eef_pose(eef_name[, env_ids]) Get current robot end effector pose. target_eef_pose_to_actiontarget_eef_pose_to_action(...[, noise, env_id]) Convert target pose to action. action_to_target_eef_poseaction_to_target_eef_pose(action) Convert action to target pose. actions_to_gripper_actionsactions_to_gripper_actions(actions) Extract gripper actions. get_subtask_term_signalsget_subtask_term_signals([env_ids]) Get subtask termination signals. __init____init__(cfg[, render_mode]) Initialize the environment. __new____new__(cls, *args, **kwargs) closeclose() Cleanup for the environment. export_IO_descriptorsexport_IO_descriptors([output_dir]) Export the IO descriptors for the environment. get_navigation_stateget_navigation_state([env_ids]) Optional method. get_object_posesget_object_poses([env_ids]) Gets the pose of each object relevant to Isaac Lab Mimic data generation in the current scene. get_subtask_start_signalsget_subtask_start_signals([env_ids]) Gets a dictionary of start signal flags for each subtask in a task. load_managersload_managers() Load the managers for the environment. renderrender([recompute]) Run rendering without stepping through the physics. resetreset([seed, env_ids, options]) Resets the specified environments and returns observations. reset_toreset_to(state, env_ids[, seed, is_relative]) Resets specified environments to provided states. seedseed([seed]) Set the seed for the environment. serializeserialize() Save all information needed to re-instantiate this environment in a dictionary. setup_manager_visualizerssetup_manager_visualizers() Creates live visualizers for manager terms. stepstep(action) Execute one time-step of the environment's dynamics and reset terminated environments.


Attributes:


devicedevice The device on which the environment is running. get_IO_descriptorsget_IO_descriptors Get the IO descriptors for the environment. is_vector_envis_vector_env Whether the environment is a vectorized environment. max_episode_lengthmax_episode_length Maximum episode length in environment steps. max_episode_length_smax_episode_length_s Maximum episode length in seconds. metadatametadata Metadata for the environment. num_envsnum_envs The number of instances of the environment that are running. physics_dtphysics_dt The physics time-step (in s). step_dtstep_dt The environment stepping time-step (in s). cfgcfg Configuration for the environment.


```python
get_robot_eef_poseget_robot_eef_poseget_robot_eef_pose((eef_nameeef_nameeef_name::: strstrstr, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Get current robot end effector pose.


```python
target_eef_pose_to_actiontarget_eef_pose_to_actiontarget_eef_pose_to_action((target_eef_pose_dicttarget_eef_pose_dicttarget_eef_pose_dict::: dictdictdict, gripper_action_dictgripper_action_dictgripper_action_dict::: dictdictdict, noisenoisenoise::: float | Nonefloatfloat ||| NoneNone === NoneNoneNone, env_idenv_idenv_id::: intintint === 000)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Convert target pose to action.


This method transforms a dictionary of target end-effector poses and gripper actions into a single action tensor that can be used by the environment.


The function: 1. Extracts target position and rotation from the pose dictionary 2. Extracts gripper action for the end effector 3. Concatenates position and quaternion rotation into a pose action 4. Optionally adds noise to the pose action for exploration 5. Combines pose action with gripper action into a final action tensor


**Parameters:**
 — target_eef_pose_dict – Dictionary containing target end-effector pose(s), with keys as eef names and values as pose tensors. gripper_action_dict – Dictionary containing gripper action(s), with keys as eef names and values as action tensors. noise – Optional noise magnitude to apply to the pose action for exploration. If provided, random noise is generated and added to the pose action. env_id – Environment ID for multi-environment setups, defaults to 0.


**Returns:**
 — A single action tensor combining pose and gripper commands.


**Return type:**
 — torch.Tensortorch.Tensor


```python
action_to_target_eef_poseaction_to_target_eef_poseaction_to_target_eef_pose((actionactionaction::: torch.Tensortorch.Tensortorch.Tensor)) → dict[str, torch.Tensor]→→ dict[str, torch.Tensor]dictdict[[[strstr,,, torch.Tensortorch.Tensor]]][source][source][source]
```

Convert action to target pose.


```python
actions_to_gripper_actionsactions_to_gripper_actionsactions_to_gripper_actions((actionsactionsactions::: torch.Tensortorch.Tensortorch.Tensor)) → dict[str, torch.Tensor]→→ dict[str, torch.Tensor]dictdict[[[strstr,,, torch.Tensortorch.Tensor]]][source][source][source]
```

Extract gripper actions.


```python
get_subtask_term_signalsget_subtask_term_signalsget_subtask_term_signals((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone)) → dict[str, torch.Tensor]→→ dict[str, torch.Tensor]dictdict[[[strstr,,, torch.Tensortorch.Tensor]]][source][source][source]
```

Get subtask termination signals.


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
get_navigation_stateget_navigation_stateget_navigation_state((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone)) → dict[str, torch.Tensor]→→ dict[str, torch.Tensor]dictdict[[[strstr,,, torch.Tensortorch.Tensor]]]
```

Optional method. Only required when using navigation controller locomanipulation data generation.


Gets the navigation state of the robot. Required when use of the navigation controller is enabled. The navigation state includes a boolean flag “is_navigating” to indicate when the robot is under control by the navigation controller, and a boolean flag “navigation_goal_reached” to indicate when the navigation goal has been reached.


**Parameters:**
 — env_ids – The environment index to get the navigation state for. If None, all envs are considered.


**Returns:**
 — A dictionary that of navigation state flags (False or True).


```python
get_object_posesget_object_posesget_object_poses((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))
```

Gets the pose of each object relevant to Isaac Lab Mimic data generation in the current scene.


**Parameters:**
 — env_ids – Environment indices to get the pose for. If None, all envs are considered.


**Returns:**
 — A dictionary that maps object names to object pose matrix (4x4 torch.Tensor)


```python
get_subtask_start_signalsget_subtask_start_signalsget_subtask_start_signals((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone)) → dict[str, torch.Tensor]→→ dict[str, torch.Tensor]dictdict[[[strstr,,, torch.Tensortorch.Tensor]]]
```

Gets a dictionary of start signal flags for each subtask in a task. The flag is 1 when the subtask has started and 0 otherwise. The implementation of this method is required if intending to enable automatic subtask start signal annotation when running the dataset annotation tool. This method can be kept unimplemented if intending to use manual subtask start signal annotation.


**Parameters:**
 — env_ids – Environment indices to get the start signals for. If None, all envs are considered.


**Returns:**
 — A dictionary start signal flags (False or True) for each subtask.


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
serializeserializeserialize(())
```

Save all information needed to re-instantiate this environment in a dictionary. This is the same as @env_meta - environment metadata stored in hdf5 datasets, and used in utils/env_utils.py.


```python
setup_manager_visualizerssetup_manager_visualizerssetup_manager_visualizers(())
```

Creates live visualizers for manager terms.


```python
stepstepstep((actionactionaction::: torch.Tensortorch.Tensortorch.Tensor)) → tuple[Dict[str, torch.Tensor | Dict[str, torch.Tensor]], torch.Tensor, torch.Tensor, torch.Tensor, dict]→→ tuple[Dict[str, torch.Tensor | Dict[str, torch.Tensor]], torch.Tensor, torch.Tensor, torch.Tensor, dict]tupletuple[[[DictDict[[[strstr,,, torch.Tensortorch.Tensor ||| DictDict[[[strstr,,, torch.Tensortorch.Tensor]]]]]],,, torch.Tensortorch.Tensor,,, torch.Tensortorch.Tensor,,, torch.Tensortorch.Tensor,,, dictdict]]]
```

Execute one time-step of the environment’s dynamics and reset terminated environments.


Unlike the ManagerBasedEnv.step class, the function performs the following operations:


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


### Franka Cube Stack IK Abs Mimic Env Cfg


```python
classclassclass isaaclab_mimic.envs.franka_stack_ik_abs_mimic_env_cfg.isaaclab_mimic.envs.franka_stack_ik_abs_mimic_env_cfg.isaaclab_mimic.envs.franka_stack_ik_abs_mimic_env_cfg.FrankaCubeStackIKAbsMimicEnvCfgFrankaCubeStackIKAbsMimicEnvCfgFrankaCubeStackIKAbsMimicEnvCfg[source][source][source]
```

Bases: FrankaCubeStackEnvCfg, MimicEnvCfgMimicEnvCfg


Isaac Lab Mimic environment config class for Franka Cube Stack IK Abs env.


Methods:


__init____init__([datagen_config, subtask_configs, ...])


Classes:


ui_window_class_typeui_window_class_type alias of ManagerBasedRLEnvWindowManagerBasedRLEnvWindow


Attributes:


viewerviewer Viewer configuration. simsim Physics simulation configuration. seedseed The seed for the random number generator. decimationdecimation Number of control action updates @ sim dt per policy dt. scenescene Scene settings. recordersrecorders Recorder settings. observationsobservations Observation space settings. actionsactions Action space settings. eventsevents Event settings. rerender_on_resetrerender_on_reset Whether a render step is performed again after at least one environment has been reset. num_rerenders_on_resetnum_rerenders_on_reset Number of render steps to perform after reset. wait_for_textureswait_for_textures True to wait for assets to be loaded completely, False otherwise. xrxr Configuration for viewing and interacting with the environment through an XR device. teleop_devicesteleop_devices Configuration for teleoperation devices. export_io_descriptorsexport_io_descriptors Whether to export the IO descriptors for the environment. log_dirlog_dir Directory for logging experiment artifacts. is_finite_horizonis_finite_horizon Whether the learning task is treated as a finite or infinite horizon problem for the agent. episode_length_sepisode_length_s Duration of an episode (in seconds). rewardsrewards Reward settings. terminationsterminations Termination settings. curriculumcurriculum Curriculum settings. commandscommands Command settings.


```python
__init____init____init__((datagen_config: ~isaaclab.envs.mimic_env_cfg.DataGenConfig = <factory>datagen_config:datagen_config: ~isaaclab.envs.mimic_env_cfg.DataGenConfig~isaaclab.envs.mimic_env_cfg.DataGenConfig == <factory><factory>, subtask_configs: dict[strsubtask_configs:subtask_configs: dict[strdict[str, list[~isaaclab.envs.mimic_env_cfg.SubTaskConfig]] = <factory>list[~isaaclab.envs.mimic_env_cfg.SubTaskConfig]]list[~isaaclab.envs.mimic_env_cfg.SubTaskConfig]] == <factory><factory>, task_constraint_configs: list[~isaaclab.envs.mimic_env_cfg.SubTaskConstraintConfig] = <factory>task_constraint_configs:task_constraint_configs: list[~isaaclab.envs.mimic_env_cfg.SubTaskConstraintConfig]list[~isaaclab.envs.mimic_env_cfg.SubTaskConstraintConfig] == <factory><factory>, mimic_recorder_config: ~isaaclab.managers.recorder_manager.RecorderManagerBaseCfg | None = <factory>mimic_recorder_config:mimic_recorder_config: ~isaaclab.managers.recorder_manager.RecorderManagerBaseCfg~isaaclab.managers.recorder_manager.RecorderManagerBaseCfg || NoneNone == <factory><factory>, viewer: ~isaaclab.envs.common.ViewerCfg = <factory>viewer:viewer: ~isaaclab.envs.common.ViewerCfg~isaaclab.envs.common.ViewerCfg == <factory><factory>, sim: ~isaaclab.sim.simulation_cfg.SimulationCfg = <factory>sim:sim: ~isaaclab.sim.simulation_cfg.SimulationCfg~isaaclab.sim.simulation_cfg.SimulationCfg == <factory><factory>, ui_window_class_type: type | None = <class 'isaaclab.envs.ui.manager_based_rl_env_window.ManagerBasedRLEnvWindow'>ui_window_class_type:ui_window_class_type: typetype || NoneNone == <class<class 'isaaclab.envs.ui.manager_based_rl_env_window.ManagerBasedRLEnvWindow'>'isaaclab.envs.ui.manager_based_rl_env_window.ManagerBasedRLEnvWindow'>, seed: int | None = <factory>seed:seed: intint || NoneNone == <factory><factory>, decimation: int = <factory>decimation:decimation: intint == <factory><factory>, scene: ~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ObjectTableSceneCfg = <factory>scene:scene: ~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ObjectTableSceneCfg~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ObjectTableSceneCfg == <factory><factory>, recorders: object = <factory>recorders:recorders: objectobject == <factory><factory>, observations: ~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ObservationsCfg = <factory>observations:observations: ~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ObservationsCfg~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ObservationsCfg == <factory><factory>, actions: ~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ActionsCfg = <factory>actions:actions: ~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ActionsCfg~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ActionsCfg == <factory><factory>, events: object = <factory>events:events: objectobject == <factory><factory>, rerender_on_reset: bool = <factory>rerender_on_reset:rerender_on_reset: boolbool == <factory><factory>, num_rerenders_on_reset: int = <factory>num_rerenders_on_reset:num_rerenders_on_reset: intint == <factory><factory>, wait_for_textures: bool = <factory>wait_for_textures:wait_for_textures: boolbool == <factory><factory>, xr: ~isaaclab.devices.openxr.xr_cfg.XrCfg = <factory>xr:xr: ~isaaclab.devices.openxr.xr_cfg.XrCfg~isaaclab.devices.openxr.xr_cfg.XrCfg == <factory><factory>, teleop_devices: ~isaaclab.devices.device_base.DevicesCfg = <factory>teleop_devices:teleop_devices: ~isaaclab.devices.device_base.DevicesCfg~isaaclab.devices.device_base.DevicesCfg == <factory><factory>, export_io_descriptors: bool = <factory>export_io_descriptors:export_io_descriptors: boolbool == <factory><factory>, log_dir: str | None = <factory>log_dir:log_dir: strstr || NoneNone == <factory><factory>, is_finite_horizon: bool = <factory>is_finite_horizon:is_finite_horizon: boolbool == <factory><factory>, episode_length_s: float = <factory>episode_length_s:episode_length_s: floatfloat == <factory><factory>, rewards: object = <factory>rewards:rewards: objectobject == <factory><factory>, terminations: ~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.TerminationsCfg = <factory>terminations:terminations: ~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.TerminationsCfg~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.TerminationsCfg == <factory><factory>, curriculum: object | None = <factory>curriculum:curriculum: objectobject || NoneNone == <factory><factory>, commands: object | None = <factory>commands:commands: objectobject || NoneNone == <factory><factory>)) → None→→ NoneNoneNone
```


```python
ui_window_class_typeui_window_class_typeui_window_class_type
```

alias of ManagerBasedRLEnvWindowManagerBasedRLEnvWindow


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
scenescenescene::: ObjectTableSceneCfgObjectTableSceneCfg
```

Scene settings.


Please refer to the isaaclab.scene.InteractiveSceneCfgisaaclab.scene.InteractiveSceneCfg class for more details.


```python
recordersrecordersrecorders::: objectobject
```

Recorder settings. Defaults to recording nothing.


Please refer to the isaaclab.managers.RecorderManagerisaaclab.managers.RecorderManager class for more details.


```python
observationsobservationsobservations::: ObservationsCfgObservationsCfg
```

Observation space settings.


Please refer to the isaaclab.managers.ObservationManagerisaaclab.managers.ObservationManager class for more details.


```python
actionsactionsactions::: ActionsCfgActionsCfg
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
xrxrxr::: XrCfgXrCfg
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
is_finite_horizonis_finite_horizonis_finite_horizon::: boolbool
```

Whether the learning task is treated as a finite or infinite horizon problem for the agent. Defaults to False, which means the task is treated as an infinite horizon problem.


This flag handles the subtleties of finite and infinite horizon tasks:


- **Finite horizon**: no penalty or bootstrapping value is required by the the agent for running out of time. However, the environment still needs to terminate the episode after the time limit is reached.

- **Infinite horizon**: the agent needs to bootstrap the value of the state at the end of the episode. This is done by sending a time-limit (or truncated) done signal to the agent, which triggers this bootstrapping calculation.


If True, then the environment is treated as a finite horizon problem and no time-out (or truncated) done signal is sent to the agent. If False, then the environment is treated as an infinite horizon problem and a time-out (or truncated) done signal is sent to the agent.


> **Note** The base ManagerBasedRLEnv class does not use this flag directly. It is used by the environment wrappers to determine what type of done signal to send to the corresponding learning agent.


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
terminationsterminationsterminations::: TerminationsCfgTerminationsCfg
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


## Galbot Environments


### Galbot Cube Stack Rel Mimic Env (RmpFlow)


```python
classclassclass isaaclab_mimic.envs.galbot_stack_rmp_rel_mimic_env.isaaclab_mimic.envs.galbot_stack_rmp_rel_mimic_env.isaaclab_mimic.envs.galbot_stack_rmp_rel_mimic_env.RmpFlowGalbotCubeStackRelMimicEnvRmpFlowGalbotCubeStackRelMimicEnvRmpFlowGalbotCubeStackRelMimicEnv[source][source][source]
```

Bases: FrankaCubeStackIKRelMimicEnvFrankaCubeStackIKRelMimicEnv


Isaac Lab Mimic environment wrapper class for Galbot Cube Stack RmpFlow Rel env.


Methods:


get_object_posesget_object_poses([env_ids]) Rewrite this function to get the pose of each object in robot base frame, relevant to Isaac Lab Mimic data generation in the current scene. __init____init__(cfg[, render_mode]) Initialize the environment. __new____new__(cls, *args, **kwargs) action_to_target_eef_poseaction_to_target_eef_pose(action) Converts action (compatible with env.step) to a target pose for the end effector controller. actions_to_gripper_actionsactions_to_gripper_actions(actions) Extracts the gripper actuation part from a sequence of env actions (compatible with env.step). closeclose() Cleanup for the environment. export_IO_descriptorsexport_IO_descriptors([output_dir]) Export the IO descriptors for the environment. get_expected_attached_objectget_expected_attached_object(eef_name, ...) (SkillGen) Return the expected attached object for the given EEF/subtask. get_navigation_stateget_navigation_state([env_ids]) Optional method. get_robot_eef_poseget_robot_eef_pose(eef_name[, env_ids]) Get current robot end effector pose. get_subtask_start_signalsget_subtask_start_signals([env_ids]) Gets a dictionary of start signal flags for each subtask in a task. get_subtask_term_signalsget_subtask_term_signals([env_ids]) Gets a dictionary of termination signal flags for each subtask in a task. load_managersload_managers() Load the managers for the environment. renderrender([recompute]) Run rendering without stepping through the physics. resetreset([seed, env_ids, options]) Resets the specified environments and returns observations. reset_toreset_to(state, env_ids[, seed, is_relative]) Resets specified environments to provided states. seedseed([seed]) Set the seed for the environment. serializeserialize() Save all information needed to re-instantiate this environment in a dictionary. setup_manager_visualizerssetup_manager_visualizers() Creates live visualizers for manager terms. stepstep(action) Execute one time-step of the environment's dynamics and reset terminated environments. target_eef_pose_to_actiontarget_eef_pose_to_action(...[, ...]) Takes a target pose and gripper action for the end effector controller and returns an action (usually a normalized delta pose action) to try and achieve that target pose.


Attributes:


devicedevice The device on which the environment is running. get_IO_descriptorsget_IO_descriptors Get the IO descriptors for the environment. is_vector_envis_vector_env Whether the environment is a vectorized environment. max_episode_lengthmax_episode_length Maximum episode length in environment steps. max_episode_length_smax_episode_length_s Maximum episode length in seconds. metadatametadata Metadata for the environment. num_envsnum_envs The number of instances of the environment that are running. physics_dtphysics_dt The physics time-step (in s). step_dtstep_dt The environment stepping time-step (in s). cfgcfg Configuration for the environment.


```python
get_object_posesget_object_posesget_object_poses((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Rewrite this function to get the pose of each object in robot base frame, relevant to Isaac Lab Mimic data generation in the current scene.


**Parameters:**
 — env_ids – Environment indices to get the pose for. If None, all envs are considered.


**Returns:**
 — A dictionary that maps object names to object pose matrix in base frame of robot (4x4 torch.Tensor)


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
action_to_target_eef_poseaction_to_target_eef_poseaction_to_target_eef_pose((actionactionaction::: torch.Tensortorch.Tensortorch.Tensor)) → dict[str, torch.Tensor]→→ dict[str, torch.Tensor]dictdict[[[strstr,,, torch.Tensortorch.Tensor]]]
```

Converts action (compatible with env.step) to a target pose for the end effector controller. Inverse of @target_eef_pose_to_action. Usually used to infer a sequence of target controller poses from a demonstration trajectory using the recorded actions.


**Parameters:**
 — action – Environment action. Shape is (num_envs, action_dim)


**Returns:**
 — A dictionary of eef pose torch.Tensor that @action corresponds to


```python
actions_to_gripper_actionsactions_to_gripper_actionsactions_to_gripper_actions((actionsactionsactions::: torch.Tensortorch.Tensortorch.Tensor)) → dict[str, torch.Tensor]→→ dict[str, torch.Tensor]dictdict[[[strstr,,, torch.Tensortorch.Tensor]]]
```

Extracts the gripper actuation part from a sequence of env actions (compatible with env.step).


**Parameters:**
 — actions – environment actions. The shape is (num_envs, num steps in a demo, action_dim).


**Returns:**
 — A dictionary of torch.Tensor gripper actions. Key to each dict is an eef_name.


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
get_expected_attached_objectget_expected_attached_objectget_expected_attached_object((eef_nameeef_nameeef_name::: strstrstr, subtask_indexsubtask_indexsubtask_index::: intintint, env_cfgenv_cfgenv_cfg)) → str | None→→ str | Nonestrstr ||| NoneNone
```

(SkillGen) Return the expected attached object for the given EEF/subtask.


Assumes ‘stack’ subtasks place the object grasped in the preceding ‘grasp’ subtask. Returns None for ‘grasp’ (or others) at subtask start.


```python
get_navigation_stateget_navigation_stateget_navigation_state((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone)) → dict[str, torch.Tensor]→→ dict[str, torch.Tensor]dictdict[[[strstr,,, torch.Tensortorch.Tensor]]]
```

Optional method. Only required when using navigation controller locomanipulation data generation.


Gets the navigation state of the robot. Required when use of the navigation controller is enabled. The navigation state includes a boolean flag “is_navigating” to indicate when the robot is under control by the navigation controller, and a boolean flag “navigation_goal_reached” to indicate when the navigation goal has been reached.


**Parameters:**
 — env_ids – The environment index to get the navigation state for. If None, all envs are considered.


**Returns:**
 — A dictionary that of navigation state flags (False or True).


```python
get_robot_eef_poseget_robot_eef_poseget_robot_eef_pose((eef_nameeef_nameeef_name::: strstrstr, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor
```

Get current robot end effector pose. Should be the same frame as used by the robot end-effector controller.


**Parameters:**
 — eef_name – Name of the end effector. env_ids – Environment indices to get the pose for. If None, all envs are considered.


**Returns:**
 — A torch.Tensor eef pose matrix. Shape is (len(env_ids), 4, 4)


```python
get_subtask_start_signalsget_subtask_start_signalsget_subtask_start_signals((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone)) → dict[str, torch.Tensor]→→ dict[str, torch.Tensor]dictdict[[[strstr,,, torch.Tensortorch.Tensor]]]
```

Gets a dictionary of start signal flags for each subtask in a task. The flag is 1 when the subtask has started and 0 otherwise. The implementation of this method is required if intending to enable automatic subtask start signal annotation when running the dataset annotation tool. This method can be kept unimplemented if intending to use manual subtask start signal annotation.


**Parameters:**
 — env_ids – Environment indices to get the start signals for. If None, all envs are considered.


**Returns:**
 — A dictionary start signal flags (False or True) for each subtask.


```python
get_subtask_term_signalsget_subtask_term_signalsget_subtask_term_signals((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone)) → dict[str, torch.Tensor]→→ dict[str, torch.Tensor]dictdict[[[strstr,,, torch.Tensortorch.Tensor]]]
```

Gets a dictionary of termination signal flags for each subtask in a task. The flag is 1 when the subtask has been completed and 0 otherwise. The implementation of this method is required if intending to enable automatic subtask term signal annotation when running the dataset annotation tool. This method can be kept unimplemented if intending to use manual subtask term signal annotation.


**Parameters:**
 — env_ids – Environment indices to get the termination signals for. If None, all envs are considered.


**Returns:**
 — A dictionary termination signal flags (False or True) for each subtask.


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
serializeserializeserialize(())
```

Save all information needed to re-instantiate this environment in a dictionary. This is the same as @env_meta - environment metadata stored in hdf5 datasets, and used in utils/env_utils.py.


```python
setup_manager_visualizerssetup_manager_visualizerssetup_manager_visualizers(())
```

Creates live visualizers for manager terms.


```python
stepstepstep((actionactionaction::: torch.Tensortorch.Tensortorch.Tensor)) → tuple[Dict[str, torch.Tensor | Dict[str, torch.Tensor]], torch.Tensor, torch.Tensor, torch.Tensor, dict]→→ tuple[Dict[str, torch.Tensor | Dict[str, torch.Tensor]], torch.Tensor, torch.Tensor, torch.Tensor, dict]tupletuple[[[DictDict[[[strstr,,, torch.Tensortorch.Tensor ||| DictDict[[[strstr,,, torch.Tensortorch.Tensor]]]]]],,, torch.Tensortorch.Tensor,,, torch.Tensortorch.Tensor,,, torch.Tensortorch.Tensor,,, dictdict]]]
```

Execute one time-step of the environment’s dynamics and reset terminated environments.


Unlike the ManagerBasedEnv.step class, the function performs the following operations:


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
target_eef_pose_to_actiontarget_eef_pose_to_actiontarget_eef_pose_to_action((target_eef_pose_dicttarget_eef_pose_dicttarget_eef_pose_dict::: dictdictdict, gripper_action_dictgripper_action_dictgripper_action_dict::: dictdictdict, action_noise_dictaction_noise_dictaction_noise_dict::: dict | Nonedictdict ||| NoneNone === NoneNoneNone, env_idenv_idenv_id::: intintint === 000)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor
```

Takes a target pose and gripper action for the end effector controller and returns an action (usually a normalized delta pose action) to try and achieve that target pose. Noise is added to the target pose action if specified.


**Parameters:**
 — target_eef_pose_dict – Dictionary of 4x4 target eef pose for each end-effector. gripper_action_dict – Dictionary of gripper actions for each end-effector. noise – Noise to add to the action. If None, no noise is added. env_id – Environment index to get the action for.


**Returns:**
 — An action torch.Tensor that’s compatible with env.step().


```python
cfgcfgcfg::: ManagerBasedRLEnvCfgManagerBasedRLEnvCfg
```

Configuration for the environment.


### Galbot Left Arm Gripper Cube Stack Rel Mimic Env Cfg


```python
classclassclass isaaclab_mimic.envs.galbot_stack_rmp_rel_mimic_env_cfg.isaaclab_mimic.envs.galbot_stack_rmp_rel_mimic_env_cfg.isaaclab_mimic.envs.galbot_stack_rmp_rel_mimic_env_cfg.RmpFlowGalbotLeftArmGripperCubeStackRelMimicEnvCfgRmpFlowGalbotLeftArmGripperCubeStackRelMimicEnvCfgRmpFlowGalbotLeftArmGripperCubeStackRelMimicEnvCfg[source][source][source]
```

Bases: RmpFlowGalbotLeftArmCubeStackEnvCfg, MimicEnvCfgMimicEnvCfg


Isaac Lab Mimic environment config class for Galbot Gripper Cube Stack IK Rel env.


Methods:


__init____init__([datagen_config, subtask_configs, ...])


Classes:


ui_window_class_typeui_window_class_type alias of ManagerBasedRLEnvWindowManagerBasedRLEnvWindow


Attributes:


viewerviewer Viewer configuration. simsim Physics simulation configuration. seedseed The seed for the random number generator. decimationdecimation Number of control action updates @ sim dt per policy dt. scenescene Scene settings. recordersrecorders Recorder settings. observationsobservations Observation space settings. actionsactions Action space settings. eventsevents Event settings. rerender_on_resetrerender_on_reset Whether a render step is performed again after at least one environment has been reset. num_rerenders_on_resetnum_rerenders_on_reset Number of render steps to perform after reset. wait_for_textureswait_for_textures True to wait for assets to be loaded completely, False otherwise. xrxr Configuration for viewing and interacting with the environment through an XR device. teleop_devicesteleop_devices Configuration for teleoperation devices. export_io_descriptorsexport_io_descriptors Whether to export the IO descriptors for the environment. log_dirlog_dir Directory for logging experiment artifacts. is_finite_horizonis_finite_horizon Whether the learning task is treated as a finite or infinite horizon problem for the agent. episode_length_sepisode_length_s Duration of an episode (in seconds). rewardsrewards Reward settings. terminationsterminations Termination settings. curriculumcurriculum Curriculum settings. commandscommands Command settings.


```python
__init____init____init__((datagen_config: ~isaaclab.envs.mimic_env_cfg.DataGenConfig = <factory>datagen_config:datagen_config: ~isaaclab.envs.mimic_env_cfg.DataGenConfig~isaaclab.envs.mimic_env_cfg.DataGenConfig == <factory><factory>, subtask_configs: dict[strsubtask_configs:subtask_configs: dict[strdict[str, list[~isaaclab.envs.mimic_env_cfg.SubTaskConfig]] = <factory>list[~isaaclab.envs.mimic_env_cfg.SubTaskConfig]]list[~isaaclab.envs.mimic_env_cfg.SubTaskConfig]] == <factory><factory>, task_constraint_configs: list[~isaaclab.envs.mimic_env_cfg.SubTaskConstraintConfig] = <factory>task_constraint_configs:task_constraint_configs: list[~isaaclab.envs.mimic_env_cfg.SubTaskConstraintConfig]list[~isaaclab.envs.mimic_env_cfg.SubTaskConstraintConfig] == <factory><factory>, mimic_recorder_config: ~isaaclab.managers.recorder_manager.RecorderManagerBaseCfg | None = <factory>mimic_recorder_config:mimic_recorder_config: ~isaaclab.managers.recorder_manager.RecorderManagerBaseCfg~isaaclab.managers.recorder_manager.RecorderManagerBaseCfg || NoneNone == <factory><factory>, viewer: ~isaaclab.envs.common.ViewerCfg = <factory>viewer:viewer: ~isaaclab.envs.common.ViewerCfg~isaaclab.envs.common.ViewerCfg == <factory><factory>, sim: ~isaaclab.sim.simulation_cfg.SimulationCfg = <factory>sim:sim: ~isaaclab.sim.simulation_cfg.SimulationCfg~isaaclab.sim.simulation_cfg.SimulationCfg == <factory><factory>, ui_window_class_type: type | None = <class 'isaaclab.envs.ui.manager_based_rl_env_window.ManagerBasedRLEnvWindow'>ui_window_class_type:ui_window_class_type: typetype || NoneNone == <class<class 'isaaclab.envs.ui.manager_based_rl_env_window.ManagerBasedRLEnvWindow'>'isaaclab.envs.ui.manager_based_rl_env_window.ManagerBasedRLEnvWindow'>, seed: int | None = <factory>seed:seed: intint || NoneNone == <factory><factory>, decimation: int = <factory>decimation:decimation: intint == <factory><factory>, scene: ~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ObjectTableSceneCfg = <factory>scene:scene: ~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ObjectTableSceneCfg~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ObjectTableSceneCfg == <factory><factory>, recorders: object = <factory>recorders:recorders: objectobject == <factory><factory>, observations: ~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ObservationsCfg = <factory>observations:observations: ~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ObservationsCfg~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ObservationsCfg == <factory><factory>, actions: ~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ActionsCfg = <factory>actions:actions: ~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ActionsCfg~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ActionsCfg == <factory><factory>, events: object = <factory>events:events: objectobject == <factory><factory>, rerender_on_reset: bool = <factory>rerender_on_reset:rerender_on_reset: boolbool == <factory><factory>, num_rerenders_on_reset: int = <factory>num_rerenders_on_reset:num_rerenders_on_reset: intint == <factory><factory>, wait_for_textures: bool = <factory>wait_for_textures:wait_for_textures: boolbool == <factory><factory>, xr: ~isaaclab.devices.openxr.xr_cfg.XrCfg = <factory>xr:xr: ~isaaclab.devices.openxr.xr_cfg.XrCfg~isaaclab.devices.openxr.xr_cfg.XrCfg == <factory><factory>, teleop_devices: ~isaaclab.devices.device_base.DevicesCfg = <factory>teleop_devices:teleop_devices: ~isaaclab.devices.device_base.DevicesCfg~isaaclab.devices.device_base.DevicesCfg == <factory><factory>, export_io_descriptors: bool = <factory>export_io_descriptors:export_io_descriptors: boolbool == <factory><factory>, log_dir: str | None = <factory>log_dir:log_dir: strstr || NoneNone == <factory><factory>, is_finite_horizon: bool = <factory>is_finite_horizon:is_finite_horizon: boolbool == <factory><factory>, episode_length_s: float = <factory>episode_length_s:episode_length_s: floatfloat == <factory><factory>, rewards: object = <factory>rewards:rewards: objectobject == <factory><factory>, terminations: ~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.TerminationsCfg = <factory>terminations:terminations: ~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.TerminationsCfg~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.TerminationsCfg == <factory><factory>, curriculum: object | None = <factory>curriculum:curriculum: objectobject || NoneNone == <factory><factory>, commands: object | None = <factory>commands:commands: objectobject || NoneNone == <factory><factory>)) → None→→ NoneNoneNone
```


```python
ui_window_class_typeui_window_class_typeui_window_class_type
```

alias of ManagerBasedRLEnvWindowManagerBasedRLEnvWindow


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
scenescenescene::: ObjectTableSceneCfgObjectTableSceneCfg
```

Scene settings.


Please refer to the isaaclab.scene.InteractiveSceneCfgisaaclab.scene.InteractiveSceneCfg class for more details.


```python
recordersrecordersrecorders::: objectobject
```

Recorder settings. Defaults to recording nothing.


Please refer to the isaaclab.managers.RecorderManagerisaaclab.managers.RecorderManager class for more details.


```python
observationsobservationsobservations::: ObservationsCfgObservationsCfg
```

Observation space settings.


Please refer to the isaaclab.managers.ObservationManagerisaaclab.managers.ObservationManager class for more details.


```python
actionsactionsactions::: ActionsCfgActionsCfg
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
xrxrxr::: XrCfgXrCfg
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
is_finite_horizonis_finite_horizonis_finite_horizon::: boolbool
```

Whether the learning task is treated as a finite or infinite horizon problem for the agent. Defaults to False, which means the task is treated as an infinite horizon problem.


This flag handles the subtleties of finite and infinite horizon tasks:


- **Finite horizon**: no penalty or bootstrapping value is required by the the agent for running out of time. However, the environment still needs to terminate the episode after the time limit is reached.

- **Infinite horizon**: the agent needs to bootstrap the value of the state at the end of the episode. This is done by sending a time-limit (or truncated) done signal to the agent, which triggers this bootstrapping calculation.


If True, then the environment is treated as a finite horizon problem and no time-out (or truncated) done signal is sent to the agent. If False, then the environment is treated as an infinite horizon problem and a time-out (or truncated) done signal is sent to the agent.


> **Note** The base ManagerBasedRLEnv class does not use this flag directly. It is used by the environment wrappers to determine what type of done signal to send to the corresponding learning agent.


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
terminationsterminationsterminations::: TerminationsCfgTerminationsCfg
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


### Galbot Right Arm Suction Cube Stack Rel Mimic Env Cfg


```python
classclassclass isaaclab_mimic.envs.galbot_stack_rmp_rel_mimic_env_cfg.isaaclab_mimic.envs.galbot_stack_rmp_rel_mimic_env_cfg.isaaclab_mimic.envs.galbot_stack_rmp_rel_mimic_env_cfg.RmpFlowGalbotRightArmSuctionCubeStackRelMimicEnvCfgRmpFlowGalbotRightArmSuctionCubeStackRelMimicEnvCfgRmpFlowGalbotRightArmSuctionCubeStackRelMimicEnvCfg[source][source][source]
```

Bases: RmpFlowGalbotRightArmCubeStackEnvCfg, MimicEnvCfgMimicEnvCfg


Isaac Lab Mimic environment config class for Galbot Suction Gripper Cube Stack RmpFlow Rel env.


Methods:


__init____init__([datagen_config, subtask_configs, ...])


Classes:


ui_window_class_typeui_window_class_type alias of ManagerBasedRLEnvWindowManagerBasedRLEnvWindow


Attributes:


viewerviewer Viewer configuration. simsim Physics simulation configuration. seedseed The seed for the random number generator. decimationdecimation Number of control action updates @ sim dt per policy dt. scenescene Scene settings. recordersrecorders Recorder settings. observationsobservations Observation space settings. actionsactions Action space settings. eventsevents Event settings. rerender_on_resetrerender_on_reset Whether a render step is performed again after at least one environment has been reset. num_rerenders_on_resetnum_rerenders_on_reset Number of render steps to perform after reset. wait_for_textureswait_for_textures True to wait for assets to be loaded completely, False otherwise. xrxr Configuration for viewing and interacting with the environment through an XR device. teleop_devicesteleop_devices Configuration for teleoperation devices. export_io_descriptorsexport_io_descriptors Whether to export the IO descriptors for the environment. log_dirlog_dir Directory for logging experiment artifacts. is_finite_horizonis_finite_horizon Whether the learning task is treated as a finite or infinite horizon problem for the agent. episode_length_sepisode_length_s Duration of an episode (in seconds). rewardsrewards Reward settings. terminationsterminations Termination settings. curriculumcurriculum Curriculum settings. commandscommands Command settings.


```python
__init____init____init__((datagen_config: ~isaaclab.envs.mimic_env_cfg.DataGenConfig = <factory>datagen_config:datagen_config: ~isaaclab.envs.mimic_env_cfg.DataGenConfig~isaaclab.envs.mimic_env_cfg.DataGenConfig == <factory><factory>, subtask_configs: dict[strsubtask_configs:subtask_configs: dict[strdict[str, list[~isaaclab.envs.mimic_env_cfg.SubTaskConfig]] = <factory>list[~isaaclab.envs.mimic_env_cfg.SubTaskConfig]]list[~isaaclab.envs.mimic_env_cfg.SubTaskConfig]] == <factory><factory>, task_constraint_configs: list[~isaaclab.envs.mimic_env_cfg.SubTaskConstraintConfig] = <factory>task_constraint_configs:task_constraint_configs: list[~isaaclab.envs.mimic_env_cfg.SubTaskConstraintConfig]list[~isaaclab.envs.mimic_env_cfg.SubTaskConstraintConfig] == <factory><factory>, mimic_recorder_config: ~isaaclab.managers.recorder_manager.RecorderManagerBaseCfg | None = <factory>mimic_recorder_config:mimic_recorder_config: ~isaaclab.managers.recorder_manager.RecorderManagerBaseCfg~isaaclab.managers.recorder_manager.RecorderManagerBaseCfg || NoneNone == <factory><factory>, viewer: ~isaaclab.envs.common.ViewerCfg = <factory>viewer:viewer: ~isaaclab.envs.common.ViewerCfg~isaaclab.envs.common.ViewerCfg == <factory><factory>, sim: ~isaaclab.sim.simulation_cfg.SimulationCfg = <factory>sim:sim: ~isaaclab.sim.simulation_cfg.SimulationCfg~isaaclab.sim.simulation_cfg.SimulationCfg == <factory><factory>, ui_window_class_type: type | None = <class 'isaaclab.envs.ui.manager_based_rl_env_window.ManagerBasedRLEnvWindow'>ui_window_class_type:ui_window_class_type: typetype || NoneNone == <class<class 'isaaclab.envs.ui.manager_based_rl_env_window.ManagerBasedRLEnvWindow'>'isaaclab.envs.ui.manager_based_rl_env_window.ManagerBasedRLEnvWindow'>, seed: int | None = <factory>seed:seed: intint || NoneNone == <factory><factory>, decimation: int = <factory>decimation:decimation: intint == <factory><factory>, scene: ~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ObjectTableSceneCfg = <factory>scene:scene: ~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ObjectTableSceneCfg~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ObjectTableSceneCfg == <factory><factory>, recorders: object = <factory>recorders:recorders: objectobject == <factory><factory>, observations: ~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ObservationsCfg = <factory>observations:observations: ~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ObservationsCfg~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ObservationsCfg == <factory><factory>, actions: ~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ActionsCfg = <factory>actions:actions: ~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ActionsCfg~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ActionsCfg == <factory><factory>, events: object = <factory>events:events: objectobject == <factory><factory>, rerender_on_reset: bool = <factory>rerender_on_reset:rerender_on_reset: boolbool == <factory><factory>, num_rerenders_on_reset: int = <factory>num_rerenders_on_reset:num_rerenders_on_reset: intint == <factory><factory>, wait_for_textures: bool = <factory>wait_for_textures:wait_for_textures: boolbool == <factory><factory>, xr: ~isaaclab.devices.openxr.xr_cfg.XrCfg = <factory>xr:xr: ~isaaclab.devices.openxr.xr_cfg.XrCfg~isaaclab.devices.openxr.xr_cfg.XrCfg == <factory><factory>, teleop_devices: ~isaaclab.devices.device_base.DevicesCfg = <factory>teleop_devices:teleop_devices: ~isaaclab.devices.device_base.DevicesCfg~isaaclab.devices.device_base.DevicesCfg == <factory><factory>, export_io_descriptors: bool = <factory>export_io_descriptors:export_io_descriptors: boolbool == <factory><factory>, log_dir: str | None = <factory>log_dir:log_dir: strstr || NoneNone == <factory><factory>, is_finite_horizon: bool = <factory>is_finite_horizon:is_finite_horizon: boolbool == <factory><factory>, episode_length_s: float = <factory>episode_length_s:episode_length_s: floatfloat == <factory><factory>, rewards: object = <factory>rewards:rewards: objectobject == <factory><factory>, terminations: ~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.TerminationsCfg = <factory>terminations:terminations: ~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.TerminationsCfg~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.TerminationsCfg == <factory><factory>, curriculum: object | None = <factory>curriculum:curriculum: objectobject || NoneNone == <factory><factory>, commands: object | None = <factory>commands:commands: objectobject || NoneNone == <factory><factory>)) → None→→ NoneNoneNone
```


```python
ui_window_class_typeui_window_class_typeui_window_class_type
```

alias of ManagerBasedRLEnvWindowManagerBasedRLEnvWindow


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
scenescenescene::: ObjectTableSceneCfgObjectTableSceneCfg
```

Scene settings.


Please refer to the isaaclab.scene.InteractiveSceneCfgisaaclab.scene.InteractiveSceneCfg class for more details.


```python
recordersrecordersrecorders::: objectobject
```

Recorder settings. Defaults to recording nothing.


Please refer to the isaaclab.managers.RecorderManagerisaaclab.managers.RecorderManager class for more details.


```python
observationsobservationsobservations::: ObservationsCfgObservationsCfg
```

Observation space settings.


Please refer to the isaaclab.managers.ObservationManagerisaaclab.managers.ObservationManager class for more details.


```python
actionsactionsactions::: ActionsCfgActionsCfg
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
xrxrxr::: XrCfgXrCfg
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
is_finite_horizonis_finite_horizonis_finite_horizon::: boolbool
```

Whether the learning task is treated as a finite or infinite horizon problem for the agent. Defaults to False, which means the task is treated as an infinite horizon problem.


This flag handles the subtleties of finite and infinite horizon tasks:


- **Finite horizon**: no penalty or bootstrapping value is required by the the agent for running out of time. However, the environment still needs to terminate the episode after the time limit is reached.

- **Infinite horizon**: the agent needs to bootstrap the value of the state at the end of the episode. This is done by sending a time-limit (or truncated) done signal to the agent, which triggers this bootstrapping calculation.


If True, then the environment is treated as a finite horizon problem and no time-out (or truncated) done signal is sent to the agent. If False, then the environment is treated as an infinite horizon problem and a time-out (or truncated) done signal is sent to the agent.


> **Note** The base ManagerBasedRLEnv class does not use this flag directly. It is used by the environment wrappers to determine what type of done signal to send to the corresponding learning agent.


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
terminationsterminationsterminations::: TerminationsCfgTerminationsCfg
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


### Galbot Cube Stack Abs Mimic Env (RmpFlow)


```python
classclassclass isaaclab_mimic.envs.galbot_stack_rmp_abs_mimic_env.isaaclab_mimic.envs.galbot_stack_rmp_abs_mimic_env.isaaclab_mimic.envs.galbot_stack_rmp_abs_mimic_env.RmpFlowGalbotCubeStackAbsMimicEnvRmpFlowGalbotCubeStackAbsMimicEnvRmpFlowGalbotCubeStackAbsMimicEnv[source][source][source]
```

Bases: FrankaCubeStackIKAbsMimicEnvFrankaCubeStackIKAbsMimicEnv


Isaac Lab Mimic environment wrapper class for Galbot Cube Stack RmpFlow Absolute env.


Methods:


get_object_posesget_object_poses([env_ids]) Rewrite this function to get the pose of each object in robot base frame, relevant to Isaac Lab Mimic data generation in the current scene. __init____init__(cfg[, render_mode]) Initialize the environment. __new____new__(cls, *args, **kwargs) action_to_target_eef_poseaction_to_target_eef_pose(action) Convert action to target pose. actions_to_gripper_actionsactions_to_gripper_actions(actions) Extract gripper actions. closeclose() Cleanup for the environment. export_IO_descriptorsexport_IO_descriptors([output_dir]) Export the IO descriptors for the environment. get_navigation_stateget_navigation_state([env_ids]) Optional method. get_robot_eef_poseget_robot_eef_pose(eef_name[, env_ids]) Get current robot end effector pose. get_subtask_start_signalsget_subtask_start_signals([env_ids]) Gets a dictionary of start signal flags for each subtask in a task. get_subtask_term_signalsget_subtask_term_signals([env_ids]) Get subtask termination signals. load_managersload_managers() Load the managers for the environment. renderrender([recompute]) Run rendering without stepping through the physics. resetreset([seed, env_ids, options]) Resets the specified environments and returns observations. reset_toreset_to(state, env_ids[, seed, is_relative]) Resets specified environments to provided states. seedseed([seed]) Set the seed for the environment. serializeserialize() Save all information needed to re-instantiate this environment in a dictionary. setup_manager_visualizerssetup_manager_visualizers() Creates live visualizers for manager terms. stepstep(action) Execute one time-step of the environment's dynamics and reset terminated environments. target_eef_pose_to_actiontarget_eef_pose_to_action(...[, noise, env_id]) Convert target pose to action.


Attributes:


devicedevice The device on which the environment is running. get_IO_descriptorsget_IO_descriptors Get the IO descriptors for the environment. is_vector_envis_vector_env Whether the environment is a vectorized environment. max_episode_lengthmax_episode_length Maximum episode length in environment steps. max_episode_length_smax_episode_length_s Maximum episode length in seconds. metadatametadata Metadata for the environment. num_envsnum_envs The number of instances of the environment that are running. physics_dtphysics_dt The physics time-step (in s). step_dtstep_dt The environment stepping time-step (in s). cfgcfg Configuration for the environment.


```python
get_object_posesget_object_posesget_object_poses((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Rewrite this function to get the pose of each object in robot base frame, relevant to Isaac Lab Mimic data generation in the current scene.


**Parameters:**
 — env_ids – Environment indices to get the pose for. If None, all envs are considered.


**Returns:**
 — A dictionary that maps object names to object pose matrix in base frame of robot (4x4 torch.Tensor)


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
action_to_target_eef_poseaction_to_target_eef_poseaction_to_target_eef_pose((actionactionaction::: torch.Tensortorch.Tensortorch.Tensor)) → dict[str, torch.Tensor]→→ dict[str, torch.Tensor]dictdict[[[strstr,,, torch.Tensortorch.Tensor]]]
```

Convert action to target pose.


```python
actions_to_gripper_actionsactions_to_gripper_actionsactions_to_gripper_actions((actionsactionsactions::: torch.Tensortorch.Tensortorch.Tensor)) → dict[str, torch.Tensor]→→ dict[str, torch.Tensor]dictdict[[[strstr,,, torch.Tensortorch.Tensor]]]
```

Extract gripper actions.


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
get_navigation_stateget_navigation_stateget_navigation_state((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone)) → dict[str, torch.Tensor]→→ dict[str, torch.Tensor]dictdict[[[strstr,,, torch.Tensortorch.Tensor]]]
```

Optional method. Only required when using navigation controller locomanipulation data generation.


Gets the navigation state of the robot. Required when use of the navigation controller is enabled. The navigation state includes a boolean flag “is_navigating” to indicate when the robot is under control by the navigation controller, and a boolean flag “navigation_goal_reached” to indicate when the navigation goal has been reached.


**Parameters:**
 — env_ids – The environment index to get the navigation state for. If None, all envs are considered.


**Returns:**
 — A dictionary that of navigation state flags (False or True).


```python
get_robot_eef_poseget_robot_eef_poseget_robot_eef_pose((eef_nameeef_nameeef_name::: strstrstr, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor
```

Get current robot end effector pose.


```python
get_subtask_start_signalsget_subtask_start_signalsget_subtask_start_signals((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone)) → dict[str, torch.Tensor]→→ dict[str, torch.Tensor]dictdict[[[strstr,,, torch.Tensortorch.Tensor]]]
```

Gets a dictionary of start signal flags for each subtask in a task. The flag is 1 when the subtask has started and 0 otherwise. The implementation of this method is required if intending to enable automatic subtask start signal annotation when running the dataset annotation tool. This method can be kept unimplemented if intending to use manual subtask start signal annotation.


**Parameters:**
 — env_ids – Environment indices to get the start signals for. If None, all envs are considered.


**Returns:**
 — A dictionary start signal flags (False or True) for each subtask.


```python
get_subtask_term_signalsget_subtask_term_signalsget_subtask_term_signals((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone)) → dict[str, torch.Tensor]→→ dict[str, torch.Tensor]dictdict[[[strstr,,, torch.Tensortorch.Tensor]]]
```

Get subtask termination signals.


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
serializeserializeserialize(())
```

Save all information needed to re-instantiate this environment in a dictionary. This is the same as @env_meta - environment metadata stored in hdf5 datasets, and used in utils/env_utils.py.


```python
setup_manager_visualizerssetup_manager_visualizerssetup_manager_visualizers(())
```

Creates live visualizers for manager terms.


```python
stepstepstep((actionactionaction::: torch.Tensortorch.Tensortorch.Tensor)) → tuple[Dict[str, torch.Tensor | Dict[str, torch.Tensor]], torch.Tensor, torch.Tensor, torch.Tensor, dict]→→ tuple[Dict[str, torch.Tensor | Dict[str, torch.Tensor]], torch.Tensor, torch.Tensor, torch.Tensor, dict]tupletuple[[[DictDict[[[strstr,,, torch.Tensortorch.Tensor ||| DictDict[[[strstr,,, torch.Tensortorch.Tensor]]]]]],,, torch.Tensortorch.Tensor,,, torch.Tensortorch.Tensor,,, torch.Tensortorch.Tensor,,, dictdict]]]
```

Execute one time-step of the environment’s dynamics and reset terminated environments.


Unlike the ManagerBasedEnv.step class, the function performs the following operations:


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
target_eef_pose_to_actiontarget_eef_pose_to_actiontarget_eef_pose_to_action((target_eef_pose_dicttarget_eef_pose_dicttarget_eef_pose_dict::: dictdictdict, gripper_action_dictgripper_action_dictgripper_action_dict::: dictdictdict, noisenoisenoise::: float | Nonefloatfloat ||| NoneNone === NoneNoneNone, env_idenv_idenv_id::: intintint === 000)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor
```

Convert target pose to action.


This method transforms a dictionary of target end-effector poses and gripper actions into a single action tensor that can be used by the environment.


The function: 1. Extracts target position and rotation from the pose dictionary 2. Extracts gripper action for the end effector 3. Concatenates position and quaternion rotation into a pose action 4. Optionally adds noise to the pose action for exploration 5. Combines pose action with gripper action into a final action tensor


**Parameters:**
 — target_eef_pose_dict – Dictionary containing target end-effector pose(s), with keys as eef names and values as pose tensors. gripper_action_dict – Dictionary containing gripper action(s), with keys as eef names and values as action tensors. noise – Optional noise magnitude to apply to the pose action for exploration. If provided, random noise is generated and added to the pose action. env_id – Environment ID for multi-environment setups, defaults to 0.


**Returns:**
 — A single action tensor combining pose and gripper commands.


**Return type:**
 — torch.Tensortorch.Tensor


```python
cfgcfgcfg::: ManagerBasedRLEnvCfgManagerBasedRLEnvCfg
```

Configuration for the environment.


### Galbot Left Arm Gripper Cube Stack Abs Mimic Env Cfg


```python
classclassclass isaaclab_mimic.envs.galbot_stack_rmp_abs_mimic_env_cfg.isaaclab_mimic.envs.galbot_stack_rmp_abs_mimic_env_cfg.isaaclab_mimic.envs.galbot_stack_rmp_abs_mimic_env_cfg.RmpFlowGalbotLeftArmGripperCubeStackAbsMimicEnvCfgRmpFlowGalbotLeftArmGripperCubeStackAbsMimicEnvCfgRmpFlowGalbotLeftArmGripperCubeStackAbsMimicEnvCfg[source][source][source]
```

Bases: RmpFlowGalbotLeftArmCubeStackEnvCfg, MimicEnvCfgMimicEnvCfg


Isaac Lab Mimic environment config class for Galbot Gripper Cube Stack IK Rel env.


Methods:


__init____init__([datagen_config, subtask_configs, ...])


Classes:


ui_window_class_typeui_window_class_type alias of ManagerBasedRLEnvWindowManagerBasedRLEnvWindow


Attributes:


viewerviewer Viewer configuration. simsim Physics simulation configuration. seedseed The seed for the random number generator. decimationdecimation Number of control action updates @ sim dt per policy dt. scenescene Scene settings. recordersrecorders Recorder settings. observationsobservations Observation space settings. actionsactions Action space settings. eventsevents Event settings. rerender_on_resetrerender_on_reset Whether a render step is performed again after at least one environment has been reset. num_rerenders_on_resetnum_rerenders_on_reset Number of render steps to perform after reset. wait_for_textureswait_for_textures True to wait for assets to be loaded completely, False otherwise. xrxr Configuration for viewing and interacting with the environment through an XR device. teleop_devicesteleop_devices Configuration for teleoperation devices. export_io_descriptorsexport_io_descriptors Whether to export the IO descriptors for the environment. log_dirlog_dir Directory for logging experiment artifacts. is_finite_horizonis_finite_horizon Whether the learning task is treated as a finite or infinite horizon problem for the agent. episode_length_sepisode_length_s Duration of an episode (in seconds). rewardsrewards Reward settings. terminationsterminations Termination settings. curriculumcurriculum Curriculum settings. commandscommands Command settings.


```python
__init____init____init__((datagen_config: ~isaaclab.envs.mimic_env_cfg.DataGenConfig = <factory>datagen_config:datagen_config: ~isaaclab.envs.mimic_env_cfg.DataGenConfig~isaaclab.envs.mimic_env_cfg.DataGenConfig == <factory><factory>, subtask_configs: dict[strsubtask_configs:subtask_configs: dict[strdict[str, list[~isaaclab.envs.mimic_env_cfg.SubTaskConfig]] = <factory>list[~isaaclab.envs.mimic_env_cfg.SubTaskConfig]]list[~isaaclab.envs.mimic_env_cfg.SubTaskConfig]] == <factory><factory>, task_constraint_configs: list[~isaaclab.envs.mimic_env_cfg.SubTaskConstraintConfig] = <factory>task_constraint_configs:task_constraint_configs: list[~isaaclab.envs.mimic_env_cfg.SubTaskConstraintConfig]list[~isaaclab.envs.mimic_env_cfg.SubTaskConstraintConfig] == <factory><factory>, mimic_recorder_config: ~isaaclab.managers.recorder_manager.RecorderManagerBaseCfg | None = <factory>mimic_recorder_config:mimic_recorder_config: ~isaaclab.managers.recorder_manager.RecorderManagerBaseCfg~isaaclab.managers.recorder_manager.RecorderManagerBaseCfg || NoneNone == <factory><factory>, viewer: ~isaaclab.envs.common.ViewerCfg = <factory>viewer:viewer: ~isaaclab.envs.common.ViewerCfg~isaaclab.envs.common.ViewerCfg == <factory><factory>, sim: ~isaaclab.sim.simulation_cfg.SimulationCfg = <factory>sim:sim: ~isaaclab.sim.simulation_cfg.SimulationCfg~isaaclab.sim.simulation_cfg.SimulationCfg == <factory><factory>, ui_window_class_type: type | None = <class 'isaaclab.envs.ui.manager_based_rl_env_window.ManagerBasedRLEnvWindow'>ui_window_class_type:ui_window_class_type: typetype || NoneNone == <class<class 'isaaclab.envs.ui.manager_based_rl_env_window.ManagerBasedRLEnvWindow'>'isaaclab.envs.ui.manager_based_rl_env_window.ManagerBasedRLEnvWindow'>, seed: int | None = <factory>seed:seed: intint || NoneNone == <factory><factory>, decimation: int = <factory>decimation:decimation: intint == <factory><factory>, scene: ~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ObjectTableSceneCfg = <factory>scene:scene: ~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ObjectTableSceneCfg~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ObjectTableSceneCfg == <factory><factory>, recorders: object = <factory>recorders:recorders: objectobject == <factory><factory>, observations: ~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ObservationsCfg = <factory>observations:observations: ~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ObservationsCfg~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ObservationsCfg == <factory><factory>, actions: ~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ActionsCfg = <factory>actions:actions: ~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ActionsCfg~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ActionsCfg == <factory><factory>, events: object = <factory>events:events: objectobject == <factory><factory>, rerender_on_reset: bool = <factory>rerender_on_reset:rerender_on_reset: boolbool == <factory><factory>, num_rerenders_on_reset: int = <factory>num_rerenders_on_reset:num_rerenders_on_reset: intint == <factory><factory>, wait_for_textures: bool = <factory>wait_for_textures:wait_for_textures: boolbool == <factory><factory>, xr: ~isaaclab.devices.openxr.xr_cfg.XrCfg = <factory>xr:xr: ~isaaclab.devices.openxr.xr_cfg.XrCfg~isaaclab.devices.openxr.xr_cfg.XrCfg == <factory><factory>, teleop_devices: ~isaaclab.devices.device_base.DevicesCfg = <factory>teleop_devices:teleop_devices: ~isaaclab.devices.device_base.DevicesCfg~isaaclab.devices.device_base.DevicesCfg == <factory><factory>, export_io_descriptors: bool = <factory>export_io_descriptors:export_io_descriptors: boolbool == <factory><factory>, log_dir: str | None = <factory>log_dir:log_dir: strstr || NoneNone == <factory><factory>, is_finite_horizon: bool = <factory>is_finite_horizon:is_finite_horizon: boolbool == <factory><factory>, episode_length_s: float = <factory>episode_length_s:episode_length_s: floatfloat == <factory><factory>, rewards: object = <factory>rewards:rewards: objectobject == <factory><factory>, terminations: ~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.TerminationsCfg = <factory>terminations:terminations: ~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.TerminationsCfg~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.TerminationsCfg == <factory><factory>, curriculum: object | None = <factory>curriculum:curriculum: objectobject || NoneNone == <factory><factory>, commands: object | None = <factory>commands:commands: objectobject || NoneNone == <factory><factory>)) → None→→ NoneNoneNone
```


```python
ui_window_class_typeui_window_class_typeui_window_class_type
```

alias of ManagerBasedRLEnvWindowManagerBasedRLEnvWindow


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
scenescenescene::: ObjectTableSceneCfgObjectTableSceneCfg
```

Scene settings.


Please refer to the isaaclab.scene.InteractiveSceneCfgisaaclab.scene.InteractiveSceneCfg class for more details.


```python
recordersrecordersrecorders::: objectobject
```

Recorder settings. Defaults to recording nothing.


Please refer to the isaaclab.managers.RecorderManagerisaaclab.managers.RecorderManager class for more details.


```python
observationsobservationsobservations::: ObservationsCfgObservationsCfg
```

Observation space settings.


Please refer to the isaaclab.managers.ObservationManagerisaaclab.managers.ObservationManager class for more details.


```python
actionsactionsactions::: ActionsCfgActionsCfg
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
xrxrxr::: XrCfgXrCfg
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
is_finite_horizonis_finite_horizonis_finite_horizon::: boolbool
```

Whether the learning task is treated as a finite or infinite horizon problem for the agent. Defaults to False, which means the task is treated as an infinite horizon problem.


This flag handles the subtleties of finite and infinite horizon tasks:


- **Finite horizon**: no penalty or bootstrapping value is required by the the agent for running out of time. However, the environment still needs to terminate the episode after the time limit is reached.

- **Infinite horizon**: the agent needs to bootstrap the value of the state at the end of the episode. This is done by sending a time-limit (or truncated) done signal to the agent, which triggers this bootstrapping calculation.


If True, then the environment is treated as a finite horizon problem and no time-out (or truncated) done signal is sent to the agent. If False, then the environment is treated as an infinite horizon problem and a time-out (or truncated) done signal is sent to the agent.


> **Note** The base ManagerBasedRLEnv class does not use this flag directly. It is used by the environment wrappers to determine what type of done signal to send to the corresponding learning agent.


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
terminationsterminationsterminations::: TerminationsCfgTerminationsCfg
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


### Galbot Right Arm Suction Cube Stack Abs Mimic Env Cfg


```python
classclassclass isaaclab_mimic.envs.galbot_stack_rmp_abs_mimic_env_cfg.isaaclab_mimic.envs.galbot_stack_rmp_abs_mimic_env_cfg.isaaclab_mimic.envs.galbot_stack_rmp_abs_mimic_env_cfg.RmpFlowGalbotRightArmSuctionCubeStackAbsMimicEnvCfgRmpFlowGalbotRightArmSuctionCubeStackAbsMimicEnvCfgRmpFlowGalbotRightArmSuctionCubeStackAbsMimicEnvCfg[source][source][source]
```

Bases: RmpFlowGalbotRightArmCubeStackEnvCfg, MimicEnvCfgMimicEnvCfg


Isaac Lab Mimic environment config class for Galbot Suction Gripper Cube Stack RmpFlow Abs env.


Methods:


__init____init__([datagen_config, subtask_configs, ...])


Classes:


ui_window_class_typeui_window_class_type alias of ManagerBasedRLEnvWindowManagerBasedRLEnvWindow


Attributes:


viewerviewer Viewer configuration. simsim Physics simulation configuration. seedseed The seed for the random number generator. decimationdecimation Number of control action updates @ sim dt per policy dt. scenescene Scene settings. recordersrecorders Recorder settings. observationsobservations Observation space settings. actionsactions Action space settings. eventsevents Event settings. rerender_on_resetrerender_on_reset Whether a render step is performed again after at least one environment has been reset. num_rerenders_on_resetnum_rerenders_on_reset Number of render steps to perform after reset. wait_for_textureswait_for_textures True to wait for assets to be loaded completely, False otherwise. xrxr Configuration for viewing and interacting with the environment through an XR device. teleop_devicesteleop_devices Configuration for teleoperation devices. export_io_descriptorsexport_io_descriptors Whether to export the IO descriptors for the environment. log_dirlog_dir Directory for logging experiment artifacts. is_finite_horizonis_finite_horizon Whether the learning task is treated as a finite or infinite horizon problem for the agent. episode_length_sepisode_length_s Duration of an episode (in seconds). rewardsrewards Reward settings. terminationsterminations Termination settings. curriculumcurriculum Curriculum settings. commandscommands Command settings.


```python
__init____init____init__((datagen_config: ~isaaclab.envs.mimic_env_cfg.DataGenConfig = <factory>datagen_config:datagen_config: ~isaaclab.envs.mimic_env_cfg.DataGenConfig~isaaclab.envs.mimic_env_cfg.DataGenConfig == <factory><factory>, subtask_configs: dict[strsubtask_configs:subtask_configs: dict[strdict[str, list[~isaaclab.envs.mimic_env_cfg.SubTaskConfig]] = <factory>list[~isaaclab.envs.mimic_env_cfg.SubTaskConfig]]list[~isaaclab.envs.mimic_env_cfg.SubTaskConfig]] == <factory><factory>, task_constraint_configs: list[~isaaclab.envs.mimic_env_cfg.SubTaskConstraintConfig] = <factory>task_constraint_configs:task_constraint_configs: list[~isaaclab.envs.mimic_env_cfg.SubTaskConstraintConfig]list[~isaaclab.envs.mimic_env_cfg.SubTaskConstraintConfig] == <factory><factory>, mimic_recorder_config: ~isaaclab.managers.recorder_manager.RecorderManagerBaseCfg | None = <factory>mimic_recorder_config:mimic_recorder_config: ~isaaclab.managers.recorder_manager.RecorderManagerBaseCfg~isaaclab.managers.recorder_manager.RecorderManagerBaseCfg || NoneNone == <factory><factory>, viewer: ~isaaclab.envs.common.ViewerCfg = <factory>viewer:viewer: ~isaaclab.envs.common.ViewerCfg~isaaclab.envs.common.ViewerCfg == <factory><factory>, sim: ~isaaclab.sim.simulation_cfg.SimulationCfg = <factory>sim:sim: ~isaaclab.sim.simulation_cfg.SimulationCfg~isaaclab.sim.simulation_cfg.SimulationCfg == <factory><factory>, ui_window_class_type: type | None = <class 'isaaclab.envs.ui.manager_based_rl_env_window.ManagerBasedRLEnvWindow'>ui_window_class_type:ui_window_class_type: typetype || NoneNone == <class<class 'isaaclab.envs.ui.manager_based_rl_env_window.ManagerBasedRLEnvWindow'>'isaaclab.envs.ui.manager_based_rl_env_window.ManagerBasedRLEnvWindow'>, seed: int | None = <factory>seed:seed: intint || NoneNone == <factory><factory>, decimation: int = <factory>decimation:decimation: intint == <factory><factory>, scene: ~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ObjectTableSceneCfg = <factory>scene:scene: ~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ObjectTableSceneCfg~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ObjectTableSceneCfg == <factory><factory>, recorders: object = <factory>recorders:recorders: objectobject == <factory><factory>, observations: ~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ObservationsCfg = <factory>observations:observations: ~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ObservationsCfg~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ObservationsCfg == <factory><factory>, actions: ~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ActionsCfg = <factory>actions:actions: ~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ActionsCfg~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ActionsCfg == <factory><factory>, events: object = <factory>events:events: objectobject == <factory><factory>, rerender_on_reset: bool = <factory>rerender_on_reset:rerender_on_reset: boolbool == <factory><factory>, num_rerenders_on_reset: int = <factory>num_rerenders_on_reset:num_rerenders_on_reset: intint == <factory><factory>, wait_for_textures: bool = <factory>wait_for_textures:wait_for_textures: boolbool == <factory><factory>, xr: ~isaaclab.devices.openxr.xr_cfg.XrCfg = <factory>xr:xr: ~isaaclab.devices.openxr.xr_cfg.XrCfg~isaaclab.devices.openxr.xr_cfg.XrCfg == <factory><factory>, teleop_devices: ~isaaclab.devices.device_base.DevicesCfg = <factory>teleop_devices:teleop_devices: ~isaaclab.devices.device_base.DevicesCfg~isaaclab.devices.device_base.DevicesCfg == <factory><factory>, export_io_descriptors: bool = <factory>export_io_descriptors:export_io_descriptors: boolbool == <factory><factory>, log_dir: str | None = <factory>log_dir:log_dir: strstr || NoneNone == <factory><factory>, is_finite_horizon: bool = <factory>is_finite_horizon:is_finite_horizon: boolbool == <factory><factory>, episode_length_s: float = <factory>episode_length_s:episode_length_s: floatfloat == <factory><factory>, rewards: object = <factory>rewards:rewards: objectobject == <factory><factory>, terminations: ~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.TerminationsCfg = <factory>terminations:terminations: ~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.TerminationsCfg~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.TerminationsCfg == <factory><factory>, curriculum: object | None = <factory>curriculum:curriculum: objectobject || NoneNone == <factory><factory>, commands: object | None = <factory>commands:commands: objectobject || NoneNone == <factory><factory>)) → None→→ NoneNoneNone
```


```python
ui_window_class_typeui_window_class_typeui_window_class_type
```

alias of ManagerBasedRLEnvWindowManagerBasedRLEnvWindow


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
scenescenescene::: ObjectTableSceneCfgObjectTableSceneCfg
```

Scene settings.


Please refer to the isaaclab.scene.InteractiveSceneCfgisaaclab.scene.InteractiveSceneCfg class for more details.


```python
recordersrecordersrecorders::: objectobject
```

Recorder settings. Defaults to recording nothing.


Please refer to the isaaclab.managers.RecorderManagerisaaclab.managers.RecorderManager class for more details.


```python
observationsobservationsobservations::: ObservationsCfgObservationsCfg
```

Observation space settings.


Please refer to the isaaclab.managers.ObservationManagerisaaclab.managers.ObservationManager class for more details.


```python
actionsactionsactions::: ActionsCfgActionsCfg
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
xrxrxr::: XrCfgXrCfg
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
is_finite_horizonis_finite_horizonis_finite_horizon::: boolbool
```

Whether the learning task is treated as a finite or infinite horizon problem for the agent. Defaults to False, which means the task is treated as an infinite horizon problem.


This flag handles the subtleties of finite and infinite horizon tasks:


- **Finite horizon**: no penalty or bootstrapping value is required by the the agent for running out of time. However, the environment still needs to terminate the episode after the time limit is reached.

- **Infinite horizon**: the agent needs to bootstrap the value of the state at the end of the episode. This is done by sending a time-limit (or truncated) done signal to the agent, which triggers this bootstrapping calculation.


If True, then the environment is treated as a finite horizon problem and no time-out (or truncated) done signal is sent to the agent. If False, then the environment is treated as an infinite horizon problem and a time-out (or truncated) done signal is sent to the agent.


> **Note** The base ManagerBasedRLEnv class does not use this flag directly. It is used by the environment wrappers to determine what type of done signal to send to the corresponding learning agent.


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
terminationsterminationsterminations::: TerminationsCfgTerminationsCfg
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


## Agibot Environments


### Pick Place Rel Mimic Env


```python
classclassclass isaaclab_mimic.envs.pick_place_mimic_env.isaaclab_mimic.envs.pick_place_mimic_env.isaaclab_mimic.envs.pick_place_mimic_env.PickPlaceRelMimicEnvPickPlaceRelMimicEnvPickPlaceRelMimicEnv[source][source][source]
```

Bases: FrankaCubeStackIKRelMimicEnvFrankaCubeStackIKRelMimicEnv


Isaac Lab Mimic environment wrapper class for DiffIK / RmpFlow Relative Pose Control env.


This MimicEnv is used when all observations are in the robot base frame.


Methods:


get_object_posesget_object_poses([env_ids]) Gets the pose of each object (including rigid objects and articulated objects) in the robot base frame. get_subtask_term_signalsget_subtask_term_signals([env_ids]) Gets a dictionary of termination signal flags for each subtask in a task. __init____init__(cfg[, render_mode]) Initialize the environment. __new____new__(cls, *args, **kwargs) action_to_target_eef_poseaction_to_target_eef_pose(action) Converts action (compatible with env.step) to a target pose for the end effector controller. actions_to_gripper_actionsactions_to_gripper_actions(actions) Extracts the gripper actuation part from a sequence of env actions (compatible with env.step). closeclose() Cleanup for the environment. export_IO_descriptorsexport_IO_descriptors([output_dir]) Export the IO descriptors for the environment. get_expected_attached_objectget_expected_attached_object(eef_name, ...) (SkillGen) Return the expected attached object for the given EEF/subtask. get_navigation_stateget_navigation_state([env_ids]) Optional method. get_robot_eef_poseget_robot_eef_pose(eef_name[, env_ids]) Get current robot end effector pose. get_subtask_start_signalsget_subtask_start_signals([env_ids]) Gets a dictionary of start signal flags for each subtask in a task. load_managersload_managers() Load the managers for the environment. renderrender([recompute]) Run rendering without stepping through the physics. resetreset([seed, env_ids, options]) Resets the specified environments and returns observations. reset_toreset_to(state, env_ids[, seed, is_relative]) Resets specified environments to provided states. seedseed([seed]) Set the seed for the environment. serializeserialize() Save all information needed to re-instantiate this environment in a dictionary. setup_manager_visualizerssetup_manager_visualizers() Creates live visualizers for manager terms. stepstep(action) Execute one time-step of the environment's dynamics and reset terminated environments. target_eef_pose_to_actiontarget_eef_pose_to_action(...[, ...]) Takes a target pose and gripper action for the end effector controller and returns an action (usually a normalized delta pose action) to try and achieve that target pose.


Attributes:


devicedevice The device on which the environment is running. get_IO_descriptorsget_IO_descriptors Get the IO descriptors for the environment. is_vector_envis_vector_env Whether the environment is a vectorized environment. max_episode_lengthmax_episode_length Maximum episode length in environment steps. max_episode_length_smax_episode_length_s Maximum episode length in seconds. metadatametadata Metadata for the environment. num_envsnum_envs The number of instances of the environment that are running. physics_dtphysics_dt The physics time-step (in s). step_dtstep_dt The environment stepping time-step (in s). cfgcfg Configuration for the environment.


```python
get_object_posesget_object_posesget_object_poses((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Gets the pose of each object (including rigid objects and articulated objects) in the robot base frame.


**Parameters:**
 — env_ids – Environment indices to get the pose for. If None, all envs are considered.


**Returns:**
 — A dictionary that maps object names to object pose matrix in robot base frame (4x4 torch.Tensor)


```python
get_subtask_term_signalsget_subtask_term_signalsget_subtask_term_signals((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone)) → dict[str, torch.Tensor]→→ dict[str, torch.Tensor]dictdict[[[strstr,,, torch.Tensortorch.Tensor]]][source][source][source]
```

Gets a dictionary of termination signal flags for each subtask in a task. The flag is 1 when the subtask has been completed and 0 otherwise. The implementation of this method is required if intending to enable automatic subtask term signal annotation when running the dataset annotation tool. This method can be kept unimplemented if intending to use manual subtask term signal annotation.


**Parameters:**
 — env_ids – Environment indices to get the termination signals for. If None, all envs are considered.


**Returns:**
 — A dictionary termination signal flags (False or True) for each subtask.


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
action_to_target_eef_poseaction_to_target_eef_poseaction_to_target_eef_pose((actionactionaction::: torch.Tensortorch.Tensortorch.Tensor)) → dict[str, torch.Tensor]→→ dict[str, torch.Tensor]dictdict[[[strstr,,, torch.Tensortorch.Tensor]]]
```

Converts action (compatible with env.step) to a target pose for the end effector controller. Inverse of @target_eef_pose_to_action. Usually used to infer a sequence of target controller poses from a demonstration trajectory using the recorded actions.


**Parameters:**
 — action – Environment action. Shape is (num_envs, action_dim)


**Returns:**
 — A dictionary of eef pose torch.Tensor that @action corresponds to


```python
actions_to_gripper_actionsactions_to_gripper_actionsactions_to_gripper_actions((actionsactionsactions::: torch.Tensortorch.Tensortorch.Tensor)) → dict[str, torch.Tensor]→→ dict[str, torch.Tensor]dictdict[[[strstr,,, torch.Tensortorch.Tensor]]]
```

Extracts the gripper actuation part from a sequence of env actions (compatible with env.step).


**Parameters:**
 — actions – environment actions. The shape is (num_envs, num steps in a demo, action_dim).


**Returns:**
 — A dictionary of torch.Tensor gripper actions. Key to each dict is an eef_name.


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
get_expected_attached_objectget_expected_attached_objectget_expected_attached_object((eef_nameeef_nameeef_name::: strstrstr, subtask_indexsubtask_indexsubtask_index::: intintint, env_cfgenv_cfgenv_cfg)) → str | None→→ str | Nonestrstr ||| NoneNone
```

(SkillGen) Return the expected attached object for the given EEF/subtask.


Assumes ‘stack’ subtasks place the object grasped in the preceding ‘grasp’ subtask. Returns None for ‘grasp’ (or others) at subtask start.


```python
get_navigation_stateget_navigation_stateget_navigation_state((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone)) → dict[str, torch.Tensor]→→ dict[str, torch.Tensor]dictdict[[[strstr,,, torch.Tensortorch.Tensor]]]
```

Optional method. Only required when using navigation controller locomanipulation data generation.


Gets the navigation state of the robot. Required when use of the navigation controller is enabled. The navigation state includes a boolean flag “is_navigating” to indicate when the robot is under control by the navigation controller, and a boolean flag “navigation_goal_reached” to indicate when the navigation goal has been reached.


**Parameters:**
 — env_ids – The environment index to get the navigation state for. If None, all envs are considered.


**Returns:**
 — A dictionary that of navigation state flags (False or True).


```python
get_robot_eef_poseget_robot_eef_poseget_robot_eef_pose((eef_nameeef_nameeef_name::: strstrstr, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor
```

Get current robot end effector pose. Should be the same frame as used by the robot end-effector controller.


**Parameters:**
 — eef_name – Name of the end effector. env_ids – Environment indices to get the pose for. If None, all envs are considered.


**Returns:**
 — A torch.Tensor eef pose matrix. Shape is (len(env_ids), 4, 4)


```python
get_subtask_start_signalsget_subtask_start_signalsget_subtask_start_signals((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone)) → dict[str, torch.Tensor]→→ dict[str, torch.Tensor]dictdict[[[strstr,,, torch.Tensortorch.Tensor]]]
```

Gets a dictionary of start signal flags for each subtask in a task. The flag is 1 when the subtask has started and 0 otherwise. The implementation of this method is required if intending to enable automatic subtask start signal annotation when running the dataset annotation tool. This method can be kept unimplemented if intending to use manual subtask start signal annotation.


**Parameters:**
 — env_ids – Environment indices to get the start signals for. If None, all envs are considered.


**Returns:**
 — A dictionary start signal flags (False or True) for each subtask.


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
serializeserializeserialize(())
```

Save all information needed to re-instantiate this environment in a dictionary. This is the same as @env_meta - environment metadata stored in hdf5 datasets, and used in utils/env_utils.py.


```python
setup_manager_visualizerssetup_manager_visualizerssetup_manager_visualizers(())
```

Creates live visualizers for manager terms.


```python
stepstepstep((actionactionaction::: torch.Tensortorch.Tensortorch.Tensor)) → tuple[Dict[str, torch.Tensor | Dict[str, torch.Tensor]], torch.Tensor, torch.Tensor, torch.Tensor, dict]→→ tuple[Dict[str, torch.Tensor | Dict[str, torch.Tensor]], torch.Tensor, torch.Tensor, torch.Tensor, dict]tupletuple[[[DictDict[[[strstr,,, torch.Tensortorch.Tensor ||| DictDict[[[strstr,,, torch.Tensortorch.Tensor]]]]]],,, torch.Tensortorch.Tensor,,, torch.Tensortorch.Tensor,,, torch.Tensortorch.Tensor,,, dictdict]]]
```

Execute one time-step of the environment’s dynamics and reset terminated environments.


Unlike the ManagerBasedEnv.step class, the function performs the following operations:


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
target_eef_pose_to_actiontarget_eef_pose_to_actiontarget_eef_pose_to_action((target_eef_pose_dicttarget_eef_pose_dicttarget_eef_pose_dict::: dictdictdict, gripper_action_dictgripper_action_dictgripper_action_dict::: dictdictdict, action_noise_dictaction_noise_dictaction_noise_dict::: dict | Nonedictdict ||| NoneNone === NoneNoneNone, env_idenv_idenv_id::: intintint === 000)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor
```

Takes a target pose and gripper action for the end effector controller and returns an action (usually a normalized delta pose action) to try and achieve that target pose. Noise is added to the target pose action if specified.


**Parameters:**
 — target_eef_pose_dict – Dictionary of 4x4 target eef pose for each end-effector. gripper_action_dict – Dictionary of gripper actions for each end-effector. noise – Noise to add to the action. If None, no noise is added. env_id – Environment index to get the action for.


**Returns:**
 — An action torch.Tensor that’s compatible with env.step().


```python
cfgcfgcfg::: ManagerBasedRLEnvCfgManagerBasedRLEnvCfg
```

Configuration for the environment.


### Pick Place Abs Mimic Env


```python
classclassclass isaaclab_mimic.envs.pick_place_mimic_env.isaaclab_mimic.envs.pick_place_mimic_env.isaaclab_mimic.envs.pick_place_mimic_env.PickPlaceAbsMimicEnvPickPlaceAbsMimicEnvPickPlaceAbsMimicEnv[source][source][source]
```

Bases: FrankaCubeStackIKAbsMimicEnvFrankaCubeStackIKAbsMimicEnv


Isaac Lab Mimic environment wrapper class for DiffIK / RmpFlow Absolute Pose Control env.


This MimicEnv is used when all observations are in the robot base frame.


Methods:


get_object_posesget_object_poses([env_ids]) Gets the pose of each object (including rigid objects and articulated objects) in the robot base frame. get_subtask_term_signalsget_subtask_term_signals([env_ids]) Gets a dictionary of termination signal flags for each subtask in a task. __init____init__(cfg[, render_mode]) Initialize the environment. __new____new__(cls, *args, **kwargs) action_to_target_eef_poseaction_to_target_eef_pose(action) Convert action to target pose. actions_to_gripper_actionsactions_to_gripper_actions(actions) Extract gripper actions. closeclose() Cleanup for the environment. export_IO_descriptorsexport_IO_descriptors([output_dir]) Export the IO descriptors for the environment. get_navigation_stateget_navigation_state([env_ids]) Optional method. get_robot_eef_poseget_robot_eef_pose(eef_name[, env_ids]) Get current robot end effector pose. get_subtask_start_signalsget_subtask_start_signals([env_ids]) Gets a dictionary of start signal flags for each subtask in a task. load_managersload_managers() Load the managers for the environment. renderrender([recompute]) Run rendering without stepping through the physics. resetreset([seed, env_ids, options]) Resets the specified environments and returns observations. reset_toreset_to(state, env_ids[, seed, is_relative]) Resets specified environments to provided states. seedseed([seed]) Set the seed for the environment. serializeserialize() Save all information needed to re-instantiate this environment in a dictionary. setup_manager_visualizerssetup_manager_visualizers() Creates live visualizers for manager terms. stepstep(action) Execute one time-step of the environment's dynamics and reset terminated environments. target_eef_pose_to_actiontarget_eef_pose_to_action(...[, noise, env_id]) Convert target pose to action.


Attributes:


devicedevice The device on which the environment is running. get_IO_descriptorsget_IO_descriptors Get the IO descriptors for the environment. is_vector_envis_vector_env Whether the environment is a vectorized environment. max_episode_lengthmax_episode_length Maximum episode length in environment steps. max_episode_length_smax_episode_length_s Maximum episode length in seconds. metadatametadata Metadata for the environment. num_envsnum_envs The number of instances of the environment that are running. physics_dtphysics_dt The physics time-step (in s). step_dtstep_dt The environment stepping time-step (in s). cfgcfg Configuration for the environment.


```python
get_object_posesget_object_posesget_object_poses((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Gets the pose of each object (including rigid objects and articulated objects) in the robot base frame.


**Parameters:**
 — env_ids – Environment indices to get the pose for. If None, all envs are considered.


**Returns:**
 — A dictionary that maps object names to object pose matrix in robot base frame (4x4 torch.Tensor)


```python
get_subtask_term_signalsget_subtask_term_signalsget_subtask_term_signals((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone)) → dict[str, torch.Tensor]→→ dict[str, torch.Tensor]dictdict[[[strstr,,, torch.Tensortorch.Tensor]]][source][source][source]
```

Gets a dictionary of termination signal flags for each subtask in a task. The flag is 1 when the subtask has been completed and 0 otherwise. The implementation of this method is required if intending to enable automatic subtask term signal annotation when running the dataset annotation tool. This method can be kept unimplemented if intending to use manual subtask term signal annotation.


**Parameters:**
 — env_ids – Environment indices to get the termination signals for. If None, all envs are considered.


**Returns:**
 — A dictionary termination signal flags (False or True) for each subtask.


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
action_to_target_eef_poseaction_to_target_eef_poseaction_to_target_eef_pose((actionactionaction::: torch.Tensortorch.Tensortorch.Tensor)) → dict[str, torch.Tensor]→→ dict[str, torch.Tensor]dictdict[[[strstr,,, torch.Tensortorch.Tensor]]]
```

Convert action to target pose.


```python
actions_to_gripper_actionsactions_to_gripper_actionsactions_to_gripper_actions((actionsactionsactions::: torch.Tensortorch.Tensortorch.Tensor)) → dict[str, torch.Tensor]→→ dict[str, torch.Tensor]dictdict[[[strstr,,, torch.Tensortorch.Tensor]]]
```

Extract gripper actions.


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
get_navigation_stateget_navigation_stateget_navigation_state((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone)) → dict[str, torch.Tensor]→→ dict[str, torch.Tensor]dictdict[[[strstr,,, torch.Tensortorch.Tensor]]]
```

Optional method. Only required when using navigation controller locomanipulation data generation.


Gets the navigation state of the robot. Required when use of the navigation controller is enabled. The navigation state includes a boolean flag “is_navigating” to indicate when the robot is under control by the navigation controller, and a boolean flag “navigation_goal_reached” to indicate when the navigation goal has been reached.


**Parameters:**
 — env_ids – The environment index to get the navigation state for. If None, all envs are considered.


**Returns:**
 — A dictionary that of navigation state flags (False or True).


```python
get_robot_eef_poseget_robot_eef_poseget_robot_eef_pose((eef_nameeef_nameeef_name::: strstrstr, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor
```

Get current robot end effector pose.


```python
get_subtask_start_signalsget_subtask_start_signalsget_subtask_start_signals((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone)) → dict[str, torch.Tensor]→→ dict[str, torch.Tensor]dictdict[[[strstr,,, torch.Tensortorch.Tensor]]]
```

Gets a dictionary of start signal flags for each subtask in a task. The flag is 1 when the subtask has started and 0 otherwise. The implementation of this method is required if intending to enable automatic subtask start signal annotation when running the dataset annotation tool. This method can be kept unimplemented if intending to use manual subtask start signal annotation.


**Parameters:**
 — env_ids – Environment indices to get the start signals for. If None, all envs are considered.


**Returns:**
 — A dictionary start signal flags (False or True) for each subtask.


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
serializeserializeserialize(())
```

Save all information needed to re-instantiate this environment in a dictionary. This is the same as @env_meta - environment metadata stored in hdf5 datasets, and used in utils/env_utils.py.


```python
setup_manager_visualizerssetup_manager_visualizerssetup_manager_visualizers(())
```

Creates live visualizers for manager terms.


```python
stepstepstep((actionactionaction::: torch.Tensortorch.Tensortorch.Tensor)) → tuple[Dict[str, torch.Tensor | Dict[str, torch.Tensor]], torch.Tensor, torch.Tensor, torch.Tensor, dict]→→ tuple[Dict[str, torch.Tensor | Dict[str, torch.Tensor]], torch.Tensor, torch.Tensor, torch.Tensor, dict]tupletuple[[[DictDict[[[strstr,,, torch.Tensortorch.Tensor ||| DictDict[[[strstr,,, torch.Tensortorch.Tensor]]]]]],,, torch.Tensortorch.Tensor,,, torch.Tensortorch.Tensor,,, torch.Tensortorch.Tensor,,, dictdict]]]
```

Execute one time-step of the environment’s dynamics and reset terminated environments.


Unlike the ManagerBasedEnv.step class, the function performs the following operations:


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
target_eef_pose_to_actiontarget_eef_pose_to_actiontarget_eef_pose_to_action((target_eef_pose_dicttarget_eef_pose_dicttarget_eef_pose_dict::: dictdictdict, gripper_action_dictgripper_action_dictgripper_action_dict::: dictdictdict, noisenoisenoise::: float | Nonefloatfloat ||| NoneNone === NoneNoneNone, env_idenv_idenv_id::: intintint === 000)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor
```

Convert target pose to action.


This method transforms a dictionary of target end-effector poses and gripper actions into a single action tensor that can be used by the environment.


The function: 1. Extracts target position and rotation from the pose dictionary 2. Extracts gripper action for the end effector 3. Concatenates position and quaternion rotation into a pose action 4. Optionally adds noise to the pose action for exploration 5. Combines pose action with gripper action into a final action tensor


**Parameters:**
 — target_eef_pose_dict – Dictionary containing target end-effector pose(s), with keys as eef names and values as pose tensors. gripper_action_dict – Dictionary containing gripper action(s), with keys as eef names and values as action tensors. noise – Optional noise magnitude to apply to the pose action for exploration. If provided, random noise is generated and added to the pose action. env_id – Environment ID for multi-environment setups, defaults to 0.


**Returns:**
 — A single action tensor combining pose and gripper commands.


**Return type:**
 — torch.Tensortorch.Tensor


```python
cfgcfgcfg::: ManagerBasedRLEnvCfgManagerBasedRLEnvCfg
```

Configuration for the environment.


### Agibot Place Upright Mug Mimic Env Cfg


```python
classclassclass isaaclab_mimic.envs.agibot_place_upright_mug_mimic_env_cfg.isaaclab_mimic.envs.agibot_place_upright_mug_mimic_env_cfg.isaaclab_mimic.envs.agibot_place_upright_mug_mimic_env_cfg.RmpFlowAgibotPlaceUprightMugMimicEnvCfgRmpFlowAgibotPlaceUprightMugMimicEnvCfgRmpFlowAgibotPlaceUprightMugMimicEnvCfg[source][source][source]
```

Bases: RmpFlowAgibotPlaceUprightMugEnvCfg, MimicEnvCfgMimicEnvCfg


Isaac Lab Mimic environment config class for Agibot Place Upright Mug env.


Methods:


__init____init__([datagen_config, subtask_configs, ...])


Classes:


ui_window_class_typeui_window_class_type alias of ManagerBasedRLEnvWindowManagerBasedRLEnvWindow


Attributes:


viewerviewer Viewer configuration. simsim Physics simulation configuration. seedseed The seed for the random number generator. decimationdecimation Number of control action updates @ sim dt per policy dt. scenescene Scene settings. recordersrecorders Recorder settings. observationsobservations Observation space settings. actionsactions Action space settings. eventsevents Event settings. rerender_on_resetrerender_on_reset Whether a render step is performed again after at least one environment has been reset. num_rerenders_on_resetnum_rerenders_on_reset Number of render steps to perform after reset. wait_for_textureswait_for_textures True to wait for assets to be loaded completely, False otherwise. xrxr Configuration for viewing and interacting with the environment through an XR device. teleop_devicesteleop_devices Configuration for teleoperation devices. export_io_descriptorsexport_io_descriptors Whether to export the IO descriptors for the environment. log_dirlog_dir Directory for logging experiment artifacts. is_finite_horizonis_finite_horizon Whether the learning task is treated as a finite or infinite horizon problem for the agent. episode_length_sepisode_length_s Duration of an episode (in seconds). rewardsrewards Reward settings. terminationsterminations Termination settings. curriculumcurriculum Curriculum settings. commandscommands Command settings.


```python
__init____init____init__((datagen_config: ~isaaclab.envs.mimic_env_cfg.DataGenConfig = <factory>datagen_config:datagen_config: ~isaaclab.envs.mimic_env_cfg.DataGenConfig~isaaclab.envs.mimic_env_cfg.DataGenConfig == <factory><factory>, subtask_configs: dict[strsubtask_configs:subtask_configs: dict[strdict[str, list[~isaaclab.envs.mimic_env_cfg.SubTaskConfig]] = <factory>list[~isaaclab.envs.mimic_env_cfg.SubTaskConfig]]list[~isaaclab.envs.mimic_env_cfg.SubTaskConfig]] == <factory><factory>, task_constraint_configs: list[~isaaclab.envs.mimic_env_cfg.SubTaskConstraintConfig] = <factory>task_constraint_configs:task_constraint_configs: list[~isaaclab.envs.mimic_env_cfg.SubTaskConstraintConfig]list[~isaaclab.envs.mimic_env_cfg.SubTaskConstraintConfig] == <factory><factory>, mimic_recorder_config: ~isaaclab.managers.recorder_manager.RecorderManagerBaseCfg | None = <factory>mimic_recorder_config:mimic_recorder_config: ~isaaclab.managers.recorder_manager.RecorderManagerBaseCfg~isaaclab.managers.recorder_manager.RecorderManagerBaseCfg || NoneNone == <factory><factory>, viewer: ~isaaclab.envs.common.ViewerCfg = <factory>viewer:viewer: ~isaaclab.envs.common.ViewerCfg~isaaclab.envs.common.ViewerCfg == <factory><factory>, sim: ~isaaclab.sim.simulation_cfg.SimulationCfg = <factory>sim:sim: ~isaaclab.sim.simulation_cfg.SimulationCfg~isaaclab.sim.simulation_cfg.SimulationCfg == <factory><factory>, ui_window_class_type: type | None = <class 'isaaclab.envs.ui.manager_based_rl_env_window.ManagerBasedRLEnvWindow'>ui_window_class_type:ui_window_class_type: typetype || NoneNone == <class<class 'isaaclab.envs.ui.manager_based_rl_env_window.ManagerBasedRLEnvWindow'>'isaaclab.envs.ui.manager_based_rl_env_window.ManagerBasedRLEnvWindow'>, seed: int | None = <factory>seed:seed: intint || NoneNone == <factory><factory>, decimation: int = <factory>decimation:decimation: intint == <factory><factory>, scene: ~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ObjectTableSceneCfg = <factory>scene:scene: ~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ObjectTableSceneCfg~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ObjectTableSceneCfg == <factory><factory>, recorders: object = <factory>recorders:recorders: objectobject == <factory><factory>, observations: ~isaaclab_tasks.manager_based.manipulation.place.config.agibot.place_toy2box_rmp_rel_env_cfg.ObservationsCfg = <factory>observations:observations: ~isaaclab_tasks.manager_based.manipulation.place.config.agibot.place_toy2box_rmp_rel_env_cfg.ObservationsCfg~isaaclab_tasks.manager_based.manipulation.place.config.agibot.place_toy2box_rmp_rel_env_cfg.ObservationsCfg == <factory><factory>, actions: ~isaaclab_tasks.manager_based.manipulation.place.config.agibot.place_toy2box_rmp_rel_env_cfg.ActionsCfg = <factory>actions:actions: ~isaaclab_tasks.manager_based.manipulation.place.config.agibot.place_toy2box_rmp_rel_env_cfg.ActionsCfg~isaaclab_tasks.manager_based.manipulation.place.config.agibot.place_toy2box_rmp_rel_env_cfg.ActionsCfg == <factory><factory>, events: object = <factory>events:events: objectobject == <factory><factory>, rerender_on_reset: bool = <factory>rerender_on_reset:rerender_on_reset: boolbool == <factory><factory>, num_rerenders_on_reset: int = <factory>num_rerenders_on_reset:num_rerenders_on_reset: intint == <factory><factory>, wait_for_textures: bool = <factory>wait_for_textures:wait_for_textures: boolbool == <factory><factory>, xr: ~isaaclab.devices.openxr.xr_cfg.XrCfg | None = <factory>xr:xr: ~isaaclab.devices.openxr.xr_cfg.XrCfg~isaaclab.devices.openxr.xr_cfg.XrCfg || NoneNone == <factory><factory>, teleop_devices: ~isaaclab.devices.device_base.DevicesCfg = <factory>teleop_devices:teleop_devices: ~isaaclab.devices.device_base.DevicesCfg~isaaclab.devices.device_base.DevicesCfg == <factory><factory>, export_io_descriptors: bool = <factory>export_io_descriptors:export_io_descriptors: boolbool == <factory><factory>, log_dir: str | None = <factory>log_dir:log_dir: strstr || NoneNone == <factory><factory>, is_finite_horizon: bool = <factory>is_finite_horizon:is_finite_horizon: boolbool == <factory><factory>, episode_length_s: float = <factory>episode_length_s:episode_length_s: floatfloat == <factory><factory>, rewards: object = <factory>rewards:rewards: objectobject == <factory><factory>, terminations: ~isaaclab_tasks.manager_based.manipulation.place.config.agibot.place_toy2box_rmp_rel_env_cfg.TerminationsCfg = <factory>terminations:terminations: ~isaaclab_tasks.manager_based.manipulation.place.config.agibot.place_toy2box_rmp_rel_env_cfg.TerminationsCfg~isaaclab_tasks.manager_based.manipulation.place.config.agibot.place_toy2box_rmp_rel_env_cfg.TerminationsCfg == <factory><factory>, curriculum: object | None = <factory>curriculum:curriculum: objectobject || NoneNone == <factory><factory>, commands: object | None = <factory>commands:commands: objectobject || NoneNone == <factory><factory>)) → None→→ NoneNoneNone
```


```python
ui_window_class_typeui_window_class_typeui_window_class_type
```

alias of ManagerBasedRLEnvWindowManagerBasedRLEnvWindow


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
scenescenescene::: ObjectTableSceneCfgObjectTableSceneCfg
```

Scene settings.


Please refer to the isaaclab.scene.InteractiveSceneCfgisaaclab.scene.InteractiveSceneCfg class for more details.


```python
recordersrecordersrecorders::: objectobject
```

Recorder settings. Defaults to recording nothing.


Please refer to the isaaclab.managers.RecorderManagerisaaclab.managers.RecorderManager class for more details.


```python
observationsobservationsobservations::: ObservationsCfgObservationsCfg
```

Observation space settings.


Please refer to the isaaclab.managers.ObservationManagerisaaclab.managers.ObservationManager class for more details.


```python
actionsactionsactions::: ActionsCfgActionsCfg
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
is_finite_horizonis_finite_horizonis_finite_horizon::: boolbool
```

Whether the learning task is treated as a finite or infinite horizon problem for the agent. Defaults to False, which means the task is treated as an infinite horizon problem.


This flag handles the subtleties of finite and infinite horizon tasks:


- **Finite horizon**: no penalty or bootstrapping value is required by the the agent for running out of time. However, the environment still needs to terminate the episode after the time limit is reached.

- **Infinite horizon**: the agent needs to bootstrap the value of the state at the end of the episode. This is done by sending a time-limit (or truncated) done signal to the agent, which triggers this bootstrapping calculation.


If True, then the environment is treated as a finite horizon problem and no time-out (or truncated) done signal is sent to the agent. If False, then the environment is treated as an infinite horizon problem and a time-out (or truncated) done signal is sent to the agent.


> **Note** The base ManagerBasedRLEnv class does not use this flag directly. It is used by the environment wrappers to determine what type of done signal to send to the corresponding learning agent.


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
terminationsterminationsterminations::: TerminationsCfgTerminationsCfg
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


### Agibot Place Toy2Box Mimic Env Cfg


```python
classclassclass isaaclab_mimic.envs.agibot_place_toy2box_mimic_env_cfg.isaaclab_mimic.envs.agibot_place_toy2box_mimic_env_cfg.isaaclab_mimic.envs.agibot_place_toy2box_mimic_env_cfg.RmpFlowAgibotPlaceToy2BoxMimicEnvCfgRmpFlowAgibotPlaceToy2BoxMimicEnvCfgRmpFlowAgibotPlaceToy2BoxMimicEnvCfg[source][source][source]
```

Bases: RmpFlowAgibotPlaceToy2BoxEnvCfg, MimicEnvCfgMimicEnvCfg


Isaac Lab Mimic environment config class for Agibot Place Toy2Box env.


Methods:


__init____init__([datagen_config, subtask_configs, ...])


Classes:


ui_window_class_typeui_window_class_type alias of ManagerBasedRLEnvWindowManagerBasedRLEnvWindow


Attributes:


viewerviewer Viewer configuration. simsim Physics simulation configuration. seedseed The seed for the random number generator. decimationdecimation Number of control action updates @ sim dt per policy dt. scenescene Scene settings. recordersrecorders Recorder settings. observationsobservations Observation space settings. actionsactions Action space settings. eventsevents Event settings. rerender_on_resetrerender_on_reset Whether a render step is performed again after at least one environment has been reset. num_rerenders_on_resetnum_rerenders_on_reset Number of render steps to perform after reset. wait_for_textureswait_for_textures True to wait for assets to be loaded completely, False otherwise. xrxr Configuration for viewing and interacting with the environment through an XR device. teleop_devicesteleop_devices Configuration for teleoperation devices. export_io_descriptorsexport_io_descriptors Whether to export the IO descriptors for the environment. log_dirlog_dir Directory for logging experiment artifacts. is_finite_horizonis_finite_horizon Whether the learning task is treated as a finite or infinite horizon problem for the agent. episode_length_sepisode_length_s Duration of an episode (in seconds). rewardsrewards Reward settings. terminationsterminations Termination settings. curriculumcurriculum Curriculum settings. commandscommands Command settings.


```python
__init____init____init__((datagen_config: ~isaaclab.envs.mimic_env_cfg.DataGenConfig = <factory>datagen_config:datagen_config: ~isaaclab.envs.mimic_env_cfg.DataGenConfig~isaaclab.envs.mimic_env_cfg.DataGenConfig == <factory><factory>, subtask_configs: dict[strsubtask_configs:subtask_configs: dict[strdict[str, list[~isaaclab.envs.mimic_env_cfg.SubTaskConfig]] = <factory>list[~isaaclab.envs.mimic_env_cfg.SubTaskConfig]]list[~isaaclab.envs.mimic_env_cfg.SubTaskConfig]] == <factory><factory>, task_constraint_configs: list[~isaaclab.envs.mimic_env_cfg.SubTaskConstraintConfig] = <factory>task_constraint_configs:task_constraint_configs: list[~isaaclab.envs.mimic_env_cfg.SubTaskConstraintConfig]list[~isaaclab.envs.mimic_env_cfg.SubTaskConstraintConfig] == <factory><factory>, mimic_recorder_config: ~isaaclab.managers.recorder_manager.RecorderManagerBaseCfg | None = <factory>mimic_recorder_config:mimic_recorder_config: ~isaaclab.managers.recorder_manager.RecorderManagerBaseCfg~isaaclab.managers.recorder_manager.RecorderManagerBaseCfg || NoneNone == <factory><factory>, viewer: ~isaaclab.envs.common.ViewerCfg = <factory>viewer:viewer: ~isaaclab.envs.common.ViewerCfg~isaaclab.envs.common.ViewerCfg == <factory><factory>, sim: ~isaaclab.sim.simulation_cfg.SimulationCfg = <factory>sim:sim: ~isaaclab.sim.simulation_cfg.SimulationCfg~isaaclab.sim.simulation_cfg.SimulationCfg == <factory><factory>, ui_window_class_type: type | None = <class 'isaaclab.envs.ui.manager_based_rl_env_window.ManagerBasedRLEnvWindow'>ui_window_class_type:ui_window_class_type: typetype || NoneNone == <class<class 'isaaclab.envs.ui.manager_based_rl_env_window.ManagerBasedRLEnvWindow'>'isaaclab.envs.ui.manager_based_rl_env_window.ManagerBasedRLEnvWindow'>, seed: int | None = <factory>seed:seed: intint || NoneNone == <factory><factory>, decimation: int = <factory>decimation:decimation: intint == <factory><factory>, scene: ~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ObjectTableSceneCfg = <factory>scene:scene: ~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ObjectTableSceneCfg~isaaclab_tasks.manager_based.manipulation.stack.stack_env_cfg.ObjectTableSceneCfg == <factory><factory>, recorders: object = <factory>recorders:recorders: objectobject == <factory><factory>, observations: ~isaaclab_tasks.manager_based.manipulation.place.config.agibot.place_toy2box_rmp_rel_env_cfg.ObservationsCfg = <factory>observations:observations: ~isaaclab_tasks.manager_based.manipulation.place.config.agibot.place_toy2box_rmp_rel_env_cfg.ObservationsCfg~isaaclab_tasks.manager_based.manipulation.place.config.agibot.place_toy2box_rmp_rel_env_cfg.ObservationsCfg == <factory><factory>, actions: ~isaaclab_tasks.manager_based.manipulation.place.config.agibot.place_toy2box_rmp_rel_env_cfg.ActionsCfg = <factory>actions:actions: ~isaaclab_tasks.manager_based.manipulation.place.config.agibot.place_toy2box_rmp_rel_env_cfg.ActionsCfg~isaaclab_tasks.manager_based.manipulation.place.config.agibot.place_toy2box_rmp_rel_env_cfg.ActionsCfg == <factory><factory>, events: object = <factory>events:events: objectobject == <factory><factory>, rerender_on_reset: bool = <factory>rerender_on_reset:rerender_on_reset: boolbool == <factory><factory>, num_rerenders_on_reset: int = <factory>num_rerenders_on_reset:num_rerenders_on_reset: intint == <factory><factory>, wait_for_textures: bool = <factory>wait_for_textures:wait_for_textures: boolbool == <factory><factory>, xr: ~isaaclab.devices.openxr.xr_cfg.XrCfg | None = <factory>xr:xr: ~isaaclab.devices.openxr.xr_cfg.XrCfg~isaaclab.devices.openxr.xr_cfg.XrCfg || NoneNone == <factory><factory>, teleop_devices: ~isaaclab.devices.device_base.DevicesCfg = <factory>teleop_devices:teleop_devices: ~isaaclab.devices.device_base.DevicesCfg~isaaclab.devices.device_base.DevicesCfg == <factory><factory>, export_io_descriptors: bool = <factory>export_io_descriptors:export_io_descriptors: boolbool == <factory><factory>, log_dir: str | None = <factory>log_dir:log_dir: strstr || NoneNone == <factory><factory>, is_finite_horizon: bool = <factory>is_finite_horizon:is_finite_horizon: boolbool == <factory><factory>, episode_length_s: float = <factory>episode_length_s:episode_length_s: floatfloat == <factory><factory>, rewards: object = <factory>rewards:rewards: objectobject == <factory><factory>, terminations: ~isaaclab_tasks.manager_based.manipulation.place.config.agibot.place_toy2box_rmp_rel_env_cfg.TerminationsCfg = <factory>terminations:terminations: ~isaaclab_tasks.manager_based.manipulation.place.config.agibot.place_toy2box_rmp_rel_env_cfg.TerminationsCfg~isaaclab_tasks.manager_based.manipulation.place.config.agibot.place_toy2box_rmp_rel_env_cfg.TerminationsCfg == <factory><factory>, curriculum: object | None = <factory>curriculum:curriculum: objectobject || NoneNone == <factory><factory>, commands: object | None = <factory>commands:commands: objectobject || NoneNone == <factory><factory>)) → None→→ NoneNoneNone
```


```python
ui_window_class_typeui_window_class_typeui_window_class_type
```

alias of ManagerBasedRLEnvWindowManagerBasedRLEnvWindow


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
scenescenescene::: ObjectTableSceneCfgObjectTableSceneCfg
```

Scene settings.


Please refer to the isaaclab.scene.InteractiveSceneCfgisaaclab.scene.InteractiveSceneCfg class for more details.


```python
recordersrecordersrecorders::: objectobject
```

Recorder settings. Defaults to recording nothing.


Please refer to the isaaclab.managers.RecorderManagerisaaclab.managers.RecorderManager class for more details.


```python
observationsobservationsobservations::: ObservationsCfgObservationsCfg
```

Observation space settings.


Please refer to the isaaclab.managers.ObservationManagerisaaclab.managers.ObservationManager class for more details.


```python
actionsactionsactions::: ActionsCfgActionsCfg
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
is_finite_horizonis_finite_horizonis_finite_horizon::: boolbool
```

Whether the learning task is treated as a finite or infinite horizon problem for the agent. Defaults to False, which means the task is treated as an infinite horizon problem.


This flag handles the subtleties of finite and infinite horizon tasks:


- **Finite horizon**: no penalty or bootstrapping value is required by the the agent for running out of time. However, the environment still needs to terminate the episode after the time limit is reached.

- **Infinite horizon**: the agent needs to bootstrap the value of the state at the end of the episode. This is done by sending a time-limit (or truncated) done signal to the agent, which triggers this bootstrapping calculation.


If True, then the environment is treated as a finite horizon problem and no time-out (or truncated) done signal is sent to the agent. If False, then the environment is treated as an infinite horizon problem and a time-out (or truncated) done signal is sent to the agent.


> **Note** The base ManagerBasedRLEnv class does not use this flag directly. It is used by the environment wrappers to determine what type of done signal to send to the corresponding learning agent.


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
terminationsterminationsterminations::: TerminationsCfgTerminationsCfg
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


