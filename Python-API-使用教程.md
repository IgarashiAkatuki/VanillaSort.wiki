# Python API 使用教程

[English](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Python-API) | **简体中文** · [Wiki 首页](https://github.com/IgarashiAkatuki/VanillaSort/wiki/%E4%B8%AD%E6%96%87-Wiki)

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
recording.set_channel_locations(coords)
```

输入采用原始电压、有限二维通道坐标（微米）、每组或每个 shank 至少四个触点、每段至少 100 个采样点。坐标顺序与通道顺序一致。存在通道增益和偏移时程序自动应用；其余情况提供统一电压尺度的 traces。滤波与归一化在内部执行。

VanillaSort 保留输入采样率和各段采样时钟。默认配置的处理路径使用最高 6 kHz 的滤波截止频率，因此采样率应高于 12 kHz。模型波形长度和时间窗口半径以采样点计。

## 2. 分选并查看单元

```python
import vanillasort

sorting = vanillasort.sort(
    recording,
    components=22,
    output_folder="output/api-recording",
    device="auto",
    seed=0,
)

for unit_id in sorting.unit_ids:
    samples = sorting.get_unit_spike_train(unit_id, segment_index=0)
    print(unit_id, len(samples))

print(sorting.get_property("main_channel_id"))
```

返回的 `BaseSorting` 可接入 SpikeInterface 分析工具。尖峰序列采用各段内从零开始的采样点索引，除以 `sorting.get_sampling_frequency()` 即得到秒数。`main_channel_id` 保留原始记录的通道 ID。

`output_folder=None` 将结果保留在内存。传入目录后会保存分选对象、各邻域数组和运行元数据。

## 3. 重新加载结果

```python
from spikeinterface.core import load

restored = load("output/api-recording/sorting")
restored.register_recording(recording)
```

## 4. 较大探针与多记录段

每组或每个 shank 划分为局部四通道邻域。`neighborhood_mode="dense"` 使用原始邻域集合，`"cover"` 选择确定性的覆盖子集，减少检测遍数。所选邻域覆盖全部触点，并遵循 group/shank 边界。邻域成员决定每次检测的空间上下文。

事件经过主通道归属筛选，重叠邻域之间在 12 个采样点范围内去重。各记录段使用独立单元 ID。设置 `target_units` 后，程序将局部簇合并为每段指定数量的非空单元。[参数配置](https://github.com/IgarashiAkatuki/VanillaSort/wiki/%E5%8F%82%E6%95%B0%E9%85%8D%E7%BD%AE)列出合并策略及 17 个共享参数。

## 5. 自定义门控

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

模型、设备、聚类及可序列化门控参数见[参数配置](https://github.com/IgarashiAkatuki/VanillaSort/wiki/%E5%8F%82%E6%95%B0%E9%85%8D%E7%BD%AE)。API 随机种子默认为 0，CLI 默认为 30。
