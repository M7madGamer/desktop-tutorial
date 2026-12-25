# B5 Paket 1 — Uygulama raporu (B5-1, B5-2, B5-3)

Tarih: 2026-12-25. Commit, push, merge ve deploy yapılmadı. B5-4, B5-5 ve B6'ya dokunulmadı.

## 1. Sonuç

- Onayladığınız üç konu uygulandı. `pnpm verify` çıkış kodu 0.
- Yeni testler 100 kez tekrarlandı: 3600/3600 geçti.
- Orca ile gerçek derlemede istediğiniz beş senaryo 3'er koşuda denendi; hepsi beklendiği gibi.
- Yalnızca Orca ile ölçüldü. NVDA, JAWS, VoiceOver, TalkBack ve gerçek cihaz denenmedi (bölüm 8).

## 2. Değişen dosyalar

| Dosya | Değişiklik |
|---|---|
| `apps/web/app/components/plp/ListingView.tsx` | B5-1, B5-2, B5-3 |
| `apps/web/e2e/filter-results-a11y.spec.ts` | yeni; 18 test, telefon ve masaüstünde toplam 36 koşu |

Tüm ağacın hash karşılaştırmasında başka fark yok. `git status` yine aynı 32 satır, HEAD `810359e`, stage ve stash boş. `FilterPanel.tsx`, `filter-a11y.spec.ts`, `RISK_REGISTER.md` ve manifestin hash'leri aynı.

**Davranış**

- **B5-1:** Yeni sonuç geldiğinde sayı aynıysa sayı metni yenilenir, böylece tekrar okunur. Orca bir öncekiyle birebir aynı mesajı atladığı için her ikinci tekrarın sonuna görünmeyen bir boşluk eklenir. Sayı sayfada tek yerde durur.
- **B5-2:** Yükleme 1 saniyeyi aşarsa "جارٍ التحميل…" okunur; sonuç gelince kalkar. Süre her istekte baştan başlar. Ürün bölümü yalnızca yükleme sürerken `aria-busy="true"` olur; iki duyuru bölgesi de bu bölümün dışındadır.
- **B5-3:** Boş sonuç kutusu yükleme sürerken ürün ızgarası gibi soluklaşır (opaklık 0,6).

**Aday diff'ten farklar**

- B5-3 eklendi.
- Tekrar duyurusu artık yüklemenin bitmesine değil, yeni sonucun gelmesine bağlı. Aday sürüm, yükleme sürerken başka kategoriye geçilince eski sayıyı yeniden okurdu.

## 3. Testler

| Adım | Sonuç |
|---|---|
| Yeni testler, orijinal kod | 28 başarısız, 8 geçti |
| Yeni testler, son kod | 36/36 |
| Son kod, 100 tekrar | 3600/3600 |
| `pnpm verify`, son | çıkış 0; Playwright 214 geçti, 38 atlandı, 0 başarısız |
| Birim testleri (verify içinde) | config 12, ui 12, i18n 44, money 147, contracts 47, web 615, API 223 |

- Orijinal kodda geçen 4 test (iki görünümde 8 koşu) mevcut doğru davranışı koruyor: değişen sayının bir kez okunması, başka kategoriye geçiş (iki test) ve ızgaranın soluklaşması.
- Bu tablo testlerin son hâline aittir. İlk adımda, uygulamadan önce, 17 testlik ilk sürüm orijinal kodda 28 başarısız, 6 geçti vermişti. Testler sonradan değiştiği için kanıtı son hâliyle, ayrı bir kopyada orijinal kodla yeniledim.
- 38 atlanan koşu önceden de vardı; yeni dosyada atlanan test yok.

## 4. Yolda çıkan başarısızlıklar

1. **İlk `pnpm verify` başarısız oldu** (210 geçti, 2 başarısız): "her yavaş isteğin kendi 1 saniyesi var" testi, iki görünümde. Neden testteydi: test saati, sayfa zamanlayıcısını kurmadan ilerletiyordu. Ölçümde ikinci istekte zamanlayıcı 24 denemenin 17'sinde geç kuruldu; yükleme işaretini bekleyince 24'te 0. Teste süre değil bu işaret eklendi.
2. **"Geri tuşu" testi ara sıra düştü** (tek başına 150 koşuda 1; negatif kontrollerde de birkaç kez). Test, ilk sonuç ekrana gelmeden geri dönüyor ve iki duyuru bekliyordu; oysa hiç görünmeyen sonuç duyurulmaz. Test artık ilk duyuruyu bekleyip geri dönüyor. Hızlı geri/ileri ayrıca ölçüldü: 270 denemenin 270'inde son sonuç duyuruldu. Bunun kalıcı testi yok.
3. Bu incelemede kodu da sadeleştirdim (tekrar duyurusunu sonucun gelişine bağladım). Eski ve yeni sürüm arasında ölçülebilir bir hata farkı bulmadım; bu bir hata düzeltmesi değil. Bütün negatif kontroller, verify, Orca ve tekrarlar son sürümle yeniden yapıldı.

## 5. Negatif kontroller

Kod atılabilir kopyalarda bilerek bozuldu; her biri 10 tekrar, 360 koşu. Değişiklik yapılmayan kontrol kopyası 360/360 geçti.

| Konu | Bozulan davranış | Başarısız koşu |
|---|---|---|
| B5-1 | aynı sayı tekrar duyurulmuyor | 180 |
| B5-1 | görünmeyen boşluk yok | 20 |
| B5-1 | başka kategorideki aynı sayı da duyuruluyor | 20 |
| B5-1 | her yükleme bitişinde fazladan duyuru | 40 |
| B5-1 | sayfa açılışında duyuru | 258 |
| B5-1 | sayı sayfada iki yerde (çift okuma) | 200 |
| B5-1 | "sayı aynı mı" koşulu kaldırıldı | **0** |
| B5-2 | `aria-busy` yok | 40 |
| B5-2 | `aria-busy` hep açık | 20 |
| B5-2 | yükleme duyurusu hemen | 60 |
| B5-2 | yükleme duyurusu çok geç | 60 |
| B5-2 | süre istekler arasında sıfırlanmıyor | 20 |
| B5-2 | yükleme metni kalkmıyor | 40 |
| B5-2 | duyuru bölgeleri `aria-busy` içinde | 20 |
| B5-3 | boş ekran soluklaşmıyor | 20 |
| B5-3 | boş ekran hep soluk | 20 |
| (mevcut) | ızgara soluklaşmıyor | 100 |

17 bozmanın 16'sı yakalandı. Yakalanmayan tek bozma görünür bir hata üretmiyor: sayı değiştiğinde metin zaten yenileniyor ve yine bir kez okunuyor. Fazladan duyuruyu "her yükleme bitişinde" satırı sınıyor.

## 6. Orca sonuçları

Orca 46.1, gerçek derleme, masaüstü görünümü. Hızlı = 150 ms, yavaş = 2000 ms eklenmiş gecikme.

| Senaryo | Hızlı (3 koşu) | Yavaş (3 koşu) |
|---|---|---|
| Sayı değişiyor | sayı 1 kez | yükleme 1 kez, sonra sayı 1 kez |
| Aynı sayı, art arda iki kez | her seferinde 1 kez | yükleme, sonra sayı; 1'er kez |
| Sıralama değişiyor, sayı aynı | sayı 1 kez | yükleme, sonra sayı; 1'er kez |
| Ürünlerden boş sonuca | sayı 1 kez | yükleme, sonra sayı; 1'er kez |
| Boş sonuçtan başka boş sonuca | sayı 1 kez; kutu soluk | yükleme, sonra sayı; 1'er kez; kutu soluk |

**Koşu başına ham sayım (6 işlem)**

| Koşu | Sayı duyurusu | Yükleme duyurusu |
|---|---|---|
| Hızlı 1 / 2 / 3 | 6 / 6 / 6 | 0 / 0 / 0 |
| Yavaş 1 / 2 / 3 | 6 / 6 / 6 | 6 / 6 / 6 |
| Orijinal kod, hızlı 1 / 2 / 3 | 2 / 2 / 2 | 0 / 0 / 0 |

- **Gezinme (3/3):** Sonuç bir kez duyuruluyor; imleç sayıya gelince orada bir kez daha okunuyor. İkinci bir kopya ve "statusbar" okuması yok. Kişi uygular uygulamaz sayıya doğru gezinirse sayıyı yaklaşık 1 saniye arayla iki kez duyar: biri duyuru, biri kendi gezinmesi.
- **İlk açılış:** Yükleme duyurusu yok (6/6). Orca açılışta ürün sayısını bir kez okuyor; orijinal kodda da aynı (3/3).
- **Kutu opaklığı, yükleme ortasında:** orijinal kodda 1; yeni kodda yavaşta 0,6, hızlıda 0,61–0,63 (geçiş sürerken).

## 7. Açık bulgular (dokunulmadı)

- **B5-4 (yüksek):** Yükleme sürerken sıralama değişirse uygulanan filtre kayboluyor.
- **B5-5 (yüksek):** İstek başarısız olunca liste hata ekranına dönüyor ve Orca bir şey okumuyor; son ölçümlerde de aynı.
- **B4-A1…A4** ve **B6** açık.

## 8. Açık riskler

1. NVDA, JAWS, VoiceOver, TalkBack ve gerçek cihaz testi yok. Orca yalnızca masaüstü görünümünde denendi; telefon görünümü yalnızca otomatik testlerle sınandı.
2. Görünmeyen boşluğun etkisi yalnızca Orca'da biliniyor. `aria-busy`'nin diğer okuyuculardaki etkisi de bilinmiyor.
3. Aynı filtre yeniden uygulanırsa istek gitmez, duyuru da olmaz.
4. Sayısı aynı olan başka bir kategoriye geçişte sayı duyurulmuyor. Bu önceden de böyleydi; kapsam filtre ve sıralama olduğu için değiştirilmedi.
5. Sonuç, telefonda filtre paneli yeniden açıkken gelirse arkadaki sayfa devre dışı olduğundan duyuru duyulmayabilir (ölçülmedi).

## 9. Önerilen durum

B5-1, B5-2 ve B5-3 uygulandı, testlerle ve Orca ile doğrulandı. Diğer okuyucular ve gerçek cihaz denenmediği için kapanış kararı sizindir. Paket 2 (B5-4) için onayınızı bekliyorum.
