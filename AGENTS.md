# Repository Guidelines

## Project Structure & Module Organization
- `src/` — Erlang OTP application; `dogstatsd.erl` exposes the client API, `dogstatsd_vm_stats.erl` gathers VM metrics, `dogstatsd_worker.erl` handles UDP dispatch, `dogstatsd_app.erl` & `dogstatsd_sup.erl` wire supervision.
- `scripts/` — CI/dev helpers (`run-tests.bash`, `run-dialyzer.bash`, `install-*.bash`) that pick tooling based on `REBAR_VSN`.
- `examples/elixir/` — minimal Elixir client showcasing usage; useful for integration checks.
- `app.conf` — sample runtime configuration; `rebar.config` (+ `.script`) define dependencies/profiles; `img/` holds docs assets.

## Build, Test, and Development Commands
- `rebar3 compile` — fetch deps and build Erlang app (preferred local workflow).
- `rebar3 eunit` — run Erlang unit tests; mirrors the `REBAR_VSN=3` CI path.
- `rebar3 dialyzer` or `scripts/run-dialyzer.bash` — static analysis; keep PLT cached locally for speed.
- `REBAR_VSN=3 scripts/run-tests.bash` — full CI-equivalent run; accepts `REBAR_VSN=mix` to execute the Elixir example.
- `cd examples/elixir && mix test` — run ExUnit suite for the sample client.

## Coding Style & Naming Conventions
- Erlang modules and files use `snake_case`; exports grouped and listed explicitly; keep `-spec` declarations for public functions.
- Prefer 4-space indentation; avoid tabs; align records/maps neatly and keep lines ≤ 100 chars.
- Metric names use dot-separated namespaces (`"erlang.vm.gc.count"`); tags are maps with atom or string keys.
- When adding APIs, mirror the pattern of macro-generated arities in `dogstatsd.erl` and keep type aliases consistent.

## Testing Guidelines
- Add new unit tests with EUnit (`-include_lib("eunit/include/eunit.hrl").`) in `_tests` modules or inline sections; use `meck` for mocks/stubs (available in the test profile).
- For behavior changes, cover both metric payload shape and tag merging; include edge cases for sample rates and distribution metrics.
- Run `rebar3 eunit` locally before pushing; add `rebar3 dialyzer` when types or message formats change.
- For Elixir example tweaks, update/extend `examples/elixir/test/*.exs` and execute `mix test`.

## Commit & Pull Request Guidelines
- Commit subjects stay imperative and concise (history examples: “add support for distribution metric type”, “Fix: `Pid` as a variable not an atom”); wrap at ~72 chars, body explains why/impact.
- PRs should describe the user-visible behavior change, config flags touched, and how to verify (commands run, screenshots only when UI/log output matters).
- Link related issues or tickets; request review when tests and dialyzer are green; avoid committing secrets (only `scripts/hex.config.enc` is encrypted).

## Security & Configuration Tips
- Default agent target is localhost:8125; override via env vars (`AGENT_ADDRESS`, `AGENT_PORT`, `GLOBAL_PREFIX`, `GLOBAL_TAGS`, etc.) or lower-case keys in `app.conf`.
- Leave `SEND_METRICS=false` during local test runs to avoid noisy UDP traffic; re-enable before release validation.
- Do not commit generated PLT files or vendor binaries; keep the repo clean for Hex packaging.
