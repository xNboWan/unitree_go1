# isaaclab.sim.converters


# isaaclab.sim.converters


Sub-module containing converters for converting various file types to USD.


In order to support direct loading of various file types into Omniverse, we provide a set of
converters that can convert the file into a USD file. The converters are implemented as
sub-classes of the
[AssetConverterBase](#isaaclab.sim.converters.AssetConverterBase)
 class.


The following converters are currently supported:


- [UrdfConverter](#isaaclab.sim.converters.UrdfConverter): Converts a URDF file into a USD file.

- [MeshConverter](#isaaclab.sim.converters.MeshConverter): Converts a mesh file into a USD file. This supports OBJ, STL and FBX files.


Classes


| AssetConverterBaseAssetConverterBase | Base class for converting an asset file from different formats into USD format. |

|---|---|

| AssetConverterBaseCfgAssetConverterBaseCfg | The base configuration class for asset converters. |

| MeshConverterMeshConverter | Converter for a mesh file in OBJ / STL / FBX format to a USD file. |

| MeshConverterCfgMeshConverterCfg | The configuration class for MeshConverter. |

| UrdfConverterUrdfConverter | Converter for a URDF description file to a USD file. |

| UrdfConverterCfgUrdfConverterCfg | The configuration class for UrdfConverter. |

| MjcfConverterMjcfConverter | Converter for a MJCF description file to a USD file. |

| MjcfConverterCfgMjcfConverterCfg | The configuration class for MjcfConverter. |


## Asset Converter Base


```python
classclassclass isaaclab.sim.converters.isaaclab.sim.converters.isaaclab.sim.converters.AssetConverterBaseAssetConverterBaseAssetConverterBase[source][source][source]
```

Base class for converting an asset file from different formats into USD format.


This class provides a common interface for converting an asset file into USD. It does not provide any implementation for the conversion. The derived classes must implement the _convert_asset() method to provide the actual conversion.


The file conversion is lazy if the output directory (AssetConverterBaseCfg.usd_dirAssetConverterBaseCfg.usd_dir) is provided. In the lazy conversion, the USD file is re-generated only if:


- The asset file is modified.

- The configuration parameters are modified.

- The USD file does not exist.


To override this behavior to force conversion, the flag AssetConverterBaseCfg.force_usd_conversionAssetConverterBaseCfg.force_usd_conversion can be set to True.


When no output directory is defined, lazy conversion is deactivated and the generated USD file is stored in folder /tmp/IsaacLab/usd_{date}_{time}_{random}, where the parameters in braces are generated at runtime. The random identifiers help avoid a race condition where two simultaneously triggered conversions try to use the same directory for reading/writing the generated files.


> **Note** Changes to the parameters AssetConverterBaseCfg.asset_pathAssetConverterBaseCfg.asset_path, AssetConverterBaseCfg.usd_dirAssetConverterBaseCfg.usd_dir, and AssetConverterBaseCfg.usd_file_nameAssetConverterBaseCfg.usd_file_name are not considered as modifications in the configuration instance that trigger the USD file re-generation.


Methods:


__init____init__(cfg) Initializes the class.


Attributes:


usd_dirusd_dir The absolute path to the directory where the generated USD files are stored. usd_file_nameusd_file_name The file name of the generated USD file. usd_pathusd_path The absolute path to the generated USD file. usd_instanceable_meshes_pathusd_instanceable_meshes_path The relative path to the USD file with meshes.


```python
__init____init____init__((cfgcfgcfg::: AssetConverterBaseCfgAssetConverterBaseCfgAssetConverterBaseCfg))[source][source][source]
```

Initializes the class.


**Parameters:**
 — cfg – The configuration instance for converting an asset file to USD format.


**Raises:**
 — ValueErrorValueError – When provided asset file does not exist.


```python
propertypropertyproperty usd_dirusd_dirusd_dir::: strstr
```

The absolute path to the directory where the generated USD files are stored.


```python
propertypropertyproperty usd_file_nameusd_file_nameusd_file_name::: strstr
```

The file name of the generated USD file.


```python
propertypropertyproperty usd_pathusd_pathusd_path::: strstr
```

The absolute path to the generated USD file.


```python
propertypropertyproperty usd_instanceable_meshes_pathusd_instanceable_meshes_pathusd_instanceable_meshes_path::: strstr
```

The relative path to the USD file with meshes.


The path is with respect to the USD directory usd_dirusd_dir. This is to ensure that the mesh references in the generated USD file are resolved relatively. Otherwise, it becomes difficult to move the USD asset to a different location.


```python
classclassclass isaaclab.sim.converters.isaaclab.sim.converters.isaaclab.sim.converters.AssetConverterBaseCfgAssetConverterBaseCfgAssetConverterBaseCfg[source][source][source]
```

The base configuration class for asset converters.


Attributes:


asset_pathasset_path The absolute path to the asset file to convert into USD. usd_dirusd_dir The output directory path to store the generated USD file. usd_file_nameusd_file_name The name of the generated usd file. force_usd_conversionforce_usd_conversion Force the conversion of the asset file to usd. make_instanceablemake_instanceable Make the generated USD file instanceable.


```python
asset_pathasset_pathasset_path::: strstr
```

The absolute path to the asset file to convert into USD.


```python
usd_dirusd_dirusd_dir::: strstr ||| NoneNone
```

The output directory path to store the generated USD file. Defaults to None.


If None, it is resolved as /tmp/IsaacLab/usd_{date}_{time}_{random}, where the parameters in braces are runtime generated.


```python
usd_file_nameusd_file_nameusd_file_name::: strstr ||| NoneNone
```

The name of the generated usd file. Defaults to None.


If None, it is resolved from the asset file name. For example, if the asset file name is "my_asset.urdf", then the generated USD file name is "my_asset.usd".


If the providing file name does not end with “.usd” or “.usda”, then the extension “.usd” is appended to the file name.


```python
force_usd_conversionforce_usd_conversionforce_usd_conversion::: boolbool
```

Force the conversion of the asset file to usd. Defaults to False.


If True, then the USD file is always generated. It will overwrite the existing USD file if it exists.


```python
make_instanceablemake_instanceablemake_instanceable::: boolbool
```

Make the generated USD file instanceable. Defaults to True.


> **Note** Instancing helps reduce the memory footprint of the asset when multiple copies of the asset are used in the scene. For more information, please check the USD documentation on scene-graph instancingscene-graph instancing.


## Mesh Converter


```python
classclassclass isaaclab.sim.converters.isaaclab.sim.converters.isaaclab.sim.converters.MeshConverterMeshConverterMeshConverter[source][source][source]
```

Bases: AssetConverterBaseAssetConverterBase


Converter for a mesh file in OBJ / STL / FBX format to a USD file.


This class wraps around the omni.kit.asset_converteromni.kit.asset_converter extension to provide a lazy implementation for mesh to USD conversion. It stores the output USD file in an instanceable format since that is what is typically used in all learning related applications.


To make the asset instanceable, we must follow a certain structure dictated by how USD scene-graph instancing and physics work. The rigid body component must be added to each instance and not the referenced asset (i.e. the prototype prim itself). This is because the rigid body component defines properties that are specific to each instance and cannot be shared under the referenced asset. For more information, please check the documentationdocumentation.


Due to the above, we follow the following structure:


- `{prim_path}` - The root prim that is an Xform with the rigid body and mass APIs if configured.

- `{prim_path}/geometry` - The prim that contains the mesh and optionally the materials if configured. If instancing is enabled, this prim will be an instanceable reference to the prototype prim.


> **Caution** When converting STL files, Z-up convention is assumed, even though this is not the default for many CAD export programs. Asset orientation convention can either be modified directly in the CAD program’s export process or an offset can be added within the config in Isaac Lab.


Attributes:


cfgcfg The configuration instance for mesh to USD conversion. usd_dirusd_dir The absolute path to the directory where the generated USD files are stored. usd_file_nameusd_file_name The file name of the generated USD file. usd_instanceable_meshes_pathusd_instanceable_meshes_path The relative path to the USD file with meshes. usd_pathusd_path The absolute path to the generated USD file.


Methods:


__init____init__(cfg) Initializes the class.


```python
cfgcfgcfg::: MeshConverterCfgMeshConverterCfg
```

The configuration instance for mesh to USD conversion.


```python
__init____init____init__((cfgcfgcfg::: MeshConverterCfgMeshConverterCfgMeshConverterCfg))[source][source][source]
```

Initializes the class.


**Parameters:**
 — cfg – The configuration instance for mesh to USD conversion.


```python
propertypropertyproperty usd_dirusd_dirusd_dir::: strstr
```

The absolute path to the directory where the generated USD files are stored.


```python
propertypropertyproperty usd_file_nameusd_file_nameusd_file_name::: strstr
```

The file name of the generated USD file.


```python
propertypropertyproperty usd_instanceable_meshes_pathusd_instanceable_meshes_pathusd_instanceable_meshes_path::: strstr
```

The relative path to the USD file with meshes.


The path is with respect to the USD directory usd_dirusd_dir. This is to ensure that the mesh references in the generated USD file are resolved relatively. Otherwise, it becomes difficult to move the USD asset to a different location.


```python
propertypropertyproperty usd_pathusd_pathusd_path::: strstr
```

The absolute path to the generated USD file.


```python
classclassclass isaaclab.sim.converters.isaaclab.sim.converters.isaaclab.sim.converters.MeshConverterCfgMeshConverterCfgMeshConverterCfg[source][source][source]
```

Bases: AssetConverterBaseCfgAssetConverterBaseCfg


The configuration class for MeshConverter.


Attributes:


mass_propsmass_props Mass properties to apply to the USD. rigid_propsrigid_props Rigid body properties to apply to the USD. collision_propscollision_props Collision properties to apply to the USD. asset_pathasset_path The absolute path to the asset file to convert into USD. usd_dirusd_dir The output directory path to store the generated USD file. usd_file_nameusd_file_name The name of the generated usd file. force_usd_conversionforce_usd_conversion Force the conversion of the asset file to usd. make_instanceablemake_instanceable Make the generated USD file instanceable. mesh_collision_propsmesh_collision_props Mesh approximation properties to apply to all collision meshes in the USD. translationtranslation The translation of the mesh to the origin. rotationrotation The rotation of the mesh in quaternion format (w, x, y, z). scalescale The scale of the mesh.


```python
mass_propsmass_propsmass_props::: MassPropertiesCfgMassPropertiesCfg
```

Mass properties to apply to the USD. Defaults to None.


> **Note** If None, then no mass properties will be added.


```python
rigid_propsrigid_propsrigid_props::: RigidBodyPropertiesCfgRigidBodyPropertiesCfg
```

Rigid body properties to apply to the USD. Defaults to None.


> **Note** If None, then no rigid body properties will be added.


```python
collision_propscollision_propscollision_props::: CollisionPropertiesCfgCollisionPropertiesCfg
```

Collision properties to apply to the USD. Defaults to None.


> **Note** If None, then no collision properties will be added.


```python
asset_pathasset_pathasset_path::: strstr
```

The absolute path to the asset file to convert into USD.


```python
usd_dirusd_dirusd_dir::: strstr ||| NoneNone
```

The output directory path to store the generated USD file. Defaults to None.


If None, it is resolved as /tmp/IsaacLab/usd_{date}_{time}_{random}, where the parameters in braces are runtime generated.


```python
usd_file_nameusd_file_nameusd_file_name::: strstr ||| NoneNone
```

The name of the generated usd file. Defaults to None.


If None, it is resolved from the asset file name. For example, if the asset file name is "my_asset.urdf", then the generated USD file name is "my_asset.usd".


If the providing file name does not end with “.usd” or “.usda”, then the extension “.usd” is appended to the file name.


```python
force_usd_conversionforce_usd_conversionforce_usd_conversion::: boolbool
```

Force the conversion of the asset file to usd. Defaults to False.


If True, then the USD file is always generated. It will overwrite the existing USD file if it exists.


```python
make_instanceablemake_instanceablemake_instanceable::: boolbool
```

Make the generated USD file instanceable. Defaults to True.


> **Note** Instancing helps reduce the memory footprint of the asset when multiple copies of the asset are used in the scene. For more information, please check the USD documentation on scene-graph instancingscene-graph instancing.


```python
mesh_collision_propsmesh_collision_propsmesh_collision_props::: MeshCollisionPropertiesCfgMeshCollisionPropertiesCfg
```

Mesh approximation properties to apply to all collision meshes in the USD. .. note:: If None, then no mesh approximation properties will be added.


```python
translationtranslationtranslation::: tupletuple[[[floatfloat,,, floatfloat,,, floatfloat]]]
```

The translation of the mesh to the origin. Defaults to (0.0, 0.0, 0.0).


```python
rotationrotationrotation::: tupletuple[[[floatfloat,,, floatfloat,,, floatfloat,,, floatfloat]]]
```

The rotation of the mesh in quaternion format (w, x, y, z). Defaults to (1.0, 0.0, 0.0, 0.0).


```python
scalescalescale::: tupletuple[[[floatfloat,,, floatfloat,,, floatfloat]]]
```

The scale of the mesh. Defaults to (1.0, 1.0, 1.0).


## URDF Converter


```python
classclassclass isaaclab.sim.converters.isaaclab.sim.converters.isaaclab.sim.converters.UrdfConverterUrdfConverterUrdfConverter[source][source][source]
```

Bases: AssetConverterBaseAssetConverterBase


Converter for a URDF description file to a USD file.


This class wraps around the isaacsim.asset.importer.urdfisaacsim.asset.importer.urdf extension to provide a lazy implementation for URDF to USD conversion. It stores the output USD file in an instanceable format since that is what is typically used in all learning related applications.


> **Caution** The current lazy conversion implementation does not automatically trigger USD generation if only the mesh files used by the URDF are modified. To force generation, either set AssetConverterBaseCfg.force_usd_conversionAssetConverterBaseCfg.force_usd_conversion to True or delete the output directory.


> **Note** From Isaac Sim 4.5 onwards, the extension name changed from omni.importer.urdf to isaacsim.asset.importer.urdf.


> **Note** In Isaac Sim 5.1, the URDF importer changed the default behavior of merging fixed joints. Links connected through fixed_joint elements are no longer merged when their URDF link entries specify mass and inertia, even if merge-joint is set to True. The new behavior treats links with mass/inertia as full bodies rather than zero-mass reference frames. To maintain backwards compatibility, this converter pins to an older version of the URDF importer extension (version 2.4.31) that still merges fixed joints by default. This allows existing URDFs to work as expected without modification.


Attributes:


cfgcfg The configuration instance for URDF to USD conversion. usd_dirusd_dir The absolute path to the directory where the generated USD files are stored. usd_file_nameusd_file_name The file name of the generated USD file. usd_instanceable_meshes_pathusd_instanceable_meshes_path The relative path to the USD file with meshes. usd_pathusd_path The absolute path to the generated USD file.


Methods:


__init____init__(cfg) Initializes the class.


```python
cfgcfgcfg::: UrdfConverterCfgUrdfConverterCfg
```

The configuration instance for URDF to USD conversion.


```python
__init____init____init__((cfgcfgcfg::: UrdfConverterCfgUrdfConverterCfgUrdfConverterCfg))[source][source][source]
```

Initializes the class.


**Parameters:**
 — cfg – The configuration instance for URDF to USD conversion.


```python
propertypropertyproperty usd_dirusd_dirusd_dir::: strstr
```

The absolute path to the directory where the generated USD files are stored.


```python
propertypropertyproperty usd_file_nameusd_file_nameusd_file_name::: strstr
```

The file name of the generated USD file.


```python
propertypropertyproperty usd_instanceable_meshes_pathusd_instanceable_meshes_pathusd_instanceable_meshes_path::: strstr
```

The relative path to the USD file with meshes.


The path is with respect to the USD directory usd_dirusd_dir. This is to ensure that the mesh references in the generated USD file are resolved relatively. Otherwise, it becomes difficult to move the USD asset to a different location.


```python
propertypropertyproperty usd_pathusd_pathusd_path::: strstr
```

The absolute path to the generated USD file.


```python
classclassclass isaaclab.sim.converters.isaaclab.sim.converters.isaaclab.sim.converters.UrdfConverterCfgUrdfConverterCfgUrdfConverterCfg[source][source][source]
```

Bases: AssetConverterBaseCfgAssetConverterBaseCfg


The configuration class for UrdfConverter.


Classes:


JointDriveCfgJointDriveCfg Configuration for the joint drive.


Attributes:


fix_basefix_base Create a fix joint to the root/base link. asset_pathasset_path The absolute path to the asset file to convert into USD. usd_dirusd_dir The output directory path to store the generated USD file. usd_file_nameusd_file_name The name of the generated usd file. force_usd_conversionforce_usd_conversion Force the conversion of the asset file to usd. make_instanceablemake_instanceable Make the generated USD file instanceable. root_link_nameroot_link_name The name of the root link. link_densitylink_density Default density in kg/m^3 for links whose "inertial" properties are missing in the URDF. merge_fixed_jointsmerge_fixed_joints Consolidate links that are connected by fixed joints. convert_mimic_joints_to_normal_jointsconvert_mimic_joints_to_normal_joints Convert mimic joints to normal joints. joint_drivejoint_drive The joint drive settings. collision_from_visualscollision_from_visuals Whether to create collision geometry from visual geometry. collider_typecollider_type The collision shape simplification. self_collisionself_collision Activate self-collisions between links of the articulation. replace_cylinders_with_capsulesreplace_cylinders_with_capsules Replace cylinder shapes with capsule shapes.


```python
classclassclass JointDriveCfgJointDriveCfgJointDriveCfg[source][source][source]
```

Bases: objectobject


Configuration for the joint drive.


Classes:


PDGainsCfgPDGainsCfg Configuration for the PD gains of the drive. NaturalFrequencyGainsCfgNaturalFrequencyGainsCfg Configuration for the natural frequency gains of the drive.


Attributes:


drive_typedrive_type The drive type used for the joint. target_typetarget_type The drive target type used for the joint. gainsgains The drive gains configuration.


```python
classclassclass PDGainsCfgPDGainsCfgPDGainsCfg[source][source][source]
```

Bases: objectobject


Configuration for the PD gains of the drive.


Attributes:


stiffnessstiffness The stiffness of the joint drive in Nm/rad or N/rad. dampingdamping The damping of the joint drive in Nm/(rad/s) or N/(rad/s).


```python
stiffnessstiffnessstiffness::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat
```

The stiffness of the joint drive in Nm/rad or N/rad.


If None, the stiffness is set to the value parsed from the URDF file. If target_typetarget_type is set to "velocity", this value determines the drive strength in joint velocity space.


```python
dampingdampingdamping::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat ||| NoneNone
```

The damping of the joint drive in Nm/(rad/s) or N/(rad/s). Defaults to None.


If None, the damping is set to the value parsed from the URDF file or 0.0 if no value is found in the URDF. If target_typetarget_type is set to "velocity", this attribute is set to 0.0 and stiffnessstiffness serves as the drive’s strength in joint velocity space.


```python
classclassclass NaturalFrequencyGainsCfgNaturalFrequencyGainsCfgNaturalFrequencyGainsCfg[source][source][source]
```

Bases: objectobject


Configuration for the natural frequency gains of the drive.


Computes the joint drive stiffness and damping based on the desired natural frequency using the formula:


\(P = m \cdot f^2\), \(D = 2 \cdot r \cdot f \cdot m\)


where \(f\) is the natural frequency, \(r\) is the damping ratio, and \(m\) is the total equivalent inertia at the joint. The damping ratio is such that:


- \(r = 1.0\) is a critically damped system,

- \(r < 1.0\) is underdamped,

- \(r > 1.0\) is overdamped.


Attributes:


natural_frequencynatural_frequency The natural frequency of the joint drive. damping_ratiodamping_ratio The damping ratio of the joint drive.


```python
natural_frequencynatural_frequencynatural_frequency::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat
```

The natural frequency of the joint drive.


If target_typetarget_type is set to "velocity", this value determines the drive’s natural frequency in joint velocity space.


```python
damping_ratiodamping_ratiodamping_ratio::: dictdict[[[strstr,,, floatfloat]]] ||| floatfloat
```

The damping ratio of the joint drive. Defaults to 0.005.


If target_typetarget_type is set to "velocity", this value is ignored and only natural_frequencynatural_frequency is used.


```python
drive_typedrive_typedrive_type::: dictdict[[[strstr,,, LiteralLiteral[[['acceleration''acceleration''acceleration',,, 'force''force''force']]]]]] ||| LiteralLiteral[[['acceleration''acceleration''acceleration',,, 'force''force''force']]]
```

The drive type used for the joint. Defaults to "force".


- `"acceleration"`: The joint drive normalizes the inertia before applying the joint effort so it’s invariant to inertia and mass changes (equivalent to ideal damped oscillator).

- `"force"`: Applies effort through forces, so is subject to variations on the body inertia.


```python
target_typetarget_typetarget_type::: dictdict[[[strstr,,, LiteralLiteral[[['none''none''none',,, 'position''position''position',,, 'velocity''velocity''velocity']]]]]] ||| LiteralLiteral[[['none''none''none',,, 'position''position''position',,, 'velocity''velocity''velocity']]]
```

The drive target type used for the joint. Defaults to "position".


If the target type is set to "none", the joint stiffness and damping are set to 0.0.


```python
gainsgainsgains::: PDGainsCfgPDGainsCfg ||| NaturalFrequencyGainsCfgNaturalFrequencyGainsCfg
```

The drive gains configuration.


```python
fix_basefix_basefix_base::: boolbool
```

Create a fix joint to the root/base link.


```python
asset_pathasset_pathasset_path::: strstr
```

The absolute path to the asset file to convert into USD.


```python
usd_dirusd_dirusd_dir::: strstr ||| NoneNone
```

The output directory path to store the generated USD file. Defaults to None.


If None, it is resolved as /tmp/IsaacLab/usd_{date}_{time}_{random}, where the parameters in braces are runtime generated.


```python
usd_file_nameusd_file_nameusd_file_name::: strstr ||| NoneNone
```

The name of the generated usd file. Defaults to None.


If None, it is resolved from the asset file name. For example, if the asset file name is "my_asset.urdf", then the generated USD file name is "my_asset.usd".


If the providing file name does not end with “.usd” or “.usda”, then the extension “.usd” is appended to the file name.


```python
force_usd_conversionforce_usd_conversionforce_usd_conversion::: boolbool
```

Force the conversion of the asset file to usd. Defaults to False.


If True, then the USD file is always generated. It will overwrite the existing USD file if it exists.


```python
make_instanceablemake_instanceablemake_instanceable::: boolbool
```

Make the generated USD file instanceable. Defaults to True.


> **Note** Instancing helps reduce the memory footprint of the asset when multiple copies of the asset are used in the scene. For more information, please check the USD documentation on scene-graph instancingscene-graph instancing.


```python
root_link_nameroot_link_nameroot_link_name::: strstr ||| NoneNone
```

The name of the root link. Defaults to None.


If None, the root link will be set by PhysX.


```python
link_densitylink_densitylink_density::: floatfloat
```

Default density in kg/m^3 for links whose "inertial" properties are missing in the URDF. Defaults to 0.0.


```python
merge_fixed_jointsmerge_fixed_jointsmerge_fixed_joints::: boolbool
```

Consolidate links that are connected by fixed joints. Defaults to True.


```python
convert_mimic_joints_to_normal_jointsconvert_mimic_joints_to_normal_jointsconvert_mimic_joints_to_normal_joints::: boolbool
```

Convert mimic joints to normal joints. Defaults to False.


```python
joint_drivejoint_drivejoint_drive::: JointDriveCfgJointDriveCfg ||| NoneNone
```

The joint drive settings. Defaults to JointDriveCfgJointDriveCfg.


The parameter can be set to None for URDFs without joints.


```python
collision_from_visualscollision_from_visualscollision_from_visuals::: boolbool
```

Whether to create collision geometry from visual geometry. Defaults to False.


```python
collider_typecollider_typecollider_type::: LiteralLiteral[[['convex_hull''convex_hull''convex_hull',,, 'convex_decomposition''convex_decomposition''convex_decomposition']]]
```

The collision shape simplification. Defaults to “convex_hull”.


Supported values are:


- `"convex_hull"`: The collision shape is simplified to a convex hull.

- `"convex_decomposition"`: The collision shape is decomposed into smaller convex shapes for a closer fit.


```python
self_collisionself_collisionself_collision::: boolbool
```

Activate self-collisions between links of the articulation. Defaults to False.


```python
replace_cylinders_with_capsulesreplace_cylinders_with_capsulesreplace_cylinders_with_capsules::: boolbool
```

Replace cylinder shapes with capsule shapes. Defaults to False.


## MJCF Converter


```python
classclassclass isaaclab.sim.converters.isaaclab.sim.converters.isaaclab.sim.converters.MjcfConverterMjcfConverterMjcfConverter[source][source][source]
```

Bases: AssetConverterBaseAssetConverterBase


Converter for a MJCF description file to a USD file.


This class wraps around the isaacsim.asset.importer.mjcfisaacsim.asset.importer.mjcf extension to provide a lazy implementation for MJCF to USD conversion. It stores the output USD file in an instanceable format since that is what is typically used in all learning related applications.


> **Caution** The current lazy conversion implementation does not automatically trigger USD generation if only the mesh files used by the MJCF are modified. To force generation, either set AssetConverterBaseCfg.force_usd_conversionAssetConverterBaseCfg.force_usd_conversion to True or delete the output directory.


> **Note** From Isaac Sim 4.5 onwards, the extension name changed from omni.importer.mjcf to isaacsim.asset.importer.mjcf. This converter class now uses the latest extension from Isaac Sim.


Attributes:


cfgcfg The configuration instance for MJCF to USD conversion. usd_dirusd_dir The absolute path to the directory where the generated USD files are stored. usd_file_nameusd_file_name The file name of the generated USD file. usd_instanceable_meshes_pathusd_instanceable_meshes_path The relative path to the USD file with meshes. usd_pathusd_path The absolute path to the generated USD file.


Methods:


__init____init__(cfg) Initializes the class.


```python
cfgcfgcfg::: MjcfConverterCfgMjcfConverterCfg
```

The configuration instance for MJCF to USD conversion.


```python
__init____init____init__((cfgcfgcfg::: MjcfConverterCfgMjcfConverterCfgMjcfConverterCfg))[source][source][source]
```

Initializes the class.


**Parameters:**
 — cfg – The configuration instance for URDF to USD conversion.


```python
propertypropertyproperty usd_dirusd_dirusd_dir::: strstr
```

The absolute path to the directory where the generated USD files are stored.


```python
propertypropertyproperty usd_file_nameusd_file_nameusd_file_name::: strstr
```

The file name of the generated USD file.


```python
propertypropertyproperty usd_instanceable_meshes_pathusd_instanceable_meshes_pathusd_instanceable_meshes_path::: strstr
```

The relative path to the USD file with meshes.


The path is with respect to the USD directory usd_dirusd_dir. This is to ensure that the mesh references in the generated USD file are resolved relatively. Otherwise, it becomes difficult to move the USD asset to a different location.


```python
propertypropertyproperty usd_pathusd_pathusd_path::: strstr
```

The absolute path to the generated USD file.


```python
classclassclass isaaclab.sim.converters.isaaclab.sim.converters.isaaclab.sim.converters.MjcfConverterCfgMjcfConverterCfgMjcfConverterCfg[source][source][source]
```

Bases: AssetConverterBaseCfgAssetConverterBaseCfg


The configuration class for MjcfConverter.


Attributes:


link_densitylink_density Default density used for links. import_inertia_tensorimport_inertia_tensor Import the inertia tensor from mjcf. asset_pathasset_path The absolute path to the asset file to convert into USD. usd_dirusd_dir The output directory path to store the generated USD file. usd_file_nameusd_file_name The name of the generated usd file. force_usd_conversionforce_usd_conversion Force the conversion of the asset file to usd. make_instanceablemake_instanceable Make the generated USD file instanceable. fix_basefix_base Create a fix joint to the root/base link. import_sitesimport_sites Import the sites from the MJCF. self_collisionself_collision Activate self-collisions between links of the articulation.


```python
link_densitylink_densitylink_density::: floatfloat
```

Default density used for links. Defaults to 0.


This setting is only effective if "inertial" properties are missing in the MJCF.


```python
import_inertia_tensorimport_inertia_tensorimport_inertia_tensor::: boolbool
```

Import the inertia tensor from mjcf. Defaults to True.


If the "inertial" tag is missing, then it is imported as an identity.


```python
asset_pathasset_pathasset_path::: strstr
```

The absolute path to the asset file to convert into USD.


```python
usd_dirusd_dirusd_dir::: strstr ||| NoneNone
```

The output directory path to store the generated USD file. Defaults to None.


If None, it is resolved as /tmp/IsaacLab/usd_{date}_{time}_{random}, where the parameters in braces are runtime generated.


```python
usd_file_nameusd_file_nameusd_file_name::: strstr ||| NoneNone
```

The name of the generated usd file. Defaults to None.


If None, it is resolved from the asset file name. For example, if the asset file name is "my_asset.urdf", then the generated USD file name is "my_asset.usd".


If the providing file name does not end with “.usd” or “.usda”, then the extension “.usd” is appended to the file name.


```python
force_usd_conversionforce_usd_conversionforce_usd_conversion::: boolbool
```

Force the conversion of the asset file to usd. Defaults to False.


If True, then the USD file is always generated. It will overwrite the existing USD file if it exists.


```python
make_instanceablemake_instanceablemake_instanceable::: boolbool
```

Make the generated USD file instanceable. Defaults to True.


> **Note** Instancing helps reduce the memory footprint of the asset when multiple copies of the asset are used in the scene. For more information, please check the USD documentation on scene-graph instancingscene-graph instancing.


```python
fix_basefix_basefix_base::: boolbool
```

Create a fix joint to the root/base link. Defaults to True.


```python
import_sitesimport_sitesimport_sites::: boolbool
```

Import the sites from the MJCF. Defaults to True.


```python
self_collisionself_collisionself_collision::: boolbool
```

Activate self-collisions between links of the articulation. Defaults to False.


