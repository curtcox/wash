# AGENTS.md

## Project Shape
`wash` is a local HTTP server/specification that maps URL paths to a project root: files, directories, and composable command pipelines. The source-of-truth behavior is in `specs/runtime.md` and `specs/pipeline_parsing.md`.

Domain terms (corpus, root, vector, clause, tier, adapter, capability, materialize) are defined in the glossary in `harness/AGENTS.md`.

## Where Code Lives
- `specs/`: normative runtime and parsing specs plus the v1 open-question audit. `command_install.md` is the convention spec for installing host commands into a root (layered on runtime.md §6–§7).
- `harness/conformance/`: Python conformance harness and CLI.
- `harness/conformance/vectors/`: declarative YAML test vectors. Each vector should cite stable clause IDs from `harness/conformance/spec.py`.
- `harness/roots/`: canonical fixture root corpus. Treat fixture contents as test data, not app code.
- `harness/shared/`: fixtures shared across roots — e.g. command dirs that live *outside* a served root (used by the `path-outside` vectors). Materialized as a sibling bundle so `../shared/bin` entries resolve. Test data, not app code.
- `harness/scripts/rebuild_corpus.py`: destructive corpus rewrite helper; inspect diffs carefully after running.
- `impls/`: one subdirectory per implementation. `impls/reference/` is the Python reference server (see `impls/reference/AGENTS.md`); additional language impls (bash, deno, go, groovy, java, lua, perl, ruby, rust, swift, …) are planned and slot in alongside it. Every impl is launched through its own `harness/adapters/*.toml`, never imported by the harness.
- `tools/sdt/`: implementation-agnostic Sequential Directory Tree tooling. Currently the `sdt check` name-resolution linter (the static counterpart to runtime.md §6.6); stdlib-only, run via `make sdt-test` or `python -m sdt check <root>`.
- `tools/install/`: `wash install` — wires host-OS commands into a root's command dir as inspectable `sh` wrappers (see `specs/command_install.md`). Bundles the text-processing toolbox catalog (`washinstall/catalog/`, source of truth `tools.toml`) as its registry; treat the catalog as vendored data, not tool code. Stdlib-only, run via `make install-tool-test` or `python -m washinstall add <name> --root <root>`.

## Setup
```bash
pip install -e ./harness[dev]
pip install -e ./impls/reference
```

## Common Commands (prefer these)
Run from the repo root. Targets live in `Makefile`.

| Task                 | Command            |
|----------------------|--------------------|
| Install (editable)   | `make install`     |
| Validate corpus      | `make validate`    |
| Unit/self-tests      | `make unit`        |
| Lint + format check  | `make lint`        |
| Auto-format + fix    | `make format`      |
| Type-check           | `make typecheck`   |
| Conformance run      | `make conformance` |
| Everything (CI gate) | `make test`        |

`make test` is what CI enforces (`.github/workflows/conformance.yml`, Python 3.12):
validate + harness self-tests + `make lint` + `make typecheck` + conformance. Run
it before pushing. For tighter loops, see "Fast Loops" below.

## Change Propagation
Behavior is defined in four places that must stay in sync:
`specs/*.md` (normative) → clause IDs in `harness/conformance/spec.py` →
vectors in `harness/conformance/vectors/*.yaml` → each implementation under
`impls/`. Change one corner, update the others or conformance fails. When an
implementation and the spec disagree, resolve it case by case; the long-term
goal is zero differences across all implementations.

## Fast Loops
```bash
wash-conformance run --adapter harness/adapters/reference.toml --root precedence
wash-conformance run --adapter harness/adapters/reference.toml --tier MUST
wash-conformance run --adapter harness/adapters/reference.toml --clause PP-4-implied-cat
python -m wash.server --root harness/roots/plain-files --port 8080  # blocks until Ctrl-C
```

The last command (and `make smoke-reference`) starts a server in the foreground and
holds the port until interrupted — run it in a background shell if you need to issue
requests against it from the same session.

## Gotchas
- Keep `harness` and `impls/reference` as separate packages; `conformance` must not import `wash`.
- Mutation vectors are run against materialized temp copies; do not point ad hoc tests at canonical corpus roots unless they are read-only.
- Some case and symlink fixtures are synthesized at materialization time.
- `harness/roots/_lib/exit*.sh` and `harness/roots/_lib/exit*.py` are generated on demand and intentionally ignored.
- The default local Python may not have harness dependencies until the editable installs above are run.
- Supported Python starts at 3.11, CI currently runs 3.12, and local environments may be newer; avoid syntax or stdlib behavior that would fail on the support floor or CI version.
- No strict commit format is enforced. Default to a concise imperative subject line (e.g. "Add path-outside vector"); body optional.

## Work tracking

Work is tracked in [TASKS.md](TASKS.md), a
[Tasklines](https://github.com/curtcox/todo/blob/v0.1.0/docs/formats/tasklines.md) list:
the only record of what is done, in progress and left.
The specs in `specs/` are normative; the plans in `docs/` hold the design; their tasks link to them.
Run the command line as `npx --yes github:curtcox/todo#v0.1.0` (below as `tl`).
Use it instead of editing the list by hand when it can make the change: its edits are read back and refused if anything else would change.

1. At the start, `tl next --who claude` lists what you can do (a hook prints it).
   `tl show REF` explains a task.
2. Before working on a listed task, claim it: `tl start REF --who claude`. Commit
   the claim on its own.
3. Add a note for the next session only when there is something it needs:
   `tl note REF "…"`, one line.
4. Finish with evidence, in the commit with the work: `tl done REF --note "…"`.
   Or give it back with a reason: `tl release REF --who claude --note "…"`. Name
   the task's `^id` in the commit message.
5. New work found along the way: `tl add "Title" [fields]`, with `after:` or
   `needs:` if it waits on something. Don't start it unless asked.

- Never tick a task assigned to someone else, or tagged `#external`; add a note
  instead. Tasks needing secrets, dashboards, payment or legal decisions are
  `who:curt`: prepare what can be prepared in code, then say what is left.
- Never use `--force` to get past a refusal without saying why in a note.
- Steps within one session stay in the session's own todo list, not here.
- Never put secrets in the list. Name what is needed: `needs:"npm token"`.
- CI runs `tl check --strict`, so the list must stay free of warnings.
