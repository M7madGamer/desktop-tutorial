# B5-5 — Başarısız istek: analiz raporu

Tarih: 2026-12-25. Yalnızca analiz. Depoda hiçbir dosya değişmedi; taslak, sonradan silinen bir kopyada denendi.

## 1. Sonuç

- **Kök neden iki katmanlı.** Filtre isteği, gerekmediği hâlde sitenin kök verisini de taşıyor; istek düşünce hata kök sayfaya yazılıyor ve **bütün site düzeni** kalkıyor. Bu düzelse bile kategori rotasının hata ekranı düz bir paragraf: filtre, yeniden deneme, odak ve duyuru yok.
- **Filtre ve sıralama korunabilir.** Seçimler hata sonrasında adreste zaten duruyor; yalnızca ekrandan kalkıyor.
- **Önerim (seçenek A):** Liste düzeni ve filtreler ekranda kalsın, ürünlerin yerine hata kutusu ve "أعد المحاولة" (yeniden dene) düğmesi gelsin. Taslağı çalışıyor; gerekli metinler çeviri dosyalarında zaten var.
- **Bir bedeli var:** başka kategoriye geçişte tarayıcı 1 yerine 2 istek gönderiyor ve Paket 1'in bir testinde sayı güncellenmeli.

**Önceki rapora düzeltme:** B5 analizimde, görünen ekranın kategori rotasının hata sınırı olduğunu yazmıştım. Ağ hatasında bu yanlış; görünen ekran kök hata sayfası. Kategori rotasının ekranı yalnızca sunucu kendi hatasını düzgün bildirdiğinde çıkıyor.

## 2. Kök neden

1. `root.tsx` sitenin arama motoru ayarını yükler ve her adres değişiminde yeniden ister. `locale-layout.tsx` aynı sayfadaki filtre değişiminde yenilemeyi kapatmıştır; `root.tsx` kapatmamıştır.
2. React Router, kök ve kategori verisini tek istekte birleştirir. İstek düşünce hata ikisine de yazılır ve en üstteki hata sınırı (kök) gösterilir.
3. Kategori ve koleksiyon rotalarının kendi hata ekranı tek satır "حدث خطأ" metnidir.
4. `DESIGN_SYSTEM.md` §3 her veri görünümünde yeniden deneme düğmesi istiyor; bu görünümde yok.

Doğrulama: yalnızca 1. madde düzeltildiğinde site başlığı kaldı, ama filtreler ve düğme yine yoktu (iki görünüm).

## 3. Bugünkü davranış (gerçek derleme)

| Hata türü | Görünen | Site başlığı | Sayfa başlığı |
|---|---|---|---|
| Bağlantı kopması, 500, 502, 503, araya giren giriş sayfası | kök hata sayfası | **yok** | boş |
| Sunucu kendi hatasını bildiriyor | kategori hata satırı | var | "Sayfa bulunamadı" (yanlış) |
| İlk açılışta sunucu hatası | kategori hata satırı | var | "Sayfa bulunamadı" (yanlış) |

İlk satırdaki beş hata türü telefonda ve masaüstünde aynı sonucu verdi (10/10).

- **Seçimler:** Adres yeni filtreleri taşıyor. Geri, sonra ileri gidince liste filtreyle geri geliyor (10/10).
- **Odak:** `<body>`'ye düşüyor.
- **Orca:** "حدث خطأ" hiç okunmuyor (2/2 koşu); yalnızca pencere adresi ve "document web" okunuyor.
- **Kök sayfadaki tek çıkış** ana sayfa bağlantısı.

## 4. Mevcut yeniden deneme örneği

Tasarım belgesindeki ortak `ErrorState` bileşeni henüz yok. Tek örnek sepette: `role="alert"` kutusu, "أعد المحاولة" düğmesi, sayfa yerinde kalıyor. Belge ayrıca destek için `requestId` istiyor; bağlantı hatasında böyle bir numara olmadığı için taslakta yok.

## 5. Seçenekler

| | A — Liste yerinde kalır (öneri) | B — Küçük hata ekranı |
|---|---|---|
| Site başlığı | kalır | kalır |
| Filtre ve sıralama ekranda | **kalır, değiştirilebilir** | kalkar, yalnızca adreste |
| Yeniden deneme | var | eklenebilir |
| Odak | yerinde kalır | elle taşınmalı |
| Duyuru | mevcut sayaç bölgesi kullanılır | yeni bölge gerekir |
| Başka kategoriye geçiş | 2 istek | 1 istek |
| Kaynak dosya | 5 | 3 |

B, isteğinizin 2. maddesini (seçimlerin ekrandan kaybolması) çözmüyor; bu yüzden A'yı öneriyorum. B'nin yalnızca kök düzeltmesi denendi, düğmeli hâli denenmedi.

**A'da eski ürünler neden gösterilmiyor:** Eski ürünler yeni filtreye uymaz. Örneğin "en az 300.000" yazarken 210.000'lik ürün görünürdü.

## 6. Taslağın ölçülen davranışı

| Durum | Telefon | Masaüstü |
|---|---|---|
| Filtre başarısız (5 hata türü ve sunucu hatası) | filtre, sıralama, etiket kalır | aynı |
| Odak, hata sonrası | filtre düğmesi | fiyat alanı |
| Yeniden deneme yine başarısız | odak düğmede kalır | aynı |
| Yeniden deneme başarılı | ürünler gelir, odak filtre düğmesine | odak sıralama menüsüne |
| Hatadayken filtre veya sıralama değiştirme | çalışır | çalışır |
| Yeniden denemede geçmiş kaydı | eklenmez | eklenmez |
| Koleksiyon sayfası | çalışır | çalışır |

**Orca (masaüstü, 2 hızlı + 2 yavaş koşu)**

- Her hata bir kez okunuyor; art arda aynı hata da okunuyor (4/4).
- Yavaş istekte önce "yükleniyor", sonra hata okunuyor.
- Başarılı denemeden sonra yeni ürün sayısı okunuyor.
- Sayfa baştan okununca hata, ürün sayısının yerinde bir kez geçiyor. Aynı metin ayrıca hata kutusunda da var; kutuya gelen kişi orada bir kez daha duyar.

**Taslakla mevcut testler (UTC)**

| Aşama | Saat | Süre | Sonuç |
|---|---|---|---|
| Web birim testleri | 10:16:04–10:16:16 | 12 sn | 615/615 geçti |
| Filtre ve açılış testleri (6 dosya) | 10:16:16–10:17:53 | 1 dk 37 sn | 163 geçti, 25 atlandı, **2 başarısız** |

Başarısız olan, Paket 1'deki "yüklenirken başka kategoriye geçince eski sayı duyurulmaz" testi (iki görünüm). Test toplam 2 istek bekliyor; taslakta 3 istek gidiyor. Yalnızca bu sayı 3 yapılınca test geçti (2/2); duyuru davranışı aynı. `pnpm verify`'ı taslakta çalıştırmadım; o, uygulama sonuna ait.

## 7. Değişmesi gereken dosyalar (A)

| Dosya | Değişiklik |
|---|---|
| `app/root.tsx` | Aynı sayfadaki filtre değişiminde kök veriyi yeniden istememe |
| `app/routes/category.tsx`, `app/routes/collection.tsx` | Tarayıcıda başarısız isteği sayfaya bildirme; hata için doğru sayfa başlığı |
| `app/components/plp/ListingRoute.tsx` (yeni) | İki rotanın ortak hata mantığı |
| `app/components/plp/ListingView.tsx` | Hata kutusu, düğme, duyuru, odak |
| `format-baseline.json` | İki rota dosyası biçimsiz listede; Paket 2'deki kural gereği biçimlenir, iki satır silinir |
| `e2e/filter-results-a11y.spec.ts` | Tek satır: beklenen istek sayısı 2 → 3 |
| `e2e/filter-error.spec.ts` (yeni) | Kalıcı testler |

Çeviri, bağımlılık ve `FilterPanel.tsx` değişmiyor (Karar 2 hariç). `root.tsx` değişikliği arama ve ürün sayfalarını da etkiler: orada da aynı sayfa içindeki isteklerde kök veri istenmez. `B5_5_TASLAK.diff` beş uygulama dosyasını içerir; test, biçim düzeni ve biçim listesi dahil değildir.

## 8. Test, negatif kontrol ve doğrulama planı

**Testler (telefon ve masaüstü)**

1. Bağlantı kopması ve 500: düzen, filtre, sıralama ve etiketler kalır; eski ürün görünmez.
2. Sunucunun kendi hatası aynı sonucu verir.
3. Yeniden deneme: doğru adres istenir, ürünler sıfırdan açılan sayfayla aynıdır, geçmiş kaydı eklenmez.
4. Yeniden deneme iki kez başarısız: her biri bir kez duyurulur, art arda metinler farklıdır, odak düğmede kalır.
5. Başarıdan sonra odak görünür bir denetimdedir.
6. Hatadayken filtre, sıralama ve etiket değişimi; önceki seçimler korunur.
7. Yavaş hata: önce yükleme, sonra hata duyurulur.
8. Geri/ileri; koleksiyon sayfası; olmayan kategori yine "bulunamadı" verir.

**Negatif kontroller (birer kez):** kök yenileme geri açık; hata yakalama kapalı; "bulunamadı" da hata sayılıyor; eski ürünler gösteriliyor; filtreler eski sorgudan; hata duyurulmuyor; tekrar aynı metin; düğme geçmiş kaydı ekliyor; başarıdan sonra odak kayboluyor; kutu yüklenirken soluklaşmıyor.

**Sıra**

1. Yeni testler orijinal kodda (beklenen başarısızlık).
2. Yeni testler ve 6 ilgili test dosyası, düzeltilmiş kodda.
3. Negatif kontroller, birer kez.
4. Yeni dosya 10 tekrar; gerekçe: hata ve yeni seçim yarışabilir.
5. Orca: 2 hızlı, 2 yavaş koşu.
6. Tam `pnpm verify`, sonda bir kez.

Her aşama saat, süre ve sayıyla raporlanır.

## 9. Etkileşimler ve riskler

- **B4-A1, A2:** B4 kodu değişmez. Geçersiz fiyat girilince istek gitmediği için iki hata aynı anda oluşmaz.
- **B4-A3:** Taslak aynı "görünmeyen boşluk" yöntemini kullanır; Orca dışındaki etkisi burada da bilinmiyor.
- **B4-A4:** NVDA, JAWS, VoiceOver, TalkBack ve gerçek cihaz burada da denenmedi.
- **B6:** Adreste geçersiz fiyat varken istek düşerse telefonda bu fiyatın mesajı yine panel açılana kadar görünmez. Taslak B6'yı çözmez; koddan beklentim kötüleştirmediği, ama bu birleşimi ölçmedim.
- **Paket 1:** Hata, sayaç bölgesinden duyurulur; Paket 1'in duyuru davranışı korunur.
- **Paket 2:** Hatadayken yapılan seçim öncekine eklenir. Bilinen masaüstü sınırı (kaldırılan filtrenin geri gelmesi) değişmez.
- **Telefonda panel yeniden açıkken gelen hata** duyulmayabilir; Paket 1'deki sınırla aynı, ölçülmedi.

**Taslağın kapsamadıkları**

- Başka kategoriye geçiş tümden başarısız olursa kök hata sayfası yine çıkar. Bu, bütün sayfaları ilgilendiren ayrı bir konu.
- Geçişte yalnızca kategori isteği düşerse site düzeni kalır, ama tek satır hata görünür ve düğme yoktur.
- İlk açılıştaki sunucu hatası değişmez.

## 10. Kararlarınız

1. **Seçenek A uygulansın mı?** Önerim: evet. Bedeli kategori geçişinde ikinci istek ve Paket 1 testinde tek satır.
2. **Hatadayken aynı filtre yeniden uygulanırsa istek gitsin mi?** Taslakta gitmiyor (ölçüldü): telefonda panel kapanıyor ve hiçbir şey olmuyor. Önerim: gitsin. Bunun için `FilterPanel.tsx`'e küçük bir ekleme gerekir; taslakta yok.
3. **Kök hata sayfası** (yeniden deneme, duyuru, boş başlık) ayrı bulgu olarak kaydedilsin mi? Önerim: evet, bu paketin dışında.

## 11. Depo durumu

Başlangıç ve bitişte aynı: HEAD `810359e`, `git status` 32 satır, stage 0, stash 0, tüm dosya hash'leri aynı. Commit, push, merge ve deploy yapılmadı.
