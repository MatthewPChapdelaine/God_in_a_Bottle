# God in a Bottle

An open research and software project exploring how a digital environment can
present a philosophical archetype as an interactive, explicitly fictional
conceptual entity.

The project begins with two presentation targets:

- **Unity** for a first-party interactive client.
- **VRChat** for a constrained, community-facing world integration.

The long-term architecture keeps dialogue, knowledge, and safety behavior
consistent across Unity and VRChat. The first implementation is deliberately
smaller: one local text prototype, one process, and a rights-verified source
set. The service folders describe future logical boundaries, not eight
deployments.

## Project status

This repository contains research notes and a technology-neutral design
scaffold; it does not yet contain a runnable prototype, client, or service.
The [MVP plan](docs/roadmap.md) prioritizes a single-process text test before
Unity, group interaction, or VRChat integration.

## Start here

- [System overview](docs/architecture/system-overview.md)
- [Repository map](docs/architecture/repository-map.md)
- [Platform adapters](docs/architecture/platform-adapters.md)
- [Data safety and governance](docs/architecture/data-safety-and-governance.md)
- [Interpretive lenses and evidence](docs/architecture/interpretive-lenses-and-evidence.md)
- [Public mediation](docs/architecture/public-mediation.md)
- [Voice and sample exchanges](docs/research/voice-and-sample-exchanges.md)
- [Research plan](docs/research/experimental-plan.md)
- [Licensing and distribution](docs/licensing-and-distribution.md)
- [Agentic workflow](docs/architecture/agentic-workflow.md)
- [Roadmap](docs/roadmap.md)
- [Critical review notes](docs/research/README.md)
- [Update Document 1](<God_in_a_Bottle_Update_Document_ 1.md>)
- [Update Document 2](<Update Document 2_ Critical Review & Architectural Alignment.md>)
- [Thesis](Thesis%20Document_%20Digital%20Deities%20and%20Autonomous%20Conceptual%20Entities%20in%20Virtual%20Environments.md)

## Guiding principles

1. Give the entity a distinctive, contemplative voice while clearly identifying
   it as an AI simulation, never a real deity or authority.
2. Present sourced disagreements as disagreements; do not abstain merely
   because sources conflict.
3. Let participants explicitly choose a perspective; do not infer beliefs or
   emotional state to personalize theological content.
4. Keep source provenance, safety behavior, and privacy controls reviewable.
5. Make failures, limits, and any human-help availability explicit.
6. Build the smallest useful experiment before creating deployable services.

## Contributing

The root `README.md` is the repository entry point; `.github/README.md`
documents GitHub configuration only. See [Agentic workflow](docs/architecture/agentic-workflow.md)
for review boundaries and [Decision records](docs/decisions/README.md) for
architectural choices.
