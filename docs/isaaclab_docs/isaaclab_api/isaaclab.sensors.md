# isaaclab.sensors


# isaaclab.sensors


Sub-package containing various sensor classes implementations.


This subpackage contains the sensor classes that are compatible with Isaac Sim. We include both
USD-based and custom sensors:


- **USD-prim sensors**: Available in Omniverse and require creating a USD prim for them. For instance, RTX ray tracing camera and lidar sensors.

- **USD-schema sensors**: Available in Omniverse and require creating a USD schema on an existing prim. For instance, contact sensors and frame transformers.

- **Custom sensors**: Implemented in Python and do not require creating any USD prim or schema. For instance, warp-based ray-casters.


Due to the above categorization, the prim paths passed to the sensor’s configuration class
are interpreted differently based on the sensor type. The following table summarizes the
interpretation of the prim paths for different sensor types:


| Sensor Type | Example Prim Path | Pre-check |

|---|---|---|

| Camera | /World/robot/base/camera | Leaf is available, and it will spawn a USD camera |

| Contact Sensor | /World/robot/feet_* | Leaf is available and checks if the schema exists |

| Ray Caster | /World/robot/base | Leaf exists and is a physics body (Articulation / Rigid Body) |

| Frame Transformer | /World/robot/base | Leaf exists and is a physics body (Articulation / Rigid Body) |

| Imu | /World/robot/base | Leaf exists and is a physics body (Rigid Body) |


Submodules


| patternspatterns | Sub-module for ray-casting patterns used by the ray-caster. |

|---|---|


Classes


| SensorBaseSensorBase | The base class for implementing a sensor. |

|---|---|

| SensorBaseCfgSensorBaseCfg | Configuration parameters for a sensor. |

| CameraCamera | The camera sensor for acquiring visual data. |

| CameraDataCameraData | Data container for the camera sensor. |

| CameraCfgCameraCfg | Configuration for a camera sensor. |

| TiledCameraTiledCamera | The tiled rendering based camera sensor for acquiring the same data as the Camera class. |

| TiledCameraCfgTiledCameraCfg | Configuration for a tiled rendering-based camera sensor. |

| ContactSensorContactSensor | A contact reporting sensor. |

| ContactSensorDataContactSensorData | Data container for the contact reporting sensor. |

| ContactSensorCfgContactSensorCfg | Configuration for the contact sensor. |

| FrameTransformerFrameTransformer | A sensor for reporting frame transforms. |

| FrameTransformerDataFrameTransformerData | Data container for the frame transformer sensor. |

| FrameTransformerCfgFrameTransformerCfg | Configuration for the frame transformer sensor. |

| RayCasterRayCaster | A ray-casting sensor. |

| RayCasterDataRayCasterData | Data container for the ray-cast sensor. |

| RayCasterCfgRayCasterCfg | Configuration for the ray-cast sensor. |

| RayCasterCameraRayCasterCamera | A ray-casting camera sensor. |

| RayCasterCameraCfgRayCasterCameraCfg | Configuration for the ray-cast sensor. |

| MultiMeshRayCasterMultiMeshRayCaster | A multi-mesh ray-casting sensor. |

| MultiMeshRayCasterDataMultiMeshRayCasterData | Data container for the multi-mesh ray-cast sensor. |

| MultiMeshRayCasterCfgMultiMeshRayCasterCfg | Configuration for the multi-mesh ray-cast sensor. |

| MultiMeshRayCasterCameraMultiMeshRayCasterCamera | A multi-mesh ray-casting camera sensor. |

| MultiMeshRayCasterCameraCfgMultiMeshRayCasterCameraCfg | Configuration for the multi-mesh ray-cast camera sensor. |

| ImuImu | The Inertia Measurement Unit (IMU) sensor. |

| ImuCfgImuCfg | Configuration for an Inertial Measurement Unit (IMU) sensor. |


## Sensor Base


```python
classclassclass isaaclab.sensors.isaaclab.sensors.isaaclab.sensors.SensorBaseSensorBaseSensorBase[source][source][source]
```

The base class for implementing a sensor.


The implementation is based on lazy evaluation. The sensor data is only updated when the user tries accessing the data through the datadata property or sets force_compute=True in the update() method. This is done to avoid unnecessary computation when the sensor data is not used.


The sensor is updated at the specified update period. If the update period is zero, then the sensor is updated at every simulation step.


Methods:


__init____init__(cfg) Initialize the sensor class. set_debug_visset_debug_vis(debug_vis) Sets whether to visualize the sensor data. resetreset([env_ids]) Resets the sensor internals.


Attributes:


is_initializedis_initialized Whether the sensor is initialized. num_instancesnum_instances Number of instances of the sensor. devicedevice Memory device for computation. datadata Data from the sensor. has_debug_vis_implementationhas_debug_vis_implementation Whether the sensor has a debug visualization implemented.


```python
__init____init____init__((cfgcfgcfg::: SensorBaseCfgSensorBaseCfgSensorBaseCfg))[source][source][source]
```

Initialize the sensor class.


**Parameters:**
 — cfg – The configuration parameters for the sensor.


```python
propertypropertyproperty is_initializedis_initializedis_initialized::: boolbool
```

Whether the sensor is initialized.


Returns True if the sensor is initialized, False otherwise.


```python
propertypropertyproperty num_instancesnum_instancesnum_instances::: intint
```

Number of instances of the sensor.


This is equal to the number of sensors per environment multiplied by the number of environments.


```python
propertypropertyproperty devicedevicedevice::: strstr
```

Memory device for computation.


```python
abstractabstractabstract propertypropertyproperty datadatadata::: AnyAny
```

Data from the sensor.


This property is only updated when the user tries to access the data. This is done to avoid unnecessary computation when the sensor data is not used.


For updating the sensor when this property is accessed, you can use the following code snippet in your sensor implementation:


# update sensors if needed self._update_outdated_buffers() # return the data (where `_data` is the data for the sensor) return self._data


```python
propertypropertyproperty has_debug_vis_implementationhas_debug_vis_implementationhas_debug_vis_implementation::: boolbool
```

Whether the sensor has a debug visualization implemented.


```python
set_debug_visset_debug_visset_debug_vis((debug_visdebug_visdebug_vis::: boolboolbool)) → bool→→ boolboolbool[source][source][source]
```

Sets whether to visualize the sensor data.


**Parameters:**
 — debug_vis – Whether to visualize the sensor data.


**Returns:**
 — Whether the debug visualization was successfully set. False if the sensor does not support debug visualization.


```python
resetresetreset((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Resets the sensor internals.


**Parameters:**
 — env_ids – The sensor ids to reset. Defaults to None.


```python
classclassclass isaaclab.sensors.isaaclab.sensors.isaaclab.sensors.SensorBaseCfgSensorBaseCfgSensorBaseCfg[source][source][source]
```

Configuration parameters for a sensor.


Attributes:


prim_pathprim_path Prim path (or expression) to the sensor. update_periodupdate_period Update period of the sensor buffers (in seconds). history_lengthhistory_length Number of past frames to store in the sensor buffers. debug_visdebug_vis Whether to visualize the sensor.


```python
prim_pathprim_pathprim_path::: strstr
```

Prim path (or expression) to the sensor.


> **Note** The expression can contain the environment namespace regex {ENV_REGEX_NS} which will be replaced with the environment namespace. Example: {ENV_REGEX_NS}/Robot/sensor will be replaced with /World/envs/env_.*/Robot/sensor.


```python
update_periodupdate_periodupdate_period::: floatfloat
```

Update period of the sensor buffers (in seconds). Defaults to 0.0 (update every step).


```python
history_lengthhistory_lengthhistory_length::: intint
```

Number of past frames to store in the sensor buffers. Defaults to 0, which means that only the current data is stored (no history).


```python
debug_visdebug_visdebug_vis::: boolbool
```

Whether to visualize the sensor. Defaults to False.


## USD Camera


```python
classclassclass isaaclab.sensors.isaaclab.sensors.isaaclab.sensors.CameraCameraCamera[source][source][source]
```

Bases: SensorBaseSensorBase


The camera sensor for acquiring visual data.


This class wraps over the UsdGeom CameraUsdGeom Camera for providing a consistent API for acquiring visual data. It ensures that the camera follows the ROS convention for the coordinate system.


Summarizing from the replicator extensionreplicator extension, the following sensor types are supported:


- `"rgb"`: A 3-channel rendered color image.

- `"rgba"`: A 4-channel rendered color image with alpha channel.

- `"distance_to_camera"`: An image containing the distance to camera optical center.

- `"distance_to_image_plane"`: An image containing distances of 3D points from camera plane along camera’s z-axis.

- `"depth"`: The same as `"distance_to_image_plane"`.

- `"normals"`: An image containing the local surface normal vectors at each pixel.

- `"motion_vectors"`: An image containing the motion vector data at each pixel.

- `"semantic_segmentation"`: The semantic segmentation data.

- `"instance_segmentation_fast"`: The instance segmentation data.

- `"instance_id_segmentation_fast"`: The instance id segmentation data.


> **Note** Currently the following sensor types are not supported in a “view” format: "instance_segmentation": The instance segmentation data. Please use the fast counterparts instead. "instance_id_segmentation": The instance id segmentation data. Please use the fast counterparts instead. "bounding_box_2d_tight": The tight 2D bounding box data (only contains non-occluded regions). "bounding_box_2d_tight_fast": The tight 2D bounding box data (only contains non-occluded regions). "bounding_box_2d_loose": The loose 2D bounding box data (contains occluded regions). "bounding_box_2d_loose_fast": The loose 2D bounding box data (contains occluded regions). "bounding_box_3d": The 3D view space bounding box data. "bounding_box_3d_fast": The 3D view space bounding box data.


Attributes:


cfgcfg The configuration parameters. UNSUPPORTED_TYPESUNSUPPORTED_TYPES The set of sensor types that are not supported by the camera class. num_instancesnum_instances Number of instances of the sensor. datadata Data from the sensor. frameframe Frame number when the measurement took place. render_product_pathsrender_product_paths The path of the render products for the cameras. image_shapeimage_shape A tuple containing (height, width) of the camera sensor. devicedevice Memory device for computation. has_debug_vis_implementationhas_debug_vis_implementation Whether the sensor has a debug visualization implemented. is_initializedis_initialized Whether the sensor is initialized.


Methods:


__init____init__(cfg) Initializes the camera sensor. set_intrinsic_matricesset_intrinsic_matrices(matrices[, ...]) Set parameters of the USD camera from its intrinsic matrix. set_world_posesset_world_poses([positions, orientations, ...]) Set the pose of the camera w.r.t. set_world_poses_from_viewset_world_poses_from_view(eyes, targets[, ...]) Set the poses of the camera from the eye position and look-at target position. resetreset([env_ids]) Resets the sensor internals. set_debug_visset_debug_vis(debug_vis) Sets whether to visualize the sensor data.


```python
cfgcfgcfg::: CameraCfgCameraCfg
```

The configuration parameters.


```python
UNSUPPORTED_TYPESUNSUPPORTED_TYPESUNSUPPORTED_TYPES::: setset[[[strstr]]] === {'bounding_box_2d_loose',{'bounding_box_2d_loose', 'bounding_box_2d_loose_fast','bounding_box_2d_loose_fast', 'bounding_box_2d_tight','bounding_box_2d_tight', 'bounding_box_2d_tight_fast','bounding_box_2d_tight_fast', 'bounding_box_3d','bounding_box_3d', 'bounding_box_3d_fast','bounding_box_3d_fast', 'instance_id_segmentation','instance_id_segmentation', 'instance_segmentation'}'instance_segmentation'}
```

The set of sensor types that are not supported by the camera class.


```python
__init____init____init__((cfgcfgcfg::: CameraCfgCameraCfgCameraCfg))[source][source][source]
```

Initializes the camera sensor.


**Parameters:**
 — cfg – The configuration parameters.


**Raises:**
 — RuntimeErrorRuntimeError – If no camera prim is found at the given path. ValueErrorValueError – If the provided data types are not supported by the camera.


```python
propertypropertyproperty num_instancesnum_instancesnum_instances::: intint
```

Number of instances of the sensor.


This is equal to the number of sensors per environment multiplied by the number of environments.


```python
propertypropertyproperty datadatadata::: CameraDataCameraData
```

Data from the sensor.


This property is only updated when the user tries to access the data. This is done to avoid unnecessary computation when the sensor data is not used.


For updating the sensor when this property is accessed, you can use the following code snippet in your sensor implementation:


# update sensors if needed self._update_outdated_buffers() # return the data (where `_data` is the data for the sensor) return self._data


```python
propertypropertyproperty frameframeframe::: torch.tensortorch.tensor
```

Frame number when the measurement took place.


```python
propertypropertyproperty render_product_pathsrender_product_pathsrender_product_paths::: listlist[[[strstr]]]
```

The path of the render products for the cameras.


This can be used via replicator interfaces to attach to writes or external annotator registry.


```python
propertypropertyproperty image_shapeimage_shapeimage_shape::: tupletuple[[[intint,,, intint]]]
```

A tuple containing (height, width) of the camera sensor.


```python
set_intrinsic_matricesset_intrinsic_matricesset_intrinsic_matrices((matricesmatricesmatrices::: torch.Tensortorch.Tensortorch.Tensor, focal_lengthfocal_lengthfocal_length::: float | Nonefloatfloat ||| NoneNone === NoneNoneNone, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set parameters of the USD camera from its intrinsic matrix.


The intrinsic matrix is used to set the following parameters to the USD camera:


- `focal_length`: The focal length of the camera.

- `horizontal_aperture`: The horizontal aperture of the camera.

- `vertical_aperture`: The vertical aperture of the camera.

- `horizontal_aperture_offset`: The horizontal offset of the camera.

- `vertical_aperture_offset`: The vertical offset of the camera.


> **Warning** Due to limitations of Omniverse camera, we need to assume that the camera is a spherical lens, i.e. has square pixels, and the optical center is centered at the camera eye. If this assumption is not true in the input intrinsic matrix, then the camera will not set up correctly.


**Parameters:**
 — matrices – The intrinsic matrices for the camera. Shape is (N, 3, 3). focal_length – Perspective focal length (in cm) used to calculate pixel size. Defaults to None. If None, focal_length will be calculated 1 / width. env_ids – A sensor ids to manipulate. Defaults to None, which means all sensor indices.


```python
set_world_posesset_world_posesset_world_poses((positionspositionspositions::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone, orientationsorientationsorientations::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone, conventionconventionconvention::: Literal['opengl', 'ros', 'world']LiteralLiteral[[['opengl''opengl''opengl',,, 'ros''ros''ros',,, 'world''world''world']]] === 'ros''ros''ros'))[source][source][source]
```

Set the pose of the camera w.r.t. the world frame using specified convention.


Since different fields use different conventions for camera orientations, the method allows users to set the camera poses in the specified convention. Possible conventions are:


- `"opengl"` - forward axis: -Z - up axis +Y - Offset is applied in the OpenGL (Usd.Camera) convention

- `"ros"` - forward axis: +Z - up axis -Y - Offset is applied in the ROS convention

- `"world"` - forward axis: +X - up axis +Z - Offset is applied in the World Frame convention


See isaaclab.sensors.camera.utils.convert_camera_frame_orientation_convention() for more details on the conventions.


**Parameters:**
 — positions – The cartesian coordinates (in meters). Shape is (N, 3). Defaults to None, in which case the camera position in not changed. orientations – The quaternion orientation in (w, x, y, z). Shape is (N, 4). Defaults to None, in which case the camera orientation in not changed. env_ids – A sensor ids to manipulate. Defaults to None, which means all sensor indices. convention – The convention in which the poses are fed. Defaults to “ros”.


**Raises:**
 — RuntimeErrorRuntimeError – If the camera prim is not set. Need to call initialize() method first.


```python
set_world_poses_from_viewset_world_poses_from_viewset_world_poses_from_view((eyeseyeseyes::: torch.Tensortorch.Tensortorch.Tensor, targetstargetstargets::: torch.Tensortorch.Tensortorch.Tensor, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set the poses of the camera from the eye position and look-at target position.


**Parameters:**
 — eyes – The positions of the camera’s eye. Shape is (N, 3). targets – The target locations to look at. Shape is (N, 3). env_ids – A sensor ids to manipulate. Defaults to None, which means all sensor indices.


**Raises:**
 — RuntimeErrorRuntimeError – If the camera prim is not set. Need to call initialize() method first. NotImplementedErrorNotImplementedError – If the stage up-axis is not “Y” or “Z”.


```python
resetresetreset((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Resets the sensor internals.


**Parameters:**
 — env_ids – The sensor ids to reset. Defaults to None.


```python
propertypropertyproperty devicedevicedevice::: strstr
```

Memory device for computation.


```python
propertypropertyproperty has_debug_vis_implementationhas_debug_vis_implementationhas_debug_vis_implementation::: boolbool
```

Whether the sensor has a debug visualization implemented.


```python
propertypropertyproperty is_initializedis_initializedis_initialized::: boolbool
```

Whether the sensor is initialized.


Returns True if the sensor is initialized, False otherwise.


```python
set_debug_visset_debug_visset_debug_vis((debug_visdebug_visdebug_vis::: boolboolbool)) → bool→→ boolboolbool
```

Sets whether to visualize the sensor data.


**Parameters:**
 — debug_vis – Whether to visualize the sensor data.


**Returns:**
 — Whether the debug visualization was successfully set. False if the sensor does not support debug visualization.


```python
classclassclass isaaclab.sensors.isaaclab.sensors.isaaclab.sensors.CameraDataCameraDataCameraData[source][source][source]
```

Data container for the camera sensor.


Attributes:


pos_wpos_w Position of the sensor origin in world frame, following ROS convention. quat_w_worldquat_w_world Quaternion orientation (w, x, y, z) of the sensor origin in world frame, following the world coordinate frame image_shapeimage_shape A tuple containing (height, width) of the camera sensor. intrinsic_matricesintrinsic_matrices The intrinsic matrices for the camera. outputoutput The retrieved sensor data with sensor types as key. infoinfo The retrieved sensor info with sensor types as key. quat_w_rosquat_w_ros Quaternion orientation (w, x, y, z) of the sensor origin in the world frame, following ROS convention. quat_w_openglquat_w_opengl Quaternion orientation (w, x, y, z) of the sensor origin in the world frame, following Opengl / USD Camera convention.


```python
pos_wpos_wpos_w::: torch.Tensortorch.Tensor === NoneNone
```

Position of the sensor origin in world frame, following ROS convention.


Shape is (N, 3) where N is the number of sensors.


```python
quat_w_worldquat_w_worldquat_w_world::: torch.Tensortorch.Tensor === NoneNone
```

Quaternion orientation (w, x, y, z) of the sensor origin in world frame, following the world coordinate frame


> **Note** World frame convention follows the camera aligned with forward axis +X and up axis +Z.


Shape is (N, 4) where N is the number of sensors.


```python
image_shapeimage_shapeimage_shape::: tupletuple[[[intint,,, intint]]] === NoneNone
```

A tuple containing (height, width) of the camera sensor.


```python
intrinsic_matricesintrinsic_matricesintrinsic_matrices::: torch.Tensortorch.Tensor === NoneNone
```

The intrinsic matrices for the camera.


Shape is (N, 3, 3) where N is the number of sensors.


```python
outputoutputoutput::: dictdict[[[strstr,,, torch.Tensortorch.Tensor]]] === NoneNone
```

The retrieved sensor data with sensor types as key.


The format of the data is available in the Replicator DocumentationReplicator Documentation. For semantic-based data, this corresponds to the "data" key in the output of the sensor.


```python
infoinfoinfo::: listlist[[[dictdict[[[strstr,,, AnyAny]]]]]] === NoneNone
```

The retrieved sensor info with sensor types as key.


This contains extra information provided by the sensor such as semantic segmentation label mapping, prim paths. For semantic-based data, this corresponds to the "info" key in the output of the sensor. For other sensor types, the info is empty.


```python
propertypropertyproperty quat_w_rosquat_w_rosquat_w_ros::: torch.Tensortorch.Tensor
```

Quaternion orientation (w, x, y, z) of the sensor origin in the world frame, following ROS convention.


> **Note** ROS convention follows the camera aligned with forward axis +Z and up axis -Y.


Shape is (N, 4) where N is the number of sensors.


```python
propertypropertyproperty quat_w_openglquat_w_openglquat_w_opengl::: torch.Tensortorch.Tensor
```

Quaternion orientation (w, x, y, z) of the sensor origin in the world frame, following Opengl / USD Camera convention.


> **Note** OpenGL convention follows the camera aligned with forward axis -Z and up axis +Y.


Shape is (N, 4) where N is the number of sensors.


```python
classclassclass isaaclab.sensors.isaaclab.sensors.isaaclab.sensors.CameraCfgCameraCfgCameraCfg[source][source][source]
```

Bases: SensorBaseCfgSensorBaseCfg


Configuration for a camera sensor.


Attributes:


offsetoffset The offset pose of the sensor's frame from the sensor's parent frame. spawnspawn Spawn configuration for the asset. depth_clipping_behaviordepth_clipping_behavior Clipping behavior for the camera for values exceed the maximum value. data_typesdata_types List of sensor names/types to enable for the camera. prim_pathprim_path Prim path (or expression) to the sensor. update_periodupdate_period Update period of the sensor buffers (in seconds). history_lengthhistory_length Number of past frames to store in the sensor buffers. debug_visdebug_vis Whether to visualize the sensor. widthwidth Width of the image in pixels. heightheight Height of the image in pixels. update_latest_camera_poseupdate_latest_camera_pose Whether to update the latest camera pose when fetching the camera's data. semantic_filtersemantic_filter A string or a list specifying a semantic filter predicate. colorize_semantic_segmentationcolorize_semantic_segmentation Whether to colorize the semantic segmentation images. colorize_instance_id_segmentationcolorize_instance_id_segmentation Whether to colorize the instance ID segmentation images. colorize_instance_segmentationcolorize_instance_segmentation Whether to colorize the instance ID segmentation images. semantic_segmentation_mappingsemantic_segmentation_mapping Dictionary mapping semantics to specific colours


```python
offsetoffsetoffset::: OffsetCfgOffsetCfg
```

The offset pose of the sensor’s frame from the sensor’s parent frame. Defaults to identity.


> **Note** The parent frame is the frame the sensor attaches to. For example, the parent frame of a camera at path /World/envs/env_0/Robot/Camera is /World/envs/env_0/Robot.


```python
spawnspawnspawn::: PinholeCameraCfgPinholeCameraCfg ||| FisheyeCameraCfgFisheyeCameraCfg ||| NoneNone
```

Spawn configuration for the asset.


If None, then the prim is not spawned by the asset. Instead, it is assumed that the asset is already present in the scene.


```python
depth_clipping_behaviordepth_clipping_behaviordepth_clipping_behavior::: LiteralLiteral[[['max''max''max',,, 'zero''zero''zero',,, 'none''none''none']]]
```

Clipping behavior for the camera for values exceed the maximum value. Defaults to “none”.


- `"max"`: Values are clipped to the maximum value.

- `"zero"`: Values are clipped to zero.

- `"none`: No clipping is applied. Values will be returned as `inf`.


```python
data_typesdata_typesdata_types::: listlist[[[strstr]]]
```

List of sensor names/types to enable for the camera. Defaults to [“rgb”].


Please refer to the CameraCamera class for a list of available data types.


```python
prim_pathprim_pathprim_path::: strstr
```

Prim path (or expression) to the sensor.


> **Note** The expression can contain the environment namespace regex {ENV_REGEX_NS} which will be replaced with the environment namespace. Example: {ENV_REGEX_NS}/Robot/sensor will be replaced with /World/envs/env_.*/Robot/sensor.


```python
update_periodupdate_periodupdate_period::: floatfloat
```

Update period of the sensor buffers (in seconds). Defaults to 0.0 (update every step).


```python
history_lengthhistory_lengthhistory_length::: intint
```

Number of past frames to store in the sensor buffers. Defaults to 0, which means that only the current data is stored (no history).


```python
debug_visdebug_visdebug_vis::: boolbool
```

Whether to visualize the sensor. Defaults to False.


```python
widthwidthwidth::: intint
```

Width of the image in pixels.


```python
heightheightheight::: intint
```

Height of the image in pixels.


```python
update_latest_camera_poseupdate_latest_camera_poseupdate_latest_camera_pose::: boolbool
```

Whether to update the latest camera pose when fetching the camera’s data. Defaults to False.


If True, the latest camera pose is updated in the camera’s data which will slow down performance due to the use of XformPrimView. If False, the pose of the camera during initialization is returned.


```python
semantic_filtersemantic_filtersemantic_filter::: strstr ||| listlist[[[strstr]]]
```

A string or a list specifying a semantic filter predicate. Defaults to "*:*".


If a string, it should be a disjunctive normal form of (semantic type, labels). For examples:


- `"typeA : labelA & !labelB | labelC , typeB: labelA ; typeC: labelE"`: All prims with semantic type “typeA” and label “labelA” but not “labelB” or with label “labelC”. Also, all prims with semantic type “typeB” and label “labelA”, or with semantic type “typeC” and label “labelE”.

- `"typeA : * ; * : labelA"`: All prims with semantic type “typeA” or with label “labelA”


If a list of strings, each string should be a semantic type. The segmentation for prims with semantics of the specified types will be retrieved. For example, if the list is [“class”], only the segmentation for prims with semantics of type “class” will be retrieved.


> **See also** For more information on the semantics filter, see the documentation on Replicator Semantics Schema EditorReplicator Semantics Schema Editor.


```python
colorize_semantic_segmentationcolorize_semantic_segmentationcolorize_semantic_segmentation::: boolbool
```

Whether to colorize the semantic segmentation images. Defaults to True.


If True, semantic segmentation is converted to an image where semantic IDs are mapped to colors and returned as a uint8 4-channel array. If False, the output is returned as a int32 array.


```python
colorize_instance_id_segmentationcolorize_instance_id_segmentationcolorize_instance_id_segmentation::: boolbool
```

Whether to colorize the instance ID segmentation images. Defaults to True.


If True, instance id segmentation is converted to an image where instance IDs are mapped to colors. and returned as a uint8 4-channel array. If False, the output is returned as a int32 array.


```python
colorize_instance_segmentationcolorize_instance_segmentationcolorize_instance_segmentation::: boolbool
```

Whether to colorize the instance ID segmentation images. Defaults to True.


If True, instance segmentation is converted to an image where instance IDs are mapped to colors. and returned as a uint8 4-channel array. If False, the output is returned as a int32 array.


```python
semantic_segmentation_mappingsemantic_segmentation_mappingsemantic_segmentation_mapping::: dictdict
```

Dictionary mapping semantics to specific colours


Eg.


{ "class:cube_1": (255, 36, 66, 255), "class:cube_2": (255, 184, 48, 255), "class:cube_3": (55, 255, 139, 255), "class:table": (255, 237, 218, 255), "class:ground": (100, 100, 100, 255), "class:robot": (61, 178, 255, 255), }


## Tile-Rendered USD Camera


```python
classclassclass isaaclab.sensors.isaaclab.sensors.isaaclab.sensors.TiledCameraTiledCameraTiledCamera[source][source][source]
```

Bases: CameraCamera


The tiled rendering based camera sensor for acquiring the same data as the Camera class.


This class inherits from the CameraCamera class but uses the tiled-rendering API to acquire the visual data. Tiled-rendering concatenates the rendered images from multiple cameras into a single image. This allows for rendering multiple cameras in parallel and is useful for rendering large scenes with multiple cameras efficiently.


The following sensor types are supported:


- `"rgb"`: A 3-channel rendered color image.

- `"rgba"`: A 4-channel rendered color image with alpha channel.

- `"distance_to_camera"`: An image containing the distance to camera optical center.

- `"distance_to_image_plane"`: An image containing distances of 3D points from camera plane along camera’s z-axis.

- `"depth"`: Alias for `"distance_to_image_plane"`.

- `"normals"`: An image containing the local surface normal vectors at each pixel.

- `"motion_vectors"`: An image containing the motion vector data at each pixel.

- `"semantic_segmentation"`: The semantic segmentation data.

- `"instance_segmentation_fast"`: The instance segmentation data.

- `"instance_id_segmentation_fast"`: The instance id segmentation data.


> **Note** Currently the following sensor types are not supported in a “view” format: "instance_segmentation": The instance segmentation data. Please use the fast counterparts instead. "instance_id_segmentation": The instance id segmentation data. Please use the fast counterparts instead. "bounding_box_2d_tight": The tight 2D bounding box data (only contains non-occluded regions). "bounding_box_2d_tight_fast": The tight 2D bounding box data (only contains non-occluded regions). "bounding_box_2d_loose": The loose 2D bounding box data (contains occluded regions). "bounding_box_2d_loose_fast": The loose 2D bounding box data (contains occluded regions). "bounding_box_3d": The 3D view space bounding box data. "bounding_box_3d_fast": The 3D view space bounding box data.


Added in version v1.0.0: This feature is available starting from Isaac Sim 4.2. Before this version, the tiled rendering APIs were not available.


Attributes:


cfgcfg The configuration parameters. UNSUPPORTED_TYPESUNSUPPORTED_TYPES The set of sensor types that are not supported by the camera class. datadata Data from the sensor. devicedevice Memory device for computation. frameframe Frame number when the measurement took place. has_debug_vis_implementationhas_debug_vis_implementation Whether the sensor has a debug visualization implemented. image_shapeimage_shape A tuple containing (height, width) of the camera sensor. is_initializedis_initialized Whether the sensor is initialized. num_instancesnum_instances Number of instances of the sensor. render_product_pathsrender_product_paths The path of the render products for the cameras.


Methods:


__init____init__(cfg) Initializes the tiled camera sensor. resetreset([env_ids]) Resets the sensor internals. set_debug_visset_debug_vis(debug_vis) Sets whether to visualize the sensor data. set_intrinsic_matricesset_intrinsic_matrices(matrices[, ...]) Set parameters of the USD camera from its intrinsic matrix. set_world_posesset_world_poses([positions, orientations, ...]) Set the pose of the camera w.r.t. set_world_poses_from_viewset_world_poses_from_view(eyes, targets[, ...]) Set the poses of the camera from the eye position and look-at target position.


```python
cfgcfgcfg::: TiledCameraCfgTiledCameraCfg
```

The configuration parameters.


```python
__init____init____init__((cfgcfgcfg::: TiledCameraCfgTiledCameraCfgTiledCameraCfg))[source][source][source]
```

Initializes the tiled camera sensor.


**Parameters:**
 — cfg – The configuration parameters.


**Raises:**
 — RuntimeErrorRuntimeError – If no camera prim is found at the given path. ValueErrorValueError – If the provided data types are not supported by the camera.


```python
resetresetreset((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Resets the sensor internals.


**Parameters:**
 — env_ids – The sensor ids to reset. Defaults to None.


```python
UNSUPPORTED_TYPESUNSUPPORTED_TYPESUNSUPPORTED_TYPES::: setset[[[strstr]]] === {'bounding_box_2d_loose',{'bounding_box_2d_loose', 'bounding_box_2d_loose_fast','bounding_box_2d_loose_fast', 'bounding_box_2d_tight','bounding_box_2d_tight', 'bounding_box_2d_tight_fast','bounding_box_2d_tight_fast', 'bounding_box_3d','bounding_box_3d', 'bounding_box_3d_fast','bounding_box_3d_fast', 'instance_id_segmentation','instance_id_segmentation', 'instance_segmentation'}'instance_segmentation'}
```

The set of sensor types that are not supported by the camera class.


```python
propertypropertyproperty datadatadata::: CameraDataCameraData
```

Data from the sensor.


This property is only updated when the user tries to access the data. This is done to avoid unnecessary computation when the sensor data is not used.


For updating the sensor when this property is accessed, you can use the following code snippet in your sensor implementation:


# update sensors if needed self._update_outdated_buffers() # return the data (where `_data` is the data for the sensor) return self._data


```python
propertypropertyproperty devicedevicedevice::: strstr
```

Memory device for computation.


```python
propertypropertyproperty frameframeframe::: torch.tensortorch.tensor
```

Frame number when the measurement took place.


```python
propertypropertyproperty has_debug_vis_implementationhas_debug_vis_implementationhas_debug_vis_implementation::: boolbool
```

Whether the sensor has a debug visualization implemented.


```python
propertypropertyproperty image_shapeimage_shapeimage_shape::: tupletuple[[[intint,,, intint]]]
```

A tuple containing (height, width) of the camera sensor.


```python
propertypropertyproperty is_initializedis_initializedis_initialized::: boolbool
```

Whether the sensor is initialized.


Returns True if the sensor is initialized, False otherwise.


```python
propertypropertyproperty num_instancesnum_instancesnum_instances::: intint
```

Number of instances of the sensor.


This is equal to the number of sensors per environment multiplied by the number of environments.


```python
propertypropertyproperty render_product_pathsrender_product_pathsrender_product_paths::: listlist[[[strstr]]]
```

The path of the render products for the cameras.


This can be used via replicator interfaces to attach to writes or external annotator registry.


```python
set_debug_visset_debug_visset_debug_vis((debug_visdebug_visdebug_vis::: boolboolbool)) → bool→→ boolboolbool
```

Sets whether to visualize the sensor data.


**Parameters:**
 — debug_vis – Whether to visualize the sensor data.


**Returns:**
 — Whether the debug visualization was successfully set. False if the sensor does not support debug visualization.


```python
set_intrinsic_matricesset_intrinsic_matricesset_intrinsic_matrices((matricesmatricesmatrices::: torch.Tensortorch.Tensortorch.Tensor, focal_lengthfocal_lengthfocal_length::: float | Nonefloatfloat ||| NoneNone === NoneNoneNone, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))
```

Set parameters of the USD camera from its intrinsic matrix.


The intrinsic matrix is used to set the following parameters to the USD camera:


- `focal_length`: The focal length of the camera.

- `horizontal_aperture`: The horizontal aperture of the camera.

- `vertical_aperture`: The vertical aperture of the camera.

- `horizontal_aperture_offset`: The horizontal offset of the camera.

- `vertical_aperture_offset`: The vertical offset of the camera.


> **Warning** Due to limitations of Omniverse camera, we need to assume that the camera is a spherical lens, i.e. has square pixels, and the optical center is centered at the camera eye. If this assumption is not true in the input intrinsic matrix, then the camera will not set up correctly.


**Parameters:**
 — matrices – The intrinsic matrices for the camera. Shape is (N, 3, 3). focal_length – Perspective focal length (in cm) used to calculate pixel size. Defaults to None. If None, focal_length will be calculated 1 / width. env_ids – A sensor ids to manipulate. Defaults to None, which means all sensor indices.


```python
set_world_posesset_world_posesset_world_poses((positionspositionspositions::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone, orientationsorientationsorientations::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone, conventionconventionconvention::: Literal['opengl', 'ros', 'world']LiteralLiteral[[['opengl''opengl''opengl',,, 'ros''ros''ros',,, 'world''world''world']]] === 'ros''ros''ros'))
```

Set the pose of the camera w.r.t. the world frame using specified convention.


Since different fields use different conventions for camera orientations, the method allows users to set the camera poses in the specified convention. Possible conventions are:


- `"opengl"` - forward axis: -Z - up axis +Y - Offset is applied in the OpenGL (Usd.Camera) convention

- `"ros"` - forward axis: +Z - up axis -Y - Offset is applied in the ROS convention

- `"world"` - forward axis: +X - up axis +Z - Offset is applied in the World Frame convention


See isaaclab.sensors.camera.utils.convert_camera_frame_orientation_convention() for more details on the conventions.


**Parameters:**
 — positions – The cartesian coordinates (in meters). Shape is (N, 3). Defaults to None, in which case the camera position in not changed. orientations – The quaternion orientation in (w, x, y, z). Shape is (N, 4). Defaults to None, in which case the camera orientation in not changed. env_ids – A sensor ids to manipulate. Defaults to None, which means all sensor indices. convention – The convention in which the poses are fed. Defaults to “ros”.


**Raises:**
 — RuntimeErrorRuntimeError – If the camera prim is not set. Need to call initialize() method first.


```python
set_world_poses_from_viewset_world_poses_from_viewset_world_poses_from_view((eyeseyeseyes::: torch.Tensortorch.Tensortorch.Tensor, targetstargetstargets::: torch.Tensortorch.Tensortorch.Tensor, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))
```

Set the poses of the camera from the eye position and look-at target position.


**Parameters:**
 — eyes – The positions of the camera’s eye. Shape is (N, 3). targets – The target locations to look at. Shape is (N, 3). env_ids – A sensor ids to manipulate. Defaults to None, which means all sensor indices.


**Raises:**
 — RuntimeErrorRuntimeError – If the camera prim is not set. Need to call initialize() method first. NotImplementedErrorNotImplementedError – If the stage up-axis is not “Y” or “Z”.


```python
classclassclass isaaclab.sensors.isaaclab.sensors.isaaclab.sensors.TiledCameraCfgTiledCameraCfgTiledCameraCfg[source][source][source]
```

Bases: CameraCfgCameraCfg


Configuration for a tiled rendering-based camera sensor.


Classes:


OffsetCfgOffsetCfg The offset pose of the sensor's frame from the sensor's parent frame.


Attributes:


prim_pathprim_path Prim path (or expression) to the sensor. update_periodupdate_period Update period of the sensor buffers (in seconds). history_lengthhistory_length Number of past frames to store in the sensor buffers. debug_visdebug_vis Whether to visualize the sensor. offsetoffset The offset pose of the sensor's frame from the sensor's parent frame. spawnspawn Spawn configuration for the asset. depth_clipping_behaviordepth_clipping_behavior Clipping behavior for the camera for values exceed the maximum value. data_typesdata_types List of sensor names/types to enable for the camera. widthwidth Width of the image in pixels. heightheight Height of the image in pixels. update_latest_camera_poseupdate_latest_camera_pose Whether to update the latest camera pose when fetching the camera's data. semantic_filtersemantic_filter A string or a list specifying a semantic filter predicate. colorize_semantic_segmentationcolorize_semantic_segmentation Whether to colorize the semantic segmentation images. colorize_instance_id_segmentationcolorize_instance_id_segmentation Whether to colorize the instance ID segmentation images. colorize_instance_segmentationcolorize_instance_segmentation Whether to colorize the instance ID segmentation images. semantic_segmentation_mappingsemantic_segmentation_mapping Dictionary mapping semantics to specific colours


```python
classclassclass OffsetCfgOffsetCfgOffsetCfg
```

Bases: objectobject


The offset pose of the sensor’s frame from the sensor’s parent frame.


Attributes:


pospos Translation w.r.t. rotrot Quaternion rotation (w, x, y, z) w.r.t. conventionconvention The convention in which the frame offset is applied.


```python
pospospos::: tupletuple[[[floatfloat,,, floatfloat,,, floatfloat]]]
```

Translation w.r.t. the parent frame. Defaults to (0.0, 0.0, 0.0).


```python
rotrotrot::: tupletuple[[[floatfloat,,, floatfloat,,, floatfloat,,, floatfloat]]]
```

Quaternion rotation (w, x, y, z) w.r.t. the parent frame. Defaults to (1.0, 0.0, 0.0, 0.0).


```python
conventionconventionconvention::: LiteralLiteral[[['opengl''opengl''opengl',,, 'ros''ros''ros',,, 'world''world''world']]]
```

The convention in which the frame offset is applied. Defaults to “ros”.


- `"opengl"` - forward axis: `-Z` - up axis: `+Y` - Offset is applied in the OpenGL (Usd.Camera) convention.

- `"ros"` - forward axis: `+Z` - up axis: `-Y` - Offset is applied in the ROS convention.

- `"world"` - forward axis: `+X` - up axis: `+Z` - Offset is applied in the World Frame convention.


```python
prim_pathprim_pathprim_path::: strstr
```

Prim path (or expression) to the sensor.


> **Note** The expression can contain the environment namespace regex {ENV_REGEX_NS} which will be replaced with the environment namespace. Example: {ENV_REGEX_NS}/Robot/sensor will be replaced with /World/envs/env_.*/Robot/sensor.


```python
update_periodupdate_periodupdate_period::: floatfloat
```

Update period of the sensor buffers (in seconds). Defaults to 0.0 (update every step).


```python
history_lengthhistory_lengthhistory_length::: intint
```

Number of past frames to store in the sensor buffers. Defaults to 0, which means that only the current data is stored (no history).


```python
debug_visdebug_visdebug_vis::: boolbool
```

Whether to visualize the sensor. Defaults to False.


```python
offsetoffsetoffset::: OffsetCfgOffsetCfg
```

The offset pose of the sensor’s frame from the sensor’s parent frame. Defaults to identity.


> **Note** The parent frame is the frame the sensor attaches to. For example, the parent frame of a camera at path /World/envs/env_0/Robot/Camera is /World/envs/env_0/Robot.


```python
spawnspawnspawn::: PinholeCameraCfgPinholeCameraCfg ||| FisheyeCameraCfgFisheyeCameraCfg ||| NoneNone
```

Spawn configuration for the asset.


If None, then the prim is not spawned by the asset. Instead, it is assumed that the asset is already present in the scene.


```python
depth_clipping_behaviordepth_clipping_behaviordepth_clipping_behavior::: LiteralLiteral[[['max''max''max',,, 'zero''zero''zero',,, 'none''none''none']]]
```

Clipping behavior for the camera for values exceed the maximum value. Defaults to “none”.


- `"max"`: Values are clipped to the maximum value.

- `"zero"`: Values are clipped to zero.

- `"none`: No clipping is applied. Values will be returned as `inf`.


```python
data_typesdata_typesdata_types::: listlist[[[strstr]]]
```

List of sensor names/types to enable for the camera. Defaults to [“rgb”].


Please refer to the CameraCamera class for a list of available data types.


```python
widthwidthwidth::: intint
```

Width of the image in pixels.


```python
heightheightheight::: intint
```

Height of the image in pixels.


```python
update_latest_camera_poseupdate_latest_camera_poseupdate_latest_camera_pose::: boolbool
```

Whether to update the latest camera pose when fetching the camera’s data. Defaults to False.


If True, the latest camera pose is updated in the camera’s data which will slow down performance due to the use of XformPrimView. If False, the pose of the camera during initialization is returned.


```python
semantic_filtersemantic_filtersemantic_filter::: strstr ||| listlist[[[strstr]]]
```

A string or a list specifying a semantic filter predicate. Defaults to "*:*".


If a string, it should be a disjunctive normal form of (semantic type, labels). For examples:


- `"typeA : labelA & !labelB | labelC , typeB: labelA ; typeC: labelE"`: All prims with semantic type “typeA” and label “labelA” but not “labelB” or with label “labelC”. Also, all prims with semantic type “typeB” and label “labelA”, or with semantic type “typeC” and label “labelE”.

- `"typeA : * ; * : labelA"`: All prims with semantic type “typeA” or with label “labelA”


If a list of strings, each string should be a semantic type. The segmentation for prims with semantics of the specified types will be retrieved. For example, if the list is [“class”], only the segmentation for prims with semantics of type “class” will be retrieved.


> **See also** For more information on the semantics filter, see the documentation on Replicator Semantics Schema EditorReplicator Semantics Schema Editor.


```python
colorize_semantic_segmentationcolorize_semantic_segmentationcolorize_semantic_segmentation::: boolbool
```

Whether to colorize the semantic segmentation images. Defaults to True.


If True, semantic segmentation is converted to an image where semantic IDs are mapped to colors and returned as a uint8 4-channel array. If False, the output is returned as a int32 array.


```python
colorize_instance_id_segmentationcolorize_instance_id_segmentationcolorize_instance_id_segmentation::: boolbool
```

Whether to colorize the instance ID segmentation images. Defaults to True.


If True, instance id segmentation is converted to an image where instance IDs are mapped to colors. and returned as a uint8 4-channel array. If False, the output is returned as a int32 array.


```python
colorize_instance_segmentationcolorize_instance_segmentationcolorize_instance_segmentation::: boolbool
```

Whether to colorize the instance ID segmentation images. Defaults to True.


If True, instance segmentation is converted to an image where instance IDs are mapped to colors. and returned as a uint8 4-channel array. If False, the output is returned as a int32 array.


```python
semantic_segmentation_mappingsemantic_segmentation_mappingsemantic_segmentation_mapping::: dictdict
```

Dictionary mapping semantics to specific colours


Eg.


{ "class:cube_1": (255, 36, 66, 255), "class:cube_2": (255, 184, 48, 255), "class:cube_3": (55, 255, 139, 255), "class:table": (255, 237, 218, 255), "class:ground": (100, 100, 100, 255), "class:robot": (61, 178, 255, 255), }


## Contact Sensor


```python
classclassclass isaaclab.sensors.isaaclab.sensors.isaaclab.sensors.ContactSensorContactSensorContactSensor[source][source][source]
```

Bases: SensorBaseSensorBase


A contact reporting sensor.


The contact sensor reports the normal contact forces on a rigid body in the world frame. It relies on the PhysX ContactReporterPhysX ContactReporter API to be activated on the rigid bodies.


To enable the contact reporter on a rigid body, please make sure to enable the isaaclab.sim.spawner.RigidObjectSpawnerCfg.activate_contact_sensors on your asset spawner configuration. This will enable the contact reporter on all the rigid bodies in the asset.


The sensor can be configured to report the contact forces on a set of bodies with a given filter pattern using the ContactSensorCfg.filter_prim_paths_exprContactSensorCfg.filter_prim_paths_expr. This is useful when you want to report the contact forces between the sensor bodies and a specific set of bodies in the scene. The data can be accessed using the ContactSensorData.force_matrix_wContactSensorData.force_matrix_w. Please check the documentation on RigidContactRigidContact for more details.


The reporting of the filtered contact forces is only possible as one-to-many. This means that only one sensor body in an environment can be filtered against multiple bodies in that environment. If you need to filter multiple sensor bodies against multiple bodies, you need to create separate sensors for each sensor body.


As an example, suppose you want to report the contact forces for all the feet of a robot against an object exclusively. In that case, setting the ContactSensorCfg.prim_pathContactSensorCfg.prim_path and ContactSensorCfg.filter_prim_paths_exprContactSensorCfg.filter_prim_paths_expr with {ENV_REGEX_NS}/Robot/.*_FOOT and {ENV_REGEX_NS}/Object respectively will not work. Instead, you need to create a separate sensor for each foot and filter it against the object.


Attributes:


cfgcfg The configuration parameters. num_instancesnum_instances Number of instances of the sensor. datadata Data from the sensor. num_bodiesnum_bodies Number of bodies with contact sensors attached. body_namesbody_names Ordered names of bodies with contact sensors attached. body_physx_viewbody_physx_view View for the rigid bodies captured (PhysX). contact_physx_viewcontact_physx_view Contact reporter view for the bodies (PhysX). devicedevice Memory device for computation. has_debug_vis_implementationhas_debug_vis_implementation Whether the sensor has a debug visualization implemented. is_initializedis_initialized Whether the sensor is initialized.


Methods:


__init____init__(cfg) Initializes the contact sensor object. resetreset([env_ids]) Resets the sensor internals. find_bodiesfind_bodies(name_keys[, preserve_order]) Find bodies in the articulation based on the name keys. compute_first_contactcompute_first_contact(dt[, abs_tol]) Checks if bodies that have established contact within the last dt seconds. compute_first_aircompute_first_air(dt[, abs_tol]) Checks if bodies that have broken contact within the last dt seconds. set_debug_visset_debug_vis(debug_vis) Sets whether to visualize the sensor data.


```python
cfgcfgcfg::: ContactSensorCfgContactSensorCfg
```

The configuration parameters.


```python
__init____init____init__((cfgcfgcfg::: ContactSensorCfgContactSensorCfgContactSensorCfg))[source][source][source]
```

Initializes the contact sensor object.


**Parameters:**
 — cfg – The configuration parameters.


```python
propertypropertyproperty num_instancesnum_instancesnum_instances::: intint
```

Number of instances of the sensor.


This is equal to the number of sensors per environment multiplied by the number of environments.


```python
propertypropertyproperty datadatadata::: ContactSensorDataContactSensorData
```

Data from the sensor.


This property is only updated when the user tries to access the data. This is done to avoid unnecessary computation when the sensor data is not used.


For updating the sensor when this property is accessed, you can use the following code snippet in your sensor implementation:


# update sensors if needed self._update_outdated_buffers() # return the data (where `_data` is the data for the sensor) return self._data


```python
propertypropertyproperty num_bodiesnum_bodiesnum_bodies::: intint
```

Number of bodies with contact sensors attached.


```python
propertypropertyproperty body_namesbody_namesbody_names::: listlist[[[strstr]]]
```

Ordered names of bodies with contact sensors attached.


```python
propertypropertyproperty body_physx_viewbody_physx_viewbody_physx_view::: omni.physics.tensors.impl.api.RigidBodyViewomni.physics.tensors.impl.api.RigidBodyView
```

View for the rigid bodies captured (PhysX).


> **Note** Use this view with caution. It requires handling of tensors in a specific way.


```python
propertypropertyproperty contact_physx_viewcontact_physx_viewcontact_physx_view::: omni.physics.tensors.impl.api.RigidContactViewomni.physics.tensors.impl.api.RigidContactView
```

Contact reporter view for the bodies (PhysX).


> **Note** Use this view with caution. It requires handling of tensors in a specific way.


```python
resetresetreset((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Resets the sensor internals.


**Parameters:**
 — env_ids – The sensor ids to reset. Defaults to None.


```python
find_bodiesfind_bodiesfind_bodies((name_keysname_keysname_keys::: str | Sequence[str]strstr ||| SequenceSequence[[[strstr]]], preserve_orderpreserve_orderpreserve_order::: boolboolbool === FalseFalseFalse)) → tuple[list[int], list[str]]→→ tuple[list[int], list[str]]tupletuple[[[listlist[[[intint]]],,, listlist[[[strstr]]]]]][source][source][source]
```

Find bodies in the articulation based on the name keys.


**Parameters:**
 — name_keys – A regular expression or a list of regular expressions to match the body names. preserve_order – Whether to preserve the order of the name keys in the output. Defaults to False.


**Returns:**
 — A tuple of lists containing the body indices and names.


```python
compute_first_contactcompute_first_contactcompute_first_contact((dtdtdt::: floatfloatfloat, abs_tolabs_tolabs_tol::: floatfloatfloat === 1e-081e-081e-08)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Checks if bodies that have established contact within the last dt seconds.


This function checks if the bodies have established contact within the last dt seconds by comparing the current contact time with the given time period. If the contact time is less than the given time period, then the bodies are considered to be in contact.


> **Note** The function assumes that dt is a factor of the sensor update time-step. In other words \(dt / dt_sensor = n\), where \(n\) is a natural number. This is always true if the sensor is updated by the physics or the environment stepping time-step and the sensor is read by the environment stepping time-step.


**Parameters:**
 — dt – The time period since the contact was established. abs_tol – The absolute tolerance for the comparison.


**Returns:**
 — A boolean tensor indicating the bodies that have established contact within the last dt seconds. Shape is (N, B), where N is the number of sensors and B is the number of bodies in each sensor.


**Raises:**
 — RuntimeErrorRuntimeError – If the sensor is not configured to track contact time.


```python
compute_first_aircompute_first_aircompute_first_air((dtdtdt::: floatfloatfloat, abs_tolabs_tolabs_tol::: floatfloatfloat === 1e-081e-081e-08)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Checks if bodies that have broken contact within the last dt seconds.


This function checks if the bodies have broken contact within the last dt seconds by comparing the current air time with the given time period. If the air time is less than the given time period, then the bodies are considered to not be in contact.


> **Note** It assumes that dt is a factor of the sensor update time-step. In other words, \(dt / dt_sensor = n\), where \(n\) is a natural number. This is always true if the sensor is updated by the physics or the environment stepping time-step and the sensor is read by the environment stepping time-step.


**Parameters:**
 — dt – The time period since the contract is broken. abs_tol – The absolute tolerance for the comparison.


**Returns:**
 — A boolean tensor indicating the bodies that have broken contact within the last dt seconds. Shape is (N, B), where N is the number of sensors and B is the number of bodies in each sensor.


**Raises:**
 — RuntimeErrorRuntimeError – If the sensor is not configured to track contact time.


```python
propertypropertyproperty devicedevicedevice::: strstr
```

Memory device for computation.


```python
propertypropertyproperty has_debug_vis_implementationhas_debug_vis_implementationhas_debug_vis_implementation::: boolbool
```

Whether the sensor has a debug visualization implemented.


```python
propertypropertyproperty is_initializedis_initializedis_initialized::: boolbool
```

Whether the sensor is initialized.


Returns True if the sensor is initialized, False otherwise.


```python
set_debug_visset_debug_visset_debug_vis((debug_visdebug_visdebug_vis::: boolboolbool)) → bool→→ boolboolbool
```

Sets whether to visualize the sensor data.


**Parameters:**
 — debug_vis – Whether to visualize the sensor data.


**Returns:**
 — Whether the debug visualization was successfully set. False if the sensor does not support debug visualization.


```python
classclassclass isaaclab.sensors.isaaclab.sensors.isaaclab.sensors.ContactSensorDataContactSensorDataContactSensorData[source][source][source]
```

Data container for the contact reporting sensor.


Attributes:


pos_wpos_w Position of the sensor origin in world frame. contact_pos_wcontact_pos_w Average of the positions of contact points between sensor body and filter prim in world frame. friction_forces_wfriction_forces_w Sum of the friction forces between sensor body and filter prim in world frame. quat_wquat_w Orientation of the sensor origin in quaternion (w, x, y, z) in world frame. net_forces_wnet_forces_w The net normal contact forces in world frame. net_forces_w_historynet_forces_w_history The net normal contact forces in world frame. force_matrix_wforce_matrix_w The normal contact forces filtered between the sensor bodies and filtered bodies in world frame. force_matrix_w_historyforce_matrix_w_history The normal contact forces filtered between the sensor bodies and filtered bodies in world frame. last_air_timelast_air_time Time spent (in s) in the air before the last contact. current_air_timecurrent_air_time Time spent (in s) in the air since the last detach. last_contact_timelast_contact_time Time spent (in s) in contact before the last detach. current_contact_timecurrent_contact_time Time spent (in s) in contact since the last contact.


```python
pos_wpos_wpos_w::: torch.Tensortorch.Tensor ||| NoneNone === NoneNone
```

Position of the sensor origin in world frame.


Shape is (N, 3), where N is the number of sensors.


> **Note** If the ContactSensorCfg.track_poseContactSensorCfg.track_pose is False, then this quantity is None.


```python
contact_pos_wcontact_pos_wcontact_pos_w::: torch.Tensortorch.Tensor ||| NoneNone === NoneNone
```

Average of the positions of contact points between sensor body and filter prim in world frame.


Shape is (N, B, M, 3), where N is the number of sensors, B is number of bodies in each sensor and M is the number of filtered bodies.


Collision pairs not in contact will result in NaN.


> **Note** If the ContactSensorCfg.track_contact_pointsContactSensorCfg.track_contact_points is False, then this quantity is None. If the ContactSensorCfg.track_contact_pointsContactSensorCfg.track_contact_points is True, a ValueError will be raised if: If the ContactSensorCfg.filter_prim_paths_exprContactSensorCfg.filter_prim_paths_expr is empty. If the ContactSensorCfg.max_contact_data_per_prim is not specified or less than 1. will not be calculated.


```python
friction_forces_wfriction_forces_wfriction_forces_w::: torch.Tensortorch.Tensor ||| NoneNone === NoneNone
```

Sum of the friction forces between sensor body and filter prim in world frame.


Shape is (N, B, M, 3), where N is the number of sensors, B is number of bodies in each sensor and M is the number of filtered bodies.


Collision pairs not in contact will result in NaN.


> **Note** If the ContactSensorCfg.track_friction_forcesContactSensorCfg.track_friction_forces is False, then this quantity is None. If the ContactSensorCfg.track_friction_forcesContactSensorCfg.track_friction_forces is True, a ValueError will be raised if: The ContactSensorCfg.filter_prim_paths_exprContactSensorCfg.filter_prim_paths_expr is empty. The ContactSensorCfg.max_contact_data_per_prim is not specified or less than 1.


```python
quat_wquat_wquat_w::: torch.Tensortorch.Tensor ||| NoneNone === NoneNone
```

Orientation of the sensor origin in quaternion (w, x, y, z) in world frame.


Shape is (N, 4), where N is the number of sensors.


> **Note** If the ContactSensorCfg.track_poseContactSensorCfg.track_pose is False, then this quantity is None.


```python
net_forces_wnet_forces_wnet_forces_w::: torch.Tensortorch.Tensor ||| NoneNone === NoneNone
```

The net normal contact forces in world frame.


Shape is (N, B, 3), where N is the number of sensors and B is the number of bodies in each sensor.


> **Note** This quantity is the sum of the normal contact forces acting on the sensor bodies. It must not be confused with the total contact forces acting on the sensor bodies (which also includes the tangential forces).


```python
net_forces_w_historynet_forces_w_historynet_forces_w_history::: torch.Tensortorch.Tensor ||| NoneNone === NoneNone
```

The net normal contact forces in world frame.


Shape is (N, T, B, 3), where N is the number of sensors, T is the configured history length and B is the number of bodies in each sensor.


In the history dimension, the first index is the most recent and the last index is the oldest.


> **Note** This quantity is the sum of the normal contact forces acting on the sensor bodies. It must not be confused with the total contact forces acting on the sensor bodies (which also includes the tangential forces).


```python
force_matrix_wforce_matrix_wforce_matrix_w::: torch.Tensortorch.Tensor ||| NoneNone === NoneNone
```

The normal contact forces filtered between the sensor bodies and filtered bodies in world frame.


Shape is (N, B, M, 3), where N is the number of sensors, B is number of bodies in each sensor and M is the number of filtered bodies.


> **Note** If the ContactSensorCfg.filter_prim_paths_exprContactSensorCfg.filter_prim_paths_expr is empty, then this quantity is None.


```python
force_matrix_w_historyforce_matrix_w_historyforce_matrix_w_history::: torch.Tensortorch.Tensor ||| NoneNone === NoneNone
```

The normal contact forces filtered between the sensor bodies and filtered bodies in world frame.


Shape is (N, T, B, M, 3), where N is the number of sensors, T is the configured history length, B is number of bodies in each sensor and M is the number of filtered bodies.


In the history dimension, the first index is the most recent and the last index is the oldest.


> **Note** If the ContactSensorCfg.filter_prim_paths_exprContactSensorCfg.filter_prim_paths_expr is empty, then this quantity is None.


```python
last_air_timelast_air_timelast_air_time::: torch.Tensortorch.Tensor ||| NoneNone === NoneNone
```

Time spent (in s) in the air before the last contact.


Shape is (N, B), where N is the number of sensors and B is the number of bodies in each sensor.


> **Note** If the ContactSensorCfg.track_air_timeContactSensorCfg.track_air_time is False, then this quantity is None.


```python
current_air_timecurrent_air_timecurrent_air_time::: torch.Tensortorch.Tensor ||| NoneNone === NoneNone
```

Time spent (in s) in the air since the last detach.


Shape is (N, B), where N is the number of sensors and B is the number of bodies in each sensor.


> **Note** If the ContactSensorCfg.track_air_timeContactSensorCfg.track_air_time is False, then this quantity is None.


```python
last_contact_timelast_contact_timelast_contact_time::: torch.Tensortorch.Tensor ||| NoneNone === NoneNone
```

Time spent (in s) in contact before the last detach.


Shape is (N, B), where N is the number of sensors and B is the number of bodies in each sensor.


> **Note** If the ContactSensorCfg.track_air_timeContactSensorCfg.track_air_time is False, then this quantity is None.


```python
current_contact_timecurrent_contact_timecurrent_contact_time::: torch.Tensortorch.Tensor ||| NoneNone === NoneNone
```

Time spent (in s) in contact since the last contact.


Shape is (N, B), where N is the number of sensors and B is the number of bodies in each sensor.


> **Note** If the ContactSensorCfg.track_air_timeContactSensorCfg.track_air_time is False, then this quantity is None.


```python
classclassclass isaaclab.sensors.isaaclab.sensors.isaaclab.sensors.ContactSensorCfgContactSensorCfgContactSensorCfg[source][source][source]
```

Bases: SensorBaseCfgSensorBaseCfg


Configuration for the contact sensor.


Attributes:


track_posetrack_pose Whether to track the pose of the sensor's origin. track_contact_pointstrack_contact_points Whether to track the contact point locations. track_friction_forcestrack_friction_forces Whether to track the friction forces at the contact points. max_contact_data_count_per_primmax_contact_data_count_per_prim The maximum number of contacts across all batches of the sensor to keep track of. prim_pathprim_path Prim path (or expression) to the sensor. update_periodupdate_period Update period of the sensor buffers (in seconds). history_lengthhistory_length Number of past frames to store in the sensor buffers. debug_visdebug_vis Whether to visualize the sensor. track_air_timetrack_air_time Whether to track the air/contact time of the bodies (time between contacts). force_thresholdforce_threshold The threshold on the norm of the contact force that determines whether two bodies are in collision or not. filter_prim_paths_exprfilter_prim_paths_expr The list of primitive paths (or expressions) to filter contacts with. visualizer_cfgvisualizer_cfg The configuration object for the visualization markers.


```python
track_posetrack_posetrack_pose::: boolbool
```

Whether to track the pose of the sensor’s origin. Defaults to False.


```python
track_contact_pointstrack_contact_pointstrack_contact_points::: boolbool
```

Whether to track the contact point locations. Defaults to False.


```python
track_friction_forcestrack_friction_forcestrack_friction_forces::: boolbool
```

Whether to track the friction forces at the contact points. Defaults to False.


```python
max_contact_data_count_per_primmax_contact_data_count_per_primmax_contact_data_count_per_prim::: intint
```

The maximum number of contacts across all batches of the sensor to keep track of. Default is 4.


This parameter sets the total maximum counts of the simulation across all bodies and environments. The total number of contacts allowed is max_contact_data_count_per_prim*num_envs*num_sensor_bodies.


> **Note** If the environment is very contact rich it is suggested to increase this parameter to avoid out of bounds memory errors and loss of contact data leading to inaccurate measurements.


```python
prim_pathprim_pathprim_path::: strstr
```

Prim path (or expression) to the sensor.


> **Note** The expression can contain the environment namespace regex {ENV_REGEX_NS} which will be replaced with the environment namespace. Example: {ENV_REGEX_NS}/Robot/sensor will be replaced with /World/envs/env_.*/Robot/sensor.


```python
update_periodupdate_periodupdate_period::: floatfloat
```

Update period of the sensor buffers (in seconds). Defaults to 0.0 (update every step).


```python
history_lengthhistory_lengthhistory_length::: intint
```

Number of past frames to store in the sensor buffers. Defaults to 0, which means that only the current data is stored (no history).


```python
debug_visdebug_visdebug_vis::: boolbool
```

Whether to visualize the sensor. Defaults to False.


```python
track_air_timetrack_air_timetrack_air_time::: boolbool
```

Whether to track the air/contact time of the bodies (time between contacts). Defaults to False.


```python
force_thresholdforce_thresholdforce_threshold::: floatfloat
```

The threshold on the norm of the contact force that determines whether two bodies are in collision or not.


This value is only used for tracking the mode duration (the time in contact or in air), if track_air_timetrack_air_time is True.


```python
filter_prim_paths_exprfilter_prim_paths_exprfilter_prim_paths_expr::: listlist[[[strstr]]]
```

The list of primitive paths (or expressions) to filter contacts with. Defaults to an empty list, in which case no filtering is applied.


The contact sensor allows reporting contacts between the primitive specified with prim_pathprim_path and other primitives in the scene. For instance, in a scene containing a robot, a ground plane and an object, you can obtain individual contact reports of the base of the robot with the ground plane and the object.


> **Note** The expression in the list can contain the environment namespace regex {ENV_REGEX_NS} which will be replaced with the environment namespace. Example: {ENV_REGEX_NS}/Object will be replaced with /World/envs/env_.*/Object.


> **Attention** The reporting of filtered contacts only works when the sensor primitive prim_pathprim_path corresponds to a single primitive in that environment. If the sensor primitive corresponds to multiple primitives, the filtering will not work as expected. Please check ContactSensor for more details. If track_contact_points is true, then filter_prim_paths_expr cannot be an empty list!


```python
visualizer_cfgvisualizer_cfgvisualizer_cfg::: VisualizationMarkersCfgVisualizationMarkersCfg
```

The configuration object for the visualization markers. Defaults to CONTACT_SENSOR_MARKER_CFG.


> **Note** This attribute is only used when debug visualization is enabled.


## Frame Transformer


```python
classclassclass isaaclab.sensors.isaaclab.sensors.isaaclab.sensors.FrameTransformerFrameTransformerFrameTransformer[source][source][source]
```

Bases: SensorBaseSensorBase


A sensor for reporting frame transforms.


This class provides an interface for reporting the transform of one or more frames (target frames) with respect to another frame (source frame). The source frame is specified by the user as a prim path (FrameTransformerCfg.prim_pathFrameTransformerCfg.prim_path) and the target frames are specified by the user as a list of prim paths (FrameTransformerCfg.target_framesFrameTransformerCfg.target_frames).


The source frame and target frames are assumed to be rigid bodies. The transform of the target frames with respect to the source frame is computed by first extracting the transform of the source frame and target frames from the physics engine and then computing the relative transform between the two.


Additionally, the user can specify an offset for the source frame and each target frame. This is useful for specifying the transform of the desired frame with respect to the body’s center of mass, for instance.


A common example of using this sensor is to track the position and orientation of the end effector of a robotic manipulator. In this case, the source frame would be the body corresponding to the base frame of the manipulator, and the target frame would be the body corresponding to the end effector. Since the end-effector is typically a fictitious body, the user may need to specify an offset from the end-effector to the body of the manipulator.


Attributes:


cfgcfg The configuration parameters. datadata Data from the sensor. num_bodiesnum_bodies Returns the number of target bodies being tracked. body_namesbody_names Returns the names of the target bodies being tracked. devicedevice Memory device for computation. has_debug_vis_implementationhas_debug_vis_implementation Whether the sensor has a debug visualization implemented. is_initializedis_initialized Whether the sensor is initialized. num_instancesnum_instances Number of instances of the sensor.


Methods:


__init____init__(cfg) Initializes the frame transformer object. resetreset([env_ids]) Resets the sensor internals. find_bodiesfind_bodies(name_keys[, preserve_order]) Find bodies in the articulation based on the name keys. set_debug_visset_debug_vis(debug_vis) Sets whether to visualize the sensor data.


```python
cfgcfgcfg::: FrameTransformerCfgFrameTransformerCfg
```

The configuration parameters.


```python
__init____init____init__((cfgcfgcfg::: FrameTransformerCfgFrameTransformerCfgFrameTransformerCfg))[source][source][source]
```

Initializes the frame transformer object.


**Parameters:**
 — cfg – The configuration parameters.


```python
propertypropertyproperty datadatadata::: FrameTransformerDataFrameTransformerData
```

Data from the sensor.


This property is only updated when the user tries to access the data. This is done to avoid unnecessary computation when the sensor data is not used.


For updating the sensor when this property is accessed, you can use the following code snippet in your sensor implementation:


# update sensors if needed self._update_outdated_buffers() # return the data (where `_data` is the data for the sensor) return self._data


```python
propertypropertyproperty num_bodiesnum_bodiesnum_bodies::: intint
```

Returns the number of target bodies being tracked.


> **Note** This is an alias used for consistency with other sensors. Otherwise, we recommend using len(data.target_frame_names) to access the number of target frames.


```python
propertypropertyproperty body_namesbody_namesbody_names::: listlist[[[strstr]]]
```

Returns the names of the target bodies being tracked.


> **Note** This is an alias used for consistency with other sensors. Otherwise, we recommend using data.target_frame_names to access the target frame names.


```python
resetresetreset((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Resets the sensor internals.


**Parameters:**
 — env_ids – The sensor ids to reset. Defaults to None.


```python
find_bodiesfind_bodiesfind_bodies((name_keysname_keysname_keys::: str | Sequence[str]strstr ||| SequenceSequence[[[strstr]]], preserve_orderpreserve_orderpreserve_order::: boolboolbool === FalseFalseFalse)) → tuple[list[int], list[str]]→→ tuple[list[int], list[str]]tupletuple[[[listlist[[[intint]]],,, listlist[[[strstr]]]]]][source][source][source]
```

Find bodies in the articulation based on the name keys.


**Parameters:**
 — name_keys – A regular expression or a list of regular expressions to match the body names. preserve_order – Whether to preserve the order of the name keys in the output. Defaults to False.


**Returns:**
 — A tuple of lists containing the body indices and names.


```python
propertypropertyproperty devicedevicedevice::: strstr
```

Memory device for computation.


```python
propertypropertyproperty has_debug_vis_implementationhas_debug_vis_implementationhas_debug_vis_implementation::: boolbool
```

Whether the sensor has a debug visualization implemented.


```python
propertypropertyproperty is_initializedis_initializedis_initialized::: boolbool
```

Whether the sensor is initialized.


Returns True if the sensor is initialized, False otherwise.


```python
propertypropertyproperty num_instancesnum_instancesnum_instances::: intint
```

Number of instances of the sensor.


This is equal to the number of sensors per environment multiplied by the number of environments.


```python
set_debug_visset_debug_visset_debug_vis((debug_visdebug_visdebug_vis::: boolboolbool)) → bool→→ boolboolbool
```

Sets whether to visualize the sensor data.


**Parameters:**
 — debug_vis – Whether to visualize the sensor data.


**Returns:**
 — Whether the debug visualization was successfully set. False if the sensor does not support debug visualization.


```python
classclassclass isaaclab.sensors.isaaclab.sensors.isaaclab.sensors.FrameTransformerDataFrameTransformerDataFrameTransformerData[source][source][source]
```

Data container for the frame transformer sensor.


Attributes:


target_frame_namestarget_frame_names Target frame names (this denotes the order in which that frame data is ordered). target_pos_sourcetarget_pos_source Position of the target frame(s) relative to source frame. target_quat_sourcetarget_quat_source Orientation of the target frame(s) relative to source frame quaternion (w, x, y, z). target_pos_wtarget_pos_w Position of the target frame(s) after offset (in world frame). target_quat_wtarget_quat_w Orientation of the target frame(s) after offset (in world frame) quaternion (w, x, y, z). source_pos_wsource_pos_w Position of the source frame after offset (in world frame). source_quat_wsource_quat_w Orientation of the source frame after offset (in world frame) quaternion (w, x, y, z).


```python
target_frame_namestarget_frame_namestarget_frame_names::: listlist[[[strstr]]] === NoneNone
```

Target frame names (this denotes the order in which that frame data is ordered).


The frame names are resolved from the FrameTransformerCfg.FrameCfg.nameFrameTransformerCfg.FrameCfg.name field. This does not necessarily follow the order in which the frames are defined in the config due to the regex matching.


```python
target_pos_sourcetarget_pos_sourcetarget_pos_source::: torch.Tensortorch.Tensor === NoneNone
```

Position of the target frame(s) relative to source frame.


Shape is (N, M, 3), where N is the number of environments, and M is the number of target frames.


```python
target_quat_sourcetarget_quat_sourcetarget_quat_source::: torch.Tensortorch.Tensor === NoneNone
```

Orientation of the target frame(s) relative to source frame quaternion (w, x, y, z).


Shape is (N, M, 4), where N is the number of environments, and M is the number of target frames.


```python
target_pos_wtarget_pos_wtarget_pos_w::: torch.Tensortorch.Tensor === NoneNone
```

Position of the target frame(s) after offset (in world frame).


Shape is (N, M, 3), where N is the number of environments, and M is the number of target frames.


```python
target_quat_wtarget_quat_wtarget_quat_w::: torch.Tensortorch.Tensor === NoneNone
```

Orientation of the target frame(s) after offset (in world frame) quaternion (w, x, y, z).


Shape is (N, M, 4), where N is the number of environments, and M is the number of target frames.


```python
source_pos_wsource_pos_wsource_pos_w::: torch.Tensortorch.Tensor === NoneNone
```

Position of the source frame after offset (in world frame).


Shape is (N, 3), where N is the number of environments.


```python
source_quat_wsource_quat_wsource_quat_w::: torch.Tensortorch.Tensor === NoneNone
```

Orientation of the source frame after offset (in world frame) quaternion (w, x, y, z).


Shape is (N, 4), where N is the number of environments.


```python
classclassclass isaaclab.sensors.isaaclab.sensors.isaaclab.sensors.FrameTransformerCfgFrameTransformerCfgFrameTransformerCfg[source][source][source]
```

Bases: SensorBaseCfgSensorBaseCfg


Configuration for the frame transformer sensor.


Classes:


FrameCfgFrameCfg Information specific to a coordinate frame.


Attributes:


update_periodupdate_period Update period of the sensor buffers (in seconds). history_lengthhistory_length Number of past frames to store in the sensor buffers. debug_visdebug_vis Whether to visualize the sensor. prim_pathprim_path The prim path of the body to transform from (source frame). source_frame_offsetsource_frame_offset The pose offset from the source prim frame. target_framestarget_frames A list of the target frames. visualizer_cfgvisualizer_cfg The configuration object for the visualization markers.


```python
classclassclass FrameCfgFrameCfgFrameCfg[source][source][source]
```

Bases: objectobject


Information specific to a coordinate frame.


Attributes:


prim_pathprim_path The prim path corresponding to a rigid body. namename User-defined name for the new coordinate frame. offsetoffset The pose offset from the parent prim frame.


```python
prim_pathprim_pathprim_path::: strstr
```

The prim path corresponding to a rigid body.


This can be a regex pattern to match multiple prims. For example, “/Robot/.*” will match all prims under “/Robot”.


This means that if the source FrameTransformerCfg.prim_pathFrameTransformerCfg.prim_path is “/Robot/base”, and the target FrameTransformerCfg.FrameCfg.prim_pathFrameTransformerCfg.FrameCfg.prim_path is “/Robot/.*”, then the frame transformer will track the poses of all the prims under “/Robot”, including “/Robot/base” (even though this will result in an identity pose w.r.t. the source frame).


```python
namenamename::: strstr ||| NoneNone
```

User-defined name for the new coordinate frame. Defaults to None.


If None, then the name is extracted from the leaf of the prim path.


```python
offsetoffsetoffset::: OffsetCfgOffsetCfg
```

The pose offset from the parent prim frame.


```python
update_periodupdate_periodupdate_period::: floatfloat
```

Update period of the sensor buffers (in seconds). Defaults to 0.0 (update every step).


```python
history_lengthhistory_lengthhistory_length::: intint
```

Number of past frames to store in the sensor buffers. Defaults to 0, which means that only the current data is stored (no history).


```python
debug_visdebug_visdebug_vis::: boolbool
```

Whether to visualize the sensor. Defaults to False.


```python
prim_pathprim_pathprim_path::: strstr
```

The prim path of the body to transform from (source frame).


```python
source_frame_offsetsource_frame_offsetsource_frame_offset::: OffsetCfgOffsetCfg
```

The pose offset from the source prim frame.


```python
target_framestarget_framestarget_frames::: listlist[[[FrameCfgFrameCfg]]]
```

A list of the target frames.


This allows a single FrameTransformer to handle multiple target prims. For example, in a quadruped, we can use a single FrameTransformer to track each foot’s position and orientation in the body frame using four frame offsets.


```python
visualizer_cfgvisualizer_cfgvisualizer_cfg::: VisualizationMarkersCfgVisualizationMarkersCfg
```

The configuration object for the visualization markers. Defaults to FRAME_MARKER_CFG.


> **Note** This attribute is only used when debug visualization is enabled.


```python
classclassclass isaaclab.sensors.isaaclab.sensors.isaaclab.sensors.OffsetCfgOffsetCfgOffsetCfg[source][source][source]
```

The offset pose of one frame relative to another frame.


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


## Ray-Cast Sensor


```python
classclassclass isaaclab.sensors.isaaclab.sensors.isaaclab.sensors.RayCasterRayCasterRayCaster[source][source][source]
```

Bases: SensorBaseSensorBase


A ray-casting sensor.


The ray-caster uses a set of rays to detect collisions with meshes in the scene. The rays are defined in the sensor’s local coordinate frame. The sensor can be configured to ray-cast against a set of meshes with a given ray pattern.


The meshes are parsed from the list of primitive paths provided in the configuration. These are then converted to warp meshes and stored in the warp_meshes list. The ray-caster then ray-casts against these warp meshes using the ray pattern provided in the configuration.


> **Note** Currently, only static meshes are supported. Extending the warp mesh to support dynamic meshes is a work in progress.


Attributes:


cfgcfg The configuration parameters. meshesmeshes A dictionary to store warp meshes for raycasting, shared across all instances. num_instancesnum_instances Number of instances of the sensor. datadata Data from the sensor. devicedevice Memory device for computation. has_debug_vis_implementationhas_debug_vis_implementation Whether the sensor has a debug visualization implemented. is_initializedis_initialized Whether the sensor is initialized.


Methods:


__init____init__(cfg) Initializes the ray-caster object. resetreset([env_ids]) Resets the sensor internals. set_debug_visset_debug_vis(debug_vis) Sets whether to visualize the sensor data.


```python
cfgcfgcfg::: RayCasterCfgRayCasterCfg
```

The configuration parameters.


```python
meshesmeshesmeshes::: ClassVarClassVar[[[dictdict[[[strstr,,, wp.Meshwp.Mesh]]]]]] === {}{}
```

A dictionary to store warp meshes for raycasting, shared across all instances.


The keys correspond to the prim path for the meshes, and values are the corresponding warp Mesh objects.


```python
__init____init____init__((cfgcfgcfg::: RayCasterCfgRayCasterCfgRayCasterCfg))[source][source][source]
```

Initializes the ray-caster object.


**Parameters:**
 — cfg – The configuration parameters.


```python
propertypropertyproperty num_instancesnum_instancesnum_instances::: intint
```

Number of instances of the sensor.


This is equal to the number of sensors per environment multiplied by the number of environments.


```python
propertypropertyproperty datadatadata::: RayCasterDataRayCasterData
```

Data from the sensor.


This property is only updated when the user tries to access the data. This is done to avoid unnecessary computation when the sensor data is not used.


For updating the sensor when this property is accessed, you can use the following code snippet in your sensor implementation:


# update sensors if needed self._update_outdated_buffers() # return the data (where `_data` is the data for the sensor) return self._data


```python
resetresetreset((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Resets the sensor internals.


**Parameters:**
 — env_ids – The sensor ids to reset. Defaults to None.


```python
propertypropertyproperty devicedevicedevice::: strstr
```

Memory device for computation.


```python
propertypropertyproperty has_debug_vis_implementationhas_debug_vis_implementationhas_debug_vis_implementation::: boolbool
```

Whether the sensor has a debug visualization implemented.


```python
propertypropertyproperty is_initializedis_initializedis_initialized::: boolbool
```

Whether the sensor is initialized.


Returns True if the sensor is initialized, False otherwise.


```python
set_debug_visset_debug_visset_debug_vis((debug_visdebug_visdebug_vis::: boolboolbool)) → bool→→ boolboolbool
```

Sets whether to visualize the sensor data.


**Parameters:**
 — debug_vis – Whether to visualize the sensor data.


**Returns:**
 — Whether the debug visualization was successfully set. False if the sensor does not support debug visualization.


```python
classclassclass isaaclab.sensors.isaaclab.sensors.isaaclab.sensors.RayCasterDataRayCasterDataRayCasterData[source][source][source]
```

Data container for the ray-cast sensor.


Attributes:


pos_wpos_w Position of the sensor origin in world frame. quat_wquat_w Orientation of the sensor origin in quaternion (w, x, y, z) in world frame. ray_hits_wray_hits_w The ray hit positions in the world frame.


```python
pos_wpos_wpos_w::: torch.Tensortorch.Tensor === NoneNone
```

Position of the sensor origin in world frame.


Shape is (N, 3), where N is the number of sensors.


```python
quat_wquat_wquat_w::: torch.Tensortorch.Tensor === NoneNone
```

Orientation of the sensor origin in quaternion (w, x, y, z) in world frame.


Shape is (N, 4), where N is the number of sensors.


```python
ray_hits_wray_hits_wray_hits_w::: torch.Tensortorch.Tensor === NoneNone
```

The ray hit positions in the world frame.


Shape is (N, B, 3), where N is the number of sensors, B is the number of rays in the scan pattern per sensor.


```python
classclassclass isaaclab.sensors.isaaclab.sensors.isaaclab.sensors.RayCasterCfgRayCasterCfgRayCasterCfg[source][source][source]
```

Bases: SensorBaseCfgSensorBaseCfg


Configuration for the ray-cast sensor.


Classes:


OffsetCfgOffsetCfg The offset pose of the sensor's frame from the sensor's parent frame.


Attributes:


mesh_prim_pathsmesh_prim_paths The list of mesh primitive paths to ray cast against. offsetoffset The offset pose of the sensor's frame from the sensor's parent frame. attach_yaw_onlyattach_yaw_only Whether the rays' starting positions and directions only track the yaw orientation. prim_pathprim_path Prim path (or expression) to the sensor. update_periodupdate_period Update period of the sensor buffers (in seconds). history_lengthhistory_length Number of past frames to store in the sensor buffers. debug_visdebug_vis Whether to visualize the sensor. ray_alignmentray_alignment Specify in what frame the rays are projected onto the ground. pattern_cfgpattern_cfg The pattern that defines the local ray starting positions and directions. max_distancemax_distance Maximum distance (in meters) from the sensor to ray cast to. drift_rangedrift_range The range of drift (in meters) to add to the ray starting positions (xyz) in world frame. ray_cast_drift_rangeray_cast_drift_range The range of drift (in meters) to add to the projected ray points in local projection frame. visualizer_cfgvisualizer_cfg The configuration object for the visualization markers.


```python
classclassclass OffsetCfgOffsetCfgOffsetCfg[source][source][source]
```

Bases: objectobject


The offset pose of the sensor’s frame from the sensor’s parent frame.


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
mesh_prim_pathsmesh_prim_pathsmesh_prim_paths::: listlist[[[strstr]]]
```

The list of mesh primitive paths to ray cast against.


> **Note** Currently, only a single static mesh is supported. We are working on supporting multiple static meshes and dynamic meshes.


```python
offsetoffsetoffset::: OffsetCfgOffsetCfg
```

The offset pose of the sensor’s frame from the sensor’s parent frame. Defaults to identity.


```python
attach_yaw_onlyattach_yaw_onlyattach_yaw_only::: boolbool ||| NoneNone
```

Whether the rays’ starting positions and directions only track the yaw orientation. Defaults to None, which doesn’t raise a warning of deprecated usage.


This is useful for ray-casting height maps, where only yaw rotation is needed.


Deprecated since version 2.1.1: This attribute is deprecated and will be removed in the future. Please use ray_alignmentray_alignment instead. To get the same behavior as setting this parameter to True or False, set ray_alignmentray_alignment to "yaw" or “base” respectively.


```python
prim_pathprim_pathprim_path::: strstr
```

Prim path (or expression) to the sensor.


> **Note** The expression can contain the environment namespace regex {ENV_REGEX_NS} which will be replaced with the environment namespace. Example: {ENV_REGEX_NS}/Robot/sensor will be replaced with /World/envs/env_.*/Robot/sensor.


```python
update_periodupdate_periodupdate_period::: floatfloat
```

Update period of the sensor buffers (in seconds). Defaults to 0.0 (update every step).


```python
history_lengthhistory_lengthhistory_length::: intint
```

Number of past frames to store in the sensor buffers. Defaults to 0, which means that only the current data is stored (no history).


```python
debug_visdebug_visdebug_vis::: boolbool
```

Whether to visualize the sensor. Defaults to False.


```python
ray_alignmentray_alignmentray_alignment::: LiteralLiteral[[['base''base''base',,, 'yaw''yaw''yaw',,, 'world''world''world']]]
```

Specify in what frame the rays are projected onto the ground. Default is “base”.


The options are:


- `base` if the rays’ starting positions and directions track the full root position and orientation.

- `yaw` if the rays’ starting positions and directions track root position and only yaw component of the orientation. This is useful for ray-casting height maps.

- `world` if rays’ starting positions and directions are always fixed. This is useful in combination with a mapping package on the robot and querying ray-casts in a global frame.


```python
pattern_cfgpattern_cfgpattern_cfg::: PatternBaseCfgPatternBaseCfg
```

The pattern that defines the local ray starting positions and directions.


```python
max_distancemax_distancemax_distance::: floatfloat
```

Maximum distance (in meters) from the sensor to ray cast to. Defaults to 1e6.


```python
drift_rangedrift_rangedrift_range::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The range of drift (in meters) to add to the ray starting positions (xyz) in world frame. Defaults to (0.0, 0.0).


For floating base robots, this is useful for simulating drift in the robot’s pose estimation.


```python
ray_cast_drift_rangeray_cast_drift_rangeray_cast_drift_range::: dictdict[[[strstr,,, tupletuple[[[floatfloat,,, floatfloat]]]]]]
```

The range of drift (in meters) to add to the projected ray points in local projection frame. Defaults to a dictionary with zero drift for each x, y and z axis.


For floating base robots, this is useful for simulating drift in the robot’s pose estimation.


```python
visualizer_cfgvisualizer_cfgvisualizer_cfg::: VisualizationMarkersCfgVisualizationMarkersCfg
```

The configuration object for the visualization markers. Defaults to RAY_CASTER_MARKER_CFG.


> **Note** This attribute is only used when debug visualization is enabled.


## Ray-Cast Camera


```python
classclassclass isaaclab.sensors.isaaclab.sensors.isaaclab.sensors.RayCasterCameraRayCasterCameraRayCasterCamera[source][source][source]
```

Bases: RayCasterRayCaster


A ray-casting camera sensor.


The ray-caster camera uses a set of rays to get the distances to meshes in the scene. The rays are defined in the sensor’s local coordinate frame. The sensor has the same interface as the isaaclab.sensors.Cameraisaaclab.sensors.Camera that implements the camera class through USD camera prims. However, this class provides a faster image generation. The sensor converts meshes from the list of primitive paths provided in the configuration to Warp meshes. The camera then ray-casts against these Warp meshes only.


Currently, only the following annotators are supported:


- `"distance_to_camera"`: An image containing the distance to camera optical center.

- `"distance_to_image_plane"`: An image containing distances of 3D points from camera plane along camera’s z-axis.

- `"normals"`: An image containing the local surface normal vectors at each pixel.


> **Note** Currently, only static meshes are supported. Extending the warp mesh to support dynamic meshes is a work in progress.


Attributes:


cfgcfg The configuration parameters. UNSUPPORTED_TYPESUNSUPPORTED_TYPES A set of sensor types that are not supported by the ray-caster camera. datadata Data from the sensor. image_shapeimage_shape A tuple containing (height, width) of the camera sensor. frameframe Frame number when the measurement took place. devicedevice Memory device for computation. has_debug_vis_implementationhas_debug_vis_implementation Whether the sensor has a debug visualization implemented. is_initializedis_initialized Whether the sensor is initialized. meshesmeshes A dictionary to store warp meshes for raycasting, shared across all instances. num_instancesnum_instances Number of instances of the sensor.


Methods:


__init____init__(cfg) Initializes the camera object. set_intrinsic_matricesset_intrinsic_matrices(matrices[, ...]) Set the intrinsic matrix of the camera. resetreset([env_ids]) Resets the sensor internals. set_world_posesset_world_poses([positions, orientations, ...]) Set the pose of the camera w.r.t. set_world_poses_from_viewset_world_poses_from_view(eyes, targets[, ...]) Set the poses of the camera from the eye position and look-at target position. set_debug_visset_debug_vis(debug_vis) Sets whether to visualize the sensor data.


```python
cfgcfgcfg::: RayCasterCameraCfgRayCasterCameraCfg
```

The configuration parameters.


```python
UNSUPPORTED_TYPESUNSUPPORTED_TYPESUNSUPPORTED_TYPES::: ClassVarClassVar[[[setset[[[strstr]]]]]] === {'bounding_box_2d_loose',{'bounding_box_2d_loose', 'bounding_box_2d_loose_fast','bounding_box_2d_loose_fast', 'bounding_box_2d_tight','bounding_box_2d_tight', 'bounding_box_2d_tight_fast','bounding_box_2d_tight_fast', 'bounding_box_3d','bounding_box_3d', 'bounding_box_3d_fast','bounding_box_3d_fast', 'instance_id_segmentation','instance_id_segmentation', 'instance_id_segmentation_fast','instance_id_segmentation_fast', 'instance_segmentation','instance_segmentation', 'instance_segmentation_fast','instance_segmentation_fast', 'motion_vectors','motion_vectors', 'rgb','rgb', 'semantic_segmentation','semantic_segmentation', 'skeleton_data'}'skeleton_data'}
```

A set of sensor types that are not supported by the ray-caster camera.


```python
__init____init____init__((cfgcfgcfg::: RayCasterCameraCfgRayCasterCameraCfgRayCasterCameraCfg))[source][source][source]
```

Initializes the camera object.


**Parameters:**
 — cfg – The configuration parameters.


**Raises:**
 — ValueErrorValueError – If the provided data types are not supported by the ray-caster camera.


```python
propertypropertyproperty datadatadata::: CameraDataCameraData
```

Data from the sensor.


This property is only updated when the user tries to access the data. This is done to avoid unnecessary computation when the sensor data is not used.


For updating the sensor when this property is accessed, you can use the following code snippet in your sensor implementation:


# update sensors if needed self._update_outdated_buffers() # return the data (where `_data` is the data for the sensor) return self._data


```python
propertypropertyproperty image_shapeimage_shapeimage_shape::: tupletuple[[[intint,,, intint]]]
```

A tuple containing (height, width) of the camera sensor.


```python
propertypropertyproperty frameframeframe::: torch.tensortorch.tensor
```

Frame number when the measurement took place.


```python
set_intrinsic_matricesset_intrinsic_matricesset_intrinsic_matrices((matricesmatricesmatrices::: torch.Tensortorch.Tensortorch.Tensor, focal_lengthfocal_lengthfocal_length::: floatfloatfloat === 1.01.01.0, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set the intrinsic matrix of the camera.


**Parameters:**
 — matrices – The intrinsic matrices for the camera. Shape is (N, 3, 3). focal_length – Focal length to use when computing aperture values (in cm). Defaults to 1.0. env_ids – A sensor ids to manipulate. Defaults to None, which means all sensor indices.


```python
resetresetreset((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Resets the sensor internals.


**Parameters:**
 — env_ids – The sensor ids to reset. Defaults to None.


```python
set_world_posesset_world_posesset_world_poses((positionspositionspositions::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone, orientationsorientationsorientations::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone, conventionconventionconvention::: Literal['opengl', 'ros', 'world']LiteralLiteral[[['opengl''opengl''opengl',,, 'ros''ros''ros',,, 'world''world''world']]] === 'ros''ros''ros'))[source][source][source]
```

Set the pose of the camera w.r.t. the world frame using specified convention.


Since different fields use different conventions for camera orientations, the method allows users to set the camera poses in the specified convention. Possible conventions are:


- `"opengl"` - forward axis: -Z - up axis +Y - Offset is applied in the OpenGL (Usd.Camera) convention

- `"ros"` - forward axis: +Z - up axis -Y - Offset is applied in the ROS convention

- `"world"` - forward axis: +X - up axis +Z - Offset is applied in the World Frame convention


See isaaclab.utils.maths.convert_camera_frame_orientation_convention() for more details on the conventions.


**Parameters:**
 — positions – The cartesian coordinates (in meters). Shape is (N, 3). Defaults to None, in which case the camera position in not changed. orientations – The quaternion orientation in (w, x, y, z). Shape is (N, 4). Defaults to None, in which case the camera orientation in not changed. env_ids – A sensor ids to manipulate. Defaults to None, which means all sensor indices. convention – The convention in which the poses are fed. Defaults to “ros”.


**Raises:**
 — RuntimeErrorRuntimeError – If the camera prim is not set. Need to call initialize() method first.


```python
set_world_poses_from_viewset_world_poses_from_viewset_world_poses_from_view((eyeseyeseyes::: torch.Tensortorch.Tensortorch.Tensor, targetstargetstargets::: torch.Tensortorch.Tensortorch.Tensor, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set the poses of the camera from the eye position and look-at target position.


**Parameters:**
 — eyes – The positions of the camera’s eye. Shape is N, 3). targets – The target locations to look at. Shape is (N, 3). env_ids – A sensor ids to manipulate. Defaults to None, which means all sensor indices.


**Raises:**
 — RuntimeErrorRuntimeError – If the camera prim is not set. Need to call initialize() method first. NotImplementedErrorNotImplementedError – If the stage up-axis is not “Y” or “Z”.


```python
propertypropertyproperty devicedevicedevice::: strstr
```

Memory device for computation.


```python
propertypropertyproperty has_debug_vis_implementationhas_debug_vis_implementationhas_debug_vis_implementation::: boolbool
```

Whether the sensor has a debug visualization implemented.


```python
propertypropertyproperty is_initializedis_initializedis_initialized::: boolbool
```

Whether the sensor is initialized.


Returns True if the sensor is initialized, False otherwise.


```python
meshesmeshesmeshes::: ClassVarClassVar[[[dictdict[[[strstr,,, wp.Meshwp.Mesh]]]]]] === {}{}
```

A dictionary to store warp meshes for raycasting, shared across all instances.


The keys correspond to the prim path for the meshes, and values are the corresponding warp Mesh objects.


```python
propertypropertyproperty num_instancesnum_instancesnum_instances::: intint
```

Number of instances of the sensor.


This is equal to the number of sensors per environment multiplied by the number of environments.


```python
set_debug_visset_debug_visset_debug_vis((debug_visdebug_visdebug_vis::: boolboolbool)) → bool→→ boolboolbool
```

Sets whether to visualize the sensor data.


**Parameters:**
 — debug_vis – Whether to visualize the sensor data.


**Returns:**
 — Whether the debug visualization was successfully set. False if the sensor does not support debug visualization.


```python
classclassclass isaaclab.sensors.isaaclab.sensors.isaaclab.sensors.RayCasterCameraCfgRayCasterCameraCfgRayCasterCameraCfg[source][source][source]
```

Bases: RayCasterCfgRayCasterCfg


Configuration for the ray-cast sensor.


Attributes:


offsetoffset The offset pose of the sensor's frame from the sensor's parent frame. prim_pathprim_path Prim path (or expression) to the sensor. update_periodupdate_period Update period of the sensor buffers (in seconds). history_lengthhistory_length Number of past frames to store in the sensor buffers. debug_visdebug_vis Whether to visualize the sensor. mesh_prim_pathsmesh_prim_paths The list of mesh primitive paths to ray cast against. attach_yaw_onlyattach_yaw_only Whether the rays' starting positions and directions only track the yaw orientation. ray_alignmentray_alignment Specify in what frame the rays are projected onto the ground. max_distancemax_distance Maximum distance (in meters) from the sensor to ray cast to. drift_rangedrift_range The range of drift (in meters) to add to the ray starting positions (xyz) in world frame. ray_cast_drift_rangeray_cast_drift_range The range of drift (in meters) to add to the projected ray points in local projection frame. visualizer_cfgvisualizer_cfg The configuration object for the visualization markers. data_typesdata_types List of sensor names/types to enable for the camera. depth_clipping_behaviordepth_clipping_behavior Clipping behavior for the camera for values exceed the maximum value. pattern_cfgpattern_cfg The pattern that defines the local ray starting positions and directions in a pinhole camera pattern.


```python
offsetoffsetoffset::: OffsetCfgOffsetCfg
```

The offset pose of the sensor’s frame from the sensor’s parent frame. Defaults to identity.


```python
prim_pathprim_pathprim_path::: strstr
```

Prim path (or expression) to the sensor.


> **Note** The expression can contain the environment namespace regex {ENV_REGEX_NS} which will be replaced with the environment namespace. Example: {ENV_REGEX_NS}/Robot/sensor will be replaced with /World/envs/env_.*/Robot/sensor.


```python
update_periodupdate_periodupdate_period::: floatfloat
```

Update period of the sensor buffers (in seconds). Defaults to 0.0 (update every step).


```python
history_lengthhistory_lengthhistory_length::: intint
```

Number of past frames to store in the sensor buffers. Defaults to 0, which means that only the current data is stored (no history).


```python
debug_visdebug_visdebug_vis::: boolbool
```

Whether to visualize the sensor. Defaults to False.


```python
mesh_prim_pathsmesh_prim_pathsmesh_prim_paths::: listlist[[[strstr]]]
```

The list of mesh primitive paths to ray cast against.


> **Note** Currently, only a single static mesh is supported. We are working on supporting multiple static meshes and dynamic meshes.


```python
attach_yaw_onlyattach_yaw_onlyattach_yaw_only::: boolbool ||| NoneNone
```

Whether the rays’ starting positions and directions only track the yaw orientation. Defaults to None, which doesn’t raise a warning of deprecated usage.


This is useful for ray-casting height maps, where only yaw rotation is needed.


Deprecated since version 2.1.1: This attribute is deprecated and will be removed in the future. Please use ray_alignmentray_alignment instead. To get the same behavior as setting this parameter to True or False, set ray_alignmentray_alignment to "yaw" or “base” respectively.


```python
ray_alignmentray_alignmentray_alignment::: LiteralLiteral[[['base''base''base',,, 'yaw''yaw''yaw',,, 'world''world''world']]]
```

Specify in what frame the rays are projected onto the ground. Default is “base”.


The options are:


- `base` if the rays’ starting positions and directions track the full root position and orientation.

- `yaw` if the rays’ starting positions and directions track root position and only yaw component of the orientation. This is useful for ray-casting height maps.

- `world` if rays’ starting positions and directions are always fixed. This is useful in combination with a mapping package on the robot and querying ray-casts in a global frame.


```python
max_distancemax_distancemax_distance::: floatfloat
```

Maximum distance (in meters) from the sensor to ray cast to. Defaults to 1e6.


```python
drift_rangedrift_rangedrift_range::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The range of drift (in meters) to add to the ray starting positions (xyz) in world frame. Defaults to (0.0, 0.0).


For floating base robots, this is useful for simulating drift in the robot’s pose estimation.


```python
ray_cast_drift_rangeray_cast_drift_rangeray_cast_drift_range::: dictdict[[[strstr,,, tupletuple[[[floatfloat,,, floatfloat]]]]]]
```

The range of drift (in meters) to add to the projected ray points in local projection frame. Defaults to a dictionary with zero drift for each x, y and z axis.


For floating base robots, this is useful for simulating drift in the robot’s pose estimation.


```python
visualizer_cfgvisualizer_cfgvisualizer_cfg::: VisualizationMarkersCfgVisualizationMarkersCfg
```

The configuration object for the visualization markers. Defaults to RAY_CASTER_MARKER_CFG.


> **Note** This attribute is only used when debug visualization is enabled.


```python
data_typesdata_typesdata_types::: listlist[[[strstr]]]
```

List of sensor names/types to enable for the camera. Defaults to [“distance_to_image_plane”].


```python
depth_clipping_behaviordepth_clipping_behaviordepth_clipping_behavior::: LiteralLiteral[[['max''max''max',,, 'zero''zero''zero',,, 'none''none''none']]]
```

Clipping behavior for the camera for values exceed the maximum value. Defaults to “none”.


- `"max"`: Values are clipped to the maximum value.

- `"zero"`: Values are clipped to zero.

- `"none`: No clipping is applied. Values will be returned as `inf` for `distance_to_camera` and `nan` for `distance_to_image_plane` data type.


```python
pattern_cfgpattern_cfgpattern_cfg::: PinholeCameraPatternCfgPinholeCameraPatternCfg
```

The pattern that defines the local ray starting positions and directions in a pinhole camera pattern.


## Multi-Mesh Ray-Cast Sensor


```python
classclassclass isaaclab.sensors.isaaclab.sensors.isaaclab.sensors.MultiMeshRayCasterMultiMeshRayCasterMultiMeshRayCaster[source][source][source]
```

Bases: RayCasterRayCaster


A multi-mesh ray-casting sensor.


The ray-caster uses a set of rays to detect collisions with meshes in the scene. The rays are defined in the sensor’s local coordinate frame. The sensor can be configured to ray-cast against a set of meshes with a given ray pattern.


The meshes are parsed from the list of primitive paths provided in the configuration. These are then converted to warp meshes and stored in the meshesmeshes list. The ray-caster then ray-casts against these warp meshes using the ray pattern provided in the configuration.


Compared to the default RayCaster, the MultiMeshRayCaster provides additional functionality and flexibility as an extension of the default RayCaster with the following enhancements:


- Raycasting against multiple target types : Supports primitive shapes (spheres, cubes, etc.) as well as arbitrary meshes.

- Dynamic mesh tracking : Keeps track of specified meshes, enabling raycasting against moving parts (e.g., robot links, articulated bodies, or dynamic obstacles).

- Memory-efficient caching : Avoids redundant memory usage by reusing mesh data across environments.


Example usage to raycast against the visual meshes of a robot (e.g. ANYmal):


ray_caster_cfg = MultiMeshRayCasterCfg( prim_path="{ENV_REGEX_NS}/Robot", mesh_prim_paths=[ "/World/Ground", MultiMeshRayCasterCfg.RaycastTargetCfg(prim_expr="{ENV_REGEX_NS}/Robot/LF_.*/visuals"), MultiMeshRayCasterCfg.RaycastTargetCfg(prim_expr="{ENV_REGEX_NS}/Robot/RF_.*/visuals"), MultiMeshRayCasterCfg.RaycastTargetCfg(prim_expr="{ENV_REGEX_NS}/Robot/LH_.*/visuals"), MultiMeshRayCasterCfg.RaycastTargetCfg(prim_expr="{ENV_REGEX_NS}/Robot/RH_.*/visuals"), MultiMeshRayCasterCfg.RaycastTargetCfg(prim_expr="{ENV_REGEX_NS}/Robot/base/visuals"), ], ray_alignment="world", pattern_cfg=patterns.GridPatternCfg(resolution=0.02, size=(2.5, 2.5), direction=(0, 0, -1)), )


Attributes:


cfgcfg The configuration parameters. mesh_viewsmesh_views A dictionary to store mesh views for raycasting, shared across all instances. datadata Data from the sensor. devicedevice Memory device for computation. has_debug_vis_implementationhas_debug_vis_implementation Whether the sensor has a debug visualization implemented. is_initializedis_initialized Whether the sensor is initialized. meshesmeshes A dictionary to store warp meshes for raycasting, shared across all instances. num_instancesnum_instances Number of instances of the sensor.


Methods:


__init____init__(cfg) Initializes the ray-caster object. resetreset([env_ids]) Resets the sensor internals. set_debug_visset_debug_vis(debug_vis) Sets whether to visualize the sensor data.


```python
cfgcfgcfg::: MultiMeshRayCasterCfgMultiMeshRayCasterCfg
```

The configuration parameters.


```python
mesh_viewsmesh_viewsmesh_views::: ClassVarClassVar[[[dictdict[[[strstr,,, XformPrimViewXformPrimView ||| physx.ArticulationViewphysx.ArticulationView ||| physx.RigidBodyViewphysx.RigidBodyView]]]]]] === {}{}
```

A dictionary to store mesh views for raycasting, shared across all instances.


The keys correspond to the prim path for the mesh views, and values are the corresponding view objects.


```python
__init____init____init__((cfgcfgcfg::: MultiMeshRayCasterCfgMultiMeshRayCasterCfgMultiMeshRayCasterCfg))[source][source][source]
```

Initializes the ray-caster object.


**Parameters:**
 — cfg – The configuration parameters.


```python
propertypropertyproperty datadatadata::: MultiMeshRayCasterDataMultiMeshRayCasterData
```

Data from the sensor.


This property is only updated when the user tries to access the data. This is done to avoid unnecessary computation when the sensor data is not used.


For updating the sensor when this property is accessed, you can use the following code snippet in your sensor implementation:


# update sensors if needed self._update_outdated_buffers() # return the data (where `_data` is the data for the sensor) return self._data


```python
propertypropertyproperty devicedevicedevice::: strstr
```

Memory device for computation.


```python
propertypropertyproperty has_debug_vis_implementationhas_debug_vis_implementationhas_debug_vis_implementation::: boolbool
```

Whether the sensor has a debug visualization implemented.


```python
propertypropertyproperty is_initializedis_initializedis_initialized::: boolbool
```

Whether the sensor is initialized.


Returns True if the sensor is initialized, False otherwise.


```python
meshesmeshesmeshes::: ClassVarClassVar[[[dictdict[[[strstr,,, wp.Meshwp.Mesh]]]]]] === {}{}
```

A dictionary to store warp meshes for raycasting, shared across all instances.


The keys correspond to the prim path for the meshes, and values are the corresponding warp Mesh objects.


```python
propertypropertyproperty num_instancesnum_instancesnum_instances::: intint
```

Number of instances of the sensor.


This is equal to the number of sensors per environment multiplied by the number of environments.


```python
resetresetreset((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))
```

Resets the sensor internals.


**Parameters:**
 — env_ids – The sensor ids to reset. Defaults to None.


```python
set_debug_visset_debug_visset_debug_vis((debug_visdebug_visdebug_vis::: boolboolbool)) → bool→→ boolboolbool
```

Sets whether to visualize the sensor data.


**Parameters:**
 — debug_vis – Whether to visualize the sensor data.


**Returns:**
 — Whether the debug visualization was successfully set. False if the sensor does not support debug visualization.


```python
classclassclass isaaclab.sensors.isaaclab.sensors.isaaclab.sensors.MultiMeshRayCasterDataMultiMeshRayCasterDataMultiMeshRayCasterData[source][source][source]
```

Data container for the multi-mesh ray-cast sensor.


Attributes:


pos_wpos_w Position of the sensor origin in world frame. quat_wquat_w Orientation of the sensor origin in quaternion (w, x, y, z) in world frame. ray_hits_wray_hits_w The ray hit positions in the world frame. ray_mesh_idsray_mesh_ids The mesh ids of the ray hits.


```python
pos_wpos_wpos_w::: torch.Tensortorch.Tensor === NoneNone
```

Position of the sensor origin in world frame.


Shape is (N, 3), where N is the number of sensors.


```python
quat_wquat_wquat_w::: torch.Tensortorch.Tensor === NoneNone
```

Orientation of the sensor origin in quaternion (w, x, y, z) in world frame.


Shape is (N, 4), where N is the number of sensors.


```python
ray_hits_wray_hits_wray_hits_w::: torch.Tensortorch.Tensor === NoneNone
```

The ray hit positions in the world frame.


Shape is (N, B, 3), where N is the number of sensors, B is the number of rays in the scan pattern per sensor.


```python
ray_mesh_idsray_mesh_idsray_mesh_ids::: torch.Tensortorch.Tensor === NoneNone
```

The mesh ids of the ray hits.


Shape is (N, B, 1), where N is the number of sensors, B is the number of rays in the scan pattern per sensor.


```python
classclassclass isaaclab.sensors.isaaclab.sensors.isaaclab.sensors.MultiMeshRayCasterCfgMultiMeshRayCasterCfgMultiMeshRayCasterCfg[source][source][source]
```

Bases: RayCasterCfgRayCasterCfg


Configuration for the multi-mesh ray-cast sensor.


Classes:


RaycastTargetCfgRaycastTargetCfg Configuration for different ray-cast targets.


Attributes:


prim_pathprim_path Prim path (or expression) to the sensor. update_periodupdate_period Update period of the sensor buffers (in seconds). history_lengthhistory_length Number of past frames to store in the sensor buffers. debug_visdebug_vis Whether to visualize the sensor. offsetoffset The offset pose of the sensor's frame from the sensor's parent frame. attach_yaw_onlyattach_yaw_only Whether the rays' starting positions and directions only track the yaw orientation. ray_alignmentray_alignment Specify in what frame the rays are projected onto the ground. pattern_cfgpattern_cfg The pattern that defines the local ray starting positions and directions. max_distancemax_distance Maximum distance (in meters) from the sensor to ray cast to. drift_rangedrift_range The range of drift (in meters) to add to the ray starting positions (xyz) in world frame. ray_cast_drift_rangeray_cast_drift_range The range of drift (in meters) to add to the projected ray points in local projection frame. visualizer_cfgvisualizer_cfg The configuration object for the visualization markers. mesh_prim_pathsmesh_prim_paths The list of mesh primitive paths to ray cast against. update_mesh_idsupdate_mesh_ids Whether to update the mesh ids of the ray hits in the data container. reference_meshesreference_meshes Whether to reference duplicated meshes instead of loading each one separately into memory.


```python
classclassclass RaycastTargetCfgRaycastTargetCfgRaycastTargetCfg[source][source][source]
```

Bases: objectobject


Configuration for different ray-cast targets.


Attributes:


prim_exprprim_expr The regex to specify the target prim to ray cast against. is_sharedis_shared Whether the target prim is assumed to be the same mesh across all environments. merge_prim_meshesmerge_prim_meshes Whether to merge the parsed meshes for a prim that contains multiple meshes. track_mesh_transformstrack_mesh_transforms Whether the mesh transformations should be tracked.


```python
prim_exprprim_exprprim_expr::: strstr
```

The regex to specify the target prim to ray cast against.


```python
is_sharedis_sharedis_shared::: boolbool
```

Whether the target prim is assumed to be the same mesh across all environments. Defaults to False.


If True, only the first mesh is read and then reused for all environments, rather than re-parsed. This provides a startup performance boost when there are many environments that all use the same asset.


> **Note** If MultiMeshRayCasterCfg.reference_meshesMultiMeshRayCasterCfg.reference_meshes is False, this flag has no effect.


```python
merge_prim_meshesmerge_prim_meshesmerge_prim_meshes::: boolbool
```

Whether to merge the parsed meshes for a prim that contains multiple meshes. Defaults to True.


This will create a new mesh that combines all meshes in the parsed prim. The raycast hits mesh IDs will then refer to the single merged mesh.


```python
track_mesh_transformstrack_mesh_transformstrack_mesh_transforms::: boolbool
```

Whether the mesh transformations should be tracked. Defaults to True.


> **Note** Not tracking the mesh transformations is recommended when the meshes are static to increase performance.


```python
prim_pathprim_pathprim_path::: strstr
```

Prim path (or expression) to the sensor.


> **Note** The expression can contain the environment namespace regex {ENV_REGEX_NS} which will be replaced with the environment namespace. Example: {ENV_REGEX_NS}/Robot/sensor will be replaced with /World/envs/env_.*/Robot/sensor.


```python
update_periodupdate_periodupdate_period::: floatfloat
```

Update period of the sensor buffers (in seconds). Defaults to 0.0 (update every step).


```python
history_lengthhistory_lengthhistory_length::: intint
```

Number of past frames to store in the sensor buffers. Defaults to 0, which means that only the current data is stored (no history).


```python
debug_visdebug_visdebug_vis::: boolbool
```

Whether to visualize the sensor. Defaults to False.


```python
offsetoffsetoffset::: OffsetCfgOffsetCfg
```

The offset pose of the sensor’s frame from the sensor’s parent frame. Defaults to identity.


```python
attach_yaw_onlyattach_yaw_onlyattach_yaw_only::: boolbool ||| NoneNone
```

Whether the rays’ starting positions and directions only track the yaw orientation. Defaults to None, which doesn’t raise a warning of deprecated usage.


This is useful for ray-casting height maps, where only yaw rotation is needed.


Deprecated since version 2.1.1: This attribute is deprecated and will be removed in the future. Please use ray_alignmentray_alignment instead. To get the same behavior as setting this parameter to True or False, set ray_alignmentray_alignment to "yaw" or “base” respectively.


```python
ray_alignmentray_alignmentray_alignment::: LiteralLiteral[[['base''base''base',,, 'yaw''yaw''yaw',,, 'world''world''world']]]
```

Specify in what frame the rays are projected onto the ground. Default is “base”.


The options are:


- `base` if the rays’ starting positions and directions track the full root position and orientation.

- `yaw` if the rays’ starting positions and directions track root position and only yaw component of the orientation. This is useful for ray-casting height maps.

- `world` if rays’ starting positions and directions are always fixed. This is useful in combination with a mapping package on the robot and querying ray-casts in a global frame.


```python
pattern_cfgpattern_cfgpattern_cfg::: PatternBaseCfgPatternBaseCfg
```

The pattern that defines the local ray starting positions and directions.


```python
max_distancemax_distancemax_distance::: floatfloat
```

Maximum distance (in meters) from the sensor to ray cast to. Defaults to 1e6.


```python
drift_rangedrift_rangedrift_range::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The range of drift (in meters) to add to the ray starting positions (xyz) in world frame. Defaults to (0.0, 0.0).


For floating base robots, this is useful for simulating drift in the robot’s pose estimation.


```python
ray_cast_drift_rangeray_cast_drift_rangeray_cast_drift_range::: dictdict[[[strstr,,, tupletuple[[[floatfloat,,, floatfloat]]]]]]
```

The range of drift (in meters) to add to the projected ray points in local projection frame. Defaults to a dictionary with zero drift for each x, y and z axis.


For floating base robots, this is useful for simulating drift in the robot’s pose estimation.


```python
visualizer_cfgvisualizer_cfgvisualizer_cfg::: VisualizationMarkersCfgVisualizationMarkersCfg
```

The configuration object for the visualization markers. Defaults to RAY_CASTER_MARKER_CFG.


> **Note** This attribute is only used when debug visualization is enabled.


```python
mesh_prim_pathsmesh_prim_pathsmesh_prim_paths::: listlist[[[strstr ||| RaycastTargetCfgRaycastTargetCfg]]]
```

The list of mesh primitive paths to ray cast against.


If an entry is a string, it is internally converted to RaycastTargetCfgRaycastTargetCfg with track_mesh_transformstrack_mesh_transforms disabled. These settings ensure backwards compatibility with the default raycaster.


```python
update_mesh_idsupdate_mesh_idsupdate_mesh_ids::: boolbool
```

Whether to update the mesh ids of the ray hits in the data container.


```python
reference_meshesreference_meshesreference_meshes::: boolbool
```

Whether to reference duplicated meshes instead of loading each one separately into memory. Defaults to True.


When enabled, the raycaster parses all meshes in all environments, but reuses references for duplicates instead of storing multiple copies. This reduces memory footprint.


## Multi-Mesh Ray-Cast Camera


```python
classclassclass isaaclab.sensors.isaaclab.sensors.isaaclab.sensors.MultiMeshRayCasterCameraMultiMeshRayCasterCameraMultiMeshRayCasterCamera[source][source][source]
```

Bases: RayCasterCameraRayCasterCamera, MultiMeshRayCasterMultiMeshRayCaster


A multi-mesh ray-casting camera sensor.


The ray-caster camera uses a set of rays to get the distances to meshes in the scene. The rays are defined in the sensor’s local coordinate frame. The sensor has the same interface as the isaaclab.sensors.Cameraisaaclab.sensors.Camera that implements the camera class through USD camera prims. However, this class provides a faster image generation. The sensor converts meshes from the list of primitive paths provided in the configuration to Warp meshes. The camera then ray-casts against these Warp meshes only.


Currently, only the following annotators are supported:


- `"distance_to_camera"`: An image containing the distance to camera optical center.

- `"distance_to_image_plane"`: An image containing distances of 3D points from camera plane along camera’s z-axis.

- `"normals"`: An image containing the local surface normal vectors at each pixel.


Attributes:


cfgcfg The configuration parameters. UNSUPPORTED_TYPESUNSUPPORTED_TYPES A set of sensor types that are not supported by the ray-caster camera. datadata Data from the sensor. devicedevice Memory device for computation. frameframe Frame number when the measurement took place. has_debug_vis_implementationhas_debug_vis_implementation Whether the sensor has a debug visualization implemented. image_shapeimage_shape A tuple containing (height, width) of the camera sensor. is_initializedis_initialized Whether the sensor is initialized. mesh_viewsmesh_views A dictionary to store mesh views for raycasting, shared across all instances. meshesmeshes A dictionary to store warp meshes for raycasting, shared across all instances. num_instancesnum_instances Number of instances of the sensor.


Methods:


__init____init__(cfg) Initializes the camera object. resetreset([env_ids]) Resets the sensor internals. set_debug_visset_debug_vis(debug_vis) Sets whether to visualize the sensor data. set_intrinsic_matricesset_intrinsic_matrices(matrices[, ...]) Set the intrinsic matrix of the camera. set_world_posesset_world_poses([positions, orientations, ...]) Set the pose of the camera w.r.t. set_world_poses_from_viewset_world_poses_from_view(eyes, targets[, ...]) Set the poses of the camera from the eye position and look-at target position.


```python
cfgcfgcfg::: MultiMeshRayCasterCameraCfgMultiMeshRayCasterCameraCfg
```

The configuration parameters.


```python
__init____init____init__((cfgcfgcfg::: MultiMeshRayCasterCameraCfgMultiMeshRayCasterCameraCfgMultiMeshRayCasterCameraCfg))[source][source][source]
```

Initializes the camera object.


**Parameters:**
 — cfg – The configuration parameters.


**Raises:**
 — ValueErrorValueError – If the provided data types are not supported by the ray-caster camera.


```python
UNSUPPORTED_TYPESUNSUPPORTED_TYPESUNSUPPORTED_TYPES::: ClassVarClassVar[[[setset[[[strstr]]]]]] === {'bounding_box_2d_loose',{'bounding_box_2d_loose', 'bounding_box_2d_loose_fast','bounding_box_2d_loose_fast', 'bounding_box_2d_tight','bounding_box_2d_tight', 'bounding_box_2d_tight_fast','bounding_box_2d_tight_fast', 'bounding_box_3d','bounding_box_3d', 'bounding_box_3d_fast','bounding_box_3d_fast', 'instance_id_segmentation','instance_id_segmentation', 'instance_id_segmentation_fast','instance_id_segmentation_fast', 'instance_segmentation','instance_segmentation', 'instance_segmentation_fast','instance_segmentation_fast', 'motion_vectors','motion_vectors', 'rgb','rgb', 'semantic_segmentation','semantic_segmentation', 'skeleton_data'}'skeleton_data'}
```

A set of sensor types that are not supported by the ray-caster camera.


```python
propertypropertyproperty datadatadata::: CameraDataCameraData
```

Data from the sensor.


This property is only updated when the user tries to access the data. This is done to avoid unnecessary computation when the sensor data is not used.


For updating the sensor when this property is accessed, you can use the following code snippet in your sensor implementation:


# update sensors if needed self._update_outdated_buffers() # return the data (where `_data` is the data for the sensor) return self._data


```python
propertypropertyproperty devicedevicedevice::: strstr
```

Memory device for computation.


```python
propertypropertyproperty frameframeframe::: torch.tensortorch.tensor
```

Frame number when the measurement took place.


```python
propertypropertyproperty has_debug_vis_implementationhas_debug_vis_implementationhas_debug_vis_implementation::: boolbool
```

Whether the sensor has a debug visualization implemented.


```python
propertypropertyproperty image_shapeimage_shapeimage_shape::: tupletuple[[[intint,,, intint]]]
```

A tuple containing (height, width) of the camera sensor.


```python
propertypropertyproperty is_initializedis_initializedis_initialized::: boolbool
```

Whether the sensor is initialized.


Returns True if the sensor is initialized, False otherwise.


```python
mesh_viewsmesh_viewsmesh_views::: ClassVarClassVar[[[dictdict[[[strstr,,, XformPrimViewXformPrimView ||| physx.ArticulationViewphysx.ArticulationView ||| physx.RigidBodyViewphysx.RigidBodyView]]]]]] === {}{}
```

A dictionary to store mesh views for raycasting, shared across all instances.


The keys correspond to the prim path for the mesh views, and values are the corresponding view objects.


```python
meshesmeshesmeshes::: ClassVarClassVar[[[dictdict[[[strstr,,, wp.Meshwp.Mesh]]]]]] === {}{}
```

A dictionary to store warp meshes for raycasting, shared across all instances.


The keys correspond to the prim path for the meshes, and values are the corresponding warp Mesh objects.


```python
propertypropertyproperty num_instancesnum_instancesnum_instances::: intint
```

Number of instances of the sensor.


This is equal to the number of sensors per environment multiplied by the number of environments.


```python
resetresetreset((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))
```

Resets the sensor internals.


**Parameters:**
 — env_ids – The sensor ids to reset. Defaults to None.


```python
set_debug_visset_debug_visset_debug_vis((debug_visdebug_visdebug_vis::: boolboolbool)) → bool→→ boolboolbool
```

Sets whether to visualize the sensor data.


**Parameters:**
 — debug_vis – Whether to visualize the sensor data.


**Returns:**
 — Whether the debug visualization was successfully set. False if the sensor does not support debug visualization.


```python
set_intrinsic_matricesset_intrinsic_matricesset_intrinsic_matrices((matricesmatricesmatrices::: torch.Tensortorch.Tensortorch.Tensor, focal_lengthfocal_lengthfocal_length::: floatfloatfloat === 1.01.01.0, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))
```

Set the intrinsic matrix of the camera.


**Parameters:**
 — matrices – The intrinsic matrices for the camera. Shape is (N, 3, 3). focal_length – Focal length to use when computing aperture values (in cm). Defaults to 1.0. env_ids – A sensor ids to manipulate. Defaults to None, which means all sensor indices.


```python
set_world_posesset_world_posesset_world_poses((positionspositionspositions::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone, orientationsorientationsorientations::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone, conventionconventionconvention::: Literal['opengl', 'ros', 'world']LiteralLiteral[[['opengl''opengl''opengl',,, 'ros''ros''ros',,, 'world''world''world']]] === 'ros''ros''ros'))
```

Set the pose of the camera w.r.t. the world frame using specified convention.


Since different fields use different conventions for camera orientations, the method allows users to set the camera poses in the specified convention. Possible conventions are:


- `"opengl"` - forward axis: -Z - up axis +Y - Offset is applied in the OpenGL (Usd.Camera) convention

- `"ros"` - forward axis: +Z - up axis -Y - Offset is applied in the ROS convention

- `"world"` - forward axis: +X - up axis +Z - Offset is applied in the World Frame convention


See isaaclab.utils.maths.convert_camera_frame_orientation_convention() for more details on the conventions.


**Parameters:**
 — positions – The cartesian coordinates (in meters). Shape is (N, 3). Defaults to None, in which case the camera position in not changed. orientations – The quaternion orientation in (w, x, y, z). Shape is (N, 4). Defaults to None, in which case the camera orientation in not changed. env_ids – A sensor ids to manipulate. Defaults to None, which means all sensor indices. convention – The convention in which the poses are fed. Defaults to “ros”.


**Raises:**
 — RuntimeErrorRuntimeError – If the camera prim is not set. Need to call initialize() method first.


```python
set_world_poses_from_viewset_world_poses_from_viewset_world_poses_from_view((eyeseyeseyes::: torch.Tensortorch.Tensortorch.Tensor, targetstargetstargets::: torch.Tensortorch.Tensortorch.Tensor, env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))
```

Set the poses of the camera from the eye position and look-at target position.


**Parameters:**
 — eyes – The positions of the camera’s eye. Shape is N, 3). targets – The target locations to look at. Shape is (N, 3). env_ids – A sensor ids to manipulate. Defaults to None, which means all sensor indices.


**Raises:**
 — RuntimeErrorRuntimeError – If the camera prim is not set. Need to call initialize() method first. NotImplementedErrorNotImplementedError – If the stage up-axis is not “Y” or “Z”.


```python
classclassclass isaaclab.sensors.isaaclab.sensors.isaaclab.sensors.MultiMeshRayCasterCameraCfgMultiMeshRayCasterCameraCfgMultiMeshRayCasterCameraCfg[source][source][source]
```

Bases: RayCasterCameraCfgRayCasterCameraCfg, MultiMeshRayCasterCfgMultiMeshRayCasterCfg


Configuration for the multi-mesh ray-cast camera sensor.


Attributes:


prim_pathprim_path Prim path (or expression) to the sensor. update_periodupdate_period Update period of the sensor buffers (in seconds). history_lengthhistory_length Number of past frames to store in the sensor buffers. debug_visdebug_vis Whether to visualize the sensor. mesh_prim_pathsmesh_prim_paths The list of mesh primitive paths to ray cast against. offsetoffset The offset pose of the sensor's frame from the sensor's parent frame. attach_yaw_onlyattach_yaw_only Whether the rays' starting positions and directions only track the yaw orientation. ray_alignmentray_alignment Specify in what frame the rays are projected onto the ground. pattern_cfgpattern_cfg The pattern that defines the local ray starting positions and directions in a pinhole camera pattern. max_distancemax_distance Maximum distance (in meters) from the sensor to ray cast to. drift_rangedrift_range The range of drift (in meters) to add to the ray starting positions (xyz) in world frame. ray_cast_drift_rangeray_cast_drift_range The range of drift (in meters) to add to the projected ray points in local projection frame. visualizer_cfgvisualizer_cfg The configuration object for the visualization markers. update_mesh_idsupdate_mesh_ids Whether to update the mesh ids of the ray hits in the data container. reference_meshesreference_meshes Whether to reference duplicated meshes instead of loading each one separately into memory. data_typesdata_types List of sensor names/types to enable for the camera. depth_clipping_behaviordepth_clipping_behavior Clipping behavior for the camera for values exceed the maximum value.


```python
prim_pathprim_pathprim_path::: strstr
```

Prim path (or expression) to the sensor.


> **Note** The expression can contain the environment namespace regex {ENV_REGEX_NS} which will be replaced with the environment namespace. Example: {ENV_REGEX_NS}/Robot/sensor will be replaced with /World/envs/env_.*/Robot/sensor.


```python
update_periodupdate_periodupdate_period::: floatfloat
```

Update period of the sensor buffers (in seconds). Defaults to 0.0 (update every step).


```python
history_lengthhistory_lengthhistory_length::: intint
```

Number of past frames to store in the sensor buffers. Defaults to 0, which means that only the current data is stored (no history).


```python
debug_visdebug_visdebug_vis::: boolbool
```

Whether to visualize the sensor. Defaults to False.


```python
mesh_prim_pathsmesh_prim_pathsmesh_prim_paths::: listlist[[[strstr]]]
```

The list of mesh primitive paths to ray cast against.


If an entry is a string, it is internally converted to RaycastTargetCfg with track_mesh_transforms disabled. These settings ensure backwards compatibility with the default raycaster.


```python
offsetoffsetoffset::: OffsetCfgOffsetCfg
```

The offset pose of the sensor’s frame from the sensor’s parent frame. Defaults to identity.


```python
attach_yaw_onlyattach_yaw_onlyattach_yaw_only::: boolbool ||| NoneNone
```

Whether the rays’ starting positions and directions only track the yaw orientation. Defaults to None, which doesn’t raise a warning of deprecated usage.


This is useful for ray-casting height maps, where only yaw rotation is needed.


Deprecated since version 2.1.1: This attribute is deprecated and will be removed in the future. Please use ray_alignmentray_alignment instead. To get the same behavior as setting this parameter to True or False, set ray_alignmentray_alignment to "yaw" or “base” respectively.


```python
ray_alignmentray_alignmentray_alignment::: LiteralLiteral[[['base''base''base',,, 'yaw''yaw''yaw',,, 'world''world''world']]]
```

Specify in what frame the rays are projected onto the ground. Default is “base”.


The options are:


- `base` if the rays’ starting positions and directions track the full root position and orientation.

- `yaw` if the rays’ starting positions and directions track root position and only yaw component of the orientation. This is useful for ray-casting height maps.

- `world` if rays’ starting positions and directions are always fixed. This is useful in combination with a mapping package on the robot and querying ray-casts in a global frame.


```python
pattern_cfgpattern_cfgpattern_cfg::: PinholeCameraPatternCfgPinholeCameraPatternCfg
```

The pattern that defines the local ray starting positions and directions in a pinhole camera pattern.


```python
max_distancemax_distancemax_distance::: floatfloat
```

Maximum distance (in meters) from the sensor to ray cast to. Defaults to 1e6.


```python
drift_rangedrift_rangedrift_range::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The range of drift (in meters) to add to the ray starting positions (xyz) in world frame. Defaults to (0.0, 0.0).


For floating base robots, this is useful for simulating drift in the robot’s pose estimation.


```python
ray_cast_drift_rangeray_cast_drift_rangeray_cast_drift_range::: dictdict[[[strstr,,, tupletuple[[[floatfloat,,, floatfloat]]]]]]
```

The range of drift (in meters) to add to the projected ray points in local projection frame. Defaults to a dictionary with zero drift for each x, y and z axis.


For floating base robots, this is useful for simulating drift in the robot’s pose estimation.


```python
visualizer_cfgvisualizer_cfgvisualizer_cfg::: VisualizationMarkersCfgVisualizationMarkersCfg
```

The configuration object for the visualization markers. Defaults to RAY_CASTER_MARKER_CFG.


> **Note** This attribute is only used when debug visualization is enabled.


```python
update_mesh_idsupdate_mesh_idsupdate_mesh_ids::: boolbool
```

Whether to update the mesh ids of the ray hits in the data container.


```python
reference_meshesreference_meshesreference_meshes::: boolbool
```

Whether to reference duplicated meshes instead of loading each one separately into memory. Defaults to True.


When enabled, the raycaster parses all meshes in all environments, but reuses references for duplicates instead of storing multiple copies. This reduces memory footprint.


```python
data_typesdata_typesdata_types::: listlist[[[strstr]]]
```

List of sensor names/types to enable for the camera. Defaults to [“distance_to_image_plane”].


```python
depth_clipping_behaviordepth_clipping_behaviordepth_clipping_behavior::: LiteralLiteral[[['max''max''max',,, 'zero''zero''zero',,, 'none''none''none']]]
```

Clipping behavior for the camera for values exceed the maximum value. Defaults to “none”.


- `"max"`: Values are clipped to the maximum value.

- `"zero"`: Values are clipped to zero.

- `"none`: No clipping is applied. Values will be returned as `inf` for `distance_to_camera` and `nan` for `distance_to_image_plane` data type.


## Inertia Measurement Unit


```python
classclassclass isaaclab.sensors.isaaclab.sensors.isaaclab.sensors.ImuImuImu[source][source][source]
```

Bases: SensorBaseSensorBase


The Inertia Measurement Unit (IMU) sensor.


The sensor can be attached to any prim path with a rigid ancestor in its tree and produces body-frame linear acceleration and angular velocity, along with world-frame pose and body-frame linear and angular accelerations/velocities.


If the provided path is not a rigid body, the closest rigid-body ancestor is used for simulation queries. The fixed transform from that ancestor to the target prim is computed once during initialization and composed with the configured sensor offset.


> **Note** We are computing the accelerations using numerical differentiation from the velocities. Consequently, the IMU sensor accuracy depends on the chosen phsyx timestep. For a sufficient accuracy, we recommend to keep the timestep at least as 200Hz.


> **Note** The user can configure the sensor offset in the configuration file. The offset is applied relative to the rigid source prim. If the target prim is not a rigid body, the offset is composed with the fixed transform from the rigid ancestor to the target prim. The offset is applied in the body frame of the rigid source prim. The offset is defined as a position vector and a quaternion rotation, which are applied in the order: position, then rotation. The position is applied as a translation in the body frame of the rigid source prim, and the rotation is applied as a rotation in the body frame of the rigid source prim.


Attributes:


cfgcfg The configuration parameters. datadata Data from the sensor. num_instancesnum_instances Number of instances of the sensor. devicedevice Memory device for computation. has_debug_vis_implementationhas_debug_vis_implementation Whether the sensor has a debug visualization implemented. is_initializedis_initialized Whether the sensor is initialized.


Methods:


__init____init__(cfg) Initializes the Imu sensor. resetreset([env_ids]) Resets the sensor internals. set_debug_visset_debug_vis(debug_vis) Sets whether to visualize the sensor data.


```python
cfgcfgcfg::: ImuCfgImuCfg
```

The configuration parameters.


```python
__init____init____init__((cfgcfgcfg::: ImuCfgImuCfgImuCfg))[source][source][source]
```

Initializes the Imu sensor.


**Parameters:**
 — cfg – The configuration parameters.


```python
propertypropertyproperty datadatadata::: ImuDataImuData
```

Data from the sensor.


This property is only updated when the user tries to access the data. This is done to avoid unnecessary computation when the sensor data is not used.


For updating the sensor when this property is accessed, you can use the following code snippet in your sensor implementation:


# update sensors if needed self._update_outdated_buffers() # return the data (where `_data` is the data for the sensor) return self._data


```python
propertypropertyproperty num_instancesnum_instancesnum_instances::: intint
```

Number of instances of the sensor.


This is equal to the number of sensors per environment multiplied by the number of environments.


```python
resetresetreset((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Resets the sensor internals.


**Parameters:**
 — env_ids – The sensor ids to reset. Defaults to None.


```python
propertypropertyproperty devicedevicedevice::: strstr
```

Memory device for computation.


```python
propertypropertyproperty has_debug_vis_implementationhas_debug_vis_implementationhas_debug_vis_implementation::: boolbool
```

Whether the sensor has a debug visualization implemented.


```python
propertypropertyproperty is_initializedis_initializedis_initialized::: boolbool
```

Whether the sensor is initialized.


Returns True if the sensor is initialized, False otherwise.


```python
set_debug_visset_debug_visset_debug_vis((debug_visdebug_visdebug_vis::: boolboolbool)) → bool→→ boolboolbool
```

Sets whether to visualize the sensor data.


**Parameters:**
 — debug_vis – Whether to visualize the sensor data.


**Returns:**
 — Whether the debug visualization was successfully set. False if the sensor does not support debug visualization.


```python
classclassclass isaaclab.sensors.isaaclab.sensors.isaaclab.sensors.ImuCfgImuCfgImuCfg[source][source][source]
```

Bases: SensorBaseCfgSensorBaseCfg


Configuration for an Inertial Measurement Unit (IMU) sensor.


Classes:


OffsetCfgOffsetCfg The offset pose of the sensor's frame from the sensor's parent frame.


Attributes:


prim_pathprim_path Prim path (or expression) to the sensor. update_periodupdate_period Update period of the sensor buffers (in seconds). history_lengthhistory_length Number of past frames to store in the sensor buffers. debug_visdebug_vis Whether to visualize the sensor. offsetoffset The offset pose of the sensor's frame from the sensor's parent frame. visualizer_cfgvisualizer_cfg The configuration object for the visualization markers. gravity_biasgravity_bias The linear acceleration bias applied to the linear acceleration in the world frame (x,y,z).


```python
classclassclass OffsetCfgOffsetCfgOffsetCfg[source][source][source]
```

Bases: objectobject


The offset pose of the sensor’s frame from the sensor’s parent frame.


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
prim_pathprim_pathprim_path::: strstr
```

Prim path (or expression) to the sensor.


> **Note** The expression can contain the environment namespace regex {ENV_REGEX_NS} which will be replaced with the environment namespace. Example: {ENV_REGEX_NS}/Robot/sensor will be replaced with /World/envs/env_.*/Robot/sensor.


```python
update_periodupdate_periodupdate_period::: floatfloat
```

Update period of the sensor buffers (in seconds). Defaults to 0.0 (update every step).


```python
history_lengthhistory_lengthhistory_length::: intint
```

Number of past frames to store in the sensor buffers. Defaults to 0, which means that only the current data is stored (no history).


```python
debug_visdebug_visdebug_vis::: boolbool
```

Whether to visualize the sensor. Defaults to False.


```python
offsetoffsetoffset::: OffsetCfgOffsetCfg
```

The offset pose of the sensor’s frame from the sensor’s parent frame. Defaults to identity.


```python
visualizer_cfgvisualizer_cfgvisualizer_cfg::: VisualizationMarkersCfgVisualizationMarkersCfg
```

The configuration object for the visualization markers. Defaults to RED_ARROW_X_MARKER_CFG.


This attribute is only used when debug visualization is enabled.


```python
gravity_biasgravity_biasgravity_bias::: tupletuple[[[floatfloat,,, floatfloat,,, floatfloat]]]
```

The linear acceleration bias applied to the linear acceleration in the world frame (x,y,z).


Imu sensors typically output a positive gravity acceleration in opposition to the direction of gravity. This config parameter allows users to subtract that bias if set to (0.,0.,0.). By default this is set to (0.0,0.0,9.81) which results in a positive acceleration reading in the world Z.


