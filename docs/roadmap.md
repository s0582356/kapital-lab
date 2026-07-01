# KapitalLab Roadmap

Stand: 2026-07-01

Diese Roadmap baut auf der aktuellen Repository-Struktur auf. Sie geht davon aus, dass bestehende Experimente zunaechst erhalten bleiben und schrittweise in sauberere Module ueberfuehrt werden.

## Phase 1: Dokumentation und Bereinigung

Ziel: Den aktuellen Stand nachvollziehbar machen, ohne bestehende Experimente zu veraendern.

Kleine Aufgaben:

- Repository-Ueberblick aktuell halten: zentrale Experimente, Skripte, Datenpfade und Artefakte dokumentieren.
- Pro Experiment eine kurze "Run Order" dokumentieren: Welche Skripte gehoeren logisch zusammen?
- Lokale Artefakte pruefen: Daten, Modelle, PDFs, Secrets und IDE-Dateien muessen ignoriert bleiben.
- `.gitignore` regelmaessig gegen neue Artefakttypen pruefen.
- README erweitern, aber nur mit Links auf stabile Dokumentation und ohne lokale Secrets/Pfade.
- Bekannte Risiken dokumentieren: API-Keys, Public-GitHub, Datenlizenzen, Pickle-Dateien, Live-Trading.
- Vor jedem Commit `git status --short --ignored -uall` oder eine vergleichbare Kontrolle durchfuehren.

## Phase 2: Refactoring der bestehenden Skripte

Ziel: Wiederverwendbare Logik aus Skripten loesen, ohne das Verhalten der Experimente unkontrolliert zu aendern.

Kleine Aufgaben:

- Zuerst nur kopierend arbeiten: bestehende Experiment-Skripte bleiben als Referenz erhalten.
- Gemeinsame Konfigurationslogik in ein neues Modul auslagern.
- Gemeinsame Pfadlogik fuer Experimentwurzel, Datenpfad, Modellpfad und Chartpfad definieren.
- Alpaca-Key-Laden vereinheitlichen und Environment-Variablen bevorzugen.
- Feature-Funktionen aus den Experimenten in kleine, testbare Funktionen ueberfuehren.
- Target-Berechnung fuer Forward-Slope und binaere Trendlabels isolieren.
- Logging vereinheitlichen: Start, Parameter, Input-Dateien, Output-Dateien, Metriken.
- Fuer jedes refactorte Modul kleine Smoke Tests oder Beispielaufrufe dokumentieren.

## Phase 3: Aufbau eines sauberen Analyse-Moduls

Ziel: Ein wiederverwendbares Analyse-Modul schaffen, das nicht direkt an ein einzelnes Experiment gebunden ist.

Kleine Aufgaben:

- Paketstruktur entwerfen, z.B. `kapitallab/analysis/`, `kapitallab/features/`, `kapitallab/data/`.
- Datenmodell fuer OHLCV-Minutenbars definieren: erwartete Spalten, Zeitstempel, Symbol, Frequenz.
- Datenqualitaetschecks aus der Crypto-Acquisition generalisieren:
  - NaN
  - Inf
  - Duplikate
  - ungueltige Preise/Volumen
  - Timestamp-Gaps
- Chart-Funktionen fuer Kurs, Volumen, Returns, Korrelationen und Feature-Verteilungen zentralisieren.
- Feature-Set-Konfiguration versionieren: Welche Features gehoeren zu welchem Analyseprofil?
- Analyseausgaben in klar getrennte Ordner schreiben, z.B. `outputs/analysis/`, aber weiterhin nicht automatisch committen.
- Eine kleine CLI planen, z.B. `python -m kapitallab.analysis summarize --config ...`.

## Phase 4: Backtesting-Modul

Ziel: Backtesting als eigenes Modul vom Training und vom Live-Trading trennen.

Kleine Aufgaben:

- Gemeinsame Signal-Schnittstelle definieren: Input Features -> Signal/Probability/Score.
- Backtest-Konfiguration definieren:
  - Startkapital
  - Positionsgroesse
  - Fees/Slippage
  - Stop Loss
  - Take Profit
  - Haltezeit
  - Signal-Thresholds
- Chronologische Evaluation als harte Regel aufnehmen.
- Crypto-Backtesting-Skripte aus `GroupExp1` als Referenz fuer erste Modulversion verwenden.
- Metriken standardisieren:
  - PnL
  - Return
  - Max Drawdown
  - Win Rate
  - Risk/Reward
  - Anzahl Trades
  - Exposure
- Backtest-vs-Live-Vergleich als eigener Report vorbereiten.
- Keine Orders im Backtesting-Modul erlauben; Trading-Execution bleibt separat.

## Phase 5: Machine-Learning-Modul

Ziel: Training, Evaluation und Modellartefakte sauber kapseln.

Kleine Aufgaben:

- Einheitliche Modell-Konfiguration definieren:
  - Target
  - Feature-Liste
  - Batch Size
  - Learning Rate
  - Dropout
  - Hidden Layers
  - Patience
- MLP-Training aus beiden Experimenten vergleichen und einen gemeinsamen Trainer ableiten.
- LSTM nur als optionales Experimentprofil fuehren, solange keine bessere Validierung vorliegt.
- Tree-Modelle aus `exp_1_2` als separates Profil dokumentieren:
  - MLP-Embedding
  - Hoeffding Tree
  - Decision Tree
- Modellartefakte konsequent lokal halten:
  - `.pt`
  - `.pkl`
  - `.joblib`
  - Scaler
- Evaluation vereinheitlichen:
  - Klassifikation: Accuracy, Precision, Recall, F1, ROC-AUC, Confusion Matrix
  - Regression/Trend-Slope: MSE und Sign Accuracy
- Modellregistry nur als lokale Metadaten planen, nicht als Public-Git-Artefakt.
- Reproduzierbare Trainingslaeufe mit fixierter Config und gespeicherten Metriken vorbereiten.

## Phase 6: Dashboard oder Web-App

Ziel: Eine KapitalLab-Anwendung auf Basis der stabilisierten Module bauen, nicht direkt auf losen Experiment-Skripten.

Kleine Aufgaben:

- Entscheiden, ob zuerst ein internes Dashboard oder eine Web-App entstehen soll.
- Erste Views definieren:
  - Datenqualitaet
  - Feature-Analyse
  - Modellmetriken
  - Backtesting-Ergebnisse
  - Live-/Paper-Trading-Monitoring
- Nur aggregierte oder synthetische Beispielwerte oeffentlich anzeigen.
- Keine API-Keys, Rohdaten, Modelle oder privaten CSVs ins Frontend bundlen.
- Dashboard-Daten ueber explizite Exportdateien oder lokale API bereitstellen.
- Paper-Trading und Live-Trading visuell und technisch eindeutig trennen.
- Sicherheitsstatus anzeigen:
  - Paper/Live-Modus
  - genutzter Account-Typ
  - letzte Datenaktualisierung
  - aktive Positionen
- Deployment erst planen, wenn Daten-, Modell- und Backtesting-Module getrennt sind.
