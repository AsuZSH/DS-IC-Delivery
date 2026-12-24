# 高分辨率模数转换器｜从模拟环路到数字滤波器

对标 **TI ADS127L01**，采用 TSMC 65 nm 低功耗工艺。完成四阶 ΣΔ 环路、反馈电路、数字抽取滤波器和 24 位输出接口，主电路共 **266,237 个晶体管**。

| 设计成果 | 仿真与工程数据 |
|---|---|
| 数字电路优化 | 数字核心从 45.3 万个晶体管降至 26.4 万个，减少 41.7% |
| 波形跟踪 | 125 Hz 正弦行为仿真，每周期 1,024 次更新 |
| 信号质量 | 单音行为仿真信噪失真比 108.62 dB |
| 电路仿真 | 16.384 MHz 时钟，晶体管级启动首周期两轨约 21.28 mW |
| 设计交付 | 98 张主工程原理图，17 项商业对标数据 |

[下载工程](https://github.com/AsuZSH/DS-IC-Delivery/releases/download/v2026.12.25-1/SDADC-HR.zip) · [完整指标](benchmark.csv) · [返回项目首页](../README.md)

![正弦跟踪与码字](tracking.svg)

[查看全部逐码数据](words.csv)

## 打开与运行

在已配置授权的 Rocky9 终端使用，依赖 Spectre、Virtuoso、Python 3、NumPy、共享 EDA 锁和 CRN65LP v1.7a（含 tsmcN65）。本机使用默认路径；异地须配置 PDK_ROOT 指向含 models/spectre/toplevel.scs 的根目录。包不含工艺库、工具或许可证。

```bash
unzip SDADC-HR.zip
cd SDADC-HR
bash verify.sh
bash open.sh
```

在 3390 桌面的终端运行最后一行，打开测试台和芯片顶层：SDAR4 / HR_TB → SDADC_TOP。本包含 98 张原理图。使用可写、无空格的 Linux 本地路径。

verify.sh 顺序执行下列测试，终端输出指标和 CSV 位置。下表是版本对标基线，不是每次运行自动生成的全项测试结果。仿真使用包内冻结网表，修改图后须重新导出网表。

python3 -B model/spectrum.py：校准行为模型单音频谱和输出码。bash run.sh：全晶体管启动至 570 ns，测时序、电流及功率。两项独立；频谱不是这段瞬态的 FFT。

构建时间：2026-12-25T01:05:54+08:00

<details>
<summary>工况、对标依据与验证范围</summary>

128 kSPS 和 51.2 kHz 来自数字链。全晶体管仿真只覆盖启动与首周期，未产生有效帧。稳态功耗、短接噪声与整机动态性能未验证，不能判作达到商业器件指标。

TSMC CRN65LP；模拟 2.5 V、数字 1.2 V、时钟 16.384 MHz。对标 HR / WB2 的电源与满量程不同。 原厂数据：[TI ADS127L01 / SBAS607B](https://www.ti.com/lit/ds/symlink/ads127l01.pdf)。项目压力点与原厂规格分列。

[完整技术对标表](benchmark.csv)

</details>
