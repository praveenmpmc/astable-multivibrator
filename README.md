
# DESIGN AND SIMULATION OF ASTABLE MULTIVIBRATOR USING NE555 TIMER

## AIM:

To design and test Astable and Monostable Multivibrator circuits using the NE555 timer IC and verify their output waveforms.

## APPARATUS REQUIRED:

| S.No | Name of the Apparatus | Range / Specification | Quantity |
|---|---|---|---|
| 1 | Function Generator | 3 MHz | 1 |
| 2 | DSO | 30 MHz | 1 |
| 3 | Dual RPS | (0–30) V | 1 |
| 4 | Timer IC | NE555 | 1 |
| 5 | Breadboard | - | 1 |
| 6 | Resistors | As per design | As required |
| 7 | Capacitors | 0.01 µF, 0.1 µF | Each 2 |
| 8 | Diode | 1N4007 | 2 |
| 9 | Connecting wires and probes | As required | As required |

## THEORY:

### ASTABLE MULTIVIBRATOR

An Astable Multivibrator is a free-running oscillator that generates a continuous rectangular waveform without requiring an external triggering pulse.

When the power supply VCC is connected, the external timing capacitor C charges towards VCC through the resistors RA and RB with a time constant of (RA + RB)C.

During this charging period, the output at pin 3 remains HIGH, and the internal discharge transistor remains OFF.

When the capacitor voltage reaches 2/3 VCC, the upper comparator resets the internal flip-flop. Consequently, the output becomes LOW, and the discharge transistor turns ON.

The capacitor starts discharging towards ground through RB with a time constant of RBC.

When the capacitor voltage reaches 1/3 VCC, the lower comparator sets the internal flip-flop. The output becomes HIGH, and the discharge transistor turns OFF.

The capacitor again starts charging towards VCC.

Thus, the capacitor continuously charges and discharges between 1/3 VCC and 2/3 VCC, producing a periodic rectangular waveform at the output.

### FORMULAE:

Charging time:

$$T_H = 0.693(R_A+R_B)C$$

Discharging time:

$$T_L = 0.693R_BC$$

Total time period:

$$T = T_H+T_L$$

$$T = 0.693(R_A+2R_B)C$$

Frequency of oscillation:

$$f = \frac{1}{T}$$

$$f = \frac{1.44}{(R_A+2R_B)C}$$

HIGH-state duty cycle:

$$D_H = \frac{T_H}{T}\times100$$

$$D_H = \frac{R_A+R_B}{R_A+2R_B}\times100$$

LOW-state duty cycle:

$$D_L = \frac{R_B}{R_A+2R_B}\times100$$

## CIRCUIT DIAGRAM AND MODEL GRAPH:

<img width="855" height="972" alt="image" src="https://github.com/user-attachments/assets/a32181b5-79c5-49ff-87df-c6319ad22192" />

<img width="611" height="914" alt="image" src="https://github.com/user-attachments/assets/94d7e42b-9cd9-4c0f-ab2a-f2fb4a43fde2" />



## DESIGN:

Design an Astable Multivibrator operating at a frequency of 1 kHz with a LOW-state duty cycle of 25% using the NE555 timer IC.

### Given:

- Frequency, f = 1 kHz
- LOW-state duty cycle = 25%
- Capacitor, C = 0.1 µF

We know that,

$$D_L = \frac{R_B}{R_A+2R_B}\times100$$

Substituting the duty cycle,

$$25 = \frac{R_B}{R_A+2R_B}\times100$$

$$100R_B = 25(R_A+2R_B)$$

$$50R_B-25R_A=0$$

$$R_A=2R_B \quad ...(1)$$

The total time period is,

$$T=\frac{1}{f}$$

$$T=\frac{1}{1000}=1ms$$

We know that,

$$T=0.693(R_A+2R_B)C$$

Substituting the given values,

$$0.693(R_A+2R_B)(0.1\times10^{-6})=1\times10^{-3}$$

$$R_A+2R_B=14430 \quad ...(2)$$

Substituting equation (1) in equation (2),

$$2R_B+2R_B=14430$$

$$4R_B=14430$$

$$R_B=3.6k\Omega$$

Therefore,

$$R_A=7.2k\Omega$$

### Designed Values:

| Parameter | Value |
|---|---|
| RA | 7.2 kΩ |
| RB | 3.6 kΩ |
| C | 0.1 µF |
| Frequency | Approximately 1 kHz |
| HIGH Time | 0.75 ms |
| LOW Time | 0.25 ms |
| HIGH-state Duty Cycle | 75% |
| LOW-state Duty Cycle | 25% |

## PROCEDURE:

### ASTABLE MULTIVIBRATOR:

1. Calculate the values of RA, RB and C using the design formulae.
2. Connect the circuit as shown in the circuit diagram.
3. Apply the required DC supply voltage to the NE555 timer IC.
4. Connect the DSO probe to the output terminal (pin 3).
5. Observe the output waveform on the DSO.
6. Observe the capacitor charging and discharging waveform.
7. Measure the HIGH time (TH) and LOW time (TL).
8. Calculate the total time period and frequency.
9. Calculate the duty cycle of the output waveform.
10. Compare the theoretical and practical values.
11. Tabulate the observed readings.

## TABULATION:
<img width="1600" height="1166" alt="image" src="https://github.com/user-attachments/assets/0ab94d49-a25c-4ea3-bede-efdbb58a5f16" />


---
## PRACTICAL GRAPH :
<img width="1338" height="1600" alt="image" src="https://github.com/user-attachments/assets/0ed1a079-c059-411b-981c-7ee0f9b06f9b" />

---
## RESULT:
Thus the Astable  multivibrator is designed using 555 Timer.

Thus, the Astable and Monostable Multivibrator circuits using the NE555 timer IC were designed. The output waveforms, frequency, duty cycle and pulse duration are to be verified experimentally.
