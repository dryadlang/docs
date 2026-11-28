# @std/data

Database access that does not depend on a vendor. Code is written against a small
set of contracts (`IDataSession`, `IRowCursor`...), and a **provider** connects them
to a concrete database. The standard library ships:

- the contracts,
- the shared layer: a driver registry, helpers that work with any provider, SQL text
  utilities and a conformance check for provider authors,
- one reference provider, `memory`: an in-process SQL database written in Dryad.

Drivers for MySQL, PostgreSQL, SQLite, Redis and so on are separate packages that
implement the same contracts. See
[Writing a data provider](../libraries/data-providers.md).

**Source:** `src/stdlib/@std/data/` — import everything from `@std/data`.

## Quick start

```dryad
import { Data_Open, Data_Execute, Data_Query, Data_Scalar } from "@std/data";

let opened = Data_Open("memory:shop");
if (opened[1] != null) {
    print(opened[1]);
}
let db = opened[0];

Data_Execute(db, "CREATE TABLE products (id INTEGER PRIMARY KEY, name TEXT NOT NULL, price REAL)");
Data_Execute(db, "INSERT INTO products VALUES (?, ?, ?), (?, ?, ?)", [1, "pen", 1.5, 2, "book", 12]);

let rows = Data_Query(db, "SELECT name, price FROM products WHERE price > ? ORDER BY price DESC", [1]);
let i = 0;
while (i < __runtime_array_length(rows[0])) {
    print(rows[0][i].name);              // book, then pen
    i = i + 1;
}
print(Data_Scalar(db, "SELECT COUNT(*) FROM products")[0]);    // 2
db.dispose();
```

Switching to another database changes only the URL (and the package that provides
the driver): `Data_Open("mysql://app@db.local/shop")`.

## Results and errors

Every call returns a value or an error string; nothing throws. Calls that produce a
value return a pair `[value, error]`. Check `error` first:

```dryad
let result = Data_Query(db, "SELECT * FROM missing");
if (result[1] != null) {
    print(result[1]);                    // Unknown table 'missing'
}
```

Values that cross the contracts are `null`, integers, floats, strings and booleans.
Parameters are written `?` in the SQL and passed as an array, in order. They are
always sent as values, never spliced into the SQL text.

## Modules

| File | Contents |
|------|----------|
| `contracts.dryad` | `IDataDriver`, `IDataSession`, `IRowCursor`, `IDataTransaction` |
| `data_access.dryad` | Registry (`Data_RegisterDriver`, `Data_Open`, `Data_Drivers`) and helpers |
| `row_cursor.dryad` | `ArrayRowCursor` |
| `sql_text.dryad` | `Sql_QuoteString`, `Sql_Literal`, `Sql_Bind` |
| `conformance.dryad` | `DataConformance_Run` |
| `memory/` | The memory provider (`driver`, `engine`, `parser`, `lexer`) |
| `data.dryad` | Barrel |

## Contracts

| Contract | Members |
|----------|---------|
| `IDataDriver` | `readonly name` (the URL scheme); `open(target)` → `[IDataSession, error]` |
| `IDataSession` (an `IResource`) | `execute(sql, params)` → `[affectedRows, error]`; `query(sql, params)` → `[IRowCursor, error]`; `begin()` → `[IDataTransaction, error]`; `dispose()` |
| `IRowCursor` (an `IResource`) | `readonly columns` (array of names); `next()` → `true`, `false` at the end, or an error string; `get(column)` by name or zero-based index (`null` when unknown or before `next()`); `dispose()` |
| `IDataTransaction` (an `IResource`) | `commit()` and `rollback()` → `null` or an error; `dispose()` rolls back a transaction that is still open |

Reading a cursor by hand:

```dryad
let result = db.query("SELECT id, name FROM products ORDER BY id", []);
let cursor = result[0];
while (cursor.next() == true) {
    print(cursor.get("name"));
}
cursor.dispose();
```

## Registry

| Function | Returns | Description |
|----------|---------|-------------|
| `Data_Open(url)` | `[IDataSession, error]` | `url` is `<driver>:<target>`. The text after the first `:` goes to the driver unchanged, so `mysql://user@host/db` gives the target `//user@host/db` |
| `Data_RegisterDriver(driver)` | `null` or error | Registers an `IDataDriver` under `driver.name`, replacing a driver of the same name |
| `Data_Drivers()` | array | Registered driver names, sorted. `memory` is always registered |

`Data_Open` checks what the driver returns: a driver that answers with something
other than `[session, error]`, or with a session that does not implement
`IDataSession`, gives an error instead.

## Helpers

They work with any `IDataSession`. `params` defaults to `[]`.

| Function | Returns | Description |
|----------|---------|-------------|
| `Data_Execute(session, sql, params)` | `[affectedRows, error]` | `session.execute` with an argument check |
| `Data_Query(session, sql, params)` | `[rows, error]` | Every row as an object keyed by column name (`rows[0].name`) |
| `Data_Scalar(session, sql, params)` | `[value, error]` | First column of the first row; `null` when there are no rows |
| `Data_ReadAll(cursor)` | `[rows, error]` | Reads an `IRowCursor` to the end into objects, then disposes it |
| `Data_Transaction(session, work)` | `null` or error | Calls `work(session)` in a transaction: commits when it returns `null`, rolls back and returns its error otherwise |

```dryad
function transfer(session) {
    let out = Data_Execute(session, "UPDATE accounts SET balance = balance - 10 WHERE id = 1");
    if (out[1] != null) {
        return out[1];
    }
    let into = Data_Execute(session, "UPDATE accounts SET balance = balance + 10 WHERE id = 2");
    return into[1];
}

let err = Data_Transaction(db, transfer);
```

## SQL text helpers

For providers whose protocol sends statements as text. Providers with real
server-side parameters should send those instead.

| Function | Returns | Description |
|----------|---------|-------------|
| `Sql_QuoteString(text)` | string | `'text'` with every `'` doubled |
| `Sql_Literal(value)` | `[text, error]` | `NULL`, `42`, `1.25`, `TRUE`/`FALSE` or a quoted string. Floats use up to 15 decimals |
| `Sql_Bind(sql, params)` | `[text, error]` | Replaces each `?` with the literal of the matching parameter. `?` inside `'...'`, `"..."` and after `--` is left alone. The number of placeholders and parameters must match |

## ArrayRowCursor

`new ArrayRowCursor(columns, rows)` is an `IRowCursor` over rows already in memory
(`rows` is an array of arrays, one value per column). Providers that receive a whole
result at once can return one. Column names match case-insensitively; when two
columns share a name, the first one wins.

## Conformance

`DataConformance_Run(url, table = "dryad_conformance")` exercises a provider through
the contracts and returns an array of the rules it breaks (empty when it conforms).
It creates and drops `table`. See
[Testing a provider](../libraries/data-providers.md#7-test-it).

## The memory provider

| URL | Database |
|-----|----------|
| `memory:` | A new private database |
| `memory:<name>` | The database `<name>`, shared by every session of the process that opens it |

`MemoryData_Drop(name)` forgets a named database; sessions that are already open
keep the old one. The classes `MemoryDataDriver`, `MemoryDataSession`,
`MemoryDataTransaction` and `MemoryDatabase` are exported for tests and for
providers that want to build on them.

The memory provider has no isolation between sessions. `rollback()` restores the
whole database as it was at `begin()`, including changes other sessions made
meanwhile, so use one writer per database. Each statement is atomic on its own: a
failing `INSERT`, `UPDATE` or `DELETE` changes nothing.

### SQL dialect

One statement per call, with an optional trailing `;`. Keywords and names are
case-insensitive. Names can be written `"quoted"`, and `--` starts a comment.

```text
CREATE TABLE [IF NOT EXISTS] t (column TYPE [PRIMARY KEY] [NOT NULL], ...)
DROP TABLE [IF EXISTS] t
INSERT INTO t [(column, ...)] VALUES (expr, ...)[, (expr, ...)]...
SELECT * | COUNT(*) [AS name] | expr [AS name], ...
    [FROM t] [WHERE expr] [ORDER BY expr [ASC|DESC], ...] [LIMIT expr [OFFSET expr]]
UPDATE t SET column = expr, ... [WHERE expr]
DELETE FROM t [WHERE expr]
```

| Type | Accepts | Synonyms |
|------|---------|----------|
| `INTEGER` | integers | `INT`, `BIGINT` |
| `REAL` | floats; integers are stored as floats | `FLOAT`, `DOUBLE` |
| `TEXT` | strings | `VARCHAR`, `VARCHAR(n)` (length not enforced), `STRING` |
| `BOOLEAN` | `TRUE` / `FALSE` | `BOOL` |

- Values are never converted between types: `'1'` is not an `INTEGER`, and comparing
  a string with a number is an error, not `false`.
- `PRIMARY KEY` (at most one per table, `INTEGER` or `TEXT`) is unique and not null.
  Columns left out of an `INSERT` are `NULL`.
- Expressions: literals (`42`, `1.5`, `'text'` with `''` for a quote, `TRUE`, `FALSE`,
  `NULL`), `?`, column names, `( )`, unary `-`, `* /`, `+ -`,
  `= <> != < <= > >=`, `IS [NOT] NULL`, `NOT`, `AND`, `OR`. Integer division
  truncates, and dividing by zero is an error.
- `NULL` behaves as in SQL: arithmetic and comparisons with `NULL` give `NULL`,
  `AND` / `OR` use three-valued logic, and `WHERE` keeps only rows where the
  condition is `TRUE`.
- `SELECT` without `FROM` evaluates its list once (`SELECT ? + 1`). `COUNT(*)` must be
  the whole select list. `ORDER BY` can use select-list names (`ORDER BY total`),
  sorts `NULL` first (last with `DESC`) and is stable. `LIMIT` and `OFFSET` take
  non-negative integers, literal or `?`.
- Computed columns are named after their source text (`SELECT price*2` gives the
  column `price*2`) unless they have an `AS` name.
- Syntax errors give the position: `SQL error at position 8: expected FROM, found
  'items'`. An expression may nest 20 levels of parentheses, `NOT` or `-`, and an
  expression tree may be at most 48 levels deep. Past that, the result is an error,
  not a crash.

Parsed statements are cached by SQL text (up to 256), so repeating a statement with
different parameters does not parse it again.
