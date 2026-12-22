# Accumulo Access Expressions for PostgreSQL

## Introduction

This project provides a PostgreSQL extension that allows to parse, evaluate and filter rows (Row-Level Security) with Accumulo access expressions to be used in PostgreSQL queries.  The extension is implemented as a Rust extension to PostgreSQL.

The development wouldn't have been possible without the excellent [pgrx project](https://github.com/pgcentralfoundation/pgrx).

## Supported PostgreSQL versions

A package is built, and the full test suite run, for every major below. The
list lives in [`versions.env`](versions.env).

| PostgreSQL | Cargo feature | Package                                  |
|------------|---------------|------------------------------------------|
| 15.19      | `pg15`        | `accumuloaccess-pg15`                    |
| 16.15      | `pg16`        | `accumuloaccess-pg16`                    |
| 17.11      | `pg17`        | `accumuloaccess-pg17`                    |
| 18.6       | `pg18`        | `accumuloaccess-pg18` — **default**      |
| 19beta3    | `pg19`        | `accumuloaccess-pg19` — beta             |
| 13 – 14    | `pg13`, `pg14`| supported by pgrx, not built or tested   |

The 19 packages come from PGDG's `-testing` suite, which carries a newer beta
than pgrx' own vendored source download.

Only one `pgNN` feature may be enabled at a time, and `pg18` is the default:

```bash
cargo build --release                                  # pg18
cargo build --release --no-default-features -F pg15    # pg15
cargo build --release --no-default-features -F pg19    # pg19beta3
```

Toolchain: pgrx `0.19.2`, Rust edition 2024 (rustc 1.96 or newer).

## Installation

### Debian packages

Every release attaches a package per major, plus a `SHA256SUMS`, to its
[GitHub release](https://github.com/larsw/accumulo-access-pg/releases):

```bash
sudo dpkg -i accumulo_access_trixie_pg18_0.4.0_amd64.deb
```

They are built for Debian trixie / amd64 and pre-depend on the matching
`postgresql-NN`. To build them yourself:

```bash
./build.sh          # every major, into out/
./build.sh 17 18    # just these
```

### Docker images

`build.sh` also builds a runtime image per major, which is what the end-to-end
tests install the packages into. They are not published to a registry:

```bash
docker run -e POSTGRES_PASSWORD=secret larsw/postgres-accumulo-access:18-trixie
docker run -e POSTGRES_PASSWORD=secret larsw/postgres-accumulo-access:19beta3-trixie
docker run -e POSTGRES_PASSWORD=secret larsw/postgis-accumulo-access:18-3.6
```

The images create the extension in `$POSTGRES_DB` and in a `template_accumulo_access`
(or `template_postgis`) template database on first start. `latest` follows the
default major, never a beta.

The PostGIS variant is built for the default major only: the extension is the same
package on every base, so the other majors would only re-test PostGIS' own
packaging. There is none for 19 — `postgis/postgis` still ships 19beta1, which is
older than the beta this extension is built against.

### From source

```bash
cargo install cargo-pgrx --version 0.19.2 --locked
cargo pgrx init --pg18=download              # or --pg18=$(which pg_config)
cargo pgrx run pg18
```

```sql
CREATE EXTENSION accumulo_access_pg;
```

## Usage

| Function                                            | Returns   | Purpose                                                     |
|-----------------------------------------------------|-----------|-------------------------------------------------------------|
| `sec_authz_check(expression text, tokens text)`     | `boolean` | Evaluate an expression against a comma-separated token list |
| `sec_expr_as_json(expression text)`                 | `json`    | Parse an expression into its JSON syntax tree               |
| `sec_expr_as_json_string(expression text)`          | `text`    | Same, as text                                               |
| `sec_authz_cache_stats()`                           | composite | `hits` / `misses` / `size` of the evaluation cache          |
| `sec_authz_clear_cache()`                           | `boolean` | Empty the evaluation cache                                  |

`sec_authz_check` returns `false` for a `NULL` or empty expression or token list, and
raises an error if the expression or the token list doesn't parse. Parentheses may nest at
most 256 deep, so a deeper expression raises an error rather than exhausting the backend's
stack.

In the token list, an entry that begins with `"` is a quoted token, written as in the
expression: `\"` and `\\` are its only escapes, and a comma inside the quotes doesn't end
it. Any other entry is taken as it is, up to the next comma, and empty entries are skipped.

```sql
SELECT sec_authz_check('label1&"a,b"', 'label1,"a,b"');  -- true: tokens label1 and a,b
SELECT sec_authz_check('"a,b"', 'a,b');                  -- false: tokens a and b
SELECT sec_authz_check('"a b"', 'a b');                  -- true: unquoted entries keep spaces
SELECT sec_authz_check('label1', '"a,b');                -- ERROR: Error parsing authorizations: ...
```

### Example with Row Level Security

```sql
create role users;
create user johnny;
grant users to johnny;

create table secret_stuff(id serial primary key, data text not null, authz_expr text not null);
alter table secret_stuff enable row level security;
insert into secret_stuff(data, authz_expr) values('pretty secret', 'label1');
insert into secret_stuff(data, authz_expr) values('moar secret', 'label1|label2');
insert into secret_stuff(data, authz_expr) values('wat', 'label2');
insert into secret_stuff(data, authz_expr) values('win', 'label2&(label3|label4)');

grant select on secret_stuff to users;

-- The `true` makes current_setting() return NULL instead of raising when the
-- session hasn't set any authorizations; sec_authz_check() then denies the row.
create policy evaluate_policies on secret_stuff using ( sec_authz_check(authz_expr, current_setting('session.authorizations', true)));

-- ...
set session authorization johnny;
select current_user,session_user;
-- current_user | session_user 
----------------+--------------
-- johnny       | johnny

set session.authorizations = 'label1';

select * from secret_stuff;
-- id |     data      |  authz_expr   
------+---------------+---------------
--  1 | pretty secret | label1
--  2 | moar secret   | label1|label2
-- (2 rows)

set session.authorizations = 'label2,label3';
select * from secret_stuff;
-- id |    data     |         authz_expr         
------+-------------+----------------------------
--  2 | moar secret | label1|label2
--  3 | wat         | label2
--  4 | win         | label2&(label3|label4)
-- (3 rows)
```

## Development

Everything runs in Docker, so no local PostgreSQL or pgrx install is required.
The targeted versions live in [`versions.env`](versions.env), and both scripts
take an optional list of majors.

```bash
./test.sh              # both stages, every major
./test.sh pgrx         # in-backend #[pg_test] suite
./test.sh pgrx 18      # ...just pg18
./test.sh e2e 18 19    # build the .debs, install them into real server images,
                       # then run tests/integration.sql against each
./build.sh             # packages and images only
```

`./test.sh pgrx` builds [`Dockerfile.test`](Dockerfile.test), which installs every
targeted PostgreSQL major from PGDG and registers each with pgrx, so one image
covers the whole range.

CI ([`ci.yml`](.github/workflows/ci.yml)) runs both stages as a matrix over the
same majors, reading the list from `versions.env` so it cannot drift from a local
run.

## Releasing

[`release.yml`](.github/workflows/release.yml) builds a package per major and
attaches them all, plus a `SHA256SUMS`, to a GitHub release. Nothing is pushed to
crates.io or a container registry.

1. Bump `version` in `Cargo.toml` on `main` and refresh `Cargo.lock`.
2. Tag the commit and push the tag:

   ```bash
   git tag v0.4.0 && git push origin v0.4.0
   ```

The workflow refuses to run if the tag and `Cargo.toml` disagree. Every package is
installed into a real server and put through `tests/integration.sql` before it is
attached to anything.

It can also be started from the Actions tab, which tags the current commit for you
and offers a dry-run mode that builds and tests everything without releasing.
Re-running it for an existing release replaces the assets, which is how to recover
a release whose upload failed part way.

## TODO

* Make the caching feature configurable (strategy, size)
* Implement some benchmarks.
* Support for signed authorizations (JWT? Just raw signatures?)

## License

This project is licensed under both the Apache 2.0 license and the MIT license.  See the `LICENSE_APACHE` and `LICENSE_MIT` files for details.

## Contributions

Contributions are welcome.  Please open an issue or a pull request.
