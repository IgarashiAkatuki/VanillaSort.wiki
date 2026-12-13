# Outputs and analysis

**English** | [简体中文](https://github.com/IgarashiAkatuki/VanillaSort/wiki/%E8%BE%93%E5%87%BA%E4%B8%8E%E7%BB%93%E6%9E%9C%E5%88%86%E6%9E%90) · [Wiki home](https://github.com/IgarashiAkatuki/VanillaSort/wiki/English-Wiki)

## Read the recording API output

`vanillasort.sort()` writes to a new or empty `output_folder`. [SpikeInterface](https://github.com/IgarashiAkatuki/VanillaSort/wiki/SpikeInterface) uses `folder/sorter_output/inference/`. The example reads the result from the [Python API](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Python-API) tutorial. Change `output` to the corresponding inference folder for a wrapper run.

```python
import json
from pathlib import Path
import numpy as np
from spikeinterface.core import load

output = Path("output/api-recording")
sorting = load(output / "sorting")
run = json.loads((output / "run.json").read_text(encoding="utf-8"))
print(run["version"], run.get("pipeline", "local"), run["elapsed_seconds"])
if run.get("pipeline") == "full":
    for audit in run["audits"]:
        print(audit.get("density_gate"))
        print(audit.get("motion"))
        print(audit.get("residual_discover"))
else:
    print(run["gating"])
    print([patch["timings_seconds"] for patch in run["runs"]])
if "main_channel_id" in sorting.get_property_keys():
    print(sorting.get_property("main_channel_id"))

with np.load(output / "events.npz", allow_pickle=False) as events:
    seconds = events["sample_index"] / run["sampling_frequency"]
    unit_ids = events["unit_id"]
    segments = events["segment_index"]
```

Both paths save `sorting/`, `events.npz` and `run.json`. Sample indices start at zero within each segment. Keep the segment index when comparing times or unit IDs. Use `sorting.register_recording(recording)` to reconnect a reloaded result to its traces.

## Identify the active pipeline

| File or field | Full engine | Local pipeline |
| --- | --- | --- |
| `run.json` | `pipeline="full"`, `audits` per segment | No `pipeline` field in 0.3.0. Look for `gating` and per-patch `runs`. |
| Sorting annotations | `pipeline` is `"full"`. Other keys depend on the result. | `detection_gate` and, when enabled, `fixed_k_postprocessing`. |
| `main_channel_id` | May be absent. Inspect `get_property_keys()`. | Original recording channel IDs. |
| `segmentN_patchM.npz` | Omitted | Intermediate arrays for segment N, patch M. |
| `postprocessing_segmentN.npz/json` | Omitted | Fixed-K arrays and diagnostics when `target_units` is enabled. |

For a full run, inspect these entries under `run["audits"][i]`. A stage may be skipped if no units remain or the input lacks sufficient support. Use `.get()` for optional fields.

| Audit field | What to look for |
| --- | --- |
| `density_gate` | Probe spacing, threshold preset and resolved gate. Check the actual `gate` after overrides. |
| `motion` | Per-group `active`, `nonrigid`, `times` and `motion_um`. Inspect `reason` when inactive. |
| `speed`, `pipeline_speed`, `stage_parallelism` | Detector batches, effective GMM schedule, requested and resolved attention, CPU workers. |
| `study_gmm` | Fit diagnostics, including local K and initialization seed where available. |
| `voltage_refinement` | Pass history and matching time. |
| `unified_topology`, `noise_unit_prune` | Split, join and pruning diagnostics. |
| `calibrated_post`, `residual_discover` | Scoring changes and units or spikes added by residual discovery. |
| `end_to_end_seconds` | Engine time for the segment. Use outer `elapsed_seconds` for the whole call. |

A local run stores `runs[].gating` counts before ownership checks, `runs[].timings_seconds` per neighborhood, and `postprocessing_runs` for fixed-K results. In the fixed-K NPZ, use `keep` to select emitted events from `samples` and `labels`. A strict shortfall saves a diagnostic JSON before raising. Keep your original options and any callback code alongside these outputs. See [Engine options](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Engine-options) for an example.

`vanillasort.sort_recording()` returns the audit directly. Its `work_folder` is scratch space. Use `sorting.save(folder=...)` to persist that result.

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

The CLI uses `fs_hz` for the sampling rate and `clustering` for clustering diagnostics. The recording API uses `sampling_frequency`. Keep the CLI and recording API array names separate.
