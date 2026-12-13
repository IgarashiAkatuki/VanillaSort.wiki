# Models and offline use

**English** | [简体中文](https://github.com/IgarashiAkatuki/VanillaSort/wiki/%E6%A8%A1%E5%9E%8B%E4%B8%8E%E7%A6%BB%E7%BA%BF%E4%BD%BF%E7%94%A8) · [Wiki home](https://github.com/IgarashiAkatuki/VanillaSort/wiki/English-Wiki)

## Published checkpoints

The default bundle is `hybrid-janelia-2026.09`, hosted at [Kohaku2580/VanillaSort](https://huggingface.co/Kohaku2580/VanillaSort). The package pins revision `dbaa0cf5d14a737d494af0fafff402f62453c6ee` and verifies SHA-256 on every load. The two weights total about 36 MiB.

| Component | File | SHA-256 |
| --- | --- | --- |
| VanillaDet | `detector_mask_r4_best_ap.pt` | `c112499b0077d3613ef5b791f61130eacb75d090bea4f6fa9d59aabc0c2aa1a6` |
| HuiduRep | `HuiduRep.pt` | `048203dbb326e159f4320bc4a7204c93a9951477b8c9995a75728bb87378da68` |

Registry: [default_model.json](https://github.com/IgarashiAkatuki/VanillaSort/blob/v0.3.0/src/vanillasort/configs/default_model.json). Importing the package loads its public API; model resolution begins when verification or inference is requested.

## What ships with 0.3.0

The same VanillaDet and HuiduRep checkpoints serve both pipelines. The package also contains a compact event scorer (`configs/small_weights.npz`) and an optional Windows SM120 detector kernel. `detector_attention="auto"` falls back to PyTorch on unsupported systems. Keep `scorer="small"` for the bundled scoring model. The `"trees"` option requires a file outside the 0.3.0 distribution.

A local directory containing the published model configuration can still select the full engine. Use [Choosing a pipeline](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Pipelines) for the architecture checks. `model_path` specifies storage. Use `pipeline="local"` separately when you want the local algorithm.

## Cache and offline deployment

`VANILLASORT_MODEL_CACHE` selects a Hub cache root. Otherwise the standard Hugging Face cache settings `HF_HOME` and `HF_HUB_CACHE` apply. Populate the cache while connected, then enable offline operation:

```bash
export VANILLASORT_MODEL_CACHE="$PWD/model-cache"
vanillasort --verify-only
export HF_HUB_OFFLINE=1
vanillasort --self-test --device cpu --output output/offline-self-test
```

For another machine, copy the entire cache directory with its `blobs`, `snapshots`, and symlinks preserved, then set `VANILLASORT_MODEL_CACHE` to its new location. Install Python packages for that machine's platform before enabling offline mode. Windows PowerShell environment syntax is `$env:VANILLASORT_MODEL_CACHE = "C:\models\cache"` and `$env:HF_HUB_OFFLINE = "1"`.

## Local model directory

```text
models/local-model/
├── config.json
├── detector.pt
└── huidurep.pt
```

`config.json` supplies checkpoint paths relative to the model directory and can override the default architecture/settings:

```json
{
  "detector_checkpoint": "detector.pt",
  "huidurep_checkpoint": "huidurep.pt"
}
```

```python
import vanillasort

sorting = vanillasort.sort(
    recording,
    model_path="models/local-model",
    pipeline="auto",
    output_folder="output/local-model",
)
```

The CLI equivalent uses `--model-path models/local-model`. A combined `.pt` bundle contains `detector_state_dict`, `huidurep_state_dict`, and optional `config`. Loading uses `torch.load(..., weights_only=True)` with strict architecture matching. Local weights are resolved directly from the supplied path; their hashes appear in the run metadata.
