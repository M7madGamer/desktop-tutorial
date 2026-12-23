# M3 Öncesi — Karar Öncesi Teknik Tasarım

> Tarih: 2026-12-23 · Hazırlayan: kodlama asistanı (insan incelemesi değildir). **Yalnız analiz.**
> Kod, test, yapılandırma, manifest ve D-39 belgeleri değiştirilmedi. G0 kaydedilmedi; E-03 ve E-06 açık; M3 başlamadı. Commit/push yok.
> Bütün denemeler depo dışında yapıldı (`/tmp/claude-0/s/073357104978/scratchpad/e07/`) ve sonra silinen geçici bir PostgreSQL 16.15 örneğiyle çalıştı. Kurulu `main` kümesine dokunulmadı.

## 0. Önceki raporlara üç önemli düzeltme

| Önceki ifade | Gerçek |
|---|---|
| "PostgreSQL entegrasyon testleri hiçbir ortamda çalışmadı; bu ortamda çalıştırılamıyor" | Docker servisi yok, ama **yerel PostgreSQL 16 ikilileri var**. Mevcut 4 entegrasyon testi 2026-12-23'te geçici örneğe karşı **4/4 geçti**. Bu CI kanıtı değildir; `pnpm verify` bu testleri hâlâ atlıyor |
| E06-F13: sorun PostgreSQL `detail` alanı | Sorun daha geniş: **drizzle hataları parametreleri (parola dahil) `message`, `stack` ve `params` alanlarında** taşıyor (§1.1) |
| E06-F2: `instance` değişikliği sözleşme etkisi taşır | `API_CONTRACTS.md` §1: "`instance` is the request path". Sorgu dizgesi **bugün sözleşmeye aykırı** (§2) |

---

## 1. Logger tasarımı (E06-F1, F13 ve `err.code`)

### 1.1 Kanıt: bugünkü logger ne sızdırıyor

Gerçek hata nesneleri `pg` 8 ve `drizzle-orm` 0.45 ile üretildi, mevcut `createLogger` ile `logger.error({ err })` yapıldı:

| Senaryo | SQLSTATE | Sızan alanlar |
|---|---|---|
| Benzersizlik ihlali | 23505 | `detail` (telefon) |
| CHECK ihlali | 23514 | `detail` — **bütün satır**: e-posta, parola |
| NOT NULL ihlali | 23502 | `detail` — bütün satır: parola |
| Geçersiz girdi | 22003 | `message`, `stack` (girilen değer) |
| Tetikleyici `RAISE` | P0001 | `message`, `stack`, `detail`, `hint` |
| **drizzle sorgu hatası** | (cause: 23505) | `message`, `stack`, `params` — **telefon ve parola** |
| FK, uzunluk, sözdizimi, bağlantı | 23503, 22001, 42601, ECONNREFUSED | Denenen örneklerde sızıntı yok |

Ayrıca ölçülen yollar:

| Yol | Bulgu |
|---|---|
| body-parser hatası | `err.body` **ham istek gövdesini** taşıyor ve loglanıyor (parola sızdı). Bugünkü `errorHandler` bilinen türleri loglamadan yanıtlıyor; bilinmeyen tür 500 dalında loglanır |
| Mesajsız `logger.error({ err })` / `logger.error(err)` | Pino `msg` alanına `err.message`'ı kopyalıyor; serializer bunu **engellemiyor** |
| `pino-http` | Kendi `err` serializer'ı üst logger'ınkini **eziyor**: `req.log.error` ve `res.err` yolları sızdırıyor |
| `logger.child({ … })` | Child alanları `formatters.log`'dan geçmiyor |
| Yakalanmayan hata | Node'un varsayılan çıktısı `detail` alanını stderr'e yazıyor (Pino dışında) |

### 1.2 Serializer ve redaction sırası (ölçülmüş)

1. `formatters.log` (birleştirme nesnesi; `err` henüz ham `Error`).
2. `serializers.<anahtar>` — üst logger'da **ham `Error` alır**.
3. `redact` — serializer'ın **çıktısına** uygulanır.
4. `msg` — mesaj verilmemişse `err.message`'dan alınır (1–3'ten bağımsız).

`pino-http` için: `wrapSerializers` varsayılanı (`true`) ile özel serializer ham hatayı değil ön-işlenmiş nesneyi alır ve bilgi kaybolur (`type: "object"`). `wrapSerializers: false` gerekir. O durumda **`res` serializer'ı da verilmelidir**; verilmezse ham `ServerResponse` (yanıt başlık metni dahil) loglanır (denemede sorgu jetonu sızdı).

### 1.3 Önerilen tasarım: allow-list

Kara liste (alan adıyla maskeleme) yeni alanları kaçırır. Hatalar için **yalnız izinli alanlar** yazılır:

| Alan | Kural |
|---|---|
| `type` | Sınıf adı (`DatabaseError`, `DrizzleQueryError`, …) |
| `errCode` | Node kodları açık listeden; SQLSTATE: 5 karakter **ve** bilinen sınıf (`08 22 23 25 28 3D 3F 40 42 53 54 55 57 58 P0 XX`); diğer her şey `"OTHER"` |
| `constraint`, `table`, `column`, `routine`, `syscall` | Yalnız tanımlayıcı biçimindeyse (`[A-Za-z_][A-Za-z0-9_]{0,62}`) |
| `stack` | Yalnız `at …` satırları. Başlık, mesajın kendisiyle kesilir; mesaj yığında bulunamazsa yığın hiç yazılmaz (sahte `at` satırı enjeksiyonuna karşı) |
| `cause`, `errors` | Aynı kurallarla özyinelemeli; derinlik 3, döngü koruması, `AggregateError` için 5 öğe |
| `message`, `detail`, `hint`, `where`, `query`, `params`, `body` ve diğerleri | **Yazılmaz** |

Diğer parçalar: `serializers.err/req/res` hem üst logger'da hem `pinoHttp` seçeneklerinde; `wrapSerializers: false`; `hooks.logMethod` ile mesajsız çağrıda sabit `msg`; `formatters.log` ile iç içe maskeleme (§3); child binding'lerine kişisel veri konmaması kuralı.

**Kod için "biçim denetimi" değil açık liste gerekçesi:** yalnız 5 karakter denetimi, 5 haneli bir doğrulama kodunu geçirir (önceki aşamada ölçüldü). Burada yalnız **hata nesnesinin** `code`'u okunur, sınıf listesiyle sınırlanır ve `errCode` adıyla yazılır; `*.code` maskesi yerinde kalır. Kalan risk: bir kütüphanenin `err.code`'a bilinen sınıfla başlayan 5 karakterlik gizli değer koyması (düşük).

### 1.4 Prototip sonucu (gerçek hatalarla)

- 14 hata senaryosu (23505, 23514, 22003, P0001, drizzle, ECONNREFUSED, 55P03, 57014, sahte yığın satırı, sonradan değiştirilen mesaj, iç içe cause, AggregateError, `Error` olmayan değer, döngü): **0 sızıntı**.
- `errCode`, `constraint`, `table` ve drizzle için `cause.errCode: "23505"` korunuyor.
- Birleşik yapılandırma (`pino-http` + derin nesne içindeki hata + `Authorization`, `Referer`, sorgu): 5 log satırında 0 sızıntı.

### 1.5 Gerçek PostgreSQL hatalarıyla test senaryoları (yazılmadı)

Yeni dosya önerisi: `apps/api/test/log-errors.test.ts` (veritabanısız, kaydedilmiş biçimde hata nesneleriyle) ve `apps/api/test/log-errors.integration.test.ts` (`TEST_DATABASE_URL` varken).

| # | Senaryo | Beklenen |
|---|---|---|
| T1 | 23505 | `errCode`, `constraint`, `table` var; telefon hiçbir yerde yok |
| T2 | 23514 / 23502 | Satır içeriği yok |
| T3 | 22003 (mesajda değer) | Değer `msg`, `stack` dahil yok |
| T4 | P0001, `detail`/`hint` ile | Yalnız `errCode: "P0001"` |
| T5 | drizzle sarmalı | `params`/`query`/mesaj yok; `cause.errCode` var |
| T6 | 40P01, 40001, 55P03, 57014 | Kod korunur |
| T7 | ECONNREFUSED | `errCode`, `syscall` var; bağlantı dizgesi yok |
| T8 | Mesajsız `error(err)` | `msg` sabit |
| T9 | `req.log.error` ve `res.err` | Aynı kurallar |
| T10 | Bilinmeyen body-parser türü | `body` yok |

### 1.6 Bedel, risk, etkilenen dosyalar

- **Teşhis kaybı:** hata mesajları artık loglanmaz (ör. `TypeError` metni). Sınıf, kod ve yığın kalır. Mesajı "güvenli sınıflar" için açmak önerilmiyor: yerleşik hata mesajları da değer içerebilir.
- `address`/`port` (ağ bilgisi) prototipte yazılmadı; istenirse `port` eklenebilir.
- **Dosyalar:** `apps/api/src/lib/logger.ts`, yeni `lib/serializers.ts`, `apps/api/src/app.ts` (`pinoHttp` seçenekleri; "SECURITY REVIEW PENDING" bölgesine yakın), yeni testler.
- **Mevcut testler:** `redaction.test.ts` ilk testi `req.headers.authorization === "[REDACTED]"` bekliyor. `req` serializer'ı bu iki başlığı maskeli olarak tutarsa test **değişmeden** geçer (öneri). Mevcut testler prototipe karşı **çalıştırılmadı**.
- Bugünkü `*.code` değişikliği bu tasarımla uyumlu; `errCode` eklenince yan etkisi giderilir.

**Onaylamanız gerekenler:** (K1) allow-list yaklaşımı ve mesajların loglanmaması; (K2) SQLSTATE sınıf listesi; (K3) uygulama izni. İnsan güvenlik incelemesi (E-06) gerekir.

---

## 2. E06-F2: sorgu parametreleri

**Kanıt:** `pino-http` varsayılan `req` serializer'ı `url`, **ayrıca `query` ve `params` alanlarını**, bütün başlıkları (`Referer` dahil; yalnız `authorization`/`cookie` maskeli) ve `remoteAddress` yazıyor. `errorHandler.ts:25, 67, 79, 88` `instance: req.originalUrl` gönderiyor.

**Sözleşme:** `API_CONTRACTS.md` §1 — "`instance` is the request path." Sorgu dizgesini çıkarmak **sözleşme değişikliği değil, uyum düzeltmesidir**. Alan adı ve tipi aynı kalır.

**Öneri**

| Yer | Değişiklik |
|---|---|
| `errorHandler.ts` (4 yer) | `instance` = `req.originalUrl.split("?")[0]` (`req.path` alt router'da göreli olduğu için kullanılmamalı) |
| `req` serializer | `id`, `method`, `path` (sorgusuz), izinli başlıklar (`user-agent`, `content-type`, `content-length`) + maskeli `authorization`/`cookie`. `query`, `params`, `referer` yazılmaz |
| Test | `?token=…` isteğinde log ve `instance`'ta jeton yok |

**Risk:** sorguya bağlı hataların teşhisi zorlaşır; gerekirse ileride rota başına izinli parametre adları eklenir. Yol parametreleri (`/orders/:orderNumber`) loglanmaya devam eder; kişisel veri yola konmamalı.

**Dosyalar:** `errorHandler.ts`, `lib/serializers.ts`, test. Belge değişikliği gerekmez.

**Onay:** (K4) uygulama; (K5) `remoteAddress` ve `user-agent` loglanacak mı (kişisel veri; EXT-LEGAL-03 doğrulanmamış).

---

## 3. E06-F3: iç içe maskeleme

**Ölçüm:** aynı nesne (4 seviyeye kadar, 10 öğeli dizi), 3 000 ısınma + 5×20 000 log, medyan. Bu makinede, sentetik yük; mutlak değerler taşınmaz.

| Strateji | µs/log | Sızan | Not |
|---|---|---|---|
| Maskeleme yok | 2,6 | hepsi | Taban |
| A — bugünkü `*.x` | 5,7 | hepsi (derin) | Yalnız 1 seviye |
| B — `*.x`, `*.*.x`, `*.*.*.x` | 23,1 | 1 (5. seviyedeki e-posta) | En yavaş ve eksik |
| **C — özyinelemeli gezinme (`formatters.log`)** | **7,0** | yok | Girdi değişmiyor; derinlik 6, dizi 50, döngü koruması |

D — "gövde nesnesi hiç loglanmaz" kuralı: maliyetsiz ama yalnız disipline dayanır (bugün `SECURITY.md` §2.7 zaten istiyor).

**Öneri:** C + D birlikte. C güvenlik ağıdır, D asıl kural.

**C'nin sınırları (ölçülen):** child binding'leri kapsamaz; `err`/`req`/`res` anahtarları atlanmalı (kendi serializer'ları var; gezinme `res` nesnesini bozar); iç içe `Error` değerleri güvenli serializer'a verilmeli (prototipte yapıldı). Alan adı tabanlıdır: beklenmedik adla (`msisdn`) gelen veri yine sızar. Serbest metin (`msg`, string değerler) taranmaz.

**Onay:** (K6) C + D ve anahtar listesi: `password token idToken phone address email details detail code authorization cookie params query body hint where`.

---

## 4. E-03 D1, D5, D6: gerçek PostgreSQL entegrasyon test planı

**Ortam:** geçici örnek (bu makinede `initdb`), CI'da servis konteyneri. Her dosya kendi veritabanını kurar ve siler. Roller küme genelindedir; testler rol adlarını çakışmayacak biçimde kurmalı. Gerçek veri yok.

### 4.1 Ön doğrulama (bu aşamada `psql` ve `pg` ile ölçüldü)

| Gözlem | Sonuç | Plana etkisi |
|---|---|---|
| Sahip olmayan rol: `DISABLE TRIGGER`, `session_replication_role`, `TRUNCATE` | Üçü de reddedildi | D1 testleri mümkün |
| Sahip, sonradan yarattığı tabloda uygulama rolüne yetki vermezse | `permission denied` (güvenli varsayılan) | Grant eksikliği testle yakalanmalı |
| Yeni fonksiyonda `EXECUTE` | Uygulama rolü **varsayılan olarak çalıştırabiliyor** (`PUBLIC`) | `REVOKE EXECUTE … FROM PUBLIC` / `ALTER DEFAULT PRIVILEGES`; `SECURITY DEFINER` fonksiyonlar için zorunlu |
| Sahip `TRUNCATE` | Satır tetikleyicisi **çalışmadı**, tablo boşaldı | D2: `BEFORE TRUNCATE` tetikleyicisi kararı |
| İki oturum ters sırada kilit | Biri `40P01` | D5 |
| READ COMMITTED: bekleyen koşullu güncelleme | Commit sonrası satırı yeniden denetledi, `rowCount 0` | Koşullu güncelleme yaklaşımı doğrulandı |
| REPEATABLE READ | `40001` | D5 |
| Aynı idempotency anahtarı, ilk işlem açık | İkinci `INSERT … ON CONFLICT DO NOTHING` **bekliyor** (409 dönmüyor) | **D6 tasarım sorusu** |
| İlk işlem geri alınırsa | Bekleyen ekliyor | |
| `lock_timeout` ile | `55P03` | 409'a çevrilebilir |

### 4.2 Testler

| ID | Test | Geçme ölçütü |
|---|---|---|
| D1-1 | `app_runtime` hiçbir ilişki/fonksiyonun sahibi değil (`pg_class.relowner`, `pg_proc.proowner`) | 0 satır |
| D1-2 | Süper kullanıcı, `CREATEROLE`, `BYPASSRLS` değil; `app_migrator` üyesi değil; şemada `CREATE` yok | Hepsi false |
| D1-3 | `app_runtime` ile `DISABLE TRIGGER`, `SET session_replication_role`, `TRUNCATE`, `DROP` | Hepsi reddedilir |
| D1-4 | Değişmez tablo listesi: `UPDATE`/`DELETE` yetkisi yok (`has_table_privilege`) | false |
| D1-5 | Sahip olarak `UPDATE`/`DELETE` → tetikleyici | `55000` |
| D1-6 | Şemadaki **her** tablo beklenen yetki matrisinde | Listede olmayan tablo testi düşürür |
| D1-7 | Fonksiyonlarda `PUBLIC` `EXECUTE` yok (izinli liste hariç) | 0 |
| D5-1 | Zorlanmış kilitlenme: `withTransaction` yeniden dener ve başarır | Tek nihai etki |
| D5-2 | Sürekli `40001`/`40P01` | En fazla 3 yeniden deneme, sonra hata (`ARCHITECTURE.md` §5) |
| D5-3 | Yeniden denenmeyen kod (23505) | 1 deneme |
| D5-4 | Yeniden denemede outbox satırı | Tam 1 |
| D5-5 | Stok koşullu güncellemesi: N eşzamanlı alıcı, stok K | Tam K başarı, `reserved ≤ on_hand` |
| D5-6 | İstemci iptali / hata sonrası havuz | Açık işlem kalmaz |
| D6-1 | Aynı anahtar, eşzamanlı 2 istek | İş 1 kez; diğeri `409 REQUEST_IN_PROGRESS` veya kayıtlı yanıt |
| D6-2 | Aynı anahtar, farklı gövde | `422 IDEMPOTENCY_KEY_REUSED` |
| D6-3 | Tamamlanan anahtar tekrar | Kayıtlı durum ve gövde; yan etki yok |
| D6-4 | İşlem hata verirse | Anahtar takılı kalmaz |
| D6-5 | Süreç ortada ölürse (`pg_terminate_backend`) | Belgelenen kurtarma davranışı |
| D6-6 | Farklı `scope`, aynı anahtar | Bağımsız |

Eşzamanlılık testleri `sleep` yerine `pg_stat_activity` / `pg_locks` ile "bekliyor" durumunu doğrulamalı.

**D6 tasarım sorusu (kodlamadan önce karar):** anahtar (a) iş işlemiyle **aynı** işlemde eklenirse çökme güvenli ama ikinci istek bekler; `lock_timeout` + `55P03 → 409` gerekir. (b) Ayrı, önce commit edilen işlemde eklenirse 409 hemen döner ama `in_progress` takılabilir, kurtarma kuralı gerekir. **Öneri: (a) + `lock_timeout`** (`API_CONTRACTS.md` §1 davranışını korur).

**Risk:** plan henüz olmayan M3 koduna dayanır; sağlayıcıya özgü roller (D-08) test edilemez. **Dosyalar (M3'te):** `apps/api/test/db/*.test.ts`, migration'lar. **Onay:** (K7) plan, D6 (a)/(b), test ortamı (yerel geçici örnek + ileride CI).

### 4.3 Yeni bulgu: E06-F14 / E03 — havuzda hata dinleyicisi yok

**Kanıt:** `db/client.ts` `pool.on("error")` kaydetmiyor. Boştaki bağlantı `pg_terminate_backend` ile kesilince süreçte `uncaughtException` (`57P01`) oluştu. Üretimde veritabanı yeniden başlatması veya ağ kopması **API sürecini düşürür**; Node çıktısı hata alanlarını Pino dışında yazar (`main.ts`'te `uncaughtException` işleyicisi de yok).
**Öneri:** `pool.on("error", …)` ile güvenli loglama; `uncaughtException`/`unhandledRejection` için güvenli logla çıkış. **Dosyalar:** `db/client.ts`, `main.ts`, test. **Ciddiyet:** yüksek (erişilebilirlik). **Onay:** (K8) uygulama.

---

## 5. `packages/money test:coverage` zaman aşımı

**Kanıt:** betik aralıklı düşüyor (kopyada 3 çalıştırmanın 2'si; `TestTimeoutError 5000ms`). Sebep: her TypeScript projesinin ilk tip bilgili lint'i programı kuruyor ve bu maliyet testin içinde kalıyor. `lint-guards.test.ts`'te `beforeAll` yalnız `ESLint` nesnesini yaratıyor.

**Denemeler (yalnız geçici kopyada; kopya sonra silindi):**

| Deneme | Sonuç |
|---|---|
| Tek `beforeAll` içinde 4 projenin ısınması (RTL guard kalıbının birebir uygulanışı) | **Başarısız:** 9,6–15,8 sn; 8 çalıştırmanın 6'sı `HookTimeoutError` (10 sn) |
| **Proje başına ayrı `beforeAll`** | 8/8 normal, 4/4 CPU yükü altında: **133/133**, kapsam **164/164 ifade, 126/126 dal (%100)** |

En yavaş kanca `apps/web`: 4,6–5,6 sn (normal), 6,9 sn (yük) / 10 sn sınırı.

**Neden zayıflatma değil:** test adları, beklentiler, zaman aşımı değerleri, kapsam yapılandırması (`include: src/**`, eşik %100) aynı. Isınma sonucu doğrulanmıyor; ölümcül hata verirse dosya görünür biçimde düşüyor.

**Öneri (yalnız `packages/money/test/lint-guards.test.ts`):** mevcut `beforeAll`'dan sonra, `packages/money/src/money.ts`, `packages/contracts/src/money.ts`, `apps/api/src/app.ts`, `apps/web/app/money.ts` için birer `beforeAll` (boş metni lint'le; sonuç yoksa veya `fatal` varsa hata at). Denenen sürüm: `/tmp/claude-0/s/073357104978/scratchpad/e07/lint-guards.proposed.ts`.

**Risk:** çok yavaş makinede `web` kancası 10 sn'yi aşabilir (görünür hata). `test:coverage` `pnpm verify` içinde değil; eklenmesi ayrı karar. **Onay:** (K9) test dosyası değişikliği; (K10) `verify`'a ekleme (öneri: ayrı adımda).

---

## 6. G0: güncel kayıt önerisi (UYGULANMADI)

`G0_DOC_CHANGE_PROPOSAL.md`'nin yerine geçen metin; o dosya değiştirilmedi.

**İlke: G0 kaydı M3 (Faz 0) başlangıç izni değildir.** Eski öneri Faz 0'ı "In progress" yapıyordu; bu ikisini karıştırıyor.

### 6.1 Koşullar

D-00, D-16, D-19 karşılanmış; R-22 pilot için kabul edilmiş (`OPEN_QUESTIONS.md` "What blocks D-00"). Açık tek G0 koşulu: sahibin kaydı.

### 6.2 `PROJECT_STATUS.md` 🔒

| Yer | Önerilen metin |
|---|---|
| Overall stage | "D-00 approved (2026-12-05); **G0 recorded as complete (YYYY-MM-DD, owner)**; Phase 0 **not started** — it needs a separate owner permission. Not production readiness, legal compliance or going live." (R-23 cümlesi kalır) |
| Application code | "Pre-G0 work under owner approvals: demo storefront (`apps/web`, demo data only), API skeleton, admin skeleton, `packages/money`, `contracts`, `config`, `i18n`, `ui`. It is not counted as Phase 0 acceptance. Nothing is deployed; no real user, order or payment data." |
| Repository | Mevcut yerel depo cümleleri + "Code hosting (owner, 2026-12-22): GitHub, private repository `M7madGamer/MyStore` (SHA-256, free plan). Two import commits pushed to branch `import/souq-al-sham-initial`; `main` unchanged; not merged. Provider terms unverified (EXT-INFRA-06)." |
| G0 satırı | "**Complete** (YYYY-MM-DD, owner): D-00 approved, D-16 and D-19 answered, R-22 accepted for the pilot. Does not start Phase 0 and does not cover production, legal compliance or going live; R-23 stays open (G5)." |
| Phase tracker, Faz 0 | **Değişmez** ("Not started") |
| Known blockers 2 | "G0 recorded (YYYY-MM-DD). Phase 0 waits for the owner's permission. Human reviewers for migrations (before acceptance) and for the API/CORS skeleton are not named." |
| Known blockers 5 | "Repository chosen and import branch pushed. CI (P0-15) is not running; local `pnpm verify` is an interim check and is not CI." |
| Change log | "YYYY-MM-DD · G0 recorded as complete by the owner. Phase 0 not started." |

### 6.3 Diğerleri

| Belge | Önerilen |
|---|---|
| `OPEN_QUESTIONS.md` 🔒 `:4`, `:9` | "Gate G0 was recorded as complete by the owner on YYYY-MM-DD. Phase 0 has not started." |
| `EXTERNAL_DEPENDENCIES.md` 🔒 `:38` | "(2026-12-22: GitHub, private repository `M7madGamer/MyStore`, free plan; branch protection not available on this plan)"; durum **Unverified** kalır |
| `docs/README.md` `:5` | "G0 recorded on YYYY-MM-DD; Phase 0 not started." |
| `phases/PHASE_00.md` `:3` | "NOT STARTED · G0 recorded YYYY-MM-DD · awaiting owner permission" |

**M3 başlangıç izni (ayrı kayıt, G0'dan sonra):** kapsam (Grup B dahil mi), incelemeci olmadan başlanıp başlanmayacağı, E-06 zamanlaması.

**Risk:** belgeler kilitli; uygulamadan önce hash ve fark yedeği gerekir. **Onay:** (K11) G0 kararı ve tarihi; (K12) üç kilitli belge için D-39 onayı.

---

## 7. Manifest (değiştirilmedi; SHA-256 `c5c13b6e…`)

### 7.1 Hash uyuşmazlıkları

| Dosya | Manifest | Kaynak | Bayt |
|---|---|---|---|
| `apps/api/src/lib/logger.ts` | `a12e46e57e6fa33b…` | `8b9bc386b6628d83…` | 673 → 976 |
| `apps/api/test/redaction.test.ts` | `05c5cfdeb9daa9f9…` | `38d0e5c767487a67…` | 1925 → 2843 |

### 7.2 Listede olmayan dosyalar ve öneri

| Dosya | Öneri | Gerekçe |
|---|---|---|
| `M3_PREP_STATUS_REVIEW.md` | AKTARILACAK | Denetim izi; hatalı ifadeleri `M3_PREP_REASSESSMENT.md` §6'da düzeltilmiş |
| `E03_TECHNICAL_REVIEW_PACKAGE.md` | AKTARILACAK | Bağımsız incelemecinin göreceği paket |
| `E06_SECURITY_REVIEW_CHECKLIST.md` | AKTARILACAK | Aynı |
| `M3_PREP_FINAL_REPORT.md` | AKTARILACAK | Denetim izi |
| `M3_PREP_REASSESSMENT.md` | AKTARILACAK | Önceki dördünün düzeltmeleri; onlarsız yanıltıcı |
| `M3_PREP_FINAL_DECISIONS.md` (bu) | AKTARILACAK, sizin kararlarınızdan sonra | Güncel durum |
| `M3_TRANSFER_FINAL_VERIFICATION.md` (listede, KARARSIZ) | **Değişmesin** | Aktarmama kararınız geçerli |

**Aktarmadan önce dikkat:** bu raporlar, **henüz düzeltilmemiş güvenlik açıklarını** (§1, §4.3) ayrıntılı anlatıyor. Depo özel ve kod dağıtılmadığı için risk düşük; depo herkese açılacaksa veya başkaları eklenecekse yeniden değerlendirilmeli. Raporlarda gerçek kişisel veri yok (örnek değerler uydurma).

**Kod dosyaları:** `logger.ts` ve `redaction.test.ts` için öneri: §1 kararından sonra tasarımla **birlikte** aktarılsın; dal o zamana kadar eski sürümde kalsın. Ayrı aktarılırsa `err.code` yan etkisi dala taşınır.

**Onay:** (K13) manifest güncellemesi ve yukarıdaki durumlar; commit/push ayrıca.

---

## 8. Onay listesi

| # | Karar | Öneri |
|---|---|---|
| K1 | Hata logunda allow-list; mesaj loglanmaz | Evet |
| K2 | SQLSTATE sınıf listesi ve `errCode` | Evet |
| K3 | Logger tasarımını uygulama izni | Evet, E-06 incelemesine açık kalarak |
| K4 | Sorgusuz `instance` ve `req` serializer | Evet (sözleşme uyumu) |
| K5 | `remoteAddress` / `user-agent` logu | Yazılmasın; rate limiting tasarımında yeniden |
| K6 | Özyinelemeli maskeleme + gövde loglamama | Evet |
| K7 | E-03 test planı; D6 (a) | Evet |
| K8 | Havuz ve süreç hata işleyicileri | Evet, öncelikli |
| K9 | Proje başına `beforeAll` | Evet |
| K10 | `test:coverage`'ı `verify`'a ekleme | Sonra |
| K11–K12 | G0 kaydı; D-39 onayı | Sizin kararınız |
| K13 | Manifest güncellemesi | K3'ten sonra |

**Önerilen sıra:** K8 → K3/K4/K6 (tek değişiklik) → K9 → K13 → G0 → ayrı M3 izni.

## 9. Bu raporun sınırları

- Prototipler proje kodu değil; mevcut test paketi onlara karşı çalıştırılmadı.
- Sızıntı taraması bilinen örnek değerleri aradı; "0 sızıntı" denenen senaryolar içindir.
- `express`'in başlıklar gönderildikten sonraki varsayılan hata yazdırması (`next(err)` yolu) ölçülmedi.
- Yönetilen bir PostgreSQL sağlayıcısında deneme yapılmadı.
