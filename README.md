# KapitalLab

KapitalLab ist ein Data-Science-Projekt zur Analyse von Finanzmarktdaten. Der aktuelle Stand umfasst Experimente zu Feature Engineering, Machine Learning, Backtesting und Trading-naher Auswertung.

Das Repository dient als Lern-, Forschungs- und Portfolio-Projekt. Es ist keine Anlageberatung und enthaelt keine Empfehlung zum Kauf oder Verkauf von Finanzinstrumenten.

## Projektstatus

Die initiale Projektbereinigung und Dokumentation ist abgeschlossen. Der aktuelle Fokus liegt darauf, den bestehenden Experimentcode nachvollziehbar zu machen, sensible Artefakte vom oeffentlichen Repository zu trennen und eine belastbare Grundlage fuer die naechsten Entwicklungsschritte zu schaffen.

Naechster Schritt ist das Refactoring der bestehenden Skripte und der Aufbau sauberer, wiederverwendbarer Module.

## Inhalte des Repositories

### `experiments/exp_1_2`

Dieses Experiment beschaeftigt sich mit S&P-500-Minutenbars, technischen Features, Machine-Learning-Modellen und einer Trading-Strategie auf Basis von Modell-Embeddings und Baumverfahren. Erkennbar sind unter anderem Datenbeschaffung, Feature Engineering, Feature Selection, Modelltraining, Evaluation und ein Deployment-Skript fuer Alpaca.

Weitere Details: [experiments/exp_1_2/Exp_1_2.md](experiments/exp_1_2/Exp_1_2.md)

### `experiments/GroupExp1`

Dieses Experiment untersucht Crypto-Marktdaten fuer BTC/USD und ETH/USD. Im Mittelpunkt steht eine Cross-Asset-Strategie, bei der ETH-Features zur Vorhersage kurzfristiger BTC-Trendrichtungen genutzt werden. Das Experiment enthaelt Skripte fuer Datenbeschaffung, Feature Engineering, chronologische Splits, MLP-/LSTM-Modellversuche, Backtesting, Paper-Trading und Live-Performance-Auswertung.

Weitere Details: [experiments/GroupExp1/GroupExp1.md](experiments/GroupExp1/GroupExp1.md)

### `docs/`

Der Ordner `docs/` enthaelt die technische und fachliche Bestandsaufnahme des Projekts, die geplante Roadmap und Regeln zur Trennung zwischen oeffentlichen und privaten Projektbestandteilen.

## Technologien

Im Projekt sind folgende Technologien und Methoden erkennbar:

- Python
- Pandas und NumPy
- PyTorch
- scikit-learn
- DuckDB
- Alpaca API
- yfinance
- Machine Learning
- Backtesting
- technische Indikatoren wie EMA, RSI, MACD, Bollinger Bands, ATR, ROC und Stochastic Oscillator

## Oeffentliche und private Trennung

Das oeffentliche Repository soll Code, Dokumentation und nicht-sensitive Diagramme enthalten. Rohdaten, abgeleitete grosse Daten, Modelle, Scaler, API-Keys, Secrets, PDFs, Trading-Journals und lokale Artefakte bleiben privat oder lokal.

Diese Trennung ist wichtig, weil Finanzmarktdaten, Modellartefakte und API-Zugangsdaten sensible oder lizenzrechtlich relevante Informationen enthalten koennen.

Details stehen in der [Public / Private Policy](docs/public_private_policy.md).

## Dokumentation

- [Projektreview](docs/project_review.md): Technische und fachliche Bestandsaufnahme des bestehenden Projekts.
- [Roadmap](docs/roadmap.md): Geplante Entwicklungsschritte von Dokumentation bis Dashboard/Web-App.
- [Public / Private Policy](docs/public_private_policy.md): Regeln fuer oeffentliche und private Dateien, Artefakte und Commits.

## Roadmap

Die weitere Entwicklung ist in mehrere Phasen gegliedert:

1. Dokumentation und Bereinigung
2. Refactoring der bestehenden Skripte
3. Aufbau eines sauberen Analyse-Moduls
4. Aufbau eines Backtesting-Moduls
5. Aufbau eines Machine-Learning-Moduls
6. Dashboard oder Web-App

Ziel ist es, die aktuellen Experimente schrittweise in eine klarere, modularere KapitalLab-Struktur zu ueberfuehren.

## Reproduzierbarkeit

Das oeffentliche Repository enthaelt bewusst nicht alle Rohdaten, Modellartefakte, externen PDFs und Zugangsdaten. Einige Experimente sind daher ohne lokale Daten, lokale Modelle oder gueltige API-Keys nicht vollstaendig ausfuehrbar.

Die vorhandenen Skripte und Dokumentationen zeigen die Struktur, Methoden und bisherigen Arbeitsschritte, ersetzen aber keine vollstaendige reproduzierbare Forschungsumgebung.

## Disclaimer

Dieses Projekt dient ausschliesslich Lern-, Forschungs- und Portfoliozwecken. Es stellt keine Anlageberatung dar und ist keine Empfehlung zum Kauf, Verkauf oder Halten von Finanzinstrumenten.

Trading und Investieren sind mit Risiken verbunden. Ergebnisse aus Backtests, Paper-Trading oder historischen Analysen lassen keine verlaesslichen Rueckschluesse auf zukuenftige Ergebnisse zu.
