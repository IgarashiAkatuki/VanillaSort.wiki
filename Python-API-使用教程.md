# Python API 使用教程

[English](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Python-API) | **简体中文** · [Wiki 首页](https://github.com/IgarashiAkatuki/VanillaSort/wiki/%E4%B8%AD%E6%96%87-Wiki)

**VanillaSort 0.3.0** 新增了可跟踪漂移的完整引擎。建议先用 `vanillasort.sort(recording)` 运行。完整流程请按[安装与部署](https://github.com/IgarashiAkatuki/VanillaSort/wiki/%E5%AE%89%E8%A3%85%E4%B8%8E%E9%83%A8%E7%BD%B2)一并安装 `pandas`。[选择分选流程](https://github.com/IgarashiAkatuki/VanillaSort/wiki/%E5%88%86%E9%80%89%E6%B5%81%E7%A8%8B)列出了旧参数触发局部流程的条件。

## 1. 创建或加载记录

`vanillasort.sort()` 接收 SpikeInterface `BaseRecording`。可以通过 SpikeInterface 读取器加载采集文件，也可以封装 NumPy 数组：

```python
import numpy as np
from spikeinterface.core import NumpyRecording

with np.load("recording.npz", allow_pickle=False) as data:
    traces = data["traces"].astype(np.float32)
    coords = data["coords"].astype(np.float32)
    fs_hz = float(data["fs_hz"])

recording = NumpyRecording(traces_list=[traces], sampling_frequency=fs_hz)
recording.set_dummy_probe_from_locations(coords)
```

输入采用原始电压、有限二维通道坐标（微米）、每组或每个 shank 至少四个触点、每段至少 100 个采样点。坐标顺序与通道顺序一致。存在通道增益和偏移时程序自动应用；其余情况提供统一电压尺度的 traces。滤波与归一化在内部执行。

VanillaSort 保留输入采样率和各段采样时钟。默认配置的处理路径使用最高 6 kHz 的滤波截止频率，因此采样率应高于 12 kHz。模型波形长度和时间窗口半径以采样点计。

已有真实探针的记录请保留原始探针、shank 和分组信息。上面的数组示例用模拟探针表示单个通道组。

## 2. 分选并查看单元

```python
import json
from pathlib import Path
import vanillasort

out = Path("output/api-recording")
sorting = vanillasort.sort(recording, output_folder=out, device="auto", seed=0)
run = json.loads((out / "run.json").read_text(encoding="utf-8"))
print(run.get("pipeline", "local"), sorting.get_num_units())
for unit_id in sorting.unit_ids:
    samples = sorting.get_unit_spike_train(unit_id, segment_index=0)
    print(unit_id, len(samples))
if "main_channel_id" in sorting.get_property_keys():
    print(sorting.get_property("main_channel_id"))
```

返回的 `BaseSorting` 使用各段内从零开始的采样点索引，除以 `sorting.get_sampling_frequency()` 得到秒数。完整流程可能不包含 `main_channel_id`，读取前应先检查属性名。

`output_folder=None` 时结果保留在内存。指定新建或空目录会保存 `sorting/`、`events.npz` 和 `run.json`。只有局部流程会额外保存逐邻域数组。两种输出结构见[输出与结果分析](https://github.com/IgarashiAkatuki/VanillaSort/wiki/%E8%BE%93%E5%87%BA%E4%B8%8E%E7%BB%93%E6%9E%9C%E5%88%86%E6%9E%90)。

## 3. 重新加载结果

```python
from spikeinterface.core import load

restored = load("output/api-recording/sorting")
restored.register_recording(recording)
```

## 4. 调整完整引擎

下例使用符合条件的单段 30 kHz 记录，限制共享工作站上的并行度。采样率或模型可能变化时，建议先按默认的 `pipeline="auto"` 运行。

```python
import vanillasort

sorting = vanillasort.sort(
    recording, pipeline="full", device="auto", verbose=True,
    engine_kwargs={"cpu_threads": 4, "gmm_workers": 2, "post_workers": 4},
    output_folder="output/api-full",
)
```

需要查看各阶段诊断时，可调用 `vanillasort.sort_recording(recording, work_folder="scratch", cpu_threads=4)`。此入口直接接受引擎关键字参数，返回 `(sorting, audit, decisions, ledger, additions)`。临时工作目录、输出目录、参数优先级及调参步骤见[引擎参数](https://github.com/IgarashiAkatuki/VanillaSort/wiki/%E5%BC%95%E6%93%8E%E5%8F%82%E6%95%B0)。

多段输入请参阅[选择分选流程](https://github.com/IgarashiAkatuki/VanillaSort/wiki/%E5%88%86%E9%80%89%E6%B5%81%E7%A8%8B)中的逐段示例。0.3.0 的完整流程可能在拼接结果时出错。可逐段运行，或用 `pipeline="local"` 返回一个多段结果。

## 5. 局部流程的自定义门控

```python
import numpy as np
import vanillasort

def keep_events(context):
    ranked = np.sort(context.snrs, axis=1)
    return (context.scores >= 0.2) | (
        (ranked[:, -1] >= 3) & (ranked[:, -2] >= 2)
    )

sorting = vanillasort.sort(
    recording,
    pipeline="local",
    components=22,
    threshold=0.139,
    enable_gate=True,
    gate_fn=keep_events,
    output_folder="output/api-custom-gate",
)
```

每组通过得分阈值的非空候选事件对应一次 `vanillasort.gating.GateContext` 回调。函数返回形状 `(N,)` 的布尔保留掩码，在通道归属筛选和跨邻域去重之前执行。自定义门控使用 `enable_gate=True`，接管内置 SNR 规则及直接保留步骤。

| 字段 | 形状 / 类型 | 含义 |
| --- | --- | --- |
| `samples` | `(N,)` | 当前段内的采样点索引。 |
| `scores` | `(N,)` | 检测器 sigmoid 得分。 |
| `snrs` | `(N, 4)` | 按输入通道顺序排列的逐事件 SNR。 |
| `channel_ids` | `(4,)` | 原始通道 ID。 |
| `channel_locations` | `(4, 2)` | 微米坐标。 |
| `fs_hz` | 浮点数 | 记录采样率。 |
| `segment_index`、`neighborhood_index` | 整数 | 当前记录段与邻域。 |
| `profile` | 字符串 | 预处理配置名称。 |
| `event_snr_radius` | 整数 | SNR 测量半径，单位为采样点。 |

数组是只读 CPU 副本。返回布尔数组或列表；形状、类型错误及回调异常会结束本次运行。实验记录中保存回调代码和捕获参数。回调名称与解析后的配置写入 `run.json` 和 `sorting.get_annotation("detection_gate")`。

## 此接口的专用参数

| 参数 | 默认值 | 用途 |
| --- | --- | --- |
| `recording` | 必填 | 输入 `BaseRecording`。 |
| `output_folder` | `None` | 新目录或空目录。 |
| `verbose` | `True` | 终端进度显示。 |
| `gate_fn` | `None` | 事件选择 Python 回调。 |
| `pipeline` | `"auto"` | 可选 `"auto"`、`"full"` 或 `"local"`。 |
| `engine_kwargs` | `None` | 完整引擎的参数字典。 |

模型、设备、聚类及可序列化门控参数见[参数配置](https://github.com/IgarashiAkatuki/VanillaSort/wiki/%E5%8F%82%E6%95%B0%E9%85%8D%E7%BD%AE)。API 随机种子默认为 0，CLI 默认为 30。
