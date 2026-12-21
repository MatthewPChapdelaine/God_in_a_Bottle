# Text research prototype

## Scope

The first executable is one small script/process, with local functions or
modules for source lookup, response-mode selection, safety, and rendering.
There is no database, user account, network service, Unity dependency, or
persistent memory in this prototype.

Use a tiny, human-verified public-domain source set. The exact editions and
traditions are a research decision; do not add a source until its rights and
citation record are complete.

## Required behavior

- Display before interaction that this is an AI-generated fictional
  simulation, not God or a source of revelation.
- Support an explicit participant-selected lens or comparative view.
- Show source disagreements side by side when relevant, with verified
  citations for each position.
- Abstain when a successful search finds no relevant source or the evidence
  does not support the requested claim. A disagreement alone is not an
  abstention reason.
- Report retrieval or policy dependency failures as `unavailable`, never as
  an evidence-based abstention.
- Distinguish exact source excerpts from generated synthesis.
- Use the crisis and age-safety behaviors in the
  [safety design](../../docs/architecture/data-safety-and-governance.md).
- Keep conversation state in memory only and clear it at session end.

The repository remains technology-neutral until an implementation language
is selected. Do not implement the future service folders as network
deployments for this experiment.
