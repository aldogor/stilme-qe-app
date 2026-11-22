# CLAUDE.md

This repository holds the Android app (Kotlin) that collected the data of MIND-TIME (internal name STILME-QE), a quasi-experimental study on screen time limits among University of Turin students. Data collection is over: participants used version 2.1 (tag `v2.1`), and the commits after the tag serve whoever reuses the code. The repository is the public version of the project and is published from the project's private repository, which also holds the research documents, so each commit here is one publication.

## Where authority lives

| File or folder | What it holds |
|---|---|
| `README.md` | The app for developers: features, source tree, build, emulator and REDCap setup, and the defects of version 2.1 that can show in the study's data |
| `app/CLAUDE.md` | The app's study logic, code patterns and rules |
| `stilme_qe_data_dictionary.csv` | The REDCap data dictionary the app writes to |
| `local.properties.example` | The template of `local.properties`, which holds the REDCap token and URLs and stays out of git |
| `.claude/skills/` | Two procedures: `stilme-questionnaire-changes` and `stilme-debug-tools` |

## Conventions

- **Tests.** `./gradlew test` runs before a change is proposed, and tests ship with the code they cover.
- **Language.** Documents, code comments and commit messages in English; the app's user-facing text in Italian.
