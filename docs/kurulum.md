# Kurulum rehberi

Bu rehber uygulamayı kendi sunucunuza kurmayı TLS moduna göre anlatır. Tasarım ayrıntıları: deployment.md.

## 1. Hazırlık

| | Minimum | Önerilen (≤ 100 kullanıcı) |
|---|---|---|
| CPU / RAM | 2 vCPU / 2 GB | 4 vCPU / 4 GB |
| Disk | 20 GB SSD + dosyalar + yedekler | 50 GB+ SSD, yedekler için ayrı disk/NAS |
| İşletim sistemi | Docker Engine 24+ ve Compose v2 olan Linux (amd64, arm64) | Ubuntu 24.04 / Debian 12 |

Yük testinde (200 bin task, 100 eşzamanlı kullanıcı) uygulama süreci ~200 MB bellek kullandı (sonuçlar).

Gerekenler:
- `root` ya da `sudo` yetkisi, Docker ve `docker compose`.
- Sunucu saati NTP ile senkron olmalı (oturum süreleri ve sertifikalar için).
- Sürüm paketi: `pm-<sürüm>-installer.tar.gz`, <https://github.com/FurkanSelvi/selfhosted-pm-releases/releases> adresinden. İnternetsiz kurulumda imaj paketi de gerekir: `pm-<sürüm>-<mimari>.tar.zst` ve `.minisig` imzası. Dosyaları `SHA256SUMS-<sürüm>` ile doğrulayın.

## 2. Hangi TLS modu?

```
Uygulamaya internetten mi erişilecek?
├─ Evet, ve 80/443 portları sunucuya yönlendirilebiliyor     → auto
├─ Hayır (yalnızca şirket ağı), ama şirketin alan adı var    → dns   (LAN için önerilen)
├─ Şirketin kendi sertifikası var                            → custom
├─ Önünde zaten Nginx / Traefik / yük dengeleyici var        → external
└─ Alan adı yok, yalnızca IP ile erişilecek                  → internal (her cihaza kök sertifika gerekir)
```

| Mod | Ne gerekir | Açılacak port |
|---|---|---|
| `auto` | DNS kaydı (`pm.sirket.com` → sunucunun genel IP'si), `--email` | 80 ve 443 |
| `dns` | DNS kaydı (iç IP olabilir), sağlayıcı API token'ı: `cloudflare`, `digitalocean`, `hetzner`, `duckdns` | 443 |
| `custom` | `certs/cert.pem` (tam zincir) ve `certs/key.pem` | 443 |
| `internal` | — (Caddy kendi CA'sını oluşturur) | 443 |
| `external` | Dış proxy'nin adresi/CIDR'ı (`--trusted-proxies`) | Yalnızca dış proxy'den erişilen HTTP portu |

Üretimde düz HTTP yoktur; `APP_URL` her zaman `https://` ile başlar.

## 3. Kurulum

Paketi açın ve kurulum betiğini çalıştırın. Betik soruları etkileşimli sorar; aynı yanıtlar bayrak olarak da verilebilir (gözetimsiz kurulum).

```bash
tar xzf pm-<sürüm>-installer.tar.gz && cd pm-<sürüm>
```

**auto:**
```bash
sudo ./install.sh --dir /opt/pm --url https://pm.sirket.com --tls auto --email ops@sirket.com
```

**dns** (örnek Cloudflare; token'a yalnızca ilgili bölge için `Zone:DNS:Edit` izni verin):
```bash
sudo ./install.sh --dir /opt/pm --url https://pm.sirket.com --tls dns --email ops@sirket.com --dns-provider cloudflare --dns-token <token>
```

**custom:** Önce kurun, sonra sertifikayı yerleştirip başlatın:
```bash
sudo ./install.sh --dir /opt/pm --url https://pm.sirket.com --tls custom --no-start
```
```bash
sudo cp fullchain.pem /opt/pm/certs/cert.pem && sudo cp privkey.pem /opt/pm/certs/key.pem
```
```bash
cd /opt/pm && sudo ./pmctl start && sudo ./pmctl setup-token
```

**internal:**
```bash
sudo ./install.sh --dir /opt/pm --url https://10.0.0.5 --tls internal
```
Kök sertifika `/opt/pm/data/caddy/caddy/pki/authorities/local/root.crt` dosyasındadır; kullanıcıların cihazlarına "güvenilen kök sertifika" olarak kurulmalıdır.

**external** (dış proxy `X-Forwarded-For` ve `X-Forwarded-Proto` göndermeli, SSE için tamponlamayı kapatmalı):
```bash
sudo ./install.sh --dir /opt/pm --url https://pm.sirket.com --tls external --trusted-proxies 10.0.0.2 --http-port 8080
```

Diğer seçenekler:
- `--database-url postgres://…`: kendi PostgreSQL 16 sunucunuz (paketteki veritabanı başlatılmaz).
- `--license dosya.lic`: lisans; verilmezse değerlendirme modu (5 kişi).
- `--bundle pm-<sürüm>-<mimari>.tar.zst`: internetsiz kurulum (Debian için adım adım: [internetsiz kurulum](kurulum-internetsiz.md)). `PM_MINISIGN_PUBKEY` tanımlıysa imza doğrulanır ve sonraki `pmctl update --bundle` için saklanır: `sudo PM_MINISIGN_PUBKEY=RWTgnXuoW1BGXrukG9vvuXwKgQL26TxWD0jUlYsmHlQrspwbYhzBw8aq ./install.sh --bundle …` (sunucuda `minisign` kurulu olmalı).
- `--yes`: uyarıları onaylar.

Betik `/opt/pm` altında `compose.yaml`, `pmctl`, `.env` (izin 600, gizli anahtarlar otomatik üretilir) ve `data/` dizinini oluşturur, uygulamayı başlatır ve **kurulum bağlantısını** yazdırır.

## 4. İlk açılış

1. Yazdırılan `https://…/setup?token=…` bağlantısını açın (24 saat geçerli; yenisi için `sudo ./pmctl setup-token`).
2. Owner hesabını (ad, e-posta, şifre) ve şirket bilgilerini girin.
3. Yönetim panelindeki **Dikkat gerektirenler** kartı kalan adımları gösterir. Sırayla: SMTP, yedekleme anahtarı, lisans. Ayrıntılar: [yönetici kılavuzu](yonetici-kilavuzu.md).

## 5. Kurulumu doğrulayın

```bash
cd /opt/pm && sudo ./pmctl doctor
```
`doctor`; Docker sürümünü, `.env` izinlerini, boş diski, dizin sahipliğini, saat senkronunu, sertifikayı ve uygulamanın sağlığını kontrol eder. `FAIL` satırı kalmamalıdır.

## 6. Güvenlik duvarı

- Yalnızca proxy portları (80/443 veya `--http-port`) açık olmalıdır. Uygulama ve veritabanı portları host'a hiç açılmaz.
- `auto` modunda 80 portu Let's Encrypt doğrulaması için gereklidir; HTTP istekleri HTTPS'e yönlendirilir.
