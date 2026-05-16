# AI Prompt Log — Alaaddin Eren Namlı (Backend)

This document collects representative example prompts I used during the final
milestone of the CMPE 354 Spring 2026 project (Mapcess), organized by tool and by
chat. It accompanies the **AI Transparency & Documentation** section of my
individual contribution report.

## Workflow & Methodology

For this course project I created a dedicated **Claude Project**, which let me keep
all project-related context (codebase conventions, milestone goals, recurring
instructions) in one place instead of re-explaining it in every conversation.

Within that project I deliberately worked across **multiple separate chats rather
than one long conversation**. My Claude Project chats were each scoped to a
specific area of the stack — separate chats for Spring Boot, Docker, JavaScript &
React, and Flutter, plus a dedicated chat for high-level planning. I used these
chats mainly for design discussions, technical questions, and brainstorming.
Keeping chats scoped this way had three benefits:

- Each conversation stayed focused, with only the context relevant to that area.
- The assistant produced more accurate, less noisy output.
- The prompt history for any given topic or feature was easy to trace.

For the hands-on implementation I used **Claude Code**, again in separate chats
but scoped per feature or task (for example, the report refactor and raising test
coverage). I used **Gemini** mainly for issue writing and milestone planning. The
prompts below are organized by tool and by the chat they belong to.

---

## Claude

Within the Claude Project, my conversations fell into the following task-scoped
chats. Prompts are grouped accordingly.

### Spring Boot (Backend)

Backend design and implementation — gamification and leaderboard services, custom
routing profiles, the report feed, and backend unit tests.

**Example Prompts**

- senden spring boot uzmanı olarak sorularıma cevap vermeni istiyorum

- @transactional nedir

- sl4fj nedir

- Double ile double arasında fark var mı

- fasterxml nedir

- tools.jackson diye değil mi import?

- owasp a07 nedir

- spring-security-test nedir

- vscode da test çalıştırınca build failed diye hata alıyorım

- mvnw verify ne işe yarar

- flyway nedir ne işe yarar

- flyway postgre ile nasıl kullanırım

- biz önceden migration toolu kullanmıyorduk o neden hep hibernate tablolaları var. şimdi yeni şeyler eklediğimde flyway ile drop constraint falan migrationları yapıyoruz. ne yapsak daha iyi olur

- vscodeda soldaki test barı ile test edince docker container ile mi test ediyor

### Docker

Containerization and local environment setup (Docker Compose, service wiring).

**Example Prompts**

- Sen bir Docker uzmanı gibi davran ve ona göre cevap ver. Springboot uygulamamı geliştirirken bana yardımcı olmanı istiyorum

- docker compose up ile başlattığım uygulamayı nasıl kapatırım ya da refresh için sıfırlarım

- loglara nasıl bakarım?

- docker compose down demeden tekrar docker compose up build dersem ne olur

### JavaScript & React (Web)

Web client work — the leaderboard page, badge UI, routing-preferences profile
section, and feed filter controls.

**Example Prompts**

- sen bir javascript ve react uzmanısın bana yardım etmeni istiyorum

- testleri nasıl çalıştırcam

### Flutter (Mobile)

Mobile client work — the leaderboard screen and profile badge surfaces, and accessibility filter integration.

**Example Prompts**

- Sen bir flutter uzmanısın ve bu projede mobil geliştirmemde bana yardım etmeni istiyorum

- backendde spring boot kullanıyoruz endpointler hazır. mobil uygulama bir feature ekleyeceğim ama önce bilgisayarımı mac hazırlamam gerekiyor geliştirme için sanırsam

- vs code extension indirdim sdk bulamadı donwload edecek. nereye kurmalıyım

- add sdk seçeneği de verdi vscode onu da ekledim. locate edemedi. flutter klasöründe nereye kadar seçmeliyim locate etmesi için

- android studio nasıl yüklerim

- her şey hazır emulatörü de android studiodan çalıştırdım. sonra projemi nasıl görcem emülatörde

- android studiodan kendi telefonuma yansıtma yapabilir miyim uygulamamı denemek için. iphone 15 kullanıyoru

- flutter da test coverage nasıl görürüm

### Planning

Designing subsystems and breaking milestone work into tasks before implementation.

**Example Prompts**

- ilk defa bu projede claude code u kullanıcam. nasıl daha efektif kullanabilirim

- mvp hazır aslında, ben genel olarak backend kısmındayım grupça bölüştük

- projemizdeki mevcut report yapısını değiştirmek daha hiyerarşik ve çok kategorili hale getirmek isitoyoruz. mesela engelli rampası ile ilgili issue var ama bu issue nasıl bir issue? rampa hiç mi yok? rampa çok mu eğimli? rampa çok mu dar? rampanın üzeri mi bozuk hasarlı vb.

- Q: Kategori yapısı ne kadar derin olsun? A: duruma göre değişir bu ama çok derin olmasın bence

  Q: Routing engine bu kategorileri nasıl kullansın?
  A: personalized yapmayı planlıyoruz. mesela tekerlikli sandayle kullanıcı tipi oluşturup bu kullanıcıyı etkileyebilecek report kategorilerini backendde belirleyip routing ona göre yapmak istiyoruz. bu da ayrı bir feature tabi

  Q: Kategori yapısı sabit mi olsun yoksa admin ekleyebilsin mi?
  A: sabit olsa daha iyi

- isimlere takılmayalım. sana bir şey sormak istiyorum. amacım senle planlama yapıp claude code a kodlamayı yaptırmak. bunun için özel bir claude md gibi dosya türü var mı yoksa senden sadece prompt yazmanı mı isteyebilirim

- şemalar değişebilir mvp için biraz dağınık implement etmiş olduk. O RampReport aslında pozitif reportu temsil ediyor. Uygulamamızda pozitif reportlar da var. Eğer merdiven olan bir yere pozitif report olan ramp report atılırsa routing algoritması normalde merdivenden kaçınırken rampayı kullanarak merdiven üzerinden de yol vermeye başlıyor

- aklına gelebilecek çoğu şey olabilir. hatta inddor ve outdoor ayrımı da yapabiliriz. map ve routingden ziyade accessiblity odaklıyız bunu unutma.

- specs md den önce genel report planını hazırlayalım bu projenin dönüm noktası olacak. hiyerarşiyi de unutma bu arada

- Q: FEATURE reportları da oylama/verification sürecine girmeli mi? A: Evet, aynı sistem (5 oy, %60 ratio)

  Q: Bir lokasyona hem OBSTACLE hem FEATURE report atılabilir mi? A: Hayır, çakışma engellenmeli

  Q: Report'a şu an zorunlu olan alanlar neler? (Select all that apply) A: sanki  hepsi zorunlu ya

- Q: Medya (fotoğraf/video) zorunluluğu nasıl olsun? A: En az 1 medya zorunlu

  Q: Lokasyon nasıl girilecek? A: bunu hallettik mevcut duurmda

- ayrıca raporlara daha önce istemediğimiz numerik input alma özelliğini getirmek istiyoruz. accesibility standartları var ve örneğin rampalar buna uygun mu değil mi yükseklik eğim bilgisi vb. gerekiyor ve bu inputlar accesibilitye uygun mu değil mi kontrol edilecek gibi düşündük. Her kullanıcı ölçemeyeceği için opsiyonel bir input olarak düşündük. ama kontrol etmeli miyiz crowdsource amı güvenmeliyiz bilmiyorum. ayrıca başka userlar başka userların raporlarını editleyebilir bu da ayrı bir özellik

- Q: Başkasının raporunu kim editleyebilir? A: Her kayıtlı kullanıcı editleyebilir

  Q: Edit sonrası ne olur? A: Direkt kaydedilir

- sence seninle bu şekilde çalışmak mı daha iyi yoksa calude code un plan özelliğini kullanmak mı? claude code un plan özelliği nedir ne işe yarar? bu projede nasıl kullanabişirim mesela?

- db migration derken neyi kastediyorsun

- şu anda report edit ve delete endpointlerimiz özelliklerimiz bile yok. önce onu halletmemiz lazım

- ben update ve delete endpointlerini implement ettim. artık büyük report refactoruna geçebiliriz

- refactor implement edildi. Şİmdi seninle beyin. fırtınası yapalım. hangi kategorileri oluşturabiliriz. her kategori için hangi numerik inputları alabiliriz? hangileri routingi etkilemeli? sana referans olsun diye yaptıklarımın özeti aşağıda:

- ikisi de önemli. uygulamanın bir amacı da accessiblity ile ilgili bir database oluşturmak böylece engelli insanlar nerede ne var ne müsait görebilsin

- implementasyon işlerini claude code ile hallediyorum biz sadece planlama yapalım ve md oluşturalım. 3.ten kastın ne

- bence indoor asansör ile outdoor asansör farklı entryler olsun çünkü outdoor asansör routinge etki edebilir

- curb ne türkçesi. stairs onlynin amacı ne direkt missing ramp olmaz mı o

- sesli trafik ışığı yazdın mı bir de görme engelliler için sarı şeritleri

- her ramp için. bence sub kategori bazlı input field olmasın, width ile alakalı sorun olmasa bile width inputunu alalım böyle daha mantıklı değil mi

- şu anda numerik input alabileceğimiz kategoriler neler

- başka aklına gelen bir şey var mı

- 1-severitye gerek yok onun için fix mekanizmamız var zaten 2-aynı validasyon olsun entityden 3-o alanı kaldırdım 4-tüm report türleri için desc zorunlu zaten

- bazıları eksik bazıları var. elimizden geldiğince deadline a kadar implement etmeye çalışcağız. sırada admin var. admin featureu için bir markdown hazırlayalım. sence nasıl yapalım nasıl özellikleri olsun adminin

- backendde adminle alakalı hiçbir şey yok. frontendi bilmiyorum ben sadece backend yapıcam

- tamam da user silince reportlarına commentlerine validationlarına ne olacak?

- admin feature da tamam. neler eksikti?

- gamification için plan yapalım

- öyle yapalım ama unutturma bunu

- claude designa badge tasarlaması için nasıl bir prompt verebilirim

---

## Claude Code

Used for the hands-on implementation work — turning the designs and plans into
backend, web, and mobile code, and writing the accompanying tests.

### Report Refactor

Implementing the hierarchical, multi-category report system from the design specs.

**Example Prompts**

- @backend/SPECS.md dosyasını oku, bu dosyada oluşturduğumuz report sisteminin kategori sayısını genişleteceğimiz anlatılıyor. Adım adım yaptıklarını açıkla ve gereken değişiklikleri implement et.

- ben her child kategori kendi parentı ve kardeşleri ile aynı input şemayı kullansın istiyorum eğer kategori bazlı spesifik bir değişiklik yoksa. mesela tüm rampalarda eğim yükseklik ve genişlik olsun, illaki rampa çok eğimli kategorisi olmasına gerek yok rampa bozuk kategorisinde de bu inputlar olsun yine de

- dediğimi anladın mı sen?

- bu sadece rampa için değil diğer parent child kategoriler için de bu mantıkta olmalı

- testleri incele, değişiklik gerekiyorsa güncelle

- şu anda report numerik inputları optional mı report oluşturabilmek için?

### Test Coverage

Analyzing the backend test suite and raising coverage across controllers and services.

**Example Prompts**

- test coverageımızı nasıl görebilirim?

- integration testleri derken? onlar neden dahil olmuyor test komutu ile

- sonuçlar böyle

- bakıp analiz et ve testler üret

- eksik olan testleri üret

- böyle sonuç. 85den düşük olanları da 85 üstüne çekelim. mesela BackendApplication, OpenRouteServiceConfig, StatusConstraintMigration,
ReportController,
FixRequestController,
RoutingPreferencesController,
CustomRoutingProfileController,
CommentController
RegisteredUserController

- hata var bu dosyada

---

## Gemini

Used mainly for issue writing and milestone planning.

### Issue Writing & Planning

**Example Prompts**

- Webde ekran oranları sadece pcye göre yapılmış telefondan siteye girince UI oranlanmıyor butonlar falan büyük kalıyor. bununla alakalı issue yaz template ile

- webde şifre eğer gerekliliklerle uyuşmuyorsa hep aynı hatayı veriyor hatalar descriptive değil min 8 karakter olmalı, büyük küçük harf olmalı vb. bunu düzeltmeleri için issue yaz

- hem uygulama hem de accebility standartları ile alakalı tutoriallar planlıyoruz. bunlarla iligili issuelar yaz. genel tutorial ve uygulama tutorial direkt onboardingde olacak. report etme sayfasında ise seçilen kategoril ile ilgili bir tutorial butonu olacak oraya basınca sadece gerekli kısım gözükecek

- rapor ve filter kategorilerini çeşitlendirmemiz ve gerekirse sub kategoriler eklememiz gerekiyor. bunlarla alakalı issue yaz. mesela olumsuz ramp reportu var aama ramp hiç mi yok var da bozuk mu ya da düzgün değişse nesi düzgün değil çok mu eğimli vb. bu tarz çeşitlendirmeler için issue ya

- personalized capacity filters için bir issue yazmalıyız, nasıl planlarız

- olumlu raporların yeşil olumsuz raporların kırmızı logolu olmasını istiyoruz, verify olana kadar da soluk kırızı yeşil olsunlar, bunu hem mobil hem web için issue yaz

