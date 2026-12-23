# M3 Prep — PB Ek Testi: Boşta Bağlantı Varken Veritabanı Yeniden Başlatma

Tarih: 2026-12-23 (UTC). Yalnızca bu test yapıldı; depo dışında. PB raporunun §7'sindeki geçersiz senaryonun yerine geçer (o rapor değiştirilmedi).

## 1. Sonuç

| | A (mevcut kaynak) | B (BP5 prototipi) |
|---|---|---|
| Koşu sayısı | **1** (ilk çökmede duruldu) | 5 |
| PostgreSQL kapanınca süreç | **Çöktü** (çıkış kodu 1, kapatma komutundan 115 ms sonra) | 5/5 ayakta |
| Kesinti sırasında `/healthz` | bağlantı reddedildi (12/12) | 200 (12/12) |
| Kesinti sırasında `/readyz` | bağlantı reddedildi (12/12) | 503 (12/12) |
| PostgreSQL açıldıktan sonra | süreç yok; tüm istekler reddedildi | ilk yoklamadan itibaren `/readyz` 200 (20/20) |
| Sonraki sorgular | **başarısız** (sunucu yok) | `/pb/dup` 5/5 veritabanına ulaştı (beklenen 23505), eşzamanlı `/readyz` 5/5 200 |
| Değerlendirme | **Başarısız koşu** | Toparladı (bu koşullarda) |

A'daki neden: havuzda `error` dinleyicisi yok. Boştaki bağlantı kesilince `pg-pool` hatayı havuza iletiyor, Node bunu "Unhandled 'error' event" olarak fırlatıyor ve süreç kapanıyor. Hata: `57P01 terminating connection due to administrator command`. Bu, planda koddan okunarak yazılan bulgunun (A5.1) çalışırken doğrulanmasıdır.

## 2. Ön koşul ve kanıt: bağlantı gerçekten açık ve boştaydı

Her koşuda yeniden başlatmadan önce:

- 5 eşzamanlı `/readyz` (uygulamanın kendi yolu, `SELECT 1`) 200 döndü.
- `pg_stat_activity` **5 adet `idle` bağlantı** gösterdi (son sorgu `SELECT 1`).
- Bu bağlantıların istemci portları sunucu sürecine ait soketlerle eşleşti (`/proc`).
- Sonrasında PostgreSQL kaydında koşu başına **5 adet** `terminating connection due to administrator command` satırı var; yani o 5 bağlantı açıkken kesildi.

6/6 koşuda bu koşullar sağlandı.

## 3. Yöntem

Yöntem ilk yeniden başlatmadan önce yazıldı (`METHOD_DB.md`, özet `a80e88e3c9ba6993…`).

- Aynı PB kopyaları, derlemeler, ön yükleyici, başlatma komutu; `NODE_ENV=production`. Özetler testten önce doğrulandı. Sunucu 0., PostgreSQL 1. çekirdekte.
- Her koşuda yeni süreç. `pg_ctl stop -m fast`, 3 sn kesinti (250 ms arayla yoklama), aynı ayarlarla `pg_ctl start`, 5 sn yoklama, ardından 5 sorgu + 5 eşzamanlı `/readyz`.
- Arka planda yük yok. Bu bir davranış testi; performans ölçümü değil.
- Sıra: önce B (5), sonra A. Durma kuralı: A çökmesi, B çökmesi veya toparlayamaması, geçersiz ön koşul, betik hatası, konteyner yeniden başlaması. Test boyunca açılış saati değişmedi (15:21:23).

**Betik hatası (ilk yeniden başlatmadan önce):** ön koşul denemesinde port sabitini yanlış yazmıştım (55432 yerine 55439), bu yüzden boşta bağlantı 0 göründü. Yalnızca bu sabit düzeltildi, deneme tekrarlandı ve yöntem ondan sonra işletildi. İlk deneme çıktısı ve eski betik kanıtta.

## 4. B'nin günlükleri (koşu başına, 5 koşuda aynı)

| Sayı | Düzey | İleti | Hata alanları |
|---|---|---|---|
| 5 | warn | `idle database connection error` | `DatabaseError`, `57P01`, rutin `ProcessInterrupts` |
| 12 | warn | `readiness check failed` | `ECONNREFUSED`, `syscall: connect` |
| 5 | error | `unhandled error` (bilerek yapılan `/pb/dup`) | `DrizzleQueryError` → `23505` |

B'nin stderr çıktısı 5 koşuda da boş.

## 5. A'nın çökme çıktısı — ek güvenlik bulgusu

Çökme çıktısı uygulama günlükleyicisinden geçmiyor; ham metin olarak stderr'e yazılıyor (yaklaşık 10 KB). `pg-pool` hata nesnesine bağlantı istemcisini eklediği için çıktıda **veritabanı kullanıcı adı, veritabanı adı, adres ve port** ile istemcinin iç alanları görünüyor. Parola alanı `pg` kodunda listelenmeyecek şekilde tanımlı ve çıktıda görülmedi; ancak bu testte parola yoktu, dolayısıyla **parolanın sızmadığı sınanmadı**.

## 6. Sınırlamalar

- A için tek gözlem var (durma kuralı gereği). Koddaki neden kesin olsa da tekrar sayısı 1.
- Yalnızca **boştaki** bağlantı kesildi. Sorgu veya işlem sürerken kesilme **sınanmadı**; B'nin kullanımdaki bağlantı dinleyicisi bu testte devreye girmedi.
- Kesinti yaklaşık 3,2 sn ve yük yok. Uzun kesinti, yük altında yeniden başlatma, ağ kopması ve sessizce ölen bağlantı sınanmadı.
- Tek makine, yerel döngü, `trust` kimlik doğrulaması.
- A'nın bir süreç yöneticisi altında yeniden başlatılıp başlatılmayacağı bu testin konusu değil.

## 7. Kanıtlar ve durum

`pb_db_yeniden_baslatma_kanit.tar.gz` (sohbetten gönderildi): yöntem, betik (iki sürüm), ön koşul çıktıları, koşu sonuçları, sunucu günlükleri, stderr ve koşu başına PostgreSQL kaydı. Geçici PostgreSQL durduruldu; veri dizini silinmedi.

Uygulama kaynağı, testler, yapılandırma, plan, D-39 ve manifest değiştirilmedi. A0–A5 başlatılmadı; commit, push, PR, merge, deploy yapılmadı. Onayınızı bekliyorum.
