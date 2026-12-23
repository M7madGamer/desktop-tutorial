# M3 Öncesi — Uygulama Planı (UYGULANMADI)

> Tarih: 2026-12-23 · Hazırlayan: kodlama asistanı (insan incelemesi değildir).
> **Yalnız plan.** Kod, test, yapılandırma, manifest ve D-39 belgeleri değiştirilmedi. G0 kaydedilmedi; E-03 ve E-06 açık; M3 başlamadı. Commit/push yok.
> Esas alınan sahip kararları: K1, K2 (allow-list), K4, K5 (sorgu, Referer, remoteAddress, user-agent loglanmaz), K7 (test planı, D6-A), K9 (proje başına `beforeAll`, uygulama adayı). K3, K6, K8 için ek inceleme istendi.

## 0. Ek incelemenin sonucu

Depo dışında denemeler yapıldı (`/tmp/claude-0/s/073357104978/scratchpad/e07/` ve `e08/`; geçici PostgreSQL 16 silindi). Önceki tasarımda (`M3_PREP_FINAL_DECISIONS.md`) düzeltilen noktalar:

| # | Önceki | Ölçülen gerçek |
|---|---|---|
| 1 | Maskelenecek anahtarlar tam ad listesi | `phone_e164`, `contact_phone_e164`, `recipient_name` gibi şema adları **kaçıyor**; normalize edilmiş **içerme** eşleşmesi gerekli |
| 2 | Child binding için "kişisel veri konmasın" kuralı | `formatters.log` ve `formatters.bindings` child binding'lerini **kapsamıyor**; `child()` sarmalanmalı |
| 3 | — | `pino-http`, `logger.child({ req })` ile **ham istek nesnesini** veriyor; korumasız gezinme `RangeError` ile çöküyor |
| 4 | Gezinme prototipi | `Date`, `Map`, `URL` değerlerini `{}` yapıyor |
| 5 | — | Express `finalhandler` (başlıklar gönderildiyse) `console.error` ile **mesaj ve `detail`** yazıyor |
| 6 | — | Port doluyken süreç "api listening" yazıp **çıkış 0** ile kapanıyor |
| 7 | — | İşlemdeki (checked-out) `pg` bağlantısı kopunca `uncaughtException`; `pool.on("error")` bunu **yakalamaz** |
| 8 | Önerilen sıra: önce K8 | **Önce logger.** Havuz hatası `err.client` taşıyor (user, host, database); güvenli serializer olmadan loglanırsa bunlar yazılır. Parola yazılmadı (ölçüldü: numaralandırılamaz) |

## 1. Uygulama sırası ve ortak kurallar

| Adım | İçerik | Karar | Bağımlı |
|---|---|---|---|
| A0 | Temel çizgi ve yedek | — | — |
| A1 | Hata serializer'ı ve SQLSTATE listesi | K1–K3 | A0 |
| A2 | İç içe maskeleme ve child bindings | K6 | A1 |
| A3 | `req`/`res` serializer, `instance`, `pino-http` | K3–K5 | A1 |
| A4 | Express yedek yolu (`headersSent`) | K8 | A1 |
| A5 | Havuz, süreç hataları, dinleme hatası, kapanış | K8 | A1 |
| B | `packages/money` `beforeAll` | K9 | bağımsız |
| C | D1, D5, D6 testleri | K7 | **M3 izni** |

**Her adımda:** önce başarısız olan test, sonra değişiklik, sonra ilgili paket testleri; adım sonunda rapor. Mevcut testler gevşetilmez veya silinmez.

**A0 — Temel çizgi ve geri alma (her adımın geri alma yöntemi buna dayanır).** Kaynak ağaçta `apps/` git'te izlenmiyor; `git revert` **kullanılamaz**.
- Teknik çözüm: değiştirilecek dosyaların kopyası ve SHA-256 listesi depo dışında bir arşive alınır ve size teslim edilir (geçici alan silinebilir).
- Bugünkü hash'ler (ilk 16): `logger.ts 8b9bc386b6628d83`, `app.ts 7b196e378cb1505a`, `main.ts 0d450bb8e8b84235`, `db/client.ts c7e85fe801792077`, `errorHandler.ts a824a41f431a43d6`, `redaction.test.ts 38d0e5c767487a67`, `lint-guards.test.ts 9a58ded48ef9c7f2`.
- Güvenlik gerekçesi: geri dönülemeyen değişiklik olmamalı. Test: arşivden açıp `sha256sum -c`. Başarı: hepsi OK. Geri alma: gerekmez.
- Not: GitHub dalındaki sürümler yedek yerine geçmez (`logger.ts` ve `redaction.test.ts` farklı).

---

## A1. Hata serializer'ı ve SQLSTATE listesi

### Teknik çözüm
Yeni `apps/api/src/lib/serializers.ts` içinde `safeError(err)`. **Yalnız** şu alanları üretir:

| Alan | Kural |
|---|---|
| `type` | `constructor.name`; `Error` değilse `typeof` |
| `errCode` | Aşağıdaki kurallar |
| `reason` | Kütüphanenin **bilinen sabit** mesajı birebir eşleşirse sabit anahtar: `Connection terminated unexpectedly`, `Connection terminated`, `timeout exceeded when trying to connect`, `Connection terminated due to connection timeout`. Bu hataların kodu yok; bu alan olmadan teşhis edilemezler |
| `constraint`, `table`, `column`, `routine`, `syscall` | Yalnız `^[A-Za-z_][A-Za-z0-9_]{0,62}$` |
| `stack` | Yalnız `at …` satırları, en çok 15; başlık mesajın kendisiyle kesilir; mesaj yığında yoksa hiç yazılmaz |
| `cause`, `errors` | §A1.2 |

`message`, `detail`, `hint`, `where`, `query`, `params`, `body`, `client`, `address` ve diğer her şey yazılmaz.

**A1.1 SQLSTATE ve bilinmeyen kodlar**
- Node kodları (açık liste): `ECONNREFUSED ECONNRESET ETIMEDOUT ENOTFOUND EAI_AGAIN EPIPE EHOSTUNREACH ENETUNREACH EADDRINUSE EACCES`.
- SQLSTATE yalnız **PostgreSQL hata nesnesinde** (`severity` alanı varsa) yorumlanır: 5 karakter `[0-9A-Z]` **ve** sınıf listede.
- Sınıf listesi — iki seçenek:
  - (i) 16 sınıf: `08 22 23 25 28 3D 3F 40 42 53 54 55 57 58 P0 XX` (denenen);
  - (ii) PostgreSQL 16 `errcodes.txt`'teki **43 sınıfın tamamı** (öneri: sınıflar sunucu tanımlı; 16'lık liste `0A`, `34`, `3B`, `F0` gibi gerçek hataları `OTHER` yapar).
- Diğer her değer → `"OTHER"`; `code` yoksa alan yazılmaz. `"OTHER"` görülürse kod listeye **inceleme ile** eklenir; ham değer yazılmaz.
- body-parser için `type` değeri yalnız bilinen listeden (`entity.parse.failed` vb.).

**A1.2 `cause`, `AggregateError`**
- Özyinelemeli aynı kurallar; derinlik en çok 3; döngü koruması; `errors` ilk 5 öğe.
- `Error` olmayan `cause` yalnız `{ type }`.

**A1.3 Kurulum**
- `serializers.err` hem `createLogger`'da hem `pinoHttp` seçeneklerinde (`pino-http` üsttekini ezer).
- `hooks.logMethod`: yalnız nesne/hata verilen çağrıda sabit mesaj (`"log"`); aksi halde Pino `err.message`'ı `msg`'a kopyalar.
- drizzle sorgu logger'ı (`logger: true`) açılmaz.

### Güvenlik gerekçesi
Ölçüldü: bugünkü logger telefon, e-posta ve parolayı `detail`, `message`, `stack`, `params` alanlarından yazıyor. Kara liste yeni alanları kaçırır.

### Test yöntemi (gerçek hata senaryoları)
`apps/api/test/log-errors.test.ts` (veritabanısız; gerçek nesne biçimleri) ve `log-errors.integration.test.ts` (`TEST_DATABASE_URL`):

| # | Senaryo | Kaynak |
|---|---|---|
| E1 | 23505 benzersizlik: `detail` = `Key (phone)=(…)` | pg |
| E2 | 23514 CHECK: `detail` bütün satır | pg |
| E3 | 23502 NOT NULL: `detail` bütün satır | pg |
| E4 | 22003: değer `message` içinde | pg |
| E5 | P0001 `RAISE` (`message`, `detail`, `hint`) | pg |
| E6 | drizzle sarmalı 23505: parametreler `message`/`stack`/`params` | drizzle |
| E7 | 40P01, 40001, 55P03, 57014 | pg |
| E8 | ECONNREFUSED; bağlantı zaman aşımı (`reason`) | pg |
| E9 | İç içe `cause` (3+ derinlik), döngülü `cause`, `AggregateError` | sentetik |
| E10 | Sahte `at` satırlı mesaj; sonradan değiştirilen mesaj; `Error` olmayan fırlatma | sentetik |
| E11 | Mesajsız `logger.error(err)` ve `logger.error({ err })` | — |
| E12 | Bilinmeyen kod (`ZZ999`, `EBUSY`) → `OTHER` | sentetik |

Her testte örnek gizli değerler log'un **tamamında** aranır.

### Başarı ölçütü
E1–E12 geçer; 0 sızıntı; `errCode`, `constraint`, `table`, `cause.errCode` korunur; mevcut 85 test değişmeden geçer.

### Geri alma
`serializers.ts` silinir; `logger.ts` A0 yedeğinden geri konur; hash doğrulanır.

---

## A2. İç içe maskeleme ve child bindings

### Teknik çözüm
`serializers.ts` içinde `sanitize(value)`:
- **Anahtar eşleşmesi:** küçük harf, harf-rakam dışı silinir. Tam eşleşme: `code detail details hint where query params headers url referer cause stack message`. İçerme: `password passwd secret token phone msisdn email address cookie authorization iban accountholder recipient legalname displayname`. `body` listede **değil** (mevcut `redaction.test.ts` ikinci testi `body` nesnesinin korunmasını bekliyor; gövde loglamama kural olarak kalır).
- **Tipler:** iç içe `Error` → `safeError`; `Date` → ISO; `Buffer`/`ArrayBuffer` → `[Binary]`; `Map`/`Set` → tür ve boyut; `URL` → `[URL]`; `bigint` → dizge; `toJSON` uygulanır; fırlatırsa `[Unserializable]`.
- **Sınırlar:** derinlik 6, dizi 50, anahtar 100, döngü koruması. Girdi değiştirilmez.
- **Bağlama:** `formatters.log` (`err`, `req`, `res` atlanır) **ve** `logger.child` + `logger.setBindings` sarmalanır (`req`/`res`/`err` atlanarak). Child'lar kök sarmalayıcıyı miras alır (ölçüldü).
- Mevcut `REDACT_PATHS` savunma katmanı olarak **kalır**.
- **Kural:** `msg` yalnız sabit metin. Şablon dizgesi ve `%s` ile gelen değer **taranmaz** (ölçüldü: sızar). Lint kuralı ayrı yapılandırma kararı.

### Güvenlik gerekçesi
Bugün yalnız 1 seviye ve tam ad. Child binding'leri bütün maskelemeyi atlayabiliyor.

### Test yöntemi
`log-redaction-deep.test.ts`: derin nesne; dizi; `phone_e164`/`recipientName`/`contact_phone_e164`; child, torun child, child'ın child'ı; `setBindings`; `pino-http` içinde `req.log.child`; döngü, fırlatan `toJSON`, `Map`, `URL`, `Buffer`, `Date`; girdinin değişmediği.

### Başarı ölçütü
0 sızıntı; hiçbir girdi süreci veya log çağrısını düşürmez; `Date` okunur kalır; mevcut 3 maskeleme testi değişmeden geçer. **Performans:** aynı kıyas betiğiyle medyan ≤ 15 µs/log. (İlk prototip 7,0; bu genişletilmiş sürüm **ölçülmedi**.)

### Geri alma
`createLogger`'daki `formatters` ve sarmalayıcı kaldırılır; A1 kalır.

### Kalan risk
Anahtar adı tahmin edilemeyen veri (`contact: "+963…"`, `name`) ve serbest metin yakalanmaz. Geniş eşleşme zararsız alanları da gizleyebilir (ör. `tokenCount`, `emailVerified`).

---

## A3. `req`/`res` serializer'ı, `instance`, `pino-http`

### Teknik çözüm
- `req`: `id`, `method`, `path` (`originalUrl ?? url`, `?` sonrası atılır), `headers`: yalnız `content-type`, `content-length`; varsa `authorization`/`cookie` = `"[REDACTED]"` (mevcut test bunu bekliyor). **Yok:** `query`, `params`, `referer`, `user-agent`, `remoteAddress`, `remotePort`.
- `res`: yalnız `statusCode`.
- `pinoHttp({ logger, genReqId, wrapSerializers: false, serializers: { req, res, err } })`. `wrapSerializers` açık kalırsa `safeError` ham hatayı alamaz; kapalıyken `res` serializer'ı **zorunlu** (yoksa ham `ServerResponse` yazılıyor).
- `errorHandler.ts` dört yerde `instance` = `originalUrl`'ün sorgusuz hali (`API_CONTRACTS.md` §1 "request path").

### Güvenlik gerekçesi
Sorgu ve `Referer` jeton taşıyabilir; IP ve `user-agent` kişisel veri (K4, K5).

### Test yöntemi
`?token=…&phone=…`, `Referer`, `User-Agent`, `X-Forwarded-For` ile 200/404/415/500 istekleri; log ve yanıt gövdesinde değerler aranır; `instance` yol ile eşit; `res.err` yolu; alt router altında `path` tam.

### Başarı ölçütü
Değerlerin hiçbiri log'da veya gövdede yok; `requestId` log ↔ yanıt eşleşir; `app.test.ts`'teki `instance: "/no-such-route"` ve `redaction.test.ts` değişmeden geçer.

### Geri alma
`app.ts` ve `errorHandler.ts` yedekten.

### Uyumluluk ve kalan risk
Log biçimi değişir (`req.url` → `req.path`; yanıt başlıkları kaybolur): log tüketen araç bugün yok. `path` içindeki veri (ör. `/reset/<jeton>`) loglanır: **jeton ve kişisel veri yola konmaz** kuralı. İstemcinin verdiği `X-Request-Id` aynen loglanır (E06-F5).

---

## A4. Express yedek hata yolu

### Teknik çözüm
`errorHandler`'da `res.headersSent` ise `next(err)` yerine: `logger.error({ err, requestId }, "error after headers were sent")` ve `res.destroy()`.

### Güvenlik gerekçesi
`finalhandler` `console.error(err)` ile Pino'yu atlıyor (express 5.3.0; mesaj ve `detail` yazıldığı ölçüldü).

### Test yöntemi
Kısmi yanıt yazıp hata veren rota; `console.error` casusu.

### Başarı ölçütü
`console.error` çağrısı 0; istemci bağlantı hatası görür (yarım yanıt tam sanılmaz); güvenli log satırı var. (Prototipte `destroy` → `ECONNRESET`, 0 çağrı.)

### Geri alma
`errorHandler.ts` yedekten.

---

## A5. Havuz ve süreç hata yönetimi (K8)

### Teknik çözüm

| Konu | Çözüm |
|---|---|
| Boştaki bağlantı | `pool.on("error", …)` güvenli log (`warn`); süreç sürer, havuz bağlantıyı atar |
| İşlemdeki bağlantı | `pool.on("connect", (client) => client.on("error", …))`; işlem yardımcısı (M3) hata alan bağlantıyı `release(err)` ile yok eder |
| `uncaughtException`, `unhandledRejection` | Yeni `lib/processHandlers.ts`: `fatal` log (yalnız `safeError`), **çıkış 1**. Devam edilmez: durum güvenilmez. `exit` enjekte edilebilir (test için) |
| Kurulum sırası | İşleyiciler `main.ts`'in en başında |
| Ortam doğrulama hatası | `loadEnv` davranışı **değişmez**; `main.ts` yalnız bu çağrıyı `try/catch` ile sarar ve mesajını stderr'e yazar (yapılandırma adları ve reddedilen origin'ler; `DATABASE_URL` değeri içermez). Aksi halde mesaj maskelenir ve yanlış yapılandırma teşhis edilemez |
| Dinleme hatası | `app.listen(port, (err) => …)`: `err` varsa `fatal`, havuzu kapat, çıkış 1 |
| Kapanış | Mevcut akış korunur (`server.close` → `database.close`, 10 sn zorunlu çıkış). Kapanış sırasındaki ölümcül hata → çıkış 1 |

Süreci yeniden başlatma barındırmanın görevidir (D-08; henüz seçilmedi).

### Güvenlik gerekçesi
Bugün bir veritabanı kopması API'yi düşürüyor ve Node'un varsayılan çıktısı `detail`'i yazıyor (ölçüldü). Port çakışması başarı gibi görünüyor.

### Test yöntemi

| # | Test | Ortam |
|---|---|---|
| P1 | Boştaki bağlantıyı `pg_terminate_backend` → süreç yaşar, sonraki `ping` başarılı | DB |
| P2 | İşlemdeki bağlantıyı kes → `uncaughtException` yok; işlem hata verir; havuz temiz | DB |
| P3 | Havuz logunda `client`, kullanıcı, host yok | DB |
| P4 | Alt süreçte fırlatma / reddedilen promise → çıkış 1, tek güvenli `fatal` satırı, stderr'de `detail` yok | DB'siz |
| P5 | Dolu port → çıkış 1, "api listening" **yok** | DB'siz |
| P6 | Eksik `DATABASE_URL` → anlaşılır mesaj, çıkış ≠ 0 | DB'siz |
| P7 | SIGTERM: süren istek tamamlanır, çıkış 0; takılan istek → 10 sn sonra çıkış 1 | DB'siz/DB |

`pool.on("connect")` ile kalıcı dinleyicinin boşta durumda çift log üretip üretmediği **henüz doğrulanmadı**; P1'de ölçülecek.

### Başarı ölçütü
P1–P7 geçer; mevcut 4 entegrasyon testi geçer.

### Geri alma
`main.ts`, `db/client.ts` yedekten; `processHandlers.ts` silinir.

### Kapsam dışı
PostgreSQL **sunucu** logu `DETAIL` ve deyimleri yazar; `log_error_verbosity`, `log_min_error_statement` barındırmada ayarlanmalı. Migration betikleri (M3) ayrı ele alınır.

---

## B. `packages/money` `beforeAll` (K9)

### Teknik çözüm
`test/lint-guards.test.ts`'te mevcut `beforeAll`'dan sonra eklenir:

```ts
// Warm-up: the first type-aware lint of each TypeScript project builds its program. One hook per
// project, so each build has its own hook time budget. Results are not asserted.
for (const file of [MONEY_SRC, CONTRACTS_MONEY, API_SRC, "apps/web/app/money.ts"]) {
  beforeAll(async () => {
    const [warm] = await eslint.lintText("", { filePath: `${ROOT}${file}` });
    if (warm === undefined || warm.messages.some((m) => m.fatal === true)) throw new Error(`warm-up failed: ${file}`);
  });
}
```

Test adları, beklentiler, zaman aşımları, `vitest.config.ts` ve kapsam eşiği değişmez.

### Güvenlik gerekçesi
Kayan-nokta yasağının testleri güvenilir çalışmalı; aralıklı hata kapıyı anlamsızlaştırır.

### Test ve doğrulama planı
`test:coverage` 8 kez; CPU yükü altında 4 kez; `test` 3 kez; `pnpm verify`; Prettier ve lint. Negatif kontrol: koruma kuralı geçici bir **kopyada** kapatılınca testlerin düştüğü.

### Başarı ölçütü
Hepsi 133/133; kapsam 164/164 ifade, 126/126 dal; en yavaş kanca < 8 sn. (Geçici kopyada: 8/8 ve 4/4; en yavaş 6,9 sn. Tek kancalı biçim 8'de 6 kez başarısız oldu.)

### Geri alma
Eklenen blok silinir; hash `9a58ded48ef9c7f2`.

---

## C. D1, D5, D6 entegrasyon testleri (K7) — **M3 izni gerektirir**

Test edilecek nesneler (roller, `withTransaction`, idempotency) henüz yok; bunları yazmak M3'tür.

### Dosyalar ve sıra

| Sıra | Dosya (`apps/api/test/db/`) | İçerik |
|---|---|---|
| 1 | `harness.ts` | Test başına veritabanı kur/sil; benzersiz rol adları; `waitUntilBlocked` (`pg_locks`), `sleep` yok |
| 2 | `roles.test.ts` | D1-1…D1-4, D1-6, D1-7 |
| 3 | `immutability.test.ts` | D1-5; `TRUNCATE` (D2 kararına göre) |
| 4 | `transaction.test.ts` | D5-1…D5-3, D5-6 |
| 5 | `outbox-retry.test.ts` | D5-4 |
| 6 | `inventory-concurrency.test.ts` | D5-5 (stok tablosu M6 ise oraya ertelenir) |
| 7 | `idempotency.test.ts` | D6-1…D6-6 |

Test tanımları `M3_PREP_FINAL_DECISIONS.md` §4.2'de.

### D6-A çözümü
- Anahtar, iş ile **aynı işlemde** eklenir (`INSERT … ON CONFLICT DO NOTHING`).
- `SET LOCAL lock_timeout` yalnız bu ekleme için; hemen sonra sıfırlanır. Aksi halde iş kilitlerindeki `55P03` yanlışlıkla `409` olur.
- `55P03` → `409 REQUEST_IN_PROGRESS`; `rowCount 0` → kayıt okunur: hash aynıysa kayıtlı yanıt, farklıysa `422`.
- Yanıt aynı işlemde yazılır; çökme → geri alma, takılı anahtar kalmaz.
- Yeniden deneme (40001/40P01) eklemeyi de kapsayan **tüm işlemi** tekrarlar.
- **Açık karar:** iş 4xx ile reddedilip geri alınırsa anahtar saklanmaz ve tekrar istek yeniden çalışır. Saklanacaksa ayrı savepoint tasarımı gerekir.

### Güvenlik gerekçesi
Çifte sipariş/ödeme ve yetki aşımı.

### Test yöntemi ve başarı ölçütü
Gerçek PostgreSQL ≥ 16; D1, D5, D6 ölçütleri; 20 ardışık çalıştırmada kararsız test yok. `TEST_DATABASE_URL` yoksa testler **atlanır ve bu raporda açıkça yazılır**; CI'da atlamanın hata sayılması ayrı yapılandırma kararı.

### Geri alma
Yeni dosyalar silinir; test veritabanları düşürülür. Migration'lar yayımlanmadığı için geri alınabilir (birleştirildikten sonra ileri düzeltme).

---

## D. Etkilenecek dosyalar, bağımlılık, uyumluluk, regresyon

| Dosya | Adım | Tür |
|---|---|---|
| `apps/api/src/lib/serializers.ts` | A1–A3 | yeni |
| `apps/api/src/lib/logger.ts` | A1, A2 | değişir |
| `apps/api/src/app.ts` | A3 | değişir ("SECURITY REVIEW PENDING" bölgesine komşu; CORS koduna dokunulmaz) |
| `apps/api/src/middleware/errorHandler.ts` | A3, A4 | değişir |
| `apps/api/src/lib/processHandlers.ts` | A5 | yeni |
| `apps/api/src/main.ts`, `db/client.ts` | A5 | değişir |
| `apps/api/test/log-errors*.test.ts`, `log-redaction-deep.test.ts`, `log-http.test.ts`, `process.test.ts`, `pool.integration.test.ts` | A1–A5 | yeni |
| `packages/money/test/lint-guards.test.ts` | B | değişir (yalnız ekleme) |

- **Yeni bağımlılık:** yok. Ücretli servis: yok.
- **HTTP sözleşmesi:** yalnız `instance` sorgusuz olur (sözleşmeye uyum). Durum kodları ve gövde alanları aynı. Tek davranış farkı: başlıklar gönderildikten sonraki hatada bağlantı kesilir (bugün de `finalhandler` kesiyor).
- **Log biçimi:** değişir (A3).
- **Süreç davranışı:** dinleme hatasında çıkış 1.
- **Regresyon:** her adımda `apps/api` testleri ve typecheck; A sonunda `pnpm verify` (bugün: web 615, money 133, contracts 47, i18n 44, ui 12, config 12, api 85 + 4 atlanan; Playwright 123 + 25 atlanan), mevcut 4 DB testi geçici örneğe karşı, D-39 6/6. Mevcut test dosyaları A adımlarında **değişmez**; uyumluluk bu dosyalar okunarak öngörüldü, tasarıma karşı **çalıştırılmadı**.
- **Manifest:** bu dosyalar manifestte yok veya hash'i değişecek; güncelleme ayrı onay (K13).

## E. İnsan güvenlik incelemesinde onaylanacak noktalar (E-06 / E-03)

| # | Nokta | Öneri |
|---|---|---|
| H1 | Hata mesajlarının hiç loglanmaması ve bunun teşhis bedeli | Onay |
| H2 | SQLSTATE sınıf listesi: 16 mı, 43 mü | 43 (K2 kapsamında sizin onayınız da gerekir) |
| H3 | `constraint`/`table`/`column` adlarının loglanması | Onay |
| H4 | Yığın çerçevelerinde dosya yolu ve fonksiyon adı (nadiren veri taşıyabilen hesaplanmış ad) | Onay, kalan risk kaydı |
| H5 | Anahtar adı listesi ve içerme eşleşmesi; yakalanmayanlar (serbest metin, `name`) | İnceleme |
| H6 | `child()`/`setBindings` sarmalama yaklaşımının sağlamlığı ve Pino sürüm yükseltmesinde testle korunması | İnceleme |
| H7 | `path` loglama ve istemci `X-Request-Id` | İnceleme |
| H8 | Ölümcül hatada hemen çıkış; yeniden başlatma sorumluluğu | Onay |
| H9 | Ortam hata mesajının stderr'e yazılması | Onay |
| H10 | D1 rol matrisi, `PUBLIC EXECUTE`, `TRUNCATE` (D2) | E-03, bağımsız incelemeci |
| H11 | D5 yeniden deneme ve D6-A kilit zaman aşımı; reddedilen isteklerin saklanması | E-03 |

İnceleme yapılmadan E-03/E-06 kapanmaz; bu plan veya uygulaması inceleme yerine geçmez.

## F. Sizden beklenen onaylar

1. A0–A5'in bu sırayla uygulanması (K3, K6, K8).
2. H2: sınıf listesi seçeneği.
3. A2 anahtar listesi (`body` hariç).
4. B'nin uygulanması (K9).
5. C'nin M3 iznine bırakılması.
6. D6: reddedilen (4xx) isteklerin anahtarı saklansın mı (M3'ten önce).
