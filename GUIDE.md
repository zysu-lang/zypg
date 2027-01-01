# Guide to zypg

Each example is a function or a module of a program with these imports:

```elixir
from zypg import { Declared, Trip, Zypg }
from otel import { Span }
from std.text import { Uuid }
from std.time import { Interval, Timestamptz }
from std.numbers import { Decimal }
from std.codec import { Decode, Encode }
```

They use these tables:

```sql
create table users (id int primary key, name text not null, age int, email text unique);
create table orders (id int primary key, user_id int not null references users, cents int not null);
create table accounts (id int primary key, cents int not null);
create table sales (id uuid primary key, at timestamptz not null, price numeric not null);
create table places (id int primary key, address jsonb not null);
```

- [Connect](#connect)
- [Ask](#ask)
- [Transactions](#transactions)
- [Pools](#pools)
- [Many questions in one trip](#many-questions-in-one-trip)
- [Many rows](#many-rows)
- [Types](#types)
- [Errors](#errors)
- [Time limits](#time-limits)
- [Check the questions at start](#check-the-questions-at-start)
- [Notifications](#notifications)
- [Traces](#traces)
- [PgBouncer](#pgbouncer)

## Connect

```elixir
pub fn connected(password: String) :: Result(Zypg, Zypg.Failure) do
  Zypg.connect(%Zypg.Settings{host: "db.example.com", user: "ana", password: password, database: "shop"})
end
```

`Zypg.close(db)` ends the connection. It also ends when the process that opened it fails.

The fields of `Zypg.Settings`. The first four are required.

| Field | Default | |
|---|---|---|
| `host` | | a name, an address, or the folder of a Unix socket, as `/var/run/postgresql` |
| `user`, `database` | | |
| `password` | | `""` is only for peer authentication on a Unix socket |
| `port` | 5432 | |
| `tls` | `:verified` | see below |
| `others` | none | more servers, tried in order: `[%Zypg.Host{name: "db2.example.com"}]` |
| `needs` | `:anything` | `:writes` accepts only a server that takes writes, and passes by its replicas |
| `connect_ms` | 5000 | from the start until the connection is ready, for all the servers together |
| `answer_ms` | 15000 | for each question. 0 is no limit |
| `answer_bytes` | 256 MiB | for the rows of one answer |
| `statements` | 100 | how many questions the server keeps prepared for each connection. 0 keeps none |
| `listen_ms` | 30000 | how often an idle listener checks that the server is there. 0 is never |

| `tls:` | |
|---|---|
| `:verified` | the certificate must be of `host`, and from an authority of the system |
| `{:authority, pem}` | the same, from this authority. `pem` is the text of its file |
| `:off` | no TLS. Only for a server on the same machine |

A Unix socket has no TLS. Use a folder where only the server can write: anyone can put a socket
in `/tmp`. The server must ask for the password with SCRAM-SHA-256. A password that is not ASCII
must be given exactly as the server stores it.

### From an address

```elixir
pub fn from_address(address: String) :: Result(Zypg, Zypg.Failure) do
  with {:ok, settings} <- Zypg.settings(address) do
    Zypg.connect(%Zypg.Settings{settings | answer_ms: 5000})
  end
end
```

The address looks like `postgres://ana:secret@db.example.com:5432/shop?sslmode=verify-full`.

- Write signs such as `@`, `:`, `/`, `?`, `#` and `%` in the password with their number: `%40` is
  `@`. No error shows any part of the address.
- `sslmode` is `verify-full`, the default, or `disable`. The other modes of libpq are refused,
  because they let somebody in the middle read everything.
- `sslrootcert=FILE` gives an authority, `connect_timeout` is in seconds, and
  `target_session_attrs` is `any` or `read-write`. Any other setting is an error.
- Several servers go with commas: `@db1,db2:5433/shop`.

## Ask

| | Gives |
|---|---|
| `Zypg.query(db, User, ...)` | all the rows, `[User]` |
| `Zypg.query_one(db, User, ...)` | the only row. Otherwise `:no_row` or `:many_rows` |
| `Zypg.query_optional(db, User, ...)` | the only row, or nil |
| `Zypg.execute(db, ...)` | how many rows changed |

A question is a text with `$1`, `$2` and its values. The values are a tuple, a list, one value
alone, or `{}` for none:

```elixir
mod User do
  pub struct
    id: Int,
    name: String,
    age: Int?
  derive Decode
end

pub fn added(db: Zypg, id: Int, name: String, age: Int) :: Result(Int, Zypg.Failure) do
  Zypg.execute(db, "insert into users (id, name, age) values ($1, $2, $3)", {id, name, age})
end

pub fn everybody(db: Zypg) :: Result([User], Zypg.Failure) do
  Zypg.query(db, User, "select id, name, age from users order by id", {})
end

pub fn count(db: Zypg) :: Result(Int, Zypg.Failure) do
  Zypg.query_one(db, Int, "select count(*) from users", {})
end
```

The text must be written whole in the program. The compiler refuses one with a value inside, as
`"... where name = '#{name}'"`.

A question that the program uses often can be a record. Each `:name` is a field, and the compiler
refuses a name without a field and a field that is not used:

```elixir
mod Adults do
  @Zypg.query("select id, name, age from users where age >= :age and name like :name order by id")
  pub struct
    age: Int,
    name: String
  derive Encode
end

pub fn adults(db: Zypg) :: Result([User], Zypg.Failure) do
  Zypg.query(db, User, %Adults{age: 18, name: "%"})
end
```

For SQL that is built at run time, as an order that a person chose:

```elixir
pub fn ordered(db: Zypg, by_age: Bool) :: Result([User], Zypg.Failure) do
  let column = if (by_age), do: "age", else: "name"

  Zypg.query(db, User, Zypg.unchecked_sql("select id, name, age from users where id > $1 order by #{column}"), 0)
end
```

**Nothing checks that text.** Whoever writes a part of it can do anything in the database.

How a row is read:

- Fields are matched to columns by name, in any order. Columns without a field are ignored.
- `@Zypg.column("e_mail")` before a field gives the name of its column.
- A field without a column is an error, unless it has a default. A `T?` is for NULL, and not for
  a missing column.
- With only one column the type can be a plain one, as `Int` or `String?`.

Many processes may use one connection. Their questions run in order. To run two at the same time
use a pool.

## Transactions

```elixir
pub fn paid(db: Zypg, id: Int, cents: Int) :: Zypg.Outcome(Int, :no_money | Zypg.Failure) do
  Zypg.transaction(db, fn tx -> taken(tx, id, cents) end)
end

pub fn taken(tx: Zypg, id: Int, cents: Int) :: {:commit, Int} | {:rollback, :no_money | Zypg.Failure} do
  case Zypg.query_one(tx, Int, "update accounts set cents = cents - $2 where id = $1 returning cents", {id, cents}) do
    {:ok, left} when left < 0 -> {:rollback, :no_money}
    {:ok, left} -> {:commit, left}
    {:error, why} -> {:rollback, why}
  end
end
```

| The function gives | `Zypg.transaction` gives |
|---|---|
| `{:commit, value}` | `{:ok, value}`, after the server kept it |
| `{:commit, value}`, but the server did not keep it | `{:error, why}` |
| `{:rollback, why}` | `{:rollback, why}`. Nothing is kept |

- Ask with `tx`. What is asked with `db` is not in the transaction.
- When the server refuses a question, the whole transaction is broken, and `{:commit, value}`
  gives the error that broke it. A `:no_row` breaks nothing.
- `isolation:` is `:read_committed`, `:repeatable_read` or `:serializable`.
- `tries: 3` runs the function again, from the start, when another transaction made the server undo
  it. What it does outside the database is done again too.
- `Zypg.transaction(tx, ...)` inside another one is a part that can be undone alone. `tries:` has
  no effect there.
- If the process that began it ends, the transaction is undone.

`{:error, :maybe_done}` means that the connection fell, or the time ended, after the commit was
sent. **Nobody knows if it was kept.** Look for what it writes before you run it again. Every other
error means that nothing was kept.

`Zypg.begin(db)`, `Zypg.commit(tx)` and `Zypg.rollback(tx)` do the same by hand:

```elixir
pub fn by_hand(db: Zypg, id: Int) :: :ok | {:error, Zypg.Failure} do
  with {:ok, tx} <- Zypg.begin(db) do
    case Zypg.execute(tx, "update accounts set cents = 0 where id = $1", id) do
      {:ok, _} ->
        Zypg.commit(tx)

      {:error, why} ->
        let _ = Zypg.rollback(tx)

        {:error, why}
    end
  end
end
```

## Pools

```elixir
pub fn pooled(settings: Zypg.Settings) :: Result(Zypg, Zypg.Failure) do
  Zypg.pool(settings, connections: 10, wait_ms: 2000)
end
```

A pool has the type `Zypg` too, so every function here takes one. A question uses a free
connection, and a transaction keeps one until it ends. When all are busy the caller waits up to
`wait_ms`, 5000 by default, and then gets `:pool_full`.

- The first connection opens at once, so wrong settings fail there. The others open when needed.
- When a process dies, its question is stopped and its transaction undone before the connection
  is used again.
- A connection that falls is replaced. A question that was running gets an error, and is not sent
  again, because the server may have done it.
- `Zypg.close(pool)` closes all the connections. Callers that wait get `:gone`.
- Inside a transaction ask with `tx`. A question to the pool there needs a second connection, and
  if every process does that, all of them wait.
- What `SET` changes stays in the connection for the next caller. Use `SET LOCAL` in a transaction.

## Many questions in one trip

With `Trip` the caller waits once for many questions. They run in order.

```elixir
pub fn page(db: Zypg, id: Int) :: Result({User, [Int]}, Zypg.Failure) do
  case Trip.together(
    db,
    {
      Trip.query_one(User, "select id, name, age from users where id = $1", id),
      Trip.query(Int, "select cents from orders where user_id = $1 order by id", id)
    }
  ) do
    {:ok, answers} -> {:ok, answers}
    {:stopped, _, why} -> {:error, why}
    {:unread, _, why} -> {:error, why}
    {:error, why} -> {:error, why}
  end
end
```

`Trip.query`, `query_one`, `query_optional` and `execute` take what those of `Zypg` take, without
`db`. Put two to four of them in a tuple, or any number in a list when all give the same type.

| | `Trip.together` | `Trip.apart` |
|---|---|---|
| Outside a transaction | all are kept, or none | each one is kept or not, alone |
| After a failure | the rest are not done | the rest are done |
| Inside a transaction | a failure breaks the transaction | the same |
| Gives | one answer for all | a `Result` for each, in its place |

What `Trip.together` gives:

| | |
|---|---|
| `{:ok, answers}` | all were done |
| `{:stopped, 2, why}` | the second failed. Outside a transaction nothing is kept |
| `{:unread, 2, why}` | **all were done**, but the second answer is not what was asked for, as `:no_row` |
| `{:error, why}` | the trip failed. After `:gone`, `:timeout` or `{:network, _}` they may have been done |

For one text with many values:

```elixir
pub fn all_added(db: Zypg, orders: [{Int, Int, Int}]) :: Bool do
  case Trip.execute_many(db, "insert into orders (id, user_id, cents) values ($1, $2, $3)", orders) do
    {:ok, _} -> true
    _ -> false
  end
end
```

A text that the server does not know yet needs one more trip. A table must exist before the trip
that uses it. `COPY` cannot go in a trip.

## Many rows

```elixir
mod NewUser do
  pub struct
    id: Int,
    name: String
  derive Encode
end

pub fn copied(db: Zypg) :: Result(Int, Zypg.Failure) do
  Zypg.copy_rows(db, "users", [%NewUser{id: 101, name: "Eva"}, %NewUser{id: 102, name: "Rui"}])
end

pub fn summed(db: Zypg) :: Result(Int, Zypg.Failure) do
  Zypg.query_fold(db, Int, "select cents from orders", {}, 0, fn cents, sum -> sum + cents end)
end

pub fn exported(db: Zypg) :: Result(Int, Zypg.Failure) do
  Zypg.copy_fold(db, "copy users to stdout with (format csv)", 0, fn part, size -> size + Binary.size(part) end)
end
```

- `copy_rows` inserts all the records or none, and gives how many. Fields have the names of the
  columns. The table name is SQL: quote it if it needs quotes.
- `query_fold` gives the function one row at a time, with its last result, so memory does not grow
  with the rows. `rows: 50` changes how many are fetched at a time, 500 by default. Outside a
  transaction it uses one of its own, and a failure undoes it.
- `copy_fold` gives the output of a `COPY ... TO STDOUT` in parts that end where a row ends. During
  it the connection is busy: ask with another one inside the function.

## Types

| PostgreSQL | zysu |
|---|---|
| int2, int4, int8, oid | `Int`, or a smaller one |
| float4, float8 | `Float` |
| numeric | `Decimal`, always exact |
| bool | `Bool` |
| text, varchar, char, name | `String` |
| bytea | `Binary` |
| an enum | a union of atoms, as `:happy \| :sad` |
| NULL | nil, in a `T?` |
| an array | a list: `[Int]`, `[String?]`, `[[Int]]` |
| json, jsonb | `Zypg.Json(Address)`, or `String` |
| date, time, timestamp, timestamptz, interval | the types of `std.time` with the same names |
| uuid | `Uuid` |
| any other | `String`, as PostgreSQL writes it |

```elixir
mod Sale do
  pub struct
    id: Uuid,
    at: Timestamptz,
    price: Decimal
  derive Encode, Decode
end

pub fn sold(db: Zypg) :: Result([Sale], Zypg.Failure) do
  let sale = %Sale{id: Uuid.v7(), at: Timestamptz.now(), price: Decimal.from_int(12)}

  with {:ok, _} <- Zypg.copy_rows(db, "sales", [sale]) do
    Zypg.query(db, Sale, "select id, at, price from sales where at > $1", Timestamptz.add(sale.at, Interval.days(-7)))
  end
end
```

A value must have the type of its parameter. The server would silently drop what does not fit, as
the zone of a `timestamptz` that goes to a `timestamp`, so zypg refuses it. Two exceptions lose
nothing: an `Int` may go to a `numeric`, and a `Date` to a `timestamp`. A `String` goes to any
type, and the server reads it.

A list inside the values is an array:

```elixir
pub fn some(db: Zypg, ids: [Int]) :: Result([User], Zypg.Failure) do
  Zypg.query(db, User, "select id, name, age from users where id = any($1) order by id", [ids])
end
```

JSON is read as a type of the program, and sent as text:

```elixir
mod Address do
  pub struct
    city: String,
    zip: String? = nil
  derive Decode
end

pub fn moved(db: Zypg, id: Int, json: String) :: Result(String, Zypg.Failure) do
  with {:ok, found} <- Zypg.query_one(
    db,
    Zypg.Json(Address),
    "insert into places values ($1, $2) returning address",
    {id, json}
  ) do
    {:ok, found.value.city}
  end
end
```

## Errors

Every error is a value, a `Zypg.Failure`. `Zypg.show(why)` makes a sentence of it, without the
detail of the server, which may have the data of a row.

```elixir
pub fn named(db: Zypg, id: Int, email: String) :: Result(Int, :taken | :other) do
  case Zypg.execute(db, "update users set email = $2 where id = $1", {id, email}) do
    {:ok, count} -> {:ok, count}
    {:error, {:unique_violation, "users_email_key"}} -> {:error, :taken}
    {:error, _} -> {:error, :other}
  end
end
```

| Failure | |
|---|---|
| `{:unique_violation, name}`, `{:foreign_key_violation, name}`, `{:check_violation, name}`, `{:exclusion_violation, name}` | the name of the constraint |
| `{:not_null_violation, column}` | |
| `:serialization_failure`, `:deadlock_detected` | another transaction was in the way: run it again |
| `{:server, error}` | any other error of the server, a `Zypg.ServerError` with `code`, `message`, `detail`, `hint` and `position` |
| `{:parameter, text}` | a value or a question that was never sent |
| `{:row, error}` | a row that does not fit the type |
| `:no_row`, `:many_rows` | of `query_one` and `query_optional` |
| `:transaction_ended` | the transaction is over |
| `:pool_full` | no connection was free in time |
| `:answer_too_large` | more than `answer_bytes` |
| `:timeout`, `:gone`, `{:network, error}` | the answer did not come. **Outside a transaction the server may have done the command** |
| `:maybe_done` | of a commit: nobody knows if it was kept |
| `{:host, name}`, `{:hosts, texts}`, `:only_reads`, `{:tls, error}`, `{:sign_in, text}` | no connection could be made |
| `{:protocol, text}` | the server said something that is not of the protocol |

After an error in a question the connection is still good.

## Time limits

`within_ms:` in any question takes the place of `answer_ms`:

```elixir
pub fn slow(db: Zypg) :: Result(Int, Zypg.Failure) do
  Zypg.query_one(db, Int, "select count(*) from orders", {}, within_ms: 60000)
end
```

When the time is over the server is asked to stop, and the answer comes at most 100 ms later. If
the question ended just before, that is its real answer. Otherwise it is `:timeout`, and a command
may still have been done. The server is also asked to stop when the process that waits dies.

In `query_fold` and `copy_fold` the limit is for each part. In a `Trip` it is for all of it.

## Check the questions at start

`Declared.check` compares questions with the tables of the database, and runs none. Call it
before the program opens its port:

```elixir
mod Discount do
  @Zypg.query("update orders set cents = cents - :cents where id = :id")
  pub struct
    cents: Int,
    id: Int
  derive Encode
end

pub fn ready(db: Zypg) :: Bool do
  case Declared.check(db, [Declared.query(User, Adults), Declared.execute(Discount)]) do
    :ok ->
      true

    {:wrong, wrong} ->
      print(Declared.show(wrong))
      false

    {:error, why} ->
      print(Zypg.show(why))
      false
  end
end
```

`Declared.query(User, Adults)` is for `query`, `query_one`, `query_optional` and `query_fold`, and
`Declared.execute` for `execute`. Only the questions in the list are checked. What only a row can
show is not found, as a NULL in a field that is not a `T?`. Give it a connection or a pool, and
not a transaction.

## Notifications

```elixir
mod Hearing do
  pub type Message = {:orders, Zypg.Heard} | :stop

  pub fn start(db: Zypg) :: :ok receives Message do
    case Zypg.listen(db, "orders", self(), fn heard -> {:orders, heard} end) do
      :ok -> hearing()
      {:error, why} -> print(Zypg.show(why))
    end
  end

  fn hearing() :: :ok receives Message do
    receive do
      {:orders, {:notification, _, text}} ->
        print(text)
        hearing()

      {:orders, :lost} -> print("the connection is gone")
      :stop -> :ok
    end
  end
end

pub fn told(db: Zypg, text: String) :: Result(Int, Zypg.Failure) do
  Zypg.execute(db, "select pg_notify($1, $2)", {"orders", text})
end
```

`Zypg.listen` needs a connection of its own, from `Zypg.connect`, and not a pool or a transaction.
It goes on until the connection ends, and then gives `:lost`. PostgreSQL keeps nothing for a
listener that is away: after `:lost` connect and listen again, and look in the tables for what was
missed.

## Traces

With [otel](https://github.com/zysu-lang/otel), each question has a span under the one that you
give:

```elixir
pub fn traced(db: Zypg, span: Span) :: Result([User], Zypg.Failure) do
  everybody(Zypg.traced(db, span))
end
```

`Zypg.traced` gives the same connection, pool or transaction. Questions asked with `db` have no
span. The span has the text with its `$1`, and the code of an error, but never the values or the
message of the error. Nothing of `Zypg.unchecked_sql` is in it. The time includes the wait for a
connection of the pool.

## PgBouncer

| `pool_mode` | |
|---|---|
| `session` | everything works |
| `transaction`, `max_prepared_statements` above 0 | everything but the list below |
| `transaction`, `max_prepared_statements = 0` | the same, and only with `statements: 0` in the settings |
| `statement` | not supported |

With `pool_mode = transaction`:

- `Zypg.listen` says `:ok` and never hears anything. Listen on a direct connection.
- What a session keeps, as `SET`, a temporary table or `pg_advisory_lock`, goes to other clients.
  In a transaction use `SET LOCAL`, `ON COMMIT DROP` and `pg_advisory_xact_lock`.
- After a table changes, a question may fail with `0A000` until PgBouncer gets `RECONNECT;` in its
  console. `statements: 0` avoids it.
