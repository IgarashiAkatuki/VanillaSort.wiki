# Python API tutorial

**English** | [简体中文](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Python-API-%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B) · [Wiki home](https://github.com/IgarashiAkatuki/VanillaSort/wiki/English-Wiki)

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
recording.set_channel_locations(coords)
```

Use raw traces, finite 2D channel locations in micrometres, at least four contacts per group/shank, and at least 100 samples per segment. Coordinates follow channel order. Channel gains and offsets are applied when present; otherwise supply traces on a common voltage scale. Filtering and normalization are internal.

VanillaSort preserves the input sampling frequency and segment sample clock. The default profiles use filtering up to 6 kHz in the processing path, so use a sampling frequency above 12 kHz. The model's waveform lengths and timing radii are expressed in samples.

## 2. Sort and inspect units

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

The returned `BaseSorting` works with SpikeInterface analysis tools. Spike trains contain zero-based sample indices within each segment. Divide by `sorting.get_sampling_frequency()` for seconds. `main_channel_id` retains the original recording channel IDs.

`output_folder=None` keeps the result in memory. A supplied folder stores the sorting, per-neighborhood arrays, and runtime metadata.

## 3. Reload a saved sorting

```python
from spikeinterface.core import load

restored = load("output/api-recording/sorting")
restored.register_recording(recording)
```

## 4. Larger probes and multiple segments

Each group/shank is divided into local four-channel neighborhoods. `neighborhood_mode="dense"` uses the original neighborhood set; `"cover"` chooses a deterministic covering subset and reduces detector passes. Selected patches cover every contact and respect group/shank boundaries. Patch membership determines each detector's spatial context.

Events are assigned using main-channel ownership and deduplicated across overlapping neighborhoods within 12 samples. Each segment receives independent unit IDs. Set `target_units` to merge local clusters into a requested number of nonempty units per segment. [Configuration](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Configuration) describes the merge policies and all 17 shared parameters.

## 5. Supply a custom gate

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

Model, device, clustering, and serializable gate options are listed in [Configuration](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Configuration). The API seed defaults to 0; the CLI seed defaults to 30.
