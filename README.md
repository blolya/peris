# peris

A sandbox for bare-metal STM32F1 peripheral drivers, written in Rust from scratch, with no HAL or PAC crates.

Every driver here reaches the hardware by reading and writing memory-mapped registers directly. The project is meant for learning and experimenting with how the STM32F103 works at the register level. It is not a production-ready HAL.

## Target

| | |
|---|---|
| MCU | STM32F103 (Cortex-M3), e.g. "Blue Pill" boards |
| Rust target | `thumbv7m-none-eabi` |
| Flash | 64 KiB at `0x0800_0000` |
| RAM | 20 KiB at `0x2000_0000` |

The memory layout is defined in [`memory.x`](memory.x), and the build target is set in [`.cargo/config`](.cargo/config).

## Project layout

The crate has two layers:

```
src/
├── lib.rs               # crate root (no_std)
├── main.rs              # example firmware entry point
├── core/                # layer 1: thin register-level wrappers
│   ├── register.rs      # generic 32-bit MMIO register (read/write/bit ops)
│   ├── rcc.rs           # reset & clock control
│   ├── gpio/            # GPIOA, GPIOB, GPIOC register blocks
│   ├── afio.rs          # alternate function I/O (JTAG remap)
│   ├── flash.rs         # flash interface (unlock, program, page erase)
│   ├── nvic.rs, exti.rs # interrupt controller / external interrupts
│   ├── usb.rs           # USB device registers
│   └── pma.rs           # USB packet memory area access
└── peripherals/         # layer 2: higher-level, typed drivers
    ├── clock/           # HSI, HSE, PLL, SYSCLK, AHB, APB1, APB2, USB clock tree
    ├── ports.rs         # GPIO pin abstraction (Port, PortMode, ...)
    ├── flash.rs         # read / write / page-erase of internal flash
    ├── fprom.rs         # simple EEPROM emulation on top of flash
    └── communication/
        ├── uart/usart1.rs
        └── i2c/i2c1.rs
```

- **`core`** maps each peripheral's register block to a struct of `Register`s and exposes one method per register field (for example `Rcc::enable_hse`, `Gpio::set_port_mode`).
- **`peripherals`** builds on `core` with enums and typed configuration, so callers write `PllMul::Pllx9` instead of raw bit patterns.

## Features

### Clock tree (`peripherals::clock`)
Typed control of HSI, HSE, PLL (source, HSE prescaler, multiplier), the system clock source, and the AHB, APB1, APB2 and USB prescalers. Each block can report its input and output frequency in MHz.

`clock::init()` sets up a standard 72 MHz configuration:

- HSE (8 MHz crystal) → PLL ×9 → SYSCLK = 72 MHz
- APB1 = SYSCLK / 2 (36 MHz)
- USB clock = PLL / 1.5 (48 MHz)

### GPIO (`peripherals::ports`)
`Port` wraps one pin of a GPIO bank and supports:
- input modes: `Analog`, `Floating`, `PullDown`, `PullUp`
- output modes: general-purpose or alternate-function, push-pull or open-drain, at 2, 10 or 50 MHz
- `set_high`, `set_low`, `toggle`, `get_input`, `get_output`

### USART1 (`peripherals::communication::uart::usart1`)
Transmit-only UART on **PA9**: 8N1 at 9600 baud. The baud rate is calculated from the APB2 frequency. Supports `send_char` and `send(&str)`.

### I2C1 (`peripherals::communication::i2c::i2c1`)
Standard-mode (100 kHz) I2C master on **PB6 (SCL) / PB7 (SDA)**. Provides single-byte `read` and `write` with a 16-bit register address. The slave address is currently hardcoded to `0x29`.

### Flash (`peripherals::flash`)
Unlocks the flash controller and supports:
- half-word (`u16`) programming
- reads
- 1 KiB page erase

### FPROM (`peripherals::fprom`)
A simple EEPROM-style store that spans two flash pages. Each `write` appends the buffer to the next free (`0xFFFF`) region. `read` returns the most recently written record. When the area is full, both pages are erased and writing starts again from the beginning.

### USB (`core::usb`, `core::pma`)
Register definitions and packet-memory helpers (`write_u8_buffer` / `read_u8_buffer`). These are building blocks for a USB device stack. A working enumeration experiment lives on the `usb_raw` branch (see below).

## Building

Prerequisites:

```bash
rustup target add thumbv7m-none-eabi
```

Build (the target is selected automatically through `.cargo/config`):

```bash
cargo build --release
```

The ELF is written to `target/thumbv7m-none-eabi/release/peris`.

## Flashing

Use any Cortex-M flashing tool. For example, with [probe-rs](https://probe.rs) and an ST-Link:

```bash
probe-rs download --chip STM32F103C8 target/thumbv7m-none-eabi/release/peris
```

Or convert the ELF to a binary and flash it with `st-flash`:

```bash
cargo objcopy --release -- -O binary peris.bin
```

```bash
st-flash write peris.bin 0x08000000
```

## Example

```rust
#![no_std]
#![no_main]

use cortex_m_rt::entry;
use panic_reset as _;

use peris::core::gpio::gpioc::Gpioc;
use peris::peripherals::{
    clock,
    communication::uart::usart1::Usart1,
    ports::{MaxSpeed, OutputConfig, Port, PortMode, PortNum},
};

#[entry]
fn main() -> ! {
    clock::init();

    // On-board LED of a Blue Pill (PC13)
    let gpioc = Gpioc::new();
    let led = Port::new(
        PortNum::P13,
        PortMode::Output(OutputConfig::GeneralPurposePushPull(MaxSpeed::S2MHz)),
        &gpioc,
    );

    let uart = Usart1::new();
    uart.send("Hello from peris!\r\n");

    loop {
        led.toggle();
        for _ in 0..1_000_000 {
            unsafe { core::ptr::read_volatile(&0) };
        }
    }
}
```

## Branches

| Branch | Status | Contents |
|---|---|---|
| `master` | main | Everything described above |
| `flashprom` | merged into `master` | Development of the flash driver and `Fprom` |
| `usb_raw` | experimental, not merged | Raw USB device enumeration with no USB stack |

### `usb_raw`

This branch brings up the STM32F1 USB full-speed peripheral (pins PA11/PA12) by hand, following the reference manual. It uses a polling loop in `main.rs` and a prototype driver in `src/peripherals/communication/usb.rs`. The firmware:

- performs the USB power-on and reset sequence and sets up endpoint 0 buffers in the packet memory area
- answers the standard control requests the host sends during enumeration:
  - `GET_DESCRIPTOR` for the device, configuration and string descriptors
  - `SET_ADDRESS`
  - `SET_CONFIGURATION`
- answers the HID requests `SET_IDLE` and `GET_DESCRIPTOR` (report)
- presents itself as a **vendor-defined HID device**:
  - VID/PID `0xFFFF:0xFFFF`
  - one interface with interrupt IN/OUT endpoints of 64 bytes each (`0x81` / `0x01`)
  - a 64-byte feature report
- logs every USB event and received setup packet over USART1 (PA9), using the `Usart1::send_byte` method that this branch adds

The code is a step-by-step exploration: descriptors are written into packet memory directly, and endpoint register values are hardcoded. It is a reference for how enumeration works at the register level, not a reusable USB stack.

## Dependencies

- [`cortex-m-rt`](https://crates.io/crates/cortex-m-rt): startup code and vector table
- [`panic-reset`](https://crates.io/crates/panic-reset): resets the MCU on panic

## Status

This is an experimental sandbox, and the APIs change freely. Drivers are added and reworked as they are explored. Expect missing features, such as UART receive, interrupts and multi-byte I2C transfers.

## License

Licensed under the [Apache License 2.0](LICENSE).
