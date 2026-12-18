# Conductor

**Design stage. Architecture documents only: there is no code in this repository yet.**

Conductor is a planned platform for orchestrating multi-agent work: define a workflow of agents and tools, run it with durable state, bounded retries and human checkpoints, and inspect every step afterwards.

This repository holds the design record - architecture, decisions and ADRs - so the reasoning can be reviewed before implementation. If you are looking for working software, see [CodeMind](https://github.com/Tuhin-SnapD/codemind) or [ReconAI](https://github.com/Tuhin-SnapD/reconai).

## What is here

- `docs/architecture/CON-ARCH-001.md` - system architecture.
- `docs/architecture/CON-ARCH-001-REVIEW.md` - a critical review of that architecture, kept rather than deleted.
- `docs/decisions/CON-DEC-001.md` - the first recorded decision.
- `docs/adr/CON-ADR-001.md` ... `CON-ADR-015.md` - fifteen decision records covering execution model, state, tool contracts, isolation, observability and failure handling.

## Status

- Implemented: nothing. No service, no runtime, no deployment.
- Next step: pick the smallest workflow worth running (one agent, two tools, one checkpoint) and build that vertical slice.
- Issues and pull requests are welcome on the design itself.

## License

MIT (no code yet; the documents are shared under the same terms).
