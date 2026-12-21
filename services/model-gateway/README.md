# Model gateway

Isolates model providers and their operational differences from the dialogue
orchestrator. The gateway owns provider credentials, model configuration,
timeouts, retry policy, output limits, and cost controls.

Provider-specific behavior must not leak into Unity, VRChat, or shared wire
contracts. Log operational metadata only; do not log raw prompts or responses
by default. Model replacement requires regression evaluation against the
versioned conversation scenarios.
