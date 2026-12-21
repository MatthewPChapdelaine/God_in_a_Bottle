# Integration tests

Verify contracts and service boundaries using synthetic inputs and controlled
provider fakes. Cover request validation, session expiry, rate limiting,
safety-service failure, model timeout, retrieval failure, evidence-gate
outcomes, citation integrity, and explicit error mapping. A conflicting
evidence fixture should yield a comparative cited response; an empty but
successful retrieval should yield visible abstention. A retrieval outage
should yield `unavailable`. Verify that the model gateway is not called for
source-excerpt or abstention modes.

Integration fixtures must not require production credentials or real
participant data.
