# Integration checklist (contract between systems)

The subject here is the contract, not either side's internals. When only one side is in the change, open the other side in the repository. If the other side lives in another repository, say that you could not check it.

## Contract
- Field names, types, casing, nullability, required or optional, enum values, and date and number formats agree on both sides
- Paging agrees: first page is 0 or 1, page size limits, and the shape of the page object
- Path, method, query parameters and status codes match what the caller sends and expects

## Breaking changes
- A renamed, removed or retyped field, a tighter validation, or a changed status code that an existing consumer relies on
- For each, say what it needs: a version, a deprecation period, or both sides released together
- Search for every consumer of a changed field, including templates and tests, not only the ones in the change

## Mapping
- DTO to model mapping loses nothing without notice: truncation, time zones, `null` against missing against default
- The same serialization settings on both ends

## Errors
- Failures cross the boundary in one typed shape, with sensible status codes and no raw internal errors
- The caller handles the failures the provider can return

## Resilience
- A timeout on every outbound call, and retries with backoff
- A repeated request does not apply twice
- A fallback where the other system can be slow or down

## Authentication across the boundary
- Tokens are passed on and validated. The receiving side checks the data again.
- No hardcoded credentials

## Configuration
- Addresses and keys come from configuration, not from code per environment

## Tests
- The changed contract is covered by a contract test or fixture

## Severity here
CRITICAL: a breaking change that will fail consumers in production, or a security gap at the boundary. HIGH: cross-system bug, no error handling, no timeout or idempotency on a critical call. MEDIUM: fragile coupling, unclear mapping, missing contract test.

When one side is correct but breaks the other, name both sides with file and line.
