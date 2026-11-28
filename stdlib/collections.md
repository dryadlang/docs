# @std/collections

Dynamic collections without generics (untyped values for now). Each implements the
collection contracts below, so code written against `ICountable`, `ISequence` or
`IKeyed` also works with collections from other packages.

## Modules

| Module | Purpose |
|--------|---------|
| `list.dryad` | Dynamic array with bounds checking, `map`/`filter`/`reduce` |
| `map.dryad` | Key-value store with `put`/`get`/`has`/`delete` |
| `set.dryad` | Unique values (backed by `Map`) |
| `queue.dryad` | FIFO queue with circular buffer, `enqueue`/`dequeue`/`peek` |
| `contracts.dryad` | `ICountable`, `ISequence`, `IKeyed` |
| `../collections.dryad` | Barrel: `import { List, Map, Set, Queue, ICountable, ISequence, IKeyed } from "@std/collections"` |

## Contracts

| Contract | Members | Implemented by |
|----------|---------|----------------|
| `ICountable` | `readonly count` | `List`, `Map`, `Set`, `Queue` |
| `ISequence` | `ICountable` + `IIterable` + `get(index)`, `set(index, value)` | `List` |
| `IKeyed` | `ICountable` + `IIterable` + `get(key)`, `put(key, value)`, `has(key)`, `delete(key)`, `keys()`, `values()` | `Map` |

`IIterable` (`forEach`, `iterator()`) comes from [@std/core](core.md#contracts).
Iterators are snapshots: values added after `iterator()` is called are not visited.

Equality goes through `Core_Equals`: `List.indexOf`/`contains` and `Map`/`Set` keys
match `IEquivalent` values by `equals()`, and everything else with `==`.

## Quick start

```dryad
import { List, Map, Set, Queue } from "@std/collections";

let list = new List();
list.add(1);
list.add(2);

let map = new Map();
map.put("name", "Dryad");

let unique = new Set();
unique.add("a");
unique.add("a"); // ignored
```

## API

**List**
- `new List()` — default capacity 16
- `new List(64)` — custom initial capacity
- `get(index)`, `set(index, value)`, `add`, `insert`, `remove`, `removeAt`
- `count`, `indexOf(item)`, `contains(item)`, `forEach`, `iterator()`
- `sort()` — in place, stable, in `Core_Compare` order (numbers, strings, booleans,
  `IOrdered` values). Returns `null`, or an error such as `Cannot compare string with
  integer`; then the list is left unchanged
- `map(function(x) { ... })`, `filter(...)`, `reduce(...)`

**Map**
- `put(key, value)`, `get(key)`, `has(key)`, `delete(key)`
- `keys()`, `values()` → `List`
- `count` (also `size`), `forEach(callback(key, value))`, `iterator()` over `[key, value]`
  pairs in insertion order

**Set**
- `add(item)`, `has(item)`, `delete(item)`, `clear`, `forEach`, `iterator()`
- `count` (also `size`)

**Queue**
- `new Queue()` — default capacity 16
- `new Queue(64)` — custom buffer size
- `enqueue(item)`, `dequeue()`, `peek()`, `isEmpty()`, `clear`, `count`, `forEach` and
  `iterator()` (FIFO order)

## Running examples

```bash
./bin/dryad examples/03-collections/collections_usage.dryad
```
