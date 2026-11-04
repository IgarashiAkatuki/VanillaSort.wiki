# Configuration reference

**English** | [简体中文](https://github.com/IgarashiAkatuki/VanillaSort/wiki/%E5%8F%82%E6%95%B0%E9%85%8D%E7%BD%AE) · [Wiki home](https://github.com/IgarashiAkatuki/VanillaSort/wiki/English-Wiki)

## Shared API and SpikeInterface parameters

The direct API and SpikeInterface wrapper share these 17 options. `None` threshold/SNR overrides select the values in the loaded model configuration.

| Parameter | Default | Meaning |
| --- | --- | --- |
| `model` | `"default"` | Published pretrained bundle. |
| `model_path` | `None` | Local combined `.pt` or directory with config and two weights. |
| `device` | `"auto"` | CUDA when available, otherwise CPU; also `cpu`, `cuda`, `cuda:N`. |
| `seed` | `0` | Integer from 0 to 2³²−1 for initialization. |
| `components` | `22` | Local GMM K per neighborhood/segment, integer ≥ 2. |
| `profile` | `"d1"` | `d1` or `canonical` model profile. |
| `enable_gate` | `True` | Enable SNR event selection. |
| `threshold` | `None` | Minimum detector score in [0, 1]; model profile default. |
| `direct_keep` | `None` | Direct-acceptance score in [0, 1]; model profile default. |
| `primary_snr` | `None` | Finite nonnegative strongest-channel SNR minimum; model default 3. |
| `secondary_snr` | `None` | Finite nonnegative additional-channel SNR minimum; model default 2. |
| `min_secondary_channels` | `None` | Integer 1–3, number of additional channels; model default 1. |
| `detector_batch` | `8` | Positive detector chunk count per batch. |
| `embedding_batch` | `128` | Positive waveform count per batch. |
| `neighborhood_mode` | `"dense"` | `dense` neighborhoods or a deterministic `cover` subset. |
| `target_units` | `None` | Optional positive output-unit target per segment, including K=1. |
| `postprocessing` | `None` | Fixed-K option dictionary; supplied together with `target_units`. |

A nonempty neighborhood needs at least `components` sortable events; an empty neighborhood contributes zero units. `components` sets each local GMM size. `target_units` controls the later merge stage for each segment. Segments retain independent unit identities.

## Preprocessing profiles

| Setting | `d1` | `canonical` |
| --- | --- | --- |
| Band-pass filter | 300–5,000 Hz, order 5 | 200–6,000 Hz, order 3 |
| 60 Hz notch | On | Off |
| Detection threshold | 0.039 | 0.038 |
| Direct acceptance | 0.045 | 0.041 |
| Waveform source | Filtered voltage | Filtered, median/MAD-normalized voltage |

Both profiles apply per-channel median/MAD normalization to detector input. Event SNR uses the canonical 200–6,000 Hz filtered/MAD-normalized signal and a 12-sample radius. Provide the recording's actual sampling rate, above 12 kHz for these profiles. The pipeline preserves that rate and all sample indices.

## Event selection order

1. Select detector peaks and apply 12-sample refractory suppression.
2. Retain candidates with `score >= threshold`.
3. With the built-in gate, accept scores at or above `direct_keep`. Remaining candidates need the strongest SNR ≥ `primary_snr` and at least `min_secondary_channels` additional channels with SNR ≥ `secondary_snr`.
4. Apply main-channel ownership, waveform-boundary selection, and cross-neighborhood deduplication in the recording pipeline.

`threshold` is a sigmoid score in [0, 1]. SNR values are event-level negative-peak measurements. `enable_gate=False` skips step 3. If `threshold >= direct_keep`, every threshold-passing candidate takes the direct-acceptance path. For SNR selection between scores 0.139 and 0.2, set `threshold=0.139, direct_keep=0.2`.

## Neighborhoods

`dense` uses nearest-four neighborhoods throughout each group/shank. `cover` selects a deterministic covering subset; every contact remains an input and owns one selected patch. Fewer patches mean fewer full-segment detector passes, and a different set of spatial contexts. Both modes respect group/shank boundaries.

## Fixed-K merging

```python
import vanillasort

sorting = vanillasort.sort(
    recording,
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

Source: [API](https://github.com/IgarashiAkatuki/VanillaSort/blob/main/src/vanillasort/api.py), [gate rules](https://github.com/IgarashiAkatuki/VanillaSort/blob/main/src/vanillasort/gating.py), [model configuration](https://github.com/IgarashiAkatuki/VanillaSort/blob/main/src/vanillasort/configs/default.json), [postprocessing](https://github.com/IgarashiAkatuki/VanillaSort/blob/main/src/vanillasort/postprocessing.py).
