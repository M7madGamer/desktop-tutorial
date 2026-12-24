# Aşama 2 Kapanış Raporu: mobil filtre paneli (B1, B2, B3)

Tarih: 2026-12-24 (UTC). Durum: **TAMAMLANDI**, sahibin incelemesini ve kapanış onayını bekliyor. Commit, push, merge, deploy, M3 ve Aşama 3 yapılmadı.

## 1. Değişen dosyalar

| Dosya | Fark | Neden |
|---|---|---|
| `apps/web/app/components/plp/ListingView.tsx` | +93 / -7 | B1: genişlik 1024 px'e ulaşınca paneli kapatma ve odak. B2: yükleme sırasında panele hedeflenen filtreleri verme. B3: adres değişince paneli kapatma ve odak. |
| `apps/web/app/components/plp/FilterPanel.tsx` | +9 / -5 | B2: panel, yeni seçimi eski sayfayla değil bekleyen adresle karşılaştırıyor. B3: başka kategoriye giden bağlantıda paneli bağlantı değil adres değişimi kapatıyor. |
| `apps/web/e2e/filter-sheet.spec.ts` | yeni, 232 satır | 12 mobil test (`tap()` ile). |

`FilterSheet.tsx`, `modal-focus.ts`, manifest, D-39 dosyaları ve bağımlılıklar değişmedi.

## 2. Önce ve sonra

### B1: panel açıkken genişlik 1024 px'e ulaşıyor
- **Önce:** panel görünmez oluyor, ama `inert` ve kaydırma kilidi kalıyor; sayfa kullanılamıyor.
- **Sonra:** panel gerçekten kapanıyor, `inert` ve kilit kalkıyor, odak sıralama menüsüne (`#plp-sort`) gidiyor. 1023 px'te telefon davranışı aynı.
- Testler: tam 1024 px; 1180×820 (yan çevrilmiş tablet görünümü); 1023 px koruma testi.

### B2: sonuçlar yüklenirken panel kullanılıyor
- **Önce:** yeniden açılan panel eski seçimi gösteriyor; A mağazası sessizce kayboluyor, yazılan fiyat siliniyor, odak `<body>`ye düşüyor.
- **Sonra:** panel hedeflenen (bekleyen) adresin filtrelerini gösteriyor.

| İstenen durum | Kanıtlayan test |
|---|---|
| 1-4: A uygula, yüklenirken aç, B ekle, son URL ve sonuç ikisini yansıtsın | `a second store is added to the first` |
| Yazılan fiyat korunur; 5-6: panel açıkken sonuç gelince değer, işaret ve odak korunur | `a price asked for is kept when a store is added`, `results arriving under an open sheet keep what was typed, ticked and focused` |
| 7: eski istek yeni seçimi ezmez | `the older request, answered last, does not undo the newer choice` |
| Yüklenirken kaldırılan mağaza kaldırılmış kalır | `a store taken off again while loading stays off` |

Geçersiz kalan eski isteği React Router iptal ediyor; uygulamada bunun için ayrı bir mekanizma eklenmedi. Test, eski istek en son serbest bırakıldığında sonucun değişmediğini doğruluyor.

### B3: panel açıkken adres değişiyor
- **Önce:** geri tuşunda adres değişiyor, panel açık kalıyor.
- **Sonra:** panel kapanıyor, geçici modal durumları temizleniyor. Aynı listede odak filtre düğmesine, başka listede yeni sayfanın filtre düğmesine, liste olmayan sayfada `main` alanına gidiyor.
- Geçmişe kayıt eklenmiyor, geri tuşuna özel davranış yok. Tek geri basışı hem normal geri gidişi yapıyor hem paneli kapatıyor. Uygulanmamış taslak bu sırada düşüyor.
- Panelden başka kategoriye giden bağlantıdaki odak, analizde B5 başlığında da geçiyordu. B3 yeni sayfada uygun odak istediği için dahil ettim. B5'in duyuru maddeleri yapılmadı.

**B2 ve B3'ün birlikte tasarımı:** panel yalnızca hedeflenen adres, açıldığı andakinden farklıysa kapanıyor. Bu yüzden açılmadan önce istenen sonuçların gelmesi paneli kapatmıyor.

## 3. Negatif kontroller
Depo dışındaki kopyada, mobil, her test 10 tekrar. Her değişikliğin uygulandığı dosya hash'leriyle doğrulandı.

| Kontrol | Sonuç | Düşen |
|---|---|---|
| Düzeltme öncesi kod | 110 kaldı, 10 geçti | 11 testin her biri 10/10 |
| Eşik 62rem | 10 kaldı, 110 geçti | `1023 px` koruma testi |
| Karşılaştırma eski adresle | 10 kaldı, 110 geçti | `taken off again` |
| Kategori bağlantısı paneli eskisi gibi kapatıyor | 10 kaldı, 110 geçti | `sheet link to another category` |

`1023 px` testi mevcut davranışı koruyan testtir; eski kodda geçmesi beklenir. Bu yüzden ayrı kontrolle (62rem) düşürüldü.

## 4. Tekrarlar (düzeltilmiş kod)

| Dosya | Görünüm | Geçti | Kaldı | Atlandı |
|---|---|---|---|---|
| filter-sheet | mobil | 1200 | 0 | 0 |
| filter-focus | mobil | 1200 | 0 | 900 |
| filter-focus | masaüstü | 1800 | 0 | 300 |
| price-filter | mobil | 2400 | 0 | 900 |
| price-filter | masaüstü | 3000 | 0 | 300 |

Her biri `--repeat-each=100`. Atlananlar, testlerin ilgili görünüm için kendi koşullarıdır.

**Kesilen koşu:** ilk arka plan koşusu 2 saatlik süre sınırında, masaüstü price-filter tekrarı sırasında durduruldu. Yarım çıktıda hata işareti yoktu ama sonuca sayılmadı. Playwright kaldığı yerden sürdüremediği için yalnızca bu adım aynı tekrar sayısıyla baştan çalıştırıldı (3000 geçti, 41,9 dk). Diğer adımlar kesilmeden önce tamamlanmıştı.

## 5. `pnpm verify` (çıkış kodu 0)
- typegen, format:guard, lint, lint:boundaries, typecheck, build adımları geçti.
- Birim testleri: config 12, ui 12, i18n 44, money 147, contracts 47, web 615, API 223; hepsi geçti (test veritabanıyla).
- Playwright: 143 geçti, 37 atlandı. Aşama 1 sonunda 131 / 25 idi; fark yeni 12 testin mobilde koşması, masaüstünde atlanmasıdır.
- `prettier --check` `SortSelect.tsx` için uyarıyor; dosyaya dokunulmadı, uyarı önceden vardı.

Test süreleri uzatılmadı, doğrulama gevşetilmedi. Yeni spec, mobil dışında kendini atlıyor.

## 6. Gerçek ortam testleri

| Ortam | Durum |
|---|---|
| Gerçek telefon / tablet | YAPILMADI |
| TalkBack | YAPILMADI |
| VoiceOver | YAPILMADI |
| Safari (WebKit) | YAPILMADI |
| Firefox | YAPILMADI |

Tüm tarayıcı kanıtı Chromium emülasyonudur (Pixel 7 ve 1280×900).

## 7. Bilinen sınırlamalar ve kalan riskler
- `queryFromSearch`, sunucudaki sorgu ayrıştırmasının kopyasıdır; sunucu kuralı değişirse burası da güncellenmeli.
- Liste olmayan sayfaya dönüşte `main` alanına `tabindex="-1"` ekleniyor ve kaldırılmıyor.
- Geri tuşunun gerçek cihazda nasıl algılandığı (B3, davranış b) ayrıca değerlendirilmeli.
- **Doğrulanmamış gözlem:** masaüstü kenar çubuğunda yükleme sırasında bir seçimi geri almak yok sayılıyor olabilir. Yalnızca kod okumasına dayanıyor, denenmedi; kapsam dışı olduğu için dokunulmadı.
- B4, B5 duyuruları ve B6 ertelendi; açık duruyor.

## 8. Çalışma ağacı: başlangıç ve bitiş
- Dal `docs/v0.4.2-model-review`, HEAD `810359e`, stage 0, stash 0: değişmedi.
- `git status`: 15 M + 17 ??, başlangıçla satır satır aynı (`apps/` zaten izlenmediği için yeni dosya ayrı görünmez).
- Dosya hash karşılaştırması: yalnızca yukarıdaki üç dosya farklı. `pnpm verify` hiçbir izlenen içeriği değiştirmedi.
- Manifest hash'i değişmedi (`c5c13b6e0860e793`). D-39 kontrolünde 5 dosya OK; `RISK_REGISTER.md`, önceki izinli düzenlemeler nedeniyle eski referansla uyuşmuyor (beklenen; bu aşamada değişmedi).
- Geride çalışan süreç yok; test veritabanı durduruldu.

`apps/` git tarafından izlenmediği için diff, düzeltme öncesi alınan kopyalara karşı üretildi (`asama2.diff`).
