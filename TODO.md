# TODO

The library reads and writes SunSpec devices from gateways and microcontrollers: a Linux box polling inverters over
TCP, or a Pico on an RS-485 line. The next steps widen what devices it talks to, without a new dependency, and keep it
building with TinyGo. Every change keeps the invariants in CLAUDE.md, a protocol change comes with the frames of the
specification in its test, and a performance change with `benchstat` against `main` (`make benchcmp`).

## Short-term: small, no new invariant

- [ ] `Device.Read(ctx)`: reads every model, in as few requests as WithMaxRegisters allows, across model boundaries,
  for a gateway logging a whole device at each poll.
- [ ] `sunspec.WithSingleWrites()`: `Model.Write` sends a run of one register with WriteSingleRegister, for devices
  that refuse WriteMultipleRegisters for it.
- [ ] A `Point.SetSymbol(name)` for enums, so that `SetUint(1) // ENABLED` reads `SetSymbol("ENABLED")`.

## Mid-term: more devices

- [ ] Word-swapped devices: some put the low word of 32-bit values first, against the specification. A
  `sunspec.WithWordOrder` would decode them, for every 32- and 64-bit type and floats.
- [ ] `simulator.Limit`'s `WMaxLimPct_WinTms`: apply a change at a random time within the window, from a source of
  randomness the caller gives, so that tests stay deterministic.
- [ ] Model 123's other controls, as `Limit` does the power limit: `Conn` (connect, disconnect), `OutPFSet` (power
  factor), `VArPct` (reactive power).
- [ ] Typed accessors for the most common models, generated: `model103.W(m)`, without losing the dynamic access by
  name. First measure what it costs in flash on a Pico.

## Long-term: operations

- [ ] Device-level consistency for models longer than one request: some devices offer a "read in one go" area, or
  freeze their registers on a trigger. Survey what vendors do before designing for it.
