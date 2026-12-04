# astable-multivibrator

# DESIGN AND TESTING OF MONOSTABLE MULTIVIBRATOR AND ASTABLE MULTIVIBRATOR USING NE555 TIMER

**EX.NO: 9**  
**DATE:**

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

## MODEL GRAPH:

<!-- Insert Astable Multivibrator Model Graph Here -->

## CIRCUIT DIAGRAM:
<img width="855" height="972" alt="image" src="https://github.com/user-attachments/assets/a32181b5-79c5-49ff-87df-c6319ad22192" />


### ASTABLE MULTIVIBRATOR:

<!-- Insert Astable Multivibrator Circuit Diagram Here -->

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

### ASTABLE MULTIVIBRATOR:

| Waveform | Amplitude (V) | TH (ms) | TL (ms) | Time Period (ms) | Frequency (Hz) |
|---|---|---|---|---|---|
| Output Waveform | | | | | |
| Capacitor Waveform | | | | | |

---

## MONOSTABLE MULTIVIBRATOR:

### THEORY:

A Monostable Multivibrator is a circuit that has one stable state and one quasi-stable state.

Under normal conditions, the output of the NE555 timer remains LOW, and the discharge transistor remains ON.

When a negative triggering pulse below 1/3 VCC is applied to pin 2, the internal flip-flop is set.

The output becomes HIGH, and the discharge transistor turns OFF.

The timing capacitor C starts charging towards VCC through the resistor RA.

When the capacitor voltage reaches 2/3 VCC, the upper comparator resets the internal flip-flop.

The output becomes LOW, and the discharge transistor turns ON, discharging the capacitor.

The circuit returns to its stable state and waits for the next triggering pulse.

### FORMULA:

The output pulse duration is given by,

$$T=1.1R_AC$$

Where,

- T = Output pulse duration in seconds
- RA = Timing resistance in ohms
- C = Timing capacitance in farads

## MODEL GRAPH:

<!-- Insert Monostable Multivibrator Model Graph Here -->

## CIRCUIT DIAGRAM:

### MONOSTABLE MULTIVIBRATOR:

<!-- Insert Monostable Multivibrator Circuit Diagram Here -->

## DESIGN:

Design a Monostable Multivibrator to generate an output pulse duration of 1 ms.

### Given:

- Pulse duration, T = 1 ms
- Capacitance, C = 0.1 µF

We know that,

$$T=1.1R_AC$$

$$R_A=\frac{T}{1.1C}$$

Substituting the given values,

$$R_A=\frac{1\times10^{-3}}{1.1\times0.1\times10^{-6}}$$

$$R_A=9.09k\Omega$$

### Designed Values:

| Parameter | Value |
|---|---|
| RA | 9.09 kΩ |
| C | 0.1 µF |
| Pulse Duration | 1 ms |

## PROCEDURE:

### MONOSTABLE MULTIVIBRATOR:

1. Calculate the values of RA and C using the design formula.
2. Connect the circuit as shown in the circuit diagram.
3. Apply the required DC supply voltage to the NE555 timer IC.
4. Apply negative-going triggering pulses to pin 2 using a function generator.
5. Ensure that the trigger pulse duration is shorter than the designed output pulse duration.
6. Set the trigger repetition period greater than the output pulse duration.
7. Connect the DSO probe to the output terminal (pin 3).
8. Observe the input triggering pulse and output waveform.
9. Measure the output pulse duration.
10. Calculate the theoretical pulse duration using T = 1.1RAC.
11. Compare the theoretical and practical values.
12. Tabulate the observed readings.

## TABULATION:

### MONOSTABLE MULTIVIBRATOR:

| S.No | Resistance (kΩ) | Capacitance (µF) | Theoretical Pulse Duration (ms) | Practical Pulse Duration (ms) |
|---|---|---|---|---|
| 1 | 9.09 | 0.1 | 1 | |

## RESULT:

Thus, the Astable and Monostable Multivibrator circuits using the NE555 timer IC were designed. The output waveforms, frequency, duty cycle and pulse duration are to be verified experimentally.
