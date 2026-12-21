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
- `InterpretiveLens` selected explicitly by the participant
- `EvidenceBundle` with coverage and dispute references
- `ResponseMode` for cited synthesis, source excerpt, or visible abstention
- `GroupSessionConsent` and `ConversationBranch` for opt-in mediation

Contracts should include request identifiers, explicit outcomes, bounded
payloads, and schema versions. They must not expose provider-specific
configuration, secrets, unnecessary platform identity, or internal chain of
thought. A lens is a participant-selected presentation/retrieval scope; it is
not inferred from profile, voice, behavior, or emotional state. Group
contracts must make audience and consent scope explicit, and must not share
private branches by default. Define compatibility and deprecation rules
before public clients depend on a version.
