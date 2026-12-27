# oxipin — Command coverage

Which command answers each need, and what is left to existing tools. Options and roles are defined in [ARCHITECTURE.md](ARCHITECTURE.md), section 4.

Statuses: **specified** (described in the architecture, not coded), **left to a tool** (oxipin adds nothing), **not planned**. No command is implemented yet.

## Boards and projects

| Need | Command | Status |
| --- | --- | --- |
| See connected boards | `detect` | specified |
| List supported boards | `board list` | specified |
| Search supported boards | `board list <word>` | specified |
| Show a board's details and functions | `board info` | specified |
| Create a project | `new`, `new --sketch` | specified |
| Attach a board to an existing project | `init --board` | specified |
| Keep project settings | `[package.metadata.oxipin]` | specified: one configuration per project |
| Archive a project | `git archive` | left to a tool |

## Build, flash and debug

| Need | Command | Status |
| --- | --- | --- |
| Compile | `compile` | specified |
| Flash | `flash` (`--via` for the method) | specified |
| Read and write to the board | `monitor`, `run` | specified |
| Debug, check debug support | `debug`, `doctor` | specified |
| Erase flash memory | `erase` | specified |
| Install a bootloader | — | not planned in 1.0: needs a second programmer and sets fuses, where a mistake can lock the chip; use avrdude directly |
| Clean the build | `cargo clean` | left to a tool |

## Environment and libraries

| Need | Command | Status |
| --- | --- | --- |
| Check and install targets and tools | `doctor`, `doctor --fix` | specified |
| Remove or upgrade toolchains | rustup, espup | left to a tool |
| Find a driver | `lib search` | specified |
| Show driver examples | `lib search` | specified: gives the crate name; examples are on its docs.rs page |
| Add, remove, list, update, download libraries | `cargo add`, `remove`, `tree`, `update`, `fetch` | left to a tool |

## From another program

| Need | Command | Status |
| --- | --- | --- |
| Drive oxipin from an editor, an interface or a script | `--json`, [PROTOCOL.md](PROTOCOL.md), section 12 | specified |

## The tool itself

| Need | Command | Status |
| --- | --- | --- |
| Set a default port, probe or registry | — | not planned: project settings and `OXIPIN_*` variables are enough, `boards.toml` is found at a fixed place |
| Shell completion | `completion <shell>` | specified |
| Version of oxipin and of the JSON protocol | `version` | specified |
| Permanent service | — | not planned: each command is one process |
