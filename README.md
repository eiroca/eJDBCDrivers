# eJDBCDrivers

A Maven artifact that bundles the most common JDBC drivers so downstream projects can pull them in one dependency instead of declaring each driver separately. It contains no application code of its own; the published jar is effectively empty and the drivers are delivered as runtime dependencies.

## Included drivers

| Database | Artifact |
| --- | --- |
| PostgreSQL | `org.postgresql:postgresql` |
| Microsoft SQL Server | `com.microsoft.sqlserver:mssql-jdbc` |
| MySQL | `com.mysql:mysql-connector-j` |
| MongoDB | `org.mongodb:mongo-java-driver` |
| IBM DB2 | `com.ibm.db2:jcc` |
| Oracle | `com.oracle.database.jdbc:ojdbc8` (plus `ons`, `oraclepki`, `orai18n`, `simplefan`, `ucp`, `xdb`) |

All drivers are runtime-scope dependencies. Oracle intentionally uses the `ojdbc8` artifact even on newer JDKs.

## Build

Requires a JDK 17 `JAVA_HOME`. The Maven wrapper pins Maven 3.9.9.

```sh
./mvnw package
```

`package` produces:

- `target/eJDBCDrivers-<version>.jar` — the (empty) bundle jar.
- `target/libs/` — all runtime driver jars, copied by `maven-dependency-plugin:copy-dependencies`. This is the useful build output.

There are no tests in this project.

## Branches

Each branch targets a different JDK and carries a matching artifact version:

| Branch | JDK | Version |
| --- | --- | --- |
| `master` | 17 | `1.17.x` |
| `jdk11` | 11 | `1.11.x` |
| `jdk8` | 8 | `1.8.x` |

## License

GNU Affero General Public License v3.0 — see [COPYING](COPYING).
