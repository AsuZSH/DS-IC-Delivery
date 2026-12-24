# 光学传感前端｜从 LED 驱动到微弱光信号采集

对标 **TI AFE4404**，采用 TSMC 180 nm BCD 工艺。集成三路 LED 驱动、可调跨阻放大器、背景光抵消电路和 14 位模数转换器。

| 设计成果 | 仿真与工程数据 |
|---|---|
| 灯电流控制 | 三路逐一驱动均达到 99.73 mA，目标 100 mA |
| 光信号读取 | 14 位转换器完成带载采样，首个读数为 8981 |
| 微弱信号放大 | 8 档跨阻，约 10 kΩ 至 2 MΩ |
| 背景光抵消 | 补偿电流端点为 −10.11 µA 和 +10.31 µA |
| 设计交付 | 37 张主工程原理图，18 项商业对标数据 |

[下载工程](https://github.com/AsuZSH/DS-IC-Delivery/releases/download/v2026.12.25-1/BioSense-O16.zip) · [完整指标](benchmark.csv) · [返回项目首页](../README.md)

## 打开与运行

在已配置授权的 Rocky9 终端使用，依赖 Spectre、Virtuoso、Python 3、共享 EDA 锁和 T18BCD_G3_PDK_1P6M（含 tsmc18）。本机使用默认路径；异地须配置 PDK_ROOT 指向含 models/spectre/toplevel.scs 的根目录。包不含工艺库、工具或许可证。

```bash
unzip BioSense-O16.zip
cd BioSense-O16
bash verify.sh
bash open.sh
```

在 3390 桌面的终端运行最后一行，打开测试台和芯片顶层：BS1_V2 / bs_tb → bs_top。本包含 37 张原理图。使用可写、无空格的 Linux 本地路径。

verify.sh 顺序执行下列测试，终端输出指标和 CSV 位置。下表是版本对标基线，不是每次运行自动生成的全项测试结果。仿真使用包内冻结网表，修改图后须重新导出网表。

bash run.sh：复位和 I²C 写入。bash capture.sh：数字事件回放下的带载采光单读。bash led.sh：独立驱动满码与峰值。三者为分项测试，不能相加当作整机功耗。

构建时间：2026-12-25T01:05:21+08:00

<details>
<summary>工况、对标依据与验证范围</summary>

三灯单选满码在所测点满足 99.5–100 mA，正向电流总峰低于 100 mA。接收电流预算有条件满足。发射噪声和强背景接收未达目标，14 位原码与同帧多灯能力也不同于对标器件。

TSMC 18BCD Gen3 1P6M 1.4p4b；数字控制与 SAR 逻辑为行为模型。 原厂数据：[TI AFE4404 / SBAS689D](https://www.ti.com/lit/ds/symlink/afe4404.pdf)。项目压力点与原厂规格分列。

[完整技术对标表](benchmark.csv)

</details>
