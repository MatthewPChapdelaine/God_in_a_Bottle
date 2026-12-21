# 0002: Single-process MVP

- **Status:** Proposed
- **Context:** The architecture catalogue has many folders and service
  boundaries, while no executable prototype exists. The critical review
  recommends testing the experience with one script and a small source set.
- **Decision:** Start with one single-process text prototype and local
  modules. Treat the service directories as future logical boundaries, not
  independently deployed services. Add external platforms, persistence, and
  service extraction only after measured prototype results justify them.
- **Consequences:** The first experiment is cheaper to inspect and test, but
  does not prove production scaling, availability, or VRChat integration.
  Research results must not be overgeneralized.
- **Validation:** Demonstrate exact source verification, cited comparison
  when sources conflict, visible abstention when relevant material is absent,
  safe crisis/age behavior, and comprehension of the AI disclosure.
