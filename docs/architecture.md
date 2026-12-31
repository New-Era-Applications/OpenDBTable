# Architecture

> [!NOTE]
> This page describes where code goes, not what the app can do today. The layers are [decided](decisions/0002-clean-architecture.md); the list of packages is a first proposal.

## Layout

```text
OpenDBTable/
├── apps/
│   └── opendbtable/      the desktop app
├── pkg/
│   ├── connection/       saved connections, without secrets
│   │   ├── manage/       adding, renaming, listing, and removing them
│   │   └── memory/       keeping them in memory
│   ├── credentials/      the only place that handles secrets
│   ├── driver/           the contract with database engines
│   ├── catalog/          tables, collections, or equivalents
│   └── query/            what to run, and whether it may change data
├── docs/
│   ├── architecture.md   this page
│   ├── decisions/        technical choices
│   └── specs/            drafts of the product specs
├── assets/readme/        README artwork
├── .github/              issue and pull request templates
└── workspace.blood       workspace members and compiler version
```

There is no top-level `tests/` folder: Blood keeps tests beside the code, in `*_tests.blood`.

## Layers

Dependencies point inward only: toward the entities, never away from them.

```text
apps/opendbtable  ──▶  connection.memory  ──▶  connection.manage  ──▶  connection
      app                   adapter                use cases            entities
```

- **Entities** (`connection`) refuse values that make no sense, such as a blank name.
- **Use cases** (`connection.manage`) say what a person can do. They declare the `Store` they need without knowing how it works.
- **Adapters** (`connection.memory`) provide that `Store`. One that writes to disk would be another package, beside this one.
- **The app** will choose the adapter. It does not use saved connections yet, because there is no interface to show them.

`catalog`, `credentials`, `driver`, and `query` only hold entities for now.

## Rules

1. **The app depends on packages, never the reverse.** A package in `pkg/` must not know about windows or buttons.
2. **Packages ask for as little as possible.** Each manifest declares `caps`, Blood's list of allowed host services. All packages start with `[]`; the app starts with `.Stdio` only.
3. **Secrets stay in `credentials`.** Other packages may hold a reference to a secret, never the secret.
4. **One engine, one package.** Each database engine gets its own package behind `driver`, so its dependencies and permissions stay separate.
5. **Logic stays out of adapters.** The VM test engine cannot run a `layer` that keeps state, so put what can go wrong in plain functions and keep the `layer` thin. Tag the tests that need the real `layer` with `native`.

## Not designed yet

- The operations every driver must provide.
- How SQL and NoSQL results are represented.
- Where and in what format connections are saved. Today they only live in memory.
- Whether two connections may share a name, and in what order they are listed. Nothing prevents the first, and the second is not promised.
- Where secrets are stored on macOS, Windows, and Linux.
- The user interface.
- Which engines come first.

Each of these should be settled by a [decision](decisions/README.md) before code depends on it.

The draft [product specs](specs/README.md) propose an answer to most of them. These stay proposals until a decision record accepts them.
