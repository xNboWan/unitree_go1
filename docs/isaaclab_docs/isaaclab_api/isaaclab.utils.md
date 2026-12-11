# isaaclab.utils


# isaaclab.utils


Sub-package containing utilities for common operations and helper functions.


Submodules


| ioio | Submodules for files IO operations. |

|---|---|

| arrayarray | Sub-module containing utilities for working with different array backends. |

| assetsassets | Sub-module that defines the host-server where assets and resources are stored. |

| buffersbuffers | Sub-module containing different buffers. |

| datasetsdatasets | Submodule for datasets classes and methods. |

| dictdict | Sub-module for utilities for working with dictionaries. |

| interpolationinterpolation | Submodule for different interpolation methods. |

| loggerlogger | Sub-module with logging utilities. |

| mathmath | Sub-module containing utilities for various math operations. |

| meshmesh | Utility functions for working with meshes. |

| modifiersmodifiers | Sub-module containing different modifiers implementations. |

| noisenoise | Sub-module containing different noise models implementations. |

| seedseed |  |

| sensorssensors |  |

| stringstring | Sub-module containing utilities for transforming strings and regular expressions. |

| timertimer | Sub-module for a timer class that can be used for performance measurements. |

| typestypes | Sub-module for different data types. |

| versionversion | Utility functions for versioning. |

| warpwarp | Sub-module containing operations based on warp. |


Functions


| configclassconfigclass(cls, **kwargs) | Wrapper around dataclass functionality to add extra checks and utilities. |

|---|---|


## Configuration class


Sub-module that provides a wrapper around the Python 3.7 onwards
`
dataclasses
`
 module.


**
Functions:
**


| configclassconfigclass(cls, **kwargs) | Wrapper around dataclass functionality to add extra checks and utilities. |

|---|---|


```python
isaaclab.utils.configclass.isaaclab.utils.configclass.isaaclab.utils.configclass.configclassconfigclassconfigclass((clsclscls, ******kwargskwargskwargs))[source][source][source]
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


## IO operations


Submodules for files IO operations.


**
Functions:
**


| load_torchscript_modelload_torchscript_model(model_path[, device]) | Load a TorchScript model from the specified path. |

|---|---|

| dump_yamldump_yaml(filename, data[, sort_keys]) | Saves data into a YAML file safely. |

| load_yamlload_yaml(filename) | Loads an input PKL file safely. |


```python
isaaclab.utils.io.isaaclab.utils.io.isaaclab.utils.io.load_torchscript_modelload_torchscript_modelload_torchscript_model((model_pathmodel_pathmodel_path::: strstrstr, devicedevicedevice::: strstrstr === 'cpu''cpu''cpu')) → torch.nn.Module→→ torch.nn.Moduletorch.nn.Moduletorch.nn.Module[source][source][source]
```

Load a TorchScript model from the specified path.


This function only loads TorchScript models (.pt or .pth files created with torch.jit.save). It will not work with raw PyTorch checkpoints (.pth files created with torch.save).


**Parameters:**
 — model_path (strstr) – Path to the TorchScript model file (.pt or .pth) device (strstr, optional) – Device to load the model on. Defaults to ‘cpu’.


**Returns:**
 — The loaded TorchScript model in evaluation mode


**Return type:**
 — torch.nn.Moduletorch.nn.Module


**Raises:**
 — FileNotFoundErrorFileNotFoundError – If the model file does not exist


```python
isaaclab.utils.io.isaaclab.utils.io.isaaclab.utils.io.dump_yamldump_yamldump_yaml((filenamefilenamefilename::: strstrstr, datadatadata::: dict | objectdictdict ||| objectobject, sort_keyssort_keyssort_keys::: boolboolbool === FalseFalseFalse))[source][source][source]
```

Saves data into a YAML file safely.


> **Note** The function creates any missing directory along the file’s path.


**Parameters:**
 — filename – The path to save the file at. data – The data to save either a dictionary or class object. sort_keys – Whether to sort the keys in the output file. Defaults to False.


```python
isaaclab.utils.io.isaaclab.utils.io.isaaclab.utils.io.load_yamlload_yamlload_yaml((filenamefilenamefilename::: strstrstr)) → dict→→ dictdictdict[source][source][source]
```

Loads an input PKL file safely.


**Parameters:**
 — filename – The path to pickled file.


**Raises:**
 — FileNotFoundErrorFileNotFoundError – When the specified file does not exist.


**Returns:**
 — The data read from the input file.


## Array operations


Sub-module containing utilities for working with different array backends.


**
Data:
**


| TENSOR_TYPESTENSOR_TYPES | A dictionary containing the types for each backend. |

|---|---|

| TENSOR_TYPE_CONVERSIONSTENSOR_TYPE_CONVERSIONS | A nested dictionary containing the conversion functions for each backend. |


**
Functions:
**


| convert_to_torchconvert_to_torch(array[, dtype, device]) | Converts a given array into a torch tensor. |

|---|---|


```python
isaaclab.utils.array.isaaclab.utils.array.isaaclab.utils.array.TensorDataTensorDataTensorData((***argsargsargs, ******kwargskwargskwargs))
```

Type definition for a tensor data.


Union of numpy, torch, and warp arrays.


alias of ndarrayndarray | TensorTensor | arrayarray


```python
isaaclab.utils.array.isaaclab.utils.array.isaaclab.utils.array.TENSOR_TYPESTENSOR_TYPESTENSOR_TYPES === {'numpy':{'numpy': <class<class 'numpy.ndarray'>,'numpy.ndarray'>, 'torch':'torch': torch.Tensor,torch.Tensor, 'warp':'warp': warp.array}warp.array}
```

A dictionary containing the types for each backend.


The keys are the name of the backend (“numpy”, “torch”, “warp”) and the values are the corresponding type (np.ndarray, torch.Tensor, wp.array).


```python
isaaclab.utils.array.isaaclab.utils.array.isaaclab.utils.array.TENSOR_TYPE_CONVERSIONSTENSOR_TYPE_CONVERSIONSTENSOR_TYPE_CONVERSIONS === {'numpy':{'numpy': {torch.Tensor:{torch.Tensor: <function<function <lambda>>,<lambda>>, warp.array:warp.array: <function<function <lambda>>},<lambda>>}, 'torch':'torch': {<class{<class 'numpy.ndarray'>:'numpy.ndarray'>: <function<function <lambda>>,<lambda>>, warp.array:warp.array: <function<function <lambda>>},<lambda>>}, 'warp':'warp': {<built-in{<built-in functionfunction array>:array>: <function<function <lambda>>,<lambda>>, torch.Tensor:torch.Tensor: <function<function <lambda>>}}<lambda>>}}
```

A nested dictionary containing the conversion functions for each backend.


The keys of the outer dictionary are the name of target backend (“numpy”, “torch”, “warp”). The keys of the inner dictionary are the source backend (np.ndarray, torch.Tensor, wp.array).


```python
isaaclab.utils.array.isaaclab.utils.array.isaaclab.utils.array.convert_to_torchconvert_to_torchconvert_to_torch((arrayarrayarray::: TensorDataTensorDataTensorData, dtypedtypedtype::: torch.dtypetorch.dtypetorch.dtype === NoneNoneNone, devicedevicedevice::: torch.device | str | Nonetorch.devicetorch.device ||| strstr ||| NoneNone === NoneNoneNone)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Converts a given array into a torch tensor.


The function tries to convert the array to a torch tensor. If the array is a numpy/warp arrays, or python list/tuples, it is converted to a torch tensor. If the array is already a torch tensor, it is returned directly.


If device is None, then the function deduces the current device of the data. For numpy arrays, this defaults to “cpu”, for torch tensors it is “cpu” or “cuda”, and for warp arrays it is “cuda”.


> **Note** Since PyTorch does not support unsigned integer types, unsigned integer arrays are converted to signed integer arrays. This is done by casting the array to the corresponding signed integer type.


**Parameters:**
 — array – The input array. It can be a numpy array, warp array, python list/tuple, or torch tensor. dtype – Target data-type for the tensor. device – The target device for the tensor. Defaults to None.


**Returns:**
 — The converted array as torch tensor.


## Asset operations


Sub-module that defines the host-server where assets and resources are stored.


By default, we use the Isaac Sim Nucleus Server for hosting assets and resources. This makes
distribution of the assets easier and makes the repository smaller in size code-wise.


For more information, please check information on
[Omniverse Nucleus](https://docs.omniverse.nvidia.com/nucleus/latest/overview/overview.html)
.


**
Data:
**


| NUCLEUS_ASSET_ROOT_DIRNUCLEUS_ASSET_ROOT_DIR | Path to the root directory on the Nucleus Server. |

|---|---|

| NVIDIA_NUCLEUS_DIRNVIDIA_NUCLEUS_DIR | Path to the root directory on the NVIDIA Nucleus Server. |

| ISAAC_NUCLEUS_DIRISAAC_NUCLEUS_DIR | Path to the Isaac directory on the NVIDIA Nucleus Server. |

| ISAACLAB_NUCLEUS_DIRISAACLAB_NUCLEUS_DIR | Path to the Isaac/IsaacLab directory on the NVIDIA Nucleus Server. |


**
Functions:
**


| check_file_pathcheck_file_path(path) | Checks if a file exists on the Nucleus Server or locally. |

|---|---|

| retrieve_file_pathretrieve_file_path(path[, download_dir, ...]) | Retrieves the path to a file on the Nucleus Server or locally. |

| read_fileread_file(path) | Reads a file from the Nucleus Server or locally. |

| check_usd_path_with_timeoutcheck_usd_path_with_timeout(usd_path[, ...]) | Checks whether the given USD file path is available on the NVIDIA Nucleus server. |


```python
isaaclab.utils.assets.isaaclab.utils.assets.isaaclab.utils.assets.NUCLEUS_ASSET_ROOT_DIRNUCLEUS_ASSET_ROOT_DIRNUCLEUS_ASSET_ROOT_DIR === '/persistent/isaac/asset_root/cloud''/persistent/isaac/asset_root/cloud'
```

Path to the root directory on the Nucleus Server.


```python
isaaclab.utils.assets.isaaclab.utils.assets.isaaclab.utils.assets.NVIDIA_NUCLEUS_DIRNVIDIA_NUCLEUS_DIRNVIDIA_NUCLEUS_DIR === 'carb.settings.get_settings.get/NVIDIA''carb.settings.get_settings.get/NVIDIA'
```

Path to the root directory on the NVIDIA Nucleus Server.


```python
isaaclab.utils.assets.isaaclab.utils.assets.isaaclab.utils.assets.ISAAC_NUCLEUS_DIRISAAC_NUCLEUS_DIRISAAC_NUCLEUS_DIR === 'carb.settings.get_settings.get/Isaac''carb.settings.get_settings.get/Isaac'
```

Path to the Isaac directory on the NVIDIA Nucleus Server.


```python
isaaclab.utils.assets.isaaclab.utils.assets.isaaclab.utils.assets.ISAACLAB_NUCLEUS_DIRISAACLAB_NUCLEUS_DIRISAACLAB_NUCLEUS_DIR === 'carb.settings.get_settings.get/Isaac/IsaacLab''carb.settings.get_settings.get/Isaac/IsaacLab'
```

Path to the Isaac/IsaacLab directory on the NVIDIA Nucleus Server.


```python
isaaclab.utils.assets.isaaclab.utils.assets.isaaclab.utils.assets.check_file_pathcheck_file_pathcheck_file_path((pathpathpath::: strstrstr)) → Literal[0, 1, 2]→→ Literal[0, 1, 2]LiteralLiteral[[[000,,, 111,,, 222]]][source][source][source]
```

Checks if a file exists on the Nucleus Server or locally.


**Parameters:**
 — path – The path to the file.


**Returns:**
 — The status of the file. Possible values are listed below. 0 if the file does not exist 1 if the file exists locally 2 if the file exists on the Nucleus Server


```python
isaaclab.utils.assets.isaaclab.utils.assets.isaaclab.utils.assets.retrieve_file_pathretrieve_file_pathretrieve_file_path((pathpathpath::: strstrstr, download_dirdownload_dirdownload_dir::: str | Nonestrstr ||| NoneNone === NoneNoneNone, force_downloadforce_downloadforce_download::: boolboolbool === TrueTrueTrue)) → str→→ strstrstr[source][source][source]
```

Retrieves the path to a file on the Nucleus Server or locally.


If the file exists locally, then the absolute path to the file is returned. If the file exists on the Nucleus Server, then the file is downloaded to the local machine and the absolute path to the file is returned.


**Parameters:**
 — path – The path to the file. download_dir – The directory where the file should be downloaded. Defaults to None, in which case the file is downloaded to the system’s temporary directory. force_download – Whether to force download the file from the Nucleus Server. This will overwrite the local file if it exists. Defaults to True.


**Returns:**
 — The path to the file on the local machine.


**Raises:**
 — FileNotFoundErrorFileNotFoundError – When the file not found locally or on Nucleus Server. RuntimeErrorRuntimeError – When the file cannot be copied from the Nucleus Server to the local machine. This can happen when the file already exists locally and force_download is set to False.


```python
isaaclab.utils.assets.isaaclab.utils.assets.isaaclab.utils.assets.read_fileread_fileread_file((pathpathpath::: strstrstr)) → BytesIO→→ BytesIOBytesIOBytesIO[source][source][source]
```

Reads a file from the Nucleus Server or locally.


**Parameters:**
 — path – The path to the file.


**Raises:**
 — FileNotFoundErrorFileNotFoundError – When the file not found locally or on Nucleus Server.


**Returns:**
 — The content of the file.


```python
isaaclab.utils.assets.isaaclab.utils.assets.isaaclab.utils.assets.check_usd_path_with_timeoutcheck_usd_path_with_timeoutcheck_usd_path_with_timeout((usd_pathusd_pathusd_path::: strstrstr, timeouttimeouttimeout::: floatfloatfloat === 300300300, log_intervallog_intervallog_interval::: floatfloatfloat === 303030)) → bool→→ boolboolbool[source][source][source]
```

Checks whether the given USD file path is available on the NVIDIA Nucleus server.


This function synchronously runs an asynchronous USD path availability check, logging progress periodically until it completes. The file is available on the server if the HTTP status code is 200. Otherwise, the file is not available on the server.


This is useful for checking server responsiveness before attempting to load a remote asset. It will block execution until the check completes or times out.


**Parameters:**
 — usd_path – The remote USD file path to check. timeout – Maximum time (in seconds) to wait for the server check. log_interval – Interval (in seconds) at which progress is logged.


**Returns:**
 — Whether the given USD path is available on the server.


## Buffer operations


Sub-module containing different buffers.


**
Classes:
**


| CircularBufferCircularBuffer | Circular buffer for storing a history of batched tensor data. |

|---|---|

| DelayBufferDelayBuffer | Delay buffer that allows retrieving stored data with delays. |

| TimestampedBufferTimestampedBuffer | A buffer class containing data and its timestamp. |


```python
classclassclass isaaclab.utils.buffers.isaaclab.utils.buffers.isaaclab.utils.buffers.CircularBufferCircularBufferCircularBuffer[source][source][source]
```

Bases: objectobject


Circular buffer for storing a history of batched tensor data.


This class implements a circular buffer for storing a history of batched tensor data. The buffer is initialized with a maximum length and a batch size. The data is stored in a circular fashion, and the data can be retrieved in a LIFO (Last-In-First-Out) fashion. The buffer is designed to be used in multi-environment settings, where each environment has its own data.


The shape of the appended data is expected to be (batch_size, …), where the first dimension is the batch dimension. Correspondingly, the shape of the ring buffer is (max_len, batch_size, …).


Methods:


__init____init__(max_len, batch_size, device) Initialize the circular buffer. resetreset([batch_ids]) Reset the circular buffer at the specified batch indices. appendappend(data) Append the data to the circular buffer.


Attributes:


batch_sizebatch_size The batch size of the ring buffer. devicedevice The device used for processing. max_lengthmax_length The maximum length of the ring buffer. current_lengthcurrent_length The current length of the buffer. bufferbuffer Complete circular buffer with most recent entry at the end and oldest entry at the beginning.


```python
__init____init____init__((max_lenmax_lenmax_len::: intintint, batch_sizebatch_sizebatch_size::: intintint, devicedevicedevice::: strstrstr))[source][source][source]
```

Initialize the circular buffer.


**Parameters:**
 — max_len – The maximum length of the circular buffer. The minimum allowed value is 1. batch_size – The batch dimension of the data. device – The device used for processing.


**Raises:**
 — ValueErrorValueError – If the buffer size is less than one.


```python
propertypropertyproperty batch_sizebatch_sizebatch_size::: intint
```

The batch size of the ring buffer.


```python
propertypropertyproperty devicedevicedevice::: strstr
```

The device used for processing.


```python
propertypropertyproperty max_lengthmax_lengthmax_length::: intint
```

The maximum length of the ring buffer.


```python
propertypropertyproperty current_lengthcurrent_lengthcurrent_length::: torch.Tensortorch.Tensor
```

The current length of the buffer. Shape is (batch_size,).


Since the buffer is circular, the current length is the minimum of the number of pushes and the maximum length.


```python
propertypropertyproperty bufferbufferbuffer::: torch.Tensortorch.Tensor
```

Complete circular buffer with most recent entry at the end and oldest entry at the beginning.


The shape of the buffer is (batch_size, max_length, …).


> **Note** The oldest entry is at the beginning of dimension 1.


```python
resetresetreset((batch_idsbatch_idsbatch_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Reset the circular buffer at the specified batch indices.


**Parameters:**
 — batch_ids – Elements to reset in the batch dimension. Default is None, which resets all the batch indices.


```python
appendappendappend((datadatadata::: torch.Tensortorch.Tensortorch.Tensor))[source][source][source]
```

Append the data to the circular buffer.


**Parameters:**
 — data – The data to append to the circular buffer. The first dimension should be the batch dimension. Shape is (batch_size, …).


**Raises:**
 — ValueErrorValueError – If the input data has a different batch size than the buffer.


```python
classclassclass isaaclab.utils.buffers.isaaclab.utils.buffers.isaaclab.utils.buffers.DelayBufferDelayBufferDelayBuffer[source][source][source]
```

Bases: objectobject


Delay buffer that allows retrieving stored data with delays.


This class uses a batched circular buffer to store input data. Different to a standard circular buffer, which uses the LIFO (last-in-first-out) principle to retrieve the data, the delay buffer class allows retrieving data based on the lag set by the user. For instance, if the delay set inside the buffer is 1, then the second last entry from the stream is retrieved. If it is 2, then the third last entry and so on.


The class supports storing a batched tensor data. This means that the shape of the appended data is expected to be (batch_size, …), where the first dimension is the batch dimension. Correspondingly, the delay can be set separately for each batch index. If the requested delay is larger than the current length of the underlying buffer, the most recent entry is returned.


> **Note** By default, the delay buffer has no delay, meaning that the data is returned as is.


Methods:


__init____init__(history_length, batch_size, device) Initialize the delay buffer. set_time_lagset_time_lag(time_lag[, batch_ids]) Sets the time lag for the delay buffer across the provided batch indices. resetreset([batch_ids]) Reset the data in the delay buffer at the specified batch indices. computecompute(data) Append the input data to the buffer and returns a stale version of the data based on time lag delay.


Attributes:


batch_sizebatch_size The batch size of the ring buffer. devicedevice The device used for processing. history_lengthhistory_length The history length of the delay buffer. min_time_lagmin_time_lag Minimum amount of time steps that can be delayed. max_time_lagmax_time_lag Maximum amount of time steps that can be delayed. time_lagstime_lags The time lag across each batch index.


```python
__init____init____init__((history_lengthhistory_lengthhistory_length::: intintint, batch_sizebatch_sizebatch_size::: intintint, devicedevicedevice::: strstrstr))[source][source][source]
```

Initialize the delay buffer.


**Parameters:**
 — history_length – The history of the buffer, i.e., the number of time steps in the past that the data will be buffered. It is recommended to set this value equal to the maximum time-step lag that is expected. The minimum acceptable value is zero, which means only the latest data is stored. batch_size – The batch dimension of the data. device – The device used for processing.


```python
propertypropertyproperty batch_sizebatch_sizebatch_size::: intint
```

The batch size of the ring buffer.


```python
propertypropertyproperty devicedevicedevice::: strstr
```

The device used for processing.


```python
propertypropertyproperty history_lengthhistory_lengthhistory_length::: intint
```

The history length of the delay buffer.


If zero, only the latest data is stored. If one, the latest and the previous data are stored, and so on.


```python
propertypropertyproperty min_time_lagmin_time_lagmin_time_lag::: intint
```

Minimum amount of time steps that can be delayed.


This value cannot be negative or larger than max_time_lagmax_time_lag.


```python
propertypropertyproperty max_time_lagmax_time_lagmax_time_lag::: intint
```

Maximum amount of time steps that can be delayed.


This value cannot be greater than history_lengthhistory_length.


```python
propertypropertyproperty time_lagstime_lagstime_lags::: torch.Tensortorch.Tensor
```

The time lag across each batch index.


The shape of the tensor is (batch_size, ). The value at each index represents the delay for that index. This value is used to retrieve the data from the buffer.


```python
set_time_lagset_time_lagset_time_lag((time_lagtime_lagtime_lag::: int | torch.Tensorintint ||| torch.Tensortorch.Tensor, batch_idsbatch_idsbatch_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Sets the time lag for the delay buffer across the provided batch indices.


**Parameters:**
 — time_lag – The desired delay for the buffer. If an integer is provided, the same delay is set for the provided batch indices. If a tensor is provided, the delay is set for each batch index separately. The shape of the tensor should be (len(batch_ids),). batch_ids – The batch indices for which the time lag is set. Default is None, which sets the time lag for all batch indices.


**Raises:**
 — TypeErrorTypeError – If the type of the time_lag is not int or integer tensor. ValueErrorValueError – If the minimum time lag is negative or the maximum time lag is larger than the history length.


```python
resetresetreset((batch_idsbatch_idsbatch_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Reset the data in the delay buffer at the specified batch indices.


**Parameters:**
 — batch_ids – Elements to reset in the batch dimension. Default is None, which resets all the batch indices.


```python
computecomputecompute((datadatadata::: torch.Tensortorch.Tensortorch.Tensor)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Append the input data to the buffer and returns a stale version of the data based on time lag delay.


If the requested delay is larger than the number of buffered data points since the last reset, the function returns the latest data. For instance, if the delay is set to 2 and only one data point is stored in the buffer, the function will return the latest data. If the delay is set to 2 and three data points are stored, the function will return the first data point.


**Parameters:**
 — data – The input data. Shape is (batch_size, …).


**Returns:**
 — The delayed version of the data from the stored buffer. Shape is (batch_size, …).


```python
classclassclass isaaclab.utils.buffers.isaaclab.utils.buffers.isaaclab.utils.buffers.TimestampedBufferTimestampedBufferTimestampedBuffer[source][source][source]
```

Bases: objectobject


A buffer class containing data and its timestamp.


This class is a simple data container that stores a tensor and its timestamp. The timestamp is used to track the last update of the buffer. The timestamp is set to -1.0 by default, indicating that the buffer has not been updated yet. The timestamp should be updated whenever the data in the buffer is updated. This way the buffer can be used to check whether the data is outdated and needs to be refreshed.


The buffer is useful for creating lazy buffers that only update the data when it is outdated. This can be useful when the data is expensive to compute or retrieve. For example usage, refer to the data classes in the isaaclab.assetsisaaclab.assets module.


Attributes:


datadata The data stored in the buffer. timestamptimestamp Timestamp at the last update of the buffer.


Methods:


__init____init__([data, timestamp])


```python
datadatadata::: torch.Tensortorch.Tensor === NoneNone
```

The data stored in the buffer. Default is None, indicating that the buffer is empty.


```python
__init____init____init__((datadatadata::: torch.Tensortorch.Tensortorch.Tensor === NoneNoneNone, timestamptimestamptimestamp::: floatfloatfloat === -1.0-1.0-1.0)) → None→→ NoneNoneNone
```


```python
timestamptimestamptimestamp::: floatfloat === -1.0-1.0
```

Timestamp at the last update of the buffer. Default is -1.0, indicating that the buffer has not been updated.


## Datasets operations


Submodule for datasets classes and methods.


## Dictionary operations


Sub-module for utilities for working with dictionaries.


**
Functions:
**


| class_to_dictclass_to_dict(obj) | Convert an object into dictionary recursively. |

|---|---|

| update_class_from_dictupdate_class_from_dict(obj, data[, _ns]) | Reads a dictionary and sets object variables recursively. |

| dict_to_md5_hashdict_to_md5_hash(data) | Convert a dictionary into a hashable key using MD5 hash. |

| convert_dict_to_backendconvert_dict_to_backend(data[, backend, ...]) | Convert all arrays or tensors in a dictionary to a given backend. |

| update_dictupdate_dict(orig_dict, new_dict) | Updates existing dictionary with values from a new dictionary. |

| replace_slices_with_stringsreplace_slices_with_strings(data) | Replace slice objects with their string representations in a dictionary. |

| replace_strings_with_slicesreplace_strings_with_slices(data) | Replace string representations of slices with slice objects in a dictionary. |

| print_dictprint_dict(val[, nesting, start]) | Outputs a nested dictionary. |


```python
isaaclab.utils.dict.isaaclab.utils.dict.isaaclab.utils.dict.class_to_dictclass_to_dictclass_to_dict((objobjobj::: objectobjectobject)) → dict[str, Any]→→ dict[str, Any]dictdict[[[strstr,,, AnyAny]]][source][source][source]
```

Convert an object into dictionary recursively.


> **Note** Ignores all names starting with “__” (i.e. built-in methods).


**Parameters:**
 — obj – An instance of a class to convert.


**Raises:**
 — ValueErrorValueError – When input argument is not an object.


**Returns:**
 — Converted dictionary mapping.


```python
isaaclab.utils.dict.isaaclab.utils.dict.isaaclab.utils.dict.update_class_from_dictupdate_class_from_dictupdate_class_from_dict((objobjobj, datadatadata::: dict[str, Any]dictdict[[[strstr,,, AnyAny]]], _ns_ns_ns::: strstrstr === '''''')) → None→→ NoneNoneNone[source][source][source]
```

Reads a dictionary and sets object variables recursively.


This function performs in-place update of the class member attributes.


**Parameters:**
 — obj – An instance of a class to update. data – Input dictionary to update from. _ns – Namespace of the current object. This is useful for nested configuration classes or dictionaries. Defaults to “”.


**Raises:**
 — TypeErrorTypeError – When input is not a dictionary. ValueErrorValueError – When dictionary has a value that does not match default config type. KeyErrorKeyError – When dictionary has a key that does not exist in the default config type.


```python
isaaclab.utils.dict.isaaclab.utils.dict.isaaclab.utils.dict.dict_to_md5_hashdict_to_md5_hashdict_to_md5_hash((datadatadata::: objectobjectobject)) → str→→ strstrstr[source][source][source]
```

Convert a dictionary into a hashable key using MD5 hash.


**Parameters:**
 — data – Input dictionary or configuration object to convert.


**Returns:**
 — A string object of double length containing only hexadecimal digits.


```python
isaaclab.utils.dict.isaaclab.utils.dict.isaaclab.utils.dict.convert_dict_to_backendconvert_dict_to_backendconvert_dict_to_backend((datadatadata::: dictdictdict, backendbackendbackend::: strstrstr === 'numpy''numpy''numpy', array_typesarray_typesarray_types::: Iterable[str]IterableIterable[[[strstr]]] === ('numpy', 'torch', 'warp')('numpy',('numpy', 'torch','torch', 'warp')'warp'))) → dict→→ dictdictdict[source][source][source]
```

Convert all arrays or tensors in a dictionary to a given backend.


This function iterates over the dictionary, converts all arrays or tensors with the given types to the desired backend, and stores them in a new dictionary. It also works with nested dictionaries.


Currently supported backends are “numpy”, “torch”, and “warp”.


> **Note** This function only converts arrays or tensors. Other types of data are left unchanged. Mutable types (e.g. lists) are referenced by the new dictionary, so they are not copied.


**Parameters:**
 — data – An input dict containing array or tensor data as values. backend – The backend (“numpy”, “torch”, “warp”) to which arrays in this dict should be converted. Defaults to “numpy”. array_types – A list containing the types of arrays that should be converted to the desired backend. Defaults to (“numpy”, “torch”, “warp”).


**Raises:**
 — ValueErrorValueError – If the specified backend or array_types are unknown, i.e. not in the list of supported backends (“numpy”, “torch”, “warp”).


**Returns:**
 — The updated dict with the data converted to the desired backend.


```python
isaaclab.utils.dict.isaaclab.utils.dict.isaaclab.utils.dict.update_dictupdate_dictupdate_dict((orig_dictorig_dictorig_dict::: dictdictdict, new_dictnew_dictnew_dict::: MappingMappingMapping)) → dict→→ dictdictdict[source][source][source]
```

Updates existing dictionary with values from a new dictionary.


This function mimics the dict.update() function. However, it works for nested dictionaries as well.


**Parameters:**
 — orig_dict – The original dictionary to insert items to. new_dict – The new dictionary to insert items from.


**Returns:**
 — The updated dictionary.


```python
isaaclab.utils.dict.isaaclab.utils.dict.isaaclab.utils.dict.replace_slices_with_stringsreplace_slices_with_stringsreplace_slices_with_strings((datadatadata::: dictdictdict)) → dict→→ dictdictdict[source][source][source]
```

Replace slice objects with their string representations in a dictionary.


**Parameters:**
 — data – The dictionary to process.


**Returns:**
 — The dictionary with slice objects replaced by their string representations.


```python
isaaclab.utils.dict.isaaclab.utils.dict.isaaclab.utils.dict.replace_strings_with_slicesreplace_strings_with_slicesreplace_strings_with_slices((datadatadata::: dictdictdict)) → dict→→ dictdictdict[source][source][source]
```

Replace string representations of slices with slice objects in a dictionary.


**Parameters:**
 — data – The dictionary to process.


**Returns:**
 — The dictionary with string representations of slices replaced by slice objects.


```python
isaaclab.utils.dict.isaaclab.utils.dict.isaaclab.utils.dict.print_dictprint_dictprint_dict((valvalval, nestingnestingnesting::: intintint === -4-4-4, startstartstart::: boolboolbool === TrueTrueTrue))[source][source][source]
```

Outputs a nested dictionary.


## Interpolation operations


Submodule for different interpolation methods.


**
Classes:
**


| LinearInterpolationLinearInterpolation | Linearly interpolates a sampled scalar function for arbitrary query points. |

|---|---|


```python
classclassclass isaaclab.utils.interpolation.isaaclab.utils.interpolation.isaaclab.utils.interpolation.LinearInterpolationLinearInterpolationLinearInterpolation[source][source][source]
```

Bases: objectobject


Linearly interpolates a sampled scalar function for arbitrary query points.


This class implements a linear interpolation for a scalar function. The function maps from real values, x, to real values, y. It expects a set of samples from the function’s domain, x, and the corresponding values, y. The class allows querying the function’s values at any arbitrary point.


The interpolation is done by finding the two closest points in x to the query point and then linearly interpolating between the corresponding y values. For the query points that are outside the input points, the class does a zero-order-hold extrapolation based on the boundary values. This means that the class returns the value of the closest point in x.


Methods:


__init____init__(x, y, device) Initializes the linear interpolation. computecompute(q) Calculates a linearly interpolated values for the query points.


```python
__init____init____init__((xxx::: torch.Tensortorch.Tensortorch.Tensor, yyy::: torch.Tensortorch.Tensortorch.Tensor, devicedevicedevice::: strstrstr))[source][source][source]
```

Initializes the linear interpolation.


The scalar function maps from real values, x, to real values, y. The input to the class is a set of samples from the function’s domain, x, and the corresponding values, y.


> **Note** The input tensor x should be sorted in ascending order.


**Parameters:**
 — x – An vector of samples from the function’s domain. The values should be sorted in ascending order. Shape is (num_samples,) y – The function’s values associated to the input x. Shape is (num_samples,) device – The device used for processing.


**Raises:**
 — ValueErrorValueError – If the input tensors are empty or have different sizes. ValueErrorValueError – If the input tensor x is not sorted in ascending order.


```python
computecomputecompute((qqq::: torch.Tensortorch.Tensortorch.Tensor)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Calculates a linearly interpolated values for the query points.


**Parameters:**
 — q – The query points. It can have any arbitrary shape.


**Returns:**
 — The interpolated values at query points. It has the same shape as the input tensor.


## Logger operations


Sub-module with logging utilities.


To use the logger, you can use the
[logging.getLogger()](https://docs.python.org/3/library/logging.html#logging.getLogger)
 function.


Example


```python
>>> import logging
>>>
>>> # define logger for the current module (enables fine-control)
>>> logger = logging.getLogger(__name__)
>>>
>>> # log messages
>>> logger.info("This is an info message")
>>> logger.warning("This is a warning message")
>>> logger.error("This is an error message")
>>> logger.critical("This is a critical message")
>>> logger.debug("This is a debug message")

```


**
Functions:
**


| configure_loggingconfigure_logging([logging_level, ...]) | Setup the logger with a colored formatter and a rate limit filter. |

|---|---|


**
Classes:
**


| ColoredFormatterColoredFormatter | Colored formatter for logging. |

|---|---|

| RateLimitFilterRateLimitFilter | Custom rate-limited warning filter. |


```python
isaaclab.utils.logger.isaaclab.utils.logger.isaaclab.utils.logger.configure_loggingconfigure_loggingconfigure_logging((logging_levellogging_levellogging_level::: Literal['DEBUG', 'INFO', 'WARNING', 'ERROR', 'CRITICAL']LiteralLiteral[[['DEBUG''DEBUG''DEBUG',,, 'INFO''INFO''INFO',,, 'WARNING''WARNING''WARNING',,, 'ERROR''ERROR''ERROR',,, 'CRITICAL''CRITICAL''CRITICAL']]] === 'WARNING''WARNING''WARNING', save_logs_to_filesave_logs_to_filesave_logs_to_file::: boolboolbool === TrueTrueTrue, log_dirlog_dirlog_dir::: str | Nonestrstr ||| NoneNone === NoneNoneNone)) → Logger→→ LoggerLoggerLogger[source][source][source]
```

Setup the logger with a colored formatter and a rate limit filter.


This function defines the default logger for IsaacLab. It adds a stream handler with a colored formatter and a rate limit filter. If save_logs_to_file is True, it also adds a file handler to save the logs to a file. The log directory can be specified using log_dir. If not provided, the logs will be saved to the temp directory with the sub-directory “isaaclab/logs”.


The log file name is formatted as “isaaclab_{datetime.now().strftime(‘%Y-%m-%d_%H-%M-%S’)}.log”. The log record format is “%(asctime)s [%(filename)s:%(lineno)d] %(levelname)s: %(message)s”. The date format is “%Y-%m-%d %H:%M:%S”.


**Parameters:**
 — logging_level – The logging level. save_logs_to_file – Whether to save the logs to a file. log_dir – The directory to save the logs to. Default is None, in which case the logs will be saved to the temp directory with the sub-directory “isaaclab/logs”.


**Returns:**
 — The root logger.


```python
classclassclass isaaclab.utils.logger.isaaclab.utils.logger.isaaclab.utils.logger.ColoredFormatterColoredFormatterColoredFormatter[source][source][source]
```

Bases: FormatterFormatter


Colored formatter for logging.


This formatter colors the log messages based on the log level.


Attributes:


COLORSCOLORS Colors for different log levels. RESETRESET Reset color.


Methods:


formatformat(record) Format the log record.


```python
COLORSCOLORSCOLORS === {'CRITICAL':{'CRITICAL': '\x1b[1;31m','\x1b[1;31m', 'DEBUG':'DEBUG': '\x1b[0m','\x1b[0m', 'ERROR':'ERROR': '\x1b[31m','\x1b[31m', 'INFO':'INFO': '\x1b[0m','\x1b[0m', 'WARNING':'WARNING': '\x1b[33m'}'\x1b[33m'}
```

Colors for different log levels.


```python
RESETRESETRESET === '\x1b[0m''\x1b[0m'
```

Reset color.


```python
formatformatformat((recordrecordrecord::: LogRecordLogRecordLogRecord)) → str→→ strstrstr[source][source][source]
```

Format the log record.


**Parameters:**
 — record – The log record to format.


**Returns:**
 — The formatted log record.


```python
classclassclass isaaclab.utils.logger.isaaclab.utils.logger.isaaclab.utils.logger.RateLimitFilterRateLimitFilterRateLimitFilter[source][source][source]
```

Bases: FilterFilter


Custom rate-limited warning filter.


This filter allows warning-level messages only once every few seconds per message. This is useful to avoid flooding the log with the same message multiple times.


Methods:


__init____init__([interval_seconds]) Initialize the rate limit filter. filterfilter(record) Allow warning-level messages only once every few seconds per message.


```python
__init____init____init__((interval_secondsinterval_secondsinterval_seconds::: intintint === 555))[source][source][source]
```

Initialize the rate limit filter.


**Parameters:**
 — interval_seconds – The interval in seconds to limit the warnings. Defaults to 5 seconds.


```python
filterfilterfilter((recordrecordrecord::: LogRecordLogRecordLogRecord)) → bool→→ boolboolbool[source][source][source]
```

Allow warning-level messages only once every few seconds per message.


**Parameters:**
 — record – The log record to filter.


**Returns:**
 — True if the message should be logged, False otherwise.


## Math operations


Sub-module containing utilities for various math operations.


**
Functions:
**


| scale_transformscale_transform | Normalizes a given input tensor to a range of [-1, 1]. |

|---|---|

| unscale_transformunscale_transform | De-normalizes a given input tensor from range of [-1, 1] to (lower, upper). |

| saturatesaturate | Clamps a given input tensor to (lower, upper). |

| normalizenormalize | Normalizes a given input tensor to unit length. |

| wrap_to_piwrap_to_pi | Wraps input angles (in radians) to the range \([-\pi, \pi]\). |

| copysigncopysign | Create a new floating-point tensor with the magnitude of input and the sign of other, element-wise. |

| quat_uniquequat_unique | Convert a unit quaternion to a standard form where the real part is non-negative. |

| matrix_from_quatmatrix_from_quat | Convert rotations given as quaternions to rotation matrices. |

| convert_quatconvert_quat(quat[, to]) | Converts quaternion from one convention to another. |

| quat_conjugatequat_conjugate | Computes the conjugate of a quaternion. |

| quat_invquat_inv | Computes the inverse of a quaternion. |

| quat_from_euler_xyzquat_from_euler_xyz | Convert rotations given as Euler angles in radians to Quaternions. |

| quat_from_matrixquat_from_matrix | Convert rotations given as rotation matrices to quaternions. |

| matrix_from_eulermatrix_from_euler(euler_angles, convention) | Convert rotations given as Euler angles (intrinsic) in radians to rotation matrices. |

| euler_xyz_from_quateuler_xyz_from_quat | Convert rotations given as quaternions to Euler angles in radians. |

| axis_angle_from_quataxis_angle_from_quat | Convert rotations given as quaternions to axis/angle. |

| quat_from_angle_axisquat_from_angle_axis | Convert rotations given as angle-axis to quaternions. |

| quat_mulquat_mul | Multiply two quaternions together. |

| yaw_quatyaw_quat | Extract the yaw component of a quaternion. |

| quat_box_minusquat_box_minus | The box-minus operator (quaternion difference) between two quaternions. |

| quat_box_plusquat_box_plus | The box-plus operator (quaternion update) to apply an increment to a quaternion. |

| quat_applyquat_apply | Apply a quaternion rotation to a vector. |

| quat_apply_inversequat_apply_inverse | Apply an inverse quaternion rotation to a vector. |

| quat_apply_yawquat_apply_yaw | Rotate a vector only around the yaw-direction. |

| quat_rotatequat_rotate(q, v) | Rotate a vector by a quaternion along the last dimension of q and v. |

| quat_rotate_inversequat_rotate_inverse(q, v) | Rotate a vector by the inverse of a quaternion along the last dimension of q and v. |

| quat_error_magnitudequat_error_magnitude | Computes the rotation difference between two quaternions. |

| skew_symmetric_matrixskew_symmetric_matrix | Computes the skew-symmetric matrix of a vector. |

| is_identity_poseis_identity_pose(pos, rot) | Checks if input poses are identity transforms. |

| combine_frame_transformscombine_frame_transforms | Combine transformations between two reference frames into a stationary frame. |

| rigid_body_twist_transformrigid_body_twist_transform(v0, w0, t01, q01) | Transform the linear and angular velocity of a rigid body between reference frames. |

| subtract_frame_transformssubtract_frame_transforms(t01, q01[, t02, q02]) | Subtract transformations between two reference frames into a stationary frame. |

| compute_pose_errorcompute_pose_error(t01, q01, t02, q02[, ...]) | Compute the position and orientation error between source and target frames. |

| apply_delta_poseapply_delta_pose | Applies delta pose transformation on source pose. |

| transform_pointstransform_points(points[, pos, quat]) | Transform input points in a given frame to a target frame. |

| orthogonalize_perspective_depthorthogonalize_perspective_depth | Converts perspective depth image to orthogonal depth image. |

| unproject_depthunproject_depth | Un-project depth image into a pointcloud. |

| project_pointsproject_points | Projects 3D points into 2D image plane. |

| default_orientationdefault_orientation | Returns identity rotation transform. |

| random_orientationrandom_orientation | Returns sampled rotation in 3D as quaternion. |

| random_yaw_orientationrandom_yaw_orientation | Returns sampled rotation around z-axis. |

| sample_trianglesample_triangle(lower, upper, size, device) | Randomly samples tensor from a triangular distribution. |

| sample_uniformsample_uniform(lower, upper, size, device) | Sample uniformly within a range. |

| sample_log_uniformsample_log_uniform(lower, upper, size, device) | Sample using log-uniform distribution within a range. |

| sample_gaussiansample_gaussian(mean, std, size, device) | Sample using gaussian distribution. |

| sample_cylindersample_cylinder(radius, h_range, size, device) | Sample 3D points uniformly on a cylinder's surface. |

| convert_camera_frame_orientation_conventionconvert_camera_frame_orientation_convention(...) | Converts a quaternion representing a rotation from one convention to another. |

| create_rotation_matrix_from_viewcreate_rotation_matrix_from_view(eyes, targets) | Compute the rotation matrix from world to view coordinates. |

| make_posemake_pose(pos, rot) | Creates transformation matrices from positions and rotation matrices. |

| unmake_poseunmake_pose(pose) | Splits transformation matrices into positions and rotation matrices. |

| pose_invpose_inv(pose) | Computes the inverse of transformation matrices. |

| pose_in_A_to_pose_in_Bpose_in_A_to_pose_in_B(pose_in_A, pose_A_in_B) | Converts poses from one coordinate frame to another. |

| quat_slerpquat_slerp(q1, q2, tau) | Performs spherical linear interpolation (SLERP) between two quaternions. |

| interpolate_rotationsinterpolate_rotations(R1, R2, num_steps[, ...]) | Interpolates between two rotation matrices. |

| interpolate_posesinterpolate_poses(pose_1, pose_2[, ...]) | Performs linear interpolation between two poses. |

| transform_poses_from_frame_A_to_frame_Btransform_poses_from_frame_A_to_frame_B(...) | Transforms poses from one coordinate frame to another preserving relative poses. |

| generate_random_rotationgenerate_random_rotation([rot_boundary]) | Generates a random rotation matrix using Euler angles. |

| generate_random_translationgenerate_random_translation([pos_boundary]) | Generates a random translation vector. |

| generate_random_transformation_matrixgenerate_random_transformation_matrix([...]) | Generates a random transformation matrix combining rotation and translation. |


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.loggerloggerlogger === <Logger<Logger isaaclab.utils.mathisaaclab.utils.math (WARNING)>(WARNING)>
```

General


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.scale_transformscale_transformscale_transform((xxx::: torch.Tensortorch.Tensortorch.Tensor, lowerlowerlower::: torch.Tensortorch.Tensortorch.Tensor, upperupperupper::: torch.Tensortorch.Tensortorch.Tensor)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor
```

Normalizes a given input tensor to a range of [-1, 1].


> **Note** It uses pytorch broadcasting functionality to deal with batched input.


**Parameters:**
 — x – Input tensor of shape (N, dims). lower – The minimum value of the tensor. Shape is (N, dims) or (dims,). upper – The maximum value of the tensor. Shape is (N, dims) or (dims,).


**Returns:**
 — Normalized transform of the tensor. Shape is (N, dims).


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.unscale_transformunscale_transformunscale_transform((xxx::: torch.Tensortorch.Tensortorch.Tensor, lowerlowerlower::: torch.Tensortorch.Tensortorch.Tensor, upperupperupper::: torch.Tensortorch.Tensortorch.Tensor)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor
```

De-normalizes a given input tensor from range of [-1, 1] to (lower, upper).


> **Note** It uses pytorch broadcasting functionality to deal with batched input.


**Parameters:**
 — x – Input tensor of shape (N, dims). lower – The minimum value of the tensor. Shape is (N, dims) or (dims,). upper – The maximum value of the tensor. Shape is (N, dims) or (dims,).


**Returns:**
 — De-normalized transform of the tensor. Shape is (N, dims).


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.saturatesaturatesaturate((xxx::: torch.Tensortorch.Tensortorch.Tensor, lowerlowerlower::: torch.Tensortorch.Tensortorch.Tensor, upperupperupper::: torch.Tensortorch.Tensortorch.Tensor)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor
```

Clamps a given input tensor to (lower, upper).


It uses pytorch broadcasting functionality to deal with batched input.


**Parameters:**
 — x – Input tensor of shape (N, dims). lower – The minimum value of the tensor. Shape is (N, dims) or (dims,). upper – The maximum value of the tensor. Shape is (N, dims) or (dims,).


**Returns:**
 — Clamped transform of the tensor. Shape is (N, dims).


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.normalizenormalizenormalize((xxx::: torch.Tensortorch.Tensortorch.Tensor, epsepseps::: floatfloatfloat === 1e-091e-091e-09)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor
```

Normalizes a given input tensor to unit length.


**Parameters:**
 — x – Input tensor of shape (N, dims). eps – A small value to avoid division by zero. Defaults to 1e-9.


**Returns:**
 — Normalized tensor of shape (N, dims).


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.wrap_to_piwrap_to_piwrap_to_pi((anglesanglesangles::: torch.Tensortorch.Tensortorch.Tensor)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor
```

Wraps input angles (in radians) to the range \([-\pi, \pi]\).


This function wraps angles in radians to the range \([-\pi, \pi]\), such that \(\pi\) maps to \(\pi\), and \(-\pi\) maps to \(-\pi\). In general, odd positive multiples of \(\pi\) are mapped to \(\pi\), and odd negative multiples of \(\pi\) are mapped to \(-\pi\).


The function behaves similar to MATLAB’s wrapToPiwrapToPi function.


**Parameters:**
 — angles – Input angles of any shape.


**Returns:**
 — Angles in the range \([-\pi, \pi]\).


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.copysigncopysigncopysign((magmagmag::: floatfloatfloat, otherotherother::: torch.Tensortorch.Tensortorch.Tensor)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor
```

Create a new floating-point tensor with the magnitude of input and the sign of other, element-wise.


> **Note** The implementation follows from torch.copysign. The function allows a scalar magnitude.


**Parameters:**
 — mag – The magnitude scalar. other – The tensor containing values whose signbits are applied to magnitude.


**Returns:**
 — The output tensor.


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.quat_uniquequat_uniquequat_unique((qqq::: torch.Tensortorch.Tensortorch.Tensor)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor
```

Convert a unit quaternion to a standard form where the real part is non-negative.


Quaternion representations have a singularity since q and -q represent the same rotation. This function ensures the real part of the quaternion is non-negative.


**Parameters:**
 — q – The quaternion orientation in (w, x, y, z). Shape is (…, 4).


**Returns:**
 — Standardized quaternions. Shape is (…, 4).


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.matrix_from_quatmatrix_from_quatmatrix_from_quat((quaternionsquaternionsquaternions::: torch.Tensortorch.Tensortorch.Tensor)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor
```

Convert rotations given as quaternions to rotation matrices.


**Parameters:**
 — quaternions – The quaternion orientation in (w, x, y, z). Shape is (…, 4).


**Returns:**
 — Rotation matrices. The shape is (…, 3, 3).


```python
Reference:
```

facebookresearch/pytorch3dfacebookresearch/pytorch3d


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.convert_quatconvert_quatconvert_quat((quatquatquat::: torch.Tensor | np.ndarraytorch.Tensortorch.Tensor ||| np.ndarraynp.ndarray, tototo::: Literal['xyzw', 'wxyz']LiteralLiteral[[['xyzw''xyzw''xyzw',,, 'wxyz''wxyz''wxyz']]] === 'xyzw''xyzw''xyzw')) → torch.Tensor | np.ndarray→→ torch.Tensor | np.ndarraytorch.Tensortorch.Tensor ||| np.ndarraynp.ndarray[source][source][source]
```

Converts quaternion from one convention to another.


The convention to convert TO is specified as an optional argument. If to == ‘xyzw’, then the input is in ‘wxyz’ format, and vice-versa.


**Parameters:**
 — quat – The quaternion of shape (…, 4). to – Convention to convert quaternion to.. Defaults to “xyzw”.


**Returns:**
 — The converted quaternion in specified convention.


**Raises:**
 — ValueErrorValueError – Invalid input argument to, i.e. not “xyzw” or “wxyz”. ValueErrorValueError – Invalid shape of input quat, i.e. not (…, 4,).


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.quat_conjugatequat_conjugatequat_conjugate((qqq::: torch.Tensortorch.Tensortorch.Tensor)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor
```

Computes the conjugate of a quaternion.


**Parameters:**
 — q – The quaternion orientation in (w, x, y, z). Shape is (…, 4).


**Returns:**
 — The conjugate quaternion in (w, x, y, z). Shape is (…, 4).


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.quat_invquat_invquat_inv((qqq::: torch.Tensortorch.Tensortorch.Tensor, epsepseps::: floatfloatfloat === 1e-091e-091e-09)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor
```

Computes the inverse of a quaternion.


**Parameters:**
 — q – The quaternion orientation in (w, x, y, z). Shape is (N, 4). eps – A small value to avoid division by zero. Defaults to 1e-9.


**Returns:**
 — The inverse quaternion in (w, x, y, z). Shape is (N, 4).


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.quat_from_euler_xyzquat_from_euler_xyzquat_from_euler_xyz((rollrollroll::: torch.Tensortorch.Tensortorch.Tensor, pitchpitchpitch::: torch.Tensortorch.Tensortorch.Tensor, yawyawyaw::: torch.Tensortorch.Tensortorch.Tensor)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor
```

Convert rotations given as Euler angles in radians to Quaternions.


> **Note** The euler angles are assumed in XYZ convention.


**Parameters:**
 — roll – Rotation around x-axis (in radians). Shape is (N,). pitch – Rotation around y-axis (in radians). Shape is (N,). yaw – Rotation around z-axis (in radians). Shape is (N,).


**Returns:**
 — The quaternion in (w, x, y, z). Shape is (N, 4).


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.quat_from_matrixquat_from_matrixquat_from_matrix((matrixmatrixmatrix::: torch.Tensortorch.Tensortorch.Tensor)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor
```

Convert rotations given as rotation matrices to quaternions.


**Parameters:**
 — matrix – The rotation matrices. Shape is (…, 3, 3).


**Returns:**
 — The quaternion in (w, x, y, z). Shape is (…, 4).


```python
Reference:
```

facebookresearch/pytorch3dfacebookresearch/pytorch3d


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.matrix_from_eulermatrix_from_eulermatrix_from_euler((euler_angleseuler_angleseuler_angles::: torch.Tensortorch.Tensortorch.Tensor, conventionconventionconvention::: strstrstr)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Convert rotations given as Euler angles (intrinsic) in radians to rotation matrices.


**Parameters:**
 — euler_angles – Euler angles in radians. Shape is (…, 3). convention – Convention string of three uppercase letters from {“X”, “Y”, and “Z”}. For example, “XYZ” means that the rotations should be applied first about x, then y, then z.


**Returns:**
 — Rotation matrices. Shape is (…, 3, 3).


```python
Reference:
```

facebookresearch/pytorch3dfacebookresearch/pytorch3d


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.euler_xyz_from_quateuler_xyz_from_quateuler_xyz_from_quat((quatquatquat::: torch.Tensortorch.Tensortorch.Tensor, wrap_to_2piwrap_to_2piwrap_to_2pi::: boolboolbool === FalseFalseFalse)) → tuple[torch.Tensor, torch.Tensor, torch.Tensor]→→ tuple[torch.Tensor, torch.Tensor, torch.Tensor]tupletuple[[[torch.Tensortorch.Tensor,,, torch.Tensortorch.Tensor,,, torch.Tensortorch.Tensor]]]
```

Convert rotations given as quaternions to Euler angles in radians.


> **Note** The euler angles are assumed in XYZ extrinsic convention.


**Parameters:**
 — quat – The quaternion orientation in (w, x, y, z). Shape is (N, 4). wrap_to_2pi (boolbool) – Whether to wrap output Euler angles into [0, 2π). If False, angles are returned in the default range (−π, π]. Defaults to False.


**Returns:**
 — A tuple containing roll-pitch-yaw. Each element is a tensor of shape (N,).


```python
Reference:
```

https://en.wikipedia.org/wiki/Conversion_between_quaternions_and_Euler_angleshttps://en.wikipedia.org/wiki/Conversion_between_quaternions_and_Euler_angles


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.axis_angle_from_quataxis_angle_from_quataxis_angle_from_quat((quatquatquat::: torch.Tensortorch.Tensortorch.Tensor, epsepseps::: floatfloatfloat === 1e-061e-061e-06)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor
```

Convert rotations given as quaternions to axis/angle.


**Parameters:**
 — quat – The quaternion orientation in (w, x, y, z). Shape is (…, 4). eps – The tolerance for Taylor approximation. Defaults to 1.0e-6.


**Returns:**
 — Rotations given as a vector in axis angle form. Shape is (…, 3). The vector’s magnitude is the angle turned anti-clockwise in radians around the vector’s direction.


```python
Reference:
```

facebookresearch/pytorch3dfacebookresearch/pytorch3d


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.quat_from_angle_axisquat_from_angle_axisquat_from_angle_axis((angleangleangle::: torch.Tensortorch.Tensortorch.Tensor, axisaxisaxis::: torch.Tensortorch.Tensortorch.Tensor)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor
```

Convert rotations given as angle-axis to quaternions.


**Parameters:**
 — angle – The angle turned anti-clockwise in radians around the vector’s direction. Shape is (N,). axis – The axis of rotation. Shape is (N, 3).


**Returns:**
 — The quaternion in (w, x, y, z). Shape is (N, 4).


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.quat_mulquat_mulquat_mul((q1q1q1::: torch.Tensortorch.Tensortorch.Tensor, q2q2q2::: torch.Tensortorch.Tensortorch.Tensor)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor
```

Multiply two quaternions together.


**Parameters:**
 — q1 – The first quaternion in (w, x, y, z). Shape is (…, 4). q2 – The second quaternion in (w, x, y, z). Shape is (…, 4).


**Returns:**
 — The product of the two quaternions in (w, x, y, z). Shape is (…, 4).


**Raises:**
 — ValueErrorValueError – Input shapes of q1 and q2 are not matching.


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.yaw_quatyaw_quatyaw_quat((quatquatquat::: torch.Tensortorch.Tensortorch.Tensor)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor
```

Extract the yaw component of a quaternion.


**Parameters:**
 — quat – The orientation in (w, x, y, z). Shape is (…, 4)


**Returns:**
 — A quaternion with only yaw component.


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.quat_box_minusquat_box_minusquat_box_minus((q1q1q1::: torch.Tensortorch.Tensortorch.Tensor, q2q2q2::: torch.Tensortorch.Tensortorch.Tensor)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor
```

The box-minus operator (quaternion difference) between two quaternions.


**Parameters:**
 — q1 – The first quaternion in (w, x, y, z). Shape is (N, 4). q2 – The second quaternion in (w, x, y, z). Shape is (N, 4).


**Returns:**
 — The difference between the two quaternions. Shape is (N, 3).


```python
Reference:
```

ANYbotics/kindrANYbotics/kindr


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.quat_box_plusquat_box_plusquat_box_plus((qqq::: torch.Tensortorch.Tensortorch.Tensor, deltadeltadelta::: torch.Tensortorch.Tensortorch.Tensor, epsepseps::: floatfloatfloat === 1e-061e-061e-06)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor
```

The box-plus operator (quaternion update) to apply an increment to a quaternion.


**Parameters:**
 — q – The initial quaternion in (w, x, y, z). Shape is (N, 4). delta – The axis-angle perturbation. Shape is (N, 3). eps: A small value to avoid division by zero. Defaults to 1e-6.


**Returns:**
 — The updated quaternion after applying the perturbation. Shape is (N, 4).


```python
Reference:
```

ANYbotics/kindrANYbotics/kindr


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.quat_applyquat_applyquat_apply((quatquatquat::: torch.Tensortorch.Tensortorch.Tensor, vecvecvec::: torch.Tensortorch.Tensortorch.Tensor)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor
```

Apply a quaternion rotation to a vector.


**Parameters:**
 — quat – The quaternion in (w, x, y, z). Shape is (…, 4). vec – The vector in (x, y, z). Shape is (…, 3).


**Returns:**
 — The rotated vector in (x, y, z). Shape is (…, 3).


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.quat_apply_inversequat_apply_inversequat_apply_inverse((quatquatquat::: torch.Tensortorch.Tensortorch.Tensor, vecvecvec::: torch.Tensortorch.Tensortorch.Tensor)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor
```

Apply an inverse quaternion rotation to a vector.


**Parameters:**
 — quat – The quaternion in (w, x, y, z). Shape is (…, 4). vec – The vector in (x, y, z). Shape is (…, 3).


**Returns:**
 — The rotated vector in (x, y, z). Shape is (…, 3).


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.quat_apply_yawquat_apply_yawquat_apply_yaw((quatquatquat::: torch.Tensortorch.Tensortorch.Tensor, vecvecvec::: torch.Tensortorch.Tensortorch.Tensor)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor
```

Rotate a vector only around the yaw-direction.


**Parameters:**
 — quat – The orientation in (w, x, y, z). Shape is (N, 4). vec – The vector in (x, y, z). Shape is (N, 3).


**Returns:**
 — The rotated vector in (x, y, z). Shape is (N, 3).


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.quat_rotatequat_rotatequat_rotate((qqq::: torch.Tensortorch.Tensortorch.Tensor, vvv::: torch.Tensortorch.Tensortorch.Tensor)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Rotate a vector by a quaternion along the last dimension of q and v.


**Parameters:**
 — q – The quaternion in (w, x, y, z). Shape is (…, 4). v – The vector in (x, y, z). Shape is (…, 3).


**Returns:**
 — The rotated vector in (x, y, z). Shape is (…, 3).


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.quat_rotate_inversequat_rotate_inversequat_rotate_inverse((qqq::: torch.Tensortorch.Tensortorch.Tensor, vvv::: torch.Tensortorch.Tensortorch.Tensor)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Rotate a vector by the inverse of a quaternion along the last dimension of q and v.


**Parameters:**
 — q – The quaternion in (w, x, y, z). Shape is (…, 4). v – The vector in (x, y, z). Shape is (…, 3).


**Returns:**
 — The rotated vector in (x, y, z). Shape is (…, 3).


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.quat_error_magnitudequat_error_magnitudequat_error_magnitude((q1q1q1::: torch.Tensortorch.Tensortorch.Tensor, q2q2q2::: torch.Tensortorch.Tensortorch.Tensor)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor
```

Computes the rotation difference between two quaternions.


**Parameters:**
 — q1 – The first quaternion in (w, x, y, z). Shape is (…, 4). q2 – The second quaternion in (w, x, y, z). Shape is (…, 4).


**Returns:**
 — Angular error between input quaternions in radians.


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.skew_symmetric_matrixskew_symmetric_matrixskew_symmetric_matrix((vecvecvec::: torch.Tensortorch.Tensortorch.Tensor)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor
```

Computes the skew-symmetric matrix of a vector.


**Parameters:**
 — vec – The input vector. Shape is (3,) or (N, 3).


**Returns:**
 — The skew-symmetric matrix. Shape is (1, 3, 3) or (N, 3, 3).


**Raises:**
 — ValueErrorValueError – If input tensor is not of shape (…, 3).


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.is_identity_poseis_identity_poseis_identity_pose((pospospos::: torch.tensortorch.tensortorch.tensor, rotrotrot::: torch.tensortorch.tensortorch.tensor)) → bool→→ boolboolbool[source][source][source]
```

Checks if input poses are identity transforms.


The function checks if the input position and orientation are close to zero and identity respectively using L2-norm. It does NOT check the error in the orientation.


**Parameters:**
 — pos – The cartesian position. Shape is (N, 3). rot – The quaternion in (w, x, y, z). Shape is (N, 4).


**Returns:**
 — True if all the input poses result in identity transform. Otherwise, False.


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.combine_frame_transformscombine_frame_transformscombine_frame_transforms((t01t01t01::: torch.Tensortorch.Tensortorch.Tensor, q01q01q01::: torch.Tensortorch.Tensortorch.Tensor, t12t12t12::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone, q12q12q12::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone)) → tuple[torch.Tensor, torch.Tensor]→→ tuple[torch.Tensor, torch.Tensor]tupletuple[[[torch.Tensortorch.Tensor,,, torch.Tensortorch.Tensor]]]
```

Combine transformations between two reference frames into a stationary frame.


It performs the following transformation operation: \(T_{02} = T_{01} \times T_{12}\), where \(T_{AB}\) is the homogeneous transformation matrix from frame A to B.


**Parameters:**
 — t01 – Position of frame 1 w.r.t. frame 0. Shape is (N, 3). q01 – Quaternion orientation of frame 1 w.r.t. frame 0 in (w, x, y, z). Shape is (N, 4). t12 – Position of frame 2 w.r.t. frame 1. Shape is (N, 3). Defaults to None, in which case the position is assumed to be zero. q12 – Quaternion orientation of frame 2 w.r.t. frame 1 in (w, x, y, z). Shape is (N, 4). Defaults to None, in which case the orientation is assumed to be identity.


**Returns:**
 — A tuple containing the position and orientation of frame 2 w.r.t. frame 0. Shape of the tensors are (N, 3) and (N, 4) respectively.


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.rigid_body_twist_transformrigid_body_twist_transformrigid_body_twist_transform((v0v0v0::: torch.Tensortorch.Tensortorch.Tensor, w0w0w0::: torch.Tensortorch.Tensortorch.Tensor, t01t01t01::: torch.Tensortorch.Tensortorch.Tensor, q01q01q01::: torch.Tensortorch.Tensortorch.Tensor)) → tuple[torch.Tensor, torch.Tensor]→→ tuple[torch.Tensor, torch.Tensor]tupletuple[[[torch.Tensortorch.Tensor,,, torch.Tensortorch.Tensor]]][source][source][source]
```

Transform the linear and angular velocity of a rigid body between reference frames.


Given the twist of 0 relative to frame 0, this function computes the twist of 1 relative to frame 1 from the position and orientation of frame 1 relative to frame 0. The transformation follows the equations:


$$
\[w_11 = R_{10} w_00 = R_{01}^{-1} w_00
v_11 = R_{10} v_00 + R_{10} (w_00 \times t_01) = R_{01}^{-1} (v_00 + (w_00 \times t_01))\]
$$

where


\(R_{01}\) is the rotation matrix from frame 0 to frame 1 derived from quaternion \(q_{01}\). \(t_{01}\) is the position of frame 1 relative to frame 0 expressed in frame 0 \(w_0\) is the angular velocity of 0 in frame 0 \(v_0\) is the linear velocity of 0 in frame 0


**Parameters:**
 — v0 – Linear velocity of 0 in frame 0. Shape is (N, 3). w0 – Angular velocity of 0 in frame 0. Shape is (N, 3). t01 – Position of frame 1 w.r.t. frame 0. Shape is (N, 3). q01 – Quaternion orientation of frame 1 w.r.t. frame 0 in (w, x, y, z). Shape is (N, 4).


**Returns:**
 — The transformed linear velocity in frame 1. Shape is (N, 3). The transformed angular velocity in frame 1. Shape is (N, 3).


**Return type:**
 — A tuple containing


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.subtract_frame_transformssubtract_frame_transformssubtract_frame_transforms((t01t01t01::: torch.Tensortorch.Tensortorch.Tensor, q01q01q01::: torch.Tensortorch.Tensortorch.Tensor, t02t02t02::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone, q02q02q02::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone)) → tuple[torch.Tensor, torch.Tensor]→→ tuple[torch.Tensor, torch.Tensor]tupletuple[[[torch.Tensortorch.Tensor,,, torch.Tensortorch.Tensor]]][source][source][source]
```

Subtract transformations between two reference frames into a stationary frame.


It performs the following transformation operation: \(T_{12} = T_{01}^{-1} \times T_{02}\), where \(T_{AB}\) is the homogeneous transformation matrix from frame A to B.


**Parameters:**
 — t01 – Position of frame 1 w.r.t. frame 0. Shape is (N, 3). q01 – Quaternion orientation of frame 1 w.r.t. frame 0 in (w, x, y, z). Shape is (N, 4). t02 – Position of frame 2 w.r.t. frame 0. Shape is (N, 3). Defaults to None, in which case the position is assumed to be zero. q02 – Quaternion orientation of frame 2 w.r.t. frame 0 in (w, x, y, z). Shape is (N, 4). Defaults to None, in which case the orientation is assumed to be identity.


**Returns:**
 — A tuple containing the position and orientation of frame 2 w.r.t. frame 1. Shape of the tensors are (N, 3) and (N, 4) respectively.


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.compute_pose_errorcompute_pose_errorcompute_pose_error((t01t01t01::: torch.Tensortorch.Tensortorch.Tensor, q01q01q01::: torch.Tensortorch.Tensortorch.Tensor, t02t02t02::: torch.Tensortorch.Tensortorch.Tensor, q02q02q02::: torch.Tensortorch.Tensortorch.Tensor, rot_error_typerot_error_typerot_error_type::: Literal['quat', 'axis_angle']LiteralLiteral[[['quat''quat''quat',,, 'axis_angle''axis_angle''axis_angle']]] === 'axis_angle''axis_angle''axis_angle')) → tuple[torch.Tensor, torch.Tensor]→→ tuple[torch.Tensor, torch.Tensor]tupletuple[[[torch.Tensortorch.Tensor,,, torch.Tensortorch.Tensor]]][source][source][source]
```

Compute the position and orientation error between source and target frames.


**Parameters:**
 — t01 – Position of source frame. Shape is (N, 3). q01 – Quaternion orientation of source frame in (w, x, y, z). Shape is (N, 4). t02 – Position of target frame. Shape is (N, 3). q02 – Quaternion orientation of target frame in (w, x, y, z). Shape is (N, 4). rot_error_type – The rotation error type to return: “quat”, “axis_angle”. Defaults to “axis_angle”.


**Returns:**
 — A tuple containing position and orientation error. Shape of position error is (N, 3). Shape of orientation error depends on the value of rot_error_type: If rot_error_type is “quat”, the orientation error is returned as a quaternion. Shape is (N, 4). If rot_error_type is “axis_angle”, the orientation error is returned as an axis-angle vector. Shape is (N, 3).


**Raises:**
 — ValueErrorValueError – Invalid rotation error type.


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.apply_delta_poseapply_delta_poseapply_delta_pose((source_possource_possource_pos::: torch.Tensortorch.Tensortorch.Tensor, source_rotsource_rotsource_rot::: torch.Tensortorch.Tensortorch.Tensor, delta_posedelta_posedelta_pose::: torch.Tensortorch.Tensortorch.Tensor, epsepseps::: floatfloatfloat === 1e-061e-061e-06)) → tuple[torch.Tensor, torch.Tensor]→→ tuple[torch.Tensor, torch.Tensor]tupletuple[[[torch.Tensortorch.Tensor,,, torch.Tensortorch.Tensor]]]
```

Applies delta pose transformation on source pose.


The first three elements of delta_pose are interpreted as cartesian position displacement. The remaining three elements of delta_pose are interpreted as orientation displacement in the angle-axis format.


**Parameters:**
 — source_pos – Position of source frame. Shape is (N, 3). source_rot – Quaternion orientation of source frame in (w, x, y, z). Shape is (N, 4).. delta_pose – Position and orientation displacements. Shape is (N, 6). eps – The tolerance to consider orientation displacement as zero. Defaults to 1.0e-6.


**Returns:**
 — A tuple containing the displaced position and orientation frames. Shape of the tensors are (N, 3) and (N, 4) respectively.


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.transform_pointstransform_pointstransform_points((pointspointspoints::: torch.Tensortorch.Tensortorch.Tensor, pospospos::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone, quatquatquat::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Transform input points in a given frame to a target frame.


This function transform points from a source frame to a target frame. The transformation is defined by the position \(t\) and orientation \(R\) of the target frame in the source frame.


$$
\[p_{target} = R_{target} \times p_{source} + t_{target}\]
$$

If the input points is a batch of points, the inputs pos and quat must be either a batch of positions and quaternions or a single position and quaternion. If the inputs pos and quat are a single position and quaternion, the same transformation is applied to all points in the batch.


If either the inputs pos and quat are None, the corresponding transformation is not applied.


**Parameters:**
 — points – Points to transform. Shape is (N, P, 3) or (P, 3). pos – Position of the target frame. Shape is (N, 3) or (3,). Defaults to None, in which case the position is assumed to be zero. quat – Quaternion orientation of the target frame in (w, x, y, z). Shape is (N, 4) or (4,). Defaults to None, in which case the orientation is assumed to be identity.


**Returns:**
 — Transformed points in the target frame. Shape is (N, P, 3) or (P, 3).


**Raises:**
 — ValueErrorValueError – If the inputs points is not of shape (N, P, 3) or (P, 3). ValueErrorValueError – If the inputs pos is not of shape (N, 3) or (3,). ValueErrorValueError – If the inputs quat is not of shape (N, 4) or (4,).


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.orthogonalize_perspective_depthorthogonalize_perspective_depthorthogonalize_perspective_depth((depthdepthdepth::: torch.Tensortorch.Tensortorch.Tensor, intrinsicsintrinsicsintrinsics::: torch.Tensortorch.Tensortorch.Tensor)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor
```

Converts perspective depth image to orthogonal depth image.


Perspective depth images contain distances measured from the camera’s optical center. Meanwhile, orthogonal depth images provide the distance from the camera’s image plane. This method uses the camera geometry to convert perspective depth to orthogonal depth image.


The function assumes that the width and height are both greater than 1.


**Parameters:**
 — depth – The perspective depth images. Shape is (H, W) or or (H, W, 1) or (N, H, W) or (N, H, W, 1). intrinsics – The camera’s calibration matrix. If a single matrix is provided, the same calibration matrix is used across all the depth images in the batch. Shape is (3, 3) or (N, 3, 3).


**Returns:**
 — The orthogonal depth images. Shape matches the input shape of depth images.


**Raises:**
 — ValueErrorValueError – When depth is not of shape (H, W) or (H, W, 1) or (N, H, W) or (N, H, W, 1). ValueErrorValueError – When intrinsics is not of shape (3, 3) or (N, 3, 3).


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.unproject_depthunproject_depthunproject_depth((depthdepthdepth::: torch.Tensortorch.Tensortorch.Tensor, intrinsicsintrinsicsintrinsics::: torch.Tensortorch.Tensortorch.Tensor, is_orthois_orthois_ortho::: boolboolbool === TrueTrueTrue)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor
```

Un-project depth image into a pointcloud.


This function converts orthogonal or perspective depth images into points given the calibration matrix of the camera. It uses the following transformation based on camera geometry:


$$
\[p_{3D} = K^{-1} \times [u, v, 1]^T \times d\]
$$

where \(p_{3D}\) is the 3D point, \(d\) is the depth value (measured from the image plane), \(u\) and \(v\) are the pixel coordinates and \(K\) is the intrinsic matrix.


The function assumes that the width and height are both greater than 1. This makes the function deal with many possible shapes of depth images and intrinsics matrices.


> **Note** If is_ortho is False, the input depth images are transformed to orthogonal depth images by using the orthogonalize_perspective_depth()orthogonalize_perspective_depth() method.


**Parameters:**
 — depth – The depth measurement. Shape is (H, W) or or (H, W, 1) or (N, H, W) or (N, H, W, 1). intrinsics – The camera’s calibration matrix. If a single matrix is provided, the same calibration matrix is used across all the depth images in the batch. Shape is (3, 3) or (N, 3, 3). is_ortho – Whether the input depth image is orthogonal or perspective depth image. If True, the input depth image is considered as the orthogonal type, where the measurements are from the camera’s image plane. If False, the depth image is considered as the perspective type, where the measurements are from the camera’s optical center. Defaults to True.


**Returns:**
 — The 3D coordinates of points. Shape is (P, 3) or (N, P, 3).


**Raises:**
 — ValueErrorValueError – When depth is not of shape (H, W) or (H, W, 1) or (N, H, W) or (N, H, W, 1). ValueErrorValueError – When intrinsics is not of shape (3, 3) or (N, 3, 3).


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.project_pointsproject_pointsproject_points((pointspointspoints::: torch.Tensortorch.Tensortorch.Tensor, intrinsicsintrinsicsintrinsics::: torch.Tensortorch.Tensortorch.Tensor)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor
```

Projects 3D points into 2D image plane.


This project 3D points into a 2D image plane. The transformation is defined by the intrinsic matrix of the camera.


$$
\[\begin{split}\begin{align}
    p &= K \times p_{3D}  = \\
    p_{2D} &= \begin{pmatrix} u \\ v \\  d \end{pmatrix}
            = \begin{pmatrix} p[0] / p[2] \\  p[1] / p[2] \\ Z \end{pmatrix}
\end{align}\end{split}\]
$$

where \(p_{2D} = (u, v, d)\) is the projected 3D point, \(p_{3D} = (X, Y, Z)\) is the 3D point and \(K \in \mathbb{R}^{3 \times 3}\) is the intrinsic matrix.


If points is a batch of 3D points and intrinsics is a single intrinsic matrix, the same calibration matrix is applied to all points in the batch.


**Parameters:**
 — points – The 3D coordinates of points. Shape is (P, 3) or (N, P, 3). intrinsics – Camera’s calibration matrix. Shape is (3, 3) or (N, 3, 3).


**Returns:**
 — Projected 3D coordinates of points. Shape is (P, 3) or (N, P, 3).


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.default_orientationdefault_orientationdefault_orientation((numnumnum::: intintint, devicedevicedevice::: strstrstr)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor
```

Returns identity rotation transform.


**Parameters:**
 — num – The number of rotations to sample. device – Device to create tensor on.


**Returns:**
 — Identity quaternion in (w, x, y, z). Shape is (num, 4).


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.random_orientationrandom_orientationrandom_orientation((numnumnum::: intintint, devicedevicedevice::: strstrstr)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor
```

Returns sampled rotation in 3D as quaternion.


**Parameters:**
 — num – The number of rotations to sample. device – Device to create tensor on.


**Returns:**
 — Sampled quaternion in (w, x, y, z). Shape is (num, 4).


```python
Reference:
```

https://docs.scipy.org/doc/scipy/reference/generated/scipy.spatial.transform.Rotation.random.htmlhttps://docs.scipy.org/doc/scipy/reference/generated/scipy.spatial.transform.Rotation.random.html


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.random_yaw_orientationrandom_yaw_orientationrandom_yaw_orientation((numnumnum::: intintint, devicedevicedevice::: strstrstr)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor
```

Returns sampled rotation around z-axis.


**Parameters:**
 — num – The number of rotations to sample. device – Device to create tensor on.


**Returns:**
 — Sampled quaternion in (w, x, y, z). Shape is (num, 4).


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.sample_trianglesample_trianglesample_triangle((lowerlowerlower::: floatfloatfloat, upperupperupper::: floatfloatfloat, sizesizesize::: int | tuple[int, ...]intint ||| tupletuple[[[intint,,, .........]]], devicedevicedevice::: strstrstr)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Randomly samples tensor from a triangular distribution.


**Parameters:**
 — lower – The lower range of the sampled tensor. upper – The upper range of the sampled tensor. size – The shape of the tensor. device – Device to create tensor on.


**Returns:**
 — Sampled tensor. Shape is based on size.


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.sample_uniformsample_uniformsample_uniform((lowerlowerlower::: torch.Tensor | floattorch.Tensortorch.Tensor ||| floatfloat, upperupperupper::: torch.Tensor | floattorch.Tensortorch.Tensor ||| floatfloat, sizesizesize::: int | tuple[int, ...]intint ||| tupletuple[[[intint,,, .........]]], devicedevicedevice::: strstrstr)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Sample uniformly within a range.


**Parameters:**
 — lower – Lower bound of uniform range. upper – Upper bound of uniform range. size – The shape of the tensor. device – Device to create tensor on.


**Returns:**
 — Sampled tensor. Shape is based on size.


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.sample_log_uniformsample_log_uniformsample_log_uniform((lowerlowerlower::: torch.Tensor | floattorch.Tensortorch.Tensor ||| floatfloat, upperupperupper::: torch.Tensor | floattorch.Tensortorch.Tensor ||| floatfloat, sizesizesize::: int | tuple[int, ...]intint ||| tupletuple[[[intint,,, .........]]], devicedevicedevice::: strstrstr)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Sample using log-uniform distribution within a range.


The log-uniform distribution is defined as a uniform distribution in the log-space. It is useful for sampling values that span several orders of magnitude. The sampled values are uniformly distributed in the log-space and then exponentiated to get the final values.


$$
\[x = \exp(\text{uniform}(\log(\text{lower}), \log(\text{upper})))\]
$$


**Parameters:**
 — lower – Lower bound of uniform range. upper – Upper bound of uniform range. size – The shape of the tensor. device – Device to create tensor on.


**Returns:**
 — Sampled tensor. Shape is based on size.


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.sample_gaussiansample_gaussiansample_gaussian((meanmeanmean::: torch.Tensor | floattorch.Tensortorch.Tensor ||| floatfloat, stdstdstd::: torch.Tensor | floattorch.Tensortorch.Tensor ||| floatfloat, sizesizesize::: int | tuple[int, ...]intint ||| tupletuple[[[intint,,, .........]]], devicedevicedevice::: strstrstr)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Sample using gaussian distribution.


**Parameters:**
 — mean – Mean of the gaussian. std – Std of the gaussian. size – The shape of the tensor. device – Device to create tensor on.


**Returns:**
 — Sampled tensor.


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.sample_cylindersample_cylindersample_cylinder((radiusradiusradius::: floatfloatfloat, h_rangeh_rangeh_range::: tuple[float, float]tupletuple[[[floatfloat,,, floatfloat]]], sizesizesize::: int | tuple[int, ...]intint ||| tupletuple[[[intint,,, .........]]], devicedevicedevice::: strstrstr)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Sample 3D points uniformly on a cylinder’s surface.


The cylinder is centered at the origin and aligned with the z-axis. The height of the cylinder is sampled uniformly from the range h_range, while the radius is fixed to radius.


The sampled points are returned as a tensor of shape (*size, 3), i.e. the last dimension contains the x, y, and z coordinates of the sampled points.


**Parameters:**
 — radius – The radius of the cylinder. h_range – The minimum and maximum height of the cylinder. size – The shape of the tensor. device – Device to create tensor on.


**Returns:**
 — Sampled tensor. Shape is (*size, 3).


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.convert_camera_frame_orientation_conventionconvert_camera_frame_orientation_conventionconvert_camera_frame_orientation_convention((orientationorientationorientation::: torch.Tensortorch.Tensortorch.Tensor, originoriginorigin::: Literal['opengl', 'ros', 'world']LiteralLiteral[[['opengl''opengl''opengl',,, 'ros''ros''ros',,, 'world''world''world']]] === 'opengl''opengl''opengl', targettargettarget::: Literal['opengl', 'ros', 'world']LiteralLiteral[[['opengl''opengl''opengl',,, 'ros''ros''ros',,, 'world''world''world']]] === 'ros''ros''ros')) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Converts a quaternion representing a rotation from one convention to another.


In USD, the camera follows the "opengl" convention. Thus, it is always in Y up convention. This means that the camera is looking down the -Z axis with the +Y axis pointing up , and +X axis pointing right. However, in ROS, the camera is looking down the +Z axis with the +Y axis pointing down, and +X axis pointing right. Thus, the camera needs to be rotated by \(180^{\circ}\) around the X axis to follow the ROS convention.


$$
\[\begin{split}T_{ROS} =
    \begin{bmatrix}
        1 & 0 & 0 & 0 \\ 0 & -1 & 0 & 0 \\ 0 & 0 & -1 & 0 \\ 0 & 0 & 0 & 1
    \end{bmatrix} T_{USD}\end{split}\]
$$

On the other hand, the typical world coordinate system is with +X pointing forward, +Y pointing left, and +Z pointing up. The camera can also be set in this convention by rotating the camera by \(90^{\circ}\) around the X axis and \(-90^{\circ}\) around the Y axis.


$$
\[\begin{split}T_{WORLD} =
    \begin{bmatrix}
        0 & 0 & -1 & 0 \\ -1 & 0 & 0 & 0 \\ 0 & 1 & 0 & 0 \\ 0 & 0 & 0 & 1
    \end{bmatrix} T_{USD}\end{split}\]
$$

Thus, based on their application, cameras follow different conventions for their orientation. This function converts a quaternion from one convention to another.


Possible conventions are:


- `"opengl"` - forward axis: -Z - up axis +Y - Offset is applied in the OpenGL (Usd.Camera) convention

- `"ros"` - forward axis: +Z - up axis -Y - Offset is applied in the ROS convention

- `"world"` - forward axis: +X - up axis +Z - Offset is applied in the World Frame convention


**Parameters:**
 — orientation – Quaternion of form (w, x, y, z) with shape (…, 4) in source convention. origin – Convention to convert from. Defaults to “opengl”. target – Convention to convert to. Defaults to “ros”.


**Returns:**
 — Quaternion of form (w, x, y, z) with shape (…, 4) in target convention


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.create_rotation_matrix_from_viewcreate_rotation_matrix_from_viewcreate_rotation_matrix_from_view((eyeseyeseyes::: torch.Tensortorch.Tensortorch.Tensor, targetstargetstargets::: torch.Tensortorch.Tensortorch.Tensor, up_axisup_axisup_axis::: Literal['Y', 'Z']LiteralLiteral[[['Y''Y''Y',,, 'Z''Z''Z']]] === 'Z''Z''Z', devicedevicedevice::: strstrstr === 'cpu''cpu''cpu')) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Compute the rotation matrix from world to view coordinates.


This function takes a vector ‘’eyes’’ which specifies the location of the camera in world coordinates and the vector ‘’targets’’ which indicate the position of the object. The output is a rotation matrix representing the transformation from world coordinates -> view coordinates.


The inputs eyes and targets can each be a - 3 element tuple/list - torch tensor of shape (1, 3) - torch tensor of shape (N, 3)


**Parameters:**
 — eyes – Position of the camera in world coordinates. targets – Position of the object in world coordinates. up_axis – The up axis of the camera. Defaults to “Z”. device – The device to create torch tensors on. Defaults to “cpu”.


The vectors are broadcast against each other so they all have shape (N, 3).


**Returns:**
 — (N, 3, 3) batched rotation matrices


**Return type:**
 — R


Reference: Based on PyTorch3D (facebookresearch/pytorch3dfacebookresearch/pytorch3d)


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.make_posemake_posemake_pose((pospospos::: torch.Tensortorch.Tensortorch.Tensor, rotrotrot::: torch.Tensortorch.Tensortorch.Tensor)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Creates transformation matrices from positions and rotation matrices.


**Parameters:**
 — pos – Batch of position vectors with last dimension of 3. rot – Batch of rotation matrices with last 2 dimensions of (3, 3).


**Returns:**
 — Batch of pose matrices with last 2 dimensions of (4, 4).


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.unmake_poseunmake_poseunmake_pose((poseposepose::: torch.Tensortorch.Tensortorch.Tensor)) → tuple[torch.Tensor, torch.Tensor]→→ tuple[torch.Tensor, torch.Tensor]tupletuple[[[torch.Tensortorch.Tensor,,, torch.Tensortorch.Tensor]]][source][source][source]
```

Splits transformation matrices into positions and rotation matrices.


**Parameters:**
 — pose – Batch of pose matrices with last 2 dimensions of (4, 4).


**Returns:**
 — Batch of position vectors with last dimension of 3. Batch of rotation matrices with last 2 dimensions of (3, 3).


**Return type:**
 — Tuple containing


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.pose_invpose_invpose_inv((poseposepose::: torch.Tensortorch.Tensortorch.Tensor)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Computes the inverse of transformation matrices.


The inverse of a pose matrix [R t; 0 1] is [R.T -R.T*t; 0 1].


**Parameters:**
 — pose – Batch of pose matrices with last 2 dimensions of (4, 4).


**Returns:**
 — Batch of inverse pose matrices with last 2 dimensions of (4, 4).


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.pose_in_A_to_pose_in_Bpose_in_A_to_pose_in_Bpose_in_A_to_pose_in_B((pose_in_Apose_in_Apose_in_A::: torch.Tensortorch.Tensortorch.Tensor, pose_A_in_Bpose_A_in_Bpose_A_in_B::: torch.Tensortorch.Tensortorch.Tensor)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Converts poses from one coordinate frame to another.


Transforms matrices representing point C in frame A to matrices representing the same point C in frame B.


Example usage:


frame_C_in_B = pose_in_A_to_pose_in_B(frame_C_in_A, frame_A_in_B)


**Parameters:**
 — pose_in_A – Batch of transformation matrices of point C in frame A. pose_A_in_B – Batch of transformation matrices of frame A in frame B.


**Returns:**
 — Batch of transformation matrices of point C in frame B.


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.quat_slerpquat_slerpquat_slerp((q1q1q1::: torch.Tensortorch.Tensortorch.Tensor, q2q2q2::: torch.Tensortorch.Tensortorch.Tensor, tautautau::: floatfloatfloat)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Performs spherical linear interpolation (SLERP) between two quaternions.


This function does not support batch processing.


**Parameters:**
 — q1 – First quaternion in (w, x, y, z) format. q2 – Second quaternion in (w, x, y, z) format. tau – Interpolation coefficient between 0 (q1) and 1 (q2).


**Returns:**
 — Interpolated quaternion in (w, x, y, z) format.


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.interpolate_rotationsinterpolate_rotationsinterpolate_rotations((R1R1R1::: torch.Tensortorch.Tensortorch.Tensor, R2R2R2::: torch.Tensortorch.Tensortorch.Tensor, num_stepsnum_stepsnum_steps::: intintint, axis_angleaxis_angleaxis_angle::: boolboolbool === TrueTrueTrue)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Interpolates between two rotation matrices.


**Parameters:**
 — R1 – First rotation matrix. (4x4). R2 – Second rotation matrix. (4x4). num_steps – Number of desired interpolated rotations (excluding start and end). axis_angle – If True, interpolate in axis-angle representation; otherwise use slerp. Defaults to True.


**Returns:**
 — Stack of interpolated rotation matrices of shape (num_steps + 1, 4, 4), including the start and end rotations.


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.interpolate_posesinterpolate_posesinterpolate_poses((pose_1pose_1pose_1::: torch.Tensortorch.Tensortorch.Tensor, pose_2pose_2pose_2::: torch.Tensortorch.Tensortorch.Tensor, num_stepsnum_stepsnum_steps::: intintint === NoneNoneNone, step_sizestep_sizestep_size::: floatfloatfloat === NoneNoneNone, perturbperturbperturb::: boolboolbool === FalseFalseFalse)) → tuple[torch.Tensor, int]→→ tuple[torch.Tensor, int]tupletuple[[[torch.Tensortorch.Tensor,,, intint]]][source][source][source]
```

Performs linear interpolation between two poses.


**Parameters:**
 — pose_1 – 4x4 start pose. pose_2 – 4x4 end pose. num_steps – If provided, specifies the number of desired interpolated points. Passing 0 corresponds to no interpolation. If None, step_size must be provided. step_size – If provided, determines number of steps based on distance between poses. perturb – If True, randomly perturbs interpolated position points.


**Returns:**
 — Array of shape (N + 2, 4, 4) corresponding to the interpolated pose path. Number of interpolated points (N) in the path.


**Return type:**
 — Tuple containing


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.transform_poses_from_frame_A_to_frame_Btransform_poses_from_frame_A_to_frame_Btransform_poses_from_frame_A_to_frame_B((src_posessrc_posessrc_poses::: torch.Tensortorch.Tensortorch.Tensor, frame_Aframe_Aframe_A::: torch.Tensortorch.Tensortorch.Tensor, frame_Bframe_Bframe_B::: torch.Tensortorch.Tensortorch.Tensor)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Transforms poses from one coordinate frame to another preserving relative poses.


**Parameters:**
 — src_poses – Input pose sequence (shape [T, 4, 4]) from source demonstration. frame_A – 4x4 frame A pose. frame_B – 4x4 frame B pose.


**Returns:**
 — Transformed pose sequence of shape [T, 4, 4].


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.generate_random_rotationgenerate_random_rotationgenerate_random_rotation((rot_boundaryrot_boundaryrot_boundary::: floatfloatfloat === 6.2831853071795866.2831853071795866.283185307179586)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Generates a random rotation matrix using Euler angles.


**Parameters:**
 — rot_boundary – Range for random rotation angles around each axis (x, y, z).


**Returns:**
 — 3x3 rotation matrix.


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.generate_random_translationgenerate_random_translationgenerate_random_translation((pos_boundarypos_boundarypos_boundary::: floatfloatfloat === 111)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Generates a random translation vector.


**Parameters:**
 — pos_boundary – Range for random translation values in 3D space.


**Returns:**
 — 3-element translation vector.


```python
isaaclab.utils.math.isaaclab.utils.math.isaaclab.utils.math.generate_random_transformation_matrixgenerate_random_transformation_matrixgenerate_random_transformation_matrix((pos_boundarypos_boundarypos_boundary::: floatfloatfloat === 111, rot_boundaryrot_boundaryrot_boundary::: floatfloatfloat === 6.2831853071795866.2831853071795866.283185307179586)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Generates a random transformation matrix combining rotation and translation.


**Parameters:**
 — pos_boundary – Range for random translation values. rot_boundary – Range for random rotation angles.


**Returns:**
 — 4x4 transformation matrix.


## Mesh operations


Utility functions for working with meshes.


**
Functions:
**


| create_trimesh_from_geom_meshcreate_trimesh_from_geom_mesh(mesh_prim) | Reads the vertices and faces of a mesh prim. |

|---|---|

| create_trimesh_from_geom_shapecreate_trimesh_from_geom_shape(prim) | Converts a primitive object to a trimesh. |

| convert_faces_to_trianglesconvert_faces_to_triangles(faces, point_counts) | Converts quad mesh face indices into triangle face indices. |


**
Data:
**


| PRIMITIVE_MESH_TYPESPRIMITIVE_MESH_TYPES | List of supported primitive mesh types that can be converted to a trimesh. |

|---|---|


```python
isaaclab.utils.mesh.isaaclab.utils.mesh.isaaclab.utils.mesh.create_trimesh_from_geom_meshcreate_trimesh_from_geom_meshcreate_trimesh_from_geom_mesh((mesh_primmesh_primmesh_prim::: pxr.Usd.Primpxr.Usd.Primpxr.Usd.Prim)) → trimesh.Trimesh→→ trimesh.Trimeshtrimesh.Trimeshtrimesh.Trimesh[source][source][source]
```

Reads the vertices and faces of a mesh prim.


The function reads the vertices and faces of a mesh prim and returns it. If the underlying mesh is a quad mesh, it converts it to a triangle mesh.


**Parameters:**
 — mesh_prim – The mesh prim to read the vertices and faces from.


**Returns:**
 — A trimesh.Trimesh object containing the mesh geometry.


```python
isaaclab.utils.mesh.isaaclab.utils.mesh.isaaclab.utils.mesh.create_trimesh_from_geom_shapecreate_trimesh_from_geom_shapecreate_trimesh_from_geom_shape((primprimprim::: pxr.Usd.Primpxr.Usd.Primpxr.Usd.Prim)) → trimesh.Trimesh→→ trimesh.Trimeshtrimesh.Trimeshtrimesh.Trimesh[source][source][source]
```

Converts a primitive object to a trimesh.


**Parameters:**
 — prim – The prim that should be converted to a trimesh.


**Returns:**
 — A trimesh object representing the primitive.


**Raises:**
 — ValueErrorValueError – If the prim is not a supported primitive. Check PRIMITIVE_MESH_TYPES for supported primitives.


```python
isaaclab.utils.mesh.isaaclab.utils.mesh.isaaclab.utils.mesh.convert_faces_to_trianglesconvert_faces_to_trianglesconvert_faces_to_triangles((facesfacesfaces::: ndarrayndarrayndarray, point_countspoint_countspoint_counts::: ndarrayndarrayndarray)) → ndarray→→ ndarrayndarrayndarray[source][source][source]
```

Converts quad mesh face indices into triangle face indices.


This function expects an array of faces (indices) and the number of points per face. It then converts potential quads into triangles and returns the new triangle face indices as a numpy array of shape (n_faces_new, 3).


**Parameters:**
 — faces – The faces of the quad mesh as a one-dimensional array. Shape is (N,). point_counts – The number of points per face. Shape is (N,).


**Returns:**
 — The new face ids with triangles. Shape is (n_faces_new, 3).


```python
isaaclab.utils.mesh.isaaclab.utils.mesh.isaaclab.utils.mesh.PRIMITIVE_MESH_TYPESPRIMITIVE_MESH_TYPESPRIMITIVE_MESH_TYPES === ['Plane',['Plane', 'Cube','Cube', 'Sphere','Sphere', 'Cylinder','Cylinder', 'Capsule','Capsule', 'Cone']'Cone']
```

List of supported primitive mesh types that can be converted to a trimesh.


## Modifier operations


Sub-module containing different modifiers implementations.


Modifiers are used to apply stateful or stateless modifications to tensor data. They take
in a tensor and a configuration and return a tensor with the modification applied. This way users
can define custom operations to apply to a tensor. For instance, a modifier can be used to normalize
the input data or to apply a rolling average.


They are primarily used to apply custom operations in the
[ObservationManager](isaaclab.managers.html#isaaclab.managers.ObservationManager)

as an alternative to the built-in noise, clip and scale post-processing operations. For more details, see
the
[ObservationTermCfg](isaaclab.managers.html#isaaclab.managers.ObservationTermCfg)
 class.


Usage with a function modifier:


```python
import torch
from isaaclab.utils import modifiers

# create a random tensor
my_tensor = torch.rand(256, 128, device="cuda")

# create a modifier configuration
cfg = modifiers.ModifierCfg(func=modifiers.clip, params={"bounds": (0.0, torch.inf)})

# apply the modifier
my_modified_tensor = cfg.func(my_tensor, cfg)

```


Usage with a class modifier:


```python
import torch
from isaaclab.utils import modifiers

# create a random tensor
my_tensor = torch.rand(256, 128, device="cuda")

# create a modifier configuration
# a digital filter with a simple delay of 1 timestep
cfg = modifiers.DigitalFilterCfg(A=[0.0], B=[0.0, 1.0])

# create the modifier instance
my_modifier = modifiers.DigitalFilter(cfg, my_tensor.shape, "cuda")

# apply the modifier as a callable object
my_modified_tensor = my_modifier(my_tensor)

```


**
Classes:
**


| ModifierCfgModifierCfg | Configuration parameters modifiers |

|---|---|

| ModifierBaseModifierBase | Base class for modifiers implemented as classes. |

| DigitalFilterDigitalFilter | Modifier used to apply digital filtering to the input data. |

| DigitalFilterCfgDigitalFilterCfg | Configuration parameters for a digital filter modifier. |

| IntegratorIntegrator | Modifier that applies a numerical forward integration based on a middle Reimann sum. |

| IntegratorCfgIntegratorCfg | Configuration parameters for an integrator modifier. |


**
Functions:
**


| biasbias(data, value) | Adds a uniform bias to the data. |

|---|---|

| clipclip(data, bounds) | Clips the data to a minimum and maximum value. |

| scalescale(data, multiplier) | Scales input data by a multiplier. |


```python
classclassclass isaaclab.utils.modifiers.isaaclab.utils.modifiers.isaaclab.utils.modifiers.ModifierCfgModifierCfgModifierCfg[source][source][source]
```

Bases: objectobject


Configuration parameters modifiers


Attributes:


paramsparams The parameters to be passed to the function or callable class as keyword arguments.


```python
paramsparamsparams::: dictdict[[[strstr,,, AnyAny]]]
```

The parameters to be passed to the function or callable class as keyword arguments. Defaults to an empty dictionary.


```python
classclassclass isaaclab.utils.modifiers.isaaclab.utils.modifiers.isaaclab.utils.modifiers.ModifierBaseModifierBaseModifierBase[source][source][source]
```

Bases: ABCABC


Base class for modifiers implemented as classes.


Modifiers implementations can be functions or classes. If a modifier is a class, it should inherit from this class and implement the required methods.


A class implementation of a modifier can be used to store state information between calls. This is useful for modifiers that require stateful operations, such as rolling averages or delays or decaying filters.


Example pseudo-code to create and use the class:


from isaaclab.utils import modifiers # define custom keyword arguments to pass to ModifierCfg kwarg_dict = {"arg_1": VAL_1, "arg_2": VAL_2} # create modifier configuration object # func is the class name of the modifier and params is the dictionary of arguments modifier_config = modifiers.ModifierCfg(func=modifiers.ModifierBase, params=kwarg_dict) # define modifier instance my_modifier = modifiers.ModifierBase(cfg=modifier_config)


Methods:


resetreset([env_ids]) Resets the Modifier. __call____call__(data) Abstract method for defining the modification function.


```python
abstractmethodabstractmethodabstractmethod resetresetreset((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Resets the Modifier.


**Parameters:**
 — env_ids – The environment ids. Defaults to None, in which case all environments are considered.


```python
abstractmethodabstractmethodabstractmethod __call____call____call__((datadatadata::: torch.Tensortorch.Tensortorch.Tensor)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Abstract method for defining the modification function.


**Parameters:**
 — data – The data to be modified. Shape should match the data_dim passed during initialization.


**Returns:**
 — Modified data. Shape is the same as the input data.


```python
classclassclass isaaclab.utils.modifiers.isaaclab.utils.modifiers.isaaclab.utils.modifiers.DigitalFilterDigitalFilterDigitalFilter[source][source][source]
```

Bases: ModifierBaseModifierBase


Modifier used to apply digital filtering to the input data.


Digital filtersDigital filters are used to process discrete-time signals to extract useful parts of the signal, such as smoothing, noise reduction, or frequency separation.


The filter can be implemented as a linear difference equation in the time domain. This equation can be used to calculate the output at each time-step based on the current and previous inputs and outputs.


$$
\[y_{i} = X B - Y A = \sum_{j=0}^{N} b_j x_{i-j} - \sum_{j=1}^{M} a_j y_{i-j}\]
$$

where \(y_{i}\) is the current output of the filter. The array \(Y\) contains previous outputs from the filter \(\{y_{i-j}\}_{j=1}^M\) for \(M\) previous time-steps. The array \(X\) contains current \(x_{i}\) and previous inputs to the filter \(\{x_{i-j}\}_{j=1}^N\) for \(N\) previous time-steps respectively. The filter coefficients \(A\) and \(B\) are used to design the filter. They are column vectors of length \(M\) and \(N + 1\) respectively.


Different types of filters can be implemented by choosing different values for \(A\) and \(B\). We provide some examples below.


Examples


Unit Delay Filter


A filter that delays the input signal by a single time-step simply outputs the previous input value.


$$
\[y_{i} = x_{i-1}\]
$$

This can be implemented as a digital filter with the coefficients \(A = [0.0]\) and \(B = [0.0, 1.0]\).


Moving Average Filter


A moving average filter is used to smooth out noise in a signal. It is similar to a low-pass filter but has a finite impulse response (FIR) and is non-recursive.


The filter calculates the average of the input signal over a window of time-steps. The linear difference equation for a moving average filter is:


$$
\[y_{i} = \frac{1}{N} \sum_{j=0}^{N} x_{i-j}\]
$$

This can be implemented as a digital filter with the coefficients \(A = [0.0]\) and \(B = [1/N, 1/N, \cdots, 1/N]\).


First-order recursive low-pass filter


A recursive low-pass filter is used to smooth out high-frequency noise in a signal. It is a first-order infinite impulse response (IIR) filter which means it has a recursive component (previous output) in the linear difference equation.


A first-order low-pass IIR filter has the difference equation:


$$
\[y_{i} = \alpha y_{i-1} + (1-\alpha)x_{i}\]
$$

where \(\alpha\) is a smoothing parameter between 0 and 1. Typically, the value of \(\alpha\) is chosen based on the desired cut-off frequency of the filter.


This filter can be implemented as a digital filter with the coefficients \(A = [-\alpha]\) and \(B = [1 - \alpha]\).


Methods:


resetreset([env_ids]) Resets digital filter history. __call____call__(data) Applies digital filter modification with a rolling history window inputs and outputs.


```python
resetresetreset((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Resets digital filter history.


**Parameters:**
 — env_ids – The environment ids. Defaults to None, in which case all environments are considered.


```python
__call____call____call__((datadatadata::: torch.Tensortorch.Tensortorch.Tensor)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Applies digital filter modification with a rolling history window inputs and outputs.


**Parameters:**
 — data – The data to apply filter to.


**Returns:**
 — Filtered data. Shape is the same as data.


```python
classclassclass isaaclab.utils.modifiers.isaaclab.utils.modifiers.isaaclab.utils.modifiers.DigitalFilterCfgDigitalFilterCfgDigitalFilterCfg[source][source][source]
```

Bases: ModifierCfgModifierCfg


Configuration parameters for a digital filter modifier.


For more information, please check the DigitalFilterDigitalFilter class.


Attributes:


AA The coefficients corresponding the the filter's response to past outputs. paramsparams The parameters to be passed to the function or callable class as keyword arguments. BB The coefficients corresponding the the filter's response to current and past inputs.


```python
AAA::: listlist[[[floatfloat]]]
```

The coefficients corresponding the the filter’s response to past outputs.


These correspond to the weights of the past outputs of the filter. The first element is the coefficient for the output at the previous time step, the second element is the coefficient for the output at two time steps ago, and so on.


It is the denominator coefficients of the transfer function of the filter.


```python
paramsparamsparams::: dictdict[[[strstr,,, AnyAny]]]
```

The parameters to be passed to the function or callable class as keyword arguments. Defaults to an empty dictionary.


```python
BBB::: listlist[[[floatfloat]]]
```

The coefficients corresponding the the filter’s response to current and past inputs.


These correspond to the weights of the current and past inputs of the filter. The first element is the coefficient for the current input, the second element is the coefficient for the input at the previous time step, and so on.


It is the numerator coefficients of the transfer function of the filter.


```python
classclassclass isaaclab.utils.modifiers.isaaclab.utils.modifiers.isaaclab.utils.modifiers.IntegratorIntegratorIntegrator[source][source][source]
```

Bases: ModifierBaseModifierBase


Modifier that applies a numerical forward integration based on a middle Reimann sum.


An integrator is used to calculate the integral of a signal over time. The integral of a signal is the area under the curve of the signal. The integral can be approximated using numerical methods such as the Riemann sumRiemann sum.


The middle Riemann sum is a method to approximate the integral of a function by dividing the area under the curve into rectangles. The height of each rectangle is the value of the function at the midpoint of the interval. The area of each rectangle is the width of the interval multiplied by the height of the rectangle.


This integral method is useful for signals that are sampled at regular intervals. The integral can be written as:


$$
\[\int_{t_0}^{t_n} f(t) dt & \approx \int_{t_0}^{t_{n-1}} f(t) dt + \frac{f(t_{n-1}) + f(t_n)}{2} \Delta t\]
$$

where \(f(t)\) is the signal to integrate, \(t_i\) is the time at the i-th sample, and \(\Delta t\) is the time step between samples.


Methods:


resetreset([env_ids]) Resets integrator state to zero. __call____call__(data) Applies integral modification to input data.


```python
resetresetreset((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Resets integrator state to zero.


**Parameters:**
 — env_ids – The environment ids. Defaults to None, in which case all environments are considered.


```python
__call____call____call__((datadatadata::: torch.Tensortorch.Tensortorch.Tensor)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Applies integral modification to input data.


**Parameters:**
 — data – The data to integrate.


**Returns:**
 — Integral of input signal. Shape is the same as data.


```python
classclassclass isaaclab.utils.modifiers.isaaclab.utils.modifiers.isaaclab.utils.modifiers.IntegratorCfgIntegratorCfgIntegratorCfg[source][source][source]
```

Bases: ModifierCfgModifierCfg


Configuration parameters for an integrator modifier.


For more information, please check the IntegratorIntegrator class.


Attributes:


paramsparams The parameters to be passed to the function or callable class as keyword arguments. dtdt The time step of the integrator.


```python
paramsparamsparams::: dictdict[[[strstr,,, AnyAny]]]
```

The parameters to be passed to the function or callable class as keyword arguments. Defaults to an empty dictionary.


```python
dtdtdt::: floatfloat
```

The time step of the integrator.


```python
isaaclab.utils.modifiers.isaaclab.utils.modifiers.isaaclab.utils.modifiers.biasbiasbias((datadatadata::: torch.Tensortorch.Tensortorch.Tensor, valuevaluevalue::: floatfloatfloat)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Adds a uniform bias to the data.


**Parameters:**
 — data – The data to add bias to. value – Value of bias to add to data.


**Returns:**
 — Biased data. Shape is the same as data.


```python
isaaclab.utils.modifiers.isaaclab.utils.modifiers.isaaclab.utils.modifiers.clipclipclip((datadatadata::: torch.Tensortorch.Tensortorch.Tensor, boundsboundsbounds::: tuple[float | None, float | None]tupletuple[[[floatfloat ||| NoneNone,,, floatfloat ||| NoneNone]]])) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Clips the data to a minimum and maximum value.


**Parameters:**
 — data – The data to apply the clip to. bounds – A tuple containing the minimum and maximum values to clip data to. If the value is None, that bound is not applied.


**Returns:**
 — Clipped data. Shape is the same as data.


```python
isaaclab.utils.modifiers.isaaclab.utils.modifiers.isaaclab.utils.modifiers.scalescalescale((datadatadata::: torch.Tensortorch.Tensortorch.Tensor, multipliermultipliermultiplier::: floatfloatfloat)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Scales input data by a multiplier.


**Parameters:**
 — data – The data to apply the scale to. multiplier – Value to scale input by.


**Returns:**
 — Scaled data. Shape is the same as data.


## Noise operations


Sub-module containing different noise models implementations.


The noise models are implemented as functions that take in a tensor and a configuration and return a tensor
with the noise applied. These functions are then used in the
[NoiseCfg](#isaaclab.utils.noise.NoiseCfg)
 configuration class.


Usage:


```python
import torch
from isaaclab.utils.noise import AdditiveGaussianNoiseCfg

# create a random tensor
my_tensor = torch.rand(128, 128, device="cuda")

# create a noise configuration
cfg = AdditiveGaussianNoiseCfg(mean=0.0, std=1.0)

# apply the noise
my_noisified_tensor = cfg.func(my_tensor, cfg)

```


**
Classes:
**


| NoiseCfgNoiseCfg | Base configuration for a noise term. |

|---|---|

| ConstantNoiseCfgConstantNoiseCfg | Configuration for an additive constant noise term. |

| GaussianNoiseCfgGaussianNoiseCfg | Configuration for an additive gaussian noise term. |

| NoiseModelCfgNoiseModelCfg | Configuration for a noise model. |

| NoiseModelWithAdditiveBiasCfgNoiseModelWithAdditiveBiasCfg | Configuration for an additive gaussian noise with bias model. |

| UniformNoiseCfgUniformNoiseCfg | Configuration for a additive uniform noise term. |

| NoiseModelNoiseModel | Base class for noise models. |

| NoiseModelWithAdditiveBiasNoiseModelWithAdditiveBias | Noise model with an additive bias. |

| ConstantBiasNoiseCfgConstantBiasNoiseCfg | alias of ConstantNoiseCfgConstantNoiseCfg |

| AdditiveUniformNoiseCfgAdditiveUniformNoiseCfg | alias of UniformNoiseCfgUniformNoiseCfg |

| AdditiveGaussianNoiseCfgAdditiveGaussianNoiseCfg | alias of GaussianNoiseCfgGaussianNoiseCfg |


**
Functions:
**


| constant_noiseconstant_noise(data, cfg) | Applies a constant noise bias to a given data set. |

|---|---|

| gaussian_noisegaussian_noise(data, cfg) | Applies a gaussian noise to a given data set. |

| uniform_noiseuniform_noise(data, cfg) | Applies a uniform noise to a given data set. |


```python
classclassclass isaaclab.utils.noise.isaaclab.utils.noise.isaaclab.utils.noise.NoiseCfgNoiseCfgNoiseCfg[source][source][source]
```

Bases: objectobject


Base configuration for a noise term.


Attributes:


operationoperation The operation to apply the noise on the data.


```python
operationoperationoperation::: LiteralLiteral[[['add''add''add',,, 'scale''scale''scale',,, 'abs''abs''abs']]]
```

The operation to apply the noise on the data. Defaults to “add”.


```python
classclassclass isaaclab.utils.noise.isaaclab.utils.noise.isaaclab.utils.noise.ConstantNoiseCfgConstantNoiseCfgConstantNoiseCfg[source][source][source]
```

Bases: NoiseCfgNoiseCfg


Configuration for an additive constant noise term.


Attributes:


biasbias The bias to add. operationoperation The operation to apply the noise on the data.


```python
biasbiasbias::: torch.Tensortorch.Tensor ||| floatfloat
```

The bias to add. Defaults to 0.0.


```python
operationoperationoperation::: LiteralLiteral[[['add''add''add',,, 'scale''scale''scale',,, 'abs''abs''abs']]]
```

The operation to apply the noise on the data. Defaults to “add”.


```python
classclassclass isaaclab.utils.noise.isaaclab.utils.noise.isaaclab.utils.noise.GaussianNoiseCfgGaussianNoiseCfgGaussianNoiseCfg[source][source][source]
```

Bases: NoiseCfgNoiseCfg


Configuration for an additive gaussian noise term.


Attributes:


meanmean The mean of the noise. stdstd The standard deviation of the noise. operationoperation The operation to apply the noise on the data.


```python
meanmeanmean::: torch.Tensortorch.Tensor ||| floatfloat
```

The mean of the noise. Defaults to 0.0.


```python
stdstdstd::: torch.Tensortorch.Tensor ||| floatfloat
```

The standard deviation of the noise. Defaults to 1.0.


```python
operationoperationoperation::: LiteralLiteral[[['add''add''add',,, 'scale''scale''scale',,, 'abs''abs''abs']]]
```

The operation to apply the noise on the data. Defaults to “add”.


```python
classclassclass isaaclab.utils.noise.isaaclab.utils.noise.isaaclab.utils.noise.NoiseModelCfgNoiseModelCfgNoiseModelCfg[source][source][source]
```

Bases: objectobject


Configuration for a noise model.


Classes:


class_typeclass_type alias of NoiseModelNoiseModel


Attributes:


noise_cfgnoise_cfg The noise configuration to use.


```python
class_typeclass_typeclass_type
```

alias of NoiseModelNoiseModel


```python
noise_cfgnoise_cfgnoise_cfg::: NoiseCfgNoiseCfg
```

The noise configuration to use.


```python
classclassclass isaaclab.utils.noise.isaaclab.utils.noise.isaaclab.utils.noise.NoiseModelWithAdditiveBiasCfgNoiseModelWithAdditiveBiasCfgNoiseModelWithAdditiveBiasCfg[source][source][source]
```

Bases: NoiseModelCfgNoiseModelCfg


Configuration for an additive gaussian noise with bias model.


Attributes:


noise_cfgnoise_cfg The noise configuration to use. bias_noise_cfgbias_noise_cfg The noise configuration for the bias. sample_bias_per_componentsample_bias_per_component Whether to sample a separate bias for each data component.


Classes:


class_typeclass_type alias of NoiseModelWithAdditiveBiasNoiseModelWithAdditiveBias


```python
noise_cfgnoise_cfgnoise_cfg::: NoiseCfgNoiseCfg
```

The noise configuration to use.


```python
class_typeclass_typeclass_type
```

alias of NoiseModelWithAdditiveBiasNoiseModelWithAdditiveBias


```python
bias_noise_cfgbias_noise_cfgbias_noise_cfg::: NoiseCfgNoiseCfg
```

The noise configuration for the bias.


Based on this configuration, the bias is sampled at every reset of the noise model.


```python
sample_bias_per_componentsample_bias_per_componentsample_bias_per_component::: boolbool
```

Whether to sample a separate bias for each data component.


Defaults to True.


```python
classclassclass isaaclab.utils.noise.isaaclab.utils.noise.isaaclab.utils.noise.UniformNoiseCfgUniformNoiseCfgUniformNoiseCfg[source][source][source]
```

Bases: NoiseCfgNoiseCfg


Configuration for a additive uniform noise term.


Attributes:


n_minn_min The minimum value of the noise. n_maxn_max The maximum value of the noise. operationoperation The operation to apply the noise on the data.


```python
n_minn_minn_min::: torch.Tensortorch.Tensor ||| floatfloat
```

The minimum value of the noise. Defaults to -1.0.


```python
n_maxn_maxn_max::: torch.Tensortorch.Tensor ||| floatfloat
```

The maximum value of the noise. Defaults to 1.0.


```python
operationoperationoperation::: LiteralLiteral[[['add''add''add',,, 'scale''scale''scale',,, 'abs''abs''abs']]]
```

The operation to apply the noise on the data. Defaults to “add”.


```python
classclassclass isaaclab.utils.noise.isaaclab.utils.noise.isaaclab.utils.noise.NoiseModelNoiseModelNoiseModel[source][source][source]
```

Bases: objectobject


Base class for noise models.


Methods:


resetreset([env_ids]) Reset the noise model.


```python
resetresetreset((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Reset the noise model.


This method can be implemented by derived classes to reset the noise model. This is useful when implementing temporal noise models such as random walk.


**Parameters:**
 — env_ids – The environment ids to reset the noise model for. Defaults to None, in which case all environments are considered.


```python
classclassclass isaaclab.utils.noise.isaaclab.utils.noise.isaaclab.utils.noise.NoiseModelWithAdditiveBiasNoiseModelWithAdditiveBiasNoiseModelWithAdditiveBias[source][source][source]
```

Bases: NoiseModelNoiseModel


Noise model with an additive bias.


The bias term is sampled from a the specified distribution on reset.


Methods:


resetreset([env_ids]) Reset the noise model.


```python
resetresetreset((env_idsenv_idsenv_ids::: Sequence[int] | NoneSequenceSequence[[[intint]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Reset the noise model.


This method resets the bias term for the specified environments.


**Parameters:**
 — env_ids – The environment ids to reset the noise model for. Defaults to None, in which case all environments are considered.


```python
isaaclab.utils.noise.isaaclab.utils.noise.isaaclab.utils.noise.constant_noiseconstant_noiseconstant_noise((datadatadata::: torch.Tensortorch.Tensortorch.Tensor, cfgcfgcfg::: noise_cfg.ConstantNoiseCfgnoise_cfg.ConstantNoiseCfgnoise_cfg.ConstantNoiseCfg)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Applies a constant noise bias to a given data set.


**Parameters:**
 — data – The unmodified data set to apply noise to. cfg – The configuration parameters for constant noise.


**Returns:**
 — The data modified by the noise parameters provided.


```python
isaaclab.utils.noise.isaaclab.utils.noise.isaaclab.utils.noise.gaussian_noisegaussian_noisegaussian_noise((datadatadata::: torch.Tensortorch.Tensortorch.Tensor, cfgcfgcfg::: noise_cfg.GaussianNoiseCfgnoise_cfg.GaussianNoiseCfgnoise_cfg.GaussianNoiseCfg)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Applies a gaussian noise to a given data set.


**Parameters:**
 — data – The unmodified data set to apply noise to. cfg – The configuration parameters for gaussian noise.


**Returns:**
 — The data modified by the noise parameters provided.


```python
isaaclab.utils.noise.isaaclab.utils.noise.isaaclab.utils.noise.uniform_noiseuniform_noiseuniform_noise((datadatadata::: torch.Tensortorch.Tensortorch.Tensor, cfgcfgcfg::: noise_cfg.UniformNoiseCfgnoise_cfg.UniformNoiseCfgnoise_cfg.UniformNoiseCfg)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Applies a uniform noise to a given data set.


**Parameters:**
 — data – The unmodified data set to apply noise to. cfg – The configuration parameters for uniform noise.


**Returns:**
 — The data modified by the noise parameters provided.


```python
isaaclab.utils.noise.isaaclab.utils.noise.isaaclab.utils.noise.ConstantBiasNoiseCfgConstantBiasNoiseCfgConstantBiasNoiseCfg
```

alias of ConstantNoiseCfgConstantNoiseCfg


```python
isaaclab.utils.noise.isaaclab.utils.noise.isaaclab.utils.noise.AdditiveUniformNoiseCfgAdditiveUniformNoiseCfgAdditiveUniformNoiseCfg
```

alias of UniformNoiseCfgUniformNoiseCfg


```python
isaaclab.utils.noise.isaaclab.utils.noise.isaaclab.utils.noise.AdditiveGaussianNoiseCfgAdditiveGaussianNoiseCfgAdditiveGaussianNoiseCfg
```

alias of GaussianNoiseCfgGaussianNoiseCfg


## Seed operations


**
Functions:
**


| configure_seedconfigure_seed(seed[, torch_deterministic]) | Set seed across all random number generators (torch, numpy, random, warp). |

|---|---|


```python
isaaclab.utils.seed.isaaclab.utils.seed.isaaclab.utils.seed.configure_seedconfigure_seedconfigure_seed((seedseedseed::: int | Noneintint ||| NoneNone, torch_deterministictorch_deterministictorch_deterministic::: boolboolbool === FalseFalseFalse)) → int→→ intintint[source][source][source]
```

Set seed across all random number generators (torch, numpy, random, warp).


**Parameters:**
 — seed – The random seed value. If None, generates a random seed. torch_deterministic – If True, enables deterministic mode for torch operations.


**Returns:**
 — The seed value that was set.


## Sensor operations


**
Functions:
**


| convert_camera_intrinsics_to_usdconvert_camera_intrinsics_to_usd(...[, ...]) | Creates USD camera properties from camera intrinsics and resolution. |

|---|---|


```python
isaaclab.utils.sensors.isaaclab.utils.sensors.isaaclab.utils.sensors.convert_camera_intrinsics_to_usdconvert_camera_intrinsics_to_usdconvert_camera_intrinsics_to_usd((intrinsic_matrixintrinsic_matrixintrinsic_matrix::: list[float]listlist[[[floatfloat]]], widthwidthwidth::: intintint, heightheightheight::: intintint, focal_lengthfocal_lengthfocal_length::: float | Nonefloatfloat ||| NoneNone === NoneNoneNone)) → dict→→ dictdictdict[source][source][source]
```

Creates USD camera properties from camera intrinsics and resolution.


**Parameters:**
 — intrinsic_matrix – Intrinsic matrix of the camera in row-major format. The matrix is defined as [f_x, 0, c_x, 0, f_y, c_y, 0, 0, 1]. Shape is (9,). width – Width of the image (in pixels). height – Height of the image (in pixels). focal_length – Perspective focal length (in cm) used to calculate pixel size. Defaults to None, in which case, the focal length will be calculated as 1 / width.


**Returns:**
 — A dictionary of USD camera parameters for focal_length, horizontal_aperture, vertical_aperture, horizontal_aperture_offset, and vertical_aperture_offset.


## String operations


Sub-module containing utilities for transforming strings and regular expressions.


**
Functions:
**


| to_camel_caseto_camel_case(snake_str[, to]) | Converts a string from snake case to camel case. |

|---|---|

| to_snake_caseto_snake_case(camel_str) | Converts a string from camel case to snake case. |

| string_to_slicestring_to_slice(s) | Convert a string representation of a slice to a slice object. |

| is_lambda_expressionis_lambda_expression(name) | Checks if the input string is a lambda expression. |

| callable_to_stringcallable_to_string(value) | Converts a callable object to a string. |

| string_to_callablestring_to_callable(name) | Resolves the module and function names to return the function. |

| resolve_matching_namesresolve_matching_names(keys, list_of_strings) | Match a list of query regular expressions against a list of strings and return the matched indices and names. |

| resolve_matching_names_valuesresolve_matching_names_values(data, ...[, ...]) | Match a list of regular expressions in a dictionary against a list of strings and return the matched indices, names, and values. |

| find_unique_string_namefind_unique_string_name(initial_name, ...) | Find a unique string name based on the predicate function provided. |

| find_root_prim_path_from_regexfind_root_prim_path_from_regex(prim_path_regex) | Find the first prim above the regex pattern prim and its position. |


```python
isaaclab.utils.string.isaaclab.utils.string.isaaclab.utils.string.to_camel_caseto_camel_caseto_camel_case((snake_strsnake_strsnake_str::: strstrstr, tototo::: strstrstr === 'cC''cC''cC')) → str→→ strstrstr[source][source][source]
```

Converts a string from snake case to camel case.


**Parameters:**
 — snake_str – A string in snake case (i.e. with ‘_’) to – Convention to convert string to. Defaults to “cC”.


**Raises:**
 — ValueErrorValueError – Invalid input argument to, i.e. not “cC” or “CC”.


**Returns:**
 — A string in camel-case format.


```python
isaaclab.utils.string.isaaclab.utils.string.isaaclab.utils.string.to_snake_caseto_snake_caseto_snake_case((camel_strcamel_strcamel_str::: strstrstr)) → str→→ strstrstr[source][source][source]
```

Converts a string from camel case to snake case.


**Parameters:**
 — camel_str – A string in camel case.


**Returns:**
 — A string in snake case (i.e. with ‘_’)


```python
isaaclab.utils.string.isaaclab.utils.string.isaaclab.utils.string.string_to_slicestring_to_slicestring_to_slice((sss::: strstrstr))[source][source][source]
```

Convert a string representation of a slice to a slice object.


**Parameters:**
 — s – The string representation of the slice.


**Returns:**
 — The slice object.


```python
isaaclab.utils.string.isaaclab.utils.string.isaaclab.utils.string.is_lambda_expressionis_lambda_expressionis_lambda_expression((namenamename::: strstrstr)) → bool→→ boolboolbool[source][source][source]
```

Checks if the input string is a lambda expression.


**Parameters:**
 — name – The input string.


**Returns:**
 — Whether the input string is a lambda expression.


```python
isaaclab.utils.string.isaaclab.utils.string.isaaclab.utils.string.callable_to_stringcallable_to_stringcallable_to_string((valuevaluevalue::: CallableCallableCallable)) → str→→ strstrstr[source][source][source]
```

Converts a callable object to a string.


**Parameters:**
 — value – A callable object.


**Raises:**
 — ValueErrorValueError – When the input argument is not a callable object.


**Returns:**
 — A string representation of the callable object.


```python
isaaclab.utils.string.isaaclab.utils.string.isaaclab.utils.string.string_to_callablestring_to_callablestring_to_callable((namenamename::: strstrstr)) → Callable→→ CallableCallableCallable[source][source][source]
```

Resolves the module and function names to return the function.


**Parameters:**
 — name – The function name. The format should be ‘module:attribute_name’ or a lambda expression of format: ‘lambda x: x’.


**Raises:**
 — ValueErrorValueError – When the resolved attribute is not a function. ValueErrorValueError – When the module cannot be found.


**Returns:**
 — The function loaded from the module.


**Return type:**
 — Callable


```python
isaaclab.utils.string.isaaclab.utils.string.isaaclab.utils.string.resolve_matching_namesresolve_matching_namesresolve_matching_names((keyskeyskeys::: str | Sequence[str]strstr ||| SequenceSequence[[[strstr]]], list_of_stringslist_of_stringslist_of_strings::: Sequence[str]SequenceSequence[[[strstr]]], preserve_orderpreserve_orderpreserve_order::: boolboolbool === FalseFalseFalse)) → tuple[list[int], list[str]]→→ tuple[list[int], list[str]]tupletuple[[[listlist[[[intint]]],,, listlist[[[strstr]]]]]][source][source][source]
```

Match a list of query regular expressions against a list of strings and return the matched indices and names.


When a list of query regular expressions is provided, the function checks each target string against each query regular expression and returns the indices of the matched strings and the matched strings.


If the preserve_order is False, the ordering of the matched indices and names is the same as the order of the provided list of strings. This means that the ordering is dictated by the order of the target strings and not the order of the query regular expressions.


If the preserve_order is True, the ordering of the matched indices and names is the same as the order of the provided list of query regular expressions.


For example, consider the list of strings is [‘a’, ‘b’, ‘c’, ‘d’, ‘e’] and the regular expressions are [‘a|c’, ‘b’]. If preserve_order is False, then the function will return the indices of the matched strings and the strings as: ([0, 1, 2], [‘a’, ‘b’, ‘c’]). When preserve_order is True, it will return them as: ([0, 2, 1], [‘a’, ‘c’, ‘b’]).


> **Note** The function does not sort the indices. It returns the indices in the order they are found.


**Parameters:**
 — keys – A regular expression or a list of regular expressions to match the strings in the list. list_of_strings – A list of strings to match. preserve_order – Whether to preserve the order of the query keys in the returned values. Defaults to False.


**Returns:**
 — A tuple of lists containing the matched indices and names.


**Raises:**
 — ValueErrorValueError – When multiple matches are found for a string in the list. ValueErrorValueError – When not all regular expressions are matched.


```python
isaaclab.utils.string.isaaclab.utils.string.isaaclab.utils.string.resolve_matching_names_valuesresolve_matching_names_valuesresolve_matching_names_values((datadatadata::: dict[str, Any]dictdict[[[strstr,,, AnyAny]]], list_of_stringslist_of_stringslist_of_strings::: Sequence[str]SequenceSequence[[[strstr]]], preserve_orderpreserve_orderpreserve_order::: boolboolbool === FalseFalseFalse, strictstrictstrict::: boolboolbool === TrueTrueTrue)) → tuple[list[int], list[str], list[Any]]→→ tuple[list[int], list[str], list[Any]]tupletuple[[[listlist[[[intint]]],,, listlist[[[strstr]]],,, listlist[[[AnyAny]]]]]][source][source][source]
```

Match a list of regular expressions in a dictionary against a list of strings and return the matched indices, names, and values.


If the preserve_order is False, the ordering of the matched indices and names is the same as the order of the provided list of strings. This means that the ordering is dictated by the order of the target strings and not the order of the query regular expressions.


If the preserve_order is True, the ordering of the matched indices and names is the same as the order of the provided list of query regular expressions.


For example, consider the dictionary is {“a|d|e”: 1, “b|c”: 2}, the list of strings is [‘a’, ‘b’, ‘c’, ‘d’, ‘e’]. If preserve_order is False, then the function will return the indices of the matched strings, the matched strings, and the values as: ([0, 1, 2, 3, 4], [‘a’, ‘b’, ‘c’, ‘d’, ‘e’], [1, 2, 2, 1, 1]). When preserve_order is True, it will return them as: ([0, 3, 4, 1, 2], [‘a’, ‘d’, ‘e’, ‘b’, ‘c’], [1, 1, 1, 2, 2]).


**Parameters:**
 — data – A dictionary of regular expressions and values to match the strings in the list. list_of_strings – A list of strings to match. preserve_order – Whether to preserve the order of the query keys in the returned values. Defaults to False. strict – Whether to require that all keys in the dictionary get matched. Defaults to True.


**Returns:**
 — A tuple of lists containing the matched indices, names, and values.


**Raises:**
 — TypeErrorTypeError – When the input argument data is not a dictionary. ValueErrorValueError – When multiple matches are found for a string in the dictionary. ValueErrorValueError – When not all regular expressions in the data keys are matched (if strict is True).


```python
isaaclab.utils.string.isaaclab.utils.string.isaaclab.utils.string.find_unique_string_namefind_unique_string_namefind_unique_string_name((initial_nameinitial_nameinitial_name::: strstrstr, is_unique_fnis_unique_fnis_unique_fn::: Callable[[str], bool]CallableCallable[[[[[[strstr]]],,, boolbool]]])) → str→→ strstrstr[source][source][source]
```

Find a unique string name based on the predicate function provided. The string is appended with “_N”, where N is a natural number till the resultant string is unique. :param initial_name: The initial string name. :type initial_name: str :param is_unique_fn: The predicate function to validate against. :type is_unique_fn: Callable[[str], bool]


**Returns:**
 — A unique string based on input function.


**Return type:**
 — strstr


```python
isaaclab.utils.string.isaaclab.utils.string.isaaclab.utils.string.find_root_prim_path_from_regexfind_root_prim_path_from_regexfind_root_prim_path_from_regex((prim_path_regexprim_path_regexprim_path_regex::: strstrstr)) → tuple[str, int]→→ tuple[str, int]tupletuple[[[strstr,,, intint]]][source][source][source]
```

Find the first prim above the regex pattern prim and its position. :param prim_path_regex: full prim path including the regex pattern prim. :type prim_path_regex: str


**Returns:**
 — First position is the prim path to the parent of the regex prim.Second position represents the level of the regex prim in the USD stage tree representation.


**Return type:**
 — Tuple[strstr, intint]


## Timer operations


Sub-module for a timer class that can be used for performance measurements.


**
Exceptions:
**


| TimerErrorTimerError | A custom exception used to report errors in use of TimerTimer class. |

|---|---|


**
Classes:
**


| TimerTimer | A timer for performance measurements. |

|---|---|


```python
exceptionexceptionexception isaaclab.utils.timer.isaaclab.utils.timer.isaaclab.utils.timer.TimerErrorTimerErrorTimerError[source][source][source]
```

Bases: ExceptionException


A custom exception used to report errors in use of TimerTimer class.


```python
classclassclass isaaclab.utils.timer.isaaclab.utils.timer.isaaclab.utils.timer.TimerTimerTimer[source][source][source]
```

Bases: ContextDecoratorContextDecorator


A timer for performance measurements.


A class to keep track of time for performance measurement. It allows timing via context managers and decorators as well.


It uses the time.perf_counter function to measure time. This function returns the number of seconds since the epoch as a float. It has the highest resolution available on the system.


As a regular object:


import time from isaaclab.utils.timer import Timer timer = Timer() timer.start() time.sleep(1) print(1 <= timer.time_elapsed <= 2) # Output: True time.sleep(1) timer.stop() print(2 <= stopwatch.total_run_time) # Output: True


As a context manager:


import time from isaaclab.utils.timer import Timer with Timer() as timer: time.sleep(1) print(1 <= timer.time_elapsed <= 2) # Output: True


Reference: https://gist.github.com/sumeet/1123871https://gist.github.com/sumeet/1123871


Attributes:


timing_infotiming_info Dictionary for storing the elapsed time per timer instances globally. time_elapsedtime_elapsed The number of seconds that have elapsed since this timer started timing. total_run_timetotal_run_time The number of seconds that elapsed from when the timer started to when it ended.


Methods:


__init____init__([msg, name]) Initializes the timer. startstart() Start timing. stopstop() Stop timing. get_timer_infoget_timer_info(name) Retrieves the time logged in the global dictionary


```python
timing_infotiming_infotiming_info::: ClassVarClassVar[[[dictdict[[[strstr,,, floatfloat]]]]]] === {}{}
```

Dictionary for storing the elapsed time per timer instances globally.


This dictionary logs the timer information. The keys are the names given to the timer class at its initialization. If no name is passed to the constructor, no time is recorded in the dictionary.


```python
__init____init____init__((msgmsgmsg::: str | Nonestrstr ||| NoneNone === NoneNoneNone, namenamename::: str | Nonestrstr ||| NoneNone === NoneNoneNone))[source][source][source]
```

Initializes the timer.


**Parameters:**
 — msg – The message to display when using the timer class in a context manager. Defaults to None. name – The name to use for logging times in a global dictionary. Defaults to None.


```python
propertypropertyproperty time_elapsedtime_elapsedtime_elapsed::: floatfloat
```

The number of seconds that have elapsed since this timer started timing.


> **Note** This is used for checking how much time has elapsed while the timer is still running.


```python
propertypropertyproperty total_run_timetotal_run_timetotal_run_time::: floatfloat
```

The number of seconds that elapsed from when the timer started to when it ended.


```python
startstartstart(())[source][source][source]
```

Start timing.


```python
stopstopstop(())[source][source][source]
```

Stop timing.


```python
staticstaticstatic get_timer_infoget_timer_infoget_timer_info((namenamename::: strstrstr)) → float→→ floatfloatfloat[source][source][source]
```


```python
Retrieves the time logged in the global dictionary
```

based on name.


**Parameters:**
 — name – Name of the the entry to be retrieved.


**Raises:**
 — TimerErrorTimerError – If name doesn’t exist in the log.


**Returns:**
 — A float containing the time logged if the name exists.


## Type operations


Sub-module for different data types.


**
Classes:
**


| ArticulationActionsArticulationActions | Data container to store articulation's joints actions. |

|---|---|


```python
classclassclass isaaclab.utils.types.isaaclab.utils.types.isaaclab.utils.types.ArticulationActionsArticulationActionsArticulationActions[source][source][source]
```

Bases: objectobject


Data container to store articulation’s joints actions.


This class is used to store the actions of the joints of an articulation. It is used to store the joint positions, velocities, efforts, and indices.


If the actions are not provided, the values are set to None.


Attributes:


joint_positionsjoint_positions The joint positions of the articulation. joint_velocitiesjoint_velocities The joint velocities of the articulation. joint_effortsjoint_efforts The joint efforts of the articulation. joint_indicesjoint_indices The joint indices of the articulation.


Methods:


__init____init__([joint_positions, ...])


```python
joint_positionsjoint_positionsjoint_positions::: torch.Tensortorch.Tensor ||| NoneNone === NoneNone
```

The joint positions of the articulation. Defaults to None.


```python
joint_velocitiesjoint_velocitiesjoint_velocities::: torch.Tensortorch.Tensor ||| NoneNone === NoneNone
```

The joint velocities of the articulation. Defaults to None.


```python
__init____init____init__((joint_positionsjoint_positionsjoint_positions::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone, joint_velocitiesjoint_velocitiesjoint_velocities::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone, joint_effortsjoint_effortsjoint_efforts::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone, joint_indicesjoint_indicesjoint_indices::: torch.Tensor | Sequence[int] | slice | Nonetorch.Tensortorch.Tensor ||| SequenceSequence[[[intint]]] ||| sliceslice ||| NoneNone === NoneNoneNone)) → None→→ NoneNoneNone
```


```python
joint_effortsjoint_effortsjoint_efforts::: torch.Tensortorch.Tensor ||| NoneNone === NoneNone
```

The joint efforts of the articulation. Defaults to None.


```python
joint_indicesjoint_indicesjoint_indices::: torch.Tensortorch.Tensor ||| SequenceSequence[[[intint]]] ||| sliceslice ||| NoneNone === NoneNone
```

The joint indices of the articulation. Defaults to None.


If the joint indices are a slice, this indicates that the indices are continuous and correspond to all the joints of the articulation. We use a slice to make the indexing more efficient.


## Version operations


Utility functions for versioning.


**
Functions:
**


| get_isaac_sim_versionget_isaac_sim_version() | Get the Isaac Sim version as a Version object, cached for performance. |

|---|---|

| compare_versionscompare_versions(v1, v2) | Compare two version strings and return the comparison result. |


```python
isaaclab.utils.version.isaaclab.utils.version.isaaclab.utils.version.get_isaac_sim_versionget_isaac_sim_versionget_isaac_sim_version(()) → Version→→ VersionVersionVersion[source][source][source]
```

Get the Isaac Sim version as a Version object, cached for performance.


This function wraps isaacsim.core.version.get_version()isaacsim.core.version.get_version() and caches the result to avoid repeated file I/O operations. The underlying Isaac Sim function reads from a file each time it’s called, which can be slow when called frequently.


**Returns:**
 — A packaging.version.Version object representing the Isaac Sim version. This object supports rich comparison operators (<, <=, >, >=, ==, !=).


Example


>>> from isaaclab.utils import get_isaac_sim_version >>> from packaging.version import Version >>> >>> isaac_version = get_isaac_sim_version() >>> print(isaac_version) 5.0.0 >>> >>> # Natural version comparisons >>> if isaac_version >= Version("5.0.0"): ... print("Using Isaac Sim 5.0 or later") >>> >>> # Access components >>> print(isaac_version.major, isaac_version.minor, isaac_version.micro) 5 0 0


```python
isaaclab.utils.version.isaaclab.utils.version.isaaclab.utils.version.compare_versionscompare_versionscompare_versions((v1v1v1::: strstrstr, v2v2v2::: strstrstr)) → int→→ intintint[source][source][source]
```

Compare two version strings and return the comparison result.


The version strings are expected to be in the format “x.y.z” where x, y, and z are integers. The version strings are compared lexicographically.


> **Note** This function is provided for backward compatibility. For new code, prefer using packaging.version.Version objects directly with comparison operators (<, <=, >, >=, ==, !=).


**Parameters:**
 — v1 – The first version string. v2 – The second version string.


**Returns:**
 — 1 if v1 is greater -1 if v2 is greater 0 if v1 and v2 are equal


**Return type:**
 — An integer indicating the comparison result


Example


>>> from isaaclab.utils import compare_versions >>> compare_versions("5.0.0", "4.5.0") 1 >>> compare_versions("4.5.0", "5.0.0") -1 >>> compare_versions("5.0.0", "5.0.0") 0 >>> >>> # Better: use Version objects directly >>> from packaging.version import Version >>> Version("5.0.0") > Version("4.5.0") True


## Warp operations


Sub-module containing operations based on warp.


**
Functions:
**


| convert_to_warp_meshconvert_to_warp_mesh(points, indices, device) | Create a warp mesh object with a mesh defined from vertices and triangles. |

|---|---|

| raycast_dynamic_meshesraycast_dynamic_meshes(ray_starts, ...[, ...]) | Performs ray-casting against multiple, dynamic meshes. |

| raycast_meshraycast_mesh(ray_starts, ray_directions, mesh) | Performs ray-casting against a mesh. |

| raycast_single_meshraycast_single_mesh(ray_starts, ...[, ...]) | Performs ray-casting against a mesh. |


```python
isaaclab.utils.warp.isaaclab.utils.warp.isaaclab.utils.warp.convert_to_warp_meshconvert_to_warp_meshconvert_to_warp_mesh((pointspointspoints::: ndarrayndarrayndarray, indicesindicesindices::: ndarrayndarrayndarray, devicedevicedevice::: strstrstr)) → warp.Mesh→→ warp.Meshwarp.Meshwarp.Mesh[source][source][source]
```

Create a warp mesh object with a mesh defined from vertices and triangles.


**Parameters:**
 — points – The vertices of the mesh. Shape is (N, 3), where N is the number of vertices. indices – The triangles of the mesh as references to vertices for each triangle. Shape is (M, 3), where M is the number of triangles / faces. device – The device to use for the mesh.


**Returns:**
 — The warp mesh object.


```python
isaaclab.utils.warp.isaaclab.utils.warp.isaaclab.utils.warp.raycast_dynamic_meshesraycast_dynamic_meshesraycast_dynamic_meshes((ray_startsray_startsray_starts::: torch.Tensortorch.Tensortorch.Tensor, ray_directionsray_directionsray_directions::: torch.Tensortorch.Tensortorch.Tensor, mesh_ids_wpmesh_ids_wpmesh_ids_wp::: wp.Arraywp.Arraywp.Array, mesh_positions_wmesh_positions_wmesh_positions_w::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone, mesh_orientations_wmesh_orientations_wmesh_orientations_w::: torch.Tensor | Nonetorch.Tensortorch.Tensor ||| NoneNone === NoneNoneNone, max_distmax_distmax_dist::: floatfloatfloat === 1000000.01000000.01000000.0, return_distancereturn_distancereturn_distance::: boolboolbool === FalseFalseFalse, return_normalreturn_normalreturn_normal::: boolboolbool === FalseFalseFalse, return_face_idreturn_face_idreturn_face_id::: boolboolbool === FalseFalseFalse, return_mesh_idreturn_mesh_idreturn_mesh_id::: boolboolbool === FalseFalseFalse)) → tuple[torch.Tensor, torch.Tensor | None, torch.Tensor | None, torch.Tensor | None, torch.Tensor | None]→→ tuple[torch.Tensor, torch.Tensor | None, torch.Tensor | None, torch.Tensor | None, torch.Tensor | None]tupletuple[[[torch.Tensortorch.Tensor,,, torch.Tensortorch.Tensor ||| NoneNone,,, torch.Tensortorch.Tensor ||| NoneNone,,, torch.Tensortorch.Tensor ||| NoneNone,,, torch.Tensortorch.Tensor ||| NoneNone]]][source][source][source]
```

Performs ray-casting against multiple, dynamic meshes.


Note that the ray_starts and ray_directions, and ray_hits should have compatible shapes and data types to ensure proper execution. Additionally, they all must be in the same frame.


If mesh positions and rotations are provided, they need to have to have the same shape as the number of meshes.


**Parameters:**
 — ray_starts – The starting position of the rays. Shape (B, N, 3). ray_directions – The ray directions for each ray. Shape (B, N, 3). mesh_ids_wp – The warp mesh ids to ray-cast against. Length (B, M). mesh_positions_w – The world positions of the meshes. Shape (B, M, 3). mesh_orientations_w – The world orientation as quaternion (wxyz) format. Shape (B, M, 4). max_dist – The maximum distance to ray-cast. Defaults to 1e6. return_distance – Whether to return the distance of the ray until it hits the mesh. Defaults to False. return_normal – Whether to return the normal of the mesh face the ray hits. Defaults to False. return_face_id – Whether to return the face id of the mesh face the ray hits. Defaults to False. return_mesh_id – Whether to return the mesh id of the mesh face the ray hits. Defaults to False. NOTE: the type of the returned tensor is torch.int16, so you can’t have more than 32767 meshes.


**Returns:**
 — The ray hit position. Shape (B, N, 3).The returned tensor contains float('inf') for missed hits. The ray hit distance. Shape (B, N,).Will only return if return_distance is True, else returns None. The returned tensor contains float('inf') for missed hits. The ray hit normal. Shape (B, N, 3).Will only return if return_normal is True else returns None. The returned tensor contains float('inf') for missed hits. The ray hit face id. Shape (B, N,).Will only return if return_face_id is True else returns None. The returned tensor contains int(-1) for missed hits. The ray hit mesh id. Shape (B, N,).Will only return if return_mesh_id is True else returns None. The returned tensor contains -1 for missed hits.


```python
isaaclab.utils.warp.isaaclab.utils.warp.isaaclab.utils.warp.raycast_meshraycast_meshraycast_mesh((ray_startsray_startsray_starts::: torch.Tensortorch.Tensortorch.Tensor, ray_directionsray_directionsray_directions::: torch.Tensortorch.Tensortorch.Tensor, meshmeshmesh::: wp.Meshwp.Meshwp.Mesh, max_distmax_distmax_dist::: floatfloatfloat === 1000000.01000000.01000000.0, return_distancereturn_distancereturn_distance::: boolboolbool === FalseFalseFalse, return_normalreturn_normalreturn_normal::: boolboolbool === FalseFalseFalse, return_face_idreturn_face_idreturn_face_id::: boolboolbool === FalseFalseFalse)) → tuple[torch.Tensor, torch.Tensor | None, torch.Tensor | None, torch.Tensor | None]→→ tuple[torch.Tensor, torch.Tensor | None, torch.Tensor | None, torch.Tensor | None]tupletuple[[[torch.Tensortorch.Tensor,,, torch.Tensortorch.Tensor ||| NoneNone,,, torch.Tensortorch.Tensor ||| NoneNone,,, torch.Tensortorch.Tensor ||| NoneNone]]][source][source][source]
```

Performs ray-casting against a mesh.


Note that the ray_starts and ray_directions, and ray_hits should have compatible shapes and data types to ensure proper execution. Additionally, they all must be in the same frame.


**Parameters:**
 — ray_starts – The starting position of the rays. Shape (N, 3). ray_directions – The ray directions for each ray. Shape (N, 3). mesh – The warp mesh to ray-cast against. max_dist – The maximum distance to ray-cast. Defaults to 1e6. return_distance – Whether to return the distance of the ray until it hits the mesh. Defaults to False. return_normal – Whether to return the normal of the mesh face the ray hits. Defaults to False. return_face_id – Whether to return the face id of the mesh face the ray hits. Defaults to False.


**Returns:**
 — The ray hit position. Shape (N, 3).The returned tensor contains float('inf') for missed hits. The ray hit distance. Shape (N,).Will only return if return_distance is True, else returns None. The returned tensor contains float('inf') for missed hits. The ray hit normal. Shape (N, 3).Will only return if return_normal is True else returns None. The returned tensor contains float('inf') for missed hits. The ray hit face id. Shape (N,).Will only return if return_face_id is True else returns None. The returned tensor contains int(-1) for missed hits.


```python
isaaclab.utils.warp.isaaclab.utils.warp.isaaclab.utils.warp.raycast_single_meshraycast_single_meshraycast_single_mesh((ray_startsray_startsray_starts::: torch.Tensortorch.Tensortorch.Tensor, ray_directionsray_directionsray_directions::: torch.Tensortorch.Tensortorch.Tensor, mesh_idmesh_idmesh_id::: intintint, max_distmax_distmax_dist::: floatfloatfloat === 1000000.01000000.01000000.0, return_distancereturn_distancereturn_distance::: boolboolbool === FalseFalseFalse, return_normalreturn_normalreturn_normal::: boolboolbool === FalseFalseFalse, return_face_idreturn_face_idreturn_face_id::: boolboolbool === FalseFalseFalse)) → tuple[torch.Tensor, torch.Tensor | None, torch.Tensor | None, torch.Tensor | None]→→ tuple[torch.Tensor, torch.Tensor | None, torch.Tensor | None, torch.Tensor | None]tupletuple[[[torch.Tensortorch.Tensor,,, torch.Tensortorch.Tensor ||| NoneNone,,, torch.Tensortorch.Tensor ||| NoneNone,,, torch.Tensortorch.Tensor ||| NoneNone]]][source][source][source]
```

Performs ray-casting against a mesh.


Note that the ray_starts and ray_directions, and ray_hits should have compatible shapes and data types to ensure proper execution. Additionally, they all must be in the same frame.


**Parameters:**
 — ray_starts – The starting position of the rays. Shape (B, N, 3). ray_directions – The ray directions for each ray. Shape (B, N, 3). mesh_id – The warp mesh id to ray-cast against. max_dist – The maximum distance to ray-cast. Defaults to 1e6. return_distance – Whether to return the distance of the ray until it hits the mesh. Defaults to False. return_normal – Whether to return the normal of the mesh face the ray hits. Defaults to False. return_face_id – Whether to return the face id of the mesh face the ray hits. Defaults to False.


**Returns:**
 — The ray hit position. Shape (B, N, 3).The returned tensor contains float('inf') for missed hits. The ray hit distance. Shape (B, N,).Will only return if return_distance is True, else returns None. The returned tensor contains float('inf') for missed hits. The ray hit normal. Shape (B, N, 3).Will only return if return_normal is True else returns None. The returned tensor contains float('inf') for missed hits. The ray hit face id. Shape (B, N,).Will only return if return_face_id is True else returns None. The returned tensor contains int(-1) for missed hits.


