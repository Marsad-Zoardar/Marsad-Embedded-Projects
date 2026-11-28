# Experiment 13 — Nonblocking GPIO LED Sequencer

Platform: STM32 NUCLEO-F446RE  
Microcontroller: STM32F446RE (ARM Cortex-M4)  
Development Environment: STM32CubeIDE  
Programming: Bare-metal C with CMSIS device definitions  
Timebase: SysTick, 1 ms resolution

## Overview

This experiment implements a four-LED sequencer controlled by a momentary pushbutton. The firmware uses direct STM32 register manipulation and a nonblocking, SysTick-based state machine.

While the button is held, four LEDs activate sequentially at 500 ms intervals. All LEDs remain illuminated after the sequence completes. Releasing the button immediately resets the sequence, subject to main-loop response latency.

No STM32 HAL functions or blocking software delays are used.

## Hardware Demonstration

### Physical Circuit
![Experiment 13 Circuit](../evidence/Exp_13/Exp_13_GPIO_LED_Sequencer_Circuit.jpg)

### KiCad Schematic
![KiCad Schematic](../evidence/Exp_13/Exp_13_GPIO_LED_Sequencer_KiCad.png)

[Download the editable KiCad schematic](../evidence/Exp_13/Exp_13_GPIO_LED_Sequencer.kicad_sch)

### Video Demonstration
[Watch the experiment](../evidence/Exp_13/Exp_13_GPIO_LED_Sequencer_Demo.mp4)

## Hardware Requirements

- STM32 NUCLEO-F446RE development board
- Four LEDs
- Four current-limiting resistors (e.g., 220 Ω)
- One normally-open tactile pushbutton
- Breadboard and jumper wires
- USB connection for programming and power

## GPIO Configuration

| Pin | Function | Configuration |
|---|---|---|
| PA0 | Pushbutton | Digital input, internal pull-up |
| PA4 | LED0 | Push-pull output |
| PA5 | LED1 | Push-pull output |
| PA6 | LED2 | Push-pull output |
| PA7 | LED3 | Push-pull output |

The pushbutton connects PA0 to GND when pressed. Each external LED is driven through its own current-limiting resistor.

PA5 is also connected to the Nucleo board's onboard user LED.

## Expected Behavior

| Time after button press | Active LEDs |
|---|---|
| 0 ms | LED0 |
| 500 ms | LED0, LED1 |
| 1000 ms | LED0, LED1, LED2 |
| 1500 ms | LED0, LED1, LED2, LED3 |
| Button released | All LEDs OFF |

The sequence stops advancing once all four LEDs are illuminated.

## Firmware Architecture

The firmware contains four major components:

1. SystemInit()

Enables access to the Cortex-M4 floating-point coprocessors during system startup.

2. GPIO_Init()

Enables the GPIOA peripheral clock and configures the pushbutton input and LED outputs using RCC and GPIO registers.

3. SysTick_Init() and SysTick_Handler()

Configure a 1 ms interrupt based on the assumed 16 MHz processor clock. The interrupt handler increments a global volatile millisecond counter.

4. LED_Sequence_Service()

Uses persistent state variables and elapsed-time comparisons to control the sequence without blocking delays.

The application uses a cooperative main loop, allowing the LED service function to return so other application services can be added later.

## Nonblocking Timing

Elapsed time is determined using unsigned timestamp subtraction:

```c
if ((uint32_t)(systemMillis - lastLEDUpdate) >= 500U)
{
    // Activate the next LED
}
```

This allows the main loop to continue processing button inputs while waiting for the next LED transition.

### Firmware Source

[View Experiment 13 source code](Experiment_13_Source/main.c)

## Hardware Verification

The following behaviors were tested on the NUCLEO-F446RE:

- Button input controls the sequence.
- LED0 activates when the button is pressed.
- LEDs progressively turn on at the intended intervals.
- All LEDs remain illuminated after the final transition.
- Button release turns off all LEDs and resets the sequence.
- A subsequent press restarts the sequence.

**Timing note:** The 500 ms intervals are based on the configured SysTick timebase. Instrument-measured timing accuracy has not yet been documented.

## Engineering Concepts Practiced

- Bare-metal GPIO configuration using CMSIS
- RCC peripheral clock control
- GPIO BSRR atomic output operations
- Internal input pull-up configuration
- SysTick interrupt handling
- Volatile variables shared with an ISR
- Nonblocking timing
- State-machine design
- Cooperative service architecture
- STM32 startup and linker-script fundamentals

## Limitations and Future Improvements

- Add software debouncing for the mechanical switch.
- Measure LED timing and response latency with an oscilloscope or logic analyzer.
- Add multiple LED animation modes.
- Improve readability with named pin masks and constants.
- Verify timing after future system-clock configuration changes.

## Dependencies and Attribution

This project uses ARM CMSIS and STMicroelectronics STM32F4 device headers. Third-party files retain their original copyright and license notices.

The firmware application logic was developed for this educational experiment.