<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://phoenix-mesh.github.io/brand/mark-for-dark.svg">
    <img src="https://phoenix-mesh.github.io/brand/mark-for-light.svg" alt="Phoenix" width="64">
  </picture>
</p>

<h1 align="center">Phoenix Linux Agent</h1>

<p align="center">
  Turns a Linux machine into a node of a <a href="https://github.com/Phoenix-Mesh/phoenix">Phoenix</a> edge cluster.
</p>

<p align="center">
  <a href="https://github.com/Phoenix-Mesh/phoenix-linux-agent/actions/workflows/ci.yml"><img src="https://github.com/Phoenix-Mesh/phoenix-linux-agent/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://github.com/Phoenix-Mesh/phoenix-linux-agent/releases/latest"><img src="https://img.shields.io/github/v/release/Phoenix-Mesh/phoenix-linux-agent" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/Java-11%2B-orange" alt="Java 11+">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-blue" alt="License: Apache-2.0"></a>
  <a href="https://phoenix-mesh.github.io/guides/linux-agent/"><img src="https://img.shields.io/badge/docs-phoenix--mesh.github.io-e8581f" alt="Documentation"></a>
</p>

---

The agent registers the machine with Phoenix Core, reports its resources every five seconds,
and runs the tasks Core sends it. Placement, health, timeouts and retries are decided by Core;
the agent reports and executes. It is a single jar that runs on Java 11 or later.

| Transport | Since | How it connects |
| --- | --- | --- |
| **MQTT/TLS** | v0.3.0 | One outbound TLS connection to the broker; Core pushes work through it. Recommended. |
| **HTTP push** | v0.2.0 | Core calls the agent's `POST /execute` endpoint. |

**Documentation: [Connect a Linux machine](https://phoenix-mesh.github.io/guides/linux-agent/)**
· [Options](https://phoenix-mesh.github.io/reference/linux-agent/)
· [Error messages](https://phoenix-mesh.github.io/troubleshooting/error-messages/#android-and-linux-agents)

## Quick start (MQTT/TLS)

You need a Phoenix Core with MQTT enabled and its Mosquitto broker
([set up the broker](https://phoenix-mesh.github.io/guides/broker/)).

1. Download `phoenix-linux-agent-v0.3.0.jar` from the
   [latest release](https://github.com/Phoenix-Mesh/phoenix-linux-agent/releases/latest).
2. Print this machine's device id. It is also its broker user name:

    ```bash
    java -jar phoenix-linux-agent-v0.3.0.jar --print-device-id
    ```

3. On the control node, create the broker account with Core's `add-device.sh` for that id.
4. Save the broker password and Core's enrollment token in files only you can read, and copy the
   broker's `ca.pem`, for example to `~/.phoenix/`.
5. Start the agent:

    ```bash
    java -jar phoenix-linux-agent-v0.3.0.jar \
        --broker 192.168.1.20 \
        --ca ~/.phoenix/ca.pem \
        --password-file ~/.phoenix/broker-password \
        --enrollment-token-file ~/.phoenix/enrollment-token
    ```

It prints `Connected to the broker.`, then `Registered with Phoenix Core: node …`, and a
heartbeat every five seconds. To run it as a service, use the unit in
[`deploy/systemd`](deploy/systemd/phoenix-linux-agent.service); the
[guide](https://phoenix-mesh.github.io/guides/linux-agent/#run-it-as-a-service) has the steps.

For HTTP push (v0.2): `java -jar phoenix-linux-agent-v0.3.0.jar http://<core>:8080 9090`.

## Compatibility

| Agent | Phoenix Core | Transports |
| --- | --- | --- |
| v0.3.0 | v0.3.x | MQTT/TLS (protocol v1), HTTP push |
| v0.3.0 | v0.2.0, v0.2.1 | HTTP push |
| v0.2.1 | v0.2.0, v0.2.1 | HTTP push |

## Validating a Linux node

[docs/mqtt-tls-validation.md](docs/mqtt-tls-validation.md) is the runbook for Phoenix issue
[#24](https://github.com/Phoenix-Mesh/phoenix/issues/24): every scenario of the test matrix, the
commands to run and the log lines to expect. The recorded results are on the site:
[See it running](https://phoenix-mesh.github.io/start/see-it-running/#what-the-run-proved).

## Known limitations

- Tasks run one at a time, and `Monte-Carlo-Pi` is the only workload.
- Energy cost is a fixed heuristic, and network latency is the registration round trip.
- Handled attempt ids are kept in memory, so duplicate suppression doesn't survive an agent
  restart (Core still ignores a second result).

## Building from source

Requires JDK 17 or later to build. The jar runs on Java 11 or later.

```bash
./gradlew build          # compiles, runs the tests, builds the jar
java -jar build/libs/phoenix-linux-agent-v0.3.0.jar --help
```

The Mosquitto integration tests run when `mosquitto`, `mosquitto_passwd` and `openssl` are
installed, and are skipped otherwise.

```text
src/main/java/com/phoenix/linuxagent/
    Main.java                 command line: chooses the transport
    LinuxNodeAgent.java       HTTP push agent (v0.2)
    mqtt/                     MQTT/TLS agent: protocol, Paho link, TLS, telemetry
src/test/java/                unit tests and Mosquitto integration tests
deploy/systemd/               service unit
docs/                         validation runbook
```

See [CONTRIBUTING.md](CONTRIBUTING.md) and the [CHANGELOG](CHANGELOG.md).

## Related repositories

- [Phoenix Core](https://github.com/Phoenix-Mesh/phoenix): the orchestrator.
- [Phoenix Android Agent](https://github.com/Phoenix-Mesh/phoenix-android-agent): the Android node agent.
- [Documentation site](https://github.com/Phoenix-Mesh/phoenix-mesh.github.io).

## License

This project is licensed under the [Apache License, Version 2.0](LICENSE).
