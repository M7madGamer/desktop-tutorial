# Hata sayfaları paketi: kapanış raporu

Tarih: 2026-12-25. V3 gerçek depoda uygulandı. Commit, push, merge, deploy ve yedekleme yapılmadı. Paketin kabulü sizin kararınız.

## 1. Sonuç

- `HATA_SAYFALARI_TASLAK_V3.diff` depoya birebir uygulandı; V2 kullanılmadı.
- `pnpm verify` ilk çalıştırmada geçti.
- Kalıcı sunucu izolasyon testi eklendi. Bilerek konan bir sızıntıyı yakaladığı da gösterildi.
- Zorunlu ek dosya gerekmedi.

## 2. Değişen dosyalar (16)

| Dosya | Değişiklik |
|---|---|
| `apps/web/app/components/ErrorView.tsx` (yeni) | Hata ekranı: duyuru, odak, yeniden deneme |
| `apps/web/app/components/FullPageError.tsx` (yeni) | Çerçeve gösterilemediğinde tam sayfa hata |
| `apps/web/app/components/SiteShell.tsx` (yeni) | Başlık, menü, arama ve alt bilgi; kod `locale-layout.tsx`'ten taşındı |
| `apps/web/app/root.tsx` | Son menü verisi, çerçeve, `shouldRevalidate`, başlık |
| `apps/web/app/seo.ts` | Hata ve 404 için sayfa başlığı |
| `apps/web/app/routes/locale-layout.tsx` | Düzenin kendi hata ekranı |
| `apps/web/app/routes/` altında `category`, `collection`, `product`, `search`, `store`, `help-cash-on-delivery` | Ortak hata ekranı ve başlık |
| `apps/web/app/components/plp/ListingRoute.tsx` | "Hiç yüklenmedi" durumunda ortak ekran |
| `apps/web/e2e/error-pages.spec.ts` (yeni) | 18 tarayıcı testi, iki görünümde |
| `apps/web/test/error-pages-ssr.test.ts` (yeni) | 5 sunucu testi |
| `format-baseline.json` | Yalnızca `locale-layout.tsx` ve `store.tsx` kayıtları silindi (35 → 33) |

## 3. Korunması istenen üç davranış

| Davranış | Kanıt | Sonuç |
|---|---|---|
| İlk açılış hatası sonraki duyuruları susturmaz | Kopyada 10 test, Orca 8–11. adımlar | Passed |
| Başarılı denemede odak, ekran çizilmeden yeni başlıkta | Kare kare ölçen kalıcı testler | Passed |
| Çerçeve, arama metni ve odak korunur | Kalıcı testler, Orca 6, 7 ve 12. adımlar | Passed |

## 4. `shouldRevalidate` denetimi

**Kök veride eski kalabilecek başka bir şey yok.**

- Kök loader yalnızca `siteIndexing` döndürüyor. Bu değer sunucu başlarken belirleniyor; adrese veya kullanıcıya bağlı değil.
- Kodda kök veriyi okuyan tek yer kök sayfanın `robots` etiketi.
- Kural yalnızca kök rotaya ait. Menü ve sayfa verileri kendi kurallarıyla isteniyor.
- Form gönderimlerinde React Router'ın varsayılan davranışı sürüyor.

**Ölçüm:** Site içinden 9 adrese gidildi ve her sayfa, aynı adresin yenilenmiş hâliyle karşılaştırıldı (telefon ve masaüstü). Sayfa başlığı, dil, arama motoru etiketleri, menü ve içerik aynıydı. Tek fark, kategori sayfasında bir HTML özniteliğinin sırasıydı. 24 veri isteğinin hiçbirinde kök veri istenmedi.

**Kalıcı koruma:** Kök loader'a yeni bir alan eklenirse `error-pages-ssr.test.ts` kalır. Böylece bu karar yeniden gözden geçirilmeden kök veriye başka bilgi eklenemez.

## 5. Sunucu izolasyon testi

Test, üretim derlemesini çalıştırıyor. Her kullanıcının menüsüne yalnızca test içinde kendi işareti konuyor; ürün koduna test anahtarı eklenmedi.

1. İşaret kullanıcının kendi sayfasında gerçekten görünüyor (testin çalıştığının kanıtı).
2. A'dan hemen sonra B'nin menüsü başarısız: 500, A'nın verisi yok.
3. B'nin sayfası başarısız: çerçevede yalnızca B'nin menüsü var.
4. 60 istek aynı anda bekletilip birlikte bırakılıyor (başarılı, menü hatalı, sayfa hatalı): hiçbir sayfada başkasının işareti yok.
5. Kök veri denetimi (§4).

## 6. Sonuçlar

### Passed

| Test | Sonuç | Saat (UTC) |
|---|---|---|
| Yeni ve ilgili tarayıcı testleri (4 dosya) | 138 geçti, 2 atlandı | 14:47:53–14:49:35 |
| Sunucu izolasyon testi | 5 geçti | 14:47 |
| İlk açılış hataları (yalnızca kopyada) | 10 geçti | 14:51 |
| **`pnpm verify`** | Çıkış kodu 0 | 14:52:57–14:59:12 |
| – tarayıcı | 313 geçti, 39 atlandı | |
| – web birim | 620 geçti | |
| – API | 204 geçti, 19 atlandı | |
| – diğer paketler | 262 geçti | |
| – biçim, ESLint, modül sınırları, tipler, derleme | Temiz | |
| Orca: 12 adım, 300 ms ve 2 sn | Her hata bir kez okundu | 14:49–14:51 |
| Orca: 6 klavye ve fare adımı, iki koşu | Her adım bir kez okundu | verify sonrası |

**Negatif kontroller (kopyada; kalması bekleniyordu, kaldı)**

| Bozma | Kalan test |
|---|---|
| Menü sunucuda ortak bir değişkende | 2 izolasyon testi |
| Kök veriye alan eklendi | 1 |
| Menü geçişte yeniden istenmiyor | 2 |

### Failed

Son kodda başarısız test yok. Süreçte yaşananlar:

- Yeni test dosyasında bir ESLint uyarısı çıktı; `verify` öncesinde düzeltildi.
- Orca'nın 6 adımlık denemesi betik ve ortam hataları yüzünden üç turda başlayamadı: iki turda hazırlık tıklaması bir bağlantıya denk geldi, birinde sanal ekran açılmadı. Betik düzeltildikten sonra iki koşu da tamamlandı. Yarım koşular sonuç sayılmadı.

### Not Tested

- NVDA, JAWS, VoiceOver, TalkBack.
- Gerçek telefon; telefon sonuçları tarayıcı öykünmesinden. Telefonda ekran okuyucu denenmedi.
- Firefox ve Safari.
- Arama motoru ayarı açıkken davranış: demo veriler etkinken sunucu bu ayarı reddediyor.
- `verify` içinde atlanan 39 tarayıcı ve 19 API testi. Tarayıcı testlerinden biri bu pakete ait: filtre paneli masaüstünde yok.
- İlk açılış hataları kalıcı test paketinde yok; ürün koduna hata anahtarı gerektirirdi. Yalnızca kopyada denendi.

### Known Limitation

- Hatadan sonraki ilk 5 saniyede sayfada gezinen kişi hatayı ikinci kez duyabilir. Ölçülmedi.
- Orca, fareyle açılan hatada bu kez "حدث خطأ" dedi, ama "başlık düzeyi 1" demedi. Hata duyuruluyor; ayrıntı koşudan koşuya değişiyor.
- İlk açılış hatasında Orca önce pencere başlığını, sonra hata başlığını okuyor.
- Telefonda arama kutusuna yazarken sepete geçiş başarısız olursa kutu görünmez; sepet sayfası onu gizliyor. Koddan okundu, denenmedi.
- Hatadan, ekranda kalan bir menü bağlantısıyla çıkılırsa odak o bağlantıda kalır. Normal geçişler de böyle.
- Arama motoru ayarı sunucuda değişirse açık sekme bunu yenilenince görür.
- Veri adresleri artık `_routes` parametresi taşıyor; ileride CDN kurulursa önbellek anahtarında yer almalı.

## 7. Dokunulmayanlar

B4, B6, B5 Paket 2 sınırı, PB-R6 ve `RISK_REGISTER.md` değişmedi. `verify` bu alanların mevcut testlerini de geçti.

## 8. Depo durumu

HEAD `810359e`, stage 0, stash 0, `git status` 32 satır (öncekiyle aynı). Dosya hash karşılaştırmasında yalnızca §2'deki 16 dosya farklı; önceki değişiklikleriniz ve izlenmeyen dosyalar korundu. Geçici kopya silindi, açık süreç kalmadı.

## 9. Sizden beklenen

Paketin kabulü ve kapatılması. Başka pakete geçilmedi.
