# SpikeInterface 调用教程

[English](https://github.com/IgarashiAkatuki/VanillaSort/wiki/SpikeInterface) | **简体中文** · [Wiki 首页](https://github.com/IgarashiAkatuki/VanillaSort/wiki/%E4%B8%AD%E6%96%87-Wiki)

## 1. 安装集成版本

VanillaSort 包装器已于 2026 年 10 月 20 日通过 [PR #4832](https://github.com/SpikeInterface/spikeinterface/pull/4832) 合并进 SpikeInterface。本教程固定安装该合并提交，获得包含 17 个参数的包装器。源码安装使用 Git：

```bash
python -m pip install --upgrade "vanillasort>=0.2.2"
python -m pip install --upgrade "spikeinterface @ git+https://github.com/SpikeInterface/spikeinterface.git@98aeee60ca089fc31454f45618df8afa990164aa"
```

已经安装包含 `VanillaSortSorter` 的 SpikeInterface 版本时，可以直接使用。包装器要求 VanillaSort ≥ 0.2.1；本教程使用 0.2.2+，保留输入记录的实际采样率。

检查分选器发现和已安装参数：

```python
import spikeinterface.sorters as ss

print("vanillasort" in ss.available_sorters())
defaults = ss.get_default_sorter_params("vanillasort")
descriptions = ss.get_sorter_params_description("vanillasort")
for name, default in defaults.items():
    print(name, default, descriptions[name])
```

## 2. 运行完整示例

```python
from spikeinterface.core import generate_ground_truth_recording
import spikeinterface.sorters as ss

recording, reference_sorting = generate_ground_truth_recording(
    num_channels=4,
    num_units=4,
    durations=[2.0],
    sampling_frequency=30000.0,
    seed=0,
)

sorting = ss.run_sorter(
    "vanillasort",
    recording,
    folder="output/si-example",
    components=4,
    device="auto",
    seed=0,
    verbose=True,
)
print(sorting.get_num_units())
for unit_id in sorting.unit_ids:
    print(unit_id, sorting.get_unit_spike_train(unit_id, segment_index=0))
```

处理自己的数据时，将合成记录替换为 SpikeInterface 读取器或 [Python API 教程](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Python-API-%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B)中的 NumPy 记录。输入使用原始电压、微米二维坐标，每组或每个 shank 至少四个触点。按局部 GMM 设置 `components`。返回的分选对象可接入 SpikeInterface 分析和导出工具。

## 3. 配置运行器与分选器

| 运行器参数 | 用途 |
| --- | --- |
| `folder` | 本次 SpikeInterface 运行的根目录。 |
| `verbose` | 在终端显示 VanillaSort 进度。 |
| `raise_error` | 默认为 `True`；分选出错时抛出 `SpikeSortingError`。 |

包装器将[参数配置](https://github.com/IgarashiAkatuki/VanillaSort/wiki/%E5%8F%82%E6%95%B0%E9%85%8D%E7%BD%AE)中的 17 个参数传给 `vanillasort.sort()`，并将直接 API 的 `output_folder` 设置为 `folder/sorter_output/inference/`。可调用的 `gate_fn` 回调通过直接 [Python API](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Python-API-%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B)使用。

同时设置得分/SNR 门控与固定 K 合并：

```python
sorting = ss.run_sorter(
    "vanillasort", recording,
    folder="output/si-fixed-k",
    components=4,
    target_units=4,
    neighborhood_mode="cover",
    postprocessing={"on_shortfall": "return_available"},
    threshold=0.139,
    direct_keep=0.2,
    enable_gate=True,
    device="auto",
    verbose=True,
)
```

固定 K 目标作用于每个记录段。目标超过锚点数量时，`return_available` 返回现有非空单元；通过 `sorting.get_annotation("fixed_k_postprocessing")` 查看处理结果。

## 4. 查看文件与重新加载

```text
output/si-example/
├── spikeinterface_params.json
├── spikeinterface_recording.json
├── spikeinterface_log.json
└── sorter_output/
    ├── vanillasort.log
    └── inference/
        ├── sorting/
        ├── events.npz
        ├── segment0_patch0.npz
        └── run.json
```

`vanillasort.log` 保存程序进度，`spikeinterface_log.json` 保存运行结束状态或异常。固定 K 任务在 `inference/` 中增加 `postprocessing_segment*.npz/json`。使用 `on_shortfall="raise"` 时，锚点不足的诊断 JSON 会在抛出异常之前写入。

```python
from spikeinterface.core import load

sorting = load("output/si-example/sorter_output/inference/sorting")
sorting.register_recording(recording)
```

事件数组与注解见[输出与结果分析](https://github.com/IgarashiAkatuki/VanillaSort/wiki/%E8%BE%93%E5%87%BA%E4%B8%8E%E7%BB%93%E6%9E%9C%E5%88%86%E6%9E%90)，集成测试见[开发与发布](https://github.com/IgarashiAkatuki/VanillaSort/wiki/%E5%BC%80%E5%8F%91%E4%B8%8E%E5%8F%91%E5%B8%83)。
