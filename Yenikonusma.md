Taslak depoya uygulanmadı. Depoda hiçbir dosya eklenmedi, silinmedi veya değiştirilmedi; stage, commit, tag ve push yapmadım.

Beş dosyanın taslak sonrası tam hâlini ve diff dosyasını ek olarak gönderdim. Bunlar depo dışındaki kopyalardır. Diff, bir önceki mesajda gösterdiğimle aynıdır: depodaki dosyalarla yeniden ürettiğimde kayıtlı diff'le birebir eşleşti.

## 1. Git durumu

```
## docs/v0.4.2-model-review
HEAD  4e87c778a4a4acd5382f7a3ab830104f77f88e14
      4e87c77 docs: v0.4.2 model review — lock order, D-36 proposal, test plan corrections
tag   docs-v0.4.2-model-review (HEAD)
git status --porcelain       → 0 satır (çalışma ağacı temiz)
git diff / git diff --cached → boş (stage edilmiş bir şey yok)
stash                        → 0
```

## 2. Unified diff'in tamamı (beş dosya)

```diff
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
+> Last updated: 2026-12-05 · Document set **v0.4.2** (R2 consistency revision of v0.4.1), model-review revision tagged `docs-v0.4.2-model-review` (commit 4e87c77), owner decisions of 2026-12-05 recorded after it. v0.1 is preserved in git tag `docs-v0.1` and `archive/docs-v0.1/`; v0.2 in git tag `docs-v0.2` and `archive/docs-v0.2/`; v0.3 in git tag `docs-v0.3` and `archive/docs-v0.3/`; v0.4 in git tag `docs-v0.4` and `archive/docs-v0.4/`; v0.4.1 in git tag `docs-v0.4.1` and `archive/docs-v0.4.1/`.
 
 ## Current state
 
 | Item | State |
 |------|-------|
-| Overall stage | **Planning — awaiting approval (D-00 pending).** The v0.2, v0.3, v0.4, v0.4.1 and v0.4.2 revisions are documentation changes only; they are not approval of D-00 or Phase 0, and passing document checks does not mean production readiness. |
-| Application code | None. Implementation is blocked until the owner approves the architecture and roadmap. |
+| Overall stage | **Planning — D-00 architecture package conditionally approved (2026-12-05); D-00 not complete.** R-23 is not accepted and stays open; while it is open, Phase 0 does not start (`OPEN_QUESTIONS.md` D-00). The documentation revisions are not approval of Phase 0, and passing document checks does not mean production readiness. |
+| Application code | None. Implementation is blocked until D-00 is complete (R-23 open). |
 | Paid infrastructure | None created. None may be created without explicit owner approval. |
-| Repository | Documentation only: a local git repository holds `docs/` (v0.1 commit tagged `docs-v0.1`; v0.2 tagged `docs-v0.2` on branch `docs/v0.2-review-revisions`; v0.3 tagged `docs-v0.3` on branch `docs/v0.3-review-revisions`; v0.4 tagged `docs-v0.4` on branch `docs/v0.4-review-revisions`; v0.4.1 tagged `docs-v0.4.1` on branch `docs/v0.4.1-review`; v0.4.2 on branch `docs/v0.4.2-review`; none pushed) and `archive/docs-v0.1/` … `archive/docs-v0.4.1/`. No application repository exists. |
+| Repository | Documentation only: a local git repository holds `docs/` (v0.1 commit tagged `docs-v0.1`; v0.2 tagged `docs-v0.2` on branch `docs/v0.2-review-revisions`; v0.3 tagged `docs-v0.3` on branch `docs/v0.3-review-revisions`; v0.4 tagged `docs-v0.4` on branch `docs/v0.4-review-revisions`; v0.4.1 tagged `docs-v0.4.1` on branch `docs/v0.4.1-review`; v0.4.2 on branch `docs/v0.4.2-review`, tagged `docs-v0.4.2`; model-review revision on branch `docs/v0.4.2-model-review`, tagged `docs-v0.4.2-model-review`; none pushed) and `archive/docs-v0.1/` … `archive/docs-v0.4.2/`; `main` still points at the v0.1 commit. No application code exists. (2026-12-05) The owner proposes keeping code and documentation in one monorepo, as `ARCHITECTURE.md` §3 lays out (`docs/` beside `apps/` and `packages/`); no file has been moved. No remote repository and no push permission yet: push is decided separately at P0-15. |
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
+> Applies to human developers and AI coding tools alike. If an AI environment is used, §5 applies. **D-16 answered (2026-12-05): option (a)** — conventional Git repository + an AI coding assistant; Google AI Studio is not used, so §5.3 does not apply (`OPEN_QUESTIONS.md`, *Answered decisions*).
 
 ## 1. Workflow
 1. Pick **one task** from the current phase file (`phases/PHASE_0X.md`, IDs like `P3-07`).
```

## 3. Dosya bazında değişiklikler

| Dosya | Eski + yeni satır | Ne değişiyor |
|---|---|---|
| OPEN_QUESTIONS.md | 11 | C10 notuna "2026-12-05 kararları tag'den sonra kaydedildi" cümlesi eklendi. Durum satırına 2026-12-05 kararları eklendi. D-00 satırına koşullu onayın kapsamı, R-22'nin kabulü, R-23'ün açık olduğu, D-00'ın tamamlanmadığı ve Phase 0'ın başlamadığı yazıldı. D-16 ve D-19, Priority 1'den *Answered decisions* tablosuna taşındı. "What blocks D-00" bölümüne bir durum maddesi eklendi; kuralın kendisi değişmedi. |
| PROJECT_STATUS.md | 16 | Tarih 2026-12-05 oldu. Genel aşama ve uygulama kodu satırları "koşullu onay, D-00 tamamlanmadı" diyor. Repository satırına tag'ler, `main`, monorepo önerisi ve push yasağı eklendi. G0 "Not complete" oldu. İki değişiklik kaydı satırı eklendi. Engel 2 güncellendi; insan denetçi (4) ve remote/push (5) için iki yeni engel maddesi eklendi. Başlıktaki arşiv listesi önceki hâliyle kaldı. |
| RISK_REGISTER.md | 6 | Başlık notu eklendi. R-22: pilot için kabul edildi, risk kapanmadı. R-23: kabul edilmedi, açık; Phase 0 başlamaz. |
| EXTERNAL_DEPENDENCIES.md | 4 | Başlık notu eklendi. EXT-DEV-01 "Not applicable" oldu, "Not verified" ibaresi korundu. |
| DEVELOPMENT_GUIDE.md | 2 | Satır 4'teki `[DECISION D-16]` etiketi yerine "D-16 answered: (a)" ve "§5.3 does not apply" yazıldı. §4, §5.1 ve §5.3'ün metni değişmedi. |

## 4. Önceki kararlarımızla tutarlılık kontrolü

Kontrolleri depo dosyalarını ve taslak kopyaları okuyarak yaptım; hiçbir dosyaya yazmadım.

| No | Kural | Sonuç |
|---|---|---|
| 4 | R-23 kabul edilmiş gibi gösterilmiyor | Yeni metinde R-23 geçen 11 yerin hepsi "not accepted", "open" veya "R-23 open" diyor. "R-23 … accepted" kalıbını olumsuzluk olmadan arayan regex arama boş döndü. |
| 5 | D-00 tamamlanmadı, Phase 0 başlamadı | Yeni metindeki "Phase 0" ifadelerinin hepsi "does not start" ya da "has not started". "Phase 0 starts" veya "D-00 complete/approved" diyen yeni bir ifade yok. |
| 6 | R-22 kabul edildi ama kapanmadı | R-22 satırı "This does not close or remove the risk … the trigger to revisit still apply" diyor. Başlıkta "(not closed)" var. |
| 7 | D-16 ve D-19 mutabakata uygun | D-16 = (a), AI Studio kullanılmıyor, yerel ücretsiz araçlar. D-19 = pnpm, pg-boss, Vitest, Playwright, GitHub Actions, Supertest, Testcontainers/Docker Postgres ve fast-check; ücretli plan otomatik etkinleşmiyor. |
| 8 | D-36, D-37 ve O1–O4 değişmedi | Bu kimlikleri içeren satırlar (yalnızca yeni eklenen durum satırları hariç) üç dosyada da byte düzeyinde aynı. OPEN_QUESTIONS'ta D-36 sayısı 3 → 3. D-28, D-29, D-31 ve diğer açık kararların satırlarına dokunulmadı. |
| 9 | İnsan denetçi gereksinimi | Kaldırılmadı. Yeni metin "AI review does not replace / is not counted as human review" diyor ve denetçi henüz atanmadığı için açık bir engel maddesi (4) eklendi. |
| 10 | Ücretli altyapı | Taslakta bir onay iması yok. Yeni metin "No paid plan or infrastructure is enabled automatically; any paid tier needs a separate owner approval (G3)" diyor. "Paid infrastructure: None created" satırı değişmedi. |

**Taslağa girmeyen dokümanlar:**
- **PHASE_00.md:** "NOT STARTED · Blocked by gate G0 (plan approval, D-00)" diyor. Taslakla uyumlu.
- **README.md, satır 5:** "D-00 pending" ifadesi kalıyor. Kararın gereği dokunmadım. "Kod yazılamaz" anlamı taslakla çelişmiyor, ama ifade farklı.
- **LOGISTICS_SYSTEM.md (satır 175), ADR-015 ve PHASE_04.md:** R-23'ü "residual risk" olarak tanımlıyor. Hiçbiri kabul edildiğini söylemiyor; çelişki yok.

**Senin kararını bekleyen iki nokta (önceki mesajda sormuştum, cevap gelmediği için taslakta önceki gibi duruyor):**
1. `archive/docs-v0.4.2/` depoda var: 52 dosya takip ediliyor ve SHA-256 kontrolü sorunsuz geçti. Repository satırında "`archive/docs-v0.1/` … `archive/docs-v0.4.2/`" yazıyor; bu bilgi doğru. Başlık satırındaki arşiv listesi ise kararın gereği değişmedi.
2. Değişiklik kaydı satırına R-22 ve DEVELOPMENT_GUIDE atıflarını kendim ekledim; senin istediğin bir değişiklik değil.

İkisinden birini istemezsen taslaktan çıkarırım.

## 5. R-23 açık; Phase 0 üzerindeki etkisi

Taslak metindeki zincir şöyle:
1. "What blocks D-00" kuralı değişmiyor: D-00, kalan risklerin (R-22 ve R-23) kabul edilmesine bağlı. Bu madde taslakta byte düzeyinde aynı.
2. R-22 kabul edildi. R-23 kabul edilmedi; bu, D-00 satırında, durum maddesinde ve RISK_REGISTER'daki R-23 satırında yazıyor.
3. Dolayısıyla D-00 tamamlanmadı. Taslakta bunu söyleyen 5 yer var: D-00 satırı, durum maddesi, Overall stage satırı, G0 satırı ve 2 numaralı engel.
4. G0, "Any code (Phase 0)" için gerekli ve "Not complete" durumunda. PHASE_00 de "Blocked by gate G0" diyor. Yani Phase 0 başlamıyor ve uygulama kodu engelli.
5. R-23'ü değerlendirdiğim seçeneklerin hiçbiri taslağa onaylanmış önlem olarak girmedi. Seçenek 1, 2 ve 3 onaylanmadı; Seçenek 4 de tek başına R-23'ü çözmüyor.

Diff'i inceleyip ayrıca onay verene kadar hiçbir değişikliği depoya uygulamayacağım.
