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

![Encoder A and B at full duty](media/encoder.png)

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

## Stage 8 — Closed-loop RPM control using PI feedback
[Controller source](../STM32/DC%20Motor%20STM32/Core/Src/main.c#L202-L238) · [Test data](../data/stage-8.csv) · [Scope captures and photos](../photos/Stage%208%20Evidence)
Date: 25/08/2026
Completed: 25/08/2026

Goal:
Verify that the STM32 can use measured motor RPM from the quadrature encoder as feedback and automatically adjust PWM duty cycle to reach and maintain a user-selected target RPM.

Circuit/setup:

* Board: NUCLEO-G474RE
* Motor: 6 V 300 RPM N20 DC gear motor with Hall quadrature encoder
* Motor driver: soldered perfboard low-side IRLB8721 MOSFET driver
* Main motor-driver components: IRLB8721 MOSFET, 220 Ω gate resistor, 10 kΩ gate pulldown, 1N5819 flyback diode, bulk capacitor, 100 nF ceramic capacitor
* Supply: 6 V from bench PSU
* Current limit: 0.5 A
* PWM pin/peripheral: PC0 / TIM1_CH1
* TIM1 timer clock: 170 MHz
* TIM1 prescaler register: 1
* TIM1 counter clock: 85 MHz
* TIM1 auto-reload register: 9999
* PWM resolution: 10,000 timer counts per PWM period
* PWM duty resolution: approximately 0.01%
* Calculated PWM frequency: approximately 8.5 kHz
* Measured PWM frequency: 8.4998 kHz
* Encoder A pin: PA0 / TIM2_CH1
* Encoder B pin: PA1 / TIM2_CH2
* Encoder timer/peripheral: TIM2 encoder mode, TI1 and TI2
* Encoder supply: PA5 GPIO output driven HIGH at approximately 3.3 V
* Encoder ground: common ground
* Encoder counts per gearbox output revolution: approximately 1433.1 counts/rev
* UART interface: USART2
* Terminal software: Tera Term
* Baud rate: 115200
* Nominal RPM/control update interval: 50 ms
* Proportional gain: Kp = 7/25 = 0.28
* Integral gain: `Ki = 2` in the [committed controller](../STM32/DC%20Motor%20STM32/Core/Src/main.c#L216-L232). My original tuning notes listed 3. The test table does not identify the gain used in each run.
* MOSFET temperature during testing: cool
* Important wiring note: STM32 GND, PSU negative, MOSFET source, motor encoder ground, and gate pulldown reference are connected to the same common ground.

Initial setup/control note:

Stage 8 used the same motor driver and quadrature encoder hardware established during Stage 7.

The main firmware change was moving from direct PWM duty-cycle commands to closed-loop speed commands. The user now enters a target speed in RPM over USART2, while the STM32 automatically determines the PWM duty required to reach that speed using encoder feedback.

The controller was developed progressively.

The first version used fixed duty-cycle corrections of approximately ±0.3 percentage points depending on whether measured RPM was above or below the requested value. This confirmed that automatic closed-loop control worked, but the correction size was independent of the magnitude of the speed error.

Error-dependent control was then investigated. This led to separating the controller into proportional and integral components and implementing a PI controller.

TIM1 was also reconfigured to provide much finer PWM duty-cycle resolution. The previous approximately 100-count PWM range was increased to 10,000 counts.

Circuit diagram:

```text
Motor power circuit:

       +6 V from PSU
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
bulk capacitor across PSU + and PSU -
100 nF ceramic capacitor across PSU + and PSU -

Encoder wiring:

Encoder VCC → PA5 GPIO output HIGH (~3.3 V)
Encoder GND → common ground
Encoder A   → PA0 / TIM2_CH1
Encoder B   → PA1 / TIM2_CH2

UART:

STM32 USART2 → Tera Term
User enters target RPM

Closed-loop control:

Target RPM
    │
    ▼
Compare with measured RPM
    │
    ▼
RPM error
    │
    ├───────────────┐
    ▼               ▼
Proportional     Integral
response         response
    │               │
    └───────┬───────┘
            ▼
         PI output
            │
            ▼
        PWM duty
            │
            ▼
          Motor
            │
            ▼
     Quadrature encoder
            │
            └────────────→ measured RPM feedback
```

Expected result:

* User enters a target RPM over UART.
* STM32 measures actual motor RPM using TIM2 encoder feedback.
* STM32 calculates RPM error.
* Proportional control reacts immediately to the current error.
* Integral control accumulates persistent error over time.
* PWM duty automatically increases or decreases as required.
* Motor reaches and maintains the requested speed.
* Steady-state error remains very small.
* PWM duty remains limited between 0% and 100%.
* Motor remains stable without continuous oscillation.
* UART remains responsive to new target RPM commands.

PI control method:

Speed error:

```text
error = target_rpm - measured_RPM
```

Interpretation:

```text
Positive error → motor is running too slowly
Negative error → motor is running too quickly
Zero error     → measured speed matches target speed
```

Proportional term:

```text
prop = Kp × error

Kp = 7 / 25
Kp = 0.28
```

This gives:

```text
25 RPM error  → 7 duty percentage points
50 RPM error  → 14 duty percentage points
100 RPM error → 28 duty percentage points
```

The proportional term is recalculated during every controller update and therefore responds only to the current RPM error.

Integral term:

```text
integral = integral + error × elapsed_time_seconds × Ki
```

Integral gain:

```text
Ki = 2   (committed firmware)
```

The integral term stores the effect of persistent error over time.

Unlike the proportional term, the integral contribution retains its previous value. If the motor remains slightly below or above the requested speed, the integral term continues changing until sufficient control effort has accumulated to remove the remaining steady-state error.

Actual elapsed time is measured using `HAL_GetTick()` and converted from milliseconds to seconds.

PI output:

```text
duty = prop + integral
```

The proportional term provides immediate correction while the integral term provides the stored control effort required to maintain the desired speed.

At approximately zero RPM error:

```text
prop ≈ 0

integral remains stored

duty ≈ integral contribution required to maintain the target RPM
```

PWM duty is limited to the physical actuator range:

```text
0% ≤ duty ≤ 100%
```

The integral value is also limited when the output reaches its boundaries, providing basic protection against integral windup.

PWM timer configuration:

TIM1 was reconfigured to increase PWM duty-cycle resolution.

```text
TIM1 input clock = 170 MHz

Prescaler register = 1

Actual prescaler division:
PSC + 1 = 2

Counter clock:
170 MHz / 2 = 85 MHz

ARR = 9999

Counter states:
0 to 9999 = 10,000 timer ticks
```

Timer tick period:

```text
1 / 85 MHz ≈ 11.76 ns
```

PWM period:

```text
10,000 × 11.76 ns
≈ 117.6 µs
```

Calculated PWM frequency:

```text
85 MHz / 10,000
≈ 8.5 kHz
```

Measured PWM frequency:

```text
8.4998 kHz
```

The measured result therefore agrees closely with the calculated PWM frequency.

Duty-cycle conversion:

```text
TIM1->CCR1 = duty × 100
```

Examples:

```text
1.00% duty   → CCR1 ≈ 100
29.00% duty  → CCR1 ≈ 2900
50.00% duty  → CCR1 ≈ 5000
84.00% duty  → CCR1 ≈ 8400
100.00% duty → CCR1 = 10000
```

The 10,000-count range gives approximately 0.01% duty-cycle resolution.

RPM calculation method:

```text
delta_count = current_count - previous_count

RPM =
(delta_count / counts_per_rev)
×
(60000 / elapsed_time_ms)
```

Encoder calibration:

```text
counts_per_rev ≈ 1433.1 counts/output revolution
```

Nominal controller update interval:

```text
50 ms
```

The actual elapsed time is calculated using:

```text
HAL_GetTick() - last_time
```

The loop uses actual elapsed time for RPM and integral accumulation. While a UART command is partly typed, the firmware skips control updates and holds the last duty. It also waits 100 ms after a complete command. The 50 ms interval is nominal.

UART behaviour:

USART2 now receives requested motor speed rather than PWM duty.

Example:

```text
252
```

represents:

```text
Target RPM = 252
```

Target RPM is limited to:

```text
0–300 RPM
```

Tera Term displays the selected target RPM and continuously updated measured RPM while the PI controller operates.

Measurements / observations:

| Test | Target RPM | Measured steady RPM | Final duty % |   Steady-state error | Behaviour |
| ---- | ---------: | ------------------: | -----------: | -------------------: | --------- |
| 1    |          0 |               0 RPM |         0.0% |                0 RPM | Stable    |
| 2    |        100 |            ~100 RPM |        29.0% | approximately ±1 RPM | Stable    |
| 3    |        150 |            ~150 RPM |        42.1% | approximately ±1 RPM | Stable    |
| 4    |        200 |            ~200 RPM |        59.7% | approximately ±1 RPM | Stable    |
| 5    |        250 |            ~250 RPM |        84.0% | approximately ±1 RPM | Stable    |
| 6    |        300 |            ~300 RPM |       100.0% | approximately ±1 RPM | Stable    |

Additional observations:

* Measured RPM generally remained at the requested value.
* Small fluctuations of approximately ±1 RPM were observed.
* The motor would sometimes briefly display approximately 1 RPM below the target.
* Large target-speed changes produced a brief transient overshoot.
* The overshoot appeared to last about half a second. This was a bench observation, without a timestamped trace.
* No sustained oscillation was observed.
* The motor successfully reached 300 RPM.
* Reaching 300 RPM required approximately 100% PWM duty.
* MOSFET remained cool during testing.
* STM32 remained stable during testing.
* PWM waveform remained clean and stable.

Evidence captured:

* Stable closed-loop RPM screenshot: `Target RPM 252.png`
* Target-change screenshot: `From 252 to 100.png`
* PWM oscilloscope screenshot: `100 RPM Waveform.png`
* Stage 8 hardware/wiring photo: `Wiring Setup.jpg`
* [Stage 8 source snapshot](https://github.com/a7afzy/dc-motor-controller-stm32/commit/7c5336ddca7ea554097d3090ef1b60679e2e95eb) · [Six test points as CSV](../data/stage-8.csv)

### UART closed-loop control output

![Serial terminal showing a 252 RPM target and reading](../photos/Stage%208%20Evidence/Target%20RPM%20252.png)

The target RPM was set to 252 RPM.

The measured RPM settled at approximately 252 RPM, demonstrating that the PI controller could automatically determine the PWM duty required to maintain the requested speed.

### Stage 8 wiring

<img src="../photos/Stage%208%20Evidence/Wiring%20Setup.jpg" width="390" alt="Stage 8 bench with gearmotor, Nucleo and soldered driver">

The image shows the complete Stage 8 test setup including the NUCLEO-G474RE, soldered MOSFET motor-driver circuit, N20 gear motor, encoder wiring, and bench test connections.

The hardware remained fundamentally the same as Stage 7, with Stage 8 primarily introducing firmware and PWM timer changes.

### PWM waveform

![Switching waveform at the 100 RPM operating point](media/switching.png)

The oscilloscope waveform was captured while the motor was operating at a target speed of approximately 100 RPM.

At this operating point:

```text
Target RPM ≈ 100 RPM
PWM duty ≈ 29.0%
Measured PWM frequency = 8.4998 kHz
```

The measured frequency closely matches the theoretical approximately 8.5 kHz value calculated from the TIM1 configuration.

The capture confirms the switching frequency. Its amplitude is about 6 V, so I would need to confirm the probe location before using it to describe the 3.3 V gate signal.

### Controller response

![Serial terminal before and after changing the speed command](../photos/Stage%208%20Evidence/From%20252%20to%20100.png)

The target speed was changed from approximately 252 RPM to 100 RPM.

The controller automatically reduced PWM duty and brought the measured speed to approximately 100 RPM without requiring the user to manually select a new duty cycle.

A short transient overshoot can occur following larger target changes, but the motor settles quickly and maintains the requested speed to approximately ±1 RPM.

Problems found:

1. The initial Stage 8 controller changed PWM duty by fixed increments of approximately ±0.3 percentage points regardless of RPM error magnitude.

2. A first error-dependent calculation used:

```text
(1 / 6) × error
```

Because both values were integers, C performed integer division and evaluated `1 / 6` as zero.

3. STM32CubeIDE Live Expressions displayed inconsistent values during debugging. Physical behaviour was verified using UART output, oscilloscope measurements, motor behaviour, and peripheral/register checks.

4. The previous approximately 100-count PWM timer period provided only roughly 1% duty-cycle resolution and was too coarse for precise fractional controller corrections.

5. Adding an error-dependent correction directly to the previous duty value produced accumulated/integral-like behaviour rather than pure proportional control.

6. Proportional and integral controller behaviour initially had to be separated conceptually before implementing the final PI controller.

7. Integral accumulation initially risked using accumulated total time rather than the elapsed time of the current controller sample.

8. A dedicated floating-point integral state was required rather than reusing the UART buffer index.

9. Integral windup had to be considered because the PWM actuator is physically limited to the range 0–100%.

10. Large target-speed changes produced a small transient overshoot before the controller settled.

Fixes made:

* Changed UART commands from direct PWM duty input to target RPM input.
* Limited target RPM to 0–300 RPM.
* Implemented initial fixed-step closed-loop feedback.
* Replaced fixed-step control with error-dependent control.
* Corrected integer division by using floating-point arithmetic.
* Separated proportional and integral controller contributions.
* Implemented `Kp = 7/25 = 0.28`.
* Used elapsed time in seconds for integral control. The checked-in multiplier is 2.
* Included actual elapsed time in integral accumulation.
* Added proportional and integral contributions to calculate final duty.
* Limited PWM duty to 0–100%.
* Added basic integral limiting to reduce windup.
* Changed TIM1 prescaler register to 1.
* Changed TIM1 ARR to 9999.
* Increased PWM resolution to approximately 0.01%.
* Achieved a calculated PWM frequency of approximately 8.5 kHz.
* Verified measured PWM frequency at 8.4998 kHz.
* Verified steady-state tracking from 0 RPM through 300 RPM.
* Achieved approximately ±1 RPM steady-state accuracy.
* Verified automatic response to large target-speed changes.
* Confirmed that transient overshoot settles quickly.
* Confirmed MOSFET remained cool during operation.

Conclusion:

Stage 8 passed.

The STM32 successfully performs closed-loop motor speed control using quadrature encoder feedback and a proportional-integral controller.

The user enters a requested motor speed between 0 and 300 RPM through USART2. TIM2 measures actual motor speed using the quadrature encoder, and the STM32 continuously calculates the difference between requested and measured RPM.

A proportional term provides immediate response to the current RPM error while an integral term accumulates persistent error over time and supplies the control effort required to remove steady-state error.

TIM1 was reconfigured to provide 10,000 PWM timer counts per period, giving approximately 0.01% duty-cycle resolution. The calculated PWM frequency was approximately 8.5 kHz and the oscilloscope displayed 8.4998 kHz.

Steady-state testing produced approximately:

```text
Target 0 RPM   → 0.0% duty
Target 100 RPM → 29.0% duty
Target 150 RPM → 42.1% duty
Target 200 RPM → 59.7% duty
Target 250 RPM → 84.0% duty
Target 300 RPM → 100.0% duty
```

Once settled, the encoder readout typically stayed within about ±1 RPM of each running target. This compares the controller’s own estimate with the command. There was no independent reference speed in this dataset.

Larger target changes caused a brief transient overshoot lasting approximately half a second, after which the controller settled quickly. No sustained oscillation was observed.

The MOSFET remained cool, the STM32 remained stable, and the motor successfully reached its rated approximately 300 RPM speed at 100% duty.

Stage 8 therefore demonstrates successful encoder-based closed-loop PI speed control.

Stage 8 snapshot and planned work:

[Stage 8 source and evidence](https://github.com/a7afzy/dc-motor-controller-stm32/tree/7c5336ddca7ea554097d3090ef1b60679e2e95eb) are available together.

The next project stage will introduce motor-current measurement using the 0.1 Ω current-sense resistor, followed by current protection and integration of speed control with current monitoring.

Later project stages will include LTspice modelling, MATLAB modelling and response validation, and final Altium schematic/PCB development.