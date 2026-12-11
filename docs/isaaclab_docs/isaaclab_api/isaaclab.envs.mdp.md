# isaaclab.envs.mdp


# isaaclab.envs.mdp


Sub-module with implementation of manager terms.


The functions can be provided to different managers that are responsible for the
different aspects of the MDP. These include the observation, reward, termination,
actions, events and curriculum managers.


The terms are defined under the
`
envs
`
 module because they are used to define
the environment. However, they are not part of the environment directly, but
are used to define the environment through their managers.


## Observations


Common functions that can be used to create observation terms.


The functions can be passed to the
[isaaclab.managers.ObservationTermCfg](isaaclab.managers.html#isaaclab.managers.ObservationTermCfg)
 object to enable
the observation introduced by the function.


**
Functions:
**


| base_pos_zbase_pos_z(env[, asset_cfg]) | Root height in the simulation world frame. |

|---|---|

| base_lin_velbase_lin_vel(env[, asset_cfg]) | Root linear velocity in the asset's root frame. |

| base_ang_velbase_ang_vel(env[, asset_cfg]) | Root angular velocity in the asset's root frame. |

| projected_gravityprojected_gravity(env[, asset_cfg]) | Gravity projection on the asset's root frame. |

| root_pos_wroot_pos_w(env[, asset_cfg]) | Asset root position in the environment frame. |

| root_quat_wroot_quat_w(env[, make_quat_unique, asset_cfg]) | Asset root orientation (w, x, y, z) in the environment frame. |

| root_lin_vel_wroot_lin_vel_w(env[, asset_cfg]) | Asset root linear velocity in the environment frame. |

| root_ang_vel_wroot_ang_vel_w(env[, asset_cfg]) | Asset root angular velocity in the environment frame. |

| body_pose_wbody_pose_w(env[, asset_cfg]) | The flattened body poses of the asset w.r.t the env.scene.origin. |

| body_projected_gravity_bbody_projected_gravity_b(env[, asset_cfg]) | The direction of gravity projected on to bodies of an Articulation. |

| joint_posjoint_pos(env[, asset_cfg]) | The joint positions of the asset. |

| joint_pos_reljoint_pos_rel(env[, asset_cfg]) | The joint positions of the asset w.r.t. |

| joint_pos_limit_normalizedjoint_pos_limit_normalized(env[, asset_cfg]) | The joint positions of the asset normalized with the asset's joint limits. |

| joint_veljoint_vel(env[, asset_cfg]) | The joint velocities of the asset. |

| joint_vel_reljoint_vel_rel(env[, asset_cfg]) | The joint velocities of the asset w.r.t. |

| joint_effortjoint_effort(env[, asset_cfg]) | The joint applied effort of the robot. |

| height_scanheight_scan(env, sensor_cfg[, offset]) | Height scan from the given sensor w.r.t. |

| body_incoming_wrenchbody_incoming_wrench(env, asset_cfg) | Incoming spatial wrench on bodies of an articulation in the simulation world frame. |

| imu_orientationimu_orientation(env[, asset_cfg]) | Imu sensor orientation in the simulation world frame. |

| imu_projected_gravityimu_projected_gravity(env[, asset_cfg]) | Imu sensor orientation w.r.t the env.scene.origin. |

| imu_ang_velimu_ang_vel(env[, asset_cfg]) | Imu sensor angular velocity w.r.t. |

| imu_lin_accimu_lin_acc(env[, asset_cfg]) | Imu sensor linear acceleration w.r.t. |

| imageimage(env[, sensor_cfg, data_type, ...]) | Images of a specific datatype from the camera sensor. |

| last_actionlast_action(env[, action_name]) | The last input action to the environment. |

| generated_commandsgenerated_commands(env[, command_name]) | The generated command from command term in the command manager with the given name. |

| current_time_scurrent_time_s(env) | The current time in the episode (in seconds). |

| remaining_time_sremaining_time_s(env) | The maximum time remaining in the episode (in seconds). |


**
Classes:
**


| image_featuresimage_features | Extracted image features from a pre-trained frozen encoder. |

|---|---|


```python
isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.base_pos_zbase_pos_zbase_pos_z((envenvenv::: ManagerBasedEnvManagerBasedEnvManagerBasedEnv, asset_cfgasset_cfgasset_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg === SceneEntityCfg(name='robot', joint_names=None, joint_ids=slice(None, None, None), fixed_tendon_names=None, fixed_tendon_ids=slice(None, None, None), body_names=None, body_ids=slice(None, None, None), object_collection_names=None, object_collection_ids=slice(None, None, None), preserve_order=False)SceneEntityCfg(name='robot',SceneEntityCfg(name='robot', joint_names=None,joint_names=None, joint_ids=slice(None,joint_ids=slice(None, None,None, None),None), fixed_tendon_names=None,fixed_tendon_names=None, fixed_tendon_ids=slice(None,fixed_tendon_ids=slice(None, None,None, None),None), body_names=None,body_names=None, body_ids=slice(None,body_ids=slice(None, None,None, None),None), object_collection_names=None,object_collection_names=None, object_collection_ids=slice(None,object_collection_ids=slice(None, None,None, None),None), preserve_order=False)preserve_order=False))) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Root height in the simulation world frame.


```python
isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.base_lin_velbase_lin_velbase_lin_vel((envenvenv::: ManagerBasedEnvManagerBasedEnvManagerBasedEnv, asset_cfgasset_cfgasset_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg === SceneEntityCfg(name='robot', joint_names=None, joint_ids=slice(None, None, None), fixed_tendon_names=None, fixed_tendon_ids=slice(None, None, None), body_names=None, body_ids=slice(None, None, None), object_collection_names=None, object_collection_ids=slice(None, None, None), preserve_order=False)SceneEntityCfg(name='robot',SceneEntityCfg(name='robot', joint_names=None,joint_names=None, joint_ids=slice(None,joint_ids=slice(None, None,None, None),None), fixed_tendon_names=None,fixed_tendon_names=None, fixed_tendon_ids=slice(None,fixed_tendon_ids=slice(None, None,None, None),None), body_names=None,body_names=None, body_ids=slice(None,body_ids=slice(None, None,None, None),None), object_collection_names=None,object_collection_names=None, object_collection_ids=slice(None,object_collection_ids=slice(None, None,None, None),None), preserve_order=False)preserve_order=False))) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Root linear velocity in the asset’s root frame.


```python
isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.base_ang_velbase_ang_velbase_ang_vel((envenvenv::: ManagerBasedEnvManagerBasedEnvManagerBasedEnv, asset_cfgasset_cfgasset_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg === SceneEntityCfg(name='robot', joint_names=None, joint_ids=slice(None, None, None), fixed_tendon_names=None, fixed_tendon_ids=slice(None, None, None), body_names=None, body_ids=slice(None, None, None), object_collection_names=None, object_collection_ids=slice(None, None, None), preserve_order=False)SceneEntityCfg(name='robot',SceneEntityCfg(name='robot', joint_names=None,joint_names=None, joint_ids=slice(None,joint_ids=slice(None, None,None, None),None), fixed_tendon_names=None,fixed_tendon_names=None, fixed_tendon_ids=slice(None,fixed_tendon_ids=slice(None, None,None, None),None), body_names=None,body_names=None, body_ids=slice(None,body_ids=slice(None, None,None, None),None), object_collection_names=None,object_collection_names=None, object_collection_ids=slice(None,object_collection_ids=slice(None, None,None, None),None), preserve_order=False)preserve_order=False))) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Root angular velocity in the asset’s root frame.


```python
isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.projected_gravityprojected_gravityprojected_gravity((envenvenv::: ManagerBasedEnvManagerBasedEnvManagerBasedEnv, asset_cfgasset_cfgasset_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg === SceneEntityCfg(name='robot', joint_names=None, joint_ids=slice(None, None, None), fixed_tendon_names=None, fixed_tendon_ids=slice(None, None, None), body_names=None, body_ids=slice(None, None, None), object_collection_names=None, object_collection_ids=slice(None, None, None), preserve_order=False)SceneEntityCfg(name='robot',SceneEntityCfg(name='robot', joint_names=None,joint_names=None, joint_ids=slice(None,joint_ids=slice(None, None,None, None),None), fixed_tendon_names=None,fixed_tendon_names=None, fixed_tendon_ids=slice(None,fixed_tendon_ids=slice(None, None,None, None),None), body_names=None,body_names=None, body_ids=slice(None,body_ids=slice(None, None,None, None),None), object_collection_names=None,object_collection_names=None, object_collection_ids=slice(None,object_collection_ids=slice(None, None,None, None),None), preserve_order=False)preserve_order=False))) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Gravity projection on the asset’s root frame.


```python
isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.root_pos_wroot_pos_wroot_pos_w((envenvenv::: ManagerBasedEnvManagerBasedEnvManagerBasedEnv, asset_cfgasset_cfgasset_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg === SceneEntityCfg(name='robot', joint_names=None, joint_ids=slice(None, None, None), fixed_tendon_names=None, fixed_tendon_ids=slice(None, None, None), body_names=None, body_ids=slice(None, None, None), object_collection_names=None, object_collection_ids=slice(None, None, None), preserve_order=False)SceneEntityCfg(name='robot',SceneEntityCfg(name='robot', joint_names=None,joint_names=None, joint_ids=slice(None,joint_ids=slice(None, None,None, None),None), fixed_tendon_names=None,fixed_tendon_names=None, fixed_tendon_ids=slice(None,fixed_tendon_ids=slice(None, None,None, None),None), body_names=None,body_names=None, body_ids=slice(None,body_ids=slice(None, None,None, None),None), object_collection_names=None,object_collection_names=None, object_collection_ids=slice(None,object_collection_ids=slice(None, None,None, None),None), preserve_order=False)preserve_order=False))) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Asset root position in the environment frame.


```python
isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.root_quat_wroot_quat_wroot_quat_w((envenvenv::: ManagerBasedEnvManagerBasedEnvManagerBasedEnv, make_quat_uniquemake_quat_uniquemake_quat_unique::: boolboolbool === FalseFalseFalse, asset_cfgasset_cfgasset_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg === SceneEntityCfg(name='robot', joint_names=None, joint_ids=slice(None, None, None), fixed_tendon_names=None, fixed_tendon_ids=slice(None, None, None), body_names=None, body_ids=slice(None, None, None), object_collection_names=None, object_collection_ids=slice(None, None, None), preserve_order=False)SceneEntityCfg(name='robot',SceneEntityCfg(name='robot', joint_names=None,joint_names=None, joint_ids=slice(None,joint_ids=slice(None, None,None, None),None), fixed_tendon_names=None,fixed_tendon_names=None, fixed_tendon_ids=slice(None,fixed_tendon_ids=slice(None, None,None, None),None), body_names=None,body_names=None, body_ids=slice(None,body_ids=slice(None, None,None, None),None), object_collection_names=None,object_collection_names=None, object_collection_ids=slice(None,object_collection_ids=slice(None, None,None, None),None), preserve_order=False)preserve_order=False))) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Asset root orientation (w, x, y, z) in the environment frame.


If make_quat_unique is True, then returned quaternion is made unique by ensuring the quaternion has non-negative real component. This is because both q and -q represent the same orientation.


```python
isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.root_lin_vel_wroot_lin_vel_wroot_lin_vel_w((envenvenv::: ManagerBasedEnvManagerBasedEnvManagerBasedEnv, asset_cfgasset_cfgasset_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg === SceneEntityCfg(name='robot', joint_names=None, joint_ids=slice(None, None, None), fixed_tendon_names=None, fixed_tendon_ids=slice(None, None, None), body_names=None, body_ids=slice(None, None, None), object_collection_names=None, object_collection_ids=slice(None, None, None), preserve_order=False)SceneEntityCfg(name='robot',SceneEntityCfg(name='robot', joint_names=None,joint_names=None, joint_ids=slice(None,joint_ids=slice(None, None,None, None),None), fixed_tendon_names=None,fixed_tendon_names=None, fixed_tendon_ids=slice(None,fixed_tendon_ids=slice(None, None,None, None),None), body_names=None,body_names=None, body_ids=slice(None,body_ids=slice(None, None,None, None),None), object_collection_names=None,object_collection_names=None, object_collection_ids=slice(None,object_collection_ids=slice(None, None,None, None),None), preserve_order=False)preserve_order=False))) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Asset root linear velocity in the environment frame.


```python
isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.root_ang_vel_wroot_ang_vel_wroot_ang_vel_w((envenvenv::: ManagerBasedEnvManagerBasedEnvManagerBasedEnv, asset_cfgasset_cfgasset_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg === SceneEntityCfg(name='robot', joint_names=None, joint_ids=slice(None, None, None), fixed_tendon_names=None, fixed_tendon_ids=slice(None, None, None), body_names=None, body_ids=slice(None, None, None), object_collection_names=None, object_collection_ids=slice(None, None, None), preserve_order=False)SceneEntityCfg(name='robot',SceneEntityCfg(name='robot', joint_names=None,joint_names=None, joint_ids=slice(None,joint_ids=slice(None, None,None, None),None), fixed_tendon_names=None,fixed_tendon_names=None, fixed_tendon_ids=slice(None,fixed_tendon_ids=slice(None, None,None, None),None), body_names=None,body_names=None, body_ids=slice(None,body_ids=slice(None, None,None, None),None), object_collection_names=None,object_collection_names=None, object_collection_ids=slice(None,object_collection_ids=slice(None, None,None, None),None), preserve_order=False)preserve_order=False))) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Asset root angular velocity in the environment frame.


```python
isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.body_pose_wbody_pose_wbody_pose_w((envenvenv::: ManagerBasedEnvManagerBasedEnvManagerBasedEnv, asset_cfgasset_cfgasset_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg === SceneEntityCfg(name='robot', joint_names=None, joint_ids=slice(None, None, None), fixed_tendon_names=None, fixed_tendon_ids=slice(None, None, None), body_names=None, body_ids=slice(None, None, None), object_collection_names=None, object_collection_ids=slice(None, None, None), preserve_order=False)SceneEntityCfg(name='robot',SceneEntityCfg(name='robot', joint_names=None,joint_names=None, joint_ids=slice(None,joint_ids=slice(None, None,None, None),None), fixed_tendon_names=None,fixed_tendon_names=None, fixed_tendon_ids=slice(None,fixed_tendon_ids=slice(None, None,None, None),None), body_names=None,body_names=None, body_ids=slice(None,body_ids=slice(None, None,None, None),None), object_collection_names=None,object_collection_names=None, object_collection_ids=slice(None,object_collection_ids=slice(None, None,None, None),None), preserve_order=False)preserve_order=False))) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

The flattened body poses of the asset w.r.t the env.scene.origin.


Note: Only the bodies configured in asset_cfg.body_ids will have their poses returned.


**Parameters:**
 — env – The environment. asset_cfg – The SceneEntity associated with this observation.


**Returns:**
 — The poses of bodies in articulation [num_env, 7 * num_bodies]. Pose order is [x,y,z,qw,qx,qy,qz]. Output is stacked horizontally per body.


```python
isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.body_projected_gravity_bbody_projected_gravity_bbody_projected_gravity_b((envenvenv::: ManagerBasedEnvManagerBasedEnvManagerBasedEnv, asset_cfgasset_cfgasset_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg === SceneEntityCfg(name='robot', joint_names=None, joint_ids=slice(None, None, None), fixed_tendon_names=None, fixed_tendon_ids=slice(None, None, None), body_names=None, body_ids=slice(None, None, None), object_collection_names=None, object_collection_ids=slice(None, None, None), preserve_order=False)SceneEntityCfg(name='robot',SceneEntityCfg(name='robot', joint_names=None,joint_names=None, joint_ids=slice(None,joint_ids=slice(None, None,None, None),None), fixed_tendon_names=None,fixed_tendon_names=None, fixed_tendon_ids=slice(None,fixed_tendon_ids=slice(None, None,None, None),None), body_names=None,body_names=None, body_ids=slice(None,body_ids=slice(None, None,None, None),None), object_collection_names=None,object_collection_names=None, object_collection_ids=slice(None,object_collection_ids=slice(None, None,None, None),None), preserve_order=False)preserve_order=False))) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

The direction of gravity projected on to bodies of an Articulation.


Note: Only the bodies configured in asset_cfg.body_ids will have their poses returned.


**Parameters:**
 — env – The environment. asset_cfg – The Articulation associated with this observation.


**Returns:**
 — The unit vector direction of gravity projected onto body_name’s frame. Gravity projection vector order is [x,y,z]. Output is stacked horizontally per body.


```python
isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.joint_posjoint_posjoint_pos((envenvenv::: ManagerBasedEnvManagerBasedEnvManagerBasedEnv, asset_cfgasset_cfgasset_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg === SceneEntityCfg(name='robot', joint_names=None, joint_ids=slice(None, None, None), fixed_tendon_names=None, fixed_tendon_ids=slice(None, None, None), body_names=None, body_ids=slice(None, None, None), object_collection_names=None, object_collection_ids=slice(None, None, None), preserve_order=False)SceneEntityCfg(name='robot',SceneEntityCfg(name='robot', joint_names=None,joint_names=None, joint_ids=slice(None,joint_ids=slice(None, None,None, None),None), fixed_tendon_names=None,fixed_tendon_names=None, fixed_tendon_ids=slice(None,fixed_tendon_ids=slice(None, None,None, None),None), body_names=None,body_names=None, body_ids=slice(None,body_ids=slice(None, None,None, None),None), object_collection_names=None,object_collection_names=None, object_collection_ids=slice(None,object_collection_ids=slice(None, None,None, None),None), preserve_order=False)preserve_order=False))) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

The joint positions of the asset.


Note: Only the joints configured in asset_cfg.joint_ids will have their positions returned.


```python
isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.joint_pos_reljoint_pos_reljoint_pos_rel((envenvenv::: ManagerBasedEnvManagerBasedEnvManagerBasedEnv, asset_cfgasset_cfgasset_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg === SceneEntityCfg(name='robot', joint_names=None, joint_ids=slice(None, None, None), fixed_tendon_names=None, fixed_tendon_ids=slice(None, None, None), body_names=None, body_ids=slice(None, None, None), object_collection_names=None, object_collection_ids=slice(None, None, None), preserve_order=False)SceneEntityCfg(name='robot',SceneEntityCfg(name='robot', joint_names=None,joint_names=None, joint_ids=slice(None,joint_ids=slice(None, None,None, None),None), fixed_tendon_names=None,fixed_tendon_names=None, fixed_tendon_ids=slice(None,fixed_tendon_ids=slice(None, None,None, None),None), body_names=None,body_names=None, body_ids=slice(None,body_ids=slice(None, None,None, None),None), object_collection_names=None,object_collection_names=None, object_collection_ids=slice(None,object_collection_ids=slice(None, None,None, None),None), preserve_order=False)preserve_order=False))) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

The joint positions of the asset w.r.t. the default joint positions.


Note: Only the joints configured in asset_cfg.joint_ids will have their positions returned.


```python
isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.joint_pos_limit_normalizedjoint_pos_limit_normalizedjoint_pos_limit_normalized((envenvenv::: ManagerBasedEnvManagerBasedEnvManagerBasedEnv, asset_cfgasset_cfgasset_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg === SceneEntityCfg(name='robot', joint_names=None, joint_ids=slice(None, None, None), fixed_tendon_names=None, fixed_tendon_ids=slice(None, None, None), body_names=None, body_ids=slice(None, None, None), object_collection_names=None, object_collection_ids=slice(None, None, None), preserve_order=False)SceneEntityCfg(name='robot',SceneEntityCfg(name='robot', joint_names=None,joint_names=None, joint_ids=slice(None,joint_ids=slice(None, None,None, None),None), fixed_tendon_names=None,fixed_tendon_names=None, fixed_tendon_ids=slice(None,fixed_tendon_ids=slice(None, None,None, None),None), body_names=None,body_names=None, body_ids=slice(None,body_ids=slice(None, None,None, None),None), object_collection_names=None,object_collection_names=None, object_collection_ids=slice(None,object_collection_ids=slice(None, None,None, None),None), preserve_order=False)preserve_order=False))) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

The joint positions of the asset normalized with the asset’s joint limits.


Note: Only the joints configured in asset_cfg.joint_ids will have their normalized positions returned.


```python
isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.joint_veljoint_veljoint_vel((envenvenv::: ManagerBasedEnvManagerBasedEnvManagerBasedEnv, asset_cfgasset_cfgasset_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg === SceneEntityCfg(name='robot', joint_names=None, joint_ids=slice(None, None, None), fixed_tendon_names=None, fixed_tendon_ids=slice(None, None, None), body_names=None, body_ids=slice(None, None, None), object_collection_names=None, object_collection_ids=slice(None, None, None), preserve_order=False)SceneEntityCfg(name='robot',SceneEntityCfg(name='robot', joint_names=None,joint_names=None, joint_ids=slice(None,joint_ids=slice(None, None,None, None),None), fixed_tendon_names=None,fixed_tendon_names=None, fixed_tendon_ids=slice(None,fixed_tendon_ids=slice(None, None,None, None),None), body_names=None,body_names=None, body_ids=slice(None,body_ids=slice(None, None,None, None),None), object_collection_names=None,object_collection_names=None, object_collection_ids=slice(None,object_collection_ids=slice(None, None,None, None),None), preserve_order=False)preserve_order=False)))[source][source][source]
```

The joint velocities of the asset.


Note: Only the joints configured in asset_cfg.joint_ids will have their velocities returned.


```python
isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.joint_vel_reljoint_vel_reljoint_vel_rel((envenvenv::: ManagerBasedEnvManagerBasedEnvManagerBasedEnv, asset_cfgasset_cfgasset_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg === SceneEntityCfg(name='robot', joint_names=None, joint_ids=slice(None, None, None), fixed_tendon_names=None, fixed_tendon_ids=slice(None, None, None), body_names=None, body_ids=slice(None, None, None), object_collection_names=None, object_collection_ids=slice(None, None, None), preserve_order=False)SceneEntityCfg(name='robot',SceneEntityCfg(name='robot', joint_names=None,joint_names=None, joint_ids=slice(None,joint_ids=slice(None, None,None, None),None), fixed_tendon_names=None,fixed_tendon_names=None, fixed_tendon_ids=slice(None,fixed_tendon_ids=slice(None, None,None, None),None), body_names=None,body_names=None, body_ids=slice(None,body_ids=slice(None, None,None, None),None), object_collection_names=None,object_collection_names=None, object_collection_ids=slice(None,object_collection_ids=slice(None, None,None, None),None), preserve_order=False)preserve_order=False)))[source][source][source]
```

The joint velocities of the asset w.r.t. the default joint velocities.


Note: Only the joints configured in asset_cfg.joint_ids will have their velocities returned.


```python
isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.joint_effortjoint_effortjoint_effort((envenvenv::: ManagerBasedEnvManagerBasedEnvManagerBasedEnv, asset_cfgasset_cfgasset_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg === SceneEntityCfg(name='robot', joint_names=None, joint_ids=slice(None, None, None), fixed_tendon_names=None, fixed_tendon_ids=slice(None, None, None), body_names=None, body_ids=slice(None, None, None), object_collection_names=None, object_collection_ids=slice(None, None, None), preserve_order=False)SceneEntityCfg(name='robot',SceneEntityCfg(name='robot', joint_names=None,joint_names=None, joint_ids=slice(None,joint_ids=slice(None, None,None, None),None), fixed_tendon_names=None,fixed_tendon_names=None, fixed_tendon_ids=slice(None,fixed_tendon_ids=slice(None, None,None, None),None), body_names=None,body_names=None, body_ids=slice(None,body_ids=slice(None, None,None, None),None), object_collection_names=None,object_collection_names=None, object_collection_ids=slice(None,object_collection_ids=slice(None, None,None, None),None), preserve_order=False)preserve_order=False))) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

The joint applied effort of the robot.


NOTE: Only the joints configured in asset_cfg.joint_ids will have their effort returned.


**Parameters:**
 — env – The environment. asset_cfg – The SceneEntity associated with this observation.


**Returns:**
 — The joint effort (N or N-m) for joint_names in asset_cfg, shape is [num_env,num_joints].


```python
isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.height_scanheight_scanheight_scan((envenvenv::: ManagerBasedEnvManagerBasedEnvManagerBasedEnv, sensor_cfgsensor_cfgsensor_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg, offsetoffsetoffset::: floatfloatfloat === 0.50.50.5)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Height scan from the given sensor w.r.t. the sensor’s frame.


The provided offset (Defaults to 0.5) is subtracted from the returned values.


```python
isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.body_incoming_wrenchbody_incoming_wrenchbody_incoming_wrench((envenvenv::: ManagerBasedEnvManagerBasedEnvManagerBasedEnv, asset_cfgasset_cfgasset_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Incoming spatial wrench on bodies of an articulation in the simulation world frame.


This is the 6-D wrench (force and torque) applied to the body link by the incoming joint force.


```python
isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.imu_orientationimu_orientationimu_orientation((envenvenv::: ManagerBasedEnvManagerBasedEnvManagerBasedEnv, asset_cfgasset_cfgasset_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg === SceneEntityCfg(name='imu', joint_names=None, joint_ids=slice(None, None, None), fixed_tendon_names=None, fixed_tendon_ids=slice(None, None, None), body_names=None, body_ids=slice(None, None, None), object_collection_names=None, object_collection_ids=slice(None, None, None), preserve_order=False)SceneEntityCfg(name='imu',SceneEntityCfg(name='imu', joint_names=None,joint_names=None, joint_ids=slice(None,joint_ids=slice(None, None,None, None),None), fixed_tendon_names=None,fixed_tendon_names=None, fixed_tendon_ids=slice(None,fixed_tendon_ids=slice(None, None,None, None),None), body_names=None,body_names=None, body_ids=slice(None,body_ids=slice(None, None,None, None),None), object_collection_names=None,object_collection_names=None, object_collection_ids=slice(None,object_collection_ids=slice(None, None,None, None),None), preserve_order=False)preserve_order=False))) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Imu sensor orientation in the simulation world frame.


**Parameters:**
 — env – The environment. asset_cfg – The SceneEntity associated with an IMU sensor. Defaults to SceneEntityCfg(“imu”).


**Returns:**
 — Orientation in the world frame in (w, x, y, z) quaternion form. Shape is (num_envs, 4).


```python
isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.imu_projected_gravityimu_projected_gravityimu_projected_gravity((envenvenv::: ManagerBasedEnvManagerBasedEnvManagerBasedEnv, asset_cfgasset_cfgasset_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg === SceneEntityCfg(name='imu', joint_names=None, joint_ids=slice(None, None, None), fixed_tendon_names=None, fixed_tendon_ids=slice(None, None, None), body_names=None, body_ids=slice(None, None, None), object_collection_names=None, object_collection_ids=slice(None, None, None), preserve_order=False)SceneEntityCfg(name='imu',SceneEntityCfg(name='imu', joint_names=None,joint_names=None, joint_ids=slice(None,joint_ids=slice(None, None,None, None),None), fixed_tendon_names=None,fixed_tendon_names=None, fixed_tendon_ids=slice(None,fixed_tendon_ids=slice(None, None,None, None),None), body_names=None,body_names=None, body_ids=slice(None,body_ids=slice(None, None,None, None),None), object_collection_names=None,object_collection_names=None, object_collection_ids=slice(None,object_collection_ids=slice(None, None,None, None),None), preserve_order=False)preserve_order=False))) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Imu sensor orientation w.r.t the env.scene.origin.


**Parameters:**
 — env – The environment. asset_cfg – The SceneEntity associated with an Imu sensor.


**Returns:**
 — Gravity projected on imu_frame, shape of torch.tensor is (num_env,3).


```python
isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.imu_ang_velimu_ang_velimu_ang_vel((envenvenv::: ManagerBasedEnvManagerBasedEnvManagerBasedEnv, asset_cfgasset_cfgasset_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg === SceneEntityCfg(name='imu', joint_names=None, joint_ids=slice(None, None, None), fixed_tendon_names=None, fixed_tendon_ids=slice(None, None, None), body_names=None, body_ids=slice(None, None, None), object_collection_names=None, object_collection_ids=slice(None, None, None), preserve_order=False)SceneEntityCfg(name='imu',SceneEntityCfg(name='imu', joint_names=None,joint_names=None, joint_ids=slice(None,joint_ids=slice(None, None,None, None),None), fixed_tendon_names=None,fixed_tendon_names=None, fixed_tendon_ids=slice(None,fixed_tendon_ids=slice(None, None,None, None),None), body_names=None,body_names=None, body_ids=slice(None,body_ids=slice(None, None,None, None),None), object_collection_names=None,object_collection_names=None, object_collection_ids=slice(None,object_collection_ids=slice(None, None,None, None),None), preserve_order=False)preserve_order=False))) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Imu sensor angular velocity w.r.t. environment origin expressed in the sensor frame.


**Parameters:**
 — env – The environment. asset_cfg – The SceneEntity associated with an IMU sensor. Defaults to SceneEntityCfg(“imu”).


**Returns:**
 — The angular velocity (rad/s) in the sensor frame. Shape is (num_envs, 3).


```python
isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.imu_lin_accimu_lin_accimu_lin_acc((envenvenv::: ManagerBasedEnvManagerBasedEnvManagerBasedEnv, asset_cfgasset_cfgasset_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg === SceneEntityCfg(name='imu', joint_names=None, joint_ids=slice(None, None, None), fixed_tendon_names=None, fixed_tendon_ids=slice(None, None, None), body_names=None, body_ids=slice(None, None, None), object_collection_names=None, object_collection_ids=slice(None, None, None), preserve_order=False)SceneEntityCfg(name='imu',SceneEntityCfg(name='imu', joint_names=None,joint_names=None, joint_ids=slice(None,joint_ids=slice(None, None,None, None),None), fixed_tendon_names=None,fixed_tendon_names=None, fixed_tendon_ids=slice(None,fixed_tendon_ids=slice(None, None,None, None),None), body_names=None,body_names=None, body_ids=slice(None,body_ids=slice(None, None,None, None),None), object_collection_names=None,object_collection_names=None, object_collection_ids=slice(None,object_collection_ids=slice(None, None,None, None),None), preserve_order=False)preserve_order=False))) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Imu sensor linear acceleration w.r.t. the environment origin expressed in sensor frame.


**Parameters:**
 — env – The environment. asset_cfg – The SceneEntity associated with an IMU sensor. Defaults to SceneEntityCfg(“imu”).


**Returns:**
 — The linear acceleration (m/s^2) in the sensor frame. Shape is (num_envs, 3).


```python
isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.imageimageimage((envenvenv::: ManagerBasedEnvManagerBasedEnvManagerBasedEnv, sensor_cfgsensor_cfgsensor_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg === SceneEntityCfg(name='tiled_camera', joint_names=None, joint_ids=slice(None, None, None), fixed_tendon_names=None, fixed_tendon_ids=slice(None, None, None), body_names=None, body_ids=slice(None, None, None), object_collection_names=None, object_collection_ids=slice(None, None, None), preserve_order=False)SceneEntityCfg(name='tiled_camera',SceneEntityCfg(name='tiled_camera', joint_names=None,joint_names=None, joint_ids=slice(None,joint_ids=slice(None, None,None, None),None), fixed_tendon_names=None,fixed_tendon_names=None, fixed_tendon_ids=slice(None,fixed_tendon_ids=slice(None, None,None, None),None), body_names=None,body_names=None, body_ids=slice(None,body_ids=slice(None, None,None, None),None), object_collection_names=None,object_collection_names=None, object_collection_ids=slice(None,object_collection_ids=slice(None, None,None, None),None), preserve_order=False)preserve_order=False), data_typedata_typedata_type::: strstrstr === 'rgb''rgb''rgb', convert_perspective_to_orthogonalconvert_perspective_to_orthogonalconvert_perspective_to_orthogonal::: boolboolbool === FalseFalseFalse, normalizenormalizenormalize::: boolboolbool === TrueTrueTrue)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Images of a specific datatype from the camera sensor.


If the flag normalize is True, post-processing of the images are performed based on their data-types:


- “rgb”: Scales the image to (0, 1) and subtracts with the mean of the current image batch.

- “depth” or “distance_to_camera” or “distance_to_plane”: Replaces infinity values with zero.


**Parameters:**
 — env – The environment the cameras are placed within. sensor_cfg – The desired sensor to read from. Defaults to SceneEntityCfg(“tiled_camera”). data_type – The data type to pull from the desired camera. Defaults to “rgb”. convert_perspective_to_orthogonal – Whether to orthogonalize perspective depth images. This is used only when the data type is “distance_to_camera”. Defaults to False. normalize – Whether to normalize the images. This depends on the selected data type. Defaults to True.


**Returns:**
 — The images produced at the last time-step


```python
classclassclass isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.image_featuresimage_featuresimage_features[source][source][source]
```

Extracted image features from a pre-trained frozen encoder.


This term uses models from the model zoo in PyTorch and extracts features from the images.


It calls the image()image() function to get the images and then processes them using the model zoo.


A user can provide their own model zoo configuration to use different models for feature extraction. The model zoo configuration should be a dictionary that maps different model names to a dictionary that defines the model, preprocess and inference functions. The dictionary should have the following entries:


- “model”: A callable that returns the model when invoked without arguments.

- “reset”: A callable that resets the model. This is useful when the model has a state that needs to be reset.

- “inference”: A callable that, when given the model and the images, returns the extracted features.


If the model zoo configuration is not provided, the default model zoo configurations are used. The default model zoo configurations include the models from Theia [SSM+24SSM+24] and ResNet [HZRS16HZRS16]. These models are loaded from Hugging-Face transformersHugging-Face transformers and PyTorch torchvisionPyTorch torchvision respectively.


**Parameters:**
 — sensor_cfg – The sensor configuration to poll. Defaults to SceneEntityCfg(“tiled_camera”). data_type – The sensor data type. Defaults to “rgb”. convert_perspective_to_orthogonal – Whether to orthogonalize perspective depth images. This is used only when the data type is “distance_to_camera”. Defaults to False. model_zoo_cfg – A user-defined dictionary that maps different model names to their respective configurations. Defaults to None. If None, the default model zoo configurations are used. model_name – The name of the model to use for inference. Defaults to “resnet18”. model_device – The device to store and infer the model on. This is useful when offloading the computation from the environment simulation device. Defaults to the environment device. inference_kwargs – Additional keyword arguments to pass to the inference function. Defaults to None, which means no additional arguments are passed.


**Returns:**
 — The extracted features tensor. Shape is (num_envs, feature_dim).


**Raises:**
 — ValueErrorValueError – When the model name is not found in the provided model zoo configuration. ValueErrorValueError – When the model name is not found in the default model zoo configuration.


Methods:


__init____init__(cfg, env) Initialize the manager term. resetreset([env_ids]) Resets the manager term.


```python
__init____init____init__((cfgcfgcfg::: ObservationTermCfgObservationTermCfgObservationTermCfg, envenvenv::: ManagerBasedEnvManagerBasedEnvManagerBasedEnv))[source][source][source]
```

Initialize the manager term.


**Parameters:**
 — cfg – The configuration object. env – The environment instance.


```python
resetresetreset((env_idsenv_idsenv_ids::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone))[source][source][source]
```

Resets the manager term.


**Parameters:**
 — env_ids – The environment ids. Defaults to None, in which case all environments are considered.


```python
isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.last_actionlast_actionlast_action((envenvenv::: ManagerBasedEnvManagerBasedEnvManagerBasedEnv, action_nameaction_nameaction_name::: str | Nonestrstr ||| NoneNone === NoneNoneNone)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

The last input action to the environment.


The name of the action term for which the action is required. If None, the entire action tensor is returned.


```python
isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.generated_commandsgenerated_commandsgenerated_commands((envenvenv::: ManagerBasedRLEnvManagerBasedRLEnvManagerBasedRLEnv, command_namecommand_namecommand_name::: str | Nonestrstr ||| NoneNone === NoneNoneNone)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

The generated command from command term in the command manager with the given name.


```python
isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.current_time_scurrent_time_scurrent_time_s((envenvenv::: ManagerBasedRLEnvManagerBasedRLEnvManagerBasedRLEnv)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

The current time in the episode (in seconds).


```python
isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.isaaclab.envs.mdp.observations.remaining_time_sremaining_time_sremaining_time_s((envenvenv::: ManagerBasedRLEnvManagerBasedRLEnvManagerBasedRLEnv)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

The maximum time remaining in the episode (in seconds).


## Actions


Various action terms that can be used in the environment.


**
Classes:
**


| JointActionCfgJointActionCfg | Configuration for the base joint action term. |

|---|---|

| JointPositionActionCfgJointPositionActionCfg | Configuration for the joint position action term. |

| RelativeJointPositionActionCfgRelativeJointPositionActionCfg | Configuration for the relative joint position action term. |

| JointVelocityActionCfgJointVelocityActionCfg | Configuration for the joint velocity action term. |

| JointEffortActionCfgJointEffortActionCfg | Configuration for the joint effort action term. |

| JointPositionToLimitsActionCfgJointPositionToLimitsActionCfg | Configuration for the bounded joint position action term. |

| EMAJointPositionToLimitsActionCfgEMAJointPositionToLimitsActionCfg | Configuration for the exponential moving average (EMA) joint position action term. |

| BinaryJointActionCfgBinaryJointActionCfg | Configuration for the base binary joint action term. |

| BinaryJointPositionActionCfgBinaryJointPositionActionCfg | Configuration for the binary joint position action term. |

| BinaryJointVelocityActionCfgBinaryJointVelocityActionCfg | Configuration for the binary joint velocity action term. |

| AbsBinaryJointPositionActionCfgAbsBinaryJointPositionActionCfg | Configuration for the absolute binary joint position action term. |

| NonHolonomicActionCfgNonHolonomicActionCfg | Configuration for the non-holonomic action term with dummy joints at the base. |

| DifferentialInverseKinematicsActionCfgDifferentialInverseKinematicsActionCfg | Configuration for inverse differential kinematics action term. |

| OperationalSpaceControllerActionCfgOperationalSpaceControllerActionCfg | Configuration for operational space controller action term. |

| SurfaceGripperBinaryActionCfgSurfaceGripperBinaryActionCfg | Configuration for the binary surface gripper action term. |


```python
classclassclass isaaclab.envs.mdp.actions.actions_cfg.isaaclab.envs.mdp.actions.actions_cfg.isaaclab.envs.mdp.actions.actions_cfg.JointActionCfgJointActionCfgJointActionCfg[source][source][source]
```

Bases: ActionTermCfgActionTermCfg


Configuration for the base joint action term.


See JointAction for more details.


Attributes:


joint_namesjoint_names List of joint names or regex expressions that the action will be mapped to. scalescale Scale factor for the action (float or dict of regex expressions). offsetoffset Offset factor for the action (float or dict of regex expressions). preserve_orderpreserve_order Whether to preserve the order of the joint names in the action output. asset_nameasset_name The name of the scene entity. debug_visdebug_vis Whether to visualize debug information. clipclip Clip range for the action (dict of regex expressions).


```python
joint_namesjoint_namesjoint_names::: listlist[[[strstr]]]
```

List of joint names or regex expressions that the action will be mapped to.


```python
scalescalescale::: floatfloat ||| dictdict[[[strstr,,, floatfloat]]]
```

Scale factor for the action (float or dict of regex expressions). Defaults to 1.0.


```python
offsetoffsetoffset::: floatfloat ||| dictdict[[[strstr,,, floatfloat]]]
```

Offset factor for the action (float or dict of regex expressions). Defaults to 0.0.


```python
preserve_orderpreserve_orderpreserve_order::: boolbool
```

Whether to preserve the order of the joint names in the action output. Defaults to False.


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


```python
classclassclass isaaclab.envs.mdp.actions.actions_cfg.isaaclab.envs.mdp.actions.actions_cfg.isaaclab.envs.mdp.actions.actions_cfg.JointPositionActionCfgJointPositionActionCfgJointPositionActionCfg[source][source][source]
```

Bases: JointActionCfgJointActionCfg


Configuration for the joint position action term.


See JointPositionAction for more details.


Attributes:


use_default_offsetuse_default_offset Whether to use default joint positions configured in the articulation asset as offset. asset_nameasset_name The name of the scene entity. debug_visdebug_vis Whether to visualize debug information. clipclip Clip range for the action (dict of regex expressions). joint_namesjoint_names List of joint names or regex expressions that the action will be mapped to. scalescale Scale factor for the action (float or dict of regex expressions). offsetoffset Offset factor for the action (float or dict of regex expressions). preserve_orderpreserve_order Whether to preserve the order of the joint names in the action output.


```python
use_default_offsetuse_default_offsetuse_default_offset::: boolbool
```

Whether to use default joint positions configured in the articulation asset as offset. Defaults to True.


If True, this flag results in overwriting the values of offsetoffset to the default joint positions from the articulation asset.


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


```python
joint_namesjoint_namesjoint_names::: listlist[[[strstr]]]
```

List of joint names or regex expressions that the action will be mapped to.


```python
scalescalescale::: floatfloat ||| dictdict[[[strstr,,, floatfloat]]]
```

Scale factor for the action (float or dict of regex expressions). Defaults to 1.0.


```python
offsetoffsetoffset::: floatfloat ||| dictdict[[[strstr,,, floatfloat]]]
```

Offset factor for the action (float or dict of regex expressions). Defaults to 0.0.


```python
preserve_orderpreserve_orderpreserve_order::: boolbool
```

Whether to preserve the order of the joint names in the action output. Defaults to False.


```python
classclassclass isaaclab.envs.mdp.actions.actions_cfg.isaaclab.envs.mdp.actions.actions_cfg.isaaclab.envs.mdp.actions.actions_cfg.RelativeJointPositionActionCfgRelativeJointPositionActionCfgRelativeJointPositionActionCfg[source][source][source]
```

Bases: JointActionCfgJointActionCfg


Configuration for the relative joint position action term.


See RelativeJointPositionAction for more details.


Attributes:


use_zero_offsetuse_zero_offset Whether to ignore the offset defined in articulation asset. asset_nameasset_name The name of the scene entity. debug_visdebug_vis Whether to visualize debug information. clipclip Clip range for the action (dict of regex expressions). joint_namesjoint_names List of joint names or regex expressions that the action will be mapped to. scalescale Scale factor for the action (float or dict of regex expressions). offsetoffset Offset factor for the action (float or dict of regex expressions). preserve_orderpreserve_order Whether to preserve the order of the joint names in the action output.


```python
use_zero_offsetuse_zero_offsetuse_zero_offset::: boolbool
```

Whether to ignore the offset defined in articulation asset. Defaults to True.


If True, this flag results in overwriting the values of offsetoffset to zero.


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


```python
joint_namesjoint_namesjoint_names::: listlist[[[strstr]]]
```

List of joint names or regex expressions that the action will be mapped to.


```python
scalescalescale::: floatfloat ||| dictdict[[[strstr,,, floatfloat]]]
```

Scale factor for the action (float or dict of regex expressions). Defaults to 1.0.


```python
offsetoffsetoffset::: floatfloat ||| dictdict[[[strstr,,, floatfloat]]]
```

Offset factor for the action (float or dict of regex expressions). Defaults to 0.0.


```python
preserve_orderpreserve_orderpreserve_order::: boolbool
```

Whether to preserve the order of the joint names in the action output. Defaults to False.


```python
classclassclass isaaclab.envs.mdp.actions.actions_cfg.isaaclab.envs.mdp.actions.actions_cfg.isaaclab.envs.mdp.actions.actions_cfg.JointVelocityActionCfgJointVelocityActionCfgJointVelocityActionCfg[source][source][source]
```

Bases: JointActionCfgJointActionCfg


Configuration for the joint velocity action term.


See JointVelocityAction for more details.


Attributes:


use_default_offsetuse_default_offset Whether to use default joint velocities configured in the articulation asset as offset. asset_nameasset_name The name of the scene entity. debug_visdebug_vis Whether to visualize debug information. clipclip Clip range for the action (dict of regex expressions). joint_namesjoint_names List of joint names or regex expressions that the action will be mapped to. scalescale Scale factor for the action (float or dict of regex expressions). offsetoffset Offset factor for the action (float or dict of regex expressions). preserve_orderpreserve_order Whether to preserve the order of the joint names in the action output.


```python
use_default_offsetuse_default_offsetuse_default_offset::: boolbool
```

Whether to use default joint velocities configured in the articulation asset as offset. Defaults to True.


This overrides the settings from offsetoffset if set to True.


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


```python
joint_namesjoint_namesjoint_names::: listlist[[[strstr]]]
```

List of joint names or regex expressions that the action will be mapped to.


```python
scalescalescale::: floatfloat ||| dictdict[[[strstr,,, floatfloat]]]
```

Scale factor for the action (float or dict of regex expressions). Defaults to 1.0.


```python
offsetoffsetoffset::: floatfloat ||| dictdict[[[strstr,,, floatfloat]]]
```

Offset factor for the action (float or dict of regex expressions). Defaults to 0.0.


```python
preserve_orderpreserve_orderpreserve_order::: boolbool
```

Whether to preserve the order of the joint names in the action output. Defaults to False.


```python
classclassclass isaaclab.envs.mdp.actions.actions_cfg.isaaclab.envs.mdp.actions.actions_cfg.isaaclab.envs.mdp.actions.actions_cfg.JointEffortActionCfgJointEffortActionCfgJointEffortActionCfg[source][source][source]
```

Bases: JointActionCfgJointActionCfg


Configuration for the joint effort action term.


See JointEffortAction for more details.


Attributes:


asset_nameasset_name The name of the scene entity. debug_visdebug_vis Whether to visualize debug information. clipclip Clip range for the action (dict of regex expressions). joint_namesjoint_names List of joint names or regex expressions that the action will be mapped to. scalescale Scale factor for the action (float or dict of regex expressions). offsetoffset Offset factor for the action (float or dict of regex expressions). preserve_orderpreserve_order Whether to preserve the order of the joint names in the action output.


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


```python
joint_namesjoint_namesjoint_names::: listlist[[[strstr]]]
```

List of joint names or regex expressions that the action will be mapped to.


```python
scalescalescale::: floatfloat ||| dictdict[[[strstr,,, floatfloat]]]
```

Scale factor for the action (float or dict of regex expressions). Defaults to 1.0.


```python
offsetoffsetoffset::: floatfloat ||| dictdict[[[strstr,,, floatfloat]]]
```

Offset factor for the action (float or dict of regex expressions). Defaults to 0.0.


```python
preserve_orderpreserve_orderpreserve_order::: boolbool
```

Whether to preserve the order of the joint names in the action output. Defaults to False.


```python
classclassclass isaaclab.envs.mdp.actions.actions_cfg.isaaclab.envs.mdp.actions.actions_cfg.isaaclab.envs.mdp.actions.actions_cfg.JointPositionToLimitsActionCfgJointPositionToLimitsActionCfgJointPositionToLimitsActionCfg[source][source][source]
```

Bases: ActionTermCfgActionTermCfg


Configuration for the bounded joint position action term.


See JointPositionToLimitsAction for more details.


Attributes:


joint_namesjoint_names List of joint names or regex expressions that the action will be mapped to. scalescale Scale factor for the action (float or dict of regex expressions). rescale_to_limitsrescale_to_limits Whether to rescale the action to the joint limits. preserve_orderpreserve_order Whether to preserve the order of the joint names in the action output. asset_nameasset_name The name of the scene entity. debug_visdebug_vis Whether to visualize debug information. clipclip Clip range for the action (dict of regex expressions).


```python
joint_namesjoint_namesjoint_names::: listlist[[[strstr]]]
```

List of joint names or regex expressions that the action will be mapped to.


```python
scalescalescale::: floatfloat ||| dictdict[[[strstr,,, floatfloat]]]
```

Scale factor for the action (float or dict of regex expressions). Defaults to 1.0.


```python
rescale_to_limitsrescale_to_limitsrescale_to_limits::: boolbool
```

Whether to rescale the action to the joint limits. Defaults to True.


If True, the input actions are rescaled to the joint limits, i.e., the action value in the range [-1, 1] corresponds to the joint lower and upper limits respectively.


> **Note** This operation is performed after applying the scale factor.


```python
preserve_orderpreserve_orderpreserve_order::: boolbool
```

Whether to preserve the order of the joint names in the action output. Defaults to False.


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


```python
classclassclass isaaclab.envs.mdp.actions.actions_cfg.isaaclab.envs.mdp.actions.actions_cfg.isaaclab.envs.mdp.actions.actions_cfg.EMAJointPositionToLimitsActionCfgEMAJointPositionToLimitsActionCfgEMAJointPositionToLimitsActionCfg[source][source][source]
```

Bases: JointPositionToLimitsActionCfgJointPositionToLimitsActionCfg


Configuration for the exponential moving average (EMA) joint position action term.


See EMAJointPositionToLimitsAction for more details.


Attributes:


alphaalpha The weight for the moving average (float or dict of regex expressions). asset_nameasset_name The name of the scene entity. debug_visdebug_vis Whether to visualize debug information. clipclip Clip range for the action (dict of regex expressions). joint_namesjoint_names List of joint names or regex expressions that the action will be mapped to. scalescale Scale factor for the action (float or dict of regex expressions). rescale_to_limitsrescale_to_limits Whether to rescale the action to the joint limits. preserve_orderpreserve_order Whether to preserve the order of the joint names in the action output.


```python
alphaalphaalpha::: floatfloat ||| dictdict[[[strstr,,, floatfloat]]]
```

The weight for the moving average (float or dict of regex expressions). Defaults to 1.0.


If set to 1.0, the processed action is applied directly without any moving average window.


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


```python
joint_namesjoint_namesjoint_names::: listlist[[[strstr]]]
```

List of joint names or regex expressions that the action will be mapped to.


```python
scalescalescale::: floatfloat ||| dictdict[[[strstr,,, floatfloat]]]
```

Scale factor for the action (float or dict of regex expressions). Defaults to 1.0.


```python
rescale_to_limitsrescale_to_limitsrescale_to_limits::: boolbool
```

Whether to rescale the action to the joint limits. Defaults to True.


If True, the input actions are rescaled to the joint limits, i.e., the action value in the range [-1, 1] corresponds to the joint lower and upper limits respectively.


> **Note** This operation is performed after applying the scale factor.


```python
preserve_orderpreserve_orderpreserve_order::: boolbool
```

Whether to preserve the order of the joint names in the action output. Defaults to False.


```python
classclassclass isaaclab.envs.mdp.actions.actions_cfg.isaaclab.envs.mdp.actions.actions_cfg.isaaclab.envs.mdp.actions.actions_cfg.BinaryJointActionCfgBinaryJointActionCfgBinaryJointActionCfg[source][source][source]
```

Bases: ActionTermCfgActionTermCfg


Configuration for the base binary joint action term.


See BinaryJointAction for more details.


Attributes:


joint_namesjoint_names List of joint names or regex expressions that the action will be mapped to. open_command_expropen_command_expr The joint command to move to open configuration. close_command_exprclose_command_expr The joint command to move to close configuration. asset_nameasset_name The name of the scene entity. debug_visdebug_vis Whether to visualize debug information. clipclip Clip range for the action (dict of regex expressions).


```python
joint_namesjoint_namesjoint_names::: listlist[[[strstr]]]
```

List of joint names or regex expressions that the action will be mapped to.


```python
open_command_expropen_command_expropen_command_expr::: dictdict[[[strstr,,, floatfloat]]]
```

The joint command to move to open configuration.


```python
close_command_exprclose_command_exprclose_command_expr::: dictdict[[[strstr,,, floatfloat]]]
```

The joint command to move to close configuration.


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


```python
classclassclass isaaclab.envs.mdp.actions.actions_cfg.isaaclab.envs.mdp.actions.actions_cfg.isaaclab.envs.mdp.actions.actions_cfg.BinaryJointPositionActionCfgBinaryJointPositionActionCfgBinaryJointPositionActionCfg[source][source][source]
```

Bases: BinaryJointActionCfgBinaryJointActionCfg


Configuration for the binary joint position action term.


See BinaryJointPositionAction for more details.


Attributes:


asset_nameasset_name The name of the scene entity. debug_visdebug_vis Whether to visualize debug information. clipclip Clip range for the action (dict of regex expressions). joint_namesjoint_names List of joint names or regex expressions that the action will be mapped to. open_command_expropen_command_expr The joint command to move to open configuration. close_command_exprclose_command_expr The joint command to move to close configuration.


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


```python
joint_namesjoint_namesjoint_names::: listlist[[[strstr]]]
```

List of joint names or regex expressions that the action will be mapped to.


```python
open_command_expropen_command_expropen_command_expr::: dictdict[[[strstr,,, floatfloat]]]
```

The joint command to move to open configuration.


```python
close_command_exprclose_command_exprclose_command_expr::: dictdict[[[strstr,,, floatfloat]]]
```

The joint command to move to close configuration.


```python
classclassclass isaaclab.envs.mdp.actions.actions_cfg.isaaclab.envs.mdp.actions.actions_cfg.isaaclab.envs.mdp.actions.actions_cfg.BinaryJointVelocityActionCfgBinaryJointVelocityActionCfgBinaryJointVelocityActionCfg[source][source][source]
```

Bases: BinaryJointActionCfgBinaryJointActionCfg


Configuration for the binary joint velocity action term.


See BinaryJointVelocityAction for more details.


Attributes:


asset_nameasset_name The name of the scene entity. debug_visdebug_vis Whether to visualize debug information. clipclip Clip range for the action (dict of regex expressions). joint_namesjoint_names List of joint names or regex expressions that the action will be mapped to. open_command_expropen_command_expr The joint command to move to open configuration. close_command_exprclose_command_expr The joint command to move to close configuration.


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


```python
joint_namesjoint_namesjoint_names::: listlist[[[strstr]]]
```

List of joint names or regex expressions that the action will be mapped to.


```python
open_command_expropen_command_expropen_command_expr::: dictdict[[[strstr,,, floatfloat]]]
```

The joint command to move to open configuration.


```python
close_command_exprclose_command_exprclose_command_expr::: dictdict[[[strstr,,, floatfloat]]]
```

The joint command to move to close configuration.


```python
classclassclass isaaclab.envs.mdp.actions.actions_cfg.isaaclab.envs.mdp.actions.actions_cfg.isaaclab.envs.mdp.actions.actions_cfg.AbsBinaryJointPositionActionCfgAbsBinaryJointPositionActionCfgAbsBinaryJointPositionActionCfg[source][source][source]
```

Bases: ActionTermCfgActionTermCfg


Configuration for the absolute binary joint position action term.


This action term is used for robust grasping by converting continuous gripper joint position actions into binary open/close commands. Unlike directly applying continuous gripper joint position actions, this class applies a threshold-based decision mechanism to determine whether to open or close the gripper.


The action works by: 1. Taking a continuous input action value 2. Comparing it against a configurable threshold 3. Mapping the result to either open or close commands based on the threshold comparison 4. Applying the corresponding gripper open/close commands


This approach provides more predictable and stable grasping behavior compared to directly applying continuous gripper joint position actions.


See AbsBinaryJointPositionAction for more details.


Attributes:


joint_namesjoint_names List of joint names or regex expressions that the action will be mapped to. open_command_expropen_command_expr The joint command to move to open configuration. close_command_exprclose_command_expr The joint command to move to close configuration. thresholdthreshold The threshold for the binary action. positive_thresholdpositive_threshold Whether to use positive (Open actions > Close actions) threshold. asset_nameasset_name The name of the scene entity. debug_visdebug_vis Whether to visualize debug information. clipclip Clip range for the action (dict of regex expressions).


```python
joint_namesjoint_namesjoint_names::: listlist[[[strstr]]]
```

List of joint names or regex expressions that the action will be mapped to.


```python
open_command_expropen_command_expropen_command_expr::: dictdict[[[strstr,,, floatfloat]]]
```

The joint command to move to open configuration.


```python
close_command_exprclose_command_exprclose_command_expr::: dictdict[[[strstr,,, floatfloat]]]
```

The joint command to move to close configuration.


```python
thresholdthresholdthreshold::: floatfloat
```

The threshold for the binary action. Defaults to 0.5.


```python
positive_thresholdpositive_thresholdpositive_threshold::: boolbool
```

Whether to use positive (Open actions > Close actions) threshold. Defaults to True.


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


```python
classclassclass isaaclab.envs.mdp.actions.actions_cfg.isaaclab.envs.mdp.actions.actions_cfg.isaaclab.envs.mdp.actions.actions_cfg.NonHolonomicActionCfgNonHolonomicActionCfgNonHolonomicActionCfg[source][source][source]
```

Bases: ActionTermCfgActionTermCfg


Configuration for the non-holonomic action term with dummy joints at the base.


See NonHolonomicAction for more details.


Attributes:


body_namebody_name Name of the body which has the dummy mechanism connected to. x_joint_namex_joint_name The dummy joint name in the x direction. y_joint_namey_joint_name The dummy joint name in the y direction. yaw_joint_nameyaw_joint_name The dummy joint name in the yaw direction. scalescale Scale factor for the action. offsetoffset Offset factor for the action. asset_nameasset_name The name of the scene entity. debug_visdebug_vis Whether to visualize debug information. clipclip Clip range for the action (dict of regex expressions).


```python
body_namebody_namebody_name::: strstr
```

Name of the body which has the dummy mechanism connected to.


```python
x_joint_namex_joint_namex_joint_name::: strstr
```

The dummy joint name in the x direction.


```python
y_joint_namey_joint_namey_joint_name::: strstr
```

The dummy joint name in the y direction.


```python
yaw_joint_nameyaw_joint_nameyaw_joint_name::: strstr
```

The dummy joint name in the yaw direction.


```python
scalescalescale::: tupletuple[[[floatfloat,,, floatfloat]]]
```

Scale factor for the action. Defaults to (1.0, 1.0).


```python
offsetoffsetoffset::: tupletuple[[[floatfloat,,, floatfloat]]]
```

Offset factor for the action. Defaults to (0.0, 0.0).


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


```python
classclassclass isaaclab.envs.mdp.actions.actions_cfg.isaaclab.envs.mdp.actions.actions_cfg.isaaclab.envs.mdp.actions.actions_cfg.DifferentialInverseKinematicsActionCfgDifferentialInverseKinematicsActionCfgDifferentialInverseKinematicsActionCfg[source][source][source]
```

Bases: ActionTermCfgActionTermCfg


Configuration for inverse differential kinematics action term.


See DifferentialInverseKinematicsAction for more details.


Classes:


OffsetCfgOffsetCfg The offset pose from parent frame to child frame.


Attributes:


asset_nameasset_name The name of the scene entity. debug_visdebug_vis Whether to visualize debug information. clipclip Clip range for the action (dict of regex expressions). joint_namesjoint_names List of joint names or regex expressions that the action will be mapped to. body_namebody_name Name of the body or frame for which IK is performed. body_offsetbody_offset Offset of target frame w.r.t. scalescale Scale factor for the action. controllercontroller The configuration for the differential IK controller.


```python
classclassclass OffsetCfgOffsetCfgOffsetCfg[source][source][source]
```

Bases: objectobject


The offset pose from parent frame to child frame.


On many robots, end-effector frames are fictitious frames that do not have a corresponding rigid body. In such cases, it is easier to define this transform w.r.t. their parent rigid body. For instance, for the Franka Emika arm, the end-effector is defined at an offset to the the “panda_hand” frame.


Attributes:


pospos Translation w.r.t. rotrot Quaternion rotation (w, x, y, z) w.r.t.


```python
pospospos::: tupletuple[[[floatfloat,,, floatfloat,,, floatfloat]]]
```

Translation w.r.t. the parent frame. Defaults to (0.0, 0.0, 0.0).


```python
rotrotrot::: tupletuple[[[floatfloat,,, floatfloat,,, floatfloat,,, floatfloat]]]
```

Quaternion rotation (w, x, y, z) w.r.t. the parent frame. Defaults to (1.0, 0.0, 0.0, 0.0).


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


```python
joint_namesjoint_namesjoint_names::: listlist[[[strstr]]]
```

List of joint names or regex expressions that the action will be mapped to.


```python
body_namebody_namebody_name::: strstr
```

Name of the body or frame for which IK is performed.


```python
body_offsetbody_offsetbody_offset::: OffsetCfgOffsetCfg ||| NoneNone
```

Offset of target frame w.r.t. to the body frame. Defaults to None, in which case no offset is applied.


```python
scalescalescale::: floatfloat ||| tupletuple[[[floatfloat,,, .........]]]
```

Scale factor for the action. Defaults to 1.0.


```python
controllercontrollercontroller::: DifferentialIKControllerCfgDifferentialIKControllerCfg
```

The configuration for the differential IK controller.


```python
classclassclass isaaclab.envs.mdp.actions.actions_cfg.isaaclab.envs.mdp.actions.actions_cfg.isaaclab.envs.mdp.actions.actions_cfg.OperationalSpaceControllerActionCfgOperationalSpaceControllerActionCfgOperationalSpaceControllerActionCfg[source][source][source]
```

Bases: ActionTermCfgActionTermCfg


Configuration for operational space controller action term.


See OperationalSpaceControllerAction for more details.


Attributes:


asset_nameasset_name The name of the scene entity. debug_visdebug_vis Whether to visualize debug information. clipclip Clip range for the action (dict of regex expressions). joint_namesjoint_names List of joint names or regex expressions that the action will be mapped to. body_namebody_name Name of the body or frame for which motion/force control is performed. body_offsetbody_offset Offset of target frame w.r.t. task_frame_rel_pathtask_frame_rel_path The path of a RigidObject, relative to the sub-environment, representing task frame. controller_cfgcontroller_cfg The configuration for the operational space controller. position_scaleposition_scale Scale factor for the position targets. orientation_scaleorientation_scale Scale factor for the orientation (quad for pose_abs or axis-angle for pose_rel). wrench_scalewrench_scale Scale factor for the wrench targets. stiffness_scalestiffness_scale Scale factor for the stiffness commands. damping_ratio_scaledamping_ratio_scale Scale factor for the damping ratio commands. nullspace_joint_pos_targetnullspace_joint_pos_target "none", "zero", "default", "center".


Classes:


OffsetCfgOffsetCfg The offset pose from parent frame to child frame.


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


```python
classclassclass OffsetCfgOffsetCfgOffsetCfg[source][source][source]
```

Bases: objectobject


The offset pose from parent frame to child frame.


On many robots, end-effector frames are fictitious frames that do not have a corresponding rigid body. In such cases, it is easier to define this transform w.r.t. their parent rigid body. For instance, for the Franka Emika arm, the end-effector is defined at an offset to the the “panda_hand” frame.


Attributes:


pospos Translation w.r.t. rotrot Quaternion rotation (w, x, y, z) w.r.t.


```python
pospospos::: tupletuple[[[floatfloat,,, floatfloat,,, floatfloat]]]
```

Translation w.r.t. the parent frame. Defaults to (0.0, 0.0, 0.0).


```python
rotrotrot::: tupletuple[[[floatfloat,,, floatfloat,,, floatfloat,,, floatfloat]]]
```

Quaternion rotation (w, x, y, z) w.r.t. the parent frame. Defaults to (1.0, 0.0, 0.0, 0.0).


```python
joint_namesjoint_namesjoint_names::: listlist[[[strstr]]]
```

List of joint names or regex expressions that the action will be mapped to.


```python
body_namebody_namebody_name::: strstr
```

Name of the body or frame for which motion/force control is performed.


```python
body_offsetbody_offsetbody_offset::: OffsetCfgOffsetCfg ||| NoneNone
```

Offset of target frame w.r.t. to the body frame. Defaults to None, in which case no offset is applied.


```python
task_frame_rel_pathtask_frame_rel_pathtask_frame_rel_path::: strstr
```

The path of a RigidObject, relative to the sub-environment, representing task frame. Defaults to None.


```python
controller_cfgcontroller_cfgcontroller_cfg::: OperationalSpaceControllerCfgOperationalSpaceControllerCfg
```

The configuration for the operational space controller.


```python
position_scaleposition_scaleposition_scale::: floatfloat
```

Scale factor for the position targets. Defaults to 1.0.


```python
orientation_scaleorientation_scaleorientation_scale::: floatfloat
```

Scale factor for the orientation (quad for pose_abs or axis-angle for pose_rel). Defaults to 1.0.


```python
wrench_scalewrench_scalewrench_scale::: floatfloat
```

Scale factor for the wrench targets. Defaults to 1.0.


```python
stiffness_scalestiffness_scalestiffness_scale::: floatfloat
```

Scale factor for the stiffness commands. Defaults to 1.0.


```python
damping_ratio_scaledamping_ratio_scaledamping_ratio_scale::: floatfloat
```

Scale factor for the damping ratio commands. Defaults to 1.0.


```python
nullspace_joint_pos_targetnullspace_joint_pos_targetnullspace_joint_pos_target::: strstr
```

"none", "zero", "default", "center".


```python
Note: Functional only when nullspace_controlnullspace_control is set to "position""position" within the
```

OperationalSpaceControllerCfg.


**Type:**
 — The joint targets for the null-space control


```python
classclassclass isaaclab.envs.mdp.actions.actions_cfg.isaaclab.envs.mdp.actions.actions_cfg.isaaclab.envs.mdp.actions.actions_cfg.SurfaceGripperBinaryActionCfgSurfaceGripperBinaryActionCfgSurfaceGripperBinaryActionCfg[source][source][source]
```

Bases: ActionTermCfgActionTermCfg


Configuration for the binary surface gripper action term.


See SurfaceGripperBinaryAction for more details.


Attributes:


debug_visdebug_vis Whether to visualize debug information. clipclip Clip range for the action (dict of regex expressions). asset_nameasset_name Name of the surface gripper asset in the scene. open_commandopen_command The command value to open the gripper. close_commandclose_command The command value to close the gripper.


```python
debug_visdebug_visdebug_vis::: boolbool
```

Whether to visualize debug information. Defaults to False.


```python
clipclipclip::: dictdict[[[strstr,,, tupletuple]]] ||| NoneNone
```

Clip range for the action (dict of regex expressions). Defaults to None.


```python
asset_nameasset_nameasset_name::: strstr
```

Name of the surface gripper asset in the scene.


```python
open_commandopen_commandopen_command::: floatfloat
```

The command value to open the gripper. Defaults to -1.0.


```python
close_commandclose_commandclose_command::: floatfloat
```

The command value to close the gripper. Defaults to 1.0.


## Events


Common functions that can be used to enable different events.


Events include anything related to altering the simulation state. This includes changing the physics
materials, applying external forces, and resetting the state of the asset.


The functions can be passed to the
[isaaclab.managers.EventTermCfg](isaaclab.managers.html#isaaclab.managers.EventTermCfg)
 object to enable
the event introduced by the function.


**
Functions:
**


| randomize_rigid_body_scalerandomize_rigid_body_scale(env, env_ids, ...) | Randomize the scale of a rigid body asset in the USD stage. |

|---|---|

| randomize_rigid_body_comrandomize_rigid_body_com(env, env_ids, ...) | Randomize the center of mass (CoM) of rigid bodies by adding a random value sampled from the given ranges. |

| randomize_rigid_body_collider_offsetsrandomize_rigid_body_collider_offsets(env, ...) | Randomize the collider parameters of rigid bodies in an asset by adding, scaling, or setting random values. |

| randomize_physics_scene_gravityrandomize_physics_scene_gravity(env, ...[, ...]) | Randomize gravity by adding, scaling, or setting random values. |

| apply_external_force_torqueapply_external_force_torque(env, env_ids, ...) | Randomize the external forces and torques applied to the bodies. |

| push_by_setting_velocitypush_by_setting_velocity(env, env_ids, ...) | Push the asset by setting the root velocity to a random value within the given ranges. |

| reset_root_state_uniformreset_root_state_uniform(env, env_ids, ...) | Reset the asset root state to a random position and velocity uniformly within the given ranges. |

| reset_root_state_with_random_orientationreset_root_state_with_random_orientation(...) | Reset the asset root position and velocities sampled randomly within the given ranges and the asset root orientation sampled randomly from the SO(3). |

| reset_root_state_from_terrainreset_root_state_from_terrain(env, env_ids, ...) | Reset the asset root state by sampling a random valid pose from the terrain. |

| reset_joints_by_scalereset_joints_by_scale(env, env_ids, ...[, ...]) | Reset the robot joints by scaling the default position and velocity by the given ranges. |

| reset_joints_by_offsetreset_joints_by_offset(env, env_ids, ...[, ...]) | Reset the robot joints with offsets around the default position and velocity by the given ranges. |

| reset_nodal_state_uniformreset_nodal_state_uniform(env, env_ids, ...) | Reset the asset nodal state to a random position and velocity uniformly within the given ranges. |

| reset_scene_to_defaultreset_scene_to_default(env, env_ids[, ...]) | Reset the scene to the default state specified in the scene configuration. |


**
Classes:
**


| randomize_rigid_body_materialrandomize_rigid_body_material | Randomize the physics materials on all geometries of the asset. |

|---|---|

| randomize_rigid_body_massrandomize_rigid_body_mass | Randomize the mass of the bodies by adding, scaling, or setting random values. |

| randomize_actuator_gainsrandomize_actuator_gains | Randomize the actuator gains in an articulation by adding, scaling, or setting random values. |

| randomize_joint_parametersrandomize_joint_parameters | Randomize the simulated joint parameters of an articulation by adding, scaling, or setting random values. |

| randomize_fixed_tendon_parametersrandomize_fixed_tendon_parameters | Randomize the simulated fixed tendon parameters of an articulation by adding, scaling, or setting random values. |

| randomize_visual_texture_materialrandomize_visual_texture_material | Randomize the visual texture of bodies on an asset using Replicator API. |

| randomize_visual_colorrandomize_visual_color | Randomize the visual color of bodies on an asset using Replicator API. |


```python
isaaclab.envs.mdp.events.isaaclab.envs.mdp.events.isaaclab.envs.mdp.events.randomize_rigid_body_scalerandomize_rigid_body_scalerandomize_rigid_body_scale((envenvenv::: ManagerBasedEnvManagerBasedEnvManagerBasedEnv, env_idsenv_idsenv_ids::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone, scale_rangescale_rangescale_range::: tuple[float, float] | dict[str, tuple[float, float]]tupletuple[[[floatfloat,,, floatfloat]]] ||| dictdict[[[strstr,,, tupletuple[[[floatfloat,,, floatfloat]]]]]], asset_cfgasset_cfgasset_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg, relative_child_pathrelative_child_pathrelative_child_path::: str | Nonestrstr ||| NoneNone === NoneNoneNone))[source][source][source]
```

Randomize the scale of a rigid body asset in the USD stage.


This function modifies the “xformOp:scale” property of all the prims corresponding to the asset.


It takes a tuple or dictionary for the scale ranges. If it is a tuple, then the scaling along individual axis is performed equally. If it is a dictionary, the scaling is independent across each dimension. The keys of the dictionary are x, y, and z. The values are tuples of the form (min, max).


If the dictionary does not contain a key, the range is set to one for that axis.


Relative child path can be used to randomize the scale of a specific child prim of the asset. For example, if the asset at prim path expression /World/envs/env_.*/Object has a child with the path /World/envs/env_.*/Object/mesh, then the relative child path should be mesh or /mesh.


> **Attention** Since this function modifies USD properties that are parsed by the physics engine once the simulation starts, the term should only be used before the simulation starts playing. This corresponds to the event mode named “usd”. Using it at simulation time, may lead to unpredictable behaviors.


> **Note** When randomizing the scale of individual assets, please make sure to set isaaclab.scene.InteractiveSceneCfg.replicate_physicsisaaclab.scene.InteractiveSceneCfg.replicate_physics to False. This ensures that physics parser will parse the individual asset properties separately.


```python
classclassclass isaaclab.envs.mdp.events.isaaclab.envs.mdp.events.isaaclab.envs.mdp.events.randomize_rigid_body_materialrandomize_rigid_body_materialrandomize_rigid_body_material[source][source][source]
```

Randomize the physics materials on all geometries of the asset.


This function creates a set of physics materials with random static friction, dynamic friction, and restitution values. The number of materials is specified by num_buckets. The materials are generated by sampling uniform random values from the given ranges.


The material properties are then assigned to the geometries of the asset. The assignment is done by creating a random integer tensor of shape (num_instances, max_num_shapes) where num_instances is the number of assets spawned and max_num_shapes is the maximum number of shapes in the asset (over all bodies). The integer values are used as indices to select the material properties from the material buckets.


If the flag make_consistent is set to True, the dynamic friction is set to be less than or equal to the static friction. This obeys the physics constraint on friction values. However, it may not always be essential for the application. Thus, the flag is set to False by default.


> **Attention** This function uses CPU tensors to assign the material properties. It is recommended to use this function only during the initialization of the environment. Otherwise, it may lead to a significant performance overhead.


> **Note** PhysX only allows 64000 unique physics materials in the scene. If the number of materials exceeds this limit, the simulation will crash. Due to this reason, we sample the materials only once during initialization. Afterwards, these materials are randomly assigned to the geometries of the asset.


Methods:


__init____init__(cfg, env) Initialize the term.


```python
__init____init____init__((cfgcfgcfg::: EventTermCfgEventTermCfgEventTermCfg, envenvenv::: ManagerBasedEnvManagerBasedEnvManagerBasedEnv))[source][source][source]
```

Initialize the term.


**Parameters:**
 — cfg – The configuration of the event term. env – The environment instance.


**Raises:**
 — ValueErrorValueError – If the asset is not a RigidObject or an Articulation.


```python
classclassclass isaaclab.envs.mdp.events.isaaclab.envs.mdp.events.isaaclab.envs.mdp.events.randomize_rigid_body_massrandomize_rigid_body_massrandomize_rigid_body_mass[source][source][source]
```

Randomize the mass of the bodies by adding, scaling, or setting random values.


This function allows randomizing the mass of the bodies of the asset. The function samples random values from the given distribution parameters and adds, scales, or sets the values into the physics simulation based on the operation.


If the recompute_inertia flag is set to TrueTrue, the function recomputes the inertia tensor of the bodies after setting the mass. This is useful when the mass is changed significantly, as the inertia tensor depends on the mass. It assumes the body is a uniform density object. If the body is not a uniform density object, the inertia tensor may not be accurate.


> **Tip** This function uses CPU tensors to assign the body masses. It is recommended to use this function only during the initialization of the environment.


Methods:


__init____init__(cfg, env) Initialize the term.


```python
__init____init____init__((cfgcfgcfg::: EventTermCfgEventTermCfgEventTermCfg, envenvenv::: ManagerBasedEnvManagerBasedEnvManagerBasedEnv))[source][source][source]
```

Initialize the term.


**Parameters:**
 — cfg – The configuration of the event term. env – The environment instance.


**Raises:**
 — TypeErrorTypeError – If params is not a tuple of two numbers. ValueErrorValueError – If the operation is not supported. ValueErrorValueError – If the lower bound is negative or zero when not allowed. ValueErrorValueError – If the upper bound is less than the lower bound.


```python
isaaclab.envs.mdp.events.isaaclab.envs.mdp.events.isaaclab.envs.mdp.events.randomize_rigid_body_comrandomize_rigid_body_comrandomize_rigid_body_com((envenvenv::: ManagerBasedEnvManagerBasedEnvManagerBasedEnv, env_idsenv_idsenv_ids::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone, com_rangecom_rangecom_range::: dict[str, tuple[float, float]]dictdict[[[strstr,,, tupletuple[[[floatfloat,,, floatfloat]]]]]], asset_cfgasset_cfgasset_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg))[source][source][source]
```

Randomize the center of mass (CoM) of rigid bodies by adding a random value sampled from the given ranges.


> **Note** This function uses CPU tensors to assign the CoM. It is recommended to use this function only during the initialization of the environment.


```python
isaaclab.envs.mdp.events.isaaclab.envs.mdp.events.isaaclab.envs.mdp.events.randomize_rigid_body_collider_offsetsrandomize_rigid_body_collider_offsetsrandomize_rigid_body_collider_offsets((envenvenv::: ManagerBasedEnvManagerBasedEnvManagerBasedEnv, env_idsenv_idsenv_ids::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone, asset_cfgasset_cfgasset_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg, rest_offset_distribution_paramsrest_offset_distribution_paramsrest_offset_distribution_params::: tuple[float, float] | Nonetupletuple[[[floatfloat,,, floatfloat]]] ||| NoneNone === NoneNoneNone, contact_offset_distribution_paramscontact_offset_distribution_paramscontact_offset_distribution_params::: tuple[float, float] | Nonetupletuple[[[floatfloat,,, floatfloat]]] ||| NoneNone === NoneNoneNone, distributiondistributiondistribution::: Literal['uniform', 'log_uniform', 'gaussian']LiteralLiteral[[['uniform''uniform''uniform',,, 'log_uniform''log_uniform''log_uniform',,, 'gaussian''gaussian''gaussian']]] === 'uniform''uniform''uniform'))[source][source][source]
```

Randomize the collider parameters of rigid bodies in an asset by adding, scaling, or setting random values.


This function allows randomizing the collider parameters of the asset, such as rest and contact offsets. These correspond to the physics engine collider properties that affect the collision checking.


The function samples random values from the given distribution parameters and applies the operation to the collider properties. It then sets the values into the physics simulation. If the distribution parameters are not provided for a particular property, the function does not modify the property.


Currently, the distribution parameters are applied as absolute values.


> **Tip** This function uses CPU tensors to assign the collision properties. It is recommended to use this function only during the initialization of the environment.


```python
isaaclab.envs.mdp.events.isaaclab.envs.mdp.events.isaaclab.envs.mdp.events.randomize_physics_scene_gravityrandomize_physics_scene_gravityrandomize_physics_scene_gravity((envenvenv::: ManagerBasedEnvManagerBasedEnvManagerBasedEnv, env_idsenv_idsenv_ids::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone, gravity_distribution_paramsgravity_distribution_paramsgravity_distribution_params::: tuple[list[float], list[float]]tupletuple[[[listlist[[[floatfloat]]],,, listlist[[[floatfloat]]]]]], operationoperationoperation::: Literal['add', 'scale', 'abs']LiteralLiteral[[['add''add''add',,, 'scale''scale''scale',,, 'abs''abs''abs']]], distributiondistributiondistribution::: Literal['uniform', 'log_uniform', 'gaussian']LiteralLiteral[[['uniform''uniform''uniform',,, 'log_uniform''log_uniform''log_uniform',,, 'gaussian''gaussian''gaussian']]] === 'uniform''uniform''uniform'))[source][source][source]
```

Randomize gravity by adding, scaling, or setting random values.


This function allows randomizing gravity of the physics scene. The function samples random values from the given distribution parameters and adds, scales, or sets the values into the physics simulation based on the operation.


The distribution parameters are lists of two elements each, representing the lower and upper bounds of the distribution for the x, y, and z components of the gravity vector. The function samples random values for each component independently.


> **Attention** This function applied the same gravity for all the environments.


> **Tip** This function uses CPU tensors to assign gravity.


```python
classclassclass isaaclab.envs.mdp.events.isaaclab.envs.mdp.events.isaaclab.envs.mdp.events.randomize_actuator_gainsrandomize_actuator_gainsrandomize_actuator_gains[source][source][source]
```

Randomize the actuator gains in an articulation by adding, scaling, or setting random values.


This function allows randomizing the actuator stiffness and damping gains.


The function samples random values from the given distribution parameters and applies the operation to the joint properties. It then sets the values into the actuator models. If the distribution parameters are not provided for a particular property, the function does not modify the property.


> **Tip** For implicit actuators, this function uses CPU tensors to assign the actuator gains into the simulation. In such cases, it is recommended to use this function only during the initialization of the environment.


Methods:


__init____init__(cfg, env) Initialize the term.


```python
__init____init____init__((cfgcfgcfg::: EventTermCfgEventTermCfgEventTermCfg, envenvenv::: ManagerBasedEnvManagerBasedEnvManagerBasedEnv))[source][source][source]
```

Initialize the term.


**Parameters:**
 — cfg – The configuration of the event term. env – The environment instance.


**Raises:**
 — TypeErrorTypeError – If params is not a tuple of two numbers. ValueErrorValueError – If the operation is not supported. ValueErrorValueError – If the lower bound is negative or zero when not allowed. ValueErrorValueError – If the upper bound is less than the lower bound.


```python
classclassclass isaaclab.envs.mdp.events.isaaclab.envs.mdp.events.isaaclab.envs.mdp.events.randomize_joint_parametersrandomize_joint_parametersrandomize_joint_parameters[source][source][source]
```

Randomize the simulated joint parameters of an articulation by adding, scaling, or setting random values.


This function allows randomizing the joint parameters of the asset. These correspond to the physics engine joint properties that affect the joint behavior. The properties include the joint friction coefficient, armature, and joint position limits.


The function samples random values from the given distribution parameters and applies the operation to the joint properties. It then sets the values into the physics simulation. If the distribution parameters are not provided for a particular property, the function does not modify the property.


> **Tip** This function uses CPU tensors to assign the joint properties. It is recommended to use this function only during the initialization of the environment.


Methods:


__init____init__(cfg, env) Initialize the term.


```python
__init____init____init__((cfgcfgcfg::: EventTermCfgEventTermCfgEventTermCfg, envenvenv::: ManagerBasedEnvManagerBasedEnvManagerBasedEnv))[source][source][source]
```

Initialize the term.


**Parameters:**
 — cfg – The configuration of the event term. env – The environment instance.


**Raises:**
 — TypeErrorTypeError – If params is not a tuple of two numbers. ValueErrorValueError – If the operation is not supported. ValueErrorValueError – If the lower bound is negative or zero when not allowed. ValueErrorValueError – If the upper bound is less than the lower bound.


```python
classclassclass isaaclab.envs.mdp.events.isaaclab.envs.mdp.events.isaaclab.envs.mdp.events.randomize_fixed_tendon_parametersrandomize_fixed_tendon_parametersrandomize_fixed_tendon_parameters[source][source][source]
```

Randomize the simulated fixed tendon parameters of an articulation by adding, scaling, or setting random values.


This function allows randomizing the fixed tendon parameters of the asset. These correspond to the physics engine tendon properties that affect the joint behavior.


The function samples random values from the given distribution parameters and applies the operation to the tendon properties. It then sets the values into the physics simulation. If the distribution parameters are not provided for a particular property, the function does not modify the property.


Methods:


__init____init__(cfg, env) Initialize the term.


```python
__init____init____init__((cfgcfgcfg::: EventTermCfgEventTermCfgEventTermCfg, envenvenv::: ManagerBasedEnvManagerBasedEnvManagerBasedEnv))[source][source][source]
```

Initialize the term.


**Parameters:**
 — cfg – The configuration of the event term. env – The environment instance.


**Raises:**
 — TypeErrorTypeError – If params is not a tuple of two numbers. ValueErrorValueError – If the operation is not supported. ValueErrorValueError – If the lower bound is negative or zero when not allowed. ValueErrorValueError – If the upper bound is less than the lower bound.


```python
isaaclab.envs.mdp.events.isaaclab.envs.mdp.events.isaaclab.envs.mdp.events.apply_external_force_torqueapply_external_force_torqueapply_external_force_torque((envenvenv::: ManagerBasedEnvManagerBasedEnvManagerBasedEnv, env_idsenv_idsenv_ids::: torch.Tensortorch.Tensortorch.Tensor, force_rangeforce_rangeforce_range::: tuple[float, float]tupletuple[[[floatfloat,,, floatfloat]]], torque_rangetorque_rangetorque_range::: tuple[float, float]tupletuple[[[floatfloat,,, floatfloat]]], asset_cfgasset_cfgasset_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg === SceneEntityCfg(name='robot', joint_names=None, joint_ids=slice(None, None, None), fixed_tendon_names=None, fixed_tendon_ids=slice(None, None, None), body_names=None, body_ids=slice(None, None, None), object_collection_names=None, object_collection_ids=slice(None, None, None), preserve_order=False)SceneEntityCfg(name='robot',SceneEntityCfg(name='robot', joint_names=None,joint_names=None, joint_ids=slice(None,joint_ids=slice(None, None,None, None),None), fixed_tendon_names=None,fixed_tendon_names=None, fixed_tendon_ids=slice(None,fixed_tendon_ids=slice(None, None,None, None),None), body_names=None,body_names=None, body_ids=slice(None,body_ids=slice(None, None,None, None),None), object_collection_names=None,object_collection_names=None, object_collection_ids=slice(None,object_collection_ids=slice(None, None,None, None),None), preserve_order=False)preserve_order=False)))[source][source][source]
```

Randomize the external forces and torques applied to the bodies.


This function creates a set of random forces and torques sampled from the given ranges. The number of forces and torques is equal to the number of bodies times the number of environments. The forces and torques are applied to the bodies by calling asset.set_external_force_and_torque. The forces and torques are only applied when asset.write_data_to_sim() is called in the environment.


```python
isaaclab.envs.mdp.events.isaaclab.envs.mdp.events.isaaclab.envs.mdp.events.push_by_setting_velocitypush_by_setting_velocitypush_by_setting_velocity((envenvenv::: ManagerBasedEnvManagerBasedEnvManagerBasedEnv, env_idsenv_idsenv_ids::: torch.Tensortorch.Tensortorch.Tensor, velocity_rangevelocity_rangevelocity_range::: dict[str, tuple[float, float]]dictdict[[[strstr,,, tupletuple[[[floatfloat,,, floatfloat]]]]]], asset_cfgasset_cfgasset_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg === SceneEntityCfg(name='robot', joint_names=None, joint_ids=slice(None, None, None), fixed_tendon_names=None, fixed_tendon_ids=slice(None, None, None), body_names=None, body_ids=slice(None, None, None), object_collection_names=None, object_collection_ids=slice(None, None, None), preserve_order=False)SceneEntityCfg(name='robot',SceneEntityCfg(name='robot', joint_names=None,joint_names=None, joint_ids=slice(None,joint_ids=slice(None, None,None, None),None), fixed_tendon_names=None,fixed_tendon_names=None, fixed_tendon_ids=slice(None,fixed_tendon_ids=slice(None, None,None, None),None), body_names=None,body_names=None, body_ids=slice(None,body_ids=slice(None, None,None, None),None), object_collection_names=None,object_collection_names=None, object_collection_ids=slice(None,object_collection_ids=slice(None, None,None, None),None), preserve_order=False)preserve_order=False)))[source][source][source]
```

Push the asset by setting the root velocity to a random value within the given ranges.


This creates an effect similar to pushing the asset with a random impulse that changes the asset’s velocity. It samples the root velocity from the given ranges and sets the velocity into the physics simulation.


The function takes a dictionary of velocity ranges for each axis and rotation. The keys of the dictionary are x, y, z, roll, pitch, and yaw. The values are tuples of the form (min, max). If the dictionary does not contain a key, the velocity is set to zero for that axis.


```python
isaaclab.envs.mdp.events.isaaclab.envs.mdp.events.isaaclab.envs.mdp.events.reset_root_state_uniformreset_root_state_uniformreset_root_state_uniform((envenvenv::: ManagerBasedEnvManagerBasedEnvManagerBasedEnv, env_idsenv_idsenv_ids::: torch.Tensortorch.Tensortorch.Tensor, pose_rangepose_rangepose_range::: dict[str, tuple[float, float]]dictdict[[[strstr,,, tupletuple[[[floatfloat,,, floatfloat]]]]]], velocity_rangevelocity_rangevelocity_range::: dict[str, tuple[float, float]]dictdict[[[strstr,,, tupletuple[[[floatfloat,,, floatfloat]]]]]], asset_cfgasset_cfgasset_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg === SceneEntityCfg(name='robot', joint_names=None, joint_ids=slice(None, None, None), fixed_tendon_names=None, fixed_tendon_ids=slice(None, None, None), body_names=None, body_ids=slice(None, None, None), object_collection_names=None, object_collection_ids=slice(None, None, None), preserve_order=False)SceneEntityCfg(name='robot',SceneEntityCfg(name='robot', joint_names=None,joint_names=None, joint_ids=slice(None,joint_ids=slice(None, None,None, None),None), fixed_tendon_names=None,fixed_tendon_names=None, fixed_tendon_ids=slice(None,fixed_tendon_ids=slice(None, None,None, None),None), body_names=None,body_names=None, body_ids=slice(None,body_ids=slice(None, None,None, None),None), object_collection_names=None,object_collection_names=None, object_collection_ids=slice(None,object_collection_ids=slice(None, None,None, None),None), preserve_order=False)preserve_order=False)))[source][source][source]
```

Reset the asset root state to a random position and velocity uniformly within the given ranges.


This function randomizes the root position and velocity of the asset.


- It samples the root position from the given ranges and adds them to the default root position, before setting them into the physics simulation.

- It samples the root orientation from the given ranges and sets them into the physics simulation.

- It samples the root velocity from the given ranges and sets them into the physics simulation.


The function takes a dictionary of pose and velocity ranges for each axis and rotation. The keys of the dictionary are x, y, z, roll, pitch, and yaw. The values are tuples of the form (min, max). If the dictionary does not contain a key, the position or velocity is set to zero for that axis.


```python
isaaclab.envs.mdp.events.isaaclab.envs.mdp.events.isaaclab.envs.mdp.events.reset_root_state_with_random_orientationreset_root_state_with_random_orientationreset_root_state_with_random_orientation((envenvenv::: ManagerBasedEnvManagerBasedEnvManagerBasedEnv, env_idsenv_idsenv_ids::: torch.Tensortorch.Tensortorch.Tensor, pose_rangepose_rangepose_range::: dict[str, tuple[float, float]]dictdict[[[strstr,,, tupletuple[[[floatfloat,,, floatfloat]]]]]], velocity_rangevelocity_rangevelocity_range::: dict[str, tuple[float, float]]dictdict[[[strstr,,, tupletuple[[[floatfloat,,, floatfloat]]]]]], asset_cfgasset_cfgasset_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg === SceneEntityCfg(name='robot', joint_names=None, joint_ids=slice(None, None, None), fixed_tendon_names=None, fixed_tendon_ids=slice(None, None, None), body_names=None, body_ids=slice(None, None, None), object_collection_names=None, object_collection_ids=slice(None, None, None), preserve_order=False)SceneEntityCfg(name='robot',SceneEntityCfg(name='robot', joint_names=None,joint_names=None, joint_ids=slice(None,joint_ids=slice(None, None,None, None),None), fixed_tendon_names=None,fixed_tendon_names=None, fixed_tendon_ids=slice(None,fixed_tendon_ids=slice(None, None,None, None),None), body_names=None,body_names=None, body_ids=slice(None,body_ids=slice(None, None,None, None),None), object_collection_names=None,object_collection_names=None, object_collection_ids=slice(None,object_collection_ids=slice(None, None,None, None),None), preserve_order=False)preserve_order=False)))[source][source][source]
```

Reset the asset root position and velocities sampled randomly within the given ranges and the asset root orientation sampled randomly from the SO(3).


This function randomizes the root position and velocity of the asset.


- It samples the root position from the given ranges and adds them to the default root position, before setting them into the physics simulation.

- It samples the root orientation uniformly from the SO(3) and sets them into the physics simulation.

- It samples the root velocity from the given ranges and sets them into the physics simulation.


The function takes a dictionary of position and velocity ranges for each axis and rotation:


- `pose_range` - a dictionary of position ranges for each axis. The keys of the dictionary are `x`, `y`, and `z`. The orientation is sampled uniformly from the SO(3).

- `velocity_range` - a dictionary of velocity ranges for each axis and rotation. The keys of the dictionary are `x`, `y`, `z`, `roll`, `pitch`, and `yaw`.


The values are tuples of the form (min, max). If the dictionary does not contain a particular key, the position is set to zero for that axis.


```python
isaaclab.envs.mdp.events.isaaclab.envs.mdp.events.isaaclab.envs.mdp.events.reset_root_state_from_terrainreset_root_state_from_terrainreset_root_state_from_terrain((envenvenv::: ManagerBasedEnvManagerBasedEnvManagerBasedEnv, env_idsenv_idsenv_ids::: torch.Tensortorch.Tensortorch.Tensor, pose_rangepose_rangepose_range::: dict[str, tuple[float, float]]dictdict[[[strstr,,, tupletuple[[[floatfloat,,, floatfloat]]]]]], velocity_rangevelocity_rangevelocity_range::: dict[str, tuple[float, float]]dictdict[[[strstr,,, tupletuple[[[floatfloat,,, floatfloat]]]]]], asset_cfgasset_cfgasset_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg === SceneEntityCfg(name='robot', joint_names=None, joint_ids=slice(None, None, None), fixed_tendon_names=None, fixed_tendon_ids=slice(None, None, None), body_names=None, body_ids=slice(None, None, None), object_collection_names=None, object_collection_ids=slice(None, None, None), preserve_order=False)SceneEntityCfg(name='robot',SceneEntityCfg(name='robot', joint_names=None,joint_names=None, joint_ids=slice(None,joint_ids=slice(None, None,None, None),None), fixed_tendon_names=None,fixed_tendon_names=None, fixed_tendon_ids=slice(None,fixed_tendon_ids=slice(None, None,None, None),None), body_names=None,body_names=None, body_ids=slice(None,body_ids=slice(None, None,None, None),None), object_collection_names=None,object_collection_names=None, object_collection_ids=slice(None,object_collection_ids=slice(None, None,None, None),None), preserve_order=False)preserve_order=False)))[source][source][source]
```

Reset the asset root state by sampling a random valid pose from the terrain.


This function samples a random valid pose(based on flat patches) from the terrain and sets the root state of the asset to this position. The function also samples random velocities from the given ranges and sets them into the physics simulation.


The function takes a dictionary of position and velocity ranges for each axis and rotation:


- `pose_range` - a dictionary of pose ranges for each axis. The keys of the dictionary are `roll`, `pitch`, and `yaw`. The position is sampled from the flat patches of the terrain.

- `velocity_range` - a dictionary of velocity ranges for each axis and rotation. The keys of the dictionary are `x`, `y`, `z`, `roll`, `pitch`, and `yaw`.


The values are tuples of the form (min, max). If the dictionary does not contain a particular key, the position is set to zero for that axis.


> **Note** The function expects the terrain to have valid flat patches under the key “init_pos”. The flat patches are used to sample the random pose for the robot.


**Raises:**
 — ValueErrorValueError – If the terrain does not have valid flat patches under the key “init_pos”.


```python
isaaclab.envs.mdp.events.isaaclab.envs.mdp.events.isaaclab.envs.mdp.events.reset_joints_by_scalereset_joints_by_scalereset_joints_by_scale((envenvenv::: ManagerBasedEnvManagerBasedEnvManagerBasedEnv, env_idsenv_idsenv_ids::: torch.Tensortorch.Tensortorch.Tensor, position_rangeposition_rangeposition_range::: tuple[float, float]tupletuple[[[floatfloat,,, floatfloat]]], velocity_rangevelocity_rangevelocity_range::: tuple[float, float]tupletuple[[[floatfloat,,, floatfloat]]], asset_cfgasset_cfgasset_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg === SceneEntityCfg(name='robot', joint_names=None, joint_ids=slice(None, None, None), fixed_tendon_names=None, fixed_tendon_ids=slice(None, None, None), body_names=None, body_ids=slice(None, None, None), object_collection_names=None, object_collection_ids=slice(None, None, None), preserve_order=False)SceneEntityCfg(name='robot',SceneEntityCfg(name='robot', joint_names=None,joint_names=None, joint_ids=slice(None,joint_ids=slice(None, None,None, None),None), fixed_tendon_names=None,fixed_tendon_names=None, fixed_tendon_ids=slice(None,fixed_tendon_ids=slice(None, None,None, None),None), body_names=None,body_names=None, body_ids=slice(None,body_ids=slice(None, None,None, None),None), object_collection_names=None,object_collection_names=None, object_collection_ids=slice(None,object_collection_ids=slice(None, None,None, None),None), preserve_order=False)preserve_order=False)))[source][source][source]
```

Reset the robot joints by scaling the default position and velocity by the given ranges.


This function samples random values from the given ranges and scales the default joint positions and velocities by these values. The scaled values are then set into the physics simulation.


```python
isaaclab.envs.mdp.events.isaaclab.envs.mdp.events.isaaclab.envs.mdp.events.reset_joints_by_offsetreset_joints_by_offsetreset_joints_by_offset((envenvenv::: ManagerBasedEnvManagerBasedEnvManagerBasedEnv, env_idsenv_idsenv_ids::: torch.Tensortorch.Tensortorch.Tensor, position_rangeposition_rangeposition_range::: tuple[float, float]tupletuple[[[floatfloat,,, floatfloat]]], velocity_rangevelocity_rangevelocity_range::: tuple[float, float]tupletuple[[[floatfloat,,, floatfloat]]], asset_cfgasset_cfgasset_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg === SceneEntityCfg(name='robot', joint_names=None, joint_ids=slice(None, None, None), fixed_tendon_names=None, fixed_tendon_ids=slice(None, None, None), body_names=None, body_ids=slice(None, None, None), object_collection_names=None, object_collection_ids=slice(None, None, None), preserve_order=False)SceneEntityCfg(name='robot',SceneEntityCfg(name='robot', joint_names=None,joint_names=None, joint_ids=slice(None,joint_ids=slice(None, None,None, None),None), fixed_tendon_names=None,fixed_tendon_names=None, fixed_tendon_ids=slice(None,fixed_tendon_ids=slice(None, None,None, None),None), body_names=None,body_names=None, body_ids=slice(None,body_ids=slice(None, None,None, None),None), object_collection_names=None,object_collection_names=None, object_collection_ids=slice(None,object_collection_ids=slice(None, None,None, None),None), preserve_order=False)preserve_order=False)))[source][source][source]
```

Reset the robot joints with offsets around the default position and velocity by the given ranges.


This function samples random values from the given ranges and biases the default joint positions and velocities by these values. The biased values are then set into the physics simulation.


```python
isaaclab.envs.mdp.events.isaaclab.envs.mdp.events.isaaclab.envs.mdp.events.reset_nodal_state_uniformreset_nodal_state_uniformreset_nodal_state_uniform((envenvenv::: ManagerBasedEnvManagerBasedEnvManagerBasedEnv, env_idsenv_idsenv_ids::: torch.Tensortorch.Tensortorch.Tensor, position_rangeposition_rangeposition_range::: dict[str, tuple[float, float]]dictdict[[[strstr,,, tupletuple[[[floatfloat,,, floatfloat]]]]]], velocity_rangevelocity_rangevelocity_range::: dict[str, tuple[float, float]]dictdict[[[strstr,,, tupletuple[[[floatfloat,,, floatfloat]]]]]], asset_cfgasset_cfgasset_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg === SceneEntityCfg(name='robot', joint_names=None, joint_ids=slice(None, None, None), fixed_tendon_names=None, fixed_tendon_ids=slice(None, None, None), body_names=None, body_ids=slice(None, None, None), object_collection_names=None, object_collection_ids=slice(None, None, None), preserve_order=False)SceneEntityCfg(name='robot',SceneEntityCfg(name='robot', joint_names=None,joint_names=None, joint_ids=slice(None,joint_ids=slice(None, None,None, None),None), fixed_tendon_names=None,fixed_tendon_names=None, fixed_tendon_ids=slice(None,fixed_tendon_ids=slice(None, None,None, None),None), body_names=None,body_names=None, body_ids=slice(None,body_ids=slice(None, None,None, None),None), object_collection_names=None,object_collection_names=None, object_collection_ids=slice(None,object_collection_ids=slice(None, None,None, None),None), preserve_order=False)preserve_order=False)))[source][source][source]
```

Reset the asset nodal state to a random position and velocity uniformly within the given ranges.


This function randomizes the nodal position and velocity of the asset.


- It samples the root position from the given ranges and adds them to the default nodal position, before setting them into the physics simulation.

- It samples the root velocity from the given ranges and sets them into the physics simulation.


The function takes a dictionary of position and velocity ranges for each axis. The keys of the dictionary are x, y, z. The values are tuples of the form (min, max). If the dictionary does not contain a key, the position or velocity is set to zero for that axis.


```python
isaaclab.envs.mdp.events.isaaclab.envs.mdp.events.isaaclab.envs.mdp.events.reset_scene_to_defaultreset_scene_to_defaultreset_scene_to_default((envenvenv::: ManagerBasedEnvManagerBasedEnvManagerBasedEnv, env_idsenv_idsenv_ids::: torch.Tensortorch.Tensortorch.Tensor, reset_joint_targetsreset_joint_targetsreset_joint_targets::: boolboolbool === FalseFalseFalse))[source][source][source]
```

Reset the scene to the default state specified in the scene configuration.


If reset_joint_targets is True, the joint position and velocity targets of the articulations are also reset to their default values. This might be useful for some cases to clear out any previously set targets. However, this is not the default behavior as based on our experience, it is not always desired to reset targets to default values, especially when the targets should be handled by action terms and not event terms.


```python
classclassclass isaaclab.envs.mdp.events.isaaclab.envs.mdp.events.isaaclab.envs.mdp.events.randomize_visual_texture_materialrandomize_visual_texture_materialrandomize_visual_texture_material[source][source][source]
```

Randomize the visual texture of bodies on an asset using Replicator API.


This function randomizes the visual texture of the bodies of the asset using the Replicator API. The function samples random textures from the given texture paths and applies them to the bodies of the asset. The textures are projected onto the bodies and rotated by the given angles.


> **Note** The function assumes that the asset follows the prim naming convention as: “{asset_prim_path}/{body_name}/visuals” where the body name is the name of the body to which the texture is applied. This is the default prim ordering when importing assets from the asset converters in Isaac Lab.


> **Note** When randomizing the texture of individual assets, please make sure to set isaaclab.scene.InteractiveSceneCfg.replicate_physicsisaaclab.scene.InteractiveSceneCfg.replicate_physics to False. This ensures that physics parser will parse the individual asset properties separately.


Methods:


__init____init__(cfg, env) Initialize the term.


```python
__init____init____init__((cfgcfgcfg::: EventTermCfgEventTermCfgEventTermCfg, envenvenv::: ManagerBasedEnvManagerBasedEnvManagerBasedEnv))[source][source][source]
```

Initialize the term.


**Parameters:**
 — cfg – The configuration of the event term. env – The environment instance.


```python
classclassclass isaaclab.envs.mdp.events.isaaclab.envs.mdp.events.isaaclab.envs.mdp.events.randomize_visual_colorrandomize_visual_colorrandomize_visual_color[source][source][source]
```

Randomize the visual color of bodies on an asset using Replicator API.


This function randomizes the visual color of the bodies of the asset using the Replicator API. The function samples random colors from the given colors and applies them to the bodies of the asset.


The function assumes that the asset follows the prim naming convention as: “{asset_prim_path}/{mesh_name}” where the mesh name is the name of the mesh to which the color is applied. For instance, if the asset has a prim path “/World/asset” and a mesh named “body_0/mesh”, the prim path for the mesh would be “/World/asset/body_0/mesh”.


The colors can be specified as a list of tuples of the form (r, g, b) or as a dictionary with the keys r, g, b and values as tuples of the form (low, high). If a dictionary is used, the function will sample random colors from the given ranges.


> **Note** When randomizing the color of individual assets, please make sure to set isaaclab.scene.InteractiveSceneCfg.replicate_physicsisaaclab.scene.InteractiveSceneCfg.replicate_physics to False. This ensures that physics parser will parse the individual asset properties separately.


Methods:


__init____init__(cfg, env) Initialize the randomization term.


```python
__init____init____init__((cfgcfgcfg::: EventTermCfgEventTermCfgEventTermCfg, envenvenv::: ManagerBasedEnvManagerBasedEnvManagerBasedEnv))[source][source][source]
```

Initialize the randomization term.


**Parameters:**
 — cfg – The configuration of the event term. env – The environment instance.


## Commands


Various command terms that can be used in the environment.


**
Classes:
**


| NullCommandCfgNullCommandCfg | Configuration for the null command generator. |

|---|---|

| UniformVelocityCommandCfgUniformVelocityCommandCfg | Configuration for the uniform velocity command generator. |

| NormalVelocityCommandCfgNormalVelocityCommandCfg | Configuration for the normal velocity command generator. |

| UniformPoseCommandCfgUniformPoseCommandCfg | Configuration for uniform pose command generator. |

| UniformPose2dCommandCfgUniformPose2dCommandCfg | Configuration for the uniform 2D-pose command generator. |

| TerrainBasedPose2dCommandCfgTerrainBasedPose2dCommandCfg | Configuration for the terrain-based position command generator. |


```python
classclassclass isaaclab.envs.mdp.commands.commands_cfg.isaaclab.envs.mdp.commands.commands_cfg.isaaclab.envs.mdp.commands.commands_cfg.NullCommandCfgNullCommandCfgNullCommandCfg[source][source][source]
```

Bases: CommandTermCfgCommandTermCfg


Configuration for the null command generator.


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


```python
classclassclass isaaclab.envs.mdp.commands.commands_cfg.isaaclab.envs.mdp.commands.commands_cfg.isaaclab.envs.mdp.commands.commands_cfg.UniformVelocityCommandCfgUniformVelocityCommandCfgUniformVelocityCommandCfg[source][source][source]
```

Bases: CommandTermCfgCommandTermCfg


Configuration for the uniform velocity command generator.


Attributes:


asset_nameasset_name Name of the asset in the environment for which the commands are generated. heading_commandheading_command Whether to use heading command or angular velocity command. heading_control_stiffnessheading_control_stiffness Scale factor to convert the heading error to angular velocity command. rel_standing_envsrel_standing_envs The sampled probability of environments that should be standing still. rel_heading_envsrel_heading_envs The sampled probability of environments where the robots follow the heading-based angular velocity command (the others follow the sampled angular velocity command). rangesranges Distribution ranges for the velocity commands. goal_vel_visualizer_cfggoal_vel_visualizer_cfg The configuration for the goal velocity visualization marker. current_vel_visualizer_cfgcurrent_vel_visualizer_cfg The configuration for the current velocity visualization marker. resampling_time_rangeresampling_time_range Time before commands are changed [s]. debug_visdebug_vis Whether to visualize debug information.


Classes:


RangesRanges Uniform distribution ranges for the velocity commands.


```python
asset_nameasset_nameasset_name::: strstr
```

Name of the asset in the environment for which the commands are generated.


```python
heading_commandheading_commandheading_command::: boolbool
```

Whether to use heading command or angular velocity command. Defaults to False.


If True, the angular velocity command is computed from the heading error, where the target heading is sampled uniformly from provided range. Otherwise, the angular velocity command is sampled uniformly from provided range.


```python
heading_control_stiffnessheading_control_stiffnessheading_control_stiffness::: floatfloat
```

Scale factor to convert the heading error to angular velocity command. Defaults to 1.0.


```python
rel_standing_envsrel_standing_envsrel_standing_envs::: floatfloat
```

The sampled probability of environments that should be standing still. Defaults to 0.0.


```python
rel_heading_envsrel_heading_envsrel_heading_envs::: floatfloat
```

The sampled probability of environments where the robots follow the heading-based angular velocity command (the others follow the sampled angular velocity command). Defaults to 1.0.


This parameter is only used if heading_commandheading_command is True.


```python
classclassclass RangesRangesRanges[source][source][source]
```

Bases: objectobject


Uniform distribution ranges for the velocity commands.


Attributes:


lin_vel_xlin_vel_x Range for the linear-x velocity command (in m/s). lin_vel_ylin_vel_y Range for the linear-y velocity command (in m/s). ang_vel_zang_vel_z Range for the angular-z velocity command (in rad/s). headingheading Range for the heading command (in rad).


```python
lin_vel_xlin_vel_xlin_vel_x::: tupletuple[[[floatfloat,,, floatfloat]]]
```

Range for the linear-x velocity command (in m/s).


```python
lin_vel_ylin_vel_ylin_vel_y::: tupletuple[[[floatfloat,,, floatfloat]]]
```

Range for the linear-y velocity command (in m/s).


```python
ang_vel_zang_vel_zang_vel_z::: tupletuple[[[floatfloat,,, floatfloat]]]
```

Range for the angular-z velocity command (in rad/s).


```python
headingheadingheading::: tupletuple[[[floatfloat,,, floatfloat]]] ||| NoneNone
```

Range for the heading command (in rad). Defaults to None.


This parameter is only used if heading_commandheading_command is True.


```python
rangesrangesranges::: RangesRanges
```

Distribution ranges for the velocity commands.


```python
goal_vel_visualizer_cfggoal_vel_visualizer_cfggoal_vel_visualizer_cfg::: VisualizationMarkersCfgVisualizationMarkersCfg
```

The configuration for the goal velocity visualization marker. Defaults to GREEN_ARROW_X_MARKER_CFG.


```python
current_vel_visualizer_cfgcurrent_vel_visualizer_cfgcurrent_vel_visualizer_cfg::: VisualizationMarkersCfgVisualizationMarkersCfg
```

The configuration for the current velocity visualization marker. Defaults to BLUE_ARROW_X_MARKER_CFG.


```python
resampling_time_rangeresampling_time_rangeresampling_time_range::: tupletuple[[[floatfloat,,, floatfloat]]]
```

Time before commands are changed [s].


```python
debug_visdebug_visdebug_vis::: boolbool
```

Whether to visualize debug information. Defaults to False.


```python
classclassclass isaaclab.envs.mdp.commands.commands_cfg.isaaclab.envs.mdp.commands.commands_cfg.isaaclab.envs.mdp.commands.commands_cfg.NormalVelocityCommandCfgNormalVelocityCommandCfgNormalVelocityCommandCfg[source][source][source]
```

Bases: UniformVelocityCommandCfgUniformVelocityCommandCfg


Configuration for the normal velocity command generator.


Attributes:


heading_commandheading_command Whether to use heading command or angular velocity command. rangesranges Distribution ranges for the velocity commands. resampling_time_rangeresampling_time_range Time before commands are changed [s]. debug_visdebug_vis Whether to visualize debug information. asset_nameasset_name Name of the asset in the environment for which the commands are generated. heading_control_stiffnessheading_control_stiffness Scale factor to convert the heading error to angular velocity command. rel_standing_envsrel_standing_envs The sampled probability of environments that should be standing still. rel_heading_envsrel_heading_envs The sampled probability of environments where the robots follow the heading-based angular velocity command (the others follow the sampled angular velocity command). goal_vel_visualizer_cfggoal_vel_visualizer_cfg The configuration for the goal velocity visualization marker. current_vel_visualizer_cfgcurrent_vel_visualizer_cfg The configuration for the current velocity visualization marker.


Classes:


RangesRanges Normal distribution ranges for the velocity commands.


```python
heading_commandheading_commandheading_command::: boolbool
```

Whether to use heading command or angular velocity command. Defaults to False.


If True, the angular velocity command is computed from the heading error, where the target heading is sampled uniformly from provided range. Otherwise, the angular velocity command is sampled uniformly from provided range.


```python
classclassclass RangesRangesRanges[source][source][source]
```

Bases: objectobject


Normal distribution ranges for the velocity commands.


Attributes:


mean_velmean_vel Mean velocity for the normal distribution (in m/s). std_velstd_vel Standard deviation for the normal distribution (in m/s). zero_probzero_prob Probability of zero velocity for the normal distribution.


```python
mean_velmean_velmean_vel::: tupletuple[[[floatfloat,,, floatfloat,,, floatfloat]]]
```

Mean velocity for the normal distribution (in m/s).


The tuple contains the mean linear-x, linear-y, and angular-z velocity.


```python
std_velstd_velstd_vel::: tupletuple[[[floatfloat,,, floatfloat,,, floatfloat]]]
```

Standard deviation for the normal distribution (in m/s).


The tuple contains the standard deviation linear-x, linear-y, and angular-z velocity.


```python
zero_probzero_probzero_prob::: tupletuple[[[floatfloat,,, floatfloat,,, floatfloat]]]
```

Probability of zero velocity for the normal distribution.


The tuple contains the probability of zero linear-x, linear-y, and angular-z velocity.


```python
rangesrangesranges::: RangesRanges
```

Distribution ranges for the velocity commands.


```python
resampling_time_rangeresampling_time_rangeresampling_time_range::: tupletuple[[[floatfloat,,, floatfloat]]]
```

Time before commands are changed [s].


```python
debug_visdebug_visdebug_vis::: boolbool
```

Whether to visualize debug information. Defaults to False.


```python
asset_nameasset_nameasset_name::: strstr
```

Name of the asset in the environment for which the commands are generated.


```python
heading_control_stiffnessheading_control_stiffnessheading_control_stiffness::: floatfloat
```

Scale factor to convert the heading error to angular velocity command. Defaults to 1.0.


```python
rel_standing_envsrel_standing_envsrel_standing_envs::: floatfloat
```

The sampled probability of environments that should be standing still. Defaults to 0.0.


```python
rel_heading_envsrel_heading_envsrel_heading_envs::: floatfloat
```

The sampled probability of environments where the robots follow the heading-based angular velocity command (the others follow the sampled angular velocity command). Defaults to 1.0.


This parameter is only used if heading_commandheading_command is True.


```python
goal_vel_visualizer_cfggoal_vel_visualizer_cfggoal_vel_visualizer_cfg::: VisualizationMarkersCfgVisualizationMarkersCfg
```

The configuration for the goal velocity visualization marker. Defaults to GREEN_ARROW_X_MARKER_CFG.


```python
current_vel_visualizer_cfgcurrent_vel_visualizer_cfgcurrent_vel_visualizer_cfg::: VisualizationMarkersCfgVisualizationMarkersCfg
```

The configuration for the current velocity visualization marker. Defaults to BLUE_ARROW_X_MARKER_CFG.


```python
classclassclass isaaclab.envs.mdp.commands.commands_cfg.isaaclab.envs.mdp.commands.commands_cfg.isaaclab.envs.mdp.commands.commands_cfg.UniformPoseCommandCfgUniformPoseCommandCfgUniformPoseCommandCfg[source][source][source]
```

Bases: CommandTermCfgCommandTermCfg


Configuration for uniform pose command generator.


Attributes:


asset_nameasset_name Name of the asset in the environment for which the commands are generated. body_namebody_name Name of the body in the asset for which the commands are generated. make_quat_uniquemake_quat_unique Whether to make the quaternion unique or not. resampling_time_rangeresampling_time_range Time before commands are changed [s]. debug_visdebug_vis Whether to visualize debug information. rangesranges Ranges for the commands. goal_pose_visualizer_cfggoal_pose_visualizer_cfg The configuration for the goal pose visualization marker. current_pose_visualizer_cfgcurrent_pose_visualizer_cfg The configuration for the current pose visualization marker.


Classes:


RangesRanges Uniform distribution ranges for the pose commands.


```python
asset_nameasset_nameasset_name::: strstr
```

Name of the asset in the environment for which the commands are generated.


```python
body_namebody_namebody_name::: strstr
```

Name of the body in the asset for which the commands are generated.


```python
make_quat_uniquemake_quat_uniquemake_quat_unique::: boolbool
```

Whether to make the quaternion unique or not. Defaults to False.


If True, the quaternion is made unique by ensuring the real part is positive.


```python
classclassclass RangesRangesRanges[source][source][source]
```

Bases: objectobject


Uniform distribution ranges for the pose commands.


Attributes:


pos_xpos_x Range for the x position (in m). pos_ypos_y Range for the y position (in m). pos_zpos_z Range for the z position (in m). rollroll Range for the roll angle (in rad). pitchpitch Range for the pitch angle (in rad). yawyaw Range for the yaw angle (in rad).


```python
pos_xpos_xpos_x::: tupletuple[[[floatfloat,,, floatfloat]]]
```

Range for the x position (in m).


```python
pos_ypos_ypos_y::: tupletuple[[[floatfloat,,, floatfloat]]]
```

Range for the y position (in m).


```python
pos_zpos_zpos_z::: tupletuple[[[floatfloat,,, floatfloat]]]
```

Range for the z position (in m).


```python
rollrollroll::: tupletuple[[[floatfloat,,, floatfloat]]]
```

Range for the roll angle (in rad).


```python
pitchpitchpitch::: tupletuple[[[floatfloat,,, floatfloat]]]
```

Range for the pitch angle (in rad).


```python
yawyawyaw::: tupletuple[[[floatfloat,,, floatfloat]]]
```

Range for the yaw angle (in rad).


```python
resampling_time_rangeresampling_time_rangeresampling_time_range::: tupletuple[[[floatfloat,,, floatfloat]]]
```

Time before commands are changed [s].


```python
debug_visdebug_visdebug_vis::: boolbool
```

Whether to visualize debug information. Defaults to False.


```python
rangesrangesranges::: RangesRanges
```

Ranges for the commands.


```python
goal_pose_visualizer_cfggoal_pose_visualizer_cfggoal_pose_visualizer_cfg::: VisualizationMarkersCfgVisualizationMarkersCfg
```

The configuration for the goal pose visualization marker. Defaults to FRAME_MARKER_CFG.


```python
current_pose_visualizer_cfgcurrent_pose_visualizer_cfgcurrent_pose_visualizer_cfg::: VisualizationMarkersCfgVisualizationMarkersCfg
```

The configuration for the current pose visualization marker. Defaults to FRAME_MARKER_CFG.


```python
classclassclass isaaclab.envs.mdp.commands.commands_cfg.isaaclab.envs.mdp.commands.commands_cfg.isaaclab.envs.mdp.commands.commands_cfg.UniformPose2dCommandCfgUniformPose2dCommandCfgUniformPose2dCommandCfg[source][source][source]
```

Bases: CommandTermCfgCommandTermCfg


Configuration for the uniform 2D-pose command generator.


Attributes:


resampling_time_rangeresampling_time_range Time before commands are changed [s]. debug_visdebug_vis Whether to visualize debug information. asset_nameasset_name Name of the asset in the environment for which the commands are generated. simple_headingsimple_heading Whether to use simple heading or not. rangesranges Distribution ranges for the position commands. goal_pose_visualizer_cfggoal_pose_visualizer_cfg The configuration for the goal pose visualization marker.


Classes:


RangesRanges Uniform distribution ranges for the position commands.


```python
resampling_time_rangeresampling_time_rangeresampling_time_range::: tupletuple[[[floatfloat,,, floatfloat]]]
```

Time before commands are changed [s].


```python
debug_visdebug_visdebug_vis::: boolbool
```

Whether to visualize debug information. Defaults to False.


```python
asset_nameasset_nameasset_name::: strstr
```

Name of the asset in the environment for which the commands are generated.


```python
simple_headingsimple_headingsimple_heading::: boolbool
```

Whether to use simple heading or not.


If True, the heading is in the direction of the target position.


```python
classclassclass RangesRangesRanges[source][source][source]
```

Bases: objectobject


Uniform distribution ranges for the position commands.


Attributes:


pos_xpos_x Range for the x position (in m). pos_ypos_y Range for the y position (in m). headingheading Heading range for the position commands (in rad).


```python
pos_xpos_xpos_x::: tupletuple[[[floatfloat,,, floatfloat]]]
```

Range for the x position (in m).


```python
pos_ypos_ypos_y::: tupletuple[[[floatfloat,,, floatfloat]]]
```

Range for the y position (in m).


```python
headingheadingheading::: tupletuple[[[floatfloat,,, floatfloat]]]
```

Heading range for the position commands (in rad).


Used only if simple_heading is False.


```python
rangesrangesranges::: RangesRanges
```

Distribution ranges for the position commands.


```python
goal_pose_visualizer_cfggoal_pose_visualizer_cfggoal_pose_visualizer_cfg::: VisualizationMarkersCfgVisualizationMarkersCfg
```

The configuration for the goal pose visualization marker. Defaults to GREEN_ARROW_X_MARKER_CFG.


```python
classclassclass isaaclab.envs.mdp.commands.commands_cfg.isaaclab.envs.mdp.commands.commands_cfg.isaaclab.envs.mdp.commands.commands_cfg.TerrainBasedPose2dCommandCfgTerrainBasedPose2dCommandCfgTerrainBasedPose2dCommandCfg[source][source][source]
```

Bases: UniformPose2dCommandCfgUniformPose2dCommandCfg


Configuration for the terrain-based position command generator.


Attributes:


resampling_time_rangeresampling_time_range Time before commands are changed [s]. debug_visdebug_vis Whether to visualize debug information. asset_nameasset_name Name of the asset in the environment for which the commands are generated. simple_headingsimple_heading Whether to use simple heading or not. goal_pose_visualizer_cfggoal_pose_visualizer_cfg The configuration for the goal pose visualization marker. rangesranges Distribution ranges for the sampled commands.


Classes:


RangesRanges Uniform distribution ranges for the position commands.


```python
resampling_time_rangeresampling_time_rangeresampling_time_range::: tupletuple[[[floatfloat,,, floatfloat]]]
```

Time before commands are changed [s].


```python
debug_visdebug_visdebug_vis::: boolbool
```

Whether to visualize debug information. Defaults to False.


```python
asset_nameasset_nameasset_name::: strstr
```

Name of the asset in the environment for which the commands are generated.


```python
simple_headingsimple_headingsimple_heading::: boolbool
```

Whether to use simple heading or not.


If True, the heading is in the direction of the target position.


```python
goal_pose_visualizer_cfggoal_pose_visualizer_cfggoal_pose_visualizer_cfg::: VisualizationMarkersCfgVisualizationMarkersCfg
```

The configuration for the goal pose visualization marker. Defaults to GREEN_ARROW_X_MARKER_CFG.


```python
classclassclass RangesRangesRanges[source][source][source]
```

Bases: objectobject


Uniform distribution ranges for the position commands.


Attributes:


headingheading Heading range for the position commands (in rad).


```python
headingheadingheading::: tupletuple[[[floatfloat,,, floatfloat]]]
```

Heading range for the position commands (in rad).


Used only if simple_heading is False.


```python
rangesrangesranges::: RangesRanges
```

Distribution ranges for the sampled commands.


## Rewards


Common functions that can be used to enable reward functions.


The functions can be passed to the
[isaaclab.managers.RewardTermCfg](isaaclab.managers.html#isaaclab.managers.RewardTermCfg)
 object to include
the reward introduced by the function.


**
Functions:
**


| is_aliveis_alive(env) | Reward for being alive. |

|---|---|

| is_terminatedis_terminated(env) | Penalize terminated episodes that don't correspond to episodic timeouts. |

| lin_vel_z_l2lin_vel_z_l2(env[, asset_cfg]) | Penalize z-axis base linear velocity using L2 squared kernel. |

| ang_vel_xy_l2ang_vel_xy_l2(env[, asset_cfg]) | Penalize xy-axis base angular velocity using L2 squared kernel. |

| flat_orientation_l2flat_orientation_l2(env[, asset_cfg]) | Penalize non-flat base orientation using L2 squared kernel. |

| base_height_l2base_height_l2(env, target_height[, ...]) | Penalize asset height from its target using L2 squared kernel. |

| body_lin_acc_l2body_lin_acc_l2(env[, asset_cfg]) | Penalize the linear acceleration of bodies using L2-kernel. |

| joint_torques_l2joint_torques_l2(env[, asset_cfg]) | Penalize joint torques applied on the articulation using L2 squared kernel. |

| joint_vel_l1joint_vel_l1(env, asset_cfg) | Penalize joint velocities on the articulation using an L1-kernel. |

| joint_vel_l2joint_vel_l2(env[, asset_cfg]) | Penalize joint velocities on the articulation using L2 squared kernel. |

| joint_acc_l2joint_acc_l2(env[, asset_cfg]) | Penalize joint accelerations on the articulation using L2 squared kernel. |

| joint_deviation_l1joint_deviation_l1(env[, asset_cfg]) | Penalize joint positions that deviate from the default one. |

| joint_pos_limitsjoint_pos_limits(env[, asset_cfg]) | Penalize joint positions if they cross the soft limits. |

| joint_vel_limitsjoint_vel_limits(env, soft_ratio[, asset_cfg]) | Penalize joint velocities if they cross the soft limits. |

| applied_torque_limitsapplied_torque_limits(env[, asset_cfg]) | Penalize applied torques if they cross the limits. |

| action_rate_l2action_rate_l2(env) | Penalize the rate of change of the actions using L2 squared kernel. |

| action_l2action_l2(env) | Penalize the actions using L2 squared kernel. |

| undesired_contactsundesired_contacts(env, threshold, sensor_cfg) | Penalize undesired contacts as the number of violations that are above a threshold. |

| desired_contactsdesired_contacts(env, sensor_cfg[, threshold]) | Penalize if none of the desired contacts are present. |

| contact_forcescontact_forces(env, threshold, sensor_cfg) | Penalize contact forces as the amount of violations of the net contact force. |

| track_lin_vel_xy_exptrack_lin_vel_xy_exp(env, std, command_name) | Reward tracking of linear velocity commands (xy axes) using exponential kernel. |

| track_ang_vel_z_exptrack_ang_vel_z_exp(env, std, command_name) | Reward tracking of angular velocity commands (yaw) using exponential kernel. |


**
Classes:
**


| is_terminated_termis_terminated_term | Penalize termination for specific terms that don't correspond to episodic timeouts. |

|---|---|


```python
isaaclab.envs.mdp.rewards.isaaclab.envs.mdp.rewards.isaaclab.envs.mdp.rewards.is_aliveis_aliveis_alive((envenvenv::: ManagerBasedRLEnvManagerBasedRLEnvManagerBasedRLEnv)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Reward for being alive.


```python
isaaclab.envs.mdp.rewards.isaaclab.envs.mdp.rewards.isaaclab.envs.mdp.rewards.is_terminatedis_terminatedis_terminated((envenvenv::: ManagerBasedRLEnvManagerBasedRLEnvManagerBasedRLEnv)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Penalize terminated episodes that don’t correspond to episodic timeouts.


```python
classclassclass isaaclab.envs.mdp.rewards.isaaclab.envs.mdp.rewards.isaaclab.envs.mdp.rewards.is_terminated_termis_terminated_termis_terminated_term[source][source][source]
```

Penalize termination for specific terms that don’t correspond to episodic timeouts.


The parameters are as follows:


- attr:term_keys: The termination terms to penalize. This can be a string, a list of strings or regular expressions. Default is “.*” which penalizes all terminations.


The reward is computed as the sum of the termination terms that are not episodic timeouts. This means that the reward is 0 if the episode is terminated due to an episodic timeout. Otherwise, if two termination terms are active, the reward is 2.


Methods:


__init____init__(cfg, env) Initialize the manager term.


```python
__init____init____init__((cfgcfgcfg::: RewardTermCfgRewardTermCfgRewardTermCfg, envenvenv::: ManagerBasedRLEnvManagerBasedRLEnvManagerBasedRLEnv))[source][source][source]
```

Initialize the manager term.


**Parameters:**
 — cfg – The configuration object. env – The environment instance.


```python
isaaclab.envs.mdp.rewards.isaaclab.envs.mdp.rewards.isaaclab.envs.mdp.rewards.lin_vel_z_l2lin_vel_z_l2lin_vel_z_l2((envenvenv::: ManagerBasedRLEnvManagerBasedRLEnvManagerBasedRLEnv, asset_cfgasset_cfgasset_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg === SceneEntityCfg(name='robot', joint_names=None, joint_ids=slice(None, None, None), fixed_tendon_names=None, fixed_tendon_ids=slice(None, None, None), body_names=None, body_ids=slice(None, None, None), object_collection_names=None, object_collection_ids=slice(None, None, None), preserve_order=False)SceneEntityCfg(name='robot',SceneEntityCfg(name='robot', joint_names=None,joint_names=None, joint_ids=slice(None,joint_ids=slice(None, None,None, None),None), fixed_tendon_names=None,fixed_tendon_names=None, fixed_tendon_ids=slice(None,fixed_tendon_ids=slice(None, None,None, None),None), body_names=None,body_names=None, body_ids=slice(None,body_ids=slice(None, None,None, None),None), object_collection_names=None,object_collection_names=None, object_collection_ids=slice(None,object_collection_ids=slice(None, None,None, None),None), preserve_order=False)preserve_order=False))) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Penalize z-axis base linear velocity using L2 squared kernel.


```python
isaaclab.envs.mdp.rewards.isaaclab.envs.mdp.rewards.isaaclab.envs.mdp.rewards.ang_vel_xy_l2ang_vel_xy_l2ang_vel_xy_l2((envenvenv::: ManagerBasedRLEnvManagerBasedRLEnvManagerBasedRLEnv, asset_cfgasset_cfgasset_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg === SceneEntityCfg(name='robot', joint_names=None, joint_ids=slice(None, None, None), fixed_tendon_names=None, fixed_tendon_ids=slice(None, None, None), body_names=None, body_ids=slice(None, None, None), object_collection_names=None, object_collection_ids=slice(None, None, None), preserve_order=False)SceneEntityCfg(name='robot',SceneEntityCfg(name='robot', joint_names=None,joint_names=None, joint_ids=slice(None,joint_ids=slice(None, None,None, None),None), fixed_tendon_names=None,fixed_tendon_names=None, fixed_tendon_ids=slice(None,fixed_tendon_ids=slice(None, None,None, None),None), body_names=None,body_names=None, body_ids=slice(None,body_ids=slice(None, None,None, None),None), object_collection_names=None,object_collection_names=None, object_collection_ids=slice(None,object_collection_ids=slice(None, None,None, None),None), preserve_order=False)preserve_order=False))) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Penalize xy-axis base angular velocity using L2 squared kernel.


```python
isaaclab.envs.mdp.rewards.isaaclab.envs.mdp.rewards.isaaclab.envs.mdp.rewards.flat_orientation_l2flat_orientation_l2flat_orientation_l2((envenvenv::: ManagerBasedRLEnvManagerBasedRLEnvManagerBasedRLEnv, asset_cfgasset_cfgasset_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg === SceneEntityCfg(name='robot', joint_names=None, joint_ids=slice(None, None, None), fixed_tendon_names=None, fixed_tendon_ids=slice(None, None, None), body_names=None, body_ids=slice(None, None, None), object_collection_names=None, object_collection_ids=slice(None, None, None), preserve_order=False)SceneEntityCfg(name='robot',SceneEntityCfg(name='robot', joint_names=None,joint_names=None, joint_ids=slice(None,joint_ids=slice(None, None,None, None),None), fixed_tendon_names=None,fixed_tendon_names=None, fixed_tendon_ids=slice(None,fixed_tendon_ids=slice(None, None,None, None),None), body_names=None,body_names=None, body_ids=slice(None,body_ids=slice(None, None,None, None),None), object_collection_names=None,object_collection_names=None, object_collection_ids=slice(None,object_collection_ids=slice(None, None,None, None),None), preserve_order=False)preserve_order=False))) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Penalize non-flat base orientation using L2 squared kernel.


This is computed by penalizing the xy-components of the projected gravity vector.


```python
isaaclab.envs.mdp.rewards.isaaclab.envs.mdp.rewards.isaaclab.envs.mdp.rewards.base_height_l2base_height_l2base_height_l2((envenvenv::: ManagerBasedRLEnvManagerBasedRLEnvManagerBasedRLEnv, target_heighttarget_heighttarget_height::: floatfloatfloat, asset_cfgasset_cfgasset_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg === SceneEntityCfg(name='robot', joint_names=None, joint_ids=slice(None, None, None), fixed_tendon_names=None, fixed_tendon_ids=slice(None, None, None), body_names=None, body_ids=slice(None, None, None), object_collection_names=None, object_collection_ids=slice(None, None, None), preserve_order=False)SceneEntityCfg(name='robot',SceneEntityCfg(name='robot', joint_names=None,joint_names=None, joint_ids=slice(None,joint_ids=slice(None, None,None, None),None), fixed_tendon_names=None,fixed_tendon_names=None, fixed_tendon_ids=slice(None,fixed_tendon_ids=slice(None, None,None, None),None), body_names=None,body_names=None, body_ids=slice(None,body_ids=slice(None, None,None, None),None), object_collection_names=None,object_collection_names=None, object_collection_ids=slice(None,object_collection_ids=slice(None, None,None, None),None), preserve_order=False)preserve_order=False), sensor_cfgsensor_cfgsensor_cfg::: SceneEntityCfg | NoneSceneEntityCfgSceneEntityCfg ||| NoneNone === NoneNoneNone)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Penalize asset height from its target using L2 squared kernel.


> **Note** For flat terrain, target height is in the world frame. For rough terrain, sensor readings can adjust the target height to account for the terrain.


```python
isaaclab.envs.mdp.rewards.isaaclab.envs.mdp.rewards.isaaclab.envs.mdp.rewards.body_lin_acc_l2body_lin_acc_l2body_lin_acc_l2((envenvenv::: ManagerBasedRLEnvManagerBasedRLEnvManagerBasedRLEnv, asset_cfgasset_cfgasset_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg === SceneEntityCfg(name='robot', joint_names=None, joint_ids=slice(None, None, None), fixed_tendon_names=None, fixed_tendon_ids=slice(None, None, None), body_names=None, body_ids=slice(None, None, None), object_collection_names=None, object_collection_ids=slice(None, None, None), preserve_order=False)SceneEntityCfg(name='robot',SceneEntityCfg(name='robot', joint_names=None,joint_names=None, joint_ids=slice(None,joint_ids=slice(None, None,None, None),None), fixed_tendon_names=None,fixed_tendon_names=None, fixed_tendon_ids=slice(None,fixed_tendon_ids=slice(None, None,None, None),None), body_names=None,body_names=None, body_ids=slice(None,body_ids=slice(None, None,None, None),None), object_collection_names=None,object_collection_names=None, object_collection_ids=slice(None,object_collection_ids=slice(None, None,None, None),None), preserve_order=False)preserve_order=False))) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Penalize the linear acceleration of bodies using L2-kernel.


```python
isaaclab.envs.mdp.rewards.isaaclab.envs.mdp.rewards.isaaclab.envs.mdp.rewards.joint_torques_l2joint_torques_l2joint_torques_l2((envenvenv::: ManagerBasedRLEnvManagerBasedRLEnvManagerBasedRLEnv, asset_cfgasset_cfgasset_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg === SceneEntityCfg(name='robot', joint_names=None, joint_ids=slice(None, None, None), fixed_tendon_names=None, fixed_tendon_ids=slice(None, None, None), body_names=None, body_ids=slice(None, None, None), object_collection_names=None, object_collection_ids=slice(None, None, None), preserve_order=False)SceneEntityCfg(name='robot',SceneEntityCfg(name='robot', joint_names=None,joint_names=None, joint_ids=slice(None,joint_ids=slice(None, None,None, None),None), fixed_tendon_names=None,fixed_tendon_names=None, fixed_tendon_ids=slice(None,fixed_tendon_ids=slice(None, None,None, None),None), body_names=None,body_names=None, body_ids=slice(None,body_ids=slice(None, None,None, None),None), object_collection_names=None,object_collection_names=None, object_collection_ids=slice(None,object_collection_ids=slice(None, None,None, None),None), preserve_order=False)preserve_order=False))) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Penalize joint torques applied on the articulation using L2 squared kernel.


> **Note** Only the joints configured in asset_cfg.joint_ids will have their joint torques contribute to the term.


```python
isaaclab.envs.mdp.rewards.isaaclab.envs.mdp.rewards.isaaclab.envs.mdp.rewards.joint_vel_l1joint_vel_l1joint_vel_l1((envenvenv::: ManagerBasedRLEnvManagerBasedRLEnvManagerBasedRLEnv, asset_cfgasset_cfgasset_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Penalize joint velocities on the articulation using an L1-kernel.


```python
isaaclab.envs.mdp.rewards.isaaclab.envs.mdp.rewards.isaaclab.envs.mdp.rewards.joint_vel_l2joint_vel_l2joint_vel_l2((envenvenv::: ManagerBasedRLEnvManagerBasedRLEnvManagerBasedRLEnv, asset_cfgasset_cfgasset_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg === SceneEntityCfg(name='robot', joint_names=None, joint_ids=slice(None, None, None), fixed_tendon_names=None, fixed_tendon_ids=slice(None, None, None), body_names=None, body_ids=slice(None, None, None), object_collection_names=None, object_collection_ids=slice(None, None, None), preserve_order=False)SceneEntityCfg(name='robot',SceneEntityCfg(name='robot', joint_names=None,joint_names=None, joint_ids=slice(None,joint_ids=slice(None, None,None, None),None), fixed_tendon_names=None,fixed_tendon_names=None, fixed_tendon_ids=slice(None,fixed_tendon_ids=slice(None, None,None, None),None), body_names=None,body_names=None, body_ids=slice(None,body_ids=slice(None, None,None, None),None), object_collection_names=None,object_collection_names=None, object_collection_ids=slice(None,object_collection_ids=slice(None, None,None, None),None), preserve_order=False)preserve_order=False))) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Penalize joint velocities on the articulation using L2 squared kernel.


> **Note** Only the joints configured in asset_cfg.joint_ids will have their joint velocities contribute to the term.


```python
isaaclab.envs.mdp.rewards.isaaclab.envs.mdp.rewards.isaaclab.envs.mdp.rewards.joint_acc_l2joint_acc_l2joint_acc_l2((envenvenv::: ManagerBasedRLEnvManagerBasedRLEnvManagerBasedRLEnv, asset_cfgasset_cfgasset_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg === SceneEntityCfg(name='robot', joint_names=None, joint_ids=slice(None, None, None), fixed_tendon_names=None, fixed_tendon_ids=slice(None, None, None), body_names=None, body_ids=slice(None, None, None), object_collection_names=None, object_collection_ids=slice(None, None, None), preserve_order=False)SceneEntityCfg(name='robot',SceneEntityCfg(name='robot', joint_names=None,joint_names=None, joint_ids=slice(None,joint_ids=slice(None, None,None, None),None), fixed_tendon_names=None,fixed_tendon_names=None, fixed_tendon_ids=slice(None,fixed_tendon_ids=slice(None, None,None, None),None), body_names=None,body_names=None, body_ids=slice(None,body_ids=slice(None, None,None, None),None), object_collection_names=None,object_collection_names=None, object_collection_ids=slice(None,object_collection_ids=slice(None, None,None, None),None), preserve_order=False)preserve_order=False))) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Penalize joint accelerations on the articulation using L2 squared kernel.


> **Note** Only the joints configured in asset_cfg.joint_ids will have their joint accelerations contribute to the term.


```python
isaaclab.envs.mdp.rewards.isaaclab.envs.mdp.rewards.isaaclab.envs.mdp.rewards.joint_deviation_l1joint_deviation_l1joint_deviation_l1((envenvenv::: ManagerBasedRLEnvManagerBasedRLEnvManagerBasedRLEnv, asset_cfgasset_cfgasset_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg === SceneEntityCfg(name='robot', joint_names=None, joint_ids=slice(None, None, None), fixed_tendon_names=None, fixed_tendon_ids=slice(None, None, None), body_names=None, body_ids=slice(None, None, None), object_collection_names=None, object_collection_ids=slice(None, None, None), preserve_order=False)SceneEntityCfg(name='robot',SceneEntityCfg(name='robot', joint_names=None,joint_names=None, joint_ids=slice(None,joint_ids=slice(None, None,None, None),None), fixed_tendon_names=None,fixed_tendon_names=None, fixed_tendon_ids=slice(None,fixed_tendon_ids=slice(None, None,None, None),None), body_names=None,body_names=None, body_ids=slice(None,body_ids=slice(None, None,None, None),None), object_collection_names=None,object_collection_names=None, object_collection_ids=slice(None,object_collection_ids=slice(None, None,None, None),None), preserve_order=False)preserve_order=False))) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Penalize joint positions that deviate from the default one.


```python
isaaclab.envs.mdp.rewards.isaaclab.envs.mdp.rewards.isaaclab.envs.mdp.rewards.joint_pos_limitsjoint_pos_limitsjoint_pos_limits((envenvenv::: ManagerBasedRLEnvManagerBasedRLEnvManagerBasedRLEnv, asset_cfgasset_cfgasset_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg === SceneEntityCfg(name='robot', joint_names=None, joint_ids=slice(None, None, None), fixed_tendon_names=None, fixed_tendon_ids=slice(None, None, None), body_names=None, body_ids=slice(None, None, None), object_collection_names=None, object_collection_ids=slice(None, None, None), preserve_order=False)SceneEntityCfg(name='robot',SceneEntityCfg(name='robot', joint_names=None,joint_names=None, joint_ids=slice(None,joint_ids=slice(None, None,None, None),None), fixed_tendon_names=None,fixed_tendon_names=None, fixed_tendon_ids=slice(None,fixed_tendon_ids=slice(None, None,None, None),None), body_names=None,body_names=None, body_ids=slice(None,body_ids=slice(None, None,None, None),None), object_collection_names=None,object_collection_names=None, object_collection_ids=slice(None,object_collection_ids=slice(None, None,None, None),None), preserve_order=False)preserve_order=False))) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Penalize joint positions if they cross the soft limits.


This is computed as a sum of the absolute value of the difference between the joint position and the soft limits.


```python
isaaclab.envs.mdp.rewards.isaaclab.envs.mdp.rewards.isaaclab.envs.mdp.rewards.joint_vel_limitsjoint_vel_limitsjoint_vel_limits((envenvenv::: ManagerBasedRLEnvManagerBasedRLEnvManagerBasedRLEnv, soft_ratiosoft_ratiosoft_ratio::: floatfloatfloat, asset_cfgasset_cfgasset_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg === SceneEntityCfg(name='robot', joint_names=None, joint_ids=slice(None, None, None), fixed_tendon_names=None, fixed_tendon_ids=slice(None, None, None), body_names=None, body_ids=slice(None, None, None), object_collection_names=None, object_collection_ids=slice(None, None, None), preserve_order=False)SceneEntityCfg(name='robot',SceneEntityCfg(name='robot', joint_names=None,joint_names=None, joint_ids=slice(None,joint_ids=slice(None, None,None, None),None), fixed_tendon_names=None,fixed_tendon_names=None, fixed_tendon_ids=slice(None,fixed_tendon_ids=slice(None, None,None, None),None), body_names=None,body_names=None, body_ids=slice(None,body_ids=slice(None, None,None, None),None), object_collection_names=None,object_collection_names=None, object_collection_ids=slice(None,object_collection_ids=slice(None, None,None, None),None), preserve_order=False)preserve_order=False))) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Penalize joint velocities if they cross the soft limits.


This is computed as a sum of the absolute value of the difference between the joint velocity and the soft limits.


**Parameters:**
 — soft_ratio – The ratio of the soft limits to be used.


```python
isaaclab.envs.mdp.rewards.isaaclab.envs.mdp.rewards.isaaclab.envs.mdp.rewards.applied_torque_limitsapplied_torque_limitsapplied_torque_limits((envenvenv::: ManagerBasedRLEnvManagerBasedRLEnvManagerBasedRLEnv, asset_cfgasset_cfgasset_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg === SceneEntityCfg(name='robot', joint_names=None, joint_ids=slice(None, None, None), fixed_tendon_names=None, fixed_tendon_ids=slice(None, None, None), body_names=None, body_ids=slice(None, None, None), object_collection_names=None, object_collection_ids=slice(None, None, None), preserve_order=False)SceneEntityCfg(name='robot',SceneEntityCfg(name='robot', joint_names=None,joint_names=None, joint_ids=slice(None,joint_ids=slice(None, None,None, None),None), fixed_tendon_names=None,fixed_tendon_names=None, fixed_tendon_ids=slice(None,fixed_tendon_ids=slice(None, None,None, None),None), body_names=None,body_names=None, body_ids=slice(None,body_ids=slice(None, None,None, None),None), object_collection_names=None,object_collection_names=None, object_collection_ids=slice(None,object_collection_ids=slice(None, None,None, None),None), preserve_order=False)preserve_order=False))) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Penalize applied torques if they cross the limits.


This is computed as a sum of the absolute value of the difference between the applied torques and the limits.


> **Caution** Currently, this only works for explicit actuators since we manually compute the applied torques. For implicit actuators, we currently cannot retrieve the applied torques from the physics engine.


```python
isaaclab.envs.mdp.rewards.isaaclab.envs.mdp.rewards.isaaclab.envs.mdp.rewards.action_rate_l2action_rate_l2action_rate_l2((envenvenv::: ManagerBasedRLEnvManagerBasedRLEnvManagerBasedRLEnv)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Penalize the rate of change of the actions using L2 squared kernel.


```python
isaaclab.envs.mdp.rewards.isaaclab.envs.mdp.rewards.isaaclab.envs.mdp.rewards.action_l2action_l2action_l2((envenvenv::: ManagerBasedRLEnvManagerBasedRLEnvManagerBasedRLEnv)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Penalize the actions using L2 squared kernel.


```python
isaaclab.envs.mdp.rewards.isaaclab.envs.mdp.rewards.isaaclab.envs.mdp.rewards.undesired_contactsundesired_contactsundesired_contacts((envenvenv::: ManagerBasedRLEnvManagerBasedRLEnvManagerBasedRLEnv, thresholdthresholdthreshold::: floatfloatfloat, sensor_cfgsensor_cfgsensor_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Penalize undesired contacts as the number of violations that are above a threshold.


```python
isaaclab.envs.mdp.rewards.isaaclab.envs.mdp.rewards.isaaclab.envs.mdp.rewards.desired_contactsdesired_contactsdesired_contacts((envenvenv, sensor_cfgsensor_cfgsensor_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg, thresholdthresholdthreshold::: floatfloatfloat === 1.01.01.0)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Penalize if none of the desired contacts are present.


```python
isaaclab.envs.mdp.rewards.isaaclab.envs.mdp.rewards.isaaclab.envs.mdp.rewards.contact_forcescontact_forcescontact_forces((envenvenv::: ManagerBasedRLEnvManagerBasedRLEnvManagerBasedRLEnv, thresholdthresholdthreshold::: floatfloatfloat, sensor_cfgsensor_cfgsensor_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Penalize contact forces as the amount of violations of the net contact force.


```python
isaaclab.envs.mdp.rewards.isaaclab.envs.mdp.rewards.isaaclab.envs.mdp.rewards.track_lin_vel_xy_exptrack_lin_vel_xy_exptrack_lin_vel_xy_exp((envenvenv::: ManagerBasedRLEnvManagerBasedRLEnvManagerBasedRLEnv, stdstdstd::: floatfloatfloat, command_namecommand_namecommand_name::: strstrstr, asset_cfgasset_cfgasset_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg === SceneEntityCfg(name='robot', joint_names=None, joint_ids=slice(None, None, None), fixed_tendon_names=None, fixed_tendon_ids=slice(None, None, None), body_names=None, body_ids=slice(None, None, None), object_collection_names=None, object_collection_ids=slice(None, None, None), preserve_order=False)SceneEntityCfg(name='robot',SceneEntityCfg(name='robot', joint_names=None,joint_names=None, joint_ids=slice(None,joint_ids=slice(None, None,None, None),None), fixed_tendon_names=None,fixed_tendon_names=None, fixed_tendon_ids=slice(None,fixed_tendon_ids=slice(None, None,None, None),None), body_names=None,body_names=None, body_ids=slice(None,body_ids=slice(None, None,None, None),None), object_collection_names=None,object_collection_names=None, object_collection_ids=slice(None,object_collection_ids=slice(None, None,None, None),None), preserve_order=False)preserve_order=False))) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Reward tracking of linear velocity commands (xy axes) using exponential kernel.


```python
isaaclab.envs.mdp.rewards.isaaclab.envs.mdp.rewards.isaaclab.envs.mdp.rewards.track_ang_vel_z_exptrack_ang_vel_z_exptrack_ang_vel_z_exp((envenvenv::: ManagerBasedRLEnvManagerBasedRLEnvManagerBasedRLEnv, stdstdstd::: floatfloatfloat, command_namecommand_namecommand_name::: strstrstr, asset_cfgasset_cfgasset_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg === SceneEntityCfg(name='robot', joint_names=None, joint_ids=slice(None, None, None), fixed_tendon_names=None, fixed_tendon_ids=slice(None, None, None), body_names=None, body_ids=slice(None, None, None), object_collection_names=None, object_collection_ids=slice(None, None, None), preserve_order=False)SceneEntityCfg(name='robot',SceneEntityCfg(name='robot', joint_names=None,joint_names=None, joint_ids=slice(None,joint_ids=slice(None, None,None, None),None), fixed_tendon_names=None,fixed_tendon_names=None, fixed_tendon_ids=slice(None,fixed_tendon_ids=slice(None, None,None, None),None), body_names=None,body_names=None, body_ids=slice(None,body_ids=slice(None, None,None, None),None), object_collection_names=None,object_collection_names=None, object_collection_ids=slice(None,object_collection_ids=slice(None, None,None, None),None), preserve_order=False)preserve_order=False))) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Reward tracking of angular velocity commands (yaw) using exponential kernel.


## Terminations


Common functions that can be used to activate certain terminations.


The functions can be passed to the
[isaaclab.managers.TerminationTermCfg](isaaclab.managers.html#isaaclab.managers.TerminationTermCfg)
 object to enable
the termination introduced by the function.


**
Functions:
**


| time_outtime_out(env) | Terminate the episode when the episode length exceeds the maximum episode length. |

|---|---|

| command_resamplecommand_resample(env, command_name[, ...]) | Terminate the episode based on the total number of times commands have been re-sampled. |

| bad_orientationbad_orientation(env, limit_angle[, asset_cfg]) | Terminate when the asset's orientation is too far from the desired orientation limits. |

| root_height_below_minimumroot_height_below_minimum(env, minimum_height) | Terminate when the asset's root height is below the minimum height. |

| joint_pos_out_of_limitjoint_pos_out_of_limit(env[, asset_cfg]) | Terminate when the asset's joint positions are outside of the soft joint limits. |

| joint_pos_out_of_manual_limitjoint_pos_out_of_manual_limit(env, bounds[, ...]) | Terminate when the asset's joint positions are outside of the configured bounds. |

| joint_vel_out_of_limitjoint_vel_out_of_limit(env[, asset_cfg]) | Terminate when the asset's joint velocities are outside of the soft joint limits. |

| joint_vel_out_of_manual_limitjoint_vel_out_of_manual_limit(env, max_velocity) | Terminate when the asset's joint velocities are outside the provided limits. |

| joint_effort_out_of_limitjoint_effort_out_of_limit(env[, asset_cfg]) | Terminate when effort applied on the asset's joints are outside of the soft joint limits. |

| illegal_contactillegal_contact(env, threshold, sensor_cfg) | Terminate when the contact force on the sensor exceeds the force threshold. |


```python
isaaclab.envs.mdp.terminations.isaaclab.envs.mdp.terminations.isaaclab.envs.mdp.terminations.time_outtime_outtime_out((envenvenv::: ManagerBasedRLEnvManagerBasedRLEnvManagerBasedRLEnv)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Terminate the episode when the episode length exceeds the maximum episode length.


```python
isaaclab.envs.mdp.terminations.isaaclab.envs.mdp.terminations.isaaclab.envs.mdp.terminations.command_resamplecommand_resamplecommand_resample((envenvenv::: ManagerBasedRLEnvManagerBasedRLEnvManagerBasedRLEnv, command_namecommand_namecommand_name::: strstrstr, num_resamplesnum_resamplesnum_resamples::: intintint === 111)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Terminate the episode based on the total number of times commands have been re-sampled.


This makes the maximum episode length fluid in nature as it depends on how the commands are sampled. It is useful in situations where delayed rewards are used [RHBH22RHBH22].


```python
isaaclab.envs.mdp.terminations.isaaclab.envs.mdp.terminations.isaaclab.envs.mdp.terminations.bad_orientationbad_orientationbad_orientation((envenvenv::: ManagerBasedRLEnvManagerBasedRLEnvManagerBasedRLEnv, limit_anglelimit_anglelimit_angle::: floatfloatfloat, asset_cfgasset_cfgasset_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg === SceneEntityCfg(name='robot', joint_names=None, joint_ids=slice(None, None, None), fixed_tendon_names=None, fixed_tendon_ids=slice(None, None, None), body_names=None, body_ids=slice(None, None, None), object_collection_names=None, object_collection_ids=slice(None, None, None), preserve_order=False)SceneEntityCfg(name='robot',SceneEntityCfg(name='robot', joint_names=None,joint_names=None, joint_ids=slice(None,joint_ids=slice(None, None,None, None),None), fixed_tendon_names=None,fixed_tendon_names=None, fixed_tendon_ids=slice(None,fixed_tendon_ids=slice(None, None,None, None),None), body_names=None,body_names=None, body_ids=slice(None,body_ids=slice(None, None,None, None),None), object_collection_names=None,object_collection_names=None, object_collection_ids=slice(None,object_collection_ids=slice(None, None,None, None),None), preserve_order=False)preserve_order=False))) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Terminate when the asset’s orientation is too far from the desired orientation limits.


This is computed by checking the angle between the projected gravity vector and the z-axis.


```python
isaaclab.envs.mdp.terminations.isaaclab.envs.mdp.terminations.isaaclab.envs.mdp.terminations.root_height_below_minimumroot_height_below_minimumroot_height_below_minimum((envenvenv::: ManagerBasedRLEnvManagerBasedRLEnvManagerBasedRLEnv, minimum_heightminimum_heightminimum_height::: floatfloatfloat, asset_cfgasset_cfgasset_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg === SceneEntityCfg(name='robot', joint_names=None, joint_ids=slice(None, None, None), fixed_tendon_names=None, fixed_tendon_ids=slice(None, None, None), body_names=None, body_ids=slice(None, None, None), object_collection_names=None, object_collection_ids=slice(None, None, None), preserve_order=False)SceneEntityCfg(name='robot',SceneEntityCfg(name='robot', joint_names=None,joint_names=None, joint_ids=slice(None,joint_ids=slice(None, None,None, None),None), fixed_tendon_names=None,fixed_tendon_names=None, fixed_tendon_ids=slice(None,fixed_tendon_ids=slice(None, None,None, None),None), body_names=None,body_names=None, body_ids=slice(None,body_ids=slice(None, None,None, None),None), object_collection_names=None,object_collection_names=None, object_collection_ids=slice(None,object_collection_ids=slice(None, None,None, None),None), preserve_order=False)preserve_order=False))) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Terminate when the asset’s root height is below the minimum height.


> **Note** This is currently only supported for flat terrains, i.e. the minimum height is in the world frame.


```python
isaaclab.envs.mdp.terminations.isaaclab.envs.mdp.terminations.isaaclab.envs.mdp.terminations.joint_pos_out_of_limitjoint_pos_out_of_limitjoint_pos_out_of_limit((envenvenv::: ManagerBasedRLEnvManagerBasedRLEnvManagerBasedRLEnv, asset_cfgasset_cfgasset_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg === SceneEntityCfg(name='robot', joint_names=None, joint_ids=slice(None, None, None), fixed_tendon_names=None, fixed_tendon_ids=slice(None, None, None), body_names=None, body_ids=slice(None, None, None), object_collection_names=None, object_collection_ids=slice(None, None, None), preserve_order=False)SceneEntityCfg(name='robot',SceneEntityCfg(name='robot', joint_names=None,joint_names=None, joint_ids=slice(None,joint_ids=slice(None, None,None, None),None), fixed_tendon_names=None,fixed_tendon_names=None, fixed_tendon_ids=slice(None,fixed_tendon_ids=slice(None, None,None, None),None), body_names=None,body_names=None, body_ids=slice(None,body_ids=slice(None, None,None, None),None), object_collection_names=None,object_collection_names=None, object_collection_ids=slice(None,object_collection_ids=slice(None, None,None, None),None), preserve_order=False)preserve_order=False))) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Terminate when the asset’s joint positions are outside of the soft joint limits.


```python
isaaclab.envs.mdp.terminations.isaaclab.envs.mdp.terminations.isaaclab.envs.mdp.terminations.joint_pos_out_of_manual_limitjoint_pos_out_of_manual_limitjoint_pos_out_of_manual_limit((envenvenv::: ManagerBasedRLEnvManagerBasedRLEnvManagerBasedRLEnv, boundsboundsbounds::: tuple[float, float]tupletuple[[[floatfloat,,, floatfloat]]], asset_cfgasset_cfgasset_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg === SceneEntityCfg(name='robot', joint_names=None, joint_ids=slice(None, None, None), fixed_tendon_names=None, fixed_tendon_ids=slice(None, None, None), body_names=None, body_ids=slice(None, None, None), object_collection_names=None, object_collection_ids=slice(None, None, None), preserve_order=False)SceneEntityCfg(name='robot',SceneEntityCfg(name='robot', joint_names=None,joint_names=None, joint_ids=slice(None,joint_ids=slice(None, None,None, None),None), fixed_tendon_names=None,fixed_tendon_names=None, fixed_tendon_ids=slice(None,fixed_tendon_ids=slice(None, None,None, None),None), body_names=None,body_names=None, body_ids=slice(None,body_ids=slice(None, None,None, None),None), object_collection_names=None,object_collection_names=None, object_collection_ids=slice(None,object_collection_ids=slice(None, None,None, None),None), preserve_order=False)preserve_order=False))) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Terminate when the asset’s joint positions are outside of the configured bounds.


> **Note** This function is similar to joint_pos_out_of_limit()joint_pos_out_of_limit() but allows the user to specify the bounds manually.


```python
isaaclab.envs.mdp.terminations.isaaclab.envs.mdp.terminations.isaaclab.envs.mdp.terminations.joint_vel_out_of_limitjoint_vel_out_of_limitjoint_vel_out_of_limit((envenvenv::: ManagerBasedRLEnvManagerBasedRLEnvManagerBasedRLEnv, asset_cfgasset_cfgasset_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg === SceneEntityCfg(name='robot', joint_names=None, joint_ids=slice(None, None, None), fixed_tendon_names=None, fixed_tendon_ids=slice(None, None, None), body_names=None, body_ids=slice(None, None, None), object_collection_names=None, object_collection_ids=slice(None, None, None), preserve_order=False)SceneEntityCfg(name='robot',SceneEntityCfg(name='robot', joint_names=None,joint_names=None, joint_ids=slice(None,joint_ids=slice(None, None,None, None),None), fixed_tendon_names=None,fixed_tendon_names=None, fixed_tendon_ids=slice(None,fixed_tendon_ids=slice(None, None,None, None),None), body_names=None,body_names=None, body_ids=slice(None,body_ids=slice(None, None,None, None),None), object_collection_names=None,object_collection_names=None, object_collection_ids=slice(None,object_collection_ids=slice(None, None,None, None),None), preserve_order=False)preserve_order=False))) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Terminate when the asset’s joint velocities are outside of the soft joint limits.


```python
isaaclab.envs.mdp.terminations.isaaclab.envs.mdp.terminations.isaaclab.envs.mdp.terminations.joint_vel_out_of_manual_limitjoint_vel_out_of_manual_limitjoint_vel_out_of_manual_limit((envenvenv::: ManagerBasedRLEnvManagerBasedRLEnvManagerBasedRLEnv, max_velocitymax_velocitymax_velocity::: floatfloatfloat, asset_cfgasset_cfgasset_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg === SceneEntityCfg(name='robot', joint_names=None, joint_ids=slice(None, None, None), fixed_tendon_names=None, fixed_tendon_ids=slice(None, None, None), body_names=None, body_ids=slice(None, None, None), object_collection_names=None, object_collection_ids=slice(None, None, None), preserve_order=False)SceneEntityCfg(name='robot',SceneEntityCfg(name='robot', joint_names=None,joint_names=None, joint_ids=slice(None,joint_ids=slice(None, None,None, None),None), fixed_tendon_names=None,fixed_tendon_names=None, fixed_tendon_ids=slice(None,fixed_tendon_ids=slice(None, None,None, None),None), body_names=None,body_names=None, body_ids=slice(None,body_ids=slice(None, None,None, None),None), object_collection_names=None,object_collection_names=None, object_collection_ids=slice(None,object_collection_ids=slice(None, None,None, None),None), preserve_order=False)preserve_order=False))) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Terminate when the asset’s joint velocities are outside the provided limits.


```python
isaaclab.envs.mdp.terminations.isaaclab.envs.mdp.terminations.isaaclab.envs.mdp.terminations.joint_effort_out_of_limitjoint_effort_out_of_limitjoint_effort_out_of_limit((envenvenv::: ManagerBasedRLEnvManagerBasedRLEnvManagerBasedRLEnv, asset_cfgasset_cfgasset_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg === SceneEntityCfg(name='robot', joint_names=None, joint_ids=slice(None, None, None), fixed_tendon_names=None, fixed_tendon_ids=slice(None, None, None), body_names=None, body_ids=slice(None, None, None), object_collection_names=None, object_collection_ids=slice(None, None, None), preserve_order=False)SceneEntityCfg(name='robot',SceneEntityCfg(name='robot', joint_names=None,joint_names=None, joint_ids=slice(None,joint_ids=slice(None, None,None, None),None), fixed_tendon_names=None,fixed_tendon_names=None, fixed_tendon_ids=slice(None,fixed_tendon_ids=slice(None, None,None, None),None), body_names=None,body_names=None, body_ids=slice(None,body_ids=slice(None, None,None, None),None), object_collection_names=None,object_collection_names=None, object_collection_ids=slice(None,object_collection_ids=slice(None, None,None, None),None), preserve_order=False)preserve_order=False))) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Terminate when effort applied on the asset’s joints are outside of the soft joint limits.


In the actuators, the applied torque are the efforts applied on the joints. These are computed by clipping the computed torques to the joint limits. Hence, we check if the computed torques are equal to the applied torques. If they are not, it means that clipping has occurred.


```python
isaaclab.envs.mdp.terminations.isaaclab.envs.mdp.terminations.isaaclab.envs.mdp.terminations.illegal_contactillegal_contactillegal_contact((envenvenv::: ManagerBasedRLEnvManagerBasedRLEnvManagerBasedRLEnv, thresholdthresholdthreshold::: floatfloatfloat, sensor_cfgsensor_cfgsensor_cfg::: SceneEntityCfgSceneEntityCfgSceneEntityCfg)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Terminate when the contact force on the sensor exceeds the force threshold.


## Curriculum


Common functions that can be used to create curriculum for the learning environment.


The functions can be passed to the
[isaaclab.managers.CurriculumTermCfg](isaaclab.managers.html#isaaclab.managers.CurriculumTermCfg)
 object to enable
the curriculum introduced by the function.


**
Classes:
**


| modify_reward_weightmodify_reward_weight | Curriculum that modifies the reward weight based on a step-wise schedule. |

|---|---|

| modify_env_parammodify_env_param | Curriculum term for modifying an environment parameter at runtime. |

| modify_term_cfgmodify_term_cfg | Curriculum for modifying a manager term configuration at runtime. |


```python
classclassclass isaaclab.envs.mdp.curriculums.isaaclab.envs.mdp.curriculums.isaaclab.envs.mdp.curriculums.modify_reward_weightmodify_reward_weightmodify_reward_weight[source][source][source]
```

Curriculum that modifies the reward weight based on a step-wise schedule.


Methods:


__init____init__(cfg, env) Initialize the manager term.


```python
__init____init____init__((cfgcfgcfg::: CurriculumTermCfgCurriculumTermCfgCurriculumTermCfg, envenvenv::: ManagerBasedRLEnvManagerBasedRLEnvManagerBasedRLEnv))[source][source][source]
```

Initialize the manager term.


**Parameters:**
 — cfg – The configuration object. env – The environment instance.


```python
classclassclass isaaclab.envs.mdp.curriculums.isaaclab.envs.mdp.curriculums.isaaclab.envs.mdp.curriculums.modify_env_parammodify_env_parammodify_env_param[source][source][source]
```

Curriculum term for modifying an environment parameter at runtime.


This term helps modify an environment parameter (or attribute) at runtime. This parameter can be any attribute of the environment, such as the physics material properties, observation ranges, or any other configurable parameter that can be accessed via a dotted path.


The term uses the address parameter to specify the target attribute as a dotted path string. For instance, “event_manager.cfg.object_physics_material.func.material_buckets” would refer to the attribute material_buckets in the event manager’s event term “object_physics_material”, which is a tensor of sampled physics material properties.


The term uses the modify_fn parameter to specify the function that modifies the value of the target attribute. The function should have the signature:


def modify_fn(env, env_ids, old_value, **modify_params) -> new_value | modify_env_param.NO_CHANGE: # modify the value based on the old value and the modify parameters new_value = old_value + modify_params["value"] return new_value


where env is the learning environment, env_ids are the sub-environment indices, old_value is the current value of the target attribute, and modify_params are additional parameters that can be passed to the function. The function should return the new value to be set for the target attribute, or the special token modify_env_param.NO_CHANGE to indicate that the value should not be changed.


At the first call to the term after initialization, it compiles getter and setter functions for the target attribute specified by the address parameter. The getter retrieves the current value, and the setter writes a new value back to the attribute.


This term processes getter/setter accessors for a target attribute in an(specified by as an “address” in the term configuration cfg.params["address"]) the first time it is called, then on each invocation reads the current value, applies a user-provided modify_fn, and writes back the result. Since NoneNone in this case can sometime be desirable value to write, we use token, NO_CHANGENO_CHANGE, as non-modification signal to this class, see usage below.


```python
Usage:
```

def resample_bucket_range( env, env_id, data, static_friction_range, dynamic_friction_range, restitution_range, num_steps ): if env.common_step_counter > num_steps: range_list = [static_friction_range, dynamic_friction_range, restitution_range] ranges = torch.tensor(range_list, device="cpu") new_buckets = math_utils.sample_uniform(ranges[:, 0], ranges[:, 1], (len(data), 3), device="cpu") return new_buckets # if the step counter is not reached, return NO_CHANGE to indicate no modification. # we do this instead of returning None, since None is a valid value to set. # additionally, returning the input data would not change the value but still lead # to the setter being called, which may add overhead. return mdp.modify_env_param.NO_CHANGE object_physics_material_curriculum = CurrTerm( func=mdp.modify_env_param, params={ "address": "event_manager.cfg.object_physics_material.func.material_buckets", "modify_fn": resample_bucket_range, "modify_params": { "static_friction_range": [0.5, 1.0], "dynamic_friction_range": [0.3, 1.0], "restitution_range": [0.0, 0.5], "num_step": 120000, }, }, )


Attributes:


NO_CHANGENO_CHANGE Special token to indicate no change in the value to be set.


Methods:


__init____init__(cfg, env) Initialize the manager term.


```python
NO_CHANGENO_CHANGENO_CHANGE::: ClassVarClassVar === <object<object object>object>
```

Special token to indicate no change in the value to be set.


This token is used to signal that the modify_fn did not produce a new value. It can be returned by the modify_fn to indicate that the current value should remain unchanged.


```python
__init____init____init__((cfgcfgcfg::: CurriculumTermCfgCurriculumTermCfgCurriculumTermCfg, envenvenv::: ManagerBasedRLEnvManagerBasedRLEnvManagerBasedRLEnv))[source][source][source]
```

Initialize the manager term.


**Parameters:**
 — cfg – The configuration object. env – The environment instance.


```python
classclassclass isaaclab.envs.mdp.curriculums.isaaclab.envs.mdp.curriculums.isaaclab.envs.mdp.curriculums.modify_term_cfgmodify_term_cfgmodify_term_cfg[source][source][source]
```

Curriculum for modifying a manager term configuration at runtime.


This class inherits from modify_env_parammodify_env_param and is specifically designed to modify the configuration of a manager term in the environment. It mainly adds the convenience of using a simplified address style that uses “s.” as a prefix to refer to the manager’s configuration.


For instance, instead of writing “event_manager.cfg.object_physics_material.func.material_buckets”, you can write “events.object_physics_material.func.material_buckets” to refer to the same term configuration. The same applies to other managers, such as “observations”, “commands”, “rewards”, and “terminations”.


Internally, it replaces the first occurrence of “s.” in the address with “_manager.cfg.”, thus transforming the simplified address into a full manager path.


```python
Usage:
```

def override_value(env, env_ids, data, value, num_steps): if env.common_step_counter > num_steps: return value return mdp.modify_term_cfg.NO_CHANGE command_object_pose_xrange_adr = CurrTerm( func=mdp.modify_term_cfg, params={ "address": "commands.object_pose.ranges.pos_x", # note: `_manager.cfg` is omitted "modify_fn": override_value, "modify_params": {"value": (-0.75, -0.25), "num_steps": 12000}, }, )


Methods:


__init____init__(cfg, env) Initialize the manager term.


```python
__init____init____init__((cfgcfgcfg, envenvenv))[source][source][source]
```

Initialize the manager term.


**Parameters:**
 — cfg – The configuration object. env – The environment instance.


