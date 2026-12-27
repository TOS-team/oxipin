# oxipin — Architecture

Gérard Yaogo · 27 December 2026 · Version 9, under validation

This document describes the target: an item appearing here does not mean it is implemented. A contribution that departs from it must change it first (see [Changing the architecture](#changing-the-architecture)).

### Which document is authoritative

| Domain | Document |
| --- | --- |
| Required behaviour and acceptance | [SRS.md](SRS.md) |
| Architecture, modules, flows, registry | this document |
| Sketch layer API and semantics | [SKETCH.md](SKETCH.md) |
| Signatures, types and tests | [CODE-REFERENCE.md](CODE-REFERENCE.md) |
| JSON messages and configuration | [PROTOCOL.md](PROTOCOL.md) |
| Command coverage | [COMMANDS.md](COMMANDS.md) |
| Content and order of the first release | [v1.md](../v1.md) |

A change to a contract updates every affected document in the same change. Anything not yet validated is marked "proposed". What was really tried, and what was not, is in section 17.

## 1. Vision

oxipin is a single command-line interface for embedded Rust, made to detect, compile, flash, monitor and debug. It drives existing tools without replacing them.

It serves a person at a terminal as well as an editor, a script or a CI pipeline.

## 2. Principles

1. **An oxipin project is a normal Cargo project.** `cargo build` and `cargo run` work without oxipin, from the firmware directory, except for DFU flashing.
2. **No guessing.** If there is no board, or more than one possible board, oxipin says so.
3. **Offline first.** Registry and templates are embedded; nothing is downloaded without saying so.
4. **Transparency.** `--dry-run` shows the actions that would be executed.
5. **Stateless.** No daemon; each command is one process.

Out of scope: package manager, build system, HAL, parallel project format. Raspberry Pi boards running Linux (Pi 4, Pi 5) are also out of scope.

## 3. Boards and systems

Linux, Windows and macOS are supported from the first release.

A board may support several flashing methods. Each method is one backend.

| Boards | Methods |
| --- | --- |
| ESP32 | `espflash`; also `probe-rs` on chips with USB-JTAG |
| AVR ATmega (Uno, Nano, Mega) | `avr` |
| Raspberry Pi Pico (RP2040, RP2350) | `probe-rs` with a probe, `uf2` in BOOTSEL |
| STM32 | `probe-rs` with a probe or on-board ST-Link, `dfu` with USB DFU (Black Pill) |
| nRF | `probe-rs` |

- Port names (`COM3`, `/dev/ttyUSB0`, `/dev/cu.*`) are never hard-coded.
- `doctor` checks what is specific to each system: udev rules on Linux, USB drivers on Windows.
- CI and every build step are validated on all three systems.

Common boards **not covered** by version 1.0, and why:

| Boards | Reason | Way in later |
| --- | --- | --- |
| ATmega32u4 (Leonardo, Micro) | its bootloader needs a reset by opening the port at 1200 baud | the `avr` backend plus that step |
| SAMD (Zero, MKR), SAM (Due), Renesas (Uno R4) | other HAL, other bootloaders | one sketch crate and one method per family |
| megaAVR (Nano Every), ATtiny | not in the HAL chosen for AVR, or too small for the layer | when `avr-hal` covers them |
| ESP8266 | outside `esp-hal` | not planned |
| Teensy | proprietary loader protocol | not planned |

A chip known to `probe-rs` can still be added by the user as a board without the sketch layer (section 7), if they provide the template.

## 4. Commands

| Command | Role |
| --- | --- |
| `oxipin new <name> --board <id> [--sketch]` | Create a project |
| `oxipin init --board <id> [--sketch]` | Adopt an existing Cargo project |
| `oxipin board list [<word>]` | List supported boards, or those whose `id` or chip contains the word |
| `oxipin board info <id>` | Chip, target, methods and functions (ADC, Wi-Fi, CAN…) |
| `oxipin lib search <word>` | Find a tested driver and suggest `cargo add` |
| `oxipin detect [--deep]` | List connected boards |
| `oxipin compile [--release]` | Compile (alias `build`) |
| `oxipin flash [--release]` | Compile and flash |
| `oxipin monitor [--baud <n>]` | Show serial or RTT output |
| `oxipin run [--release]` | `flash` then `monitor` |
| `oxipin debug [--dap]` | GDB server (default) or DAP |
| `oxipin erase` | Erase flash memory |
| `oxipin doctor [--fix]` | Check and repair the environment |
| `oxipin version` | Version of oxipin and of the JSON protocol |
| `oxipin completion <shell>` | Print the completion script (`bash`, `zsh`, `fish`, `powershell`) |

Each command is written `oxipin <command>` or `cargo oxipin <command>`.

Global options: `--board`, `--via <method>`, `--port`, `--probe`, `--json`, `--no-input` (JSON mode: do not read stdin), `--dry-run`, `--verbose`, `--yes`, `--timeout <duration>` (`ms`, `s`, `m`; no limit by default). In a workspace, `-p <member>` selects the firmware.

`detect --deep` queries the chip, which may reset the board. `doctor --fix` asks for confirmation before any change to the system. For `add`, `test` or `clean`, use Cargo.

What `doctor` checks, limited to the project's board when run inside a project:

| Check | Scope | Fix offered |
| --- | --- | --- |
| rustup, minimum Rust version, compilation target | all | `rustup target add`, toolchain install |
| Xtensa toolchain | ESP32, S2, S3 | `espup install` |
| nightly, `rust-src`, avr-gcc | AVR | rustup; system package shown, not installed silently |
| Flashing tool and its minimum version | methods of the board | install command for the system |
| Port and USB access (udev rules, groups) | Linux | rules file, shown before it is written |
| WinUSB driver | Windows, `dfu` and some probes | instructions only |
| `.cargo/config.toml`, profiles, `memory.x` against the registry | project | corrected file, shown before it is written |

## 5. User project

### 5.1 Typical flow

```bash
oxipin board list
oxipin new blink --board esp32c3-rust-devkit
cd blink
oxipin doctor --fix   # reads the project to know what to install
oxipin run            # the first build needs internet access
```

### 5.2 Layout

```
blink/
├── Cargo.toml
├── rust-toolchain.toml   # if the chip needs a specific toolchain (AVR, Xtensa)
├── .cargo/config.toml
├── build.rs              # if the chip needs it
├── memory.x              # if the chip needs it
└── src/main.rs
```

`Cargo.toml`:

```toml
[package]
name = "blink"
version = "0.1.0"
edition = "2024"

[package.metadata.oxipin]
board = "esp32c3-rust-devkit"   # the only required field
# via = "espflash"              # optional: written by `new --via`

[package.metadata.oxipin.monitor]
baud = 115200

[[bin]]
name = "blink"
test = false      # avoids rust-analyzer errors in no_std
bench = false
```

`.cargo/config.toml`, generated by oxipin:

```toml
[build]
target = "riscv32imc-unknown-none-elf"

[target.riscv32imc-unknown-none-elf]
runner = "espflash flash --monitor --chip esp32c3"
rustflags = ["-C", "link-arg=-Tlinkall.x"]
```

Generation rules:

- A target containing a dot is written **without quotes**: `[target.thumbv8m.main-none-eabihf]`. This goes against TOML intuition, but cargo splits the target name on dots. Tested with cargo 1.97.0 and 1.99.0 (`cargo build -v`, marker rustflag): applied without quotes, silently ignored with `"…"` and with `'…'`. An ignored section loses the linker script, giving unusable firmware. CI repeats this test for every supported Rust version.
- ESP32 firmware must contain an application descriptor: the template's `main.rs` calls `esp_bootloader_esp_idf::esp_app_desc!()`, and in a sketch the `esp32` crate's `main!` does it. espflash 4.7.0 refuses an `esp-hal` image without it (read in its source).
- **Method of the project**: the runner and the log channel are fixed when the project is generated. They follow `via`, recorded by `new --via <method>` or `init --via <method>`; without `via`, the first of `methods` that needs no external probe and has a runner (`espflash`, `avr`, `uf2`), and `probe-rs` if there is none. A Pico therefore gets `uf2` by default, and `probe-rs` with `new --via probe-rs`.
- **Log channel**: RTT if the project's method is `probe-rs`, serial for the others. It is compiled into the firmware, so `monitor` and `run` always read the project's channel, even when the board is flashed another way. To change it, change `via`: `doctor` reports the runner and log dependencies that no longer match, and `doctor --fix` proposes the change.
- AVR needs a nightly pinned in `rust-toolchain.toml` with `rust-src`, the `avr-none` target, `build-std = ["core"]`, `-C target-cpu=<part>`, `panic = "abort"` and avr-gcc as linker. The `main` made by `main!` must be placed in the section `.init9`: otherwise the linker silently removes it and the board does nothing (seen in the trials, with avr-libc 2.3.2). CI checks that `main` is in the ELF.
- Cortex-M needs `-Tlink.x`, `--nmagic` and a critical-section implementation. RP2040 needs a `.boot2` section and RP2350 a `.start_block` section in `memory.x`: without them the chip does not start the firmware.
- Every template defines the panic handler (SKETCH.md, rule 6).
- On AVR, oxipin compares the size with `memory` after linking (section 9.2), because the part of flash held by the bootloader is not known to the linker.
- Templates also set `opt-level = "s"` in the `dev` profile, so that the program fits in AVR memory.

By default the code is ordinary `no_std` Rust using the board's HAL. The board is the source of truth: `doctor` reports a configuration that contradicts it.

### 5.3 Sketch layer (optional)

`--sketch`, with `new` or `init`, adds a simpler way of writing: one function for setup, one for each iteration. `init` never overwrites an existing `src/main.rs`: it prints the lines to put in it.

Generated `src/main.rs`:

```rust
#![no_std]
#![no_main]
mod board;
mod panic;     // panic handler, from the template
mod sketch;
```

`src/board.rs`, generated from the registry entry (section 7), names the pins and buses of the board. Pins and peripherals are written exactly as the HAL names them: `PC13`, `GPIO7`, `PIN_25`, `P0_13`, `PB5`.

```rust
oxipin_sketch::board! {
    led: PC13 (active low),
    a0: PA0,
    d2: PB12,
    d9: PB4 (pwm TIM3 CH1),
    i2c: I2C1 { sda: PB7, scl: PB6 };
    hal { }
}
```

`hal { }` is the place to name the peripherals and pins wanted with the HAL's own types (SKETCH.md, section 6.2).

The macro defines `pub struct Board`, one typed field per line, plus the fields every board has (SKETCH.md, section 2). It also starts the HAL and, on families that need it (nRF), relies on the interrupt bindings of the family crate. Everything is a field, never a method of `Board`: once a pin has been taken out, Rust refuses any method call on the partially moved `board`. A user-defined board therefore works in a sketch with data only.

**A pin is declared once.** Real boards often wire one pin to two functions: on the Uno, `PB5` is both the LED and the SPI clock. The registry says which one is active (field `inactive`, section 7); the others are written as comments, ready to be swapped:

```rust
oxipin_sketch::board! {
    led: PB5 (active high),
    a4: PC4,
    a5: PC5,
    serial: USART0 { tx: PD1, rx: PD0 },
    // d13: PB5,                                     // instead of led
    // i2c: TWI { sda: PC4, scl: PC5 },              // instead of a4, a5
    // spi: SPI { sck: PB5, mosi: PB3, miso: PB4 },  // instead of led, d11, d12
}
```

(Excerpt.) Declaring a pin twice, in the board or in `hal`, is a compile error naming it: ``the name `PB5` is defined multiple times``. `board!` declares each name in a private module for this purpose; without that, Rust only says "use of moved value" (both tried).

Once generated, the file belongs to the user: oxipin never rewrites it, and `doctor` reports differences from the registry.

`src/sketch.rs`, the only file to write (approved form: functions and explicit state, no DSL):

```rust
use oxipin_sketch::prelude::*;
use crate::board::Board;

struct State { led: Output }

fn setup(board: Board) -> State {
    State { led: board.led.output() }
}

fn loop_step(state: &mut State) {
    state.led.toggle();
    delay_ms(500);
}

oxipin_sketch::main!(setup, loop_step);
```

The layer relies on `embedded-hal` (GPIO, delays, I2C, SPI, PWM), on `embedded-io` (serial) and on family-specific code for the rest (analog, time, interrupts). The API is described in [SKETCH.md](SKETCH.md).

```mermaid
flowchart TB
    reg["boards.toml"] -->|"generated once by oxipin"| board["src/board.rs<br/>pins and buses, board! macro"]
    sketch["src/sketch.rs<br/>setup and loop_step"] --> board
    sketch -->|"common API"| fam["family crate<br/>esp32, rp, stm32, nrf or avr"]
    board --> fam
    sketch -.->|"board.hal, not portable"| hal["family HAL"]
    fam --> api["api crate<br/>traits and code without HAL"]
    fam --> hal
    hal --> chip(["chip"])
```

**A sketch project cannot target another chip with `--board`.** The chip is the project's chip; asking for another one is refused (code 5).

**One HAL per family, one crate per family.** Templates and sketch crates use the same HAL:

| Crate | Chips | HAL |
| --- | --- | --- |
| `esp32` | ESP32 family | `esp-hal` |
| `rp` | RP2040, RP2350 | `embassy-rp`, blocking API |
| `stm32` | STM32 | `embassy-stm32`, blocking API |
| `nrf` | nRF | `embassy-nrf`, blocking API |
| `avr` | ATmega | `atmega-hal`, from the `avr-hal` repository |

```
crates/sketch/
├── api/      shared traits, `main!` and `board!` macros; no HAL
├── esp32/  rp/  stm32/  nrf/  avr/
```

Why these HALs: `esp-hal` 1.x (`riscv-rt` 0.16) and `rp235x-hal` 0.3 (`riscv-rt` 0.12) both declare `links = "riscv-rt"` and cannot be resolved in one graph (reproduced with cargo 1.97.0 and 1.99.0). `embassy-rp` 0.10, `embassy-stm32` 0.6, `embassy-nrf` 0.11 and `esp-hal` 1.2.3 resolve and compile in one workspace with Rust 1.99.0 (trial E1, section 17).

Why separate crates anyway: a project downloads only its own family, each family follows its HAL's release pace, and AVR's nightly requirement stays isolated. Chips of one family are selected by Cargo feature, set by the template.

**AVR is not published on crates.io.** `atmega-hal` exists only as a Git repository, and crates.io refuses a crate with a Git dependency. The `avr` crate is therefore used from oxipin's own repository, by tag, with `atmega-hal` pinned to a commit.

`esp-hal` marks its ADC and GPIO interrupt handlers as unstable: they may change in a minor version. The `esp32` crate therefore pins the minor version of `esp-hal`.

The generated project imports its family crate under the name `oxipin_sketch` (Cargo dependency renaming), so `sketch.rs` stays the same.

### 5.4 Workspaces

```
station/
├── Cargo.toml     # workspace and profiles
├── protocol/      # shared no_std library
├── sensor/        # ESP32 firmware
└── display/       # Pico firmware
```

- **Target**: Cargo reads `.cargo/config.toml` from the current directory. oxipin therefore runs cargo from the member's directory.
- **Profiles**: only the root ones count. `new`, `init` and `doctor` put the required settings there; they apply to all members.
- **Firmware choice**: with several firmwares and no `-p`, oxipin lists them and does not guess.
- **One firmware at a time**: oxipin always builds a single member. `cargo build --workspace` is not supported, because targets and exclusive chip features differ between members.
- **Mixed families**: a workspace shares a single resolution. The HALs of 5.3 resolve together. If the user adds a conflicting crate (for example `rp235x-hal` next to `esp-hal`), oxipin explains the conflict and suggests the family's HAL or separate workspaces.

### 5.5 Editors

rust-analyzer reads the project natively. In a workspace with several targets, open each firmware as its own folder.

## 6. Libraries

Libraries are crates added with `cargo add`. A driver written for `embedded-hal` can work on several chips. oxipin has no package manager.

It embeds a list of drivers, `libs.toml`:

```toml
[[lib]]
crate = "ssd1306"
keywords = ["oled", "display"]
bus = "i2c"
tested = []        # a board is added only after a real test
```

`oxipin lib search oled` shows the drivers and the boards they were tested on, then suggests `cargo add`.

Limits: some drivers still use `embedded-hal` 0.2 and need an adapter. C++ libraries cannot be used directly.

## 7. Board registry

`boards.toml` is embedded in the binary. Users extend it with their own `boards.toml`, placed in their system's configuration directory.

```toml
schema = 1

[[board]]
id = "weact-blackpill-f411"
chip = "STM32F411CEUx"
target = "thumbv7em-none-eabihf"
methods = ["probe-rs", "dfu"]   # in order of preference
template = "stm32f4"
memory = { flash = "512K", ram = "128K" }
led = { pin = "PC13", active = "low" }
usb = [{ vid = 0x0483, pid = 0xDF11, mode = "bootloader" }]
dfu = { address = 0x08000000 }
pins = { a0 = "PA0", d2 = "PB12", d9 = "PB4" }
i2c = { dev = "I2C1", sda = "PB7", scl = "PB6" }
pwm = { d9 = "TIM3.CH1" }        # d9 is the name of a pin above
functions = ["adc", "pwm", "i2c", "spi", "uart", "usb", "i2s", "rtc", "dma", "watchdog", "temperature", "encoder"]
```

The Uno R3, complete:

```toml
[[board]]
id = "uno-r3"
chip = "ATmega328P"
target = "avr-none"
methods = ["avr"]
template = "atmega328p"
memory = { flash = 32256, ram = "2K" }   # 32 KB minus the 512-byte bootloader
led = { pin = "PB5" }
usb = [
    { vid = 0x2341, pid = 0x0043 }, { vid = 0x2341, pid = 0x0001 },
    { vid = 0x2A03, pid = 0x0043 }, { vid = 0x2341, pid = 0x0243 },
    { vid = 0x1A86, pid = 0x7523 },      # CH340, used by many clones and other boards
]
avr = { programmer = "arduino", part = "atmega328p", baud = 115200, clock = 16000000 }
pwm = { d3 = "OC2B", d5 = "OC0B", d6 = "OC0A", d9 = "OC1A", d10 = "OC1B", d11 = "OC2A" }
serial = { dev = "USART0", tx = "PD1", rx = "PD0" }
i2c = { dev = "TWI", sda = "PC4", scl = "PC5" }
spi = { dev = "SPI", sck = "PB5", mosi = "PB3", miso = "PB4" }
inactive = ["d13", "i2c", "spi"]
functions = ["adc", "pwm", "i2c", "spi", "uart", "watchdog", "temperature", "storage"]

[board.pins]
d2 = "PD2"
d3 = "PD3"
d4 = "PD4"
d5 = "PD5"
d6 = "PD6"
d7 = "PD7"
d8 = "PB0"
d9 = "PB1"
d10 = "PB2"
d11 = "PB3"
d12 = "PB4"
d13 = "PB5"
a0 = "PC0"
a1 = "PC1"
a2 = "PC2"
a3 = "PC3"
a4 = "PC4"
a5 = "PC5"
```

`programmer` is the name avrdude gives to the bootloader protocol. The first four USB identifiers, the programmer and the size come from ravedude's board list; the CH340 one is to be confirmed on a clone.

| Field | Required | Type and values |
| --- | --- | --- |
| `schema` (root) | yes | integer, `1` |
| `id` | yes | `[a-z0-9-]+`, unique within a file |
| `chip` | yes | string, name known to the backend |
| `target` | yes | Rust target triple |
| `methods` | yes | non-empty list without repeats of `espflash`, `probe-rs`, `avr`, `uf2`, `dfu`; debugging is available when `probe-rs` is listed |
| `template` | yes | name of a directory in `templates/` |
| `memory` | yes | `flash`, `ram`: integer in bytes, or string with `K` (1024) or `M` (1024²); `flash` excludes what a bootloader occupies |
| `led` | no | `pin` (string), `active` = `high` (default) or `low` |
| `usb` | no | list of `{ vid, pid, mode }`; `vid`, `pid` 16-bit integers; `mode` = `serial` (default), `bootloader` or `probe` |
| `avr` | with method `avr` | `programmer`, `part` (strings), `clock` (CPU frequency in hertz: delays and serial speed depend on it), `baud` (integer, optional), `chip_erase` (boolean, default `true`) |
| `dfu` | with method `dfu` | `address` (32-bit integer) |
| `pins` | no | table: sketch name (`[a-z][a-z0-9_]*`) to chip pin, as named by the family's HAL |
| `pwm` | no | table: name in `pins` or `led` to a value of the form given in SKETCH.md, section 4.2 (`TIM3.CH1`, `PWM_SLICE4.B`, `PWM0`, `CH0`, `OC1A`); each value appears once, and outside AVR so does each timer, slice or block |
| `i2c`, `spi`, `serial` | no | `dev` (peripheral) and pins: `sda`, `scl`; `sck`, `mosi`, `miso`; `tx`, `rx`. Further buses are numbered: `i2c1`, `spi1`, `serial1`… up to 9 |
| `pixels` | no | WS2812 LEDs: `pin`, `count` (integer), `dev` (`RMT`, `PIO0`, `SPI2`, `PWM1`…; absent on AVR) |
| `inactive` | no | names of `pins`, `led`, buses or `pixels` that `board.rs` writes as comments, because they share a pin with an active one |
| `functions` | built-in boards: yes | what the board offers, from a closed list: `adc`, `dac`, `pwm`, `i2c`, `spi`, `uart`, `usb`, `wifi`, `ble`, `ieee802154`, `touch`, `pio`, `can`, `i2s`, `ethernet`, `rtc`, `dma`, `rng`, `watchdog`, `temperature`, `encoder`, `camera`, `psram`, `storage`. Shown by `board info`; changes nothing in the generated code |

Rules:

- An unknown field, a wrong type, a value outside the list, an unknown `schema` or a repeated `id` within a file rejects the whole file (code 1, `invalid_file`).
- A user board with a built-in `id` replaces the **whole** entry, with no field-by-field merge, and oxipin reports it. It is validated before being activated; if it is invalid, the command fails (`invalid_file`) without silently falling back to the built-in board.
- A board file contains data, never commands to run.
- `avr` or `dfu` without the matching method, or the method without its table, rejects the file.
- Two boards whose bootloader speed differs (old and new Nano) are two entries with two `id`s.
- Among the **active** entries (`led`, `pins`, buses, `pixels`), a chip pin and a peripheral appear once; otherwise the file is rejected and the message names both entries. An entry in `inactive` must exist and must share a pin with an active one.
- `pins`, `pwm`, `pixels`, `i2c`, `spi` and `serial` only feed `board.rs`; without them the board still works outside the sketch layer.
- `memory` gives sizes only; the start addresses belong to the template.
- A VID/PID can be shared: `303A:1001` is common to the ESP32-C3, C6, S3 and H2.

| What is added | What is needed |
| --- | --- |
| Board with an already supported chip | Data in `boards.toml` |
| New chip of a known family | Data, a template, and a Cargo feature in the family's sketch crate |
| New family or flashing method | Code: backend, template, sketch crate |

## 8. Code architecture

```
oxipin/
├── boards.toml
├── libs.toml
├── templates/
└── crates/
    ├── oxipin-cli/        # oxipin and cargo-oxipin binaries
    ├── sketch/            # optional layer, compiled into the firmware
    └── oxipin-core/src/
        ├── board/         # registry and detection
        ├── project.rs     # reads, creates and adopts projects
        ├── job.rs         # resolves board, method, port or probe
        ├── compile.rs     # drives cargo
        ├── flash.rs
        ├── monitor.rs
        ├── debug.rs
        ├── doctor.rs
        ├── library.rs
        ├── version.rs
        ├── execute.rs     # executes actions
        ├── event.rs       # messages sent to the interface
        ├── error.rs
        └── backend/       # espflash, probe_rs, avr, uf2, dfu
```

```mermaid
flowchart TB
    user(["User"]) -->|"arguments"| cli
    client(["Editor, script, CI"]) <-->|"JSON lines"| cli
    cli["oxipin-cli<br/>arguments, rendering, exit code"] -->|"calls"| core
    core -.->|"events"| cli
    subgraph core["oxipin-core"]
        direction TB
        resolve["board, project, job<br/>detect and resolve"] --> chain["compile, flash, monitor, debug<br/>chain the steps"]
        chain -->|"asks for actions"| backend["backend<br/>describes, runs nothing"]
        chain --> execute["execute<br/>only place that starts processes"]
    end
    execute --> cargo["cargo"]
    execute --> tools["espflash, probe-rs, avrdude,<br/>picotool, dfu-util"]
    tools --> hw(["Board"])
    chain <-->|"serial or RTT"| hw
```

Only the main paths are drawn; `doctor`, `library` and the registry files are left out. The sketch layer is not in this picture: it is compiled into the firmware and shares no code with oxipin (section 5.3).

### 8.1 Responsibilities

| Module | Does | Does not |
| --- | --- | --- |
| `oxipin-cli` | Arguments, text and JSON rendering, confirmations, exit code | No business logic |
| `board` | Load the registry, detect | Choose on the user's behalf |
| `project` | Read the workspace; create and adopt projects | Overwrite a source file |
| `job` | Resolve board, method, port or probe | Start processes, find the ELF |
| `compile` | Describe the cargo call, return the ELF as an `Artifact` | Choose the board |
| `backend` | Build actions | Execute them |
| `execute` | Start, stream, stop processes | Decide what to run |
| `flash`, `monitor`, `debug` | Chain compile, backend and execution | Know about a specific family |
| `doctor` | Diagnose, propose a fix | Change anything without confirmation |

### 8.2 Dependency rules

1. `oxipin-cli` depends on `oxipin-core`, never the reverse.
2. `oxipin-core` prints nothing and never exits the process.
3. Backends do not depend on each other.
4. Sketch crates do not depend on `oxipin-core`.
5. No process is started through a shell.

## 9. Execution flow

1. Read the project (`cargo metadata --no-deps --offline`, read-only).
2. Detect serial ports (`serialport`), probes (`probe-rs`) and USB devices (`nusb`).
3. Resolve a `Job`: board, flashing method, monitor channel, port or probe. Priority: option, environment variable, project, detection.
4. Compile; cargo's JSON output gives the ELF path (`Artifact`).
5. The backend builds the list of actions from the `Job` and the `Artifact`.
6. `core` executes them, or prints them with `--dry-run`.

For `oxipin run`:

```mermaid
flowchart TB
    start(["oxipin run"]) --> project["Read the project"]
    project -->|"none, or unknown board"| e2["code 2"]
    project --> detect["Detect ports, probes, USB"]
    detect --> job["Resolve the Job<br/>method: section 9.1"]
    job -->|"nothing found"| e3["code 3"]
    job -->|"several possible"| e4["code 4"]
    job -->|"other board"| e5["code 5"]
    job -->|"method not supported"| e7["code 7"]
    job --> compile["Compile"]
    compile -->|"compilation error"| e1["code 1"]
    compile --> wait{"Bootloader<br/>needed and absent?"}
    wait -->|"yes"| boot["Say which button to press,<br/>wait for the board"]
    boot --> flash["Flash"]
    wait -->|"no"| flash
    flash -->|"tool failure"| e1
    flash --> back["Wait for the board to return"]
    back --> monitor["Monitor"]
    monitor -->|"Ctrl+C or close"| ok(["code 0"])
```

At any stage, `--timeout` ends the command with code 124; before the monitor, a cancellation ends it with code 1. A missing tool or target gives code 6.

`compile` skips steps 2, 5 and 6: it only needs the board. Resolution comes before compilation so that a missing board is reported at once.

A board in bootloader mode has no serial port, hence the USB scan: `2E8A:0003` (RP2040), `2E8A:000F` (RP2350), `0483:DF11` (STM32 in DFU). The last one is common to all STM32: the board then comes from the project or from `--board`.

Resolution rules:

- No board (code 3): the error suggests checking the (data) cable, the driver and port permissions.
- Several boards (code 4): list them and ask for `--port` or `--probe`.
- `board`, `via`, `port` and `probe` each follow this priority. An empty environment variable is ignored.
- A serial port **matches** a board when its VID/PID is in the board's `usb` list. A matching port is used without asking, even if other boards share the identifier.
- A port matching other boards but not the selected one is refused (code 5).
- An unknown identifier never counts as present. The error lists the port and suggests `--port`, which accepts it. USB-serial bridges common on a board (CP210x, CH340) belong in its `usb` list.
- Chip different from the project's: `flash` refuses. This check is only possible if the chip can be identified (probe, `--deep` or the flasher's own check).
- A probe identifies itself, not the board behind it. A single connected probe is accepted when the board is known.

### 9.1 Choosing the method

These rules apply to `flash`, `run` and `erase`. They are applied in order; the first that matches decides. The **requested method** is the first defined among `--via`, `OXIPIN_VIA` and the project's `via`.

| # | Situation | Decision |
| --- | --- | --- |
| 1 | Requested method not in the board's `methods` | code 7 |
| 2 | `--probe` given with a `--via` other than `probe-rs` | code 2 |
| 3 | `--probe` given | `probe-rs`, or code 7 if the board lacks it |
| 4 | Requested method | that method |
| 5 | One method has its device present, or `--port` is given and the board has `espflash` or `avr` | that method |
| 6 | Several methods, same physical USB device (ESP32-C3: serial and JTAG) | first in `methods` |
| 7 | Several methods, distinct devices | code 4, asks for `--via` |
| 8 | No device present, board known, `uf2` or `dfu` available | that method; wait for the bootloader |
| 9 | Otherwise | code 3 |

The same rules as a decision tree; the table prevails if they differ:

```mermaid
flowchart TB
    r1["1. Requested method<br/>missing from the board?"] -->|"yes"| x7(["code 7"])
    r1 -->|"no"| r2["2. --probe with another<br/>--via than probe-rs?"]
    r2 -->|"yes"| x2(["code 2"])
    r2 -->|"no"| r3["3. --probe given?"]
    r3 -->|"yes"| m3(["probe-rs, or code 7<br/>if the board lacks it"])
    r3 -->|"no"| r4["4. Method requested?"]
    r4 -->|"yes"| m4(["that method"])
    r4 -->|"no"| r5["5. One method present, or --port<br/>with espflash or avr?"]
    r5 -->|"yes"| m5(["that method"])
    r5 -->|"no"| r6["6, 7. Several methods present?"]
    r6 -->|"same USB device"| m6(["first in methods"])
    r6 -->|"distinct devices"| x4(["code 4, asks for --via"])
    r6 -->|"none present"| r8["8. Board known,<br/>uf2 or dfu available?"]
    r8 -->|"yes"| m8(["that method,<br/>wait for the bootloader"])
    r8 -->|"no"| x3(["9. code 3"])
```

"Device present" means a matching serial port for `espflash` and `avr`, a probe for `probe-rs`, a USB device in bootloader mode for `uf2` and `dfu`. With `uf2`, `dfu` and `probe-rs`, `--port` only chooses the monitor's port.

Once the method is known: several devices for it give code 4; no device means waiting for `uf2` and `dfu`, code 3 for the others.

The other commands do not choose:

- `debug` always uses `probe-rs`; code 7 if the board lacks it.
- `monitor` reads the channel of the project's method (section 5.2), or of `--via` if given. It never asks for the bootloader.

Example: a running Pico without a probe exposes at most its own serial port, so rule 8 applies: oxipin says to hold BOOTSEL, then waits. If a probe is plugged in, rule 5 flashes through it, and `run` still reads the serial port the firmware was compiled for.

### 9.2 Reading cargo's output

oxipin runs `cargo build --message-format=json` and turns its messages into its own:

- **Errors and warnings** become `diagnostic` events. The position is that of the primary mark. If it lies in a macro, oxipin follows the chain of expansions up to the first file of the project: without this, a mistake in `board.rs` would be reported inside the sketch crate (tried). Without any file of the project, the message has no position. Paths are made absolute from the workspace root.
- **ELF path**: the `executable` field of the final message.
- **Size**, read in the ELF by oxipin: flash is the sum of the loaded sections that have content, RAM that of the writable sections, `.data` counting in both. The stack is not included. On ESP32, part of the code also runs from RAM: the figure is a minimum. On AVR, the EEPROM and fuse sections are ignored.
- A program larger than `memory` gives the `too_large` error, before any flashing. On a chip with less than 8 KB of RAM, oxipin warns above 75 %, since the stack needs the rest. A linker that detects the overflow first gives the same error when its message is recognised, `compile_failed` otherwise.

## 10. Backends and execution

Three things are distinct: **writing** the firmware (backend), **reading** its messages (channel) and **debugging** (server).

```rust
trait Backend {
    fn capabilities(&self) -> Capabilities;
    fn flash(&self, job: &Job, artifact: &Artifact) -> Result<Vec<Action>>;
    fn erase(&self, job: &Job) -> Result<Vec<Action>>;
    fn channel(&self, job: &Job, artifact: Option<&Artifact>) -> Result<Channel>;
    fn debug(&self, job: &Job, mode: DebugMode) -> Result<CommandSpec>;
}

enum Action {
    WaitForDevice { usb: UsbId, hint: String, timeout: Option<Duration> },
    ElfToBin { elf: PathBuf, bin: PathBuf },
    Run(CommandSpec),
}

struct CommandSpec { program: PathBuf, args: Vec<OsString>, cwd: PathBuf, env: Vec<(OsString, OsString)> }

enum Channel { Serial { port: PortSelector, baud: u32 }, Rtt { probe: ProbeSelector, chip: String, elf: Option<PathBuf> } }
```

`CommandSpec` is an immutable description; only `execute.rs` turns it into a `std::process::Command`, including for cargo. The one exception is the read-only `cargo metadata` call in `project.rs`. `flash` and `erase` come from the backend of the flashing method, `channel` from the backend of the project's method, `debug` from `probe-rs`. Without an ELF, RTT text is shown but `defmt` logs cannot be decoded. An unsupported function produces code 7.

### 10.1 Execution

| Topic | Rule |
| --- | --- |
| Order | actions run one after another; the first failure stops everything |
| Tool streams | stdout and stderr read in parallel and emitted as `log`; tool stdin closed |
| Tool exit code | non-zero: `tool_failed`, with the program and its code |
| Waiting for a device | emits `bootloader_needed`; no limit unless `--timeout` |
| Deadline exceeded | `--timeout` covers the whole command; processes stopped cleanly, `timeout` error, code 124 |
| Cancellation (Ctrl+C, or `{"cmd":"cancel"}` in JSON mode) | the running tool and its children are asked to stop, then killed after 2 s (proposed); `flash` and `erase` end as `cancelled` (code 1) and warn that the board may be partially written |
| End of stdin in JSON mode | never interrupts a compile, wait, flash or erase; ends `monitor` and `debug` (PROTOCOL.md, section 7) |
| Monitor and debugger | long sessions outside the action list; cancelling them is a normal end (code 0) |
| Disconnection while monitoring | `device_removed`, wait, `device_added`, reopen |
| `--dry-run` | shows actions, channel or server command, without opening a port or running any of them; only `cargo metadata` is called. The ELF path is the expected one, since nothing is compiled |

### 10.2 Guarantees per backend

| Backend | Precondition | Tool | Artifact | `erase` |
| --- | --- | --- | --- | --- |
| espflash | serial port | espflash | ELF | yes |
| probe-rs | probe | probe-rs | ELF | yes |
| avr | serial port | avrdude | ELF | no (code 7) |
| uf2 | board in BOOTSEL | picotool | ELF | yes |
| dfu | board in DFU | dfu-util | BIN | yes, to be tried on a board |

Planned commands. Subcommands and options were checked in each tool's source or documentation. **None has been run on a board** (trial E3).

| Backend | Flash | Erase | Checked in |
| --- | --- | --- | --- |
| espflash | `espflash flash --non-interactive --chip <chip> --port <port> <elf>` | `espflash erase-flash --port <port>` | espflash 4.7.0 source |
| probe-rs | `probe-rs download --chip <chip> --probe <probe> <elf>`, then `probe-rs reset` | `probe-rs erase --chip <chip> --probe <probe>` | probe-rs-tools 0.32.0 source |
| avr | `avrdude -p <part> -c <programmer> -P <port> [-b <baud>] [-D] -U flash:w:<elf>:e` | — | avrdude manual for the ELF format; values from ravedude's board list |
| uf2 | `picotool load -v -x -t elf <elf>` | `picotool erase` | picotool README |
| dfu | `dfu-util -a 0 -d 0483:df11 -s <address>:leave -D <bin>` | `-s :mass-erase:force` | dfu-util page and source |

The ELF has no file extension, hence `-t elf` and `:e`. avrdude reads ELF only when built with libelf: `doctor` checks it. avrdude 8.3 read and verified a trial ELF with its `dryrun` programmer, without a board. `-D` is passed when `chip_erase = false`. `ElfToBin` is done by oxipin itself. The debug server is `probe-rs gdb` or `probe-rs dap-server`.

`cargo run` without oxipin uses the runner written in `.cargo/config.toml`: `espflash flash --monitor`, `probe-rs run`, `picotool load -v -x -t elf`, or `ravedude` for AVR. The choice is described in section 5.2.

Minimum tool versions will be set after testing and checked by `doctor`.

| Backend | Families | Monitor channel (planned) | Debug (planned) |
| --- | --- | --- | --- |
| espflash | ESP32 | serial | no: use `--via probe-rs` if USB-JTAG |
| probe-rs | STM32, RP2040, RP2350, nRF, ESP32 with USB-JTAG | RTT | GDB or DAP |
| avr (avrdude) | ATmega | serial | no |
| uf2 (picotool) | Pico without probe | USB serial | no |
| dfu (dfu-util) | STM32 with USB DFU | USB serial | no |

AVR is the most fragile case: nightly, avr-gcc and avrdude. For DFU, the board must be in bootloader mode (BOOT0); on Windows the WinUSB driver is required.

## 11. Integrations and JSON output

With `--json`, oxipin serves editors, interfaces, scripts and CI. Messages, fields, events, lifecycle and compatibility are defined **only** in [PROTOCOL.md](PROTOCOL.md). `compile` works with no board connected. A service mode (gRPC) is not planned.

oxipin is a command only. Any program can drive it through this output, without linking to its code: everything a command does in a terminal is available in JSON (`completion` excepted). How to build such a client is in PROTOCOL.md, section 12.

## 12. Edge cases

| Case | Behaviour |
| --- | --- |
| Board needs bootloader mode | `flash` and `run` say which button, then wait for the board |
| Reboot after flashing over USB | `run` waits for the serial port before `monitor` |
| `--board` with a different chip from the project | refused (code 5) |
| Port busy | error naming the port and suggesting to close the other monitor |
| Access to the port refused | `port_denied`, with the group or udev rule to add |
| Program too large for the chip | refused before flashing, with both sizes |
| Uno: opening the port restarts the program | normal, the board is wired this way; said once by `monitor` |
| Board unplugged during `monitor` | reported, then waits for it to return; Ctrl+C quits |
| Unknown VID/PID (clone) | shows the identifier; choose with `--port` and `--board` |

In JSON mode, waits emit an `event`; they end with the device, `cancel`, Ctrl+C or `--timeout`. Scripts and CI should always pass `--timeout`.

## 13. Errors

Each message says what happened, why and what to do. In JSON it also carries a stable identifier.

| Code | Meaning |
| --- | --- |
| 0 | Success |
| 1 | Execution failure |
| 2 | Command misused |
| 3 | No board |
| 4 | Several possible boards |
| 5 | Board incompatible with the project |
| 6 | Missing tool or target |
| 7 | Function not supported by the board |
| 124 | `--timeout` deadline exceeded (GNU `timeout` convention) |

## 14. Tests

| Level | Content |
| --- | --- |
| Unit | Detection with simulated ports, resolution, registry |
| Backends | Actions produced, without hardware |
| Protocol | Shape of JSON messages |
| Templates | Each generated project compiles for its target; the ELF has the right architecture, an entry point and a code section at the flash addresses of the template |
| Hardware | Each backend tried on a real board before each release |

## 15. Contributing

### 15.1 Adding a board

1. Add the entry to `boards.toml`.
2. Check VID/PID and memory on the board or its datasheet.
3. Compile the generated project.
4. State in the pull request what was tried on hardware.

### 15.2 Adding a backend

1. Create `backend/<name>.rs` and implement `Backend`.
2. Test the actions produced.
3. Add the checks to `doctor`.
4. Add a template and, if needed, a sketch crate.
5. Update the tables in sections 3 and 10.

### 15.3 Acceptance criteria for a contribution

- `cargo fmt`, `cargo clippy` with no warnings and `cargo test` pass on all three systems.
- The principles of section 2 and the rules of section 8.2 are respected.
- Documentation is up to date.
- What was not tried on hardware is stated.

### Changing the architecture

A change to a principle, a module boundary, the project format, the JSON protocol or an exit code goes through a written proposal (issue, then a record in `docs/adr/`), accepted before the code.

## 16. Expected qualities of an open project

### Repository files

`README.md`, `LICENSE-MIT`, `LICENSE-APACHE`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, `CHANGELOG.md`, `AGENTS.md` (instructions for AI assistants), `docs/adr/`, issue and pull request templates.

### Security

- Compiling a project runs its build scripts: only compile projects you trust.
- Arguments never go through a shell.
- Board files contain no commands.
- `doctor --fix` shows each change and asks for confirmation; it does not elevate to administrator without saying so.
- Vulnerabilities are reported privately.

### Compatibility and versions

- SemVer. Before 1.0, every breaking change is announced in the CHANGELOG.
- The following are contracts: commands and options, `[package.metadata.oxipin]`, `boards.toml`, the JSON protocol, exit codes, the `oxipin-sketch` API.
- The minimum Rust version is declared and tested in CI.
- A project generated by one version stays buildable with later ones: its dependencies are pinned in its `Cargo.lock`.

### External tools

`doctor` checks the minimum version of each tool. Tested versions are listed with each release.

### Releases

Binaries for all three systems, with checksums, and `cargo install`. A release is published only after the hardware tests of section 14.

### Messages and documentation

Documentation is in English only. Tool messages and code are in English too.

### Privacy

No telemetry.

### Performance

The thresholds in [SRS.md](SRS.md) are goals, not measurements. Proposed method: a reference Linux CI runner named in the repository, `release` binary, 20 warm runs, median. oxipin's own time is measured by replacing cargo and the tools with dummy programs. `detect` is measured with a board connected.

## 17. Build order

The order does not reduce the scope: it sets the dependencies between pieces of work.

The first release takes, **for the Uno R3 only**, the part of steps 1 to 8 that this board needs: everything except `init`, `completion`, `debug`, `erase` and `lib search`, and with every part of a complete starter kit (SKETCH.md, section 4.12). Its issues are in [v1.md](../v1.md). The other families then follow the same steps.

Trials, because a failure would change this document. State on 27 December 2026, Rust 1.99.0 on Linux:

| Trial | Question | Result |
| --- | --- | --- |
| E1 | Do the HALs compile, four of them in one workspace? | **passed**: ESP32-C3, RP2040, RP2350, STM32F411, nRF52840 in one workspace; ATmega328P apart, with nightly-2026-10-31 |
| E2 | Does the same `sketch.rs` build for every family? | **passed at build level** for the six chips, linking included |
| E3 | Do the commands of 10.2 work on one board per method? | **to do**, needs boards |
| E4 | Does cancelling stop the tool and its children on Windows? | **to do** |
| E5 | Can the `avr` crate be published on crates.io? | **no**: see 5.3 |
| E6 | Do interrupts, ADC, PWM, SPI, buffered serial reading and `board.hal` fit the contracts of SKETCH.md on every family? | **passed at build level** for the six chips; behaviour, latency and accuracy **to do** on boards |
| E7 | Does storage fit beside the program, on STM32F4 with its large sectors too? | **to do**, before step 9 |
| E8 | Do Xtensa chips (ESP32, S3) build with the toolchain installed by espup? | **to do**, before step 4 |
| E9 | Can Wi-Fi be offered behind blocking calls? | **to do**, before `oxipin-wifi` |
| E10 | Does a complete starter kit fit the Uno: timers, 2 KB of RAM, existing drivers? | **passed in a simulator** (simavr), with avr-gcc 16.2.0; wiring and electronics **to do** on a board |

The E6 sketch, built with `opt-level = "s"`, takes 31 to 43 KB of flash on RP, STM32 and nRF, 90 KB on ESP32-C3, and 0.8 to 2.4 KB of static RAM, stack excluded. The detail by function, and what was not tried, is in [SKETCH.md](SKETCH.md), section 9. No firmware has run on a board.

| Step | Content | Validated when |
| --- | --- | --- |
| 1 | registry, `board`, `detect`, `version` | the connected board shows up |
| 2 | project, `compile`, `flash` | a blink runs |
| 3 | `monitor`, `run` | logs are displayed |
| 4 | `new`, `init`, `doctor`, `completion` | a new project runs on a clean machine |
| 5 | `debug`, `erase` | a breakpoint works |
| 6 | sketch layer: GPIO, time, serial, `board.hal` | reference programs 1, 2, 3, 5 and 14 run on ESP32, Pico and Uno |
| 7 | I2C, SPI, `lib search` | programs 7 and 8 |
| 8 | ADC, PWM, interrupts, `Servo`, `Encoder`, `pulse_in`, parts of the starter kits | programs 4, 6, 9, 11 and 15 to 19 |
| 9 | storage, `Pixels`, watchdog, temperature, sleep, DAC, USB | programs 10, 12 and 13 |
| after 1.0 | `oxipin-wifi`, `oxipin-ble`, families of section 3 | their own specification |

The JSON event format is fixed from step 1.

## 18. Open decisions

Everything else in these documents is settled until a trial contradicts it. These points need the author's agreement, because they commit the project; the proposal applies until then.

| Question | Proposal |
| --- | --- |
| Reference boards, one per backend and family | ESP32-C3-DevKitM-1 and ESP32-DevKitC (Xtensa) with `espflash`; Raspberry Pi Pico and Pico 2 with `uf2`, then with a probe; WeAct Black Pill F411 with `dfu` and ST-Link; nRF52840-DK with `probe-rs`; Uno R3 with `avr` |
| Mandatory and desired requirements, thresholds | as in [SRS.md](SRS.md) |

Decided by the author on 27 December 2026: license `MIT OR Apache-2.0`, as most crates used; files generated by `new` under MIT-0.

Settled by proposal in this version, and open to objection: extra commands ([COMMANDS.md](COMMANDS.md)), no async in the sketch layer and radio in separate crates (SKETCH.md, section 5.2), uncovered boards (section 3), messages and code in English.
