# HabiTV wiki

HabiTV helps you check for new episodes of programmes you choose and save them automatically in the background. You configure what to watch once; the application then scans on a schedule (or from the command line) and fetches only what is not already indexed.

The application can run with a graphical interface or from the console. It is extensible through **plugins** (content listing, download helpers, and optional post-download commands). Details for maintainers live in the project repository documentation (`docs/`).

**Current line:** 4.3.x — build and runtime baseline **Java 8**. A newer Java baseline is documented as a future target in the repository; it is not the supported runtime yet.

## Start here

| Goal | Page |
|------|------|
| Install on Windows | [[Installation-Windows]] |
| Install on Linux | [[Installation-Linux]] |
| Install on macOS | [[Installation-macOS]] |
| Use the console or the GUI | [[Usage]] |
| Configuration files | [[Configuration]] |
| Common questions | [[FAQ-and-troubleshooting]] |
| Build and contribute | [[Build-and-contribute]] |
| Release notes | [[Release-notes]] |
| Earlier project sources | [[Legacy]] |

## About this wiki

This wiki follows the historical user-doc structure (installation, usage, configuration, CLI, GUI, development). Wording is kept generic and short. Engineering detail belongs in the repository `docs/` folder on the integration branch.

Do not put passwords, tokens, or session files into git, issues, or this wiki.
