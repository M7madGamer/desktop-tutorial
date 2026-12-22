# M3 Hazırlık — `docs/` Dışındaki Aday Dosyaların İncelemesi (259 dosya)

> Tarih: 2026-12-22 · Hazırlayan: kodlama asistanı (insan incelemesi değildir)
> Kaynak: `docs/reports/M3_TRANSFER_MANIFEST.tsv` (yeniden üretilmedi), "ADAY" durumundaki `docs/` dışı 259 satır. İnceleme sırasında hiçbir kaynak dosya değişmedi.
> **Yalnız inceleme.** Taşıma, silme, düzenleme, manifest üretimi, commit, push, remote veya GitHub Actions işlemi yok; D-39 dosyalarına dokunulmadı; M3 başlamadı. Bu rapor istenen tek yeni dosyadır. `docs/TRANSFER_NOTES.md` **oluşturulmadı**; İngilizce taslağı bu raporun Ek A'sındadır.

## 1. Sahip kararları (2026-12-22) — kayıt

| # | Karar |
|---|---|
| 1 | `M3_DOCS_REVIEW.md` ve `M3_TRANSFER_DECISIONS.md` **aktarılacak**; `M3_TRANSFER_MANIFEST.tsv` ve `CLAUDE_DIR_CLASSIFICATION.tsv` **aktarılmayacak** (kaynak hazırlık kayıtlarında kalır). Manifest, bütün dosya grupları incelendikten sonra tek seferde güncellenecek |
| 2 | Aktarım notu: hedef `docs/TRANSFER_NOTES.md`, İngilizce, N1–N11 temelli; kök `README.md` ve D-39 dosyaları değişmez; şimdilik yalnız taslak (Ek A) |
| 3 | `.claude/` tamamen hariç; aktarım **açık ve doğrulanmış dosya listesi** üzerinden; hedef `.gitignore` için ayrı öneri (§5); `archive/`, eski `.git`, eski `mystore` klonu ve yedek arşivlerine dokunulmaz |
| 4 | M2 yedeğinin SHA-256 doğrulaması **aktarım ön koşulu** olarak açık; sahip bildirmeden tamamlandı sayılmaz |

## 2. Yöntem

Dosya adına göre karar verilmedi. Her dosya için:
- **İçerik:** kod, yapılandırma ve metin dosyaları okundu; iki PNG görsel olarak açılıp incelendi.
- **Bağımlılık ve kullanım:** dependency-cruiser ile bütün kod grafiği (221 modül) çıkarıldı. 259 adayın 201'i grafikte; **hiçbir yerden kullanılmayan (öksüz) kod dosyası yok** — 13 rota dosyası `routes.ts`'ten, testler ve yapılandırmalar giriş noktası olarak ayrıca doğrulandı. Grafikte olmayan 58 dosya (yapılandırma, JSON, CSS, HTML, kilit dosyası, fikstürler, PNG, belge, Python) tek tek incelendi.
- **Güncellik:** testlerin hepsi 2026-12-22 `pnpm verify` çalıştırmasında geçti (Playwright'taki `test.skip` satırları cihaza özel koşullu atlamalar; `apps/api/test/db.integration.test.ts`'teki 4 test veritabanı yokken atlanıyor — bu ortamda hiç çalışmadı; `.only` yok).
- **Güvenlik:** anahtar/token desenleri (AWS, GitHub, Google, OpenAI, Slack, PEM, JWT) — **bulunmadı**; gizli isimli atamalar — bulunmadı; telefon/e-posta — yalnız testlerde `@shop.example` sahte adresleri; yerel mutlak yollar — yalnız `.gitignore` (`/mystore/`), `packages/config/eslint.mjs` (`mystore/**` yok sayma) ve `spikes/ssr/RESULT.md` ("scratchpad" sözcüğü); `TODO/FIXME/console.log` kalıntısı yok; büyük ikili dosya yalnız iki PNG.
- **Referanslar:** belgelerden ve koddan gelen atıflar kontrol edildi (ör. `verification/` → `TESTING_STRATEGY.md`).

## 3. Kategori dağılımı

| Grup | Dosya | AKTARILMALI | AKTARILMAMALI | KARAR GEREKLİ |
|---|---|---|---|---|
| `apps/web` | 134 | 132 | **2** (`pdp/*.png`) | 0 |
| `apps/api` | 24 | 24 | 0 | 0 |
| `apps/admin` | 7 | 7 | 0 | 0 |
| `packages/config` (20 fikstür dahil) | 27 | 27 | 0 | 0 |
| `packages/money` | 22 | 22 | 0 | 0 |
| `packages/i18n` | 16 | 16 | 0 | 0 |
| `packages/contracts` | 10 | 10 | 0 | 0 |
| `packages/ui` | 5 | 5 | 0 | 0 |
| Kök yapılandırma | 10 | 9 | 0 | **1** (`.gitignore`) |
| `scripts/` | 1 | 1 | 0 | 0 |
| `spikes/` | 1 | 1 | 0 | 0 |
| `verification/` | 2 | 2 | 0 | 0 |
| **Toplam** | **259** | **256** | **2** | **1** |

## 4. Riskler

| # | Risk | Dosya | Değerlendirme | Öneri (uygulanmadı) |
|---|---|---|---|---|
| R-1 | Eski ekran görüntüleri sahte iddiaları depoya taşır | `apps/web/pdp/i-d-added.png`, `i-m-toast.png` | Sahip kararlarıyla kaldırılan puan, "doğrulanmış satıcı", "en çok satan" ve indirim öğelerini gösteriyor; hiçbir yerden atıf yok; `.gitignore` kapsamında değil | Aktarılmasın (kaynakta silinmez) |
| R-2 | Demo katalog gerçek ticaret sanılabilir | `apps/web/app/demo/*` | Kurgusal mağazalar ("madar-electronics", "golden-olive-press" vb.); demo modu açıkken indeksleme sunucu başlangıcında reddediliyor; sayfalarda "تجريبي" uyarıları var. Kurgusal adların gerçek işletmelerle çakışıp çakışmadığı doğrulanmadı **[VERIFY]** | Aktarılsın; aktarım notunda demo olduğu belirtilir (Ek A) |
| R-3 | Yerel Postgres her arayüzde dinler | `docker-compose.yml` | `"5432:5432"` geliştirici makinesinde 0.0.0.0'a açılır; parola sabit `souq_dev` (sır değil, yerel) | Ayrı karar: `127.0.0.1:5432:5432` (kaynak değişikliği; şimdilik yok) |
| R-4 | Hedefte `.claude/` yanlışlıkla commit edilebilir | `.gitignore` | Aktarım açık listeyle olduğu için bu aktarımda risk yok; sonraki commit'lerde risk | §5 önerisi |
| R-5 | Kanıt dosyaları depoda değil | `spikes/ssr/RESULT.md` | P0-20a–h ölçüm raporları scratch'te; sonuç taslağı kanıt yerini "scratchpad" olarak anıyor | Aktarım notunda belirtilir (Ek A, N3/N12) |
| R-6 | Lisans dosyası yok | Depo kökü | `LICENSE` yok; özel depo için zorunlu değil; npm bağımlılıklarının lisansları `pnpm licenses` ile görülebilir (M2'de dependency-cruiser ağacı: 30 MIT, 1 ISC) | Ayrı karar (özel kalacaksa gerekmez) |
| R-7 | `robots.txt` "Allow: /" | `apps/web/public/robots.txt` | İndeksleme meta/başlık ile kapalı; dağıtım yok | Bilgi |

## 5. Hedef `.gitignore` önerisi (ayrı öneri — uygulanmadı)

Kaynak `.gitignore` (11 satır) şunları içeriyor: `*.zip`, `node_modules/`, `dist/`, `coverage/`, `*.tsbuildinfo`, `.env`, `.env.*`, `!.env.example`, `build/`, `.react-router/`, `/mystore/`. `.claude/` yok.

| Seçenek | İçerik | Artı / eksi |
|---|---|---|
| **A (öneri)** | Kaynak `.gitignore` aynen + tek satır `.claude/` (hedefte) | Hedefte sonradan yanlış commit'i önler; kaynak dosyadan farklılaşır → kaynakta da aynı satırın eklenmesi (TB-20) ayrı onayla |
| B | Kaynak `.gitignore` aynen | Kaynak = hedef; `.claude/` yalnız açık liste disipliniyle korunur |
| C | A + `/mystore/` satırının hedefte çıkarılması | Hedefte anlamsız satır kalmaz; fark büyür |

Önerilen satır: `.claude/` (yorumla: `# local agent tooling, never committed`). Karar verilmedi.

## 6. Dosya dosya sınıflandırma (259)

| # | Dosya | Kategori | SHA-256 (ilk 16) | Gerekçe |
|---|---|---|---|---|
| 1 | `.dependency-cruiser.cjs` | AKTARILMALI | `08e4e4f3269c1969` | Modül sınır kuralları (M2.4); `pnpm lint:boundaries` |
| 2 | `.gitignore` | **KARAR GEREKLİ** | `7b97ccacaaa6d74b` | Gerekli (node_modules, build, .env, *.zip); ancak `.claude/` satırı yok (TB-20) ve `/mystore/` yalnız yerel anlamlı. Hedef içeriği ayrı öneriye bağlı (§5) |
| 3 | `.prettierignore` | AKTARILMALI | `b58a4f0a1b7488f1` | Belgelerin biçimlendirilmemesi kuralı (D-39 korumasına yardımcı) |
| 4 | `apps/admin/index.html` | AKTARILMALI | `8c23a9934f2629d7` | Yapılandırma / derleme girdisi; `pnpm verify` için gerekli |
| 5 | `apps/admin/package.json` | AKTARILMALI | `6f771567532bcd46` | Yapılandırma / derleme girdisi; `pnpm verify` için gerekli |
| 6 | `apps/admin/src/App.tsx` | AKTARILMALI | `b41136501f16ac28` | Kaynak modül; 1 modül içe aktarıyor |
| 7 | `apps/admin/src/index.css` | AKTARILMALI | `42070e0b45bb201b` | Kaynak modül; 1 modül içe aktarıyor |
| 8 | `apps/admin/src/main.tsx` | AKTARILMALI | `bed1332f58845cdb` | Giriş noktası |
| 9 | `apps/admin/tsconfig.json` | AKTARILMALI | `e990def0c8633569` | Yapılandırma / derleme girdisi; `pnpm verify` için gerekli |
| 10 | `apps/admin/vite.config.ts` | AKTARILMALI | `21c4bd1b297e679a` | Yapılandırma / derleme girdisi; `pnpm verify` için gerekli |
| 11 | `apps/api/.env.example` | AKTARILMALI | `1935e198f70c9145` | İçerik okundu: yalnız yerel değerler (NODE_ENV, PORT, LOG_LEVEL, DATABASE_URL=postgres://souq_dev:souq_dev@localhost); sır yok; `.env`'in commit edilmeyeceği yazılı |
| 12 | `apps/api/drizzle.config.ts` | AKTARILMALI | `fdb4eba03fbd55dc` | drizzle-kit yapılandırması; `DATABASE_URL` yoksa yerel varsayılan; `push` kullanılmadığı yazılı; M3 migration akışının dayanağı |
| 13 | `apps/api/package.json` | AKTARILMALI | `599131b4875ef99b` | Yapılandırma / derleme girdisi; `pnpm verify` için gerekli |
| 14 | `apps/api/src/app.ts` | AKTARILMALI | `7b196e378cb1505a` | Kaynak modül; 2 modül içe aktarıyor |
| 15 | `apps/api/src/config/env.ts` | AKTARILMALI | `bdd267c50536df6a` | Kaynak modül; 2 modül içe aktarıyor |
| 16 | `apps/api/src/db/client.ts` | AKTARILMALI | `c7e85fe801792077` | Kaynak modül; 2 modül içe aktarıyor |
| 17 | `apps/api/src/db/schema.ts` | AKTARILMALI | `a507a6782f144289` | Kaynak modül; 1 modül içe aktarıyor |
| 18 | `apps/api/src/lib/logger.ts` | AKTARILMALI | `a12e46e57e6fa33b` | Kaynak modül; 2 modül içe aktarıyor |
| 19 | `apps/api/src/lib/problem.ts` | AKTARILMALI | `824d5627fa17300f` | Kaynak modül; 4 modül içe aktarıyor |
| 20 | `apps/api/src/main.ts` | AKTARILMALI | `0d450bb8e8b84235` | Giriş noktası |
| 21 | `apps/api/src/middleware/cors.ts` | AKTARILMALI | `82cb54ff19d8fc35` | Kaynak modül; 1 modül içe aktarıyor |
| 22 | `apps/api/src/middleware/errorHandler.ts` | AKTARILMALI | `a824a41f431a43d6` | Kaynak modül; 4 modül içe aktarıyor |
| 23 | `apps/api/src/middleware/requestId.ts` | AKTARILMALI | `8b54f19ced25e10a` | Kaynak modül; 4 modül içe aktarıyor |
| 24 | `apps/api/src/middleware/requireJsonBody.ts` | AKTARILMALI | `013582dac5e396b0` | Kaynak modül; 1 modül içe aktarıyor |
| 25 | `apps/api/test/app.test.ts` | AKTARILMALI | `f2761b55b5666813` | Güncel test; `pnpm verify` içinde (2026-12-22 geçti) |
| 26 | `apps/api/test/cors.test.ts` | AKTARILMALI | `149ff85e2bb865fe` | Güncel test; `pnpm verify` içinde (2026-12-22 geçti) |
| 27 | `apps/api/test/db.integration.test.ts` | AKTARILMALI | `4389cb4ea2e496b2` | Güncel test; `pnpm verify` içinde (2026-12-22 geçti) |
| 28 | `apps/api/test/env.test.ts` | AKTARILMALI | `dee3077198e642b2` | Güncel test; `pnpm verify` içinde (2026-12-22 geçti) |
| 29 | `apps/api/test/helpers.ts` | AKTARILMALI | `7a220e3c8c8abaf6` | Güncel test; `pnpm verify` içinde (2026-12-22 geçti) |
| 30 | `apps/api/test/redaction.test.ts` | AKTARILMALI | `05c5cfdeb9daa9f9` | Güncel test; `pnpm verify` içinde (2026-12-22 geçti) |
| 31 | `apps/api/test/transport-errors.test.ts` | AKTARILMALI | `39e7e97a47070bab` | Güncel test; `pnpm verify` içinde (2026-12-22 geçti) |
| 32 | `apps/api/tsconfig.build.json` | AKTARILMALI | `519094271476fea8` | Yapılandırma / derleme girdisi; `pnpm verify` için gerekli |
| 33 | `apps/api/tsconfig.json` | AKTARILMALI | `25e274961fe7f9cc` | Yapılandırma / derleme girdisi; `pnpm verify` için gerekli |
| 34 | `apps/api/vitest.config.ts` | AKTARILMALI | `ef29635ea0d2ad7a` | Yapılandırma / derleme girdisi; `pnpm verify` için gerekli |
| 35 | `apps/web/.env.example` | AKTARILMALI | `f313888c06596278` | İçerik okundu: PUBLIC_SITE_URL=http://localhost:5174, SITE_INDEXING=off ve açıklamaları; sır yok |
| 36 | `apps/web/app/app.css` | AKTARILMALI | `3dc129f0dd3c6ab7` | Kaynak modül; 1 modül içe aktarıyor |
| 37 | `apps/web/app/cache-policy.ts` | AKTARILMALI | `3657411c05295255` | Kaynak modül; 7 modül içe aktarıyor |
| 38 | `apps/web/app/cart-math.ts` | AKTARILMALI | `1ae844c52f45a86c` | Kaynak modül; 4 modül içe aktarıyor |
| 39 | `apps/web/app/category-query.ts` | AKTARILMALI | `0442fd44496df6f1` | Kaynak modül; 8 modül içe aktarıyor |
| 40 | `apps/web/app/claims-policy.ts` | AKTARILMALI | `4b3d03b966c8ab84` | Kaynak modül; 4 modül içe aktarıyor |
| 41 | `apps/web/app/components/BottomNav.tsx` | AKTARILMALI | `286fbe5829e65796` | Kaynak modül; 1 modül içe aktarıyor |
| 42 | `apps/web/app/components/CategoryDrawer.tsx` | AKTARILMALI | `e3f6022be6e4a86b` | Kaynak modül; 1 modül içe aktarıyor |
| 43 | `apps/web/app/components/CategoryTiles.tsx` | AKTARILMALI | `e3e0cb60b4592caa` | Kaynak modül; 1 modül içe aktarıyor |
| 44 | `apps/web/app/components/CountBadge.tsx` | AKTARILMALI | `c4be74f87714c447` | Kaynak modül; 2 modül içe aktarıyor |
| 45 | `apps/web/app/components/FavoriteButton.tsx` | AKTARILMALI | `7266457fbe71534c` | Kaynak modül; 2 modül içe aktarıyor |
| 46 | `apps/web/app/components/HeroCarousel.tsx` | AKTARILMALI | `aa18f77e76de455f` | Kaynak modül; 1 modül içe aktarıyor |
| 47 | `apps/web/app/components/LocaleSwitcher.tsx` | AKTARILMALI | `46e134bf578da506` | Kaynak modül; 3 modül içe aktarıyor |
| 48 | `apps/web/app/components/Logo.tsx` | AKTARILMALI | `34606953c91b31b0` | Kaynak modül; 3 modül içe aktarıyor |
| 49 | `apps/web/app/components/NotFoundView.tsx` | AKTARILMALI | `545f611198f89a18` | Kaynak modül; 7 modül içe aktarıyor |
| 50 | `apps/web/app/components/Price.tsx` | AKTARILMALI | `ae728cfcf7140619` | Kaynak modül; 7 modül içe aktarıyor |
| 51 | `apps/web/app/components/ProductArt.tsx` | AKTARILMALI | `b6f56c4218ece070` | Kaynak modül; 16 modül içe aktarıyor |
| 52 | `apps/web/app/components/ProductCard.tsx` | AKTARILMALI | `7c75939fb91dd5ca` | Kaynak modül; 6 modül içe aktarıyor |
| 53 | `apps/web/app/components/ProductShelf.tsx` | AKTARILMALI | `434e76e447747f87` | Kaynak modül; 2 modül içe aktarıyor |
| 54 | `apps/web/app/components/PromoTile.tsx` | AKTARILMALI | `0d5308de98e7610a` | Kaynak modül; 1 modül içe aktarıyor |
| 55 | `apps/web/app/components/Rail.tsx` | AKTARILMALI | `c14acd373833ff22` | Kaynak modül; 2 modül içe aktarıyor |
| 56 | `apps/web/app/components/Rating.tsx` | AKTARILMALI | `b0717c8c4394ec00` | Kaynak modül; 5 modül içe aktarıyor |
| 57 | `apps/web/app/components/RecentlyViewedShelf.tsx` | AKTARILMALI | `6b4edf214be087e9` | Kaynak modül; 1 modül içe aktarıyor |
| 58 | `apps/web/app/components/SearchBox.tsx` | AKTARILMALI | `a98eb8c45df18f37` | Kaynak modül; 1 modül içe aktarıyor |
| 59 | `apps/web/app/components/SectionHeader.tsx` | AKTARILMALI | `939a8192b9e4ec90` | Kaynak modül; 2 modül içe aktarıyor |
| 60 | `apps/web/app/components/SiteFooter.tsx` | AKTARILMALI | `d27974ce5c0e0118` | Kaynak modül; 1 modül içe aktarıyor |
| 61 | `apps/web/app/components/SiteHeader.tsx` | AKTARILMALI | `ea90fe3e867096e6` | Kaynak modül; 1 modül içe aktarıyor |
| 62 | `apps/web/app/components/StarPattern.tsx` | AKTARILMALI | `5f4f314c16770b75` | Kaynak modül; 4 modül içe aktarıyor |
| 63 | `apps/web/app/components/StoreCard.tsx` | AKTARILMALI | `159f363d0636da20` | Kaynak modül; 1 modül içe aktarıyor |
| 64 | `apps/web/app/components/Toast.tsx` | AKTARILMALI | `c1b8d1287ece9b38` | Kaynak modül; 2 modül içe aktarıyor |
| 65 | `apps/web/app/components/TopStrip.tsx` | AKTARILMALI | `68375377b67e22ac` | Kaynak modül; 1 modül içe aktarıyor |
| 66 | `apps/web/app/components/TrustStrip.tsx` | AKTARILMALI | `c6e53a3ca7636c0e` | Kaynak modül; 2 modül içe aktarıyor |
| 67 | `apps/web/app/components/cart/CartLineItem.tsx` | AKTARILMALI | `29d41cb73dfafdae` | Kaynak modül; 2 modül içe aktarıyor |
| 68 | `apps/web/app/components/cart/CartSummary.tsx` | AKTARILMALI | `603582410998be82` | Kaynak modül; 1 modül içe aktarıyor |
| 69 | `apps/web/app/components/cart/EmptyCart.tsx` | AKTARILMALI | `7bc49208744b901f` | Kaynak modül; 1 modül içe aktarıyor |
| 70 | `apps/web/app/components/pdp/Breadcrumbs.tsx` | AKTARILMALI | `6af60ef465d2e3a9` | Kaynak modül; 5 modül içe aktarıyor |
| 71 | `apps/web/app/components/pdp/CodBanner.tsx` | AKTARILMALI | `0d9c48b7abad8deb` | Kaynak modül; 1 modül içe aktarıyor |
| 72 | `apps/web/app/components/pdp/GalleryRibbons.tsx` | AKTARILMALI | `ccff7402e4ac5909` | Kaynak modül; 1 modül içe aktarıyor |
| 73 | `apps/web/app/components/pdp/HighlightChips.tsx` | AKTARILMALI | `c94cf02bdf5f58ff` | Kaynak modül; 1 modül içe aktarıyor |
| 74 | `apps/web/app/components/pdp/ProductDetails.tsx` | AKTARILMALI | `21810eab09d457c3` | Kaynak modül; 1 modül içe aktarıyor |
| 75 | `apps/web/app/components/pdp/ProductGallery.tsx` | AKTARILMALI | `a601ed348411cf83` | Kaynak modül; 2 modül içe aktarıyor |
| 76 | `apps/web/app/components/pdp/QuantityStepper.tsx` | AKTARILMALI | `7e10f2d0d55e812b` | Kaynak modül; 2 modül içe aktarıyor |
| 77 | `apps/web/app/components/pdp/RatingSummary.tsx` | AKTARILMALI | `ead9ca3bf15b77f5` | Kaynak modül; 1 modül içe aktarıyor |
| 78 | `apps/web/app/components/pdp/SellerCard.tsx` | AKTARILMALI | `cfe5d03079369c15` | Kaynak modül; 1 modül içe aktarıyor |
| 79 | `apps/web/app/components/pdp/ServiceInfo.tsx` | AKTARILMALI | `e1e96620e22c644c` | Kaynak modül; 1 modül içe aktarıyor |
| 80 | `apps/web/app/components/pdp/StockBadge.tsx` | AKTARILMALI | `d4420fff85acb8f8` | Kaynak modül; 1 modül içe aktarıyor |
| 81 | `apps/web/app/components/pdp/VariantPicker.tsx` | AKTARILMALI | `80132d5582048994` | Kaynak modül; 1 modül içe aktarıyor |
| 82 | `apps/web/app/components/pdp/gallery-images.ts` | AKTARILMALI | `424496b6064861a0` | Kaynak modül; 2 modül içe aktarıyor |
| 83 | `apps/web/app/components/plp/ActiveFilters.tsx` | AKTARILMALI | `a063912dd22ba513` | Kaynak modül; 1 modül içe aktarıyor |
| 84 | `apps/web/app/components/plp/FilterPanel.tsx` | AKTARILMALI | `ab3ddb6abc8d3d00` | Kaynak modül; 3 modül içe aktarıyor |
| 85 | `apps/web/app/components/plp/FilterSheet.tsx` | AKTARILMALI | `afe07bb576d97662` | Kaynak modül; 1 modül içe aktarıyor |
| 86 | `apps/web/app/components/plp/ListingView.tsx` | AKTARILMALI | `2bb1c2f18d6967b1` | Kaynak modül; 3 modül içe aktarıyor |
| 87 | `apps/web/app/components/plp/SortSelect.tsx` | AKTARILMALI | `79f0ae546d8b7ac2` | Kaynak modül; 1 modül içe aktarıyor |
| 88 | `apps/web/app/components/shelf.ts` | AKTARILMALI | `9044bfc5a9dfa16f` | Kaynak modül; 2 modül içe aktarıyor |
| 89 | `apps/web/app/components/store/StoreView.tsx` | AKTARILMALI | `267b6278be3c2040` | Kaynak modül; 2 modül içe aktarıyor |
| 90 | `apps/web/app/components/themes.ts` | AKTARILMALI | `b61531dfe091ee7f` | Kaynak modül; 2 modül içe aktarıyor |
| 91 | `apps/web/app/config.server.ts` | AKTARILMALI | `90b28ab155d47e63` | Kaynak modül; 8 modül içe aktarıyor |
| 92 | `apps/web/app/csp.server.ts` | AKTARILMALI | `22b8e74b65adccea` | Kaynak modül; 2 modül içe aktarıyor |
| 93 | `apps/web/app/demo/catalog.server.ts` | AKTARILMALI | `8d2ef8a2b6ae018c` | Demo katalog (kurgusal mağaza/ürün/fiyat); 13 modül kullanıyor; demo modu indekslemeyi engelliyor |
| 94 | `apps/web/app/demo/category-page.server.ts` | AKTARILMALI | `6873e0182407b187` | Demo katalog (kurgusal mağaza/ürün/fiyat); 7 modül kullanıyor; demo modu indekslemeyi engelliyor |
| 95 | `apps/web/app/demo/collections.server.ts` | AKTARILMALI | `bdf33ef740ec7cc3` | Demo katalog (kurgusal mağaza/ürün/fiyat); 2 modül kullanıyor; demo modu indekslemeyi engelliyor |
| 96 | `apps/web/app/demo/home-feed.server.ts` | AKTARILMALI | `6930b89f4c36dfbe` | Demo katalog (kurgusal mağaza/ürün/fiyat); 5 modül kullanıyor; demo modu indekslemeyi engelliyor |
| 97 | `apps/web/app/demo/mode.server.ts` | AKTARILMALI | `3a476d856e116867` | Demo katalog (kurgusal mağaza/ürün/fiyat); 2 modül kullanıyor; demo modu indekslemeyi engelliyor |
| 98 | `apps/web/app/demo/product-details.server.ts` | AKTARILMALI | `ebd79125cfe9bd1b` | Demo katalog (kurgusal mağaza/ürün/fiyat); 5 modül kullanıyor; demo modu indekslemeyi engelliyor |
| 99 | `apps/web/app/demo/product-page.server.ts` | AKTARILMALI | `adedb399b63a9f73` | Demo katalog (kurgusal mağaza/ürün/fiyat); 7 modül kullanıyor; demo modu indekslemeyi engelliyor |
| 100 | `apps/web/app/demo/search.server.ts` | AKTARILMALI | `1bc1490d028b1232` | Demo katalog (kurgusal mağaza/ürün/fiyat); 2 modül kullanıyor; demo modu indekslemeyi engelliyor |
| 101 | `apps/web/app/demo/store-page.server.ts` | AKTARILMALI | `e5fd3c0e4aad169f` | Demo katalog (kurgusal mağaza/ürün/fiyat); 3 modül kullanıyor; demo modu indekslemeyi engelliyor |
| 102 | `apps/web/app/demo/types.ts` | AKTARILMALI | `22432a3b5d9a8a40` | Demo katalog (kurgusal mağaza/ürün/fiyat); 40 modül kullanıyor; demo modu indekslemeyi engelliyor |
| 103 | `apps/web/app/device-store.ts` | AKTARILMALI | `f19a88d14b5800ce` | Kaynak modül; 7 modül içe aktarıyor |
| 104 | `apps/web/app/entry.server.tsx` | AKTARILMALI | `29fd037ee918cb36` | Giriş noktası |
| 105 | `apps/web/app/focus-unobscured.ts` | AKTARILMALI | `5370042bfb853b90` | Kaynak modül; 2 modül içe aktarıyor |
| 106 | `apps/web/app/hooks.ts` | AKTARILMALI | `1a72cfd88e481b4f` | Kaynak modül; 47 modül içe aktarıyor |
| 107 | `apps/web/app/i18n.ts` | AKTARILMALI | `7840b587b5e582c4` | Kaynak modül; 41 modül içe aktarıyor |
| 108 | `apps/web/app/indexing.server.ts` | AKTARILMALI | `7bd953a715cd3fab` | Kaynak modül; 3 modül içe aktarıyor |
| 109 | `apps/web/app/modal-focus.ts` | AKTARILMALI | `fca6703c317d156e` | Kaynak modül; 3 modül içe aktarıyor |
| 110 | `apps/web/app/money.ts` | AKTARILMALI | `b244ba4e0703c113` | Kaynak modül; 22 modül içe aktarıyor |
| 111 | `apps/web/app/price-policy.ts` | AKTARILMALI | `9ccd4d34bf53086c` | Kaynak modül; 4 modül içe aktarıyor |
| 112 | `apps/web/app/recently-viewed.ts` | AKTARILMALI | `891e2cc67101e532` | Kaynak modül; 3 modül içe aktarıyor |
| 113 | `apps/web/app/root.tsx` | AKTARILMALI | `6185a81937eebd78` | Giriş noktası |
| 114 | `apps/web/app/route-availability.ts` | AKTARILMALI | `11f046b6ffb52475` | Kaynak modül; 15 modül içe aktarıyor |
| 115 | `apps/web/app/routes.ts` | AKTARILMALI | `0ed8a255548e59f7` | Giriş noktası |
| 116 | `apps/web/app/routes/cart.tsx` | AKTARILMALI | `411b398847367f5d` | Rota modülü (`routes.ts`) |
| 117 | `apps/web/app/routes/category.tsx` | AKTARILMALI | `4c87c1814ebc4068` | Rota modülü (`routes.ts`) |
| 118 | `apps/web/app/routes/collection.tsx` | AKTARILMALI | `96c23d47c2dfb161` | Rota modülü (`routes.ts`) |
| 119 | `apps/web/app/routes/demo-cart-lines.ts` | AKTARILMALI | `64da26c562a97dd8` | Rota modülü (`routes.ts`) |
| 120 | `apps/web/app/routes/help-cash-on-delivery.tsx` | AKTARILMALI | `9eb97721ad488633` | Rota modülü (`routes.ts`) |
| 121 | `apps/web/app/routes/home.tsx` | AKTARILMALI | `818ffaeabbe9782d` | Rota modülü (`routes.ts`) |
| 122 | `apps/web/app/routes/locale-layout.tsx` | AKTARILMALI | `68f58675b20d4a96` | Rota modülü (`routes.ts`) |
| 123 | `apps/web/app/routes/locale-not-found.tsx` | AKTARILMALI | `63dac7a12a293408` | Rota modülü (`routes.ts`) |
| 124 | `apps/web/app/routes/locale-redirect.tsx` | AKTARILMALI | `1a5d04a9eb7b026a` | Rota modülü (`routes.ts`) |
| 125 | `apps/web/app/routes/not-found.tsx` | AKTARILMALI | `7b31c808df729d0a` | Rota modülü (`routes.ts`) |
| 126 | `apps/web/app/routes/product.tsx` | AKTARILMALI | `cb2fa46cba2a0bf2` | Rota modülü (`routes.ts`) |
| 127 | `apps/web/app/routes/search.tsx` | AKTARILMALI | `8af208c774e8c61f` | Rota modülü (`routes.ts`) |
| 128 | `apps/web/app/routes/store.tsx` | AKTARILMALI | `77fa973b70aceb87` | Rota modülü (`routes.ts`) |
| 129 | `apps/web/app/search-query.ts` | AKTARILMALI | `b3a12f019a3a0f0c` | Kaynak modül; 4 modül içe aktarıyor |
| 130 | `apps/web/app/seo.ts` | AKTARILMALI | `c9043c98187396b4` | Kaynak modül; 11 modül içe aktarıyor |
| 131 | `apps/web/e2e/filter-focus.spec.ts` | AKTARILMALI | `ab0b31960a0fbded` | Güncel test; `pnpm verify` içinde (2026-12-22 geçti) |
| 132 | `apps/web/e2e/hydration.spec.ts` | AKTARILMALI | `9ec2873726bb2ec7` | Güncel test; `pnpm verify` içinde (2026-12-22 geçti) |
| 133 | `apps/web/e2e/price-filter.spec.ts` | AKTARILMALI | `c236270f0e036bdd` | Güncel test; `pnpm verify` içinde (2026-12-22 geçti) |
| 134 | `apps/web/e2e/target-size.spec.ts` | AKTARILMALI | `bacf05f8e44f2949` | Güncel test; `pnpm verify` içinde (2026-12-22 geçti) |
| 135 | `apps/web/package.json` | AKTARILMALI | `17641392edf590b8` | Yapılandırma / derleme girdisi; `pnpm verify` için gerekli |
| 136 | `apps/web/pdp/i-d-added.png` | **AKTARILMAMALI** | `2bebbbd9c13d02ef` | 2026-12-08 tarihli elle alınmış ekran görüntüsü (1440×900); hiçbir yerden atıf yok; sahip kararlarıyla kaldırılan öğeleri gösteriyor (sahte puan 4.3★/891, "doğrulanmış satıcı" rozeti, "en çok satan #6", indirim) → depoda yanıltıcı olur |
| 137 | `apps/web/pdp/i-m-toast.png` | **AKTARILMAMALI** | `48ee0c4fced5064d` | 2026-12-08 tarihli elle alınmış ekran görüntüsü (390×844); atıf yok; artık gösterilmeyen indirim (-%15, üstü çizili fiyat, "tasarruf") içeriyor |
| 138 | `apps/web/playwright.config.ts` | AKTARILMALI | `eb6901e821251bb1` | Yapılandırma / derleme girdisi; `pnpm verify` için gerekli |
| 139 | `apps/web/public/robots.txt` | AKTARILMALI | `16ceb5ee3e0dc13a` | "Allow: /"; demo indekslenmesi meta noindex + X-Robots-Tag ile engelleniyor (S0-1, `indexing.server.ts`); gerekli statik dosya |
| 140 | `apps/web/react-router.config.ts` | AKTARILMALI | `53a7fbb21a0e3860` | Yapılandırma / derleme girdisi; `pnpm verify` için gerekli |
| 141 | `apps/web/test/a11y-focus.test.ts` | AKTARILMALI | `fa1b3bb00254cdda` | Güncel test; `pnpm verify` içinde (2026-12-22 geçti) |
| 142 | `apps/web/test/cart-line-xss.test.tsx` | AKTARILMALI | `bc52b544cc9ed548` | Güncel test; `pnpm verify` içinde (2026-12-22 geçti) |
| 143 | `apps/web/test/cart-math.test.ts` | AKTARILMALI | `e517c76ffa955927` | Güncel test; `pnpm verify` içinde (2026-12-22 geçti) |
| 144 | `apps/web/test/category-page.test.ts` | AKTARILMALI | `b8545b2ad840efe2` | Güncel test; `pnpm verify` içinde (2026-12-22 geçti) |
| 145 | `apps/web/test/cod-guide-ssr.test.ts` | AKTARILMALI | `eda4aaedcb5bfed1` | Güncel test; `pnpm verify` içinde (2026-12-22 geçti) |
| 146 | `apps/web/test/csp-nonce.test.ts` | AKTARILMALI | `87bc209058dc1797` | Güncel test; `pnpm verify` içinde (2026-12-22 geçti) |
| 147 | `apps/web/test/device-store.test.ts` | AKTARILMALI | `33896c8aff8dbe16` | Güncel test; `pnpm verify` içinde (2026-12-22 geçti) |
| 148 | `apps/web/test/gallery.test.tsx` | AKTARILMALI | `8dda6d349e7a027b` | Güncel test; `pnpm verify` içinde (2026-12-22 geçti) |
| 149 | `apps/web/test/hero-carousel-live.test.ts` | AKTARILMALI | `994075221a67e292` | Güncel test; `pnpm verify` içinde (2026-12-22 geçti) |
| 150 | `apps/web/test/i18n.test.ts` | AKTARILMALI | `19f29f392f0c3a27` | Güncel test; `pnpm verify` içinde (2026-12-22 geçti) |
| 151 | `apps/web/test/indexing.test.ts` | AKTARILMALI | `aadd0cb292924735` | Güncel test; `pnpm verify` içinde (2026-12-22 geçti) |
| 152 | `apps/web/test/json-ld.test.ts` | AKTARILMALI | `68db91e0c73d7b12` | Güncel test; `pnpm verify` içinde (2026-12-22 geçti) |
| 153 | `apps/web/test/price-filter.test.ts` | AKTARILMALI | `7d8d9ceef2e34eb2` | Güncel test; `pnpm verify` içinde (2026-12-22 geçti) |
| 154 | `apps/web/test/product-page.test.ts` | AKTARILMALI | `9f7fff18c6f27953` | Güncel test; `pnpm verify` içinde (2026-12-22 geçti) |
| 155 | `apps/web/test/recently-viewed-ssr.test.ts` | AKTARILMALI | `e8820fcf94f17ba0` | Güncel test; `pnpm verify` içinde (2026-12-22 geçti) |
| 156 | `apps/web/test/recently-viewed.test.ts` | AKTARILMALI | `a390fb68d7ca6c77` | Güncel test; `pnpm verify` içinde (2026-12-22 geçti) |
| 157 | `apps/web/test/route-availability.test.ts` | AKTARILMALI | `c8b17456e07be43e` | Güncel test; `pnpm verify` içinde (2026-12-22 geçti) |
| 158 | `apps/web/test/route-matrix.test.ts` | AKTARILMALI | `19678baf69a199fe` | Güncel test; `pnpm verify` içinde (2026-12-22 geçti) |
| 159 | `apps/web/test/rtl-lint-guard.test.ts` | AKTARILMALI | `a297b2fbbff07df5` | Güncel test; `pnpm verify` içinde (2026-12-22 geçti) |
| 160 | `apps/web/test/search-query.test.ts` | AKTARILMALI | `b9cca7969029a33e` | Güncel test; `pnpm verify` içinde (2026-12-22 geçti) |
| 161 | `apps/web/test/search-ssr.test.ts` | AKTARILMALI | `357cfcb57e3266bb` | Güncel test; `pnpm verify` içinde (2026-12-22 geçti) |
| 162 | `apps/web/test/ssr-xss-meta-hydration.test.ts` | AKTARILMALI | `6e9c7ae26420ae91` | Güncel test; `pnpm verify` içinde (2026-12-22 geçti) |
| 163 | `apps/web/test/ssr-xss-surfaces.test.tsx` | AKTARILMALI | `bcca453eee12e60d` | Güncel test; `pnpm verify` içinde (2026-12-22 geçti) |
| 164 | `apps/web/test/ssr-xss.test.tsx` | AKTARILMALI | `9b0c084f2ceff58e` | Güncel test; `pnpm verify` içinde (2026-12-22 geçti) |
| 165 | `apps/web/test/ssr.test.ts` | AKTARILMALI | `d77b026052664231` | Güncel test; `pnpm verify` içinde (2026-12-22 geçti) |
| 166 | `apps/web/tsconfig.json` | AKTARILMALI | `60fd749eeb046c52` | Yapılandırma / derleme girdisi; `pnpm verify` için gerekli |
| 167 | `apps/web/vite.config.ts` | AKTARILMALI | `35759d839b51a6cb` | Yapılandırma / derleme girdisi; `pnpm verify` için gerekli |
| 168 | `apps/web/vitest.config.ts` | AKTARILMALI | `7b15f117ed3002cf` | Yapılandırma / derleme girdisi; `pnpm verify` için gerekli |
| 169 | `docker-compose.yml` | AKTARILMALI | `1a4720d48bff7cee` | Yalnız yerel geliştirme Postgres 16; sabit yerel parola `souq_dev` (sır değil, `.env.example` ile aynı). Not: port `5432:5432` bütün arayüzlere açılır — sıkılaştırma ayrı karar (§4 R-3) |
| 170 | `eslint.config.mjs` | AKTARILMALI | `dac35e34a957630f` | Yapılandırma / derleme girdisi; `pnpm verify` için gerekli |
| 171 | `format-baseline.json` | AKTARILMALI | `639782f172879462` | 38 legacy dosyanın hash listesi; format-guard için gerekli |
| 172 | `package.json` | AKTARILMALI | `3b0af8b129422f9c` | Yapılandırma / derleme girdisi; `pnpm verify` için gerekli |
| 173 | `packages/config/eslint.mjs` | AKTARILMALI | `80c2d6dfa8b89e04` | Paylaşılan ESLint kuralları (RTL, para, sql.raw, sınır fikstürü yok sayma); `mystore/**` yok sayma satırı yerel klon içindir, hedefte zararsız |
| 174 | `packages/config/package.json` | AKTARILMALI | `f32cd18f96be7c99` | Yapılandırma / derleme girdisi; `pnpm verify` için gerekli |
| 175 | `packages/config/prettier.mjs` | AKTARILMALI | `2ef0bf9c351f21a4` | Yapılandırma / derleme girdisi; `pnpm verify` için gerekli |
| 176 | `packages/config/test/fixtures/boundaries/apps/admin/src/x.ts` | AKTARILMALI | `f4ec0181b5665743` | Sınır kuralı testi fikstürü (kasıtlı ihlal); `module-boundaries.test.ts` kullanıyor |
| 177 | `packages/config/test/fixtures/boundaries/apps/api/src/modules/ledger/index.ts` | AKTARILMALI | `886c310c877d279c` | Sınır kuralı testi fikstürü (kasıtlı ihlal); `module-boundaries.test.ts` kullanıyor |
| 178 | `packages/config/test/fixtures/boundaries/apps/api/src/modules/orders/index.ts` | AKTARILMALI | `ce2526eda9ca9bea` | Sınır kuralı testi fikstürü (kasıtlı ihlal); `module-boundaries.test.ts` kullanıyor |
| 179 | `packages/config/test/fixtures/boundaries/apps/api/src/modules/orders/orders.service.ts` | AKTARILMALI | `220d2e63937ffd2c` | Sınır kuralı testi fikstürü (kasıtlı ihlal); `module-boundaries.test.ts` kullanıyor |
| 180 | `packages/config/test/fixtures/boundaries/apps/api/src/ui.ts` | AKTARILMALI | `bcba250661112cdf` | Sınır kuralı testi fikstürü (kasıtlı ihlal); `module-boundaries.test.ts` kullanıyor |
| 181 | `packages/config/test/fixtures/boundaries/apps/web/app/cross-app.ts` | AKTARILMALI | `a88f29da0543f018` | Sınır kuralı testi fikstürü (kasıtlı ihlal); `module-boundaries.test.ts` kullanıyor |
| 182 | `packages/config/test/fixtures/boundaries/apps/web/app/cycle-a.ts` | AKTARILMALI | `cb19c019050afe47` | Sınır kuralı testi fikstürü (kasıtlı ihlal); `module-boundaries.test.ts` kullanıyor |
| 183 | `packages/config/test/fixtures/boundaries/apps/web/app/cycle-b.ts` | AKTARILMALI | `12c5f485104e5f92` | Sınır kuralı testi fikstürü (kasıtlı ihlal); `module-boundaries.test.ts` kullanıyor |
| 184 | `packages/config/test/fixtures/boundaries/apps/web/app/deep.ts` | AKTARILMALI | `452877de55d6fa63` | Sınır kuralı testi fikstürü (kasıtlı ihlal); `module-boundaries.test.ts` kullanıyor |
| 185 | `packages/config/test/fixtures/boundaries/apps/web/app/missing.ts` | AKTARILMALI | `3baa657d8a3758b1` | Sınır kuralı testi fikstürü (kasıtlı ihlal); `module-boundaries.test.ts` kullanıyor |
| 186 | `packages/config/test/fixtures/boundaries/apps/web/app/ok.ts` | AKTARILMALI | `48c021892576e5ff` | Sınır kuralı testi fikstürü (kasıtlı ihlal); `module-boundaries.test.ts` kullanıyor |
| 187 | `packages/config/test/fixtures/boundaries/apps/web/app/uses-test.ts` | AKTARILMALI | `0ebc1959da1fa4c0` | Sınır kuralı testi fikstürü (kasıtlı ihlal); `module-boundaries.test.ts` kullanıyor |
| 188 | `packages/config/test/fixtures/boundaries/apps/web/test/helper.ts` | AKTARILMALI | `f017cf92f05e0972` | Sınır kuralı testi fikstürü (kasıtlı ihlal); `module-boundaries.test.ts` kullanıyor |
| 189 | `packages/config/test/fixtures/boundaries/packages/contracts/src/index.ts` | AKTARILMALI | `fabe55343d391100` | Sınır kuralı testi fikstürü (kasıtlı ihlal); `module-boundaries.test.ts` kullanıyor |
| 190 | `packages/config/test/fixtures/boundaries/packages/i18n/src/bad.ts` | AKTARILMALI | `add2810a4806ddfc` | Sınır kuralı testi fikstürü (kasıtlı ihlal); `module-boundaries.test.ts` kullanıyor |
| 191 | `packages/config/test/fixtures/boundaries/packages/i18n/src/index.ts` | AKTARILMALI | `e5fd52b1c355a587` | Sınır kuralı testi fikstürü (kasıtlı ihlal); `module-boundaries.test.ts` kullanıyor |
| 192 | `packages/config/test/fixtures/boundaries/packages/i18n/src/locales.ts` | AKTARILMALI | `200a996e81949298` | Sınır kuralı testi fikstürü (kasıtlı ihlal); `module-boundaries.test.ts` kullanıyor |
| 193 | `packages/config/test/fixtures/boundaries/packages/money/src/index.ts` | AKTARILMALI | `86e93693970c3228` | Sınır kuralı testi fikstürü (kasıtlı ihlal); `module-boundaries.test.ts` kullanıyor |
| 194 | `packages/config/test/fixtures/boundaries/packages/ui/src/index.ts` | AKTARILMALI | `37472c2d465f7c64` | Sınır kuralı testi fikstürü (kasıtlı ihlal); `module-boundaries.test.ts` kullanıyor |
| 195 | `packages/config/test/fixtures/boundaries/packages/ui/src/to-app.ts` | AKTARILMALI | `fb1f4dabfaebbf7e` | Sınır kuralı testi fikstürü (kasıtlı ihlal); `module-boundaries.test.ts` kullanıyor |
| 196 | `packages/config/test/module-boundaries.test.ts` | AKTARILMALI | `18440f4652eff862` | Güncel test; `pnpm verify` içinde (2026-12-22 geçti) |
| 197 | `packages/config/tsconfig.base.json` | AKTARILMALI | `9c9f3481a0f0c70c` | Yapılandırma / derleme girdisi; `pnpm verify` için gerekli |
| 198 | `packages/config/tsconfig.json` | AKTARILMALI | `3bbc85a883869995` | Yapılandırma / derleme girdisi; `pnpm verify` için gerekli |
| 199 | `packages/config/vitest.config.ts` | AKTARILMALI | `1c3b24c8515b67a6` | Yapılandırma / derleme girdisi; `pnpm verify` için gerekli |
| 200 | `packages/contracts/package.json` | AKTARILMALI | `c98f43249491fca4` | Yapılandırma / derleme girdisi; `pnpm verify` için gerekli |
| 201 | `packages/contracts/src/errors.ts` | AKTARILMALI | `542977a67773d74f` | Kaynak modül; 1 modül içe aktarıyor |
| 202 | `packages/contracts/src/index.ts` | AKTARILMALI | `7aaf070b1ec51719` | Giriş noktası |
| 203 | `packages/contracts/src/money.ts` | AKTARILMALI | `6282835cc287311c` | Kaynak modül; 1 modül içe aktarıyor |
| 204 | `packages/contracts/src/pagination.ts` | AKTARILMALI | `545c4ca13c404602` | Kaynak modül; 1 modül içe aktarıyor |
| 205 | `packages/contracts/test/amount-bounds.test.ts` | AKTARILMALI | `f04f2dc6e4514afd` | Güncel test; `pnpm verify` içinde (2026-12-22 geçti) |
| 206 | `packages/contracts/test/amount-columns.ts` | AKTARILMALI | `429a9f0780a1d524` | Güncel test; `pnpm verify` içinde (2026-12-22 geçti) |
| 207 | `packages/contracts/test/contracts.test.ts` | AKTARILMALI | `8a1439a00dd5a4bf` | Güncel test; `pnpm verify` içinde (2026-12-22 geçti) |
| 208 | `packages/contracts/tsconfig.json` | AKTARILMALI | `7ab1d1ea3ff04bb2` | Yapılandırma / derleme girdisi; `pnpm verify` için gerekli |
| 209 | `packages/contracts/vitest.config.ts` | AKTARILMALI | `d88b998c4e145263` | Yapılandırma / derleme girdisi; `pnpm verify` için gerekli |
| 210 | `packages/i18n/package.json` | AKTARILMALI | `db925d6d346bf658` | Yapılandırma / derleme girdisi; `pnpm verify` için gerekli |
| 211 | `packages/i18n/src/catalogues/admin-shell.ts` | AKTARILMALI | `91c76e3653cd905e` | Kaynak modül; 1 modül içe aktarıyor |
| 212 | `packages/i18n/src/catalogues/storefront.ar.ts` | AKTARILMALI | `02af07de91d81ad6` | Kaynak modül; 3 modül içe aktarıyor |
| 213 | `packages/i18n/src/catalogues/storefront.en.ts` | AKTARILMALI | `e8a793a98724fce3` | Kaynak modül; 1 modül içe aktarıyor |
| 214 | `packages/i18n/src/catalogues/storefront.tr.ts` | AKTARILMALI | `a9f802e8e5e6c602` | Kaynak modül; 1 modül içe aktarıyor |
| 215 | `packages/i18n/src/digits.ts` | AKTARILMALI | `a5abe500b995ca63` | Kaynak modül; 1 modül içe aktarıyor |
| 216 | `packages/i18n/src/format.ts` | AKTARILMALI | `4b1a8bfe4457886d` | Kaynak modül; 1 modül içe aktarıyor |
| 217 | `packages/i18n/src/index.ts` | AKTARILMALI | `95360acb6c747a99` | Giriş noktası |
| 218 | `packages/i18n/src/locales.ts` | AKTARILMALI | `cf66ef41ab5c5e1f` | Kaynak modül; 3 modül içe aktarıyor |
| 219 | `packages/i18n/src/search.ts` | AKTARILMALI | `1c66aa823492a389` | Kaynak modül; 1 modül içe aktarıyor |
| 220 | `packages/i18n/test/catalogues.test.ts` | AKTARILMALI | `5d786a3f08962d29` | Güncel test; `pnpm verify` içinde (2026-12-22 geçti) |
| 221 | `packages/i18n/test/format.test.ts` | AKTARILMALI | `d936f1db813dc1ed` | Güncel test; `pnpm verify` içinde (2026-12-22 geçti) |
| 222 | `packages/i18n/test/locales.test.ts` | AKTARILMALI | `ff98a4d7e2db5843` | Güncel test; `pnpm verify` içinde (2026-12-22 geçti) |
| 223 | `packages/i18n/test/normalize.test.ts` | AKTARILMALI | `032d50725289fc1c` | Güncel test; `pnpm verify` içinde (2026-12-22 geçti) |
| 224 | `packages/i18n/tsconfig.json` | AKTARILMALI | `a77baad8941cdf65` | Yapılandırma / derleme girdisi; `pnpm verify` için gerekli |
| 225 | `packages/i18n/vitest.config.ts` | AKTARILMALI | `94acd8602c214abe` | Yapılandırma / derleme girdisi; `pnpm verify` için gerekli |
| 226 | `packages/money/package.json` | AKTARILMALI | `31a0f18da3f14822` | Yapılandırma / derleme girdisi; `pnpm verify` için gerekli |
| 227 | `packages/money/src/allocate.ts` | AKTARILMALI | `8be831f2919fb60f` | Kaynak modül; 1 modül içe aktarıyor |
| 228 | `packages/money/src/bps.ts` | AKTARILMALI | `ee31b3ad79494130` | Kaynak modül; 1 modül içe aktarıyor |
| 229 | `packages/money/src/codec.ts` | AKTARILMALI | `368207823a246990` | Kaynak modül; 3 modül içe aktarıyor |
| 230 | `packages/money/src/convert.ts` | AKTARILMALI | `661787a80ed52307` | Kaynak modül; 1 modül içe aktarıyor |
| 231 | `packages/money/src/errors.ts` | AKTARILMALI | `893783ef4698f332` | Kaynak modül; 10 modül içe aktarıyor |
| 232 | `packages/money/src/format.ts` | AKTARILMALI | `db993bd707f925be` | Kaynak modül; 1 modül içe aktarıyor |
| 233 | `packages/money/src/index.ts` | AKTARILMALI | `ed4ac4bc11dd8930` | Giriş noktası |
| 234 | `packages/money/src/mapping.ts` | AKTARILMALI | `68316fa09b1f4e69` | Kaynak modül; 1 modül içe aktarıyor |
| 235 | `packages/money/src/money.ts` | AKTARILMALI | `eef0faeb495cc6c2` | Kaynak modül; 4 modül içe aktarıyor |
| 236 | `packages/money/src/parse.ts` | AKTARILMALI | `07ab768d2f44a57e` | Kaynak modül; 2 modül içe aktarıyor |
| 237 | `packages/money/src/version.ts` | AKTARILMALI | `79e66734c2585a1e` | Kaynak modül; 6 modül içe aktarıyor |
| 238 | `packages/money/test/bps-allocate.test.ts` | AKTARILMALI | `07149a1c7add9e00` | Güncel test; `pnpm verify` içinde (2026-12-22 geçti) |
| 239 | `packages/money/test/codec-parse-format.test.ts` | AKTARILMALI | `dfc36a9a84bcb47a` | Güncel test; `pnpm verify` içinde (2026-12-22 geçti) |
| 240 | `packages/money/test/convert.test.ts` | AKTARILMALI | `843764d1478c039d` | Güncel test; `pnpm verify` içinde (2026-12-22 geçti) |
| 241 | `packages/money/test/fixtures.ts` | AKTARILMALI | `495885c2183351ba` | Güncel test; `pnpm verify` içinde (2026-12-22 geçti) |
| 242 | `packages/money/test/lint-guards.test.ts` | AKTARILMALI | `9a58ded48ef9c7f2` | Güncel test; `pnpm verify` içinde (2026-12-22 geçti) |
| 243 | `packages/money/test/mapping.test.ts` | AKTARILMALI | `cc9738564caaf634` | Güncel test; `pnpm verify` içinde (2026-12-22 geçti) |
| 244 | `packages/money/test/money.test.ts` | AKTARILMALI | `5aac3b81e9aa2187` | Güncel test; `pnpm verify` içinde (2026-12-22 geçti) |
| 245 | `packages/money/test/version.test.ts` | AKTARILMALI | `105ad6a7d18f47da` | Güncel test; `pnpm verify` içinde (2026-12-22 geçti) |
| 246 | `packages/money/tsconfig.json` | AKTARILMALI | `a77baad8941cdf65` | Yapılandırma / derleme girdisi; `pnpm verify` için gerekli |
| 247 | `packages/money/vitest.config.ts` | AKTARILMALI | `a23b2230f386210d` | Yapılandırma / derleme girdisi; `pnpm verify` için gerekli |
| 248 | `packages/ui/package.json` | AKTARILMALI | `0f1ff520db3ec264` | Yapılandırma / derleme girdisi; `pnpm verify` için gerekli |
| 249 | `packages/ui/test/tokens.test.ts` | AKTARILMALI | `01317443a611f223` | Güncel test; `pnpm verify` içinde (2026-12-22 geçti) |
| 250 | `packages/ui/tokens.css` | AKTARILMALI | `eda45bf62f81a31d` | Yapılandırma / derleme girdisi; `pnpm verify` için gerekli |
| 251 | `packages/ui/tsconfig.json` | AKTARILMALI | `f64c8ab2247b47bd` | Yapılandırma / derleme girdisi; `pnpm verify` için gerekli |
| 252 | `packages/ui/vitest.config.ts` | AKTARILMALI | `54242061219aec02` | Yapılandırma / derleme girdisi; `pnpm verify` için gerekli |
| 253 | `pnpm-lock.yaml` | AKTARILMALI | `48c110ae40d3e08e` | Kilit dosyası; tekrarlanabilir kurulum; 585 paket, yalnız bütünlük hash'leri, özel kayıt sunucusu yok |
| 254 | `pnpm-workspace.yaml` | AKTARILMALI | `08d75840c97ab0e7` | Yapılandırma / derleme girdisi; `pnpm verify` için gerekli |
| 255 | `prettier.config.mjs` | AKTARILMALI | `120d3a4c32be3e10` | Yapılandırma / derleme girdisi; `pnpm verify` için gerekli |
| 256 | `scripts/format-guard.mjs` | AKTARILMALI | `b2cef431b3020925` | `pnpm format:guard` ve `pnpm verify` tarafından kullanılıyor |
| 257 | `spikes/ssr/RESULT.md` | AKTARILMALI | `382ffa1aab7a79b0` | P0-20 SSR spike sonucu TASLAK v3 (kabul edilmedi); M2 raporları ve belgeler atıf yapıyor; kanıt dosyaları scratch'te (satır 27) |
| 258 | `verification/verify_v042.py` | AKTARILMALI | `29a4155bf21538bd` | v0.4.2 R2 iş akışı modeli (yalnız standart Python, ağ yok); `TESTING_STRATEGY.md` §(model review) atıf yapıyor — dışarıda kalırsa atıf kırılır |
| 259 | `verification/verify_v042_output.txt` | AKTARILMALI | `2665e3cba825b0c1` | Model çıktısı (test çıktısı); `TESTING_STRATEGY.md`'de kanıt olarak atıflı → kanıt dosyası; geçici değil |

## 7. Aktarılmaması önerilen dosyalar (2)

| Dosya | Neden |
|---|---|
| `apps/web/pdp/i-d-added.png` | Elle alınmış, atıfsız, güncel olmayan ekran görüntüsü; kaldırılmış sahte iddiaları gösteriyor (R-1) |
| `apps/web/pdp/i-m-toast.png` | Aynı; kaldırılmış indirim gösterimini içeriyor (R-1) |

Kaynakta silinmez (sahip kuralı); yalnız aktarım listesine girmez.

## 8. Karar bekleyen dosyalar (1)

| Dosya | Neden | Seçenekler |
|---|---|---|
| `.gitignore` | Hedefte `.claude/` satırı olup olmayacağı; `/mystore/` satırı | §5 A / B / C |

## 9. Aktarım için eksik kalan koşullar

1. **M2 yedeğinin SHA-256 doğrulaması** — sahip bildirimi bekleniyor (ön koşul).
2. **`.gitignore` kararı** (§5).
3. **İki PNG'nin hariç tutulmasının onayı** (§7).
4. **Aktarım notu taslağının onayı** (Ek A) — metin ve hedef yol `docs/TRANSFER_NOTES.md`.
5. **Manifestin tek seferde yeniden üretilmesi** — aşağıdaki kararlarla:
   - aktarılacak: `docs/` 64 + `M3_DOCS_REVIEW.md` + `M3_TRANSFER_DECISIONS.md` + bu rapor (`M3_NON_DOCS_REVIEW.md`, sahip kararı gerekir) + `docs/` dışı 256 (+ `.gitignore` kararına göre);
   - aktarılmayacak: `CLAUDE_DIR_CLASSIFICATION.tsv`, `M3_TRANSFER_MANIFEST.tsv`, iki PNG, `archive/`, `.claude/` ve diğer hariç gruplar.
   Yeniden üretimden sonra bütün hash'ler ve D-39 6/6 yeniden doğrulanır.
6. **Bu raporun kendisinin aktarım durumu** — karar yok (önceki iki raporun aktarılması kararlaştırıldı; bu rapor için ayrı karar gerekir).
7. **Nihai aktarım onayı**, ardından ayrı ayrı: hedef klon, commit ve push onayları (D-39 hash kuralları `M3_TRANSFER_DECISIONS.md` §4).
8. GitHub denemesi (ayrı; faturalandırma ayarı sahip tarafından doğrulanmadan yok), G0, E-03, E-06 — aktarımdan bağımsız açık engeller.

## Ek A — `docs/TRANSFER_NOTES.md` taslağı (İngilizce; OLUŞTURULMADI)

> Taslak yalnız bu raporda durur. `YYYY-MM-DD` aktarım günüdür. Doğrulanmamış veya karara bağlanmamış hiçbir şey kesinleşmiş gibi yazılmamıştır; notu yayımlamadan önce bilgilerin aktarım günündeki durumla yeniden karşılaştırılması gerekir.

```markdown
# Transfer Notes

> This repository was created on YYYY-MM-DD from a snapshot of the owner's local development
> repository, as a single initial commit. No document was changed during the transfer. These notes
> explain how some statements in the documents should be read in this repository. They do not
> replace any document and do not change any decision.

## N1 — Older status statements

Statements such as "no application code", "Phase 0 not started", "Blocked by gate G0" or
"provider not chosen" in `docs/README.md`, `docs/PROJECT_STATUS.md` and `docs/phases/PHASE_00.md`
record the state on the dates those documents were written (2026-12-04 to 2026-12-07). They do not
describe the state at transfer time. At transfer time the repository contains a demo storefront
(`apps/web`, demo data only), API and admin skeletons and the shared `packages/*`; the work done under
the owner's approvals is described in the milestone reports in `docs/reports/`. Nothing is deployed,
and there is no real user, order or payment data. Gate G0 has **not** been recorded as complete.
`docs/PROJECT_STATUS.md` is a locked document and was not changed.

## N2 — The `archive/` folder

The folders `archive/docs-v0.1/` … `archive/docs-v0.4.2/` (and their `ARCHIVE_NOTE.md` files) that some
documents refer to are **not** in this repository. They are kept in the owner's local repository and
in the owner's backup archives.

## N3 — Earlier Git history and evidence files

The tags `docs-v0.x` and commit identifiers such as `48808f3`, `4e87c77` and `810359e` mentioned in
the documents belong to the earlier local repository (SHA-1). They do **not** exist in this
repository and are not related to its commits. That history is kept in the owner's local repository
and backup archives. Documents that refer to it: `docs/PROJECT_STATUS.md`, `docs/OPEN_QUESTIONS.md`,
`docs/README.md`, `docs/COD_LIFECYCLE.md`, `docs/DATABASE_DESIGN.md`, `docs/LOGISTICS_SYSTEM.md`,
`docs/TESTING_STRATEGY.md`, `docs/phases/PHASE_06.md`, `docs/reports/M0_6_BACKUP_PREPARATION.md`.
Measurement and evidence files that some reports and `spikes/ssr/RESULT.md` mention as being in a
temporary work area ("scratchpad") are not in this repository either.

## N4 — i18next

`docs/ARCHITECTURE.md`, `docs/I18N_RTL_GUIDE.md` and `docs/phases/PHASE_00.md` (P0-10) name i18next with
ICU as the target. Owner decision (2026-12-22): it is not added for now. `packages/i18n` uses the
built-in `Intl` APIs (plural forms with `Intl.PluralRules`, number and date formats, and a catalogue
check: `pnpm --filter @souq/i18n check:keys`). A new dependency would need a separate technical
evaluation.

## N5 — Active language

Arabic (right-to-left) is the only active language. Turkish and English are dormant: their
catalogues are kept, they are not offered in the interface, and `/en/...` and `/tr/...` redirect to
`/ar/...` with a temporary (302) redirect. `docs/MASTER_PLAN.md`, `docs/PRODUCT_REQUIREMENTS.md`
(FR-C-10) and `docs/phases/PHASE_00.md` (P0-11, P0-12, acceptance criterion 4) describe a three-language
target that does not apply in the current scope (`docs/STOREFRONT.md` §2.1,
`docs/I18N_RTL_GUIDE.md` §1.1).

## N6 — CI and branch protection

At transfer time this repository has **no running CI**. The local command `pnpm verify` (format
guard, lint, module boundaries, type checks, unit tests, builds, Playwright) is an **interim check,
not CI**: it does not run in a clean environment, it relies on the person or tool running it, it
skips the PostgreSQL integration tests when no database is available, and it does not count as
evidence for `docs/phases/PHASE_00.md` acceptance criterion 2 ("CI green on main"). Branch protection
is not available for this private repository on the current plan, so the rule "merge into `main`
only with a green check and a human review" (`docs/TESTING_STRATEGY.md` §5, `docs/DEVELOPMENT_GUIDE.md`
§1 and §6) is applied as a **process rule**.

## N7 — D-15

The sentence "[DECISION D-15] confirms Option A" in `docs/PAYMENT_INTEGRATION.md` is not a record of a
decision. **D-15 is open** (`docs/OPEN_QUESTIONS.md`, Priority 2). The proposed default for the pilot
is cash on delivery only.

## N8 — Search normalization file

`packages/i18n/normalize.ts`, named in `docs/CATALOG_AND_INVENTORY.md` §3, is
`packages/i18n/src/search.ts` (`normalizeForSearch`) in the current code.

## N9 — M1 sub-reports

The files `M1_1_REPORT.md` … `M1_7_REPORT.md` listed in the plan table of
`docs/reports/M1_0_DECISIONS.md` were never created. After the owner changed the working method (one
report per milestone), their content is covered by `docs/reports/M1_REPORT.md`.

## N10 — ADR status lines

The status lines of the ADRs in `docs/decisions/` (for example "Proposed (awaiting G0)") are kept as
written. Whether they are updated in the light of decision D-00 is a separate owner decision.

## N11 — Not transferred

Not in this repository: the local agent tooling folder `.claude/`, `archive/`, the earlier Git
history and tags, the `docs/*.zip` release bundles, backup archives, transfer preparation records
that list local files (`docs/reports/CLAUDE_DIR_CLASSIFICATION.tsv`,
`docs/reports/M3_TRANSFER_MANIFEST.tsv`) and two outdated screenshots (`apps/web/pdp/*.png`) that
show interface elements removed later.

## N12 — Demo data

The storefront serves a **demo catalog** (`apps/web/app/demo/`): stores, products and prices are
fictional examples. The pages say so, and search-engine indexing is refused while the demo catalog
is active.
```

Ek A notları:
- N11'deki iki PNG ve `.gitignore` maddeleri bu raporun önerilerine bağlıdır; sahip kararından sonra metin buna göre düzeltilir.
- N12 bu turda eklendi (R-2); N1–N11 `M3_TRANSFER_DECISIONS.md` §6'nın İngilizce karşılığıdır.
- Notta GitHub planı, faturalandırma, G0, E-03, E-06 hakkında kesin olmayan hiçbir ifade yok; "branch protection is not available … on the current plan" 2026-12-22 API yanıtına dayanır ve aktarım günü yeniden doğrulanmalı.
