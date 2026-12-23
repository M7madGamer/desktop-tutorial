# PB-R4 ve PB-R5 Nihai Raporu (insan incelemesi için)

Tarih: 2026-12-23. "A5" = bu görevden önceki sürüm; "yeni" = çalışma ağacındaki son hal. HEAD `810359eed70c47a1d4d75253f16f1a2aed7e7683`. Commit, stage, push, merge, deploy ve M3 yok.

## 0. Özet

- PB-R4 donmaları giderildi; bunun bedeli, geride kalan okuyucuda artık sınırlı bir log kaybı olması.
- PB-R5: güvenli teşhis alanları eklendi.
- **Performans ölçümü tamamlanmadı ve geçersiz. Yeni sürüm için dört eşiğin hiçbirinde karar yok.** Eksik veri, doygunluk eşiğinin aşılabileceğine işaret ediyor (§9).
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

**Dikkat:** Docker'ın varsayılan durdurma süresi 10 sn'dir. Bu durumda `SIGKILL` 11 sn'lik sınırdan önce gelir. Dağıtımda süre en az 15 sn yapılmalı veya sayaç kısaltılmalı.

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

Son değişikliklerden sonra yeniden koşuldu, **çıkış 0**: api 228/228 (19 dosya, veritabanı testleri dahil), web 615, money 147, contracts 47, i18n 44, ui 12, config 12; Playwright 123 geçti, **25 atlandı**.

## 9. Performans: eksik ve geçersiz

Yöntem değiştirilmedi (A = önceki PB'deki eski kopya, B = yeni kaynak + yalnız ölçüm kancası). Sonuç:

- Hücre koşuları **43/60**'ta durdu (`cells-sat10-A-4: server did not start`).
- Bellek koşusu ilk denemede aynı hatayla durdu: **0/6**.
- Muhtemel neden port çakışmasıdır: sunucu yaklaşık yarım saniyede çıktı, `stderr` boştu, iki koşu da port doluyken "api listening" yazan eski A kopyasıydı ve 42800 geçici port aralığındadır. **Kanıtlanmadı.**
- Kuralınız gereği kendiliğimden tekrarlamadım.

| Eşik | Karar | Eksik veriden ön döküm (her hücrede ilk 3 tekrar) |
|---|---|---|
| p95, 200/sn: B−A ≤ max(%5, 1 ms) | **YOK** | A 4,10 / B 3,32 ms |
| Doygunluk: düşüş ≤ %10 | **YOK** | A 3607 / B 3226 istek/sn: **−%10,6, sınırın üstünde** |
| Olay döngüsü p99, 200/sn: B−A ≤ 5 ms | **YOK** | A 11,66 / B 11,60 ms |
| RSS artışı < %5 | **YOK** | ölçüm yok |

Ek uyarı işareti: `sat50`'de p95 A 23,8 [23,3–24,5] ms, B 36,5 [28,2–36,8] ms; olay döngüsü p99 27,5 ve 39,0 ms; aralıklar örtüşmüyor. Doygunluk hücreleri gürültülü. Olası etkenler (her satırda ek alan, dosyaya yazmada satır başına tampon, beklenmeyen hatada konum ayıklama) **ayrı ayrı ölçülmedi**.

İstek başına log: 1526 bayta karşı 368 bayt (önceki turda B 242 bayttı).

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

1. **Performans ölçümü baştan koşulsun mu?** Önerim: evet, aynı yöntemle, yalnız ölçüm portu geçici aralığın dışına alınarak. Bu bir yöntem ayrıntısı değişikliğidir, onayınız gerekir. Sonuç alınmadan yeni sürümü kabul etmemenizi öneririm.
2. **Sınırlı çıkış mı, teslim garantisi mi?** Geride kalan okuyucuda artık log kaybediliyor.
3. 10 sn, 1 sn, 5 sn ve 8 MB değerleri; Docker durdurma süresi.
4. `logDestination.ts` ve `codeLocation.ts` güvenlik incelemesi. `codeLocation.ts` yığın metnini bellekte okuyor; bu, "`err.stack` hiç okunmasın" şeklindeki önceki kararınızla **çelişiyor**. PB-R5'te istediğiniz kontrollü konum için yaptım; kabul etmezseniz konum alanı kaldırılmalı.
5. PB-R5 alan kümesinin yeterliliği.
