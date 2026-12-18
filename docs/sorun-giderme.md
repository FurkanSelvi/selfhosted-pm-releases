# Sorun giderme

Komutlar kurulum dizininde (`/opt/pm`) `sudo` ile çalıştırılır. İlk adım her zaman aynıdır:

```bash
sudo ./pmctl status
```
```bash
sudo ./pmctl doctor
```

`status` servisleri, sürümü, hazır olma durumunu ve bakım modunu; `doctor` ise ortam kontrollerini gösterir. Logların son 200 satırı için `sudo ./pmctl logs app` (veya `proxy`, `db`) kullanılır.

## Uygulama açılmıyor

| Belirti | Olası neden | Çözüm |
|---|---|---|
| Tarayıcıda "Bakım çalışması" sayfası | Uygulama yeniden başlıyor (güncelleme, geri yükleme) ya da çöktü | 1–2 dakika bekleyin. Sürerse `pmctl logs app` |
| Uygulama başlarken `Invalid environment configuration` ile çıkıyor | `.env` içinde hatalı ya da eksik değer | Mesaj hangi anahtarın hatalı olduğunu söyler. `.env` dosyasını düzeltip `pmctl restart` |
| `APP_URL: must use https:// in production` | Üretimde düz HTTP yasaktır | `APP_URL` değerini `https://…` yapın |
| `/readyz` 503, `migrations: down` | Migration yarıda kaldı ya da veritabanı daha eski bir sürüme ait | `pmctl logs app`. Güncellemeden sonraysa `pmctl rollback --key …` |
| `/readyz` 503, `database: down` | Veritabanı kapalı, disk dolu ya da şifre uyuşmuyor | `pmctl logs db`, `df -h /opt/pm` |

## Sertifika ve bağlantı

| Belirti | Neden / çözüm |
|---|---|
| `auto` modunda sertifika alınamıyor | 80 ve 443 dışarıdan sunucuya ulaşmalı ve DNS kaydı sunucunun genel IP'sini göstermeli. `pmctl logs proxy` içinde `acme` satırlarına bakın. Çok sayıda başarısız denemeden sonra Let's Encrypt bir süre bekletir |
| `dns` modunda sertifika alınamıyor | Token'ın ilgili bölgede DNS kaydı yazma izni olmalı; `DNS_PROVIDER` adı doğru olmalı (`cloudflare`, `digitalocean`, `hetzner`, `duckdns`) |
| `internal` modunda "bağlantı güvenli değil" | Kök sertifika cihaza kurulmamış. Bkz. [kurulum §3](kurulum.md#3-kurulum) |
| `custom` modunda süre uyarısı | Yeni sertifikayı `certs/` altına koyup `pmctl restart` |
| Sayfa açılıyor ama canlı güncellemeler gelmiyor | `external` modunda dış proxy `/api/v1/events` yanıtını tamponluyor. Nginx için `proxy_buffering off;` ve `proxy_read_timeout 1h;` |
| Herkes aynı IP'den geliyor gibi görünüyor, hız sınırına takılıyor | `external` modunda `TRUSTED_PROXIES` dış proxy'nin adresini içermiyor |
| Başka bir adresten açınca yönlendiriliyor | Beklenen davranış: tek geçerli adres `APP_URL` |

## Giriş ve hesaplar

| Belirti | Neden / çözüm |
|---|---|
| "E-posta veya şifre hatalı ya da hesap geçici olarak kilitli" ama şifre doğru | Hesap pasif ya da 10 hatalı denemeden sonra 15 dakika kilitli. Neden, denetim kaydında `auth.login_failed` olayında görülür |
| Owner şifresini unuttu | `sudo ./pmctl owner-recovery <e-posta>` sıfırlama bağlantısı üretir |
| Hiçbir Owner giremiyor (hesap pasif, kişi ayrıldı) | `sudo ./pmctl promote-owner <e-posta>` başka bir kullanıcıyı Owner yapar |
| Kurulum bağlantısının süresi doldu | `sudo ./pmctl setup-token` (yalnızca kurulum bitmeden) |
| Davet e-postası gelmiyor | *E-posta → Gönderim kaydı* ekranında hataya bakın, **Yeniden dene**. SMTP yoksa davet bağlantısını ekrandan kopyalayıp iletin |
| Şifre "kolay tahmin edilir" diye reddediliyor | Yaygın şifreler, klavye dizileri ve kişinin adı/e-postasıyla kurulan şifreler kabul edilmez. Birkaç kelimelik bir parola önerin |
| Telefonunu kaybetti, iki adımlı doğrulama kodu giremiyor | Önce kurtarma kodlarından biriyle girsin (*Telefonum yanımda değil*). Kod kalmadıysa Owner, kişinin sayfasında **İki adımlı doğrulama → Sıfırla**'ya basar. Owner'ın kendisiyse: `sudo ./pmctl reset-2fa <e-posta>` |
| Doğru kod "hatalı" diyor | Telefonun saati kaymış olabilir (±30 saniye tolerans var). Telefonda otomatik saati açın. Aynı kod ikinci kez kabul edilmez; bir sonrakini bekleyin |
| Owner/Admin her sayfada "İki adımlı doğrulama gerekli" görüyor | *Ayarlar → Güvenlik*'te zorunluluk açık. Ekrandaki **Kuruluma başla** ile kurulur |
| İşlem şifrenizi yeniden soruyor | Kritik işlemler için 15 dakikalık yeniden doğrulama; beklenen davranış |

## E-posta

| Belirti | Neden / çözüm |
|---|---|
| Test e-postası zaman aşımına uğruyor | Sunucudan SMTP portuna (587/465) çıkış kapalı olabilir: `nc -vz smtp.sirket.com 587` |
| `certificate` hatası | Şifreleme türü porta uymuyor: 465 → `tls`, 587 → `starttls` |
| Kimlik doğrulama hatası (Microsoft 365, Gmail) | Hesap için SMTP AUTH açık olmalı ya da uygulama şifresi kullanılmalı |
| E-postalar spam'e düşüyor | Gönderen alan adı için SPF, DKIM ve DMARC kayıtları |

## Dosyalar

| Belirti | Neden / çözüm |
|---|---|
| "Bu dosya türüne izin verilmiyor" | Uzantı ya da içerik izin listesinde değil. Uzantısı değiştirilmiş çalıştırılabilir dosyalar her zaman reddedilir. İzin listesi *Ayarlar → Dosyalar* ekranındadır |
| "Gönderilen veri çok büyük" | Yönetim panelindeki sınır `MAX_UPLOAD_HARD_LIMIT` değerini aşamaz; o sınırı `.env` içinde yükseltip `pmctl restart` |
| Depolama uyarısı | *Sistem → Depolama*: proje başına kullanım; çöp kutusu süresini kısaltın |

## Performans

| Belirti | Neden / çözüm |
|---|---|
| Sayfalar yavaş | `docker stats` ile CPU ve bellek kullanımına bakın. Önerilen: ≤ 100 kullanıcı için 4 vCPU / 4 GB. Kendi PostgreSQL sunucunuzu kullanıyorsanız JIT'in kapalı olduğundan emin olun (`jit = off`); uygulama kendi bağlantılarında zaten kapatır |
| Arama yavaş | Çok büyük açıklamalar ya da 1 milyonun üzerinde task; yük testi sonuçları |
| Disk hızla doluyor | `data/backups`: saklama kuralları otomatik siler; elle alınan yedekler de bu sayıya dahildir |

## Destek istemek

```bash
sudo ./pmctl diagnostics
```

Komut, sürüm, sağlık durumu, maskelenmiş ayarlar, son loglar, migration durumu ve disk bilgisini içeren bir paket oluşturur. **Kullanıcı verisi içermez**; şifre, token ve gizli anahtarlar maskelenir. Bu dosyayı destek talebine ekleyin. Vendor'un sunucunuza sürekli erişimi yoktur.
