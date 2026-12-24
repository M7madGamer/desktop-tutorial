# B2 performans doğrulaması (2026-12-24)

İnsan incelemesi bekliyor. Uygulama kaynağında, testlerde, manifestte ve D-39 dosyalarında bu turda değişiklik yapılmadı. Commit, push, merge, deploy ve M3 yok.

## 1. Sonuç

| Konu | Durum |
|---|---|
| Güncel kod (B2), dört performans eşiği | **4/4 GEÇTİ** (doygunluk "gürültülü" işaretli) |
| Tam yükte p95 ve olay döngüsü p99 (eşik yok) | B2 **daha yüksek**; aleyhte bulgu sürüyor |
| `pnpm verify` | 1. koşu **başarısız** (1 tarayıcı testi), 2. koşu başarılı. Test kararsız (§5) |
| PB-R6 | Kararınız gereği kısmen kapalı kalıyor; kesin neden bulunmuş değil |

## 2. Yöntem ve altyapı değişiklikleri

A = A0–A5 öncesi özgün kaynak, B = güncel depo kaynağı (B2). İkisinde de yalnız ölçüm kancası var. Yöntem, eşikler ve karar betiği önceki ölçümle aynı (hash'leri eşit). A aynı oturumda yeniden ölçüldü.

Önceki dondurulmuş klasöre yazılmadı (içeriği önce/sonra aynı; `runs/` hariç hash karşılaştırması). Ölçüm ayrı bir kopyada yapıldı. Değişenler, koşulardan önce yazıldı (`ev/INFRA_CHANGES.md`):

1. Sürücüdeki klasör yolu (tek satır).
2. B'nin `apps/api/src` dizini güncel kodla değiştirildi, aynı kanca eklendi, `tsc` ile yeniden derlendi.
3. Boş `runs/` ve `ev/` klasörleri.

Port (28800), veritabanı dizini, yük üreteci ve çekirdek ataması aynı.

Sapmalar ve sınırlar:
- Yalnız dört eşiğin kullandığı bölümler koşuldu: 60 hücre ve 6 bellek koşusu. Eşiği olmayan ek senaryolar ve mikro ölçüm koşulmadı.
- B kopyasının `apps/api/src` dışındaki dosyaları önceki ölçümden geliyor. Depodan farkları `packages/config/eslint.mjs` ve bir `money` lint testi; sunucunun çalışma koduna girmiyorlar.
- Ölçümden önce kısa bir başlangıç denemesi yapıldı (veri sayılmaz).
- Kapsayıcı ölçüm başlamadan 07:20:08 UTC'de yeniden başlamıştı; ölçüm ve doğrulama boyunca yeniden başlamadı.
- Tek makine; gerçek barındırma ortamı değil.

## 3. Dört eşik

| Eşik | Kural | A | B2 | Fark | Karar |
|---|---|---|---|---|---|
| p95, 200 istek/sn | B−A ≤ max(%5 A, 1 ms) | 2,82 ms | 2,99 ms | +0,16 ms | **GEÇTİ** |
| Doygunluk | düşüş ≤ %10 | 4974 istek/sn | 5183 istek/sn | B %4,2 yüksek | **GEÇTİ (gürültülü)** |
| Olay döngüsü p99, 200/sn | B−A ≤ 5 ms | 11,41 ms | 11,37 ms | −0,04 ms | **GEÇTİ** |
| RSS büyümesi | her B tekrarı < %5 | %2,05 / 2,64 / 0,31 | %0,64 / 0,47 / 0,16 | | **GEÇTİ** |

- Doygunluk "gürültülü": A'nın sat50 tekrarları 3442–5156 istek/sn; bu yayılım %10'luk eşikten çok büyük. "Geçti", birkaç yüzdelik bir gerileme olmadığını göstermez. Geçersiz doygunluk koşusu yok.
- Koşu sonu RSS: A 146–149 MB, B2 153–157 MB.
- İstek başına log (200/sn): A 1528, B2 367 bayt. İstek başına CPU: A 0,611, B2 0,594 ms.

### Koşu durumu

- Hücre: 60/60; hatalı, beklenmeyen veya yarım istek ve sunucu çıkışı 0.
- Bellek: 6/6 tamamlandı. **A tekrar 3'te 1 taşıma hatası** (120 000 istekte 1). B2 koşuları hatasız. Hata türü bu koşuda kaydedilmedi ve neden incelenmedi. Koşu atılmadı, tekrarlanmadı.

## 4. Eşiği olmayan, aleyhte bulgu

Medyanlar (5 tekrar); son sütun B2'nin yüksek olduğu tekrar sayısı.

| Hücre | p95, A → B2 (ms) | Olay döngüsü p99, A → B2 (ms) | B2 yüksek (p95; olay döngüsü) |
|---|---|---|---|
| sat10 | 6,87 → 6,65 | 17,19 → 19,74 | 1/5; 5/5 |
| sat50 | 16,33 → 25,18 | 22,68 → 29,95 | 5/5; 5/5 |
| sat200 | 17,49 → 26,09 | 24,97 → 30,43 | 5/5; 5/5 |

Sabit yükte (50, 200, 500 istek/sn) benzer fark yok. Bu, teşhis raporundaki tabloyla aynı yöndedir. Oradaki açıklanamayan noktalar ve tutmayan P2 tahmini aynen geçerlidir; bu ölçüm nedeni araştırmadı.

Bu oturumun mutlak değerleri önceki oturumlardan düşük. Oturumlar arası sayılar birbiriyle karşılaştırılmamalı; yalnız aynı oturumdaki A ve B.

## 5. `pnpm verify`

| Koşu | Çıkış | Sonuç |
|---|---|---|
| 1 | **1** | Birim testleri geçti; Playwright 122 geçti, **1 başarısız**, 25 atlandı |
| 2 | 0 | config 12, ui 12, i18n 44, money 147, contracts 47, web 615, API 223; Playwright 123 geçti, 25 atlandı |

Başarısız test: `apps/web/e2e/filter-focus.spec.ts:81` (masaüstü, "apply button keeps focus, with the ring after the keyboard"). Odak denetimi geçtikten hemen sonra etkin öğe `<body>` okunuyor.

Aynı test tek başına 30 kez koşuldu: **4 başarısız, 26 geçti**. Yani test (veya arayüzdeki odak davranışı) kararsız. Web kaynağı bu turda değişmedi (ölçüm öncesi ve sonrası hash'ler aynı).

Neden incelenmedi. Sayfa geçişi sonrası bir zamanlama yarışı olabilir; bu doğrulanmadı. Testin mi yoksa arayüzün mü hatalı olduğunu bilmiyorum; ikincisiyse klavye kullanıcısını etkiler. Test gevşetilmedi ve değiştirilmedi.

## 6. Açık kalanlar

- PB-R6: kısmen kapalı; tam yükteki gecikme artışının iç mekanizması kanıtlanmadı.
- PB-R4: log kaybı politikası onaylanmadı; 15 saniyelik Docker süresi uygulanmadı.
- `err.stack` okuması ve `errorLocation` kaldırıldı (kabul edildi); kaynak konumu kaybı belgelenmiş ödünleşim.
- **Güncelliğini yitiren kayıt:** `RISK_REGISTER.md`'deki "dört eşik stack kaldırıldıktan sonra yeniden ölçülmedi" cümlesi ve teşhis raporunun benzer ifadeleri artık geçerli değil. Bu onay D-39 dosyasını kapsamadığı için değiştirmedim.

## 7. Sizden gereken

1. Bu sonucu kabul ediyor musunuz?
2. `RISK_REGISTER.md`'deki eski cümlenin güncellenmesine izin veriyor musunuz?
3. Kararsız tarayıcı testi ayrıca incelensin mi?
