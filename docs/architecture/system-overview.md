# System overview

## Purpose

The system presents a conceptual archetype as a responsive digital character.
It combines a real-time environment, a dialogue experience, and a curated
knowledge base while preserving a visible distinction between simulation and
reality.

## Context

```text
 Participant(s)
   | text / explicit lens choice / optional group consent
   v
 Unity client                 VRChat world
 (first-party adapter)        (Udon-compatible adapter)
       \                         /
        \-- approved transport-/
                    |
                    v
          Experience API boundary
                    |
         Dialogue orchestrator
       /       |          |          \
      v        v          v           v
 Safety    Knowledge/  Silence     Mediation
 policy    Canon       controller coordinator
              |             |
              v             v
          Curated sources  Response mode
                \          /
                 v        v
                  Model gateway
                       |
              Output validation
                       |
             citations / excerpt /
              visible abstention

 Editorial governance
       | source review, errata, unresolved disputes
       +---------------------> Knowledge/Canon
```

The diagram describes logical boundaries, not a commitment to a particular
cloud provider, transport, model vendor, or deployment topology. In the MVP,
these responsibilities live in one local process; there is no separately
deployed Experience API or microservice layer.

## Responsibilities

| Boundary | Responsibility | Must not own |
| --- | --- | --- |
| Unity client | Input, avatar and scene presentation, accessibility controls, connection state | Provider credentials, authoritative safety policy |
| VRChat world | In-world interaction and rendering using supported SDK capabilities | Secrets, unrestricted backend logic, independent model prompts |
| Experience API | Client authentication or anonymous session setup, request validation, quotas, transport adaptation | Long-lived conversation policy |
| Dialogue orchestrator | Turn lifecycle, explicit lens handling, evidence and response-mode coordination | Direct platform rendering |
| Safety service | Input/output checks, refusal decisions, escalation and policy versioning | Model-provider credentials |
| Knowledge service / Canon layer | Retrieval of approved, attributed sources and documented disagreement | Unreviewed ingestion or user-generated claims treated as fact |
| Silence controller | Evidence-based choice among sourced synthesis, source excerpt, and visible abstention | Doctrinal judgment, hidden user profiling, or model generation |
| Editorial governance | Source review, errata, scoped interpretive profiles, and unresolved-dispute records | Claiming authority to represent an entire tradition |
| Mediation coordinator | Consent-based turn-taking and neutral summaries for public group interactions | Truth arbitration, coercive consensus, or hidden ideological routing |
| Model gateway | Provider abstraction, timeouts, model configuration and cost limits | Client identity or platform-specific UI |

## Dialogue turn

1. The client creates a short-lived session. Any interpretive lens is selected
   explicitly by the participant; group mediation additionally requires
   consent from the participants involved.
2. The experience boundary validates the payload, applies rate limits, and
   forwards it to the orchestrator.
3. The orchestrator checks input with the safety service and obtains
   attributable evidence from the Canon layer. It preserves relevant
   disagreement instead of blending incompatible claims into a single
   authoritative voice.
4. The silence controller evaluates source coverage and policy, then chooses a
   cited synthesis, a source excerpt, or a visible abstention. It does not
   infer beliefs or emotional state. The model gateway is called only for an
   allowed synthesis; excerpts are served from reviewed source text.
5. Output safety and citation checks run before the result is returned. The
   client shows the response mode and sources and exposes controls to stop,
   clear, or leave.

Voice transcription, streaming responses, persistent memory, and
cross-session identity remain out of the initial scope. Group mediation is a
separate opt-in capability and must not silently turn ordinary public
proximity into a shared conversation.

## Failure behavior

- A timeout, unavailable model, or unavailable retrieval service must not be
  presented as a successful answer.
- If sources conflict, return a cited comparative synthesis. If relevant
  reviewed evidence is missing or insufficient, return an explicit
  abstention—not an uncited paraphrase or an empty, unexplained response.
- The client should show a short unavailable state and offer a non-generative
  fallback or retry.
- Safety-service failure is fail-closed for generated dialogue.
- Session expiry or transport loss must not silently replay a participant's
  message.
- Mediation failure must not expose one participant's private branch to
  another; each participant can leave or decline mediation independently.
- Platform-specific adapters may provide a clearly labeled authored fallback
  when live dialogue is unavailable.

## Initial delivery boundary

The first increment is a text-only, ephemeral, single-process prototype.
Evidence-gated responses and explicit lens selection are core requirements;
Unity comes after the text interaction is evaluated, and group mediation and
VRChat remain separate feasibility steps.
See the [roadmap](../roadmap.md).
