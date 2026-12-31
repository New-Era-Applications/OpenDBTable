# Packages

The libraries behind the app. Each folder is one Blood package, and its name matches its namespace.

| Package | Responsibility |
| :--- | :--- |
| [`connection`](connection/) | Saved connections, without their secrets |
| [`credentials`](credentials/) | The only package allowed to handle secrets |
| [`driver`](driver/) | The contract between the app and a database engine |
| [`catalog`](catalog/) | The structure of a database: tables, collections, or equivalents |
| [`query`](query/) | What to run, and whether it may change data |

Every package currently holds one small type and its tests. They mark the boundaries described in the [architecture](../docs/architecture.md); they are not features.

## Add a package

1. Create `pkg/<name>/package.blood` with the same `name`. The workspace picks it up through `pkg/*`.
2. Declare `caps`. Use `[]` unless the package needs the file system, the network, or another host service.
3. Put tests beside the code, in `<file>_tests.blood`.
4. Add it to the table above.
