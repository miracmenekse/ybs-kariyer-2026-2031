# Kaynakça ve Kanıt Envanteri (D1–D4)

> **Çalışma:** YBS (MIS) Son Sınıf Öğrencileri İçin 5 Yıllık (2026–2031) Kariyer ve Rol Dönüşümü Araştırması  
> **Tarih:** 2026-12-20  
> **Protokol:** MiR&D Bilimsel Kaynak ve Kayıt Kuralları (`arastirma/yontem/derin-arastirma-protokolu.md`)  
> **Ham Arama Kayıtları:** `arastirma/ybs-kariyer-5yil/ham/`

## Kanıt Düzeyi Sınıflandırması

| Düzey | Tanım | Kullanım Kuralı |
|---|---|---|
| **D1** | Hakemli dergi makalesi, hakemli konferans bildirisi veya resmi devlet istatistik kurumu yayını | Birincil bilimsel/resmi dayanak. DOI veya resmi URL doğrulandı. |
| **D2** | Yöntemi açık kurumsal rapor, uluslararası kuruluş araştırma raporu veya akademik kitap bölümü | Makro trend ve sektör ölçekli nicel dayanak. Birincil URL/DOI doğrulandı. |
| **D3** | Ön baskı (*preprint* / *working paper* — arXiv, SSRN, NBER, Stanford DEL) | Güncel ampirik sinyal; metin içinde **"ön baskı"** etiketiyle kullanılır. |
| **D4** | Gri literatür (konferans/TED konuşmaları transkriptleri, açık kaynak GitHub repoları, uygulayıcı kaynakları) | Sektör nabzı ve pratik bağlam; bilimsel genelleme yerine uygulayıcı perspektifi olarak sunulur. |
| **D5** | YZ çıktısı, model bilgisi (*model_knowledge*) veya birincil kaynağı doğrulanamayan ikincil aktarım | **Kaynak sayılmaz ve atıf yapılmaz.** Yalnız keşif/arama terimi üretimi için kullanılmıştır. |

> **Not (Doğrulama Kapıları):**
> - **K1 (Künye):** DOI / arXiv ID / resmi URL aracılığıyla başlık, yazar ve yıl eşleşmesi doğrulandı (`search_papers.py` JSON çıktıları veya birincil sayfa indirmesi).
> - **K2 (Birincil Kaynak):** İkincil haber/blog yerine özgün makale özeti, resmi kurum sayfası veya video transkriptine inildi.
> - **K3 (Birebir Alıntı / Veri):** Sayısal veriler ve kilit ifadeler `ham/` klasöründeki birincil çıktılardan birebir doğrulandı.

---

## D1 — Hakemli Akademik Literatür ve Resmi İstatistik Yayınları

### `[D1-01]` Mayer, A.-S., Baygi, R. M., & Buwalda, R. (2025)
- **Başlık:** Generation AI: Job Crafting by Entry-Level Professionals in the Age of Generative AI
- **Yayın Yeri:** *Business & Information Systems Engineering* (BISE)
- **DOI / URL:** `10.1007/s12599-025-00959-x` — https://doi.org/10.1007/s12599-025-00959-x
- **Atıf (OpenAlex):** 39 | **Doğrulama:** K1–K2 (`ham/q2_entry_level_ai.json`)
- **Özet Kanıt:** Üretken yapay zekânın (GenAI) bilgi işindeki giriş seviyesi profesyonellerin (ELP) işlerini nasıl dönüştürdüğünü ve yeni mezunların işlerini yeniden şekillendirme (*job crafting*) stratejilerini inceler.

### `[D1-02]` Ulloa, M., Butler, J. L., Haniyur, S., & Miller, C. (2026)
- **Başlık:** Product Manager Practices for Delegating Work to Generative AI: "Accountability must not be delegated to non-human actors"
- **Yayın Yeri:** *IEEE/ACM International Conference on Software Engineering: Software Engineering in Practice (ICSE-SEIP)*
- **DOI / URL:** `10.1145/3786583.3786849` — https://doi.org/10.1145/3786583.3786849
- **Atıf (OpenAlex):** 18 | **Doğrulama:** K1–K2 (`ham/q3_roles_pm_bi_erp.json`)
- **Özet Kanıt:** Yazılım ekiplerindeki Ürün Yöneticilerinin (PM) işlerini GenAI'ya devretme pratiklerini inceler; temel ilke olarak hesap verebilirliğin (*accountability*) insan olmayan aktörlere devredilemeyeceğini vurgular.

### `[D1-03]` Smith, G., Luka, N., Osborne, M., & Lattimore, B. (2026)
- **Başlık:** Guardrails versus Gatekeepers: Understanding Product Managers' Ethical Decision-Making in Generative AI
- **Yayın Yeri:** *ACM Conference on Fairness, Accountability, and Transparency (FAccT)*
- **DOI / URL:** `10.1145/3805689.3812395` — https://doi.org/10.1145/3805689.3812395
- **Atıf (OpenAlex):** 13 | **Doğrulama:** K1–K2 (`ham/q3_roles_pm_bi_erp.json`)
- **Özet Kanıt:** Ürün yöneticilerinin üretken YZ ürünlerinde sorumlu karar alma, koruyucu sınırlar (*guardrails*) ve kurumsal teşvik çatışmaları içindeki rolünü analiz eder.

### `[D1-04]` Sarferaz, S. (2025)
- **Başlık:** Implementing Agentic AI Into ERP Software
- **Yayın Yeri:** *IEEE Access*
- **DOI / URL:** `10.1109/access.2025.3621887` — https://doi.org/10.1109/access.2025.3621887
- **Atıf (OpenAlex):** 36 | **Doğrulama:** K1–K2 (`ham/q3_roles_pm_bi_erp.json`)
- **Özet Kanıt:** Kurumsal Kaynak Planlama (ERP) sistemlerine ajan tabanlı YZ'nin (agentic AI) entegrasyonunu; finans, tedarik zinciri, üretim ve satış süreçlerinin otonomlaştırılmasını inceler.

### `[D1-05]` Kemell, K.-K., Saarikallio, M., Nguyen-Duc, A., & Abrahamsson, P. (2025)
- **Başlık:** Still just personal assistants? – A multiple case study of generative AI adoption in software organizations
- **Yayın Yeri:** *Information and Software Technology*
- **DOI / URL:** `10.1016/j.infsof.2025.107805` — https://doi.org/10.1016/j.infsof.2025.107805
- **Atıf (OpenAlex):** 48 | **Doğrulama:** K1–K2 (`ham/q2_entry_level_ai.json`)
- **Özet Kanıt:** Yazılım organizasyonlarında GenAI benimsenmesini çoklu vaka çalışmasıyla inceler; kurumsal dönüşümün söylemdeki hızıyla pratikteki "kişisel asistan" aşaması arasındaki farkı ortaya koyar.

### `[D1-06]` Määttä, S., Kelanti, M., & Turhan, B. (2026)
- **Başlık:** Generative AI and the Future of Professional Software Development: Survey Findings from Finland
- **Yayın Yeri:** *ACM Joint European Software Engineering Conference and Symposium on the Foundations of Software Engineering (ESEC/FSE)*
- **DOI / URL:** `10.1145/3803437.3805619` — https://doi.org/10.1145/3803437.3805619
- **Atıf (OpenAlex):** 4 | **Doğrulama:** K1–K2 (`ham/q2_entry_level_ai.json`)
- **Özet Kanıt:** Profesyonel yazılım geliştiricilerle yapılan anket bulguları üzerinden üretken YZ'nin yazılım geliştirme geleceğine etkisini raporlar.

### `[D1-07]` Shome, P., Krishnan, S., & Das, S. (2025/2026)
- **Başlık:** Why Johnny Can't Use Agents: Industry Aspirations vs. User Realities with AI Agents
- **Yayın Yeri:** *ACM* (arXiv: `2509.14528`)
- **DOI / URL:** `10.1145/3786335.3813140` — https://doi.org/10.1145/3786335.3813140
- **Doğrulama:** K1–K2 (`ham/q2_entry_level_ai.json`)
- **Özet Kanıt:** Sektörün YZ ajanlarına yönelik yüksek beklentileri ile son kullanıcıların gerçek kullanım engelleri arasındaki uçurumu ampirik olarak inceler.

### `[D1-08]` Dell'Acqua, F., McFowland III, E., Mollick, E. R., Lifshitz-Assaf, H., et al. (2026 / ilk sürüm 2023)
- **Başlık:** Navigating the Jagged Technological Frontier: Field Experimental Evidence of the Effects of Artificial Intelligence on Knowledge Worker Productivity and Quality
- **Yayın Yeri:** *Organization Science* (SSRN: `4573321`)
- **DOI / URL:** `10.2139/ssrn.4573321` — https://doi.org/10.2139/ssrn.4573321
- **Atıf (OpenAlex/Crossref):** 684 | **Doğrulama:** K1–K3 (`ham/q4_landmark_labor.json`)
- **Birebir Alıntı (Özet):** *"We introduce and study the concept of a 'jagged technology frontier' to describe the uneven impact of artificial intelligence (AI) capabilities, where AI assistance improves performance for some tasks but worsens it for others, even within the same knowledge workflow and with a seemingly similar level of difficulty."*

### `[D1-09]` Doshi, A. R., Bell, J. J., Mirzayev, E., et al. (2024)
- **Başlık:** Generative artificial intelligence and evaluating strategic decisions
- **Yayın Yeri:** *Strategic Management Journal*
- **DOI / URL:** `10.1002/smj.3677` — https://doi.org/10.1002/smj.3677
- **Atıf (OpenAlex):** 430 | **Doğrulama:** K1–K2 (`ham/q3_roles_pm_bi_erp.json`)
- **Özet Kanıt:** Üretken YZ'nin stratejik kararları değerlendirme süreçlerindeki rolünü, sınırlarını ve yönetici yargısıyla ilişkisini inceler.

### `[D1-10]` Humlum, A., & Vestergaard, E. (2024/2025)
- **Başlık:** The unequal adoption of ChatGPT exacerbates existing inequalities among workers
- **Yayın Yeri:** *Proceedings of the National Academy of Sciences (PNAS)*
- **DOI / URL:** `10.1073/pnas.2414972121` — https://doi.org/10.1073/pnas.2414972121
- **Atıf (OpenAlex):** 237 | **Doğrulama:** K1–K3 (`ham/q4_landmark_labor.json`)
- **Birebir Alıntı (Özet):** *"Surveying 18,000 workers from 11 exposed occupations, we document that ChatGPT is widespread, especially among younger and less-experienced workers. However, substantial inequalities have emerged."*

### `[D1-11]` Teutloff, O., Einsiedler, J., Kässi, O., & Braesemann, F. (2025)
- **Başlık:** Winners and losers of generative AI: Early Evidence of Shifts in Freelancer Demand
- **Yayın Yeri:** *Journal of Economic Behavior & Organization*
- **DOI / URL:** `10.1016/j.jebo.2024.106845` — https://doi.org/10.1016/j.jebo.2024.106845
- **Atıf (OpenAlex):** 115 | **Doğrulama:** K1–K2 (`ham/q4_landmark_labor.json`)
- **Özet Kanıt:** Çevrim içi serbest çalışma ilanlarında 116 yetkinlik kümesini inceleyerek GenAI tarafından ikame edilebilen (*substitutable*) işlerde talep daralmasını, tamamlayıcı (*complementary*) işlerde ise talep artışını belgeler.

### `[D1-12]` Amanollahnejad, A., Fosso-Wamba, S., Shabbir, M. S., & Pakseresht, A. (2026)
- **Başlık:** Aligning Socio-Technical Systems: Rethinking AI Adoption and Digital Transformation in SMEs
- **Yayın Yeri:** *Information Systems Management*
- **DOI / URL:** `10.1080/10580530.2025.2612175` — https://doi.org/10.1080/10580530.2025.2612175
- **Atıf (OpenAlex):** 38 | **Doğrulama:** K1–K2 (`ham/q1_mis_career.json`)
- **Özet Kanıt:** KOBİ'lerde dijital dönüşüm ve YZ benimsenmesinin salt teknik değil, sosyoteknik sistem hizalaması gerektirdiğini ortaya koyar.

### `[D1-13]` Kajtazi, M., Holmberg, N., & Sarker, S. (2023)
- **Başlık:** The changing nature of teaching future IS professionals in the era of generative AI
- **Yayın Yeri:** *Journal of Information Technology Case and Application Research*
- **DOI / URL:** `10.1080/15228053.2023.2267330` — https://doi.org/10.1080/15228053.2023.2267330
- **Atıf (OpenAlex):** 23 | **Doğrulama:** K1–K2 (`ham/q1_mis_career.json`)
- **Özet Kanıt:** Üretken YZ çağında geleceğin Bilişim Sistemleri (IS/YBS) profesyonellerinin eğitiminde eleştirel değerlendirme ve sistem düşüncesinin önemini tartışır.

### `[D1-14]` De Silva, D., Huijser, H., Cunningham, S., & Press, N. (2024)
- **Başlık:** Essential Professional Skills and Competencies for Future Information Technology Graduates: Meeting IT Industry Demands
- **Yayın Yeri:** *IEEE International Conference on Engineering Management of Communication and Technology (EMCTECH)*
- **DOI / URL:** `10.1109/emctech63049.2024.10741786` — https://doi.org/10.1109/emctech63049.2024.10741786
- **Atıf (OpenAlex):** 12 | **Doğrulama:** K1–K2 (`ham/q1_mis_career.json`)
- **Özet Kanıt:** BT sektörünün yeni mezunlardan beklediği profesyonel yetkinlikler ile müfredat arasındaki beceri açığını (skills gap) inceler.

### `[D1-15]` Kumar, M., Beninger, S., Reppel, A., & Stanton, J. (2025)
- **Başlık:** Your synthetic teammate: Enriching new product development with generative AI
- **Yayın Yeri:** *Business Horizons*
- **DOI / URL:** `10.1016/j.bushor.2025.02.008` — https://doi.org/10.1016/j.bushor.2025.02.008
- **Atıf (OpenAlex):** 21 | **Doğrulama:** K1–K2 (`ham/q3_roles_pm_bi_erp.json`)
- **Özet Kanıt:** Yeni ürün geliştirmede (NPD) üretken YZ'nin "sentetik takım arkadaşı" (*synthetic teammate*) olarak nasıl konumlandırılacağını ve yöneticilere yönelik uygulama çerçevesini sunar.

### `[D1-16]` France, S. L. (2024)
- **Başlık:** Navigating software development in the ChatGPT and GitHub Copilot era
- **Yayın Yeri:** *Business Horizons*
- **DOI / URL:** `10.1016/j.bushor.2024.05.009` — https://doi.org/10.1016/j.bushor.2024.05.009
- **Atıf (OpenAlex):** 64 | **Doğrulama:** K1–K2 (`ham/q2_entry_level_ai.json`)
- **Özet Kanıt:** LLM tabanlı kod üretiminin yazılım geliştirme iş akışları ve geliştirici yetkinlikleri üzerindeki etkisini inceler.

### `[D1-17]` Issues in Information Systems (2025 & 2026)
- **Başlıklar:**
  - *AI career paths and skills for Information Systems graduates* (2025) — DOI: `10.48009/4_iis_2025_118` — https://doi.org/10.48009/4_iis_2025_118
  - *Automated Skills Orchestration: Teaching Agentic AI Architecture Through Deterministic Execution Frameworks* (2026) — DOI: `10.48009/3_iis_2026_102` — https://doi.org/10.48009/3_iis_2026_102
- **Yayın Yeri:** *Issues in Information Systems* (IACIS hakemli dergisi) | **Doğrulama:** K1 (`ham/q1_mis_career.json`)

### `[D1-18]` U.S. Bureau of Labor Statistics (BLS) — Occupational Outlook Handbook (2025–2035 Projeksiyonları)
- **Yayın Kurumu:** ABD Çalışma İstatistikleri Bürosu (Resmi İstatistik Kurumu)
- **Birincil URL'ler ve Birebir Doğrulanmış Veriler (K1–K3, `ham/web_bls_*.json`):**
  1. **Management Analysts (İş/Yönetim Analistleri):** https://www.bls.gov/ooh/business-and-financial/management-analysts.htm  
     - 2025 İş Sayısı: `1,077,100` | 2025–2035 Büyüme: **`+10% (Much faster than average)`** | 2025 Medyan Ücret: `$101,860/yıl`
  2. **Computer Systems Analysts (Bilgisayar Sistem Analistleri):** https://www.bls.gov/ooh/computer-and-information-technology/computer-systems-analysts.htm  
     - 2025 İş Sayısı: `544,400` | 2025–2035 Büyüme: **`+8% (Much faster than average)`** | 2025 Medyan Ücret: `$105,850/yıl`
  3. **Data Scientists (Veri Bilimcileri):** https://www.bls.gov/ooh/math/data-scientists.htm  
     - 2025 İş Sayısı: `275,600` | 2025–2035 Büyüme: **`+35% (Much faster than average)`** (`+95,400` net artış) | 2025 Medyan Ücret: `$120,230/yıl`

### `[D1-19]` Annapureddy, R., Fornaroli, A., & Gatica-Perez, D. (2025)
- **Başlık:** Generative AI Literacy: Twelve Defining Competencies
- **Yayın Yeri:** *Digital Government: Research and Practice* (ACM)
- **DOI / URL:** `10.1145/3685680` — https://doi.org/10.1145/3685680
- **Atıf (OpenAlex):** 530 | **Doğrulama:** K1–K2 (`ham/q5_competency_profiles.json`)
- **Özet Kanıt:** Üretken YZ okuryazarlığını temel YZ bilgisinden prompt mühendisliğine, programlama okuryazarlığından etik/hukuki değerlendirmeye uzanan **12 tanımlayıcı yetkinlik** olarak modeller.

### `[D1-20]` Bluemelhuber, B., & Langer, B. (2026)
- **Başlık:** Generative AI Competencies in Demand: A Job Market Analysis of Knowledge, Skills, and Abilities
- **Yayın Yeri:** *Hawaii International Conference on System Sciences (HICSS)*
- **DOI / URL:** `10.24251/hicss.2026.025` — https://doi.org/10.24251/hicss.2026.025
- **Atıf (OpenAlex):** 5 | **Doğrulama:** K1–K2 (`ham/q5_competency_profiles.json`)
- **Özet Kanıt:** 22.352 GenAI iş ilanını (Stepstone) analiz ederek yeni rollerde talep edilen bilgi, beceri ve yetenek (KSA) bileşimlerini haritalar.

### `[D1-21]` Ucucu, A., Gok, B., & Gokcen, H. (2025)
- **Başlık:** Standardizing Competencies in Management Information Systems
- **Yayın Yeri:** *The Eurasia Proceedings of Science Technology Engineering and Mathematics (EPSTEM)*
- **DOI / URL:** `10.55549/epstem.1805189` — https://doi.org/10.55549/epstem.1805189
- **Atıf (OpenAlex):** 1 | **Doğrulama:** K1–K2 (`ham/q5_competency_profiles.json`)
- **Özet Kanıt:** YBS (MIS) disiplininin çok disiplinli doğasının geniş istihdam alanı sağlarken çekirdek mezun yetkinliklerinin tanımlanması ve standartlaştırılmasında belirsizlik yarattığını inceler.

### `[D1-22]` Chen, L. (2022)
- **Başlık:** Current and Future Artificial Intelligence (AI) Curriculum in Business School: A Text Mining Analysis
- **Yayın Yeri:** *Journal of Information Systems Education (JISE)*
- **DOI / URL:** `10.62273/afmz5171` — https://doi.org/10.62273/afmz5171
- **Atıf (OpenAlex):** 52 | **Doğrulama:** K1–K2 (`ham/q5_competency_profiles.json`)
- **Özet Kanıt:** IS2020 ve MSIS2016 küresel YBS yetkinlik modellerine dayalı olarak işletme okulları için teknik YZ müfredatı ve yetkinlik modeli geliştirir.

### `[D1-23]` Khukhunaishvili, N., & Zhghenti, T. (2026)
- **Başlık:** Mapping the Skill Architecture of Generative AI Occupations: Evidence from Global Job Postings
- **Yayın Yeri:** *Humanities and Social Sciences Quarterly*
- **DOI / URL:** `10.7862/rz.2026.hss.03` — https://doi.org/10.7862/rz.2026.hss.03
- **Atıf (OpenAlex):** 2 | **Doğrulama:** K1–K2 (`ham/q5_competency_profiles.json`)
- **Özet Kanıt:** 703 küresel iş ilanıyla GenAI'nın ara sıra kullanılan bir araçtan çıkıp mesleklerin çekirdek beceri mimarisine dönüşümünü inceler.

### `[D1-24]` Leidig, P. M., & Salmela, H. — ACM / AIS Joint Task Force (2020)
- **Başlık:** IS2020: A Competency Model for Undergraduate Programs in Information Systems
- **Yayın Yeri:** *ACM / AIS*
- **DOI / URL:** `10.1145/3460863` — https://doi.org/10.1145/3460863
- **Doğrulama:** K1 (MiR&D `tez/kaynakca/notebooklm-tur3.md` A2 standart kaydı)
- **Özet Kanıt:** YBS lisans eğitimini ders listesinden çıkarıp bilgi, beceri ve yatkınlık (*knowledge, skills, dispositions*) temelli T-tipi yetkinlik modeline taşır.

---

## D2 — Yöntemi Açık Kurumsal ve Uluslararası Kuruluş Raporları

### `[D2-01]` World Economic Forum (WEF) — *The Future of Jobs Report 2025* (Ocak 2025)
- **Birincil URL:** https://www.weforum.org/publications/the-future-of-jobs-report-2025/digest/
- **Doğrulama:** K1–K3 (`ham/web_wef_2025.json`)
- **Birebir Alıntılar / Veriler:**
  - *"Extrapolating from the predictions shared by Future of Jobs Survey respondents, on current trends over the 2025 to 2030 period job creation and destruction due to structural labour-market transformation will amount to 22% of today's total jobs."* (170 milyon yeni iş, 92 milyon yerinden edilen iş, net +78 milyon).
  - *"Advancements in technologies, particularly AI and information processing (86%); robotics and automation (58%)... are also expected to be transformative."*
  - *"On average, workers can expect that two-fifths (39%) of their existing skill sets will be transformed or become outdated over the 2025-2030 period."*
  - *"Analytical thinking remains the most sought-after core skill among employers, with seven out of 10 companies considering it as essential in 2025."*
  - *"AI and big data top the list of fastest-growing skills, followed closely by networks and cybersecurity as well as technology literacy."*
  - *"if the world's workforce was made up of 100 people, 59 would need training by 2030... Skill gaps are categorically considered the biggest barrier to business transformation... with 63% of employers identifying them as a major barrier... 85% of employers surveyed plan to prioritize upskilling."*

### `[D2-02]` International Labour Organization (ILO) — Working Paper 140 (2025)
- **Yazarlar:** Gmyrek, P., Berg, J., Kamiński, K., Konopczyński, F., Ładna, A., Nafradi, B., Rosłaniec, K., & Troszyński, M.
- **Başlık:** *Generative AI and Jobs: A Refined Global Index of Occupational Exposure*
- **DOI / Birincil URL:** `10.54394/HETP0387` — https://www.ilo.org/publications/generative-ai-and-jobs-refined-global-index-occupational-exposure
- **Doğrulama:** K1–K3 (`ham/web_ilo_wp140.json`)
- **Birebir Alıntı:** *"Globally, one in four workers are in an occupation with some GenAI exposure. 3.3% of global employment falls into the highest exposure category... Clerical occupations continue to have the highest exposure levels. Additionally, some strongly digitized occupations have increased exposure, highlighting the expanding abilities of GenAI regarding specialized tasks in professional and technical roles... As most occupations consist of tasks that require human input, transformation of jobs is the most likely impact of GenAI."* (Yüksek gelirli ülkelerde maruziyet oranı `%34`, düşük gelirli ülkelerde `%11`).

### `[D2-03]` Stack Overflow — *2025 Developer Survey: AI Section* (2025)
- **Birincil URL:** https://survey.stackoverflow.co/2025/ai
- **Doğrulama:** K1–K3 (`ham/web_so_2025_ai.json`)
- **Birebir Alıntılar / Veriler:**
  - *"84% of respondents are using or planning to use AI tools in their development process, an increase over last year (76%). This year we can see 51% of professional developers use AI tools daily."*
  - *"Conversely to usage, positive sentiment for AI tools has decreased in 2025: 70%+ in 2023 and 2024 to just 60% this year."*
  - *"More developers actively distrust the accuracy of AI tools (46%) than trust it (33%), and only a fraction (3%) report 'highly trusting' the output. Experienced developers are the most cautious, with the lowest 'highly trust' rate (2.6%) and the highest 'highly distrust' rate (20%), indicating a widespread need for human verification for those in roles with accountability."*

### `[D2-04]` OECD — *AI Surveys of Employers and Workers / Employment Outlook* (2025–2026)
- **Birincil Portal:** https://www.oecd.org/en/topics/sub-issues/ai-and-the-labour-market.html
- **Doğrulama:** K1–K2 (web araması üzerinden özet doğrulandı; birebir tam metin K3 kontrolü henüz yapılmadı — metinde sınırlılık notuyla kullanılır).
- **Özet Kanıt:** İşveren anketlerinde YZ kaynaklı kitlesel işten çıkarma henüz sınırlı görünmekle birlikte, büyük ve dijitalleşmiş kurumlarda **giriş seviyesi (junior) işe alımlarda daralma** ve mevcut çalışanların görev dönüşümü öne çıkmaktadır.

### `[D2-05]` GitHub — *Octoverse 2025–2026 Reports*
- **Birincil Portal:** https://github.blog/news-insights/octoverse/
- **Doğrulama:** K1–K2 (web araması üzerinden özet doğrulandı; birebir K3 tam metin doğrulaması önerilir).
- **Özet Kanıt:** Yazılım geliştirici kimliğinin satır satır kod üreten rolden, YZ ajanlarının ürettiği çıktıları **inceleyen, test eden, doğrulayan ve orkestre eden** ("creative director of code") role kaydığı vurgulanmaktadır.

### `[D2-06]` Pew Research Center — *U.S. Workers Are More Worried Than Hopeful About Future AI Use in the Workplace* (25 Şubat 2025)
- **Birincil URL:** https://www.pewresearch.org/social-trends/2025/02/25/u-s-workers-are-more-worried-than-hopeful-about-future-ai-use-in-the-workplace/
- **Örneklem & Yöntem:** `n = 5.273` tam/yarı zamanlı çalışan ABD yetişkini (American Trends Panel, ulusal rastgele örneklem).
- **Doğrulama:** K1–K3 (`ham/web_pew_2025.json`)
- **Birebir Alıntılar / Veriler:**
  - *"About half of workers (52%) say they're worried about the future impact of AI use in the workplace, and 32% think it will lead to fewer job opportunities for them in the long run..."*
  - *"36% of workers also say they feel hopeful... a similar share (33%) say they feel overwhelmed."*
  - *"Only 6% of workers say workplace AI use will lead to more job opportunities for them in the long run."*
  - *"Across industries, workers in information and technology and those working in banking, finance, accounting, real estate or insurance are among the most likely to say that the use of AI will lead to more job opportunities for them in the long run."*

### `[D2-07]` PwC — *Global Workforce Hopes and Fears Survey 2026* (2026)
- **Birincil URL:** https://www.pwc.com/gx/en/issues/workforce/hopes-and-fears.html
- **Örneklem & Yöntem:** Küresel ölçekte **yaklaşık 50.000 çalışan**.
- **Doğrulama:** K1–K3 (`ham/web_pwc_hopes_fears.json`)
- **Birebir Alıntılar / Veriler:**
  - *"Nearly two in three workers (64%) report using AI at work in the past 12 months—a ten-point increase year-on-year. The proportion of the workforce using GenAI daily has increased from 14% to 22% in the same timeframe."*
  - *"'Front-runners' (14% of the workforce) bring strong AI advantage and high-demand capabilities. The 'engine room' (56% of the total) bring dependable delivery, but this majority group feel increasingly squeezed."*
  - *"Among the front-runner cohort, more than half use GenAI daily (51%), compared to just 11% of the core workforce... 85% [of front-runners] feel very confident about their job security."*
  - *"Almost all workers (88%) say they have applied new skills in their job over the past year... Yet workers rate their access to learning and development resources (51%, down from 59% last year) and their understanding of the future skills required (49%) lower."*
  - *"Higher adoption doesn't mean blind trust, though. The more workers understand AI, the more discerning they become about where and how to use it."*

---

## D3 — Ön Baskılar (Preprints / Working Papers)

### `[D3-01]` Brynjolfsson, E., Chandar, B., & Chen, R. (İlk sürüm Ağustos 2025; Güncelleme: 12 Ağustos 2026) — *[Ön Baskı / Stanford DEL]*
- **Başlık:** *Canaries in the Coal Mine? Six Facts about the Recent Employment Effects of Artificial Intelligence*
- **Birincil URL:** https://digitaleconomy.stanford.edu/publications/canaries-in-the-coal-mine/
- **Doğrulama:** K1–K3 (`ham/web_stanford_canaries.json`)
- **Birebir Alıntı:** *"Using a sample of high-frequency administrative payroll data from ADP covering millions of U.S. workers through June 2026, we document six facts about the labor market following the widespread adoption of generative AI. 1. We find no evidence of widespread, economy-wide job displacement. 2. However, employment of young workers (ages 22–25) in AI-exposed occupations now stands 19% below where it would be had it kept pace with that of their less-exposed peers; experienced workers show no comparable gap. 3. This divergence has widened steadily since we first documented it in August 2025. 4. It operates primarily through reduced hiring of young workers rather than increased separations. 5. Declines are concentrated in occupations where AI usage primarily substitutes for human tasks; where usage primarily complements workers, employment is flat or rising, especially for experienced workers."*

### `[D3-02]` Zahedi, Z. (2026) — *[Ön Baskı / SSRN]*
- **Başlık:** *Removing the Ladder from the Bottom Rung: Agentic AI, the Erosion of Apprenticeship, and the Crisis of Building Professional Judgement*
- **DOI / URL:** `10.2139/ssrn.7682720` — https://doi.org/10.2139/ssrn.7682720
- **Doğrulama:** K1 (`ham/q2_entry_level_ai.json`)
- **Özet Kanıt:** Ajan tabanlı YZ'nin giriş seviyesi görevleri üstlenmesinin geleneksel "çıraklık merdivenini" (*apprenticeship ladder*) nasıl aşındırdığını ve genç profesyonellerin mesleki yargı (*professional judgement*) geliştirme krizini kavramsallaştırır.

### `[D3-03]` Gupta, R., & Kumar, S. (2026) — *[Ön Baskı / SSRN & arXiv]*
- **Başlık:** *Agentic AI and Occupational Displacement: A Multi-Regional Task Exposure Analysis of Emerging Labor Market Disruption*
- **DOI / arXiv:** `10.2139/ssrn.6691159` / `arXiv:2604.00186` — https://doi.org/10.2139/ssrn.6691159
- **Atıf (OpenAlex):** 13 | **Doğrulama:** K1–K2 (`ham/q2_entry_level_ai.json`)
- **Özet Kanıt:** Ajan tabanlı YZ'nin görev bazlı maruziyetini çok bölgeli olarak analiz eder; rutin çok adımlı iş akışlarındaki yer değiştirme risklerini haritalar.

### `[D3-04]` Liu, Z., Wang, T., Wang, X. V., & Wang, L. (2026) — *[Ön Baskı / arXiv]*
- **Başlık:** *Agentic ERP: Multi-Agent Large Language Model Architecture for Autonomous Enterprise Resource Planning*
- **DOI / arXiv:** `10.48550/arxiv.2607.17331` — https://arxiv.org/abs/2607.17331
- **Atıf (OpenAlex):** 9 | **Doğrulama:** K1–K3 (`ham/q3_roles_pm_bi_erp.json`)
- **Birebir Alıntı (Özet):** *"Enterprise Resource Planning (ERP) systems record transactions reliably but still delegate almost all operational decision-making to human specialists, because classical rule-based automation cannot reason about exceptions and monolithic AI assistants degrade when asked to coordinate across functional boundaries."*

### `[D3-05]` Bick, A., Blandin, A., & Deming, D. (2024) — *[Ön Baskı / NBER Working Paper]*
- **Başlık:** *The Rapid Adoption of Generative AI*
- **DOI / URL:** `10.3386/w32966` — https://doi.org/10.3386/w32966
- **Atıf (OpenAlex):** 475 | **Doğrulama:** K1–K3 (`ham/q4_landmark_labor.json`)
- **Özet Kanıt:** ABD çalışma çağındaki nüfusta üretken YZ'nin tarihsel olarak PC ve internetten daha hızlı benimsenme eğrisini (~%40 kullanım, 2024 sonu itibarıyla) belgeler.

### `[D3-06]` Zhao, D., Ai, L., Khadpe, P., et al. (2026) — *[Ön Baskı / arXiv]*
- **Başlık:** *AI Exposure and the Changing Responsibilities in Job Postings*
- **arXiv / URL:** `arXiv:2611.09870` — http://arxiv.org/abs/2611.09870v1
- **Doğrulama:** K1 (`ham/q1_mis_career.json`, `ham/q2_entry_level_ai.json`)
- **Özet Kanıt:** İş ilanlarındaki görev ve sorumluluk tanımlarının YZ maruziyetine paralel olarak nasıl değiştiğini inceler.

### `[D3-07]` Eloundou, T., Manning, S., Mishkin, P., & Rock, D. (2023) — *[Ön Baskı / arXiv]*
- **Başlık:** *GPTs are GPTs: An Early Look at the Labor Market Impact Potential of Large Language Models*
- **arXiv / URL:** `arXiv:2303.10130` — http://arxiv.org/abs/2303.10130v5
- **Doğrulama:** K1 (`ham/q4_landmark_labor.json`)
- **Özet Kanıt:** Büyük dil modellerinin genel amaçlı teknoloji (GPT) olarak mesleklerin görev yapısına etkisini ölçen öncü maruziyet çerçevesidir.

---

## D4 — Gri Literatür (Sektör Konuşmaları, Uygulayıcı Transkriptleri ve Açık Kaynak Ekosistemi)

### `[D4-01]` Sivasubramanian, S. (TED Konuşması — AWS AI/Data Lideri)
- **Başlık:** *Everything You Need to Know About AI Agents*
- **Kanal / URL:** TED — https://www.youtube.com/watch?v=Kx6txsLiUT4
- **Doğrulama:** K1–K3 (`agent-reach youtube subtitle` → `ham/yt_sub_ted_agents.json`)
- **Birebir Alıntı:** *"Without trust, none of these capabilities of agents are going to really matter. ... The reality is that we are still in very early days of agentic AI. We know agents are imperfect, and they will make mistakes. ... The systems, tools and the environments that these AI agents are using have well-understood specifications on how they work and what they should be doing, so they can actually be mathematically proved..."*

### `[D4-02]` Srinivasan, A. (2026 — Eski Google, Microsoft, IBM Veri Bilimcisi / AI PM)
- **Başlık:** *How to Become an AI Product Manager in 2026 | Ex-Google, Microsoft*
- **Kanal / URL:** YouTube (235K+ izlenme) — https://www.youtube.com/watch?v=JKaA6HcxyXU
- **Doğrulama:** K1–K3 (`agent-reach youtube subtitle` → `ham/yt_sub_aipm_2026.json`)
- **Birebir Alıntı:** *"AI features behave probabilistically. The output is not always the same. That changes how you think about user experiences, edge cases, and what done even means. ... Most people who want to become AI PMs are going about it completely backwards. They're collecting certificates, taking courses after courses, and building zero real-world experience."*

### `[D4-03]` Fu, R. (TEDxCSTU Konuşması — Akademisyen & Yazılım Mühendisi)
- **Başlık:** *Learning Software Engineering During the Era of AI*
- **Kanal / URL:** TEDx Talks (1.1M+ izlenme) — https://www.youtube.com/watch?v=w4rG5GY9IlA
- **Doğrulama:** K1–K3 (`agent-reach youtube subtitle` → `ham/yt_sub_tedx_se.json`)
- **Birebir Alıntı:** *"nowadays anybody can prototype a demo or create a simple application of features. But software engineers think of the bigger picture. We are actually using AI to build a production-ready software that's scalable and reliable with long-term maintainability."*

### `[D4-04]` GitHub Açık Kaynak Kurumsal Ajan Ekosistemi Sinyali (Aralık 2026 Anlık Görüntüsü)
- **Erişim Aracı:** `agent-reach github search` (`ham/gh_search_1.json`)
- **Doğrulanan Repolar (K1–K3):**
  - `ToolJet/ToolJet` (https://github.com/ToolJet/ToolJet — 41.400 yıldız, son güncelleme 2026-12-19): Kurumsal iç araçlar, panolar, iş akışları ve MCP üzerinden YZ ajanları üreten platform.
  - `dataelement/bisheng` (https://github.com/dataelement/bisheng — 12.656 yıldız, son güncelleme 2026-12-18): Kurumsal ajan platformu — RAG, değerlendirme (*evaluation*), gözlemlenebilirlik (*observability*), erişim kontrolü (*access control*) ve kurumsal yönetim katmanlarını birleştiriyor.
  - `kyegomez/swarms` (https://github.com/kyegomez/swarms — 7.471 yıldız, son güncelleme 2026-12-20): Çoklu ajan orkestrasyon çerçevesi.

### `[D4-05]` Açık İş ve Veri API'leri Envanteri (`public-api-lookup`)
- **Erişim Aracı:** `search_apis.py` (`ham/public_apis.txt`, 2.861 API / 52 kategori tarandı)
- **Öne Çıkan Kimlik Doğrulamasız (`--auth none`) İş İlanı / Açık Veri API'leri:**
  - `AI Dev Jobs` (`https://aidevboard.com/openapi.yaml`) — REST, RSS ve MCP uç noktalarıyla YZ/ML iş ilanları.
  - `Artificial Intelligence Jobs` (`https://artificialintelligencejobs.co/developers`) — 260+ şirketin kendi kariyer sayfasından kıdem ve ücret filtreli canlı ilanlar.
  - `Arbeitnow` (`https://documenter.getpostman.com/view/18545278/UVJbJdKh`) — Avrupa/Uzaktan iş ilanları API'si.

### `[D4-06]` Hacker News Topluluk Tartışmaları (2025–2026) — Uygulayıcı, Kıdemli Mühendis ve Girişimci Sesleri
- **Erişim Aracı:** Kamuya açık Hacker News Algolia API (`--auth none`, `ham/hn_item_*.json`, `ham/hn_comments_pm_da.json`)
- **Doğrulama:** K1–K3 (her yorumun yazar rumuzu, tarihi ve birincil `news.ycombinator.com/item?id=...` adresi birebir doğrulandı)
- **İncelenen Ana Başlıklar ve Birebir Alıntılar:**
  1. **Başlık:** *What if remote working, not AI, is to blame for weak junior hiring?* (2026-05-29, 372 yorum) — https://news.ycombinator.com/item?id=48326721
     - `exabrial` (2026-05-31, https://news.ycombinator.com/item?id=48349324): *"Saying 'we don't need as many staff because AI' is an oft-repeated trope because it sounds like a reasonable excuse to fire people."*
     - `uxhacker` (2026-05-31, https://news.ycombinator.com/item?id=48349317): *"When you work in an office there is a some knowledge transfer happening having lunch with the guy in accounts or the women in the sales team. This non structured learning is missed in remote work."*
  2. **Başlık:** *AI Won't Kill Junior Devs – But Your Hiring Strategy Might* (2025-05-18, 74 yorum) — https://news.ycombinator.com/item?id=44023663
     - `comrade1234` (2025-05-18, https://news.ycombinator.com/item?id=44024594): *"Hiring a junior dev is a luxury for big companies that can afford to tie up senior devs tandem coding with a junior for months... It's two years of negative $ output for the $ you put in and after those two years the junior dev leaves anyway for a more senior position."*
     - `bigfatkitten` (2025-05-18, https://news.ycombinator.com/item?id=44024454): *"The legal industry has already figured out that LLMs can draft routine documents (and make massive mistakes) as well as a graduate lawyer, but that's not the point. That industry has properly recognised that this is where people learn the skills to do more complex, higher value work."*
     - `mattbrewsbytes` (2025-05-18, https://news.ycombinator.com/item?id=44024612): *"juniors can leverage AI to become seniors much faster than people without AI... Just using AI to pump out code without knowing the details of how it works will not end up going well for the long haul."*
     - `codr7` (2025-05-18, https://news.ycombinator.com/item?id=44024796): *"Not only does your fancy AI junior randomly spew bullshit back at you; that happens with humans as well; but it keeps doing it, never learning anything."*
  3. **Başlık:** *Gumroad CEO is no longer hiring junior/mid-level software engineers due to AI* (2025-02-06, 64 yorum) — https://news.ycombinator.com/item?id=42962345
     - `jonathanrmumm` (2025-02-06, https://news.ycombinator.com/item?id=42962622): *"There has never been a more fertile environment for motivated learners to do more with less, and yet we still have a bias as an industry to seek the more experienced hand versus the energetic one."*
  4. **Başlık:** *Ask HN: What Are You Working On? (Nov 2025)* — `deepdarkforest` (2025-11-09, https://news.ycombinator.com/item?id=45869958): *"I'm working on Flavia, an ultra-low latency voice AI data analyst that can join your meetings... you just talk and ask questions... you can get back charts/tables/analysis in under 1 second."*

### `[D4-07]` Türkiye YBS Öğrenci, Mezun ve YouTube Ekosistemi Nabzı (2025–2026)
- **Erişim Araçları:** `agent-reach youtube search` (`ham/yt_people_tr.json`) + kamuya açık web/forum derlemesi
- **Doğrulanan Türkçe YouTube Kanalları/Videoları (K1, meta veri doğrulandı; altyazı YouTube hız sınırı nedeniyle indirilmedi):**
  - Dr. AKADAL — *Yapay Zeka YBS Mezununun İşini Elinden Alır mı? İşsiz Bırakır mı? #ybs* (https://www.youtube.com/watch?v=BwPge-JSGfI)
  - BilgisayarKavramlari — *Yönetim Bilişim Sistemleri'nde Kariyer Yolculuğu: YBS Okuyorum/Mezun Oldum, Peki Ya Sonra Ne Olacak?* (https://www.youtube.com/watch?v=NQp-716IbzE)
  - Yunus Efe — *ybs soru-cevap | işsiz kalmak, hangi şehir??* (https://www.youtube.com/watch?v=atIZNvMP0cQ, 27K+ izlenme)
- **Not:** Forum özetlerinde (DonanımHaber, Ekşi/Reddit yansımaları, kariyer blogları) öne çıkan temalar K2 düzeyinde ikincil topluluk nabzı olarak raporlanmıştır.

### `[D4-08]` Yetkinlik Şekilleri Sektör Çerçeveleri (`I → T → π/M → A-Tipi`, 2025–2026)
- **Kapsam:** İnsan kaynakları ve yetenek yönetimi pratisyen literatürü (i4cp, CFA Institute, PeerGrowth, CertiProf 2025–2026 web derlemesi — D4 gri literatür).
- **Özet Kanıt:** Tekil dikey uzmanlığın (`I-tipi`) YZ ile metalaşması sonucu çoklu dikey (`π` ve `M-tipi`) ile alan uzmanlığı + YZ akıcılığı + orkestrasyon köprüsünü birleştiren `A-tipi` (*A-shaped*) yetkinlik çerçevesine geçiş tartışılmaktadır.

---

## D5 — Dışlanan / Kaynak Sayılmayan Unsurlar

- Arama motoru özet katmanlarında görülen ancak birincil sayfasında birebir doğrulanamayan ikincil bloglar, haber siteleri ve YZ özetleri kaynakçaya dahil edilmemiştir.
- `search_papers.py` çıktılarında başlık/konu dışı kalan veya doğrulanamayan künyeler elenmiştir; yalnızca DOI/arXiv/birincil URL'si doğrulanan kaynaklar listelenmiştir.
- `rapor.md` ve `konusma-akisi.md` içinde doğrudan kaynağa dayanmayan pedagojik sentez ve yorumlar açıkça **`[Yorum]`** etiketiyle işaretlenmiştir.
