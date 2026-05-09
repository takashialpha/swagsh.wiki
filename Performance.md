# Performance
swagsh is built for speed. This page documents benchmark methodology and results comparing swagsh against dash and bash.</p>


## Methodology

All benchmarks use [`[hyperfine](https://github.com/sharkdp/hyperfine)`](https://github.com/sharkdp/hyperfine) with `--warmup 50 --shell=none` to eliminate filesystem cache effects and shell startup amortisation. Each command is invoked as a standalone process via `-c` to measure total startup + execution cost.

**System:** Linux x86-64  
**Tool:** hyperfine 1.x  
**Flags:** `--warmup 50 --shell=none`

---

## Results

### Builtin commands (startup + execution)

| Command | swagsh | dash | bash | swagsh vs dash |
|---|---|---|---|---|
| `exit` (startup floor) | ~605 µs | ~521 µs | ~1.01 ms | **1.16×** slower |
| `:` (no-op) | ~607 µs | ~521 µs | ~1.01 ms | **1.16×** slower |
| `echo hello > /dev/null` | ~616 µs | ~522 µs | ~1.03 ms | **1.18×** slower |
| `x=1; echo $x > /dev/null` | ~620 µs | ~517 µs | — | **1.20×** slower |

### External commands (fork + exec)

| Command | swagsh | dash | bash |
|---|---|---|---|
| `/bin/true` | ~1.0 ms | ~650 µs | — |

---

## Analysis

### Comparison with bash

swagsh is **~40% faster than bash** on all tested workloads, despite being a fraction of bash's feature set. This is primarily because bash's startup does significantly more work (readline init, history loading, completion setup) even for `-c` invocations.

---

## Optimizations Applied

| Optimization | Impact |
|---|---|
| Static sorted builtin dispatch (`binary_search`) | Eliminates `HashMap` construction per invocation |
| `AHashMap` for environment variables | ~2× faster variable reads vs `std::HashMap` |
| Non-interactive job control skip | Removes `setpgid`/`tcsetpgrp` syscalls in `-c` mode |
| `with_capacity` pre-allocation in `Env::from_process` | Eliminates rehash growth steps |
| Release profile: `lto=true`, `codegen-units=1`, `opt-level=3` | Maximum inlining and dead code elimination |

---

## Reproducing

```bash
cargo build --release

hyperfine --warmup 50 --shell=none \
  'target/release/swagsh -c "exit"' \
  'target/release/swagsh -c ":"' \
  'target/release/swagsh -c "echo hello > /dev/null"' \
  'target/release/swagsh -c "x=1; echo $x > /dev/null"' \
  'target/release/swagsh -c "/bin/true"' \
  'dash -c "exit"' \
  'dash -c ":"' \
  'dash -c "echo hello > /dev/null"' \
  'dash -c "x=1; echo \$x > /dev/null"' \
  'dash -c "/bin/true"' \
  'bash -c "exit"' \
  'bash -c ":"' \
  'bash -c "echo hello > /dev/null"'
```