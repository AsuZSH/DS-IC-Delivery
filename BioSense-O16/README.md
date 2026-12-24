# BioSense O16｜光学传感前端

[下载工程](https://github.com/AsuZSH/DS-IC-Delivery/releases/download/v2026.12.25-3/BioSense-O16.zip) · [对标表](benchmark.csv) · [返回首页](../README.md)

**从驱动 LED 到读出微弱光电流。** 三路 LED 逐一驱动时，满码电流均为 **99.725 mA**。在 500 kΩ 跨阻、两倍增益下，约 **509 nA** 的光电流可转换为 **0.500 V** 的输出。

## 与 TI AFE4404 对比

[TI AFE4404 数据手册 · SBAS689D](https://www.ti.com/lit/ds/symlink/afe4404.pdf)　·　典型工艺，25 °C　·　✅ 所列项目通过　🟡 条件估算　❌ 低于参考值

| 指标 | TI AFE4404 / 项目目标 | BioSense O16 | 结果 |
| --- | --- | --- | --- |
| 模拟电路晶体管化 | 全部（项目） | 1040 MOS、306 无源 | ✅ |
| Virtuoso 原理图 | 完整（项目） | 37 页，回导核对通过 | ✅ |
| LED 通道 | 3（[TI 第 1 页](https://www.ti.com/lit/ds/symlink/afe4404.pdf#page=1)） | 3，单选 | ✅ |
| LED 控制分辨率 | 6 bit（[TI 第 7 页](https://www.ti.com/lit/ds/symlink/afe4404.pdf#page=7)） | 7 bit | ✅ |
| 满码电流 | 100 mA 档（[TI 第 7 页](https://www.ti.com/lit/ds/symlink/afe4404.pdf#page=7)）／项目 99.5–100 mA | 99.725 mA | ✅ |
| 瞬态峰值 | ≤100 mA（项目） | 99.788 mA，保存点 | ✅ |
| TIA 跨阻 | 10 kΩ–2 MΩ（[TI 第 7 页](https://www.ti.com/lit/ds/symlink/afe4404.pdf#page=7)） | 八档，最大偏差 2.663% | ✅ |
| 环境光抵消 | ±7 µA（[TI 第 7 页](https://www.ti.com/lit/ds/symlink/afe4404.pdf#page=7)） | +10.307 / −10.113 µA | ✅ |
| 输入电容 | 10–200 pF（[TI 第 7 页](https://www.ti.com/lit/ds/symlink/afe4404.pdf#page=7)） | 两端点均验证 | ✅ |
| 接收帧均电流 | 动态关断 300 µA（[TI 第 8 页](https://www.ti.com/lit/ds/symlink/afe4404.pdf#page=8)）／项目 ≤400 µA | 286.09 µA，估算 | 🟡 |
| 接收活动电流 | 外钟常开 620 µA（[TI 第 8 页](https://www.ti.com/lit/ds/symlink/afe4404.pdf#page=8)）／项目 ≤400 µA | 352.65 µA，估算 | 🟡 |
| 接收信噪比 | 100 dBFS（[TI 第 7 页](https://www.ti.com/lit/ds/symlink/afe4404.pdf#page=7)） | 99.21–100.47 dBFS，条件估算 | 🟡 |
| 噪声等效带宽 | 20 Hz（[TI 第 7、71 页](https://www.ti.com/lit/ds/symlink/afe4404.pdf#page=7)） | 20.000 Hz，滤波模型 | 🟡 |
| I²C | 400 kHz（[TI 第 7 页](https://www.ti.com/lit/ds/symlink/afe4404.pdf#page=7)） | 432/432 位正确，独立端口 | ✅ |
| 发射噪声 | 100 dBFS（[TI 第 7 页](https://www.ti.com/lit/ds/symlink/afe4404.pdf#page=7)） | 87.90 dB，静态谱 | ❌ |
| 强背景接收 | ≥96 dBFS（项目） | 90.01 dBFS，前端估算 | ❌ |
| ADC | 22 bit（[TI 第 19、30 页](https://www.ti.com/lit/ds/symlink/afe4404.pdf#page=19)） | 14 bit SAR，16 次平均 | 架构差异 |

## 这些差异会影响什么？

**发射噪声影响微小变化的分辨能力，不改变满码电流的测试结果。** 满码看电流能否稳定在 100 mA 附近；噪声看电流在平均值附近抖动多少。约 50 mA 时，静态噪声为 2.01 µA RMS，约占 50 mA 的 0.004%。这对展示三路驱动和满码控制影响很小，但测量微弱光强变化时需要计入。静态谱积分为 0.01–20 Hz，与 [TI 第 7 页](https://www.ti.com/lit/ds/symlink/afe4404.pdf#page=7)的发射信噪比并非同一测试。

**强背景下，抵消直流能避免饱和，但不能消除光子到达的随机波动。** 在 50 pF、低背景下，接收信噪比估算为 99.21–100.47 dBFS。换成 200 pF、5.32 µA 背景电流，单是背景散粒噪声就超过了项目的 96 dBFS 噪声预算。若降低跨阻并改成每秒采样 200 次、两次合并输出，模型估算可达 98.55 dBFS，代价是增加采样和照明次数。表中仍列原工况结果。

**ADC 的输出位数不等于有效精度。** 14 位 SAR 已完成连续 16 次带载转换，足以演示采样和读出。平均能降低不相关的随机噪声，不能消除系统偏差，也不会把 14 位变成 22 位。

<details>
<summary>测试条件和 TI 页码说明</summary>

- [第 1、7 页](https://www.ti.com/lit/ds/symlink/afe4404.pdf#page=7)：TI 的 100 mA 是扩展档量程。99.5–100 mA 平台和 ≤100 mA 峰值是项目要求。三路按单选测试，峰值取仿真保存点。
- [第 8 页](https://www.ti.com/lit/ds/symlink/afe4404.pdf#page=8)：TI 动态关断和外钟常开时的接收电流典型值分别为 300 和 620 µA。项目的 400 µA 为自定预算。表内电流基于 100 SPS、50 pF 带载分项估算，不含外部上拉，不是连续整帧实测。
- [第 7、71–72 页](https://www.ti.com/lit/ds/symlink/afe4404.pdf#page=71)：20 Hz 是噪声积分带宽。接收参考点用 500 kΩ、半量程输出、16 次转换；强背景为额外压力测试。
- [第 19、30 页](https://www.ti.com/lit/ds/symlink/afe4404.pdf#page=19)：TI 的 22 位是转换码宽，平均次数可设为 1–16 次。O16 参考点 16 次读数的均值偏差为 108.12 µV，半步目标为 66.71 µV。原理图数按主工程统计，另加的测试台不计入。
</details>
## GitHub 下载包复跑

三路 LED 脉冲中心均约 **99.717 mA**，单路保存点最高 **99.791 mA**。主机写入得到五次应答，STOP 出现在 **122.217 µs**。表中原分项仿真的稳态平台和正向总峰，与本次原生台的脉冲中心和各路最大值分开统计。

## 打开顶层工作台

**所需软件**：Cadence Virtuoso、ADE Assembler（Maestro）、Spectre。工艺：TSMC 18BCD Gen3 1P6M 1.4p4b（站点的 `PDK_ROOT` 指向工艺根目录）。

1. 解压后进入 **`BioSense-O16/`**，即含 `cds.lib` 的目录。在这里打开终端，输入 `virtuoso &`。
2. 在 **Library Manager** 按下表依次选择库、测试台和 **maestro** 视图，双击打开。
3. 点击 **Run**。在 **Results** 查看本次仿真的数值，从 **Outputs** 选择波形绘图。

| 库 → 顶层工作台 → 视图 | 测试 | 运行结果 |
|---|---|---|
| BS1_V2 → bs_led_tb → maestro | LED_FULL | 三路 LED 逐一满码驱动：查看电流波形、脉冲中心电流（MID_mA）及各路保存点峰值（PEAK_mA）。 |
| BS1_V2 → bs_host_tb → maestro | HOST_STOP | 芯片顶层：查看主机写入波形、五次应答电压 ACK1_V 至 ACK5_V（约 52 mV）和停止时刻 STOP_us（约 122.22 µs）。 |

**芯片顶层**：`BS1_V2 / bs_top / schematic`。查看测试台接线时，打开对应测试台的 `schematic` 视图。

构建时间：2026-12-25T02:22:43+08:00　·　对标表汇总多项仿真和计算，单次运行显示所选工作台的结果。
