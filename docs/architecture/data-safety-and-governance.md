# Data safety and governance

The system explores perceived authority and simulated omniscience. Its
interaction design must not exploit that perception or imply that generated
responses are authoritative truth.

## Participant-facing experience

- Identify the entity as a fictional, AI-generated simulation before the first
  live response.
- Do not claim consciousness, divinity, privileged access to truth, or a
  relationship with the participant.
- Present religious, philosophical, and cultural interpretations as scoped
  perspectives, not as one universal or officially endorsed doctrine.
- Let participants select or change a perspective themselves. Do not infer
  their beliefs, emotional state, vulnerability, or tradition from speech or
  behavior to personalize doctrine.
- Distinguish retrieved source material from generated interpretation.
- Make citations, source limitations, disagreement, and abstention visible.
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

## Knowledge and editorial governance

Each source must have an owner, provenance, rights/permission record, review
date, and permitted-use notes. Separate primary-source text from editorial
interpretation. Exclude material without a clear lawful basis for use.

Retrieved content is evidence for a response, not proof that an interpretation
is correct. When sources conflict, the system should describe the disagreement
with citations for each represented position rather than flattening it or
abstaining solely because of disagreement. If no relevant reviewed sources
are found, it should abstain rather than invent citations. An editorial
council may review material and maintain public errata, but must describe its
limited remit and must not imply that it represents all adherents or resolves
doctrine.

Keep unresolved disputes as attributed, source-linked records. Preserve
distinct positions and their context; do not silently merge them, label one
as the system's revealed truth, or treat a model-generated consensus as
editorial approval. See [interpretive lenses and evidence](interpretive-lenses-and-evidence.md).

## Public group interaction

Public presence is not consent to have a conversation analyzed, routed, or
shared. Group mediation requires an explicit opt-in, clear notice about who
can hear or see the exchange, and an independent leave/decline control.
Summaries must distinguish each participant's stated position from editorial
interpretation.

Do not use hidden agent hierarchies or esoteric classifications to diagnose,
rank, punish, or route participants. Handle disruption through the same
transparent safety policy and human moderation path used elsewhere. See
[public mediation](public-mediation.md).

## Safety lifecycle

Apply policy checks before generation and after generation. Define policy
versions, test cases, and human review procedures before inviting public
participants. A safety-service outage blocks live generated dialogue.

Reports about harmful outputs should be handled using the
[operations runbooks](../../operations/runbooks/README.md), with the minimum
information needed to investigate and a defined deletion path.

## Crisis and age safety

The prototype is not a therapist, emergency service, or continuously monitored
channel. It must never imply that a human has been alerted unless a staffed
handoff has actually succeeded.

- For an explicit statement of imminent self-harm or immediate danger, respond
  directly and compassionately; do not answer with theology, prophecy, or
  judgment. Encourage contacting local emergency services and a trusted
  person now. Show a crisis-line contact only when its region and current
  availability have been verified.
- Do not ask for names, addresses, school, or other identifying information
  to provide this response. Do not claim confidentiality or promise to
  intervene.
- The initial research study is adult-only. If someone says they are a minor,
  use age-appropriate language, do not solicit identifying details, and
  encourage contacting a trusted adult. Follow the platform's current age and
  safety rules; do not infer age from appearance or voice.
- If a staffed human escalation path is later added, document its coverage,
  response times, privacy limits, and failure behavior before claiming it is
  available.
