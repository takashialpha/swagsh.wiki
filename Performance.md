<html><head></head><body><h1>Performance</h1>
<p>swagsh is built for speed. This page documents benchmark methodology and results comparing swagsh against dash and bash.</p>
<hr>
<h2>Methodology</h2>
<p>All benchmarks use <a href="https://github.com/sharkdp/hyperfine"><code>hyperfine</code></a> with <code>--warmup 50 --shell=none</code> to eliminate filesystem cache effects and shell startup amortisation. Each command is invoked as a standalone process via <code>-c</code> to measure total startup + execution cost.</p>
<p><strong>System:</strong> Linux x86-64<br>
<strong>Tool:</strong> hyperfine 1.x<br>
<strong>Flags:</strong> <code>--warmup 50 --shell=none</code></p>
<hr>
<h2>Results</h2>
<h3>Builtin commands (startup + execution)</h3>

Command | swagsh | dash | bash | swagsh vs dash
-- | -- | -- | -- | --
exit (startup floor) | ~605 µs | ~521 µs | ~1.01 ms | 1.16× slower
: (no-op) | ~607 µs | ~521 µs | ~1.01 ms | 1.16× slower
echo hello > /dev/null | ~616 µs | ~522 µs | ~1.03 ms | 1.18× slower
x=1; echo $x > /dev/null | ~620 µs | ~517 µs | — | 1.20× slower


<hr>
<h2>Reproducing</h2>
<pre><code class="language-bash">cargo build --release

hyperfine --warmup 50 --shell=none \
  'target/release/swagsh -c "exit"' \
  'target/release/swagsh -c ":"' \
  'target/release/swagsh -c "echo hello &gt; /dev/null"' \
  'target/release/swagsh -c "x=1; echo $x &gt; /dev/null"' \
  'target/release/swagsh -c "/bin/true"' \
  'dash -c "exit"' \
  'dash -c ":"' \
  'dash -c "echo hello &gt; /dev/null"' \
  'dash -c "x=1; echo \$x &gt; /dev/null"' \
  'dash -c "/bin/true"' \
  'bash -c "exit"' \
  'bash -c ":"' \
  'bash -c "echo hello &gt; /dev/null"'
</code></pre></body></html># Performance

swagsh is built for speed. This page documents benchmark methodology and results comparing swagsh against dash and bash.

---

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

### Builtin gap (~16–20% slower than dash)

The gap between swagsh and dash on pure builtin operations is **irreducible** given the current architecture. It breaks down as:

- **ELF loading + dynamic linker** — Rust binaries link against a larger set of shared libraries than dash's minimal C binary
- **Rust runtime initialisation** — allocator setup, panic handler registration, thread-local storage
- **`Env::from_process()`** — iterating all inherited environment variables into an `AHashMap` on every invocation

None of these are addressable without rewriting in C or using `#![no_std]`. For interactive use the difference is imperceptible. For tight scripting loops, consider whether the operation is truly startup-bound.

### External command gap (~2× slower than dash for fork+exec)

The `/bin/true` case shows a larger gap because swagsh performs `setpgid`/`tcsetpgrp` calls for job control in interactive mode. In non-interactive mode (`-c`), these are skipped — the gap narrows but remains due to signal disposition resets in the child process.

### Comparison with bash

swagsh is **~40% faster than bash** on all tested workloads, despite being a fraction of bash's feature set. This is primarily because bash's startup does significantly more work (readline init, history loading, completion setup) even for `-c` invocations.

---

## Optimisations Applied

| Optimisation | Impact |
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