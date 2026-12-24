# Aşama 3A raporu: hazırlık, A/A kalibrasyonu, pozitif kontrol

2026-12-24. **Durum: KISMEN TAMAMLANDI; durma kuralı devreye girdi.** Dosya hedefinde A/A bandı %10'u aştı. Boru A/A'sı ve pozitif kontrol **koşulmadı**. Başarı ölçütü (b) **uygulanmadı**. 3B ve 3C başlamadı. PB-R6 kısmen kapalı kalıyor.

Sonuçlar tek bir paylaşımlı konteynerden ön kalibrasyondur; üretim ortamına genellenemez.

## 1. Sonuç: A/A bantları (ayrı ayrı)

| Hedef | Metrik | sat50 | sat200 | Bant (büyüğü) | %10 kuralı |
|---|---|---|---|---|---|
| dosya | p95 | %10,5 | %7,4 | **%10,5** | **AŞILDI** |
| dosya | olay döngüsü p99 | %6,0 | %7,1 | %7,1 | aşılmadı |
| boru | p95 | | | **ÖLÇÜLMEDİ** | |
| boru | olay döngüsü p99 | | | **ÖLÇÜLMEDİ** | |

Bant: 10 eşleştirilmiş farkın medyanının %95 bootstrap güven aralığındaki en büyük mutlak sınır (koşulardan önce donduruldu; sonuçlardan sonra değiştirilmedi). Aşım 0,5 puandır; kural gereği yine aşımdır. Olay döngüsü p99'un sınır altında kalması p95'i telafi etmez.

## 2. Medyan fark ve güven aralığı (eşleştirilmiş, d = (A2−A1)/A1)

| Hücre | Metrik | Medyan A1 → A2 | Medyan d | %95 GA |
|---|---|---|---|---|
| sat50 | p95 (ms) | 29,4 → 31,1 | +%0,8 | [−3,3 ; +10,5] |
| sat50 | olay döngüsü p99 (ms) | 33,7 → 35,1 | −%1,6 | [−3,6 ; +6,0] |
| sat200 | p95 (ms) | 29,9 → 29,3 | +%0,5 | [−7,4 ; +5,4] |
| sat200 | olay döngüsü p99 (ms) | 33,6 → 34,0 | +%1,1 | [−5,9 ; +7,1] |

İki etiket aynı derlemedir; bu farklar yalnız gürültüdür. İstek/sn, CPU ve RSS satırları `aa-file.analysis` dosyasındadır.

## 3. Tekil koşu dağılımı (güven aralığından ayrı bir şey)

Her satır 20 koşunun tamamı (A1 ve A2 birlikte). Yayılım = (en yüksek − en düşük) / medyan.

| Ölçüm | En düşük | Medyan | En yüksek | Yayılım |
|---|---|---|---|---|
| sat50 p95 (ms) | 25.5 | 30.1 | 34.8 | 31% |
| sat50 olay döngüsü p99 (ms) | 31.6 | 34.3 | 38.3 | 19% |
| sat50 istek/sn | 3175.0 | 3811.2 | 4749.1 | 41% |
| sat200 p95 (ms) | 26.5 | 29.6 | 36.0 | 32% |
| sat200 olay döngüsü p99 (ms) | 29.2 | 33.8 | 39.5 | 30% |
| sat200 istek/sn | 3410.2 | 4114.3 | 4805.6 | 34% |

Tek koşular %19–41 oynuyor; bu yüzden tek bir koşu veya tek bir çift hiçbir sonuca dayanak olamaz. Güven aralığı medyanın belirsizliğidir, bu yayılımın yerine geçmez.

### Tüm tekil değerler

**sat50, p95 (ms)**

| Tekrar | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| A1 | 34.82 | 25.49 | 29.12 | 31.71 | 27.88 | 32.08 | 29.77 | 28.29 | 30.47 | 28.50 |
| A2 | 32.98 | 28.82 | 31.01 | 31.29 | 28.43 | 31.97 | 27.80 | 31.28 | 34.03 | 27.98 |
| d (%) | -5.3 | +13.1 | +6.5 | -1.3 | +2.0 | -0.4 | -6.6 | +10.5 | +11.7 | -1.8 |

**sat50, olay döngüsü p99 (ms)**

| Tekrar | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| A1 | 38.31 | 31.64 | 33.41 | 36.27 | 33.59 | 35.75 | 33.52 | 33.06 | 35.06 | 33.88 |
| A2 | 36.54 | 32.95 | 36.01 | 34.70 | 32.64 | 35.52 | 32.42 | 35.72 | 36.90 | 33.00 |
| d (%) | -4.6 | +4.1 | +7.8 | -4.3 | -2.8 | -0.6 | -3.3 | +8.0 | +5.2 | -2.6 |

**sat200, p95 (ms)**

| Tekrar | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| A1 | 31.77 | 26.50 | 30.15 | 33.57 | 29.29 | 35.96 | 28.94 | 32.35 | 29.56 | 27.06 |
| A2 | 29.63 | 27.07 | 32.57 | 28.74 | 29.05 | 31.70 | 32.41 | 34.11 | 27.36 | 27.55 |
| d (%) | -6.7 | +2.2 | +8.0 | -14.4 | -0.8 | -11.9 | +12.0 | +5.4 | -7.4 | +1.8 |

**sat200, olay döngüsü p99 (ms)**

| Tekrar | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| A1 | 35.78 | 29.20 | 32.54 | 38.47 | 33.33 | 39.45 | 33.65 | 36.01 | 33.51 | 32.15 |
| A2 | 34.01 | 31.28 | 35.88 | 33.11 | 33.91 | 35.98 | 36.31 | 37.55 | 32.52 | 32.31 |
| d (%) | -4.9 | +7.1 | +10.3 | -13.9 | +1.8 | -8.8 | +7.9 | +4.3 | -2.9 | +0.5 |


## 4. Boru / dosya ayrımı
- Sunucu her koşuda stdout'unun türünü bildiriyor; dosya partisinin 40 koşusunda `file`. Uyuşmazlık koşuyu geçersiz sayardı.
- Boru için düzenek hazır: gerçek bir FIFO ve çekirdek 1'de hızlı bir okuyucu. Yalnız sayılmayan deneme koşusunda çalıştığı görüldü (`fifo`).
- **Boru hedefinde sayılan hiçbir ölçüm yok.** Deneme sayıları sonuç olarak kullanılmadı. Yavaş veya duran okuyucu kapsamda değildi.

## 5. Pozitif kontrol
**Koşulmadı** (durma kuralı). Bu yüzden düzeneğin yaklaşık %15'lik bilinen bir etkiyi 10 tekrarla ayırt edip edemediği **bilinmiyor**. 5 saniyelik deneme koşusu bunun kanıtı değildir.

## 6. Yapılan hazırlık
- Referans: `r67/Async` kopyası (A-senkron). Kaynağı A'dan yalnız `logger.ts` içindeki tek satırda farklı; derlenmiş JS yeniden derlemeyle aynı (`.map` dosyaları hariç).
- `r67/B2` ile güncel `apps/api/src` farkı satır satır incelendi: yalnız ölçüm kancası (`ev/b2_vs_current.diff`).
- Yeni, ayrı bir PostgreSQL 16.15 veri dizini (port 55434). Koşular bitince durduruldu.
- Yöntem, sürücü, analiz betiği, üreteç ve derleme koşulardan önce hash'lendi (`ev/frozen.sha`); koşulardan sonra aynı.
- Koşulardan önce 4 kısa deneme koşusu yapıldı; sayılmadı, doygunluk geçerlilik denetimi onlarda uygulanmadı.
- `METHOD_NOTES.md`: koşu sırasında, sonuç analiz edilmeden, bantların ayrı okunacağı açıklaması eklendi. Formül değişmedi.

## 7. Koşu durumu
- 40/40 koşu, 16:50:46 → 17:41:24 UTC arasında başladı. Geçersiz koşu, hata, beklenmeyen veya yarım istek yok (9 453 741 başarılı istek).
- Konteyner yeniden başlamadı (boot_id aynı). Sunucu çekirdeğin %99–100'ünü, üreteçler %20–23'ünü kullandı.
- A-senkron yazımı biriktirmiyor: pencere sonrası log 0,07–0,67 MB, pencere içi 291–439 MB. Tepe RSS 160–181 MB.

## 8. Değişmeyenler
- `pb/` ve `r67/`: 147 080 dosyanın hash'i önce ve sonra aynı.
- Depo: dosya hash'leri aynı; `git status` 15 M / 17 ??, HEAD `810359e`, stage 0, stash 0.
- Commit, push, merge, deploy yok. Geride çalışan süreç yok.
- Yapılmayanlar: toplu yazım prototipi (3B, H1), bellek sınırı ve SIGKILL kayıp ölçümü, `redact` ölçümü.

## 9. Kararınız gereken: ölçüt (b) için seçenekler
Mevcut veriler yeni bir yöntemle yeniden yargılanmamalı; hangi seçenek seçilirse yöntem yeni veriden önce dondurulmalı.

| Seçenek | Artı | Eksi |
|---|---|---|
| 1. Yeni A/A, daha çok tekrar (ör. 20–30 çift) | Aralığın daralması beklenir | Garanti değil; hedef başına yaklaşık 2–3 saat; yeniden başlama riski artar |
| 2. Daha sakin, ayrılmış bir makine | Gürültünün kaynağını azaltabilir | Makine sizin sağlamanız gerekir |
| 3. Ölçütü veya yük tipini değiştirmek (ör. doygunluk yerine kapasitenin altında sabit yüksek hız) | Kuyruk beklemesinin etkisi azalabilir | Farklı bir soruyu ölçer; yeni kalibrasyon gerekir |
| 4. PB-R6'da artık riski kod değiştirmeden kabul etmek | Ek ölçüm yok | Neden bilinmeden kalır |

Önerim 1. Ancak %7 civarındaki bir bant bile %10'luk bir ölçüt için dar bir ayırma gücüdür; bunu karar verirken hesaba katın.

## 10. Dosyalar
- `METHOD.md`, `METHOD_NOTES.md`, `driver.mjs`, `analyze.mjs`, `calc.py`, `gen.mjs`, `preload.mjs`
- `runs/aa-file.jsonl` (koşu başına ham ölçüm), `runs/aa-file.stats.jsonl` (sunucu istatistikleri)
- `raw/` (istek başına gecikmeler, 311 MB; arşivi `ham_gecikmeler.tar.gz`)
- `ev/` (hash kayıtları, konsol, analiz çıktısı, tablolar)
