# PV-Battery-Based DC Microgrid: Modelling and Control Study

## Overview

This project focuses on the modelling and analysis of a photovoltaic (PV)-battery-based microgrid using **MATLAB and Simulink**.

The study investigates the integration of renewable energy generation and battery energy storage, with particular attention to power balancing, load variations and system response.

It also explores different control and optimization techniques used in microgrids, including Modified and Adaptive Droop Control, Model Predictive Control (MPC), Virtual Inertia Control and Feedforward Neural Network (FFNN)-based Maximum Power Point Tracking (MPPT).

## Project Objectives

- Develop and analyse a PV-battery-based microgrid model using MATLAB/Simulink.
- Study the interaction between PV generation, battery storage and load demand.
- Analyse system behaviour under varying load conditions.
- Investigate battery charging and discharging responses.
- Study different control strategies for improving microgrid performance.
- Explore intelligent optimization techniques for renewable energy systems.

## Tools and Technologies

| Tool | Application |
|---|---|
| MATLAB | Numerical analysis and scripting |
| Simulink | Microgrid modelling and simulation |
| MATLAB/Simulink R2025b | Development environment |
| Feedforward Neural Network | MPPT approach studied in the research |

## System Description

The project considers a microgrid integrating photovoltaic generation and battery energy storage.

The PV system provides renewable electrical power, while the battery storage system supports power balancing when generation and load demand vary.

The model is studied under different load conditions to understand its dynamic response.

### Variable Load Conditions

The following variable-resistance sequence is considered:

| Load condition | Resistance |
|---|---:|
| Initial load | 320 Ω |
| Load increase | 160 Ω |
| Further load increase | 80 Ω |
| Load reduction | 160 Ω |

These changes are used to examine the system response under varying demand.

## Control Techniques Studied

The research investigates the following control approaches:

1. **Modified and Adaptive Droop Control:** Techniques for regulating power sharing and improving microgrid response.
2. **Model Predictive Control (MPC):** An optimization-based control approach that predicts system behaviour and determines control actions.
3. **Virtual Inertia Control:** An approach used to improve dynamic frequency response in inverter-based power systems.
4. **FFNN-Based MPPT:** A neural-network-based approach for estimating the maximum power point of photovoltaic systems.

*Note: The above techniques are discussed as part of the research study. Their inclusion here does not imply that every technique has been implemented and experimentally validated in the same Simulink model.*

## How to Run the Simulation

1. Install MATLAB with Simulink.
2. Clone or download this repository.
3. Open MATLAB.
4. Navigate to the `MATLAB_Model` directory.
5. Open `RMS_MICROGRIDGG.slx`.
6. Check the model dependencies and required toolboxes.
7. Run the simulation.
8. Observe the output waveforms using the available scopes.

**Note:** The model may require additional MATLAB scripts, initialization files or supporting dependencies. Ensure these are available before running the simulation.

## Simulation Analysis

The simulation study focuses on:

- PV power generation.
- Battery current and power response.
- DC bus voltage variation.
- Load response during resistance changes.
- Power balance between generation, storage and demand.

Simulation waveforms and observations are provided in the `Simulation_Results` directory.

## Future Scope

Possible improvements and extensions include:

- Improving power balancing between PV generation, battery storage and load demand.
- Enhancing DC bus voltage regulation.
- Optimizing battery charging and discharging control.
- Implementing and validating advanced control strategies.
- Comparing different control techniques under identical operating conditions.
- Improving system stability and transient response during load variations.

## Applications

The concepts explored in this project are relevant to:

- Renewable energy integration.
- Solar photovoltaic systems.
- Battery energy storage systems.
- DC microgrids.
- Distributed energy resources.
- Smart grid and power management applications.

## Author

**Kashyap Chaudhary**  
B.Tech – Electrical Engineering  
Nirma University, Ahmedabad, India

## Acknowledgement

This project was carried out as part of academic research in Electrical Engineering. The research builds upon previously published work in microgrid control, renewable energy integration and power management. The publications used are acknowledged in the research report.

## Disclaimer

This repository is intended for academic and educational purposes. The results presented are based on MATLAB/Simulink simulations and may vary depending on model parameters, solver settings and software versions. Simulation results should not be interpreted as validated hardware performance.

