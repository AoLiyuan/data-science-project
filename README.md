# Pinglu Canal River–Sea Intermodal Logistics Efficiency Analysis
## A Simulation of Port Coordination and Freight Network Reconfiguration

**Course project for CISC7204 — Personal Learning Forum of Practice 09: Build Your Data Science Portfolio**

The Pinglu Canal (平陆运河), opened in September 2026, is the first newly built
"river-to-sea" grand canal in the People's Republic of China. It runs 134.2 km
from the Pingtang confluence on the Xijiang (Yujiang) waterway in Hengzhou,
Nanning, south through three double-line ship locks (Madao, Qishi, Qingnian)
and down the Qinjiang River to Qinzhou Port on the Beibu Gulf. It is built to
Class-I inland waterway standards for 5,000-tonne vessels. This project
models how the canal, together with coordinated port and lock operations,
reconfigures the river–sea intermodal freight network serving southwest China
and the ASEAN market.

---

## 1. Problem / Research Question

Before the canal, cargo from Guangxi's inland river ports (Nanning, Guigang,
Liuzhou, Baise, Laibin, Chongzuo, Wuzhou) destined for ASEAN primarily
travelled east ~800+ km down the Xijiang–Pearl River to Guangzhou Port for
transshipment to ocean vessels. The canal offers a southward route that is
officially reported to shorten the inland leg by **more than 560 km**, cut
comprehensive logistics costs by **18%–30%**, and save over **RMB 5 billion
per year** in transport costs. But these headline figures are aggregate
claims; questions remain about *how* the gains arise and *how much* depends on
operational coordination rather than infrastructure alone.

The project asks three questions:

1. **Network reconfiguration.** Under a minimum-cost route assignment, how
   much do origin–destination (OD) route distances, transit times and
   door-to-door logistics costs change for each inland origin after the canal
   opens?
2. **Port coordination.** How much additional gain comes from lock
   joint-scheduling, river–sea standardized ship types (one consolidated
   port call, no barge-to-ship transshipment), and shared berths/tugs at
   Beibu Gulf ports — and what happens to lock and berth congestion?
3. **Hub shift.** How does the canal redistribute throughput and network
   centrality between Guangzhou Port and Qinzhou Port?

Three scenarios are simulated: **S0 Baseline** (no canal), **S1 Canal
opened** (new waterway, conventional operations), **S2 Canal + coordination**
(joint lock scheduling, river–sea direct vessels, coordinated berths).

## 2. Dataset Source and Usage Permissions

This is a **simulation study**, not a proprietary-data study. Two kinds of
inputs are used:

| Input | Source / basis | Permission |
|---|---|---|
| Canal length, standard (134.2 km, Class-I, 5,000 t), opening date, three locks | Pinglu Canal Group Co. (plyh.gx.cn); Guangxi Department of Transport (jtt.gxzf.gov.cn); **Ministry of Transport of China** (mot.gov.cn); Qinzhou Municipal Government | Public official information, cited |
| Headline effects: ≥560 km shorter, 18%–30% cost reduction, ≥RMB 5 bn/year savings | MOT press release, 2026-09-08; Guangxi Government; China Economic Net "三笔账" report | Public reports, cited |
| Port throughputs, berth counts | *Guangxi Statistical Yearbook* (广西统计年鉴), *China Ports Yearbook* (中国港口年鉴), Beibu Gulf Port Co. disclosures | Public statistics |
| Freight rates by mode (river / coastal / rail, RMB per tonne-km), ship speeds, lockage and dwell times | MOT waterway transport bulletins and published industry reference values | Public benchmark values |
| Maritime distances (Guangzhou / Qinzhou to ASEAN ports) | Standard maritime distance tables (e.g. China Sailing Directions / port-distance tables) | Public reference data |
| **OD cargo matrix (tonnage per origin × ASEAN destination)** | **Illustrative synthetic matrix** (deterministic, seeded), calibrated to be proportionally consistent with published inland-port throughputs | Created by this project; no personal or restricted data |

**Why synthetic OD data:** OD-level freight flow matrices between individual
inland river ports and foreign ports are **not publicly available** in China.
The matrix is generated from a documented, deterministic parameter table in
Cell 3 of the notebook (fixed random seed), so every figure is fully
reproducible. The parameter tables are saved as CSVs under `data/` and are
released under **CC0 1.0**; the code is released under the **MIT License**.
**No passwords, API keys, personal data or restricted datasets are used.**

## 3. Methods and Tools Used

* **Network modelling** — a directed multi-edge graph (inland waterway,
  canal, coastal feeder, ocean shipping) built with `networkx 3.x`, nodes
  carrying geographic coordinates and ports carrying berth capacity. The
  existing Nanning–Qinzhou rail-sea corridor is deliberately excluded from
  the bulk assignment (it serves a separate, capacity-constrained
  containerized pool); its reference parameters remain in the notebook.
* **Shortest-path assignment** — Dijkstra assignment on a generalized-cost
  weight (transport cost + value-of-time + transshipment penalty) for every
  OD pair, under three scenarios.
* **Queuing simulation** — M/M/c (Erlang-C) models for the three double-line
  locks and for container/multipurpose berths at Guangzhou, Qinzhou,
  Fangchenggang and Beihai, yielding utilization and average waiting time.
* **Network-structure analysis** — weighted betweenness centrality,
  port-throughput shares, modal split and edge load before/after the canal.
* **Sensitivity analysis** — interpolation of coordination strength
  (0–100%) to separate infrastructure gains from operational gains.
* **Reproducibility** — deterministic synthetic data (`numpy` seed 42),
  `pandas` for data handling, `matplotlib` for all figures.

Tooling: Python 3.10+ (developed/tested on 3.13), Jupyter Notebook.

## 4. Key Findings and One Limitation

Key findings (exact numbers are produced by the notebook for the modeled
4,480 x 10k-tonne ASEAN-bound cargo pool; they reproduce the officially
reported 18–30% cost-reduction range):

1. **Distance effect (structural).** The Nanning -> gateway inland leg drops
   from 825 km (Guangzhou) to 289.2 km (Qinzhou via the canal) — about 536
   km, consistent with the official "more than 560 km" headline for the
   wider south-west catchment. The weighted average inland leg across all
   seven origins falls from 767 km to 446 km (S1/S2), and total
   door-to-door distance from 2,922 km to 2,287 km.
2. **Cost effect (S1).** With the canal open but with conventional
   operations, weighted average door-to-door cost falls from RMB 166.7/t to
   127.5/t (**−23.5%**), transit time from 168.5 h to 130.8 h (**−22.4%**),
   equivalent to about **RMB 1.76 billion/year** for the modeled pool (the
   official >RMB 5 bn figure covers a much larger cargo base).
3. **Coordination effect (S2).** Full coordination — river–sea direct
   vessels with one consolidated port call, joint lock scheduling, and
   coordinated berths/tugs — reduces cost to RMB 120.6/t (**−27.7%**) and
   transit time to 117 h (**−30.6%**). Average per-lock waiting drops from
   0.22 h (46% utilization) to 0.10 h (37%), and Qinzhou berth utilization
   stays healthy at 62% (vs 74% in S1).
4. **The hub shifts south.** Qinzhou captures 87.7% of the modeled gateway
   throughput; Wuzhou keeps its east-bound route via Guangzhou. Weighted
   betweenness centrality transfers sharply from Guangzhou (0.337 -> 0.026)
   to Qinzhou (0.005 -> 0.447).

**Limitation (stated honestly):** the OD matrix is a synthetic, illustrative
parameterization rather than observed customs or waybill data, and the
M/M/c queue assumes Poisson arrivals and exponential service times. Absolute
throughput, savings and waiting-time values are therefore **scenario
estimates, not forecasts**; the robust contribution is the comparative,
order-of-magnitude and mechanism analysis. A production study should replace
the OD matrix with customs / port-authority microdata and calibrate
service-time distributions empirically.

## 5. Instructions for Running the Analysis

```bash
# 1. Clone the repository
git clone https://github.com/AoLiyuan/data-science-project.git
cd data-science-project

# 2. (Recommended) create a virtual environment
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

# 3. Install dependencies
python -m pip install -r requirements.txt

# 4. Run the notebook
jupyter notebook analysis.ipynb
#    Kernel -> Restart & Run All
```

The notebook first writes the parameter/network/OD tables to `data/` and then
saves all figures to `outputs/` (at least four visualizations):

* `fig1_network_maps.png` — freight network topology and assigned flow, S0 vs S1/S2;
* `fig2_od_cost_distance.png` — OD-level distance/cost comparison across scenarios;
* `fig3_port_and_lock.png` — port throughput share, berth utilization and lock waiting time;
* `fig4_centrality_sensitivity.png` — hub centrality shift and sensitivity to coordination strength.

No network access is required at runtime; everything is computed from the
deterministic in-notebook tables.

## Repository Structure

```
data-science-project/
├── README.md
├── requirements.txt
├── analysis.ipynb
├── data/                 # generated parameter / network / OD tables (CSV)
└── outputs/              # generated figures (PNG)
    ├── fig1_network_maps.png
    ├── fig2_od_cost_distance.png
    ├── fig3_port_and_lock.png
    └── fig4_centrality_sensitivity.png
```

## 6. Peer Feedback and Revision

This project was reviewed by a classmate before the portfolio was released. The feedback received, the improvement made, and the corresponding revision are recorded below for verification.

| # | Peer feedback | Improvement made | Addressed in |
|---|---|---|---|
| 1 | "The README clone command still uses a `<your-username>` placeholder, and the documented folder layout does not match the files actually in the repository, so a reviewer cannot reproduce the analysis by following the README." | Replaced the placeholder with the real repository URL and corrected the Repository Structure section to match the actual `data/` and `outputs/` folders; the run steps were checked against `requirements.txt` and `analysis.ipynb`. | Revision commit on `main`: *"Fix README clone URL, match repository structure, and record peer feedback"* |
| 2 | "The limitation of the synthetic OD matrix and the M/M/c assumption should be stated next to the findings, not only at the end of the report." | Kept the limitation directly under the Key Findings section and restated it in the project's next-iteration note on the portfolio page. | Same revision commit |
| 3 | "Figures should carry clear axis titles and units so a reader can interpret the plots without opening the notebook." | Verified each figure has axis titles and units (km, RMB/t, hours, utilization %); the figure captions on the portfolio page were re-matched to the correct plots. | Same revision commit |

The exact commit hash is recorded in the repository commit history (latest commit on the `main` branch after this revision).

## References

1. Ministry of Transport of China, *平陆运河将于9月16日建成通航* (2026-09-08).
   https://www.mot.gov.cn/xinwen/jiaotongyaowen/202609/t20260908_4223957.html
2. Guangxi Department of Transport, *刘可向世界分享平陆运河可持续交通建设实践成果* (2026-09-23).
   http://jtt.gxzf.gov.cn/xwdt/tpxw/t28160397.shtml
3. Pinglu Canal Group Co., Ltd., project overview. https://www.plyh.gx.cn/channels/3.html
4. Qinzhou Municipal Government, *世纪工程平陆运河建成通航* (2026-09-16).
   http://www.qinzhou.gov.cn/dtxx/zwyw/t28137028.shtml
5. Guangxi Zhuang Autonomous Region Government, *新中国首条通江达海的运河——平陆运河通航* (2026-09-17).
   http://www.gxzf.gov.cn/zzqzyxx/t28138664.shtml
6. China Economic Net, *从三笔账读懂平陆运河* (2026-09-14).
   http://i1.ce.cn/district/newarea/roll/202609/t20260914_3211873.shtml
7. *Guangxi Statistical Yearbook*; *China Ports Yearbook* (port throughput / berth benchmarks).

## License

Code: MIT. Data tables generated in this project (`data/`): CC0 1.0.
