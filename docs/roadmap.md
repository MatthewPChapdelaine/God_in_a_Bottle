# Roadmap

This roadmap sequences the thesis into reviewable increments. It is a
proposal, not a commitment to a vendor or deployment platform.

## 0. Architecture and feasibility

- [x] Establish Unity and VRChat as the target presentation platforms.
- [x] Define service boundaries, safety defaults, and repository ownership.
- [x] Incorporate explicit interpretive lenses, evidence-gated abstention,
  editorial governance, and consent-based mediation into the design.
- [ ] Verify current VRChat SDK/network capabilities and applicable policies.
- [ ] Select an initial backend and transport after the platform spike.
- [ ] Review the proposed editorial remit, evidence thresholds, and mediation
  consent model with people knowledgeable in the included traditions.

**Exit:** accepted decisions exist for transport, session security, data
retention, source admission, response modes, and the VRChat live-dialogue
feasibility outcome.

## 1. Private Unity prototype

- Implement a text-only Unity interaction adapter.
- Implement ephemeral session and dialogue contracts.
- Build a minimal orchestrator, input/output safety checks, and provider
  gateway.
- Define source-backed response modes and visible abstention behavior before
  enabling open-ended model answers.
- Use a small, licensed, human-reviewed source set; otherwise keep the
  prototype to authored scenarios and abstain from unsupported claims.
- Validate clear fictional framing, stop/clear controls, and failure states.

**Exit:** focused boundary and conversation scenarios pass in a private test
environment; no raw conversation persistence is enabled.

## 2. VRChat feasibility spike

- Build an isolated world interaction using supported SDK patterns.
- Test request size, rate, latency, and response rendering under current
  platform constraints.
- Review public-participant disclosures and policy requirements.
- Choose live dialogue only if the transport is approved and supportable;
  otherwise document the authored fallback.

**Exit:** a decision record captures results, limitations, and go/no-go.

## 3. Canon, lenses, and editorial governance

- Establish source provenance, licensing, review, and removal workflow.
- Define a limited, human-reviewed set of opt-in interpretive lenses.
- Add retrieval with traceable citations and an unresolved-dispute registry.
- Publish an errata process and editorial remit that does not claim
  representation of an entire tradition.
- Maintain a versioned set of dialogue, safety, and regression scenarios.
- Evaluate factuality, refusal behavior, latency, accessibility, and cost.

**Exit:** corpus and policy changes are auditable and regression-tested.

## 4. Consent-based group mediation

- Prototype shared exchanges only after the single-participant path is stable.
- Require explicit consent, participant-visible audience scope, and
  independent leave/decline controls.
- Evaluate summaries for attribution, balance, and preservation of
  disagreement.
- Use transparent moderation and human escalation; do not use hidden
  ideological routing or model-agent hierarchies to govern participants.

**Exit:** group behavior is tested with synthetic scenarios and approved by
privacy, safety, and platform reviewers.

## 5. Controlled public pilot

- Complete privacy, security, and platform reviews.
- Add operational monitoring without retaining raw dialogue by default.
- Publish incident, abuse-report, and data-deletion procedures.
- Roll out gradually with a rollback and disable mechanism.

**Exit:** named owners, operational readiness, and explicit approval for the
pilot population and platforms.
