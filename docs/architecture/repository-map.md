# Repository map

This scaffold separates platform presentation, shared behavior, curated
knowledge, and operations. Directories are introduced with a README so the
intended ownership is clear before implementation begins.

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
├── services/
│   ├── experience-api/        Client-facing boundary
│   ├── dialogue-orchestrator/ Turn coordination and context
│   ├── model-gateway/         Provider abstraction
│   ├── knowledge-service/     Curated-source retrieval
│   └── safety-service/        Input/output policy checks
├── packages/
│   └── contracts/             Versioned client/service contracts
├── content/
│   ├── sources/               Source register and licensing records
│   └── curated/               Reviewed, attributed knowledge material
├── docs/
│   ├── architecture/          System boundaries and design constraints
│   ├── decisions/             Accepted and proposed design records
│   └── roadmap.md             Incremental delivery plan
├── operations/
│   ├── runbooks/              Operational response procedures
│   └── privacy/               Retention and data-subject procedures
└── tests/
    ├── conversations/         Reviewed dialogue scenarios
    ├── integration/           Cross-boundary behavior
    └── platform/              Unity and VRChat acceptance checks
```

## Ownership rules

- Platform folders translate native input/output to shared contracts; they do
  not fork dialogue policy.
- Services own business behavior behind explicit contracts; services do not
  depend on Unity or VRChat SDK types.
- `packages/contracts` is the only shared wire-format source. Keep it
  platform-neutral and version changes deliberately.
- `content/sources` records provenance and permissions; only reviewed material
  may enter `content/curated`.
- Tests cover observable guarantees at boundaries, especially policy,
  degradation, and platform constraints.
- Infrastructure definitions and environment-specific configuration are
  intentionally deferred until a deployment target is selected.

## Naming and implementation conventions

Keep code and assets close to the component that owns them. Avoid generic
`common` or `shared` buckets: promote a dependency to `packages` only when at
least two components need the same stable contract or utility. Never commit
credentials, private participant data, model dumps, or unlicensed corpus
material.
