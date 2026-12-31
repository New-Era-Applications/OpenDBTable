# Architecture

> [!NOTE]
> This is a first proposal, to be validated. It describes where code should go, not what the app can do today.

## Layout

```text
OpenDBTable/
├── apps/
│   └── opendbtable/      the desktop app
├── pkg/
│   ├── connection/       saved connections, without secrets
│   ├── credentials/      the only place that handles secrets
│   ├── driver/           the contract with database engines
│   ├── catalog/          tables, collections, or equivalents
│   └── query/            what to run, and whether it may change data
├── docs/
│   ├── architecture.md   this page
│   └── decisions/        technical choices
├── assets/readme/        README artwork
├── .github/              issue and pull request templates
└── workspace.blood       workspace members and compiler version
```

There is no top-level `tests/` folder: Blood keeps tests beside the code, in `*_tests.blood`.

## Rules

1. **The app depends on packages, never the reverse.** A package in `pkg/` must not know about windows or buttons.
2. **Packages ask for as little as possible.** Each manifest declares `caps`, Blood's list of allowed host services. All packages start with `[]`; the app starts with `.Stdio` only.
3. **Secrets stay in `credentials`.** Other packages may hold a reference to a secret, never the secret.
4. **One engine, one package.** Each database engine gets its own package behind `driver`, so its dependencies and permissions stay separate.

## Not designed yet

- The operations every driver must provide.
- How SQL and NoSQL results are represented.
- Where secrets are stored on macOS, Windows, and Linux.
- The user interface.
- Which engines come first.

Each of these should be settled by a [decision](decisions/README.md) before code depends on it.
