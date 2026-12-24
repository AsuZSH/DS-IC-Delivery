# 四阶 ΣΔ ADC｜正弦输入与阶梯重建

[下载工程](https://github.com/AsuZSH/DS-IC-Delivery/releases/download/v2026.12.25-2/SDADC-HR.zip) · [对标表](benchmark.csv) · [逐码数据](words.csv) · [返回首页](../README.md)

**每个正弦周期更新 1,024 次。** 在 125 Hz 正弦跟踪仿真中，行为模型以 128 kSPS 输出采样值。蓝线是对齐延迟后的输入，红线是按输出码重建的理想 DAC 阶梯。放大过零点可以看到步长，放大峰顶可以看清相邻码的变化。

![输入与重建波形](tracking.svg)

单音行为仿真 SNDR 为 **108.62 dB**。晶体管级启动首周期双轨功率约 **21.27 mW**。两项采用不同工作台。


## 工程入口

软件：Cadence Virtuoso、ADE Maestro、Spectre；工艺：TSMC CRN65LP。

- 顶层工作台：SDAR4 / HR_TB / maestro（启动）和 SDAR4F / HR_FAST_TB / maestro（正弦跟踪）
- 芯片顶层：SDAR4 / SDADC_TOP / schematic

构建时间：2026-12-25T01:46:56+08:00
