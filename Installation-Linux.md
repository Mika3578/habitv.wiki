# Installation — Linux

For the **4.3.x** line (Java 8). The supported baseline for modernization work is the **console** fat JAR.

## Prerequisites

| Requirement | Notes |
|-------------|--------|
| **JDK 8** | Console path |
| **JDK 8 + JavaFX** | Graphical interface |
| **Maven 3.6+** | Build from source |
| Optional tools | Only as required by installed plugins |

## Runtime layout

```text
habitv/
  habitv.jar
  configuration.xml
  grabconfig.xml
  plugins/
```

Shell wrapper for external commands:

```text
/bin/sh -c #CMD#
```

## Build from source

Clone the project repository, check out `develop`, then:

```bash
mvn -B -ntp -DskipTests validate
mvn -B -ntp -DskipTests -pl '!application/trayView,!application/habiTv' package
```

Artifact: `application/consoleView/target/consoleView-*-all.jar`.

## Run

```bash
java -jar habitv.jar -lp
java -Dhabitv.update.enabled=false -jar habitv.jar
```

Plugin updates, when enabled, use the project’s HTTPS update repository (see repository documentation).

## Schedule

Exact systemd examples are not standardized in-repo. A user timer or cron job that invokes the JAR after a validated config is a common approach. Do not commit machine-specific unit files that contain secrets.
