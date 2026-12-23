# M3 Öncesi — BP Yeniden Doğrulama Raporu (V5)

> Tarih: 2026-12-23 · Hazırlayan: kodlama asistanı (insan güvenlik incelemesi değildir).
> Temel: `M3_PREP_IMPLEMENTATION_PLAN.md` sürüm 5 (`989efdca0a2cf8dd…`). V4 kopyası kanıt paketinde (`7fe819fc8eab2035…`).
> İlk BP raporu (`M3_PREP_BP_REPORT.md`) değiştirilmedi.
> Düzeltmeler **yalnız depo dışındaki kopyada**. M3 başlamadı, PB koşulmadı. **Bu sonuç M3 veya uygulama onayı değildir.** E-03 ve E-06 açık.

## 1. Sonuç

| Koşu | Mevcut testler (M1 + M2) | Yeni negatif testler | M3–M7 + gerçek süreç negatifleri |
|---|---|---|---|
| 1 | 87 geçti, 2 başarısız | 33/33 | 467/467 |
| 2 | 87 geçti, 2 başarısız | 33/33 | 467/467 |
| 3 | 87 geçti, 2 başarısız | 33/33 | 467/467 |

- Başarısız 2 test ilk BP ile aynı: sunucu üretimi `X-Request-Id` (`app.test.ts`, `cors.test.ts`). Mevcut test dosyaları değiştirilmedi. M1 bu yüzden "tamamı geçer" ölçütünü henüz karşılamıyor; test ve sözleşme değişikliği onayınızı bekliyor.
- Atlanan test yok.
- **B1 ve B2 kapandı.** Kapsamları ve kalan riskler §2 ve §5'te.
- ESLint, Prettier, `tsc` ve build temiz.

Negatif testlerin boş olmadığı: testlerin son hâli V4 prototipine karşı koşulduğunda **27 başarısız, 6 geçti**. Geçen 6 test zaten korunması gereken davranışları denetliyor.

## 2. Yapılan değişiklikler (yalnız kopyada)

| Karar | Uygulama |
|---|---|
| B1 | `req.headers` yalnız maskeli `authorization`/`cookie`; `content-type` ve `content-length` yok, tür listesi yok |
| B2 | `hooks.logMethod` yalnız `(nesne)`, `(nesne, kayıtlı mesaj)`, `(kayıtlı mesaj)` kabul ediyor; izinli mesajlar `lib/logMessages.ts` |
| B2, child | `child` seçeneklerinden yalnız `level` geçiyor |
| Kesilen yanıt | `responseAborted: true`; koşul: `writableFinished` yanlış **veya** soket hatalı |

Reddedilen çağrı fırlatmaz ve düşürülmez: aynı seviyede `msg: "log call rejected"` ve `logRejected` yazılır; verilen metin yazılmaz; nesne varsa maskeli alanları kalır.

### Onayınıza sunulan iki yorum
1. **İzinli mesaj listesi.** Çalışma anında bir dizgenin kaynakta sabit olup olmadığı bilinemez. Yalnız argüman biçimini denetlemek `log.info({}, değişken)` çağrısını geçirirdi. Bedeli: her yeni mesaj listeye eklenmeli.
2. **Tek argümanlı kayıtlı dizge kabul ediliyor.** Mevcut `logger.error("forced shutdown after timeout")` çağrısı bozulmasın diye. Kayıtlı olmayan dizge reddediliyor. "Dizge ilk argüman hiç olmasın" diyorsanız bu çağrı `({}, mesaj)` biçimine çevrilmeli.

## 3. Davranış farkları (V4 prototipine göre)

Mevcut testler değiştirilmeden görülenler:

| Fark | Etki |
|---|---|
| `redaction.test.ts` içindeki `"login attempt"` ve `"customer data"` mesajları artık `"log call rejected"` olarak yazılıyor | testler **yine geçiyor**, çünkü `msg` alanını denetlemiyor; sessiz bir farktır (ayrıca ölçüldü) |
| Listeye eklenmemiş her mesaj reddediliyor | ileride yazılan log satırları için geçerli |
| `content-type`, `content-length` yok | 415/413 teşhisinde gönderilen tür ve boyut görülemiyor |
| Başlığı hiç gönderilmemiş yanıtta `statusCode: null` | V4 prototipinde alan **hiç yoktu** (`res: {}`); ilk BP bunu yakalamamıştı |
| Yarım yanıtta `statusCode: 200` + `responseAborted: true` | ilk BP'de yalnız `200` vardı |
| `child(..., { msgPrefix, serializers, formatters, redact })` yok sayılıyor | yalnız `level` geçerli |

## 4. Testler

**B1:** 6 `content-type` biçimi (gizli değer tür, alt tür ve parametrelerde) ve elle loglanan istek benzeri nesne. Gerçek süreçte 24 istek: başlık adları ve değerleri logda yok.

**B2:** 13 serbest çağrı biçimi × 6 seviye × (logger ve torun child); hata alanının korunması; izinli biçimler; `child` seçenekleri; düşmanca argümanlar. Gerçek süreçte 30 serbest çağrıdan 30'u reddedildi.

**Kesilen yanıt:** yarım yanıttan sonra sunucu hatası; istemci yanıt başlamadan, akış ortasında, 64 MiB yanıt sürerken ve 500 yanıtının ortasında ayrılıyor. Tamamlanan 200/404/500 ve büyük gövdede alan yok. Gerçek süreçte keep-alive ve kapanan bağlantılarla 201 tamam yanıtın hiçbiri işaretlenmedi; M7'nin 200 eşzamanlı isteğinde de yok.

**M3–M7:** ilk BP'deki senaryolar yeniden koşuldu: tuzak 0, getter 0, `console.*` 0, beklenmeyen çökme 0.

### Geliştirme sırasında görülen başarısızlıklar

| Ne | Ne yapıldı |
|---|---|
| V5'e ilk yazdığım kesilme ölçütü (`writableFinished`) büyük yanıtta yetmedi: Node, soket `ECONNRESET` ile ölse de `finish` yayıyor | soket hatası koşulu eklendi; V5.3 güncellendi |
| Yanıt başlamadan ayrılmada `res: {}` | `statusCode: null`; kendi yeni testimde beklenen değeri `200`'den `null`'a değiştirdim |
| Deneme koşusu 466/3: `log/string` denetimleri | gizli değer `msg`'da değil, nesne alanlarındaydı (§5). Denetim `msg`'a daraltıldı, alan geçişi ayrı denetim ve not olarak bırakıldı |
| Lint otomatik düzeltmesi test dosyasında tip hatası üretti | test yardımcı işlevi düzeltildi; beklentiler değişmedi |

## 5. Kalan riskler ve doğrulanmayanlar

- **Nesne alanındaki serbest dizge yazılıyor.** Ölçüldü: `child({ k: değer })` ve `{ n: { v: değer } }` gizli değeri aynen yazdı. B2 yalnız `msg` içindir; anahtar adı hassas görünmüyorsa A2 maskelemesi de yakalamaz. İlk BP'de de böyleydi, ama o rapor bunu ayrıca göstermemişti.
- Yanıtın tamamı çekirdek arabelleğine sığdıysa istemcinin okumadan ayrılması sunucudan görülemez; `responseAborted` yazılmaz.
- Zorunlu kapanışta (10 sn) süren istek için tamamlanma satırı yazılmaz.
- A2m lint kuralı hâlâ uygulanmadı.
- Doğrulanmayanlar: `NODE_ENV=production` ve derlenmiş `dist` ile senaryolar (yalnız build geçti); Node 22.23.5 dışı sürümler; HTTP/2 ve ters vekil arkasında kesilme; `LOG_LEVEL` `debug`/`trace` ile gerçek süreç; yük altında davranış ve maliyet (PB); web katmanı (W1, W2); gerçek CI.
- Yalnız düzeneğe ait ekler uygulamaya alınmamalı: `AppDeps.extraRoutes`, `__BP_ROUTES__`, düzeneğin kendi mesajlarını listeye eklemesi.

## 6. Depo ve kopya denetimi

| Denetim | Sonuç |
|---|---|
| Kopya başlangıcı = V4 prototipi | birebir |
| Kopya, testlerden önce = sonra | birebir |
| Mevcut test dosyalarında değişiklik | 0 |
| V4 prototipine göre değişen | `app.ts`, `lib/logger.ts`, `lib/serializers.ts`, yeni `lib/logMessages.ts`, 4 yeni test dosyası |
| Yeni bağımlılık | yok |
| Geçici PostgreSQL | durduruldu ve silindi |
| Depoda yazılanlar | yalnız plan (V5) ve bu rapor |

Kanıt paketi `M3_PREP_BP2_evidence.tar.gz` (`2383470844baf4c5…`): kaynağa göre prototip yaması, düzenek, üç koşunun çıktıları, V4'e karşı negatif test çıktısı, deneme koşusu, hash listeleri, V4 planı. Geçici alandadır, kalıcı değildir.

## 7. Kararınız gereken

1. İzinli mesaj listesi (§2, yorum 1) kabul mü?
2. Tek argümanlı kayıtlı dizge kabul mü, yoksa o da mı reddedilsin?
3. Nesne alanlarındaki serbest dizge kalan risk olarak kabul mü?
4. Daha önce açık olanlar: `X-Request-Id` için sözleşme ve 2 test değişikliği, `412`, W1/W2, PB eşikleri, uygulama izni (A0–A5).
