# Installation and deployment

**English** | [简体中文](https://github.com/IgarashiAkatuki/VanillaSort/wiki/%E5%AE%89%E8%A3%85%E4%B8%8E%E9%83%A8%E7%BD%B2) · [Wiki home](https://github.com/IgarashiAkatuki/VanillaSort/wiki/English-Wiki)

## Environment

Use Python 3.11 or 3.12 for the commands below. VanillaSort 0.3.0 declares Python ≥3.10 and PyTorch ≥2.7, and the SpikeInterface 0.106.0 release used here requires Python ≥3.11. Supported devices are CPU and NVIDIA CUDA. Use CPU on macOS.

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

This guide uses VanillaSort 0.3.0 and SpikeInterface 0.106.0. Install `pandas` explicitly. In 0.3.0, comparing multiple units during structural cleanup can call a SpikeInterface function that imports it. VanillaSort installs Numba and tqdm as dependencies.

```bash
python -m pip install --upgrade "vanillasort==0.3.0" "spikeinterface==0.106.0" pandas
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

The four-channel CLI self-test checks the local workflow. To test the full engine with generated data, run the complete [SpikeInterface](https://github.com/IgarashiAkatuki/VanillaSort/wiki/SpikeInterface) example. For a real probe start with [Python API](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Python-API), then check [Choosing a pipeline](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Pipelines) and [Performance](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Performance) for routing and scratch-space requirements.

For an offline machine, prepare the environment and weights on a connected machine with the same platform, then follow [Models and offline use](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Models). For editable source installation, see [Development](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Development).

## Common setup adjustments

| Situation | Action |
| --- | --- |
| Shell cannot find `vanillasort` | Activate the environment, or run `python -m vanillasort --help`. |
| CUDA availability prints `False` | Install the CUDA wheel matching the driver, or select `--device cpu`. |
| Model download fails | Run `vanillasort --verify-only` with network access, then reuse that cache. |
| Output directory contains results | Choose a new run directory. |
| Too few events for K on the local path | Use a longer segment or lower `components` to at least 2. On full, `components` does not set the local fit size. |
| `No module named 'pandas'` | Run `python -m pip install pandas` in the sorting environment and choose a new output folder. |
| `This recording is not serializable` | Save the recording in binary format before passing it to `run_sorter`. See [SpikeInterface](https://github.com/IgarashiAkatuki/VanillaSort/wiki/SpikeInterface). |
