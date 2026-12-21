# Repository map

This is a design catalogue, not a requirement to deploy many services. The
first executable should be a single-process text prototype in
`prototypes/text/`; the service folders below are future logical boundaries
and must not become separate deployments until measurements justify that
complexity.

```text
.
├── .github/
│   ├── ISSUE_TEMPLATE/       Issue intake guidance
│   ├── PULL_REQUEST_TEMPLATE/ Review checklist guidance
│   └── workflows/             Proposed validation automation
├── clients/
│   └── unity/                 First-party Unity experience
├── worlds/
│   └── vrchat/                VRChat world and Udon adapter
├── prototypes/
│   └── text/                  Minimal single-process research prototype
│       └── scenarios/         Synthetic prototype inputs
├── services/
│   ├── experience-api/        Client-facing boundary
│   ├── dialogue-orchestrator/ Turn coordination and context
│   ├── model-gateway/         Provider abstraction
│   ├── knowledge-service/     Canon retrieval and provenance
│   ├── silence-controller/    Evidence-based response mode
│   ├── editorial-governance/  Reviews, errata, and dispute registry
│   ├── mediation-coordinator/ Consent-based group turn-taking
│   └── safety-service/        Input/output policy checks
├── packages/
│   └── contracts/             Versioned client/service contracts
├── content/
│   ├── sources/               Source register and licensing records
│   ├── curated/               Reviewed, attributed knowledge material
│   ├── traditions/            Scoped, reviewed interpretive lenses
│   └── disputes/              Attributed unresolved disagreements
├── docs/
│   ├── architecture/          System boundaries and design constraints
│   ├── decisions/             Accepted and proposed design records
│   ├── research/              Methods, voice, and source-note review
│   ├── licensing-and-distribution.md  Third-party and platform review
│   └── roadmap.md             Incremental delivery plan
├── operations/
│   ├── runbooks/              Operational response procedures
│   └── privacy/               Retention and data-subject procedures
└── tests/
    ├── conversations/         Reviewed dialogue scenarios
    ├── integration/           Cross-boundary behavior
    ├── mediation/             Consent and branch-privacy scenarios
    └── platform/              Unity and VRChat acceptance checks
```

## Ownership rules

- Platform folders translate native input/output to shared contracts; they do
  not fork dialogue policy.
- Services own business behavior behind explicit contracts; services do not
  depend on Unity or VRChat SDK types. For the MVP, implement these as
  modules in one process rather than separate network services.
- `packages/contracts` is the only shared wire-format source. Keep it
  platform-neutral and version changes deliberately.
- `content/sources` records provenance and permissions; only reviewed material
  may enter `content/curated`.
- The silence controller gates generation on attributable evidence; it never
  infers a participant's beliefs or mental state.
- An excerpt or abstention response does not invoke the model gateway; a
  source conflict is handled by a cited comparative response.
- Editorial governance records scope and disagreement but does not claim to
  speak for an entire religious, philosophical, or cultural tradition.
- Mediation is an explicit group feature with participant consent, not an
  autonomous authority hierarchy.
- Tests cover observable guarantees at boundaries, especially policy,
  degradation, and platform constraints.
- Infrastructure definitions and environment-specific configuration are
  intentionally deferred until a measured need and deployment target exist.

## Naming and implementation conventions

Keep code and assets close to the component that owns them. Avoid generic
`common` or `shared` buckets: promote a dependency to `packages` only when at
least two components need the same stable contract or utility. Never commit
credentials, private participant data, model dumps, or unlicensed corpus
material.
