# 四阶 ΣΔ ADC｜正弦输入与阶梯重建

[下载工程](https://github.com/AsuZSH/DS-IC-Delivery/releases/download/v2026.12.25-3/SDADC-HR.zip) · [对标表](benchmark.csv) · [逐码数据](words.csv) · [返回首页](../README.md)

**每个正弦周期更新 1,024 次。** 在 125 Hz 正弦跟踪仿真中，行为模型以 128 kSPS 输出采样值。蓝线是对齐延迟后的输入，红线是按输出码重建的理想 DAC 阶梯。放大过零点可以看到步长，放大峰顶可以看清相邻码的变化。

![输入与重建波形](tracking.svg)

单音行为仿真 SNDR 为 **108.62 dB**。晶体管启动首周期两轨功率约 **21.27 mW**。两项采用不同工作台。

## GitHub 下载包复跑

正弦跟踪的 **1,033 个有效输出码**与随包数据逐码一致。晶体管级启动首周期双轨功率 **21.271 mW**。两台均已独立重开波形。

## 打开顶层工作台

**所需软件**：Cadence Virtuoso、ADE Assembler（Maestro）、Spectre。工艺：TSMC CRN65LP v1.7a（站点的 `PDK_ROOT` 指向工艺根目录）。

1. 解压后进入 **`SDADC-HR/`**，即含 `cds.lib` 的目录。在这里打开终端，输入 `virtuoso &`。
2. 在 **Library Manager** 按下表依次选择库、测试台和 **maestro** 视图，双击打开。
3. 点击 **Run**。在 **Results** 查看本次仿真的数值，从 **Outputs** 选择波形绘图。

| 库 → 顶层工作台 → 视图 | 测试 | 运行结果 |
|---|---|---|
| SDAR4F → HR_FAST_TB → maestro | FAST_W4_C6 | 正弦跟踪（行为级）：叠加 aligned 和 ZOH_V，查看首次更新时刻 FirstMark_s 以及峰、谷电压 ZohPeak_V 和 ZohMin_V。 |
| SDAR4 → HR_TB → maestro | HR_CMOS | 芯片启动（晶体管级）：查看时钟峰值 MclkPeak_V、Kpeak_V 以及两路首周期功率 Pmain_W 和 Plow_W。 |

**芯片顶层**：`SDAR4 / SDADC_TOP / schematic`。查看测试台接线时，打开对应测试台的 `schematic` 视图。

构建时间：2026-12-25T02:17:03+08:00　·　对标表汇总多项仿真和计算，单次运行显示所选工作台的结果。
