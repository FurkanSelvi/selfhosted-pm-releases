# Yedekleme ve geri yükleme runbook'u

Komutlar kurulum dizininde (`/opt/pm`) `sudo` ile çalıştırılır. Tasarım: deployment.md §7–8.

## Nasıl çalışır

- **İçerik**: veritabanı dökümü, yüklenen dosyalar, ortam ayarları (`.env`) ve sürüm bilgisi tek bir arşivde toplanır.
- **Şifreleme**: arşiv her zaman age ile şifrelenir: `data/backups/pm-<zaman>-<tür>.tar.age`. Sunucuda yalnızca açık anahtar durur. Yedeği açan **özel anahtar** (`AGE-SECRET-KEY-…`) yalnızca sizdedir.
- **Zamanlama**: her gün 02:00'de ve her güncellemeden önce (`pre-update`) alınır; elle de alınabilir.
- **Saklama**: son 7 günlük, 4 haftalık ve 3 aylık yedek tutulur, eskiler silinir.
- **Doğrulama**: her yedeğin ardından arşiv bütünlüğü ve döküm içeriği kontrol edilir; sonuç *Sistem → Yedekleme* ekranında görünür.

> ⚠️ Özel anahtar kaybolursa yedekler **açılamaz**; vendor da açamaz. Anahtarı bir şifre yöneticisinde ve sunucu dışında ikinci bir yerde saklayın.

## Rutin işler

| Ne zaman | İş |
|---|---|
| Kurulumdan hemen sonra | *Sistem → Yedekleme* ekranında anahtar oluşturun ve kaydedin; ilk yedeği alın; [tatbikatı](#geri-yükleme-tatbikatı) yapın |
| Her gün (otomatik) | Panoda yedekleme uyarısı var mı bakın |
| Her hafta | `data/backups` dizinini sunucu dışına kopyalayın (aşağıda) |
| 6 ayda bir | Geri yükleme tatbikatı |

### Elle yedek almak

```bash
sudo ./pmctl backup
```
```bash
sudo ./pmctl backup list
```

### Sunucu dışına kopyalamak

Yedekler varsayılan olarak aynı diskte durur. Disk arızasına karşı başka bir makineye kopyalayın. Arşivler şifreli olduğundan kopyanın durduğu yer anahtarı görmez.

```bash
rsync -a --delete /opt/pm/data/backups/ yedek@nas.sirket.local:/yedekler/pm/
```

`data/backups` dizinini doğrudan ayrı bir diske ya da NAS'a da bağlayabilirsiniz. Ayrı diske bağlı değilse panoda uyarı görünür.

### Yedeği açmadan doğrulamak

```bash
sudo ./pmctl backup verify data/backups/pm-<zaman>-daily.tar.age
```
Anahtarla tam doğrulama (arşivi çözer, dökümü okur, veriyi değiştirmez):
```bash
sudo ./pmctl backup verify data/backups/pm-<zaman>-daily.tar.age --key /guvenli/yer/backup-key.txt
```

## Geri yükleme

Geri yükleme **tüm veriyi** (veritabanı ve dosyalar) seçilen yedekteki hâliyle değiştirir. Yalnızca sunucuda yapılabilir; yönetim panelinde bu işlem yoktur.

1. Kullanıcılara haber verin. Yedekten sonra girilen veri kaybolacaktır.
2. Özel anahtarı sunucuya geçici olarak kopyalayın (izin 600).
3. Çalıştırın:
   ```bash
   sudo ./pmctl restore data/backups/pm-<zaman>-daily.tar.age --key /root/backup-key.txt
   ```
   Komut onay için `RESTORE` yazmanızı ister. Sırasıyla: bakım modu → mevcut verinin güvenlik kopyası → geri yükleme → migration'lar → sağlık kontrolü.
4. Uygulamaya girip son verileri kontrol edin.
5. Anahtar dosyasını sunucudan silin.

Başka bir sunucuya taşırken: yeni sunucuya aynı sürümü `install.sh` ile kurun (yeni `APP_URL` ve TLS ayarlarıyla), yedek dosyasını kopyalayın ve 3. adımı orada çalıştırın. Yeni sunucunun `.env` dosyası korunur; yalnızca `APP_SECRET_KEY` yedektekiyle değiştirilir, çünkü veritabanındaki şifreli ayarlar (SMTP şifresi vb.) o anahtarla açılır. Eski `.env`, `.env.before-restore-<zaman>` adıyla saklanır.

## Güncelleme ve geri dönüş

```bash
sudo ./pmctl update --to 1.1.0
```
İnternetsiz sunucuda: `sudo ./pmctl update --bundle pm-1.1.0-amd64.tar.zst`.

`update` sırasıyla şunları yapar: ön kontroller (sürüm kuralı, sağlık, disk) → yeni imajları indirir → yeni sürümün `compose.yaml` ve `pmctl` dosyalarını alır (gerekirse güncellemeye yeni `pmctl` devam eder) → bakım modu → `pre-update` yedeği ve yerel güvenlik dökümü → yeni sürüm ve migration'lar → 120 saniyelik sağlık penceresi.

- `compose.yaml` ve `pmctl` her güncellemede yeni sürümünkilerle değişir; eskileri `.update/<sürüm>/` altında saklanır ve geri dönüşte yerine konur. Kendi eklemelerinizi `compose.yaml`'a değil `compose.override.yaml`'a yazın. `pmctl doctor` iki dosyanın çalışan sürümle aynı olup olmadığını gösterir.

- Sağlık kontrolü geçmezse **otomatik olarak** eski sürüme ve eski veritabanına döner; ekrana rapor yazar.
- Sürüm sorunsuz açıldı ama sonradan sorun fark ettiyseniz elle geri dönebilirsiniz. Güncellemeden sonra girilen veri kaybolur:
  ```bash
  sudo ./pmctl rollback --key /root/backup-key.txt
  ```
- Kurallar: aynı ana sürüm içinde doğrudan geçilir; ana sürüm atlanamaz (önce bir önceki ana sürümün son sürümüne geçilir); eski sürüme `update` ile dönülmez, `rollback` kullanılır.

## Geri yükleme tatbikatı

Yedeğin gerçekten açıldığını görmenin tek yolu denemektir. Üretimi bozmadan yapmanın yolu:

1. Ayrı bir makinede ya da sanal makinede aynı sürümü `--tls internal --no-start` ile kurun.
2. Son yedeği ve özel anahtarı oraya kopyalayın, `pmctl restore` çalıştırın.
3. Giriş yapın; proje sayısını, birkaç görevi ve bir dosya ekini kontrol edin.
4. Tarihi ve sonucu not edin, test makinesini silin.

## Sorun giderme

| Belirti | Neden / çözüm |
|---|---|
| `does not contain an AGE-SECRET-KEY line` | Yanlış dosya verildi. Anahtar dosyası `AGE-SECRET-KEY-1…` satırını içermelidir |
| `no identity matched any of the file's recipients` | Bu yedek başka bir anahtarla alınmış (anahtar sonradan yenilendiyse eski yedekler eski anahtarla açılır) |
| `no backup key configured` | Anahtar *Sistem → Yedekleme* ekranında oluşturulup etkinleştirilmeden yedek alınmaz |
| Yedek alınamıyor, disk dolu | `df -h /opt/pm`; eski elle alınmış yedekleri sunucu dışına taşıyın. Güncelleme için en az veritabanının 2 katı boş alan gerekir |
| `pre-update backup failed; nothing was changed` | Güncelleme hiçbir şeyi değiştirmeden durdu; yukarıdaki iki satırı kontrol edin |
