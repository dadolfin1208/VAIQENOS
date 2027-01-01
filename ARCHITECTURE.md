# Proposed architecture

This is a research hypothesis, not an implemented operating system.

## Layers
1. **Platform:** candidate Linux, FreeBSD or Redox foundation. Evaluate boot, drivers, filesystem, networking, updates, isolation, licensing and upstream maintenance.
2. **System services:** session management, application discovery, configuration and a permission broker using least privilege.
3. **Desktop:** original Rust-first interface, accessible launcher, settings, notifications and responsive VAIQEN visual identity.
4. **Intelligence boundary:** optional assistant provider interface with structured requests, typed capabilities, evidence and audit metadata. A mock provider must work without network access. An assistant must not gain administrative privileges simply by being installed.
5. **Applications:** independently usable utilities with explicitly authorized integrations.
6. **Distributed computing (future):** opt-in workload sharing with authentication, resource quotas, isolation and revocation.

## Design rules
- OS remains usable without AI or internet.
- Local-first data storage; external calls opt-in and visible.
- Privileged operations require policy checks and user approval where applicable.
- Treat network content and assistant output as untrusted data.
- Use VM snapshots and reproducible test images for experimental work.
- No automated access to credentials or private files by default.

## Public/private boundary
Public research may define interoperable contracts, synthetic fixtures and independently developed system utilities. GRANT, NOUS, GreyMatter, ARC, AXIOM and FABRIC internals, private repositories and infrastructure are not included or required. Any future connection to them must be separately authorized.

Architecture decisions must document alternatives, test evidence, risks, upstream licensing and rollback implications.
