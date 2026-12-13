# Full engine options and recommended settings

**English** | [简体中文](https://github.com/IgarashiAkatuki/VanillaSort/wiki/%E5%BC%95%E6%93%8E%E5%8F%82%E6%95%B0) · [Wiki home](https://github.com/IgarashiAkatuki/VanillaSort/wiki/English-Wiki)

**Start with `vanillasort.sort(recording)`.** Use `engine_kwargs` when changing a specific aspect of the full engine. For the examples below, use one eligible 30 kHz segment, published weights, and new output directories. See [Choosing a pipeline](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Pipelines) for input checks and automatic routing.

## Recommended starting points

| Situation | First run or change | What to check |
| --- | --- | --- |
| New probe, 0.2.2 migration, or a drifting recording | `pipeline="auto"`, `device="auto"`, `seed=0`, `threshold=None`, `detector_batch=None`, `engine_kwargs=None` | Confirm `pipeline` in `run.json`. Inspect `density_gate` and `motion` before overriding thresholds. |
| Large probe with an NVIDIA GPU | Run the defaults first. To require the full engine, set `pipeline="full"`. Keep FP32, automatic attention, two matching passes and residual discovery. | Compare wall time and unit quality on the same segment. A short test can miss drift. |
| Shared workstation | Start with the 4/2/4 example below. Lower these limits further if other jobs are competing. | CPU load, memory, time per stage and the actual GMM schedule. Each limit applies to a different stage. |
| CUDA runs out of memory | If the detector fails, try `detector_batch=2`, then `1`. For supported postprocessing operations, try `engine_kwargs={"gpu_post": False}` separately. | Identify the failing stage. Smaller detector batches do not shrink whole-recording voltage arrays. |
| Too many fragments, few weak units or unexpected counts | Restore the default geometry gate, `passes=2`, `scoring_passes=2` and `residual_discover=True`. Check the probe map, segment length and active path. | Compare waveforms, refractory violations, temporal stability, `noise_unit_prune` and `residual_discover`. Choosing `target_units` switches automatic routing to local. |
| Need a runtime comparison | Try only `engine_kwargs={"residual_discover": False}` on the same full run. Test `{"passes": 1}` separately. | Compare elapsed time and lost/recovered events against the defaults. Both changes can affect sorting quality. |

## Passing options through sort

```python
import json
from pathlib import Path
import vanillasort

options = {
    "cpu_threads": 4,
    "gmm_workers": 2,
    "post_workers": 4,
}
out = Path("output/full-limited")
sorting = vanillasort.sort(
    recording, pipeline="full", device="auto", seed=0,
    detector_batch=None, engine_kwargs=options,
    output_folder=out, verbose=True,
)
run = json.loads((out / "run.json").read_text(encoding="utf-8"))
audit = run["audits"][0]
print(audit.get("stage_parallelism"))
print(audit.get("speed", {}).get("ready_gmm"))
print(audit.get("residual_discover"))
(out / "engine-options.json").write_text(json.dumps(options, indent=2), encoding="utf-8")
```

Use a dictionary or `None`. Only a full run consumes its contents. A local run ignores the dictionary, and passing one does not change automatic selection. Save the dictionary next to `run.json` as shown. The run metadata only includes some settings and the measured behavior. Record the original options separately to reproduce the experiment.

### Which value wins?

`sort()` copies the dictionary, then fills missing values from its top-level arguments. Existing dictionary keys win. For example, with `seed=0` and `engine_kwargs={"gmm_seed": 42}`, the engine receives 42 while the top-level metadata still records 0. For a recorded fit, check `audit.get("study_gmm", [])` for the effective seed. Use a single place for each setting.

| Top-level `sort()` input | Full engine key | Recommendation |
| --- | --- | --- |
| `seed` | `gmm_seed` | Set the seed at the top level and hold it fixed. |
| `threshold` when supplied | `detector_base` | Use one override only. Leave both unset for the geometry preset. The resolved gate is in `audit["density_gate"]["gate"]`. |
| `detector_batch` | `detector_batch` | `None` resolves to 4 at full-engine entry and 8 for local. The actual backend batch may differ. |
| `device`, `model`, `model_path`, `verbose` | Same names | Set at the top level. Device validation, initial model resolution and run metadata use the outer values. |

Keep `recording`, `work_folder`, `output_folder`, `pipeline`, `components`, `embedding_batch` and local gate/merge options outside this dictionary. The engine forwards extra keywords internally. A typo or an unsupported key may only fail downstream. SpikeInterface 0.106.0 does not expose `engine_kwargs` via `run_sorter`.

## Direct engine calls

For a single 30 kHz segment, pass the options **as keywords** to `sort_recording()`. It always calls the full engine. Use `gmm_seed` and `detector_base` here. `work_folder` is scratch space and defaults to temporary storage. Save the result explicitly to keep it.

```python
import vanillasort

sorting, audit, decisions, ledger, additions = vanillasort.sort_recording(
    recording, work_folder="scratch/full-audit",
    device="auto", gmm_seed=0, verbose=False,
    cpu_threads=4, gmm_workers=2, post_workers=4,
    passes=2, scoring_passes=2, residual_discover=True,
)
print(audit.get("end_to_end_seconds"), audit.get("density_gate"))
sorting.save(folder="output/audited-sorting")
```

The five values are the sorting, stage audit, curation decisions, event ledger, and additions. Some dictionaries can be empty under whitened pre-curation. Check `audit["residual_discover"]` when present for weak-unit counts. If you want automatic routing and standard `sorting/`, `events.npz` and `run.json` output, use `sort()`.

## Full engine reference

The tables cover all 51 named keyword-only options of the 0.3.0 engine. `C = os.cpu_count() or 4`. Defaults here refer to the engine entry point. In particular, `sort()` defaults to verbose output and `sort_recording()` defaults to quiet output.

### Execution and resources

| Key | Default | Effect and guidance |
| --- | --- | --- |
| `cpu_threads` | `min(16, C)` | Positive integer for motion estimation and CPU work in the front end. Reduce on shared hosts. `stage_workers` is a legacy alias. Supply only one name. |
| `gmm_workers` | `min(8, max(4, C // 2))` | Positive integer limiting concurrent local GMM fits on the ready schedule. More workers can increase memory use. CPU and four-channel runs may report a serial schedule. |
| `post_workers` | `min(16, C)` | Positive integer for template matching, topology and scoring. Explicit `None` uses `cpu_threads`. Check the actual parallelism in the audit. |
| `device` | `"auto"` | `"auto"` selects CUDA if available, otherwise CPU. Use `"cpu"`, `"cuda"` or `"cuda:N"` to pin execution. Set this at the top level of `sort()`. |
| `model` | `"default"` | Published model identifier. This version accepts `"default"`. Set it at the top level of `sort()`. |
| `model_path` | `None` | Optional local bundle or model directory. Use the top-level argument for model resolution and recorded hashes. |
| `verbose` | `False` | Default for `sort_recording()`. The higher-level `sort()` forwards its own default of `True`. Interactive runs show stages and ETA. Redirected streams get milestones. |
| `progress` | `None` | Advanced progress control. `"verbose"` requests detailed output. For quiet operation use `verbose=False` and leave `progress=None`. |
| `schedule` | `"ready"` | `"ready"` overlaps eligible GPU and CPU work as neighborhoods become ready. `"serial"` is useful for diagnosing scheduling differences. Check `speed.ready_gmm.schedule`. |
| `reuse_voltage` | `True` | Reuse prepared voltage data across stages where possible. Keep enabled for routine runs. |
| `overlap_voltage` | `True` | Allow adaptive prefetch to overlap voltage preparation with other work when reuse is enabled. Actual behavior depends on available RAM and the recording. |
| `fast_cpu_post` | `True` | Enable optimized CPU waveform and template operations for postprocessing. Keep the default for the baseline. |
| `gpu_post` | `True` | Use GPU implementations for supported postprocessing operations when running on CUDA. `False` can reduce GPU work here. Use `device="cpu"` for an entirely CPU run. |

### Detection and waveform embeddings

| Key | Default | Effect and guidance |
| --- | --- | --- |
| `detector_batch` | `4` | Positive chunk count passed to the full engine. On CUDA, try `2` then `1` if detection exhausts VRAM. The full CPU backend can retain its internal batch of 8. Check `speed.detector_batch_final`. |
| `detector_base` | `None` | Minimum candidate score. Leave unset for the geometry preset. A scalar in [0, 1] overrides it. The top-level `threshold` maps here. |
| `detector_direct` | `None` | Direct acceptance score in [0, 1]. Eligible events below it undergo SNR checks. The engine raises this cutoff to the base if needed. Keep it above the base to retain the SNR interval. |
| `precision` | `"fp32"` | Keep `"fp32"` for the reference run. Experimental `"bf16"`, `"bf16-head32"`, `"bf16-edges32"` and `"bf16-ffn"` require CUDA with native BF16. Check spike times and unit quality after changes. |
| `detector_attention` | `"auto"` | `"auto"` checks compatibility and falls back to PyTorch. `"reference"` requests that path directly. Forced `"flash2"` and `"flash2-packed"` require the compatible Windows SM120 kernel and can raise on other systems. |
| `detector_mode` | `"fp32_ref"` | Keep the reference detector. `"fp32_fused"` is an experimental optimization for supported FP32/FlashAttention combinations. |
| `detector_tf32` | `False` | Permit TF32 in CUDA detector operations. Keep disabled for FP32 comparisons. |
| `detector_encoder_fp16` | `False` | Leave disabled. The optional encoder branch refers to a separate module absent from the 0.3.0 wheel. |
| `huidu_mode` | `"auto"` | `"auto"` selects the embedding implementation based on event density on eligible CUDA paths. `"hybrid"`, `"fast"` and `"exact"` are specialist comparisons. CPU uses its standard path. |
| `huidu_sdpa16` | `False` | Optional reduced-precision attention in compatible HuiduRep paths. Keep disabled until validated on the same input. |
| `exact_kernels` | `True` | Use optimized kernels where supported. This setting alone does not determine all precision and attention choices. |

### Clustering, tracking and template matching

| Key | Default | Effect and guidance |
| --- | --- | --- |
| `gmm_seed` | `0` | Local GMM initialization seed. `sort(seed=...)` supplies it unless overridden. Keep fixed during comparisons. |
| `gmm_n_init` | `None` | Override the number of initializations on the threaded fitting path. `None` uses the model setting. More initializations cost more time. |
| `gmm_fit_cap` | `16000` | On the capped fitting path, use at most this many evenly spaced events per fit and predict labels for all events. `None` removes the cap. This controls fit cost. Other fitting paths can use all events. Inspect `study_gmm` for `fit_events` when available. |
| `gmm_retry_every` | `0` | Selective GMM refit budget on eligible CUDA ready schedules. `0` disables it. Integers 1–10 are experimental retry intervals. |
| `fragment_aware_merge` | `True` | Use fragment evidence during local merging. Inspect split and duplicate units before changing it. |
| `tracking_mode` | `"full"` | Keep `"full"` for drift tracking. Modes such as `"no_discover"`, `"seeds_only"`, `"no_modes"`, `"link_only"` and `"skip"` bypass parts of tracking for experiments. |
| `skip_recovery` | `False` | `True` bypasses early spike recovery. Later residual discovery is a separate stage. |
| `curation_mode` | `"whitened"` | `"whitened"` evaluates candidate units on whitened traces before template matching. `"bypass"` skips this check. Retain the default for routine sorting. |
| `whiten_before_tracking` | `False` | Experimental change to the timing of whitening. Leave off when comparing with the release defaults. |
| `early_prune_noise` | `False` | Alternative early pruning branch. The default whitened pre-curation takes precedence when it runs. |
| `passes` | `2` | Number of voltage template matching passes. Keep `2` initially. `1` is a speed experiment, `0` skips this stage. Compare missed events before adopting either. |
| `template_recall_z` | `5.2` | Voltage evidence cutoff for template-based recovery. Lower values can recover more candidates and introduce more false positives. |
| `additional_spikes` | `True` | Enable the extra spike search for known units at the last matching pass. |
| `prune_noise` | `True` | Enable noise-unit pruning during structural cleanup. |
| `allow_crowded_polish` | `True` | Enable additional refinement for crowded groups during cleanup. |

### Scoring, residual discovery and diagnostics

| Key | Default | Effect and guidance |
| --- | --- | --- |
| `scorer` | `"small"` | Use the bundled `"small"` scorer. `None` disables calibrated scoring. `"trees"` requires a separate `waveform_calibration.joblib` absent from the PyPI distribution. |
| `scoring_passes` | `2` | `2` enables scoring before and after the residual search, subject to convergence. `1` requests final scoring only. `0` disables scoring. This is separate from `passes`. |
| `conserve_trim_budget` | `True` | Account for removals in the first pass when limiting further trimming of clean units. |
| `skip_converged_pass2` | `True` | Skip the second calibration when the first changed fewer than 1.5% of events and residual discovery added no units. |
| `selective_pass2` | `False` | When the first pass produced a reusable grid, limit final scoring to changed units and affected neighbors. Keep disabled for the baseline. |
| `residual_discover` | `True` | Search whitened residuals for weak units. Requires an existing unit and at least 4 seconds. Disabling it can reduce runtime and weak-unit recall. |
| `residual_kwargs` | `None` | Dictionary for residual discovery only. See the nested controls below. |
| `event_policy` | `None` | Advanced scoring sequence. Default `(0.29, 0.34, 0.25, 0.8, 0.03)` sets existing/new event thresholds, trim/add caps and adaptive offset. Leave unset for routine runs. |
| `pre_event_policy` | `None` | Optional first-pass override of `event_policy`. A custom first-pass policy bypasses custom `bayes_caps` on that pass. |
| `bayes_caps` | `None` | Optional scoring dictionary. Defaults include `old_cap=0.53`, `new_cap=0.65`, `unobs_base=1.0`, `unobs_weak=0.45`. Keep the calibrated values unless revalidating the scoring policy. |
| `capture` | `None` | Developer hook for a mutable dictionary of intermediate detector data. It can retain large arrays. |
| `observe` | `None` | Developer callback for intermediate stages. Leave unset for ordinary runs. |

## Nested residual search options

Pass these inside `engine_kwargs={"residual_kwargs": {...}}`. For example, `{"residual_kwargs": {"max_decoy_fdr": 0.04}}` tests a stricter decoy criterion while keeping the other defaults. The search only runs when enabled and enough data and units are available. The engine already supplies `white`, `rec`, `sorting`, `workers`, `device`, `ar_rho_mult` and `motion_estimates`. Repeating them here can cause duplicate-argument errors.

| Key | Default | Effect and guidance |
| --- | --- | --- |
| `seed_z` | `3.4` | Residual peak threshold. Lower values propose more seeds. |
| `min_cross_repeat` | `0.76` | Minimum agreement across alternate time folds. Increasing it requires more repeatable evidence. |
| `max_decoy_fdr` | `0.06` | Upper bound on the decoy-based false discovery estimate for candidates. Lower is stricter. It does not bound the final sorting error. |
| `min_shape` | `0.46` | Minimum shape agreement for a candidate event. Higher is stricter. |
| `max_existing_cos` | `0.86` | Similarity cutoff used to flag possible duplicates of existing units. Lowering it can reject more candidates. |
| `verbose` | `False` | Extra diagnostic output from the residual search itself. |

[Choosing a pipeline](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Pipelines) · [Configuration](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Configuration) · [Outputs](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Outputs) · [Engine signature](https://github.com/IgarashiAkatuki/VanillaSort/blob/v0.3.0/src/vanillasort/engine/pipeline.py#L65-L124) · [Residual search](https://github.com/IgarashiAkatuki/VanillaSort/blob/v0.3.0/src/vanillasort/engine/residual_discover.py#L536-L559)
