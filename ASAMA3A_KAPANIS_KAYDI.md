# Aşama 3A kapanış kaydı (PB-R6)

Kayıt tarihi: 2026-12-24 (UTC). Sahibin kararı: **4. seçenek**.

## Karar
PB-R6'daki mevcut performans riski **şimdilik, kod değiştirmeden kabul edilmiştir**. Bu, sorunun çözüldüğü veya performans farkının önemsiz olduğu anlamına **gelmez**. **PB-R6 KISMEN KAPALI kalır.** İç neden kanıtlanmamıştır.

Kabul edilen risk, son doğrulamada görülen fark (A → B2, tam yük, 5 tekrarın medyanı; `PB_RISK_B2_VERIFICATION_REPORT.md`):

| Yük | p95 (ms) | Olay döngüsü p99 (ms) |
|---|---|---|
| sat50 | 16,33 → 25,18 | 22,68 → 29,95 |
| sat200 | 17,49 → 26,09 | 24,97 → 30,43 |

## 3A sonucu
| Madde | Kayıt |
|---|---|
| Dosya hedefi, p95 A/A bandı | **%10,5** (sat50; sat200 %7,4). Önceden belirlenen %10 sınırı **aşıldı** |
| Dosya hedefi, olay döngüsü p99 A/A bandı | %7,1 (sat200; sat50 %6,0). Sınırın altında, ama **p95 başarısızlığını telafi etmez** |
| Boru A/A | **Çalıştırılmadı** |
| Pozitif kontrol | **Çalıştırılmadı** |
| Düzeneğin yaklaşık %15'lik etkiyi ayırt etme gücü | **Bilinmiyor** (pozitif kontrol yapılmadığı için) |
| Başarı ölçütü (b) | Uygulanmadı |
| 3B (teşhis matrisi, H1–H7) | **Başlamadı** |
| 3C (üretim kodu) | **Başlamadı** |

Durum: 3A durma kuralıyla sonlandı; kalibrasyon **tamamlanmadı**. Toplu yazım prototipi, bellek sınırı ve SIGKILL kayıp ölçümü yapılmadı.

## İleride yeniden ölçüm için referans
Korunan yer: `/tmp/claude-0/s/073357104978/scratchpad/r17/` (yöntem, sürücü, analiz, ham koşular, gecikmeler, hash kayıtları). Bu kayıt sırasında r17 içinde hiçbir dosya değiştirilmedi; envanteri `r17_referans.sha`.

**Scratchpad kalıcı depolama değildir.** Kalıcı kopya için size gönderilen arşivleri kendi tarafınızda saklayın.

| Dosya | SHA-256 |
|---|---|
| `r17/asama3a_kanit.tar.gz` | `a5e0004792652706319d441d7a9241eadda4fd015c387d279198af51310a5dc4` |
| `r17/ham_gecikmeler.tar.gz` | `e8279b96a6059784116b337605afcd94e096e867099f32ecb6c513332aef1ccf` |
| `r18/asama3a_referans_derleme.tar.gz` | `3eecc16d78d738ae142666bee2c03b79d3e9c72b4e84ac7250124267cc21eb63` |
| `r17/ASAMA3A_RAPORU.md` | `6f8dc3b999bae7816ba33ee107243bd818548925c3199f830eec18a7e6a7f0e2` |
| `r17/METHOD.md` | `8df484bc1dbdbd8218840bb4d9b4af2a4828cbeb2700444974bb89c7c39871d7` |
| `r17/runs/aa-file.jsonl` | `8020e33c4c85851a317d51dabe7f07de5647513c40940a155d511e59e4a09e35` |

Ölçüm ortamı (referans): 4 sanal çekirdek, Intel Xeon @ 2.10GHz, Linux 6.18.44-fc-v5705, Node 22.23.5, PostgreSQL 16.15, paylaşımlı konteyner.

Başka makinede dikkat edilecekler:
- Sürücüde klasör yolu, port (28800 ve 55434) ve çekirdek ataması sabittir. Bunları uyarlamak ve makineyi değiştirmek yeni bir yöntem sürümüdür; veriden önce yeniden dondurulmalı ve A/A yeniden yapılmalıdır.
- Buradaki sayılar başka makinenin sayılarıyla doğrudan karşılaştırılmaz.
- Referans arşivinde `node_modules` yoktur; bağımlılıklar kilit dosyasındaki sürümlerden kurulur.
- `r67/B2` (aday derleme) bu arşivde yoktur; ölçüm anındaki güncel kaynaktan yeniden hazırlanmalıdır.

## Depoda kayıtlı olmayan
Bu karar `docs/RISK_REGISTER.md`'ye **işlenmedi** (D-39 dosyası; bu görev depo dışıdır). Oradaki PB-R6 durumu zaten "PARTIALLY CLOSED"; kabul kararının yazılması ayrı izin gerektirir.

## Kapanış doğrulaması
- Depo: 870 dosyanın hash'i 3A başlangıcıyla aynı; `git status` 15 M / 17 ??, satır satır aynı.
- Dal `docs/v0.4.2-model-review`, HEAD `810359eed70c47a1d4d75253f16f1a2aed7e7683`, stage 0, stash 0.
- Manifest hash'i `c5c13b6e0860e793…` (değişmedi).
- Dondurulmuş yöntem dosyaları (39): OK. `pb/` + `r67/` (147 080 dosya): aynı.
- Çalışan ölçüm, sunucu, veritabanı veya tarayıcı süreci: **yok**.
- Yeni ölçüm, kod/test/yapılandırma/bağımlılık değişikliği, commit, push, merge, deploy, M3: **yok**.
