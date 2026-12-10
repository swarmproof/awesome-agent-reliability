# awesome-agent-reliability — Roadmap

## Ongoing

- Weekly CI dead-link sweep (`link-sweep.yml`) to catch external URL rot promptly.
- Periodic full editorial refresh: staleness check on `maintained` entries, provenance audit, and add/cut pass. Each full refresh lands as a dated `docs(refresh)` commit with a `docs/RESEARCH.md` addendum and updates the *Last full editorial refresh* marker.
- Community PRs welcome — the quality bar and entry grammar live in [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md).

## Later (optional)

- Machine-readable entries (`data/entries.yaml`) as the source of truth, with the README generated from it (see ADR-005).
- A generated, searchable static site with section/tag filters, derived from the same data.
