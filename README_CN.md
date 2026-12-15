# Cheng Miao · 中文项目导览

**电源芯片应用与验证 · 嵌入式系统**　[English](https://github.com/chengmiao2005) · [英文作品集](https://github.com/chengmiao2005/FPGA-Breakout-Game/blob/main/docs/PORTFOLIO.md)

我在澳门科技大学读电子与信息工程，已获**新加坡南洋理工大学（NTU）[集成电路与微电子学硕士](https://www.ntu.edu.sg/admissions/graduate/programme/master-of-science-in-integrated-circuits-and-microelectronics)**录取，预计 2027 年 8 月入学。

<a href="https://github.com/chengmiao2005/Flywheel-Energy-Storage-System-MATLAB#f7-mechanical-design"><img src="https://raw.githubusercontent.com/chengmiao2005/Flywheel-Energy-Storage-System-MATLAB/main/mechanical-design/f7-assembly-views.jpg" width="66%" alt="48 V 飞轮试验台的 SolidWorks 装配图，分别展示防护罩和内部结构"></a> <a href="https://github.com/chengmiao2005/embedded-systems/tree/main/%E5%B5%8C%E5%85%A5%E5%BC%8F%E7%B3%BB%E7%BB%9F/final_project/docs/media"><img src="https://raw.githubusercontent.com/chengmiao2005/embedded-systems/main/%E5%B5%8C%E5%85%A5%E5%BC%8F%E7%B3%BB%E7%BB%9F/final_project/docs/prototype.jpg" width="31%" alt="接有 TM4C123 开发板、按键和液晶屏的双电机发牌机样机"></a>

[试验台设计](https://github.com/chengmiao2005/Flywheel-Energy-Storage-System-MATLAB#f7-mechanical-design) · [五段实机录像](https://github.com/chengmiao2005/embedded-systems/tree/main/%E5%B5%8C%E5%85%A5%E5%BC%8F%E7%B3%BB%E7%BB%9F/final_project/docs/media) · [上电时序演示](https://chengmiao2005.github.io/PMIC-Power-Sequencer/#rise=7&good=3&limit=8&width=0) · [遥测缺帧演示](https://chengmiao2005.github.io/Power-Telemetry-Replay/#start=450&gap=20)

## 电源转换与储能

### [轨道交通制动能量回收与飞轮储能](https://github.com/chengmiao2005/Flywheel-Energy-Storage-System-MATLAB) · 本科毕业设计

我用 SolidWorks 设计了 [48 V 飞轮试验台](https://github.com/chengmiao2005/Flywheel-Energy-Storage-System-MATLAB#f7-mechanical-design)，装配模型和图纸已送厂加工。在我们的[一秒回馈仿真](https://github.com/chengmiao2005/Flywheel-Energy-Storage-System-MATLAB/blob/main/bench-1s/README_CN.md)中，飞轮从 1780 降到 1451 转/分，主电源净收回 **61.08 J**。随后用 1.75 秒恢复转速，消耗 **94.30 J**。两项电量都还有待实测。

<a href="https://github.com/chengmiao2005/Flywheel-Energy-Storage-System-MATLAB/tree/main/bench-1s"><img src="https://raw.githubusercontent.com/chengmiao2005/Flywheel-Energy-Storage-System-MATLAB/main/bench-1s/results/reserve.png" width="620" alt="MATLAB 仿真曲线，从上到下依次为直流功率、飞轮转速和电机转矩。绿色为回馈，橙色为补速。"></a>

在另一组 [90 秒列车仿真](https://github.com/chengmiao2005/Flywheel-Energy-Storage-System-MATLAB/blob/main/integrated-system/docs/PROJECT_REPORT_CN.md)中，我用 MATLAB 和 Simulink 建立双向 DC/DC 变换器与飞轮电机模型。把恢复到 3000 转/分的用电也计入后，与旁路工况相比，母线电压峰值从 68.71 V 降到 67.05 V，电源供能减少 **1.46%**。

### [LM5175 升降压电源的效率与损耗](https://github.com/chengmiao2005/LM5175-Power-Loss-Analysis)

我从 [TI 原厂报告第 9–10 页](https://www.ti.com/lit/pdf/tiduci0#page=9)选取 5 V 输出下的 16 组实测数据，按负载电流配成 8 对，用 Python 和 MATLAB 分别核对功率平衡、效率和损耗。

| 负载 | 8 V 输入时的损耗 | 12 V 输入时的损耗 | 12 V 档多损耗的功率 |
| --- | ---: | ---: | ---: |
| 0.1 A 轻载 | 0.186 W | 0.352 W | 0.166 W |
| 约 5 A 满载 | 1.008 W | 1.288 W | 0.280 W |

满载时，两档输入的效率只差 1.03 个百分点，功率损耗相差 0.28 W，高于轻载时的 0.166 W。我把分析脚本、[损耗曲线](https://github.com/chengmiao2005/LM5175-Power-Loss-Analysis/blob/main/curves.svg)和后续台架复测方案放进了仓库。测量由 TI 完成，个人复测尚未进行。

## 可以动手试的验证案例

### [双路电源上电时序](https://github.com/chengmiao2005/PMIC-Power-Sequencer) · SystemVerilog / Python

B 路需要连续 3 拍采到有效的 Power Good 信号。第 7 拍才拉高，到第 8 拍只有两次有效采样，控制器会关断两路电源。将时限延长一拍，恰好满足启动条件。我用 Icarus Verilog 逐拍核对演示中的 3,600 种设置，并测试了电源失效与启动完成同时发生时的优先级。

[8 拍超时](https://chengmiao2005.github.io/PMIC-Power-Sequencer/#rise=7&good=3&limit=8&width=0) · [9 拍就绪](https://chengmiao2005.github.io/PMIC-Power-Sequencer/#rise=7&good=3&limit=9&width=0) · [RTL 源码](https://github.com/chengmiao2005/PMIC-Power-Sequencer/blob/main/rtl/pmic_sequencer.sv) · [故障注入记录](https://github.com/chengmiao2005/PMIC-Power-Sequencer/blob/main/docs/verification.md)

### [电源遥测缺帧与能量估算](https://github.com/chengmiao2005/Power-Telemetry-Replay) · MATLAB / Python

在一段 1 秒的合成记录中删去 20 ms 数据。缺口落在稳态时，线性插值恰好能还原总能量。移到负载脉冲上，估算值就从 12.696 J 降至 12.000 J，**低估 5.48%**。遇到无法可靠补齐的长缺口，程序保留缺测标记，并按给定功率范围计算能量上下界。

[稳态缺帧](https://chengmiao2005.github.io/Power-Telemetry-Replay/#start=100&gap=20) · [移到脉冲上](https://chengmiao2005.github.io/Power-Telemetry-Replay/#start=450&gap=20) · [计算方法与边界条件](https://github.com/chengmiao2005/Power-Telemetry-Replay/blob/main/docs/method.md)

### [MOSFET 阈值电压提取与两点校准](https://github.com/chengmiao2005/MOSFET-Characterisation-MATLAB-ngspice) · MATLAB / ngspice

每个偏置点都取 25 次读数的平均值。对比 400 组配对仿真，两点校准将阈值电压的均方根误差从 **12.54 mV 降至 0.90 mV**，但仍有 15 组绝对误差变大。我用 ngspice 复核了 MATLAB 模型的特性曲线。单看固定漏压下的转移曲线，无法分别确定电流系数和沟道长度调制系数，补做输出特性扫描后才把两者分开。[结果与误差分析](https://github.com/chengmiao2005/MOSFET-Characterisation-MATLAB-ngspice/blob/main/docs/RESULTS.md)

## 嵌入式硬件与调试

### [双电机自动发牌机](https://github.com/chengmiao2005/embedded-systems/tree/main/%E5%B5%8C%E5%85%A5%E5%BC%8F%E7%B3%BB%E7%BB%9F/final_project) · TM4C123 / C

电机转动时，主循环容易漏读短按。我把按键采样移到 SysTick 中断，缓存按键事件。[空仓录像](https://github.com/chengmiao2005/embedded-systems/blob/main/%E5%B5%8C%E5%85%A5%E5%BC%8F%E7%B3%BB%E7%BB%9F/final_project/docs/media/pause-resume.mp4)里，机器在第 3 次送牌动作后暂停，恢复后完成全部 9 次动作。换牌仓后，我又把转盘回中补偿从 16 ms 调至 26 ms。

计数器记录的是电机动作次数。装牌试验中仍出现过漏发和一次带出多张的情况，实际出牌数量需要单独核对。[按键处理代码](https://github.com/chengmiao2005/embedded-systems/blob/main/%E5%B5%8C%E5%85%A5%E5%BC%8F%E7%B3%BB%E7%BB%9F/final_project/bsp_keys.c) · [分项测试录像与时间戳](https://github.com/chengmiao2005/embedded-systems/tree/main/%E5%B5%8C%E5%85%A5%E5%BC%8F%E7%B3%BB%E7%BB%9F/final_project/docs/media)

## 其他项目

- [Wi-Fi 时钟](https://github.com/chengmiao2005/embedded-systems/tree/main/%E5%B5%8C%E5%85%A5%E5%BC%8F%E7%B3%BB%E7%BB%9F/Lab4_Clock_WiFi) · 在 TM4C123 开发板上验证 NTP 对时和 UART 串口输出。
- [FPGA 数字逻辑实验](https://github.com/chengmiao2005/FPGA-Labs) · [Verilog 打砖块](https://github.com/chengmiao2005/FPGA-Breakout-Game) · 从组合逻辑、状态机到 640 × 480 VGA 显示。
- [5G 上行波形对比](https://github.com/chengmiao2005/5G-Uplink-DFTsOFDM-MATLAB) · QPSK 仿真中，DFT 扩频把峰均比的第 99 百分位数从 9.90 dB 降至 6.98 dB，而在采用迫零均衡的瑞利多径仿真中，误码率反而升高。
- [无线电能传输](https://github.com/chengmiao2005/Wireless-Power-Transfer-MATLAB) · 扫描频率和耦合系数，比较负载功率与传输效率。
- [LPC 语音处理](https://github.com/chengmiao2005/LPC-Voice-Changer-MATLAB) · 从麦克风或 WAV 文件读取语音，估计基音周期并重合成。
- [横琴企业地图](https://github.com/chengmiao2005/Hengqin-Tax-Map-Visualization-System) · 用 Python 核对 Excel 导入结果，在 Leaflet 地图上查询和编辑记录。公开版使用虚构数据。
