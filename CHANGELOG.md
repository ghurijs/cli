# Changelog

## 0.1.0-alpha.11

- New projects require `@ghuri/orm` 0.1.0-alpha.14 (exact 64-bit integers with `mode: 'bigint'` / `'string'`,
  unbounded decimals, and a `DataError` instead of a silently rounded id past 2^53) and `@ghuri/rest` 0.1.0-alpha.6
  (`BigIntegerField`, which `ModelSerializer` uses for those fields).

## 0.1.0-alpha.10

- New projects set Smart Placement in `wrangler.jsonc` (`"placement": { "mode": "smart" }`: the Worker runs near its
  database), `minify` and `upload_source_maps`. Existing projects can add the three lines.
- New projects require `@ghuri/auth` 0.1.0-alpha.6 (token and JWT login follow the configured throttles, password hashes
  stay out of logs and JSON) and `@ghuri/orm` 0.1.0-alpha.13 (grouping and ordering by date transforms).

## 0.1.0-alpha.9

- Hono 5: the `hono` peer and dev dependency is now `^5.0.0`, and `engines.node` is `>=22.12` (Hono 5 needs it). Apps
  must upgrade `hono` with this release.
- `startproject` writes `hono` `^5.0.0`, `@hono/node-server` `^2.1.11` and `engines.node` `>=22.12`; the project
  `AGENTS.md` says the project is on Hono 5 (`c.req.json<T>()` returns `unknown` without a type argument).
- New projects require the Hono 5 releases of every Ghuri package (`src/versions.ts`: core 0.1.0-alpha.6,
  orm 0.1.0-alpha.12, admin 0.1.0-alpha.6, auth 0.1.0-alpha.5, rest 0.1.0-alpha.5, graphql 0.1.0-alpha.5, storage
  0.1.0-alpha.2, tasks 0.1.0-alpha.2).

## 0.1.0-alpha.8

- New projects require `@ghuri/orm` 0.1.0-alpha.6 (cascading deletes with `SET_NULL` links on D1).
- New projects require `@ghuri/tasks` 0.1.0-alpha.1: with 0.1.0-alpha.0 the Worker of every new project failed to start
  on Cloudflare ("Disallowed operation called within global scope").

## 0.1.0-alpha.7

- `startproject` installs `@ghuri/tasks`: `TasksConfig` in `INSTALLED_APPS`, `TASKS` on Cloudflare Queues when the
  `TASKS_QUEUE` binding exists and the database otherwise (`database()` only, for `--db sqlite`), an `npm run worker`
  script (`ghuri db_worker`), and in `wrangler.jsonc` a `<name>-tasks` queue (producer and consumer) and an empty
  `triggers.crons`. README and AGENTS.md cover tasks.
- `startapp` writes `tasks.ts` (a commented example) and `tasks = tasks` in `app.ts`.
- New projects depend on `@ghuri/core` 0.1.0-alpha.5 (the scheduler behind `ghuri db_worker --beat`) and
  `@ghuri/tasks` 0.1.0-alpha.0.

## 0.1.0-alpha.6

- `ghuri eval [--models <list>] [--repeat <n>] [--case <text>] [--report <dir>]`: runs agent eval suites
  (`src/**/evals.ts`, `src/**/*.eval.ts`, `evals/**/*.eval.ts`) with vitest, one file at a time, through the
  project's own vitest config, with console output always shown. The options are passed to
  `@ghuri/agents/evals` as `GHURI_EVAL_*` environment variables. `ghuri test` is unchanged and does not run eval
  files.
- `startproject` writes the current releases: `@ghuri/core ^0.1.0-alpha.4`, `@ghuri/orm ^0.1.0-alpha.5`,
  `@ghuri/rest ^0.1.0-alpha.2` and `@ghuri/graphql ^0.1.0-alpha.3` (the versions map was behind).

## 0.1.0-alpha.5

- `startproject` adds `better-sqlite3` (`^13.1.0`) to the devDependencies of `d1` and `postgres` projects
  (`sqlite` projects already depend on it): `setupTestDatabase()` defaults to SQLite, so `ghuri test` failed in
  new projects with "Cannot find package 'better-sqlite3'".
- `startproject` writes `@ghuri/*` ranges from one versions map (`src/versions.ts`, exported as
  `GHURI_PACKAGE_VERSIONS` / `ghuriRange()`) instead of hard-coded `^0.1.0-alpha.0` ranges, which let npm install
  the stale `latest` releases. New projects now start at `@ghuri/core ^0.1.0-alpha.1`, `@ghuri/orm ^0.1.0-alpha.3`,
  `@ghuri/auth ^0.1.0-alpha.4`, `@ghuri/graphql ^0.1.0-alpha.1`, `@ghuri/rest ^0.1.0-alpha.1`,
  `@ghuri/cli ^0.1.0-alpha.4`, `@ghuri/admin` / `@ghuri/storage ^0.1.0-alpha.0`. A test keeps the map in sync with
  the workspace's `packages/*/package.json`.

## 0.1.0-alpha.4

- `ghuri mcp`: new read-only `openapi_schema` tool: the project's OpenAPI document (via `@ghuri/rest` `generateschema`), as a list of operations by default or JSON filtered by `path` prefix or `tag`.
- The project `AGENTS.md` lists `openapi_schema`.
- Tests: the packages generated projects import are devDependencies, so CI typechecks generated code against them.

## 0.1.0-alpha.3

- The `AGENTS.md` written by `startproject` covers social login (`@ghuri/socialauth`) and login strategies (`@ghuri/oauth`).

## 0.1.0-alpha.2

- `ghuri mcp` runs project processes one at a time, so parallel tool calls no longer fail with "database is locked" from wrangler's local D1.

## 0.1.0-alpha.1

- `ghuri mcp`: a Model Context Protocol server over stdio for AI coding agents (Claude Code, Codex, Cursor, VS Code) with `project_info`, `list_apps`, `list_models`, `describe_model`, `list_routes`, `list_commands`, `show_migrations`, `run_command`, `search_docs` and `get_doc`.
- `startproject` writes `AGENTS.md`, `CLAUDE.md` (importing it) and `.mcp.json` (runs `ghuri mcp` through the chosen package manager).
- `startproject` routes the OpenAPI schema (`api/schema/`), Swagger UI (`api/docs/`) and Scalar (`api/reference/`), adds `RestFrameworkConfig` (the `generateschema` command) to `INSTALLED_APPS`, and documents both in the project README.
- `startproject --graphql` adds `@ghuri/graphql` + `graphql` to the dependencies, `GraphQLConfig` to `INSTALLED_APPS`, `src/schema.ts` (`GRAPHQL.SCHEMA`) and `GraphQLView` at `/graphql/`; the project README explains how to add GraphQL later otherwise. `startapp` writes a commented `schema.ts` (`ModelType` with Relay filters / ordering, `Query`, `SerializerMutation`, `ModelMutation`). `graphql` is a reserved app name. The strict typecheck test covers a `--graphql` project with the app schema uncommented.
- Migration files are imported with the project's TypeScript loader (jiti) through `setMigrationImporter()`.
- `--persist-to <dir>` and the default state directory now match `wrangler dev` (`<dir>/v3`, `.wrangler/state/v3` next to the wrangler config, absolute paths), so CLI commands and `wrangler dev` share local D1/R2/KV data from any working directory.
- Generated `vitest.config.ts` enables oxc legacy decorators so `@action`, `@admin.register`, `@display` and `@tool` work in tests; longer test timeouts for D1/PGlite.
- The typecheck test no longer tolerates missing `@ghuri/*` modules: generated projects typecheck strictly against the real packages.

## 0.1.0-alpha.0

- `ghuri` binary and programmatic `runCli(argv, options)`.
- Argv parsing driven by `@ghuri/core` `ArgumentParser` specs (positionals incl. variadic, `-n, --name <value>`,
  `--no-x` negation, repeatable `<value...>` options, `--` passthrough), with "did you mean" suggestions.
- Project loading: project root discovery, `package.json#ghuri.settings`, TypeScript via jiti, `env` from wrangler's
  `getPlatformProxy()` (local by default, `--remote` for remote D1/R2/KV) merged with `.dev.vars` / `.env` /
  `process.env`.
- Command discovery: built-ins, `@ghuri/orm/commands` (`registerOrmCommands()`), `AppConfig.commands`; grouped
  `ghuri help` and per-command `--help`.
- Built-ins: `startproject`, `startapp`, `runserver` (wrangler dev / `--node`), `shell`, `check`, `test`, `deploy`,
  `routes` / `show_urls`, `diffsettings`, `version`, `help`.
- Project template (D1 / Postgres / SQLite) and app template under `templates/`.
