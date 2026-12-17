# Running the Linux agent over MQTT/TLS

This guide now lives on the Phoenix documentation site, where it is kept up to date with the
broker setup, the IP-change procedure and troubleshooting:

- **[Connect a Linux machine](https://phoenix-mesh.github.io/guides/linux-agent/)**: the
  step-by-step setup, by hand and as a systemd service.
- [Linux agent options](https://phoenix-mesh.github.io/reference/linux-agent/): every option,
  the exit codes and the telemetry.
- [My IP address changed](https://phoenix-mesh.github.io/guides/ip-change/): only `--broker`
  changes on the machine.
- [Error messages](https://phoenix-mesh.github.io/troubleshooting/error-messages/#android-and-linux-agents):
  what each line the agent prints means.
- [Security model](https://phoenix-mesh.github.io/concepts/security/): what each layer protects.

In short: print the device id with `--print-device-id`, create a broker account with that id,
keep the broker password and enrollment token in files only you can read, and start the agent
with `--broker`, `--ca`, `--password-file` and `--enrollment-token-file`.
