# Usage

## Running Core Shell

You can run Core Shell interactively or execute a shell script.

### 1. Interactive Mode

To start an interactive session:

```sh
core-shell
```

This will start the shell where you can type commands.

### 2. Run a Command with `-c`

You can run a single command with the `-c` flag. For example:

```sh
core-shell -c "echo Hello, World!"
```

This will run the command `echo Hello, World!` and then exit.

### 3. Execute a Script

To execute a shell script, pass the path to the script as an argument:

```sh
core-shell /path/to/script.sh
```

---

## Flags and Options

- `-c, --command <command>` — Run a single command and exit.
- `--license` — Displays license information.
- `-V, --version` — Prints the version of Core Shell.
- `-h, --help` — Displays help information for the shell.

---

## Example Commands

- **Run `echo` command**:  
  ```sh
  core-shell -c "echo Hello, World!"
  ```

- **Run a script**:  
  ```sh
  core-shell /path/to/your_script.sh
  ```

- **Show license information**:  
  ```sh
  core-shell --license
  ```

## Configuration/History File (.coresh)
Located in ~/.coresh, it should look like this by default:

```toml
[config]
save_history = true
max_history = 32

[history]
lines = []
```
**save_history**: bool
2 possible values, `true` or `false`, it decides if coreshell 
is going to save history or not.

**max_history**: usize
it defines the maximum number of lines it can store. a valid value is from 0 to 
`18446744073709551615` or `4294967295`, depending if your cpu is 32 or 64 bit. 

> Any typo that turns it into a invalid toml file, or mismatch types, resets the file.

***
