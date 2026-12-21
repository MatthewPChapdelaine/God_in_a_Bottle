# Data safety and governance

The system explores perceived authority and simulated omniscience. Its
interaction design must not exploit that perception or imply that generated
responses are authoritative truth.

## Participant-facing experience

- Identify the entity as a fictional, AI-generated simulation before the first
  live response.
- Do not claim consciousness, divinity, privileged access to truth, or a
  relationship with the participant.
- Distinguish retrieved source material from generated interpretation.
- Provide a way to stop, clear the current session, and leave.
- Avoid pressuring participants to disclose identity, beliefs, trauma, or
  other sensitive details.
- Make collection, retention, and any human review visible before collection
  begins.

## Data minimization defaults

For the initial prototype:

- Use ephemeral sessions with no cross-session memory.
- Do not store raw conversations by default.
- Do not use participant input to train or fine-tune models.
- Keep operational metrics aggregated and avoid participant identifiers.
- Redact secrets and sensitive content from diagnostic events.
- Set explicit request and session expiry limits before deployment.

Any deviation requires a documented purpose, privacy review, retention period,
access controls, and participant disclosure. VRChat identifiers, voice data,
transcripts, and world-presence data are not collected by default.

## Knowledge governance

Each source must have an owner, provenance, rights/permission record, review
date, and permitted-use notes. Separate primary-source text from editorial
interpretation. Exclude material without a clear lawful basis for use.

Retrieved content is evidence for a response, not proof that an interpretation
is correct. When sources are unavailable or conflicting, the system should
say so rather than inventing citations.

## Safety lifecycle

Apply policy checks before generation and after generation. Define policy
versions, test cases, and human review procedures before inviting public
participants. A safety-service outage blocks live generated dialogue.

Reports about harmful outputs should be handled using the
[operations runbooks](../../operations/runbooks/README.md), with the minimum
information needed to investigate and a defined deletion path.
