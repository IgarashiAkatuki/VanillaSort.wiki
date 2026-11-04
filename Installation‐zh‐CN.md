# 安装与部署

[English](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Installation) | **简体中文** · [Wiki 首页](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Home-zh-CN)

## 环境准备

VanillaSort 要求 Python 3.10+、PyTorch 2.7+。新环境可选择 Python 3.11 或 3.12。计算设备支持 CPU 和 NVIDIA CUDA；macOS 使用 CPU。

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
```

Windows PowerShell 使用 `.venv\Scripts\Activate.ps1` 激活环境。

## 安装 PyTorch

通过 [PyTorch 官方安装选择器](https://pytorch.org/get-started/locally/)选择与操作系统、GPU 驱动匹配的安装包。以下命令分别适用于 CPU 和 CUDA 12.8 环境：

| 平台 | 命令 |
| --- | --- |
| Linux / Windows CPU | `python -m pip install --upgrade "torch>=2.7" --index-url https://download.pytorch.org/whl/cpu` |
| Linux / Windows NVIDIA，CUDA 12.8 安装包 | `python -m pip install --upgrade "torch>=2.7" --index-url https://download.pytorch.org/whl/cu128` |
| macOS CPU | `python -m pip install --upgrade "torch>=2.7"` |

NVIDIA 驱动须支持所选 CUDA 安装包。`device="auto"` 在 CUDA 可用时选择 GPU，其余情况选择 CPU。

## 安装并运行

```bash
python -m pip install --upgrade "vanillasort>=0.2.2"
vanillasort --help
vanillasort --verify-only
vanillasort --self-test --device cpu --output output/self-test
```

`--verify-only` 下载两个预训练权重、核对 SHA-256，并建立模型缓存。两秒自检依次运行检测、编码、K=4 聚类和导出。完成后终端显示 `Done:`，输出目录包含 `events.npz` 与 `run.json`。每次运行使用新目录或空目录。

查看版本和设备：

```bash
python -c "import torch, vanillasort; print('VanillaSort', vanillasort.__version__); print('PyTorch', torch.__version__); print('CUDA', torch.cuda.is_available())"
```

## 工作站与 GPU 服务器部署

在目标机器建立环境，安装对应的 PyTorch 和 VanillaSort，再复制记录文件及通道坐标。Linux GPU 任务可以设置持久模型缓存：

```bash
export VANILLASORT_MODEL_CACHE="$PWD/model-cache"
vanillasort --verify-only
vanillasort --input recording.npz --components 22 --device cuda:0 --output output/session-01
```

CLI 接收四通道 NumPy 记录。较大探针按照 [Python API](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Python-API-zh-CN) 或 [SpikeInterface](https://github.com/IgarashiAkatuki/VanillaSort/wiki/SpikeInterface-zh-CN) 教程运行。每个选定的四通道邻域处理完整记录段，主机内存用于滤波、归一化和事件存储；详见[运行效率与性能](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Performance-zh-CN)。

离线机器可先在同平台联网机器准备环境与权重，再按[模型与离线使用](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Models-zh-CN)部署。可编辑源码安装见[开发与发布](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Development-zh-CN)。

## 常见配置调整

| 情况 | 操作 |
| --- | --- |
| 终端找不到 `vanillasort` | 激活环境，或运行 `python -m vanillasort --help`。 |
| CUDA 可用性显示 `False` | 安装与驱动匹配的 CUDA 版 PyTorch，或选择 `--device cpu`。 |
| 模型下载失败 | 联网运行 `vanillasort --verify-only`，随后复用缓存。 |
| 输出目录已有结果 | 为本次运行选择新目录。 |
| 短记录中的事件数少于 K | 调小 `components`，保持 K ≥ 2。 |
