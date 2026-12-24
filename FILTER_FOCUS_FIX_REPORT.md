# Filtre sonrası geçici odak kaybının düzeltilmesi (2026-12-24)

İnsan incelemesi bekliyor. Commit, push, merge, deploy ve M3 yok. Yeni bağımlılık yok. Manifest ve D-39 dosyaları bu turda değişmedi.

**Ekran okuyucu davranışı test edilmedi.** Gerçek bir yardımcı teknolojiyle deneme yapılmadı. Aşağıdaki sonuçlar yalnız tarayıcıdaki etkin öğeye (`document.activeElement`) ve `:focus-visible` durumuna dayanır; yalnız Chromium.

## 1. Değişen dosyalar

Kaynak hash karşılaştırmasında yalnız şu üçü değişti:

| Dosya (`apps/web/`) | Değişiklik |
|---|---|
| `e2e/filter-focus.spec.ts` | 81. satırdaki test (artık 110. satır) sıkılaştırıldı; iki yardımcı işlev eklendi |
| `app/components/plp/FilterPanel.tsx` | Odağı geri veren `useEffect` → `useLayoutEffect` (+ içe aktarma, 2 satır yorum) |
| `app/components/plp/ListingView.tsx` | Aynısı |

Test değişikliği: Enter'dan önce sayfaya bir gözlemci kuruluyor. **Yeni** düğme sayfada ilk görüldüğü anda odağın ve odak halkasının onda olup olmadığı kaydediliyor ve doğrulanıyor. Eski düğme bu koşulu sağlayamaz. Var olan doğrulamalar aynen duruyor; bekleme süresi uzatılmadı, doğrulama gevşetilmedi, test atlanmadı.

## 2. Adım adım sonuçlar

### 2.1 Test, düzeltmeden önce
30 tekrarın **30'u başarısız**: yeni düğme geldiğinde `focused: false, ring: false`. Eski testte aynı hata yalnız ara sıra görünüyordu (30'da 4).

### 2.2 Koşul: gezinmenin bitişi yeni formla aynı güncellemede mi?
**Evet.**
- Kaynak (react-router 7.18.7, `completeNavigation`): yeni veri (`loaderData`) ile `navigation: IDLE` tek `updateState` çağrısıyla veriliyor.
- Çalışma anı: React commit'lerini dinleyen, depo dışındaki bir betik, odaktaki öğeyi **kaldıran commit'in sonunda** durumu kaydetti:

| Akış | Derleme | Deneme | O commit'te gezinme | O commit sonunda odak |
|---|---|---|---|---|
| Fiyat uygula (`FilterPanel`) | eski | 100 | idle | `<body>` (100/100) |
| Fiyat uygula | yeni | 200 | idle | yeni düğme (200/200) |
| Etiket kaldır (`ListingView`) | eski | 100 | idle | `<body>` (100/100) |
| Etiket kaldır | yeni | 200 | idle | kalan etiket (200/200) |

Eski derleme, düzeltme öncesi dosyalarla depo dışındaki bir kopyada üretildi.

### 2.3 Düzeltilmiş test, 200 tekrar
**200 geçti, 0 başarısız** (masaüstü, 2 işçi, 2,7 dakika).

### 2.4 Ölçüm betiği (önceki turdakinin aynısı)

| Koşul | Deneme | İlk okuma başarısız, önce → sonra | 2 sn sonra odak yok | Yeni düğme ilk görüldüğünde odak onda |
|---|---|---|---|---|
| Tek tarayıcı | 100 | 0 → 0 | 0 | 100/100 |
| 4 paralel | 200 | 3 → 0 | 0 | 200/200 |
| CPU 6 kat yavaş | 100 | 0 → 0 | 0 | 100/100 |
| Veri 1,5 sn gecikmeli | 100 | 0 → 0 | 0 | 100/100 |

"Önce" sütunu bir önceki turun ölçümüdür; o turda bu koşulların ilk üçünde düğme değiştiği anda odak 400/400 `<body>` idi.

**Betiğin yanıltıcı sayısı:** çıktıdaki `focusNeverBack` bu kez 100/200 gibi görünür ve `gapMs` boştur. Bu bir odak kaybı değildir: betik "düğme değişti" kaydından **sonra** gelen `focusin` olayını arıyor; düzeltmeyle `focusin` o kayıttan **önce** geliyor. Ham olay sırasında 500/500 denemede bu doğrulandı. Betiği değiştirmedim.

### 2.5 `pnpm verify`
**Çıkış 0** (tek koşu):

| Paket | Sonuç |
|---|---|
| config / ui / i18n / money / contracts | 12 / 12 / 44 / 147 / 47 |
| web / API birim testleri | 615 / 223 |
| Playwright | 123 geçti, 25 atlandı, 0 başarısız |

`filter-focus.spec.ts` içinde 22 test geçti; kalanları projeye göre (mobil/masaüstü) zaten atlanan testler. Biçim, lint, tip denetimi ve derleme `verify` içinde geçti.

## 3. Sınırlar

- **`ListingView` düzeltmesinin depoda kalıcı bir gerileme testi yok.** Yukarıdaki commit ölçümü düzeltmeyi gösteriyor, ama biri `useEffect`'e geri dönerse mevcut etiket testleri bunu büyük olasılıkla yakalamaz. İzniniz testin yalnız ilgili kısmı içindi.
- Aynı şekilde fiyat alanı (Enter) ve mağaza kutusu testleri eski kontrol sırasını kullanıyor; `FilterPanel` düzeltmesi onları da kapsar, fakat yeni denetim yalnız "apply" testinde.
- Telefon görünümünde alt sayfa akışı mevcut testlerle geçti; ayrıca ölçülmedi.
- Sayfa beklenenden farklı bir sorguyla sonuçlanırsa odağın bilerek geri verilmediği yol değişmedi; denenmedi.

## 4. Karar gerektiren

Etiket kaldırma (ve istenirse fiyat alanı / mağaza kutusu) testlerine aynı "yeni öğe geldiği anda odak" denetimini eklememi ister misiniz? Yalnız `filter-focus.spec.ts` değişir.
