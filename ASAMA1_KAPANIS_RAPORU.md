# Aşama 1 kapanış raporu: filtre odak testleri ve boş sonuç odak kaybı (2026-12-24)

## Aşama durumu
**TAMAMLANDI** (onayladığınız kapsam). Ekran okuyucu ve gerçek cihaz doğrulaması bu kapsamda değildi ve açık.

## Değişen dosyalar (üç)
| Dosya | Değişiklik |
|---|---|
| `apps/web/e2e/filter-focus.spec.ts` | A: 4 mevcut teste anlık denetim. B: 3 mevcut teste denetim, 2 yeni test. C: 2 yeni test. Önceki iki etiket testine `data-testid` alanı |
| `apps/web/app/components/plp/ListingView.tsx` | Boş sonuçtaki "filtreleri temizle", mevcut etiket/temizle odak mekanizmasına bağlandı |
| `docs/reports/FILTER_FOCUS_FIX_REPORT.md` | Yalnız §1 tablosunun `filter-focus.spec.ts` satırı |

Tam diff: `asama1_degisiklikler.diff`.

**Düzeltme:** yeni mekanizma eklenmedi. Boş durum kutusu aynı `onClickCapture` işleyicisini kullanıyor; bağlantıya `data-testid="empty-clear-filters"` verildi; işleyici bu bağlantıyı "tümünü temizle" gibi sayıyor. Odak, etiket satırındaki "tümünü temizle" ile aynı hedefe gider: masaüstünde sıralama menüsü, mobilde filtre düğmesi.

**Testlerde gevşetme yok:** silinen 9 satırın her biri daha sıkı ya da eşdeğer haliyle değiştirildi; doğrulama kaldırılmadı, atlama veya süre uzatma eklenmedi. Tek davranış farkı: etiket tıklama testi mobilde artık `click()` yerine `tap()` kullanıyor.

§1 satırı önceki aşamanın testlerini (apply ve klavyeyle ilk/son etiket) anlatır. Bugün eklenenler o rapora yazılmadı.

## Negatif kontroller (depo dışı kopya, her test 10 tekrar)
| Kontrol | Eski hale getirilen | Başarısız olan testler | Sonuç |
|---|---|---|---|
| A | `FilterPanel.tsx` (`useEffect`) | 4 güçlendirilen test + önceki "apply" testi, masaüstü | 50 başarısız, 250 geçti, 120 atlandı |
| B | `ListingView.tsx` (ilk düzeltme öncesi) | 9 etiket/temizleme testi, iki görünüm | 180 başarısız, 120 geçti, 120 atlandı |
| C | `ListingView.tsx` (bu düzeltme öncesi) | yalnız 2 boş sonuç testi, iki görünüm | 40 başarısız, 260 geçti, 120 atlandı |

Her kontrolde beklenen testler 10/10 başarısız oldu, diğerleri 10/10 geçti. Ayrıca düzeltme yazılmadan önce depoda: 4 başarısız (C), 26 geçti, 12 atlandı.

## Güncel kodda tekrarlar (her test 100 kez)
| Görünüm | Test | Geçti | Başarısız | Atlandı (diğer görünüme ait) |
|---|---|---|---|---|
| Masaüstü | 18 | 1800 | 0 | 300 |
| Mobil (Pixel 7 öykünmesi) | 12 | 1200 | 0 | 900 |

## `pnpm verify`
Çıkış 0, ilk denemede. config 12, ui 12, i18n 44, money 147, contracts 47, web 615, API 223; Playwright 131 geçti, 25 atlandı (önceki 123 + 4 yeni test × 2 görünüm).

Test veritabanını başlatan ilk komutum yanlış günlük yolu yüzünden başarısız oldu; düzeltip başlattım, koşudan sonra durdurdum.

## Çalışma ağacı
- Başlangıç ve bitiş `git status` çıktısı aynı: 15 değiştirilmiş, 17 izlenmeyen. Hiçbiri temizlenmedi veya taşınmadı.
- Tüm ağacın hash karşılaştırmasında yalnız yukarıdaki üç dosya farklı.
- HEAD `810359e`, stage 0, stash 0; manifest `c5c13b6e0860e793`.
- D-39: 5 dosya kayıtlı hash ile aynı; `RISK_REGISTER.md` önceki izinli düzenlemeler nedeniyle farklı, bu aşamada değişmedi.

## Açık kalanlar
- Ekran okuyucu doğrulaması yapılmadı; `activeElement` ve `:focus-visible` denetimleri onun yerine geçmez.
- Gerçek cihazda mobil doğrulama yok; yalnız Chromium öykünmesi. Safari/Firefox denenmedi.
- Telefon filtre sayfasının akışı ve gezinme sırasında tarayıcının geri tuşu incelenmedi (Aşama 2).
- Fare/dokunmayla temizlemeden sonra odak halkası masaüstünde sıralama menüsünde görünüyor, mobilde düğmede görünmüyor (Chromium davranışı; testler bunu olduğu gibi kaydediyor).
- PB-R6, PB-R3–R5, gerçek CI, G0, E-03, E-06 durumları değişmedi.

## İnsan kararı
Bu aşamanın kabulü. Bu rapor, izinli dosya listesinde olmadığı için depoya yazılmadı; isterseniz `docs/reports/` altına eklerim.

## Sonraki aşama
Aşama 2 (mobil filtre akışı ve erişilebilirlik). Onayınız olmadan başlamayacağım.
