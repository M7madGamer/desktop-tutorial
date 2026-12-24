# B4 uygulama raporu — fiyat hatasının duyurulması (2026-12-24)

Durum: B4 uygulandı ve aşağıdaki kontrollerden geçti. Ekran okuyucu ve gerçek cihaz testi yapılmadı. B5 ve B6'ya başlanmadı. Commit, push, merge, deploy yok.

## Değişen dosyalar
| Dosya | Değişiklik |
|---|---|
| apps/web/app/components/plp/FilterPanel.tsx | Duyuru durumu ve `role="status"` bölgesi |
| apps/web/e2e/filter-a11y.spec.ts | Yeni: 10 test, telefon ve masaüstü |

Diff: `B4.diff` (aynı klasörde).

## Davranış
- Odak zaten hatalı alandayken (Enter) alan adı ve hata mesajı durum bölgesine yazılır.
- Her denemede yeni bir DOM düğümü eklenir; böylece aynı metin ikinci Enter'da yeniden eklenir.
- Odak alana taşınıyorsa (Uygula düğmesi veya diğer alanda Enter) bölgeye bir şey yazılmaz; alanın açıklaması okunur.
- Değer düzeltilince, sorgu değişince veya sonraki uygulamada odak taşınınca duyuru silinir.
- Bölgeye yazılan fiyat değeri girmez.
- Adresten gelen geçersiz fiyat açılışta duyurulmaz (B6 konusu).

## Sonuçlar
| Kontrol | Sonuç |
|---|---|
| Yeni testler, düzeltmeden önce | 19 başarısız, 1 atlandı |
| Yeni testler, düzeltmeden sonra | 19 geçti, 1 atlandı |
| 100 tekrar | 1900 geçti, 0 başarısız, 100 atlandı |
| Mevcut filtre testleri (price-filter, filter-focus, filter-sheet) | 96 geçti, 36 atlandı |
| `pnpm verify` | çıkış 0; web 615, API 223, Playwright 162 geçti / 38 atlandı |

Atlanan yeni test: "eski duyuru aynı filtrelerle geri gelmez" telefonda atlanır, çünkü adres değişince filtre sayfası kapanır.

### Düzeltme öncesi başarısızlığın sınırı
19 testin tümü aynı noktada düştü: durum bölgesi henüz yoktu. Bu, her testin kendi davranışını ölçtüğünü kanıtlamaz. Özgün sorunun davranış kanıtı analiz aşamasındaki sondadır: ikinci Enter dahil hiçbir canlı bölge değişmiyordu. Testlerin ayırt ediciliği aşağıdaki negatif kontrollerle doğrulandı.

### Negatif kontroller (her biri ayrı kopyada, 10 tekrar)
| Bozulan davranış | Düşen testler | Sonuç |
|---|---|---|
| Düzeltme tamamen geri alındı | 19 testin hepsi | 190 başarısız |
| Odak taşınırken de duyur | Uygula düğmesi, diğer alanda Enter, eski duyurunun silinmesi | 60 başarısız, 130 geçti |
| Aynı düğüm yeniden kullanılır | İkinci Enter | 20 başarısız, 170 geçti |
| Düzeltince silinmez | Düzeltme | 20 başarısız, 170 geçti |
| Odak taşınan uygulamada silinmez | Eski duyurunun silinmesi | 20 başarısız, 170 geçti |
| Yazılan değer bölgeye eklenir | Tam metni kontrol eden 7 test | 130 başarısız, 60 geçti |
| Sorgu değişince silinmez | Aynı filtrelerle geri gelme (masaüstü) | 10 başarısız, 180 geçti |
| Yalnız ilk hata duyurulur | İki alan hatalı | 20 başarısız, 170 geçti |
| Adresteki hata açılışta duyurulur | Açılış | 20 başarısız, 170 geçti |

Her kontrolde 10 test çalıştırması atlandı (yukarıdaki telefon testi). Testlere sabit bekleme eklenmedi; mevcut testlere dokunulmadı.

## Açık kalanlar ve sınırlar
- TalkBack, VoiceOver, NVDA, gerçek cihaz, Safari ve Firefox testi yok. Testler yalnızca DOM sinyallerini ölçer; yeni düğümle tekrar duyurunun gerçekten okunduğu doğrulanmadı.
- Durum bölgesindeki gizli metin, ekran okuyucuyla satır satır gezinirken görünür hata mesajına ek olarak ikinci kez okunabilir.
- İki alan da hatalıyken biri düzeltilirse duyurunun tamamı silinir; diğer alanın görünür mesajı ve `aria-invalid` durumu kalır.
- B5, B6, `main` üzerindeki kalıcı `tabindex="-1"` ve PB-R6 açık durumda; bu çalışmada ele alınmadı.

## Çalışma ağacı
Başlangıç hash listesine göre yalnızca yukarıdaki iki dosya farklı. `git status` 32 kayıt (15 modified / 17 untracked), başlangıçla aynı; HEAD `810359e`, stage 0, stash 0. Manifest hash'i (`c5c13b6e…`), `pb/` ve `r67/` değişmedi. Negatif kontrol kopyası silindi, veritabanı durduruldu.
