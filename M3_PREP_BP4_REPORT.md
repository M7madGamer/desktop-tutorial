# M3 Öncesi — BP4: `safeError` Sıkılaştırılmış Alan Politikası

> Tarih: 2026-12-23 · Hazırlayan: kodlama asistanı (insan güvenlik incelemesi değildir).
> Temel: `M3_PREP_IMPLEMENTATION_PLAN.md` sürüm 5, üçüncü güncelleme (`0723ac8318f1f5f1…`).
> Değişiklikler **yalnız depo dışındaki kopyada**. A0–A5, PB ve M3 başlamadı. **Bu sonuç M3 veya uygulama izni değildir.**

## 1. Sonuç

| Koşu | Mevcut testler (M1 + M2) | Negatif testler | M3–M7 + gerçek süreç negatifleri |
|---|---|---|---|
| 1 | 85 geçti, 4 başarısız | 71/71 | 485/485 |
| 2 | 85 geçti, 4 başarısız | 71/71 | 485/485 |
| 3 | 85 geçti, 4 başarısız | 71/71 | 485/485 |

- Atlanan test yok (veritabanı testleri geçici PostgreSQL 16 ile koştu). ESLint, Prettier, `tsc`, build temiz.
- Başarısız 4 mevcut test BP3 ile aynı ve **değiştirilmedi**: 2 `X-Request-Id`, 2 `redaction.test.ts` (değişikliği A2 aşaması için onayladınız).

Yeni 19 test (`log-errorsafe.test.ts` 12, `log-errorsafe.integration.test.ts` 7):

| Koşulduğu kopya | Başarısız | Geçen |
|---|---|---|
| BP3 prototipi | 13 | 6 |
| Düzeltme sonrası | 0 | 19 |

BP3'te geçen 6 test korunması gereken davranışlardır (gerçek hata alanları, bağlantı sırasındaki hata, getter/`Proxy` güvenliği).

## 2. Uygulanan politika

Bir hatanın kaynağı nesneye bakılarak doğrulanamaz: `new pg.DatabaseError(...)`, prototip değiştirme ve `severity` ekleme hepsi taklit edilebilir. Bu yüzden kaynakta kayıt tutuluyor ve **değerler olay anında kopyalanıyor**; sonradan nesneye yazılan değerler okunmuyor.

| Alan | Yazıldığı tek durum |
|---|---|
| `constraint`, `table`, `column` | `pg` bağlantısının `errorMessage` olayından gelen hata, listedeki SQLSTATE, `RAISE` kaynaklı değil |
| `routine` | aynı kaynak ve listedeki SQLSTATE |
| `syscall` | veritabanı soketi veya HTTP sunucusu `error` olayı; `errno`/`code` tutarlı; sabit liste |
| SQLSTATE (`errCode`) | doğrulanmış hata ve PostgreSQL 16'nın 260 kodundan biri; yoksa `OTHER` |
| `type` | 11 sabit sınıf adından biri; yoksa `Error` |

Yeni dosyalar: `lib/errorOrigin.ts`, `lib/sqlstates.ts`, `lib/inspect.ts`. Değişen: `lib/serializers.ts`, `db/client.ts`, `main.ts`.

## 3. Sorduğunuzdan fazla yaptığım veya değiştirdiğim kurallar

İtirazınız varsa geri alınır.

1. **SQLSTATE kuralı daraldı.** Önceden kabul ettiğiniz "43 sınıf" yeterliydi; `23ZZ9` gibi uydurma kod geçiyordu. Artık tam kod listesi ve doğrulanmış kaynak gerekiyor.
2. **`RAISE` adları yazılmıyor.** PL/pgSQL `RAISE ... USING TABLE/COLUMN/CONSTRAINT` değerlerini SQL kodu seçiyor; gerçek sunucu hatası olsa da veri taşıyabilir. Bedeli: iş kuralı tetikleyicilerinin kısıt adı da görünmez.
3. **Sınıf adı listesi.** BP3 raporunda ölçülen risk listesindeydi (`SECRET_class` yazılıyordu). Bedeli: listede olmayan sınıflar (ör. `ZodError`) `Error` görünür.

## 4. Testlerin kapsadığı durumlar

| Durum | Sonuç |
|---|---|
| Normal `Error`'a eklenen `constraint`/`table`/`column`/`routine`/`syscall` | yazılmadı |
| Sahte `severity` + SQLSTATE, `23ZZ9`, `XXAAA` | alan yok, `OTHER` |
| Elle kurulan `pg.DatabaseError`, prototipi değiştirilen nesne, düz nesne | alan yok |
| Sahte Node hatası (`code`, `errno`, `syscall`) | `syscall` yok |
| Veriden üretilmiş sınıf adı; `cause` ve `AggregateError` içi | yazılmadı |
| Gerçek hatada sonradan değiştirilen alanlar | sunucunun gönderdiği değerler yazıldı |
| `RAISE` ile seçilen adlar ve uydurma kod | adlar yok, `OTHER` |
| Gerçek 23505, 23514, 23502, 3D000, soket `ECONNREFUSED` | alanlar korundu |
| Dolu port (gerçek süreç) | `EADDRINUSE`, `syscall: "listen"` |
| Getter, `Proxy`, `Proxy` prototipi | kullanıcı kodu 0 |

BP3'te yazdığım `log-fields.test.ts`'in bir beklentisi taklit veritabanı hatasından alan bekliyordu; yeni karara göre değiştirildi.

## 5. Davranış farkları (BP3 prototipine göre)

- `createDatabase` dışında açılan bir `pg` istemcisinin hataları artık alan ve SQLSTATE taşımıyor (`OTHER`). Teşhis kaybıdır.
- `syscall` yalnız veritabanı soketi ve sunucu dinleme hatalarında görünür; diğer ağ veya dosya hatalarında görünmez.
- Node hata **kodları** (`ECONNREFUSED` gibi) doğrulama istemeden yazılmaya devam ediyor: 10 sabit sözcükten biri olduğu için metin taşıyamaz.
- Gerçek PostgreSQL hatalarının önceki çıktısı değişmedi (M4), `RAISE` ve uydurma kod dışında.

## 6. Kalan riskler ve doğrulanmayanlar

- Kaydedicileri veya `pg` olaylarını **bilerek** çağıran uygulama kodu güvenilir sayılır; bu, çalışma anında engellenmiyor.
- Kayıt `pg`'nin iç alanına (`client.connection`) dayanıyor. Sürüm değişirse alanlar sessizce düşer (güvenli yönde); entegrasyon testi bunu yakalar.
- Şema adı veriden üretilirse (dinamik tablo adı) yazılır.
- `responseTime` ve `port` alanları sayı taşıyabilir (BP3'ten aynı).
- Sorgu sırasında soket kopmasında `syscall` yazılması ayrıca sınanmadı.
- Doğrulanmayanlar: `dist` ve `NODE_ENV=production` senaryoları, başka Node/PostgreSQL sürümleri, yük altında maliyet (PB), gerçek CI, web katmanı (W1, W2), A2m lint.
- Düzeneğe özel ekler uygulamaya alınmamalı (`AppDeps.extraRoutes`, `__BP_ROUTES__`, düzenek mesajları ve `backend` alanı).

## 7. Depo denetimi

| Denetim | Sonuç |
|---|---|
| Kopya başlangıcı = BP3 prototipi | birebir |
| Kopya, testlerden önce = sonra | birebir |
| Depodaki mevcut test dosyaları | değişmedi |
| Kaynak depo hash karşılaştırması (bu rapor yazılmadan önce) | farklı olan yalnız plan |
| D-39 | 6/6, diff aynı |
| Manifest | değişmedi (`c5c13b6e0860e793…`) |
| HEAD / stage / GitHub ref'leri | `810359e` / 0 / değişmedi |
| Geçici PostgreSQL | durduruldu ve silindi |

Kanıt paketi: `M3_PREP_BP4_evidence.tar.gz` (`1d2aaa47031c9666…`), geçici alandadır.

## 8. Kararınız gereken

1. §3'teki üç sıkılaştırma kabul mü?
2. Daha önce açık olanlar: `X-Request-Id` test ve sözleşme değişikliği, `412`, W1/W2, PB eşikleri, A0–A5 izni.
