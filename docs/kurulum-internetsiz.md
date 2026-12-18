# İnternetsiz kurulum (Debian 12 / 13)

İnternete çıkamayan bir Debian sunucusuna kurulum. Kurulum seti klasörünü (`pm-kurulum-…`) sunucuya USB disk ya da `scp` ile kopyaladıktan sonra aşağıdaki adımları **root** olarak (ya da `sudo` ile) sırayla çalıştırın. Toplam süre 10–15 dakikadır.

Klasörde şunlar bulunur:

| Dosya | Ne işe yarar |
|---|---|
| `pm-<sürüm>-installer.tar.gz` | Kurulum betiği ve yönetim aracı (`pmctl`) |
| `pm-<sürüm>-<mimari>.tar.zst` | Uygulama, proxy ve veritabanı imajları |
| `*.minisig`, `SHA256SUMS-<sürüm>` | İmza ve sağlama toplamları |
| `debs/` | Docker Engine, Docker Compose, zstd ve minisign paketleri |
| `lisans.lic` | Lisans dosyası (varsa) |

## 1. Hazırlık

| | Minimum | Önerilen (≤ 100 kullanıcı) |
|---|---|---|
| CPU / RAM | 2 vCPU / 2 GB | 4 vCPU / 4 GB |
| Disk | 20 GB boş | 50 GB+ |

Sunucunun Debian sürümü ve mimarisi kurulum setininkiyle aynı olmalı:

```bash
. /etc/os-release && echo "$VERSION_CODENAME $(dpkg --print-architecture)"
```

Çıktı klasör adındakiyle aynı olmalı (örneğin `bookworm amd64`). Değilse kurulum setini veren kişiye bildirin.

## 2. Dosyaları doğrulayın

```bash
cd pm-kurulum-<sürüm>-*
sha256sum -c --ignore-missing SHA256SUMS-<sürüm>
(cd debs && sha256sum -c SHA256SUMS)
```

Her satır `OK` ile bitmelidir.

## 3. Docker'ı kurun

Docker zaten kuruluysa sürümünü kontrol edin:

```bash
docker compose version
```

`v2.20` ya da daha yeni bir sürüm yazıyorsa Docker paketlerini atlayın ve yalnız imza aracını kurun:

```bash
apt-get install -y ./debs/minisign_*.deb ./debs/libsodium*.deb
```

Docker kurulu değilse paketlerin hepsini kurun. İnternet gerekmez:

```bash
apt-get install -y ./debs/*.deb
systemctl enable --now docker
docker compose version
```

Debian'ın kendi `docker.io` paketi kuruluysa önce onu kaldırın (`apt-get remove docker.io docker-compose`); iki paket birlikte kurulamaz.

## 4. İmzaları doğrulayın

```bash
minisign -Vm pm-<sürüm>-installer.tar.gz -P RWTgnXuoW1BGXrukG9vvuXwKgQL26TxWD0jUlYsmHlQrspwbYhzBw8aq
minisign -Vm pm-<sürüm>-<mimari>.tar.zst -P RWTgnXuoW1BGXrukG9vvuXwKgQL26TxWD0jUlYsmHlQrspwbYhzBw8aq
```

İkisi de `Signature and comment signature verified` yazmalıdır. Yazmıyorsa kurmayın ve kurulum setini veren kişiye bildirin.

## 5. Kurun

Kullanıcıların sunucuya hangi adresle erişeceğine karar verin: sunucunun IP adresi (örneğin `https://10.0.0.5`) ya da şirket ağındaki adı (örneğin `https://pm.sirket.local`).

```bash
tar xzf pm-<sürüm>-installer.tar.gz
cd pm-<sürüm>
PM_MINISIGN_PUBKEY=RWTgnXuoW1BGXrukG9vvuXwKgQL26TxWD0jUlYsmHlQrspwbYhzBw8aq \
  ./install.sh --dir /opt/pm --url https://10.0.0.5 --tls internal \
  --bundle ../pm-<sürüm>-<mimari>.tar.zst --license ../lisans.lic
```

- `--url` değerini kendi adresinizle değiştirin.
- Lisans dosyası yoksa `--license ../lisans.lic` kısmını silin; sistem değerlendirme modunda açılır (en fazla 5 kişi).
- Sunucu saati internetten eşitlenemediği için "clock is not NTP-synchronised" uyarısı çıkabilir. Şirket ağında bir saat sunucusu varsa sunucuyu ona bağlayın; yoksa saatin doğru olduğunu kontrol edip devam edin.

Betik bitince ekrana **kurulum bağlantısını** (`https://…/setup?token=…`) yazar.

## 6. Kök sertifikayı cihazlara kurun

`--tls internal` modunda sunucu kendi sertifikasını üretir. Tarayıcıların "bağlantı güvenli değil" uyarısı vermemesi için bu sertifikanın, sisteme girecek her cihaza bir kez kurulması gerekir. Sertifika dosyası:

```
/opt/pm/data/caddy/caddy/pki/authorities/local/root.crt
```

Bu dosyayı cihazlara kopyalayın ve "güvenilen kök sertifika" olarak kurun:

- **Windows:** dosyaya çift tıklayın › *Sertifika Yükle* › *Yerel Makine* › *Güvenilen Kök Sertifika Yetkilileri*.
- **macOS:** dosyaya çift tıklayın › *Anahtar Zinciri Erişimi*'nde sertifikayı açın › *Güven* › *Her zaman güven*.
- **iPhone / iPad:** dosyayı açıp profili yükleyin › *Ayarlar › Genel › Hakkında › Sertifika Güven Ayarları*'nda açın.
- **Android:** *Ayarlar › Güvenlik › Şifreleme ve kimlik bilgileri › Sertifika yükle › CA sertifikası*.

Şirketin kendi sertifikası varsa bunun yerine `--tls custom` kullanılabilir; bkz. [kurulum rehberi](kurulum.md).

## 7. İlk hesap

1. Kurulum bağlantısını tarayıcıda açın. Bağlantı 24 saat geçerlidir; yenisi için: `cd /opt/pm && ./pmctl setup-token`.
2. Bu bağlantıyı açan kişi sistemin **sahibi (Owner)** olur: adını, e-postasını ve şifresini girer. Owner; yedeklerin, geri yüklemenin ve lisansın sorumlusudur.
3. Diğer kişileri *Yönetim › Kişiler › Davet et* ile ekleyin. E-posta (SMTP) ayarlı değilse davet bağlantısı ekranda gösterilir; bağlantıyı kişiye siz iletirsiniz.

## 8. Kontrol

```bash
cd /opt/pm && ./pmctl doctor
```

`FAIL` satırı kalmamalıdır. `warn` satırları (örneğin saat eşitlemesi) bilgi amaçlıdır.

## Güncelleme

Yeni sürüm için yeni bir kurulum seti gelir. Klasörü sunucuya kopyalayın, 2. ve 4. adımlardaki doğrulamaları yapın ve:

```bash
cd /opt/pm && ./pmctl update --bundle /yol/pm-kurulum-<yeni sürüm>-*/pm-<yeni sürüm>-<mimari>.tar.zst
```

Güncelleme öncesinde otomatik yedek alınır; sorun çıkarsa `./pmctl rollback` önceki sürüme döner. Ayrıntılar: [yedekleme ve geri yükleme](yedekleme-geri-yukleme.md), [sorun giderme](sorun-giderme.md).
