# Methodology

## Study Objective

This study evaluates the control-dependent performance of SiC active rectifiers in an ultra-low-voltage, high-current electrowinning application.

The simulation is based on the electrical operating conditions of an industrial electrowinning rectifier:

- AC input voltage: 415 V
- Target DC voltage: 7 V
- Target DC current: 6000 A
- Nominal DC power: approximately 42 kW

The objective is to determine whether SiC-based active rectification can achieve suitable power quality and target operating conditions in this unusual electrical regime.

## Rectifier Configurations

Four configurations are evaluated using a common simulation framework.

### Configuration 1: Conventional SCR Rectifier

A phase-controlled SCR rectifier is used as the conventional baseline.

This configuration provides a reference for comparing AC-side current distortion and DC operating behaviour.

### Configuration 2: Unsynchronized SiC PWM Rectifier

The second configuration replaces the SCR devices with SiC-based PWM switching devices.

The PWM carrier is not synchronized with the AC supply waveform and the converter operates under open-loop control.

### Configuration 3: Synchronized Open-Loop SiC Rectifier

The third configuration uses the same SiC PWM topology but synchronizes the switching carrier with the AC supply.

No closed-loop voltage regulation is applied.

This configuration isolates the effect of synchronization on converter performance.

### Configuration 4: Synchronized Closed-Loop SiC Rectifier

The fourth configuration combines:

- SiC PWM switching
- AC-line synchronization
- Closed-loop DC voltage regulation

This configuration evaluates whether coordinated control enables the converter to approach the industrial 7 V / 6000 A operating target.

## Performance Metrics

The configurations are compared using:

- DC output voltage
- DC output current
- DC output power
- AC-side current THD
- DC voltage ripple

The comparison focuses on steady-state operating point and power quality.

## Simulation Approach

The rectifier configurations are implemented in MATLAB/Simulink using Simscape Electrical components.

The models use a common circuit-level framework to reduce differences caused by topology changes and allow the effect of control strategy to be examined directly.

The simulation results are evaluated after the transient response has settled.

## Interpretation of Results

The configurations do not settle at identical operating points.

Therefore, direct efficiency comparison is not appropriate for this study.

Instead, the analysis evaluates:

1. How control synchronization affects AC-side current distortion.
2. How closed-loop regulation affects DC voltage and current tracking.
3. How closely each configuration approaches the industrial target operating point.
4. Whether SiC switching alone provides a meaningful performance advantage without appropriate control.

The results show that synchronization and closed-loop regulation are critical to achieving useful SiC rectifier operation in the ultra-low-voltage, high-current regime.
