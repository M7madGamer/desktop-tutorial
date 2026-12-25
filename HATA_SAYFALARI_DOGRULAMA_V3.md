# Hata sayfaları: son iki doğrulama ve V3 taslağı

Tarih: 2026-12-25. Gerçek depoda hiçbir şey değişmedi; denemeler sonradan silinen bir kopyada yapıldı. `HATA_SAYFALARI_TASLAK_V3.diff`, V2'nin yerine geçer.

## 1. Sonuç

| Konu | V2'de durum | V3'te |
|---|---|---|
| 1. İlk açılışın sessizliği sonraki hataları susturuyor mu? | Hayır; ama kural kalıcı bir bayrağa bağlıydı | Kural yalnızca ilk hata nesnesine bağlı |
| 2. Başarıdan sonra odak | **Kusurlu:** Yeni sayfa bir kare boyunca odak `body`'deyken çiziliyordu | Düzeltildi |
| 3. Yazılmış arama metninin korunması (koşulunuz) | **Karşılanmıyordu:** Bağlantı koparsa metin siliniyor, odak alınıyordu | Düzeltildi |
| 4. Orca'nın hata başlığını okuması | Okuyordu, ama üç kez | Bir kez |

**Kararınızı gerektiren nokta:** 3. madde için yeni bir dosya gerekiyor: `app/components/SiteShell.tsx`. Onayladığınız listede yoktu.

## 2. "first" kontrolü

**Endişeniz yerindeydi, ama V2'de sonuç doğruydu.** `useState` ilk `true` değerini gerçekten sabitliyordu. V2 bu değere yalnızca bileşenin ilk hatasında baktığı için sonraki hatalar yine duyuruluyordu. Güvenlik yine tek bir satıra dayanıyordu.

**Düzeltme:** Sessiz kalınacak hata nesnesi bir kez saklanıyor. Başka her hata nesnesi yeni sayılıyor ve duyuruluyor.

**Kanıt:** Sizin korktuğunuz hatayı bilerek yazdığım sürümde (sessizlik kalıcı) 6 test kaldı. V3'te hepsi geçti.

| Senaryo | V3 |
|---|---|
| İlk açılışta sayfa hatası → başka sayfaya geçiş → bağlantı kopuk | Odak hata başlığında, okunuyor |
| Aynısı, ikinci sayfa sunucu hatası veriyor | Aynı |
| İlk açılış hatası → hemen yeniden deneme de başarısız | Duyuruluyor |
| İlk açılışta menü verisi hatası → iki başarısız deneme → başarı → yeni hata | Hepsi duyuruluyor |
| Aynı sayfa türünde başka ürün de hata veriyor | Duyuruluyor |

## 3. Başarılı denemeden sonra odak

**Bulgu:** V2'de `queueMicrotask` yeni başlığı doğru buluyordu; eski başlığa odaklanma görülmedi. Ancak temizlik adımı ekran çizildikten sonra çalışabildiği için arada `body` odaklı bir kare görünüyordu.

**Düzeltme**

- Temizlik `useLayoutEffect` içinde. React yeni sayfayı DOM'a yerleştirdikten sonra, ekran çizilmeden odak taşınıyor.
- Telefonda kategori sayfaları menü şeridini gizliyor. Hata ekranından bu şeritle çıkılırsa odak görünmeyen bir bağlantıda kalıyordu. Artık bu da "odak kayboldu" sayılıyor.

**Kare kare ölçülen durumlar (V3'te hepsi geçti):** yedi sayfa türü; çift tıklama; denemeden 60 ms sonra başka bağlantı; deneme sürerken "Geri"; telefonda filtre panelinden geçiş (kopuk bağlantı ve sunucu hatası).

**Sınır:** Kullanıcı kendi tıkladığı ve ekranda kalan bir menü bağlantısıyla hatadan çıkarsa odak o bağlantıda kalır. Sitedeki normal geçişler de böyle çalışıyor.

## 4. Ek düzeltme: arama metni

V2'de geçiş başarısız olunca başlık alanı sıfırdan kuruluyordu. Site çerçevesi (başlık, menü, alt bilgi) artık kök bileşende duruyor ve hata olunca yerinde kalıyor. Testte geçiş sürerken "abc" yazıldı; hata çıktı, odak kutuda kaldı ve sonradan yazılan "d" metne eklendi.

Taşınan kod `locale-layout.tsx` dosyasından aynen alındı. Kullanıcılar arası izolasyon bu yapıyla yeniden ölçüldü: **0/60** sızıntı.

**Sınır:** Telefonda sepet sayfası arama kutusunu gizler. Yazarken sepete geçiş başarısız olursa kutu görünmez ve odak hata başlığına gider. Bu durum koddan okundu, denenmedi.

## 5. Orca'nın yakaladığı gerileme

V3'ün ilk hâli bütün DOM testlerini geçti, ama Orca hata başlığını okumadı. Neden: Silinen içerikteki imleç yeni başlığa düşüyor ve Orca başlığı okunmuş sayıyor. Odaktan önce eski imleci temizlemek sorunu çözdü.

| Sürüm (6 klavye ve fare senaryosu) | Tam bir kez okunan |
|---|---|
| V2 | 4/6; ikisinde hata üç kez söylendi |
| V3'ün ilk hâli | 4/6; ikisi **sessiz** |
| V3 son hâli | **6/6**, üç koşuda da |

## 6. Test sonuçları

| Test | Orijinal | V2 | V3 |
|---|---|---|---|
| Yeni kalıcı testler (35) | 35 kaldı | 26 kaldı | **35 geçti** |
| İlk açılış testleri, yalnızca kopyada (10) | 10 kaldı | 2 kaldı | **10 geçti** |
| Aynı 45 test, 3 tekrar | – | – | **135/135** |
| Mevcut tarayıcı testleri (278) | – | – | **278 geçti** |
| Mevcut birim testleri (615) | – | – | **615 geçti** |

**Orijinal kodda kalanlar:** 45 testin tamamı. Çoğu, hata ekranı ve düğme bugün olmadığı için kalıyor. İki istisna var: "menü istenir, kök istenmez" testi bugün kök veri de istendiği için, 404 testi ise `/xx` sayfasının bugün başlığı olmadığı için kalıyor.

**V2'de kalanlar**

- `body` odaklı kare: yedi sayfa geçişi, hızlı geçişler ve filtre paneli
- arama metni: üç senaryo
- imleç testi

V2'nin ilk açılış testlerinde kalan 2 sonuç da `body` odaklı kareden; duyurular doğruydu.

**Negatif kontroller:** Kalıcı sessizlik → 6 test kaldı. Gizli öğe denetimi yok → 1 test kaldı. İmleç temizliği yok → 2 test kaldı.

**Atlananlar:** Yeni testlerden 1'i (filtre paneli masaüstünde yok) ve mevcut 38 test, kendi koşulları gereği.

**Çalıştırılmayanlar:** `pnpm verify` (uygulama sonunda bir kez) ve kalıcı sunucu izolasyon testi (henüz yazılmadı; izolasyon betikle ölçüldü). Tip denetimi ve ESLint temiz.

## 7. Gerçekten denenen ekran okuyucu koşulları

**Denendi:** Orca 46.1, Linux, Chromium, masaüstü görünümü, Arapça sayfa. Konuşma, Orca'nın kaydından okundu; sesli dinleme yapılmadı.

| Koşul | Son sürüm, 300 ms ve 2 sn gecikme |
|---|---|
| Ana içerikteki bağlantı başarısız | 1 kez okundu |
| İki başarısız yeniden deneme | Her biri 1 kez |
| Başarılı deneme | Yeni başlık 1 kez |
| Odak arama kutusunda, iki başarısız arama | Her biri 1 kez |
| Yazarken geçiş başarısız | 1 kez; metin korundu |
| İlk açılış hatası | Pencere başlığı ve hata başlığı, Orca'nın kendi sayfa okumasıyla |
| **İlk açılış hatası → geçiş hatası → deneme hatası → başarı** | Her biri 1 kez |
| Fareyle tıklama; hata başlığındayken "Geri" | 1 kez (yalnızca 300 ms) |

**Denenmedi:** NVDA, JAWS, VoiceOver, TalkBack, gerçek telefon, Firefox ve Safari. Telefon sonuçları tarayıcı öykünmesinden; telefonda ekran okuyucu denenmedi. Hatadan sonraki ilk 5 saniyede gezinirken çift okuma da ölçülmedi.

## 8. Dosya listesi

Onayladığınız listeye tek ekleme: **`apps/web/app/components/SiteShell.tsx`** (yeni). Diğer dosyalar aynı. `format-baseline.json` (35 → 33) ve `test/error-pages-ssr.test.ts` diff'te yok; uygulama sırasında eklenecek.

B4, B6, Paket 2 sınırı, PB-R6 ve `RISK_REGISTER.md` değişmedi.

## 9. Onayınıza sunulan

1. V3 taslağının gerçek depoda uygulanması.
2. `SiteShell.tsx` dosyasının kapsama eklenmesi. Eklenmezse yazılmış arama metni bağlantı koptuğunda korunamaz.
