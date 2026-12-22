# M3 Hazırlık — `docs/` Aday Dosyalarının İncelemesi (65 dosya)

> Tarih: 2026-12-22 · Hazırlayan: kodlama asistanı (insan incelemesi değildir)
> Kaynak: `docs/reports/M3_TRANSFER_MANIFEST.tsv` (SHA-256 `5cbe52e1…`), "ADAY" durumundaki `docs/` satırları: 65 dosya. İnceleme başında 65/65 dosyanın hash'i manifestle aynıydı.
> **Yalnız inceleme.** Hiçbir dosya taşınmadı, silinmedi, düzenlenmedi; aktarım, commit, push yok. Bu rapor istenen tek yeni dosyadır; manifest bu dosyayı içermez (aktarımdan önce yeniden üretilmesi gerekir).
> Kategoriler: **AKTARILMALI** (güncel ve gerekli) · **AKTARILMAMALI** (eski, gereksiz, geçici) · **KARAR GEREKLİ** (çakışma, belirsizlik veya insan kararı). 🔒 = D-39 kilitli dosya (içerik değişmez; kaynak ve hedef SHA-256 birebir aynı olmalı).
> Yöntem: her dosyanın başlık/durum satırları ve ilgili bölümleri okundu; dosyalar arası referanslar (belge adları, `ADR-0nn`, yol referansları) ve koddan belgelere referanslar betikle sayıldı; daha önceki çelişki raporları (`M2_1_DOC_CONFLICTS.md` v2, `M3_PREP_BLOCKERS.md` v3) ile karşılaştırıldı. Eski tarih tek başına "gereksiz" gerekçesi sayılmadı.

## 1. Gruplar

| Grup | Dosya | Açıklama |
|---|---|---|
| Teknik dokümantasyon (çekirdek belge seti v0.1–v0.4.2) | 28 | `docs/*.md` — gereksinim, mimari, alan belgeleri, durum ve karar kayıtları; 6'sı 🔒 |
| Mimari karar kayıtları (ADR) | 15 | `docs/decisions/ADR_001…015` |
| Faz planları | 8 | `docs/phases/PHASE_00…07` |
| Milestone raporları — eski (tamamlanmış milestone'lar) | 6 | M0, M0.6, M1.0, M1 planı, M1, M2 |
| Raporlar — güncel / açık işler | 8 | M2.1 çelişkiler, performans önerisi, M3 hazırlık, G0 önerisi, E-03, E-06, manifest incelemesi, `.claude/` sınıflandırması |
| **Toplam** | **65** | |

"Karar kaydı" niteliği taşıyanlar: `OPEN_QUESTIONS.md` (🔒, kararların resmi kaydı), 15 ADR, `reports/M1_0_DECISIONS.md`, ve raporlardaki "Sahip kararları" bölümleri (M2 §15, M3_PREP v3).

## 2. Dosya dosya inceleme

Ref. = diğer belgelerden gelen referans sayısı / koddan gelen referans sayısı.

### 2.1 Teknik dokümantasyon (28)

| # | Dosya | Sürüm / durum | Amaç | Ref. | Kategori | Gerekçe ve notlar |
|---|---|---|---|---|---|---|
| 1 | `ADMIN_OPERATIONS.md` | PROPOSED v0.4.2 | Admin paneli ve operasyon runbook'ları | 3/0 | AKTARILMALI | Admin özellikleri (M5+) için hedef tanım; güncel |
| 2 | `API_CONTRACTS.md` | PROPOSED v0.4.2 + 2026-12-10 sahip kararları | API biçimi, hata kodları, başlıklar | 5/19 | AKTARILMALI | API kodu doğrudan atıf yapıyor (CORS başlık listesi §1) |
| 3 | `ARCHITECTURE.md` | PROPOSED v0.2 + M2.4 notu | Mimari, modül sınırları | 10/7 | AKTARILMALI | Ön yüz yığınında i18next geçiyor — sahip 2026-12-22'de "şimdilik eklenmez" dedi; not eklenmesi bekliyor (C-4) |
| 4 | 🔒 `AUTH_AND_ACCESS_CONTROL.md` | PROPOSED v0.4 | Kimlik, roller, iki kişi kuralları | 18/0 | AKTARILMALI 🔒 | Faz 1 için temel; iki kişilik kurallar D-39'la korunuyor |
| 5 | `CATALOG_AND_INVENTORY.md` | PROPOSED v0.1 | Katalog, varyant, stok | 4/1 | AKTARILMALI | Normalleştirme yeri `packages/i18n/normalize.ts` olarak yazılı; gerçek dosya `packages/i18n/src/search.ts` (küçük yol farkı) |
| 6 | `COD_LIFECYCLE.md` | PROPOSED v0.4.2 (model-review) | Kapıda ödeme yaşam döngüsü | 14/0 | AKTARILMALI | Git etiketine (`docs-v0.4.2-model-review`) atıf; etiket hedef depoya gitmez (§6 Ç-9) |
| 7 | `COST_SHEET.md` | PARTIAL, 2026-12-22 | D-08 maliyet tablosu yapısı | 1/0 | AKTARILMALI | Fiyatsız yapı; sahip "mevcut haliyle korunsun" dedi |
| 8 | `CURRENCY.md` | PROPOSED v0.4.1 + 2026-12-10 kararları | Para birimi sürümleri | 13/15 | AKTARILMALI | `packages/money` ve vitrin kodu atıf yapıyor |
| 9 | `DATABASE_DESIGN.md` | PROPOSED v0.4.2 (model-review) | Veritabanı tasarımı | 20/12 | AKTARILMALI | M3'ün ana girdisi; `archive/docs-v0.1` ve git etiketine atıf (§6 Ç-8, Ç-9) |
| 10 | 🔒 `DEPLOYMENT.md` | PROPOSED v0.3 | Dağıtım, yedek, felaket kurtarma | 8/0 | AKTARILMALI 🔒 | Barındırma (D-08) açık; içerik geçerli |
| 11 | `DESIGN_SYSTEM.md` | PROPOSED v0.1 + M2.3 notu | Tasarım tokenları | 4/4 | AKTARILMALI | `packages/ui` ile uyumlu |
| 12 | `DEVELOPMENT_GUIDE.md` | PROPOSED v0.1 | Geliştirme kuralları, yapay zekâ kullanımı | 8/1 | **KARAR GEREKLİ** | C-5: "PROPOSED v0.1" ama fiilen uygulanıyor; "CI green + review → merge" ve görev "done" tanımı CI olmadan karşılanamıyor; ücretsiz planda dal koruması yok → süreç kuralı önerisi bekliyor. Aktarımı engellemez; içeriğin geçerliliği sahip kararı |
| 13 | 🔒 `EXTERNAL_DEPENDENCIES.md` | living | Dış bağımlılık doğrulama kaydı | 9/0 | AKTARILMALI 🔒 | EXT-INFRA-06'da GitHub seçimi (2026-12-22) işlenmedi — G0 önerisinde |
| 14 | `FINANCIAL_SYSTEM.md` | PROPOSED v0.4 | Defter, komisyon, ödeme | 12/5 | AKTARILMALI | G4 (muhasebeci incelemesi) öncesi hedef tasarım |
| 15 | `I18N_RTL_GUIDE.md` | PROPOSED v0.3 + kapsam ve M2.2 notları | Yerelleştirme, RTL | 7/16 | AKTARILMALI | i18next hedef metni duruyor (C-4 notu bekliyor); kapsam notu güncel |
| 16 | `LOGISTICS_SYSTEM.md` | PROPOSED v0.4.2 (model-review) | Teslimat, kurye, R1/R2 | 17/1 | AKTARILMALI | Git etiketine atıf (Ç-9) |
| 17 | `MASTER_PLAN.md` | PROPOSED v0.4 | Ürün vizyonu, fazlar, kapılar | 6/0 | AKTARILMALI | "Turkish and English are supported" hedef cümlesi bugünkü Arapça-tek kapsamla çelişiyor (C-2); `phases/PHASE_0X.md` bir yer tutucu, kırık bağlantı değil |
| 18 | 🔒 `OPEN_QUESTIONS.md` | living | Sahip kararları ve açık sorular | 14/0 | AKTARILMALI 🔒 | Karar kaydının resmi yeri; G0 cümlesi güncellenmedi (G0 önerisi); D-15 açık listede (C-1) |
| 19 | `ORDER_MANAGEMENT.md` | PROPOSED v0.3 | Sepet, ödeme adımı, sipariş | 2/3 | AKTARILMALI | Güncel hedef |
| 20 | `PAYMENT_INTEGRATION.md` | PROPOSED v0.1 | COD önce, Sham Cash mimarisi | 3/0 | **KARAR GEREKLİ** | C-1: "[DECISION D-15] confirms Option A" kararlaştırılmış gibi okunuyor; `OPEN_QUESTIONS.md` ve `PROJECT_STATUS.md`'de D-15 açık. Aktarımı engellemez; okuyanı yanıltabilir |
| 21 | `PRODUCT_REQUIREMENTS.md` | PROPOSED v0.4.2 | Gereksinimler, iş kuralları | 2/1 | AKTARILMALI | FR-C-10 "ar/en/tr dil değiştirme" hedef; bugünkü kapsamla çelişiyor (C-2) |
| 22 | 🔒 `PROJECT_STATUS.md` | 2026-12-07 | Durum, kapılar, faz takibi, değişiklik günlüğü | 18/0 | **KARAR GEREKLİ** 🔒 | Aktarım kararı var (içerik aynen, 2026-12-11), ancak içerik gerçekle çelişiyor: "Application code: None", "Phase 0 not started", "provider not chosen" (C-3); `archive/docs-v0.x/` (şimdilik hariç) ve git etiketlerine atıf → hedefte bağlantılar karşılıksız kalır. Karar: olduğu gibi mi aktarılsın, yoksa önce kilitli belge güncellemesi (G0 önerisi, ayrı açık onay) mi yapılsın |
| 23 | `README.md` (docs) | v0.4.2, 2026-12-04 | Belge setinin girişi, dizin | 10/0 | **KARAR GEREKLİ** | "No application code may be written until G0…" (C-3) bugünkü depoyla çelişiyor; `archive/docs-v0.1…v0.4.1` ve git etiketlerine atıf → `archive/` hariç tutulursa bağlantılar karşılıksız; depoya giren ilk belgelerden biri olduğu için yanıltıcılığı yüksek |
| 24 | 🔒 `RISK_REGISTER.md` | living | Risk kaydı | 7/0 | AKTARILMALI 🔒 | R-22 kabul, R-23 açık kaydı burada |
| 25 | `SECURITY.md` | PROPOSED v0.4 | Güvenlik, gizlilik, dolandırıcılık | 5/2 | AKTARILMALI | E-06 incelemesinin dayanağı |
| 26 | `SELLER_MANAGEMENT.md` | PROPOSED v0.1 | Satıcı yönetimi | 1/0 | AKTARILMALI | Faz 1 hedefi; az referanslı ama tek kaynak |
| 27 | `STOREFRONT.md` | PROPOSED v0.4 + kapsam/M1/M2 notları | Vitrin | 19/40 | AKTARILMALI | Koddan en çok atıf alan belge; dışarıda kalması 40 kod yorumunu karşılıksız bırakır |
| 28 | `TESTING_STRATEGY.md` | PROPOSED v0.4.2 + M2.5 notu | Test stratejisi, CI | 18/4 | AKTARILMALI | §5 "Branch protection: main requires a green CI and a review" ücretsiz özel depoda zorlanamıyor; süreç kuralı önerisi bekliyor |

### 2.2 ADR'ler (15)

| # | Dosya | Durum satırı | Ref. | Kategori | Gerekçe ve notlar |
|---|---|---|---|---|---|
| 29 | `ADR_001_MODULAR_MONOLITH.md` | "Proposed (awaiting G0)" | 3/0 | AKTARILMALI | D-00 (2026-12-05) mimariyi onayladı; ADR durum satırları güncellenmedi (Ç-6) |
| 30 | `ADR_002_BACKEND.md` | Proposed | 2/0 | AKTARILMALI | Express; kod uyumlu |
| 31 | `ADR_003_DATABASE.md` | Proposed | 2/0 | AKTARILMALI | PostgreSQL; M3 girdisi |
| 32 | `ADR_004_AUTHENTICATION.md` | Proposed | 4/0 | AKTARILMALI | Firebase; R-01 (Suriye erişimi) doğrulanmadı |
| 33 | `ADR_005_MONEY_AND_CURRENCY.md` | Proposed, v0.2–v0.4 revizyonları | 14/0 | AKTARILMALI | `packages/money` bununla uyumlu |
| 34 | `ADR_006_LEDGER.md` | Proposed, v0.2 | 9/0 | AKTARILMALI | M3 rol modeli (`app_runtime`) buradan |
| 35 | `ADR_007_ORDER_ARCHITECTURE.md` | Proposed | 4/0 | AKTARILMALI | |
| 36 | `ADR_008_PAYMENT.md` | Proposed | 2/0 | AKTARILMALI | D-15 ile ilişkili (C-1) |
| 37 | `ADR_009_STOREFRONT_RENDERING.md` | Yön sahip tarafından kabul (v0.2) | 15/0 | AKTARILMALI | SSR; P0-20 taslak v3 kabul edilmedi |
| 38 | `ADR_010_BACKGROUND_JOBS.md` | Proposed | 2/0 | AKTARILMALI | |
| 39 | `ADR_011_SEARCH.md` | Proposed | 3/0 | AKTARILMALI | |
| 40 | `ADR_012_FILE_STORAGE.md` | Proposed | 2/0 | AKTARILMALI | |
| 41 | `ADR_013_APPROVAL_INTEGRITY.md` | Proposed, v0.2–v0.4 | 21/0 | AKTARILMALI | M3 `forbid_mutation()` ve değişmezlik dayanağı |
| 42 | `ADR_014_SETTLEMENT_AND_TREASURY.md` | Proposed (sahip b seçeneği) | 14/0 | AKTARILMALI | |
| 43 | `ADR_015_PILOT_COURIER_OPERATIONS.md` | Proposed (sahip kabulü, v0.4.x) | 24/0 | AKTARILMALI | En çok atıf alan ADR |

ADR'lerin hiçbiri dışarıda bırakılmamalı: 15 ADR'nin tamamı başka belgelerden atıf alıyor (toplam 121 referans); tek bir ADR'nin eksikliği alan belgelerindeki "ADR-0nn" atıflarını karşılıksız bırakır.

### 2.3 Faz planları (8)

| # | Dosya | Durum satırı | Ref. | Kategori | Gerekçe ve notlar |
|---|---|---|---|---|---|
| 44 | `PHASE_00.md` | "NOT STARTED · Blocked by gate G0" | 9/18 | **KARAR GEREKLİ** | Gerçekte P0-01, -03, -08, -09, -10 (kısmen), -11 (kısmen), -13 yapılmış (C-3); kabul kriteri 4 (dil değiştirme) Arapça-tek kapsamla karşılanamaz (C-2); P0-10 "i18next+ICU" sahip kararıyla ertelendi (C-4); CI'ın başlangıç mı çıkış mı engeli olduğu bu dosyaya dayanıyor. M3'ün doğrudan dayanağı; durum ve kriter düzeltmeleri sahip kararı. Kod 18 yerde atıf yapıyor → mutlaka aktarılmalı |
| 45 | `PHASE_01.md` | NOT STARTED | 0/0 | AKTARILMALI | Doğrudan dosya referansı yok, ama `MASTER_PLAN.md` faz listesi ve `PHASE_0X` deseniyle bağlı; Faz 1 planı başka yerde yok |
| 46 | `PHASE_02.md` | NOT STARTED; ön koşul P0-20 kabulü | 1/1 | AKTARILMALI | P0-20 taslak v3 ile tutarlı |
| 47 | `PHASE_03.md` | NOT STARTED; G1 | 0/0 | AKTARILMALI | #45 ile aynı gerekçe |
| 48 | `PHASE_04.md` | NOT STARTED; G2 | 1/0 | AKTARILMALI | |
| 49 | `PHASE_05.md` | NOT STARTED; G4 | 1/0 | AKTARILMALI | |
| 50 | `PHASE_06.md` | NOT STARTED; G3, G5 | 5/0 | AKTARILMALI | Git etiketine atıf (Ç-9) |
| 51 | `PHASE_07.md` | BLOCKED (G6) | 1/0 | AKTARILMALI | Sham Cash; dış engel doğru kayıtlı |

### 2.4 Raporlar — eski (tamamlanmış milestone'lar) (6)

| # | Dosya | İçerik | Ref. | Kategori | Gerekçe ve notlar |
|---|---|---|---|---|---|
| 52 | `reports/M0_REPORT.md` | M0: başlangıç durumu, teknik borç TB-01…TB-20, organizasyon standardı, engeller E-01…E-23, yol haritası özeti | 1/0 | AKTARILMALI | Teknik borç ve engel numaralarının tek kaynağı (diğer raporlar TB-/E- numaralarıyla atıf yapıyor). Önerilen ama oluşturulmamış belgelere (`docs/dev/*`, `TECH_DEBT.md`, `CURRENT_STATE.md`) atıf — öneri olarak, kırık bağlantı değil |
| 53 | `reports/M0_6_BACKUP_PREPARATION.md` | M0.6 yedek arşivi hazırlığı | 0/0 | AKTARILMALI | Yedekleme kararlarının kaydı (TB-01 geçmişi); scratch yollarına ve `mystore`'a atıf — kanıt dosyaları depoda değil |
| 54 | `reports/M1_0_DECISIONS.md` | M1 sahip kararları K1–K6 | 3/1 | AKTARILMALI | Karar kaydı; kod bir yerde atıf yapıyor. Plan tablosu `M1_1…M1_7_REPORT.md` alt raporlarını anıyor; bunlar sahibin çalışma yöntemi değişikliğiyle (tek milestone raporu) hiç oluşturulmadı → karşılıksız bağlantı, anlamı `M1_REPORT.md` karşılıyor |
| 55 | `reports/M1_PLAN.md` | M1 planı | 2/0 | AKTARILMALI | Tarihsel plan; M1 kararlarının bağlamı (M1_0 ve M1_REPORT atıf yapıyor) |
| 56 | `reports/M1_REPORT.md` | M1 tamamlanma raporu + TB-21 + yedek | 3/0 | AKTARILMALI | Kabul edilmiş milestone kaydı |
| 57 | `reports/M2_REPORT.md` | M2 tamamlanma raporu + sahip kararları §15 + yedek §16 | 1/0 | AKTARILMALI | Kabul edilmiş milestone kaydı; açık işler (CI, fiyat, P0-20) burada |

### 2.5 Raporlar — güncel / açık işler (8)

| # | Dosya | İçerik | Ref. | Kategori | Gerekçe ve notlar |
|---|---|---|---|---|---|
| 58 | `reports/M2_1_DOC_CONFLICTS.md` | Belge çelişkileri C-1…C-5 (v2) | 4/1 | AKTARILMALI | Açık kararların kaydı; C-4 karara bağlandı, diğerleri açık |
| 59 | `reports/PERF_HOME_SSR_PROPOSAL.md` | Ana sayfa render incelemesi önerisi | 1/0 | AKTARILMALI | Açık öneri (TB-24); scratch ölçüm dosyalarına atıf — veriler depoda değil |
| 60 | `reports/M3_PREP_BLOCKERS.md` | M3 hazırlık raporu v3 | 5/0 | AKTARILMALI | Güncel engel ve karar listesi; deneme workflow'u metni burada |
| 61 | `reports/G0_DOC_CHANGE_PROPOSAL.md` | G0 belge değişikliği önerisi | 2/0 | AKTARILMALI | Uygulanmamış öneri olarak açıkça işaretli |
| 62 | `reports/E03_DB_REVIEW_CHECKLIST.md` | PostgreSQL inceleme listesi | 2/0 | AKTARILMALI | Boş kontrol listesi; incelemeci için gerekli |
| 63 | `reports/E06_API_REVIEW_PACKAGE.md` | API inceleme paketi | 2/0 | AKTARILMALI | İncelemeci için gerekli |
| 64 | `reports/M3_PREP_MANIFEST_REVIEW.md` | Manifest düzeltmesi, `.claude/` özeti | 1/0 | AKTARILMALI | Aktarım kararlarının kaydı |
| 65 | `reports/CLAUDE_DIR_CLASSIFICATION.tsv` | `.claude/` 175 dosyanın yol + hash + sınıf listesi | 0/0 | **KARAR GEREKLİ** | Aktarılmayan yerel bir klasörün dökümü; sır yok. Karar özeti `M3_PREP_MANIFEST_REVIEW.md` §3'te zaten var. Seçenek: (a) karar dayanağı olarak aktar; (b) yerelde ve yedek arşivlerinde bırak (depoya yerel araç envanteri girmez) |

## 3. Referans kontrolü — dışarıda bırakmanın etkisi

**Dışarıda bırakılırsa başka belgeyi bozan dosyalar (yüksek):** `STOREFRONT.md` (19 belge / 40 kod atfı), `DATABASE_DESIGN.md` (20/12), `API_CONTRACTS.md` (5/19), `PHASE_00.md` (9/18), `I18N_RTL_GUIDE.md` (7/16), `CURRENCY.md` (13/15), bütün ADR'ler (121 atıf), 🔒 `AUTH_AND_ACCESS_CONTROL.md` (18), 🔒 `PROJECT_STATUS.md` (18), 🔒 `OPEN_QUESTIONS.md` (14), `TESTING_STRATEGY.md` (18/4), `M0_REPORT.md` (TB-/E- numaralarının kaynağı).

**Hiçbir dosyadan doğrudan atıf almayanlar:** `PHASE_01.md`, `PHASE_03.md`, `M0_6_BACKUP_PREPARATION.md`, `CLAUDE_DIR_CLASSIFICATION.tsv`. İlk ikisi faz zincirinin parçası (planın tek kaynağı); dışarıda bırakılmaları bağlantı kırmaz ama planı eksik bırakır.

**Aday listede zaten karşılıksız kalan atıflar (dışarıda bırakılan veya hiç olmayan hedefler):**

| Atıf yapan | Hedef | Durum |
|---|---|---|
| 🔒 `PROJECT_STATUS.md`, `README.md`, `DATABASE_DESIGN.md` | `archive/docs-v0.1…v0.4.2/` (+ `ARCHIVE_NOTE.md`) | `archive/` sahip kararıyla şimdilik hariç → hedef depoda yok |
| 🔒 `PROJECT_STATUS.md`, 🔒 `OPEN_QUESTIONS.md`, `README.md`, `COD_LIFECYCLE.md`, `DATABASE_DESIGN.md`, `LOGISTICS_SYSTEM.md`, `TESTING_STRATEGY.md`, `PHASE_06.md`, `M0_6_BACKUP_PREPARATION.md` | Git etiketleri `docs-v0.x`, commit'ler (`48808f3`, `4e87c77`, `810359e`…) | SHA-1 geçmişi aktarılmıyor (sahip kararı) → etiket ve commit kimlikleri hedefte yok; yerel depoda ve yedek arşivlerinde var |
| `M1_0_DECISIONS.md` | `M1_1…M1_7_REPORT.md` | Hiç oluşturulmadı (tek rapor yöntemi) |
| `M0_REPORT.md`, `M2_1_DOC_CONFLICTS.md` | `docs/dev/*`, `TECH_DEBT.md`, `CURRENT_STATE.md` | Önerilen ama oluşturulmamış belgeler (TB-17) |
| Birçok rapor | scratch yolları, `mystore` | Ölçüm/kanıt dosyaları depoda değil |
| `CATALOG_AND_INVENTORY.md` | `packages/i18n/normalize.ts` | Gerçek dosya `src/search.ts` |

## 4. Kategori dağılımı

| Kategori | Sayı | 🔒 dahil |
|---|---|---|
| AKTARILMALI | **59** | 5 (`AUTH_AND_ACCESS_CONTROL`, `DEPLOYMENT`, `EXTERNAL_DEPENDENCIES`, `OPEN_QUESTIONS`, `RISK_REGISTER`) |
| AKTARILMAMALI | **0** | — |
| KARAR GEREKLİ | **6** | 1 (`PROJECT_STATUS`) |
| **Toplam** | **65** | 6 |

AKTARILMAMALI grubunda dosya yok: incelenen 65 dosyanın hiçbiri geçici veya kullanılmayan değil. Eski milestone raporları karar ve teknik borç kayıtlarının kaynağı olduğu için tutulmalı; eski sürümlü çekirdek belgeler (v0.1–v0.3) hâlâ tek kaynak.

## 5. Aktarılması önerilen dosyalar (59)

- **Teknik dokümantasyon (24):** `ADMIN_OPERATIONS.md`, `API_CONTRACTS.md`, `ARCHITECTURE.md`, 🔒 `AUTH_AND_ACCESS_CONTROL.md`, `CATALOG_AND_INVENTORY.md`, `COD_LIFECYCLE.md`, `COST_SHEET.md`, `CURRENCY.md`, `DATABASE_DESIGN.md`, 🔒 `DEPLOYMENT.md`, `DESIGN_SYSTEM.md`, 🔒 `EXTERNAL_DEPENDENCIES.md`, `FINANCIAL_SYSTEM.md`, `I18N_RTL_GUIDE.md`, `LOGISTICS_SYSTEM.md`, `MASTER_PLAN.md`, 🔒 `OPEN_QUESTIONS.md`, `ORDER_MANAGEMENT.md`, `PRODUCT_REQUIREMENTS.md`, 🔒 `RISK_REGISTER.md`, `SECURITY.md`, `SELLER_MANAGEMENT.md`, `STOREFRONT.md`, `TESTING_STRATEGY.md` — (`MASTER_PLAN`, `PRODUCT_REQUIREMENTS`, `ARCHITECTURE`, `I18N_RTL_GUIDE`, `TESTING_STRATEGY` çelişki notlarıyla)
- **ADR (15):** `decisions/ADR_001` … `ADR_015` (hepsi)
- **Faz planları (7):** `phases/PHASE_01` … `PHASE_07`
- **Raporlar (13):** `M0_REPORT`, `M0_6_BACKUP_PREPARATION`, `M1_0_DECISIONS`, `M1_PLAN`, `M1_REPORT`, `M2_REPORT`, `M2_1_DOC_CONFLICTS`, `PERF_HOME_SSR_PROPOSAL`, `M3_PREP_BLOCKERS`, `G0_DOC_CHANGE_PROPOSAL`, `E03_DB_REVIEW_CHECKLIST`, `E06_API_REVIEW_PACKAGE`, `M3_PREP_MANIFEST_REVIEW`

(Sayım: teknik dokümantasyon 24 + ADR 15 + faz 7 + rapor 13 = 59.)

## 6. Aktarılmaması önerilen dosyalar

**Yok (0).** Aktarım dışı bırakılması önerilen bir `docs/` dosyası bulunmadı. (`CLAUDE_DIR_CLASSIFICATION.tsv` için öneri yerine sahip kararı istendi — §7.)

## 7. İnsan kararı gereken dosyalar (6)

| Dosya | Neden | Seçenekler |
|---|---|---|
| 🔒 `PROJECT_STATUS.md` | Durum gerçekle çelişiyor (C-3: "kod yok", "Faz 0 başlamadı", "sağlayıcı seçilmedi"); `archive/` ve git etiketlerine atıf hedefte karşılıksız | (a) içerik aynen aktarılır, çelişki ayrı karar; (b) önce G0 önerisi kapsamında güncellenir (kilitli: ayrı açık onay), sonra aktarılır. Her iki durumda hash kuralı geçerli: aktarılan içerik kaynakla bayt bayt aynı |
| `README.md` (docs) | "G0 kaydedilmeden kod yazılamaz" cümlesi (C-3); `archive/` ve etiket atıfları | (a) olduğu gibi; (b) önce durum cümlesi ve arşiv notu güncellenir (kilitsiz, sahip onayı); (c) `archive/` dahil edilir |
| `phases/PHASE_00.md` | Durum "NOT STARTED/Blocked by G0" gerçekle çelişiyor; kabul 4 kapsamla karşılanamıyor (C-2); i18next ertelendi (C-4); CI başlangıç/çıkış yorumu | (a) olduğu gibi; (b) G0 önerisindeki durum güncellemesi ve "aktif diller" ifadesiyle birlikte (kilitsiz, sahip onayı) |
| `DEVELOPMENT_GUIDE.md` | C-5 (PROPOSED v0.1 ama uygulanıyor); CI'sız "done" tanımı; dal koruması yok | (a) olduğu gibi; (b) süreç kuralı ve geçici "done" notu eklenir (kilitsiz, sahip onayı) |
| `PAYMENT_INTEGRATION.md` | C-1: D-15 kararlaştırılmış gibi | (a) olduğu gibi; (b) satır 68 düzeltilir; (c) D-15 karara bağlanır (kilitli belgeler) |
| `reports/CLAUDE_DIR_CLASSIFICATION.tsv` | Aktarılmayan yerel klasörün dökümü | (a) karar dayanağı olarak aktar; (b) yerelde bırak |

Bu altı dosyanın hiçbiri aktarımı teknik olarak engellemiyor; karar, içeriği bugünkü haliyle mi yoksa düzeltildikten sonra mı taşımak istendiği ve hedef depoda yanıltıcı ilk izlenim bırakılıp bırakılmayacağıyla ilgili.

## 8. D-39 bütünlük durumu

| Dosya | SHA-256 (kaynak, 2026-12-22) | Kayıtlı değer | Manifest | Kategori |
|---|---|---|---|---|
| 🔒 `docs/AUTH_AND_ACCESS_CONTROL.md` | `87ee82d3479cc1021d5697627b15f1f6a9634ace7e59cf74b396b96f92741147` | aynı | aynı | AKTARILMALI |
| 🔒 `docs/DEPLOYMENT.md` | `531499fbf71e1ee4d160aea1b1c3a909e629fcd429141b2a78539eca1c92dbea` | aynı | aynı | AKTARILMALI |
| 🔒 `docs/EXTERNAL_DEPENDENCIES.md` | `fc41f78733b842b19177a3e707bee3f2762e4f6f63d630733ecb84298697a4eb` | aynı | aynı | AKTARILMALI |
| 🔒 `docs/OPEN_QUESTIONS.md` | `25951d46cf4154e24192771095da419f6a7bfa55963d0c7920406ee9b9f5a0df` | aynı | aynı | AKTARILMALI |
| 🔒 `docs/PROJECT_STATUS.md` | `cb528a435a4835a51f35a7d2e9c3d1340c3e011cde63ebd97486e24a5d7137d4` | aynı | aynı | KARAR GEREKLİ |
| 🔒 `docs/RISK_REGISTER.md` | `227c0c6f7f18397bc67945f7b2bd255942d48df67a4e86415a1b1c77912676fe` | aynı | aynı | AKTARILMALI |

- 6/6 kayıtlı değerlerle ve manifestle aynı; çalışma ağacı farkı kayıtlı yedek farkla bayt bayt aynı.
- Bu dosyaların çalışma ağacı hali Git HEAD'den (`810359e`) farklıdır (onaylı, commit edilmemiş 17 ekleme / 14 silme); aktarılacak olan bu güncel haldir.
- **Kural:** içerik değiştirilmez; hedefte, commit'ten önce ve push'tan sonra yeniden klonlanmış kopyada aynı SHA-256 doğrulanır. `PROJECT_STATUS.md` için seçenek (b) seçilirse önce ayrı açık onayla değişiklik yapılır, yeni hash kaydedilir, aktarım o hash ile doğrulanır.

## 9. Tespit edilen belge çelişkileri

| # | Çelişki | Belgeler | Durum | Kaynak |
|---|---|---|---|---|
| Ç-1 | D-15 kararlaştırılmış gibi okunuyor, aslında açık | `PAYMENT_INTEGRATION.md:68` ↔ 🔒 `OPEN_QUESTIONS.md:22`, 🔒 `PROJECT_STATUS.md` G1 | Açık | M2_1 C-1 |
| Ç-2 | Üç dilli hedef ↔ Arapça-tek kapsam | `PHASE_00.md` (P0-11, P0-12, kabul 4), `PRODUCT_REQUIREMENTS.md` FR-C-10, `MASTER_PLAN.md:10`, `PHASE_02.md` P2-16 ↔ `STOREFRONT.md` §2.1, `I18N_RTL_GUIDE.md` §1.1 | Açık | M2_1 C-2 |
| Ç-3 | "Kod yok / Faz 0 başlamadı / sağlayıcı seçilmedi" ↔ gerçek durum | 🔒 `PROJECT_STATUS.md`, `README.md`, `PHASE_00.md` ↔ depo | Açık (G0 önerisi hazır) | M2_1 C-3 |
| Ç-4 | i18next + ICU hedefi ↔ sahip kararı (şimdilik yok) | `ARCHITECTURE.md:48`, `I18N_RTL_GUIDE.md:26–27`, `PHASE_00.md` P0-10 | Karar verildi; belge notu bekliyor | M2_1 C-4 |
| Ç-5 | Geliştirme rehberi PROPOSED ↔ fiilen uygulanan kurallar | `DEVELOPMENT_GUIDE.md` | Açık | M2_1 C-5 |
| Ç-6 | ADR durumları "Proposed (awaiting G0)" ↔ D-00 onayı (2026-12-05) | 15 ADR ↔ 🔒 `OPEN_QUESTIONS.md` *Answered* D-00 | **Yeni tespit**; ADR'lerin "Accepted" olarak işaretlenip işaretlenmeyeceği sahip kararı (D-00 "yalnız mimari ve yol haritası" diyor) | Bu rapor |
| Ç-7 | CI ve dal koruması kuralları ↔ CI yok, ücretsiz özel depoda dal koruması yok | `TESTING_STRATEGY.md` §5, `DEVELOPMENT_GUIDE.md` §1, §6, `PHASE_00.md` kabul 2 ↔ GitHub ücretsiz plan | Açık; süreç kuralı ve geçici "done" önerisi bekliyor | M3_PREP v3 §3, §7 |
| Ç-8 | `archive/` atıfları ↔ `archive/` şimdilik hariç | 🔒 `PROJECT_STATUS.md`, `README.md`, `DATABASE_DESIGN.md` | **Yeni tespit** (aktarım kararından doğuyor) | Bu rapor |
| Ç-9 | Git etiketi/commit atıfları ↔ SHA-1 geçmişi aktarılmıyor | 9 dosya (§3) | **Yeni tespit**; atıflar yerel depo ve arşivlerde anlamlı, hedef depoda değil | Bu rapor |
| Ç-10 | Normalleştirme dosya adı | `CATALOG_AND_INVENTORY.md:32` (`normalize.ts`) ↔ `packages/i18n/src/search.ts` | Yeni tespit; küçük | Bu rapor |
| Ç-11 | Planlanan alt raporlar oluşturulmadı | `M1_0_DECISIONS.md` (`M1_1…M1_7_REPORT.md`) ↔ tek M1 raporu | Yeni tespit; tarihsel, anlam `M1_REPORT.md`'de | Bu rapor |
| Ç-12 | Yol haritasında G0 hem M3 ön koşulu hem M3 çıkışı | `M0_REPORT.md` yol haritası özeti / M3 tanımı ↔ `PHASE_00.md` ön koşulları | Açık; düzeltme önerisi var | M3_PREP v3 §5, §7 |

## 10. Karar bekleyen konular (bu incelemeden)

1. Altı "KARAR GEREKLİ" dosya için seçenek (§7).
2. Ç-6: ADR durum satırlarının D-00'a göre güncellenip güncellenmeyeceği.
3. Ç-8: `archive/` hariç kalırsa `PROJECT_STATUS.md`/`README.md`/`DATABASE_DESIGN.md` atıfları için not (veya `archive/` dahil edilmesi).
4. Ç-9: hedef depoda eski etiket/commit atıfları için bir açıklama notu (ör. `docs/README.md`'de "eski geçmiş yerel arşivde") — sahip onayı.
5. Ç-10, Ç-11: küçük düzeltmeler (kilitsiz belgeler) — sahip onayıyla, aktarımdan önce veya sonra.
6. Bu rapor (`M3_DOCS_REVIEW.md`) yeni bir aday dosyadır; aktarım onayından önce manifest yeniden üretilmelidir.

Aktarım, commit, push ve M3 başlangıcı için onay yok; hiçbiri yapılmadı.
