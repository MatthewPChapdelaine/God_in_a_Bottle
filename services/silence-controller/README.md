# Silence controller

Selects a response mode after the Canon layer returns evidence. It is a
policy gate, not a generative model and not a detector of a participant's
belief or emotional state.

## Outcomes

- `cited_synthesis`: evidence supports a generated, bounded synthesis.
- `source_excerpt`: show an allowed source passage without model paraphrase.
- `abstention`: visibly state that a grounded answer is unavailable.
- `unavailable`: a required dependency failed; do not treat this as a
  successful abstention or answer.

## Requirements

- Evaluate evidence coverage, source permissions, lens scope, and unresolved
  disputes before calling the model gateway.
- Require verifiable source references for each factual claim presented as
  sourced.
- Preserve conflicting interpretations when they are material.
- Fail closed when evidence checks or policy dependencies are unavailable.
- Return an explicit mode and reason category to the client; never return an
  unexplained empty response.

Do not introduce numeric confidence thresholds until they are defined,
reviewed, and evaluated against synthetic test cases. See
[evidence policy](../../docs/architecture/interpretive-lenses-and-evidence.md).
