# isaaclab.sim.spawners


# isaaclab.sim.spawners


Sub-module containing utilities for creating prims in Omniverse.


Spawners are used to create prims into Omniverse simulator. At their core, they are calling the
USD Python API or Omniverse Kit Commands to create prims. However, they also provide a convenient
interface for creating prims from their respective config classes.


There are two main ways of using the spawners:


1. Using the function from the module import isaaclab.sim as sim_utils from isaaclab.utils.assets import ISAACLAB_NUCLEUS_DIR # spawn from USD file cfg = sim_utils.UsdFileCfg(usd_path=f"{ISAACLAB_NUCLEUS_DIR}/Robots/FrankaEmika/panda_instanceable.usd") prim_path = "/World/myAsset" # spawn using the function from the module sim_utils.spawn_from_usd(prim_path, cfg)

2. Using the func reference in the config class import isaaclab.sim as sim_utils from isaaclab.utils.assets import ISAACLAB_NUCLEUS_DIR # spawn from USD file cfg = sim_utils.UsdFileCfg(usd_path=f"{ISAACLAB_NUCLEUS_DIR}/Robots/FrankaEmika/panda_instanceable.usd") prim_path = "/World/myAsset" # use the `func` reference in the config class cfg.func(prim_path, cfg)


For convenience, we recommend using the second approach, as it allows to easily change the config
class and the function call in a single line of code.


Depending on the type of prim, the spawning-functions can also deal with the creation of prims
over multiple prim path. These need to be provided as a regex prim path expressions, which are
resolved based on the parent prim paths using the
`
isaaclab.sim.utils.clone()
`
 function decorator.
For example:


- `/World/Table_[1,2]/Robot` will create the prims `/World/Table_1/Robot` and `/World/Table_2/Robot` only if the parent prim `/World/Table_1` and `/World/Table_2` exist.

- `/World/Robot_[1,2]` will **NOT** create the prims `/World/Robot_1` and `/World/Robot_2` as the prim path expression can be resolved to multiple prims.


Submodules


| shapesshapes | Sub-module for spawning primitive shapes in the simulation. |

|---|---|

| meshesmeshes | Sub-module for spawning meshes in the simulation. |

| lightslights | Sub-module for spawners that spawn lights in the simulation. |

| sensorssensors | Sub-module for spawners that spawn sensors in the simulation. |

| from_filesfrom_files | Sub-module for spawners that spawn assets from files. |

| materialsmaterials | Sub-module for spawners that spawn USD-based and PhysX-based materials. |

| wrapperswrappers | Sub-module for wrapping spawner configurations. |


Classes


| SpawnerCfgSpawnerCfg | Configuration parameters for spawning an asset. |

|---|---|

| RigidObjectSpawnerCfgRigidObjectSpawnerCfg | Configuration parameters for spawning a rigid asset. |

| DeformableObjectSpawnerCfgDeformableObjectSpawnerCfg | Configuration parameters for spawning a deformable asset. |


## Spawners


```python
classclassclass isaaclab.sim.spawners.isaaclab.sim.spawners.isaaclab.sim.spawners.SpawnerCfgSpawnerCfgSpawnerCfg[source][source][source]
```

Configuration parameters for spawning an asset.


Spawning an asset is done by calling the funcfunc function. The function takes in the prim path to spawn the asset at, the configuration instance and transformation, and returns the prim path of the spawned asset.


The function is typically decorated with isaaclab.sim.spawner.utils.clone() decorator that checks if input prim path is a regex expression and spawns the asset at all matching prims. For this, the decorator uses the Cloner API from Isaac Sim and handles the copy_from_sourcecopy_from_source parameter.


Attributes:


funcfunc Function to use for spawning the asset. visiblevisible Whether the spawned asset should be visible. semantic_tagssemantic_tags List of semantic tags to add to the spawned asset. copy_from_sourcecopy_from_source Whether to copy the asset from the source prim or inherit it.


```python
funcfuncfunc::: CallableCallable[[[[[[.........]]],,, pxr.Usd.Primpxr.Usd.Prim]]]
```

Function to use for spawning the asset.


The function takes in the prim path (or expression) to spawn the asset at, the configuration instance and transformation, and returns the source prim spawned.


```python
visiblevisiblevisible::: boolbool
```

Whether the spawned asset should be visible. Defaults to True.


```python
semantic_tagssemantic_tagssemantic_tags::: listlist[[[tupletuple[[[strstr,,, strstr]]]]]] ||| NoneNone
```

List of semantic tags to add to the spawned asset. Defaults to None, which means no semantic tags will be added.


The semantic tags follow the Replicator Semantic tagging system. Each tag is a tuple of the form (type, data), where type is the type of the tag and data is the semantic label associated with the tag. For example, to annotate a spawned asset in the class avocado, the semantic tag would be [("class", "avocado")].


You can specify multiple semantic tags by passing in a list of tags. For example, to annotate a spawned asset in the class avocado and the color green, the semantic tags would be [("class", "avocado"), ("color", "green")].


> **See also** For more information on the semantics filter, see the documentation for the semantics schema editorsemantics schema editor.


```python
copy_from_sourcecopy_from_sourcecopy_from_source::: boolbool
```

Whether to copy the asset from the source prim or inherit it. Defaults to True.


This parameter is only used when cloning prims. If False, then the asset will be inherited from the source prim, i.e. all USD changes to the source prim will be reflected in the cloned prims.


```python
classclassclass isaaclab.sim.spawners.isaaclab.sim.spawners.isaaclab.sim.spawners.RigidObjectSpawnerCfgRigidObjectSpawnerCfgRigidObjectSpawnerCfg[source][source][source]
```

Bases: SpawnerCfgSpawnerCfg


Configuration parameters for spawning a rigid asset.


> **Note** By default, all properties are set to None. This means that no properties will be added or modified to the prim outside of the properties available by default when spawning the prim.


Attributes:


mass_propsmass_props Mass properties. funcfunc Function to use for spawning the asset. visiblevisible Whether the spawned asset should be visible. semantic_tagssemantic_tags List of semantic tags to add to the spawned asset. copy_from_sourcecopy_from_source Whether to copy the asset from the source prim or inherit it. rigid_propsrigid_props Rigid body properties. collision_propscollision_props Properties to apply to all collision meshes. activate_contact_sensorsactivate_contact_sensors Activate contact reporting on all rigid bodies.


```python
mass_propsmass_propsmass_props::: MassPropertiesCfgMassPropertiesCfg ||| NoneNone
```

Mass properties.


```python
funcfuncfunc::: CallableCallable[[[[[[.........]]],,, pxr.Usd.Primpxr.Usd.Prim]]]
```

Function to use for spawning the asset.


The function takes in the prim path (or expression) to spawn the asset at, the configuration instance and transformation, and returns the source prim spawned.


```python
visiblevisiblevisible::: boolbool
```

Whether the spawned asset should be visible. Defaults to True.


```python
semantic_tagssemantic_tagssemantic_tags::: listlist[[[tupletuple[[[strstr,,, strstr]]]]]] ||| NoneNone
```

List of semantic tags to add to the spawned asset. Defaults to None, which means no semantic tags will be added.


The semantic tags follow the Replicator Semantic tagging system. Each tag is a tuple of the form (type, data), where type is the type of the tag and data is the semantic label associated with the tag. For example, to annotate a spawned asset in the class avocado, the semantic tag would be [("class", "avocado")].


You can specify multiple semantic tags by passing in a list of tags. For example, to annotate a spawned asset in the class avocado and the color green, the semantic tags would be [("class", "avocado"), ("color", "green")].


> **See also** For more information on the semantics filter, see the documentation for the semantics schema editorsemantics schema editor.


```python
copy_from_sourcecopy_from_sourcecopy_from_source::: boolbool
```

Whether to copy the asset from the source prim or inherit it. Defaults to True.


This parameter is only used when cloning prims. If False, then the asset will be inherited from the source prim, i.e. all USD changes to the source prim will be reflected in the cloned prims.


```python
rigid_propsrigid_propsrigid_props::: RigidBodyPropertiesCfgRigidBodyPropertiesCfg ||| NoneNone
```

Rigid body properties.


For making a rigid object static, set the schemas.RigidBodyPropertiesCfg.kinematic_enabled as True. This will make the object static and will not be affected by gravity or other forces.


```python
collision_propscollision_propscollision_props::: CollisionPropertiesCfgCollisionPropertiesCfg ||| NoneNone
```

Properties to apply to all collision meshes.


```python
activate_contact_sensorsactivate_contact_sensorsactivate_contact_sensors::: boolbool
```

Activate contact reporting on all rigid bodies. Defaults to False.


This adds the PhysxContactReporter API to all the rigid bodies in the given prim path and its children.


```python
classclassclass isaaclab.sim.spawners.isaaclab.sim.spawners.isaaclab.sim.spawners.DeformableObjectSpawnerCfgDeformableObjectSpawnerCfgDeformableObjectSpawnerCfg[source][source][source]
```

Bases: SpawnerCfgSpawnerCfg


Configuration parameters for spawning a deformable asset.


Unlike rigid objects, deformable objects are affected by forces and can deform when subjected to external forces. This class is used to configure the properties of the deformable object.


Deformable bodies don’t have a separate collision mesh. The collision mesh is the same as the visual mesh. The collision properties such as rest and collision offsets are specified in the deformable_propsdeformable_props.


> **Note** By default, all properties are set to None. This means that no properties will be added or modified to the prim outside of the properties available by default when spawning the prim.


Attributes:


funcfunc Function to use for spawning the asset. visiblevisible Whether the spawned asset should be visible. semantic_tagssemantic_tags List of semantic tags to add to the spawned asset. copy_from_sourcecopy_from_source Whether to copy the asset from the source prim or inherit it. mass_propsmass_props Mass properties. deformable_propsdeformable_props Deformable body properties.


```python
funcfuncfunc::: CallableCallable[[[[[[.........]]],,, pxr.Usd.Primpxr.Usd.Prim]]]
```

Function to use for spawning the asset.


The function takes in the prim path (or expression) to spawn the asset at, the configuration instance and transformation, and returns the source prim spawned.


```python
visiblevisiblevisible::: boolbool
```

Whether the spawned asset should be visible. Defaults to True.


```python
semantic_tagssemantic_tagssemantic_tags::: listlist[[[tupletuple[[[strstr,,, strstr]]]]]] ||| NoneNone
```

List of semantic tags to add to the spawned asset. Defaults to None, which means no semantic tags will be added.


The semantic tags follow the Replicator Semantic tagging system. Each tag is a tuple of the form (type, data), where type is the type of the tag and data is the semantic label associated with the tag. For example, to annotate a spawned asset in the class avocado, the semantic tag would be [("class", "avocado")].


You can specify multiple semantic tags by passing in a list of tags. For example, to annotate a spawned asset in the class avocado and the color green, the semantic tags would be [("class", "avocado"), ("color", "green")].


> **See also** For more information on the semantics filter, see the documentation for the semantics schema editorsemantics schema editor.


```python
copy_from_sourcecopy_from_sourcecopy_from_source::: boolbool
```

Whether to copy the asset from the source prim or inherit it. Defaults to True.


This parameter is only used when cloning prims. If False, then the asset will be inherited from the source prim, i.e. all USD changes to the source prim will be reflected in the cloned prims.


```python
mass_propsmass_propsmass_props::: MassPropertiesCfgMassPropertiesCfg ||| NoneNone
```

Mass properties.


```python
deformable_propsdeformable_propsdeformable_props::: DeformableBodyPropertiesCfgDeformableBodyPropertiesCfg ||| NoneNone
```

Deformable body properties.


## Shapes


Sub-module for spawning primitive shapes in the simulation.


NVIDIA Omniverse provides various primitive shapes that can be used to create USDGeom prims. Based
on the configuration, the spawned prim can be:


- a visual mesh (no physics)

- a static collider (no rigid body)

- a rigid body (with collision and rigid body properties).


Classes


| ShapeCfgShapeCfg | Configuration parameters for a USD Geometry or Geom prim. |

|---|---|

| CapsuleCfgCapsuleCfg | Configuration parameters for a capsule prim. |

| ConeCfgConeCfg | Configuration parameters for a cone prim. |

| CuboidCfgCuboidCfg | Configuration parameters for a cuboid prim. |

| CylinderCfgCylinderCfg | Configuration parameters for a cylinder prim. |

| SphereCfgSphereCfg | Configuration parameters for a sphere prim. |


```python
classclassclass isaaclab.sim.spawners.shapes.isaaclab.sim.spawners.shapes.isaaclab.sim.spawners.shapes.ShapeCfgShapeCfgShapeCfg[source][source][source]
```

Configuration parameters for a USD Geometry or Geom prim.


Attributes:


visual_material_pathvisual_material_path Path to the visual material to use for the prim. visual_materialvisual_material Visual material properties. physics_material_pathphysics_material_path Path to the physics material to use for the prim. physics_materialphysics_material Physics material properties. visiblevisible Whether the spawned asset should be visible. semantic_tagssemantic_tags List of semantic tags to add to the spawned asset. copy_from_sourcecopy_from_source Whether to copy the asset from the source prim or inherit it. mass_propsmass_props Mass properties. rigid_propsrigid_props Rigid body properties. collision_propscollision_props Properties to apply to all collision meshes. activate_contact_sensorsactivate_contact_sensors Activate contact reporting on all rigid bodies.


```python
visual_material_pathvisual_material_pathvisual_material_path::: strstr
```

Path to the visual material to use for the prim. Defaults to “material”.


If the path is relative, then it will be relative to the prim’s path. This parameter is ignored if visual_material is not None.


```python
visual_materialvisual_materialvisual_material::: VisualMaterialCfgVisualMaterialCfg ||| NoneNone
```

Visual material properties.


> **Note** If None, then no visual material will be added.


```python
physics_material_pathphysics_material_pathphysics_material_path::: strstr
```

Path to the physics material to use for the prim. Defaults to “material”.


If the path is relative, then it will be relative to the prim’s path. This parameter is ignored if physics_material is not None.


```python
physics_materialphysics_materialphysics_material::: PhysicsMaterialCfgPhysicsMaterialCfg ||| NoneNone
```

Physics material properties.


> **Note** If None, then no physics material will be added.


```python
visiblevisiblevisible::: boolbool
```

Whether the spawned asset should be visible. Defaults to True.


```python
semantic_tagssemantic_tagssemantic_tags::: listlist[[[tupletuple[[[strstr,,, strstr]]]]]] ||| NoneNone
```

List of semantic tags to add to the spawned asset. Defaults to None, which means no semantic tags will be added.


The semantic tags follow the Replicator Semantic tagging system. Each tag is a tuple of the form (type, data), where type is the type of the tag and data is the semantic label associated with the tag. For example, to annotate a spawned asset in the class avocado, the semantic tag would be [("class", "avocado")].


You can specify multiple semantic tags by passing in a list of tags. For example, to annotate a spawned asset in the class avocado and the color green, the semantic tags would be [("class", "avocado"), ("color", "green")].


> **See also** For more information on the semantics filter, see the documentation for the semantics schema editorsemantics schema editor.


```python
copy_from_sourcecopy_from_sourcecopy_from_source::: boolbool
```

Whether to copy the asset from the source prim or inherit it. Defaults to True.


This parameter is only used when cloning prims. If False, then the asset will be inherited from the source prim, i.e. all USD changes to the source prim will be reflected in the cloned prims.


```python
mass_propsmass_propsmass_props::: schemas.MassPropertiesCfgschemas.MassPropertiesCfg ||| NoneNone
```

Mass properties.


```python
rigid_propsrigid_propsrigid_props::: schemas.RigidBodyPropertiesCfgschemas.RigidBodyPropertiesCfg ||| NoneNone
```

Rigid body properties.


For making a rigid object static, set the schemas.RigidBodyPropertiesCfg.kinematic_enabled as True. This will make the object static and will not be affected by gravity or other forces.


```python
collision_propscollision_propscollision_props::: schemas.CollisionPropertiesCfgschemas.CollisionPropertiesCfg ||| NoneNone
```

Properties to apply to all collision meshes.


```python
activate_contact_sensorsactivate_contact_sensorsactivate_contact_sensors::: boolbool
```

Activate contact reporting on all rigid bodies. Defaults to False.


This adds the PhysxContactReporter API to all the rigid bodies in the given prim path and its children.


```python
isaaclab.sim.spawners.shapes.isaaclab.sim.spawners.shapes.isaaclab.sim.spawners.shapes.spawn_capsulespawn_capsulespawn_capsule((prim_pathprim_pathprim_path::: strstrstr, cfgcfgcfg::: shapes_cfg.CapsuleCfgshapes_cfg.CapsuleCfgshapes_cfg.CapsuleCfg, translationtranslationtranslation::: tuple[float, float, float] | Nonetupletuple[[[floatfloat,,, floatfloat,,, floatfloat]]] ||| NoneNone === NoneNoneNone, orientationorientationorientation::: tuple[float, float, float, float] | Nonetupletuple[[[floatfloat,,, floatfloat,,, floatfloat,,, floatfloat]]] ||| NoneNone === NoneNoneNone, ******kwargskwargskwargs)) → Usd.Prim→→ Usd.PrimUsd.PrimUsd.Prim[source][source][source]
```

Create a USDGeom-based capsule prim with the given attributes.


For more information, see USDGeomCapsuleUSDGeomCapsule.


> **Note** This function is decorated with clone() that resolves prim path into list of paths if the input prim path is a regex pattern. This is done to support spawning multiple assets from a single and cloning the USD prim at the given path expression.


**Parameters:**
 — prim_path – The prim path or pattern to spawn the asset at. If the prim path is a regex pattern, then the asset is spawned at all the matching prim paths. cfg – The configuration instance. translation – The translation to apply to the prim w.r.t. its parent prim. Defaults to None, in which case this is set to the origin. orientation – The orientation in (w, x, y, z) to apply to the prim w.r.t. its parent prim. Defaults to None, in which case this is set to identity. **kwargs – Additional keyword arguments, like clone_in_fabric.


**Returns:**
 — The created prim.


**Raises:**
 — ValueErrorValueError – If a prim already exists at the given path.


```python
classclassclass isaaclab.sim.spawners.shapes.isaaclab.sim.spawners.shapes.isaaclab.sim.spawners.shapes.CapsuleCfgCapsuleCfgCapsuleCfg[source][source][source]
```

Bases: ShapeCfgShapeCfg


Configuration parameters for a capsule prim.


See spawn_capsule()spawn_capsule() for more information.


Attributes:


visiblevisible Whether the spawned asset should be visible. semantic_tagssemantic_tags List of semantic tags to add to the spawned asset. copy_from_sourcecopy_from_source Whether to copy the asset from the source prim or inherit it. mass_propsmass_props Mass properties. rigid_propsrigid_props Rigid body properties. collision_propscollision_props Properties to apply to all collision meshes. activate_contact_sensorsactivate_contact_sensors Activate contact reporting on all rigid bodies. visual_material_pathvisual_material_path Path to the visual material to use for the prim. visual_materialvisual_material Visual material properties. physics_material_pathphysics_material_path Path to the physics material to use for the prim. physics_materialphysics_material Physics material properties. radiusradius Radius of the capsule (in m). heightheight Height of the capsule (in m). axisaxis Axis of the capsule.


```python
visiblevisiblevisible::: boolbool
```

Whether the spawned asset should be visible. Defaults to True.


```python
semantic_tagssemantic_tagssemantic_tags::: listlist[[[tupletuple[[[strstr,,, strstr]]]]]] ||| NoneNone
```

List of semantic tags to add to the spawned asset. Defaults to None, which means no semantic tags will be added.


The semantic tags follow the Replicator Semantic tagging system. Each tag is a tuple of the form (type, data), where type is the type of the tag and data is the semantic label associated with the tag. For example, to annotate a spawned asset in the class avocado, the semantic tag would be [("class", "avocado")].


You can specify multiple semantic tags by passing in a list of tags. For example, to annotate a spawned asset in the class avocado and the color green, the semantic tags would be [("class", "avocado"), ("color", "green")].


> **See also** For more information on the semantics filter, see the documentation for the semantics schema editorsemantics schema editor.


```python
copy_from_sourcecopy_from_sourcecopy_from_source::: boolbool
```

Whether to copy the asset from the source prim or inherit it. Defaults to True.


This parameter is only used when cloning prims. If False, then the asset will be inherited from the source prim, i.e. all USD changes to the source prim will be reflected in the cloned prims.


```python
mass_propsmass_propsmass_props::: schemas.MassPropertiesCfgschemas.MassPropertiesCfg ||| NoneNone
```

Mass properties.


```python
rigid_propsrigid_propsrigid_props::: schemas.RigidBodyPropertiesCfgschemas.RigidBodyPropertiesCfg ||| NoneNone
```

Rigid body properties.


For making a rigid object static, set the schemas.RigidBodyPropertiesCfg.kinematic_enabled as True. This will make the object static and will not be affected by gravity or other forces.


```python
collision_propscollision_propscollision_props::: schemas.CollisionPropertiesCfgschemas.CollisionPropertiesCfg ||| NoneNone
```

Properties to apply to all collision meshes.


```python
activate_contact_sensorsactivate_contact_sensorsactivate_contact_sensors::: boolbool
```

Activate contact reporting on all rigid bodies. Defaults to False.


This adds the PhysxContactReporter API to all the rigid bodies in the given prim path and its children.


```python
visual_material_pathvisual_material_pathvisual_material_path::: strstr
```

Path to the visual material to use for the prim. Defaults to “material”.


If the path is relative, then it will be relative to the prim’s path. This parameter is ignored if visual_material is not None.


```python
visual_materialvisual_materialvisual_material::: VisualMaterialCfgVisualMaterialCfg ||| NoneNone
```

Visual material properties.


> **Note** If None, then no visual material will be added.


```python
physics_material_pathphysics_material_pathphysics_material_path::: strstr
```

Path to the physics material to use for the prim. Defaults to “material”.


If the path is relative, then it will be relative to the prim’s path. This parameter is ignored if physics_material is not None.


```python
physics_materialphysics_materialphysics_material::: PhysicsMaterialCfgPhysicsMaterialCfg ||| NoneNone
```

Physics material properties.


> **Note** If None, then no physics material will be added.


```python
radiusradiusradius::: floatfloat
```

Radius of the capsule (in m).


```python
heightheightheight::: floatfloat
```

Height of the capsule (in m).


```python
axisaxisaxis::: LiteralLiteral[[['X''X''X',,, 'Y''Y''Y',,, 'Z''Z''Z']]]
```

Axis of the capsule. Defaults to “Z”.


```python
isaaclab.sim.spawners.shapes.isaaclab.sim.spawners.shapes.isaaclab.sim.spawners.shapes.spawn_conespawn_conespawn_cone((prim_pathprim_pathprim_path::: strstrstr, cfgcfgcfg::: shapes_cfg.ConeCfgshapes_cfg.ConeCfgshapes_cfg.ConeCfg, translationtranslationtranslation::: tuple[float, float, float] | Nonetupletuple[[[floatfloat,,, floatfloat,,, floatfloat]]] ||| NoneNone === NoneNoneNone, orientationorientationorientation::: tuple[float, float, float, float] | Nonetupletuple[[[floatfloat,,, floatfloat,,, floatfloat,,, floatfloat]]] ||| NoneNone === NoneNoneNone, ******kwargskwargskwargs)) → Usd.Prim→→ Usd.PrimUsd.PrimUsd.Prim[source][source][source]
```

Create a USDGeom-based cone prim with the given attributes.


For more information, see USDGeomConeUSDGeomCone.


> **Note** This function is decorated with clone() that resolves prim path into list of paths if the input prim path is a regex pattern. This is done to support spawning multiple assets from a single and cloning the USD prim at the given path expression.


**Parameters:**
 — prim_path – The prim path or pattern to spawn the asset at. If the prim path is a regex pattern, then the asset is spawned at all the matching prim paths. cfg – The configuration instance. translation – The translation to apply to the prim w.r.t. its parent prim. Defaults to None, in which case this is set to the origin. orientation – The orientation in (w, x, y, z) to apply to the prim w.r.t. its parent prim. Defaults to None, in which case this is set to identity. **kwargs – Additional keyword arguments, like clone_in_fabric.


**Returns:**
 — The created prim.


**Raises:**
 — ValueErrorValueError – If a prim already exists at the given path.


```python
classclassclass isaaclab.sim.spawners.shapes.isaaclab.sim.spawners.shapes.isaaclab.sim.spawners.shapes.ConeCfgConeCfgConeCfg[source][source][source]
```

Bases: ShapeCfgShapeCfg


Configuration parameters for a cone prim.


See spawn_cone()spawn_cone() for more information.


Attributes:


visiblevisible Whether the spawned asset should be visible. semantic_tagssemantic_tags List of semantic tags to add to the spawned asset. copy_from_sourcecopy_from_source Whether to copy the asset from the source prim or inherit it. mass_propsmass_props Mass properties. rigid_propsrigid_props Rigid body properties. collision_propscollision_props Properties to apply to all collision meshes. activate_contact_sensorsactivate_contact_sensors Activate contact reporting on all rigid bodies. visual_material_pathvisual_material_path Path to the visual material to use for the prim. visual_materialvisual_material Visual material properties. physics_material_pathphysics_material_path Path to the physics material to use for the prim. physics_materialphysics_material Physics material properties. radiusradius Radius of the cone (in m). heightheight Height of the v (in m). axisaxis Axis of the cone.


```python
visiblevisiblevisible::: boolbool
```

Whether the spawned asset should be visible. Defaults to True.


```python
semantic_tagssemantic_tagssemantic_tags::: listlist[[[tupletuple[[[strstr,,, strstr]]]]]] ||| NoneNone
```

List of semantic tags to add to the spawned asset. Defaults to None, which means no semantic tags will be added.


The semantic tags follow the Replicator Semantic tagging system. Each tag is a tuple of the form (type, data), where type is the type of the tag and data is the semantic label associated with the tag. For example, to annotate a spawned asset in the class avocado, the semantic tag would be [("class", "avocado")].


You can specify multiple semantic tags by passing in a list of tags. For example, to annotate a spawned asset in the class avocado and the color green, the semantic tags would be [("class", "avocado"), ("color", "green")].


> **See also** For more information on the semantics filter, see the documentation for the semantics schema editorsemantics schema editor.


```python
copy_from_sourcecopy_from_sourcecopy_from_source::: boolbool
```

Whether to copy the asset from the source prim or inherit it. Defaults to True.


This parameter is only used when cloning prims. If False, then the asset will be inherited from the source prim, i.e. all USD changes to the source prim will be reflected in the cloned prims.


```python
mass_propsmass_propsmass_props::: schemas.MassPropertiesCfgschemas.MassPropertiesCfg ||| NoneNone
```

Mass properties.


```python
rigid_propsrigid_propsrigid_props::: schemas.RigidBodyPropertiesCfgschemas.RigidBodyPropertiesCfg ||| NoneNone
```

Rigid body properties.


For making a rigid object static, set the schemas.RigidBodyPropertiesCfg.kinematic_enabled as True. This will make the object static and will not be affected by gravity or other forces.


```python
collision_propscollision_propscollision_props::: schemas.CollisionPropertiesCfgschemas.CollisionPropertiesCfg ||| NoneNone
```

Properties to apply to all collision meshes.


```python
activate_contact_sensorsactivate_contact_sensorsactivate_contact_sensors::: boolbool
```

Activate contact reporting on all rigid bodies. Defaults to False.


This adds the PhysxContactReporter API to all the rigid bodies in the given prim path and its children.


```python
visual_material_pathvisual_material_pathvisual_material_path::: strstr
```

Path to the visual material to use for the prim. Defaults to “material”.


If the path is relative, then it will be relative to the prim’s path. This parameter is ignored if visual_material is not None.


```python
visual_materialvisual_materialvisual_material::: VisualMaterialCfgVisualMaterialCfg ||| NoneNone
```

Visual material properties.


> **Note** If None, then no visual material will be added.


```python
physics_material_pathphysics_material_pathphysics_material_path::: strstr
```

Path to the physics material to use for the prim. Defaults to “material”.


If the path is relative, then it will be relative to the prim’s path. This parameter is ignored if physics_material is not None.


```python
physics_materialphysics_materialphysics_material::: PhysicsMaterialCfgPhysicsMaterialCfg ||| NoneNone
```

Physics material properties.


> **Note** If None, then no physics material will be added.


```python
radiusradiusradius::: floatfloat
```

Radius of the cone (in m).


```python
heightheightheight::: floatfloat
```

Height of the v (in m).


```python
axisaxisaxis::: LiteralLiteral[[['X''X''X',,, 'Y''Y''Y',,, 'Z''Z''Z']]]
```

Axis of the cone. Defaults to “Z”.


```python
isaaclab.sim.spawners.shapes.isaaclab.sim.spawners.shapes.isaaclab.sim.spawners.shapes.spawn_cuboidspawn_cuboidspawn_cuboid((prim_pathprim_pathprim_path::: strstrstr, cfgcfgcfg::: shapes_cfg.CuboidCfgshapes_cfg.CuboidCfgshapes_cfg.CuboidCfg, translationtranslationtranslation::: tuple[float, float, float] | Nonetupletuple[[[floatfloat,,, floatfloat,,, floatfloat]]] ||| NoneNone === NoneNoneNone, orientationorientationorientation::: tuple[float, float, float, float] | Nonetupletuple[[[floatfloat,,, floatfloat,,, floatfloat,,, floatfloat]]] ||| NoneNone === NoneNoneNone, ******kwargskwargskwargs)) → Usd.Prim→→ Usd.PrimUsd.PrimUsd.Prim[source][source][source]
```

Create a USDGeom-based cuboid prim with the given attributes.


For more information, see USDGeomCubeUSDGeomCube.


> **Note** Since USD only supports cubes, we set the size of the cube to the minimum of the given size and scale the cube accordingly.


> **Note** This function is decorated with clone() that resolves prim path into list of paths if the input prim path is a regex pattern. This is done to support spawning multiple assets from a single and cloning the USD prim at the given path expression.


**Parameters:**
 — prim_path – The prim path or pattern to spawn the asset at. If the prim path is a regex pattern, then the asset is spawned at all the matching prim paths. cfg – The configuration instance. translation – The translation to apply to the prim w.r.t. its parent prim. Defaults to None, in which case this is set to the origin. orientation – The orientation in (w, x, y, z) to apply to the prim w.r.t. its parent prim. Defaults to None, in which case this is set to identity. **kwargs – Additional keyword arguments, like clone_in_fabric.


**Returns:**
 — The created prim.


**Raises:**
 — If a prim already exists at the given path. –


```python
classclassclass isaaclab.sim.spawners.shapes.isaaclab.sim.spawners.shapes.isaaclab.sim.spawners.shapes.CuboidCfgCuboidCfgCuboidCfg[source][source][source]
```

Bases: ShapeCfgShapeCfg


Configuration parameters for a cuboid prim.


See spawn_cuboid()spawn_cuboid() for more information.


Attributes:


sizesize Size of the cuboid. visiblevisible Whether the spawned asset should be visible. semantic_tagssemantic_tags List of semantic tags to add to the spawned asset. copy_from_sourcecopy_from_source Whether to copy the asset from the source prim or inherit it. mass_propsmass_props Mass properties. rigid_propsrigid_props Rigid body properties. collision_propscollision_props Properties to apply to all collision meshes. activate_contact_sensorsactivate_contact_sensors Activate contact reporting on all rigid bodies. visual_material_pathvisual_material_path Path to the visual material to use for the prim. visual_materialvisual_material Visual material properties. physics_material_pathphysics_material_path Path to the physics material to use for the prim. physics_materialphysics_material Physics material properties.


```python
sizesizesize::: tupletuple[[[floatfloat,,, floatfloat,,, floatfloat]]]
```

Size of the cuboid.


```python
visiblevisiblevisible::: boolbool
```

Whether the spawned asset should be visible. Defaults to True.


```python
semantic_tagssemantic_tagssemantic_tags::: listlist[[[tupletuple[[[strstr,,, strstr]]]]]] ||| NoneNone
```

List of semantic tags to add to the spawned asset. Defaults to None, which means no semantic tags will be added.


The semantic tags follow the Replicator Semantic tagging system. Each tag is a tuple of the form (type, data), where type is the type of the tag and data is the semantic label associated with the tag. For example, to annotate a spawned asset in the class avocado, the semantic tag would be [("class", "avocado")].


You can specify multiple semantic tags by passing in a list of tags. For example, to annotate a spawned asset in the class avocado and the color green, the semantic tags would be [("class", "avocado"), ("color", "green")].


> **See also** For more information on the semantics filter, see the documentation for the semantics schema editorsemantics schema editor.


```python
copy_from_sourcecopy_from_sourcecopy_from_source::: boolbool
```

Whether to copy the asset from the source prim or inherit it. Defaults to True.


This parameter is only used when cloning prims. If False, then the asset will be inherited from the source prim, i.e. all USD changes to the source prim will be reflected in the cloned prims.


```python
mass_propsmass_propsmass_props::: schemas.MassPropertiesCfgschemas.MassPropertiesCfg ||| NoneNone
```

Mass properties.


```python
rigid_propsrigid_propsrigid_props::: schemas.RigidBodyPropertiesCfgschemas.RigidBodyPropertiesCfg ||| NoneNone
```

Rigid body properties.


For making a rigid object static, set the schemas.RigidBodyPropertiesCfg.kinematic_enabled as True. This will make the object static and will not be affected by gravity or other forces.


```python
collision_propscollision_propscollision_props::: schemas.CollisionPropertiesCfgschemas.CollisionPropertiesCfg ||| NoneNone
```

Properties to apply to all collision meshes.


```python
activate_contact_sensorsactivate_contact_sensorsactivate_contact_sensors::: boolbool
```

Activate contact reporting on all rigid bodies. Defaults to False.


This adds the PhysxContactReporter API to all the rigid bodies in the given prim path and its children.


```python
visual_material_pathvisual_material_pathvisual_material_path::: strstr
```

Path to the visual material to use for the prim. Defaults to “material”.


If the path is relative, then it will be relative to the prim’s path. This parameter is ignored if visual_material is not None.


```python
visual_materialvisual_materialvisual_material::: VisualMaterialCfgVisualMaterialCfg ||| NoneNone
```

Visual material properties.


> **Note** If None, then no visual material will be added.


```python
physics_material_pathphysics_material_pathphysics_material_path::: strstr
```

Path to the physics material to use for the prim. Defaults to “material”.


If the path is relative, then it will be relative to the prim’s path. This parameter is ignored if physics_material is not None.


```python
physics_materialphysics_materialphysics_material::: PhysicsMaterialCfgPhysicsMaterialCfg ||| NoneNone
```

Physics material properties.


> **Note** If None, then no physics material will be added.


```python
isaaclab.sim.spawners.shapes.isaaclab.sim.spawners.shapes.isaaclab.sim.spawners.shapes.spawn_cylinderspawn_cylinderspawn_cylinder((prim_pathprim_pathprim_path::: strstrstr, cfgcfgcfg::: shapes_cfg.CylinderCfgshapes_cfg.CylinderCfgshapes_cfg.CylinderCfg, translationtranslationtranslation::: tuple[float, float, float] | Nonetupletuple[[[floatfloat,,, floatfloat,,, floatfloat]]] ||| NoneNone === NoneNoneNone, orientationorientationorientation::: tuple[float, float, float, float] | Nonetupletuple[[[floatfloat,,, floatfloat,,, floatfloat,,, floatfloat]]] ||| NoneNone === NoneNoneNone, ******kwargskwargskwargs)) → Usd.Prim→→ Usd.PrimUsd.PrimUsd.Prim[source][source][source]
```

Create a USDGeom-based cylinder prim with the given attributes.


For more information, see USDGeomCylinderUSDGeomCylinder.


> **Note** This function is decorated with clone() that resolves prim path into list of paths if the input prim path is a regex pattern. This is done to support spawning multiple assets from a single and cloning the USD prim at the given path expression.


**Parameters:**
 — prim_path – The prim path or pattern to spawn the asset at. If the prim path is a regex pattern, then the asset is spawned at all the matching prim paths. cfg – The configuration instance. translation – The translation to apply to the prim w.r.t. its parent prim. Defaults to None, in which case this is set to the origin. orientation – The orientation in (w, x, y, z) to apply to the prim w.r.t. its parent prim. Defaults to None, in which case this is set to identity. **kwargs – Additional keyword arguments, like clone_in_fabric.


**Returns:**
 — The created prim.


**Raises:**
 — ValueErrorValueError – If a prim already exists at the given path.


```python
classclassclass isaaclab.sim.spawners.shapes.isaaclab.sim.spawners.shapes.isaaclab.sim.spawners.shapes.CylinderCfgCylinderCfgCylinderCfg[source][source][source]
```

Bases: ShapeCfgShapeCfg


Configuration parameters for a cylinder prim.


See spawn_cylinder()spawn_cylinder() for more information.


Attributes:


radiusradius Radius of the cylinder (in m). heightheight Height of the cylinder (in m). axisaxis Axis of the cylinder. visiblevisible Whether the spawned asset should be visible. semantic_tagssemantic_tags List of semantic tags to add to the spawned asset. copy_from_sourcecopy_from_source Whether to copy the asset from the source prim or inherit it. mass_propsmass_props Mass properties. rigid_propsrigid_props Rigid body properties. collision_propscollision_props Properties to apply to all collision meshes. activate_contact_sensorsactivate_contact_sensors Activate contact reporting on all rigid bodies. visual_material_pathvisual_material_path Path to the visual material to use for the prim. visual_materialvisual_material Visual material properties. physics_material_pathphysics_material_path Path to the physics material to use for the prim. physics_materialphysics_material Physics material properties.


```python
radiusradiusradius::: floatfloat
```

Radius of the cylinder (in m).


```python
heightheightheight::: floatfloat
```

Height of the cylinder (in m).


```python
axisaxisaxis::: LiteralLiteral[[['X''X''X',,, 'Y''Y''Y',,, 'Z''Z''Z']]]
```

Axis of the cylinder. Defaults to “Z”.


```python
visiblevisiblevisible::: boolbool
```

Whether the spawned asset should be visible. Defaults to True.


```python
semantic_tagssemantic_tagssemantic_tags::: listlist[[[tupletuple[[[strstr,,, strstr]]]]]] ||| NoneNone
```

List of semantic tags to add to the spawned asset. Defaults to None, which means no semantic tags will be added.


The semantic tags follow the Replicator Semantic tagging system. Each tag is a tuple of the form (type, data), where type is the type of the tag and data is the semantic label associated with the tag. For example, to annotate a spawned asset in the class avocado, the semantic tag would be [("class", "avocado")].


You can specify multiple semantic tags by passing in a list of tags. For example, to annotate a spawned asset in the class avocado and the color green, the semantic tags would be [("class", "avocado"), ("color", "green")].


> **See also** For more information on the semantics filter, see the documentation for the semantics schema editorsemantics schema editor.


```python
copy_from_sourcecopy_from_sourcecopy_from_source::: boolbool
```

Whether to copy the asset from the source prim or inherit it. Defaults to True.


This parameter is only used when cloning prims. If False, then the asset will be inherited from the source prim, i.e. all USD changes to the source prim will be reflected in the cloned prims.


```python
mass_propsmass_propsmass_props::: schemas.MassPropertiesCfgschemas.MassPropertiesCfg ||| NoneNone
```

Mass properties.


```python
rigid_propsrigid_propsrigid_props::: schemas.RigidBodyPropertiesCfgschemas.RigidBodyPropertiesCfg ||| NoneNone
```

Rigid body properties.


For making a rigid object static, set the schemas.RigidBodyPropertiesCfg.kinematic_enabled as True. This will make the object static and will not be affected by gravity or other forces.


```python
collision_propscollision_propscollision_props::: schemas.CollisionPropertiesCfgschemas.CollisionPropertiesCfg ||| NoneNone
```

Properties to apply to all collision meshes.


```python
activate_contact_sensorsactivate_contact_sensorsactivate_contact_sensors::: boolbool
```

Activate contact reporting on all rigid bodies. Defaults to False.


This adds the PhysxContactReporter API to all the rigid bodies in the given prim path and its children.


```python
visual_material_pathvisual_material_pathvisual_material_path::: strstr
```

Path to the visual material to use for the prim. Defaults to “material”.


If the path is relative, then it will be relative to the prim’s path. This parameter is ignored if visual_material is not None.


```python
visual_materialvisual_materialvisual_material::: VisualMaterialCfgVisualMaterialCfg ||| NoneNone
```

Visual material properties.


> **Note** If None, then no visual material will be added.


```python
physics_material_pathphysics_material_pathphysics_material_path::: strstr
```

Path to the physics material to use for the prim. Defaults to “material”.


If the path is relative, then it will be relative to the prim’s path. This parameter is ignored if physics_material is not None.


```python
physics_materialphysics_materialphysics_material::: PhysicsMaterialCfgPhysicsMaterialCfg ||| NoneNone
```

Physics material properties.


> **Note** If None, then no physics material will be added.


```python
isaaclab.sim.spawners.shapes.isaaclab.sim.spawners.shapes.isaaclab.sim.spawners.shapes.spawn_spherespawn_spherespawn_sphere((prim_pathprim_pathprim_path::: strstrstr, cfgcfgcfg::: shapes_cfg.SphereCfgshapes_cfg.SphereCfgshapes_cfg.SphereCfg, translationtranslationtranslation::: tuple[float, float, float] | Nonetupletuple[[[floatfloat,,, floatfloat,,, floatfloat]]] ||| NoneNone === NoneNoneNone, orientationorientationorientation::: tuple[float, float, float, float] | Nonetupletuple[[[floatfloat,,, floatfloat,,, floatfloat,,, floatfloat]]] ||| NoneNone === NoneNoneNone, ******kwargskwargskwargs)) → Usd.Prim→→ Usd.PrimUsd.PrimUsd.Prim[source][source][source]
```

Create a USDGeom-based sphere prim with the given attributes.


For more information, see USDGeomSphereUSDGeomSphere.


> **Note** This function is decorated with clone() that resolves prim path into list of paths if the input prim path is a regex pattern. This is done to support spawning multiple assets from a single and cloning the USD prim at the given path expression.


**Parameters:**
 — prim_path – The prim path or pattern to spawn the asset at. If the prim path is a regex pattern, then the asset is spawned at all the matching prim paths. cfg – The configuration instance. translation – The translation to apply to the prim w.r.t. its parent prim. Defaults to None, in which case this is set to the origin. orientation – The orientation in (w, x, y, z) to apply to the prim w.r.t. its parent prim. Defaults to None, in which case this is set to identity. **kwargs – Additional keyword arguments, like clone_in_fabric.


**Returns:**
 — The created prim.


**Raises:**
 — ValueErrorValueError – If a prim already exists at the given path.


```python
classclassclass isaaclab.sim.spawners.shapes.isaaclab.sim.spawners.shapes.isaaclab.sim.spawners.shapes.SphereCfgSphereCfgSphereCfg[source][source][source]
```

Bases: ShapeCfgShapeCfg


Configuration parameters for a sphere prim.


See spawn_sphere()spawn_sphere() for more information.


Attributes:


radiusradius Radius of the sphere (in m). visiblevisible Whether the spawned asset should be visible. semantic_tagssemantic_tags List of semantic tags to add to the spawned asset. copy_from_sourcecopy_from_source Whether to copy the asset from the source prim or inherit it. mass_propsmass_props Mass properties. rigid_propsrigid_props Rigid body properties. collision_propscollision_props Properties to apply to all collision meshes. activate_contact_sensorsactivate_contact_sensors Activate contact reporting on all rigid bodies. visual_material_pathvisual_material_path Path to the visual material to use for the prim. visual_materialvisual_material Visual material properties. physics_material_pathphysics_material_path Path to the physics material to use for the prim. physics_materialphysics_material Physics material properties.


```python
radiusradiusradius::: floatfloat
```

Radius of the sphere (in m).


```python
visiblevisiblevisible::: boolbool
```

Whether the spawned asset should be visible. Defaults to True.


```python
semantic_tagssemantic_tagssemantic_tags::: listlist[[[tupletuple[[[strstr,,, strstr]]]]]] ||| NoneNone
```

List of semantic tags to add to the spawned asset. Defaults to None, which means no semantic tags will be added.


The semantic tags follow the Replicator Semantic tagging system. Each tag is a tuple of the form (type, data), where type is the type of the tag and data is the semantic label associated with the tag. For example, to annotate a spawned asset in the class avocado, the semantic tag would be [("class", "avocado")].


You can specify multiple semantic tags by passing in a list of tags. For example, to annotate a spawned asset in the class avocado and the color green, the semantic tags would be [("class", "avocado"), ("color", "green")].


> **See also** For more information on the semantics filter, see the documentation for the semantics schema editorsemantics schema editor.


```python
copy_from_sourcecopy_from_sourcecopy_from_source::: boolbool
```

Whether to copy the asset from the source prim or inherit it. Defaults to True.


This parameter is only used when cloning prims. If False, then the asset will be inherited from the source prim, i.e. all USD changes to the source prim will be reflected in the cloned prims.


```python
mass_propsmass_propsmass_props::: schemas.MassPropertiesCfgschemas.MassPropertiesCfg ||| NoneNone
```

Mass properties.


```python
rigid_propsrigid_propsrigid_props::: schemas.RigidBodyPropertiesCfgschemas.RigidBodyPropertiesCfg ||| NoneNone
```

Rigid body properties.


For making a rigid object static, set the schemas.RigidBodyPropertiesCfg.kinematic_enabled as True. This will make the object static and will not be affected by gravity or other forces.


```python
collision_propscollision_propscollision_props::: schemas.CollisionPropertiesCfgschemas.CollisionPropertiesCfg ||| NoneNone
```

Properties to apply to all collision meshes.


```python
activate_contact_sensorsactivate_contact_sensorsactivate_contact_sensors::: boolbool
```

Activate contact reporting on all rigid bodies. Defaults to False.


This adds the PhysxContactReporter API to all the rigid bodies in the given prim path and its children.


```python
visual_material_pathvisual_material_pathvisual_material_path::: strstr
```

Path to the visual material to use for the prim. Defaults to “material”.


If the path is relative, then it will be relative to the prim’s path. This parameter is ignored if visual_material is not None.


```python
visual_materialvisual_materialvisual_material::: VisualMaterialCfgVisualMaterialCfg ||| NoneNone
```

Visual material properties.


> **Note** If None, then no visual material will be added.


```python
physics_material_pathphysics_material_pathphysics_material_path::: strstr
```

Path to the physics material to use for the prim. Defaults to “material”.


If the path is relative, then it will be relative to the prim’s path. This parameter is ignored if physics_material is not None.


```python
physics_materialphysics_materialphysics_material::: PhysicsMaterialCfgPhysicsMaterialCfg ||| NoneNone
```

Physics material properties.


> **Note** If None, then no physics material will be added.


## Meshes


Sub-module for spawning meshes in the simulation.


NVIDIA Omniverse deals with meshes as
[USDGeomMesh](https://openusd.org/release/api/class_usd_geom_mesh.html)
 prims. This sub-module provides various
configurations to spawn different types of meshes. Based on the configuration, the spawned prim can be:


- a visual mesh (no physics)

- a static collider (no rigid or deformable body)

- a deformable body (with deformable properties)


> **Note** While rigid body properties can be set on a mesh, it is recommended to use the isaaclab.sim.spawners.shapesisaaclab.sim.spawners.shapes module to spawn rigid bodies. This is because USD shapes are more optimized for physics simulations.


Classes


| MeshCfgMeshCfg | Configuration parameters for a USD Geometry or Geom prim. |

|---|---|

| MeshCapsuleCfgMeshCapsuleCfg | Configuration parameters for a capsule mesh prim. |

| MeshConeCfgMeshConeCfg | Configuration parameters for a cone mesh prim. |

| MeshCuboidCfgMeshCuboidCfg | Configuration parameters for a cuboid mesh prim with deformable properties. |

| MeshCylinderCfgMeshCylinderCfg | Configuration parameters for a cylinder mesh prim with deformable properties. |

| MeshSphereCfgMeshSphereCfg | Configuration parameters for a sphere mesh prim with deformable properties. |


```python
classclassclass isaaclab.sim.spawners.meshes.isaaclab.sim.spawners.meshes.isaaclab.sim.spawners.meshes.MeshCfgMeshCfgMeshCfg[source][source][source]
```

Configuration parameters for a USD Geometry or Geom prim.


This class is similar to ShapeCfg but is specifically for meshes.


Meshes support both rigid and deformable properties. However, their schemas are applied at different levels in the USD hierarchy based on the type of the object. These are described below:


- Deformable body properties: Applied to the mesh prim: `{prim_path}/geometry/mesh`.

- Collision properties: Applied to the mesh prim: `{prim_path}/geometry/mesh`.

- Rigid body properties: Applied to the parent prim: `{prim_path}`.


where {prim_path} is the path to the prim in the USD stage and {prim_path}/geometry/mesh is the path to the mesh prim.


> **Note** There are mututally exclusive parameters for rigid and deformable properties. If both are set, then an error will be raised. This also holds if collision and deformable properties are set together.


Attributes:


visual_material_pathvisual_material_path Path to the visual material to use for the prim. visual_materialvisual_material Visual material properties. physics_material_pathphysics_material_path Path to the physics material to use for the prim. physics_materialphysics_material Physics material properties. visiblevisible Whether the spawned asset should be visible. semantic_tagssemantic_tags List of semantic tags to add to the spawned asset. copy_from_sourcecopy_from_source Whether to copy the asset from the source prim or inherit it. mass_propsmass_props Mass properties. deformable_propsdeformable_props Deformable body properties. rigid_propsrigid_props Rigid body properties. collision_propscollision_props Properties to apply to all collision meshes. activate_contact_sensorsactivate_contact_sensors Activate contact reporting on all rigid bodies.


```python
visual_material_pathvisual_material_pathvisual_material_path::: strstr
```

Path to the visual material to use for the prim. Defaults to “material”.


If the path is relative, then it will be relative to the prim’s path. This parameter is ignored if visual_material is not None.


```python
visual_materialvisual_materialvisual_material::: materials.VisualMaterialCfgmaterials.VisualMaterialCfg ||| NoneNone
```

Visual material properties.


> **Note** If None, then no visual material will be added.


```python
physics_material_pathphysics_material_pathphysics_material_path::: strstr
```

Path to the physics material to use for the prim. Defaults to “material”.


If the path is relative, then it will be relative to the prim’s path. This parameter is ignored if physics_material is not None.


```python
physics_materialphysics_materialphysics_material::: materials.PhysicsMaterialCfgmaterials.PhysicsMaterialCfg ||| NoneNone
```

Physics material properties.


> **Note** If None, then no physics material will be added.


```python
visiblevisiblevisible::: boolbool
```

Whether the spawned asset should be visible. Defaults to True.


```python
semantic_tagssemantic_tagssemantic_tags::: listlist[[[tupletuple[[[strstr,,, strstr]]]]]] ||| NoneNone
```

List of semantic tags to add to the spawned asset. Defaults to None, which means no semantic tags will be added.


The semantic tags follow the Replicator Semantic tagging system. Each tag is a tuple of the form (type, data), where type is the type of the tag and data is the semantic label associated with the tag. For example, to annotate a spawned asset in the class avocado, the semantic tag would be [("class", "avocado")].


You can specify multiple semantic tags by passing in a list of tags. For example, to annotate a spawned asset in the class avocado and the color green, the semantic tags would be [("class", "avocado"), ("color", "green")].


> **See also** For more information on the semantics filter, see the documentation for the semantics schema editorsemantics schema editor.


```python
copy_from_sourcecopy_from_sourcecopy_from_source::: boolbool
```

Whether to copy the asset from the source prim or inherit it. Defaults to True.


This parameter is only used when cloning prims. If False, then the asset will be inherited from the source prim, i.e. all USD changes to the source prim will be reflected in the cloned prims.


```python
mass_propsmass_propsmass_props::: schemas.MassPropertiesCfgschemas.MassPropertiesCfg ||| NoneNone
```

Mass properties.


```python
deformable_propsdeformable_propsdeformable_props::: schemas.DeformableBodyPropertiesCfgschemas.DeformableBodyPropertiesCfg ||| NoneNone
```

Deformable body properties.


```python
rigid_propsrigid_propsrigid_props::: schemas.RigidBodyPropertiesCfgschemas.RigidBodyPropertiesCfg ||| NoneNone
```

Rigid body properties.


For making a rigid object static, set the schemas.RigidBodyPropertiesCfg.kinematic_enabled as True. This will make the object static and will not be affected by gravity or other forces.


```python
collision_propscollision_propscollision_props::: schemas.CollisionPropertiesCfgschemas.CollisionPropertiesCfg ||| NoneNone
```

Properties to apply to all collision meshes.


```python
activate_contact_sensorsactivate_contact_sensorsactivate_contact_sensors::: boolbool
```

Activate contact reporting on all rigid bodies. Defaults to False.


This adds the PhysxContactReporter API to all the rigid bodies in the given prim path and its children.


```python
isaaclab.sim.spawners.meshes.isaaclab.sim.spawners.meshes.isaaclab.sim.spawners.meshes.spawn_mesh_capsulespawn_mesh_capsulespawn_mesh_capsule((prim_pathprim_pathprim_path::: strstrstr, cfgcfgcfg::: meshes_cfg.MeshCapsuleCfgmeshes_cfg.MeshCapsuleCfgmeshes_cfg.MeshCapsuleCfg, translationtranslationtranslation::: tuple[float, float, float] | Nonetupletuple[[[floatfloat,,, floatfloat,,, floatfloat]]] ||| NoneNone === NoneNoneNone, orientationorientationorientation::: tuple[float, float, float, float] | Nonetupletuple[[[floatfloat,,, floatfloat,,, floatfloat,,, floatfloat]]] ||| NoneNone === NoneNoneNone, ******kwargskwargskwargs)) → Usd.Prim→→ Usd.PrimUsd.PrimUsd.Prim[source][source][source]
```

Create a USD-Mesh capsule prim with the given attributes.


> **Note** This function is decorated with clone() that resolves prim path into list of paths if the input prim path is a regex pattern. This is done to support spawning multiple assets from a single and cloning the USD prim at the given path expression.


**Parameters:**
 — prim_path – The prim path or pattern to spawn the asset at. If the prim path is a regex pattern, then the asset is spawned at all the matching prim paths. cfg – The configuration instance. translation – The translation to apply to the prim w.r.t. its parent prim. Defaults to None, in which case this is set to the origin. orientation – The orientation in (w, x, y, z) to apply to the prim w.r.t. its parent prim. Defaults to None, in which case this is set to identity. **kwargs – Additional keyword arguments, like clone_in_fabric.


**Returns:**
 — The created prim.


**Raises:**
 — ValueErrorValueError – If a prim already exists at the given path.


```python
classclassclass isaaclab.sim.spawners.meshes.isaaclab.sim.spawners.meshes.isaaclab.sim.spawners.meshes.MeshCapsuleCfgMeshCapsuleCfgMeshCapsuleCfg[source][source][source]
```

Bases: MeshCfgMeshCfg


Configuration parameters for a capsule mesh prim.


See spawn_capsule() for more information.


Attributes:


visiblevisible Whether the spawned asset should be visible. semantic_tagssemantic_tags List of semantic tags to add to the spawned asset. copy_from_sourcecopy_from_source Whether to copy the asset from the source prim or inherit it. mass_propsmass_props Mass properties. deformable_propsdeformable_props Deformable body properties. rigid_propsrigid_props Rigid body properties. collision_propscollision_props Properties to apply to all collision meshes. activate_contact_sensorsactivate_contact_sensors Activate contact reporting on all rigid bodies. visual_material_pathvisual_material_path Path to the visual material to use for the prim. visual_materialvisual_material Visual material properties. physics_material_pathphysics_material_path Path to the physics material to use for the prim. physics_materialphysics_material Physics material properties. radiusradius Radius of the capsule (in m). heightheight Height of the capsule (in m). axisaxis Axis of the capsule.


```python
visiblevisiblevisible::: boolbool
```

Whether the spawned asset should be visible. Defaults to True.


```python
semantic_tagssemantic_tagssemantic_tags::: listlist[[[tupletuple[[[strstr,,, strstr]]]]]] ||| NoneNone
```

List of semantic tags to add to the spawned asset. Defaults to None, which means no semantic tags will be added.


The semantic tags follow the Replicator Semantic tagging system. Each tag is a tuple of the form (type, data), where type is the type of the tag and data is the semantic label associated with the tag. For example, to annotate a spawned asset in the class avocado, the semantic tag would be [("class", "avocado")].


You can specify multiple semantic tags by passing in a list of tags. For example, to annotate a spawned asset in the class avocado and the color green, the semantic tags would be [("class", "avocado"), ("color", "green")].


> **See also** For more information on the semantics filter, see the documentation for the semantics schema editorsemantics schema editor.


```python
copy_from_sourcecopy_from_sourcecopy_from_source::: boolbool
```

Whether to copy the asset from the source prim or inherit it. Defaults to True.


This parameter is only used when cloning prims. If False, then the asset will be inherited from the source prim, i.e. all USD changes to the source prim will be reflected in the cloned prims.


```python
mass_propsmass_propsmass_props::: schemas.MassPropertiesCfgschemas.MassPropertiesCfg ||| NoneNone
```

Mass properties.


```python
deformable_propsdeformable_propsdeformable_props::: schemas.DeformableBodyPropertiesCfgschemas.DeformableBodyPropertiesCfg ||| NoneNone
```

Deformable body properties.


```python
rigid_propsrigid_propsrigid_props::: schemas.RigidBodyPropertiesCfgschemas.RigidBodyPropertiesCfg ||| NoneNone
```

Rigid body properties.


For making a rigid object static, set the schemas.RigidBodyPropertiesCfg.kinematic_enabled as True. This will make the object static and will not be affected by gravity or other forces.


```python
collision_propscollision_propscollision_props::: schemas.CollisionPropertiesCfgschemas.CollisionPropertiesCfg ||| NoneNone
```

Properties to apply to all collision meshes.


```python
activate_contact_sensorsactivate_contact_sensorsactivate_contact_sensors::: boolbool
```

Activate contact reporting on all rigid bodies. Defaults to False.


This adds the PhysxContactReporter API to all the rigid bodies in the given prim path and its children.


```python
visual_material_pathvisual_material_pathvisual_material_path::: strstr
```

Path to the visual material to use for the prim. Defaults to “material”.


If the path is relative, then it will be relative to the prim’s path. This parameter is ignored if visual_material is not None.


```python
visual_materialvisual_materialvisual_material::: materials.VisualMaterialCfgmaterials.VisualMaterialCfg ||| NoneNone
```

Visual material properties.


> **Note** If None, then no visual material will be added.


```python
physics_material_pathphysics_material_pathphysics_material_path::: strstr
```

Path to the physics material to use for the prim. Defaults to “material”.


If the path is relative, then it will be relative to the prim’s path. This parameter is ignored if physics_material is not None.


```python
physics_materialphysics_materialphysics_material::: materials.PhysicsMaterialCfgmaterials.PhysicsMaterialCfg ||| NoneNone
```

Physics material properties.


> **Note** If None, then no physics material will be added.


```python
radiusradiusradius::: floatfloat
```

Radius of the capsule (in m).


```python
heightheightheight::: floatfloat
```

Height of the capsule (in m).


```python
axisaxisaxis::: LiteralLiteral[[['X''X''X',,, 'Y''Y''Y',,, 'Z''Z''Z']]]
```

Axis of the capsule. Defaults to “Z”.


```python
isaaclab.sim.spawners.meshes.isaaclab.sim.spawners.meshes.isaaclab.sim.spawners.meshes.spawn_mesh_conespawn_mesh_conespawn_mesh_cone((prim_pathprim_pathprim_path::: strstrstr, cfgcfgcfg::: meshes_cfg.MeshConeCfgmeshes_cfg.MeshConeCfgmeshes_cfg.MeshConeCfg, translationtranslationtranslation::: tuple[float, float, float] | Nonetupletuple[[[floatfloat,,, floatfloat,,, floatfloat]]] ||| NoneNone === NoneNoneNone, orientationorientationorientation::: tuple[float, float, float, float] | Nonetupletuple[[[floatfloat,,, floatfloat,,, floatfloat,,, floatfloat]]] ||| NoneNone === NoneNoneNone, ******kwargskwargskwargs)) → Usd.Prim→→ Usd.PrimUsd.PrimUsd.Prim[source][source][source]
```

Create a USD-Mesh cone prim with the given attributes.


> **Note** This function is decorated with clone() that resolves prim path into list of paths if the input prim path is a regex pattern. This is done to support spawning multiple assets from a single and cloning the USD prim at the given path expression.


**Parameters:**
 — prim_path – The prim path or pattern to spawn the asset at. If the prim path is a regex pattern, then the asset is spawned at all the matching prim paths. cfg – The configuration instance. translation – The translation to apply to the prim w.r.t. its parent prim. Defaults to None, in which case this is set to the origin. orientation – The orientation in (w, x, y, z) to apply to the prim w.r.t. its parent prim. Defaults to None, in which case this is set to identity. **kwargs – Additional keyword arguments, like clone_in_fabric.


**Returns:**
 — The created prim.


**Raises:**
 — ValueErrorValueError – If a prim already exists at the given path.


```python
classclassclass isaaclab.sim.spawners.meshes.isaaclab.sim.spawners.meshes.isaaclab.sim.spawners.meshes.MeshConeCfgMeshConeCfgMeshConeCfg[source][source][source]
```

Bases: MeshCfgMeshCfg


Configuration parameters for a cone mesh prim.


See spawn_cone() for more information.


Attributes:


visiblevisible Whether the spawned asset should be visible. semantic_tagssemantic_tags List of semantic tags to add to the spawned asset. copy_from_sourcecopy_from_source Whether to copy the asset from the source prim or inherit it. mass_propsmass_props Mass properties. deformable_propsdeformable_props Deformable body properties. rigid_propsrigid_props Rigid body properties. collision_propscollision_props Properties to apply to all collision meshes. activate_contact_sensorsactivate_contact_sensors Activate contact reporting on all rigid bodies. visual_material_pathvisual_material_path Path to the visual material to use for the prim. visual_materialvisual_material Visual material properties. physics_material_pathphysics_material_path Path to the physics material to use for the prim. physics_materialphysics_material Physics material properties. radiusradius Radius of the cone (in m). heightheight Height of the v (in m). axisaxis Axis of the cone.


```python
visiblevisiblevisible::: boolbool
```

Whether the spawned asset should be visible. Defaults to True.


```python
semantic_tagssemantic_tagssemantic_tags::: listlist[[[tupletuple[[[strstr,,, strstr]]]]]] ||| NoneNone
```

List of semantic tags to add to the spawned asset. Defaults to None, which means no semantic tags will be added.


The semantic tags follow the Replicator Semantic tagging system. Each tag is a tuple of the form (type, data), where type is the type of the tag and data is the semantic label associated with the tag. For example, to annotate a spawned asset in the class avocado, the semantic tag would be [("class", "avocado")].


You can specify multiple semantic tags by passing in a list of tags. For example, to annotate a spawned asset in the class avocado and the color green, the semantic tags would be [("class", "avocado"), ("color", "green")].


> **See also** For more information on the semantics filter, see the documentation for the semantics schema editorsemantics schema editor.


```python
copy_from_sourcecopy_from_sourcecopy_from_source::: boolbool
```

Whether to copy the asset from the source prim or inherit it. Defaults to True.


This parameter is only used when cloning prims. If False, then the asset will be inherited from the source prim, i.e. all USD changes to the source prim will be reflected in the cloned prims.


```python
mass_propsmass_propsmass_props::: schemas.MassPropertiesCfgschemas.MassPropertiesCfg ||| NoneNone
```

Mass properties.


```python
deformable_propsdeformable_propsdeformable_props::: schemas.DeformableBodyPropertiesCfgschemas.DeformableBodyPropertiesCfg ||| NoneNone
```

Deformable body properties.


```python
rigid_propsrigid_propsrigid_props::: schemas.RigidBodyPropertiesCfgschemas.RigidBodyPropertiesCfg ||| NoneNone
```

Rigid body properties.


For making a rigid object static, set the schemas.RigidBodyPropertiesCfg.kinematic_enabled as True. This will make the object static and will not be affected by gravity or other forces.


```python
collision_propscollision_propscollision_props::: schemas.CollisionPropertiesCfgschemas.CollisionPropertiesCfg ||| NoneNone
```

Properties to apply to all collision meshes.


```python
activate_contact_sensorsactivate_contact_sensorsactivate_contact_sensors::: boolbool
```

Activate contact reporting on all rigid bodies. Defaults to False.


This adds the PhysxContactReporter API to all the rigid bodies in the given prim path and its children.


```python
visual_material_pathvisual_material_pathvisual_material_path::: strstr
```

Path to the visual material to use for the prim. Defaults to “material”.


If the path is relative, then it will be relative to the prim’s path. This parameter is ignored if visual_material is not None.


```python
visual_materialvisual_materialvisual_material::: materials.VisualMaterialCfgmaterials.VisualMaterialCfg ||| NoneNone
```

Visual material properties.


> **Note** If None, then no visual material will be added.


```python
physics_material_pathphysics_material_pathphysics_material_path::: strstr
```

Path to the physics material to use for the prim. Defaults to “material”.


If the path is relative, then it will be relative to the prim’s path. This parameter is ignored if physics_material is not None.


```python
physics_materialphysics_materialphysics_material::: materials.PhysicsMaterialCfgmaterials.PhysicsMaterialCfg ||| NoneNone
```

Physics material properties.


> **Note** If None, then no physics material will be added.


```python
radiusradiusradius::: floatfloat
```

Radius of the cone (in m).


```python
heightheightheight::: floatfloat
```

Height of the v (in m).


```python
axisaxisaxis::: LiteralLiteral[[['X''X''X',,, 'Y''Y''Y',,, 'Z''Z''Z']]]
```

Axis of the cone. Defaults to “Z”.


```python
isaaclab.sim.spawners.meshes.isaaclab.sim.spawners.meshes.isaaclab.sim.spawners.meshes.spawn_mesh_cuboidspawn_mesh_cuboidspawn_mesh_cuboid((prim_pathprim_pathprim_path::: strstrstr, cfgcfgcfg::: meshes_cfg.MeshCuboidCfgmeshes_cfg.MeshCuboidCfgmeshes_cfg.MeshCuboidCfg, translationtranslationtranslation::: tuple[float, float, float] | Nonetupletuple[[[floatfloat,,, floatfloat,,, floatfloat]]] ||| NoneNone === NoneNoneNone, orientationorientationorientation::: tuple[float, float, float, float] | Nonetupletuple[[[floatfloat,,, floatfloat,,, floatfloat,,, floatfloat]]] ||| NoneNone === NoneNoneNone, ******kwargskwargskwargs)) → Usd.Prim→→ Usd.PrimUsd.PrimUsd.Prim[source][source][source]
```

Create a USD-Mesh cuboid prim with the given attributes.


> **Note** This function is decorated with clone() that resolves prim path into list of paths if the input prim path is a regex pattern. This is done to support spawning multiple assets from a single and cloning the USD prim at the given path expression.


**Parameters:**
 — prim_path – The prim path or pattern to spawn the asset at. If the prim path is a regex pattern, then the asset is spawned at all the matching prim paths. cfg – The configuration instance. translation – The translation to apply to the prim w.r.t. its parent prim. Defaults to None, in which case this is set to the origin. orientation – The orientation in (w, x, y, z) to apply to the prim w.r.t. its parent prim. Defaults to None, in which case this is set to identity. **kwargs – Additional keyword arguments, like clone_in_fabric.


**Returns:**
 — The created prim.


**Raises:**
 — ValueErrorValueError – If a prim already exists at the given path.


```python
classclassclass isaaclab.sim.spawners.meshes.isaaclab.sim.spawners.meshes.isaaclab.sim.spawners.meshes.MeshCuboidCfgMeshCuboidCfgMeshCuboidCfg[source][source][source]
```

Bases: MeshCfgMeshCfg


Configuration parameters for a cuboid mesh prim with deformable properties.


See spawn_mesh_cuboid()spawn_mesh_cuboid() for more information.


Attributes:


sizesize Size of the cuboid (in m). visiblevisible Whether the spawned asset should be visible. semantic_tagssemantic_tags List of semantic tags to add to the spawned asset. copy_from_sourcecopy_from_source Whether to copy the asset from the source prim or inherit it. mass_propsmass_props Mass properties. deformable_propsdeformable_props Deformable body properties. rigid_propsrigid_props Rigid body properties. collision_propscollision_props Properties to apply to all collision meshes. activate_contact_sensorsactivate_contact_sensors Activate contact reporting on all rigid bodies. visual_material_pathvisual_material_path Path to the visual material to use for the prim. visual_materialvisual_material Visual material properties. physics_material_pathphysics_material_path Path to the physics material to use for the prim. physics_materialphysics_material Physics material properties.


```python
sizesizesize::: tupletuple[[[floatfloat,,, floatfloat,,, floatfloat]]]
```

Size of the cuboid (in m).


```python
visiblevisiblevisible::: boolbool
```

Whether the spawned asset should be visible. Defaults to True.


```python
semantic_tagssemantic_tagssemantic_tags::: listlist[[[tupletuple[[[strstr,,, strstr]]]]]] ||| NoneNone
```

List of semantic tags to add to the spawned asset. Defaults to None, which means no semantic tags will be added.


The semantic tags follow the Replicator Semantic tagging system. Each tag is a tuple of the form (type, data), where type is the type of the tag and data is the semantic label associated with the tag. For example, to annotate a spawned asset in the class avocado, the semantic tag would be [("class", "avocado")].


You can specify multiple semantic tags by passing in a list of tags. For example, to annotate a spawned asset in the class avocado and the color green, the semantic tags would be [("class", "avocado"), ("color", "green")].


> **See also** For more information on the semantics filter, see the documentation for the semantics schema editorsemantics schema editor.


```python
copy_from_sourcecopy_from_sourcecopy_from_source::: boolbool
```

Whether to copy the asset from the source prim or inherit it. Defaults to True.


This parameter is only used when cloning prims. If False, then the asset will be inherited from the source prim, i.e. all USD changes to the source prim will be reflected in the cloned prims.


```python
mass_propsmass_propsmass_props::: schemas.MassPropertiesCfgschemas.MassPropertiesCfg ||| NoneNone
```

Mass properties.


```python
deformable_propsdeformable_propsdeformable_props::: schemas.DeformableBodyPropertiesCfgschemas.DeformableBodyPropertiesCfg ||| NoneNone
```

Deformable body properties.


```python
rigid_propsrigid_propsrigid_props::: schemas.RigidBodyPropertiesCfgschemas.RigidBodyPropertiesCfg ||| NoneNone
```

Rigid body properties.


For making a rigid object static, set the schemas.RigidBodyPropertiesCfg.kinematic_enabled as True. This will make the object static and will not be affected by gravity or other forces.


```python
collision_propscollision_propscollision_props::: schemas.CollisionPropertiesCfgschemas.CollisionPropertiesCfg ||| NoneNone
```

Properties to apply to all collision meshes.


```python
activate_contact_sensorsactivate_contact_sensorsactivate_contact_sensors::: boolbool
```

Activate contact reporting on all rigid bodies. Defaults to False.


This adds the PhysxContactReporter API to all the rigid bodies in the given prim path and its children.


```python
visual_material_pathvisual_material_pathvisual_material_path::: strstr
```

Path to the visual material to use for the prim. Defaults to “material”.


If the path is relative, then it will be relative to the prim’s path. This parameter is ignored if visual_material is not None.


```python
visual_materialvisual_materialvisual_material::: materials.VisualMaterialCfgmaterials.VisualMaterialCfg ||| NoneNone
```

Visual material properties.


> **Note** If None, then no visual material will be added.


```python
physics_material_pathphysics_material_pathphysics_material_path::: strstr
```

Path to the physics material to use for the prim. Defaults to “material”.


If the path is relative, then it will be relative to the prim’s path. This parameter is ignored if physics_material is not None.


```python
physics_materialphysics_materialphysics_material::: materials.PhysicsMaterialCfgmaterials.PhysicsMaterialCfg ||| NoneNone
```

Physics material properties.


> **Note** If None, then no physics material will be added.


```python
isaaclab.sim.spawners.meshes.isaaclab.sim.spawners.meshes.isaaclab.sim.spawners.meshes.spawn_mesh_cylinderspawn_mesh_cylinderspawn_mesh_cylinder((prim_pathprim_pathprim_path::: strstrstr, cfgcfgcfg::: meshes_cfg.MeshCylinderCfgmeshes_cfg.MeshCylinderCfgmeshes_cfg.MeshCylinderCfg, translationtranslationtranslation::: tuple[float, float, float] | Nonetupletuple[[[floatfloat,,, floatfloat,,, floatfloat]]] ||| NoneNone === NoneNoneNone, orientationorientationorientation::: tuple[float, float, float, float] | Nonetupletuple[[[floatfloat,,, floatfloat,,, floatfloat,,, floatfloat]]] ||| NoneNone === NoneNoneNone, ******kwargskwargskwargs)) → Usd.Prim→→ Usd.PrimUsd.PrimUsd.Prim[source][source][source]
```

Create a USD-Mesh cylinder prim with the given attributes.


> **Note** This function is decorated with clone() that resolves prim path into list of paths if the input prim path is a regex pattern. This is done to support spawning multiple assets from a single and cloning the USD prim at the given path expression.


**Parameters:**
 — prim_path – The prim path or pattern to spawn the asset at. If the prim path is a regex pattern, then the asset is spawned at all the matching prim paths. cfg – The configuration instance. translation – The translation to apply to the prim w.r.t. its parent prim. Defaults to None, in which case this is set to the origin. orientation – The orientation in (w, x, y, z) to apply to the prim w.r.t. its parent prim. Defaults to None, in which case this is set to identity. **kwargs – Additional keyword arguments, like clone_in_fabric.


**Returns:**
 — The created prim.


**Raises:**
 — ValueErrorValueError – If a prim already exists at the given path.


```python
classclassclass isaaclab.sim.spawners.meshes.isaaclab.sim.spawners.meshes.isaaclab.sim.spawners.meshes.MeshCylinderCfgMeshCylinderCfgMeshCylinderCfg[source][source][source]
```

Bases: MeshCfgMeshCfg


Configuration parameters for a cylinder mesh prim with deformable properties.


See spawn_cylinder() for more information.


Attributes:


radiusradius Radius of the cylinder (in m). heightheight Height of the cylinder (in m). axisaxis Axis of the cylinder. visiblevisible Whether the spawned asset should be visible. semantic_tagssemantic_tags List of semantic tags to add to the spawned asset. copy_from_sourcecopy_from_source Whether to copy the asset from the source prim or inherit it. mass_propsmass_props Mass properties. deformable_propsdeformable_props Deformable body properties. rigid_propsrigid_props Rigid body properties. collision_propscollision_props Properties to apply to all collision meshes. activate_contact_sensorsactivate_contact_sensors Activate contact reporting on all rigid bodies. visual_material_pathvisual_material_path Path to the visual material to use for the prim. visual_materialvisual_material Visual material properties. physics_material_pathphysics_material_path Path to the physics material to use for the prim. physics_materialphysics_material Physics material properties.


```python
radiusradiusradius::: floatfloat
```

Radius of the cylinder (in m).


```python
heightheightheight::: floatfloat
```

Height of the cylinder (in m).


```python
axisaxisaxis::: LiteralLiteral[[['X''X''X',,, 'Y''Y''Y',,, 'Z''Z''Z']]]
```

Axis of the cylinder. Defaults to “Z”.


```python
visiblevisiblevisible::: boolbool
```

Whether the spawned asset should be visible. Defaults to True.


```python
semantic_tagssemantic_tagssemantic_tags::: listlist[[[tupletuple[[[strstr,,, strstr]]]]]] ||| NoneNone
```

List of semantic tags to add to the spawned asset. Defaults to None, which means no semantic tags will be added.


The semantic tags follow the Replicator Semantic tagging system. Each tag is a tuple of the form (type, data), where type is the type of the tag and data is the semantic label associated with the tag. For example, to annotate a spawned asset in the class avocado, the semantic tag would be [("class", "avocado")].


You can specify multiple semantic tags by passing in a list of tags. For example, to annotate a spawned asset in the class avocado and the color green, the semantic tags would be [("class", "avocado"), ("color", "green")].


> **See also** For more information on the semantics filter, see the documentation for the semantics schema editorsemantics schema editor.


```python
copy_from_sourcecopy_from_sourcecopy_from_source::: boolbool
```

Whether to copy the asset from the source prim or inherit it. Defaults to True.


This parameter is only used when cloning prims. If False, then the asset will be inherited from the source prim, i.e. all USD changes to the source prim will be reflected in the cloned prims.


```python
mass_propsmass_propsmass_props::: schemas.MassPropertiesCfgschemas.MassPropertiesCfg ||| NoneNone
```

Mass properties.


```python
deformable_propsdeformable_propsdeformable_props::: schemas.DeformableBodyPropertiesCfgschemas.DeformableBodyPropertiesCfg ||| NoneNone
```

Deformable body properties.


```python
rigid_propsrigid_propsrigid_props::: schemas.RigidBodyPropertiesCfgschemas.RigidBodyPropertiesCfg ||| NoneNone
```

Rigid body properties.


For making a rigid object static, set the schemas.RigidBodyPropertiesCfg.kinematic_enabled as True. This will make the object static and will not be affected by gravity or other forces.


```python
collision_propscollision_propscollision_props::: schemas.CollisionPropertiesCfgschemas.CollisionPropertiesCfg ||| NoneNone
```

Properties to apply to all collision meshes.


```python
activate_contact_sensorsactivate_contact_sensorsactivate_contact_sensors::: boolbool
```

Activate contact reporting on all rigid bodies. Defaults to False.


This adds the PhysxContactReporter API to all the rigid bodies in the given prim path and its children.


```python
visual_material_pathvisual_material_pathvisual_material_path::: strstr
```

Path to the visual material to use for the prim. Defaults to “material”.


If the path is relative, then it will be relative to the prim’s path. This parameter is ignored if visual_material is not None.


```python
visual_materialvisual_materialvisual_material::: materials.VisualMaterialCfgmaterials.VisualMaterialCfg ||| NoneNone
```

Visual material properties.


> **Note** If None, then no visual material will be added.


```python
physics_material_pathphysics_material_pathphysics_material_path::: strstr
```

Path to the physics material to use for the prim. Defaults to “material”.


If the path is relative, then it will be relative to the prim’s path. This parameter is ignored if physics_material is not None.


```python
physics_materialphysics_materialphysics_material::: materials.PhysicsMaterialCfgmaterials.PhysicsMaterialCfg ||| NoneNone
```

Physics material properties.


> **Note** If None, then no physics material will be added.


```python
isaaclab.sim.spawners.meshes.isaaclab.sim.spawners.meshes.isaaclab.sim.spawners.meshes.spawn_mesh_spherespawn_mesh_spherespawn_mesh_sphere((prim_pathprim_pathprim_path::: strstrstr, cfgcfgcfg::: meshes_cfg.MeshSphereCfgmeshes_cfg.MeshSphereCfgmeshes_cfg.MeshSphereCfg, translationtranslationtranslation::: tuple[float, float, float] | Nonetupletuple[[[floatfloat,,, floatfloat,,, floatfloat]]] ||| NoneNone === NoneNoneNone, orientationorientationorientation::: tuple[float, float, float, float] | Nonetupletuple[[[floatfloat,,, floatfloat,,, floatfloat,,, floatfloat]]] ||| NoneNone === NoneNoneNone, ******kwargskwargskwargs)) → Usd.Prim→→ Usd.PrimUsd.PrimUsd.Prim[source][source][source]
```

Create a USD-Mesh sphere prim with the given attributes.


> **Note** This function is decorated with clone() that resolves prim path into list of paths if the input prim path is a regex pattern. This is done to support spawning multiple assets from a single and cloning the USD prim at the given path expression.


**Parameters:**
 — prim_path – The prim path or pattern to spawn the asset at. If the prim path is a regex pattern, then the asset is spawned at all the matching prim paths. cfg – The configuration instance. translation – The translation to apply to the prim w.r.t. its parent prim. Defaults to None, in which case this is set to the origin. orientation – The orientation in (w, x, y, z) to apply to the prim w.r.t. its parent prim. Defaults to None, in which case this is set to identity. **kwargs – Additional keyword arguments, like clone_in_fabric.


**Returns:**
 — The created prim.


**Raises:**
 — ValueErrorValueError – If a prim already exists at the given path.


```python
classclassclass isaaclab.sim.spawners.meshes.isaaclab.sim.spawners.meshes.isaaclab.sim.spawners.meshes.MeshSphereCfgMeshSphereCfgMeshSphereCfg[source][source][source]
```

Bases: MeshCfgMeshCfg


Configuration parameters for a sphere mesh prim with deformable properties.


See spawn_mesh_sphere()spawn_mesh_sphere() for more information.


Attributes:


radiusradius Radius of the sphere (in m). visiblevisible Whether the spawned asset should be visible. semantic_tagssemantic_tags List of semantic tags to add to the spawned asset. copy_from_sourcecopy_from_source Whether to copy the asset from the source prim or inherit it. mass_propsmass_props Mass properties. deformable_propsdeformable_props Deformable body properties. rigid_propsrigid_props Rigid body properties. collision_propscollision_props Properties to apply to all collision meshes. activate_contact_sensorsactivate_contact_sensors Activate contact reporting on all rigid bodies. visual_material_pathvisual_material_path Path to the visual material to use for the prim. visual_materialvisual_material Visual material properties. physics_material_pathphysics_material_path Path to the physics material to use for the prim. physics_materialphysics_material Physics material properties.


```python
radiusradiusradius::: floatfloat
```

Radius of the sphere (in m).


```python
visiblevisiblevisible::: boolbool
```

Whether the spawned asset should be visible. Defaults to True.


```python
semantic_tagssemantic_tagssemantic_tags::: listlist[[[tupletuple[[[strstr,,, strstr]]]]]] ||| NoneNone
```

List of semantic tags to add to the spawned asset. Defaults to None, which means no semantic tags will be added.


The semantic tags follow the Replicator Semantic tagging system. Each tag is a tuple of the form (type, data), where type is the type of the tag and data is the semantic label associated with the tag. For example, to annotate a spawned asset in the class avocado, the semantic tag would be [("class", "avocado")].


You can specify multiple semantic tags by passing in a list of tags. For example, to annotate a spawned asset in the class avocado and the color green, the semantic tags would be [("class", "avocado"), ("color", "green")].


> **See also** For more information on the semantics filter, see the documentation for the semantics schema editorsemantics schema editor.


```python
copy_from_sourcecopy_from_sourcecopy_from_source::: boolbool
```

Whether to copy the asset from the source prim or inherit it. Defaults to True.


This parameter is only used when cloning prims. If False, then the asset will be inherited from the source prim, i.e. all USD changes to the source prim will be reflected in the cloned prims.


```python
mass_propsmass_propsmass_props::: schemas.MassPropertiesCfgschemas.MassPropertiesCfg ||| NoneNone
```

Mass properties.


```python
deformable_propsdeformable_propsdeformable_props::: schemas.DeformableBodyPropertiesCfgschemas.DeformableBodyPropertiesCfg ||| NoneNone
```

Deformable body properties.


```python
rigid_propsrigid_propsrigid_props::: schemas.RigidBodyPropertiesCfgschemas.RigidBodyPropertiesCfg ||| NoneNone
```

Rigid body properties.


For making a rigid object static, set the schemas.RigidBodyPropertiesCfg.kinematic_enabled as True. This will make the object static and will not be affected by gravity or other forces.


```python
collision_propscollision_propscollision_props::: schemas.CollisionPropertiesCfgschemas.CollisionPropertiesCfg ||| NoneNone
```

Properties to apply to all collision meshes.


```python
activate_contact_sensorsactivate_contact_sensorsactivate_contact_sensors::: boolbool
```

Activate contact reporting on all rigid bodies. Defaults to False.


This adds the PhysxContactReporter API to all the rigid bodies in the given prim path and its children.


```python
visual_material_pathvisual_material_pathvisual_material_path::: strstr
```

Path to the visual material to use for the prim. Defaults to “material”.


If the path is relative, then it will be relative to the prim’s path. This parameter is ignored if visual_material is not None.


```python
visual_materialvisual_materialvisual_material::: materials.VisualMaterialCfgmaterials.VisualMaterialCfg ||| NoneNone
```

Visual material properties.


> **Note** If None, then no visual material will be added.


```python
physics_material_pathphysics_material_pathphysics_material_path::: strstr
```

Path to the physics material to use for the prim. Defaults to “material”.


If the path is relative, then it will be relative to the prim’s path. This parameter is ignored if physics_material is not None.


```python
physics_materialphysics_materialphysics_material::: materials.PhysicsMaterialCfgmaterials.PhysicsMaterialCfg ||| NoneNone
```

Physics material properties.


> **Note** If None, then no physics material will be added.


## Lights


Sub-module for spawners that spawn lights in the simulation.


There are various different kinds of lights that can be spawned into the USD stage.
Please check the Omniverse documentation for
[lighting overview](https://docs.omniverse.nvidia.com/materials-and-rendering/latest/lighting.html)
.


Classes


| LightCfgLightCfg | Configuration parameters for creating a light in the scene. |

|---|---|

| CylinderLightCfgCylinderLightCfg | Configuration parameters for creating a cylinder light in the scene. |

| DiskLightCfgDiskLightCfg | Configuration parameters for creating a disk light in the scene. |

| DistantLightCfgDistantLightCfg | Configuration parameters for creating a distant light in the scene. |

| DomeLightCfgDomeLightCfg | Configuration parameters for creating a dome light in the scene. |

| SphereLightCfgSphereLightCfg | Configuration parameters for creating a sphere light in the scene. |


```python
isaaclab.sim.spawners.lights.isaaclab.sim.spawners.lights.isaaclab.sim.spawners.lights.spawn_lightspawn_lightspawn_light((prim_pathprim_pathprim_path::: strstrstr, cfgcfgcfg::: lights_cfg.LightCfglights_cfg.LightCfglights_cfg.LightCfg, translationtranslationtranslation::: tuple[float, float, float] | Nonetupletuple[[[floatfloat,,, floatfloat,,, floatfloat]]] ||| NoneNone === NoneNoneNone, orientationorientationorientation::: tuple[float, float, float, float] | Nonetupletuple[[[floatfloat,,, floatfloat,,, floatfloat,,, floatfloat]]] ||| NoneNone === NoneNoneNone, ******kwargskwargskwargs)) → Usd.Prim→→ Usd.PrimUsd.PrimUsd.Prim[source][source][source]
```

Create a light prim at the specified prim path with the specified configuration.


The created prim is based on the USD.LuxLightUSD.LuxLight API.


> **Note** This function is decorated with clone() that resolves prim path into list of paths if the input prim path is a regex pattern. This is done to support spawning multiple assets from a single and cloning the USD prim at the given path expression.


**Parameters:**
 — prim_path – The prim path or pattern to spawn the asset at. If the prim path is a regex pattern, then the asset is spawned at all the matching prim paths. cfg – The configuration for the light source. translation – The translation of the prim. Defaults to None, in which case this is set to the origin. orientation – The orientation of the prim as (w, x, y, z). Defaults to None, in which case this is set to identity. **kwargs – Additional keyword arguments, like clone_in_fabric.


**Raises:**
 — ValueErrorValueError – When a prim already exists at the specified prim path.


```python
classclassclass isaaclab.sim.spawners.lights.isaaclab.sim.spawners.lights.isaaclab.sim.spawners.lights.LightCfgLightCfgLightCfg[source][source][source]
```

Configuration parameters for creating a light in the scene.


Please refer to the documentation on USD LuxLightUSD LuxLight for more information.


> **Note** The default values for the attributes are those specified in the their official documentation.


Attributes:


prim_typeprim_type The prim type name for the light prim. colorcolor The color of emitted light, in energy-linear terms. enable_color_temperatureenable_color_temperature Enables color temperature. color_temperaturecolor_temperature Color temperature (in Kelvin) representing the white point. normalizenormalize Normalizes power by the surface area of the light. exposureexposure Scales the power of the light exponentially as a power of 2. intensityintensity Scales the power of the light linearly. visiblevisible Whether the spawned asset should be visible. semantic_tagssemantic_tags List of semantic tags to add to the spawned asset. copy_from_sourcecopy_from_source Whether to copy the asset from the source prim or inherit it.


```python
prim_typeprim_typeprim_type::: strstr
```

The prim type name for the light prim.


```python
colorcolorcolor::: tupletuple[[[floatfloat,,, floatfloat,,, floatfloat]]]
```

The color of emitted light, in energy-linear terms. Defaults to white.


```python
enable_color_temperatureenable_color_temperatureenable_color_temperature::: boolbool
```

Enables color temperature. Defaults to false.


```python
color_temperaturecolor_temperaturecolor_temperature::: floatfloat
```

Color temperature (in Kelvin) representing the white point. The valid range is [1000, 10000]. Defaults to 6500K.


The color temperaturecolor temperature corresponds to the warmth or coolness of light. Warmer light has a lower color temperature, while cooler light has a higher color temperature.


> **Note** It only takes effect when enable_color_temperatureenable_color_temperature is true.


```python
normalizenormalizenormalize::: boolbool
```

Normalizes power by the surface area of the light. Defaults to false.


This makes it easier to independently adjust the power and shape of the light, by causing the power to not vary with the area or angular size of the light.


```python
exposureexposureexposure::: floatfloat
```

Scales the power of the light exponentially as a power of 2. Defaults to 0.0.


The result is multiplied against the intensity.


```python
intensityintensityintensity::: floatfloat
```

Scales the power of the light linearly. Defaults to 1.0.


```python
visiblevisiblevisible::: boolbool
```

Whether the spawned asset should be visible. Defaults to True.


```python
semantic_tagssemantic_tagssemantic_tags::: listlist[[[tupletuple[[[strstr,,, strstr]]]]]] ||| NoneNone
```

List of semantic tags to add to the spawned asset. Defaults to None, which means no semantic tags will be added.


The semantic tags follow the Replicator Semantic tagging system. Each tag is a tuple of the form (type, data), where type is the type of the tag and data is the semantic label associated with the tag. For example, to annotate a spawned asset in the class avocado, the semantic tag would be [("class", "avocado")].


You can specify multiple semantic tags by passing in a list of tags. For example, to annotate a spawned asset in the class avocado and the color green, the semantic tags would be [("class", "avocado"), ("color", "green")].


> **See also** For more information on the semantics filter, see the documentation for the semantics schema editorsemantics schema editor.


```python
copy_from_sourcecopy_from_sourcecopy_from_source::: boolbool
```

Whether to copy the asset from the source prim or inherit it. Defaults to True.


This parameter is only used when cloning prims. If False, then the asset will be inherited from the source prim, i.e. all USD changes to the source prim will be reflected in the cloned prims.


```python
classclassclass isaaclab.sim.spawners.lights.isaaclab.sim.spawners.lights.isaaclab.sim.spawners.lights.CylinderLightCfgCylinderLightCfgCylinderLightCfg[source][source][source]
```

Configuration parameters for creating a cylinder light in the scene.


A cylinder light is a light source that emits light from a cylinder. It is useful for simulating fluorescent lights. For more information, please refer to the documentation on USDLux CylinderLightUSDLux CylinderLight.


> **Note** The default values for the attributes are those specified in the their official documentation.


Attributes:


visiblevisible Whether the spawned asset should be visible. semantic_tagssemantic_tags List of semantic tags to add to the spawned asset. copy_from_sourcecopy_from_source Whether to copy the asset from the source prim or inherit it. colorcolor The color of emitted light, in energy-linear terms. enable_color_temperatureenable_color_temperature Enables color temperature. color_temperaturecolor_temperature Color temperature (in Kelvin) representing the white point. normalizenormalize Normalizes power by the surface area of the light. exposureexposure Scales the power of the light exponentially as a power of 2. intensityintensity Scales the power of the light linearly. prim_typeprim_type The prim type name for the light prim. lengthlength Length of the cylinder (in m). radiusradius Radius of the cylinder (in m). treat_as_linetreat_as_line Treats the cylinder as a line source, i.e. a zero-radius cylinder.


```python
visiblevisiblevisible::: boolbool
```

Whether the spawned asset should be visible. Defaults to True.


```python
semantic_tagssemantic_tagssemantic_tags::: listlist[[[tupletuple[[[strstr,,, strstr]]]]]] ||| NoneNone
```

List of semantic tags to add to the spawned asset. Defaults to None, which means no semantic tags will be added.


The semantic tags follow the Replicator Semantic tagging system. Each tag is a tuple of the form (type, data), where type is the type of the tag and data is the semantic label associated with the tag. For example, to annotate a spawned asset in the class avocado, the semantic tag would be [("class", "avocado")].


You can specify multiple semantic tags by passing in a list of tags. For example, to annotate a spawned asset in the class avocado and the color green, the semantic tags would be [("class", "avocado"), ("color", "green")].


> **See also** For more information on the semantics filter, see the documentation for the semantics schema editorsemantics schema editor.


```python
copy_from_sourcecopy_from_sourcecopy_from_source::: boolbool
```

Whether to copy the asset from the source prim or inherit it. Defaults to True.


This parameter is only used when cloning prims. If False, then the asset will be inherited from the source prim, i.e. all USD changes to the source prim will be reflected in the cloned prims.


```python
colorcolorcolor::: tupletuple[[[floatfloat,,, floatfloat,,, floatfloat]]]
```

The color of emitted light, in energy-linear terms. Defaults to white.


```python
enable_color_temperatureenable_color_temperatureenable_color_temperature::: boolbool
```

Enables color temperature. Defaults to false.


```python
color_temperaturecolor_temperaturecolor_temperature::: floatfloat
```

Color temperature (in Kelvin) representing the white point. The valid range is [1000, 10000]. Defaults to 6500K.


The color temperaturecolor temperature corresponds to the warmth or coolness of light. Warmer light has a lower color temperature, while cooler light has a higher color temperature.


> **Note** It only takes effect when enable_color_temperatureenable_color_temperature is true.


```python
normalizenormalizenormalize::: boolbool
```

Normalizes power by the surface area of the light. Defaults to false.


This makes it easier to independently adjust the power and shape of the light, by causing the power to not vary with the area or angular size of the light.


```python
exposureexposureexposure::: floatfloat
```

Scales the power of the light exponentially as a power of 2. Defaults to 0.0.


The result is multiplied against the intensity.


```python
intensityintensityintensity::: floatfloat
```

Scales the power of the light linearly. Defaults to 1.0.


```python
prim_typeprim_typeprim_type::: strstr
```

The prim type name for the light prim.


```python
lengthlengthlength::: floatfloat
```

Length of the cylinder (in m). Defaults to 1.0m.


```python
radiusradiusradius::: floatfloat
```

Radius of the cylinder (in m). Defaults to 0.5m.


```python
treat_as_linetreat_as_linetreat_as_line::: boolbool
```

Treats the cylinder as a line source, i.e. a zero-radius cylinder. Defaults to false.


```python
classclassclass isaaclab.sim.spawners.lights.isaaclab.sim.spawners.lights.isaaclab.sim.spawners.lights.DiskLightCfgDiskLightCfgDiskLightCfg[source][source][source]
```

Configuration parameters for creating a disk light in the scene.


A disk light is a light source that emits light from a disk. It is useful for simulating fluorescent lights. For more information, please refer to the documentation on USDLux DiskLightUSDLux DiskLight.


> **Note** The default values for the attributes are those specified in the their official documentation.


Attributes:


prim_typeprim_type The prim type name for the light prim. radiusradius Radius of the disk (in m). visiblevisible Whether the spawned asset should be visible. semantic_tagssemantic_tags List of semantic tags to add to the spawned asset. copy_from_sourcecopy_from_source Whether to copy the asset from the source prim or inherit it. colorcolor The color of emitted light, in energy-linear terms. enable_color_temperatureenable_color_temperature Enables color temperature. color_temperaturecolor_temperature Color temperature (in Kelvin) representing the white point. normalizenormalize Normalizes power by the surface area of the light. exposureexposure Scales the power of the light exponentially as a power of 2. intensityintensity Scales the power of the light linearly.


```python
prim_typeprim_typeprim_type::: strstr
```

The prim type name for the light prim.


```python
radiusradiusradius::: floatfloat
```

Radius of the disk (in m). Defaults to 0.5m.


```python
visiblevisiblevisible::: boolbool
```

Whether the spawned asset should be visible. Defaults to True.


```python
semantic_tagssemantic_tagssemantic_tags::: listlist[[[tupletuple[[[strstr,,, strstr]]]]]] ||| NoneNone
```

List of semantic tags to add to the spawned asset. Defaults to None, which means no semantic tags will be added.


The semantic tags follow the Replicator Semantic tagging system. Each tag is a tuple of the form (type, data), where type is the type of the tag and data is the semantic label associated with the tag. For example, to annotate a spawned asset in the class avocado, the semantic tag would be [("class", "avocado")].


You can specify multiple semantic tags by passing in a list of tags. For example, to annotate a spawned asset in the class avocado and the color green, the semantic tags would be [("class", "avocado"), ("color", "green")].


> **See also** For more information on the semantics filter, see the documentation for the semantics schema editorsemantics schema editor.


```python
copy_from_sourcecopy_from_sourcecopy_from_source::: boolbool
```

Whether to copy the asset from the source prim or inherit it. Defaults to True.


This parameter is only used when cloning prims. If False, then the asset will be inherited from the source prim, i.e. all USD changes to the source prim will be reflected in the cloned prims.


```python
colorcolorcolor::: tupletuple[[[floatfloat,,, floatfloat,,, floatfloat]]]
```

The color of emitted light, in energy-linear terms. Defaults to white.


```python
enable_color_temperatureenable_color_temperatureenable_color_temperature::: boolbool
```

Enables color temperature. Defaults to false.


```python
color_temperaturecolor_temperaturecolor_temperature::: floatfloat
```

Color temperature (in Kelvin) representing the white point. The valid range is [1000, 10000]. Defaults to 6500K.


The color temperaturecolor temperature corresponds to the warmth or coolness of light. Warmer light has a lower color temperature, while cooler light has a higher color temperature.


> **Note** It only takes effect when enable_color_temperatureenable_color_temperature is true.


```python
normalizenormalizenormalize::: boolbool
```

Normalizes power by the surface area of the light. Defaults to false.


This makes it easier to independently adjust the power and shape of the light, by causing the power to not vary with the area or angular size of the light.


```python
exposureexposureexposure::: floatfloat
```

Scales the power of the light exponentially as a power of 2. Defaults to 0.0.


The result is multiplied against the intensity.


```python
intensityintensityintensity::: floatfloat
```

Scales the power of the light linearly. Defaults to 1.0.


```python
classclassclass isaaclab.sim.spawners.lights.isaaclab.sim.spawners.lights.isaaclab.sim.spawners.lights.DistantLightCfgDistantLightCfgDistantLightCfg[source][source][source]
```

Configuration parameters for creating a distant light in the scene.


A distant light is a light source that is infinitely far away, and emits parallel rays of light. It is useful for simulating sun/moon light. For more information, please refer to the documentation on USDLux DistantLightUSDLux DistantLight.


> **Note** The default values for the attributes are those specified in the their official documentation.


Attributes:


prim_typeprim_type The prim type name for the light prim. angleangle Angular size of the light (in degrees). visiblevisible Whether the spawned asset should be visible. semantic_tagssemantic_tags List of semantic tags to add to the spawned asset. copy_from_sourcecopy_from_source Whether to copy the asset from the source prim or inherit it. colorcolor The color of emitted light, in energy-linear terms. enable_color_temperatureenable_color_temperature Enables color temperature. color_temperaturecolor_temperature Color temperature (in Kelvin) representing the white point. normalizenormalize Normalizes power by the surface area of the light. exposureexposure Scales the power of the light exponentially as a power of 2. intensityintensity Scales the power of the light linearly.


```python
prim_typeprim_typeprim_type::: strstr
```

The prim type name for the light prim.


```python
angleangleangle::: floatfloat
```

Angular size of the light (in degrees). Defaults to 0.53 degrees.


As an example, the Sun is approximately 0.53 degrees as seen from Earth. Higher values broaden the light and therefore soften shadow edges.


```python
visiblevisiblevisible::: boolbool
```

Whether the spawned asset should be visible. Defaults to True.


```python
semantic_tagssemantic_tagssemantic_tags::: listlist[[[tupletuple[[[strstr,,, strstr]]]]]] ||| NoneNone
```

List of semantic tags to add to the spawned asset. Defaults to None, which means no semantic tags will be added.


The semantic tags follow the Replicator Semantic tagging system. Each tag is a tuple of the form (type, data), where type is the type of the tag and data is the semantic label associated with the tag. For example, to annotate a spawned asset in the class avocado, the semantic tag would be [("class", "avocado")].


You can specify multiple semantic tags by passing in a list of tags. For example, to annotate a spawned asset in the class avocado and the color green, the semantic tags would be [("class", "avocado"), ("color", "green")].


> **See also** For more information on the semantics filter, see the documentation for the semantics schema editorsemantics schema editor.


```python
copy_from_sourcecopy_from_sourcecopy_from_source::: boolbool
```

Whether to copy the asset from the source prim or inherit it. Defaults to True.


This parameter is only used when cloning prims. If False, then the asset will be inherited from the source prim, i.e. all USD changes to the source prim will be reflected in the cloned prims.


```python
colorcolorcolor::: tupletuple[[[floatfloat,,, floatfloat,,, floatfloat]]]
```

The color of emitted light, in energy-linear terms. Defaults to white.


```python
enable_color_temperatureenable_color_temperatureenable_color_temperature::: boolbool
```

Enables color temperature. Defaults to false.


```python
color_temperaturecolor_temperaturecolor_temperature::: floatfloat
```

Color temperature (in Kelvin) representing the white point. The valid range is [1000, 10000]. Defaults to 6500K.


The color temperaturecolor temperature corresponds to the warmth or coolness of light. Warmer light has a lower color temperature, while cooler light has a higher color temperature.


> **Note** It only takes effect when enable_color_temperatureenable_color_temperature is true.


```python
normalizenormalizenormalize::: boolbool
```

Normalizes power by the surface area of the light. Defaults to false.


This makes it easier to independently adjust the power and shape of the light, by causing the power to not vary with the area or angular size of the light.


```python
exposureexposureexposure::: floatfloat
```

Scales the power of the light exponentially as a power of 2. Defaults to 0.0.


The result is multiplied against the intensity.


```python
intensityintensityintensity::: floatfloat
```

Scales the power of the light linearly. Defaults to 1.0.


```python
classclassclass isaaclab.sim.spawners.lights.isaaclab.sim.spawners.lights.isaaclab.sim.spawners.lights.DomeLightCfgDomeLightCfgDomeLightCfg[source][source][source]
```

Configuration parameters for creating a dome light in the scene.


A dome light is a light source that emits light inwards from all directions. It is also possible to attach a texture to the dome light, which will be used to emit light. For more information, please refer to the documentation on USDLux DomeLightUSDLux DomeLight.


> **Note** The default values for the attributes are those specified in the their official documentation.


Attributes:


prim_typeprim_type The prim type name for the light prim. texture_filetexture_file A color texture to use on the dome, such as an HDR (high dynamic range) texture intended for IBL (image based lighting). visiblevisible Whether the spawned asset should be visible. semantic_tagssemantic_tags List of semantic tags to add to the spawned asset. copy_from_sourcecopy_from_source Whether to copy the asset from the source prim or inherit it. colorcolor The color of emitted light, in energy-linear terms. enable_color_temperatureenable_color_temperature Enables color temperature. color_temperaturecolor_temperature Color temperature (in Kelvin) representing the white point. normalizenormalize Normalizes power by the surface area of the light. exposureexposure Scales the power of the light exponentially as a power of 2. intensityintensity Scales the power of the light linearly. texture_formattexture_format The parametrization format of the color map file. visible_in_primary_rayvisible_in_primary_ray Whether the dome light is visible in the primary ray.


```python
prim_typeprim_typeprim_type::: strstr
```

The prim type name for the light prim.


```python
texture_filetexture_filetexture_file::: strstr ||| NoneNone
```

A color texture to use on the dome, such as an HDR (high dynamic range) texture intended for IBL (image based lighting). Defaults to None.


If None, the dome will emit a uniform color.


```python
visiblevisiblevisible::: boolbool
```

Whether the spawned asset should be visible. Defaults to True.


```python
semantic_tagssemantic_tagssemantic_tags::: listlist[[[tupletuple[[[strstr,,, strstr]]]]]] ||| NoneNone
```

List of semantic tags to add to the spawned asset. Defaults to None, which means no semantic tags will be added.


The semantic tags follow the Replicator Semantic tagging system. Each tag is a tuple of the form (type, data), where type is the type of the tag and data is the semantic label associated with the tag. For example, to annotate a spawned asset in the class avocado, the semantic tag would be [("class", "avocado")].


You can specify multiple semantic tags by passing in a list of tags. For example, to annotate a spawned asset in the class avocado and the color green, the semantic tags would be [("class", "avocado"), ("color", "green")].


> **See also** For more information on the semantics filter, see the documentation for the semantics schema editorsemantics schema editor.


```python
copy_from_sourcecopy_from_sourcecopy_from_source::: boolbool
```

Whether to copy the asset from the source prim or inherit it. Defaults to True.


This parameter is only used when cloning prims. If False, then the asset will be inherited from the source prim, i.e. all USD changes to the source prim will be reflected in the cloned prims.


```python
colorcolorcolor::: tupletuple[[[floatfloat,,, floatfloat,,, floatfloat]]]
```

The color of emitted light, in energy-linear terms. Defaults to white.


```python
enable_color_temperatureenable_color_temperatureenable_color_temperature::: boolbool
```

Enables color temperature. Defaults to false.


```python
color_temperaturecolor_temperaturecolor_temperature::: floatfloat
```

Color temperature (in Kelvin) representing the white point. The valid range is [1000, 10000]. Defaults to 6500K.


The color temperaturecolor temperature corresponds to the warmth or coolness of light. Warmer light has a lower color temperature, while cooler light has a higher color temperature.


> **Note** It only takes effect when enable_color_temperatureenable_color_temperature is true.


```python
normalizenormalizenormalize::: boolbool
```

Normalizes power by the surface area of the light. Defaults to false.


This makes it easier to independently adjust the power and shape of the light, by causing the power to not vary with the area or angular size of the light.


```python
exposureexposureexposure::: floatfloat
```

Scales the power of the light exponentially as a power of 2. Defaults to 0.0.


The result is multiplied against the intensity.


```python
intensityintensityintensity::: floatfloat
```

Scales the power of the light linearly. Defaults to 1.0.


```python
texture_formattexture_formattexture_format::: LiteralLiteral[[['automatic''automatic''automatic',,, 'latlong''latlong''latlong',,, 'mirroredBall''mirroredBall''mirroredBall',,, 'angular''angular''angular',,, 'cubeMapVerticalCross''cubeMapVerticalCross''cubeMapVerticalCross']]]
```

The parametrization format of the color map file. Defaults to “automatic”.


Valid values are:


- `"automatic"`: Tries to determine the layout from the file itself. For example, Renderman texture files embed an explicit parameterization.

- `"latlong"`: Latitude as X, longitude as Y.

- `"mirroredBall"`: An image of the environment reflected in a sphere, using an implicitly orthogonal projection.

- `"angular"`: Similar to mirroredBall but the radial dimension is mapped linearly to the angle, providing better sampling at the edges.

- `"cubeMapVerticalCross"`: A cube map with faces laid out as a vertical cross.


```python
visible_in_primary_rayvisible_in_primary_rayvisible_in_primary_ray::: boolbool
```

Whether the dome light is visible in the primary ray. Defaults to True.


If true, the texture in the sky is visible, otherwise the sky is black.


```python
classclassclass isaaclab.sim.spawners.lights.isaaclab.sim.spawners.lights.isaaclab.sim.spawners.lights.SphereLightCfgSphereLightCfgSphereLightCfg[source][source][source]
```

Configuration parameters for creating a sphere light in the scene.


A sphere light is a light source that emits light outward from a sphere. For more information, please refer to the documentation on USDLux SphereLightUSDLux SphereLight.


> **Note** The default values for the attributes are those specified in the their official documentation.


Attributes:


visiblevisible Whether the spawned asset should be visible. semantic_tagssemantic_tags List of semantic tags to add to the spawned asset. copy_from_sourcecopy_from_source Whether to copy the asset from the source prim or inherit it. colorcolor The color of emitted light, in energy-linear terms. enable_color_temperatureenable_color_temperature Enables color temperature. color_temperaturecolor_temperature Color temperature (in Kelvin) representing the white point. normalizenormalize Normalizes power by the surface area of the light. exposureexposure Scales the power of the light exponentially as a power of 2. intensityintensity Scales the power of the light linearly. prim_typeprim_type The prim type name for the light prim. radiusradius Radius of the sphere. treat_as_pointtreat_as_point Treats the sphere as a point source, i.e. a zero-radius sphere.


```python
visiblevisiblevisible::: boolbool
```

Whether the spawned asset should be visible. Defaults to True.


```python
semantic_tagssemantic_tagssemantic_tags::: listlist[[[tupletuple[[[strstr,,, strstr]]]]]] ||| NoneNone
```

List of semantic tags to add to the spawned asset. Defaults to None, which means no semantic tags will be added.


The semantic tags follow the Replicator Semantic tagging system. Each tag is a tuple of the form (type, data), where type is the type of the tag and data is the semantic label associated with the tag. For example, to annotate a spawned asset in the class avocado, the semantic tag would be [("class", "avocado")].


You can specify multiple semantic tags by passing in a list of tags. For example, to annotate a spawned asset in the class avocado and the color green, the semantic tags would be [("class", "avocado"), ("color", "green")].


> **See also** For more information on the semantics filter, see the documentation for the semantics schema editorsemantics schema editor.


```python
copy_from_sourcecopy_from_sourcecopy_from_source::: boolbool
```

Whether to copy the asset from the source prim or inherit it. Defaults to True.


This parameter is only used when cloning prims. If False, then the asset will be inherited from the source prim, i.e. all USD changes to the source prim will be reflected in the cloned prims.


```python
colorcolorcolor::: tupletuple[[[floatfloat,,, floatfloat,,, floatfloat]]]
```

The color of emitted light, in energy-linear terms. Defaults to white.


```python
enable_color_temperatureenable_color_temperatureenable_color_temperature::: boolbool
```

Enables color temperature. Defaults to false.


```python
color_temperaturecolor_temperaturecolor_temperature::: floatfloat
```

Color temperature (in Kelvin) representing the white point. The valid range is [1000, 10000]. Defaults to 6500K.


The color temperaturecolor temperature corresponds to the warmth or coolness of light. Warmer light has a lower color temperature, while cooler light has a higher color temperature.


> **Note** It only takes effect when enable_color_temperatureenable_color_temperature is true.


```python
normalizenormalizenormalize::: boolbool
```

Normalizes power by the surface area of the light. Defaults to false.


This makes it easier to independently adjust the power and shape of the light, by causing the power to not vary with the area or angular size of the light.


```python
exposureexposureexposure::: floatfloat
```

Scales the power of the light exponentially as a power of 2. Defaults to 0.0.


The result is multiplied against the intensity.


```python
intensityintensityintensity::: floatfloat
```

Scales the power of the light linearly. Defaults to 1.0.


```python
prim_typeprim_typeprim_type::: strstr
```

The prim type name for the light prim.


```python
radiusradiusradius::: floatfloat
```

Radius of the sphere. Defaults to 0.5m.


```python
treat_as_pointtreat_as_pointtreat_as_point::: boolbool
```

Treats the sphere as a point source, i.e. a zero-radius sphere. Defaults to false.


## Sensors


Sub-module for spawners that spawn sensors in the simulation.


Currently, the following sensors are supported:


- Camera: A USD camera prim with settings for pinhole or fisheye projections.


Classes


| PinholeCameraCfgPinholeCameraCfg | Configuration parameters for a USD camera prim with pinhole camera settings. |

|---|---|

| FisheyeCameraCfgFisheyeCameraCfg | Configuration parameters for a USD camera prim with fish-eye camerafish-eye camera settings. |


```python
isaaclab.sim.spawners.sensors.isaaclab.sim.spawners.sensors.isaaclab.sim.spawners.sensors.spawn_cameraspawn_cameraspawn_camera((prim_pathprim_pathprim_path::: strstrstr, cfgcfgcfg::: sensors_cfg.PinholeCameraCfg | sensors_cfg.FisheyeCameraCfgsensors_cfg.PinholeCameraCfgsensors_cfg.PinholeCameraCfg ||| sensors_cfg.FisheyeCameraCfgsensors_cfg.FisheyeCameraCfg, translationtranslationtranslation::: tuple[float, float, float] | Nonetupletuple[[[floatfloat,,, floatfloat,,, floatfloat]]] ||| NoneNone === NoneNoneNone, orientationorientationorientation::: tuple[float, float, float, float] | Nonetupletuple[[[floatfloat,,, floatfloat,,, floatfloat,,, floatfloat]]] ||| NoneNone === NoneNoneNone, ******kwargskwargskwargs)) → Usd.Prim→→ Usd.PrimUsd.PrimUsd.Prim[source][source][source]
```

Create a USD camera prim with given projection type.


The function creates various attributes on the camera prim that specify the camera’s properties. These are later used by omni.replicator.core to render the scene with the given camera.


> **Note** This function is decorated with clone() that resolves prim path into list of paths if the input prim path is a regex pattern. This is done to support spawning multiple assets from a single and cloning the USD prim at the given path expression.


**Parameters:**
 — prim_path – The prim path or pattern to spawn the asset at. If the prim path is a regex pattern, then the asset is spawned at all the matching prim paths. cfg – The configuration instance. translation – The translation to apply to the prim w.r.t. its parent prim. Defaults to None, in which case this is set to the origin. orientation – The orientation in (w, x, y, z) to apply to the prim w.r.t. its parent prim. Defaults to None, in which case this is set to identity. **kwargs – Additional keyword arguments, like clone_in_fabric.


**Returns:**
 — The created prim.


**Raises:**
 — ValueErrorValueError – If a prim already exists at the given path.


```python
classclassclass isaaclab.sim.spawners.sensors.isaaclab.sim.spawners.sensors.isaaclab.sim.spawners.sensors.PinholeCameraCfgPinholeCameraCfgPinholeCameraCfg[source][source][source]
```

Configuration parameters for a USD camera prim with pinhole camera settings.


For more information on the parameters, please refer to the camera documentationcamera documentation.


```python
..note ::
```

Focal length as well as the aperture sizes and offsets are set as a tenth of the world unit. In our case, the world unit is Meter s.t. all of these values are set in cm.


Attributes:


projection_typeprojection_type Type of projection to use for the camera. clipping_rangeclipping_range Near and far clipping distances (in m). focal_lengthfocal_length Perspective focal length (in cm). focus_distancefocus_distance Distance from the camera to the focus plane (in m). f_stopf_stop Lens aperture. horizontal_aperturehorizontal_aperture Horizontal aperture (in cm). vertical_aperturevertical_aperture Vertical aperture (in mm). horizontal_aperture_offsethorizontal_aperture_offset Offsets Resolution/Film gate horizontally. vertical_aperture_offsetvertical_aperture_offset Offsets Resolution/Film gate vertically. lock_cameralock_camera Locks the camera in the Omniverse viewport. visiblevisible Whether the spawned asset should be visible. semantic_tagssemantic_tags List of semantic tags to add to the spawned asset. copy_from_sourcecopy_from_source Whether to copy the asset from the source prim or inherit it.


Methods:


from_intrinsic_matrixfrom_intrinsic_matrix(intrinsic_matrix, ...) Create a PinholeCameraCfgPinholeCameraCfg class instance from an intrinsic matrix.


```python
projection_typeprojection_typeprojection_type::: strstr
```

Type of projection to use for the camera. Defaults to “pinhole”.


> **Note** Currently only “pinhole” is supported.


```python
clipping_rangeclipping_rangeclipping_range::: tupletuple[[[floatfloat,,, floatfloat]]]
```

Near and far clipping distances (in m). Defaults to (0.01, 1e6).


The minimum clipping range will shift the camera forward by the specified distance. Don’t set it too high to avoid issues for distance related data types (e.g., distance_to_image_plane).


```python
focal_lengthfocal_lengthfocal_length::: floatfloat
```

Perspective focal length (in cm). Defaults to 24.0cm.


Longer lens lengths narrower FOV, shorter lens lengths wider FOV.


```python
focus_distancefocus_distancefocus_distance::: floatfloat
```

Distance from the camera to the focus plane (in m). Defaults to 400.0.


The distance at which perfect sharpness is achieved.


```python
f_stopf_stopf_stop::: floatfloat
```

Lens aperture. Defaults to 0.0, which turns off focusing.


Controls Distance Blurring. Lower Numbers decrease focus range, larger numbers increase it.


```python
horizontal_aperturehorizontal_aperturehorizontal_aperture::: floatfloat
```

Horizontal aperture (in cm). Defaults to 20.955 cm.


Emulates sensor/film width on a camera.


> **Note** The default value is the horizontal aperture of a 35 mm spherical projector.


```python
vertical_aperturevertical_aperturevertical_aperture::: floatfloat ||| NoneNone
```

Vertical aperture (in mm). Defaults to None.


Emulates sensor/film height on a camera. If None, then the vertical aperture is calculated based on the horizontal aperture and the aspect ratio of the image to maintain squared pixels. This is calculated as:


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
lock_cameralock_cameralock_camera::: boolbool
```

Locks the camera in the Omniverse viewport. Defaults to True.


If True, then the camera remains fixed at its configured transform. This is useful when wanting to view the camera output on the GUI and not accidentally moving the camera through the GUI interactions.


```python
classmethodclassmethodclassmethod from_intrinsic_matrixfrom_intrinsic_matrixfrom_intrinsic_matrix((intrinsic_matrixintrinsic_matrixintrinsic_matrix::: list[float]listlist[[[floatfloat]]], widthwidthwidth::: intintint, heightheightheight::: intintint, clipping_rangeclipping_rangeclipping_range::: tuple[float, float]tupletuple[[[floatfloat,,, floatfloat]]] === (0.01, 1000000.0)(0.01,(0.01, 1000000.0)1000000.0), focal_lengthfocal_lengthfocal_length::: float | Nonefloatfloat ||| NoneNone === NoneNoneNone, focus_distancefocus_distancefocus_distance::: floatfloatfloat === 400.0400.0400.0, f_stopf_stopf_stop::: floatfloatfloat === 0.00.00.0, projection_typeprojection_typeprojection_type::: strstrstr === 'pinhole''pinhole''pinhole', lock_cameralock_cameralock_camera::: boolboolbool === TrueTrueTrue)) → PinholeCameraCfg→→ PinholeCameraCfgPinholeCameraCfgPinholeCameraCfg[source][source][source]
```

Create a PinholeCameraCfgPinholeCameraCfg class instance from an intrinsic matrix.


The intrinsic matrix is a 3x3 matrix that defines the mapping between the 3D world coordinates and the 2D image. The matrix is defined as:


$$
\[\begin{split}I_{cam} = \begin{bmatrix}
f_x & 0 & c_x \\
0 & f_y & c_y \\
0 & 0 & 1
\\end{bmatrix},\end{split}\]
$$

where \(f_x\) and \(f_y\) are the focal length along x and y direction, while \(c_x\) and \(c_y\) are the principle point offsets along x and y direction respectively.


**Parameters:**
 — intrinsic_matrix – Intrinsic matrix of the camera in row-major format. The matrix is defined as [f_x, 0, c_x, 0, f_y, c_y, 0, 0, 1]. Shape is (9,). width – Width of the image (in pixels). height – Height of the image (in pixels). clipping_range – Near and far clipping distances (in m). Defaults to (0.01, 1e6). focal_length – Perspective focal length (in cm) used to calculate pixel size. Defaults to None. If None focal_length will be calculated 1 / width. focus_distance – Distance from the camera to the focus plane (in m). Defaults to 400.0 m. f_stop – Lens aperture. Defaults to 0.0, which turns off focusing. projection_type – Type of projection to use for the camera. Defaults to “pinhole”. lock_camera – Locks the camera in the Omniverse viewport. Defaults to True.


**Returns:**
 — An instance of the PinholeCameraCfgPinholeCameraCfg class.


```python
visiblevisiblevisible::: boolbool
```

Whether the spawned asset should be visible. Defaults to True.


```python
semantic_tagssemantic_tagssemantic_tags::: listlist[[[tupletuple[[[strstr,,, strstr]]]]]] ||| NoneNone
```

List of semantic tags to add to the spawned asset. Defaults to None, which means no semantic tags will be added.


The semantic tags follow the Replicator Semantic tagging system. Each tag is a tuple of the form (type, data), where type is the type of the tag and data is the semantic label associated with the tag. For example, to annotate a spawned asset in the class avocado, the semantic tag would be [("class", "avocado")].


You can specify multiple semantic tags by passing in a list of tags. For example, to annotate a spawned asset in the class avocado and the color green, the semantic tags would be [("class", "avocado"), ("color", "green")].


> **See also** For more information on the semantics filter, see the documentation for the semantics schema editorsemantics schema editor.


```python
copy_from_sourcecopy_from_sourcecopy_from_source::: boolbool
```

Whether to copy the asset from the source prim or inherit it. Defaults to True.


This parameter is only used when cloning prims. If False, then the asset will be inherited from the source prim, i.e. all USD changes to the source prim will be reflected in the cloned prims.


```python
classclassclass isaaclab.sim.spawners.sensors.isaaclab.sim.spawners.sensors.isaaclab.sim.spawners.sensors.FisheyeCameraCfgFisheyeCameraCfgFisheyeCameraCfg[source][source][source]
```

Configuration parameters for a USD camera prim with fish-eye camerafish-eye camera settings.


For more information on the parameters, please refer to the camera documentationcamera documentation.


> **Note** The default values are taken from the Replicator cameraReplicator camera function.


Attributes:


projection_typeprojection_type Type of projection to use for the camera. visiblevisible Whether the spawned asset should be visible. semantic_tagssemantic_tags List of semantic tags to add to the spawned asset. copy_from_sourcecopy_from_source Whether to copy the asset from the source prim or inherit it. clipping_rangeclipping_range Near and far clipping distances (in m). focal_lengthfocal_length Perspective focal length (in cm). focus_distancefocus_distance Distance from the camera to the focus plane (in m). f_stopf_stop Lens aperture. horizontal_aperturehorizontal_aperture Horizontal aperture (in cm). vertical_aperturevertical_aperture Vertical aperture (in mm). horizontal_aperture_offsethorizontal_aperture_offset Offsets Resolution/Film gate horizontally. vertical_aperture_offsetvertical_aperture_offset Offsets Resolution/Film gate vertically. lock_cameralock_camera Locks the camera in the Omniverse viewport. fisheye_nominal_widthfisheye_nominal_width Nominal width of fisheye lens model (in pixels). fisheye_nominal_heightfisheye_nominal_height Nominal height of fisheye lens model (in pixels). fisheye_optical_centre_xfisheye_optical_centre_x Horizontal optical centre position of fisheye lens model (in pixels). fisheye_optical_centre_yfisheye_optical_centre_y Vertical optical centre position of fisheye lens model (in pixels). fisheye_max_fovfisheye_max_fov Maximum field of view of fisheye lens model (in degrees). fisheye_polynomial_afisheye_polynomial_a First component of fisheye polynomial. fisheye_polynomial_bfisheye_polynomial_b Second component of fisheye polynomial. fisheye_polynomial_cfisheye_polynomial_c Third component of fisheye polynomial. fisheye_polynomial_dfisheye_polynomial_d Fourth component of fisheye polynomial. fisheye_polynomial_efisheye_polynomial_e Fifth component of fisheye polynomial. fisheye_polynomial_ffisheye_polynomial_f Sixth component of fisheye polynomial.


```python
projection_typeprojection_typeprojection_type::: LiteralLiteral[[['fisheyePolynomial''fisheyePolynomial''fisheyePolynomial',,, 'fisheyeSpherical''fisheyeSpherical''fisheyeSpherical',,, 'fisheyeKannalaBrandtK3''fisheyeKannalaBrandtK3''fisheyeKannalaBrandtK3',,, 'fisheyeRadTanThinPrism''fisheyeRadTanThinPrism''fisheyeRadTanThinPrism',,, 'omniDirectionalStereo''omniDirectionalStereo''omniDirectionalStereo']]]
```

Type of projection to use for the camera. Defaults to “fisheyePolynomial”.


Available options:


- `"fisheyePolynomial"`: Fisheye camera model with \(360^{\circ}\) spherical projection.

- `"fisheyeSpherical"`: Fisheye camera model with \(360^{\circ}\) full-frame projection.

- `"fisheyeKannalaBrandtK3"`: Fisheye camera model using the Kannala-Brandt K3 distortion model.

- `"fisheyeRadTanThinPrism"`: Fisheye camera model that combines radial and tangential distortions.

- `"omniDirectionalStereo"`: Fisheye camera model supporting \(360^{\circ}\) stereoscopic imaging.


```python
visiblevisiblevisible::: boolbool
```

Whether the spawned asset should be visible. Defaults to True.


```python
semantic_tagssemantic_tagssemantic_tags::: listlist[[[tupletuple[[[strstr,,, strstr]]]]]] ||| NoneNone
```

List of semantic tags to add to the spawned asset. Defaults to None, which means no semantic tags will be added.


The semantic tags follow the Replicator Semantic tagging system. Each tag is a tuple of the form (type, data), where type is the type of the tag and data is the semantic label associated with the tag. For example, to annotate a spawned asset in the class avocado, the semantic tag would be [("class", "avocado")].


You can specify multiple semantic tags by passing in a list of tags. For example, to annotate a spawned asset in the class avocado and the color green, the semantic tags would be [("class", "avocado"), ("color", "green")].


> **See also** For more information on the semantics filter, see the documentation for the semantics schema editorsemantics schema editor.


```python
copy_from_sourcecopy_from_sourcecopy_from_source::: boolbool
```

Whether to copy the asset from the source prim or inherit it. Defaults to True.


This parameter is only used when cloning prims. If False, then the asset will be inherited from the source prim, i.e. all USD changes to the source prim will be reflected in the cloned prims.


```python
clipping_rangeclipping_rangeclipping_range::: tupletuple[[[floatfloat,,, floatfloat]]]
```

Near and far clipping distances (in m). Defaults to (0.01, 1e6).


The minimum clipping range will shift the camera forward by the specified distance. Don’t set it too high to avoid issues for distance related data types (e.g., distance_to_image_plane).


```python
focal_lengthfocal_lengthfocal_length::: floatfloat
```

Perspective focal length (in cm). Defaults to 24.0cm.


Longer lens lengths narrower FOV, shorter lens lengths wider FOV.


```python
focus_distancefocus_distancefocus_distance::: floatfloat
```

Distance from the camera to the focus plane (in m). Defaults to 400.0.


The distance at which perfect sharpness is achieved.


```python
f_stopf_stopf_stop::: floatfloat
```

Lens aperture. Defaults to 0.0, which turns off focusing.


Controls Distance Blurring. Lower Numbers decrease focus range, larger numbers increase it.


```python
horizontal_aperturehorizontal_aperturehorizontal_aperture::: floatfloat
```

Horizontal aperture (in cm). Defaults to 20.955 cm.


Emulates sensor/film width on a camera.


> **Note** The default value is the horizontal aperture of a 35 mm spherical projector.


```python
vertical_aperturevertical_aperturevertical_aperture::: floatfloat ||| NoneNone
```

Vertical aperture (in mm). Defaults to None.


Emulates sensor/film height on a camera. If None, then the vertical aperture is calculated based on the horizontal aperture and the aspect ratio of the image to maintain squared pixels. This is calculated as:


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
lock_cameralock_cameralock_camera::: boolbool
```

Locks the camera in the Omniverse viewport. Defaults to True.


If True, then the camera remains fixed at its configured transform. This is useful when wanting to view the camera output on the GUI and not accidentally moving the camera through the GUI interactions.


```python
fisheye_nominal_widthfisheye_nominal_widthfisheye_nominal_width::: floatfloat
```

Nominal width of fisheye lens model (in pixels). Defaults to 1936.0.


```python
fisheye_nominal_heightfisheye_nominal_heightfisheye_nominal_height::: floatfloat
```

Nominal height of fisheye lens model (in pixels). Defaults to 1216.0.


```python
fisheye_optical_centre_xfisheye_optical_centre_xfisheye_optical_centre_x::: floatfloat
```

Horizontal optical centre position of fisheye lens model (in pixels). Defaults to 970.94244.


```python
fisheye_optical_centre_yfisheye_optical_centre_yfisheye_optical_centre_y::: floatfloat
```

Vertical optical centre position of fisheye lens model (in pixels). Defaults to 600.37482.


```python
fisheye_max_fovfisheye_max_fovfisheye_max_fov::: floatfloat
```

Maximum field of view of fisheye lens model (in degrees). Defaults to 200.0 degrees.


```python
fisheye_polynomial_afisheye_polynomial_afisheye_polynomial_a::: floatfloat
```

First component of fisheye polynomial. Defaults to 0.0.


```python
fisheye_polynomial_bfisheye_polynomial_bfisheye_polynomial_b::: floatfloat
```

Second component of fisheye polynomial. Defaults to 0.00245.


```python
fisheye_polynomial_cfisheye_polynomial_cfisheye_polynomial_c::: floatfloat
```

Third component of fisheye polynomial. Defaults to 0.0.


```python
fisheye_polynomial_dfisheye_polynomial_dfisheye_polynomial_d::: floatfloat
```

Fourth component of fisheye polynomial. Defaults to 0.0.


```python
fisheye_polynomial_efisheye_polynomial_efisheye_polynomial_e::: floatfloat
```

Fifth component of fisheye polynomial. Defaults to 0.0.


```python
fisheye_polynomial_ffisheye_polynomial_ffisheye_polynomial_f::: floatfloat
```

Sixth component of fisheye polynomial. Defaults to 0.0.


## From Files


Sub-module for spawners that spawn assets from files.


Currently, the following spawners are supported:


- [UsdFileCfg](#isaaclab.sim.spawners.from_files.UsdFileCfg): Spawn an asset from a USD file.

- [UrdfFileCfg](#isaaclab.sim.spawners.from_files.UrdfFileCfg): Spawn an asset from a URDF file.

- [GroundPlaneCfg](#isaaclab.sim.spawners.from_files.GroundPlaneCfg): Spawn a ground plane using the grid-world USD file.


Classes


| UrdfFileCfgUrdfFileCfg | URDF file to spawn asset from. |

|---|---|

| UsdFileCfgUsdFileCfg | USD file to spawn asset from. |

| GroundPlaneCfgGroundPlaneCfg | Create a ground plane prim. |


```python
isaaclab.sim.spawners.from_files.isaaclab.sim.spawners.from_files.isaaclab.sim.spawners.from_files.spawn_from_urdfspawn_from_urdfspawn_from_urdf((prim_pathprim_pathprim_path::: strstrstr, cfgcfgcfg::: from_files_cfg.UrdfFileCfgfrom_files_cfg.UrdfFileCfgfrom_files_cfg.UrdfFileCfg, translationtranslationtranslation::: tuple[float, float, float] | Nonetupletuple[[[floatfloat,,, floatfloat,,, floatfloat]]] ||| NoneNone === NoneNoneNone, orientationorientationorientation::: tuple[float, float, float, float] | Nonetupletuple[[[floatfloat,,, floatfloat,,, floatfloat,,, floatfloat]]] ||| NoneNone === NoneNoneNone, ******kwargskwargskwargs)) → Usd.Prim→→ Usd.PrimUsd.PrimUsd.Prim[source][source][source]
```

Spawn an asset from a URDF file and override the settings with the given config.


It uses the UrdfConverter class to create a USD file from URDF. This file is then imported at the specified prim path.


In case a prim already exists at the given prim path, then the function does not create a new prim or throw an error that the prim already exists. Instead, it just takes the existing prim and overrides the settings with the given config.


> **Note** This function is decorated with clone() that resolves prim path into list of paths if the input prim path is a regex pattern. This is done to support spawning multiple assets from a single and cloning the USD prim at the given path expression.


**Parameters:**
 — prim_path – The prim path or pattern to spawn the asset at. If the prim path is a regex pattern, then the asset is spawned at all the matching prim paths. cfg – The configuration instance. translation – The translation to apply to the prim w.r.t. its parent prim. Defaults to None, in which case the translation specified in the generated USD file is used. orientation – The orientation in (w, x, y, z) to apply to the prim w.r.t. its parent prim. Defaults to None, in which case the orientation specified in the generated USD file is used. **kwargs – Additional keyword arguments, like clone_in_fabric.


**Returns:**
 — The prim of the spawned asset.


**Raises:**
 — FileNotFoundErrorFileNotFoundError – If the URDF file does not exist at the given path.


```python
classclassclass isaaclab.sim.spawners.from_files.isaaclab.sim.spawners.from_files.isaaclab.sim.spawners.from_files.UrdfFileCfgUrdfFileCfgUrdfFileCfg[source][source][source]
```

URDF file to spawn asset from.


It uses the UrdfConverter class to create a USD file from URDF and spawns the imported USD file. Similar to the UsdFileCfgUsdFileCfg, the generated USD file can be modified by specifying the respective properties in the configuration class.


See spawn_from_urdf()spawn_from_urdf() for more information.


> **Note** The configuration parameters include various properties. If not None, these properties are modified on the spawned prim in a nested manner. If they are set to a value, then the properties are modified on the spawned prim in a nested manner. This is done by calling the respective function with the specified properties.


Attributes:


asset_pathasset_path The absolute path to the asset file to convert into USD. usd_dirusd_dir The output directory path to store the generated USD file. usd_file_nameusd_file_name The name of the generated usd file. force_usd_conversionforce_usd_conversion Force the conversion of the asset file to usd. make_instanceablemake_instanceable Make the generated USD file instanceable. fix_basefix_base Create a fix joint to the root/base link. root_link_nameroot_link_name The name of the root link. link_densitylink_density Default density in kg/m^3 for links whose "inertial" properties are missing in the URDF. merge_fixed_jointsmerge_fixed_joints Consolidate links that are connected by fixed joints. convert_mimic_joints_to_normal_jointsconvert_mimic_joints_to_normal_joints Convert mimic joints to normal joints. joint_drivejoint_drive The joint drive settings. collider_typecollider_type The collision shape simplification. self_collisionself_collision Activate self-collisions between links of the articulation. replace_cylinders_with_capsulesreplace_cylinders_with_capsules Replace cylinder shapes with capsule shapes. collision_from_visualscollision_from_visuals Whether to create collision geometry from visual geometry. visiblevisible Whether the spawned asset should be visible. semantic_tagssemantic_tags List of semantic tags to add to the spawned asset. copy_from_sourcecopy_from_source Whether to copy the asset from the source prim or inherit it. mass_propsmass_props Mass properties. deformable_propsdeformable_props Deformable body properties. rigid_propsrigid_props Rigid body properties. collision_propscollision_props Properties to apply to all collision meshes. activate_contact_sensorsactivate_contact_sensors Activate contact reporting on all rigid bodies. scalescale Scale of the asset. articulation_propsarticulation_props Properties to apply to the articulation root. fixed_tendons_propsfixed_tendons_props Properties to apply to the fixed tendons (if any). spatial_tendons_propsspatial_tendons_props Properties to apply to the spatial tendons (if any). joint_drive_propsjoint_drive_props Properties to apply to a joint. visual_material_pathvisual_material_path Path to the visual material to use for the prim. visual_materialvisual_material Visual material properties to override the visual material properties in the URDF file.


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

Create a fix joint to the root/base link.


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

The joint drive settings. Defaults to JointDriveCfg.


The parameter can be set to None for URDFs without joints.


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


```python
collision_from_visualscollision_from_visualscollision_from_visuals::: boolbool
```

Whether to create collision geometry from visual geometry. Defaults to False.


```python
visiblevisiblevisible::: boolbool
```

Whether the spawned asset should be visible. Defaults to True.


```python
semantic_tagssemantic_tagssemantic_tags::: listlist[[[tupletuple[[[strstr,,, strstr]]]]]] ||| NoneNone
```

List of semantic tags to add to the spawned asset. Defaults to None, which means no semantic tags will be added.


The semantic tags follow the Replicator Semantic tagging system. Each tag is a tuple of the form (type, data), where type is the type of the tag and data is the semantic label associated with the tag. For example, to annotate a spawned asset in the class avocado, the semantic tag would be [("class", "avocado")].


You can specify multiple semantic tags by passing in a list of tags. For example, to annotate a spawned asset in the class avocado and the color green, the semantic tags would be [("class", "avocado"), ("color", "green")].


> **See also** For more information on the semantics filter, see the documentation for the semantics schema editorsemantics schema editor.


```python
copy_from_sourcecopy_from_sourcecopy_from_source::: boolbool
```

Whether to copy the asset from the source prim or inherit it. Defaults to True.


This parameter is only used when cloning prims. If False, then the asset will be inherited from the source prim, i.e. all USD changes to the source prim will be reflected in the cloned prims.


```python
mass_propsmass_propsmass_props::: schemas.MassPropertiesCfgschemas.MassPropertiesCfg ||| NoneNone
```

Mass properties.


```python
deformable_propsdeformable_propsdeformable_props::: schemas.DeformableBodyPropertiesCfgschemas.DeformableBodyPropertiesCfg ||| NoneNone
```

Deformable body properties.


```python
rigid_propsrigid_propsrigid_props::: schemas.RigidBodyPropertiesCfgschemas.RigidBodyPropertiesCfg ||| NoneNone
```

Rigid body properties.


For making a rigid object static, set the schemas.RigidBodyPropertiesCfg.kinematic_enabled as True. This will make the object static and will not be affected by gravity or other forces.


```python
collision_propscollision_propscollision_props::: schemas.CollisionPropertiesCfgschemas.CollisionPropertiesCfg ||| NoneNone
```

Properties to apply to all collision meshes.


```python
activate_contact_sensorsactivate_contact_sensorsactivate_contact_sensors::: boolbool
```

Activate contact reporting on all rigid bodies. Defaults to False.


This adds the PhysxContactReporter API to all the rigid bodies in the given prim path and its children.


```python
scalescalescale::: tupletuple[[[floatfloat,,, floatfloat,,, floatfloat]]] ||| NoneNone
```

Scale of the asset. Defaults to None, in which case the scale is not modified.


```python
articulation_propsarticulation_propsarticulation_props::: schemas.ArticulationRootPropertiesCfgschemas.ArticulationRootPropertiesCfg ||| NoneNone
```

Properties to apply to the articulation root.


```python
fixed_tendons_propsfixed_tendons_propsfixed_tendons_props::: schemas.FixedTendonPropertiesCfgschemas.FixedTendonPropertiesCfg ||| NoneNone
```

Properties to apply to the fixed tendons (if any).


```python
spatial_tendons_propsspatial_tendons_propsspatial_tendons_props::: schemas.SpatialTendonPropertiesCfgschemas.SpatialTendonPropertiesCfg ||| NoneNone
```

Properties to apply to the spatial tendons (if any).


```python
joint_drive_propsjoint_drive_propsjoint_drive_props::: schemas.JointDrivePropertiesCfgschemas.JointDrivePropertiesCfg ||| NoneNone
```

Properties to apply to a joint.


> **Note** The joint drive properties set the USD attributes of all the joint drives in the asset. We recommend using this attribute sparingly and only when necessary. Instead, please use the actuatorsactuators parameter to set the joint drive properties for specific joints in an articulation.


```python
visual_material_pathvisual_material_pathvisual_material_path::: strstr
```

Path to the visual material to use for the prim. Defaults to “material”.


If the path is relative, then it will be relative to the prim’s path. This parameter is ignored if visual_material is not None.


```python
visual_materialvisual_materialvisual_material::: materials.VisualMaterialCfgmaterials.VisualMaterialCfg ||| NoneNone
```

Visual material properties to override the visual material properties in the URDF file.


> **Note** If None, then no visual material will be added.


```python
isaaclab.sim.spawners.from_files.isaaclab.sim.spawners.from_files.isaaclab.sim.spawners.from_files.spawn_from_usdspawn_from_usdspawn_from_usd((prim_pathprim_pathprim_path::: strstrstr, cfgcfgcfg::: from_files_cfg.UsdFileCfgfrom_files_cfg.UsdFileCfgfrom_files_cfg.UsdFileCfg, translationtranslationtranslation::: tuple[float, float, float] | Nonetupletuple[[[floatfloat,,, floatfloat,,, floatfloat]]] ||| NoneNone === NoneNoneNone, orientationorientationorientation::: tuple[float, float, float, float] | Nonetupletuple[[[floatfloat,,, floatfloat,,, floatfloat,,, floatfloat]]] ||| NoneNone === NoneNoneNone, ******kwargskwargskwargs)) → Usd.Prim→→ Usd.PrimUsd.PrimUsd.Prim[source][source][source]
```

Spawn an asset from a USD file and override the settings with the given config.


In the case of a USD file, the asset is spawned at the default prim specified in the USD file. If a default prim is not specified, then the asset is spawned at the root prim.


In case a prim already exists at the given prim path, then the function does not create a new prim or throw an error that the prim already exists. Instead, it just takes the existing prim and overrides the settings with the given config.


> **Note** This function is decorated with clone() that resolves prim path into list of paths if the input prim path is a regex pattern. This is done to support spawning multiple assets from a single and cloning the USD prim at the given path expression.


**Parameters:**
 — prim_path – The prim path or pattern to spawn the asset at. If the prim path is a regex pattern, then the asset is spawned at all the matching prim paths. cfg – The configuration instance. translation – The translation to apply to the prim w.r.t. its parent prim. Defaults to None, in which case the translation specified in the USD file is used. orientation – The orientation in (w, x, y, z) to apply to the prim w.r.t. its parent prim. Defaults to None, in which case the orientation specified in the USD file is used. **kwargs – Additional keyword arguments, like clone_in_fabric.


**Returns:**
 — The prim of the spawned asset.


**Raises:**
 — FileNotFoundErrorFileNotFoundError – If the USD file does not exist at the given path.


```python
classclassclass isaaclab.sim.spawners.from_files.isaaclab.sim.spawners.from_files.isaaclab.sim.spawners.from_files.UsdFileCfgUsdFileCfgUsdFileCfg[source][source][source]
```

USD file to spawn asset from.


USD files are imported directly into the scene. However, given their complexity, there are various different operations that can be performed on them. For example, selecting variants, applying materials, or modifying existing properties.


To prevent the explosion of configuration parameters, the available operations are limited to the most common ones. These include:


- **Selecting variants**: This is done by specifying the [variants](#isaaclab.sim.spawners.from_files.UsdFileCfg.variants) parameter.

- **Creating and applying materials**: This is done by specifying the [visual_material](#isaaclab.sim.spawners.from_files.UsdFileCfg.visual_material) parameter.

- **Modifying existing properties**: This is done by specifying the respective properties in the configuration class. For instance, to modify the scale of the imported prim, set the [scale](#isaaclab.sim.spawners.from_files.UsdFileCfg.scale) parameter.


See spawn_from_usd()spawn_from_usd() for more information.


> **Note** The configuration parameters include various properties. If not None, these properties are modified on the spawned prim in a nested manner. If they are set to a value, then the properties are modified on the spawned prim in a nested manner. This is done by calling the respective function with the specified properties.


Attributes:


usd_pathusd_path Path to the USD file to spawn asset from. variantsvariants Variants to select from in the input USD file. visiblevisible Whether the spawned asset should be visible. semantic_tagssemantic_tags List of semantic tags to add to the spawned asset. copy_from_sourcecopy_from_source Whether to copy the asset from the source prim or inherit it. mass_propsmass_props Mass properties. deformable_propsdeformable_props Deformable body properties. rigid_propsrigid_props Rigid body properties. collision_propscollision_props Properties to apply to all collision meshes. activate_contact_sensorsactivate_contact_sensors Activate contact reporting on all rigid bodies. scalescale Scale of the asset. articulation_propsarticulation_props Properties to apply to the articulation root. fixed_tendons_propsfixed_tendons_props Properties to apply to the fixed tendons (if any). spatial_tendons_propsspatial_tendons_props Properties to apply to the spatial tendons (if any). joint_drive_propsjoint_drive_props Properties to apply to a joint. visual_material_pathvisual_material_path Path to the visual material to use for the prim. visual_materialvisual_material Visual material properties to override the visual material properties in the URDF file.


```python
usd_pathusd_pathusd_path::: strstr
```

Path to the USD file to spawn asset from.


```python
variantsvariantsvariants::: objectobject ||| dictdict[[[strstr,,, strstr]]] ||| NoneNone
```

Variants to select from in the input USD file. Defaults to None, in which case no variants are applied.


This can either be a configclass object, in which case each attribute is used as a variant set name and its specified value, or a dictionary mapping between the two. Please check the select_usd_variants() function for more information.


```python
visiblevisiblevisible::: boolbool
```

Whether the spawned asset should be visible. Defaults to True.


```python
semantic_tagssemantic_tagssemantic_tags::: listlist[[[tupletuple[[[strstr,,, strstr]]]]]] ||| NoneNone
```

List of semantic tags to add to the spawned asset. Defaults to None, which means no semantic tags will be added.


The semantic tags follow the Replicator Semantic tagging system. Each tag is a tuple of the form (type, data), where type is the type of the tag and data is the semantic label associated with the tag. For example, to annotate a spawned asset in the class avocado, the semantic tag would be [("class", "avocado")].


You can specify multiple semantic tags by passing in a list of tags. For example, to annotate a spawned asset in the class avocado and the color green, the semantic tags would be [("class", "avocado"), ("color", "green")].


> **See also** For more information on the semantics filter, see the documentation for the semantics schema editorsemantics schema editor.


```python
copy_from_sourcecopy_from_sourcecopy_from_source::: boolbool
```

Whether to copy the asset from the source prim or inherit it. Defaults to True.


This parameter is only used when cloning prims. If False, then the asset will be inherited from the source prim, i.e. all USD changes to the source prim will be reflected in the cloned prims.


```python
mass_propsmass_propsmass_props::: schemas.MassPropertiesCfgschemas.MassPropertiesCfg ||| NoneNone
```

Mass properties.


```python
deformable_propsdeformable_propsdeformable_props::: schemas.DeformableBodyPropertiesCfgschemas.DeformableBodyPropertiesCfg ||| NoneNone
```

Deformable body properties.


```python
rigid_propsrigid_propsrigid_props::: schemas.RigidBodyPropertiesCfgschemas.RigidBodyPropertiesCfg ||| NoneNone
```

Rigid body properties.


For making a rigid object static, set the schemas.RigidBodyPropertiesCfg.kinematic_enabled as True. This will make the object static and will not be affected by gravity or other forces.


```python
collision_propscollision_propscollision_props::: schemas.CollisionPropertiesCfgschemas.CollisionPropertiesCfg ||| NoneNone
```

Properties to apply to all collision meshes.


```python
activate_contact_sensorsactivate_contact_sensorsactivate_contact_sensors::: boolbool
```

Activate contact reporting on all rigid bodies. Defaults to False.


This adds the PhysxContactReporter API to all the rigid bodies in the given prim path and its children.


```python
scalescalescale::: tupletuple[[[floatfloat,,, floatfloat,,, floatfloat]]] ||| NoneNone
```

Scale of the asset. Defaults to None, in which case the scale is not modified.


```python
articulation_propsarticulation_propsarticulation_props::: schemas.ArticulationRootPropertiesCfgschemas.ArticulationRootPropertiesCfg ||| NoneNone
```

Properties to apply to the articulation root.


```python
fixed_tendons_propsfixed_tendons_propsfixed_tendons_props::: schemas.FixedTendonPropertiesCfgschemas.FixedTendonPropertiesCfg ||| NoneNone
```

Properties to apply to the fixed tendons (if any).


```python
spatial_tendons_propsspatial_tendons_propsspatial_tendons_props::: schemas.SpatialTendonPropertiesCfgschemas.SpatialTendonPropertiesCfg ||| NoneNone
```

Properties to apply to the spatial tendons (if any).


```python
joint_drive_propsjoint_drive_propsjoint_drive_props::: schemas.JointDrivePropertiesCfgschemas.JointDrivePropertiesCfg ||| NoneNone
```

Properties to apply to a joint.


> **Note** The joint drive properties set the USD attributes of all the joint drives in the asset. We recommend using this attribute sparingly and only when necessary. Instead, please use the actuatorsactuators parameter to set the joint drive properties for specific joints in an articulation.


```python
visual_material_pathvisual_material_pathvisual_material_path::: strstr
```

Path to the visual material to use for the prim. Defaults to “material”.


If the path is relative, then it will be relative to the prim’s path. This parameter is ignored if visual_material is not None.


```python
visual_materialvisual_materialvisual_material::: materials.VisualMaterialCfgmaterials.VisualMaterialCfg ||| NoneNone
```

Visual material properties to override the visual material properties in the URDF file.


> **Note** If None, then no visual material will be added.


```python
isaaclab.sim.spawners.from_files.isaaclab.sim.spawners.from_files.isaaclab.sim.spawners.from_files.spawn_ground_planespawn_ground_planespawn_ground_plane((prim_pathprim_pathprim_path::: strstrstr, cfgcfgcfg::: from_files_cfg.GroundPlaneCfgfrom_files_cfg.GroundPlaneCfgfrom_files_cfg.GroundPlaneCfg, translationtranslationtranslation::: tuple[float, float, float] | Nonetupletuple[[[floatfloat,,, floatfloat,,, floatfloat]]] ||| NoneNone === NoneNoneNone, orientationorientationorientation::: tuple[float, float, float, float] | Nonetupletuple[[[floatfloat,,, floatfloat,,, floatfloat,,, floatfloat]]] ||| NoneNone === NoneNoneNone, ******kwargskwargskwargs)) → Usd.Prim→→ Usd.PrimUsd.PrimUsd.Prim[source][source][source]
```

Spawns a ground plane into the scene.


This function loads the USD file containing the grid plane asset from Isaac Sim. It may not work with other assets for ground planes. In those cases, please use the spawn_from_usd function.


> **Note** This function takes keyword arguments to be compatible with other spawners. However, it does not use any of the kwargs.


**Parameters:**
 — prim_path – The path to spawn the asset at. cfg – The configuration instance. translation – The translation to apply to the prim w.r.t. its parent prim. Defaults to None, in which case the translation specified in the USD file is used. orientation – The orientation in (w, x, y, z) to apply to the prim w.r.t. its parent prim. Defaults to None, in which case the orientation specified in the USD file is used. **kwargs – Additional keyword arguments, like clone_in_fabric.


**Returns:**
 — The prim of the spawned asset.


**Raises:**
 — ValueErrorValueError – If the prim path already exists.


```python
classclassclass isaaclab.sim.spawners.from_files.isaaclab.sim.spawners.from_files.isaaclab.sim.spawners.from_files.GroundPlaneCfgGroundPlaneCfgGroundPlaneCfg[source][source][source]
```

Create a ground plane prim.


This uses the USD for the standard grid-world ground plane from Isaac Sim by default.


Attributes:


visiblevisible Whether the spawned asset should be visible. semantic_tagssemantic_tags List of semantic tags to add to the spawned asset. copy_from_sourcecopy_from_source Whether to copy the asset from the source prim or inherit it. usd_pathusd_path Path to the USD file to spawn asset from. colorcolor The color of the ground plane. sizesize The size of the ground plane. physics_materialphysics_material Physics material properties.


```python
visiblevisiblevisible::: boolbool
```

Whether the spawned asset should be visible. Defaults to True.


```python
semantic_tagssemantic_tagssemantic_tags::: listlist[[[tupletuple[[[strstr,,, strstr]]]]]] ||| NoneNone
```

List of semantic tags to add to the spawned asset. Defaults to None, which means no semantic tags will be added.


The semantic tags follow the Replicator Semantic tagging system. Each tag is a tuple of the form (type, data), where type is the type of the tag and data is the semantic label associated with the tag. For example, to annotate a spawned asset in the class avocado, the semantic tag would be [("class", "avocado")].


You can specify multiple semantic tags by passing in a list of tags. For example, to annotate a spawned asset in the class avocado and the color green, the semantic tags would be [("class", "avocado"), ("color", "green")].


> **See also** For more information on the semantics filter, see the documentation for the semantics schema editorsemantics schema editor.


```python
copy_from_sourcecopy_from_sourcecopy_from_source::: boolbool
```

Whether to copy the asset from the source prim or inherit it. Defaults to True.


This parameter is only used when cloning prims. If False, then the asset will be inherited from the source prim, i.e. all USD changes to the source prim will be reflected in the cloned prims.


```python
usd_pathusd_pathusd_path::: strstr
```

Path to the USD file to spawn asset from. Defaults to the grid-world ground plane.


```python
colorcolorcolor::: tupletuple[[[floatfloat,,, floatfloat,,, floatfloat]]] ||| NoneNone
```

The color of the ground plane. Defaults to (0.0, 0.0, 0.0).


If None, then the color remains unchanged.


```python
sizesizesize::: tupletuple[[[floatfloat,,, floatfloat]]]
```

The size of the ground plane. Defaults to 100 m x 100 m.


```python
physics_materialphysics_materialphysics_material::: RigidBodyMaterialCfgRigidBodyMaterialCfg
```

Physics material properties. Defaults to the default rigid body material.


## Materials


Sub-module for spawners that spawn USD-based and PhysX-based materials.


[Materials](https://docs.omniverse.nvidia.com/materials-and-rendering/latest/materials.html)
 are used to define the appearance and physical properties of objects in the simulation.
In Omniverse, they are defined using NVIDIA’s
[Material Definition Language (MDL)](https://raytracing-docs.nvidia.com/mdl/introduction/index.html#mdl_introduction#)
. MDL is based on
the physically-based rendering (PBR) model, which is a set of equations that describe how light
interacts with a surface. The PBR model is used to create realistic-looking materials.


While MDL is primarily used for defining the appearance of objects, it can be extended to define
the physical properties of objects. For example, the friction and restitution coefficients of a
rubber material. A
[physics material](https://isaac-sim.github.io/IsaacLab/main/source/api/lab/isaaclab.sim.html#isaaclab.sim.SimulationCfg.physics_material)
 can be assigned to a physics object to
define its physical properties.  There are different kinds of physics materials, such as rigid body
material, deformable material, and fluid material.


In order to apply a material to an object, we “bind” the geometry of the object to the material.
For this, we use the
[USD Material Binding API](https://openusd.org/dev/api/class_usd_shade_material_binding_a_p_i.html)
. The material binding API takes in the path to
the geometry and the path to the material, and binds them together.


For physics material, the material is bound to the physics object with the ‘physics’ purpose.
When parsing physics material properties on an object, the following priority is used:


1. Material binding with a ‘physics’ purpose (physics material)

2. Material binding with no purpose (visual material)

3. Material binding with a ‘physics’ purpose on the [Physics Scene](https://openusd.org/dev/api/usd_physics_page_front.html) prim.

4. Default values of material properties inside PhysX.


**Usage:**

: import isaaclab.sim as sim_utils # create a visual material visual_material_cfg = sim_utils.GlassMdlCfg(glass_ior=1.0, thin_walled=True) visual_material_cfg.func("/World/Looks/glassMaterial", visual_material_cfg) # create a mesh prim cube_cfg = sim_utils.CubeCfg(size=[1.0, 1.0, 1.0]) cube_cfg.func("/World/Primitives/Cube", cube_cfg) # bind the cube to the visual material sim_utils.bind_visual_material("/World/Primitives/Cube", "/World/Looks/glassMaterial")


Classes


| VisualMaterialCfgVisualMaterialCfg | Configuration parameters for creating a visual material. |

|---|---|

| PreviewSurfaceCfgPreviewSurfaceCfg | Configuration parameters for creating a preview surface. |

| MdlFileCfgMdlFileCfg | Configuration parameters for loading an MDL material from a file. |

| GlassMdlCfgGlassMdlCfg | Configuration parameters for loading a glass MDL material. |

| PhysicsMaterialCfgPhysicsMaterialCfg | Configuration parameters for creating a physics material. |

| RigidBodyMaterialCfgRigidBodyMaterialCfg | Physics material parameters for rigid bodies. |

| DeformableBodyMaterialCfgDeformableBodyMaterialCfg | Physics material parameters for deformable bodies. |


### Visual Materials


```python
classclassclass isaaclab.sim.spawners.materials.isaaclab.sim.spawners.materials.isaaclab.sim.spawners.materials.VisualMaterialCfgVisualMaterialCfgVisualMaterialCfg[source][source][source]
```

Configuration parameters for creating a visual material.


```python
isaaclab.sim.spawners.materials.isaaclab.sim.spawners.materials.isaaclab.sim.spawners.materials.spawn_preview_surfacespawn_preview_surfacespawn_preview_surface((prim_pathprim_pathprim_path::: strstrstr, cfgcfgcfg::: visual_materials_cfg.PreviewSurfaceCfgvisual_materials_cfg.PreviewSurfaceCfgvisual_materials_cfg.PreviewSurfaceCfg)) → Usd.Prim→→ Usd.PrimUsd.PrimUsd.Prim[source][source][source]
```

Create a preview surface prim and override the settings with the given config.


A preview surface is a physically-based surface that handles simple shaders while supporting both specular and metallic workflows. All color inputs are in linear color space (RGB). For more information, see the documentationdocumentation.


The function calls the USD command CreateShaderPrimFromSdrCommandCreateShaderPrimFromSdrCommand to create the prim.


> **Note** This function is decorated with clone() that resolves prim path into list of paths if the input prim path is a regex pattern. This is done to support spawning multiple assets from a single and cloning the USD prim at the given path expression.


**Parameters:**
 — prim_path – The prim path or pattern to spawn the asset at. If the prim path is a regex pattern, then the asset is spawned at all the matching prim paths. cfg – The configuration instance.


**Returns:**
 — The created prim.


**Raises:**
 — ValueErrorValueError – If a prim already exists at the given path.


```python
classclassclass isaaclab.sim.spawners.materials.isaaclab.sim.spawners.materials.isaaclab.sim.spawners.materials.PreviewSurfaceCfgPreviewSurfaceCfgPreviewSurfaceCfg[source][source][source]
```

Configuration parameters for creating a preview surface.


See spawn_preview_surface()spawn_preview_surface() for more information.


Attributes:


diffuse_colordiffuse_color The RGB diffusion color. emissive_coloremissive_color The RGB emission component of the surface. roughnessroughness The roughness for specular lobe. metallicmetallic The metallic component. opacityopacity The opacity of the surface.


```python
diffuse_colordiffuse_colordiffuse_color::: tupletuple[[[floatfloat,,, floatfloat,,, floatfloat]]]
```

The RGB diffusion color. This is the base color of the surface. Defaults to a dark gray.


```python
emissive_coloremissive_coloremissive_color::: tupletuple[[[floatfloat,,, floatfloat,,, floatfloat]]]
```

The RGB emission component of the surface. Defaults to black.


```python
roughnessroughnessroughness::: floatfloat
```

The roughness for specular lobe. Ranges from 0 (smooth) to 1 (rough). Defaults to 0.5.


```python
metallicmetallicmetallic::: floatfloat
```

The metallic component. Ranges from 0 (dielectric) to 1 (metal). Defaults to 0.


```python
opacityopacityopacity::: floatfloat
```

The opacity of the surface. Ranges from 0 (transparent) to 1 (opaque). Defaults to 1.


> **Note** Opacity only affects the surface’s appearance during interactive rendering.


```python
isaaclab.sim.spawners.materials.isaaclab.sim.spawners.materials.isaaclab.sim.spawners.materials.spawn_from_mdl_filespawn_from_mdl_filespawn_from_mdl_file((prim_pathprim_pathprim_path::: strstrstr, cfgcfgcfg::: visual_materials_cfg.MdlFileCfg | visual_materials_cfg.GlassMdlCfgvisual_materials_cfg.MdlFileCfgvisual_materials_cfg.MdlFileCfg ||| visual_materials_cfg.GlassMdlCfgvisual_materials_cfg.GlassMdlCfg)) → Usd.Prim→→ Usd.PrimUsd.PrimUsd.Prim[source][source][source]
```

Load a material from its MDL file and override the settings with the given config.


NVIDIA’s Material Definition Language (MDL)Material Definition Language (MDL) is a language for defining physically-based materials. The MDL file format is a binary format that can be loaded by Omniverse and other applications such as Adobe Substance Designer. To learn more about MDL, see the documentationdocumentation.


The function calls the USD command CreateMdlMaterialPrimCreateMdlMaterialPrim to create the prim.


> **Note** This function is decorated with clone() that resolves prim path into list of paths if the input prim path is a regex pattern. This is done to support spawning multiple assets from a single and cloning the USD prim at the given path expression.


**Parameters:**
 — prim_path – The prim path or pattern to spawn the asset at. If the prim path is a regex pattern, then the asset is spawned at all the matching prim paths. cfg – The configuration instance.


**Returns:**
 — The created prim.


**Raises:**
 — ValueErrorValueError – If a prim already exists at the given path.


```python
classclassclass isaaclab.sim.spawners.materials.isaaclab.sim.spawners.materials.isaaclab.sim.spawners.materials.MdlFileCfgMdlFileCfgMdlFileCfg[source][source][source]
```

Configuration parameters for loading an MDL material from a file.


See spawn_from_mdl_file()spawn_from_mdl_file() for more information.


Attributes:


mdl_pathmdl_path The path to the MDL material. project_uvwproject_uvw Whether to project the UVW coordinates of the material. albedo_brightnessalbedo_brightness Multiplier for the diffuse color of the material. texture_scaletexture_scale The scale of the texture.


```python
mdl_pathmdl_pathmdl_path::: strstr
```

The path to the MDL material.


NVIDIA Omniverse provides various MDL materials in the NVIDIA Nucleus. To use these materials, you can set the path of the material in the nucleus directory using the {NVIDIA_NUCLEUS_DIR} variable. This is internally resolved to the path of the NVIDIA Nucleus directory on the host machine through the attribute isaaclab.utils.assets.NVIDIA_NUCLEUS_DIRisaaclab.utils.assets.NVIDIA_NUCLEUS_DIR.


For example, to use the “Aluminum_Anodized” material, you can set the path to: {NVIDIA_NUCLEUS_DIR}/Materials/Base/Metals/Aluminum_Anodized.mdl.


```python
project_uvwproject_uvwproject_uvw::: boolbool ||| NoneNone
```

Whether to project the UVW coordinates of the material. Defaults to None.


If None, then the default setting in the MDL material will be used.


```python
albedo_brightnessalbedo_brightnessalbedo_brightness::: floatfloat ||| NoneNone
```

Multiplier for the diffuse color of the material. Defaults to None.


If None, then the default setting in the MDL material will be used.


```python
texture_scaletexture_scaletexture_scale::: tupletuple[[[floatfloat,,, floatfloat]]] ||| NoneNone
```

The scale of the texture. Defaults to None.


If None, then the default setting in the MDL material will be used.


```python
classclassclass isaaclab.sim.spawners.materials.isaaclab.sim.spawners.materials.isaaclab.sim.spawners.materials.GlassMdlCfgGlassMdlCfgGlassMdlCfg[source][source][source]
```

Configuration parameters for loading a glass MDL material.


This is a convenience class for loading a glass MDL material. For more information on glass materials, see the documentationdocumentation.


> **Note** The default values are taken from the glass material in the NVIDIA Nucleus.


Attributes:


mdl_pathmdl_path The path to the MDL material. glass_colorglass_color The RGB color or tint of the glass. frosting_roughnessfrosting_roughness The amount of reflectivity of the surface. thin_walledthin_walled Whether to perform thin-walled refraction. glass_iorglass_ior The incidence of refraction to control how much light is bent when passing through the glass.


```python
mdl_pathmdl_pathmdl_path::: strstr
```

The path to the MDL material. Defaults to the glass material in the NVIDIA Nucleus.


```python
glass_colorglass_colorglass_color::: tupletuple[[[floatfloat,,, floatfloat,,, floatfloat]]]
```

The RGB color or tint of the glass. Defaults to white.


```python
frosting_roughnessfrosting_roughnessfrosting_roughness::: floatfloat
```

The amount of reflectivity of the surface. Ranges from 0 (perfectly clear) to 1 (frosted). Defaults to 0.


```python
thin_walledthin_walledthin_walled::: boolbool
```

Whether to perform thin-walled refraction. Defaults to False.


```python
glass_iorglass_iorglass_ior::: floatfloat
```

The incidence of refraction to control how much light is bent when passing through the glass. Defaults to 1.491, which is the IOR of glass.


### Physical Materials


```python
classclassclass isaaclab.sim.spawners.materials.isaaclab.sim.spawners.materials.isaaclab.sim.spawners.materials.PhysicsMaterialCfgPhysicsMaterialCfgPhysicsMaterialCfg[source][source][source]
```

Configuration parameters for creating a physics material.


Physics material are PhysX schemas that can be applied to a USD material prim to define the physical properties related to the material. For example, the friction coefficient, restitution coefficient, etc. For more information on physics material, please refer to the PhysX documentationPhysX documentation.


```python
isaaclab.sim.spawners.materials.isaaclab.sim.spawners.materials.isaaclab.sim.spawners.materials.spawn_rigid_body_materialspawn_rigid_body_materialspawn_rigid_body_material((prim_pathprim_pathprim_path::: strstrstr, cfgcfgcfg::: physics_materials_cfg.RigidBodyMaterialCfgphysics_materials_cfg.RigidBodyMaterialCfgphysics_materials_cfg.RigidBodyMaterialCfg)) → Usd.Prim→→ Usd.PrimUsd.PrimUsd.Prim[source][source][source]
```

Create material with rigid-body physics properties.


Rigid body materials are used to define the physical properties to meshes of a rigid body. These include the friction, restitution, and their respective combination modes. For more information on rigid body material, please refer to the documentation on PxMaterialdocumentation on PxMaterial.


> **Note** This function is decorated with clone() that resolves prim path into list of paths if the input prim path is a regex pattern. This is done to support spawning multiple assets from a single and cloning the USD prim at the given path expression.


**Parameters:**
 — prim_path – The prim path or pattern to spawn the asset at. If the prim path is a regex pattern, then the asset is spawned at all the matching prim paths. cfg – The configuration for the physics material.


**Returns:**
 — The spawned rigid body material prim.


**Raises:**
 — ValueErrorValueError – When a prim already exists at the specified prim path and is not a material.


```python
classclassclass isaaclab.sim.spawners.materials.isaaclab.sim.spawners.materials.isaaclab.sim.spawners.materials.RigidBodyMaterialCfgRigidBodyMaterialCfgRigidBodyMaterialCfg[source][source][source]
```

Physics material parameters for rigid bodies.


See spawn_rigid_body_material()spawn_rigid_body_material() for more information.


Attributes:


static_frictionstatic_friction The static friction coefficient. dynamic_frictiondynamic_friction The dynamic friction coefficient. restitutionrestitution The restitution coefficient. friction_combine_modefriction_combine_mode Determines the way friction will be combined during collisions. restitution_combine_moderestitution_combine_mode Determines the way restitution coefficient will be combined during collisions. compliant_contact_stiffnesscompliant_contact_stiffness Spring stiffness for a compliant contact model using implicit springs. compliant_contact_dampingcompliant_contact_damping Damping coefficient for a compliant contact model using implicit springs.


```python
static_frictionstatic_frictionstatic_friction::: floatfloat
```

The static friction coefficient. Defaults to 0.5.


```python
dynamic_frictiondynamic_frictiondynamic_friction::: floatfloat
```

The dynamic friction coefficient. Defaults to 0.5.


```python
restitutionrestitutionrestitution::: floatfloat
```

The restitution coefficient. Defaults to 0.0.


```python
friction_combine_modefriction_combine_modefriction_combine_mode::: LiteralLiteral[[['average''average''average',,, 'min''min''min',,, 'multiply''multiply''multiply',,, 'max''max''max']]]
```

Determines the way friction will be combined during collisions. Defaults to “average”.


> **Attention** When two physics materials with different combine modes collide, the combine mode with the higher priority will be used. The priority order is provided herehere.


```python
restitution_combine_moderestitution_combine_moderestitution_combine_mode::: LiteralLiteral[[['average''average''average',,, 'min''min''min',,, 'multiply''multiply''multiply',,, 'max''max''max']]]
```

Determines the way restitution coefficient will be combined during collisions. Defaults to “average”.


> **Attention** When two physics materials with different combine modes collide, the combine mode with the higher priority will be used. The priority order is provided herehere.


```python
compliant_contact_stiffnesscompliant_contact_stiffnesscompliant_contact_stiffness::: floatfloat
```

Spring stiffness for a compliant contact model using implicit springs. Defaults to 0.0.


A higher stiffness results in behavior closer to a rigid contact. The compliant contact model is only enabled if the stiffness is larger than 0.


```python
compliant_contact_dampingcompliant_contact_dampingcompliant_contact_damping::: floatfloat
```

Damping coefficient for a compliant contact model using implicit springs. Defaults to 0.0.


Irrelevant if compliant contacts are disabled when compliant_contact_stiffnesscompliant_contact_stiffness is set to zero and rigid contacts are active.


```python
isaaclab.sim.spawners.materials.isaaclab.sim.spawners.materials.isaaclab.sim.spawners.materials.spawn_deformable_body_materialspawn_deformable_body_materialspawn_deformable_body_material((prim_pathprim_pathprim_path::: strstrstr, cfgcfgcfg::: physics_materials_cfg.DeformableBodyMaterialCfgphysics_materials_cfg.DeformableBodyMaterialCfgphysics_materials_cfg.DeformableBodyMaterialCfg)) → Usd.Prim→→ Usd.PrimUsd.PrimUsd.Prim[source][source][source]
```

Create material with deformable-body physics properties.


Deformable body materials are used to define the physical properties to meshes of a deformable body. These include the friction and deformable body properties. For more information on deformable body material, please refer to the documentation on PxFEMSoftBodyMaterialPxFEMSoftBodyMaterial.


> **Note** This function is decorated with clone() that resolves prim path into list of paths if the input prim path is a regex pattern. This is done to support spawning multiple assets from a single and cloning the USD prim at the given path expression.


**Parameters:**
 — prim_path – The prim path or pattern to spawn the asset at. If the prim path is a regex pattern, then the asset is spawned at all the matching prim paths. cfg – The configuration for the physics material.


**Returns:**
 — The spawned deformable body material prim.


**Raises:**
 — ValueErrorValueError – When a prim already exists at the specified prim path and is not a material.


```python
classclassclass isaaclab.sim.spawners.materials.isaaclab.sim.spawners.materials.isaaclab.sim.spawners.materials.DeformableBodyMaterialCfgDeformableBodyMaterialCfgDeformableBodyMaterialCfg[source][source][source]
```

Physics material parameters for deformable bodies.


See spawn_deformable_body_material()spawn_deformable_body_material() for more information.


Attributes:


densitydensity The material density. dynamic_frictiondynamic_friction The dynamic friction. youngs_modulusyoungs_modulus The Young's modulus, which defines the body's stiffness. poissons_ratiopoissons_ratio The Poisson's ratio which defines the body's volume preservation. elasticity_dampingelasticity_damping The elasticity damping for the deformable material. damping_scaledamping_scale The damping scale for the deformable material.


```python
densitydensitydensity::: floatfloat ||| NoneNone
```

The material density. Defaults to None, in which case the simulation decides the default density.


```python
dynamic_frictiondynamic_frictiondynamic_friction::: floatfloat
```

The dynamic friction. Defaults to 0.25.


```python
youngs_modulusyoungs_modulusyoungs_modulus::: floatfloat
```

The Young’s modulus, which defines the body’s stiffness. Defaults to 50000000.0.


The Young’s modulus is a measure of the material’s ability to deform under stress. It is measured in Pascals (Pa).


```python
poissons_ratiopoissons_ratiopoissons_ratio::: floatfloat
```

The Poisson’s ratio which defines the body’s volume preservation. Defaults to 0.45.


The Poisson’s ratio is a measure of the material’s ability to expand in the lateral direction when compressed in the axial direction. It is a dimensionless number between 0 and 0.5. Using a value of 0.5 will make the material incompressible.


```python
elasticity_dampingelasticity_dampingelasticity_damping::: floatfloat
```

The elasticity damping for the deformable material. Defaults to 0.005.


```python
damping_scaledamping_scaledamping_scale::: floatfloat
```

The damping scale for the deformable material. Defaults to 1.0.


A scale of 1 corresponds to default damping. A value of 0 will only apply damping to certain motions leading to special effects that look similar to water filled soft bodies.


## Wrappers


Sub-module for wrapping spawner configurations.


Unlike the other spawner modules, this module provides a way to wrap multiple spawner configurations
into a single configuration. This is useful when the user wants to spawn multiple assets based on
different configurations.


Classes


| MultiAssetSpawnerCfgMultiAssetSpawnerCfg | Configuration parameters for loading multiple assets from their individual configurations. |

|---|---|

| MultiUsdFileCfgMultiUsdFileCfg | Configuration parameters for loading multiple USD files. |


```python
isaaclab.sim.spawners.wrappers.isaaclab.sim.spawners.wrappers.isaaclab.sim.spawners.wrappers.spawn_multi_assetspawn_multi_assetspawn_multi_asset((prim_pathprim_pathprim_path::: strstrstr, cfgcfgcfg::: wrappers_cfg.MultiAssetSpawnerCfgwrappers_cfg.MultiAssetSpawnerCfgwrappers_cfg.MultiAssetSpawnerCfg, translationtranslationtranslation::: tuple[float, float, float] | Nonetupletuple[[[floatfloat,,, floatfloat,,, floatfloat]]] ||| NoneNone === NoneNoneNone, orientationorientationorientation::: tuple[float, float, float, float] | Nonetupletuple[[[floatfloat,,, floatfloat,,, floatfloat,,, floatfloat]]] ||| NoneNone === NoneNoneNone, clone_in_fabricclone_in_fabricclone_in_fabric::: boolboolbool === FalseFalseFalse, replicate_physicsreplicate_physicsreplicate_physics::: boolboolbool === FalseFalseFalse)) → Usd.Prim→→ Usd.PrimUsd.PrimUsd.Prim[source][source][source]
```

Spawn multiple assets based on the provided configurations.


This function spawns multiple assets based on the provided configurations. The assets are spawned in the order they are provided in the list. If the random_choicerandom_choice parameter is set to True, a random asset configuration is selected for each spawn.


**Parameters:**
 — prim_path – The prim path to spawn the assets. cfg – The configuration for spawning the assets. translation – The translation of the spawned assets. Default is None. orientation – The orientation of the spawned assets in (w, x, y, z) order. Default is None. clone_in_fabric – Whether to clone in fabric. Default is False. replicate_physics – Whether to replicate physics. Default is False.


**Returns:**
 — The created prim at the first prim path.


```python
classclassclass isaaclab.sim.spawners.wrappers.isaaclab.sim.spawners.wrappers.isaaclab.sim.spawners.wrappers.MultiAssetSpawnerCfgMultiAssetSpawnerCfgMultiAssetSpawnerCfg[source][source][source]
```

Configuration parameters for loading multiple assets from their individual configurations.


Specifying values for any properties at the configuration level will override the settings of individual assets’ configuration. For instance if the attribute MultiAssetSpawnerCfg.mass_propsMultiAssetSpawnerCfg.mass_props is specified, its value will overwrite the values of the mass properties in each configuration inside assets_cfgassets_cfg (wherever applicable). This is done to simplify configuring similar properties globally. By default, all properties are set to None.


The following is an exception to the above:


- [visible](#isaaclab.sim.spawners.wrappers.MultiAssetSpawnerCfg.visible): This parameter is ignored. Its value for the individual assets is used.

- [semantic_tags](#isaaclab.sim.spawners.wrappers.MultiAssetSpawnerCfg.semantic_tags): If specified, it will be appended to each individual asset’s semantic tags.


Attributes:


assets_cfgassets_cfg List of asset configurations to spawn. random_choicerandom_choice Whether to randomly select an asset configuration. visiblevisible Whether the spawned asset should be visible. semantic_tagssemantic_tags List of semantic tags to add to the spawned asset. copy_from_sourcecopy_from_source Whether to copy the asset from the source prim or inherit it. mass_propsmass_props Mass properties. deformable_propsdeformable_props Deformable body properties. rigid_propsrigid_props Rigid body properties. collision_propscollision_props Properties to apply to all collision meshes. activate_contact_sensorsactivate_contact_sensors Activate contact reporting on all rigid bodies.


```python
assets_cfgassets_cfgassets_cfg::: listlist[[[SpawnerCfgSpawnerCfg]]]
```

List of asset configurations to spawn.


```python
random_choicerandom_choicerandom_choice::: boolbool
```

Whether to randomly select an asset configuration. Default is True.


If False, the asset configurations are spawned in the order they are provided in the list. If True, a random asset configuration is selected for each spawn.


```python
visiblevisiblevisible::: boolbool
```

Whether the spawned asset should be visible. Defaults to True.


```python
semantic_tagssemantic_tagssemantic_tags::: listlist[[[tupletuple[[[strstr,,, strstr]]]]]] ||| NoneNone
```

List of semantic tags to add to the spawned asset. Defaults to None, which means no semantic tags will be added.


The semantic tags follow the Replicator Semantic tagging system. Each tag is a tuple of the form (type, data), where type is the type of the tag and data is the semantic label associated with the tag. For example, to annotate a spawned asset in the class avocado, the semantic tag would be [("class", "avocado")].


You can specify multiple semantic tags by passing in a list of tags. For example, to annotate a spawned asset in the class avocado and the color green, the semantic tags would be [("class", "avocado"), ("color", "green")].


> **See also** For more information on the semantics filter, see the documentation for the semantics schema editorsemantics schema editor.


```python
copy_from_sourcecopy_from_sourcecopy_from_source::: boolbool
```

Whether to copy the asset from the source prim or inherit it. Defaults to True.


This parameter is only used when cloning prims. If False, then the asset will be inherited from the source prim, i.e. all USD changes to the source prim will be reflected in the cloned prims.


```python
mass_propsmass_propsmass_props::: schemas.MassPropertiesCfgschemas.MassPropertiesCfg ||| NoneNone
```

Mass properties.


```python
deformable_propsdeformable_propsdeformable_props::: schemas.DeformableBodyPropertiesCfgschemas.DeformableBodyPropertiesCfg ||| NoneNone
```

Deformable body properties.


```python
rigid_propsrigid_propsrigid_props::: schemas.RigidBodyPropertiesCfgschemas.RigidBodyPropertiesCfg ||| NoneNone
```

Rigid body properties.


For making a rigid object static, set the schemas.RigidBodyPropertiesCfg.kinematic_enabled as True. This will make the object static and will not be affected by gravity or other forces.


```python
collision_propscollision_propscollision_props::: schemas.CollisionPropertiesCfgschemas.CollisionPropertiesCfg ||| NoneNone
```

Properties to apply to all collision meshes.


```python
activate_contact_sensorsactivate_contact_sensorsactivate_contact_sensors::: boolbool
```

Activate contact reporting on all rigid bodies. Defaults to False.


This adds the PhysxContactReporter API to all the rigid bodies in the given prim path and its children.


```python
isaaclab.sim.spawners.wrappers.isaaclab.sim.spawners.wrappers.isaaclab.sim.spawners.wrappers.spawn_multi_usd_filespawn_multi_usd_filespawn_multi_usd_file((prim_pathprim_pathprim_path::: strstrstr, cfgcfgcfg::: wrappers_cfg.MultiUsdFileCfgwrappers_cfg.MultiUsdFileCfgwrappers_cfg.MultiUsdFileCfg, translationtranslationtranslation::: tuple[float, float, float] | Nonetupletuple[[[floatfloat,,, floatfloat,,, floatfloat]]] ||| NoneNone === NoneNoneNone, orientationorientationorientation::: tuple[float, float, float, float] | Nonetupletuple[[[floatfloat,,, floatfloat,,, floatfloat,,, floatfloat]]] ||| NoneNone === NoneNoneNone, clone_in_fabricclone_in_fabricclone_in_fabric::: boolboolbool === FalseFalseFalse, replicate_physicsreplicate_physicsreplicate_physics::: boolboolbool === FalseFalseFalse)) → Usd.Prim→→ Usd.PrimUsd.PrimUsd.Prim[source][source][source]
```

Spawn multiple USD files based on the provided configurations.


This function creates configuration instances corresponding the individual USD files and calls the spawn_multi_asset()spawn_multi_asset() method to spawn them into the scene.


**Parameters:**
 — prim_path – The prim path to spawn the assets. cfg – The configuration for spawning the assets. translation – The translation of the spawned assets. Default is None. orientation – The orientation of the spawned assets in (w, x, y, z) order. Default is None. clone_in_fabric – Whether to clone in fabric. Default is False. replicate_physics – Whether to replicate physics. Default is False.


**Returns:**
 — The created prim at the first prim path.


```python
classclassclass isaaclab.sim.spawners.wrappers.isaaclab.sim.spawners.wrappers.isaaclab.sim.spawners.wrappers.MultiUsdFileCfgMultiUsdFileCfgMultiUsdFileCfg[source][source][source]
```

Configuration parameters for loading multiple USD files.


Specifying values for any properties at the configuration level is applied to all the assets imported from their USD files.


> **Tip** It is recommended that all the USD based assets follow a similar prim-hierarchy.


Attributes:


visiblevisible Whether the spawned asset should be visible. semantic_tagssemantic_tags List of semantic tags to add to the spawned asset. copy_from_sourcecopy_from_source Whether to copy the asset from the source prim or inherit it. mass_propsmass_props Mass properties. deformable_propsdeformable_props Deformable body properties. rigid_propsrigid_props Rigid body properties. collision_propscollision_props Properties to apply to all collision meshes. activate_contact_sensorsactivate_contact_sensors Activate contact reporting on all rigid bodies. scalescale Scale of the asset. articulation_propsarticulation_props Properties to apply to the articulation root. fixed_tendons_propsfixed_tendons_props Properties to apply to the fixed tendons (if any). spatial_tendons_propsspatial_tendons_props Properties to apply to the spatial tendons (if any). joint_drive_propsjoint_drive_props Properties to apply to a joint. visual_material_pathvisual_material_path Path to the visual material to use for the prim. visual_materialvisual_material Visual material properties to override the visual material properties in the URDF file. variantsvariants Variants to select from in the input USD file. usd_pathusd_path Path or a list of paths to the USD files to spawn asset from. random_choicerandom_choice Whether to randomly select an asset configuration.


```python
visiblevisiblevisible::: boolbool
```

Whether the spawned asset should be visible. Defaults to True.


```python
semantic_tagssemantic_tagssemantic_tags::: listlist[[[tupletuple[[[strstr,,, strstr]]]]]] ||| NoneNone
```

List of semantic tags to add to the spawned asset. Defaults to None, which means no semantic tags will be added.


The semantic tags follow the Replicator Semantic tagging system. Each tag is a tuple of the form (type, data), where type is the type of the tag and data is the semantic label associated with the tag. For example, to annotate a spawned asset in the class avocado, the semantic tag would be [("class", "avocado")].


You can specify multiple semantic tags by passing in a list of tags. For example, to annotate a spawned asset in the class avocado and the color green, the semantic tags would be [("class", "avocado"), ("color", "green")].


> **See also** For more information on the semantics filter, see the documentation for the semantics schema editorsemantics schema editor.


```python
copy_from_sourcecopy_from_sourcecopy_from_source::: boolbool
```

Whether to copy the asset from the source prim or inherit it. Defaults to True.


This parameter is only used when cloning prims. If False, then the asset will be inherited from the source prim, i.e. all USD changes to the source prim will be reflected in the cloned prims.


```python
mass_propsmass_propsmass_props::: schemas.MassPropertiesCfgschemas.MassPropertiesCfg ||| NoneNone
```

Mass properties.


```python
deformable_propsdeformable_propsdeformable_props::: schemas.DeformableBodyPropertiesCfgschemas.DeformableBodyPropertiesCfg ||| NoneNone
```

Deformable body properties.


```python
rigid_propsrigid_propsrigid_props::: schemas.RigidBodyPropertiesCfgschemas.RigidBodyPropertiesCfg ||| NoneNone
```

Rigid body properties.


For making a rigid object static, set the schemas.RigidBodyPropertiesCfg.kinematic_enabled as True. This will make the object static and will not be affected by gravity or other forces.


```python
collision_propscollision_propscollision_props::: schemas.CollisionPropertiesCfgschemas.CollisionPropertiesCfg ||| NoneNone
```

Properties to apply to all collision meshes.


```python
activate_contact_sensorsactivate_contact_sensorsactivate_contact_sensors::: boolbool
```

Activate contact reporting on all rigid bodies. Defaults to False.


This adds the PhysxContactReporter API to all the rigid bodies in the given prim path and its children.


```python
scalescalescale::: tupletuple[[[floatfloat,,, floatfloat,,, floatfloat]]] ||| NoneNone
```

Scale of the asset. Defaults to None, in which case the scale is not modified.


```python
articulation_propsarticulation_propsarticulation_props::: schemas.ArticulationRootPropertiesCfgschemas.ArticulationRootPropertiesCfg ||| NoneNone
```

Properties to apply to the articulation root.


```python
fixed_tendons_propsfixed_tendons_propsfixed_tendons_props::: schemas.FixedTendonPropertiesCfgschemas.FixedTendonPropertiesCfg ||| NoneNone
```

Properties to apply to the fixed tendons (if any).


```python
spatial_tendons_propsspatial_tendons_propsspatial_tendons_props::: schemas.SpatialTendonPropertiesCfgschemas.SpatialTendonPropertiesCfg ||| NoneNone
```

Properties to apply to the spatial tendons (if any).


```python
joint_drive_propsjoint_drive_propsjoint_drive_props::: schemas.JointDrivePropertiesCfgschemas.JointDrivePropertiesCfg ||| NoneNone
```

Properties to apply to a joint.


> **Note** The joint drive properties set the USD attributes of all the joint drives in the asset. We recommend using this attribute sparingly and only when necessary. Instead, please use the actuatorsactuators parameter to set the joint drive properties for specific joints in an articulation.


```python
visual_material_pathvisual_material_pathvisual_material_path::: strstr
```

Path to the visual material to use for the prim. Defaults to “material”.


If the path is relative, then it will be relative to the prim’s path. This parameter is ignored if visual_material is not None.


```python
visual_materialvisual_materialvisual_material::: materials.VisualMaterialCfgmaterials.VisualMaterialCfg ||| NoneNone
```

Visual material properties to override the visual material properties in the URDF file.


> **Note** If None, then no visual material will be added.


```python
variantsvariantsvariants::: objectobject ||| dictdict[[[strstr,,, strstr]]] ||| NoneNone
```

Variants to select from in the input USD file. Defaults to None, in which case no variants are applied.


This can either be a configclass object, in which case each attribute is used as a variant set name and its specified value, or a dictionary mapping between the two. Please check the select_usd_variants() function for more information.


```python
usd_pathusd_pathusd_path::: strstr ||| listlist[[[strstr]]]
```

Path or a list of paths to the USD files to spawn asset from.


```python
random_choicerandom_choicerandom_choice::: boolbool
```

Whether to randomly select an asset configuration. Default is True.


If False, the asset configurations are spawned in the order they are provided in the list. If True, a random asset configuration is selected for each spawn.


