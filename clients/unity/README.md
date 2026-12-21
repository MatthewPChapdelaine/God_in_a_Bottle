# Unity client

First-party client for the interactive conceptual entity. This directory will
own Unity scenes, presentation, input, accessibility, and the adapter to the
shared session/dialogue contracts.

## Proposed layout

```text
clients/unity/
├── Assets/
│   ├── Scenes/
│   ├── Scripts/
│   │   ├── Presentation/
│   │   ├── Interaction/
│   │   └── Adapters/
│   ├── Prefabs/
│   ├── Art/
│   └── Tests/
├── Packages/
└── ProjectSettings/
```

Keep service and provider code out of Unity assemblies. Never store secrets in
assets, scenes, ScriptableObjects, or build settings. Session state is
ephemeral by default.

The interaction must let a participant choose or change a lens, distinguish
cited synthesis from source excerpt and abstention, inspect source references,
and stop or clear the session. Do not infer a participant's tradition or
emotional state from input or presentation.

## First implementation milestone

Build a text-only private prototype with visible simulation disclosure,
response mode and source status, stop/clear controls, and an authored
unavailable fallback. Keep the initial prototype single-participant. Do not
add voice, persistent memory, or analytics until separately reviewed.
