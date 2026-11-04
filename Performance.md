# Runtime and performance

**English** | [简体中文](https://github.com/IgarashiAkatuki/VanillaSort/wiki/%E8%BF%90%E8%A1%8C%E6%95%88%E7%8E%87%E4%B8%8E%E6%80%A7%E8%83%BD) · [Wiki home](https://github.com/IgarashiAkatuki/VanillaSort/wiki/English-Wiki)

## Progress and resource use

Each selected four-channel neighborhood receives a full detector pass across its segment. Runtime scales with duration and neighborhood count. The standard two-column, 64-channel synthetic probe produces 62 dense neighborhoods. `neighborhood_mode="cover"` reduces the selected set.

`verbose=True` reports the selected device, segment, neighborhood, and detection/embedding progress approximately every five seconds after a batch completes. Per-stage times are in `run.json` under `runs[].timings_seconds`. SpikeInterface also writes `sorter_output/vanillasort.log`.

Traces are read in blocks of up to 300,000 samples for one four-channel neighborhood. Full-segment filtering and median/MAD normalization use host RAM. The API checks approximately `12 × samples × 4 × sizeof(float32) + 512 MiB` of available memory before reading; the CLI uses `12 × input array bytes + 512 MiB`. Event waveforms and features require additional storage proportional to event count. Fixed-K waveform extraction also uses the recording's common channel set.

CUDA memory retries halve the affected batch; the API reuses successful smaller batches in later neighborhoods. CPU API runs use up to eight PyTorch threads, respect smaller caller limits, and restore the original limit. CLI execution uses two PyTorch threads.

## CPU measurements from 18 October 2026

The [PR #4832 example](https://github.com/SpikeInterface/spikeinterface/pull/4832#issuecomment-6219508279) generates 64 channels, 60 seconds, 30 kHz, seed 0. Its 62 neighborhoods each contain 1,800,000 samples, or 720 detector chunks and 90 batches at batch size eight. Total detector work is 44,640 chunks.

Environment: macOS arm64, 24 GiB RAM, Python 3.12.13, PyTorch 2.14.1, NumPy 2.5.4, SciPy 1.18.1, scikit-learn 1.9.1, local SpikeInterface 0.105.1. Published checkpoints were loaded locally with matching SHA-256 hashes.

The first baseline neighborhood took 100.12 s: detection 96.47 s, embedding 2.92 s, clustering 0.13 s, and model loading about 0.12 s. A detector-batch operator profile attributed 57.5% of self CPU time to attention and 28.0% to dense linear multiplication.

## Local attention tiles

The detector permits a ±256-sample attention window. Version 0.2.0 introduced 256-query inference tiles with all allowed keys in each tile's halo, preserving rotary positions, attention masks, checkpoints, and FP32 execution. Training and gradient-enabled evaluation use the dense path.

The same complete first neighborhood was timed sequentially with identical traces, weights, ownership, K=22, seed 0, and batch sizes:

| Implementation | Threads | Time | Relative speed |
| --- | ---: | ---: | ---: |
| Original dense attention | 2 | 96.31 s | 1.00× |
| Local attention tiles | 2 | 54.12 s | 1.78× |
| Local attention tiles | 8 | 33.27 s | 2.90× |

All three runs produced 1,760 sortable events with identical sample indices, SNRs, embeddings, amplitude features, labels, templates, GMM parameters, and main channels. Maximum detector-score difference was 1.20e−7. Two-second d1 and canonical fixtures retained 446 and 415 events. A CPU math-attention check produced identical logits for one 2,500-sample chunk.

## Longer-run artifact comparison

At the user-selected stopping point, the baseline had completed 12/62 neighborhoods and the optimized run 23/62. The 12 paired neighborhoods contained 7,375 sortable events before cross-neighborhood deduplication. Their core arrays matched exactly; maximum detector-score difference was 4.77e−7. The retained artifacts describe those completed neighborhoods. The timing table above uses the sequential first-neighborhood measurements.

Eight package tests and ten integration/discovery/dependency tests passed in that investigation, with one dependency test skipped. Tests covered tile boundaries, gradients, progress output, and simulated CUDA memory retries. Implementation commits: [VanillaSort db4b4b2](https://github.com/IgarashiAkatuki/VanillaSort/commit/db4b4b2c63a803820983bc6304a7d5202db0df13) and [SpikeInterface 6b50a3d1e](https://github.com/KohakuKirisame/spikeinterface/commit/6b50a3d1e).

## Run the example

From a development checkout with the SpikeInterface wrapper installed:

```bash
python examples/reproduce_si_4832.py output/si4832-run --device cpu
```

Use `--device cuda` for NVIDIA execution and `--model-path` for local weights. The script caches its generated input and writes each result to a new folder. [Paper results](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Paper-Results) contain the Hybrid Janelia accuracy experiments.
