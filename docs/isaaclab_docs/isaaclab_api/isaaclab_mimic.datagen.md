# isaaclab_mimic.datagen


# isaaclab_mimic.datagen


Sub-package with core implementation logic for Isaac Lab Mimic.


Classes


| DataGeneratorDataGenerator | The main data generator class that generates new trajectories from source datasets. |

|---|---|

| DatagenInfoDatagenInfo | Defines the structure of information required from an environment for data generation processes. |

| DataGenInfoPoolDataGenInfoPool | Pool of DatagenInfo for data generation. |

| SelectionStrategy | Defines methods and functions for selection strategies to implement. |

| RandomStrategyRandomStrategy | Pick source demonstration randomly. |

| NearestNeighborObjectStrategyNearestNeighborObjectStrategy | Pick source demonstration to be the one with the closest object pose to the object in the current scene. |

| NearestNeighborRobotDistanceStrategyNearestNeighborRobotDistanceStrategy | Pick source demonstration to be the one that minimizes the distance the robot end effector will need to travel from the current pose to the first pose in the transformed segment. |

| WaypointWaypoint | Represents a single desired 6-DoF waypoint, along with corresponding gripper actuation for this point. |

| WaypointSequenceWaypointSequence | Represents a sequence of Waypoint objects. |

| WaypointTrajectoryWaypointTrajectory | A sequence of WaypointSequence objects that corresponds to a full 6-DoF trajectory. |


## Data Generator


```python
classclassclass isaaclab_mimic.datagen.isaaclab_mimic.datagen.isaaclab_mimic.datagen.DataGeneratorDataGeneratorDataGenerator[source][source][source]
```

The main data generator class that generates new trajectories from source datasets.


The data generator, inspired by the MimicGen, enables the generation of new datasets based on a few human collected source demonstrations.


The data generator works by parsing demonstrations into object-centric subtask segments, stored in DataGenInfoPoolDataGenInfoPool. It then adapts these subtask segments to new scenes by transforming each segment according to the new scene’s context, stitching them into a coherent trajectory for a robotic end-effector to execute.


Methods:


__init____init__(env[, src_demo_datagen_info_pool, ...]) randomize_subtask_boundariesrandomize_subtask_boundaries() Apply random offsets to sample subtask boundaries according to the task spec. select_source_demoselect_source_demo(eef_name, eef_pose, ...) Helper method to run source subtask segment selection. generate_eef_subtask_trajectorygenerate_eef_subtask_trajectory(env_id, ...) Build a transformed waypoint trajectory for a single subtask of an end-effector. merge_eef_subtask_trajectorymerge_eef_subtask_trajectory(env_id, ...) Merge a subtask trajectory into an executable trajectory for the robot end-effector. generategenerate(env_id, success_term[, ...]) Attempt to generate a new demonstration.


```python
__init____init____init__((envenvenv::: ManagerBasedRLMimicEnvManagerBasedRLMimicEnvManagerBasedRLMimicEnv, src_demo_datagen_info_poolsrc_demo_datagen_info_poolsrc_demo_datagen_info_pool::: DataGenInfoPool | NoneDataGenInfoPoolDataGenInfoPool ||| NoneNone === NoneNoneNone, dataset_pathdataset_pathdataset_path::: str | Nonestrstr ||| NoneNone === NoneNoneNone, demo_keysdemo_keysdemo_keys::: list[str] | Nonelistlist[[[strstr]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```


**Parameters:**
 — env – environment to use for data generation src_demo_datagen_info_pool – source demo datagen info pool dataset_path – path to hdf5 dataset to use for generation demo_keys – list of demonstration keys to use in file. If not provided, all demonstration keys will be used.


```python
randomize_subtask_boundariesrandomize_subtask_boundariesrandomize_subtask_boundaries(()) → dict[str, ndarray]→→ dict[str, ndarray]dictdict[[[strstr,,, ndarrayndarray]]][source][source][source]
```

Apply random offsets to sample subtask boundaries according to the task spec.


Recall that each demonstration is segmented into a set of subtask segments, and the end index (and start index when skillgen is enabled) of each subtask can have a random offset.


```python
select_source_demoselect_source_demoselect_source_demo((eef_nameeef_nameeef_name::: strstrstr, eef_poseeef_poseeef_pose::: ndarrayndarrayndarray, object_poseobject_poseobject_pose::: ndarrayndarrayndarray, src_demo_current_subtask_boundariessrc_demo_current_subtask_boundariessrc_demo_current_subtask_boundaries::: ndarrayndarrayndarray, subtask_object_namesubtask_object_namesubtask_object_name::: strstrstr, selection_strategy_nameselection_strategy_nameselection_strategy_name::: strstrstr, selection_strategy_kwargsselection_strategy_kwargsselection_strategy_kwargs::: dict | Nonedictdict ||| NoneNone === NoneNoneNone)) → int→→ intintint[source][source][source]
```

Helper method to run source subtask segment selection.


**Parameters:**
 — eef_name – name of end effector eef_pose – current end effector pose object_pose – current object pose for this subtask src_demo_current_subtask_boundaries – start and end indices for subtask segment in source demonstrations of shape (N, 2) subtask_object_name – name of reference object for this subtask selection_strategy_name – name of selection strategy selection_strategy_kwargs – extra kwargs for running selection strategy


**Returns:**
 — The selected source demo index


```python
generate_eef_subtask_trajectorygenerate_eef_subtask_trajectorygenerate_eef_subtask_trajectory((env_idenv_idenv_id::: intintint, eef_nameeef_nameeef_name::: strstrstr, subtask_indsubtask_indsubtask_ind::: intintint, all_randomized_subtask_boundariesall_randomized_subtask_boundariesall_randomized_subtask_boundaries::: dictdictdict, runtime_subtask_constraints_dictruntime_subtask_constraints_dictruntime_subtask_constraints_dict::: dictdictdict, selected_src_demo_indsselected_src_demo_indsselected_src_demo_inds::: dictdictdict)) → WaypointTrajectory→→ WaypointTrajectoryWaypointTrajectoryWaypointTrajectory[source][source][source]
```

Build a transformed waypoint trajectory for a single subtask of an end-effector.


This method selects a source demonstration segment for the specified subtask, slices the corresponding EEF poses/targets/gripper actions using the randomized subtask boundaries, optionally prepends the first robot EEF pose (to interpolate from the robot pose instead of the first target), applies an object/coordination based transform to the pose sequence, and returns the result as a WaypointTrajectory.


Selection and transforms:


- Source demo selection is controlled by SubTaskConfig.selection_strategy (and kwargs) and by datagen_config.generation_select_src_per_subtask / generation_select_src_per_arm.

- For coordination constraints, the method reuses/sets the selected source demo ID across concurrent subtasks, computes synchronous_steps, and stores the pose transform used to ensure consistent relative motion between tasks.

- Pose transforms are computed either from object poses (object_ref) or via a delta pose provided by a concurrent task/coordination scheme.


**Parameters:**
 — env_id – Environment index used to query current robot/object poses. eef_name – End-effector key whose subtask trajectory is being generated. subtask_ind – Index of the subtask within subtask_configs[eef_name]. all_randomized_subtask_boundaries – For each EEF, an array of per-demo randomized (start, end) indices for every subtask. runtime_subtask_constraints_dict – In/out dictionary carrying runtime fields for constraints (e.g., selected source ID, delta transform, synchronous steps). selected_src_demo_inds – Per-EEF mapping for the currently selected source demo index (may be reused across arms if configured).


**Returns:**
 — The transformed trajectory for the selected subtask segment.


**Return type:**
 — WaypointTrajectoryWaypointTrajectory


```python
merge_eef_subtask_trajectorymerge_eef_subtask_trajectorymerge_eef_subtask_trajectory((env_idenv_idenv_id::: intintint, eef_nameeef_nameeef_name::: strstrstr, subtask_indexsubtask_indexsubtask_index::: intintint, prev_executed_trajprev_executed_trajprev_executed_traj::: list[Waypoint] | Nonelistlist[[[WaypointWaypoint]]] ||| NoneNone, subtask_trajectorysubtask_trajectorysubtask_trajectory::: WaypointTrajectoryWaypointTrajectoryWaypointTrajectory)) → list[Waypoint]→→ list[Waypoint]listlist[[[WaypointWaypoint]]][source][source][source]
```

Merge a subtask trajectory into an executable trajectory for the robot end-effector.


This constructs a new WaypointTrajectory by first creating an initial interpolation segment, then merging the provided subtask_trajectory onto it. The initial segment begins either from the last executed target waypoint of the previous subtask (if configured) or from the robot’s current end-effector pose.


Behavior:


- If datagen_config.generation_interpolate_from_last_target_pose is True and this is not the first subtask, interpolation starts from the last waypoint of prev_executed_traj.

- Otherwise, interpolation starts from the current robot EEF pose (queried from the env) and uses the first waypoint’s gripper action and the subtask’s action noise.

- The merge uses num_interpolation_steps, num_fixed_steps, and optionally apply_noise_during_interpolation from the corresponding SubTaskConfig.

- The temporary initial waypoint used to enable interpolation is removed before returning.


**Parameters:**
 — env_id – Environment index to query the current robot EEF pose when needed. eef_name – Name/key of the end-effector whose trajectory is being merged. subtask_index – Index of the subtask within subtask_configs[eef_name] driving interpolation parameters. prev_executed_traj – The previously executed trajectory used to seed interpolation from its last target waypoint. Required when interpolation-from-last-target is enabled and this is not the first subtask. subtask_trajectory – Trajectory segment for the current subtask that will be merged after the initial interpolation segment.


**Returns:**
 — The full sequence of waypoints to execute (initial interpolation segment followed by the subtask segment), with the temporary initial waypoint removed.


```python
asyncasyncasync generategenerategenerate((env_idenv_idenv_id::: intintint, success_termsuccess_termsuccess_term::: TerminationTermCfgTerminationTermCfgTerminationTermCfg, env_reset_queueenv_reset_queueenv_reset_queue::: Queue | NoneQueueQueue ||| NoneNone === NoneNoneNone, env_action_queueenv_action_queueenv_action_queue::: Queue | NoneQueueQueue ||| NoneNone === NoneNoneNone, pause_subtaskpause_subtaskpause_subtask::: boolboolbool === FalseFalseFalse, export_demoexport_demoexport_demo::: boolboolbool === TrueTrueTrue, motion_plannermotion_plannermotion_planner::: Any | NoneAnyAny ||| NoneNone === NoneNoneNone)) → dict→→ dictdictdict[source][source][source]
```

Attempt to generate a new demonstration.


**Parameters:**
 — env_id – environment ID success_term – success function to check if the task is successful env_reset_queue – queue to store environment IDs for reset env_action_queue – queue to store actions for each environment pause_subtask – whether to pause the subtask generation export_demo – whether to export the demo motion_planner – motion planner to use for motion planning


**Returns:**
 — initial_state (dict): initial simulator state for the executed trajectory states (list): simulator state at each timestep observations (list): observation dictionary at each timestep datagen_infos (list): datagen_info at each timestep actions (np.array): action executed at each timestep success (bool): whether the trajectory successfully solved the task or not src_demo_inds (list): list of selected source demonstration indices for each subtask src_demo_labels (np.array): same as @src_demo_inds, but repeated to have a label for each timestep of the trajectory.


**Return type:**
 — A dictionary containing the following items


## Datagen Info


```python
classclassclass isaaclab_mimic.datagen.isaaclab_mimic.datagen.isaaclab_mimic.datagen.DatagenInfoDatagenInfoDatagenInfo[source][source][source]
```

Defines the structure of information required from an environment for data generation processes.


The DatagenInfoDatagenInfo class centralizes all essential data elements needed for data generation in one place, reducing the overhead and complexity of repeatedly querying the environment whenever this information is needed.


To allow for flexibility,not all information must be present.


Core Elements:


- **eef_pose**: Captures the current 6 dimensional poses of the robot’s end-effector.

- **object_poses**: Captures the 6 dimensional poses of relevant objects in the scene.

- **subtask_start_signals**: Captures subtask start signals. Used by skillgen to identify the precise start of a subtask from a demonstration.

- **subtask_term_signals**: Captures subtask completions signals.

- **target_eef_pose**: Captures the target 6 dimensional poses for robot’s end effector at each time step.

- **gripper_action**: Captures the gripper’s state.


Methods:


__init____init__([eef_pose, object_poses, ...]) Initialize the DatagenInfo object.


```python
__init____init____init__((eef_poseeef_poseeef_pose===NoneNoneNone, object_posesobject_posesobject_poses===NoneNoneNone, subtask_term_signalssubtask_term_signalssubtask_term_signals===NoneNoneNone, subtask_start_signalssubtask_start_signalssubtask_start_signals===NoneNoneNone, target_eef_posetarget_eef_posetarget_eef_pose===NoneNoneNone, gripper_actiongripper_actiongripper_action===NoneNoneNone))[source][source][source]
```

Initialize the DatagenInfo object.


**Parameters:**
 — eef_pose (torch.Tensortorch.Tensor or None) – robot end effector poses of shape […, 4, 4] object_poses (dictdict or None) – dictionary mapping object name to object poses of shape […, 4, 4] subtask_start_signals (dictdict or None) – dictionary mapping subtask name to a binary indicator (0 or 1) on whether subtask has started. This is required when using skillgen. Each value in the dictionary could be an int, float, or torch.Tensor of shape […, 1]. subtask_term_signals (dictdict or None) – dictionary mapping subtask name to a binary indicator (0 or 1) on whether subtask has been completed. Each value in the dictionary could be an int, float, or torch.Tensor of shape […, 1]. target_eef_pose (torch.Tensortorch.Tensor or None) – target end effector poses of shape […, 4, 4] gripper_action (torch.Tensortorch.Tensor or None) – gripper actions of shape […, D] where D is the dimension of the gripper actuation action for the robot arm


## Datagen Info Pool


```python
classclassclass isaaclab_mimic.datagen.isaaclab_mimic.datagen.isaaclab_mimic.datagen.DataGenInfoPoolDataGenInfoPoolDataGenInfoPool[source][source][source]
```

Pool of DatagenInfo for data generation.


This class is a container for storing DatagenInfo objects that are extracted from episodes. The pool supports the use of an asyncio lock to safely add new episodes to the pool while consuming the data, so it can be shared across multiple mimic data generators.


Methods:


__init____init__(env, env_cfg, device[, asyncio_lock]) add_episodeadd_episode(episode) Add a datagen info from the given episode. load_from_dataset_fileload_from_dataset_file(file_path[, ...]) Load from a dataset file.


Attributes:


datagen_infosdatagen_infos Returns the datagen infos. subtask_boundariessubtask_boundaries Returns the subtask boundaries. asyncio_lockasyncio_lock Returns the asyncio lock. num_datagen_infosnum_datagen_infos Returns the number of datagen infos.


```python
__init____init____init__((envenvenv, env_cfgenv_cfgenv_cfg, devicedevicedevice, asyncio_lockasyncio_lockasyncio_lock::: Lock | NoneLockLock ||| NoneNone === NoneNoneNone))[source][source][source]
```


**Parameters:**
 — env_cfg (dictdict) – environment configuration device (torch.devicetorch.device) – device to store the data asyncio_lock (asyncio.Lockasyncio.Lock or None) – asyncio lock to use for thread safety


```python
propertypropertyproperty datagen_infosdatagen_infosdatagen_infos
```

Returns the datagen infos.


```python
propertypropertyproperty subtask_boundariessubtask_boundariessubtask_boundaries::: dictdict[[[strstr,,, listlist[[[listlist[[[tupletuple[[[intint,,, intint]]]]]]]]]]]]
```

Returns the subtask boundaries.


```python
propertypropertyproperty asyncio_lockasyncio_lockasyncio_lock
```

Returns the asyncio lock.


```python
propertypropertyproperty num_datagen_infosnum_datagen_infosnum_datagen_infos
```

Returns the number of datagen infos.


```python
asyncasyncasync add_episodeadd_episodeadd_episode((episodeepisodeepisode::: EpisodeDataEpisodeDataEpisodeData))[source][source][source]
```

Add a datagen info from the given episode.


**Parameters:**
 — episode (EpisodeData) – episode to add


```python
load_from_dataset_fileload_from_dataset_fileload_from_dataset_file((file_pathfile_pathfile_path, select_demo_keysselect_demo_keysselect_demo_keys::: str | Nonestrstr ||| NoneNone === NoneNoneNone))[source][source][source]
```

Load from a dataset file.


**Parameters:**
 — file_path (strstr) – path to the dataset file select_demo_keys (strstr or None) – keys of the demos to load


## Random Strategy


```python
classclassclass isaaclab_mimic.datagen.isaaclab_mimic.datagen.isaaclab_mimic.datagen.RandomStrategyRandomStrategyRandomStrategy[source][source][source]
```

Pick source demonstration randomly.


Methods:


select_source_demoselect_source_demo(eef_pose, object_pose, ...) Selects source demonstration index using the current robot pose, relevant object pose for the current subtask, and relevant information from the source demonstrations for the current subtask. __init____init__()


```python
select_source_demoselect_source_demoselect_source_demo((eef_poseeef_poseeef_pose, object_poseobject_poseobject_pose, src_subtask_datagen_infossrc_subtask_datagen_infossrc_subtask_datagen_infos))[source][source][source]
```

Selects source demonstration index using the current robot pose, relevant object pose for the current subtask, and relevant information from the source demonstrations for the current subtask.


**Parameters:**
 — eef_pose (torch.Tensortorch.Tensor) – current 4x4 eef pose object_pose (torch.Tensortorch.Tensor) – current 4x4 object pose, for the object in this subtask src_subtask_datagen_infos (listlist) – DatagenInfo instance for the relevant subtask segment in the source demonstrations


**Returns:**
 — index of source demonstration - indicates which source subtask segment to use


**Return type:**
 — source_demo_ind (intint)


```python
__init____init____init__(())
```


## Nearest Neighbor Object Strategy


```python
classclassclass isaaclab_mimic.datagen.isaaclab_mimic.datagen.isaaclab_mimic.datagen.NearestNeighborObjectStrategyNearestNeighborObjectStrategyNearestNeighborObjectStrategy[source][source][source]
```

Pick source demonstration to be the one with the closest object pose to the object in the current scene.


Methods:


select_source_demoselect_source_demo(eef_pose, object_pose, ...) Selects source demonstration index using the current robot pose, relevant object pose for the current subtask, and relevant information from the source demonstrations for the current subtask. __init____init__()


```python
select_source_demoselect_source_demoselect_source_demo((eef_poseeef_poseeef_pose, object_poseobject_poseobject_pose, src_subtask_datagen_infossrc_subtask_datagen_infossrc_subtask_datagen_infos, pos_weightpos_weightpos_weight===1.01.01.0, rot_weightrot_weightrot_weight===1.01.01.0, nn_knn_knn_k===333))[source][source][source]
```

Selects source demonstration index using the current robot pose, relevant object pose for the current subtask, and relevant information from the source demonstrations for the current subtask.


**Parameters:**
 — eef_pose (torch.Tensortorch.Tensor) – current 4x4 eef pose object_pose (torch.Tensortorch.Tensor) – current 4x4 object pose, for the object in this subtask src_subtask_datagen_infos (listlist) – DatagenInfo instance for the relevant subtask segment in the source demonstrations pos_weight (floatfloat) – weight on position for minimizing pose distance rot_weight (floatfloat) – weight on rotation for minimizing pose distance nn_k (intint) – pick source demo index uniformly at randomly from the top @nn_k nearest neighbors


**Returns:**
 — index of source demonstration - indicates which source subtask segment to use


**Return type:**
 — source_demo_ind (intint)


```python
__init____init____init__(())
```


## Nearest Neighbor Robot Distance Strategy


```python
classclassclass isaaclab_mimic.datagen.isaaclab_mimic.datagen.isaaclab_mimic.datagen.NearestNeighborRobotDistanceStrategyNearestNeighborRobotDistanceStrategyNearestNeighborRobotDistanceStrategy[source][source][source]
```

Pick source demonstration to be the one that minimizes the distance the robot end effector will need to travel from the current pose to the first pose in the transformed segment.


Methods:


select_source_demoselect_source_demo(eef_pose, object_pose, ...) Selects source demonstration index using the current robot pose, relevant object pose for the current subtask, and relevant information from the source demonstrations for the current subtask. __init____init__()


```python
select_source_demoselect_source_demoselect_source_demo((eef_poseeef_poseeef_pose, object_poseobject_poseobject_pose, src_subtask_datagen_infossrc_subtask_datagen_infossrc_subtask_datagen_infos, pos_weightpos_weightpos_weight===1.01.01.0, rot_weightrot_weightrot_weight===1.01.01.0, nn_knn_knn_k===333))[source][source][source]
```

Selects source demonstration index using the current robot pose, relevant object pose for the current subtask, and relevant information from the source demonstrations for the current subtask.


**Parameters:**
 — eef_pose (torch.Tensortorch.Tensor) – current 4x4 eef pose object_pose (torch.Tensortorch.Tensor) – current 4x4 object pose, for the object in this subtask src_subtask_datagen_infos (listlist) – DatagenInfo instance for the relevant subtask segment in the source demonstrations pos_weight (floatfloat) – weight on position for minimizing pose distance rot_weight (floatfloat) – weight on rotation for minimizing pose distance nn_k (intint) – pick source demo index uniformly at randomly from the top @nn_k nearest neighbors


**Returns:**
 — index of source demonstration - indicates which source subtask segment to use


**Return type:**
 — source_demo_ind (intint)


```python
__init____init____init__(())
```


## Waypoint


```python
classclassclass isaaclab_mimic.datagen.isaaclab_mimic.datagen.isaaclab_mimic.datagen.WaypointWaypointWaypoint[source][source][source]
```

Represents a single desired 6-DoF waypoint, along with corresponding gripper actuation for this point.


Methods:


__init____init__(pose, gripper_action[, noise])


```python
__init____init____init__((poseposepose, gripper_actiongripper_actiongripper_action, noisenoisenoise===NoneNoneNone))[source][source][source]
```


**Parameters:**
 — pose (torch.Tensortorch.Tensor) – 4x4 pose target for robot controller gripper_action (torch.Tensortorch.Tensor) – gripper action for robot controller noise (floatfloat or None) – action noise amplitude to apply during execution at this timestep (for arm actions, not gripper actions)


## Waypoint Sequence


```python
classclassclass isaaclab_mimic.datagen.isaaclab_mimic.datagen.isaaclab_mimic.datagen.WaypointSequenceWaypointSequenceWaypointSequence[source][source][source]
```

Represents a sequence of Waypoint objects.


Methods:


__init____init__([sequence]) from_posesfrom_poses(poses, gripper_actions, action_noise) Instantiate a WaypointSequence object given a sequence of poses, gripper actions, and action noise. splitsplit(ind) Splits this sequence into 2 pieces, the part up to time index @ind, and the rest.


Attributes:


last_waypointlast_waypoint Return last waypoint in sequence.


```python
__init____init____init__((sequencesequencesequence===NoneNoneNone))[source][source][source]
```


**Parameters:**
 — sequence (listlist or None) – if provided, should be a list of Waypoint objects


```python
classmethodclassmethodclassmethod from_posesfrom_posesfrom_poses((posesposesposes, gripper_actionsgripper_actionsgripper_actions, action_noiseaction_noiseaction_noise))[source][source][source]
```

Instantiate a WaypointSequence object given a sequence of poses, gripper actions, and action noise.


**Parameters:**
 — poses (torch.Tensortorch.Tensor) – sequence of pose matrices of shape (T, 4, 4) gripper_actions (torch.Tensortorch.Tensor) – sequence of gripper actions that should be applied at each timestep of shape (T, D). action_noise (floatfloat or torch.Tensortorch.Tensor) – sequence of action noise magnitudes that should be applied at each timestep. If a single float is provided, the noise magnitude will be constant over the trajectory.


```python
propertypropertyproperty last_waypointlast_waypointlast_waypoint
```

Return last waypoint in sequence.


**Returns:**
 — waypoint (Waypoint instance)


```python
splitsplitsplit((indindind))[source][source][source]
```

Splits this sequence into 2 pieces, the part up to time index @ind, and the rest. Returns 2 WaypointSequence objects.


## Waypoint Trajectory


```python
classclassclass isaaclab_mimic.datagen.isaaclab_mimic.datagen.isaaclab_mimic.datagen.WaypointTrajectoryWaypointTrajectoryWaypointTrajectory[source][source][source]
```

A sequence of WaypointSequence objects that corresponds to a full 6-DoF trajectory.


Methods:


__init____init__() add_waypoint_sequenceadd_waypoint_sequence(sequence) Directly append sequence to list (no interpolation). add_waypoint_sequence_for_target_poseadd_waypoint_sequence_for_target_pose(pose, ...) Adds a new waypoint sequence corresponding to a desired target pose. pop_firstpop_first() Removes first waypoint in first waypoint sequence and returns it. mergemerge(other[, num_steps_interp, ...]) Merge this trajectory with another (@other). get_full_sequenceget_full_sequence() Returns the full sequence of waypoints in the trajectory.


Attributes:


last_waypointlast_waypoint Return last waypoint in sequence.


```python
__init____init____init__(())[source][source][source]
```


```python
propertypropertyproperty last_waypointlast_waypointlast_waypoint
```

Return last waypoint in sequence.


**Returns:**
 — waypoint (Waypoint instance)


```python
add_waypoint_sequenceadd_waypoint_sequenceadd_waypoint_sequence((sequencesequencesequence))[source][source][source]
```

Directly append sequence to list (no interpolation).


**Parameters:**
 — sequence (WaypointSequence instance) – sequence to add


```python
add_waypoint_sequence_for_target_poseadd_waypoint_sequence_for_target_poseadd_waypoint_sequence_for_target_pose((poseposepose, gripper_actiongripper_actiongripper_action, num_stepsnum_stepsnum_steps, skip_interpolationskip_interpolationskip_interpolation===FalseFalseFalse, action_noiseaction_noiseaction_noise===0.00.00.0))[source][source][source]
```

Adds a new waypoint sequence corresponding to a desired target pose. A new WaypointSequence will be constructed consisting of @num_steps intermediate Waypoint objects. These can either be constructed with linear interpolation from the last waypoint (default) or be a constant set of target poses (set @skip_interpolation to True).


**Parameters:**
 — pose (torch.Tensortorch.Tensor) – 4x4 target pose gripper_action (torch.Tensortorch.Tensor) – value for gripper action num_steps (intint) – number of action steps when trying to reach this waypoint. Will add intermediate linearly interpolated points between the last pose on this trajectory and the target pose, so that the total number of steps is @num_steps. skip_interpolation (boolbool) – if True, keep the target pose fixed and repeat it @num_steps times instead of using linearly interpolated targets. action_noise (floatfloat) – scale of random gaussian noise to add during action execution (e.g. when @execute is called)


```python
pop_firstpop_firstpop_first(())[source][source][source]
```

Removes first waypoint in first waypoint sequence and returns it. If the first waypoint sequence is now empty, it is also removed.


**Returns:**
 — waypoint (Waypoint instance)


```python
mergemergemerge((otherotherother, num_steps_interpnum_steps_interpnum_steps_interp===NoneNoneNone, num_steps_fixednum_steps_fixednum_steps_fixed===NoneNoneNone, action_noiseaction_noiseaction_noise===0.00.00.0))[source][source][source]
```

Merge this trajectory with another (@other).


**Parameters:**
 — other (WaypointTrajectory object) – the other trajectory to merge into this one num_steps_interp (intint or None) – if not None, add a waypoint sequence that interpolates between the end of the current trajectory and the start of @other num_steps_fixed (intint or None) – if not None, add a waypoint sequence that has constant target poses corresponding to the first target pose in @other action_noise (floatfloat) – noise to use during the interpolation segment


```python
get_full_sequenceget_full_sequenceget_full_sequence(())[source][source][source]
```

Returns the full sequence of waypoints in the trajectory.


**Returns:**
 — sequence (WaypointSequence instance)


