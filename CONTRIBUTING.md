# Mitarbeit

## Ablauf

1. Branch von `main` anlegen: `<typ>/<kurze-beschreibung>`, zum Beispiel
   `feat/csv-export` oder `fix/login-redirect`.
2. Änderung umsetzen und lokal prüfen, siehe
   [Code](https://github.com/fs05ev/.github/blob/main/docs/code.md).
3. Pull Request gegen `main` öffnen.
4. Mergen, sobald die CI grün ist. Gemergt wird nur per Squash.

Auf `main` wird nie direkt gepusht. Bei privaten Repos erzwingt GitHub das im
Free-Plan nicht, die Regel gilt trotzdem.

## Commits und PR-Titel

Beide folgen [Conventional Commits](https://www.conventionalcommits.org/de/),
sind englisch und bestehen aus einer Zeile. Beim Squash-Merge wird der PR-Titel
zur Commit-Message.

```text
<typ>(<bereich>): <beschreibung im imperativ>
```

| Typ                                 | Verwendung                    |
| ----------------------------------- | ----------------------------- |
| `feat`                              | neue Funktion                 |
| `fix`                               | Fehlerbehebung                |
| `docs`                              | nur Dokumentation             |
| `refactor`, `perf`, `style`, `test` | Änderungen am Code            |
| `build`, `ci`, `chore`              | Build, CI, Abhängigkeiten     |
| `revert`                            | macht einen Commit rückgängig |

Der Bereich ist optional. Ein `!` vor dem Doppelpunkt markiert inkompatible
Änderungen, zum Beispiel `feat(api)!: remove v1 endpoints`.

## Pull Requests

- Ein PR behandelt ein Thema.
- Die Beschreibung ist deutsch und nennt, was sich ändert, wie es geprüft wurde
  und was offen bleibt.
- Sichtbare Änderungen bekommen Screenshots.

## Geheimnisse

Zugangsdaten und private Schlüssel gehören nie ins Repo, auch nicht verschlüsselt
neben ihrem Passwort. Eingecheckt wird nur eine `.env.example` mit Platzhaltern.
Ist doch etwas im Repo gelandet, gilt es als kompromittiert und muss ausgetauscht
werden. Löschen allein reicht nicht.
