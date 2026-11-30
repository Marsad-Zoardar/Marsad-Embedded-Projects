# STM32F446RE Bare-Metal Project Setup Guide

> **Reusable setup reference · STM32CubeIDE · NUCLEO-F446RE · ARM Cortex-M4F · CMSIS · No HAL**
>
> Based on the working setup used for **Experiment 13 — Nonblocking GPIO LED Sequencer**. This guide documents a *minimal, register-level* project, not a complete STM32CubeF4 production startup package.

## 1. Purpose

This document records how to create a clean STM32CubeIDE **Empty** project for the STM32F446RE and configure it to build bare-metal C firmware using ARM CMSIS core definitions and ST's STM32F446 device register definitions.

**End result:** a project with a working reset/startup path, linker script, accessible peripheral registers (`RCC`, `GPIOA`, `SysTick`, `SCB`, etc.), and a minimal `main()` ready for experiments in polling, cooperative scheduling, and interrupts.

**Design rule:** Keep application logic separate from startup and hardware initialization. Verify a minimal build before adding an experiment.

## 2. Create the project

1. Open **STM32CubeIDE**.
2. Choose **File → New → STM32 Project**.
3. Select the **STM32F446RE** target, either by MCU or the **NUCLEO-F446RE** board (depending on your CubeIDE workflow).
4. Name the project—for example, `Chapter_03_Flasher`.
5. Select **Empty** project if the wizard offers that option.
6. Finish, and confirm the generated project contains the appropriate startup assembly and linker script. The exact files created depend on your CubeIDE version and project wizard choices.

No STM32 HAL peripheral functions are required for this learning setup.

## 3. Recommended project folder tree

```text
Chapter_03_Flasher/
├── .project
├── .cproject
├── Drivers/
│   └── CMSIS/
│       ├── Core/
│       │   └── Include/
│       │       ├── core_cm4.h
│       │       ├── cmsis_compiler.h
│       │       ├── cmsis_gcc.h
│       │       └── ... (other required CMSIS Core headers)
│       └── Device/
│           └── ST/
│               └── STM32F4xx/
│                   └── Include/
│                       ├── stm32f446xx.h
│                       ├── stm32f4xx.h
│                       └── ... (other device-package headers)
├── Src/
│   └── main.c
├── Startup/
│   └── startup_stm32f446retx.s
├── STM32F446RETX_FLASH.ld
└── ... (other IDE-generated files, if present)
```

**Filename reminder:** the ARM core header is **`core_cm4.h`**, not `cm4_core.h`.

**Do not copy only two headers.** Copy the required, compatible **CMSIS Core/Include** and **STM32F4 Device/Include** content from an appropriate STM32CubeF4 package so that nested header dependencies resolve. Keep license and attribution files/notices when redistributing third-party components.

## 4. Add compiler include paths

In **Project → Properties → C/C++ Build → Settings → MCU/MPU GCC Compiler → Include paths**, add:

```text
${ProjDirPath}/Drivers/CMSIS/Core/Include
${ProjDirPath}/Drivers/CMSIS/Device/ST/STM32F4xx/Include
```

Depending on CubeIDE version, the compiler settings panel may have a slightly different label. These are **compiler include directories**, not folders that must be listed in every `#include`.

### Preferred include for this experiment

```c
#include <stdint.h>
#include "stm32f446xx.h"
```

This directly includes the STM32F446RE device-specific register definitions and the relevant CMSIS Cortex-M4 declarations.

**Alternative:** use `#include "stm32f4xx.h"` *and* configure the `STM32F446xx` preprocessor symbol. The direct device include above avoids that extra selection step for a single-target learning project.

## 5. Verify the startup file and `SystemInit()`

The experiment used a startup assembly file named:

```text
Startup/startup_stm32f446retx.s
```

Inspect its `Reset_Handler`. In the **specific startup file used in Experiment 13**, the startup sequence calls `SystemInit()` automatically, before normal application execution. The assembly also provided a **weak** default definition, allowing a custom strong `SystemInit()` in C to override it.

**Do not assume every generated startup file has exactly the same behavior or order.** Inspect yours to confirm the call exists and check whether there is another strong `SystemInit()` in the project. Some ST project templates already provide `SystemInit()` in a `system_stm32f4xx.c` file; do not add a duplicate strong definition in that case.

### Minimal `SystemInit()` used in Experiment 13

```c
void SystemInit(void)
{
    // Full access for Cortex-M4F FPU coprocessors CP10 and CP11
    SCB->CPACR |= (0xFU << 20);

    // Ensure the change takes effect before subsequent instructions
    __DSB();
    __ISB();
}
```

`SCB->CPACR` is the CMSIS representation of the Coprocessor Access Control Register (address `0xE000ED88`). Bits **21:20** control CP10; bits **23:22** control CP11. Setting each two-bit field to `11` enables full access.

**Important scope limitation:** This `SystemInit()` performs **FPU access initialization only**. It does **not** configure PLLs, HSE, clock prescalers, or `SystemCoreClock`. The corresponding experiments assumed the MCU remained on its reset-default **16 MHz HSI** clock. Reevaluate timing if the clock configuration changes.

Do **not** call `SystemInit()` again from `main()` when startup already calls it. If the startup invokes `SystemInit()` before copying `.data` and clearing `.bss` (as in the Experiment 13 setup), avoid relying on initialized global/static RAM data inside `SystemInit()`.

### Conceptual startup flow

```text
Reset vector → Reset_Handler
                  |
                  +--> SystemInit() [where called by this startup]
                  +--> Initialize .data (Flash image → RAM)
                  +--> Clear .bss
                  +--> main()
```

The precise order is determined by the **actual** startup assembly—verify it rather than treating this diagram as universal.

## 6. Verify the linker script

Experiment 13 used:

```text
STM32F446RETX_FLASH.ld
```

Check that your project linker settings select the correct file. For the STM32F446RE variant used here, the basic Flash/RAM layout is:

| Region | Base address | Size |
|---|---|---|
| Flash | `0x08000000` | 512 KiB |
| SRAM | `0x20000000` | 128 KiB |

Core linker-script concepts:

| Section / symbol | Purpose |
|---|---|
| `.isr_vector` | Exception/interrupt vector table, normally placed at the beginning of Flash |
| `.text` | Executable code |
| `.rodata` | Read-only data |
| `.data` | Initialized global/static data copied into RAM during startup |
| `.bss` | Zero-initialized global/static data cleared during startup |
| `_estack` | Initial stack pointer address, used by the vector table |
| `ENTRY(Reset_Handler)` | Linker entry symbol |

**Do not reuse the F446RE linker memory sizes for a different MCU without checking its datasheet and linker configuration.**

## 7. Compiler and linker target settings

Check **Project Properties → C/C++ Build → Settings** for compatible CPU and floating-point options:

| Setting | Value |
|---|---|
| CPU architecture | ARM Cortex-M4 |
| Instruction set | Thumb |
| Floating-point unit | FPv4-SP-D16 |
| Floating-point ABI | `hard` **when all linked objects/libraries use a compatible ABI** |

Typical compiler arguments:

```text
-mcpu=cortex-m4
-mthumb
-mfpu=fpv4-sp-d16
-mfloat-abi=hard
```

Make sure compiler and linker settings agree. Using an FPU-enabled build does not replace the need for correct FPU initialization before executing floating-point instructions.

## 8. Minimal test `main.c`

Use this to confirm the basic CMSIS include paths, startup, and compilation. **It does not yet implement the Chapter 3 flasher.**

```c
#include <stdint.h>
#include "stm32f446xx.h"

void GPIO_Init(void);

int main(void)
{
    GPIO_Init();

    while (1)
    {
        // Add the selected Chapter 3 application here.
    }
}

void SystemInit(void)
{
    SCB->CPACR |= (0xFU << 20);
    __DSB();
    __ISB();
}

void GPIO_Init(void)
{
    // Enable the GPIOA peripheral clock.
    RCC->AHB1ENR |= (1U << 0);

    // Add input/output mode and pull-up configuration as required.
}
```

**Note:** This assumes your startup calls `SystemInit()` and the project does **not** already compile another strong definition. If a generated `system_stm32f4xx.c` supplies it, adapt that setup instead of defining a duplicate.

### Optional SysTick configuration for later experiments

For a processor clock of **16 MHz**, a 1 ms SysTick period requires **16,000 clock cycles**, so the reload value is **15,999**:

```c
volatile uint32_t systemMillis = 0U;

void SysTick_Init(void)
{
    SysTick->CTRL = 0U;
    SysTick->LOAD = 15999U;
    SysTick->VAL  = 0U;
    SysTick->CTRL = (1U << 2) | (1U << 1) | (1U << 0);
}

void SysTick_Handler(void)
{
    systemMillis++;
}
```

Call `SysTick_Init()` from `main()` **only** in versions that need an interrupt-driven millisecond timebase. This code assumes SysTick uses the processor clock. If the actual CPU clock differs, recalculate the reload value.

## 9. Build and verify before coding the application

1. **Clean** and **Build** the project.
2. Confirm that `stm32f446xx.h` resolves (no missing-header errors).
3. Confirm there are no duplicate symbols such as `SystemInit`, `Reset_Handler`, or `SysTick_Handler`.
4. Confirm the startup assembly and linker script match the STM32F446RE target.
5. Start a debug session and verify execution reaches `main()`.
6. Once this baseline works, save a reusable clean copy of the project.

A successful build verifies that the toolchain and sources link together; actual hardware behavior still requires testing on the board.

## 10. Common setup problems

| Symptom | Likely cause / first check |
|---|---|
| `stm32f446xx.h: No such file or directory` | Device include folder not copied or compiler include path missing |
| `core_cm4.h` or `cmsis_compiler.h` missing | Incomplete CMSIS Core/Include contents |
| `stm32f4xx.h` reports no device selected | Missing `STM32F446xx` preprocessor definition; or use direct `stm32f446xx.h` |
| `multiple definition of SystemInit` | Two strong implementations are compiled; inspect startup/system source |
| `undefined reference to SystemInit` | Startup calls the symbol but no linked implementation supplies it |
| CPU faults on floating-point code | Check FPU compiler settings and CP10/CP11 access setup |
| SysTick is not 1 ms | Verify actual core clock, SysTick clock source, and `LOAD` value |
| Program doesn't enter `main()` | Inspect startup, vector table, linker entry, and debug configuration |

## 11. Reusable checklist

- [ ] Create STM32CubeIDE Empty project for STM32F446RE
- [ ] Confirm correct startup assembly file is present and built
- [ ] Confirm correct Flash linker script is selected
- [ ] Copy compatible CMSIS Core/Include content
- [ ] Copy compatible STM32F4 device Include content
- [ ] Configure both compiler include paths
- [ ] Include `stm32f446xx.h` in `main.c`
- [ ] Inspect how startup calls `SystemInit()`
- [ ] Add/customize `SystemInit()` only if needed; avoid duplicate definitions
- [ ] Verify Cortex-M4, Thumb, FPU, and float-ABI build settings
- [ ] Build and debug a minimal `main()` successfully
- [ ] Save the baseline before developing the next experiment

## 12. How to reuse this for Chapter 3

Keep the platform configuration fixed while changing **only the scheduling architecture**:

1. Blocking polling implementation
2. Cooperative scheduling implementation
3. Interrupt-driven input implementation
4. Nonblocking state-machine implementation

Use the same button and LED hardware so differences in latency and responsiveness can be traced to the software design rather than to wiring changes. Introduce SysTick, EXTI, and NVIC configuration only when an implementation requires them.

---

### Provenance and maintenance notes

- **Reference project:** `Experiment_13_GPIO_LED_Sequencer` on the NUCLEO-F446RE.
- **Approach:** Bare-metal C, direct peripheral registers, CMSIS core/device headers; no STM32 HAL calls.
- **Not a full distribution:** For a reproducible standalone firmware project, archive the exact source, startup assembly, linker script, IDE configuration, compatible CMSIS dependencies, and licenses—not only `main.c`.
- **If updating CubeIDE/CMSIS:** Recheck compiler include paths, available startup definitions, and compatibility before reusing the template.
