# Workflows

## Prüfungen

Pull Requests durchlaufen den gemeinsamen Workflow `node-check.yml`. Er
installiert die Abhängigkeiten und führt Format-Prüfung, Lint, Typprüfung, Tests
und Build aus. Schlägt eine Prüfung fehl, laufen die übrigen trotzdem weiter.
Skripte, die es in der `package.json` nicht gibt, werden übersprungen.

`pr-title.yml` prüft den Titel des Pull Requests, weil er beim Squash-Merge zur
Commit-Message wird.

```yaml
name: CI

on:
  pull_request:
    types: [opened, edited, synchronize, reopened]
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  title:
    if: github.event_name == 'pull_request'
    uses: fs05ev/.github/.github/workflows/pr-title.yml@v1.0.0

  check:
    uses: fs05ev/.github/.github/workflows/node-check.yml@v1.0.0
```

Referenzen zeigen immer auf eine feste Version, nie auf `@main`. Dependabot
schlägt neue Versionen als PR vor.

Projekte mit Datenbank- oder Browser-Tests dürfen eigene Prüf-Jobs verwenden.

## Docker-Images

`docker-image.yml` baut ein Image und veröffentlicht es in der GitHub Container
Registry. In Pull Requests wird nur gebaut. Der aufrufende Job braucht
`packages: write`.

| Tag       | Entsteht bei                | Bedeutung                        |
| --------- | --------------------------- | -------------------------------- |
| `sha-<7>` | Push auf `main`, Git-Tag    | fester Stand, für Rollbacks      |
| `main`    | Push auf `main`             | aktueller Entwicklungsstand      |
| `X.Y.Z`   | Git-Tag `vX.Y.Z`            | Release, ohne `v`                |
| `latest`  | je nach Input `latest-from` | `release` (Standard) oder `main` |

## Releases

Versionen folgen [SemVer](https://semver.org/lang/de/): `feat` erhöht die
Minor-, `fix` die Patch-Version, inkompatible Änderungen erhöhen die
Major-Version. Welches der beiden Verfahren gilt, steht in der README des Repos.

**Automatisch**, wenn ein Release nur ein Image veröffentlicht: `release.yml`
wertet nach dem Push auf `main` die Commits seit der letzten Version aus, taggt
das bereits gebaute Image als `X.Y.Z` und `latest` und legt das Release an.

```yaml
release:
  if: github.ref == 'refs/heads/main'
  needs: image
  permissions:
    contents: write
    packages: write
  uses: fs05ev/.github/.github/workflows/release.yml@v1.1.0
  with:
    image: ghcr.io/<organisation>/<name>
```

**Von Hand**, wenn ein Release direkt in Produktion wirkt oder auf Geräten
installiert wird:

```bash
gh release create v1.2.3 --generate-notes
```

## Abhängigkeiten

Dependabot prüft wöchentlich. Minor- und Patch-Updates kommen gebündelt,
Major-Updates einzeln. Gemergt wird von Hand: Ohne erzwungene Status-Checks
könnte ein Auto-Merge ungeprüfte Updates übernehmen.

## Neue Version dieses Repos

Nach dem Merge ein Release nach denselben Regeln anlegen. Entfernte oder
umbenannte Inputs sind inkompatibel und brauchen eine neue Major-Version.
Bestehende Tags werden nie verschoben.
