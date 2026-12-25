# Teknik Denetim — Başlangıç Bulguları

Denetim tarihi: 25 Aralık 2026
Depo: `mpeksoy1/ogretmen-yonetim-sistemi`
Ana dal: `main`

## Kaynak envanteri

- En son bulunan prototip: `ogretmen-yonetim-index.html`, 15 Aralık 2026 tarihli, 536,691 bayt.
- Prototipte 34 ana bölüm/ekran kimliği tespit edildi: ana sayfa, günlük plan, yıllık plan, program, öğrenciler, değerlendirme, gelişim, sınıf, farklılaştırma, Maarif, portfolyo, öğrenci içgörüleri, sosyal gelişim, veli görüşmeleri, müdahale planları, büyüme raporu, analiz, raporlar, otomasyon, görevler, bulut eşitleme, AI asistanı, ek ders, denetim, yazdırma, belgeler, görev/rol çalışmaları, takvim, kariyer, mevzuat, içe aktarma, öğretim kararları, sistem denetimi ve ayarlar.
- Prototipin tek HTML içinde gömülü CSS/JavaScript kullandığı; harici script kaynağı bulunmadığı görüldü.
- HTML'de `localStorage` tabanlı veri saklama ve dört `fetch` çağrısı bulundu. Dört çağrı `/api/health`, `/api/assistant`, `/api/document-analysis` ve ortak API isteği yardımcı işlevi üzerinden gidiyor. Bu, tek başına bulut eşitlemesinin veya kimlik doğrulamanın uçtan uca çalıştığını kanıtlamaz.
- Gömülü iki JavaScript bloğu Node.js sözdizimi denetiminden hatasız geçti (`node --check`). Bu yalnızca sözdizimini doğrular; tarayıcı davranışı, API ve iş kuralları için otomatik testlerin yerini tutmaz.
- `manifest.webmanifest` ve `apple-touch-icon.png` referansları var; dosyaların canlı dağıtımda gerçekten sunulduğu ayrıca kontrol edilmeli.
- Prototipte yerel veritabanı anahtarı `ogretmen_mvp_02`.

## GitHub durumu

- Doğru hesap doğrulandı: `mpeksoy1`.
- Depo: `mpeksoy1/ogretmen-yonetim-sistemi`.
- Varsayılan dal: `main`.
- Hesabın depo yetkileri: admin/maintain/push.
- Depo bağlantı öncesinde boştu; ilk README commit'i oluşturuldu.
- İlk commit: `9722bc4db6ac7707b527bf1e8348631f9d501f84`.
- Bu ilk commit henüz prototip HTML dosyasını, Worker kaynak kodunu veya D1 migration'larını içermiyor.

## Bilinen canlı altyapı geçmişi

Önceki çalışma kaydında:
- `ogretmen-yonetim-ai` Worker ana API/ön uç proxy olarak kullanılıyordu.
- `DENEME8` binding'i `deneme8` statik ön uç Worker'ına bağlıydı.
- D1 veritabanı `ogretmen-yonetim-db`, binding `DB`.
- 15 Aralık 2026'da iCloud test uç noktası korumalı POST akışına dönüştürülerek deploy edilmişti (deployment `0bc396fa-5e10-40ca-b833-706f269d5451`). Bu kayıt, bugünkü canlı durumun ayrıca okunup doğrulanması gerektiği anlamına gelir.

## İlk riskler / doğrulanması gerekenler

1. **Kaynak kodu dağılımı:** prototip HTML'nin (536 KB) ve Worker kaynaklarının GitHub'a aktarılması, Cloudflare'daki gerçek kaynakla birebir karşılaştırılması. Şu an GitHub'da yalnızca dokümantasyon commit edildi.
2. **Veri kalıcılığı:** prototipte yerel `localStorage` var; D1'de kullanıcı başına `user_data` kaydı da var. Ön uçtaki `cloudCheck`/eşitleme akışının D1'e gerçekten yazıp yazmadığı ve çevrimdışı/çakışma davranışı uçtan uca test edilmeli.
3. **Kimlik doğrulama:** uygulama oturumunun gerçek kullanıcıyı nasıl doğruladığı, cookie/token güvenliği ve API yetkilendirmesi incelenmeli.
4. **Gizlilik:** öğrenci/veli verileri, sağlık notları, yedekler ve loglar için erişim ve saklama sınırları.
5. **PWA:** manifest, service worker, offline cache, güncelleme ve iOS davranışı.
6. **Belge üretimi:** Türkçe karakter, A4 sayfa taşması, çok sayfalı tablolar, imza alanları ve yazdırma önizlemesi.
7. **Mevzuat içeriği:** program ve zorunluluklar için kaynak, sürüm ve erişim tarihi.
8. **Dağıtım güvenliği:** test/üretim ayrımı, secrets yönetimi, geri alma planı ve deploy öncesi testler.

## Değişiklik güvenliği

- Bu denetim commit'i canlı Cloudflare ortamını değiştirmez.
- Üretim veritabanı silinmez veya yeniden oluşturulmaz.
- Secret değerleri kaynak koda, loglara veya GitHub'a yazılmaz.
- Kaynak dosyası aktarılmadan ve Worker/D1 envanteri tamamlanmadan canlı dağıtım yapılmaz.
