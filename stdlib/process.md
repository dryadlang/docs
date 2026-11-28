# @std/process

The running process (command-line arguments, environment variables, the working
directory, the process id, exit) and the programs it starts.

**Source:** `src/stdlib/@std/process/` (`process.dryad` is the barrel,
`child_process.dryad` starts programs)

## Import

```dryad
import {
    Process_Arguments, Process_ScriptPath,
    Process_GetEnv, Process_HasEnv, Process_SetEnv, Process_UnsetEnv, Process_Environment,
    Process_CurrentDirectory, Process_ChangeDirectory, Process_Id, Process_Exit,
    Process_Run, Process_Spawn, ProcessOptions, ProcessResult, ChildProcess, ProcessSignal
} from "@std/process";
```

## Error convention

- Functions that produce no value return `null | error`.
- Functions that produce a value return `[value, error]`.
- Invalid arguments yield `ArgumentException`: a variable name that is not a
  non-empty string without `=` or NUL, a value with NUL, an empty path, or an
  exit code outside 0–255.
- A failed directory change yields `DirectoryNotFoundException`. A program that
  cannot be found yields `FileNotFoundException`. Other operating system
  failures yield `IOException`.
- A program that runs and exits with a failing status is not an error: check
  `result.success` or `result.exitCode`.

## API

| Function | Returns | Description |
|----------|---------|-------------|
| `Process_Arguments()` | `[string]` | The arguments after the script path, as given. A fresh array on each call |
| `Process_ScriptPath()` | `string` | The script path as given on the command line (`""` when Dryad is embedded) |
| `Process_GetEnv(name)` | `[string \| null, error]` | The variable's value, or `null` when it is not set |
| `Process_HasEnv(name)` | `[bool, error]` | Whether the variable is set, possibly to `""` |
| `Process_SetEnv(name, value)` | `null \| error` | Sets the variable for this process and the processes it starts |
| `Process_UnsetEnv(name)` | `null \| error` | Removes the variable. It is not an error if it was not set |
| `Process_Environment()` | `object` | Every variable, from name to value |
| `Process_CurrentDirectory()` | `[string, error]` | The absolute working directory |
| `Process_ChangeDirectory(path)` | `null \| error` | Changes the working directory. A relative path resolves from the current one |
| `Process_Id()` | `integer` | The operating system's process id |
| `Process_Exit(code = 0)` | does not return | Ends the process with status `code` (0–255), after flushing output. Returns an error, without exiting, for an invalid code |
| `Process_Run(command, input = null, options = null)` | `[ProcessResult, error]` | Runs a program to completion. Writes `input` to its stdin and captures stdout and stderr |
| `Process_Spawn(command, options = null)` | `[ChildProcess, error]` | Starts a program and returns at once |

### Child processes

A `command` is an array: the program, then its arguments. No shell is involved,
so arguments need no quoting and cannot inject commands. The program is looked
up in `PATH` unless it contains a `/`.

| `ProcessOptions` field | Default | Meaning |
|------------------------|---------|---------|
| `cwd` | `null` | Working directory of the child (`null`: this process's) |
| `env` | `null` | Object from name to value that *replaces* the environment (`null`: inherit) |
| `stdin`, `stdout`, `stderr` | `"pipe"` | `"pipe"` connects the stream to this process, `"inherit"` shares this process's stream, `"null"` uses `/dev/null` |

| `ProcessResult` field | Meaning |
|-----------------------|---------|
| `exitCode` | Exit status, or `null` when a signal ended the process |
| `signal` | Signal that ended the process, or `null` |
| `stdout`, `stderr` | Captured output, or `null` for a stream that was not piped |
| `success` | `exitCode == 0` |

| `ChildProcess` member | Returns | Description |
|-----------------------|---------|-------------|
| `pid` | `integer` | Process id |
| `write(text)` | `null \| error` | Writes all of `text` (any bytes) to stdin. Output that arrives meanwhile is kept |
| `closeInput()` | `null` | Closes stdin, so the child reads end of file |
| `wait()` | `[ProcessResult, error]` | Closes stdin, reads the rest of the output and waits. Later calls return the same result |
| `hasExited()` | `bool` | Whether the process has ended (without blocking) |
| `kill(signal = 15)` | `null \| error` | Sends a signal (`ProcessSignal.Terminate`, `.Kill`, `.Interrupt`, `.Hangup`) |
| `dispose()` | `null` | Closes the pipes. It does not stop the process: call `wait()` first |

All pipes are serviced together. While input is written, output is read into
memory, so a child that writes a lot before it reads all its input cannot
deadlock. Output is kept in memory until `wait()`, so `Process_Run` suits
programs whose output fits there.

## Command-line arguments

Everything after the script path belongs to the script, including tokens that
look like `dryad` options:

```text
$ dryad greet.dryad Ada --loud
```

```dryad
import { Process_Arguments, Process_Exit } from "@std/process";

let args = Process_Arguments();
if (__runtime_array_length(args) == 0) {
    print("usage: dryad greet.dryad <name> [--loud]");
    Process_Exit(2);
}
let greeting = "Hello, " + args[0];
if (__runtime_array_length(args) > 1 && args[1] == "--loud") {
    greeting = greeting + "!";
}
print(greeting);
```

```text
Hello, Ada!
```

`dryad` options such as `--vm` and `--allow-net` go before the script path:
`dryad --vm greet.dryad Ada`.

## Environment variables

`Process_GetEnv` tells an unset variable (`null`) from an empty one (`""`):

```dryad
import { Process_GetEnv, Process_SetEnv, Process_UnsetEnv } from "@std/process";

Process_SetEnv("APP_MODE", "test");
print(Process_GetEnv("APP_MODE")[0]);     // test
Process_UnsetEnv("APP_MODE");
print(Process_GetEnv("APP_MODE")[0]);     // null
print(Process_GetEnv("A=B")[1]);          // Environment variable name must not contain '=' or NUL
```

Changes are visible to the host process (a C++ program that embeds the
interpreter) and to child processes started after the change.

## Running programs

```dryad
import { Process_Run, Process_Spawn, ProcessOptions } from "@std/process";

let sorted = Process_Run(["sort"], "pear\napple\nfig\n")[0];
print(sorted.stdout);

let failing = Process_Run(["sh", "-c", "echo oops >&2; exit 3"])[0];
print(failing.exitCode);
print(failing.stderr);

print(Process_Run(["no-such-tool"])[1]);

let options = new ProcessOptions();
options.cwd = "/";
options.env = { "GREETING": "hi" };
print(Process_Run(["sh", "-c", "echo $GREETING from $(pwd)"], null, options)[0].stdout);

let child = Process_Spawn(["sh", "-c", "read name; echo \"hello $name\""])[0];
child.write("Ada\n");
let result = child.wait()[0];
child.dispose();
print(result.stdout);
```

```text
apple
fig
pear

3
oops

Cannot start 'no-such-tool': no such program
hi from /

hello Ada

```

A process that ignores its stdin can exit before `Process_Run` finishes writing
`input`. The rest of the input is then discarded, and this is not an error.
