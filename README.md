# Cheng Miao

Admitted to the **[MSc in Integrated Circuits & Microelectronics](https://www.ntu.edu.sg/admissions/graduate/programme/master-of-science-in-integrated-circuits-and-microelectronics)** at **Nanyang Technological University (NTU Singapore)** for the August 2027 intake.

Undergraduate in **Electronic and Information Engineering** at **Macau University of Science and Technology (MUST)**.

My main interests are **digital hardware design, semiconductor device characterisation, embedded and control systems, signal processing, and power electronics**. This profile highlights selected engineering projects and technical work.

## Featured Projects

### [MOSFET Characterisation and Parameter Extraction](https://github.com/chengmiao2005/MOSFET-Characterisation-MATLAB-ngspice)
**MATLAB · ngspice · Semiconductor Device Modelling · Parameter Extraction · Measurement-Error Analysis**

A reproducible simulation study linking synthetic readout-error analysis, MATLAB/ngspice model comparison, and extraction of threshold voltage, current-scale coefficient, and channel-length modulation. The workflow compares 1,078 simulated bias-point records and checks extracted parameters on 959 distinct held-out points. It also demonstrates why a fixed-drain transfer curve cannot separately identify the current-scale and channel-length-modulation parameters.

### [FPGA Breakout Game](https://github.com/chengmiao2005/FPGA-Breakout-Game)
**Verilog HDL · RTL Design · Finite-State Machines · VGA · Xilinx Vivado**

A modular Breakout-style digital system with separate control, ball-motion, collision, display, and VGA-timing logic, together with a simulation-oriented development-board wrapper.

### [Automatic Card Dealer](https://github.com/chengmiao2005/embedded-systems/tree/main/%E5%B5%8C%E5%85%A5%E5%BC%8F%E7%B3%BB%E7%BB%9F/final_project)
**Embedded C · TI TM4C123 · Code Composer Studio · SPI · DC Motor Control**

A rotating base aims the dispenser at each player, and a separate motor feeds cards from the tray. A four-button ST7735 menu offers Dou Dizhu, Texas Hold’em, and custom deals. The feed motor has been tested on the prototype with a 300 ms pulse; the firmware uses timed motion rather than sensing each card.

<a href="https://github.com/chengmiao2005/embedded-systems/tree/main/%E5%B5%8C%E5%85%A5%E5%BC%8F%E7%B3%BB%E7%BB%9F/final_project"><img src="https://raw.githubusercontent.com/chengmiao2005/embedded-systems/main/%E5%B5%8C%E5%85%A5%E5%BC%8F%E7%B3%BB%E7%BB%9F/final_project/docs/prototype.jpg" alt="Card dealer prototype with the LaunchPad, display and motorized tray" width="480"></a>

### [Embedded Systems Labs: TM4C123 and Wi-Fi Clock](https://github.com/chengmiao2005/embedded-systems)
**Embedded C · TI TM4C123 · Code Composer Studio · SPI/UART · ESP8266 · NTP**

Four progressive C projects on the TM4C123 LaunchPad, covering LED/button control, an ST7735 SPI display, an analog clock, and ESP-01S Wi-Fi time synchronization. The final lab uses the onboard SW1 button to request NTP time, updates the clock to Beijing time (UTC+8), and reports the request, parsed timestamps, and synchronization result over UART. The clock and synchronization workflow have been verified on hardware.

### [5G Uplink Waveform Comparison](https://github.com/chengmiao2005/5G-Uplink-DFTsOFDM-MATLAB)
**MATLAB · Digital Communications · CP-OFDM · DFT-s-OFDM · Waveform Simulation**

An undergraduate simulation project comparing waveform peaks, bit error rates and clipping distortion under matched bandwidth and modulation. Saved MATLAB runs show lower PAPR with DFT spreading, similar BER in linear AWGN, and higher BER in the chosen Rayleigh/ZF configuration. The repository includes runnable code, six result figures, raw simulation data and Chinese/English report drafts.

### [LPC Voice Changer in MATLAB](https://github.com/chengmiao2005/LPC-Voice-Changer-MATLAB)
**MATLAB · Digital Signal Processing · LPC · Speech Analysis/Synthesis**

A frame-based speech-processing project using LPC analysis, autocorrelation-based pitch-period estimation, modified excitation, and speech resynthesis.

### [Wireless Power Transfer Modeling](https://github.com/chengmiao2005/Wireless-Power-Transfer-MATLAB)
**MATLAB · Circuit Modeling · Complex Impedance · Parameter Sweeps**

A steady-state coupled-coil wireless-power model for compensation-parameter calculation, branch-current analysis, power/efficiency evaluation, and frequency/coupling studies.

### [Flywheel Energy Storage Modeling and Control](https://github.com/chengmiao2005/Flywheel-Energy-Storage-System-MATLAB)
**MATLAB · Simulink · Dynamic Modeling · Feedback Control · Energy Storage**

Five incremental MATLAB/Simulink motor–flywheel models and an [integrated train-load, converter and flywheel system](https://github.com/chengmiao2005/Flywheel-Energy-Storage-System-MATLAB/tree/main/integrated-system). Saved native results cover 11 MATLAB cases with 322 checks and one Simulink integration case with 67 checks. The repository includes reproducible energy-accounting verification, a technical report and laboratory-data analysis. Parameters remain provisional and hardware validation is pending.

A separate [rail storage dispatch study](https://github.com/chengmiao2005/Flywheel-Energy-Storage-System-MATLAB/tree/main/research/rail-dispatch) compares schedule-informed and voltage-feedback control using an aggregate storage model and matched terminal states. Its 100-scenario synthetic test finds a small mean increment of 0.0827 kWh (about 0.099%), documented in an unpublished working manuscript.

<a href="https://github.com/chengmiao2005/Flywheel-Energy-Storage-System-MATLAB#f7-mechanical-design"><img src="https://raw.githubusercontent.com/chengmiao2005/Flywheel-Energy-Storage-System-MATLAB/main/mechanical-design/f7-assembly-views.jpg" alt="F7 flywheel test bench in SolidWorks, with the side guards fitted on the left and removed on the right to show the flywheel, bearing housings and motor." width="480"></a>

### [Hengqin Enterprise Map and Data Preparation](https://github.com/chengmiao2005/Hengqin-Tax-Map-Visualization-System)
**HTML/CSS/JavaScript · Leaflet · Python · Excel Data Preparation · Web GIS**

A web-based enterprise map with search, record editing, visit logs, and geographic range management, accompanied by Python scripts for Excel import, coordinate matching, and data consistency checks. The public demonstration uses fictional enterprise data.

## Current Academic Work

- **Undergraduate Thesis (ongoing):** Flywheel Energy Storage System for Rail Transit Braking Energy Recovery. Work includes integrated DC motor–flywheel and converter simulation with synthetic railway demand, plus a separate aggregate dispatch study. Current evidence is simulation-based; measured parameters and hardware validation remain open.
- **Research Experience:** Wireless power transfer compensation networks and soft-switching techniques.

## Technical Stack

`Embedded C` · `Code Composer Studio` · `Verilog HDL` · `Xilinx Vivado` · `MATLAB/Simulink` · `ngspice` · `Python` · `Git` · `Keil MDK` · `HTML/CSS/JavaScript`

## Engineering Portfolio

A compact overview of selected projects is available in the [Engineering Portfolio](https://github.com/chengmiao2005/FPGA-Breakout-Game/blob/main/docs/PORTFOLIO.md).
