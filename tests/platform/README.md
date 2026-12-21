# Platform acceptance

Platform checks validate what a participant can observe: disclosure,
accessibility, stop/clear behavior, network failure states, and authored
fallback behavior. They also validate visible response modes and sources,
participant-controlled lens selection, and clear audience/consent controls
for any mediated exchange.

Keep Unity-specific and VRChat-specific constraints separate. Revalidate
VRChat SDK and policy assumptions against current official documentation
before each release candidate. The VRChat feasibility spike should verify the
documented string-download rate and trusted-URL behavior under the exact SDK
version, and must not depend on user-entered URLs or untrusted-URL settings
without explicit review.
