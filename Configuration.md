# Configuration

User files typically sit next to the working directory (or under a user application directory when no local config is present):

| File | Role |
|------|------|
| `configuration.xml` | Paths, tool binaries, update flags, pool sizes |
| Grab-config XML | Selected categories per plugin |
| `*.index` | Saved episode keys |
| `plugins/` | Runtime plugin JARs |

Schemas and samples live under the application modules in the project repository. **Preserve existing user files**; do not change defaults silently or delete media or indexes.

Plugin identifiers in configuration must match the loaded plugin ids. For naming and migration notes, see the repository `docs/` folder (especially configuration documentation).

> Treat sample configs in the repository as **illustrative structure** only. Do not copy machine-specific paths or remote-account commands into shared documents.

## Watch behaviour

Selected categories are scanned on a schedule. After the first baseline scan, only new index keys are fetched.

## Filename patterns

Legacy tokens such as `#TVSHOW_NAME#` and `#EPISODE_NAME#` remain supported.

Run/current date needs a format, for example `#DATE§yyyy-MM-dd#` (not a bare `#DATE#`).

Additional naming tokens may be documented in repository `docs/configuration.md`. Prefer documented tokens; do not invent filesystem paths inside plugin code.

Note: the XML element name `downloadOuput` is historical spelling and is preserved.

## Export / post-commands

Exporter plugins run when configured conditions match. Keep commands local and free of secrets in shared documents.

## Updates

When enabled, the application may refresh plugin JARs from the project’s HTTPS update repository. Disable plugin-JAR checks with:

```text
-Dhabitv.update.enabled=false
```

Do not use retired plain-HTTP update hosts from old guides.
