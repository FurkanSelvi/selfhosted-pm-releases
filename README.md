# selfhosted-pm — sürümler

Kendi sunucunuzda çalışan, sade proje ve görev yönetimi uygulaması. Bu depo yalnız **sürümleri ve kurulum belgelerini** içerir; kaynak kodu burada değildir.

_Releases and installation guides for selfhosted-pm, a self-hosted project and task manager. The source code is not in this repository._

## İndirme

[Sürümler](https://github.com/FurkanSelvi/selfhosted-pm-releases/releases) sayfasında her sürüm için:

| Dosya                                                  | Ne için                                                              |
| ------------------------------------------------------ | -------------------------------------------------------------------- |
| `pm-<sürüm>-installer.tar.gz`                          | Kurulum paketi: `install.sh`, `pmctl`, `compose.yaml`, `env.example` |
| `pm-<sürüm>-amd64.tar.zst`, `pm-<sürüm>-arm64.tar.zst` | İnternetsiz kurulum için imajlar                                     |
| `*.minisig`                                            | İnternetsiz paket imzaları (minisign)                                |
| `SHA256SUMS-<sürüm>`                                   | Dosya özetleri                                                       |

İmajlar: `ghcr.io/furkanselvi/selfhosted-pm/app` ve `ghcr.io/furkanselvi/selfhosted-pm/proxy` (cosign ile imzalı; doğrulama: [güvenli kurulum](docs/guvenli-kurulum.md)).

### İmza doğrulama

Sürüm dosyaları bu açık anahtarla imzalıdır (minisign, anahtar kimliği `5E46505BA87B9DE0`):

```text
RWTgnXuoW1BGXrukG9vvuXwKgQL26TxWD0jUlYsmHlQrspwbYhzBw8aq
```

```bash
minisign -Vm pm-<sürüm>-installer.tar.gz -P RWTgnXuoW1BGXrukG9vvuXwKgQL26TxWD0jUlYsmHlQrspwbYhzBw8aq
```

İnternetsiz kurulumda anahtarı verirseniz `install.sh` imaj paketinin imzasını kendisi doğrular ve `pmctl update --bundle` için saklar:

```bash
sudo PM_MINISIGN_PUBKEY=RWTgnXuoW1BGXrukG9vvuXwKgQL26TxWD0jUlYsmHlQrspwbYhzBw8aq ./install.sh --bundle pm-<sürüm>-amd64.tar.zst
```

## Kurulum

Gereksinimler: Linux sunucu (amd64 veya arm64), Docker Engine 24+ ve Docker Compose 2.20+, 2 GB RAM, 20 GB disk.

```bash
tar xzf pm-<sürüm>-installer.tar.gz && cd pm-<sürüm>
sudo ./install.sh
```

Ayrıntılar: [kurulum kılavuzu](docs/kurulum.md).

## Belgeler

- [Kurulum](docs/kurulum.md)
- [İnternetsiz kurulum (Debian)](docs/kurulum-internetsiz.md)
- [Güvenli kurulum](docs/guvenli-kurulum.md)
- [Yönetici kılavuzu](docs/yonetici-kilavuzu.md)
- [Yedekleme, geri yükleme ve güncelleme](docs/yedekleme-geri-yukleme.md)
- [Sorun giderme](docs/sorun-giderme.md)
- [Sürüm notları](CHANGELOG.md)

## Güncelleme

```bash
sudo ./pmctl update --to <sürüm>
```

Güncelleme önce şifreli bir yedek alır ve yeni sürüm sağlıklı açılmazsa kendiliğinden geri döner. Yönetim paneli yeni sürüm çıktığında bildirir: uygulama bunun için bu depodaki `latest.json` dosyasını okur ve yalnız kendi sürümünü gönderir; `UPDATE_CHECK=false` ile kapatılır.

## Güvenlik

Güvenlik açıklarını herkese açık issue olarak değil, [özel bildirim formuyla](https://github.com/FurkanSelvi/selfhosted-pm-releases/security/advisories/new) bildirin. Ayrıntılar: [SECURITY.md](SECURITY.md).
