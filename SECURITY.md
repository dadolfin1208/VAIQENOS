# Security and privacy

VAIQENOS is an early-stage research project. There are no supported production releases or official installation images yet.

## Reporting vulnerabilities
Do not post exploitable vulnerability details, credentials, private user information or live infrastructure details in a public issue. Contact the project maintainer privately via barry@vaiqen.com, with the subject "VAIQENOS security report". Include the affected public component, version, impact and a minimal sanitized reproduction. Avoid testing on systems you do not own or have explicit permission to test.

No bug bounty or response-time guarantee is currently offered.

## Development safeguards
- Keep experiments in isolated virtual machines; use disposable data.
- Require least privilege, explicit authorization, resource limits and auditable external actions.
- Validate inputs and treat downloaded content and assistant output as untrusted.
- Never embed secrets or private infrastructure identifiers in public code or logs.
- Review dependency origin, licenses and supply-chain risks before importing code.
- Publish known limitations, recovery procedures and verified checksums before distributing experimental images.

The public project must not depend on access to proprietary VAIQEN intelligence, private networks or production systems.
