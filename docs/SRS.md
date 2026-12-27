# oxipin — Software Requirements Specification (SRS)

Gérard Yaogo · 27 December 2026 · Version 1.7, under validation

Structure based on ISO/IEC/IEEE 29148. No requirement has been verified yet.

## 1. Introduction

### 1.1 Purpose
This document defines what oxipin must do and how to verify it. It is authoritative on required behaviour; other domains are listed in ARCHITECTURE.md ("Which document is authoritative"). A contradiction is corrected in every affected document.

### 1.2 Scope
oxipin is a command-line tool for embedded Rust: detect, create, compile, flash, monitor, debug, with an optional sketch layer. Other programs can drive it through its JSON output. It is not a package manager, a build system, a HAL or a parallel project format.

### 1.3 Definitions

| Term | Meaning |
| --- | --- |
| Board | Hardware described by a registry entry |
| Backend | Module producing the actions of a flashing method |
| Sketch | Program written with the optional layer |
| Probe | SWD or JTAG debugging hardware |
| Firmware | Program running on the board |

### 1.4 References
ARCHITECTURE.md, SKETCH.md, COMMANDS.md, CODE-REFERENCE.md, PROTOCOL.md. The first release, v1.md, takes a subset of these requirements.

## 2. Overall description

### 2.1 Context
oxipin drives cargo, rustup, espup, espflash, probe-rs, picotool, ravedude, avrdude and dfu-util.

### 2.2 Users

| User | Need |
| --- | --- |
| Beginner in embedded development | Run a program without configuring |
| Embedded Rust developer | Unify commands without losing Cargo |
| Integrator (editor, interface) | Stable machine output |
| CI or test bench operator | Runs without questions, exit codes |
| Contributor | Clear rules and boundaries |

### 2.3 Environment
Linux, Windows and macOS. Internet access is needed to install tools and download dependencies.

### 2.4 Assumptions and dependencies
External tools remain available. rustup is installed. Some boards need a driver, access rights, a probe or a button press.

## 3. Requirements

Priority: **M** mandatory, **S** desired. Verification: **T** automated test, **H** hardware trial, **I** inspection.

### 3.1 Boards and detection

| ID | Requirement | Prio. | Verif. |
| --- | --- | --- | --- |
| DET-01 | The system shall embed a registry of supported boards. | M | T |
| DET-02 | The user shall be able to add a board, or entirely replace a board with the same `id` without merging fields, through a `boards.toml` file; the replacement shall be reported. | M | T |
| DET-03 | A board file shall contain only data; any unknown field shall be rejected. | M | T |
| DET-04 | `detect` shall list serial ports, probes and USB devices in bootloader mode. | M | T,H |
| DET-05 | When a USB identifier matches several boards, the system shall list them all without choosing one. | M | T |
| DET-06 | `detect --deep` shall identify the chip and warn that it may reset the board. | M | H |
| DET-07 | `board list`, with an optional search word, and `board info` shall show boards, their methods and the capabilities of each. | M | T |
| DET-08 | No port name shall be hard-coded. | M | I |
| DET-09 | A board file that does not match the schema of ARCHITECTURE.md (section 7) shall be rejected entirely, with the cause. | M | T |
| DET-10 | An invalid user definition shall make the command fail, with no silent fallback to the built-in board. | M | T |
| DET-11 | A board shall list its flashing methods in order of preference, with the parameters each one needs. | M | T |
| DET-12 | `board info` shall list the functions of the board (ADC, DAC, CAN, Wi-Fi…) and, for each, whether it is reached through the sketch layer, a crate or the HAL. | M | T |

### 3.2 Projects

| ID | Requirement | Prio. | Verif. |
| --- | --- | --- | --- |
| PRJ-01 | `new` shall create a complete Cargo project for the requested board. | M | T |
| PRJ-02 | `init` shall adopt an existing project without overwriting any source file. | M | T |
| PRJ-03 | `new` shall not overwrite an existing directory. | M | T |
| PRJ-04 | A generated project shall compile with `cargo build` without oxipin. | M | T |
| PRJ-05 | A generated project shall flash with `cargo run` without oxipin, except for DFU. | M | H |
| PRJ-06 | The board shall be recorded in `[package.metadata.oxipin]`, `board` being the only required field. | M | T |
| PRJ-07 | A target containing a dot shall be written without quotes in `.cargo/config.toml`. | M | T |
| PRJ-08 | AVR and Xtensa projects shall declare their toolchain in `rust-toolchain.toml`. | M | T |
| PRJ-09 | In a workspace, the system shall run cargo from the member's directory. | M | T |
| PRJ-10 | With several firmwares and no `-p`, the system shall list them and stop. | M | T |
| PRJ-11 | Required profiles shall be placed at the workspace root. | M | T |
| PRJ-12 | A dependency conflict between families shall be explained, with a solution. | S | T |
| PRJ-13 | The runner and log channel of a generated project shall match its flashing method, chosen with `--via` or by the default rule of ARCHITECTURE.md, section 5.2. | M | T |
| PRJ-15 | `monitor` and `run` shall read the channel compiled into the project, whatever the flashing method. | M | T |
| PRJ-16 | When two functions of a board share a pin, the generated `board.rs` shall activate one and write the other as a comment. | M | T |
| PRJ-14 | A generated ESP32 project shall contain the application descriptor required by espflash. | M | T |

### 3.3 Compile, flash and erase

| ID | Requirement | Prio. | Verif. |
| --- | --- | --- | --- |
| FLA-01 | `compile` shall work with no board connected. | M | T |
| FLA-02 | `flash` shall compile then flash with the selected method's backend. | M | H |
| FLA-03 | Resolution shall follow: option, environment variable, project, detection. | M | T |
| FLA-04 | `flash` shall refuse a chip identified as different from the project's. | M | T,H |
| FLA-05 | If the board must enter bootloader mode, the system shall say how, then wait for it. | M | H |
| FLA-06 | `--dry-run` shall show the actions without running them or modifying the board; only the read-only `cargo metadata` call is allowed. | M | T |
| FLA-07 | `erase` shall erase flash memory when the backend allows it. | M | H |
| FLA-08 | An unsupported function shall produce code 7. | M | T |
| FLA-09 | No external command shall go through a shell. | M | T |
| FLA-10 | Cancelling a flash or erase shall stop the running tool and warn that the board may be partially written. | M | T,H |
| FLA-11 | A port or probe identified as a different board from the selected one shall be refused. | M | T |
| FLA-14 | A serial port with an unknown identifier shall be used only when given with `--port`, and shall be named in the error otherwise. | M | T |
| FLA-15 | `compile` and `flash` shall report the flash and RAM used and available. | M | T |
| FLA-16 | A program larger than the board's memory shall be refused before flashing, with both sizes. | M | T |
| FLA-12 | The flashing method shall be chosen by the rules of ARCHITECTURE.md, section 9.1, and be selectable with `--via`. | M | T |
| FLA-13 | With no device present, `flash` shall wait only if the board is known and has a bootloader method; otherwise it shall produce code 3. | M | T |

### 3.4 Monitor and debugging

| ID | Requirement | Prio. | Verif. |
| --- | --- | --- | --- |
| MON-01 | Withdrawn: replaced by MON-06 and MON-07. | — | — |
| MON-06 | `monitor` shall display what it receives through the board's channel (serial or RTT). | M | H |
| MON-07 | `monitor` shall send the board what the user types, when the channel allows it. | M | H |
| MON-02 | If the board is unplugged, `monitor` shall report it and wait for it to return. | M | T,H |
| MON-03 | `run` shall chain flash and monitor, waiting for the port after a reboot. | M | H |
| MON-04 | `debug` shall provide a GDB server, or DAP with `--dap`, when the board allows it. | M | H |
| MON-05 | `defmt` logs shall be decoded. | S | H |

### 3.5 Environment and libraries

| ID | Requirement | Prio. | Verif. |
| --- | --- | --- | --- |
| ENV-01 | `doctor` shall check tools, their versions, targets and project consistency. | M | T |
| ENV-02 | `doctor` shall check udev rules on Linux and USB drivers on Windows. | M | H |
| ENV-03 | `doctor --fix` shall ask for confirmation before any system change. | M | T |
| ENV-04 | No download shall happen without being announced. | M | T |
| ENV-05 | `lib search` shall search `libs.toml` and suggest the `cargo add` command. | M | T |
| ENV-06 | A board shall be called tested for a library only after a real trial. | M | I |

### 3.6 Command interface and protocol

| ID | Requirement | Prio. | Verif. |
| --- | --- | --- | --- |
| INT-01 | Every command shall be available as `oxipin` and `cargo oxipin`. | M | T |
| INT-02 | With `--json`, stdout shall contain only single-line JSON messages carrying `v` and `type`. | M | T |
| INT-03 | Every JSON command shall end with exactly one `result` or `error` message. | M | T |
| INT-04 | In JSON mode, the system shall never wait for a human answer to a question. | M | T |
| INT-05 | Exit codes shall be those of ARCHITECTURE.md, section 13. | M | T |
| INT-06 | Every error message shall say what happened, why and what to do. | M | I |
| INT-07 | The JSON monitor shall carry all 256 byte values without loss, in both directions. | M | T |
| INT-09 | End of stdin shall end an interactive command with a final message. | M | T |
| INT-11 | `{"cmd":"close"}` and end of stdin shall close the monitor, release resources and end the command with a distinct reason. | M | T |
| INT-12 | `--timeout` shall accept durations in `ms`, `s` and `m`; without it, no limit applies. | M | T |
| INT-13 | On expiry, the system shall stop started processes, including device waits, and return the `timeout` error with exit code 124. | M | T,H |
| INT-14 | End of stdin shall never interrupt a compilation, device wait, flash or erase. | M | T |
| INT-15 | In JSON mode, `{"cmd":"cancel"}` shall cancel the running command. | M | T |
| INT-16 | With `--no-input`, a JSON command shall not read stdin. | M | T |
| INT-10 | Every JSON message shall conform to the schemas of PROTOCOL.md, the only normative definition. | M | T |
| INT-08 | Withdrawn: replaced by INT-17 and INT-18. | — | — |
| INT-19 | In JSON mode, each compiler error shall carry its file, line and column in the project, even when it comes from a macro. | M | T |
| INT-20 | Everything a command does, `completion` excepted, shall be possible with `--json`, without a terminal and without reading text meant for people. | M | T |
| INT-21 | A sample client using only the documented messages shall run a whole cycle in CI: detect, compile with an error, compile, flash, monitor, cancel. | M | T |
| INT-17 | `version` shall give the version of oxipin and of the JSON protocol. | M | T |
| INT-18 | `completion` shall print a completion script for bash, zsh, fish and PowerShell. | S | T |

### 3.7 Sketch layer

| ID | Requirement | Prio. | Verif. |
| --- | --- | --- | --- |
| SKT-01 | The sketch layer shall be optional. | M | T |
| SKT-02 | The same portable sketch shall compile for the families that have the functions used. | M | T |
| SKT-03 | The layer shall cover GPIO, delays, serial, I2C and SPI. | M | H |
| SKT-04 | The layer shall then cover ADC and PWM. | S | H |
| SKT-05 | The layer shall provide elapsed time and pin interrupts. | S | H |
| SKT-06 | A function missing on a board shall fail at compile time with an explicit message. | M | T |
| SKT-07 | A sketch shall not be able to target another chip with `--board`. | M | T |
| SKT-08 | The layer shall not prevent access to the HAL. | M | I |
| SKT-09 | Withdrawn: replaced by SKT-10 and SKT-11. | — | — |
| SKT-10 | A sketch shall be written as an initialisation function returning an explicit state and a function called on each iteration, with no DSL hiding the state. | M | T,I |
| SKT-11 | Withdrawn: replaced by SKT-15 to SKT-20. | — | — |
| SKT-13 | Pins and buses of a board shall be usable together in one state, taken in any order. | M | T |
| SKT-14 | A common type shall have the same name and methods in every family crate. | M | T |
| SKT-12 | A board defined only by registry data shall be usable in a sketch, through a generated `board.rs` that oxipin never overwrites. | M | T |
| SKT-21 | A pin or peripheral declared twice in `board.rs` shall be refused at compile time with a message naming it. | M | T |
| SKT-15 | Peripherals and pins named in the `hal` clause of `board!` shall be handed to the sketch with the HAL's types; one already used by the board or by the layer shall be refused at compile time. | M | T |
| SKT-16 | An I2C or SPI bus shall be shareable between several drivers, and an I2C failure shall return an error with the same cause on every family, within a bounded time. | M | T,H |
| SKT-17 | No byte received at 115200 baud shall be lost while the 64-byte buffer is not full. | M | H |
| SKT-18 | The layer shall provide the advanced I/O and board control of SKETCH.md, sections 4.3 and 6.1. | S | H |
| SKT-19 | The layer shall provide storage of 1024 bytes and USB keyboard and mouse as optional features. | S | H |
| SKT-22 | On the Uno R3, every part listed in SKETCH.md, section 4.12, shall be usable from a sketch, and a timer conflict between two parts shall return an error. | M | T,H |
| SKT-20 | A published table shall say, for each function and family: absent, compiles, or tried on a board. | M | I |

### 3.8 Performance

| ID | Requirement | Prio. | Verif. |
| --- | --- | --- | --- |
| PER-01 | `board list` shall respond in under 1 s on the reference machine. | S | T |
| PER-02 | `detect` without `--deep` shall respond in under 3 s. | S | H |
| PER-03 | oxipin's own time, excluding external tools, shall stay under 500 ms per compile command. | S | T |

### 3.9 Reliability and security

| ID | Requirement | Prio. | Verif. |
| --- | --- | --- | --- |
| SEC-01 | Invalid input shall produce an error, never a crash. | M | T |
| SEC-02 | Local commands (registry, creation) shall work offline. | M | T |
| SEC-03 | No usage data shall be collected. | M | I |
| SEC-04 | The system shall not elevate its privileges without saying so. | M | I |
| SEC-05 | The risk of code execution when compiling an unknown project shall be documented. | M | I |

### 3.10 Maintainability, portability and open project

| ID | Requirement | Prio. | Verif. |
| --- | --- | --- | --- |
| QUA-01 | CI shall pass on Linux, Windows and macOS. | M | T |
| QUA-02 | Every generated template shall compile in CI for its target and produce an ELF with the right architecture, an entry point and code at the template's flash addresses. | M | T |
| QUA-03 | The core shall neither print nor exit the process. | M | I |
| QUA-04 | Every backend shall have tests of the produced actions, without hardware. | M | T |
| QUA-05 | Before each release, every backend shall pass `flash` and `monitor` (and `debug`, `erase` if offered) on the repository's reference matrix: at least one board per backend, every supported system, tool versions published. | M | H |
| QUA-06 | The minimum versions of Rust and external tools shall be declared. | M | I |
| QUA-07 | Versions shall follow SemVer with a CHANGELOG. | M | I |
| QUA-08 | License, contribution guide, code of conduct and security policy shall be present. | M | I |

## 4. Traceability

| Requirements | Design (ARCHITECTURE.md) |
| --- | --- |
| DET-* | §3, §7, §9 |
| PRJ-* | §5, §9.1 |
| FLA-* | §9, §10 |
| MON-* | §10, §12 |
| ENV-* | §4, §6 |
| INT-* | §11, §13 |
| SKT-* | §5.3 and SKETCH.md |
| PER-* | §16, Performance |
| SEC-* | §16 |
| QUA-* | §8, §14 to §16 |

Each test cites in a comment the identifier it verifies (`// REQ: DET-05`). CI will report mandatory requirements with verification T that have no test.

## 5. Acceptance of version 1.0

- All **M** requirements are verified by the stated method.
- Hardware trial results are published with board, system and versions.

## 6. Points to validate

1. The **M** / **S** classification; until it is changed, section 5 applies.
2. The performance thresholds, proposed without measurement, and the reference machine.
3. The reference boards (ARCHITECTURE.md, section 18).
4. The project's license: decided, `MIT OR Apache-2.0`.

## 7. Change management

An identifier is never reused. A withdrawn requirement stays listed as "withdrawn". Every change goes through a pull request that updates traceability.
