# KapitalLab Project Review

Stand: 2026-07-01

Diese Bestandsaufnahme beschreibt nur Artefakte, die im Repository oder als lokal ignorierte Dateien sichtbar sind. Es wurden keine bestehenden Skripte, Experimente, Daten, Modelle oder Secrets veraendert.

## Kurzer Projektueberblick

KapitalLab ist aktuell ein experimentbasiertes Data-Science-Repository fuer Finanzmarktanalysen und algorithmisches Trading. Die Struktur besteht im Kern aus zwei Experimentordnern unter `experiments/`:

- `experiments/exp_1_2`: S&P-500-Minutenbars, technische Features, Feed-Forward-Netz, Hoeffding Tree / Decision Tree und ein Deployment-Skript fuer Alpaca.
- `experiments/GroupExp1`: Crypto-Experiment mit BTC/USD und ETH/USD, Cross-Asset-Features, MLP/LSTM-Versuchen, Backtesting, Paper-Trading und Live-Performance-Auswertung.

Die Top-Level-`README.md` verweist nur auf diese beiden Experimentdokumentationen. Eine eigenstaendige, paketierte KapitalLab-Anwendung ist in der aktuellen Struktur noch nicht erkennbar; der Code liegt primaer als einzelne Experiment-Skripte vor.

## Welche Experimente existieren?

| Experiment | Fokus | Dokumentation | Sichtbare Ziele |
| --- | --- | --- | --- |
| `experiments/exp_1_2` | S&P-500-Aktien, 1-Minutenbars, Trendvorhersage | `experiments/exp_1_2/Exp_1_2.md` | Trendrichtung bzw. Trend-Slope fuer verschiedene Zukunftsfenster vorhersagen; Ein- und Ausstiegssignale aus Modell-Embeddings und Baumentscheidungen ableiten. |
| `experiments/GroupExp1` | BTC/USD und ETH/USD, 1-Minutenbars, Cross-Asset-Strategie | `experiments/GroupExp1/GroupExp1.md` | BTC-Trendrichtung ueber kurze Horizonte anhand von ETH-Features und Cross-Asset-Signalen vorhersagen; Backtesting und Paper-Trading pruefen. |

## Welche Datenarten werden verwendet?

Im Projekt sind folgende Datenarten erkennbar:

- Historische Crypto-Minutenbars von Alpaca fuer `BTC/USD` und `ETH/USD` mit OHLCV-Spalten.
- Historische Aktien-Minutenbars fuer S&P-500-Symbole, laut Experimentdoku mit adjustierten Bars.
- Generierte Feature- und Target-Daten, hauptsaechlich als Parquet-Dateien in lokalen Datenordnern vorgesehen.
- CSV-Dateien fuer lokale Beispiele, Listen und Auswertungen, z.B. S&P-500-Symbolliste, Feature-Beispiele, Node-Statistiken und Trainingslogs im ignorierten `experiments/exp_1_2/data/`.
- Modellartefakte wie PyTorch-Checkpoints (`.pt`) und Pickle-Dateien (`.pkl`) in lokalen `models/`-Ordnern.
- Chart- und Analysebilder als versionierte PNG/JPEG-Dateien.
- Eine lokale PDF-Quelle im ignorierten `experiments/exp_1_2/sources/`.

## Welche Modelle und Algorithmen werden verwendet?

Erkennbar sind folgende Modell- und Algorithmusklassen:

- Technische Indikatoren und Feature Engineering:
  - Log Returns
  - EMA und EMA-Slopes
  - VWAP-/Volume-Normalisierung im Aktienexperiment
  - RSI
  - MACD
  - Bollinger Bands
  - ATR
  - ROC
  - Stochastic Oscillator
  - Cross-Asset-Features wie `btc_eth_ratio`, `btc_eth_return_diff`, `btc_eth_corr_60`
- Target-Berechnung:
  - Forward-looking Trend-Slope per linearer Regression
  - Binaere Up/Down-Labels im Crypto-Experiment
  - Trend-Slope-Target im Aktienexperiment
- Machine Learning:
  - PyTorch MLP / Feed-Forward-Netze
  - PyTorch LSTM im Crypto-Experiment, laut Doku als overfitting-anfaelliger Versuch verworfen
  - Hoeffding Tree im Aktienexperiment
  - klassischer Decision Tree im Aktienexperiment
  - StandardScaler im Crypto-Modelltraining
- Evaluation und Trading-Logik:
  - Accuracy, Precision, Recall, ROC-AUC, Confusion Matrix
  - Backtesting
  - Paper-Trading gegen Alpaca
  - Risk-Management-Regeln wie Stop Loss, Take Profit und Filter fuer Volatilitaet/Trend

## Welche Schritte der Data-Science-Pipeline sind erkennbar?

Die Experimente folgen einer fast vollstaendigen Data-Science-Pipeline:

1. Data Acquisition
   - Crypto: `crypto_data_acquisition.py` ruft Alpaca-Crypto-Bars ab und speichert CSV/Parquet lokal.
   - Aktien: `bar_retriever.py` ruft S&P-500-Minutenbars via Alpaca ab.
2. Data Quality und Data Understanding
   - Crypto-Acquisition prueft NaN, Inf, Duplikate, Preis-/Volumenvaliditaet und Timestamp-Gaps.
   - Plot-Skripte visualisieren Kurse, Volumen und Feature-Verhalten.
3. Pre-Split Preparation
   - Feature Engineering und Target-Berechnung fuer Crypto und Aktien.
   - Crypto kombiniert ETH-Features mit BTC-Targets.
4. Split
   - Crypto nutzt im aktuellen dokumentierten Pfad einen chronologischen Train/Val/Test-Split.
   - Aktienexperiment enthaelt ein Shuffle-Skript fuer Shards.
5. Feature Selection / Analyse
   - Korrelationen und Target-Korrelationen werden visualisiert.
6. Model Training
   - MLP/LSTM im Crypto-Experiment.
   - MLP-Regressor, Hoeffding Tree und Decision Tree im Aktienexperiment.
7. Model Testing
   - Testmetriken, Tree-Node-Auswertungen und Distributionsplots.
8. Deployment / Trading
   - Crypto: Paper-Trading-Varianten, Backtesting, Filter, Regime-Ansatz und Live-Performance-Analyse.
   - Aktien: One-shot Deployment mit yfinance-Daten, MLP-Embeddings, Hoeffding-Tree-Node und Alpaca-Orders.

## Welche Skripte sind zentral?

### `experiments/GroupExp1`

- `scripts/01_data_acquisition/crypto_data_acquisition.py`: ruft BTC/USD- und ETH/USD-1-Minutenbars ab, prueft Datenqualitaet und schreibt lokale CSV/Parquet-Dateien.
- `scripts/02_data_understanding/02_crypto_data_understanding.py`: Data-Understanding-Plots fuer Crypto-Daten.
- `scripts/03_pre_split_prep/crypto_data_preparation_updated.py`: zentrale Cross-Asset-Feature-Pipeline ETH -> BTC.
- `scripts/03_pre_split_prep/features_plots.py`: Feature-Analyseplots.
- `scripts/03_pre_split_prep/inspect_prep_data.py`: Inspektion vorbereiteter Daten und Feature-Verhalten.
- `scripts/04_split_data/04_crypto_split_data2.py`: chronologischer Train/Val/Test-Split.
- `scripts/07_model_training/07_feed_forward.py`: MLP-Training fuer binaere Trendklassifikation.
- `scripts/07_model_training/07_lstm.py`: LSTM-Versuch fuer Zeitreihentraining.
- `scripts/09_deployment/09_backtesting.py` und `09_Backtesting_val.py`: Backtesting-Skripte.
- `scripts/09_deployment/09_paper_trading*.py`: Paper-Trading-Varianten mit Alpaca.
- `scripts/09_deployment/Live_performance_analyzer.py`: Analyse von Live-/Paper-Trading-Ergebnissen.

### `experiments/exp_1_2`

- `scripts/01_data_acquisition/bar_retriever.py`: Alpaca-Datenabruf fuer S&P-500-Minutenbars.
- `scripts/02_data_understanding/plotter.py`: Visualisierung einzelner Aktienkurse und Korrelationen.
- `scripts/03_pre_split_prep/main.py`: Vorbereitung der Aktien-Minutendaten.
- `scripts/03_pre_split_prep/features.py`: Feature Engineering.
- `scripts/03_pre_split_prep/targets.py`: Target-Berechnung.
- `scripts/04_split_data/shuffle.py`: Shuffling/Shard-Aufbereitung mit DuckDB.
- `scripts/06_feature_selection/main.py`: Korrelationsanalyse.
- `scripts/07_model_training/01_feed_forward.py`: MLP-Regressor-Training.
- `scripts/07_model_training/02_hoeffding_tree.py`: Hoeffding-Tree-Training auf Embeddings.
- `scripts/07_model_training/02_decision_tree.py`: Decision-Tree-Training.
- `scripts/08_model_testing/evaluate_hoeffding.py` und `evaluate_dt.py`: Modell-/Tree-Evaluation.
- `scripts/09_deployment/main.py`: One-shot Deployment mit MLP-Embeddings, Hoeffding Tree und Alpaca REST-Orders.

## Welche Ergebnisse und Charts sind vorhanden?

Versionierte Ergebnisbilder sind umfangreich vorhanden.

### `experiments/GroupExp1`

Sichtbare Chart-Gruppen:

- Rohdatenplots: `01_BTCUSD_1m_raw.png`, `01_ETHUSD_1m_raw.png`
- Data Understanding: BTC/ETH-Zeitreihen, Volumen und BTC-Log-Returns
- Feature-/Target-Analyse: Class Balance, Korrelationsmatrix, Cross-Asset-Features, ETH-Feature-Distribution, Target-Korrelation
- Feature-Detailplots in `images/feature_analysis/`: ATR, Bollinger Bands, EMAs, EMA-Differenz, EMA-Slope, Log Returns, MACD, ROC, RSI, Stochastic, Volatility
- Model-/Probability- und Trading-Auswertungen: Probability Distribution, Equity Curve, Backtest-vs-Live, Trade Entries, Portfolio-Screenshots
- Analyseordner: `analysis/backtest_validation/backtest_vs_live.png` und `analysis/live_performance/live_performance_dashboard.png`

Zusaetzlich enthaelt `scripts/08_model_testing/Eval.txt` mehrere Testauswertungen fuer MLP-Konfigurationen. Die dokumentierten Test-Accuracies liegen grob um 51 Prozent; die genaue Bewertung sollte vor einer produktiven Nutzung neu reproduziert werden.

### `experiments/exp_1_2`

Sichtbare Chart-Gruppen:

- Rohdaten/Preise: AAPL-Bar-Daten, AAPL-Open, NVDA-Open
- Featureplot: `03_plot_features.png`
- Korrelationsplots: `06_correlations.png`, `06_correlations_target.png`
- Modell-/Tree-Ausgaben: Feed-Forward-Architektur, Training Metrics, Hoeffding-Tree-Graph, Hoeffding-Tree-Stats, Decision Tree
- Testing/Deployment: Distributionen ausgewaehlter Hoeffding-Nodes, Trading Performance, Step-04-Flowchart

## Welche Dateien sind bewusst nicht im Git-Repo enthalten?

Die `.gitignore` definiert explizit private oder generierte Artefakte, die nicht ins Git-Repo sollen:

- Python-Cache und virtuelle Umgebungen: `__pycache__/`, `.venv/`, `venv/`, `env/`
- IDE-Dateien: `.idea/`
- Secrets und Environments: `.env`, `*.env`, `**/keys.yaml`, `**/keys.yml`, `**/secrets.yaml`, `**/secrets.yml`
- Datenformate: `*.csv`, `*.xlsx`, `*.xls`, `*.pkl`, `*.joblib`
- Private Datenordner: `data/raw/`, `data/private/`, `private/`
- Modellartefakte: `*.pt`, `*.pth`, `*.onnx`
- Experimentartefakte: `experiments/**/data/`, `experiments/**/models/`, `experiments/**/sources/`
- Externe Dokumente/Reports: `*.pdf`

Der aktuelle `git status --ignored -uall` zeigt lokal ignorierte Artefakte, unter anderem:

- `.idea/`
- `experiments/GroupExp1/models/exp1/` mit `.pt`-Modellen und `feature_scaler.pkl`
- `experiments/exp_1_2/data/` mit CSV-Auswertungen und S&P-500-Liste
- `experiments/exp_1_2/models/` mit `.pt`, `.pkl` und Training-Log
- `experiments/exp_1_2/sources/07_Decision_Tree_vs_Hoeffding_Tree.pdf`

Ein Check der versionierten Dateien zeigte keine getrackten Dateien mit den sensiblen Endungen `.csv`, `.xlsx`, `.xls`, `.pkl`, `.joblib`, `.pt`, `.pth`, `.onnx`, `.pdf`, `.parquet` oder `.env`.

## Welche Risiken gibt es bei Public GitHub?

- API-Secrets: Mehrere Skripte erwarten `conf/keys.yaml` oder Environment-Variablen fuer Alpaca. Diese Dateien duerfen nicht committed werden.
- Live-/Paper-Trading-Code: Deployment-Skripte koennen Orders ueber Alpaca ausloesen, sobald gueltige Keys vorhanden sind. Public Code sollte klare Sicherheitsgrenzen und Paper/Live-Konfigurationen haben.
- Datenlizenzen: Rohdaten von Alpaca, yfinance oder sonstigen Quellen koennen Lizenz- oder Nutzungsbedingungen unterliegen. Rohdaten und grosse abgeleitete Datasets sollten lokal bleiben.
- Modellartefakte: Checkpoints und Pickle-Dateien koennen gross sein, private Trainingsinformationen enthalten und sind fuer Public GitHub ungeeignet.
- Pickle-Risiko: `.pkl`-Dateien sind nicht vertrauensneutral. Sie sollten nicht oeffentlich verteilt oder aus unbekannten Quellen geladen werden.
- Strategie-Offenlegung: Charts, Thresholds und Trading-Regeln verraten Teile der Strategie. Das ist fachlich nicht zwingend geheim, sollte aber bewusst entschieden werden.
- Reproduzierbarkeit: Die Experimente referenzieren lokale Daten/Modelle. Ohne diese Artefakte ist Public GitHub eher Dokumentation und Codebasis als voll reproduzierbares Forschungsarchiv.
- Zukuenftige Notebooks: Aktuell sind keine `.ipynb`-Dateien in der Dateiliste sichtbar. Falls spaeter Notebooks entstehen, koennen Outputs, Tokens, lokale Pfade oder Daten-Samples versehentlich sichtbar werden.

## Welche Teile eignen sich als Grundlage fuer eine eigene KapitalLab-Anwendung?

Als Grundlage eignen sich vor allem robuste, fachlich wiederverwendbare Bausteine:

- Datenbeschaffung als abstrahierter Adapter:
  - Alpaca-Crypto-Daten aus `crypto_data_acquisition.py`
  - Alpaca-Aktienbars aus `bar_retriever.py`
  - yfinance-Fallback aus `experiments/exp_1_2/scripts/09_deployment/main.py`
- Feature Engineering:
  - Crypto-Feature-Pipeline aus `crypto_data_preparation_updated.py`
  - Aktien-Feature-Funktionen aus `experiments/exp_1_2/scripts/03_pre_split_prep/features.py`
- Target-Definition:
  - Forward-Slope-Targets und Up/Down-Labels als wiederverwendbare Target-Builder
- Split- und Validierungslogik:
  - Chronologischer Split aus `04_crypto_split_data2.py`
  - Anti-Leakage-Gedanke aus der GroupExp1-Dokumentation
- Modelltraining:
  - MLP-Trainingsstruktur mit konfigurierbaren Hidden Sizes, Dropout, Learning Rate und Early Stopping
  - Tree-Auswertung auf Embeddings im Aktienexperiment
- Evaluation:
  - Klassifikationsmetriken, ROC-AUC, Confusion Matrix, Trading-Implikationen
  - Backtest-vs-Live-Vergleich und Live-Performance-Dashboard als Analyseidee
- Trading-Sicherheit:
  - Separierung von Signal, Risk Management und Order-Ausfuehrung
  - Filter fuer Volatilitaet und Trend als eigenstaendige Komponente

Vor einer echten KapitalLab-Anwendung waere aber Refactoring noetig: gemeinsame Module, saubere Konfiguration, klare Daten-/Modellpfade, Tests, reproduzierbare CLI-Kommandos und eine harte Trennung zwischen Research, Backtesting und Trading-Execution.
