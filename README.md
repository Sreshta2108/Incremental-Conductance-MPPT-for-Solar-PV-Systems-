# Maximum Power Point Tracking (MPPT) using Incremental Conductance Algorithm

## 📘 Project Overview

This project implements a **Maximum Power Point Tracking (MPPT)** system using the **Incremental Conductance (IncCond) algorithm** in **MATLAB/Simulink**. A **DC-DC Boost Converter** is used to continuously extract the maximum available power from a photovoltaic (PV) array under varying environmental conditions.

The Incremental Conductance algorithm adjusts the duty cycle of the boost converter by comparing the incremental conductance and instantaneous conductance of the PV array, allowing the system to accurately track the Maximum Power Point (MPP).

---

## 🎯 Objectives

- Implement the Incremental Conductance MPPT algorithm.
- Design a DC-DC Boost Converter for PV applications.
- Maximize power extraction from the PV array.
- Analyze PV voltage, current, power, and DC bus voltage.
- Simulate the complete system using MATLAB/Simulink.

---

## ⚙️ System Components

- Photovoltaic (PV) Array
- Incremental Conductance (IncCond) MPPT Algorithm
- DC-DC Boost Converter
- PWM Generator
- IGBT Switch
- Inductor
- Diode
- Capacitors
- Resistive Load
- Voltage and Current Measurement Blocks
- MATLAB Function Block

---

## 🖥️ Software Used

- MATLAB
- Simulink
- Simscape Electrical

---

## 🔧 PV Array Configuration

| Parameter | Value |
|-----------|-------|
| PV Modules in Series | 4 |
| PV Modules in Parallel | 12 |
| Maximum Power (Each Module) | 213.15 W |
| Total Rated Power | ≈10.23 kW |
| Irradiance | 1000 W/m² |
| Temperature | 25°C |

---

## ⚡ Boost Converter Parameters

| Parameter | Value |
|-----------|-------|
| Inductor | 0.01 H |
| Output Capacitor | 0.002 F |
| Load Resistance | 40 Ω *(can be modified based on load requirement)* |

---

## 🧠 Incremental Conductance Algorithm

The Incremental Conductance algorithm determines the operating point using:

\[
\frac{dP}{dV}=0
\]

Since

\[
P = VI
\]

the MPP condition becomes

\[
\frac{dI}{dV}=-\frac{I}{V}
\]

Decision logic:

- **dI/dV = -I/V** → Operating at MPP
- **dI/dV > -I/V** → Left of MPP
- **dI/dV < -I/V** → Right of MPP

The duty cycle of the boost converter is continuously updated to track the maximum power point.

---

## 📈 Simulation Outputs

The simulation monitors:

- Irradiance
- PV Voltage
- PV Current
- PV Power
- DC Bus Voltage
- Load Current

---

## 📂 Project Structure

```
MPPT-Incremental-Conductance/
│
├── MPPT.slx
├── README.md
├── Images/
│   ├── Circuit_Diagram.png
│   ├── Simulation_Output.png
│   └── MPPT_Block.png
└── Results/
    └── Output_Waveforms.png
```

---

## 🖼️ Simulation Model

Add your Simulink model screenshot here.

```
Images/Circuit_Diagram.png
```

---

## 📊 Simulation Results

Include screenshots showing:

- Irradiance
- PV Voltage
- PV Current
- PV Power
- Bus Voltage
- Load Current

```
Images/Simulation_Output.png
```

---

## 🚀 Features

- Incremental Conductance MPPT
- Automatic Duty Cycle Adjustment
- Boost Converter Implementation
- MATLAB Function-Based Control
- Stable Maximum Power Tracking
- Real-Time Simulation
- Modular Simulink Design

---

## 📚 Applications

- Solar PV Systems
- Renewable Energy Systems
- DC Microgrids
- Battery Charging Systems
- Standalone Solar Power Systems
- Grid-Connected PV Systems

---

## 📖 References

1. MATLAB & Simulink Documentation
2. N. Femia et al., "Optimization of Perturb and Observe Maximum Power Point Tracking Method."
3. T. Esram and P. L. Chapman, "Comparison of Photovoltaic Array Maximum Power Point Tracking Techniques," IEEE Transactions on Energy Conversion.
4. Incremental Conductance MPPT Algorithm – IEEE Research Papers

---

## 👨‍💻 Author

**Rujula Nagabhyru**
B.Tech – Electrical and Electronics Engineering
National Institute of Technology Warangal

---
