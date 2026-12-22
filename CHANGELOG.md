# Sürüm notları

Biçim: her sürüm `## [X.Y.Z] – YYYY-AA-GG` başlığıyla başlar; yayın iş akışı (`.github/workflows/release.yml`) GitHub sürüm notlarını bu bölümden alır. Sürüm numaraları [SemVer](https://semver.org/lang/tr/)'e uyar; major sürüm atlanamaz (D37).

## [1.0.0] – YYYY-AA-GG

İlk kararlı sürüm.

### Proje ve görev yönetimi

- Projeler: görünürlük (özel / herkese açık), üyeler ve ekipler, proje rolleri, arşiv ve 30 günlük çöp kutusu.
- Task'lar: alt task, checklist, öncelik, başlangıç ve bitiş tarihi, etiketler, takipçiler, dosya ekleri, etkinlik geçmişi.
- Proje bazlı durumlar (renk, sıra, "tamamlandı" sayılan durumlar), etiketler ve yetki ayarları.
- Görünümler: liste, pano (sürükle-bırak), Görevlerim ve ana sayfa; arama, filtre, gruplama ve sıralama.
- Zengin metin editörü (yorum ve açıklama): biçimlendirme, link, liste, kod, mention, emoji, görsel yapıştırma.

### İşbirliği ve bildirimler

- Yorumlar ve @mention; uygulama içi bildirim merkezi, gerçek zamanlı güncellemeler (SSE).
- E-posta bildirimleri ve günlük özet; kişi ve proje bazlı bildirim tercihleri.
- PWA: masaüstüne ve telefona eklenebilir.

### Yönetim paneli

- Kişiler, davetler, roller ve yetkiler (sistem ve proje düzeyinde, rol tavanı ile).
- Sistem ayarları, SMTP (yalnız Owner) ve gönderim kaydı, depolama, denetim kaydı, sistem sağlığı, lisans.
- İçe ve dışa aktarma: aktarım geçmişi, ayarlar, geri alma.

### İçe ve dışa aktarma

- 10 adımlı sihirbaz: kaynak, dosya, analiz, hedef, alan / durum / kişi eşleştirme, önizleme, ilerleme, rapor.
- Kaynaklar: Trello JSON, Jira CSV + XML, Linear CSV, Todoist CSV, Notion ZIP, genel CSV ve Excel, kendi proje paketimiz. Beta: Asana CSV/JSON, ClickUp CSV, monday.com XLSX.
- Kopya önleme ("mevcutları atla", "değişmeyenleri güncelle", "kopya olarak aktar"), geri alma, bildirim bastırma.
- İçe aktarılan kişiler hesap değildir; sonradan gerçek bir hesapla birleştirilebilir.
- Linkten ek indirme (varsayılan kapalı, iç ağ adreslerine erişim engelli).
- Beta: doğrudan API ile taşıma — Asana, Trello, Jira Cloud, Linear ve ClickUp hesabını bir token ile bağla, projeleri
  seç; ekler dahil okunur. Varsayılan kapalı, yönetici açar. Yalnız okuma isteği gönderilir; token şifreli saklanır,
  30 gün kullanılmazsa silinir.
- Dışa aktarma: CSV, Excel ve dosyalarıyla birlikte proje paketi (başka bir sunucuya taşımak için).

### Raporlama

- Metrikler: açık, devam eden, incelemede, engelli, geciken, bugün ve bu hafta bitecek, atanmamış, oluşturulan, tamamlanan, tamamlanma oranı, zamanında tamamlanan, tamamlanma süresi (medyan, ortalama, dağılım) ve yeniden açılan task'lar; önceki dönemle karşılaştırma.
- Her sayı tıklanabilir: arkasındaki task'lar aynı filtrelerle açılır, satırdan task paneline geçilir. Listedeki task sayısı karttaki sayıyla aynıdır.
- Projeler arası tablo ve otomatik **proje sağlığı** (Yolunda, Riskli, Yolunda değil, Tamamlandı, Bilinmiyor); tetiklenen kural gösterilir.
- Filtreler (proje, sorumlu, ekip, öncelik, durum türü, alt task'lar, arşiv projeler) ve dönem seçimi; seçimler adres çubuğunda saklanır, bağlantı paylaşılabilir (her kişi kendi yetkisiyle görür).
- CSV ve XLSX dışa aktarma (en fazla 50.000 satır, denetim kaydına yazılır) ve yazdırarak PDF; çıktıda dönem, filtreler ve metrik tanımları yer alır. Her grafiğin tablo görünümü vardır.
- **Admin Raporları** (`reports.view_all`): üyesi olunmayan özel projeler dahil tüm projeler; erişim denetim kaydına yazılır.
- Durumlara **rapor rolü** (İnceleme, Engelli, İptal): yalnız raporlardaki grubu belirler, iş akışını değiştirmez.
- Raporlar task'ların durum geçmişine dayanır. Güncellemeden sonra eski task'ların geçmişi arka planda activity kayıtlarından kurulur (200.000 task ≈ 2,5 dk); ilerleme _Yönetim → Sistem → Raporlama_ ekranında görünür. `reports:verify` komutu geçmişi doğrular ve onarır ([yönetici kılavuzu §8](docs/yonetici-kilavuzu.md#8-raporlama)).
- İçe aktarılan ve tamamlanma tarihi kaynakta olmayan task'lar sayımlara girer, süre metriklerine girmez; rapor bunu uyarıyla belirtir.
- Veritabanı: `0013_reporting_history` (durum geçmişi tablosu ve tetikleyicisi, `statuses.report_role`) ve `0014_activity_order` (activity yazma sırası). İkisi de yalnız ekleme yapar.
- Yetki: `reports.view_all` (varsayılan Owner ve Admin).
- Rapor sorguları sunucuyu korumak için sınırlıdır: sorgu başına 8 sn, kişi başına 4 ve sunucu genelinde 4 eşzamanlı sorgu, en fazla 2 yıllık aralık.

### Kurulum ve işletim

- Docker Compose ile tek dizinde kurulum (`install.sh`), beş TLS modu (Let's Encrypt, DNS doğrulama, kendi CA'sı, özel sertifika, dış proxy).
- `pmctl`: başlatma/durdurma, şifreli yedek ve geri yükleme, güncelleme (otomatik geri dönüşlü), elle geri alma, bakım modu, gizli anahtar yenileme, tanılama, `doctor`.
- Güncelleme, yeni sürümün `compose.yaml` ve `pmctl` dosyalarını da getirir; geri almada eskileri döner.
- İnternetsiz kurulum için imzalı paket; Debian 12 / 13 için adım adım [internetsiz kurulum](docs/kurulum-internetsiz.md) rehberi. Sunucuda `zstd` aracı gerekmez.
- Paketle gelen veritabanında uygulama süper kullanıcı olmayan bir rolle bağlanır; denetim kaydı uygulama tarafından değiştirilemez.

### Güvenlik

- İki adımlı doğrulama (TOTP): kurulum QR kodla, 10 tek kullanımlık kurtarma kodu, yönetici onayında da kod istenir. Owner ve Admin için zorunlu kılınabilir; Owner başkasınınkini panelden, sunucu `pmctl reset-2fa` ile sıfırlar.
- Kapsamlı güvenlik denetimi: 48 bulgu, kritik yok; 40'ı düzeltildi, 8'i süreli kabul edilen risk.
- CI'da gizli bilgi, statik analiz, bağımlılık ve imaj taramaları.
- Güvenlik açığı bildirimi: [SECURITY.md](SECURITY.md).

### Bilinen sınırlar

- Mobil uygulama yok (web uygulaması mobil tarayıcıda ve PWA olarak çalışır).
- Task'ın tek atananı vardır.
- Asana, ClickUp ve monday.com içe aktarması gerçek dışa aktarma dosyasıyla doğrulanmadı (beta).
