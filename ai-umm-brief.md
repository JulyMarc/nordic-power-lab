# AI Components: REMIT UMM Extraction & Verified Morning Market Brief

*Status Dec 2026. Two production-oriented LLM workflows built on live Danish power market data and evaluated quantitatively against deterministic baselines — not prompt demos.*

---

## 1. REMIT UMM Hybrid Extractor

### Why it matters on a power desk
Urgent Market Messages (REMIT UMMs) report generation, transmission, and consumption outages across the Nordic grid. Nord Pool's public feed provides structured flags (`messageType`, `unavailabilityType`), but two critical signals live in multilingual free text (Danish, Swedish, Norwegian, German, English):

1. **Grid / TSO constraints** — capacity reductions ordered by a TSO or caused by substation/grid work rather than an asset fault are invisible in structured unavailability flags.
2. **Free-text notices (`messageType = 5`)** — direction (`reduction` vs `increase` vs `info`) and MW magnitude are often stated only in prose.

### Task schema & 150-message gold set
A label guide was frozen before any annotation:
- **Task A (cause class, all messages):** 5-way classification into `planned`, `forced`, `grid`, `info`, or `unknown` (free text overrides structured flags when they conflict).
- **Task B (`messageType = 5` free text):** structured extraction of `asset`, `direction` (`reduction` / `increase` / `info`), `mw`, `start`, and `end`.
- **Sample:** 150 stratified DK1/DK2 UMMs (Nov 2024 – Nov 2026), split into **49 dev** and **101 held-out test** messages (gold class counts: 61 `forced`, 51 `planned`, 19 `grid`, 17 `info`, 2 `unknown`). Each message was labelled blind by two frontier LLMs (Sonnet, Opus) against the frozen guide: 135/150 agreed initially; the remaining 15 were adjudicated against the guide with logged reasons.

### Systems evaluated (held-out test, `n = 101`, scored once per system)
- **`S` (Structured fields only):** Maps `messageType` and `unavailabilityType` directly.
- **`R` (Keyword rules):** Multilingual regex rules (DA/SV/NO/DE/EN) tuned on `dev` only, falling back to `S`.
- **`L` (LLM — Haiku):** `claude-haiku-5-5`, strict JSON output, one message per call.
- **`H` (Hybrid router):** Runs deterministic rules `R` first on `messageType` 1–3; routes unmatched messages and all free-text `messageType = 5` notices to `L`.

| System (test, `n = 101`) | Accuracy | Macro-F1 | Recall `grid` (`n = 15`) | Type-5 Dir / MW | LLM calls | Median latency | Notional cost / 1k msgs |
|---|---:|---:|---:|---:|---:|---:|---:|
| `S` Structured fields only | 0.72 | 0.45 | 0.00 | — / 0.93 | 0 | 0 s | $0.00 |
| `R` Keyword rules (dev-tuned) | 0.84 | 0.64 | 0.47 | 0.67 / 0.59 | 0 | 0 s | $0.00 |
| `L` LLM (`claude-haiku-5-5`) | 0.83 | **0.73** | **0.93** (14/15) | 0.85 / 0.93 | 101 | 6.5 s / msg | ~$0.85–$5.25* |
| `H` Hybrid (rules → LLM) | 0.80 | 0.70 | 0.73 | **0.89 / 0.96** | **53 (−48%)** | 6.9 s on LLM subset (0 s on 48%) | ~$0.52* |

*\*Notional API cost reflects prompt caching: ~$5.25/1k cold vs ~$0.85/1k cached for `L`, and ~$0.52/1k cached for `H`. Latency is measured end-to-end through the CLI wrapper.*

**Paired bootstrap intervals (90% CI on test):**
- `L − S`: accuracy **+0.11 [+0.01, +0.21]**, macro-F1 **+0.29 [+0.22, +0.39]**.
- `R − S`: macro-F1 **+0.19 [+0.13, +0.29]**.
- `L − R`: accuracy −0.01 [−0.09, +0.06], macro-F1 +0.10 [−0.01, +0.21].

### Engineering takeaways
- **Structured flags miss 100% of grid/TSO causes** (`0.00` recall).
- **Rules match LLM headline accuracy on routine outages, but overfit and miss tail classes:** `R` drops from `0.98` accuracy on `dev` to `0.84` on `test`, finds fewer than half of `grid` constraints (7/15 vs 14/15 for `L`), and drops to `0.59` on free-text MW extraction.
- **Hybrid routing cuts LLM volume by 48%** (53 vs 101 calls) while retaining the best Type-5 extraction (`0.89` direction / `0.96` MW) and ~96% of pure-LLM macro-F1 (`0.70` vs `0.73`).
- **Run-to-run stability:** 3 repeated `dev` runs of `L` agreed at 0.96–0.98 accuracy.
- **Downstream link:** An earlier raw-count UMM feature (unfiltered by area, MW, or active event window) did not improve imbalance spike forecasts ([nowcast.md](nowcast.md)). Structured active-MW outage features are the next candidate.

### Caveats & data rights
- **Pending human audit (model-judges-model caveat):** Both the dual-annotator gold labels and the `L`/`H` extractor used Claude models, so correlated model errors are invisible. A manual human audit of 30 agreed labels is pending and noted explicitly before treating these F1 figures as human-ground-truth.
- **No raw message text redistributed:** Nord Pool confirmed (Dec 2026) that read-only research access, aggregated metrics, model evaluation results, and an `ID + derived labels` dataset (without message content) may be published. **Source: Nord Pool REMIT UMM.**

---

## 2. Verified Morning Market Brief (`brief.py`)

### Why it matters
An LLM market summary that misstates a single price, flips a `+`/`−` sign, or hallucinates a peak hour is worse than no summary at all. The morning brief pipeline separates **SQL fact computation**, **prose generation**, and **deterministic verification** so no unverified number can reach the output.

### Pipeline architecture
1. **Deterministic SQL fact extraction (`facts()`):** Queries the DuckDB vintage store for the current Copenhagen delivery day (DST-aware UTC bounds) and prior day across DK1, DK2, and DE. Produces **19 atomic facts** (`[F1]..[F19]`): day-ahead mean, lowest/highest quarter with local time, negative-price quarter count, day-over-day change, DE mean, hourly wind forecast energy and peak MW, plus yesterday's imbalance direction breakdown and largest `imbalance − day-ahead` gap. No database lock is held during the LLM call.
2. **Constrained generation:** Prompts `claude-sonnet-5-5` to write a 4–6 sentence trader brief using *only* the supplied display strings, tagging every numeric claim inline with `[F1]..[F19]` — no derived arithmetic, no rounding, no extra dates.
3. **Deterministic citation verifier (`check()`):** Scans every segment up to each `[Fn]` tag and rejects the draft if any number is untagged, any tag is unknown, or any number is absent from the cited fact's exact display string. On rejection, the LLM receives one retry with the exact violation list; if the retry still fails, the pipeline falls back to a deterministic template (`template()`).
4. **Online mutation testing (`mutation_test()`):** On every daily run, the pipeline mutates a cited number in the final brief (+1 to its last digit) and asserts that `check()` catches the tampered string.

### Live track record (14 Nov – 7 Dec 2026)
- **24 / 24 consecutive daily runs** succeeded via LLM (`0` retries needed, `0` template fallbacks).
- **19 / 19** grounded facts per brief; **24 / 24** passed the daily mutation check.
- **Latency:** median **12.8 s** (range 7.5–17.9 s).
- **Cost:** median **$0.08 / day** (range $0.07–$0.21).

### Verifier audit & engineering rigor
During the December 2026 code audit, static review uncovered two subtle edge cases in the initial `check()` implementation before any live error occurred:
1. **Sign-stripping defect:** `lstrip("+-−")` stripped leading signs before comparing extracted tokens against the fact's display string — meaning a flipped sign (e.g., `-55.7 EUR/MWh [F5]` when `[F5]` was `+55.7 EUR/MWh`) would have passed silently.
2. **Timestamp splitting:** The numeric regex split `HH:MM` timestamps (e.g. `08:30`) into standalone integers (`08`, `30`), allowing a wrong numeric claim matching a minute value to pass.

Both defects were logged in [INCIDENTS.md](INCIDENTS.md) and addressed by separating `HH:MM` timestamp tokenization, enforcing explicit sign preservation on signed facts, and adding a sign-flip regression test alongside numeric mutation testing.

---

*Source: Energinet (Energi Data Service), CC BY 4.0; ENTSO-E Transparency Platform; Nord Pool REMIT UMM (aggregated metrics only; no raw messages redistributed).*
