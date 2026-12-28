# How AI Is Changing the Automotive Shop Floor

*Data-Driven Quality and Uptime in Automotive Manufacturing: a research-based case study of 12 papers*

**Aditi Tandalaskar** · December 2026 · [PDF version](case-study.pdf)

**Abstract.** This case study examines how automotive manufacturers and suppliers use data analytics and AI to improve product quality and machine uptime, and how much of that work has moved from the lab to the shop floor. I reviewed 12 papers across four areas: predictive maintenance for CNC machines, casting defect detection, weld-quality prediction, and digital twins with OEE (Overall Equipment Effectiveness). The evidence shows a consistent pattern. AI performs very well on curated lab datasets, and succeeds in real plants mainly when the use case is narrow and the data is reliable. The strongest production example is a car plant whose weld-quality model monitored more than 800,000 spot welds and flagged 247 vehicles with cold welds that random sampling would likely have missed. For most small and mid-size suppliers, the first step is not AI itself but structured, trustworthy production data.

## Why I chose this topic

I recently finished an internship at a small CNC/VMC manufacturing company that makes parts for two- and three-wheelers. One pain point stood out: machine work logs were kept on paper. Writing them took time, and the data was hard to use for real insight into OEE, efficiency, operator performance or company growth. That is when I started digitising the process and built an internal production management system. The experience made me want to understand how AI, data and workflow automation are being used across this industry.

## 1. Introduction

Automotive manufacturing is under pressure to deliver higher quality and higher uptime at lower cost, which makes it a natural testing ground for data analytics and AI.

- **Margin pressure.** Unplanned downtime and scrap directly erode thin supplier margins. One review estimates that sudden equipment downtime costs industry about $50 billion a year ([Yedurkar et al., 2025](https://doi.org/10.1109/ACCESS.2025.3579204)).
- **Quality demands.** Vehicle makers expect near-zero defects, while manual visual inspection is slow; one study cites roughly 80% accuracy for human inspection in industry ([Sundaram & Zeid, 2023](https://doi.org/10.3390/mi14030570)).
- **The EV shift.** Electric vehicles introduce new processes, such as laser welding of battery packs, for which plants have less experience and historical data ([Wang et al., 2025](https://doi.org/10.1007/s40194-025-01951-5)).

The question is especially relevant in India. A 2026 review of the Pune automotive region notes that the Chakan zone alone hosts more than 700 small and mid-size component suppliers, and cites Industry 4.0 adoption in Indian automotive at about 17% ([Gosavi et al., 2026](https://doi.org/10.3389/fmech.2026.1808820)).

**Research question:** *How is automotive manufacturing using data and AI to improve quality and uptime, how mature is that evidence, and where should a mid-size supplier begin?*

## 2. Method

I selected 12 papers from Google Scholar, IEEE Xplore, ScienceDirect and MDPI, using searches such as "predictive maintenance CNC machine learning", "casting defect detection CNN", "weld quality prediction machine learning" and "digital twin automotive OEE". Each area includes at least one review for context and one or more primary studies that report measurable results. Every paper was summarised as problem, method and result, and tagged by the source of its evidence:

- **Lab:** public or experimental datasets
- **Pilot:** real plant data, evaluated offline or on a single line
- **Production:** deployed in a running plant, with reported outcomes

## 3. Paper notes

| # | Paper | Problem | Method | Result | Evidence |
| --- | --- | --- | --- | --- | --- |
| P1 | [Kasiviswanathan et al., 2024](https://doi.org/10.3390/jsan13050053) | Real-time tool wear monitoring on CNC turning centres | Review of sensing (force, vibration, acoustic, temperature) and ML | Reported accuracies of about 90–98%; tool wear linked to up to 20% of machine downtime | Review |
| P2 | [Yedurkar et al., 2025](https://doi.org/10.1109/ACCESS.2025.3579204) | Predicting remaining useful life of cutting tools | Systematic review of 219 documents | Multi-sensor setups outperform single sensors; cost and changing conditions limit adoption | Review |
| P3 | [Fernandes et al., 2022](https://doi.org/10.1007/s10489-022-03344-3) | Performance of fault prediction in real factories | Review of 44 studies using industrial data | Concept drift and scarce failure labels are the main barriers | Review |
| P4 | [Ferguson et al., 2018](https://doi.org/10.1520/SSMS20180033) | Detecting casting defects in X-ray images | Mask R-CNN with transfer learning; 2,727 images | mAP of 0.957, up from 0.651 without pretraining | Lab |
| P5 | [Sundaram & Zeid, 2023](https://doi.org/10.3390/mi14030570) | Automating visual inspection of castings | Custom CNN; 7,348 images from an Indian casting SME | 99.86% accuracy, no missed defects in 715 test images | Lab |
| P6 | [Habibpour et al., 2021](https://arxiv.org/abs/2107.11643) | Classifiers give no measure of confidence | Pretrained CNN features with an ensemble for uncertainty; 1,300 images | About 99% accuracy; most errors flagged as uncertain | Lab |
| P7 | [Chuenmee et al., 2025](https://doi.org/10.1016/j.rineng.2024.103570) | Moving from sampled to 100% weld inspection | Five ML models on welding-robot data from a Thai pickup-truck plant | XGBoost 97.1%; deployed 2023–2024 on 800,000+ welds, flagging 247 vehicles with cold welds | Production (one plant) |
| P8 | [Ciravegna et al., 2024](https://doi.org/10.3390/electronics13183693) | Predicting faulty spot welds from robot logs | Tree and time-series models; 1,976 welds, 4% defective | Best F1 of 0.75, lower once shortcut features were removed | Pilot |
| P9 | [Wang et al., 2025](https://doi.org/10.1007/s40194-025-01951-5) | Gap between lab and plant for welding ML | Review of spot welding and EV battery laser welding | Most studies are lab-based; plant data is unlabelled and non-stationary | Review |
| P10 | [Mendi, 2022](https://doi.org/10.3390/s22186963) | Reducing downtime on an automotive line | Sensor-fed digital twin in a Turkish plant | Downtime reported down 87.56%; no ML used | Production (one plant) |
| P11 | [Kampa, 2023](https://doi.org/10.3390/app132212261) | Planning output on a new exhaust-system line | Discrete-event simulation twin synced with live WIP data | OEE 77.98% vs 80% target; optimal WIP raised output about 10% | Pilot |
| P12 | [Gosavi et al., 2026](https://doi.org/10.3389/fmech.2026.1808820) | Productivity drivers in Pune passenger-car assembly | Systematic review of 207 studies | Cost, legacy equipment and skills gaps constrain smaller suppliers | Review |

## 4. Literature review

All four areas follow the same pattern: strong results on lab data, weaker or narrower results in real plants, and a shared set of barriers.

### 4.1 Predictive maintenance for CNC machines

Predictive maintenance uses sensor data to warn of tool wear or machine failure before it causes a stoppage. The motivation is clear: tool wear alone is linked to up to 20% of machine downtime (P1). Models using vibration, cutting force, acoustic emission or motor current report accuracies of about 90–98% (P1), and combining several sensors is more reliable than relying on one (P2).

The difficulty is transfer to production. A review restricted to studies with real industrial data found only 44 (P3). The two main barriers were **concept drift**, where a change in material, tooling or shift quietly degrades the model, and the scarcity of labelled failure data, since well-run plants rarely let machines fail (P3).

### 4.2 Casting defect detection

Computer vision for casting defects shows the strongest lab results of the four areas. A Mask R-CNN model trained on 2,727 X-ray images reached an mAP of 0.957; without pretraining, the same approach scored only 0.651 (P4). Transfer learning therefore makes the approach practical for plants without large image libraries.

Using images from a small casting company in Gujarat, a simple CNN achieved 99.86% accuracy (P5). A second study on the same type of images added uncertainty estimation, so that most incorrect predictions were flagged as low-confidence and could be routed to a human inspector (P6). Neither model, however, was validated on a live production line.

### 4.3 Weld-quality analytics

A car body contains around 4,000 to 6,000 spot welds (P9), and most plants verify them by sampling a few bodies per shift. Welding provides both the strongest production result and the clearest warning in this review.

In a Thai pickup-truck plant, an XGBoost model trained on signals already logged by the welding robots (voltage, current, resistance) reached 97.1% accuracy on held-out data. Deployed in 2023–2024 on eight weld spots, it monitored more than 800,000 welds and flagged 247 vehicles with cold welds that random sampling would likely have missed (P7).

In contrast, a study at another automotive plant used 1,976 welds, of which only 4% were defective. The best model reached an F1 score of 0.75, and part of that performance came from shortcut learning: the model learned *which spot* tends to fail rather than *what a defective weld looks like* (P8). A major review explains the gap: plant materials and welding schedules change weekly, and lab data cannot capture that variability (P9).

### 4.4 Digital twins and OEE

A digital twin is a live digital model of a machine or line. In a Turkish automotive plant, a twin fed by simple sensors (robot servo temperature, CNC speed, dust) reported an 87.56% reduction in downtime, without any machine learning (P10). A simulation twin of an exhaust-system line was used to set work-in-progress buffers, raising output by about 10%; its OEE was 77.98% against an 80% target (P11).

## 5. How AI could change the shop floor

The benefits are real, but the production successes in this review come from narrow, well-defined use cases rather than plant-wide systems.

**Benefits**

- **Less unplanned downtime:** early warning of tool wear and machine faults (P1, P2, P10)
- **Earlier defect detection:** inspection of every part rather than a sample (P4, P5)
- **Less scrap and rework:** weak welds caught before the body moves downstream (P7)
- **Better flow:** simulation-based planning of buffers and shifts (P11)
- **Traceability:** linking defects to a specific machine, tool or batch (P7, P10)

**Risks**

- **Concept drift:** models degrade when tools, materials or schedules change (P3, P9)
- **Shortcut learning:** high scores for the wrong reasons (P8)
- **False alarms:** too many alerts erode operator trust (P1)
- **Cost and skills:** sensors, retrofits and trained staff are expensive (P2, P12)

**Maturity by area**

| Area | Strongest real-world evidence | Maturity |
| --- | --- | --- |
| Predictive maintenance (CNC) | Mostly lab studies; few industrial ones (P3) | Lab to early pilot |
| Casting defect detection | 99.86% on curated images, not yet on a live line (P5) | Lab |
| Weld-quality prediction | 800,000+ welds monitored in one plant (P7) | Production, narrow scope |
| Digital twins and OEE | 87.56% downtime reduction in one plant, no ML (P10) | Production, no AI |

## 6. What I expected vs what I found

| Expectation | Finding |
| --- | --- |
| AI is already widespread in automotive plants | Industry 4.0 adoption in Indian automotive is cited at about 17% (P12) |
| Higher accuracy means a better system | 99.86% on curated images (P5) says little about messy plant data, where a pilot reported an F1 of 0.75 (P8) |
| AI is deployed plant-wide | The largest production success covered eight weld spots on two robots (P7) |
| Results require AI | A sensor-based twin without ML delivered a large downtime reduction (P10) |
| A trained model stays accurate | Models degrade as tools, materials and schedules change (P3, P9) |

## 7. Comparison and gaps

The literature agrees on *what* AI can do; results differ on *how well* it works, depending mainly on whether the data comes from a lab or a running plant.

**Where the evidence agrees**

- Sensor data and ML detect tool wear and defects reliably under controlled conditions (P1, P4, P5).
- Transfer learning reduces the amount of plant data required (P4, P6).
- The same barriers recur in every area: scarce labels, concept drift, cost and trust (P2, P3, P9).

**Where it differs**

- **Lab vs plant:** lab studies report 97–99.9% accuracy on curated datasets (P5, P6), while a pilot on raw plant data with rare defects reported an F1 of 0.75 (P8). The metrics differ, so this shows a change in setting and difficulty, not a direct score gap.
- **Narrow vs broad scope:** the one production AI success worked because its scope was narrow and the model was retrained with production data (P7).
- **Visibility vs prediction:** some of the largest gains came from monitoring alone, before any ML (P10).

**What small and mid-size suppliers lack**

1. **Connected machines:** legacy equipment is common and retrofits are costly (P2, P12).
2. **Structured, labelled data:** downtime reasons and defect records are often kept on paper or inconsistently (P3, P9).
3. **Combined skills:** staff who understand both the process and the data (P12).
4. **Local evidence:** little plant-level data from Indian suppliers exists to build a business case (P12).

## 8. Recommendations

For a mid-size automotive supplier, the evidence points to starting with data foundations and one narrow, measurable pilot.

1. **Digitise downtime and quality records.** Capture machine, reason code, start and end time in a structured form. This low-cost step builds the history every model depends on (P3, P9).
2. **Track OEE weekly on bottleneck machines.** Split losses into availability, performance and quality; visibility alone produced the largest gain in this review (P10, P11).
3. **Run one narrow AI pilot.** For example, quality prediction on a single weld spot or vision inspection of one cast part using a pretrained model, with uncertain cases routed to an inspector (P5, P6, P7).
4. **Instrument one critical machine.** Add a low-cost current or vibration sensor to the machine with the most tool-related stops, and log tool changes so failures can be labelled (P1, P2).
5. **Evaluate honestly.** Report missed defects, false alarms and F1 rather than accuracy alone, and plan for retraining when tools or materials change (P7, P8).

## 9. Charts

All three charts are drawn from the values reported in the 12 papers (Section 3); none of the numbers are estimated or simulated.

**Figure 1. Evidence level of the 12 papers.** Five papers are reviews, three use lab data, two are pilots and two report results from a running plant.

![Evidence level of the 12 reviewed papers](charts/evidence-levels.png)

**Figure 2. Evidence settings behind the reported results.** Each study's own metric is shown as reported, beside its data and evidence level. Accuracy, mAP and F1 measure different things, so the figure is not a performance comparison. It shows that the highest scores come from curated lab datasets, while the weld studies come from a pilot on plant data (P8, F1 0.75) and a live deployment (P7). It does not show that real-world models are necessarily less accurate.

![Evidence settings behind the reported results](charts/evidence-settings.png)

**Figure 3. Maturity by area.** Each circle counts the papers in an area at each evidence level. Only weld-quality prediction (P7) and digital twins (P10) reach production, and P10 used no machine learning.

![Evidence maturity by area](charts/maturity-by-area.png)

## 10. Limitations

- **Scope:** 12 papers, about three per area, mostly open-access.
- **Curated datasets:** the highest scores come from public or lab image sets rather than live lines (P4, P5, P6).
- **Single-site studies:** each real-plant study (P7, P8, P10, P11) covers one plant or line.
- **No controlled trials:** no paper compares AI and non-AI lines over the same period.
- **Limited Indian data:** only P5 (data source) and P12 (review) are India-specific.

## References

1. Kasiviswanathan, S., Gnanasekaran, S., Thangamuthu, M., & Rakkiyannan, J. (2024). Machine-learning- and Internet-of-Things-driven techniques for monitoring tool wear in machining process: A comprehensive review. *Journal of Sensor and Actuator Networks, 13*(5), 53. https://doi.org/10.3390/jsan13050053
2. Yedurkar, D. P., Schlech, T., & Sause, M. G. R. (2025). A systematic review on smart and predictive maintenance in tool condition monitoring. *IEEE Access, 13*. https://doi.org/10.1109/ACCESS.2025.3579204
3. Fernandes, M., Corchado, J. M., & Marreiros, G. (2022). Machine learning techniques applied to mechanical fault diagnosis and fault prognosis in the context of real industrial manufacturing use-cases: A systematic literature review. *Applied Intelligence, 52*(12), 14246–14280. https://doi.org/10.1007/s10489-022-03344-3
4. Ferguson, M. K., Ak, R., Lee, Y.-T. T., & Law, K. H. (2018). Detection and segmentation of manufacturing defects with convolutional neural networks and transfer learning. *Smart and Sustainable Manufacturing Systems, 2*. https://doi.org/10.1520/SSMS20180033
5. Sundaram, S., & Zeid, A. (2023). Artificial intelligence-based smart quality inspection for manufacturing. *Micromachines, 14*(3), 570. https://doi.org/10.3390/mi14030570
6. Habibpour, M., Gharoun, H., Tajally, A., Shamsi, A., Asgharnezhad, H., Khosravi, A., & Nahavandi, S. (2021). An uncertainty-aware deep learning framework for defect detection in casting products. *arXiv:2107.11643*. https://arxiv.org/abs/2107.11643
7. Chuenmee, N., Phothi, N., Chamniprasart, K., Khaengkarn, S., & Srisertpol, J. (2025). Machine learning for predicting resistance spot weld quality in automotive manufacturing. *Results in Engineering, 25*, 103570. https://doi.org/10.1016/j.rineng.2024.103570
8. Ciravegna, G., Galante, F., Giordano, D., Cerquitelli, T., & Mellia, M. (2024). Fault prediction in resistance spot welding: A comparison of machine learning approaches. *Electronics, 13*(18), 3693. https://doi.org/10.3390/electronics13183693
9. Wang, P. E., Ghassemi-Armaki, H., Pour, M., Zhao, X., Ma, J., Sattari, K., & Carlson, B. (2025). Applicable and generalizable machine learning for intelligent welding in automotive manufacturing. *Welding in the World, 69*, 1349–1384. https://doi.org/10.1007/s40194-025-01951-5
10. Mendi, A. F. (2022). A digital twin case study on automotive production line. *Sensors, 22*(18), 6963. https://doi.org/10.3390/s22186963
11. Kampa, A. (2023). Modeling and simulation of a digital twin of a production system for Industry 4.0 with work-in-process synchronization. *Applied Sciences, 13*(22), 12261. https://doi.org/10.3390/app132212261
12. Gosavi, A., Shahare, P., Gund, S., & Paraye, P. (2026). Optimizing assembly line productivity in passenger car manufacturing: A comprehensive review with evidence from the Pune automotive region. *Frontiers in Mechanical Engineering, 12*. https://doi.org/10.3389/fmech.2026.1808820
