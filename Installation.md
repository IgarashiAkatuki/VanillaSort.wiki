# Installation and deployment

**English** | [简体中文](https://github.com/IgarashiAkatuki/VanillaSort/wiki/%E5%AE%89%E8%A3%85%E4%B8%8E%E9%83%A8%E7%BD%B2) · [Wiki home](https://github.com/IgarashiAkatuki/VanillaSort/wiki/English-Wiki)

## Environment

VanillaSort requires Python 3.10+ and PyTorch 2.7+. Python 3.11 or 3.12 is a convenient choice for a new environment. Execution devices are CPU and NVIDIA CUDA; use CPU on macOS.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
```

On Windows PowerShell, activate with `.venv\Scripts\Activate.ps1`.

## Install PyTorch

Choose the wheel matching your operating system and GPU driver using the [official PyTorch selector](https://pytorch.org/get-started/locally/). These commands cover CPU and a CUDA 12.8 setup:

| Platform | Command |
| --- | --- |
| Linux / Windows CPU | `python -m pip install --upgrade "torch>=2.7" --index-url https://download.pytorch.org/whl/cpu` |
| Linux / Windows NVIDIA, CUDA 12.8 wheel | `python -m pip install --upgrade "torch>=2.7" --index-url https://download.pytorch.org/whl/cu128` |
| macOS CPU | `python -m pip install --upgrade "torch>=2.7"` |

The NVIDIA driver must support the selected CUDA wheel. `device="auto"` chooses CUDA when available and CPU otherwise.

## Install and run

```bash
python -m pip install --upgrade "vanillasort>=0.2.2"
vanillasort --help
vanillasort --verify-only
vanillasort --self-test --device cpu --output output/self-test
```

`--verify-only` downloads the two pretrained checkpoints, verifies SHA-256 hashes, and populates the model cache. The two-second self-test runs detection, encoding, clustering with K=4, and export. It prints `Done:` and creates `events.npz` and `run.json`. Choose a new or empty output directory for each run.

Check the installed versions and device:

```bash
python -c "import torch, vanillasort; print('VanillaSort', vanillasort.__version__); print('PyTorch', torch.__version__); print('CUDA', torch.cuda.is_available())"
```

## Deploy on a workstation or GPU server

Create the environment on the target machine, install its PyTorch wheel and VanillaSort, then copy the recording and its channel coordinates. A Linux GPU run can use a persistent model cache:

```bash
export VANILLASORT_MODEL_CACHE="$PWD/model-cache"
vanillasort --verify-only
vanillasort --input recording.npz --components 22 --device cuda:0 --output output/session-01
```

The CLI input is a four-channel NumPy recording. For a larger probe, follow the [Python API](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Python-API) or [SpikeInterface](https://github.com/IgarashiAkatuki/VanillaSort/wiki/SpikeInterface) tutorial. Each selected four-channel neighborhood is processed across the full segment. Reserve host RAM for filtering, normalization, and event storage; see [Runtime and performance](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Performance).

For an offline machine, prepare the environment and weights on a connected machine with the same platform, then follow [Models and offline use](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Models). For editable source installation, see [Development](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Development).

## Common setup adjustments

| Situation | Action |
| --- | --- |
| Shell cannot find `vanillasort` | Activate the environment, or run `python -m vanillasort --help`. |
| CUDA availability prints `False` | Install the CUDA wheel matching the driver, or select `--device cpu`. |
| Model download fails | Run `vanillasort --verify-only` with network access, then reuse that cache. |
| Output directory contains results | Choose a new run directory. |
| Short recording has fewer events than K | Choose a smaller `components` value, with K ≥ 2. |
