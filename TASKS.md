# wash: work

The work list for this repository, in [Tasklines](https://github.com/curtcox/todo/blob/v0.1.0/docs/formats/tasklines.md):
the only record of what is done and what is left. The specs in [specs/](specs/) are normative;
[specs/audit.md](specs/audit.md) records the v1 boundary; [docs/ui-implementation-plan.md](docs/ui-implementation-plan.md)
holds the web UI plan; [docs/guide-outline.md](docs/guide-outline.md) the guide. Agents: see "Work
tracking" in [AGENTS.md](AGENTS.md).

This list started on 2026-12-12 from those documents; curt may prune it.

- @curt Owner can:decide,review,release,secrets,ops,legal
- @claude Coding agent can:python,go,dart,js,tests,docs

## Implementations

Every implementation passes the conformance harness through its own adapter in `harness/adapters/`.

- [x] Python reference server ^impl-reference
- [x] Go ^impl-go done:2026-06-09
- [x] Dart: MUST 112/112, SHOULD 1/1 ^impl-dart done:2026-06-09
- [ ] The other planned implementations (AGENTS.md, "Where Code Lives") ^impls
  - [ ] bash ^impl-bash
  - [ ] Deno ^impl-deno
  - [ ] Groovy ^impl-groovy
  - [ ] Java ^impl-java
  - [ ] Lua ^impl-lua
  - [ ] Perl ^impl-perl
  - [ ] Ruby ^impl-ruby
  - [ ] Rust ^impl-rust
  - [ ] Swift ^impl-swift

## Specs

From specs/audit.md. R1–R6 are deliberate v1 boundaries; R7 and R8 are gaps in the text.

- [ ] R7: specify case sensitivity of command names and file lookups on case-insensitive filesystems ^spec-r7 needs:python,go,dart
  Owner 2026-12-16 (asked in session): always case-sensitive, on every filesystem. Add the clause and vectors, then bring implementations into line
- [ ] R8: resolve §9.5's contradiction about HEAD for an explicit `methods` list with GET but not HEAD ^spec-r8 needs:python,go,dart
  Then add the clause and vectors, and bring every implementation into line.
  Owner 2026-12-16 (asked in session): GET always implies HEAD; remove the sentence in §9.5 that lets a methods list suppress it

## Web UI

From docs/ui-implementation-plan.md. Track A shipped as a drop-in bundle in `ui/`.

- [x] Phases 1–5: skeleton, notebook and tree, name resolution and explain, mutation and authoring, packaging and polish ^ui-v1 done:2026-06-28
- [ ] Track B: standardize `explain` (runtime.md §16.8, audit R6): conventional name and JSON output schema, with clauses and vectors ^explain-spec needs:python,go,dart
  Owner 2026-12-16 (asked in session): yes, required
- [ ] Track B: promote the `X-WebShell-*` headers from suggested to required (§11), with clauses and vectors ^headers-required needs:python,go,dart
  Owner 2026-12-16 (asked in session): yes, required
- [x] Phase 6 (post-v1): ask-wash assistant, tree search, inline provenance, multi-target names, in-browser terminal, multi-root switcher, CLI paste box ^ui-phase6 needs:decide who:curt done:2026-12-16
  Owner 2026-12-16 (asked in session): tree search and the CLI paste box only; the other five stay deferred
- [ ] Full-tree search in the web UI ^ui-tree-search needs:js
- [ ] Paste box that turns a command line into a URL ^ui-paste-box needs:js

## Guide

- [ ] Write the book-length guide from docs/guide-outline.md ^guide
  Chapter 1 is drafted in `book/`.
