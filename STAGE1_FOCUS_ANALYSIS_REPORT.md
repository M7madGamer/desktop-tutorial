# Aşama 1: filtre odak testleri, başlangıç doğrulaması ve analiz (2026-12-24)

## Aşama durumu

**KISMEN TAMAMLANDI.** Başlangıç doğrulaması ve analiz bitti. Uygulama onayınızı bekliyor. Kaynak ve test dosyası değiştirilmedi.

## A. Başlangıç durumu

| Konu | Durum |
|---|---|
| Depo | `/home/user` |
| Branch / HEAD | `docs/v0.4.2-model-review` / `810359eed70c47a1d4d75253f16f1a2aed7e7683`; uzak depo tanımlı değil |
| Çalışma ağacı | 15 değiştirilmiş, 17 izlenmeyen kayıt (`apps/`, `packages/` dahil); stage 0, stash 0 |
| Manifest | `c5c13b6e0860e793…`, değişmemiş |
| D-39 | 5 dosya kayıtlı hash ile aynı; `RISK_REGISTER.md` yalnız izin verdiğiniz bölümlerde değişti |
| Kapsayıcı | 12:16:07 UTC'de yeniden başlamış; çalışan bir iş etkilenmedi |
| `mystore`, `desktop-tutorial` | Kullanılmadı |

**Son tamamlanan aşamalar:** `err.stack` kaldırma; PB-R6 teşhisi; B2'nin dört eşik doğrulaması (kabul edildi); filtre odak düzeltmesi ve etiket kaldırma testleri (kabul edildi); `FILTER_FOCUS_FIX_REPORT.md` §3–§4 güncellemesi. Son ağaç, o güncellemeden beri değişmemişti.

**Kabul edilmiş kararlar:** `err.stack` okunmaz; `errorLocation` kaldırıldı; dört eşik B2 için doğrulandı (doygunluk gürültülü); PB-R6 kısmen kapalı kalır ve kesin neden bulundu diye yazılmaz.

**Açık riskler**
- PB-R6: tam yükte p95 ve olay döngüsü p99 yüksek; iç mekanizma kanıtlanmadı.
- PB-R4: log kaybı politikası onaylanmadı; 15 saniyelik durdurma süresi uygulanmadı. PB-R3 ve PB-R5 kısmen kapalı.
- Ekran okuyucu ve mobil filtre akışı doğrulanmadı.
- Gerçek CI yok; kaynak depoda bir iş akışı dosyası da bulunmuyor (`.github/` yok).
- G0, E-03, E-06 açık; M3 başlamadı. `M3_PREP_DECISION_SUMMARY.md` §7 listesi A0–A5 uygulamasından önceye ait; Aşama 6'da güncel durumla karşılaştırılmalı.

**Sonraki adımda değişebilecek dosyalar (onayınıza bağlı):** `apps/web/e2e/filter-focus.spec.ts`; §4'teki karara göre `apps/web/app/components/plp/ListingView.tsx`.

## B. Yapılan inceleme

İncelenenler: `filter-focus.spec.ts`, `FilterPanel.tsx`, `ListingView.tsx`, `ActiveFilters.tsx`, `SortSelect.tsx`, `FilterSheet.tsx`, `category-query.ts`, sunucudaki `parseCategoryQuery`.

İki ölçüm yapıldı; ikisi de depo dışında. "Eski derleme" = iki bileşeni düzeltme öncesi (`useEffect`) olan geçici kopya.

1. Güncel test dosyası eski derlemede, her test 10 kez.
2. Her senaryo, iki derlemede, görünüm başına 20 kez: odaktaki öğeyi kaldıran React commit'inin sonunda etkin öğe.

### B.1 Mevcut testler geçici kaybı yakalıyor mu?

Eski derlemede: **50 başarısız, 170 geçti, 120 atlandı** (görünüme göre). Başarısız olanlar yalnız sonradan sıkılaştırılan üç test ("apply", ilk etiket, son etiket). **Diğer testlerin hiçbiri geçici odak kaybını yakalamıyor.**

### B.2 Senaryolar

Sütunlar: eski öğe kaldırılıyor mu; hedef aynı commit'te hazır mı; eski derlemede odak `<body>`'ye düşüyor mu; güncel derlemede; mevcut test anında ölçüyor mu.

| # | Senaryo | Kaldırılıyor | Aynı commit | Eski | Güncel | Mevcut test |
|---|---|---|---|---|---|---|
| 1 | Fiyat alanında Enter | evet (form yeniden kurulur) | evet | `<body>` 20/20 | yeni alan 20/20 | hayır |
| 2 | Mağaza kutusu, Space | evet | evet | `<body>` 20/20 | yeni kutu 20/20 | hayır |
| 3 | Mağaza kutusu, fare | evet | evet | `<body>` 20/20 | yeni kutu 20/20 (halka yok) | hayır |
| 4 | Tek etiket, Enter ve tıklama/dokunma | evet (etiket) | evet | `<body>` | araç çubuğu | hayır (tıklama için test de yok) |
| 5 | Tümünü temizle, Enter ve tıklama/dokunma | evet (bağlantı) | evet | `<body>` | araç çubuğu | hayır (tıklama için test de yok) |
| 6 | İki etiketten birini fareyle kaldırma | evet | evet | `<body>` | kalan etiket (halka yok) | hayır |
| 7 | Araç çubuğuna taşınma | 4 ve 5'teki durumlar. Sıralama menüsü / filtre düğmesi sökülmüyor, aynı öğe | evet | `<body>` | doğru | hayır |
| 8a | min > max girme (sunucu yer değiştirir) | evet | evet | `<body>` | "apply" düğmesi | test yok |
| 8b | **Sonuç boşken görünen "filtreleri temizle"** | evet | hedef yok | `<body>`, kalıcı | **`<body>`, kalıcı** | test yok |

Masaüstü ölçümü 1–8'in tümünü, mobil ölçüm 4, 5, 6 ve 8b'yi kapsar (1–3 ve 8a kenar çubuğuna özgü).

### B.3 Yeni bulgu: kalıcı odak kaybı (8b)

`?min=999999999999` gibi sonuçsuz bir adreste boş durum kutusundaki "filtreleri temizle" bağlantısı kullanılınca odak `<body>`'de **kalıyor**. Güncel kodda; masaüstü ve mobil; Enter ve tıklama; 20'de 20. Neden (kod okuması): odağı saklayan `onClickCapture` yalnız etiket satırını sarıyor, boş durum bağlantısı onun dışında.

Bu, önceki düzeltmenin yol açtığı bir şey değil (eski derlemede de aynı).

### B.4 Sorgunun beklenenden farklı sonuçlanması

Kod okumasına göre arayüzden ulaşılabilen bir uyumsuzluk bulmadım: sunucu fiyatı formla aynı işlevlerle okuyor, bilinmeyen mağazaları atıyor, form ise yalnız bilinen mağazaları gönderiyor. min > max ölçümü bunu destekliyor. Yeni bir gezinmenin öncekinin yerini alması için mevcut iki test var ("odak başka yere taşındı", "iki hızlı uygulama"). Gezinme sürerken tarayıcının geri tuşu **ölçülmedi** (Aşama 2'deki geri tuşu maddesiyle birlikte bakılmasını öneririm).

Geçersiz fiyat girişinde form yeniden kurulmuyor; bu yüzden boşluk yok (kod okuması, mevcut test yeterli).

## C. Önerilen test tasarımı

Mevcut doğrulamalar ve kapsam aynen kalır; yalnız ek yapılır. Bekleme süresi ve tolerans değişmez.

**Ölçüm anı**
- Öğe **yeniden kuruluyorsa** (1, 2, 3, apply-tıklama): yeni öğe ilk göründüğü an (`watchReplacement`; `yeni !== eski` koşulu eski öğeyi kabul etmez).
- Odaktaki öğe **kalkıp hedef korunuyorsa** (4, 5, 6): eski öğenin sayfadan kalktığı an (`watchRemoval`; `!eski.isConnected`). `watchRemoval`, etiketin adına ek olarak `data-testid` de kaydedecek; araç çubuğu öğelerinin `aria-label`'ı yok. Mevcut iki etiket doğrulaması buna göre bir alan kazanır (sıkılaşır).

| Grup | Test | Değişiklik | Görünüm |
|---|---|---|---|
| A | Fiyat alanında Enter | mevcut teste anlık denetim | masaüstü |
| A | Mağaza kutusu Space | mevcut teste | masaüstü |
| A | Mağaza kutusu fare | mevcut teste (halka **yok** beklenir) | masaüstü |
| A | "apply" fareyle | mevcut teste | masaüstü |
| B | Tek etiket, Enter | mevcut teste | ikisi |
| B | Tümünü temizle, Enter | mevcut teste | ikisi |
| B | Etiket, tıklama/dokunma | mevcut teste; mobilde `tap()` | ikisi |
| B | Tek etiket, tıklama/dokunma | **yeni test** | ikisi |
| B | Tümünü temizle, tıklama/dokunma | **yeni test** | ikisi |
| C | Boş durumdan temizleme, Enter ve tıklama | **2 yeni test** (yalnız 8b düzeltilecekse) | ikisi |

Mevcut tıklama testi mobilde `click()` kullanıyor; bu gerçek dokunma olayı üretmez. Yeni denetimlerde mobilde `tap()` öneriyorum.

## D. Negatif kontrol planı

| Grup | Nasıl | Beklenen |
|---|---|---|
| A | Depo dışı kopyada `FilterPanel.tsx` eski hali | 4 test başarısız |
| B | Depo dışı kopyada `ListingView.tsx` eski hali | 5 test başarısız (iki görünüm) |
| C | Düzeltmeden önce güncel kod | 2 test başarısız (iki görünüm) |

Sıra: her yeni denetim güncel kodda geçer → negatif kontrol başarısız olur → güncel kodda görünüm başına 100 tekrar → masaüstü ve mobil ayrı raporlanır → `pnpm verify`. Depodaki bileşenler negatif kontrol için değiştirilmez.

Bugünkü ön ölçüm, A ve B'nin eski bileşenlerde gerçekten boşluk ürettiğini gösteriyor (B.2); testlerin kendisi henüz yazılmadı.

## Değişiklikler

Yalnız bu rapor eklendi.

## Test kanıtları

B bölümündeki iki ölçüm. `pnpm verify` bu turda çalıştırılmadı (kod değişmedi).

## Kısıtlar

- Yalnız Chromium; ekran okuyucu **test edilmedi**. `activeElement` ve `:focus-visible` denetimleri onun yerine geçmez.
- Mobil ölçüm öykünmedir; gerçek cihaz değil. Telefon filtre sayfası akışı Aşama 2'ye bırakıldı.
- Gezinme sırasında geri tuşu ölçülmedi.

## İnsan kararı gereken konular

1. **A ve B grubu testleri** (yalnız `filter-focus.spec.ts`) uygulansın mı?
2. **8b kalıcı odak kaybı** düzeltilsin mi? Bu ürün davranışını değiştirir. Önerim: odak, "tümünü temizle" ile aynı şekilde araç çubuğunun ilk görünür öğesine gitsin. Değişiklik yalnız `ListingView.tsx` ve C grubu testler.
3. `FILTER_FOCUS_FIX_REPORT.md` **§1 tablosu** etiket testlerini anmıyor. İzin verirseniz yalnız o tablonun `filter-focus.spec.ts` satırını güncellerim; bu aşamanın sonuçlarını ise yeni bir rapora yazarım.

## Sonraki aşama

Onayınıza göre Aşama 1'in uygulaması. Aşama 2'ye (mobil akış ve erişilebilirlik) Aşama 1 onaylanmadan geçmem.
