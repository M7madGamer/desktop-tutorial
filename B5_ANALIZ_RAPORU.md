# B5 — Yükleme ve sonuç durumunun duyurulması: analiz raporu

Tarih: 2026-12-25. Yalnızca analiz. Depoda hiçbir dosya değiştirilmedi; B6'ya başlanmadı.

## 1. Sonuç

- Kabul ettiğiniz iki B5 bulgusu güncel kodda duruyor ve artık ekran okuyucuyla (Orca) da ölçüldü: **sonuç sayısı aynı kalırsa ve yükleme sırasında hiçbir şey okunmuyor.**
- **İlk önerimi geri çekiyorum.** Ayrı bir duyuru bölgesi önermiştim; ölçümde sayının gezinirken iki kez okunmasına yol açtı. Yerine daha küçük bir çözüm öneriyorum.
- İnceleme sırasında B5'in ilk tanımında olmayan üç sorun buldum. En önemlisi: **yükleme sürerken sıralama değiştirilirse az önce seçilen filtre sessizce kayboluyor.**
- Önerilen çözüm için tek kaynak dosyası (`ListingView.tsx`) ve bir yeni test dosyası yeterli. Yeni metin, bağımlılık veya yapılandırma gerekmiyor.

## 2. Bulgular

### B5-1. Sayı aynı kalınca sonuç duyurulmuyor (orta)

| Durum | Bugün Orca'da |
|---|---|
| Sayı değişiyor (7 → "7 من 7", → "0 من 7") | okunuyor, 6/6 koşu |
| En az fiyat 1 → 2 → 3, sayı aynı | **okunmuyor**, 6/6 koşu |
| Sıralama değişiyor | **okunmuyor**, 6/6 koşu |
| Boş sonuç → başka boş sonuç | **okunmuyor**, 6/6 koşu |

- **Neden:** `plp-count` canlı bölge, ama metin aynı kalınca DOM'da değişim olmuyor (ölçüm: 0 değişim). Geri tuşunda da aynı.
- **Etki:** Ekran okuyucu kullanan kişi filtresinin veya sıralamasının uygulanıp uygulanmadığını bilemiyor.

### B5-2. Yükleme duyurulmuyor (orta)

- **Neden:** `ListingView` içindeki `busy` değeri yalnızca ızgarayı soluklaştırıyor; `aria-busy` veya metin yok. Arama sayfasında `aria-busy` var, yani iki sayfa tutarsız.
- **Etki:** Yavaş bağlantıda düğmeye basıldıktan sonra sessizlik oluyor; kullanıcı tekrar basabilir.

### B5-3. Boş sonuç ekranında yükleme görsel olarak da belli değil (düşük, yeni)

- **Neden:** Soluklaşma yalnızca ürün ızgarasında; sonuç yoksa ızgara da yok.
- **Etki:** Boş sonuçtan başka bir filtreye geçerken gören kullanıcı da yükleme olduğunu anlayamıyor.

### B5-4. Yüklenirken sıralama değiştirilirse filtre kayboluyor (yüksek, yeni)

- **Kanıt (telefon ve masaüstü):** en az fiyat 300000 uygulandı, yanıt gelmeden sıralama seçildi. Son adres yalnızca `?sort=price_asc`; fiyat filtresi yok, uyarı da yok.
- **Neden:** `SortSelect` yeni adresi ekrandaki **eski** sorgudan kuruyor, bekleyen adresten değil. Aşama 2'de telefon paneli için düzeltilen B2 ile aynı tür sorun; sıralama menüsünde kalmış.
- **Bağlı belirti:** menü yükleme boyunca eski seçime dönüyor ("السعر" seçildi, menüde "الترتيب الافتراضي" göründü).
- **Koddan çıkarım, ölçülmedi:** filtre etiketleri (`ActiveFilters`) ve "temizle" bağlantıları da adreslerini eski sorgudan kuruyor; aynı risk onlarda da olabilir.
- **Not:** Bu bir duyuru sorunu değil, seçim kaybı.

### B5-5. İstek başarısız olunca sayfa sessizce boşalıyor (yüksek, yeni)

- **Kanıt:** yanıt kesildiğinde veya sunucu 500 döndüğünde liste, filtreler ve seçimler kalkıyor; yerine tek satır "حدث خطأ" geliyor. Odak `<body>`'ye düşüyor, sayfa başlığı boş kalıyor, Orca hiçbir şey okumuyor (gerçek derlemede 6/6).
- **Neden:** `category.tsx` ve `collection.tsx` hata sınırı düz bir paragraf: rol, odak ve yeniden deneme düğmesi yok. `DESIGN_SYSTEM.md` §3 hata durumunda yeniden deneme düğmesi istiyor.
- **Etki:** Zayıf mobil bağlantıda herkesi etkiler; kullanıcı seçimlerini yeniden yapmak zorunda kalabilir.

### Sınır: panel yüklenirken yeniden açılırsa
Telefonda sonuç, panel açıkken gelirse sayaç `inert` alanda güncelleniyor. Duyurulması beklenmez; Orca'da ölçülmedi.

## 3. Çözüm seçenekleri (B5-1 ve B5-2)

Seçenekler depo dışı kopyada Orca ile denendi. Her satır 3 hızlı (0,15 sn) ve 3 yavaş (2 sn) yanıtlı oturum.

| Seçenek | Sonuç okuması | Yükleme okuması | Gezinirken sayı |
|---|---|---|---|
| Bugünkü kod | yalnızca sayı değişince | yok | 1 kez |
| A. İlk önerim: ayrı bölge, yükleme hemen | her seferinde | yavaşta her seferinde; **hızlıda tutarsız** ve gereksiz | ilk 5 sn **2 kez** (3/3) |
| B. Yalnızca `plp-count` yenilenir | her seferinde | yok | ayrıca ölçülmedi |
| **C. Önerim: B + 1 saniyeyi geçen yüklemede "جارٍ التحميل…"** | her seferinde | yavaşta her seferinde, hızlıda yok | **1 kez** (3/3) |

### Önerilen davranış (C)
1. Sonuç geldiğinde sayı aynıysa `plp-count` içindeki metin yeni bir düğümle yenilenir. Orca'nın yineleme filtresi için bir artı bir denemede bölünmez boşluk eklenir.
2. Yükleme 1 saniyeyi geçerse mevcut "جارٍ التحميل…" metni ayrı bir gizli bölgede duyurulur, yükleme bitince kaldırılır.
3. Ürün bölümüne `aria-busy` eklenir. Duyuru bölgeleri bu bölümün **dışında** kalır.

Yükleme bölgesinde `role="status"` yerine `aria-live="polite"` öneriyorum. Boş `role="status"` bölgesi Orca'da gezinirken "statusbar" diye okunuyor; `aria-live` ile okunmadı (3/3) ve duyuru çalıştı. B4 bölgesinde de aynı ek okuma var; B4 dondurulduğu için **dokunulmadı**, bilginize sunuyorum.

### Adayın durumu
- Taslak fark: `B5_ADAY.diff`. Uygulanmadı, yalnızca fikir vermesi için.
- `role="status"` kullanan ilk biçimi depo dışı kopyada mevcut testlerin tümünden geçti: Playwright 178 başarılı / 38 atlandı, web birim 615 başarılı.
- `aria-live` kullanan son biçimi Orca ve DOM ölçümünden ve tip denetiminden geçti; tam test takımı onunla **tekrarlanmadı**.

### Yan etkiler
- Sıralama değişiminde ve geri tuşunda da sayı okunur (öncesinde sessizdi).
- Aynı filtre yeniden uygulanırsa istek gitmediği için yine sessiz kalır.
- Bölünmez boşluk yalnızca Orca için kanıtlı; B4-A3 riski buraya da taşınır.
- `aria-busy` bazı okuyucularda ürün bölümünün yükleme sırasında farklı okunmasına yol açabilir; bilinmiyor.
- 1 saniye eşiği bir ürün tercihi; ölçülmüş bir en iyi değer değil.

## 4. Diğer bulgular için öneriler

| Bulgu | Öneri | Yan etki / risk | Dosyalar |
|---|---|---|---|
| B5-3 | Boş sonuç kutusunu da yüklenirken soluklaştırmak | küçük görsel değişiklik | `ListingView.tsx` |
| B5-4 | Sıralama menüsüne (ve kanıtlanırsa etiketlere) bekleyen sorguyu vermek; menü yeni seçimi hemen gösterir | etiketler için "ekrandaki" ile "istenen" sorgu ayrılmalı; etiket odağı mantığı etkilenebilir | `ListingView.tsx`; gerekirse `SortSelect.tsx`, `ActiveFilters.tsx` |
| B5-5 | Hata kutusu: başlık, `role="alert"` veya odak, "yeniden dene" düğmesi | yeni metin gerekebilir; liste ekranda kalsın mı kararı mimari | `category.tsx`, `collection.tsx`, olası dil katalogları |

## 5. Test planı

Yeni dosya: `apps/web/e2e/filter-results-a11y.spec.ts`. B4 test dosyasına ve mevcut testlere dokunulmaz. Yanıtlar testin elinde tutulur, süre Playwright saatiyle ilerletilir; gerçek bekleme eklenmez.

| No | Test | Bugünkü kodda |
|---|---|---|
| T1 | Aynı sayı (fiyat 1 → 2): bölgeye yeni düğüm eklenir | düşmeli |
| T2 | Art arda iki aynı sonuç: metinler birebir aynı değil | düşmeli |
| T3 | Sıralama ve geri tuşu: sayı yenilenir | düşmeli |
| T4 | Boş → başka boş sonuç: sayı yenilenir | düşmeli |
| T5 | Sayı değişince yalnızca tek değişim (çift duyuru yok) | geçmeli |
| T6 | İlk açılışta duyuru yok, yükleme bölgesi boş | bölge olmadığı için düşer |
| T7 | Yüklenirken `aria-busy=true`, bitince `false` | düşmeli |
| T8 | 1 saniyeden kısa yüklemede yükleme metni yok; geçince var, bitince kalkar | düşmeli |
| T9 | Yüklenirken ikinci filtre: tek sonuç duyurusu | düşmeli (sayı aynıysa) |
| T10 | Duyuru bölgeleri `aria-busy` bölümünün dışında | düşmeli |
| T11 (B5-3) | Boş kutu yüklenirken soluk | düşmeli |
| T12 (B5-4) | Filtre sonra sıralama: adreste **ikisi de** var, menü yeni seçimi gösterir | düşmeli |

"Düşmeli" sütunu DOM ölçümlerine dayanan beklentidir; testler henüz yazılmadı.

**Negatif kontroller** (depo dışı kopyada, her biri 10 tekrar):

| Bozma | Düşmesi beklenen |
|---|---|
| Aynı sayıda yenilemeyi kaldırmak | T1, T3, T4 |
| Bölünmez boşluğu kaldırmak | T2 |
| Her sonuçta yenilemek (sayı değişse de) | T5 |
| İlk açılışta duyurmak | T6 |
| `aria-busy` kaldırmak / hep açık bırakmak | T7 |
| Eşiği sıfırlamak / metni kaldırmamak | T8 |
| Bölgeyi ürün bölümünün içine taşımak | T10 |
| Sıralamayı eski sorgudan kurmak | T12 |

Sonrasında: 100 tekrar, mevcut filtre testleri, `pnpm verify` ve gerçek derlemede Orca ölçümü.

## 6. Kapsam

| Dosya | Paket 1 | Paket 2 | Paket 3 |
|---|---|---|---|
| `apps/web/app/components/plp/ListingView.tsx` | evet | evet | hayır |
| `apps/web/e2e/filter-results-a11y.spec.ts` (yeni) | evet | evet | evet |
| `SortSelect.tsx`, `ActiveFilters.tsx` | hayır | gerekirse | hayır |
| `routes/category.tsx`, `routes/collection.tsx` | hayır | hayır | evet |
| `packages/i18n` dil katalogları | hayır | hayır | yeni metin onaylanırsa |

`FilterPanel.tsx`, `filter-a11y.spec.ts`, `modal-focus.ts`, D-39 dosyaları ve `RISK_REGISTER.md` hiçbir pakette yok.

## 7. Önerilen sıra

1. **Paket 1 — B5-1, B5-2, B5-3:** duyuru, `aria-busy`, boş kutu. Asıl B5 kapsamı.
2. **Paket 2 — B5-4:** seçim kaybı. Ayrı onay ve ayrı fark; önce etiketlerdeki risk ölçülür.
3. **Paket 3 — B5-5:** hata ekranı. Önce ürün kararı gerekir.

Kullanıcıya etkisi bakımından Paket 2 daha ciddi. Önce onu isterseniz sıra değişebilir; paketler birbirine bağlı değil, ama ikisi de `ListingView.tsx` dosyasına dokunur.

## 8. Sizden beklenen kararlar

1. **Çözüm:** C seçeneği uygun mu? (Önerim: evet.)
2. **Yükleme duyurusu:** 1 saniye eşiğiyle mi, hiç olmasın mı? (Önerim: 1 saniye.)
3. **Boş kutunun soluklaşması (B5-3)** Paket 1'e girsin mi? (Önerim: evet.)
4. **B5-4 (filtre kaybı):** B5 içinde Paket 2 olarak mı, ayrı bir iş olarak mı?
5. **B5-5 (hata ekranı):** şimdi mi, sonra mı? Bugünkü "حدث خطأ" metni yeterli mi, yeni metin istiyor musunuz?
6. **Uygulama izni:** Paket 1 için `ListingView.tsx` ve yeni `filter-results-a11y.spec.ts`.

## 9. Yöntem ve sınırlar

- **DOM ölçümü:** deponun mevcut derlemesi, telefon (Pixel 7 öykünmesi, 13 senaryo) ve masaüstü (12 senaryo); her senaryo bir kez.
- **Orca 46.1:** Linux, Chromium, masaüstü görünümü, gerçek tuş olayları; konuşma Orca günlüğünden okundu, ses dinlenmedi.
- **Geçersiz sayılıp tekrarlanan koşular:** iş listesi hatası yüzünden ilk matris, ekran kilidi yüzünden 9 koşu, eski sunucu yüzünden 9 koşu.
- **Kopyadaki hata:** ilk kopyada `.gitignore` eksikti ve hidrasyon uyuşmazlığı vardı; değiştirilmemiş kod da aynı 22 testte düştü. Depoda bu sorun yok. A ve B satırları bu kopyada, "bugünkü kod" deponun gerçek derlemesinde, C düzeltilmiş kopyada ölçüldü. "Bugünkü kod" iki ortamda da aynı sonucu verdi.
- **B4 için ek kontrol:** B4 v2 ölçümleri de benzer bir kopyada yapılmıştı. Deponun gerçek derlemesinde 3 koşu tekrarladım: 6 Enter'da 6 duyuru, 3/3. B4 kaydı değişmiyor.

**Doğrulanmayanlar:** NVDA, JAWS, VoiceOver, TalkBack; gerçek cihaz; Safari ve Firefox; telefon görünümünde ekran okuyucu.

## 10. Açık riskler

- B4-A1…A4 açık.
- Orca sonuçları diğer okuyuculara genellenemez; B5 uygulansa bile bu testler yapılmadan "tamamen kapandı" sayılmamalı.
- B5-4 ve B5-5 şu an kullanıcıyı etkiliyor ve açık.
- Ölçümler demo verisiyle yapıldı; gerçek API gecikmesi bilinmiyor.

## 11. Koruma kontrolü

Ağaç hash'leri başlangıçla aynı (`node_modules`, `.git`, `mystore`, derleme çıktıları hariç). `git status` aynı 32 kayıt, HEAD `810359e`, stage 0, stash 0. Geçici kopya silindi, başlattığım programlar durduruldu.
