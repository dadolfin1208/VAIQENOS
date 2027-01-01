# VAIQENOS development roadmap

Status: proposed, community research phase. Milestones are acceptance gates, not release dates.

| Milestone | Scope | Exit criteria |
|---|---|---|
| M0 — Foundation | Charter, community policies, licensing evaluation, issue backlog | Maintainer approves scope and license; public contribution boundaries documented |
| M1 — Platform evaluation | Compare Linux, FreeBSD and Redox; optionally evaluate other Unix-like systems | Reproducible comparative reports, license compatibility and a documented architecture decision |
| M2 — Desktop prototype | Rust-first session shell, launcher, settings and accessibility | Isolated VM prototype; keyboard navigation; responsive UI; resource measurements |
| M3 — Intelligence services | Public, provider-neutral interfaces for assistants, permissions and audit | Mock provider works; explicit consent; denied operations tested; no proprietary dependencies |
| M4 — Bootable prototype | Build and package repeatable experimental images | VM boots; documented installation and recovery; checksums; isolation verified |
| M5 — Community alpha | Hardware checks, usability, independent security review | Published limitations, reproducible installer, supported hardware matrix and release approval |

## Principles
- Prioritize stability, data ownership, accessibility and modest hardware requirements.
- Prefer Rust for new user-space components when technically suitable; do not rewrite mature components merely for language purity.
- Evaluate existing operating-system foundations before selecting one.
- Require verifiable evidence, not benchmark claims without reproducible methods.
- Keep proprietary VAIQEN intelligence and production infrastructure outside this repository.

No kernel, release date or minimum hardware requirement has been finalized.
