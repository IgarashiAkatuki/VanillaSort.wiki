# CLI 使用教程

[English](https://github.com/IgarashiAkatuki/VanillaSort/wiki/CLI) | **简体中文** · [Wiki 首页](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Home-zh-CN)

## 1. 准备四通道输入

| NPZ 键 | 形状 | 内容 |
| --- | --- | --- |
| `traces` | `(T, 4)` | 原始电压，时间位于第一维；使用有限 `float32` 值。 |
| `coords` | `(4, 2)` | 单位为微米的通道坐标，顺序与 traces 列一致。 |
| `fs_hz` | 标量 | 实际采样率，单位 Hz；省略时为 30,000。 |

每段至少包含 100 个采样点，各通道采用统一电压尺度。VanillaSort 在内部完成滤波和归一化。打包已有数组时填写实际采样率：

```python
import numpy as np

traces = np.load("traces.npy", allow_pickle=False)
coords = np.load("coords.npy", allow_pickle=False)
np.savez(
    "recording.npz",
    traces=traces.astype(np.float32),
    coords=coords.astype(np.float32),
    fs_hz=30000.0,
)
```

## 2. 运行分选

```bash
vanillasort --input recording.npz --components 22 --device auto --output output/recording-k22
```

`components` 是高斯混合模型的分量数。非空输入至少需要 K 个可分选事件。随包提供的 Hybrid Janelia 预设中，记录 11/12 使用 K=22，21/22/31/32 使用 K=24。处理自己的记录时按数据设置 K。

分别读取两个 NPY 文件：

```bash
vanillasort --input traces.npy --coords coords.npy --fs 30000 --components 22 --output output/recording-npy
```

NPZ 中的 `fs_hz` 优先于 `--fs`，`--coords` 优先于 NPZ 内坐标。`python -m vanillasort` 提供相同的命令接口。

## 3. 检测与参数示例

保存检测事件：

```bash
vanillasort --input recording.npz --detect-only --output output/detections
```

对 0.139 至 0.2 之间的得分应用 SNR 筛选：

```bash
vanillasort --input recording.npz --components 10 --threshold 0.139 --direct-keep 0.2 --output output/custom-gate
```

`--no-gate` 关闭 SNR 门控，并保留得分阈值、峰值选择和不应期抑制。[参数配置](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Configuration-zh-CN)介绍完整筛选顺序。

处理前十秒：

```bash
vanillasort --input recording.npz --seconds 10 --components 10 --output output/first-10s
```

归一化和聚类使用所选片段。截取时长须位于记录范围内，每次运行选择新的输出目录。

## 4. 读取结果

输出目录包含 `events.npz` 与 `run.json`。分选尖峰时间位于 `samples`，单元分配位于 `labels`；检测模式输出 `detection_samples`、`detection_scores` 和 `detection_snrs`。完整数组说明与加载示例见[输出与结果分析](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Outputs-zh-CN)。

## 选项参考

| 选项 | 默认值 | 含义 |
| --- | --- | --- |
| `--input PATH` | — | NPZ 文件或 traces NPY 文件。 |
| `--coords PATH` | NPZ `coords` | 坐标 NPY 文件；优先于 NPZ 内的坐标。 |
| `--fs HZ` | `30000.0` | 采样率；NPZ 内的 `fs_hz` 优先。 |
| `--components K` | — | 输入数据分选时指定；整数 K ≥ 2。 |
| `--profile` | `d1` | `d1` 或 `canonical` 预处理。 |
| `--gate / --no-gate` | `--gate` | 启用或关闭内置 SNR 门控。 |
| `--threshold` | model / 模型 | Sigmoid 得分下限，范围 [0, 1]。 |
| `--direct-keep` | model / 模型 | 直接保留得分，范围 [0, 1]。 |
| `--primary-snr` | model / 模型 (`3`) | 最强通道事件 SNR 下限。 |
| `--secondary-snr` | model / 模型 (`2`) | 其他通道事件 SNR 下限。 |
| `--min-secondary-channels` | model / 模型 (`1`) | 满足次级 SNR 的其他通道数，1–3。 |
| `--seed` | `30` | PyTorch 与 GMM 初始化随机种子。 |
| `--device` | `auto` | `auto`、`cpu`、`cuda` 或 `cuda:N`。 |
| `--detector-batch` | `8` | 每批检测块数；每块 2,500 个采样点。 |
| `--embedding-batch` | `128` | 每批编码波形数。 |
| `--gpu-fraction` | `0.4` | CUDA 分配器显存占比，范围 (0, 1]。 |
| `--seconds` | full / 全长 | 输入长度以内的正数截取时长。 |
| `--model-path PATH` | default / 默认 | 本地模型包或模型目录。 |
| `--output PATH` | `output` | 新建或空结果目录。 |
| `--detect-only` | off / 关闭 | 保存检测事件。 |
| `--self-test` | off / 关闭 | 两秒合成输入，K=4。 |
| `--verify-only` | off / 关闭 | 缓存并校验默认权重。 |
| `--help` | — | 显示命令帮助。 |

较大探针、多记录段、固定 K 合并以及自定义门控回调使用 [Python API](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Python-API-zh-CN)。
