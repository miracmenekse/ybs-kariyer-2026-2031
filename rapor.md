# Yönetim Bilişim Sistemleri (YBS / MIS) Mezunları İçin Önümüzdeki 5 Yıl (2026–2031): Kanıta Dayalı Kariyer ve Rol Dönüşümü Raporu

> **Hazırlanma Tarihi:** 2026-12-20  
> **Hedef Kitle:** YBS (MIS) Son Sınıf Öğrencileri için Kariyer Konuşması Altyapısı  
> **Kanıt Protokolü:** MiR&D D1–D5 Sınıflandırması — Tüm kaynak kodları [kaynakca.md](kaynakca.md) dosyasında DOI/URL ve birebir alıntılarla doğrulanmıştır. Doğrudan kaynağa dayanmayan sentez ve öneriler **`[Yorum]`** olarak işaretlenmiştir.

---

## Yönetici Özeti

Akademik literatür (D1), resmi iş gücü istatistikleri ile uluslararası kuruluş raporları (D1–D2), güncel ampirik ön baskılar (D3) ve sektör uygulayıcılarının transkriptleri (D4) birlikte değerlendirildiğinde, 2026–2031 dönemine ilişkin tablo "yapay zekâ tüm işleri yok edecek" söyleminden çok daha yapısal ve incelikli bir gerçeğe işaret etmektedir:

1. **Kitlesel Yok Oluş Yok, Ancak "Giriş Seviyesi Darboğazı" Var:** ABD'de milyonlarca çalışanın bordro verilerini Haziran 2026'ya kadar izleyen Stanford çalışması (ön baskı), ekonomi genelinde kitlesel işten çıkarma olmadığını, ancak YZ'ye en açık mesleklerde **22–25 yaş arası genç çalışan istihdamının** akranlarına kıyasla **%19 geriye düştüğünü** ve bu açığın Ağustos 2025'ten bu yana büyüdüğünü göstermektedir `[D3-01]`. Düşüş işten çıkarmadan değil, **yeni mezun/junior işe alımlarının daralmasından** kaynaklanmaktadır `[D3-01]`, `[D2-04]`.
2. **İkame Değil, Görev Dönüşümü ve "Tırtıklı Teknoloji Sınırı":** ILO (2025) küresel ölçekte her 4 çalışandan 1'inin (yüksek gelirli ülkelerde %34) GenAI maruziyeti taşıdığını, ancak en olası sonucun işlerin tamamen yok olması değil **dönüşmesi** olduğunu ortaya koymaktadır `[D2-02]`. Dell'Acqua vd. (2026), YZ'nin bazı bilgi görevlerinde performansı dramatik biçimde artırırken benzer zorluktaki başka görevlerde düşürdüğünü ("*jagged technology frontier*") kanıtlamıştır `[D1-08]`.
3. **Kullanım Patlaması vs. Güven Paradoksu:** Stack Overflow 2025 anketinde geliştiricilerin **%84'ü** YZ araçlarını kullanıyor veya kullanmayı planlıyor (%51 günlük kullanım); buna karşın çıktıların doğruluğuna **güvenmeyenler (%46)** güvenenlerden (%33) fazladır ve yalnızca **%3'ü** "yüksek güven" duymaktadır `[D2-03]`. Bu paradoks, YBS mezunlarının klasik "üretici/raporlayıcı" rolünden **"doğrulayıcı, orkestratör ve hesap verebilir karar mimarı"** rolüne kaymasının ana motorudur `[D1-02]`, `[D2-03]`, `[D4-01]`. `[Yorum]`
4. **Makro Talep Hâlâ Güçlü:** ABD Çalışma İstatistikleri Bürosu (BLS) 2025–2035 projeksiyonları, YBS'nin çekirdek alanları olan **Veri Bilimcileri (+%35)**, **Yönetim/İş Analistleri (+%10)** ve **Bilgisayar Sistem Analistleri (+%8)** için ortalamanın çok üzerinde büyüme öngörmektedir `[D1-18]`. WEF 2025 raporu ise 2030'a kadar mevcut beceri setlerinin **%39'unun** değişeceğini, işverenlerin **%86'sının** YZ ve bilgi işlemenin iş modellerini dönüştürmesini beklediğini raporlamaktadır `[D2-01]`.

---

## 1. YBS Rol Dönüşüm Analizi ve Tablosu (2026–2031)

Ajan tabanlı yapay zekâ (agentic AI) sistemleri, tek seferlik metin/kod üretiminden çıkıp çok adımlı araç kullanımı, API çağrısı ve iş akışı yürütmeye geçerken `[D1-04]`, `[D3-03]`, `[D4-04]`, YBS mezunlarının geleneksel giriş seviyesi görevleri doğrudan baskı altına girmektedir. Zahedi (2026, ön baskı) bu durumu *"çıraklık merdiveninin en alt basamağının kaldırılması"* olarak tanımlar `[D3-02]`; Mayer vd. (2025) ise yeni mezunların (*entry-level professionals*) bu ortamda hayatta kalabilmek için aktif **iş şekillendirme (*job crafting*)** stratejileri geliştirmek zorunda kaldığını belgeler `[D1-01]`.

### Tablo 1: Klasik YBS Rollerinin 2026–2031 Dönüşüm Haritası

| Klasik YBS Rolü | Daralan / Otomasyona Açık Görevler | Evrilen Çekirdek Rol (2026–2031) | Yeni Doğan / Bitişik Roller | Dayanak Kaynaklar |
|---|---|---|---|---|
| **1. İş Analisti (Business Analyst)** | Standart gereksinim dokümantasyonu, rutin toplantı özeti, statik süreç haritası çizimi, şablon kabul kriterleri yazımı | **Sosyoteknik Süreç & Ajan Tasarımcısı:** Kurumsal darboğazları teşhis eden, hangi alt görevin insanda hangisinin ajanda kalacağını belirleyen ("jagged frontier" yönetimi), paydaş uzlaşısı kuran analist | *AI Workflow Designer*, *Agentic Process Analyst*, *AI Adoption Specialist* | `[D1-08]`, `[D1-12]`, `[D1-18]` (BLS +%10), `[D2-02]`, `[D3-03]` |
| **2. Product Owner / Ürün Yöneticisi (PM)** | Mekanik backlog/user story yazımı, yüzeysel rakip taraması, basit PRD taslağı oluşturma | **Olasılıksal Ürün ve Hesap Verebilirlik Lideri:** Deterministik olmayan (olasılıksal) YZ özelliklerinin hata toleransını, değerlendirme metriklerini (*evals*) ve etik/güvenlik sınırlarını (*guardrails*) yöneten; hesap verebilirliği üstlenen PM | *AI Product Manager*, *AI Evaluation & Trust Lead*, *Product-Program Strategist* | `[D1-02]`, `[D1-03]`, `[D1-15]`, `[D4-02]` |
| **3. Veri / BI Analisti** | Rutin SQL sorgu yazımı, tekrarlayan haftalık/aylık statik Excel/BI raporlaması, temel veri temizliği | **Karar Zekâsı ve Veri Yönetişimi Analisti:** Otomatik üretilen analizlerin istatistiksel/iş mantığı doğrulamasını yapan, veri kalitesi ve semantik katman kuran, stratejik karar bağlamı sunan analist | *Analytics Engineer*, *Decision Intelligence Analyst*, *AI Data Governance Specialist* | `[D1-09]`, `[D1-18]` (BLS Veri Bilimi +%35), `[D2-01]`, `[D2-02]` |
| **4. ERP / Dijital Dönüşüm Danışmanı** | Manuel modül konfigürasyon kılavuzu takibi, tekrarlı veri göçü/eşleştirme, standart kullanıcı destek talepleri | **Ajan Destekli Kurumsal Mimari ve Değişim Lideri:** ERP sistemlerine çoklu ajan ve RAG katmanlarını entegre eden, departmanlar arası istisna (*exception*) yönetimi ve kurumsal değişim direncini çözen danışman | *Agentic ERP Consultant*, *Enterprise AI Transformation Architect*, *Socio-Technical Alignment Lead* | `[D1-04]`, `[D1-12]`, `[D3-04]` (ön baskı), `[D4-04]` |
| **5. Yazılım / Sistem Analisti** | Şablon CRUD/boilerplate kodlama, temel birim testi taslağı, basit dokümantasyon ve prototip üretimi | **Sistem Mimarisi, Doğrulama ve Orkestrasyon Uzmanı:** Ajanların ürettiği kod ve bileşenleri güvenlik, ölçeklenebilirlik, bakım kolaylığı ve kurumsal spesifikasyon açısından denetleyen sistem analisti | *AI Systems Integrator*, *Agent Orchestration Engineer*, *Automated Verification & QA Architect* | `[D1-05]`, `[D1-06]`, `[D1-16]`, `[D1-18]` (BLS +%8), `[D2-03]`, `[D2-05]`, `[D4-01]`, `[D4-03]` |

### Özet Sınıflandırma: Hangi Roller Daralıyor, Evriliyor, Doğuyor?

- **Daralan Katman (Yüksek İkame Riski):** Saf yürütme ve büro/dokümantasyon ağırlıklı giriş seviyesi roller — örneğin yalnızca hazır şablonla rapor çeken junior BI analistleri, salt kod çevirisi/CRUD yapan junior geliştiriciler ve rutin veri/destek operatörleri `[D1-11]`, `[D2-01]`, `[D2-02]`, `[D3-01]`.
- **Evrilen Katman (Yüksek Talep, Yükselen Çıta):** İş problemi ile teknoloji mimarisi arasında köprü kuran tüm YBS çekirdek rolleri (İş Analisti, PM, Sistem Analisti, ERP Danışmanı, Veri Analisti). İş sayısı makro düzeyde büyümeye devam ederken (`+%8` ile `+%35` arası) `[D1-18]`, giriş seviyesi beklenti çıtası "üretmekten" **"doğrulama, entegrasyon ve iş etkisi üretmeye"** yükselmektedir `[D1-01]`, `[D2-03]`, `[D4-03]`.
- **Yeni Doğan Roller:** *AI Product Manager* `[D4-02]`, *Agentic Workflow / Process Designer* `[D1-04]`, `[D1-17]`, *AI Evaluation & Governance Specialist* `[D1-02]`, `[D1-03]`, `[D4-01]`, *Enterprise AI / MCP Integration Specialist* `[D4-04]`. `[Yorum: Bu rol unvanları 2026 itibarıyla hızla standartlaşmakta ancak 2030'a kadar şirket ölçeğine göre mevcut PM/BA/Sistem Analisti unvanlarının içine emilme olasılığı da yüksektir.]`

---

## 2. Öngörülebilirlik Matrisi (2026–2031): Yüksek Güvenli Trendler vs. Belirsiz Alanlar

Gelecek 5 yıl hakkında öğrencilere dürüst bir çerçeve sunmak için, **yapısal veriyle yüksek güvenle öngörülebilen** gelişmeleri, **yüksek belirsizlik/spekülasyon içeren** alanlardan net biçimde ayırmak gerekir `[Yorum]`.

### Tablo 2: 2026–2031 Öngörülebilirlik Matrisi

| Boyut | Yüksek Güvenle Öngörülebilen Gelişmeler (Veri + Yapısal Trend) | Belirsiz / Spekülatif Alanlar (Tahmin Riski Yüksek) | Kanıt Dayanağı |
|---|---|---|---|
| **İş Gücü ve İstihdam** | • Giriş seviyesi (22–25 yaş) rutin beyaz yaka alımlarında seçiciliğin artması ve daralma baskısı.<br>• Veri, sistem analizi, yönetim danışmanlığı ve siber güvenlik alanlarında orta-üst düzey talebin sürmesi.<br>• Mesleklerin yok olmasından çok görev bileşiminin (~%39 beceri dönüşümü) değişmesi. | • 2028–2031 arasında ajan sistemlerinin kurumsal orta kademe yönetici kadrolarını net olarak ne oranda daraltacağı.<br>• Türkiye ve gelişmekte olan ülkelerde KOBİ ölçeğinde benimsenme hızı (HIC %34 vs. LIC %11 makası). | `[D1-18]`, `[D2-01]`, `[D2-02]`, `[D3-01]`, `[D3-03]` |
| **Kurumsal YZ ve Ajan Benimsenmesi** | • Kurumsal yazılım (ERP, CRM, iç araçlar) içine gömülü RAG ve ajan akışlarının standartlaşması.<br>• "Benimseme–Güven Paradoksu": YZ kullanımı yaygınlaşırken insan denetimi, gözlemlenebilirlik (*observability*) ve doğrulama (*verification*) ihtiyacının kalıcı olması.<br>• Kurumlarda söylem ile pratik kurulum arasında sosyoteknik uyum gecikmesi yaşanması. | • Tam otonom, insan müdahalesiz uçtan uca çoklu ajan sistemlerinin kritik finans/ERP süreçlerinde güvenilirlik eşiğini ne zaman aşacağı.<br>• "AGI" veya temel model sıçramalarının takvimi ve maliyet eğrisi. | `[D1-04]`, `[D1-05]`, `[D1-07]`, `[D2-03]`, `[D3-04]`, `[D4-01]`, `[D4-04]` |
| **Rol ve Hesap Verebilirlik** | • Hesap verebilirliğin (*accountability*), etik sınırların ve nihai karar sorumluluğunun insanda (özellikle PM/yönetici rollerinde) kalması.<br>• Prototip üretmenin ucuzlaması; buna karşılık üretime hazır (*production-ready*), güvenli ve sürdürülebilir sistem kurmanın değer kazanması. | • Yeni doğan unvanların (*AI PM*, *Agent Orchestrator*) ayrı kalıcı meslekler mi olacağı, yoksa mevcut tüm YBS rollerinin standart tanımına mı dönüşeceği. | `[D1-02]`, `[D1-03]`, `[D4-02]`, `[D4-03]` |
| **Regülasyon ve Ücret Dinamikleri** | • Yapay zekâ güvenliği, veri gizliliği, telif ve denetlenebilirlik (ör. AB AI Act ve sektörel regülasyonlar) gereksinimlerinin kurumsal uyumluluk iş yükünü artırması.<br>• YZ'yi tamamlayıcı kullanan ile kullanmayan çalışanlar arasındaki üretkenlik ve ücret eşitsizliğinin açılması. | • Yapay zekâ kaynaklı otomasyon vergileri, zorunlu insan-döngüsü yasaları veya sektör bazlı lisanslama kurallarının kesin biçimi. | `[D1-10]`, `[D1-11]`, `[D2-01]` |

---

## 3. Son Sınıf YBS Öğrencisi Yetkinlik Haritası (Mezuniyet + İlk 2 İş Yılı)

Akademik literatür (`[D1-01]`, `[D1-08]`, `[D1-13]`, `[D1-14]`, `[D1-17]`), işveren anketleri (`[D2-01]`, `[D2-03]`) ve uygulayıcı deneyimleri (`[D4-01]`, `[D4-02]`, `[D4-03]`), yeni mezunların "sertifika toplama" tuzağına düşmek yerine **gerçek sistem kurma, doğrulama ve iş problemi çözme** yetkinliğine odaklanması gerektiğini göstermektedir.

### Tablo 3: Aşamalı Yetkinlik Haritası (Teknik + Yönetsel / Sosyoteknik)

| Dönem | Teknik Yetkinlikler (Olmazsa Olmaz) | Yönetsel & Sosyoteknik Yetkinlikler | Somut Kanıt / Portföy Çıktısı `[Yorum]` |
|---|---|---|---|
| **Mezuniyete Kadar (0–6 Ay)** | 1. **Veri & SQL/Python Temeli:** YZ'nin yazdığı sorguyu/kodu okuyup hata ayıklayabilecek düzeyde veri modelleme ve Python/SQL okuryazarlığı `[D1-16]`, `[D2-03]`.<br>2. **Olasılıksal Sistem ve Ajan Okuryazarlığı:** LLM sınırları (halüsinasyon, bağlam penceresi), RAG mantığı, API/MCP üzerinden araç bağlama ve basit iş akışı otomasyonu `[D1-17]`, `[D4-02]`, `[D4-04]`.<br>3. **Doğrulama & Test Disiplini:** YZ çıktısını körü körüne kabul etmeme; test senaryosu, uç durum (*edge case*) ve doğruluk kontrolü `[D1-08]`, `[D2-03]`. | 1. **Analitik ve Eleştirel Düşünme:** WEF 2025'te işverenlerin %70'inin bir numaralı çekirdek becerisi `[D2-01]`, `[D1-13]`.<br>2. **Problem Çerçeveleme:** Çözümden (araçtan) önce iş problemini ve başarı metriğini tanımlama `[D1-12]`, `[D4-02]`.<br>3. **Ürün/Süreç Tersine Mühendisliği:** Gerçek YZ ürünlerini kullanıcı değil PM/analist gözüyle parçalayıp hata modlarını analiz etme `[D4-02]`. | • GitHub'da çalışan 2 uçtan uca proje (ör. bir iş sürecini otomatikleştiren, değerlendirme/eval testli RAG veya ajan akışı).<br>• 1 gerçek şirketin/ürünün YZ özelliklerini analiz eden vaka dokümanı. |
| **İlk 2 İş Yılı (0–24 Ay)** | 1. **Üretim Düzeyi (*Production-Ready*) Sistem Mimarisi:** Demo ile ölçeklenebilir, güvenli, izlenebilir (*observable*) kurumsal sistem arasındaki farkı yönetme `[D4-01]`, `[D4-03]`, `[D4-04]`.<br>2. **Ajan Değerlendirme (*Evals*) ve Güvenlik/Gizlilik:** Doğruluk, gecikme, maliyet, veri sızıntısı ve erişim kontrolü metrikleri kurma `[D1-03]`, `[D1-07]`, `[D2-01]`.<br>3. **Kurumsal Entegrasyon (ERP/CRM/BI):** Eski (*legacy*) sistemlerle yeni YZ katmanları arasında veri hattı ve istisna yönetimi `[D1-04]`, `[D3-04]`. | 1. **Hesap Verebilirlik ve Yönetişim:** "YZ öyle dedi" demeden kararın kurumsal sorumluluğunu alma ve etik sınırlar (*guardrails*) koyma `[D1-02]`, `[D1-03]`.<br>2. **Aktif İş Şekillendirme (*Job Crafting*):** Giriş seviyesi rutin işlerin ötesine geçip üst düzey koordinasyon ve paydaş iletişimine talip olma `[D1-01]`, `[D3-02]`.<br>3. **Sosyoteknik Değişim Yönetimi:** Teknolojiye direnen ekipleri eğitme, iş akışlarını yeniden tasarlama `[D1-12]`, `[D2-01]`. | • Çalışılan kurumda ölçülebilir zaman/hata tasarrufu sağlayan en az 1 canlı otomasyon/analitik çözüm.<br>• Çok disiplinli (yazılım + iş birimi) bir projede gereksinimden canlıya alıma kadar uçtan uca sahiplik. |

---

## 4. İnsanlar Ne Diyor? (Sahadan Gerçek Sesler: Yeni Mezunlar, Kıdemliler, İşe Alım Yöneticileri ve Türkiye YBS Nabzı — D4)

Akademik makaleler ve makro raporlar büyük resmi çizer; ancak bir son sınıf öğrencisinin zihnindeki asıl soruları yanıtlayan şey **sektörde şu an masanın iki tarafında oturan gerçek insanların ne hissettiği ve ne tartıştığıdır**. Bu bölüm, 2025–2026 döneminde kamuya açık uygulayıcı tartışmalarından (Hacker News'te 500+ yorumluk canlı başlıklar `[D4-06]`), TED/YouTube uygulayıcı transkriptlerinden (`[D4-01]`–`[D4-03]`) ve Türkiye YBS öğrenci/mezun ekosisteminden (`[D4-07]`) derlenen **5 baskın insan sesini** özetlemektedir. *(Not: Tüm bu katman **D4 — Gri Literatür** düzeyindedir; bilimsel genelleme değil, saha nabzı olarak okunmalıdır.)*

### 4.1. İşe Alım Yöneticileri ve Kıdemlilerin Acımasız Gerçekçiliği: "Junior Yetiştirmek Lüks Mü Oldu?"
Sahadaki en sert tartışma, yeni mezun alımının kısa vadeli maliyeti etrafında dönüyor. Kıdemli geliştirici ve yöneticiler, eskiden 1–2 yıl yatırım yapılıp yetiştirilen junior profiline artık şirketlerin sabrı kalmadığını açıkça dile getiriyor `[D4-06]`:
> *"Hiring a junior dev is a luxury for big companies that can afford to tie up senior devs tandem coding with a junior for months... It's two years of negative $ output for the $ you put in and after those two years the junior dev leaves anyway for a more senior position."* — `comrade1234`, HN (2025-05-18) `[D4-06]`

Buna paralel olarak startup ekosisteminde "junior/mid almıyoruz" açıklamaları manşet olurken, AI-native girişimlerin doğrudan *"toplantıya girip 1 saniyede BigQuery/Postgres'ten grafik ve analiz çıkaran sesli YZ veri analisti"* (`deepdarkforest`, HN 2025-11-09 `[D4-06]`) gibi araçlar geliştirmesi, salt rutin raporlama yapan giriş seviyesi rollerdeki baskıyı somutlaştırıyor.

### 4.2. Şüpheciler ve "YZ Bahane Ediliyor" Sesi: Abartıya Karşı Gerçekçilik
Sektördeki her kıdemli "YZ junior'ları bitirdi" anlatısına katılmıyor. Tam tersine, önemli bir uygulayıcı kesimi şirketlerin **kötü yönetim, faiz/bütçe daralması ve işten çıkarmaları meşrulaştırmak için YZ'yi kalkan yaptığını** savunuyor `[D4-06]`:
> *"Saying 'we don't need as many staff because AI' is an oft-repeated trope because it sounds like a reasonable excuse to fire people."* — `exabrial`, HN (2026-05-31) `[D4-06]`

Bir başka kesim ise YZ ajanlarının "junior gibi" konumlandırılmasına pratik deneyimden itiraz ediyor: **İnsan junior hata yapar ama öğrenir; YZ aynı hatayı tekrar tekrar yapar** `[D4-06]`:
> *"Not only does your fancy AI junior randomly spew bullshit back at you; that happens with humans as well; but it keeps doing it, never learning anything."* — `codr7`, HN (2025-05-18) `[D4-06]`

### 4.3. "Çıraklık Merdiveni Kırılırsa Yarının Kıdemlileri Nereden Çıkacak?" Kaygısı
Uygulayıcıların üzerinde en çok uzlaştığı uzun vadeli uyarı, hukuk ve danışmanlık gibi diğer mesleklerle kurulan benzetmede görülüyor: Rutin işler aslında yeni mezunun mesleği öğrendiği antrenman sahasıdır `[D4-06]`, `[D3-02]`:
> *"The legal industry has already figured out that LLMs can draft routine documents (and make massive mistakes) as well as a graduate lawyer, but that's not the point. That industry has properly recognised that this is where people learn the skills to do more complex, higher value work."* — `bigfatkitten`, HN (2025-05-18) `[D4-06]`

Ayrıca 2026'da büyüyen bir başka tartışma, **uzaktan çalışmanın (remote work)** yeni mezunların kurumsal bağlam öğrenmesini (örneğin muhasebe veya satış ekibiyle öğle yemeğinde işin mantığını kapmasını) zayıflattığına dikkat çekiyor (`uxhacker`, HN 2026-05-31 `[D4-06]`). `[Yorum: Bu gözlem YBS öğrencileri için altın değerindedir — YBS'nin gücü zaten satış, finans ve BT arasındaki gayriresmî dili anlamaktır; ilk iş yılında hibrit/ofis teması ve iş birimleriyle doğrudan iletişim kurmak büyük avantaj sağlar.]`

### 4.4. Umut ve Fırsat Sesi: "Motive Yeni Mezunlar İçin Tarihin En Verimli Dönemi"
Karamsarlığın yanında, YZ'yi temeli öğrenerek kullanan enerjik yeni mezunların **eskisinden çok daha hızlı kıdem kazanabileceğini** söyleyen güçlü bir uygulayıcı damarı da var `[D4-06]`, `[D4-02]`, `[D4-03]`:
> *"There has never been a more fertile environment for motivated learners to do more with less, and yet we still have a bias as an industry to seek the more experienced hand versus the energetic one."* — `jonathanrmumm`, HN (2025-02-06) `[D4-06]`
> *"juniors can leverage AI to become seniors much faster than people without AI... Just using AI to pump out code without knowing the details of how it works will not end up going well for the long haul."* — `mattbrewsbytes`, HN (2025-05-18) `[D4-06]`

Eski Google/Microsoft/IBM veri bilimcisi Aishwarya Srinivasan'ın 2026 tavsiyesi ise yeni mezunların en sık düştüğü hatayı özetliyor: *"İnsanlar sertifika biriktirip kurs üstüne kurs alıyor ama sıfır gerçek dünya deneyimi üretiyor; sonra neden geri dönüş alamadıklarına şaşırıyorlar"* `[D4-02]`.

### 4.5. Türkiye'de YBS Öğrencileri ve Mezunları Ne Konuşuyor? `[D4-07]`
Türkiye'deki YBS YouTube kanallarında (ör. Dr. AKADAL'ın *"Yapay Zeka YBS Mezununun İşini Elinden Alır mı?"*, BilgisayarKavramlari'nın *"YBS Okuyorum/Mezun Oldum, Peki Ya Sonra?"* ve öğrenci/mezun soru-cevap videoları) ve çevrim içi forumlarda öne çıkan 4 yerel tema şunlardır:
1. **"Junior Enflasyonu" ve Diploma Yetersizliği:** İlanlara binlerce başvuru geldiği, yalnızca YBS diplomasıyla ilk işi bulmanın çok zorlaştığı; staj, GitHub/proje portföyü ve ağ kurmanın (networking) belirleyici olduğu vurgulanıyor.
2. **"Kendini Geliştir" Yorgunluğu:** Öğrenciler soyut *"kendini geliştir"* klişesinden bıkmış durumda; somut olarak hangi araç, hangi rol ve hangi portföy çıktısına odaklanmaları gerektiğini duymak istiyorlar.
3. **Kodlama Kaygısı vs. Hibrit Avantaj:** *"Kodlama bilmeden YBS okunur mu?"* ve *"Yazılımda bilgisayar mühendisleriyle nasıl rekabet edeceğiz?"* en yaygın iki kaygı. Buna karşılık sektördeki YBS mezunları, saf yazılım yarışına girmek yerine **İş Analizi, BI/Veri Analitiği, Ürün Yönetimi ve ERP Danışmanlığı** gibi işletme+bilişim kesişimlerinde YBS'nin belirgin bir rekabet avantajı taşıdığını aktarıyor.
4. **Zorunlu Staj Eksikliği:** Zorunlu stajı bulunmayan YBS programlarında gönüllü staj kovalamayan öğrencilerin mezuniyet sonrası çok daha sert bir duvarla karşılaştığı sıkça dile getiriliyor.

### Tablo 4: "İnsanlar Ne Diyor?" — Saha Nabzı Özet Matrisi (D4)

| Kesim | En Güçlü Kaygı / Eleştiri | En Güçlü Fırsat / Çözüm Sesi | Dayanak |
|---|---|---|---|
| **İşe Alım Yöneticileri / Startup'lar** | Junior yetiştirmenin 1–2 yıllık maliyet/zaman yükü; AI'sız rutin işlerin ROI vermemesi | "AI-native", yüksek inisiyatifli (*high agency*), doğrudan müşteri/iş birimiyle konuşabilen generalist mezunlar | `[D4-06]` |
| **Kıdemli Mühendisler / Analistler** | YZ çıktısını anlamadan yapıştıran (*AI slop*) junior'ları denetleme yorgunluğu; şirketlerin YZ'yi işten çıkarma bahanesi yapması | Temeli (hata ayıklama, mimari, veri mantığı) bilen junior'ların YZ ile çok daha hızlı büyümesi | `[D4-03]`, `[D4-06]` |
| **Ürün & AI Liderleri** | Sertifika toplayıp gerçek ürün/sistem kurmayan adaylar; ajanlara güven eksikliği | Olasılıksal ürün düşüncesi, gerçek ürünleri parçalayıp analiz etme, doğrulama/güven mimarisi | `[D4-01]`, `[D4-02]` |
| **Türkiye YBS Öğrenci & Mezunları** | Junior enflasyonu, "kendini geliştir" klişesi, mühendisliklerle rekabet kaygısı | Staj + somut portföy + YBS'nin hibrit kalesi (İş Analizi, BI, ERP, PM) | `[D4-07]` |

---

## 5. Araştırma Yöntemi ve Açık Veri Envanteri Notu

Bu rapor, MiR&D protokolüne uygun olarak üç bağımsız kanıt kanalı üzerinden üçgenleme yapılarak oluşturulmuştur:
1. **Akademik Literatür (D1 & D3):** `search_papers.py` ile 2023–2026 yılları arasında OpenAlex, Crossref ve arXiv üzerinden 4 sorgu ekseninde toplam **342 tekil kayıt** taranmış (`ham/q1_mis_career.json` – `q4_landmark_labor.json`), yüksek atıflı ve DOI'si doğrulanmış çekirdek çalışmalar seçilmiştir. *(Not: Semantic Scholar 429 hız sınırına, DBLP ise bot korumasına takıldığı için OpenAlex, Crossref ve arXiv sonuçları temel alınmıştır.)*
2. **Resmi İstatistikler ve Açık Veri API'leri (D1–D2):** `public-api-lookup` (`ham/public_apis.txt`) ile 2.861 API içinden `Jobs`, `Open Data`, `Government` ve `Development` kategorilerinde `--auth none` API'ler taranmış `[D4-05]`; ayrıca BLS OOH (2025–2035), WEF Future of Jobs 2025, ILO Working Paper 140, Stanford DEL (Ağustos 2026 güncellemesi) ve Stack Overflow 2025 AI sayfaları birincil URL'lerinden indirilerek K1–K3 düzeyinde doğrulanmıştır (`ham/web_*.json`).
3. **Sektör Nabzı (D4):** `agent-reach` aracının girişsiz çalışan `youtube` (altyazı/transkript), `github` ve `web` kanalları kullanılmış; 3 konferans/uygulayıcı konuşmasının tam altyazısı (`ham/yt_sub_*.json`) ve kurumsal ajan ekosistemindeki açık kaynak repolar (`ham/gh_search_1.json`) incelenmiştir.
