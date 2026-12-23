# M3 Öncesi — BP Birleşik Prototip Doğrulama Raporu

> Tarih: 2026-12-23 · Hazırlayan: kodlama asistanı (insan güvenlik incelemesi değildir).
> Temel: `M3_PREP_IMPLEMENTATION_PLAN.md` sürüm 4 (değiştirilmedi, `7fe819fc8eab2035…`) ve sahip kararları (S0, Proxy denetim sırası, 43 SQLSTATE sınıfı, A2, A2m, sunucu üretimi `X-Request-Id`).
> A0–A5 depoda uygulanmadı. M3 başlamadı. E-03 ve E-06 açık. PB çalıştırılmadı.

## 1. Sonuç

**BP, V4'ün başarı ölçütünü karşılamadı: iki gerçek sızıntı bulundu.**

| Ölçüt | Sonuç |
|---|---|
| Sızıntı 0 | **Karşılanmadı** (B1, B2) |
| Kullanıcı kodu (getter, `toJSON`) çağrısı 0 | karşılandı |
| `Proxy` tuzağı 0 | karşılandı |
| Beklenmeyen fırlatma / süreç çökmesi 0 | karşılandı |
| M1 tamamı geçer | 87/89; kalan 2 test beklenen davranış değişikliği (§4) |
| M2 tamamı geçer | 4/4 |
| Her stdout satırı JSON, `stack` alanı yok | karşılandı |

| Koşu | Geçen | Başarısız | Not |
|---|---|---|---|
| Temel çizgi (değişiklik öncesi kopya) | 89 | 0 | 85 + 4 veritabanı testi |
| M1 + M2 (prototip) | 87 | 2 | §4 |
| M3–M7, 1. koşu | 416 | 15 | 13'ü düzenek hatası (§5), 2'si gerçek bulgu |
| M3–M7, 2., 3., 4. koşu | 430 | 2 | üçü de aynı sonuç |
| Düzeltme adayı varyantı (yalnız B1) | 431 | 1 | plana veya prototipe alınmadı |

Atlanan test: **yok**. BP kapsamı dışında kalanlar §7'de.

## 2. Bulgular

### B1 — `content-type` başlığı istemci verisini loga yazıyor
- **Senaryo:** M3, `Content-Type: application/json; charset=SENTINEL` (415 yanıtı).
- **Gözlenen:** `"headers":{"content-type":"application/json; charset=SENTINEL", …}`.
- **Neden:** V4 A3, `content-type` ve `content-length` başlıklarını aynen tutuyor (prototip 100 karakterle kesiyor). Değer tamamen istemcinin elinde. Bu plan tasarımındaki bir açıktır, uygulama hatası değil.
- **Denenen aday:** yalnız bilinen medya türünü yaz (`application/json`, `application/x-www-form-urlencoded`, `multipart/form-data`, `text/plain`), diğerleri `other`; `content-length` yalnız rakam. Varyantta sızıntı kapandı (431/1), tip denetimi geçti. Alternatif: iki başlığı da hiç loglamamak (denenmedi).

### B2 — İlk argüman dizge olunca mesaj olarak yazılıyor
- **Senaryo:** M4, `req.log.info(değişkenDizge, "value")` ve `logger.error(değişkenDizge)`.
- **Gözlenen:** `"msg":"SENTINEL secret"`.
- **Neden:** `sanitize` yalnız nesne argümanlarını işler; V4 A2m mesaj dizgesini lint kuralına bırakıyor. Lint kuralı kabul edildi ama henüz uygulanmadı; kural da `logger["info"]`, yeniden adlandırılmış değişken gibi biçimleri yakalamıyor.
- **Bugünkü kod:** V4'teki taramada 7 log çağrısının hepsi sabit mesajlı; bu bugünkü bir sızıntı değil, koruma boşluğudur.
- **Seçenekler (karar sizin, denenmedi):** (a) yalnız lint + inceleme (kalan risk kaydı); (b) `hooks.logMethod` mesajı bilinen sabit listeyle sınırlar; (c) ek argümanlar ve dizge-ilk çağrılar çalışma anında reddedilir.

## 3. Senaryo sonuçları

Gerçek `main.ts`, alt süreç olarak `tsx` ile; gerçek PostgreSQL 16; gerçek `pino-http`; gizli değer taraması stdout + stderr üzerinde.

| # | Yapılan | Sonuç |
|---|---|---|
| M1 | Mevcut API testleri, **değiştirilmeden** | 87 geçti, 2 başarısız (§4) |
| M2 | Mevcut 4 veritabanı testi | 4/4 |
| M3 | 17 istek: 200, 404, 409, 413, 415 (×2), 400, 500; sorgu, yol, başlık, gövdede gizli değer; parametreli ve iç içe rota | rota şablonu, sunucu kimliği, `instance`, maskeli `authorization`/`cookie` doğru; **B1** |
| M4 | 8 gerçek PostgreSQL/ağ hatası; 13 düşmanca değer × sync, async, kısmi yanıt, `res.err`, log çağrıları | tuzak 0, getter 0, `console.*` 0, süreç ayakta; **B2** (dizge türü) |
| M5 | `req.log.child`, torun, `setBindings`, derin nesne, `Proxy`, `toJSON` | sızıntı 0, tuzak 0, getter 0; biçimler beklendiği gibi |
| M6 | Sorgu sırasında, işlemde ve boşta `pg_terminate_backend`; dolu/boş port; eksik `DATABASE_URL`; reddedilen origin; SIGTERM (süren, takılı, keep-alive); 26 ayrı süreçte yakalanmamış hata ve reddedilen promise | hepsi geçti |
| M7 | 200 eşzamanlı karışık istek (321 log satırı) | 200 benzersiz kimlik; her yanıt kendi satırlarıyla eşleşti; yabancı kimlikli satır yok |

13 düşmanca değer: sayaçlı `Proxy`, her tuzakta fırlatan `Proxy`, iptal edilmiş `Proxy`, `Proxy` prototipli hata (1 ve 3 halka), getter'lı hata, sınıf getter'lı hata, getter'lı düz nesne, dizge, sahte `at` satırlı hata, hesaplanmış fonksiyon adlı hata, iç içe `cause`, `AggregateError`.

**Sayaçların boş olmadığı:** pozitif kontrol rotası, bir tuzak, bir getter ve bir `console` çağrısının sayaçlara yansıdığını doğruladı.

M6 ayrıntıları:
- Dolu port: çıkış 1, tek `fatal` (`EADDRINUSE`), "api listening" yok.
- İşlemdeki bağlantı kesildi: süreç ayakta, dinleyiciden tam 1 satır, kopan bağlantı yeniden verilmedi.
- Boşta kopma: tam 1 satır, ardından `/readyz` 200. Loglarda bağlantı parametresi yok.
- Takılı istekle SIGTERM: yaklaşık 10 sn sonra çıkış 1.

### Stack'siz serializer, gerçek PostgreSQL hataları

| Hata | Loglanan |
|---|---|
| drizzle 23505 | `DrizzleQueryError` → `cause`: `23505`, `bp_u_phone_key`, tablo, `routine` |
| 23514 / 23502 | kod, kısıt veya sütun, tablo, `routine` |
| 22P02, 22003 | kod, `routine` |
| `RAISE` (mesaj, `detail`, `hint` gizli değerli) | `P0001`, `routine` |
| `ERRCODE 'ZZ999'` | `OTHER` |
| Bağlantı reddi | `ECONNREFUSED` |

Hiçbirinde mesaj, `detail`, sorgu, parametre veya yığın yok.

## 4. Başarısız iki mevcut test

| Test | Beklenen / gelen |
|---|---|
| `app.test.ts` › echoes a well-formed incoming request id… | `abc-123` / sunucu UUID'si |
| `cors.test.ts` › X-Request-Id: a well-formed id sent cross-origin comes back… | `client-42` / sunucu UUID'si |

Bu, kabul ettiğiniz sunucu üretimi kararının sonucudur; test ve sözleşme değişikliği henüz onaylanmadığı için testler değiştirilmedi. Testler ilk satırda durduğu için kalan beklentileri M3'te ayrıca denetlendi (bozuk kimlik değiştiriliyor; CORS başlığı görünür; gövde ve başlık kimliği eşit): geçti.

## 5. Süreçte görülen diğer başarısızlıklar

| Ne | Ne yapıldı |
|---|---|
| Prototipin ilk hâli lint'te 4 hata, Prettier'da 2 dosya verdi; ilk tip düzeltmesi de `tsc` hatası verdi | kopyada yalnız tip ve biçim düzeyinde düzeltildi; sonra ESLint, Prettier, `tsc`, build temiz |
| M3–M7 1. koşuda 13 `partial` denetimi | düzenek hatası: bağlantı kesilince istemci `X-Request-Id` başlığını alamıyor. Denetim log satırı sayısına çevrildi; prototip değişmedi |
| Dizge türü `log` denetimi | genel döngüden ayrı bir denetime taşındı; gizlenmedi (B2 olarak başarısız kalıyor) |

İlk düzenek (`run-v1.mts`) pakette yok; dört koşunun çıktıları pakette.

## 6. Önceki prototiplerden farklı davranışlar

| Konu | Önce | BP'de |
|---|---|---|
| `stack` | okunuyordu (v3 prototipi) | okunmuyor, alan yok (S0) |
| `Proxy` prototipli hata | sınıf adı ve alanlar | yalnız `{type: "Proxy"}` (V4 denetim sırası) |
| `pino-http` `res.err`'e `Proxy` | denenmemişti | sorunsuz; tuzak 0 |
| Yakalanmamış `Proxy`/getter'lı hata (Node süreç işleyicisi) | denenmemişti | Node değere dokunmadı; tek güvenli `fatal` |
| Yanıt başladıktan sonra hata | yalnız hata satırı düşünülmüştü | ayrıca `pino-http` `"request aborted"` satırı yazıyor ve **`statusCode: 200`** gösteriyor; izlemede yanıltıcı olabilir |
| `child`/`setBindings` sarmalayıcısı | yalnız çalışma anında denenmişti | projenin tip ve lint kuralları için ayrı tip tanımı gerekti |
| `content-type` | sorun görülmemişti | B1 |

## 7. Doğrulanmayanlar

- `withTransaction` (M3'e bırakıldı; planın P5'i koşulmadı).
- Derlenmiş `dist` çalıştırması ve `NODE_ENV=production`: build geçti ama senaryolar `tsx` ile koştu.
- `DOMException`; body-parser hatalarının `reason` alanı (4xx'ler hata olarak loglanmadığı için sınanmadı); bağlantı zaman aşımı `reason` değerleri.
- `server` dinlemeye başladıktan sonraki `error` olayı; `errorHandler`'ın kendi içindeki hata dalı.
- `LOG_LEVEL` `debug`/`trace`; yavaş veya kopan log hedefi; yük altında davranış (PB).
- Web katmanı (W1, W2) BP kapsamında değil; sorgu ve yol orada hâlâ loglanıyor.
- Gerçek CI; Node 22.23.5 dışındaki sürümler.

**Prototipte plana göre ek:** test rotaları için `AppDeps.extraRoutes` ve `main.ts`'te `__BP_ROUTES__` okuması eklendi. Bunlar yalnız düzenek içindir ve uygulamaya alınmamalıdır.

## 8. Geçici kopya ve kaynak depo

| Denetim | Sonuç |
|---|---|
| Kopya, değişiklik öncesi = kaynak (923 dosya) | birebir |
| Kopya, testler sonrası = uygulama sonrası | birebir (`copy_h1` = `copy_h2`) |
| Kopyada kaynaktan farklı dosyalar (9) | `app.ts`, `db/client.ts`, `lib/logger.ts`, `lib/processHandlers.ts`, `lib/routes.ts`, `lib/serializers.ts`, `main.ts`, `middleware/errorHandler.ts`, `middleware/requestId.ts` |
| Kopyada değişen test dosyası | 0 |
| Kaynak depo, BP öncesi = sonrası (bu rapor yazılmadan önce) | birebir |
| D-39 | 6/6 |
| Yeni bağımlılık | yok |
| Geçici PostgreSQL | durduruldu ve silindi |

Kopya ve kanıtlar `/tmp/claude-0/s/073357104978/scratchpad/bp/` altında; kalıcı değildir. Kanıt paketi `M3_PREP_BP_evidence.tar.gz` (`5540924547c06038…`): prototip yaması, düzenek, koşu çıktıları, hash listeleri.

## 9. Açık kararlar

1. **B1:** bilinen medya türü listesi mi, başlıkları hiç loglamamak mı?
2. **B2:** yalnız lint mi, çalışma anı kısıtı mı?
3. Bu ikisi için planın güncellenmesi (V5) ve düzeltmeden sonra BP'nin yeniden koşulması.
4. Yanıt ortasında kesilen isteğin logda `200` görünmesi kabul edilsin mi?
5. Daha önce açık olanlar: `412`, W1/W2, PB eşikleri, sözleşme ve test değişiklikleri.
