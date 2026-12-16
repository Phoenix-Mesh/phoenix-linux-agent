# Contributing

## Development setup

Building needs JDK 17 or newer (Gradle and JUnit 6 require it); the agent itself runs on
Java 11 or newer. Gradle is provided by the wrapper.

```bash
./gradlew clean build    # compile, test, package the jar
./gradlew test --tests 'com.phoenix.linuxagent.mqtt.MqttAgentOptionsTest'
java -jar build/libs/phoenix-linux-agent-v*.jar --help
```

Test reports are written to `build/reports/tests/test/index.html`.

The Mosquitto integration tests (`MosquittoIntegrationTest`) start a real broker. They
need `mosquitto`, `mosquitto_passwd` and `openssl`, and are skipped when any is missing:

```bash
sudo apt install mosquitto      # Debian/Ubuntu; CI installs it too
```

The build treats compiler warnings as errors (`-Xlint:all -Werror`).

## Continuous integration

Every pull request and every push to `main` runs:

- **Build and test**: `./gradlew clean build` on JDK 21, then the built jar is started on
  Java 11 to prove it still runs there.
- **Repo hygiene**: rejects tracked build output and whitespace errors.

Both checks must pass before a pull request is merged. Pull requests are labelled
automatically from their title, and Dependabot proposes Gradle and GitHub Actions
updates every week.

## Conventions

- Branches and commit titles use a type prefix: `feat`, `fix`, `refactor`, `docs`, `test`, `ci`, `chore`.
- Keep pull requests to a single change, with tests for new behaviour and bug fixes.
- New tests must be deterministic: wait for a condition with a timeout rather than a fixed
  sleep, and bind servers to port `0`.
- Keep the agent's only runtime dependency the MQTT client, and keep the code compatible
  with Java 11.
- Comments describe behaviour and contracts. Issue history belongs in commit messages and
  pull requests.

## Workflow

Every change goes through the same seven steps, one bounded change at a time.

1. **Inspect.** Assign yourself and open the files the work touches, and their tests.
2. **Validate.** Compare the description of the work with what the code does today. If
   they disagree, fix the description before writing code.
3. **Scope.** Confirm what is out of scope. Extra work found along the way becomes a new
   issue rather than growing this change.
4. **Implement.** Branch from an up-to-date `main` and make the smallest change that
   does the job.
5. **Test.** Run `./gradlew clean build` before pushing.
6. **Review.** Open a pull request. Its body says `Closes <repo>#<issue>`, or `Part of ...`
   when the issue needs several pull requests (only the last one says `Closes`). CI must
   be green.
7. **Merge.** Squash-merge with the pull request title as the commit title, with the change
   listed under Unreleased in `CHANGELOG.md` in the same pull request.

Branches are named `<type>/<issue#>-<slug>`, for example `feat/31-task-input`.
`<type>` matches the pull request title prefix: `feat`, `fix`, `refactor`, `docs`,
`test`, `ci`, `chore` or `tooling`.

Changes to what Core and the agents say to each other start with a spec pull request in
[Phoenix Core](https://github.com/Phoenix-Mesh/phoenix/blob/main/CONTRIBUTING.md#changes-that-cross-repositories).
Cross-repository references are written in full, for example
`Depends on Phoenix-Mesh/phoenix#31`.

## Dependency updates

Dependabot opens pull requests titled `chore(deps): ...` for Gradle (including the Gradle
wrapper) and `chore(ci): ...` for GitHub Actions. Merge them when CI is green. They are
not listed in the changelog.

## Releasing

1. Set `version` in `build.gradle.kts` and move Unreleased in `CHANGELOG.md` to a dated
   section for the new version.
2. Merge to `main` with CI green.
3. Tag the merge commit and push the tag:

   ```bash
   git tag -a v0.3.1 -m "Phoenix Linux Agent v0.3.1"
   git push origin v0.3.1
   ```

4. Create the release from the tag in the GitHub UI, paste the changelog section and
   attach `build/libs/phoenix-linux-agent-v<version>.jar`.

Update the compatibility table in the README and in Phoenix Core's README when the
protocol support changes.
