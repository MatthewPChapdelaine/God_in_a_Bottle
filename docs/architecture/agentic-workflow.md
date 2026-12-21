# Agentic development workflow

The thesis proposes modular development assisted by autonomous agents. Agents
are contributors to a reviewed workflow, not trusted production operators.

## Required boundaries

- Give an agent one bounded change with an explicit owner and acceptance
  criteria.
- Do not grant production credentials, participant conversation logs, or
  direct deployment access.
- Require a human review for changes to safety policy, retention, public
  disclosures, model routing, corpus sources, or platform networking.
- Require domain review for source citations and scholarly/theological
  attributions; generated model output is not evidence.
- Require privacy/safety review for crisis copy, minor handling, and any human
  escalation or age-related feature.
- Require a licensing review before adding SDKs, translations, source
  material, or distributable client/world assets.
- Require review by appropriately scoped human editors for interpretive-lens
  definitions, source inclusion, public errata, and dispute records. Do not
  treat automated agents as a magisterium or as representatives of a
  tradition.
- Do not let agents infer participant beliefs or emotional state, decide
  theological disputes, or independently route public participants.
- Require a second review for changes that affect more than one service
  boundary.
- Keep generated code and generated research claims subject to the same tests
  and attribution checks as human-authored work.

## Pull request checklist

- State the affected component and contract version.
- Include tests or a rationale for documentation-only changes.
- Confirm that no secrets, personal data, or unlicensed source material were
  added.
- Describe failure behavior and any new external data flow.
- Record an architecture decision when changing a boundary or accepted
  constraint.
- Verify Unity/VRChat policy implications when a platform adapter changes.
- Confirm that new perspectives are explicitly selected and that mediation
  requires consent from everyone included.
- Confirm that unresolved-source conflicts are presented comparatively and
  that retrieval outages are not mislabeled as abstentions.

## Automation

Potential automation may lint documents, validate contract schemas, run
boundary tests, and label pull requests. Automation must not publish worlds,
deploy services, ingest corpus material, or alter safety policies without an
explicit human approval step.
