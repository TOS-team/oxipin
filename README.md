# oxipin

<picture align="center">
  <source media="(prefers-color-scheme: dark)" srcset="assets/logo/oxipin-logo-dark.svg">
  <img src="assets/logo/oxipin-logo.svg" alt="oxipin" width="360">
</picture>

**From code to board.**

One command-line tool for embedded Rust: detect, create, compile, flash, monitor and debug, on ESP32, Raspberry Pi Pico, STM32, nRF and AVR boards.

> **Status: design phase.** Nothing is implemented yet. The commands below describe the target.

## Why

Each chip family has its own flashing tool, configuration and pitfalls. oxipin drives those tools (espflash, probe-rs, avrdude, picotool, dfu-util) behind the same commands, without replacing them or Cargo.

- **A normal Cargo project.** `cargo build` works without oxipin, and so does `cargo run`, except for DFU flashing.
- **No guessing.** With no board, or several possible ones, oxipin says so.
- **Offline first.** Boards and templates are embedded; nothing is downloaded silently.
- **Ready for scripts and interfaces.** Everything is available in JSON: `--json`, `--dry-run`, `--timeout` and stable exit codes.
- **Optional sketch layer.** `setup` and `loop_step` functions, for a gentle start in Rust.

## Planned usage

```bash
oxipin board list
oxipin new blink --board esp32c3-rust-devkit
cd blink
oxipin doctor --fix   # check and install what the board needs
oxipin run            # compile, flash, then monitor
```

## Supported boards (planned)

| Boards | Flashing methods |
| --- | --- |
| ESP32 | espflash, probe-rs with USB-JTAG |
| Raspberry Pi Pico (RP2040, RP2350) | probe-rs, BOOTSEL |
| STM32 | probe-rs, USB DFU |
| nRF | probe-rs |
| AVR ATmega (Uno, Nano, Mega) | avrdude |

Linux, Windows and macOS are targeted from the first release.

## Documentation

| Document | Content |
| --- | --- |
| [V1](v1.md) | First release: the Uno R3, as a list of issues |
| [ARCHITECTURE](docs/ARCHITECTURE.md) | Design, board registry, execution flow, build order. Start here |
| [SRS](docs/SRS.md) | Requirements and acceptance |
| [COMMANDS](docs/COMMANDS.md) | Which command answers each need |
| [PROTOCOL](docs/PROTOCOL.md) | JSON messages and configuration |
| [SKETCH](docs/SKETCH.md) | Sketch layer API |
| [CODE-REFERENCE](docs/CODE-REFERENCE.md) | Signatures, types and tests to write |

## Contributing

See [ARCHITECTURE](docs/ARCHITECTURE.md), section 15. A change to the design is agreed in the documents before the code.

## License

Licensed under either the [MIT license](LICENSE-MIT) or the [Apache License 2.0](LICENSE-APACHE), at your option (`MIT OR Apache-2.0`).

Unless you state otherwise, any contribution you submit for inclusion is licensed the same way, without other conditions.
