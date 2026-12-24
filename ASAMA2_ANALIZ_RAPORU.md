# Aşama 2 analiz raporu: mobil filtre akışı ve erişilebilirlik (2026-12-24)

## Aşama durumu
**KISMEN TAMAMLANDI.** İnceleme ve analiz bitti; uygulama onayınızı bekliyor. Depoda hiçbir kaynak, test, yapılandırma veya rapor dosyası değiştirilmedi.

## Yöntem ve sınırı
- Ölçümler Chromium'un Pixel 7 **öykünmesinde**, mevcut güncel derlemede, depo dışı betiklerle yapıldı. **Gerçek cihaz testi değildir.**
- **Ekran okuyucu kullanılmadı.** Erişilebilirlik ağacı Chromium'dan okundu; bu, TalkBack veya VoiceOver doğrulaması değildir.
- **Safari ve Firefox test edilmedi.**
- Her davranış **bir kez** ölçüldü; tekrar koşusu yok.

## 1. İncelenen dosyalar
`FilterSheet.tsx`, `FilterPanel.tsx`, `ListingView.tsx`, `ActiveFilters.tsx`, `modal-focus.ts`, `focus-unobscured.ts`, `routes/category.tsx`, `root.tsx`; testler: `filter-focus.spec.ts`, `price-filter.spec.ts`, `target-size.spec.ts`, `a11y-focus.test.ts`, `playwright.config.ts`.

## 2. Mevcut mobil akış
1. "تصفية" düğmesine dokunulur; alttan `role="dialog"` `aria-modal` sayfa açılır. Odak kapat düğmesine gider, sayfanın geri kalanı `inert` olur, arka plan kaydırması kilitlenir.
2. Mağaza ve fiyat seçimi taslaktır; "عرض النتائج" denmeden adres değişmez.
3. Kapatma: X, Escape veya karartılmış alana dokunma. Taslak atılır, odak filtre düğmesine döner.
4. Uygulama: geçersiz fiyat varsa sayfa açık kalır ve odak alana gider. Geçerliyse gezinme başlar ve sayfa **hemen** kapanır; sonuçlar sonra gelir.
5. Panel açık/kapalı durumu yalnız bileşen içinde tutulur; tarayıcı geçmişine yazılmaz.

### Beklendiği gibi çalışanlar (ölçüldü)
| Konu | Sonuç |
|---|---|
| X, Escape, dışarı dokunma | üçünde de kapanıyor, odak filtre düğmesinde, `inert` ve kaydırma kilidi kalkıyor |
| Kapatınca taslak | atılıyor |
| Uygulama sonrası | odak filtre düğmesinde; sonuç sayısı `aria-live` bölgesinde bir kez değişiyor, öğe aynı kalıyor |
| Sekme sırası | kapat, mağazalar, fiyat alanları, kategoriler, temizle, uygula; 19 durakta örtülen öğe yok (beklemesiz ilk ölçümde iki bağlantı örtülü görünmüştü; kaydırma düzeltmesi beklenince örtülme yok) |
| Erişilebilirlik ağacı | adlı modal pencere, adlı gruplar; arka plan öğeleri ağaçta yok |
| Dokunma hedefleri | araç çubuğu ve paneldeki denetimlerin tümü en az 44×44 px |
| Geri/ileri (panel kapalı) | sonuçlar doğru, odak filtre düğmesinde kalıyor |

## 3. Bulunan açıklar

### B1. Ekran 1024 px'i geçince sayfa kilitleniyor (yüksek)
Panel açıkken genişlik 1180 px'e çıkınca pencere `lg:hidden` ile **görünmez** oluyor, ama arka plan `inert` ve kaydırma kilidi sürüyor. Kaydırma ve tıklama çalışmıyor. Yalnız donanım klavyesindeki Escape kurtarıyor (odak `<body>`); dokunmatik kullanıcı sayfayı yenilemek zorunda. Gerçekçi durum: tabletin dikeyden yataya çevrilmesi. 915 px yatay telefonda sorun yok. Gerçek cihazda denenmedi.

### B2. Yüklenirken yeniden açılan panel (yüksek)
Veri isteği 2,5 sn geciktirildi:
- Uygulayıp paneli hemen yeniden açınca **eski** seçimler görünüyor.
- A mağazasını uygulayıp yüklenirken B'yi seçip uygulayınca adres yalnız **B** oluyor; A sessizce kayboluyor.
- Panel açıkken veri gelince form yeniden kuruluyor: yazılan değer (`12`) **siliniyor** ve odak modal içinde `<body>`'ye düşüyor. Sonraki Sekme kapat düğmesine gidiyor.
"Yüklenirken temizle" ise doğru sonuçlandı.

### B3. Geri tuşu paneli kapatmıyor (orta; ürün kararı)
- Aynı listedeki geçmişte geri: panel **açık kalıyor**, arkadaki sonuçlar değişiyor. Odak formun içindeyse `<body>`'ye düşüyor.
- Listeye başka sayfadan gelindiyse geri: yalnız panel kapanmak yerine sayfa tümden terk ediliyor.
Ölçülen Playwright `goBack`'tir; Android'in fiziksel/hareketle geri tuşu gerçek cihazda denenmeli.

### B4. Alanda Enter ile geçersiz fiyat (orta; ekran okuyucuyla doğrulanmalı)
Odak zaten hatalı alandayken Enter'a basınca hiçbir odak olayı oluşmuyor ve mesajın `role`/`aria-live` özelliği yok. Mesajın **duyurulmaması olası**. Düğmeyle uygulamada odak alana taşındığı için bu durum oluşmuyor.

### B5. Duyurulmayan durumlar (orta/düşük)
- Yükleme sırasında `aria-busy` veya duyuru yok; yalnız ızgara soluklaşıyor.
- Sonuç sayısı metni değişmezse (ör. `min=1` → `min=2`, ikisi de "7 من 7") hiçbir duyuru olmuyor.
- Panelden başka kategoriye geçince odak `<body>`'de; sayfa değişimi için duyuru yok (site geneli bir konu).

### B6. Adresteki geçersiz fiyat telefonda görünmüyor (düşük; ürün kararı)
`?min=abc` ile açılan sayfada panel açılana kadar hiçbir uyarı yok; düğme de bunu belirtmiyor.

## 4. Eksik testler
Mevcut: panelden Enter/uygula sonrası odak, geçersiz fiyatta açık kalma, Escape ile uygulamadan kapanma (odak denetlenmiyor), kategori bağlantısı boyutları, sekme döngüsünün birim testi.
Eksik: açılışta odak ve `inert`; X, dışarı dokunma ve Escape sonrası odak; taslağın atılması; tarayıcıda Sekme/Shift+Sekme döngüsü; geri/ileri panel açıkken; yavaş gezinme; ekran genişlemesi; sonuç duyurusu. Mevcut panel testleri `click()` kullanıyor, `tap()` değil.

## 5. Önerilen test senaryoları (mobil proje, `tap()`)
| No | Senaryo | Bugün |
|---|---|---|
| T1 | Açılış: odak kapatta, arka plan `inert`, kaydırma kilitli | geçmesi beklenir |
| T2–T4 | X / Escape / dışarı dokunma: odak filtre düğmesinde, `inert` kalkar | geçmesi beklenir |
| T5 | Seç, kapat, yeniden aç: taslak yok, adres aynı | geçmesi beklenir |
| T6 | Sekme ve Shift+Sekme pencere içinde döner | geçmesi beklenir |
| T7 | Uygula: odak düğmede, sayaç bir kez değişir | geçmesi beklenir |
| T8 | Yavaş gezinmede A sonra B: ikisi de uygulanır | **başarısız** (B2) |
| T9 | Veri gelirken panel açık: değer ve odak korunur | **başarısız** (B2) |
| T10 | Genişlik 1024 px'i geçer: panel kapanır, sayfa kullanılır | **başarısız** (B1) |
| T11 | Geri tuşu (seçilecek davranışa göre) | karara bağlı |
| T12 | Alanda Enter ile geçersiz değer: mesaj duyurulabilir işaretli | karara bağlı (B4) |

## 6. Negatif kontrol planı
- T1–T7 bugünkü davranışı korur; anlamlı olduklarını göstermek için **depo dışı kopyada** ilgili parça sökülür (`inert` uygulaması, odak dönüşü, Sekme tuzağı, `onClose`) ve ilgili testin başarısız olduğu gösterilir.
- T8–T10 düzeltmeden **önce** güncel kodda başarısız olmalı, sonra geçmeli.
- Her biri: başarısızlık 10 tekrar, düzeltme sonrası 100 tekrar; ardından `pnpm verify`. Masaüstünde etkilenen bileşenlerin mevcut testleri de koşulur.

## 7. Gerçek cihaz ve ekran okuyucu doğrulaması (yapılmadı)
Cihaz: en az bir Android (Chrome + TalkBack), bir iPhone (Safari + VoiceOver), bir tablet (döndürme).
- Panel açılınca başlık ve "pencere" bilgisi okunuyor mu; kaydırarak gezinti panel dışına çıkıyor mu.
- Kapanınca odak filtre düğmesine dönüyor mu.
- Sonuç sayısı uygulama sonrası duyuluyor mu (panel kapanışıyla çakışıyor mu).
- Geçersiz fiyat mesajı hem Enter hem düğmeyle duyuluyor mu.
- Android geri hareketi/tuşu; iOS kenardan geri kaydırma.
- Sanal klavye açıkken alt çubuk ve alan görünür mü; iOS'ta arka plan kaydırması gerçekten kilitli mi.
- Arapça metinlerin ana dili Arapça biri tarafından kontrolü.

## 8. Değişmesi gerekebilecek dosyalar (hiçbirine dokunulmadı)
| Dosya | Neden |
|---|---|
| `components/plp/FilterSheet.tsx`, `ListingView.tsx` | B1, B2, B3 |
| `components/plp/FilterPanel.tsx` | B2, B4 |
| `e2e/filter-sheet.spec.ts` (yeni) | T1–T12 |
| Arapça metin kaynağı | B5 için duyuru eklenirse |
| `playwright.config.ts` | yalnız Safari/Firefox projeleri istenirse (tarayıcı kurulumu da gerekir) |

`modal-focus.ts` kategori çekmecesiyle ortaktır; orada değişiklik önermiyorum.

## 9. İnsan kararı gereken konular
1. **B1:** genişlik 1024 px'e ulaşınca panel kapansın mı? Önerim: evet, odak sıralama menüsüne.
2. **B2:** yüklenirken panel nasıl davransın? (a) Panel **hedeflenen** seçimleri göstersin (önerim; seçim kaybolmaz, veri gelince form yeniden kurulmaz); (b) yükleme bitene kadar filtre düğmesi beklesin (daha basit, ama kullanıcıyı bekletir). İkisi de henüz denenmedi.
3. **B3:** geri tuşu (a) bugünkü gibi kalsın; (b) adres değişince panel kapansın (küçük değişiklik, ama ilk sayfadan geri yine sayfayı terk eder); (c) geri yalnız paneli kapatsın (açılışta geçmişe kayıt eklenir; geçmiş davranışı değişir, daha riskli). Önerim: önce (b), (c) gerçek cihaz denemesinden sonra.
4. **B4–B6:** şimdi düzeltilsin mi, yoksa ekran okuyucu denemesinden sonra mı? Önerim: sonra.
5. Gerçek cihaz ve ekran okuyucu denemesini kim, hangi cihazlarla yapacak?

## Sonraki aşama
Onayınıza göre Aşama 2 uygulaması. Aşama 3'e geçilmeyecek.
