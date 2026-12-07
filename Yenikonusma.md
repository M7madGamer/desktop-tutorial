Kod barındırma karşılaştırması için gereken kaynakları buldum. Şimdi taslağı depo dışında, scratchpad'de hazırlıyorum.

Taslak hazır ve kontroller tamamlandı. Aşağıda kararları, etkilenen dosyaları, tam diff'i ve kod barındırma karşılaştırmasını sunuyorum. Depoda hiçbir şey değişmedi: dosya düzenlenmedi, stage, commit, tag veya push yapılmadı.

## 1. Kararların durumu

| Karar | Durum | Taslakta nasıl yer alıyor |
|---|---|---|
| K1 | Onaylandı | "What blocks D-00" bölümüne "Rule changed 2026-12-05" maddesi eklendi. R-23 artık D-00/G0 koşulu değil. Eski kural tarih notuyla korundu. |
| K2 | Onaylandı | D-00 *Answered decisions* tablosuna taşındı. Onay yalnızca mimari ve Phase 0–6 yol haritasını kapsıyor. Üretim hazırlığı, hukuki uygunluk, Firebase erişimi ve canlıya çıkış onaylanmış sayılmıyor. [VERIFY] maddeleri açık kalıyor. |
| K3 | **Onaylanmadı** | G0 "Not complete — owner verification pending" olarak kaldı. Phase 0 başlamadı. Phase 0 için kod barındırma hesabı (EXT-INFRA-06) da gerekiyor. |
| K4 | Onaylandı | PHASE_06'ya 5d kabul kriteri ve go-live checklist maddesi eklendi. G5 satırı güncellendi. R-23 açıkken pilot açılmıyor. |
| K5 | Onaylandı | Yeni D-38 satırı (DR-1…DR-4) eklendi. D-38, Phase 4 kabulünden önce çözülmeli. PHASE_04 checklist'ine ve risk satırına eklendi. |
| K6 | (a) seçildi | Karşılaştırma 6. bölümde. Hesap açılmadı, ödeme yapılmadı, push yapılmadı. |
| K7 | Onaylandı | README 5. satır güncellendi. Metinde "üretim hazırlığı / canlıya çıkış onayı değildir" ifadesi var. |

**Ek şartların karşılanması:**
- G0 tamamlanmış olarak işaretlenmedi.
- Phase 0 başlamış sayılmadı.
- D-36 ve D-37 satırları HEAD ile birebir aynı.
- R-22 satırı aynı; pilot için kabul edilmiş durumda.
- R-23 kabul edilmedi ve kapatılmadı.
- İnsan denetçi şartı (blocker 4) değişmedi.
- Ücretli altyapı ve push için ayrı onay şartı korunuyor.

## 2. Etkilenecek dosyalar

6 dosya değişiyor: 25 satır ekleniyor, 20 satır siliniyor.

| Dosya | Değişiklik |
|---|---|
| `docs/OPEN_QUESTIONS.md` | C10 ve durum satırı; Priority-1 tablosunun yerine not; D-38 satırı; "What blocks D-00" bölümü; D-00 cevaplanmış kararlara taşındı |
| `docs/PROJECT_STATUS.md` | Overall stage, Application code, G0 ve G5 satırları; yeni değişiklik kaydı satırı; blocker 2 ve 3 |
| `docs/RISK_REGISTER.md` | Başlık notu; R-23 satırı (G5 koşulu, tetikleyiciye "gate G5" eklendi) |
| `docs/phases/PHASE_04.md` | Checklist'e D-38 maddesi; R-23 risk satırına not |
| `docs/phases/PHASE_06.md` | P6-04 satırında D-38 DR-1 atfı; 5d kriteri; checklist maddesi |
| `docs/README.md` | 5. satırdaki durum ifadesi |

**Değişmeyenler:**
- PHASE_00 durum satırı. G0 tamamlanmadığı için hâlâ doğru.
- G2 satırı. D-38, Phase 4 başlangıcında değil, kabulünde gerekiyor.
- D-36, D-37, R-22.
- EXTERNAL_DEPENDENCIES, DEVELOPMENT_GUIDE, ADR'ler, `archive/`, `verification/`.

## 3. Tam taslak diff

Dosyanın yeri: `/tmp/claude-0/s/073357104978/scratchpad/draft_gate.diff`
sha256: `fc4c1498bebf8b537b14aa38ab47825351eefc332b6638085f0002e182a8ad42`

```diff
diff --git a/docs/OPEN_QUESTIONS.md b/docs/OPEN_QUESTIONS.md
@@ -1,14 +1,12 @@
 # Decisions Requiring Owner Approval
 
-> **Version status (C10):** … The owner decisions of 2026-12-05 (D-00 conditional, D-16, D-19) were recorded after that tag.
-> Status: living document · 2026-12-04 · … **2026-12-05 owner decisions:** the D-00 architecture package is **conditionally approved**, but D-00 is **not complete**: R-22 is accepted for the pilot, R-23 is **not** accepted and stays open (see the D-00 row and "What blocks D-00"). D-16 and D-19 answered (moved to *Answered decisions*). Phase 0 has not started.
+> **Version status (C10):** … The owner decisions of 2026-12-05 (D-00, D-16, D-19; R-23 moved from G0 to G5; D-38) were recorded after that tag.
+> Status: living document · 2026-12-04 · … **2026-12-05 owner decisions:** the D-00 architecture package was first **conditionally approved** (R-23 not accepted); R-22 accepted for the pilot; D-16 and D-19 answered (moved to *Answered decisions*). **Later the same day:** acceptance of R-23 was removed from the conditions of D-00 and G0 and made a condition of gate G5 — R-23 stays **open and not accepted**, and the pilot does not launch while it is open; D-00 approved (architecture and phase 0–6 roadmap only) and moved to *Answered decisions*; D-38 added. G0 is **not** recorded as complete; Phase 0 has not started.
 > Ordered by priority: …
 
 ## Priority 1 — needed to approve the plan (gate G0)
 
-| ID | Decision | Options | Recommendation | Affects |
-|----|----------|---------|----------------|---------|
-| **D-00** | Approve the overall architecture and roadmap | … Under the unchanged rule in "What blocks D-00", D-00 is therefore **not complete** and Phase 0 does not start while R-23 is open. R-23 risk-reduction options … | Everything |
+All Priority-1 decisions — D-00, D-16 and D-19 — are answered (see *Answered decisions*). Gate G0 is **not** yet recorded as complete: the owner verifies its conditions separately (`PROJECT_STATUS.md`). Phase 0 has not started; it also needs its own prerequisites (`phases/PHASE_00.md`).
 
@@ -59,12 +57,14 @@
 | **D-36** | … (unchanged) … | **Does not block D-00.** Before Phase 4 acceptance (P4-13) and the Phase 6 staffing check (5b) |
 | **D-37** | … (unchanged) … | **Does not block D-00.** Before Phase 4 acceptance (P4-10, P4-13) |
+| **D-38** | (2026-12-05) R-23 design requirements | Requirements the R-23 controls need before the pilot; open, no rule in force. **DR-1 — re-call record:** where re-calls are stored, that the record cannot be changed, that the sample is selected at random by the system (not by the person who re-calls), which permission records a re-call (the `auditor` role is read-only today), and what is recorded (who called, server time, outcome); today the documents say only "logged in the admin app". **DR-2 — unreachable customer:** number of attempts, time limit and outcome; no rule exists today. **DR-3 — effect on seller release:** whether an open re-call discrepancy blocks release; today only a pending delivery-event correction does (BR-FIN-003, `FINANCIAL_SYSTEM.md` T5). **DR-4 — who re-calls, and role separation:** auditor or owner (`LOGISTICS_SYSTEM.md` §5.4.7); whether the owner may also be finance approver and/or a caller (see D-36(b)) | No recommendation in force. The owner has ruled out an indefinite hold of seller payouts for unreachable customers (DR-2 needs a bounded rule). Recorded considerations for DR-4: if the owner both re-calls and approves finance, the sample should be system-selected, the re-call record append-only with discrepancies opening incidents automatically, the owner should not key, call or act on corrections for attempts they re-call, and re-call records should be compared with incidents periodically by someone independent of the owner | **Does not block D-00 or G0.** Not needed for G2 (Phase 4 start). Before Phase 4 acceptance (P4-13; design of P6-04); the R-23 decision at gate G5 depends on it (`phases/PHASE_06.md` 5d) |
 
-### What blocks D-00 (v0.4.1 assessment, re-checked v0.4.2)
+### What blocks D-00 (v0.4.1 assessment, re-checked v0.4.2; rule changed 2026-12-05)
 D-00 approves the architecture and roadmap, not production readiness. …
-- **Blocking D-00 itself:** only the Priority-1 items — D-00 (the decision), D-16 (development environment) and D-19 (tooling defaults) — and the owner's acceptance of the residual risks stated in the documents (R-22, R-23: the staff-attestation fallback proves distinct accounts, not distinct people; delivery proof depends on customers confirming in the app).
-- **Status 2026-12-05:** D-16 and D-19 answered; the D-00 architecture package conditionally approved; R-22 accepted for the pilot; **R-23 not accepted — open**. This rule is unchanged: while R-23 is open, D-00 is not complete and Phase 0 does not start.
-- **Not blocking D-00, but blocking a later gate:** D-34 (…), D-35 (…), D-36 and D-37 (before Phase 4 acceptance), D-29/D-31 values (before go-live), …
+- **Blocking D-00 itself:** only the Priority-1 items — D-00 (the decision), D-16 (development environment) and D-19 (tooling defaults) — and the owner's acceptance of residual risk R-22 (delivery proof depends on customers confirming in the app). Until the 2026-12-05 rule change below, this list also included R-23 (the staff-attestation fallback proves distinct accounts, not distinct people).
+- **Status 2026-12-05:** D-16 and D-19 answered; the D-00 architecture package conditionally approved; R-22 accepted for the pilot; **R-23 not accepted — open**. Under the rule as it then stood, D-00 was not complete and Phase 0 could not start.
+- **Rule changed 2026-12-05 (owner):** acceptance of R-23 is no longer a condition of D-00 or gate G0. R-23 stays **open and not accepted**; it is a condition of gate G5 — the pilot does not launch while R-23 is open, and launches only after the D-38 requirements are implemented and exercised in the dry run and the owner's explicit decision on the residual risk is recorded (`phases/PHASE_06.md` 5d, `RISK_REGISTER.md` R-23). D-00 was then approved (*Answered decisions*). G0 is not recorded as complete until the owner verifies its conditions separately (`PROJECT_STATUS.md`).
+- **Not blocking D-00, but blocking a later gate:** D-34 (…), D-35 (…), D-36 and D-37 (before Phase 4 acceptance), D-38 (before Phase 4 acceptance) and R-23 (gate G5), D-29/D-31 values (before go-live), …
 
 ## Answered decisions
@@ -72,6 +72,7 @@
 | **D-03** | Storefront rendering (ADR-009) | … | 2026-12-04 |
+| **D-00** | Overall architecture and roadmap | **Approved (owner, 2026-12-05):** modular monolith, Express, PostgreSQL, Drizzle, Firebase Auth, the phase 0–6 roadmap, Phase 7 kept blocked. First approved conditionally the same day (condition: R-23); that condition was then moved to gate G5 ("What blocks D-00"). The approval covers the architecture and the phase 0–6 roadmap only — it is **not** approval of production readiness, legal compliance, Firebase reachability from Syria (EXT-AUTH-01) or going live. R-22 accepted for the pilot; **R-23 not accepted and open — it blocks the pilot launch (G5, D-38)**. All other open decisions and every **[VERIFY]** item stay open. G0 is recorded as complete only by a separate owner decision | 2026-12-05 |
 | **D-16** | Development environment | … | 2026-12-05 |

diff --git a/docs/PROJECT_STATUS.md b/docs/PROJECT_STATUS.md
@@ -6,8 +6,8 @@
-| Overall stage | **Planning — D-00 architecture package conditionally approved (2026-12-05); D-00 not complete.** R-23 is not accepted and stays open; while it is open, Phase 0 does not start (`OPEN_QUESTIONS.md` D-00). The documentation revisions are not approval of Phase 0, and passing document checks does not mean production readiness. |
-| Application code | None. Implementation is blocked until D-00 is complete (R-23 open). |
+| Overall stage | **Planning — D-00 approved (2026-12-05; architecture and phase 0–6 roadmap only); G0 not yet recorded as complete; Phase 0 not started.** R-23 is not accepted and stays open; it blocks the pilot launch (G5), no longer Phase 0. D-00 is not approval of production readiness, legal compliance, Firebase reachability or going live, and passing document checks does not mean production readiness. |
+| Application code | None. Implementation is blocked until G0 is recorded as complete by the owner and the Phase 0 prerequisites are met, including a code-hosting account (EXT-INFRA-06, provider not chosen; `phases/PHASE_00.md`). |
@@ -16,12 +16,12 @@
-| G0 — Architecture & roadmap approval (this document set) | Any code (Phase 0) | **Not complete** (2026-12-05): architecture package conditionally approved; D-16 and D-19 answered; R-22 accepted for the pilot; R-23 open — Phase 0 does not start while it is open |
+| G0 — Architecture & roadmap approval (this document set) | Any code (Phase 0) | **Not complete** (2026-12-05) — owner verification pending. Conditions as documented (`OPEN_QUESTIONS.md`, "What blocks D-00"): D-00 approved; D-16 and D-19 answered; R-22 accepted for the pilot. R-23 is no longer a G0 condition (open; gate G5). G0 is recorded as complete only by a separate owner decision |
 | G1 — … | Pending |
 | G2 — Pilot geography + courier model verified (…); D-28, D-29 defaults approved | Phase 4 start | Pending |
 | G3 — … | Pending |
 | G4 — … | Pending |
-| G5 — Pilot launch readiness checklist (`phases/PHASE_06.md`), incl. owner-approved thresholds D-22…D-29 and staffed maker-checker roles | Public pilot | Pending |
+| G5 — Pilot launch readiness checklist (`phases/PHASE_06.md`), incl. owner-approved thresholds D-22…D-29 and staffed maker-checker roles; (2026-12-05) R-23 gate: D-38 requirements implemented and exercised in the dry run and the owner's explicit decision on the R-23 residual risk recorded — no pilot launch while R-23 is open (acceptance 5d) | Public pilot | Pending |
@@ -77,11 +77,12 @@
 | 2026-12-05 | **Owner decisions:** D-00 architecture package conditionally approved … | … |
+| 2026-12-05 | **Owner decisions (gate change):** acceptance of R-23 removed from the conditions of D-00 and G0 and made a condition of gate G5 — R-23 stays open and not accepted; the pilot does not launch while it is open. D-00 approved — architecture and phase 0–6 roadmap only; not production readiness, legal compliance, Firebase reachability or going live. G0 **not** recorded as complete (the owner verifies its conditions separately); Phase 0 not started. D-38 (R-23 design requirements DR-1…DR-4) added, needed before Phase 4 acceptance. README status updated. | `OPEN_QUESTIONS.md` D-00, D-38; `RISK_REGISTER.md` R-23; `phases/PHASE_04.md`; `phases/PHASE_06.md` 5d; `README.md` |
 
 ## Known blockers
 1. …
-2. Owner decisions pending — see `OPEN_QUESTIONS.md`. **D-00 is not complete:** its architecture package is conditionally approved (2026-12-05), but R-23 is not accepted and stays open, so Phase 0 does not start. What blocks D-00 itself is listed in `OPEN_QUESTIONS.md` ("What blocks D-00").
-3. … (v0.4.2) D-37 added; none of D-34…D-37 blocks D-00.
+2. Owner decisions pending — see `OPEN_QUESTIONS.md`. **D-00 is approved** (2026-12-05; architecture and phase 0–6 roadmap only). **G0 is not recorded as complete** (separate owner verification), and Phase 0 also needs a code-hosting account (EXT-INFRA-06; provider not chosen). R-23 is not accepted, stays open and blocks the pilot launch (G5). What blocked D-00 is listed in `OPEN_QUESTIONS.md` ("What blocks D-00").
+3. … (v0.4.2) D-37 added; none of D-34…D-37 blocks D-00. (2026-12-05) D-38 added; it blocks Phase 4 acceptance and, through R-23, gate G5.

diff --git a/docs/README.md b/docs/README.md
@@ -2,7 +2,7 @@
-> **Status:** PROPOSED — awaiting project-owner approval (**D-00 pending**). No application code may be written until the architecture and roadmap are approved (see `PROJECT_STATUS.md`). The v0.2–v0.4.2 changes are documentation revisions only; none starts Phase 0, and none means production readiness.
+> **Status:** architecture and phase 0–6 roadmap **approved by the project owner (D-00, 2026-12-05)**. This is not approval of production readiness, legal compliance or going live. No application code may be written until gate G0 is recorded as complete and the Phase 0 prerequisites are met (see `PROJECT_STATUS.md`); Phase 0 has not started. Residual risk R-23 is open and blocks the pilot launch (G5). The v0.2–v0.4.2 changes are documentation revisions only; none starts Phase 0, and none means production readiness.

diff --git a/docs/RISK_REGISTER.md b/docs/RISK_REGISTER.md
@@ -1,6 +1,6 @@
-> Status: … · 2026-12-05: R-22 accepted by the owner for the pilot (not closed); R-23 not accepted by the owner (D-00)
+> Status: … · 2026-12-05: R-22 accepted by the owner for the pilot (not closed); R-23 not accepted by the owner (D-00); R-23 moved from G0 to gate G5 (still open)
@@ -26,6 +26,6 @@
-| **R-23** | … **(2026-12-05) Not accepted by the owner — open.** Risk-reduction options are to be presented before the pilot. While R-23 is open, D-00 is not complete and Phase 0 does not start (`OPEN_QUESTIONS.md` D-00) | Owner | Re-call discrepancies; share above limit |
+| **R-23** | … **(2026-12-05) Not accepted by the owner — open.** Risk-reduction options are to be presented before the pilot. (Owner, later on 2026-12-05) R-23 is no longer a condition of D-00 or G0; it is a condition of gate G5: **while R-23 is open, the pilot does not launch**. The pilot launches only after the D-38 requirements (DR-1…DR-4) are implemented and exercised in the dry run and the owner's explicit decision on the residual risk is recorded here (`OPEN_QUESTIONS.md` D-38; `phases/PHASE_06.md` 5d) | Owner | Re-call discrepancies; share above limit; gate G5 |

diff --git a/docs/phases/PHASE_04.md b/docs/phases/PHASE_04.md
@@ -72,10 +72,11 @@
 - [ ] Accountant pre-review of T1/T2 started (gate G4 prep)
+- [ ] (2026-12-05) D-38 (R-23 design requirements DR-1…DR-4) answered by the owner
 - [ ] `PROJECT_STATUS.md` updated
@@
-- (v0.3) Collusion of keyer, attesting supervisors and courier through the fallback (R-23).
+- (v0.3) Collusion of keyer, attesting supervisors and courier through the fallback (R-23). (2026-12-05) Its design requirements D-38 (DR-1…DR-4) must be answered before Phase 4 acceptance; R-23 itself is decided at gate G5 (`phases/PHASE_06.md` 5d).

diff --git a/docs/phases/PHASE_06.md b/docs/phases/PHASE_06.md
@@ -24,7 +24,7 @@
-| P6-04 | Fraud rules v2 + ops review queue; random delivery confirmation sampling | `platform`, `apps/admin` |
+| P6-04 | Fraud rules v2 + ops review queue; random delivery confirmation sampling (re-call record and sample selection as decided in D-38 DR-1) | `platform`, `apps/admin` |
@@ -62,6 +62,7 @@
 5c. (v0.2) The dry run includes …
+5d. (2026-12-05) **R-23 gate:** the D-38 requirements (DR-1…DR-4, `OPEN_QUESTIONS.md`) are implemented and exercised in the dry run — sampled re-calls recorded as decided in DR-1, at least one re-call discrepancy handled as decided in D-38, an unreachable-customer case handled under the DR-2 rule, the DR-3 effect on seller release, and re-calls made only by the people and roles decided in DR-4 — and the owner's explicit decision on the R-23 residual risk is recorded in `RISK_REGISTER.md`. **While R-23 is open, the pilot does not launch.**
 6. Legal pages published; seller agreement accepted by pilot sellers.
@@ -69,6 +70,7 @@
 - [ ] Staff accounts with MFA; roles reviewed; no shared accounts
+- [ ] R-23 gate (acceptance 5d): D-38 cases passed in the dry run; the owner's explicit R-23 decision recorded in `RISK_REGISTER.md`; R-23 not open
```

Not: Uzun satırların değişmeyen kısımlarını "…" ile kısalttım; eklenen ve değişen metnin tamamı yukarıda. Kısaltılmamış, eksiksiz diff scratchpad'deki dosyada.

## 4. Kontroller

Kontroller depoda değil, deponun atılabilir bir kopyasında çalıştırıldı.
- `git diff --check`: temiz.
- `verify_v042.py`: 148 kontrolün hepsi geçti. Bu bir doküman/model kontrolüdür, veritabanı testi değildir.
- Altı `archive/docs-v*` klasörünün SHA256SUMS dosyaları: hepsi geçti.
- D-36, D-37 ve R-22 satırları HEAD ile birebir aynı. Değiştirilen tablolarda sütun sayısı tutarlı.
- Eklenen satırlarda "R-23 accepted/closed", "Phase 0 started" veya "G0 complete" iddiası yok. G0 yalnızca koşul olarak geçiyor ("recorded as complete only by a separate owner decision").
- Taslağı hazırlarken bir düzeltme yaptım: 5d'de "discrepancy that opens an incident" yazıyordu. Bu, DR-1 kararını önceden vermek olurdu. "handled as decided in D-38" olarak değiştirdim.

## 5. Dikkatinize sunulan noktalar

Bu noktalarda bir şey değiştirmedim; karar sizde.
- **"R-23 not open" ifadesi:** 5d checklist maddesindeki bu ifade, "pilot için R-23 hakkında açık kararınız kaydedilmiş olmalı" anlamına geliyor (K4). Kararın içeriğini önceden belirlemiyor.
- **"Subject to D-00" ifadeleri:** D-03 ve D-10 satırlarında "Formal effect subject to D-00" yazıyor. README ADR tablosunda ve ADR-009, 013, 014, 015'te de "Proposed / subject to D-00" ifadeleri var. D-00 onaylandığı için bunlar artık eskimiş görünebilir. Talimat gereği dokunmadım; ayrı bir karar konusu.
• PHASE_00 3. satır: "Blocked by gate G0 (plan approval, D-00)" yazıyor. G0 tamamlanmadığı için hâlâ doğru. İsterseniz ileride "(D-00 approved; G0 not complete)" olarak netleştirilebilir.
• README 4. satır: "Date: 2026-12-04" olarak kaldı.

6. K6 — Kod barındırma sağlayıcıları karşılaştırması

Bu bilgiler web araştırmasına dayanıyor; hiçbiri doğrulanmış sayılmamalı. Tamamı [VERIFY]. Hukuki değerlendirme bir hukukçunun incelemesine ihtiyaç duyar (G3).

Sağlayıcı
GitHub
Suriye'den erişim
GitHub, Suriye'de özel ve ücretli özelliklerin yeniden geniş ölçüde açıldığını duyurdu. Duyurunun tarihi kaynaklarda farklı görünüyor (Eylül 2025 / Şubat 2026). Bazı hesaplarda kısıtlama sürüyor; çözüm "Trade controls" kategorisinde destek talebi açmak.
Teknik uyum
D-19'da zaten GitHub Actions kabul edildi; en uyumlu seçenek.
Ücret
Özel repo ücretsiz planda var. Actions dakikaları sınırlı; aşım ücretli olabilir.
Değerlendirme
En güçlü aday. Hesap durumu ve ödeme yöntemi doğrulanmalı.
GitLab.com
El kitabında Suriye'ye hizmetin hâlâ engellendiği yazıyor (tarih [VERIFY]). Kullanıcılar erişimin açılmasını talep ediyor.
CI/CD var, ama D-19'daki GitHub Actions'ın yeniden değerlendirilmesi gerekir.
Ücretsiz plan var.
Şu an uygun görünmüyor.
Bitbucket (Atlassian)
Atlassian'ın tarihsiz bir destek cevabı Suriye'ye erişimin mümkün olmadığını söylüyor. Eylül 2025'teki bir kullanıcı sorusu cevapsız. Resmî bir değişiklik bulamadım.
Pipelines var; D-19 ile uyumsuz.
Ücretsiz plan var.
Şu an uygun görünmüyor; resmî politika doğrulanmalı.
Codeberg
Bir yaptırım maddesi bulamadım ([VERIFY]).
Forgejo tabanlı, FOSS odaklı. 2026 kuralları, çoğunlukla üretken yapay zekâ araçlarıyla (Claude dahil) yazılmış projeleri yasaklıyor.
Bağış temelli.
D-16 = (a), yani yapay zekâ asistanıyla geliştirme, bu kuralla çelişiyor. Özel/ticari proje uygunluğu da şüpheli. Uygun değil.
Kendi sunucunda Forgejo/Gitea
Sunucu sağlayıcısına bağlı.
Tam kontrol sağlar; bakım yükü var.
Sunucu gerekir: ücretli altyapı, G3 ve ayrı onay.
Şu an kapsam dışı; G3'ten sonra seçenek olabilir.

Ortak hukuki arka plan:

• Bildirilene göre EO 14312, 30 Haziran 2025'te Suriye yaptırım programını kaldırdı.
• BIS kuralı Suriye ihracat kontrollerini değiştirdi.
• Ancak yazılım ve bulut hizmetlerine ilişkin ihracat kısıtlamaları ve listeye dayalı yaptırımlar sürebilir.
• Bunlar OFAC ve BIS kaynaklarından doğrulanmalı.

Öneri (karar değil): GitHub, D-19 ile uyumlu tek aday. Hesap açmadan önce şunlar doğrulanmalı:

• (1) Hesabın trade-controls durumu.
• (2) Özel repo ve Actions'ın Suriye'den kullanılabilirliği.
• (3) Ücretsiz planın sınırları.
• (4) Bir hukukçu görüşü (G3).

Onayınız olmadan hesap açılmayacak, ücretli hizmet başlatılmayacak, push yapılmayacak.

Kaynaklar:

• GitHub blog — Syria
• GitHub and trade controls
• github/transparency PR #40
• GitHub community #183674
• GitHub community #164060
• GitLab trade compliance
• GitLab handbook commit
• GitLab forum — Syria
• Atlassian community — Syria
• Atlassian — older restriction reply
• Goodwin — Syria sanctions
• BIS Syria export controls
• Codeberg FAQ
• Codeberg — Wikipedia
• It's FOSS — Codeberg AI ban
• LWN

7. Git durumu

Öğe
Değer
Branch
docs/v0.4.2-model-review
HEAD
ca4fb68e26c59152457e0c2e362380996098c48c
Çalışma ağacı
Temiz
Remote
Yok
Tag'ler
Değişmedi

Taslağı uygulamak için açık onayınızı bekliyorum. Commit ve push için ayrıca onay gerekecek.
