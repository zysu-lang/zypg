# zypg

A PostgreSQL driver for [zysu](https://github.com/zysu-lang/zysu), written in zysu from the
protocol up, without a C library.

It is an experimental, personal project, made for fun and entirely vibecoded: AI models
wrote the code, and one person directed the work.

> **zypg is not ready for production.** Its interface changes between versions, and its
> network and sign-in code has not had a security audit.

```elixir
from zypg import { Zypg }
from std.codec import { Decode }

mod User do
  pub struct
    id: Int,
    name: String,
    age: Int?
  derive Decode
end

mod Main do
  pub fn main(args: [String]) :: :ok do
    let settings = %Zypg.Settings{host: "localhost", user: "ana", password: "secret", database: "shop", tls: :off}
    let found = with {:ok, db} <- Zypg.connect(settings) do
      let users = Zypg.query(db, User, "select id, name, age from users where age >= $1 order by id", 18)

      Zypg.close(db)
      users
    end

    case found do
      {:ok, users} -> List.each(users, fn user -> print("#{user.id} #{user.name}") end)
      {:error, why} -> print(Zypg.show(why))
    end
  end
end
```

It reads this table:

```sql
create table users (id int primary key, name text not null, age int);
insert into users values (1, 'Ana', 31), (2, 'Bia', 12);
```

With these rows it prints `1 Ana`. `tls: :off` is only for a server on the same machine:
without it the connection uses TLS, and the certificate must be valid for `host`.

## Install

It needs zysu 0.5.5 or newer, and a server that signs in with SCRAM-SHA-256. In the folder
of your project:

    zysu add zypg

## What it does

- **Typed rows.** A row becomes a record by the names of its columns. Dates, times, UUID,
  exact decimals, arrays and JSON have types of their own.
- **Values never mix with SQL.** They go apart, as `$1` or as the fields of a record with
  `@Zypg.query`. The compiler refuses a query text with a value inside. For SQL built at run
  time there is `Zypg.unchecked_sql`, which checks nothing.
- **Transactions that say how they end.** The function gives `{:commit, value}` or
  `{:rollback, why}`, and nothing else compiles. If the process dies, the server undoes it.
- **Pools**, `Zypg.pool(settings, connections: 10)`, used in the same way as one connection.
- **Many questions in one trip** with `Trip`, and many rows with `Zypg.copy_rows` and
  `Zypg.query_fold`.
- **Checks at start.** `Declared.check` compares the questions of a program with the tables of
  the database, and runs none.
- **Notifications** with `Zypg.listen`.
- **Time limits** for each question. The server is asked to stop when the time is over, or when
  the process that waits dies.
- **Traces** of each question with [otel](https://github.com/zysu-lang/otel), without the values.

## Transactions

```elixir
fn paid(db: Zypg, id: Int, cents: Int) :: Zypg.Outcome(Int, :no_money | Zypg.Failure) do
  Zypg.transaction(db, fn tx ->
    case Zypg.query_one(tx, Int, "update accounts set cents = cents - $2 where id = $1 returning cents", {id, cents}) do
      {:ok, left} when left < 0 -> {:rollback, :no_money}
      {:ok, left} -> {:commit, left}
      {:error, why} -> {:rollback, why}
    end
  end)
end
```

Inside it, ask with `tx` and not with `db`.

`{:error, :maybe_done}` means that the connection fell after the commit was sent: nobody knows
if it was kept. Look for what the transaction writes before you run it again. Outside a
transaction, `:gone`, `:timeout` and `{:network, _}` leave the same doubt about a command.

## Security

- **TLS is on by default**, and always checks the certificate. There is no "TLS if the server
  has it". For an authority of your own use `tls: {:authority, pem}`.
- **Only SCRAM-SHA-256 is accepted.** MD5, clear text and `trust` are refused. With TLS the
  password is also tied to the certificate, when its signature allows it. Peer authentication
  works on a Unix socket.
- **`Zypg.show(why)` leaves out the detail of the server**, which may hold the data of a row.

## PgBouncer

It works with `pool_mode = session`. With `pool_mode = transaction`, set `statements: 0` if
`max_prepared_statements` is 0. In that mode `listen` gives no error and never hears
anything, and what a session keeps, such as `SET`, leaks to others: use `SET LOCAL`.

## What it is not

- **Complete.** It does not run on Linux without glibc, does not prepare passwords with
  SASLprep, and has no logical replication.
- **An ORM or a migration tool.** You write the SQL.
- **A supported product.**

[`GUIDE.md`](GUIDE.md) has every setting, function and error, with examples.
[`examples/adults`](examples/adults) declares its question as a record.

## License

Apache 2.0, in [LICENSE](LICENSE).
