# Lunette Agent Guide

This is a MoonBit repository. Read `docs/architecture.md`,
`docs/headless.md`, `docs/observability.md`,
`docs/testing-and-docs.md` and the mandatory workflow documents under
`docs/development/` before changing code.

## Project rules

- Core UI logic is written in MoonBit. Platform bindings are thin adapters and
  must not contain layout, widget, focus, styling or application logic.
- Headless is a first-class execution path. New features need a headless path
  or a documented reason why the feature is host-only.
- Keep deterministic ordering in layout, event dispatch and paint output.
- Do not add a new foreign language or dependency without an explicit design
  decision recorded in `docs/architecture.md`.
- Observability must be off by default and must not change layout, event order
  or rendering; follow `docs/observability.md`.
- Every public declaration has documentation and an executed public test.
- Update this guide and relevant docs when architecture, package boundaries,
  commands or policies change. Delete stale docs instead of leaving conflicts.

## Tooling

```sh
moon fmt
moon check --deny-warn --target all
moon test --target all
moon info
```

`pkg.generated.mbti` files are generated. Do not hand-edit them.

Before starting work, follow `docs/development/vcs-workflow.md`: inspect
`git status --short --branch` and `git worktree list`, work on a named task
branch, and record the branch/base/target/worktree in the handoff.

## Structure

- `src/core`: pure MoonBit geometry, events, layout, nodes, paint and app model.
- `src/headless`: deterministic host, input scripts and inspectable traces.
- `src/backend`: backend contracts and stub backend.
- `src/host/*`: native-only thin bindings.
- `src/examples`: runnable examples and executable documentation.

