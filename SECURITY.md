# Security policy

OpenDBTable has no release yet, so no version is supported.

## Report a vulnerability

A private reporting channel is _to be determined_. Until there is one, do not post vulnerability details, credentials, or connection strings in a public issue. You can open an issue that only asks for a private way to get in touch.

## Known limits

OpenDBTable is written in Blood, which is early pre-alpha. Its cryptography and TLS are unaudited, and its authors say not to use them in production. Do not use development builds with real credentials or sensitive data.

See [the decision to use Blood](docs/decisions/0001-use-blood.md) for what this means for the project.
