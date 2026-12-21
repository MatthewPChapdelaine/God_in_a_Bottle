# Knowledge service (Canon layer)

Retrieves passages from a bounded, reviewed, licensed corpus and returns
attributed evidence to the orchestrator. “Canon” is an internal name for the
reviewed source library; it does not claim that the library is complete,
authoritative, or accepted by every tradition it covers.

## Proposed subareas

- Source registry and licensing metadata.
- Ingestion and normalization.
- Indexing and retrieval.
- Citation and provenance formatting.
- Scoped interpretive-lens metadata.
- Links to unresolved disputes and materially different readings.
- Removal and re-indexing workflow.

Only curated material may be indexed. Keep primary-source passages distinct
from commentary and summaries. Every returned passage includes stable
provenance sufficient for citation validation. Retrieval failure must be
distinguishable from an empty result.

Do not create a synthetic “totality” by implying comprehensive coverage.
Represent incompatible positions with their own sources and scope; the Canon
layer does not settle disputes. A conflict should be returned as comparative
evidence, not treated as an empty result. A missing source must remain missing
rather than being filled from model memory.

See [content governance](../../docs/architecture/data-safety-and-governance.md)
and the [interpretive-lens policy](../../docs/architecture/interpretive-lenses-and-evidence.md).
