# Model Architecture

## Overview

The study uses MATLAB/Simulink and Simscape Electrical models to compare conventional SCR rectification with SiC-based active rectification under the same ultra-low-voltage, high-current electrowinning operating conditions.

The repository contains two primary Simulink models:

- models/scr_rectifier_model.slx
- models/sic_rectifier_model.slx

The SCR model provides the conventional baseline. The SiC model contains the PWM-based active rectifier configurations used to investigate the effect of synchronization and closed-loop control.

## Industrial Operating Target

The simulation is based on the following target operating conditions:

| Parameter | Target |
|---|---:|
| AC supply | 415 V |
| DC voltage | 7 V |
| DC current | 6000 A |
| Nominal DC power | ≈42 kW |

## SCR Rectifier

The SCR model represents the conventional phase-controlled rectifier used as the baseline configuration.

The model is used to evaluate:

- DC voltage
- DC current
- DC output power
- AC-side current distortion
- DC ripple

The resulting THD provides the baseline against which the SiC configurations are evaluated.

## SiC Active Rectifier

The SiC model implements PWM-based active rectification.

Three control configurations are evaluated using the SiC model:

1. Unsynchronized open-loop control
2. Synchronized open-loop control
3. Synchronized closed-loop voltage control

This structure allows the contribution of synchronization and feedback regulation to be examined separately.

## Control Progression

The study follows a controlled progression:

```text
SiC PWM Rectifier
       │
       ├── Unsynchronized Open-Loop
       │
       ├── Synchronized Open-Loop
       │
       └── Synchronized Closed-Loop
