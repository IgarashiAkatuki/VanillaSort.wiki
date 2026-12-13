# Python API tutorial

**English** | [简体中文](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Python-API-%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B) · [Wiki home](https://github.com/IgarashiAkatuki/VanillaSort/wiki/English-Wiki)

**VanillaSort 0.3.0** adds a drift-aware engine. Start with `vanillasort.sort(recording)`. For the full workflow install `pandas` alongside VanillaSort as described in [Installation](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Installation). [Choosing a pipeline](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Pipelines) explains when your existing arguments activate the local path.

## 1. Create or load a recording

`vanillasort.sort()` accepts a SpikeInterface `BaseRecording`. Read an acquisition format through its SpikeInterface extractor, or wrap NumPy arrays:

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

Use raw traces, finite 2D channel locations in micrometres, at least four contacts per group/shank, and at least 100 samples per segment. Coordinates follow channel order. Channel gains and offsets are applied when present; otherwise supply traces on a common voltage scale. Filtering and normalization are internal.

VanillaSort preserves the input sampling frequency and segment sample clock. The default profiles use filtering up to 6 kHz in the processing path, so use a sampling frequency above 12 kHz. The model's waveform lengths and timing radii are expressed in samples.

For an existing recording with a real probe, keep its original probe, shank and group metadata. The dummy probe in the array example represents a single group.

## 2. Sort and inspect units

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

The returned `BaseSorting` stores zero-based sample indices within each segment. Divide by `sorting.get_sampling_frequency()` for seconds. A full run can omit `main_channel_id`. Check property names before reading it.

`output_folder=None` returns the result in memory. A new or empty folder saves `sorting/`, `events.npz` and `run.json`. Only local runs also produce per-patch files. See [Outputs](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Outputs) for the two schemas.

## 3. Reload a saved sorting

```python
from spikeinterface.core import load

restored = load("output/api-recording/sorting")
restored.register_recording(recording)
```

## 4. Tune the full engine

This example limits parallelism on a shared workstation. Use one eligible 30 kHz segment. The default `pipeline="auto"` is a better first run when the input rate or model varies.

```python
import vanillasort

sorting = vanillasort.sort(
    recording, pipeline="full", device="auto", verbose=True,
    engine_kwargs={"cpu_threads": 4, "gmm_workers": 2, "post_workers": 4},
    output_folder="output/api-full",
)
```

To inspect the individual stages, call `vanillasort.sort_recording(recording, work_folder="scratch", cpu_threads=4)`. It accepts engine keywords directly and returns `(sorting, audit, decisions, ledger, additions)`. [Engine options](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Engine-options) explains the difference between scratch space and saved outputs, parameter precedence and recommended tuning steps.

For multisegment input, see the [per-segment example](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Pipelines). With 0.3.0, full results can fail during concatenation. Use separate runs or choose `pipeline="local"` for a single multisegment result.

## 5. Supply a custom gate on the local path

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

The callback receives `vanillasort.gating.GateContext` for each nonempty set of threshold-passing candidates. It supplies a boolean keep mask of shape `(N,)` and runs before ownership checks and cross-neighborhood deduplication. A custom gate requires `enable_gate=True` and replaces the built-in SNR rule, including direct acceptance.

| Field | Shape / type | Meaning |
| --- | --- | --- |
| `samples` | `(N,)` | Segment-relative sample indices. |
| `scores` | `(N,)` | Detector sigmoid scores. |
| `snrs` | `(N, 4)` | Per-event SNR in the supplied channel order. |
| `channel_ids` | `(4,)` | Original channel IDs. |
| `channel_locations` | `(4, 2)` | Coordinates in micrometres. |
| `fs_hz` | Float | Recording sampling rate. |
| `segment_index`, `neighborhood_index` | Integer | Current segment and patch. |
| `profile` | String | Active preprocessing profile. |
| `event_snr_radius` | Integer | SNR measurement radius in samples. |

Arrays are read-only CPU copies. Return a boolean array or list; shape/type errors and callback exceptions stop the run. Save the callback code and captured parameters with the experiment. The callback name and resolved settings are stored in `run.json` and `sorting.get_annotation("detection_gate")`.

## Parameters specific to this interface

| Parameter | Default | Purpose |
| --- | --- | --- |
| `recording` | Required | Input `BaseRecording`. |
| `output_folder` | `None` | New or empty result folder. |
| `verbose` | `True` | Terminal progress. |
| `gate_fn` | `None` | Python callback for event selection. |
| `pipeline` | `"auto"` | Select `"auto"`, `"full"` or `"local"`. |
| `engine_kwargs` | `None` | Full engine options dictionary. |

Model, device, clustering, and serializable gate options are listed in [Configuration](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Configuration). The API seed defaults to 0; the CLI seed defaults to 30.
