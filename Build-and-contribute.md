# Build and contribute

## Prerequisites

- JDK **8** (JavaFX-capable for GUI modules)
- Maven **3.6+**
- Git

The project is a multi-module Maven build (framework, application, plugins). Some packaging modules may sit outside the default reactor; see repository `docs/development.md`.

## Common commands

```bash
mvn -B -ntp -DskipTests validate
mvn -B -ntp -DskipTests compile
mvn -B -ntp -DskipTests -pl '!application/trayView,!application/habiTv' package
mvn -B -ntp -pl <module> -am test
```

Live network tests are opt-in; prefer offline fixtures by default.

## Branches

| Branch | Role |
|--------|------|
| `develop` | Integration (protected) |
| `master` | Stable baseline (protected) |
| Topic branches | Small, reviewable changes |

Open pull requests against the project repository → **`develop`**. Prefer linear history and Conventional Commits. Keep public git text short and generic.

## Validation

| Change | Minimum |
|--------|---------|
| Documentation only | `git diff --check` |
| Code / POM / workflow | `mvn -B -ntp -DskipTests validate` (plus targeted tests when relevant) |

Never commit secrets, tokens, credentials, or generated binaries.

## Layout (short)

```text
fwk/           shared API and helpers
application/   core, console, GUI
plugins/       optional extension modules
```

Large platform migrations (Java baseline, packaging, dependency namespace moves) belong in dedicated pull requests — see repository modernization documentation.
