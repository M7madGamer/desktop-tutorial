# PB-R4 ve PB-R5 Nihai Raporu (insan incelemesi için)

Tarih: 2026-12-23. "A5" = bu görevden önceki sürüm; "yeni" = çalışma ağacındaki son hal. HEAD `810359eed70c47a1d4d75253f16f1a2aed7e7683`. Commit, stage, push, merge, deploy ve M3 yok.

## 0. Özet

- PB-R4 donmaları giderildi; bunun bedeli, geride kalan okuyucuda artık sınırlı bir log kaybı olması.
- PB-R5: güvenli teşhis alanları eklendi.
- **Performans ölçümü onayınızla yeniden yapıldı: 60/60 hücre, 6/6 bellek koşusu. Dört eşiğin dördü de geçti** (§9). Üç çekinceyle: doygunluk ölçümü çok gürültülü; doygunlukta yeni sürümün olay döngüsü ve p95 gecikmesi daha yüksek (bunlar için eşik yok); A'nın 2 bellek koşusunda birer bağlantı hatası var.
- PB-R4, PB-R5, PB-R6: PARTIALLY CLOSED.

## 1. Backpressure davranışı (`lib/logDestination.ts`)

`stdout` türüne göre iki yol seçilir:

| `stdout` | Yazma | Okuyucu gerideyse |
|---|---|---|
| Boru, soket, terminal | `process.stdout.write` | Satırlar Node kuyruğunda bekler, istekler yanıtlanmaya devam eder |
| Dosya, aygıt | `writeSync` | Çağrı yazma bitene veya hata verene kadar sürer |

- Uygulama `drain` olayını beklemez: log yavaşlığı isteği yavaşlatmaz. Sınır §4'tekidir.
- `process.exit()` bu kuyruğu beklemediği için çıkış yolları önce `flush(süre)` çağırır.
- Dosya yolu eşzamanlıdır: hata vermeden **asılı kalan** bir disk (ör. ağ dosya sistemi) sunucuyu bloklar. Sınanmadı.
- Ölçümler Linux'tadır. Node belgelerine göre borular bazı platformlarda eşzamanlıdır; başka platform sınanmadı.

## 2. Yazma hataları ve kaybın tespiti

| Durum | Davranış | Kayıp nasıl görülür |
|---|---|---|
| Boru koptu (`EPIPE`) veya akış hatası | Yazma kalıcı olarak durur, API çalışır | `stderr`: `log destination cannot be written` (bir kez). **Kaybolan satırlar sayılmaz** |
| Dosyaya yazma hatası (`ENOSPC`, `EFBIG`) | O satır atlanır, sonraki denenir | `stderr` uyarısı. Yazma düzelince `log_lines_dropped` satırı ve sayı. Hiç düzelmezse sayı yazılmaz |
| 8 MB sınırı aşıldı | Yeni satır atılır ve sayılır | Sonraki yazmada `log_lines_dropped` |
| Çıkışta süre doldu | Süreç çıkar | `stderr`: `log lines were not delivered before exit` |
| `SIGKILL` | Bekleyen satırlar kaybolur | **Tespit yok** |

`stderr` de aynı boruya bağlıysa (`2>&1`) uyarılar da kaybolabilir. `stderr` uyarıları sabit metindir, veri taşımaz.

## 3. Süre sınırları

**Normal kapanış (en fazla yaklaşık 11 sn).** 10 sn'lik zorunlu kapanış süresi önceden vardı; değiştirmedim. Üstüne logları göndermek için en fazla 1 sn ekledim. Ölçüm: 11,05 sn, çıkış kodu 1. Bu değerler gerçek barındırma ortamına göre ayarlanmadı.

**Dikkat:** Docker'ın varsayılan durdurma süresi 10 sn'dir. Bu durumda `SIGKILL` 11 sn'lik sınırdan önce gelir. Öneri §14'te; hiçbir ayar değiştirilmedi.

**Ölümcül hata (5 sn).** Önce 1 sn denedim: okuyucu 0,5 ve 3 sn gecikmeli koşuların 6/6'sında ölümcül hata satırı kayboldu (5000 satırdan 400 kaldı). 5 sn ile:

| Okuyucu gecikmesi (3'er koşu) | A5 | Yeni, 1 sn | Yeni, 5 sn |
|---|---|---|---|
| 0,5 sn | 5000 + ölümcül | 400, ölümcül yok | 5000 + ölümcül |
| 3 sn | 5000 + ölümcül | 400, ölümcül yok | 5000 + ölümcül |
| 8 sn | 5000 + ölümcül | ölçülmedi | **400, ölümcül yok** |

5 sn bir yargı kararıdır, en iyileme sonucu değildir. Bekleme süresince (yalnız birikim varsa) hata almış süreç istek kabul etmeyi sürdürebilir; bu sınanmadı.

## 4. 8 MB sınırı

Her yazmadan önce `stream.writableLength > 8 * 1024 * 1024` ise satır atılır ve sayaç artar. Sınır en fazla bir satır aşılabilir. Değer karakter sayısıdır; loglar ASCII olduğunda bayta eşittir.

Gerçek süreç, okuyucu kapalı, 120 000 istek:

| Ölçüt | Takılı okuyucu | Okuyan okuyucu |
|---|---|---|
| Yanıtlanan istek | 120 000 | 120 000 |
| Teslim edilen tamamlanma satırı | 24 145 | 120 002 |
| `log_lines_dropped` toplamı | 95 857 | 0 |
| Hesapta olmayan satır | 0 | 0 |
| RSS (MB) | 323'te sabit | 170'te sabit |

Sınır bellek büyümesini durduruyor, ancak 8 MB metin yaklaşık 150 MB ek RSS'ye mal oluyor.

## 5. Okuyucu ve hedef senaryoları (yeni sürüm)

**Okuyucu hiç okumuyor:** 2000/2000 istek yanıtlandı. SIGTERM sonrası süreç zorunlu süreyle çıktı (kod 1), `stderr` uyarısı yazıldı. Kuyruktaki satırlar kayboldu (176 tamamlanma satırı okunabildi). Kapanış satırları da kayıplar arasında.

**Okuyucu yavaş veya geç:** 6 sn geç okuyan okuyucu (3 koşu, 5000 istek) ve SIGTERM sırasında henüz okumayan okuyucu (3 koşu, 2000 istek): eksik ve bozuk satır 0, çıkış 0. Okuyucu kapanış süresinden sonra dönerse (20 sn) satırlar kayboluyor.

**`/dev/full`:** 200/200 yanıt, SIGTERM ile çıkış 0, `stderr`'de tek uyarı.

**Boyut sınırındaki log dosyası:** 200/200 yanıt, çıkış 0. Dosya boşaltılınca yazma sürüyor ve kayıp sayısı yazılıyor (süreç testi).

**Okuyucu gidiyor:** 2000/2000 yanıt, çıkış 0, uyarı. Sonraki loglar kayboluyor.

**Normal kapanış:** 3 koşu, 2000/2000 yanıt, 2001 tamamlanma satırı, çıkış 0, 14–17 ms.

## 6. A5 ile yeni sürüm, aynı düzenek

| Senaryo | A5 | Yeni |
|---|---|---|
| Geç okuyucu, SIGTERM birikimi, normal kapanış | kayıp 0 | kayıp 0 |
| Okuyucu hiç okumuyor + SIGTERM | 15 sn sonra hâlâ çalışıyor, `SIGKILL` gerekti | zorunlu süreyle çıkıyor |
| Okuyucu 20 sn sonra dönüyor | 17,5 sn'de çıkış, **1998 satır teslim** | 11 sn'de çıkış, **176 satır** |
| `/dev/full` | 0/59 yanıt, SIGTERM yok sayılıyor | 200/200, çıkış 0 |
| Log dosyası boyut sınırında | 37 istekten sonra yanıt yok, SIGTERM yok sayılıyor | 200/200, çıkış 0 |
| Okuyucu gidiyor | API çalışıyor, sessiz | API çalışıyor, uyarı |
| Ölümcül hata, okuyucu >5 sn geride | satırlar teslim | **kayıp** |
| Ölümcül hata, okuyucu hiç okumuyor | süreç asılı | en geç 5 sn'de çıkış |

Sızıntı senaryoları (gerçek PostgreSQL): yeni sürümde 19/19 koştu, A5'te 18 koştu (yanıtsız sorgu senaryosu A5 için harness süre sınırı nedeniyle koşmadı). `stderr` iki sürümde de boş. Port numarası eşleşmeleri zaman damgası ve istek kimliği parçaları çıktı; bağlantı bilgisi sızıntısı görülmedi. Yanıtsız sorguda davranış değişmedi (10 sn zorunlu çıkış).

## 7. Negatif kontrollerin doğrulanması

Yeni testler A5 kaynağında koşuldu: 13 başarısız, 4 geçti. **13 başarısızlığın hepsi davranış kanıtı değildir.**

| Test | A5'te neden düşüyor | Davranış kanıtı mı |
|---|---|---|
| Okuyucu hiç okumuyor + SIGTERM | asılı kalıyor (kabuk borusunda da görüldü) | **Evet** |
| `/dev/full` | yanıt yok, çıkış yok (kabukta da görüldü) | **Evet** |
| Hedef tekrar yazılabilir olunca | zaman aşımı; kabukta 37 istekten sonra donma görüldü | **Evet** |
| Ölümcül hata, okuyucu hiç okumuyor | asılı kalıyor | **Evet** |
| Beklenmeyen hata alanları (4 ortam), beklenen hatada konum | çıktıda alanlar yok | Evet, yalnız **yeni özelliğin yokluğu** olarak |
| Okuyucu gidiyor | yalnız `stderr` uyarısı yok; API zaten çalışıyor | **Hayır** |
| Çağıran olay/servis belirleyemez; her mesajın olay türü var | alan hiç yok | **Hayır** |
| Yabancı dosya çerçevesi atılır | A5'e konan boş yer tutucu yüzünden | **Hayır** |

A5'te geç okuyucuyla çökme testi **geçiyor**: bu bir negatif kontrol değildir. `log-destination.test.ts` A5'te modül olmadığı için koşamaz.

Güvenlik testlerinin gerçekten bir şey yakaladığını mutasyonla sınadım (kopya üzerinde):

| Kaldırılan koruma | Yakalayan test |
|---|---|
| Yalnız bilinen dosyalar | 1 test başarısız |
| Hata mesajı başlığının atlanması | 1 test başarısız |
| Üretimde kısıtlı konum | 1 test başarısız |
| 8 MB sınırı | 1 test başarısız |

"Kullanıcı kodu çalıştırılmaz" testi için mutasyon yapılmadı.

## 8. `pnpm verify`

Son değişikliklerden sonra yeniden koşuldu, **çıkış 0**: api 228/228 (19 dosya, veritabanı testleri dahil), web 615, money 147, contracts 47, i18n 44, ui 12, config 12; Playwright 123 geçti, **25 atlandı**. Performans ölçümü ve rapor güncellemesinden sonra bir kez daha koşuldu: **çıkış 0**, aynı sayılar.

## 9. Performans (tekrar ölçüm, tamamlandı)

A = A0–A5 öncesi özgün kaynak, B = son kaynak; ikisinde de yalnız ölçüm kancası. Önceki denemeye göre ölçüm altyapısındaki tek davranış değişikliği port: 42800 → 28800 (geçici aralık 32768–60999 dışında). Uygulama kaynağı ölçümden önce ve sonra aynı (270 dosyanın hash'i). Karar betiği sonuç görülmeden yazılıp donduruldu. Kapsayıcı ölçüm boyunca yeniden başlamadı.

**Koşular:** hücre 60/60, hata, beklenmeyen yanıt, yarım istek veya sunucu çıkışı 0. Bellek 6/6 tamamlandı; **A tekrar 1 ve A tekrar 2'de birer `ECONNRESET`** var (120 000 istekte 1; pencerenin 156. ve 316. saniyesi). B'nin üç koşusu hatasız. Nedeni incelenmedi. Bu iki koşu atılmadı ve tekrarlanmadı.

### 9.1 Dört eşik

| Eşik | A | B | Fark | Karar |
|---|---|---|---|---|
| p95, 200/sn: B−A ≤ max(%5 A, 1 ms) | 3,58 ms | 3,40 ms | −0,18 ms | **GEÇTİ** |
| Doygunluk: düşüş ≤ %10 | 4053 istek/sn | 4317 istek/sn | B %6,5 yüksek | **GEÇTİ (gürültülü)** |
| Olay döngüsü p99, 200/sn: B−A ≤ 5 ms | 11,60 ms | 11,54 ms | −0,06 ms | **GEÇTİ** |
| RSS artışı, her B tekrarı < %5 | %1,33 / 0,51 / 1,54 | %0,13 / 0,60 / 0,31 | | **GEÇTİ** |

RSS'de karar yalnız B'ye dayanır. A değerleri karşılaştırma içindir ve ilk ikisi yukarıdaki hatalı koşulardandır. Sondaki RSS: A 147–150 MB, B 152–156 MB.

### 9.2 Doygunluk

Eşzamanlılık başına medyan fark (B'nin A'ya göre): sat10 +%2,3, sat50 +%10,0, sat200 +%2,3. Önceki eksik ölçümdeki **−%10,6 tekrar ortaya çıkmadı**. Ancak A'nın kendi tekrarları sat50'de 2736–4712, sat200'de 2887–5025 istek/sn arasında: bu yayılım %10'luk eşikten çok büyük. "Geçti", yöntemin kuralına göredir; yüzde birkaçlık bir gerileme olmadığını göstermez. Doygunluk koşularının hepsi geçerlilik koşulunu sağladı.

### 9.3 Eşiği olmayan, aleyhte bulgu

| Doygunluk hücresi (medyan, A → B) | p95 (ms) | Olay döngüsü p99 (ms) | B'nin yüksek olduğu tekrar (p95; olay döngüsü) |
|---|---|---|---|
| sat10 | 8,05 → 8,06 | 18,3 → 20,3 | 2/5; 5/5 |
| sat50 | 21,9 → 30,2 | 26,9 → 35,1 | 4/5; 5/5 |
| sat200 | 23,8 → 30,9 | 27,5 → 36,0 | 5/5; 5/5 |

Tam yük altında B'nin olay döngüsü ve kuyruk gecikmesi daha yüksek. Sabit yükte (50, 200, 500/sn) benzer fark görülmedi (50/sn'de p95 +0,4 ms). A0–A5 sürümünün önceki PB verisinde de aynı yönde fark vardı (sat50 p95 24,4 → 31,4; sat200 olay döngüsü 28,3 → 33,6 ms). Farklı oturumlar olduğu için bu, farkın R4/R5'ten gelmediğini **kanıtlamaz**. Nedeni ölçülmedi.

İstek başına log: A 1527, B 367 bayt. İstek başına CPU (200/sn): A 0,722, B 0,687 ms.

### 9.4 Önceki geçersiz deneme

İlk deneme 43/60 hücrede `server did not start` ile durmuş, bellek 0/6 kalmıştı; verileri karara katılmadı ve saklandı. Port değişikliğinden sonra hata görülmedi; bu, port çakışması açıklamasıyla uyumludur ama onu kanıtlamaz.

## 10. PB-R5: log satırında neler var

`service`, `event`, `operation`, `msg` (sabit), `requestId`, `route` (şablon), `err` (sınıf, güvenli kod, izinli alanlar) ve `errorLocation` (`dosya:satır:sütun`).

- Konum: üretimde yalnız beklenmeyen hatalarda 1 yer, geliştirmede en fazla 5. Yalnız uygulamanın var olan dosyaları yazılır; yığın metni yazılmaz.
- Üretimde konum derlenmiş `dist/*.js` satırını gösterir.
- Kullanıcıya dönen yanıtta iç ayrıntı yok.
- Girdi işareti testleri (yol, sorgu, başlık, gövde): production ve development çıktısında 0. `DEBUG=*` ile 4 işaret `stderr`'e çıkıyor (Express davranışı, değişmedi).
- Hata mesajı hâlâ loglanmıyor.

## 11. Değiştirilen dosyalar

- **Yeni:** `apps/api/src/lib/{codeLocation, logDestination}.ts`; `apps/api/test/{log-destination, log-diagnostics}.test.ts`
- **Değişen:** `apps/api/src/{app.ts, main.ts, lib/logger.ts, lib/logMessages.ts, lib/processHandlers.ts, middleware/errorHandler.ts}`; `apps/api/test/{log-process.test.ts, fixtures-crash.ts}`; `docs/RISK_REGISTER.md` (yalnız sona ekleme)

Yeni bağımlılık yok. Manifest ve diğer D-39 dosyaları değişmedi.

## 12. Teknik kararlar ve plan dışı noktalar

1. pino'nun varsayılan hedefi yerine kendi hedefimiz: varsayılan hedef `/dev/full`'da log çağrısından dönmüyor, takılı okuyucuda çıkışı engelliyor. Bu, onaylı planda yoktu.
2. `process.exitCode = 0` korundu.
3. Ölümcül hata artık hemen değil, birikim boşalınca (en geç 5 sn) çıkıyor.
4. İki yeni `stderr` uyarısı ve `log_lines_dropped` olayı.
5. Log biçimine yeni alanlar eklendi.
6. Test sırasında iki testin kendi kusurunu düzelttim (olay dinleyicisi geç bağlanıyordu); bir doğrulama ifadesini sürümden bağımsız yaptım.
7. Bellek ölçümünün ilk denemesi geçersizdi (eski işaret dosyası); yeniden koşuldu.

## 13. İnsan incelemesi gereken kararlar

1. **Performans sonucu kabul edilsin mi?** Dört eşik geçti. §9.3'teki doygunluk altı gecikme farkını kabul etmek veya nedenini ayrıca ölçtürmek sizin kararınız.
2. **Sınırlı çıkış mı, teslim garantisi mi?** Geride kalan okuyucuda artık log kaybediliyor.
3. 10 sn, 1 sn, 5 sn ve 8 MB değerleri (değiştirilmedi); Docker durdurma süresi (§14).
4. `logDestination.ts` ve `codeLocation.ts` güvenlik incelemesi. `codeLocation.ts` yığın metnini bellekte okuyor; bu, "`err.stack` hiç okunmasın" şeklindeki önceki kararınızla **çelişiyor**. PB-R5'te istediğiniz kontrollü konum için yaptım; kabul etmezseniz konum alanı kaldırılmalı.
5. PB-R5 alan kümesinin yeterliliği.

## 14. Docker 10 sn – uygulama 11 sn çelişkisi: öneri (uygulanmadı)

Docker varsayılan olarak durdurma sinyalinden 10 sn sonra `SIGKILL` gönderir. Uygulamanın üst sınırı 10 sn zorunlu kapanış + 1 sn log gönderimidir. Yalnız kapanış takıldığında son 1 sn kesilir: bekleyen loglar ve "gönderilemedi" uyarısı kaybolur. Depoda API için Dockerfile veya dağıtım ayarı yok (`docker-compose.yml` yalnız yerel PostgreSQL).

| Seçenek | Ne yapılır | Artı / eksi |
|---|---|---|
| **A (önerim)** | Dağıtım tanımında durdurma süresi 15 sn (`stop_grace_period: 15s`, `docker stop -t 15` veya ortamın karşılığı) | Kod ve ölçülmüş davranış değişmez; 4 sn pay kalır. Her ortamda ayarlanmalı, unutulursa çelişki sürer |
| B | Zorunlu kapanış 10 → 8 sn (toplam yaklaşık 9 sn) | Varsayılan ayarla çalışır; uzun isteklere daha az süre kalır, pay yalnız 1 sn, kod ve test değişir |

Önerim A'dır ve barındırma ortamı seçildiğinde dağıtım kabul koşulu olarak yazılmasıdır. Ortamın süre sınırı 15 sn'ye izin vermiyorsa B yeniden değerlendirilmelidir. Hiçbir ayar değiştirilmedi.
