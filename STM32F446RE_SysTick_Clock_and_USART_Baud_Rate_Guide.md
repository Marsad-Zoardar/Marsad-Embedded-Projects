# STM32F446RE Clock, SysTick, and USART Baud-Rate Configuration

> **Bare-metal engineering reference** · NUCLEO-F446RE · ARM Cortex-M4F · CMSIS · No HAL  
> **Examples assume the reset-default 16 MHz HSI clock and no subsequent clock-tree changes.** Verify the real clock configuration before copying calculations into another project.

## 1. Why these subjects belong together — and why they are different

We use clock frequencies for both SysTick timing and USART data transmission, but the registers and calculations differ:

| Subject | Clock input | Purpose | Main register(s) | Mantissa / fraction? | Oversampling? |
|---|---|---|---|---|---|
| **SysTick** | Processor clock (normally HCLK), or external SysTick source HCLK/8 on this MCU | Periodic interrupt/timebase | `SysTick->CTRL`, `LOAD`, `VAL` | **No** | **No** |
| **USART baud generator** | USART peripheral clock, normally derived from PCLK1 or PCLK2 | Serial bit rate | `USARTx->CR1` (`OVER8`), `USARTx->BRR` | **Yes** | **Yes: 16× or 8×** |

**The forgotten mantissa was from the USART baud-rate register (`USART_BRR`), not SysTick.** The terms appear in our UART work because the desired baud often requires a noninteger divider.

---

## 2. Clock terminology and the reset-default configuration

A simplified clock path is:

```text
HSI 16 MHz (internal RC oscillator)
          |
          v
     SYSCLK 16 MHz  [if HSI is selected directly]
          |
          v
   AHB prescaler /1
          |
          +----> HCLK 16 MHz ---> CPU / SysTick processor-clock selection
          |                            or external SysTick input HCLK/8
          |
          +----> APB1 prescaler /1 ---> PCLK1 16 MHz ---> e.g. USART2
          |
          +----> APB2 prescaler /1 ---> PCLK2 16 MHz ---> e.g. USART1
```

**Definitions:**

- **HSI:** internal high-speed oscillator. Nominally 16 MHz on STM32F446.
- **HSE:** external high-speed clock source; board availability and frequency vary.
- **PLL:** phase-locked loop; can multiply/divide a source clock to produce higher system clocks.
- **SYSCLK:** system clock selected by RCC.
- **HCLK:** AHB clock; typically the CPU clock in these examples.
- **PCLK1/PCLK2:** APB peripheral bus clocks; USART baud calculations need the *actual corresponding peripheral clock*, not automatically HCLK.

For the simple bare-metal Experiment 13-style startup, the reset-default clock arrangement is assumed to be:

```text
f_HSI = f_SYSCLK = f_HCLK = f_PCLK1 = f_PCLK2 = 16,000,000 Hz
```

This is an **assumption about the configured clock tree**, not a promise that every STM32CubeIDE project runs at 16 MHz. A standard system-initialization file, bootloader, PLL code, or debugger setup can change the clock configuration. Our minimal `SystemInit()` enabled the FPU; it did not configure the PLL.

Useful equations:

```text
f_HCLK  = f_SYSCLK / AHB_prescaler
f_PCLK1 = f_HCLK   / APB1_prescaler
f_PCLK2 = f_HCLK   / APB2_prescaler
clock_period T = 1 / frequency f
```

At 16 MHz, one HCLK cycle is:

```text
T_HCLK = 1 / 16,000,000 = 62.5 ns
```

> **Do not confuse maximum rated processor speed with current speed.** The STM32F446 can be configured to run substantially faster than the reset-default 16 MHz, but these particular numerical examples use 16 MHz.

---

## 3. SysTick: What it is

SysTick is a **24-bit down-counter** integrated into the ARM Cortex-M4 core. It can generate a periodic SysTick exception without using a general-purpose STM32 timer peripheral.

Key registers:

| Register | Purpose |
|---|---|
| `SysTick->LOAD` | 24-bit reload value (`RELOAD`) |
| `SysTick->VAL` | Current count; writing it clears the count and `COUNTFLAG` |
| `SysTick->CTRL` | Counter enable, interrupt enable, clock source and `COUNTFLAG` |

Important `CTRL` bits:

| Bit | Name | Meaning when set to 1 |
|---|---|---|
| 0 | `ENABLE` | Enable the counter |
| 1 | `TICKINT` | Request SysTick exception on count reaching zero |
| 2 | `CLKSOURCE` | Use the processor clock (HCLK) |
| 16 | `COUNTFLAG` | Indicates the counter has counted to zero since last read of `CTRL` |

When `CLKSOURCE=0`, the STM32F446 external SysTick input is supplied by **HCLK/8**. That is not a general statement about every Cortex-M device; it is the STM32F446 clock integration described in RM0390.

## 4. SysTick equations: from clock to milliseconds

Define:

- `f_tick`: clock frequency driving SysTick, in Hz.
- `T_interrupt`: requested interval, in seconds.
- `N`: number of SysTick input clock cycles per interrupt.
- `RELOAD`: value programmed in `SysTick->LOAD`.

For a periodic SysTick interval:

```text
N      = f_tick × T_interrupt
RELOAD = N − 1
```

Equivalent forms:

```text
T_interrupt = (RELOAD + 1) / f_tick
f_interrupt = f_tick / (RELOAD + 1)
```

For a desired tick frequency `f_interrupt`:

```text
RELOAD = (f_tick / f_interrupt) − 1
```

If `N` is not an integer, a fixed reload value cannot produce the requested period exactly: choose an integer reload and calculate the resulting timing error, or use a more sophisticated scheme.

**Hardware limit:** valid `RELOAD` values fit in 24 bits (0 through `0xFFFFFF`); for a normal periodic timebase, use a sensible positive reload value. Thus the maximum period is `(2^24) / f_tick`.

### Worked example A — 1 ms interrupt at HCLK = 16 MHz

```text
f_tick      = 16,000,000 Hz
T_interrupt = 0.001 s
N           = 16,000,000 × 0.001 = 16,000 cycles
RELOAD      = 16,000 − 1 = 15,999 = 0x3E7F
```

Set `SysTick->LOAD = 15999U`.

At this configuration:

```text
f_interrupt = 16,000,000 / (15,999 + 1) = 1,000 Hz
T_interrupt = 1 ms
```

### Worked example B — 10 ms interrupt at 16 MHz

```text
N      = 16,000,000 × 0.010 = 160,000
RELOAD = 159,999
```

### Worked example C — 1 ms interrupt with HCLK/8

```text
f_tick = 16,000,000 / 8 = 2,000,000 Hz
N      = 2,000,000 × 0.001 = 2,000
RELOAD = 1,999
```

**Critical:** Use the SysTick input frequency actually selected in `CTRL`! `LOAD=15999` together with HCLK/8 would produce **8 ms**, not 1 ms, at HCLK = 16 MHz.

### Worked example D — if the CPU clock changes to 180 MHz

If HCLK really is 180 MHz and SysTick uses the processor clock:

```text
N      = 180,000,000 × 0.001 = 180,000
RELOAD = 179,999
```

Keeping `LOAD=15999` would no longer give a 1 ms interrupt. Recompute timing after any clock-tree change.

---

## 5. Minimal bare-metal SysTick code (CMSIS)

This matches the architecture of our verified Experiment 13 firmware.

```c
#include <stdint.h>
#include "stm32f446xx.h"

volatile uint32_t systemMillis = 0U;

void SysTick_Init(void)
{
    // Stop SysTick during configuration.
    SysTick->CTRL = 0U;

    // HCLK = 16 MHz, 1,000 interrupts/second -> LOAD = 15,999.
    SysTick->LOAD = 15999U;

    // Clear current count and COUNTFLAG.
    SysTick->VAL = 0U;

    // ENABLE=1, TICKINT=1, CLKSOURCE=1 (processor clock).
    SysTick->CTRL = (1U << 0) | (1U << 1) | (1U << 2);
}

void SysTick_Handler(void)
{
    systemMillis++;
}

int main(void)
{
    // Assume startup has already called SystemInit().
    // Other GPIO initialization can be performed here.
    SysTick_Init();

    while (1)
    {
        // Cooperative application services here.
    }
}
```

The **startup vector table** must point the SysTick exception entry to `SysTick_Handler`, and the handler must not be duplicated by another strong definition. You normally do **not** need to enable SysTick via the STM32 NVIC's external-interrupt enable registers; SysTick is a **Cortex-M system exception**, controlled using its own registers.

### Reusable timing function — avoiding a blocking delay

```c
static uint32_t lastUpdate = 0U;

void LED_Service(void)
{
    if ((uint32_t)(systemMillis - lastUpdate) >= 500U)
    {
        lastUpdate = systemMillis;
        // Update LED state once, then return to main loop.
    }
}
```

Unsigned subtraction accommodates counter wraparound when interval and usage assumptions are respected. `volatile` makes the interrupt-updated counter observable to foreground code; it **does not** by itself guarantee atomicity for arbitrary shared structures or solve all concurrency problems. Aligned 32-bit accesses are ordinarily atomic on Cortex-M4, but multi-operation read/modify/write interactions still require care.

### Accuracy and latency

- Timer *resolution* (1 ms) is not the same as *accuracy*. HSI oscillator tolerance, interrupt latency, preemption and software scheduling affect observed timing.
- The interrupt handler increments the tick count at the SysTick exception, but foreground LED changes happen only when the service runs.
- For precise measurements, verify timing with a scope or logic analyzer (e.g., toggle a test GPIO around an event and measure).
- SysTick interrupt rate of 1 kHz means 1,000 handler invocations each second; interrupt overhead is not zero.

---

## 6. USART clock is a different branch of the clock tree

The USART's **baud generator** divides its peripheral clock into the desired serial bit rate. For a commonly used STM32F446 configuration:

```text
USART2 <-- PCLK1 (APB1 clock)
USART1 <-- PCLK2 (APB2 clock)
```

These are examples; verify the peripheral clock selection for the specific instance and clock configuration you use. In our earlier 16 MHz, APB prescaler `/1` setup, both PCLK1 and PCLK2 are 16 MHz. If the APB prescalers change, the USART baud-rate calculation must change even if SysTick still uses the correct HCLK.

**Bit rate / baud:** For ordinary UART binary signalling, `115200 baud` usually means **115,200 bits per second** on the serial line. One nominal bit time is:

```text
T_bit = 1 / 115,200 ≈ 8.68056 microseconds
```

## 7. USART oversampling: 16× vs 8×

STM32F446 USART allows selecting an internal oversampling method using `USARTx->CR1` bit 15 (`OVER8`):

| `OVER8` | Sampling | Typical consideration | `BRR` fraction size |
|---|---|---|---|
| `0` | 16× oversampling | Usually preferred for clock tolerance / robustness | 4 bits |
| `1` | 8× oversampling | Allows a higher baud rate for a given peripheral clock | 3 bits; `BRR[3]` must remain 0 |

**Oversampling is not SysTick sampling and not CPU execution speed.** It describes the USART receiver/baud generator's timing resolution relative to serial bit boundaries. It does not mean that a UART transmits 16 copies of every bit.

The basic STM32F446 USART asynchronous baud relationship is:

```text
baud = f_PCLK / (8 × (2 − OVER8) × USARTDIV)
```

Therefore:

```text
OVER8 = 0  ->  baud = f_PCLK / (16 × USARTDIV)
OVER8 = 1  ->  baud = f_PCLK / ( 8 × USARTDIV)
```

Rearrange to calculate `USARTDIV`:

```text
OVER8 = 0  ->  USARTDIV = f_PCLK / (16 × baud)
OVER8 = 1  ->  USARTDIV = f_PCLK / ( 8 × baud)
```

`USARTDIV` is a **fixed-point divider** with a whole-number **mantissa** and a fractional part.

---

## 8. The mantissa and fractional field you remembered (`USART_BRR`)

The word *mantissa* in ST's USART documentation means the **integer part of `USARTDIV`**; this is not IEEE-754 floating-point mantissa encoding.

`USART_BRR` on STM32F446 is laid out as:

```text
BRR[15:4] = DIV_Mantissa (12-bit integer part)
BRR[ 3:0] = DIV_Fraction (4 bits when oversampling by 16)
```

For **16× oversampling**:

```text
USARTDIV       = mantissa + (fraction / 16)
DIV_Mantissa   = floor(USARTDIV)
DIV_Fraction   = round(16 × fractional_part(USARTDIV))
BRR            = (DIV_Mantissa << 4) | DIV_Fraction
```

If rounded `DIV_Fraction` becomes **16**, carry one into the mantissa and set the fractional part to 0. Equivalently, round `16 × USARTDIV` to the nearest integer and encode it, subject to register limits.

For **8× oversampling**:

```text
USARTDIV       = mantissa + (fraction / 8)
DIV_Mantissa   = floor(USARTDIV)
DIV_Fraction   = round(8 × fractional_part(USARTDIV))
BRR            = (DIV_Mantissa << 4) | (DIV_Fraction & 0x7)
```

Again, carry if rounded fraction reaches 8. Importantly **BRR bit 3 is reserved/clear when `OVER8=1`**. Do not simply store a 16-bit division result unchanged for both modes.

### Worked example E — USART2 at 9600 baud, PCLK1 = 16 MHz, OVER8 = 0

```text
USARTDIV = 16,000,000 / (16 × 9,600)
         = 104.166666...

mantissa = 104 decimal = 0x68
fraction = round(0.166666... × 16) = round(2.66666...) = 3 = 0x3

BRR = (0x68 << 4) | 0x3 = 0x0683
```

Register example (assuming USART2 is appropriately clocked, disabled while changing relevant configuration, and its GPIO pins/configuration are handled elsewhere):

```c
USART2->CR1 &= ~(1U << 15);  // OVER8 = 0: oversampling by 16
USART2->BRR = 0x0683U;      // PCLK1 = 16 MHz, target 9600 baud
```

Effective divider = `104 + 3/16 = 104.1875`, hence effective baud approximately `16,000,000 / (16 × 104.1875) = 9,598.08 baud` (approximately `−0.020%` error relative to 9600).

### Worked example F — USART2 at 115200 baud, PCLK1 = 16 MHz, OVER8 = 0

```text
USARTDIV = 16,000,000 / (16 × 115,200)
         = 8.680555...

mantissa = 8
fraction = round(0.680555... × 16) = round(10.8889) = 11 = 0xB
BRR      = (8 << 4) | 11 = 0x008B
```

```c
USART2->CR1 &= ~(1U << 15);  // 16× oversampling
USART2->BRR = 0x008BU;
```

Effective baud = `16,000,000 / (16 × 8.6875) = 115,107.91 baud`, approximately `−0.080%` error.

### Worked example G — 115200 baud, PCLK1 = 16 MHz, OVER8 = 1

```text
USARTDIV = 16,000,000 / (8 × 115,200)
         = 17.361111...

mantissa = 17 = 0x11
fraction = round(0.361111... × 8) = round(2.8889) = 3
BRR      = (0x11 << 4) | 0x3 = 0x0113
```

```c
USART2->CR1 |= (1U << 15);  // OVER8 = 1: 8× oversampling
USART2->BRR = 0x0113U;     // BRR[3] = 0
```

Effective baud is again approximately `115,107.91 baud`. This coincidentally matches the 16× example because the divider granularity yields the same effective bit rate for these specific values; **that does not make the register encodings interchangeable**.

> **Important:** These snippets illustrate the divider calculation, **not complete USART initialization**. Full initialization requires selecting and enabling the correct USART peripheral clock, configuring TX/RX GPIO alternate functions, frame format, enabling TX/RX and USART, and respecting peripheral configuration rules. Configure `OVER8` while the USART is disabled, as required by the reference manual.

---

## 9. What if baud rate cannot be represented exactly?

The fractional divider has finite precision. This produces quantization error:

```text
baud_actual = f_PCLK / (8 × (2 − OVER8) × USARTDIV_programmed)

baud_error_percent = ((baud_actual − baud_target) / baud_target) × 100%
```

Evaluate error using **actual** PCLK, not nominal oscillator frequency alone. Consider both the configured divider error and oscillator frequency error, particularly when communicating with devices with tight timing tolerance. In typical UART applications, 16× oversampling is a good default unless a higher baud rate requires 8×.

---

## 10. Clock quick-reference comparison

| Question | SysTick | USART |
|---|---|---|
| What frequency must I know? | HCLK or HCLK/8 | USART peripheral PCLK |
| What target value do I set? | Interrupt period/frequency | Serial baud rate |
| What do I calculate? | Counter ticks, then `RELOAD=N−1` | Fractional `USARTDIV`, then `BRR` |
| Where is the integer divider? | `LOAD` is an integer down-counter reload | `BRR` mantissa field |
| Is fractional representation used? | No | Yes |
| Is oversampling configurable? | No | Yes (`OVER8`) |
| Does FPU configuration affect this? | Not directly | Not directly |

### Two calculations to memorize

**For our 1 ms SysTick at 16 MHz:**

```text
LOAD = (16,000,000 / 1,000) − 1 = 15,999
```

**For our USART2 9600 baud at PCLK1 = 16 MHz, oversampling by 16:**

```text
USARTDIV = 16,000,000 / (16 × 9,600) = 104.1667
BRR = (104 << 4) | 3 = 0x0683
```

---

## 11. Debugging checklist

- [ ] Did I verify HSI/HSE/PLL selection and the real `SYSCLK`?
- [ ] Are `HPRE`, `PPRE1`, `PPRE2` prescalers what I assume?
- [ ] Am I using HCLK or HCLK/8 for SysTick? Check `SysTick->CTRL.CLKSOURCE`.
- [ ] Did I subtract **one** when programming SysTick `LOAD`?
- [ ] Is `LOAD` within the 24-bit limit?
- [ ] Did I enable `TICKINT` and supply a working `SysTick_Handler()`?
- [ ] Are interrupt handler and main program using a correctly declared shared time counter?
- [ ] For USART, am I using **PCLK1 or PCLK2**, not blindly HCLK?
- [ ] Did I check `OVER8` before calculating `USARTDIV` and `BRR`?
- [ ] For 8× oversampling, is `BRR[3]` clear?
- [ ] Did I calculate the **actual** baud-rate error after rounding?
- [ ] Did I verify timing on real hardware rather than assuming success from a clean build?

## 12. Practice questions

1. HCLK = 16 MHz, SysTick processor clock selected. What `LOAD` value creates a 2 ms interrupt?
2. HCLK = 16 MHz, but SysTick uses HCLK/8. What interval does `LOAD=15,999` produce?
3. SYSCLK = 80 MHz, AHB prescaler `/2`. What is HCLK, and what `LOAD` gives a 1 ms processor-clock SysTick?
4. USART2 PCLK1 = 16 MHz, target 19200 baud, `OVER8=0`. Calculate `USARTDIV`, mantissa, fraction and `BRR`.
5. Why does changing APB1 prescaler potentially break UART even if a SysTick timebase derived from HCLK remains correct?
6. Explain why 8× oversampling changes the USART divider representation but doesn't mean eight bits are transmitted for each data bit.

---

## 13. References

1. **STMicroelectronics, RM0390 — STM32F446xx Reference Manual**, especially *Reset and clock control (RCC)* and *Universal synchronous asynchronous receiver transmitter (USART)*. Official PDF: <https://www.st.com/resource/en/reference_manual/rm0390-stm32f446xx-advanced-armbased-32bit-mcus-stmicroelectronics.pdf>
2. **STMicroelectronics STM32F446 device header** (`stm32f446xx.h`) within the STM32CubeF4 CMSIS device package, for register definitions.
3. **Arm Cortex-M4 with FPU documentation**, SysTick control/status, reload, and current-value register behavior.
4. **Project-specific implementation:** `04_STM32_Bare_Metal_Embedded_Systems/experiments/Experiment_13_Source/main.c` in this repository.

**Scope and accuracy note:** The formulas and examples reflect STM32F446 register conventions and a configured 16 MHz clock tree. They are not a substitute for inspecting RCC settings on the actual target. Recalculate if clocks, prescalers, device family, UART mode, or oversampling setting change.
