# nuni/postgres

Uses [PostgreSQL](https://www.postgresql.org) from [nuni](https://github.com/nuni-lang/nuni). It is written in nuni alone, without C.

```sh
nuni add github.com/nuni-lang/postgres
```

```nuni
module Main exposing (main)

import Console
import Env
import Postgres exposing (Database)
import Task exposing (Task)


type alias Link =
    { code : String, url : String, note : Maybe String }


main : Task String ()
main =
    do
        config <-
            Env.get "DATABASE_URL"
                |> Result.fromMaybe "DATABASE_URL is not set"
                |> Result.andThen Postgres.config
                |> Task.fromResult
        Postgres.withDatabase config Postgres.errorToString <|
            \database ->
                do
                    links <- list 5 database |> Task.mapError Postgres.errorToString
                    Task.forEach (\link -> Console.print link.url) links


list : Int -> Database -> Task Postgres.Error (List Link)
list owner =
    Postgres.query "select code, url, note from links where owner = :owner" { owner = owner }
```

- **Values and rows are records.** The fields of `{ owner = owner }` are the `:names` in the statement, and a row is what the type says.
- **`Postgres.stream`** reads results of any size in little memory.
- **`Postgres.transaction`** does all or nothing, also in each other, and `Postgres.migrate` brings the tables up to date.
- **`Postgres.listen`** is a stream of the notifications of a channel. All who listen share one connection.
  **`Postgres.watch`** gives what a query finds, now and again after notifications: for a page that stays right.
- **Connections are shared** by all tasks on all cores, checked, and replaced when they break. The server is told to stop a statement
  whose task is cancelled; one that had just ended took effect all the same.
- **TLS is the default** over a network, and the certificate is always checked. In a network of your own, as in Docker, add `?sslmode=disable` to
  the address.

All of it: `nuni doc Postgres`.

## Tests

`nuni test` runs those that need no server. The others run on a database that they may change:

```sh
POSTGRES_TEST_URL=postgres://app:secret@localhost/test nuni test
```

## Status

It works with PostgreSQL 15 to 19. nuni is an alpha version, so both the language and this package may change.

It is under the [MIT licence](LICENSE-MIT) or the [Apache License 2.0](LICENSE-APACHE), as you like.
