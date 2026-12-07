# Two stage Operational Amplfier using 130nm CMOS technology

A two stage operational amplifier is designed and simulated using 130nm CMOS techonology in LTspice. 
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

- Process design kit: [SkyWater 130 nm PDK](sky130_ptm_style.lib)

## Architecture

The op-amp consists of:

- Differential input pair

- Active-load/current-mirror circuitry

- Second common-source gain stage

- Bias current source

- Compensation capacitor

- Output load

<img width="1920" height="955" alt="schematic" src="https://github.com/user-attachments/assets/3aa1f442-b1b5-45fe-8fed-ec00d5dc2092" /> <br>

## Circuit Analysis

### AC analysis
<img width="1920" height="922" alt="ac analysis" src="https://github.com/user-attachments/assets/c4138a73-284d-4f8f-858a-a4dd06c523c3" />


### Transient Analysis
<img width="1920" height="922" alt="transient analysis" src="https://github.com/user-attachments/assets/80ee4169-8e8b-45f6-a022-868715f6f575" />

### DC operating point
<img width="1789" height="339" alt="dc operating point" src="https://github.com/user-attachments/assets/c0306d7d-c28c-437b-984b-3c82d8f2687e" />

## Simulation Results comparison
| Simulated results |
| ---|
| Gain = 29dB |
| UGB = 1MHz |
| Slew rate = |
| Phase margin = 80&deg;C |
| Power dissipation = |


## Future Improvements


