# Platform adapters: Unity and VRChat

Both platforms should present the same entity identity and dialogue policy,
but they have different capabilities and trust boundaries.

## Unity client

The Unity client owns:

- Text entry and, in later increments, optional voice capture.
- Avatar, environment, animation, and response presentation.
- Consent, mute, stop, clear-session, and leave controls.
- Connection status, retry state, and a clearly identified offline fallback.
- Mapping between Unity events and the platform-neutral contracts.
- Explicit selection of any interpretive lens and visible response-mode,
  evidence, and source presentation.
- Opt-in controls before beginning a shared or mediated conversation.

The client must not ship model-provider secrets, privileged service keys, or
authoritative policy logic. Treat all client input and local state as
untrusted. Use a server-issued short-lived session capability if the chosen
transport requires one.

## VRChat world

The VRChat integration is a constrained adapter built with the supported
VRChat SDK and Udon/UdonSharp patterns. The world owns in-world affordances,
participant-facing disclosure, and rendering. It does not host a general
purpose model runtime.

The [current VRChat String Loading documentation](https://creators.vrchat.com/worlds/udon/string-loading/)
describes `VRCStringDownloader.LoadUrl(VRCUrl, UdonBehaviour)`, one string
download every five seconds, a queue, and a default trusted-URL list. A URL
outside that list depends on the participant's **Allow Untrusted URLs**
setting. These constraints make low-latency interactive dialogue uncertain.
This page was checked on 2026-12-21; revalidate it against the SDK version
used for any implementation.
The documentation does not establish that user-entered or dynamically
constructed URLs are required or supported, so verify those details with a
small SDK proof of concept rather than assuming either behavior.

Do not put participant text, identifiers, or secrets in URLs or query
parameters, which can be retained in logs. Do not assume arbitrary HTTP
methods or the same network client available to a standalone Unity app.
Re-check current SDK and world-review requirements before implementation and
release.

Design the adapter around a capability check:

1. **Live request path available and approved:** use a narrowly scoped,
   anonymous, rate-limited request interface with no embedded secrets.
2. **Live request path unavailable or rejected:** provide authored dialogue
   or a clear unavailable interaction; do not silently switch to an
   unapproved proxy or collect participant data elsewhere.

The first VRChat milestone is a technical feasibility spike after the
single-process text prototype and controlled group study. Its outcome should
be recorded as an architecture decision before choosing a production
transport.

Public visibility does not grant permission to create a group dialogue or
share one participant's input with another. In-world mediation needs a clear
consent step, an indication of who can hear the exchange, and a way to leave
without penalty. Do not infer an avatar's identity, belief, or emotional
state from appearance, voice, or behavior.

## Shared adapter contract

At minimum, both adapters need equivalent operations for:

- Start an ephemeral session.
- Submit one text turn and receive a response or explicit failure.
- End or clear the session.
- Read service availability and policy notices.
- Select or change an interpretive lens without implying that the selection
  changes the underlying source record.
- Render source citations, source-only responses, and visible abstentions as
  distinct states.
- Join, decline, or leave group mediation explicitly.

Platform adapters may omit unsupported modalities, but should not change
meaning, safety policy, or participant disclosure. Do not expose user identity
or world identifiers to dialogue services unless a reviewed requirement needs
them.

## Acceptance criteria

- A participant can recognize when the interaction is simulated.
- A participant can end the interaction without sending another turn.
- A network or model failure is visible and does not produce fabricated
  success.
- The same reviewed dialogue scenarios pass on both adapters, except for
  documented platform capability differences.
- Platform approval and SDK constraints are verified against current official
  documentation before any live-service release.
