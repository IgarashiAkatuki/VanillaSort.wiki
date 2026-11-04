# SpikeInterface tutorial

**English** | [简体中文](https://github.com/IgarashiAkatuki/VanillaSort/wiki/SpikeInterface-%E8%B0%83%E7%94%A8%E6%95%99%E7%A8%8B) · [Wiki home](https://github.com/IgarashiAkatuki/VanillaSort/wiki/English-Wiki)

## 1. Install the integration

The VanillaSort wrapper was merged into SpikeInterface on 20 October 2026 in [PR #4832](https://github.com/SpikeInterface/spikeinterface/pull/4832). This tutorial installs that merge commit for a reproducible wrapper with 17 parameters. Git is required for the source install:

```bash
python -m pip install --upgrade "vanillasort>=0.2.2"
python -m pip install --upgrade "spikeinterface @ git+https://github.com/SpikeInterface/spikeinterface.git@98aeee60ca089fc31454f45618df8afa990164aa"
```

An installed SpikeInterface release containing `VanillaSortSorter` can be used directly. The wrapper requires VanillaSort ≥ 0.2.1; this guide uses 0.2.2+, which preserves the input recording's sampling frequency.

Inspect sorter discovery and the installed parameters:

```python
import spikeinterface.sorters as ss

print("vanillasort" in ss.available_sorters())
defaults = ss.get_default_sorter_params("vanillasort")
descriptions = ss.get_sorter_params_description("vanillasort")
for name, default in defaults.items():
    print(name, default, descriptions[name])
```

## 2. Run a complete example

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

For your data, replace the generated recording with a SpikeInterface extractor or the NumPy recording from the [Python API tutorial](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Python-API). Use raw traces, 2D channel coordinates in micrometres, and at least four contacts per group/shank. Set `components` for the local GMM. The returned sorting supports the same analysis and export tools as other SpikeInterface sorters.

## 3. Set runner and sorter parameters

| Runner option | Role |
| --- | --- |
| `folder` | Root directory for this SpikeInterface run. |
| `verbose` | Echo VanillaSort progress in the terminal. |
| `raise_error` | Defaults to `True`; sorting errors raise `SpikeSortingError`. |

The wrapper forwards the 17 parameters in [Configuration](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Configuration) to `vanillasort.sort()`. It manages the direct API's `output_folder` under `folder/sorter_output/inference/`. Use the direct [Python API](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Python-API) for callable `gate_fn` callbacks.

Example with score/SNR gating and fixed-K merging:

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

## 4. Inspect files and reload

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

`vanillasort.log` records package progress. `spikeinterface_log.json` records the completed run or the exception. Fixed-K runs add `postprocessing_segment*.npz/json` in `inference/`. A shortfall with `on_shortfall="raise"` writes its diagnostic JSON before raising.

```python
from spikeinterface.core import load

sorting = load("output/si-example/sorter_output/inference/sorting")
sorting.register_recording(recording)
```

See [Outputs](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Outputs) for event arrays and annotations, and [Development](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Development) for integration tests.
