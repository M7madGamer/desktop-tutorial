# B5-5 — Başarısız istek: paket kapanış raporu

Tarih: 2026-12-25 (saatler UTC). Kapsam: yalnızca B5-5.

## 1. Sonuç

Filtre veya sıralama isteği başarısız olduğunda sayfa artık yerinde kalıyor. Filtreler, sıralama ve etiketler korunuyor; eski ürünlerin yerine hata kutusu ve "أعد المحاولة" düğmesi geliyor. Hata Orca'da her seferinde bir kez okunuyor. Son `pnpm verify` geçti.

| Kontrol | Durum |
|---|---|
| Hata sonrasında düzen, filtre, sıralama ve etiketlerin korunması | **Passed** |
| Eski ürünlerin gösterilmemesi | **Passed** |
| Yeniden deneme; geçmişe kayıt eklenmemesi | **Passed** |
| Aynı filtreyi yeniden uygulama (telefon ve masaüstü) | **Passed** |
| Klavye odağı | **Passed** |
| Duyuru, Orca 46.1 masaüstü | **Passed** |
| Arama ve ürün sayfaları (`root.tsx` etkisi) | **Passed** |
| Olmayan kategorinin "bulunamadı" vermesi | **Passed** |
| `pnpm verify` | **Passed** |
| Kaynak kodda açık kalan başarısız test (**Failed**) | yok |
| NVDA, JAWS, VoiceOver, TalkBack, gerçek cihaz, Safari, Firefox | **Not Tested** |
| İlk açılış hatası; kategori geçişinin başarısız olması | **Known Limitation** (§7) |
| Hata gelirken telefonda filtre panelinin açık olması | **Known Limitation** (§7) |

## 2. Değişen dosyalar

| Dosya | Gerekçe |
|---|---|
| `apps/web/app/root.tsx` | Aynı sayfadaki filtre değişiminde kök veri artık istenmiyor. Kök nedenin ilk katmanı buydu. |
| `apps/web/app/routes/category.tsx` | Başarısız isteği yakalıyor, hata için doğru sayfa başlığı veriyor. Biçim listesinde olduğu için biçimlendirildi. |
| `apps/web/app/routes/collection.tsx` | Aynı değişiklik, koleksiyonlar için. |
| `apps/web/app/components/plp/ListingRoute.tsx` (yeni) | İki rotanın ortak hata mantığı; son yüklenen listeyi saklıyor. |
| `apps/web/app/components/plp/ListingView.tsx` | Hata kutusu, yeniden deneme, duyuru ve odak. |
| `apps/web/app/components/plp/FilterPanel.tsx` | Hatadayken aynı filtre uygulanırsa istek gidiyor (kararınız 2). Hata yokken davranış aynı. |
| `format-baseline.json` | Biçimlenen iki rota listeden çıktı (37 → 35). |
| `apps/web/e2e/filter-results-a11y.spec.ts` | Paket 1 testinde beklenen istek sayısı 2 → 3 ve bir açıklama satırı. |
| `apps/web/e2e/filter-error.spec.ts` (yeni) | 16 test, iki görünümde 32 koşu. |

Onaylanan taslaktan farkı: `FilterPanel.tsx` düzeltmesi ve onun için eklenen "başarısız" işareti. Çeviri ve bağımlılık değişmedi. `FilterPanel.tsx` B4 mesajlarını da barındırıyor; B4 satırlarına dokunulmadı.

## 3. Test sonuçları

| Aşama | Saat | Süre | Sonuç |
|---|---|---|---|
| 1. Yeni testler, orijinal kod | 10:51:04–10:53:18 | 2 dk 14 sn | 28 başarısız (beklenen), 4 geçti |
| 1b. Düzeltilen ürün testi, orijinal kod | 10:53:32–10:53:41 | 9 sn | 2 başarısız (beklenen) |
| 2a. Yeni testler, düzeltilmiş kod | 10:54:10–10:54:39 | 29 sn | 32/32 geçti |
| 2b. İlgili 7 test dosyası | 10:55:04–10:57:48 | 2 dk 44 sn | 219 geçti, 37 atlandı |
| 3. Negatif kontroller | 10:57:48–11:08:54 | 11 dk 6 sn | §4 |
| 3b. Beş kontrolün tekrarı | 11:21:22–11:25:18 | 3 dk 56 sn | §4 |
| 4. Yeni dosya, 10 tekrar | 11:08:54–11:13:00 | 4 dk 6 sn | 320/320 geçti |
| 5. Orca, 2 hızlı + 2 yavaş | 11:13:00–11:15:29 | 2 dk 29 sn | §5 |
| 6. `pnpm verify`, bir kez | 11:15:29–11:20:53 | 5 dk 24 sn | geçti |

- **`pnpm verify`:** 1.100 birim ve API testi (web 615, API 223, diğer paketler 262) ile 278 tarayıcı testi geçti; 38 tarayıcı testi atlandı.
- **Orijinal kodda geçen 4 koşu**, değişmemesi gereken "bulunamadı" davranışını koruyor.
- **Ürün testi (1b):** İlk hâlinde seçici yanlıştı ve test zaman aşımıyla düşüyordu. Seçiciyi düzeltip orijinal kodda yeniden çalıştırdım; bu kez doğru nedenle düştü.

**`root.tsx` etkisi**

- **Ürün:** Orijinalde bağlantı yokken renk veya beden seçmek bütün siteyi hata sayfasına çeviriyordu. Artık seçim istek göndermeden çalışıyor.
- **Arama:** Yeni sorgu çalışıyor. İstek düşerse site başlığı kalıyor; önceden kalkıyordu. Arama sayfasında yeniden deneme düğmesi hâlâ yok.

## 4. Negatif kontroller

Bozma ayrı bir kopyada yapıldı; 12'sinin 12'si yakalandı.

| Bozma | Başarısız koşu (32 içinde) |
|---|---|
| Kök veri yeniden isteniyor | 28 |
| Hata yakalanmıyor | 24 |
| Eski ürünler gösteriliyor | 24 |
| Filtreler eski sorgudan geliyor | 23 |
| Yanlış sayfa başlığı | 6 |
| Yeniden deneme geçmişe kayıt ekliyor | 4 |
| "Bulunamadı" da hata sayılıyor | 2 |
| Hata duyurulmuyor | 2 |
| Tekrarlanan hata aynı metinle geliyor | 2 |
| Başarıdan sonra odak kayboluyor | 2 |
| Kutu yüklenirken soluklaşmıyor | 2 |
| Aynı filtre yeniden istek göndermiyor | 2 |

**Geçersiz ilk koşu:** İlk koşuda beş kontrolün sonucu geçersizdi. Betik, önceki `root.tsx` bozmasını kopyadan silmemişti; beşi de aynı 28 hatayı verdi. Betiği düzeltip beşini tekrarladım. Tablodaki değerler geçerli koşulardandır; geçersiz kayıtlar arşivde duruyor.

## 5. Orca (46.1, Chromium, masaüstü)

- Her koşuda 6 hata oluşturuldu: filtre, aynı filtre, iki yeniden deneme, sıralama, yeni filtre.
- **Her hata bir kez okundu: 4 koşunun her birinde 6/6**, metin değiştikten 0,12–0,18 sn sonra.
- Yavaş koşularda her hatadan önce bir kez "yükleniyor" okundu.
- Başarılı denemede yeni ürün sayısı bir kez okundu.
- Düğme "أعد المحاولة push button" olarak okundu.
- Hata metni sayfada iki yerde var (sayaç bölgesi ve kutu). Sayfayı satır satır okuyan kişi ikisine de rastlayabilir; kutudaki ikinci karşılaşmayı Orca ile ölçmedim.

## 6. Etkileşimler

- **Paket 1:** Duyuru ve yükleme testleri geçti. Tek değişiklik istek sayısı.
- **Paket 2:** Testleri geçti. Bilinen masaüstü sınırı (kaldırılan filtrenin geri gelmesi) olduğu gibi duruyor.
- **B4-A1, A2:** Davranış değişmedi, B4 testleri geçti.
- **B4-A3:** Tekrarlanan hata aynı "görünmeyen boşluk" yöntemini kullanıyor. Orca dışındaki etkisi bilinmiyor; bu risk artık hata duyurusunu da kapsıyor.
- **B4-A4:** Denenmeyen okuyucular ve cihazlar bu paket için de açık.
- **B6:** Uygulanmadı. Adreste geçersiz fiyat varken sıralama başarısız olursa geçersiz değer adresten ve ekrandan kalkıyor. Koda göre bu, başarılı sıralamada da böyledir; karşılaştırmalı ölçmedim.

## 7. Bilinen sınırlamalar ve açık riskler

Aşağıdakileri nihai kodda telefon ve masaüstünde ayrıca ölçtüm (panel satırı yalnızca telefon):

| Durum | Görünen | Yeniden deneme |
|---|---|---|
| İlk açılışta sunucu hatası | site başlığı ve tek satır hata; sayfa başlığı yanlışlıkla "Sayfa bulunamadı" | yok |
| Başka kategoriye geçiş tümden başarısız | kök hata sayfası; site düzeni yok, sayfa başlığı boş | yok |
| Geçişte yalnızca kategori isteği başarısız | site başlığı ve tek satır hata, sayfa başlığı doğru | yok |
| Hata gelirken telefonda filtre paneli açık | hata kutusu panelin arkasında, duyuru bölgesi ekran okuyucuya kapalı | kutuda var; panel kapanınca erişilmesi beklenir, ölçülmedi |

- **Ek maliyet (kabul edildi):** Kategori geçişinde 1 yerine 2 istek gidiyor.
- **`requestId`:** Tasarım belgesi hata ekranında istiyor; bağlantı hatasında böyle bir numara olmadığı için yok.

### Ayrı bulgu: kök hata sayfası (kararınız 3)

- **Bulgu:** Kök hata sayfasında yeniden deneme, duyuru, site düzeni ve sayfa başlığı yok; odak kayboluyor.
- **Ne zaman çıkıyor:** Başka kategoriye geçiş tümden başarısız olduğunda ölçüldü.
- **Durum:** Açık, B5-5 dışında. `RISK_REGISTER.md` yasak olduğu için yalnızca bu raporda kayıtlı.

## 8. Git durumu

| | Başlangıç (10:49) | Bitiş (11:21) |
|---|---|---|
| HEAD | `810359eed70c47a1d4d75253f16f1a2aed7e7683` | aynı |
| Dal | `docs/v0.4.2-model-review` | aynı |
| Stage / stash | 0 / 0 | 0 / 0 |
| `git status` | 32 satır | aynı 32 satır |
| İzlenmeyen dosya | 505 | 507 (iki yeni dosya) |

`apps/` bütünüyle izlenmediği için satır sayısı değişmiyor. Tüm dosya hash'lerini karşılaştırdım: yalnızca §2'deki 9 dosya farklı. `RISK_REGISTER.md` ve manifest aynı. Commit, push, merge ve deploy yapılmadı.
