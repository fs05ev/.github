# Code

## Werkzeuge

| Zweck        | Standard                                                        |
| ------------ | --------------------------------------------------------------- |
| Laufzeit     | Node.js 26, festgelegt in `.nvmrc` und `engines`                |
| Paketmanager | Yarn 4 über Corepack, `nodeLinker: node-modules`                |
| Sprache      | TypeScript mit `strict`, bestehendes JavaScript bleibt zulässig |
| Formatierung | Prettier mit Standardwerten                                     |
| Linting      | ESLint mit Flat Config                                          |

Ein Projekt darf bei der Node.js-Version abweichen, wenn die Zielumgebung es
verlangt. Der Grund steht dann in der `AGENTS.md`.

## Skripte

Jedes Repo bietet dieselben Skripte an, damit CI und Menschen sie nicht
nachschlagen müssen:

| Skript         | Zweck                         | Pflicht               |
| -------------- | ----------------------------- | --------------------- |
| `dev`          | Entwicklungsserver            | ja                    |
| `build`        | Produktions-Build             | wenn es einen gibt    |
| `lint`         | ESLint                        | ja                    |
| `format`       | Prettier, schreibt Änderungen | ja                    |
| `format:check` | Prettier, prüft nur           | ja                    |
| `check-types`  | Typprüfung ohne Ausgabe       | bei TypeScript        |
| `test`         | Tests                         | sobald es welche gibt |

## Regeln

- Bezeichner, Commits und technische Fehlermeldungen sind englisch, Texte für
  Nutzer deutsch. Bestehende Abweichungen bleiben, bis der Code ohnehin geändert
  wird.
- Kommentare erklären das Warum, nicht das Was.
- Formatierung regelt Prettier, nicht ESLint.
- Eingaben werden immer auf dem Server geprüft.
- Neue Abhängigkeiten nur, wenn Bordmittel nicht reichen und das Paket gepflegt
  wird.
- IDE-Ordner, Build-Ergebnisse und Caches werden nicht eingecheckt.
