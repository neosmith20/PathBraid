# Security policy

PathBraid is at the initial development stage. There are currently no supported production releases, and no security audit or assurance claim has been made.

## Report a vulnerability privately

Do not post exploitable details, credentials, packet captures, private network information, or personal identifiers in a public issue, PR, or comment.

Use the repository's [Security Advisories page](https://github.com/neosmith20/PathBraid/security/advisories/new) if private vulnerability reporting is enabled. If that option is unavailable, request a private contact channel from the maintainer without including technical details or sensitive information in public. Do not guess or publish a personal contact address.

A useful private report includes:

- A concise description and affected version/commit.
- Preconditions, impact, and minimal steps to reproduce in an authorized test environment.
- Relevant sanitized logs or synthetic test cases.
- Suggested mitigations, if known, and safe contact details supplied voluntarily by the reporter.

Allow the maintainer time to investigate and coordinate a fix and disclosure. No response-time commitment or bounty program is currently established.

## In-scope concerns

Authentication and authorization, cryptography, packet handling, session isolation, path validation, routing/traffic leakage, privilege boundaries, resource exhaustion, installer/update integrity, and exposure of secrets or private information are particularly important.

Only test systems you own or have explicit authorization to test. Do not access user data, interrupt third-party services, or exploit real systems.

See [docs/security-baseline.md](docs/security-baseline.md) for mandatory engineering requirements and [AGENTS.md](AGENTS.md) for contributor boundaries.
