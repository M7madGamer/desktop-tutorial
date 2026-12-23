# M3 Öncesi — BP5: Üç Sıkılaştırmanın İşlenmesi ve Doğrulanması

> Tarih: 2026-12-23 · Hazırlayan: kodlama asistanı (insan güvenlik incelemesi değildir).
> Temel: `M3_PREP_IMPLEMENTATION_PLAN.md` sürüm 5, dördüncü güncelleme (`961fef9b9e192da3…`); kararlar V5.6 ve A1 / A1.1 bölümlerine işlendi.
> Kod ve test değişiklikleri **yalnız depo dışındaki kopyada**. A0–A5, PB ve M3 başlamadı. **Bu sonuç M3 veya uygulama izni değildir.**

## 1. Sonuç

| Koşu | Node | Mevcut testler (M1 + M2) | Negatif/pozitif testler | M3–M7 `src` | M3–M7 `dist` + production |
|---|---|---|---|---|---|
| 1 | 22.23.5 | 85 geçti, 4 başarısız | 100/100 | 487/487 | 487/487 |
| 2 | 22.23.5 | 85 geçti, 4 başarısız | 100/100 | 487/487 | 487/487 |
| 3 | 22.23.5 | 85 geçti, 4 başarısız | 100/100 | 487/487 | 487/487 |
| ek | 24.24.0 | 85 geçti, 4 başarısız | 100/100 | 487/487 | 487/487 |
| ek | 26.15.1 | 85 geçti, 4 başarısız | 100/100 | 487/487 | 487/487 |

- Üç tam koşu aynı sonucu verdi. Atlanan test yok. ESLint, Prettier, `tsc`, build temiz (Node 22).
- Başarısız 4 test beş koşuda aynı adlar ve **değiştirilmedi**: 2 `X-Request-Id`, 2 `redaction.test.ts` (güncellenmesi A2 aşaması için onaylı).

### Yeni testler önceki prototiplerde

| Dosya | Test | BP3'te başarısız | Düzeltme sonrası başarısız |
|---|---|---|---|
| `log-errorsafe.test.ts` | 12 | 10 | 0 |
| `log-errorsafe.integration.test.ts` | 7 | 3 | 0 |
| `log-errorpolicy.test.ts` (yeni) | 25 | 14 | 0 |
| `log-errorpolicy.integration.test.ts` (yeni) | 4 | 4 | 0 |
| **Toplam** | **48** | **31** | **0** |

- BP3'te geçen 17 test **pozitif** testlerdir (gerçek hata alanları, 11 sınıf adı, getter/`Proxy` güvenliği). Korunması gereken davranışı ölçtükleri için "BP3'te başarısız olmalı" şartı bunlar için sağlanamaz.
- 31 başarısızlığın 21'i davranış farkı; 10'u BP3'te ilgili işlev veya sabit (`trackOrigins`, `SQLSTATES_PG_MAJOR`) hiç olmadığı içindir ve davranış kanıtı sayılmamalıdır.
- BP4 prototipinde, bu turdaki düzeltmeden önce: 34 geçti, 13 başarısız (47 test; 48'inci sonradan eklendi).

## 2. Üç kararın durumu

| Karar | Uygulama | Kanıt |
|---|---|---|
| SQLSTATE | 260 kod, `errcodes.txt` ile birebir karşılaştırıldı; yalnız doğrulanmış kaynak; diğerleri `OTHER`; 43 sınıf kuralı planda geçersiz | `23ZZ9`, `XXAAA`, sahte `severity`, elle kurulan ve prototipi değiştirilen `DatabaseError` |
| Sürüm yükseltme | `SQLSTATES_PG_MAJOR = 16`; sunucunun ana sürümü farklıysa test başarısız olur | `log-errorpolicy.integration.test.ts` |
| `RAISE` | `constraint`/`table`/`column` yazılmaz; `routine` doğrulanmış kaynak + listedeki kod + kimlik biçimi | gerçek tetikleyici, yakalayıp yeniden fırlatma, tanı bilgisinden yeniden `RAISE`, gerçek süreç |
| Sınıf adı | yalnız 11 ad | `ZodError`, alt sınıflar, kendi `constructor` alanı |

### BP4'e göre düzeltilen davranış
BP4, listede olmayan bir sınıfta **üst sınıfın adını** yazıyordu (`TypeError` alt sınıfı → `TypeError`). Kararınız "listede olmayan sınıflar `Error`" olduğu için artık yalnız hatanın kendi sınıfı sayılıyor. Sonucu: kütüphanelerin `HttpError` alt sınıfları (ör. istek gövdesi çok büyük) da `Error` görünür.

## 3. `pg` iç API bağımlılığı

`client.connection` genel API değildir. Bu turda eklenen koruma:

- `trackOrigins` bağlantıyı bulamazsa `false` döner; kaydediciler fırlatmaz.
- Kopya bilerek bozularak denendi:

| Bozma | Sonuç | Sızıntı denetimi başarısızlığı |
|---|---|---|
| Olay adı değiştirildi (`errorMessage` dinlenmiyor) | 10 test başarısız (48 içinde) | 0 |
| `client.connection` bulunamıyor | 13 test başarısız (48 içinde) | 0 |

İki durumda da entegrasyon testleri başarısız oldu; alanlar ve SQLSTATE düştü, veri yazılmadı. Denenen, bu iki yapay değişikliktir; gerçek bir `pg` sürüm yükseltmesi denenmedi (kurulu sürüm 8.23.1).

Çalışma anında uyarı yoktur: bağımlılık bozulursa loglar sessizce `OTHER` gösterir. Yalnız testler yakalar. İsterseniz sabit mesajlı bir uyarı eklenebilir (yeni davranış olduğu için eklemedim).

## 4. Doğrulama kapsamı

| Konu | Kapsanan | Kapsanmayan |
|---|---|---|
| `dist` | Node 22/24/26 ile düz `node dist/main.js`; M3–M7 ve gerçek süreç senaryoları | Vitest testleri `dist`'e karşı değil, `src`'ye karşı koşar. `dist/sqlstates.js` kod listesi ayrıca testle okunmadı |
| Production modu | `NODE_ENV=production`, `https` CORS kökeni, `LOG_LEVEL=info` | Gerçek dağıtım ortamı, ters vekil, süreç yöneticisi, log toplayıcı |
| Node (`engines`: `>=22`) | 22.23.5, 24.24.0, 26.15.1 | 22.x'in daha eski sürümleri (22.0 dahil), tek sayılı sürümler |
| PostgreSQL (`docker-compose.yml`: 16) | 16.15, yerel | Diğer 16.x sürümleri, 17 ve üstü, resmi konteyner imajı, TLS ve havuz vekili (PgBouncer) üzerinden bağlantı |
| `pg` | 8.23.1 | başka sürümler, `pg-native` |

Node 24 ve 26, `nodejs.org`'dan geçici alana indirildi ve SHA-256 ile doğrulandı; proje bağımlılığı eklenmedi.

Gerçek süreç senaryoları (her koşuda, `src` ve `dist`): gerçek PostgreSQL hataları, gerçek tetikleyici `RAISE`, sahte SQLSTATE ve taklit `DatabaseError`, dolu port (`syscall: "listen"`), bağlantı kopması ve süreç kapanışı. Getter ve `Proxy` için 0 kullanıcı kodu çağrısı birim testlerinde ve düzeneğin önceki senaryolarında ölçüldü.

## 5. Kalan riskler

- Kaydedicileri veya `pg` olaylarını bilerek çağıran uygulama kodu güvenilir sayılır.
- `createDatabase` dışındaki `pg` istemcilerinin hataları alan ve SQLSTATE taşımaz.
- Şema adı veriden üretilirse (dinamik tablo adı) yazılır.
- `responseTime` ve `port` sayı taşır.
- Sorgu sırasında soket kopmasında `syscall` yazılması ayrıca sınanmadı.
- Doğrulanmayanlar (BP kapsamı dışı): yük altında maliyet (PB), gerçek CI, web katmanı (W1, W2), A2m lint yapılandırması.
- Düzeneğe özel ekler uygulamaya alınmamalı (`AppDeps.extraRoutes`, `__BP_ROUTES__`, düzenek mesajları, `backend` alanı).

## 6. Depo denetimi

| Denetim | Sonuç |
|---|---|
| Kopya başlangıcı = BP4 prototipi | birebir |
| Kopya, koşulardan önce = sonra | birebir |
| Kaynak depoda değişen | yalnız plan ve bu rapor |
| Kaynak kod ve depodaki testler | değişmedi |
| D-39 | 6/6, diff aynı |
| Manifest | değişmedi (`c5c13b6e0860e793…`) |
| HEAD / stage / GitHub ref'leri | `810359e` / 0 / değişmedi |
| Geçici PostgreSQL | durduruldu ve silindi |

Kanıt paketi: `M3_PREP_BP5_evidence.tar.gz` (`2558e126646569be…`), geçici alandadır. İçinde prototipin kaynak depoya göre yaması, düzenek, koşu çıktıları ve bozma denemeleri vardır.

## 7. Açık konular

`X-Request-Id` test ve sözleşme değişikliği, `412`, W1/W2, PB eşikleri, A0–A5 izni.
