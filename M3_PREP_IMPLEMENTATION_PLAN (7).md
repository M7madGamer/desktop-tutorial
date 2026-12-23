# M3 Öncesi — Uygulama Planı, sürüm 5, dördüncü güncelleme (DEPODA UYGULANMADI)

> Tarih: 2026-12-23 · Hazırlayan: kodlama asistanı (insan incelemesi değildir).
> **Yalnız plan.** Kod, test, yapılandırma, manifest ve D-39 belgeleri değiştirilmedi. G0 kaydedilmedi; E-03 ve E-06 açık; M3 başlamadı. Commit/push/PR/merge yok.
> Esas alınan sahip kararları: K1, K2 (allow-list), K4, K5, K7 (test planı, D6-A), K9. K3, K6, K8 incelemede.
> Sürüm 4 ve BP sonrası kararlar: §0 "Sürüm 5'te değişenler". Aşağıdaki metinde sürüm 5 kararıyla çelişen her yerde **§V5 geçerlidir**.
> **[AÇIK]** = çözülmedi veya sizin kararınız gerekiyor (toplu liste: §F). "Ölçüldü" = depo dışındaki deneme kodunda görüldü; uygulanmış kod değildir.

## 0. Sürüm 1'e göre değişenler

| Konu | Sürüm 1 | Sürüm 2 |
|---|---|---|
| Dinleme hatası | `app.listen` geri çağrısı | `server` üzerinde `error` / `listening` olayları (A5) |
| `toJSON` / getter | Uygulanıyordu | Hiç çağrılmıyor; bilinen türler açıkça işleniyor (A2) |
| `msg` | Tek cümlelik kural | Ayrı adım: tarama, lint ve test koruması (A2m) |
| URL | `path` loglanıyor | Yalnız rota şablonu; ham yol loglanmıyor (A3) |
| `pg` dinleyicisi | `connect`'te kalıcı | `acquire`/`release` ile (kalıcı olan çift log üretiyor) (A5) |
| SQLSTATE | 16 mı 43 mü | 43 sınıf kaynakla doğrulandı (A1.1) |
| D6 4xx | Açık soru | Saklama kuralı ve savepoint akışı (C) |

### Sürüm 3'te değişenler

| Konu | Sürüm 2 | Sürüm 3 (yeni ölçümlerle) |
|---|---|---|
| `Proxy` | Yalnız `sanitize` içinde | Pino'dan **önce** (`hooks.logMethod`), prototip zincirinde ve `errorHandler`'da (A2.1, A4) |
| `safeError` | Denenmemişti | Tanımlayıcılı prototip denendi; `stack` okumanın getter çalıştırdığı bulundu (A1) |
| Rota | `req.route.path` (önek kayboluyor) | Bildirilmiş tam şablon kaydı; yoksa `unmatched` (A3) |
| Web logları | Açık not | Ayrı alt iş W; sızıntı ölçüldü |
| `X-Request-Id` | Seçenekler | Öneri: sunucu üretir; sözleşme etkisi yazıldı (A3) |
| D6 `412` | Açık | Ön doğrulama / iş reddi ölçütü yazıldı; `412` **kararsız** (C.2) |

### Sürüm 4'te değişenler

| Konu | Sürüm 3 | Sürüm 4 |
|---|---|---|
| `stack` | Koşullu okunuyordu | **Okunmuyor** (güvenli olduğu kanıtlanamadı; A1.2) |
| `Proxy` zinciri | Genel kural | İşlem tablosu, zorunlu denetim sırası, saldırgan testler (A2.1) |
| Log hızı | 8,3 µs "ölçüldü" | Mikro ölçüm olarak işaretli; kıyas planı (PB) |
| Birleşik doğrulama | yok | A1–A5 birleşik prototip test planı (BP) |
| W1 / W2 | Tek alt iş | Ayrı ayrı onay |

### Sürüm 5'te değişenler

**V4 incelemesinde kabul edilenler:** S0 (`err.stack` okunmaz; S1 yok); A2.1 denetim sırası; 43 SQLSTATE sınıfı (**sonradan kaldırıldı, V5.6**); A2 maskeleme ve `"[Object]"`; A2m lint koruması (yapılandırma henüz uygulanmaz); sunucu üretimi `X-Request-Id` (sözleşme ve testler henüz değişmez); `withTransaction` M3'te; D6 tablosu genel olarak (`412` açık); B prensipte. W1/W2 ve yeni bağımlılık onayı yok.

BP2 sonrası kararlar V5.2 (güncellendi) ve V5.5'tedir.

| Konu | Sürüm 4 | Sürüm 5 (BP raporu incelemesi) | Gerekçe |
|---|---|---|---|
| `content-type`, `content-length` | loglanıyor | **hiç loglanmıyor**; bilinen tür listesi de yok (V5.1) | BP B1: `charset=<gizli>` loga yazıldı; değer tamamen istemcinin elinde |
| Log mesajı | lint + inceleme | **çalışma anında kısıt** + lint (V5.2) | BP B2: dizge ilk argüman `msg` olarak yazıldı; lint atlatılabiliyor |
| Kesilen yanıt | yalnız `statusCode` | ek olarak `responseAborted: true` (V5.3) | BP: yarım yanıt logda `200` görünüyor |

## §V5. Yeni kurallar

### V5.1 İçerik başlıkları (A3'ü değiştirir)
`req.headers` yalnız, varsa, maskeli `authorization` ve `cookie` içerir. `content-type`, `content-length` ve diğer hiçbir başlık yazılmaz.
**Kalan risk:** 415/413 teşhisinde istemcinin gönderdiği tür ve boyut logdan görülemez.

### V5.2 Çalışma anında mesaj kısıtı (A2m'yi tamamlar)
**Sahip kararı (BP2 sonrası):** merkezi izin listesi kabul; tek argümanlı kayıtlı dizge **kabul edilmez**. `hooks.logMethod` içinde, Pino nesneyi görmeden:

| Çağrı | Sonuç | `logRejected` |
|---|---|---|
| `(nesne, kayıtlı mesaj)` | yazılır | — |
| `(kayıtlı mesaj)` | reddedilir | `missing_object` |
| `(nesne)`, `(Error)` | reddedilir | `missing_message` |
| kayıtlı olmayan mesaj | reddedilir | `free_message` |
| fazladan argüman (`%s`, `%o` dahil) | reddedilir | `extra_arguments` |

- İzinli mesajlar `lib/logMessages.ts`'te; yeni mesaj yalnız bu listeye eklenerek kullanılır ve incelemeden geçer.
- `main.ts`: `logger.error("forced shutdown after timeout")` → `logger.error({}, "forced shutdown after timeout")`.
- **Reddetme:** fırlatmaz, düşürmez; aynı seviyede `msg: "log call rejected"`. Verilen metin ve ek argümanlar yazılmaz; nesneye V5.5 aynen uygulanır.
- `child(bindings, seçenekler)`: yalnız `level` geçer.

### V5.3 Kesilen yanıt (A3, A4)
`pino-http` tamamlanma satırında `res.writableFinished` yanlışsa **veya** `req.socket.errored` doluysa `responseAborted: true` eklenir; başarı ve hata yollarında aynı. İkinci koşul gereklidir: ölçüldü (Node 22), büyük yanıtta soket `ECONNRESET` ile ölse bile `finish` yayılıyor ve `writableFinished` doğru oluyor. Başlıklar hiç gönderilmediyse `statusCode: null` yazılır; aksi halde gönderilen durum yazılır (teslim edildiğini göstermez). Normal yanıtta `responseAborted` yazılmaz.
**Kalan risk:** yanıtın tamamı çekirdek arabelleğine sığdıysa istemcinin okumadan ayrılması sunucudan görülemez; istemcinin veriyi aldığı hiçbir durumda kanıtlanmaz. Süreç zorla çıkarsa süren istek için tamamlanma satırı yazılmaz.

### V5.4 Test ve başarı ölçütü
Ayrı negatif testler (B1, B2, kesilen yanıt) önce V4 prototipinde **başarısız**, düzeltmeden sonra geçmelidir. M1–M7 ve negatif testler üç kez koşulur. Başarılı BP **M3 veya uygulama onayı değildir**.

### V5.5 Alan izin listesi (A2'nin "bilinen olmayanı koru" kuralının yerine geçer)
**Sahip kararı (BP2 sonrası):** nesne alanlarındaki serbest dizgeler kalan risk olarak **kabul edilmez**.

Log çağrısının ilk argümanı, `child` bindings ve `setBindings` yalnız `lib/logFields.ts`'teki alanları ekleyebilir. Listede olmayan alanın **ne adı ne değeri** yazılır; özyineleme yoktur. Çağrı satırına yalnız `omittedFields: <sayı>` eklenir (bindings'te sayaç yazılmaz).

| Alan | Kabul edilen değer |
|---|---|
| `requestId` | UUID |
| `route` | `declareRoute` ile bildirilmiş şablon veya `unmatched` |
| `responseTime` | sonlu sayı |
| `responseAborted` | `true` |
| `port` | 0–65535 tam sayı |
| `env` | `development`, `test`, `production` |
| `signal` | `SIGTERM`, `SIGINT` |
| `err` | her değer, yalnız `safeError` alanlarıyla |
| `req` / `res` | yalnız çatının `IncomingMessage` / `ServerResponse` nesnesi |

- `msg` anahtarı ve Pino'nun kendi anahtarları (`level`, `time`, `pid`, `hostname`) kullanıcı nesnesinden alınmaz.
- Yeni alan bu dosyaya değer denetimiyle eklenir ve incelemeden geçer. Hata `err` altında verilmelidir; başka adla verilirse yazılmaz.
- `REDACT_PATHS` ikinci katman olarak kalır.

**Uyumluluk (davranış değişikliği), sahip kararı (BP3 sonrası): KABUL.** `redaction.test.ts`'in iki testi **A2 uygulama aşamasında** güncellenir (hazırlık kopyasında değiştirilmez). Yeni beklenti: bilinmeyen `body` ve `customer` tamamen çıkarılır; `note: "kept"` dahil hiçbir alt alan, gizli değer veya bilinmeyen alan adı logda yoktur; çağrı satırında `omittedFields: 1`. `SECURITY.md` §2.7 `REDACT_PATHS` ikinci savunma katmanı olarak kalır.

**Kalan risk:** `responseTime` ve `port` sayı taşır. Logger'ı atlayan yazıcılar kapsanmaz. `safeError` alanları için V5.6.

### V5.6 `safeError` alan politikası (A1 ve A1.1'in ilgili kurallarının yerine geçer)
**Sahip kararı (BP3 sonrası):** kimlik biçimindeki serbest metin riski kabul edilmez; kaynak güvenli biçimde doğrulanamıyorsa alan yazılmaz.

**Kaynak doğrulaması:** hatanın nereden geldiği nesneye bakılarak anlaşılamaz (sınıf, prototip ve alanlar taklit edilebilir). Kaynakta kaydedilir (`lib/errorOrigin.ts`), değerler olay anında kopyalanır:
- PostgreSQL: `createDatabase` havuzunun istemcisinde `connection` `errorMessage` olayı ve `pg.DatabaseError` örneği.
- Node sistem hatası: aynı istemcinin soket `error` olayı ve HTTP `server` `error` olayı; `errno` ile `code` tutarlı, `syscall` sabit listede (`connect read write listen bind getaddrinfo`).

| Alan | Yazıldığı tek durum |
|---|---|
| `constraint`, `table`, `column` | doğrulanmış PostgreSQL hatası, listedeki SQLSTATE, `routine` geçerli ve `exec_stmt_raise` **değil** |
| `routine` | doğrulanmış PostgreSQL hatası ve listedeki SQLSTATE |
| `syscall` | doğrulanmış Node sistem hatası |
| `errCode` | doğrulanmış PostgreSQL hatasında PostgreSQL 16'nın 260 kodundan biri, yoksa `OTHER`; diğer hatalarda yalnız A1.1'deki sabit Node kodları, yoksa `OTHER` |
| `type` | hatanın kendi sınıf adı şu listedeyse: `Error TypeError RangeError SyntaxError ReferenceError EvalError URIError AggregateError DatabaseError DrizzleQueryError HttpError`; yoksa `Error` |

**Sahip kararı (BP4 sonrası), üç sıkılaştırma KABUL:**
1. **SQLSTATE:** "43 sınıf" kuralı geçersiz; tam PostgreSQL 16 kod listesi, yalnız doğrulanmış kaynak, diğerleri `OTHER`; sürüm yükseltmesinde liste ayrıca doğrulanır (A1.1).
2. **`RAISE`:** `exec_stmt_raise` kaynaklı hatalarda `constraint`, `table`, `column` yazılmaz. Gerçek tetikleyici ve iş kuralı kısıt adlarının kaybı kabul edildi. `routine` yalnız doğrulanmış kaynak ve güvenli değer koşuluyla yazılır.
3. **Sınıf adı:** yalnız 11 sabit ad; diğerleri (ör. `ZodError`) `Error`. Üst sınıfın adı ödünç alınmaz.

**`pg` iç API bağımlılığı:** `client.connection` `pg`'nin genel API'si değildir. `trackOrigins` bağlantıyı bulamazsa `false` döner, kaydediciler fırlatmaz; alanlar ve SQLSTATE düşer (`OTHER`), uygulama çalışmaya devam eder. Sürüm değişiminde entegrasyon testleri başarısız olmalıdır.

- Doğrulama kullanıcı kodu çalıştırmaz; `Proxy` zinciri önce denetlenir.

**Kalan risk:** kaydedicileri veya `pg` olaylarını bilerek çağıran uygulama kodu güvenilir sayılır. `createDatabase` dışındaki istemcilerin hatalarında alan ve SQLSTATE yazılmaz. `pg` iç yapısı (`client.connection`) değişirse alanlar sessizce düşer (entegrasyon testi yakalar). Şema adları veriden üretilirse (dinamik tablo adı) yazılır.

## 1. Sıra ve ortak kurallar

| Adım | İçerik | Bağımlı |
|---|---|---|
| BP | A1–A5 birleşik prototip (depo dışında) | ayrı onay; A0'dan önce |
| A0 | Temel çizgi ve yedek | — |
| A1 | Hata serializer'ı, SQLSTATE | A0 |
| A2 | İç içe maskeleme, child bindings | A1 |
| A2m | `msg` koruması | A2 |
| A3 | `req`/`res`, rota, `X-Request-Id`, `instance` | A1 |
| A4 | Express yedek hata yolu | A1 |
| A5 | Havuz, süreç, dinleme, kapanış | A1 |
| PB | Performans kıyası | BP |
| W1 | Web uygulama hata logları | **ayrı onay** |
| W2 | Web erişim logu | **ayrı onay** (+ bağımlılık onayı) |
| B | `packages/money` `beforeAll` | bağımsız |
| C | D1, D5, D6 testleri | **M3 izni** |

Her adımda: önce başarısız olan test, sonra değişiklik, sonra paket testleri ve rapor. Mevcut testler gevşetilmez veya silinmez.

---

## A0. Temel çizgi ve yedek

- **Teknik çözüm:** Değişecek dosyaların kopyası ve SHA-256 listesi depo dışında arşivlenir ve size teslim edilir. `apps/` git'te izlenmediği için `git revert` kullanılamaz. Bugünkü hash'ler (ilk 16): `logger.ts 8b9bc386b6628d83`, `app.ts 7b196e378cb1505a`, `main.ts 0d450bb8e8b84235`, `db/client.ts c7e85fe801792077`, `errorHandler.ts a824a41f431a43d6`, `redaction.test.ts 38d0e5c767487a67`, `lint-guards.test.ts 9a58ded48ef9c7f2`. `requestId.ts` de arşive girer.
- **Güvenlik gerekçesi:** Geri dönülemeyen değişiklik olmamalı.
- **Test:** Arşivden açıp `sha256sum -c`.
- **Başarı ölçütü:** Hepsi OK.
- **Geri alma:** Gerekmez (yalnız kopyalama).
- **Kalan risk:** Arşiv teslim edilip saklanmazsa geçici alanla birlikte kaybolabilir. GitHub dalındaki `logger.ts` ve `redaction.test.ts` eski sürümdür; yedek sayılmaz.

---

## A1. Hata serializer'ı ve SQLSTATE

### Teknik çözüm
Yeni `apps/api/src/lib/serializers.ts` içinde `safeError(err)`. **Yalnız** şunlar üretilir:

| Alan | Kural |
|---|---|
| `type` | V5.6: yalnız 11 sabit addan biri ve yalnız hatanın **kendi** sınıfı; yoksa `Error`. `Error` değilse `typeof` |
| `errCode` | A1.1 |
| `reason` | Kütüphanenin bilinen sabit mesajı **birebir** eşleşirse sabit anahtar (`Connection terminated unexpectedly`, `Connection terminated`, `timeout exceeded when trying to connect`, `Connection terminated due to connection timeout`); body-parser `type` için bilinen liste |
| `constraint`, `table`, `column`, `routine`, `syscall` | V5.6: yalnız doğrulanmış kaynaktan; ayrıca `^[A-Za-z_][A-Za-z0-9_]{0,62}$` |
| `stack` | **Üretilmez ve okunmaz** (A1.2) |
| `cause`, `errors` | Aynı kurallar; derinlik 3; döngü koruması; `errors` ilk 5; `Error` olmayan yalnız `{type}` |

- **İlk işlem `util.types.isProxy(v)`**; `Proxy` ise `{type: "Proxy"}` döner ve nesneye başka hiçbir işlem yapılmaz (A2.1). Sonra `util.types.isNativeError`; `instanceof` ve `in` kullanılmaz.
- Alanlar **özellik tanımlayıcısından** okunur; prototip zinciri yalnız her halkada `isProxy` denetlenerek gezilir.
- **`err.stack` hiçbir yerde okunmaz** (A1.2). Teşhis için: sabit `msg` (log noktası), `requestId`, rota şablonu, `type`, `errCode`, `constraint`, `cause` zinciri.
- Tüm fonksiyon `try/catch` içinde; hata halinde `{type: "Unserializable"}`.
- `serializers.err` hem `createLogger`'da hem `pinoHttp`'de kurulur (`pino-http` üsttekini ezer).
- drizzle sorgu logger'ı açılmaz.

### A1.2 `stack`: neden okunmuyor
**Ölçüldü (Node 22.23.5):**

| Durum | Sonuç |
|---|---|
| Global `Error.prepareStackTrace` ilk okumada çalışır | kullanıcı kodu çalışır, çıktısı **herhangi bir metin** olabilir |
| Özel hook ile bir kez biçimlenmiş hata, hook kaldırıldıktan sonra | özel çıktı önbellekte; erişimci **yerleşik olanla aynı görünür**, ayırt edilemez |
| `err.stack = "…"` | her metin yazılabilir |
| Hesaplanmış yöntem adı veya yeniden tanımlanmış `function.name` | **gerçek** çerçevede veri görünür |
| `eval`/`vm` `sourceURL` | gerçek çerçevede veri görünür |
| Alt sınıfta `static prepareStackTrace` | çalışmadı |
| Varsayılan biçimleme | `name`/`message` getter'larını ve `message.toString`'i çalıştırır |
| `tsx` altında | `Error.prepareStackTrace` tanımlı, source map etkin |

**Sonuç:** `stack`'i okumanın güvenli olduğu kanıtlanamıyor; sürüm 3'ün kuralı hesaplanmış adları ve önbellekteki özel çıktıyı yakalamıyordu.

- **S0 (öneri, varsayılan):** `stack` okunmaz.
- **S1 (seçenek, [AÇIK]):** süreç başında kendi `Error.prepareStackTrace`'imiz yalnız `dosya:satır:sütun` değerlerini bir `WeakMap`'e yazar; logger `err.stack`'e değil yalnız bu haritaya bakar. Denemede getter çalışmadı, örnek değer çerçevelere girmedi, önceden biçimlenmiş hatada kayıt yoktu (çerçevesiz kalır). Bedeli: süreç genelinde yığın biçimini ve source map davranışını değiştirir; `vm` dosya adı veri taşıyabilir (denenmedi); okuma anında hook'un hâlâ bizimki olduğu denetlenmelidir.
- **Test:** yukarıdaki tablonun her satırı; ayrıca logger'ın `stack` erişimcisini **0 kez** çağırdığı (sayaçlı erişimci).
- **Başarı ölçütü:** örnek değer 0, çağrı 0.
- **Geri alma:** serializer dosyası yedekten.
- **Kalan risk:** `uncaughtException` gibi beklenmeyen hatalarda yer bilgisi kaybolur; teşhis için hatayı yerelde yeniden üretmek gerekebilir. Logger dışındaki yazıcılar (`finalhandler`, Node'un varsayılan çıktısı) `stack` okur; bunlar A4 ve A5 ile kapatılır.

### A1.1 SQLSTATE: sınıfı tanımak ≠ ayrıntıyı güvenli saymak
- **Sahip kararı (BP4 sonrası):** "43 sınıf" kuralı **geçersizdir**. PostgreSQL 16'nın tam hata kodu listesi (260 kod, `errcodes.txt`) kullanılır; liste dışı ve uydurma kodlar `OTHER` olur.
- SQLSTATE yalnız **doğrulanmış PostgreSQL hata kaynağından** alınır (V5.6). `severity` alanı veya 5 karakterlik biçim doğrulama sayılmaz.
- `message`, `detail`, `hint`, `where`, `internalQuery`, `params`, `dataType` ve `severity` hiçbir kodda yazılmaz.
- Node kodları açık liste: `ECONNREFUSED ECONNRESET ETIMEDOUT ENOTFOUND EAI_AGAIN EPIPE EHOSTUNREACH ENETUNREACH EADDRINUSE EACCES`.
- Diğer her değer → `"OTHER"`; kod yoksa alan yok.
- **PostgreSQL sürümü yükseltilirken:** liste yeni sürümün `errcodes.txt` dosyasıyla ayrıca karşılaştırılır ve `SQLSTATES_PG_MAJOR` güncellenir. Entegrasyon testi sunucunun ana sürümü bu değerden farklıysa başarısız olur.

### Güvenlik gerekçesi
Ölçüldü: bugünkü logger telefon, e-posta ve parolayı `detail`, `message`, `stack`, `params` alanlarından yazıyor. Kara liste yeni alanları kaçırır.

### Test
`log-errors.test.ts` (DB'siz) ve `log-errors.integration.test.ts` (`TEST_DATABASE_URL`): E1 23505; E2 23514; E3 23502; E4 22003; E5 P0001 (`RAISE` mesaj/detail/hint); E6 drizzle sarmalı 23505; E7 40P01, 40001, 55P03, 57014; E8 ECONNREFUSED ve zaman aşımı; E9 derin ve döngülü `cause`, `AggregateError`; E10 sahte `at` satırlı mesaj, sonradan değişen mesaj, `Error` olmayan fırlatma; E11 mesajsız `logger.error(err)`; E12 `ZZ999`, `EBUSY` → `OTHER`; E13 getter'lı `message`/`name`/`code`/`cause`/`stack`, sınıf düzeyinde getter, nesne olan `message`; E16 A1.2 tablosu (çıktıda `stack` alanı yok, erişimci çağrısı 0); E14 `Proxy` hata, `Proxy` `cause`/`errors`, `Proxy` prototipli hata, iptal edilmiş `Proxy`; E15 `errors` içinde getter öğesi.

### Başarı ölçütü
E1–E16 geçer; kullanıcı kodu 0 kez çalışır; örnek gizli değerler log'un hiçbir yerinde yok; `errCode`, `constraint`, `table`, `cause.errCode` korunur; log çağrısı hiç fırlatmaz; mevcut testler değişmeden geçer.

### Geri alma
`serializers.ts` silinir; `logger.ts` yedekten; hash doğrulanır.

### Kalan risk
Mesaj ve yığın yazılmadığı için teşhis belirgin biçimde zorlaşır. Tanımlayıcı adları (`type`, `constraint`, `table` …) yazılır; bunlar kimlik biçimiyle sınırlıdır ama veri türevi bir sınıf veya kısıt adı yapay olarak mümkündür. `DOMException` gibi `code`'u prototip getter'ı olan hatalarda `errCode` yoktur (kod okumasından; denenmedi).

### Prototip sonucu (sürüm 3 prototipi; o sürüm `stack`'i okuyordu)
- 25 düşmanca senaryo × 5 çağrı biçimi (`x(v)`, `x(v, msg)`, `{err}` mesajlı/mesajsız, child): **0 sızıntı, 0 kullanıcı kodu çağrısı, 0 fırlatma**. `REDACT_PATHS` etkinken.
- Gerçek PostgreSQL 16: drizzle 23505, `pg` 23514, 23502, 22P02, `RAISE`, `ECONNREFUSED`: sızıntı yok; `errCode`, `constraint`, `cause` korundu.
- **Sürüm 4 ek koşusu (`stack` satırı çıkarılmış prototip):** 27 senaryo (hesaplanmış fonksiyon adı ve sayaçlı `stack` erişimcisi eklendi) × 5 biçim: sızıntı, fırlatma, kullanıcı kodu çağrısı yok; özel `Error.prepareStackTrace` kuruluyken 0 kez çalıştı. Gerçek PostgreSQL hataları bu sürümle yeniden koşulmadı.
- **Doğrulanmadı:** body-parser ve `DOMException` hata sınıfları, mevcut API testleri, proje koduna taşınmış hali.

---

## A2. İç içe maskeleme ve child bindings

### Teknik çözüm
`sanitize(value)`: nesnenin **hiçbir** `toJSON`'u veya getter'ı çağrılmaz; özellikler tanımlayıcıdan okunur.

| Girdi | Çıktı |
|---|---|
| `null`, `undefined`, sayı, boolean, dizge | aynen (dizge **içeriği taranmaz**) |
| `bigint` | dizge |
| fonksiyon, symbol | `"[function]"`, `"[symbol]"` |
| `Proxy` (iptal edilmiş olan dahil) | `"[Proxy]"`; başka hiçbir işlem yapılmaz (A2.1) |
| `Error` | `safeError` |
| `Date` | `Date.prototype.getTime` ile ISO (nesnenin kendi `toJSON`'u yok sayılır) |
| `Buffer`, `ArrayBuffer`, tipli dizi | `"[Binary]"` |
| `Map`, `Set` | `"[Map]"`, `"[Set]"` |
| düz nesne (`Object.prototype` veya `null`), dizi | özyinelemeli; getter → `"[Getter]"` |
| **diğer her nesne** (sınıf örneği, `URL`, stream …) | `"[Object]"` |

- Sınırlar: derinlik 6, dizi 50, anahtar 100, döngü koruması; çıktı `Object.create(null)`; girdi değiştirilmez.
- Anahtar eşleşmesi (küçük harf, harf-rakam dışı silinir): tam — `code detail details hint where query params headers url referer cause stack message msg`; içerme — `password passwd secret token phone msisdn email address cookie authorization iban accountholder recipient legalname displayname`. `body` listede değil (mevcut test `body` nesnesinin korunmasını bekliyor).
- Bağlama: `hooks.logMethod` (A2.1; `formatters.log` kullanılmaz; `err`, `req`, `res` serializer'lara bırakılır) **ve** `logger.child` + `logger.setBindings` sarmalanır. Mevcut `REDACT_PATHS` kalır.

### A2.1 `Proxy` güvenliği
**Ölçüldü:**

| İşlem | `Proxy` tuzağı |
|---|---|
| `util.types.isProxy`, `isNativeError`, `typeof` | çalışmaz |
| `getOwnPropertyDescriptor(s)`, `getPrototypeOf`, `Array.isArray`, anahtar gezme (nesnenin kendisi `Proxy` ise) | **tuzak çalıştırır veya fırlatır**; iptal edilmiş `Proxy`'de `Array.isArray` fırlatır |
| Prototipi `Proxy` olan sıradan nesnede tanımlayıcı okuma, `getPrototypeOf` | çalışmaz |
| Aynı nesnede `instanceof` | **çalışır** |
| Pino: `logger.info(proxy, "m")` | **`get` ve `getPrototypeOf` tuzakları çalışır** (serializer'lardan önce) |
| Pino: `logger.info({ err: proxy })` mesajsız | **`get message` çalışır** |

**Prototip zincirinde `Proxy` (nesnenin kendisi sıradan; ölçüldü):**

| İşlem | Tuzak | Kural |
|---|---|---|
| `typeof`, `util.types.*`, `Array.isArray` | yok | serbest (`isProxy` sonrası) |
| `getPrototypeOf(o)`, `getOwnPropertyDescriptor`, `Object.keys`, `Object.hasOwn`, kendi veri alanını okuma | yok | serbest |
| Miras alan okuma `o.x` | `get` | **yasak** |
| `"x" in o` | `has` | **yasak** |
| `o instanceof C`, `isPrototypeOf` | `getPrototypeOf` | yalnız zincir denetiminden sonra |
| `for…in` | `ownKeys`, `getPrototypeOf`, `getOwnPropertyDescriptor` | **yasak** |
| `JSON.stringify`, `String(o)`, `Object.prototype.toString.call(o)` | `get` | **yasak** (ham nesne üzerinde) |
| `getPrototypeOf(getPrototypeOf(o))` | `getPrototypeOf` | her adımda önce `isProxy` |

**Zorunlu denetim sırası:**
1. `typeof` ile nesne/fonksiyon değilse ilkel değer olarak işle.
2. `hasProxyInChain(v)`: her halkada **önce** `isProxy(p)`, sonra `getPrototypeOf(p)`; 20 halkadan uzunsa da `true`.
3. `true` ise sabit değer; nesneyle başka işlem yok.
4. `false` ise tür denetimleri ve tanımlayıcı okuma; getter/setter çağrılmaz. `instanceof` yalnız bu noktadan sonra (ör. `errorHandler`'da `HttpError`).

**Saldırgan testleri:** yukarıdaki her satır için sayaçlı `Proxy` prototipi; 2. ve 3. halkada `Proxy`; her tuzakta fırlatan prototip; iptal edilmiş `Proxy` prototipi; 100 halkalı zincir; `Proxy` olan `constructor`; `errorHandler`'a sync ve async rotadan fırlatılan `Proxy`. Ölçüt: tuzak 0, fırlatma 0, sızıntı 0.
**Ölçüldü (Express 5.3.0):** `Proxy`, sync ve async rotadan hata işleyiciye **tuzak çalışmadan** ulaşıyor; zincir denetimi de tuzak çalıştırmıyor.

- **Teknik çözüm:** Her giriş noktasında ilk denetim `isProxy` / `hasProxyInChain`; `true` ise sabit değer döner. Denetim **`hooks.logMethod` içinde**, Pino nesneyi görmeden yapılır (`formatters.log` geç kalır): argüman `sanitize`'dan geçirilmiş yeni bir nesneyle değiştirilir ve mesaj yoksa sabit mesaj konur. Aynı denetim `child`/`setBindings` sarmalayıcısında, `req`/`res`/`err` serializer'larında ve `errorHandler`'da (A4). `__proto__` anahtarı atlanır.
- **Test (gerçek saldırgan `Proxy` örnekleri):** her tuzağı sayan `Proxy`; her tuzakta fırlatan `Proxy`; `Proxy.revocable` sonrası iptal; `Proxy` prototipli hata; iç içe `{a:{b:proxy}}`; dizi `Proxy`'si; `err`, `cause`, `errors`, child binding ve `req.log` içinde `Proxy`. Ölçüt: tuzak sayacı **0**, sızıntı yok, fırlatma yok.
- **Kalan risk:** `%o` gibi ek argümanlar (A2m lint); `pino-http`'nin `res.err`'e `Proxy` verilmesi **denenmedi**.

### Güvenlik gerekçesi
Bugün yalnız 1 seviye ve tam ad maskeleniyor; child bindings hepsini atlıyor; `phone_e164`, `recipient_name` gibi şema adları kaçıyor. `toJSON`/getter çalıştırmak, log çağrısında rastgele kod çalıştırmaktır.

### Test
`log-redaction-deep.test.ts`: derin nesne ve dizi; `phone_e164`, `recipientName`, `contact_phone_e164`; child, torun, `setBindings`, `req.log.child`; döngü, `Map`, `Buffer`, `Date`. **Düşmanca girdi:** kendi `toJSON`'u olan ve fırlatan nesne, fırlatan getter (üst ve iç seviye, dizi öğesi), `Proxy`, sınıf örneği, `__proto__` anahtarı; sayaçla **kullanıcı kodunun 0 kez çağrıldığı** doğrulanır.

### Başarı ölçütü
Hassas anahtarlarda 0 sızıntı; 0 kullanıcı kodu çağrısı; hiçbir girdide fırlatma yok; mevcut 3 maskeleme testi değişmeden geçer; hız ölçütü PB'de.

**Ölçüldü (prototip):** getter/`toJSON`/`Proxy` için 0 çağrı ve fırlatma yok. **Mikro ölçüm (gerçek API yükünü temsil etmez):** tek küçük nesne, boş hedef, tek iş parçacığı, HTTP yok: 8,3 µs/log; aynı koşuda bugünkü ayar 1,7 µs/log. Üst seviyede fırlatan `err` getter'ı, mesaj verilmezse Pino'nun **kendisini** düşürüyor; `hooks.logMethod` ile düşmüyor. Hook zorunludur ve ayrı testi olmalı.

### Geri alma
`createLogger`'daki `hooks` ve sarmalayıcı kaldırılır; A1 kalır.

### Kalan risk
Adı hassas görünmeyen alandaki veri (`contact: "+963…"`, `name`) ve serbest dizge yakalanmaz. Sınıf örnekleri `"[Object]"` olur (teşhis kaybı). Geniş eşleşme `tokenCount` gibi zararsız alanları gizleyebilir. `child()` sarmalaması Pino sürüm değişiminde testle korunmalı. `hooks.logMethod` her log çağrısında çalışır; gerçek maliyeti bilinmiyor (PB).

---

## A2m. `msg` alanı

### Tarama sonucu (test dışı 145 kaynak dosya)

| Yer | `msg` | Durum |
|---|---|---|
| `app.ts:45`; `main.ts:15, 22, 24, 33`; `errorHandler.ts:73, 82` | sabit dizge | **İnterpolasyon veya değişken mesaj yok** |
| `pino-http` varsayılanları | `request completed` / `request errored` | kütüphane sabiti; özel mesaj fonksiyonu yok |
| `apps/web/app/entry.server.tsx:91` | `console.error(error)` | Pino dışında → alt iş **W** |
| `apps/web` `start` (`react-router-serve`) | `morgan("tiny")` yöntem + URL yazar | Pino dışında → alt iş **W** |
| `config/env.ts:64` | interpolasyonlu `throw` | log çağrısı değil; stderr'e gider (A5) |

### Teknik çözüm
1. **Lint kuralı** (`packages/config`; yapılandırma değişikliği, onay gerekir): `log`/`logger` (`*.log`, `*.logger` dahil) seviye çağrılarında yalnız `("sabit")` veya `(nesne, "sabit")`; interpolasyon, birleştirme, değişken mesaj, ek argüman ve mesajsız çağrı hatadır. API için ayrıca `no-console`.
2. **Test:** kuralın kötü/iyi örnekleri (mevcut `lint-guards` deseninde).
3. **Çalışma anı:** `hooks.logMethod` tek nesne argümanında sabit mesaj koyar (`err.message`'ın `msg`'a kopyalanmasını önler). Bugünkü 7 çağrının hiçbirinin çıktısı bundan etkilenmez.
4. Nesne içindeki `msg` anahtarı yazılmaz (A2 listesi).

**Mevcut mesajlar aynen kalır.** Sürüm 5: serbest mesaj ve fazla argümanlar çalışma anında da reddedilir (V5.2).

### Güvenlik gerekçesi
Mesaj dizgesi taranamaz. Ölçüldü: `%o` argümanı `toJSON` çağırıp değeri `msg`'a yazıyor.

### Test ve başarı ölçütü
Prototip kural: 9 kötü örneğin 9'u yakalandı, 6 iyi örneğin 0'ı; mevcut kaynakta mesaj ihlali 0, `no-console` 1 (web). Ölçüt: aynı sonuç ve `pnpm lint` geçer.

### Geri alma
Kural ve testi kaldırılır; hook A1 ile birlikte kalır.

### Kalan risk
Yakalanmayan biçimler (ölçüldü): `const { info } = logger`, `logger["info"](x)`, başka adlı değişken (`l2`, `audit`). Tür bilgili kural daha güçlü olur; **denenmedi**. Sabit olmayan ama güvenli mesajlar da reddedilir.

---

## A3. `req`/`res`, URL, `X-Request-Id`, `instance`

### Teknik çözüm
- `req`: `id`, `method`, `headers` = yalnız, varsa, maskeli `authorization`/`cookie` (mevcut test bekliyor; V5.1: `content-type` ve `content-length` yazılmaz). **Ham yol, sorgu, params, referer, user-agent, IP yok.**
- Yol yerine **bildirilmiş rota şablonu** (A3.1). Güvenli tam şablon yoksa sabit `"unmatched"`. `req.baseUrl`, `req.originalUrl`, `req.path` loglanmaz.
- `res`: yalnız `statusCode`. `wrapSerializers: false` (açıkken `safeError` ham hatayı alamaz; kapalıyken `res` serializer'ı zorunlu).
- `errorHandler.ts`: `instance` = sorgusuz yol (`API_CONTRACTS.md` §1).

### A3.1 Rota şablonu kaydı
**Sorun (ölçüldü):** hata yolunda router, `req.baseUrl`'ü geri alıyor (`/v1/boom/:t` yerine `/boom/:t`). `req.baseUrl` başarı yolunda ise **gerçek parametre değerlerini** taşıyor. Express 5'te mount şablonu çalışma anında güvenilir biçimde okunamıyor.

**Teknik çözüm:** `declareRoute(router, "/v1/stores/:storeId/orders/:n", "/:n")`: `router.route(path)` nesnesi → sabit tam şablon (`WeakMap`). Logda `templates.get(req.route) ?? "unmatched"`; `pino-http`'nin `customSuccessObject`/`customErrorObject`'i ile (yalnız tamamlanma anında). `notFound`, `req.route`'u temizler. Aynı router iki yere bağlanmaz.

**Prototip (9 yol + `pino-http`):** parametreli mount, iç içe router, senkron ve async hata rotası tam şablonu verdi; bildirilmemiş rota, `next()` ile düşen istek, 404 ve bozuk kodlanmış yol `unmatched`; hiçbir değer yazılmadı; satırda tek `route` alanı.

**Test:** parametreli mount; 2 düzeyli iç router; hata rotası (sync/async); bildirilmemiş rota; 404; büyük harf/sondaki `/`; ayrıca tarama testi: router yığınındaki her rota kayıtlı **ve** kayıtlı şablon `route.path` ile bitiyor.

**Kalan risk:** Şablon elle yazılır; yanlış önek yazılabilir (her rotaya istek atan test gerekir). Tarama testi router'ın iç yapısına dayanır (`router` 2.3.0). `app.use` tabanlı işleyiciler ve gövde ayrıştırma hataları `unmatched` olur.

### A3.2 `X-Request-Id`
**Varsayılan öneri:** kimliği **her zaman sunucu üretir** (`randomUUID`); gelen başlık kullanılmaz ve loglanmaz. Yanıt başlığı ve problem gövdesindeki `requestId` bu kimliktir.

**Geriye dönük uyumluluk — davranış değişikliğidir:**
- `API_CONTRACTS.md` satır 27, biçimi uygun gelen değerin istek kimliği **olarak kullanıldığını** yazıyor: sözleşme metni değişmeli (bu görevde değiştirilmedi).
- Değişmesi gereken testler: `app.test.ts` "echoes a well-formed incoming request id…" (`abc-123`); `cors.test.ts` "X-Request-Id: a well-formed id sent cross-origin comes back…" (`client-42`, `client-43`).
- İstemci kendi kimliğiyle eşleştirme yapamaz; yanıttaki kimliği okumalıdır. `apps/web` ve `apps/admin` kaynağında bu başlığı gönderen kod bulunmadı.
- CORS'ta başlık izinli kalır (yoksa gönderen tarayıcı istemcisinin ön denetimi başarısız olur).

**Seçenek (yalnız gerekli görülürse):** ayrı `clientRequestId` log alanı; yalnız UUID biçimi; `requestId` yerine asla geçmez.

**[AÇIK]** Sözleşme ve test değişikliği onayınız olmadan yapılmaz. Onay yoksa ara yol: ≤64 karakter ve UUID değilse 7+ ardışık rakamı reddet (mevcut testlerin geçmesi beklenir; sezgisel).

### Güvenlik gerekçesi
Sorgu, `Referer`, yol parametresi ve istemci kimliği jeton veya kişisel veri taşıyabilir (K4, K5).

### Test
- `?token=…&phone=…`, `Referer`, `User-Agent`, `X-Forwarded-For` ile 200/404/415/500.
- **Yol senaryoları:** `/reset/<jeton>`, `/users/<e-posta>`, `/t/<telefon>`, yüzde-kodlu değer, büyük harf ve sondaki `/`, eşleşmeyen yol, iç router, parametreli bağlama, hata yolu. Hiçbirinde değer log'da olmamalı.
- `X-Request-Id`: telefon, JWT, 129 karakter, boşluklu değer.

### Başarı ölçütü
Değerlerin hiçbiri log'da yok; log ↔ yanıt kimliği eşleşir; `instance: "/no-such-route"` testi ve `redaction.test.ts` geçer.

### Geri alma
`app.ts`, `errorHandler.ts`, `requestId.ts` yedekten.

### Kalan risk
404'lerde yol görünmez. Yanıttaki `instance`, yolu istemciye geri yazar. Barındırma/proxy erişim logları ham URL'yi yine yazar. Kural: **jeton ve kişisel veri URL'ye konmaz.**

---

## A4. Express yedek hata yolu

- **`Proxy` denetimi:** bugünkü `errorHandler`, `"type" in err` ve `err instanceof HttpError` kullanıyor; prototip zincirinde `Proxy` varsa ikisi de tuzak çalıştırır ve fırlatırsa `finalhandler`'a düşer (kod okuması + A2.1 ölçümü). Çözüm: ilk satırda `hasProxyInChain(err)`; `true` ise genel 500 ve `{type: "Proxy"}` logu; değilse `type` tanımlayıcıdan okunur, sonra `instanceof HttpError`. Test: fırlatan `Proxy`, `Proxy` prototipli hata → 500 problem+json, tuzak 0, `console.error` 0.
- **Teknik çözüm:** `errorHandler`'da `res.headersSent` ise `next(err)` yerine güvenli `logger.error({ err, requestId }, "error after headers were sent")` ve `res.destroy()`.
- **Güvenlik gerekçesi:** `finalhandler` `console.error` ile mesaj ve `detail` yazıyor (ölçüldü, express 5.3.0).
- **Test:** Kısmi yanıt yazıp hata veren rota; `console.error` casusu.
- **Başarı ölçütü:** 0 çağrı; istemci bağlantı hatası görür; güvenli log satırı var. (Prototip: `ECONNRESET`, 0 çağrı.)
- **Geri alma:** `errorHandler.ts` yedekten.
- **Kalan risk:** `errorHandler`'ın kendi içinde oluşan hata yine `finalhandler`'a düşebilir; gövdesi `try` ile korunmalı ve test edilmeli.

---

## A5. Havuz, süreç, dinleme ve kapanış

### A5.1 `pg` dinleyicileri (gerçek PostgreSQL 16 ile ölçüldü)

| Kurulum | Boştaki bağlantı kesilince | İşlemdeki bağlantı kesilince |
|---|---|---|
| Yalnız `pool.on("error")` | 1 olay | **`uncaughtException`** |
| `pool` + `connect`'te kalıcı client dinleyicisi | **2 log (çift)** | çökme yok |
| `pool` + `acquire`'da ekle, `release`'de kaldır | 1 log | çökme yok |

- **Teknik çözüm:** Üçüncü satır. Sorgular arasında kopmada client iki olay üretiyor (`57P01`, ardından `Connection terminated unexpectedly`): her alınışta yalnız ilki loglanır. Loglar güvenli serializer'dan geçer (`err.client` yazılmaz).
- **Ayrım:** bu log "bağlantı koptu" bilgisidir; isteğin hatası ayrıca `errorHandler`'da bir kez loglanır. İki satır beklenen davranıştır.

### A5.2 Bozuk client ve `withTransaction`
Ölçülen tehlikeler:

| Durum | Sonuç |
|---|---|
| Açık işlemdeki sağlam client argümansız `release()` | **aynı client `idle in transaction` olarak yeniden veriliyor** |
| Kopmuş client argümansız `release()` | havuz atıyor |
| Yutulan SQL hatasından sonra `COMMIT` | **hatasız döner, aslında `ROLLBACK`** |
| drizzle `db.transaction(pool)`: `BEGIN` başarısız | **client havuza dönmüyor (sızıntı)** |
| drizzle: işlem içinde kopma | `ROLLBACK` hatası **asıl hatayı gizleyebiliyor** |

- **Teknik çözüm** (`db/transaction.ts`):
  1. `client = await pool.connect()` ve hata dinleyicisi.
  2. `drizzle(client).transaction(...)`; bırakma bizde.
  3. `fn` sonrasında `select 1`: işlem bozuksa `25P02` ile fırlatır (sessiz `ROLLBACK` olmaz).
  4. `fn`'in hatası saklanır ve **o** fırlatılır.
  5. `finally`: client yalnız başarıda veya "`fn` hata verdi ve `ROLLBACK` başardı" durumunda yeniden kullanılır; diğer her durumda `release(true)`.
  6. Yeniden deneme yalnız `40001`/`40P01` (`err.cause.code`), tüm işlem için. **`COMMIT` sırasında kopmanın sonucu bilinmez:** otomatik tekrar yok; idempotency anahtarı çözer.
- **Prototip sonucu:** başarı, `fn` hatası, yutulan hata, `COMMIT`'te ertelenmiş FK, iki tür kopma, iç içe savepoint: hepsinde dışarıda kalan client 0, beklenmeyen satır 0.
- **[AÇIK]** `transaction.ts` M3 altyapısıdır. Öneri: A5'te yalnız dinleyiciler; `withTransaction` M3'te bu tasarımla.

### A5.3 Süreç hataları
- Yeni `lib/processHandlers.ts`: `uncaughtException`, `unhandledRejection` → güvenli `fatal` log, **çıkış 1**. `main.ts`'in en başında kurulur. Bu log da yığın içermez (A1.2); S1 seçilirse yalnız konum satırları eklenir.
- `loadEnv` davranışı değişmez; yalnız bu çağrı `try/catch` ile sarılır ve mesajı stderr'e yazılır (ayar adları ve reddedilen origin'ler; `DATABASE_URL` değeri yok).

### A5.4 Dinleme
`app.listen(port, cb)` **kullanılmaz**: Express 5 dinleme hatasını aynı geri çağrıya verir; bugün dolu portta süreç "api listening" yazıp çıkış 0 veriyor (gerçek `main.ts` ile ölçüldü).

```ts
const server = http.createServer(app);
server.on("error", (err) => {
  if (server.listening) logger.error({ err }, "server error");
  else void failStartup(err); // fatal log, havuzu kapat, çıkış 1
});
server.once("listening", () => logger.info({ port: env.PORT, env: env.NODE_ENV }, "api listening"));
server.listen(env.PORT);
```

Başarı mesajı **yalnız** `listening` olayında yazılır. (Ayrı betikte doğrulandı: dolu portta yalnız `error: EADDRINUSE`, `server.listening = false`.)

### A5.5 Kapanış
Mevcut akış korunur (`server.close` → `pool.end`, 10 sn zorunlu çıkış).

### Güvenlik gerekçesi
Veritabanı kopması API'yi düşürebiliyor; Node'un varsayılan çıktısı `detail` yazıyor; açık işlemli client başka isteğin verisini karıştırabilir.

### Test

| # | Test | Ortam |
|---|---|---|
| P1 | Boştaki bağlantı kesilir → süreç yaşar, **tam 1** log, sonraki sorgu yeni backend | DB |
| P2 | İşlemdeki bağlantı kesilir (sorgu arasında / sorgu sırasında) → `uncaughtException` yok, alınış başına 1 log | DB |
| P3 | Kopan client yeniden verilmez (backend pid değişir); `totalCount` temiz | DB |
| P4 | Havuz logunda `client`, kullanıcı, host yok | DB |
| P5 | `withTransaction`: A5.2'deki her satır (M3'te) | DB |
| P6 | Alt süreçte fırlatma / reddedilen promise → çıkış 1, tek `fatal`, stderr'de `detail` yok | DB'siz |
| P7 | **Dolu port, gerçek `main.ts`** (`node --import tsx src/main.ts`; ortam değişkenleri açıkça verilir; portu test tutar) → çıkış 1, `EADDRINUSE`, "api listening" **yok** | DB'siz |
| P8 | Boş port, gerçek `main.ts` → "api listening" bir kez, `/healthz` 200 | DB'siz |
| P9 | Eksik `DATABASE_URL` → anlaşılır mesaj, çıkış ≠ 0 | DB'siz |
| P10 | SIGTERM: süren istek tamamlanır, çıkış 0; takılan istek → 10 sn sonra çıkış 1 | DB'siz |

### Başarı ölçütü
P1–P4 ve P6–P10 geçer (P5 M3'te); mevcut 4 entegrasyon testi geçer.

### Geri alma
`main.ts`, `db/client.ts` yedekten; `processHandlers.ts` silinir.

### Kalan risk
Süreci yeniden başlatma barındırmanın görevi (D-08 seçilmedi). `acquire`/`release` olay imzaları `pg-pool` sürümüne bağlı. PostgreSQL **sunucu** logu `DETAIL` ve deyimleri yazar (barındırma ayarı). `loadEnv` mesajı reddedilen origin değerlerini stderr'e yazar.

---

## BP. A1, A2, A2.1, A3, A4, A5 birleşik prototip doğrulaması

- **Teknik çözüm:** deponun **depo dışında** bir kopyasında planlanan A1–A5 değişiklikleri birlikte uygulanır (`main.ts`, `app.ts`, `errorHandler.ts`, logger, serializer'lar, havuz ve süreç işleyicileri). Depoya hiçbir şey yazılmaz; yeni bağımlılık yoktur.
- **Güvenlik gerekçesi:** parçalar ayrı ayrı denendi; birlikte etkileşimleri (hook + `pino-http` + child + rota kaydı + süreç çıkışı) denenmedi.

| # | Birleşik senaryo | Kapsadığı |
|---|---|---|
| M1 | Mevcut API testleri değiştirilmeden (yalnız A3.2 onaylanırsa listelenen 2 test) | geriye uyumluluk |
| M2 | Mevcut 4 veritabanı testi (geçici PostgreSQL) | A5 |
| M3 | Gerçek süreç: 200/404/415/500 istekleri; sorgu, yol, başlık, gövde içinde örnek değerler; stdout+stderr taranır | A1–A3 |
| M4 | Rotadan drizzle/`pg` hatası, `Proxy`, getter'lı hata, sahte yığın, kısmi yanıt sonrası hata | A1, A2.1, A4 |
| M5 | `req.log.child` ile derin nesne ve `Proxy` | A2 |
| M6 | İstek sürerken `pg_terminate_backend`; boşta kopma; dolu port; SIGTERM; yakalanmamış hata | A5 |
| M7 | 200 eşzamanlı karışık istek; her log satırının `requestId`'si kendi yanıtıyla eşleşir | etkileşim |

- **Test yöntemi:** M1–M7 tek komutla; her senaryoda gizli değer taraması, tuzak/getter sayacı, `console.*` casusu.
- **Başarı ölçütü:** sızıntı 0; kullanıcı kodu çağrısı 0; beklenmeyen çıkış 0; M1 ve M2 tamamı geçer; her satır geçerli JSON.
- **Geri alma:** kopya silinir; depo etkilenmez (önce/sonra hash denetimi).
- **Kalan risk:** kopya ile depo arasında uygulama sırasında sapma olabilir; aynı senaryolar depoda da test dosyası olarak çalıştırılmalıdır. Barındırma ve gerçek CI kapsam dışı.

---

## PB. Performans kıyas planı

**Mevcut durum:** 1,7 → 8,3 µs/log yalnız **mikro ölçümdür**; API gecikmesi veya kapasitesi hakkında sonuç vermez. Pilot trafik hacmi bilinmiyor; aşağıdaki düzeyler yapay yük basamaklarıdır, tahmin değildir.

- **Teknik çözüm:** aynı makinede, aynı betikle A = bugünkü yapılandırma, B = BP prototipi. Yük üreteci Node `http` + `perf_hooks` ile yazılır (yeni bağımlılık yok). Log çıktısı gerçek bir dosyaya veya boruya gider.

| Boyut | Değerler |
|---|---|
| İstek hızı | 50, 200, 500 istek/sn ve doygunluk |
| Eşzamanlı istek | 10, 50, 200 |
| Karışım | %90 başarı, %5 4xx, %4 5xx (drizzle benzeri `cause` zinciri), %1 büyük nesne logu |
| Ek senaryolar | hata patlaması (%100 5xx, 30 sn); veritabanı kopması sırasında; yavaş log hedefi |
| Ölçümler | p50/p95/p99 gecikme, işlem hacmi, istek başına CPU, olay döngüsü gecikmesi, RSS, istek başına log baytı |
| Yöntem | ısınma, A/B dönüşümlü, her hücre 5 tekrar, medyan ve yayılım; ayrıca mikro taban (1,7 µs/log) aynı koşuda yeniden ölçülür |

- **Güvenlik gerekçesi:** yavaş loglama veya büyük nesneler hizmeti tıkayabilir (kaynak tüketimi).
- **Başarı ölçütü (öneri, [AÇIK]):** 200 istek/sn'de p95 artışı ≤ %5 veya ≤ 1 ms; doygunluk hacmi düşüşü ≤ %10; p99 olay döngüsü gecikmesi belirgin artmıyor; bellek artışı sürekli büyümüyor.
- **Geri alma:** ölçüm depo dışında; depo etkilenmez. Ölçüt aşılırsa `sanitize` sınırları (derinlik, anahtar sayısı) düşürülür ve güvenlik testleri yeniden koşulur.
- **Kalan risk:** kapsayıcı ölçümü üretim barındırmasını temsil etmez.

---

## W. Web sunucusu logları (W1 ve W2 ayrı ayrı onay ister)

**A1–A3 bu sorunları çözmez:** `apps/web` API'nin logger'ını kullanmaz.

| Kaynak | Ne yazıyor | Doğrulama |
|---|---|---|
| `@react-router/serve` içindeki `morgan("tiny")` (kütüphanede sabit, ayar yok) | yöntem + **tam URL** (yol ve sorgu) | **Ölçüldü:** mevcut build'e 3 istek; 3 satırda da örnek gizli değer (arama sorgusu dahil) |
| `entry.server.tsx` `onError` → `console.error(error)` | hata mesajı ve nesnesi | kod okuması |
| React Router varsayılan `handleError` (`entry.server` dışa aktarmıyor) → `console.error` | loader/action/render hataları | kod okuması (`react-router` 7.18.7) |

### W1. Uygulama hataları — ayrı onay
- **Teknik çözüm:** `entry.server.tsx`'te `handleError` dışa aktarılır ve `onError`'daki `console.error` aynı güvenli yazıcıya bağlanır (hata türü ve kod; mesaj ve yığın yok, A1.2).
- **Güvenlik gerekçesi:** Hata metni arama sorgusu veya kullanıcı girdisi içerebilir.
- **Test:** loader, render (kabuk öncesi/sonrası) hatası tetiklenir; stdout+stderr yakalanır.
- **Başarı ölçütü:** örnek değer 0; hata yine görünür (tür ve kod).
- **Geri alma:** `entry.server.tsx` yedekten.
- **Kalan risk:** `console.*` başka yerden çağrılabilir (web için `no-console` kuralı önerilir). **[AÇIK]** `safeError` web ile nasıl paylaşılacak: yeni ortak paket (mimari karar) veya web içinde küçük kopya.

### W2. Erişim logu — ayrı onay; yeni doğrudan bağımlılık ayrıca onaylanmadan eklenmez
- **Teknik çözüm (seçenekler):** (a) `react-router-serve` yerine kendi sunucu dosyası; erişim logu yalnız yöntem, durum, süre (URL yok) — **öneri**; `express`, `@react-router/express`, `compression` doğrudan bağımlılık olur (**onay gerekir**); (b) `pnpm patch` ile `morgan` satırı (sürüm yükseltmede bakım); (c) kabul edip barındırmada süzmek.
- **Güvenlik gerekçesi:** `?q=` alanına kullanıcı telefon/adres yazabilir.
- **Test:** build edilen sunucu geçici portta; yol ve sorguda örnek değerler; çıktı taranır. (a) için ayrıca statik dosya `Cache-Control`, sıkıştırma, güvenli kapanış; mevcut web testleri ve Playwright.
- **Başarı ölçütü:** örnek değer 0; mevcut sonuçlar aynı.
- **Geri alma:** `start` betiği `react-router-serve`'e döner.
- **Kalan risk:** (a) `react-router-serve` davranışının elle sürdürülmesi; CDN/proxy erişim logları yine URL yazar. **[AÇIK]** seçenek ve yeni bağımlılıklar.

---

## B. `packages/money` `beforeAll`

- **Teknik çözüm:** `test/lint-guards.test.ts`'te mevcut `beforeAll`'dan sonra yalnız ekleme:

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

Test adları, beklentiler, zaman aşımları, `vitest.config.ts`, kapsam eşiği değişmez.

- **Güvenlik gerekçesi:** Kayan nokta yasağının testleri güvenilir olmalı.
- **Test:** `test:coverage` 8 kez, CPU yükünde 4 kez, `test` 3 kez, `pnpm verify`, lint, Prettier; koruma kuralı geçici **kopyada** kapatılınca testler düşmeli.
- **Başarı ölçütü:** hepsi 133/133; kapsam 164/164 ve 126/126; en yavaş kanca < 8 sn. (Geçici kopyada 8/8 ve 4/4, en yavaş 6,9 sn; tek kancalı biçim 8'de 6 kez başarısız.)
- **Geri alma:** Eklenen blok silinir (`9a58ded48ef9c7f2`).
- **Kalan risk:** Daha yavaş CI makinesinde `apps/web` kancası 10 sn'yi aşabilir; gerçek CI hiç çalışmadı **[AÇIK]**.

---

## C. D1, D5, D6 entegrasyon testleri — **M3 izni gerektirir**

### C.1 Dosyalar ve sıra (`apps/api/test/db/`)
1. `harness.ts` (test başına veritabanı, benzersiz roller, `pg_locks` ile bekleme) → 2. `roles.test.ts` (D1-1…4, 6, 7) → 3. `immutability.test.ts` (D1-5, `TRUNCATE`) → 4. `transaction.test.ts` (D5-1…3, 6 ve A5.2) → 5. `outbox-retry.test.ts` (D5-4) → 6. `inventory-concurrency.test.ts` (D5-5; tablo M6 ise ertelenir) → 7. `idempotency.test.ts`. Tanımlar: `M3_PREP_FINAL_DECISIONS.md` §4.2.

### C.2 D6 saklama kuralı (öneriniz; "deterministik" tanımı eklendi)

| Sonuç | Saklanır mı | Anahtar |
|---|---|---|
| 2xx | evet | tüketildi |
| İşlem içinde, **alan kuralının açıkça ürettiği** ret (`OUT_OF_STOCK`, `PRICE_CHANGED`, `COD_LIMIT_EXCEEDED`, `INVALID_STATE_TRANSITION`, `INSUFFICIENT_AVAILABLE_BALANCE` …) | **evet** | tüketildi |
| Kimlik doğrulama (401), rol/sahiplik (403, işlem içinde de), rate-limit (429) | hayır | tüketilmedi |
| İşlem öncesi doğrulama (400, 413, 415, 422 `VALIDATION_FAILED`) | hayır | tüketilmedi |
| `409 REQUEST_IN_PROGRESS`, `422 IDEMPOTENCY_KEY_REUSED` | hayır | ilk kayıt değişmez |
| 5xx, bağlantı hatası, `40001`, `40P01`, `55P03`, beklenmeyen DB hatası | hayır | geri alınır |

- "Deterministik", alan kodunun attığı ayrı bir hata türüyle belirtilir. **Ham DB hatası kendiliğinden saklanmaz** (ör. `23505` yalnız alan kodu bilerek çevirirse).
- Stok veya fiyat sonradan değişebilir; aynı anahtar yine saklı reddi döndürür. İstemci yeni deneme için **yeni anahtar** kullanmalıdır. Bu `API_CONTRACTS.md`'ye yazılmalıdır (bu görevde yazılmadı).
- Kimlik ve sahiplik kontrolü **saklı yanıtı döndürmeden önce** de yapılır.

**Ön doğrulama mı, deterministik iş reddi mi? (durum kodu değil, karar anı ve dayanağı belirler)**

| Soru | İşlem öncesi doğrulama | Deterministik iş reddi |
|---|---|---|
| Karar neye dayanıyor | yalnız istek, kimlik ve sabit yapılandırma | veritabanındaki **değişebilir** durum |
| Nerede | `BEGIN`'den önce, kilitsiz | anahtar eklendikten sonra, kilit veya koşullu yazma altında |
| Aynı istek sonra farklı sonuç verebilir mi | hayır | evet |
| Saklama | yok, anahtar boş kalır | saklanır |

- İşlem öncesinde durum okuyan bir "ön kontrol" yetkili sayılmaz: reddederse saklanmaz; aynı kural işlem içinde yeniden denetlenir.
- Aynı 422 her iki sınıftan gelebilir: ayrımı atan hata türü yapar. İstisna: 403 işlem içinde de saklanmaz (tabloda).

**`412` — karar verilmedi [AÇIK].**
- `If-Match` yok veya biçimsiz: yalnız isteğe bağlıdır → ön doğrulama ölçütüne uyar (durum kodu ayrıca belirlenmeli).
- `ETag` uyuşmazlığı: değişebilir duruma bağlıdır; ön doğrulama ölçütüne uymaz. Saklanıp saklanmayacağı açık:
  - **Saklanırsa:** `request_hash` `If-Match`'i içermiyorsa istemci güncel `ETag` ile aynı anahtarda sürekli eski 412'yi alır; içeriyorsa `422 IDEMPOTENCY_KEY_REUSED` alır. Her iki durumda yeni anahtar gerekir.
  - **Saklanmazsa:** anahtar geri alınır; istemci kaydı yeniden okuyup aynı anahtarı kullanabilir. Kural tablosuna bir istisna eklenir.
- Ayrıca sözleşme, hangi idempotent uçların `If-Match` istediğini tek tek yazmıyor.

### C.3 Savepoint / işlem tasarımı

```
BEGIN
  SET LOCAL lock_timeout = …
  INSERT idempotency_keys … ON CONFLICT DO NOTHING
  SET LOCAL lock_timeout = 0
  rowCount 0 → kayıt okunur: hash aynı → saklı yanıt; farklı → 422
  SAVEPOINT biz
    iş
  başarı      → RELEASE biz; anahtar UPDATE (2xx)
  alan reddi  → ROLLBACK TO biz; anahtar UPDATE (4xx)
  diğer hata  → ROLLBACK (anahtar da silinir)
COMMIT
```

Etkileri:
- Anahtar satırı savepoint'ten **önce** eklenir; `ROLLBACK TO` onu korur. İşin satırları geri alınır, savepoint sonrası kilitler bırakılır.
- Reddedilen denemenin **denetim kaydı** tutulacaksa `ROLLBACK TO` sonrasında yazılır.
- `withTransaction`, alan reddini işlemi geri almadan **sonuç olarak** döndürmelidir (işlemden dışarı hata fırlatılmaz).
- **Ertelenmiş kısıtlar** (ör. `ledger_transactions_balanced`): `COMMIT`'te patlarsa anahtar dahil her şey geri alınır (ölçüldü). Deterministik iş kuralları `COMMIT`'e bırakılmaz, savepoint içinde kontrol edilir. Ertelenmiş kısıt ihlali program hatası sayılır: 500, saklanmaz. Savepoint içinde `SET CONSTRAINTS ALL IMMEDIATE` de yakalar (ölçüldü), ancak `DATABASE_DESIGN.md` uygulamanın bunu yapmadığını yazıyor; kullanılmaması önerilir.

### C.4 Güvenlik gerekçesi, test, ölçüt, geri alma, risk
- **Güvenlik gerekçesi:** Çifte sipariş/ödeme, yetki aşımı ve kilit birikmesi.
- **Test:** `M3_PREP_FINAL_DECISIONS.md` D6-1…6 ve ek olarak: C.2 tablosunun her satırı; redden sonra iş satırı 0 ve tekrar istekte aynı yanıt; 401/429/doğrulama sonrası aynı anahtar kullanılabiliyor; ertelenmiş kısıtta anahtar yok; iş kilidindeki `55P03` `409` sayılmıyor.
- **Başarı ölçütü:** gerçek PostgreSQL ≥ 16; hepsi geçer; 20 ardışık çalıştırmada kararsız test yok. `TEST_DATABASE_URL` yoksa atlanma raporda açıkça yazılır.
- **Geri alma:** yeni dosyalar silinir, test veritabanları düşürülür; yayımlanmamış migration geri alınabilir.
- **Kalan risk / [AÇIK]:** `412` (C.2); saklanan yanıtta kişisel veri ve eski `requestId`; süresi dolup silinen anahtarın `orders.checkout_idempotency_key` benzersizliğiyle etkileşimi; CI'da test veritabanı yok. C.3 yalnız SQL düzeyinde denendi; API kodu yok.

---

## D. Etkilenecek dosyalar, bağımlılık, uyumluluk, regresyon

| Dosya | Adım | Tür |
|---|---|---|
| `apps/api/src/lib/serializers.ts` | A1–A3 | yeni |
| `apps/api/src/lib/logger.ts` | A1, A2, A2m | değişir |
| `apps/api/src/app.ts`, `middleware/errorHandler.ts`, `middleware/requestId.ts` | A3, A4 | değişir (CORS koduna dokunulmaz) |
| Rota kaydı (`apps/api/src/lib/routes.ts`) | A3 | yeni |
| `apps/web/app/entry.server.tsx`, web sunucu dosyası, `apps/web/package.json` | W | değişir/yeni (**ayrı onay**) |
| `docs/API_CONTRACTS.md` satır 27; `app.test.ts`, `cors.test.ts` | A3.2 (i) | değişir (**ayrı onay**) |
| `apps/api/src/lib/processHandlers.ts` | A5 | yeni |
| `apps/api/src/main.ts`, `db/client.ts` | A5 | değişir |
| `apps/api/test/log-errors*.test.ts`, `log-redaction-deep.test.ts`, `log-http.test.ts`, `process.test.ts`, `pool.integration.test.ts` | A | yeni |
| `packages/config` ESLint yapılandırması ve testi | A2m | değişir (**ayrı onay**) |
| `packages/money/test/lint-guards.test.ts` | B | değişir (yalnız ekleme) |

- **Yeni bağımlılık:** A adımlarında yok; W2 (a) doğrudan bağımlılık ekler. Ücretli servis yok.
- **HTTP davranışı:** `instance` sorgusuz; başlık sonrası hatada bağlantı kesilir; `X-Request-Id` önerisi kabul edilirse istemci değeri yankılanmaz (sözleşme ve 2 test değişir).
- **Log biçimi:** `req.url` kalkar, `route` gelir; yanıt başlıkları kalkar.
- **Süreç:** dinleme hatasında çıkış 1.
- **Regresyon:** her adımda `apps/api` testleri ve typecheck; A sonunda `pnpm verify` (son bilinen: web 615, money 133, contracts 47, i18n 44, ui 12, config 12, api 85 + 4 atlanan; Playwright 123 + 25 atlanan), 4 DB testi geçici örneğe karşı, D-39 6/6.
- **Manifest:** yeni/değişen dosyalar için güncelleme ayrı onay.
- **Geri alma:** A0 arşivi. **Kalan risk:** tasarımın bütünü mevcut test takımına karşı **çalıştırılmadı**.

## E. İnsan güvenlik incelemesinde onaylanacaklar

| # | Nokta |
|---|---|
| H1 | Hata mesajlarının hiç loglanmaması |
| H2 | Tam SQLSTATE listesi ve doğrulanmış kaynak (V5.6); ayrıntıların hiçbir kodda yazılmaması; `RAISE` kuralı; sınıf adı listesi |
| H3 | Tanımlayıcı adlarının loglanması |
| H4 | Anahtar listesi, `"[Object]"` kuralı, yakalanmayan serbest metin |
| H5 | `msg` lint kuralı ve atlatma yolları |
| H6 | Rota şablonu loglama; `X-Request-Id` seçimi |
| H7 | Ölümcül hatada çıkış; `loadEnv` mesajının stderr'e yazılması |
| H8 | `withTransaction` kuralları (E-03) |
| H9 | D1 rol matrisi, `PUBLIC EXECUTE`, `TRUNCATE` (E-03) |
| H10 | D6 saklama kuralı ve savepoint akışı (E-03) |
| H11 | `Proxy` denetim sırası; `stack` için S0/S1 |
| H12 | Web sunucusu logları ve seçilen W2 yolu |

İnceleme yapılmadan E-03/E-06 kapanmaz; bu plan veya uygulanması inceleme yerine geçmez.

## F. Açık kararlar ve doğrulanmamışlar

**Kararınız gerekiyor**
1. BP'nin çalıştırılması (depo dışı), ardından A0–A5 sırası.
2. SQLSTATE: **karara bağlandı** (V5.6: tam kod listesi).
3. A2 anahtar listesi ve sınıf örneklerinin `"[Object]"` olması.
4. A2m lint kuralı (yapılandırma değişikliği); fazla log argümanlarının çalışma anında atılması.
5. `X-Request-Id`: öneri sunucu üretimi (sözleşme + 2 test değişir).
6. `withTransaction`: A5'te mi M3'te mi (öneri M3).
7. B'nin uygulanması.
8. D6 tablosu; `412` saklansın mı.
9. W1 için ayrı onay; W2 için ayrı onay, (a)/(b)/(c) seçimi ve bağımlılık onayı; `safeError` paylaşım biçimi.
10. `stack`: S0 (öneri) veya S1.
11. PB kabul eşikleri.

**Riskler**
- Yığın ve mesaj olmadan hata teşhisi zorlaşır.
- Adı hassas görünmeyen alanlar ve serbest dizgeler maskelenmez.
- Log maliyetinin gerçek yük altındaki etkisi bilinmiyor.
- Web logları W onaylanana kadar sorgu ve yol yazmaya devam eder.

**Doğrulanmadı**
- Birleşik tasarım mevcut testlere karşı (prototipler depo dışında; proje koduna taşınmadı).
- `Proxy` `res.err` ile `pino-http`; `DOMException` ve body-parser hataları için `safeError`.
- Gerçek yük altında log hızı (PB çalıştırılmadı).
- BP çalıştırılmadı; S1'in `tsx`/build ile etkileşimi denenmedi; `stack`'siz serializer gerçek PostgreSQL ve `pino-http` ile yeniden koşulmadı.
- Değiştirilmiş `main.ts` üzerinde P7–P10.
- Tür bilgili lint kuralı.
- W1 (kod okuması; çalıştırılmadı); W2 seçeneklerinin hiçbiri denenmedi; morgan ölçümü 2026-12-22 tarihli mevcut build ile.
- D6 akışının uygulama koduyla davranışı; gerçek CI.
