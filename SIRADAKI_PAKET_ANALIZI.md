# Açık işler ve sıradaki paket önerisi: hata sayfaları

Tarih: 2026-12-25. Yalnızca analiz. Depoda hiçbir dosya değişmedi; taslak, sonradan silinen bir kopyada denendi.

## 1. Sonuç

**Önerim: sıradaki paket "hata sayfaları" olsun.** Bağlantı bir sayfa geçişinde koptuğunda ürün, kategori, mağaza, ana sayfa ve sepette aynı şey oluyor: site düzeni tamamen kalkıyor ve yeniden deneme yolu kalmıyor. Bu, açık bulgular içinde en çok sayfayı etkileyen. Risk kaydındaki R-06 da bağlantı kesintilerinin olasılığını yüksek sayıyor.

Taslakta site başlığı ve menü yerinde kaldı, yeniden deneme çalıştı ve ek istek gerekmedi.

## 2. Açık işler

| İş | Etki | Öneri |
|---|---|---|
| **Kök hata sayfası** ve tek satırlık hata ekranları | Bütün sayfalar; kullanıcı çıkmaza giriyor | **1. sıra** (bu rapor) |
| **Paket 2 sınırı:** kaldırılan filtre geri geliyor | Masaüstü; yalnızca yanıt gelmeden yeni filtre uygulanırsa | 2. sıra |
| **B6:** adresteki geçersiz fiyat telefonda görünmüyor | Telefon; yalnızca elle yazılmış veya bozuk bağlantı | 3. sıra |
| Telefonda filtre paneli açıkken gelen duyurular duyulmuyor | Telefon, ekran okuyucu | 2 veya 3 ile birlikte incelenebilir |
| **B4-A1…A4**, diğer ekran okuyucular, gerçek cihaz | Bilinmiyor | Gerçek cihaz ve deneyen bir kişi gerekiyor |
| `main` üzerinde kalıcı `tabindex="-1"` | Düşük | Ayrı karar |
| **PB-R3…R6** | API günlük ve veritabanı davranışı | Kısmen kapalı; ayrı aşama |

**Kod dışında bir risk:** Bütün bu çalışma commit edilmedi ve deponun uzak kopyası yok. Bu bulut ortamı geçici; kapanırsa commit edilmemiş iş kaybolabilir. Yedek veya commit kararı sizin; ben bir şey yapmadım.

## 3. Bugünkü davranış

Sayfa geçişinde bağlantı koptuğunda (5 sayfa türü × 2 görünüm, 10/10 aynı):

- Kök hata sayfası çıkıyor: yalnızca "حدث خطأ" ve ana sayfa bağlantısı.
- Site başlığı, menü ve alt bilgi yok; sayfa başlığı boş.
- Odak `<body>`'de, duyuru bölgesi yok, yeniden deneme yok.

Diğer hata ekranları:

| Durum | Bugün |
|---|---|
| İlk açılışta sunucu hatası | site başlığı + tek satır; başlık yanlışlıkla "Sayfa bulunamadı"; yeniden deneme yok |
| Aramada başarısız istek | aynı |
| Kategori geçişinde yalnızca liste isteği düşerse | tek satır, yeniden deneme yok |

**Kök neden:** Her sayfa geçişi site düzeninin verisini de istiyor. İstek düşünce hata en üste, kök sayfaya yazılıyor. Düzen rotasının kendi hata ekranı yok. Menü verisinin her geçişte istenmesi sizin 2026-12-10 kararınız; **öneri bu kararı değiştirmiyor**.

## 4. Seçenekler

| | A — Yalnızca kök sayfaya düğme | B — Menü isteğini tarayıcıda yakalama | **C — Düzene kendi hata ekranı (öneri)** |
|---|---|---|---|
| Site başlığı ve menü | kalkıyor | kalıyor | **kalıyor** |
| Yeniden deneme | çalışıyor | çalışıyor | **çalışıyor** |
| Ürün sayfasına geçişte istek | 1 | 2 | **1** |

C'de hata anında son bilinen menü gösteriliyor. Yeniden deneme başarılı olunca menü verisi yine sunucudan geliyor.

## 5. Taslağın ölçülen davranışı (C)

Telefon ve masaüstünde aynı; bağlantı kopması ve 500 yanıtı ayrı ayrı denendi:

- Ürüne geçiş başarısız: site düzeni kalıyor, sayfa başlığı "حدث خطأ", odak hata başlığında.
- Yeniden deneme yine başarısız: odak düğmede kalıyor, geçmişe kayıt eklenmiyor.
- Yeniden deneme başarılı: ürün açılıyor, geri tuşu listeye dönüyor.
- İlk açılış hatasında da düğme çıkıyor ve çalışıyor.
- Denenen 8 adresin durum kodu (200, 302, 404) orijinalle aynı.

**Mevcut testler taslakta:** 278 tarayıcı ve 615 birim testinin hepsi geçti. İlk koşuda 22 tarayıcı testi ve bir birim test dosyası düştü. Nedeni kopyada `.gitignore` ve `eslint` ayar dosyasının olmamasıydı: orijinal kod da `.gitignore` olmadan aynı şekilde düştü. Dosyalar eklenince düşenler yeniden çalıştırıldı ve geçti.

**Taslağın eksikleri (uygulamada tamamlanacak):**

1. Yeniden deneme başarılı olunca odak `<body>`'ye düşüyor; içeriğin başına taşınmalı.
2. Altı rotada ilk açılış hatasının sayfa başlığı hâlâ "Sayfa bulunamadı".
3. `/xx` gibi bilinmeyen dil adresinde başlık "hata" diyor, "bulunamadı" demeli.
4. Orca ile henüz denenmedi.

## 6. Kapsam ve dosyalar

**Kapsamda:** kök hata sayfası, site düzeninin hata ekranı, altı rotanın tek satırlık hata ekranı, listenin "hiç yüklenmedi" durumu.

**Kapsam dışı:** B4, B6, Paket 2 sınırı, B5-5 hata kutusu, çevrimdışı bandı, otomatik yeniden deneme, `requestId`, sepetin kendi hata kutusu.

| Dosya | Değişiklik |
|---|---|
| `app/components/ErrorView.tsx` (yeni) | Ortak hata ekranı: başlık, düğme, duyuru, odak |
| `app/components/FullPageError.tsx` (yeni) | Düzen gösterilemediğinde tam sayfa |
| `app/root.tsx` | Tam sayfayı kullanma, sayfa başlığı; kök veriyi geçişlerde yeniden istememe |
| `app/routes/locale-layout.tsx` | Son menüyle hata ekranı; biçim listesinde |
| `app/routes/category.tsx`, `collection.tsx`, `product.tsx`, `search.tsx`, `store.tsx`, `help-cash-on-delivery.tsx` | Tek satır yerine ortak ekran, doğru sayfa başlığı; `store.tsx` biçim listesinde |
| `app/components/plp/ListingRoute.tsx` | Aynı ekran |
| `format-baseline.json` | İki rota biçimlenir, iki satır silinir (35 → 33) |
| `e2e/error-pages.spec.ts` (yeni) | Kalıcı testler |

Çeviri ve bağımlılık değişmiyor; metinler zaten var. Mevcut testlerin hiçbirinin değişmesi gerekmedi. `HATA_SAYFALARI_TASLAK.diff` bir prototiptir; yukarıdaki dört eksiği taşır, test ve biçim listesi içermez.

## 7. Test planı

**Yeni testler (telefon ve masaüstü)**

1. Beş sayfa türüne geçiş, bağlantı kopması ve 500: düzen kalır, başlık doğru, düğme görünür.
2. Yeniden deneme: başarılı, iki kez başarısız, geçmişe kayıt yok, geri tuşu doğru.
3. Hatadayken menüden başka sayfaya gitme çalışır.
4. Odak: hatada başlıkta, tekrar başarısızda düğmede, başarıda içerikte.
5. Tekrarlanan hata her seferinde bir kez duyurulur.
6. İlk açılış hatası: 500 kodu, doğru başlık, çalışan düğme. Bunun için sunucunun hata vermesi gerekir; ürün koduna test kapısı eklemeyeceğim, yalnızca kopyada denenecek.
7. 404 sayfaları ve durum kodları değişmez; bilinmeyen dil 404 kalır.
8. Menü verisi her sayfa geçişinde yine istenir (2026-12-10 kararı).

**Negatif kontroller (birer kez):** düzen hata ekranı yok; 404 de hata sayılıyor; düğme geçmişe kayıt ekliyor; odak taşınmıyor; tekrar aynı metin; yanlış sayfa başlığı; menü verisi yeniden istenmiyor.

**Sıra**

1. Yeni testler orijinal kodda.
2. Yeni testler ve B5-5, açılış, odak testleri düzeltilmiş kodda.
3. Negatif kontroller; her birinden önce bütün uygulama klasörü geri yüklenir.
4. Yeni dosya 10 tekrar (yeniden deneme ve geçiş yarışabilir).
5. Orca, 2 hızlı + 2 yavaş koşu.
6. `pnpm verify`, sonda bir kez.

## 8. Etkileşimler ve riskler

- **B5-5:** Liste hata kutusu değişmez. B5-5'te kapsam dışı kalan üç hata durumu bu pakette kapanır; filtre paneli açıkken gelen hata açık kalır.
- **B4-A3:** Tekrarlanan duyuru aynı "görünmeyen boşluk" yöntemini kullanır; Orca dışındaki etkisi bilinmiyor.
- **Eski menü:** Hata ekranındaki menü son yüklenen hâlidir; o arada kapanan bir kategori kısa süre görünebilir.
- **Arama motoru ayarı:** Kök veri yalnızca tam sayfa açılışında gelir. Sunucuda bu ayar değişirse açık sekme bunu yenilenince görür; arama motorlarının aldığı HTML etkilenmez.
- **Site hiç yüklenmemişse** tarayıcının kendi bağlantı hatası çıkar; bu paket onu değiştiremez.

## 9. Kararlarınız

1. **Sıradaki paket hata sayfaları olsun mu?** Önerim: evet, C seçeneğiyle.
2. **Altı rotanın tek satırlık ekranı da dahil olsun mu?** Önerim: evet. Dışarıda kalırsa ilk açılış ve arama hatalarında düğme olmaz.
3. **Commit edilmemiş iş için yedek veya commit isteniyor mu?** Pakete bağlı değil; ayrı karar.

## 10. Depo durumu

HEAD `810359e`, `git status` 32 satır, stage 0, stash 0; dosya hash'leri B5-5 kapanışıyla aynı. Risk kayıtlarına dokunulmadı; commit, push, merge ve deploy yapılmadı.
