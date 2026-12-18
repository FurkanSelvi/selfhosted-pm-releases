# Yönetici kılavuzu

Yönetim paneli: sol menüde **Yönetim** (yalnızca yönetim yetkisi olanlar görür). Ekranların tasarımı: admin-panel.md.

## 1. Kurulumdan sonraki ilk adımlar

Panodaki **Dikkat gerektirenler** kartı eksikleri listeler. Önerilen sıra:

1. **SMTP** (*E-posta → SMTP*): sunucu, port, şifreleme, gönderen adresi. **Test e-postası gönder** ile doğrulayın. SMTP yokken davet ve şifre sıfırlama bağlantıları ekranda gösterilir; yönetici bunları kişiye kendisi iletir.
2. **Yedekleme anahtarı** (*Sistem → Yedekleme*): **Anahtar oluştur** dediğinizde özel anahtar **yalnızca bir kez** gösterilir. Bir şifre yöneticisine ve sunucu dışında güvenli bir yere kaydedin, sonra son 6 karakterini yazarak etkinleştirin. Bu anahtar olmadan yedekler açılamaz; sunucuda saklanmaz.
3. **Lisans** (*Sistem → Lisans*): lisans dosyasını yükleyin. Lisans yoksa değerlendirme modu en fazla 5 kişiye izin verir.
4. **Genel ayarlar**: şirket adı, logo, varsayılan dil, saat dilimi ve tarih biçimi.

## 2. Kişiler

- **Davet**: *Kişiler → Davetler → Davet et*. E-posta ve sistem rolü seçilir. Bağlantı varsayılan olarak 7 gün geçerlidir (*Güvenlik* ayarı); bekleyen davetler lisans koltuğu sayılır.
- **Sistem rolleri**: Owner (her şey; en az bir tane kalmalı), Admin (yönetim; Owner'ı yönetemez), Member, Guest (yalnızca eklendiği projeler, sınırlı kişi dizini). Özel roller *Roller ve yetkiler* ekranında oluşturulur. Kimse sahip olmadığı bir yetkiyi bir role ekleyemez ve kendi rolünü değiştiremez.
- **Proje rolleri**: Proje yöneticisi (pm), Düzenleyici (editor), İzleyici (viewer). Projeye kişi ya da ekip olarak eklenir.
- **Efektif yetkiler**: kullanıcı detayında her yetkinin nereden geldiği (sistem rolü, proje rolü, ekip, şirket projesi) görülür.
- **Pasifleştirme**: oturumlar anında kapanır, içerik korunur. Açık görevler başka birine **devredilebilir**.
- **Anonimleştirme** (unutulma hakkı): ad ve e-posta kalıcı olarak silinir; görevler ve yorumlar "Silinmiş kullanıcı" adıyla kalır. Geri alınamaz.
- **Şifre sıfırlama bağlantısı**: kullanıcı detayından üretilir (SMTP olmadan da çalışır).

Kritik işlemler (rol değişikliği, anonimleştirme, SMTP, yedekleme anahtarı vb.) şifrenizi yeniden ister; onay 15 dakika geçerlidir.

## 3. Projeler

- Yeni projeler varsayılan olarak **özel**dir; yalnızca üyeler görür. **Şirket** görünürlüğünde tüm üyeler seçilen rolle erişir.
- Proje ayarları (durumlar, etiketler, üyeler, erişim) hem proje içinden hem *Çalışma → Projeler* ekranından yönetilir; kurallar aynıdır.
- Yöneticinin üyesi olmadığı özel bir projeye girmesi denetim kaydına yazılır.
- Silinen projeler ve task'lar çöp kutusunda tutulur; süre *Proje varsayılanları* ayarındadır.
- *Yönetim → İçe ve dışa aktarma*: başka uygulamalardan aktarım geçmişi, ayarlar ve kayıtlı bağlantılar.
  - **Linkteki ekleri indir** ve **Doğrudan API ile taşıma** varsayılan kapalıdır. Açıldıklarında sunucu internete
    çıkar: ilki dosyadaki herkese açık HTTPS linklerine, ikincisi yalnız Asana, Trello, Jira Cloud, Linear ve ClickUp
    adreslerine. Sunucunun kendi ağına ve iç adreslere istek gönderilmez.
  - API ile taşımada kullanıcılar kendi token'larını girer; token şifreli saklanır, yalnız sahibi kullanabilir.
    *Bağlantılar* listesinden herhangi bir bağlantıyı silebilirsiniz. Token'ın kaynak uygulamada da iptal edilmesi
    gerekir; aktarım raporu bunun linkini gösterir.

## 4. Güvenlik ayarları

*Ayarlar → Güvenlik*: en kısa şifre uzunluğu (en az 10), web ve mobil oturum süreleri, davet bağlantısının geçerlilik süresi. Sistem her durumda şunları uygular:
- Yaygın, tahmin edilebilir şifreleri ve kişinin kendi adı ya da e-postasıyla kurulan şifreleri reddeder.
- 10 hatalı denemeden sonra hesabı 15 dakika kilitler.
- Kullanıcı başına dakikada 600 API isteği ve 60 dosya yükleme sınırı uygular.

**İki adımlı doğrulama:** her kişi *Profil → İki adımlı doğrulama* bölümünden açar (Google Authenticator, Microsoft Authenticator, 1Password, Bitwarden gibi bir uygulamayla QR kodu tarar; 10 kurtarma kodu alır). *Ayarlar → Güvenlik*'te "Owner ve Admin için zorunlu" açılırsa bu roller kurmadan devam edemez; ayarı açmadan önce kendi doğrulamanızı kurun. Telefonunu kaybeden ve kurtarma kodu kalmayan bir kişinin doğrulamasını Owner, kişinin sayfasındaki **Sıfırla** ile kapatır. Owner'ın kendisi için sunucuda `pmctl reset-2fa <e-posta>` kullanılır.

Ayrıntılı kontrol listesi: ASVS L2.

## 5. Denetim ve izleme

- **Denetim kaydı** (*Sistem → Denetim kaydı*): kimlik olayları, yetki ve ayar değişiklikleri, yedekleme, bakım ve CLI işlemleri. Kayıtlar değiştirilemez; CSV dışa aktarımı da kayda yazılır. Saklama süresi *Kayıt saklama* ayarındadır (en az 90 gün).
- **Sistem sağlığı**: veritabanı, arka plan işleri, e-posta, depolama, yedekleme ve sürüm durumu.
- **Başarısız işler** ve **Gönderim kaydı**: başarısız e-postalar buradan yeniden denenir.

## 6. Bakım modu ve güncellemeler

- *Sistem → Bakım ve tanılama* ekranından bakım modu açılır. Yöneticiler çalışmaya devam eder, diğer kullanıcılar bakım ekranını görür ve sayfa kendini yeniler.
- Yeni sürüm çıktığında panoda bildirilir. Güncelleme yalnızca sunucuda yapılır (`pmctl update`); güvenlik yedeği alır ve hata olursa kendiliğinden geri döner. Adımlar: [yedekleme ve geri yükleme runbook'u](yedekleme-geri-yukleme.md#güncelleme-ve-geri-dönüş).

## 7. Sunucu komutları (özet)

`/opt/pm` dizininde, `sudo ./pmctl <komut>`:

| Komut | Ne yapar |
|---|---|
| `status`, `logs [servis]` | Durum, son 200 log satırı |
| `start`, `stop`, `restart` | Servisleri yönetir |
| `setup-token` | Yeni kurulum bağlantısı (kurulum bitmeden) |
| `owner-recovery <e-posta>` | Owner için şifre sıfırlama bağlantısı |
| `promote-owner <e-posta>` | Bir kullanıcıyı Owner yapar (Owner erişimi kaybolduysa) |
| `reset-2fa <e-posta>` | Kişinin iki adımlı doğrulamasını kapatır, oturumlarını sonlandırır |
| `license show`, `license install <dosya>` | Lisans |
| `backup`, `backup list`, `backup verify <dosya> [--key <anahtar>]` | Yedekleme |
| `restore <dosya> --key <anahtar>` | Geri yükleme (tüm veriyi değiştirir) |
| `update --to <sürüm>` veya `--bundle <dosya>`, `rollback --key <anahtar>` | Güncelleme, geri dönüş |
| `maintenance on\|off\|status` | Bakım modu |
| `rotate-secret-key` | `APP_SECRET_KEY` yenileme |
| `doctor`, `diagnostics` | Kontroller, destek için maskeli tanılama paketi |

Her komut `logs/ctl.log` dosyasına yazılır; uygulama tarafındaki etkileri denetim kaydına `cli` olarak düşer.
