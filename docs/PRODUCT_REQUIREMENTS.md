# Ürün Gereksinimleri ve Yol Haritası

Kaynak: `Ogretmen_Yonetim_Sistemi_Ana_Proje_Sartnamesi_v1.0` (3 Aralık 2026). Bu belge, şartnamedeki 39 kapsam maddesini uygulanabilir modül kümelerine ayırır. Resmî mevzuatın güncel sürümü ayrıca doğrulanmadan hiçbir taslak resmî form olarak etiketlenmez.

## Kullanıcı profilleri

- Sınıf öğretmeni
- Okul öncesi öğretmeni
- Branş öğretmeni (birden fazla sınıf/ders yönetimi)

Ortak kimlik, veri, belge ve güvenlik altyapısı; profile göre farklılaşan ana ekran ve iş akışları.

## Modül haritası

1. **Öğretmen profili ve özlük:** kişisel mesleki profil, hizmet/öğrenim/sertifika kayıtları, izinler ve özlük belge arşivi.
2. **Planlama:** haftalık ders programı, günlük plan, yıllık plan, ajanda, görev ve takvim.
3. **Öğrenci ve sınıf:** öğrenci kartı, devam, sınıf düzeni/envanter, veli iletişimi ve görüşme kayıtları.
4. **Maarif ve öğretim:** program/öğrenme çıktısı kütüphanesi, öğrenme kanıtları, farklılaştırma, müdahale ve portfolyo.
5. **Ölçme ve analiz:** sınav/optik değerlendirme, süreç değerlendirme, gelişim izleme, sınıf ve bireysel raporlar.
6. **Mesleki görevler:** nöbet, ek ders tahmini, rehberlik, kurul/komisyon, etkinlik ve denetim kontrol listeleri.
7. **Belge merkezi:** şablon, tutanak, plan, PDF/Word/Excel dışa aktarımı, A4/A3 sayfa ve imza kontrolleri.
8. **Kaynak ve entegrasyon:** ÖBA/MEB resmî bağlantıları, kaynak/lisans kayıtları, OCR ve yetkili entegrasyonlar.
9. **Yardımcı yapay zekâ:** kayıtlar üzerinde izin kontrollü doğal dil arama, plan/rapor taslağı ve kaynaklı yanıt.
10. **Platform:** PWA, çevrimdışı kullanım, güvenli eşitleme, yedek/geri yükleme, oturum ve cihaz yönetimi.

## Kabul ölçütleri

- iPhone ve masaüstünde aynı PWA adresinden kullanılabilme ve ana ekrana eklenebilme.
- İlk kurulumda öğretmen profili seçimi ve profile uygun arayüz.
- Haftalık programdan bugünün derslerini doğru üretme.
- Günlük planı kaydetme, düzenleme ve PDF olarak dışa aktarma.
- Öğrenci modülünü yalnızca sentetik test verileriyle doğrulama.
- Belge oluşturma, önizleme, yazdırma ve sayfa taşma kontrolleri.
- Yedek alma ve geri yükleme testinin başarılı olması.
- Yetki kontrolü, veri minimizasyonu ve denetim izi.
- İşlevsel olmayan özelliklerin açıkça “hazırlanıyor/bağlı değil” şeklinde işaretlenmesi.

## Uygulama sırası

### Faz 0 — Envanter ve koruma
- En son prototip dosyasını, Cloudflare Worker'ları, D1 şemasını, alan adı/route ve ortam değişkenlerini envanterle.
- Canlı sistemin yedeğini al; mevcut kullanıcı verisini silme veya sıfırlama.
- Prototipteki her ekranı ve işlevi listele; mevcut arayüz tasarımını koru.

### Faz 1 — Kaynak kodu ve kalite tabanı
- Kaynak dosyalarını GitHub'a aktar; sürümleme, lint, otomatik test ve dağıtım öncesi kontrolleri ekle.
- HTML/CSS/JS'yi davranış kaybı olmadan modüllere ayır.
- PWA manifest, ikonlar, service worker ve erişilebilirlik kontrollerini doğrula.

### Faz 2 — Temel öğretmen akışları
- Profil, program, günlük plan, ajanda, görevler, belge merkezi.
- Yerel veri şeması, dışa aktarma/yedek ve geri yükleme.

### Faz 3 — Öğrenci ve öğretim
- Öğrenci/sınıf, devam, ölçme, öğrenme çıktısı, kanıt, farklılaştırma, portfolyo.
- Sadece sentetik verilerle kabul testleri.

### Faz 4 — Mesleki modüller
- Ek ders tahmini, nöbet, rehberlik, veli, kurul/komisyon, denetim, kariyer/özlük.

### Faz 5 — Güvenli bulut
- Kimlik doğrulama, rol/izin, şifreleme, tenant ayrımı, eşitleme, çakışma çözümü, yedek geri yükleme.
- Tehdit modellemesi ve güvenlik testleri.

### Faz 6 — Yayın öncesi doğrulama
- Mobil kullanılabilirlik, performans, erişilebilirlik, PDF kalite, güvenlik ve KVKK/hukuk incelemesi.
- Bağımsız sızma testi olmadan “güvenli/uyumlu” sertifikası iddiası yok.

## Veri ve uyum sınırları

- MEBBİS/e-Okul parolası saklanmaz; CAPTCHA/MFA aşılmaz.
- Resmî API veya açıkça yetkilendirilmiş yöntem yoksa entegrasyon yerine resmî sayfaya bağlantı verilir.
- Öğrenci/veli verileri kişisel ve hassas olabileceğinden geliştirme ortamına taşınmaz.
- OCR/AI ile çıkarılan veriler güven düzeyi ve kaynakla önizlenir; onay olmadan mevcut kayıtların üzerine yazılmaz.
- Üretilen belgeler, ayrıca doğrulanmadıkça “uygulama taslağıdır; resmî MEB formu değildir” notu taşır.
