# Operations

Operational procedures must exist before a public pilot. Keep infrastructure
provider-specific deployment details out of this scaffold until a hosting
target is selected.

## Proposed layout

```text
operations/
├── runbooks/
│   ├── service-outage.md
│   ├── harmful-output-report.md
│   └── credential-rotation.md
└── privacy/
    ├── data-inventory.md
    ├── retention-and-deletion.md
    └── access-review.md
```

Observability should start with availability, latency, error category, policy
version, and cost metrics. Avoid raw dialogue, voice, or stable participant
identifiers in logs. Define alert ownership and a global disable path before
enabling public traffic.
