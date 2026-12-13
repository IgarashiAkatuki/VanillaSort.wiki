# Command-line tutorial

**English** | [简体中文](https://github.com/IgarashiAkatuki/VanillaSort/wiki/%E5%91%BD%E4%BB%A4%E8%A1%8C%E6%95%99%E7%A8%8B) · [Wiki home](https://github.com/IgarashiAkatuki/VanillaSort/wiki/English-Wiki)

The `vanillasort` command in 0.3.0 keeps the four-channel local workflow. Its `--self-test` exercises this workflow. For the drift-aware engine, explicit `pipeline` selection or `engine_kwargs`, use the [Python API](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Python-API) and [Engine options](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Engine-options) guides.

## 1. Prepare a four-channel input

| NPZ key | Shape | Content |
| --- | --- | --- |
| `traces` | `(T, 4)` | Raw voltage, time first; finite `float32` values. |
| `coords` | `(4, 2)` | Channel coordinates in micrometres, ordered like the trace columns. |
| `fs_hz` | Scalar | Actual sampling frequency in Hz; default 30,000 when omitted. |

Supply at least 100 samples and a common voltage scale across channels. VanillaSort performs filtering and normalization internally. Set the actual sampling rate when packaging existing arrays:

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

## 2. Run sorting

```bash
vanillasort --input recording.npz --components 22 --device auto --output output/recording-k22
```

`components` is the number of Gaussian mixture components. A nonempty input needs at least K sortable events. The bundled Hybrid Janelia presets use K=22 for recordings 11/12 and K=24 for 21/22/31/32. Select K for your own recording.

For separate NPY arrays:

```bash
vanillasort --input traces.npy --coords coords.npy --fs 30000 --components 22 --output output/recording-npy
```

NPZ `fs_hz` overrides `--fs`; `--coords` overrides NPZ coordinates. `python -m vanillasort` provides the same command interface.

## 3. Detection and parameter examples

Save detections:

```bash
vanillasort --input recording.npz --detect-only --output output/detections
```

Apply SNR selection to scores between 0.139 and 0.2:

```bash
vanillasort --input recording.npz --components 10 --threshold 0.139 --direct-keep 0.2 --output output/custom-gate
```

`--no-gate` disables SNR gating while retaining score thresholding, peak selection, and refractory suppression. [Configuration](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Configuration) explains the selection order.

Process a ten-second prefix:

```bash
vanillasort --input recording.npz --seconds 10 --components 10 --output output/first-10s
```

Normalization and clustering use the selected prefix. Choose a duration within the recording length and a fresh output folder.

## 4. Read the result

The result directory contains `events.npz` and `run.json`. Sorted spike times use `samples`, and unit assignments use `labels`; detection-only output uses `detection_samples`, `detection_scores`, and `detection_snrs`. See [Outputs](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Outputs) for every array and a loading example.

## Option reference

| Option | Default | Meaning |
| --- | --- | --- |
| `--input PATH` | — | NPZ archive or trace NPY file. |
| `--coords PATH` | NPZ `coords` | Coordinate NPY file; overrides NPZ coordinates. |
| `--fs HZ` | `30000.0` | Sampling rate; NPZ `fs_hz` takes precedence. |
| `--components K` | — | Required for input sorting; integer K ≥ 2. |
| `--profile` | `d1` | `d1` or `canonical` preprocessing. |
| `--gate / --no-gate` | `--gate` | Enable or disable the built-in SNR gate. |
| `--threshold` | model / 模型 | Minimum sigmoid score in [0, 1]. |
| `--direct-keep` | model / 模型 | Score for direct acceptance in [0, 1]. |
| `--primary-snr` | model / 模型 (`3`) | Strongest-channel event SNR minimum. |
| `--secondary-snr` | model / 模型 (`2`) | Additional-channel event SNR minimum. |
| `--min-secondary-channels` | model / 模型 (`1`) | Required additional channels, 1–3. |
| `--seed` | `30` | Random seed for PyTorch and GMM initialization. |
| `--device` | `auto` | `auto`, `cpu`, `cuda`, or `cuda:N`. |
| `--detector-batch` | `8` | Detector chunks per batch; each has 2,500 samples. |
| `--embedding-batch` | `128` | Waveforms per embedding batch. |
| `--gpu-fraction` | `0.4` | CUDA allocator memory fraction in (0, 1]. |
| `--seconds` | full / 全长 | Positive prefix duration within the input length. |
| `--model-path PATH` | default / 默认 | Local model bundle or model directory. |
| `--output PATH` | `output` | New or empty result directory. |
| `--detect-only` | off / 关闭 | Save accepted detections. |
| `--self-test` | off / 关闭 | Two-second synthetic input with K=4. |
| `--verify-only` | off / 关闭 | Cache and verify the default checkpoints. |
| `--help` | — | Print command usage. |

Use the [Python API](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Python-API) for larger probes, multiple segments, fixed-K merging, and custom gate callbacks.
