# Security and reliability baseline

These are mandatory design and acceptance requirements, not claims about implemented or independently audited capabilities. PathBraid is pre-implementation. Obtain owner approval for the architecture, threat model, protocol, trust boundaries, numerical resource budgets and supported configurations before implementation.

## Threat model and trust boundaries

Assume untrusted networks, active interception/replay, hostile peers, malformed packets, compromised or misconfigured clients, untrusted local input, and failures of individual paths and remote services.

- Document client, relay/server, control plane, GUI, operating-system interfaces, update chain and administrative trust boundaries. Explicitly identify what a relay can observe and what is protected end to end by applications; do not claim anonymity or end-to-end protection beyond the actual design.
- Require peer authentication and authorization before accepting session/path membership or forwarding traffic. Reject spoofed source identities and unauthorized routes. Prevent open relay/proxy behavior and amplification against third parties.
- Use established, maintained cryptographic libraries and protocols. Require authenticated encryption in transit, freshness/replay protection, secure key generation, rotation and revocation. Verify peers/certificates; never silently downgrade or use cleartext fallbacks.
- Do not design custom cryptographic primitives. Specify nonce/counter uniqueness across parallel paths, retransmissions, restarts, and key changes; avoid nonce reuse and replay acceptance.
- Use secure OS credential storage where practical; protect configuration and key files with restrictive permissions. Never expose tokens or secrets in logs, UI screenshots, commands, crash reports, or examples.

## Network data plane

- Parse defensively; validate frame versions, lengths, offsets, IDs, sequence numbers, and payload bounds before allocation or processing. Use checked arithmetic and reject malformed lengths, unexpected transitions, invalid authentication and truncated data.
- Bind each path to its authenticated session; validate source address changes and new path membership. Reject cross-session data, unauthorized destinations and replayed or duplicated packets as appropriate. Bound any replay or reordering window.
- Design MTU/fragmentation behavior and IPv4/IPv6/DNS handling explicitly. Prevent routing loops, leakage or unintended bypass of the selected routing policy; never silently change system-wide routes.
- Make path selection, duplication, congestion adaptation, retransmission and failover behavior explicit. Avoid retransmission storms, oscillation, amplification, path overuse and accidental duplication of application traffic.
- Prevent a single client, path, connection or malformed packet stream from monopolizing shared capacity. Rate-limit authentication, probes and control traffic; enforce fair per-peer and global budgets.
- Do not inspect or record payload content by default. Diagnostics should be opt-in when sensitive, minimal, locally stored and sanitized.

## Control plane and operating system safety

- Separate user-facing GUI and privileged networking components. Run unprivileged wherever possible. Privileged services must expose a narrow authenticated interface with strict input validation and no arbitrary command execution.
- Bind administrative interfaces to local/private scope by default. Require authenticated, encrypted access and least-privilege authorization for any explicitly configured remote administration. No default credentials or public unauthenticated management service.
- Ask for informed consent before changing routing, DNS, firewall rules, drivers or persistence. Minimize scope; record only the state necessary to restore settings. Provide a safe stop, uninstall, rollback, and recovery path.
- Define and test disconnected/degraded behavior and routing-leak protection. An explicit, user-selected fail-open/fail-closed policy must be transparent, safe and recoverable; no silent bypass or permanent lockout.
- Installer/service configuration must not disable endpoint protection, broad firewall protections, driver signing, or OS security features. Use the minimum installation/service privileges and secure file permissions.
- Use safe file and process APIs, protect against path traversal and symlinks as applicable, avoid shell interpolation, and validate configuration at startup and on updates.

## Resource ceilings and failure behavior

The implementation must document numeric defaults, allowed ranges, hard maximums, and per-peer/global budgets for each applicable item below; validate the budget under realistic load and low-resource conditions. Do not let user configuration turn a bounded resource into an unbounded one. Until the architecture is approved, no specific numeric values are committed.

| Resource | Required limit and safe response |
| --- | --- |
| Frames/packets and message bodies | Maximum size; reject oversize/malformed data before allocating |
| Sessions, clients and paths | Per-session, per-peer and global caps; reject excess requests safely |
| In-flight data, queues, caches and replay/reorder state | Limits in bytes and entries; bound residence time; apply backpressure or controlled drop |
| Memory, workers and concurrency | Explicit budgets; bounded tasks and cancellation; avoid allocator/thread exhaustion |
| Handshake/probe/control activity | Rate limits and timeouts; avoid reflection/amplification; limit unauthenticated work |
| Reconnect/retransmission | Deadlines, maximum attempts or bounded rate, capped exponential backoff and jitter |
| Idle state and failed paths | Expiration, resource reclamation and health thresholds; no orphan tasks |
| CPU and bandwidth | Measured operating budgets, fair allocation and overload response |
| Disk, logs and diagnostics | Maximum file size/retention and rotation; no payload logging or unlimited growth |
| Shutdown and recovery | Bounded grace period, cancellation/cleanup and verifiable restoration of owned state |

Test failover and recovery under high latency, jitter, loss, duplication, reordering, fragmentation, path blackholes and flapping. Test a path coming back during active traffic, all paths failing, authentication failures, resource pressure and crash/restart. Repeated failures must not leak resources or corrupt state.

## Verification and release readiness

- Require meaningful automated tests for parsers, authentication, path/session isolation, state transitions, configuration, failure handling, resource ceilings and regression cases.
- Use fuzzing or equivalent malformed-input/property tests for packet and control message parsers, plus static analysis and dependency scanning appropriate to the chosen language.
- Run reproducible networking simulations and controlled A/B baselines for latency (including tail latency), jitter, loss, throughput, failover interruption, CPU/memory and wire overhead. Publish test environment, conditions, version, and limitations; report regressions honestly.
- Test privilege separation, adversarial inputs, path/DNS/IPv6 routing behavior, installation/uninstallation, cleanup, rollback and recovery in authorized Windows and Linux environments.
- Build official artifacts only via the repository's approved GitHub Actions release workflows. Require tests, checksums, provenance, package/installer integrity verification and an approved signing strategy.
- Do not publish a claim that PathBraid prevents all leakage, increases speed universally, provides zero downtime, or is production-ready without supporting evidence.

Security fixes and issues involving secrets or private identities must be reported and handled privately under [SECURITY.md](../SECURITY.md).
