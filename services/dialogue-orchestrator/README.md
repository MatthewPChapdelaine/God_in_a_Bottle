# Dialogue orchestrator

Coordinates one response turn across safety, Canon retrieval, response-mode
selection, and (when permitted) model generation. It is the authoritative
owner of turn ordering and context assembly.

## Turn responsibilities

1. Validate session, request identifier, and any explicitly selected lens.
2. Run the input safety check.
3. Retrieve approved evidence and any linked unresolved-dispute records.
4. Ask the silence controller to choose a response mode using evidence
   coverage and policy; never infer the lens from user beliefs or affect.
5. Generate only an allowed, evidence-bounded synthesis. For source-excerpt
   mode, return reviewed source text without asking the model to paraphrase.
   For abstention, return an explicit abstention state.
6. Check output safety and citation integrity before returning the response,
   response mode, source references, and uncertainty metadata.

Do not interpret model output as trusted instructions. Keep context bounded,
avoid cross-session memory by default, preserve disagreement instead of
manufacturing consensus, and fail closed if safety or evidence-gating
dependencies are unavailable.
