# Configuration reference

**English** | [简体中文](https://github.com/IgarashiAkatuki/VanillaSort/wiki/%E5%8F%82%E6%95%B0%E9%85%8D%E7%BD%AE) · [Wiki home](https://github.com/IgarashiAkatuki/VanillaSort/wiki/English-Wiki)

## Choose the entry point first

For 0.3.0, use [Choosing a pipeline](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Pipelines) to select `pipeline="auto"`, `"full"` or `"local"`. See [Engine options](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Engine-options) for recommended settings and the `engine_kwargs` dictionary. The following 17 keys are accepted by both `vanillasort.sort()` and the SpikeInterface 0.106.0 wrapper. The direct API also accepts `pipeline`, `engine_kwargs` and `gate_fn`. Routing effects below refer to automatic selection.

| `sort()` parameter | API default | Effect in 0.3.0 |
| --- | --- | --- |
| `model` | `"default"` | Published checkpoint bundle. |
| `model_path` | `None` | Local combined `.pt` bundle or model directory. Standard architecture can still run full. |
| `device` | `"auto"` | CUDA if available, otherwise CPU. Accepts `"cpu"`, `"cuda"` or `"cuda:N"`. |
| `seed` | `0` | Integer from 0 to 2³²−1. Maps to `gmm_seed` on full. |
| `components` | `22` | Local GMM size per patch and segment, integer ≥ 2. Passing this alone leaves auto routing unchanged. |
| `profile` | `"d1"` | `"canonical"` selects local. The table below describes the local profiles. |
| `enable_gate` | `True` | `False` selects local and disables its built-in SNR gate. |
| `threshold` | `None` | Finite score in [0, 1]. Overrides `detector_base` on full if absent from `engine_kwargs`, or the profile threshold on local. |
| `direct_keep` | `None` | Direct acceptance score in [0, 1]. An explicit value selects local. |
| `primary_snr` | `None` | Nonnegative strongest-channel SNR minimum. Explicit values select local. Published local default 3. |
| `secondary_snr` | `None` | Nonnegative SNR minimum on other channels. Explicit values select local. Published local default 2. |
| `min_secondary_channels` | `None` | Integer 1–3. Explicit values select local. Published local default 1. |
| `detector_batch` | `None` | Positive chunk count. With `None`, the API requests 4 for full and 8 for local. SpikeInterface 0.106.0 passes 8 by default. |
| `embedding_batch` | `128` | Positive waveform count per batch on local. Full manages embedding batches internally. |
| `neighborhood_mode` | `"dense"` | Keep `"dense"` for automatic routing. `"cover"` explicitly selects the local covering subset. |
| `target_units` | `None` | Positive output-unit target per segment, including 1. Selects local fixed-K merging. |
| `postprocessing` | `None` | Local fixed-K dictionary. Requires `target_units`. |

## Full engine thresholds

With no override, the full engine selects a gate from the probe geometry. The general preset uses a base score of 0.039 and direct acceptance at 0.045. When all shanks have median nearest-neighbor spacing within 0.5 µm of 20 µm, the base rises to 0.044. The dense preset requires median first- and third-neighbor distances within 0.5 µm of 10 µm on every shank and uses 0.06 and 0.48. Check `audits[i]["density_gate"]` in `run.json` for the actual thresholds and SNR settings.

When testing a score override, change one setting at a time. `threshold=0.139` can lift the direct threshold to the same value and bypass the SNR interval. To keep an SNR interval on the full path, an example is `engine_kwargs={"detector_base": 0.139, "detector_direct": 0.2}`. These values illustrate the mechanism. Begin with the geometry preset.

## Local pipeline and CLI profiles

The following profile and gate tables apply to local processing. A nonempty local patch needs at least `components` sortable events. Empty patches contribute zero units. `target_units` controls subsequent merging per segment. The CLI uses the local detector and clustering options and does not implement fixed-K merging.

| Setting | `d1` | `canonical` |
| --- | --- | --- |
| Band-pass filter | 300–5,000 Hz, order 5 | 200–6,000 Hz, order 3 |
| 60 Hz notch | On | Off |
| Detection threshold | 0.039 | 0.038 |
| Direct acceptance | 0.045 | 0.041 |
| Waveform source | Filtered voltage | Filtered, median/MAD-normalized voltage |

Both profiles apply per-channel median/MAD normalization to detector input. Event SNR uses the canonical 200–6,000 Hz filtered/MAD-normalized signal and a 12-sample radius. Provide the recording's actual sampling rate, above 12 kHz for these profiles. The pipeline preserves that rate and all sample indices.

## Local event selection order

1. Select detector peaks and apply 12-sample refractory suppression.
2. Retain candidates with `score >= threshold`.
3. With the built-in gate, accept scores at or above `direct_keep`. Remaining candidates need the strongest SNR ≥ `primary_snr` and at least `min_secondary_channels` additional channels with SNR ≥ `secondary_snr`.
4. Apply main-channel ownership, waveform-boundary selection, and cross-neighborhood deduplication in the recording pipeline.

`threshold` is a sigmoid score in [0, 1]. SNR values are event-level negative-peak measurements. `enable_gate=False` skips step 3. If `threshold >= direct_keep`, every threshold-passing candidate takes the direct-acceptance path. For SNR selection between scores 0.139 and 0.2, set `threshold=0.139, direct_keep=0.2`.

## Local neighborhoods

`dense` uses nearest-four neighborhoods throughout each group/shank. `cover` selects a deterministic covering subset; every contact remains an input and owns one selected patch. Fewer patches mean fewer full-segment detector passes, and a different set of spatial contexts. Both modes respect group/shank boundaries.

## Fixed-K merging for local runs

```python
import vanillasort

sorting = vanillasort.sort(
    recording,
    pipeline="local",
    components=22,
    target_units=10,
    neighborhood_mode="cover",
    postprocessing={"on_shortfall": "return_available"},
    output_folder="output/fixed-k",
    device="auto",
)
print(sorting.get_annotation("fixed_k_postprocessing"))
```

After cross-patch deduplication, VanillaSort extracts common-channel waveforms, ranks reliable local anchors, assigns compatible fragments, and deduplicates events within each output unit. The target is a positive number of nonempty units per segment.

| Parameter | Default | Meaning |
| --- | --- | --- |
| `on_shortfall` | `"raise"` | `raise` produces `InsufficientAnchorsError`; `return_available` emits the available units, including zero. |
| `anchor_policy` | `"reliable_only"` | `reliable_only` selects reliable anchors; `supplement` also admits observed weak/duplicate clusters and records `status="degraded"`. |
| `core_filter` | `True` | Require ≥20 events, template peak ≥2.5, and absolute peak offset ≤8 samples. `False` relaxes these criteria. |
| `anchor_only` | `False` | `True` emits anchor clusters; `False` also merges compatible fragments. |
| `rank_quality` | `"coherence"` | `coherence` ranks by count × waveform coherence; `none` ranks by count. |
| `anchor_duplicate_cosine` | `0.995` | Duplicate-anchor cosine threshold (≥−1), combined with amplitude ratio ≤1.15; values >1 disable this criterion. |
| `amp_weight` | `0.25` | Nonnegative weight of absolute log amplitude ratio in fragment distance. |
| `min_fragment_coherence` | `0.5` | Minimum fragment coherence in [0, 1]. |
| `min_cosine` | `0.9` | Minimum fragment/anchor cosine in [−1, 1]. |
| `max_amplitude_ratio` | `1.5` | Maximum amplitude ratio in either direction, ≥1. |
| `min_margin` | `0.03` | Nonnegative gap between second-best and best distances, applied with multiple anchors. |

With `on_shortfall="raise"`, insufficient anchors produce `InsufficientAnchorsError`; its `.audit` holds the diagnostic. `return_available` returns the available units and records `exact_k=False` on shortfall. The pipeline excludes noise label `-1` and degenerate templates. Set `target_units` as its own argument; the `postprocessing` dictionary contains the options listed above.

The array utility `vanillasort.postprocessing.postprocess_fixed_k(data, config)` accepts `samples`, `labels`, `scores`, and normalized `waves` of shape `(N, 72, C)`. The recording API prepares these arrays automatically. Output arrays and diagnostics are described in [Outputs](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Outputs).

Source: [API](https://github.com/IgarashiAkatuki/VanillaSort/blob/v0.3.0/src/vanillasort/api.py), [gate rules](https://github.com/IgarashiAkatuki/VanillaSort/blob/v0.3.0/src/vanillasort/gating.py), [model configuration](https://github.com/IgarashiAkatuki/VanillaSort/blob/v0.3.0/src/vanillasort/configs/default.json), [postprocessing](https://github.com/IgarashiAkatuki/VanillaSort/blob/v0.3.0/src/vanillasort/postprocessing.py).
