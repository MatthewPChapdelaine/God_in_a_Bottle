# System overview

## Purpose

The system presents a conceptual archetype as a responsive digital character.
It combines a real-time environment, a dialogue experience, and a curated
knowledge base while preserving a visible distinction between simulation and
reality.

## Context

```text
 Participant
   | voice / text / presence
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
          /         |          \
         v          v           v
   Safety policy  Knowledge   Model gateway
                  service
                    |
              Curated sources
```

The diagram describes logical boundaries, not a commitment to a particular
cloud provider, transport, model vendor, or deployment topology.

## Responsibilities

| Boundary | Responsibility | Must not own |
| --- | --- | --- |
| Unity client | Input, avatar and scene presentation, accessibility controls, connection state | Provider credentials, authoritative safety policy |
| VRChat world | In-world interaction and rendering using supported SDK capabilities | Secrets, unrestricted backend logic, independent model prompts |
| Experience API | Client authentication or anonymous session setup, request validation, quotas, transport adaptation | Long-lived conversation policy |
| Dialogue orchestrator | Turn lifecycle, context assembly, safety and retrieval coordination | Direct platform rendering |
| Safety service | Input/output checks, refusal decisions, escalation and policy versioning | Model-provider credentials |
| Knowledge service | Retrieval from approved, attributed material | Unreviewed ingestion or user-generated claims treated as fact |
| Model gateway | Provider abstraction, timeouts, model configuration and cost limits | Client identity or platform-specific UI |

## Dialogue turn

1. The client creates a short-lived session and submits one text turn with a
   request identifier.
2. The experience boundary validates the payload, applies rate limits, and
   forwards it to the orchestrator.
3. The orchestrator checks the input with the safety service, retrieves
   relevant approved material when appropriate, and asks the model gateway for
   a response.
4. The output is checked before it is returned. Any citations or source
   references are included only when retrieval can support them.
5. The client renders the response and exposes controls to stop, clear, or
   leave the interaction.

Voice transcription, streaming responses, persistent memory, and cross-session
identity are out of the initial scope. Add them only through reviewed
decisions.

## Failure behavior

- A timeout, unavailable model, or unavailable retrieval service must not be
  presented as a successful answer.
- The client should show a short unavailable state and offer a non-generative
  fallback or retry.
- Safety-service failure is fail-closed for generated dialogue.
- Session expiry or transport loss must not silently replay a participant's
  message.
- Platform-specific adapters may provide a clearly labeled authored fallback
  when live dialogue is unavailable.

## Initial delivery boundary

The first increment is a text-only, ephemeral dialogue loop in a private Unity
prototype, backed by the proposed service contracts. VRChat is an independent
integration spike, not a prerequisite for validating the core dialogue loop.
See the [roadmap](../roadmap.md).
