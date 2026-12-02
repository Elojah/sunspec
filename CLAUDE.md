# CLAUDE.md

Commands, fragile invariants and settled decisions. Behaviour is in godoc and the README, plans in TODO.md.

## Overview

`github.com/elojah/sunspec/v2`, SunSpec over Modbus. Go 1.26.1, no dependency but `github.com/elojah/modbus`, the
Modbus stack this repository held until v2, which has none.

Packages: `sunspec` (`Discover`, `Device`, `Model`, `Group`, `Point`, `NewModel`, errors), `model` (definitions:
`Lookup`, `Parse`, binary form), `simulator` (`Simulator`, its hooks, `Limit`), `examples/`, and `cmd/simulator`, a
binary serving an inverter over TCP, standard library only (`flag`, `log/slog`), with its `Dockerfile` built from the
root (`.dockerignore`). Imports go `simulator` → `sunspec` → `modbus`, `model`. `model` imports nothing from the
library.

`modbus` (`Client`, `Transport`s, `Serve`/`ServeRTU`, `Handler`, `Memory`), `fault` and `record` are
`github.com/elojah/modbus`'s, with their invariants in its CLAUDE.md. A change there is released first, then required
here. To work on both at once, use a `go.work` outside the repository, through `GOWORK`, never committed.

`tools/modelgen` is a module of its own (`replace ../..`), so that the vendored JSON stays out of the library's module.
It generates `model/models.go`: never edit it, run `make generate`.
The JSON's LICENSE is out of the module's zip too: `make models` copies it to `model/LICENSE`, for `models.go`.

## Commands

```sh
go test -race ./...                 # always -race
go test -race -run TestName ./...
make check                          # golangci-lint + tests (-shuffle=on -cpu 1,4) + each benchmark once, both modules
make generate                       # model/models.go from tools/modelgen/json
make models                         # vendor github.com/sunspec/models at MODELS_REF, then generate
make bench                          # BENCH=regexp
make benchcmp                       # main (BENCH_BASE) vs the working tree, with benchstat
make tinygo                         # tinygo-test, tinygo-run (examples, output checked), tinygo-build (Pico)
go run ./cmd/simulator -address :1502 -day 10m  # an inverter on Modbus TCP, a day every 10 minutes
```

Lint (`.golangci.yml`) is `default: all` minus a disable list, tests included. Mind `nlreturn`, `paralleltest`
(`t.Parallel()` first), `err113`, `godot`, `funcorder` (exported methods first), `exhaustive` (a switch on an enum
lists every constant, even with a default) against `staticcheck`'s QF1002 (use a tagged switch), and `gosec`'s G115
on integer conversions: bound them, or use the helpers that hold the one `nolint` (`signExtend`, `truncate`). CI runs
`make check` with a pinned golangci-lint in `./bin`.

## Conventions

- Comments are short: invariants, non-obvious whys, the public contract. Protocol details that are easy to get wrong
  (byte order, unimplemented values, scale factor arithmetic) get a fuller explanation where they are handled.
- Addresses are wire addresses, from 0, everywhere. "40001" only ever appears to explain that.
- Errors are typed structs matching one sentinel with `Is`, or wrapping one (`sunspec.PointError`), so `errors.Is`
  works. `sunspec` errors start with `sunspec: `.
- Options have no prefix: `sunspec.WithBases`.
- Getters return `(value, ok)`, never an error, and are nil-safe on `*Point` and `*Group`.

## Invariants

- **Points exist only after the first Read**, and a model whose groups are counted by a point is laid out again by each
  Read. One without keeps its layout: its points stay valid (`counted`), but the doc promises only until the next Read.
- **Layout always ends**: `model.Parse` refuses a group without points, so each repetition takes a register, and a
  group repeating to the end only as the model's last, without groups (`size` divides by it).
- **Setters encode into a scratch buffer and copy only on success**, so a refused value changes nothing.
- **A model from a Device refuses non-writable points, one from NewModel does not**: the simulator sets anything, and
  checks writability itself on Modbus writes, before applying any.
- **Simulator models change only inside `Update`**, under the lock reads and writes are served under, which the hooks
  run under too. A hook of `OnWrite` failing restores every model from the copy taken before the write
  (`registers`, `restore`), so a refused write changes nothing, what the hooks changed included.
- **A `Loopback`'s timeout costs ~100ns per request in `BenchmarkModelRead`**, without allocation: a regression there
  is `modbus`'s, to fix there.
- **`model.Lookup` decodes from `encoded`, a constant**: a table of literals sat in RAM and overflowed a Pico; one
  function per model took TinyGo over 10 minutes to compile. `reader` returns slices of the constant, so strings stay
  in flash.

## Decisions not to revert

- **No dependency but our own `modbus`**: simonvetter/modbus has a stateful unit, no ctx, and logs to stdout.
- **`Model.Write` uses FC16**, one register included: devices disagree on which a single register needs, and `modbus`
  keeps FC6 a call of its own.
- **Exceptions at a base or a header are not errors in `Discover`**: they move to the next base, or end the models.
  A transport error returns at once, rather than time out at each base.
- **Unimplemented values are pysunspec2's**, SunSpec's reference implementation (`sunspec2/mb.py`): `count` at
  0xFFFF like uint16, accumulators at 0, a string by its first byte, a pad filled with 0.
- **A negative scale factor divides** (`scale`), so 2301 × 10^-1 is exactly 230.1.
- **`Point.String` formats an unscaled integer exactly**, not through a float64.
- **Generated definitions keep labels, leave descriptions out**: the JSON has them.

## Tests

- External test packages only (`_test`).
- `sunspec` and `simulator` tests talk through `modbus.Loopback`, so they run under TinyGo, and time in `synctest`
  bubbles: a `Loopback`'s timeout, a `Limit`'s ramp. `counter` records requests, and fails them on demand.
- `model` tests check every generated definition against SunSpec's lengths (`TestDefinitions_Length`) and Parse's
  rules again, and the binary form round trip.
- Each example has an `Example()` with `// Output:`, and `tinygo-run` diffs `tinygo run`'s output with it. Examples
  reach their simulated device through a Loopback. 07-replay runs on the real clock: its replay polls 50ms away from
  what it recorded.
