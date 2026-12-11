# isaaclab_rl


# isaaclab_rl


Package for environment wrappers to different learning frameworks.


Wrappers allow you to modify the behavior of an environment without modifying the environment itself.
This is useful for modifying the observation space, action space, or reward function. Additionally,
they can be used to cast a given environment into the respective environment class definition used by
different learning frameworks. This operation may include handling of asymmetric actor-critic observations,
casting the data between different backends such
numpy
 and
pytorch
, or organizing the returned data
into the expected data structure by the learning framework.


All wrappers work similar to the
[gymnasium.Wrapper](https://gymnasium.farama.org/api/wrappers/#gymnasium.Wrapper)
 class. Using a wrapper is as simple as passing
the initialized environment instance to the wrapper constructor. However, since learning frameworks
expect different input and output data structures, their wrapper classes are not compatible with each other.
Thus, they should always be used in conjunction with the respective learning framework.


## RL-Games Wrapper


Wrappers and utilities to configure an environment for rl-games library.


## RSL-RL Wrapper


Wrappers and utilities to configure an environment for RSL-RL library.


The following example shows how to wrap an environment for RSL-RL:


```python
from isaaclab_rl.rsl_rl import RslRlVecEnvWrapper

env = RslRlVecEnvWrapper(env)

```


**
Functions:
**


| export_policy_as_jitexport_policy_as_jit(policy, normalizer, path) | Export policy into a Torch JIT file. |

|---|---|

| export_policy_as_onnxexport_policy_as_onnx(policy, path[, ...]) | Export policy into a Torch ONNX file. |

| configclassconfigclass(cls, **kwargs) | Wrapper around dataclass functionality to add extra checks and utilities. |

| handle_deprecated_rsl_rl_cfghandle_deprecated_rsl_rl_cfg(agent_cfg, ...) | Handle deprecated RSL-RL configurations across version boundaries. |


**
Classes:
**


| RslRlRndCfgRslRlRndCfg | Configuration for the Random Network Distillation (RND) module. |

|---|---|

| RslRlSymmetryCfgRslRlSymmetryCfg | Configuration for the symmetry-augmentation in the training. |

| RslRlVecEnvWrapperRslRlVecEnvWrapper | Wraps around Isaac Lab environment for the RSL-RL library |

| RslRlBaseRunnerCfgRslRlBaseRunnerCfg | Base configuration of the runner. |

| RslRlCNNModelCfgRslRlCNNModelCfg | Configuration for CNN model. |

| RslRlDistillationAlgorithmCfgRslRlDistillationAlgorithmCfg | Configuration for the distillation algorithm. |

| RslRlDistillationRunnerCfgRslRlDistillationRunnerCfg | Configuration of the runner for distillation algorithms. |

| RslRlDistillationStudentTeacherCfgRslRlDistillationStudentTeacherCfg | Configuration for the distillation student-teacher networks. |

| RslRlDistillationStudentTeacherRecurrentCfgRslRlDistillationStudentTeacherRecurrentCfg | Configuration for the distillation student-teacher recurrent networks. |

| RslRlMLPModelCfgRslRlMLPModelCfg | Configuration for the MLP model. |

| RslRlOnPolicyRunnerCfgRslRlOnPolicyRunnerCfg | Configuration of the runner for on-policy algorithms. |

| RslRlPpoActorCriticCfgRslRlPpoActorCriticCfg | Configuration for the PPO actor-critic networks. |

| RslRlPpoActorCriticRecurrentCfgRslRlPpoActorCriticRecurrentCfg | Configuration for the PPO actor-critic networks with recurrent layers. |

| RslRlPpoAlgorithmCfgRslRlPpoAlgorithmCfg | Configuration for the PPO algorithm. |

| RslRlRNNModelCfgRslRlRNNModelCfg | Configuration for RNN model. |


```python
isaaclab_rl.rsl_rl.isaaclab_rl.rsl_rl.isaaclab_rl.rsl_rl.export_policy_as_jitexport_policy_as_jitexport_policy_as_jit((policypolicypolicy::: objectobjectobject, normalizernormalizernormalizer::: object | Noneobjectobject ||| NoneNone, pathpathpath::: strstrstr, filenamefilenamefilename==='policy.pt''policy.pt''policy.pt'))[source][source][source]
```

Export policy into a Torch JIT file.


**Parameters:**
 — policy – The policy torch module. normalizer – The empirical normalizer module. If None, Identity is used. path – The path to the saving directory. filename – The name of exported JIT file. Defaults to “policy.pt”.


```python
isaaclab_rl.rsl_rl.isaaclab_rl.rsl_rl.isaaclab_rl.rsl_rl.export_policy_as_onnxexport_policy_as_onnxexport_policy_as_onnx((policypolicypolicy::: objectobjectobject, pathpathpath::: strstrstr, normalizernormalizernormalizer::: object | Noneobjectobject ||| NoneNone === NoneNoneNone, filenamefilenamefilename==='policy.onnx''policy.onnx''policy.onnx', verboseverboseverbose===FalseFalseFalse))[source][source][source]
```

Export policy into a Torch ONNX file.


**Parameters:**
 — policy – The policy torch module. normalizer – The empirical normalizer module. If None, Identity is used. path – The path to the saving directory. filename – The name of exported ONNX file. Defaults to “policy.onnx”. verbose – Whether to print the model summary. Defaults to False.


```python
classclassclass isaaclab_rl.rsl_rl.isaaclab_rl.rsl_rl.isaaclab_rl.rsl_rl.RslRlRndCfgRslRlRndCfgRslRlRndCfg[source][source][source]
```

Bases: objectobject


Configuration for the Random Network Distillation (RND) module.


For more information, please check the work from [SKB+23SKB+23].


Classes:


WeightScheduleCfgWeightScheduleCfg Configuration for the weight schedule. LinearWeightScheduleCfgLinearWeightScheduleCfg Configuration for the linear weight schedule. StepWeightScheduleCfgStepWeightScheduleCfg Configuration for the step weight schedule.


Methods:


__init____init__([weight, weight_schedule, ...])


Attributes:


weightweight The weight for the RND reward (also known as intrinsic reward). weight_scheduleweight_schedule The weight schedule for the RND reward. reward_normalizationreward_normalization Whether to normalize the RND reward. state_normalizationstate_normalization Whether to normalize the RND state. learning_ratelearning_rate The learning rate for the RND module. num_outputsnum_outputs The number of outputs for the RND module. predictor_hidden_dimspredictor_hidden_dims The hidden dimensions for the RND predictor network. target_hidden_dimstarget_hidden_dims The hidden dimensions for the RND target network.


```python
classclassclass WeightScheduleCfgWeightScheduleCfgWeightScheduleCfg[source][source][source]
```

Bases: objectobject


Configuration for the weight schedule.


Attributes:


modemode The type of weight schedule.


Methods:


__init____init__([mode])


```python
modemodemode::: strstr
```

The type of weight schedule. Defaults to “constant”.


```python
__init____init____init__((mode: str = <factory>mode:mode: strstr == <factory><factory>)) → None→→ NoneNoneNone
```


```python
classclassclass LinearWeightScheduleCfgLinearWeightScheduleCfgLinearWeightScheduleCfg[source][source][source]
```

Bases: WeightScheduleCfgWeightScheduleCfg


Configuration for the linear weight schedule.


This schedule decays the weight linearly from the initial value to the final value between initial_stepinitial_step and before final_stepfinal_step.


Attributes:


modemode The type of weight schedule. final_valuefinal_value The final value of the weight parameter. initial_stepinitial_step The initial step of the weight schedule. final_stepfinal_step The final step of the weight schedule.


Methods:


__init____init__([mode, final_value, initial_step, ...])


```python
modemodemode::: strstr
```

The type of weight schedule. Defaults to “linear”.


```python
final_valuefinal_valuefinal_value::: floatfloat
```

The final value of the weight parameter.


```python
initial_stepinitial_stepinitial_step::: intint
```

The initial step of the weight schedule.


For steps before this step, the weight is the initial value specified in RslRlRndCfg.weightRslRlRndCfg.weight.


```python
final_stepfinal_stepfinal_step::: intint
```

The final step of the weight schedule.


For steps after this step, the weight is the final value specified in final_valuefinal_value.


```python
__init____init____init__((mode: str = <factory>mode:mode: strstr == <factory><factory>, final_value: float = <factory>final_value:final_value: floatfloat == <factory><factory>, initial_step: int = <factory>initial_step:initial_step: intint == <factory><factory>, final_step: int = <factory>final_step:final_step: intint == <factory><factory>)) → None→→ NoneNoneNone
```


```python
classclassclass StepWeightScheduleCfgStepWeightScheduleCfgStepWeightScheduleCfg[source][source][source]
```

Bases: WeightScheduleCfgWeightScheduleCfg


Configuration for the step weight schedule.


This schedule sets the weight to the value specified in final_valuefinal_value at step final_stepfinal_step.


Attributes:


modemode The type of weight schedule. final_stepfinal_step The final step of the weight schedule. final_valuefinal_value The final value of the weight parameter.


Methods:


__init____init__([mode, final_step, final_value])


```python
modemodemode::: strstr
```

The type of weight schedule. Defaults to “step”.


```python
final_stepfinal_stepfinal_step::: intint
```

The final step of the weight schedule.


For steps after this step, the weight is the value specified in final_valuefinal_value.


```python
final_valuefinal_valuefinal_value::: floatfloat
```

The final value of the weight parameter.


```python
__init____init____init__((mode: str = <factory>mode:mode: strstr == <factory><factory>, final_step: int = <factory>final_step:final_step: intint == <factory><factory>, final_value: float = <factory>final_value:final_value: floatfloat == <factory><factory>)) → None→→ NoneNoneNone
```


```python
__init____init____init__((weight: float = <factory>weight:weight: floatfloat == <factory><factory>, weight_schedule: ~isaaclab_rl.rsl_rl.rnd_cfg.RslRlRndCfg.WeightScheduleCfg | None = <factory>weight_schedule:weight_schedule: ~isaaclab_rl.rsl_rl.rnd_cfg.RslRlRndCfg.WeightScheduleCfg~isaaclab_rl.rsl_rl.rnd_cfg.RslRlRndCfg.WeightScheduleCfg || NoneNone == <factory><factory>, reward_normalization: bool = <factory>reward_normalization:reward_normalization: boolbool == <factory><factory>, state_normalization: bool = <factory>state_normalization:state_normalization: boolbool == <factory><factory>, learning_rate: float = <factory>learning_rate:learning_rate: floatfloat == <factory><factory>, num_outputs: int = <factory>num_outputs:num_outputs: intint == <factory><factory>, predictor_hidden_dims: list[int] = <factory>predictor_hidden_dims:predictor_hidden_dims: list[int]list[int] == <factory><factory>, target_hidden_dims: list[int] = <factory>target_hidden_dims:target_hidden_dims: list[int]list[int] == <factory><factory>)) → None→→ NoneNoneNone
```


```python
weightweightweight::: floatfloat
```

The weight for the RND reward (also known as intrinsic reward). Defaults to 0.0.


Similar to other reward terms, the RND reward is scaled by this weight.


```python
weight_scheduleweight_scheduleweight_schedule::: WeightScheduleCfgWeightScheduleCfg ||| NoneNone
```

The weight schedule for the RND reward. Defaults to None, which means the weight is constant.


```python
reward_normalizationreward_normalizationreward_normalization::: boolbool
```

Whether to normalize the RND reward. Defaults to False.


```python
state_normalizationstate_normalizationstate_normalization::: boolbool
```

Whether to normalize the RND state. Defaults to False.


```python
learning_ratelearning_ratelearning_rate::: floatfloat
```

The learning rate for the RND module. Defaults to 1e-3.


```python
num_outputsnum_outputsnum_outputs::: intint
```

The number of outputs for the RND module. Defaults to 1.


```python
predictor_hidden_dimspredictor_hidden_dimspredictor_hidden_dims::: listlist[[[intint]]]
```

The hidden dimensions for the RND predictor network. Defaults to [-1].


If the list contains -1, then the hidden dimensions are the same as the input dimensions.


```python
target_hidden_dimstarget_hidden_dimstarget_hidden_dims::: listlist[[[intint]]]
```

The hidden dimensions for the RND target network. Defaults to [-1].


If the list contains -1, then the hidden dimensions are the same as the input dimensions.


```python
classclassclass isaaclab_rl.rsl_rl.isaaclab_rl.rsl_rl.isaaclab_rl.rsl_rl.RslRlSymmetryCfgRslRlSymmetryCfgRslRlSymmetryCfg[source][source][source]
```

Bases: objectobject


Configuration for the symmetry-augmentation in the training.


When use_data_augmentation()use_data_augmentation() is True, the data_augmentation_func()data_augmentation_func() is used to generate augmented observations and actions. These are then used to train the model.


When use_mirror_loss()use_mirror_loss() is True, the mirror_loss_coeff()mirror_loss_coeff() is used to weight the symmetry-mirror loss. This loss is directly added to the agent’s loss function.


If both use_data_augmentation()use_data_augmentation() and use_mirror_loss()use_mirror_loss() are False, then no symmetry-based training is enabled. However, the data_augmentation_func()data_augmentation_func() is called to compute and log symmetry metrics. This is useful for performing ablations.


For more information, please check the work from [MRK+24MRK+24].


Attributes:


use_data_augmentationuse_data_augmentation Whether to use symmetry-based data augmentation. use_mirror_lossuse_mirror_loss Whether to use the symmetry-augmentation loss. data_augmentation_funcdata_augmentation_func The symmetry data augmentation function. mirror_loss_coeffmirror_loss_coeff The weight for the symmetry-mirror loss.


Methods:


__init____init__([use_data_augmentation, ...])


```python
use_data_augmentationuse_data_augmentationuse_data_augmentation::: boolbool
```

Whether to use symmetry-based data augmentation. Defaults to False.


```python
use_mirror_lossuse_mirror_lossuse_mirror_loss::: boolbool
```

Whether to use the symmetry-augmentation loss. Defaults to False.


```python
__init____init____init__((use_data_augmentation: bool = <factory>use_data_augmentation:use_data_augmentation: boolbool == <factory><factory>, use_mirror_loss: bool = <factory>use_mirror_loss:use_mirror_loss: boolbool == <factory><factory>, data_augmentation_func: callable = <factory>data_augmentation_func:data_augmentation_func: callablecallable == <factory><factory>, mirror_loss_coeff: float = <factory>mirror_loss_coeff:mirror_loss_coeff: floatfloat == <factory><factory>)) → None→→ NoneNoneNone
```


```python
data_augmentation_funcdata_augmentation_funcdata_augmentation_func::: callablecallable
```

The symmetry data augmentation function.


The function signature should be as follows:


**Parameters:**
 — env (VecEnv) – The environment object. This is used to access the environment’s properties. obs (tensordict.TensorDict | None) – The observation tensor dictionary. If None, the observation is not used. action (torch.Tensortorch.Tensor | None) – The action tensor. If None, the action is not used.


**Returns:**
 — A tuple containing the augmented observation dictionary and action tensors. The tensors can be None, if their respective inputs are None.


```python
mirror_loss_coeffmirror_loss_coeffmirror_loss_coeff::: floatfloat
```

The weight for the symmetry-mirror loss. Defaults to 0.0.


```python
classclassclass isaaclab_rl.rsl_rl.isaaclab_rl.rsl_rl.isaaclab_rl.rsl_rl.RslRlVecEnvWrapperRslRlVecEnvWrapperRslRlVecEnvWrapper[source][source][source]
```

Bases: VecEnv


Wraps around Isaac Lab environment for the RSL-RL library


> **Caution** This class must be the last wrapper in the wrapper chain. This is because the wrapper does not follow the gym.Wrapper interface. Any subsequent wrappers will need to be modified to work with this wrapper.


```python
Reference:
```

leggedrobotics/rsl_rlleggedrobotics/rsl_rl


Methods:


__init____init__(env[, clip_actions]) Initializes the wrapper. class_nameclass_name() Returns the class name of the wrapper. get_observationsget_observations() Returns the current observations of the environment.


Attributes:


cfgcfg Returns the configuration class instance of the environment. render_moderender_mode Returns the Env render_moderender_mode. observation_spaceobservation_space Returns the Env observation_spaceobservation_space. action_spaceaction_space Returns the Env action_spaceaction_space. unwrappedunwrapped Returns the base environment of the wrapper. episode_length_bufepisode_length_buf The episode length buffer.


```python
__init____init____init__((envenvenv::: ManagerBasedRLEnv | DirectRLEnvManagerBasedRLEnvManagerBasedRLEnv ||| DirectRLEnvDirectRLEnv, clip_actionsclip_actionsclip_actions::: float | Nonefloatfloat ||| NoneNone === NoneNoneNone))[source][source][source]
```

Initializes the wrapper.


> **Note** The wrapper calls reset() at the start since the RSL-RL runner does not call reset.


**Parameters:**
 — env – The environment to wrap around. clip_actions – The clipping value for actions. If None, then no clipping is done.


**Raises:**
 — ValueErrorValueError – When the environment is not an instance of ManagerBasedRLEnv or DirectRLEnv.


```python
propertypropertyproperty cfgcfgcfg::: objectobject
```

Returns the configuration class instance of the environment.


```python
propertypropertyproperty render_moderender_moderender_mode::: strstr ||| NoneNone
```

Returns the Env render_moderender_mode.


```python
propertypropertyproperty observation_spaceobservation_spaceobservation_space::: gymnasium.Spacegymnasium.Space
```

Returns the Env observation_spaceobservation_space.


```python
propertypropertyproperty action_spaceaction_spaceaction_space::: gymnasium.Spacegymnasium.Space
```

Returns the Env action_spaceaction_space.


```python
classmethodclassmethodclassmethod class_nameclass_nameclass_name(()) → str→→ strstrstr[source][source][source]
```

Returns the class name of the wrapper.


```python
propertypropertyproperty unwrappedunwrappedunwrapped::: ManagerBasedRLEnvManagerBasedRLEnv ||| DirectRLEnvDirectRLEnv
```

Returns the base environment of the wrapper.


This will be the bare gymnasium.Envgymnasium.Env environment, underneath all layers of wrappers.


```python
propertypropertyproperty episode_length_bufepisode_length_bufepisode_length_buf::: torch.Tensortorch.Tensor
```

The episode length buffer.


```python
get_observationsget_observationsget_observations(()) → tensordict.TensorDict→→ tensordict.TensorDicttensordict.TensorDicttensordict.TensorDict[source][source][source]
```

Returns the current observations of the environment.


```python
classclassclass isaaclab_rl.rsl_rl.isaaclab_rl.rsl_rl.isaaclab_rl.rsl_rl.RslRlBaseRunnerCfgRslRlBaseRunnerCfgRslRlBaseRunnerCfg[source][source][source]
```

Bases: objectobject


Base configuration of the runner.


Methods:


__init____init__([seed, device, num_steps_per_env, ...])


Attributes:


seedseed The seed for the experiment. devicedevice num_steps_per_envnum_steps_per_env The number of steps per environment per update. max_iterationsmax_iterations The maximum number of iterations. empirical_normalizationempirical_normalization This parameter is deprecated and will be removed in the future. obs_groupsobs_groups A mapping from observation groups to observation sets. clip_actionsclip_actions The clipping value for actions. check_for_nancheck_for_nan Whether to check for NaN values coming from the environment. save_intervalsave_interval The number of iterations between saves. experiment_nameexperiment_name The experiment name. run_namerun_name The run name. loggerlogger The logger to use. neptune_projectneptune_project The neptune project name. wandb_projectwandb_project The wandb project name. resumeresume Whether to resume a previous training. load_runload_run The run directory to load. load_checkpointload_checkpoint The checkpoint file to load.


```python
__init____init____init__((seed: int = <factory>seed:seed: intint == <factory><factory>, device: str = <factory>device:device: strstr == <factory><factory>, num_steps_per_env: int = <factory>num_steps_per_env:num_steps_per_env: intint == <factory><factory>, max_iterations: int = <factory>max_iterations:max_iterations: intint == <factory><factory>, empirical_normalization: bool = <factory>empirical_normalization:empirical_normalization: boolbool == <factory><factory>, obs_groups: dict[strobs_groups:obs_groups: dict[strdict[str, list[str]] = <factory>list[str]]list[str]] == <factory><factory>, clip_actions: float | None = <factory>clip_actions:clip_actions: floatfloat || NoneNone == <factory><factory>, check_for_nan: bool = <factory>check_for_nan:check_for_nan: boolbool == <factory><factory>, save_interval: int = <factory>save_interval:save_interval: intint == <factory><factory>, experiment_name: str = <factory>experiment_name:experiment_name: strstr == <factory><factory>, run_name: str = <factory>run_name:run_name: strstr == <factory><factory>, logger: ~typing.Literal['tensorboard'logger:logger: ~typing.Literal['tensorboard'~typing.Literal['tensorboard', 'neptune''neptune''neptune', 'wandb'] = <factory>'wandb']'wandb'] == <factory><factory>, neptune_project: str = <factory>neptune_project:neptune_project: strstr == <factory><factory>, wandb_project: str = <factory>wandb_project:wandb_project: strstr == <factory><factory>, resume: bool = <factory>resume:resume: boolbool == <factory><factory>, load_run: str = <factory>load_run:load_run: strstr == <factory><factory>, load_checkpoint: str = <factory>load_checkpoint:load_checkpoint: strstr == <factory><factory>)) → None→→ NoneNoneNone
```


```python
seedseedseed::: intint
```

The seed for the experiment. Defaults to 42.


```python
devicedevicedevice::: strstr
```


1.


**Type:**
 — The device for the rl-agent. Defaults to cuda


```python
num_steps_per_envnum_steps_per_envnum_steps_per_env::: intint
```

The number of steps per environment per update.


```python
max_iterationsmax_iterationsmax_iterations::: intint
```

The maximum number of iterations.


```python
empirical_normalizationempirical_normalizationempirical_normalization::: boolbool
```

This parameter is deprecated and will be removed in the future.


For rsl-rl < 4.0.0, use actor_obs_normalization and critic_obs_normalization of the policy instead. For rsl-rl >= 4.0.0, use obs_normalization of the model instead.


```python
obs_groupsobs_groupsobs_groups::: dictdict[[[strstr,,, listlist[[[strstr]]]]]]
```

A mapping from observation groups to observation sets.


The keys of the dictionary are predefined observation sets used by the underlying algorithm and values are lists of observation groups provided by the environment.


For instance, if the environment provides a dictionary of observations with groups “policy”, “images”, and “privileged”, these can be mapped to algorithmic observation sets as follows:


obs_groups = { "actor": ["policy", "images"], "critic": ["policy", "privileged"], }


This way, the actor will receive the “policy” and “images” observations, and the critic will receive the “policy” and “privileged” observations.


For more details, please check vec_env.py in the rsl_rl library.


```python
clip_actionsclip_actionsclip_actions::: floatfloat ||| NoneNone
```

The clipping value for actions. If None, then no clipping is done. Defaults to None.


> **Note** This clipping is performed inside the RslRlVecEnvWrapperRslRlVecEnvWrapper wrapper.


```python
check_for_nancheck_for_nancheck_for_nan::: boolbool
```

Whether to check for NaN values coming from the environment.


```python
save_intervalsave_intervalsave_interval::: intint
```

The number of iterations between saves.


```python
experiment_nameexperiment_nameexperiment_name::: strstr
```

The experiment name.


```python
run_namerun_namerun_name::: strstr
```

The run name. Defaults to empty string.


The name of the run directory is typically the time-stamp at execution. If the run name is not empty, then it is appended to the run directory’s name, i.e. the logging directory’s name will become {time-stamp}_{run_name}.


```python
loggerloggerlogger::: LiteralLiteral[[['tensorboard''tensorboard''tensorboard',,, 'neptune''neptune''neptune',,, 'wandb''wandb''wandb']]]
```

The logger to use. Defaults to tensorboard.


```python
neptune_projectneptune_projectneptune_project::: strstr
```

The neptune project name. Defaults to “isaaclab”.


```python
wandb_projectwandb_projectwandb_project::: strstr
```

The wandb project name. Defaults to “isaaclab”.


```python
resumeresumeresume::: boolbool
```

Whether to resume a previous training. Defaults to False.


This flag will be ignored for distillation.


```python
load_runload_runload_run::: strstr
```

The run directory to load. Defaults to “.*” (all).


If regex expression, the latest (alphabetical order) matching run will be loaded.


```python
load_checkpointload_checkpointload_checkpoint::: strstr
```

The checkpoint file to load. Defaults to "model_.*.pt" (all).


If regex expression, the latest (alphabetical order) matching file will be loaded.


```python
classclassclass isaaclab_rl.rsl_rl.isaaclab_rl.rsl_rl.isaaclab_rl.rsl_rl.RslRlCNNModelCfgRslRlCNNModelCfgRslRlCNNModelCfg[source][source][source]
```

Bases: RslRlMLPModelCfgRslRlMLPModelCfg


Configuration for CNN model.


Attributes:


class_nameclass_name The model class name. cnn_cfgcnn_cfg The configuration for the CNN(s). hidden_dimshidden_dims The hidden dimensions of the MLP network. activationactivation The activation function for the MLP network. obs_normalizationobs_normalization Whether to normalize the observation for the model. distribution_cfgdistribution_cfg The configuration for the output distribution. stochasticstochastic Whether the model output is stochastic. init_noise_stdinit_noise_std The initial noise standard deviation for the model. noise_std_typenoise_std_type The type of noise standard deviation for the model. state_dependent_stdstate_dependent_std Whether to use state-dependent standard deviation for the policy.


Classes:


CNNCfgCNNCfg CNNCfg(output_channels: 'tuple[int] | list[int]' = <factory>, kernel_size: 'int | tuple[int] | list[int]' = <factory>, stride: 'int | tuple[int] | list[int]' = <factory>, dilation: 'int | tuple[int] | list[int]' = <factory>, padding: "Literal['none', 'zeros', 'reflect', 'replicate', 'circular']" = <factory>, norm: "Literal['none', 'batch', 'layer'] | tuple[str] | list[str]" = <factory>, activation: 'str' = <factory>, max_pool: 'bool | tuple[bool] | list[bool]' = <factory>, global_pool: "Literal['none', 'max', 'avg']" = <factory>, flatten: 'bool' = <factory>)


Methods:


__init____init__([class_name, hidden_dims, ...])


```python
class_nameclass_nameclass_name::: strstr
```

The model class name. Defaults to CNNModel.


```python
classclassclass CNNCfgCNNCfgCNNCfg[source][source][source]
```

Bases: objectobject


CNNCfg(output_channels: ‘tuple[int] | list[int]’ = <factory>, kernel_size: ‘int | tuple[int] | list[int]’ = <factory>, stride: ‘int | tuple[int] | list[int]’ = <factory>, dilation: ‘int | tuple[int] | list[int]’ = <factory>, padding: “Literal[‘none’, ‘zeros’, ‘reflect’, ‘replicate’, ‘circular’]” = <factory>, norm: “Literal[‘none’, ‘batch’, ‘layer’] | tuple[str] | list[str]” = <factory>, activation: ‘str’ = <factory>, max_pool: ‘bool | tuple[bool] | list[bool]’ = <factory>, global_pool: “Literal[‘none’, ‘max’, ‘avg’]” = <factory>, flatten: ‘bool’ = <factory>)


Attributes:


output_channelsoutput_channels The number of output channels for each convolutional layer for the CNN. kernel_sizekernel_size The kernel size for the CNN. stridestride The stride for the CNN. dilationdilation The dilation for the CNN. paddingpadding The padding for the CNN. normnorm The normalization for the CNN. activationactivation The activation function for the CNN. max_poolmax_pool Whether to use max pooling for the CNN. global_poolglobal_pool The global pooling for the CNN. flattenflatten Whether to flatten the output of the CNN.


Methods:


__init____init__([output_channels, kernel_size, ...])


```python
output_channelsoutput_channelsoutput_channels::: tupletuple[[[intint]]] ||| listlist[[[intint]]]
```

The number of output channels for each convolutional layer for the CNN.


```python
kernel_sizekernel_sizekernel_size::: intint ||| tupletuple[[[intint]]] ||| listlist[[[intint]]]
```

The kernel size for the CNN.


```python
stridestridestride::: intint ||| tupletuple[[[intint]]] ||| listlist[[[intint]]]
```

The stride for the CNN. Defaults to 1.


```python
dilationdilationdilation::: intint ||| tupletuple[[[intint]]] ||| listlist[[[intint]]]
```

The dilation for the CNN. Defaults to 1.


```python
paddingpaddingpadding::: LiteralLiteral[[['none''none''none',,, 'zeros''zeros''zeros',,, 'reflect''reflect''reflect',,, 'replicate''replicate''replicate',,, 'circular''circular''circular']]]
```

The padding for the CNN. Defaults to none.


```python
normnormnorm::: LiteralLiteral[[['none''none''none',,, 'batch''batch''batch',,, 'layer''layer''layer']]] ||| tupletuple[[[strstr]]] ||| listlist[[[strstr]]]
```

The normalization for the CNN. Defaults to none.


```python
activationactivationactivation::: strstr
```

The activation function for the CNN.


```python
max_poolmax_poolmax_pool::: boolbool ||| tupletuple[[[boolbool]]] ||| listlist[[[boolbool]]]
```

Whether to use max pooling for the CNN. Defaults to False.


```python
global_poolglobal_poolglobal_pool::: LiteralLiteral[[['none''none''none',,, 'max''max''max',,, 'avg''avg''avg']]]
```

The global pooling for the CNN. Defaults to none.


```python
flattenflattenflatten::: boolbool
```

Whether to flatten the output of the CNN. Defaults to True.


```python
__init____init____init__((output_channels: tuple[int] | list[int] = <factory>output_channels:output_channels: tuple[int]tuple[int] || list[int]list[int] == <factory><factory>, kernel_size: int | tuple[int] | list[int] = <factory>kernel_size:kernel_size: intint || tuple[int]tuple[int] || list[int]list[int] == <factory><factory>, stride: int | tuple[int] | list[int] = <factory>stride:stride: intint || tuple[int]tuple[int] || list[int]list[int] == <factory><factory>, dilation: int | tuple[int] | list[int] = <factory>dilation:dilation: intint || tuple[int]tuple[int] || list[int]list[int] == <factory><factory>, padding: ~typing.Literal['none'padding:padding: ~typing.Literal['none'~typing.Literal['none', 'zeros''zeros''zeros', 'reflect''reflect''reflect', 'replicate''replicate''replicate', 'circular'] = <factory>'circular']'circular'] == <factory><factory>, norm: ~typing.Literal['none'norm:norm: ~typing.Literal['none'~typing.Literal['none', 'batch''batch''batch', 'layer'] | tuple[str] | list[str] = <factory>'layer']'layer'] || tuple[str]tuple[str] || list[str]list[str] == <factory><factory>, activation: str = <factory>activation:activation: strstr == <factory><factory>, max_pool: bool | tuple[bool] | list[bool] = <factory>max_pool:max_pool: boolbool || tuple[bool]tuple[bool] || list[bool]list[bool] == <factory><factory>, global_pool: ~typing.Literal['none'global_pool:global_pool: ~typing.Literal['none'~typing.Literal['none', 'max''max''max', 'avg'] = <factory>'avg']'avg'] == <factory><factory>, flatten: bool = <factory>flatten:flatten: boolbool == <factory><factory>)) → None→→ NoneNoneNone
```


```python
cnn_cfgcnn_cfgcnn_cfg::: CNNCfgCNNCfg
```

The configuration for the CNN(s).


```python
__init____init____init__((class_name: str = <factory>class_name:class_name: strstr == <factory><factory>, hidden_dims: list[int] = <factory>hidden_dims:hidden_dims: list[int]list[int] == <factory><factory>, activation: str = <factory>activation:activation: strstr == <factory><factory>, obs_normalization: bool = <factory>obs_normalization:obs_normalization: boolbool == <factory><factory>, distribution_cfg: DistributionCfg | None = <factory>distribution_cfg:distribution_cfg: DistributionCfgDistributionCfg || NoneNone == <factory><factory>, stochastic: bool = <factory>stochastic:stochastic: boolbool == <factory><factory>, init_noise_std: float = <factory>init_noise_std:init_noise_std: floatfloat == <factory><factory>, noise_std_type: Literal['scalar'noise_std_type:noise_std_type: Literal['scalar'Literal['scalar', 'log'] = <factory>'log']'log'] == <factory><factory>, state_dependent_std: bool = <factory>state_dependent_std:state_dependent_std: boolbool == <factory><factory>, cnn_cfg: CNNCfg = <factory>cnn_cfg:cnn_cfg: CNNCfgCNNCfg == <factory><factory>)) → None→→ NoneNoneNone
```


```python
hidden_dimshidden_dimshidden_dims::: listlist[[[intint]]]
```

The hidden dimensions of the MLP network.


```python
activationactivationactivation::: strstr
```

The activation function for the MLP network.


```python
obs_normalizationobs_normalizationobs_normalization::: boolbool
```

Whether to normalize the observation for the model. Defaults to False.


```python
distribution_cfgdistribution_cfgdistribution_cfg::: DistributionCfgDistributionCfg ||| NoneNone
```

The configuration for the output distribution. Defaults to None, in which case no distribution is used.


```python
stochasticstochasticstochastic::: boolbool
```

Whether the model output is stochastic.


For rsl-rl >= 5.0.0, this configuration is is deprecated. Please use distribution_cfg instead and set it to None for deterministic output or to a valid configuration class, e.g., GaussianDistributionCfg for stochastic output.


```python
init_noise_stdinit_noise_stdinit_noise_std::: floatfloat
```

The initial noise standard deviation for the model.


For rsl-rl >= 5.0.0, this configuration is is deprecated. Please use distribution_cfg instead and use the init_std field of the distribution configuration to specify the initial noise standard deviation.


```python
noise_std_typenoise_std_typenoise_std_type::: LiteralLiteral[[['scalar''scalar''scalar',,, 'log''log''log']]]
```

The type of noise standard deviation for the model. Defaults to scalar.


For rsl-rl >= 5.0.0, this configuration is is deprecated. Please use distribution_cfg instead and use the std_type field of the distribution configuration to specify the type of noise standard deviation.


```python
state_dependent_stdstate_dependent_stdstate_dependent_std::: boolbool
```

Whether to use state-dependent standard deviation for the policy. Defaults to False.


For rsl-rl >= 5.0.0, this configuration is is deprecated. Please use distribution_cfg instead and use the HeteroscedasticGaussianDistributionCfg if state-dependent standard deviation is desired.


```python
classclassclass isaaclab_rl.rsl_rl.isaaclab_rl.rsl_rl.isaaclab_rl.rsl_rl.RslRlDistillationAlgorithmCfgRslRlDistillationAlgorithmCfgRslRlDistillationAlgorithmCfg[source][source][source]
```

Bases: objectobject


Configuration for the distillation algorithm.


Attributes:


class_nameclass_name The algorithm class name. num_learning_epochsnum_learning_epochs The number of updates performed with each sample. learning_ratelearning_rate The learning rate for the student policy. gradient_lengthgradient_length The number of environment steps the gradient flows back. max_grad_normmax_grad_norm The maximum norm the gradient is clipped to. optimizeroptimizer The optimizer to use for the student policy. loss_typeloss_type The loss type to use for the student policy.


Methods:


__init____init__([class_name, num_learning_epochs, ...])


```python
class_nameclass_nameclass_name::: strstr
```

The algorithm class name. Defaults to Distillation.


```python
num_learning_epochsnum_learning_epochsnum_learning_epochs::: intint
```

The number of updates performed with each sample.


```python
learning_ratelearning_ratelearning_rate::: floatfloat
```

The learning rate for the student policy.


```python
gradient_lengthgradient_lengthgradient_length::: intint
```

The number of environment steps the gradient flows back.


```python
max_grad_normmax_grad_normmax_grad_norm::: NoneNone ||| floatfloat
```

The maximum norm the gradient is clipped to. Defaults to None.


```python
optimizeroptimizeroptimizer::: LiteralLiteral[[['adam''adam''adam',,, 'adamw''adamw''adamw',,, 'sgd''sgd''sgd',,, 'rmsprop''rmsprop''rmsprop']]]
```

The optimizer to use for the student policy. Defaults to adam.


```python
loss_typeloss_typeloss_type::: LiteralLiteral[[['mse''mse''mse',,, 'huber''huber''huber']]]
```

The loss type to use for the student policy. Defaults to mse.


```python
__init____init____init__((class_name: str = <factory>class_name:class_name: strstr == <factory><factory>, num_learning_epochs: int = <factory>num_learning_epochs:num_learning_epochs: intint == <factory><factory>, learning_rate: float = <factory>learning_rate:learning_rate: floatfloat == <factory><factory>, gradient_length: int = <factory>gradient_length:gradient_length: intint == <factory><factory>, max_grad_norm: None | float = <factory>max_grad_norm:max_grad_norm: NoneNone || floatfloat == <factory><factory>, optimizer: ~typing.Literal['adam'optimizer:optimizer: ~typing.Literal['adam'~typing.Literal['adam', 'adamw''adamw''adamw', 'sgd''sgd''sgd', 'rmsprop'] = <factory>'rmsprop']'rmsprop'] == <factory><factory>, loss_type: ~typing.Literal['mse'loss_type:loss_type: ~typing.Literal['mse'~typing.Literal['mse', 'huber'] = <factory>'huber']'huber'] == <factory><factory>)) → None→→ NoneNoneNone
```


```python
classclassclass isaaclab_rl.rsl_rl.isaaclab_rl.rsl_rl.isaaclab_rl.rsl_rl.RslRlDistillationRunnerCfgRslRlDistillationRunnerCfgRslRlDistillationRunnerCfg[source][source][source]
```

Bases: RslRlBaseRunnerCfgRslRlBaseRunnerCfg


Configuration of the runner for distillation algorithms.


Attributes:


class_nameclass_name The runner class name. studentstudent The student configuration. teacherteacher The teacher configuration. algorithmalgorithm The algorithm configuration. policypolicy The policy configuration. seedseed The seed for the experiment. devicedevice num_steps_per_envnum_steps_per_env The number of steps per environment per update. max_iterationsmax_iterations The maximum number of iterations. empirical_normalizationempirical_normalization This parameter is deprecated and will be removed in the future. obs_groupsobs_groups A mapping from observation groups to observation sets. clip_actionsclip_actions The clipping value for actions. check_for_nancheck_for_nan Whether to check for NaN values coming from the environment. save_intervalsave_interval The number of iterations between saves. experiment_nameexperiment_name The experiment name. run_namerun_name The run name. loggerlogger The logger to use. neptune_projectneptune_project The neptune project name. wandb_projectwandb_project The wandb project name. resumeresume Whether to resume a previous training. load_runload_run The run directory to load. load_checkpointload_checkpoint The checkpoint file to load.


Methods:


__init____init__([seed, device, num_steps_per_env, ...])


```python
class_nameclass_nameclass_name::: strstr
```

The runner class name. Defaults to DistillationRunner.


```python
studentstudentstudent::: RslRlMLPModelCfgRslRlMLPModelCfg
```

The student configuration.


```python
teacherteacherteacher::: RslRlMLPModelCfgRslRlMLPModelCfg
```

The teacher configuration.


```python
algorithmalgorithmalgorithm::: RslRlDistillationAlgorithmCfgRslRlDistillationAlgorithmCfg
```

The algorithm configuration.


```python
policypolicypolicy::: RslRlDistillationStudentTeacherCfgRslRlDistillationStudentTeacherCfg
```

The policy configuration.


For rsl-rl >= 4.0.0, this configuration is deprecated. Please use student and teacher model configurations instead.


```python
__init____init____init__((seed: int = <factory>seed:seed: intint == <factory><factory>, device: str = <factory>device:device: strstr == <factory><factory>, num_steps_per_env: int = <factory>num_steps_per_env:num_steps_per_env: intint == <factory><factory>, max_iterations: int = <factory>max_iterations:max_iterations: intint == <factory><factory>, empirical_normalization: bool = <factory>empirical_normalization:empirical_normalization: boolbool == <factory><factory>, obs_groups: dict[strobs_groups:obs_groups: dict[strdict[str, list[str]] = <factory>list[str]]list[str]] == <factory><factory>, clip_actions: float | None = <factory>clip_actions:clip_actions: floatfloat || NoneNone == <factory><factory>, check_for_nan: bool = <factory>check_for_nan:check_for_nan: boolbool == <factory><factory>, save_interval: int = <factory>save_interval:save_interval: intint == <factory><factory>, experiment_name: str = <factory>experiment_name:experiment_name: strstr == <factory><factory>, run_name: str = <factory>run_name:run_name: strstr == <factory><factory>, logger: ~typing.Literal['tensorboard'logger:logger: ~typing.Literal['tensorboard'~typing.Literal['tensorboard', 'neptune''neptune''neptune', 'wandb'] = <factory>'wandb']'wandb'] == <factory><factory>, neptune_project: str = <factory>neptune_project:neptune_project: strstr == <factory><factory>, wandb_project: str = <factory>wandb_project:wandb_project: strstr == <factory><factory>, resume: bool = <factory>resume:resume: boolbool == <factory><factory>, load_run: str = <factory>load_run:load_run: strstr == <factory><factory>, load_checkpoint: str = <factory>load_checkpoint:load_checkpoint: strstr == <factory><factory>, class_name: str = <factory>class_name:class_name: strstr == <factory><factory>, student: ~isaaclab_rl.rsl_rl.rl_cfg.RslRlMLPModelCfg = <factory>student:student: ~isaaclab_rl.rsl_rl.rl_cfg.RslRlMLPModelCfg~isaaclab_rl.rsl_rl.rl_cfg.RslRlMLPModelCfg == <factory><factory>, teacher: ~isaaclab_rl.rsl_rl.rl_cfg.RslRlMLPModelCfg = <factory>teacher:teacher: ~isaaclab_rl.rsl_rl.rl_cfg.RslRlMLPModelCfg~isaaclab_rl.rsl_rl.rl_cfg.RslRlMLPModelCfg == <factory><factory>, algorithm: ~isaaclab_rl.rsl_rl.distillation_cfg.RslRlDistillationAlgorithmCfg = <factory>algorithm:algorithm: ~isaaclab_rl.rsl_rl.distillation_cfg.RslRlDistillationAlgorithmCfg~isaaclab_rl.rsl_rl.distillation_cfg.RslRlDistillationAlgorithmCfg == <factory><factory>, policy: ~isaaclab_rl.rsl_rl.distillation_cfg.RslRlDistillationStudentTeacherCfg = <factory>policy:policy: ~isaaclab_rl.rsl_rl.distillation_cfg.RslRlDistillationStudentTeacherCfg~isaaclab_rl.rsl_rl.distillation_cfg.RslRlDistillationStudentTeacherCfg == <factory><factory>)) → None→→ NoneNoneNone
```


```python
seedseedseed::: intint
```

The seed for the experiment. Defaults to 42.


```python
devicedevicedevice::: strstr
```


1.


**Type:**
 — The device for the rl-agent. Defaults to cuda


```python
num_steps_per_envnum_steps_per_envnum_steps_per_env::: intint
```

The number of steps per environment per update.


```python
max_iterationsmax_iterationsmax_iterations::: intint
```

The maximum number of iterations.


```python
empirical_normalizationempirical_normalizationempirical_normalization::: boolbool
```

This parameter is deprecated and will be removed in the future.


For rsl-rl < 4.0.0, use actor_obs_normalization and critic_obs_normalization of the policy instead. For rsl-rl >= 4.0.0, use obs_normalization of the model instead.


```python
obs_groupsobs_groupsobs_groups::: dictdict[[[strstr,,, listlist[[[strstr]]]]]]
```

A mapping from observation groups to observation sets.


The keys of the dictionary are predefined observation sets used by the underlying algorithm and values are lists of observation groups provided by the environment.


For instance, if the environment provides a dictionary of observations with groups “policy”, “images”, and “privileged”, these can be mapped to algorithmic observation sets as follows:


obs_groups = { "actor": ["policy", "images"], "critic": ["policy", "privileged"], }


This way, the actor will receive the “policy” and “images” observations, and the critic will receive the “policy” and “privileged” observations.


For more details, please check vec_env.py in the rsl_rl library.


```python
clip_actionsclip_actionsclip_actions::: floatfloat ||| NoneNone
```

The clipping value for actions. If None, then no clipping is done. Defaults to None.


> **Note** This clipping is performed inside the RslRlVecEnvWrapperRslRlVecEnvWrapper wrapper.


```python
check_for_nancheck_for_nancheck_for_nan::: boolbool
```

Whether to check for NaN values coming from the environment.


```python
save_intervalsave_intervalsave_interval::: intint
```

The number of iterations between saves.


```python
experiment_nameexperiment_nameexperiment_name::: strstr
```

The experiment name.


```python
run_namerun_namerun_name::: strstr
```

The run name. Defaults to empty string.


The name of the run directory is typically the time-stamp at execution. If the run name is not empty, then it is appended to the run directory’s name, i.e. the logging directory’s name will become {time-stamp}_{run_name}.


```python
loggerloggerlogger::: LiteralLiteral[[['tensorboard''tensorboard''tensorboard',,, 'neptune''neptune''neptune',,, 'wandb''wandb''wandb']]]
```

The logger to use. Defaults to tensorboard.


```python
neptune_projectneptune_projectneptune_project::: strstr
```

The neptune project name. Defaults to “isaaclab”.


```python
wandb_projectwandb_projectwandb_project::: strstr
```

The wandb project name. Defaults to “isaaclab”.


```python
resumeresumeresume::: boolbool
```

Whether to resume a previous training. Defaults to False.


This flag will be ignored for distillation.


```python
load_runload_runload_run::: strstr
```

The run directory to load. Defaults to “.*” (all).


If regex expression, the latest (alphabetical order) matching run will be loaded.


```python
load_checkpointload_checkpointload_checkpoint::: strstr
```

The checkpoint file to load. Defaults to "model_.*.pt" (all).


If regex expression, the latest (alphabetical order) matching file will be loaded.


```python
classclassclass isaaclab_rl.rsl_rl.isaaclab_rl.rsl_rl.isaaclab_rl.rsl_rl.RslRlDistillationStudentTeacherCfgRslRlDistillationStudentTeacherCfgRslRlDistillationStudentTeacherCfg[source][source][source]
```

Bases: objectobject


Configuration for the distillation student-teacher networks.


For rsl-rl >= 4.0.0, this configuration is deprecated. Please use RslRlMLPModelCfg instead.


Attributes:


class_nameclass_name The policy class name. init_noise_stdinit_noise_std The initial noise standard deviation for the student policy. noise_std_typenoise_std_type The type of noise standard deviation for the policy. student_obs_normalizationstudent_obs_normalization Whether to normalize the observation for the student network. teacher_obs_normalizationteacher_obs_normalization Whether to normalize the observation for the teacher network. student_hidden_dimsstudent_hidden_dims The hidden dimensions of the student network. teacher_hidden_dimsteacher_hidden_dims The hidden dimensions of the teacher network. activationactivation The activation function for the student and teacher networks.


Methods:


__init____init__([class_name, init_noise_std, ...])


```python
class_nameclass_nameclass_name::: strstr
```

The policy class name. Defaults to StudentTeacher.


```python
__init____init____init__((class_name: str = <factory>class_name:class_name: strstr == <factory><factory>, init_noise_std: float = <factory>init_noise_std:init_noise_std: floatfloat == <factory><factory>, noise_std_type: ~typing.Literal['scalar'noise_std_type:noise_std_type: ~typing.Literal['scalar'~typing.Literal['scalar', 'log'] = <factory>'log']'log'] == <factory><factory>, student_obs_normalization: bool = <factory>student_obs_normalization:student_obs_normalization: boolbool == <factory><factory>, teacher_obs_normalization: bool = <factory>teacher_obs_normalization:teacher_obs_normalization: boolbool == <factory><factory>, student_hidden_dims: list[int] = <factory>student_hidden_dims:student_hidden_dims: list[int]list[int] == <factory><factory>, teacher_hidden_dims: list[int] = <factory>teacher_hidden_dims:teacher_hidden_dims: list[int]list[int] == <factory><factory>, activation: str = <factory>activation:activation: strstr == <factory><factory>)) → None→→ NoneNoneNone
```


```python
init_noise_stdinit_noise_stdinit_noise_std::: floatfloat
```

The initial noise standard deviation for the student policy.


```python
noise_std_typenoise_std_typenoise_std_type::: LiteralLiteral[[['scalar''scalar''scalar',,, 'log''log''log']]]
```

The type of noise standard deviation for the policy. Defaults to scalar.


```python
student_obs_normalizationstudent_obs_normalizationstudent_obs_normalization::: boolbool
```

Whether to normalize the observation for the student network.


```python
teacher_obs_normalizationteacher_obs_normalizationteacher_obs_normalization::: boolbool
```

Whether to normalize the observation for the teacher network.


```python
student_hidden_dimsstudent_hidden_dimsstudent_hidden_dims::: listlist[[[intint]]]
```

The hidden dimensions of the student network.


```python
teacher_hidden_dimsteacher_hidden_dimsteacher_hidden_dims::: listlist[[[intint]]]
```

The hidden dimensions of the teacher network.


```python
activationactivationactivation::: strstr
```

The activation function for the student and teacher networks.


```python
classclassclass isaaclab_rl.rsl_rl.isaaclab_rl.rsl_rl.isaaclab_rl.rsl_rl.RslRlDistillationStudentTeacherRecurrentCfgRslRlDistillationStudentTeacherRecurrentCfgRslRlDistillationStudentTeacherRecurrentCfg[source][source][source]
```

Bases: RslRlDistillationStudentTeacherCfgRslRlDistillationStudentTeacherCfg


Configuration for the distillation student-teacher recurrent networks.


For rsl-rl >= 4.0.0, this configuration is deprecated. Please use RslRlRNNModelCfg instead.


Methods:


__init____init__([class_name, init_noise_std, ...])


Attributes:


init_noise_stdinit_noise_std The initial noise standard deviation for the student policy. noise_std_typenoise_std_type The type of noise standard deviation for the policy. student_obs_normalizationstudent_obs_normalization Whether to normalize the observation for the student network. teacher_obs_normalizationteacher_obs_normalization Whether to normalize the observation for the teacher network. student_hidden_dimsstudent_hidden_dims The hidden dimensions of the student network. teacher_hidden_dimsteacher_hidden_dims The hidden dimensions of the teacher network. activationactivation The activation function for the student and teacher networks. class_nameclass_name The policy class name. rnn_typernn_type The type of the RNN network. rnn_hidden_dimrnn_hidden_dim The hidden dimension of the RNN network. rnn_num_layersrnn_num_layers The number of layers of the RNN network. teacher_recurrentteacher_recurrent Whether the teacher network is recurrent too.


```python
__init____init____init__((class_name: str = <factory>class_name:class_name: strstr == <factory><factory>, init_noise_std: float = <factory>init_noise_std:init_noise_std: floatfloat == <factory><factory>, noise_std_type: ~typing.Literal['scalar'noise_std_type:noise_std_type: ~typing.Literal['scalar'~typing.Literal['scalar', 'log'] = <factory>'log']'log'] == <factory><factory>, student_obs_normalization: bool = <factory>student_obs_normalization:student_obs_normalization: boolbool == <factory><factory>, teacher_obs_normalization: bool = <factory>teacher_obs_normalization:teacher_obs_normalization: boolbool == <factory><factory>, student_hidden_dims: list[int] = <factory>student_hidden_dims:student_hidden_dims: list[int]list[int] == <factory><factory>, teacher_hidden_dims: list[int] = <factory>teacher_hidden_dims:teacher_hidden_dims: list[int]list[int] == <factory><factory>, activation: str = <factory>activation:activation: strstr == <factory><factory>, rnn_type: str = <factory>rnn_type:rnn_type: strstr == <factory><factory>, rnn_hidden_dim: int = <factory>rnn_hidden_dim:rnn_hidden_dim: intint == <factory><factory>, rnn_num_layers: int = <factory>rnn_num_layers:rnn_num_layers: intint == <factory><factory>, teacher_recurrent: bool = <factory>teacher_recurrent:teacher_recurrent: boolbool == <factory><factory>)) → None→→ NoneNoneNone
```


```python
init_noise_stdinit_noise_stdinit_noise_std::: floatfloat
```

The initial noise standard deviation for the student policy.


```python
noise_std_typenoise_std_typenoise_std_type::: LiteralLiteral[[['scalar''scalar''scalar',,, 'log''log''log']]]
```

The type of noise standard deviation for the policy. Defaults to scalar.


```python
student_obs_normalizationstudent_obs_normalizationstudent_obs_normalization::: boolbool
```

Whether to normalize the observation for the student network.


```python
teacher_obs_normalizationteacher_obs_normalizationteacher_obs_normalization::: boolbool
```

Whether to normalize the observation for the teacher network.


```python
student_hidden_dimsstudent_hidden_dimsstudent_hidden_dims::: listlist[[[intint]]]
```

The hidden dimensions of the student network.


```python
teacher_hidden_dimsteacher_hidden_dimsteacher_hidden_dims::: listlist[[[intint]]]
```

The hidden dimensions of the teacher network.


```python
activationactivationactivation::: strstr
```

The activation function for the student and teacher networks.


```python
class_nameclass_nameclass_name::: strstr
```

The policy class name. Defaults to StudentTeacherRecurrent.


```python
rnn_typernn_typernn_type::: strstr
```

The type of the RNN network. Either “lstm” or “gru”.


```python
rnn_hidden_dimrnn_hidden_dimrnn_hidden_dim::: intint
```

The hidden dimension of the RNN network.


```python
rnn_num_layersrnn_num_layersrnn_num_layers::: intint
```

The number of layers of the RNN network.


```python
teacher_recurrentteacher_recurrentteacher_recurrent::: boolbool
```

Whether the teacher network is recurrent too.


```python
classclassclass isaaclab_rl.rsl_rl.isaaclab_rl.rsl_rl.isaaclab_rl.rsl_rl.RslRlMLPModelCfgRslRlMLPModelCfgRslRlMLPModelCfg[source][source][source]
```

Bases: objectobject


Configuration for the MLP model.


Attributes:


class_nameclass_name The model class name. hidden_dimshidden_dims The hidden dimensions of the MLP network. activationactivation The activation function for the MLP network. obs_normalizationobs_normalization Whether to normalize the observation for the model. distribution_cfgdistribution_cfg The configuration for the output distribution. stochasticstochastic Whether the model output is stochastic. init_noise_stdinit_noise_std The initial noise standard deviation for the model. noise_std_typenoise_std_type The type of noise standard deviation for the model. state_dependent_stdstate_dependent_std Whether to use state-dependent standard deviation for the policy.


Classes:


DistributionCfgDistributionCfg Configuration for the output distribution. GaussianDistributionCfgGaussianDistributionCfg Configuration for the Gaussian output distribution. HeteroscedasticGaussianDistributionCfgHeteroscedasticGaussianDistributionCfg Configuration for the heteroscedastic Gaussian output distribution.


Methods:


__init____init__([class_name, hidden_dims, ...])


```python
class_nameclass_nameclass_name::: strstr
```

The model class name. Defaults to MLPModel.


```python
hidden_dimshidden_dimshidden_dims::: listlist[[[intint]]]
```

The hidden dimensions of the MLP network.


```python
activationactivationactivation::: strstr
```

The activation function for the MLP network.


```python
obs_normalizationobs_normalizationobs_normalization::: boolbool
```

Whether to normalize the observation for the model. Defaults to False.


```python
distribution_cfgdistribution_cfgdistribution_cfg::: DistributionCfgDistributionCfg ||| NoneNone
```

The configuration for the output distribution. Defaults to None, in which case no distribution is used.


```python
classclassclass DistributionCfgDistributionCfgDistributionCfg[source][source][source]
```

Bases: objectobject


Configuration for the output distribution.


Attributes:


class_nameclass_name The distribution class name.


Methods:


__init____init__([class_name])


```python
class_nameclass_nameclass_name::: strstr
```

The distribution class name.


```python
__init____init____init__((class_name: str = <factory>class_name:class_name: strstr == <factory><factory>)) → None→→ NoneNoneNone
```


```python
classclassclass GaussianDistributionCfgGaussianDistributionCfgGaussianDistributionCfg[source][source][source]
```

Bases: DistributionCfgDistributionCfg


Configuration for the Gaussian output distribution.


Attributes:


class_nameclass_name The distribution class name. init_stdinit_std The initial standard deviation of the output distribution. std_typestd_type The parameterization type of the output distribution's standard deviation.


Methods:


__init____init__([class_name, init_std, std_type])


```python
class_nameclass_nameclass_name::: strstr
```

The distribution class name. Default is GaussianDistribution.


```python
init_stdinit_stdinit_std::: floatfloat
```

The initial standard deviation of the output distribution.


```python
std_typestd_typestd_type::: LiteralLiteral[[['scalar''scalar''scalar',,, 'log''log''log']]]
```

The parameterization type of the output distribution’s standard deviation. Default is scalar.


```python
__init____init____init__((class_name: str = <factory>class_name:class_name: strstr == <factory><factory>, init_std: float = <factory>init_std:init_std: floatfloat == <factory><factory>, std_type: ~typing.Literal['scalar'std_type:std_type: ~typing.Literal['scalar'~typing.Literal['scalar', 'log'] = <factory>'log']'log'] == <factory><factory>)) → None→→ NoneNoneNone
```


```python
classclassclass HeteroscedasticGaussianDistributionCfgHeteroscedasticGaussianDistributionCfgHeteroscedasticGaussianDistributionCfg[source][source][source]
```

Bases: GaussianDistributionCfgGaussianDistributionCfg


Configuration for the heteroscedastic Gaussian output distribution.


Attributes:


class_nameclass_name The distribution class name. init_stdinit_std The initial standard deviation of the output distribution. std_typestd_type The parameterization type of the output distribution's standard deviation.


Methods:


__init____init__([class_name, init_std, std_type])


```python
class_nameclass_nameclass_name::: strstr
```

The distribution class name. Default is HeteroscedasticGaussianDistribution.


```python
__init____init____init__((class_name: str = <factory>class_name:class_name: strstr == <factory><factory>, init_std: float = <factory>init_std:init_std: floatfloat == <factory><factory>, std_type: ~typing.Literal['scalar'std_type:std_type: ~typing.Literal['scalar'~typing.Literal['scalar', 'log'] = <factory>'log']'log'] == <factory><factory>)) → None→→ NoneNoneNone
```


```python
init_stdinit_stdinit_std::: floatfloat
```

The initial standard deviation of the output distribution.


```python
std_typestd_typestd_type::: LiteralLiteral[[['scalar''scalar''scalar',,, 'log''log''log']]]
```

The parameterization type of the output distribution’s standard deviation. Default is scalar.


```python
stochasticstochasticstochastic::: boolbool
```

Whether the model output is stochastic.


For rsl-rl >= 5.0.0, this configuration is is deprecated. Please use distribution_cfg instead and set it to None for deterministic output or to a valid configuration class, e.g., GaussianDistributionCfg for stochastic output.


```python
init_noise_stdinit_noise_stdinit_noise_std::: floatfloat
```

The initial noise standard deviation for the model.


For rsl-rl >= 5.0.0, this configuration is is deprecated. Please use distribution_cfg instead and use the init_std field of the distribution configuration to specify the initial noise standard deviation.


```python
noise_std_typenoise_std_typenoise_std_type::: LiteralLiteral[[['scalar''scalar''scalar',,, 'log''log''log']]]
```

The type of noise standard deviation for the model. Defaults to scalar.


For rsl-rl >= 5.0.0, this configuration is is deprecated. Please use distribution_cfg instead and use the std_type field of the distribution configuration to specify the type of noise standard deviation.


```python
state_dependent_stdstate_dependent_stdstate_dependent_std::: boolbool
```

Whether to use state-dependent standard deviation for the policy. Defaults to False.


For rsl-rl >= 5.0.0, this configuration is is deprecated. Please use distribution_cfg instead and use the HeteroscedasticGaussianDistributionCfg if state-dependent standard deviation is desired.


```python
__init____init____init__((class_name: str = <factory>class_name:class_name: strstr == <factory><factory>, hidden_dims: list[int] = <factory>hidden_dims:hidden_dims: list[int]list[int] == <factory><factory>, activation: str = <factory>activation:activation: strstr == <factory><factory>, obs_normalization: bool = <factory>obs_normalization:obs_normalization: boolbool == <factory><factory>, distribution_cfg: DistributionCfg | None = <factory>distribution_cfg:distribution_cfg: DistributionCfgDistributionCfg || NoneNone == <factory><factory>, stochastic: bool = <factory>stochastic:stochastic: boolbool == <factory><factory>, init_noise_std: float = <factory>init_noise_std:init_noise_std: floatfloat == <factory><factory>, noise_std_type: Literal['scalar'noise_std_type:noise_std_type: Literal['scalar'Literal['scalar', 'log'] = <factory>'log']'log'] == <factory><factory>, state_dependent_std: bool = <factory>state_dependent_std:state_dependent_std: boolbool == <factory><factory>)) → None→→ NoneNoneNone
```


```python
classclassclass isaaclab_rl.rsl_rl.isaaclab_rl.rsl_rl.isaaclab_rl.rsl_rl.RslRlOnPolicyRunnerCfgRslRlOnPolicyRunnerCfgRslRlOnPolicyRunnerCfg[source][source][source]
```

Bases: RslRlBaseRunnerCfgRslRlBaseRunnerCfg


Configuration of the runner for on-policy algorithms.


Methods:


__init____init__([seed, device, num_steps_per_env, ...])


Attributes:


seedseed The seed for the experiment. devicedevice num_steps_per_envnum_steps_per_env The number of steps per environment per update. max_iterationsmax_iterations The maximum number of iterations. empirical_normalizationempirical_normalization This parameter is deprecated and will be removed in the future. obs_groupsobs_groups A mapping from observation groups to observation sets. clip_actionsclip_actions The clipping value for actions. check_for_nancheck_for_nan Whether to check for NaN values coming from the environment. save_intervalsave_interval The number of iterations between saves. experiment_nameexperiment_name The experiment name. run_namerun_name The run name. loggerlogger The logger to use. neptune_projectneptune_project The neptune project name. wandb_projectwandb_project The wandb project name. resumeresume Whether to resume a previous training. load_runload_run The run directory to load. load_checkpointload_checkpoint The checkpoint file to load. class_nameclass_name The runner class name. actoractor The actor configuration. criticcritic The critic configuration. algorithmalgorithm The algorithm configuration. policypolicy The policy configuration.


```python
__init____init____init__((seed: int = <factory>seed:seed: intint == <factory><factory>, device: str = <factory>device:device: strstr == <factory><factory>, num_steps_per_env: int = <factory>num_steps_per_env:num_steps_per_env: intint == <factory><factory>, max_iterations: int = <factory>max_iterations:max_iterations: intint == <factory><factory>, empirical_normalization: bool = <factory>empirical_normalization:empirical_normalization: boolbool == <factory><factory>, obs_groups: dict[strobs_groups:obs_groups: dict[strdict[str, list[str]] = <factory>list[str]]list[str]] == <factory><factory>, clip_actions: float | None = <factory>clip_actions:clip_actions: floatfloat || NoneNone == <factory><factory>, check_for_nan: bool = <factory>check_for_nan:check_for_nan: boolbool == <factory><factory>, save_interval: int = <factory>save_interval:save_interval: intint == <factory><factory>, experiment_name: str = <factory>experiment_name:experiment_name: strstr == <factory><factory>, run_name: str = <factory>run_name:run_name: strstr == <factory><factory>, logger: ~typing.Literal['tensorboard'logger:logger: ~typing.Literal['tensorboard'~typing.Literal['tensorboard', 'neptune''neptune''neptune', 'wandb'] = <factory>'wandb']'wandb'] == <factory><factory>, neptune_project: str = <factory>neptune_project:neptune_project: strstr == <factory><factory>, wandb_project: str = <factory>wandb_project:wandb_project: strstr == <factory><factory>, resume: bool = <factory>resume:resume: boolbool == <factory><factory>, load_run: str = <factory>load_run:load_run: strstr == <factory><factory>, load_checkpoint: str = <factory>load_checkpoint:load_checkpoint: strstr == <factory><factory>, class_name: str = <factory>class_name:class_name: strstr == <factory><factory>, actor: ~isaaclab_rl.rsl_rl.rl_cfg.RslRlMLPModelCfg = <factory>actor:actor: ~isaaclab_rl.rsl_rl.rl_cfg.RslRlMLPModelCfg~isaaclab_rl.rsl_rl.rl_cfg.RslRlMLPModelCfg == <factory><factory>, critic: ~isaaclab_rl.rsl_rl.rl_cfg.RslRlMLPModelCfg = <factory>critic:critic: ~isaaclab_rl.rsl_rl.rl_cfg.RslRlMLPModelCfg~isaaclab_rl.rsl_rl.rl_cfg.RslRlMLPModelCfg == <factory><factory>, algorithm: ~isaaclab_rl.rsl_rl.rl_cfg.RslRlPpoAlgorithmCfg = <factory>algorithm:algorithm: ~isaaclab_rl.rsl_rl.rl_cfg.RslRlPpoAlgorithmCfg~isaaclab_rl.rsl_rl.rl_cfg.RslRlPpoAlgorithmCfg == <factory><factory>, policy: ~isaaclab_rl.rsl_rl.rl_cfg.RslRlPpoActorCriticCfg = <factory>policy:policy: ~isaaclab_rl.rsl_rl.rl_cfg.RslRlPpoActorCriticCfg~isaaclab_rl.rsl_rl.rl_cfg.RslRlPpoActorCriticCfg == <factory><factory>)) → None→→ NoneNoneNone
```


```python
seedseedseed::: intint
```

The seed for the experiment. Defaults to 42.


```python
devicedevicedevice::: strstr
```


1.


**Type:**
 — The device for the rl-agent. Defaults to cuda


```python
num_steps_per_envnum_steps_per_envnum_steps_per_env::: intint
```

The number of steps per environment per update.


```python
max_iterationsmax_iterationsmax_iterations::: intint
```

The maximum number of iterations.


```python
empirical_normalizationempirical_normalizationempirical_normalization::: boolbool
```

This parameter is deprecated and will be removed in the future.


For rsl-rl < 4.0.0, use actor_obs_normalization and critic_obs_normalization of the policy instead. For rsl-rl >= 4.0.0, use obs_normalization of the model instead.


```python
obs_groupsobs_groupsobs_groups::: dictdict[[[strstr,,, listlist[[[strstr]]]]]]
```

A mapping from observation groups to observation sets.


The keys of the dictionary are predefined observation sets used by the underlying algorithm and values are lists of observation groups provided by the environment.


For instance, if the environment provides a dictionary of observations with groups “policy”, “images”, and “privileged”, these can be mapped to algorithmic observation sets as follows:


obs_groups = { "actor": ["policy", "images"], "critic": ["policy", "privileged"], }


This way, the actor will receive the “policy” and “images” observations, and the critic will receive the “policy” and “privileged” observations.


For more details, please check vec_env.py in the rsl_rl library.


```python
clip_actionsclip_actionsclip_actions::: floatfloat ||| NoneNone
```

The clipping value for actions. If None, then no clipping is done. Defaults to None.


> **Note** This clipping is performed inside the RslRlVecEnvWrapperRslRlVecEnvWrapper wrapper.


```python
check_for_nancheck_for_nancheck_for_nan::: boolbool
```

Whether to check for NaN values coming from the environment.


```python
save_intervalsave_intervalsave_interval::: intint
```

The number of iterations between saves.


```python
experiment_nameexperiment_nameexperiment_name::: strstr
```

The experiment name.


```python
run_namerun_namerun_name::: strstr
```

The run name. Defaults to empty string.


The name of the run directory is typically the time-stamp at execution. If the run name is not empty, then it is appended to the run directory’s name, i.e. the logging directory’s name will become {time-stamp}_{run_name}.


```python
loggerloggerlogger::: LiteralLiteral[[['tensorboard''tensorboard''tensorboard',,, 'neptune''neptune''neptune',,, 'wandb''wandb''wandb']]]
```

The logger to use. Defaults to tensorboard.


```python
neptune_projectneptune_projectneptune_project::: strstr
```

The neptune project name. Defaults to “isaaclab”.


```python
wandb_projectwandb_projectwandb_project::: strstr
```

The wandb project name. Defaults to “isaaclab”.


```python
resumeresumeresume::: boolbool
```

Whether to resume a previous training. Defaults to False.


This flag will be ignored for distillation.


```python
load_runload_runload_run::: strstr
```

The run directory to load. Defaults to “.*” (all).


If regex expression, the latest (alphabetical order) matching run will be loaded.


```python
load_checkpointload_checkpointload_checkpoint::: strstr
```

The checkpoint file to load. Defaults to "model_.*.pt" (all).


If regex expression, the latest (alphabetical order) matching file will be loaded.


```python
class_nameclass_nameclass_name::: strstr
```

The runner class name. Defaults to OnPolicyRunner.


```python
actoractoractor::: RslRlMLPModelCfgRslRlMLPModelCfg
```

The actor configuration.


```python
criticcriticcritic::: RslRlMLPModelCfgRslRlMLPModelCfg
```

The critic configuration.


```python
algorithmalgorithmalgorithm::: RslRlPpoAlgorithmCfgRslRlPpoAlgorithmCfg
```

The algorithm configuration.


```python
policypolicypolicy::: RslRlPpoActorCriticCfgRslRlPpoActorCriticCfg
```

The policy configuration.


For rsl-rl >= 4.0.0, this configuration is is deprecated. Please use actor and critic model configurations instead.


```python
classclassclass isaaclab_rl.rsl_rl.isaaclab_rl.rsl_rl.isaaclab_rl.rsl_rl.RslRlPpoActorCriticCfgRslRlPpoActorCriticCfgRslRlPpoActorCriticCfg[source][source][source]
```

Bases: objectobject


Configuration for the PPO actor-critic networks.


For rsl-rl >= 4.0.0, this configuration is deprecated. Please use RslRlMLPModelCfg instead.


Methods:


__init____init__([class_name, init_noise_std, ...])


Attributes:


class_nameclass_name The policy class name. init_noise_stdinit_noise_std The initial noise standard deviation for the policy. noise_std_typenoise_std_type The type of noise standard deviation for the policy. state_dependent_stdstate_dependent_std Whether to use state-dependent standard deviation for the policy. actor_obs_normalizationactor_obs_normalization Whether to normalize the observation for the actor network. critic_obs_normalizationcritic_obs_normalization Whether to normalize the observation for the critic network. actor_hidden_dimsactor_hidden_dims The hidden dimensions of the actor network. critic_hidden_dimscritic_hidden_dims The hidden dimensions of the critic network. activationactivation The activation function for the actor and critic networks.


```python
__init____init____init__((class_name: str = <factory>class_name:class_name: strstr == <factory><factory>, init_noise_std: float = <factory>init_noise_std:init_noise_std: floatfloat == <factory><factory>, noise_std_type: ~typing.Literal['scalar'noise_std_type:noise_std_type: ~typing.Literal['scalar'~typing.Literal['scalar', 'log'] = <factory>'log']'log'] == <factory><factory>, state_dependent_std: bool = <factory>state_dependent_std:state_dependent_std: boolbool == <factory><factory>, actor_obs_normalization: bool = <factory>actor_obs_normalization:actor_obs_normalization: boolbool == <factory><factory>, critic_obs_normalization: bool = <factory>critic_obs_normalization:critic_obs_normalization: boolbool == <factory><factory>, actor_hidden_dims: list[int] = <factory>actor_hidden_dims:actor_hidden_dims: list[int]list[int] == <factory><factory>, critic_hidden_dims: list[int] = <factory>critic_hidden_dims:critic_hidden_dims: list[int]list[int] == <factory><factory>, activation: str = <factory>activation:activation: strstr == <factory><factory>)) → None→→ NoneNoneNone
```


```python
class_nameclass_nameclass_name::: strstr
```

The policy class name. Defaults to ActorCritic.


```python
init_noise_stdinit_noise_stdinit_noise_std::: floatfloat
```

The initial noise standard deviation for the policy.


```python
noise_std_typenoise_std_typenoise_std_type::: LiteralLiteral[[['scalar''scalar''scalar',,, 'log''log''log']]]
```

The type of noise standard deviation for the policy. Defaults to scalar.


```python
state_dependent_stdstate_dependent_stdstate_dependent_std::: boolbool
```

Whether to use state-dependent standard deviation for the policy. Defaults to False.


```python
actor_obs_normalizationactor_obs_normalizationactor_obs_normalization::: boolbool
```

Whether to normalize the observation for the actor network.


```python
critic_obs_normalizationcritic_obs_normalizationcritic_obs_normalization::: boolbool
```

Whether to normalize the observation for the critic network.


```python
actor_hidden_dimsactor_hidden_dimsactor_hidden_dims::: listlist[[[intint]]]
```

The hidden dimensions of the actor network.


```python
critic_hidden_dimscritic_hidden_dimscritic_hidden_dims::: listlist[[[intint]]]
```

The hidden dimensions of the critic network.


```python
activationactivationactivation::: strstr
```

The activation function for the actor and critic networks.


```python
classclassclass isaaclab_rl.rsl_rl.isaaclab_rl.rsl_rl.isaaclab_rl.rsl_rl.RslRlPpoActorCriticRecurrentCfgRslRlPpoActorCriticRecurrentCfgRslRlPpoActorCriticRecurrentCfg[source][source][source]
```

Bases: RslRlPpoActorCriticCfgRslRlPpoActorCriticCfg


Configuration for the PPO actor-critic networks with recurrent layers.


For rsl-rl >= 4.0.0, this configuration is deprecated. Please use RslRlRNNModelCfg instead.


Methods:


__init____init__([class_name, init_noise_std, ...])


Attributes:


init_noise_stdinit_noise_std The initial noise standard deviation for the policy. noise_std_typenoise_std_type The type of noise standard deviation for the policy. state_dependent_stdstate_dependent_std Whether to use state-dependent standard deviation for the policy. actor_obs_normalizationactor_obs_normalization Whether to normalize the observation for the actor network. critic_obs_normalizationcritic_obs_normalization Whether to normalize the observation for the critic network. actor_hidden_dimsactor_hidden_dims The hidden dimensions of the actor network. critic_hidden_dimscritic_hidden_dims The hidden dimensions of the critic network. activationactivation The activation function for the actor and critic networks. class_nameclass_name The policy class name. rnn_typernn_type The type of RNN to use. rnn_hidden_dimrnn_hidden_dim The dimension of the RNN layers. rnn_num_layersrnn_num_layers The number of RNN layers.


```python
__init____init____init__((class_name: str = <factory>class_name:class_name: strstr == <factory><factory>, init_noise_std: float = <factory>init_noise_std:init_noise_std: floatfloat == <factory><factory>, noise_std_type: ~typing.Literal['scalar'noise_std_type:noise_std_type: ~typing.Literal['scalar'~typing.Literal['scalar', 'log'] = <factory>'log']'log'] == <factory><factory>, state_dependent_std: bool = <factory>state_dependent_std:state_dependent_std: boolbool == <factory><factory>, actor_obs_normalization: bool = <factory>actor_obs_normalization:actor_obs_normalization: boolbool == <factory><factory>, critic_obs_normalization: bool = <factory>critic_obs_normalization:critic_obs_normalization: boolbool == <factory><factory>, actor_hidden_dims: list[int] = <factory>actor_hidden_dims:actor_hidden_dims: list[int]list[int] == <factory><factory>, critic_hidden_dims: list[int] = <factory>critic_hidden_dims:critic_hidden_dims: list[int]list[int] == <factory><factory>, activation: str = <factory>activation:activation: strstr == <factory><factory>, rnn_type: str = <factory>rnn_type:rnn_type: strstr == <factory><factory>, rnn_hidden_dim: int = <factory>rnn_hidden_dim:rnn_hidden_dim: intint == <factory><factory>, rnn_num_layers: int = <factory>rnn_num_layers:rnn_num_layers: intint == <factory><factory>)) → None→→ NoneNoneNone
```


```python
init_noise_stdinit_noise_stdinit_noise_std::: floatfloat
```

The initial noise standard deviation for the policy.


```python
noise_std_typenoise_std_typenoise_std_type::: LiteralLiteral[[['scalar''scalar''scalar',,, 'log''log''log']]]
```

The type of noise standard deviation for the policy. Defaults to scalar.


```python
state_dependent_stdstate_dependent_stdstate_dependent_std::: boolbool
```

Whether to use state-dependent standard deviation for the policy. Defaults to False.


```python
actor_obs_normalizationactor_obs_normalizationactor_obs_normalization::: boolbool
```

Whether to normalize the observation for the actor network.


```python
critic_obs_normalizationcritic_obs_normalizationcritic_obs_normalization::: boolbool
```

Whether to normalize the observation for the critic network.


```python
actor_hidden_dimsactor_hidden_dimsactor_hidden_dims::: listlist[[[intint]]]
```

The hidden dimensions of the actor network.


```python
critic_hidden_dimscritic_hidden_dimscritic_hidden_dims::: listlist[[[intint]]]
```

The hidden dimensions of the critic network.


```python
activationactivationactivation::: strstr
```

The activation function for the actor and critic networks.


```python
class_nameclass_nameclass_name::: strstr
```

The policy class name. Defaults to ActorCriticRecurrent.


```python
rnn_typernn_typernn_type::: strstr
```

The type of RNN to use. Either “lstm” or “gru”.


```python
rnn_hidden_dimrnn_hidden_dimrnn_hidden_dim::: intint
```

The dimension of the RNN layers.


```python
rnn_num_layersrnn_num_layersrnn_num_layers::: intint
```

The number of RNN layers.


```python
classclassclass isaaclab_rl.rsl_rl.isaaclab_rl.rsl_rl.isaaclab_rl.rsl_rl.RslRlPpoAlgorithmCfgRslRlPpoAlgorithmCfgRslRlPpoAlgorithmCfg[source][source][source]
```

Bases: objectobject


Configuration for the PPO algorithm.


Attributes:


class_nameclass_name The algorithm class name. num_learning_epochsnum_learning_epochs The number of learning epochs per update. num_mini_batchesnum_mini_batches The number of mini-batches per update. learning_ratelearning_rate The learning rate for the policy. scheduleschedule The learning rate schedule. gammagamma The discount factor. lamlam The lambda parameter for Generalized Advantage Estimation (GAE). entropy_coefentropy_coef The coefficient for the entropy loss. desired_kldesired_kl The desired KL divergence. max_grad_normmax_grad_norm The maximum gradient norm. optimizeroptimizer The optimizer to use. value_loss_coefvalue_loss_coef The coefficient for the value loss. use_clipped_value_lossuse_clipped_value_loss Whether to use clipped value loss. clip_paramclip_param The clipping parameter for the policy. normalize_advantage_per_mini_batchnormalize_advantage_per_mini_batch Whether to normalize the advantage per mini-batch. share_cnn_encodersshare_cnn_encoders Whether to share the CNN networks between actor and critic, in case CNNModels are used. rnd_cfgrnd_cfg The RND configuration. symmetry_cfgsymmetry_cfg The symmetry configuration.


Methods:


__init____init__([class_name, num_learning_epochs, ...])


```python
class_nameclass_nameclass_name::: strstr
```

The algorithm class name. Defaults to PPO.


```python
num_learning_epochsnum_learning_epochsnum_learning_epochs::: intint
```

The number of learning epochs per update.


```python
num_mini_batchesnum_mini_batchesnum_mini_batches::: intint
```

The number of mini-batches per update.


```python
learning_ratelearning_ratelearning_rate::: floatfloat
```

The learning rate for the policy.


```python
schedulescheduleschedule::: strstr
```

The learning rate schedule.


```python
gammagammagamma::: floatfloat
```

The discount factor.


```python
lamlamlam::: floatfloat
```

The lambda parameter for Generalized Advantage Estimation (GAE).


```python
entropy_coefentropy_coefentropy_coef::: floatfloat
```

The coefficient for the entropy loss.


```python
desired_kldesired_kldesired_kl::: floatfloat
```

The desired KL divergence.


```python
max_grad_normmax_grad_normmax_grad_norm::: floatfloat
```

The maximum gradient norm.


```python
optimizeroptimizeroptimizer::: LiteralLiteral[[['adam''adam''adam',,, 'adamw''adamw''adamw',,, 'sgd''sgd''sgd',,, 'rmsprop''rmsprop''rmsprop']]]
```

The optimizer to use. Defaults to adam.


```python
value_loss_coefvalue_loss_coefvalue_loss_coef::: floatfloat
```

The coefficient for the value loss.


```python
use_clipped_value_lossuse_clipped_value_lossuse_clipped_value_loss::: boolbool
```

Whether to use clipped value loss.


```python
__init____init____init__((class_name: str = <factory>class_name:class_name: strstr == <factory><factory>, num_learning_epochs: int = <factory>num_learning_epochs:num_learning_epochs: intint == <factory><factory>, num_mini_batches: int = <factory>num_mini_batches:num_mini_batches: intint == <factory><factory>, learning_rate: float = <factory>learning_rate:learning_rate: floatfloat == <factory><factory>, schedule: str = <factory>schedule:schedule: strstr == <factory><factory>, gamma: float = <factory>gamma:gamma: floatfloat == <factory><factory>, lam: float = <factory>lam:lam: floatfloat == <factory><factory>, entropy_coef: float = <factory>entropy_coef:entropy_coef: floatfloat == <factory><factory>, desired_kl: float = <factory>desired_kl:desired_kl: floatfloat == <factory><factory>, max_grad_norm: float = <factory>max_grad_norm:max_grad_norm: floatfloat == <factory><factory>, optimizer: ~typing.Literal['adam'optimizer:optimizer: ~typing.Literal['adam'~typing.Literal['adam', 'adamw''adamw''adamw', 'sgd''sgd''sgd', 'rmsprop'] = <factory>'rmsprop']'rmsprop'] == <factory><factory>, value_loss_coef: float = <factory>value_loss_coef:value_loss_coef: floatfloat == <factory><factory>, use_clipped_value_loss: bool = <factory>use_clipped_value_loss:use_clipped_value_loss: boolbool == <factory><factory>, clip_param: float = <factory>clip_param:clip_param: floatfloat == <factory><factory>, normalize_advantage_per_mini_batch: bool = <factory>normalize_advantage_per_mini_batch:normalize_advantage_per_mini_batch: boolbool == <factory><factory>, share_cnn_encoders: bool = <factory>share_cnn_encoders:share_cnn_encoders: boolbool == <factory><factory>, rnd_cfg: ~isaaclab_rl.rsl_rl.rnd_cfg.RslRlRndCfg | None = <factory>rnd_cfg:rnd_cfg: ~isaaclab_rl.rsl_rl.rnd_cfg.RslRlRndCfg~isaaclab_rl.rsl_rl.rnd_cfg.RslRlRndCfg || NoneNone == <factory><factory>, symmetry_cfg: ~isaaclab_rl.rsl_rl.symmetry_cfg.RslRlSymmetryCfg | None = <factory>symmetry_cfg:symmetry_cfg: ~isaaclab_rl.rsl_rl.symmetry_cfg.RslRlSymmetryCfg~isaaclab_rl.rsl_rl.symmetry_cfg.RslRlSymmetryCfg || NoneNone == <factory><factory>)) → None→→ NoneNoneNone
```


```python
clip_paramclip_paramclip_param::: floatfloat
```

The clipping parameter for the policy.


```python
normalize_advantage_per_mini_batchnormalize_advantage_per_mini_batchnormalize_advantage_per_mini_batch::: boolbool
```

Whether to normalize the advantage per mini-batch. Defaults to False.


If True, the advantage is normalized over the mini-batches only. Otherwise, the advantage is normalized over the entire collected trajectories.


```python
share_cnn_encodersshare_cnn_encodersshare_cnn_encoders::: boolbool
```

Whether to share the CNN networks between actor and critic, in case CNNModels are used. Defaults to False.


```python
rnd_cfgrnd_cfgrnd_cfg::: RslRlRndCfgRslRlRndCfg ||| NoneNone
```

The RND configuration. Defaults to None, in which case RND is not used.


```python
symmetry_cfgsymmetry_cfgsymmetry_cfg::: RslRlSymmetryCfgRslRlSymmetryCfg ||| NoneNone
```

The symmetry configuration. Defaults to None, in which case symmetry is not used.


```python
classclassclass isaaclab_rl.rsl_rl.isaaclab_rl.rsl_rl.isaaclab_rl.rsl_rl.RslRlRNNModelCfgRslRlRNNModelCfgRslRlRNNModelCfg[source][source][source]
```

Bases: RslRlMLPModelCfgRslRlMLPModelCfg


Configuration for RNN model.


Attributes:


class_nameclass_name The model class name. rnn_typernn_type The type of RNN to use. rnn_hidden_dimrnn_hidden_dim The dimension of the RNN layers. rnn_num_layersrnn_num_layers The number of RNN layers. hidden_dimshidden_dims The hidden dimensions of the MLP network. activationactivation The activation function for the MLP network. obs_normalizationobs_normalization Whether to normalize the observation for the model. distribution_cfgdistribution_cfg The configuration for the output distribution. stochasticstochastic Whether the model output is stochastic. init_noise_stdinit_noise_std The initial noise standard deviation for the model. noise_std_typenoise_std_type The type of noise standard deviation for the model. state_dependent_stdstate_dependent_std Whether to use state-dependent standard deviation for the policy.


Methods:


__init____init__([class_name, hidden_dims, ...])


```python
class_nameclass_nameclass_name::: strstr
```

The model class name. Defaults to RNNModel.


```python
rnn_typernn_typernn_type::: strstr
```

The type of RNN to use. Either “lstm” or “gru”.


```python
rnn_hidden_dimrnn_hidden_dimrnn_hidden_dim::: intint
```

The dimension of the RNN layers.


```python
rnn_num_layersrnn_num_layersrnn_num_layers::: intint
```

The number of RNN layers.


```python
__init____init____init__((class_name: str = <factory>class_name:class_name: strstr == <factory><factory>, hidden_dims: list[int] = <factory>hidden_dims:hidden_dims: list[int]list[int] == <factory><factory>, activation: str = <factory>activation:activation: strstr == <factory><factory>, obs_normalization: bool = <factory>obs_normalization:obs_normalization: boolbool == <factory><factory>, distribution_cfg: DistributionCfg | None = <factory>distribution_cfg:distribution_cfg: DistributionCfgDistributionCfg || NoneNone == <factory><factory>, stochastic: bool = <factory>stochastic:stochastic: boolbool == <factory><factory>, init_noise_std: float = <factory>init_noise_std:init_noise_std: floatfloat == <factory><factory>, noise_std_type: Literal['scalar'noise_std_type:noise_std_type: Literal['scalar'Literal['scalar', 'log'] = <factory>'log']'log'] == <factory><factory>, state_dependent_std: bool = <factory>state_dependent_std:state_dependent_std: boolbool == <factory><factory>, rnn_type: str = <factory>rnn_type:rnn_type: strstr == <factory><factory>, rnn_hidden_dim: int = <factory>rnn_hidden_dim:rnn_hidden_dim: intint == <factory><factory>, rnn_num_layers: int = <factory>rnn_num_layers:rnn_num_layers: intint == <factory><factory>)) → None→→ NoneNoneNone
```


```python
hidden_dimshidden_dimshidden_dims::: listlist[[[intint]]]
```

The hidden dimensions of the MLP network.


```python
activationactivationactivation::: strstr
```

The activation function for the MLP network.


```python
obs_normalizationobs_normalizationobs_normalization::: boolbool
```

Whether to normalize the observation for the model. Defaults to False.


```python
distribution_cfgdistribution_cfgdistribution_cfg::: DistributionCfgDistributionCfg ||| NoneNone
```

The configuration for the output distribution. Defaults to None, in which case no distribution is used.


```python
stochasticstochasticstochastic::: boolbool
```

Whether the model output is stochastic.


For rsl-rl >= 5.0.0, this configuration is is deprecated. Please use distribution_cfg instead and set it to None for deterministic output or to a valid configuration class, e.g., GaussianDistributionCfg for stochastic output.


```python
init_noise_stdinit_noise_stdinit_noise_std::: floatfloat
```

The initial noise standard deviation for the model.


For rsl-rl >= 5.0.0, this configuration is is deprecated. Please use distribution_cfg instead and use the init_std field of the distribution configuration to specify the initial noise standard deviation.


```python
noise_std_typenoise_std_typenoise_std_type::: LiteralLiteral[[['scalar''scalar''scalar',,, 'log''log''log']]]
```

The type of noise standard deviation for the model. Defaults to scalar.


For rsl-rl >= 5.0.0, this configuration is is deprecated. Please use distribution_cfg instead and use the std_type field of the distribution configuration to specify the type of noise standard deviation.


```python
state_dependent_stdstate_dependent_stdstate_dependent_std::: boolbool
```

Whether to use state-dependent standard deviation for the policy. Defaults to False.


For rsl-rl >= 5.0.0, this configuration is is deprecated. Please use distribution_cfg instead and use the HeteroscedasticGaussianDistributionCfg if state-dependent standard deviation is desired.


```python
isaaclab_rl.rsl_rl.isaaclab_rl.rsl_rl.isaaclab_rl.rsl_rl.configclassconfigclassconfigclass((clsclscls, ******kwargskwargskwargs))[source][source][source]
```

Wrapper around dataclass functionality to add extra checks and utilities.


As of Python 3.7, the standard dataclasses have two main issues which makes them non-generic for configuration use-cases. These include:


1. Requiring a type annotation for all its members.

2. Requiring explicit usage of `field(default_factory=...)()` to reinitialize mutable variables.


This function provides a decorator that wraps around Python’s dataclassdataclass utility to deal with the above two issues. It also provides additional helper functions for dictionary <-> class conversion and easily copying class instances.


Usage:


from dataclasses import MISSING from isaaclab.utils.configclass import configclass @configclass class ViewerCfg: eye: list = [7.5, 7.5, 7.5] # field missing on purpose lookat: list = field(default_factory=[0.0, 0.0, 0.0]) @configclass class EnvCfg: num_envs: int = MISSING episode_length: int = 2000 viewer: ViewerCfg = ViewerCfg() # create configuration instance env_cfg = EnvCfg(num_envs=24) # print information as a dictionary print(env_cfg.to_dict()) # create a copy of the configuration env_cfg_copy = env_cfg.copy() # replace arbitrary fields using keyword arguments env_cfg_copy = env_cfg_copy.replace(num_envs=32)


**Parameters:**
 — cls – The class to wrap around. **kwargs – Additional arguments to pass to dataclass().


**Returns:**
 — The wrapped class.


```python
isaaclab_rl.rsl_rl.isaaclab_rl.rsl_rl.isaaclab_rl.rsl_rl.handle_deprecated_rsl_rl_cfghandle_deprecated_rsl_rl_cfghandle_deprecated_rsl_rl_cfg((agent_cfgagent_cfgagent_cfg::: RslRlBaseRunnerCfgRslRlBaseRunnerCfgRslRlBaseRunnerCfg, installed_versioninstalled_versioninstalled_version)) → RslRlBaseRunnerCfg→→ RslRlBaseRunnerCfgRslRlBaseRunnerCfgRslRlBaseRunnerCfg[source][source][source]
```

Handle deprecated RSL-RL configurations across version boundaries.


This function mutates agent_cfg to keep configurations compatible with the installed rsl-rl version:


- For `rsl-rl < 4.0.0`, `policy` is required; new model configs (`actor`, `critic`, `student`,`teacher`) are ignored and cleared.

- For `rsl-rl >= 4.0.0`, deprecated `policy` can be used to infer missing model configs, then `policy` iscleared.

- For `rsl-rl >= 5.0.0`, legacy stochastic parameters are migrated to `distribution_cfg` when needed; for`4.0.0 <= rsl-rl < 5.0.0`, those legacy parameters are validated instead.


**Raises:**
 — ValueErrorValueError – If required legacy parameters are missing for the selected rsl-rl version.


## SKRL Wrapper


Wrapper to configure an environment instance to skrl environment.


The following example shows how to wrap an environment for skrl:


```python
from isaaclab_rl.skrl import SkrlVecEnvWrapper

env = SkrlVecEnvWrapper(env, ml_framework="torch")  # or ml_framework="jax"

```


Or, equivalently, by directly calling the skrl library API as follows:


```python
from skrl.envs.torch.wrappers import wrap_env  # for PyTorch, or...
from skrl.envs.jax.wrappers import wrap_env  # for JAX

env = wrap_env(env, wrapper="isaaclab")

```


**
Functions:
**


| SkrlVecEnvWrapperSkrlVecEnvWrapper(env[, ml_framework, wrapper]) | Wraps around Isaac Lab environment for skrl. |

|---|---|


```python
isaaclab_rl.skrl.isaaclab_rl.skrl.isaaclab_rl.skrl.SkrlVecEnvWrapperSkrlVecEnvWrapperSkrlVecEnvWrapper((envenvenv::: ManagerBasedRLEnv | DirectRLEnv | DirectMARLEnvManagerBasedRLEnvManagerBasedRLEnv ||| DirectRLEnvDirectRLEnv ||| DirectMARLEnvDirectMARLEnv, ml_frameworkml_frameworkml_framework::: Literal['torch', 'jax', 'warp']LiteralLiteral[[['torch''torch''torch',,, 'jax''jax''jax',,, 'warp''warp''warp']]] === 'torch''torch''torch', wrapperwrapperwrapper::: Literal['auto', 'isaaclab', 'isaaclab-single-agent', 'isaaclab-multi-agent']LiteralLiteral[[['auto''auto''auto',,, 'isaaclab''isaaclab''isaaclab',,, 'isaaclab-single-agent''isaaclab-single-agent''isaaclab-single-agent',,, 'isaaclab-multi-agent''isaaclab-multi-agent''isaaclab-multi-agent']]] === 'isaaclab''isaaclab''isaaclab'))[source][source][source]
```

Wraps around Isaac Lab environment for skrl.


This function wraps around the Isaac Lab environment. Since the wrapping functionality is defined within the skrl library itself, this implementation is maintained for compatibility with the structure of the extension that contains it. Internally it calls the wrap_env() from the skrl library API.


**Parameters:**
 — env – The environment to wrap around. ml_framework – The ML framework to use for the wrapper. Defaults to “torch”. wrapper – The wrapper to use. Defaults to “isaaclab”: leave it to skrl to determine if the environment will be wrapped as single-agent or multi-agent.


**Raises:**
 — ValueErrorValueError – When the environment is not an instance of any Isaac Lab environment interface. ValueErrorValueError – If the specified ML framework is not valid.


```python
Reference:
```

https://skrl.readthedocs.io/en/latest/api/envs/wrapping.htmlhttps://skrl.readthedocs.io/en/latest/api/envs/wrapping.html


## Stable-Baselines3 Wrapper


Wrapper to configure an environment instance to Stable-Baselines3 vectorized environment.


The following example shows how to wrap an environment for Stable-Baselines3:


```python
from isaaclab_rl.sb3 import Sb3VecEnvWrapper

env = Sb3VecEnvWrapper(env)

```


**
Functions:
**


| process_sb3_cfgprocess_sb3_cfg(cfg, num_envs) | Convert simple YAML types to Stable-Baselines classes/components. |

|---|---|


**
Classes:
**


| Sb3VecEnvWrapperSb3VecEnvWrapper | Wraps around Isaac Lab environment for Stable Baselines3. |

|---|---|


```python
isaaclab_rl.sb3.isaaclab_rl.sb3.isaaclab_rl.sb3.process_sb3_cfgprocess_sb3_cfgprocess_sb3_cfg((cfgcfgcfg::: dictdictdict, num_envsnum_envsnum_envs::: intintint)) → dict→→ dictdictdict[source][source][source]
```

Convert simple YAML types to Stable-Baselines classes/components.


**Parameters:**
 — cfg – A configuration dictionary. num_envs – the number of parallel environments (used to compute batch_size for a desired number of minibatches)


**Returns:**
 — A dictionary containing the converted configuration.


```python
Reference:
```

DLR-RM/rl-baselines3-zooDLR-RM/rl-baselines3-zoo


```python
classclassclass isaaclab_rl.sb3.isaaclab_rl.sb3.isaaclab_rl.sb3.Sb3VecEnvWrapperSb3VecEnvWrapperSb3VecEnvWrapper[source][source][source]
```

Bases: VecEnv


Wraps around Isaac Lab environment for Stable Baselines3.


Isaac Sim internally implements a vectorized environment. However, since it is still considered a single environment instance, Stable Baselines tries to wrap around it using the DummyVecEnv. This is only done if the environment is not inheriting from their VecEnv. Thus, this class thinly wraps over the environment from ManagerBasedRLEnv or DirectRLEnv.


> **Note** While Stable-Baselines3 supports Gym 0.26+ API, their vectorized environment uses their own API (i.e. it is closer to Gym 0.21). Thus, we implement the API for the vectorized environment.


We also add monitoring functionality that computes the un-discounted episode return and length. This information is added to the info dicts under key episode.


In contrast to the Isaac Lab environment, stable-baselines expect the following:


1. numpy datatype for MDP signals

2. a list of info dicts for each sub-environment (instead of a dict)

3. when environment has terminated, the observations from the environment should correspond to the one after reset. The “real” final observation is passed using the info dicts under the key `terminal_observation`.


> **Warning** By the nature of physics stepping in Isaac Sim, it is not possible to forward the simulation buffers without performing a physics step. Thus, reset is performed inside the step() function after the actual physics step is taken. Thus, the returned observations for terminated environments is the one after the reset.


> **Caution** This class must be the last wrapper in the wrapper chain. This is because the wrapper does not follow the gym.Wrapper interface. Any subsequent wrappers will need to be modified to work with this wrapper.


Reference:


1. [https://stable-baselines3.readthedocs.io/en/master/guide/vec_envs.html](https://stable-baselines3.readthedocs.io/en/master/guide/vec_envs.html)

2. [https://stable-baselines3.readthedocs.io/en/master/common/monitor.html](https://stable-baselines3.readthedocs.io/en/master/common/monitor.html)


Methods:


__init____init__(env[, fast_variant]) Initialize the wrapper. class_nameclass_name() Returns the class name of the wrapper. get_episode_rewardsget_episode_rewards() Returns the rewards of all the episodes. get_episode_lengthsget_episode_lengths() Returns the number of time-steps of all the episodes.


Attributes:


unwrappedunwrapped Returns the base environment of the wrapper.


```python
__init____init____init__((envenvenv::: ManagerBasedRLEnv | DirectRLEnvManagerBasedRLEnvManagerBasedRLEnv ||| DirectRLEnvDirectRLEnv, fast_variantfast_variantfast_variant::: boolboolbool === TrueTrueTrue))[source][source][source]
```

Initialize the wrapper.


**Parameters:**
 — env – The environment to wrap around. fast_variant – Use fast variant for processing info (Only episodic reward, lengths and truncation info are included)


**Raises:**
 — ValueErrorValueError – When the environment is not an instance of ManagerBasedRLEnv or DirectRLEnv.


```python
classmethodclassmethodclassmethod class_nameclass_nameclass_name(()) → str→→ strstrstr[source][source][source]
```

Returns the class name of the wrapper.


```python
propertypropertyproperty unwrappedunwrappedunwrapped::: ManagerBasedRLEnvManagerBasedRLEnv ||| DirectRLEnvDirectRLEnv
```

Returns the base environment of the wrapper.


This will be the bare gymnasium.Envgymnasium.Env environment, underneath all layers of wrappers.


```python
get_episode_rewardsget_episode_rewardsget_episode_rewards(()) → list[float]→→ list[float]listlist[[[floatfloat]]][source][source][source]
```

Returns the rewards of all the episodes.


```python
get_episode_lengthsget_episode_lengthsget_episode_lengths(()) → list[int]→→ list[int]listlist[[[intint]]][source][source][source]
```

Returns the number of time-steps of all the episodes.


