# M3 Prep — PB Performans Testi Nihai Raporu

Tarih: 2026-12-23 (UTC) · Kapsam: yalnızca BP5 prototipi, depo dışında. A0–A5, W1/W2, B ve M3 başlatılmadı; commit, push, PR, merge, deploy yapılmadı.

## 1. Sonuç özeti

| Eşik | Sınır | A (mevcut kaynak) | B (BP5) | Fark | Sonuç |
|---|---|---|---|---|---|
| p95 gecikme, 200 istek/sn | ≤ max(%5, 1 ms) | 3,07 ms | 3,07 ms | 0,00 ms | **Geçti (gürültülü)** |
| Doygunluk hacmi düşüşü | ≤ %10 | 4836 istek/sn | 5348 istek/sn | B %10,6 yüksek | **Geçti (gürültülü)** |
| Olay döngüsü p99 artışı | ≤ 5 ms | 11,49 ms | 11,42 ms | −0,07 ms | **Geçti** |
| RSS büyümesi (her B tekrarı) | < %5 | %0,22–2,68 | %0,93–1,67 | — | **Geçti** (ikinci tur) |

"Gürültülü": sabitlenen kurala göre bir hücrede A'nın en düşük–en yüksek aralığı geçme payından genişse karar böyle işaretlenir. p95'te A aralığı 2,12–3,64 ms (1,52 ms > 1 ms). Doygunlukta A aralığı örneğin 50 eşzamanlılıkta 2762–5084 istek/sn.

Bu sonuçlar A0–A5 için izin anlamına gelmez. Veritabanı yeniden başlatma senaryosu hedeflediği durumu **sınamadı** (bkz. §7).

## 2. Test ortamı

4 çekirdek Intel Xeon 2,10 GHz (çekirdek başına 1 iş parçacığı), 15 GiB RAM, konteyner (CPU kotası bildirilmiyor), yerel disk. Node 22.23.5, PostgreSQL 16.15 (geçici küme). Sunucu 0. çekirdekte, PostgreSQL 1. çekirdekte, iki yük üreteci 2. ve 3. çekirdekte.

## 3. İki kopyanın aynı koşullarda test edildiğinin kanıtı

- Aynı `package.json`, `tsconfig`, `pnpm-lock` (özet `48c110ae40d3e08e`), aynı `tsc` derlemesi, aynı başlatma komutu, `NODE_ENV=production`, `LOG_LEVEL=info`.
- Aynı ön yükleyici (iki kopyada özet aynı), aynı test yolları, aynı tohumlu istek karışımı: %90 başarılı, %5 404, %4 500 (gerçek benzersizlik ihlali), %1 büyük (~20 KB) günlük nesnesi.
- Her koşuda yeni süreç; her sonuç satırında Node sürümü ve sunucu çekirdeği kayıtlı (hepsi 22.23.5 / çekirdek 0).
- Derleme özetleri (A `8a341f43138d7e1e`, B `340379fb6e235687`) ve araç özetleri yeniden başlatmalardan sonra tekrar doğrulandı.
- **Tam aynı olmayan:** A'ya yalnızca test yollarını bağlamak için bir kanca eklendi (`app.ts`, `main.ts`). B yolları `declareRoute` ile tanımlıyor; A'da bu işlev yok. Bunun dışında A kaynağı depo kaynağıyla aynı, B kaynağı BP5 ile aynı.

## 4. Ana matris (60 koşu, 15 sn ısınma + 60 sn ölçüm, 5 tekrar)

Değerler 5 koşunun medyanı (en düşük–en yüksek).

| Hücre | Kopya | İstek/sn | p50 ms | p95 ms | p99 ms | En yüksek ms |
|---|---|---|---|---|---|---|
| 50/sn | A | 50 | 1,63 (1,53–2,05) | 3,96 (3,19–5,12) | 6,12 (5,82–8,16) | 18,3 (13,2–23,4) |
| 50/sn | B | 50 | 1,76 (1,52–1,94) | 4,37 (3,30–4,77) | 6,85 (5,80–7,47) | 17,5 (13,3–22,3) |
| 200/sn | A | 200 | 1,26 (1,24–1,38) | 3,07 (2,12–3,64) | 5,86 (5,50–6,83) | 22,3 (17,2–28,7) |
| 200/sn | B | 200 | 1,22 (1,21–1,40) | 3,07 (2,57–4,18) | 5,83 (5,49–6,97) | 25,9 (20,6–53,3) |
| 500/sn | A | 500 | 1,23 (1,16–1,34) | 3,90 (3,05–4,90) | 6,05 (4,89–7,38) | 26,0 (21,6–40,4) |
| 500/sn | B | 500 | 1,25 (1,07–1,28) | 4,13 (3,08–4,36) | 6,32 (4,92–6,58) | 32,2 (24,8–34,4) |
| doygunluk 10 | A | 4391 (3724–4973) | 1,41 | 7,65 (6,42–8,28) | 14,7 | 61,6 (49,9–71,1) |
| doygunluk 10 | B | 4654 (3254–5432) | 1,30 | 7,46 (6,27–9,59) | 14,3 | 68,5 (55,4–88,0) |
| doygunluk 50 | A | 4618 (2762–5084) | 7,31 | 19,4 (14,8–27,9) | 59,6 | 170 (126–205) |
| doygunluk 50 | B | 5348 (3882–5464) | 6,30 | 22,7 (22,3–28,2) | 52,6 | 149 (116–264) |
| doygunluk 200 | A | 4836 (3430–4955) | 7,05 | 17,9 (15,0–24,9) | 1518 | 2140 (1704–2833) |
| doygunluk 200 | B | 5111 (3504–5497) | 6,46 | 24,9 (23,9–34,8) | 1450 | 1853 (1532–3055) |

Doygunlukta B'nin p95'i 50 ve 200 eşzamanlılıkta A'dan yüksek (eşik tanımlı değil; p95 eşiği yalnızca 200 istek/sn hücresi için).

Geçerlilik: doygunluk koşularında sunucu çekirdeği en az %99 dolu, üreteçler %25'in altında.

### 4.1 Test sırası ve sıra etkisi

Tekrar dışta, hücre içte; tek numaralı tekrarlarda A→B, çiftlerde B→A.

| Tekrar | Sıra | Doygunluk ortalaması A / B (istek/sn) |
|---|---|---|
| 1 | A,B | 4947 / 5433 |
| 2 | B,A | 4941 / 5438 |
| 3 | A,B | 4615 / 5038 |
| 4 | B,A | 3758 / 4273 |
| 5 | A,B | 3389 / 3547 |

- Çift içinde ikinci koşan / birinci koşan (medyan): hacim 0,96, p95 1,00.
- B/A hacim oranı A önce koşunca 1,09, B önce koşunca 1,09. Belirgin bir sıra etkisi görülmedi.
- **Zaman içinde yavaşlama var:** 4. ve 5. tekrarlarda iki kopya da yavaşladı. Kalan bir süreç bulunmadı; nedeni bilinmiyor.

## 5. Bellek

### 5.1 RSS büyümesi (200 istek/sn, 30 sn ısınma + 600 sn, 3 tekrar; ikinci tur)

Büyüme = (540–600. sn medyanı − 300–360. sn medyanı) / ikincisi.

| Sıra | Koşu | Büyüme | p50 / p95 / p99 ms | En yüksek ms |
|---|---|---|---|---|
| 1 | A-1 | %2,68 | 1,28 / 2,27 / 6,08 | 30,0 |
| 2 | B-1 | %0,93 | 1,28 / 2,14 / 6,03 | 56,6 |
| 3 | B-2 | %1,67 | 1,25 / 2,25 / 6,12 | 381,6 |
| 4 | A-2 | %0,22 | 1,30 / 2,44 / 6,30 | 28,6 |
| 5 | A-3 | %0,59 | 1,35 / 2,62 / 6,52 | 29,3 |
| 6 | B-3 | %0,94 | 1,26 / 2,06 / 5,87 | 94,9 |

6/6 geçerli: hata, beklenmeyen durum, yarım istek, sunucu kapanması ve yeniden başlama yok. Koşu başına 599 saniyelik örnek var (600. örnek pencerenin bittiği ana denk geliyor).

### 5.2 Mutlak bellek (büyüme eşiğinden ayrı bir konu)

- Bu testte 540–600. sn medyanı: B 159 204 KB, A 151 628 KB. **B yaklaşık 7,6 MB (yaklaşık %5) daha fazla kullanıyor.** Eşik tanımlı değil; büyüme eşiğinin geçilmesi bunu ortadan kaldırmaz.
- Ana matriste koşu sonu RSS farkı tek yönlü değil: 200/sn A 141 / B 137 MiB; 500/sn A 149 / B 157 MiB; doygunluk 10'da A 157 / B 163 MiB.
- Doygunluk 50 ve 200'de A yaklaşık **1,29 GiB**, B 176–185 MiB. A'nın çok daha fazla günlük yazdığı ölçüldü, ancak bu belleğin nedeni ölçülmedi.

### 5.3 B-2'deki 381,6 ms

- Koşunun p99'u 6,12 ms; yani isteklerin %99'undan fazlası bu değerin çok altında.
- Yalnızca en yüksek değer saklandı; zamanı, hangi yola ait olduğu ve kaç isteğin yüksek kaldığı kayıtlı değil. **Nedeni bilinmiyor.**
- Büyük tekil en yüksek değerler yalnızca B'de görülmedi: ilk turda A-1'de 505,6 ms (geçersiz koşu), 500 senaryosunda A-5'te 879,8 ms, B-5'te 332,1 ms.

## 6. Günlük miktarı ve teşhis kabiliyeti

| Ölçüm | A | B |
|---|---|---|
| Bayt/istek, 200/sn karışımı | 1524 | 240 (yaklaşık 6,3 kat az) |
| Bayt/istek, %100 500 | 3611–3615 | 539–541 |
| Mikro ölçüm, µs/`logger.info` (medyan, 5 tekrar) | 4,68 | 5,13 (+0,45) |
| CPU ms/istek, 200/sn | 0,64 | 0,63 |

| Günlükte bulunan | A | B |
|---|---|---|
| İstek kimliği, yöntem, durum kodu, süre | var | var |
| Yol şablonu | yok | var (`/pb/dup`, `unmatched`) |
| Ham URL, sorgu, başlıklar, istemci adresi, yanıt başlıkları | var | yok |
| Hata iletisi, SQL metni, yığın izi | var | yok |
| Hata sınıfı | var | var |
| SQLSTATE, kısıt, tablo, rutin | ileti/nesne içinde | ayrı, sınırlı alanlar (`23505`, `pb_u_pkey`, `pb_u`, `_bt_check_unique`) |
| Büyük nesne içeriği | tam | atlanır (`omittedFields`) |

B daha az yazdığı için G/Ç yükü de daha az; bu, performans karşılaştırmasında B'nin lehinedir. B'de bilinen bir kısıt veya SQLSTATE teşhisi korunuyor, ancak yığın izi ve ileti gerektiren beklenmedik hataların teşhisi A'ya göre zayıf.

## 7. Ek senaryolar (200 istek/sn, 10 sn ısınma + 30 sn, 5 tekrar, 30 koşu)

30/30 koşu tamamlandı; hata, beklenmeyen durum, yarım istek, sunucu kapanması yok; bekçi devreye girmedi. Değerler medyan.

| Senaryo | Kopya | p50 | p95 | p99 | En yüksek (aralık) |
|---|---|---|---|---|---|
| %100 500 | A | 4,13 | 7,26 (5,36–272) | 22,2 | 41–880 |
| %100 500 | B | 4,20 | 7,95 (6,55–51,4) | 25,6 | 31–332 |
| DB yeniden başlatma | A | 1,44 | 4,82 | 7,35 | 21–37 |
| DB yeniden başlatma | B | 1,42 | 4,82 | 7,26 | 19–28 |
| Yavaş günlük okuyucu | A | 1,36 | 4,17 | 6,47 | 19–23 |
| Yavaş günlük okuyucu | B | 1,38 | 4,54 | 7,12 | 17–26 |

- **%100 500:** 5. tekrarda iki kopyada da sıçrama var (A p95 272 ms, B 51 ms). Nedeni bilinmiyor.
- **DB yeniden başlatma — geçersiz bir sınama:** PostgreSQL 10 koşunun 10'unda yeniden başladı (kayıtta 10 kapanış; yaklaşık 130 ms kesinti), ama o anda sunucuların açık bağlantısı yoktu. Testte veritabanına giden tek sorgu hep hata veriyor ve `pg-pool` hata alan bağlantıyı hemen yok ediyor (`pg-pool/index.js`, 350. satır); başarılı yanıtlar veritabanına gitmiyor. Günlüklerde bağlantı hatası yok; 500'lerin hepsi beklenen benzersizlik ihlali. **A'nın havuz hata dinleyicisi olmaması (koddan okunan bulgu) ve B'nin dinleyicileri bu testte sınanmadı.** Bu senaryodan "yeniden başlatmaya dayanıklı" sonucu çıkarılamaz.
- Aynı davranış yüzünden 500 yollarının CPU ve gecikme değerleri her istekte yeni veritabanı bağlantısı kurmayı da içeriyor (iki kopyada aynı).
- **Yavaş okuyucu:** iki kopyada da okuyucu sınırladı (istek başına okunan 164 bayt), bu yüzden bayt/istek burada anlamsız. Gecikmede belirgin fark yok. Sunucu içinde biriken veya kapanışta kaybolan günlük miktarı ölçülmedi.

## 8. Başarısız veya geçersiz koşular

| Ne | Durum | Neden |
|---|---|---|
| İlk 7 matris koşusu | Kanıtta, sonuçlara dahil değil | Ölçüm hatası gözlenmedi; en yüksek gecikme, başlangıç zamanı, sıra numarası ve sunucu çekirdeği kaydedilmemişti |
| Matris, 42. koşu (A, 500/sn, 4. tekrar) | Sonuçlara **dahil** | 30 000 istekte 1 taşıma hatası; türü kaydedilmemiş, nedeni bilinmiyor. Sabitlenen yöntem "raporla, atma" diyor. Eşik hücresi değil |
| Bellek ilk denemesi | Ölçüm yok | Konteyner yeniden başlamış, PostgreSQL kapalıydı |
| Bellek ilk turu (6 koşu) | Geçersiz, kanıtta | A-1'de 2, B-3'te 1 taşıma hatası; nedeni bilinmiyor |
| DB yeniden başlatma (10 koşu) | Koşular tamam, **sınama geçersiz** | §7 |

İlk turun geçerli sayılmayan RSS değerleri (A %0,23 / %0,49 / %1,98; B %2,34 / %2,50 / %1,96) karara katılmadı.

## 9. Sabitlenen yönteme uyum ve sapmalar

Yöntem ilk ölçümden önce yazıldı (`METHOD.md`, özet `d25867d40ea4ec43…`); eşikler, yük, süreler ve karar kuralları değişmedi. Sapmalar ve ekler:

1. İlk 7 koşudan sonra sürücüye kayıt alanları eklendi ve matris baştan koşuldu (onayınızla).
2. Bellek ikinci turundan önce yük üretecine taşıma hatasının türü, zamanı ve koşusu eklendi (onayınızla; sahte sunucuda eski ve yeni sayımlar birebir). Matris ve ilk bellek turu eski üreteçle, ikinci tur ve ek senaryolar yeni üreteçle koştu.
3. Geçerlilik koşulları bellek ve ek senaryolar için sizin kararınızla sıkılaştırıldı (hiç hata yok).
4. Ek senaryolarda dışarıdan bir bekçi süreç (1. çekirdek, 50 ms'de bir kontrol) çalıştı. Sürücünün sildiği günlükleri sabit bağlantıyla korudu; **günlük kaybı olmadı**.

## 10. Yeniden başlatmalar ve sınırlamalar

- Konteyner test günü en az dört kez yeniden başladı (açılış saatleri 11:53:09, 12:05:43, 14:26:14, 14:50:37 UTC), hepsi yanıtınız beklenirken. Hiçbir geçerli koşu sırasında yeniden başlama olmadı.
- Matris ilk yeniden başlatmadan önce, bellek ikinci turu 12:05:43 açılışında, ek senaryolar 14:50:37 açılışında koştu. Aynı fiziksel makine olup olmadığı bilinmiyor; aşamalar arasında mutlak değer karşılaştırması yapılmamalı. A/B karşılaştırmaları her aşamanın kendi içinde.
- Paylaşımlı sanal ortam; gürültü yüksek. Tek makine, yük üreteci ve veritabanı aynı makinede, ağ yalnızca yerel döngü.
- Test yolları yapay; gerçek iş yükü, gerçek veri ve gerçek günlük toplayıcı yok.
- Taşıma hatalarının (matriste 1, ilk bellek turunda 3) nedeni bilinmiyor; sonraki turlarda tekrarlanmadı.

## 11. Kanıtlar

`pb_nihai_kanit.tar.gz` (sohbetten gönderildi; depoda değil): yöntem ve notlar, araçlar (eski ve yeni üreteç, bekçi), tüm sonuç satırları (geçersiz olanlar dahil), ek senaryo günlükleri, PostgreSQL kaydı. Geçici PostgreSQL durduruldu; veri dizini silinmedi.

## 12. Sizden beklenen

PB sonuçlarını kabul edip etmediğiniz ve DB yeniden başlatma senaryosunun (boşta bağlantı bırakan bir yolla) ayrıca sınanmasını isteyip istemediğiniz. A0–A5 izni ayrıca sizin kararınızdır. Onayınız olmadan başka işlem yapmayacağım.
