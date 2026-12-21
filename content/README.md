# Content and source material

This area separates material that may be considered for use from material
approved for retrieval. Do not add copyrighted or sensitive source content
until permission and handling have been reviewed.

## Proposed layout

```text
content/
├── sources/       Source register, provenance, and rights records
├── curated/       Reviewed summaries or excerpts permitted for use
├── traditions/    Scoped, reviewed interpretive lenses
└── disputes/      Attributed unresolved disagreements
```

Each source record should capture title, creator, source URL or archive
reference, license or permission basis, reviewer, review date, permitted use,
and removal contact. Keep bulky source corpora outside version control unless
their license explicitly permits repository distribution.

Generated summaries require attribution and review; they do not inherit
permission merely because a model produced them.

Lens and dispute metadata live in separate directories so a participant's
selected perspective cannot rewrite source provenance or erase disagreement.
