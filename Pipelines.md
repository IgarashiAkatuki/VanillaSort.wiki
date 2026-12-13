# Choosing a pipeline in VanillaSort 0.3.0

**English** | [简体中文](https://github.com/IgarashiAkatuki/VanillaSort/wiki/%E5%88%86%E9%80%89%E6%B5%81%E7%A8%8B) · [Wiki home](https://github.com/IgarashiAkatuki/VanillaSort/wiki/English-Wiki)

**For a first run, leave the detector threshold and engine settings at their defaults.** Choose a representative recording with the original sampling rate and probe coordinates. The example uses a SpikeInterface `BaseRecording` named `recording` and a new output directory. See [Installation](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Installation) and [Python API](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Python-API) for setup.

```python
import json
from pathlib import Path
import vanillasort

out = Path("output/v030-auto")
sorting = vanillasort.sort(
    recording, output_folder=out, pipeline="auto",
    device="auto", seed=0, verbose=True,
)
run = json.loads((out / "run.json").read_text(encoding="utf-8"))
print(run.get("pipeline", "local"), sorting.get_num_units(), run["elapsed_seconds"])
if run.get("pipeline") == "full":
    for audit in run["audits"]:
        print(audit.get("density_gate"), audit.get("end_to_end_seconds"))
```

The full engine writes `"pipeline": "full"` and one entry per segment in `audits`. In 0.3.0 a local run has `runs` and `gating` and omits the `pipeline` key. The fallback in the example applies to a 0.3.0 recording API run. Without a folder, check `"pipeline" in sorting.get_annotation_keys()` before reading the annotation.

## Which pipeline runs?

| `pipeline` | When to use it | Behavior in 0.3.0 |
| --- | --- | --- |
| `"auto"` | Start here when upgrading or processing a new recording. | Selects one pipeline for the entire call using the rules below. |
| `"full"` | Use the drift-aware engine explicitly for eligible 30 kHz data, especially when testing `engine_kwargs`. | Forces the full engine. Other rates raise an error. Local-only arguments can be validated and then left unused. |
| `"local"` | Use the 0.2.x local workflow, tune local GMM size, use a custom gate, or request fixed-K merging. | Processes nearest-four patches independently, deduplicates overlaps and optionally merges units. Ignores `engine_kwargs`. |

### How auto selects the full engine

All three conditions must hold.

1. The input is sampled at **30,000 Hz** and **every segment has at least 30,000 samples**. A short segment selects local for the entire call. Neither path resamples the data.
2. The loaded configuration matches the standard architecture checks (`chunk_len=2500`, detector `d_model=256`, HuiduRep `embedding_dim=64`). A local copy of the published weights qualifies. A tiny test model normally takes the local path.
3. No local-only options are active. Keep `profile="d1"`, `enable_gate=True`, `neighborhood_mode="dense"`. Leave `gate_fn`, `direct_keep`, `primary_snr`, `secondary_snr`, `min_secondary_channels`, `target_units` and `postprocessing` at `None`. Even an explicit `primary_snr=3` selects local. `postprocessing` also requires `target_units`.

Both paths require at least four real contacts per group/shank, with finite 2D coordinates in µm that are unique within each group. A smaller group raises an error. The local minimum is 100 samples per segment and the standard filters require a sampling rate above 12 kHz.

**Three settings that often surprise upgraders**

- `threshold` alone keeps `auto` eligible for full and overrides the base threshold chosen from probe geometry. Adding `direct_keep` selects local. To adjust both scores on full, use `detector_base` and `detector_direct` in [Engine options](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Engine-options).
- `components` and `embedding_batch` are validated but only affect local processing. They do not select local. The full engine uses its own clustering and embedding settings. Its current local GMM preset uses 10 components before tracking and cleanup. This is independent of the final unit count.
- `engine_kwargs` is only read on the full path. A dictionary cannot force `auto` to select full. Passing `neighborhood_mode="cover"` selects the local implementation even though the full engine also uses a covering layout internally.

## Moving a 0.2.2 configuration to 0.3.0

Keep the same recording, model and seed. First run the defaults above, then compare with the local path in a different folder. Set `components` to the value from your old run if it differs.

```python
local = vanillasort.sort(
    recording, pipeline="local", output_folder="output/v030-local",
    components=22, profile="d1", seed=0, device="auto",
)
```

Compare elapsed time, events per second, unit counts, refractory violations, waveform consistency and stability across time. With ground truth, compare precision, recall and F1 using the same matching rule. Unit IDs can change between runs. Match units by evidence before comparing spike trains. A two-second test checks installation, while longer, representative segments are needed to judge drift and weak-unit recovery.

## Multiple segments

`auto` checks the shortest segment before choosing a path. With VanillaSort 0.3.0 and SpikeInterface 0.106.0, combining full results from nonempty segments can raise `Sortings don't have the same unit_ids`. The engine assigns distinct unit IDs to each segment, while the SpikeInterface append step expects identical IDs. For 30 kHz input, run each eligible segment separately and keep the segment index with the unit ID.

```python
import vanillasort

results = []
for i in range(recording.get_num_segments()):
    segment = recording.select_segments([i])
    result = vanillasort.sort(
        segment, pipeline="full", device="auto",
        output_folder=f"output/full-segment-{i}",
    )
    results.append(result)
```

If you need a single multisegment `BaseSorting` from this release, use `pipeline="local"`. Identities are independent across segments. For mixed segment lengths, use `pipeline="auto"` in the loop to let each segment choose its own path.

## Interfaces

`vanillasort.sort()` returns a `BaseSorting` and manages output files. `vanillasort.sort_recording()` calls the full engine directly for a single segment and returns five values. The four-channel CLI follows the local workflow. The [SpikeInterface](https://github.com/IgarashiAkatuki/VanillaSort/wiki/SpikeInterface) wrapper calls `sort()` with automatic selection.

[Engine options](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Engine-options) · [Configuration](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Configuration) · [Outputs](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Outputs) · [0.3.0 routing source](https://github.com/IgarashiAkatuki/VanillaSort/blob/v0.3.0/src/vanillasort/api.py#L333-L378)
