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
let point = { x: 1, y: 2, "with space": true };
```

### Object literals

`{ key: value, ... }` builds an object. Keys are identifiers, keywords
(`{ set: 1, class: 2 }`), string literals or integer literals (stored as the
string `"7"`). `{ name }` is shorthand for `{ name: name }`. Values are
evaluated left to right, a trailing comma is allowed, and a repeated key keeps
the last value. In statement position `{` still opens a block.

```dryad
let name = "dryad";
let config = {
    name,
    version: 2,
    tags: ["lang", "vm"],
    nested: { debug: false },
};
print(config.nested.debug);
print(config["version"]);
```

### Element access

`x[key]` reads and `x[key] = value` writes, the same way in the interpreter
and the bytecode VM:

| Container | Key | Missing key / bad index |
|-----------|-----|-------------------------|
| array | integer | throws `Array index out of bounds` |
| object | string | reads `null` |
| class instance | string (fields and methods) | reads `null` |

Any other key type throws `Array index must be an integer` or `Object key must
be a string`. Indexing anything else throws `Cannot access member of
non-object/array value` (read) or `Cannot assign to member of non-object/array
value` (write).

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

`break` and `continue` apply to the innermost `while` or `for` in the same
function. One with no enclosing loop is a runtime error (`'break' outside of a
loop`); it does not reach a loop in the calling function. In a `for` loop,
`continue` still runs the increment. `return;` with no value returns `null`,
and a bare `return;` in a constructor ends it early.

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
| Comparison | `==` `!=` `<` `<=` `>` `>=` |
| Logical | `!` `&&` `\|\|` |
| Bitwise | `&` `\|` `^` `~` `<<` `>>` |
| Assignment | `=` `+=` `-=` `*=` `/=` |
| Member / call | `.` `()` `[]` |

`&&` and `||` short-circuit and return the operand that decided the result, not a forced boolean. `true && 10` is `10`. `false && boom()` does not call `boom()`.

Integer `/` truncates toward zero (`10 / 3` is `3`). Integer `/` or `%` with a zero divisor throws. Float division is unchanged.

Integers are 64-bit two's complement. `+`, `-`, `*` and unary `-` wrap on overflow: `9223372036854775807 + 1` is `-9223372036854775808`. `INT64_MIN / -1` is `INT64_MIN` and `INT64_MIN % -1` is `0`; neither traps. `%` takes the sign of the dividend (`-7 % 2` is `-1`). An integer literal larger than `9223372036854775807` is a parse error (`Integer literal out of range`). Write the minimum as `-9223372036854775807 - 1`.

Unary `-` accepts integers and floats (`-0.0` stays negative zero); anything else throws `Unary minus requires numeric operand`.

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
