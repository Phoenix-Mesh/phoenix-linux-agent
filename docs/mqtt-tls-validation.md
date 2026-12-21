# Validation: Linux node-agent over MQTT/TLS

This runbook validates the Linux agent end to end on a **real Linux machine**
against the **real Phoenix Core** and a **real Mosquitto broker** over TLS. It
covers the 14 scenarios of the issue's test matrix and says what evidence to
record for the PR.

The scenarios were rehearsed with the real Core, the shipped broker
configuration and ACL, this agent's jar, and the Android agent as a second
node. The expected lines below are taken from that run.

## Setup

**Control node** (laptop or server):

1. Mosquitto from Phoenix Core's `deploy/mosquitto` (TLS listener on 8883,
   loopback listener for Core on 1883, shipped ACL, `allow_anonymous false`).
   The certificate must include the name or IP the Linux machine connects to
   (see [mqtt-tls.md](mqtt-tls.md)).
2. Phoenix Core (from `./gradlew installDist`) with MQTT, an enrollment token
   and the event log on, inside `script` so the console is recorded too:

    ```bash
    RUN=2026-12-20-validation-01                  # run id in phoenix-research's record
    EV=~/phoenix-runs/$RUN && mkdir -p "$EV"
    script -f "$EV/core-session.log"              # then, inside it:
    env JAVA_OPTS="-Dphoenix.advertiseAddress=192.168.1.39 \
      -Dphoenix.mqtt.url=tcp://127.0.0.1:1883 \
      -Dphoenix.mqtt.username=phoenix-core \
      -Dphoenix.mqtt.passwordFile=$HOME/.phoenix/core-broker-password \
      -Dphoenix.mqtt.enrollmentTokenFile=$HOME/.phoenix/enrollment-token \
      -Dphoenix.eventLog=$EV/events.jsonl" \
      ./build/install/phoenix/bin/phoenix
    ```

    Quit Core with `Q` at the end, so the event log ends with `log.closed`.
    The event log is the strongest evidence: every registration, node state
    change and attempt phase, with timestamps and attempt ids
    ([format](https://phoenix-mesh.github.io/reference/event-log/)).

**Linux machine** (a second machine is best; the control node itself works
too): Java 11 or newer, `phoenix-linux-agent-v0.3.0.jar`, `ca.pem`, and the
broker password and enrollment token in files ([mqtt-tls.md](mqtt-tls.md)).
The commands below are bash. Each setting is a variable, so a scenario can
change one of them:

```bash
JAR=~/phoenix/phoenix-linux-agent-v0.3.0.jar
BROKER=192.168.1.39                               # an address in the broker certificate
CA=~/.phoenix/ca.pem PW=~/.phoenix/broker-password TOKEN=~/.phoenix/enrollment-token
agent() {
  java -jar "$JAR" --broker "$BROKER" --ca "$CA" --password-file "$PW" \
    --enrollment-token-file "$TOKEN" "$@"
}
agent 2>&1 | tee "$EV/agent-session.log"
```

On the control node, to watch every message to and from the machine. The
session tokens it shows must not go into the PR or the research record (see
[Collecting the evidence](#collecting-the-evidence)):

```bash
DEV=$(java -jar "$JAR" --print-device-id)        # on the Linux machine; copy it here
CORE_PW=$(cat ~/.phoenix/core-broker-password)
watch_device() { mosquitto_sub -h 127.0.0.1 -p 1883 -u phoenix-core -P "$CORE_PW" \
                   -t "phoenix/v1/nodes/$DEV/#" -v; }
watch_device | tee "$EV/broker-messages.log"
```

and the broker's own log (Arch and Debian run Mosquitto as a systemd unit):

```bash
journalctl -u mosquitto -f -o short-iso | tee "$EV/broker.log"
```

Dispatch **one task at a time** (press `D`, wait for the result). A node
reserves its CPU for a running task, so tasks dispatched together on a single
node wait in Core's queue and complete one after another; that is correct,
but makes the logs harder to read.

### Reading the event log

`jq` answers most questions about a run. For example:

```bash
E=$EV/events.jsonl
jq -c 'select(.type=="node.registered") | {ts, node, name, reconnect}' $E
jq -c 'select(.type=="node.state") | {ts, node, from, to, cause, silentMs}' $E
jq -c 'select(.task=="task-003") | {seq, type, attempt, attemptId, node, outcome, reason}' $E
```

## Scenarios

Record the outcome of each in the [evidence table](#evidence-for-the-pr).

### 1. MQTT/TLS connection

Start the agent.

- Agent: `Trusting the broker CA CN=…`, `Connecting to ssl://broker.lan:8883 as linux-… (TLS)...`,
  then `Connected to the broker.`
- Broker log: `New client connected from <ip>:<port> as linux-… (p2, c0, k30, u'linux-…').`
  (`c0`: persistent session; `u'…'`: the broker user is the device id.)

### 2. Authentication: unauthorized connections are rejected

Run this **first, against a freshly started Core**, before the machine has
ever registered with it: then "no node was created" is visible both in the
console and in the event log.

Four separate rejections, each with its own evidence. Before each, note the
time (`date -u +%T`); after each, the agent must have **exited** on its own
with exit code **1**. `${PIPESTATUS[0]}` is the agent's exit code, not
`tee`'s.

| Case                                           | Prepare                                                                                                                                                                                                                                                                                                     | Run                                                                                                |
| ---------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| a. wrong broker password                       | `printf 'not-the-password\n' > /tmp/wrong-pw; chmod 600 /tmp/wrong-pw`                                                                                                                                                                                                                                      | `PW=/tmp/wrong-pw agent 2>&1 \| tee "$EV/02a-wrong-password.log"; echo "exit ${PIPESTATUS[0]}"`    |
| b. CA that did not sign the broker certificate | `openssl req -x509 -newkey rsa:2048 -nodes -days 1 -subj /CN=not-phoenix-ca -keyout /tmp/other-ca.key -out /tmp/other-ca.pem`                                                                                                                                                                               | `CA=/tmp/other-ca.pem agent 2>&1 \| tee "$EV/02b-other-ca.log"; echo "exit ${PIPESTATUS[0]}"`      |
| c. broker address not in the certificate       | List the names in the broker certificate: `openssl s_client -connect $BROKER:8883 -CAfile ~/.phoenix/ca.pem </dev/null 2>/dev/null \| openssl x509 -noout -ext subjectAltName`. Pick an address that reaches the broker but is **not** listed: `127.0.0.1` on the control node, or the machine's host name. | `BROKER=127.0.0.1 agent 2>&1 \| tee "$EV/02c-wrong-host.log"; echo "exit ${PIPESTATUS[0]}"`        |
| d. wrong enrollment token                      | `openssl rand -hex 24 > /tmp/wrong-token; chmod 600 /tmp/wrong-token`                                                                                                                                                                                                                                       | `TOKEN=/tmp/wrong-token agent 2>&1 \| tee "$EV/02d-wrong-token.log"; echo "exit ${PIPESTATUS[0]}"` |

Expected, per case:

| Case | Agent (last lines)                                                                                                     | Broker log (`broker.log`)                                                                                   | Core                                                                     |
| ---- | ---------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| a    | `Could not connect to the broker: the broker refused this device's user name or password`, `Giving up: …`, exit 1      | `Client linux-… disconnected, not authorised.`                                                              | nothing                                                                  |
| b    | `Could not connect to the broker: TLS failed: the broker certificate is not trusted (check the CA file)`, exit 1       | an OpenSSL error from the handshake (`certificate unknown` or similar); no `New client connected … linux-…` | nothing                                                                  |
| c    | `Could not connect to the broker: the broker certificate does not match the host name in ssl://127.0.0.1:8883`, exit 1 | a handshake error, no `New client connected … linux-…`                                                      | nothing                                                                  |
| d    | `Phoenix Core refused the registration: enrollment_rejected`, exit 1                                                   | `New client connected … as linux-… (… u'linux-…')`: the broker accepted the device, Core refused it         | `[MQTT] Rejected registration from linux-… refused: enrollment_rejected` |

After all four, show that Core created **no** node:

- Console: the **NODES** panel has no entry for the machine (screenshot).
- Event log: `jq -c 'select(.type=="node.registered")' $E` prints nothing.

Then restore the variables (`BROKER`, `CA`, `PW`, `TOKEN`) and continue with
scenario 1.

### 3. Registration: one stable Phoenix node

- Agent: `Registered with Phoenix Core: node <nodeId> (device linux-…, registration round trip 50.2 ms, heartbeat every 5 s).`
- Core: `[MQTT] Device registered: <name> nodeId=<nodeId> (LINUX, linux)`.
- Core console: exactly **one** entry for the machine.

If the machine ran the HTTP agent against this Core before, Core keeps its
node instead: `[MQTT] Device linux-… registered again as node <same nodeId> (moved from http to MQTT); new session`.

### 4. Telemetry reaches Phoenix

Core's node panel shows the machine with its real values. In the rehearsal:
`class=LINUX state=ONLINE ramMb=6315 cpu=2.8 active=0 latencyMs=50.2 energy=4.5`.
The agent logs each heartbeat, for example
`Heartbeat sent: cpu=2.8% freeRam=6315MB activeTasks=0 queued=0 rtt=50.2ms energy=4.5`.

Compare with `top`/`free -m` on the machine: CPU and available RAM match.
Latency is the measured registration round trip; energy is the fixed
heuristic 4.5.

### 5. The node stays healthy while heartbeats arrive

Leave it running for 2 minutes. Core keeps the node `ONLINE`, and no
`[NodeHealthMonitor]` line mentions it.

### 6, 7, 8. Task delivery, execution, correlation by taskId

Press **D** in the Core console (repeat a few times, one at a time).

- Agent: `Received task task-001 (attempt 1, id ce3dac51), executing Monte-Carlo (samples=2000000)...`
  then `Task task-001 done: Computed Monte-Carlo pi ~= 3.139828 (31ms)`.
- Core: `[Lifecycle] task-001 ACCEPTED (attempt 1, id ce3dac51, fencing ENFORCED)`,
  `ACCEPTED -> DELIVERED`, `DELIVERED -> STARTED`, `STARTED -> COMPLETED`,
  `[MQTT] Result received: task=task-001 status=SUCCESS from linux-…`.
- `mosquitto_sub`: `down/task`, then `up/ack`, `up/started`, `up/result`, all
  with the same `taskId` and `attemptId`.

### 12, 13. Duplicate task, duplicate result

The claim: a task delivered twice runs **once**, and a result reported twice
completes the task **once**. Core's account may publish on every topic, so
both duplicates can be produced through the broker.

**12 and 13a: the same task delivered again.** Capture the next task as Core
sends it, let it complete, then deliver the captured copy again:

```bash
mosquitto_sub -h 127.0.0.1 -p 1883 -u phoenix-core -P "$CORE_PW" \
  -t "phoenix/v1/nodes/$DEV/down/task" -C 1 -q 1 > /tmp/task.json &
# press D in the Core console and wait for SUCCESS, then:
jq -r '.taskId, .attemptId' /tmp/task.json            # note both
mosquitto_pub -h 127.0.0.1 -p 1883 -u phoenix-core -P "$CORE_PW" \
  -t "phoenix/v1/nodes/$DEV/down/task" -q 1 -f /tmp/task.json
```

- Agent: `Duplicate delivery of task task-00N (attempt id 07b8f670): result sent again, not executed twice.`
  `grep -c 'Received task task-00N ' "$EV/agent-session.log"` prints `1`.
- Core: `[MQTT] Dropping ack for task-00N: attempt … is not pending` and
  `[MQTT] Dropping result for task-00N: attempt … is not pending`; the
  **TASKS** panel shows the task once.

**13b: a result replayed on its own.** This is the duplicate result without
a duplicate task, for example a late copy from the network. Capture the next
result as the agent sends it, then publish it again:

```bash
mosquitto_sub -h 127.0.0.1 -p 1883 -u phoenix-core -P "$CORE_PW" \
  -t "phoenix/v1/nodes/$DEV/up/result" -C 1 -q 1 > /tmp/result.json &
# press D and wait for SUCCESS, then:
mosquitto_pub -h 127.0.0.1 -p 1883 -u phoenix-core -P "$CORE_PW" \
  -t "phoenix/v1/nodes/$DEV/up/result" -q 1 -f /tmp/result.json
```

Core: `[MQTT] Dropping result for task-00N: attempt … is not pending`. The
agent logs nothing: the replay never reaches it.

Event log evidence for both, with the task id and attempt id noted above:

```bash
T=task-00N
jq -c --arg t $T 'select(.task==$t) | {seq, type, attemptId, outcome}' $E
jq -s --arg t $T '[.[] | select(.task==$t) | .type] | group_by(.) | map({(.[0]): length}) | add' $E
```

Expected counts: `attempt.dispatched`, `attempt.acked`, `attempt.started`,
`attempt.finished` and `task.finished` **1 each**, all with the same
`attemptId`: the duplicates changed nothing.

The files in `/tmp` hold a session token. Don't commit them.

### 9. Disconnect: the lifecycle follows Core's health policy

Do **a**, then **b**.

- **a. Graceful stop.** `kill -TERM <pid>` from another terminal. Agent: `Stopping...`,
  `Agent stopped.` (`Ctrl+C` also stops the agent gracefully, but in the
  `agent | tee` pipeline it stops `tee` too, so those two lines never reach the log.)
- **b. The process dies.** `kill -9 <pid>`. The broker publishes the agent's
  last will.

In both cases Core logs `[MQTT] Device linux-… disconnected from the broker`,
which changes **no** node state by itself, and decides from heartbeats:

- `[NodeHealthMonitor] No heartbeat from <name> in 24s -> DEGRADED`
- `[NodeHealthMonitor] No heartbeat from <name> in 64s -> OFFLINE`

**c. Network loss** (optional): unplug the machine's network, or freeze the
agent with `kill -STOP <pid>`, for more than 60 s. The broker drops the
connection after 1.5 × the 30 s keep-alive and publishes the last will; Core
moves the node to `DEGRADED` and `OFFLINE` as above.

### 10. Reconnect: the existing node identity is restored

The claim: after a stop or a loss of connection, the machine comes back as
the **same** device and the **same** Phoenix node, and Core holds **one**
record for it. Record the identities first:

```bash
java -jar "$JAR" --print-device-id | tee "$EV/10-device-id-before.txt"
grep 'Registered with Phoenix Core' "$EV/agent-session.log" | tail -1   # node id before
```

Then three variants, each after its scenario 9 counterpart. For **a** and
**b**, wait until Core shows the node `OFFLINE` (just over 60 s) before
starting the agent again, so the record has really been through `OFFLINE`.

| Variant                        | Do                                      | Agent                                                                                               | Core console                                                                                                           |
| ------------------------------ | --------------------------------------- | --------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| a. after a graceful stop (9a)  | `agent 2>&1 \| tee "$EV/10a-agent.log"` | `Registered with Phoenix Core: node <same nodeId>`                                                  | `[MQTT] Device linux-… registered again as node <same nodeId>; new session`, then `[Registry] Node <nodeId> -> ONLINE` |
| b. after `kill -9` (9b)        | same, to `10b-agent.log`                | same                                                                                                | same                                                                                                                   |
| c. after a frozen process (9c) | `kill -CONT <pid>`                      | `Broker connection lost: …; reconnecting...`, `Reconnected to the broker.`; **no** new registration | `[Registry] Node <nodeId> -> ONLINE`, no `registered again`                                                            |

Evidence for all three:

```bash
java -jar "$JAR" --print-device-id | tee "$EV/10-device-id-after.txt"
diff "$EV/10-device-id-before.txt" "$EV/10-device-id-after.txt" && echo "same device id"
# one registration in this Core run, however often the machine came back:
jq -c 'select(.type=="node.registered") | {ts, node, name}' $E
# the same node id went OFFLINE and came back ONLINE because its heartbeats resumed:
jq -c 'select(.type=="node.state") | {ts, node, from, to, cause}' $E
```

Over MQTT, Core keeps the node of a device that registers again, so the event
log has exactly **one** `node.registered` for the machine, and each return is a
`node.state` with `"to":"ONLINE","cause":"heartbeat-resumed"` for the same
`node`. The **NODES** panel shows one entry (screenshot). Press **D**: the
task's `attempt.dispatched` names the same `node`.

### 11. Task interruption: the existing recovery path is invoked

1. Stop the agent and start it again with `--validation-hold 30`. It logs
   `Validation hold: every task waits 30 s after it started. Use only for validation runs.`
2. Press **D**. Agent: `Received task task-00N (attempt 1, …)` and
   `Holding task task-00N for 30 s before executing (validation hold)...`
3. While it holds, `kill -9` the agent: the task dies after `ack` and `started`.
4. Core, about 12 s after the start (`phoenix.taskTimeoutSeconds`):
    - `[Lifecycle] task-00N STARTED -> FAILED`
    - `[Recovery] Task task-00N failed on <name> reason=EXECUTION_TIMEOUT`
    - `[Recovery] Node <name> failed task task-00N -> DEGRADED`
    - with no other eligible node: `[Recovery] task-00N WAITING: no eligible alternative after 1 attempt(s)`
5. Within **60 s** of `WAITING`, start the agent again **without** the hold.
   (After 60 s Core gives up: `[Recovery] task-00N gave up: no eligible node within 60s`,
   and `task.finished` has `"reason":"NO_ELIGIBLE_NODE"`.) Core re-places the pending
   task as **attempt 2**:
    - `[Lifecycle] task-00N ACCEPTED (attempt 2, id feacc815, fencing ENFORCED)` … `STARTED -> COMPLETED`
    - `[Recovery] task-00N recovered -> SUCCESS on <name>`
    - Agent: `Received task task-00N (attempt 2, id feacc815), …` then `Task task-00N done: …`

With another node registered (scenario 14), step 4 re-places the task on that
node instead. Either way the decision is Core's recovery manager, not the
agent's: the agent never retries anything.

### 14. Multi-node: Linux and Android together

Connect an Android phone with the
[Android agent](https://github.com/Phoenix-Mesh/phoenix-android-agent) over
MQTT/TLS to the same Core, then press **D** several times, one at a time.

- Core console: **two** nodes, `class=LINUX` and `class=ANDROID`, both `ONLINE`.
- Tasks complete on both: `[TUI] task-00N -> SUCCESS on <linux name>` and
  `… on <phone>`, placed by the same scheduler from the same telemetry (the
  phone reports CPU as unknown, the Linux machine its real load).
- Stopping one node takes only that node through `DEGRADED` and `OFFLINE`.

### Also observed (not in the matrix)

- **Agent started before Core:** `No answer from Phoenix Core yet; sending the registration again.`
  every 10 s, then `Registered with Phoenix Core` as soon as Core is up.
- **Core restarted:** `Phoenix Core is offline; waiting for it to return.`,
  then `Phoenix Core restarted (instance a872313a); registering again.`
  and a new registration, without restarting the agent. Core keeps its node
  registry in memory, so the restarted Core assigns a new node id.
- **Messages from an earlier Core:** the agent's broker session is persistent, so
  a task or cancellation that an earlier Core sent while the machine was away is
  delivered when it reconnects, even to a different Core run. The agent holds
  tasks until registration answers and drops them when registration is refused;
  `Phoenix Core cancelled task … (…, node_offline)` right after connecting is
  harmless. Such a task is not in the current Core's event log.
- **A duplicate acknowledgement is answered with a cancellation:** after a
  duplicate task, Core drops the ack and result (`not pending`) and the agent logs
  `Phoenix Core cancelled task task-00N (attempt id …, stale_attempt)`.
- **A timed-out retry goes to the same node:** with a single node, the next
  heartbeat (within a second) clears the `DEGRADED` that the timeout set, so
  Core places attempts 2 and 3 on the same node and the task ends `FAILED` with
  `EXECUTION_TIMEOUT` after three attempts.

## Collecting the evidence

Put everything for one run in `$EV` and copy it into phoenix-research as
`data/raw/<run id>/`, with an entry in `record/record.md`. Before copying,
remove session tokens and passwords:

```bash
sed -i -E 's/"(sessionToken|password|enrollmentToken)":"[^"]*"/"\1":"<redacted>"/g' \
  "$EV"/*.log
grep -lE 'sessionToken":"[^<]|enrollmentToken":"[^<]' "$EV"/* || echo clean
```

The event log carries no secrets. Screenshots: crop out anything a terminal
shows of the password or token files.

`core-session.log` records every redraw of Core's console and grows to
hundreds of megabytes in an hour; it compresses to well under 1 %. Copy the
compressed file:

```bash
xz -9 -T0 -k "$EV/core-session.log"                  # core-session.log.xz
```

Versions for the table header:

```bash
git -C ~/Projects/phoenix describe --tags --always    # Core
head -1 "$EV/agent-session.log"                       # agent version line
mosquitto -h | head -1                                # broker
java -version 2>&1 | head -1                          # Java on the Linux machine
uname -sr                                             # kernel
```

## Validation Evidences:

Validated on 20–22 December 2026 across four Core runs, each with its own
event log. Raw data is in phoenix-research, `data/raw/<run id>/`.

|               |                                                                                                                                                                                                                                                 |
| ------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Runs          | `2026-12-20-validation-01` (scenarios 1–3, 5–8, 9a, 10a, 11 steps 1–4), `2026-12-21-crash-reconciliation-01` (9b, 10b, 11 on another node, 14), `2026-12-22-linux-matrix-01` (4, 12, 13), `2026-12-22-interruption-recovery-02` (11 step 5, 14) |
| Linux machine | `arch`: Arch Linux, Linux 7.3.9-arch1-1, OpenJDK 21.0.13.1, 16 cores, 15685 MB RAM; also the control node                                                                                                                                       |
| Agent         | phoenix-linux-agent 0.3.0 (`0c1dcdf`)                                                                                                                                                                                                           |
| Core          | phoenix 0.3.0 (`3896962`), enrollment token on, event log on; `phoenix.taskTimeoutSeconds` 12 (default), 180 in the crash run, 60 in `interruption-recovery-02`                                                                                 |
| Broker        | Mosquitto 2.1.2, TLS on :8883 (minimum TLS 1.2, negotiated TLS 1.3), shipped ACL, persistence on                                                                                                                                                |
| Second node   | Samsung SM-T285M, Android 5.1, phoenix-android-agent 0.3.0                                                                                                                                                                                      |

Node ids: `a393dc99` (run 20-01), `59643987` (crash run), the tablet `ae1aa079`
(crash run). The device id was `linux-9ed7a149-f8f6-42f8-8fd6-e3c2607c2478` in
every run. Times are IST.

| #   | Scenario              | Expected                                                               | Result | Evidence                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| --- | --------------------- | ---------------------------------------------------------------------- | ------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | MQTT/TLS connection   | Linux agent connects                                                   | PASS   | `01-valid-agent.log` 21 Dec 01:44:44: `Connecting to ssl://192.168.1.44:8883 … (TLS)`, `Connected to the broker.`                                                                                                                                                                                                                                                                                                                                                                             |
| 2   | Authentication        | Unauthorized connection rejected (password, CA, host name, enrollment) | PASS   | `02a`–`02d-*.log`, each exit 1, against a fresh Core. Broker: (a) `disconnected, not authorised`, (b, c) `tls alert certificate unknown`, (d) `New client connected`, then Core `Rejected registration … enrollment_rejected`. `node.registered` empty after all four                                                                                                                                                                                                                         |
| 3   | Registration          | One stable Phoenix node                                                | PASS   | One `node.registered` (node `a393dc99`, `reconnect:false`); **NODES** one entry                                                                                                                                                                                                                                                                                                                                                                                                               |
| 4   | Telemetry             | Real resource state reaches Phoenix                                    | PASS   | 22 Dec 02:15: agent `freeRam` 10277–10293 MB, `free -m` available 10295 MB; agent CPU 1.4–5.6 %, `top` 1.5–1.7 % busy (different sampling windows)                                                                                                                                                                                                                                                                                                                                            |
| 5   | Heartbeat             | Node stays healthy                                                     | PASS   | No `node.state` event from registration (01:44:44) to the first deliberate stop (02:05:44), 21 minutes; heartbeats every 5 s                                                                                                                                                                                                                                                                                                                                                                  |
| 6   | Task delivery         | Task reaches the Linux node                                            | PASS   | task-001 to 004: `attempt.dispatched` and `attempt.acked` for node `a393dc99`                                                                                                                                                                                                                                                                                                                                                                                                                 |
| 7   | Execution             | Monte-Carlo-Pi completes                                               | PASS   | π ≈ 3.142222, 3.140436, 3.144034, 3.141656 (2 000 000 samples, 10–19 ms)                                                                                                                                                                                                                                                                                                                                                                                                                      |
| 8   | Result                | Correlated by taskId                                                   | PASS   | Each task: one each of `attempt.dispatched`, `acked`, `started`, `finished` (`COMPLETED`) and `task.finished` (`SUCCESS`), with the same attemptId (`fea0db83`, `11b65877`, `33739d0e`, `b14e754e`)                                                                                                                                                                                                                                                                                           |
| 9   | Disconnect            | DEGRADED, then OFFLINE, by Core's health policy                        | PASS   | (a) graceful stop 02:05:44: `DEGRADED` `silentMs` 20693, `OFFLINE` 60693 (seq 31, 32). (b) `kill -9`, crash run: 23448 and 63448 (seq 15, 16). (c) optional, not run                                                                                                                                                                                                                                                                                                                          |
| 10  | Reconnect             | Same node identity, one NodeRecord                                     | PASS   | (a) 02:07:55 same node `a393dc99`, `heartbeat-resumed` (seq 33), still one `node.registered`. (b) after `kill -9`, crash run 02:43:37: same node `59643987` (seq 20). (c) optional, not run                                                                                                                                                                                                                                                                                                   |
| 11  | Task interruption     | EXECUTION_TIMEOUT, recovery, completed as attempt x                    | PASS   | Steps 1–4, task-006 (run 20-01): `kill -9` during the hold, `EXECUTION_TIMEOUT` 12.0 s after `attempt.started`, node `DEGRADED` (`task-failure`), `WAITING`. Step 5, task-002 (`interruption-recovery-02`): agent stopped during the hold, `EXECUTION_TIMEOUT`, `WAITING`, agent back at 02:32:00, attempt 2 (`29bbaef3`) `recovered -> SUCCESS on arch` 02:32:31. On another node, task-004 (crash run): attempt 1 `ABANDONED`/`NODE_OFFLINE`, attempt 2 on the tablet `SUCCESS` (seq 38–44) |
| 12  | Duplicate task        | One execution                                                          | PASS   | `2026-12-22-linux-matrix-01`, task-001 (`fd856646`) redelivered 02:09:29: `Duplicate delivery … result sent again, not executed twice.`, one `Received task task-001` line; Core dropped the ack and result (`not pending`)                                                                                                                                                                                                                                                                   |
| 13  | Duplicate result      | One completion                                                         | PASS   | (a) as 12. (b) task-002 (`53f67054`) result replayed: Core `Dropping result for task-002: attempt … is not pending`, agent logged nothing. Both tasks: one of each `attempt.*` and `task.finished` in the event log                                                                                                                                                                                                                                                                           |
| 14  | Multi-node scheduling | Linux and Android nodes scheduled together                             | PASS   | `interruption-recovery-02`, task-003: `candidates=2`, placed on `arch` (cost 1.111, tablet 3.240), `SUCCESS`, tablet still `ONLINE`. Crash run: task-003 placed on the tablet (cost 1.96 vs 8.71), `SUCCESS`; stopping the Linux node took only it to `OFFLINE` and its task to the tablet                                                                                                                                                                                                    |

`2026-12-22-interruption-recovery-01` is a discarded attempt at step 5 (the
30 s hold against the 12 s timeout: Core gave up before the agent was killed);
it is kept in the record but not cited above.

Known limitations:

- Network latency is the registration round trip; energy is the fixed heuristic (4.5).
- Tasks run one at a time; Monte-Carlo-Pi is the only workload.
- Handled attempt ids are kept in memory, so duplicate suppression does not
  survive an agent restart (Core still ignores a second result).
