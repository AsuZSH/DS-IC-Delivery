# 高分辨率模数转换器｜四阶 ΣΔ 环路与正弦跟踪

对标 **TI ADS127L01**，采用 TSMC 65 nm 低功耗工艺。完成四阶 ΣΔ 环路和反馈电路设计，分别验证晶体管级启动、正弦跟踪与单音频谱。

| 设计成果 | 仿真与工程数据 |
|---|---|
| 波形跟踪 | 125 Hz 正弦行为仿真，每周期 1,024 次更新 |
| 信号质量 | 单音行为仿真信噪失真比 108.62 dB |
| 电路仿真 | 16.384 MHz 时钟，晶体管级启动首周期两轨约 21.28 mW |
| 设计交付 | 98 张主工程原理图，17 项商业对标数据 |

[下载工程](https://github.com/AsuZSH/DS-IC-Delivery/releases/download/v2026.12.25-2/SDADC-HR.zip) · [完整指标](benchmark.csv) · [返回项目首页](../README.md)

![正弦跟踪与码字](tracking.svg)

[查看全部逐码数据](words.csv)

## 从解压目录开始

下载 SDADC-HR.zip，不要下载 Source code。解压到可写的 Linux 本地目录，路径用英文、数字、下划线或短横线，不带空格。进入 SDADC-HR/，看到 setup.sh 和 verify.sh 后，右键“在此处打开终端”。不要进入 oa/、sim/ 或库目录。

如果从 ZIP 所在目录的终端开始：

```bash
unzip SDADC-HR.zip
cd SDADC-HR
```

### 1　加载本站环境

先按本站方式加载已授权的 Cadence 工具和许可证。使用 Bash、GNU coreutils、Python 3.6+、Spectre；频谱脚本还需带 random.Generator 的 NumPy。工作台还需 Virtuoso、ADE Maestro 与相应授权。交互界面使用当前图形会话，终端测试不需要远程桌面。工程不附带工艺、许可证或工具。

把下面示例换成本机工艺绝对路径。PDK_ROOT 下应同时有 tsmcN65/ 和 models/spectre/toplevel.scs，不要直接指向 tsmcN65/。若站点规定共享锁，运行前还须将 EDA_LOCK 导出为已有锁文件的绝对路径并提供 flock。每个新终端都要加载环境。

```bash
export PDK_ROOT="/path/to/PDK_CRN65LP_v1.7a_Official_IC61_20120914"
command -v spectre python3
ls -d "$PDK_ROOT/models/spectre/toplevel.scs" "$PDK_ROOT/tsmcN65"
```

### 2　直接在终端运行并看指标

```bash
bash verify.sh
```

终端逐项打印结果，最后打印总表和路径。在 results/verify-时间戳-随机号/summary.csv 查看本次指标、单位及原始 CSV 的相对路径。分项日志在同目录。运行报错时按终端提示检查对应日志，未完成的运行不会生成总表。

无需安装工具即可打开根目录 tracking.svg 和 words.csv 查看参考图与读数。若要重新仿真，在已加载 Spectre 和 Python 的工程根执行下面这一行，不依赖工艺或 NumPy。

```bash
bash verify.sh --trace
```

用浏览器打开终端打印的 tracking.svg，逐码数据为 words.csv。完整 verify.sh 另跑 Python 校准行为频谱（3,968.75 Hz）和 bash run.sh 全晶体管启动（570 ns）。三个实验独立，不要对短窗或跟踪图套用频谱结果。

本次跟踪台输出约 3.9 GB 原始数据，重跑前预留足够磁盘空间。求解器报告过延迟缓冲警告，逐码检查通过。不同站点和版本请复核运行日志。

### 3　从工程根打开 Virtuoso

在同一终端执行。首次 setup 会生成当前站点的 cds.lib、绑定模型与激励，保存本地 Maestro 视图；成功后再启动。若换站点或移动目录，建议重新解压到空目录再执行，不要复制已初始化的库。

```bash
export CDS_Netlisting_Mode=Analog
bash setup.sh
# 看到初始化成功提示后执行下一行
virtuoso &
```

也可在已配置的图形终端用 bash open.sh 初始化并启动。请确认 cds_root virtuoso 能定位 IC 安装。打开 Library Manager，依次选择下面的库、测试台和 maestro 视图，双击打开。确认启用指定测试，点 Run，完成后在 Results 查看本次 history 的标量，选 Outputs 中的波形绘图。schematic 用于看接线，不是运行入口。

### 看正弦：SDAR4F → HR_FAST_TB → maestro → FAST_W4_C6

Run 后叠加 aligned 与 ZOH_V。VinDiff_V 为原始差分输入；mark 为更新标记，d23…d0 为有符号输出。Fin = 125 Hz、VinHalf = 0.5 V、tStopHR = 8.50 ms。约 0.433–8.433 ms 看一周，约 4.19–4.26 ms 看过零，2.19–2.26 ms 看峰顶。

这是行为仿真。图中以理想 DAC 重建波形，每 7.8125 µs 更新一次。

### 看晶体管：SDAR4 → HR_TB → maestro → HR_CMOS

看 mclk、Xdut/sa、Xdut/check、Xdut/Xdig/k 与 Pmain_W、Plow_W。此台仅看启动与首周期，不会出有效帧。SDAR4 / HR_TB / schematic 是测试台，Xdut 对应 SDAR4 / SDADC_TOP / schematic 芯片顶层。主库 98 张原理图，另有 1 张独立快速测试台。

原生台两轨首周期约 21.271 mW，冻结网表终端复跑约 21.279 mW。来自两次求解，均不是稳态功耗。

构建时间：2026-12-25T01:46:56+08:00

<details>
<summary>工况、对标依据与验证范围</summary>

首次初始化前可用 sha256sum -c SHA256SUMS 校验原包。初始化后原生工程会变化，不要再用原始全包清单判断修改后的工作台。

验证范围：在同一 Linux 站点更换路径测试，未覆盖其他发行版或软件版本。工作台以保存重开后的原生仿真验证，未手动点击图形窗口。本机内部无图形批处理曾在结果写出后异常退出，不随包提供该批处理入口。

修改原理图后，请在 Maestro 重新生成网表并运行。verify.sh 用冻结输入独立复现，校验 CLI.sha256，不会读取刚改的原理图。完整对标表是版本基线，不是一次仿真跑完的全部指标。

跟踪台输出速率为 128 kSPS，单音分析带宽为 51.2 kHz。全晶体管仿真只覆盖启动与首周期，未产生有效帧。稳态功耗、短接噪声与整机动态性能未验证，不能判作达到商业器件指标。

TSMC CRN65LP；双电源 2.5 V / 1.2 V、时钟 16.384 MHz。对标 HR / WB2 的电源与满量程不同。 原厂数据：[TI ADS127L01 / SBAS607B](https://www.ti.com/lit/ds/symlink/ads127l01.pdf)。

[完整技术对标表](benchmark.csv)

</details>
