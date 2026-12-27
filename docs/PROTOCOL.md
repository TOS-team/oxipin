# oxipin — JSON protocol and configuration

Protocol version 1. **This document is the only normative definition of the JSON structures**; other documents refer to it without redefining them. Nothing is implemented yet.

## 1. Transport

- With `--json`, stdout contains only UTF-8 JSON objects, one per line.
- A line is at most 64 KiB; `log` and `serial_data` are split as needed.
- Every command ends with a single `result` or `error` message.
- No question is asked. A confirmation required without `--yes` gives the `confirmation_required` error.

## 2. Conventions

| Notation | Meaning |
| --- | --- |
| `field?` | optional; absent when it has no value, never `null` |
| `path` | string, native absolute path; a non-UTF-8 path gives the `io` error |
| `id` | string, board identifier |
| `hex16` | string of four uppercase hexadecimal digits |
| `usb` | `{ "vid": hex16, "pid": hex16 }` |

## 3. Messages

All carry `v` (integer, `1`) and `type`.

| `type` | Fields |
| --- | --- |
| `progress` | `stage`, `status`, `percent?` (integer, 0 to 100), `name?` (string) |
| `log` | `source` (tool name or `oxipin`), `stream` (`stdout`, `stderr`), `text` (string) |
| `event` | `name`, `data` (object) |
| `result` | `data` (object) |
| `error` | `id`, `code` (integer), `message` (string), `hint?` (string), `details?` (object) |

`stage`: `resolve`, `compile`, `wait`, `flash`, `erase`, `monitor`, `debug`, `doctor`. `status`: `started`, `done`, `failed`.

```json
{"v":1,"type":"progress","stage":"compile","status":"started"}
{"v":1,"type":"log","source":"cargo","stream":"stderr","text":"Compiling blink v0.1.0"}
{"v":1,"type":"result","data":{"board":"esp32c3-rust-devkit","elf":"/p/blink/target/riscv32imc-unknown-none-elf/debug/blink","size":{"flash":89846,"flash_max":4194304,"ram":2408,"ram_max":409600}}}
{"v":1,"type":"error","id":"timeout","code":124,"message":"Timeout of 60s exceeded","details":{"stage":"wait","timeout_ms":60000,"partial_write":false}}
```

## 4. Events

| `name` | `data` |
| --- | --- |
| `device_added`, `device_removed` | a `Device` (section 5) |
| `bootloader_needed` | `vid` (`hex16`), `pid` (`hex16`), `hint` (string) |
| `channel_opened`, `channel_closed` | `channel` (`serial`, `rtt`), `port?`, `baud?` (integer) |
| `diagnostic` | `level` (`error`, `warning`), `message` (string), `code?` (string, such as `E0382`), `file?` (`path`), `line?`, `column?`, `end_line?`, `end_column?` (integers from 1, columns in characters), `rendered` (string, full text of the compiler) |
| `serial_data` | `b64` (standard Base64 with padding), `channel`; direction board to client |
| `debug_ready` | `mode` (`gdb`, `dap`), `address` (string) |

A compiler message is sent once, as a `diagnostic`, and not repeated as a `log`. `file`, `line` and `column` are present together or not at all; how they are found is in ARCHITECTURE.md, section 9.2.

```json
{"v":1,"type":"event","name":"diagnostic","data":{"level":"error","message":"mismatched types","code":"E0308","file":"/p/blink/src/sketch.rs","line":12,"column":30,"end_line":12,"end_column":33,"rendered":"error[E0308]: mismatched types\n…"}}
{"v":1,"type":"event","name":"channel_opened","data":{"channel":"serial","port":"COM3","baud":115200}}
{"v":1,"type":"event","name":"serial_data","data":{"b64":"AP8KgA==","channel":"serial"}}
{"v":1,"type":"event","name":"bootloader_needed","data":{"vid":"0483","pid":"DF11","hint":"Hold BOOT0, then press RESET"}}
```

`AP8KgA==` carries the bytes `00 FF 0A 80`, which are not valid UTF-8.

## 5. Common objects

| Object | Fields |
| --- | --- |
| `Device` | `mode` (`serial`, `bootloader`, `probe`), `candidates` (list of `id`), `port?`, `probe?` (string), `usb?`, `chip?` (with `--deep`) |
| `Board` | `id`, `chip`, `target`, `methods` (list, in order of preference), `memory` `{flash, ram}` in bytes, `origin` (`builtin`, `user`) |
| `Capabilities` | `flash`, `erase`, `monitor`, `debug` (booleans) |
| `Function` | `name` (closed list of ARCHITECTURE.md, section 7, field `functions`), `access` (`sketch`, `crate`, `hal`), `wired` (list of the `board.rs` fields giving access to it, possibly empty) |
| `Size` | `flash`, `flash_max`, `ram`, `ram_max` (integers, bytes) |
| `Library` | `crate`, `keywords` (list), `bus`, `tested` (list of `id`) |
| `Check` | `name`, `status` (`ok`, `missing`, `outdated`, `error`), `found?`, `required?`, `hint?` |
| `Fix` | `check` (name), `description`, `applied` (boolean) |
| `Action` | `kind` = `wait_for_device` (`vid`, `pid`, `hint`), `elf_to_bin` (`elf`, `bin`) or `run` (`program`, `args`, `cwd`, `env` object) |

## 6. `data` of the `result` message

| Command | Fields |
| --- | --- |
| `new`, `init` | `path` (`path`), `board` (`id`), `files` (list of `path`) |
| `board list` | `boards` (list of `Board`) |
| `board info` | `board` (`Board`), `capabilities` (object: method to `Capabilities`), `functions` (list of `Function`) |
| `lib search` | `libraries` (list of `Library`) |
| `version` | `version` (string), `protocol` (integer) |
| `detect` | `devices` (list of `Device`) |
| `compile` | `board`, `elf`, `size` (`Size`) |
| `flash` | `board`, `elf`, `size` (`Size`), `backend` |
| `erase` | `board` |
| `monitor`, `run`, `debug` | `reason` (`closed`, `eof`, `cancelled`, `server_exited`) |
| `doctor` | `checks` (list of `Check`), `fixes` (list of `Fix`) |
| with `--dry-run` | `actions` (list of `Action`), `channel?` `{channel, port?, baud?}` |

`completion` prints a shell script, not JSON: with `--json` it gives the `bad_arguments` error.

```json
{"v":1,"type":"result","data":{"version":"0.1.0","protocol":1}}
{"v":1,"type":"result","data":{"devices":[{"mode":"serial","port":"/dev/ttyACM0","usb":{"vid":"303A","pid":"1001"},"candidates":["esp32c3-rust-devkit"]}]}}
{"v":1,"type":"result","data":{"reason":"closed"}}
```

## 7. Inputs (stdin) and lifecycle

| Input | Effect |
| --- | --- |
| `{"cmd":"send","b64":"…"}` | sends the bytes to the board |
| `{"cmd":"close"}` | requested close, `reason` = `closed` |
| `{"cmd":"cancel"}` | cancels the command, at any stage |
| end of stdin | closed by the client, `reason` = `eof`; `monitor`, `run` and `debug` only |

Once the channel or server is open, `close` and end of stdin close it, release resources and end the command with a `result`. `cancel` and Ctrl+C give `reason` = `cancelled`. `debug` gives `server_exited` if the server stops by itself successfully, `tool_failed` otherwise. An invalid input produces a `log` and is ignored. A board disconnection does not end the monitor.

During a compilation, device wait, flash or erase:

- **End of stdin is ignored.** `oxipin flash --json </dev/null` must succeed: CI and subprocesses often close stdin.
- `cancel` and Ctrl+C stop the command with the `cancelled` error; `details.partial_write` says whether the board may be partially written.
- In `run`, `close` or end of stdin received before the channel opens lets the flash finish; the command then ends with `closed` or `eof` without monitoring.

With `--no-input`, stdin is not read at all: a listener without input ends through Ctrl+C or `--timeout`.

| Stage | `monitor` | `run` | `debug` |
| --- | --- | --- | --- |
| Start | `progress` `monitor` `started`, `channel_opened` | messages of `flash`, then of `monitor` | `progress` `debug` `started`, `debug_ready` |
| During | `serial_data`, `device_*` | same | `log` |
| Inputs | `send`, `close`, `cancel` | `cancel`; `send` after flashing; `close` | `close`, `cancel` |
| End | `channel_closed`, `result` | same | `result` |

Example: `oxipin run --json` on a Pico that must first enter its bootloader. `log` messages are left out.

```mermaid
sequenceDiagram
    participant C as Client
    participant O as oxipin
    participant B as Board
    C->>O: start oxipin run --json
    O-->>C: progress resolve started, done
    O-->>C: progress compile started, done
    O-->>C: progress wait started
    O-->>C: event bootloader_needed
    B->>O: appears in BOOTSEL mode
    O-->>C: progress wait done
    O-->>C: progress flash started
    O->>B: write the firmware
    O-->>C: progress flash done
    O-->>C: progress monitor started
    B->>O: serial port returns
    O-->>C: event channel_opened
    loop until close, cancel or end of stdin
        B->>O: bytes
        O-->>C: event serial_data
        C->>O: cmd send
        O->>B: bytes
    end
    C->>O: cmd close
    O-->>C: event channel_closed
    O-->>C: result, reason closed
```

## 8. Maximum duration (`--timeout`)

- Format: strictly positive integer followed by `ms`, `s` or `m` (`500ms`, `60s`, `5m`). Otherwise: `bad_arguments`.
- No limit by default.
- The deadline runs from the start of the command and covers compilation, device waits, flashing, monitoring and debugging.
- On expiry: started processes are stopped, channels closed, and the command ends with the `timeout` error (exit code 124, the convention of GNU `timeout`), including for `monitor`, `run` and `debug`.
- `details`: `stage`, `timeout_ms` (integer), `partial_write` (`true` if writing to the board may have been interrupted).
- A script that only wants to listen for a while accepts code 124. `details.stage` = `monitor` shows that listening had started.

```bash
code=0
oxipin monitor --json --no-input --timeout 5m || code=$?
[ "$code" -eq 124 ] || exit 1
```

## 9. Errors

| Code | Identifiers |
| --- | --- |
| 1 | `compile_failed`, `too_large`, `tool_failed`, `port_busy`, `port_denied`, `port_lost`, `invalid_file`, `already_exists`, `confirmation_required`, `io`, `internal`, `cancelled` |
| 2 | `bad_arguments`, `no_project`, `unknown_board`, `ambiguous_member` |
| 3 | `no_device` |
| 4 | `several_devices` |
| 5 | `board_mismatch` |
| 6 | `tool_missing`, `target_missing` |
| 7 | `unsupported` |
| 124 | `timeout` |

`too_large`: `details` holds the `Size`. `port_busy`, `port_denied` and `port_lost`: `details.port`. `tool_failed`: `details.program`, `details.exit_code?`.

## 10. Compatibility

- Same `v`: adding an optional field, an event name, a command, an error identifier.
- `v` increases: field removed or renamed, type or meaning changed, field becoming required, value added to `type`, `stage`, `status` or `channel`.
- A client ignores unknown fields and events, and handles an unknown error identifier according to `code`. It rejects a `v` higher than its own.

## 11. Configuration

| Item | Location |
| --- | --- |
| User boards | Linux: `$XDG_CONFIG_HOME/oxipin/boards.toml` (default `~/.config`); macOS: `~/Library/Application Support/oxipin/boards.toml`; Windows: `%APPDATA%\oxipin\boards.toml` |
| Project settings | `[package.metadata.oxipin]`: `board`, `via?`, `monitor.baud?` |
| Environment variables | `OXIPIN_BOARD`, `OXIPIN_VIA`, `OXIPIN_PORT`, `OXIPIN_PROBE` |

Priority: option, environment variable, project, detection.

## 12. Building a client

A client is any program that starts oxipin: an editor, an interface, a script. It needs nothing else than this document. The commands run in the project's folder, with `--json`.

| To do | Command |
| --- | --- |
| Check compatibility, once at start | `version`: refuse a `protocol` higher than the one known |
| Offer a choice of boards | `board list`, `board info <id>` |
| Create a project | `new <name> --board <id> --sketch`; `files` gives what was created |
| Check the code | `compile`: `diagnostic` events give the errors, `result` the sizes |
| Upload | `flash --port <port>` |
| Read and write the serial port | `monitor --port <port> --baud <n>`, with `send` and `close` |
| Follow the ports | `detect`, repeated every 2 s or so |
| Prepare the machine | `doctor`; `doctor --fix --yes` only after the user has agreed in the client |

Rules:

1. **One command uses the port at a time.** Before `flash`, send `close` to the monitor and wait for the end of its process; the port is then free. Do not run `detect --deep` meanwhile.
2. The end is the `result` or `error` message, confirmed by the exit code. A process ending without either has crashed: keep its stderr.
3. To stop, send `cancel` and wait for the end. Kill the process only if it has not ended after 5 s, and say that the board may be partly written.
4. Read stdout without waiting: a client that stops reading ends up blocking oxipin.
5. Decode `serial_data` as bytes: a character may be split between two messages.
6. Show `message` and `hint` as they are; decide on `id`, never on the text.
7. A diagnostic in `board.rs` is often placed on the first line of the macro: look for the name quoted in the message, such as `PB5`.
8. Two compilations of the same project wait for each other: cargo locks its folder.

```mermaid
sequenceDiagram
    participant C as Client
    participant M as oxipin monitor
    participant F as oxipin flash
    C->>M: cmd close
    M-->>C: result, then end of process
    C->>F: start flash --port
    F-->>C: progress, diagnostic, log
    F-->>C: result with sizes
    C->>M: start monitor again
    M-->>C: channel_opened
```
