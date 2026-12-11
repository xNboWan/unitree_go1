# isaaclab.devices


# isaaclab.devices


Sub-package providing interfaces to different teleoperation devices.


Currently, the following categories of devices are supported:


- **Keyboard**: Standard keyboard with WASD and arrow keys.

- **Spacemouse**: 3D mouse with 6 degrees of freedom.

- **Gamepad**: Gamepad with 2D two joysticks and buttons. Example: Xbox controller.

- **OpenXR**: Uses hand tracking of index/thumb tip avg to drive the target pose. Gripping is done with pinching.

- **Haply**: Haptic device (Inverse3 + VerseGrip) with position, orientation tracking and force feedback.


All device interfaces inherit from the
[DeviceBase](#isaaclab.devices.DeviceBase)
 class, which provides a
common interface for all devices. The device interface reads the input data when
the
[DeviceBase.advance()](#isaaclab.devices.DeviceBase.advance)
 method is called. It also provides the function
[DeviceBase.add_callback()](#isaaclab.devices.DeviceBase.add_callback)

to add user-defined callback functions to be called when a particular input is pressed from
the peripheral device.


Classes


| DeviceBaseDeviceBase | An interface class for teleoperation devices. |

|---|---|

| RetargeterBaseRetargeterBase | Base interface for input data retargeting. |

| Se2Gamepad | A gamepad controller for sending SE(2) commands as velocity commands. |

| Se3Gamepad | A gamepad controller for sending SE(3) commands as delta poses and binary command (open/close). |

| Se2Keyboard | A keyboard controller for sending SE(2) commands as velocity commands. |

| Se3Keyboard | A keyboard controller for sending SE(3) commands as delta poses and binary command (open/close). |

| Se2SpaceMouse | A space-mouse controller for sending SE(2) commands as delta poses. |

| Se3SpaceMouse | A space-mouse controller for sending SE(3) commands as delta poses. |

| HaplyDevice | A Haply device controller for sending SE(3) commands with force feedback. |

| OpenXRDevice | An OpenXR-powered device for teleoperation and interaction. |

| ManusVive | Manus gloves and Vive trackers for teleoperation and interaction. |

| isaaclab.devices.openxr.retargeters.GripperRetargeter | Retargeter specifically for gripper control based on hand tracking data. |

| isaaclab.devices.openxr.retargeters.Se3AbsRetargeter | Retargets OpenXR hand tracking data to end-effector commands using absolute positioning. |

| isaaclab.devices.openxr.retargeters.Se3RelRetargeter | Retargets OpenXR hand tracking data to end-effector commands using relative positioning. |

| isaaclab.devices.openxr.retargeters.GR1T2Retargeter | Retargets OpenXR hand tracking data to GR1T2 hand end-effector commands. |


Modules


| isaaclab.devices.openxr.retargeters | Retargeters for mapping input device data to robot commands. |

|---|---|


## Device Base


```python
classclassclass isaaclab.devices.isaaclab.devices.isaaclab.devices.DeviceBaseDeviceBaseDeviceBase[source][source][source]
```

An interface class for teleoperation devices.


Derived classes have two implementation options:


1. Override _get_raw_data() and use the base advance() implementation: This approach is suitable for devices that want to leverage the built-in retargeting logic but only need to customize the raw data acquisition.

2. Override advance() completely: This approach gives full control over the command generation process, and _get_raw_data() can be ignored entirely.


Methods:


__init____init__([retargeters]) Initialize the teleoperation interface. resetreset() Reset the internals. add_callbackadd_callback(key, func) Add additional functions to bind keyboard. advanceadvance() Process current device state and return control commands.


Classes:


TrackingTargetTrackingTarget Standard tracking targets shared across devices. MotionControllerDataRowIndexMotionControllerDataRowIndex Rows in the motion-controller 2x7 array. MotionControllerInputIndexMotionControllerInputIndex Indices in the motion-controller input row.


```python
__init____init____init__((retargetersretargetersretargeters::: list[RetargeterBase] | Nonelistlist[[[RetargeterBaseRetargeterBase]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Initialize the teleoperation interface.


**Parameters:**
 — retargeters – List of components that transform device data into robot commands. If None or empty list, the device will output its native data format.


```python
abstractmethodabstractmethodabstractmethod resetresetreset(())[source][source][source]
```

Reset the internals.


```python
abstractmethodabstractmethodabstractmethod add_callbackadd_callbackadd_callback((keykeykey::: AnyAnyAny, funcfuncfunc::: CallableCallableCallable))[source][source][source]
```

Add additional functions to bind keyboard.


**Parameters:**
 — key – The button to check against. func – The function to call when key is pressed. The callback function should not take any arguments.


```python
advanceadvanceadvance(()) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Process current device state and return control commands.


This method retrieves raw data from the device and optionally applies retargeting to convert it to robot commands.


Derived classes can either: 1. Override _get_raw_data() and use this base implementation, or 2. Override this method completely for custom command processing


**Returns:**
 — When no retargeters are configured, returns raw device data in its native format. When retargeters are configured, returns a torch.Tensor containing the concatenated outputs from all retargeters.


```python
classclassclass TrackingTargetTrackingTargetTrackingTarget[source][source][source]
```

Standard tracking targets shared across devices.


```python
classclassclass MotionControllerDataRowIndexMotionControllerDataRowIndexMotionControllerDataRowIndex[source][source][source]
```

Rows in the motion-controller 2x7 array.


```python
classclassclass MotionControllerInputIndexMotionControllerInputIndexMotionControllerInputIndex[source][source][source]
```

Indices in the motion-controller input row.


## Retargeter Base


```python
classclassclass isaaclab.devices.isaaclab.devices.isaaclab.devices.RetargeterBaseRetargeterBaseRetargeterBase[source][source][source]
```

Base interface for input data retargeting.


This abstract class defines the interface for components that transform raw device data into robot control commands. Implementations can handle various types of transformations including: - Hand joint data to end-effector poses - Input device commands to robot movements - Sensor data to control signals


Methods:


__init____init__(cfg) Initialize the retargeter. retargetretarget(data) Retarget input data to desired output format. get_requirementsget_requirements() Return the list of required data features for this retargeter.


Classes:


RequirementRequirement Features a retargeter may require from a device's raw data feed.


```python
__init____init____init__((cfgcfgcfg::: RetargeterCfgRetargeterCfgRetargeterCfg))[source][source][source]
```

Initialize the retargeter.


**Parameters:**
 — cfg – Configuration for the retargeter


```python
classclassclass RequirementRequirementRequirement[source][source][source]
```

Features a retargeter may require from a device’s raw data feed.


```python
abstractmethodabstractmethodabstractmethod retargetretargetretarget((datadatadata::: AnyAnyAny)) → Any→→ AnyAnyAny[source][source][source]
```

Retarget input data to desired output format.


**Parameters:**
 — data – Raw input data to be transformed


**Returns:**
 — Retargeted data in implementation-specific format


```python
get_requirementsget_requirementsget_requirements(()) → list[Requirement]→→ list[Requirement]listlist[[[RequirementRequirement]]][source][source][source]
```

Return the list of required data features for this retargeter.


Defaults to requesting all available features for backward compatibility. Implementations should override to narrow to only what they need.


## Game Pad


```python
classclassclass isaaclab.devices.isaaclab.devices.isaaclab.devices.Se2GamepadSe2GamepadSe2Gamepad[source][source][source]
```

Bases: DeviceBaseDeviceBase


A gamepad controller for sending SE(2) commands as velocity commands.


This class is designed to provide a gamepad controller for mobile base (such as quadrupeds). It uses the Omniverse gamepad interface to listen to gamepad events and map them to robot’s task-space commands.


The command comprises of the base linear and angular velocity: \((v_x, v_y, \omega_z)\).


```python
Key bindings:
```

Command Key (+ve axis) Key (-ve axis) Move along x-axis left stick up left stick down Move along y-axis left stick right left stick left Rotate along z-axis right stick right right stick left


> **See also** The official documentation for the gamepad interface: Carb Gamepad InterfaceCarb Gamepad Interface.


Methods:


__init__(cfg) Initialize the gamepad layer. reset() Reset the internals. add_callback(key, func) Add additional functions to bind gamepad. advance() Provides the result from gamepad event state.


Classes:


MotionControllerDataRowIndex Rows in the motion-controller 2x7 array. MotionControllerInputIndex Indices in the motion-controller input row. TrackingTarget Standard tracking targets shared across devices.


```python
__init____init____init__((cfgcfgcfg::: Se2GamepadCfgSe2GamepadCfgSe2GamepadCfg))[source][source][source]
```

Initialize the gamepad layer.


**Parameters:**
 — v_x_sensitivity – Magnitude of linear velocity along x-direction scaling. Defaults to 1.0. v_y_sensitivity – Magnitude of linear velocity along y-direction scaling. Defaults to 1.0. omega_z_sensitivity – Magnitude of angular velocity along z-direction scaling. Defaults to 1.0. dead_zone – Magnitude of dead zone for gamepad. An event value from the gamepad less than this value will be ignored. Defaults to 0.01.


```python
resetresetreset(())[source][source][source]
```

Reset the internals.


```python
add_callbackadd_callbackadd_callback((keykeykey::: carb.input.GamepadInputcarb.input.GamepadInputcarb.input.GamepadInput, funcfuncfunc::: CallableCallableCallable))[source][source][source]
```

Add additional functions to bind gamepad.


A list of available gamepad keys are present in the carb documentationcarb documentation.


**Parameters:**
 — key – The gamepad button to check against. func – The function to call when key is pressed. The callback function should not take any arguments.


```python
advanceadvanceadvance(()) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Provides the result from gamepad event state.


**Returns:**
 — A tensor containing the linear (x,y) and angular velocity (z).


```python
classclassclass MotionControllerDataRowIndexMotionControllerDataRowIndexMotionControllerDataRowIndex
```

Bases: EnumEnum


Rows in the motion-controller 2x7 array.


```python
classclassclass MotionControllerInputIndexMotionControllerInputIndexMotionControllerInputIndex
```

Bases: EnumEnum


Indices in the motion-controller input row.


```python
classclassclass TrackingTargetTrackingTargetTrackingTarget
```

Bases: EnumEnum


Standard tracking targets shared across devices.


```python
classclassclass isaaclab.devices.isaaclab.devices.isaaclab.devices.Se3GamepadSe3GamepadSe3Gamepad[source][source][source]
```

Bases: DeviceBaseDeviceBase


A gamepad controller for sending SE(3) commands as delta poses and binary command (open/close).


This class is designed to provide a gamepad controller for a robotic arm with a gripper. It uses the gamepad interface to listen to gamepad events and map them to the robot’s task-space commands.


The command comprises of two parts:


- delta pose: a 6D vector of (x, y, z, roll, pitch, yaw) in meters and radians.

- gripper: a binary command to open or close the gripper.


```python
Stick and Button bindings:
```

Description Stick/Button (+ve axis) Stick/Button (-ve axis) Toggle gripper(open/close) X Button X Button Move along x-axis Left Stick Up Left Stick Down Move along y-axis Left Stick Left Left Stick Right Move along z-axis Right Stick Up Right Stick Down Rotate along x-axis D-Pad Left D-Pad Right Rotate along y-axis D-Pad Down D-Pad Up Rotate along z-axis Right Stick Left Right Stick Right


> **See also** The official documentation for the gamepad interface: Carb Gamepad InterfaceCarb Gamepad Interface.


Methods:


__init__(cfg) Initialize the gamepad layer. reset() Reset the internals. add_callback(key, func) Add additional functions to bind gamepad. advance() Provides the result from gamepad event state.


Classes:


MotionControllerDataRowIndex Rows in the motion-controller 2x7 array. MotionControllerInputIndex Indices in the motion-controller input row. TrackingTarget Standard tracking targets shared across devices.


```python
__init____init____init__((cfgcfgcfg::: Se3GamepadCfgSe3GamepadCfgSe3GamepadCfg))[source][source][source]
```

Initialize the gamepad layer.


**Parameters:**
 — cfg – Configuration object for gamepad settings.


```python
resetresetreset(())[source][source][source]
```

Reset the internals.


```python
add_callbackadd_callbackadd_callback((keykeykey::: carb.input.GamepadInputcarb.input.GamepadInputcarb.input.GamepadInput, funcfuncfunc::: CallableCallableCallable))[source][source][source]
```

Add additional functions to bind gamepad.


A list of available gamepad keys are present in the carb documentationcarb documentation.


**Parameters:**
 — key – The gamepad button to check against. func – The function to call when key is pressed. The callback function should not take any arguments.


```python
advanceadvanceadvance(()) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Provides the result from gamepad event state.


**Returns:**
 — A 7-element tensor containing: delta pose: First 6 elements as [x, y, z, rx, ry, rz] in meters and radians. gripper command: Last element as a binary value (+1.0 for open, -1.0 for close).


**Return type:**
 — torch.Tensortorch.Tensor


```python
classclassclass MotionControllerDataRowIndexMotionControllerDataRowIndexMotionControllerDataRowIndex
```

Bases: EnumEnum


Rows in the motion-controller 2x7 array.


```python
classclassclass MotionControllerInputIndexMotionControllerInputIndexMotionControllerInputIndex
```

Bases: EnumEnum


Indices in the motion-controller input row.


```python
classclassclass TrackingTargetTrackingTargetTrackingTarget
```

Bases: EnumEnum


Standard tracking targets shared across devices.


## Keyboard


```python
classclassclass isaaclab.devices.isaaclab.devices.isaaclab.devices.Se2KeyboardSe2KeyboardSe2Keyboard[source][source][source]
```

Bases: DeviceBaseDeviceBase


A keyboard controller for sending SE(2) commands as velocity commands.


This class is designed to provide a keyboard controller for mobile base (such as quadrupeds). It uses the Omniverse keyboard interface to listen to keyboard events and map them to robot’s task-space commands.


The command comprises of the base linear and angular velocity: \((v_x, v_y, \omega_z)\).


```python
Key bindings:
```

Command Key (+ve axis) Key (-ve axis) Move along x-axis Numpad 8 / Arrow Up Numpad 2 / Arrow Down Move along y-axis Numpad 4 / Arrow Right Numpad 6 / Arrow Left Rotate along z-axis Numpad 7 / Z Numpad 9 / X


> **See also** The official documentation for the keyboard interface: Carb Keyboard InterfaceCarb Keyboard Interface.


Methods:


__init__(cfg) Initialize the keyboard layer. reset() Reset the internals. add_callback(key, func) Add additional functions to bind keyboard. advance() Provides the result from keyboard event state.


Classes:


MotionControllerDataRowIndex Rows in the motion-controller 2x7 array. MotionControllerInputIndex Indices in the motion-controller input row. TrackingTarget Standard tracking targets shared across devices.


```python
__init____init____init__((cfgcfgcfg::: Se2KeyboardCfgSe2KeyboardCfgSe2KeyboardCfg))[source][source][source]
```

Initialize the keyboard layer.


**Parameters:**
 — v_x_sensitivity – Magnitude of linear velocity along x-direction scaling. Defaults to 0.8. v_y_sensitivity – Magnitude of linear velocity along y-direction scaling. Defaults to 0.4. omega_z_sensitivity – Magnitude of angular velocity along z-direction scaling. Defaults to 1.0.


```python
resetresetreset(())[source][source][source]
```

Reset the internals.


```python
add_callbackadd_callbackadd_callback((keykeykey::: strstrstr, funcfuncfunc::: CallableCallableCallable))[source][source][source]
```

Add additional functions to bind keyboard.


A list of available keys are present in the carb documentationcarb documentation.


**Parameters:**
 — key – The keyboard button to check against. func – The function to call when key is pressed. The callback function should not take any arguments.


```python
advanceadvanceadvance(()) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Provides the result from keyboard event state.


**Returns:**
 — Tensor containing the linear (x,y) and angular velocity (z).


```python
classclassclass MotionControllerDataRowIndexMotionControllerDataRowIndexMotionControllerDataRowIndex
```

Bases: EnumEnum


Rows in the motion-controller 2x7 array.


```python
classclassclass MotionControllerInputIndexMotionControllerInputIndexMotionControllerInputIndex
```

Bases: EnumEnum


Indices in the motion-controller input row.


```python
classclassclass TrackingTargetTrackingTargetTrackingTarget
```

Bases: EnumEnum


Standard tracking targets shared across devices.


```python
classclassclass isaaclab.devices.isaaclab.devices.isaaclab.devices.Se3KeyboardSe3KeyboardSe3Keyboard[source][source][source]
```

Bases: DeviceBaseDeviceBase


A keyboard controller for sending SE(3) commands as delta poses and binary command (open/close).


This class is designed to provide a keyboard controller for a robotic arm with a gripper. It uses the Omniverse keyboard interface to listen to keyboard events and map them to robot’s task-space commands.


The command comprises of two parts:


- delta pose: a 6D vector of (x, y, z, roll, pitch, yaw) in meters and radians.

- gripper: a binary command to open or close the gripper.


```python
Key bindings:
```

Description Key (+ve axis) Key (-ve axis) Toggle gripper (open/close) K Move along x-axis W S Move along y-axis A D Move along z-axis Q E Rotate along x-axis Z X Rotate along y-axis T G Rotate along z-axis C V


> **See also** The official documentation for the keyboard interface: Carb Keyboard InterfaceCarb Keyboard Interface.


Methods:


__init__(cfg) Initialize the keyboard layer. reset() Reset the internals. add_callback(key, func) Add additional functions to bind keyboard. advance() Provides the result from keyboard event state.


Classes:


MotionControllerDataRowIndex Rows in the motion-controller 2x7 array. MotionControllerInputIndex Indices in the motion-controller input row. TrackingTarget Standard tracking targets shared across devices.


```python
__init____init____init__((cfgcfgcfg::: Se3KeyboardCfgSe3KeyboardCfgSe3KeyboardCfg))[source][source][source]
```

Initialize the keyboard layer.


**Parameters:**
 — cfg – Configuration object for keyboard settings.


```python
resetresetreset(())[source][source][source]
```

Reset the internals.


```python
add_callbackadd_callbackadd_callback((keykeykey::: strstrstr, funcfuncfunc::: CallableCallableCallable))[source][source][source]
```

Add additional functions to bind keyboard.


A list of available keys are present in the carb documentationcarb documentation.


**Parameters:**
 — key – The keyboard button to check against. func – The function to call when key is pressed. The callback function should not take any arguments.


```python
advanceadvanceadvance(()) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Provides the result from keyboard event state.


**Returns:**
 — A 7-element tensor containing: delta pose: First 6 elements as [x, y, z, rx, ry, rz] in meters and radians. gripper command: Last element as a binary value (+1.0 for open, -1.0 for close).


**Return type:**
 — torch.Tensortorch.Tensor


```python
classclassclass MotionControllerDataRowIndexMotionControllerDataRowIndexMotionControllerDataRowIndex
```

Bases: EnumEnum


Rows in the motion-controller 2x7 array.


```python
classclassclass MotionControllerInputIndexMotionControllerInputIndexMotionControllerInputIndex
```

Bases: EnumEnum


Indices in the motion-controller input row.


```python
classclassclass TrackingTargetTrackingTargetTrackingTarget
```

Bases: EnumEnum


Standard tracking targets shared across devices.


## Space Mouse


```python
classclassclass isaaclab.devices.isaaclab.devices.isaaclab.devices.Se2SpaceMouseSe2SpaceMouseSe2SpaceMouse[source][source][source]
```

Bases: DeviceBaseDeviceBase


A space-mouse controller for sending SE(2) commands as delta poses.


This class implements a space-mouse controller to provide commands to mobile base. It uses the HID-APIHID-API which interfaces with USD and Bluetooth HID-class devices across multiple platforms.


The command comprises of the base linear and angular velocity: \((v_x, v_y, \omega_z)\).


> **Note** The interface finds and uses the first supported device connected to the computer.


Currently tested for following devices:


- SpaceMouse Compact: [https://3dconnexion.com/de/product/spacemouse-compact/](https://3dconnexion.com/de/product/spacemouse-compact/)


Methods:


__init__(cfg) Initialize the spacemouse layer. reset() Reset the internals. add_callback(key, func) Add additional functions to bind spacemouse. advance() Provides the result from spacemouse event state.


Classes:


MotionControllerDataRowIndex Rows in the motion-controller 2x7 array. MotionControllerInputIndex Indices in the motion-controller input row. TrackingTarget Standard tracking targets shared across devices.


```python
__init____init____init__((cfgcfgcfg::: Se2SpaceMouseCfgSe2SpaceMouseCfgSe2SpaceMouseCfg))[source][source][source]
```

Initialize the spacemouse layer.


**Parameters:**
 — cfg – Configuration for the spacemouse device.


```python
resetresetreset(())[source][source][source]
```

Reset the internals.


```python
add_callbackadd_callbackadd_callback((keykeykey::: strstrstr, funcfuncfunc::: CallableCallableCallable))[source][source][source]
```

Add additional functions to bind spacemouse.


**Parameters:**
 — key – The keyboard button to check against. func – The function to call when key is pressed. The callback function should not take any arguments.


```python
advanceadvanceadvance(()) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Provides the result from spacemouse event state.


**Returns:**
 — A 3D tensor containing the linear (x,y) and angular velocity (z).


```python
classclassclass MotionControllerDataRowIndexMotionControllerDataRowIndexMotionControllerDataRowIndex
```

Bases: EnumEnum


Rows in the motion-controller 2x7 array.


```python
classclassclass MotionControllerInputIndexMotionControllerInputIndexMotionControllerInputIndex
```

Bases: EnumEnum


Indices in the motion-controller input row.


```python
classclassclass TrackingTargetTrackingTargetTrackingTarget
```

Bases: EnumEnum


Standard tracking targets shared across devices.


```python
classclassclass isaaclab.devices.isaaclab.devices.isaaclab.devices.Se3SpaceMouseSe3SpaceMouseSe3SpaceMouse[source][source][source]
```

Bases: DeviceBaseDeviceBase


A space-mouse controller for sending SE(3) commands as delta poses.


This class implements a space-mouse controller to provide commands to a robotic arm with a gripper. It uses the HID-APIHID-API which interfaces with USD and Bluetooth HID-class devices across multiple platforms [1].


The command comprises of two parts:


- delta pose: a 6D vector of (x, y, z, roll, pitch, yaw) in meters and radians.

- gripper: a binary command to open or close the gripper.


> **Note** The interface finds and uses the first supported device connected to the computer.


Currently tested for following devices:


- SpaceMouse Compact: [https://3dconnexion.com/de/product/spacemouse-compact/](https://3dconnexion.com/de/product/spacemouse-compact/)


Methods:


__init__(cfg) Initialize the space-mouse layer. reset() Reset the internals. add_callback(key, func) Add additional functions to bind spacemouse. advance() Provides the result from spacemouse event state.


Classes:


MotionControllerDataRowIndex Rows in the motion-controller 2x7 array. MotionControllerInputIndex Indices in the motion-controller input row. TrackingTarget Standard tracking targets shared across devices.


```python
__init____init____init__((cfgcfgcfg::: Se3SpaceMouseCfgSe3SpaceMouseCfgSe3SpaceMouseCfg))[source][source][source]
```

Initialize the space-mouse layer.


**Parameters:**
 — cfg – Configuration object for space-mouse settings.


```python
resetresetreset(())[source][source][source]
```

Reset the internals.


```python
add_callbackadd_callbackadd_callback((keykeykey::: strstrstr, funcfuncfunc::: CallableCallableCallable))[source][source][source]
```

Add additional functions to bind spacemouse.


**Parameters:**
 — key – The keyboard button to check against. func – The function to call when key is pressed. The callback function should not take any arguments.


```python
advanceadvanceadvance(()) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Provides the result from spacemouse event state.


**Returns:**
 — A 7-element tensor containing: delta pose: First 6 elements as [x, y, z, rx, ry, rz] in meters and radians. gripper command: Last element as a binary value (+1.0 for open, -1.0 for close).


**Return type:**
 — torch.Tensortorch.Tensor


```python
classclassclass MotionControllerDataRowIndexMotionControllerDataRowIndexMotionControllerDataRowIndex
```

Bases: EnumEnum


Rows in the motion-controller 2x7 array.


```python
classclassclass MotionControllerInputIndexMotionControllerInputIndexMotionControllerInputIndex
```

Bases: EnumEnum


Indices in the motion-controller input row.


```python
classclassclass TrackingTargetTrackingTargetTrackingTarget
```

Bases: EnumEnum


Standard tracking targets shared across devices.


## Haply


```python
classclassclass isaaclab.devices.isaaclab.devices.isaaclab.devices.HaplyDeviceHaplyDeviceHaplyDevice[source][source][source]
```

Bases: DeviceBaseDeviceBase


A Haply device controller for sending SE(3) commands with force feedback.


This class provides an interface to Haply robotic devices (Inverse3 + VerseGrip) for teleoperation. It communicates via WebSocket and supports:


- Position tracking from Inverse3 device

- Orientation and button inputs from VerseGrip device

- Directional force feedback to Inverse3

- Real-time data streaming at configurable rates


The device provides raw data:


- Position: 3D position (x, y, z) in meters from Inverse3

- Orientation: Quaternion (x, y, z, w) from VerseGrip

- Buttons: Three buttons (a, b, c) from VerseGrip with state (pressed/not pressed)


Note: All button logic (e.g., gripper control, reset, mode switching) should be implemented in the application layer using the raw button states from advance().


> **Note** Requires the Haply SDK to be running and accessible via WebSocket. Install dependencies: pip install websockets


Methods:


__init__(cfg[, retargeters]) Initialize the Haply device interface. reset() Reset the device internal state. add_callback(key, func) Add additional functions to bind to button events. advance() Provides the result from Haply device state. push_force(forces, position) Push force vector to Haply Inverse3 device.


Classes:


MotionControllerDataRowIndex Rows in the motion-controller 2x7 array. MotionControllerInputIndex Indices in the motion-controller input row. TrackingTarget Standard tracking targets shared across devices.


```python
__init____init____init__((cfgcfgcfg::: HaplyDeviceCfgHaplyDeviceCfgHaplyDeviceCfg, retargetersretargetersretargeters::: list[RetargeterBase] | Nonelistlist[[[RetargeterBaseRetargeterBase]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Initialize the Haply device interface.


**Parameters:**
 — cfg – Configuration object for Haply device settings. retargeters – Optional list of retargeting components that transform device data into robot commands. If None or empty, the device outputs its native data format.


**Raises:**
 — ImportErrorImportError – If websockets module is not installed. RuntimeErrorRuntimeError – If connection to Haply device fails.


```python
resetresetreset(())[source][source][source]
```

Reset the device internal state.


```python
add_callbackadd_callbackadd_callback((keykeykey::: strstrstr, funcfuncfunc::: CallableCallableCallable))[source][source][source]
```

Add additional functions to bind to button events.


**Parameters:**
 — key – The button to check against. Valid values are “a”, “b”, “c”. func – The function to call when button is pressed. The callback function should not take any arguments.


```python
advanceadvanceadvance(()) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Provides the result from Haply device state.


**Returns:**
 — A tensor containing the raw device data: 10 elements: [x, y, z, qx, qy, qz, qw, button_a, button_b, button_c]where (x, y, z) is position, (qx, qy, qz, qw) is quaternion orientation, and buttons are 1.0 (pressed) or 0.0 (not pressed)


**Return type:**
 — torch.Tensortorch.Tensor


```python
push_forcepush_forcepush_force((forcesforcesforces::: torch.Tensortorch.Tensortorch.Tensor, positionpositionposition::: torch.Tensortorch.Tensortorch.Tensor)) → None→→ NoneNoneNone[source][source][source]
```

Push force vector to Haply Inverse3 device.


Overrides DeviceBase.push_force() to provide force feedback for Haply Inverse3. Forces are clipped to [-limit_force, limit_force] range for safety.


**Parameters:**
 — forces – Tensor of shape (N, 3) with forces [fx, fy, fz]. position – Tensor of shape (N) with indices specifying which forces to use.


```python
classclassclass MotionControllerDataRowIndexMotionControllerDataRowIndexMotionControllerDataRowIndex
```

Bases: EnumEnum


Rows in the motion-controller 2x7 array.


```python
classclassclass MotionControllerInputIndexMotionControllerInputIndexMotionControllerInputIndex
```

Bases: EnumEnum


Indices in the motion-controller input row.


```python
classclassclass TrackingTargetTrackingTargetTrackingTarget
```

Bases: EnumEnum


Standard tracking targets shared across devices.


## OpenXR


```python
classclassclass isaaclab.devices.isaaclab.devices.isaaclab.devices.OpenXRDeviceOpenXRDeviceOpenXRDevice[source][source][source]
```

Bases: DeviceBaseDeviceBase


An OpenXR-powered device for teleoperation and interaction.


This device tracks hand joints using OpenXR and makes them available as:


1. A dictionary of tracking data (when used without retargeters)

2. Retargeted commands for robot control (when retargeters are provided)


Raw data format (_get_raw_data output):


- A dictionary with keys matching TrackingTarget enum values (HAND_LEFT, HAND_RIGHT, HEAD)

- Each hand tracking entry contains a dictionary of joint poses

- Each joint pose is a 7D vector (x, y, z, qw, qx, qy, qz) in meters and quaternion units

- Joint names are defined in HAND_JOINT_NAMES from isaaclab.devices.openxr.common

- Supported joints include palm, wrist, and joints for thumb, index, middle, ring and little fingers


Teleop commands: The device responds to several teleop commands that can be subscribed to via add_callback():


- “START”: Resume hand tracking data flow

- “STOP”: Pause hand tracking data flow

- “RESET”: Reset the tracking and signal simulation reset


The device tracks the left hand, right hand, head position, or any combination of these based on the TrackingTarget enum values. When retargeters are provided, the raw tracking data is transformed into robot control commands suitable for teleoperation.


Methods:


__init__(cfg[, retargeters]) Initialize the OpenXR device. reset() Reset the internals. add_callback(key, func) Add additional functions to bind to client messages. advance() Process current device state and return control commands.


Classes:


MotionControllerDataRowIndex Rows in the motion-controller 2x7 array. MotionControllerInputIndex Indices in the motion-controller input row. TrackingTarget Standard tracking targets shared across devices.


```python
__init____init____init__((cfgcfgcfg::: OpenXRDeviceCfgOpenXRDeviceCfgOpenXRDeviceCfg, retargetersretargetersretargeters::: list[RetargeterBase] | Nonelistlist[[[RetargeterBaseRetargeterBase]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Initialize the OpenXR device.


**Parameters:**
 — cfg – Configuration object for OpenXR settings. retargeters – List of retargeter instances to use for transforming raw tracking data.


```python
resetresetreset(())[source][source][source]
```

Reset the internals.


```python
add_callbackadd_callbackadd_callback((keykeykey::: strstrstr, funcfuncfunc::: CallableCallableCallable))[source][source][source]
```

Add additional functions to bind to client messages.


**Parameters:**
 — key – The message type to bind to. Valid values are “START”, “STOP”, and “RESET”. func – The function to call when the message is received. The callback function should not take any arguments.


```python
classclassclass MotionControllerDataRowIndexMotionControllerDataRowIndexMotionControllerDataRowIndex
```

Bases: EnumEnum


Rows in the motion-controller 2x7 array.


```python
classclassclass MotionControllerInputIndexMotionControllerInputIndexMotionControllerInputIndex
```

Bases: EnumEnum


Indices in the motion-controller input row.


```python
classclassclass TrackingTargetTrackingTargetTrackingTarget
```

Bases: EnumEnum


Standard tracking targets shared across devices.


```python
advanceadvanceadvance(()) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor
```

Process current device state and return control commands.


This method retrieves raw data from the device and optionally applies retargeting to convert it to robot commands.


Derived classes can either: 1. Override _get_raw_data() and use this base implementation, or 2. Override this method completely for custom command processing


**Returns:**
 — When no retargeters are configured, returns raw device data in its native format. When retargeters are configured, returns a torch.Tensor containing the concatenated outputs from all retargeters.


## Manus + Vive


```python
classclassclass isaaclab.devices.isaaclab.devices.isaaclab.devices.ManusViveManusViveManusVive[source][source][source]
```

Bases: DeviceBaseDeviceBase


Manus gloves and Vive trackers for teleoperation and interaction.


This device tracks hand joints using Manus gloves and Vive trackers and makes them available as:


1. A dictionary of tracking data (when used without retargeters)

2. Retargeted commands for robot control (when retargeters are provided)


The user needs to install the Manus SDK and add {path_to_manus_sdk}/manus_sdk/lib to LD_LIBRARY_PATH. Data are acquired by ManusViveIntegration from isaaclab.devices.openxr.manus_vive_utils, including


- Vive tracker poses in scene frame, calibrated from AVP wrist poses.

- Hand joints calculated from Vive wrist joints and Manus hand joints (relative to wrist).

- Vive trackers are automatically mapped to the left and right wrist joints.


Raw data format (_get_raw_data output): consistent with OpenXRDevice. Joint names are defined in HAND_JOINT_MAP from isaaclab.devices.openxr.manus_vive_utils.


Teleop commands: consistent with OpenXRDevice.


The device tracks the left hand, right hand, head position, or any combination of these based on the TrackingTarget enum values. When retargeters are provided, the raw tracking data is transformed into robot control commands suitable for teleoperation.


Methods:


__init__(cfg[, retargeters]) Initialize the Manus+Vive device. reset() Reset cached joint and head poses. add_callback(key, func) Register a callback for a given key. advance() Process current device state and return control commands.


Classes:


MotionControllerDataRowIndex Rows in the motion-controller 2x7 array. MotionControllerInputIndex Indices in the motion-controller input row. TrackingTarget Standard tracking targets shared across devices.


```python
__init____init____init__((cfgcfgcfg::: ManusViveCfgManusViveCfgManusViveCfg, retargetersretargetersretargeters::: list[RetargeterBase] | Nonelistlist[[[RetargeterBaseRetargeterBase]]] ||| NoneNone === NoneNoneNone))[source][source][source]
```

Initialize the Manus+Vive device.


**Parameters:**
 — cfg – Configuration object for Manus+Vive settings. retargeters – List of retargeter instances to use for transforming raw tracking data.


```python
resetresetreset(())[source][source][source]
```

Reset cached joint and head poses.


```python
add_callbackadd_callbackadd_callback((keykeykey::: strstrstr, funcfuncfunc::: CallableCallableCallable))[source][source][source]
```

Register a callback for a given key.


**Parameters:**
 — key – The message key to bind (‘START’, ‘STOP’, ‘RESET’). func – The function to invoke when the message key is received.


```python
classclassclass MotionControllerDataRowIndexMotionControllerDataRowIndexMotionControllerDataRowIndex
```

Bases: EnumEnum


Rows in the motion-controller 2x7 array.


```python
classclassclass MotionControllerInputIndexMotionControllerInputIndexMotionControllerInputIndex
```

Bases: EnumEnum


Indices in the motion-controller input row.


```python
classclassclass TrackingTargetTrackingTargetTrackingTarget
```

Bases: EnumEnum


Standard tracking targets shared across devices.


```python
advanceadvanceadvance(()) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor
```

Process current device state and return control commands.


This method retrieves raw data from the device and optionally applies retargeting to convert it to robot commands.


Derived classes can either: 1. Override _get_raw_data() and use this base implementation, or 2. Override this method completely for custom command processing


**Returns:**
 — When no retargeters are configured, returns raw device data in its native format. When retargeters are configured, returns a torch.Tensor containing the concatenated outputs from all retargeters.


## Retargeters


```python
classclassclass isaaclab.devices.openxr.retargeters.isaaclab.devices.openxr.retargeters.isaaclab.devices.openxr.retargeters.GripperRetargeterGripperRetargeterGripperRetargeter[source][source][source]
```

Bases: RetargeterBaseRetargeterBase


Retargeter specifically for gripper control based on hand tracking data.


This retargeter analyzes the distance between thumb and index finger tips to determine whether the gripper should be open or closed. It includes hysteresis to prevent rapid toggling between states when the finger distance is near the threshold.


Features: - Tracks thumb and index finger distance - Implements hysteresis for stable gripper control - Outputs boolean command (True = close gripper, False = open gripper)


Methods:


__init__(cfg) Initialize the retargeter. retarget(data) Convert hand joint poses to gripper command. get_requirements() Return the list of required data features for this retargeter.


Classes:


Requirement Features a retargeter may require from a device's raw data feed.


```python
__init____init____init__((cfgcfgcfg::: GripperRetargeterCfgGripperRetargeterCfgGripperRetargeterCfg))[source][source][source]
```

Initialize the retargeter.


**Parameters:**
 — cfg – Configuration for the retargeter


```python
retargetretargetretarget((datadatadata::: dictdictdict)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Convert hand joint poses to gripper command.


**Parameters:**
 — data – Dictionary mapping tracking targets to joint data dictionaries. The joint names are defined in isaaclab.devices.openxr.common.HAND_JOINT_NAMES


**Returns:**
 — Tensor containing a single bool value where True = close gripper, False = open gripper


**Return type:**
 — torch.Tensortorch.Tensor


```python
get_requirementsget_requirementsget_requirements(()) → list[Requirement]→→ list[Requirement]listlist[[[RequirementRequirement]]][source][source][source]
```

Return the list of required data features for this retargeter.


Defaults to requesting all available features for backward compatibility. Implementations should override to narrow to only what they need.


```python
classclassclass RequirementRequirementRequirement
```

Bases: EnumEnum


Features a retargeter may require from a device’s raw data feed.


```python
classclassclass isaaclab.devices.openxr.retargeters.isaaclab.devices.openxr.retargeters.isaaclab.devices.openxr.retargeters.Se3AbsRetargeterSe3AbsRetargeterSe3AbsRetargeter[source][source][source]
```

Bases: RetargeterBaseRetargeterBase


Retargets OpenXR hand tracking data to end-effector commands using absolute positioning.


This retargeter maps hand joint poses directly to robot end-effector positions and orientations, rather than using relative movements. It can either: - Use the wrist position and orientation - Use the midpoint between thumb and index finger (pinch position)


Features: - Optional constraint to zero out X/Y rotations (keeping only Z-axis rotation) - Optional visualization of the target end-effector pose


Methods:


__init__(cfg) Initialize the retargeter. retarget(data) Convert hand joint poses to robot end-effector command. get_requirements() Return the list of required data features for this retargeter.


Classes:


Requirement Features a retargeter may require from a device's raw data feed.


```python
__init____init____init__((cfgcfgcfg::: Se3AbsRetargeterCfgSe3AbsRetargeterCfgSe3AbsRetargeterCfg))[source][source][source]
```

Initialize the retargeter.


**Parameters:**
 — bound_hand – The hand to track (DeviceBase.TrackingTarget.HAND_LEFT or DeviceBase.TrackingTarget.HAND_RIGHT) zero_out_xy_rotation – If True, zero out rotation around x and y axes use_wrist_rotation – If True, use wrist rotation instead of finger average use_wrist_position – If True, use wrist position instead of pinch position enable_visualization – If True, visualize the target pose in the scene device – The device to place the returned tensor on (‘cpu’ or ‘cuda’)


```python
retargetretargetretarget((datadatadata::: dictdictdict)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Convert hand joint poses to robot end-effector command.


**Parameters:**
 — data – Dictionary mapping tracking targets to joint data dictionaries. The joint names are defined in isaaclab.devices.openxr.common.HAND_JOINT_NAMES


**Returns:**
 — 7D tensor containing position (xyz) and orientation (quaternion)for the robot end-effector


**Return type:**
 — torch.Tensortorch.Tensor


```python
get_requirementsget_requirementsget_requirements(()) → list[Requirement]→→ list[Requirement]listlist[[[RequirementRequirement]]][source][source][source]
```

Return the list of required data features for this retargeter.


Defaults to requesting all available features for backward compatibility. Implementations should override to narrow to only what they need.


```python
classclassclass RequirementRequirementRequirement
```

Bases: EnumEnum


Features a retargeter may require from a device’s raw data feed.


```python
classclassclass isaaclab.devices.openxr.retargeters.isaaclab.devices.openxr.retargeters.isaaclab.devices.openxr.retargeters.Se3RelRetargeterSe3RelRetargeterSe3RelRetargeter[source][source][source]
```

Bases: RetargeterBaseRetargeterBase


Retargets OpenXR hand tracking data to end-effector commands using relative positioning.


This retargeter calculates delta poses between consecutive hand joint poses to generate incremental robot movements. It can either: - Use the wrist position and orientation - Use the midpoint between thumb and index finger (pinch position)


Features: - Optional constraint to zero out X/Y rotations (keeping only Z-axis rotation) - Motion smoothing with adjustable parameters - Optional visualization of the target end-effector pose


Methods:


__init__(cfg) Initialize the relative motion retargeter. retarget(data) Convert hand joint poses to robot end-effector command. get_requirements() Return the list of required data features for this retargeter.


Classes:


Requirement Features a retargeter may require from a device's raw data feed.


```python
__init____init____init__((cfgcfgcfg::: Se3RelRetargeterCfgSe3RelRetargeterCfgSe3RelRetargeterCfg))[source][source][source]
```

Initialize the relative motion retargeter.


**Parameters:**
 — bound_hand – The hand to track (DeviceBase.TrackingTarget.HAND_LEFT or DeviceBase.TrackingTarget.HAND_RIGHT) zero_out_xy_rotation – If True, ignore rotations around x and y axes, allowing only z-axis rotation use_wrist_rotation – If True, use wrist rotation for control instead of averaging finger orientations use_wrist_position – If True, use wrist position instead of pinch position (midpoint between fingers) delta_pos_scale_factor – Amplification factor for position changes (higher = larger robot movements) delta_rot_scale_factor – Amplification factor for rotation changes (higher = larger robot rotations) alpha_pos – Position smoothing parameter (0-1); higher values track more closely to input, lower values smooth more alpha_rot – Rotation smoothing parameter (0-1); higher values track more closely to input, lower values smooth more enable_visualization – If True, show a visual marker representing the target end-effector pose device – The device to place the returned tensor on (‘cpu’ or ‘cuda’)


```python
retargetretargetretarget((datadatadata::: dictdictdict)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Convert hand joint poses to robot end-effector command.


**Parameters:**
 — data – Dictionary mapping tracking targets to joint data dictionaries. The joint names are defined in isaaclab.devices.openxr.common.HAND_JOINT_NAMES


**Returns:**
 — 6D tensor containing position (xyz) and rotation vector (rx,ry,rz)for the robot end-effector


**Return type:**
 — torch.Tensortorch.Tensor


```python
get_requirementsget_requirementsget_requirements(()) → list[Requirement]→→ list[Requirement]listlist[[[RequirementRequirement]]][source][source][source]
```

Return the list of required data features for this retargeter.


Defaults to requesting all available features for backward compatibility. Implementations should override to narrow to only what they need.


```python
classclassclass RequirementRequirementRequirement
```

Bases: EnumEnum


Features a retargeter may require from a device’s raw data feed.


```python
classclassclass isaaclab.devices.openxr.retargeters.isaaclab.devices.openxr.retargeters.isaaclab.devices.openxr.retargeters.GR1T2RetargeterGR1T2RetargeterGR1T2Retargeter[source][source][source]
```

Bases: RetargeterBaseRetargeterBase


Retargets OpenXR hand tracking data to GR1T2 hand end-effector commands.


This retargeter maps hand tracking data from OpenXR to joint commands for the GR1T2 robot’s hands. It handles both left and right hands, converting poses of the hands in OpenXR format joint angles for the GR1T2 robot’s hands.


Methods:


__init__(cfg) Initialize the GR1T2 hand retargeter. retarget(data) Convert hand joint poses to robot end-effector commands. get_requirements() Return the list of required data features for this retargeter.


Classes:


Requirement Features a retargeter may require from a device's raw data feed.


```python
__init____init____init__((cfgcfgcfg::: GR1T2RetargeterCfgGR1T2RetargeterCfgGR1T2RetargeterCfg))[source][source][source]
```

Initialize the GR1T2 hand retargeter.


**Parameters:**
 — enable_visualization – If True, visualize tracked hand joints num_open_xr_hand_joints – Number of joints tracked by OpenXR device – PyTorch device for computations hand_joint_names – List of robot hand joint names


```python
retargetretargetretarget((datadatadata::: dictdictdict)) → torch.Tensor→→ torch.Tensortorch.Tensortorch.Tensor[source][source][source]
```

Convert hand joint poses to robot end-effector commands.


**Parameters:**
 — data – Dictionary mapping tracking targets to joint data dictionaries.


**Returns:**
 — Left wrist pose Right wrist pose in USD frame Retargeted hand joint angles


**Return type:**
 — tuple containing


```python
get_requirementsget_requirementsget_requirements(()) → list[Requirement]→→ list[Requirement]listlist[[[RequirementRequirement]]][source][source][source]
```

Return the list of required data features for this retargeter.


Defaults to requesting all available features for backward compatibility. Implementations should override to narrow to only what they need.


```python
classclassclass RequirementRequirementRequirement
```

Bases: EnumEnum


Features a retargeter may require from a device’s raw data feed.


