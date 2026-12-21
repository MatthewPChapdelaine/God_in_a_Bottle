# Integration tests

Verify contracts and service boundaries using synthetic inputs and controlled
provider fakes. Cover request validation, session expiry, rate limiting,
safety-service failure, model timeout, retrieval failure, evidence-gate
outcomes, citation integrity, and explicit error mapping. Verify that the
model gateway is not called for source-excerpt or abstention modes.

Integration fixtures must not require production credentials or real
participant data.
