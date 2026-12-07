# Flight Control: STM32F405 Drone

Running notes from porting the drone labs (`labs/drone/*`) into one firmware project (`labs/drone/main`).
One section per lab. Reference manual = **RM0090** (`labs/drone/405rg reference manual.pdf`).

---

## 0. Setup and workflow

### Hardware
| Item | Value |
|---|---|
| MCU | STM32F405RG (Cortex-M4 with FPU, 1 MB flash, 192+4 KB SRAM incl. 64 KB CCM) |
| Crystal (HSE) | 8 MHz |
| Debug probe | ST-LINK/V2 dongle (SWD). No virtual COM port, so serial output needs a USB-UART adapter |

### Tools
| Job | Tool | Command |
|---|---|---|
| Configure pins/clocks | STM32CubeMX 6.19 | `stm32cubemx` → Toolchain = **CMake** |
| Build | CMake + Ninja + GCC 14.3 | `cmake --preset Debug && cmake --build --preset Debug` |
| Flash | STM32_Programmer_CLI | `STM32_Programmer_CLI -c port=SWD mode=UR -w build/Debug/<name>.elf -v -rst` |
| Debug | VS Code + ST extension | F5 (config type `stlinkgdbtarget`) |

- `mode=UR` = connect **under reset**: the probe holds the chip in reset while it attaches, so running firmware can't get in the way.
- `-v` verifies the flash after writing; `-rst` restarts the chip.

### Porting loop (one lab at a time)
1. `git switch -c port/<lab>` (separate branch per lab).
2. Flash the original lab's `Debug/<lab>.elf` to see the expected behaviour.
3. Add the lab's pins/peripherals to `main.ioc` → Generate.
4. Move the lab's code into its own module (`App/<thing>.c/.h`), not into `main.c`.
5. Build, flash, compare with step 2.
6. Commit, merge.

> **CubeMX regeneration:** CubeMX rewrites its generated files. Only code between `/* USER CODE BEGIN */` and `/* USER CODE END */` survives.
> Your own `.c` files are never touched; add them in the top `CMakeLists.txt` under "Add user sources here".

### Gotchas we hit
| Symptom | Cause | Fix |
|---|---|---|
| `arm-none-eabi-gcc ... not found in the PATH` | CubeMX's toolchain file finds the compiler by name | Add the compiler `bin/` folder to `PATH` in `~/.bashrc` |
| F5: `Device not found` | Project has no device set | Command Palette → **STM32Cube: Set up STM32Cube projects** → STM32F405RGT6 |
| F5: `connection timed out` | Picked "STM32 Launch GDB" (expects a server already running) | Use **STM32 Launch STLink GDB Server**, or a `launch.json` with `stlinkgdbtarget` |

---

## Lab 1_1: Debug LED

**Goal:** blink the 3 debug LEDs on **PC0, PC1, PC2** every 1 s.

### What `main()` does
```c
HAL_Init();            // reset peripherals, start SysTick (1 ms tick)
SystemClock_Config();  // HSE 8 MHz -> PLL -> SYSCLK
MX_GPIO_Init();        // PC0..PC2 as outputs
while (1) {
    LL_GPIO_TogglePin(GPIOC, LL_GPIO_PIN_0 | LL_GPIO_PIN_1 | LL_GPIO_PIN_2);
    HAL_Delay(1000);
}
```

### 1. Clock: from 8 MHz crystal to the CPU
The PLL (phase-locked loop) multiplies the crystal clock up to a fast system clock. RM0090 §7.3.2 (RCC_PLLCFGR):

```
VCO in   = HSE / PLLM            must be 1–2 MHz (2 MHz recommended)
VCO out  = VCO in × PLLN         must be 100–432 MHz
SYSCLK   = VCO out / PLLP
```

| | PLLM | VCO in | PLLN | VCO out | PLLP | **SYSCLK** |
|---|---|---|---|---|---|---|
| Lab 1_x | 8 | 1 MHz | 168 | 168 MHz | 2 | **84 MHz** |
| Lab 2_1+ and `main` | 4 | 2 MHz | 168 | 336 MHz | 2 | **168 MHz** |

- Later labs use PLLM = 4 → 2 MHz VCO input, the value RM0090 recommends (less clock jitter).
- Bus clocks: AHB = SYSCLK, APB1 = SYSCLK/4, APB2 = SYSCLK/2. Timers on an APB bus run at 2× that bus when its divider isn't 1 (RM0090 §7.2).
- **Porting impact:** at 168 MHz the APB1 timer clock doubles (42 → 84 MHz). Any lab 1_x timer prescaler must be recalculated. `HAL_Delay` adapts automatically.

### 2. GPIO: turning a pin into an output
Three steps, always in this order:

| Step | Register | RM0090 | Here |
|---|---|---|---|
| 1. Turn on the port's clock | `RCC_AHB1ENR` | §7.3.10 | GPIOC clock on (a peripheral without a clock ignores writes) |
| 2. Set pin mode | `GPIOx_MODER` | §8.4.1 | `01` = general-purpose output |
| 3. Drive the pin | `GPIOx_ODR` / `GPIOx_BSRR` | §8.4.6 / §8.4.7 | 1 = high, 0 = low |

Other settings used: **push-pull** (pin actively drives both high and low), **low speed** (slow edges = less noise, fine for LEDs), **no pull-up/down**.

### 3. How toggle works
```c
// stm32f4xx_ll_gpio.h
uint32_t odr = GPIOx->ODR;                                   // read current levels
GPIOx->BSRR = ((odr & PinMask) << 16) | (~odr & PinMask);    // high pins -> reset, low pins -> set
```
- **BSRR** (bit set/reset register): lower 16 bits *set* pins, upper 16 bits *reset* pins.
- One write changes only the chosen pins, so it can't accidentally undo a change made by an interrupt to another pin on the same port (unlike read-modify-write on ODR).

### 4. `HAL_Delay(1000)`
- SysTick interrupts every 1 ms and increments a counter (`uwTick`).
- `HAL_Delay` spins until the counter has advanced by the requested amount (+1 tick to guarantee the minimum).
- It **blocks the CPU**. Fine for a blink; not for flight control, where sensors and motors must be serviced on time. Later labs replace this with timers/interrupts.

### Port to `main`
- [ ] CubeMX: PC0, PC1, PC2 → `GPIO_Output`
- [ ] `App/led.c/.h`: `led_toggle()` (and friends)
- [ ] Call from `main.c` USER CODE blocks
- [ ] Verify: LEDs blink at 1 Hz; in the debugger, `GPIOC → ODR` bits 0–2 flip each toggle
