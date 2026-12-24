# Etiket kaldırma için kalıcı gerileme testi (2026-12-24)

İnsan incelemesi bekliyor. Commit, push, merge, deploy ve M3 yok.

**Ekran okuyucu doğrulaması hâlâ yapılmadı.** Sonuçlar yalnız Chromium'daki etkin öğeye ve `:focus-visible` durumuna dayanır.

## Değişen dosya

Yalnız `apps/web/e2e/filter-focus.spec.ts` (kaynak hash karşılaştırmasıyla doğrulandı). `FilterPanel.tsx` ve `ListingView.tsx` düzeltmelerine dokunulmadı.

"İki etiketten ilkini kaldırma" ve "sonuncusunu kaldırma" testlerine şu denetim eklendi: Enter'dan önce kalacak etiketin adı alınıyor; **eski (odaktaki) etiket sayfadan kalktığı anda** odağın o adlı etikette olduğu ve halkanın göründüğü doğrulanıyor.

Kalan etiket yeni bir öğe değil: etiketler sabit anahtarla çizildiği için aynı DOM öğesi olarak duruyor. Bu yüzden ölçüm anı eski etiketin kalktığı andır.

Var olan doğrulamalar aynen duruyor. Bekleme süresi uzatılmadı, test atlanmadı. "Tek etiketi kaldır", "tümünü temizle" (odak araç çubuğuna gider) ve tıklama testleri değişmedi.

## Sonuçlar

| Kontrol | Sonuç |
|---|---|
| Negatif kontrol: eski `ListingView.tsx` (depo dışı kopya) | **40/40 başarısız** (2 test × masaüstü ve mobil × 10); hepsinde o anda odakta etiket yok (`label: null`) |
| Güncel kod, tekrar | **400/400 geçti** (her test her görünümde 100 kez) |
| `pnpm verify` | **Çıkış 0**: config 12, ui 12, i18n 44, money 147, contracts 47, web 615, API 223; Playwright 123 geçti, 25 atlandı |

Not: negatif kontrolün ilk denemesi test çalıştırmadan düştü (kopyada `react-router-serve` komutu bulunamadı); `npx` ile yeniden çalıştırıldı. Tablodaki sonuç ikinci çalıştırmadır.

## Açık kalanlar

- Ekran okuyucu davranışı denenmedi.
- Fiyat alanı (Enter) ve mağaza kutusu testleri hâlâ eski kontrol sırasını kullanıyor; `FilterPanel` için anlık denetim yalnız "apply" testinde.
- `docs/reports/FILTER_FOCUS_FIX_REPORT.md` içindeki "ListingView düzeltmesinin kalıcı testi yok" cümlesi artık geçerli değil. Bu turda başka dosya değiştirme izni olmadığı için düzeltmedim.
