# Nordic Power Lab

Live 24/7 data platform, probabilistic 15-minute imbalance forecasting, and evaluated LLM tooling for the Danish power market (DK1/DK2) built from open data. Every feed is stored with fetch timestamps (as-of vintages), live models run against strong rules in a sealed append-only ledger, and every failure stays in the record.

**Live dashboard:** **[Status Page](https://julymarc.github.io/nordic-power-lab/status/)** *(updated every 30 min — live DK1/DK2 forecasts, feed freshness, issuance/scoring counts, zero JS)*

## Core Artifacts

| Artifact | Problem | Key Result |
|---|---|---|
| **[Imbalance-price nowcast](nowcast.md)** | Forecast the `imbalance − day-ahead` distribution 30 min to 3 h ahead in DK1/DK2 | Boosted hurdle model beats simple rules by **0.6–4.9% CRPS** in backtest (**0.2–1.9%** vs linear quantile regression on the same inputs); live mFRR activations reveal running-quarter direction 30–45 min early. Economic value (wind close-out): **v1 withdrawn after accounting audit; corrected pre-registered v2 running live since 16 Nov** (first look 18 Dec). |
| **[15-minute day-ahead shift](mtu15.md)** | Measure how Danish physical interconnector flows changed as markets moved to 15-min MTU (Mar & Oct 2025) | Hour-boundary flow share fell **−10.5 pp** (DK1) and **−7.6 pp** (DK2); ENTSO-E day-ahead schedules turned quarter-hourly across all SDAC borders while Viking Link (GB, outside SDAC) stayed hourly (`H ≈ 0.99`). |
| **[REMIT UMM Parser & Verified Brief](ai-umm-brief.md)** | Extract outage causes/MW from multilingual REMIT UMMs and generate hallucination-checked daily trader briefs | Hybrid rules + LLM parser cuts LLM calls by **48%** while recovering TSO/grid constraints (**0.93** LLM recall vs **0.00** structured flags / **0.47** rules, 150-msg gold set). Daily SQL-grounded morning brief runs **24/24 days** with deterministic `[F1..F19]` numeric verification & mutation testing (~$0.08/day). |

![V3 CRPS skill against three yardsticks](fig/hero_yardsticks.png)

*Backtest CRPS skill of the live imbalance model (`V3`) against three progressively stronger benchmarks per area and horizon (98.3% intervals; live model-vs-rule scores remain sealed until the checkpoints below).*

## Role-Based Entry Points

- **Data / Platform Engineering:** Two-timestamp DuckDB + Parquet vintage store (Energinet every 10 min, ENTSO-E hourly), strict as-of queries, HTTP 429 pacing, automated freshness/completeness alerting, daily snapshots + weekly off-site backups, zero-JS SVG status page. Start with **[INCIDENTS.md](INCIDENTS.md)** (5 weeks of real unattended-production incidents) and **[KNOWN_LIMITS.md](KNOWN_LIMITS.md)**.
- **Quant / Power Forecasting:** 15-min probabilistic imbalance nowcast (regime classifier + heteroscedastic magnitude + tail quantiles), as-of feature parity, strong trailing and linear benchmarks, sealed append-only scoring ledger, and live mFRR activation timing. Start with **[nowcast.md](nowcast.md)**, **[mtu15.md](mtu15.md)**, and **[KNOWN_LIMITS.md](KNOWN_LIMITS.md)**.
- **AI Engineering / Tooling:** Hybrid LLM + rules extraction on Nord Pool REMIT UMMs with paired bootstrap evaluation (`S / R / L / H`, macro-F1 / grid recall / cost / latency trade-offs) plus a production daily morning brief with deterministic numeric citation checking, retry/template fallback, and automated mutation testing. Start with **[ai-umm-brief.md](ai-umm-brief.md)** and **[INCIDENTS.md](INCIDENTS.md)**.

## Live Pipeline & Sealed Checkpoints

- **Cadence:** Energinet polled every 10 min; ENTSO-E hourly; forecasts issued every 15 min across DK1/DK2 (`30 min`, `1 h`, `3 h`); models refit and scored daily into an append-only ledger; verified morning brief generated daily; status page published every 30 min.
- **Sealed evaluation dates** (no tuning on live scores before unsealing):
  - **16 Dec 2026** — Round 1 (`M1` direction skill, 29 days live): **not passed**. Worse than the best simple rule in 3 of 4 cells, no advantage shown in the fourth
  - **18 Dec 2026** — Round 2/3 descriptive 28-day checkpoint (`V3`, `V3E`, `F6L` vs rules & linear benchmark `C3`, plus wind close-out value v2.1)
  - **27 Dec 2026** — Running-quarter mFRR read forward test (28-day window)
  - **18 Feb 2027** — Primary 90-day live decision (`V3`, `V3E`, `F6L`, value v2.1)

## Code

The code is in a private repository, available on request. It includes the data platform (`datasets`, `eds`, `entsoe`, `store`, `checks`, `cli`), the live forecasting pipeline (`nowcast`, `nowcast_model`, `nowcast_features`, `nowcast_hurdle`, `nowcast_v3`, plus the shadow-model modules it imports from `studies/`), the status page (`status_page_v2`), the AI modules (`umm`, `umm_parse`, `brief`), 105 unit tests, a Dockerfile and the CI workflow. Not included: one-off research scripts and sealed scorers, operational scripts and configuration, the data store, the UMM labelling guide and gold set, and any raw REMIT UMM text.

```
pip install -e ".[dev,model,figures]"
ruff check src tests && ruff format --check src tests && pytest -q
docker build -t nordic-power-lab . && docker run --rm nordic-power-lab --help
```

## Data & Attribution

- **Source:** Energinet (Energi Data Service), CC BY 4.0.
- **ENTSO-E Transparency Platform.**
- **Source:** Nord Pool REMIT UMM *(aggregated metrics and derived research outputs only; no raw messages redistributed; Nord Pool's website is never scraped)*.
