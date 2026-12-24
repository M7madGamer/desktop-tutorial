# Klavye odağı testi incelemesi: `filter-focus.spec.ts:81` (2026-12-24)

Salt inceleme. Web kaynağı, test ve test ayarları değiştirilmedi (hash'lerle doğrulandı). Düzeltme uygulanmadı; onayınızı bekliyor.

## 1. Sonuç

Üç olasılıktan ikisi birlikte geçerli:

| Soru | Cevap |
|---|---|
| Arayüz kaynaklı odak kaybı mı? | **Evet, ama geçici.** Odak her denemede kısa süre `<body>`'ye düşüyor ve geri veriliyor. Denemelerde kalıcı kayıp görülmedi |
| Testin yanlış zamanda kontrol yapması mı? | **Evet.** Test bazen tam bu aralıkta okuyor |
| Zamanlama yarışı mı? | Evet: yukarıdaki ikisinin sonucu |

Yani bu yalnızca "kararsız test" değil: arayüzde gerçek ama milisaniyeler süren bir odak boşluğu var.

## 2. Mekanizma

1. Filtre uygulanınca `FilterPanel.tsx` içindeki formun `key` değeri değişiyor ve React formu (düğme dahil) söküp yeniden kuruyor. Odaktaki düğme sayfadan kalkınca odak `<body>`'ye düşüyor.
2. Odağı geri veren kod bir `useEffect` içinde. Bu, DOM değiştikten **sonra**, ayrı bir anda çalışıyor. Aradaki sürede etkin öğe `<body>`.
3. Adres çubuğu, yeni form ekrana gelmeden önce değişiyor. Bu yüzden testteki `toHaveURL` ve `toBeFocused` bazen **eski** düğme üzerinde geçiyor; hemen sonraki tek okuma ise boşluğa denk geliyor.

## 3. Ölçüm

Derlenmiş uygulama yerelde sunuldu; depo dışındaki bir betik testin adımlarını tekrarladı ve odak olaylarını zaman damgasıyla kaydetti. 2 saniye sonra bir kez daha okundu.

| Koşul | Deneme | İlk okuma başarısız | 2 sn sonra odak yok |
|---|---|---|---|
| Tek tarayıcı | 100 | 0 | 0 |
| 4 paralel | 200 | 3 | 0 |
| CPU 6 kat yavaş | 100 | 0 | 0 |
| Veri isteği 1,5 sn gecikmeli, 4 paralel | 100 | 0 | 0 |

- İlk üç koşulda kaydedilen 400 denemenin **400'ünde** düğme değiştiği anda etkin öğe `<body>` idi.
- Başarısız 3 okumanın 3'ü de bu boşluğun içine düşüyor.
- Boşluk süresi: 2,6–22 ms (CPU yavaşlatılınca 17–83 ms).
- Adres değişimi ile DOM değişimi arası: 8,5–96 ms (yavaş CPU'da 133–395 ms).
- Testin kendisi daha önce 30 tekrarda 4 kez başarısız olmuştu.

Betiğin okuma anları testinkiyle birebir aynı değil; başarısızlık oranları karşılaştırılmamalı.

## 4. Etki

- Klavye kullanıcısı için odak geri geliyor. Boşlukta basılan bir tuş `<body>`'ye gider; pencere çok kısa.
- Ekran okuyucunun bu anlık `<body>` geçişini duyurup duyurmadığı **denenmedi**. Gerçek yardımcı teknolojiyle test yapılmadı.
- Yalnız masaüstü Chromium ve yerel demo verisi incelendi.
- Aynı "geri ver" kalıbı `ListingView.tsx` içindeki filtre etiketi kaldırma için de var (kod okuması; ayrıca ölçülmedi). Aynı test dosyasındaki başka testler de aynı kontrol sırasını kullanıyor.
- Kod okumasında bir kalıcı kayıp yolu teorik olarak mümkün: sayfa, beklenenden farklı bir sorguyla sonuçlanırsa odak bilerek geri verilmiyor. Bunu tetikleyen bir durum denemedim ve görmedim.

## 5. Önerilen düzeltme (uygulanmadı, denenmedi)

**A. Arayüz (önerilen).** `FilterPanel.tsx` ve `ListingView.tsx` içinde odağı geri veren `useEffect`'i `useLayoutEffect` yapmak. Böylece odak, DOM değişimiyle aynı anda, tarayıcıya sıra gelmeden geri verilir. Koşul: gezinmenin "bitti" durumu yeni formla aynı React güncellemesinde gelmeli. Bunu doğrulamadım; gelmiyorsa bu değişiklik yetmez.

Alternatif: formu tümden yeniden kurmayıp yalnız alanları yenilemek, böylece düğme hiç sökülmez. Daha büyük bir değişiklik.

**B. Test.** Enter'dan önce eski düğmeyi işaretlemek, **yeni** düğmenin gelmesini beklemek, sonra odağı bir kez okumak. Böylece test eski düğmeyle yanlışlıkla geçmez ve boşluk kalırsa yakalar. Yalnız beklemeyi uzatmayı (`expect.poll`) önermiyorum: geçici kaybı gizler.

**Doğrulama planı:** önce B (mevcut kodda başarısız olduğunu görmek), sonra A, ardından testi en az 200 kez tekrarlamak, ölçüm betiğini yeniden koşmak ve `pnpm verify`.

## 6. Bu turdaki diğer iş

`RISK_REGISTER.md`: yalnız PB-R6 maddesindeki "yeniden ölçülmedi" cümlesi, B2 sonucu, gürültü notu ve süren açık riskle değiştirildi. Durum PARTIALLY CLOSED. Manifest ve diğer D-39 dosyaları değişmedi.

Not: kapsayıcı bu turdan önce 10:06:08 UTC'de yeniden başlamıştı; ölçümü etkileyen bir koşu yoktu.
