# Dokumentation

Doku ist deutsch, kurz und liegt im Repo neben dem Code. Sie wird im selben PR
geändert wie das Verhalten, das sie beschreibt.

| Datei          | Zielgruppe             | Inhalt                                                 |
| -------------- | ---------------------- | ------------------------------------------------------ |
| `README.md`    | Menschen               | Zweck, Schnellstart, Konfiguration, Deployment         |
| `AGENTS.md`    | KI-Werkzeuge, Menschen | Aufbau, Befehle, Regeln und Stolperfallen des Projekts |
| `CLAUDE.md`    | Claude Code            | nur der Verweis `@AGENTS.md`                           |
| `docs/`        | Menschen               | Themen, die für die README zu lang sind                |
| `.env.example` | Menschen               | alle Variablen mit Platzhaltern und kurzer Erklärung   |

## Regeln

- Jede Information steht an genau einer Stelle, andere Dateien verlinken darauf.
- Befehle vor dem Einchecken ausprobieren.
- Keine vollständigen Verzeichnisbäume pflegen, die wichtigsten Ordner genügen.
- Stolperfallen nennen Symptom, Ursache und Lösung.
- Keine Zugangsdaten und keine Beispielwerte, die wie echte aussehen.
- Bestehende englische Doku wird übersetzt, wenn sie ohnehin überarbeitet wird.
