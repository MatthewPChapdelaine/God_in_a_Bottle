# Roadmap

The research goal is an expressive public encounter with a bounded, cited
archive of human thought about the divine. The MVP tests whether that encounter
is understandable and useful; it does not attempt to encode “all literature”
or build an autonomous celestial hierarchy.

## 0. Clean research foundation

- Establish a verified source-record format and a small, rights-checked
  public-domain corpus.
- Finalize the sample voice, visible AI/simulation disclosure, and safety
  responses before participant testing.
- Obtain ethics review and define adult-only initial research procedures.
- Keep the root README as the repository landing page; treat raw update
  documents as source notes, not canonical technical requirements.

**Exit:** every test source has an edition, exact locator, rights status, and
human verification record; research materials distinguish evidence from
interpretation.

## 1. Single-process text prototype

- Build one small script/process with local modules for retrieval,
  evidence-aware responses, safety, and source display.
- Use a tiny source set rather than comprehensive corpus ingestion.
- When sources conflict, present the disagreement with verified citations;
  abstain only when a successful search finds no relevant evidence or the
  evidence does not support the requested claim. Report retrieval outages as
  unavailable, not as abstention.
- Keep sessions ephemeral, avoid external services, and do not retain raw
  conversation by default.
- Validate the ten sample exchanges with synthetic prompts and focused
  human review.

**Exit:** source excerpts are exact, generated claims link to verified
records, conflicting sources remain visible, and crisis/age-safety cases use
the documented safe response.

## 2. Small, private group study

- After individual behavior is stable, test a consent-based shared exchange
  in a controlled text environment.
- A platform such as Discord is only an option after its API, privacy,
  moderation, age, and retention terms are reviewed; it is not an MVP
  dependency.
- Measure source comprehension and participant control, not belief change or
  perceived supernatural authority.

**Exit:** participants understand the entity is simulated, can distinguish
source from synthesis, and can decline or leave without penalty.

## 3. Unity and VRChat feasibility

- Add a Unity presentation adapter after the text interaction demonstrates
  value.
- Verify current VRChat SDK behavior and policy in a small isolated spike.
- Account for the documented `VRCStringDownloader` rate limit and trusted URL
  behavior; do not assume it supports low-latency interactive API traffic.
- Record a go/no-go for live VRChat dialogue; retain an authored fallback.

**Exit:** a tested transport, privacy model, and platform approval path exist.

## 4. Expand only when justified

- Add new source collections and lenses through rights and editorial review.
- Add deployable service boundaries only when measured load, reliability, or
  security requirements justify extraction from the single process.
- Consider richer public mediation only after the private group study and
  moderation plan succeed.

**Exit:** each expansion has an evaluation result, named owner, maintenance
plan, and a documented reason it belongs in the project.
