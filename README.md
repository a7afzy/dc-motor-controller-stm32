# STM32 closed-loop DC motor controller

I built a motor driver and wrote a PI controller in C so I could set the shaft speed in RPM from a serial terminal. At **250 RPM** the motor needed **84% PWM duty**. At **300 RPM** it needed all 100%, leaving no room to increase duty if the load rose.

[Controller code](STM32/DC%20Motor%20STM32/Core/Src/main.c#L202-L238) · [Build log](docs/project_logs.md) · [Test data](data/stage-8.csv) · [Bench captures](photos/Stage%208%20Evidence)

| Motor, Nucleo and driver during encoder testing | Hall encoder signals on the oscilloscope |
| :---: | :---: |
| ![N20 motor connected to the NUCLEO-G474RE and soldered driver](photos/Stage%207%20Evidence/MCU%20motor%20wiring.jpeg) | ![Yellow and purple square waves with a measured phase difference of 89.06 degrees](docs/media/encoder.png) |

## How the loop works

![The STM32 compares the UART speed command with the encoder speed estimate and updates the driver duty through TIM1.](docs/media/loop.svg)

I counted **58,757 counts over 41 output shaft turns** in quadrature mode. That gave me about 1,433 counts per revolution. TIM2 counts the encoder edges in hardware. I use the change in count and the elapsed time to calculate RPM.

Two checks helped me interpret the measurements.

- **Speed resolution.** At the nominal 50 ms interval, one extra count changes the estimate by about **0.84 RPM**. That puts a one-RPM change on the terminal in perspective.
- **Switching frequency.** The 170 MHz timer clock divided by 2 and then by 10,000 gives 8.5 kHz. The [scope capture](docs/media/switching.png) shows 8.4998 kHz.

## Bench results

![Final duties of 0, 29, 42.1, 59.7, 84 and 100 percent at targets of 0, 100, 150, 200, 250 and 300 RPM](docs/media/duty.svg)

After settling, the encoder readout typically stayed within about **±1 RPM** of the five running targets. This is tracking error against the controller’s own feedback. The [six recorded points](data/stage-8.csv) include a stop command and summarise steady readings. They do not measure absolute shaft speed independently.

I also [changed the target from 252 to 100 RPM](photos/Stage%208%20Evidence/From%20252%20to%20100.png). I saw brief overshoot on larger changes. To measure settling time properly, I’d log target, speed and duty together with timestamps.

## Working with the firmware

1. Open [DC Motor STM32](STM32/DC%20Motor%20STM32) as an existing project in STM32CubeIDE. The [CubeMX configuration](STM32/DC%20Motor%20STM32/DC%20Motor%20STM32.ioc) uses STM32CubeG4 v1.6.3. The sibling `Test` and `UART` projects are earlier experiments.
2. Build the project for the NUCLEO-G474RE. The bench setup uses a separate 6 V motor supply, a low-side IRLB8721 driver and an N20 gearmotor with a Hall encoder. See the [wiring photo](photos/Stage%208%20Evidence/Wiring%20Setup.jpg) and [hardware notes](docs/project_logs.md#stage-8--closed-loop-rpm-control-using-pi-feedback).
3. The serial interface uses **115200 baud, 8N1**, no flow control. Enter a target from `0` to `300` followed by a carriage return or newline. For example, `150` requests 150 RPM. The terminal reports the target and estimated speed.

| Interface | Pins | Purpose |
| --- | --- | --- |
| TIM1 CH1 | PC0 | PWM to the MOSFET driver |
| TIM2 CH1 / CH2 | PA0 / PA1 | Quadrature encoder A and B |
| USART2 TX / RX | PA2 / PA3 | Speed commands and terminal output |

### Two details that matter when repeating the test

- **Tuning.** The [committed implementation](STM32/DC%20Motor%20STM32/Core/Src/main.c#L216-L232) uses `Kp = 0.28` and `Ki = 2`. My earlier notes listed 3 for the integral gain. The measurements do not identify which tuning was active for each run.
- **Timing.** A partially typed command holds the previous duty and pauses feedback updates. The code also waits 100 ms after accepting a command. I’d separate the control loop from terminal input before testing rapid command changes.

[More of my engineering projects](https://github.com/a7afzy) · [LinkedIn](https://www.linkedin.com/in/affanwakil/)
