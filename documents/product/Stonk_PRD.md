# Stonk — Product Requirements Document (PRD)

**Document Version:** `1.1.0`  
**Effective Date:** `2026-12-31`  
**Owner:** Stonk Product & Engineering  
**Status:** Pre-Launch · Read-Only Product Specification  
**Demo Runtime Model:** `Qwen4 35B`  
**Commercial Status:** Pre-launch engineering build · `₹0` revenue · No active commercial subscriptions · Not cleared for public distribution or regulated advice

### Document Control & Change History

| Version | Date | Author | Summary of Changes |
|---|---|---|---|
| `1.0.0` | `2026-12-31` | Stonk Product & Engineering | Initial 17-section specification reconciling live engineering capabilities, data rights, regulatory gates, and validation status. |
| `1.1.0` | `2026-12-31` | Stonk Product & Engineering | Generated canonical `Stonk_PRD.pdf`, aligned read-only release terminology, and removed external-organisation / solicitation phrasing. |

> **Epistemic Discipline:** Every requirement in this document carries an explicit implementation state (`IMPLEMENTED`, `PARTIAL`, `PLANNED`, `BLOCKED`, or `UNINSTRUMENTED`) tied to verified repository evidence. No planned capability is presented as live functionality, and no historical return, user count, or market demand figure is fabricated.

---

## 1. Executive Summary

Stonk is an evidence-cited equity research and decision-governance workstation built for Indian cash equities. It connects two separate, asynchronous data pipelines — nightly market telemetry (`4,266` listed equities) and a multi-month primary-document intelligence estate (`4.97 TB` frozen raw archive alongside `43,889` canonical estate documents) — inside a single auditable research workflow.

Rather than summarizing a single uploaded PDF or issuing opaque scores, Stonk grounds every dossier in bounded citations, flags claim-validation failures and missing evidence verbatim, preserves cross-desk counter-theses and rejected action proposals, and enforces an explicit human authorization boundary before capital decisions are recorded.

This PRD defines the scope, functional and non-functional requirements, data governance rules, AI safety boundaries, acceptance criteria, and phased roadmap required to evolve Stonk from a working engineering build into a legally cleared, empirically validated commercial platform.

---

## 2. Problem Statement

Serious Indian equity research breaks down at four structural seams:

1. **Primary-document overload and messy Indian formats:** Annual reports run 200–500 pages, mix native digital tables with scanned footnotes and diagrams, and rely on Ind AS schedules, related-party notes, promoter pledges, and Reg 30 corporate disclosures that generic chat wrappers silently skim or hallucinate around.
2. **Broken corporate-action and market-history continuity:** Unadjusted demergers, bonus issues, splits, and ticker renames distort technical screens, moving averages, and historical FIFO accounting across broker exports.
3. **Unverifiable AI prose and hidden uncertainty:** Off-the-shelf LLM tools rarely separate verified facts from inference, suppress contradictions, or fail to preserve when source filings are absent, stale, or corrupted.
4. **Disconnected decision memory:** Research notes live in documents, orders live in broker portals, P&L lives in spreadsheets, and rejected theses disappear. Without an immutable ledger linking thesis → counter-case → human decision → reassessment → realised outcome, teams repeat the same analytical and behavioural mistakes.

---

## 3. Target Personas

*Validation note: personas below are working product definitions based on market structure and public workflow benchmarks.*

| Persona | Core Context | Primary Pain Today | Key Wedge |
|---|---|---|---|
| **Boutique Equity Research Desk / PMS Analyst** | Covers 50–200 Indian mid/small-caps across earnings seasons with lean staff | Hours lost hunting footnotes, pledges, and concall contradictions across PDFs | Evidence-cited research dossiers, multi-document hybrid retrieval, contradiction ledger |
| **Independent Research Analyst / Fee-Only Adviser** | Needs defensible audit trails and clean client portfolio diagnostics | Manual Excel reconciliation, broker CSV inconsistencies, undocumented thesis changes | BYO-CSV FIFO/tax/behaviour diagnostics + immutable reassessment timeline |
| **Platform / Engineering Team (Fintech / Wealth)** | Builds internal research assistants or equity analytics over Indian filings | 6–18 months rebuilding OCR, corporate-action healing, and citation-safe retrieval | Read-only REST/MCP intelligence primitives *(contingent on commercial data licensing)* |
| **Serious Self-Directed Equity Investor** | 3+ years of cash-equity trade history across multiple brokers | Cannot diagnose premature exits, re-entry inflation, fee drag, or thesis drift from broker P&L | Clean-room portfolio diagnostics & decision-accountability ledger |

---

## 4. Jobs to Be Done (JTBD)

1. **Discover & Filter:** *"When screening the NSE/BSE universe each evening, help me narrow ~4,300 securities using transparent liquidity, history, and breakout geometry rules — and show exactly why names passed or were dropped."*
2. **Extract & Verify Primary Sources:** *"When reading scanned Indian filings, concalls, and annual reports, extract page-numbered facts, tables, and diagrams — and tell me explicitly when OCR quality or model provenance is missing."*
3. **Synthesise With Contradictions Preserved:** *"When building an equity thesis, give me structured bull/bear evidence, reconciliation checks, and open evidence gaps so I can challenge assumptions before committing capital."*
4. **Enforce Human Governance:** *"When reviewing proposals and updating plans, keep an immutable record of approvals, rejections, overrides, and reassessments — never let an automated workflow execute silently."*
5. **Audit Portfolio Reality:** *"When evaluating past equity decisions, compute exact FIFO holding/return/friction/fundamental ratios honestly — and never confuse a descriptive account snapshot with a validated predictive backtest."*

---

## 5. Product Vision

Build India's most trusted **evidence-cited equity research and decision-governance operating system** — pairing primary-source document intelligence with transparent technical discovery and immutable decision memory — while maintaining strict legal separation between factual research software, regulated advisory/management activities, and internal R&D operations.

---

## 6. Product Principles

1. **Evidence Before Fluency:** Every analytical claim must link to a page-numbered, bounded source citation or explicitly declare an evidence gap.
2. **Fail Loud, Never Fabricate:** Missing OCR attribution, stale archives, claim-validation violations, and unvalidated backtest windows are surfaced visibly — never patched with defaults, silent fallbacks, or synthetic alpha.
3. **Asynchronous Truth:** Market data and long-horizon document OCR run on separate clocks and separate stores; overlapping store counts are never summed.
4. **Human Authority Over Capital:** Automated systems gather, structure, and challenge evidence. Every capital transition requires explicit human authorization, and rejected proposals stay permanently audited.
5. **Rights-First Commercialisation:** Scraped or personal-tier feeds never ship into commercial multi-tenant products. Exchange/issuer originals default to `LINK_ONLY`; commercial deployment gates on formal data licensing and counsel review.

---

## 7. User Journeys

### 7.1 Dual-Path Asynchronous Research Journey (`IMPLEMENTED`)
1. **Path A — Market Intelligence (Nightly):** 52-module Data Pipeline (`/etl`) → `4,266 → 13` Technical Screener (`/screener`) → Candidate Matrix (`/universe`).
2. **Path B — Document Intelligence (Async Multi-Month):** `4.97 TB` Frozen Source Archive (`/corpus`) → Canonical Estate Registration (`43,889` docs) → Native Parsing & Vision OCR → Section-Aware Chunking (`1,618,958`) → `1024-d` Dense + FTS Index → Hybrid RRF Retrieval (`/retrieval`).
3. **Converged Workflow:** Brain Research Workstation (`Qwen4 35B`, `/research`) → Evidence Reconciliation & Claim Gates (`/evaluation`) → Breakout Leaderboard (`126` rows, `/leaderboard`) → Sanitised Portfolio & Privacy Bands (`EQ-01..46`, `/portfolio`) → Human Decisions & `120` Reassessments (`/decisions`) → Point-in-Time Performance Validation (`NOT_YET_VALIDATED`, `/validation`).

### 7.2 Guided Single-Case Walkthrough (`APEXHEALTH`) (`IMPLEMENTED`)
Visitors can trace one real anonymised equity (`APEXHEALTH`, Hospital Network) continuously from #1 Technical Screener rank (`90.8` rounded base score) → FY26 Annual Report & Disclosures → Bounded RRF Citations → Full 4-Stage Research Dossier (`11` reconciliation checks, `10` open gaps) → Leaderboard Rank → Portfolio Eligibility & Governance → `NOT_YET_VALIDATED` post-signal outcome gate, without splicing records from any other issuer.

### 7.3 Read-Only Product Review (`IMPLEMENTED`)
Reviewers can explore the approved read-only application experience and its static data snapshots, inspect the product's documentation and selected research artefacts where publication rights permit, and verify that mutating requests are rejected with `405 Method Not Allowed` in the validated read-only environment.

---

## 8. Functional Requirements

| Req ID | Area | Requirement | Acceptance Criteria | Status |
|---|---|---|---|---|
| `FR-01` | Market Pipeline | Expose 52-module ETL hierarchy across 8 phases with inputs, outputs, dependencies, runtime status, and sanitised rolling log tail | Inline expandable accordions, dependency jumps, live log drawer | `IMPLEMENTED` |
| `FR-02` | Technical Screener | Present actual `4,266`-security progressive filtering funnel (`active → 1y OHLCV → ≤5d fresh → ≥₹10L/d → ≥200d → detectors → 13 shortlist`) with included/rejected inspection | Reconciled counts across Overview, Journey, Screener, Leaderboard; explicit note where EOD snapshot omits individual stage rejection logs | `IMPLEMENTED` |
| `FR-03` | De-Identified Charts | Render candlestick, MA50/MA200, trigger zone, and relative volume charts without leaking raw INR prices or exact trade dates | Rebased base `100.0`, masked non-approved tickers (`CAND-02..N`) | `IMPLEMENTED` |
| `FR-04` | Full Corpus Observatory | Separate frozen `4.97 TB` archive (`2,644,920` files; `21,130,719` est. pages; `1,342,546` measured OCR pages) from canonical PG estate (`43,889` docs; `47,487` pages; `1,618,958` chunks) | Static JSON snapshot, zero cross-store summing, explicit `ESTIMATE` vs `MEASURED` tags | `IMPLEMENTED` |
| `FR-05` | Hybrid Retrieval | Combine dense `1024-d` vectors and PostgreSQL GIN full-text search via Reciprocal Rank Fusion (RRF), exposing bounded `≤280`-char excerpts with page & FY provenance | Exact RRF terminology (not mislabelled as learned reranker); zero full-chunk leakage in `document` field | `IMPLEMENTED` |
| `FR-06` | Research Dossier & PDF Parity | Render canonical 4-stage research dossier (technical, fundamental, annual, holistic), counter-thesis, reconciliation checks, violations, and evidence gaps with matching downloadable PDF | Full parity verified (`APEXHEALTH` `63/63`, `VECTORENG` `71/71` citations & preserved violations) | `IMPLEMENTED` |
| `FR-07` | Multi-Agent Execution Trace | Display registered specialist profiles (`11`), historical run totals (`645`), cross-desk handoffs (`13`), and event-by-event real run transcripts (`input`, `tool_call`, `tool_result`, `output`) | Zero fabricated chain-of-thought; single `Qwen4 35B` demo attribution | `IMPLEMENTED` |
| `FR-08` | Evaluation Scorecard | Publish 8-dimension scorecard (OCR, retrieval, citations, extraction, claim validation, agent task success, failure taxonomy, human overrides) | Every row explicitly labelled `MEASURED`, `ESTIMATED`, `UNINSTRUMENTED`, or `PLANNED` | `IMPLEMENTED` |
| `FR-09` | Portfolio & Reassessment | Present anonymised `EQ-01..46` portfolio snapshot (`5,990` closed lots, harmonic P/E `31.51×`, `k≥2` sectors) and `120` chronological reassessment events across `46` chains | Zero INR balances, quantities, broker IDs, or exact single-position tickers; real/synthetic separation enforced | `IMPLEMENTED` |
| `FR-10` | PIT Performance Validation | Audit 10 point-in-time backtest prerequisites and publish reproducible evaluation config | Mark signal-level backtest **`NOT_YET_VALIDATED`** until PIT prerequisites clear; never invent alpha | `IMPLEMENTED` *(Audit & Gate)* · `BLOCKED` *(Backtest Run)* |
| `FR-11` | Cross-Encoder Reranking | Optional Stage-2 learned cross-encoder reranker benchmarked against RRF baseline | NDCG/MRR delta on frozen golden eval set | `PLANNED` |
| `FR-12` | Commercial Multi-Tenant Auth & Billing | Tenant isolation, RBAC, DPDP consent/deletion flows, subscription metering, licensed data vendor connectors | Zero shared DBs/keys across tenants; formal DPAs & vendor contracts signed | `PLANNED` |
| `FR-13` | Sovereign Domain Fine-Tuning | Curated Indian-equity reasoning dataset → teacher-model distillation → fine-tuned specialist student model | Gated on PIT clean corpus, 200–500-task golden eval, and Copyright/TDM counsel sign-off | `PLANNED` *(Blocked on Rights)* |
| `FR-14` | Regulated Execution / Advisory | Live broker order execution or personalised BUY/SELL/HOLD recommendations | Requires SEBI IA/RA/PMS registration & exchange algo empanelment as applicable | `BLOCKED` *(Regulatory)* |

---

## 9. Non-Functional Requirements

| Category | Requirement | Current State |
|---|---|---|
| **Read-Only Isolation** | Demo frontend/backend reject all non-`GET/HEAD/OPTIONS` calls with HTTP `405`; zero runtime links to production DBs or brokers | `IMPLEMENTED` (Nginx + FastAPI dual enforcement) |
| **Offline Parity** | Every route works identically against live staging API (`v1.1.0`/`v2.1.0`) and static immutable JSON snapshots | `IMPLEMENTED` |
| **Security & Redaction** | Fail-closed scanner blocks credentials, IPs, internal paths/ports, PANs, emails, share-count disclosures, and unapproved real issuer tokens across JSON & rendered PDFs | `IMPLEMENTED` (`0` findings on manifest-hashed artefacts) |
| **Responsive Layout** | Usable without horizontal overflow across `1920px`, `1440px`, `1366px`, and `390px` mobile viewports, including top downloadable decks | `IMPLEMENTED` |
| **Production Reliability (Platform)** | Automated backups, multi-provider LLM failover, hard daily/symbol spend clamps, kill switch, and row-level OCR model telemetry | `PARTIAL` *(back-end remediation required prior to commercial launch)* |
| **Point-in-Time Reproducibility** | Immutable `exchange_security_master`, delisted universe, and `public_available_at` timestamps across all filings & fundamentals | `BLOCKED` *(not yet populated historically)* |

---

## 10. Data Requirements

1. **Canonical Master & Security Lineage:** Unify NSE/BSE renames, mergers, demergers, ISIN changes, and delisted tickers in a single PIT security master (`currently absent on PROD` — required before quantitative backtesting).
2. **Release Timestamps:** Populate verified `public_available_at` filing timestamps (distinguishing publish time from crawl time) — currently `4,176` estate documents lack `public_available_at`.
3. **Licensed Commercial Sources:** Replace Kite/NSE/Screener/Yahoo personal-tier or scraped datasets (`RED`) with signed commercial EOD + fundamentals agreements before any external paid launch.
4. **OCR Attribution & Deduplication:** Persist OCR model/version hashes on every processed page (closing the `825/825` `NULL` gap on `disclosure_ocr_pages`) and maintain hash-based attachment deduplication (`737,629` dupes skipped on the `4.97 TB` archive).
5. **Privacy Segregation:** External customer CSV uploads must remain strictly tenant-isolated under DPDP Act 2023 consent rules and excluded from model training by default.

---

## 11. AI and Agent Requirements

- **Model Standardisation (Demo):** Showcase runtime attribution is standardised to `Qwen4 35B`. Historical audit records are not silently rewritten.
- **Grounded Tool Execution:** Agents invoke typed, read-only estate tools and return bounded cited excerpts. Malformed legacy XML tool calls (`1,527 / 15,544` historical archive rows) are tracked visibly in evaluation metrics rather than suppressed.
- **No Fabricated Reasoning:** Product screens expose observable inputs, tool calls, tool results, outputs, reconciliation checks, and violations — never synthetic chain-of-thought prose.
- **Structured Contradiction Preservation:** Counter-theses, inter-desk handoffs, rejected proposals, and claim-validation violations (`VECTORENG`: `3` preserved violations) must survive serialization and PDF export intact.
- **No Unattended Capital Authority:** AI profiles may propose plans and flag risk conditions; live broker mutation remains structurally blocked from demo and non-authorized sessions.

---

## 12. Evaluation and Acceptance Criteria

| Dimension | Target Gate Before Commercial Launch | Current Status |
|---|---|---|
| **OCR Quality** | Page-level model/version attribution `100%` + golden CER/table-F1 benchmark on Indian scanned filings | `UNINSTRUMENTED` (`825/825` NULL model on disclosure OCR) |
| **Retrieval Relevance** | Frozen `200–500` query golden set measuring Recall@10, MRR, NDCG (RRF vs learned cross-encoder) | `PLANNED` |
| **Citation Precision & Coverage** | Automated entailment audit verifying claim-to-chunk support across dossiers | `PARTIAL` (parity verified `63/63` & `71/71` citations; semantic precision unbenchmarked) |
| **Financial Extraction Accuracy** | Tolerance-checked reconciliation of reported Ind AS tables vs issuer PDFs | `PARTIAL` (11–14 automated checks per dossier; estate-wide F1 unmeasured) |
| **Claim Validation** | Zero silent drops of detected violations; deterministic rule pass rate tracked per release | `MEASURED` (`3` violations preserved on `VECTORENG`) |
| **Agent Task Success** | End-to-end completion & clean failure classification across multi-provider LLMs | `MEASURED` (`645` `v3_runs` tracked; cloud `429` fragility documented) |
| **Signal / Backtest Alpha** | Out-of-sample, net-of-cost, survivorship-free, PIT-clean evaluation (`24+` months) | `BLOCKED` (`NOT_YET_VALIDATED`; `0/20` breakout cert window) |
| **Human Override Audit** | Complete tracking of approved, rejected, reversed, and superseded proposals | `MEASURED` (`120` reassessment events / `46` chains; `2` `FORGEEQUIP` rejected reversals) |

---

## 13. Security, Privacy and Governance

- **Zero Secrets / Zero Infrastructure Leaks:** No API keys, tokens, PANs, emails, personal balances, private hostnames, internal ports, or raw broker tables enter the demo snapshot or PDFs.
- **Portfolio Anonymisation:** Personal equity history is published solely as `EQ-01..EQ-46` aliases with band-only position fundamentals, `k≥2` sector aggregates, and unscaled ratio math (preserving harmonic P/E `31.51×` and tax/friction validity).
- **External vs Internal Assumption Separation:** Internal cost/salary/runway assumptions and confidential partner terms are isolated from external-facing product views.
- **Read-Only Release Gate:** The product preview permits only read operations (`GET/HEAD/OPTIONS`). Public distribution remains gated on legal, data-rights, security, and disclosure reviews.

---

## 14. Regulatory and Data Rights Constraints

*Summary tracking — NOT legal advice; all items pending written Indian securities, IP, tax, and privacy counsel review.*

- **SEBI IA (`2013` + `2025/003`, `2025/19`, `2025/48`) & RA (`2014` + `2025/004`, `2025/95`):** Actionable BUY/SELL/HOLD recommendations, model portfolios, and personalised advice are restricted (`HISTORICAL_STUDY` mode in demo).
- **SEBI PMS (`2020/2026` Regs) & Algo Circular (`2025/0000013`):** Discretionary management requires statutory net worth, HWM mechanics, and audited records; third-party retail algo APIs require static IP, algo tagging, and empanelment.
- **Exchange & Data Vendor Licensing:** Commercial redistribution of NSE/BSE prices, Fundamentals, and third-party feeds requires signed licences (NSE L1 real-time display fees drive an EOD-first unit-economics architecture).
- **Copyright Act, 1957 & AI/TDM:** India has no statutory TDM exception; copyrighted books, scraped forums, and third-party transcripts cannot be assumed cleared for commercial training.
- **DPDP Act, 2023 & RBI NBFC 50-50 Test:** External CSV ingestion requires explicit notice/consent/deletion controls; combining SaaS and balance-sheet equity investing inside one Pvt Ltd risks NBFC classification and must be structured separately.

---

## 15. Dependencies and Risks

| Risk / Dependency | Severity | Impact | Mitigation |
|---|---|---|---|
| **Data Redistribution & TDM Rights** | `P0` | Blocks public corpus hosting, API resale, and commercial training | `LINK_ONLY` originals, signed EOD/fundamentals licences, counsel memo prior to launch |
| **Regulatory Classification Drift** | `P0` | Unintended IA/RA/algo triggers from AI phrasing | Strict factual/citation-only commercial scope, restricted verdicts, formal legal review |
| **PIT / Survivorship Bias** | `P1` | Invalidates backtests & misleads performance claims | Honest `NOT_YET_VALIDATED` gate until `exchange_security_master` + release timestamps exist |
| **Single-Provider LLM Rate Limits** | `P1` | Research queue stalls (`62.4%` historical `429` burst Dec 25–27) | Multi-provider routing, retry budgets, local/sovereign inference fallback roadmap |
| **Operational Focus & Scope Discipline** | `P1` | Splitting execution across commercial software and separate research operations | Ring-fence exploratory research; sequence one narrow commercial workflow first |

---

## 16. Product Roadmap

1. **Phase A — Foundation & Containment *(Current Focus)*:** Maintain read-only showcase parity, lock automated `stonk_db` backups, isolate external prototypes, close `825/825` OCR model provenance gap, and replace personal-tier feeds in staging designs.
2. **Phase B — Validation & Legal Clearance *(Near Term)*:** Complete structured market validation, obtain commercial NSE/BSE EOD + fundamentals agreements, finish written Indian counsel memo across SEBI/Copyright/DPDP/entity structure, and build a 200–500-task golden eval set.
3. **Phase C — Narrow Commercial Launch *(Next Stage)*:** Ship clean-room BYO-CSV portfolio diagnostics (low licensing friction) and/or licensed primary-source research workspace for institutional and advisory research desks; launch API/MCP access on cleared data only.
4. **Phase D — Sovereign Intelligence & Empirical Validation *(Long Horizon)*:** Only after PIT corpus, delisted universe, golden eval, and TDM rights clear: benchmark cross-encoder reranking, run LoRA/SFT distillation experiments, and accumulate uncommingled out-of-sample outcome telemetry.

---

## 17. Open Questions

1. Which initial commercial product workflow provides the clearest standalone utility and sustainable unit economics: primary-source research workspace, BYO-CSV portfolio diagnostics, or licensed API/MCP infrastructure?
2. What minimum EOD + fundamentals vendor licensing floor supports sustainable gross margin without incurring real-time L1 display fees?
3. What formal legal structure best separates commercial software IP from any separate personal/proprietary research operations?
4. When evaluating AI-generated filing memos under Indian securities law, exactly where does factual synthesis end and regulated research opinion begin?
5. What verifiable `public_available_at` archival source enables a survivorship-free, 5–10 year Indian equity point-in-time backtest?
