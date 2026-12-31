# Stonk — 4-Minute Product Walkthrough Guide

**Document Version:** `1.1.0`  
**Effective Date:** `2026-12-31`  
**Environment:** Read-Only Preview (`READ ONLY`; deployment and publication subject to release approval)  
**Runtime Model Attribution:** `Qwen4 35B`  
**Anonymised Real Cases:** `APEXHEALTH` (primary hero spine), `CRESTINFRA` (`211` OCR pages), `FORGEEQUIP` (proposals & rejected reversals), `VECTORENG` (`3` preserved claim-validation violations), `NOVAPHARMA` (repeated run history). Third-party tickers masked as `PEER-01..N`.  
**Hard Guardrails:** Read-only (`GET/HEAD/OPTIONS` only), zero live broker connections, personal holdings strictly `EQ-01..46` band-only, actionable verdicts restricted (`HISTORICAL_STUDY`), signal-level backtest explicitly `NOT_YET_VALIDATED`.

### Change History

| Version | Date | Summary |
|---|---|---|
| `1.0.0` | `2026-12-31` | Initial Phase 7 walkthrough spanning Overview, Journey, Pipeline, Screener, Corpus, Retrieval, Research, Agents, Evaluation, Leaderboard, Portfolio, Decisions, Validation, Company, and Docs. |
| `1.1.0` | `2026-12-31` | Updated for product-first positioning, read-only preview status, organised 4-category Docs workspace, and official PDF resources. |

---

## 0:00–0:25 · Overview & Downloadable Briefs
- **Open:** `/`
- **Show:** Hero positioning (*"An AI-native investment research and decision intelligence platform for Indian equities"*), **How Our Approach Differs**, the 6-stage **What You Can Explore** strip, the clean **Company & Product Resources** PDF bar (accessible on both desktop and `390px` mobile), and the `APEXHEALTH` spotlight card.
- **Say:** *"Reading 400-page Indian annual reports takes days, and generic chatbots invent numbers while hiding uncertainty. Stonk connects nightly market discovery, primary-document OCR, hybrid citation retrieval, and human-governed decisions inside one read-only workstation running `Qwen4 35B` for this showcase. All company tickers are anonymised while real financial metrics stay readable."*

## 0:25–0:55 · Dual-Path Asynchronous Journey (`/journey`)
- **Open:** `/journey`
- **Show:** Path A (Nightly Market Pipeline → Technical Screener → Universe) and Path B (`4.97 TB` Frozen Archive → Canonical Estate → OCR → Embeddings → RRF Retrieval) converging at Brain Research → Leaderboard → Portfolio → Decisions → **Performance Evaluation (`/validation`)**, plus the **Guided `APEXHEALTH` Walkthrough** linking every single stage directly to live records.
- **Say:** *"Market data and document OCR never share one synchronous batch job. Path A updates prices nightly; Path B processes a frozen 4.97 TB archive over months into searchable citations. Both converge at Brain Research — and you can follow `APEXHEALTH` straight down every single stage without splicing companies together."*

## 0:55–1:25 · Data Pipeline & Technical Screener (`/etl` → `/screener`)
- **Open:** `/etl` (expand one submodule inline + toggle rolling log tail), then `/screener`
- **Show:** `52` pipeline modules across `8` phases (`48/52` completed in the captured run); `4,266 → 4,261 → 4,191 → 4,090 → 2,380 → 2,217 → 154 secular (294 tactical / 57 T52W) → 13` shortlist; rebased candlestick chart (`APEXHEALTH`, base `100.0`, MA50/MA200, trigger zone); and the **Candidate & Rejection Inspector** showing real stage `04/05/06` drops and honestly flagging stages `02/03/07/08` where individual drop rows aren't saved in the EOD snapshot.
- **Say:** *"We start from the real 4,266-security master — not an invented 5,000-stock funnel. Every stage publishes its threshold, freshness rule, and real drop examples where recorded. Rebased charts let you see the actual technical geometry without naming the live ticker."*

## 1:25–2:00 · Corpus Observatory, OCR & Hybrid Retrieval (`/corpus` → `/retrieval`)
- **Open:** `/corpus`, briefly visit `/documents?symbol=CRESTINFRA`, then `/retrieval?symbol=APEXHEALTH`
- **Show:** Separated non-overlapping metrics (`4.97 TB` / `2,644,920` unique files / `21,130,719` **est.** archive pages / `1,342,546` measured OCR pages vs `43,889` canonical estate docs / `47,487` pages / `1,618,958` chunks); `CRESTINFRA`'s `211` OCR pages + honest `825/825` NULL OCR model attribution; and bounded `≤280`-char `RRF fusion` citations (`dense` + `full-text` — explicitly not a learned reranker).
- **Say:** *"We refuse to conflate archive estimates with processed documents. The 4.97 TB archive is tracked separately from the 43,889 canonical estate documents. Every retrieval result uses deterministic Reciprocal Rank Fusion over 1024-d dense vectors and full-text search, returning bounded excerpts with page provenance."*

## 2:00–2:45 · Brain Research, Multi-Agent Execution & Evaluation (`/research` → `/agents` → `/evaluation`)
- **Open:** `/research?symbol=APEXHEALTH`, `/agents`, `/evaluation`
- **Show:** `APEXHEALTH` canonical dossier (`11` reconciliation checks, `10` open gaps, downloadable full-parity PDF); on `/agents`, the highlighted **Execution Walkthrough** on `brun-c24250c0` (`investing_cio`, `36` displayed events) showing trigger prompt, tool calls, tool outputs, and synthesis; on `/evaluation`, the **8-Dimension Scorecard** with every row badged `MEASURED` / `ESTIMATED` / `UNINSTRUMENTED` / `PLANNED`, plus `VECTORENG`'s `3` preserved claim-validation violations.
- **Say:** *"No fabricated chain-of-thought. Here is a real Brain execution trace event by event — and when our validator catches errors like `VECTORENG`, we preserve them verbatim. Every evaluation dimension says openly whether it is measured, estimated, or uninstrumented."*

## 2:45–3:20 · Leaderboard, Portfolio, Decisions & Validation (`/leaderboard` → `/portfolio` → `/decisions` → `/validation`)
- **Open:** `/leaderboard` → `/portfolio` → `/decisions` → `/validation`
- **Show:** `126` ranked breakout candidates (`lbl-20261230-1944`); `EQ-01..46` privacy bands (`31.51×` harmonic P/E across `41/46` positions, `k≥2` sectors); `120` reassessment events (`46` chains) and `FORGEEQUIP` rejected reversals (`act-24136106`, `act-04170112`); and on `/validation`, the **`NOT_YET_VALIDATED`** banner for signal-level PIT backtests alongside the 10-point PIT audit separating historical descriptive portfolio metrics from predictive alpha.
- **Say:** *"Notice the distinction: our anonymised historical portfolio snapshot is real descriptive accounting (`5,990` closed lots, `44.0%` win rate, `1.62` profit factor), NOT an AI signal backtest. Because our retained scan archive is only 26 days and release timestamps are still incomplete, `/validation` grades signal performance as `NOT_YET_VALIDATED` — zero fake alpha."*

## 3:20–4:00 · Company, PRD, Downloads & Documentation (`/company` → `/docs`)
- **Open:** `/company` → switch to **Product Requirements (PRD)** & search -> briefly show `/docs`
- **Show:** Full **17-section searchable PRD** (`v1.1.0` with change history), Vision & Context, Roadmap, Commercial Model (internal assumptions cleanly separated from external views), Governance & Legal, Capabilities, Limitations & Status, official corporate PDFs (`Company Overview`, `Product Overview`, `Product & Technology Architecture`, `PRD`, `Walkthrough`), and the organised 4-category `/docs` experience (`Product Guide`, `Technical Reference`, `Product Specification`, `Governance`).
- **Say:** *"Everything backs into one searchable 17-section PRD, clear licensing and regulatory gates, and reproducible documentation — read-only, with public distribution gated on data rights and legal clearance."*
