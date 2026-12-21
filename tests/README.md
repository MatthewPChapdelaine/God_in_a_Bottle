# Verification

Tests are organized around guarantees visible at system boundaries rather
than implementation details.

## Proposed layout

```text
tests/
├── conversations/   Reviewed prompts and expected behavioral properties
├── integration/     Contract and service-boundary tests
├── mediation/       Consent, attribution, and branch-privacy scenarios
└── platform/
    ├── unity/       Client acceptance and offline behavior
    └── vrchat/      SDK feasibility and world interaction checks
```

Test properties, not exact generated prose. Cover explicit failures,
timeouts, safety-service unavailability, session expiry, citation integrity,
conflicting-source comparison, source-missing abstention, crisis and
minor-disclosure handling, and stop/clear controls. Do not use real
participant conversations as fixtures without a documented lawful basis and
privacy review.
