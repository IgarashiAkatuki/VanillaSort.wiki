# English Wiki

**English** | [简体中文](https://github.com/IgarashiAkatuki/VanillaSort/wiki/%E4%B8%AD%E6%96%87-Wiki) · [Wiki home](https://github.com/IgarashiAkatuki/VanillaSort/wiki/English-Wiki)

VanillaSort 0.3.0 adds a drift-aware multichannel engine to the local four-channel workflow. [Release notes](https://github.com/IgarashiAkatuki/VanillaSort/releases/tag/v0.3.0) · [PyPI](https://pypi.org/project/vanillasort/0.3.0/)

## Start here

1. Follow [Installation](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Installation). Install `pandas` for multi-unit comparisons and verify the pretrained checkpoints.
2. Choose the [CLI](https://github.com/IgarashiAkatuki/VanillaSort/wiki/CLI) for four-channel NumPy input, [Python API](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Python-API) for direct control, or [SpikeInterface](https://github.com/IgarashiAkatuki/VanillaSort/wiki/SpikeInterface) for a complete example using synthetic data.
3. **Upgrading from 0.2.2?** Start with `vanillasort.sort(recording)`. Read [Choosing a pipeline](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Pipelines) before restoring older gate or merge settings. [Engine options](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Engine-options) covers recommended settings and all 51 named engine options.
4. Check [Outputs](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Outputs) to confirm which pipeline ran and reload the results.

## Contents

- [Installation and deployment](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Installation) — CPU/CUDA, environments, first run.
- [Command-line tutorial](https://github.com/IgarashiAkatuki/VanillaSort/wiki/CLI) — NPZ/NPY input, sorting, detection, options.
- [Python API tutorial](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Python-API) — Recordings, geometry, custom gates.
- [SpikeInterface tutorial](https://github.com/IgarashiAkatuki/VanillaSort/wiki/SpikeInterface) — run_sorter, parameters, saved results.
- [Choosing a pipeline](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Pipelines) — `auto`, `full`, `local`, migration and multisegment input.
- [Engine options](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Engine-options) — `engine_kwargs`, examples, defaults, CPU/CUDA tuning and nested residual controls.
- [Configuration reference](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Configuration) — API and wrapper settings, geometry gates, local profiles and fixed-K.
- [Outputs and analysis](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Outputs) — Array schemas, metadata, reload.
- [Models and offline use](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Models) — Checkpoints, cache, local bundles.
- [Architecture and methods](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Methods) — Four stages, motion, templates, scoring and local methods.
- [Paper results and figures](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Paper-Results) — Three figures, detection, sorting, ablations.
- [Runtime and performance](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Performance) — 0.3.0 benchmarks, progress, RAM and older local CPU data.
- [Development and releases](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Development) — Source layout, tests, package and Wiki publishing.

## Project

[Repository](https://github.com/IgarashiAkatuki/VanillaSort) · [PyPI](https://pypi.org/project/vanillasort/) · [Pretrained models](https://huggingface.co/Kohaku2580/VanillaSort) · [Paper](https://doi.org/10.64898/2026.09.18.752552) · [Citation](https://github.com/IgarashiAkatuki/VanillaSort#citation) · [AGPL-3.0 license](https://github.com/IgarashiAkatuki/VanillaSort/blob/main/LICENSE)
