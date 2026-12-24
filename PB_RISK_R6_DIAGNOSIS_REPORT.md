# PB-R6 teşhisi ve `err.stack` okumasının kaldırılması (2026-12-24)

İnsan incelemesi bekliyor. Commit, push, merge, deploy ve M3 yapılmadı. Yeni bağımlılık yok. Manifest değişmedi. D-39 dosyalarından yalnız `RISK_REGISTER.md` içindeki kendi bölümüm güncellendi.

## 1. Özet

| Konu | Durum |
|---|---|
| Dört performans eşiği | Geçti (ölçülen B1 derlemesi için). Güncel kod (B2) eşiklerle **yeniden ölçülmedi** |
| sat50/sat200 altında p95 ve olay döngüsü p99 artışı | Tekrarlandı. Log yazımının ertelenmesiyle ilişkili olduğuna dair güçlü deney var; **iç mekanizma kanıtlanmadı** |
| PB-R6 | **Kapatılmadı** (kısmen kapalı) |
| `err.stack` okuması | Kaldırıldı; kaynak konumu alanı da kaldırıldı |
| PB-R4 log kaybı politikası | **Onaylanmadı**; riskler açık (§5) |

## 2. Korunan dört eşik sonucu

Kaynak: `PB_RISK_R4_R5_FINAL_REPORT.md` §9. A = A0–A5 öncesi kaynak, B1 = o sırada ölçülen son kaynak.

| Eşik | A | B1 | Karar |
|---|---|---|---|
| p95, 200/sn | 3,58 ms | 3,40 ms | GEÇTİ |
| Doygunluk | 4053 istek/sn | 4317 istek/sn (+%6,5) | GEÇTİ (gürültülü; A sat50 tekrarları 2736–4712) |
| Olay döngüsü p99, 200/sn | 11,60 ms | 11,54 ms | GEÇTİ |
| RSS artışı (B) | | %0,13 / 0,60 / 0,31 | GEÇTİ |

Bu sonuçlar B1 içindir. `err.stack` kaldırıldıktan sonraki kod (B2) bu dört eşikle ölçülmedi.

## 3. Teşhis

### 3.1 Yöntem

Yöntem koşulardan önce yazıldı (`ev/METHOD_diag.md`, hash ile donduruldu). Dondurulmuş A/B klasörüne dokunulmadı; kopyalar kullanıldı. Aynı makine, çekirdek ataması, yük üreteci, istek karışımı, veritabanı, 15 sn ısınma, 60 sn pencere. Tüm varyantlara aynı ek sayaçlar kondu (iş parçacığı CPU'su, `/proc` G/Ç, GC, olay döngüsü doluluğu, penceredeki ve sonrasındaki log baytı). Bu yüzden buradaki sayılar PB ölçümünün sayılarıyla birebir karşılaştırılmamalı.

| Varyant | Anlamı |
|---|---|
| A | A0–A5 öncesi özgün kaynak |
| Async | A; **tek satır** fark: log senkron yazılıyor |
| B0 | A0–A5 sürümü (R4/R5 öncesi) |
| B1 | Eşiklerle ölçülen sürüm |
| B2 | Güncel kod (stack okuması yok) |
| Asil, B1sil | A ve B1, `LOG_LEVEL=silent` |

70/70 koşu (7 varyant × 2 hücre × 5 tekrar, sıra döndürülmüş). Hatalı/beklenmeyen/yarım istek 0, sunucu çıkışı 0. Kapsayıcı 04:51:17 UTC'de yeniden başlamıştı; ilk teşhis koşusu 05:00:52'de başladı ve koşular boyunca yeniden başlama olmadı.

### 3.2 Sonuçlar (5 tekrarın medyanı)

**sat50**

| Ölçüm | A | Async | B0 | B1 | B2 | Asil | B1sil |
|---|---|---|---|---|---|---|---|
| istek/sn | 3655 | 3890 | 4039 | 3741 | 3600 | 4416 | 4559 |
| p50 (ms) | 11,17 | 9,30 | 9,66 | 10,19 | 9,91 | 7,94 | 7,42 |
| p95 (ms) | 23,93 | 29,06 | 27,26 | 30,01 | 32,16 | 27,45 | 27,51 |
| olay döngüsü p99 (ms) | 27,43 | 33,34 | 32,41 | 35,09 | 37,19 | 31,82 | 31,64 |
| penceredeki log (MB) | 86 | 356 | 58 | 83 | 79 | 0 | 0 |
| pencereden sonra yazılan (MB) | 297 | 0 | 0 | 0 | 0 | 0 | 0 |
| koşu sonu RSS (MB) | 1140 | 167 | 178 | 171 | 171 | 160 | 172 |

**sat200**

| Ölçüm | A | Async | B0 | B1 | B2 | Asil | B1sil |
|---|---|---|---|---|---|---|---|
| istek/sn | 4089 | 3663 | 3716 | 3823 | 3802 | 4377 | 5040 |
| p50 (ms) | 8,70 | 9,98 | 9,93 | 9,52 | 10,12 | 8,16 | 6,08 |
| p95 (ms) | 23,61 | 31,15 | 31,31 | 31,58 | 32,31 | 28,64 | 27,38 |
| olay döngüsü p99 (ms) | 28,38 | 35,95 | 35,68 | 35,45 | 37,49 | 34,50 | 31,69 |
| penceredeki log (MB) | 95 | 335 | 54 | 84 | 84 | 0 | 0 |
| pencereden sonra yazılan (MB) | 340 | 0,5 | 0,1 | 0,1 | 0,1 | 0 | 0 |
| koşu sonu RSS (MB) | 1218 | 175 | 187 | 181 | 181 | 173 | 182 |

**Eşleştirilmiş farklar** (aynı tekrar numarası; "n/5" = ilkinin yüksek olduğu tekrar sayısı, sonra medyan fark, ms)

| Karşılaştırma | sat50 p95 | sat50 olay döngüsü | sat200 p95 | sat200 olay döngüsü |
|---|---|---|---|---|
| B1 − A | 5/5, +7,5 | 5/5, +8,4 | 5/5, +6,5 | 5/5, +6,9 |
| Async − A | 5/5, +5,1 | 5/5, +4,9 | 5/5, +8,9 | 5/5, +8,8 |
| B1sil − Asil | 3/5, +0,1 | 2/5, −0,2 | 3/5, +1,4 | 3/5, +1,7 |
| B1 − B0 | 5/5, +2,9 | 5/5, +3,8 | 2/5, −0,5 | 3/5, +0,5 |
| B1 − Async | 3/5, +3,3 | 4/5, +3,2 | 1/5, −2,3 | 1/5, −1,7 |
| B2 − B1 | 3/5, +2,3 | 3/5, +2,2 | 5/5, +0,6 | 4/5, +1,9 |

### 3.3 Önceden yazılmış tahminler

| Tahmin | Sonuç |
|---|---|
| P1: A logunun yarısından azını pencere içinde yazar; B1/B2 tamamını | **Tuttu** (A %22; B1/B2 %100) |
| P2: Async'in p95 ve olay döngüsü p99'u en az B1 kadar yüksek | **Tutmadı**: sat50'de Async daha düşük (5 tekrarın 2'sinde ve 1'inde yüksek). sat200'de eşleştirilmiş olarak 4/5 yüksek, medyanlar hemen hemen eşit |
| P3: Asil ve B1sil, A ve B1'e göre çok daha az farklı | **Tuttu** |

Yönteme yazdığım kurala göre: bir tahmin tutmadığı için **neden bulunmuş sayılmıyor**.

### 3.4 Ne gösterildi, ne gösterilmedi

Gösterilen:
- Fark gerçek ve tekrarlanabilir (B1 − A: 20 eşleştirilmiş karşılaştırmanın 20'sinde B1 yüksek).
- Loglama kapatılınca fark büyük ölçüde kayboluyor.
- A'da yalnız log yazımını senkron yapmak (tek satır) p95 ve olay döngüsü p99'u B sürümlerinin düzeyine çıkarıyor. Bu, tahmin olarak önceden yazılmamıştı (yazdığım P2, Async'i B1 ile karşılaştırıyordu); varyantın kendisi önceden planlanmıştı.
- A, istek başına yaklaşık 1,5 KB log üretiyor (B1: 368 bayt), tam yükte yazamadığı kısmı bellekte biriktiriyor: pencereden sonra 297–340 MB yazılıyor, RSS 1,1–1,2 GB'a çıkıyor. Yani A'nın düşük p95'i kısmen işi ertelemekten geliyor olabilir ve süreç öldürülürse bu satırlar kaybolur.

Gösterilmeyen:
- Olay döngüsünde tek tek turların neden uzadığı. CPU profilinde log yazımının payı küçük ve A ile Async arasında neredeyse aynı (§4).
- "Az bayt yazmak" tek başına açıklamıyor: B0 pencere içinde A'dan **az** bayt yazıyor (58'e karşı 86 MB), her şeyi zamanında yazıyor, yine de p95'i A'dan yüksek (sat50'de +4,5 ms, sat200'de +7,0 ms).
- sat50'de B1, B0'dan 5/5 yüksek (+2,9 ms); sat200'de bu yok. R4/R5 değişikliklerinin sat50'de küçük bir ek maliyeti olabilir; ayrıca incelenmedi.
- Log kapatmak A'nın p95'ini düşürmüyor, yükseltiyor (sat50: 23,9 → 27,5 ms; sat200: 23,6 → 28,6 ms). Yani A'nın düşük p95'i "A loglamada daha az iş yapıyor" diye de okunamaz; yazımın biriktirilmesi turların ritmini değiştiriyor olabilir, bunu ölçmedim.
- A'nın p50'si sat50'de daha **yüksek** (11,2'ye karşı 10,2 ms): A her ölçüde daha hızlı değil; gecikme dağılımı farklı.
- B2 − B1 farkı küçük. Stack kaldırma yalnız hata yolunu değiştirir, yük isteklerinde bir neden görmüyorum; fakat bunu ayrıca kanıtlamadım.

## 4. CPU, log yazma maliyeti ve olay döngüsü yükü (ayrı ayrı)

**Olay döngüsü yükü:** doluluk tüm varyantlarda, log kapalı olanlar dahil, 1,00; sunucu CPU'su 0,99–1,00 çekirdek. Doygunluk testinde sunucu tanım gereği tam dolu, bu yüzden doluluk oranı varyantları ayırmıyor. p95 burada büyük ölçüde kuyrukta bekleme.

**İstek başına CPU (µs, medyan)**

| Hücre | A | Asil | B1 | B1sil |
|---|---|---|---|---|
| sat50 | 273 | 225 | 266 | 219 |
| sat200 | 244 | 228 | 261 | 198 |

Açık–kapalı farkı loglamanın kaba maliyeti: A 16–48 µs, B1 47–63 µs. Uyarı: CPU hep dolu olduğundan bu sayı iş hacminin tersine çok yakındır; bağımsız bir ölçüm sayılmamalı ve gürültülüdür.

**CPU profili** (ayrı koşular; 16/16, hata 0; her profilden pencerenin içindeki 18.–72. saniyeler; 2 tekrar, yüzde)

| sat50 kategorisi | A | Async | B1 | B2 |
|---|---|---|---|---|
| express ve HTTP yanıtı | 35,5 / 35,5 | 38,0 / 36,2 | 37,3 / 36,2 | 38,5 / 36,8 |
| log hazırlama | 20,2 / 20,3 | 20,3 / 20,3 | 19,0 / 18,8 | 19,3 / 18,9 |
| log yazma | 4,3 / 3,5 | 4,0 / 3,9 | 2,7 / 2,7 | 2,8 / 2,8 |
| GC | 16,5 / 16,9 | 13,2 / 14,9 | 15,2 / 16,2 | 13,8 / 16,0 |
| veritabanı | 4,8 / 4,7 | 4,7 / 5,0 | 5,2 / 5,3 | 5,0 / 5,0 |

| sat200 kategorisi | A | Async | B1 | B2 |
|---|---|---|---|---|
| express ve HTTP yanıtı | 37,0 / 35,6 | 37,6 / 37,0 | 38,3 / 37,2 | 38,1 / 37,1 |
| log hazırlama | 20,3 / 20,3 | 20,5 / 20,6 | 18,9 / 19,5 | 18,6 / 19,3 |
| log yazma | 3,9 / 4,3 | 4,0 / 3,6 | 2,5 / 2,9 | 2,6 / 2,8 |
| GC | 15,7 / 16,7 | 13,1 / 15,2 | 14,0 / 14,9 | 14,8 / 16,0 |
| veritabanı | 4,2 / 4,4 | 4,4 / 4,5 | 4,9 / 4,6 | 4,8 / 4,7 |

Loglama (hazırlama + yazma) CPU'nun yaklaşık %21–25'i. B1, A'dan daha fazla CPU payı harcamıyor; dolayısıyla p95 farkı "yeni log kodu daha çok CPU yakıyor" ile açıklanmıyor.

Sınırlar ve sapmalar:
- Yöntem profilleri yalnız sat50 için planlamıştı; sürücü sat200'ü de koşturdu (fazladan veri).
- Kategori eşlemesini sonuçları gördükten sonra düzelttim: ilk dökümde uygulamanın bazı log dosyaları "uygulama kodu" sayılmıştı.
- Profil açıkken gecikme değerleri kullanılmadı. Senkron olmayan yazımın libuv iş parçacığındaki kısmı ana iş parçacığı profilinde görünmez.

## 5. PB-R4: açık riskler (politika onaylanmadı)

| Risk | Durum |
|---|---|
| 8 MiB bekleyen log sınırı yaklaşık 150 MB ek RSS'e mal oluyor | Açık |
| Okuyucu koparsa (EPIPE) kaybolan satırlar **sayılmıyor** | Açık |
| SIGKILL'de bekleyen satırlar bildirilmeden kayboluyor | Açık |
| Docker varsayılan 10 sn durdurma süresi < uygulamanın 11 sn sınırı | Açık çelişki |
| Kapanışta yaklaşık 11 sn'den, ölümcül hatada 5 sn'den fazla geride kalan okuyucuda satır kaybı | Açık |
| Gerçek barındırma log sürücüsünde test yok | Açık |

15 sn'lik durdurma süresi yalnız bir öneridir: **uygulanmadı, onaylanmadı**. Dağıtım ortamı henüz seçilmedi.

## 6. `err.stack` okumasının kaldırılması

- `apps/api/src/lib/codeLocation.ts` silindi (eski derleme çıktısı `dist/lib/codeLocation.*` da).
- Log satırlarından `errorLocation` alanı kaldırıldı. Stack okumadan güvenli biçimde konum üretecek bir yol kullanmadım. `createLogger` artık ortam parametresi almıyor.
- Korunan alanlar: hata sınıfı, kod, `event`, `operation`, `requestId`.
- Yeni test `apps/api/test/log-no-stack.test.ts` (3 test): `Error.prepareStackTrace` üzerinden stack okumasını izler. Kaldırmadan önce 2 test başarısız oldu (mesaj yolunda 12, istek yolunda 1 okuma); sonra 0 okuma.
- **Silinen testler:** kaldırılan özelliğe ait testleri `log-diagnostics.test.ts` içinden çıkardım (net −8 test). Bunlardan 4'lü parametreli test, "konum yok" diye doğrulayan ve aynı güvenlik denetimlerini yapan tek testle değiştirildi.
- `pnpm verify`: çıkış 0; API 223/223 (20 dosya), web 615, Playwright 123 geçti + 25 atlandı.
- Bedeli: beklenmeyen bir hatada artık logdan kaynak satırı bulunamaz; yalnız sınıf, kod, operation ve requestId ile aranır.

`PB_RISK_R4_R5_FINAL_REPORT.md` §10'daki `errorLocation` anlatımı artık geçersizdir.

## 7. Karar gerektirenler

1. PB-R6: bu teşhisle kalan belirsizliği (mekanizma kanıtlanmadı) kabul ediyor musunuz, yoksa daha ileri bir inceleme mi istiyorsunuz (ör. olay döngüsü tur süresinin ve GC duraklamalarının zaman çizelgesi)?
2. Güncel kod (B2) için dört eşik yeniden ölçülsün mü?
3. PB-R4 log kaybı politikası ve durdurma süresi: dağıtım ortamı seçildiğinde.

Onayınız olmadan başka adım atmayacağım.
