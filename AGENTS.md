# AGENTS.md

Maven project that publishes a **bundle of JDBC drivers**, not an application. There is no real Java source: every `src/**` and `libs/` directory contains only an empty `placeholder` file to keep the directory in git. The built jar is intentionally empty.

## What work actually looks like

- Nearly all changes are edits to `pom.xml`: dependency versions, plugin versions, or the project version.
- Do not add application classes or look for entrypoints — none exist.
- `README.md` is stale; trust `pom.xml` and the git branches over it.

## Build

- `./mvnw package` (Maven 3.9.9 via wrapper; requires a JDK 17 `JAVA_HOME`).
- The real deliverable is `target/libs/`, populated by `maven-dependency-plugin:copy-dependencies` (runtime scope). The packaged `target/eJDBCDrivers-*.jar` is empty by design.
- No tests exist (`src/test/java` only has `placeholder`). Surefire is configured but there is nothing to run. Don't add test scaffolding unless asked.
- First build needs network access to Maven Central for the driver jars; `-o` works only after they are cached.
- No CI workflows or lint/format/typecheck setup in the repo.

## Versioning and branches

- Version scheme is `1.${jdk.version}.<patch>` and must match the branch:
  - `master` → JDK 17, version `1.17.x`
  - `jdk11` → JDK 11, version `1.11.x`
  - `jdk8` → JDK 8, version `1.8.x`
- When changing `jdk.version`, update the project `<version>` too. Do not bump the JDK on `master` without bumping the artifact version.
- `eJDBCDrivers.version`, `eLib.version`, and `eLicense.version` are declared but unused (and not kept in sync with the project version); ignore them unless a future dependency actually references them.
- Driver versions are centralized as `<name>.version` properties; bump the property, not the inline `<version>`.

## Dependencies (all runtime-only, nothing compiles against them)

- PostgreSQL, Microsoft SQL Server (`mssql-jdbc`), MySQL (`mysql-connector-j`), MongoDB (`mongo-java-driver`, legacy 3.x), IBM DB2 (`jcc`), Oracle (`ojdbc8` plus `ons`, `oraclepki`, `orai18n`, `simplefan`, `ucp`, `xdb`).
- Oracle uses the `ojdbc8` artifact even on JDK 17 — this is intentional; don't "upgrade" it to `ojdbc11` without checking compatibility.
- The jar plugin excludes `**/log4j.properties`, `**/simplelogger.properties`, and `**/placeholder`; keep these excludes if you add resources.

## Repository hygiene

- Eclipse metadata (`.project`, `.classpath`, `.settings/`) is gitignored and local-only; do not commit it.
- `target/` and `libs/*.jar` are gitignored. Don't commit built driver jars.
