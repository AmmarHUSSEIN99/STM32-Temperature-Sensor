# STM32 Pt1000 Temperature-Sensor Front End

Design, simulation, and laboratory validation of an analog acquisition chain for a Pt1000 temperature sensor, followed by a PWM-based conversion stage interfaced with an STM32 Nucleo board.

## Project summary

This academic project was completed for the *Electronic Systems for Sensor Acquisition* course at Politecnico di Torino. The work covers the complete path from a resistive sensing element to a microcontroller-compatible signal:

1. Pt1000 resistance variation represents temperature.
2. An analog front end conditions and scales the sensor signal.
3. A Zener-based reference and comparator define the conversion threshold.
4. A sawtooth waveform and comparator implement PWM-based analog-to-digital conversion.
5. Trimming resistors are used to reduce offset and gain errors.
6. Simulated behaviour is compared with breadboard measurements.

## System architecture

```text
Temperature
    │
    ▼
 Pt1000 sensor
    │ resistance variation
    ▼
Analog conditioning stage
    │ scaled voltage
    ▼
Comparator + sawtooth reference
    │ duty-cycle encoded signal
    ▼
STM32 Nucleo acquisition
    │
    ▼
Digital temperature estimate
```

## Main engineering activities

- designed an op-amp signal-conditioning stage for the Pt1000 sensor;
- selected component values to map the expected sensor range to a usable voltage interval;
- implemented a Zener voltage reference and comparator stage;
- simulated the circuit in LTspice before physical implementation;
- assembled and tested the circuit on a breadboard;
- used a function generator and oscilloscope to inspect the relevant waveforms;
- introduced trimming resistors to compensate practical component tolerances;
- compared theoretical, simulated, and measured behaviour.

## Technologies and equipment

| Area | Tools and components |
|---|---|
| Embedded platform | STM32 Nucleo board |
| Sensor | Pt1000 RTD |
| Circuit design | Operational amplifiers, comparator, Zener reference |
| Simulation | LTspice |
| Laboratory validation | Breadboard, oscilloscope, function generator, multimeter |
| Conversion principle | PWM-based ADC using a sawtooth waveform and comparator |

## Why PWM-based conversion

Instead of relying only on a conventional ADC block, the project explores a conversion method in which the conditioned sensor voltage is compared with a periodic sawtooth waveform. The comparator output becomes a digital pulse train whose duty cycle depends on the input voltage. The microcontroller can then estimate the original analog value by measuring that duty cycle.

This approach demonstrates several important embedded-system concepts:

- conversion of an analog quantity into timing information;
- interaction between analog electronics and digital firmware;
- sensitivity to offsets, reference stability, and component tolerances;
- calibration through hardware trimming and experimental validation.

## Validation approach

The design was evaluated at three levels:

1. **Analytical design**: component values and expected transfer characteristics were calculated.
2. **Simulation**: LTspice was used to verify voltages, waveforms, and operating limits.
3. **Laboratory measurement**: the physical circuit was tested and compared with the predicted behaviour.

The full calculations, schematics, simulations, measurement tables, and discussion are available in the project report.

## Repository contents

- `TemperatureSensor_Report_PoliTo_Group13.pdf`: complete technical report containing the circuit analysis, formulas, schematics, LTspice simulations, experimental setup, measurements, and conclusions.
- `README.md`: concise technical overview for portfolio and project navigation.

## Skills demonstrated

- analog sensor-interface design;
- signal conditioning and scaling;
- comparator and reference-circuit design;
- mixed-signal system reasoning;
- LTspice simulation;
- laboratory instrumentation;
- error analysis and calibration;
- technical documentation and teamwork.

## Academic context

The project was developed as group laboratory work at Politecnico di Torino. The repository presents the system as an engineering portfolio project while the attached report preserves the full academic analysis and experimental evidence.
