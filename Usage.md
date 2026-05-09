# Starting `swagsh`

## Interactive REPL

```sh
swagsh
```

## Execute a command string directly

```sh
swagsh -c "echo hello world"
```

## Run a script file

```sh
swagsh script.sh
swagsh script.sh arg1 arg2 arg3   # $1=$arg1, $2=$arg2, ...
```

## Syntax check without executing

```sh
swagsh -n script.sh
```

## Private mode — history is not read or written

```sh
swagsh -P
```

## Skip config file (`~/.swagshrc`)

```sh
swagsh -N
```

---

# Command Line Flags

| Flag | Long | Description |
|---|---|---|
| `-c CMD` | — | Execute command string and exit |
| `-n` | `--no-execute` | Parse only, do not execute |
| `-P` | `--private` | Disable history read/write |
| `-N` | `--no-config` | Skip sourcing config file |