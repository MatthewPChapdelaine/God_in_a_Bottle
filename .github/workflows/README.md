# Workflow design

Add CI only when the corresponding implementation and deterministic checks
exist. The intended workflow stages are:

1. Validate Markdown links and formatting.
2. Validate shared contract schemas and compatibility.
3. Run service unit and boundary tests.
4. Run platform checks when a Unity or VRChat change is present.

Workflows must not expose secrets to untrusted pull-request code or deploy,
publish a world, ingest source material, or modify safety policy without an
explicit human approval gate.
