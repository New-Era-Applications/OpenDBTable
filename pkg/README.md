# Packages

The libraries behind the app. Each folder is one Blood package, and its name matches its namespace: `connection.manage` is in `connection/manage`.

| Package | Responsibility |
| :--- | :--- |
| [`connection`](connection/) | Saved connections, without their secrets |
| [`connection.manage`](connection/manage/) | Adding, renaming, listing, and removing saved connections |
| [`connection.memory`](connection/memory/) | Keeping saved connections in memory, for tests and development |
| [`credentials`](credentials/) | The only package allowed to handle secrets |
| [`driver`](driver/) | The contract between the app and a database engine |
| [`catalog`](catalog/) | The structure of a database: tables, collections, or equivalents |
| [`query`](query/) | What to run, and whether it may change data |

The app does not use these packages yet. `catalog`, `credentials`, `driver`, and `query` hold one small type each, to mark the boundaries described in the [architecture](../docs/architecture.md).

## Add a package

1. Create `pkg/<name>/package.blood` with the same `name`. The workspace picks it up through `pkg/**`.
2. Declare `caps`. Use `[]` unless the package needs the file system, the network, or another host service.
3. List in `deps` only packages from an inner [layer](../docs/architecture.md#layers).
4. Put tests beside the code, in `<file>_tests.blood`.
5. Add it to the table above.
