# B5 Paket 2 — B5-4 raporu

Tarih: 2026-12-25. Commit, push, merge ve deploy yapılmadı. B5-5, B4-A1…A4 ve B6'ya başlanmadı.

## 1. Sonuç

- **B5-4 düzeltildi.** Yükleme sürerken sıralama değişince filtre, filtre değişince de sıralama korunuyor; telefonda ve masaüstünde.
- Son kodla `pnpm verify` bir kez çalıştırıldı ve geçti.
- **Bir sınır kaldı:** masaüstünde, etiketle kaldırılan bir filtre yüklenirken kenar panelinden başka filtre uygulanırsa kaldırılan filtre geri geliyor (bölüm 8). Önceden de vardı; sıralamayla ilgisi yok.

## 2. Doğrulanmış kök neden

Sıralama menüsü yeni adresi, kullanıcının istediği son sorgudan değil, **ekranda hâlâ duran eski sayfanın sorgusundan** kuruyordu. Yeni adres bekleyen isteğin yerine geçtiği için bekleyen filtre kayboluyordu.

Aynı kalıp ters yönde de vardı. Sıralama yüklenirken:

- masaüstü kenar paneli sıralamayı düşürüyordu;
- etiket kaldırma ve iki "temizle" bağlantısı, telefon ve masaüstünde sıralamayı düşürüyordu.

Telefondaki filtre paneli bekleyen sorguyu zaten kullanıyordu (Aşama 2, B2).

## 3. Önce / sonra

Gerçek derlemede ölçüldü; istekler yanıt gelmeden bekletildi. Son istek de her satırda adresle aynı değerleri taşıyor.

| İşlem | Görünüm | Önce | Sonra |
|---|---|---|---|
| min=300000, sonra sıralama | ikisi | `?sort=price_asc` | `?sort=price_asc&min=300000` |
| Sıralama, sonra min=300000 | masaüstü | `?min=300000` | `?sort=price_asc&min=300000` |
| Filtre, sıralama, min=400000 | masaüstü | `?min=400000` | `?sort=price_asc&min=400000` |
| Etiketi kaldır, sonra sıralama | ikisi | `?sort=price_asc&min=300000` | `?sort=price_asc` |
| Sıralama, sonra etiketi kaldır veya temizle | ikisi | (boş) | `?sort=price_asc` |
| Filtreyi uygula, yüklenirken geri al | masaüstü | `?min=300000` | (boş) |
| Sıralamayı seç, yüklenirken geri al | ikisi | adres doğru, 1 gereksiz geçmiş kaydı | gereksiz kayıt yok |

Sıralama menüsü artık yükleme boyunca seçilen değeri gösteriyor; önce eski seçime dönüyordu.

## 4. Değişen dosyalar

| Dosya | Gerekçe |
|---|---|
| `ListingView.tsx` | Kullanıcının istediği son sorguyu sıralama menüsüne, etiketlere, kenar paneline ve temizle bağlantısına verir. Bu değer telefon paneli için zaten hesaplanıyordu. |
| `SortSelect.tsx` | Yüklenirken geri alınan seçim gereksiz geçmiş kaydı bırakmaz. |
| `ActiveFilters.tsx` | Bağlantılar istenen son sorgudan kurulur; ekrandaki etiketler değişmez. |
| `FilterPanel.tsx` | Kenar paneli bekleyen sıralamayı korur; yüklenirken geri alınan filtre uygulanmaz. |
| `format-baseline.json` | `SortSelect.tsx` satırı silindi (aşağıya bakın). |
| `e2e/filter-sort-pending.spec.ts` | Yeni; 16 test, iki görünümde 32 koşu. |

**Özellikle bakmanızı istediğim iki dosya**

- **`FilterPanel.tsx`:** Paket 1'de yasaktı. Burada gerekliydi, çünkü masaüstünde sıralamayı düşüren kod bu dosyada. B4'ün hata mesajı ve duyuru kısmına dokunulmadı; `filter-a11y.spec.ts` değişmedi.
- **`format-baseline.json`:** `SortSelect.tsx` biçimsiz eski dosyalar listesindeydi. Depo kuralına göre böyle bir dosya düzenlenince biçimlendirilir ve satırı listeden silinir; yoksa `pnpm verify` geçmez. Bu yüzden `SortSelect.tsx` diff'inin bir kısmı yalnızca satır düzenidir. Satır silmek onay istemiyor, ama izin metninizde bu dosya geçmediği için ayrıca belirtiyorum.

## 5. Zorunlu senaryolar

Her test adresi, giden isteği ve ekrandaki ürünleri denetler. Ürünler, aynı adresi yeni sekmede sıfırdan açınca gelen listeyle karşılaştırılır.

| # | Senaryo | Durum |
|---|---|---|
| 1 | Fiyat filtresi uygulanırken sıralama | **Passed** |
| 2 | Birden fazla filtre (mağaza, en az, en çok) | **Passed** |
| 3 | Eski yanıt yeni durumu ezmiyor (iki geliş sırası) | **Passed** |
| 4 | Adres ve istek aynı değerleri taşıyor | **Passed** |
| 5 | Hızlı art arda filtre ve sıralamada son tercih | **Passed**; etiket + kenar paneli sırası **Known Limitation** |
| 6 | Geri/ileri ve gereksiz geçmiş kaydı | **Passed** |
| 7 | Telefon ve masaüstü | **Passed** (tarayıcıda telefon görünümü); gerçek cihaz **Not Tested** |
| 8 | Normal sıralama ve filtre | **Passed** |

Senaryo 3'te yeni seçim eski isteği iptal ediyor; testler iki yanıtı her iki sırayla serbest bırakıp sonucu denetliyor.

## 6. Test aşamaları ve süreler

Saatler UTC.

| Aşama | Başlangıç–bitiş | Süre | Test | Sonuç |
|---|---|---|---|---|
| Yeni testler, orijinal kod | 09:29:41–09:30:28 | 47 sn | 32 | 29 başarısız (beklenen), 3 geçti |
| Yeni testler, düzeltilmiş kod | 09:31:08–09:31:43 | 35 sn | 32 | **Passed**, 32/32 |
| `pnpm verify`, son kod, bir kez | 09:33:13–09:38:20 | 5 dk 7 sn | 1100 birim + 284 Playwright | **Passed**, çıkış 0 |
| Negatif kontroller, birer kez | 09:39:28–09:45:38 | 6 dk 10 sn | 12 × 32 = 384 | **Passed**, 12/12 yakalandı |
| Yeni dosya, 10 tekrar | 09:45:38–09:50:36 | 4 dk 58 sn | 320 | **Passed**, 320/320 |

- **`pnpm verify` ayrıntısı:** config 12, ui 12, i18n 44, money 147, contracts 47, web 615, API 223. Playwright 246 geçti, 38 atlandı, 0 başarısız. Paket 1'in 36 koşusu ve B4 testleri buna dahil. 38 atlama Paket 1 sonundaki sayıyla aynı; yeni dosyada atlanan test yok.
- **Orijinal kodda geçen 3 koşu:** tek tek kullanım (iki görünüm) ve telefonda "sıralama, sonra fiyat". Bunlar zaten doğru çalışıyordu.
- **Neden 10 tekrar:** B5-4 bir yarış koşulu. Tekrar yalnızca yeni dosyada yapıldı.
- **Durdurulan koşu:** Süre talimatınızdan önce 10 tekrarlı negatif kontroller başlamıştı. Durdurdum; yarım sonuçları saymadım.
- **Biçim denetimi:** İlk denemede başarısız oldu; bölüm 4'teki satır silinince geçti.

**Çalıştırılmayanlar (Not Tested)**

| Ne | Neden |
|---|---|
| 100 tekrar | Gerekçesi yok; 10 tekrarda kararsızlık görülmedi |
| Tam paketin ikinci koşusu | Kod `verify` sonrasında değişmedi |
| Orca | Bu pakette istenmedi. Duyuru kodu değişmedi ve Paket 1 testleri geçti; ancak menünün yükleme sırasında yeni değeri göstermesi ekran okuyucuda dinlenmedi |
| NVDA, JAWS, VoiceOver, TalkBack, gerçek cihaz | Bu ortamda yok |

## 7. Negatif kontroller

Düzeltmenin her parçası, atılabilir kopyada tek tek bozuldu.

| Bozulan parça | Başarısız koşu (32'de) | Durum |
|---|---|---|
| Sıralama menüsü eski sorguyu kullanıyor | 18 | **Passed** |
| Sıralama menüsü bütün filtreleri atıyor | 26 | **Passed** |
| Kenar paneli eski sıralamayı kullanıyor | 2 | **Passed** |
| Telefon paneli eski sorguyu kullanıyor | 2 | **Passed** |
| Etiketler eski sorguyu kullanıyor | 4 | **Passed** |
| Boş ekranın temizle bağlantısı eski sorguyu kullanıyor | 2 | **Passed** |
| En çok fiyat, bekleyen sorgudan okunmuyor | 4 | **Passed** |
| Geri alınan filtre atlanıyor (yalnızca masaüstü) | 1 | **Passed** |
| Geri alınan sıralama yeni geçmiş kaydı ekliyor | 2 | **Passed** |
| Geri alınan filtre yeni geçmiş kaydı ekliyor | 2 | **Passed** |
| Sıralama hep mevcut kaydın üzerine yazıyor | 10 | **Passed** |
| Filtre hep mevcut kaydın üzerine yazıyor | 2 | **Passed** |

Buradaki "Passed", bozmanın testlerce yakalandığı anlamına gelir.

## 8. Bilinen sınırlamalar ve açık riskler

1. **Known Limitation — kaldırılan filtre geri gelebiliyor (masaüstü).** `?min=300000` açıkken etiket kaldırılır ve yanıt gelmeden kenar panelinden en çok fiyat uygulanırsa sonuç `?min=300000&max=900000` olur. Kenar panelindeki form, yanıt gelene kadar eski değeri tutuyor. Orijinal kodda da aynı; telefonda yok. Düzeltmek formun yenilenme ve odak davranışını değiştirir, bu yüzden dokunmadım. Kalıcı testi yok, yalnızca ölçüldü.
2. **B5-5 açık:** başarısız istekte liste hata ekranına dönüyor.
3. **B4-A1…A4 ve B6 açık.**
4. Gerçek cihaz ve Orca dışındaki ekran okuyucular denenmedi.

## 9. Git durumu

| | Başlangıç | Şimdi |
|---|---|---|
| HEAD | `810359e` | aynı |
| `git status` satırı | 32 | 32, birebir aynı |
| Stage / stash | 0 / 0 | 0 / 0 |
| İzlenmeyen dosya | 504 | 505 (yeni test dosyası) |

Başlangıç durumu Paket 1 sonuyla aynıydı; beklenmedik fark yoktu. Tüm ağacın hash karşılaştırmasında yalnızca bölüm 4'teki altı dosya farklı. `RISK_REGISTER.md`, `M3_TRANSFER_MANIFEST.tsv`, `filter-a11y.spec.ts` ve `filter-results-a11y.spec.ts` aynı. Tam değişiklik `B5_PAKET2.diff` dosyasında; başlangıç dosyalarına uygulanınca depodaki hâli birebir veriyor.
