# M3 Aktarım — `pnpm verify` Düzeltmesi ve Temiz Klon Doğrulaması

> Tarih: 2026-12-22 · Hazırlayan: kodlama asistanı (insan incelemesi değildir)
> Sahip onayları (2026-12-22): temiz klon kurulumu ve doğrulaması (Aşama 8–9), teşhis doğrulaması (seçenek a), kalıcı düzeltme, temiz klonda düzeltme doğrulaması, düzeltmenin aktarım dalına hazırlanması.
> Bu rapor bir kayıttır; hiçbir kararı değiştirmez. Commit, push, merge veya PR yapılmadı (rapor yazıldığı anda).

## 1. Özet

- Aktarılan 326 dosya kaynakla bayt bayt aynıydı; aktarım bütünlüğü sorunu yoktu.
- Temiz bir klonda `pnpm verify` **lint adımında 413 hata** verdi. Neden: `verify` betiği lint'i, React Router'ın üretilmiş tiplerini oluşturan adımdan **önce** çalıştırıyordu.
- Düzeltme: kök `package.json`'daki `verify` betiğinin başına tip üretimi eklendi (tek satır).
- Düzeltilmiş betik, tiplerin **hiç bulunmadığı** yeni bir temiz klonda, elle hiçbir adım atılmadan baştan sona geçti.
- `apps/web/e2e/filter-focus.spec.ts:81` testi **aralıklı (flaky)** başarısız oluyor (20 denemede 1). Düzeltilmedi; ayrı teknik borç olarak kaydedildi (§6).

## 2. İlk temiz klondaki 413 lint hatası

| | |
|---|---|
| Ortam | Yeni klon: `import/souq-al-sham-initial` (`2e740f78…`), `pnpm install --frozen-lockfile` başarılı (kilit dosyası değişmedi) |
| Komut | `pnpm verify` (eski betik) |
| Sonuç | Çıkış kodu 1. `format:guard` geçti; **`lint` 413 hata, 0 uyarı**; zincir durdu (lint:boundaries, typecheck, testler, build, Playwright çalışmadı) |
| Hatalar | Yalnız tip bilgisine dayalı `@typescript-eslint/no-unsafe-*` kuralları; 14 dosyada: 11 rota dosyası (`apps/web/app/routes/*.tsx`) ve bu rotaları içe aktaran 3 test dosyası |

## 3. Neden: React Router typegen sıralaması

- Rota dosyaları `import type { Route } from "./+types/<rota>"` kullanır. Bu tipleri React Router `react-router typegen` ile `apps/web/.react-router/types/` altına **üretir**.
- `apps/web/.react-router/` üretilmiş dosya olduğu için `.gitignore` kapsamındadır ve aktarılmadı (doğru).
- Eski betik sırası: `format:guard → lint → lint:boundaries → typecheck → test → build → test:e2e`. Tip üretimi yalnız `apps/web`'in `typecheck` betiğinde (`react-router typegen && tsc …`) ve lint'ten **sonra** çalışıyordu.
- Kaynak depoda `apps/web/.react-router/types` önceki çalıştırmalardan kaldığı için sorun görünmüyordu. Kusur, M2.5'te yazılan `verify` betiğindeydi; aktarımla ilgili değildi.
- **Teşhis doğrulaması:** aynı temiz klonda yalnız `pnpm --filter @souq/web exec react-router typegen` çalıştırıldı (17 dosya, hepsi yok sayılan `.react-router/` altında) ve `pnpm verify` yeniden çalıştırıldı → çıkış kodu 0; bütün adımlar geçti.

## 4. Düzeltme (tek satır)

```diff
-    "verify": "pnpm format:guard && pnpm lint && pnpm lint:boundaries && pnpm typecheck && pnpm test && pnpm build && pnpm test:e2e"
+    "verify": "pnpm --filter @souq/web exec react-router typegen && pnpm format:guard && pnpm lint && pnpm lint:boundaries && pnpm typecheck && pnpm test && pnpm build && pnpm test:e2e"
```

| | Önce | Sonra |
|---|---|---|
| `package.json` SHA-256 | `3b0af8b129422f9c425eaa5494a42dd475f4f473f220aa0660659e289d56ed51` | `22ea1ad3a147138fa3112b722e531c63ac21a84fffa714cf0945fb7aa05e6d81` |
| Boyut | 1 048 bayt | 1 101 bayt |

- Yeni betik, bağımlılık, sürüm değişikliği yok; `pnpm-lock.yaml` değişmedi (`48c110ae…`). Mevcut adımların sırası ve kapsamı korunuyor; yalnız başa tip üretimi eklendi.

## 5. Doğrulamalar

### 5.1 Kaynakta (düzeltilmiş betik)
- Tip üretimi ilk adım olarak çalıştı; lint, sınırlar, typecheck, birim testleri ve build geçti.
- Playwright: 122 geçti, **1 başarısız** (`filter-focus.spec.ts:81`, §6), 25 atlandı → çıkış kodu 1.
- Sınır: kaynakta `.react-router/` zaten vardı; bu çalıştırma "tipler yokken" durumunu kanıtlamaz.

### 5.2 Yeni temiz klonda, tipler başlangıçta yokken (asıl kanıt)

| | |
|---|---|
| Ortam | Yeni ve boş klasöre `import/souq-al-sham-initial` (`2e740f78…`) klonu; yalnız yeni `package.json` kopyalandı |
| Ön kontrol | `apps/web/.react-router/` **yok**; fark yalnız onaylı tek satır; `pnpm-lock.yaml` ve diğer 324 izlenen dosya manifestle aynı |
| Kurulum | `pnpm install --frozen-lockfile` — çıkış 0, kilit dosyası değişmedi |
| Doğrulama | `pnpm verify` (typegen elle çalıştırılmadı) — **çıkış 0**, 2 dk 39 sn |

| Adım | Sonuç |
|---|---|
| typegen (yeni ilk adım) | 17 tip dosyası üretildi |
| format:guard | Geçti (38/38 legacy, yeni sorun yok) |
| lint | Geçti — 0 hata |
| lint:boundaries | Geçti — ihlal yok (218 modül, 559 bağımlılık) |
| typecheck | Geçti — 8/8 paket |
| Birim testleri | web 615/615, money 133/133, contracts 47/47, i18n 44/44, ui 12/12, config 12/12, api 84 geçti |
| **Atlanan birim testleri** | **4** — `apps/api/test/db.integration.test.ts`; yalnız `TEST_DATABASE_URL` tanımlıysa çalışır, ortamda PostgreSQL yok. Bu testler hiçbir ortamda çalıştırılmadı |
| build | Geçti — web, api, admin |
| Playwright | 123 geçti, 0 başarısız, **25 atlandı** (cihaza özel koşullu atlamalar; Chromium kurulu, tarayıcı eksikliğinden atlama yok) |

Git durumu: HEAD ve index değişmedi; değişen tek izlenen dosya bilerek kopyalanan `package.json`; yeni dosyalar yalnız yok sayılan klasörlerde (`node_modules/`, `.react-router/`, `build/`, `dist/`).

## 6. Teknik borç: `filter-focus.spec.ts:81` aralıklı başarısızlık — ÇÖZÜLMEDİ

| | |
|---|---|
| Test | `apps/web/e2e/filter-focus.spec.ts:81` — `[desktop]` "desktop filter panel › the apply button keeps focus, with the ring after the keyboard" |
| Belirti | Satır 87 `toBeFocused()` (bekleyerek) geçiyor; satır 88'deki tek seferlik ölçüm odağı `BODY`'de görüyor: beklenen `{ id: "side-apply-price", ring: true }`, gelen `{ id: "BODY", ring: false }` |
| Sıklık | Yalnız bu test 20 kez: **19 geçti, 1 başarısız**. Dosyanın tamamı 5 kez: 69 geçti, 1 başarısız (aynı test) |
| İlk görülme | 2026-12-22, kaynakta düzeltilmiş betikle yapılan tam çalıştırma. Önceki tam çalıştırmaların hepsinde (kaynakta M2 sonu, temiz klonda iki kez) geçmişti |
| Olası neden (analiz edilmedi) | Odak geri yükleme kodu (O1-Focus) ile testin anlık ölçümü arasında zamanlama yarışı |
| Durum | **Düzeltilmedi.** Test kodu değiştirilmedi, atlanmadı, yeniden deneme eklenmedi. Ayrı bir inceleme işi için sahip kararı bekliyor |
| Etki | Yerel `pnpm verify` ve ileride CI aralıklı kırmızı verebilir; ürün davranışında gerçek bir odak kaybı olup olmadığı bilinmiyor |

## 7. Kapsam ve doğrulama sınırları

- **Değişen kod/yapılandırma:** yalnız kök `package.json` (`verify` betiği). Uygulama kodu, testler, kilit dosyası, D-39 belgeleri değişmedi.
- **Kayıt değişiklikleri:** bu rapor (yeni) ve `M3_TRANSFER_MANIFEST.tsv`'de yalnız iki satır (`package.json` güncellendi; bu rapor eklendi).
- **Sınırlar:**
  - `pnpm verify` gerçek CI değildir (bkz. `docs/TRANSFER_NOTES.md` N6).
  - PostgreSQL entegrasyon testleri hiçbir ortamda çalışmadı.
  - Aralıklı test nedeniyle tek bir yeşil çalıştırma, her çalıştırmanın yeşil olacağı anlamına gelmez.
  - Doğrulamalar bu bulut ortamında (Linux, Node 22.23.5, pnpm 10.28.0, Chromium) yapıldı; başka işletim sistemlerinde denenmedi.
