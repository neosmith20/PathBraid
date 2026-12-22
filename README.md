# PathBraid

**Multiple paths. One connection.**

PathBraid is a free, open-source, self-hosted multipath networking project designed to optimize latency, reduce packet loss, and improve connection reliability for games, applications, and everyday network traffic.

## What PathBraid aims to do

- Use multiple available network paths to improve connection resilience.
- Evaluate path quality and adapt to changing latency, jitter, packet loss, and availability.
- Provide a straightforward Windows desktop application with a graphical interface and an easy-to-use installer.
- Provide simple installation and configuration on Debian and Ubuntu for self-hosted infrastructure.
- Keep deployment and administration under the user's control, with secure configuration and access by default.
- Make useful performance and connection information understandable without requiring networking expertise.

PathBraid is intended for use on networks and systems the operator owns or is authorized to use. It is not designed to bypass network access controls, conceal abusive traffic, or evade game/platform rules.

## Project principles

1. **Security and privacy first.** Never trade authentication, encryption, isolation, or safe defaults for convenience or speed.
2. **Reliability second.** Handle degraded paths, outages, malformed traffic, resource pressure, and restarts safely.
3. **Performance third.** Measure real-world results before claiming an improvement.
4. **Ease of use.** Keep installation, updates, connection management, and troubleshooting approachable.
5. **Self-hosted and free.** Avoid mandatory third-party cloud accounts, subscriptions, telemetry, or hosted services.

## Status and platform targets

PathBraid is in initial development. This repository currently establishes the project direction and contribution requirements; it does not yet contain a working networking application or installable releases.

| Target | Intended delivery |
| --- | --- |
| Windows | Desktop GUI and executable installer |
| Debian | Self-hosted component with straightforward installation |
| Ubuntu | Self-hosted component with straightforward installation |

Specific supported OS versions, architecture, implementation language, transport, protocol, privileges, and deployment topology will be documented after design approval and testing. Additional platforms are not commitments.

Multipath networking cannot guarantee lower latency, zero packet loss, higher throughput, seamless failover, or compatibility with every application or network. Outcomes depend on available links, relay placement, congestion, routing, configuration, and workload. PathBraid must not claim benefits that have not been measured.

## Installation and releases

When available, official Windows and Debian/Ubuntu releases will be built in this repository by GitHub Actions and published to [GitHub Releases](https://github.com/neosmith20/PathBraid/releases). Official binaries and packages must not be built, signed, uploaded, or distributed from AI workspaces or other unofficial environments.

There is no installation command or downloadable binary yet. Do not install an unofficial build as if it were an official release.

## Contributing

All human and AI contributors must follow the project rules:

- [AGENTS.md](AGENTS.md): mandatory AI and engineering guardrails.
- [CONTRIBUTING.md](CONTRIBUTING.md): workflow, privacy, review, and release requirements.
- [SECURITY.md](SECURITY.md): responsible vulnerability reporting.
- [Security and reliability baseline](docs/security-baseline.md): technical safeguards and validation requirements.

The project is intended to be open source. A license has not yet been selected; do not assume permission to redistribute or reuse code until a license is committed.

---

**Made with ❤️ in the USA.**
