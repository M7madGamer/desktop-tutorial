# B4 — durum kaydı

**Durum: KISMEN TAMAMLANDI** (proje sahibinin kararı, 2026-12-25)

Bu kayıt depo dışındadır. Depoda hiçbir dosya değiştirilmedi; `RISK_REGISTER.md` güncellenmedi.

## Kabul edilenler

1. İki alan hatalıyken biri düzeltilince yalnızca onun duyurusu kalkar, diğer hata korunur.
2. Duyurunun 5 saniye sonra canlı bölgeden kaldırılması **şimdilik** kabul edildi. Gerekçe: görünür hata mesajı ve alanın erişilebilirlik bağlantısı korunuyor.

## Açık riskler

| No | Risk | Bilinen | Bilinmeyen / kapatmak için gereken |
|---|---|---|---|
| B4-A1 | İlk Enter'da alan açıklaması ve canlı bölge birlikte okunuyor | Orca 46.1 + Chromium'da 3/3 koşuda ölçüldü | Diğer okuyucularda olup olmadığı. Çözüm, yalnızca bölgeye güvenen okuyucularda ilk duyuruyu kaybettirmemeli |
| B4-A2 | İlk 5 saniyede sayfada gezinince aynı mesaj iki kez okunuyor | Orca'da 3/3; 5 saniye sonra 3/3 koşuda bir kez | Diğer okuyucularda olup olmadığı. Süreyi kısaltmak duyurunun okunmadan silinmesine yol açabilir |
| B4-A3 | Bölünmez boşluk yönteminin Orca dışındaki etkisi | Orca'da 6 Enter'ın 6'sında duyuru (3/3 koşu) | Diğer okuyucuların aynı hatayı yeniden duyurup duyurmadığı, boşluğu nasıl ele aldığı |
| B4-A4 | NVDA, JAWS, VoiceOver, TalkBack ve gerçek cihaz testleri yapılmadı | Yalnızca Orca, Linux, masaüstü yan paneli denendi | Bu okuyucularla test; ayrıca Safari, Firefox ve telefon filtre paneli |

Bu risklerin hiçbiri çözülmüş sayılmaz. Orca sonuçları başka okuyuculara genellenemez.

## Korunan kod ve testler

| Dosya | sha256 (ilk 16) |
|---|---|
| `apps/web/app/components/plp/FilterPanel.tsx` | `756726682eba3aa8` |
| `apps/web/e2e/filter-a11y.spec.ts` | `fdfafb771c2ff83c` |

Bu kayıt sırasında test yeniden koşulmadı; kod B4 v2 tesliminden beri aynı. Geçerli sonuçlar `B4_RAPORU_2.md` içindedir (`pnpm verify` çıkış kodu 0).

## Depo durumu (kayıt anında)

- Çalışma ağacı B4 v2 teslimindeki hash'lerle aynı (`node_modules`, `.git`, `mystore` ve derleme çıktıları karşılaştırma dışı)
- HEAD `810359e`, stage 0, stash 0, `git status` aynı 32 kayıt
- B4 değişiklikleri commit edilmedi
- B5 ve B6 başlatılmadı
