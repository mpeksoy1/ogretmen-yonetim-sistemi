# Güvenlik çalışması — yerel doğrulama raporu

## Tamamlanan kapsam
- Tarayıcı tarafında AES-256-GCM ile şifreli bulut yedeği oluşturma/açma akışı.
- Anahtar türetme: PBKDF2-SHA-256, 310.000 iterasyon.
- Her şifreleme işleminde rastgele 96-bit IV.
- Şifreli zarf doğrulaması ve sunucunun açık JSON eşitlemesini reddetmesi.
- Kullanıcıya özel `encryption_salt` alanı için ek migration.
- `/api/health` şifreli eşitleme hazır bilgisini yalnızca bu sürümdeki API davranışına göre bildirir.

## Yerel test sonuçları
- Worker JavaScript sözdizimi kontrolü: başarılı.
- HTML içindeki satır içi JavaScript sözdizimi kontrolü: başarılı.
- Şifrele/aç round-trip testi: başarılı.
- Yanlış parola reddi: başarılı.
- IV benzersizliği kontrolü: başarılı.
- Şifreli veri üzerinde oynama/tamper reddi: başarılı.

## Henüz yapılmayanlar
- Cloudflare üzerinde dağıtım yapılmadı.
- D1 migration canlı veritabanına uygulanmadı.
- Canlı Worker ve gerçek iPhone üzerinde uçtan uca eşitleme testi yapılmadı.
- Parola sıfırlama, MFA, IP tabanlı rate-limit, penetrasyon testi ve KVKK değerlendirmesi bu pakette tamamlanmış değildir.

## Kullanım kısıtı
Bu paket yalnızca izole geliştirme/test sürümüdür. Canlı `deneme8` veya mevcut Worker üzerine doğrudan yüklenmemelidir. Şifreleme parolası kaybedilirse sunucu tarafında kurtarma yapılamaz. Gerçek öğrenci/veli verileriyle kullanım için henüz onay verilmemiştir.
