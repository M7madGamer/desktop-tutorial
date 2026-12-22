# M3 — Aktarım Manifesti Son Sürüm İncelemesi

> Tarih: 2026-12-22 · Hazırlayan: kodlama asistanı (insan incelemesi değildir)
> Sahip bildirimi (2026-12-22): **M2 yedeğinin SHA-256 doğrulaması tamamlandı, beklenen hash ile birebir eşleşti** — aktarım ön koşulu karşılandı.
> **Bu turda yapılan tek işlem:** `docs/reports/M3_TRANSFER_MANIFEST.tsv` yeniden üretildi ve doğrulandı; bu rapor yazıldı. Dosya aktarımı, hedef klon, stage, commit, push, GitHub Actions, `.gitignore` veya `docker-compose.yml` değişikliği yok; D-39 dosyalarına dokunulmadı; M3 başlamadı. **Nihai aktarım onayı bekleniyor.**

## 1. Uygulanan kararlar

| Kaynak | Karar | Manifestteki karşılığı |
|---|---|---|
| `M3_TRANSFER_DECISIONS.md` §1 K1 | `CLAUDE_DIR_CLASSIFICATION.tsv` aktarılmaz; `.claude/` tamamen hariç | HARİÇ; `.claude/` (175 dosya) listede hiç yok |
| §1 K2 | 15 ADR aday, durum satırları değişmez | 15 ADR AKTARILACAK, hash'leri incelenen değerle aynı |
| §1 K3 | `archive/` ve eski Git geçmişi aktarılmaz | `archive/` 309 dosya HARİÇ; `.git/` evrende yok |
| §8 D1 | `.gitignore` Seçenek A: kaynak aynen; hedefe yalnız `.claude/` satırı | `.gitignore` AKTARILACAK (kaynak hash'i); `.claude/` satırı aktarım sırasında hedefte eklenecek, kaynak dosya değişmez |
| §8 D2 | İki eski PNG hariç; kaynakta silinmez | `apps/web/pdp/i-d-added.png`, `i-m-toast.png` HARİÇ; dosyalar yerinde |
| §8 D3 | `docs/TRANSFER_NOTES.md` onaylı taslak; dosya henüz oluşturulmayacak | Dosya yok → listede yok (§5) |
| §8 D4 + sahip kararı | `M3_DOCS_REVIEW.md`, `M3_TRANSFER_DECISIONS.md`, `M3_NON_DOCS_REVIEW.md` denetim kaydı olarak aktarılır | Üçü AKTARILACAK |
| Sahip kararı | `M3_TRANSFER_MANIFEST.tsv` aktarılmaz | Manifest kendini listelemez (doğrulandı) |
| §8 D5 | `docker-compose.yml` değişmez | AKTARILACAK, kaynak hash'i incelemedekiyle aynı |

## 2. Manifest özeti

| | Değer |
|---|---|
| Dosya | `docs/reports/M3_TRANSFER_MANIFEST.tsv` |
| SHA-256 | `3e6b9101f96a1572c70de5ba560849ac5cbbe7dc65ca68f83f0cf0d9d52d40c1` |
| Önceki sürüm | scratch'te yedeklendi (aynı yol, `.prev.tsv`) |
| Evren | `git ls-files -co --exclude-standard` − `.claude/` − manifestin kendisi = **636 dosya** |
| **AKTARILACAK** | **324 dosya, 2 162 046 bayt** |
| **HARİÇ** | **312 dosya** |
| KARARSIZ | **0** |

**AKTARILACAK dağılımı:** `apps/` 163 · `packages/` 80 · `docs/` 67 · kök yapılandırma 10 · `scripts/` 1 · `spikes/` 1 · `verification/` 2 = 324.
- `docs/` 67 = `M3_TRANSFER_DECISIONS.md` §2'deki 64 + üç denetim raporu.
- `docs/` dışı 257 = `M3_NON_DOCS_REVIEW.md`'deki 256 AKTARILMALI + `.gitignore` (D1).

**HARİÇ dağılımı:** `archive/` 309 · `docs/reports/CLAUDE_DIR_CLASSIFICATION.tsv` 1 · `apps/web/pdp/*.png` 2 = 312.

**Manifestte hiç yer almayanlar (evren dışı):** `.claude/` (175), `.git/`, `mystore/`, `docs/*.zip` (6), `node_modules`, `build`, `dist`, `.react-router`, `coverage`, önbellekler, `.env` (yok), yedek arşivleri, manifestin kendisi, bu rapor (§5).

## 3. Doğrulama sonuçları

Manifest üretildikten sonra ayrı bir betikle, manifest dosyası yeniden okunarak:

| Kontrol | Sonuç |
|---|---|
| Satır sayısı | 636 (324 + 312) |
| Her satırda yol var, boyut ve SHA-256 diskle aynı | 636/636 — uyuşmazlık **0** |
| Tekrarlanan yol | **0** |
| Manifest kendini listeliyor mu | **Hayır** |
| Evrenle karşılaştırma | Eksik **0**, fazla **0** |
| AKTARILACAK içinde yasak yol (`.claude/`, `archive/`, `mystore/`, `.git/`, iki PNG, `CLAUDE_DIR_CLASSIFICATION.tsv`, manifest, `node_modules`, build/dist, `.zip`, `.env`) | **0** |
| Onaylı listelerle karşılaştırma (`M3_TRANSFER_DECISIONS.md` §2 ve `M3_NON_DOCS_REVIEW.md` §6'daki 321 dosyanın incelemedeki SHA-256'sı) | **Değişmiş 0** — 321/321 aynı |
| Onaylı olup diskte bulunmayan dosya | **0** |
| Onaylı listede olmayan aday (kararsız) | **0** |
| D-39 | **6/6** (§4) |

## 4. D-39 bütünlüğü

| Dosya | SHA-256 (kayıtlı = disk = manifest) | Durum |
|---|---|---|
| 🔒 `docs/AUTH_AND_ACCESS_CONTROL.md` | `87ee82d3479cc1021d5697627b15f1f6a9634ace7e59cf74b396b96f92741147` | AKTARILACAK |
| 🔒 `docs/DEPLOYMENT.md` | `531499fbf71e1ee4d160aea1b1c3a909e629fcd429141b2a78539eca1c92dbea` | AKTARILACAK |
| 🔒 `docs/EXTERNAL_DEPENDENCIES.md` | `fc41f78733b842b19177a3e707bee3f2762e4f6f63d630733ecb84298697a4eb` | AKTARILACAK |
| 🔒 `docs/OPEN_QUESTIONS.md` | `25951d46cf4154e24192771095da419f6a7bfa55963d0c7920406ee9b9f5a0df` | AKTARILACAK |
| 🔒 `docs/PROJECT_STATUS.md` | `cb528a435a4835a51f35a7d2e9c3d1340c3e011cde63ebd97486e24a5d7137d4` | AKTARILACAK |
| 🔒 `docs/RISK_REGISTER.md` | `227c0c6f7f18397bc67945f7b2bd255942d48df67a4e86415a1b1c77912676fe` | AKTARILACAK |

Üretimden önce ve sonra 6/6 kayıtlı değerlerle aynı; çalışma ağacı farkı kayıtlı yedek farkla bayt bayt aynı. Hiçbiri değiştirilmedi.

## 5. Ayrı raporlanan durumlar

**Eksik:** yok.
**Fazla (onaysız aday):** yok.
**Değişmiş (incelemeden sonra içeriği değişen onaylı dosya):** yok.

**Kararsız / manifest dışı kalan iki dosya:**

| Dosya | Durum | Neden |
|---|---|---|
| `docs/TRANSFER_NOTES.md` | **Oluşturulmadı** → manifestte yok | D3: onaylı taslak (`M3_NON_DOCS_REVIEW.md` Ek A); oluşturmadan önce zamana bağlı ifadeler yeniden kontrol edilecek (`M3_TRANSFER_DECISIONS.md` §8 listesi). Oluşturulduktan sonra manifeste eklenmesi ve hash'inin kaydedilmesi gerekir |
| `docs/reports/M3_MANIFEST_FINAL_REVIEW.md` (bu rapor) | Manifest üretildikten **sonra** oluşturuldu → manifestte yok; **aktarım durumu kararlaştırılmadı** | Sahip kararı gerekir (diğer denetim raporları gibi aktarılması mı). Aktarılacaksa manifest bir kez daha güncellenmeli |

**Denetim raporlarının bugünkü hash'leri (manifestle aynı):**
- `M3_DOCS_REVIEW.md` — `82806d987be1209e94abaff86ee7778222646b816289f4a29fbde76052b86b59`
- `M3_TRANSFER_DECISIONS.md` — `6c37d303b4fac2c77d0671c48f491517e91d16e1079b9c500afcbe203be7a648` (Section 8 dahil, sahip onaylı)
- `M3_NON_DOCS_REVIEW.md` — `33d71d85b4c6b908fda81fcc707e397f7b202e33b68904197f3e5775c4616d0c`

**Önceki manifestten fark:** önceki sürümdeki bütün yollar yerinde; yeni yollar yalnız üç denetim raporu. Durumlar değişti: `CLAUDE_DIR_CLASSIFICATION.tsv` ve iki PNG ADAY → HARİÇ; `archive/` HARİÇ-ŞİMDİLİK → HARİÇ; diğer adaylar ADAY → AKTARILACAK.

## 6. Nihai aktarım onayı için kalan konular

1. **Nihai aktarım onayı** (bu manifest, SHA-256 `3e6b9101…`).
2. `docs/TRANSFER_NOTES.md`: zamana bağlı ifadelerin yeniden kontrolü ve dosyanın oluşturulma onayı; sonra manifeste eklenmesi.
3. Bu raporun (`M3_MANIFEST_FINAL_REVIEW.md`) aktarılıp aktarılmayacağı.
4. Aktarım adımları için ayrı ayrı onaylar: hedef klon (geçici, SHA-256; eski `mystore` klonu kullanılmaz) → açık listeyle kopyalama → hedef `.gitignore`'a `.claude/` satırı (D1) → kopyada 324 hash + D-39 6/6 kontrolü → commit → push → yeniden klonlayıp doğrulama (`M3_TRANSFER_DECISIONS.md` §4).
5. Aktarımdan bağımsız açık konular: Docker Compose localhost bağlaması (D5), ADR durumları, D-15, G0, E-02 Actions denemesi (önce faturalandırma ayarı), E-03, E-06.

Manifest manifestin yeniden oluşturulmasından sonra durdum; hiçbir dosya hedef depoya kopyalanmadı.
