# Aşama 3: PB-R6 yüksek yük performansı. Analiz ve öneri planı

2026-12-24. **Yalnız analiz.** Ölçüm koşulmadı; kaynak, test, yapılandırma ve depo raporları değişmedi. PB-R6 **kısmen kapalı** kalıyor. Uygulama için ayrıca onay gerekir.

## 1. Bilinenler (önceki raporlardan; bu turda yeniden ölçülmedi)
- Dört eşik güncel kodda (B2) geçti; doygunluk sonucu gürültülü.
- Tam yükte B2, A'dan yüksek: sat50 p95 16,33 → 25,18 ms, sat200 17,49 → 26,09 ms; olay döngüsü p99 22,68 → 29,95 ve 24,97 → 30,43 ms. 5/5 tekrar. Eşiği yok.
- Log kapatılınca fark büyük ölçüde kayboluyor.
- A'da yalnız log yazımını senkron yapmak farkın büyük kısmını üretiyor.
- A log yazımını biriktiriyor: pencereden sonra 297–340 MB yazıyor, RSS 1,1–1,2 GB. Yani A'nın düşük p95'i kısmen ertelenen iş olabilir.
- Loglama (hazırlama + yazma) CPU'nun yaklaşık %21–25'i; B1, A'dan daha fazla CPU payı kullanmıyor.
- **Neden kanıtlanmadı.** Yazılı tahminlerden P2 tutmadı. B0, A'dan az bayt yazdığı halde p95'i yüksek.

## 2. Bu turda koddan görülenler
- Log hedefi stdout'un türüne göre ikiye ayrılıyor (`lib/logDestination.ts`): dosya ise satır başına `writeSync`; boru veya soket ise `process.stdout` akışı ve 8 MiB sınır.
- Ölçüm sürücüleri (`pb/driver.mjs`, `r67/driver.mjs`) sunucu stdout'unu **dosyaya** bağlıyor (yavaş okuyucu senaryosu dışında). Bu yüzden yük sonuçları dosya yolunu temsil ediyor. **Boru yolu (konteynerde olağan durum) tam yükte A/B olarak ölçülmedi.**
- `r67/B2` kopyası ile depodaki `apps/api/src` yalnız `app.ts` ve `main.ts`'de farklı (ölçüm kancası). Farkın yalnız kancadan ibaret olduğu uygulama öncesinde satır satır doğrulanmalı.
- Her satır `logMethod` kancası, alan politikası, serileştiriciler ve joker yollu `redact`'ten geçiyor.
- Depoda Dockerfile yok; `docker-compose.yml` yalnız yerel PostgreSQL. Üretim log hedefi belli değil.

## 3. İncelenecek dosyalar
| Dosya | Ne için |
|---|---|
| `apps/api/src/lib/logDestination.ts` | yazma yolu, biriktirme, geri basınç |
| `apps/api/src/lib/logger.ts` | satır başına iş, `redact` |
| `apps/api/src/lib/serializers.ts`, `logFields.ts`, `inspect.ts`, `routes.ts` | hazırlama maliyeti |
| `apps/api/src/app.ts` | `pino-http` kurulumu, istek başına nesneler |
| `apps/api/src/main.ts`, `lib/processHandlers.ts` | kapanışta boşaltma (biriktirme eklenirse etkilenir) |
| `apps/api/test/log-*.test.ts` | korunması gereken davranış (ayrıntılı liste uygulama planında) |
| Kurulu `pino`, `pino-http`, `sonic-boom` | salt okuma, sürüm değişmeyecek |
| `pb/`, `r67/` ölçüm klasörleri | dondurulmuş; salt okuma, kopyası kullanılacak |

Olası değişiklik dosyaları (yalnız ayrı onayla): `logDestination.ts`, `logger.ts`, `serializers.ts`, ilgili testler.

## 4. Hipotezler ve çürütme koşulları
| # | Hipotez | Deney (depo dışı kopyada) | Çürür, eğer |
|---|---|---|---|
| H1 | Satır başına senkron yazım tur süresini uzatıyor | B2 + tur başına sınırlı toplu yazım | sat50/sat200 p95 ve olay döngüsü farkı gürültü bandı içinde kalırsa |
| H2 | Boru yolunda davranış farklı | A, B2: stdout boru ile, hızlı okuyucu | boru ve dosya farkları aynıysa (dosya sonuçları genellenebilir) |
| H3 | Fark GC duraklamalarından | GC ve tur süresi zaman çizelgesi (`perf_hooks`) | uzun turlar GC ile örtüşmüyorsa |
| H4 | Hazırlama maliyeti (`redact`, alan politikası) etkili | mikro ölçüm + her parça tek tek kapalı varyant (yalnız teşhis, ürüne önerilmez) | CPU düşse de p95 değişmiyorsa |
| H5 | Yazım biçimi tur başına istek sayısını değiştiriyor | tur süresi ve tur başına istek histogramı | dağılımlar A ve B2'de benzerse |
| H6 | A'nın avantajı libuv iş parçacığı havuzundaki ertelenmiş yazımdan | yalnız A: `UV_THREADPOOL_SIZE` 1 ve 16 | havuz boyutu sonucu değiştirmiyorsa (bu tek başına ertelemeyi çürütmez) |
| H7 | R4/R5 sat50'de küçük ek maliyet getirdi (B1−B0 +2,9 ms) | B0, B1 tekrarı | fark tekrarlanmazsa |

Hipotezler birbirini dışlamaz. Bir tahmin tutmazsa "neden bulundu" denmeyecek.

## 5. Test yöntemi
1. **Ön hazırlık:** ölçüm düzeneğinin kopyası, hash kayıtları, güncel koddan derleme; yöntem ve karar kuralı koşulardan önce yazılıp dondurulur.
2. **A/A kalibrasyonu:** aynı derleme iki etiketle. Gürültü bandı bundan çıkar; önceki doygunluk yayılımı (yaklaşık 2700–5200 istek/sn) bunu zorunlu kılıyor.
3. **Pozitif kontrol:** bilinen küçük bir gecikme eklenen varyant; düzenek bunu göremiyorsa sonuçları kullanılmaz.
4. **Negatif kontrol:** `LOG_LEVEL=silent`, A-senkron.
5. **Teşhis matrisi:** sat50 ve sat200 (+ 200/sn sabit), 10 eşleştirilmiş tekrar, sıra döndürülür, 15 sn ısınma + 60 sn pencere, sunucu tek çekirdekte.
6. **Kayıt:** p50/p95/p99, olay döngüsü p99, istek/sn, CPU/istek, RSS, pencere içi ve sonrası log baytı, düşen satır, hatalar. Ham sonuçların hepsi saklanır.
7. **Kesinti kuralı (önceki kararınız):** geçersiz koşu, çökme veya konteyner yeniden başlamasında durup sorarım; kendi başıma tekrar koşmam. Konteyner bugün 16:30:51 UTC'de yeniden başlamış görünüyor, yani bu gerçek bir olasılık. Partiler 2 saatlik arka plan sınırının altında tutulur.
8. **Çözüm sonrası (ayrı onaydan sonra):** dört eşik yeniden, yavaş/okumayan okuyucu, `/dev/full`, SIGTERM ve SIGKILL kayıp sayımı, `pnpm verify`.

Tahmini makine süresi (koşu başına yaklaşık 80 sn ile): A/A yaklaşık 1 saat; 6 varyant × 2 hücre × 10 tekrar yaklaşık 3 saat; kontroller ve ek hücreler buna eklenir.

## 6. Riskler
- **Ölçüm:** tek paylaşımlı sanal makine; kapalı döngü doygunlukta p95 büyük ölçüde kuyruk beklemesidir; gürültü küçük iyileşmeleri gizleyebilir.
- **Sonuç:** neden yine kanıtlanamayabilir.
- **PB-R4 ile çatışma:** toplu veya ertelenmiş yazım, SIGKILL'de kaybolan satırları artırabilir ve bellek sınırını etkiler.
- **Güvenlik:** `redact` veya alan politikasında hızlandırma, hassas veri sızması riski taşır; davranış testleri aynen geçmeli.
- **Yanlış hedef:** A'ya yetişmek, A'nın sınırsız bellek biriktirmesine yetişmek anlamına gelebilir.
- **Kanıt kalıcılığı:** `pb/` ve `r67/` (toplam yaklaşık 3,2 GB) scratchpad'de; temizlenirse önceki düzenek kaybolur.

## 7. Gerekli kararlar
1. **Başarı ölçütü** (tam yük için eşik yok). Seçenekler: (a) A'nın %10'u içinde; (b) A-senkron'un %10'u içinde ve RSS sınırlı; (c) kod değiştirmeden artık riski kabul etmek. Önerim (b): aynı yazım zamanlamasıyla karşılaştırır. A/A bandı %10'dan genişse ölçüt yeniden konuşulmalı.
2. **Log kaybı ödünleşimi:** küçük ve sınırlı bir toplu yazım tamponunun prototipine izin var mı? (Ürüne alınması ayrı karar.)
3. **Hazırlama optimizasyonu:** `redact`/alan politikası değişikliği kapsamda olsun mu? Önerim: yalnız teşhiste ölçülsün; değişiklik önerisi gelirse güvenlik incelemesiyle ayrıca.
4. **Üretim log hedefi:** boru mu (konteyner), dosya mı? Bilinmiyorsa ikisini de ölçmeyi öneriyorum.
5. **Ölçüm ortamı:** bu konteyner (sınırlamalarıyla) yeterli mi?
6. **Rapor yeri:** bu plan ve sonraki raporlar `docs/reports/` altına yazılsın mı? Ağacı korumak için şimdilik depo dışında.

## 8. Önerilen sıra
3A: hazırlık, A/A ve pozitif kontrol → rapor, dur.
3B: teşhis matrisi (H1–H7) → rapor ve çözüm önerisi, dur.
3C: onaylanan çözümün uygulanması ve doğrulanması.

İlk onay olarak yalnız **3A** öneriyorum: depo dosyası değişmez.
