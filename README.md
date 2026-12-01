# bopds — Basic OPDS Server

[![CI](https://github.com/htol/bopds/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/htol/bopds/actions/workflows/ci.yml)

Self-hosted catalog for FB2 (FictionBook 2.0) libraries: an OPDS feed for e-reader
apps and a web UI, with full-text search and on-the-fly EPUB/MOBI conversion.
Go, SQLite FTS5, Vue 3.

![Search results in the web UI](docs/screenshot.png)

## Quick Start

A library is a directory with an `.inpx` (or `.inp`) index and the `.zip`/`.7z`
archives it describes, the format FB2 library dumps are distributed in. Put one or
more libraries under a root directory, e.g. `~/books/mylib/`.

### Docker

```bash
git clone https://github.com/htol/bopds && cd bopds
LIBRARY_PATH=~/books docker compose -f docker-compose.yml up -d
docker compose -f docker-compose.yml exec bopds /app/bopds scan
```

Open <http://localhost:3001> for the web UI, or add `http://<host>:3001/opds` to
an OPDS-capable reader app. The database lives in
the `db-data` volume; rerun `scan` after the library changes.

`-f docker-compose.yml` is needed because `docker-compose.override.yml`, which
Compose loads by default, adds Traefik routing and an external `proxy` network.

### From source

Requires Go 1.26.6+, Node.js 22+ and a C compiler (SQLite is built with CGO).

```bash
git clone https://github.com/htol/bopds && cd bopds
(cd frontend && npm ci)
make build                          # frontend/dist + ./bopds
LIBRARY_PATH=~/books ./bopds scan   # creates ./books.db
LIBRARY_PATH=~/books ./bopds serve  # http://localhost:3001
```

Run `serve` from the repository root: the web UI is served from `./frontend/dist`.

To try it without a library of your own, `make scan-fixture && make serve` loads
the sample libraries in [`testdata/libraries/`](testdata/libraries/README.md).

## Features

- **OPDS 1.x catalog** at `/opds`: new books, authors, genres, and search with an
  OpenSearch description.
- **Full-text search** over title, author, series and genre (SQLite FTS5).
- **Downloads** as FB2, FB2.ZIP, EPUB or MOBI; EPUB and MOBI are converted on
  request by [fb2c](https://github.com/htol/fb2c).
- **Multiple libraries** from several roots in one catalog; when browsing books
  by letter, the same author and title in two libraries is listed once with
  both copies.
- **Incremental rescans**: rows are upserted by natural key and books that
  disappeared are tombstoned, with a guard against mass removal
  (`LIBRARY_MISSING_THRESHOLD`).
- **Web UI**: search, books, authors, genres and series (Vue 3, Tailwind CSS).
- **Container image** for amd64 and arm64 at `ghcr.io/htol/bopds`, published
  from release tags after CI passes.

## Usage

```text
bopds [-p port] [-l root[:root...]] <command> [library]

  scan [name]   index all libraries, or only the one named
  serve         start the HTTP server
  init          create an empty database
  rebuild       rebuild the full-text index
```

`-l` and `-p` override `LIBRARY_PATH` and `PORT`.

## Configuration

Environment variables (see [`.env.example`](.env.example)):

| Variable | Default | Meaning |
|---|---|---|
| `PORT` | `3001` | HTTP port |
| `URL_PREFIX` | empty | Serve under a sub-path behind a reverse proxy, e.g. `/books` |
| `DB_PATH` | `books.db` | SQLite database file |
| `LIBRARY_PATH` | `./lib` | Colon-separated list of library roots |
| `LIBRARY_NAMES` | empty | Display names, `slug:Name,slug:Name` |
| `LIBRARY_MISSING_THRESHOLD` | `30` | Max % of a library's books one rescan may remove; `100` disables the guard |
| `LOG_LEVEL` | `info` | `debug`, `info`, `warn`, `error` |
| `DB_BATCH_SIZE` | `1000` | Rows per insert batch during scan |
| `DB_MAX_OPEN_CONNS`, `DB_MAX_IDLE_CONNS`, `DB_CONN_MAX_LIFETIME` | `25`, `25`, `300` | `database/sql` pool settings |

## Library structure

`LIBRARY_PATH` is a PATH-style list of roots. Each root's first-level
subdirectories are libraries; the subdirectory name is the library name
(overridable via `LIBRARY_NAMES`). Inside a library, books come from either
index source:

- `name.inpx` — a zip containing `name.inp` index lines (the classic source)
- `name.inp` — a loose index file with the same line format

The companion archive (`name.zip` or `name.7z`) can sit anywhere in the
library tree.

## Architecture

```text
scanner/    walks library roots, parses .inpx/.inp, batches rows into SQLite
repo/       SQLite schema, FTS5 index, queries (mattn/go-sqlite3, CGO)
service/    use cases shared by the REST API and the OPDS feed
api/        HTTP handlers: REST for the web UI, OPDS for readers, static files
opds/       Atom/OPDS feed types and builders
converter/  extracts FB2 from zip/7z and converts it via fb2c
frontend/   Vue 3 + Vite single-page app, served as static files
```

## Development

```bash
make test    # go test with the fts5 build tag
make lint    # golangci-lint
make dev     # tmux: vite dev server + air hot reload
```

CI runs commitlint, golangci-lint, tests, the frontend build and a Docker smoke
test. Pushing a `v*` tag publishes the image once CI on that commit is green.

## Status

Tagged releases v0.1.0 to v0.1.14. Known gap: books are
imported only through `.inpx`/`.inp` indexes — loose FB2 files without an index
are not picked up yet ([TODO.md](TODO.md)).

## License

[MIT](LICENSE)
