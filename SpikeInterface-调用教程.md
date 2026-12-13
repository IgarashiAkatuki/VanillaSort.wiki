# SpikeInterface 调用教程

[English](https://github.com/IgarashiAkatuki/VanillaSort/wiki/SpikeInterface) | **简体中文** · [Wiki 首页](https://github.com/IgarashiAkatuki/VanillaSort/wiki/%E4%B8%AD%E6%96%87-Wiki)

## 1. 检查已安装的包装器

下列 PyPI 正式版组合已在 Python 3.12 下验证。SpikeInterface 0.106.0 需要 Python 3.11 或更高版本。先按[安装与部署](https://github.com/IgarashiAkatuki/VanillaSort/wiki/%E5%AE%89%E8%A3%85%E4%B8%8E%E9%83%A8%E7%BD%B2)选择与设备匹配的 PyTorch。完整引擎比对多个单元时会用到 `pandas`，请一并安装。

```bash
python -m pip install --upgrade "vanillasort==0.3.0" "spikeinterface==0.106.0" pandas
```

```python
import spikeinterface as si
import spikeinterface.sorters as ss
import vanillasort

print(si.__version__, vanillasort.__version__)
defaults = ss.get_default_sorter_params("vanillasort")
print(len(defaults), sorted(defaults))
print({k: k in defaults for k in ("pipeline", "engine_kwargs", "gate_fn")})
```

SpikeInterface 0.106.0 提供 [PR #4832](https://github.com/SpikeInterface/spikeinterface/pull/4832) 引入的 17 个分选参数，详见[参数配置](https://github.com/IgarashiAkatuki/VanillaSort/wiki/%E5%8F%82%E6%95%B0%E9%85%8D%E7%BD%AE)。包装器调用 `vanillasort.sort()`，由 VanillaSort 自动选择流程。**显式指定 `pipeline`、传入 `engine_kwargs` 或设置可调用的 `gate_fn` 时，请使用[Python API 使用教程](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Python-API-%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B)。** 向该版包装器传入这三个名字中的任何一个都会报参数无效。若安装了其他版本，请先检查 `defaults`。

## 2. 运行完整示例

运行器需要重新加载输入，因此先把合成记录保存为二进制文件。输入和输出都使用新目录。真实记录若已能序列化，且包含正确的探针信息，可以直接传入读取器。

```python
import json
from pathlib import Path
from spikeinterface.core import generate_ground_truth_recording
import spikeinterface.sorters as ss

recording, _ = generate_ground_truth_recording(
    num_channels=4, num_units=8, durations=[10.0],
    sampling_frequency=30_000.0, seed=0,
)
recording = recording.save(folder="output/si-input", format="binary", verbose=False)
sorting = ss.run_sorter(
    "vanillasort", recording, folder="output/si-example",
    device="auto", detector_batch=4, seed=0, verbose=True,
)
inference = Path("output/si-example/sorter_output/inference")
run = json.loads((inference / "run.json").read_text(encoding="utf-8"))
print(run.get("pipeline", "local"), sorting.get_num_units())
if run.get("pipeline") == "full":
    print(run["audits"][0].get("density_gate"))
```

此示例用于检查完整流程和结果重载。合成记录可能被标记为已滤波。处理自己的数据时，建议使用原始电压、单位为微米的有限二维坐标，以及每组或每个 shank 至少四个真实触点。短示例无法评估漂移校正质量。

## 3. 区分运行器设置与分选参数

| 设置 | 作用 |
| --- | --- |
| `folder` | 本次 SpikeInterface 运行的根目录。包装器负责传入软件包的 `output_folder`。 |
| `verbose=True` | 显示程序进度，并保留运行日志。 |
| `raise_error=True` | 默认开启。分选失败时抛出 `SpikeSortingError`。原始错误可在 `spikeinterface_log.json` 中查看。 |
| `detector_batch` | 该包装器默认传入 8。示例设为 4，与直接调用完整引擎的请求值一致。实际批量可能不同。 |
| `threshold` | 单独调整得分阈值仍可使用完整流程。保留 `None` 时按探针几何选择预设。 |
| `components`、`embedding_batch` | 只影响局部流程。单独修改不会强制切换流程。 |

标准 30 kHz 记录建议从上面的配置开始。显式指定 SNR 参数、`direct_keep`、固定 K 目标或 `neighborhood_mode="cover"` 会改变自动选择结果。全部条件及多段记录的处理方法见[选择分选流程](https://github.com/IgarashiAkatuki/VanillaSort/wiki/%E5%88%86%E9%80%89%E6%B5%81%E7%A8%8B)。若需要限制 CPU 并行度，请直接调用 Python API，参阅[引擎参数](https://github.com/IgarashiAkatuki/VanillaSort/wiki/%E5%BC%95%E6%93%8E%E5%8F%82%E6%95%B0)。

## 4. 局部流程的固定 K 合并示例

下例会选择局部流程，使用上面已保存的二进制记录。请按实际记录调整目标单元数。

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

## 5. 查看文件与重新加载

第一个示例的主要输出如下。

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
        └── run.json
```

局部流程另存 `segmentN_patchM.npz`。固定 K 任务还会在 `inference/` 中生成 `postprocessing_segment*.npz/json`。严格模式下若锚点不足，程序会先保存诊断 JSON 再报错。

```python
from spikeinterface.core import load

restored = load(inference / "sorting")
restored.register_recording(recording)
```

两种流程的输出格式见[输出与结果分析](https://github.com/IgarashiAkatuki/VanillaSort/wiki/%E8%BE%93%E5%87%BA%E4%B8%8E%E7%BB%93%E6%9E%9C%E5%88%86%E6%9E%90)。
