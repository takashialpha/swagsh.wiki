<html><head></head><body><h1>swagsh Wiki</h1>
<p>Welcome to the <strong>swagsh</strong> wiki — a sleek, high-performance POSIX-compatible shell built in Rust.</p>
<hr>
<h2>Pages</h2>

Page | Description
-- | --
Usage | Full command reference, builtins, syntax, examples
Performance | Benchmarks vs dash and bash, methodology, optimisations


<p>See the <a>Performance</a> page for full numbers and methodology.</p>
<hr>
<h2>Installation</h2>
<pre><code class="language-bash">git clone https://github.com/takashialpha/swagsh.git
cd swagsh
cargo build --release
sudo cp target/release/swagsh /usr/local/bin/swagsh
</code></pre>
<blockquote>
<p>⚠️ Do not replace <code>/bin/sh</code> without thorough testing. The project is under active development.</p>
</blockquote>
<hr>
<h2>Source</h2>
<p><a href="https://github.com/takashialpha/swagsh">github.com/takashialpha/swagsh</a> — Apache-2.0</p></body></html># swagsh Wiki

Welcome to the **swagsh** wiki — a sleek, high-performance POSIX-compatible shell built in Rust.

---

## Pages

| Page | Description |
|---|---|
| [Usage](Usage) | Full command reference, builtins, syntax, examples |
| [Performance](Performance) | Benchmarks vs dash and bash, methodology, optimisations |

---

## What is swagsh?

swagsh is a shell built from scratch in Rust, targeting POSIX compliance with common bash-ish extensions. It is designed to be fast, correct, and readable — not a bash replacement, but a capable daily driver that starts and runs at near-dash speeds.

---

## Quick Reference

```bash
swagsh                      # interactive REPL
swagsh -c "echo hello"      # execute command string
swagsh script.sh arg1       # run script
swagsh -n script.sh         # syntax check only
swagsh -P                   # private mode (no history)
swagsh -N                   # skip config file
```

---

## Feature Summary

| Category | Status |
|---|---|
| Pipelines, redirections, heredocs | ✅ |
| `if` / `for` / `while` / `until` / `case` | ✅ |
| Functions, subshells, brace groups | ✅ |
| `test` / `[` / `[[` — all operator classes | ✅ |
| Aliases with word-splitting | ✅ |
| Job control — `fg` / `bg` / `kill` / `Ctrl-Z` | ✅ |
| Tab completion — builtins, aliases, PATH | ✅ |
| Persistent history | ✅ |
| Tilde expansion everywhere | ✅ |
| Glob with path prefixes (`src/*.rs`) | ✅ |
| Variable expansion and parameter ops | ✅ |
| POSIX §2.9.1 assignments (`FOO=bar cmd`) | ✅ |
| `read`, `shift`, `break`, `continue` | ✅ |
| `PS1` with `\w`, `\u`, `\h`, `\$` | ✅ |

---

## Performance at a Glance

swagsh sits **~16% slower than dash** and **~40% faster than bash** on builtin operations. The gap with dash is the irreducible cost of Rust runtime startup vs a bare C binary — not a code quality issue.

| Shell | Relative speed (builtins) |
|---|---|
| dash | fastest |
| **swagsh** | **~1.16× slower than dash** |
| bash | ~1.65× slower than dash |

See the [Performance](Performance) page for full numbers and methodology.

---

## Installation

```bash
git clone https://[github.com/takashialpha/swagsh](https://github.com/takashialpha/swagsh).git
cd swagsh
cargo build --release
sudo cp target/release/swagsh /usr/local/bin/swagsh
```

> ⚠️ Do not replace `/bin/sh` without thorough testing. The project is under active development.

---

## Source

[github.com/takashialpha/swagsh](https://github.com/takashialpha/swagsh) — Apache-2.0