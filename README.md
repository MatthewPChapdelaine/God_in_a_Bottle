# God in a Bottle

An open research and software project exploring how a digital environment can
present a philosophical archetype as an interactive, explicitly fictional
conceptual entity.

The project begins with two presentation targets:

- **Unity** for a first-party interactive client.
- **VRChat** for a constrained, community-facing world integration.

The architecture keeps dialogue, model access, knowledge retrieval, and safety
controls outside the presentation clients. Unity and VRChat are adapters over
shared service contracts, not separate copies of the entity's behavior.
The updated design adds evidence-gated response modes, user-selected
interpretive lenses, editorial governance for the source library, and
consent-based public mediation.

## Project status

This repository currently contains the thesis and a technology-neutral
architecture scaffold. It does not yet contain runnable clients or services.
The proposed boundaries and VRChat integration path must be validated against
current platform policies and SDK capabilities before implementation.

## Start here

- [System overview](docs/architecture/system-overview.md)
- [Repository map](docs/architecture/repository-map.md)
- [Platform adapters](docs/architecture/platform-adapters.md)
- [Data safety and governance](docs/architecture/data-safety-and-governance.md)
- [Interpretive lenses and evidence](docs/architecture/interpretive-lenses-and-evidence.md)
- [Public mediation](docs/architecture/public-mediation.md)
- [Agentic workflow](docs/architecture/agentic-workflow.md)
- [Roadmap](docs/roadmap.md)
- [Update Document 1](<God_in_a_Bottle_Update_Document_ 1.md>)
- [Thesis](Thesis%20Document_%20Digital%20Deities%20and%20Autonomous%20Conceptual%20Entities%20in%20Virtual%20Environments.md)

## Guiding principles

1. Present the entity as a simulation and never claim real-world authority,
   consciousness, or supernatural knowledge.
2. Keep provider credentials, model selection, and policy enforcement on
   trusted server-side boundaries.
3. Minimize collection and retention of participant data.
4. Keep the core dialogue behavior consistent across Unity and VRChat.
5. Make unavailable services fail safely, with a clear in-world fallback.
6. Treat platform policy and accessibility as architectural requirements.
7. Let participants explicitly choose a perspective; do not infer beliefs or
   emotional state to personalize theological content.
8. Ground generated synthesis in reviewed sources and make abstention visible.

## Contributing

See [Agentic workflow](docs/architecture/agentic-workflow.md) for proposed
review boundaries and [Decision records](docs/decisions/README.md) for how
architectural choices will be documented.
