# M3 Öncesi — Karar Özeti (BP5 sonrası)

> Tarih: 2026-12-23 · Hazırlayan: kodlama asistanı (insan incelemesi değildir).
> **Yalnız karar hazırlığı.** Hiçbir karar verilmiş sayılmaz; A0–A5, PB, W1/W2 ve M3 başlamadı.
> Referans: `M3_PREP_IMPLEMENTATION_PLAN.md` sürüm 5, dördüncü güncelleme (`961fef9b9e192da3…`; aşağıda "Plan"), `M3_PREP_BP5_REPORT.md`.
> **Kapanmış olanlar yeniden sorulmuyor:** `stack` okunmaz; mesaj ve alan izin listeleri; üç BP4 sıkılaştırması; `redaction.test.ts` güncellemesi (A2'de); sunucu üretimi `X-Request-Id`; `withTransaction` M3'te; D6 tablosunun `412` dışındaki satırları.

## 1. Sıra

| Sıra | Karar veya iş | Kim | Neye bağlı |
|---|---|---|---|
| 1 | PB eşikleri ve PB'yi çalıştırma izni | Siz | BP5 (hazır) |
| 2 | A0–A5 uygulama izni (plan metninin birleştirilmesi, A2m yapılandırması ve `X-Request-Id` değişikliği dahil) | Siz | 1'in sonucu |
| 3 | Uygulanan kodun E-06 incelemesi | İnsan incelemeci (atamak sizde) | 2 |
| 4 | G0 kaydı (bağımsız; istediğiniz an) | Siz | yok |
| 5 | `412` ve E-03 düzeni | Siz; inceleme insanda | M3 uç listesi |
| 6 | M3 başlatma izni | Siz | 2, 3 veya zamanlama kararınız, 4, 5 |
| — | B (`beforeAll`) | Siz | bağımsız |
| — | W1, W2 | Siz | gerçek kullanıcı verisinden önce; W2 ayrıca D-08'e bağlı |

PB'nin önde olmasının nedeni: ölçüt aşılırsa tasarım, depoya taşınmadan düzeltilir. Bu, Plan §1'deki "PB, BP'ye bağlı" sırasıyla uyumludur.

## 2. Sizin karar vereceğiniz konular

### 2.1 PB kabul eşikleri (Plan, PB)
- **Öneri** (200 istek/sn'de, bugünkü ayara göre): p95 artışı ≤ max(%5, 1 ms); doygunluk hacmi düşüşü ≤ %10; p99 olay döngüsü gecikmesi artışı ≤ 5 ms; 10 dakikalık koşunun son 5 dakikasında RSS büyümesi < %5. PB, BP5 prototipi üzerinde depo dışında koşar.
- **Gerekçe:** Plandaki "≤ %5 veya ≤ 1 ms" hangisinin geçerli olduğunu, "belirgin artmıyor" ise sayıyı söylemiyor. 1,7 → 8,3 µs ölçümü artık kullanılmayan `sanitize` tasarımına aittir; güncel tasarımın maliyeti ölçülmedi. Eşikler ölçümden türetilmedi, öneridir.
- **Güvenlik:** yavaş loglama hizmeti tıkayabilir. Aşılırsa güvenlik kuralları gevşetilmez; kod iyileştirilir ve güvenlik testleri yeniden koşulur. Plandaki "`sanitize` sınırlarını düşür" geri dönüşü artık geçerli değil.
- **Bakım:** ölçüm betiği saklanırsa sürüm yükseltmelerinde yinelenebilir. Kapsayıcı ölçümü üretimi temsil etmez.
- **Bağımlılık:** yeni paket yok. A0–A5 iznini etkiler.

### 2.2 A0–A5 uygulama izni (Plan, A0–A5, §V5)
- **Öneri:** tek izin; içeride sıralı denetim noktaları (A0 → A1 → A2+A2m → A3 → A4 → A5), her birinde test. Ayrı ayrı onay istenmez. `withTransaction` kapsam dışıdır.
- **Gerekçe:** adımlar tek tek bağımsız değil: A2'nin `route` alanı A3'teki rota kaydını, A1'in `syscall` alanı kısmen A5'teki sunucu kurulumunu gerektirir; çalışma anı mesaj kısıtı `main.ts` çağrılarını da değiştirir.
- **İlk iş, plan metninin birleştirilmesi (yalnız belge):** Plan §A2 hâlâ özyinelemeli `sanitize`'ı anlatıyor (V5.5 bunu geçersiz kılıyor); §D dosya listesinde `errorOrigin`, `sqlstates`, `inspect`, `logFields`, `logMessages` yok; §F'de kapanmış maddeler duruyor. Yeni karar değildir; yanlış kuralın uygulanmasını önler.
- **A2m yapılandırması:** lint kuralını kabul ettiniz ama `packages/config` değişikliğine henüz izin vermediniz. İzne dahil edilmesini öneririm: çalışma anı kısıtı ihlali yalnız logda gösterir, lint geliştirme anında yakalar. Atlatma yolları kalır (Plan A2m).
- **Güvenlik:** E06-F2 (sorgu dizgesi), F3 (derin maskeleme), F4 (`/readyz` hata nesnesi), F5 (`X-Request-Id`) ve süreç/havuz boşlukları ele alınır.
- **Bakım:** teşhis bilgisi belirgin azalır (mesaj ve yığın yok); yeni log mesajı veya alanı listeye eklenmeden çalışmaz; `pg` iç API'si sürüm yükseltmede test ister.
- **Geri alma:** `apps/` yerel Git'te izlenmiyor; GitHub dalındaki kopya eskidir. Tek geri dönüş A0 arşividir; size teslim edilir ve saklamanız gerekir.
- **Bağımlılık:** 2.1, 2.3. Yeni paket yok. Manifest güncellemesi ayrı izindir ve bu izne dahil değildir.

### 2.3 `X-Request-Id` sözleşme ve test değişikliği (Plan A3.2)
- **Öneri:** A3 ile aynı değişiklikte uygulanmasına izin verin: `API_CONTRACTS.md` "Request ID" satırı, `app.test.ts`'te 1 test, `cors.test.ts`'te 1 test. `API_CONTRACTS.md` D-39 altılısında değildir.
- **Gerekçe:** seçimi yaptınız; yalnız uygulama izni eksik. Kod, sözleşme ve test ayrı ilerlerse birbiriyle çelişir.
- **Güvenlik:** istemci log korelasyonunu yanıltamaz, kimlik alanına kişisel veri koyamaz.
- **Bakım:** istemci kendi kimliğiyle eşleştiremez; yanıttakini okur. `apps/web` ve `apps/admin`'de başlığı gönderen kod bulunmadı. CORS izni korunur.
- **Bağımlılık:** 2.2'nin parçası. Testler gevşetilmez, yeni davranışı doğrular.

### 2.4 D6 / `412` (Plan C.2)
- **Öneri:** `412` **saklanmasın**. Sıra: önce idempotency kaydı aranır (başarılı isteğin tekrarı saklı yanıtı alır), sonra işlem içinde kilit altında `ETag` denetlenir; uyuşmazlıkta anahtar dahil her şey geri alınır. `request_hash` `If-Match`'i içersin.
- **Gerekçe:** `412` durumunda hiçbir iş yapılmaz; istemci kaydı yeniden okuyup aynı anahtarla deneyebilir. Saklanırsa anahtar gereksiz yere harcanır.
- **Güvenlik:** çifte işlem riski doğurmaz. Sıra ters kurulursa başarılı bir isteğin tekrarı yanlışlıkla `412` alır; testi şart.
- **Bakım:** tabloya bir istisna eklenir; sözleşmeye yazılmalıdır.
- **Bağımlılık:** sözleşme hem `Idempotency-Key` hem `If-Match` isteyen uçları tek tek yazmıyor. **A0–A5'i etkilemez;** M3 uç listesi netleşene kadar bekleyebilir.

### 2.5 W1 — web uygulama hata logları (Plan W1)
- **Öneri:** A1'den sonra, ayrı küçük iş. Yeni ortak paket açmadan web içinde küçük bir güvenli yazıcı (yalnız hata sınıfı ve sabit mesaj).
- **Gerekçe:** API değişiklikleri web'i kapsamaz. Web veritabanına bağlanmadığı için kaynak doğrulama katmanına gerek yok.
- **Güvenlik:** hata nesnesi kullanıcı girdisi taşıyabilir. Bugün gerçek veri ve dağıtım yok.
- **Bakım:** iki ayrı yazıcı oluşur; kural değişirse ikisi de güncellenir.
- **Bağımlılık:** yeni paket yok.

### 2.6 W2 — web erişim logu (Plan W2)
- **Öneri:** şimdi karar vermeyin; barındırma (D-08) ile birlikte, gerçek kullanıcıdan **önce** kapatılacak engel olarak kaydedilsin. Aday: (a) kendi sunucu dosyası.
- **Gerekçe:** tam URL bugün yazılıyor (ölçüldü); ama vekil/CDN logları da URL yazacağından çözüm barındırmayla birlikte tasarlanmalı.
- **Güvenlik:** `?q=` alanına telefon veya adres yazılabilir.
- **Bakım:** (a) sunucu davranışını elle sürdürmek; (b) yamayı her sürümde yenilemek; (c) barındırma süzgecine güvenmek.
- **Bağımlılık:** (a) `express`, `@react-router/express`, `compression` doğrudan bağımlılık olur; ayrı onay ister.

### 2.7 B — `packages/money` `beforeAll` (Plan B)
- **Öneri:** uygulayın (prensipte kabul ettiniz; yalnız ekleme).
- **Gerekçe / etki:** kararsız test zaman aşımını giderir; güvenlik testlerinin güvenilirliği artar. Yavaş CI'da `apps/web` kancası yine aşabilir. Geri alma: blok silinir.
- **Bağımlılık:** yok.

### 2.8 G0 kaydı ve M3 kapısı
- **Öneri:** G0 kaydını M3 izninden ayrı tutun; güncel metin `M3_PREP_FINAL_DECISIONS.md` §6'dadır. Kilitli belgeler için ayrıca D-39 onayı gerekir.
- **M3 izninde netleşmesi gereken tek çelişki:** `M2_REPORT.md` "E-01, E-03, E-06 çözülmeden M3 uygulaması yok" diyor; `M0_REPORT.md` E-03 ve E-06'yı **kabul** koşulu sayıyor. **Önerim:** inceleme yapılmadan M3'e başlanabilsin, fakat M3 incelemesiz **kabul edilmesin**. Daha sıkı okuma (incelemesiz başlanmaz) daha güvenlidir ve incelemeci bulunana kadar M3'ü bekletir.
- **Güvenlik / bakım:** gevşek okumada inceleme bulgusu yazılmış kodu değiştirtebilir.
- **Bağımlılık:** incelemecinin atanması. A0–A5 için G0 şartı planda yazılı değildir; izin sizindir.

## 3. İnsan güvenlik incelemesi gerektirenler

Bunlar sizin onayınızla kapanmış sayılmaz (Plan §E). İncelemeci henüz atanmadı.

| İnceleme | Nokta (Plan §E) | Ne zaman | Önerilen bakış |
|---|---|---|---|
| E-06 | H1–H3: mesajsız loglama, SQLSTATE ve kaynak doğrulama, tanımlayıcı adları | A0–A5 uygulandıktan sonra, M3 kabulünden önce | V5.6 ve `pg` iç API bağımlılığı |
| E-06 | H4–H7, H11: izin listeleri, lint atlatma, rota ve `X-Request-Id`, ölümcül hata çıkışı, `Proxy` sırası | aynı | H4 metni V5.5'e göre güncellenmeli |
| E-06 | CORS ve API iskeleti; açık bulgular (F6–F12) | aynı; F8–F10, F12 barındırma sonrası | `E06_SECURITY_REVIEW_CHECKLIST.md` |
| E-03 | H8–H10: `withTransaction`, rol ve yetki matrisi, D6 akışı ve saklanan yanıttaki kişisel veri | M3 sırasında, kabulden önce | `E03_TECHNICAL_REVIEW_PACKAGE.md` |
| Ayrı | H12: web logları ve W2 yolu | W uygulanınca | — |

İncelemeyi A0–A5'in önüne koymayı **önermiyorum**: incelemeci belli değil ve uygulanmış kod, taslaktan daha anlamlı incelenir. Bedeli: bulgular yeniden çalışma gerektirebilir.

## 4. Sizden beklenen yanıtlar

1. PB eşikleri (2.1) ve PB'yi çalıştırma izni.
2. A0–A5 izni şimdi mi, PB sonucundan sonra mı (önerim: sonra).

Diğerleri (2.3–2.8) sırası gelince yanıtlanabilir.
