# BioSense O16 与 ΣΔ ADC SDAR4 HR

[下载工程包、SHA-256 与离线报告](https://github.com/AsuZSH/AnalogLean-IC-Delivery/releases/tag/v2026.12.25-1) · 使用同名工程 ZIP，不要下载 GitHub 自动生成的 Source code。

| 工程及对标报告 | 构建时间（UTC+8） | 原生原理图 | 终端测试 |
|---|---|---:|---|
| [BioSense O16 · TI AFE4404](BioSense-O16/README.md) | 2026-12-25 01:05:21 | 37 | I²C 写入、采光首读、三灯单选满码 |
| [ΣΔ ADC · TI ADS127L01](SDADC-HR/README.md) | 2026-12-25 01:05:54 | 98 | 全晶体管启动与首周期、独立校准行为频谱 |

### 打开方法

在已配置授权的 Rocky9 环境，将工程 ZIP 解压到可写、无空格的 Linux 目录。进入包含 `verify.sh` 的目录：

```bash
bash verify.sh
```

终端逐项打印结果和 CSV 路径。在 3390 远程桌面的终端进入同一目录，使用 `bash open.sh` 在 Virtuoso 中打开测试台和芯片顶层。工程包提供原生 OA 原理图和独立命令行测试，不含 Maestro 历史、仿真原始波形、EDA 工具、许可证或 PDK。修改原理图后，应重新导出并核对网表。

### 对标范围

BioSense 的满码保护按仿真采样点判断，功耗有条件限制，强背景与发射噪声未达目标。ADC 的首周期功耗不是稳态功耗，行为频谱不代表全晶体管整机性能。详见两份对标报告与 [BioSense 表](BioSense-O16/benchmark.csv)、[ADC 表](SDADC-HR/benchmark.csv)。
