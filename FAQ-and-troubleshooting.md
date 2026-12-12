# FAQ and troubleshooting

## Build

| Symptom | Likely cause | What to do |
|---------|--------------|------------|
| GUI package fails with missing JavaFX | JDK without JavaFX | Use a JavaFX-capable JDK 8, or package console only |
| Tests hit the network unexpectedly | Live integration tests enabled | Prefer the default offline test set; see repository `docs/development.md` |
| Unexpected language level | Baseline drift | Supported bytecode target remains **1.8** until a dedicated migration lands |

## Run

| Symptom | Likely cause | What to do |
|---------|--------------|------------|
| No plugins listed (`-lp`) | Plugin JARs missing | Copy module JARs into `plugins/` |
| External command not parsed | Missing `<cmdProcessor>` | Windows: `cmd.exe /c #CMD#` — Unix: `/bin/sh -c #CMD#` |
| Unexpected updates at startup | Updates default on | `-Dhabitv.update.enabled=false` |
| Empty listings or fetch failures | Obsolete endpoints or local config | Check repository documentation; update plugin JARs and config |
| External tool missing | Tool not installed or wrong path | Install the tool; point `configuration.xml` at the binary |

## Configuration

- Do not delete user media files or indexes while debugging.
- Index files store composite episode keys; older files may use display names.
- Repository samples may contain illustrative paths — do not reuse them as-is.

## FAQ

**Q: Is a newer Java version required?**  
A: Not yet. The supported baseline is Java 8. Newer targets are documented in the repository as future work.

**Q: Where are release notes?**  
A: See [[Release-notes]] and the changelog in the project repository.

**Q: Can I follow very old install guides verbatim?**  
A: No. Tool names, plugin ids, and update hosts have changed. Prefer this wiki and the repository `docs/` folder.

**Q: How do I report a security issue?**  
A: Use the project’s private vulnerability reporting process described in the repository security policy. Do not open a public issue with exploit details.
