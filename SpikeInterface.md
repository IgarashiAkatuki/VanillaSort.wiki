# SpikeInterface tutorial

**English** | [简体中文](https://github.com/IgarashiAkatuki/VanillaSort/wiki/SpikeInterface-%E8%B0%83%E7%94%A8%E6%95%99%E7%A8%8B) · [Wiki home](https://github.com/IgarashiAkatuki/VanillaSort/wiki/English-Wiki)

## 1. Check your wrapper

The following versions were tested on Python 3.12. SpikeInterface 0.106.0 requires Python 3.11 or later. Install a PyTorch build suitable for your device first using [Installation](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Installation). Include `pandas` for the full engine's multi-unit comparison step.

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

SpikeInterface 0.106.0 exposes the [17 sorter options](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Configuration) introduced in [PR #4832](https://github.com/SpikeInterface/spikeinterface/pull/4832). It calls `vanillasort.sort()` with automatic selection. **Use the [Python API](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Python-API) for explicit `pipeline`, `engine_kwargs` or callable `gate_fn`.** Passing any of those three names to this wrapper raises an invalid-parameter error. Check `defaults` before relying on newer wrapper features.

## 2. Run a complete example

The generated recording is saved as binary first because the runner reloads its input. Use fresh folders for input and output. For your own data, an already serializable extractor with the correct probe metadata can be used directly.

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

This synthetic example exercises the full path and reloadable results. A generated recording may be flagged as already filtered. Use raw traces for your own recordings, finite 2D coordinates in µm and at least four real contacts per group/shank. A short example cannot measure the quality of drift correction.

## 3. Map runner and sorter settings

| Setting | Effect |
| --- | --- |
| `folder` | Root of the SpikeInterface run. The wrapper supplies `output_folder` for the package. |
| `verbose=True` | Echo package progress and keep the runtime log. |
| `raise_error=True` | Default. Sorting errors raise `SpikeSortingError`. Inspect `spikeinterface_log.json` for the underlying error. |
| `detector_batch` | This wrapper passes 8 by default. The example uses 4 to match the direct full-engine request. The final batch may vary. |
| `threshold` | A scalar override can stay on full. Leave it at `None` for the geometry preset. |
| `components`, `embedding_batch` | Only control local processing. Changing them does not force local routing. |

For a standard 30 kHz recording, begin with the example above. Supplying explicit SNR settings, `direct_keep`, a fixed-K target or `neighborhood_mode="cover"` changes routing. See [Choosing a pipeline](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Pipelines) for all conditions and the multisegment workaround. If you want to limit CPU workers, pass [Engine options](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Engine-options) to the direct API.

## 4. Local example with fixed-K merging

This example deliberately selects local processing. It uses the binary recording created above. Adjust the target to the recording.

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

The fixed-K target applies to each segment. `return_available` returns the available nonempty units when the target exceeds the anchor count; inspect `sorting.get_annotation("fixed_k_postprocessing")` for the outcome.

## 5. Inspect files and reload

The first example produces these key files.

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

Local runs also store `segmentN_patchM.npz`. Fixed-K runs add `postprocessing_segment*.npz/json` in `inference/`. On a strict shortfall, the diagnostic JSON is saved before the error.

```python
from spikeinterface.core import load

restored = load(inference / "sorting")
restored.register_recording(recording)
```

See [Outputs](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Outputs) for the full and local formats.
