# Writing a data provider

A data provider connects Dryad's data contracts to a database. Dryad does not ship
MySQL, PostgreSQL or Redis clients. It ships the contracts (`@std/data`), a
reference provider (`memory`) and the building blocks to write the rest in Dryad.
Every provider is a package, and applications use all of them the same way:

```text
application code            Data_Open, Data_Query, Data_Transaction ...
        |
@std/data                    registry, helpers, IDataDriver / IDataSession / IRowCursor / IDataTransaction
        |
your provider package        @acme/data-postgres: implements the four contracts
        |
transport                    @std/net (TcpClient, TlsStream), @std/io, or a native module
        |
the database server
```

An application switches databases by changing the URL it opens, and it does not
have to change its code. This guide covers what a provider must do, how to build
one step by step, and how to check that it behaves like every other provider.

Contents:

1. The contracts
2. Rules every provider follows
3. Package layout
4. The driver
5. The session
6. Cursors and transactions
7. Test it
8. A complete provider you can run
9. Skeleton of a network provider
10. Checklist

## 1. The contracts

All four are in `@std/data/contracts.dryad` (reference:
[@std/data](../stdlib/data.md#contracts)).

| Contract | You implement | Called by |
|----------|---------------|-----------|
| `IDataDriver` | `name` (a read-only property), `open(target)` | `Data_Open("<name>:<target>")` |
| `IDataSession` | `execute`, `query`, `begin`, `dispose` | the application, and the `Data_*` helpers |
| `IRowCursor` | `columns`, `next`, `get`, `dispose` | the application, `Data_Query`, `Data_ReadAll` |
| `IDataTransaction` | `commit`, `rollback`, `dispose` | the application, `Data_Transaction` |

Declare them with `implements`. The class declaration fails if a member is missing,
and `Data_Open` refuses a session that is not an `IDataSession`:

```dryad
import { IDataDriver, IDataSession, IRowCursor, IDataTransaction } from "@std/data";

class PgDriver implements IDataDriver { /* ... */ }
```

## 2. Rules every provider follows

These rules make providers interchangeable. `DataConformance_Run` checks most of
them (see section 7).

**Return shapes**

| Call | Success | Failure |
|------|---------|---------|
| `driver.open(target)` | `[session, null]` | `[null, "message"]` |
| `session.execute(sql, params)` | `[affectedRows, null]` | `[0, "message"]` |
| `session.query(sql, params)` | `[cursor, null]` | `[null, "message"]` |
| `session.begin()` | `[transaction, null]` | `[null, "message"]` |
| `cursor.next()` | `true` / `false` | `"message"` |
| `transaction.commit()` / `rollback()` | `null` | `"message"` |

**Never throw.** Errors are strings, built with the factories in
`@std/core/exceptions` (`NetworkException`, `InvalidOperationException`...) or
copied from the server's message. Return the server's own text when you have it.
Application code shows it to people.

**Values.** Only `null`, integers, floats, strings and booleans cross the
contracts. Map the database's types onto them, and document the mapping:

| Database type | Dryad value |
|---------------|-------------|
| integers (`INT`, `BIGINT`...) | integer (64-bit) |
| `FLOAT`, `DOUBLE`, `REAL` | float |
| `DECIMAL` / `NUMERIC` | string (exact text; floats would round) |
| text types | string (UTF-8) |
| boolean | boolean |
| dates and times | string in ISO 8601 (`2026-11-28T10:00:00Z`) |
| `NULL` | `null` |

**Parameters** are written `?` and bound in order. A parameter is always a value,
never SQL. If the server speaks a parameterized protocol (PostgreSQL extended query,
MySQL prepared statements), send the parameters separately and rewrite `?` into the
server's placeholder (`$1`, `$2`...) when needed. If it only accepts text, use
`Sql_Bind(sql, params)`, which quotes each value. Never concatenate parameters
yourself. Reject parameter kinds you cannot send (arrays, objects) with an error.

**Statements.** `execute` is for statements without rows and `query` is for
statements with rows. Return an error when they are mixed up, rather than guessing.
`execute` returns the number of rows the server reports as affected (0 for DDL).

**Resources.** `dispose()` closes the connection, the cursor or the transaction, and
calling it twice is harmless. Every call on a disposed session returns
`ObjectDisposedException(...)`. Disposing a session rolls back its open transaction.

**Transactions.** `begin()` while a transaction is open on the same session returns
an error (unless your database supports nesting and you document it). After
`commit()` or `rollback()`, both return an error. `dispose()` on an open transaction
rolls it back.

**Cursors.** They move forward only. `get` before the first `next()`, after the end,
or for an unknown column returns `null`. Column names match case-insensitively, and
`get(i)` takes a zero-based index. After `next()` returns `false`, it keeps
returning `false`.

## 3. Package layout

A provider is an ordinary package ([Packages & dryad.toml](packages.md)):

```text
@acme/data-postgres/
├── dryad.toml
└── src/
    ├── postgres.dryad      barrel: exports the driver and registers it
    ├── driver.dryad        PgDriver (IDataDriver)
    ├── session.dryad       PgSession (IDataSession)
    ├── cursor.dryad        PgCursor (IRowCursor), or use ArrayRowCursor
    ├── transaction.dryad   PgTransaction (IDataTransaction)
    ├── protocol.dryad      the wire protocol: messages, encoding (internal)
    └── tests/
        └── postgres_test.dryad
```

```toml
name = "@acme/data-postgres"
version = "0.1.0"
entry = "src/postgres.dryad"
```

The barrel registers the driver once. Applications import any name from it
(Dryad has no bare `import "module";`), and the import runs the registration:

```dryad
// src/postgres.dryad
import { Data_RegisterDriver } from "@std/data";
import { PgDriver } from "./driver";

Data_RegisterDriver(new PgDriver());
```

```dryad
// application
import { PgDriver } from "@acme/data-postgres";   // registers "postgres"
import { Data_Open } from "@std/data";

let db = Data_Open("postgres://app@localhost:5432/shop")[0];
```

Name the driver after the URL scheme people expect (`postgres`, `mysql`, `sqlite`,
`redis`). Registering a name that is already taken replaces the earlier driver.
This lets an application swap in a test double.

## 4. The driver

The driver gets everything after `<name>:` in the URL, unchanged, and turns it into
a session. Decide the target format, document it, and validate it with clear
errors:

```dryad
class PgDriver implements IDataDriver {
    name: string {
        get {
            return "postgres";
        }
    }

    // target: //user[:password]@host[:port]/database[?sslmode=require]
    open(target) {
        let parsed = _Pg_ParseTarget(target);
        if (parsed[1] != null) {
            return [null, parsed[1]];
        }
        let session = new PgSession(parsed[0]);
        let err = session._connect();
        if (err != null) {
            return [null, err];
        }
        return [session, null];
    }
}
```

Do not put secrets in code or in examples. Read them from the environment or from
configuration at the application level, and let the application build the URL.

## 5. The session

A session owns the connection. `execute` and `query` share most of the work: check
the state, check the parameters, send the statement and read the reply.

```dryad
class PgSession implements IDataSession {
    constructor(config) {
        this._config = config;
        this._stream = null;
        this._transaction = null;
    }

    execute(sql, params = []) {
        let reply = this._run(sql, params);
        if (reply[1] != null) {
            return [0, reply[1]];
        }
        if (reply[0].hasRows) {
            return [0, InvalidOperationException("execute() does not return rows; use query()")];
        }
        return [reply[0].affected, null];
    }

    query(sql, params = []) {
        let reply = this._run(sql, params);
        if (reply[1] != null) {
            return [null, reply[1]];
        }
        return [new ArrayRowCursor(reply[0].columns, reply[0].rows), null];
    }

    begin() {
        if (this._stream == null) {
            return [null, ObjectDisposedException("PgSession")];
        }
        if (this._transaction != null) {
            return [null, InvalidOperationException("A transaction is already active on this session")];
        }
        let started = this._run("BEGIN", []);
        if (started[1] != null) {
            return [null, started[1]];
        }
        this._transaction = new PgTransaction(this);
        return [this._transaction, null];
    }

    dispose() {
        if (this._stream == null) {
            return null;
        }
        if (this._transaction != null) {
            this._transaction.rollback();
        }
        this._stream.dispose();
        this._stream = null;
        return null;
    }
}
```

`_run` is where the provider-specific work lives: encoding the statement and the
parameters, writing them to the stream, and decoding the reply into columns, rows
and an affected count, or the server's error. Keep the protocol code in its own
module, split by topic (messages, value encoding, authentication), so that it can
be tested without a server.

## 6. Cursors and transactions

**Cursors.** If the protocol delivers the whole result before you return (most
simple protocols do), build an `ArrayRowCursor(columns, rows)` and you are done. If
results can be large, write a streaming cursor. It reads the next row from the
connection in `next()`, returns the protocol error as a string, and in `dispose()`
drains or cancels the rest of the result so the connection can be used again.

**Transactions.** Most databases use statements (`BEGIN`, `COMMIT`, `ROLLBACK`).
The transaction object sends them through its session and then tells the session
it has ended:

```dryad
class PgTransaction implements IDataTransaction {
    constructor(session) {
        this._session = session;
    }

    _end(statement) {
        if (this._session == null) {
            return InvalidOperationException("The transaction has already ended");
        }
        let session = this._session;
        this._session = null;
        session._transaction = null;
        return session._run(statement, [])[1];
    }

    commit() {
        return this._end("COMMIT");
    }

    rollback() {
        return this._end("ROLLBACK");
    }

    dispose() {
        if (this._session != null) {
            this.rollback();
        }
        return null;
    }
}
```

## 7. Test it

Run the conformance check against a scratch database in your package's tests. It
uses only portable SQL: `CREATE TABLE` with `INTEGER` and `TEXT`, `INSERT` with `?`,
`SELECT ... ORDER BY`, `DELETE` and `DROP TABLE`. It returns the rules your provider
breaks:

```dryad
// @auto-test
import { PgDriver } from "@acme/data-postgres";
import { DataConformance_Run } from "@std/data";

function test_conformance() {
    let failures = DataConformance_Run("postgres://test@localhost/scratch");
    if (__runtime_array_length(failures) != 0) {
        return failures[0];
    }
    return true;
}
```

Examples of what it reports:

- `rows read back as '...', expected '1=one;2=it's two;3=NULL;'` when values or `NULL`
  do not round-trip;
- `a parameter must be bound as a value, not spliced into the SQL`;
- `rollback() must undo the changes made in the transaction`;
- `invalid SQL must return [null, error string]` when an error is thrown or lost.

Then test what is specific to your provider:

- the type mapping, including the edges: 64-bit integers, `NULL` in every type,
  non-ASCII text, empty strings, and the error for an unsupported parameter;
- URL parsing, with good and bad targets;
- server errors coming back as strings, including a lost connection;
- the protocol module on its own, with recorded server replies (no server needed).

Run the server-backed tests against a real database in CI (for example a container
started by the CI job), with credentials in environment variables, never in the
repository.

## 8. A complete provider you can run

This provider adds query logging to any other provider: it opens the real session
through `Data_Open` and records every statement. It implements all four contracts
and runs as written. It is also a useful pattern: tracing, metrics, retries and
read-only guards can all be written this way.

```dryad
import {
    IDataDriver, IDataSession, IDataTransaction,
    Data_Open, Data_RegisterDriver, Data_Execute, Data_Scalar, DataConformance_Run
} from "@std/data";
import { ObjectDisposedException } from "@std/core/exceptions";

// "logged:<url>" opens <url> and logs each statement to `log`.
class LoggedDriver implements IDataDriver {
    constructor() {
        this.log = [];
    }

    name: string {
        get {
            return "logged";
        }
    }

    open(target) {
        let inner = Data_Open(target);
        if (inner[1] != null) {
            return inner;
        }
        return [new LoggedSession(inner[0], this.log), null];
    }
}

class LoggedSession implements IDataSession {
    constructor(inner, log) {
        this._inner = inner;
        this._log = log;
    }

    execute(sql, params = []) {
        if (this._inner == null) {
            return [0, ObjectDisposedException("LoggedSession")];
        }
        __runtime_array_push(this._log, "execute: " + sql);
        return this._inner.execute(sql, params);
    }

    query(sql, params = []) {
        if (this._inner == null) {
            return [null, ObjectDisposedException("LoggedSession")];
        }
        __runtime_array_push(this._log, "query: " + sql);
        return this._inner.query(sql, params);
    }

    begin() {
        if (this._inner == null) {
            return [null, ObjectDisposedException("LoggedSession")];
        }
        let started = this._inner.begin();
        if (started[1] != null) {
            return started;
        }
        __runtime_array_push(this._log, "begin");
        return [new LoggedTransaction(started[0], this._log), null];
    }

    dispose() {
        if (this._inner != null) {
            this._inner.dispose();
            this._inner = null;
        }
        return null;
    }
}

class LoggedTransaction implements IDataTransaction {
    constructor(inner, log) {
        this._inner = inner;
        this._log = log;
    }

    commit() {
        __runtime_array_push(this._log, "commit");
        return this._inner.commit();
    }

    rollback() {
        __runtime_array_push(this._log, "rollback");
        return this._inner.rollback();
    }

    dispose() {
        return this._inner.dispose();
    }
}

let driver = new LoggedDriver();
Data_RegisterDriver(driver);

let db = Data_Open("logged:memory:demo")[0];
Data_Execute(db, "CREATE TABLE notes (id INTEGER PRIMARY KEY, body TEXT)");
Data_Execute(db, "INSERT INTO notes VALUES (?, ?)", [1, "hello"]);
print(Data_Scalar(db, "SELECT body FROM notes WHERE id = ?", [1])[0]);   // hello
print(driver.log[1]);           // execute: INSERT INTO notes VALUES (?, ?)

// The wrapper keeps every rule the memory provider keeps.
print(__runtime_array_length(DataConformance_Run("logged:memory:")));   // 0
```

## 9. Skeleton of a network provider

A complete network provider written this way is `@dryad/data-postgres`, a
PostgreSQL client in pure Dryad. It covers the wire protocol, SCRAM-SHA-256,
exact float encoding, and both unit and server tests. Read it alongside this
section.

A real client speaks the database's wire protocol over `@std/net`. The outline below
shows where each piece goes. The `_Pg_*` functions are the ones you write; they are
not part of the stdlib.

```dryad
import { TcpClient_Connect } from "@std/net/tcp_client";
import { TlsStream_Connect } from "@std/net/tls_stream";
import { NetworkException } from "@std/core/exceptions";

// In PgSession:
_connect() {
    let client = TcpClient_Connect(this._config.host, this._config.port);
    if (client._lastError != null) {
        return NetworkException("Cannot reach " + this._config.host + ": " + client._lastError);
    }
    this._stream = client.getStream();
    // Upgrade with TlsStream_Connect(...) when the target asks for TLS.
    // Then: startup message, authentication (_Pg_Authenticate),
    // and wait until the server is ready for queries.
    return _Pg_Startup(this._stream, this._config);
}

_run(sql, params) {
    if (this._stream == null) {
        return [null, ObjectDisposedException("PgSession")];
    }
    // 1. Validate params: only null/integer/float/string/boolean.
    // 2. Encode: Parse + Bind (parameters as values) + Execute + Sync.
    // 3. Write the bytes; a short write is a NetworkException.
    // 4. Read messages until ReadyForQuery: RowDescription gives the columns,
    //    DataRow the rows (decode text to Dryad values per column type),
    //    CommandComplete the affected count, ErrorResponse the error text.
    return _Pg_Exchange(this._stream, sql, params);
}
```

Write the protocol in Dryad on top of `@std/net` and `@std/buffers`. Some
algorithms are impractical in pure Dryad, for example a hash for authentication
that the stdlib does not offer yet. For those, a package can ship a native module
(see [Library overview](overview.md)). Keep that native surface as small as
possible, and keep the provider logic in Dryad.

## 10. Checklist

- [ ] The driver, session, cursor and transaction declare `implements` for their
      contract.
- [ ] Every call returns the shapes in section 2, and nothing throws.
- [ ] Parameters are bound as values; unsupported kinds return an error.
- [ ] The type mapping is documented in the package README.
- [ ] `dispose()` can be called twice; calls after it return `ObjectDisposedException`.
- [ ] Disposing a session rolls back its open transaction.
- [ ] `DataConformance_Run` returns `[]` against a real server in CI.
- [ ] Credentials come from the environment, never from the repository.
- [ ] The barrel registers the driver with `Data_RegisterDriver`.
