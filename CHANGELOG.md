# Changelog

All notable changes to the Phoenix Linux Agent. Versions follow [Semantic Versioning](https://semver.org/);
while the major version is 0, minor versions may change the node-agent protocol.
Automated dependency updates are not listed.

## [Unreleased]

### Fixed

- A task the broker kept for this device while it was away, sent by an earlier Phoenix Core
  process, is no longer run when the agent reconnects. Tasks now carry the sending Core's
  `coreInstanceId`; the agent drops a task from another Core process without acknowledging or
  running it, and holds one that arrives during a re-registration until the answer says which
  Core it registered with. Tasks without the field (older Core) run as before
  ([Phoenix Core #<ISSUE_NUMBER>](https://github.com/Phoenix-Mesh/phoenix/issues/<ISSUE_NUMBER>)).

### Changed

- The README is shorter and links to the documentation site. The MQTT/TLS setup guide moved to
  https://phoenix-mesh.github.io/guides/linux-agent/; `docs/mqtt-tls.md` now points there.
- `docs/mqtt-tls-validation.md`: step-by-step procedures, with the evidence each one leaves, for
  the four authentication rejections, identity on reconnect, a duplicate task and a replayed
  result; Core's event log as evidence; how to collect and redact a run's evidence. The
  `mosquitto_sub` and `mosquitto_pub` commands now pass Core's password with `-P`: the clients
  have no `--pw-file` option.
- `docs/mqtt-tls-validation.md`: stop the agent with `kill -TERM` so the log keeps its last
  lines; scenario 11 gives the 60 s window for restarting the agent; compress
  `core-session.log` before copying it; three more observed behaviours.

### Validated

- All 14 scenarios of `docs/mqtt-tls-validation.md` on a real Arch Linux machine against
  Phoenix Core 0.3.0 and Mosquitto 2.1.2 over TLS, with an Android 5.1 tablet as the second
  node: the four authentication rejections, identity on reconnect after a graceful stop and
  after `kill -9`, a duplicate task run once, a replayed result ignored, and recovery of an
  interrupted task on the same node and on the tablet. The evidence table is in the runbook;
  raw data in phoenix-research (runs `2026-12-20-validation-01`,
  `2026-12-21-crash-reconciliation-01`, `2026-12-22-linux-matrix-01`,
  `2026-12-22-interruption-recovery-02`).

## [0.3.0] - 2026-10-27

MQTT/TLS node-agent transport ([Phoenix Core #17](https://github.com/Phoenix-Mesh/phoenix/issues/17)).
The HTTP push agent is unchanged, and the agent moved into its own repository with a
Gradle build.

### Validated

- Over MQTT/TLS with the real Core and broker, alone and next to an Android node
  ([Phoenix Core #24](https://github.com/Phoenix-Mesh/phoenix/issues/24)). A machine keeps
  its device id, and so its node identity, when it moves from HTTP to MQTT.

### Added

- MQTT/TLS transport on Eclipse Paho 1.2.5 (#2), implementing the Phoenix MQTT node-agent
  protocol, version 1: registration with a fresh request id and the optional enrollment
  token, a heartbeat every 5 s with real telemetry, task acknowledgement, results that echo
  the attempt id, and re-registration when Core restarts or asks.
- Idempotent task handling: duplicate deliveries are acknowledged, an attempt id is never
  run twice, and a cancelled attempt is skipped or stopped.
- TLS with a PEM CA file and host name verification; broker password and enrollment token
  read from files or environment variables; plain TCP accepted only for a broker on the
  same machine.
- Command line options `--broker`, `--ca`, `--password-file`, `--enrollment-token-file`,
  `--device-id-file`, `--display-name`, `--capability`, `--topic-prefix`,
  `--validation-hold`, `--print-device-id` and `--version`.
- Telemetry read from `/proc` (CPU utilization and available RAM).
- A systemd unit in `deploy/systemd`, a setup guide ([docs/mqtt-tls.md](docs/mqtt-tls.md))
  and a [validation runbook](docs/mqtt-tls-validation.md).
- Gradle build producing one self-contained jar that runs on Java 11 or newer, with unit
  tests and Mosquitto integration tests, and continuous integration.

## [0.2.1] - 2026-10-24

### Added

- Attempt-id fencing: the agent announces the `attempt-id` feature at registration.

## [0.2.0] - 2026-10-24

First release: the Linux node agent over HTTP push. It registers the machine with Phoenix
Core, sends a heartbeat every 5 seconds and executes the tasks Core pushes to its
`POST /execute` endpoint.

[Unreleased]: https://github.com/Phoenix-Mesh/phoenix-linux-agent/compare/v0.3.0...HEAD
[0.3.0]: https://github.com/Phoenix-Mesh/phoenix-linux-agent/compare/v0.2.1...v0.3.0
[0.2.1]: https://github.com/Phoenix-Mesh/phoenix-linux-agent/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/Phoenix-Mesh/phoenix-linux-agent/releases/tag/v0.2.0
