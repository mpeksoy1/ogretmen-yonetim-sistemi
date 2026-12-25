# Öğretmen Yönetim Sistemi

Kişisel öğretmen iş akışlarını tek yerde birleştiren, Türkçe arayüzlü ve iPhone öncelikli bir Progressive Web App (PWA).

## Ürün hedefi

- Sınıf öğretmeni, okul öncesi öğretmeni ve branş öğretmeni profilleri
- Öğretmen profili ve özlük dosyası
- Ders programı, günlük/ yıllık plan ve öğretmen ajandası
- Öğrenci kayıtları, devam, öğrenme kanıtları ve gelişim takibi
- Türkiye Yüzyılı Maarif Modeli ile ilişkilendirilmiş öğretim planlama
- Ölçme-değerlendirme, analiz ve raporlama
- Ek ders, nöbet, rehberlik, veli görüşmeleri ve kurul/komisyon işleri
- Belge üretimi, PDF/yazdırma ve eğitim yılına göre arşiv
- Yedekleme, çevrimdışı çalışma ve güvenli eşitleme
- Kaynak gösteren yapay zekâ destekli arama ve belge/plan yardımı

## Mevcut başlangıç durumu

Bu depo ilk kez kaynak kod yönetimi için açıldı. İlk commit ürün kapsamını ve geliştirme ilkelerini sabitler. Önceki prototipin en son bulunan dosyası 15 Aralık 2026 tarihli `ogretmen-yonetim-index.html` (yaklaşık 537 KB) olup önceki çalışma alanında saklıdır; bu depo commit'i henüz o dosyanın aktarımı veya canlı sistemin güncellenmesi anlamına gelmez.

Canlı Cloudflare Worker ve D1 kaynakları ayrıca denetlenmeli; uygulamanın mevcut davranışı doğrulanmadan üretim ortamına değişiklik gönderilmemelidir.

## Geliştirme ilkeleri

1. Önce mevcut prototipi ve canlı altyapıyı envanterle; çalışan işlevleri kaybetme.
2. Her modülü küçük, test edilebilir değişikliklerle geliştir.
3. Gerçek öğrenci/veli verisini geliştirme ve test ortamına kopyalama.
4. MEBBİS/e-Okul parolası toplama veya CAPTCHA/MFA aşma yoktur; yalnızca resmî ve yetkili entegrasyonlar kullanılabilir.
5. Hassas veriler için veri minimizasyonu, erişim kontrolü, şifreleme, denetim kaydı ve yedekleme uygula.
6. Tamamlanmamış özellikleri çalışıyor gibi gösterme; sınırlamaları arayüzde belirt.
7. Hiçbir güvenlik veya mevzuat uygunluğu mutlak garanti olarak sunulmaz.

## Kaynak sürümü

Ana aday sürüm 25 Aralık 2026 tarihli 1.0.11 kaynak paketidir. Paket; Worker API, PWA arayüzü, PWA varlıkları, D1 migration dosyaları ve yerel güvenlik test raporunu içerir. Bu Git deposuna ilk olarak dokümantasyon ve D1 migration dosyaları aktarılmıştır; Worker ve arayüz kaynakları henüz tamamıyla aktarılmadığı için depo şu anda tek başına dağıtıma hazır değildir. Canlı Cloudflare Worker'a değişiklik gönderilmemiştir.

Canlı veritabanında `users.encryption_salt` alanı zaten gözlendi. `0002_encryption_salt.sql` migration dosyası kaynak kontrolü içindir; migration geçmişi ve şema doğrulanmadan canlıda tekrar çalıştırılmamalıdır.

## Belgeler

- [Ürün gereksinimleri ve geliştirme planı](docs/PRODUCT_REQUIREMENTS.md)
- [Teknik denetim başlangıç notları](docs/TECHNICAL_AUDIT.md)

## Hedef

Önce güvenilir bir kişisel PWA; daha sonra güvenlik ve mevzuat denetimlerinden geçirilmiş çok kullanıcılı mimari.
