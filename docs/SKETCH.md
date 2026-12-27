# oxipin sketch — Specification

Gérard Yaogo · 27 December 2026 · Proposal to be validated

This document defines the API of the sketch layer: the functions, their behaviour and the families concerned. **Nothing is implemented** beyond throwaway trials: the same sketches built for six chips, and the Uno ones run in a simulator. No sketch has run on a board. Section 9 says what was built and what was not.

## 1. Design rules

1. A pin is a typed object, not a number. Misuse fails at compile time.
2. A function missing on a board fails at compile time, with a clear message.
3. `no_std`, no allocation by default.
4. The code remains Rust: you can always drop down to the HAL.
5. No hidden waiting: anything that blocks says so.
6. A hardware failure returns a `Result`; a failing `unwrap` triggers a panic. What happens next depends on the template's panic handler: message over RTT or serial if a channel is available, blinking LED if there is one, otherwise a silent halt.

Three origins must be distinguished: external traits (`embedded-hal` 1.0, `embedded-io`, `embedded-hal-bus`), convenience methods defined by oxipin, and the family's HAL. The versions used in the trials are in ARCHITECTURE.md, section 5.3. Drivers still on `embedded-hal` 0.2 need an adapter, not provided at this stage.

## 2. Shape of a program (approved)

Functions and explicit state: `setup` builds and returns the state, `loop_step` is called on each iteration. There is no `sketch!` DSL hiding the state; `main!` only does the wiring.

```rust
use oxipin_sketch::prelude::*;
use crate::board::Board;

struct State {
    led: Output,
}

fn setup(board: Board) -> State {
    State { led: board.led.output() }
}

fn loop_step(state: &mut State) {
    state.led.toggle();
    delay_ms(500);
}

oxipin_sketch::main!(setup, loop_step);
```

`Output`, `Input`, `Serial`, `I2c`, `Spi`, `Pwm`, `Analog` and `Watch` have the same name and the same methods in every family. They are oxipin types wrapping those of the HAL, never aliases: `i2c.share()` cannot be added to a HAL type, the nRF I2C type has its own asynchronous `write` that would hide the common one, and the RP types depend on the bus number.

Contract of `main!`: `setup` is called once; `loop_step` is repeated forever with the same state; the program never ends; a panic follows rule 6.

`Board` comes from `src/board.rs`, generated from the registry (ARCHITECTURE.md, section 5.3). Using a name the board lacks is a compile error. The type of a field knows its functions: `analog()` does not exist on a pin without ADC.

| Fields | Present | Use |
| --- | --- | --- |
| names in `pins` | when declared | `board.d2.input()` |
| `led` | when declared | `board.led.output()` |
| `serial`, `i2c`, `spi`, then `serial1`, `i2c1`… | when declared | `board.serial.open(115_200)` |
| `pixels` | when declared | `board.pixels.open()` |
| `rng`, `storage`, `watchdog`, `temperature` | always; `storage` needs its feature | `board.watchdog.start(timeout)` |
| `hal` | always, possibly empty | `board.hal.PIO0` (section 6.2) |

A pin wired to two functions has one active name, the other being a comment in `board.rs` (ARCHITECTURE.md, section 5.3): on the Uno, use either `a4` and `a5`, or `i2c`.

`Board` has fields only, no methods, so they can be taken in any order. Each one can be taken once: using it twice is a compile error.

`set_high()` and `set_low()` set the electrical level. `on()` and `off()` follow the `active` level of the board's LED, so `led.on()` lights it on every board.

## 3. Origins and families

| Origin | Meaning |
| --- | --- |
| oxipin | method or type defined by the sketch layer |
| trait | method of an external trait (`embedded-hal`, `embedded-io`, `embedded-hal-bus`) |
| Rust | the language or `core` is enough, nothing to write |
| crate | existing crate, used directly |

Families: ESP = ESP32, RP = RP2040 and RP2350, STM = STM32, NRF = nRF, AVR = ATmega. "all" means the hardware allows it, **not** that it is written or tried.

### The Uno R3

First board of the project; the names are those printed on it.

| Names | Functions in the layer |
| --- | --- |
| `d0`, `d1` | absent: they are the serial port, shared with USB |
| `d2`, `d3` | digital, `on_edge` |
| `d4`, `d7`, `d8`, `d12` | digital |
| `d3`, `d5`, `d6`, `d9`, `d10`, `d11` | the six PWM pins marked `~`: `pwm(hz)`, or `output()`, `input()` and the rest |
| `led` | the LED marked `L`, on `PB5`; `d13` is the same pin |
| `a0` to `a5` | analog or digital; `a4`, `a5` or `i2c`, not both |

PWM pins go in pairs, one per timer: `d5` and `d6`, `d9` and `d10`, `d3` and `d11`. Two pins of a pair share one frequency (section 4.2); section 4.12 says which parts can be combined. With `spi` active, `led`, `d11` and `d12` are lost and `d10` must stay an output. 2 KB of RAM: avoid large buffers, and keep texts short, since they occupy RAM unless placed in `flash!`.

### What each family offers

**S**: common API of this document. **H**: through the HAL (section 6.2). **C**: through a crate (section 5). **—**: the hardware lacks it. A letter followed by `*` depends on the chip; the exact list per board is given by `oxipin board info`.

| Function | ESP | RP | STM | NRF | AVR |
| --- | --- | --- | --- | --- | --- |
| Digital I/O, edges, time | S | S | S | S | S |
| ADC, PWM, serial, I2C, SPI | S | S | S | S | S |
| Watchdog, storage, chip temperature | S | S | S | S | S |
| Addressable LEDs (WS2812) | S | S | S | S | S |
| Rotary encoder, servo, stepper | S | S | S | S | S |
| Hardware encoder counter | H* | H (PIO) | H | H | — |
| Hardware random generator | S | S | S* | S | — |
| DAC | S* (ESP32, S2) | — | S* | — | — |
| USB keyboard and mouse | S* (S2, S3) | S | S* | S* (nRF52840) | — |
| Wi-Fi | C* (not H2) | C* (W boards) | — | — | — |
| Bluetooth LE | C* (not S2) | C* (W boards) | — | C | — |
| Zigbee, Thread radio (802.15.4) | H* (C6, H2) | — | — | H* (nRF52840) | — |
| ESP-NOW | C | — | — | — | — |
| Touch pins | H* (ESP32, S2, S3) | — | H* | — | — |
| Programmable I/O (PIO) | — | H | — | — | — |
| CAN | H* | H (PIO) | H* | — | — |
| I2S audio | H | H (PIO) | H* | H* | — |
| I2C target | H | H | H | H | H |
| Calendar clock (RTC) | H* | H* (RP2040) | H | — | — |
| DMA | H | H | H | H | — |
| Camera, external RAM (PSRAM) | H* | H* (PSRAM, RP2350) | H* | — | — |

This table comes from knowledge of the chips and from the modules present in the HALs; each cell becomes certain only with its trial program (section 8).

## 4. Language reference

### 4.1 Digital I/O

| Need | API | Origin | Families |
| --- | --- | --- | --- |
| Output | `p.output()` | oxipin | all |
| Input | `p.input()`, `p.input_pullup()` | oxipin | all |
| Input with pull-down | `p.input_pulldown()` | oxipin | ESP, RP, STM, NRF |
| Open-drain output | `p.open_drain()` | oxipin | all, emulated on AVR |
| Change mode at run time | `p.into_input()`, `p.into_output()` return a new object | oxipin | all |
| Set the level | `p.set_high()`, `p.set_low()`, `p.write(bool)`, `p.toggle()` | oxipin | all |
| Drive an LED whatever its wiring | `led.on()`, `led.off()` | oxipin | all |
| Read the level | `p.is_high()`, `p.is_low()` | oxipin | all |
| Choose a pin at run time | array of pins: `[a.output(), b.output()]` | Rust | all |

`Output` and `Input` also implement the `embedded-hal` traits, so any driver accepts them. `toggle()` and `is_set_high()` act on the level last set, not on the level measured on the pin.

### 4.2 Analog and PWM

| Need | API | Origin | Families |
| --- | --- | --- | --- |
| Read a voltage | `p.analog()`, then `a.read() -> u16`, `a.max() -> u16` | oxipin | all |
| Read in millivolts | `a.read_mv() -> u16`, from the nominal reference | oxipin | all |
| PWM output | `p.pwm(hz) -> Result<Pwm, PwmError>` | oxipin | all |
| Duty cycle | `pwm.set_duty_percent(x)`; finer: `pwm.max_duty()`, `pwm.set_duty(x)` | oxipin | all |
| Real frequency | `pwm.frequency() -> u32` | oxipin | all |
| Analog output (DAC) | `p.dac()`, then `dac.write(x)`, `dac.max()` | oxipin | ESP32, S2, some STM |

**ADC.** All pins share one converter, kept by the family crate behind a critical section; `read` blocks for one conversion. The value is raw, from 0 to `max()` (1023 on AVR, 4095 elsewhere): no scaling between boards. Resolution, reference and sampling time are fixed per family; to change them, use the HAL. On ESP32, only pins of ADC1 are offered, because Wi-Fi uses ADC2.

**PWM.** `pwm` exists only on pins with a `pwm` entry in the registry, since a pin alone does not say which timer drives it:

| Family | Registry value | In `board!` | Frequencies |
| --- | --- | --- | --- |
| ESP | `CH0` to `CH5` | `(pwm CH0)` | four different ones at most, shared between pins |
| RP | `PWM_SLICE4.B` | `(pwm PWM_SLICE4 B)` | one per slice |
| STM | `TIM3.CH1` | `(pwm TIM3 CH1)` | one per timer |
| NRF | `PWM0` | `(pwm PWM0)` | one per block |
| AVR | `OC1A` | `(pwm OC1A)` | one per timer, see below |

- Except on AVR, a timer, slice, block or channel drives **one** pin. Several channels on one timer go through the HAL.
- The nearest reachable frequency is used and `frequency()` returns it. `Unreachable` if it is more than twice or less than half the request, or 0; `NoTimer` if an ESP32 has no timer left; `TimerBusy` if an AVR timer already runs at another frequency or for another use.
- Output starts at 0 %. A percentage above 100 is limited to 100; rounding is downwards.
- A pin declared on the wrong timer is refused at compile time, when `pwm` is called.
- A pin with a `pwm` entry keeps `output()`, `input()` and the other functions of a pin; its timer is then unused.

**PWM on ATmega328P**, at 16 MHz. The names are those of the chip's outputs. The first pin opened sets the frequency of its timer:

| Outputs | Uno pins | Reachable frequencies | Steps |
| --- | --- | --- | --- |
| `OC0A`, `OC0B` | `d6`, `d5` | 977 Hz only, since `TC0` also counts `millis` | 256 |
| `OC1A`, `OC1B` | `d9`, `d10` | 1 Hz to 160 kHz, exact to one step | 100 to 65536 |
| `OC2A`, `OC2B` | `d11`, `d3` | 61, 244, 488, 977, 1953, 7812 and 62500 Hz | 256 |

### 4.3 Advanced I/O

| Need | API | Origin | Families |
| --- | --- | --- | --- |
| Tone on a buzzer | `Buzzer::new(pwm_pin)`, `tone(hz)`, `no_tone()` | oxipin | all |
| Measure a pulse | `pulse_in(&mut pin, level, timeout) -> Option<Duration>` | oxipin | all |
| Shift register | `shift_out(&mut data, &mut clock, byte, order)`, `shift_in(..) -> u8` | oxipin | all |
| Servomotor | `Servo::new(pwm_pin) -> Result`, `write(angle)`, `write_us(us)` | oxipin | all |
| Stepper motor | `Stepper::new([pins; 4], steps_per_turn)`, `set_rpm(n)`, `step(i32)` | oxipin | all |
| Rotary encoder | `Encoder::new(a, b) -> Result`, `position() -> i32`, `reset()` | oxipin | all |
| Addressable LEDs | `board.pixels.open()`, then `set(i, (r, g, b))`, `show()` | oxipin | all |

- `Buzzer` makes a square wave by hardware, from 31 Hz up, without occupying the program. On AVR it takes a whole timer: `d3` or `d11`, or `d9` or `d10`.
- `pulse_in` blocks at most `timeout`; `None` without a complete pulse. Its resolution is that of `micros`, 4 µs on AVR; accuracy is to be measured on boards.
- `Servo`: 50 Hz, 0 to 180°, limited beyond; 1000 to 2000 µs by default. On AVR only the 16-bit timer `TC1` suits it: `d9` and `d10`, 0.5 µs per step; another pin does not compile.
- `Stepper::step` blocks until the movement ends.
- `Encoder` counts edges by interrupt and uses two watches (section 4.5). For high speeds, use the hardware counter through the HAL.
- `Pixels` also implements `SmartLedsWrite` (`smart-leds`). It sends through RMT on ESP, PIO on RP, SPI on STM, PWM on NRF. On AVR the CPU sends the bits with interrupts masked, about 30 µs per LED: `millis` may lose time beyond some 30 LEDs. The number of LEDs is fixed in the registry.

### 4.4 Time

| Need | API | Origin | Families |
| --- | --- | --- | --- |
| Wait | `delay_ms(n)`, `delay_us(n)` | oxipin | all |
| Time since start | `millis() -> u64`, `micros() -> u64` | oxipin | all |
| Repeat without blocking | `Every::ms(500)`, then `ready() -> bool` | oxipin | all |

`millis` never goes back and has a 1 ms resolution; that of `micros` depends on the family. Neither is kept through deep sleep. `Every` merges missed periods into one `true` and keeps its phase. A precise periodic hardware timer goes through the HAL.

### 4.5 Interrupts

| Need | API | Origin | Families |
| --- | --- | --- | --- |
| React to an edge | `p.on_edge(pull, edge, f) -> Result<Watch, WatchError>` | oxipin | all, `PD2` and `PD3` only on ATmega328P |
| Stop reacting | `watch.detach()`, or drop the `Watch` | oxipin | all |
| Mask interrupts for a moment | `critical_section(\|\| { .. })`, always restored | oxipin | all |
| Share data with an interrupt | `Shared<T>`, or an atomic when the chip has them | oxipin, Rust | all |
| Debounce | `Debounced::new(input, ms)`, then `fell()`, `rose()`, `is_low()` | oxipin | all |

- `pull` is `Pull::None`, `Up` or `Down`; `edge` is `Edge::Rising`, `Falling` or `Any`. The pin is consumed: `Watch` must be kept in the state, otherwise the reaction stops at once.
- `f` is a plain function, not a capturing closure; it must be short and must not block. It does not receive the state: it communicates through `Shared<T>` or an atomic.
- At most four watches: `TooMany` beyond. On STM, two pins of the same number (`PA0`, `PB0`) share a line: `LineInUse`.
- Two edges very close together may give one call.
- There is no reaction to a level, which would repeat without end.
- `Shared::with` masks interrupts while it runs; `T: Send`. It works on every family, including without atomics.
- `Debounced` does not use interrupts: call it on each iteration; each edge is reported once.

**How interrupts are carried out.** The Embassy HALs own the GPIO interrupt vectors, and those of RP and nRF accept no callback. On RP, STM and NRF, the family crate runs a small executor at interrupt priority: a task waits for the edge, then calls the function. On ESP and AVR the function is called from the interrupt itself. The contract above is the common denominator. It builds on six chips; latency and priorities remain to be measured on boards. If that fails, interrupts become counters read in `loop_step`.

### 4.6 Serial

| Need | API | Origin | Families |
| --- | --- | --- | --- |
| Open the port | `board.serial.open(baud)` | oxipin | all |
| Write text and numbers | `print!(s, ..)`, `println!(s, ..)`, with `{:X}`, `{:b}`, `{:.2}` | oxipin, Rust | all |
| Read and write bytes | `read`, `peek`, `available`, `write`, `flush` | oxipin | all |
| Read a line, up to a byte, a number | `read_line`, `read_until`, `parse`, with an explicit timeout | oxipin | all |
| Software serial port | `SoftSerial`, 9600 baud at most | oxipin | AVR |

| Method | Behaviour |
| --- | --- |
| `read() -> Option<u8>` | does not block; `None` if nothing received. An interrupt collects the bytes in a 64-byte buffer, one per port, otherwise they would be lost during a `delay_ms` |
| `available() -> bool` | at least one byte is ready; does not give a count |
| `peek() -> Option<u8>` | reads without consuming |
| `write(u8)`, `flush()` | block until accepted, then until transmission ends |
| `read_line(buffer, timeout)` | blocks at most `timeout`; error if exceeded or buffer full |
| `take_error() -> Option<SerialError>` | last receive error: `Overrun`, `Framing`, `BufferFull` |

Format: 8 data bits, no parity, 1 stop bit; other formats go through the HAL. A speed the hardware cannot approach within 3 % makes `open` panic with a message, since it is a programming error. `Serial` implements `core::fmt::Write` and the `embedded_io` traits, for drivers. There is no hidden call on reception: test `read()` in `loop_step`.

### 4.7 I2C

| Need | API | Origin | Families |
| --- | --- | --- | --- |
| Open the bus | `board.i2c.open()` (100 kHz), `board.i2c.open_at(hz)` | oxipin | all |
| Talk to a device | `write(addr, &[..])`, `read(addr, &mut buf)`, `write_read(addr, &[..], &mut buf)` | trait | all |
| Find devices | `scan(\|addr\| ..)`, addresses `0x08` to `0x77` | oxipin | all |
| Several devices on one bus | `let bus = i2c.share();`, then `bus.device()` for each driver | oxipin on `embedded-hal-bus` | all |
| Second bus | `board.i2c1`, when declared | oxipin | chips with several |

- The board is the controller. Addresses have 7 bits, without the read/write bit: `0x3C`, not `0x78`.
- Every transfer blocks and returns a `Result`. `embedded_hal::i2c::Error::kind()` gives the same causes on every family: `NoAcknowledge` (absent device, wrong address or wiring), `ArbitrationLoss`, `Bus`, `Overrun`, `Other`.
- A device holding the bus must not freeze the program: a transfer lasts at most 100 ms, then fails with kind `Other`.
- Speeds: 100 and 400 kHz everywhere; 1 MHz where the chip allows it. The bus runs at the highest reachable speed that does not exceed the request.
- Pull-ups are on the board or the module (typically 4.7 kΩ). Internal pull-ups are enabled where the chip allows it, but are too weak to be relied on.
- `scan` reads one byte per address, because some HALs refuse an empty transfer. A device that refuses reads stays invisible, and the read may consume a byte of data.
- `share()` can be called once per bus and is not usable from an interrupt. Two devices with the same address need two buses or a multiplexer.
- Acting as a **target** goes through the HAL: each one has its own model (`i2c_slave` on RP, `twis` on nRF, `MultiMaster` on STM32).

```rust
struct State<B> { sensor: Bme280<B>, screen: Display<B> }   // two drivers, one bus

fn setup(board: Board) -> State<impl I2cBus> {
    let bus = board.i2c.open().share();
    State { sensor: Bme280::new(bus.device()), screen: Display::new(bus.device()) }
}
fn loop_step(state: &mut State<impl I2cBus>) { /* read, then display */ }
```

`I2cBus` is the prelude's name for the trait `embedded_hal::i2c::I2c`; `Bme280` and `Display` stand for any driver.

### 4.8 SPI

| Need | API | Origin | Families |
| --- | --- | --- | --- |
| Open the bus | `board.spi.open(hz)`: mode 0, most significant bit first | oxipin | all |
| Other settings | `board.spi.open_with(SpiConfig { hz, mode, order })` | oxipin | all; bit order by software where missing |
| Exchange | `write`, `read`, `transfer`, `transfer_in_place`, `flush` | trait | all |
| Devices on the bus | `let bus = spi.share();`, then `bus.device(cs_output)` | oxipin on `embedded-hal-bus` | all |

- The board is the controller. The clock is the highest reachable one that does not exceed the request; below the minimum, the minimum is used.
- `device(cs)` returns an `SpiDevice`: it lowers the chip select, transfers, then raises it. Drivers expect this type.
- On ATmega328P, `PB2` must remain an output for SPI to work: the family crate reserves it, and it is best used as a chip select.

### 4.9 Math and bits

| Need | API | Origin |
| --- | --- | --- |
| Absolute value, minimum, maximum | `x.abs()`, `a.min(b)`, `a.max(b)` | Rust |
| Limit to a range | `x.clamp(a, b)` | Rust |
| Change scale | `map(x, from_min, from_max, to_min, to_max)`; `from_min` = `from_max` panics | oxipin |
| Power | `x.pow(n)`, `x * x` | Rust |
| Root and trigonometry | `math::sqrt`, `sin`, `cos`, `tan`, costly on AVR | oxipin on the `libm` crate |
| Work on one bit | `bit(n)`, `Bits` trait: `bit_read`, `bit_set`, `bit_clear`, `bit_write` | oxipin |
| Split into bytes | `x.to_le_bytes()` | Rust |

### 4.10 Characters and random numbers

| Need | API | Origin |
| --- | --- | --- |
| Classify a character | `is_ascii_*` methods of `char` and `u8` | Rust |
| Random number | `board.rng`, then `rng.range(min..max)`; an empty range panics | oxipin |
| Seed | `rng.seed(x)`: same seed, same sequence on every family | oxipin |

The generator is seeded by the hardware one when present, otherwise by ADC noise, which is weak. It is **not for cryptography**.

### 4.11 Types and memory

| Need | In a sketch | Note |
| --- | --- | --- |
| Pin level | `Level::High`, `Level::Low`, or `bool` | |
| Board LED | `board.led` | absent on some boards |
| Board pins | `board.a0`, `board.d2` | the board's names, not portable across all |
| Numbers | `u8`, `i16`, `u16`, `i32`, `f32`… | size is always explicit; `f32` and `f64` are slow without an FPU |
| Text | `&str`, `heapless::String<N>` | fixed size; `alloc` optional |
| Global data | `const`, `static` with `Shared<T>` | no mutable global without protection |
| Constants kept in flash | `flash!(..)` on AVR | otherwise constants also occupy AVR RAM |

### 4.12 Parts of the starter kits

Common API over `embedded-hal`: these types need only pins, a bus and time, so they are written once, in `api`. A **complete Uno R3 starter kit** is covered by this table, the rest of this section and existing crates.

| Part | API | Origin | On the Uno |
| --- | --- | --- | --- |
| LED, relay, transistor, optocoupler, active buzzer | `Output` | oxipin | any pin; a relay or motor never directly, always through a transistor or driver |
| RGB LED | three `Pwm` | oxipin | `d9`, `d10`, `d11`, or `d5`, `d6` and one other |
| Button, tilt switch, PIR, digital side of the sound sensor | `Input`, `Debounced` | oxipin | any pin |
| Potentiometer, photoresistor, TMP36 or LM35, thermistor, water level, joystick axes, knock on a piezo | `Analog`, `read_mv()` | oxipin | `a0` to `a5` |
| Passive buzzer | `Buzzer` | oxipin | `d3`, `d11`, or `d9`, `d10` without servo |
| Servomotor SG90 | `Servo` | oxipin | `d9`, `d10`: two servos |
| DC motor with L293D | two `Output` for the direction, one `Pwm` for the speed | oxipin | any pins, PWM on one of six |
| Stepper 28BYJ-48 with ULN2003 | `Stepper` | oxipin | any four pins |
| Rotary encoder | `Encoder` | oxipin | `d2` and `d3` |
| Humidity sensor DHT11, DHT22 | `Dht::new(p.open_drain(), DhtKind::Dht11)`, `read() -> Result<Reading, DhtError>` | oxipin | any pin |
| Ultrasonic sensor HC-SR04 | `Ultrasonic::new(trig, echo)`, `distance_mm() -> Option<u16>` | oxipin | any pins |
| Infrared receiver and remote (NEC) | `IrReceiver::new(p) -> Result`, `read() -> Option<Remote>` | oxipin | `d2` or `d3` |
| Text display 16x2 (HD44780) | `Lcd::new(Wires([rs, e, d4, d5, d6, d7]))`, or `Lcd::new(Backpack(i2c, 0x27))`; `-> Result<Lcd, LcdError>`; `set_cursor(column, row)`, `clear()`, `print!` | oxipin | six pins, or the I2C bus |
| 7-segment display, one or four digits | `SevenSegment::new(segments, digits, common)`, `set_number(n)`, `set_raw(digit, bits)`, `refresh()` | oxipin | eight pins plus one per digit |
| Shift register 74HC595 | `shift_out` and an `Output` for the latch; `DIGITS` gives the segments of 0 to 9 | oxipin | any three pins |
| Keypad 4x4 or 3x4 | `Keypad::new(rows, columns, &map)`, `read() -> Option<char>` | oxipin | seven or eight pins |
| Touch through a 1 MΩ resistor | `Touch::new(send, sense)`, `read(samples) -> Option<u32>` | oxipin | any two pins |
| RFID reader RC522 | `mfrc522` 0.8 | crate | `spi`, chip select on `d10` |
| LED matrix MAX7219 | `max7219` 0.5 | crate | `spi`, chip select on `d10` |
| Clock DS3231, DS1307 | `ds323x` 0.7, `ds1307` 0.6 | crate | `i2c` |
| Accelerometer MPU6050 | `mpu6050-dmp` 0.6 | crate | `i2c` |

- `Reading` has `decicelsius: i16` and `humidity_permille: u16`: no floating point. `DhtError` is `NoResponse`, `Timeout` or `Checksum`. `read` blocks about 25 ms with interrupts left on, so `millis` stays right; an interrupt that lasts too long spoils the reading, which the check byte normally turns into an error. Wait 1 s between reads of a DHT11, 2 s for a DHT22.
- `distance_mm` returns `None` without an echo, after 30 ms at most; range about 2 cm to 4 m.
- `Remote` is `Key { address: u16, command: u8 }` or `Repeat`. The receiver uses one watch (section 4.5) and reports only frames whose check byte is right. Other remote protocols are not decoded.
- `Lcd::new` on I2C fails if nothing answers; over wires, an absent display cannot be detected. Usual adapter addresses are `0x27` and `0x3F`. Characters go out as bytes: ASCII only.
- `refresh` shows one digit and returns: call it at each iteration, without a long `delay_ms`, or the display flickers. `common` is `Common::Cathode` or `Common::Anode`.
- `Keypad::read` returns the key held at that moment; several keys at once are not told apart. Columns are `input_pullup()`.
- `Touch::read` returns a raw count, to compare with the count at rest; `None` if the wiring never follows.
- SPI parts need the `spi` line of `board.rs`, I2C parts the `i2c` line (section 2): see which pins are given up in section 3.

**Combining parts on the Uno.** Timers decide, more than pins:

| Timer | Pins | Used by | Consequence |
| --- | --- | --- | --- |
| `TC0` | `d5`, `d6` | `millis`, PWM | PWM always possible, at 977 Hz only |
| `TC1` | `d9`, `d10` | `Servo`, PWM, `Buzzer` | with a servo, both pins are servos or plain pins |
| `TC2` | `d3`, `d11` | `Buzzer`, PWM | while a buzzer is open, the other pin has no PWM |

A servo, a buzzer and two dimmed LEDs therefore work together: `d9`, `d3`, `d5`, `d6`. A conflict is an error at `Servo::new`, `Buzzer::new` or `pwm`: `PwmError::TimerBusy`, never a wrong signal. A 5 V supply separate from USB is needed for motors and servos under load, with grounds joined.

```rust
// Humidity opens a flap, and the measurement is displayed
struct State { sensor: Dht<OpenDrain>, flap: Servo, screen: Lcd<Wires<Output>>, every: Every }

fn setup(b: Board) -> State {
    let wires = Wires([b.d12.output(), b.d11.output(), b.d5.output(), b.d4.output(), b.d6.output(), b.d7.output()]);
    State {
        sensor: Dht::new(b.d2.open_drain(), DhtKind::Dht11),
        flap: Servo::new(b.d9).unwrap(),
        screen: Lcd::new(wires).unwrap(),
        every: Every::ms(2_000),
    }
}

fn loop_step(s: &mut State) {
    if !s.every.ready() { return; }
    s.screen.set_cursor(0, 0);
    match s.sensor.read() {
        Ok(r) => {
            s.flap.write(if r.humidity_permille > 600 { 90 } else { 0 });
            print!(s.screen, "Humidity {} %  ", r.humidity_permille / 10);
        }
        Err(_) => print!(s.screen, "Sensor error    "),
    }
}
```

## 5. USB, storage, network and crates

### 5.1 In the layer, by Cargo feature

| Feature | API | Contract |
| --- | --- | --- |
| `storage` | `board.storage`: `read(offset, &mut [u8])`, `write(offset, &[u8])`, `update(..)`, all `-> Result` | 1024 bytes on every family; never written = `0xFF`; `update` writes only what changed; `OutOfBounds` error. EEPROM on AVR; elsewhere, two reserved flash areas written in turn (`sequential-storage`), so that a power cut keeps the old or the new value. On AVR a byte may be corrupted |
| `usb` | `usb::Keyboard`: `press`, `release`, `text`; `usb::Mouse`: `move_by`, `click`, `scroll` | On `embassy-usb`; US layout; takes the USB port, so USB serial and logs over USB are lost; `NotReady` until the computer has recognised the device |

Storage reserves flash in the template: two 4 KiB areas on ESP, RP and NRF. STM32 sectors reach 16 to 128 KiB, so the template of each chip says which ones, and `board info` shows `storage` only where it is planned.

### 5.2 Wi-Fi and Bluetooth: separate crates

They do not belong to the sketch layer: their stacks are asynchronous, need more memory and change faster than the rest (`esp-radio` is still a release candidate). Two optional crates of the repository will offer a blocking facade, **after version 1.0**:

| Crate | API | On |
| --- | --- | --- |
| `oxipin-wifi` | `connect(ssid, password, timeout) -> Result<Net>`; `net.tcp(host, port)`, `net.listen(port)`, `net.udp(port)`; streams implement `embedded-io` | `esp-radio`, `cyw43`, `embassy-net` |
| `oxipin-ble` | peripheral role: `advertise(name)`, services with readable, writable and notifying characteristics | `trouble-host` with `esp-radio`, `cyw43` or the nRF controller |

Every blocking call takes a timeout. Until then, a project that needs a radio is created without `--sketch`, on Embassy or `esp-hal`. HTTP and MQTT are crates above TCP.

### 5.3 Through crates

| Need | Crate | Note |
| --- | --- | --- |
| Displays, sensors | found with `lib search` | takes `bus.device()` |
| SD card | `embedded-sdmmc` | over SPI; heavy on AVR |
| File system in flash | `littlefs2` | needs a flash area declared by the user |
| External EEPROM | `eeprom24x` | over I2C |
| Over-the-air updates | `embassy-boot` (RP, STM, NRF), `esp-bootloader-esp-idf` (ESP) | changes the flash layout: project without `--sketch` |
| Ethernet | module over SPI, with `embassy-net` | asynchronous: project without `--sketch` |
| CAN | HAL, `embedded-can` traits | needs an external transceiver |
| Compact logs | `defmt`, `defmt-rtt` | shown by the RTT monitor |
| Tests on the board | `embedded-test` | run by `cargo test` with probe-rs; outside oxipin's commands |

## 6. Board control and HAL

### 6.1 Board control

| Need | API | Contract |
| --- | --- | --- |
| Watchdog | `board.watchdog.start(timeout) -> Watchdog`, then `feed()` | cannot be stopped; the nearest longer duration is used, up to about 8 s on AVR and RP |
| Chip temperature | `board.temperature.read_c() -> i16` | degrees Celsius of the chip, not of the room; error of several degrees |
| Light sleep | `sleep_ms(n)` | keeps memory and `millis`; an interrupt may wake it earlier |
| Deep sleep | `deep_sleep(Wake::After(ms))` or `deep_sleep(Wake::Pin(..))`, never returns | the program restarts at `setup`; memory is lost; wake sources depend on the chip, a missing one does not compile |
| Reset | `reset() -> !`, `reset_reason() -> Reset` | `PowerOn`, `Pin`, `Watchdog`, `Software`, `DeepSleep`, `Other` |
| Panic | see rule 6, section 1 | |

Several tasks, two cores and async are not in the sketch layer: use Embassy or the HAL, without `--sketch`. This keeps one model, `setup` and `loop_step`, on all families, AVR included.

### 6.2 Dropping down to the HAL

Everything the common API does not cover stays reachable. Name the peripherals and pins to receive in the `hal` clause of `src/board.rs`:

```rust
oxipin_sketch::board! {
    led: PIN_25 (active high),
    i2c: I2C0 { sda: PIN_4, scl: PIN_5 };
    hal { PIO0, PIN_15 }
}
```

They arrive as fields of `board.hal`, with the HAL's own types, and the HAL is re-exported as `oxipin_sketch::hal`: `Pio::new(board.hal.PIO0, ..)`. The rest of the board keeps the common API.

- Naming a pin or peripheral already used above is a compile error.
- What the layer uses internally is refused, with a message naming the conflict:

| Family | Reserved |
| --- | --- |
| ESP | `ADC1`, `IO_MUX`, `LEDC`, the timer of `millis` |
| RP | `ADC`, the `SWI_IRQ_0` interrupt, one alarm of the timer |
| STM | `ADC1`, the EXTI lines, one timer for `millis` and one spare interrupt, both chosen by the template |
| NRF | `SAADC`, `RTC1`, `TIMER1`, `PPI_CH0`, `PPI_CH1`, `PPI_GROUP0`, `EGU1`, GPIOTE |
| AVR | `TC0`, `ADC`, `EXINT`, `PB2` with SPI |

- A program using `board.hal` is no longer portable to another family, and follows the breaking changes of the HAL.

## 7. Reference programs

These programs define what "it works" means: a function is stable when its program works on a board of every family concerned.

| # | Program | Checks |
| --- | --- | --- |
| 1 | Blink | output, time |
| 2 | Button and LED with debouncing | input, state |
| 3 | Blink without `delay` | `millis`, `Every` |
| 4 | Potentiometer dimming an LED | ADC, `map`, PWM |
| 5 | Serial echo | read, write, no loss at 115200 baud |
| 6 | Interrupt counter | `on_edge`, `Shared` |
| 7 | I2C scan, then sensor shown on a display | shared bus, drivers, errors, unplugged device |
| 8 | Two SPI devices | `share`, chip selects |
| 9 | Sweeping servo, encoder | `Servo`, `Encoder` |
| 10 | Setting kept after power off | storage |
| 11 | Ultrasonic distance measurement | `pulse_in` |
| 12 | Colour cycle on addressable LEDs | `Pixels` |
| 13 | Loop that stops feeding the watchdog | watchdog, `reset_reason` |
| 14 | Same blink, plus one HAL peripheral | `board.hal` |
| 15 | Humidity sensor, servo and text display together | `Dht`, `Servo`, `Lcd` |
| 16 | Remote control changing an RGB LED, with sounds | `IrReceiver`, three `Pwm`, `Buzzer` |
| 17 | Keypad code shown on four digits | `Keypad`, `SevenSegment` |
| 18 | Badge reader with time stamp | SPI and I2C crates together |
| 19 | Motors: DC with speed, stepper by turns, touch lamp | L293D, `Stepper`, `Touch` |

```rust
// 2. Button and LED
struct State { button: Debounced<Input>, led: Output }
fn setup(b: Board) -> State {
    State { button: Debounced::new(b.d2.input_pullup(), 20), led: b.led.output() }
}
fn loop_step(state: &mut State) {
    if state.button.fell() { state.led.toggle(); }
}

// 4. Potentiometer
struct State { pot: Analog, led: Pwm }
fn setup(b: Board) -> State {
    State { pot: b.a0.analog(), led: b.d9.pwm(1_000).unwrap() }
}
fn loop_step(state: &mut State) {
    let max = state.pot.max();
    state.led.set_duty_percent(map(state.pot.read(), 0, max, 0, 100) as u8);
}

// 5. Serial echo, with a pin and a bus in the same state
struct State { led: Output, serial: Serial }
fn setup(b: Board) -> State {
    State { led: b.led.output(), serial: b.serial.open(115_200) }
}
fn loop_step(state: &mut State) {
    if let Some(byte) = state.serial.read() {
        state.serial.write(byte);
        state.led.toggle();
    }
}
```

## 8. Layer architecture

```
crates/sketch/
├── api/      traits, portable types, `main!` and `board!` macros
├── esp32/  rp/  stm32/  nrf/  avr/
```

- `api` depends on no HAL. It also holds what needs only pins and time: `Every`, `Debounced`, `Stepper`, `shift_in`, `shift_out`, `scan`, `map`, `Bits`, `Rng`, and the parts of section 4.12. It gets time from three functions that each family crate supplies and the linker connects (`__oxipin_millis`, `__oxipin_micros`, `__oxipin_delay_us`), so `Dht::new` or `Every::ms` need no extra argument; tests supply a fake clock.
- One crate per family implements the rest on the HAL named in ARCHITECTURE.md, section 5.3. The `avr` crate is used from the Git repository, not from crates.io.
- Features: `storage`, `usb`, and one per chip.
- Each function has a host test when possible, and a reference program on a board.
- A published compatibility table says, for each function and family: absent, compiles, or tried on a board.

## 9. State of the trials

Built on 26 and 27 December 2026 with throwaway code, Rust 1.99.0 (nightly-2026-10-31 for AVR); **nothing has run on a board**. Chips: ESP32-C3, RP2040, RP2350, STM32F411, nRF52840, ATmega328P.

| Function | Result |
| --- | --- |
| Output, `millis`, `delay_ms`, serial write and buffered read, ADC, PWM, I2C, SPI, `on_edge`, `Shared` | one sketch combining them builds for the six chips |
| `board.hal` | builds for the six chips, with a different peripheral on each (RMT, PIO, watchdog, QDEC) |
| `scan`, `share()` with two I2C and two SPI devices | builds for ESP32-C3, RP2350, STM32F411, nRF52840; `share()` not tried on the other two |
| Pin declared twice | refused, naming the pin (tried on RP2350); the same code serves every family |
| Two PWM pins | builds for ESP32-C3 (two channels), RP2040 and RP2350 (channels A and B) |
| Mistakes refused at compile time | missing pin, pin taken twice, pin used twice between `board!` and `hal`, reserved peripheral, wrong I2C pin, wrong PWM slice. The last two give a trait error that needs a clearer message (`diagnostic::on_unimplemented`) |
| Not tried | everything else in this document: DAC, `Pixels`, `Encoder`, `Servo` and `Buzzer` outside AVR, `read_mv`, `on_edge` on `d3`, storage, USB, temperature, sleep, `reset_reason`, several ports of one kind, transfer timeouts, Xtensa chips |

**Uno in a simulator.** The ATmega328P firmware is linked with avr-gcc 16.2.0 and run in simavr, facing simulated parts. This checks the logic and the timer registers, not the electronics:

| Part | Result in the simulator |
| --- | --- |
| `Dht` | −12.3 °C and 56.3 % read exactly; absent sensor and wrong check byte give two different errors; `millis` loses no visible time |
| `Ultrasonic`, `pulse_in` | a 5800 µs echo gives 1000 mm |
| `Lcd` over wires | expected start sequence and characters. I2C adapter: only its absence is detected, no display was simulated |
| `Servo`, `Buzzer` | registers for 50 Hz and 1500 µs; for 440 Hz |
| Six-pin PWM | three duty cycles on two timers; `TimerBusy` and `Unreachable` returned as specified |
| `IrReceiver` (NEC), `Keypad`, `shift_out`, `SevenSegment` with four digits, `Stepper` | right key, right bits, right order of the coils and digits |
| Example of section 4.12, compiled as written | text on the display and position of the servo are right |
| `Touch` | `None` without wiring; a real touch was not simulated |
| `ds323x`, `ds1307`, `mpu6050-dmp` | absent device: an error, no freeze |
| `mfrc522`, `max7219` | link only |

A sketch with sensor, distance, display, servo, buzzer, stepper and serial takes 13 KB of flash (40 %) and 800 bytes of static RAM; the RFID reader takes 11 KB, the others 2 to 6 KB. The portable parts also build for the RP2040.

The trials showed limits to handle in the real crates: each serial port needs its own buffers; on RP, STM and NRF a detached watch does not free its place among the four; the full list of reserved peripherals is not yet refused; a pin declared for PWM offers only `pwm`.
