# Modules & Imports

Dryad uses ES6-style modules: named imports, explicit exports, and scoped package paths.

## Import syntax

```dryad
import { List, Map } from "@std/collections";
import { Fs_ReadFile } from "@std/io/file";
import { Vec2 } from "@test/geom";
```

- **Scoped paths** (`@std/...`, `@vendor/pkg`) resolve via stdlib root and `DRYAD_LIBRARY_PATH`
- **Relative paths** (`./utils`, `../shared`) resolve from the importing file

### Side-effect imports

`import "path";` runs a module without binding any of its names. Use it for
modules that do their work when they load, such as registering a driver,
plugin or handler with a registry.

```dryad
// plugins/registry.dryad
let names = [];
function Registry_Add(name) { __runtime_array_push(names, name); return null; }
function Registry_Names() { return names; }
```

```dryad
// plugins/csv.dryad: registers itself when loaded
import { Registry_Add } from "./registry";
Registry_Add("csv");
```

```dryad
// main.dryad
import "./plugins/csv";
import { Registry_Names } from "./plugins/registry";
print(Registry_Names()[0]);
```

```text
csv
```

- A module runs once per program, however many times and however it is
  imported, so `import "x";` followed by `import { a } from "x";` shares one
  module instance.
- Nothing is defined in the importing file. To use a name, import it by name.
- A missing module is an error, the same as with a named import. Cycles
  through side-effect imports are detected too.

## Export syntax

```dryad
export function compute(x) { return x * 2; }
export class Widget { }
export let VERSION = "1.0";

export { helper } from "./internal/helpers";
```

| Modifier | Visibility |
|----------|------------|
| `export` | Available to importers |
| `internal` | Package-private (not re-exported) |
| (none) | Top-level, implicit export in scripts; controlled in `.dyd` libraries |

## File extensions

| Extension | Role |
|-----------|------|
| `.dryad` | Script / module source (legacy name, kept forever) |
| `.dyd` | Preferred short extension for libraries |
| `.dyl` | Compiled library binary (import without source) |
| `.dryadc` | Single-script bytecode cache |

## Resolution order

1. Relative path from importing file
2. `@scope/name` → `DRYAD_LIBRARY_PATH` / `dryad_modules/`
3. Source: `.dyd` preferred, `.dryad` fallback
4. Binary: `.dyl` when source is absent

## Environment

| Variable | Purpose |
|----------|---------|
| `DRYAD_STDLIB_DIR` | Path to `stdlib/` (default: next to binary) |
| `DRYAD_LIBRARY_PATH` | Colon-separated library search paths |

## Packages (dryad.toml)

For multi-module projects with dependencies:

```toml
name = "@acme/myapp"
version = "0.1.0"

[dependencies]
"@test/geom" = "../libs/@test/geom"
```

```bash
dryad install              # installs to dryad_modules/
```

See [packages guide](../libraries/packages.md) and [DRYAD_TOML](../implementation/tooling/DRYAD_TOML.md).

## Circular imports

The compiler detects import cycles statically and reports the cycle path.

## User libraries

Full architecture: [libraries/overview.md](../libraries/overview.md).

## See also

- [Standard library index](../stdlib/README.md)
- [Library system architecture](../implementation/architecture/LIBRARY_SYSTEM.md)
