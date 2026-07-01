# Public / Private Policy fuer KapitalLab

Stand: 2026-07-01

Diese Policy dient als Regelwerk fuer zukuenftige Commits und Public-GitHub-Veroeffentlichungen.

## Was darf oeffentlich ins Repo?

Oeffentlich geeignet sind:

- Python-Quellcode ohne Secrets.
- Markdown-Dokumentation.
- Kleine Konfigurationsvorlagen ohne echte Zugangsdaten.
- Beispiel-Configs mit Platzhaltern, z.B. `keys.example.yaml`.
- Kleine, nicht-sensitive Diagramme und Architekturabbildungen.
- Experimentbeschreibungen, sofern sie keine privaten Keys, Accountdaten oder vertraulichen Daten enthalten.
- Requirements-/Dependency-Dateien, falls sie spaeter eingefuehrt werden.
- Tests mit synthetischen oder stark reduzierten Dummy-Daten.

Bereits sichtbar oeffentlich geeignet sind vor allem:

- `README.md`
- Experiment-Dokumentationen unter `experiments/*/*.md`
- Python-Skripte unter `experiments/*/scripts/`
- `conf/params.yaml` ohne Secrets
- Versionierte PNG/JPEG-Charts, soweit deren Veroeffentlichung bewusst akzeptiert ist

## Was bleibt lokal oder private?

Lokal/private bleiben:

- API-Keys und Secrets.
- `.env`-Dateien.
- `keys.yaml`, `keys.yml`, `secrets.yaml`, `secrets.yml`.
- Rohdaten von Alpaca, yfinance oder anderen Markt-Datenquellen.
- Grosse generierte Daten, insbesondere CSV, Excel und Parquet.
- Modellartefakte wie `.pt`, `.pth`, `.onnx`, `.pkl`, `.joblib`.
- Scaler und Preprocessing-Artefakte wie `feature_scaler.pkl`.
- PDFs aus externen Quellen oder Reports, solange Lizenz und Freigabe nicht eindeutig sind.
- IDE-/lokale Arbeitsdateien wie `.idea/`.
- Trading-Logs, Order-Historien, Portfolio-Historien und Account-bezogene Auswertungen.

Die bestehende `.gitignore` deckt diese Kategorien bereits weitgehend ab.

## Umgang mit CSV-Dateien

Regeln:

- CSV-Dateien werden standardmaessig nicht committed.
- Lokale Datenordner wie `experiments/**/data/` bleiben ignoriert.
- Kleine CSV-Beispiele duerfen nur dann ins Repo, wenn sie synthetisch oder klar freigegeben sind.
- Fuer echte Datenbeispiele besser eine Markdown-Beschreibung oder ein Schema verwenden.
- Vor jedem Commit pruefen, ob neue CSVs versehentlich auftauchen.

Empfohlene Public-Alternative:

- `docs/data_schema.md` fuer Spaltennamen, Typen und Bedeutung.
- Kleine Dummy-Datei nur bei Bedarf und mit eindeutigem Namen wie `sample_synthetic.csv`.

## Umgang mit API-Keys

Regeln:

- Niemals echte Keys in Git committen.
- Keine Keys in Markdown, Screenshots, Notebooks, Logs oder Fehlermeldungen speichern.
- Scripts sollten Environment-Variablen bevorzugen.
- Falls YAML noetig ist, nur Beispiel-Dateien mit Platzhaltern committen.
- Bestehende Secret-Dateinamen bleiben ignoriert:
  - `**/keys.yaml`
  - `**/keys.yml`
  - `**/secrets.yaml`
  - `**/secrets.yml`
  - `.env`
  - `*.env`

Empfohlene Public-Alternative:

```yaml
KEYS:
  APCA-API-KEY-ID: "replace-me"
  APCA-API-SECRET-KEY: "replace-me"
```

## Umgang mit Modellen

Regeln:

- Modellcheckpoints werden nicht committed.
- Pickle-Dateien werden nicht committed.
- Scaler und Embedding-/Tree-Artefakte bleiben lokal.
- Modellmetriken duerfen als Markdown dokumentiert werden.
- Modellgewichte duerfen nur mit bewusster Freigabe und passender Lizenz/Policy veroeffentlicht werden.

Ignorierte Modelltypen:

- `*.pt`
- `*.pth`
- `*.onnx`
- `*.pkl`
- `*.joblib`
- `experiments/**/models/`

## Umgang mit PDFs

Regeln:

- PDFs werden standardmaessig nicht committed.
- Externe Quellen bleiben lokal in `sources/` oder ausserhalb des Repos.
- Inhalte aus PDFs nur zusammenfassen, wenn Lizenz und Zitierweise passen.
- Keine fremden PDFs in Public GitHub ablegen, solange die Rechte nicht eindeutig sind.

Die bestehende `.gitignore` ignoriert `*.pdf` und `experiments/**/sources/`.

## Umgang mit Notebooks

Aktuell wurden in der Dateiliste keine `.ipynb`-Dateien gefunden. Falls spaeter Notebooks verwendet werden:

- Keine Outputs mit Rohdaten, Accountdaten, Tokens oder lokalen Pfaden committen.
- Vor Commit Outputs bereinigen.
- Notebooks nur fuer erklaerende, reproduzierbare Analysen verwenden.
- Produktive Logik gehoert mittelfristig in Python-Module, nicht dauerhaft in Notebooks.
- `.ipynb_checkpoints/` bleibt ignoriert.

## Regeln fuer zukuenftige Commits

Vor jedem Commit:

- `git status --short` pruefen.
- Ignorierte Artefakte bei Bedarf mit `git status --short --ignored -uall` kontrollieren.
- Keine Daten, Modelle, PDFs oder Secrets stage'n.
- Kein `git add -A`, wenn lokale private Artefakte vorhanden sein koennen.
- Nur bewusst ausgewaehlte Dateien stage'n.
- Neue Config-Dateien auf echte Keys, Tokens und Accountdaten pruefen.
- Markdown und Code auf absolute private Pfade pruefen.
- Screenshots/Charts auf sichtbare Accountdaten, Keys oder sensible Trading-Informationen pruefen.

Wenn versehentlich sensible Dateien committed wurden:

- Nicht weiterpushen.
- Key sofort rotieren, falls Secrets betroffen sind.
- Git-History-Bereinigung separat und bewusst planen.
- Danach `.gitignore` oder Commit-Prozess verbessern.

## Empfohlene Commit-Grenze fuer KapitalLab

Public GitHub sollte primaer enthalten:

- Code
- Dokumentation
- kleine, freigegebene Konfigurationsvorlagen
- nicht-sensitive Charts
- Tests mit Dummy-Daten

Private/lokal sollte bleiben:

- Rohdaten
- abgeleitete grosse Daten
- Modelle
- Scaler
- Trading-Journals
- Account- und Order-Historien
- externe PDFs
- API-Keys und Secrets
