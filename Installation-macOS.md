# Installation — macOS

HabiTV is primarily exercised on **Linux and Windows**. macOS builds may work with the same console layout as [[Installation-Linux]].

## Notes

| Path | Status |
|------|--------|
| Console fat JAR | Same layout as Linux |
| Graphical interface | Needs a JavaFX-capable JDK 8; verify locally |
| Native installers | Tracked as future packaging work; not the current baseline |

## Suggested steps

1. Install JDK 8 (JavaFX-capable if you need the GUI).
2. Follow the Linux build commands on [[Installation-Linux]] / [[Build-and-contribute]].
3. Set the command processor to `/bin/sh -c #CMD#`.
4. Install any external tools your plugins require and point `configuration.xml` at them.

Updates use the project’s HTTPS update repository when enabled (see repository documentation).
