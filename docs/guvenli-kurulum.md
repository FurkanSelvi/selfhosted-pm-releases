# Güvenli kurulum rehberi

> Kendi sunucusuna kuranlar için. Kurulumun kendisi: deployment.md.
> Varsayılanlar zaten güvenli; bu sayfa neyi değiştirmemeniz ve neyi ayrıca yapmanız gerektiğini anlatır.

## Kurulumdan önce

1. **İmzayı doğrulayın.** Kurulum paketini açmadan önce aşağıdaki minisign komutuyla doğrulayın. İmajları cosign ile doğrulayın; internetsiz paketin imzasını `install.sh` ve `pmctl update --bundle`, `PM_MINISIGN_PUBKEY` verilirse kendileri doğrular.
2. **Sunucu:**
   - Güncel bir Linux ve Docker Engine kullanın.
   - Güvenlik duvarında yalnız 80 ve 443 açık olsun (`TLS_MODE=external` ise yalnız kendi proxy'nizden).
   - SSH yalnız anahtarla erişilsin.
3. **Alan adı:** internete açık kurulumda `auto` (Let's Encrypt) ya da `dns` modunu kullanın. `internal` modu yerel ağ ve deneme içindir; tarayıcılar sertifikaya güvenmez ve HSTS yoktur.

### İmaj imzasını doğrulama

İmajlar cosign 3 ile imzalanır; doğrulamak için cosign 3 veya daha yenisini kullanın.

```bash
cosign verify ghcr.io/furkanselvi/selfhosted-pm/app:<sürüm> \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-identity-regexp '^https://github.com/FurkanSelvi/selfhosted-pm/\.github/workflows/release\.yml@refs/tags/v'
```

`app` yerine `proxy` yazarak proxy imajını da aynı şekilde doğrulayın.

### Paket imzasını doğrulama

Kurulum paketi ve internetsiz imaj paketleri minisign ile imzalıdır. Açık anahtar (kimlik `5E46505BA87B9DE0`):

```bash
minisign -Vm pm-<sürüm>-installer.tar.gz -P RWTgnXuoW1BGXrukG9vvuXwKgQL26TxWD0jUlYsmHlQrspwbYhzBw8aq
```

Çıktıda `Signature and comment signature verified` ve dosya adını içeren `Trusted comment: selfhosted-pm <sürüm> …` görünmeli.

## `.env` ve sırlar

| Değer | Kural |
|---|---|
| `APP_SECRET_KEY` | `install.sh` 32 rastgele bayt üretir. **Örnek dosyalardaki ya da depodaki anahtarları kopyalamayın:** üretimde uygulama başlamaz (F-01). Değiştirmek için `pmctl rotate-secret-key`. Yedeklerle birlikte ama **ayrı bir yerde** saklayın |
| `POSTGRES_PASSWORD` | Üretilir. Uygulamanın veritabanı rolü `pm_app`'in şifresidir (süper kullanıcı `pm`'nin şifresi yoktur; `pmctl doctor` kontrol eder). Paketle gelen veritabanının portu dışarı açık değildir; `compose.override.yaml` ile port açmayın. `'` ve `\` içeremez |
| `DATABASE_URL` (kendi PostgreSQL'iniz) | Süper kullanıcı **olmayan** bir rol kullanın: veritabanının sahibi olsun, `CREATEDB` ve `SUPERUSER` olmasın. TLS için `?sslmode=verify-full` |
| `DNS_API_TOKEN` | Yalnız ilgili DNS bölgesinde TXT yazma yetkisi olan bir token |
| `TRUSTED_PROXIES` | Yalnız kendi proxy'nizin adresi ya da alt ağı. `0.0.0.0/0` yazmayın: herkes istemci IP'sini taklit edebilir |
| Dosya izni | `.env` 0600 (`install.sh` ayarlar; `pmctl doctor` kontrol eder) |

SMTP şifresi veritabanında `APP_SECRET_KEY` ile şifreli durur ve arayüzde gösterilmez.

## Kendi reverse proxy'niz (`TLS_MODE=external`)

- TLS'i proxy'nizde sonlandırın. HSTS'yi orada açın (`max-age=31536000`).
- Proxy `X-Forwarded-For` başlığına istemci IP'sini **eklemeli**, gelen başlığı olduğu gibi geçirmemeli.
- Uygulama zinciri sağdan sola okur; `TRUSTED_PROXIES` dışındaki ilk adres istemci sayılır. Doğrulamak için: `deploy/test/proxy-client-ip.sh`.
- Uygulamanın proxy portunu (80) yalnız proxy'nize açın.

## İlk kurulum

1. `pmctl setup-token` tek kullanımlık ve 24 saat geçerli bir adres verir. Bu adresi kimseyle paylaşmayın; kurulum tamamlanınca tekrar açılamaz.
2. Owner için en az 12 karakterlik, başka yerde kullanılmayan bir şifre seçin.
3. Owner hesabını günlük işler için kullanmayın; ikinci bir Admin hesabı açın. Owner sayısı 2'yi geçmesin.

## İşletme

| Konu | Öneri |
|---|---|
| Güncelleme | `pmctl update --to <sürüm>`. Güncelleme öncesi otomatik yedek alınır; geri dönüş için `pmctl rollback`. Güvenlik sürümleri yönetim panelinde işaretlenir |
| Yedek | Günlük otomatik yedekler şifreli (`age`). Yedek anahtarını sunucuda bırakmayın. Ayda bir `pmctl backup verify <dosya> --key …` ve yılda bir test ortamına geri yükleme yapın |
| Yetkiler | Admin sayısını az tutun. `roles.manage`, `users.manage_sessions` gibi izinleri yalnız gerekenlere verin. SMTP ayarları (`email.manage`) ve yedekler yalnız Owner'dadır |
| Oturumlar | Ayrılan çalışanı pasifleştirin: bütün oturumları ve bekleyen davetleri anında geçersiz olur |
| Loglar | Docker `json-file`, 10 MB × 5. Uzun saklama gerekiyorsa logları kendi merkezi log sisteminize gönderin. Audit log yönetim panelinden CSV olarak alınabilir; saklama süresi ayarlardan |
| İzleme | `GET /readyz` (200/503) ve `pmctl doctor`. Hata ayrıntısı yalnız `pmctl logs app` içinde |
| Destek paketi | `pmctl diagnostics` kullanıcı verisi ve token içermez; yine de yalnız güvendiğiniz kişiyle paylaşın |
| Güncelleme kontrolü | Yalnız çalışan sürümü gönderir. İnternetsiz kurulumda `UPDATE_CHECK=false` |

## Yapmayın

- `docker.sock`'u herhangi bir konteynere bağlamayın.
- `privileged: true` eklemeyin; `cap_drop` ve `no-new-privileges` ayarlarını kaldırmayın.
- Veritabanı portunu internete açmayın.
- `data/backups` ya da `data/files` klasörünü bir web sunucusuyla dışarıya servis etmeyin.
- `.env` dosyasını sürüm kontrolüne, sohbete ya da destek talebine koymayın.

## Bir şeyler ters giderse

INCIDENT_RESPONSE.md.
