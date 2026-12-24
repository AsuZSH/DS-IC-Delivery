# 光学传感前端｜从 LED 驱动到微弱光信号采集

对标 **TI AFE4404**，采用 TSMC 180 nm BCD 工艺。集成三路 LED 驱动、可调跨阻放大器、背景光抵消电路和 14 位模数转换器。

| 设计成果 | 仿真与工程数据 |
|---|---|
| 灯电流控制 | 三路逐一驱动均达到 99.73 mA，目标 100 mA |
| 光信号读取 | 14 位转换器完成带载采样，首个读数为 8981 |
| 微弱信号放大 | 8 档跨阻，约 10 kΩ 至 2 MΩ |
| 背景光抵消 | 补偿电流端点为 −10.11 µA 和 +10.31 µA |
| 设计交付 | 37 张主工程原理图，18 项商业对标数据 |

[下载工程](https://github.com/AsuZSH/DS-IC-Delivery/releases/download/v2026.12.25-2/BioSense-O16.zip) · [完整指标](benchmark.csv) · [返回项目首页](../README.md)

## 从解压目录开始

下载 BioSense-O16.zip，不要下载 Source code。解压到可写的 Linux 本地目录，路径用英文、数字、下划线或短横线，不带空格。进入 BioSense-O16/，看到 setup.sh 和 verify.sh 后，右键“在此处打开终端”。不要进入 oa/、sim/ 或库目录。

如果从 ZIP 所在目录的终端开始：

```bash
unzip BioSense-O16.zip
cd BioSense-O16
```

### 1　加载本站环境

先按本站方式加载已授权的 Cadence 工具和许可证。使用 Bash、GNU coreutils、Python 3.6+、Spectre。工作台还需 Virtuoso、ADE Maestro 与相应授权。交互界面使用当前图形会话，终端测试不需要远程桌面。工程不附带工艺、许可证或工具。

把下面示例换成本机工艺绝对路径。PDK_ROOT 下应同时有 tsmc18/ 和 models/spectre/toplevel.scs，不要直接指向 tsmc18/。若站点规定共享锁，运行前还须将 EDA_LOCK 导出为已有锁文件的绝对路径并提供 flock。每个新终端都要加载环境。

```bash
export PDK_ROOT="/path/to/T18BCD_G3_PDK_1P6M"
command -v spectre python3
ls -d "$PDK_ROOT/models/spectre/toplevel.scs" "$PDK_ROOT/tsmc18"
```

### 2　直接在终端运行并看指标

```bash
bash verify.sh
```

终端逐项打印结果，最后打印总表和路径。在 results/verify-时间戳-随机号/summary.csv 查看本次指标、单位及原始 CSV 的相对路径。分项日志在同目录。运行报错时按终端提示检查对应日志，未完成的运行不会生成总表。

可分开跑：bash run.sh 查看 400 kHz 主机写入、ACK 次数与 STOP；bash capture.sh 查看回放控制激励下带载 ADC 的首码和 EOC 裕量；bash led.sh 查看三灯逐一选择时的满码平台与采样峰值。三项不是同一整机连续帧，不能合计为整机功耗。

### 3　从工程根打开 Virtuoso

在同一终端执行。首次 setup 会生成当前站点的 cds.lib、绑定模型与激励，保存本地 Maestro 视图；成功后再启动。若换站点或移动目录，建议重新解压到空目录再执行，不要复制已初始化的库。

```bash
export CDS_Netlisting_Mode=Analog
bash setup.sh
# 看到初始化成功提示后执行下一行
virtuoso &
```

也可在已配置的图形终端用 bash open.sh 初始化并启动。若自动定位失败，设置 IC_ROOT 为含 share/cdssetup/dfII/cds.lib 的 IC 安装目录。打开 Library Manager，依次选择下面的库、测试台和 maestro 视图，双击打开。确认启用指定测试，点 Run，完成后在 Results 查看本次 history 的标量，选 Outputs 中的波形绘图。schematic 用于看接线，不是运行入口。

### 主机工作台：BS1_V2 → bs_host_tb → maestro → HOST_STOP

看 host_scl、host_sda、host_gate、ACK1_V 至 ACK5_V 和 STOP_us。此台经主机向芯片写停机命令，不会产生采光输出；采光及灯驱动使用第 2 步分项。

电路：BS1_V2 / bs_host_tb / schematic 为带主机激励的测试台；BS1_V2 / bs_top / schematic 为芯片顶层。原 bs_tb 是静态接线台。随包 37 张原理图，首次初始化另建主机台。

构建时间：2026-12-25T01:52:14+08:00

<details>
<summary>工况、对标依据与验证范围</summary>

首次初始化前可用 sha256sum -c SHA256SUMS 校验原包。初始化后原生工程会变化，不要再用原始全包清单判断修改后的工作台。

验证范围：在同一 Linux 站点更换路径测试，未覆盖其他发行版或软件版本。工作台以保存重开后的原生仿真验证，未手动点击图形窗口。

修改原理图后，请在 Maestro 重新生成网表并运行。verify.sh 用冻结输入独立复现，校验 CLI.sha256，不会读取刚改的原理图。完整对标表是版本基线，不是一次仿真跑完的全部指标。

三灯单选满码在所测点满足 99.5–100 mA，正向电流总峰低于 100 mA。接收电流预算有条件满足。发射噪声和强背景接收未达目标，14 位原码与同帧多灯能力也不同于对标器件。 参考档连续 16 读的均值误差超出半步要求。

TSMC 18BCD Gen3 1P6M 1.4p4b；控制逻辑采用行为模型。 原厂数据：[TI AFE4404 / SBAS689D](https://www.ti.com/lit/ds/symlink/afe4404.pdf)。

[完整技术对标表](benchmark.csv)

</details>
