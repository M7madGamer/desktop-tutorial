# Hata sayfaları paketi: düzeltilmiş analiz

Tarih: 2026-12-25. Yalnızca analiz. Depoda hiçbir dosya değişmedi; denemeler sonradan silinen bir kopyada yapıldı. Kapsam: C seçeneği ve altı rotanın hata ekranı.

## 1. Sonuç

- **SSR itirazınız haklı.** Eski taslak bugünkü hâliyle veri sızdırmıyordu (0/60), ama bunu tek bir satırın yeri sağlıyordu. Aynı değişken sayfa çizilirken yazılınca başka kullanıcının menüsü **60/60** sızdı. Yeni tasarımda modül değişkeni yok; sızıntı 0/60.
- **Duyuru itirazınız haklı.** Eski taslakta odak arama kutusundayken ilk hata sessizdi. Yeni tasarımda her hata bir kez duyuruluyor: odakla veya canlı bölgeyle, ikisiyle birden değil.
- **Ek bir kusur bulundu:** Boş `role="status"` bölgesinin üzerinden geçen Orca, sonraki hataları okumuyordu. DOM testleri bunu göstermedi. Yeni taslakta giderildi.
- **`root.tsx` değişikliği** başka hiçbir rotanın yüklenmesini değiştirmiyor. Menü her sayfa geçişinde yine isteniyor.

`HATA_SAYFALARI_TASLAK_V2.diff` önceki taslağın yerine geçer.

## 2. SSR ve kullanıcılar arası veri izolasyonu

Sunucuda modül değişkeni bütün istekler için ortaktır. Üç sürüm, önce A kullanıcısına işaretli menü verip sonra B'nin sayfasını hataya düşürerek denendi:

| Sürüm | B'nin hata sayfasında A'nın verisi (60 paralel çift) |
|---|---|
| Eski taslak: `useEffect` içinde yazılıyor | 0/60 |
| Aynı değişken çizim sırasında yazılırsa | **60/60** |
| Yeni tasarım: React ağacında | 0/60 |

Eski taslak güvendeydi çünkü `useEffect` sunucuda çalışmaz. Küçük bir düzenleme bu korumayı sessizce kaldırabilirdi.

**Bugünkü etki sınırlı olurdu:** Menü verisi herkese aynı ve yalnızca Arapça etkin. Birden fazla dil veya kullanıcıya özel menü geldiğinde sızıntı gerçek zarara dönüşürdü.

## 3. Son bilinen menünün güvenli saklanması

- Kök bileşen (`App`) düzenin verisini `useRouteLoaderData` ile okur ve son geçerli hâlini kendi React durumunda tutar. B5-5'te onayladığınız `ListingRoute` aynı yöntemi kullanıyor.
- Düzenin hata ekranı bu veriyi `Outlet` bağlamından alır.
- Sunucuda her istek kendi React ağacını kurar; tarayıcıda her sekme kendi verisini tutar. Çerez veya tarayıcı deposu kullanılmaz.
- **Dil denetimi:** Saklanan menünün dili adresle uyuşmazsa menü kullanılmaz.
- **Menü yoksa** (ilk açılışta düzen verisi başarısızsa) tam sayfa hata ekranı ve yeniden deneme düğmesi çıkar.

## 4. İlk ve tekrarlanan hata duyuruları

**Kural: her hata tek kanaldan duyurulur.**

| Durum | Kanal |
|---|---|
| Sayfa geçişi başarısız | Odak hata başlığına gider, ekran okuyucu onu okur |
| Odak bir yazı alanında (arama) | Odak kalır, canlı bölge duyurur |
| Yeniden deneme yine başarısız | Odak düğmede kalır, canlı bölge duyurur |
| İlk açılış hatası | Sayfa zaten baştan okunur; odak ve ek duyuru yok |

**Orca karşılaştırması (hata başına okunma)**

| Sürüm | İlk hata | Tekrarlanan deneme | Aramada ilk hata |
|---|---|---|---|
| Eski taslak | 1 | **0** | **0** |
| Odak + canlı bölge birlikte | **2** | 1 | 1 |
| Yalnızca canlı bölge | 1, ayrıca pencere başlığında iki kez | 1 | 1 |
| Kural, boş `role="status"` ile | 1 | **0** | 1 |
| **Kural, yeni bölge (öneri)** | **1** | **1** | **1** |

Öneri 2 hızlı ve 2 yavaş koşuda denendi, dördünde de aynı sonucu verdi. Diğer sürümler birer kez, dördüncü satır iki kez denendi.

**Yeni bölgenin farkı**

- `role="status"` yerine `aria-live="polite"` ve `aria-atomic="false"`; her duyuru yeni bir düğüm. "statusbar" sesi de kalkıyor.
- Art arda aynı metin, B4'teki görünmeyen boşlukla ayrılır.
- Metin 5 saniye sonra silinir; sonradan gezinen kişi onu ikinci kez duymaz.
- **Kalan risk:** İlk 5 saniyede sayfada gezinen kişi hatayı bir kez de başlıktan duyabilir (B4-A2 ile aynı tür). Denemem o konuma ulaşmadığı için ölçülmedi.

## 5. Odak davranışı

**Hata oluştuğunda**

- Yeni sayfaya geçişte odak, tıklanan bağlantı ekranda kalsa bile hata başlığına gider. Eski taslak yalnızca odak `<body>`'deyse taşıyordu; menü bağlantısında kullanıcı hatadan habersiz kalırdı.
- Kullanıcı bir yazı alanındaysa odak alınmaz; yazdığı metin bölünmez.

**Başarılı yeniden denemeden sonra**

- Odak yeni sayfanın `h1` başlığına gider ve Orca sayfa adını okur (4/4). Önceden `<body>`'ye düşüyordu.
- Kullanıcı bu arada başka bir yere geçtiyse odağa dokunulmaz.
- Başlığa geçici eklenen `tabindex` odak ayrılınca silinir. `main` üzerindeki açık `tabindex` bulgusuna yenisi eklenmez.

## 6. Telefon ve masaüstü farkları

Bağlantı kopması, 500, sayfa verisi hatası ve menü verisi hatası iki görünümde de aynı sonucu verdi. Yalnızca telefonda olanlar:

| Durum | Sonuç |
|---|---|
| Menü çekmecesinden geçiş başarısız | Çekmece kapanıyor, sayfa kilidi kalkıyor, odak hata başlığında |
| Filtre panelinden kategori geçişi başarısız | Panel kapanıyor, odak hata başlığında |
| İkisinde de yeniden deneme | Sayfa açılıyor, odak yeni başlıkta |

Telefon, tarayıcı öykünmesiyle denendi; gerçek cihaz ve telefon ekran okuyucusu denenmedi.

**Sınır:** Düzen hata ekranına geçerken başlık alanı yeniden kurulur. Geçiş sürerken arama kutusuna yazılmış ama gönderilmemiş metin silinebilir. Gönderilmiş arama metni korunuyor (ölçüldü).

## 7. `root.tsx` `shouldRevalidate` etkisi

Kök veri tek bir değer taşıyor: arama motoru ayarı. Sunucu başlarken belirlenir ve adresle değişmez. Yalnızca kök sayfa kullanıyor.

| Geçiş | Bugün istenen | Yeni tasarımda |
|---|---|---|
| Ana sayfa → kategori | kategori + (kök, menü) | kategori + menü |
| Filtre; arama → arama | yalnızca sayfa | aynı |
| Kategori → ürün, ürün → mağaza, mağaza → arama, arama → ana sayfa, geri | kök, menü, sayfa | menü, sayfa |
| Ana sayfa → sepet | kök, menü | menü |
| Ürün seçeneği | istek yok | aynı |

- **Menü kararınız korunuyor:** Ölçülen bütün sayfa geçişlerinde menü yeniden istendi.
- İstek sayısı hiçbir geçişte değişmedi.
- Kök veri eksikse yine istenir; React Router eksik veride bu kurala bakmaz.
- **Önbellek:** Veri adreslerine `_routes` parametresi ekleniyor. Önbellek ve `noindex` başlıkları aynı kaldı. İleride CDN kurulursa bu parametre önbellek anahtarında yer almalı.
- **Açık sekme:** Arama motoru ayarı sunucuda değişirse açık sekme bunu sayfa yenilenince görür. Arama motorlarına giden HTML etkilenmez.

## 8. Değişecek kesin dosyalar

| Dosya (`apps/web/`) | Değişiklik |
|---|---|
| `app/components/ErrorView.tsx` (yeni) | Hata başlığı, düğme, duyuru ve odak kuralı |
| `app/components/FullPageError.tsx` (yeni) | Düzen gösterilemediğinde tam sayfa |
| `app/root.tsx` | Son menüyü saklama, tam sayfa hata, başlık, `shouldRevalidate` |
| `app/seo.ts` | Hata ve 404 için ortak sayfa başlığı (önceki listede yoktu) |
| `app/routes/locale-layout.tsx` | Son menüyle hata ekranı |
| `app/routes/category.tsx`, `collection.tsx`, `product.tsx`, `search.tsx`, `store.tsx`, `help-cash-on-delivery.tsx` | Ortak hata ekranı ve doğru başlık |
| `app/components/plp/ListingRoute.tsx` | "Hiç yüklenmedi" durumunda ortak ekran |
| `e2e/error-pages.spec.ts` (yeni) | Kalıcı tarayıcı testleri |
| `test/error-pages-ssr.test.ts` (yeni) | Kalıcı izolasyon testi |
| kökte `format-baseline.json` | `locale-layout.tsx` ve `store.tsx` satırları silinir (35 → 33) |

Çeviri, bağımlılık, `FilterPanel.tsx` ve `ListingView.tsx` değişmez. Mevcut testlerin hiçbirinin değişmesi gerekmedi.

**Taslağın durumu:** Tip denetimi ve ESLint temiz. Mevcut testler taslakta geçti: 278 tarayıcı (38 atlandı), 615 birim. `pnpm verify` çalıştırılmadı; uygulama sonuna ait.

## 9. Yeni testler ve negatif kontroller

**Testler (telefon ve masaüstü)**

1. İzolasyon: A'nın işaretli menüsünden sonra B'nin hatalı isteğinde A'nın verisi yok; paralel isteklerde de yok.
2. Beş sayfa türüne geçiş, bağlantı kopması ve 500: düzen, menü, başlık ve düğme.
3. İlk hata: odak başlıkta, canlı bölge boş.
4. Arama kutusunda hata: odak ve metin kalır, bir duyuru çıkar.
5. Tekrarlanan hata: her seferinde bir yeni düğüm, metin öncekinden farklı, 5 saniye sonra silinir.
6. Başarılı deneme: odak yeni başlıkta, `tabindex` sonra silinir, geçmişe kayıt yok.
7. Telefonda çekmece ve filtre panelinden geçiş.
8. 404 sayfaları, durum kodları ve başlıklar.
9. Menü her sayfa geçişinde istenir; kök veri istenmez.

İlk açılış hatası için ürün koduna test anahtarı eklenmez; yalnızca kopyada denenir.

**Negatif kontroller (birer kez, her birinden önce bütün uygulama klasörü geri yüklenir)**

| Bozma | Yakalaması gereken |
|---|---|
| Menü modül değişkeninde, çizimde yazılıyor | 1 |
| Düzenin hata ekranı yok | 2 |
| Odak yalnızca `<body>`'deyse taşınıyor | 3 (menü bağlantısı) |
| Odak ve duyuru birlikte | 3 |
| Yazı alanından odak alınıyor | 4 |
| Aynı metin tekrar ediyor | 5 |
| Başarıda odak taşınmıyor | 6 |
| Düğme geçmişe kayıt ekliyor | 6 |
| 404 hata sayılıyor | 8 |
| Menü yeniden istenmiyor | 9 |
| Boş `role="status"` bölgesi | 5 (yapı denetimi) ve Orca |

**Sıra:** yeni testler orijinal kodda → düzeltilmiş kodda ilgili testler → negatif kontroller → yeni tarayıcı dosyası 10 tekrar → Orca 2 hızlı + 2 yavaş → `pnpm verify` bir kez. Orca senaryosu, bölgenin üzerinden gezinmeyi de içerir; kusuru ortaya çıkaran buydu.

## 10. B5-5, B4 ve açık risklerle etkileşim

- **B5-5:** Liste hata kutusu ve testleri değişmez. Kapsam dışı bıraktığınız ilk açılış ve kategori geçişi hataları bu pakette kapanır. Telefonda filtre paneli açıkken gelen hata açık kalır.
- **Paket 1:** "Yükleniyor" bölgesi de boş duruyor. Üzerinden geçildikten sonra okunup okunmadığını ölçtüm: 2 koşuda 4/4 okundu, sorun yok.
- **B4-A1, A2:** B4 kodu değişmez. Yeni ekran aynı tür çift okuma riskini ilk 5 saniye için taşır (§4).
- **B4-A3:** Görünmeyen boşluk yöntemi bir yerde daha kullanılır; Orca dışındaki etkisi bilinmiyor.
- **B4-A4:** NVDA, JAWS, VoiceOver, TalkBack ve gerçek cihaz denenmedi. Yeni düzenleme Orca'nın davranışına göre seçildi; diğer okuyucular farklı davranabilir.
- **B6 ve Paket 2 sınırı:** İlgisiz, açık kalır.
- **`main` `tabindex` bulgusu:** Açık kalır, kötüleşmez.

## 11. Onayınıza sunulan

1. Bu tasarımın ve §8'deki dosya listesinin uygulanması.
2. Arama kutusunda yazan kullanıcıdan odağın alınmaması kuralı. Önerim: evet.

## 12. Depo durumu

HEAD `810359e`, `git status` 32 satır, stage 0, stash 0; dosya hash'leri B5-5 kapanışıyla aynı. Commit, push, merge, deploy ve yedekleme yapılmadı; risk kayıtlarına dokunulmadı.
