# isaaclab.sim.utils


# isaaclab.sim.utils


Utilities built around USD operations.


Submodules


| stagestage | Utilities for operating on the USD stage. |

|---|---|

| queriesqueries | Utilities for querying the USD stage. |

| primsprims | Utilities for creating and manipulating USD prims. |

| transformstransforms | Utilities for working with USD transform (xform) operations. |

| semanticssemantics | Utilities for applying and removing semantic labels to USD prims. |

| legacylegacy | Utilities for legacy functionality. |


## Stage


Utilities for operating on the USD stage.


**
Functions:
**


| create_new_stagecreate_new_stage() | Create a new stage attached to the USD context. |

|---|---|

| create_new_stage_in_memorycreate_new_stage_in_memory() | Creates a new stage in memory, if supported. |

| is_current_stage_in_memoryis_current_stage_in_memory() | Checks if the current stage is in memory. |

| open_stageopen_stage(usd_path) | Open the given usd file and replace currently opened stage. |

| use_stageuse_stage(stage) | Context manager that sets a thread-local stage, if supported. |

| update_stageupdate_stage() | Updates the current stage by triggering an application update cycle. |

| save_stagesave_stage(usd_path[, save_and_reload_in_place]) | Saves contents of the root layer of the current stage to the specified USD file. |

| close_stageclose_stage([callback_fn]) | Closes the current USD stage. |

| clear_stageclear_stage([predicate]) | Deletes all prims in the stage without populating the undo command buffer. |

| is_stage_loadingis_stage_loading() | Convenience function to see if any files are being loaded. |

| get_current_stageget_current_stage([fabric]) | Get the current open USD or Fabric stage |

| get_current_stage_idget_current_stage_id() | Get the current open stage ID. |

| attach_stage_to_usd_contextattach_stage_to_usd_context([attaching_early]) | Attaches the current USD stage in memory to the USD context. |


```python
isaaclab.sim.utils.stage.isaaclab.sim.utils.stage.isaaclab.sim.utils.stage.create_new_stagecreate_new_stagecreate_new_stage(()) → pxr.Usd.Stage→→ pxr.Usd.Stagepxr.Usd.Stagepxr.Usd.Stage[source][source][source]
```

Create a new stage attached to the USD context.


**Returns:**
 — The created USD stage.


**Return type:**
 — Usd.Stage


**Raises:**
 — RuntimeErrorRuntimeError – When failed to create a new stage.


Example


>>> import isaaclab.sim as sim_utils >>> >>> sim_utils.create_new_stage() Usd.Stage.Open(rootLayer=Sdf.Find('anon:0x7fba6c04f840:World7.usd'), sessionLayer=Sdf.Find('anon:0x7fba6c01c5c0:World7-session.usda'), pathResolverContext=<invalid repr>)


```python
isaaclab.sim.utils.stage.isaaclab.sim.utils.stage.isaaclab.sim.utils.stage.create_new_stage_in_memorycreate_new_stage_in_memorycreate_new_stage_in_memory(()) → pxr.Usd.Stage→→ pxr.Usd.Stagepxr.Usd.Stagepxr.Usd.Stage[source][source][source]
```

Creates a new stage in memory, if supported.


Added in version 2.3.0: This function is available in Isaac Sim 5.0 and later. For backwards compatibility, it falls back to creating a new stage attached to the USD context.


**Returns:**
 — The new stage in memory.


Example


>>> import isaaclab.sim as sim_utils >>> >>> sim_utils.create_new_stage_in_memory() Usd.Stage.Open(rootLayer=Sdf.Find('anon:0xf7b00e0:tmp.usda'), sessionLayer=Sdf.Find('anon:0xf7cd2e0:tmp-session.usda'), pathResolverContext=<invalid repr>)


```python
isaaclab.sim.utils.stage.isaaclab.sim.utils.stage.isaaclab.sim.utils.stage.is_current_stage_in_memoryis_current_stage_in_memoryis_current_stage_in_memory(()) → bool→→ boolboolbool[source][source][source]
```

Checks if the current stage is in memory.


This function compares the stage id of the current USD stage with the stage id of the USD context stage.


**Returns:**
 — Whether the current stage is in memory.


```python
isaaclab.sim.utils.stage.isaaclab.sim.utils.stage.isaaclab.sim.utils.stage.open_stageopen_stageopen_stage((usd_pathusd_pathusd_path::: strstrstr)) → bool→→ boolboolbool[source][source][source]
```

Open the given usd file and replace currently opened stage.


**Parameters:**
 — usd_path – The path to the USD file to open.


**Returns:**
 — True if operation is successful, otherwise False.


**Raises:**
 — ValueErrorValueError – When input path is not a supported file type by USD.


```python
isaaclab.sim.utils.stage.isaaclab.sim.utils.stage.isaaclab.sim.utils.stage.use_stageuse_stageuse_stage((stagestagestage::: pxr.Usd.Stagepxr.Usd.Stagepxr.Usd.Stage)) → Generator[None, None, None]→→ Generator[None, None, None]GeneratorGenerator[[[NoneNone,,, NoneNone,,, NoneNone]]][source][source][source]
```

Context manager that sets a thread-local stage, if supported.


This function binds the stage to the thread-local context for the duration of the context manager. During the context manager, any call to get_current_stage()get_current_stage() will return the stage specified in the context manager. After the context manager is exited, the stage is restored to the default stage attached to the USD context.


Added in version 2.3.0: This function is available in Isaac Sim 5.0 and later. For backwards compatibility, it falls back to a no-op context manager in Isaac Sim < 5.0.


**Parameters:**
 — stage – The stage to set in the context.


**Returns:**
 — A context manager that sets the stage in the context.


**Raises:**
 — AssertionErrorAssertionError – If the stage is not a USD stage instance.


Example


>>> from pxr import Usd >>> import isaaclab.sim as sim_utils >>> >>> stage_in_memory = Usd.Stage.CreateInMemory() >>> with sim_utils.use_stage(stage_in_memory): ... # operate on the specified stage ... pass >>> # operate on the default stage attached to the USD context


```python
isaaclab.sim.utils.stage.isaaclab.sim.utils.stage.isaaclab.sim.utils.stage.update_stageupdate_stageupdate_stage(()) → None→→ NoneNoneNone[source][source][source]
```

Updates the current stage by triggering an application update cycle.


This function triggers a single update cycle of the application interface, which in turn updates the stage and all associated systems (rendering, physics, etc.). This is necessary to ensure that changes made to the stage are properly processed and reflected in the simulation.


> **Note** This function calls the application update interface rather than directly updating the stage because the stage update is part of the broader application update cycle that includes rendering, physics, and other systems.


Example


>>> import isaaclab.sim as sim_utils >>> >>> sim_utils.update_stage()


```python
isaaclab.sim.utils.stage.isaaclab.sim.utils.stage.isaaclab.sim.utils.stage.save_stagesave_stagesave_stage((usd_pathusd_pathusd_path::: strstrstr, save_and_reload_in_placesave_and_reload_in_placesave_and_reload_in_place::: boolboolbool === TrueTrueTrue)) → bool→→ boolboolbool[source][source][source]
```

Saves contents of the root layer of the current stage to the specified USD file.


If the file already exists, it will be overwritten.


**Parameters:**
 — usd_path – The file path to save the current stage to save_and_reload_in_place – Whether to open the saved USD file in place. Defaults to True.


**Returns:**
 — True if operation is successful, otherwise False.


**Raises:**
 — ValueErrorValueError – When input path is not a supported file type by USD. RuntimeErrorRuntimeError – When layer creation or save operation fails.


```python
isaaclab.sim.utils.stage.isaaclab.sim.utils.stage.isaaclab.sim.utils.stage.close_stageclose_stageclose_stage((callback_fncallback_fncallback_fn::: Callable[[bool, str], None] | NoneCallableCallable[[[[[[boolbool,,, strstr]]],,, NoneNone]]] ||| NoneNone === NoneNoneNone)) → bool→→ boolboolbool[source][source][source]
```

Closes the current USD stage.


> **Note** Once the stage is closed, it is necessary to open a new stage or create a new one in order to work on it.


**Parameters:**
 — callback_fn – A callback function to call while closing the stage. The function should take two arguments: a boolean indicating whether the stage is closing and a string indicating the error message if the stage closing fails. Defaults to None, in which case the stage will be closed without a callback.


**Returns:**
 — True if operation is successful, otherwise False.


Example


>>> import isaaclab.sim as sim_utils >>> >>> sim_utils.close_stage() True >>>


```python
Example with callback function:
```

>>> import isaaclab.sim as sim_utils >>> >>> def callback(*args, **kwargs): ... print("callback:", args, kwargs) >>> sim_utils.close_stage(callback) True >>> sim_utils.close_stage(callback) callback: (False, 'Stage opening or closing already in progress!!') {} False


```python
isaaclab.sim.utils.stage.isaaclab.sim.utils.stage.isaaclab.sim.utils.stage.clear_stageclear_stageclear_stage((predicatepredicatepredicate::: Callable[[pxr.Usd.Prim], bool] | NoneCallableCallable[[[[[[pxr.Usd.Primpxr.Usd.Prim]]],,, boolbool]]] ||| NoneNone === NoneNoneNone)) → None→→ NoneNoneNone[source][source][source]
```

Deletes all prims in the stage without populating the undo command buffer.


The function will delete all prims in the stage that satisfy the predicate. If the predicate is None, a default predicate will be used that deletes all prims. The default predicate deletes all prims that are not the root prim, are not under the /Render namespace, have the no_delete metadata, are not ancestral to any other prim, and are not hidden in the stage window.


**Parameters:**
 — predicate – A user defined function that takes the USD prim as an argument and returns a boolean indicating if the prim should be deleted. If the predicate is None, a default predicate will be used that deletes all prims.


Example


>>> import isaaclab.sim as sim_utils >>> >>> # clear the whole stage >>> sim_utils.clear_stage() >>> >>> # given the stage: /World/Cube, /World/Cube_01, /World/Cube_02. >>> # Delete only the prims of type Cube >>> predicate = lambda _prim: _prim.GetTypeName() == "Cube" >>> sim_utils.clear_stage(predicate) # after the execution the stage will be /World


```python
isaaclab.sim.utils.stage.isaaclab.sim.utils.stage.isaaclab.sim.utils.stage.is_stage_loadingis_stage_loadingis_stage_loading(()) → bool→→ boolboolbool[source][source][source]
```

Convenience function to see if any files are being loaded.


**Returns:**
 — True if loading, False otherwise


Example


>>> import isaaclab.sim as sim_utils >>> >>> sim_utils.is_stage_loading() False


```python
isaaclab.sim.utils.stage.isaaclab.sim.utils.stage.isaaclab.sim.utils.stage.get_current_stageget_current_stageget_current_stage((fabricfabricfabric::: boolboolbool === FalseFalseFalse)) → pxr.Usd.Stage→→ pxr.Usd.Stagepxr.Usd.Stagepxr.Usd.Stage[source][source][source]
```

Get the current open USD or Fabric stage


**Parameters:**
 — fabric – True to get the fabric stage. False to get the USD stage. Defaults to False.


**Returns:**
 — The USD or Fabric stage as specified by the input arg fabric.


Example


>>> import isaaclab.sim as sim_utils >>> >>> sim_utils.get_current_stage() Usd.Stage.Open(rootLayer=Sdf.Find('anon:0x7fba6c04f840:World7.usd'), sessionLayer=Sdf.Find('anon:0x7fba6c01c5c0:World7-session.usda'), pathResolverContext=<invalid repr>)


```python
isaaclab.sim.utils.stage.isaaclab.sim.utils.stage.isaaclab.sim.utils.stage.get_current_stage_idget_current_stage_idget_current_stage_id(()) → int→→ intintint[source][source][source]
```

Get the current open stage ID.


**Returns:**
 — The current open stage id.


Example


>>> import isaaclab.sim as sim_utils >>> >>> sim_utils.get_current_stage_id() 1234567890


```python
isaaclab.sim.utils.stage.isaaclab.sim.utils.stage.isaaclab.sim.utils.stage.attach_stage_to_usd_contextattach_stage_to_usd_contextattach_stage_to_usd_context((attaching_earlyattaching_earlyattaching_early::: boolboolbool === FalseFalseFalse))[source][source][source]
```

Attaches the current USD stage in memory to the USD context.


This function should be called during or after scene is created and before stage is simulated or rendered. If the stage is not in memory or rendering is not enabled, this function will return without attaching.


Added in version 2.3.0: This function is available in Isaac Sim 5.0 and later. For backwards compatibility, it returns without attaching to the USD context.


**Parameters:**
 — attaching_early – Whether to attach the stage to the usd context before stage is created. Defaults to False.


## Queries


Utilities for querying the USD stage.


**
Functions:
**


| get_next_free_prim_pathget_next_free_prim_path(path[, stage]) | Gets a new prim path that doesn't exist in the stage given a base path. |

|---|---|

| get_first_matching_ancestor_primget_first_matching_ancestor_prim(prim_path, ...) | Gets the first ancestor prim that passes the predicate function. |

| get_first_matching_child_primget_first_matching_child_prim(prim_path, ...) | Recursively get the first USD Prim at the path string that passes the predicate function. |

| get_all_matching_child_primsget_all_matching_child_prims(prim_path[, ...]) | Performs a search starting from the root and returns all the prims matching the predicate. |

| find_first_matching_primfind_first_matching_prim(prim_path_regex[, ...]) | Find the first matching prim in the stage based on input regex expression. |

| find_matching_primsfind_matching_prims(prim_path_regex[, stage]) | Find all the matching prims in the stage based on input regex expression. |

| find_matching_prim_pathsfind_matching_prim_paths(prim_path_regex[, ...]) | Find all the matching prim paths in the stage based on input regex expression. |

| find_global_fixed_joint_primfind_global_fixed_joint_prim(prim_path[, ...]) | Find the fixed joint prim under the specified prim path that connects the target to the simulation world. |


```python
isaaclab.sim.utils.queries.isaaclab.sim.utils.queries.isaaclab.sim.utils.queries.get_next_free_prim_pathget_next_free_prim_pathget_next_free_prim_path((pathpathpath::: strstrstr, stagestagestage::: Usd.Stage | NoneUsd.StageUsd.Stage ||| NoneNone === NoneNoneNone)) → str→→ strstrstr[source][source][source]
```

Gets a new prim path that doesn’t exist in the stage given a base path.


If the given path doesn’t exist in the stage already, it returns the given path. Otherwise, it appends a suffix with an incrementing number to the given path.


**Parameters:**
 — path – The base prim path to check. stage – The stage to check. Defaults to the current stage.


**Returns:**
 — A new path that is guaranteed to not exist on the current stage


Example


>>> import isaaclab.sim as sim_utils >>> >>> # given the stage: /World/Cube, /World/Cube_01. >>> # Get the next available path for /World/Cube >>> sim_utils.get_next_free_prim_path("/World/Cube") /World/Cube_02


```python
isaaclab.sim.utils.queries.isaaclab.sim.utils.queries.isaaclab.sim.utils.queries.get_first_matching_ancestor_primget_first_matching_ancestor_primget_first_matching_ancestor_prim((prim_pathprim_pathprim_path::: str | Sdf.Pathstrstr ||| Sdf.PathSdf.Path, predicatepredicatepredicate::: Callable[[Usd.Prim], bool]CallableCallable[[[[[[Usd.PrimUsd.Prim]]],,, boolbool]]], stagestagestage::: Usd.Stage | NoneUsd.StageUsd.Stage ||| NoneNone === NoneNoneNone)) → Usd.Prim | None→→ Usd.Prim | NoneUsd.PrimUsd.Prim ||| NoneNone[source][source][source]
```

Gets the first ancestor prim that passes the predicate function.


This function walks up the prim hierarchy starting from the target prim and returns the first ancestor prim that passes the predicate function. This includes the prim itself if it passes the predicate.


**Parameters:**
 — prim_path – The path of the prim in the stage. predicate – The function to test the prims against. It takes a prim as input and returns a boolean. stage – The stage where the prim exists. Defaults to None, in which case the current stage is used.


**Returns:**
 — The first ancestor prim that passes the predicate. If no ancestor prim passes the predicate, it returns None.


**Raises:**
 — ValueErrorValueError – If the prim path is not global (i.e: does not start with ‘/’).


```python
isaaclab.sim.utils.queries.isaaclab.sim.utils.queries.isaaclab.sim.utils.queries.get_first_matching_child_primget_first_matching_child_primget_first_matching_child_prim((prim_pathprim_pathprim_path::: str | Sdf.Pathstrstr ||| Sdf.PathSdf.Path, predicatepredicatepredicate::: Callable[[Usd.Prim], bool]CallableCallable[[[[[[Usd.PrimUsd.Prim]]],,, boolbool]]], stagestagestage::: Usd.Stage | NoneUsd.StageUsd.Stage ||| NoneNone === NoneNoneNone, traverse_instance_primstraverse_instance_primstraverse_instance_prims::: boolboolbool === TrueTrueTrue)) → Usd.Prim | None→→ Usd.Prim | NoneUsd.PrimUsd.Prim ||| NoneNone[source][source][source]
```

Recursively get the first USD Prim at the path string that passes the predicate function.


This function performs a depth-first traversal of the prim hierarchy starting from prim_path, returning the first prim that satisfies the provided predicate. It optionally supports traversal through instance prims, which are normally skipped in standard USD traversals.


USD instance prims are lightweight copies of prototype scene structures and are not included in default traversals unless explicitly handled. This function allows traversing into instances when traverse_instance_prims is set to True.


Changed in version 2.3.0: Added traverse_instance_prims to control whether to traverse instance prims. By default, instance prims are now traversed.


**Parameters:**
 — prim_path – The path of the prim in the stage. predicate – The function to test the prims against. It takes a prim as input and returns a boolean. stage – The stage where the prim exists. Defaults to None, in which case the current stage is used. traverse_instance_prims – Whether to traverse instance prims. Defaults to True.


**Returns:**
 — The first prim on the path that passes the predicate. If no prim passes the predicate, it returns None.


**Raises:**
 — ValueErrorValueError – If the prim path is not global (i.e: does not start with ‘/’).


```python
isaaclab.sim.utils.queries.isaaclab.sim.utils.queries.isaaclab.sim.utils.queries.get_all_matching_child_primsget_all_matching_child_primsget_all_matching_child_prims((prim_path:prim_path: strstr || Sdf.Path,Sdf.Path, predicate:predicate: Callable[[Usd.Prim],Callable[[Usd.Prim], bool]bool] == <function<function <lambda>>,<lambda>>, depth:depth: intint || NoneNone == None,None, stage:stage: Usd.StageUsd.Stage || NoneNone == None,None, traverse_instance_prims:traverse_instance_prims: boolbool == TrueTrue)) → list[Usd.Prim]→→ list[Usd.Prim]listlist[[[Usd.PrimUsd.Prim]]][source][source][source]
```

Performs a search starting from the root and returns all the prims matching the predicate.


This function performs a depth-first traversal of the prim hierarchy starting from prim_path, returning all prims that satisfy the provided predicate. It optionally supports traversal through instance prims, which are normally skipped in standard USD traversals.


USD instance prims are lightweight copies of prototype scene structures and are not included in default traversals unless explicitly handled. This function allows traversing into instances when traverse_instance_prims is set to True.


Changed in version 2.3.0: Added traverse_instance_prims to control whether to traverse instance prims. By default, instance prims are now traversed.


**Parameters:**
 — prim_path – The root prim path to start the search from. predicate – The predicate that checks if the prim matches the desired criteria. It takes a prim as input and returns a boolean. Defaults to a function that always returns True. depth – The maximum depth for traversal, should be bigger than zero if specified. Defaults to None (i.e: traversal happens till the end of the tree). stage – The stage where the prim exists. Defaults to None, in which case the current stage is used. traverse_instance_prims – Whether to traverse instance prims. Defaults to True.


**Returns:**
 — A list containing all the prims matching the predicate.


**Raises:**
 — ValueErrorValueError – If the prim path is not global (i.e: does not start with ‘/’).


```python
isaaclab.sim.utils.queries.isaaclab.sim.utils.queries.isaaclab.sim.utils.queries.find_first_matching_primfind_first_matching_primfind_first_matching_prim((prim_path_regexprim_path_regexprim_path_regex::: strstrstr, stagestagestage::: Usd.Stage | NoneUsd.StageUsd.Stage ||| NoneNone === NoneNoneNone)) → Usd.Prim | None→→ Usd.Prim | NoneUsd.PrimUsd.Prim ||| NoneNone[source][source][source]
```

Find the first matching prim in the stage based on input regex expression.


**Parameters:**
 — prim_path_regex – The regex expression for prim path. stage – The stage where the prim exists. Defaults to None, in which case the current stage is used.


**Returns:**
 — The first prim that matches input expression. If no prim matches, returns None.


**Raises:**
 — ValueErrorValueError – If the prim path is not global (i.e: does not start with ‘/’).


```python
isaaclab.sim.utils.queries.isaaclab.sim.utils.queries.isaaclab.sim.utils.queries.find_matching_primsfind_matching_primsfind_matching_prims((prim_path_regexprim_path_regexprim_path_regex::: strstrstr, stagestagestage::: Usd.Stage | NoneUsd.StageUsd.Stage ||| NoneNone === NoneNoneNone)) → list[Usd.Prim]→→ list[Usd.Prim]listlist[[[Usd.PrimUsd.Prim]]][source][source][source]
```

Find all the matching prims in the stage based on input regex expression.


**Parameters:**
 — prim_path_regex – The regex expression for prim path. stage – The stage where the prim exists. Defaults to None, in which case the current stage is used.


**Returns:**
 — A list of prims that match input expression.


**Raises:**
 — ValueErrorValueError – If the prim path is not global (i.e: does not start with ‘/’).


```python
isaaclab.sim.utils.queries.isaaclab.sim.utils.queries.isaaclab.sim.utils.queries.find_matching_prim_pathsfind_matching_prim_pathsfind_matching_prim_paths((prim_path_regexprim_path_regexprim_path_regex::: strstrstr, stagestagestage::: Usd.Stage | NoneUsd.StageUsd.Stage ||| NoneNone === NoneNoneNone)) → list[str]→→ list[str]listlist[[[strstr]]][source][source][source]
```

Find all the matching prim paths in the stage based on input regex expression.


**Parameters:**
 — prim_path_regex – The regex expression for prim path. stage – The stage where the prim exists. Defaults to None, in which case the current stage is used.


**Returns:**
 — A list of prim paths that match input expression.


**Raises:**
 — ValueErrorValueError – If the prim path is not global (i.e: does not start with ‘/’).


```python
isaaclab.sim.utils.queries.isaaclab.sim.utils.queries.isaaclab.sim.utils.queries.find_global_fixed_joint_primfind_global_fixed_joint_primfind_global_fixed_joint_prim((prim_pathprim_pathprim_path::: str | Sdf.Pathstrstr ||| Sdf.PathSdf.Path, check_enabled_onlycheck_enabled_onlycheck_enabled_only::: boolboolbool === FalseFalseFalse, stagestagestage::: Usd.Stage | NoneUsd.StageUsd.Stage ||| NoneNone === NoneNoneNone)) → UsdPhysics.Joint | None→→ UsdPhysics.Joint | NoneUsdPhysics.JointUsdPhysics.Joint ||| NoneNone[source][source][source]
```

Find the fixed joint prim under the specified prim path that connects the target to the simulation world.


A joint is a connection between two bodies. A fixed joint is a joint that does not allow relative motion between the two bodies. When a fixed joint has only one target body, it is considered to attach the body to the simulation world.


This function finds the fixed joint prim that has only one target under the specified prim path. If no such fixed joint prim exists, it returns None.


**Parameters:**
 — prim_path – The prim path to search for the fixed joint prim. check_enabled_only – Whether to consider only enabled fixed joints. Defaults to False. If False, then all joints (enabled or disabled) are considered. stage – The stage where the prim exists. Defaults to None, in which case the current stage is used.


**Returns:**
 — The fixed joint prim that has only one target. If no such fixed joint prim exists, it returns None.


**Raises:**
 — ValueErrorValueError – If the prim path is not global (i.e: does not start with ‘/’). ValueErrorValueError – If the prim path does not exist on the stage.


## Prims


Utilities for creating and manipulating USD prims.


**
Functions:
**


| create_primcreate_prim(prim_path[, prim_type, ...]) | Creates a prim in the provided USD stage. |

|---|---|

| delete_primdelete_prim(prim_path[, stage]) | Removes the USD Prim and its descendants from the scene if able. |

| move_primmove_prim(path_from, path_to[, ...]) | Moves a prim from one path to another within a USD stage. |

| make_uninstanceablemake_uninstanceable(prim_path[, stage]) | Check if a prim and its descendants are instanced and make them uninstanceable. |

| set_prim_visibilityset_prim_visibility(prim, visible) | Sets the visibility of the prim in the opened stage. |

| safe_set_attribute_on_usd_schemasafe_set_attribute_on_usd_schema(schema_api, ...) | Set the value of an attribute on its USD schema if it exists. |

| safe_set_attribute_on_usd_primsafe_set_attribute_on_usd_prim(prim, ...) | Set the value of a attribute on its USD prim. |

| change_prim_propertychange_prim_property(prop_path, value[, ...]) | Change or create a property value on a USD prim. |

| export_prim_to_fileexport_prim_to_file(path, source_prim_path) | Exports a prim from a given stage to a USD file. |

| apply_nestedapply_nested(func) | Decorator to apply a function to all prims under a specified prim-path. |

| cloneclone(func) | Decorator for cloning a prim based on matching prim paths of the prim's parent. |

| bind_visual_materialbind_visual_material(prim_path, material_path) | Bind a visual material to a prim. |

| bind_physics_materialbind_physics_material(prim_path, material_path) | Bind a physics material to a prim. |

| add_usd_referenceadd_usd_reference(prim_path, usd_path[, ...]) | Adds a USD reference at the specified prim path on the provided stage. |

| get_usd_referencesget_usd_references(prim_path[, stage]) | Gets the USD references at the specified prim path on the provided stage. |

| select_usd_variantsselect_usd_variants(prim_path, variants[, stage]) | Sets the variant selections from the specified variant sets on a USD prim. |


```python
isaaclab.sim.utils.prims.isaaclab.sim.utils.prims.isaaclab.sim.utils.prims.loggerloggerlogger === <Logger<Logger isaaclab.sim.utils.primsisaaclab.sim.utils.prims (WARNING)>(WARNING)>
```

General Utils


```python
isaaclab.sim.utils.prims.isaaclab.sim.utils.prims.isaaclab.sim.utils.prims.create_primcreate_primcreate_prim((prim_pathprim_pathprim_path::: strstrstr, prim_typeprim_typeprim_type::: strstrstr === 'Xform''Xform''Xform', positionpositionposition::: Any | NoneAnyAny ||| NoneNone === NoneNoneNone, translationtranslationtranslation::: Any | NoneAnyAny ||| NoneNone === NoneNoneNone, orientationorientationorientation::: Any | NoneAnyAny ||| NoneNone === NoneNoneNone, scalescalescale::: Any | NoneAnyAny ||| NoneNone === NoneNoneNone, usd_pathusd_pathusd_path::: str | Nonestrstr ||| NoneNone === NoneNoneNone, semantic_labelsemantic_labelsemantic_label::: str | Nonestrstr ||| NoneNone === NoneNoneNone, semantic_typesemantic_typesemantic_type::: strstrstr === 'class''class''class', attributesattributesattributes::: dict | Nonedictdict ||| NoneNone === NoneNoneNone, stagestagestage::: Usd.Stage | NoneUsd.StageUsd.Stage ||| NoneNone === NoneNoneNone)) → Usd.Prim→→ Usd.PrimUsd.PrimUsd.Prim[source][source][source]
```

Creates a prim in the provided USD stage.


The method applies the specified transforms, the semantic label and sets the specified attributes. The transform can be specified either in world space (using position) or local space (using translation).


The function determines the coordinate system of the transform based on the provided arguments.


- If `position` is provided, it is assumed the orientation is provided in the world frame as well.

- If `translation` is provided, it is assumed the orientation is provided in the local frame as well.


The scale is always applied in the local frame.


The function handles various sequence types (list, tuple, numpy array, torch tensor) and converts them to properly-typed tuples for operations on the prim.


> **Note** Transform operations are standardized to the USD convention: translate, orient (quaternion), and scale, in that order. See standardize_xform_ops() for more details.


**Parameters:**
 — prim_path – The path of the new prim. prim_type – Prim type name. Defaults to “Xform”, in which case a simple Xform prim is created. position – Prim position in world space as (x, y, z). If the prim has a parent, this is automatically converted to local space relative to the parent. Cannot be used with translation. Defaults to None, in which case no position is applied. translation – Prim translation in local space as (x, y, z). This is applied directly without any coordinate transformation. Cannot be used with position. Defaults to None, in which case no translation is applied. orientation – Prim rotation as a quaternion (w, x, y, z). When used with position, the orientation is also converted from world space to local space. When used with translation, it is applied directly as local orientation. Defaults to None. scale – Scaling factor in x, y, z. Applied in local space. Defaults to None, in which case a uniform scale of 1.0 is applied. usd_path – Path to the USD file that this prim will reference. Defaults to None. semantic_label – Semantic label to apply to the prim. Defaults to None, in which case no label is added. semantic_type – Semantic type for the label. Defaults to “class”. attributes – Key-value pairs of prim attributes to set. Defaults to None, in which case no attributes are set. stage – The stage to create the prim in. Defaults to None, in which case the current stage is used.


**Returns:**
 — The created USD prim.


**Raises:**
 — ValueErrorValueError – If there is already a prim at the provided prim path. ValueErrorValueError – If both position and translation are provided.


Example


>>> import isaaclab.sim as sim_utils >>> >>> # Create a cube at world position (1.0, 0.5, 0.0) >>> sim_utils.create_prim( ... prim_path="/World/Parent/Cube", ... prim_type="Cube", ... position=(1.0, 0.5, 0.0), ... attributes={"size": 2.0}, ... ) Usd.Prim(</World/Parent/Cube>) >>> >>> # Create a sphere with local translation relative to its parent >>> sim_utils.create_prim( ... prim_path="/World/Parent/Sphere", ... prim_type="Sphere", ... translation=(0.5, 0.0, 0.0), ... scale=(2.0, 2.0, 2.0), ... ) Usd.Prim(</World/Parent/Sphere>)


```python
isaaclab.sim.utils.prims.isaaclab.sim.utils.prims.isaaclab.sim.utils.prims.delete_primdelete_primdelete_prim((prim_pathprim_pathprim_path::: str | Sequence[str]strstr ||| SequenceSequence[[[strstr]]], stagestagestage::: Usd.Stage | NoneUsd.StageUsd.Stage ||| NoneNone === NoneNoneNone)) → bool→→ boolboolbool[source][source][source]
```

Removes the USD Prim and its descendants from the scene if able.


**Parameters:**
 — prim_path – The path of the prim to delete. If a list of paths is provided, the function will delete all the prims in the list. stage – The stage to delete the prim in. Defaults to None, in which case the current stage is used.


**Returns:**
 — True if the prim or prims were deleted successfully, False otherwise.


Example


>>> import isaaclab.sim as sim_utils >>> >>> sim_utils.delete_prim("/World/Cube")


```python
isaaclab.sim.utils.prims.isaaclab.sim.utils.prims.isaaclab.sim.utils.prims.move_primmove_primmove_prim((path_frompath_frompath_from::: strstrstr, path_topath_topath_to::: strstrstr, keep_world_transformkeep_world_transformkeep_world_transform::: boolboolbool === TrueTrueTrue, stagestagestage::: Usd.Stage | NoneUsd.StageUsd.Stage ||| NoneNone === NoneNoneNone)) → bool→→ boolboolbool[source][source][source]
```

Moves a prim from one path to another within a USD stage.


This function moves the prim from the source path to the destination path. If the keep_world_transform is set to True, the world transform of the prim is kept. This implies that the prim’s local transform is reset such that the prim’s world transform is the same as the source path’s world transform. If it is set to False, the prim’s local transform is preserved.


> **Warning** Reparenting or moving prims in USD is an expensive operation that may trigger significant recomposition costs, especially in large or deeply layered stages.


**Parameters:**
 — path_from – Path of the USD Prim you wish to move path_to – Final destination of the prim keep_world_transform – Whether to keep the world transform of the prim. Defaults to True. stage


