# ONNX Runtime Python API 常用函数教程

> 版本：本机 `onnxruntime==1.29.0`（GPU 版，含 TensorRT/CUDA/CPU 三个 EP）
> 官方文档：https://onnxruntime.ai/docs/api/python/api_summary.html
> 本教程所有示例围绕本项目 [deploy/play_mujoco.py](deploy/play_mujoco.py) 里的 `policy.onnx` 展开。

## 目录

1. [核心认知：一个 session 跑一个模型](#1-核心认知一个-session-跑一个模型)
2. [InferenceSession：加载模型](#2-inferencesession加载模型)
3. [run()：执行推理](#3-run执行推理)
4. [输入输出元数据：get_inputs / get_outputs](#4-输入输出元数据get_inputs--get_outputs)
5. [Execution Provider：选设备](#5-execution-provider选设备)
6. [SessionOptions：调优参数](#6-sessionoptions调优参数)
7. [RunOptions：单次运行参数](#7-runoptions单次运行参数)
8. [IOBinding：零拷贝与设备内存](#8-iobinding零拷贝与设备内存)
9. [全局工具函数](#9-全局工具函数)
10. [本项目最佳实践清单](#10-本项目最佳实践清单)

---

## 1. 核心认知：一个 session 跑一个模型

onnxruntime（下称 ort）的用法极简，90% 的场景只需要三步：

```python
import onnxruntime as ort

# ① 建会话（加载并编译模型）
session = ort.InferenceSession("policy.onnx", providers=["CPUExecutionProvider"])

# ② 拿到输入名和形状
input_name = session.get_inputs()[0].name

# ③ 喂数据、跑、拿结果
import numpy as np
obs = np.random.randn(48).astype(np.float32)
action = session.run(None, {input_name: obs[None, :]})[0]
```

`InferenceSession` 是唯一的核心对象——它把模型解析、图优化、执行计划全部封装好，之后反复调用 `run()` 即可，开销集中在第一次构建，后续推理是纯 C++ 执行。

---

## 2. InferenceSession：加载模型

### 构造签名

```python
ort.InferenceSession(
    path_or_bytes,                              # .onnx 文件路径，或模型的 bytes / BytesIO
    sess_options=None,                          # SessionOptions，见第 6 节
    providers=None,                             # 执行提供者列表，见第 5 节
    provider_options=None,                      # 每个 provider 的键值配置
)
```

### 三种加载方式

```python
# ① 文件路径（本项目用法）
session = ort.InferenceSession("policy.onnx")

# ② 字节串（适合模型嵌入 / 从网络下载后直接加载）
with open("policy.onnx", "rb") as f:
    model_bytes = f.read()
session = ort.InferenceSession(model_bytes)

# ③ 显式指定 provider（部署时建议，避免自动 fallback 到不想要的设备）
session = ort.InferenceSession(
    "policy.onnx",
    providers=["CPUExecutionProvider"],
)
```

> 若不传 `providers`，ort 会按「当前可用 provider 的优先级」自动挑一个。真机部署建议**显式写死**，避免自动选中 GPU 导致冷启动慢或设备缺失报错。

---

## 3. run()：执行推理

### 签名

```python
outputs = session.run(
    output_names,       # 想要哪些输出的名字列表；None = 全部输出
    input_feed,         # dict：{输入名: 数值}
    run_options=None,   # RunOptions，见第 7 节
)
```

### 返回值

`run()` 返回一个 **list**，按 `output_names` 的顺序排列（若传 `None` 则按模型输出顺序）。每个元素是一个 `np.ndarray`。

### 本项目实际用法

```python
class Policy:
    def __init__(self, path: str):
        self.session = ort.InferenceSession(path, providers=["CPUExecutionProvider"])
        self.input_name = self.session.get_inputs()[0].name

    def __call__(self, obs: np.ndarray) -> np.ndarray:
        x = np.asarray(obs, dtype=np.float32)[None, :]   # 补 batch 维
        return self.session.run(None, {self.input_name: x})[0][0]
```

拆解：
- `input_feed` 的 key 必须与 `get_inputs()[0].name` 完全一致（ort 按名字喂，不按位置）。
- `None` = 要全部输出；`policy.onnx` 只有一个输出，所以 `[0]` 拿到 `(1, 12)` 的动作。
- 再 `[0]` 去掉 batch 维，得到 `(12,)`。

### 取单个输出的另一种写法

```python
# 若模型有多个输出，只想要其中某个
result = session.run(["action"], {input_name: x})  # 只返回名为 "action" 的输出
```

---

## 4. 输入输出元数据：get_inputs / get_outputs

加载模型后，先读它的“接口说明书”，这是写对 `input_feed` 和解析输出的前提。

```python
inp = session.get_inputs()      # list[NodeArg]
out = session.get_outputs()     # list[NodeArg]
```

`NodeArg` 三个最常用属性：

| 属性 | 类型 | 含义 | 本例值 |
|---|---|---|---|
| `.name` | str | 输入/输出名 | `"obs"`（看模型而定） |
| `.shape` | list[int \| str] | 各维大小，动态维是字符串 | `[1, 48]` 或 `[None, 48]` |
| `.type` | str | 元素类型 | `"tensor(float)"` |

```python
for i in session.get_inputs():
    print(i.name, i.shape, i.type)
# obs [1, 48] tensor(float)

for o in session.get_outputs():
    print(o.name, o.shape, o.type)
# action [1, 12] tensor(float)
```

> `shape` 里的 `None` / `"batch"` 表示动态维——ort 不会替你推断，喂数据时必须自己补上 batch 维（`obs[None, :]`）。本项目 [play_mujoco.py:75](deploy/play_mujoco.py#L75) 直接用 `shape[1]` 取观测维度，前提是第 0 维是 batch。

---

## 5. Execution Provider：选设备

Execution Provider（EP）决定模型在哪种硬件/后端上跑。这是部署最常踩的坑。

### 查可用 provider

```python
import onnxruntime as ort

print(ort.get_available_providers())
# 本机：['TensorrtExecutionProvider', 'CUDAExecutionProvider', 'CPUExecutionProvider']
```

- `ort.get_available_providers()` → **当前已安装、可直接用**的 provider。
- `ort.get_all_providers()` → ort 支持的全部 provider 名（包含未安装的）。

### 常用 provider 对照

| Provider 字符串 | 后端 | 备注 |
|---|---|---|
| `CPUExecutionProvider` | CPU | 一定有，最稳，真机部署首选 |
| `CUDAExecutionProvider` | NVIDIA GPU | 需 `onnxruntime-gpu` + CUDA/cuDNN |
| `TensorrtExecutionProvider` | NVIDIA GPU (TRT) | 需 TensorRT，首推理慢、之后快 |
| `CoreMLExecutionProvider` | macOS | 需 `onnxruntime-coreml` |
| `OpenVINOExecutionProvider` | Intel | 需单独安装 |

### 指定与 fallback

```python
# 优先 GPU，失败自动落到 CPU
session = ort.InferenceSession(
    "policy.onnx",
    providers=["CUDAExecutionProvider", "CPUExecutionProvider"],
)

# 只允许 CPU（本项目部署选择）
session = ort.InferenceSession("policy.onnx", providers=["CPUExecutionProvider"])
```

> `providers` 是有序列表：前面的优先。若某个 provider 初始化失败，ort 会**静默** fallback 到下一个。排查“为什么没在 GPU 上跑”时，第一件事是打印 `session.get_providers()` 看它实际选中了谁。

### 给 provider 传配置

```python
session = ort.InferenceSession(
    "policy.onnx",
    providers=["CUDAExecutionProvider"],
    provider_options=[{"device_id": 0}],          # 选第 0 张卡
)
# 或通过 SessionOptions 追加，见第 6 节
```

---

## 6. SessionOptions：调优参数

`SessionOptions` 控制图优化、线程、日志等**会话级**配置。

```python
so = ort.SessionOptions()

# 线程数（CPU EP 下影响明显）
so.intra_op_num_threads = 4        # 单算子内部并行线程
so.inter_op_num_threads = 1        # 算子间并行线程
# 真机实时循环：intra 设成物理核数，inter 设 1 避免抢占

# 图优化级别
so.graph_optimization_level = ort.GraphOptimizationLevel.ORT_ENABLE_ALL  # 默认，全开

# 日志严重程度（0 最啰嗦，4 只报错）
so.log_severity_level = 3

session = ort.InferenceSession("policy.onnx", sess_options=so)
```

`GraphOptimizationLevel` 三个档位：

| 档位 | 含义 | 适用 |
|---|---|---|
| `ORT_DISABLE_ALL` | 关优化 | 调试，验证是不是优化引入问题 |
| `ORT_ENABLE_BASIC` | 基础算子融合 | 保守场景 |
| `ORT_ENABLE_ALL` | 全部优化（默认） | 生产，几乎总是最优 |

---

## 7. RunOptions：单次运行参数

`RunOptions` 针对**单次** `run()`，最常用的是控制日志与“只跑一次”。

```python
ro = ort.RunOptions()
ro.log_severity_level = 4          # 单次推理的日志级别（覆盖 session 全局）
# ro.run_tag = "my_tag"            # 给这次运行打标签，便于 profiling 追踪

result = session.run(None, {input_name: x}, ro)
```

> 99% 场景不需要 `RunOptions`。只有当你反复触发 ort 的告警日志、想局部压日志时才会用到。

---

## 8. IOBinding：零拷贝与设备内存

默认 `run()` 会在 Python 侧和 C++ 侧之间做内存拷贝。对于 GPU 推理、或数据已在设备内存中的场景，用 `IOBinding` 可以**避免往返拷贝**，降低延迟。

```python
io = session.io_binding()

# 把输入张量绑定到指定设备（GPU 时数据直接留在显存）
x = np.random.randn(1, 48).astype(np.float32)
io.bind_cpu_input(input_name, x)          # 数据在 CPU
# io.bind_input(name, device_type, device_id, element_type, shape, buffer_ptr)  # 设备内存

# 预分配输出缓冲，避免每次 run 都新开一块
out = np.zeros((1, 12), dtype=np.float32)
io.bind_output("action", out)             # 输出写进你给的 out

session.run_with_iobinding(io)

print(out)                                # 结果已写入 out
```

> 对本项目这种 CPU、48→12 的小网络，`run()` 的拷贝开销可忽略，**不必上 IOBinding**。当输入是大图像、或要在 GPU 上高频推理时才考虑。

---

## 9. 全局工具函数

```python
import onnxruntime as ort

ort.__version__                    # '1.29.0'
ort.get_version_string()           # '1.29.0'
ort.get_available_providers()      # 可用的 EP 列表
ort.get_all_providers()            # 全部 EP 名
ort.get_device()                   # 当前运行设备，如 'GPU'
ort.get_build_info()               # 编译信息字符串（含 CUDA 版本）
ort.set_seed(42)                   # 设随机种子（影响部分算子的 dropout 等）
ort.set_default_logger_severity(3) # 全局默认日志级别
```

排查环境最常用的两条：

```python
print(ort.get_available_providers())  # 能跑在哪儿
print(ort.get_device())               # 现在跑在哪儿
```

---

## 10. 本项目最佳实践清单

结合 [play_mujoco.py](deploy/play_mujoco.py) 的部署代码，记住这五条：

1. **显式指定 provider**：`providers=["CPUExecutionProvider"]`，别依赖自动选择，真机部署可预测。
2. **dtype 必须 `float32`**：训练导出的是 fp32 图，`np.asarray(obs, dtype=np.float32)` 强转，避免 ort 报 dtype 不匹配。
3. **补 batch 维**：输入 shape 是 `[1, 48]`，用 `obs[None, :]` 升维；输出 `[0][0]` 降维。
4. **按名字喂输入**：`input_feed` 的 key 用 `get_inputs()[0].name`，不要手写硬编码。
5. **复用 session**：`InferenceSession` 只在启动时建一次，循环里只调 `run()`，不要在每步循环里重建——构建开销远大于推理。

### 最简模板（可直接抄）

```python
import numpy as np
import onnxruntime as ort

class OnnxPolicy:
    def __init__(self, path: str):
        self.sess = ort.InferenceSession(path, providers=["CPUExecutionProvider"])
        self.inp = self.sess.get_inputs()[0].name
        self.dim = self.sess.get_inputs()[0].shape[1]

    def __call__(self, obs: np.ndarray) -> np.ndarray:
        x = np.asarray(obs, dtype=np.float32).reshape(1, self.dim)
        return self.sess.run(None, {self.inp: x})[0][0]
```
