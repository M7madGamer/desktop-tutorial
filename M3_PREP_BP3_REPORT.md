# M3 Öncesi — BP3: Alan İzin Listesi Doğrulaması

> Tarih: 2026-12-23 · Hazırlayan: kodlama asistanı (insan güvenlik incelemesi değildir).
> Temel: `M3_PREP_IMPLEMENTATION_PLAN.md` sürüm 5, ikinci güncelleme (`40004e00d622d510…`). Önceki hâli kanıt paketinde.
> Değişiklikler **yalnız depo dışındaki kopyada**. A0–A5, PB ve M3 başlamadı. **Başarılı testler M3 veya uygulama izni değildir.**

## 1. Sonuç

| Koşu | Mevcut testler (M1 + M2) | Negatif testler | M3–M7 + gerçek süreç negatifleri |
|---|---|---|---|
| 1 | 85 geçti, **4 başarısız** | 52/52 | 477/477 |
| 2 | 85 geçti, **4 başarısız** | 52/52 | 477/477 |
| 3 | 85 geçti, **4 başarısız** | 52/52 | 477/477 |

Atlanan test yok. ESLint, Prettier, `tsc` ve build temiz.

Alan politikası testleri (`log-fields.test.ts`, 19 test):

| Koşulduğu kopya | Başarısız | Geçen |
|---|---|---|
| V4 prototipi | 18 | 1 |
| V5 prototipi (BP2) | 15 | 4 |
| Düzeltme sonrası | 0 | 19 |

## 2. Başarısız 4 mevcut test (değiştirilmedi)

### 2.1 `X-Request-Id` (2 test, ayrı uyumluluk konusu)
`app.test.ts` ve `cors.test.ts`, gelen kimliğin geri dönmesini bekliyor. Sunucu üretimi kararının sonucu; önceki raporlarla aynı.

### 2.2 `redaction.test.ts` (2 test, **yeni**, 3. kararın sonucu)

| Test | Beklediği |
|---|---|
| masks password, token and idToken fields one level down… | `body` nesnesi loglansın, `note: "kept"` korunsun |
| masks phone, address, email, details and code fields one level down (SECURITY.md §2.7) | `customer` nesnesi loglansın, `note: "kept"` korunsun |

- Bu beklenti, "izin verilmeyen alandaki serbest metin loglanmasın" kararıyla doğrudan çelişiyor; ikisi birden sağlanamaz.
- Testlerin asıl amacı (gizli alanların loga düşmemesi) sağlanıyor: `body`/`customer` hiç yazılmıyor. Başarısız olan kısım, nesnenin korunması beklentisi.
- Öneri (onayınız olmadan yapılmadı): bu iki test "nesne hiç yazılmaz, gizli değer yok, `omittedFields` 1" beklentisine çevrilsin. `SECURITY.md` §2.7'deki yolların (`REDACT_PATHS`) sözleşme olarak kalıp kalmayacağı da karar ister.

## 3. Yapılan değişiklikler (yalnız kopyada)

| Konu | Uygulama |
|---|---|
| İzinli mesajlar | `lib/logMessages.ts`; `"log"` varsayılanı kaldırıldı |
| Yalnız nesne + kayıtlı mesaj | tek dizge, tek nesne ve tek `Error` de reddediliyor |
| `main.ts` | `logger.error({}, "forced shutdown after timeout")` |
| Alan izin listesi | yeni `lib/logFields.ts`; eski özyinelemeli maskeleme kaldırıldı |
| `req` / `res` | yalnız çatının nesneleri; elle yazılan `req.method`/`id`, `res.statusCode` sınırlandı |

Listede olmayan alanın adı da yazılmıyor, çünkü anahtar adı da veri taşıyabilir (`{ [telefon]: true }` sınandı).

## 4. Doğrulanan senaryolar

| Senaryo | Sonuç |
|---|---|
| Bilinmeyen alan, zararsız görünen ad, iç içe nesne, dizi, gizli anahtar adı, sayı, `Map`/`URL`/`Buffer` | yazılmadı |
| İzinli alan adında serbest metin veya nesne | yazılmadı |
| Elle yazılmış `req`/`res`, sahte `level`/`time`/`msg`, `__proto__` | yazılmadı |
| `child`, torun, `setBindings`, `req.log.child` | aynı politika |
| `Proxy` (üstte, değerde, prototipte, iptal edilmiş), getter, `toJSON`, `toString` | tuzak 0, kullanıcı kodu 0, fırlatma yok; sayaç pozitif kontrolle doğrulandı |
| Reddedilen çağrılarda mesaj, ek argüman ve alanlar | hiçbir alana sızmadı (birim ve gerçek süreç) |
| `err` güvenli alanları | korunuyor (`errCode`, `constraint`, `table`; gerçek PostgreSQL hataları M4'te) |

Her düşmanca değer 8 çağrı yolundan geçirildi (3'ü reddedilen çağrı).

## 5. Davranış farkları (BP2 prototipine göre)

- Bilinmeyen alanlar artık maskelenip korunmuyor, **tamamen çıkarılıyor**; teşhis için log bağlamı belirgin biçimde azaldı.
- `child`/`setBindings` ile eklenen bilinmeyen alanlar sessizce düşüyor (sayaç yazılmıyor; aksi hâlde satırda tekrarlayan anahtar oluşurdu).
- `err` dışında bir adla verilen hata (`{ error: e }`, `{ cause: e }`) yazılmıyor.
- `logger.error(err)` ve `logger.info({…})` artık reddediliyor; hata yine `err` olarak görünüyor.
- Yeni alan eklemek için `lib/logFields.ts` değişmeli.
- Mevcut uygulama log çağrılarının alanları (`requestId`, `route`, `port`, `env`, `signal`, `err`, `req`, `res`, `responseTime`, `responseAborted`) korunuyor.

## 6. Süreçte görülen başarısızlıklar

| Ne | Ne yapıldı |
|---|---|
| İlk tam koşu 474/2: `FIELDS` denetimleri | benim düzenek filtrem hatalıydı; ayrıca gerçek bir sorun gösterdi: elle yazılan `req` aynı satıra ikinci `"req"` anahtarı ekleyip istek kimliğini eziyordu (metin sızmıyordu). `req`/`res` çatı nesneleriyle sınırlandı, test eklendi |
| İkinci tam koşu 476/1 | beklenen satır sayısı yanlıştı (4 yerine 3); düzeneği düzelttim |
| Test dosyasını düzenlerken eşleşmeyen betik, çoğaltılmış dosya sonu, lint ve tip hataları | kopyada düzeltildi |
| Geçici klasör silme satırı güvenlik denetimince durduruldu | silme çıkarıldı; kontrol kopyaları çalışma alanında duruyor |

BP2'de yazdığım `log-b2.test.ts` yeni karara göre güncellendi (tek nesne/dizge artık reddediliyor). Depodaki mevcut test dosyaları değişmedi.

## 7. Kalan riskler ve doğrulanmayanlar

- **`safeError` alanları hâlâ metin taşıyabiliyor (ölçüldü):** `Object.assign(new Error(), { table: "SECRET_table" })` ve `column`, `constraint`, `routine`, `syscall`, sınıf adı, `23ZZ9` gibi uydurma SQL kodu aynen yazılıyor. Yalnız boşluksuz, kimlik biçimindeki değerler geçiyor (`+963 11 000` geçmedi). Bu alanları korumanızı istediğiniz için değiştirmedim.
- `responseTime` ve `port` adlarıyla sayı yazılabiliyor.
- Logger'ı atlayan kod (`console`, ayrı `pino` örneği, web katmanı W1/W2) kapsanmıyor.
- A2m lint kuralı uygulanmadı.
- Doğrulanmayanlar: `dist` ve `NODE_ENV=production` ile senaryolar, başka Node sürümleri, yük altında maliyet (PB), gerçek CI.
- Düzeneğe özel ekler uygulamaya alınmamalı: `AppDeps.extraRoutes`, `__BP_ROUTES__`, düzeneğin mesaj ve `backend` alanı kayıtları.

## 8. Depo ve kopya denetimi

| Denetim | Sonuç |
|---|---|
| Kopya başlangıcı = BP2 prototipi | birebir |
| Kopya, testlerden önce = sonra | birebir |
| Depodaki mevcut test dosyalarında değişiklik | 0 |
| Kaynak depo hash karşılaştırması | farklı olan yalnız plan ve bu rapor |
| D-39 | 6/6, diff aynı |
| Manifest | değişmedi (`c5c13b6e0860e793…`) |
| HEAD / stage | `810359e` / 0 |
| GitHub ref'leri | değişmedi |
| Geçici PostgreSQL | durduruldu ve silindi |

Kanıt paketi: `M3_PREP_BP3_evidence.tar.gz` (`e5b32738f1abcc62…`), geçici alandadır.

## 9. Kararınız gereken

1. `redaction.test.ts`'in iki testi yeni politikaya göre değiştirilsin mi (uygulama aşamasında)?
2. `safeError` alanları için ek sıkılaştırma istiyor musunuz (ör. `constraint`/`table`/`column`/`routine` yalnız SQL hatalarında), yoksa kalan risk olarak kabul mü?
3. Daha önce açık olanlar: `X-Request-Id` test ve sözleşme değişikliği, `412`, W1/W2, PB eşikleri, A0–A5 izni.
