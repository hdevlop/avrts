# Changelog

All notable user-facing changes are recorded here. This project follows
Semantic Versioning once a version is published.

## 0.1.10 - 2026-12-05

A one-read port byte, and a slave transmitter that lets go of SDA.

### Added

- `avr.gpio.port(name).readPins()`: the port's effective pin levels packed into a byte,
  as PINx reads them but without the DIDRn masks. A host that answers PINx reads itself
  can read the port once instead of calling `pin(n).read()` per pin, each of which
  recomputes the whole port.

### Fixed

- The wire-level TWI slave transmitter leaves the addressed transfer after the
  controller's NACK (status 0xC0) or after its last byte (0xC8), as the datasheet
  specifies. It no longer drives SDA from TWDR on the clocks that follow, so the bus
  returns to idle between exchanges.

## 0.1.9 - 2026-11-20

A pin input a host learns late.

### Added

- `avr.pin(n).settleInput(high)`: sets a pin's external input to a level it has held for
  a while, which a host that samples its circuit lazily learns only now. The INT0/INT1
  and pin-change interrupt detectors, including samples still in the INT0/INT1
  synchronizer, take it as their last sample, so it raises no flag; the next change is
  an edge as usual. For an output pin they take its driven level.

## 0.1.8 - 2026-11-20

Cheaper pin changes.

### Changed

- A write to PORTx, DDRx or PINx no longer copies the port's subscribers or recomputes
  the port's level once per watched pin; pin watchers share one computed level. Bit-
  banging firmware runs about 55% faster (bitbang-crc), and port-heavy workloads 12-20%
  faster. Listener order and results are unchanged.

## 0.1.7 - 2026-11-20

A faster generated core.

### Changed

- `cpu.run()` no longer calls the interrupt service routine after every instruction
  when no stall or interrupt is pending, and adds instruction cycles without the
  `cycles` setter when no cycle listener or cycle-exact timing needs it. An
  arithmetic loop runs about 60% faster; the comparison workloads 0-36% faster
  (see the performance summary). Results are unchanged.

## 0.1.6 - 2026-11-19

Output-compare pins follow the OCnx latch.

### Fixed

- Timer0, Timer1 and Timer2 compare outputs (OC0A/B, OC1A/B, OC2A/B) now show each
  channel's OCnx latch, which is low after reset and changes only on compare,
  BOTTOM/TOP and force-compare events. Writing COM bits connects the pin to that
  latch; it is no longer treated as a BOTTOM. Fast PWM enabled with the counter
  at 0 therefore stays low until the first TOP -> BOTTOM clock, as on the chip,
  instead of going high at once. Normal and CTC modes show the latch as soon as
  COM is set (preset it with FOCnx, as the datasheet advises), and toggle modes
  toggle the latch rather than the pin's read level.
- Snapshots record both latches (`outputLatches`); older snapshots restore them low.

## 0.1.5 - 2026-11-19

Datasheet timing for serial frames and fast PWM, and a host-driven ADC sample point.

### Added

- `avr.useAnalogSampler(sampler)`: a host that solves the circuit itself supplies
  ADC0-ADC7 voltages when each conversion's sample-and-hold closes. The sampler
  receives the channel, cycle and reference and returns volts, or `undefined` for
  the value set on the channel. Internal channels keep their own values.
- `avr.useAnalogReference({ avcc, aref })` sets the AVcc and AREF rails (5 V each
  by default). Both settings survive resets and are not part of snapshots.

### Changed

- USART byte mode paces frames by their start, data, parity and stop bits: 8N1 is
  10 bit times, both for transmitted bytes and for host bytes received with
  `serial.write(...)`, and TXC0 sets when the stop bit has shifted out. 0.1.4 added
  native simavr's extra idle bit to every frame, so serial ran 10% slow. The
  simavr timing oracle records that one-bit native difference explicitly.
- Fast PWM (Timer0/2 WGM 3 and 7, Timer1 WGM 5-7, 14 and 15) changes its compare
  output on the clock that leaves OCR, the same clock that sets OCFnx, so the output
  is high for OCR + 1 timer clocks: `(OCR + 1) / (TOP + 1)`, the datasheet duty
  (`analogWrite(5, 191)` is 75%). `pwm(...).read().duty` reports the same.
  Phase-correct PWM is unchanged (`OCR / TOP`).
- ADC results use the datasheet conversion, `Vin * 1024 / Vref` truncated, instead
  of rounding `Vin * 1023 / Vref`.

## 0.1.4 - 2026-10-28

### Fixed

- Restore execution of erased `0xFFFF` flash words as one-cycle no-ops, fixing
  the 0.1.3 regression so empty runtimes and applications with BOOTRST-selected
  erased boot sections can run and wrap to
  address zero. This is a simulator compatibility policy; erased reads and
  flash programming semantics are preserved, as are other unknown-opcode errors.
- Resolve relative firmware paths such as `AVR("./x.hex")` beside the calling
  module, with the working directory as a fallback, without requiring
  `import.meta.url`. Accept absolute Windows paths and file URLs, including
  direct `AVR(fileUrl)` calls, and preserve HEX path examples in published types.

## 0.1.3 - 2026-10-24

This release includes the previously unpublished 0.1.2 candidate described below.

### Added

- Optional USART/SPI/TWI wire models and a shared logical TWI bus.
- External timer clocks, configurable Timer2 sources, comparator/interrupt timing
  policies, and host-provided OSCCAL curves with a configurable factory reset code.
- Timed EEPROM/flash programming with clock, sleep, reset and snapshot support.

### Fixed

- Restrict SBI/CBI effects to the addressed bit in GPIO, interrupt flags and the
  EEPROM write-enable window; regenerate both execution cores.
- Correct synchronous USART XCK edges and preserve TX levels through buffered
  frames and snapshots.
- Preserve exact EEPROM/flash completion cycles across restore/reset, and rearm
  Timer2 handshakes when restoring into a previously sleeping runtime.
- Reject malformed Intel HEX extended address records and initialize unwritten
  flash, HEX gaps and cleared programs to erased `0xFFFF`.
- Raise the long CPU parity test timeout and make clock-only NOP fixtures explicit.

### Compatibility

Erased flash contains unknown opcodes. Load firmware before running instructions;
tests that need an idle NOP program must initialize it explicitly. Existing byte
peripheral APIs remain the default; pin-level wire behavior is opt-in.

## 0.1.2 - 2026-10-10 (prepared, unpublished)

The October 10 changes extend the still-unpublished October 6 candidate.
This record does not establish an npm publication.

### Added

- Optional RXD/TXD/XCK USART and SCK/MOSI/MISO SPI wire models, including
  sampled receive errors, clock modes, bit order, pin ownership and snapshots.
- Open-drain TWI master/slave signaling and `createTwiBus()` for shared logical
  buses, sampled arbitration and clock stretching.
- Configurable Timer2 oscillator frequency/manual EXCLK, interrupt input
  synchronization, comparator propagation/settling and host OSCCAL curves.

- Result/state coverage for all twelve external workloads, actual PWM/blink
  traces and the shared serial listener path, with reproducible native evidence.
- Timer0/Timer1 external falling/rising clocks on PD4/PD5, including sampling,
  gating and pending synchronization snapshots.

### Fixed

- Limit `SBI`/`CBI` write effects to the addressed bit, including PIN toggles
  and write-one-to-clear timer/external interrupt flags, in all execution cores.
- Correct synchronous USART XCK change/sample edges for both polarities and
  preserve the driven TX bit across buffered frames and snapshots.
- Keep EEPROM/flash deadlines on the same cycle after snapshots and powered
  reset, and rearm Timer2 handshakes when restoring into a sleeping runtime.
- Allow a host-supplied OSCCAL factory reset code, retained through snapshots.
- Initialize unprogrammed flash and HEX gaps to erased `0xFFFF`, and validate
  the two-byte payload of extended segment/linear Intel HEX address records.

- Retain asynchronous PSRASY until source-edge reset and acknowledge Timer2
  flag clearing across the source domain, including repeated-sleep wake.
- Apply DIDR to firmware PIN reads and serial alternate-function directions;
  keep serial pin ownership above timer output and release slave MISO on SS.

- Model firmware EEPROM busy programming and CPU read/write stalls, retaining
  pending wall time through CLKPR, sleep, powered reset and snapshots.
- Separate flash command eligibility from timed erase/write completion; block
  unavailable instruction fetches and enforce EEPROM/SPM exclusion.
- Use the fixed RWW/NRWW boundary independently of BOOTSZ, retain RWW blocking
  across snapshots, and apply flash writes as bit clearing until page erase.
- Keep powered nonvolatile programming active during reset oscillator startup,
  while cancelling obsolete commits on explicit host chip erase/program replacement.
- Hand off generated and profiled execution immediately when SPM arms a flash
  fetch interlock, preventing an unavailable fetch in the same run call.

### Previously prepared fixes (2026-10-06)

- Synchronize asynchronous Timer2 compare and overflow flags through their
  timer-clock stage and three CPU clocks while leaving compare outputs immediate.
- Wake from asynchronous timer conditions before CPU-visible flag delivery;
  retain pending flag stages through sleep, clock changes, gates and snapshots.
- Restart peripheral clocks before billing wake startup and interrupt entry,
  preserving timer phase, in-flight operations and independent PRR gates.
- Stop INT0/INT1 edge detection in non-idle sleep while retaining asynchronous
  low-level and pin-change wake sources; sample held edges when I/O clocks resume.
- Start an enabled ADC conversion on idle sleep entry, retaining in-flight samples.
- Deliver ACME-selected analog input changes to comparator interrupts and Timer1
  capture without requiring a register read; suppress deep-sleep comparator events
  and restrict comparator wake to idle while retaining flags for later delivery.

## 0.1.1 - 2026-10-05

### Fixed

- Retain the asynchronous TCNT2 pre-sleep read through power-save wake until
  the next TOSC edge, including clock changes, interrupt entry and snapshots.
- Retain Timer2's full divider phase through clock-select changes, stopped
  counters, clock scaling and restore; align prescaler resets with TOSC edges
  and apply PRTIM2 only in synchronous mode.
- Share Timer0/Timer1's free-running prescaler phase across clock-select changes,
  staggered starts, counter gates and snapshots; retain GTCCR reset/hold and sleep gating.
- Mask reserved timer, interrupt, ADC, address and GPIO bits; prevent unsupported
  UBRR0H bits from changing USART frame time and remove fictitious PC7 levels.
- Ignore ADC data-register writes while retaining read locking; preserve reset
  causes across non-power-on resets and allow only firmware clearing of MCUSR flags.
- Preserve unread SPI completion/collision flags and pending interrupts when
  another master or slave byte starts; retain the required acknowledgement sequence.
- Transfer Timer2 asynchronous writes through separate temporary registers after
  two TOSC edges; expose temporary control/OCR reads and the running TCNT value.
- Retain independent Timer2 busy deadlines and oscillator phase across clock
  changes, sleep and snapshots; suppress compare actions during pending writes.
- Buffer Timer0/Timer2 OCR writes at TOP/BOTTOM, count both phase-correct slopes,
  and support OCRnA-TOP PWM modes, endpoint duties, and OCnA toggle outputs.
- Hold CTC TOP for one clock on all timers and raise ordinary compare flags on
  the following timer clock; preserve counter-write blocking and prescaler phase.
- Respect counter-write TOP/BOTTOM misses and avoid artificial phase-correct
  output edges when a compare value exceeds TOP.
- Model Timer0/Timer2 force-compare strobes without interrupt or CTC side effects,
  and restore active PWM values, direction and pending compare blocking.
- Sample generated SBIC/SBIS I/O before advancing their first cycle, matching
  the interpreter when a peripheral flag changes during that instruction.
- Model Timer1's shared TEMP byte, atomic low-byte commits, latched counter/capture
  reads, and the OCR read exception; preserve incomplete accesses through snapshots.
- Buffer Timer1 OCR updates at each PWM mode's TOP/BOTTOM boundary, retain active
  compare values through clock gating and restore, and report the active PWM duty.
- Hold Timer1 fast-PWM TOP for a full clock, preserve pulses across pending writes,
  and handle constant duty, zero-duty pulses, and supported OC1A toggle modes.
- Restrict ICR1 writes to TOP modes, raise ICF1 at ICR1 TOP, and block the next
  compare clock after a committed TCNT1 write without resetting prescaler phase.
- Synchronize ADC, comparator, SPI, TWI, pin-change, and external interrupt
  requests when flags or masks change; latch external-interrupt edges while masked.
- Preserve ADC busy state across control writes, abort conversions when disabled,
  and use 25 ADC clocks for initialization followed by 13 clocks per conversion.
- Latch ADC channel/reference selection during conversion and protect paired
  result reads with the ADCL/ADCH lock, including across snapshot restore.
- Preserve TWI's TWINT flag when firmware writes zero to it.
- Reassert TWI interrupts until TWINT is cleared, including after snapshot restore.
- Preserve SPI's read-only status flags on SPSR writes and avoid arming their
  read-clear sequence when a restored interrupt is acknowledged.
- Correct ADC auto-trigger enable/busy behavior, add comparator triggers, update
  ADLAR result presentation immediately, and hold sampled inputs across conversions
  and snapshot restore.
- Mask the comparator's ADC mux selection to MUX2..0 to avoid invalid-channel errors.
- Synchronize all USART requests with their masks and live flags, retain RX/UDRE
  requests through ISR entry and PRR, and preserve TXC until explicit acknowledgement.
- Preserve externally driven GPIO inputs across output changes and snapshots,
  and avoid manufacturing peripheral interrupts while restoring GPIO state.
- Abort SPI bytes on disable, mode changes, SS deselection, or master SS faults;
  detect already-low input SS and retain separate receive/transmit register data.
- Skip SPI SS checks on GPIO updates while SPI is disabled.
- Protect TWI status bits and reject TWDR writes while TWINT is clear, maintaining
  the hardware-owned TWWC collision flag.
- Implement persistent EEPROM/SPM ready interrupts, EEPROM write-enable expiry
  and erase-only/write-only modes, and ready suppression during SPM commands.
- Enforce the watchdog configuration window and preserve elapsed timeout time
  through flag writes, clock changes, and snapshot restore.
- Deliver ADC hardware trigger edges before ISR acknowledgement and apply
  external-trigger synchronization and sample-and-hold timing.
- Filter Timer1 input capture using four stable samples, pause filtering with
  its clock, disable capture when ICR1 is TOP, and acknowledge restored captures.
- Gate ADC/SPI/USART clocks during sleep, keep asynchronous Timer2 active in ADC
  noise-reduction mode, and resume code on enabled wake requests with global I clear.
- Propagate runtime clock changes to asynchronous Timer2, preserving fractional
  phase and update-busy deadlines through clock changes and snapshot restore.
- Keep PWM duty reports within zero to one when an OCR value exceeds dynamic TOP.

## 0.1.0 - 2026-10-04

### Added

- First public release, under the MIT License.
- Function-first `AVR(...)` package facade for ATmega328P simulation.
- Timed CPU, interrupt, GPIO, timer, ADC, EEPROM, watchdog, USART, SPI, TWI,
  sleep/wake, fuse, lock-bit, self-programming, and Optiboot behavior.
- Browser worker runtime, snapshots, debugger/watchpoints, circuit adapters,
  and explicit `avrts/browser` and `avrts/advanced` package subpaths.
- Native simavr state, timing, peripheral, and Optiboot oracle checks.
- Reproducible JavaScript/declaration builds and packed Node/Bun/browser
  consumer smoke tests.
- Versioned snapshots: `avr.snapshot()` stamps `version`
  (`AVR_SNAPSHOT_VERSION` in `avrts/advanced`); `restore()` rejects newer
  formats and other chips with a clear error, and still accepts unversioned
  snapshots.

### Fixed

- `SEI` and `RETI` permit the following instruction before pending interrupts,
  including in the generated and profiled CPU cores.
- Clearing timer interrupt flags or disabling their masks withdraws pending
  Timer0/Timer1/Timer2 requests; CPU reset also clears its interrupt queue.
- Snapshots synchronize timer counters before capturing CPU registers.
- Interrupt-only watchdog mode keeps firing without rearming `WDIE`; `WDIF`
  latches until acknowledgement or a write-one-to-clear operation. Combined
  interrupt/reset mode clears `WDIE` when its interrupt is acknowledged.
- Worker snapshots restore running/paused state and speed using a single
  worker-owned execution loop.
- Intel HEX records with high extended linear addresses are rejected before
  signed arithmetic can bypass flash bounds checking.
- The program counter wraps at the flash boundary like the chip's 14-bit PC.
  Real Arduino Uno fuses (BOOTRST programmed) with an application-only HEX now
  slide through the empty boot section into the sketch instead of crashing.
- `createAVRWorkerRuntime()` without a `worker` option now finds the packaged
  `browser-worker.js`; the package smoke test verifies the URL resolves.
- `avr.start()` replays at most 100 ms of host time per frame after a stall or
  backgrounded tab, instead of blocking on the whole missed interval.
- `status().timeMs` and pin-event times no longer rescale past time when the
  firmware changes the CLKPR clock prescaler.
- `watchData` observes stack writes (PUSH, calls, interrupt entry), and its last
  unsubscribe removes the CPU hook.
- `AVR("name")` with neither HEX text nor a path-like string explains how to
  pass a path instead of reporting a HEX syntax error.
- Published types are built under `strict`, exclude `@internal` members and
  internal-only modules, and no longer ship declaration maps to unpublished
  sources.

### Known limitations

- Electrical analog behavior, debugWIRE, exact power consumption, flash wear,
  and other documented non-goals remain out of scope. See
  `docs/limitations.md` in the repository.
