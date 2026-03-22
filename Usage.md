<html><head></head><body><h1>Usage</h1>
<h2>Starting swagsh</h2>
<pre><code class="language-bash"># Interactive REPL
swagsh

# Execute a command string directly
swagsh -c "echo hello world"

# Run a script file
swagsh script.sh
swagsh script.sh arg1 arg2 arg3   # $1=$arg1, $2=$arg2, ...

# Syntax check without executing
swagsh -n script.sh

# Private mode — history is not read or written
swagsh -P

# Skip config file (~/.swagshrc)
swagsh -N
</code></pre>
<hr>
<h2>Command Line Flags</h2>

Flag | Long | Description
-- | -- | --
-c CMD |   | Execute command string and exit
-n | --no-execute | Parse only, do not execute
-P | --private | Disable history read/write
-N | --no-config | Skip sourcing config file

</body></html>