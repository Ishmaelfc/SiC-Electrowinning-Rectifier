# Simulation Results Summary

This summary presents the steady-state operating-point and power-quality results for the four rectifier configurations evaluated in the study.

## Operating-Point and Power-Quality Comparison

| Metric | SCR | SiC (unsync) | SiC (sync, OL) | SiC (closed-loop) |
|---|---:|---:|---:|---:|
| Vdc (V) | 3.7 | 14.0 | 17.2 | 6.79 |
| Idc (A) | 1350 | 680 | 374 | 5906 |
| Pdc (W) | ≈5,000 | ≈9,500 | ≈6,430 | ≈40,100 |
| THD (%) | 28.5 | 66.6 | 10.3 | 8.3 |
| DC Ripple (%) | 90.5 | 186.9 | ≈200 | – |

## Key Findings

### Unsynchronized SiC

The unsynchronized open-loop SiC configuration produced the highest AC-side current THD at 66.6%.

At the ultra-low-voltage operating point, antiparallel diode freewheeling dominates conduction and reduces the effective control authority of the PWM switching action.

### Synchronized Open-Loop SiC

Synchronizing the PWM carrier to the AC line reduced current THD from 66.6% to 10.3%.

This result was achieved without closed-loop voltage regulation. However, the configuration settled at 17.2 V and 374 A, which is far from the 7 V and 6000 A industrial target.

### Closed-Loop SiC

The synchronized closed-loop configuration achieved the lowest current THD of all four configurations at 8.3%.

It also converged close to the industrial target:

- DC voltage: 6.79 V, approximately 97% of the 7 V target
- DC current: 5906 A, approximately 98% of the 6000 A target
- DC power: approximately 40.1 kW
- Target power: 42 kW
- Achieved approximately 95.4% of nominal target power

## Interpretation

The results indicate that control strategy has a stronger influence on power quality than semiconductor technology alone in the simulated ultra-low-voltage, high-current operating regime.

Synchronization substantially reduces AC-side current distortion, while closed-loop voltage regulation enables the SiC rectifier to converge toward the required industrial operating point.

Because the four configurations settle at different operating points, the comparison is treated as an operating-point and power-quality study rather than a normalized efficiency comparison.

## Figures

Relevant simulation figures are available in the `figures/` directory, including:

- SCR and SiC circuit topologies
- DC voltage and current waveforms
- Harmonic spectra
- Closed-loop SiC results
- Cross-configuration comparison
