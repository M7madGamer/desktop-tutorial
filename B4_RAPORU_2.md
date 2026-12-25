# B4 — ek düzeltme raporu (2. tur)

Kapsam: yalnızca istediğiniz iki eksik. B5 ve B6'ya başlanmadı. Commit, push, merge ve deploy yapılmadı.

## 1. Özet

| Konu | Durum |
|---|---|
| İki alan hatalıyken birini düzeltmek | Düzeltildi. Kalan hata bölgede duruyor, Orca yeni bir şey okumuyor. Regresyon testleri eklendi. |
| Ekran okuyucu tekrarı | Orca ile araştırıldı ve doğrulandı: sayfa gezinmesinde çift okuma vardı. 5 saniye sonrası için giderildi, **ilk 5 saniye için ve ilk Enter'da hâlâ açık**. |
| Gerçek cihaz testi | **Yapılmadı.** Yalnızca Linux'ta Orca + Chromium, masaüstü görünümü. |

**Önceki raporuma düzeltme:** İlk B4 sürümünün aynı hatayı her Enter'da yeniden duyurduğu Orca'da tutmuyor. 3 koşunun 3'ünde bölge 6 Enter boyunca yalnızca bir kez (2. Enter'da) okundu. Otomatik testler yalnızca DOM'a yeni düğüm eklendiğini ölçüyordu.

## 2. Davranış

- Bölgede hâlâ hatalı olan her alan için ayrı bir paragraf var. Bir alan düzeltilince yalnızca onun paragrafı kalkıyor.
- Bölge `aria-atomic="false"`: bir parçanın kalkması kalanı yeniden okutmuyor.
- Orca, bir öncekiyle birebir aynı canlı mesajı atıyor. Bu yüzden her ikinci denemede metnin sonuna bölünmez boşluk ekleniyor.
- Duyuru 5 saniye sonra bölgeden kaldırılıyor. Alan altındaki görünür mesaj, `aria-invalid` ve açıklama bağı kalıyor.
- "Uygula" düğmesindeki odak davranışı değişmedi; bölge boş kalıyor.
- Yazılan değer bölgeye eklenmiyor.

## 3. Değişen dosyalar

| Dosya | Git durumu | sha256 (ilk 16) |
|---|---|---|
| `apps/web/app/components/plp/FilterPanel.tsx` | zaten "M" | `756726682eba3aa8` |
| `apps/web/e2e/filter-a11y.spec.ts` | zaten "??" (B4'te eklediğim dosya) | `fdfafb771c2ff83c` |

Bu turun başında ve sonunda alınan ağaç hash'lerinde yalnızca bu iki dosya farklı (`node_modules`, `.git`, `mystore` ve derleme çıktıları karşılaştırma dışı).

### Kendi testimde değişen beklenti (lütfen kontrol edin)
"both fields invalid" testi eskiden tek metin bekliyordu: `toHaveText("من: …. إلى: …")`. Şimdi iki ayrı paragraf bekliyor: `locator("p")` → `[FROM, TO]` (2 yerde). Sebep yapının değişmesi. Ayırıcı `". "` kaldırıldı, çünkü Orca onu "." diye okuyordu. Başka hiçbir test silinmedi, atlanmadı veya gevşetilmedi.

### Testlerde diğer değişiklik
Playwright'ın saat kontrolü eklendi: 5 saniyelik süre gerçek bekleme olmadan, testin ilerlettiği saatle ölçülüyor.

## 4. Test sonuçları

| Çalıştırma | Sonuç |
|---|---|
| Düzeltme öncesi (ilk B4 kodu), iki alan testleri | 4 başarısız, 23 başarılı, 1 atlandı |
| Süre testleri, zamanlayıcı eklenmeden önce | 4 başarısız, 31 başarılı, 1 atlandı |
| `filter-a11y.spec.ts`, son hâl | 35 başarılı, 1 atlandı |
| Aynı dosya, 100 tekrar | 3500 başarılı, 100 atlandı |
| `price-filter`, `filter-focus`, `filter-sheet` | 96 başarılı, 36 atlandı |
| `pnpm verify` | çıkış kodu 0 |
| — web birim testleri | 615 başarılı |
| — API testleri | 223 başarılı |
| — Playwright (tümü) | 178 başarılı, 38 atlandı |

### Negatif kontroller
Depodan ayrı bir kopyada kod bilerek bozuldu; her biri 10 tekrarla koştu (360 test, 10'u atlanan).

| Bozma | Başarısız / başarılı | Ne yakaladı |
|---|---|---|
| Düzeltmede bölgenin tamamını silmek | 40 / 310 | iki alan düzeltme testleri |
| Düzeltilen alanı bölgede tutmak | 270 / 80 | 14 test adı |
| Bölünmez boşluğu kaldırmak | 40 / 310 | aynı metin testleri |
| Odak davranışını bozmak | 60 / 290 | düğme ve diğer alan testleri |
| Aynı düğümü yeniden kullanmak | 80 / 270 | tekrar duyuru testleri |
| Eski duyuruyu bırakmak | 20 / 330 | odak taşıyan uygulama testi |
| Yazılan değeri eklemek | 270 / 80 | metin testleri |
| Eski duyurunun geri gelmesi | 10 / 340 | yalnızca masaüstünde |
| Yalnızca ilk hatayı duyurmak | 60 / 290 | iki alan testleri |
| Adresten gelen hatayı duyurmak | 10 / 340 | yalnızca telefonda |
| Süreli kaldırmayı silmek | 40 / 310 | süre testleri |
| Enter'da süreyi yeniden başlatmamak | 20 / 330 | "each Enter starts the time again" |
| Sayacı sıfırlamak | 20 / 330 | kaldırma sonrası metin testi |
| `aria-atomic` kaldırmak | 350 / 0 | yalnızca açılıştaki nitelik kontrolü |
| İlk B4 sürümü | 350 / 0 | aynı nitelik kontrolü (davranış kanıtı değil) |
| İlk B4 sürümü, nitelik kontrolü kopyada çıkarılmış (1 tekrar) | 12 / 23 | her iki görünümde 6 davranış testi |

İlk negatif kontrol koşusu arka plan süre sınırında durduruldu (13 bozma bitmişti). Kalan ikisi ve son satır ayrıca koşturuldu.

## 5. Ekran okuyucu testleri

**Ortam:** Orca 46.1, görünür Playwright Chromium, sanal X ekranı, gerçek tuş olayları. Okunan metin Orca'nın hata ayıklama kaydındaki konuşma satırlarından alındı; ses dinlenmedi. Yalnızca masaüstü yan paneli. Orca ve yardımcı paketler yalnızca bu geçici konteynere kuruldu; proje bağımlılığı değişmedi.

| Senaryo | Ölçüm |
|---|---|
| B4 öncesi, 6 Enter (3 koşu) | mesaj toplam 1 kez (alan açıklamasından) |
| İlk B4 sürümü, 6 Enter (3 koşu) | açıklama 1, bölge 1 (2. Enter'da) |
| Son sürüm, 6 Enter (3 koşu) | bölge 6/6, ayrıca ilk basışta açıklama 1 |
| İki alan hatalı, 3 Enter (5 koşu) | her hata 3 kez, ayrı cümleler olarak; bazıları bir sonraki basışa sarkarak |
| Sonra birini düzeltme (5 koşu) | bölgede kalan hata duruyor, yeni okuma yok (5/5) |
| Gezinme kipi, 5 sn **sonra** (3 koşu) | mesaj 1 kez (yalnızca görünür) |
| Gezinme kipi, 5 sn **içinde** (3 koşu) | mesaj **2 kez** (görünür + gizli bölge) |
| "Uygula" düğmesi (B4 öncesi ve sonrası, 3'er koşu) | Orca konuşması aynı; bölge boş |

"Uygula" senaryosunda mesajın iki kez duyulması B4'ten önce de var (alan açıklaması davranışı).

**Erişilebilirlik ağacı:** Bölge doluyken mesaj ağaçta iki kez bulunuyor. Otomatik bir kural tarayıcısı (axe vb.) projede yok; yeni bağımlılık eklememek için çalıştırılmadı.

## 6. Açık riskler

1. **İlk Enter'da çift okuma (Orca):** alan açıklaması ve bölge aynı mesajı okuyor. Başka okuyucular açıklama değişikliğini duyurmayabilir; bu yüzden bölgenin ilk duyurusu kaldırılmadı.
2. **İlk 5 saniyede gezinme:** mesaj iki kez okunuyor. Süre kısaltılabilir, ama bu kez duyuru okunmadan silinebilir. Süre tek bir sabit (`NOTICE_MS`).
3. **5 saniye sonra bölge boşalıyor**, hata sürse bile. Bu, "düzeltince kalan hata korunur" davranışından ayrı bir tercih; görünür mesaj ve `aria-invalid` kalıyor. Onaylamıyorsanız geri alınabilir, ama gezinmede çift okuma geri döner.
4. **Bölünmez boşluk** Orca'nın yineleme filtresine yönelik bir çözüm; diğer okuyuculardaki etkisi bilinmiyor.
5. Deneme sayacı modül düzeyinde tutuluyor (yalnızca tarayıcıdaki Enter ile artıyor).

## 7. Doğrulanamayanlar

- NVDA, JAWS, VoiceOver (macOS/iOS), TalkBack
- Gerçek telefon veya başka gerçek cihaz
- Safari ve Firefox
- Telefon alt panelinde ekran okuyucu davranışı (yalnızca Playwright ile DOM düzeyinde test edildi)

Orca sonuçları bu okuyuculara genellenemez.

## 8. Koruma kontrolleri

- HEAD `810359e`, stage 0, stash 0
- `git status`: aynı 32 kayıt
- `M3_TRANSFER_MANIFEST.tsv` hash'i değişmedi (`c5c13b6e0860e793`)
- D-39 dosyaları, `ListingView.tsx`, dil katalogları, yapılandırma ve bağımlılıklar değişmedi

**Ekler:** `B4_v2.diff` (B4 öncesine göre tam fark), `B4_v1_v2.diff` (yalnızca bu turda değişenler).

Sonraki aşama için onayınızı bekliyorum.
