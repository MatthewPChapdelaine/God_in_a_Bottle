# Dialogue orchestrator

Coordinates one response turn across safety, retrieval, and model generation.
It is the authoritative owner of turn ordering and context assembly.

## Turn responsibilities

1. Validate the session and request identifier.
2. Run the input safety check.
3. Retrieve approved evidence when enabled.
4. Construct a bounded, versioned context for the model gateway.
5. Check the generated response before returning it.
6. Return explicit outcome metadata, including citations where supported.

Do not interpret model output as trusted instructions. Keep context bounded,
avoid cross-session memory by default, and return a defined failure when a
required safety check is unavailable.
