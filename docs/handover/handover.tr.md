# Kale: devir teslim

*Bu belgeyi Claude (Anthropic'in yapay zekâ kodlama asistanı) yazdı. Kale'nin kodunun çoğunu da 2026-10-04 ile 2026-11-04 arasında proje sahibinin yönlendirmesiyle o yazdı. Belgedeki bilgiler 2026-11-05 tarihli. English: [handover.en.md](handover.en.md).*

Bu belge Kale'yi devralacak geliştiriciler için. Başka dosyaların zaten iyi anlattığı şeyleri tekrarlamıyor. Size nereye bakacağınızı, nelerin eksik olduğunu ve işlerin neden böyle yapıldığını anlatıyor.

**Dil.** 0–5. ve 13. bölümler iki dilde de var. 6–12. bölümler teknik ve kodla birlikte değişiyor, bu yüzden yalnızca İngilizce. İki kopya kısa sürede birbirini tutmaz olurdu. Aşağıda her birinin Türkçe kısa özeti ve İngilizce metnin bağlantısı var.

## İçindekiler

- 0 · [Bu belge nasıl okunmalı](#0-bu-belge-nasıl-okunmalı)
- 1 · [Tek sayfada Kale](#1-tek-sayfada-kale)
- 2 · [Başlangıç: ilk gününüz](#2-başlangıç-ilk-gününüz)
- 3 · [Erişimler, sırlar, paket akışı, kişiler](#3-erişimler-sırlar-paket-akışı-kişiler)
- 4 · [Açık işler, riskler ve eksikler](#4-açık-işler-riskler-ve-eksikler)
- 5 · [Önerilen sonraki adımlar](#5-önerilen-sonraki-adımlar)
- 6 · [Teknik bölümlerin özeti (6–12, yalnızca İngilizce)](#6-teknik-bölümlerin-özeti)
- 13 · [Sözlük](#13-sözlük)

---

## 0. Bu belge nasıl okunmalı

**Okuma sırası.** İlk gün 1–4. bölümleri okuyun. Gerisini kodun o kısmında çalışmaya başladığınızda okuyun.

**Hangi bilgi nerede.** İki kaynak çelişirse şu sırayla güvenin: kod, sonra `CLAUDE.md`, sonra bu belge, sonra `DESIGN.md`.

| Dosya | Ne | Ne kadar güvenilir |
|---|---|---|
| [CLAUDE.md](../../CLAUDE.md) | Kurallar ve **onaylanmış bütün kararlar**. Her PR'da güncellenir. Claude Code bu dosyayı kendi talimatları olarak da okur (İngilizce metin, 11. bölüm). | Düz yazıyla en güncel anlatım. |
| [docs/DESIGN.md](../DESIGN.md) | Proje sahibinin ilk gün Claude'a verdiği **ilk görev tanımı**: gereksinimler, aşamalar, açık konular. | Tarihî bir belge. Bugünkü durumu değil, ne istendiğini anlatır. "Open items" bölümündeki konuların hepsi sonradan karara bağlandı (`CLAUDE.md`, "Decisions on the spec's open items"). Aşama listesi 6'da biter; yönetim arayüzü sonradan 7. aşama olarak eklendi. |
| [docs/design/phase-3-openiddict.md](../design/phase-3-openiddict.md) | Onaylanmış öneri: OpenIddict'in tabloları bizim `applications` tablomuzla nasıl ilişkilenir, anahtarlar nasıl yönetilir (A seçeneği). | Güncel. |
| [docs/design/locking.md](../design/locking.md) | Hangi kodun hangi satırları hangi sırayla kilitlediği ve nedeni (İngilizce). | Güncel; bu devir teslimle eklendi. |
| [docs/integration/](../integration/README.md) | **Kale'yi kullanan uygulamaların ekipleri** için hızlı başlangıç ve ayrıntılı kılavuz (TR ve EN). Örnekleri gerçekten çalıştırıldı. | Güncel. Uygulamaların fark edeceği her değişiklikte bunu da güncelleyin. |
| Koddaki yorumlar | İlk bakışta anlaşılmayan satırların *nedeni* (bu repodaki bir kural). | Güncel. Okuyun: gerekçelerin çoğu oradadır. |

## 1. Tek sayfada Kale

**Sorun.** Proje sahibinin birkaç C# API'si vardı ve her birinde kopyala-yapıştır bir kimlik doğrulama kodu bulunuyordu. Bir hata düzeltmesi her kopyaya ayrı ayrı yapılmak zorundaydı.

**Kale nedir.**
- **AuthService:** kullanıcıları, grupları, uygulamaları, rolleri, işlemleri ve oturumları yöneten merkezî servis. Kendi giriş sayfaları olan bir OpenID Connect sunucusu (OpenIddict).
- **Kale.Auth.Client:** ince bir NuGet paketi. Uygulama paketi ekler ve uç noktalarını `[Authorize(MyOperations.X)]` ile korur. Paket veri tutmaz: her istekte (önbellekle) gRPC üzerinden AuthService'e oturumun etkin olup olmadığını ve oturumun rolünün hangi işlemlere sahip olduğunu sorar.
- **Yönetim arayüzü:** yöneticilerin her şeyi yönettiği, Türkçe ve İngilizce bir Next.js uygulaması.

**Kimler kullanır.**

| Kim | Ne yapar |
|---|---|
| Uygulama ekipleri | Uygulamalarını kaydeder, işlemleri C# enum'u olarak tanımlar ve paketi ekler (`docs/integration`). |
| Yöneticiler | Yönetim arayüzünde kullanıcı, grup ve rol oluşturur, erişim verir. |
| Son kullanıcılar | Kale'nin sayfalarında giriş yapar; birden fazla rolü varsa birini seçer. |

**2026-11-05 itibarıyla durum.**

| Aşama (`DESIGN.md`) | Durum |
|---|---|
| 0 Ortam, `CLAUDE.md` | Tamam |
| 1 Veri modeli ve migration'lar | Tamam |
| 2 Uygulama kaydı ve işlem eşitleme | Tamam |
| 3 OpenIddict, giriş, rol seçimi, oturumlar, belirteçler | Tamam |
| 4 İstemci paketi | Tamam; sürüm **1.0.0** (`Directory.Build.props`) |
| 5 Geçersiz kılma olayları (outbox, gRPC akışı) | Tamam; ilk sürüm RabbitMQ kullanıyordu, sonradan kaldırıldı |
| 6 Uçtan uca SampleApp, her şey `podman compose` ile | Tamam; `scripts/smoke-test.sh` doğruluyor |
| 7 Yönetim arayüzü | Tamam; `scripts/browser-test.sh` gerçek tarayıcıda doğruluyor |

O tarihten sonra yapılanlar iyileştirme ve düzeltmelerdi: giriş sayfalarının yeni tasarımı, Windows desteği (beklemede, 4. bölüm), uygulamaların reddettiği isteklerde nedenin belli olması (401, 403 ya da 503, PR #100) ve RabbitMQ'nun kaldırılması. Geçersiz kılma olayları artık uygulamalara AuthService'ten bir gRPC akışıyla geliyor; ayrıca çalıştırılması gereken bir mesaj kuyruğu yok (PR #99).

Bunların hepsi bir ayda yapıldı: 67 PR birleştirildi ve her biri ayrı bir özellik dalıydı. Her PR'ı `pr-reviewer` ajanı inceledi, proje sahibi onayladı.

**Henüz yapılmadı:** Kale **hiç üretime kurulmadı**. Üretime benzer bir kurulum (Production ortamı, yeniden şifreleyen bir proxy arkasında Kestrel'de HTTP ve gRPC için TLS, Data Protection sertifikası, dosya olarak sırlar, geri yüklenmiş bir yedek) tek bir Mac'te çalıştırıldı: [üretim kurulum kılavuzu](../production/guide.tr.md) adım adım anlatıyor, `deploy/` klasöründe duruyor. Geri kalan her şey yerelde, macOS (Apple Silicon) ve Windows 10 üzerinde, Podman ile çalıştırıldı. İlk kurulumda karara bağlanması gerekenler İngilizce metnin 9. bölümünde.

## 2. Başlangıç: ilk gününüz

**Kurun:**
- `global.json` dosyasındaki .NET SDK sürümü
- Podman ve podman-compose 1.6
- Node 22
- git ve jq

Windows'ta Git Bash de gerekir, çünkü betikler bash ile yazıldı. Kale **macOS'ta (Apple Silicon)** geliştirildi ve bütün imajlar çok mimarili.

**Windows.** Çalışıyor ama bazı adımlar elle yapılıyor:
- Bash betiklerini Git Bash'ten çalıştırın.
- Şirketin TLS denetleyen vekil sunucusunun arkasında, Podman sanal makinesi ve imaj derlemeleri vekil sunucunun sertifikasına güvenmeli.

PR #68 (`scripts/dev-stack.ps1`) bunların hepsini otomatikleştiriyor ama beklemede (4. bölüm). Açıklamasında Windows'ta karşılaşılan her sorun ve çözümü yazıyor.

**Adımlar:**

1. Podman'ı başlatın: `podman machine start`. Her yeniden başlatmadan sonra bir kez gerekir.
2. Testcontainers'a Podman'ın yerini söyleyin: `~/.testcontainers.properties` dosyasını `ryuk.disabled=true` satırı ve bir `docker.host` satırıyla oluşturun.
   - **macOS:** `docker.host=unix://<soket>`. Soketi `podman machine inspect --format '{{.ConnectionInfo.PodmanSocket.Path}}'` verir.
   - **Windows:** `docker.host=npipe://./pipe/docker_engine`. Podman bu boruyu makinesi çalışırken sağlar.
3. Yığını başlatın: `./scripts/dev-stack.sh`. `.env` dosyasını ve sırları oluşturur, imajları derler ve PostgreSQL, migration, AuthService, SampleApp ve yönetim arayüzünü başlatır. Sonunda adresleri yazar:
   - AuthService: `http://auth.kale.localhost:8080/`
   - SampleApp: `http://localhost:8082/notes`
   - Yönetim arayüzü: `http://localhost:8083/` (kullanıcı `admin`). Parolayı `podman secret inspect --showsecret --format '{{.SecretData}}' kale_admin_password` verir.
4. Çalıştığını doğrulayın: `./scripts/smoke-test.sh` (gerçek bir giriş, role göre izin ve ret, AuthService'in olay akışıyla gelen bir rol değişikliği). Ardından `dotnet build && dotnet test` ve `(cd admin-ui && npm ci && npm test && npm run typecheck && npm run build)`.
5. Elle deneyin:
   - Yönetim arayüzünde bir kullanıcı oluşturun, ona `sample` uygulamasında erişim ve bir rol verin, sonra SampleApp'e o kullanıcıyla giriş yapın.
   - Ardından rolü geri alın ve bir sonraki isteğin reddedildiğini görün.
   - Yönetim arayüzündeki **Test belirteci** sayfası, web ön yüzü olmadan belirteç almanızı sağlar.
6. [docs/integration/quickstart.tr.md](../integration/quickstart.tr.md) belgesini okuyun. Diğer ekipler Kale'yi bu belgeden tanıyor.

**Durdurmak için:** `podman compose down`. Sonuna `-v` eklerseniz veritabanı da silinir. Bir sonraki `dev-stack.sh` veritabanını, `sample` uygulamasını ve ilk yöneticiyi yeniden kurar; `sample` ile yönetim arayüzünün istemci sırları yenilenir. PostgreSQL ve yönetici parolaları birim (volume) değil Podman sırrı olduğu için olduğu gibi kalır.

## 3. Erişimler, sırlar, paket akışı, kişiler

*Bunlar yer tutucu: proje sahibi devretmeden önce dolduracak.*

| Ne | Nerede / kim |
|---|---|
| Kod deposu | `github.com/TasTugberk/Kale`. **Kişisel bir hesap.** Bir kuruluş hesabına taşıyın ya da yeni sorumluları yönetici yapın: `<doldurulacak>` |
| Proje sahibi (kararlar, onaylar) | `<ad, iletişim>` |
| Sistemi bilen diğer kişiler | `<adlar>` |
| `Kale.Auth.Client` ve `Kale.Auth.Contracts` için NuGet akışı | `<akış adresi>`. Henüz hiçbiri ayarlı değil: `scripts/publish-client.sh <akış>` verdiğiniz akışa gönderir, API anahtarı standart girdiden okunur. 1.0.0 sürümü derlendi ama `<yayımlandı mı? nereye?>` |
| Paketi kullanmaya başlamış uygulamalar | `<liste ya da "henüz yok">` |
| Üretim ve test ortamları | `<henüz yok>` |
| Üretim sırları: veritabanı parolası, yönetim arayüzünün istemci sırrı, Data Protection sertifikası ve anahtarı | `<sır deposu, kimlerin erişimi var>`. Servislere dosya olarak ulaşmalılar (İngilizce metin, 9. bölüm) |
| Üretim veritabanı yedekleri | `<nerede, ne sıklıkla, geri yüklemeyi kim deniyor>`. Birlikte yedeklenmesi gerekenler için İngilizce metnin 9. bölümüne bakın |
| Geliştirme sırları | Her geliştiricinin makinesinde, `dev-stack.sh` tarafından oluşturulan Podman sırları: `kale_postgres_password`, `kale_sample_client_secret`, `kale_admin_password`, `kale_admin_ui_client_secret`. Devredilecek bir şey yok: her makine kendi sırlarını üretir |
| Depoda olmayan, makineye özel ayarlar | `~/.testcontainers.properties` (2. bölüm). AuthService'i `dotnet run` ile çalıştırmak için kullanıcı sırları (`scripts/dev-db.sh` yazar) ve uygulamalar için kullanıcı sırları (`scripts/register-app.sh` yazar) |
| Claude Code ayarları | Depoda: `CLAUDE.md` ve `.claude/agents/pr-reviewer.md`. Her kullanıcının Claude Code belleği (oturumlar arasında tuttuğu notlar) o kullanıcının makinesinde, depoda değil. İçindeki önemli bilgiler bu belgede |

## 4. Açık işler, riskler ve eksikler

#79–#129 arasındaki işlerin çoğu 12 Kasım 2026 tarihli kod incelemesinden çıktı ([docs/review/2026-11-12](../review/2026-11-12/00-summary.txt), İngilizce). Özet dosyası her bulguya ne olduğunu söyler. Her satırın bir GitHub issue'su var. İş listesini issue'larda tutun: yeni işleri buraya değil oraya ekleyin. Bu tabloyu yalnızca bir konu kapandığında ya da yeni bir risk ayrı bir satırı hak ettiğinde güncelleyin.

| Konu | Neden önemli | Issue |
|---|---|---|
| **CI yok** | Derleme, testler ve imaj derlemeleri yalnızca geliştiricilerin makinelerinde ve `pr-reviewer` ajanı üzerinden çalışıyor. Testleri çalıştırılmamış bir PR'ın birleştirilmesini hiçbir şey engellemiyor. | [#70](https://github.com/TasTugberk/Kale/issues/70) |
| **Hiç üretimde çalışmadı** | Kestrel üzerinde TLS (HTTP için ve olay akışı da dahil gRPC için), Data Protection sertifikası, dosya olarak sırlar ve yedekten geri yükleme bir kez, tek bir makinede birlikte çalıştırıldı ([üretim kılavuzu](../production/guide.tr.md)); gerçek bir sunucuda henüz değil. Data Protection sertifikası değiştirilemiyor (anahtar halkasını yalnızca tek bir sertifika çözüyor). | [#72](https://github.com/TasTugberk/Kale/issues/72) |
| **TLS'i sonlandıran bir vekil sunucunun arkasında** | AuthService, `ForwardedHeaders:KnownProxies`/`KnownNetworks` ile tanıtılan vekil sunuculardan gelen `X-Forwarded-For`/`-Proto` başlıklarını okur (varsayılan olarak hiçbirinden); böyle bir vekil sunucu arkaya düz HTTP/1.1 gönderebilir. gRPC ise yine TLS üzerinden HTTP/2 ister (h2c yalnızca geliştirme için), bu yüzden denenen kurulum Kestrel'e yeniden şifreleyerek gönderiyor ([üretim kılavuzu, 10. bölüm](../production/guide.tr.md#10-reverse-proxy)); düz HTTP ile sonlandırma denenmedi. | [#72](https://github.com/TasTugberk/Kale/issues/72) ile çözüldü |
| **İki adımlı giriş isteğe bağlı** | Kullanıcılar Kale'nin kendi sayfalarında parolalarını değiştirir ve iki adımlı girişi (doğrulama uygulaması ve kurtarma kodları) açar; yöneticiler parola belirler ve iki adımlı girişi sıfırlar (yönetim arayüzü, `admin set-password`, `admin reset-two-factor`). `SignIn:RequireTwoFactor` `true` değilse kimse kullanmak zorunda değil; bu ayar bütün kullanıcılar için geçerli. Doğrulama anahtarları ve kurtarma kodları, Identity'nin sakladığı gibi `user_tokens` tablosunda şifrelenmeden duruyor: veritabanının bir kopyası kod üretmeye yeter. "Bu tarayıcıyı hatırla" yok, SMS ya da e-postayla kod yok. | [#71](https://github.com/TasTugberk/Kale/issues/71) |
| **Kilitler: ortak bir danışma kilidi ve olası bir kilitlenme** | `KeyRing` ve `LastAdminCheck` aynı danışma kilidini, `(1002, 0)`, kullanıyor; bu yüzden anahtar yenileme ile son yönetici denetimi birbirini bekliyor (zararsız, iki satırlık düzeltme). Ayrıca iki yönetici `auth` uygulamasının aynı yönetici rolünü aynı anda değiştirirse kilitlenme (deadlock) olabilir; PostgreSQL bu durumda isteklerden birini başarısız sayar. Henüz yeniden üretilmedi ([locking.md](../design/locking.md)). | [#73](https://github.com/TasTugberk/Kale/issues/73) |
| **İşlem kaydı istemci önbelleklerini geçersiz kılmıyor** | Bir uygulama daha az işlemle ya da değişmiş `[Implies]` ile yeniden kurulduğunda, çalışan örnekleri eski etkin işlemleri 5 dakikaya kadar kullanmaya devam ediyor. | [#74](https://github.com/TasTugberk/Kale/issues/74) |
| **Yönetim arayüzünün oturumları bellekte** | Yalnızca tek örnek çalışabilir. Yeniden başlatma bütün yöneticilerin oturumunu kapatır. | [#75](https://github.com/TasTugberk/Kale/issues/75) |
| **Gizli bilgi sağlayıcı soyutlaması yok** | `DESIGN.md` bir soyutlama istemişti. Şu an sırlar yalnızca dosyadan okunuyor. Dosyaların yeterli olup olmadığına karar verin. | [#76](https://github.com/TasTugberk/Kale/issues/76) |
| **Gözlemlenebilirlik** | Yalnızca `GET /health` var ve veritabanını denetlemiyor. Metrik ya da iz (trace) yok. | [#77](https://github.com/TasTugberk/Kale/issues/77) |
| **Denetim kaydı (audit)** | Kararlaştırıldığı gibi yalnızca alan olayları (kancalar) var. Kimin neyi değiştirdiğine dair saklanan bir kayıt yok. | [#78](https://github.com/TasTugberk/Kale/issues/78) |
| **PR #68: Windows geliştirme yığını, beklemede** | `scripts/dev-stack.ps1`. Gönderilmiş sürüm uçtan uca çalışıyor. İncelemeden gelen düzeltmeler proje sahibinin makinesinde, başka bir çalışma ağacında **commit edilmemiş** halde duruyor ve şirketin antivirüsü yeniden yazılan betiği "zararlı içerik" diye engelliyor. Karar verin: (a) BT'den betiğin yanlış alarm olarak serbest bırakılmasını isteyin; (b) ilk yöneticinin parolasını kapsayıcının içinde, Podman sırrından okuyun, böylece hiçbir sır PowerShell'den geçmez; ya da (c) PR'ı kapatın ve Git Bash yolunu belgeleyin. | [#68](https://github.com/TasTugberk/Kale/pull/68) |

**Bilerek konan sınırlar** (karara bağlandı, hata değil; ancak bilinçli olarak değiştirin):
- Her kullanıcının her uygulamada tek bir açık oturumu olur. Başka bir yerden yeniden giriş, önceki oturumu sonlandırır.
- Bir oturumu sonlandırmak (yönetim arayüzü) yalnızca o uygulamadaki girişi bitirir. Cihaz Kale'nin kendisinde girişli kalır (en fazla 8 saat); diğer uygulamalar hâlâ parola sormadan giriş yapar. Birinin her yerde parola girmesini istiyorsanız kullanıcıyı devre dışı bırakın ya da parolasını değiştirin.
- Tek bir yönetici düzeyi var (`auth.Admin`). Uygulama sahipleri yalnızca kendi rollerini yönetemez.
- Gruplar düz (iç içe grup yok).
- Bir kullanıcıyı silmek (yönetim arayüzü, `admin delete-user`) kalıcıdır: oturumları sonlanır (olaylarla); erişimleri, rolleri, grup üyelikleri ve OpenIddict belirteçleri de silinir. Devre dışı bırakmak ise her şeyi sonrası için saklar. Son yönetici silinemez; bir yönetici kendi hesabını silemez. Kullanıcının adlarını düzeltmek oturumlarını kapatmaz; kimlik belirteçleri (ID token) yeni adları bir sonraki yenilemede (en geç 10 dakika içinde) alır.
- Bir uygulama (yönetim arayüzü, `admin delete-application`) ancak önce devre dışı bırakıldıysa silinir; `auth` hiçbir zaman silinmez. Açık oturumları sonlanır (olaylarla); rolleri, işlemleri, erişim satırları ve OpenIddict istemcileri (belirteçleriyle) silinir. Kullanıcılar ve gruplar kalır. Anahtarı daha sonra yeni bir uygulama olarak yeniden kaydedilebilir.
- Bir enum üyesinin adını değiştirmek yeni bir işlem oluşturur; eskisi eskimiş (obsolete) olur.
- İstemci uygulamanın her örneğinin kendi önbelleği var. Ortak önbellek gerekirse Redis değil, Valkey kullanın.

## 5. Önerilen sonraki adımlar

Bu sırayla:

1. **Sahiplik.** 3. bölümü doldurun ve depoyu bir kuruluş hesabına taşıyın (issue'lar ve PR'lar da birlikte taşınır).
2. **CI.** CI olmadan diğer her değişiklik risk taşır.
3. **Bir test ortamına ilk kurulum**, İngilizce metnin 9. bölümündeki listeye göre. Vekil sunucu sorusunu da orada karara bağlayın.
4. **İki adımlı giriş herkese zorunlu olsun mu?** `SignIn:RequireTwoFactor` ayarının açılıp açılmayacağına (ya herkes ya kimse) ve doğrulama anahtarlarının veritabanında şifrelenip şifrelenmeyeceğine karar verin (4. bölüm).
5. **Küçük düzeltmeler:** ortak danışma kilidi ve işlem kaydından sonra önbelleklerin geçersiz kılınması.
6. **Gözlemlenebilirlik:** OpenTelemetry ile metrik ve izler, `/health`'e veritabanı denetimi.
7. **`Kale.Auth.Client` 1.0.0'ı yayımlayın** (şirketin paket akışına) ve entegrasyon kılavuzunu izleyerek ilk gerçek uygulamayı bağlayın. Bu uygulamadan gelecek geri bildirim, sonraki herhangi bir özellikten daha değerli.
8. **PR #68 hakkında karar verin.**

---

## 6. Teknik bölümlerin özeti

| Bölüm | Ne anlatıyor |
|---|---|
| [6. Architecture and domain](handover.en.md#6-architecture-and-domain) | Bileşenler ve her birinin sorumluluğu. Yerel yığının çalışma şeması (portlar, `auth.kale.localhost` yayımlayıcısı). Güven sınırları. Veri modeli (ER şeması), veritabanının zorladığı kurallar, işlem kapsamaları (`[Implies]`) ve ETKİN oturumun tanımı. |
| [7. How data flows](handover.en.md#7-how-data-flows) | Veri akışları: uygulama ve işlem kaydı, giriş (sıra şeması), istemci uygulamada her isteğin denetimi (önbellekler; AuthService yanıt vermezse reddetme), belirteç yenileme, bir değişikliğin istemci önbelleğine nasıl ulaştığı: outbox tablosu → PostgreSQL LISTEN/NOTIFY → gRPC akışı (sıra şeması), yönetim arayüzü (BFF), arka plan işleri, yapılandırma ve sırlar. |
| [8. Decision log](handover.en.md#8-decision-log-the-alternatives-and-why) | Her kararın alternatifleri ve gerekçesi. Kayda geçmemiş, sonradan çıkarılmış gerekçeler † ile işaretli. |
| [9. Security and production checklist](handover.en.md#9-security-and-a-server-side-production-checklist) | Yalnızca geliştirme için olan anahtarlar ve onları üretimde neyin engellediği. AuthService ve yönetim arayüzü için üretim kontrol listesi (birlikte yedeklenmesi gerekenler dahil). Hiçbir yönetici giriş yapamadığında kurtarma adımları. |
| [10. Code tour](handover.en.md#10-code-tour-where-do-i-change-x) | "X'i nerede değiştiririm?" tablosu. |
| [11. Testing and how we work](handover.en.md#11-testing-and-how-we-work) | Testler, dallar ve PR'lar, inceleme döngüsü ve Claude Code'un bu projede nasıl kullanıldığı. `CLAUDE.md`'yi değiştirmek ajanların çalışma biçimini de değiştirir. |
| [12. Troubleshooting](handover.en.md#12-troubleshooting-server-and-dev-stack) | Sunucu ve geliştirme yığını sorunları ile çözümleri. Uygulama tarafındaki sorunlar için: [kılavuz §16](../integration/guide.tr.md#16-sorun-giderme). |
| [locking.md](../design/locking.md) | Kilit haritası: kim neyi hangi sırayla kilitliyor, sıra kuralları, bilinen sorunlar. |

## 13. Sözlük

Temel kavramlar (uygulama, işlem, rol, grup, erişim, oturum, erişim ve yenileme belirteçleri) [kılavuzun 2. bölümünde](../integration/guide.tr.md#2-karşılaşacağınız-kavramlar). Kale'nin kodunda geçen terimler:

| Türkçe | İngilizce (kod) | Anlamı |
|---|---|---|
| Erişim satırı | Access row (`UserApplication`) | Bir kullanıcının bir uygulamaya erişimi: etkin ya da değil, isteğe bağlı bir varsayılan rolle. |
| Etkin işlemler | Effective operations | Bir role verilen işlemler ile onların kapsadığı her şey, eskimiş işlemler hariç. |
| Kapsama | Implication (`[Implies]`) | Bir işleme sahip olmak başka bir işlemi de verir. |
| Eskimiş işlem | Obsolete operation | Uygulamanın artık tanımlamadığı işlem. Silinmez ama artık verilemez. |
| ETKİN oturum | ACTIVE session | Tam tanımı İngilizce metnin 6.4 bölümünde (`SessionCheck`). |
| Uygulama belirteci | App token | Bir uygulamanın AuthService'i çağırmak için aldığı istemci kimlik bilgisi (client credentials) belirteci (`aud` = `urn:kale:auth-api`, `sid` yok). |
| Giden kutusu (outbox) | Outbox | Değişiklikle birlikte kaydedilen olayların tablosu. Satır kaydedilince olay AuthService örneklerine ulaşır (bir tetikleyici `pg_notify` çağırır); onlar da olayı uygulamaların akışlarına iletir. Satırlar bir gün sonra silinir. |
| Geçersiz kılma olayı | Invalidation event | `SessionStopped`, `RoleEdited`, `UserDisabled`: istemci uygulamalara önbellekteki bir yanıtı atmalarını söyler. |
| Yayımlayıcı (issuer) | Issuer | AuthService'in herkese açık temel adresi. Her belirteçte yer alır. |
| Anahtar halkası | Key ring | `server_keys` tablosundaki anahtarları şifreleyen Data Protection anahtarları. |
| Ön yüz için arka uç (BFF) | Backend for frontend | Belirteçleri tarayıcı yerine tutan yönetim arayüzü sunucusu. |
| Kapalı kalma | Fail closed | AuthService yanıt veremezse izin vermek yerine reddetmek. |
| Süper yönetici | Superadmin (`auth.Admin`) | Tek yönetici düzeyi. |
| h2c | h2c | TLS'siz HTTP/2. Yalnızca yerel geliştirmede gRPC için kullanılır. |
