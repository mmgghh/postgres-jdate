# AGENTS.md

## Purpose
`jdate` is a PostgreSQL C extension providing native Jalali (Persian/Solar Hijri) calendar types: `jdate`, `jtimestamp`, `jtimestamptz`, their ranges/multiranges (`jdaterange`, `jtsrange`, `jtstzrange`), operators, casts, aggregates, and functions.

## Stack and runtime
- Pure C PostgreSQL extension built with PGXS (`Makefile`) against the server's `pg_config`; no package manager or JS/Python toolchain for the extension itself (`python3` is only used by `make dist`).
- Supported servers: PostgreSQL 16 or later (16, 17, 18 tested in CI). The Makefile's guard rejects PG 12–15.
- Local dev harness (`dev/test-cluster.sh`) is **PostgreSQL 18 only** and root-free.
- Release metadata: PGXN `META.json` (`version` 1.0.1) and SQL extension version `1.0` (`jdate.control`, `jdate--1.0.sql`).

## Commands

```sh
# Build / install (superuser needed for install)
make
make PG_CONFIG=/path/to/pg_config
sudo make install PG_CONFIG=/path/to/pg_config

# Server SQL (run as superuser; extension is not trusted)
CREATE EXTENSION jdate;                -- optional schema at creation: CREATE EXTENSION jdate SCHEMA s;

# PGXS regression suite (installed extension on a running server; CI uses this)
make installcheck PG_CONFIG=/path/to/pg_config

# Standalone exhaustive calendar test, no server/root needed
make test-jalaali

# Local PG18 harness (no root; needs PG18 binaries in /usr/lib/postgresql/18/bin;
# `setup` needs network/curl/dpkg-deb; runs are serialized via .dev/harness.lock)
dev/test-cluster.sh setup
dev/test-cluster.sh check              # all pg_regress tests + dump round trip + calendar test
dev/test-cluster.sh check io fields    # named regression tests + dump + calendar
dev/test-cluster.sh test [name ...]    # pg_regress only
dev/test-cluster.sh tests              # list regression test names from Makefile REGRESS
dev/test-cluster.sh dumptest           # pg_dump/restore round trip
dev/test-cluster.sh jalaali            # same as make test-jalaali
dev/test-cluster.sh stop               # stop local cluster when done
# After `setup` or `check` initializes .dev/, `test` and `dumptest` reuse the cluster and rebuild.

# Standalone / CI scripts (connection via PGBIN, PGHOST, PGPORT, PGUSER; defaults match the harness)
dev/dump-roundtrip.sh
dev/stress.sh [--selftest]
dev/fullrange-sweep.sh
dev/perf-report.sh

# Release archive (uses git and python3; writes dist/<name>-<version>.zip)
make dist [DIST_REF=v1.0.1]
```

- **Lint/typecheck:** no separate lint or typecheck target/config exists. The harness build uses `gcc -Wall -Wextra`; `docs/TESTING.md` documents manual compile-only `gcc -fsyntax-only` checks for PG 16/17 headers (not wired into scripts). CI builds/tests against PG 16, 17 and 18.
- `make -n MAJORVERSION=15` verifies the PostgreSQL 16+ guard (exits non-zero with the guard message).

## Repository structure / entry points
- `Makefile` — PGXS build; auto-includes every `src/*.c` except `src/test_jalaali.c`; `REGRESS` list; version guard; `test-jalaali`; `dist`.
- `jdate.control`, `jdate--1.0.sql` — extension control file and sole SQL installation script (types, functions, operators, casts, aggregates, operator classes/families). No upgrade scripts exist.
- `src/jdate.c` — `jdate` type C entry points and `PG_MODULE_MAGIC`; shared range/parser/unit helpers in `src/jdate_common.h`.
- `src/jalaali.c` / `src/jalaali.h` — Borkowski Jalali↔Gregorian conversion core; `src/test_jalaali.c` — standalone exhaustive C test.
- `src/jtimestamp.c` — `jtimestamp` / `jtimestamptz` I/O and base type functions.
- `src/jtimestamp_*.c` — timestamp arithmetic, fields, format keys, local-time helper, ops/hash, series, trunc, zone/bin. `src/jdate_range.c` — range support functions; `src/jselectivity.c` — range selectivity estimators.
- `test/sql/*.sql`, `test/expected/*.out` — `pg_regress` tests and expected output (alternates `*_1.out` exist for PG 16). `test/results/` is generated/gitignored.
- `docs/SPECIFICATION.md` — authoritative behavior/range/SQLSTATE/volatility reference; `docs/TESTING.md` — test layers, harness details, CI jobs, coverage gaps.
- `dev/` — local harness (`test-cluster.sh`), dump round trip, pgbench stress scripts (`dev/pgbench/`), exhaustive sweep, performance report; `.github/workflows/ci.yml` runs `test`, `stress`, `perf` jobs across PG 16–18.

## Conventions and gotchas
- Keep changes minimal and consistent with surrounding C/SQL style and comments. Avoid committing generated artifacts (`*.o`, `*.so`, `*.bc`, `test/results/`, `dist/`, `.dev/`, `src/test_jalaali`); see `.gitignore`.
- **Never scan, list, read, or grep `ignore_me/` anywhere** (local reference material, gitignored). Do not add or commit `docs/superpowers` (or similar plan/plugin docs); `docs/plans/`, `docs/design/`, `docs/orchestrate/` are gitignored local notes.
- Extension is **not relocatable** and requires a superuser to create. Nine overloads (`extract`, `timezone`, `overlaps`) intentionally live in `pg_catalog`; `ALTER EXTENSION jdate SET SCHEMA` must fail with `0A000`. Choose schema via `CREATE EXTENSION jdate SCHEMA s`.
- **`REGRESS` in `Makefile` must stay on one line** (parsed by `dev/test-cluster.sh`). `extension_schema` must stay last because it drops/recreates the extension. New timestamp tests use `jt_*` names.
- Adding a regression test: create `test/sql/NAME.sql`, append `NAME` before `extension_schema` in `REGRESS`, create empty `test/expected/NAME.out`, run `dev/test-cluster.sh test NAME`, read `test/results/NAME.out` line by line and copy only after verifying expected behavior; never blindly regenerate expected output. Whole-suite gate: `dev/test-cluster.sh check`.
- Test conventions: print SQLSTATEs/booleans rather than server message text or `EXPLAIN` text; set `DateStyle`/`timezone` explicitly; use `COLLATE "C"` on text sort keys; use fixed POSIX offsets (e.g. `<+15:59>-15:59`) for edge cases; use temp/drop tables; update the function-count guard in `test/sql/parallel.sql` when adding functions (never lower it).
- PG 16 lacks `COPY ... (ON_ERROR ignore)` (PG 17+); alternates `test/expected/softerr_1.out` and `jt_softerr_1.out` handle PG 16. Code must compile on PG 16–18, with version differences handled as noted in source comments.
- Local harness leaves PG18 cluster running after `check`; use `dev/test-cluster.sh stop` when done. Do not run `dev/stress.sh`/`dev/perf-report.sh`/`dev/fullrange-sweep.sh` against project cluster data; use scratch databases/servers as the scripts expect.

## Verification checklist
1. For C changes: build cleanly with no `-Wall -Wextra` warnings; run `make test-jalaali` if calendar code changed; run the `gcc -fsyntax-only` checks documented in `docs/TESTING.md` when PG16/17 headers are available.
2. Add/update regression SQL and readable expected output; run targeted `dev/test-cluster.sh test <name>` then full `dev/test-cluster.sh check`.
3. For SQL object changes: update `jdate--1.0.sql` and guards/counts in tests (`sqlstate`, `parallel`, range/ops tests as applicable), confirm PG 16–18 compatibility and `extension_schema` behavior.
4. For dump/restore/range/stress-sensitive changes: run `dev/dump-roundtrip.sh` and relevant stress/sweep scripts in CI or on a scratch server.
5. Before finishing, review `git status --short`; ensure no generated/ignored files or secrets are staged, and ask whether to commit/push because the repo has changes.
