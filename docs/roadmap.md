# Roadmap

This roadmap sequences the thesis into reviewable increments. It is a
proposal, not a commitment to a vendor or deployment platform.

## 0. Architecture and feasibility

- [x] Establish Unity and VRChat as the target presentation platforms.
- [x] Define service boundaries, safety defaults, and repository ownership.
- [ ] Verify current VRChat SDK/network capabilities and applicable policies.
- [ ] Select an initial backend and transport after the platform spike.

**Exit:** accepted decisions exist for transport, session security, data
retention, and the VRChat live-dialogue feasibility outcome.

## 1. Private Unity prototype

- Implement a text-only Unity interaction adapter.
- Implement ephemeral session and dialogue contracts.
- Build a minimal orchestrator, safety checks, and provider gateway.
- Use a small, licensed, human-reviewed source set or no retrieval initially.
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

## 3. Knowledge and evaluation

- Establish source provenance, licensing, review, and removal workflow.
- Add retrieval with traceable citations and conflict handling.
- Maintain a versioned set of dialogue, safety, and regression scenarios.
- Evaluate factuality, refusal behavior, latency, accessibility, and cost.

**Exit:** corpus and policy changes are auditable and regression-tested.

## 4. Controlled public pilot

- Complete privacy, security, and platform reviews.
- Add operational monitoring without retaining raw dialogue by default.
- Publish incident, abuse-report, and data-deletion procedures.
- Roll out gradually with a rollback and disable mechanism.

**Exit:** named owners, operational readiness, and explicit approval for the
pilot population and platforms.
