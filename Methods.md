# Architecture and methods

**English** | [简体中文](https://github.com/IgarashiAkatuki/VanillaSort/wiki/%E6%9E%B6%E6%9E%84%E4%B8%8E%E6%96%B9%E6%B3%95) · [Wiki home](https://github.com/IgarashiAkatuki/VanillaSort/wiki/English-Wiki)

## Pipeline

![Figure 1. VanillaSort architecture](https://raw.githubusercontent.com/wiki/IgarashiAkatuki/VanillaSort/assets/figure-1-architecture.png)

**VanillaDet → HuiduRep → VanillaCluster.** VanillaDet detects candidate spikes, HuiduRep represents their waveforms, and VanillaCluster assigns neuronal units using amplitude features and template-guided refinement. Figure 1 follows the [paper](https://doi.org/10.64898/2026.09.18.752552).

## VanillaDet

The detector combines a convolutional frontend with a six-layer local Transformer. The published configuration uses 256 hidden dimensions, four attention heads, rotary positions, L2-normalized queries/keys, and a ±256-sample attention window. Inference evaluates 2,500-sample chunks.

Training uses IBL recordings with Kilosort pseudo-labels. Visibility-aware masks exclude ±4 samples around off-patch or low-QC events from the pointwise loss. Positive labels use Gaussian targets truncated at ±2 samples. A positive-bag loss pools logits within ±6 samples, with temperature 0.15 and weight 0.03. The pointwise objective uses class-balanced BCE and online hard-negative mining.

![Figure 2. Training targets and masks](https://raw.githubusercontent.com/wiki/IgarashiAkatuki/VanillaSort/assets/figure-2-training-supervision.png)

Figure 2 shows four-channel traces, positive events, off-patch events, low-QC events, Gaussian targets, and loss masks. At inference, peak selection, score thresholds, and conditional event-SNR gating select events. See [Configuration](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Configuration) for the current package profiles.

## HuiduRep

Each event supplies a 60-sample, four-channel waveform. Preprocessing standardizes channels over events and time, interpolates to 90 samples, and repeats/crops channels to 11 model inputs. HuiduRep applies internal denoising and returns 32-dimensional embeddings, standardized across recording events.

## VanillaCluster

1. Compute peak-to-peak amplitudes on the four physical channels and normalize them by their sum.
2. Project the amplitude fractions onto three orthonormal Helmert contrasts and standardize them.
3. Concatenate the 32 embedding features and three amplitude features, then fit a full-covariance GMM.
4. Refine assignments once among the top three GMM components using waveform-template residuals.

Template construction splits events into alternating one-second blocks. Each target fold uses templates from the opposite fold. Core events have GMM posterior ≥0.9. Each core pool is capped at 512 events, then the lowest-scoring 25% are removed from template construction. A valid template has at least 30 retained events and nonzero energy.

Residual fitting searches shifts of ±2 samples and shared amplitude scales from 0.5 to 2.0. Its evidence correction has weight 2 and is clipped to [−4, 4]. Event times are preserved. Events with insufficient template support retain their initial GMM assignments.

The recording adapter applies these steps to local neighborhoods, followed by cross-patch deduplication and optional [fixed-K merging](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Configuration). The [paper results](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Paper-Results) present detection, complete sorting, and module ablations.
