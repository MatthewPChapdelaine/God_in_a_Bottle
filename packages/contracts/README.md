# Shared contracts

Home for platform-neutral, versioned boundaries shared by clients and
services. The eventual implementation may use schemas and generated types,
but the source of truth must be singular and validated in CI.

## Initial contract concepts

- `SessionStartRequest` / `SessionStartResult`
- `DialogueTurnRequest` / `DialogueTurnResult`
- `ServiceNotice`
- `Failure` with stable machine-readable categories
- `SourceReference` with provenance metadata

Contracts should include request identifiers, explicit outcomes, bounded
payloads, and schema versions. They must not expose provider-specific
configuration, secrets, unnecessary platform identity, or internal chain of
thought. Define compatibility and deprecation rules before public clients
depend on a version.
