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

### Slew Rate
<img width="1920" height="925" alt="slew rate" src="https://github.com/user-attachments/assets/1ec20c93-751b-4ccc-a4ca-4e809d2bda48" />

### Power dissipated

P = V(VDD) * I(V1) <br>
P = 2.5V * 0.346919mA <br>
P = 0.8672975mW

## Simulation Results comparison
| Simulation results |
| ---|
| Gain = 29dB |
| UGB = 1MHz |
| Slew rate = 1.04576 V/us|
| Phase margin = 80&deg;C |
| Power dissipated = 0.8672975mW |


## Observations
- The circuit demonstrates stable frequency behavior, with a phase margin well above the common 60° stability target.

- Frequency compensation improved stability and controlled the high-frequency response.

- Device dimensions, bias currents, and compensation capacitance can be tuned further to improve DC gain, bandwidth, and slew rate.

# Author

Surya Kiran\
GitHub: surya-kiran-0301

# License

This project is available for educational and learning purposes.

