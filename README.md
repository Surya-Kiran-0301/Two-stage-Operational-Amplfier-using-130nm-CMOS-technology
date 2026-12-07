# Two stage Operational Amplfier using 130nm CMOS technology

A two stage operational amplifier is designed and simulated using [130nm CMOS techonology](sky130_ptm_style.lib) in LTspice. 
The goal was to study analog IC design concepts including transistor biasing, open-loop gain, frequency response, unity-gain bandwidth, and phase margin.

## Specifications

|Parameters | Values |
| --- | --- |
| Gain | >50dB |
| Unity Gain Bandwidth | 5MHz |
| Slew rate | 10V/us |
| Phase Margin | >60&deg;C |
| Power dissipation | <=2mW |
| Load Capacitance | 10pf |

## Tools and Technology

- Simulator: LTspice

- Process design kit: SkyWater 130 nm PDK

## Architecture

The op-amp consists of:

- Differential input pair

- Active-load/current-mirror circuitry

- Second common-source gain stage

- Bias current source

- Compensation capacitor

- Output load

<img width="1920" height="955" alt="schematic" src="https://github.com/user-attachments/assets/3aa1f442-b1b5-45fe-8fed-ec00d5dc2092" /> <br>


