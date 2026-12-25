# 1.0.11 Kaynak Arşivi — Aktarım Öncesi Kontrol

Tarih: 25 Aralık 2026

## Kaynak arşivi

`Ogretmen_Yonetim_Sistemi_1.0.11_Kaynak_ve_Denetim_2026-12-25(1).zip` bulundu ve açıldı. Arşiv 944,586 bayttır.

## Ana uygulama dosyaları

- `app/src/index.js`: 19,923 bayt; SHA-256 `62378eeac2db62aab09e7ff036ff3c7e76eafb864366795460a9c132673036e0`.
- `app/public/index.html`: 541,537 bayt; SHA-256 `928727999ed1929bc054fa2a604e70dc655a14b23181e3bb0eaae976a4eeab1a`.
- `app/public/sw.js`: 817 bayt.
- `app/public/manifest.webmanifest`: 346 bayt.
- İki D1 migration dosyası ve `package.json` mevcut.

## Statik doğrulamalar

- Worker `node --check`: başarılı.
- Ana HTML içindeki iki satır içi JavaScript bloğu `node --check`: başarılı.
- Uygulama SHA-256 manifestindeki temel dosya değerleri: eşleşiyor.
- Kaynaklarda bilinen biçimlerde API key, bearer token veya private key eşleşmesi bulunmadı. Bu, kapsamlı secret taraması veya güvenlik sertifikası değildir.

## Yayın ve gizlilik kararı

`wrangler.toml` içinde canlı D1 `database_id`, Worker adı ve AI yapılandırması bulunuyor. Depo herkese açık göründüğü için bu dosya olduğu gibi yayımlanmamalı. GitHub'a aktarımda canlı veritabanı kimliği çıkarılmış örnek yapılandırma kullanılmalı; canlı dağıtım ayarları değiştirilmemeli.

## Sıradaki aktarım adımları

1. Worker ve statik arayüzü ayrı kaynak dosyaları olarak aktar.
2. PWA ikonları ve manifest dosyalarını aktar.
3. `wrangler.toml` yerine placeholder database_id içeren `wrangler.example.toml` ekle.
4. GitHub'dan dosyaları tekrar okuyup hash ve içerik doğrulaması yap.
5. Ayrı test Worker ve test D1 oluşturulmadan canlı dağıtım yapma.

Bu kayıt, kaynak aktarımının tamamlandığı anlamına gelmez. Canlı Cloudflare kaynakları veya D1 verileri değiştirilmemiştir.
