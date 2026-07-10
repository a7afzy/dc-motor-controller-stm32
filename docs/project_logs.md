# STM32 DC Motor Controller — Project Log

## Project aim

Design and test a PWM-controlled brushed DC motor controller using an STM32 NUCLEO-G474RE, an external MOSFET power stage, flyback protection, and measured verification.

Main goals:
- Generate PWM from STM32.
- Use MOSFET as a low-side switch.
- Drive a DC motor from an external bench supply.
- Verify each stage through measurements.
- Document design decisions, test results, and faults.

## Stage 1 — STM32 GPIO bring-up


Goal:
Confirm that the NUCLEO-G474RE board, STM32CubeIDE project, flashing process, GPIO output, and basic delay timing work.

Setup:
- Board: NUCLEO-G474RE
- IDE: STM32CubeIDE
- Output: onboard LED

Test:
The onboard LED was controlled using GPIO output and delay timing.

Result:
- LED turned on for 0.5 seconds.
- LED turned off for 2 seconds.
- Repeated blink pattern worked correctly.

Conclusion:
STM32CubeIDE project creation, flashing, GPIO output, and basic timing were verified.

## Stage 2 — Serial output test

Goal:
Confirm that the STM32 can send serial debug output to the PC.

Setup:
- Board: NUCLEO-G474RE
- Serial interface:
- PC terminal software:
- Baud rate:

Test:
The STM32 transmitted text to the PC terminal.

Result:
- Serial output was received successfully on the PC.

Conclusion:
Serial debugging is working and can be used later for duty cycle/state logging.

## Stage 3 — PWM gate signal test

Date: 22/06/2026

Goal:
Verify that the STM32 PWM output reaches the MOSFET gate correctly before connecting an external load.

Setup:
- PWM pin:
- Timer/channel:
- Gate resistor:
- Pulldown resistor:
- MOSFET:
- Measurement point: MOSFET gate-to-source voltage

Measurements:

| Duty cycle | Measured average gate voltage |
|---:|---:|
| 25% | 0.81 V |
| 50% | 1.628 V |
| 75% | 2.44 V |
| 100% | 3.25 V |

Expected behaviour:
Average gate voltage should approximately equal duty cycle × 3.25 V.

Conclusion:
PWM generation and gate signal delivery were verified. The measured values match the expected average PWM voltage.

## Stage 4 — MOSFET resistor/LED load test

Date: 24 June 2026

Goal:  
Verify that the STM32 PWM signal can switch an external LED/resistor load through the IRLB8721 MOSFET.

Circuit/setup:
- Board: NUCLEO-G474RE
- Main components: IRLB8721 MOSFET, LED, 220 Ω load resistor, 220 Ω gate resistor, 10 kΩ gate pulldown
- Supply: 5 V from bench PSU, current limit 0.2 A
- Key pin/peripheral: PB3 / TIM2_CH2 PWM
- Important wiring note: STM32 GND, PSU negative, MOSFET source, and the bottom of the 10 kΩ pulldown are connected to the same common ground.

Circuit diagram:

```text
       +5 V from PSU
            │
            │
         LED anode
            │
         LED cathode
            │
       220 Ω load resistor
            │
            │
       Drain — IRLB8721 — Source
                              │
                              │
PSU negative / common ground ─┴──────── STM32 GND
                              │
                              │
                          10 kΩ pulldown
                              │
PB3 PWM / TIM2_CH2 ─ 220 Ω ───┘
                         gate resistor
```

Expected result:
- 0% duty: LED off.
- Increasing duty cycle: LED becomes brighter.
- 100% duty: LED fully on.
- Gate PWM switches between approximately 0 V and 3.25 V.
- MOSFET remains cool.

Measurements / observations:

| Check | Result |
|---|---|
| PSU setting | 5 V, current limit 0.2 A |
| Common ground | STM32 GND connected to PSU negative |
| 0% duty | LED off |
| 75% duty | Gate PWM measured at approximately 0–3.25 V, around 9.9 kHz, LED bright |
| 100% duty | LED fully on |
| MOSFET temperature | Remained cool |
| Drain waveform | Drain switched opposite to gate waveform |

Evidence captured:
- Wiring photo: [Stage 4 Wiring](../photos/Stage%204%20Evidence/Stage%204%20Wiring.jpeg)
- Oscilloscope screenshot: [Stage 4 waveform](../photos/Stage%204%20Evidence/Stage%204%20waveform.png)
- Waveform CSV: [Stage 4 waveform CSV](../photos/Stage%204%20Evidence/Stage%204%20waveform.csv)
- PSU photo: [PSU photo](../photos/Stage%204%20Evidence/PSU%20photo.jpeg)

Problems found:

Before the common ground/reference was correctly understood, the circuit behaved unpredictably. The LED could turn on/off when measurement leads or the oscilloscope ground were connected.

Likely cause:  
STM32 GND and PSU negative were not initially being treated as the same reference node. Since the MOSFET is controlled by VGS, the STM32 PWM signal must share the same ground reference as the MOSFET source.

Fixes made:

STM32 GND was connected to PSU negative, making STM32 GND, PSU negative, MOSFET source, and the gate pulldown reference the same electrical node.

Conclusion:

Stage 4 passed. The STM32 PWM signal successfully drove the IRLB8721 gate, and the MOSFET switched the external LED/resistor load. The LED brightness changed with duty cycle, the gate waveform was approximately 0–3.25 V at around 9.9 kHz, and the MOSFET remained cool. This confirmed that the low-side MOSFET switching circuit works before moving to a motor load.

Next step:

Move to Stage 5: open-loop DC motor PWM test with a flyback diode and supply capacitor.

## Stage 5 — Open-loop DC motor PWM test

Date: 25/06/2026

Goal:  
Verify that the STM32 PWM signal can control a DC motor through the IRLB8721 MOSFET with flyback protection fitted.

Circuit/setup:
- Board: NUCLEO-G474RE
- Main components: IRLB8721 MOSFET, DC motor, 1N5822 flyback diode, 220 Ω gate resistor, 10 kΩ gate pulldown, bulk capacitor
- Supply: 5V PSU
- Current limit: 0.2A
- Key pin/peripheral: PC0 / configured timer PWM channel
- Important wiring note: STM32 GND, PSU negative, MOSFET source, and the bottom of the 10 kΩ pulldown are connected to the same common ground.

Circuit diagram:

```text
       +V from PSU
            │
            ├───────────────┐
            │               │
          Motor          1N5822 diode
            │        cathode/stripe ↑
            │        anode ↓
            ├───────────────┘
            │
       Drain — IRLB8721 — Source
                              │
                              │
PSU negative / common ground ─┴──────── STM32 GND
                              │
                              │
                          10 kΩ pulldown
                              │
PC0 PWM ─ 220 Ω ──────────────┘
        gate resistor

Bulk capacitor:
capacitor + → PSU +
capacitor - → PSU -
```

Expected result:
- 0% duty: motor off.
- Increasing duty cycle: motor speed increases.
- 100% duty: motor runs at maximum speed for the chosen supply voltage.
- Flyback diode protects the MOSFET from motor inductive kickback.
- MOSFET remains cool or only slightly warm.
- STM32 does not reset or behave unpredictably.

Measurements / observations:

| Check | What to record | Result |
|---|---|---|
| PSU setting | Supply voltage and current limit | 5 V, 0.2 A |
| 0% duty | Whether motor is fully off | Off |
| Low duty | Duty percentage and whether motor starts spinning | 25% duty, motor starts spinning |
| Medium duty | Duty percentage and whether motor speed clearly increases | 50% duty, clear increase in speed |
| 100% duty | Whether motor reaches maximum speed for chosen supply voltage | 100% duty, motor reaches maximum speed for 5 V supply|
| Gate waveform | PC0 gate signal voltage/frequency | Approximately 0–3.32 V PWM at around 9.9 kHz |
| PSU current | Current shown on PSU during motor running | Approximately 0.01 A while running at 25% duty and 0.131A at 100% duty |
| MOSFET temperature | Cool, slightly warm, hot | Slightly warm |
| Drain waveform | Any obvious large spike/ringing when PWM switches | Very small switching spike observed, peak below 5.68 V; no excessive drain spike seen|
| STM32 behaviour | Whether board stays stable or resets/glitches | Stable, no resets or glitches |

### Stage 5 wiring

![Stage 5 wiring](../photos/Stage%205%20Evidence/Stage%205%20Wiring.jpeg)

### Motor waveform at 100% duty

![Motor waveform at 100% duty](../photos/Stage%205%20Evidence/Motor%20Waveform%20100%25%20duty.png)

### PSU setup

![DC PSU](../photos/Stage%205%20Evidence/DC%20PSU.jpeg)

Problems found:

No major faults were found. A very small switching spike was observed on the drain waveform, but the peak remained below approximately 5.68 V, which is well below the IRLB8721 VDS limit of 30 V.

Fixes made:

Flyback diode and bulk capacitor were fitted before testing the motor. The common ground connection from Stage 4 was maintained.

Conclusion:

Stage 5 passed. The STM32 PWM signal on PC0 successfully controlled the DC motor through the IRLB8721 MOSFET. Increasing duty cycle increased motor speed, the STM32 remained stable, and the drain switching spike remained small with the flyback diode fitted. The MOSFET became only slightly warm during testing.

Next step:

Move to improving the control method, such as serial/button/potentiometer duty control, before later adding RPM sensing.   

## Stage 6 — UART-controlled PWM duty cycle

Date: 26/06/2026

Goal:  
Verify that the STM32 can receive duty-cycle commands over UART and use them to adjust the motor PWM duty cycle without reflashing the firmware.

Circuit/setup:
- Board: NUCLEO-G474RE
- Motor circuit: same low-side IRLB8721 MOSFET circuit from Stage 5
- Main components: DC motor, IRLB8721 MOSFET, 1N5822 flyback diode, 220 Ω gate resistor, 10 kΩ gate pulldown, bulk capacitor, 100 nF ceramic capacitor
- Supply: 5V
- Current limit: about 0.5 A initially, motor stall current measured at 0.436 A, but then moved back to 0.3A
- PWM pin/peripheral: PC0 / configured timer PWM channel
- UART interface: USART 2
- Terminal software: Terra Term  
- Baud rate: 115200
- Important wiring note: STM32 GND, PSU negative, MOSFET source, and the gate pulldown reference are connected to the same common ground.

Circuit diagram:

```text
Motor power circuit: same as Stage 5

       +V from PSU
            │
            ├───────────────┐
            │               │
          Motor          1N5822 diode
            │        cathode/stripe ↑
            │        anode ↓
            ├───────────────┘
            │
       Drain — IRLB8721 — Source
                              │
                              │
PSU negative / common ground ─┴──────── STM32 GND
                              │
                              │
                          10 kΩ pulldown
                              │
PC0 PWM ─ 220 Ω ──────────────┘
        gate resistor

UART control:
PC terminal → USB/ST-LINK VCP → STM32 UART → PWM duty update

Capacitors:
bulk capacitor + → PSU +
bulk capacitor - → PSU -
100 nF ceramic across PSU + and PSU -
```

Expected result:
- Sending `0` sets motor duty cycle to 0% and turns the motor off.
- Sending `25` sets duty cycle to 25%.
- Sending `50` sets duty cycle to 50%.
- Sending `75` sets duty cycle to 75%.
- Sending `100` sets duty cycle to 100%.
- STM32 prints confirmation after receiving a valid command.
- Invalid commands are ignored or handled safely.
- Motor speed changes without needing to reflash the firmware.

Measurements / observations:

| Check | What to record | Result |
|---|---|---|
| PWM frequency | PWM frequency measured/used | 9.9kHz |
| Command `0` | Motor response and terminal reply | Motor Off|
| Command `25` | Motor response and terminal reply | Motor at 25% duty cycle |
| Command `50` | Motor response and terminal reply | Motor at 50% duty cycle |
| Command `75` | Motor response and terminal reply | Motor at 75% duty cycle  |
| Command `100` | Motor response and terminal reply | Motor working at full speed |
| Invalid input | Whether invalid command is safely rejected | Yes, invalid inputs safely dealt with |
| MOSFET temperature | Cool, slightly warm, hot | Cool |
| PSU current | Current at low and high duty | 25%: 0.008A running, 0.024A stall. 100%: 0.136A running, 0.436A stall|
| STM32 behaviour | Whether board stays stable or resets/glitches | Stable |


Evidence captured:
- Terminal screenshot: [Terminal photo](../photos/Stage%206%20Evidence/Terminal%20photo.png)
- Wiring photo: [Wiring Stage 6 Photo](../photos/Stage%206%20Evidence/Wiring%20Stage%206%20Photo.jpeg)
- Oscilloscope screenshot: [Motor waveform at 38% duty](../photos/Stage%206%20Evidence/Motor%20Waveform%2038%25%20duty.png)
- PSU photo: [PSU Photo](../photos/Stage%206%20Evidence/PSU%20Photo.jpeg)
- Git commit/reference:

### Stage 6 terminal output

![Terminal photo](../photos/Stage%206%20Evidence/Terminal%20photo.png)

### Stage 6 wiring

![Wiring Stage 6 Photo](../photos/Stage%206%20Evidence/Wiring%20Stage%206%20Photo.jpeg)

### Motor waveform at 38% duty

![Motor waveform at 38% duty](../photos/Stage%206%20Evidence/Motor%20Waveform%2038%25%20duty.png)

### PSU setup

![PSU Photo](../photos/Stage%206%20Evidence/PSU%20Photo.jpeg)

Problems found:

- UART receives ASCII characters, so typed numbers had to be converted from text to an integer.
- Tera Term sends Enter as \r and/or \n, which needed to be handled properly.
- Duty value had to be converted into the timer CCR value, not written directly as a raw percentage.

Fixes made:
- Added UART receive parsing for numeric input.
- Added buffer handling for multi-digit duty commands.
- Added duty limit from 0% to 100%.
- Added UART confirmation message after duty update.
- Updated PWM CCR based on received duty percentage.


Conclusion:

Stage 6 passed. The STM32 successfully received duty-cycle commands over USART2 and used them to update the PWM duty cycle on PC0 without reflashing the firmware. Commands from the terminal changed the motor speed as expected from 0% to 100% duty cycle. Invalid input was handled safely, the STM32 remained stable, and the MOSFET stayed cool during testing. This confirms that the motor controller can now be adjusted through a serial command interface.

Next step:

If Stage 6 passes, move to adding a more practical speed input method or feedback measurement, such as potentiometer control, button control, current sensing, or RPM sensing.

## Stage 7 — Encoder RPM measurement

Date: 07/07/2026  Completed: 10/07/2026

Goal:  
Verify that the STM32 can read quadrature encoder pulses from the DC motor and calculate motor speed in RPM while the motor is driven by PWM.

Circuit/setup:
- Board: NUCLEO-G474RE
- Motor: 6 V 300 RPM N20 DC gear motor with Hall quadrature encoder
- Motor driver: soldered perfboard version of the low-side IRLB8721 MOSFET driver from previous stages
- Main motor-driver components: IRLB8721 MOSFET, 220 Ω gate resistor, 10 kΩ gate pulldown, flyback diode, bulk capacitor, 100 nF ceramic capacitor
- Flyback diode: 1N5819 Schottky diode
- Previous diode note: earlier testing used a 1N5820 Schottky diode; the soldered perfboard version uses 1N5819
- Bulk capacitor: fitted across PSU + and PSU -
- Ceramic capacitor: 100 nF fitted across PSU + and PSU -
- Supply: 5–6 V from bench PSU
- Current limit: 0.5 A initial limit
- PWM pin/peripheral: PC0 / TIM1 PWM channel
- PWM frequency: approximately 9.9 kHz
- Encoder supply: PA5 GPIO output set HIGH, used as 3.3 V encoder VCC during this test
- Encoder outputs: digital quadrature Hall encoder outputs A and B
- Encoder A pin: PA0 / TIM2_CH1
- Encoder B pin: PA1 / TIM2_CH2
- Encoder VCC pin used during test: PA5 configured as GPIO output HIGH
- Encoder timer/peripheral: TIM2 configured in encoder mode, TI1 and TI2
- UART interface: USART2
- Terminal software: Tera Term
- Baud rate: 115200
- Important wiring note: STM32 GND, PSU negative, MOSFET source, motor encoder ground, and gate pulldown reference are connected to the same common ground.

Initial setup note:

Before Stage 7 testing, the low-side MOSFET motor driver circuit was moved from breadboard to soldered perfboard. The circuit still uses the same IRLB8721 MOSFET, gate resistor, gate pulldown, flyback diode, and supply capacitors, but with a more stable soldered power path. After moving to perfboard, the motor driver still switched correctly. The oscilloscope waveform appeared slightly noisier and required more careful triggering, likely due to layout and motor switching noise.

Circuit diagram:

```text
Motor power circuit: same low-side MOSFET driver as previous stages

       +V from PSU
            │
            ├───────────────┐
            │               │
          Motor          1N5819 diode
            │        cathode/stripe ↑
            │        anode ↓
            ├───────────────┘
            │
       Drain — IRLB8721 — Source
                              │
                              │
PSU negative / common ground ─┴──────── STM32 GND
                              │
                              │
                          10 kΩ pulldown
                              │
PC0 PWM ─ 220 Ω ──────────────┘
        gate resistor

Capacitors:
bulk capacitor + → PSU +
bulk capacitor - → PSU -
100 nF ceramic across PSU + and PSU -

Encoder wiring:
Encoder VCC → PA5 GPIO output HIGH, 3.3 V logic level
Encoder GND → common ground
Encoder A   → PA0 / TIM2_CH1
Encoder B   → PA1 / TIM2_CH2

UART output:
STM32 → USART2 → Tera Term → duty/RPM display
```

Expected result:
- Encoder A and B produce digital square-wave pulses when the motor rotates.
- Encoder A and B are phase-shifted by approximately 90°.
- STM32 TIM2 counts encoder pulses in hardware using encoder mode.
- RPM is calculated from encoder count change over a measured time window.
- RPM increases as PWM duty cycle increases.
- RPM returns close to 0 when the motor is stopped.
- UART accepts duty-cycle commands and prints the duty cycle/RPM display.

Initial encoder oscilloscope check:

Encoder A and Encoder B produced square-wave pulse signals when the motor shaft rotated. Encoder A was measured approximately 88° ahead of Encoder B, which is close to the expected 90° quadrature phase shift. This confirmed that the encoder outputs are working and suitable for speed/direction measurement using STM32 timer encoder mode.

TIM2 encoder configuration:

```text
TIM2 mode: Encoder mode TI1 and TI2
TIM2_CH1: PA0 / Encoder A
TIM2_CH2: PA1 / Encoder B
Prescaler: 0
Counter period: 4294967295
Counter mode: Up
IC1 polarity: Rising edge
IC2 polarity: Rising edge
IC1 filter: 0
IC2 filter: 0
```

TIM2 encoder mode was confirmed by checking the TIM2 SMCR register. The SMS field showed encoder mode active rather than normal internal-clock timer mode.

RPM calculation method:

```text
delta_count = current_count - previous_count

RPM = (delta_count / counts_per_rev) × (60000 / elapsed_time_ms)
```

The code uses actual elapsed time from `HAL_GetTick()` rather than assuming the sample interval is perfectly fixed. This reduces RPM error if UART processing or terminal output causes small timing variations.

Counts-per-revolution calibration:

The encoder counts per output shaft revolution were calibrated experimentally by rotating the gearbox output shaft multiple full revolutions and dividing the total encoder count by the number of revolutions.

Calibration readings:

| Test | Output shaft revolutions | Encoder counts | Counts/rev |
|---|---:|---:|---:|
| 1 | 10 | 14368 | 1436.8 |
| 2 | 10 | 14376 | 1437.6 |
| 3 | 11 | 15706 | 1427.8 |
| 4 | 10 | 14307 | 1430.7 |

Weighted average:

```text
Total counts = 58757
Total revolutions = 41

counts_per_rev = 58757 / 41 ≈ 1433
```

Final value used:

```text
counts_per_rev ≈ 1433 counts per gearbox output revolution
```

UART behaviour:

USART2 was used to enter PWM duty-cycle commands from Tera Term. The STM32 receives digits, stores them in a small command buffer, converts the completed command using `atoi()`, clamps the duty cycle between 0% and 100%, updates the PWM compare value, and prints a duty-cycle confirmation. The terminal also displays measured RPM.

Measurements / observations:

| Check | What to record | Result |
|---|---|---|
| Motor driver build | Breadboard or soldered driver | Soldered perfboard low-side MOSFET driver |
| Flyback diode | Diode used and orientation | 1N5819, cathode/stripe to PSU+/motor+, anode to MOSFET drain/motor- |
| Encoder supply | Voltage used for encoder VCC | 3.3 V |
| Encoder A/B waveform | Signal levels and phase shift | A and B produced square waves; A leads B by approximately 88° |
| PWM frequency | PWM frequency used | Approximately 9.9 kHz |
| Encoder timer | Timer configured for encoder mode | TIM2 encoder mode TI1 and TI2 |
| Encoder pins | STM32 pins used | PA0 / TIM2_CH1 and PA1 / TIM2_CH2 |
| Encoder VCC pin used during test | Encoder power connection | PA5 GPIO output HIGH |
| Sample time | Time window used for RPM calculation | 50 ms nominal interval, using actual elapsed time in ms |
| Counts per output revolution | Calibrated counts/rev | Approximately 1433 counts/rev |
| Duty 0% | Motor state and RPM reading | Motor stopped; terminal showed approximately 0 RPM |
| Duty 25% | RPM reading | Approximately 77 RPM |
| Duty 50% | RPM reading | Approximately 168 RPM |
| Duty 75% | RPM reading | Approximately 227 RPM |
| Duty 100% | RPM reading | Approximately 300–303 RPM; terminal evidence showed 301 RPM |
| UART input | Duty command entry | Commands such as 20 and 100 accepted through Tera Term |
| UART output | Whether duty/RPM prints correctly | Duty confirmation and RPM display worked |
| STM32 behaviour | Stable/reset/glitching | Firmware stable during successful final test |
| MOSFET temperature | Cool, slightly warm, hot | No overheating observed |

Evidence captured:
- Encoder A/B oscilloscope screenshot: `../photos/Stage 7 Evidence/Encoder waveform 100% duty.png`
- MCU/motor wiring photo: `../photos/Stage 7 Evidence/MCU motor wiring.jpeg`
- Perfboard wiring photo: `../photos/Stage 7 Evidence/Perfboard wiring.jpeg`
- STM32CubeMX pin configuration screenshot: `../photos/Stage 7 Evidence/Pin Config.png`
- Soldered perfboard photo: `../photos/Stage 7 Evidence/Soldering of perboard.jpeg`
- Terminal screenshot: `../photos/Stage 7 Evidence/Terminal.png`

### Encoder A/B oscilloscope check

![Encoder A/B waveform at 100% duty](../photos/Stage%207%20Evidence/Encoder%20waveform%20100%25%20duty.png)

Encoder A and B were observed on the oscilloscope. Both signals produced square-wave outputs, with Encoder A leading Encoder B by approximately 88°. This confirmed that the Hall encoder was producing valid quadrature signals.

### Perfboard motor driver

![Soldered perfboard motor driver](../photos/Stage%207%20Evidence/Soldering%20of%20perboard.jpeg)

![Perfboard wiring](../photos/Stage%207%20Evidence/Perfboard%20wiring.jpeg)

The motor driver was transferred from breadboard to perfboard before the encoder RPM test. The soldered driver continued to switch the motor correctly using the STM32 PWM signal.

### Stage 7 wiring

![MCU and motor wiring](../photos/Stage%207%20Evidence/MCU%20motor%20wiring.jpeg)

![STM32CubeMX Stage 7 pin configuration](../photos/Stage%207%20Evidence/Pin%20Config.png)

Encoder VCC was connected to PA5 configured as a GPIO output HIGH, encoder GND to common ground, Encoder A to PA0/TIM2_CH1, and Encoder B to PA1/TIM2_CH2. Motor power and encoder grounds were kept common with the STM32 ground.

### UART RPM output

![Tera Term duty-cycle and RPM output](../photos/Stage%207%20Evidence/Terminal.png)

Tera Term was used to enter duty-cycle commands and display measured RPM. The terminal evidence showed approximately 77 RPM at 25% duty, 168 RPM at 50% duty, 227 RPM at 75% duty, and 301 RPM at 100% duty. The measured maximum no-load speed was approximately 300–303 RPM, matching the motor’s rated 300 RPM specification closely.

Problems found:

1. UART receive initially blocked the main loop when `HAL_UART_Receive()` was used with `HAL_MAX_DELAY`. This meant encoder/RPM updates only occurred when typing into the terminal.

2. The UART receive code initially processed the same received character repeatedly because `ch` retained its previous value. This was fixed by using UART receive interrupt logic with a `uart_rx_ready` flag so each character was processed once.

3. The terminal display initially spammed new lines when RPM was printed repeatedly. ANSI escape codes were used to clear and rewrite the RPM line instead.

4. Tera Term command entry and the RPM display interfered with each other because the RPM display constantly rewrote the same line. This was improved by separating command input, duty confirmation, and RPM display behaviour.

5. STM32CubeIDE Live Expressions showed inconsistent/corrupted-looking values during debugging, including values that were impossible from the actual C assignment logic. The firmware was instead validated using the SFR/register view, UART output, and observed motor behaviour.

6. The counts per output shaft revolution were initially unknown. This was solved by manually calibrating the encoder count over multiple gearbox output shaft revolutions.

Fixes made:

- Changed UART receive from blocking receive to interrupt-based receive.
- Added a UART receive-ready flag so received characters are processed once.
- Used TIM2 hardware encoder mode rather than counting encoder pulses manually in software.
- Used `HAL_GetTick()` to calculate actual elapsed time for RPM calculation.
- Calibrated encoder counts per gearbox output revolution experimentally.
- Used approximately 1433 counts per output revolution in the RPM calculation.
- Confirmed TIM2 encoder mode through TIM2 SMCR/SMS register state.
- Used Tera Term/UART output and register checks instead of relying only on STM32CubeIDE Live Expressions.
- Verified that 100% duty produced approximately 300–303 RPM, matching the rated motor speed closely.

Conclusion:

Stage 7 passed. The STM32 successfully read quadrature encoder pulses from the N20 DC gear motor using TIM2 encoder mode. The encoder A/B signals were verified on the oscilloscope, with approximately 88° phase shift. The gearbox output shaft encoder count was calibrated experimentally at approximately 1433 counts per revolution. Using this value, the STM32 calculated motor speed in RPM from encoder count change over elapsed time. At 100% PWM duty cycle, the measured no-load speed was approximately 300–303 RPM, which closely matches the motor’s 300 RPM rating. UART duty-cycle control continued to work, and the terminal displayed duty-cycle confirmation and measured RPM. During this test, the encoder VCC was supplied from PA5 configured as a GPIO output HIGH; for a more robust final wiring arrangement, the encoder VCC can be moved to the STM32 3.3 V supply pin.

Next step:

Use the measured RPM value as feedback for closed-loop speed control. The next stage should compare target RPM against measured RPM and adjust PWM duty cycle automatically using a basic proportional or PI control algorithm.