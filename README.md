# Cheng Miao

**Power electronics · IC verification · Embedded systems** &nbsp; [中文项目导览](https://github.com/chengmiao2005/chengmiao2005/blob/main/README_CN.md)

I’ve been admitted to the [MSc in Integrated Circuits & Microelectronics](https://www.ntu.edu.sg/admissions/graduate/programme/master-of-science-in-integrated-circuits-and-microelectronics) at **Nanyang Technological University (NTU Singapore)** for August 2027. I’m completing my BSc in Electronic and Information Engineering at **Macau University of Science and Technology (MUST)**.

<a href="https://github.com/chengmiao2005/Flywheel-Energy-Storage-System-MATLAB#f7-mechanical-design"><img src="https://raw.githubusercontent.com/chengmiao2005/Flywheel-Energy-Storage-System-MATLAB/main/mechanical-design/f7-assembly-views.jpg" width="66%" alt="Two SolidWorks views of my 48 V flywheel test bench, with and without the side guards"></a> <a href="https://github.com/chengmiao2005/embedded-systems/tree/main/%E5%B5%8C%E5%85%A5%E5%BC%8F%E7%B3%BB%E7%BB%9F/final_project/docs/media"><img src="https://raw.githubusercontent.com/chengmiao2005/embedded-systems/main/%E5%B5%8C%E5%85%A5%E5%BC%8F%E7%B3%BB%E7%BB%9F/final_project/docs/prototype.jpg" width="31%" alt="My two-motor card dealer prototype with the TM4C123 LaunchPad, buttons and display"></a>

[Flywheel CAD](https://github.com/chengmiao2005/Flywheel-Energy-Storage-System-MATLAB#f7-mechanical-design) · [Bench videos](https://github.com/chengmiao2005/embedded-systems/tree/main/%E5%B5%8C%E5%85%A5%E5%BC%8F%E7%B3%BB%E7%BB%9F/final_project/docs/media) · [Power sequencer](https://chengmiao2005.github.io/PMIC-Power-Sequencer/#rise=7&good=3&limit=8&width=0) · [Telemetry replay](https://chengmiao2005.github.io/Power-Telemetry-Replay/#start=450&gap=20)

## Power conversion

**[Flywheel energy recovery for rail braking](https://github.com/chengmiao2005/Flywheel-Energy-Storage-System-MATLAB) · Final-year project**  
I designed the [48 V test bench in SolidWorks](https://github.com/chengmiao2005/Flywheel-Energy-Storage-System-MATLAB#f7-mechanical-design) and sent the drawings for fabrication. In our [one-second braking simulation](https://github.com/chengmiao2005/Flywheel-Energy-Storage-System-MATLAB/tree/main/bench-1s), the flywheel slowed from 1,780 to 1,451 rpm. The DC supply received **61.08 J**. Restoring speed took 1.75 seconds and drew **94.30 J**. We still need to measure both quantities on the bench.

<a href="https://github.com/chengmiao2005/Flywheel-Energy-Storage-System-MATLAB/tree/main/bench-1s"><img src="https://raw.githubusercontent.com/chengmiao2005/Flywheel-Energy-Storage-System-MATLAB/main/bench-1s/results/reserve.png" width="620" alt="MATLAB simulation of one second of flywheel braking, followed by a two-second hold and 1.75 seconds of recharging"></a>

In a [separate 90-second rail simulation](https://github.com/chengmiao2005/Flywheel-Energy-Storage-System-MATLAB/blob/main/integrated-system/docs/PROJECT_REPORT_CN.md), I counted the energy needed to restore 3,000 rpm. The controller reduced peak bus voltage from 68.71 to 67.05 V and cut energy drawn from the source by **1.46%** against bypass.

**[LM5175 converter losses](https://github.com/chengmiao2005/LM5175-Power-Loss-Analysis) · Python and MATLAB**  
I compared [TI’s published measurements](https://www.ti.com/lit/pdf/tiduci0#page=9) at eight loads with the output set to 5 V. At full load, raising the input from 8 V to 12 V cut efficiency by just 1.03 percentage points, but the board dissipated [0.28 W more](https://github.com/chengmiao2005/LM5175-Power-Loss-Analysis/blob/main/curves.svg).

## Verification experiments

| Project | What I checked |
| --- | --- |
| [Dual-rail power sequencer](https://github.com/chengmiao2005/PMIC-Power-Sequencer) | Rail B needs three consecutive high samples. If Power Good rises on cycle 7, the [8-cycle limit](https://chengmiao2005.github.io/PMIC-Power-Sequencer/#rise=7&good=3&limit=8&width=0) triggers a timeout. A [9-cycle limit](https://chengmiao2005.github.io/PMIC-Power-Sequencer/#rise=7&good=3&limit=9&width=0) allows startup. I checked all 3,600 demo settings against the SystemVerilog RTL. |
| [Power telemetry replay](https://github.com/chengmiao2005/Power-Telemetry-Replay) | Moving the same 20 ms gap from a [steady interval](https://chengmiao2005.github.io/Power-Telemetry-Replay/#start=100&gap=20) to a [load pulse](https://chengmiao2005.github.io/Power-Telemetry-Replay/#start=450&gap=20) made linear interpolation underestimate energy by **5.48%** in a synthetic trace. |
| [MOSFET parameter extraction](https://github.com/chengmiao2005/MOSFET-Characterisation-MATLAB-ngspice) | I compared MATLAB and ngspice sweeps. Across 400 simulated cases, two-point calibration cut threshold-voltage RMSE from **12.54 to 0.90 mV**. Absolute error [rose in 15 cases](https://github.com/chengmiao2005/MOSFET-Characterisation-MATLAB-ngspice/blob/main/docs/RESULTS.md). |

## Embedded hardware

**[Automatic card dealer](https://github.com/chengmiao2005/embedded-systems/tree/main/%E5%B5%8C%E5%85%A5%E5%BC%8F%E7%B3%BB%E7%BB%9F/final_project) · TM4C123 and C**  
The controller used to miss short button presses while the motors ran. I moved sampling into the SysTick interrupt. In the [empty-hopper test](https://github.com/chengmiao2005/embedded-systems/blob/main/%E5%B5%8C%E5%85%A5%E5%BC%8F%E7%B3%BB%E7%BB%9F/final_project/docs/media/pause-resume.mp4), the controller paused after cycle 3 and resumed to finish all nine. With cards loaded, the rollers can still miss a card or feed several at once.

**[Full portfolio](https://github.com/chengmiao2005/FPGA-Breakout-Game/blob/main/docs/PORTFOLIO.md)** · [FPGA & VGA](https://github.com/chengmiao2005/FPGA-Breakout-Game) · [Wi-Fi clock](https://github.com/chengmiao2005/embedded-systems/tree/main/%E5%B5%8C%E5%85%A5%E5%BC%8F%E7%B3%BB%E7%BB%9F/Lab4_Clock_WiFi) · [5G uplink](https://github.com/chengmiao2005/5G-Uplink-DFTsOFDM-MATLAB) · [Wireless power](https://github.com/chengmiao2005/Wireless-Power-Transfer-MATLAB) · [Speech](https://github.com/chengmiao2005/LPC-Voice-Changer-MATLAB) · [Web GIS](https://github.com/chengmiao2005/Hengqin-Tax-Map-Visualization-System)
