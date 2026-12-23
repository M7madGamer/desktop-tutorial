# G0 / E-03 / E-06 — Kanıta Dayalı Yeniden Değerlendirme

> Tarih: 2026-12-22 · Hazırlayan: kodlama asistanı (insan incelemesi değildir).
> İstek: sahibin 2026-12-22 tarihli 6 maddelik değerlendirme talebi. **Bu aşamada kod, manifest ve D-39 belgeleri değiştirilmedi; commit/push yok; G0 kaydedilmedi; E-03/E-06 kapatılmadı; M3 başlamadı.**
> Bu rapor, aynı gün yazılan `M3_PREP_STATUS_REVIEW.md`, `E03_TECHNICAL_REVIEW_PACKAGE.md`, `E06_SECURITY_REVIEW_CHECKLIST.md` ve `M3_PREP_FINAL_REPORT.md`'deki hatalı veya eksik ifadeleri §6'da düzeltir. O dört dosyaya dokunulmadı; bu raporun §6'sı onların yerine geçer.
> Bütün ölçümler geçici alanda, depo dışındaki betiklerle yapıldı (`/tmp/claude-0/s/073357104978/scratchpad/e06/`).

---

## 1. G0 durumunun yeniden doğrulanması

### 1.1 G0'ın tanımı (belgelere göre)

- `PROJECT_STATUS.md:20` 🔒: G0 koşulları = `OPEN_QUESTIONS.md` "What blocks D-00" listesindekiler; "G0 is recorded as complete only by a separate owner decision".
- `OPEN_QUESTIONS.md:64` 🔒: bu liste = **D-00, D-16, D-19 ve R-22'nin kabulü**. `OPEN_QUESTIONS.md:66`: R-23 artık G0 koşulu değil (G5).
- G0'dan **ayrı** olarak Faz 0'ın (M3'ün) ön koşulları: `phases/PHASE_00.md:13–15` — "G0 approved; D-16, D-19, **D-03** answered" ve "a code-hosting account (EXT-INFRA-06) chosen by the owner".

### 1.2 G0 koşulları — kanıtlarıyla

| # | Koşul | Durum | Kanıt |
|---|---|---|---|
| 1 | D-00 | Karşılanmış | `OPEN_QUESTIONS.md:75` — "Approved (owner, 2026-12-05) … architecture and the phase 0–6 roadmap only" |
| 2 | D-16 | Karşılanmış | `OPEN_QUESTIONS.md:76` — "(a) conventional Git repository + an AI coding assistant"; aynı satır: "no human reviewer has been named yet" |
| 3 | D-19 | Karşılanmış | `OPEN_QUESTIONS.md:77` — "Accepted: pnpm workspaces, pg-boss, Vitest, Playwright, GitHub Actions …" |
| 4 | R-22 kabulü | Karşılanmış (pilot için; risk kapanmadı) | `RISK_REGISTER.md:28` — "Accepted by the owner for the pilot (D-00). This does not close or remove the risk" |
| 5 | Sahibin G0'ı kaydetmesi | **Yapılmadı** | `PROJECT_STATUS.md:20` — "Not complete (2026-12-05) — owner verification pending" |

**Sonuç:** Belgelerin tanımladığı G0 koşullarından 1–4 kanıtlı olarak karşılanmış. Belge düzeyinde eksik kalan, sahibin kaydı (5).

**Ancak "yalnızca sahip kaydı eksik" ifadesi tek başına yanıltıcıdır**, çünkü:

1. **G0 kaydının kendisi de kilitli belge değişikliği gerektirir.** `PROJECT_STATUS.md` ve `OPEN_QUESTIONS.md` D-39 kapsamında. Kayıt, bu belgelere yazılmadan belgelenmiş olmaz. Bu da ayrı ve açık bir D-39 onayı demektir.
2. **Kayıt önerisi güncel değil.** `G0_DOC_CHANGE_PROPOSAL.md` depo satırında "Not yet pushed" diyor; iki commit dala push edildi.
3. **G0 dışında kalan engeller M3'ü yine de durdurur** (§1.3).

### 1.3 G0 koşulu olmayan ama M3'ü / Faz 0'ı engelleyen konular

| Engel | G0 koşulu mu? | Neyi engelliyor | Kanıt | Durum |
|---|---|---|---|---|
| D-03 | Hayır (Faz 0 ön koşulu) | M3 başlangıcı | `PHASE_00.md:14`; `OPEN_QUESTIONS.md:74` "Answered" | Karşılanmış |
| Kod barındırma hesabı (EXT-INFRA-06) | Hayır (Faz 0 ön koşulu) | M3 başlangıcı | `PHASE_00.md:15`; `EXTERNAL_DEPENDENCIES.md:38` 🔒 hâlâ "Unverified", sağlayıcı yazılmamış | Fiilen seçildi ve kullanıldı (dala 2 commit); **belgeye işlenmedi**; sağlayıcı şartları doğrulanmadı |
| **CI (E-02)** | Hayır | Faz 0 kabulü (M3 çıkışı); görev "done" tanımı | `PHASE_00.md:57` "CI green on main"; `PHASE_00.md:66` "attach CI run link"; `M3_PREP_BLOCKERS.md:186` | **Açık.** Gerçek CI hiç çalışmadı. Actions + SHA-256 uyumu doğrulanmadı. Dal `main`'e birleştirilmedi. Yerel `pnpm verify` yalnızca geçici doğrulama; sahip kararına göre CI kanıtı sayılmaz |
| **E-03** (PostgreSQL / finans insan incelemesi) | Hayır | M3 başlangıcı: Grup B (P0-04…P0-07). M3 kabulü: bağımsız inceleme | `DEVELOPMENT_GUIDE.md:47` "Human review is mandatory for: migrations, ledger/finance/COD code…"; `E03_DB_REVIEW_CHECKLIST.md:4,67`; sahip kararı 2026-12-10 (Grup B incelemeci atanana kadar başlamaz) | **Açık.** İncelemeci yok. M3 başlangıcı için sahibin "incelemeci olmadan başla" kararı da yok (`M3_PREP_BLOCKERS.md:246`) |
| **E-06** (API/CORS insan güvenlik incelemesi) | Hayır | M3 kabulü (`M0_REPORT.md:155`). Başlangıçtan önce mi gerektiği açık sahip kararı | `app.ts:33` "SECURITY REVIEW PENDING"; `M3_PREP_BLOCKERS.md:247` | **Açık.** İncelemeci yok |
| PostgreSQL entegrasyon testleri | Hayır | Faz 0 kabul 1, 5, 5a | `PHASE_00.md:55,59,60`; `db.integration.test.ts:6–8` (`TEST_DATABASE_URL` yoksa atlanır) | **Hiç çalışmadı.** Bu ortamda Docker servisi yok |
| `packages/money` kapsam kapısı | Hayır | Faz 0 kabul 3 | `PHASE_00.md:57–58` "100 % branch coverage" | Kapsam %100 ölçüldü, ama `test:coverage` betiği 1 zaman aşımıyla **kırmızı** |
| Yol haritası iç çelişkisi | — | M3 tanımı | `M3_PREP_BLOCKERS.md:197` — M3 "Çıkış: Faz 0 kabul kriterleri ve G0"; G0 aynı zamanda M3'ün ön koşulu | Açık; sahip kararı |
| Durum belgeleri (C-3) | Hayır | Doğruluk | `PROJECT_STATUS.md:9–10` 🔒 "Application code: None", "provider not chosen"; `PHASE_00.md:3` "NOT STARTED" | Güncel değil. Kod, sahip kararıyla (seçenek B, 2026-12-10) "G0 öncesi prototip" olarak duruyor (`M0_REPORT.md:56`) |
| P0-02 / P0-14 (Firebase emülatörü) | Hayır | Faz 0 kapsamı | Sahip kararı 2026-12-10: ertelendi | Açık |

### 1.4 Düzeltilmiş G0 hükmü

> **G0:** Belgelenmiş G0 koşulları (D-00, D-16, D-19, R-22) kanıtlı olarak karşılanmış. G0 **kaydedilmedi**. Kayıt için gerekenler: (1) sahibin kararı; (2) kilitli `PROJECT_STATUS.md` ve `OPEN_QUESTIONS.md` için ayrı D-39 onayı; (3) güncel olmayan kayıt önerisinin yenilenmesi.
> G0'ın kaydedilmesi M3'ü başlatmaya **yetmez**. Şunlar ayrıca açık: CI (E-02, M3 kabulü için), E-03 (M3 başlangıcında Grup B için karar; M3 kabulü için bağımsız inceleme), E-06 (M3 kabulü), PostgreSQL entegrasyon testlerinin çalıştırılacağı ortam, EXT-INFRA-06'nın belgelere işlenmesi.

---

## 2. Logger: `err.code` maskeleme yan etkisi

### 2.1 Ne oluyor

`logger.ts:19` `*.code` yolu, birinci seviyedeki **her** nesnenin `code` alanını maskeler. Hata nesneleri `err` anahtarıyla loglanıyor; bu yüzden `err.code` da maskelenir:

- `errorHandler.ts:82` — `logger.error({ err, requestId }, "unhandled error")`;
- `app.ts:45` — `/readyz` hatası;
- muhtemelen pino-http'nin kendi hata logları (**doğrulanmadı**).

Kaybedilen bilgiler: Node sistem hata kodları (`ECONNREFUSED`, `ETIMEDOUT`, `ENOTFOUND`), PostgreSQL SQLSTATE kodları (`23505` benzersizlik ihlali, `40001` serileştirme hatası, `40P01` kilitlenme, `57014` iptal edilen sorgu) ve kütüphane hata kodları.

Etkisi: M3'te `40001`/`40P01` yeniden denemesi (P0-06) ve idempotency çakışmaları teşhis edilirken log tek ipucu olacak. Maskeli `code` bu teşhisi ciddi biçimde zorlaştırır.

### 2.2 Ölçülen seçenekler

Ölçüm: gerçek `REDACT_PATHS` ve pino 10.4.0, geçici betikle.

| Seçenek | Node `err.code` | pg `err.code` | `body.code` "123456" | 5 haneli `body.code` "12345" | Belgeyle uyum (`SECURITY.md` §2.7) | Karmaşıklık |
|---|---|---|---|---|---|---|
| **A** Bugünkü (`*.code`) | maskeli | maskeli | maskeli | maskeli | Tam | Yok |
| **B** `*.code` kaldır | görünür | görünür | **açık** | **açık** | Belge değişikliği gerekir | En az |
| **C** Yalnız adlandırılmış yollar (`body.code`, `req.body.code`, `input.code`) | görünür | görünür | maskeli | maskeli | Kısmi (her yeni yol elle eklenir) | Az; ama unutulan bir yol sızar |
| **D** Sansür fonksiyonu: değer errno/SQLSTATE biçimindeyse bırak | görünür | görünür | maskeli | **açık** (5 karakter SQLSTATE biçimine uyar) | Tam (yol) / zayıf (değer) | Orta; **güvensiz** |
| **E** `err` serileştiricisi `code`'u `errCode` alanına kopyalar; `*.code` kalır | maskeli, ama `err.errCode` = `ECONNREFUSED` | maskeli, ama `errCode` = `23505` | maskeli | maskeli | Tam | Az (tek serileştirici) |

Ek gözlem: pino'nun sansür fonksiyonuna joker (`*`) segment `null` olarak geliyor (ölçüldü: `[null, "code"]`). Bu yüzden D yalnız değere bakabiliyor; hangi nesnede olduğunu ayırt edemiyor.

### 2.3 Değerlendirme

- **D reddedilmeli.** 5 haneli bir doğrulama kodu SQLSTATE biçimine uyduğu için sızıyor (ölçüldü).
- **B**, belgenin istediği savunma yolunu kaldırır. Bugün `code` adında gizli alan yok, ama ileride bir OTP veya doğrulama kodu alanı eklenirse sızar.
- **C**, güvenliği geliştiricinin her yolu hatırlamasına bağlar.
- **E**, belgeyle uyumlu kalır ve teşhisi geri getirir. Yalnız `Error` nesnelerinden kopyalar; `errCode` adlı alan başka nesnelerde maskelenmez, ancak bu adı yalnız serileştirici üretir.
  - Risk: bir kütüphane `err.code`'a gizli veri koyarsa `errCode`'da görünür. Node ve pg kodları sabit, kısa tanımlayıcılardır; bu risk düşük ama **incelemeci kararı**.
  - Doğrulanması gereken: pino-http'nin hata serileştiricisinin bu özel `err` serileştiricisini kullanıp kullanmadığı (ölçülmedi).

**Öneri (karar sahibin ve E-06 incelemecisinin):** E. Kabul edilirse en küçük değişiklik: `logger.ts`'te bir `serializers.err` + iki test (`errCode` görünür, `err.code` maskeli).

### 2.4 Ölçüm sırasında bulunan yeni sorun (E06-F13)

PostgreSQL hata nesnelerinin `detail` alanı (**tekil**), ör. `Key (phone)=(+963…) already exists`, **hiçbir seçenekte maskelenmiyor**. `*.details` (çoğul) bunu kapsamıyor (ölçüldü).

Benzersizlik ihlalinde telefon, e-posta gibi kişisel veriler log'a gider. M3'teki veritabanı koduyla birlikte gerçek bir sızıntı yolu olur. Ayrıntı §3'te.

---

## 3. E-06 bulguları (ayrı ayrı)

Test sayıları: `apps/api` 85 geçti / 4 atlandı. Dosya başına: `app.test.ts` 11, `cors.test.ts` 30, `env.test.ts` 24, `transport-errors.test.ts` 17, `redaction.test.ts` 3, `db.integration.test.ts` 4 atlandı. Ciddiyet sütunu öneridir; kararı incelemeci verir.

### E06-F1 — Log maskeleme listesi `SECURITY.md` §2.7 ile uyumsuzdu
- **Etki / risk:** Orta. Telefon, adres, e-posta ve ödeme ayrıntıları loglarda açık kalırdı. Bugün bu alanları loglayan kod yok; risk M5+ ile gelir.
- **Dosya / satır:** `apps/api/src/lib/logger.ts:3–20` (bu aşamadan önce değiştirildi); `docs/SECURITY.md:51`.
- **Test kapsamı:** `redaction.test.ts` 3 test; yenisi önce başarısız oldu, sonra geçti. `err.code` yan etkisi için test **yok**.
- **Önerilen düzeltme:** Değişiklik kalsın; `err.code` için seçenek E (§2).
- **İnsan onayı:** **Gerekli** (değişikliğin kendisi ve `*.code` yan etkisi).
- **Not:** Değişiklik yalnız kaynakta; GitHub dalında yok; manifestle uyumsuz (§5).

### E06-F2 — Sorgu dizgesi loglanıyor ve `instance`'ta yansıtılıyor
- **Etki / risk:** Düşük–orta. URL'de taşınan bir jeton (ileride bir imzalı bağlantı) log'a ve hata gövdesine düşer. Yoklamada `?token=…` hem log'da hem `instance`'ta görüldü.
- **Dosya / satır:** `app.ts:27–30` (pino-http varsayılan `req.url`); `errorHandler.ts:25, 67, 79, 88` (`instance: req.originalUrl`).
- **Test kapsamı:** Yok. `app.test.ts:56–69` yalnız sorgusuz `instance: "/no-such-route"` doğruluyor.
- **Önerilen düzeltme:** pino-http `serializers.req` ile URL'yi yol olarak loglamak; `instance` = `req.path`. Sözleşme `API_CONTRACTS.md` §1 `instance`'ın biçimini belirtmiyorsa belge notu.
- **İnsan onayı:** **Gerekli** (sözleşme alanının biçimi).

### E06-F3 — Maskeleme yalnız bir seviye derinlikte
- **Etki / risk:** Düşük–orta. `{ body: { user: { password } } }` açık loglanıyor (ölçüldü).
- **Dosya / satır:** `logger.ts:8–20` (`*.x` kalıpları).
- **Test kapsamı:** Sınır yalnız test adında belgelenmiş ("one level down"); derin durum için test yok.
- **Önerilen düzeltme:** Kural olarak istek gövdeleri hiç loglanmaz (bugün öyle; `SECURITY.md:53`). Ek olarak ya iki seviyeli yollar ya da alan adı tabanlı özel serileştirici. Performans etkisi ölçülmeli.
- **İnsan onayı:** **Gerekli** (yaklaşım seçimi).

### E06-F4 — `/readyz` hatası veritabanı hata nesnesini logluyor
- **Etki / risk:** Düşük. Yalnız sunucu logu. pg mesajı sunucu adresi veya kullanıcı adı içerebilir. Yoklamada betikteki örnek "password=…" metni log'a geçti; gerçek pg mesajlarının parola içerip içermediği **doğrulanmadı**.
- **Dosya / satır:** `app.ts:41–47`.
- **Test kapsamı:** `app.test.ts:42` yalnız **yanıtta** sızıntı olmadığını doğruluyor; log içeriği test edilmiyor.
- **Önerilen düzeltme:** Yalnız `err.code` / `err.message` ya da E seçeneği. `DATABASE_URL` hiçbir zaman loglanmamalı (bugün loglanmıyor).
- **İnsan onayı:** Önerilir (düşük).

### E06-F5 — İstemcinin `X-Request-Id`'si aynen kullanılıyor
- **Etki / risk:** Düşük. Saldırgan log korelasyonunu yanıltabilir (başka bir isteğin kimliğini kullanır). Biçim doğrulaması enjeksiyonu önlüyor (ölçüldü).
- **Dosya / satır:** `requestId.ts:4–11`.
- **Test kapsamı:** Var: `app.test.ts:27`, `cors.test.ts:92`.
- **Önerilen düzeltme:** Ya sözleşmede kalsın ya da sunucu kendi kimliğini üretip istemcininkini ayrı alanda loglasın.
- **İnsan onayı:** **Karar gerekli** (sözleşme davranışı, `API_CONTRACTS.md` §1).

### E06-F6 — İstek sınırlama (rate limiting) yok
- **Etki / risk:** Bugün düşük (yalnız sağlık uçları); dağıtımdan önce **yüksek** (kimlik doğrulama, OTP, SMS maliyeti; `SECURITY.md:19`).
- **Dosya / satır:** Uygulama yok. Plan: `phases/PHASE_01.md:36` (P1-16, Postgres deposu); `API_CONTRACTS.md:29` (429 + `Retry-After`).
- **Test kapsamı:** Yok.
- **Önerilen düzeltme:** P1-16'da. Yayından önce katmanı (uygulama / ters vekil) belirlemek.
- **İnsan onayı:** **Karar gerekli** (zamanlama ve katman).

### E06-F7 — Kimlik doğrulama ve yetkilendirme yok
- **Etki / risk:** Bugün korunacak uç yok. Risk, M5'ten önce kimliksiz bir veri ucu eklenmesi.
- **Dosya / satır:** `app.ts:37–50` (yalnız `/healthz`, `/readyz`). Plan: P0-14 (ertelendi), M5.
- **Test kapsamı:** Yok.
- **Önerilen düzeltme:** Kural: her yeni uç, izin tanımı ve testiyle gelir. Bir "rota ↔ izin" tablo testi M5'te.
- **İnsan onayı:** **Gerekli** (M5 tasarımı).

### E06-F8 — helmet varsayılanları gözden geçirilmedi
- **Etki / risk:** Bilgi. JSON API için CSP gereksiz ama zararsız. HSTS her yanıtta (http'de tarayıcı yok sayar). `X-Frame-Options: SAMEORIGIN` yerine `DENY` düşünülebilir.
- **Dosya / satır:** `app.ts:32`.
- **Test kapsamı:** Kısmi. `app.test.ts:20–25` yalnız `X-Content-Type-Options` ve `X-Powered-By` yokluğunu doğruluyor; HSTS, CSP, `Referrer-Policy` testsiz.
- **Önerilen düzeltme:** Barındırma (D-08) sonrası açık helmet yapılandırması ve başlık testleri.
- **İnsan onayı:** **Gerekli** (TLS sonlandırmasıyla birlikte).

### E06-F9 — `trust proxy = false`
- **Etki / risk:** Bilgi. Ters vekil arkasında istemci IP'si vekilin IP'si olur. İstek sınırlama (F6) ve denetim logları yanlış IP kullanır.
- **Dosya / satır:** `app.ts:23`.
- **Test kapsamı:** Yok.
- **Önerilen düzeltme:** Barındırma belli olunca vekil sayısı veya adresiyle ayarlamak (asla `true` değil).
- **İnsan onayı:** **Gerekli** (barındırma kararı, D-08).

### E06-F10 — Sunucu zaman aşımları Node varsayılanında
- **Etki / risk:** Düşük. Yavaş istemci saldırılarına açık. Ölçülen varsayılanlar (Node 22.23.5): `headersTimeout` 60 sn, `requestTimeout` 300 sn, `keepAliveTimeout` 5 sn.
- **Dosya / satır:** `main.ts:14` (`app.listen`, ayar yok).
- **Test kapsamı:** Yok.
- **Önerilen düzeltme:** Ters vekil zaman aşımlarıyla uyumlu açık değerler.
- **İnsan onayı:** **Gerekli** (barındırmaya bağlı).

### E06-F11 — `/readyz` herkese açık
- **Etki / risk:** Düşük. Veritabanı erişilebilirliğini dışarıya gösteriyor; sık çağrı veritabanı havuzunu meşgul eder.
- **Dosya / satır:** `app.ts:41–49`.
- **Test kapsamı:** Davranış testleri var (`app.test.ts:36, 42`; `transport-errors.test.ts:109`; `db.integration.test.ts:26, 31` atlandı). Erişim kısıtı yok.
- **Önerilen düzeltme:** İç ağa veya izleme kaynağına sınırlama; ya da yalnız vekil seviyesinde.
- **İnsan onayı:** **Karar gerekli.**

### E06-F12 — Veritabanı bağlantısında TLS ve sorgu zaman aşımı yok
- **Etki / risk:** Orta (üretimde). `SECURITY.md:50` aktarımda TLS 1.2+ istiyor. `statement_timeout` olmadan takılan sorgu havuzu tüketir.
- **Dosya / satır:** `db/client.ts:14–19`.
- **Test kapsamı:** Yok (entegrasyon testleri hiç çalışmadı).
- **Önerilen düzeltme:** Üretim bağlantısında `ssl` doğrulamalı yapılandırma, `statement_timeout` ve `idle_in_transaction_session_timeout`. E-03 ile ortak.
- **İnsan onayı:** **Gerekli** (E-03 ile birlikte).

### E06-F13 (yeni) — PostgreSQL `err.detail` kişisel veri taşıyabilir ve maskelenmiyor
- **Etki / risk:** **Orta–yüksek** (M3'le birlikte). Benzersizlik ihlalinde `detail` = `Key (phone)=(…) already exists`; `errorHandler.ts:82` bunu `error` seviyesinde loglar (ölçüldü: maskelenmiyor).
- **Dosya / satır:** `logger.ts:18` (`*.details` çoğul); `errorHandler.ts:82`.
- **Test kapsamı:** Yok.
- **Önerilen düzeltme:** `err.detail` (ve pg'nin `where`, `table`, `column` dışında kalan değer taşıyan alanları) için maskeleme ya da `err` serileştiricisinde allow-list (yalnız `type`, `message`, `stack`, `code` → `errCode`). E seçeneğiyle aynı değişiklikte yapılabilir.
- **İnsan onayı:** **Gerekli.**

---

## 4. E-03 bulguları

Ciddiyet önerisi. M3 kodu olmadığı için kanıt tasarım belgeleri ve mevcut iskelettir; hiçbir bulgu çalışan bir veritabanında doğrulanmadı.

| ID | Bulgu | Ciddiyet | Teknik kanıt | Önerilen çözüm |
|---|---|---|---|---|
| E03-D1 | `app_runtime` yetki sınırı yalnız tasarımda; varsayılan yetkiler (`ALTER DEFAULT PRIVILEGES`) ve sağlayıcının yönetici rolü belirsiz | **Yüksek** | `DATABASE_DESIGN.md:33–41` (roller); default privileges için belgede kural yok (arandı: 0 sonuç); sağlayıcı seçilmedi (D-08) | M3'te rol testi (`pg_roles`, `relowner`, `proowner`, `has_table_privilege`) + yeni oluşturulan nesnelerde yetki sızıntısı kontrolü |
| E03-D2 | Satır tetikleyicileri `TRUNCATE`'te çalışmaz | Orta | `DATABASE_DESIGN.md:40` ("`TRUNCATE` nowhere" yalnız `app_runtime` için); `forbid_mutation` satır tetikleyicisi (`:54–59`) | Değişmez tablolara `BEFORE TRUNCATE` deyim tetikleyicisi veya sahibin bilinçli kabulü |
| E03-D3 | Tablo sahibi tetikleyiciyi kapatabilir | Orta | `DATABASE_DESIGN.md:35` | Migration incelemesinde `DISABLE TRIGGER` / `session_replication_role` araması; kontrol listesi maddesi |
| E03-D4 | Migration geri dönüşü | **Düşük** (önceki raporda fazla vurgulanmıştı) | `DEPLOYMENT.md:28` 🔒 "Migrations must be backward compatible (expand/contract)"; `:29` "Never roll back migrations in production; ship a forward fix"; `DEVELOPMENT_GUIDE.md:35–37` | Kural zaten belgeli. Eksik: geri alınamaz adımlar (sütun silme) için iki aşamalı dağıtım örneği ve migration testinde "boş DB + tekrar çalıştırma" (P0-04 done-when: "idempotent") |
| E03-D5 | İşlem yalıtımı ve yeniden deneme | **Yüksek** | `ARCHITECTURE.md:154` READ COMMITTED; `:157` 40001/40P01 için 3 deneme; `DATABASE_DESIGN.md:1983–1987` daha yüksek seviyeler ölçülmedi | P0-06 testleri: zorlanmış kilitlenme, deneme sınırı, veritabanı dışı yan etki olmaması (outbox ile) |
| E03-D6 | Idempotency: takılı `in_progress`, eşzamanlılık, yanıt gövdesinde kişisel veri | Orta | `DATABASE_DESIGN.md:1865–1873` (tablo); temizleme işi **planlı**: `ARCHITECTURE.md:163` "idempotency-key cleanup" (önceki raporda eksik sanılmıştı) | P0-07 testleri (aynı anahtar eşzamanlı, farklı gövde → 422); takılı kayıt kurtarma kuralı; `expires_at` indeksi |
| E03-D7 | Outbox: birden çok çalışan, deneme sınırı | Orta | `DATABASE_DESIGN.md:1857–1863` (`attempts` var, sınır yok); pg-boss `ARCHITECTURE.md:55, 214` | `FOR UPDATE SKIP LOCKED` veya pg-boss garantisi; azami deneme ve ölü mektup davranışı |
| E03-D8 | Audit log saklama ve büyüme | Düşük | `DATABASE_DESIGN.md:1885` (append-only); `SECURITY.md:59` ≥ 7 yıl; `DATABASE_DESIGN.md:2023` saklama `[DEFAULT — legal review]` | Bölümleme planı; `audit.read` yetki testi |
| E03-D9 | Bağlantıda TLS / `statement_timeout` yok | Orta (üretim) | `db/client.ts:14–19` | E06-F12 ile ortak |
| E03-D10 | Yerel PostgreSQL bütün arayüzlere açık, bilinen parola | Düşük (yalnız geliştirme) | `docker-compose.yml:8` `souq_dev`; `:11` `"5432:5432"` | `127.0.0.1:5432:5432` (D5, açık sahip kararı) |
| E03-D11 | Rol testi dosya adı belgede `.spec.ts`, proje standardı `.test.ts` | Bilgi | `DATABASE_DESIGN.md:42`; `PHASE_00.md:24` | M3'te `*.test.ts`; belge notu |

**Ek (E-03 ile ilgili, yeni):** E06-F13 (pg `detail` kişisel verisi) veritabanı hata işleme tasarımını da ilgilendirir. Benzersizlik ihlallerinin kullanıcıya ve log'a nasıl yansıyacağı M3 incelemesinde ele alınmalı.

**Finansal hesaplama (bugün doğrulanabilen):** `packages/money` 133/133 test geçiyor. Kapsam %100 (164/164 ifade, 126/126 dal), teşhis ölçümüyle. `test:coverage` betiği 1 zaman aşımıyla kırmızı. Bu bir mantık hatası değil, ama Faz 0 kabul 3 için betiğin yeşil olması gerekir.

---

## 5. Git ve değişiklik kapsamı

### 5.1 Değişen ve yeni dosyalar (önceki aşama)

| Dosya | Git | Satır | SHA-256 (ilk 16) | Manifestte | GitHub dalında |
|---|---|---|---|---|---|
| `apps/api/src/lib/logger.ts` | izlenmiyor (`??`) | +10 −1 | `8b9bc386b6628d83` | AKTARILACAK, **eski hash** `a12e46e5…` → **uyumsuz** | Eski sürüm |
| `apps/api/test/redaction.test.ts` | izlenmiyor | +28 | `38d0e5c767487a67` | AKTARILACAK, **eski hash** `05c5cfde…` → **uyumsuz** | Eski sürüm |
| `docs/reports/M3_PREP_STATUS_REVIEW.md` | izlenmiyor, yeni | 103 | `b0b397fef062ee82` | **Yok** | Yok |
| `docs/reports/E03_TECHNICAL_REVIEW_PACKAGE.md` | izlenmiyor, yeni | 72 | `0da0d1985bfc9826` | **Yok** | Yok |
| `docs/reports/E06_SECURITY_REVIEW_CHECKLIST.md` | izlenmiyor, yeni | 78 | `d68082f7132677ff` | **Yok** | Yok |
| `docs/reports/M3_PREP_FINAL_REPORT.md` | izlenmiyor, yeni | 67 | `050b8f36c4092f7b` | **Yok** | Yok |
| `docs/reports/M3_PREP_REASSESSMENT.md` (bu dosya) | izlenmiyor, yeni | — | Teslimde bildirilecek | **Yok** | Yok |

Kod dosyalarının "önce" sürümleri GitHub dalındaki (`0db73e62`) sürümlerle bayt bayt aynı (`cmp` ile doğrulandı).

**Manifest ilişkisi (önemli):** Manifest (`c5c13b6e…`) değiştirilmedi. Ancak artık kaynakla tutarlı değil:

- 2 AKTARILACAK kaydın hash'i kaynakla uyuşmuyor;
- 4 yeni rapor (bu dosyayla 5) hiç listelenmemiş.

Önceki teslimdeki "hash/boyut hatası yok, evren eksik/fazla yok" doğrulaması bu yüzden artık geçmiyor. Manifestin güncellenip güncellenmeyeceği ve bu dosyaların aktarım durumu sahip kararı.

### 5.2 Kod dosyalarının tam diff'i

```diff
--- a/apps/api/src/lib/logger.ts
+++ b/apps/api/src/lib/logger.ts
@@ -1,6 +1,10 @@
 import { pino, type DestinationStream, type Logger, type LevelWithSilent } from "pino";
 
-/** Header and body fields that must never reach the logs. */
+/**
+ * Header and body fields that must never reach the logs. `phone`, `address`, `email`, `details` and
+ * `code` follow SECURITY.md §2.7 ("Logs"); `code` is a defensive path only (no delivery code exists
+ * since v0.3), and it also masks an error's `code` one level down (e.g. `err.code`).
+ */
 export const REDACT_PATHS = [
   "req.headers.authorization",
   "req.headers.cookie",
@@ -8,6 +12,11 @@
   "*.password",
   "*.token",
   "*.idToken",
+  "*.phone",
+  "*.address",
+  "*.email",
+  "*.details",
+  "*.code",
 ];
 
 /** `destination` defaults to stdout; tests pass a stream to inspect what would be written. */
```

```diff
--- a/apps/api/test/redaction.test.ts
+++ b/apps/api/test/redaction.test.ts
@@ -46,4 +46,32 @@
     const entry = JSON.parse(lines[0] ?? "{}") as { body: Record<string, string> };
     expect(entry.body).toEqual({ password: "[REDACTED]", token: "[REDACTED]", idToken: "[REDACTED]", note: "kept" });
   });
+
+  // SECURITY.md §2.7 "Logs": redaction paths for phone, address, email, details and code (the last one
+  // kept only as a defensive path). Same depth as the fields above: one level down.
+  it("masks phone, address, email, details and code fields one level down (SECURITY.md §2.7)", () => {
+    const { lines, logger } = capture();
+    logger.info(
+      {
+        customer: {
+          phone: "+963 11 000 0000",
+          address: "street 1",
+          email: "a@shop.example",
+          details: "payout account",
+          code: "123456",
+          note: "kept",
+        },
+      },
+      "customer data",
+    );
+    const entry = JSON.parse(lines[0] ?? "{}") as { customer: Record<string, string> };
+    expect(entry.customer).toEqual({
+      phone: "[REDACTED]",
+      address: "[REDACTED]",
+      email: "[REDACTED]",
+      details: "[REDACTED]",
+      code: "[REDACTED]",
+      note: "kept",
+    });
+  });
 });
```

Dört raporun tam diff'i yeni dosya olduğu için içeriklerinin tamamıdır (yalnız `+` satırları: 103 + 72 + 78 + 67 = 320 satır). Altı dosyanın birleşik yaması geçici alanda: `/tmp/claude-0/s/073357104978/scratchpad/e06/m3-prep-changes.patch` (409 satır, SHA-256 ilk 16: `7ce9e3115e98501a`).

### 5.3 Depo durumları (bu aşamanın sonunda)

| | Durum |
|---|---|
| **Kaynak** (`/home/user`) | HEAD `810359e`, dal `docs/v0.4.2-model-review`, stage 0, remote yok. İzlenmeyen değişiklikler: yukarıdaki 7 dosya. D-39 6/6 aynı; commit edilmemiş D-39 farkı yedekle aynı |
| **Aktarım klonu** (`…/scratchpad/transfer/mystore-target`) | Dal `import/souq-al-sham-initial`, HEAD `0db73e6`, değişiklik 0. Bu aşamaların hiçbir dosyası kopyalanmadı |
| **GitHub** | `main` `e34409a`, `import/souq-al-sham-initial` `0db73e62…`; değişmedi |

**Bu aşamada olan bir yan etki (düzeltildi):** Test sayılarını almak için çalıştırdığım `vitest --reporter=json`, depo içinde izlenmeyen bir dosya oluşturdu: `apps/api/.vitest/json/output.json`, 16:13:23. Dosyanın bu oturumda oluştuğunu zaman damgasıyla doğruladım ve sildim. Sonrasında manifest evreninde yalnız yukarıdaki raporlar eksik kaldı.

---

## 6. Önceki raporlardaki hatalar ve düzeltmeleri

| Rapor | Hatalı / eksik ifade | Düzeltme |
|---|---|---|
| `M3_PREP_STATUS_REVIEW.md` §5.1 | D-03 G0 maddesi olarak sayıldı | D-03 G0 koşulu değil, Faz 0 ön koşulu (`PHASE_00.md:14`) |
| `M3_PREP_STATUS_REVIEW.md` §5.2 G-a | "Koşullar 1–5 karşılanmış; kaydetmeye hazır"; "Tek eksik sahibin kendi kararı" | G0 koşulları karşılanmış; kayıt ayrıca D-39 onayı ve güncel öneri metni gerektirir; G0 kaydı M3'ü başlatmaya yetmez (§1.4) |
| `M3_PREP_FINAL_REPORT.md` §6 tablosu | G0: "Kayda hazır" | §1.4'teki hüküm |
| `M3_PREP_FINAL_REPORT.md` §2, §4 madde 11 | "manifestte kayıtları yok" | Ayrıca **2 mevcut kaydın hash'i uyumsuz**; manifest doğrulaması artık geçmiyor (§5.1) |
| `E06_SECURITY_REVIEW_CHECKLIST.md` §3 F1 | "Düzeltildi" | "Kaynakta değiştirildi; insan onayı bekliyor; dalda yok; manifestle uyumsuz" |
| `E06_SECURITY_REVIEW_CHECKLIST.md` §4 madde 1 | `cors.test.ts (14)` | 14 `it` tanımı, **30 test durumu** (`it.each` dahil) |
| `E06_SECURITY_REVIEW_CHECKLIST.md` | 12 bulgu | pg `detail` sızıntısı eksikti → **E06-F13** |
| `E06_SECURITY_REVIEW_CHECKLIST.md` F4 | pg mesajının parola içerebileceği ima edildi | Yoklamadaki "password" metni betiğin kendi örneğiydi; gerçek pg mesajları için doğrulanmadı |
| `E03_TECHNICAL_REVIEW_PACKAGE.md` E03-D4 | "Genişlet/daralt kuralı … belgelenmeli" | Kural zaten belgeli (`DEPLOYMENT.md:28`); ciddiyet düşük |
| `E03_TECHNICAL_REVIEW_PACKAGE.md` E03-D6 | "`expires_at` için temizleme işi" eksik gibi | Temizleme işi planlı (`ARCHITECTURE.md:163`) |
| `E03_TECHNICAL_REVIEW_PACKAGE.md` | Ciddiyet derecesi yoktu | §4'te eklendi |

Bu dört rapor değiştirilmedi. İstenirse, onay sonrası bu tabloya göre güncellenebilir.

---

## 7. Gerçek durum (kanıta dayalı)

| Alan | Durum | Kanıt | Eksik koşul | Sorumlu |
|---|---|---|---|---|
| G0 | **Kaydedilmedi.** Belgelenmiş koşulları (D-00, D-16, D-19, R-22) karşılanmış | §1.2 | Sahip kararı; kilitli 2 belge için D-39 onayı; güncel kayıt metni | Sahip |
| E-02 / CI | **Açık** | Gerçek CI çalışmadı; `main` birleştirmesi yok | Actions + SHA-256 denemesi (onay), CI yeşil kanıtı | Sahip (onaylar) |
| E-03 | **Açık.** Kod yok; inceleme paketi tasarım düzeyinde | §4; `E03_DB_REVIEW_CHECKLIST.md` | Grup B başlangıç kararı; PostgreSQL test ortamı; bağımsız incelemeci; 11 bulgu için karar | Sahip + bağımsız incelemeci |
| E-06 | **Açık.** 13 bulgu (1'i kaynakta değiştirildi ama onaylanmadı; 1'i yeni) | §3 | İnsan güvenlik incelemesi ve kaydı; F1/F13 ve `err.code` kararı | İncelemeci; kapatma sahipte |
| M3 | **Başlatılmadı** | — | G0 kaydı; E-03 düzeni; E-06 zamanlaması; ayrı başlatma onayı; (kabul için) CI ve entegrasyon testleri | Sahip |

## 8. Sahipten beklenen kararlar (bu raporda verilmedi)

1. Logger `err.code`: seçenek E mi, başka bir seçenek mi; E06-F13 aynı değişiklikte mi?
2. E06-F1 değişikliğinin kaynakta kalıp kalmayacağı (geri alınabilir: önceki sürüm GitHub dalında).
3. Manifest: 2 uyumsuz kayıt ve 5 yeni rapor için güncelleme ve aktarım durumu.
4. Önceki 4 raporun §6'ya göre düzeltilmesi.
5. `packages/money` kapsam betiği zaman aşımı: `beforeAll` ısınması önerisi.
6. G0 kaydı ve kayıt metni (D-39 onayıyla).
