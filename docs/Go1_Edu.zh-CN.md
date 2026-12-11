# Go1 开发文档（简体中文译文）

> 来源：[UnitreeSupport/Unitree_Docs — Go1_Edu.md](https://github.com/UnitreeSupport/Unitree_Docs/blob/master/docs/get_started/Go1_Edu.md)
> 英文原文：[Go1_Edu.en.md](./Go1_Edu.en.md)
> 获取与翻译日期：2026-10-24
> 本文按所获取原文翻译，保留原文的版本信息、接口名称、命令与代码。配图保存于同目录下的 `images/`；原文明显的表述或编号问题以“译注”标明。

## 1. Go1 系统架构图

Go1 采用新的硬件架构和控制系统，控制系统如下所示：

![Go1 系统架构图](./images/1677738020344.png)

- 主控板：MCU（192.168.123.10）。
- 运动控制板：RasPi 4B（192.168.123.161）。
- 感知主板：Nano（头部，192.168.123.13）、Nano（机身，192.168.123.14）、Nano 或 NX（机身，192.168.123.15）。

## 2. 使用 SDK 开发 Go1 的注意事项

### 2.1 查询机器人运动程序版本

1. 连接机器狗的热点（出厂设置的 Wi-Fi 名称为 Goxxxxxxxx，密码为 00000000）。
2. 通过 SSH 登录运动控制主机（地址为 192.168.12.1，用户名为 pi，密码为 123）。

```
ssh pi@192.168.12.1
123
```

3. 查询机器人运动程序的版本。

```
cd Unitree/autostart/02sportMode
./bin/Legged_sport -v
```

![Go1 版本](./images/Go1.png)

### 2.2 SDK 版本选择与机器狗运行模式

根据查询到的运动程序版本，点击以下链接选择对应版本的 SDK：

https://github.com/unitreerobotics/unitree_legged_sdk

![SDK 版本选择](./images/sdk1.png)

![注意事项](./images/Notice.png)

请注意：Go1 适用的 SDK 版本为 ≥ 3.4。

### 2.3 SDK 所需依赖及运行权限

使用前请仔细阅读 README 文件，其中包含 SDK 所需依赖，以及编译和运行方法。

- **依赖**：所需依赖请参阅 README 文件。如果机器狗上已经安装了所需依赖，可以直接编译使用；如果在自己的 PC 上使用，通常需要安装 LCM，README 中提供了下载链接和安装方法。
- **编译**：编译方法请参阅 README 文件。编译前需要修改 CMakeList 文件中引用的库文件，并根据自己的平台选择 amd64 或 arm64。
- **运行**：使用方法请参阅 README 文件。运行编译后的文件需要 sudo 权限，以便锁定内存。

## 3. Go1 SDK 高层控制接口

### 3.1 Go1 SDK HighCmd

以下内容适用于 Go1 SDK 3.5.1 版本，其他版本的 Go1 SDK 以及 A1 运动模式 SDK 也可参考。

#### 3.1.1 HighCmd 结构体中的主要控制命令

| `uint8_t mode` | 说明                                 |
| ---------------- | ------------------------------------ |
| 0                | 空闲。                               |
| 1                | 力控站立。                           |
| 2                | 按目标速度行走。                     |
| 3                | 按目标位置行走，预留供后续版本发布。 |
| 4                | 按给定路径行走，预留供后续版本发布。 |
| 5                | 位置控制下趴下。                     |
| 6                | 位置控制下站起。                     |
| 7                | 所有电机进入阻尼模式。               |
| 8                | 恢复模式。                           |
| 9                | 后空翻（backflip）。                 |
| 10               | 跳跃转向（jumpYaw）。                |
| 11               | straightHand 动作。                  |
| 12               | 舞蹈 1（dance1）。                   |
| 13               | 舞蹈 2（dance2）。                   |

| `uint8_t gaitType` | 说明       |
| -------------------- | ---------- |
| 0                    | 空闲。     |
| 1                    | 小跑行走。 |
| 2                    | 小跑奔跑。 |
| 3                    | 爬楼梯。   |
| 4                    | 小跑越障。 |

| `uint8_t speedLevel` | 说明       |
| ---------------------- | ---------- |
| 0                      | 默认低速。 |
| 1                      | 默认中速。 |
| 2                      | 默认高速。 |

`speedLevel` 设置目前仅用于 **mode 3**。

| 字段（单位）                   | 说明                                                                                                                                                                                                      |
| ------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `float footRaiseHeight`（m） | 相对于默认摆腿高度的抬脚高度调整量（增量值）；默认摆腿高度为 0.08 m。                                                                                                                                     |
| `float bodyHeight`（m）      | 相对于默认机身高度的高度调整量（增量值）；默认机身高度为 0.28 m。                                                                                                                                         |
| `float position[2]`（m）     | 在运动模式启动时建立的惯性坐标系中，期望的 x、y 位置。在 **mode 3** 中用作目标位置。                                                                                                                |
| `float euler[3]`（rad）      | 期望的欧拉角：`euler[0] = Roll`（横滚角）、`euler[1] = Pitch`（俯仰角）、`euler[2] = Yaw`（偏航角）。RPY 设置可在 **mode 1** 中用作目标姿态；Yaw 设置可在 **mode 3** 中用作目标偏航角。 |
| `float velocity[2]`（m/s）   | 机身坐标系中期望的前向速度和侧向速度。在 **mode 2** 中用作目标线速度。                                                                                                                              |
| `float yawSpeed`（rad/s）    | 期望的偏航角速度。在 **mode 2** 中用作目标旋转速度。                                                                                                                                                |

> 译注：原文将 `euler` 描述为 “yaw-pitch-roll”，但紧接着明确给出的数组顺序是 Roll、Pitch、Yaw；此处按该数组下标说明翻译。

#### 3.1.2 Go1 SDK HighCmd 模式

| 模式   | 状态                                 | 控制字段                                                         | 前置模式  |
| ------ | ------------------------------------ | ---------------------------------------------------------------- | --------- |
| mode 0 | 空闲。                               | 无                                                               | 所有模式  |
| mode 1 | 力控站立。                           | `euler`、`bodyHeight`                                        | mode 2、6 |
| mode 2 | 按目标速度行走。                     | `velocity` + `yawSpeed`、`bodyHeight`、`footRaiseHeight` | mode 1    |
| mode 3 | 按目标位置行走。                     | 预留供后续版本发布                                               | mode 1    |
| mode 4 | 按给定路径行走，预留供后续版本发布。 | 预留供后续版本发布                                               | mode 1    |
| mode 5 | 位置控制下趴下。                     | 无                                                               | mode 6、7 |
| mode 6 | 位置控制下站起。                     | 无                                                               | mode 1、5 |
| mode 7 | 所有电机进入阻尼模式。               | 无                                                               | 所有模式  |
| mode 8 | 恢复模式。                           | 无                                                               | mode 7    |

注意事项：

1. mode5（低姿态锁定）只是过渡状态，请勿长时间保持该状态。
2. mode7（阻尼模式）相当于遥控器的 L2+B，即软急停。
3. 趴下流程：mode2 -> mode1 -> mode6 -> mode5 -> mode7。
4. 站起流程：mode7 -> mode5 -> mode6。
5. 解锁行走：mode6 -> mode1 -> mode2。
6. 跌倒恢复：跌倒 -> mode7 -> mode8。
7. 不向机器狗发送指令时，可使机器狗处于 mode0（空闲状态）。

#### 3.1.3 HighCmd 变量初始化

![HighCmd 初始化提示](./images/HighCmd.png)

创建 HighCmd 结构体变量后，需要先进行初始化（主要是初始化标志位变量）。可使用 `udp.InitCmdData(&HighCmd highcmd)` 函数完成初始化，之后才能正常使用。

> 译注：以上函数写法沿用原文的示意表达，并非可直接复制编译的完整 C++ 调用语句。

### 3.2 Go1 SDK HighState

#### 3.2.1 HighState 结构体中的有效状态反馈

| 字段                                    | 说明                                                                                                                                                                                                     |
| --------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `head`                                | 原文未说明。                                                                                                                                                                                             |
| `levelFlag`                           | 高层/低层模式标志；0x00 表示高层，0xff 表示低层。                                                                                                                                                        |
| `frameReserve`                        | 预留位。                                                                                                                                                                                                 |
| `SN`                                  | SN 编码。                                                                                                                                                                                                |
| `version`                             | 版本信息。                                                                                                                                                                                               |
| `bandWidth`                           | 预留位。                                                                                                                                                                                                 |
| `IMU imu`                             | 惯性导航信息。                                                                                                                                                                                           |
| `MotorState motorState[20]`           | 电机数据，由 20 个 MotorState 结构体组成的数组，其中前 12 个有效。各电机编号可参考 `quadruped.h` 中的 MotorState 结构体说明。                                                                          |
| `int16_t footForce[4]`                | 足端传感器值，用于触地检测。各气囊的数值不同，需要实测，通常通过数值变化量判断是否触地。                                                                                                                 |
| `int16_t footForceEst[4]`             | 估计的足端力，原文称单位应为 N。                                                                                                                                                                         |
| `uint8_t mode`                        | 参考 HighCmd 中关于 mode 的说明。                                                                                                                                                                        |
| `float progress`                      | 预留位。                                                                                                                                                                                                 |
| `uint8_t gaitType`                    | 参考 gaitType 的模式说明。                                                                                                                                                                               |
| `float footRaiseHeight`（m）          | 行走时的抬腿高度，默认 0.08 m。                                                                                                                                                                          |
| `float bodyHeight`（m）               | 机身高度，默认 0.28 m。                                                                                                                                                                                  |
| `float position[3]`（m）              | 机器人位置坐标反馈；通过里程计数据得到机器人在惯性坐标系（世界坐标系）中的位置，会发生漂移。`position[0] = x;position[1] = y;``position[2] = z`                                                      |
| `float velocity[3]`（m/s）            | 机器人各方向的速度反馈。`velocity[0] = forwardSpeed`（前向速度）`velocity[1] = sideSpeed`（侧向速度）`velocity[2] = updownSpeed`（竖直速度）                                                       |
| `float yawSpeed`（rad/s）             | 机器人的旋转角速度。                                                                                                                                                                                     |
| `float rangeObstacle[4]`              | 避障数据。                                                                                                                                                                                               |
| `Cartesian footPosition2Body[4]`（m） | 足端相对于机身的位置（机身坐标系）。`footPosition2Body[0]` = 右前腿足端位置`footPosition2Body[1]` = 左前腿足端位置`footPosition2Body[2]` = 右后腿足端位置`footPosition2Body[3]` = 左后腿足端位置 |
| `Cartesian footSpeed2Body[4]`         | 足端相对于机身的速度（机身坐标系）。`footSpeed2Body[0]` = 右前腿足端速度`footSpeed2Body[1]` = 左前腿足端速度`footSpeed2Body[2]` = 右后腿足端速度`footSpeed2Body[3]` = 左后腿足端速度             |
| `uint8_t wirelessRemote[40]`          | 遥控器按键值反馈，具体请参考提供的手柄示例源代码。                                                                                                                                                       |
| `reserve`                             | 预留位。                                                                                                                                                                                                 |
| `crc`                                 | 校验位。                                                                                                                                                                                                 |

#### 3.2.2 Go1 SDK HighState IMU

| 字段（单位）                        | 说明                                                                                         |
| ----------------------------------- | -------------------------------------------------------------------------------------------- |
| `float quaternion[4]`             | 归一化四元数。`quaternion[0] = wquaternion[1] = x``quaternion[2] = yquaternion[3] = z`   |
| `float gyroscope[3]`（rad/s）     | 陀螺仪角速度原始数据。`gyroscope[0] = xgyroscope[1] = y``gyroscope[2] = z`               |
| `float accelerometer[3]`（m/s²） | 加速度计加速度原始数据。`accelerometer[0] = xaccelerometer[1] = y``accelerometer[2] = z` |
| `float rpy[3]`（rad）             | 欧拉角。`rpy[0] = Roll`（横滚角）`rpy[1] = Pitch`（俯仰角）`rpy[2] = Yaw`（偏航角）    |
| `int8_t temperature`              | IMU 温度。                                                                                   |

#### 3.2.3 坐标系

1. **机身坐标系**：在运动模式启动时建立，以机身中心为原点，前方为 x 轴方向，左方为 y 轴方向，竖直向上为 z 轴方向。
2. **世界坐标系（惯性坐标系）**：在运动模式启动时建立，以机身中心为原点，前方为 x 轴方向，左方为 y 轴方向，竖直向上为 z 轴方向。
3. **初始坐标系**：在 IMU 上电时建立。IMU 的 Z 轴沿重力方向，XY 方向以上电时的状态为基准。获得的角速度位于初始坐标系中。

#### 3.2.4 MotorState

| 字段（单位）                 | 说明                                 |
| ---------------------------- | ------------------------------------ |
| `uint8_t mode`             | 电机当前工作模式。                   |
| `float q`（rad）           | 电机当前角度。                       |
| `float dq`（rad/s）        | 电机当前角速度。                     |
| `float ddq`（rad/s²）     | 电机当前角加速度。                   |
| `float tauEst`（N·m）     | 电机当前估计输出扭矩。               |
| `float q_raw`（rad）       | 电机当前角度的原始值。               |
| `float dq_raw`（rad/s）    | 电机当前角速度的原始值。             |
| `float ddq_raw`（rad/s²） | 电机当前角加速度的原始值。           |
| `int8_t temperature`       | 电机温度；由于热传导较慢，存在滞后。 |

## 4. 使用 Go1 头部扬声器播放音频

### 4.1 Go1 头部扬声器的音频播放方法

Go1 头部集成了一个 3W 扬声器，可用于播放音频文件，让机器狗发出声音。

1. 将自己的计算机连接到 Go1 的 123 网段。

   ```
   ping 192.168.123.13
   ```
2. 将生成的 wav 音频文件传输到头部 Nano（地址为 192.168.123.13），并新建一个文件夹来存放音频文件。
3. 查看 USB Audio Device 的声卡 ID 和声道 ID（通常为 2、0）。

   ```
   aplay -l
   ```
4. 使用 aplay 命令播放音频文件（aplay -D plughw:2,0 xxx.wav）。

```
  aplay -D plughw:2,0 xxx.wav
```

调整音量：（amixer -c 2 set Speaker 37）其中 37 对应 100% 音量，0 对应 0% 音量。

```
  amixer -c 2 set Speaker 37
  amixer -c 2 set Speaker 18
```

如果使用 aplay 时出现错误提示 `audio open error: Device or resource busy`，说明内置程序 wsaudio 正在占用扬声器。可以查看其进程号，结束该进程后再重试。

```
  ps -aux | grep wsaudio
  sudo kill -9 PID
```

![设备或资源被占用错误](./images/DeviceOrResourceBusy.png)

## 5. Go1 头部 LED 灯条的开发与使用

Go1 头部两侧各有一条灯条，我们也提供了相应的 SDK，供开发者使用。

### 5.1 硬件与 SDK

灯条硬件由 12 颗 LED 灯珠组成，分布在头部两侧，并连接到头部 Nano。面向机器狗头部时，按照从上到下、从左到右的顺序，将这 12 颗 LED 的地址定义为 0-11，如下图所示。

![LED 灯珠地址定义](./images/LED.bmp)

SDK 包位于头部 Nano（192.168.123.13）的 `/home/unitree/Unitree/sdk/` 目录下，文件夹名为 `faceLightSDK_Nano`。

![SDK 文件夹位置](./images/sdk.png)

SDK 包包含以下内容：

| 名称           | 说明                 |
| -------------- | -------------------- |
| CMakeLists.txt | cmake 文件           |
| include        | 头文件目录           |
| lib            | 库文件目录           |
| main.cpp       | 示例程序             |
| version.txt    | SDK 版本             |
| bin            | 生成的可执行文件目录 |
| build          | 编译目录             |

### 5.2 示例程序介绍

![LED 控制示例代码](./images/example.png)

上图为示例程序的代码。我们提供了两个用于测试的程序：一个让所有灯珠显示相同的颜色，另一个为不同灯珠设置不同颜色，组合出新的灯光效果。

需要注意的是，我们提供了两个控制函数：

- `client.setAllLed(client.red);`：让所有 LED 使用相同的颜色。
- `client.setLedColor(i,client.red);`：为单颗灯珠设置颜色，其中 i 的值为上一节定义的灯珠地址。

设置颜色后，需要调用发送命令函数，将设置的颜色发送到灯条，使其生效：

- `client.sendCmd();`：发送命令，使设置的颜色生效。

### 5.3 SDK 的运行方法

首先，远程登录头部 Nano：

```
ssh unitree@192.168.123.13
123
```

编译：

```
cd Unitree/sdk/faceLightSDK_Nano
mkdir build
cd build
cmake ..
make
```

运行：

```
./../bin/faceLightClient
```

### 5.4 在其他开发板或自己的计算机上使用 SDK

灯条 SDK 采用 UDP 通信方式，便于通过网络在其他开发板上控制头部 LED。SDK 的通信部分已经编写完成，头部 Nano 的地址也已固定在其中，因此无需自行编写通信代码，只需确保开发板或计算机能够 ping 通头部 Nano（192.168.123.13）即可。使用方法与直接在头部 Nano 上使用相同。

操作步骤：

1. 将开发板或自己计算机的地址设置到 123 网段，确保可以 ping 通头部 Nano（192.168.123.13）。
2. 将 SDK 文件夹复制到自己的开发板或计算机上。
3. 根据计算机平台，修改 cmake 文件中引用的库文件。
4. 编译并运行。

## 6. Go1 超声波模块的开发与使用

Go1-Edu 的头部和机身共分布着 3 组超声波模块，可使用我们提供的程序进行开发和使用。

只有旧版 Go1 配备超声波传感器，新版 Go1 不包含超声波传感器。

由于超声波模块反馈的距离信息和避障效果一般，后续硬件版本将取消超声波模块。

### 6.1 硬件

3 组超声波模块分布在机身正面、左侧和右侧。硬件连接方面，前向超声波模块连接到头部 Nano（192.168.123.13）的 ttyTHS1，机身两侧的超声波模块连接到树莓派（192.168.123.161）的 ttyAMA0。软件设计中预留了后向超声波模块，但实际硬件并未安装。

ttyTHS1 和 ttyAMA0 分别是 Nano 和树莓派上的串口，系统中已完成配置。使用时请勿修改系统配置，以免导致设备无法使用。

### 6.2 SDK

在 Go1 上使用超声波有两种方式：一种是通过宇树提供的 lcm 话题接收全部超声波数据，另一种是直接读取串口数据。宇树推荐使用前一种方式。

#### 6.2.1 使用宇树提供的 lcm 话题接收全部超声波数据

这种方式的示例程序在机器狗上的路径为 `~/Unitree/autostart/utrack/ultrasonic_listener_example/`，可以直接在树莓派上编译运行。也可以直接下载以下程序包，在树莓派上运行。

[ultrasonic_listener_example.zip - Google 云端硬盘](https://drive.google.com/file/d/1I-wDsDtEYdhXvw7Eze3kfBDwjpPhEv_x/view)

- 说明

超声波数据格式的部分细节如下：

- 超声波 lcm 话题仅在 `Go1` 机器人的 `RasperryPi` 上发布。
- 有效距离范围为 **(0,2.0)**，单位为米。
  当对应探头已发出声波但未收到回波时，发布端返回 **2.0**。
  当对应探头没有更新时，发布端为该探头返回 **10.0**。
- LCM 话题以固定频率发布，频率约为 **100Hz**。
  每个独立探头的更新频率约为 **30Hz**。

用于监听超声波数据的 LCM 话题为：

- "/unitree/ultrasonic"

LCM 消息文件为：

- "include/lcm_msgs/ultrasonic_data.lcm"

编译：

```
  mkdir build
  cd build
  cmake ..
  make
```

运行：

```
  cd bin
  ./ultrasonic_listener_lcm
```

#### 6.2.2 直接读取串口数据

这种方式通过开发板的串口直接读取超声波模块的信息。宇树提供了相应的 SDK，位于 `~/Unitree/sdk/ultraSoundSDK_RasPi`（Nano13 上的 SDK 也位于对应位置）。程序启动后会占用串口，因此在使用这种方式之前，需要先结束占用该设备的程序。

[ultraSoundSDK.zip - Google 云端硬盘](https://drive.google.com/file/d/1fKcSBSeYF_AEUrl46B70JMfksXoXhwac/view)

上面的压缩包是整理后的 SDK，推荐使用此版本。下面的使用说明基于此版本，其用法与机器狗自带的版本类似。

SDK 包含以下内容：

| 名称           | 说明       |
| -------------- | ---------- |
| example        | 示例程序   |
| include        | 头文件     |
| lib            | 库文件     |
| CmakeLists.txt | cmake 文件 |
| readme.md      | 说明文件   |

其中，example 目录下提供了以下示例程序：

| 示例程序                          | 说明                                        |
| --------------------------------- | ------------------------------------------- |
| example_UltraSound_Nano.cpp       | 头部 Nano 使用 UltraSound 方法获取数据      |
| example_UltraSound_RasPi.cpp      | 机身树莓派使用 UltraSound 方法获取数据      |
| example_UltraSoundGroup_Nano.cpp  | 头部 Nano 使用 UltraSoundGroup 方法获取数据 |
| example_UltraSoundGroup_RasPi.cpp | 机身树莓派使用 UltraSoundGroup 方法获取数据 |

从示例程序可以看出，SDK 提供了 2 种获取超声波数据的方法：UltraSound 和 UltraSoundGroup。

UltraSound 根据设备编号逐个获取数据，设备编号 0、1、2、3 分别代表前向、左侧、右侧和后向超声波。如前文所述，软件设计中预留了后向超声波，但实际并没有安装后向超声波设备，使用时需注意。

UltraSoundGroup 使用 vector 对数据进行封装，用户可自行选择。

使用前，需要将 SDK 包放到相应的开发板上！仅支持本机使用。

- 释放硬件资源

```
#Inquire
ps -aux | grep g1_ultrasonic
#kill
ps -aux | grep g1_ultrasonic | awk '{print $2}' | xargs kill -9
```

- 修改 CMakeLists.txt 文件

![CMakeLists.txt 配置示例](./images/cmakelists.png)

根据实际使用的平台，将 CMakeLists.txt 文件中的 xx 替换为 Nano 或 RasPi。

- 编译

```
mkdir build
cd build
cmake ..
make
```

- 运行

```
cd bin
./example_UltraSound
./example_UltraSoundGroup
```

## 7. Go1 双目鱼眼相机的开发与使用

Go1-Edu 的头部和机身共分布有 5 组双目鱼眼相机，我们为开发者提供了相应的 UnitreeCameraSDK。

### 7.1 硬件

这 5 组相机分别位于正前方、下颌、机身左右两侧及腹部。在硬件连接方面，正前方相机和下颌相机连接至头部 Nano（192.168.123.13），机身两侧的相机连接至 Nano（192.168.123.14），腹部相机连接至主 Nano 或 NX（192.168 .123.15）。

> 译注：原文上句的 IP 地址 `192.168 .123.15` 中多了一个空格；对应的实际地址见下文和表格中的 `192.168.123.15`。

各主板的系统会为相机分配设备 ID（dev ID）：

- 头部 Nano（192.168.123.13）：正前方相机 dev ID=1，下颌相机 dev ID=0。
- 机身 Nano（192.168.123.14）：左侧相机 dev ID=0，右侧相机 dev ID=1。
- 机身主 Nano（192.168.123.15）：腹部相机 dev ID=0。

为便于接收程序使用，我们为每个相机定义了端口（Port ID）：
正前方相机 Port ID=9201，下颌相机 Port ID=9202，左侧相机 Port ID=9203，右侧相机 Port ID=9204，腹部相机 Port ID=9205。

汇总如下表：

| Nano                        | dev ID | Port ID | 相机位置   |
| --------------------------- | ------ | ------- | ---------- |
| 头部 Nano（192.168.123.13） | 1      | 9201    | 正前方相机 |
| 头部 Nano（192.168.123.13） | 0      | 9202    | 下颌相机   |
| 机身 Nano（192.168.123.14） | 0      | 9203    | 左侧相机   |
| 机身 Nano（192.168.123.14） | 1      | 9204    | 右侧相机   |
| 机身 Nano（192.168.123.15） | 0      | 9205    | 腹部相机   |

相机硬件参数

| **RGB 帧分辨率：** | 1856x800（双目）     |
| ------------------------ | -------------------- |
| RGB 帧率：               | 30fps                |
| RGB 传感器技术：         | 全局快门             |
| RGB 传感器视场角：       | 222°                |
| 深度测量技术：           | 双目立体视觉         |
| 有效深度范围：           | 10cm~85cm            |
| 深度视场角：             | ＜180°              |
| 深度输出分辨率：         | 可调（默认 464x400） |
| 深度帧率：               | ≤30fps              |

### 7.2 SDK

相机 SDK 托管于 Unitree 的 GitHub 仓库，可自行下载使用。

[unitreerobotics/UnitreecameraSDK：Unitree GO1 相机 SDK（github.com）](https://github.com/unitreerobotics/UnitreecameraSDK)

相机 SDK 提供彩色和深度视频流、相机内参标定信息，以及点云和与彩色图像对齐的深度图像。

SDK 包含以下内容：

- doc —— 文档
- examples —— 示例程序
- include —— 头文件
- lib —— 库文件
- CmakeLists.txt —— cmake 文件
- stereo_camera_config.yaml —— 点云图像、深度图像读取配置文件
- trans_rect_config.yaml —— 传输配置文件

其中，examples 中提供了以下示例程序：

- example_getCalibParamsFile.cc —— 获取相机标定参数
- example_getDepthFrame.cc —— 获取相机深度帧
- example_getPointCloud.cc —— 获取相机点云图像
- example_getRawFrame.cc —— 获取相机原始图像
- example_getRectFrame.cc —— 获取相机处理后的图像
- example_getimagetrans.cc —— 接收通过网络传输的图像
- example_putImagetrans.cc —— 通过网络发送图像
- example_share.cc —— 共享内存代码示例，不向用户开放

前五个示例在本地调用相机，直接编译运行即可；两个传输示例分别用于发送和接收，需要分别运行。

### 7.3 SDK 使用示例

使用 SDK 前，需要终止内置的相机调用程序，才能成功获取图像。与相机相关的程序有 4 个：point_cloud_node、mqttControlNode、live_human_pose 和 rosnode，分别用于点云图像、传输、人体识别等功能。可以使用 ps -aux 命令查询其状态，并在使用 SDK 前终止这些进程，以解除相机占用、释放算力。

```
ps -aux | grep point_cloud_node
ps -aux | grep mqttControlNode
ps -aux | grep live_human_pose
ps -aux | grep rosnode
```

```
ps -aux | grep point_cloud_node | awk '{print $2}' | xargs kill -9
ps -aux | grep mqttControlNode | awk '{print $2}' | xargs kill -9
ps -aux | grep live_human_pose | awk '{print $2}' | xargs kill -9
ps -aux | grep rosnode | awk '{print $2}' | xargs kill -9
```

为便于理解，下面以几种获取图像的方式为例进行说明。

#### 7.3.1 机内板卡获取本板卡的本地相机图像

本节以 14 号板卡为例，获取右侧相机的校正图像。14 号板卡需要连接 HDMI 显示器、鼠标和键盘等设备，所有操作均在该板卡上完成。

##### 7.3.1.1 下载相机 SDK

自行下载 UnitreecameraSDK，并将其放在连接了相机的板卡上。

[unitreerobotics/UnitreecameraSDK：Unitree GO1 相机 SDK（github.com）](https://github.com/unitreerobotics/UnitreecameraSDK)

如果板卡已连接互联网，可以使用 git 命令下载最新的相机 SDK。

```
git clone https://github.com/unitreerobotics/UnitreecameraSDK.git
```

##### 7.3.1.2 停止板卡自带的相机相关进程

```
ps -aux | grep point_cloud_node | awk '{print $2}' | xargs kill -9
ps -aux | grep mqttControlNode | awk '{print $2}' | xargs kill -9
ps -aux | grep live_human_pose | awk '{print $2}' | xargs kill -9
ps -aux | grep rosnode | awk '{print $2}' | xargs kill -9
```

如本节开头所述，需要终止 point_cloud_node、mqttControlNode、live_human_pose 和 rosnode 进程（并非所有进程都存在，例如 live_human_pose 仅存在于主 Nano 上）。终止后，可以使用进程查询命令确认进程是否已成功结束。

##### 7.3.1.3 编译并运行 example_getRectFrame

- 编译

```
cd UnitreecameraSDK
mkdir build
cd build
cmake ..
make
```

- 运行

编译完成后，UnitreecameraSDK 目录下会生成 bins 文件夹，然后运行程序。

```
cd ..
./bins/example_getRectFrame
```

注意：不要先 cd 到 bins 目录再运行，否则会缺少依赖。

运行成功后的效果如下图所示：

![图示](./images/example_getRectFrame.png)

#### 7.3.2 机内板卡之间的图像传输

本节以 15 号板卡获取 13 号板卡的正前方相机图像为例。15 号板卡需要连接 HDMI 显示器、鼠标和键盘等设备，所有操作均在 15 号板卡上进行。

##### 7.3.2.1 下载相机 SDK

自行下载 UnitreecameraSDK，并将其放在所需的板卡上。
如果板卡已连接互联网，可以使用 git 命令下载最新的相机 SDK。

```
git clone https://github.com/unitreerobotics/UnitreecameraSDK.git
```

##### 7.3.2.2 将相机 SDK 发送到头部 Nano

由于头部 Nano 未向用户提供可用的 HDMI 和 USB 接口，可以使用 scp 工具将 SDK 文件夹发送到头部 Nano。

```
scp -r UnitreecameraSDK unitree@192.168.123.13:/home/unitree/
```

##### 7.3.2.3 远程连接头部 Nano

```
ssh unitree@192.168.123.13
password:123
```

##### 7.3.2.4 停止头部 Nano 自带的相机相关进程

```
ps -aux | grep point_cloud_node | awk '{print $2}' | xargs kill -9
ps -aux | grep mqttControlNode | awk '{print $2}' | xargs kill -9
ps -aux | grep live_human_pose | awk '{print $2}' | xargs kill -9
ps -aux | grep rosnode | awk '{print $2}' | xargs kill -9
```

如本节开头所述，需要终止 point_cloud_node、mqttControlNode、live_human_pose 和 rosnode 进程（并非所有进程都存在，例如 live_human_pose 仅存在于主 Nano 上）。终止后，可以使用进程查询命令确认进程是否已成功结束。

##### 7.3.2.5 修改传输配置参数文件 trans_rect_config.yaml

```
cd UnitreecameraSDK
vim trans_rect_config.yaml
```

```
%YAML:1.0
---
# [pls dont change] The log level 
LogLevel: !!opencv-matrix
   rows: 1
   cols: 1
   dt: d
   data: [ 1. ]
# [pls dont change] The threshold is applied to detecd point cloud
Threshold: !!opencv-matrix
   rows: 1
   cols: 1
   dt: d
   data: [ 190. ]
#[pls dont change] it's a switch for a algorithm in the process of computing stereo disparity 
Algorithm: !!opencv-matrix
   rows: 1
   cols: 1
   dt: d
   data: [1. ]
#UDP address for image transfer   192.168.123.IpLastSegment
IpLastSegment: !!opencv-matrix
   rows: 1
   cols: 1
   dt: d
   data: [ 15. ]
#This place should be changed to the actual receiving IP
#########################################
#DeviceNode
DeviceNode: !!opencv-matrix
   rows: 1
   cols: 1
   dt: d
   data: [ 1. ]
#To change the device number to what is needed, you can refer to the above
#########################################
#fov (perspective 60~140) 
hFov: !!opencv-matrix
   rows: 1
   cols: 1
   dt: d
   data: [ 90. ]
#image size ([1856,800] or [928,400])
FrameSize: !!opencv-matrix
   rows: 1
   cols: 2
   dt: d
   data: [ 1856., 800. ]
#rectified frame size
RectifyFrameSize: !!opencv-matrix
   rows: 1
   cols: 2
   dt: d
   data: [ 928., 800. ]
#FrameRate, it gives the limitation for transmission rate(FPS)
FrameRate: !!opencv-matrix
   rows: 1
   cols: 1
   dt: d
   data: [ 3e+01 ]
#0 ori img - right  1 ori img - stereo  2 rect img - right  3 rect img - stereo   -1 不传图
Transmode: !!opencv-matrix
   rows: 1
   cols: 1
   dt: d
   data: [ 2. ] 
#The transmode here, 0 and 1 cannot be used, you need to set 2 or 3
#########################################
#Transmission rate(FPS) in the UDP transmitting process. <= FrameRate
Transrate: !!opencv-matrix
   rows: 1
   cols: 1
   dt: d
   data: [ 3e+01 ] 
# [pls dont change]  It's a switch in distortion process of fisheye camera. 1 represents “Longitude and latitude expansion of fisheye camera”;  2 represnets "Perspective distortion correction".
Depthmode: !!opencv-matrix
   rows: 1
   cols: 1
   dt: d
   data: [ 1. ] 
 # empty reserved IO
Reserved: !!opencv-matrix
   rows: 3
   cols: 3
   dt: d
```

##### 7.3.2.6 编译运行`example_putImagetrans`

- 编译

```
cd UnitreecameraSDK
mkdir build
cd build
cmake ..
make
  
```

- 运行

编译完成后，UnitreecameraSDK 目录下会生成 bins 文件夹，然后运行发送程序。

```
cd ..
./bins/example_putImagetrans
```

注意：不要先 cd 到 bins 目录再运行，否则会缺少依赖。
运行成功后的效果如下图所示：

![图示](./images/run_example_put_1.png)

注意：重新编译并运行发送程序时，有时会报错，这可能与发送进程尚未终止有关。
此时，可以终止以下程序后重试。
`ps -aux | grep send_image_client | awk '{print $2}' | xargs kill -9`

##### 7.3.2.7 在 15 号板卡上编译并运行 example_getimagetrans

- 编辑 example_getimagetrans.cc

```
#include <opencv2/opencv.hpp>
#include <iostream>
int main(int argc,char** argv)
{
    std::string IpLastSegment = "15";//改为当前板卡的IP
    int cam = 1;//前方端口为1（9201）
```

- 编译

```
cd UnitreecameraSDK
mkdir build
cd build
cmake ..
make
```

- 运行

```
cd ..
./bins/examples_getimagetrans
```

> 译注：上方运行命令中的 `examples_getimagetrans` 与本节标题及示例源文件中的 `example_getimagetrans` 拼写不一致。命令按原文保留，实际可执行文件名请以编译结果为准。

注意：不要先 cd 到 bins 目录再运行，否则会缺少依赖。
程序正常运行后，即可看到获取的图像。

注意：
如果发送端已发送图像，但接收程序无法接收，可以在终端输入以下命令进行测试：
`gst-launch-1.0 udpsrc port=9201 ! application/x-rtp, media=video, encoding-name=H264 ! rtph264depay ! h264parse ! omxh264dec ! videoconvert ! autovideosink`

#### 7.3.3 客户端 PC 获取头部前置相机的单幅图像

本节以客户端 PC 通过网线获取 13 号板卡上前置相机的图像为例进行说明。

##### 7.3.3.1 配置客户端 PC 的网络

通过网线连接客户端 PC 和机器狗，并配置 PC 的有线网卡。
以下为配置本机 IP 网段的示例，请根据实际情况进行设置。

```
sudo ifconfig eth0 192.168.123.100/24
sudo ifconfig eth0 up
ifconfig
```

##### 7.3.3.2 下载相机 SDK

自行下载 UnitreecameraSDK，并将其放到所需的板卡和 PC 上。

[unitreerobotics/UnitreecameraSDK：Unitree GO1 相机 SDK（github.com）](https://github.com/unitreerobotics/UnitreecameraSDK)

如果板卡和 PC 已连接互联网，可以使用 git 命令下载最新的相机 SDK。

```
git clone https://github.com/unitreerobotics/UnitreecameraSDK.git
```

##### 7.3.3.3 配置头部板卡发送图像

请参阅第 6.3.2.2 - 6.3.2.6 节，此处不再赘述。

> 译注：原文的章节编号可能有误，按本文结构应为第 7.3.2.2–7.3.2.6 节。

##### 7.3.3.4 配置本机 PC 的环境依赖

1. 安装 GStreamer 依赖

```
sudo apt update
sudo apt install -y libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev libgstreamer-plugins-bad1.0-dev libgstreamer-plugins-good1.0-dev
sudo apt install -y gstreamer1.0-plugins-base gstreamer1.0-plugins-good gstreamer1.0-plugins-bad gstreamer1.0-plugins-ugly
sudo apt install -y gstreamer1.0-tools gstreamer1.0-libav
sudo apt install -y gstreamer1.0-doc gstreamer1.0-x gstreamer1.0-alsa gstreamer1.0-gl gstreamer1.0-gtk3 gstreamer1.0-qt5 gstreamer1.0-pulseaudio
```

如果安装失败，可尝试使用代理访问网络或更换软件源。
如需更换软件源，可以尝试使用 ustc.edu.cn 的镜像源。

2. 从源码编译并安装 opencv4.1.1

  下载 opencv4.1.1 源码

  [相关软件环境库 - OneDrive (live.com)](https://onedrive.live.com/?authkey=!AAgd-2ZcuPDFM4E&cid=CDE1BA91EFBCF992&id=CDE1BA91EFBCF992!739&parId=CDE1BA91EFBCF992!738&o=OneUp)

  解压、编译并安装

```
mkdir build
cd build
cmake -D OPENCV_GENERATE_PKGCONFIG=YES ..
make -j4
sudo make install
```

如果编译时出现错误 `fatal error: Eigen/Core: No such file or directory`：

1. 手动安装 eigen3（通常已安装）
   `sudo apt install libeigen3-dev`
2. 如果安装后仍然出现此错误，可以修改源码中 eigen 的路径
   打开文件 `~/opencv-4.1.1/modules/core/include/opencv2/core/private.hpp`，将 `# include <Eigen/Core>` 修改为 `# include <eigen3/Eigen/Core>`，然后重新编译。

##### 7.3.3.5 在本机 PC 上编译并运行 example_getimagetrans

● 编辑 example_getimagetrans.cc

```
#include <opencv2/opencv.hpp>
#include <iostream>
int main(int argc,char** argv)
{
    std::string IpLastSegment = "100";//改为当前PC的IP
    int cam = 1;//前方端口为1（9201）
```

注意：如果 PC 使用 AMD64（X86）平台，需要修改接收程序中的解码器：
`std::string udpstrBehindData = " ! application/x-rtp,media=video,encoding-name=H264 ! rtph264depay ! h264parse ! avdec_h264 ! videoconvert ! appsink";`

如果 PC 使用 ARM64 平台，则保留原解码器即可：
`std::string udpstrBehindData = " ! application/x-rtp,media=video,encoding-name=H264 ! rtph264depay ! h264parse ! omxh264dec ! videoconvert ! appsink";`

- 编译

```
  cd UnitreecameraSDK
  mkdir build
  cd build
  cmake ..
  make
```

- 运行

```
cd ..
./bins/examples_getimagetrans
```

  注意：不要通过 cd 进入 bins 目录后运行程序，否则会缺少依赖。
  程序正常运行后，即可看到获取的图像：

注意：
如果发送端已经发送图像，但程序无法接收，可以在 PC 终端输入以下命令进行测试：
PC 使用 AMD64（X86）平台
`gst-launch-1.0 udpsrc port=9201 ! application/x-rtp, media=video, encoding-name=H264 ! rtph264depay ! h264parse ! avdec_h264 ! videoconvert ! autovideosink`

PC 使用 ARM64 平台
`gst-launch-1.0 udpsrc port=9201 ! application/x-rtp, media=video, encoding-name=H264 ! rtph264depay ! h264parse ! omxh264dec ! videoconvert ! autovideosink`

#### 7.3.4 同时获取头部前置相机和下颌相机的图像

有时需要同时采集一块 Nano 上两台相机的图像。此时，可以创建两个传输配置文件 trans_rect_config_cam1.yaml 和 trans_rect_config_cam2.yaml，再创建两个发送程序并分别运行，以同时发送两台相机的图像。当然，也可以在同一个程序中分别进行两路传输。
例如：

```
int main(int argc, char *argv[])
{
    UnitreeCamera cam0("trans_rect_config_cam1.yaml"); ///< init camera by device node number
    UnitreeCamera cam1("trans_rect_config_cam2.yaml"); ///< init camera by device node number
    if(!cam0.isOpened())   ///< get camera open state
        exit(EXIT_FAILURE);   
    if(!cam1.isOpened())   ///< get camera open state
        exit(EXIT_FAILURE);      
    cam0.startCapture(true,false); ///< disable share memory sharing and able image h264 encoding
    cam1.startCapture(true,false); ///< disable share memory sharing and able image h264 encoding

    usleep(500000);
    while(cam0.isOpened()&&cam1.isOpened())
    {
        cv::Mat left0,right0, left1, right1;
        if(!cam0.getRectStereoFrame(left0,right0))
        {
            usleep(500);
            continue;
        }
         if(!cam1.getRectStereoFrame(left1,right1))
        {
            usleep(500);
            continue;
        }
        char key = cv::waitKey(10);
        if(key == 27) // press ESC key
           break;
    }
  
    cam0.stopCapture(); ///< stop camera capturing
    cam1.stopCapture(); ///< stop camera capturing
    return 0;
}

```

#### 7.3.5 使用 UnitreecameraSDK 时的常见错误及解决方法

##### 7.3.5.1 出现错误时先同步系统时间

错误原因：系统时间导致编译报错或编译失败。
解决方法：https://blog.csdn.net/n_fly/article/details/123270214

##### 7.3.5.2 编译时出现 cannot find -ludev 错误

![img](./images/udev.png)

错误原因：缺少 usb 和 udev 相关依赖
解决方法：`sudo apt-get install libusb-1.0-0-dev libusb-dev libudev-dev`。

### 7.4 使用 python 编写图像接收程序

```
import cv2

class camera:
    def __init__(self, cam_id = None, width = 640, height = 480):
        self.width = 640
        self.cam_id = cam_id
        self.width = width
        self.height = height
    def get_img(self):
        IpLastSegment = "123"
        cam = self.cam_id
        udpstrPrevData = "udpsrc address=192.168.123."+ IpLastSegment + " port="
        udpPORT = [9201,9202,9203,9204,9205]
        udpstrBehindData = " ! application/x-rtp,media=video,encoding-name=H264 ! rtph264depay ! h264parse ! avdec_h264 ! videoconvert ! appsink"
        udpSendIntegratedPipe_0 = udpstrPrevData +  str(udpPORT[cam-1]) + udpstrBehindData
        print(udpSendIntegratedPipe_0)

        self.cap = cv2.VideoCapture(udpSendIntegratedPipe_0)

    def demo(self):
        self.get_img()  
        while(True):
            self.ret, self.frame = self.cap.read()
            self.frame = cv2.resize(self.frame, (self.width, self.height))
            if self.cam_id == 1:
                self.frame = cv2.flip(self.frame, -1)
            if self.frame is not None:
                cv2.imshow("video0", self.frame)
            if cv2.waitKey(2) & 0xFF == ord('q'):
                break
        self.cap.release()
        cv2.destroyAllWindows()

```

注意：使用 pip3 安装 opencv-python 和 opencv-contrib-python 会缺少依赖，必须从源码安装 opencv。
