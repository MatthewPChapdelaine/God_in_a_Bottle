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

## First implementation milestone

Build a text-only private prototype with visible simulation disclosure,
response status, stop/clear controls, and an authored fallback. Do not add
voice, persistent memory, or analytics until separately reviewed.
