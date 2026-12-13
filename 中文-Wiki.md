# 中文 Wiki

[English](https://github.com/IgarashiAkatuki/VanillaSort/wiki/English-Wiki) | **简体中文** · [Wiki 首页](https://github.com/IgarashiAkatuki/VanillaSort/wiki/%E4%B8%AD%E6%96%87-Wiki)

VanillaSort 0.3.0 新增可跟踪漂移的多通道完整引擎，保留原有的四通道局部流程。[发布说明](https://github.com/IgarashiAkatuki/VanillaSort/releases/tag/v0.3.0) · [PyPI](https://pypi.org/project/vanillasort/0.3.0/)

## 从这里开始

1. 按[安装与部署](https://github.com/IgarashiAkatuki/VanillaSort/wiki/%E5%AE%89%E8%A3%85%E4%B8%8E%E9%83%A8%E7%BD%B2)准备环境。比对多个单元需要安装 `pandas`，首次运行前可先校验预训练权重。
2. 四通道 NumPy 输入可用 [CLI](https://github.com/IgarashiAkatuki/VanillaSort/wiki/%E5%91%BD%E4%BB%A4%E8%A1%8C%E6%95%99%E7%A8%8B)。需要直接调参时看[Python API 使用教程](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Python-API-%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B)，希望用合成数据完整跑一次时看[SpikeInterface 调用教程](https://github.com/IgarashiAkatuki/VanillaSort/wiki/SpikeInterface-%E8%B0%83%E7%94%A8%E6%95%99%E7%A8%8B)。
3. **从 0.2.2 升级时**，先试 `vanillasort.sort(recording)`。恢复旧门控或合并参数前，先看[选择分选流程](https://github.com/IgarashiAkatuki/VanillaSort/wiki/%E5%88%86%E9%80%89%E6%B5%81%E7%A8%8B)。[引擎参数](https://github.com/IgarashiAkatuki/VanillaSort/wiki/%E5%BC%95%E6%93%8E%E5%8F%82%E6%95%B0)列出了推荐配置及全部 51 个命名选项。
4. 通过[输出与结果分析](https://github.com/IgarashiAkatuki/VanillaSort/wiki/%E8%BE%93%E5%87%BA%E4%B8%8E%E7%BB%93%E6%9E%9C%E5%88%86%E6%9E%90)确认本次实际运行的流程并重载结果。

## 文档目录

- [安装与部署](https://github.com/IgarashiAkatuki/VanillaSort/wiki/%E5%AE%89%E8%A3%85%E4%B8%8E%E9%83%A8%E7%BD%B2) — CPU/CUDA、环境配置、首次运行。
- [CLI 使用教程](https://github.com/IgarashiAkatuki/VanillaSort/wiki/%E5%91%BD%E4%BB%A4%E8%A1%8C%E6%95%99%E7%A8%8B) — NPZ/NPY 输入、分选、检测、选项。
- [Python API 使用教程](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Python-API-%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B) — 记录对象、探针坐标、自定义门控。
- [SpikeInterface 调用教程](https://github.com/IgarashiAkatuki/VanillaSort/wiki/SpikeInterface-%E8%B0%83%E7%94%A8%E6%95%99%E7%A8%8B) — run_sorter、参数、结果读取。
- [选择分选流程](https://github.com/IgarashiAkatuki/VanillaSort/wiki/%E5%88%86%E9%80%89%E6%B5%81%E7%A8%8B) — `auto`、`full`、`local`、升级与多段记录。
- [引擎参数](https://github.com/IgarashiAkatuki/VanillaSort/wiki/%E5%BC%95%E6%93%8E%E5%8F%82%E6%95%B0) — `engine_kwargs`、示例、默认值、CPU/CUDA 调参与残差搜索选项。
- [参数配置参考](https://github.com/IgarashiAkatuki/VanillaSort/wiki/%E5%8F%82%E6%95%B0%E9%85%8D%E7%BD%AE) — API 与包装器参数、几何门控、局部预设与固定 K 合并。
- [输出与结果分析](https://github.com/IgarashiAkatuki/VanillaSort/wiki/%E8%BE%93%E5%87%BA%E4%B8%8E%E7%BB%93%E6%9E%9C%E5%88%86%E6%9E%90) — 数组结构、运行元数据、重新加载。
- [模型与离线使用](https://github.com/IgarashiAkatuki/VanillaSort/wiki/%E6%A8%A1%E5%9E%8B%E4%B8%8E%E7%A6%BB%E7%BA%BF%E4%BD%BF%E7%94%A8) — 权重、缓存、本地模型。
- [架构与方法](https://github.com/IgarashiAkatuki/VanillaSort/wiki/%E6%9E%B6%E6%9E%84%E4%B8%8E%E6%96%B9%E6%B3%95) — 四阶段引擎、漂移、模板、评分与局部方法。
- [论文结果与图表](https://github.com/IgarashiAkatuki/VanillaSort/wiki/%E8%AE%BA%E6%96%87%E7%BB%93%E6%9E%9C%E4%B8%8E%E5%9B%BE%E8%A1%A8) — 三幅原图、检测、分选、消融实验。
- [运行效率与性能](https://github.com/IgarashiAkatuki/VanillaSort/wiki/%E8%BF%90%E8%A1%8C%E6%95%88%E7%8E%87%E4%B8%8E%E6%80%A7%E8%83%BD) — 0.3.0 基准测试、进度、内存和历史局部 CPU 数据。
- [开发与发布](https://github.com/IgarashiAkatuki/VanillaSort/wiki/%E5%BC%80%E5%8F%91%E4%B8%8E%E5%8F%91%E5%B8%83) — 源码结构、测试、软件包与 Wiki 发布。

## 项目入口

[代码仓库](https://github.com/IgarashiAkatuki/VanillaSort) · [PyPI](https://pypi.org/project/vanillasort/) · [预训练模型](https://huggingface.co/Kohaku2580/VanillaSort) · [论文](https://doi.org/10.64898/2026.09.18.752552) · [引用信息](https://github.com/IgarashiAkatuki/VanillaSort/blob/main/README.zh-CN.md#引用) · [AGPL-3.0 许可证](https://github.com/IgarashiAkatuki/VanillaSort/blob/main/LICENSE)
