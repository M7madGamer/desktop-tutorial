Kontroller tamamlandı. Şimdi önerdiğim düzeltmeleri ayrı bir taslak kopyada hazırlıyorum; mevcut taslağa ve depoya dokunmuyorum.

Depoda hiçbir dosya değişmedi; stage, commit, tag ve push yapılmadı. Kontrollerde iki gerçek sorun buldum: geçen turda 5d'de yaptığım bir düzeltme yanlıştı ve D-38'in Phase 5 ile bağlantısı eksik. Düzeltme önerileri 6. bölümde.

## 1. Taslağın tam diff'i (kısaltma yok)

- 6 dosya, 25 satır ekleme, 20 satır silme.
- Dosya: `/tmp/claude-0/s/073357104978/scratchpad/draft_gate.diff`, sha256 `fc4c1498bebf8b537b14aa38ab47825351eefc332b6638085f0002e182a8ad42`.
- Baz: HEAD `ca4fb68`.

```diff
diff --git a/docs/OPEN_QUESTIONS.md b/docs/OPEN_QUESTIONS.md
index e5f434e..acbb8c4 100644
--- a/docs/OPEN_QUESTIONS.md
+++ b/docs/OPEN_QUESTIONS.md
@@ -1,14 +1,12 @@
 # Decisions Requiring Owner Approval
 
-> **Version status (C10):** this text is the post-v0.4.2 model-review revision of the documentation. It comes after tag `docs-v0.4.2` (commit 48808f3) and is **not** the tagged v0.4.2. It is identified by the annotated tag `docs-v0.4.2-model-review`. The owner decisions of 2026-12-05 (D-00 conditional, D-16, D-19) were recorded after that tag.
-> Status: living document · 2026-12-04 · **v0.2:** D-03 and D-10 answered in the review decisions; D-01 and D-12 recommendations updated for run sheets; D-22…D-30 added (all configurable thresholds require owner approval). **v0.3:** D-12 and D-29 updated for customer delivery confirmation; D-31…D-33 added. **v0.4:** D-12 updated (R2 eligibility, two-call line); D-33 updated (correctable columns narrowed; deposit reference open); D-34 and D-35 added. **v0.4.1:** D-34/D-35 timing stated and marked as not blocking D-00; D-35(4) and D-36 added; a list of what does block D-00 (end of this section). **v0.4.2:** R2 path D / path F (`LOGISTICS_SYSTEM.md` §5.4.11); D-36 wording aligned (E4 = path F), still open; D-37 added. **v0.4.2 model review:** D-36 proposal (scope a2) recorded as a proposal only — rules in force unchanged, D-36 still open; the "five people" count corrected to at least four accounts. **2026-12-05 owner decisions:** the D-00 architecture package is **conditionally approved**, but D-00 is **not complete**: R-22 is accepted for the pilot, R-23 is **not** accepted and stays open (see the D-00 row and "What blocks D-00"). D-16 and D-19 answered (moved to *Answered decisions*). Phase 0 has not started.
+> **Version status (C10):** this text is the post-v0.4.2 model-review revision of the documentation. It comes after tag `docs-v0.4.2` (commit 48808f3) and is **not** the tagged v0.4.2. It is identified by the annotated tag `docs-v0.4.2-model-review`. The owner decisions of 2026-12-05 (D-00, D-16, D-19; R-23 moved from G0 to G5; D-38) were recorded after that tag.
+> Status: living document · 2026-12-04 · **v0.2:** D-03 and D-10 answered in the review decisions; D-01 and D-12 recommendations updated for run sheets; D-22…D-30 added (all configurable thresholds require owner approval). **v0.3:** D-12 and D-29 updated for customer delivery confirmation; D-31…D-33 added. **v0.4:** D-12 updated (R2 eligibility, two-call line); D-33 updated (correctable columns narrowed; deposit reference open); D-34 and D-35 added. **v0.4.1:** D-34/D-35 timing stated and marked as not blocking D-00; D-35(4) and D-36 added; a list of what does block D-00 (end of this section). **v0.4.2:** R2 path D / path F (`LOGISTICS_SYSTEM.md` §5.4.11); D-36 wording aligned (E4 = path F), still open; D-37 added. **v0.4.2 model review:** D-36 proposal (scope a2) recorded as a proposal only — rules in force unchanged, D-36 still open; the "five people" count corrected to at least four accounts. **2026-12-05 owner decisions:** the D-00 architecture package was first **conditionally approved** (R-23 not accepted); R-22 accepted for the pilot; D-16 and D-19 answered (moved to *Answered decisions*). **Later the same day:** acceptance of R-23 was removed from the conditions of D-00 and G0 and made a condition of gate G5 — R-23 stays **open and not accepted**, and the pilot does not launch while it is open; D-00 approved (architecture and phase 0–6 roadmap only) and moved to *Answered decisions*; D-38 added. G0 is **not** recorded as complete; Phase 0 has not started.
 > Ordered by priority: what blocks the earliest work comes first. Each item lists a recommendation; approving "as recommended" is enough to proceed.
 
 ## Priority 1 — needed to approve the plan (gate G0)
 
-| ID | Decision | Options | Recommendation | Affects |
-|----|----------|---------|----------------|---------|
-| **D-00** | Approve the overall architecture and roadmap | Approve / approve with changes / reject | Approve: modular monolith, Express + PostgreSQL + Drizzle + Firebase Auth, phases 0–6, Phase 7 blocked. **Owner decision 2026-12-05 — conditional approval of the architecture package:** modular monolith, Express, PostgreSQL, Drizzle, Firebase Auth, the phase 0–6 roadmap, and Phase 7 kept blocked. This is not a statement of production readiness; all other open decisions and every **[VERIFY]** item stay open. Residual risk R-22 is accepted for the pilot. Residual risk **R-23 is not accepted and stays open**. Under the unchanged rule in "What blocks D-00", D-00 is therefore **not complete** and Phase 0 does not start while R-23 is open. R-23 risk-reduction options, with their technical and financial effects, are to be presented to the owner for a separate decision | Everything |
+All Priority-1 decisions — D-00, D-16 and D-19 — are answered (see *Answered decisions*). Gate G0 is **not** yet recorded as complete: the owner verifies its conditions separately (`PROJECT_STATUS.md`). Phase 0 has not started; it also needs its own prerequisites (`phases/PHASE_00.md`).
 
 ## Priority 2 — needed before Phase 1–3 design freeze (gate G1)
 
@@ -59,12 +57,14 @@ None of these values has been verified against real operating data. The "suggest
 | **D-35** | (v0.4) Tender itemization and denomination sets that do not fit the cash-increment rule | (1) Must every COD delivery be itemized per denomination, or only lines with legacy notes and lines during a coexistence period? Always itemizing gives a per-delivery check against finance's count but adds keying on every line. (2) If the officially verified denominations of a version do not satisfy "the smallest accepted denomination divides all others" (`CURRENCY.md` §2), what is the cash increment? Options: choose a larger increment that every accepted set can pay (e.g. the lcm-based step), mark some denominations `accepted_in_cash = false` for couriers, or accept a runtime representability check. (3) Remittance cash lines that count notes not `accepted_in_cash`: accepted with a finance incident (v0.4 default) or rejected | (1) Itemize only legacy-version and coexistence-period lines (v0.4 default; setting `cod.tender_itemization` = `legacy_and_coexistence`, alternative `always`). (2) Decide only once the real denominations are verified; until then approval of a version that breaks the rule is blocked. (3) Accept and raise an incident, because the notes physically exist and must be counted. (4) (v0.4.1) A denomination that is withdrawn, or stops being accepted by couriers, while its version is in use: the accepted set is frozen after approval, so the documents do not yet say whether this needs a new version, a controlled change or only an operational instruction. No recommendation until EXT-CUR-01 shows how withdrawals are announced. **Status (v0.4.1):** the defaults in (1) and (3) are proposals, not final rules | **None of the four blocks D-00.** (1) before Phase 4 go-live (G5), the schema supports both answers; (2) before the first currency version with verified denominations is approved (Phase 2 seed) — it becomes blocking only if the verified set breaks the rule; (3) before Phase 5 (remittance count); (4) before any version is activated for live cash |
 | **D-36** | (v0.4.1) Independence and staffing of staff attestation | The database requires callers ≠ every keyer and ≠ correction requester, and two distinct callers on a two-call line. Open: (a) may the supervisor who **confirmed** an E4 correction (v0.4.2: R2 path F) also be a caller? Current rule: yes (TESTING §4.4b, E4-08); if excluded, E4-09. Excluding them raises independence; an E4 (path F) two-call case then needs **at least four distinct accounts** — the keyer, who may also be the correction requester (no rule requires them to differ), the confirmer and two callers. Four is a minimum, not a ceiling: each further distinct keyer, correction requester or correction decider on the attempt adds one, e.g. five when keyer and requester are different people (model review correction: earlier text said five as a fixed number); (b) the minimum number of named users holding `logistics.delivery.attest` per shift (a two-call line needs at least three distinct users: keyer and two callers) and whether auditors or the owner may be callers | Recommendation: (a) exclude the confirmer from calling on the same attempt if the pilot staffing allows it, otherwise keep the current rule and sample every E4 case in the re-call audit; (b) at least three attest-capable users per shift, or two-call lines wait for the next shift (they are not applied, which is safe but slower). (v0.4.2 model review) **Proposal for (a), not in force — scope a2:** a user who **confirmed or rejected any correction** on the attempt may not make an R2 staff call on that attempt (symmetrical to the existing exclusion of every correction requester; checked when the call is recorded and again at application). Effect on the **minimum** number of distinct accounts (lower bounds): path F one-call 2 → 3, path F two-call 3 → at least 4. Path D is unchanged (one-call 2, two-call 3) unless a correction exists on the attempt. Staffing per shift: a two-call path F line needs two callers who hold `logistics.delivery.attest` and are **not** excluded. So the shift needs 2 + (the number of excluded accounts on that shift who also hold the attest permission) attest-capable users — typically 3, when the confirmer is an attest-capable supervisor on the shift; one more for each keyer, correction requester or other correction decider on the shift who holds the attest permission; fewer if the deciders worked an earlier shift. Operational cost: when a shift lacks enough eligible accounts, the path F line waits for the next shift. Nothing is applied meanwhile (safe), but the seller hold starts later and review-SLA alerts fire. Role matrix: `LOGISTICS_SYSTEM.md` §5.4.7. No keyer ≠ requester rule is proposed. Owner decision; neither the recommendation nor the proposal is presented as final | **Does not block D-00.** Before Phase 4 acceptance (P4-13) and the Phase 6 staffing check (5b) |
 | **D-37** | (v0.4.2) Customer statements that contradict each other, and failure reports keyed by mistake | (a) **Self-contradicting customer:** the customer said `not_received` while the reference was active, the failure was then applied, and the same customer now disputes it ("I received and paid"). Interim rule (`LOGISTICS_SYSTEM.md` §5.4.11 Q1): the dispute is accepted and flagged `customer_self_contradiction`; nothing is applied automatically; R1 and R2 stay blocked on both paths because a `not_received` exists. Open: how such a case may be closed — whether some further verification may ever lift the block, or the attempt always stays a failure (re-attempt / return). (b) **Keyer typo without a dispute:** the courier really delivered but the keyer entered a failure and the customer never disputes. Interim rule (`COD_LIFECYCLE.md` §4): a correction failure → `delivered` is refused (`PRECONDITION_FAILED`), so no delivery can be applied for that attempt; the failure stands and finance handles any cash handed in as an overage/incident. Open: whether such a correction may ever be allowed on other evidence, and if so which (any such route would be a new R2 path and needs its own review) | Recommendation: keep both interim rules for the pilot — they never apply a delivery without either the customer or an E4 dispute, which is safe but leaves some genuine deliveries to manual handling; review the incident counts after the pilot. Owner decision; the interim rules are not presented as final | **Does not block D-00.** Before Phase 4 acceptance (P4-10, P4-13) |
+| **D-38** | (2026-12-05) R-23 design requirements | Requirements the R-23 controls need before the pilot; open, no rule in force. **DR-1 — re-call record:** where re-calls are stored, that the record cannot be changed, that the sample is selected at random by the system (not by the person who re-calls), which permission records a re-call (the `auditor` role is read-only today), and what is recorded (who called, server time, outcome); today the documents say only "logged in the admin app". **DR-2 — unreachable customer:** number of attempts, time limit and outcome; no rule exists today. **DR-3 — effect on seller release:** whether an open re-call discrepancy blocks release; today only a pending delivery-event correction does (BR-FIN-003, `FINANCIAL_SYSTEM.md` T5). **DR-4 — who re-calls, and role separation:** auditor or owner (`LOGISTICS_SYSTEM.md` §5.4.7); whether the owner may also be finance approver and/or a caller (see D-36(b)) | No recommendation in force. The owner has ruled out an indefinite hold of seller payouts for unreachable customers (DR-2 needs a bounded rule). Recorded considerations for DR-4: if the owner both re-calls and approves finance, the sample should be system-selected, the re-call record append-only with discrepancies opening incidents automatically, the owner should not key, call or act on corrections for attempts they re-call, and re-call records should be compared with incidents periodically by someone independent of the owner | **Does not block D-00 or G0.** Not needed for G2 (Phase 4 start). Before Phase 4 acceptance (P4-13; design of P6-04); the R-23 decision at gate G5 depends on it (`phases/PHASE_06.md` 5d) |
 
-### What blocks D-00 (v0.4.1 assessment, re-checked v0.4.2)
+### What blocks D-00 (v0.4.1 assessment, re-checked v0.4.2; rule changed 2026-12-05)
 D-00 approves the architecture and roadmap, not production readiness. Passing the document checks does **not** make the system ready for production; no code, schema or database test exists yet.
-- **Blocking D-00 itself:** only the Priority-1 items — D-00 (the decision), D-16 (development environment) and D-19 (tooling defaults) — and the owner's acceptance of the residual risks stated in the documents (R-22, R-23: the staff-attestation fallback proves distinct accounts, not distinct people; delivery proof depends on customers confirming in the app).
-- **Status 2026-12-05:** D-16 and D-19 answered; the D-00 architecture package conditionally approved; R-22 accepted for the pilot; **R-23 not accepted — open**. This rule is unchanged: while R-23 is open, D-00 is not complete and Phase 0 does not start.
-- **Not blocking D-00, but blocking a later gate:** D-34 (before a redenomination cutover), D-35 (parts by phase, see the row), D-36 and D-37 (before Phase 4 acceptance), D-29/D-31 values (before go-live), D-33 remainder (Phase 5), and all **[VERIFY]** external facts — notably EXT-CUR-01 (factor, dates, denominations), courier parties (EXT-LOG-*) and legal questions — which no document revision can settle.
+- **Blocking D-00 itself:** only the Priority-1 items — D-00 (the decision), D-16 (development environment) and D-19 (tooling defaults) — and the owner's acceptance of residual risk R-22 (delivery proof depends on customers confirming in the app). Until the 2026-12-05 rule change below, this list also included R-23 (the staff-attestation fallback proves distinct accounts, not distinct people).
+- **Status 2026-12-05:** D-16 and D-19 answered; the D-00 architecture package conditionally approved; R-22 accepted for the pilot; **R-23 not accepted — open**. Under the rule as it then stood, D-00 was not complete and Phase 0 could not start.
+- **Rule changed 2026-12-05 (owner):** acceptance of R-23 is no longer a condition of D-00 or gate G0. R-23 stays **open and not accepted**; it is a condition of gate G5 — the pilot does not launch while R-23 is open, and launches only after the D-38 requirements are implemented and exercised in the dry run and the owner's explicit decision on the residual risk is recorded (`phases/PHASE_06.md` 5d, `RISK_REGISTER.md` R-23). D-00 was then approved (*Answered decisions*). G0 is not recorded as complete until the owner verifies its conditions separately (`PROJECT_STATUS.md`).
+- **Not blocking D-00, but blocking a later gate:** D-34 (before a redenomination cutover), D-35 (parts by phase, see the row), D-36 and D-37 (before Phase 4 acceptance), D-38 (before Phase 4 acceptance) and R-23 (gate G5), D-29/D-31 values (before go-live), D-33 remainder (Phase 5), and all **[VERIFY]** external facts — notably EXT-CUR-01 (factor, dates, denominations), courier parties (EXT-LOG-*) and legal questions — which no document revision can settle.
 
 ## Answered decisions
 
@@ -72,6 +72,7 @@ D-00 approves the architecture and roadmap, not production readiness. Passing th
 |----|----------|--------|------|
 | — | Abandon the Google AI Studio plan and design from a clean slate | Yes (owner) | 2026-12-04 |
 | **D-03** | Storefront rendering (ADR-009) | **SSR for public catalog routes from the pilot**, React Router framework mode if the P0-20 spike confirms suitability; account, cart and checkout client-side; no Next.js without a separate concrete justification (owner, review Decision 5). Formal effect subject to D-00. | 2026-12-04 |
+| **D-00** | Overall architecture and roadmap | **Approved (owner, 2026-12-05):** modular monolith, Express, PostgreSQL, Drizzle, Firebase Auth, the phase 0–6 roadmap, Phase 7 kept blocked. First approved conditionally the same day (condition: R-23); that condition was then moved to gate G5 ("What blocks D-00"). The approval covers the architecture and the phase 0–6 roadmap only — it is **not** approval of production readiness, legal compliance, Firebase reachability from Syria (EXT-AUTH-01) or going live. R-22 accepted for the pilot; **R-23 not accepted and open — it blocks the pilot launch (G5, D-38)**. All other open decisions and every **[VERIFY]** item stay open. G0 is recorded as complete only by a separate owner decision | 2026-12-05 |
 | **D-16** | Development environment | **(a)** conventional Git repository + an AI coding assistant, under `DEVELOPMENT_GUIDE.md`. AI Studio is **not** used (EXT-DEV-01 and spike P0-18 therefore do not apply). Development starts with local, free tools. AI review does **not** replace the mandatory human review (`DEVELOPMENT_GUIDE.md` §4, §5.1); no human reviewer has been named yet | 2026-12-05 |
 | **D-19** | Tooling defaults | **Accepted:** pnpm workspaces, pg-boss, Vitest, Playwright, GitHub Actions; the test tools of `ARCHITECTURE.md` §2 — Supertest, Testcontainers / Docker Postgres, fast-check — are part of the same decision. No paid plan or infrastructure is enabled automatically; any paid tier needs a separate owner approval (G3) | 2026-12-05 |
 | **D-10** | Courier shortages vs. seller funds | **Option (b)**: seller funds released only after courier remittance or an approved write-off; treasury liquidity controls; a write-off does not authorise a payout without liquid funds (owner, review Decision 3; ADR-014). Formal effect subject to D-00. | 2026-12-04 |
diff --git a/docs/PROJECT_STATUS.md b/docs/PROJECT_STATUS.md
index 4a41be8..f26498c 100644
--- a/docs/PROJECT_STATUS.md
+++ b/docs/PROJECT_STATUS.md
@@ -6,8 +6,8 @@
 
 | Item | State |
 |------|-------|
-| Overall stage | **Planning — D-00 architecture package conditionally approved (2026-12-05); D-00 not complete.** R-23 is not accepted and stays open; while it is open, Phase 0 does not start (`OPEN_QUESTIONS.md` D-00). The documentation revisions are not approval of Phase 0, and passing document checks does not mean production readiness. |
-| Application code | None. Implementation is blocked until D-00 is complete (R-23 open). |
+| Overall stage | **Planning — D-00 approved (2026-12-05; architecture and phase 0–6 roadmap only); G0 not yet recorded as complete; Phase 0 not started.** R-23 is not accepted and stays open; it blocks the pilot launch (G5), no longer Phase 0. D-00 is not approval of production readiness, legal compliance, Firebase reachability or going live, and passing document checks does not mean production readiness. |
+| Application code | None. Implementation is blocked until G0 is recorded as complete by the owner and the Phase 0 prerequisites are met, including a code-hosting account (EXT-INFRA-06, provider not chosen; `phases/PHASE_00.md`). |
 | Paid infrastructure | None created. None may be created without explicit owner approval. |
 | Repository | Documentation only: a local git repository holds `docs/` (v0.1 commit tagged `docs-v0.1`; v0.2 tagged `docs-v0.2` on branch `docs/v0.2-review-revisions`; v0.3 tagged `docs-v0.3` on branch `docs/v0.3-review-revisions`; v0.4 tagged `docs-v0.4` on branch `docs/v0.4-review-revisions`; v0.4.1 tagged `docs-v0.4.1` on branch `docs/v0.4.1-review`; v0.4.2 on branch `docs/v0.4.2-review`, tagged `docs-v0.4.2`; model-review revision on branch `docs/v0.4.2-model-review`, tagged `docs-v0.4.2-model-review`; none pushed) and `archive/docs-v0.1/` … `archive/docs-v0.4.2/`; `main` still points at the v0.1 commit. No application code exists. (2026-12-05) The owner proposes keeping code and documentation in one monorepo, as `ARCHITECTURE.md` §3 lays out (`docs/` beside `apps/` and `packages/`); no file has been moved. No remote repository and no push permission yet: push is decided separately at P0-15. The GitHub repository `M7madGamer/desktop-tutorial` is used only to transfer reports and files; it is not the project repository and not a remote of it (this repository has no remote configured). |
 | External integrations | None verified. See `EXTERNAL_DEPENDENCIES.md`. |
@@ -16,12 +16,12 @@
 
 | Gate | Required before | Status |
 |------|-----------------|--------|
-| G0 — Architecture & roadmap approval (this document set) | Any code (Phase 0) | **Not complete** (2026-12-05): architecture package conditionally approved; D-16 and D-19 answered; R-22 accepted for the pilot; R-23 open — Phase 0 does not start while it is open |
+| G0 — Architecture & roadmap approval (this document set) | Any code (Phase 0) | **Not complete** (2026-12-05) — owner verification pending. Conditions as documented (`OPEN_QUESTIONS.md`, "What blocks D-00"): D-00 approved; D-16 and D-19 answered; R-22 accepted for the pilot. R-23 is no longer a G0 condition (open; gate G5). G0 is recorded as complete only by a separate owner decision |
 | G1 — Priority-2 decisions in `OPEN_QUESTIONS.md` answered (D-02, D-07, D-09, D-11, D-13, D-14, D-15, D-17, D-18) plus D-04, D-05, D-20 | Phase 3 (checkout) design freeze | Pending |
 | G2 — Pilot geography + courier model verified (EXT-LOG-*, incl. EXT-LOG-05 run-sheet workflow); D-28, D-29 defaults approved | Phase 4 start | Pending |
 | G3 — Hosting provider + legal/sanctions review (EXT-LEGAL-*, EXT-INFRA-*) | Any paid infrastructure / staging deploy | Pending |
 | G4 — Accountant review of `FINANCIAL_SYSTEM.md` chart of accounts, postings (T1–T18) and treasury rules | Phase 5 start | Pending |
-| G5 — Pilot launch readiness checklist (`phases/PHASE_06.md`), incl. owner-approved thresholds D-22…D-29 and staffed maker-checker roles | Public pilot | Pending |
+| G5 — Pilot launch readiness checklist (`phases/PHASE_06.md`), incl. owner-approved thresholds D-22…D-29 and staffed maker-checker roles; (2026-12-05) R-23 gate: D-38 requirements implemented and exercised in the dry run and the owner's explicit decision on the R-23 residual risk recorded — no pilot launch while R-23 is open (acceptance 5d) | Public pilot | Pending |
 | G6 — Sham Cash documentation + merchant agreement obtained | Phase 7 start | Blocked (external) |
 
 ## Phase tracker
@@ -77,11 +77,12 @@ A phase moves to **Complete** only when every acceptance criterion is met and CI
 | 2026-12-04 | **v0.4.2 model review** (branch `docs/v0.4.2-model-review`; v0.4.2 preserved as tag `docs-v0.4.2` and `archive/docs-v0.4.2/`): the row above overstated the check — it was a bounded check over 2 400 generated combinations, of which 52 are reachable. Model corrected (path F requires an applied failure; staff-call insert rules; D-37(a) sequence) and re-run: 148 checks and a reachability search over 161 778 states, 0 violations; database tests still not executable. D-37(a) dispute stated as an accepted evidence/incident record; no rule or decision added. | `TESTING_STRATEGY.md` §4.4c; `verification/` |
 | 2026-12-05 | Model-review revision committed (4e87c77) and tagged `docs-v0.4.2-model-review` (annotated; no archive copy; not pushed). | `DATABASE_DESIGN.md` §4.1; `TESTING_STRATEGY.md` §4.4 |
 | 2026-12-05 | **Owner decisions:** D-00 architecture package conditionally approved (modular monolith, Express, PostgreSQL, Drizzle, Firebase Auth, phases 0–6, Phase 7 blocked; not production readiness); R-22 accepted for the pilot; R-23 **not** accepted, open — D-00 not complete and Phase 0 does not start while it is open; mitigation options with technical and financial effects to be presented. D-16 = (a), AI Studio not used (EXT-DEV-01 not applicable), local free tools. D-19 accepted, with Supertest, Testcontainers / Docker Postgres and fast-check; no paid plan enabled automatically. Push not permitted (decided at P0-15). Human reviewer not yet named; AI review does not replace it. | `OPEN_QUESTIONS.md` D-00, D-16, D-19; `RISK_REGISTER.md` R-22, R-23; `EXTERNAL_DEPENDENCIES.md` EXT-DEV-01; `DEVELOPMENT_GUIDE.md` (status note) |
+| 2026-12-05 | **Owner decisions (gate change):** acceptance of R-23 removed from the conditions of D-00 and G0 and made a condition of gate G5 — R-23 stays open and not accepted; the pilot does not launch while it is open. D-00 approved — architecture and phase 0–6 roadmap only; not production readiness, legal compliance, Firebase reachability or going live. G0 **not** recorded as complete (the owner verifies its conditions separately); Phase 0 not started. D-38 (R-23 design requirements DR-1…DR-4) added, needed before Phase 4 acceptance. README status updated. | `OPEN_QUESTIONS.md` D-00, D-38; `RISK_REGISTER.md` R-23; `phases/PHASE_04.md`; `phases/PHASE_06.md` 5d; `README.md` |
 
 ## Known blockers
 
 1. No verified information yet on: Firebase/Google service reachability from Syrian networks, SMS/OTP delivery to +963 numbers, courier companies, SYP redenomination details, Sham Cash merchant API, applicable e-commerce/tax/data-protection law. See `EXTERNAL_DEPENDENCIES.md`.
-2. Owner decisions pending — see `OPEN_QUESTIONS.md`. **D-00 is not complete:** its architecture package is conditionally approved (2026-12-05), but R-23 is not accepted and stays open, so Phase 0 does not start. What blocks D-00 itself is listed in `OPEN_QUESTIONS.md` ("What blocks D-00").
-3. (v0.2) Configurable thresholds D-22…D-30 need owner-approved values before the phases that use them. (v0.3) Also D-31…D-33. (v0.4) Also D-34 (legacy notes confirmed after the tender deadline) and D-35 (tender itemization, denomination sets); D-33 partly open (deposit reference). (v0.4.1) D-35(4) and D-36 added. (v0.4.2) D-37 added; none of D-34…D-37 blocks D-00.
+2. Owner decisions pending — see `OPEN_QUESTIONS.md`. **D-00 is approved** (2026-12-05; architecture and phase 0–6 roadmap only). **G0 is not recorded as complete** (separate owner verification), and Phase 0 also needs a code-hosting account (EXT-INFRA-06; provider not chosen). R-23 is not accepted, stays open and blocks the pilot launch (G5). What blocked D-00 is listed in `OPEN_QUESTIONS.md` ("What blocks D-00").
+3. (v0.2) Configurable thresholds D-22…D-30 need owner-approved values before the phases that use them. (v0.3) Also D-31…D-33. (v0.4) Also D-34 (legacy notes confirmed after the tender deadline) and D-35 (tender itemization, denomination sets); D-33 partly open (deposit reference). (v0.4.1) D-35(4) and D-36 added. (v0.4.2) D-37 added; none of D-34…D-37 blocks D-00. (2026-12-05) D-38 added; it blocks Phase 4 acceptance and, through R-23, gate G5.
 4. (2026-12-05) No human reviewer with PostgreSQL / financial-system experience is named yet. `DEVELOPMENT_GUIDE.md` (§4, §5.1) requires human review of migrations and of ledger, finance, COD, auth and upload code; AI review is not counted as human review. This stays open until the owner names a reviewer.
 5. (2026-12-05) No remote repository and no push permission; CI (P0-15) needs both — owner decision at P0-15.
diff --git a/docs/README.md b/docs/README.md
index 1365847..1340806 100644
--- a/docs/README.md
+++ b/docs/README.md
@@ -2,7 +2,7 @@
 
 > **Document set version:** 0.4.2 (R2 consistency revision of v0.4.1; baselines preserved: v0.1 in git tag `docs-v0.1` and `archive/docs-v0.1/`, v0.2 in git tag `docs-v0.2` and `archive/docs-v0.2/`, v0.3 in git tag `docs-v0.3` and `archive/docs-v0.3/`, v0.4 in git tag `docs-v0.4` and `archive/docs-v0.4/`, v0.4.1 in git tag `docs-v0.4.1` and `archive/docs-v0.4.1/`)
 > **Date:** 2026-12-04
-> **Status:** PROPOSED — awaiting project-owner approval (**D-00 pending**). No application code may be written until the architecture and roadmap are approved (see `PROJECT_STATUS.md`). The v0.2–v0.4.2 changes are documentation revisions only; none starts Phase 0, and none means production readiness.
+> **Status:** architecture and phase 0–6 roadmap **approved by the project owner (D-00, 2026-12-05)**. This is not approval of production readiness, legal compliance or going live. No application code may be written until gate G0 is recorded as complete and the Phase 0 prerequisites are met (see `PROJECT_STATUS.md`); Phase 0 has not started. Residual risk R-23 is open and blocks the pilot launch (G5). The v0.2–v0.4.2 changes are documentation revisions only; none starts Phase 0, and none means production readiness.
 
 Brand names (provisional): **سوق الشام** (Arabic) · **Souq Al-Sham** (English) · **Şam Pazaryeri** (Turkish).
 
diff --git a/docs/RISK_REGISTER.md b/docs/RISK_REGISTER.md
index f3e0420..64f6aed 100644
--- a/docs/RISK_REGISTER.md
+++ b/docs/RISK_REGISTER.md
@@ -1,6 +1,6 @@
 # Risk Register
 
-> Status: living document · 2026-12-04 · Likelihood/Impact: L/M/H · v0.2: R-02, R-06, R-14 mitigations updated; R-15…R-21 added · v0.3: R-02, R-16 mitigations updated; R-20 re-scoped; R-22…R-25 added · v0.4: R-23 mitigation updated (R2 eligibility gates, two-call line) · v0.4.1: R-23 residual risk stated (accounts vs people; contradicting call) · 2026-12-05: R-22 accepted by the owner for the pilot (not closed); R-23 not accepted by the owner (D-00)
+> Status: living document · 2026-12-04 · Likelihood/Impact: L/M/H · v0.2: R-02, R-06, R-14 mitigations updated; R-15…R-21 added · v0.3: R-02, R-16 mitigations updated; R-20 re-scoped; R-22…R-25 added · v0.4: R-23 mitigation updated (R2 eligibility gates, two-call line) · v0.4.1: R-23 residual risk stated (accounts vs people; contradicting call) · 2026-12-05: R-22 accepted by the owner for the pilot (not closed); R-23 not accepted by the owner (D-00); R-23 moved from G0 to gate G5 (still open)
 
 | ID | Risk | L | I | Mitigation | Owner | Trigger to revisit |
 |----|------|---|---|-----------|-------|--------------------|
@@ -26,6 +26,6 @@
 | **R-20** | (v0.2, re-scoped v0.3) Customers socially engineered into confirming a delivery they have not received (fake "support" call or a courier pressing them to confirm before handing over) | M | M | Confirmation needs the customer's own session and the courier physically present with the reference; instruction text that we never ask for confirmation of an undelivered package; a later `not_received` report reopens the case; courier party remains liable for cash; per-courier dispute metrics. The v0.2 code-leak risk no longer exists (no secret) | Ops lead | Disputes after confirmation; customer reports |
 | **R-21** | (v0.2) SSR complexity: hydration mismatches, cache leaks of personal data, render cost | M | M | Spike P0-20; strict anonymous-only cacheable HTML; hydration tests; CSP; SSR alerts; fallback without Next.js (ADR-009) | Eng lead | Hydration errors; SSR latency |
 | **R-22** | (v0.3) Low customer confirmation rate (no smartphone, no data, unfamiliar flow) pushes most deliveries into staff attestation, raising cost and weakening proof | M | M | Confirmation window and reminders; simple one-field UI; staff-attested share limit and owner review (D-31); future IVR/SMS channels (D-32, EXT-INFRA-08); pilot metric. **(2026-12-05) Accepted by the owner for the pilot (D-00).** This does not close or remove the risk: it stays in this register, and the mitigations above and the trigger to revisit still apply | Ops lead | Customer-confirmation rate below **[DEFAULT] 60 %** in any week |
-| **R-23** | (v0.3) Keyer, supervisor and courier collude through the staff-attested fallback to record a false delivery | L | M | Caller ≠ keyer (DB); (v0.4) calls only when an R2 gate is open, two callers for a two-call line (high value or risk hold); (v0.4.1) callers ≠ every keyer, a contradicting call blocks R2; calls only to the order's phone; residual: the DB proves distinct accounts, not people — AUTH §4.4 controls, D-36; re-call sample; share limit; customer visibility and `not_received` report; courier still owes the cash. **(2026-12-05) Not accepted by the owner — open.** Risk-reduction options are to be presented before the pilot. While R-23 is open, D-00 is not complete and Phase 0 does not start (`OPEN_QUESTIONS.md` D-00) | Owner | Re-call discrepancies; share above limit |
+| **R-23** | (v0.3) Keyer, supervisor and courier collude through the staff-attested fallback to record a false delivery | L | M | Caller ≠ keyer (DB); (v0.4) calls only when an R2 gate is open, two callers for a two-call line (high value or risk hold); (v0.4.1) callers ≠ every keyer, a contradicting call blocks R2; calls only to the order's phone; residual: the DB proves distinct accounts, not people — AUTH §4.4 controls, D-36; re-call sample; share limit; customer visibility and `not_received` report; courier still owes the cash. **(2026-12-05) Not accepted by the owner — open.** Risk-reduction options are to be presented before the pilot. (Owner, later on 2026-12-05) R-23 is no longer a condition of D-00 or G0; it is a condition of gate G5: **while R-23 is open, the pilot does not launch**. The pilot launches only after the D-38 requirements (DR-1…DR-4) are implemented and exercised in the dry run and the owner's explicit decision on the residual risk is recorded here (`OPEN_QUESTIONS.md` D-38; `phases/PHASE_06.md` 5d) | Owner | Re-call discrepancies; share above limit; gate G5 |
 | **R-24** | (v0.3) A financially material field is changed after approval through a code path the allowlist model did not anticipate, or the allowlist itself is edited | L | H | Deny-by-default column allowlist per transition; allowlist table owned by the migration role, read-only to `app_runtime`; generic test that every non-listed column change fails; CI diff review of allowlist migrations | Tech lead | Any `FIELD_IMMUTABLE` error in production; allowlist migration |
 | **R-25** | (v0.3) Wrong redenomination factor or denominations entered, causing systematic cash or posting errors | L | H | EXT-CUR-01 verification with cited authority; second approver; factor and denominations frozen after leaving `planned`; reduced-fraction and range checks; dry-run cutover in staging | Finance | Before any `planned → active` |
diff --git a/docs/phases/PHASE_04.md b/docs/phases/PHASE_04.md
index 2128965..f6d4179 100644
--- a/docs/phases/PHASE_04.md
+++ b/docs/phases/PHASE_04.md
@@ -72,10 +72,11 @@ Ledger DB-level guarantees (all v0.2 cases); role boundary; approval-integrity h
 - [ ] Tasks merged; acceptance demonstrated
 - [ ] Dry run of the full run-sheet shift cycle with the pilot courier party (EXT-LOG-05) and the runbooks in `ADMIN_OPERATIONS.md` §3 (10–13)
 - [ ] Accountant pre-review of T1/T2 started (gate G4 prep)
+- [ ] (2026-12-05) D-38 (R-23 design requirements DR-1…DR-4) answered by the owner
 - [ ] `PROJECT_STATUS.md` updated
 
 ## Risks and unresolved questions
 - Keying load and errors grow with volume; metrics feed the courier-app exit criteria (D-30, R-16).
 - Collusion between a keyer and a supervisor is not prevented by the database (R-15, `AUTH_AND_ACCESS_CONTROL.md` §4.4).
 - (v0.3) Customers who cannot confirm in the order page push deliveries into staff attestation (cost, weaker proof — R-22); the staff-attested share is measured from the first shift and reviewed against D-31.
-- (v0.3) Collusion of keyer, attesting supervisors and courier through the fallback (R-23).
+- (v0.3) Collusion of keyer, attesting supervisors and courier through the fallback (R-23). (2026-12-05) Its design requirements D-38 (DR-1…DR-4) must be answered before Phase 4 acceptance; R-23 itself is decided at gate G5 (`phases/PHASE_06.md` 5d).
diff --git a/docs/phases/PHASE_06.md b/docs/phases/PHASE_06.md
index 6fd2a90..1f16417 100644
--- a/docs/phases/PHASE_06.md
+++ b/docs/phases/PHASE_06.md
@@ -24,7 +24,7 @@ Phase 5 complete; G3 approved (provider, region, budget, legal); legal texts dra
 | P6-01 | Support tickets (customer/seller/staff, internal notes, attachments, SLA timers) | `support`, all apps |
 | P6-02 | Reviews from delivered order items + moderation + rating aggregates | `reviews` |
 | P6-03 | Notification channels per verification (FCM push, SMS gateway, email) behind a channel adapter; preferences | `notifications` |
-| P6-04 | Fraud rules v2 + ops review queue; random delivery confirmation sampling | `platform`, `apps/admin` |
+| P6-04 | Fraud rules v2 + ops review queue; random delivery confirmation sampling (re-call record and sample selection as decided in D-38 DR-1) | `platform`, `apps/admin` |
 | P6-05 | Admin home work queues & ops dashboards (pilot metrics) | `apps/admin` |
 | P6-06 | Security hardening: CSP per app, ZAP baseline in CI, secret rotation procedure, dependency review, permission audit | all |
 | P6-07 | Performance: k6 load test (SSR catalog pages, search, checkout, run-sheet keying and review queue) at 3× pilot; DB index review with `EXPLAIN` on top queries | `api`, `storefront-ssr` |
@@ -62,6 +62,7 @@ ZAP baseline; k6 thresholds; accessibility checks (axe) in E2E; regression of al
 5a. (v0.2) Every configurable threshold — treasury buffer and coverage (D-22, D-23), shortage SLA, write-off budget and party limit (D-24, D-25, D-27), delivery risk thresholds and handover-reference lockout (D-29), evidence retention (D-28) — has an owner-approved value recorded in settings history.
 5b. (v0.2) At least two named people hold finance roles and at least two hold dispatch roles (keyer and supervisor are different people on every shift); (v0.4.1) applying a two-call line needs three distinct users with the required permissions (keyer, two callers) and an E4 case also a correction requester and confirmer (v0.4.2 model review: at least three distinct accounts for a two-call path F line under the rules in force, at least four if D-36 adopts the proposed exclusion of correction deciders from calling), so the shift plan names enough people or those lines wait — the minimum is D-36; the dry run contains no approval or confirmation by the same person on both sides.
 5c. (v0.2) The dry run includes at least one shortage (recovered and written off), one payout refused for insufficient funds, one corrected delivery event with an approved reversal, and (v0.3) deliveries applied on each rule (customer confirmation R1, staff attestation R2 with two callers on a high-value line; v0.4: R2 under each gate E1–E4 that occurs in the dry run and a two-call line caused by a risk hold), one contradiction incident, one controlled change to a financial setting and one record correction.
+5d. (2026-12-05) **R-23 gate:** the D-38 requirements (DR-1…DR-4, `OPEN_QUESTIONS.md`) are implemented and exercised in the dry run — sampled re-calls recorded as decided in DR-1, at least one re-call discrepancy handled as decided in D-38, an unreachable-customer case handled under the DR-2 rule, the DR-3 effect on seller release, and re-calls made only by the people and roles decided in DR-4 — and the owner's explicit decision on the R-23 residual risk is recorded in `RISK_REGISTER.md`. **While R-23 is open, the pilot does not launch.**
 6. Legal pages published; seller agreement accepted by pilot sellers.
 7. Owner signs the go-live checklist.
 
@@ -69,6 +70,7 @@ ZAP baseline; k6 thresholds; accessibility checks (axe) in E2E; regression of al
 - [ ] G3 approved; production infra provisioned via IaC; budget alerts on
 - [ ] Secrets in secret manager; gitleaks clean
 - [ ] Staff accounts with MFA; roles reviewed; no shared accounts
+- [ ] R-23 gate (acceptance 5d): D-38 cases passed in the dry run; the owner's explicit R-23 decision recorded in `RISK_REGISTER.md`; R-23 not open
 - [ ] Zones/rates/commission rules/settings reviewed and approved
 - [ ] Courier parties configured with exposure limits and deadlines
 - [ ] Payout channel tested with a small real transfer (owner-approved)
```

## 2. D-00'a bağlı kalan ifadeler

Bu ifadelere dokunmadım. Aşağıdaki tablo her birinin neye bağlı olduğunu ayrı ayrı gösteriyor.

### (A) D-00 dışında koşulu yok; güncellenebilir

| Yer | Mevcut ifade | Neden güncellenebilir |
|---|---|---|
| `OPEN_QUESTIONS.md` D-10 satırı | "Formal effect subject to D-00." | D-10(b) bir iş kararı ve tek koşulu D-00'dı. Eşik değerleri (D-22…D-27) ayrı satırlarda zaten açık. |
| `ADR_014_SETTLEMENT_AND_TREASURY.md` durum satırı | "Proposed (…; subject to D-00)" | D-00 koşulu karşılandı. Kalan bağımlılıklar başka maddeler: G4 muhasebeci incelemesi ve D-22…D-27. |

### (B) D-00 karşılandı ama başka bir koşul sürüyor; ifade "Accepted" yapılmamalı, yalnızca "subject to D-00" kısmı düzeltilebilir

| Yer | Sürmekte olan koşul |
|---|---|
| `OPEN_QUESTIONS.md` D-03; `ADR_009` durum satırı; `README.md` satır 57 ("Proposed — direction accepted (D-03), subject to D-00") | Çerçeve modu P0-20 spike'ına bağlı. P0-20 Phase 0'da ve Phase 0 başlamadı. |
| `ADR_013_APPROVAL_INTEGRITY` | D-33'ün kalan kısmı (deposit reference) açık. |
| `ADR_015_PILOT_COURIER_OPERATIONS` | D-36, D-37, D-38 açık; R-23 açık (G5); EXT-LOG-05 doğrulanmadı (G2). |

### (C) G0'a bağlı; K3 nedeniyle değişmemeli

| Yer | Mevcut ifade |
|---|---|
| `ADR_001_MODULAR_MONOLITH` | "Proposed (awaiting G0)" |
| `phases/PHASE_00.md` satır 3 | "Blocked by gate G0 (plan approval, D-00)" |
| `phases/PHASE_00.md` satır 14 | "G0 approved; D-16, D-19, D-03 answered." Bu bir ön koşul, bir durum iddiası değil. |

PHASE_00 satır 3 hâlâ doğru. Yalnızca "(D-00 approved 2026-12-05; G0 not complete)" diye netleştirilebilir.

### (D) "Proposed" yazan diğer ADR'ler; yeni bir sahip kararı gerekir

- **ADR-002, 003, 004:** D-00 metninde adıyla geçiyor (Express, PostgreSQL+Drizzle, Firebase Auth). ADR-004 için D-00 açıkça "Firebase erişimi onayı değildir" diyor; EXT-AUTH-01 [VERIFY].
- **ADR-005, 006, 007, 010, 011:** mimari paketin parçası. ADR-010'daki pg-boss D-19 ile kabul edildi.
- **ADR-008:** COD kısmı paketin içinde; Sham Cash kısmı G6'ya bağlı.
- **ADR-012:** nesne depolama sağlayıcısı G3'e ve ücretli altyapıya bağlı.

"Proposed" ifadesini "Accepted" yapmak, D-00'ın kapsamını ADR'lere taşıma kararıdır. Bunu ayrı bir karar olarak öneriyorum.

### (E) Belge başlıklarındaki "Status: PROPOSED"

22 tasarım belgesinin başlığında bu ifade var (MASTER_PLAN, ARCHITECTURE, DATABASE_DESIGN, FINANCIAL_SYSTEM vb.). Bunlar D-00'a değil, belgenin taslak durumuna bağlı ve içlerinde açık kararlar var. Önerim değiştirmemek. İsterseniz README'ye "başlıktaki PROPOSED = gözden geçirilebilir tasarım metni; mimari yön D-00 ile onaylı" diye tek bir açıklama notu eklenebilir.

Ayrıca `PROJECT_STATUS.md:49`'daki "awaiting approval" bir tarihsel kayıt ve zaten "Superseded" olarak işaretli. Dokunulmamalı.

## 3. G0, Phase 0 ve R-23 tutarlılığı

Kontroller taslak kopyasında, tüm `docs/` belgelerinde (archive hariç) yapıldı.

**G0:**
- G0 geçen her yerde ifade "not complete", "not yet recorded as complete" ya da "only by a separate owner decision".
- MASTER_PLAN:84 "Owner approves gates G0–G6" diyor; çelişki yok.

**Phase 0:**
- "Phase 0 started/begun" ya da "G0 approved/complete" iddiası hiçbir yerde yok.
- PHASE_00 durumu "NOT STARTED".

**R-23:**
- R-23 sekiz belgede geçiyor.
- OPEN_QUESTIONS, PROJECT_STATUS, RISK_REGISTER, README, PHASE_04 ve PHASE_06'da R-23 açık, kabul edilmemiş ve G5 kapısı olarak yer alıyor.
- LOGISTICS §5.4.7 (satır 175) ve ADR-015:36 R-23'ü yalnızca "residual risk" olarak tanımlıyor. Kabul veya D-00 hakkında bir şey söylemiyorlar; çelişki yok.

**Sonuç: tutarlı.**

## 4. Değişmemesi gerekenler

| Kural | Sonuç |
|---|---|
| D-36, D-37 satırları | HEAD ile birebir aynı |
| R-22 satırı | Birebir aynı |
| İnsan denetçi (blocker 4, D-16 metni, DEVELOPMENT_GUIDE) | Değişmedi |
| Ücretli altyapı ("Paid infrastructure" satırı, D-19 "separate owner approval (G3)") | Değişmedi |
| Push (blocker 5, Repository satırı) | Değişmedi |

Diff'in silinen satırlarında "paid", "push" ya da "human review" geçen bir satır yok.

## 5. D-38 ↔ Phase 4 kabulü ↔ G5 bağlantısı: bulunan sorunlar

1. **Geçen turdaki düzeltmem hatalıydı.** 5d'de "discrepancy that opens an incident" ifadesini, DR-1'i önceden belirlemek olur diye "handled as decided in D-38" ile değiştirmiştim. Oysa yürürlükteki kural zaten bunu söylüyor: `LOGISTICS_SYSTEM.md` §5.4.7, satır 182: "discrepancies are incidents". Bu durumda mevcut ifade yürürlükteki kuralı belirsizleştiriyor. **Düzeltme F1.**
2. **"design of P6-04" ifadesi kafa karıştırıcı.** D-38'in zaman hücresinde "Before Phase 4 acceptance (P4-13; design of P6-04)" yazıyor. P6-04 Phase 6'da olduğu için, "Phase 4 kabulünden önce" başlığı altında okununca çelişkili görünüyor. **Düzeltme F2.**
3. **"Answered" yeterli değil.** Phase 4 checklist'inde yalnızca "answered by the owner" var. Ancak DR-1'in cevabı belgelerde değişiklik gerektirecek. Örneğin `auditor` rolü bugün salt-okunur ve re-call tablosu ya da API'si hiçbir yerde yok. Cevap belgelere işlenmezse kabul kriteri boş kalır. **Düzeltme F3.**
4. **Phase 5 bağlantısı eksik.** DR-3 (açık re-call uyumsuzluğu satıcı ödemesini bloklar mı) Phase 5'teki P5-05'i (T5 ön koşulları) ve PHASE_05 kabul kriteri 2'yi etkiler. Taslakta PHASE_05'e hiç bağlantı yok. **Düzeltme F4.** Bu, 7. bir dosya demek; ayrı onayınızı gerektirir.
5. **Asimetri (bilgi amaçlı, değişiklik önermiyorum):**
   - PHASE_04 checklist'inde D-38 maddesi var ama D-36 ve D-37 maddeleri yok. Bu ikisi yalnızca başlık notunda (satır 4) geçiyor.
   - Talimatınız gereği D-36 ve D-37'ye dokunmadım. D-38 maddesi sizin K5 kararınız olduğu için kalıyor.
6. **5b personel sayısı:** DR-4 bir re-call sorumlusu eklerse 5b'deki sayı yetersiz kalabilir. 5d'deki "re-calls made only by the people and roles decided in DR-4" ifadesi bunu G5'te kapsıyor; ayrı bir değişiklik önermiyorum.
7. **Çelişki bulunmadı:**
   - G2 (Phase 4 başlangıcı) D-38'i gerektirmiyor.
   - 5d'deki "dry run", 5c ile aynı Phase 6 provası (P6-17).
   - R-23 kararı provadan sonra ve go-live'dan önce veriliyor. Zaman sırası doğru.

## 6. Önerilen düzeltmeler (F1–F4)

Bu düzeltmeler mevcut taslağa uygulanmadı; ayrı bir kopyada hazırlandı.

- Fark dosyası: `/tmp/claude-0/s/073357104978/scratchpad/draft_gate_fix_delta.diff`, sha256 `916a6409…9196`.
- Düzeltmeli kopyada `git diff --check` temiz; `verify_v042.py` 148 kontrolün hepsini geçti (doküman/model kontrolü, veritabanı testi değil).

**F1 — `phases/PHASE_06.md` 5d**
- Eski: `at least one re-call discrepancy handled as decided in D-38,`
- Yeni: `at least one re-call discrepancy recorded as an incident (rule in force, \`LOGISTICS_SYSTEM.md\` §5.4.7),`

**F2 — `OPEN_QUESTIONS.md` D-38, son hücre**
- Eski: `Before Phase 4 acceptance (P4-13; design of P6-04); the R-23 decision at gate G5 depends on it (\`phases/PHASE_06.md\` 5d) |`
- Yeni: `Before Phase 4 acceptance (P4-13). Its answers then set the design of the release preconditions in P5-05 (DR-3) and of the re-call sampling in P6-04 (DR-1); the R-23 decision at gate G5 depends on it (\`phases/PHASE_06.md\` 5d) |`

**F3 — `phases/PHASE_04.md` checklist**
- Eski: `- [ ] (2026-12-05) D-38 (R-23 design requirements DR-1…DR-4) answered by the owner`
- Yeni: `- [ ] (2026-12-05) D-38 (R-23 design requirements DR-1…DR-4) answered by the owner, and the answers written into the design documents they change`

**F4 — `phases/PHASE_05.md`, "Risks and unresolved questions" sonuna yeni satır (7. dosya, isteğe bağlı)**
```
+- (2026-12-05) D-38 DR-3 (open): if the owner decides that an open re-call discrepancy blocks seller release, it becomes a further T5 precondition in P5-05 and in acceptance criterion 2; until then the release preconditions are unchanged.
```

## 7. GitHub/Suriye değerlendirmesi

Bu değerlendirme diff'te yer almıyor; yalnızca rapordaki karşılaştırmada var. Diff'te GitHub geçen satırlar yalnızca mevcut D-19 (GitHub Actions) ve `M7madGamer/desktop-tutorial` satırları; yeni bir iddia eklenmedi.

Önceki raporda "GitHub … duyurdu" gibi kesin görünen ifadeler kullandım. Doğru hâli şöyle; **tümü doğrulanmadı [VERIFY]**:
- [VERIFY] Bir GitHub blog yazısının, Suriye'deki geliştiricilere özel ve ücretli özelliklerin yeniden açıldığını bildirdiği aktarılıyor. Yazının tarihi kaynaklarda çelişkili (Eylül 2025 / Şubat 2026).
- [VERIFY] Bazı hesaplarda kısıtlamanın sürdüğü ve "Trade controls" destek talebiyle çözüldüğü yalnızca topluluk gönderilerinde geçiyor.
- [VERIFY] EO 14312 (30 Haziran 2025) ve Eylül 2025 tarihli BIS kuralı ikincil kaynaklardan aktarıldı. OFAC ve BIS metinleri okunmadı. İhracat kısıtlamalarının ve listeye dayalı yaptırımların sürüp sürmediği bir hukukçu tarafından değerlendirilmeli (G3).
- [VERIFY] GitLab.com'un Suriye'ye hizmet vermediği el kitabında yazıyor; ifadenin güncelliği belirsiz.
- [VERIFY] Bitbucket/Atlassian için yalnızca tarihsiz bir destek cevabı ve cevapsız bir kullanıcı sorusu var.
- [VERIFY] Codeberg'in yapay zekâ kuralı ikincil haber kaynaklarından aktarıldı.

Sağlayıcı seçimi, hesap açma ve push sizin ayrı onayınıza bağlı.

## 8. Durum ve onay seçenekleri

Durum:
- Branch `docs/v0.4.2-model-review`, HEAD `ca4fb68`.
- Çalışma ağacı temiz, remote yok, tag'ler değişmedi.

Uygulama için şu seçeneklerden birini belirtmeniz gerekiyor:
- **(i)** Taslak olduğu gibi uygulansın (6 dosya).
- **(ii)** Taslak + F1–F3 uygulansın (6 dosya). **Önerim bu.**
- **(iii)** Taslak + F1–F4 uygulansın (PHASE_05 dahil 7 dosya).

2. bölümdeki (A) ve (B) güncellemeleri ayrı bir karar konusu; bu turda hiçbirini uygulamıyorum. Commit, tag ve push için ayrıca onay gerekecek.
