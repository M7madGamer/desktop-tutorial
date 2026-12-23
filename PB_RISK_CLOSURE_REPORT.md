# PB-R1–PB-R6 Risk Kapatma ve A0–A5 Uygulama Raporu

Tarih: 2026-12-23. Ortam: tek bulut konteyneri, 4 çekirdek, Node 22, yerel PostgreSQL 16, TLS yok, yalnız sahte kimlik bilgileri. "Eski" = A0–A5 öncesi kaynak; "yeni" = bu görevin sonundaki kaynak.

## 1. Başlangıç durumu ve commit

- Depo `/home/user`, dal `docs/v0.4.2-model-review`, HEAD `810359eed70c47a1d4d75253f16f1a2aed7e7683`. Remote yok, stash yok, tek worktree. Görev sonunda HEAD aynı; **commit, stage, push, merge, deploy yapılmadı.**
- `apps/`, `packages/` ve `docs/reports/` git'te izlenmiyor. Bu yüzden geri dönüş git'le değil, A0 arşiviyle yapılır.
- A0: 351 dosyalık yedek (`SOUQ_A0_yedek_2026-12-23.tar.gz`, sha256 `0a168124e4d6d31f…`); açılıp depoyla karşılaştırıldı, eşleşti.
- D-39 başlangıçta 6/6 aynı.
- Temel çizgi `pnpm verify` çıkış 0: api 89, web 615, money 133, contracts 47, i18n 44, ui 12, config 12; Playwright 123 geçti, 25 atlandı.

## 2. A0–A5 tamamlanma durumu

| Aşama | Kapsam | Durum | Aşama sonu denetimi |
|---|---|---|---|
| A0 | Temel çizgi ve yedek | Tamam | yukarıda |
| A1 | Güvenli hata serializer'ı, kaynak takibi | Tamam | typecheck, lint temiz; api 137/137 |
| A2 | Alan izin listesi (V5.5) | Tamam | kalan 2 hata A3 ve A2m kapsamındaydı |
| A2m | Sabit mesaj: çalışma anı ve lint | Tamam | lint guard 32/32; api 155/156 (kalan 1: A3) |
| A3 | `req`/`res`, rota, `X-Request-Id`, `instance` | Tamam | 191/191 |
| A4 | Yedek hata yolu | Tamam | 195/195 |
| A5 | Havuz, süreç, dinleme, kapanış | Tamam | 206/206 |

`withTransaction` (P5) kapsam dışı bırakıldı. Yeni paket eklenmedi.

## 3. Aşama başına değişiklikler ve testler

| Aşama | Değişiklik | Testler |
|---|---|---|
| A1 | `lib/{errorOrigin,inspect,sqlstates,serializers}.ts`; `db/client.ts` kaynak takibi | `log-errorsafe*`, `log-errorpolicy*` |
| A2 | `lib/logFields.ts`; `logger.ts` kancaları | `log-fields`; `redaction.test.ts`'te onaylı 2 test güncellendi (listede olmayan nesne tamamen düşer, `omittedFields: 1`) |
| A2m | `lib/logMessages.ts`; `packages/config/eslint.mjs` `LOG_MESSAGE_GUARD` | `log-b2`; `lint-guards.test.ts`'e 14 test |
| A3 | `lib/routes.ts`; `requestLogging` (`app.ts`); sunucu üretimi `X-Request-Id`; sorgusuz `instance`; `API_CONTRACTS.md` tek satır | `log-abort`, `log-b1`; `app.test.ts` ve `cors.test.ts`'te onaylı beklenti değişikliği |
| A4 | `errorHandler.ts` | yeni `log-errorhandler` |
| A5 | havuz dinleyicileri, `lib/processHandlers.ts`, `main.ts` | yeni `log-process` (P6–P10), `log-pool.integration` (P1–P4) |

**Plandan veya prototipten ayrılan noktalar**

1. **A2'de geçici sızıntı.** Planlanan sırada `child` seçenek kısıtı, güvenli `req` serializer'ından önce gelince ham istek (testteki sahte token dahil) loglandı. Kısıt A3'e alındı. Durum yalnız çalışma ağacında yaşandı.
2. Lint kuralı tek argümanlı sabit mesajı da reddediyor. Plan §A2m buna izin veriyordu, daha yeni olan V5.2 çalışma anında reddediyor; V5.2 izlendi.
3. Prototipteki test amaçlı `extraRoutes` kancası üretim koduna alınmadı. Yerine `requestLogging` dışa aktarıldı.
4. **Kapanışta `process.exit(0)` yerine `process.exitCode = 0`** (PB-R4 için, §4). Plan A5.5 "mevcut akış korunur" diyor: akış (`server.close` → havuz kapanışı, 10 sn zorunlu çıkış) aynı, yalnız son çıkış biçimi değişti. Geri almak tek satır.
5. "Önce başarısız test" sırası aşama aşama uygulanmadı. Bunun yerine sonradan negatif kontrol yapıldı: A5 sonundaki 206 testin **104'ü eski kaynakta başarısız** (bir kısmı modül henüz olmadığı için), lint testlerinin 12'si eski kuralda başarısız. Kayıp log testi eski davranışta 3/3 başarısız, yenide 3/3 başarılı.

**Davranış değişiklikleri (istemci veya işletim açısından):** istemcinin `X-Request-Id` değeri yok sayılır; hata gövdesindeki `instance` sorgu dizesi taşımaz; listede olmayan log alanı yazılmaz; kayıtlı olmayan mesaj `log call rejected` olur; dolu portta süreç 1 ile çıkar.

## 4. PB-R1–PB-R6 sonuçları

### PB-R1 — Ham çıktıda bağlantı bilgisi: **CLOSED** (API süreç çıktısı için)
Gerçek derlenmiş API, parola doğrulamalı PostgreSQL'e TCP vekil üzerinden bağlandı. stdout ve stderr kullanıcı, veritabanı, parola, adres ve portlar için tarandı.

| Senaryo | Yeni | Eski (çıktıda görülen) |
|---|---|---|
| Yanlış parola / olmayan veritabanı / kapalı port | sızıntı yok | kullanıcı, veritabanı, adres (senaryoya göre) |
| 4 bozuk bağlantı adresi | sızıntı yok | adres; birinde kullanıcı |
| Boşta, işlem sırasında ve yeniden başlatmada kopma, 60 sn kesinti, yanıtsız bağlantı | sızıntı yok, stderr boş | kullanıcı, veritabanı, adres, port (ham stderr) |

- Yük altı koşulardaki port numarası eşleşmeleri incelendi: tamamı rastgele istek kimliği (UUID) parçası.
- **Parola:** yeni sürümde hiç görülmedi. Ancak eski sürümün çıktısında da görülmedi; yani bu yollarda parola yazılsaydı taramanın yakalayacağını gösteren pozitif kontrol yok.
- **Kalan kanal:** `DEBUG` değişkeni ayarlanırsa Express istek değerlerini logger dışından stderr'e yazıyor (4 işaret değeri görüldü, bağlantı değeri görülmedi). Dağıtımda `DEBUG` ayarlanmamalı.
- Sınanmadı: modül yüklenirken oluşan hatalar; PostgreSQL sunucu logu (API dışında).

### PB-R2 — Boşta bağlantı kopunca çökme: **CLOSED**
- Önceki DB restart testi aynen tekrarlandı: yeni **5/5 toparlandı** (25/25 bağlantı kesildi, süreç çıkışı yok); eski 1/1 çöktü (çıkış 1) ve test kuralı gereği durdu.
- P1–P4 geçti: tek olayda tek log, kopan istemci yeniden verilmiyor, dinleyici birikmiyor.
- Sınır: hata ayrıntısı `pg`'nin genel olmayan `connection` alanına ve `pg-pool` olaylarına bağlı; sürüm yükseltmede yeniden sınanmalı.

### PB-R3 — Sorgu sırasında kopma ve kesintiler: **PARTIALLY CLOSED**

| Senaryo | Sonuç (yeni) |
|---|---|
| Sorgu sürerken bağlantı kesme | 503, süreç yaşıyor, sonraki istek 200 |
| Fast ve immediate yeniden başlatma | 200 → 200 |
| 50 eşzamanlı istek altında yeniden başlatma, 5 koşu | koşu başına 10 adet 503, gerisi 200; taşıma hatası 0; her yanıtın tamamlanma logu var |
| 60 sn kesinti | 60/60 istek 503; veritabanı dönünce ilk istek 13 ms'de 200 |
| Yanıtsız yeni bağlantı | 503, 5 sn (bağlantı zaman aşımı) |
| İşlem: ikinci `insert` veya `COMMIT` öncesi kopma (3'er koşu) | hata; 0 satır (yarım işlem yok) |

**Açık bulgular**
1. **Sorgu zaman aşımı yok.** Sessizleşen bağlantıda istek, istemci 20 sn sonra vazgeçene kadar yanıt almadı; SIGTERM yalnız 10 sn zorunlu çıkışla sonuçlandı.
2. **`COMMIT` yanıtı kaybolursa** çağıran hata alıyor, satırlar ise yazılmış oluyor (3/3). Otomatik tekrar çift kayıt üretir; M3'te idempotency gerekir.
3. **`BEGIN` sırasında kopmada** drizzle istemciyi havuza geri vermiyor (3/3; havuz 10).

API'de henüz yazma yolu yok; işlem senaryoları kütüphane düzeyinde sınandı. Gerçek ağ bölünmesi ve failover sınanmadı.

### PB-R4 — Log kaybı: **PARTIALLY CLOSED**

| Senaryo (gerçek kabuk borusu) | Düzeltme öncesi | Sonrası |
|---|---|---|
| Okuyucu geç okuyor, 5000 istek, 3 koşu | 3–20 satır eksik, bazı koşularda bozuk satır | 0 eksik, 0 bozuk |
| Okuyucu okumadan SIGTERM, 2000 istek, 3 koşu | 3–19 satır eksik | 0 eksik |
| 20 000 satır ardından ölümcül hata, 3 koşu | 0 eksik | (değişmedi) |

- Neden: okuyucu gerideyken `process.exit()` çağrılması. Yalnız pino ile de yeniden üretildi (3/3, 20 satır). `process.stdout` hedefi denendi, daha kötüydü (4840 eksik).
- **Açık 1:** okuyucu **hiç** okumazsa süreç 10 sn zorunlu çıkışa rağmen kapanmıyor; SIGKILL ile bekleyen satırlar kayboluyor (2000 istekten 226 satır okunabildi).
- **Açık 2:** log hedefi yazılamıyorsa (`/dev/full`) API istek yanıtlamıyor ve SIGTERM'i yok sayıyor. Eski sürümde de aynı. **Nedeni belirlenmedi.**
- Okuyucu kapanırsa API çalışmaya devam ediyor, sonraki loglar kayboluyor.
- Zorunlu çıkış ve ölümcül hata yolları hâlâ `process.exit(1)` kullanıyor.

### PB-R5 — Güvenlik ve teşhis dengesi: **PARTIALLY CLOSED** (kararınız açık)
- Yol, sorgu, başlık ve gövdeye konan işaret değerleri uygulama çıktısında görülmedi; `stack` alanı yok. Üretim ve geliştirme çıktısı aynı yapıda (kodda ortam ayrımı yok). SQL parametreleri için entegrasyon testleri geçiyor.
- Korunan teşhis bilgisi: hata sınıfı, kod (ör. `28P01`, `3D000`, `57P01`, `ECONNREFUSED`), sabit neden, `syscall`, constraint/rutin adı, rota, `requestId`.
- Eksik: hata mesajı ve kod konumu. Beklenmeyen bir programlama hatasının yerini yalnız logdan bulmak zor.
- Üretim için mevcut durumu yeterli buluyorum. Geliştirme için yalnız konum satırları eklemek ayrı bir tasarım ve inceleme ister; uygulanmadı. Kabul edip etmemek sizin kararınız.

### PB-R6 — Ölçüm belirsizliği: **PARTIALLY CLOSED**
Ölçümler donmuş PB yöntemiyle tekrarlandı (§5). Dört eşik geçti. Bilinmeyen nedenler bilinmiyor olarak kalıyor.

## 5. Önceki PB ve DB restart testleriyle karşılaştırma

A = eski, B = yeni (önceki turda B = BP5 prototipi). Hücre başına 5 koşunun ortancası.

| Ölçüt | Eşik | Önceki A / B | Şimdi A / B | Sonuç |
|---|---|---|---|---|
| p95, 200/s (ms) | B−A ≤ max(%5, 1 ms) | 3,07 / 3,07 | 3,84 / 3,59 | geçti |
| Doygunluk, en iyi ortanca (istek/sn) | düşüş ≤ %10 | 4836 / 5348 | 4350 / 4282 (−%1,6) | geçti, **gürültülü** |
| Olay döngüsü p99, 200/s (ms) | B−A ≤ 5 | 11,49 / 11,42 | 11,65 / 11,67 | geçti |
| RSS artışı, 600 sn (B, 3 koşu) | her biri < %5 | %0,93–2,62 | %2,31–2,81 (A: %0,50–0,71) | geçti; artış öncekinden yüksek |

**Eşiksiz ölçümler**
- Bellek: B, A'dan 7–11 MB fazla (son değer ortancası).
- En yüksek gecikme: bellek koşularında A 30–50 ms, B 26–31 ms; önceki 381,6 ms tekrarlanmadı. 200/s hücresinde ortanca A 26,8 / B 23,7 ms; sat200'de iki sürümde de 2,7–2,8 sn.
- 50 ve 500/s p95: A 4,50 / 3,99, B 4,57 / 4,12 ms.
- **sat50:** B verimi A'nın %10,4 altında, p95 31,4 ve 24,4 ms. Koşular arası dağılım çok geniş (A 2959–4951, B 2887–5184), bu yüzden bir yön sonucu çıkarmıyorum. Kabul eşiği en iyi ortanca üzerinden tanımlı.
- Mikro ölçüm (çağrı başına, ortanca): A 4,91 µs, B 5,42 µs (önceki 4,68 / 5,13).
- İstek başına log: A 1528 bayt, B 242 bayt. İstek başına CPU: A 0,77 ms, B 0,74 ms.
- Ek senaryolar (500 yağmuru, yük altında restart, yavaş okuyucu; 30 koşu): çökme 0. Hatalı istek yalnız **eski** sürümün bir restart koşusunda: 2 `ECONNRESET`, aynı anda iki üreteçte, **nedeni bilinmiyor**.
- DB restart regresyonu: §4 PB-R2.

İki tur arasında mutlak değerler iki sürüm için de kaydı. Bu yüzden karşılaştırma aynı oturumdaki A ve B arasında yapılmalı. Üretim sunucusu ölçülmedi.

## 6. Değişen dosyalar

**Değişen (13):** `apps/api/src/{app.ts, main.ts, db/client.ts, lib/logger.ts, middleware/errorHandler.ts, middleware/requestId.ts}`; `apps/api/test/{app, cors, redaction}.test.ts`; `packages/config/eslint.mjs`; `packages/money/test/lint-guards.test.ts`; `docs/API_CONTRACTS.md`; `docs/RISK_REGISTER.md`.

**Yeni (21 + bu rapor):** `apps/api/src/lib/{errorOrigin, inspect, logFields, logMessages, processHandlers, routes, serializers, sqlstates}.ts`; `apps/api/test/{fixtures-crash.ts, log-capture.ts, log-abort, log-b1, log-b2, log-errorhandler, log-errorpolicy, log-errorpolicy.integration, log-errorsafe, log-errorsafe.integration, log-fields, log-pool.integration, log-process}.test.ts`.

Silinen yok. Derleme çıktıları yeniden üretildi. D-39'un diğer 5 dosyası, manifest (`c5c13b6e0860e793…`), uygulama planı ve `mystore/` değişmedi (`mystore` okunmadı).

## 7. Başarısız ve atlanan testler

- **Nihai `pnpm verify` çıkış 0:** api 207/207, web 615, money 147, contracts 47, i18n 44, ui 12, config 12; Playwright 123 geçti, **25 atlandı** (temel çizgiyle aynı).
- api veritabanı testleri `TEST_DATABASE_URL` ile koşuldu. Bu değişken olmadan atlanır.
- Aşama ara denetimlerindeki hatalar: §2 ve §3.
- **Geçersiz koşular (sonuçlara katılmadı):** (a) sızıntı senaryolarının bir tekrarında veritabanı portu meşgul olduğu için hiç açılmadı; port boşalınca yeniden koşuldu. (b) İlk performans başlatması tüm grupları tek arka plan işinde koşacaktı ve süre sınırını aşacaktı; ilk koşuda durdurulup gruplar ayrı ayrı baştan koşuldu.
- **Sınanmayanlar:** TLS; uzak veritabanı, ağ bölünmesi, failover; konteyner log sürücüsü; 500/s üzeri sabit yük; üretim donanımı; M3 yazma yolları.

## 8. Açık riskler ve nedenleri

| Risk | Neden açık | Öneri |
|---|---|---|
| Sorgu zaman aşımı yok | Onaylı planda yok; değer ürün/işletim kararı | M3 öncesi karar verin |
| `COMMIT` sonucu bilinmeyebilir | Doğası gereği | M3'te idempotency |
| `BEGIN` hatasında istemci sızıntısı | `withTransaction` kapsam dışı | M3'te plan A5.2 tasarımı |
| Takılan log okuyucu, yazılamayan hedef | Mevcut davranış; ikincisinin nedeni bilinmiyor | Barındırmada (D-08) canlılık denetimi ve log sürücüsü; ayrı inceleme |
| Teşhis ayrıntısı azlığı | Güvenlik tercihi | Kabul veya ayrı tasarım |
| `DEBUG` kanalı | Express davranışı | Dağıtım kuralı |
| Gürültülü ölçüm, bilinmeyen hata nedenleri | Tek paylaşımlı makine | Üretim benzeri ortamda tekrar |

E-03 ve E-06 kapatılmadı, G0 tamamlanmadı, M3 başlatılmadı. Güvenlik kodu insan incelemesinden geçmedi.

## 9. RISK_REGISTER.md güncellemesi

Sona "Technical risks PB-R1 to PB-R6" bölümü eklendi (her kayıtta önceki durum, değişiklik, yöntem, sonuç, kanıt, sınırlama, nihai durum). Eski içerik bayt bayt korundu. `d39_files.sha` denetimi artık yalnız bu dosyada fark gösteriyor; beklenen budur.

| Risk | Durum |
|---|---|
| PB-R1 | CLOSED (API süreç çıktısı) |
| PB-R2 | CLOSED |
| PB-R3 | PARTIALLY CLOSED |
| PB-R4 | PARTIALLY CLOSED |
| PB-R5 | PARTIALLY CLOSED |
| PB-R6 | PARTIALLY CLOSED |

Hiçbir risk `ACCEPTED RESIDUAL RISK` yapılmadı: bu sizin kabulünüzü gerektirir.

## 10. Nihai kabul değerlendirmesi

- **A0–A5:** planlanan kapsam uygulandı, testler ve performans eşikleri geçti. İnsan güvenlik incelemesine sunulmaya hazır.
- **Üretime hazır olduğunu söylemiyorum.** PB-R3 ve PB-R4'teki açık bulgular (sorgu zaman aşımı, takılan log hedefi) erişilebilirlik riskidir; insan incelemesi de yapılmadı.
- **Sizden beklenenler:** §3 madde 4'teki kapanış değişikliğinin kabulü; PB-R5 kararı; sorgu zaman aşımı kararı; commit kararı (değişiklikler yalnız bu geçici konteynerde).

## Kanıtlar

Ayrı teslim edilen arşivde: aşama denetimleri, `verify` çıktıları, negatif kontrol, risk betikleri ve sonuçları (`r123_results.jsonl`, `r3_tx.json`, `r4_*`, `r5_results.jsonl`), performans koşuları (`pb2/`), DB restart (`pbdb2/`), değişiklik yaması ve A0 yedeği. Sızıntı senaryolarının ham çıktılarında yalnız sahte kimlik bilgileri vardır.
