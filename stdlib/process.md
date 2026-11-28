# @std/process

The running process: command-line arguments, environment variables, the working
directory, the process id, and exit.

**Source:** `src/stdlib/@std/process/process.dryad`

## Import

```dryad
import {
    Process_Arguments, Process_ScriptPath,
    Process_GetEnv, Process_HasEnv, Process_SetEnv, Process_UnsetEnv, Process_Environment,
    Process_CurrentDirectory, Process_ChangeDirectory, Process_Id, Process_Exit
} from "@std/process";
```

## Error convention

- Functions that produce no value return `null | error`.
- Functions that produce a value return `[value, error]`.
- Invalid arguments yield `ArgumentException`: a variable name that is not a
  non-empty string without `=` or NUL, a value with NUL, an empty path, or an
  exit code outside 0–255.
- A failed directory change yields `DirectoryNotFoundException`. Other operating
  system failures yield `IOException`.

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

Changes are visible to the host process: a C++ program that embeds the
interpreter, and processes started after the change.
