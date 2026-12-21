# VRChat world

VRChat presentation adapter for an in-world interaction with the entity.
Implement only with currently supported VRChat SDK/Udon patterns.

## Proposed layout

```text
worlds/vrchat/
├── Assets/
│   ├── Scenes/
│   ├── Udon/
│   ├── Prefabs/
│   └── Tests/
├── Documentation/
└── ProjectSettings/
```

The world is a presentation boundary, not a trusted backend. Do not place
provider keys, private endpoints, or participant conversation archives in the
world package. Establish a local authored fallback before attempting live
dialogue.

Make response modes and source attributions legible in-world, within platform
constraints. A public instance does not automatically opt participants into a
shared conversation; mediation needs a separate consent flow and a way to
leave. Do not infer beliefs or emotional state from avatar, voice, or behavior.

Before connecting a service, complete the platform feasibility and policy
review in [Platform adapters](../../docs/architecture/platform-adapters.md)
and capture the outcome in an
[architecture decision record](../../docs/decisions/README.md).
