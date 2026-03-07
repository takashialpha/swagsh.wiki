# Usage

## Running Swagsh

You can run **Swagsh** interactively or execute a shell script.

### 1. Interactive Mode

To start an interactive session:

```sh
swagsh
```

This starts the shell so you can type commands directly.

### 2. Run a Command with `-c`

You can run a single command with the `-c` flag. For example:

```sh
swagsh -c "echo Hello, World!"
```

This runs the command `echo Hello, World!` and then exits.

### 3. Execute a Script

To execute a shell script, pass the path to the script as an argument:

```sh
swagsh /path/to/script.sh
```

---

## Flags and Options

* `-c, --command <command>` — Run a single command and exit.
* `--license` — Display license information.
* `-V, --version` — Print the version of Swagsh.
* `-h, --help` — Display help information.

---

## Example Commands

**Run an `echo` command**

```sh
swagsh -c "echo Hello, World!"
```

**Run a script**

```sh
swagsh /path/to/your_script.sh
```

**Show license information**

```sh
swagsh --license
```

---

## Configuration / History File (`.swagsh`)

The configuration file is located at:

```
~/.swagsh
```