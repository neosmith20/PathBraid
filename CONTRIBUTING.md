# Contributing to PathBraid

All contributors, including AI assistants, must follow [AGENTS.md](AGENTS.md) and the [technical security baseline](docs/security-baseline.md).

## Development workflow

1. Confirm the task and acceptance criteria with the repository owner.
2. Review related code, policies, and outstanding issues. Work from the current default branch on a dedicated branch.
3. Explain significant design decisions before implementation; obtain approval for changes to protocols, privilege, dependencies, licenses, or scope.
4. Make small, focused commits with descriptive messages. Preserve unrelated code and existing behavior.
5. Check the staged diff and commit author/committer identities for private information before committing/pushing.
6. Run applicable tests, lint, formatting, security, dependency and build checks. Include failure-path tests and document untested platforms.
7. Open a PR using the repository template. Do not publish sensitive details; use the private reporting process in [SECURITY.md](SECURITY.md).
8. Wait for owner review and approval. Failed required checks must be corrected before merge.

Never claim a feature is complete when its relevant tests have not run. Do not resolve a failing test by deleting it or weakening a safeguard.

## Privacy and attribution

Use the repository owner's GitHub handle only where necessary, or neutral references to the maintainer. Never use the owner's real name or private email, even in authorship metadata, examples, screenshots, logs, generated binaries, release notes, or PR history. Use an approved automation identity or GitHub no-reply address. Do not add private identity strings to public verification rules. Synthetic test data and reserved documentation addresses are preferred; never publish actual credentials, network topology, or private logs.

Review metadata, source, Git history, and any generated artifacts before publication. Report accidental disclosure privately and stop further publication until remediation is approved.

## Continuous integration and quality gates

Before application code is accepted, establish a CI matrix suited to the selected language and supported Windows, Debian and Ubuntu versions:

- Formatting and lint checks, compilation, unit/integration tests, and package/install tests as applicable.
- Dependency and vulnerability scanning, license review, secret scanning, static analysis, and negative-input testing.
- Networking simulation for loss, latency, jitter, reordering, path failure and hostile frames; regression tests for privilege boundaries and route restoration.
- PR CI must use minimum permissions and never expose release credentials or run untrusted code with elevated permissions.
- Any unavailable or failing security/quality gate must be reported, not silently skipped or made green by weakening it.

The repository owner should enable required PR review and passing checks on the default branch, block force pushes and branch deletion, and use protected release tags/environments as appropriate. These settings are repository controls, not automatically activated by this document. Configure actual check names after the workflows exist.

## Official release process

All official Windows and Debian/Ubuntu releases must originate from **this repository's GitHub Actions**, be traceable to an exact approved commit and version tag, and be distributed through [GitHub Releases](https://github.com/neosmith20/PathBraid/releases). No AI-created local binaries, third-party upload sites, external CI artifacts, or manual asset uploads are official releases.

Before any release:

- Obtain owner approval for the release and version; protect approved release tags against modification.
- Compile/package in clean GitHub-hosted or specifically owner-approved GitHub Actions runners with vetted inputs, pinned actions and dependencies, no secrets exposed to untrusted code, and scoped tokens.
- Build, test, and validate the Windows executable/installer and the selected Debian/Ubuntu installation artifacts on their approved platform matrix; test fresh install, upgrade, uninstall, and rollback as applicable.
- Record source commit, build provenance, target architecture, package version, and SHA-256 checksums; define and implement artifact signing and verification before distribution of stable builds.
- Scan generated artifacts and metadata for security issues, secrets, personal identity, and unintended debug/build-path information.
- Publish matching artifacts, checksums, provenance and accurate release notes through the authorized release workflow only after required tests and approval.
- Keep older release artifacts immutable; correct a bad release through a clearly documented new version or withdrawal, not by silently replacing assets.

The owner determines release cadence, supported platforms, package formats, versioning and signing policy. The workflows and signing setup still have to be implemented and validated.
