# Experience API

Client-facing boundary for short-lived sessions and dialogue turns. It
validates payloads, applies abuse controls, normalizes platform requests, and
returns explicit response or failure states.

## Owns

- Session creation and expiry.
- Request size and schema validation.
- Anonymous or short-lived client authorization.
- Rate and cost limits at the edge.
- Version negotiation for shared contracts.

## Does not own

- Model prompts or provider credentials.
- Platform rendering or Unity/VRChat SDK dependencies.
- Persistent participant profiles.

Do not assume that a VRChat client can use the same transport as Unity. Keep
the transport adapter replaceable until the VRChat feasibility decision is
accepted.
