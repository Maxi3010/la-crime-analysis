# 🚔 Kriminalitätsanalyse Los Angeles – Datenexploration

[English](README.md) · **Deutsch**

Dieses Projekt analysiert Straftaten in Los Angeles anhand eines angepassten LAPD-Datensatzes.
Ziel ist, Muster, Brennpunkte und die Altersverteilung der Opfer zu erkennen, damit die Polizei ihre Ressourcen gezielter einsetzen kann.
Die Analyse umfasst zeitliche Muster, Orte nächtlicher Straftaten und die Altersverteilung der Opfer.

---

## 🧰 Tech Stack

**Sprachen & Bibliotheken**
- Python
- pandas
- numpy
- matplotlib
- seaborn

**Tools**
- Jupyter Notebook
- GitHub Workspace / VS Code
- Git

---

## ✨ Funktionen

✔ Ermittelt die Stunde mit den meisten Straftaten
✔ Findet das Gebiet mit den meisten nächtlichen Straftaten (22:00 – 3:59 Uhr)
✔ Teilt die Opfer in 7 Altersgruppen ein und berechnet die Verteilung
✔ Explorative Datenanalyse (EDA) auf dem LAPD-Datensatz
✔ Bereinigt und bereitet die Zeit- und Altersfelder auf
✔ Fasst jede Erkenntnis verständlich zusammen

---

## 🔍 Vorgehen

1. **Datensatz laden und ansehen**
   Spaltentypen, fehlende Werte, Gesamtstruktur und Stichproben geprüft.

2. **Daten bereinigen und umformen**
   - „TIME OCC“ (HHMM) in eine Stunden-Spalte umgewandelt
   - Ungültige Altersangaben (0 oder negativ) entfernt
   - Altersgruppen für die Opfer gebildet

3. **Muster analysieren**
   - Straftaten pro Stunde gezählt
   - Gebiet mit den meisten nächtlichen Straftaten bestimmt
   - Verteilung der Opfer nach Altersgruppen berechnet

4. **Ergebnisse**
   - **Stunde mit den meisten Straftaten:** 12 (Mittag)
   - **Brennpunkt in der Nacht:** Central
   - **Altersverteilung der Opfer:**
     - 0–17: 4.528
     - 18–25: 28.291
     - 26–34: 47.470
     - 35–44: 42.157
     - 45–54: 28.353
     - 55–64: 20.169
     - 65+: 14.747

5. **Projekt strukturiert**
   Saubere Struktur angelegt: Notebook, CSV, requirements, README, gitignore.

---

## 🧠 Was ich gelernt habe

- Zeitbasierte Felder bereinigen und umformen
- Kategoriale Analysen durchführen (z. B. Gebiete, Altersgruppen)
- Mit `value_counts()` und `idxmax()` schnell zu Erkenntnissen kommen
- Ein reproduzierbares Datenprojekt auf GitHub strukturieren
- Übersichtliche Visualisierungen und Zusammenfassungen erstellen
- Zeitliche Kriminalitätsmuster und städtisches Kriminalitätsgeschehen besser verstehen

---

## ▶️ Projekt ausführen

### 1. Repository klonen
```bash
git clone https://github.com/Maxi3010/la-crime-analysis.git
cd la-crime-analysis
```
