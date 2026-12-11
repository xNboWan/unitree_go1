# isaaclab.sensors.patterns


# isaaclab.sensors.patterns


Sub-module for ray-casting patterns used by the ray-caster.


Classes


| PatternBaseCfgPatternBaseCfg | Base configuration for a pattern. |

|---|---|

| GridPatternCfgGridPatternCfg | Configuration for the grid pattern for ray-casting. |

| PinholeCameraPatternCfgPinholeCameraPatternCfg | Configuration for a pinhole camera depth image pattern for ray-casting. |

| BpearlPatternCfgBpearlPatternCfg | Configuration for the Bpearl pattern for ray-casting. |


## Pattern Base


```python
classclassclass isaaclab.sensors.patterns.isaaclab.sensors.patterns.isaaclab.sensors.patterns.PatternBaseCfgPatternBaseCfgPatternBaseCfg[source][source][source]
```

Base configuration for a pattern.


Attributes:


funcfunc Function to generate the pattern.


```python
funcfuncfunc::: CallableCallable[[[[[[PatternBaseCfgPatternBaseCfg,,, strstr]]],,, tupletuple[[[torch.Tensortorch.Tensor,,, torch.Tensortorch.Tensor]]]]]]
```

Function to generate the pattern.


The function should take in the configuration and the device name as arguments. It should return the pattern’s starting positions and directions as a tuple of torch.Tensor.


## Grid Pattern


```python
isaaclab.sensors.patterns.isaaclab.sensors.patterns.isaaclab.sensors.patterns.grid_patterngrid_patterngrid_pattern((cfgcfgcfg::: patterns_cfg.GridPatternCfgpatterns_cfg.GridPatternCfgpatterns_cfg.GridPatternCfg, devicedevicedevice::: strstrstr)) → tuple[torch.Tensor, torch.Tensor]→→ tuple[torch.Tensor, torch.Tensor]tupletuple[[[torch.Tensortorch.Tensor,,, torch.Tensortorch.Tensor]]][source][source][source]
```

A regular grid pattern for ray casting.


The grid pattern is made from rays that are parallel to each other. They span a 2D grid in the sensor’s local coordinates from (-length/2, -width/2) to (length/2, width/2), which is defined by the size = (length, width) and resolution parameters in the config.


**Parameters:**
 — cfg – The configuration instance for the pattern. device – The device to create the pattern on.


**Returns:**
 — The starting positions and directions of the rays.


**Raises:**
 — ValueErrorValueError – If the ordering is not “xy” or “yx”. ValueErrorValueError – If the resolution is less than or equal to 0.


```python
classclassclass isaaclab.sensors.patterns.isaaclab.sensors.patterns.isaaclab.sensors.patterns.GridPatternCfgGridPatternCfgGridPatternCfg[source][source][source]
```

Configuration for the grid pattern for ray-casting.


Defines a 2D grid of rays in the coordinates of the sensor.


> **Attention** The points are ordered based on the orderingordering attribute.


Attributes:


resolutionresolution Grid resolution (in meters). sizesize Grid size (length, width) (in meters). directiondirection Ray direction. orderingordering Specifies the ordering of points in the generated grid.


```python
resolutionresolutionresolution::: floatfloat
```

Grid resolution (in meters).


```python
sizesizesize::: tupletuple[[[floatfloat,,, floatfloat]]]
```

Grid size (length, width) (in meters).


```python
directiondirectiondirection::: tupletuple[[[floatfloat,,, floatfloat,,, floatfloat]]]
```

Ray direction. Defaults to (0.0, 0.0, -1.0).


```python
orderingorderingordering::: LiteralLiteral[[['xy''xy''xy',,, 'yx''yx''yx']]]
```

Specifies the ordering of points in the generated grid. Defaults to "xy".


Consider a grid pattern with points at \((x, y)\) where \(x\) and \(y\) are the grid indices. The ordering of the points can be specified as “xy” or “yx”. This determines the inner and outer loop order when iterating over the grid points.


- If “xy” is selected, the points are ordered with inner loop over “x” and outer loop over “y”.

- If “yx” is selected, the points are ordered with inner loop over “y” and outer loop over “x”.


For example, the grid pattern points with \(X = (0, 1, 2)\) and \(Y = (3, 4)\):


- “xy” ordering: \([(0, 3), (1, 3), (2, 3), (1, 4), (2, 4), (2, 4)]\)

- “yx” ordering: \([(0, 3), (0, 4), (1, 3), (1, 4), (2, 3), (2, 4)]\)


## Pinhole Camera Pattern


```python
isaaclab.sensors.patterns.isaaclab.sensors.patterns.isaaclab.sensors.patterns.pinhole_camera_patternpinhole_camera_patternpinhole_camera_pattern((cfgcfgcfg::: patterns_cfg.PinholeCameraPatternCfgpatterns_cfg.PinholeCameraPatternCfgpatterns_cfg.PinholeCameraPatternCfg, intrinsic_matricesintrinsic_matricesintrinsic_matrices::: torch.Tensortorch.Tensortorch.Tensor, devicedevicedevice::: strstrstr)) → tuple[torch.Tensor, torch.Tensor]→→ tuple[torch.Tensor, torch.Tensor]tupletuple[[[torch.Tensortorch.Tensor,,, torch.Tensortorch.Tensor]]][source][source][source]
```

The image pattern for ray casting.


> **Caution** This function does not follow the standard pattern interface. It requires the intrinsic matrices of the cameras to be passed in. This is because we want to be able to randomize the intrinsic matrices of the cameras, which is not possible with the standard pattern interface.


**Parameters:**
 — cfg – The configuration instance for the pattern. intrinsic_matrices – The intrinsic matrices of the cameras. Shape is (N, 3, 3). device – The device to create the pattern on.


**Returns:**
 — The starting positions and directions of the rays. The shape of the tensors are (N, H * W, 3) and (N, H * W, 3) respectively.


```python
classclassclass isaaclab.sensors.patterns.isaaclab.sensors.patterns.isaaclab.sensors.patterns.PinholeCameraPatternCfgPinholeCameraPatternCfgPinholeCameraPatternCfg[source][source][source]
```

Configuration for a pinhole camera depth image pattern for ray-casting.


> **Caution** Focal length as well as the aperture sizes and offsets are set as a tenth of the world unit. In our case, the world unit is meters, so all of these values are in cm. For more information, please check: https://docs.omniverse.nvidia.com/materials-and-rendering/latest/cameras.htmlhttps://docs.omniverse.nvidia.com/materials-and-rendering/latest/cameras.html


Attributes:


focal_lengthfocal_length Perspective focal length (in cm). horizontal_aperturehorizontal_aperture Horizontal aperture (in cm). vertical_aperturevertical_aperture Vertical aperture (in cm). horizontal_aperture_offsethorizontal_aperture_offset Offsets Resolution/Film gate horizontally. vertical_aperture_offsetvertical_aperture_offset Offsets Resolution/Film gate vertically. widthwidth Width of the image (in pixels). heightheight Height of the image (in pixels).


Methods:


from_intrinsic_matrixfrom_intrinsic_matrix(intrinsic_matrix, ...) Create a PinholeCameraPatternCfgPinholeCameraPatternCfg class instance from an intrinsic matrix.


```python
focal_lengthfocal_lengthfocal_length::: floatfloat
```

Perspective focal length (in cm). Defaults to 24.0cm.


Longer lens lengths narrower FOV, shorter lens lengths wider FOV.


```python
horizontal_aperturehorizontal_aperturehorizontal_aperture::: floatfloat
```

Horizontal aperture (in cm). Defaults to 20.955 cm.


Emulates sensor/film width on a camera.


> **Note** The default value is the horizontal aperture of a 35 mm spherical projector.


```python
vertical_aperturevertical_aperturevertical_aperture::: floatfloat ||| NoneNone
```

Vertical aperture (in cm). Defaults to None.


Emulates sensor/film height on a camera. If None, then the vertical aperture is calculated based on the horizontal aperture and the aspect ratio of the image to maintain squared pixels. In this case, the vertical aperture is calculated as:


$$
\[\text{vertical aperture} = \text{horizontal aperture} \times \frac{\text{height}}{\text{width}}\]
$$


```python
horizontal_aperture_offsethorizontal_aperture_offsethorizontal_aperture_offset::: floatfloat
```

Offsets Resolution/Film gate horizontally. Defaults to 0.0.


```python
vertical_aperture_offsetvertical_aperture_offsetvertical_aperture_offset::: floatfloat
```

Offsets Resolution/Film gate vertically. Defaults to 0.0.


```python
widthwidthwidth::: intint
```

Width of the image (in pixels).


```python
heightheightheight::: intint
```

Height of the image (in pixels).


```python
classmethodclassmethodclassmethod from_intrinsic_matrixfrom_intrinsic_matrixfrom_intrinsic_matrix((intrinsic_matrixintrinsic_matrixintrinsic_matrix::: list[float]listlist[[[floatfloat]]], widthwidthwidth::: intintint, heightheightheight::: intintint, focal_lengthfocal_lengthfocal_length::: floatfloatfloat === 24.024.024.0)) → PinholeCameraPatternCfg→→ PinholeCameraPatternCfgPinholeCameraPatternCfgPinholeCameraPatternCfg[source][source][source]
```

Create a PinholeCameraPatternCfgPinholeCameraPatternCfg class instance from an intrinsic matrix.


The intrinsic matrix is a 3x3 matrix that defines the mapping between the 3D world coordinates and the 2D image. The matrix is defined as:


$$
\[\begin{split}I_{cam} = \begin{bmatrix}
f_x & 0 & c_x \\
0 & f_y & c_y \\
0 & 0 & 1
\end{bmatrix},\end{split}\]
$$

where \(f_x\) and \(f_y\) are the focal length along x and y direction, while \(c_x\) and \(c_y\) are the principle point offsets along x and y direction, respectively.


**Parameters:**
 — intrinsic_matrix – Intrinsic matrix of the camera in row-major format. The matrix is defined as [f_x, 0, c_x, 0, f_y, c_y, 0, 0, 1]. Shape is (9,). width – Width of the image (in pixels). height – Height of the image (in pixels). focal_length – Focal length of the camera (in cm). Defaults to 24.0 cm.


**Returns:**
 — An instance of the PinholeCameraPatternCfgPinholeCameraPatternCfg class.


## RS-Bpearl Pattern


```python
isaaclab.sensors.patterns.isaaclab.sensors.patterns.isaaclab.sensors.patterns.bpearl_patternbpearl_patternbpearl_pattern((cfgcfgcfg::: patterns_cfg.BpearlPatternCfgpatterns_cfg.BpearlPatternCfgpatterns_cfg.BpearlPatternCfg, devicedevicedevice::: strstrstr)) → tuple[torch.Tensor, torch.Tensor]→→ tuple[torch.Tensor, torch.Tensor]tupletuple[[[torch.Tensortorch.Tensor,,, torch.Tensortorch.Tensor]]][source][source][source]
```

The RS-Bpearl pattern for ray casting.


The Robosense RS-BpearlRobosense RS-Bpearl is a short-range LiDAR that has a 360 degrees x 90 degrees super wide field of view. It is designed for near-field blind-spots detection.


**Parameters:**
 — cfg – The configuration instance for the pattern. device – The device to create the pattern on.


**Returns:**
 — The starting positions and directions of the rays.


```python
classclassclass isaaclab.sensors.patterns.isaaclab.sensors.patterns.isaaclab.sensors.patterns.BpearlPatternCfgBpearlPatternCfgBpearlPatternCfg[source][source][source]
```

Configuration for the Bpearl pattern for ray-casting.


Attributes:


horizontal_fovhorizontal_fov Horizontal field of view (in degrees). horizontal_reshorizontal_res Horizontal resolution (in degrees). vertical_ray_anglesvertical_ray_angles Vertical ray angles (in degrees).


```python
horizontal_fovhorizontal_fovhorizontal_fov::: floatfloat
```

Horizontal field of view (in degrees). Defaults to 360.0.


```python
horizontal_reshorizontal_reshorizontal_res::: floatfloat
```

Horizontal resolution (in degrees). Defaults to 10.0.


```python
vertical_ray_anglesvertical_ray_anglesvertical_ray_angles::: SequenceSequence[[[floatfloat]]]
```

Vertical ray angles (in degrees). Defaults to a list of 32 angles.


> **Note** We manually set the vertical ray angles to match the Bpearl sensor. The ray-angles are not evenly spaced.


## LiDAR Pattern


```python
isaaclab.sensors.patterns.isaaclab.sensors.patterns.isaaclab.sensors.patterns.lidar_patternlidar_patternlidar_pattern((cfgcfgcfg::: patterns_cfg.LidarPatternCfgpatterns_cfg.LidarPatternCfgpatterns_cfg.LidarPatternCfg, devicedevicedevice::: strstrstr)) → tuple[torch.Tensor, torch.Tensor]→→ tuple[torch.Tensor, torch.Tensor]tupletuple[[[torch.Tensortorch.Tensor,,, torch.Tensortorch.Tensor]]][source][source][source]
```

Lidar sensor pattern for ray casting.


**Parameters:**
 — cfg – The configuration instance for the pattern. device – The device to create the pattern on.


**Returns:**
 — The starting positions and directions of the rays.


```python
classclassclass isaaclab.sensors.patterns.isaaclab.sensors.patterns.isaaclab.sensors.patterns.LidarPatternCfgLidarPatternCfgLidarPatternCfg[source][source][source]
```

Configuration for the LiDAR pattern for ray-casting.


Attributes:


channelschannels Number of Channels (Beams). vertical_fov_rangevertical_fov_range Vertical field of view range in degrees. horizontal_fov_rangehorizontal_fov_range Horizontal field of view range in degrees. horizontal_reshorizontal_res Horizontal resolution (in degrees).


```python
channelschannelschannels::: intint
```

Number of Channels (Beams). Determines the vertical resolution of the LiDAR sensor.


```python
vertical_fov_rangevertical_fov_rangevertical_fov_range::: tupletuple[[[floatfloat,,, floatfloat]]]
```

Vertical field of view range in degrees.


```python
horizontal_fov_rangehorizontal_fov_rangehorizontal_fov_range::: tupletuple[[[floatfloat,,, floatfloat]]]
```

Horizontal field of view range in degrees.


```python
horizontal_reshorizontal_reshorizontal_res::: floatfloat
```

Horizontal resolution (in degrees).


