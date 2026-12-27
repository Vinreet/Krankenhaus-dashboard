# Krankenhaus-Dashboard

Eigenprojekt: Power-BI-Dashboard zur öffentlichen Krankenhausstatistik (Destatis), 2010–2024.
Personal practice project: a Power BI dashboard on public German hospital statistics, 2010–2024.

![Dashboard](dashboard.png)

## Kernaussagen / Key findings

- 223 Krankenhäuser weniger (–11 %) seit 2010 / 223 fewer hospitals since 2010 (–11 %)
- Betten: –29.898 (–6 %) / Beds: –29,898 (–6 %)
- Fälle 2024 noch 9,6 % unter 2019 / Cases in 2024 still 9.6 % below 2019 (pre-COVID)
- Bettenauslastung / Bed occupancy: 77,2 % (2019) → 72,0 % (2024)
- Verweildauer / Length of stay: 7,9 → 7,1 Tage / days

## Vorgehen / Approach

1. **Daten / Data:** Download der Tabelle 23111-0001 aus GENESIS-Online (CSV, unverändert in `data/raw/`).
2. **Bereinigung / Cleaning:** Python (pandas) im Notebook `01_datenbereinigung.ipynb`: Titel- und Fußzeilen entfernt, Statusspalten geprüft und entfernt, Zahlenformate umgewandelt. Ergebnis in `data/clean/`.
3. **Datenqualität / Data quality:** Vollständigkeit (0 fehlende Werte), Eindeutigkeit (0 doppelte Jahre), Plausibilität (Auslastung 0–100 %), Konsistenz (Auslastung und Verweildauer selbst nachberechnet: stimmen für alle 15 Jahre mit Destatis überein).
4. **Dashboard:** Power BI Desktop (`krankenhaus_dashboard.pbix`) mit 5 KPIs für 2024 und 5 Zeitreihen.

## KPI-Definitionen / KPI definitions

| KPI | Definition |
|---|---|
| Krankenhäuser / Hospitals | Anzahl der Krankenhäuser im Jahr / number of hospitals |
| Betten / Beds | Aufgestellte Betten im Jahresdurchschnitt / beds available |
| Fälle / Cases | Stationär behandelte Patientinnen und Patienten / inpatient cases |
| Verweildauer / Length of stay | Berechnungs- und Belegungstage ÷ Fälle / patient days ÷ cases |
| Bettenauslastung / Bed occupancy | Belegungstage ÷ (Betten × Tage im Jahr) × 100 / patient days ÷ (beds × days in year) × 100 |

## Projektstruktur / Project structure

```
krankenhaus-dashboard
├── data
│   ├── raw/krankenhaeuser_deutschland.csv        Originaldaten Destatis
│   └── clean/krankenhaus_deutschland_clean.csv   bereinigte Daten
├── 01_datenbereinigung.ipynb                     Python-Bereinigung und Qualitätsprüfung
├── krankenhaus_dashboard.pbix                    Power-BI-Dashboard
├── dashboard.png                                 Screenshot
└── README.md
```

## Werkzeuge / Tools

Python 3.11 (pandas), Jupyter, Power BI Desktop, Git/GitHub

## Datenquelle / Data source

Statistisches Bundesamt (Destatis), GENESIS-Online, Tabelle 23111-0001,
abgerufen am 25.12.2026. Lizenz: Datenlizenz Deutschland – Namensnennung – Version 2.0.
Keine Patientendaten; ausschließlich öffentliche, aggregierte Statistik. / No patient data; public aggregated statistics only.
