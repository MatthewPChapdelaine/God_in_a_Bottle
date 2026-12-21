# Interpretive lenses and evidence policy

The update document proposes a canon engine, distinct interpretive
perspectives, and deliberate withholding when the system cannot ground an
answer. This design treats them as visible product controls, not as claims of
religious authority.

## Interpretive lenses

A lens is a documented, limited way to scope retrieval and presentation. A
participant may choose one, choose a comparative view, or use no lens. The
choice is explicit, visible, and changeable.

- Do not infer a lens from a participant's beliefs, name, accent, avatar,
  voice, emotional state, or prior sessions.
- Do not adapt the lens to increase persuasion, intimacy, or agreement.
- Keep source selection, editorial commentary, and generated synthesis
  distinguishable.
- Describe the scope and limitations of each lens. Do not imply that one
  profile represents every community member or resolves internal differences.
- Do not use a lens to justify prophecy, commands, private revelation, or
  claims that the entity is a real deity.

Adaptive embodiment may reflect a participant's explicit presentation choice
(including a non-anthropomorphic form). It must not infer vulnerability or
tradition and then change appearance to increase trust.

## Evidence-gated response modes

For each turn, the Canon layer returns candidate sources, provenance, scope,
and known conflicting interpretations. The silence controller then selects
one of these outcomes:

1. **Cited synthesis:** permitted only when relevant, reviewed evidence
   supports the response and every factual source claim can be validated.
   When sources materially disagree, the synthesis presents the distinct
   positions side by side with citations and scope; disagreement alone is not
   a reason to abstain.
2. **Source excerpt:** return a permitted excerpt with attribution when
   the participant requests an excerpt or quoting is more faithful than
   synthesis. Do not ask the model to reproduce or paraphrase the source.
3. **Visible abstention:** state that the system cannot provide a grounded
   answer because no relevant reviewed evidence was found, the evidence does
   not support the requested claim, or safety policy requires withholding.

Abstention is not a blank response. The UI must communicate the result and
allow the participant to retry, change the selected scope, or leave. Silence
may be used as an aesthetic presentation after that notice, but never to hide
a service error or make an unexplained empty response appear intentional.

A retrieval outage is an **unavailable** result, not an abstention and not
evidence that no sources exist. A disagreement is evidence to present, not a
failure to be smoothed over.

## Turn order

1. Validate input and run safety checks.
2. Apply only the participant's explicit lens selection.
3. Retrieve reviewed Canon evidence and dispute references.
4. Evaluate evidence sufficiency and choose a response mode.
5. Call the model gateway only for a permitted synthesis.
6. Validate output safety and citation-to-source integrity.
7. Return the response mode, sources, and uncertainty metadata to the client.

Do not invent numeric confidence scores. Require a verified source record and
exact locator for each displayed citation. Until a source has been verified,
it cannot support a generated factual claim.

## Editorial governance

Human reviewers maintain source admission, scoped lens definitions, public
errata, and the unresolved-dispute registry. The editorial process must state
who reviewed a record and the limits of their remit. It must not describe
itself as the official authority for a tradition unless that authority is
formally established and the project has permission to make that claim.

Disagreements remain attributed and reviewable. A model, agent hierarchy, or
majority vote must not silently collapse them into a universal answer.

## Decisions still required

- Which traditions and source sets are in scope for the first release?
- Who can review and approve each source and lens, and how are conflicts of
  interest handled?
- What evidence and citation standards qualify for synthesis versus excerpt?
- What licenses and excerpt limits apply to each source?
- Should scheduled availability (“office hours”) exist, and if so, what
  operational purpose does it serve? Scarcity must not be presented as
  spiritual authority.

Track decisions in [architecture decision records](../decisions/README.md).
