# isaaclab.terrains


# isaaclab.terrains


Sub-package with utilities for creating terrains procedurally.


There are two main components in this package:


- [TerrainGenerator](#isaaclab.terrains.TerrainGenerator): This class procedurally generates terrains based on the passed sub-terrain configuration. It creates a `trimesh` mesh object and contains the origins of each generated sub-terrain.

- [TerrainImporter](#isaaclab.terrains.TerrainImporter): This class mainly deals with importing terrains from different possible sources and adding them to the simulator as a prim object. The following functions are available for importing terrains:

    - [TerrainImporter.import_ground_plane()](#isaaclab.terrains.TerrainImporter.import_ground_plane): spawn a grid plane which is default in Isaac Sim.

    - [TerrainImporter.import_mesh()](#isaaclab.terrains.TerrainImporter.import_mesh): spawn a prim from a `trimesh` object.

    - [TerrainImporter.import_usd()](#isaaclab.terrains.TerrainImporter.import_usd): spawn a prim as reference to input USD file.


Classes


| TerrainImporterTerrainImporter | A class to handle terrain meshes and import them into the simulator. |

|---|---|

| TerrainImporterCfgTerrainImporterCfg | Configuration for the terrain manager. |

| TerrainGeneratorTerrainGenerator | Terrain generator to handle different terrain generation functions. |

| TerrainGeneratorCfgTerrainGeneratorCfg | Configuration for the terrain generator. |

| SubTerrainBaseCfgSubTerrainBaseCfg | Base class for terrain configurations. |


## Terrain importer


```python
classclassclass isaaclab.terrains.isaaclab.terrains.isaaclab.terrains.TerrainImporterTerrainImporterTerrainImporter[source][source][source]
```

Bases: objectobject


A class to handle terrain meshes and import them into the simulator.


We assume that a terrain mesh comprises of sub-terrains that are arranged in a grid with rows num_rows and columns num_cols. The terrain origins are the positions of the sub-terrains where the robot should be spawned.


Based on the configuration, the terrain importer handles computing the environment origins from the sub-terrain origins. In a typical setup, the number of sub-terrains (\(num\_rows \times num\_cols\)) is smaller than the number of environments (\(num\_envs\)). In this case, the environment origins are computed by sampling the sub-terrain origins.


If a curriculum is used, it is possible to update the environment origins to terrain origins that correspond to a harder difficulty. This is done by calling update_terrain_levels(). The idea comes from game-based curriculum. For example, in a game, the player starts with easy levels and progresses to harder levels.


Methods:


__init____init__(cfg) Initialize the terrain importer. set_debug_visset_debug_vis(debug_vis) Set the debug visualization of the terrain importer. import_ground_planeimport_ground_plane(name[, size]) Add a plane to the terrain importer. import_meshimport_mesh(name, mesh) Import a mesh into the simulator. import_usdimport_usd(name, usd_path) Import a mesh from a USD file. configure_env_originsconfigure_env_origins([origins]) Configure the origins of the environments based on the added terrain. update_env_originsupdate_env_origins(env_ids, move_up, move_down) Update the environment origins based on the terrain levels.


Attributes:


terrain_prim_pathsterrain_prim_paths A list containing the USD prim paths to the imported terrains. terrain_originsterrain_origins The origins of the sub-terrains in the added terrain mesh. env_originsenv_origins The origins of the environments. has_debug_vis_implementationhas_debug_vis_implementation Whether the terrain importer has a debug visualization implemented. flat_patchesflat_patches A dictionary containing the sampled valid (flat) patches for the terrain. terrain_namesterrain_names A list of names of the imported terrains. warp_mesheswarp_meshes A dictionary containing the terrain's names and their warp meshes. meshesmeshes A dictionary containing the terrain's names and their tri-meshes.


```python
__init____init____init__((cfgcfgcfg::: TerrainImporterCfgTerrainImporterCfgTerrainImporterCfg))[source][source][source]
```

Initialize the terrain importer.


**Parameters:**
 — cfg – The configuration for the terrain importer.


**Raises:**
 — ValueErrorValueError – If input terrain type is not supported. ValueErrorValueError – If terrain type is ‘generator’ and no configuration provided for terrain_generator. ValueErrorValueError – If terrain type is ‘usd’ and no configuration provided for usd_path. ValueErrorValueError – If terrain type is ‘usd’ or ‘plane’ and no configuration provided for env_spacing.


```python
terrain_prim_pathsterrain_prim_pathsterrain_prim_paths::: listlist[[[strstr]]]
```

A list containing the USD prim paths to the imported terrains.


```python
terrain_originsterrain_originsterrain_origins::: torch.Tensortorch.Tensor ||| NoneNone
```

The origins of the sub-terrains in the added terrain mesh. Shape is (num_rows, num_cols, 3).


If terrain origins is not None, the environment origins are computed based on the terrain origins. Otherwise, the environment origins are computed based on the grid spacing.


```python
env_originsenv_originsenv_origins::: torch.Tensortorch.Tensor
```

The origins of the environments. Shape is (num_envs, 3).


```python
propertypropertyproperty has_debug_vis_implementationhas_debug_vis_implementationhas_debug_vis_implementation::: boolbool
```

Whether the terrain importer has a debug visualization implemented.


This always returns True.


```python
propertypropertyproperty flat_patchesflat_patchesflat_patches::: dictdict[[[strstr,,, torch.Tensortorch.Tensor]]]
```

A dictionary containing the sampled valid (flat) patches for the terrain.


This is only available if the terrain type is ‘generator’. For other terrain types, this feature is not available and the function returns an empty dictionary.


Please refer to the TerrainGenerator.flat_patchesTerrainGenerator.flat_patches for more information.


```python
propertypropertyproperty terrain_namesterrain_namesterrain_names::: listlist[[[strstr]]]
```

A list of names of the imported terrains.


```python
set_debug_visset_debug_visset_debug_vis((debug_visdebug_visdebug_vis::: boolboolbool)) → bool→→ boolboolbool[source][source][source]
```

Set the debug visualization of the terrain importer.


**Parameters:**
 — debug_vis – Whether to visualize the terrain origins.


**Returns:**
 — Whether the debug visualization was successfully set. False if the terrain importer does not support debug visualization.


**Raises:**
 — RuntimeErrorRuntimeError – If terrain origins are not configured.


```python
import_ground_planeimport_ground_planeimport_ground_plane((namenamename::: strstrstr, sizesizesize::: tuple[float, float]tupletuple[[[floatfloat,,, floatfloat]]] === (2000000.0, 2000000.0)(2000000.0,(2000000.0, 2000000.0)2000000.0)))[source][source][source]
```

Add a plane to the terrain importer.


**Parameters:**
 — name – The name of the imported terrain. This name is used to create the USD prim corresponding to the terrain. size – The size of the plane. Defaults to (2.0e6, 2.0e6).


**Raises:**
 — ValueErrorValueError – If a terrain with the same name already exists.


```python
import_meshimport_meshimport_mesh((namenamename::: strstrstr, meshmeshmesh::: trimesh.Trimeshtrimesh.Trimeshtrimesh.Trimesh))[source][source][source]
```

Import a mesh into the simulator.


The mesh is imported into the simulator under the prim path cfg.prim_path/{key}. The created path contains the mesh as a pxr.UsdGeom instance along with visual or physics material prims.


**Parameters:**
 — name – The name of the imported terrain. This name is used to create the USD prim corresponding to the terrain. mesh – The mesh to import.


**Raises:**
 — ValueErrorValueError – If a terrain with the same name already exists.


```python
import_usdimport_usdimport_usd((namenamename::: strstrstr, usd_pathusd_pathusd_path::: strstrstr))[source][source][source]
```

Import a mesh from a USD file.


This function imports a USD file into the simulator as a terrain. It parses the USD file and stores the mesh under the prim path cfg.prim_path/{key}. If multiple meshes are present in the USD file, only the first mesh is imported.


The function doe not apply any material properties to the mesh. The material properties should be defined in the USD file.


**Parameters:**
 — name – The name of the imported terrain. This name is used to create the USD prim corresponding to the terrain. usd_path – The path to the USD file.


**Raises:**
 — ValueErrorValueError – If a terrain with the same name already exists.


```python
configure_env_originsconfigure_env_originsconfigure_env_origins((originsoriginsorigins::: np.ndarray | torch.Tensor | Nonenp.ndarraynp.ndarray ||| torch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone))[source][source][source]
```

Configure the origins of the environments based on the added terrain.


**Parameters:**
 — origins – The origins of the sub-terrains. Shape is (num_rows, num_cols, 3).


```python
update_env_originsupdate_env_originsupdate_env_origins((env_idsenv_idsenv_ids::: torch.Tensortorch.Tensortorch.Tensor, move_upmove_upmove_up::: torch.Tensortorch.Tensortorch.Tensor, move_downmove_downmove_down::: torch.Tensortorch.Tensortorch.Tensor))[source][source][source]
```

Update the environment origins based on the terrain levels.


```python
propertypropertyproperty warp_mesheswarp_mesheswarp_meshes
```

A dictionary containing the terrain’s names and their warp meshes.


Deprecated since version v2.1.0: The warp_meshes attribute is deprecated. It is no longer stored inside the class.


```python
propertypropertyproperty meshesmeshesmeshes::: dictdict[[[strstr,,, trimesh.Trimeshtrimesh.Trimesh]]]
```

A dictionary containing the terrain’s names and their tri-meshes.


Deprecated since version v2.1.0: The meshes attribute is deprecated. It is no longer stored inside the class.


```python
classclassclass isaaclab.terrains.isaaclab.terrains.isaaclab.terrains.TerrainImporterCfgTerrainImporterCfgTerrainImporterCfg[source][source][source]
```

Configuration for the terrain manager.


Attributes:


collision_groupcollision_group The collision group of the terrain. prim_pathprim_path The absolute path of the USD terrain prim. num_envsnum_envs The number of environment origins to consider. terrain_typeterrain_type The type of terrain to generate. terrain_generatorterrain_generator The terrain generator configuration. usd_pathusd_path The path to the USD file containing the terrain. env_spacingenv_spacing The spacing between environment origins when defined in a grid. use_terrain_originsuse_terrain_origins Whether to set the environment origins based on the terrain origins or in a grid according to env_spacingenv_spacing. visual_materialvisual_material The visual material of the terrain. physics_materialphysics_material The physics material of the terrain. max_init_terrain_levelmax_init_terrain_level The maximum initial terrain level for defining environment origins. debug_visdebug_vis Whether to enable visualization of terrain origins for the terrain.


```python
collision_groupcollision_groupcollision_group::: intint
```

The collision group of the terrain. Defaults to -1.


```python
prim_pathprim_pathprim_path::: strstr
```

The absolute path of the USD terrain prim.


All sub-terrains are imported relative to this prim path.


```python
num_envsnum_envsnum_envs::: intint
```

The number of environment origins to consider. Defaults to 1.


In case, the InteractiveSceneCfgInteractiveSceneCfg is used, this parameter gets overridden by isaaclab.scene.InteractiveSceneCfg.num_envsisaaclab.scene.InteractiveSceneCfg.num_envs attribute.


```python
terrain_typeterrain_typeterrain_type::: LiteralLiteral[[['generator''generator''generator',,, 'plane''plane''plane',,, 'usd''usd''usd']]]
```

The type of terrain to generate. Defaults to “generator”.


Available options are “plane”, “usd”, and “generator”.


```python
terrain_generatorterrain_generatorterrain_generator::: TerrainGeneratorCfgTerrainGeneratorCfg ||| NoneNone
```

The terrain generator configuration.


Only used if terrain_type is set to “generator”.


```python
usd_pathusd_pathusd_path::: strstr ||| NoneNone
```

The path to the USD file containing the terrain.


Only used if terrain_type is set to “usd”.


```python
env_spacingenv_spacingenv_spacing::: floatfloat ||| NoneNone
```

The spacing between environment origins when defined in a grid. Defaults to None.


> **Note** This parameter is used only when the terrain_type is “plane” or “usd” or if use_terrain_originsuse_terrain_origins is False.


```python
use_terrain_originsuse_terrain_originsuse_terrain_origins::: boolbool
```

Whether to set the environment origins based on the terrain origins or in a grid according to env_spacingenv_spacing. Defaults to True.


> **Note** This parameter is used only when the terrain type is “generator”.


```python
visual_materialvisual_materialvisual_material::: sim_utils.VisualMaterialCfgsim_utils.VisualMaterialCfg ||| NoneNone
```

The visual material of the terrain. Defaults to a dark gray color material.


This parameter is used for both the “generator” and “plane” terrains.


- If the `terrain_type` is “generator”, then the material is created at the path `{prim_path}/visualMaterial` and applied to all the sub-terrains.

- If the `terrain_type` is “plane”, then the diffuse color of the material is set to to the grid color of the imported ground plane.


```python
physics_materialphysics_materialphysics_material::: sim_utils.RigidBodyMaterialCfgsim_utils.RigidBodyMaterialCfg
```

The physics material of the terrain. Defaults to a default physics material.


The material is created at the path: {prim_path}/physicsMaterial.


> **Note** This parameter is used only when the terrain_type is “generator” or “plane”.


```python
max_init_terrain_levelmax_init_terrain_levelmax_init_terrain_level::: intint ||| NoneNone
```

The maximum initial terrain level for defining environment origins. Defaults to None.


The terrain levels are specified by the number of rows in the grid arrangement of sub-terrains. If None, then the initial terrain level is set to the maximum terrain level available (num_rows - 1).


> **Note** This parameter is used only when sub-terrain origins are defined.


```python
debug_visdebug_visdebug_vis::: boolbool
```

Whether to enable visualization of terrain origins for the terrain. Defaults to False.


## Terrain generator


```python
classclassclass isaaclab.terrains.isaaclab.terrains.isaaclab.terrains.TerrainGeneratorTerrainGeneratorTerrainGenerator[source][source][source]
```

Terrain generator to handle different terrain generation functions.


The terrains are represented as meshes. These are obtained either from height fields or by using the trimeshtrimesh library. The height field representation is more flexible, but it is less computationally and memory efficient than the trimesh representation.


All terrain generation functions take in the argument difficulty which determines the complexity of the terrain. The difficulty is a number between 0 and 1, where 0 is the easiest and 1 is the hardest. In most cases, the difficulty is used for linear interpolation between different terrain parameters. For example, in a pyramid stairs terrain the step height is interpolated between the specified minimum and maximum step height.


Each sub-terrain has a corresponding configuration class that can be used to specify the parameters of the terrain. The configuration classes are inherited from the SubTerrainBaseCfgSubTerrainBaseCfg class which contains the common parameters for all terrains.


If a curriculum is used, the terrains are generated based on their difficulty parameter. The difficulty is varied linearly over the number of rows (i.e. along x) with a small random value added to the difficulty to ensure that the columns with the same sub-terrain type are not exactly the same. The difficulty parameter for a sub-terrain at a given row is calculated as:


$$
\[\text{difficulty} =
    \frac{\text{row_id} + \eta}{\text{num_rows}} \times (\text{upper} - \text{lower}) + \text{lower}\]
$$

where \(\eta\sim\mathcal{U}(0, 1)\) is a random perturbation to the difficulty, and \((\text{lower}, \text{upper})\) is the range of the difficulty parameter, specified using the difficulty_rangedifficulty_range parameter.


If a curriculum is not used, the terrains are generated randomly. In this case, the difficulty parameter is randomly sampled from the specified range, given by the difficulty_rangedifficulty_range parameter:


$$
\[\text{difficulty} \sim \mathcal{U}(\text{lower}, \text{upper})\]
$$

If the flat_patch_sampling is specified for a sub-terrain, flat patches are sampled on the terrain. These can be used for spawning robots, targets, etc. The sampled patches are stored in the flat_patchesflat_patches dictionary. The key specifies the intention of the flat patches and the value is a tensor containing the flat patches for each sub-terrain.


If the flag use_cacheuse_cache is set to True, the terrains are cached based on their sub-terrain configurations. This means that if the same sub-terrain configuration is used multiple times, the terrain is only generated once and then reused. This is useful when generating complex sub-terrains that take a long time to generate.


> **Attention** The terrain generation has its own seed parameter. This is set using the TerrainGeneratorCfg.seedTerrainGeneratorCfg.seed parameter. If the seed is not set and the caching is disabled, the terrain generation may not be completely reproducible.


Methods:


__init____init__(cfg[, device]) Initialize the terrain generator.


Attributes:


flat_patchesflat_patches A dictionary of sampled valid (flat) patches for each sub-terrain. terrain_meshesterrain_meshes List of trimesh.Trimesh objects for all the generated sub-terrains. terrain_originsterrain_origins The origin of each sub-terrain. terrain_meshterrain_mesh A single trimesh.Trimesh object for all the generated sub-terrains.


```python
__init____init____init__((cfgcfgcfg::: TerrainGeneratorCfgTerrainGeneratorCfgTerrainGeneratorCfg, devicedevicedevice::: strstrstr === 'cpu''cpu''cpu'))[source][source][source]
```

Initialize the terrain generator.


**Parameters:**
 — cfg – Configuration for the terrain generator. device – The device to use for the flat patches tensor.


```python
flat_patchesflat_patchesflat_patches::: dictdict[[[strstr,,, torch.Tensortorch.Tensor]]]
```

A dictionary of sampled valid (flat) patches for each sub-terrain.


The dictionary keys are the names of the flat patch sampling configurations. This maps to a tensor containing the flat patches for each sub-terrain. The shape of the tensor is (num_rows, num_cols, num_patches, 3).


For instance, the key “root_spawn” maps to a tensor containing the flat patches for spawning an asset. Similarly, the key “target_spawn” maps to a tensor containing the flat patches for setting targets.


```python
terrain_meshesterrain_meshesterrain_meshes::: listlist[[[trimesh.Trimeshtrimesh.Trimesh]]]
```

List of trimesh.Trimesh objects for all the generated sub-terrains.


```python
terrain_originsterrain_originsterrain_origins::: ndarrayndarray
```

The origin of each sub-terrain. Shape is (num_rows, num_cols, 3).


```python
terrain_meshterrain_meshterrain_mesh::: trimesh.Trimeshtrimesh.Trimesh
```

A single trimesh.Trimesh object for all the generated sub-terrains.


```python
classclassclass isaaclab.terrains.isaaclab.terrains.isaaclab.terrains.TerrainGeneratorCfgTerrainGeneratorCfgTerrainGeneratorCfg[source][source][source]
```

Configuration for the terrain generator.


Classes:


class_typeclass_type alias of TerrainGeneratorTerrainGenerator


Attributes:


seedseed The seed for the random number generator. curriculumcurriculum Whether to use the curriculum mode. sizesize The width (along x) and length (along y) of each sub-terrain (in m). border_widthborder_width The width of the border around the terrain (in m). border_heightborder_height The height of the border around the terrain (in m). num_rowsnum_rows Number of rows of sub-terrains to generate. num_colsnum_cols Number of columns of sub-terrains to generate. color_schemecolor_scheme Color scheme to use for the terrain. horizontal_scalehorizontal_scale The discretization of the terrain along the x and y axes (in m). vertical_scalevertical_scale The discretization of the terrain along the z axis (in m). slope_thresholdslope_threshold The slope threshold above which surfaces are made vertical. sub_terrainssub_terrains Dictionary of sub-terrain configurations. difficulty_rangedifficulty_range The range of difficulty values for the sub-terrains. use_cacheuse_cache Whether to load the sub-terrain from cache if it exists. cache_dircache_dir The directory where the terrain cache is stored.


```python
class_typeclass_typeclass_type
```

alias of TerrainGeneratorTerrainGenerator


```python
seedseedseed::: intint ||| NoneNone
```

The seed for the random number generator. Defaults to None, in which case the seed from the current NumPy’s random state is used.


When the seed is set, the random number generator is initialized with the given seed. This ensures that the generated terrains are deterministic across different runs. If the seed is not set, the seed from the current NumPy’s random state is used. This assumes that the seed is set elsewhere in the code.


```python
curriculumcurriculumcurriculum::: boolbool
```

Whether to use the curriculum mode. Defaults to False.


If True, the terrains are generated based on their difficulty parameter. Otherwise, they are randomly generated.


```python
sizesizesize::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The width (along x) and length (along y) of each sub-terrain (in m).


> **Note** This value is passed on to all the sub-terrain configurations.


```python
border_widthborder_widthborder_width::: floatfloat
```

The width of the border around the terrain (in m). Defaults to 0.0.


```python
border_heightborder_heightborder_height::: floatfloat
```

The height of the border around the terrain (in m). Defaults to 1.0.


> **Note** The default border extends below the ground. If you want to make the border above the ground, choose a negative value.


```python
num_rowsnum_rowsnum_rows::: intint
```

Number of rows of sub-terrains to generate. Defaults to 1.


```python
num_colsnum_colsnum_cols::: intint
```

Number of columns of sub-terrains to generate. Defaults to 1.


```python
color_schemecolor_schemecolor_scheme::: LiteralLiteral[[['height''height''height',,, 'random''random''random',,, 'none''none''none']]]
```

Color scheme to use for the terrain. Defaults to “none”.


The available color schemes are:


- “height”: Color based on the height of the terrain.

- “random”: Random color scheme.

- “none”: No color scheme.


```python
horizontal_scalehorizontal_scalehorizontal_scale::: floatfloat
```

The discretization of the terrain along the x and y axes (in m). Defaults to 0.1.


This value is passed on to all the height field sub-terrain configurations.


```python
vertical_scalevertical_scalevertical_scale::: floatfloat
```

The discretization of the terrain along the z axis (in m). Defaults to 0.005.


This value is passed on to all the height field sub-terrain configurations.


```python
slope_thresholdslope_thresholdslope_threshold::: floatfloat ||| NoneNone
```

The slope threshold above which surfaces are made vertical. Defaults to 0.75.


If None no correction is applied.


This value is passed on to all the height field sub-terrain configurations.


```python
sub_terrainssub_terrainssub_terrains::: dictdict[[[strstr,,, SubTerrainBaseCfgSubTerrainBaseCfg]]]
```

Dictionary of sub-terrain configurations.


The keys correspond to the name of the sub-terrain configuration and the values are the corresponding configurations.


```python
difficulty_rangedifficulty_rangedifficulty_range::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The range of difficulty values for the sub-terrains. Defaults to (0.0, 1.0).


If curriculum is enabled, the terrains will be generated based on this range in ascending order of difficulty. Otherwise, the terrains will be generated based on this range in a random order.


```python
use_cacheuse_cacheuse_cache::: boolbool
```

Whether to load the sub-terrain from cache if it exists. Defaults to False.


If enabled, the generated terrains are stored in the cache directory. When generating terrains, the cache is checked to see if the terrain already exists. If it does, the terrain is loaded from the cache. Otherwise, the terrain is generated and stored in the cache. Caching can be used to speed up terrain generation.


```python
cache_dircache_dircache_dir::: strstr
```

The directory where the terrain cache is stored. Defaults to “/tmp/isaaclab/terrains”.


```python
classclassclass isaaclab.terrains.isaaclab.terrains.isaaclab.terrains.SubTerrainBaseCfgSubTerrainBaseCfgSubTerrainBaseCfg[source][source][source]
```

Base class for terrain configurations.


All the sub-terrain configurations must inherit from this class.


The sizesize attribute is the size of the generated sub-terrain. Based on this, the terrain must extend from \((0, 0)\) to \((size[0], size[1])\).


Attributes:


functionfunction Function to generate the terrain. proportionproportion Proportion of the terrain to generate. sizesize The width (along x) and length (along y) of the terrain (in m). flat_patch_samplingflat_patch_sampling Dictionary of configurations for sampling flat patches on the sub-terrain.


```python
functionfunctionfunction::: CallableCallable[[[[[[floatfloat,,, SubTerrainBaseCfgSubTerrainBaseCfg]]],,, tupletuple[[[listlist[[[trimesh.Trimeshtrimesh.Trimesh]]],,, ndarrayndarray]]]]]]
```

Function to generate the terrain.


This function must take as input the terrain difficulty and the configuration parameters and return a tuple with a list of trimesh mesh objects and the terrain origin.


```python
proportionproportionproportion::: floatfloat
```

Proportion of the terrain to generate. Defaults to 1.0.


This is used to generate a mix of terrains. The proportion corresponds to the probability of sampling the particular terrain. For example, if there are two terrains, A and B, with proportions 0.3 and 0.7, respectively, then the probability of sampling terrain A is 0.3 and the probability of sampling terrain B is 0.7.


```python
sizesizesize::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The width (along x) and length (along y) of the terrain (in m). Defaults to (10.0, 10.0).


In case the TerrainImporterCfgTerrainImporterCfg is used, this parameter gets overridden by isaaclab.scene.TerrainImporterCfg.size attribute.


```python
flat_patch_samplingflat_patch_samplingflat_patch_sampling::: dictdict[[[strstr,,, FlatPatchSamplingCfgFlatPatchSamplingCfg]]] ||| NoneNone
```

Dictionary of configurations for sampling flat patches on the sub-terrain. Defaults to None, in which case no flat patch sampling is performed.


The keys correspond to the name of the flat patch sampling configuration and the values are the corresponding configurations.


## Height fields


This sub-module provides utilities to create different terrains as height fields (HF).


Height fields are a 2.5D terrain representation that is used in robotics to obtain the
height of the terrain at a given point. This is useful for controls and planning algorithms.


Each terrain is represented as a 2D numpy array with discretized heights. The shape of the array
is (width, length), where width and length are the number of points along the x and y axis,
respectively. The height of the terrain at a given point is obtained by indexing the array with
the corresponding x and y coordinates.


> **Caution** When working with height field terrains, it is important to remember that the terrain is generated from a discretized 3D representation. This means that the height of the terrain at a given point is only an approximation of the real height of the terrain at that point. The discretization error is proportional to the size of the discretization cells. Therefore, it is important to choose a discretization size that is small enough for the application. A larger discretization size will result in a faster simulation, but the terrain will be less accurate.


All sub-terrains must inherit from the
`
HfTerrainBaseCfg
`
 class which contains the common
parameters for all terrains generated from height fields.


```python
classclassclass isaaclab.terrains.height_field.hf_terrains_cfg.isaaclab.terrains.height_field.hf_terrains_cfg.isaaclab.terrains.height_field.hf_terrains_cfg.HfTerrainBaseCfgHfTerrainBaseCfgHfTerrainBaseCfg[source][source][source]
```

Bases: SubTerrainBaseCfgSubTerrainBaseCfg


The base configuration for height field terrains.


Attributes:


border_widthborder_width The width of the border/padding around the terrain (in m). horizontal_scalehorizontal_scale The discretization of the terrain along the x and y axes (in m). vertical_scalevertical_scale The discretization of the terrain along the z axis (in m). slope_thresholdslope_threshold The slope threshold above which surfaces are made vertical. proportionproportion Proportion of the terrain to generate. sizesize The width (along x) and length (along y) of the terrain (in m). flat_patch_samplingflat_patch_sampling Dictionary of configurations for sampling flat patches on the sub-terrain.


```python
border_widthborder_widthborder_width::: floatfloat
```

The width of the border/padding around the terrain (in m). Defaults to 0.0.


The border width is subtracted from the sizesize of the terrain. If non-zero, it must be greater than or equal to the horizontal scale.


```python
horizontal_scalehorizontal_scalehorizontal_scale::: floatfloat
```

The discretization of the terrain along the x and y axes (in m). Defaults to 0.1.


```python
vertical_scalevertical_scalevertical_scale::: floatfloat
```

The discretization of the terrain along the z axis (in m). Defaults to 0.005.


```python
slope_thresholdslope_thresholdslope_threshold::: floatfloat ||| NoneNone
```

The slope threshold above which surfaces are made vertical. Defaults to None, in which case no correction is applied.


```python
proportionproportionproportion::: floatfloat
```

Proportion of the terrain to generate. Defaults to 1.0.


This is used to generate a mix of terrains. The proportion corresponds to the probability of sampling the particular terrain. For example, if there are two terrains, A and B, with proportions 0.3 and 0.7, respectively, then the probability of sampling terrain A is 0.3 and the probability of sampling terrain B is 0.7.


```python
sizesizesize::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The width (along x) and length (along y) of the terrain (in m). Defaults to (10.0, 10.0).


In case the TerrainImporterCfgTerrainImporterCfg is used, this parameter gets overridden by isaaclab.scene.TerrainImporterCfg.size attribute.


```python
flat_patch_samplingflat_patch_samplingflat_patch_sampling::: dictdict[[[strstr,,, FlatPatchSamplingCfgFlatPatchSamplingCfg]]] ||| NoneNone
```

Dictionary of configurations for sampling flat patches on the sub-terrain. Defaults to None, in which case no flat patch sampling is performed.


The keys correspond to the name of the flat patch sampling configuration and the values are the corresponding configurations.


### Random Uniform Terrain


```python
isaaclab.terrains.height_field.hf_terrains.isaaclab.terrains.height_field.hf_terrains.isaaclab.terrains.height_field.hf_terrains.random_uniform_terrainrandom_uniform_terrainrandom_uniform_terrain((difficultydifficultydifficulty::: floatfloatfloat, cfgcfgcfg::: hf_terrains_cfg.HfRandomUniformTerrainCfghf_terrains_cfg.HfRandomUniformTerrainCfghf_terrains_cfg.HfRandomUniformTerrainCfg)) → np.ndarray→→ np.ndarraynp.ndarraynp.ndarray[source][source][source]
```

Generate a terrain with height sampled uniformly from a specified range.


> **Note** The difficulty parameter is ignored for this terrain.


**Parameters:**
 — difficulty – The difficulty of the terrain. This is a value between 0 and 1. cfg – The configuration for the terrain.


**Returns:**
 — The height field of the terrain as a 2D numpy array with discretized heights. The shape of the array is (width, length), where width and length are the number of points along the x and y axis, respectively.


**Raises:**
 — ValueErrorValueError – When the downsampled scale is smaller than the horizontal scale.


```python
classclassclass isaaclab.terrains.height_field.hf_terrains_cfg.isaaclab.terrains.height_field.hf_terrains_cfg.isaaclab.terrains.height_field.hf_terrains_cfg.HfRandomUniformTerrainCfgHfRandomUniformTerrainCfgHfRandomUniformTerrainCfg[source][source][source]
```

Bases: HfTerrainBaseCfgHfTerrainBaseCfg


Configuration for a random uniform height field terrain.


Attributes:


noise_rangenoise_range The minimum and maximum height noise (i.e. along z) of the terrain (in m). noise_stepnoise_step The minimum height (in m) change between two points. downsampled_scaledownsampled_scale The distance between two randomly sampled points on the terrain. proportionproportion Proportion of the terrain to generate. sizesize The width (along x) and length (along y) of the terrain (in m). flat_patch_samplingflat_patch_sampling Dictionary of configurations for sampling flat patches on the sub-terrain. border_widthborder_width The width of the border/padding around the terrain (in m). horizontal_scalehorizontal_scale The discretization of the terrain along the x and y axes (in m). vertical_scalevertical_scale The discretization of the terrain along the z axis (in m). slope_thresholdslope_threshold The slope threshold above which surfaces are made vertical.


```python
noise_rangenoise_rangenoise_range::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The minimum and maximum height noise (i.e. along z) of the terrain (in m).


```python
noise_stepnoise_stepnoise_step::: floatfloat
```

The minimum height (in m) change between two points.


```python
downsampled_scaledownsampled_scaledownsampled_scale::: floatfloat ||| NoneNone
```

The distance between two randomly sampled points on the terrain. Defaults to None, in which case the horizontal scale is used.


The heights are sampled at this resolution and interpolation is performed for intermediate points. This must be larger than or equal to the horizontal scale.


```python
proportionproportionproportion::: floatfloat
```

Proportion of the terrain to generate. Defaults to 1.0.


This is used to generate a mix of terrains. The proportion corresponds to the probability of sampling the particular terrain. For example, if there are two terrains, A and B, with proportions 0.3 and 0.7, respectively, then the probability of sampling terrain A is 0.3 and the probability of sampling terrain B is 0.7.


```python
sizesizesize::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The width (along x) and length (along y) of the terrain (in m). Defaults to (10.0, 10.0).


In case the TerrainImporterCfgTerrainImporterCfg is used, this parameter gets overridden by isaaclab.scene.TerrainImporterCfg.size attribute.


```python
flat_patch_samplingflat_patch_samplingflat_patch_sampling::: dictdict[[[strstr,,, FlatPatchSamplingCfgFlatPatchSamplingCfg]]] ||| NoneNone
```

Dictionary of configurations for sampling flat patches on the sub-terrain. Defaults to None, in which case no flat patch sampling is performed.


The keys correspond to the name of the flat patch sampling configuration and the values are the corresponding configurations.


```python
border_widthborder_widthborder_width::: floatfloat
```

The width of the border/padding around the terrain (in m). Defaults to 0.0.


The border width is subtracted from the sizesize of the terrain. If non-zero, it must be greater than or equal to the horizontal scale.


```python
horizontal_scalehorizontal_scalehorizontal_scale::: floatfloat
```

The discretization of the terrain along the x and y axes (in m). Defaults to 0.1.


```python
vertical_scalevertical_scalevertical_scale::: floatfloat
```

The discretization of the terrain along the z axis (in m). Defaults to 0.005.


```python
slope_thresholdslope_thresholdslope_threshold::: floatfloat ||| NoneNone
```

The slope threshold above which surfaces are made vertical. Defaults to None, in which case no correction is applied.


### Pyramid Sloped Terrain


```python
isaaclab.terrains.height_field.hf_terrains.isaaclab.terrains.height_field.hf_terrains.isaaclab.terrains.height_field.hf_terrains.pyramid_sloped_terrainpyramid_sloped_terrainpyramid_sloped_terrain((difficultydifficultydifficulty::: floatfloatfloat, cfgcfgcfg::: hf_terrains_cfg.HfPyramidSlopedTerrainCfghf_terrains_cfg.HfPyramidSlopedTerrainCfghf_terrains_cfg.HfPyramidSlopedTerrainCfg)) → np.ndarray→→ np.ndarraynp.ndarraynp.ndarray[source][source][source]
```

Generate a terrain with a truncated pyramid structure.


The terrain is a pyramid-shaped sloped surface with a slope of slope that trims into a flat platform at the center. The slope is defined as the ratio of the height change along the x axis to the width along the x axis. For example, a slope of 1.0 means that the height changes by 1 unit for every 1 unit of width.


If the cfg.inverted flag is set to TrueTrue, the terrain is inverted such that the platform is at the bottom.


**Parameters:**
 — difficulty – The difficulty of the terrain. This is a value between 0 and 1. cfg – The configuration for the terrain.


**Returns:**
 — The height field of the terrain as a 2D numpy array with discretized heights. The shape of the array is (width, length), where width and length are the number of points along the x and y axis, respectively.


```python
classclassclass isaaclab.terrains.height_field.hf_terrains_cfg.isaaclab.terrains.height_field.hf_terrains_cfg.isaaclab.terrains.height_field.hf_terrains_cfg.HfPyramidSlopedTerrainCfgHfPyramidSlopedTerrainCfgHfPyramidSlopedTerrainCfg[source][source][source]
```

Bases: HfTerrainBaseCfgHfTerrainBaseCfg


Configuration for a pyramid sloped height field terrain.


Attributes:


slope_rangeslope_range The slope of the terrain (in radians). platform_widthplatform_width The width of the square platform at the center of the terrain. invertedinverted Whether the pyramid is inverted. proportionproportion Proportion of the terrain to generate. sizesize The width (along x) and length (along y) of the terrain (in m). flat_patch_samplingflat_patch_sampling Dictionary of configurations for sampling flat patches on the sub-terrain. border_widthborder_width The width of the border/padding around the terrain (in m). horizontal_scalehorizontal_scale The discretization of the terrain along the x and y axes (in m). vertical_scalevertical_scale The discretization of the terrain along the z axis (in m). slope_thresholdslope_threshold The slope threshold above which surfaces are made vertical.


```python
slope_rangeslope_rangeslope_range::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The slope of the terrain (in radians).


```python
platform_widthplatform_widthplatform_width::: floatfloat
```

The width of the square platform at the center of the terrain. Defaults to 1.0.


```python
invertedinvertedinverted::: boolbool
```

Whether the pyramid is inverted. Defaults to False.


If True, the terrain is inverted such that the platform is at the bottom and the slopes are upwards.


```python
proportionproportionproportion::: floatfloat
```

Proportion of the terrain to generate. Defaults to 1.0.


This is used to generate a mix of terrains. The proportion corresponds to the probability of sampling the particular terrain. For example, if there are two terrains, A and B, with proportions 0.3 and 0.7, respectively, then the probability of sampling terrain A is 0.3 and the probability of sampling terrain B is 0.7.


```python
sizesizesize::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The width (along x) and length (along y) of the terrain (in m). Defaults to (10.0, 10.0).


In case the TerrainImporterCfgTerrainImporterCfg is used, this parameter gets overridden by isaaclab.scene.TerrainImporterCfg.size attribute.


```python
flat_patch_samplingflat_patch_samplingflat_patch_sampling::: dictdict[[[strstr,,, FlatPatchSamplingCfgFlatPatchSamplingCfg]]] ||| NoneNone
```

Dictionary of configurations for sampling flat patches on the sub-terrain. Defaults to None, in which case no flat patch sampling is performed.


The keys correspond to the name of the flat patch sampling configuration and the values are the corresponding configurations.


```python
border_widthborder_widthborder_width::: floatfloat
```

The width of the border/padding around the terrain (in m). Defaults to 0.0.


The border width is subtracted from the sizesize of the terrain. If non-zero, it must be greater than or equal to the horizontal scale.


```python
horizontal_scalehorizontal_scalehorizontal_scale::: floatfloat
```

The discretization of the terrain along the x and y axes (in m). Defaults to 0.1.


```python
vertical_scalevertical_scalevertical_scale::: floatfloat
```

The discretization of the terrain along the z axis (in m). Defaults to 0.005.


```python
slope_thresholdslope_thresholdslope_threshold::: floatfloat ||| NoneNone
```

The slope threshold above which surfaces are made vertical. Defaults to None, in which case no correction is applied.


```python
classclassclass isaaclab.terrains.height_field.hf_terrains_cfg.isaaclab.terrains.height_field.hf_terrains_cfg.isaaclab.terrains.height_field.hf_terrains_cfg.HfInvertedPyramidSlopedTerrainCfgHfInvertedPyramidSlopedTerrainCfgHfInvertedPyramidSlopedTerrainCfg[source][source][source]
```

Bases: HfPyramidSlopedTerrainCfgHfPyramidSlopedTerrainCfg


Configuration for an inverted pyramid sloped height field terrain.


> **Note** This is a subclass of HfPyramidSlopedTerrainCfgHfPyramidSlopedTerrainCfg with invertedinverted set to True. We make it as a separate class to make it easier to distinguish between the two and match the naming convention of the other terrains.


Attributes:


invertedinverted Whether the pyramid is inverted. proportionproportion Proportion of the terrain to generate. sizesize The width (along x) and length (along y) of the terrain (in m). flat_patch_samplingflat_patch_sampling Dictionary of configurations for sampling flat patches on the sub-terrain. border_widthborder_width The width of the border/padding around the terrain (in m). horizontal_scalehorizontal_scale The discretization of the terrain along the x and y axes (in m). vertical_scalevertical_scale The discretization of the terrain along the z axis (in m). slope_thresholdslope_threshold The slope threshold above which surfaces are made vertical. slope_rangeslope_range The slope of the terrain (in radians). platform_widthplatform_width The width of the square platform at the center of the terrain.


```python
invertedinvertedinverted::: boolbool
```

Whether the pyramid is inverted. Defaults to False.


If True, the terrain is inverted such that the platform is at the bottom and the slopes are upwards.


```python
proportionproportionproportion::: floatfloat
```

Proportion of the terrain to generate. Defaults to 1.0.


This is used to generate a mix of terrains. The proportion corresponds to the probability of sampling the particular terrain. For example, if there are two terrains, A and B, with proportions 0.3 and 0.7, respectively, then the probability of sampling terrain A is 0.3 and the probability of sampling terrain B is 0.7.


```python
sizesizesize::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The width (along x) and length (along y) of the terrain (in m). Defaults to (10.0, 10.0).


In case the TerrainImporterCfgTerrainImporterCfg is used, this parameter gets overridden by isaaclab.scene.TerrainImporterCfg.size attribute.


```python
flat_patch_samplingflat_patch_samplingflat_patch_sampling::: dictdict[[[strstr,,, FlatPatchSamplingCfgFlatPatchSamplingCfg]]] ||| NoneNone
```

Dictionary of configurations for sampling flat patches on the sub-terrain. Defaults to None, in which case no flat patch sampling is performed.


The keys correspond to the name of the flat patch sampling configuration and the values are the corresponding configurations.


```python
border_widthborder_widthborder_width::: floatfloat
```

The width of the border/padding around the terrain (in m). Defaults to 0.0.


The border width is subtracted from the sizesize of the terrain. If non-zero, it must be greater than or equal to the horizontal scale.


```python
horizontal_scalehorizontal_scalehorizontal_scale::: floatfloat
```

The discretization of the terrain along the x and y axes (in m). Defaults to 0.1.


```python
vertical_scalevertical_scalevertical_scale::: floatfloat
```

The discretization of the terrain along the z axis (in m). Defaults to 0.005.


```python
slope_thresholdslope_thresholdslope_threshold::: floatfloat ||| NoneNone
```

The slope threshold above which surfaces are made vertical. Defaults to None, in which case no correction is applied.


```python
slope_rangeslope_rangeslope_range::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The slope of the terrain (in radians).


```python
platform_widthplatform_widthplatform_width::: floatfloat
```

The width of the square platform at the center of the terrain. Defaults to 1.0.


### Pyramid Stairs Terrain


```python
isaaclab.terrains.height_field.hf_terrains.isaaclab.terrains.height_field.hf_terrains.isaaclab.terrains.height_field.hf_terrains.pyramid_stairs_terrainpyramid_stairs_terrainpyramid_stairs_terrain((difficultydifficultydifficulty::: floatfloatfloat, cfgcfgcfg::: hf_terrains_cfg.HfPyramidStairsTerrainCfghf_terrains_cfg.HfPyramidStairsTerrainCfghf_terrains_cfg.HfPyramidStairsTerrainCfg)) → np.ndarray→→ np.ndarraynp.ndarraynp.ndarray[source][source][source]
```

Generate a terrain with a pyramid stair pattern.


The terrain is a pyramid stair pattern which trims to a flat platform at the center of the terrain.


If the cfg.inverted flag is set to TrueTrue, the terrain is inverted such that the platform is at the bottom.


**Parameters:**
 — difficulty – The difficulty of the terrain. This is a value between 0 and 1. cfg – The configuration for the terrain.


**Returns:**
 — The height field of the terrain as a 2D numpy array with discretized heights. The shape of the array is (width, length), where width and length are the number of points along the x and y axis, respectively.


```python
classclassclass isaaclab.terrains.height_field.hf_terrains_cfg.isaaclab.terrains.height_field.hf_terrains_cfg.isaaclab.terrains.height_field.hf_terrains_cfg.HfPyramidStairsTerrainCfgHfPyramidStairsTerrainCfgHfPyramidStairsTerrainCfg[source][source][source]
```

Bases: HfTerrainBaseCfgHfTerrainBaseCfg


Configuration for a pyramid stairs height field terrain.


Attributes:


step_height_rangestep_height_range The minimum and maximum height of the steps (in m). step_widthstep_width The width of the steps (in m). platform_widthplatform_width The width of the square platform at the center of the terrain. invertedinverted Whether the pyramid stairs is inverted. proportionproportion Proportion of the terrain to generate. sizesize The width (along x) and length (along y) of the terrain (in m). flat_patch_samplingflat_patch_sampling Dictionary of configurations for sampling flat patches on the sub-terrain. border_widthborder_width The width of the border/padding around the terrain (in m). horizontal_scalehorizontal_scale The discretization of the terrain along the x and y axes (in m). vertical_scalevertical_scale The discretization of the terrain along the z axis (in m). slope_thresholdslope_threshold The slope threshold above which surfaces are made vertical.


```python
step_height_rangestep_height_rangestep_height_range::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The minimum and maximum height of the steps (in m).


```python
step_widthstep_widthstep_width::: floatfloat
```

The width of the steps (in m).


```python
platform_widthplatform_widthplatform_width::: floatfloat
```

The width of the square platform at the center of the terrain. Defaults to 1.0.


```python
invertedinvertedinverted::: boolbool
```

Whether the pyramid stairs is inverted. Defaults to False.


If True, the terrain is inverted such that the platform is at the bottom and the stairs are upwards.


```python
proportionproportionproportion::: floatfloat
```

Proportion of the terrain to generate. Defaults to 1.0.


This is used to generate a mix of terrains. The proportion corresponds to the probability of sampling the particular terrain. For example, if there are two terrains, A and B, with proportions 0.3 and 0.7, respectively, then the probability of sampling terrain A is 0.3 and the probability of sampling terrain B is 0.7.


```python
sizesizesize::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The width (along x) and length (along y) of the terrain (in m). Defaults to (10.0, 10.0).


In case the TerrainImporterCfgTerrainImporterCfg is used, this parameter gets overridden by isaaclab.scene.TerrainImporterCfg.size attribute.


```python
flat_patch_samplingflat_patch_samplingflat_patch_sampling::: dictdict[[[strstr,,, FlatPatchSamplingCfgFlatPatchSamplingCfg]]] ||| NoneNone
```

Dictionary of configurations for sampling flat patches on the sub-terrain. Defaults to None, in which case no flat patch sampling is performed.


The keys correspond to the name of the flat patch sampling configuration and the values are the corresponding configurations.


```python
border_widthborder_widthborder_width::: floatfloat
```

The width of the border/padding around the terrain (in m). Defaults to 0.0.


The border width is subtracted from the sizesize of the terrain. If non-zero, it must be greater than or equal to the horizontal scale.


```python
horizontal_scalehorizontal_scalehorizontal_scale::: floatfloat
```

The discretization of the terrain along the x and y axes (in m). Defaults to 0.1.


```python
vertical_scalevertical_scalevertical_scale::: floatfloat
```

The discretization of the terrain along the z axis (in m). Defaults to 0.005.


```python
slope_thresholdslope_thresholdslope_threshold::: floatfloat ||| NoneNone
```

The slope threshold above which surfaces are made vertical. Defaults to None, in which case no correction is applied.


```python
classclassclass isaaclab.terrains.height_field.hf_terrains_cfg.isaaclab.terrains.height_field.hf_terrains_cfg.isaaclab.terrains.height_field.hf_terrains_cfg.HfInvertedPyramidStairsTerrainCfgHfInvertedPyramidStairsTerrainCfgHfInvertedPyramidStairsTerrainCfg[source][source][source]
```

Bases: HfPyramidStairsTerrainCfgHfPyramidStairsTerrainCfg


Configuration for an inverted pyramid stairs height field terrain.


> **Note** This is a subclass of HfPyramidStairsTerrainCfgHfPyramidStairsTerrainCfg with invertedinverted set to True. We make it as a separate class to make it easier to distinguish between the two and match the naming convention of the other terrains.


Attributes:


invertedinverted Whether the pyramid stairs is inverted. proportionproportion Proportion of the terrain to generate. sizesize The width (along x) and length (along y) of the terrain (in m). flat_patch_samplingflat_patch_sampling Dictionary of configurations for sampling flat patches on the sub-terrain. border_widthborder_width The width of the border/padding around the terrain (in m). horizontal_scalehorizontal_scale The discretization of the terrain along the x and y axes (in m). vertical_scalevertical_scale The discretization of the terrain along the z axis (in m). slope_thresholdslope_threshold The slope threshold above which surfaces are made vertical. step_height_rangestep_height_range The minimum and maximum height of the steps (in m). step_widthstep_width The width of the steps (in m). platform_widthplatform_width The width of the square platform at the center of the terrain.


```python
invertedinvertedinverted::: boolbool
```

Whether the pyramid stairs is inverted. Defaults to False.


If True, the terrain is inverted such that the platform is at the bottom and the stairs are upwards.


```python
proportionproportionproportion::: floatfloat
```

Proportion of the terrain to generate. Defaults to 1.0.


This is used to generate a mix of terrains. The proportion corresponds to the probability of sampling the particular terrain. For example, if there are two terrains, A and B, with proportions 0.3 and 0.7, respectively, then the probability of sampling terrain A is 0.3 and the probability of sampling terrain B is 0.7.


```python
sizesizesize::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The width (along x) and length (along y) of the terrain (in m). Defaults to (10.0, 10.0).


In case the TerrainImporterCfgTerrainImporterCfg is used, this parameter gets overridden by isaaclab.scene.TerrainImporterCfg.size attribute.


```python
flat_patch_samplingflat_patch_samplingflat_patch_sampling::: dictdict[[[strstr,,, FlatPatchSamplingCfgFlatPatchSamplingCfg]]] ||| NoneNone
```

Dictionary of configurations for sampling flat patches on the sub-terrain. Defaults to None, in which case no flat patch sampling is performed.


The keys correspond to the name of the flat patch sampling configuration and the values are the corresponding configurations.


```python
border_widthborder_widthborder_width::: floatfloat
```

The width of the border/padding around the terrain (in m). Defaults to 0.0.


The border width is subtracted from the sizesize of the terrain. If non-zero, it must be greater than or equal to the horizontal scale.


```python
horizontal_scalehorizontal_scalehorizontal_scale::: floatfloat
```

The discretization of the terrain along the x and y axes (in m). Defaults to 0.1.


```python
vertical_scalevertical_scalevertical_scale::: floatfloat
```

The discretization of the terrain along the z axis (in m). Defaults to 0.005.


```python
slope_thresholdslope_thresholdslope_threshold::: floatfloat ||| NoneNone
```

The slope threshold above which surfaces are made vertical. Defaults to None, in which case no correction is applied.


```python
step_height_rangestep_height_rangestep_height_range::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The minimum and maximum height of the steps (in m).


```python
step_widthstep_widthstep_width::: floatfloat
```

The width of the steps (in m).


```python
platform_widthplatform_widthplatform_width::: floatfloat
```

The width of the square platform at the center of the terrain. Defaults to 1.0.


### Discrete Obstacles Terrain


```python
isaaclab.terrains.height_field.hf_terrains.isaaclab.terrains.height_field.hf_terrains.isaaclab.terrains.height_field.hf_terrains.discrete_obstacles_terraindiscrete_obstacles_terraindiscrete_obstacles_terrain((difficultydifficultydifficulty::: floatfloatfloat, cfgcfgcfg::: hf_terrains_cfg.HfDiscreteObstaclesTerrainCfghf_terrains_cfg.HfDiscreteObstaclesTerrainCfghf_terrains_cfg.HfDiscreteObstaclesTerrainCfg)) → np.ndarray→→ np.ndarraynp.ndarraynp.ndarray[source][source][source]
```

Generate a terrain with randomly generated obstacles as pillars with positive and negative heights.


The terrain is a flat platform at the center of the terrain with randomly generated obstacles as pillars with positive and negative height. The obstacles are randomly generated cuboids with a random width and height. They are placed randomly on the terrain with a minimum distance of cfg.platform_width from the center of the terrain.


**Parameters:**
 — difficulty – The difficulty of the terrain. This is a value between 0 and 1. cfg – The configuration for the terrain.


**Returns:**
 — The height field of the terrain as a 2D numpy array with discretized heights. The shape of the array is (width, length), where width and length are the number of points along the x and y axis, respectively.


```python
classclassclass isaaclab.terrains.height_field.hf_terrains_cfg.isaaclab.terrains.height_field.hf_terrains_cfg.isaaclab.terrains.height_field.hf_terrains_cfg.HfDiscreteObstaclesTerrainCfgHfDiscreteObstaclesTerrainCfgHfDiscreteObstaclesTerrainCfg[source][source][source]
```

Bases: HfTerrainBaseCfgHfTerrainBaseCfg


Configuration for a discrete obstacles height field terrain.


Attributes:


obstacle_height_modeobstacle_height_mode The mode to use for the obstacle height. proportionproportion Proportion of the terrain to generate. sizesize The width (along x) and length (along y) of the terrain (in m). flat_patch_samplingflat_patch_sampling Dictionary of configurations for sampling flat patches on the sub-terrain. border_widthborder_width The width of the border/padding around the terrain (in m). horizontal_scalehorizontal_scale The discretization of the terrain along the x and y axes (in m). vertical_scalevertical_scale The discretization of the terrain along the z axis (in m). slope_thresholdslope_threshold The slope threshold above which surfaces are made vertical. obstacle_width_rangeobstacle_width_range The minimum and maximum width of the obstacles (in m). obstacle_height_rangeobstacle_height_range The minimum and maximum height of the obstacles (in m). num_obstaclesnum_obstacles The number of obstacles to generate. platform_widthplatform_width The width of the square platform at the center of the terrain.


```python
obstacle_height_modeobstacle_height_modeobstacle_height_mode::: strstr
```

The mode to use for the obstacle height. Defaults to “choice”.


The following modes are supported: “choice”, “fixed”.


```python
proportionproportionproportion::: floatfloat
```

Proportion of the terrain to generate. Defaults to 1.0.


This is used to generate a mix of terrains. The proportion corresponds to the probability of sampling the particular terrain. For example, if there are two terrains, A and B, with proportions 0.3 and 0.7, respectively, then the probability of sampling terrain A is 0.3 and the probability of sampling terrain B is 0.7.


```python
sizesizesize::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The width (along x) and length (along y) of the terrain (in m). Defaults to (10.0, 10.0).


In case the TerrainImporterCfgTerrainImporterCfg is used, this parameter gets overridden by isaaclab.scene.TerrainImporterCfg.size attribute.


```python
flat_patch_samplingflat_patch_samplingflat_patch_sampling::: dictdict[[[strstr,,, FlatPatchSamplingCfgFlatPatchSamplingCfg]]] ||| NoneNone
```

Dictionary of configurations for sampling flat patches on the sub-terrain. Defaults to None, in which case no flat patch sampling is performed.


The keys correspond to the name of the flat patch sampling configuration and the values are the corresponding configurations.


```python
border_widthborder_widthborder_width::: floatfloat
```

The width of the border/padding around the terrain (in m). Defaults to 0.0.


The border width is subtracted from the sizesize of the terrain. If non-zero, it must be greater than or equal to the horizontal scale.


```python
horizontal_scalehorizontal_scalehorizontal_scale::: floatfloat
```

The discretization of the terrain along the x and y axes (in m). Defaults to 0.1.


```python
vertical_scalevertical_scalevertical_scale::: floatfloat
```

The discretization of the terrain along the z axis (in m). Defaults to 0.005.


```python
slope_thresholdslope_thresholdslope_threshold::: floatfloat ||| NoneNone
```

The slope threshold above which surfaces are made vertical. Defaults to None, in which case no correction is applied.


```python
obstacle_width_rangeobstacle_width_rangeobstacle_width_range::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The minimum and maximum width of the obstacles (in m).


```python
obstacle_height_rangeobstacle_height_rangeobstacle_height_range::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The minimum and maximum height of the obstacles (in m).


```python
num_obstaclesnum_obstaclesnum_obstacles::: intint
```

The number of obstacles to generate.


```python
platform_widthplatform_widthplatform_width::: floatfloat
```

The width of the square platform at the center of the terrain. Defaults to 1.0.


### Wave Terrain


```python
isaaclab.terrains.height_field.hf_terrains.isaaclab.terrains.height_field.hf_terrains.isaaclab.terrains.height_field.hf_terrains.wave_terrainwave_terrainwave_terrain((difficultydifficultydifficulty::: floatfloatfloat, cfgcfgcfg::: hf_terrains_cfg.HfWaveTerrainCfghf_terrains_cfg.HfWaveTerrainCfghf_terrains_cfg.HfWaveTerrainCfg)) → np.ndarray→→ np.ndarraynp.ndarraynp.ndarray[source][source][source]
```

Generate a terrain with a wave pattern.


The terrain is a flat platform at the center of the terrain with a wave pattern. The wave pattern is generated by adding sinusoidal waves based on the number of waves and the amplitude of the waves.


The height of the terrain at a point \((x, y)\) is given by:


$$
\[h(x, y) =  A \left(\sin\left(\frac{2 \pi x}{\lambda}\right) + \cos\left(\frac{2 \pi y}{\lambda}\right) \right)\]
$$

where \(A\) is the amplitude of the waves, \(\lambda\) is the wavelength of the waves.


**Parameters:**
 — difficulty – The difficulty of the terrain. This is a value between 0 and 1. cfg – The configuration for the terrain.


**Returns:**
 — The height field of the terrain as a 2D numpy array with discretized heights. The shape of the array is (width, length), where width and length are the number of points along the x and y axis, respectively.


**Raises:**
 — ValueErrorValueError – When the number of waves is non-positive.


```python
classclassclass isaaclab.terrains.height_field.hf_terrains_cfg.isaaclab.terrains.height_field.hf_terrains_cfg.isaaclab.terrains.height_field.hf_terrains_cfg.HfWaveTerrainCfgHfWaveTerrainCfgHfWaveTerrainCfg[source][source][source]
```

Bases: HfTerrainBaseCfgHfTerrainBaseCfg


Configuration for a wave height field terrain.


Attributes:


proportionproportion Proportion of the terrain to generate. sizesize The width (along x) and length (along y) of the terrain (in m). flat_patch_samplingflat_patch_sampling Dictionary of configurations for sampling flat patches on the sub-terrain. border_widthborder_width The width of the border/padding around the terrain (in m). horizontal_scalehorizontal_scale The discretization of the terrain along the x and y axes (in m). vertical_scalevertical_scale The discretization of the terrain along the z axis (in m). slope_thresholdslope_threshold The slope threshold above which surfaces are made vertical. amplitude_rangeamplitude_range The minimum and maximum amplitude of the wave (in m). num_wavesnum_waves The number of waves to generate.


```python
proportionproportionproportion::: floatfloat
```

Proportion of the terrain to generate. Defaults to 1.0.


This is used to generate a mix of terrains. The proportion corresponds to the probability of sampling the particular terrain. For example, if there are two terrains, A and B, with proportions 0.3 and 0.7, respectively, then the probability of sampling terrain A is 0.3 and the probability of sampling terrain B is 0.7.


```python
sizesizesize::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The width (along x) and length (along y) of the terrain (in m). Defaults to (10.0, 10.0).


In case the TerrainImporterCfgTerrainImporterCfg is used, this parameter gets overridden by isaaclab.scene.TerrainImporterCfg.size attribute.


```python
flat_patch_samplingflat_patch_samplingflat_patch_sampling::: dictdict[[[strstr,,, FlatPatchSamplingCfgFlatPatchSamplingCfg]]] ||| NoneNone
```

Dictionary of configurations for sampling flat patches on the sub-terrain. Defaults to None, in which case no flat patch sampling is performed.


The keys correspond to the name of the flat patch sampling configuration and the values are the corresponding configurations.


```python
border_widthborder_widthborder_width::: floatfloat
```

The width of the border/padding around the terrain (in m). Defaults to 0.0.


The border width is subtracted from the sizesize of the terrain. If non-zero, it must be greater than or equal to the horizontal scale.


```python
horizontal_scalehorizontal_scalehorizontal_scale::: floatfloat
```

The discretization of the terrain along the x and y axes (in m). Defaults to 0.1.


```python
vertical_scalevertical_scalevertical_scale::: floatfloat
```

The discretization of the terrain along the z axis (in m). Defaults to 0.005.


```python
slope_thresholdslope_thresholdslope_threshold::: floatfloat ||| NoneNone
```

The slope threshold above which surfaces are made vertical. Defaults to None, in which case no correction is applied.


```python
amplitude_rangeamplitude_rangeamplitude_range::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The minimum and maximum amplitude of the wave (in m).


```python
num_wavesnum_wavesnum_waves::: intint
```

The number of waves to generate. Defaults to 1.


### Stepping Stones Terrain


```python
isaaclab.terrains.height_field.hf_terrains.isaaclab.terrains.height_field.hf_terrains.isaaclab.terrains.height_field.hf_terrains.stepping_stones_terrainstepping_stones_terrainstepping_stones_terrain((difficultydifficultydifficulty::: floatfloatfloat, cfgcfgcfg::: hf_terrains_cfg.HfSteppingStonesTerrainCfghf_terrains_cfg.HfSteppingStonesTerrainCfghf_terrains_cfg.HfSteppingStonesTerrainCfg)) → np.ndarray→→ np.ndarraynp.ndarraynp.ndarray[source][source][source]
```

Generate a terrain with a stepping stones pattern.


The terrain is a stepping stones pattern which trims to a flat platform at the center of the terrain.


**Parameters:**
 — difficulty – The difficulty of the terrain. This is a value between 0 and 1. cfg – The configuration for the terrain.


**Returns:**
 — The height field of the terrain as a 2D numpy array with discretized heights. The shape of the array is (width, length), where width and length are the number of points along the x and y axis, respectively.


```python
classclassclass isaaclab.terrains.height_field.hf_terrains_cfg.isaaclab.terrains.height_field.hf_terrains_cfg.isaaclab.terrains.height_field.hf_terrains_cfg.HfSteppingStonesTerrainCfgHfSteppingStonesTerrainCfgHfSteppingStonesTerrainCfg[source][source][source]
```

Bases: HfTerrainBaseCfgHfTerrainBaseCfg


Configuration for a stepping stones height field terrain.


Attributes:


proportionproportion Proportion of the terrain to generate. sizesize The width (along x) and length (along y) of the terrain (in m). flat_patch_samplingflat_patch_sampling Dictionary of configurations for sampling flat patches on the sub-terrain. border_widthborder_width The width of the border/padding around the terrain (in m). horizontal_scalehorizontal_scale The discretization of the terrain along the x and y axes (in m). vertical_scalevertical_scale The discretization of the terrain along the z axis (in m). slope_thresholdslope_threshold The slope threshold above which surfaces are made vertical. stone_height_maxstone_height_max The maximum height of the stones (in m). stone_width_rangestone_width_range The minimum and maximum width of the stones (in m). stone_distance_rangestone_distance_range The minimum and maximum distance between stones (in m). holes_depthholes_depth The depth of the holes (negative obstacles). platform_widthplatform_width The width of the square platform at the center of the terrain.


```python
proportionproportionproportion::: floatfloat
```

Proportion of the terrain to generate. Defaults to 1.0.


This is used to generate a mix of terrains. The proportion corresponds to the probability of sampling the particular terrain. For example, if there are two terrains, A and B, with proportions 0.3 and 0.7, respectively, then the probability of sampling terrain A is 0.3 and the probability of sampling terrain B is 0.7.


```python
sizesizesize::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The width (along x) and length (along y) of the terrain (in m). Defaults to (10.0, 10.0).


In case the TerrainImporterCfgTerrainImporterCfg is used, this parameter gets overridden by isaaclab.scene.TerrainImporterCfg.size attribute.


```python
flat_patch_samplingflat_patch_samplingflat_patch_sampling::: dictdict[[[strstr,,, FlatPatchSamplingCfgFlatPatchSamplingCfg]]] ||| NoneNone
```

Dictionary of configurations for sampling flat patches on the sub-terrain. Defaults to None, in which case no flat patch sampling is performed.


The keys correspond to the name of the flat patch sampling configuration and the values are the corresponding configurations.


```python
border_widthborder_widthborder_width::: floatfloat
```

The width of the border/padding around the terrain (in m). Defaults to 0.0.


The border width is subtracted from the sizesize of the terrain. If non-zero, it must be greater than or equal to the horizontal scale.


```python
horizontal_scalehorizontal_scalehorizontal_scale::: floatfloat
```

The discretization of the terrain along the x and y axes (in m). Defaults to 0.1.


```python
vertical_scalevertical_scalevertical_scale::: floatfloat
```

The discretization of the terrain along the z axis (in m). Defaults to 0.005.


```python
slope_thresholdslope_thresholdslope_threshold::: floatfloat ||| NoneNone
```

The slope threshold above which surfaces are made vertical. Defaults to None, in which case no correction is applied.


```python
stone_height_maxstone_height_maxstone_height_max::: floatfloat
```

The maximum height of the stones (in m).


```python
stone_width_rangestone_width_rangestone_width_range::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The minimum and maximum width of the stones (in m).


```python
stone_distance_rangestone_distance_rangestone_distance_range::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The minimum and maximum distance between stones (in m).


```python
holes_depthholes_depthholes_depth::: floatfloat
```

The depth of the holes (negative obstacles). Defaults to -10.0.


```python
platform_widthplatform_widthplatform_width::: floatfloat
```

The width of the square platform at the center of the terrain. Defaults to 1.0.


## Trimesh terrains


This sub-module provides methods to create different terrains using the
`
trimesh
`
 library.


In contrast to the height-field representation, the trimesh representation does not
create arbitrarily small triangles. Instead, the terrain is represented as a single
tri-mesh primitive. Thus, this representation is more computationally and memory
efficient than the height-field representation, but it is not as flexible.


### Flat terrain


```python
isaaclab.terrains.trimesh.mesh_terrains.isaaclab.terrains.trimesh.mesh_terrains.isaaclab.terrains.trimesh.mesh_terrains.flat_terrainflat_terrainflat_terrain((difficultydifficultydifficulty::: floatfloatfloat, cfgcfgcfg::: mesh_terrains_cfg.MeshPlaneTerrainCfgmesh_terrains_cfg.MeshPlaneTerrainCfgmesh_terrains_cfg.MeshPlaneTerrainCfg)) → tuple[list[trimesh.Trimesh], np.ndarray]→→ tuple[list[trimesh.Trimesh], np.ndarray]tupletuple[[[listlist[[[trimesh.Trimeshtrimesh.Trimesh]]],,, np.ndarraynp.ndarray]]][source][source][source]
```

Generate a flat terrain as a plane.


> **Note** The difficulty parameter is ignored for this terrain.


**Parameters:**
 — difficulty – The difficulty of the terrain. This is a value between 0 and 1. cfg – The configuration for the terrain.


**Returns:**
 — A tuple containing the tri-mesh of the terrain and the origin of the terrain (in m).


```python
classclassclass isaaclab.terrains.trimesh.mesh_terrains_cfg.isaaclab.terrains.trimesh.mesh_terrains_cfg.isaaclab.terrains.trimesh.mesh_terrains_cfg.MeshPlaneTerrainCfgMeshPlaneTerrainCfgMeshPlaneTerrainCfg[source][source][source]
```

Bases: SubTerrainBaseCfgSubTerrainBaseCfg


Configuration for a plane mesh terrain.


Attributes:


proportionproportion Proportion of the terrain to generate. sizesize The width (along x) and length (along y) of the terrain (in m). flat_patch_samplingflat_patch_sampling Dictionary of configurations for sampling flat patches on the sub-terrain.


```python
proportionproportionproportion::: floatfloat
```

Proportion of the terrain to generate. Defaults to 1.0.


This is used to generate a mix of terrains. The proportion corresponds to the probability of sampling the particular terrain. For example, if there are two terrains, A and B, with proportions 0.3 and 0.7, respectively, then the probability of sampling terrain A is 0.3 and the probability of sampling terrain B is 0.7.


```python
sizesizesize::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The width (along x) and length (along y) of the terrain (in m). Defaults to (10.0, 10.0).


In case the TerrainImporterCfgTerrainImporterCfg is used, this parameter gets overridden by isaaclab.scene.TerrainImporterCfg.size attribute.


```python
flat_patch_samplingflat_patch_samplingflat_patch_sampling::: dictdict[[[strstr,,, FlatPatchSamplingCfgFlatPatchSamplingCfg]]] ||| NoneNone
```

Dictionary of configurations for sampling flat patches on the sub-terrain. Defaults to None, in which case no flat patch sampling is performed.


The keys correspond to the name of the flat patch sampling configuration and the values are the corresponding configurations.


### Pyramid terrain


```python
isaaclab.terrains.trimesh.mesh_terrains.isaaclab.terrains.trimesh.mesh_terrains.isaaclab.terrains.trimesh.mesh_terrains.pyramid_stairs_terrainpyramid_stairs_terrainpyramid_stairs_terrain((difficultydifficultydifficulty::: floatfloatfloat, cfgcfgcfg::: mesh_terrains_cfg.MeshPyramidStairsTerrainCfgmesh_terrains_cfg.MeshPyramidStairsTerrainCfgmesh_terrains_cfg.MeshPyramidStairsTerrainCfg)) → tuple[list[trimesh.Trimesh], np.ndarray]→→ tuple[list[trimesh.Trimesh], np.ndarray]tupletuple[[[listlist[[[trimesh.Trimeshtrimesh.Trimesh]]],,, np.ndarraynp.ndarray]]][source][source][source]
```

Generate a terrain with a pyramid stair pattern.


The terrain is a pyramid stair pattern which trims to a flat platform at the center of the terrain.


If cfg.holes is True, the terrain will have pyramid stairs of length or width cfg.platform_width (depending on the direction) with no steps in the remaining area. Additionally, no border will be added.


**Parameters:**
 — difficulty – The difficulty of the terrain. This is a value between 0 and 1. cfg – The configuration for the terrain.


**Returns:**
 — A tuple containing the tri-mesh of the terrain and the origin of the terrain (in m).


```python
classclassclass isaaclab.terrains.trimesh.mesh_terrains_cfg.isaaclab.terrains.trimesh.mesh_terrains_cfg.isaaclab.terrains.trimesh.mesh_terrains_cfg.MeshPyramidStairsTerrainCfgMeshPyramidStairsTerrainCfgMeshPyramidStairsTerrainCfg[source][source][source]
```

Bases: SubTerrainBaseCfgSubTerrainBaseCfg


Configuration for a pyramid stair mesh terrain.


Attributes:


border_widthborder_width The width of the border around the terrain (in m). step_height_rangestep_height_range The minimum and maximum height of the steps (in m). step_widthstep_width The width of the steps (in m). platform_widthplatform_width The width of the square platform at the center of the terrain. holesholes If True, the terrain will have holes in the steps. proportionproportion Proportion of the terrain to generate. sizesize The width (along x) and length (along y) of the terrain (in m). flat_patch_samplingflat_patch_sampling Dictionary of configurations for sampling flat patches on the sub-terrain.


```python
border_widthborder_widthborder_width::: floatfloat
```

The width of the border around the terrain (in m). Defaults to 0.0.


The border is a flat terrain with the same height as the terrain.


```python
step_height_rangestep_height_rangestep_height_range::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The minimum and maximum height of the steps (in m).


```python
step_widthstep_widthstep_width::: floatfloat
```

The width of the steps (in m).


```python
platform_widthplatform_widthplatform_width::: floatfloat
```

The width of the square platform at the center of the terrain. Defaults to 1.0.


```python
holesholesholes::: boolbool
```

If True, the terrain will have holes in the steps. Defaults to False.


If holesholes is True, the terrain will have pyramid stairs of length or width platform_widthplatform_width (depending on the direction) with no steps in the remaining area. Additionally, no border will be added.


```python
proportionproportionproportion::: floatfloat
```

Proportion of the terrain to generate. Defaults to 1.0.


This is used to generate a mix of terrains. The proportion corresponds to the probability of sampling the particular terrain. For example, if there are two terrains, A and B, with proportions 0.3 and 0.7, respectively, then the probability of sampling terrain A is 0.3 and the probability of sampling terrain B is 0.7.


```python
sizesizesize::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The width (along x) and length (along y) of the terrain (in m). Defaults to (10.0, 10.0).


In case the TerrainImporterCfgTerrainImporterCfg is used, this parameter gets overridden by isaaclab.scene.TerrainImporterCfg.size attribute.


```python
flat_patch_samplingflat_patch_samplingflat_patch_sampling::: dictdict[[[strstr,,, FlatPatchSamplingCfgFlatPatchSamplingCfg]]] ||| NoneNone
```

Dictionary of configurations for sampling flat patches on the sub-terrain. Defaults to None, in which case no flat patch sampling is performed.


The keys correspond to the name of the flat patch sampling configuration and the values are the corresponding configurations.


### Inverted pyramid terrain


```python
isaaclab.terrains.trimesh.mesh_terrains.isaaclab.terrains.trimesh.mesh_terrains.isaaclab.terrains.trimesh.mesh_terrains.inverted_pyramid_stairs_terraininverted_pyramid_stairs_terraininverted_pyramid_stairs_terrain((difficultydifficultydifficulty::: floatfloatfloat, cfgcfgcfg::: mesh_terrains_cfg.MeshInvertedPyramidStairsTerrainCfgmesh_terrains_cfg.MeshInvertedPyramidStairsTerrainCfgmesh_terrains_cfg.MeshInvertedPyramidStairsTerrainCfg)) → tuple[list[trimesh.Trimesh], np.ndarray]→→ tuple[list[trimesh.Trimesh], np.ndarray]tupletuple[[[listlist[[[trimesh.Trimeshtrimesh.Trimesh]]],,, np.ndarraynp.ndarray]]][source][source][source]
```

Generate a terrain with a inverted pyramid stair pattern.


The terrain is an inverted pyramid stair pattern which trims to a flat platform at the center of the terrain.


If cfg.holes is True, the terrain will have pyramid stairs of length or width cfg.platform_width (depending on the direction) with no steps in the remaining area. Additionally, no border will be added.


**Parameters:**
 — difficulty – The difficulty of the terrain. This is a value between 0 and 1. cfg – The configuration for the terrain.


**Returns:**
 — A tuple containing the tri-mesh of the terrain and the origin of the terrain (in m).


```python
classclassclass isaaclab.terrains.trimesh.mesh_terrains_cfg.isaaclab.terrains.trimesh.mesh_terrains_cfg.isaaclab.terrains.trimesh.mesh_terrains_cfg.MeshInvertedPyramidStairsTerrainCfgMeshInvertedPyramidStairsTerrainCfgMeshInvertedPyramidStairsTerrainCfg[source][source][source]
```

Bases: MeshPyramidStairsTerrainCfgMeshPyramidStairsTerrainCfg


Configuration for an inverted pyramid stair mesh terrain.


> **Note** This is the same as MeshPyramidStairsTerrainCfgMeshPyramidStairsTerrainCfg except that the steps are inverted.


Attributes:


proportionproportion Proportion of the terrain to generate. sizesize The width (along x) and length (along y) of the terrain (in m). flat_patch_samplingflat_patch_sampling Dictionary of configurations for sampling flat patches on the sub-terrain. border_widthborder_width The width of the border around the terrain (in m). step_height_rangestep_height_range The minimum and maximum height of the steps (in m). step_widthstep_width The width of the steps (in m). platform_widthplatform_width The width of the square platform at the center of the terrain. holesholes If True, the terrain will have holes in the steps.


```python
proportionproportionproportion::: floatfloat
```

Proportion of the terrain to generate. Defaults to 1.0.


This is used to generate a mix of terrains. The proportion corresponds to the probability of sampling the particular terrain. For example, if there are two terrains, A and B, with proportions 0.3 and 0.7, respectively, then the probability of sampling terrain A is 0.3 and the probability of sampling terrain B is 0.7.


```python
sizesizesize::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The width (along x) and length (along y) of the terrain (in m). Defaults to (10.0, 10.0).


In case the TerrainImporterCfgTerrainImporterCfg is used, this parameter gets overridden by isaaclab.scene.TerrainImporterCfg.size attribute.


```python
flat_patch_samplingflat_patch_samplingflat_patch_sampling::: dictdict[[[strstr,,, FlatPatchSamplingCfgFlatPatchSamplingCfg]]] ||| NoneNone
```

Dictionary of configurations for sampling flat patches on the sub-terrain. Defaults to None, in which case no flat patch sampling is performed.


The keys correspond to the name of the flat patch sampling configuration and the values are the corresponding configurations.


```python
border_widthborder_widthborder_width::: floatfloat
```

The width of the border around the terrain (in m). Defaults to 0.0.


The border is a flat terrain with the same height as the terrain.


```python
step_height_rangestep_height_rangestep_height_range::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The minimum and maximum height of the steps (in m).


```python
step_widthstep_widthstep_width::: floatfloat
```

The width of the steps (in m).


```python
platform_widthplatform_widthplatform_width::: floatfloat
```

The width of the square platform at the center of the terrain. Defaults to 1.0.


```python
holesholesholes::: boolbool
```

If True, the terrain will have holes in the steps. Defaults to False.


If holesholes is True, the terrain will have pyramid stairs of length or width platform_widthplatform_width (depending on the direction) with no steps in the remaining area. Additionally, no border will be added.


### Random grid terrain


```python
isaaclab.terrains.trimesh.mesh_terrains.isaaclab.terrains.trimesh.mesh_terrains.isaaclab.terrains.trimesh.mesh_terrains.random_grid_terrainrandom_grid_terrainrandom_grid_terrain((difficultydifficultydifficulty::: floatfloatfloat, cfgcfgcfg::: mesh_terrains_cfg.MeshRandomGridTerrainCfgmesh_terrains_cfg.MeshRandomGridTerrainCfgmesh_terrains_cfg.MeshRandomGridTerrainCfg)) → tuple[list[trimesh.Trimesh], np.ndarray]→→ tuple[list[trimesh.Trimesh], np.ndarray]tupletuple[[[listlist[[[trimesh.Trimeshtrimesh.Trimesh]]],,, np.ndarraynp.ndarray]]][source][source][source]
```

Generate a terrain with cells of random heights and fixed width.


The terrain is generated in the x-y plane and has a height of 1.0. It is then divided into a grid of the specified size cfg.grid_width. Each grid cell is then randomly shifted in the z-direction by a value uniformly sampled between cfg.grid_height_range. At the center of the terrain, a platform of the specified width cfg.platform_width is generated.


If cfg.holes is True, the terrain will have randomized grid cells only along the plane extending from the platform (like a plus sign). The remaining area remains empty and no border will be added.


**Parameters:**
 — difficulty – The difficulty of the terrain. This is a value between 0 and 1. cfg – The configuration for the terrain.


**Returns:**
 — A tuple containing the tri-mesh of the terrain and the origin of the terrain (in m).


**Raises:**
 — ValueErrorValueError – If the terrain is not square. This method only supports square terrains. RuntimeErrorRuntimeError – If the grid width is large such that the border width is negative.


```python
classclassclass isaaclab.terrains.trimesh.mesh_terrains_cfg.isaaclab.terrains.trimesh.mesh_terrains_cfg.isaaclab.terrains.trimesh.mesh_terrains_cfg.MeshRandomGridTerrainCfgMeshRandomGridTerrainCfgMeshRandomGridTerrainCfg[source][source][source]
```

Bases: SubTerrainBaseCfgSubTerrainBaseCfg


Configuration for a random grid mesh terrain.


Attributes:


grid_widthgrid_width The width of the grid cells (in m). grid_height_rangegrid_height_range The minimum and maximum height of the grid cells (in m). platform_widthplatform_width The width of the square platform at the center of the terrain. holesholes If True, the terrain will have holes in the steps. proportionproportion Proportion of the terrain to generate. sizesize The width (along x) and length (along y) of the terrain (in m). flat_patch_samplingflat_patch_sampling Dictionary of configurations for sampling flat patches on the sub-terrain.


```python
grid_widthgrid_widthgrid_width::: floatfloat
```

The width of the grid cells (in m).


```python
grid_height_rangegrid_height_rangegrid_height_range::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The minimum and maximum height of the grid cells (in m).


```python
platform_widthplatform_widthplatform_width::: floatfloat
```

The width of the square platform at the center of the terrain. Defaults to 1.0.


```python
holesholesholes::: boolbool
```

If True, the terrain will have holes in the steps. Defaults to False.


If holesholes is True, the terrain will have randomized grid cells only along the plane extending from the platform (like a plus sign). The remaining area remains empty and no border will be added.


```python
proportionproportionproportion::: floatfloat
```

Proportion of the terrain to generate. Defaults to 1.0.


This is used to generate a mix of terrains. The proportion corresponds to the probability of sampling the particular terrain. For example, if there are two terrains, A and B, with proportions 0.3 and 0.7, respectively, then the probability of sampling terrain A is 0.3 and the probability of sampling terrain B is 0.7.


```python
sizesizesize::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The width (along x) and length (along y) of the terrain (in m). Defaults to (10.0, 10.0).


In case the TerrainImporterCfgTerrainImporterCfg is used, this parameter gets overridden by isaaclab.scene.TerrainImporterCfg.size attribute.


```python
flat_patch_samplingflat_patch_samplingflat_patch_sampling::: dictdict[[[strstr,,, FlatPatchSamplingCfgFlatPatchSamplingCfg]]] ||| NoneNone
```

Dictionary of configurations for sampling flat patches on the sub-terrain. Defaults to None, in which case no flat patch sampling is performed.


The keys correspond to the name of the flat patch sampling configuration and the values are the corresponding configurations.


### Rails terrain


```python
isaaclab.terrains.trimesh.mesh_terrains.isaaclab.terrains.trimesh.mesh_terrains.isaaclab.terrains.trimesh.mesh_terrains.rails_terrainrails_terrainrails_terrain((difficultydifficultydifficulty::: floatfloatfloat, cfgcfgcfg::: mesh_terrains_cfg.MeshRailsTerrainCfgmesh_terrains_cfg.MeshRailsTerrainCfgmesh_terrains_cfg.MeshRailsTerrainCfg)) → tuple[list[trimesh.Trimesh], np.ndarray]→→ tuple[list[trimesh.Trimesh], np.ndarray]tupletuple[[[listlist[[[trimesh.Trimeshtrimesh.Trimesh]]],,, np.ndarraynp.ndarray]]][source][source][source]
```

Generate a terrain with box rails as extrusions.


The terrain contains two sets of box rails created as extrusions. The first set (inner rails) is extruded from the platform at the center of the terrain, and the second set is extruded between the first set of rails and the terrain border. Each set of rails is extruded to the same height.


**Parameters:**
 — difficulty – The difficulty of the terrain. this is a value between 0 and 1. cfg – The configuration for the terrain.


**Returns:**
 — A tuple containing the tri-mesh of the terrain and the origin of the terrain (in m).


```python
classclassclass isaaclab.terrains.trimesh.mesh_terrains_cfg.isaaclab.terrains.trimesh.mesh_terrains_cfg.isaaclab.terrains.trimesh.mesh_terrains_cfg.MeshRailsTerrainCfgMeshRailsTerrainCfgMeshRailsTerrainCfg[source][source][source]
```

Bases: SubTerrainBaseCfgSubTerrainBaseCfg


Configuration for a terrain with box rails as extrusions.


Attributes:


rail_thickness_rangerail_thickness_range The thickness of the inner and outer rails (in m). rail_height_rangerail_height_range The minimum and maximum height of the rails (in m). platform_widthplatform_width The width of the square platform at the center of the terrain. proportionproportion Proportion of the terrain to generate. sizesize The width (along x) and length (along y) of the terrain (in m). flat_patch_samplingflat_patch_sampling Dictionary of configurations for sampling flat patches on the sub-terrain.


```python
rail_thickness_rangerail_thickness_rangerail_thickness_range::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The thickness of the inner and outer rails (in m).


```python
rail_height_rangerail_height_rangerail_height_range::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The minimum and maximum height of the rails (in m).


```python
platform_widthplatform_widthplatform_width::: floatfloat
```

The width of the square platform at the center of the terrain. Defaults to 1.0.


```python
proportionproportionproportion::: floatfloat
```

Proportion of the terrain to generate. Defaults to 1.0.


This is used to generate a mix of terrains. The proportion corresponds to the probability of sampling the particular terrain. For example, if there are two terrains, A and B, with proportions 0.3 and 0.7, respectively, then the probability of sampling terrain A is 0.3 and the probability of sampling terrain B is 0.7.


```python
sizesizesize::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The width (along x) and length (along y) of the terrain (in m). Defaults to (10.0, 10.0).


In case the TerrainImporterCfgTerrainImporterCfg is used, this parameter gets overridden by isaaclab.scene.TerrainImporterCfg.size attribute.


```python
flat_patch_samplingflat_patch_samplingflat_patch_sampling::: dictdict[[[strstr,,, FlatPatchSamplingCfgFlatPatchSamplingCfg]]] ||| NoneNone
```

Dictionary of configurations for sampling flat patches on the sub-terrain. Defaults to None, in which case no flat patch sampling is performed.


The keys correspond to the name of the flat patch sampling configuration and the values are the corresponding configurations.


### Pit terrain


```python
isaaclab.terrains.trimesh.mesh_terrains.isaaclab.terrains.trimesh.mesh_terrains.isaaclab.terrains.trimesh.mesh_terrains.pit_terrainpit_terrainpit_terrain((difficultydifficultydifficulty::: floatfloatfloat, cfgcfgcfg::: mesh_terrains_cfg.MeshPitTerrainCfgmesh_terrains_cfg.MeshPitTerrainCfgmesh_terrains_cfg.MeshPitTerrainCfg)) → tuple[list[trimesh.Trimesh], np.ndarray]→→ tuple[list[trimesh.Trimesh], np.ndarray]tupletuple[[[listlist[[[trimesh.Trimeshtrimesh.Trimesh]]],,, np.ndarraynp.ndarray]]][source][source][source]
```

Generate a terrain with a pit with levels (stairs) leading out of the pit.


The terrain contains a platform at the center and a staircase leading out of the pit. The staircase is a series of steps that are aligned along the x- and y- axis. The steps are created by extruding a ring along the x- and y- axis. If is_double_pit is True, the pit contains two levels.


**Parameters:**
 — difficulty – The difficulty of the terrain. This is a value between 0 and 1. cfg – The configuration for the terrain.


**Returns:**
 — A tuple containing the tri-mesh of the terrain and the origin of the terrain (in m).


```python
classclassclass isaaclab.terrains.trimesh.mesh_terrains_cfg.isaaclab.terrains.trimesh.mesh_terrains_cfg.isaaclab.terrains.trimesh.mesh_terrains_cfg.MeshPitTerrainCfgMeshPitTerrainCfgMeshPitTerrainCfg[source][source][source]
```

Bases: SubTerrainBaseCfgSubTerrainBaseCfg


Configuration for a terrain with a pit that leads out of the pit.


Attributes:


pit_depth_rangepit_depth_range The minimum and maximum height of the pit (in m). platform_widthplatform_width The width of the square platform at the center of the terrain. double_pitdouble_pit If True, the pit contains two levels of stairs. proportionproportion Proportion of the terrain to generate. sizesize The width (along x) and length (along y) of the terrain (in m). flat_patch_samplingflat_patch_sampling Dictionary of configurations for sampling flat patches on the sub-terrain.


```python
pit_depth_rangepit_depth_rangepit_depth_range::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The minimum and maximum height of the pit (in m).


```python
platform_widthplatform_widthplatform_width::: floatfloat
```

The width of the square platform at the center of the terrain. Defaults to 1.0.


```python
double_pitdouble_pitdouble_pit::: boolbool
```

If True, the pit contains two levels of stairs. Defaults to False.


```python
proportionproportionproportion::: floatfloat
```

Proportion of the terrain to generate. Defaults to 1.0.


This is used to generate a mix of terrains. The proportion corresponds to the probability of sampling the particular terrain. For example, if there are two terrains, A and B, with proportions 0.3 and 0.7, respectively, then the probability of sampling terrain A is 0.3 and the probability of sampling terrain B is 0.7.


```python
sizesizesize::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The width (along x) and length (along y) of the terrain (in m). Defaults to (10.0, 10.0).


In case the TerrainImporterCfgTerrainImporterCfg is used, this parameter gets overridden by isaaclab.scene.TerrainImporterCfg.size attribute.


```python
flat_patch_samplingflat_patch_samplingflat_patch_sampling::: dictdict[[[strstr,,, FlatPatchSamplingCfgFlatPatchSamplingCfg]]] ||| NoneNone
```

Dictionary of configurations for sampling flat patches on the sub-terrain. Defaults to None, in which case no flat patch sampling is performed.


The keys correspond to the name of the flat patch sampling configuration and the values are the corresponding configurations.


### Box terrain


```python
isaaclab.terrains.trimesh.mesh_terrains.isaaclab.terrains.trimesh.mesh_terrains.isaaclab.terrains.trimesh.mesh_terrains.box_terrainbox_terrainbox_terrain((difficultydifficultydifficulty::: floatfloatfloat, cfgcfgcfg::: mesh_terrains_cfg.MeshBoxTerrainCfgmesh_terrains_cfg.MeshBoxTerrainCfgmesh_terrains_cfg.MeshBoxTerrainCfg)) → tuple[list[trimesh.Trimesh], np.ndarray]→→ tuple[list[trimesh.Trimesh], np.ndarray]tupletuple[[[listlist[[[trimesh.Trimeshtrimesh.Trimesh]]],,, np.ndarraynp.ndarray]]][source][source][source]
```

Generate a terrain with boxes (similar to a pyramid).


The terrain has a ground with boxes on top of it that are stacked on top of each other. The boxes are created by extruding a rectangle along the z-axis. If double_box is True, then two boxes of height box_height are stacked on top of each other.


**Parameters:**
 — difficulty – The difficulty of the terrain. This is a value between 0 and 1. cfg – The configuration for the terrain.


**Returns:**
 — A tuple containing the tri-mesh of the terrain and the origin of the terrain (in m).


```python
classclassclass isaaclab.terrains.trimesh.mesh_terrains_cfg.isaaclab.terrains.trimesh.mesh_terrains_cfg.isaaclab.terrains.trimesh.mesh_terrains_cfg.MeshBoxTerrainCfgMeshBoxTerrainCfgMeshBoxTerrainCfg[source][source][source]
```

Bases: SubTerrainBaseCfgSubTerrainBaseCfg


Configuration for a terrain with boxes (similar to a pyramid).


Attributes:


box_height_rangebox_height_range The minimum and maximum height of the box (in m). platform_widthplatform_width The width of the square platform at the center of the terrain. double_boxdouble_box If True, the pit contains two levels of stairs/boxes. proportionproportion Proportion of the terrain to generate. sizesize The width (along x) and length (along y) of the terrain (in m). flat_patch_samplingflat_patch_sampling Dictionary of configurations for sampling flat patches on the sub-terrain.


```python
box_height_rangebox_height_rangebox_height_range::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The minimum and maximum height of the box (in m).


```python
platform_widthplatform_widthplatform_width::: floatfloat
```

The width of the square platform at the center of the terrain. Defaults to 1.0.


```python
double_boxdouble_boxdouble_box::: boolbool
```

If True, the pit contains two levels of stairs/boxes. Defaults to False.


```python
proportionproportionproportion::: floatfloat
```

Proportion of the terrain to generate. Defaults to 1.0.


This is used to generate a mix of terrains. The proportion corresponds to the probability of sampling the particular terrain. For example, if there are two terrains, A and B, with proportions 0.3 and 0.7, respectively, then the probability of sampling terrain A is 0.3 and the probability of sampling terrain B is 0.7.


```python
sizesizesize::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The width (along x) and length (along y) of the terrain (in m). Defaults to (10.0, 10.0).


In case the TerrainImporterCfgTerrainImporterCfg is used, this parameter gets overridden by isaaclab.scene.TerrainImporterCfg.size attribute.


```python
flat_patch_samplingflat_patch_samplingflat_patch_sampling::: dictdict[[[strstr,,, FlatPatchSamplingCfgFlatPatchSamplingCfg]]] ||| NoneNone
```

Dictionary of configurations for sampling flat patches on the sub-terrain. Defaults to None, in which case no flat patch sampling is performed.


The keys correspond to the name of the flat patch sampling configuration and the values are the corresponding configurations.


### Gap terrain


```python
isaaclab.terrains.trimesh.mesh_terrains.isaaclab.terrains.trimesh.mesh_terrains.isaaclab.terrains.trimesh.mesh_terrains.gap_terraingap_terraingap_terrain((difficultydifficultydifficulty::: floatfloatfloat, cfgcfgcfg::: mesh_terrains_cfg.MeshGapTerrainCfgmesh_terrains_cfg.MeshGapTerrainCfgmesh_terrains_cfg.MeshGapTerrainCfg)) → tuple[list[trimesh.Trimesh], np.ndarray]→→ tuple[list[trimesh.Trimesh], np.ndarray]tupletuple[[[listlist[[[trimesh.Trimeshtrimesh.Trimesh]]],,, np.ndarraynp.ndarray]]][source][source][source]
```

Generate a terrain with a gap around the platform.


The terrain has a ground with a platform in the middle. The platform is surrounded by a gap of width gap_width on all sides.


**Parameters:**
 — difficulty – The difficulty of the terrain. This is a value between 0 and 1. cfg – The configuration for the terrain.


**Returns:**
 — A tuple containing the tri-mesh of the terrain and the origin of the terrain (in m).


```python
classclassclass isaaclab.terrains.trimesh.mesh_terrains_cfg.isaaclab.terrains.trimesh.mesh_terrains_cfg.isaaclab.terrains.trimesh.mesh_terrains_cfg.MeshGapTerrainCfgMeshGapTerrainCfgMeshGapTerrainCfg[source][source][source]
```

Bases: SubTerrainBaseCfgSubTerrainBaseCfg


Configuration for a terrain with a gap around the platform.


Attributes:


gap_width_rangegap_width_range The minimum and maximum width of the gap (in m). platform_widthplatform_width The width of the square platform at the center of the terrain. proportionproportion Proportion of the terrain to generate. sizesize The width (along x) and length (along y) of the terrain (in m). flat_patch_samplingflat_patch_sampling Dictionary of configurations for sampling flat patches on the sub-terrain.


```python
gap_width_rangegap_width_rangegap_width_range::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The minimum and maximum width of the gap (in m).


```python
platform_widthplatform_widthplatform_width::: floatfloat
```

The width of the square platform at the center of the terrain. Defaults to 1.0.


```python
proportionproportionproportion::: floatfloat
```

Proportion of the terrain to generate. Defaults to 1.0.


This is used to generate a mix of terrains. The proportion corresponds to the probability of sampling the particular terrain. For example, if there are two terrains, A and B, with proportions 0.3 and 0.7, respectively, then the probability of sampling terrain A is 0.3 and the probability of sampling terrain B is 0.7.


```python
sizesizesize::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The width (along x) and length (along y) of the terrain (in m). Defaults to (10.0, 10.0).


In case the TerrainImporterCfgTerrainImporterCfg is used, this parameter gets overridden by isaaclab.scene.TerrainImporterCfg.size attribute.


```python
flat_patch_samplingflat_patch_samplingflat_patch_sampling::: dictdict[[[strstr,,, FlatPatchSamplingCfgFlatPatchSamplingCfg]]] ||| NoneNone
```

Dictionary of configurations for sampling flat patches on the sub-terrain. Defaults to None, in which case no flat patch sampling is performed.


The keys correspond to the name of the flat patch sampling configuration and the values are the corresponding configurations.


### Floating ring terrain


```python
isaaclab.terrains.trimesh.mesh_terrains.isaaclab.terrains.trimesh.mesh_terrains.isaaclab.terrains.trimesh.mesh_terrains.floating_ring_terrainfloating_ring_terrainfloating_ring_terrain((difficultydifficultydifficulty::: floatfloatfloat, cfgcfgcfg::: mesh_terrains_cfg.MeshFloatingRingTerrainCfgmesh_terrains_cfg.MeshFloatingRingTerrainCfgmesh_terrains_cfg.MeshFloatingRingTerrainCfg)) → tuple[list[trimesh.Trimesh], np.ndarray]→→ tuple[list[trimesh.Trimesh], np.ndarray]tupletuple[[[listlist[[[trimesh.Trimeshtrimesh.Trimesh]]],,, np.ndarraynp.ndarray]]][source][source][source]
```

Generate a terrain with a floating square ring.


The terrain has a ground with a floating ring in the middle. The ring extends from the center from platform_width to platform_width + ring_width in the x and y directions. The thickness of the ring is ring_thickness and the height of the ring from the terrain is ring_height.


**Parameters:**
 — difficulty – The difficulty of the terrain. This is a value between 0 and 1. cfg – The configuration for the terrain.


**Returns:**
 — A tuple containing the tri-mesh of the terrain and the origin of the terrain (in m).


```python
classclassclass isaaclab.terrains.trimesh.mesh_terrains_cfg.isaaclab.terrains.trimesh.mesh_terrains_cfg.isaaclab.terrains.trimesh.mesh_terrains_cfg.MeshFloatingRingTerrainCfgMeshFloatingRingTerrainCfgMeshFloatingRingTerrainCfg[source][source][source]
```

Bases: SubTerrainBaseCfgSubTerrainBaseCfg


Configuration for a terrain with a floating ring around the center.


Attributes:


ring_width_rangering_width_range The minimum and maximum width of the ring (in m). ring_height_rangering_height_range The minimum and maximum height of the ring (in m). ring_thicknessring_thickness The thickness (along z) of the ring (in m). platform_widthplatform_width The width of the square platform at the center of the terrain. proportionproportion Proportion of the terrain to generate. sizesize The width (along x) and length (along y) of the terrain (in m). flat_patch_samplingflat_patch_sampling Dictionary of configurations for sampling flat patches on the sub-terrain.


```python
ring_width_rangering_width_rangering_width_range::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The minimum and maximum width of the ring (in m).


```python
ring_height_rangering_height_rangering_height_range::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The minimum and maximum height of the ring (in m).


```python
ring_thicknessring_thicknessring_thickness::: floatfloat
```

The thickness (along z) of the ring (in m).


```python
platform_widthplatform_widthplatform_width::: floatfloat
```

The width of the square platform at the center of the terrain. Defaults to 1.0.


```python
proportionproportionproportion::: floatfloat
```

Proportion of the terrain to generate. Defaults to 1.0.


This is used to generate a mix of terrains. The proportion corresponds to the probability of sampling the particular terrain. For example, if there are two terrains, A and B, with proportions 0.3 and 0.7, respectively, then the probability of sampling terrain A is 0.3 and the probability of sampling terrain B is 0.7.


```python
sizesizesize::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The width (along x) and length (along y) of the terrain (in m). Defaults to (10.0, 10.0).


In case the TerrainImporterCfgTerrainImporterCfg is used, this parameter gets overridden by isaaclab.scene.TerrainImporterCfg.size attribute.


```python
flat_patch_samplingflat_patch_samplingflat_patch_sampling::: dictdict[[[strstr,,, FlatPatchSamplingCfgFlatPatchSamplingCfg]]] ||| NoneNone
```

Dictionary of configurations for sampling flat patches on the sub-terrain. Defaults to None, in which case no flat patch sampling is performed.


The keys correspond to the name of the flat patch sampling configuration and the values are the corresponding configurations.


### Star terrain


```python
isaaclab.terrains.trimesh.mesh_terrains.isaaclab.terrains.trimesh.mesh_terrains.isaaclab.terrains.trimesh.mesh_terrains.star_terrainstar_terrainstar_terrain((difficultydifficultydifficulty::: floatfloatfloat, cfgcfgcfg::: mesh_terrains_cfg.MeshStarTerrainCfgmesh_terrains_cfg.MeshStarTerrainCfgmesh_terrains_cfg.MeshStarTerrainCfg)) → tuple[list[trimesh.Trimesh], np.ndarray]→→ tuple[list[trimesh.Trimesh], np.ndarray]tupletuple[[[listlist[[[trimesh.Trimeshtrimesh.Trimesh]]],,, np.ndarraynp.ndarray]]][source][source][source]
```

Generate a terrain with a star.


The terrain has a ground with a cylinder in the middle. The star is made of num_bars bars with a width of bar_width and a height of bar_height. The bars are evenly spaced around the cylinder and connect to the peripheral of the terrain.


**Parameters:**
 — difficulty – The difficulty of the terrain. This is a value between 0 and 1. cfg – The configuration for the terrain.


**Returns:**
 — A tuple containing the tri-mesh of the terrain and the origin of the terrain (in m).


**Raises:**
 — ValueErrorValueError – If num_bars is less than 2.


```python
classclassclass isaaclab.terrains.trimesh.mesh_terrains_cfg.isaaclab.terrains.trimesh.mesh_terrains_cfg.isaaclab.terrains.trimesh.mesh_terrains_cfg.MeshStarTerrainCfgMeshStarTerrainCfgMeshStarTerrainCfg[source][source][source]
```

Bases: SubTerrainBaseCfgSubTerrainBaseCfg


Configuration for a terrain with a star pattern.


Attributes:


num_barsnum_bars The number of bars per-side the star. bar_width_rangebar_width_range The minimum and maximum width of the bars in the star (in m). bar_height_rangebar_height_range The minimum and maximum height of the bars in the star (in m). platform_widthplatform_width The width of the cylindrical platform at the center of the terrain. proportionproportion Proportion of the terrain to generate. sizesize The width (along x) and length (along y) of the terrain (in m). flat_patch_samplingflat_patch_sampling Dictionary of configurations for sampling flat patches on the sub-terrain.


```python
num_barsnum_barsnum_bars::: intint
```

The number of bars per-side the star. Must be greater than 2.


```python
bar_width_rangebar_width_rangebar_width_range::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The minimum and maximum width of the bars in the star (in m).


```python
bar_height_rangebar_height_rangebar_height_range::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The minimum and maximum height of the bars in the star (in m).


```python
platform_widthplatform_widthplatform_width::: floatfloat
```

The width of the cylindrical platform at the center of the terrain. Defaults to 1.0.


```python
proportionproportionproportion::: floatfloat
```

Proportion of the terrain to generate. Defaults to 1.0.


This is used to generate a mix of terrains. The proportion corresponds to the probability of sampling the particular terrain. For example, if there are two terrains, A and B, with proportions 0.3 and 0.7, respectively, then the probability of sampling terrain A is 0.3 and the probability of sampling terrain B is 0.7.


```python
sizesizesize::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The width (along x) and length (along y) of the terrain (in m). Defaults to (10.0, 10.0).


In case the TerrainImporterCfgTerrainImporterCfg is used, this parameter gets overridden by isaaclab.scene.TerrainImporterCfg.size attribute.


```python
flat_patch_samplingflat_patch_samplingflat_patch_sampling::: dictdict[[[strstr,,, FlatPatchSamplingCfgFlatPatchSamplingCfg]]] ||| NoneNone
```

Dictionary of configurations for sampling flat patches on the sub-terrain. Defaults to None, in which case no flat patch sampling is performed.


The keys correspond to the name of the flat patch sampling configuration and the values are the corresponding configurations.


### Repeated Objects Terrain


```python
isaaclab.terrains.trimesh.mesh_terrains.isaaclab.terrains.trimesh.mesh_terrains.isaaclab.terrains.trimesh.mesh_terrains.repeated_objects_terrainrepeated_objects_terrainrepeated_objects_terrain((difficultydifficultydifficulty::: floatfloatfloat, cfgcfgcfg::: mesh_terrains_cfg.MeshRepeatedObjectsTerrainCfgmesh_terrains_cfg.MeshRepeatedObjectsTerrainCfgmesh_terrains_cfg.MeshRepeatedObjectsTerrainCfg)) → tuple[list[trimesh.Trimesh], np.ndarray]→→ tuple[list[trimesh.Trimesh], np.ndarray]tupletuple[[[listlist[[[trimesh.Trimeshtrimesh.Trimesh]]],,, np.ndarraynp.ndarray]]][source][source][source]
```

Generate a terrain with a set of repeated objects.


The terrain has a ground with a platform in the middle. The objects are randomly placed on the terrain s.t. they do not overlap with the platform.


Depending on the object type, the objects are generated with different parameters. The objects The types of objects that can be generated are: "cylinder", "box", "cone".


The object parameters are specified in the configuration as curriculum parameters. The difficulty is used to linearly interpolate between the minimum and maximum values of the parameters.


**Parameters:**
 — difficulty – The difficulty of the terrain. This is a value between 0 and 1. cfg – The configuration for the terrain.


**Returns:**
 — A tuple containing the tri-mesh of the terrain and the origin of the terrain (in m).


**Raises:**
 — ValueErrorValueError – If the object type is not supported. It must be either a string or a callable.


```python
classclassclass isaaclab.terrains.trimesh.mesh_terrains_cfg.isaaclab.terrains.trimesh.mesh_terrains_cfg.isaaclab.terrains.trimesh.mesh_terrains_cfg.MeshRepeatedObjectsTerrainCfgMeshRepeatedObjectsTerrainCfgMeshRepeatedObjectsTerrainCfg[source][source][source]
```

Bases: SubTerrainBaseCfgSubTerrainBaseCfg


Base configuration for a terrain with repeated objects.


Classes:


ObjectCfgObjectCfg Configuration of repeated objects.


Attributes:


object_typeobject_type The type of object to generate. proportionproportion Proportion of the terrain to generate. sizesize The width (along x) and length (along y) of the terrain (in m). flat_patch_samplingflat_patch_sampling Dictionary of configurations for sampling flat patches on the sub-terrain. object_params_startobject_params_start The object curriculum parameters at the start of the curriculum. object_params_endobject_params_end The object curriculum parameters at the end of the curriculum. max_height_noisemax_height_noise "This parameter is deprecated, but stated here to support backward compatibility abs_height_noiseabs_height_noise The minimum and maximum amount of additive noise for the height of the objects. rel_height_noiserel_height_noise The minimum and maximum amount of multiplicative noise for the height of the objects. platform_widthplatform_width The width of the cylindrical platform at the center of the terrain. platform_heightplatform_height The height of the platform.


```python
classclassclass ObjectCfgObjectCfgObjectCfg[source][source][source]
```

Bases: objectobject


Configuration of repeated objects.


Attributes:


num_objectsnum_objects The number of objects to add to the terrain. heightheight The height (along z) of the object (in m).


```python
num_objectsnum_objectsnum_objects::: intint
```

The number of objects to add to the terrain.


```python
heightheightheight::: floatfloat
```

The height (along z) of the object (in m).


```python
object_typeobject_typeobject_type::: LiteralLiteral[[['cylinder''cylinder''cylinder',,, 'box''box''box',,, 'cone''cone''cone']]] ||| callablecallable
```

The type of object to generate.


The type can be a string or a callable. If it is a string, the function will look for a function called make_{object_type} in the current module scope. If it is a callable, the function will use the callable to generate the object.


```python
proportionproportionproportion::: floatfloat
```

Proportion of the terrain to generate. Defaults to 1.0.


This is used to generate a mix of terrains. The proportion corresponds to the probability of sampling the particular terrain. For example, if there are two terrains, A and B, with proportions 0.3 and 0.7, respectively, then the probability of sampling terrain A is 0.3 and the probability of sampling terrain B is 0.7.


```python
sizesizesize::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The width (along x) and length (along y) of the terrain (in m). Defaults to (10.0, 10.0).


In case the TerrainImporterCfgTerrainImporterCfg is used, this parameter gets overridden by isaaclab.scene.TerrainImporterCfg.size attribute.


```python
flat_patch_samplingflat_patch_samplingflat_patch_sampling::: dictdict[[[strstr,,, FlatPatchSamplingCfgFlatPatchSamplingCfg]]] ||| NoneNone
```

Dictionary of configurations for sampling flat patches on the sub-terrain. Defaults to None, in which case no flat patch sampling is performed.


The keys correspond to the name of the flat patch sampling configuration and the values are the corresponding configurations.


```python
object_params_startobject_params_startobject_params_start::: ObjectCfgObjectCfg
```

The object curriculum parameters at the start of the curriculum.


```python
object_params_endobject_params_endobject_params_end::: ObjectCfgObjectCfg
```

The object curriculum parameters at the end of the curriculum.


```python
max_height_noisemax_height_noisemax_height_noise::: floatfloat ||| NoneNone
```

“This parameter is deprecated, but stated here to support backward compatibility


```python
abs_height_noiseabs_height_noiseabs_height_noise::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The minimum and maximum amount of additive noise for the height of the objects. Default is set to 0.0, which is no noise.


```python
rel_height_noiserel_height_noiserel_height_noise::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The minimum and maximum amount of multiplicative noise for the height of the objects. Default is set to 1.0, which is no noise.


```python
platform_widthplatform_widthplatform_width::: floatfloat
```

The width of the cylindrical platform at the center of the terrain. Defaults to 1.0.


```python
platform_heightplatform_heightplatform_height::: floatfloat
```

The height of the platform. Defaults to -1.0.


If the value is negative, the height is the same as the object height.


```python
classclassclass isaaclab.terrains.trimesh.mesh_terrains_cfg.isaaclab.terrains.trimesh.mesh_terrains_cfg.isaaclab.terrains.trimesh.mesh_terrains_cfg.MeshRepeatedPyramidsTerrainCfgMeshRepeatedPyramidsTerrainCfgMeshRepeatedPyramidsTerrainCfg[source][source][source]
```

Bases: MeshRepeatedObjectsTerrainCfgMeshRepeatedObjectsTerrainCfg


Configuration for a terrain with repeated pyramids.


Attributes:


proportionproportion Proportion of the terrain to generate. sizesize The width (along x) and length (along y) of the terrain (in m). flat_patch_samplingflat_patch_sampling Dictionary of configurations for sampling flat patches on the sub-terrain. max_height_noisemax_height_noise "This parameter is deprecated, but stated here to support backward compatibility abs_height_noiseabs_height_noise The minimum and maximum amount of additive noise for the height of the objects. rel_height_noiserel_height_noise The minimum and maximum amount of multiplicative noise for the height of the objects. platform_widthplatform_width The width of the cylindrical platform at the center of the terrain. platform_heightplatform_height The height of the platform. object_typeobject_type The type of object to generate. object_params_startobject_params_start The object curriculum parameters at the start of the curriculum. object_params_endobject_params_end The object curriculum parameters at the end of the curriculum.


Classes:


ObjectCfgObjectCfg Configuration for a curriculum of repeated pyramids.


```python
proportionproportionproportion::: floatfloat
```

Proportion of the terrain to generate. Defaults to 1.0.


This is used to generate a mix of terrains. The proportion corresponds to the probability of sampling the particular terrain. For example, if there are two terrains, A and B, with proportions 0.3 and 0.7, respectively, then the probability of sampling terrain A is 0.3 and the probability of sampling terrain B is 0.7.


```python
sizesizesize::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The width (along x) and length (along y) of the terrain (in m). Defaults to (10.0, 10.0).


In case the TerrainImporterCfgTerrainImporterCfg is used, this parameter gets overridden by isaaclab.scene.TerrainImporterCfg.size attribute.


```python
flat_patch_samplingflat_patch_samplingflat_patch_sampling::: dictdict[[[strstr,,, FlatPatchSamplingCfgFlatPatchSamplingCfg]]] ||| NoneNone
```

Dictionary of configurations for sampling flat patches on the sub-terrain. Defaults to None, in which case no flat patch sampling is performed.


The keys correspond to the name of the flat patch sampling configuration and the values are the corresponding configurations.


```python
max_height_noisemax_height_noisemax_height_noise::: floatfloat ||| NoneNone
```

“This parameter is deprecated, but stated here to support backward compatibility


```python
abs_height_noiseabs_height_noiseabs_height_noise::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The minimum and maximum amount of additive noise for the height of the objects. Default is set to 0.0, which is no noise.


```python
rel_height_noiserel_height_noiserel_height_noise::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The minimum and maximum amount of multiplicative noise for the height of the objects. Default is set to 1.0, which is no noise.


```python
platform_widthplatform_widthplatform_width::: floatfloat
```

The width of the cylindrical platform at the center of the terrain. Defaults to 1.0.


```python
platform_heightplatform_heightplatform_height::: floatfloat
```

The height of the platform. Defaults to -1.0.


If the value is negative, the height is the same as the object height.


```python
classclassclass ObjectCfgObjectCfgObjectCfg[source][source][source]
```

Bases: ObjectCfgObjectCfg


Configuration for a curriculum of repeated pyramids.


Attributes:


num_objectsnum_objects The number of objects to add to the terrain. heightheight The height (along z) of the object (in m). radiusradius The radius of the pyramids (in m). max_yx_anglemax_yx_angle The maximum angle along the y and x axis. degreesdegrees Whether the angle is in degrees.


```python
num_objectsnum_objectsnum_objects::: intint
```

The number of objects to add to the terrain.


```python
heightheightheight::: floatfloat
```

The height (along z) of the object (in m).


```python
radiusradiusradius::: floatfloat
```

The radius of the pyramids (in m).


```python
max_yx_anglemax_yx_anglemax_yx_angle::: floatfloat
```

The maximum angle along the y and x axis. Defaults to 0.0.


```python
degreesdegreesdegrees::: boolbool
```

Whether the angle is in degrees. Defaults to True.


```python
object_typeobject_typeobject_type::: LiteralLiteral[[['cylinder''cylinder''cylinder',,, 'box''box''box',,, 'cone''cone''cone']]] ||| callablecallable
```

The type of object to generate.


The type can be a string or a callable. If it is a string, the function will look for a function called make_{object_type} in the current module scope. If it is a callable, the function will use the callable to generate the object.


```python
object_params_startobject_params_startobject_params_start::: ObjectCfgObjectCfg
```

The object curriculum parameters at the start of the curriculum.


```python
object_params_endobject_params_endobject_params_end::: ObjectCfgObjectCfg
```

The object curriculum parameters at the end of the curriculum.


```python
classclassclass isaaclab.terrains.trimesh.mesh_terrains_cfg.isaaclab.terrains.trimesh.mesh_terrains_cfg.isaaclab.terrains.trimesh.mesh_terrains_cfg.MeshRepeatedBoxesTerrainCfgMeshRepeatedBoxesTerrainCfgMeshRepeatedBoxesTerrainCfg[source][source][source]
```

Bases: MeshRepeatedObjectsTerrainCfgMeshRepeatedObjectsTerrainCfg


Configuration for a terrain with repeated boxes.


Attributes:


proportionproportion Proportion of the terrain to generate. sizesize The width (along x) and length (along y) of the terrain (in m). flat_patch_samplingflat_patch_sampling Dictionary of configurations for sampling flat patches on the sub-terrain. max_height_noisemax_height_noise "This parameter is deprecated, but stated here to support backward compatibility abs_height_noiseabs_height_noise The minimum and maximum amount of additive noise for the height of the objects. rel_height_noiserel_height_noise The minimum and maximum amount of multiplicative noise for the height of the objects. platform_widthplatform_width The width of the cylindrical platform at the center of the terrain. platform_heightplatform_height The height of the platform. object_typeobject_type The type of object to generate. object_params_startobject_params_start The box curriculum parameters at the start of the curriculum. object_params_endobject_params_end The box curriculum parameters at the end of the curriculum.


Classes:


ObjectCfgObjectCfg Configuration for repeated boxes.


```python
proportionproportionproportion::: floatfloat
```

Proportion of the terrain to generate. Defaults to 1.0.


This is used to generate a mix of terrains. The proportion corresponds to the probability of sampling the particular terrain. For example, if there are two terrains, A and B, with proportions 0.3 and 0.7, respectively, then the probability of sampling terrain A is 0.3 and the probability of sampling terrain B is 0.7.


```python
sizesizesize::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The width (along x) and length (along y) of the terrain (in m). Defaults to (10.0, 10.0).


In case the TerrainImporterCfgTerrainImporterCfg is used, this parameter gets overridden by isaaclab.scene.TerrainImporterCfg.size attribute.


```python
flat_patch_samplingflat_patch_samplingflat_patch_sampling::: dictdict[[[strstr,,, FlatPatchSamplingCfgFlatPatchSamplingCfg]]] ||| NoneNone
```

Dictionary of configurations for sampling flat patches on the sub-terrain. Defaults to None, in which case no flat patch sampling is performed.


The keys correspond to the name of the flat patch sampling configuration and the values are the corresponding configurations.


```python
max_height_noisemax_height_noisemax_height_noise::: floatfloat ||| NoneNone
```

“This parameter is deprecated, but stated here to support backward compatibility


```python
abs_height_noiseabs_height_noiseabs_height_noise::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The minimum and maximum amount of additive noise for the height of the objects. Default is set to 0.0, which is no noise.


```python
rel_height_noiserel_height_noiserel_height_noise::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The minimum and maximum amount of multiplicative noise for the height of the objects. Default is set to 1.0, which is no noise.


```python
platform_widthplatform_widthplatform_width::: floatfloat
```

The width of the cylindrical platform at the center of the terrain. Defaults to 1.0.


```python
platform_heightplatform_heightplatform_height::: floatfloat
```

The height of the platform. Defaults to -1.0.


If the value is negative, the height is the same as the object height.


```python
classclassclass ObjectCfgObjectCfgObjectCfg[source][source][source]
```

Bases: ObjectCfgObjectCfg


Configuration for repeated boxes.


Attributes:


num_objectsnum_objects The number of objects to add to the terrain. heightheight The height (along z) of the object (in m). sizesize The width (along x) and length (along y) of the box (in m). max_yx_anglemax_yx_angle The maximum angle along the y and x axis. degreesdegrees Whether the angle is in degrees.


```python
num_objectsnum_objectsnum_objects::: intint
```

The number of objects to add to the terrain.


```python
heightheightheight::: floatfloat
```

The height (along z) of the object (in m).


```python
sizesizesize::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The width (along x) and length (along y) of the box (in m).


```python
max_yx_anglemax_yx_anglemax_yx_angle::: floatfloat
```

The maximum angle along the y and x axis. Defaults to 0.0.


```python
degreesdegreesdegrees::: boolbool
```

Whether the angle is in degrees. Defaults to True.


```python
object_typeobject_typeobject_type::: LiteralLiteral[[['cylinder''cylinder''cylinder',,, 'box''box''box',,, 'cone''cone''cone']]] ||| callablecallable
```

The type of object to generate.


The type can be a string or a callable. If it is a string, the function will look for a function called make_{object_type} in the current module scope. If it is a callable, the function will use the callable to generate the object.


```python
object_params_startobject_params_startobject_params_start::: ObjectCfgObjectCfg
```

The box curriculum parameters at the start of the curriculum.


```python
object_params_endobject_params_endobject_params_end::: ObjectCfgObjectCfg
```

The box curriculum parameters at the end of the curriculum.


```python
classclassclass isaaclab.terrains.trimesh.mesh_terrains_cfg.isaaclab.terrains.trimesh.mesh_terrains_cfg.isaaclab.terrains.trimesh.mesh_terrains_cfg.MeshRepeatedCylindersTerrainCfgMeshRepeatedCylindersTerrainCfgMeshRepeatedCylindersTerrainCfg[source][source][source]
```

Bases: MeshRepeatedObjectsTerrainCfgMeshRepeatedObjectsTerrainCfg


Configuration for a terrain with repeated cylinders.


Attributes:


proportionproportion Proportion of the terrain to generate. sizesize The width (along x) and length (along y) of the terrain (in m). flat_patch_samplingflat_patch_sampling Dictionary of configurations for sampling flat patches on the sub-terrain. max_height_noisemax_height_noise "This parameter is deprecated, but stated here to support backward compatibility abs_height_noiseabs_height_noise The minimum and maximum amount of additive noise for the height of the objects. rel_height_noiserel_height_noise The minimum and maximum amount of multiplicative noise for the height of the objects. platform_widthplatform_width The width of the cylindrical platform at the center of the terrain. platform_heightplatform_height The height of the platform. object_typeobject_type The type of object to generate. object_params_startobject_params_start The box curriculum parameters at the start of the curriculum. object_params_endobject_params_end The box curriculum parameters at the end of the curriculum.


Classes:


ObjectCfgObjectCfg Configuration for repeated cylinder.


```python
proportionproportionproportion::: floatfloat
```

Proportion of the terrain to generate. Defaults to 1.0.


This is used to generate a mix of terrains. The proportion corresponds to the probability of sampling the particular terrain. For example, if there are two terrains, A and B, with proportions 0.3 and 0.7, respectively, then the probability of sampling terrain A is 0.3 and the probability of sampling terrain B is 0.7.


```python
sizesizesize::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The width (along x) and length (along y) of the terrain (in m). Defaults to (10.0, 10.0).


In case the TerrainImporterCfgTerrainImporterCfg is used, this parameter gets overridden by isaaclab.scene.TerrainImporterCfg.size attribute.


```python
flat_patch_samplingflat_patch_samplingflat_patch_sampling::: dictdict[[[strstr,,, FlatPatchSamplingCfgFlatPatchSamplingCfg]]] ||| NoneNone
```

Dictionary of configurations for sampling flat patches on the sub-terrain. Defaults to None, in which case no flat patch sampling is performed.


The keys correspond to the name of the flat patch sampling configuration and the values are the corresponding configurations.


```python
max_height_noisemax_height_noisemax_height_noise::: floatfloat ||| NoneNone
```

“This parameter is deprecated, but stated here to support backward compatibility


```python
abs_height_noiseabs_height_noiseabs_height_noise::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The minimum and maximum amount of additive noise for the height of the objects. Default is set to 0.0, which is no noise.


```python
rel_height_noiserel_height_noiserel_height_noise::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The minimum and maximum amount of multiplicative noise for the height of the objects. Default is set to 1.0, which is no noise.


```python
platform_widthplatform_widthplatform_width::: floatfloat
```

The width of the cylindrical platform at the center of the terrain. Defaults to 1.0.


```python
platform_heightplatform_heightplatform_height::: floatfloat
```

The height of the platform. Defaults to -1.0.


If the value is negative, the height is the same as the object height.


```python
classclassclass ObjectCfgObjectCfgObjectCfg[source][source][source]
```

Bases: ObjectCfgObjectCfg


Configuration for repeated cylinder.


Attributes:


num_objectsnum_objects The number of objects to add to the terrain. heightheight The height (along z) of the object (in m). radiusradius The radius of the pyramids (in m). max_yx_anglemax_yx_angle The maximum angle along the y and x axis. degreesdegrees Whether the angle is in degrees.


```python
num_objectsnum_objectsnum_objects::: intint
```

The number of objects to add to the terrain.


```python
heightheightheight::: floatfloat
```

The height (along z) of the object (in m).


```python
radiusradiusradius::: floatfloat
```

The radius of the pyramids (in m).


```python
max_yx_anglemax_yx_anglemax_yx_angle::: floatfloat
```

The maximum angle along the y and x axis. Defaults to 0.0.


```python
degreesdegreesdegrees::: boolbool
```

Whether the angle is in degrees. Defaults to True.


```python
object_typeobject_typeobject_type::: LiteralLiteral[[['cylinder''cylinder''cylinder',,, 'box''box''box',,, 'cone''cone''cone']]] ||| callablecallable
```

The type of object to generate.


The type can be a string or a callable. If it is a string, the function will look for a function called make_{object_type} in the current module scope. If it is a callable, the function will use the callable to generate the object.


```python
object_params_startobject_params_startobject_params_start::: ObjectCfgObjectCfg
```

The box curriculum parameters at the start of the curriculum.


```python
object_params_endobject_params_endobject_params_end::: ObjectCfgObjectCfg
```

The box curriculum parameters at the end of the curriculum.


## Utilities


**
Functions:
**


| color_meshes_by_heightcolor_meshes_by_height(meshes, **kwargs) | Color the vertices of a trimesh object based on the z-coordinate (height) of each vertex, using the Turbo colormap. |

|---|---|

| create_prim_from_meshcreate_prim_from_mesh(prim_path, mesh, **kwargs) | Create a USD prim with mesh defined from vertices and triangles. |

| find_flat_patchesfind_flat_patches(wp_mesh, num_patches, ...) | Finds flat patches of given radius in the input mesh. |


```python
isaaclab.terrains.utils.isaaclab.terrains.utils.isaaclab.terrains.utils.color_meshes_by_heightcolor_meshes_by_heightcolor_meshes_by_height((meshesmeshesmeshes::: list[trimesh.Trimesh]listlist[[[trimesh.Trimeshtrimesh.Trimesh]]], ******kwargskwargskwargs)) → trimesh.Trimesh→→ trimesh.Trimeshtrimesh.Trimeshtrimesh.Trimesh[source][source][source]
```

Color the vertices of a trimesh object based on the z-coordinate (height) of each vertex, using the Turbo colormap. If the z-coordinates are all the same, the vertices will be colored with a single color.


**Parameters:**
 — meshes – A list of trimesh objects.


**Keyword Arguments:**
 — color – A list of 3 integers in the range [0,255] representing the RGB color of the mesh. Used when the z-coordinates of all vertices are the same. Defaults to [172, 216, 230]. color_map – The name of the color map to be used. Defaults to “turbo”.


**Returns:**
 — A trimesh object with the vertices colored based on the z-coordinate (height) of each vertex.


```python
isaaclab.terrains.utils.isaaclab.terrains.utils.isaaclab.terrains.utils.create_prim_from_meshcreate_prim_from_meshcreate_prim_from_mesh((prim_pathprim_pathprim_path::: strstrstr, meshmeshmesh::: trimesh.Trimeshtrimesh.Trimeshtrimesh.Trimesh, ******kwargskwargskwargs))[source][source][source]
```

Create a USD prim with mesh defined from vertices and triangles.


The function creates a USD prim with a mesh defined from vertices and triangles. It performs the following steps:


- Create a USD Xform prim at the path `prim_path`.

- Create a USD prim with a mesh defined from the input vertices and triangles at the path `{prim_path}/mesh`.

- Assign a physics material to the mesh at the path `{prim_path}/physicsMaterial`.

- Assign a visual material to the mesh at the path `{prim_path}/visualMaterial`.


**Parameters:**
 — prim_path – The path to the primitive to be created. mesh – The mesh to be used for the primitive.


**Keyword Arguments:**
 — translation – The translation of the terrain. Defaults to None. orientation – The orientation of the terrain. Defaults to None. visual_material – The visual material to apply. Defaults to None. physics_material – The physics material to apply. Defaults to None.


```python
isaaclab.terrains.utils.isaaclab.terrains.utils.isaaclab.terrains.utils.find_flat_patchesfind_flat_patchesfind_flat_patches((wp_meshwp_meshwp_mesh::: wp.Meshwp.Meshwp.Mesh, num_patchesnum_patchesnum_patches::: intintint, patch_radiuspatch_radiuspatch_radius::: float | list[float]floatfloat ||| listlist[[[floatfloat]]], originoriginorigin::: np.ndarray | torch.Tensor | tuple[float, float, float]np.ndarraynp.ndarray ||| torch.Tensortorch.Tensor ||| tupletuple[[[floatfloat,,, floatfloat,,, floatfloat]]], x_rangex_rangex_range::: tuple[float, float]tupletuple[[[floatfloat,,, floatfloat]]], y_rangey_rangey_range::: tuple[float, float]tupletuple[[[floatfloat,,, floatfloat]]], z_rangez_rangez_range::: tuple[float, float]tupletuple[[[floatfloat,,, floatfloat]]], max_height_diffmax_height_diffmax_height_diff::: floatfloatfloat)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Finds flat patches of given radius in the input mesh.


The function finds flat patches of given radius based on the search space defined by the input ranges. The search space is characterized by origin in the mesh frame, and the x, y, and z ranges. The x and y ranges are used to sample points in the 2D region around the origin, and the z range is used to filter patches based on the height of the points.


The function performs rejection sampling to find the patches based on the following steps:


1. Sample patch locations in the 2D region around the origin.

2. Define a ring of points around each patch location to query the height of the points using ray-casting.

3. Reject patches that are outside the z range or have a height difference that is too large.

4. Keep sampling until all patches are valid.


**Parameters:**
 — wp_mesh – The warp mesh to find patches in. num_patches – The desired number of patches to find. patch_radius – The radii used to form patches. If a list is provided, multiple patch sizes are checked. This is useful to deal with holes or other artifacts in the mesh. origin – The origin defining the center of the search space. This is specified in the mesh frame. x_range – The range of X coordinates to sample from. y_range – The range of Y coordinates to sample from. z_range – The range of valid Z coordinates used for filtering patches. max_height_diff – The maximum allowable distance between the lowest and highest points on a patch to consider it as valid. If the difference is greater than this value, the patch is rejected.


**Returns:**
 — A tensor of shape (num_patches, 3) containing the flat patches. The patches are defined in the mesh frame.


**Raises:**
 — RuntimeErrorRuntimeError – If the function fails to find valid patches. This can happen if the input parameters are not suitable for finding valid patches and maximum number of iterations is reached.


