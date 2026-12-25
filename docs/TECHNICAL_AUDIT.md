# Teknik Denetim — 1.0.11 Kaynak Tabanı

Denetim tarihi: 25 Aralık 2026  
Depo: `mpeksoy1/ogretmen-yonetim-sistemi`  
Dal: `main`

## Kaynak sürümü kararı

Ana geliştirme tabanı olarak 25 Aralık 2026 tarihli **Öğretmen Yönetim Sistemi 1.0.11 Kaynak ve Denetim** paketi seçildi. Bu paket; Cloudflare Worker API'sini, statik PWA arayüzünü, iki D1 migration dosyasını ve istemci tarafında AES-256-GCM şifreli eşitleme akışını birlikte içeriyor.

Paket içindeki temel dosyalar:
- `app/src/index.js` — Worker API (19,923 bayt)
- `app/public/index.html` — 1.0.11 arayüzü (541,537 bayt)
- `app/public/manifest.webmanifest`, `app/public/sw.js` — PWA tanımları ve service worker
- `app/migrations/0001_init.sql`, `0002_encryption_salt.sql` — D1 şeması
- `app/wrangler.toml`, `app/package.json` — dağıtım ve proje yapılandırması
- `app/README_KURULUM_TR.md`, `app/SECURITY_TEST_REPORT_TR.md` — kurulum ve yerel test notları

1.0.9 arayüzü ve 1.0.10 Deneme8 uyumlu kaynakları pakette `reference/` altında tarihsel karşılaştırma amacıyla tutuluyor. Bunlar ana sürüm yerine geçirilmemelidir.

## Kaynak doğrulama

- 1.0.11 Worker `src/index.js`: `node --check` başarılı.
- HTML içindeki iki satır içi JavaScript bloğu: `node --check` başarılı.
- İki D1 migration dosyası boş SQLite veritabanında sıralı uygulandı.
- PWA manifest JSON olarak ayrıştırıldı.
- ZIP bütünlüğü ve SHA-256 manifesti doğrulandı.
- 1.0.11 HTML SHA-256: `928727999ed1929bc054fa2a604e70dc655a14b23181e3bb0eaae976a4eeab1a`.
- 1.0.10/1.0.9 referans HTML SHA-256: `3e8151e309723c2ada706cebe2ff9718c5b5547f12730f9cc94f04f7496b1a05`. Dolayısıyla iki arayüz birebir aynı değildir; eski uyumluluk notundaki eşitlik iddiası doğru değildir.

Bu testler statik/yerel doğrulamalardır; canlı Cloudflare veya gerçek iPhone uçtan uca testi değildir.

## Canlı Cloudflare — salt okunur bulgular

25 Aralık 2026'da Cloudflare API üzerinden:
- `ogretmen-yonetim-ai` ana Worker'ı ve `deneme8` ön yüz Worker'ı incelendi.
- Ana Worker'ın `AI` ve `DB` kaynak binding'leri ile `deneme8` Worker'ına `DENEME8` service binding'i doğrulandı.
- Ana Worker'ın canlı dağıtımının 15 Aralık 2026 sürümü olduğu; `deneme8` dağıtımının 4 Aralık 2026 sürümü olduğu görüldü.
- D1'de `users`, `sessions`, `password_resets`, `user_data` ve `api_events` tabloları; `users.encryption_salt` kolonu bulundu.
- D1 incelemesi şema metaverisiyle sınırlı kaldı; kullanıcı kayıtları veya öğrenci verileri okunmadı.

Canlı ayarlara, Worker koduna, D1 verilerine veya dağıtıma müdahale edilmedi.

## GitHub aktarım durumu

- GitHub hesabı: `mpeksoy1`.
- Depo: `mpeksoy1/ogretmen-yonetim-sistemi`.
- İlk dokümantasyon commit'leri başarıyla oluşturuldu:
  - `9722bc4` — başlangıç README
  - `4f1aec2` — ürün gereksinimleri ve yol haritası
  - `4facd15` — ilk teknik denetim
  - `56dc366` — canlı Cloudflare/D1 bulgularıyla denetim güncellemesi
- 1.0.11 D1 migration dosyaları `app/migrations/0001_init.sql` ve `0002_encryption_salt.sql` GitHub'a aktarıldı. Worker kodu, statik HTML/varlıklar, `wrangler.toml` ve paket dosyası henüz aktarılmadı. Bu nedenle depo henüz dağıtılabilir uygulama deposu değildir.

## Açık güvenlik ve yayın engelleri

1. 1.0.11 Worker ve PWA kaynaklarını GitHub'a aktar; secret, token ve kişisel veri taraması yap.
2. D1 yedeğini al; migration geçmişini doğrula. `encryption_salt` kolonu canlı şemada bulunduğundan `0002` migration'ını körlemesine tekrar çalıştırma.
3. 1.0.11'i canlı Worker'a doğrudan dağıtma. Önce ayrı test Worker ve test D1 ortamı oluştur.
4. `/api/health`, kayıt/giriş/çıkış, oturum iptali, yetkisiz erişim, şifreli sync ve yanlış şifre senaryolarını test et.
5. Gerçek iPhone Safari/PWA, cache, çevrimdışı ve geri yükleme testlerini tamamla.
6. Parola sıfırlama, MFA, dağıtık IP rate-limit, bağımsız penetrasyon testi ve KVKK değerlendirmesi tamamlanmadı.
7. Gerçek öğrenci/veli verileriyle kullanım için onay verilmiş değildir; geliştirme testlerinde sentetik veri kullan.

## Değişiklik güvenliği

- Canlı dağıtım yapılmadı.
- Üretim D1 verisi değiştirilmedi veya silinmedi.
- Secret değerleri GitHub'a yazılmadı.
- 1.0.11, test ortamında doğrulanması gereken aday kaynak sürümüdür; üretime hazır/güvenlik sertifikalı olarak tanımlanamaz.
