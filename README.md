# Gemeinsame Konventionen

Regeln, Vorlagen und wiederverwendbare Workflows für alle Repositorys dieser
Organisation. Dieses Repo ist öffentlich: Hier steht nur Allgemeines, keine
Servernamen, Zugangsdaten oder Details zu einzelnen Projekten.

| Thema                      | Datei                                          |
| -------------------------- | ---------------------------------------------- |
| Mitarbeit, Commits und PRs | [CONTRIBUTING.md](CONTRIBUTING.md)             |
| Code-Stil und Werkzeuge    | [docs/code.md](docs/code.md)                   |
| CI, Releases und Images    | [docs/workflows.md](docs/workflows.md)         |
| Aufbau der Dokumentation   | [docs/dokumentation.md](docs/dokumentation.md) |
| Sicherheitslücken melden   | [SECURITY.md](SECURITY.md)                     |

## Was automatisch gilt

`CONTRIBUTING.md`, `SECURITY.md` und die Vorlagen für Issues und Pull Requests
übernimmt GitHub für jedes Repo, das keine eigenen hat. Die Dateien unter
[`templates/`](templates) werden nicht vererbt und müssen in jedes Repo kopiert
werden.

## Neues Repo einrichten

1. Dateien aus `templates/` kopieren und die Platzhalter ersetzen.
   `dependabot.yml` gehört nach `.github/`.
2. Skripte aus [docs/code.md](docs/code.md) in der `package.json` anlegen.
3. CI-Workflow nach [docs/workflows.md](docs/workflows.md) einbinden.
4. In den Repo-Einstellungen nur Squash-Merge erlauben und Branches nach dem
   Merge automatisch löschen.

Projektregeln in der `AGENTS.md` eines Repos haben Vorrang vor diesen
Konventionen.
