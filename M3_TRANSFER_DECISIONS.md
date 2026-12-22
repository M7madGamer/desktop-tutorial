# M3 — Aktarım Kararları (Souq Al-Sham → `M7madGamer/MyStore`)

> Tarih: 2026-12-22 · Hazırlayan: kodlama asistanı (insan incelemesi değildir)
> Kaynak: sahibin `M3_DOCS_REVIEW.md` sonrası kararları (2026-12-22).
> **Durum: KARAR KAYDI — aktarım yapılmadı.** Nihai aktarım onayı yok. Manifest bu kararlarla **yeniden üretilmedi** (sahip talimatı). Kaynak belgeler, D-39 dosyaları, `.claude/`, `archive/` ve eski `mystore` klonu değişmedi; taşıma, silme, commit, push, Git remote yok; M3 başlamadı.

## 1. Sahip kararları (2026-12-22)

### K1 — Altı "KARAR GEREKLİ" dosya

| Dosya | Karar | Aktarım |
|---|---|---|
| 🔒 `docs/PROJECT_STATUS.md` | D-39 kilitli; **hiçbir şekilde değiştirilmez**; çalışma ağacı içeriği ve SHA-256 değeri korunur | Aktarılacak (içerik aynen); bağlam N1–N3 notlarıyla |
| `docs/README.md` | Şimdilik değiştirilmez | Aktarılacak; eski durum ifadelerinin güncel durum anlamına gelmediği ayrı aktarım notunda (N1) |
| `docs/phases/PHASE_00.md` | Şimdilik değiştirilmez; plan ve geçmiş kayıtlar korunur | Aktarılacak; uygulama durumu farkları aktarım notunda (N1, N4–N6) |
| `docs/DEVELOPMENT_GUIDE.md` | Şimdilik değiştirilmez | Aktarılacak; CI ve dal koruması eksikleri notta (N6) |
| `docs/PAYMENT_INTEGRATION.md` | D-15 kendiliğinden değiştirilmez; **D-15 açık kalır**; içerik korunur | Aktarılacak; notta D-15'in açık olduğu belirtilir (N7) |
| `docs/reports/CLAUDE_DIR_CLASSIFICATION.tsv` | **Hedef depoya aktarılmaz**; yerel yedeklerde ve hazırlık kayıtlarında kalır | Aktarılmayacak. Bu, `.claude/` klasörünün aktarılacağı anlamına **gelmez**: `.claude/` tamamen hariç |

### K2 — ADR'ler

- 15 ADR'nin tamamı aktarım adayı olarak korunur.
- D-00 kararı gerekçe gösterilerek hiçbir ADR otomatik olarak "Accepted" yapılmaz; mevcut durum satırları ("Proposed", "Proposed (awaiting G0)" vb.) **değiştirilmez**.
- ADR durumları ileride ayrı bir karar konusudur (`M3_DOCS_REVIEW.md` Ç-6).

### K3 — `archive/` ve Git geçmişi

- `archive/` (309 dosya) **aktarılmaz**.
- Eski SHA-1 Git geçmişi ve etiketleri **aktarılmaz** (2026-12-11 kararı aynen).
- Eski geçmişin yerel yedeklerde korunduğunu açıklayan ayrı bir aktarım notu hazırlanır (N2, N3).
- Eski commit ve etiket referansları yeni depoda mevcutmuş gibi gösterilmez; eski belgelerdeki tarihsel referanslar kaynak dosyalar değiştirilmeden notlandırılır (N3).

### K4 — Küçük belge sorunları

- `docs/CATALOG_AND_INVENTORY.md` içindeki `normalize.ts` referansı değiştirilmez; gerçek dosya yolu aktarım notunda (N8).
- `docs/reports/M1_0_DECISIONS.md` içindeki oluşturulmamış alt rapor referansları korunur; `M1_REPORT.md` ile karşılandığı notta (N9).
- i18next kararı (N4), Arapça-tek aktif dil kapsamı (N5) ve CI eksiklikleri (N6) ayrı notlarda açıkça belirtilir.

### K5 — Sonraki işlem

Dosya aktarımı yok; manifest yeniden üretilmez; nihai aktarım onayı bekleniyor.

## 2. 65 `docs/` dosyasının nihai aktarım durumu

Kaynak: `M3_TRANSFER_MANIFEST.tsv` (manifest dosyasının hash'i `5cbe52e1…`), "ADAY" durumundaki 65 `docs/` satırı. "AKTARILACAK" = bu kararlara göre aktarım listesinde; aktarımın kendisi ayrı nihai onaya bağlı. Not sütunu: K = karar (§1), N = aktarım notu maddesi (§6).

| # | Dosya | Nihai durum | SHA-256 (manifest, ilk 16) | Not |
|---|---|---|---|---|
| 1 | `docs/ADMIN_OPERATIONS.md` | AKTARILACAK (onay bekliyor) | `d58ad5474aca1ed0` | — |
| 2 | `docs/API_CONTRACTS.md` | AKTARILACAK (onay bekliyor) | `e3eee816a606da02` | — |
| 3 | `docs/ARCHITECTURE.md` | AKTARILACAK (onay bekliyor) | `cb00c0bfb5bda106` | N4 |
| 4 | `docs/AUTH_AND_ACCESS_CONTROL.md` 🔒 | AKTARILACAK (onay bekliyor) | `87ee82d3479cc102` | — |
| 5 | `docs/CATALOG_AND_INVENTORY.md` | AKTARILACAK (onay bekliyor) | `f4fcbd800f0d6c4f` | K4 · N8 |
| 6 | `docs/COD_LIFECYCLE.md` | AKTARILACAK (onay bekliyor) | `ced90534eba8aa09` | N3 |
| 7 | `docs/COST_SHEET.md` | AKTARILACAK (onay bekliyor) | `5b027e9df0edfb88` | — |
| 8 | `docs/CURRENCY.md` | AKTARILACAK (onay bekliyor) | `eae48823aa315390` | — |
| 9 | `docs/DATABASE_DESIGN.md` | AKTARILACAK (onay bekliyor) | `227303c7ba7de02f` | N2, N3 |
| 10 | `docs/DEPLOYMENT.md` 🔒 | AKTARILACAK (onay bekliyor) | `531499fbf71e1ee4` | — |
| 11 | `docs/DESIGN_SYSTEM.md` | AKTARILACAK (onay bekliyor) | `3c35f8b1f46d2f4c` | — |
| 12 | `docs/DEVELOPMENT_GUIDE.md` | AKTARILACAK (onay bekliyor) | `3b6700b972fabbcf` | K1 · N6 |
| 13 | `docs/EXTERNAL_DEPENDENCIES.md` 🔒 | AKTARILACAK (onay bekliyor) | `fc41f78733b842b1` | — |
| 14 | `docs/FINANCIAL_SYSTEM.md` | AKTARILACAK (onay bekliyor) | `87721e7aea1f54d9` | — |
| 15 | `docs/I18N_RTL_GUIDE.md` | AKTARILACAK (onay bekliyor) | `069c257fb3df5c1c` | N4, N5 |
| 16 | `docs/LOGISTICS_SYSTEM.md` | AKTARILACAK (onay bekliyor) | `da6b7040e4049e62` | N3 |
| 17 | `docs/MASTER_PLAN.md` | AKTARILACAK (onay bekliyor) | `6bba4908ced9c84e` | N5 |
| 18 | `docs/OPEN_QUESTIONS.md` 🔒 | AKTARILACAK (onay bekliyor) | `25951d46cf4154e2` | N3, N7 |
| 19 | `docs/ORDER_MANAGEMENT.md` | AKTARILACAK (onay bekliyor) | `7ebd5fd38229f0ff` | — |
| 20 | `docs/PAYMENT_INTEGRATION.md` | AKTARILACAK (onay bekliyor) | `7d7c77a9bf3a697d` | K1 · N7 |
| 21 | `docs/PRODUCT_REQUIREMENTS.md` | AKTARILACAK (onay bekliyor) | `72d0f424ee6899a1` | N5 |
| 22 | `docs/PROJECT_STATUS.md` 🔒 | AKTARILACAK (onay bekliyor) | `cb528a435a4835a5` | K1 · N1, N2, N3 |
| 23 | `docs/README.md` | AKTARILACAK (onay bekliyor) | `f56d17867cac81e8` | K1 · N1, N2, N3 |
| 24 | `docs/RISK_REGISTER.md` 🔒 | AKTARILACAK (onay bekliyor) | `227c0c6f7f18397b` | — |
| 25 | `docs/SECURITY.md` | AKTARILACAK (onay bekliyor) | `5b8a30451c361cf2` | — |
| 26 | `docs/SELLER_MANAGEMENT.md` | AKTARILACAK (onay bekliyor) | `a3c2e0de45e582ed` | — |
| 27 | `docs/STOREFRONT.md` | AKTARILACAK (onay bekliyor) | `ea52d78530101098` | — |
| 28 | `docs/TESTING_STRATEGY.md` | AKTARILACAK (onay bekliyor) | `5427c4bca8065d82` | N3, N6 |
| 29 | `docs/decisions/ADR_001_MODULAR_MONOLITH.md` | AKTARILACAK (onay bekliyor) | `40ae4cef4c3d92d3` | — · K2 |
| 30 | `docs/decisions/ADR_002_BACKEND.md` | AKTARILACAK (onay bekliyor) | `eaf93b5790f36e5f` | — · K2 |
| 31 | `docs/decisions/ADR_003_DATABASE.md` | AKTARILACAK (onay bekliyor) | `0926d64135e79c57` | — · K2 |
| 32 | `docs/decisions/ADR_004_AUTHENTICATION.md` | AKTARILACAK (onay bekliyor) | `cb1b9c66742aed81` | — · K2 |
| 33 | `docs/decisions/ADR_005_MONEY_AND_CURRENCY.md` | AKTARILACAK (onay bekliyor) | `d510b15c5f87c515` | — · K2 |
| 34 | `docs/decisions/ADR_006_LEDGER.md` | AKTARILACAK (onay bekliyor) | `b2eaf260447c82b2` | — · K2 |
| 35 | `docs/decisions/ADR_007_ORDER_ARCHITECTURE.md` | AKTARILACAK (onay bekliyor) | `f1199e76fd36360f` | — · K2 |
| 36 | `docs/decisions/ADR_008_PAYMENT.md` | AKTARILACAK (onay bekliyor) | `cc01586c6e86452d` | — · K2 |
| 37 | `docs/decisions/ADR_009_STOREFRONT_RENDERING.md` | AKTARILACAK (onay bekliyor) | `a8a7103eaf1eaf8b` | — · K2 |
| 38 | `docs/decisions/ADR_010_BACKGROUND_JOBS.md` | AKTARILACAK (onay bekliyor) | `e5c0ec40655c5ead` | — · K2 |
| 39 | `docs/decisions/ADR_011_SEARCH.md` | AKTARILACAK (onay bekliyor) | `60ab10f1b8f6a555` | — · K2 |
| 40 | `docs/decisions/ADR_012_FILE_STORAGE.md` | AKTARILACAK (onay bekliyor) | `dc5d49765eda1850` | — · K2 |
| 41 | `docs/decisions/ADR_013_APPROVAL_INTEGRITY.md` | AKTARILACAK (onay bekliyor) | `7cf9211975121e14` | — · K2 |
| 42 | `docs/decisions/ADR_014_SETTLEMENT_AND_TREASURY.md` | AKTARILACAK (onay bekliyor) | `69aad4907fd403a5` | — · K2 |
| 43 | `docs/decisions/ADR_015_PILOT_COURIER_OPERATIONS.md` | AKTARILACAK (onay bekliyor) | `1985046c2e77ab97` | — · K2 |
| 44 | `docs/phases/PHASE_00.md` | AKTARILACAK (onay bekliyor) | `815c29098acc040f` | K1 · N1, N4, N5, N6 |
| 45 | `docs/phases/PHASE_01.md` | AKTARILACAK (onay bekliyor) | `27a5abe48e1490d2` | — |
| 46 | `docs/phases/PHASE_02.md` | AKTARILACAK (onay bekliyor) | `ee496cd0499dfa1c` | — |
| 47 | `docs/phases/PHASE_03.md` | AKTARILACAK (onay bekliyor) | `b6c672fbe10b5bc0` | — |
| 48 | `docs/phases/PHASE_04.md` | AKTARILACAK (onay bekliyor) | `4a74c1925a37ebe5` | — |
| 49 | `docs/phases/PHASE_05.md` | AKTARILACAK (onay bekliyor) | `cb266891b1bff4b0` | — |
| 50 | `docs/phases/PHASE_06.md` | AKTARILACAK (onay bekliyor) | `65a1b03636457754` | N3 |
| 51 | `docs/phases/PHASE_07.md` | AKTARILACAK (onay bekliyor) | `c4a7759a51dcf57c` | — |
| 52 | `docs/reports/CLAUDE_DIR_CLASSIFICATION.tsv` | **AKTARILMAYACAK** | `4947ef327e7bcac8` | K1 |
| 53 | `docs/reports/E03_DB_REVIEW_CHECKLIST.md` | AKTARILACAK (onay bekliyor) | `6d6dfddb4121f580` | — |
| 54 | `docs/reports/E06_API_REVIEW_PACKAGE.md` | AKTARILACAK (onay bekliyor) | `06d4e1276bc9676d` | — |
| 55 | `docs/reports/G0_DOC_CHANGE_PROPOSAL.md` | AKTARILACAK (onay bekliyor) | `6fa977ed935c7121` | — |
| 56 | `docs/reports/M0_6_BACKUP_PREPARATION.md` | AKTARILACAK (onay bekliyor) | `34589336ca92bafa` | N3 |
| 57 | `docs/reports/M0_REPORT.md` | AKTARILACAK (onay bekliyor) | `89bc72a4745a1b92` | — |
| 58 | `docs/reports/M1_0_DECISIONS.md` | AKTARILACAK (onay bekliyor) | `145d5a08f4d9d05a` | K4 · N9 |
| 59 | `docs/reports/M1_PLAN.md` | AKTARILACAK (onay bekliyor) | `b1647a8675369209` | — |
| 60 | `docs/reports/M1_REPORT.md` | AKTARILACAK (onay bekliyor) | `1a0160ee36c0e9f2` | — |
| 61 | `docs/reports/M2_1_DOC_CONFLICTS.md` | AKTARILACAK (onay bekliyor) | `5a95258f7cf94d32` | — |
| 62 | `docs/reports/M2_REPORT.md` | AKTARILACAK (onay bekliyor) | `1cb5c421cad50312` | — |
| 63 | `docs/reports/M3_PREP_BLOCKERS.md` | AKTARILACAK (onay bekliyor) | `74a47d17a543c128` | — |
| 64 | `docs/reports/M3_PREP_MANIFEST_REVIEW.md` | AKTARILACAK (onay bekliyor) | `c970fc08b4bd13af` | — |
| 65 | `docs/reports/PERF_HOME_SSR_PROPOSAL.md` | AKTARILACAK (onay bekliyor) | `aa462c0841df80a5` | — |

**Sayım:** AKTARILACAK (onay bekliyor) **64** · AKTARILMAYACAK **1** (`reports/CLAUDE_DIR_CLASSIFICATION.tsv`) · toplam 65. 🔒 D-39: 6 dosya, hepsi AKTARILACAK.

## 3. Aktarım dışında bırakılanlar

| Grup | Sayı | Gerekçe | Karar |
|---|---|---|---|
| `docs/reports/CLAUDE_DIR_CLASSIFICATION.tsv` | 1 | Yerel klasör envanteri; yerel yedeklerde ve hazırlık kayıtlarında kalır | K1 (2026-12-22) |
| `.claude/` | 175 dosya | Tamamen hariç (yerel araç yapılandırması; üçüncü taraf beceri paketleri) | 2026-12-11 ve 2026-12-22 |
| `archive/` | 309 dosya | v0.1–v0.4.2 belge kopyaları; yerel Git ve yedek arşivlerinde | K3 |
| `.git/` (SHA-1 geçmişi, 7 dal, 7 etiket) | — | Geçmiş dönüşümü yok; yerel depo ve yedek arşivlerinde | K3, 2026-12-11 |
| `mystore/` (eski 2026-12-11 aktarım kopyası) | — | Dokunulmaz; kaynak olarak kullanılmaz | 2026-12-22 |
| `docs/*.zip` | 6 | `.gitignore`; belge sürüm paketleri | 2026-12-11 (yedek arşivleri ve geçici dosyalar) |
| `node_modules`, `build`, `dist`, `.react-router`, `coverage`, önbellekler | — | Üretilen dosyalar | 2026-12-11 |
| `.env`, sırlar, gerçek kullanıcı verisi | — | Hiçbiri yok; `.env.example` dosyaları aday | 2026-12-11 |
| Yedek arşivleri (M0.6, M1, M2) | — | Depo dışında, sahipte | 2026-12-11 |
| `docs/reports/M3_TRANSFER_MANIFEST.tsv` | 1 | Manifest kendini içeremez | Yöntem gereği (durumu §7 madde 1) |

## 4. D-39 hash koruma kuralları

| Dosya | Korunacak SHA-256 (kaynak çalışma ağacı) |
|---|---|
| 🔒 `docs/AUTH_AND_ACCESS_CONTROL.md` | `87ee82d3479cc1021d5697627b15f1f6a9634ace7e59cf74b396b96f92741147` |
| 🔒 `docs/DEPLOYMENT.md` | `531499fbf71e1ee4d160aea1b1c3a909e629fcd429141b2a78539eca1c92dbea` |
| 🔒 `docs/EXTERNAL_DEPENDENCIES.md` | `fc41f78733b842b19177a3e707bee3f2762e4f6f63d630733ecb84298697a4eb` |
| 🔒 `docs/OPEN_QUESTIONS.md` | `25951d46cf4154e24192771095da419f6a7bfa55963d0c7920406ee9b9f5a0df` |
| 🔒 `docs/PROJECT_STATUS.md` | `cb528a435a4835a51f35a7d2e9c3d1340c3e011cde63ebd97486e24a5d7137d4` |
| 🔒 `docs/RISK_REGISTER.md` | `227c0c6f7f18397bc67945f7b2bd255942d48df67a4e86415a1b1c77912676fe` |

**Kurallar.**
1. Aktarılan içerik kaynak çalışma ağacındaki içeriktir (Git HEAD `810359e` değil; arada onaylı, commit edilmemiş 17 ekleme / 14 silme var). Hash'ler 2026-12-22 itibarıyla kayıtlı değerlerle ve manifestle aynı.
2. **Kopyalamadan önce:** kaynakta altı hash yukarıdaki değerlerle karşılaştırılır; tek fark aktarımı durdurur ve sahibe raporlanır.
3. **Commit'ten önce:** hedef klondaki altı dosyanın hash'i aynı değerlerle karşılaştırılır.
4. **Push'tan sonra:** dal boş bir klasöre yeniden klonlanır; altı hash yeniden karşılaştırılır.
5. Satır sonu, kodlama veya Git öznitelikleri (ör. `.gitattributes`) içeriği değiştiremez; hash kontrolü bunu yakalar.
6. Aktarım notu ve diğer açıklamalar **D-39 dosyalarının içine yazılmaz**; ayrı dosyada durur.
7. Bu dosyalarda her değişiklik ayrı açık sahip onayı ister; onaylı bir değişiklikten sonra yeni hash bu tabloya ve yedek kayıtlarına işlenir.
8. Ücretsiz özel depoda dal koruması olmadığı için koruma süreç kuralıyla ve hash kontrolüyle sağlanır; otomatik hash kontrolünün `pnpm verify`/CI'a eklenmesi ayrı karardır.

## 5. `archive/` ve Git geçmişi açıklaması

- **Yerel kaynak depo:** SHA-1 biçimli; HEAD `810359e` (dal `docs/v0.4.2-model-review`); 17 commit, 7 dal, 7 etiket (`docs-v0.1` … `docs-v0.4.2`, `docs-v0.4.2-model-review`); remote yok.
- **Hedef depo:** `M7madGamer/MyStore`, SHA-256 biçimli, özel; `main`'de tek commit `e34409a0ba95…` (`README.md`, korunur).
- **Neden aktarılmıyor:** SHA-1 → SHA-256 geçmiş dönüşümü yapılmayacak (sahip, 2026-12-11); proje yeni bir başlangıç commit'iyle aktarılacak. `archive/` belge sürüm kopyaları da aktarılmayacak (K3).
- **Nerede korunuyor:** yerel kaynak deposunda (`.git/`, `archive/`) ve sahibe verilen, SHA-256 ile doğrulanmış yedek arşivlerinde:
  - `souq-al-sham-backup-2026-12-22.tar.gz` (M0.6) — sahip doğruladı;
  - `souq-al-sham-backup-2026-12-22-M1.tar.gz` (SHA-256 `36cdfe87…e7974f`) — sahip doğruladı;
  - `souq-al-sham-backup-2026-12-22-M2.tar.gz` (SHA-256 `7065d66c…fd3b796`) — sahip doğrulaması **bekleniyor**.
  Üç arşiv de `.git/` (bütün geçmiş ve etiketler), `archive/` ve `.claude/` içerir.
- **Yeni depoda gösterim:** eski commit kimlikleri ve etiket adları yeni depoda mevcutmuş gibi gösterilmez; belgelerdeki bu referanslar değiştirilmez, aktarım notu (N3) bunların yalnız yerel geçmişte ve yedeklerde bulunduğunu açıklar.

## 6. Hedef depoda hazırlanması gereken aktarım notu (TASLAK — oluşturulmadı)

Notun **hedef depodaki dosya adı ve yeri henüz kararlaştırılmadı** (§7 madde 2). Notun dili de karar konusudur (belge seti İngilizce; aşağıdaki taslak Türkçe). Not hiçbir kaynak belgeyi değiştirmez; D-39 dosyalarına yazılmaz.

> **Aktarım Notu — Souq Al-Sham**
>
> Bu depo, yerel geliştirme deposunun YYYY-MM-DD tarihli anlık görüntüsüyle tek bir başlangıç commit'i olarak oluşturuldu. Belgeler aktarım sırasında değiştirilmedi. Aşağıdaki notlar, belgelerdeki bazı ifadelerin bu depodaki anlamını açıklar; belgelerin yerine geçmez ve hiçbir kararı değiştirmez.
>
> **N1 — Eski durum ifadeleri.** `docs/README.md`, `docs/PROJECT_STATUS.md` ve `docs/phases/PHASE_00.md`'deki "uygulama kodu yok", "Phase 0 not started", "Blocked by gate G0", "provider not chosen" gibi ifadeler belgelerin yazıldığı tarihteki (2026-12-04 … 2026-12-07) durumu kaydeder; **güncel durumu göstermez**. Aktarım tarihinde: demo vitrin (`apps/web`, yalnız demo veri), API ve admin iskeletleri ve `packages/*` paylaşılan paketleri mevcuttur; sahip onaylarıyla yürütülen işler `docs/reports/` altındaki milestone raporlarındadır (M0–M2, M3 hazırlık). Hiçbir şey üretimde değildir; gerçek kullanıcı, sipariş veya ödeme verisi yoktur. **G0 kaydedilmemiştir.** `PROJECT_STATUS.md` D-39 kapsamında kilitli olduğu için değiştirilmedi.
>
> **N2 — `archive/` klasörü.** Belgelerin atıf yaptığı `archive/docs-v0.1/` … `archive/docs-v0.4.2/` klasörleri (ve `ARCHIVE_NOTE.md` dosyaları) bu depoda **yoktur**; sahibin yerel deposunda ve doğrulanmış yedek arşivlerinde korunur.
>
> **N3 — Eski Git geçmişi.** Belgelerdeki `docs-v0.x` etiketleri ve `48808f3`, `4e87c77`, `810359e` gibi commit kimlikleri eski yerel (SHA-1) depoya aittir; **bu depoda bulunmaz** ve bu depodaki commit'lerle ilişkili değildir. Eski geçmiş yerel depoda ve yedek arşivlerinde korunur. Atıf yapan belgeler: `docs/PROJECT_STATUS.md`, `docs/OPEN_QUESTIONS.md`, `docs/README.md`, `docs/COD_LIFECYCLE.md`, `docs/DATABASE_DESIGN.md`, `docs/LOGISTICS_SYSTEM.md`, `docs/TESTING_STRATEGY.md`, `docs/phases/PHASE_06.md`, `docs/reports/M0_6_BACKUP_PREPARATION.md`.
>
> **N4 — i18next.** `docs/ARCHITECTURE.md`, `docs/I18N_RTL_GUIDE.md` ve `docs/phases/PHASE_00.md` (P0-10) i18next + ICU'yu hedef olarak anar. Sahip kararı (2026-12-22): şimdilik eklenmez; `packages/i18n` `Intl` tabanlıdır (çoğul biçimler `Intl.PluralRules`, sayı/tarih biçimleri, anahtar denetimi `pnpm --filter @souq/i18n check:keys`). Yeni bağımlılık ihtiyacı ayrı teknik değerlendirmeyle ele alınır.
>
> **N5 — Aktif dil.** Arapça (RTL) tek aktif dildir; Türkçe ve İngilizce pasiftir (kataloglarda durur, arayüzde gösterilmez, `/en` ve `/tr` adresleri `/ar`'a 302 ile yönlenir). `MASTER_PLAN.md`, `PRODUCT_REQUIREMENTS.md` (FR-C-10) ve `PHASE_00.md` (P0-11, P0-12, kabul 4) üç dilli hedefi anlatır; bu hedefler bugünkü kapsamda uygulanmaz (`STOREFRONT.md` §2.1, `I18N_RTL_GUIDE.md` §1.1).
>
> **N6 — CI ve dal koruması.** Aktarım tarihinde bu depoda **çalışan CI yoktur**. Yerel `pnpm verify` (format, lint, modül sınırları, tip denetimi, birim testleri, derleme, Playwright) **geçici kontroldür, gerçek CI değildir**: temiz bir ortamda çalışmaz, beyana dayanır, Postgres entegrasyon testlerini veritabanı yoksa atlar ve `PHASE_00.md` kabul 2 ("CI green on main") için kanıt sayılmaz. Ücretsiz özel depoda dal koruması kullanılamadığından "main yalnız yeşil doğrulama ve insan incelemesiyle birleşir" kuralı (`TESTING_STRATEGY.md` §5, `DEVELOPMENT_GUIDE.md` §1, §6) **süreç kuralı** olarak uygulanır.
>
> **N7 — D-15.** `docs/PAYMENT_INTEGRATION.md`'deki "[DECISION D-15] confirms Option A" ifadesi bir karar kaydı değildir; **D-15 açıktır** (`docs/OPEN_QUESTIONS.md` Priority 2). Pilot için önerilen varsayılan "yalnız kapıda ödeme"dir.
>
> **N8 — Normalleştirme dosyası.** `docs/CATALOG_AND_INVENTORY.md` §3'te geçen `packages/i18n/normalize.ts`, bugünkü kodda `packages/i18n/src/search.ts` (`normalizeForSearch`) dosyasıdır.
>
> **N9 — M1 alt raporları.** `docs/reports/M1_0_DECISIONS.md` plan tablosundaki `M1_1_REPORT.md` … `M1_7_REPORT.md` dosyaları hiç oluşturulmadı; sahibin çalışma yöntemi değişikliğiyle (tam milestone, tek rapor) içerikleri `docs/reports/M1_REPORT.md`'de karşılanır.
>
> **N10 — ADR durumları.** `docs/decisions/` altındaki ADR'lerin durum satırları (ör. "Proposed (awaiting G0)") yazıldıkları tarihteki halleriyle korunmuştur; D-00 onayına göre güncellenmeleri ayrı bir sahip kararıdır.
>
> **N11 — Aktarılmayanlar.** `.claude/` (yerel araç yapılandırması), `archive/`, eski Git geçmişi ve etiketleri, `docs/*.zip` sürüm paketleri, yedek arşivleri ve hazırlık kayıtlarındaki `.claude/` envanteri bu depoya aktarılmadı.

## 7. Açık konular ve yeni karar ihtiyaçları (karar verilmedi)

1. **Bu turdan doğan yeni dosyaların durumu:** `docs/reports/M3_DOCS_REVIEW.md` ve bu dosya (`M3_TRANSFER_DECISIONS.md`) 65'lik listede değil ve manifestte yok (manifest yeniden üretilmedi). Aktarım listesine girip girmeyecekleri sahip kararı. `M3_TRANSFER_MANIFEST.tsv` kendini içeremediği için ayrıca karar gerektirir (aktarılmalı mı, yerel kayıtta mı kalmalı).
2. **Aktarım notunun yeri ve dili:** hedefte dosya adı ve konumu (ör. kökte ayrı bir not, `docs/` altında bir not veya MyStore'un korunan `README.md`'sine ek — sonuncusu 2026-12-11 "README korunur" kararıyla çelişebilir) ve dil (İngilizce belge seti ↔ Türkçe taslak) karar konusu.
3. **Manifestin bu kararlarla uyumu:** manifestteki 633 satırın hash'i bugün de diskteki dosyalarla aynı (2026-12-22 doğrulandı). Ancak manifest `CLAUDE_DIR_CLASSIFICATION.tsv`'yi hâlâ "ADAY" gösteriyor ve sonradan oluşan iki raporu (madde 1) içermiyor; aday listesi bugün 635 dosya (manifest hariç). Nihai onaydan önce bu kararlarla yeniden üretilmesi gerekir.
4. **`docs/` dışındaki 259 aday dosya** (apps, packages, kök yapılandırma, scripts, spikes, verification) bu turda incelenmedi; aktarım onayı onları da kapsayacaksa ayrı inceleme veya karar gerekir.
5. **`.gitignore` ve `.claude/`:** hedefte `.claude/` satırı mı eklenecek, açık dosya listesiyle mi aktarılacak (TB-20) — önceki raporlardan açık.
6. **M2 yedeği:** sahip doğrulaması bekleniyor; aktarım öncesi tamamlanması önerilir.
7. ADR durumları (K2), D-15 (K1), G0 ve diğer M3 engelleri (E-01, E-02, E-03, E-06) açık kalır.
