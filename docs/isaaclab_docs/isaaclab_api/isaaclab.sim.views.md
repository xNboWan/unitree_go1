# isaaclab.sim.views


# isaaclab.sim.views


Views for manipulating USD prims.


Classes


| XformPrimViewXformPrimView | Optimized batched interface for reading and writing transforms of multiple USD prims. |

|---|---|


## XForm Prim View


```python
classclassclass isaaclab.sim.views.isaaclab.sim.views.isaaclab.sim.views.XformPrimViewXformPrimViewXformPrimView[source][source][source]
```

Bases: objectobject


Optimized batched interface for reading and writing transforms of multiple USD prims.


This class provides efficient batch operations for getting and setting poses (position and orientation) of multiple prims at once using torch tensors. It is designed for scenarios where you need to manipulate many prims simultaneously, such as in multi-agent simulations or large-scale procedural generation.


The class supports both world-space and local-space pose operations:


- **World poses**: Positions and orientations in the global world frame

- **Local poses**: Positions and orientations relative to each prim’s parent


When Fabric is enabled, the class leverages NVIDIA’s Fabric API for GPU-accelerated batch operations:


- Uses omni:fabric:worldMatrix and omni:fabric:localMatrix attributes for all Boundable prims

- Performs batch matrix decomposition/composition using Warp kernels on GPU

- Achieves performance comparable to Isaac Sim’s XFormPrim implementation

- Works for both physics-enabled and non-physics prims (cameras, meshes, etc.). Note: renderers typically consume USD-authored camera transforms.


> **Warning** Fabric requires CUDA: Fabric is only supported with on CUDA devices. Warp’s CPU backend for fabric-array writes has known issues, so attempting to use Fabric with CPU device (device="cpu") will raise a ValueError at initialization.


> **Note** Fabric Support: When Fabric is enabled, this view ensures prims have the required Fabric hierarchy attributes (omni:fabric:localMatrix and omni:fabric:worldMatrix). On first Fabric read, USD-authored transforms initialize Fabric state. Fabric writes can optionally be mirrored back to USD via sync_usd_on_fabric_write. For more information, see the Fabric Hierarchy documentationFabric Hierarchy documentation.


> **Note** Performance Considerations: Tensor operations are performed on the specified device (CPU/CUDA) USD write operations use Sdf.ChangeBlock for batched updates Fabric operations use GPU-accelerated Warp kernels for maximum performance For maximum performance, minimize get/set operations within tight loops


> **Note** Transform Requirements: All prims in the view must be Xformable and have standardized transform operations: [translate, orient, scale]. Non-standard prims will raise a ValueError during initialization if validate_xform_ops is True. Please use the function isaaclab.sim.utils.standardize_xform_ops() to prepare prims before using this view.


> **Warning** This class operates at the USD default time code. Any animation or time-sampled data will not be affected by write operations. For animated transforms, you need to handle time-sampled keyframes separately.


Methods:


__init____init__(prim_path[, device, ...]) Initialize the view with matching prims. set_world_posesset_world_poses([positions, orientations, ...]) Set world-space poses for prims in the view. set_local_posesset_local_poses([translations, ...]) Set local-space poses for prims in the view. set_scalesset_scales(scales[, indices]) Set scales for prims in the view. set_visibilityset_visibility(visibility[, indices]) Set visibility for prims in the view. get_world_posesget_world_poses([indices]) Get world-space poses for prims in the view. get_local_posesget_local_poses([indices]) Get local-space poses for prims in the view. get_scalesget_scales([indices]) Get scales for prims in the view. get_visibilityget_visibility([indices]) Get visibility for prims in the view.


Attributes:


countcount Number of prims in this view. devicedevice Device where tensors are allocated (cpu or cuda). primsprims List of USD prims being managed by this view. prim_pathsprim_paths List of prim paths (as strings) for all prims being managed by this view.


```python
__init____init____init__((prim_pathprim_pathprim_path::: strstrstr, devicedevicedevice::: strstrstr === 'cpu''cpu''cpu', validate_xform_opsvalidate_xform_opsvalidate_xform_ops::: boolboolbool === TrueTrueTrue, sync_usd_on_fabric_writesync_usd_on_fabric_writesync_usd_on_fabric_write::: boolboolbool === FalseFalseFalse, stagestagestage::: Usd.Stage | NoneUsd.StageUsd.Stage ||| NoneNone === NoneNoneNone))[source][source][source]
```

Initialize the view with matching prims.


This method searches the USD stage for all prims matching the provided path pattern, validates that they are Xformable with standard transform operations, and stores references for efficient batch operations.


We generally recommend to validate the xform operations, as it ensures that the prims are in a consistent state and have the standard transform operations (translate, orient, scale in that order). However, if you are sure that the prims are in a consistent state, you can set this to False to improve performance. This can save around 45-50% of the time taken to initialize the view.


**Parameters:**
 — prim_path – USD prim path pattern to match prims. Supports wildcards (*) and regex patterns (e.g., "/World/Env_.*/Robot"). See isaaclab.sim.utils.find_matching_prims() for pattern syntax. device – Device to place the tensors on. Can be "cpu" or CUDA devices like "cuda:0". Defaults to "cpu". validate_xform_ops – Whether to validate that the prims have standard xform operations. Defaults to True. sync_usd_on_fabric_write – Whether to mirror Fabric transform writes back to USD. When True, transform updates are synchronized to USD so that USD data readers (e.g., rendering cameras) can observe these changes. Defaults to False for better performance. stage – USD stage to search for prims. Defaults to None, in which case the current active stage from the simulation context is used.


**Raises:**
 — ValueErrorValueError – If any matched prim is not Xformable or doesn’t have standardized transform operations (translate, orient, scale in that order).


```python
propertypropertyproperty countcountcount::: intint
```

Number of prims in this view.


```python
propertypropertyproperty devicedevicedevice::: strstr
```

Device where tensors are allocated (cpu or cuda).


```python
propertypropertyproperty primsprimsprims::: listlist[[[pxr.Usd.Primpxr.Usd.Prim]]]
```

List of USD prims being managed by this view.


```python
propertypropertyproperty prim_pathsprim_pathsprim_paths::: listlist[[[strstr]]]
```

List of prim paths (as strings) for all prims being managed by this view.


This property converts each prim to its path string representation. The conversion is performed lazily on first access and cached for subsequent accesses.


> **Note** For most use cases, prefer using primsprims directly as it provides direct access to the USD prim objects without the conversion overhead. This property is mainly useful for logging, debugging, or when string paths are explicitly required.


```python
set_world_posesset_world_posesset_world_poses((positionspositionspositions::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone, orientationsorientationsorientations::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone, indicesindicesindices::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set world-space poses for prims in the view.


This method sets the position and/or orientation of each prim in world space.


- When Fabric is enabled, the function writes directly to Fabric’s `omni:fabric:worldMatrix` attribute using GPU-accelerated batch operations.

- When Fabric is disabled, the function converts to local space and writes to USD’s `xformOp:translate` and `xformOp:orient` attributes.


**Parameters:**
 — positions – World-space positions as a tensor of shape (M, 3) where M is the number of prims to set (either all prims if indices is None, or the number of indices provided). Defaults to None, in which case positions are not modified. orientations – World-space orientations as quaternions (w, x, y, z) with shape (M, 4). Defaults to None, in which case orientations are not modified. indices – Indices of prims to set poses for. Defaults to None, in which case poses are set for all prims in the view.


**Raises:**
 — ValueErrorValueError – If positions shape is not (M, 3) or orientations shape is not (M, 4). ValueErrorValueError – If the number of poses doesn’t match the number of indices provided.


```python
set_local_posesset_local_posesset_local_poses((translationstranslationstranslations::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone, orientationsorientationsorientations::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone, indicesindicesindices::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set local-space poses for prims in the view.


This method sets the position and/or orientation of each prim in local space (relative to their parent prims).


The function writes directly to USD’s xformOp:translate and xformOp:orient attributes.


> **Note** Even in Fabric mode, local pose operations use USD. This behavior is based on Isaac Sim’s design where Fabric is only used for world pose operations. Rationale: Local pose writes need correct parent-child hierarchy relationships USD maintains these relationships correctly and efficiently Fabric is optimized for world pose operations, not local hierarchies


**Parameters:**
 — translations – Local-space translations as a tensor of shape (M, 3) where M is the number of prims to set (either all prims if indices is None, or the number of indices provided). Defaults to None, in which case translations are not modified. orientations – Local-space orientations as quaternions (w, x, y, z) with shape (M, 4). Defaults to None, in which case orientations are not modified. indices – Indices of prims to set poses for. Defaults to None, in which case poses are set for all prims in the view.


**Raises:**
 — ValueErrorValueError – If translations shape is not (M, 3) or orientations shape is not (M, 4). ValueErrorValueError – If the number of poses doesn’t match the number of indices provided.


```python
set_scalesset_scalesset_scales((scalesscalesscales::: torch.Tensortorch.Tensortorch.Tensor, indicesindicesindices::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set scales for prims in the view.


This method sets the scale of each prim in the view.


- When Fabric is enabled, the function updates scales in Fabric matrices using GPU-accelerated batch operations.

- When Fabric is disabled, the function writes to USD’s `xformOp:scale` attributes.


**Parameters:**
 — scales – Scales as a tensor of shape (M, 3) where M is the number of prims to set (either all prims if indices is None, or the number of indices provided). indices – Indices of prims to set scales for. Defaults to None, in which case scales are set for all prims in the view.


**Raises:**
 — ValueErrorValueError – If scales shape is not (M, 3).


```python
set_visibilityset_visibilityset_visibility((visibilityvisibilityvisibility::: torch.Tensortorch.Tensortorch.Tensor, indicesindicesindices::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Set visibility for prims in the view.


This method sets the visibility of each prim in the view.


**Parameters:**
 — visibility – Visibility as a boolean tensor of shape (M,) where M is the number of prims to set (either all prims if indices is None, or the number of indices provided). indices – Indices of prims to set visibility for. Defaults to None, in which case visibility is set for all prims in the view.


**Raises:**
 — ValueErrorValueError – If visibility shape is not (M,).


```python
get_world_posesget_world_posesget_world_poses((indicesindicesindices::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone)) → tuple[torch.Tensor, torch.Tensor]→→ tuple[torch.Tensor, torch.Tensor]tupletuple[[[torch.Tensortorch.Tensor,,, torch.Tensortorch.Tensor]]][source][source][source]
```

Get world-space poses for prims in the view.


This method retrieves the position and orientation of each prim in world space by computing the full transform hierarchy from the prim to the world root.


- When Fabric is enabled, the function uses Fabric batch operations with Warp kernels.

- When Fabric is disabled, the function uses USD XformCache.


> **Note** Scale and skew are ignored. The returned poses contain only translation and rotation.


**Parameters:**
 — indices – Indices of prims to get poses for. Defaults to None, in which case poses are retrieved for all prims in the view.


**Returns:**
 — positions: Torch tensor of shape (M, 3) containing world-space positions (x, y, z), where M is the number of prims queried. orientations: Torch tensor of shape (M, 4) containing world-space quaternions (w, x, y, z)


**Return type:**
 — A tuple of (positions, orientations) where


```python
get_local_posesget_local_posesget_local_poses((indicesindicesindices::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone)) → tuple[torch.Tensor, torch.Tensor]→→ tuple[torch.Tensor, torch.Tensor]tupletuple[[[torch.Tensortorch.Tensor,,, torch.Tensortorch.Tensor]]][source][source][source]
```

Get local-space poses for prims in the view.


This method retrieves the position and orientation of each prim in local space (relative to their parent prims). It reads directly from USD’s xformOp:translate and xformOp:orient attributes.


> **Note** Even in Fabric mode, local pose operations use USD. This behavior is based on Isaac Sim’s design where Fabric is only used for world pose operations. Rationale: Local pose reads need correct parent-child hierarchy relationships USD maintains these relationships correctly and efficiently Fabric is optimized for world pose operations, not local hierarchies


> **Note** Scale is ignored. The returned poses contain only translation and rotation.


**Parameters:**
 — indices – Indices of prims to get poses for. Defaults to None, in which case poses are retrieved for all prims in the view.


**Returns:**
 — translations: Torch tensor of shape (M, 3) containing local-space translations (x, y, z), where M is the number of prims queried. orientations: Torch tensor of shape (M, 4) containing local-space quaternions (w, x, y, z)


**Return type:**
 — A tuple of (translations, orientations) where


```python
get_scalesget_scalesget_scales((indicesindicesindices::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Get scales for prims in the view.


This method retrieves the scale of each prim in the view.


- When Fabric is enabled, the function extracts scales from Fabric matrices using batch operations with Warp kernels.

- When Fabric is disabled, the function reads from USD’s `xformOp:scale` attributes.


**Parameters:**
 — indices – Indices of prims to get scales for. Defaults to None, in which case scales are retrieved for all prims in the view.


**Returns:**
 — A tensor of shape (M, 3) containing the scales of each prim, where M is the number of prims queried.


```python
get_visibilityget_visibilityget_visibility((indicesindicesindices::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Get visibility for prims in the view.


This method retrieves the visibility of each prim in the view.


**Parameters:**
 — indices – Indices of prims to get visibility for. Defaults to None, in which case visibility is retrieved for all prims in the view.


**Returns:**
 — A tensor of shape (M,) containing the visibility of each prim, where M is the number of prims queried. The tensor is of type bool.


