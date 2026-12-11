# isaaclab.managers


# isaaclab.managers


Sub-module for environment managers.


The managers are used to handle various aspects of the environment such as randomization events, curriculum,
and observations. Each manager implements a specific functionality for the environment. The managers are
designed to be modular and can be easily extended to support new functionality.


Classes


| SceneEntityCfgSceneEntityCfg | Configuration for a scene entity that is used by the manager's term. |

|---|---|

| ManagerBaseManagerBase | Base class for all managers. |

| ManagerTermBaseManagerTermBase | Base class for manager terms. |

| ManagerTermBaseCfgManagerTermBaseCfg | Configuration for a manager term. |

| ObservationManagerObservationManager | Manager for computing observation signals for a given world. |

| ObservationGroupCfgObservationGroupCfg | Configuration for an observation group. |

| ObservationTermCfgObservationTermCfg | Configuration for an observation term. |

| ActionManagerActionManager | Manager for processing and applying actions for a given world. |

| ActionTermActionTerm | Base class for action terms. |

| ActionTermCfgActionTermCfg | Configuration for an action term. |

| EventManagerEventManager | Manager for orchestrating operations based on different simulation events. |

| EventTermCfgEventTermCfg | Configuration for a event term. |

| CommandManagerCommandManager | Manager for generating commands. |

| CommandTermCommandTerm | The base class for implementing a command term. |

| CommandTermCfgCommandTermCfg | Configuration for a command generator term. |

| RewardManagerRewardManager | Manager for computing reward signals for a given world. |

| RewardTermCfgRewardTermCfg | Configuration for a reward term. |

| TerminationManagerTerminationManager | Manager for computing done signals for a given world. |

| TerminationTermCfgTerminationTermCfg | Configuration for a termination term. |

| CurriculumManagerCurriculumManager | Manager to implement and execute specific curricula. |

| CurriculumTermCfgCurriculumTermCfg | Configuration for a curriculum term. |

| RecorderManagerRecorderManager | Manager for recording data from recorder terms. |

| RecorderTermCfgRecorderTermCfg | Configuration for an recorder term. |


## Scene Entity


```python
classclassclass isaaclab.managers.isaaclab.managers.isaaclab.managers.SceneEntityCfgSceneEntityCfgSceneEntityCfg[source][source][source]
```

Configuration for a scene entity that is used by the manager’s term.


This class is used to specify the name of the scene entity that is queried from the InteractiveScene and passed to the manager’s term function.


Attributes:


namename The name of the scene entity. joint_namesjoint_names The names of the joints from the scene entity. joint_idsjoint_ids The indices of the joints from the asset required by the term. fixed_tendon_namesfixed_tendon_names The names of the fixed tendons from the scene entity. fixed_tendon_idsfixed_tendon_ids The indices of the fixed tendons from the asset required by the term. body_namesbody_names The names of the bodies from the asset required by the term. body_idsbody_ids The indices of the bodies from the asset required by the term. object_collection_namesobject_collection_names The names of the objects in the rigid object collection required by the term. object_collection_idsobject_collection_ids The indices of the objects from the rigid object collection required by the term. preserve_orderpreserve_order Whether to preserve indices ordering to match with that in the specified joint, body, or object collection names.


Methods:


resolveresolve(scene) Resolves the scene entity and converts the joint and body names to indices.


```python
namenamename::: strstr
```

The name of the scene entity.


This is the name defined in the scene configuration file. See the InteractiveSceneCfg class for more details.


```python
joint_namesjoint_namesjoint_names::: strstr ||| listlist[[[strstr]]] ||| NoneNone
```

The names of the joints from the scene entity. Defaults to None.


The names can be either joint names or a regular expression matching the joint names.


These are converted to joint indices on initialization of the manager and passed to the term function as a list of joint indices under joint_idsjoint_ids.


```python
joint_idsjoint_idsjoint_ids::: listlist[[[intint]]] ||| sliceslice
```

The indices of the joints from the asset required by the term. Defaults to slice(None), which means all the joints in the asset (if present).


If joint_namesjoint_names is specified, this is filled in automatically on initialization of the manager.


```python
fixed_tendon_namesfixed_tendon_namesfixed_tendon_names::: strstr ||| listlist[[[strstr]]] ||| NoneNone
```

The names of the fixed tendons from the scene entity. Defaults to None.


The names can be either joint names or a regular expression matching the joint names.


These are converted to fixed tendon indices on initialization of the manager and passed to the term function as a list of fixed tendon indices under fixed_tendon_idsfixed_tendon_ids.


```python
fixed_tendon_idsfixed_tendon_idsfixed_tendon_ids::: listlist[[[intint]]] ||| sliceslice
```

The indices of the fixed tendons from the asset required by the term. Defaults to slice(None), which means all the fixed tendons in the asset (if present).


If fixed_tendon_namesfixed_tendon_names is specified, this is filled in automatically on initialization of the manager.


```python
body_namesbody_namesbody_names::: strstr ||| listlist[[[strstr]]] ||| NoneNone
```

The names of the bodies from the asset required by the term. Defaults to None.


The names can be either body names or a regular expression matching the body names.


These are converted to body indices on initialization of the manager and passed to the term function as a list of body indices under body_idsbody_ids.


```python
body_idsbody_idsbody_ids::: listlist[[[intint]]] ||| sliceslice
```

The indices of the bodies from the asset required by the term. Defaults to slice(None), which means all the bodies in the asset.


If body_namesbody_names is specified, this is filled in automatically on initialization of the manager.


```python
object_collection_namesobject_collection_namesobject_collection_names::: strstr ||| listlist[[[strstr]]] ||| NoneNone
```

The names of the objects in the rigid object collection required by the term. Defaults to None.


The names can be either names or a regular expression matching the object names in the collection.


These are converted to object indices on initialization of the manager and passed to the term function as a list of object indices under object_collection_idsobject_collection_ids.


```python
object_collection_idsobject_collection_idsobject_collection_ids::: listlist[[[intint]]] ||| sliceslice
```

The indices of the objects from the rigid object collection required by the term. Defaults to slice(None), which means all the objects in the collection.


If object_collection_namesobject_collection_names is specified, this is filled in automatically on initialization of the manager.


```python
preserve_orderpreserve_orderpreserve_order::: boolbool
```

Whether to preserve indices ordering to match with that in the specified joint, body, or object collection names. Defaults to False.


If False, the ordering of the indices are sorted in ascending order (i.e. the ordering in the entity’s joints, bodies, or object in the object collection). Otherwise, the indices are preserved in the order of the specified joint, body, or object collection names.


For more details, see the isaaclab.utils.string.resolve_matching_names()isaaclab.utils.string.resolve_matching_names() function.


> **Note** This attribute is only used when joint_namesjoint_names, body_namesbody_names, or object_collection_namesobject_collection_names are specified.


```python
resolveresolveresolve((scenescenescene::: InteractiveSceneInteractiveSceneInteractiveScene))[source][source][source]
```

Resolves the scene entity and converts the joint and body names to indices.


This function examines the scene entity from the InteractiveScene and resolves the indices and names of the joints and bodies. It is an expensive operation as it resolves regular expressions and should be called only once.


**Parameters:**
 — scene – The interactive scene instance.


**Raises:**
 — ValueErrorValueError – If the scene entity is not found. ValueErrorValueError – If both joint_names and joint_ids are specified and are not consistent. ValueErrorValueError – If both fixed_tendon_names and fixed_tendon_ids are specified and are not consistent. ValueErrorValueError – If both body_names and body_ids are specified and are not consistent. ValueErrorValueError – If both object_collection_names and object_collection_ids are specified and are not consistent.


## Manager Base


```python
classclassclass isaaclab.managers.isaaclab.managers.isaaclab.managers.ManagerBaseManagerBaseManagerBase[source][source][source]
```

Base class for all managers.


Methods:


__init____init__(cfg, env) Initialize the manager. resetreset([env_ids]) Resets the manager and returns logging information for the current time-step. find_termsfind_terms(name_keys) Find terms in the manager based on the names. get_active_iterable_termsget_active_iterable_terms(env_idx) Returns the active terms as iterable sequence of tuples.


Attributes:


num_envsnum_envs Number of environments. devicedevice Device on which to perform computations. active_termsactive_terms Name of active terms.


```python
__init____init____init__((cfgcfgcfg::: objectobjectobject, envenvenv::: ManagerBasedEnvManagerBasedEnvManagerBasedEnv))[source][source][source]
```

Initialize the manager.


This function is responsible for parsing the configuration object and creating the terms.


If the simulation is not playing, the scene entities are not resolved immediately. Instead, the resolution is deferred until the simulation starts. This is done to ensure that the scene entities are resolved even if the manager is created after the simulation has already started.


**Parameters:**
 — cfg – The configuration object. If None, the manager is initialized without any terms. env – The environment instance.


```python
propertypropertyproperty num_envsnum_envsnum_envs::: intint
```

Number of environments.


```python
propertypropertyproperty devicedevicedevice::: strstr
```

Device on which to perform computations.


```python
abstractabstractabstract propertypropertyproperty active_termsactive_termsactive_terms::: listlist[[[strstr]]] ||| dictdict[[[strstr,,, listlist[[[strstr]]]]]]
```

Name of active terms.


```python
resetresetreset((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone)) → dict[str, float]→→ dict[str, float]dictdict[[[strstr,,, floatfloat]]][source][source][source]
```

Resets the manager and returns logging information for the current time-step.


**Parameters:**
 — env_ids – The environment ids for which to log data. Defaults None, which logs data for all environments.


**Returns:**
 — Dictionary containing the logging information.


```python
find_termsfind_termsfind_terms((name_keysname_keysname_keys::: str | Sequence[str]strstr ||| SequenceSequence[[[strstr]]])) → list[str]→→ list[str]listlist[[[strstr]]][source][source][source]
```

Find terms in the manager based on the names.


This function searches the manager for terms based on the names. The names can be specified as regular expressions or a list of regular expressions. The search is performed on the active terms in the manager.


Please check the resolve_matching_names() function for more information on the name matching.


**Parameters:**
 — name_keys – A regular expression or a list of regular expressions to match the term names.


**Returns:**
 — A list of term names that match the input keys.


```python
get_active_iterable_termsget_active_iterable_termsget_active_iterable_terms((env_idxenv_idxenv_idx::: intintint)) → Sequence[tuple[str, Sequence[float]]]→→ Sequence[tuple[str, Sequence[float]]]SequenceSequence[[[tupletuple[[[strstr,,, SequenceSequence[[[floatfloat]]]]]]]]][source][source][source]
```

Returns the active terms as iterable sequence of tuples.


The first element of the tuple is the name of the term and the second element is the raw value(s) of the term.


**Returns:**
 — The active terms.


```python
classclassclass isaaclab.managers.isaaclab.managers.isaaclab.managers.ManagerTermBaseManagerTermBaseManagerTermBase[source][source][source]
```

Base class for manager terms.


Manager term implementations can be functions or classes. If the term is a class, it should inherit from this base class and implement the required methods.


Each manager is implemented as a class that inherits from the ManagerBaseManagerBase class. Each manager class should also have a corresponding configuration class that defines the configuration terms for the manager. Each term should the ManagerTermBaseCfgManagerTermBaseCfg class or its subclass.


Example pseudo-code for creating a manager:


from isaaclab.utils import configclass from isaaclab.utils.mdp import ManagerBase, ManagerTermBaseCfg @configclass class MyManagerCfg: my_term_1: ManagerTermBaseCfg = ManagerTermBaseCfg(...) my_term_2: ManagerTermBaseCfg = ManagerTermBaseCfg(...) my_term_3: ManagerTermBaseCfg = ManagerTermBaseCfg(...) # define manager instance my_manager = ManagerBase(cfg=ManagerCfg(), env=env)


Methods:


__init____init__(cfg, env) Initialize the manager term. resetreset([env_ids]) Resets the manager term. serializeserialize() General serialization call.


Attributes:


num_envsnum_envs Number of environments. devicedevice Device on which to perform computations.


```python
__init____init____init__((cfgcfgcfg::: ManagerTermBaseCfgManagerTermBaseCfgManagerTermBaseCfg, envenvenv::: ManagerBasedEnvManagerBasedEnvManagerBasedEnv))[source][source][source]
```

Initialize the manager term.


**Parameters:**
 — cfg – The configuration object. env – The environment instance.


```python
propertypropertyproperty num_envsnum_envsnum_envs::: intint
```

Number of environments.


```python
propertypropertyproperty devicedevicedevice::: strstr
```

Device on which to perform computations.


```python
resetresetreset((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone)) → None→→ NoneNoneNone[source][source][source]
```

Resets the manager term.


**Parameters:**
 — env_ids – The environment ids. Defaults to None, in which case all environments are considered.


```python
serializeserializeserialize(()) → dict→→ dictdictdict[source][source][source]
```

General serialization call. Includes the configuration dict.


```python
classclassclass isaaclab.managers.isaaclab.managers.isaaclab.managers.ManagerTermBaseCfgManagerTermBaseCfgManagerTermBaseCfg[source][source][source]
```

Configuration for a manager term.


Attributes:


funcfunc The function or class to be called for the term. paramsparams The parameters to be passed to the function as keyword arguments.


```python
funcfuncfunc::: CallableCallable ||| ManagerTermBaseManagerTermBase
```

The function or class to be called for the term.


The function must take the environment object as the first argument. The remaining arguments are specified in the paramsparams attribute.


It also supports callable classescallable classes, i.e. classes that implement the __call__() method. In this case, the class should inherit from the ManagerTermBaseManagerTermBase class and implement the required methods.


```python
paramsparamsparams::: dictdict[[[strstr,,, AnyAny ||| SceneEntityCfgSceneEntityCfg]]]
```

The parameters to be passed to the function as keyword arguments. Defaults to an empty dict.


> **Note** If the value is a SceneEntityCfgSceneEntityCfg object, the manager will query the scene entity from the InteractiveScene and process the entity’s joints and bodies as specified in the SceneEntityCfgSceneEntityCfg object.


## Observation Manager


```python
classclassclass isaaclab.managers.isaaclab.managers.isaaclab.managers.ObservationManagerObservationManagerObservationManager[source][source][source]
```

Bases: ManagerBaseManagerBase


Manager for computing observation signals for a given world.


Observations are organized into groups based on their intended usage. This allows having different observation groups for different types of learning such as asymmetric actor-critic and student-teacher training. Each group contains observation terms which contain information about the observation function to call, the noise corruption model to use, and the sensor to retrieve data from.


Each observation group should inherit from the ObservationGroupCfgObservationGroupCfg class. Within each group, each observation term should instantiate the ObservationTermCfgObservationTermCfg class. Based on the configuration, the observations in a group can be concatenated into a single tensor or returned as a dictionary with keys corresponding to the term’s name.


If the observations in a group are concatenated, the shape of the concatenated tensor is computed based on the shapes of the individual observation terms. This information is stored in the group_obs_dimgroup_obs_dim dictionary with keys as the group names and values as the shape of the observation tensor. When the terms in a group are not concatenated, the attribute stores a list of shapes for each term in the group.


> **Note** When the observation terms in a group do not have the same shape, the observation terms cannot be concatenated. In this case, please set the ObservationGroupCfg.concatenate_termsObservationGroupCfg.concatenate_terms attribute in the group configuration to False.


Observations can also have history. This means a running history is updated per sim step. History can be controlled per ObservationTermCfgObservationTermCfg (See the ObservationTermCfg.history_lengthObservationTermCfg.history_length and ObservationTermCfg.flatten_history_dimObservationTermCfg.flatten_history_dim). History can also be controlled via ObservationGroupCfgObservationGroupCfg where group configuration overwrites per term configuration if set. History follows an oldest to newest ordering.


The observation manager can be used to compute observations for all the groups or for a specific group. The observations are computed by calling the registered functions for each term in the group. The functions are called in the order of the terms in the group. The functions are expected to return a tensor with shape (num_envs, …).


If a noise model or custom modifier is registered for a term, the function is called to corrupt the observation. The corruption function is expected to return a tensor with the same shape as the observation. The observations are clipped and scaled as per the configuration settings.


Methods:


__init____init__(cfg, env) Initialize observation manager. get_active_iterable_termsget_active_iterable_terms(env_idx) Returns the active terms as iterable sequence of tuples. resetreset([env_ids]) Resets the manager and returns logging information for the current time-step. computecompute([update_history]) Compute the observations per group for all groups. compute_groupcompute_group(group_name[, update_history]) Computes the observations for a given group. serializeserialize() Serialize the observation term configurations for all active groups. find_termsfind_terms(name_keys) Find terms in the manager based on the names.


Attributes:


active_termsactive_terms Name of active observation terms in each group. group_obs_dimgroup_obs_dim Shape of computed observations in each group. group_obs_term_dimgroup_obs_term_dim Shape of individual observation terms in each group. group_obs_concatenategroup_obs_concatenate Whether the observation terms are concatenated in each group or not. get_IO_descriptorsget_IO_descriptors Get the IO descriptors for the observation manager. devicedevice Device on which to perform computations. num_envsnum_envs Number of environments.


```python
__init____init____init__((cfgcfgcfg::: objectobjectobject, envenvenv::: ManagerBasedEnvManagerBasedEnvManagerBasedEnv))[source][source][source]
```

Initialize observation manager.


**Parameters:**
 — cfg – The configuration object or dictionary (dict[str, ObservationGroupCfg]). env – The environment instance.


**Raises:**
 — ValueErrorValueError – If the configuration is None. RuntimeErrorRuntimeError – If the shapes of the observation terms in a group are not compatible for concatenation and the concatenate_termsconcatenate_terms attribute is set to True.


```python
get_active_iterable_termsget_active_iterable_termsget_active_iterable_terms((env_idxenv_idxenv_idx::: intintint)) → Sequence[tuple[str, Sequence[float]]]→→ Sequence[tuple[str, Sequence[float]]]SequenceSequence[[[tupletuple[[[strstr,,, SequenceSequence[[[floatfloat]]]]]]]]][source][source][source]
```

Returns the active terms as iterable sequence of tuples.


The first element of the tuple is the name of the term and the second element is the raw value(s) of the term.


**Parameters:**
 — env_idx – The specific environment to pull the active terms from.


**Returns:**
 — The active terms.


```python
propertypropertyproperty active_termsactive_termsactive_terms::: dictdict[[[strstr,,, listlist[[[strstr]]]]]]
```

Name of active observation terms in each group.


The keys are the group names and the values are the list of observation term names in the group.


```python
propertypropertyproperty group_obs_dimgroup_obs_dimgroup_obs_dim::: dictdict[[[strstr,,, tupletuple[[[intint,,, .........]]] ||| listlist[[[tupletuple[[[intint,,, .........]]]]]]]]]
```

Shape of computed observations in each group.


The key is the group name and the value is the shape of the observation tensor. If the terms in the group are concatenated, the value is a single tuple representing the shape of the concatenated observation tensor. Otherwise, the value is a list of tuples, where each tuple represents the shape of the observation tensor for a term in the group.


```python
propertypropertyproperty group_obs_term_dimgroup_obs_term_dimgroup_obs_term_dim::: dictdict[[[strstr,,, listlist[[[tupletuple[[[intint,,, .........]]]]]]]]]
```

Shape of individual observation terms in each group.


The key is the group name and the value is a list of tuples representing the shape of the observation terms in the group. The order of the tuples corresponds to the order of the terms in the group. This matches the order of the terms in the active_termsactive_terms.


```python
propertypropertyproperty group_obs_concatenategroup_obs_concatenategroup_obs_concatenate::: dictdict[[[strstr,,, boolbool]]]
```

Whether the observation terms are concatenated in each group or not.


The key is the group name and the value is a boolean specifying whether the observation terms in the group are concatenated into a single tensor. If True, the observations are concatenated along the last dimension.


The values are set based on the concatenate_termsconcatenate_terms attribute in the group configuration.


```python
propertypropertyproperty get_IO_descriptorsget_IO_descriptorsget_IO_descriptors
```

Get the IO descriptors for the observation manager.


**Returns:**
 — A dictionary with keys as the group names and values as the IO descriptors.


```python
resetresetreset((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone)) → dict[str, float]→→ dict[str, float]dictdict[[[strstr,,, floatfloat]]][source][source][source]
```

Resets the manager and returns logging information for the current time-step.


**Parameters:**
 — env_ids – The environment ids for which to log data. Defaults None, which logs data for all environments.


**Returns:**
 — Dictionary containing the logging information.


```python
computecomputecompute((update_historyupdate_historyupdate_history::: boolboolbool === FalseFalseFalse)) → dict[str, torch.Tensor | dict[str, torch.Tensor]]→→ dict[str, torch.Tensor | dict[str, torch.Tensor]]dictdict[[[strstr,,, torch.Tensortorch.Tensor ||| dictdict[[[strstr,,, torch.Tensortorch.Tensor]]]]]][source][source][source]
```

Compute the observations per group for all groups.


The method computes the observations for all the groups handled by the observation manager. Please check the compute_group()compute_group() on the processing of observations per group.


**Parameters:**
 — update_history – The boolean indicator without return obs should be appended to observation history. Default to False, in which case calling compute_group does not modify history. This input is no-ops if the group’s history_length == 0.


**Returns:**
 — A dictionary with keys as the group names and values as the computed observations. The observations are either concatenated into a single tensor or returned as a dictionary with keys corresponding to the term’s name.


```python
compute_groupcompute_groupcompute_group((group_namegroup_namegroup_name::: strstrstr, update_historyupdate_historyupdate_history::: boolboolbool === FalseFalseFalse)) → torch.Tensor | dict[str, torch.Tensor]→→ torch.Tensor | dict[str, torch.Tensor]torch.Tensortorch.Tensor ||| dictdict[[[strstr,,, torch.Tensortorch.Tensor]]][source][source][source]
```

Computes the observations for a given group.


The observations for a given group are computed by calling the registered functions for each term in the group. The functions are called in the order of the terms in the group. The functions are expected to return a tensor with shape (num_envs, …).


The following steps are performed for each observation term:


1. Compute observation term by calling the function

2. Apply custom modifiers in the order specified in [ObservationTermCfg.modifiers](#isaaclab.managers.ObservationTermCfg.modifiers)

3. Apply corruption/noise model based on [ObservationTermCfg.noise](#isaaclab.managers.ObservationTermCfg.noise)

4. Apply clipping based on [ObservationTermCfg.clip](#isaaclab.managers.ObservationTermCfg.clip)

5. Apply scaling based on [ObservationTermCfg.scale](#isaaclab.managers.ObservationTermCfg.scale)


We apply noise to the computed term first to maintain the integrity of how noise affects the data as it truly exists in the real world. If the noise is applied after clipping or scaling, the noise could be artificially constrained or amplified, which might misrepresent how noise naturally occurs in the data.


**Parameters:**
 — group_name – The name of the group for which to compute the observations. Defaults to None, in which case observations for all the groups are computed and returned. update_history – The boolean indicator without return obs should be appended to observation group’s history. Default to False, in which case calling compute_group does not modify history. This input is no-ops if the group’s history_length == 0.


**Returns:**
 — Depending on the group’s configuration, the tensors for individual observation terms are concatenated along the last dimension into a single tensor. Otherwise, they are returned as a dictionary with keys corresponding to the term’s name.


**Raises:**
 — ValueErrorValueError – If input group_name is not a valid group handled by the manager.


```python
serializeserializeserialize(()) → dict→→ dictdictdict[source][source][source]
```

Serialize the observation term configurations for all active groups.


**Returns:**
 — A dictionary where each group name maps to its serialized observation term configurations.


```python
propertypropertyproperty devicedevicedevice::: strstr
```

Device on which to perform computations.


```python
find_termsfind_termsfind_terms((name_keysname_keysname_keys::: str | Sequence[str]strstr ||| SequenceSequence[[[strstr]]])) → list[str]→→ list[str]listlist[[[strstr]]]
```

Find terms in the manager based on the names.


This function searches the manager for terms based on the names. The names can be specified as regular expressions or a list of regular expressions. The search is performed on the active terms in the manager.


Please check the resolve_matching_names() function for more information on the name matching.


**Parameters:**
 — name_keys – A regular expression or a list of regular expressions to match the term names.


**Returns:**
 — A list of term names that match the input keys.


```python
propertypropertyproperty num_envsnum_envsnum_envs::: intint
```

Number of environments.


```python
classclassclass isaaclab.managers.isaaclab.managers.isaaclab.managers.ObservationGroupCfgObservationGroupCfgObservationGroupCfg[source][source][source]
```

Configuration for an observation group.


Attributes:


concatenate_termsconcatenate_terms Whether to concatenate the observation terms in the group. concatenate_dimconcatenate_dim Dimension along to concatenate the different observation terms. enable_corruptionenable_corruption Whether to enable corruption for the observation group. history_lengthhistory_length Number of past observation to store in the observation buffers for all observation terms in group. flatten_history_dimflatten_history_dim Flag to flatten history-based observation terms to a 2-D (num_env, D) tensor for all observation terms in group.


```python
concatenate_termsconcatenate_termsconcatenate_terms::: boolbool
```

Whether to concatenate the observation terms in the group. Defaults to True.


If true, the observation terms in the group are concatenated along the dimension specified through concatenate_dimconcatenate_dim. Otherwise, they are kept separate and returned as a dictionary.


If the observation group contains terms of different dimensions, it must be set to False.


```python
concatenate_dimconcatenate_dimconcatenate_dim::: intint
```

Dimension along to concatenate the different observation terms. Defaults to -1, which means the last dimension of the observation terms.


If concatenate_termsconcatenate_terms is True, this parameter specifies the dimension along which the observation terms are concatenated. The indicated dimension depends on the shape of the observations. For instance, for a 2-D RGB image of shape (H, W, C), the dimension 0 means concatenating along the height, 1 along the width, and 2 along the channels. The offset due to the batched environment is handled automatically.


```python
enable_corruptionenable_corruptionenable_corruption::: boolbool
```

Whether to enable corruption for the observation group. Defaults to False.


If true, the observation terms in the group are corrupted by adding noise (if specified). Otherwise, no corruption is applied.


```python
history_lengthhistory_lengthhistory_length::: intint ||| NoneNone
```

Number of past observation to store in the observation buffers for all observation terms in group.


This parameter will override ObservationTermCfg.history_lengthObservationTermCfg.history_length if set. Defaults to None. If None, each terms history will be controlled on a per term basis. See ObservationTermCfgObservationTermCfg for details on ObservationTermCfg.history_lengthObservationTermCfg.history_length implementation.


```python
flatten_history_dimflatten_history_dimflatten_history_dim::: boolbool
```

Flag to flatten history-based observation terms to a 2-D (num_env, D) tensor for all observation terms in group. Defaults to True.


This parameter will override all ObservationTermCfg.flatten_history_dimObservationTermCfg.flatten_history_dim in the group if ObservationGroupCfg.history_length is set.


```python
classclassclass isaaclab.managers.isaaclab.managers.isaaclab.managers.ObservationTermCfgObservationTermCfgObservationTermCfg[source][source][source]
```

Configuration for an observation term.


Attributes:


funcfunc The name of the function to be called. modifiersmodifiers The list of data modifiers to apply to the observation in order. noisenoise The noise to add to the observation. clipclip The clipping range for the observation after adding noise. scalescale The scale to apply to the observation after clipping. history_lengthhistory_length Number of past observations to store in the observation buffers. flatten_history_dimflatten_history_dim Whether or not the observation manager should flatten history-based observation terms to a 2-D (N, D) tensor. paramsparams The parameters to be passed to the function as keyword arguments.


```python
funcfuncfunc::: CallableCallable[[[.........,,, torch.Tensortorch.Tensor]]]
```

The name of the function to be called.


This function should take the environment object and any other parameters as input and return the observation signal as torch float tensors of shape (num_envs, obs_term_dim).


```python
modifiersmodifiersmodifiers::: listlist[[[ModifierCfgModifierCfg]]] ||| NoneNone
```

The list of data modifiers to apply to the observation in order. Defaults to None, in which case no modifications will be applied.


Modifiers are applied in the order they are specified in the list. They can be stateless or stateful, and can be used to apply transformations to the observation data. For example, a modifier can be used to normalize the observation data or to apply a rolling average.


For more information on modifiers, see the ModifierCfgModifierCfg class.


```python
noisenoisenoise::: NoiseCfgNoiseCfg ||| NoiseModelCfgNoiseModelCfg ||| NoneNone
```

The noise to add to the observation. Defaults to None, in which case no noise is added.


```python
clipclipclip::: tupletuple[[[floatfloat,,, floatfloat]]] ||| NoneNone
```

The clipping range for the observation after adding noise. Defaults to None, in which case no clipping is applied.


```python
scalescalescale::: tupletuple[[[floatfloat,,, .........]]] ||| floatfloat ||| NoneNone
```

The scale to apply to the observation after clipping. Defaults to None, in which case no scaling is applied (same as setting scale to 1).


We leverage PyTorch broadcasting to scale the observation tensor with the provided value. If a tuple is provided, please make sure the length of the tuple matches the dimensions of the tensor outputted from the term.


```python
history_lengthhistory_lengthhistory_length::: intint
```

Number of past observations to store in the observation buffers. Defaults to 0, meaning no history.


Observation history initializes to empty, but is filled with the first append after reset or initialization. Subsequent history only adds a single entry to the history buffer. If flatten_history_dim is set to True, the source data of shape (N, H, D, …) where N is the batch dimension and H is the history length will be reshaped to a 2-D tensor of shape (N, H*D*…). Otherwise, the data will be returned as is.


```python
flatten_history_dimflatten_history_dimflatten_history_dim::: boolbool
```

Whether or not the observation manager should flatten history-based observation terms to a 2-D (N, D) tensor. Defaults to True.


```python
paramsparamsparams::: dictdict[[[strstr,,, AnyAny ||| SceneEntityCfgSceneEntityCfg]]]
```

The parameters to be passed to the function as keyword arguments. Defaults to an empty dict.


> **Note** If the value is a SceneEntityCfgSceneEntityCfg object, the manager will query the scene entity from the InteractiveScene and process the entity’s joints and bodies as specified in the SceneEntityCfgSceneEntityCfg object.


## Action Manager


```python
classclassclass isaaclab.managers.isaaclab.managers.isaaclab.managers.ActionManagerActionManagerActionManager[source][source][source]
```

Bases: ManagerBaseManagerBase


Manager for processing and applying actions for a given world.


The action manager handles the interpretation and application of user-defined actions on a given world. It is comprised of different action terms that decide the dimension of the expected actions.


The action manager performs operations at two stages:


- processing of actions: It splits the input actions to each term and performs any pre-processing needed. This should be called once at every environment step.

- apply actions: This operation typically sets the processed actions into the assets in the scene (such as robots). It should be called before every simulation step.


Methods:


__init____init__(cfg, env) Initialize the action manager. get_active_iterable_termsget_active_iterable_terms(env_idx) Returns the active terms as iterable sequence of tuples. set_debug_visset_debug_vis(debug_vis) Sets whether to visualize the action data. resetreset([env_ids]) Resets the action history. process_actionprocess_action(action) Processes the actions sent to the environment. apply_actionapply_action() Applies the actions to the environment/simulation. get_termget_term(name) Returns the action term with the specified name. serializeserialize() Serialize the action manager configuration. find_termsfind_terms(name_keys) Find terms in the manager based on the names.


Attributes:


total_action_dimtotal_action_dim Total dimension of actions. active_termsactive_terms Name of active action terms. action_term_dimaction_term_dim Shape of each action term. actionaction The actions sent to the environment. prev_actionprev_action The previous actions sent to the environment. has_debug_vis_implementationhas_debug_vis_implementation Whether the command terms have debug visualization implemented. get_IO_descriptorsget_IO_descriptors Get the IO descriptors for the action manager. devicedevice Device on which to perform computations. num_envsnum_envs Number of environments.


```python
__init____init____init__((cfgcfgcfg::: objectobjectobject, envenvenv::: ManagerBasedEnvManagerBasedEnvManagerBasedEnv))[source][source][source]
```

Initialize the action manager.


**Parameters:**
 — cfg – The configuration object or dictionary (dict[str, ActionTermCfg]). env – The environment instance.


**Raises:**
 — ValueErrorValueError – If the configuration is None.


```python
propertypropertyproperty total_action_dimtotal_action_dimtotal_action_dim::: intint
```

Total dimension of actions.


```python
propertypropertyproperty active_termsactive_termsactive_terms::: listlist[[[strstr]]]
```

Name of active action terms.


```python
propertypropertyproperty action_term_dimaction_term_dimaction_term_dim::: listlist[[[intint]]]
```

Shape of each action term.


```python
propertypropertyproperty actionactionaction::: torch.Tensortorch.Tensor
```

The actions sent to the environment. Shape is (num_envs, total_action_dim).


```python
propertypropertyproperty prev_actionprev_actionprev_action::: torch.Tensortorch.Tensor
```

The previous actions sent to the environment. Shape is (num_envs, total_action_dim).


```python
propertypropertyproperty has_debug_vis_implementationhas_debug_vis_implementationhas_debug_vis_implementation::: boolbool
```

Whether the command terms have debug visualization implemented.


```python
propertypropertyproperty get_IO_descriptorsget_IO_descriptorsget_IO_descriptors::: listlist[[[dictdict[[[strstr,,, AnyAny]]]]]]
```

Get the IO descriptors for the action manager.


**Returns:**
 — A dictionary with keys as the term names and values as the IO descriptors.


```python
get_active_iterable_termsget_active_iterable_termsget_active_iterable_terms((env_idxenv_idxenv_idx::: intintint)) → Sequence[tuple[str, Sequence[float]]]→→ Sequence[tuple[str, Sequence[float]]]SequenceSequence[[[tupletuple[[[strstr,,, SequenceSequence[[[floatfloat]]]]]]]]][source][source][source]
```

Returns the active terms as iterable sequence of tuples.


The first element of the tuple is the name of the term and the second element is the raw value(s) of the term.


**Parameters:**
 — env_idx – The specific environment to pull the active terms from.


**Returns:**
 — The active terms.


```python
set_debug_visset_debug_visset_debug_vis((debug_visdebug_visdebug_vis::: boolboolbool))[source][source][source]
```

Sets whether to visualize the action data. :param debug_vis: Whether to visualize the action data.


**Returns:**
 — Whether the debug visualization was successfully set. False if the action does not support debug visualization.


```python
resetresetreset((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone)) → dict[str, torch.Tensor]→→ dict[str, torch.Tensor]dictdict[[[strstr,,, torch.Tensortorch.Tensor]]][source][source][source]
```

Resets the action history.


**Parameters:**
 — env_ids – The environment ids. Defaults to None, in which case all environments are considered.


**Returns:**
 — An empty dictionary.


```python
process_actionprocess_actionprocess_action((actionactionaction::: torch.Tensortorch.Tensortorch.Tensor))[source][source][source]
```

Processes the actions sent to the environment.


> **Note** This function should be called once per environment step.


**Parameters:**
 — action – The actions to process.


```python
apply_actionapply_actionapply_action(()) → None→→ NoneNoneNone[source][source][source]
```

Applies the actions to the environment/simulation.


> **Note** This should be called at every simulation step.


```python
get_termget_termget_term((namenamename::: strstrstr)) → ActionTerm→→ ActionTermActionTermActionTerm[source][source][source]
```

Returns the action term with the specified name.


**Parameters:**
 — name – The name of the action term.


**Returns:**
 — The action term with the specified name.


```python
serializeserializeserialize(()) → dict→→ dictdictdict[source][source][source]
```

Serialize the action manager configuration.


**Returns:**
 — A dictionary of serialized action term configurations.


```python
propertypropertyproperty devicedevicedevice::: strstr
```

Device on which to perform computations.


```python
find_termsfind_termsfind_terms((name_keysname_keysname_keys::: str | Sequence[str]strstr ||| SequenceSequence[[[strstr]]])) → list[str]→→ list[str]listlist[[[strstr]]]
```

Find terms in the manager based on the names.


This function searches the manager for terms based on the names. The names can be specified as regular expressions or a list of regular expressions. The search is performed on the active terms in the manager.


Please check the resolve_matching_names() function for more information on the name matching.


**Parameters:**
 — name_keys – A regular expression or a list of regular expressions to match the term names.


**Returns:**
 — A list of term names that match the input keys.


```python
propertypropertyproperty num_envsnum_envsnum_envs::: intint
```

Number of environments.


```python
classclassclass isaaclab.managers.isaaclab.managers.isaaclab.managers.ActionTermActionTermActionTerm[source][source][source]
```

Bases: ManagerTermBaseManagerTermBase


Base class for action terms.


The action term is responsible for processing the raw actions sent to the environment and applying them to the asset managed by the term. The action term is comprised of two operations:


- Processing of actions: This operation is performed once per **environment step** and is responsible for pre-processing the raw actions sent to the environment.

- Applying actions: This operation is performed once per **simulation step** and is responsible for applying the processed actions to the asset managed by the term.


Methods:


__init____init__(cfg, env) Initialize the action term. set_debug_visset_debug_vis(debug_vis) Sets whether to visualize the action term data. process_actionsprocess_actions(actions) Processes the actions sent to the environment. apply_actionsapply_actions() Applies the actions to the asset managed by the term. resetreset([env_ids]) Resets the manager term. serializeserialize() General serialization call.


Attributes:


action_dimaction_dim Dimension of the action term. raw_actionsraw_actions The input/raw actions sent to the term. processed_actionsprocessed_actions The actions computed by the term after applying any processing. has_debug_vis_implementationhas_debug_vis_implementation Whether the action term has a debug visualization implemented. IO_descriptorIO_descriptor The IO descriptor for the action term. export_IO_descriptorexport_IO_descriptor Whether to export the IO descriptor for the action term. devicedevice Device on which to perform computations. num_envsnum_envs Number of environments.


```python
__init____init____init__((cfgcfgcfg::: ActionTermCfgActionTermCfgActionTermCfg, envenvenv::: ManagerBasedEnvManagerBasedEnvManagerBasedEnv))[source][source][source]
```

Initialize the action term.


**Parameters:**
 — cfg – The configuration object. env – The environment instance.


```python
abstractabstractabstract propertypropertyproperty action_dimaction_dimaction_dim::: intint
```

Dimension of the action term.


```python
abstractabstractabstract propertypropertyproperty raw_actionsraw_actionsraw_actions::: torch.Tensortorch.Tensor
```

The input/raw actions sent to the term.


```python
abstractabstractabstract propertypropertyproperty processed_actionsprocessed_actionsprocessed_actions::: torch.Tensortorch.Tensor
```

The actions computed by the term after applying any processing.


```python
propertypropertyproperty has_debug_vis_implementationhas_debug_vis_implementationhas_debug_vis_implementation::: boolbool
```

Whether the action term has a debug visualization implemented.


```python
propertypropertyproperty IO_descriptorIO_descriptorIO_descriptor::: GenericActionIODescriptorGenericActionIODescriptor
```

The IO descriptor for the action term.


```python
propertypropertyproperty export_IO_descriptorexport_IO_descriptorexport_IO_descriptor::: boolbool
```

Whether to export the IO descriptor for the action term.


```python
set_debug_visset_debug_visset_debug_vis((debug_visdebug_visdebug_vis::: boolboolbool)) → bool→→ boolboolbool[source][source][source]
```

Sets whether to visualize the action term data. :param debug_vis: Whether to visualize the action term data.


**Returns:**
 — Whether the debug visualization was successfully set. False if the action term does not support debug visualization.


```python
abstractmethodabstractmethodabstractmethod process_actionsprocess_actionsprocess_actions((actionsactionsactions::: torch.Tensortorch.Tensortorch.Tensor))[source][source][source]
```

Processes the actions sent to the environment.


> **Note** This function is called once per environment step by the manager.


**Parameters:**
 — actions – The actions to process.


```python
abstractmethodabstractmethodabstractmethod apply_actionsapply_actionsapply_actions(())[source][source][source]
```

Applies the actions to the asset managed by the term.


> **Note** This is called at every simulation step by the manager.


```python
propertypropertyproperty devicedevicedevice::: strstr
```

Device on which to perform computations.


```python
propertypropertyproperty num_envsnum_envsnum_envs::: intint
```

Number of environments.


```python
resetresetreset((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone)) → None→→ NoneNoneNone
```

Resets the manager term.


**Parameters:**
 — env_ids – The environment ids. Defaults to None, in which case all environments are considered.


```python
serializeserializeserialize(()) → dict→→ dictdictdict
```

General serialization call. Includes the configuration dict.


```python
classclassclass isaaclab.managers.isaaclab.managers.isaaclab.managers.ActionTermCfgActionTermCfgActionTermCfg[source][source][source]
```

Configuration for an action term.


Attributes:


class_typeclass_type The associated action term class. asset_nameasset_name The name of the scene entity. debug_visdebug_vis Whether to visualize debug information. clipclip Clip range for the action (dict of regex expressions).


```python
class_typeclass_typeclass_type::: typetype[[[ActionTermActionTerm]]]
```

The associated action term class.


The class should inherit from isaaclab.managers.action_manager.ActionTermisaaclab.managers.action_manager.ActionTerm.


```python
asset_nameasset_nameasset_name::: strstr
```

The name of the scene entity.


This is the name defined in the scene configuration file. See the InteractiveSceneCfg class for more details.


```python
debug_visdebug_visdebug_vis::: boolbool
```

Whether to visualize debug information. Defaults to False.


```python
clipclipclip::: dictdict[[[strstr,,, tupletuple]]] ||| NoneNone
```

Clip range for the action (dict of regex expressions). Defaults to None.


## Event Manager


```python
classclassclass isaaclab.managers.isaaclab.managers.isaaclab.managers.EventManagerEventManagerEventManager[source][source][source]
```

Bases: ManagerBaseManagerBase


Manager for orchestrating operations based on different simulation events.


The event manager applies operations to the environment based on different simulation events. For example, changing the masses of objects or their friction coefficients during initialization/ reset, or applying random pushes to the robot at a fixed interval of steps. The user can specify several modes of events to fine-tune the behavior based on when to apply the event.


The event terms are parsed from a config class containing the manager’s settings and each term’s parameters. Each event term should instantiate the EventTermCfgEventTermCfg class.


Event terms can be grouped by their mode. The mode is a user-defined string that specifies when the event term should be applied. This provides the user complete control over when event terms should be applied.


For a typical training process, you may want to apply events in the following modes:


- “prestartup”: Event is applied once at the beginning of the training before the simulation starts. This is used to randomize USD-level properties of the simulation stage.

- “startup”: Event is applied once at the beginning of the training once simulation is started.

- “reset”: Event is applied at every reset.

- “interval”: Event is applied at pre-specified intervals of time.


However, you can also define your own modes and use them in the training process as you see fit. For this you will need to add the triggering of that mode in the environment implementation as well.


> **Note** The triggering of operations corresponding to the mode "interval" are the only mode that are directly handled by the manager itself. The other modes are handled by the environment implementation.


Methods:


__init____init__(cfg, env) Initialize the event manager. resetreset([env_ids]) Resets the manager and returns logging information for the current time-step. applyapply(mode[, env_ids, dt, global_env_step_count]) Calls each event term in the specified mode. set_term_cfgset_term_cfg(term_name, cfg) Sets the configuration of the specified term into the manager. get_term_cfgget_term_cfg(term_name) Gets the configuration for the specified term. find_termsfind_terms(name_keys) Find terms in the manager based on the names. get_active_iterable_termsget_active_iterable_terms(env_idx) Returns the active terms as iterable sequence of tuples.


Attributes:


active_termsactive_terms Name of active event terms. available_modesavailable_modes Modes of events. devicedevice Device on which to perform computations. num_envsnum_envs Number of environments.


```python
__init____init____init__((cfgcfgcfg::: objectobjectobject, envenvenv::: ManagerBasedEnvManagerBasedEnvManagerBasedEnv))[source][source][source]
```

Initialize the event manager.


**Parameters:**
 — cfg – A configuration object or dictionary (dict[str, EventTermCfg]). env – An environment object.


```python
propertypropertyproperty active_termsactive_termsactive_terms::: dictdict[[[strstr,,, listlist[[[strstr]]]]]]
```

Name of active event terms.


The keys are the modes of event and the values are the names of the event terms.


```python
propertypropertyproperty available_modesavailable_modesavailable_modes::: listlist[[[strstr]]]
```

Modes of events.


```python
resetresetreset((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone)) → dict[str, float]→→ dict[str, float]dictdict[[[strstr,,, floatfloat]]][source][source][source]
```

Resets the manager and returns logging information for the current time-step.


**Parameters:**
 — env_ids – The environment ids for which to log data. Defaults None, which logs data for all environments.


**Returns:**
 — Dictionary containing the logging information.


```python
applyapplyapply((modemodemode::: strstrstr, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone, dtdtdt::: float | Nonefloatfloat ||| NoneNone === NoneNoneNone, global_env_step_countglobal_env_step_countglobal_env_step_count::: int | Noneintint ||| NoneNone === NoneNoneNone))[source][source][source]
```

Calls each event term in the specified mode.


This function iterates over all the event terms in the specified mode and calls the function corresponding to the term. The function is called with the environment instance and the environment indices to apply the event to.


For the “interval” mode, the function is called when the time interval has passed. This requires specifying the time step of the environment.


For the “reset” mode, the function is called when the mode is “reset” and the total number of environment steps that have happened since the last trigger of the function is equal to its configured parameter for the number of environment steps between resets.


**Parameters:**
 — mode – The mode of event. env_ids – The indices of the environments to apply the event to. Defaults to None, in which case the event is applied to all environments when applicable. dt – The time step of the environment. This is only used for the “interval” mode. Defaults to None to simplify the call for other modes. global_env_step_count – The total number of environment steps that have happened. This is only used for the “reset” mode. Defaults to None to simplify the call for other modes.


**Raises:**
 — ValueErrorValueError – If the mode is "interval" and the time step is not provided. ValueErrorValueError – If the mode is "interval" and the environment indices are provided. This is an undefined behavior as the environment indices are computed based on the time left for each environment. ValueErrorValueError – If the mode is "reset" and the total number of environment steps that have happened is not provided.


```python
set_term_cfgset_term_cfgset_term_cfg((term_nameterm_nameterm_name::: strstrstr, cfgcfgcfg::: EventTermCfgEventTermCfgEventTermCfg))[source][source][source]
```

Sets the configuration of the specified term into the manager.


The method finds the term by name by searching through all the modes. It then updates the configuration of the term with the first matching name.


**Parameters:**
 — term_name – The name of the event term. cfg – The configuration for the event term.


**Raises:**
 — ValueErrorValueError – If the term name is not found.


```python
get_term_cfgget_term_cfgget_term_cfg((term_nameterm_nameterm_name::: strstrstr)) → EventTermCfg→→ EventTermCfgEventTermCfgEventTermCfg[source][source][source]
```

Gets the configuration for the specified term.


The method finds the term by name by searching through all the modes. It then returns the configuration of the term with the first matching name.


**Parameters:**
 — term_name – The name of the event term.


**Returns:**
 — The configuration of the event term.


**Raises:**
 — ValueErrorValueError – If the term name is not found.


```python
propertypropertyproperty devicedevicedevice::: strstr
```

Device on which to perform computations.


```python
find_termsfind_termsfind_terms((name_keysname_keysname_keys::: str | Sequence[str]strstr ||| SequenceSequence[[[strstr]]])) → list[str]→→ list[str]listlist[[[strstr]]]
```

Find terms in the manager based on the names.


This function searches the manager for terms based on the names. The names can be specified as regular expressions or a list of regular expressions. The search is performed on the active terms in the manager.


Please check the resolve_matching_names() function for more information on the name matching.


**Parameters:**
 — name_keys – A regular expression or a list of regular expressions to match the term names.


**Returns:**
 — A list of term names that match the input keys.


```python
get_active_iterable_termsget_active_iterable_termsget_active_iterable_terms((env_idxenv_idxenv_idx::: intintint)) → Sequence[tuple[str, Sequence[float]]]→→ Sequence[tuple[str, Sequence[float]]]SequenceSequence[[[tupletuple[[[strstr,,, SequenceSequence[[[floatfloat]]]]]]]]]
```

Returns the active terms as iterable sequence of tuples.


The first element of the tuple is the name of the term and the second element is the raw value(s) of the term.


**Returns:**
 — The active terms.


```python
propertypropertyproperty num_envsnum_envsnum_envs::: intint
```

Number of environments.


```python
classclassclass isaaclab.managers.isaaclab.managers.isaaclab.managers.EventTermCfgEventTermCfgEventTermCfg[source][source][source]
```

Configuration for a event term.


Attributes:


paramsparams The parameters to be passed to the function as keyword arguments. funcfunc The name of the function to be called. modemode The mode in which the event term is applied. interval_range_sinterval_range_s The range of time in seconds at which the term is applied. is_global_timeis_global_time Whether randomization should be tracked on a per-environment basis. min_step_count_between_resetmin_step_count_between_reset The number of environment steps after which the term is applied since its last application.


```python
paramsparamsparams::: dictdict[[[strstr,,, AnyAny ||| SceneEntityCfgSceneEntityCfg]]]
```

The parameters to be passed to the function as keyword arguments. Defaults to an empty dict.


> **Note** If the value is a SceneEntityCfgSceneEntityCfg object, the manager will query the scene entity from the InteractiveScene and process the entity’s joints and bodies as specified in the SceneEntityCfgSceneEntityCfg object.


```python
funcfuncfunc::: CallableCallable[[[.........,,, NoneNone]]]
```

The name of the function to be called.


This function should take the environment object, environment indices and any other parameters as input.


```python
modemodemode::: strstr
```

The mode in which the event term is applied.


> **Note** The mode name "interval" is a special mode that is handled by the manager Hence, its name is reserved and cannot be used for other modes.


```python
interval_range_sinterval_range_sinterval_range_s::: tupletuple[[[floatfloat,,, floatfloat]]] ||| NoneNone
```

The range of time in seconds at which the term is applied. Defaults to None.


Based on this, the interval is sampled uniformly between the specified range for each environment instance. The term is applied on the environment instances where the current time hits the interval time.


> **Note** This is only used if the mode is "interval".


```python
is_global_timeis_global_timeis_global_time::: boolbool
```

Whether randomization should be tracked on a per-environment basis. Defaults to False.


If True, the same interval time is used for all the environment instances. If False, the interval time is sampled independently for each environment instance and the term is applied when the current time hits the interval time for that instance.


> **Note** This is only used if the mode is "interval".


```python
min_step_count_between_resetmin_step_count_between_resetmin_step_count_between_reset::: intint
```

The number of environment steps after which the term is applied since its last application. Defaults to 0.


When the mode is “reset”, the term is only applied if the number of environment steps since its last application exceeds this quantity. This helps to avoid calling the term too often, thereby improving performance.


If the value is zero, the term is applied on every call to the manager with the mode “reset”.


> **Note** This is only used if the mode is "reset".


## Command Manager


```python
classclassclass isaaclab.managers.isaaclab.managers.isaaclab.managers.CommandManagerCommandManagerCommandManager[source][source][source]
```

Manager for generating commands.


The command manager is used to generate commands for an agent to execute. It makes it convenient to switch between different command generation strategies within the same environment. For instance, in an environment consisting of a quadrupedal robot, the command to it could be a velocity command or position command. By keeping the command generation logic separate from the environment, it is easy to switch between different command generation strategies.


The command terms are implemented as classes that inherit from the CommandTermCommandTerm class. Each command generator term should also have a corresponding configuration class that inherits from the CommandTermCfgCommandTermCfg class.


Methods:


__init____init__(cfg, env) Initialize the command manager. get_active_iterable_termsget_active_iterable_terms(env_idx) Returns the active terms as iterable sequence of tuples. set_debug_visset_debug_vis(debug_vis) Sets whether to visualize the command data. resetreset([env_ids]) Reset the command terms and log their metrics. computecompute(dt) Updates the commands. get_commandget_command(name) Returns the command for the specified command term. get_termget_term(name) Returns the command term with the specified name.


Attributes:


active_termsactive_terms Name of active command terms. has_debug_vis_implementationhas_debug_vis_implementation Whether the command terms have debug visualization implemented.


```python
__init____init____init__((cfgcfgcfg::: objectobjectobject, envenvenv::: ManagerBasedRLEnvManagerBasedRLEnvManagerBasedRLEnv))[source][source][source]
```

Initialize the command manager.


**Parameters:**
 — cfg – The configuration object or dictionary (dict[str, CommandTermCfg]). env – The environment instance.


```python
propertypropertyproperty active_termsactive_termsactive_terms::: listlist[[[strstr]]]
```

Name of active command terms.


```python
propertypropertyproperty has_debug_vis_implementationhas_debug_vis_implementationhas_debug_vis_implementation::: boolbool
```

Whether the command terms have debug visualization implemented.


```python
get_active_iterable_termsget_active_iterable_termsget_active_iterable_terms((env_idxenv_idxenv_idx::: intintint)) → Sequence[tuple[str, Sequence[float]]]→→ Sequence[tuple[str, Sequence[float]]]SequenceSequence[[[tupletuple[[[strstr,,, SequenceSequence[[[floatfloat]]]]]]]]][source][source][source]
```

Returns the active terms as iterable sequence of tuples.


The first element of the tuple is the name of the term and the second element is the raw value(s) of the term.


**Parameters:**
 — env_idx – The specific environment to pull the active terms from.


**Returns:**
 — The active terms.


```python
set_debug_visset_debug_visset_debug_vis((debug_visdebug_visdebug_vis::: boolboolbool))[source][source][source]
```

Sets whether to visualize the command data.


**Parameters:**
 — debug_vis – Whether to visualize the command data.


**Returns:**
 — Whether the debug visualization was successfully set. False if the command generator does not support debug visualization.


```python
resetresetreset((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone)) → dict[str, torch.Tensor]→→ dict[str, torch.Tensor]dictdict[[[strstr,,, torch.Tensortorch.Tensor]]][source][source][source]
```

Reset the command terms and log their metrics.


This function resets the command counter and resamples the command for each term. It should be called at the beginning of each episode.


**Parameters:**
 — env_ids – The list of environment IDs to reset. Defaults to None.


**Returns:**
 — A dictionary containing the information to log under the “Metrics/{term_name}/{metric_name}” key.


```python
computecomputecompute((dtdtdt::: floatfloatfloat))[source][source][source]
```

Updates the commands.


This function calls each command term managed by the class.


**Parameters:**
 — dt – The time-step interval of the environment.


```python
get_commandget_commandget_command((namenamename::: strstrstr)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Returns the command for the specified command term.


**Parameters:**
 — name – The name of the command term.


**Returns:**
 — The command tensor of the specified command term.


```python
get_termget_termget_term((namenamename::: strstrstr)) → CommandTerm→→ CommandTermCommandTermCommandTerm[source][source][source]
```

Returns the command term with the specified name.


**Parameters:**
 — name – The name of the command term.


**Returns:**
 — The command term with the specified name.


```python
classclassclass isaaclab.managers.isaaclab.managers.isaaclab.managers.CommandTermCommandTermCommandTerm[source][source][source]
```

The base class for implementing a command term.


A command term is used to generate commands for goal-conditioned tasks. For example, in the case of a goal-conditioned navigation task, the command term can be used to generate a target position for the robot to navigate to.


It implements a resampling mechanism that allows the command to be resampled at a fixed frequency. The resampling frequency can be specified in the configuration object. Additionally, it is possible to assign a visualization function to the command term that can be used to visualize the command in the simulator.


Attributes:


commandcommand The command tensor. has_debug_vis_implementationhas_debug_vis_implementation Whether the command generator has a debug visualization implemented.


Methods:


set_debug_visset_debug_vis(debug_vis) Sets whether to visualize the command data. resetreset([env_ids]) Reset the command generator and log metrics. computecompute(dt) Compute the command.


```python
abstractabstractabstract propertypropertyproperty commandcommandcommand::: torch.Tensortorch.Tensor
```

The command tensor. Shape is (num_envs, command_dim).


```python
propertypropertyproperty has_debug_vis_implementationhas_debug_vis_implementationhas_debug_vis_implementation::: boolbool
```

Whether the command generator has a debug visualization implemented.


```python
set_debug_visset_debug_visset_debug_vis((debug_visdebug_visdebug_vis::: boolboolbool)) → bool→→ boolboolbool[source][source][source]
```

Sets whether to visualize the command data.


**Parameters:**
 — debug_vis – Whether to visualize the command data.


**Returns:**
 — Whether the debug visualization was successfully set. False if the command generator does not support debug visualization.


```python
resetresetreset((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone)) → dict[str, float]→→ dict[str, float]dictdict[[[strstr,,, floatfloat]]][source][source][source]
```

Reset the command generator and log metrics.


This function resets the command counter and resamples the command. It should be called at the beginning of each episode.


**Parameters:**
 — env_ids – The list of environment IDs to reset. Defaults to None.


**Returns:**
 — A dictionary containing the information to log under the “{name}” key.


```python
computecomputecompute((dtdtdt::: floatfloatfloat))[source][source][source]
```

Compute the command.


**Parameters:**
 — dt – The time step passed since the last call to compute.


```python
classclassclass isaaclab.managers.isaaclab.managers.isaaclab.managers.CommandTermCfgCommandTermCfgCommandTermCfg[source][source][source]
```

Configuration for a command generator term.


Attributes:


resampling_time_rangeresampling_time_range Time before commands are changed [s]. debug_visdebug_vis Whether to visualize debug information.


```python
resampling_time_rangeresampling_time_rangeresampling_time_range::: tupletuple[[[floatfloat,,, floatfloat]]]
```

Time before commands are changed [s].


```python
debug_visdebug_visdebug_vis::: boolbool
```

Whether to visualize debug information. Defaults to False.


## Reward Manager


```python
classclassclass isaaclab.managers.isaaclab.managers.isaaclab.managers.RewardManagerRewardManagerRewardManager[source][source][source]
```

Bases: ManagerBaseManagerBase


Manager for computing reward signals for a given world.


The reward manager computes the total reward as a sum of the weighted reward terms. The reward terms are parsed from a nested config class containing the reward manger’s settings and reward terms configuration.


The reward terms are parsed from a config class containing the manager’s settings and each term’s parameters. Each reward term should instantiate the RewardTermCfgRewardTermCfg class.


> **Note** The reward manager multiplies the reward term’s weight with the time-step interval dt of the environment. This is done to ensure that the computed reward terms are balanced with respect to the chosen time-step interval in the environment.


Methods:


__init____init__(cfg, env) Initialize the reward manager. resetreset([env_ids]) Returns the episodic sum of individual reward terms. computecompute(dt) Computes the reward signal as a weighted sum of individual terms. set_term_cfgset_term_cfg(term_name, cfg) Sets the configuration of the specified term into the manager. get_term_cfgget_term_cfg(term_name) Gets the configuration for the specified term. get_active_iterable_termsget_active_iterable_terms(env_idx) Returns the active terms as iterable sequence of tuples. find_termsfind_terms(name_keys) Find terms in the manager based on the names.


Attributes:


active_termsactive_terms Name of active reward terms. devicedevice Device on which to perform computations. num_envsnum_envs Number of environments.


```python
__init____init____init__((cfgcfgcfg::: objectobjectobject, envenvenv::: ManagerBasedRLEnvManagerBasedRLEnvManagerBasedRLEnv))[source][source][source]
```

Initialize the reward manager.


**Parameters:**
 — cfg – The configuration object or dictionary (dict[str, RewardTermCfg]). env – The environment instance.


```python
propertypropertyproperty active_termsactive_termsactive_terms::: listlist[[[strstr]]]
```

Name of active reward terms.


```python
resetresetreset((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone)) → dict[str, torch.Tensor]→→ dict[str, torch.Tensor]dictdict[[[strstr,,, torch.Tensortorch.Tensor]]][source][source][source]
```

Returns the episodic sum of individual reward terms.


**Parameters:**
 — env_ids – The environment ids for which the episodic sum of individual reward terms is to be returned. Defaults to all the environment ids.


**Returns:**
 — Dictionary of episodic sum of individual reward terms.


```python
computecomputecompute((dtdtdt::: floatfloatfloat)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Computes the reward signal as a weighted sum of individual terms.


This function calls each reward term managed by the class and adds them to compute the net reward signal. It also updates the episodic sums corresponding to individual reward terms.


**Parameters:**
 — dt – The time-step interval of the environment.


**Returns:**
 — The net reward signal of shape (num_envs,).


```python
set_term_cfgset_term_cfgset_term_cfg((term_nameterm_nameterm_name::: strstrstr, cfgcfgcfg::: RewardTermCfgRewardTermCfgRewardTermCfg))[source][source][source]
```

Sets the configuration of the specified term into the manager.


**Parameters:**
 — term_name – The name of the reward term. cfg – The configuration for the reward term.


**Raises:**
 — ValueErrorValueError – If the term name is not found.


```python
get_term_cfgget_term_cfgget_term_cfg((term_nameterm_nameterm_name::: strstrstr)) → RewardTermCfg→→ RewardTermCfgRewardTermCfgRewardTermCfg[source][source][source]
```

Gets the configuration for the specified term.


**Parameters:**
 — term_name – The name of the reward term.


**Returns:**
 — The configuration of the reward term.


**Raises:**
 — ValueErrorValueError – If the term name is not found.


```python
get_active_iterable_termsget_active_iterable_termsget_active_iterable_terms((env_idxenv_idxenv_idx::: intintint)) → Sequence[tuple[str, Sequence[float]]]→→ Sequence[tuple[str, Sequence[float]]]SequenceSequence[[[tupletuple[[[strstr,,, SequenceSequence[[[floatfloat]]]]]]]]][source][source][source]
```

Returns the active terms as iterable sequence of tuples.


The first element of the tuple is the name of the term and the second element is the raw value(s) of the term.


**Parameters:**
 — env_idx – The specific environment to pull the active terms from.


**Returns:**
 — The active terms.


```python
propertypropertyproperty devicedevicedevice::: strstr
```

Device on which to perform computations.


```python
find_termsfind_termsfind_terms((name_keysname_keysname_keys::: str | Sequence[str]strstr ||| SequenceSequence[[[strstr]]])) → list[str]→→ list[str]listlist[[[strstr]]]
```

Find terms in the manager based on the names.


This function searches the manager for terms based on the names. The names can be specified as regular expressions or a list of regular expressions. The search is performed on the active terms in the manager.


Please check the resolve_matching_names() function for more information on the name matching.


**Parameters:**
 — name_keys – A regular expression or a list of regular expressions to match the term names.


**Returns:**
 — A list of term names that match the input keys.


```python
propertypropertyproperty num_envsnum_envsnum_envs::: intint
```

Number of environments.


```python
classclassclass isaaclab.managers.isaaclab.managers.isaaclab.managers.RewardTermCfgRewardTermCfgRewardTermCfg[source][source][source]
```

Configuration for a reward term.


Methods:


__new____new__(*args, **kwargs)


```python
classmethodclassmethodclassmethod __new____new____new__((***argsargsargs, ******kwargskwargskwargs))
```


## Termination Manager


```python
classclassclass isaaclab.managers.isaaclab.managers.isaaclab.managers.TerminationManagerTerminationManagerTerminationManager[source][source][source]
```

Bases: ManagerBaseManagerBase


Manager for computing done signals for a given world.


The termination manager computes the termination signal (also called dones) as a combination of termination terms. Each termination term is a function which takes the environment as an argument and returns a boolean tensor of shape (num_envs,). The termination manager computes the termination signal as the union (logical or) of all the termination terms.


Following the Gymnasium APIGymnasium API, the termination signal is computed as the logical OR of the following signals:


- **Time-out**: This signal is set to true if the environment has ended after an externally defined condition (that is outside the scope of a MDP). For example, the environment may be terminated if the episode has timed out (i.e. reached max episode length).

- **Terminated**: This signal is set to true if the environment has reached a terminal state defined by the environment. This state may correspond to task success, task failure, robot falling, etc.


These signals can be individually accessed using the time_outstime_outs and terminatedterminated properties.


The termination terms are parsed from a config class containing the manager’s settings and each term’s parameters. Each termination term should instantiate the TerminationTermCfgTerminationTermCfg class. The term’s configuration TerminationTermCfg.time_outTerminationTermCfg.time_out decides whether the term is a timeout or a termination term.


Methods:


__init____init__(cfg, env) Initializes the termination manager. resetreset([env_ids]) Returns the episodic counts of individual termination terms. computecompute() Computes the termination signal as union of individual terms. get_termget_term(name) Returns the termination term value at current step with the specified name. get_active_iterable_termsget_active_iterable_terms(env_idx) Returns the active terms as iterable sequence of tuples. set_term_cfgset_term_cfg(term_name, cfg) Sets the configuration of the specified term into the manager. get_term_cfgget_term_cfg(term_name) Gets the configuration for the specified term. find_termsfind_terms(name_keys) Find terms in the manager based on the names.


Attributes:


active_termsactive_terms Name of active termination terms. donesdones The net termination signal. time_outstime_outs The timeout signal (reaching max episode length). terminatedterminated The terminated signal (reaching a terminal state). devicedevice Device on which to perform computations. num_envsnum_envs Number of environments.


```python
__init____init____init__((cfgcfgcfg::: objectobjectobject, envenvenv::: ManagerBasedRLEnvManagerBasedRLEnvManagerBasedRLEnv))[source][source][source]
```

Initializes the termination manager.


**Parameters:**
 — cfg – The configuration object or dictionary (dict[str, TerminationTermCfg]). env – An environment object.


```python
propertypropertyproperty active_termsactive_termsactive_terms::: listlist[[[strstr]]]
```

Name of active termination terms.


```python
propertypropertyproperty donesdonesdones::: torch.Tensortorch.Tensor
```

The net termination signal. Shape is (num_envs,).


```python
propertypropertyproperty time_outstime_outstime_outs::: torch.Tensortorch.Tensor
```

The timeout signal (reaching max episode length). Shape is (num_envs,).


This signal is set to true if the environment has ended after an externally defined condition (that is outside the scope of a MDP). For example, the environment may be terminated if the episode has timed out (i.e. reached max episode length).


```python
propertypropertyproperty terminatedterminatedterminated::: torch.Tensortorch.Tensor
```

The terminated signal (reaching a terminal state). Shape is (num_envs,).


This signal is set to true if the environment has reached a terminal state defined by the environment. This state may correspond to task success, task failure, robot falling, etc.


```python
resetresetreset((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone)) → dict[str, torch.Tensor]→→ dict[str, torch.Tensor]dictdict[[[strstr,,, torch.Tensortorch.Tensor]]][source][source][source]
```

Returns the episodic counts of individual termination terms.


**Parameters:**
 — env_ids – The environment ids. Defaults to None, in which case all environments are considered.


**Returns:**
 — Dictionary of episodic sum of individual reward terms.


```python
computecomputecompute(()) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Computes the termination signal as union of individual terms.


This function calls each termination term managed by the class and performs a logical OR operation to compute the net termination signal.


**Returns:**
 — The combined termination signal of shape (num_envs,).


```python
get_termget_termget_term((namenamename::: strstrstr)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Returns the termination term value at current step with the specified name.


**Parameters:**
 — name – The name of the termination term.


**Returns:**
 — The corresponding termination term value. Shape is (num_envs,).


```python
get_active_iterable_termsget_active_iterable_termsget_active_iterable_terms((env_idxenv_idxenv_idx::: intintint)) → Sequence[tuple[str, Sequence[float]]]→→ Sequence[tuple[str, Sequence[float]]]SequenceSequence[[[tupletuple[[[strstr,,, SequenceSequence[[[floatfloat]]]]]]]]][source][source][source]
```

Returns the active terms as iterable sequence of tuples.


The first element of the tuple is the name of the term and the second element is the raw value(s) of the term recorded at current step.


**Parameters:**
 — env_idx – The specific environment to pull the active terms from.


**Returns:**
 — The active terms.


```python
set_term_cfgset_term_cfgset_term_cfg((term_nameterm_nameterm_name::: strstrstr, cfgcfgcfg::: TerminationTermCfgTerminationTermCfgTerminationTermCfg))[source][source][source]
```

Sets the configuration of the specified term into the manager.


**Parameters:**
 — term_name – The name of the termination term. cfg – The configuration for the termination term.


**Raises:**
 — ValueErrorValueError – If the term name is not found.


```python
get_term_cfgget_term_cfgget_term_cfg((term_nameterm_nameterm_name::: strstrstr)) → TerminationTermCfg→→ TerminationTermCfgTerminationTermCfgTerminationTermCfg[source][source][source]
```

Gets the configuration for the specified term.


**Parameters:**
 — term_name – The name of the termination term.


**Returns:**
 — The configuration of the termination term.


**Raises:**
 — ValueErrorValueError – If the term name is not found.


```python
propertypropertyproperty devicedevicedevice::: strstr
```

Device on which to perform computations.


```python
find_termsfind_termsfind_terms((name_keysname_keysname_keys::: str | Sequence[str]strstr ||| SequenceSequence[[[strstr]]])) → list[str]→→ list[str]listlist[[[strstr]]]
```

Find terms in the manager based on the names.


This function searches the manager for terms based on the names. The names can be specified as regular expressions or a list of regular expressions. The search is performed on the active terms in the manager.


Please check the resolve_matching_names() function for more information on the name matching.


**Parameters:**
 — name_keys – A regular expression or a list of regular expressions to match the term names.


**Returns:**
 — A list of term names that match the input keys.


```python
propertypropertyproperty num_envsnum_envsnum_envs::: intint
```

Number of environments.


```python
classclassclass isaaclab.managers.isaaclab.managers.isaaclab.managers.TerminationTermCfgTerminationTermCfgTerminationTermCfg[source][source][source]
```

Configuration for a termination term.


Attributes:


paramsparams The parameters to be passed to the function as keyword arguments. funcfunc The name of the function to be called. time_outtime_out Whether the termination term contributes towards episodic timeouts.


```python
paramsparamsparams::: dictdict[[[strstr,,, AnyAny ||| SceneEntityCfgSceneEntityCfg]]]
```

The parameters to be passed to the function as keyword arguments. Defaults to an empty dict.


> **Note** If the value is a SceneEntityCfgSceneEntityCfg object, the manager will query the scene entity from the InteractiveScene and process the entity’s joints and bodies as specified in the SceneEntityCfgSceneEntityCfg object.


```python
funcfuncfunc::: CallableCallable[[[.........,,, torch.Tensortorch.Tensor]]]
```

The name of the function to be called.


This function should take the environment object and any other parameters as input and return the termination signals as torch boolean tensors of shape (num_envs,).


```python
time_outtime_outtime_out::: boolbool
```

Whether the termination term contributes towards episodic timeouts. Defaults to False.


> **Note** These usually correspond to tasks that have a fixed time limit.


## Curriculum Manager


```python
classclassclass isaaclab.managers.isaaclab.managers.isaaclab.managers.CurriculumManagerCurriculumManagerCurriculumManager[source][source][source]
```

Bases: ManagerBaseManagerBase


Manager to implement and execute specific curricula.


The curriculum manager updates various quantities of the environment subject to a training curriculum by calling a list of terms. These help stabilize learning by progressively making the learning tasks harder as the agent improves.


The curriculum terms are parsed from a config class containing the manager’s settings and each term’s parameters. Each curriculum term should instantiate the CurriculumTermCfgCurriculumTermCfg class.


Methods:


__init____init__(cfg, env) Initialize the manager. resetreset([env_ids]) Returns the current state of individual curriculum terms. computecompute([env_ids]) Update the curriculum terms. get_active_iterable_termsget_active_iterable_terms(env_idx) Returns the active terms as iterable sequence of tuples. find_termsfind_terms(name_keys) Find terms in the manager based on the names.


Attributes:


active_termsactive_terms Name of active curriculum terms. devicedevice Device on which to perform computations. num_envsnum_envs Number of environments.


```python
__init____init____init__((cfgcfgcfg::: objectobjectobject, envenvenv::: ManagerBasedRLEnvManagerBasedRLEnvManagerBasedRLEnv))[source][source][source]
```

Initialize the manager.


**Parameters:**
 — cfg – The configuration object or dictionary (dict[str, CurriculumTermCfg]) env – An environment object.


**Raises:**
 — TypeErrorTypeError – If curriculum term is not of type CurriculumTermCfgCurriculumTermCfg. ValueErrorValueError – If curriculum term configuration does not satisfy its function signature.


```python
propertypropertyproperty active_termsactive_termsactive_terms::: listlist[[[strstr]]]
```

Name of active curriculum terms.


```python
resetresetreset((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone)) → dict[str, float]→→ dict[str, float]dictdict[[[strstr,,, floatfloat]]][source][source][source]
```

Returns the current state of individual curriculum terms.


> **Note** This function does not use the environment indices env_ids and logs the state of all the terms. The argument is only present to maintain consistency with other classes.


**Returns:**
 — Dictionary of curriculum terms and their states.


```python
computecomputecompute((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Update the curriculum terms.


This function calls each curriculum term managed by the class.


**Parameters:**
 — env_ids – The list of environment IDs to update. If None, all the environments are updated. Defaults to None.


```python
get_active_iterable_termsget_active_iterable_termsget_active_iterable_terms((env_idxenv_idxenv_idx::: intintint)) → Sequence[tuple[str, Sequence[float]]]→→ Sequence[tuple[str, Sequence[float]]]SequenceSequence[[[tupletuple[[[strstr,,, SequenceSequence[[[floatfloat]]]]]]]]][source][source][source]
```

Returns the active terms as iterable sequence of tuples.


The first element of the tuple is the name of the term and the second element is the raw value(s) of the term.


**Parameters:**
 — env_idx – The specific environment to pull the active terms from.


**Returns:**
 — The active terms.


```python
propertypropertyproperty devicedevicedevice::: strstr
```

Device on which to perform computations.


```python
find_termsfind_termsfind_terms((name_keysname_keysname_keys::: str | Sequence[str]strstr ||| SequenceSequence[[[strstr]]])) → list[str]→→ list[str]listlist[[[strstr]]]
```

Find terms in the manager based on the names.


This function searches the manager for terms based on the names. The names can be specified as regular expressions or a list of regular expressions. The search is performed on the active terms in the manager.


Please check the resolve_matching_names() function for more information on the name matching.


**Parameters:**
 — name_keys – A regular expression or a list of regular expressions to match the term names.


**Returns:**
 — A list of term names that match the input keys.


```python
propertypropertyproperty num_envsnum_envsnum_envs::: intint
```

Number of environments.


```python
classclassclass isaaclab.managers.isaaclab.managers.isaaclab.managers.CurriculumTermCfgCurriculumTermCfgCurriculumTermCfg[source][source][source]
```

Configuration for a curriculum term.


Attributes:


funcfunc The name of the function to be called. paramsparams The parameters to be passed to the function as keyword arguments.


```python
funcfuncfunc::: CallableCallable[[[.........,,, floatfloat ||| dictdict[[[strstr,,, floatfloat]]] ||| NoneNone]]]
```

The name of the function to be called.


This function should take the environment object, environment indices and any other parameters as input and return the curriculum state for logging purposes. If the function returns None, the curriculum state is not logged.


```python
paramsparamsparams::: dictdict[[[strstr,,, AnyAny ||| SceneEntityCfgSceneEntityCfg]]]
```

The parameters to be passed to the function as keyword arguments. Defaults to an empty dict.


> **Note** If the value is a SceneEntityCfgSceneEntityCfg object, the manager will query the scene entity from the InteractiveScene and process the entity’s joints and bodies as specified in the SceneEntityCfgSceneEntityCfg object.


## Recorder Manager


```python
classclassclass isaaclab.managers.isaaclab.managers.isaaclab.managers.RecorderManagerRecorderManagerRecorderManager[source][source][source]
```

Bases: ManagerBaseManagerBase


Manager for recording data from recorder terms.


Methods:


__init____init__(cfg, env) Initialize the recorder manager. resetreset([env_ids]) Resets the recorder data. get_episodeget_episode(env_id) Returns the episode data for the given environment id. add_to_episodesadd_to_episodes(key, value[, env_ids]) Adds the given key-value pair to the episodes for the given environment ids. set_success_to_episodesset_success_to_episodes(env_ids, success_values) Sets the task success values to the episodes for the given environment ids. record_pre_steprecord_pre_step() Trigger recorder terms for pre-step functions. record_post_steprecord_post_step() Trigger recorder terms for post-step functions. find_termsfind_terms(name_keys) Find terms in the manager based on the names. get_active_iterable_termsget_active_iterable_terms(env_idx) Returns the active terms as iterable sequence of tuples. record_post_physics_decimation_steprecord_post_physics_decimation_step() Trigger recorder terms for post-physics step functions in the decimation loop. record_pre_resetrecord_pre_reset(env_ids[, force_export_or_skip]) Trigger recorder terms for pre-reset functions. record_post_resetrecord_post_reset(env_ids) Trigger recorder terms for post-reset functions. get_ep_metaget_ep_meta() Get the episode metadata. export_episodesexport_episodes([env_ids, demo_ids]) Concludes and exports the episodes for the given environment ids. closeclose() Closes the recorder manager by exporting any remaining data to file as well as properly closes the recorder terms.


Attributes:


active_termsactive_terms Name of active recorder terms. exported_successful_episode_countexported_successful_episode_count Number of successful episodes. exported_failed_episode_countexported_failed_episode_count Number of failed episodes. devicedevice Device on which to perform computations. num_envsnum_envs Number of environments.


```python
__init____init____init__((cfgcfgcfg::: objectobjectobject, envenvenv::: ManagerBasedEnvManagerBasedEnvManagerBasedEnv))[source][source][source]
```

Initialize the recorder manager.


**Parameters:**
 — cfg – The configuration object or dictionary (dict[str, RecorderTermCfg]). env – The environment instance.


```python
propertypropertyproperty active_termsactive_termsactive_terms::: listlist[[[strstr]]]
```

Name of active recorder terms.


```python
propertypropertyproperty exported_successful_episode_countexported_successful_episode_countexported_successful_episode_count::: intint
```

Number of successful episodes.


**Parameters:**
 — env_id – The environment id. Defaults to None, in which case all environments are considered.


**Returns:**
 — The number of successful episodes.


```python
propertypropertyproperty exported_failed_episode_countexported_failed_episode_countexported_failed_episode_count::: intint
```

Number of failed episodes.


**Parameters:**
 — env_id – The environment id. Defaults to None, in which case all environments are considered.


**Returns:**
 — The number of failed episodes.


```python
resetresetreset((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone)) → dict[str, torch.Tensor]→→ dict[str, torch.Tensor]dictdict[[[strstr,,, torch.Tensortorch.Tensor]]][source][source][source]
```

Resets the recorder data.


**Parameters:**
 — env_ids – The environment ids. Defaults to None, in which case all environments are considered.


**Returns:**
 — An empty dictionary.


```python
get_episodeget_episodeget_episode((env_idenv_idenv_id::: intintint)) → EpisodeData→→ EpisodeDataEpisodeDataEpisodeData[source][source][source]
```

Returns the episode data for the given environment id.


**Parameters:**
 — env_id – The environment id.


**Returns:**
 — The episode data for the given environment id.


```python
add_to_episodesadd_to_episodesadd_to_episodes((keykeykey::: strstrstr, valuevaluevalue::: torch.Tensor | dicttorch.Tensortorch.Tensor ||| dictdict, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Adds the given key-value pair to the episodes for the given environment ids.


**Parameters:**
 — key – The key of the given value to be added to the episodes. The key can contain nested keys separated by ‘/’. For example, “obs/joint_pos” would add the given value under [‘obs’][‘policy’] in the underlying dictionary in the episode data. value – The value to be added to the episodes. The value can be a tensor or a nested dictionary of tensors. The shape of a tensor in the value is (env_ids, …). env_ids – The environment ids. Defaults to None, in which case all environments are considered.


```python
set_success_to_episodesset_success_to_episodesset_success_to_episodes((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone, success_valuessuccess_valuessuccess_values::: torch.Tensortorch.Tensortorch.Tensor))[source][source][source]
```

Sets the task success values to the episodes for the given environment ids.


**Parameters:**
 — env_ids – The environment ids. Defaults to None, in which case all environments are considered. success_values – The task success values to be set to the episodes. The shape of the tensor is (env_ids, 1).


```python
record_pre_steprecord_pre_steprecord_pre_step(()) → None→→ NoneNoneNone[source][source][source]
```

Trigger recorder terms for pre-step functions.


```python
record_post_steprecord_post_steprecord_post_step(()) → None→→ NoneNoneNone[source][source][source]
```

Trigger recorder terms for post-step functions.


```python
propertypropertyproperty devicedevicedevice::: strstr
```

Device on which to perform computations.


```python
find_termsfind_termsfind_terms((name_keysname_keysname_keys::: str | Sequence[str]strstr ||| SequenceSequence[[[strstr]]])) → list[str]→→ list[str]listlist[[[strstr]]]
```

Find terms in the manager based on the names.


This function searches the manager for terms based on the names. The names can be specified as regular expressions or a list of regular expressions. The search is performed on the active terms in the manager.


Please check the resolve_matching_names() function for more information on the name matching.


**Parameters:**
 — name_keys – A regular expression or a list of regular expressions to match the term names.


**Returns:**
 — A list of term names that match the input keys.


```python
get_active_iterable_termsget_active_iterable_termsget_active_iterable_terms((env_idxenv_idxenv_idx::: intintint)) → Sequence[tuple[str, Sequence[float]]]→→ Sequence[tuple[str, Sequence[float]]]SequenceSequence[[[tupletuple[[[strstr,,, SequenceSequence[[[floatfloat]]]]]]]]]
```

Returns the active terms as iterable sequence of tuples.


The first element of the tuple is the name of the term and the second element is the raw value(s) of the term.


**Returns:**
 — The active terms.


```python
propertypropertyproperty num_envsnum_envsnum_envs::: intint
```

Number of environments.


```python
record_post_physics_decimation_steprecord_post_physics_decimation_steprecord_post_physics_decimation_step(()) → None→→ NoneNoneNone[source][source][source]
```

Trigger recorder terms for post-physics step functions in the decimation loop.


```python
record_pre_resetrecord_pre_resetrecord_pre_reset((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone, force_export_or_skipforce_export_or_skipforce_export_or_skip===NoneNoneNone)) → None→→ NoneNoneNone[source][source][source]
```

Trigger recorder terms for pre-reset functions.


**Parameters:**
 — env_ids – The environment ids in which a reset is triggered.


```python
record_post_resetrecord_post_resetrecord_post_reset((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone)) → None→→ NoneNoneNone[source][source][source]
```

Trigger recorder terms for post-reset functions.


**Parameters:**
 — env_ids – The environment ids in which a reset is triggered.


```python
get_ep_metaget_ep_metaget_ep_meta(()) → dict→→ dictdictdict[source][source][source]
```

Get the episode metadata.


```python
export_episodesexport_episodesexport_episodes((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone, demo_idsdemo_idsdemo_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone)) → None→→ NoneNoneNone[source][source][source]
```

Concludes and exports the episodes for the given environment ids.


**Parameters:**
 — env_ids – The environment ids. Defaults to None, in which case all environments are considered. demo_ids – Custom identifiers for the exported episodes. If provided, episodes will be named “demo_{demo_id}” in the dataset. Should have the same length as env_ids if both are provided. If None, uses the default sequential naming scheme. Defaults to None.


```python
closecloseclose(())[source][source][source]
```

Closes the recorder manager by exporting any remaining data to file as well as properly closes the recorder terms.


```python
classclassclass isaaclab.managers.isaaclab.managers.isaaclab.managers.RecorderTermCfgRecorderTermCfgRecorderTermCfg[source][source][source]
```

Configuration for an recorder term.


Attributes:


class_typeclass_type The associated recorder term class.


```python
class_typeclass_typeclass_type::: typetype[[[RecorderTermRecorderTerm]]]
```

The associated recorder term class.


The class should inherit from isaaclab.managers.recorder_manager.RecorderTerm.


