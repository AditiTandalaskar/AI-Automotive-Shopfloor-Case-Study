# How AI Is Changing the Automotive Shop Floor

**A research-based case study on data-driven quality and uptime in automotive manufacturing, built from 12 peer-reviewed papers.**

📄 [Read the case study (PDF)](case-study.pdf) · 📝 [Read it on GitHub](case-study.md) · 📊 [Paper notes (CSV)](paper-notes.csv)

## Research question

How is automotive manufacturing using data and AI to improve quality and uptime, how mature is that evidence, and where should a mid-size supplier begin?

## Key findings

1. **Strong in the lab, harder in the plant.** Casting-defect models report 97–99.9% accuracy on curated image sets, while a pilot weld-fault model on raw plant data with rare defects reported an F1 of 0.75, partly helped by shortcut learning. The metrics differ, so this reflects a harder setting, not a direct score gap.
2. **Production success comes from narrow scope.** A weld-quality model in a pickup-truck plant monitored 800,000+ spot welds on eight weld spots and flagged 247 vehicles with cold welds that random sampling would likely have missed.
3. **Data comes before AI.** A sensor-based digital twin with no machine learning reported an 87.56% reduction in downtime. For most small and mid-size suppliers, the first step is structured, trustworthy production data.

## Charts

All values are taken from the 12 papers as reported; nothing is estimated or simulated.

**Figure 1. Evidence level of the 12 papers.** Only 2 report results from a running plant (P7, P10), 2 are pilots (P8, P11), 3 are lab-only studies (P4–P6) and 5 are reviews (P1–P3, P9, P12).

![Evidence level of the 12 reviewed papers](charts/evidence-levels.png)

**Figure 2. Evidence settings behind the reported results.** Each study's own metric, shown beside its data and evidence level. Accuracy, mAP and F1 measure different things, so this is not a performance comparison: it shows that the highest scores come from curated lab data, while the weld results come from a pilot (P8) and a live deployment (P7).

![Evidence settings behind the reported results](charts/evidence-settings.png)

**Figure 3. Maturity by area.** Only weld-quality prediction (P7) and digital twins (P10) have evidence from a running plant, and P10 used no machine learning.

![Evidence maturity by area](charts/maturity-by-area.png)

## Scope

| Area | Papers |
| --- | --- |
| Predictive maintenance for CNC machines | P1–P3 |
| Casting defect detection | P4–P6 |
| Weld-quality analytics | P7–P9 |
| Digital twins and OEE | P10–P12 |

Each paper is summarised as problem, method and result, and tagged by evidence level: lab, pilot or production.

## Recommendations for a mid-size supplier

1. Digitise downtime and quality records
2. Track OEE weekly on bottleneck machines
3. Run one narrow AI pilot, with uncertain cases routed to an inspector
4. Instrument one critical machine with a low-cost sensor
5. Evaluate honestly: missed defects, false alarms and F1, not accuracy alone

## Repository contents

| File | What it is |
| --- | --- |
| `case-study.pdf` | Full case study (PDF) |
| `case-study.md` | Same content, readable on GitHub |
| `paper-notes.csv` | The 12 papers with problem, method, result and evidence level |
| `references.bib` | Citations in BibTeX (Zotero/Mendeley/LaTeX) |
| `charts/` | The three figures: evidence levels, evidence settings, maturity by area |

## Author

**Aditi Tandalaskar** · B.Tech in Artificial Intelligence and Data Science · Chhatrapati Sambhajinagar, India

This is part of a manufacturing analytics portfolio alongside [CycleTrack Production Management System](https://github.com/AditiTandalaskar/CycleTrack-Production-Management-System) and [Demand-to-Delivery Supplier–OEM Analytics](https://github.com/AditiTandalaskar/Demand-to-Delivery-Supplier-OEM-Analytics).

## License

Text and figures are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Cited papers remain the property of their authors and publishers.
