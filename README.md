# AnalogLean｜AI 辅助模拟与混合信号芯片设计

**让 AI 从商业芯片指标出发，完成电路设计，再用仿真检验设计取舍。** 两个项目覆盖 180 nm BCD 和 65 nm 低功耗工艺，共 135 张主工程原理图。

| 项目 | 设计重点 | 仿真结果 |
|---|---|---|
| [光学传感前端](BioSense-O16/README.md) · 对标 TI AFE4404 | 三路 LED 驱动、微弱光电流放大、背景光抵消 | 三路逐一驱动均达到 **99.725 mA**，距 100 mA 目标 **0.275%** |
| [四阶 ΣΔ 模数转换器](SDADC-HR/README.md) · 对标 TI ADS127L01 | 四阶环路、反馈电路、正弦跟踪 | 行为模型每秒输出 **12.8 万次**，独立单音仿真信噪失真比 **108.62 dB** |

## 如何读出微弱的光信号？

光电二极管的输出很小，背景光却可能使放大器饱和。接收前端用补偿电流抵消背景光的直流分量，再用 **8 档跨阻**选择放大倍数。在 500 kΩ、两倍增益下，约 **509 nA** 的光电流转换为 **0.500 V** 的输出。

设计中，AI 用数学模型分配电路的噪声和电流预算，再根据晶体管级仿真修正估算。例如，带载采样时某条电源支路的电流高于预估，重新计算后，100 SPS 下接收帧均电流估算为 **286.09 µA**，仍在 400 µA 项目预算内。

[查看 17 项对标结果和设计取舍](BioSense-O16/README.md) · [下载对标表](BioSense-O16/benchmark.csv)

## ADC 如何跟踪正弦输入？

向 ADC 行为模型输入 125 Hz 正弦波，再按理想 DAC 将输出码还原成阶梯波。蓝线是对齐延迟后的输入，红线是重建输出。**每周期更新 1,024 次**，过零处和峰顶的放大图展示了相邻码的变化。

![125 Hz 正弦输入和 DAC 重建波形](SDADC-HR/tracking.svg)

[查看逐码数据](SDADC-HR/words.csv) · [查看 ADC 对标结果](SDADC-HR/README.md)

## Cadence 工程

[光学传感前端](https://github.com/AsuZSH/DS-IC-Delivery/releases/download/v2026.12.25-3/BioSense-O16.zip) · [四阶 ΣΔ ADC](https://github.com/AsuZSH/DS-IC-Delivery/releases/download/v2026.12.25-3/SDADC-HR.zip) · [对标报告与工程下载](https://github.com/AsuZSH/DS-IC-Delivery/releases/tag/v2026.12.25-3)

解压后进入含 `cds.lib` 的工程根目录，打开终端输入 `virtuoso &`。在 Library Manager 中打开项目页列出的 **maestro** 工作台，点击 **Run**。

<details>
<summary>仿真范围</summary>

光学前端 37 张、ADC 98 张主工程原理图，新增测试台另计。LED 峰值取仿真保存点。ADC 晶体管级仿真覆盖启动和首周期；正弦跟踪和单音频谱来自两项独立行为仿真。

</details>
