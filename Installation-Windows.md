# Installation — Windows

For the **4.3.x** line (Java 8). Many users run the **console** application JAR; graphical packaging may require a JavaFX-capable JDK 8.

## Prerequisites

| Requirement | Notes |
|-------------|--------|
| **JDK 8 with JavaFX** | Needed for the graphical interface |
| **JDK 8** | Enough for the console path |
| **Maven 3.6+** | Only if you build from source |
| Optional external tools | Install only what your plugins need (see repository `docs/`) |

## Runtime layout

Create a folder for the application. Place the application JAR next to a `plugins` directory and your configuration files:

- application JAR
- `plugins/` (plugin JARs)
- `configuration.xml`
- grab-config file (see [[Configuration]])

Shell wrapper for external commands on Windows:

```text
cmd.exe /c #CMD#
```

Disable automatic plugin-JAR update checks if desired:

```text
java -Dhabitv.update.enabled=false -jar habitv.jar -lp
```

## Build from source

Clone the project repository from its hosting site, check out the integration branch (`develop`), then:

```text
mvn -B -ntp -DskipTests validate
mvn -B -ntp -DskipTests -pl "!application/trayView,!application/habiTv" package
```

Copy the console fat JAR from `application/consoleView/target/` (you may rename it to `habitv.jar`) and the plugin JARs you need into `plugins/`.

## First run

1. List loaded plugins: `java -jar habitv.jar -lp`
2. If the list is empty, plugin JARs are missing from `plugins/`
3. Adjust paths in `configuration.xml` (see [[Configuration]])

Do not follow obsolete install guides that point at retired HTTP hosts.
