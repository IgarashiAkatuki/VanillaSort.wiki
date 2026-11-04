# Outputs and analysis

**English** | [简体中文](https://github.com/IgarashiAkatuki/VanillaSort/wiki/%E8%BE%93%E5%87%BA%E4%B8%8E%E7%BB%93%E6%9E%9C%E5%88%86%E6%9E%90) · [Wiki home](https://github.com/IgarashiAkatuki/VanillaSort/wiki/English-Wiki)

## Recording API and SpikeInterface

The direct API writes to `output_folder`; SpikeInterface writes the same package files under `folder/sorter_output/inference/`.

| Path | Content |
| --- | --- |
| `sorting/` | Reloadable SpikeInterface sorting. |
| `events.npz` | Aligned `sample_index`, `unit_id`, `segment_index` arrays. |
| `segmentN_patchM.npz` | Detailed pipeline arrays for segment N, neighborhood M. |
| `run.json` | Parameters, geometry, model hashes, versions, timings, diagnostics. |
| `postprocessing_segmentN.npz` | Fixed-K arrays including `samples`, `labels`, `keep`; emitted events have `keep=True`. |
| `postprocessing_segmentN.json` | Fixed-K target, anchors, merges, counts, and status. |

Fixed-K files are created when `target_units` is enabled. A strict shortfall writes the diagnostic JSON before raising.

```python
import json
from pathlib import Path
import numpy as np
from spikeinterface.core import load

output = Path("output/api-recording")
sorting = load(output / "sorting")
metadata = json.loads((output / "run.json").read_text(encoding="utf-8"))
with np.load(output / "events.npz", allow_pickle=False) as events:
    seconds = events["sample_index"] / metadata["sampling_frequency"]
    unit_ids = events["unit_id"]
    segments = events["segment_index"]
print(sorting.get_annotation("detection_gate"))
```

Times are relative to each segment's start. Unit IDs are independent across segments. `main_channel_id` stores original recording channel IDs. Use `sorting.register_recording(recording)` to associate the restored sorting with traces. `detection_gate` and `fixed_k_postprocessing` annotations expose resolved selection and merge settings.

## CLI

The CLI saves `events.npz` and `run.json`. D is the accepted detection count, N the sortable event count, and K the GMM component count.

| Array | Shape | Meaning |
| --- | --- | --- |
| `detection_samples` | `(D,)` | Accepted detection sample indices. |
| `detection_scores` | `(D,)` | Detector scores. |
| `detection_snrs` | `(D, 4)` | Event/channel SNR estimates. |
| `samples` | `(N,)` | Sortable event sample indices. |
| `scores` | `(N,)` | Scores aligned with sortable events. |
| `labels, initial_labels` | `(N,)` | Final and initial GMM assignments, 0 through K−1. |
| `features` | `(N, 32)` | Standardized HuiduRep embeddings. |
| `auxiliary` | `(N, 3)` | Standardized relative-amplitude contrasts. |
| `templates` | `(2, K, 60, 4)` | Templates by target fold, component, time, channel. |
| `core_counts` | `(2, K)` | Core-event counts for template construction. |
| `means` | `(K, 35)` | GMM component means. |
| `covariances` | `(K, 35, 35)` | GMM covariance matrices. |
| `weights` | `(K,)` | GMM mixture weights. |

Sorting extracts offsets −30 through +29 and retains events with `30 <= sample < T - 30`. Detection-only runs save the three `detection_*` arrays. Empty-event runs contain empty core event arrays; feature/template arrays are produced when clustering runs.

```python
import json
from pathlib import Path
import numpy as np

output = Path("output/recording-k22")
metadata = json.loads((output / "run.json").read_text(encoding="utf-8"))
with np.load(output / "events.npz", allow_pickle=False) as events:
    spike_times_s = events["samples"] / metadata["fs_hz"]
    unit_ids = events["labels"]

unit_0_times_s = spike_times_s[unit_ids == 0]
units, counts = np.unique(unit_ids, return_counts=True)
print(dict(zip(units.tolist(), counts.tolist())))
```

## Runtime metadata

| Field | Purpose |
| --- | --- |
| CLI `fs_hz`; API `sampling_frequency` | Sampling rate used for sample-to-time conversion. |
| `config`, `model`, `versions` | Model settings, checkpoint identity/hashes, dependency versions. |
| `gating` | Resolved thresholds, SNR policy, callback name. |
| API `runs[].gating` | Per-neighborhood gate counts before ownership filtering. |
| API `runs[].timings_seconds` | Preprocessing, detection, embedding, clustering, and total timings. |
| `elapsed_seconds` | Total runtime. |
| API `postprocessing_runs` | Per-segment fixed-K diagnostics. |

The loaded model settings remain in `config`; resolved gate overrides appear in `gating`. CLI clustering diagnostics are in `clustering`; API diagnostics are in each `runs[]` entry. Keep `run.json` and custom callback code with the event arrays. Review units through waveforms, firing rates, and inter-spike intervals in SpikeInterface.
