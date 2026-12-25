# B6 Analiz Raporu: Adresten Gelen Geçersiz Fiyat

Tarih: 2026-12-25 (UTC 15:09–15:14 ölçümler). Yalnızca analiz; depoda hiçbir dosya değişmedi.

Etiketler: **DOĞRULANDI** (kod veya mevcut test destekliyor), **KOD İNCELEMESİ**, **TEST EDİLDİ** (bu görevde çalıştırıldı), **TEST EDİLMEDİ**, **BELİRSİZ**, **RİSK**, **ÖNERİ**.
Kısaltmalar: `FP` = `apps/web/app/components/plp/FilterPanel.tsx`, `LV` = `…/plp/ListingView.tsx`, `CQ` = `apps/web/app/category-query.ts`, `PFe` = `apps/web/e2e/price-filter.spec.ts`, `PFt` = `apps/web/test/price-filter.test.ts`, `FA` = `apps/web/e2e/filter-a11y.spec.ts`. "Telefon", 1024 pikselden dar bütün ekranlardır; tabletler de buna girer.

## 1. Yönetici özeti

Temel davranış sağlam. Geçersiz fiyat uygulanmaz, değer sayfaya yazılmaz, sayfa çökmez, alan `aria-invalid` ve bağlı bir hata metniyle işaretlenir. Bunların çoğunun kalıcı testi var.

| No | Bulgu | Önem | Durum |
|---|---|---|---|
| **S1** | Telefonda filtre paneli açılana kadar fiyatın uygulanmadığını gösteren hiçbir işaret yok. Ürünlerin tamamı normal bir liste gibi görünür. | Orta | TEST EDİLDİ |
| **S2** | Masaüstünde geçersiz adresteyken "Uygula"ya basan veya mağaza seçen kişi geri dönünce hata işareti **kayboluyor**. Adres hâlâ geçersiz; sayfa yenilenince işaret geri geliyor. Yeni bulgu. | Orta-düşük | TEST EDİLDİ |
| **S3** | Alan boşken hata metni "yalnızca rakamla tutar girin" diyor; neyin yanlış olduğu anlaşılmıyor. Orca örnek tutarı (210,000) alanın içindekiymiş gibi okuyor, ardından "geçersiz" diyor. | Düşük | TEST EDİLDİ |
| **S4** | Hata açılışta ve panel açılınca duyurulmuyor; ekran okuyucu ancak alana veya metnine gelince okuyor. Telefonda panel açılmadan okunacak bir şey de yok. | S1 ile aynı kök | TEST EDİLDİ (Orca) |

Uygulamanın ürettiği bağlantılar hiç geçersiz fiyat taşımaz (`CQ:9-17`). Sorun elle yazılmış, bozulmuş veya dışarıdan gelen adreslerde ve sayfa hazır olmadan gönderilen formda doğar. Bu yüzden önem derecesi yüksek değil.

**ÖNERİ:** Seçenek C'nin dar hâli. Telefonda ürünlerin üstünde kısa ve görünür bir not (S1, S4) ve masaüstündeki işaret kaybının düzeltilmesi (S2). Otomatik odak ve yeni canlı bölge yok; B4 davranışı aynı kalır.

## 2. Başlangıç çalışma ağacı

| Bilgi | Değer |
|---|---|
| Depo, branch | `/home/user`, `docs/v0.4.2-model-review` |
| HEAD | `810359eed70c47a1d4d75253f16f1a2aed7e7683` |
| Değişmiş (modified) | 15 dosya (`.gitignore` ve 14 `docs/*.md`) |
| Stage | 0 |
| İzlenmeyen (untracked) | 512 dosya; durum listesinde 17 satır |
| Durum listesi toplamı | 32 satır |
| Stash | 0 |

Kaynak ağacı, hata sayfaları paketinin kapanışında doğrulanan ağaçla birebir aynıydı (sha256 karşılaştırması).

**Yöntem.** Depodaki hazır derleme (14:55, doğrulanan koddan) 4391 portunda yalnızca okunarak çalıştırıldı. Deneme betikleri ve çıktıları depo dışında. Yeni derleme yapılmadı.

## 3. İncelenen mimari

| Dosya | B6 ile ilişkisi |
|---|---|
| `CQ` | `parsePriceInput` (37-43) tek okuma kuralı: rakamları ASCII'ye çevirir, virgül, boşluk ve `٬` işaretini atar, 1–12 rakam ister. `priceRange` (46-53) ters aralığı çevirir. `invalidPriceFields` (58-60) geçersiz alanları verir. `categorySearch` (9-17) adres üretir. |
| `app/demo/category-page.server.ts:50-60` | Sunucu `?min`/`?max` okur; geçersizi hata vermeden `null` yapar. |
| `app/routes/category.tsx:17-29`, `collection.tsx` | Loader sorguyu ayrıştırıp ürünleri verir. Geçersizlik bilgisi `loaderData` içinde **yoktur**. |
| `FP` | Geçersizliği tarayıcı adresinden kendisi hesaplar (76-84), işareti ve metni çizer (272-288, 346-387), "Uygula"yı yönetir (160-189). |
| `LV` | Liste, telefon düğmesi, ürünler. Geçersiz fiyattan **haberi yoktur**. `queryFromSearch` (23-36) geçersizi `null` sayar. |
| `FilterSheet.tsx:20` | Panel kapalıyken hiç çizilmez; bu yüzden telefonda işaret de yoktur. |
| `ActiveFilters.tsx`, `SortSelect.tsx` | Bağlantılarını temiz sorgudan kurar; geçersiz fiyat ilk sıralama veya etiket silmede adresten düşer. |
| `ListingRoute.tsx` | Başarısız istekte liste korunur (B5-5); B6'ya doğrudan etkisi yok. |
| `packages/i18n/src/catalogues/storefront.{ar,en,tr}.ts` | `priceInvalid`, `priceFrom`, `priceTo` üç dilde var. Etkin dil yalnızca Arapça (`locales.ts:14`). |

## 4. Fiyat parametrelerinin veri akışı

1. Adres → loader → `parseCategoryQuery` → `URLSearchParams.get` (ilk değer) → `parsePriceInput` → sayı veya `null`.
2. `priceRange` alt > üst ise yer değiştirir.
3. `page.query` → alanların başlangıç değeri (`FP:275-282`).
4. Ayrıca `FP:82-84` **ham adresi** okur ve geçersiz alanları bulur; işaret buradan gelir.
5. Form kaydı: `key = categorySearch(query) + "|min"/"|max"` (`FP:87`).

| Soru | Yanıt (DOĞRULANDI) |
|---|---|
| Parametre adları | `min`, `max`. Büyük/küçük harf ayrımı var; `?MIN=` yok sayılır. |
| Tür | Metin okunur, sayıya çevrilir. |
| Boş, yalnız boşluk, `?min`, parametre yok | Hepsi "sınır yok"; birbirinden ayrılmaz, hata sayılmaz. |
| Ondalık (`.` ve `٫`) | Geçersiz. |
| Negatif, `+`, `NaN`, `Infinity`, `1e6` | Geçersiz. |
| Büyük sayı | 12 haneye kadar geçerli, 13 ve üstü geçersiz. |
| Tekrar eden parametre | İlk değer geçerlidir (2026-12-17 kararınız). |
| Kodlama | Bir kez çözülür. Çift kodlama ve bozuk `%E0%A4` geçersiz sayılır; hata oluşmaz. |

## 5. Geçersiz değer senaryoları

Hepsi iki görünümde açıldı (25 adres × 2). **TEST EDİLDİ.** Temel liste 7 üründür.

- **İşaretli:** Alan boş; `aria-invalid`, bağlı metin, kırmızı çerçeve ve simge var. Masaüstünde hemen görünür, telefonda **yalnızca panel açılınca**.
- **Ekran okuyucu:** Hiçbir satırda açılış duyurusu yok. "Alanda okunur": Orca `?min=abc` ile alana gelince geçersizliği ve metni okudu; aynı yapıdaki öteki satırlar için bu KOD İNCELEMESİ'dir.

| Örnek | Mevcut davranış | Görsel sonuç | Form değeri | Doğrulama | Ekran okuyucu | Risk |
|---|---|---|---|---|---|---|
| `?min=abc` | Uygulanmaz | 7 ürün, işaretli | boş | geçersiz | Alanda okunur | S1, S3 |
| `?min=` / `%20` / `?min` | Sınır yok | 7 ürün, işaret yok | boş | geçerli | Hata yok | Yok |
| `?min=-5` | Uygulanmaz | 7 ürün, işaretli | boş | geçersiz | Alanda okunur | S1 |
| `?min=0` | Uygulanır | 7 ürün, "0'dan" etiketi | 0 | geçerli | Hata yok | Etkisiz filtre etiketi; önemsiz |
| `?min=2.5`, `٢٫٥` | Uygulanmaz | 7 ürün, işaretli | boş | geçersiz | Alanda okunur | S1 |
| 13 hane | Uygulanmaz | 7 ürün, işaretli | boş | geçersiz | Alanda okunur | Metin yanıltıcı: değer zaten yalnız rakam |
| 12 hane | Uygulanır | 0 ürün, boş sonuç kutusu | değer | geçerli | Hata yok | Yok |
| alt > üst | Çevrilir | 6 ürün, etiket | 100000 / 2500000 | geçerli | Hata yok | Adres eski sırada kalır; "Uygula" düzeltir |
| alt = üst | Uygulanır | 0 ürün | iki değer | geçerli | Hata yok | Yok |
| `1200000 ل.س` | Uygulanmaz | 7 ürün, işaretli | boş | geçersiz | Alanda okunur | S1; akla yatkın bir paylaşım biçimi |
| `NaN`, `1e6`, `max=Infinity` | Uygulanmaz | 7 ürün, işaretli | boş | geçersiz | Alanda okunur | S1 |
| `min=abc&min=1200000` | İlk değer geçersiz | 7 ürün, işaretli | boş | geçersiz | Alanda okunur | S1 |
| `min=1200000&min=abc` | İlk değer uygulanır | 3 ürün, etiket | 1200000 | geçerli | Hata yok | Yok |
| Tek parametre eksik | Eksik taraf sınırsız | sonuca göre | boş | geçerli | Hata yok | Yok |
| `min=1200000&max=abc` | Alt uygulanır, üst düşer | 3 ürün; `max` işaretli | 1200000 / boş | `max` geçersiz | Alanda okunur | **S1'in en yanıltıcı hâli:** telefonda "filtre (1)" görünür, üst sınırın düştüğü görünmez |
| `min=abc&max=-5` | İkisi de düşer | 7 ürün, ikisi işaretli | boş | ikisi geçersiz | Alanda okunur | S1 |
| `%E0%A4`, çift kodlama | Uygulanmaz | İşaretli | boş | geçersiz | Alanda okunur | Yok (çökmez) |

Çift kodlama bu görevde açılmadı; dayanağı `PFt:351`. Tarayıcı konsolunda hiçbir koşuda hata çıkmadı.

## 6. İlk sayfa yüklemesi (Akış A)

| Soru | Yanıt |
|---|---|
| Geçersiz değer görünür mü? | Hayır, bilerek: adresten gelen metin sayfaya yazılmaz (P0-20d güvenlik kuralı, `PFt:364`). Sayfa kaynağında da geçmediğini gördüm. |
| Hata mesajı var mı? | Masaüstünde sunucudan gelen sayfada var. Telefonda panel açılınca. |
| Duyurulur mu? | Hayır. `FA:231` B4 bölgesinin açılışta susmasını şart koşuyor. |
| Odak | Sayfa gövdesinde kalır; otomatik hareket yok. |

İlk açılışta `noindex` ve temiz kanonik adres vardır; arama motoru sorunu yok.

## 7. Masaüstü davranışı

- **Uygula veya Enter, alan boşken:** Boş alan "sınır yok" sayılır; istek gider, adres temizlenir, hata kalkar, odak yerinde kalır, ürün sayısı duyurulur. Hata tekrarlanmaz.
- **Geçersiz yazıp Enter:** İstek yok, adres aynı, değer korunur, odak alanda, B4 duyurusu her denemede bir kez.
- **Düzeltme:** Değer geçerli olunca işaret ve bağlantı hemen kalkar. Bir rakam yazıp silmek de kaldırır.
- **Sıralama, mağaza seçimi, etiket silme:** Geçersiz parametre adresten sessizce düşer.

### S2: geri dönünce kaybolan işaret (TEST EDİLDİ)

| Masaüstü akışı | Geri dönünce |
|---|---|
| `?min=abc` → düzelt, uygula → geri | Adres `?min=abc`, işaret **yok** |
| `?min=abc` → mağaza seç → geri | Adres `?min=abc`, işaret **yok** |
| `?min=abc` → sırala → geri | İşaret var |
| `?min=abc` → başka kategori → geri | İşaret var |
| İlk akış, sonra yenile | İşaret var |
| Aynı ilk akış, telefonda | Panel açılınca işaret var |

**Neden (kod ile ölçüm uyuşuyor):** `apply` (`FP:165`) "bu sorguda hata yok" bilgisini `key="|min"` ile saklar. Geri dönünce `key` yine `"|min"` olur ve eski kayıt geçerli sanılır (`FP:99`). Sıralama `apply` çağırmadığı için etkilenmez; telefonda panel yeniden kurulduğu için kayıt sıfırlanır. Duyuru metni için bu önlem zaten var (`FP:117-118`), hata kaydı için yok.

**Test boşluğu:** `PFe:240` geçmişi yalnızca geçerli değerle deniyor.

## 8. Telefon davranışı (Akış D)

| Soru | Yanıt (TEST EDİLDİ) |
|---|---|
| Panel açılmadan | İşaret, metin, sayı veya etiket yok (S1). |
| Panel açılınca | Alan işaretli; metin görünür bölgede. Odak "Kapat" düğmesinde. Fiyat alanına üç Tab. |
| Kapatıp açma | İşaret adresten yeniden hesaplanır, geri gelir. Yazılmış taslak bilerek atılır. |
| Uygula, alan boşken | Panel kapanır, adres temizlenir, odak filtre düğmesine döner, ürün sayısı duyurulur. |
| Panel kapanınca duyuru | Hata duyurusu panelle birlikte gider; adresten gelen hatada duyuru zaten yok. |
| Kaydırma | Konum 0'da kaldı. Kaydırılmış sayfada bu akış TEST EDİLMEDİ. |
| Sonuç yüklenirken açma | Panel, gidilen adrese göre işaretler (`FP:80-81`). KOD İNCELEMESİ. |

JavaScript yoksa telefonda panel açılmaz; masaüstünde form gönderilir ve alan işaretli ama **boş** döner (yazılan 12.5 kaybolur). Bu, değeri geri yazmama kuralının sonucudur.

## 9. Form doğrulaması

Form ve sunucu aynı işlevi kullanır; kurallar ayrışmıyor (`PFt` "form and URL read prices the same way"). Tek tutarsızlık S2'deki eski kayıttır.

## 10. Odak analizi

- Açılışta hareket yok. Boş alanda Enter ve Uygula sonrası odak korunuyor.
- Alanda geçersiz değer varken düğmeye basılınca odak ilk hatalı alana gider (`FA`, `PFe`).
- "Geri"den sonra masaüstünde odak gövdede kaldı. Bu, geçersiz fiyata özgü değil; mevcut geçmiş davranışı.
- Geçici odak taşıma önerilmiyor. İlk yüklemede odak almak, sayfayı okumaya başlayan kişiyi keser.

## 11. ARIA ve canlı bölgeler

| Kriter | Sonuç |
|---|---|
| Görünür hata, yalnız renk değil | Uygun: metin + simge + çerçeve. Alanın altında. |
| `aria-invalid`, `aria-describedby` | Uygun: işaret varken bağlantı var, kalkınca ikisi birlikte kalkıyor. |
| Kimlik çakışması | Yok: `side-` ve `sheet-` önekleri ayrı. |
| Metin yeterli mi? | Kısmen (S3): boş alanda ve 13 hanede yanıltıcı. |
| Adresten gelen hatanın duyurusu | Yok. B4 bölgesi yalnızca Enter için; boş alanda Enter hata üretmediği için devreye girmez. |
| RTL | İki görünümde ekran görüntüsünde doğru. |
| Çeviri | Üç dilde var. Yeni not için yeni bir anahtar gerekir (bölüm 17). |

B4 duyuru yaklaşımını değiştirmek **gerekmiyor**.

## 12. Ekran okuyucu analizi

Orca 46.1 + Chromium, konuşma kaydı üzerinden; ses dinlenmedi. Geniş (1271 px) ve dar (692 px) pencerede **birer koşu**. Dar pencere telefon değildir.

| Adım | Geniş | Dar |
|---|---|---|
| Açılış, sayfanın kendiliğinden okunması | Hata metni, kenar çubuğunda sırası gelince okundu | **Hata hiç okunmadı**; "7 ürün", "filtre" düğmesi, ürünler |
| Panel açma | – | "Filtre, Kapat"; hata yok |
| Tab ile alana gelme | "Den, 210,000, geçersiz, yalnızca rakamla tutar girin" | Aynı |
| Boş alanda Enter | "7 ürün"; hatanın kalktığı söylenmiyor | Panel kapandı; "7 ürün" iki kez kayda geçti |
| Geçersiz yazıp Enter (B4) | **Geçersiz koşu** (aşağıda) | Hata bir kez |

- Geniş pencerede son adım sayılmaz: Orca gezinme kipindeydi ve betiğimin yazdığı "x" harfini "sonraki onay kutusu" kısayolu saydı. Uygulama hatası değil; bu adım B4'e aittir ve B4'te daha önce ölçülmüştü.
- "7 ürün"ün iki kez kayda geçmesi tek koşuda görüldü; nedeni BELİRSİZ, B5 duyurusuna ait.

NVDA, JAWS, VoiceOver, TalkBack ve gerçek telefon: **TEST EDİLMEDİ** (bu ortamda yok).

## 13. Mevcut test kapsamı

Testler okundu. Yeniden çalıştırılmadı: aynı kodda bugün 14:52'de geçtiler ve tekrar çalıştırmak depoda derleme çıktısı üretir.

| Konu | Sınıf | Dayanak |
|---|---|---|
| Geçersiz alt / üst sınır, adresten | Var ve yeterli | `PFt:304`, `PFe:304` |
| Biri geçerli, biri geçersiz | Var ve yeterli (sunucu çıktısı) | `PFt:331` |
| Alt > üst | Var ve yeterli | `PFe:116`, `PFt` |
| Tekrar eden parametre, kodlama, uzun değer | Var ve yeterli | `PFt:343-357` |
| Değerin geri yazılmaması | Var ve yeterli | `PFt:364`, `ssr-xss.test.tsx:173` |
| `aria-invalid`, `aria-describedby` | Var ve yeterli | `PFe`, `PFt` |
| Tekrarlanan duyuru (yazılan hata) | Var ve yeterli (DOM düzeyi) | `FA` |
| Açılışta sessizlik | Var, yalnızca B4 bölgesi için | `FA:231` |
| Telefon paneli | Test var ancak yetersiz | Paneli açıp bakıyor; panel **kapalıyken** işaret olmadığını denemiyor |
| Geri/ileri, adres-alan uyumu | Test var ancak yetersiz | `PFe:240` yalnızca geçerli değer |
| Ekran okuyucu | Gerçek ekran okuyucu testi gerekiyor | Kalıcı test yok |

## 14. Test boşlukları

1. Geçersiz adrese "geri" ile dönüş (S2).
2. Telefonda panel kapalıyken geçersiz fiyatın belli olması (S1).
3. Adresten gelen hatada boş alanla Uygula ve Enter; adresin ve odağın durumu.
4. Panel kapanıp açılınca adresten gelen işaretin geri gelmesi.
5. Geçersiz adresten sıralama, mağaza seçimi veya etiket silme.

## 15. B4, B5 ve Hata Sayfaları ile etkileşim

| Alan | İlişki |
|---|---|
| B4-A1…A4 | Açık kalır. S2 düzeltmesi aynı dosyadadır, ama duyuru satırlarına (104-118, 302-311) dokunmaz. |
| B5 sayı ve yükleme duyurusu | Adres temizlenince sayı duyurulur; değişiklik gerekmez. |
| B5 Paket 2 sınırı | İlişkisiz. |
| B5-5 | İstek başarısızken de işaret adresten hesaplanır. KOD İNCELEMESİ, denenmedi. |
| Hata Sayfaları | İlişkisiz: geçersiz fiyat hata sayfası açmaz. |

**Komşu bulgu (kapsam dışı, N1) — TEST EDİLDİ:** Masaüstünde filtresiz bir kategoride `abc` yazıp Enter'a basan kişi kenar çubuğundan başka kategoriye geçince `abc` ve hatası yeni kategoride kalıyor. Neden: `key` kategori yolunu içermiyor. Adresle ilgisi yok; ayrı karar gerekir. `PFe:320` bunu yakalamıyor, çünkü `?min=abc` ile başlıyor.

## 16. Çözüm seçenekleri

- **A. Mevcut doğrulamayı genişletme:** S2 düzeltilir, telefonda filtre düğmesine hata işareti eklenir.
  - Artı: en küçük değişiklik.
  - Eksi: düğmedeki işaret neyin yanlış olduğunu söylemez; ekran okuyucu için ayrıca metin gerekir.
- **B. Adresi temizleme (yönlendirme):** `?min=abc` → temiz adres.
  - Artı: S1, S2 ve S3 birlikte ortadan kalkar.
  - Eksi: fiyatın düştüğü kimseye söylenmez. O3'teki "sessizce geçilmez" davranışını ve ona bağlı testleri geri alır; fazladan bir gidiş-dönüş ekler.
- **C. Adres hatasını ayrı durum olarak gösterme (önerilen, dar hâli):** Listenin üstünde, yalnızca telefonda, adresten hesaplanan kısa bir not; ayrıca S2 düzeltmesi.
  - Artı: nedeni açıkça söyler, okuma sırasındadır, odak ve canlı bölge gerektirmez.
  - Eksi: yeni bir metin ve onayınız gerekir; telefonda bir satır yer kaplar.
- **D. Hiçbir şey yapmama:** S1 ve S2 bilinen sınır olarak kaydedilir. Nadir görüldükleri için savunulabilir.

| Kriter | A | B | C (dar) | D |
|---|---|---|---|---|
| Teknik kapsam | 2 bileşen | 2 rota, loader | 2 bileşen, 3 çeviri dosyası | 0 |
| Değişiklik riski | Düşük | Orta | Düşük | Yok |
| Odak riski | Yok | Düşük | Yok | Yok |
| Ekran okuyucu | Kısmi | Sessiz kayıp | Not sırası gelince okunur | S4 sürer |
| Telefon | Belirsiz işaret | Sessiz kayıp | Açık metin | S1 sürer |
| Adres-form uyumu | S2 düzelir | Tam | S2 düzelir | S2 sürer |
| Geriye uyumluluk | Tam | Kabul edilmiş davranış değişir | Tam | Tam |
| Test maliyeti | Düşük | Orta; mevcut testler değişir | Düşük | Yok |
| Bakım | Düşük | Orta | Düşük | Yok |

## 17. Önerilen çözüm (uygulanmadı, denenmedi)

1. **S2, `FP`:** Sorgu değişince eski hata kaydı bırakılır; duyuru metni için satır 118'deki kuralın aynısı. Tahminen bir-iki satır.
2. **S1 ve S4, `LV`:** Adreste geçersiz fiyat varsa araç çubuğunun altında, `lg` altında görünen durağan bir not. Mevcut `invalidPriceFields` ve `FilterNote` kullanılır. Geçersiz değer notta **yazılmaz**. Canlı bölge değildir: ilk yüklemede güvenilir okunmaz, geri dönüşte de sayı duyurusuyla yarışır.
3. **S3:** Alan altındaki metin aynen kalsın. B4 aynı metni okuyor; değiştirmek B4'ün kabul edilmiş davranışını değiştirir.

Not için metin önerisi (Arapça onayınıza bağlı):

| Dil | Metin |
|---|---|
| Arapça | لم يُطبَّق السعر الموجود في الرابط لأنه غير صالح. |
| Türkçe | Bağlantıdaki fiyat geçersiz olduğu için uygulanmadı. |
| İngilizce | The price in the link is not valid, so it was not applied. |

Masaüstünde not gösterilmez, çünkü hata kenar çubuğunda zaten görünür ve ürünlerden önce okunur.

## 18. Dosya kapsamı (öneridir, uygulama izni değildir)

**Öneri kabul edilirse kesin gerekenler**

| Dosya | Değişiklik | Yapılmazsa |
|---|---|---|
| `FP` | Eski hata kaydını bırakma | S2 sürer |
| `LV` | Telefon notu | S1 ve S4 sürer |
| `storefront.ar.ts`, `.en.ts`, `.tr.ts` | Bir yeni anahtar (üç dilde aynı anahtar şart) | Not eklenemez |
| `apps/web/e2e/price-url.spec.ts` (yeni) | Bölüm 14'teki senaryolar | Gerileme yakalanmaz |

**Muhtemel:** `PFt` içine notun sunucu çıktısı ve değerin geri yazılmaması için bir test. Yeni dosyada da yapılabilir.
**Gerekmeyen:** `CQ`, sunucu ayrıştırması, rotalar, `FilterSheet`, `SortSelect`, `ActiveFilters`, CSS, `format-baseline.json` (bu dosyalar listede yok).

## 19. Uygulama test planı

| Grup | Testler (iki görünüm) |
|---|---|
| A. Adres | Geçerli (not yok); geçersiz alt; geçersiz üst; ikisi; biri geçerli; alt > üst (not yok); boş (not yok); 13 hane |
| B. Form | Boş alanla Uygula ve Enter; geçersiz yazıp iki kez Enter; düzeltme; işaret ve notun kalkması |
| C. Odak | Açılışta gövdede; panel açılınca Kapat; Uygula sonrası; panel kapanıp açılınca |
| D. Ekran okuyucu (Orca) | Dar pencerede notun okuma sırasında **bir kez** okunması; alana gelme; boş ve geçersiz Enter; düzeltmeden sonra eski metnin okunmaması; panel açıkken |
| E. Geçmiş | S2'nin iki akışı, geri, ileri, yenileme, aynı adrese yeniden giriş |
| F. Gerileme | `price-filter`, `filter-a11y`, `filter-results-a11y`, `filter-error`, `filter-sheet`, `filter-focus`, `filter-sort-pending`, `error-pages`; `ssr-xss`; çeviri testleri |

**Negatif kontroller (kopyada):**
- S2 düzeltmesi çıkarılınca geçmiş testleri düşmeli.
- Not çıkarılınca telefon testi düşmeli.
- Notun koşulu "her zaman" yapılınca geçerli adres testi düşmeli.
- Notta ham değer yazılınca geri yazmama testi düşmeli.

Sıra: önce yeni testler, sonra F grubu, sonunda bir kez `pnpm verify`.

## 20. Gerileme riskleri

| Risk | Önlem |
|---|---|
| Kaydı bırakma, yazılmış geçersiz değerin hatasını da silebilir | Yalnızca `key` değişince; `PFe` ve `FA` bunu kapsıyor |
| Mağaza taslağı uyarısı (`storesPending`) aynı kayıtta | `PFe:193` ve `PFe:366` aynen geçmeli |
| Not ile paneldeki metnin iki kez okunması | Panel açıkken arkadaki sayfa kapalı (`inert`); Orca ile denenir |
| Notun ürün listesini aşağı itmesi | Sunucu çıktısında geldiği için sonradan kayma olmaz; yalnızca geçersiz adreste |

## 21. Açık sorular ve belirsizlikler

- Gerçek kullanıcıların geçersiz adrese ne sıklıkta geldiği bilinmiyor; veri yok.
- NVDA, JAWS, VoiceOver, TalkBack, gerçek telefon, Firefox ve Safari denenmedi.
- Önerilen düzeltme denenmedi; satır tahmini koddan.
- Kaydırılmış sayfada panel ve geçersiz adres, istek başarısızken geçersiz adres: denenmedi.

**B6 dışındaki açık riskler (değişmedi):** B4-A1…A4, B5 Paket 2 sınırı, PB-R6, `main` üzerindeki kalıcı `tabindex`, Hata Sayfaları raporundaki sınırlar.

## 22. Sonuç ve beklenen kararlar

B6'nın çekirdeği güvenli çalışıyor. Eksik olan, telefonda kullanıcıya söylenmesi ve masaüstünde geri dönünce işaretin korunması.

1. **Kapsam:** Önerilen C (dar), yalnızca S2 düzeltmesi veya D (hiçbiri)?
2. **`FilterPanel.tsx` izni:** S2 bu dosyada. B4 kodunun satırlarına dokunulmaz, ama aynı dosya olduğu için açık izin gerekir.
3. **Arapça metin:** Bölüm 17'deki cümle uygun mu?
4. **N1:** Yazılmış hatanın başka kategoriye taşınması bu pakete mi girsin, ayrı mı kalsın? Önerim ayrı kalması.

### Değişiklik kontrolü

| Kontrol | Sonuç |
|---|---|
| Durum listesi, izlenmeyen dosya listesi | Başlangıçla aynı |
| HEAD, stage, stash | Aynı; 0; 0 |
| 976 dosyanın sha256 karşılaştırması (`build` dahil; `node_modules`, `.git` ve `.react-router` hariç) | Fark yok |
| `/home/user/mystore` | Dokunulmadı: dosya listesi, boyut ve zamanlar aynı |
| Kod, test, yapılandırma, çeviri | 0 değişiklik |
| Commit, push, merge, deploy | 0 |

Uygulama başlamadı.
