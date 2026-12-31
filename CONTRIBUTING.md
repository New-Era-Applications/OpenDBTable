# Contributing to OpenDBTable

The project is at its starting point, so ideas and feedback are as useful as code.

## Open an issue

1. Check that a similar [issue](https://github.com/New-Era-Applications/OpenDBTable/issues) does not already exist.
2. Describe the need or the problem, not just the solution you have in mind.
3. Mention the database engine concerned, if applicable.

Never include credentials, connection strings, or vulnerability details. See the [security policy](SECURITY.md).

## Set up

OpenDBTable is written in [Blood](https://blood-lang.org), an early pre-alpha language. `workspace.blood` pins the compiler version. Follow [Blood's own instructions](https://github.com/anomalyco/blood/blob/v0.0.28/README.md#get-started) to install it, after checking its supported platforms.

From the root of the repository:

```sh
blood check
blood test
blood run opendbtable.main
```

`blood test` and `blood run` need Clang 16 or newer. Without it, run the tests that do not need it:

```sh
blood test --engine vm --skip-tag native
```

## Make a change

- Read the [architecture](docs/architecture.md) to find where the change belongs.
- Put tests beside the code, in `<file>_tests.blood`.
- Give a package a new permission in `caps` only when it needs one, and explain why in the pull request.
- Record a choice that would be costly to reverse as a [decision](docs/decisions/README.md).
- Add a line to the [changelog](CHANGELOG.md) when users would notice the change.

## License

Contributions are made under the [MIT License](LICENSE).
