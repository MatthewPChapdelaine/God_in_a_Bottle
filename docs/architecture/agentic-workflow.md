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

## Automation

Potential automation may lint documents, validate contract schemas, run
boundary tests, and label pull requests. Automation must not publish worlds,
deploy services, ingest corpus material, or alter safety policies without an
explicit human approval step.
