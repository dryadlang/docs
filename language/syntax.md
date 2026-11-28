# Syntax Reference

Summary of Dryad surface syntax as implemented in `src/`. For the full formal spec see [dryad_theoretical_foundation_v2.pdf](../specification/theory/dryad_theoretical_foundation_v2.pdf).

## Literals

```dryad
let n = 42;
let pi = 3.14;
let name = "Dryad";
let ok = true;
let empty = null;
let items = [1, 2, 3];
```

## Variables

```dryad
let x = 1;          // mutable binding
const y = 2;        // constant (enforced at runtime)
```

## Functions

```dryad
function add(a, b) {
    return a + b;
}

async function fetch() {
    return await somePromise();
}

export function publicApi() { return 1; }
internal function helper() { return 2; }
```

## Control flow

```dryad
if (x > 0) {
    print("positive");
} else {
    print("non-positive");
}

while (n > 0) { n = n - 1; }

for (let i = 0; i < 10; i = i + 1) {
    print(i);
}

break;
continue;
return value;
```

## Classes & interfaces

```dryad
class Animal {
    function speak() {
        return "...";
    }
}

class Dog extends Animal {
    function speak() {
        return "woof";
    }
}

interface Drawable {
    function draw(): void;
}

abstract class Shape {
    abstract function area(): number;
}
```

### Interfaces as contracts

An interface lists methods (and properties) that a class promises to provide.
Interfaces can extend other interfaces, and a class can implement several:

```dryad
interface IReader { read(count); }
interface IWriter { write(data); }
interface IStream extends IReader, IWriter { close(); }

class Pipe implements IStream {
    read(count) { return ""; }
    write(data) { return null; }
    close() { return null; }
}
```

A class declaration fails when the contract is not met:

- a missing member: `Class 'Pipe' must implement all abstract members (missing: close)`;
- a method that takes fewer parameters than the interface declares:
  `Method 'write' of class 'Pipe' takes 0 parameter(s) but interface 'IWriter' declares 1`.
  Extra parameters, for example ones with defaults, are allowed.

An interface can only extend interfaces, and cannot be instantiated with `new`.

`value instanceof T` is `true` when `value` is an instance of class `T`, of a subclass
of it, or of a class that implements interface `T` (directly, through a superclass, or
through interface inheritance). It is `false` for anything that is not a class instance
(`null`, numbers, strings, arrays, objects, and classes themselves). The right-hand side
must be a class or interface. `instanceof` binds like `<`:

```dryad
function closeIfPossible(resource) {
    if (resource instanceof IStream) {
        resource.close();
    }
}
```

Code that uses `instanceof` runs in the interpreter; in `--vm` mode a function that
contains it falls back to the interpreter, with the same result.

### Properties

```dryad
class Point {
    get x(): number { return this._x; }
    set x(v: number) { this._x = v; }
    readonly label: string;
}
```

### Construction

```dryad
let p = new Point(3, 4);
p.x = 10;
```

## Operators

| Category | Operators |
|----------|-----------|
| Arithmetic | `+` `-` `*` `/` `%` |
| Comparison | `==` `!=` `<` `<=` `>` `>=` `instanceof` |
| Logical | `!` `&&` `\|\|` |
| Bitwise | `&` `\|` `^` `~` `<<` `>>` |
| Assignment | `=` `+=` `-=` `*=` `/=` |
| Member / call | `.` `()` `[]` |

`&&` and `||` short-circuit and return the operand that decided the result, not a forced boolean. `true && 10` is `10`. `false && boom()` does not call `boom()`.

Integer `/` truncates toward zero (`10 / 3` is `3`). Integer `/` or `%` with a zero divisor throws. Float division is unchanged.

### Precedence and bitwise semantics

From lowest to highest precedence: `||` < `&&` < `|` < `^` < `&` < equality < relational < shifts (`<<` `>>`) < additive < multiplicative < unary (`!` `~` `-`).

- Bitwise operators (`&` `|` `^` `~` `<<` `>>`) accept integer operands only.
- `<<` wraps modulo 2^64.
- `>>` is an arithmetic (sign-preserving) shift.
- Shift counts are masked with `& 63`.
- `~` is a unary operator. There are no compound assignments for bitwise operators (no `&=`, `|=`, `^=`, `<<=`, `>>=`).
- AOT evaluation of bitwise operators is not implemented yet: the AOT slow path returns `null` for them, as it already does for `MOD`/`SUB`/`MUL`/`DIV`. The interpreter and bytecode VM are the supported tiers.

## Decorators

### `@compile(mode)` — execution tier

```dryad
@compile("bytecode")
function fast() { return 1 + 2; }

@compile("AOT")
function native() { return 3 * 4; }
```

Modes: `"interpreter"`, `"bytecode"`, `"AOT"`.

### `@intrinsic(name)` — syscall binding

```dryad
@intrinsic("syscall.read")
extern function __read(fd: number, buf: byte, len: number): number;
```

Used internally by the standard library. Application code should use `@std/*` instead.

## Async / await

```dryad
async function main() {
    let x = await Promise_Resolve(42);
    return x;
}
```

Requires the event loop pump at script end (CLI does this automatically).

## Not yet implemented

These keywords are recognized by the lexer but have no parser support:

- `try`, `catch`, `finally`, `throw`

## See also

- [Modules & imports](modules.md)
- [Execution modes](execution-modes.md)
- [AST diagram](../diagrams/dryad-language/parts/03-ast.puml)
