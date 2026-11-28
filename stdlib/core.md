# @std/core

The core contracts (interfaces), their helpers, and the error factories used across
the standard library.

**Source:** `src/stdlib/@std/core/` — import everything from `@std/core`.

## Contracts

A contract is an interface: a class that declares `implements IContract` promises its
members, the class declaration fails if one is missing (see
[Interfaces as contracts](../language/syntax.md#interfaces-as-contracts)), and
`value instanceof IContract` tests for it at runtime. Code written against a contract
works with any implementation, whether from the stdlib or from another package.

| Contract | Members | Implemented by |
|----------|---------|----------------|
| `IResource` | `dispose()` — release the resource; calling it twice is harmless | `Stream` and its subclasses, `Socket`, `TcpClient`, `TcpListener`, `UdpClient` |
| `IIterable` | `forEach(callback)`, `iterator()` | `List`, `Map`, `Set`, `Queue` |
| `IIterator` | `hasNext()`, `next()` (null once exhausted) | `ArrayIterator`, and every collection's `iterator()` |
| `IEquivalent` | `equals(other)` | your value types |
| `IOrdered` | `compareTo(other)` — negative, zero or positive | your value types |
| `IJsonValue` | `toJson()` — a JSON-compatible value | your types, for `@std/json` |

Collection contracts (`ICountable`, `ISequence`, `IKeyed`) are in
[@std/collections](collections.md#contracts).

`IDisposable` (now `IResource`) and `IEnumerable` (now `IIterable`, which extends it)
are the original names and still work; new code should use the new ones.

### Example: a value type

```dryad
import { IEquivalent, IOrdered } from "@std/core";
import { List, Map } from "@std/collections";

class Money implements IEquivalent, IOrdered {
    constructor(cents) {
        this.cents = cents;
    }

    equals(other) {
        return other instanceof Money && other.cents == this.cents;
    }

    compareTo(other) {
        return this.cents - other.cents;
    }
}

let prices = new List();
prices.add(new Money(300));
prices.add(new Money(100));
prices.sort();
print(prices.get(0).cents);                 // 100
print(prices.contains(new Money(300)));     // true

let names = new Map();
names.put(new Money(100), "one euro");
print(names.get(new Money(100)));           // one euro
```

### Helpers

| Function | Returns | Description |
|----------|---------|-------------|
| `Core_Equals(a, b)` | `bool` | `a == b`, except that an `IEquivalent` `a` decides through `a.equals(b)` |
| `Core_Compare(a, b)` | `[int, error]` | `-1`, `0` or `1`: numbers numerically (integers and floats together), strings by bytes, `false < true`, `IOrdered` values through `compareTo`. Other combinations give an error such as `Cannot compare integer with string` |
| `new ArrayIterator(items, count = -1)` | `IIterator` | Iterates the first `count` values of an array (all when `-1`) |

Collections use these: `List.indexOf`/`contains` and `Map`/`Set` key lookup go through
`Core_Equals`, and `List.sort()` through `Core_Compare`.

## Exception factories

Errors are **values** (strings), not thrown exceptions:

```dryad
import { ArgumentException, IOException } from "@std/core/exceptions";

function validate(x) {
    if (x == null) {
        return ArgumentException("x cannot be null");
    }
    return null;  // no error
}
```

| Factory | Use case |
|---------|----------|
| `Exception` | Generic error |
| `ArgumentException` | Invalid argument |
| `ArgumentNullException` | Null parameter |
| `ArgumentOutOfRangeException` | Index/range error |
| `IOException` | I/O failure |
| `FileNotFoundException` | Missing file |
| `DirectoryNotFoundException` | Missing directory |
| `EndOfStreamException` | Read past EOF |
| `InvalidOperationException` | Invalid state |
| `ObjectDisposedException` | Use after dispose |
| `IndexOutOfRangeException` | Array index error |
| `KeyNotFoundException` | Map key missing |
| `NetworkException` | Network failure |
| `SocketException` | Socket error |
| `HttpException` | HTTP protocol error |

## Pattern

```dryad
let err = someOperation();
if (err != null) {
    // handle error string
    return err;
}
```

## See also

- [I/O errors](io.md) — path validation helpers
- [Net errors](net.md) — socket error helpers
