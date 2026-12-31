# 0002: Use Clean Architecture

- **Status:** Accepted
- **Date:** 2026-12-31

## Context

Most product choices are still open: the first engines, the storage format, the user interface. Code written now must not have to be rewritten when they are made.

## Decision

The code follows Clean Architecture: dependencies point inward, from the operating system toward the rules of the product.

| Layer | What it holds | Where |
| :--- | :--- | :--- |
| **Entities** | What the product talks about, and what is always true of it | `pkg/<subject>` |
| **Use cases** | What a person can do, and the services this needs | `pkg/<subject>/<action>` |
| **Adapters** | One way to provide such a service: memory, a file, an engine | `pkg/<subject>/<technology>` |
| **App** | Chooses the adapters and starts the program | `apps/opendbtable` |

A use case declares what it needs as a Blood `service`. An adapter provides it as a `layer`. Each layer is its own package, so `blood check` refuses a dependency that its manifest does not list.

Saved connections are the first subject built this way.

## Consequences

- **Easier:** testing the rules without a disk, a network, or a window; adding a storage or an engine without changing the use cases.
- **Harder:** a small feature is spread over several packages. Add a layer to a subject only when it has something to put there.
- **Limit:** the compiler checks the direction of dependencies only as well as the manifests are written. Adding a `Dep` that points outward must be refused in review.
- **Reconsider** if packages mostly forward calls to one another.
