# Usage

HabiTV can run as:

1. **Console / CLI** — command-line and optional background mode
2. **Graphical interface** — tray / desktop UI (Java 8 + JavaFX)

You select programmes in the grab-config file. On each scan, only episodes whose **index key** is new are fetched. Indexes store composite keys; older indexes may contain display names only.

## Console

Place the application JAR, a `plugins/` folder, and `configuration.xml` together. Examples:

```bash
# List loaded plugins
java -jar habitv.jar -lp
```

Disable plugin-JAR update checks:

```bash
java -Dhabitv.update.enabled=false -jar habitv.jar
```

### Shell command wrapping

If external commands fail to parse when paths contain spaces, set `<cmdProcessor>`:

| OS | Value |
|----|--------|
| Windows | `cmd.exe /c #CMD#` |
| Linux / macOS | `/bin/sh -c #CMD#` |

## Graphical interface

The UI lets you select categories, follow download progress, and enqueue listed episodes. Notifications can appear when new episodes complete.

Requirements: JavaFX-capable JDK 8, plugin JARs present, valid configuration files.

## Typical workflow

1. Install any external tools your setup needs.
2. Adjust paths in `configuration.xml` (see [[Configuration]]).
3. Enable the categories you want in the grab-config file.
4. Run once with `-lp` to verify plugins load.
5. Run a scan, or start the daemon / GUI.
6. Check index and download folders; do **not** delete user media or indexes while debugging.

## After download

Optional exporter plugins can run post-download commands (encode, move, sync). Keep commands local. Do not paste credentials into public documents.
