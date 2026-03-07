# swagsh
****

This is a lightweight, fast shell written in Rust, designed to be as compatible with POSIX as possible, and ideal for scenarios where a small and efficient `/bin/sh` alternative is needed. It implements interactive shell features, command execution, and support for shell scripts.

---

## Features

- **Interactive shell** with line editing and command history and color support.
- **Builtin commands** for basic functionality.
- **Command execution** with the `-c` flag for running one-off commands.
- **Script execution**: pass a path to a shell script for execution.
- **POSIX-like behavior**: aiming for compatibility with shell scripts that work in `/bin/sh`.

---

## Installation

To install swagsh, follow the instructions in the [README](https://github.com/takashialpha/core-shell#installation).

---

## License

This project is licensed under the Apache-2.0 License. See the [LICENSE](https://github.com/takashialpha/core-shell/blob/main/LICENSE) file for details.