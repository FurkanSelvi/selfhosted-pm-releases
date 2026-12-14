# Security Policy / Güvenlik Politikası

## Reporting a vulnerability / Güvenlik açığı bildirme

**Please do not open a public issue for security problems.**
**Güvenlik sorunları için herkese açık issue açmayın.**

Report privately through GitHub on the public releases repository:
**<https://github.com/FurkanSelvi/selfhosted-pm-releases/security/advisories/new>**
Bildirimi public sürüm deposundaki GitHub özel güvenlik bildirimi formuyla gönderin (yukarıdaki link).
Only the maintainers see the report. / Bildirimi yalnız bakımcılar görür.

Please include / Lütfen ekleyin:

- affected version (`pmctl version`) / etkilenen sürüm;
- steps to reproduce on a test installation / test kurulumunda yeniden üretme adımları;
- impact as you understand it / anladığınız kadarıyla etkisi;
- whether you want to be credited / adınızın anılmasını isteyip istemediğiniz.

Test only against installations you own or are authorised to test. Do not access other people's data, do not
degrade service for others and do not run destructive tests. Good-faith research that follows these rules will not
be pursued. / Yalnız size ait ya da test izniniz olan kurulumlarda test edin; başkalarının verisine erişmeyin,
hizmeti bozmayın, yıkıcı test yapmayın. Bu kurallara uyan iyi niyetli araştırmalar için yasal yola başvurulmaz.

## What happens next / Sonra ne olur

| Step / Adım                                                 | Target / Hedef                                                                     |
| ----------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| Acknowledgement / Alındı                                    | 2 business days / 2 iş günü                                                        |
| Assessment (CVSS, affected versions) / Değerlendirme        | 5 business days / 5 iş günü                                                        |
| Fix released — Critical/High / Düzeltme                     | 7 days / 7 gün                                                                     |
| Fix released — Medium / Düzeltme                            | 30 days / 30 gün                                                                   |
| Public disclosure (release notes, CVE if needed) / Açıklama | after the fix, at most 90 days after the report / düzeltmeden sonra, en geç 90 gün |

Security fixes are announced in the release notes and as a GitHub security advisory on the releases repository.
Every installation's admin dashboard shows that a newer version exists (the update check can be turned off).
Güvenlik düzeltmeleri sürüm notlarında ve sürüm deposunda GitHub güvenlik duyurusu olarak yayımlanır; her kurulumun
yönetim paneli yeni sürüm olduğunu gösterir (sürüm kontrolü kapatılabilir).

## Supported versions / Desteklenen sürümler

The latest minor release receives security fixes. Update with `pmctl update --to <version>`.
Güvenlik düzeltmeleri en son minor sürüme gelir.

## More / Daha fazlası

- Secure installation / Güvenli kurulum: [docs/guvenli-kurulum.md](docs/guvenli-kurulum.md)
