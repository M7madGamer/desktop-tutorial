Üç nokta taslakta düzeltildi, ana depoya hiçbir şey uygulanmadı. Bu turda yalnızca PROJECT_STATUS.md ve DEVELOPMENT_GUIDE.md değişti; diğer üç dosya önceki taslakla byte düzeyinde aynı. Beş dosyanın tam hâlini ve diff'i ek olarak gönderdim.

1. Git durumu (ana depo)

branch  docs/v0.4.2-model-review
HEAD    4e87c778a4a4acd5382f7a3ab830104f77f88e14
        "docs: v0.4.2 model review — lock order, D-36 proposal, test plan corrections"
git status --porcelain     → 0 satır (temiz); stage edilmiş bir şey yok
git diff --check           → çıktı yok (OK)
git diff --cached --check  → çıktı yok (OK)
git remote -v              → boş (remote yok)
Tag
Tür
Hedef commit
docs-v0.1
annotated
57bb7e1
docs-v0.2
annotated
77c0e90
docs-v0.3
annotated
1d592b6
docs-v0.4
annotated
6d89db3
docs-v0.4.1
annotated
8f3242e
docs-v0.4.2
lightweight (önceden beri böyle)
48808f3
docs-v0.4.2-model-review
annotated
4e87c77 (HEAD)

2. Bu turdaki üç düzeltme

1. PROJECT_STATUS.md, arşiv listesi. Başlık satırına "v0.4.2 in git tag docs-v0.4.2 and archive/docs-v0.4.2/" eklendi. Bunu eklemeden önce arşivin gerçekten var olduğunu ve tag'le aynı olduğunu kontrol ettim:

• archive/docs-v0.4.2/ içindeki 50 doküman, docs-v0.4.2 tag'indeki 50 dosyayla byte düzeyinde aynı.
• SHA256SUMS kontrolü geçti.
• ARCHIVE_NOTE.md de klasörün tag'in (48808f3) kopyası olduğunu söylüyor.

Yeni arşiv oluşturmadım, mevcut arşivlere dokunmadım.

2. DEVELOPMENT_GUIDE.md, §5.3 başlığı.

• Değerlendirme: [VERIFY current capabilities…] işareti tek başına yanıltıcı, çünkü hâlâ bekleyen bir doğrulama varmış izlenimi veriyor. Ama §5.3'ün dört maddesinden yalnızca ilk ikisi AI Studio'ya özgü. Son ikisi her AI ortamı için geçerli genel kurallar: "Never let an AI environment regenerate whole apps…" ve "After every import from an AI environment, run the full CI…". Bu yüzden bölümün tamamına "uygulanmaz" demek yanlış olurdu.
• Yapılan: [VERIFY] işaretini ve bölüm içeriğini olduğu gibi bıraktım, başlığın sonuna şu notu ekledim: "(2026-12-05) AI Studio is not used (D-16 = (a)): the first two items are not applied in the current workflow; the last two rules still apply to any AI environment."
• Kendi hatamı da düzelttim: önceki taslakta satır 4'e "§5.3 does not apply" yazmıştım; yukarıdaki nedenle bu fazla geniş bir ifadeydi. Satır 4 artık "the AI Studio checks of §5.3 are not applied" diyor. Değişiklik aynı konunun içinde, ama senin açıkça istediğin bir şey değildi; bu yüzden ayrıca belirtiyorum.
• Başlık metni değişince başlığın bağlantı adresi (anchor) de değişir. Bu başlığa bağlantı veren bir doküman yok; PHASE_00'daki P0-18 "§5.3" diyerek atıf yapıyor, bu atıf etkilenmiyor.

3. PROJECT_STATUS.md, Repository satırı. "No remote repository and no push permission yet" kararı korundu. Arkasına şu cümle eklendi: "The GitHub repository M7madGamer/desktop-tutorial is used only to transfer reports and files; it is not the project repository and not a remote of it (this repository has no remote configured)."

3. Beş dosyanın güncel diff'i

--- a/docs/OPEN_QUESTIONS.md
+++ b/docs/OPEN_QUESTIONS.md
@@ -1,16 +1,14 @@
 # Decisions Requiring Owner Approval
 
-> **Version status (C10):** this text is the post-v0.4.2 model-review revision of the documentation. It comes after tag `docs-v0.4.2` (commit 48808f3) and is **not** the tagged v0.4.2. It is identified by the annotated tag `docs-v0.4.2-model-review`.
-> Status: living document · 2026-12-04 · **v0.2:** D-03 and D-10 answered in the review decisions; D-01 and D-12 recommendations updated for run sheets; D-22…D-30 added (all configurable thresholds require owner approval). **v0.3:** D-12 and D-29 updated for customer delivery confirmation; D-31…D-33 added. **v0.4:** D-12 updated (R2 eligibility, two-call line); D-33 updated (correctable columns narrowed; deposit reference open); D-34 and D-35 added. **v0.4.1:** D-34/D-35 timing stated and marked as not blocking D-00; D-35(4) and D-36 added; a list of what does block D-00 (end of this section). **v0.4.2:** R2 path D / path F (`LOGISTICS_SYSTEM.md` §5.4.11); D-36 wording aligned (E4 = path F), still open; D-37 added. **v0.4.2 model review:** D-36 proposal (scope a2) recorded as a proposal only — rules in force unchanged, D-36 still open; the "five people" count corrected to at least four accounts. **D-00 remains pending.**
+> **Version status (C10):** this text is the post-v0.4.2 model-review revision of the documentation. It comes after tag `docs-v0.4.2` (commit 48808f3) and is **not** the tagged v0.4.2. It is identified by the annotated tag `docs-v0.4.2-model-review`. The owner decisions of 2026-12-05 (D-00 conditional, D-16, D-19) were recorded after that tag.
+> Status: living document · 2026-12-04 · **v0.2:** D-03 and D-10 answered in the review decisions; D-01 and D-12 recommendations updated for run sheets; D-22…D-30 added (all configurable thresholds require owner approval). **v0.3:** D-12 and D-29 updated for customer delivery confirmation; D-31…D-33 added. **v0.4:** D-12 updated (R2 eligibility, two-call line); D-33 updated (correctable columns narrowed; deposit reference open); D-34 and D-35 added. **v0.4.1:** D-34/D-35 timing stated and marked as not blocking D-00; D-35(4) and D-36 added; a list of what does block D-00 (end of this section). **v0.4.2:** R2 path D / path F (`LOGISTICS_SYSTEM.md` §5.4.11); D-36 wording aligned (E4 = path F), still open; D-37 added. **v0.4.2 model review:** D-36 proposal (scope a2) recorded as a proposal only — rules in force unchanged, D-36 still open; the "five people" count corrected to at least four accounts. **2026-12-05 owner decisions:** the D-00 architecture package is **conditionally approved**, but D-00 is **not complete**: R-22 is accepted for the pilot, R-23 is **not** accepted and stays open (see the D-00 row and "What blocks D-00"). D-16 and D-19 answered (moved to *Answered decisions*). Phase 0 has not started.
 > Ordered by priority: what blocks the earliest work comes first. Each item lists a recommendation; approving "as recommended" is enough to proceed.
 
 ## Priority 1 — needed to approve the plan (gate G0)
 
 | ID | Decision | Options | Recommendation | Affects |
 |----|----------|---------|----------------|---------|
-| **D-00** | Approve the overall architecture and roadmap | Approve / approve with changes / reject | Approve: modular monolith, Express + PostgreSQL + Drizzle + Firebase Auth, phases 0–6, Phase 7 blocked | Everything |
-| **D-16** | Development environment going forward (the AI Studio *plan* was abandoned; is AI Studio still the coding tool?) | (a) Conventional repo + any AI coding assistant; (b) AI Studio for isolated front-end components only; (c) AI Studio for everything | **(a)**, with `DEVELOPMENT_GUIDE.md` rules. If AI Studio is used, limit it to isolated UI components, until it is confirmed that it can run an Express server + PostgreSQL + migrations + tests and export cleanly. | Phase 0 |
-| **D-19** | Tooling defaults: pnpm workspaces, pg-boss for jobs, Vitest/Playwright, GitHub Actions | Accept / change | Accept | Phase 0 |
+| **D-00** | Approve the overall architecture and roadmap | Approve / approve with changes / reject | Approve: modular monolith, Express + PostgreSQL + Drizzle + Firebase Auth, phases 0–6, Phase 7 blocked. **Owner decision 2026-12-05 — conditional approval of the architecture package:** modular monolith, Express, PostgreSQL, Drizzle, Firebase Auth, the phase 0–6 roadmap, and Phase 7 kept blocked. This is not a statement of production readiness; all other open decisions and every **[VERIFY]** item stay open. Residual risk R-22 is accepted for the pilot. Residual risk **R-23 is not accepted and stays open**. Under the unchanged rule in "What blocks D-00", D-00 is therefore **not complete** and Phase 0 does not start while R-23 is open. R-23 risk-reduction options, with their technical and financial effects, are to be presented to the owner for a separate decision | Everything |
 
 ## Priority 2 — needed before Phase 1–3 design freeze (gate G1)
 
@@ -65,6 +63,7 @@
 ### What blocks D-00 (v0.4.1 assessment, re-checked v0.4.2)
 D-00 approves the architecture and roadmap, not production readiness. Passing the document checks does **not** make the system ready for production; no code, schema or database test exists yet.
 - **Blocking D-00 itself:** only the Priority-1 items — D-00 (the decision), D-16 (development environment) and D-19 (tooling defaults) — and the owner's acceptance of the residual risks stated in the documents (R-22, R-23: the staff-attestation fallback proves distinct accounts, not distinct people; delivery proof depends on customers confirming in the app).
+- **Status 2026-12-05:** D-16 and D-19 answered; the D-00 architecture package conditionally approved; R-22 accepted for the pilot; **R-23 not accepted — open**. This rule is unchanged: while R-23 is open, D-00 is not complete and Phase 0 does not start.
 - **Not blocking D-00, but blocking a later gate:** D-34 (before a redenomination cutover), D-35 (parts by phase, see the row), D-36 and D-37 (before Phase 4 acceptance), D-29/D-31 values (before go-live), D-33 remainder (Phase 5), and all **[VERIFY]** external facts — notably EXT-CUR-01 (factor, dates, denominations), courier parties (EXT-LOG-*) and legal questions — which no document revision can settle.
 
 ## Answered decisions
@@ -73,6 +72,8 @@
 |----|----------|--------|------|
 | — | Abandon the Google AI Studio plan and design from a clean slate | Yes (owner) | 2026-12-04 |
 | **D-03** | Storefront rendering (ADR-009) | **SSR for public catalog routes from the pilot**, React Router framework mode if the P0-20 spike confirms suitability; account, cart and checkout client-side; no Next.js without a separate concrete justification (owner, review Decision 5). Formal effect subject to D-00. | 2026-12-04 |
+| **D-16** | Development environment | **(a)** conventional Git repository + an AI coding assistant, under `DEVELOPMENT_GUIDE.md`. AI Studio is **not** used (EXT-DEV-01 and spike P0-18 therefore do not apply). Development starts with local, free tools. AI review does **not** replace the mandatory human review (`DEVELOPMENT_GUIDE.md` §4, §5.1); no human reviewer has been named yet | 2026-12-05 |
+| **D-19** | Tooling defaults | **Accepted:** pnpm workspaces, pg-boss, Vitest, Playwright, GitHub Actions; the test tools of `ARCHITECTURE.md` §2 — Supertest, Testcontainers / Docker Postgres, fast-check — are part of the same decision. No paid plan or infrastructure is enabled automatically; any paid tier needs a separate owner approval (G3) | 2026-12-05 |
 | **D-10** | Courier shortages vs. seller funds | **Option (b)**: seller funds released only after courier remittance or an approved write-off; treasury liquidity controls; a write-off does not authorise a payout without liquid funds (owner, review Decision 3; ADR-014). Formal effect subject to D-00. | 2026-12-04 |
 | — | Maker-checker and ledger corrections (review Decisions 1–2) | Accepted: DB-level status-bound checks, write-once approvals, privileged grants, header-level ledger check, same-transaction rule, runtime-role boundary (ADR-006 rev., ADR-013) | 2026-12-04 |
 | — | Currency snapshots (review Decision 4) | Accepted: original and converted snapshots, tender lines; no redenomination factor or date finalised until verified (ADR-005 rev.) | 2026-12-04 |
--- a/docs/PROJECT_STATUS.md
+++ b/docs/PROJECT_STATUS.md
@@ -1,22 +1,22 @@
 # Project Status
 
-> Last updated: 2026-12-04 · Document set **v0.4.2** (R2 consistency revision of v0.4.1). v0.1 is preserved in git tag `docs-v0.1` and `archive/docs-v0.1/`; v0.2 in git tag `docs-v0.2` and `archive/docs-v0.2/`; v0.3 in git tag `docs-v0.3` and `archive/docs-v0.3/`; v0.4 in git tag `docs-v0.4` and `archive/docs-v0.4/`; v0.4.1 in git tag `docs-v0.4.1` and `archive/docs-v0.4.1/`.
+> Last updated: 2026-12-05 · Document set **v0.4.2** (R2 consistency revision of v0.4.1), model-review revision tagged `docs-v0.4.2-model-review` (commit 4e87c77), owner decisions of 2026-12-05 recorded after it. v0.1 is preserved in git tag `docs-v0.1` and `archive/docs-v0.1/`; v0.2 in git tag `docs-v0.2` and `archive/docs-v0.2/`; v0.3 in git tag `docs-v0.3` and `archive/docs-v0.3/`; v0.4 in git tag `docs-v0.4` and `archive/docs-v0.4/`; v0.4.1 in git tag `docs-v0.4.1` and `archive/docs-v0.4.1/`; v0.4.2 in git tag `docs-v0.4.2` and `archive/docs-v0.4.2/`.
 
 ## Current state
 
 | Item | State |
 |------|-------|
-| Overall stage | **Planning — awaiting approval (D-00 pending).** The v0.2, v0.3, v0.4, v0.4.1 and v0.4.2 revisions are documentation changes only; they are not approval of D-00 or Phase 0, and passing document checks does not mean production readiness. |
-| Application code | None. Implementation is blocked until the owner approves the architecture and roadmap. |
+| Overall stage | **Planning — D-00 architecture package conditionally approved (2026-12-05); D-00 not complete.** R-23 is not accepted and stays open; while it is open, Phase 0 does not start (`OPEN_QUESTIONS.md` D-00). The documentation revisions are not approval of Phase 0, and passing document checks does not mean production readiness. |
+| Application code | None. Implementation is blocked until D-00 is complete (R-23 open). |
 | Paid infrastructure | None created. None may be created without explicit owner approval. |
-| Repository | Documentation only: a local git repository holds `docs/` (v0.1 commit tagged `docs-v0.1`; v0.2 tagged `docs-v0.2` on branch `docs/v0.2-review-revisions`; v0.3 tagged `docs-v0.3` on branch `docs/v0.3-review-revisions`; v0.4 tagged `docs-v0.4` on branch `docs/v0.4-review-revisions`; v0.4.1 tagged `docs-v0.4.1` on branch `docs/v0.4.1-review`; v0.4.2 on branch `docs/v0.4.2-review`; none pushed) and `archive/docs-v0.1/` … `archive/docs-v0.4.1/`. No application repository exists. |
+| Repository | Documentation only: a local git repository holds `docs/` (v0.1 commit tagged `docs-v0.1`; v0.2 tagged `docs-v0.2` on branch `docs/v0.2-review-revisions`; v0.3 tagged `docs-v0.3` on branch `docs/v0.3-review-revisions`; v0.4 tagged `docs-v0.4` on branch `docs/v0.4-review-revisions`; v0.4.1 tagged `docs-v0.4.1` on branch `docs/v0.4.1-review`; v0.4.2 on branch `docs/v0.4.2-review`, tagged `docs-v0.4.2`; model-review revision on branch `docs/v0.4.2-model-review`, tagged `docs-v0.4.2-model-review`; none pushed) and `archive/docs-v0.1/` … `archive/docs-v0.4.2/`; `main` still points at the v0.1 commit. No application code exists. (2026-12-05) The owner proposes keeping code and documentation in one monorepo, as `ARCHITECTURE.md` §3 lays out (`docs/` beside `apps/` and `packages/`); no file has been moved. No remote repository and no push permission yet: push is decided separately at P0-15. The GitHub repository `M7madGamer/desktop-tutorial` is used only to transfer reports and files; it is not the project repository and not a remote of it (this repository has no remote configured). |
 | External integrations | None verified. See `EXTERNAL_DEPENDENCIES.md`. |
 
 ## Approval gates
 
 | Gate | Required before | Status |
 |------|-----------------|--------|
-| G0 — Architecture & roadmap approval (this document set) | Any code (Phase 0) | **Pending** |
+| G0 — Architecture & roadmap approval (this document set) | Any code (Phase 0) | **Not complete** (2026-12-05): architecture package conditionally approved; D-16 and D-19 answered; R-22 accepted for the pilot; R-23 open — Phase 0 does not start while it is open |
 | G1 — Priority-2 decisions in `OPEN_QUESTIONS.md` answered (D-02, D-07, D-09, D-11, D-13, D-14, D-15, D-17, D-18) plus D-04, D-05, D-20 | Phase 3 (checkout) design freeze | Pending |
 | G2 — Pilot geography + courier model verified (EXT-LOG-*, incl. EXT-LOG-05 run-sheet workflow); D-28, D-29 defaults approved | Phase 4 start | Pending |
 | G3 — Hosting provider + legal/sanctions review (EXT-LEGAL-*, EXT-INFRA-*) | Any paid infrastructure / staging deploy | Pending |
@@ -75,9 +75,13 @@
 | 2026-12-04 | **v0.4.2 — R2 consistency:** E4 (dispute as gate), customer `not_received` (blocks R2) and the matrix row applying R2 after E4 + correction stated as one workflow. R2 has two paths: D (keyed delivered report; gates E1–E3) and F (applied failure + customer dispute + confirmed correction to `delivered`; gate E4 only). `not_received` blocks both; the handover reference is voided when a failure is applied; a confirmed failure → delivered correction applies nothing; disputes and staff calls: claim vs. verification. No new feature, endpoint, field or error code. | `LOGISTICS_SYSTEM.md` §5.4.7, §5.4.11; `COD_LIFECYCLE.md` §3.3, §4; `DATABASE_DESIGN.md`; `API_CONTRACTS.md` |
 | 2026-12-04 | **v0.4.2 — tests and decisions:** model re-run (66 checks incl. R2-23, all E4 scenarios and all 26 v0.4.1 rows; exhaustive property check over 2 400 reachable states, 0 violations); database tests not executable (no schema). D-36 kept open; D-37 (self-contradicting customer; mistyped failure without dispute) added with interim rules; neither blocks D-00. | `TESTING_STRATEGY.md` §4.4b; `OPEN_QUESTIONS.md` |
 | 2026-12-04 | **v0.4.2 model review** (branch `docs/v0.4.2-model-review`; v0.4.2 preserved as tag `docs-v0.4.2` and `archive/docs-v0.4.2/`): the row above overstated the check — it was a bounded check over 2 400 generated combinations, of which 52 are reachable. Model corrected (path F requires an applied failure; staff-call insert rules; D-37(a) sequence) and re-run: 148 checks and a reachability search over 161 778 states, 0 violations; database tests still not executable. D-37(a) dispute stated as an accepted evidence/incident record; no rule or decision added. | `TESTING_STRATEGY.md` §4.4c; `verification/` |
+| 2026-12-05 | Model-review revision committed (4e87c77) and tagged `docs-v0.4.2-model-review` (annotated; no archive copy; not pushed). | `DATABASE_DESIGN.md` §4.1; `TESTING_STRATEGY.md` §4.4 |
+| 2026-12-05 | **Owner decisions:** D-00 architecture package conditionally approved (modular monolith, Express, PostgreSQL, Drizzle, Firebase Auth, phases 0–6, Phase 7 blocked; not production readiness); R-22 accepted for the pilot; R-23 **not** accepted, open — D-00 not complete and Phase 0 does not start while it is open; mitigation options with technical and financial effects to be presented. D-16 = (a), AI Studio not used (EXT-DEV-01 not applicable), local free tools. D-19 accepted, with Supertest, Testcontainers / Docker Postgres and fast-check; no paid plan enabled automatically. Push not permitted (decided at P0-15). Human reviewer not yet named; AI review does not replace it. | `OPEN_QUESTIONS.md` D-00, D-16, D-19; `RISK_REGISTER.md` R-22, R-23; `EXTERNAL_DEPENDENCIES.md` EXT-DEV-01; `DEVELOPMENT_GUIDE.md` (status note) |
 
 ## Known blockers
 
 1. No verified information yet on: Firebase/Google service reachability from Syrian networks, SMS/OTP delivery to +963 numbers, courier companies, SYP redenomination details, Sham Cash merchant API, applicable e-commerce/tax/data-protection law. See `EXTERNAL_DEPENDENCIES.md`.
-2. Owner decisions pending — see `OPEN_QUESTIONS.md`. **D-00 (overall approval) is pending**; the v0.2–v0.4.2 revisions do not start Phase 0. What blocks D-00 itself is listed in `OPEN_QUESTIONS.md` ("What blocks D-00").
+2. Owner decisions pending — see `OPEN_QUESTIONS.md`. **D-00 is not complete:** its architecture package is conditionally approved (2026-12-05), but R-23 is not accepted and stays open, so Phase 0 does not start. What blocks D-00 itself is listed in `OPEN_QUESTIONS.md` ("What blocks D-00").
 3. (v0.2) Configurable thresholds D-22…D-30 need owner-approved values before the phases that use them. (v0.3) Also D-31…D-33. (v0.4) Also D-34 (legacy notes confirmed after the tender deadline) and D-35 (tender itemization, denomination sets); D-33 partly open (deposit reference). (v0.4.1) D-35(4) and D-36 added. (v0.4.2) D-37 added; none of D-34…D-37 blocks D-00.
+4. (2026-12-05) No human reviewer with PostgreSQL / financial-system experience is named yet. `DEVELOPMENT_GUIDE.md` (§4, §5.1) requires human review of migrations and of ledger, finance, COD, auth and upload code; AI review is not counted as human review. This stays open until the owner names a reviewer.
+5. (2026-12-05) No remote repository and no push permission; CI (P0-15) needs both — owner decision at P0-15.
--- a/docs/RISK_REGISTER.md
+++ b/docs/RISK_REGISTER.md
@@ -1,6 +1,6 @@
 # Risk Register
 
-> Status: living document · 2026-12-04 · Likelihood/Impact: L/M/H · v0.2: R-02, R-06, R-14 mitigations updated; R-15…R-21 added · v0.3: R-02, R-16 mitigations updated; R-20 re-scoped; R-22…R-25 added · v0.4: R-23 mitigation updated (R2 eligibility gates, two-call line) · v0.4.1: R-23 residual risk stated (accounts vs people; contradicting call)
+> Status: living document · 2026-12-04 · Likelihood/Impact: L/M/H · v0.2: R-02, R-06, R-14 mitigations updated; R-15…R-21 added · v0.3: R-02, R-16 mitigations updated; R-20 re-scoped; R-22…R-25 added · v0.4: R-23 mitigation updated (R2 eligibility gates, two-call line) · v0.4.1: R-23 residual risk stated (accounts vs people; contradicting call) · 2026-12-05: R-22 accepted by the owner for the pilot (not closed); R-23 not accepted by the owner (D-00)
 
 | ID | Risk | L | I | Mitigation | Owner | Trigger to revisit |
 |----|------|---|---|-----------|-------|--------------------|
@@ -25,7 +25,7 @@
 | **R-19** | (v0.2) Run-sheet evidence lost, altered, or exposing customer PII | L | H | Hash at issue and upload; private retention-locked bucket; audited signed access; paper locked and shredded after verified scan | Ops lead | Missing evidence; access anomaly |
 | **R-20** | (v0.2, re-scoped v0.3) Customers socially engineered into confirming a delivery they have not received (fake "support" call or a courier pressing them to confirm before handing over) | M | M | Confirmation needs the customer's own session and the courier physically present with the reference; instruction text that we never ask for confirmation of an undelivered package; a later `not_received` report reopens the case; courier party remains liable for cash; per-courier dispute metrics. The v0.2 code-leak risk no longer exists (no secret) | Ops lead | Disputes after confirmation; customer reports |
 | **R-21** | (v0.2) SSR complexity: hydration mismatches, cache leaks of personal data, render cost | M | M | Spike P0-20; strict anonymous-only cacheable HTML; hydration tests; CSP; SSR alerts; fallback without Next.js (ADR-009) | Eng lead | Hydration errors; SSR latency |
-| **R-22** | (v0.3) Low customer confirmation rate (no smartphone, no data, unfamiliar flow) pushes most deliveries into staff attestation, raising cost and weakening proof | M | M | Confirmation window and reminders; simple one-field UI; staff-attested share limit and owner review (D-31); future IVR/SMS channels (D-32, EXT-INFRA-08); pilot metric | Ops lead | Customer-confirmation rate below **[DEFAULT] 60 %** in any week |
-| **R-23** | (v0.3) Keyer, supervisor and courier collude through the staff-attested fallback to record a false delivery | L | M | Caller ≠ keyer (DB); (v0.4) calls only when an R2 gate is open, two callers for a two-call line (high value or risk hold); (v0.4.1) callers ≠ every keyer, a contradicting call blocks R2; calls only to the order's phone; residual: the DB proves distinct accounts, not people — AUTH §4.4 controls, D-36; re-call sample; share limit; customer visibility and `not_received` report; courier still owes the cash | Owner | Re-call discrepancies; share above limit |
+| **R-22** | (v0.3) Low customer confirmation rate (no smartphone, no data, unfamiliar flow) pushes most deliveries into staff attestation, raising cost and weakening proof | M | M | Confirmation window and reminders; simple one-field UI; staff-attested share limit and owner review (D-31); future IVR/SMS channels (D-32, EXT-INFRA-08); pilot metric. **(2026-12-05) Accepted by the owner for the pilot (D-00).** This does not close or remove the risk: it stays in this register, and the mitigations above and the trigger to revisit still apply | Ops lead | Customer-confirmation rate below **[DEFAULT] 60 %** in any week |
+| **R-23** | (v0.3) Keyer, supervisor and courier collude through the staff-attested fallback to record a false delivery | L | M | Caller ≠ keyer (DB); (v0.4) calls only when an R2 gate is open, two callers for a two-call line (high value or risk hold); (v0.4.1) callers ≠ every keyer, a contradicting call blocks R2; calls only to the order's phone; residual: the DB proves distinct accounts, not people — AUTH §4.4 controls, D-36; re-call sample; share limit; customer visibility and `not_received` report; courier still owes the cash. **(2026-12-05) Not accepted by the owner — open.** Risk-reduction options are to be presented before the pilot. While R-23 is open, D-00 is not complete and Phase 0 does not start (`OPEN_QUESTIONS.md` D-00) | Owner | Re-call discrepancies; share above limit |
 | **R-24** | (v0.3) A financially material field is changed after approval through a code path the allowlist model did not anticipate, or the allowlist itself is edited | L | H | Deny-by-default column allowlist per transition; allowlist table owned by the migration role, read-only to `app_runtime`; generic test that every non-listed column change fails; CI diff review of allowlist migrations | Tech lead | Any `FIELD_IMMUTABLE` error in production; allowlist migration |
 | **R-25** | (v0.3) Wrong redenomination factor or denominations entered, causing systematic cash or posting errors | L | H | EXT-CUR-01 verification with cited authority; second approver; factor and denominations frozen after leaving `planned`; reduced-fraction and range checks; dry-run cutover in staging | Finance | Before any `planned → active` |
--- a/docs/EXTERNAL_DEPENDENCIES.md
+++ b/docs/EXTERNAL_DEPENDENCIES.md
@@ -1,6 +1,6 @@
 # External Dependencies — Verification Register
 
-> Status: living document · 2026-12-04 · v0.2: EXT-LOG-03 reworded; EXT-LOG-05, EXT-INFRA-07, EXT-FIN-01 added; EXT-CUR-01 now gates any factor or date entry · v0.3: EXT-INFRA-08 added; EXT-LOG-05 and EXT-AUTH-02 reworded; EXT-CUR-01 also gates denominations and cash increments
+> Status: living document · 2026-12-04 · v0.2: EXT-LOG-03 reworded; EXT-LOG-05, EXT-INFRA-07, EXT-FIN-01 added; EXT-CUR-01 now gates any factor or date entry · v0.3: EXT-INFRA-08 added; EXT-LOG-05 and EXT-AUTH-02 reworded; EXT-CUR-01 also gates denominations and cash increments · 2026-12-05: EXT-DEV-01 not applicable (D-16 = a)
 > Nothing here is verified yet. An item becomes **Verified** only when this table records who verified it, how (source/document/test), and when. Design decisions that depend on an unverified item must keep a fallback.
 
 | ID | Item to verify | Why it matters | How to verify | Blocks | Status |
@@ -39,7 +39,7 @@
 | EXT-INFRA-07 | (v0.2) Object-storage retention lock / object lock and versioning, customer-managed encryption keys, and CDN path routing + surrogate-key purge on the chosen provider | Run-sheet evidence integrity (ADR-015); SSR caching (ADR-009) | Provider documentation + a test in a free/dev tier | Phase 2 (CDN), Phase 4 (bucket) | Unverified |
 | EXT-INFRA-08 | (v0.3) Telephony for delivery confirmation: an IVR provider or inbound SMS gateway reachable from Syrian mobile networks, a Syrian or acceptable international number, per-call/SMS cost, keypad (DTMF) reliability, and caller-ID / sender-ID spoofing risk on Syrian networks | Future confirmation channels B and C (`LOGISTICS_SYSTEM.md` §5.4.2) | Provider terms; controlled test with consenting numbers; spoofing assessment | D-32 (post-pilot channels) | Unverified |
 | EXT-FIN-01 | (v0.2) Whether the platform can open a segregated (client-money / trust) account for seller funds, and with which banks or other channels | Treasury roles (D-26, ADR-014) | Counsel + banks | Phase 5 | Unverified |
-| **EXT-DEV-01** | Whether the current Google AI Studio build environment can run Express + PostgreSQL + migrations + Vitest and export a project that runs unchanged locally (only if D-16 keeps AI Studio) | Scope of AI Studio use | Hands-on evaluation (P0-18) | D-16 | Unverified |
+| **EXT-DEV-01** | Whether the current Google AI Studio build environment can run Express + PostgreSQL + migrations + Vitest and export a project that runs unchanged locally (only if D-16 keeps AI Studio) | Scope of AI Studio use | Hands-on evaluation (P0-18) | D-16 | **Not applicable** (2026-12-05: D-16 = (a), AI Studio is not used; P0-18 is not run). Not verified |
 
 ## Verification log
 
--- a/docs/DEVELOPMENT_GUIDE.md
+++ b/docs/DEVELOPMENT_GUIDE.md
@@ -1,7 +1,7 @@
 # Development Guide — Conventions and AI-Assisted Workflow
 
 > Status: PROPOSED · v0.1 · 2026-12-04
-> Applies to human developers and AI coding tools alike. If Google AI Studio (or any other AI environment) is used, §5 applies **[DECISION D-16]**.
+> Applies to human developers and AI coding tools alike. If an AI environment is used, §5 applies. **D-16 answered (2026-12-05): option (a)** — conventional Git repository + an AI coding assistant; Google AI Studio is not used, so the AI Studio checks of §5.3 are not applied (`OPEN_QUESTIONS.md`, *Answered decisions*).
 
 ## 1. Workflow
 1. Pick **one task** from the current phase file (`phases/PHASE_0X.md`, IDs like `P3-07`).
@@ -68,7 +68,7 @@
 ACCEPTANCE: <copied acceptance criteria>.

-### 5.3 Google AI Studio specifics [VERIFY current capabilities before relying on them]
+### 5.3 Google AI Studio specifics [VERIFY current capabilities before relying on them] · (2026-12-05) AI Studio is not used (D-16 = (a)): the first two items are not applied in the current workflow; the last two rules still apply to any AI environment.

• Check (Phase 0) whether the current AI Studio build environment can: run a Node/Express server, connect to PostgreSQL, run migrations and Vitest, and export a project that runs unchanged locally. Record the result in EXTERNAL_DEPENDENCIES.md (new item EXT-DEV-01).
• If any of these is missing: use AI Studio only for isolated front-end components (inside packages/ui or a single page), then copy them into the repo through a normal PR with tests. Backend, migrations and finance code are developed in a conventional environment.
• Never let an AI environment regenerate whole apps on top of existing working code. Changes enter through PRs into the Git repository, which is the source of truth.
Toplam: 5 dosya, 23 satır eklendi, 18 satır silindi.

## 4. Bu turda değişen dosyaların tam içeriği

Beş dosyanın tam hâli eklerde. Aşağıda bu turda değişen iki dosyanın tamamı var; diğer üçü önceki turda gönderdiğim hâlleriyle aynı.

### PROJECT_STATUS.md (taslak)

```markdown
# Project Status

> Last updated: 2026-12-05 · Document set **v0.4.2** (R2 consistency revision of v0.4.1), model-review revision tagged `docs-v0.4.2-model-review` (commit 4e87c77), owner decisions of 2026-12-05 recorded after it. v0.1 is preserved in git tag `docs-v0.1` and `archive/docs-v0.1/`; v0.2 in git tag `docs-v0.2` and `archive/docs-v0.2/`; v0.3 in git tag `docs-v0.3` and `archive/docs-v0.3/`; v0.4 in git tag `docs-v0.4` and `archive/docs-v0.4/`; v0.4.1 in git tag `docs-v0.4.1` and `archive/docs-v0.4.1/`; v0.4.2 in git tag `docs-v0.4.2` and `archive/docs-v0.4.2/`.

## Current state

| Item | State |
|------|-------|
| Overall stage | **Planning — D-00 architecture package conditionally approved (2026-12-05); D-00 not complete.** R-23 is not accepted and stays open; while it is open, Phase 0 does not start (`OPEN_QUESTIONS.md` D-00). The documentation revisions are not approval of Phase 0, and passing document checks does not mean production readiness. |
| Application code | None. Implementation is blocked until D-00 is complete (R-23 open). |
| Paid infrastructure | None created. None may be created without explicit owner approval. |
| Repository | Documentation only: a local git repository holds `docs/` (v0.1 commit tagged `docs-v0.1`; v0.2 tagged `docs-v0.2` on branch `docs/v0.2-review-revisions`; v0.3 tagged `docs-v0.3` on branch `docs/v0.3-review-revisions`; v0.4 tagged `docs-v0.4` on branch `docs/v0.4-review-revisions`; v0.4.1 tagged `docs-v0.4.1` on branch `docs/v0.4.1-review`; v0.4.2 on branch `docs/v0.4.2-review`, tagged `docs-v0.4.2`; model-review revision on branch `docs/v0.4.2-model-review`, tagged `docs-v0.4.2-model-review`; none pushed) and `archive/docs-v0.1/` … `archive/docs-v0.4.2/`; `main` still points at the v0.1 commit. No application code exists. (2026-12-05) The owner proposes keeping code and documentation in one monorepo, as `ARCHITECTURE.md` §3 lays out (`docs/` beside `apps/` and `packages/`); no file has been moved. No remote repository and no push permission yet: push is decided separately at P0-15. The GitHub repository `M7madGamer/desktop-tutorial` is used only to transfer reports and files; it is not the project repository and not a remote of it (this repository has no remote configured). |
| External integrations | None verified. See `EXTERNAL_DEPENDENCIES.md`. |

## Approval gates

| Gate | Required before | Status |
|------|-----------------|--------|
| G0 — Architecture & roadmap approval (this document set) | Any code (Phase 0) | **Not complete** (2026-12-05): architecture package conditionally approved; D-16 and D-19 answered; R-22 accepted for the pilot; R-23 open — Phase 0 does not start while it is open |
| G1 — Priority-2 decisions in `OPEN_QUESTIONS.md` answered (D-02, D-07, D-09, D-11, D-13, D-14, D-15, D-17, D-18) plus D-04, D-05, D-20 | Phase 3 (checkout) design freeze | Pending |
| G2 — Pilot geography + courier model verified (EXT-LOG-*, incl. EXT-LOG-05 run-sheet workflow); D-28, D-29 defaults approved | Phase 4 start | Pending |
| G3 — Hosting provider + legal/sanctions review (EXT-LEGAL-*, EXT-INFRA-*) | Any paid infrastructure / staging deploy | Pending |
| G4 — Accountant review of `FINANCIAL_SYSTEM.md` chart of accounts, postings (T1–T18) and treasury rules | Phase 5 start | Pending |
| G5 — Pilot launch readiness checklist (`phases/PHASE_06.md`), incl. owner-approved thresholds D-22…D-29 and staffed maker-checker roles | Public pilot | Pending |
| G6 — Sham Cash documentation + merchant agreement obtained | Phase 7 start | Blocked (external) |

## Phase tracker

A phase moves to **Complete** only when every acceptance criterion is met and CI is green. "Code generated" is not a status.

| Phase | Title | Status | Started | Completed |
|-------|-------|--------|---------|-----------|
| 0 | Foundations & verification spikes | Not started | — | — |
| 1 | Identity, access control & seller onboarding | Not started | — | — |
| 2 | Catalog, inventory & storefront browsing | Not started | — | — |
| 3 | Cart, checkout & order management | Not started | — | — |
| 4 | Ledger core, run-sheet delivery & COD collection | Not started | — | — |
| 5 | Settlement, payouts, returns & refunds | Not started | — | — |
| 6 | Operations hardening & pilot launch | Not started | — | — |
| 7 | Sham Cash integration | **Blocked** (EXT-PAY-*) | — | — |

## Change log

| Date | Change | Reference |
|------|--------|-----------|
| 2026-12-04 | Owner abandoned the earlier Google AI Studio plan. Clean-slate documentation set v0.1 created from the owner's stated requirements. | — |
| 2026-12-04 | Candidate tables `seller_ledger_entries` and `platform_ledger_entries` replaced by a single double-entry general ledger (`ledger_accounts` / `ledger_transactions` / `ledger_entries`). | ADR-006 |
| 2026-12-04 | Added a Phase 7 (Sham Cash), marked blocked; the six delivery phases (0–6) end at pilot launch. | `MASTER_PLAN.md` |
| 2026-12-04 | Proposed React Router framework mode (SPA first, SSR-ready) for the storefront — awaiting approval. *(Superseded in v0.2.)* | ADR-009 |
| 2026-12-04 | v0.1 baseline preserved: git commit tagged `docs-v0.1` and byte-identical copy with SHA-256 sums in `archive/docs-v0.1/`. | — |
| 2026-12-04 | **v0.2 — review Decision 1 (maker-checker):** status-bound CHECKs with explicit `IS NOT NULL`; write-once approver columns and allowed transitions by trigger; ledger-level approval backstop; privileged role grants via DB-enforced two-person requests; limits of DB enforcement documented with organisational controls. | ADR-013; `DATABASE_DESIGN.md` §3.1, §3.14, §3.16; `AUTH_AND_ACCESS_CONTROL.md` §4.3–4.4 |
| 2026-12-04 | **v0.2 — review Decision 2 (ledger):** header-level deferred balance check (≥ 2 entries, balanced per version); same-transaction rule for entries (`created_xact`); per-entry trigger removed; `app_runtime` not owner/superuser; new tests. | ADR-006 (revised); `DATABASE_DESIGN.md` §1, §3.13; `TESTING_STRATEGY.md` §4.1 |
| 2026-12-04 | **v0.2 — review Decision 3 (D-10 = b):** release only after remittance or approved write-off; write-off ≠ payout authorisation; treasury rules P1–P6, buffer, coverage alert/freeze, snapshots, transfers; shortage SLA, budget and limits as owner-approved configurable defaults. | ADR-014; `FINANCIAL_SYSTEM.md` T4–T6, T17–T18, §8; D-22…D-27 |
| 2026-12-04 | **v0.2 — review Decision 4 (currency):** original and converted snapshots on collections and refunds; tender lines for mixed old/new banknotes; cash rounding rules; no factor or date finalised before verification. | ADR-005 (revised); `CURRENCY.md` §1, §2, §6; `DATABASE_DESIGN.md` §3.5, §3.12, §3.14 |
| 2026-12-04 | **v0.2 — review Decision 5 (SEO):** public catalog routes server-rendered from the pilot (React Router framework mode, subject to spike P0-20); meta-tag injector dropped; caching, canonical, hreflang, JSON-LD, hydration and security rules; no Next.js without a separate justification. D-03 answered. | ADR-009 (rewritten); `STOREFRONT.md` §2, §5; `DEPLOYMENT.md` §3 |
| 2026-12-04 | **v0.2 — review Decision 6 (courier):** offline courier PWA deferred beyond the pilot; run-sheet / operations-entry workflow; customer-controlled delivery code never printed or shown to staff; audited manual events; supervisor confirmation of high-risk deliveries; append-only corrections with approved reversals; evidence storage and retention. | ADR-015; `LOGISTICS_SYSTEM.md` §5–6; `COD_LIFECYCLE.md` §3.3, §4.1; D-28…D-30 |
| 2026-12-04 | v0.2 baseline preserved: tag `docs-v0.2` and byte-identical copy with SHA-256 sums in `archive/docs-v0.2/`; v0.3 work on branch `docs/v0.3-review-revisions`. | `archive/docs-v0.2/ARCHIVE_NOTE.md` |
| 2026-12-04 | **v0.3 — second review, Finding 1 (critical, delivery code):** the v0.2 code was relayed through courier, paper, scan and keyer, so "never shown to staff" was false. Withdrawn. Delivery is applied only on the customer's own authenticated confirmation with a non-secret handover reference (R1/R1′) or on a keyed report plus a staff-attested call by a non-keyer (R2; two callers for high value); contradictions are incidents; alternatives (IVR, SMS, staff call, QR, signature) compared; offline handling, fraud controls and data lifecycle documented. | ADR-015 rev.; `LOGISTICS_SYSTEM.md` §5.4; `COD_LIFECYCLE.md` §3.3; `DATABASE_DESIGN.md` §3.11; D-12, D-29, D-31, D-32; EXT-INFRA-08; R-20, R-22, R-23 |
| 2026-12-04 | **v0.3 — Finding 2 (financial immutability):** deny-by-default column allowlist per status transition (`approval_mutable_columns`); final records fully immutable; child rows locked; cancel/fail columns added; controlled changes for financial settings and cash-location/bank-account flags; append-only record corrections; payout-method details frozen; commission rules can only be ended. | ADR-013 rev.; `DATABASE_DESIGN.md` §3.16, §3.16d; BR-FIN-019…021; D-33; R-24 |
| 2026-12-04 | **v0.3 — Finding 3 (currency versions):** `guard_currency_version` trigger — planned → active → legacy → retired only, approval by a second user, definition and approval metadata frozen; activation inside the cutover transaction; denominations verified and frozen. | ADR-005 rev., ADR-013 rev.; `DATABASE_DESIGN.md` §3.16b; `CURRENCY.md` §2, §6; BR-CUR-011; R-25 |
| 2026-12-04 | **v0.3 — Finding 4 (cash arithmetic):** numeric intermediates (no bigint overflow), reduced bounded factors from `version_factor()`, exact conversion for physical cash (rejected, never rounded), cash-increment and denomination checks, numeric aggregate equality at commit, tender lines only in the applying transaction. | ADR-005 rev.; `DATABASE_DESIGN.md` §3.12, §3.16c; `CURRENCY.md` §2, §6.3, §7; BR-CUR-009, BR-CUR-010 |
| 2026-12-04 | **v0.3 — Finding 5 (snapshots):** freeze triggers on orders, vendor orders, order items, payments, collections and refunds; INSERT-time source checks; exact posting and due CHECKs; `guard_due_change` must match the history row and `version_factor()` exactly. | `DATABASE_DESIGN.md` §3.16a; BR-CUR-012; `TESTING_STRATEGY.md` §4.1d |
| 2026-12-04 | v0.3 baseline preserved: tag `docs-v0.3` and byte-identical copy with SHA-256 sums in `archive/docs-v0.3/`; v0.4 work on branch `docs/v0.4-review-revisions` (local commit, not pushed). | `archive/docs-v0.3/ARCHIVE_NOTE.md` |
| 2026-12-04 | **v0.4 — third review, issue 1 (`collected_at`):** `collected_at`, delivered times, return window, seller hold and the legacy-tender deadline test use only the server-recorded `created_at` of the basis confirmation (customer for R1/R1′, the later staff call for R2); courier `occurred_at` is evidence only; `created_at` / `recorded_at` forced to server time; `check_collected_at`; BR-LOG-015; D-34 for legacy notes confirmed after the deadline. | `LOGISTICS_SYSTEM.md` §5.4.10, §5.5; `COD_LIFECYCLE.md` §3.3.4; `DATABASE_DESIGN.md` §3.11, §3.12; ADR-015 v0.4 |
| 2026-12-04 | **v0.4 — issue 2 (denominations):** tender lines itemized with denomination kind, face value and piece count, FK to `currency_denominations`, approved and `accepted_in_cash`, one line per denomination; unitemized line only in the active version outside coexistence; `cash_increment_minor` = smallest accepted denomination that divides all others (replaces the gcd rule); D-35. | `CURRENCY.md` §2, §6.3, §7; `DATABASE_DESIGN.md` §3.12, §3.16b; ADR-005 v0.4; BR-CUR-010 |
| 2026-12-04 | **v0.4 — issue 3 (R2 eligibility):** one canonical R2 rule — keyed report; gate E1 window expired / E2 recipient not account holder / E3 reference locked / E4 customer dispute; no customer `received_paid` / `not_received`; independent caller(s); two-call line = high value or `orders.risk_hold`. Same text in logistics, COD and DB triggers; new frozen `orders.risk_hold`, `orders.recipient_is_account_holder`; `R2_NOT_ELIGIBLE`; BR-LOG-016, FR-C-14. | `LOGISTICS_SYSTEM.md` §5.4.7; `COD_LIFECYCLE.md` §3.1, §3.3.3; `DATABASE_DESIGN.md` §3.9, §3.11 |
| 2026-12-04 | **v0.4 — issue 4 (D-33 scope):** `failure_reason` of payouts and refunds removed from `correctable_reference_columns` (narrative, not a reference); seed = three `external_reference` columns; deposit reference left open in D-33. | `DATABASE_DESIGN.md` §3.16d; ADR-013 v0.4; `OPEN_QUESTIONS.md` D-33 |
| 2026-12-04 | **v0.4 — issue 5 (stale wording):** "cash collection against the customer's code" (MASTER_PLAN §3.1) and "code lockout" (PHASE_06 acceptance 5a) corrected; historical change notes kept. | `MASTER_PLAN.md`, `phases/PHASE_06.md` |
| 2026-12-04 | v0.4 baseline preserved: tag `docs-v0.4` and byte-identical copy with SHA-256 sums in `archive/docs-v0.4/`; v0.4.1 work on branch `docs/v0.4.1-review` (local commit, not pushed). | `archive/docs-v0.4/ARCHIVE_NOTE.md` |
| 2026-12-04 | **v0.4.1 — banknote mathematics verified:** the rule "smallest accepted note divides all others" makes the payable amounts exactly the multiples of that note (proof + brute force on 3 000 random sets); the reviewer's {100, 200, 500} example pays 300 as 3 × 100 or 100 + 200; the rule proves payability, not which notes were paid, so unitemized lines are defined precisely and limited; denomination withdrawal mid-version opened as D-35(4). | `CURRENCY.md` §2, §7; `DATABASE_DESIGN.md` §3.16b; ADR-005 v0.4.1 note; `TESTING_STRATEGY.md` §4.1c |
| 2026-12-04 | **v0.4.1 — R2 independence:** gap found by the model — a staff call saying "not received" did not block R2; now an incident (BR-LOG-013). Callers excluded against every keyer of the attempt, checked again at application. Independence table; accounts ≠ people stated as residual risk; correction confirmer as caller and shift staffing opened as D-36. | `LOGISTICS_SYSTEM.md` §5.4.7; `COD_LIFECYCLE.md` §3.3.3; `DATABASE_DESIGN.md` §3.11; `TESTING_STRATEGY.md` §4.4a |
| 2026-12-04 | **v0.4.1 — `collected_at`:** server stamps use `clock_timestamp()` (wall clock at insert) instead of `now()` (transaction start, which an open transaction could hold in the past), also for the confirmation-window tests; `check_collected_at` also checks the return window and seller hold. | `DATABASE_DESIGN.md` §3.11, §3.12; `LOGISTICS_SYSTEM.md` §5.4.10 |
| 2026-12-04 | **v0.4.1 — decisions:** D-34 and D-35 marked as not blocking D-00, with the phase each must precede; defaults marked as proposals; "What blocks D-00" list added. Model tests (59 checks) executed; database tests not executable (no schema). | `OPEN_QUESTIONS.md`; `TESTING_STRATEGY.md` §4.4a |
| 2026-12-04 | v0.4.1 baseline preserved: tag `docs-v0.4.1` and byte-identical copy with SHA-256 sums in `archive/docs-v0.4.1/`; v0.4.2 work on branch `docs/v0.4.2-review` (local commit, not pushed). | `archive/docs-v0.4.1/ARCHIVE_NOTE.md` |
| 2026-12-04 | **v0.4.2 — R2 consistency:** E4 (dispute as gate), customer `not_received` (blocks R2) and the matrix row applying R2 after E4 + correction stated as one workflow. R2 has two paths: D (keyed delivered report; gates E1–E3) and F (applied failure + customer dispute + confirmed correction to `delivered`; gate E4 only). `not_received` blocks both; the handover reference is voided when a failure is applied; a confirmed failure → delivered correction applies nothing; disputes and staff calls: claim vs. verification. No new feature, endpoint, field or error code. | `LOGISTICS_SYSTEM.md` §5.4.7, §5.4.11; `COD_LIFECYCLE.md` §3.3, §4; `DATABASE_DESIGN.md`; `API_CONTRACTS.md` |
| 2026-12-04 | **v0.4.2 — tests and decisions:** model re-run (66 checks incl. R2-23, all E4 scenarios and all 26 v0.4.1 rows; exhaustive property check over 2 400 reachable states, 0 violations); database tests not executable (no schema). D-36 kept open; D-37 (self-contradicting customer; mistyped failure without dispute) added with interim rules; neither blocks D-00. | `TESTING_STRATEGY.md` §4.4b; `OPEN_QUESTIONS.md` |
| 2026-12-04 | **v0.4.2 model review** (branch `docs/v0.4.2-model-review`; v0.4.2 preserved as tag `docs-v0.4.2` and `archive/docs-v0.4.2/`): the row above overstated the check — it was a bounded check over 2 400 generated combinations, of which 52 are reachable. Model corrected (path F requires an applied failure; staff-call insert rules; D-37(a) sequence) and re-run: 148 checks and a reachability search over 161 778 states, 0 violations; database tests still not executable. D-37(a) dispute stated as an accepted evidence/incident record; no rule or decision added. | `TESTING_STRATEGY.md` §4.4c; `verification/` |
| 2026-12-05 | Model-review revision committed (4e87c77) and tagged `docs-v0.4.2-model-review` (annotated; no archive copy; not pushed). | `DATABASE_DESIGN.md` §4.1; `TESTING_STRATEGY.md` §4.4 |
| 2026-12-05 | **Owner decisions:** D-00 architecture package conditionally approved (modular monolith, Express, PostgreSQL, Drizzle, Firebase Auth, phases 0–6, Phase 7 blocked; not production readiness); R-22 accepted for the pilot; R-23 **not** accepted, open — D-00 not complete and Phase 0 does not start while it is open; mitigation options with technical and financial effects to be presented. D-16 = (a), AI Studio not used (EXT-DEV-01 not applicable), local free tools. D-19 accepted, with Supertest, Testcontainers / Docker Postgres and fast-check; no paid plan enabled automatically. Push not permitted (decided at P0-15). Human reviewer not yet named; AI review does not replace it. | `OPEN_QUESTIONS.md` D-00, D-16, D-19; `RISK_REGISTER.md` R-22, R-23; `EXTERNAL_DEPENDENCIES.md` EXT-DEV-01; `DEVELOPMENT_GUIDE.md` (status note) |

## Known blockers

1. No verified information yet on: Firebase/Google service reachability from Syrian networks, SMS/OTP delivery to +963 numbers, courier companies, SYP redenomination details, Sham Cash merchant API, applicable e-commerce/tax/data-protection law. See `EXTERNAL_DEPENDENCIES.md`.
2. Owner decisions pending — see `OPEN_QUESTIONS.md`. **D-00 is not complete:** its architecture package is conditionally approved (2026-12-05), but R-23 is not accepted and stays open, so Phase 0 does not start. What blocks D-00 itself is listed in `OPEN_QUESTIONS.md` ("What blocks D-00").
3. (v0.2) Configurable thresholds D-22…D-30 need owner-approved values before the phases that use them. (v0.3) Also D-31…D-33. (v0.4) Also D-34 (legacy notes confirmed after the tender deadline) and D-35 (tender itemization, denomination sets); D-33 partly open (deposit reference). (v0.4.1) D-35(4) and D-36 added. (v0.4.2) D-37 added; none of D-34…D-37 blocks D-00.
4. (2026-12-05) No human reviewer with PostgreSQL / financial-system experience is named yet. `DEVELOPMENT_GUIDE.md` (§4, §5.1) requires human review of migrations and of ledger, finance, COD, auth and upload code; AI review is not counted as human review. This stays open until the owner names a reviewer.
5. (2026-12-05) No remote repository and no push permission; CI (P0-15) needs both — owner decision at P0-15.

DEVELOPMENT_GUIDE.md (taslak)

# Development Guide — Conventions and AI-Assisted Workflow

> Status: PROPOSED · v0.1 · 2026-12-04
> Applies to human developers and AI coding tools alike. If an AI environment is used, §5 applies. **D-16 answered (2026-12-05): option (a)** — conventional Git repository + an AI coding assistant; Google AI Studio is not used, so the AI Studio checks of §5.3 are not applied (`OPEN_QUESTIONS.md`, *Answered decisions*).

## 1. Workflow
1. Pick **one task** from the current phase file (`phases/PHASE_0X.md`, IDs like `P3-07`).
2. Create a branch `p3-07-short-name`.
3. Implement only that task's scope, plus its tests and doc updates.
4. Run locally: `pnpm typecheck && pnpm lint && pnpm test && pnpm test:int`.
5. Open a PR using the template (task ID, what changed, BR-IDs covered, test evidence, migration notes).
6. CI green + review → merge → tick the task in the phase file.

## 2. Coding conventions (backend)
- **Module boundaries:** import other modules only via `modules/<name>/index.ts`. Never write another module's tables.
- **Services** take `(tx, input, actor)`; are pure of Express; return domain objects; throw typed `DomainError(code, details)`.
- **Mutations** run in `withTransaction`. Status changes use guarded updates (`WHERE status = $expected`).
- **Money:** only `packages/money` types (`Money`, `bigint`). No `number` for amounts; no floats; no `toFixed`. JSON boundary uses strings.
- **Ledger:** only `ledger.post()` via a named posting-rule builder. Never insert ledger rows directly.
- **Time:** inject `clock.now()`. No `new Date()` in business logic.
- **IDs:** `ids.newId()` (UUIDv7).
- **Validation:** zod schemas from `packages/contracts` at the route edge. `.strict()` objects.
- **Errors:** never leak stack traces or SQL to clients; log with `requestId`.
- **Logging:** no PII; use the logger's redaction.
- **Dependencies:** adding a runtime dependency needs a one-line justification in the PR. Prefer the existing stack.

## 3. Coding conventions (frontend)
- Logical CSS only (`I18N_RTL_GUIDE.md` §3.2). Semantic tokens only.
- Every user-visible string goes through i18n; Arabic first.
- Server state through TanStack Query hooks generated per contract; no ad-hoc `fetch`.
- Prices only via `<Price>`; money input only via `<MoneyInput>`.
- Every data view implements loading/empty/error/offline states (`DESIGN_SYSTEM.md` §3).

## 4. Database changes
- Edit Drizzle schema → `pnpm db:generate` → **read the SQL** → add hand-written SQL migration for triggers/constraints if needed → `pnpm db:migrate` → tests.
- Never edit a merged migration. Never use `drizzle-kit push` against shared databases.
- Migrations touching `ledger_*`, `payouts`, `refunds`, `cod_*`, `inventory_*` require a second reviewer.

## 5. Working with AI coding tools (including Google AI Studio)

### 5.1 Ground rules
1. **One task per session.** Give the tool the task ID and its acceptance criteria, not "build the checkout".
2. **Always provide context files** in the prompt: the task block from the phase file, the relevant sections of `DATABASE_DESIGN.md` / topic doc, the module's `index.ts`, and the existing files to modify.
3. **List files allowed to change.** Anything else must stay untouched. Reject outputs that rewrite unrelated files.
4. **Never paste secrets**, real customer data, or production config into an AI tool.
5. **Tests first or alongside.** The output must include tests that fail without the change.
6. **Human review is mandatory** for: migrations, ledger/finance/COD code, auth/permissions, file upload handling.
7. **No invented integrations.** If the tool proposes calling a payment/courier/SMS API, reject it unless the API is listed as Verified in `EXTERNAL_DEPENDENCIES.md`.
8. **Keep exports runnable.** Code must run with standard commands (`pnpm install`, `pnpm dev`, `pnpm test`) outside the AI environment.

### 5.2 Prompt template

```
ROLE: You are implementing task <ID> in the Souq Al-Sham monorepo.
READ FIRST (provided below): <phase task block>, <doc sections>, <existing files>.
SCOPE: Only change/create these files: <list>. Do not modify any other file.
RULES:
- TypeScript strict. Money = bigint minor units via packages/money; never floats.
- Use Tailwind logical utilities only (ms/me/ps/pe/start/end); all strings via i18n (ar first).
- Mutations inside withTransaction; guarded status updates; idempotency where specified.
- Do not add dependencies unless listed: <allowed deps>.
- Do not call any external API not listed as verified.
DELIVERABLES:
1. Code changes (full file contents for each file in scope).
2. Tests: <test names / BR-IDs to cover>.
3. Commands to run: pnpm typecheck && pnpm lint && pnpm test && pnpm test:int
4. A short note listing assumptions and anything left undone.
ACCEPTANCE: <copied acceptance criteria>.
```

### 5.3 Google AI Studio specifics **[VERIFY current capabilities before relying on them]** · *(2026-12-05) AI Studio is not used (D-16 = (a)): the first two items are not applied in the current workflow; the last two rules still apply to any AI environment.*
- Check (Phase 0) whether the current AI Studio build environment can: run a Node/Express server, connect to PostgreSQL, run migrations and Vitest, and export a project that runs unchanged locally. Record the result in `EXTERNAL_DEPENDENCIES.md` (new item EXT-DEV-01).
- If any of these is missing: use AI Studio only for **isolated front-end components** (inside `packages/ui` or a single page), then copy them into the repo through a normal PR with tests. Backend, migrations and finance code are developed in a conventional environment.
- Never let an AI environment regenerate whole apps on top of existing working code. Changes enter through PRs into the Git repository, which is the source of truth.
- After every import from an AI environment, run the full CI locally before opening the PR.

## 6. Definition of Done (task)
- [ ] Scope limited to the task; unrelated files untouched
- [ ] Types, lint, unit, integration tests green locally and in CI
- [ ] New/changed BR-IDs covered by named tests
- [ ] i18n keys in ar/en/tr; RTL checked for UI work
- [ ] Docs updated (topic doc, `DATABASE_DESIGN.md`, API catalogue) if behaviour/schema changed
- [ ] Migration reviewed (if any); second reviewer for finance/inventory tables
- [ ] Phase file task ticked with PR link

5. Yapılan kontroller

Ana depoda yalnızca okuma yaptım. Taslağı deponun scratchpad'deki geçici bir kopyasına uyguladım, kontrolleri orada çalıştırdım ve kopyayı sildim.

Kontrol
Sonuç
git diff --check, taslak uygulanmış kopyada
Çıktı yok (OK)
git diff --check, ana depoda
Çıktı yok (OK); değişiklik yok
verification/verify_v042.py, kopyada
148 kontrolün hepsi geçti. Bu bir doküman ve model kontrolüdür, veritabanı testi değildir
archive/docs-v0.4.2 ile docs-v0.4.2 tag'i
50/50 dosya aynı; SHA256SUMS kontrolü geçti
README, archive/, verification/
Kopyada da değişmemiş
Tablo sütun sayıları, satır sonu boşlukları
Tutarlı; satır sonu boşluğu yok
OPEN_QUESTIONS, RISK_REGISTER, EXTERNAL_DEPENDENCIES
Önceki taslakla byte düzeyinde aynı
R-23
Yeni metinde her geçtiği yerde "not accepted" veya "open" diyor
D-00 ve Phase 0
"Not complete" ve "Phase 0 does not start" ifadeleri değişmedi
R-22
"Accepted for the pilot … does not close or remove the risk" ifadesi değişmedi
D-16 ve D-19
Satırlar değişmedi
D-36, D-37, O1–O4
Değişmedi (önceki turdaki byte karşılaştırması bu dosyalar için hâlâ geçerli)
İnsan denetçi şartı ve ücretli altyapı ifadeleri
Değişmedi

6. Çözülemeyen veya dikkat gerektiren noktalar

1. GitHub deposu: M7madGamer/desktop-tutorial deposunun varlığını ve içeriğini doğrulamadım; dışarıya istek göndermedim. Dokümandaki cümle senin beyanına dayanıyor. Bu oturumda o depoyu kullanmadım ve ana depoya remote olarak da eklemedim.
2. Engel 5: "No remote repository and no push permission" ifadesini değiştirmedim. Repository satırındaki yeni cümle, rapor deposunun bu kapsamda olmadığını açıklıyor. İstersen aynı açıklamayı engel 5'e de eklerim; kapsamı aşmamak için eklemedim.
3. [VERIFY] işareti: Tarihsel içerik olduğu için kaldırmadım; yanıltıcı olmasını başlık notu engelliyor.
4. README.md satır 5: "D-00 pending" ifadesi kararın gereği olarak kalıyor.
5. docs-v0.4.2 tag türü: Bu tag lightweight; diğerleri annotated. Önceden beri böyleydi, değiştirmedim.

Taslağı depoya uygulamak için ayrı onayını bekliyorum. Onay verirsen önce beş dosyayı uygulayıp diff'i yeniden göstereceğim; commit için de ayrıca onay isteyeceğim.
