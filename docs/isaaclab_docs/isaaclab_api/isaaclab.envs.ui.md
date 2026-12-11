# isaaclab.envs.ui


# isaaclab.envs.ui


Sub-module providing UI window implementation for environments.


The UI elements are used to control the environment and visualize the state of the environment.
This includes functionalities such as tracking a robot in the simulation,
toggling different debug visualization tools, and other user-defined functionalities.


Classes


| BaseEnvWindowBaseEnvWindow | Window manager for the basic environment. |

|---|---|

| ManagerBasedRLEnvWindowManagerBasedRLEnvWindow | Window manager for the RL environment. |

| ViewportCameraControllerViewportCameraController | This class handles controlling the camera associated with a viewport in the simulator. |


## Base Environment UI


```python
classclassclass isaaclab.envs.ui.isaaclab.envs.ui.isaaclab.envs.ui.BaseEnvWindowBaseEnvWindowBaseEnvWindow[source][source][source]
```

Window manager for the basic environment.


This class creates a window that is used to control the environment. The window contains controls for rendering, debug visualization, and other environment-specific UI elements.


Users can add their own UI elements to the window by using the with context manager. This can be done either be inheriting the class or by using the env.window object directly from the standalone execution script.


```python
Example for adding a UI element from the standalone execution script:
```

>>> with env.window.ui_window_elements["main_vstack"]: >>> ui.Label("My UI element")


Methods:


__init____init__(env[, window_name]) Initialize the window.


```python
__init____init____init__((envenvenv::: ManagerBasedEnvManagerBasedEnvManagerBasedEnv, window_namewindow_namewindow_name::: strstrstr === 'IsaacLab''IsaacLab''IsaacLab'))[source][source][source]
```

Initialize the window.


**Parameters:**
 — env – The environment object. window_name – The name of the window. Defaults to “IsaacLab”.


## Config Based RL Environment UI


```python
classclassclass isaaclab.envs.ui.isaaclab.envs.ui.isaaclab.envs.ui.ManagerBasedRLEnvWindowManagerBasedRLEnvWindowManagerBasedRLEnvWindow[source][source][source]
```

Bases: BaseEnvWindowBaseEnvWindow


Window manager for the RL environment.


On top of the basic environment window, this class adds controls for the RL environment. This includes visualization of the command manager.


Methods:


__init____init__(env[, window_name]) Initialize the window.


```python
__init____init____init__((envenvenv::: ManagerBasedRLEnvManagerBasedRLEnvManagerBasedRLEnv, window_namewindow_namewindow_name::: strstrstr === 'IsaacLab''IsaacLab''IsaacLab'))[source][source][source]
```

Initialize the window.


**Parameters:**
 — env – The environment object. window_name – The name of the window. Defaults to “IsaacLab”.


## Viewport Camera Controller


```python
classclassclass isaaclab.envs.ui.isaaclab.envs.ui.isaaclab.envs.ui.ViewportCameraControllerViewportCameraControllerViewportCameraController[source][source][source]
```

This class handles controlling the camera associated with a viewport in the simulator.


It can be used to set the viewpoint camera to track different origin types:


- **world**: the center of the world (static)

- **env**: the center of an environment (static)

- **asset_root**: the root of an asset in the scene (e.g. tracking a robot moving in the scene)


On creation, the camera is set to track the origin type specified in the configuration.


For the asset_root origin type, the camera is updated at each rendering step to track the asset’s root position. For this, it registers a callback to the post update event stream from the simulation app.


Methods:


__init____init__(env, cfg) Initialize the ViewportCameraController. set_view_env_indexset_view_env_index(env_index) Sets the environment index for the camera view. update_view_to_worldupdate_view_to_world() Updates the viewer's origin to the origin of the world which is (0, 0, 0). update_view_to_envupdate_view_to_env() Updates the viewer's origin to the origin of the selected environment. update_view_to_asset_rootupdate_view_to_asset_root(asset_name) Updates the viewer's origin based upon the root of an asset in the scene. update_view_to_asset_bodyupdate_view_to_asset_body(asset_name, body_name) Updates the viewer's origin based upon the body of an asset in the scene. update_view_locationupdate_view_location([eye, lookat]) Updates the camera view pose based on the current viewer origin and the eye and lookat positions.


Attributes:


cfgcfg The configuration for the viewer.


```python
__init____init____init__((envenvenv::: ManagerBasedEnv | DirectRLEnvManagerBasedEnvManagerBasedEnv ||| DirectRLEnvDirectRLEnv, cfgcfgcfg::: ViewerCfgViewerCfgViewerCfg))[source][source][source]
```

Initialize the ViewportCameraController.


**Parameters:**
 — env – The environment. cfg – The configuration for the viewport camera controller.


**Raises:**
 — ValueErrorValueError – If origin type is configured to be “env” but cfg.env_index is out of bounds. ValueErrorValueError – If origin type is configured to be “asset_root” but cfg.asset_name is unset.


```python
propertypropertyproperty cfgcfgcfg::: ViewerCfgViewerCfg
```

The configuration for the viewer.


```python
set_view_env_indexset_view_env_indexset_view_env_index((env_indexenv_indexenv_index::: intintint))[source][source][source]
```

Sets the environment index for the camera view.


**Parameters:**
 — env_index – The index of the environment to set the camera view to.


**Raises:**
 — ValueErrorValueError – If the environment index is out of bounds. It should be between 0 and num_envs - 1.


```python
update_view_to_worldupdate_view_to_worldupdate_view_to_world(())[source][source][source]
```

Updates the viewer’s origin to the origin of the world which is (0, 0, 0).


```python
update_view_to_envupdate_view_to_envupdate_view_to_env(())[source][source][source]
```

Updates the viewer’s origin to the origin of the selected environment.


```python
update_view_to_asset_rootupdate_view_to_asset_rootupdate_view_to_asset_root((asset_nameasset_nameasset_name::: strstrstr))[source][source][source]
```

Updates the viewer’s origin based upon the root of an asset in the scene.


**Parameters:**
 — asset_name – The name of the asset in the scene. The name should match the name of the asset in the scene.


**Raises:**
 — ValueErrorValueError – If the asset is not in the scene.


```python
update_view_to_asset_bodyupdate_view_to_asset_bodyupdate_view_to_asset_body((asset_nameasset_nameasset_name::: strstrstr, body_namebody_namebody_name::: strstrstr))[source][source][source]
```

Updates the viewer’s origin based upon the body of an asset in the scene.


**Parameters:**
 — asset_name – The name of the asset in the scene. The name should match the name of the asset in the scene. body_name – The name of the body in the asset.


**Raises:**
 — ValueErrorValueError – If the asset is not in the scene or the body is not valid.


```python
update_view_locationupdate_view_locationupdate_view_location((eyeeyeeye::: Sequence[float] | NoneSequenceSequence[[[floatfloat]]] ||| NoneNone === NoneNoneNone, lookatlookatlookat::: Sequence[float] | NoneSequenceSequence[[[floatfloat]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Updates the camera view pose based on the current viewer origin and the eye and lookat positions.


**Parameters:**
 — eye – The eye position of the camera. If None, the current eye position is used. lookat – The lookat position of the camera. If None, the current lookat position is used.


