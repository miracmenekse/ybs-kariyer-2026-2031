# MiR&D NotebookLM İş Akışı, Kaynak Paketi ve Sesli Özet Rehberi

> **Amaç:** YBS (MIS) Son Sınıf Kariyer Konuşması (2026–2031) araştırmasını MiR&D protokolüne (`tez/kaynakca/notebooklm-tur2.md` ve `notebooklm-tur3.md` desenine) birebir uygun şekilde **NotebookLM**'ye aktarmak, defterle kanıta dayalı konuşmak ve Türkçe **Sesli Özet (Audio Overview)** üretmek.
>
> **Kritik MiR&D Kuralı (D5):** NotebookLM'nin sohbet yanıtları ve Sesli Özeti **çalışma aracıdır (D5)**; tek başına kaynak değildir. Sesli özette veya sohbette duyulan her sayı/iddia mutlaka `kaynakca.md` içindeki doğrulanmış DOI/URL ile eşleştirilerek kullanılır.

---

## Adım 1: NotebookLM Defterini Kur ve Doğrulanmış Kaynak Paketini Yükle

Yayıncı siteleri (Elsevier, ACM, Taylor & Francis, SSRN) NotebookLM'nin web içe aktarımını bot korumasıyla engellediği için (`notebooklm-tur2.md` ve `notebooklm-tur3.md`'de yaşandığı gibi), tüm doğrulanmış ham veriler **doğrudan yüklenebilir 4 temiz Markdown belgesi** haline getirilmiştir.

Yeni bir NotebookLM defteri aç (önerilen ad: **`YBS Kariyer 2026–2031 (MiR&D)`**) ve şu 5 dosyayı yerel kaynak olarak yükle:

| Sıra | Dosya | İçerik | Katman |
|---|---|---|---|
| 1 | `arastirma/ybs-kariyer-5yil/detayli-rapor.md` | Kapsamlı ana araştırma raporu (sentez + tablolar + yetkinlik haritası) | Sentez |
| 2 | `arastirma/ybs-kariyer-5yil/notebooklm/01-D1-D3-akademik-kaynaklar.md` | 24 doğrulanmış akademik makalenin DOI + birebir OpenAlex/arXiv özeti | D1 & D3 |
| 3 | `arastirma/ybs-kariyer-5yil/notebooklm/02-D1-D2-resmi-makro-veriler.md` | Stanford DEL (Ağu 2026), WEF 2025, ILO WP140, Stack Overflow 2025, BLS 2025–2035 birincil metinleri | D1, D2, D3 |
| 4 | `arastirma/ybs-kariyer-5yil/notebooklm/03-D4-insanlar-ne-diyor-saha-sesleri.md` | Hacker News 2025–2026 (30 birebir yorum + URL) + TED/TEDx/AI PM YouTube transkriptleri | D4 |
| 5 | `arastirma/ybs-kariyer-5yil/konusma-akisi.md` | 35–40 dakikalık sahne konuşması akışı ve 5 etkileşim sorusu | Sunum |

*(İsteğe bağlı olarak birincil web URL'leri de eklenebilir: `https://digitaleconomy.stanford.edu/publications/canaries-in-the-coal-mine/`, `https://www.weforum.org/publications/the-future-of-jobs-report-2025/digest/`, `https://survey.stackoverflow.co/2025/ai`.)*

---

## Adım 2: NotebookLM Sesli Özet (Audio Overview) Özel İstemi

NotebookLM'de **Studio → Sesli Özet (Audio Overview) → Özelleştir** bölümüne gir, dili **Türkçe** seç, **5 kaynağın tamamını** işaretle ve aşağıdaki istemi birebir yapıştır:

```text
Bu sesli özeti, Yönetim Bilişim Sistemleri (YBS / MIS) son sınıf öğrencilerine 35-40 dakikalık bir kariyer konuşması hazırlayan bir akademisyen/konuşmacı için derinleştirici çalışma özeti olarak hazırla. Dil: akıcı, doğal, abartısız ve kanıta dayalı Türkçe. Süre hedefi: 18-22 dakika.

Akış sırası:
1. Açılış — Çelişkili Görünen İki Gerçek: Stanford Digital Economy Lab (Ağustos 2026 güncellemesi, ön baskı) "Canaries in the Coal Mine" bulgusu (22-25 yaş genç istihdamında %19 gerileme, işten çıkarma değil işe alım daralması) ile ABD BLS 2025-2035 büyüme projeksiyonlarını (Veri Bilimi +%35, Yönetim Analisti +%10, Sistem Analisti +%8) karşılaştır.
2. Tırtıklı Teknoloji Sınırı ve Güven Paradoksu: Dell'Acqua vd. (2026) "jagged technology frontier" kavramı ile Stack Overflow 2025 verisini (%84 kullanım ama %46 güvensizlik, kıdemlilerde %2,6 yüksek güven) ve Swami Sivasubramanian'ın TED konuşmasındaki "güven olmadan ajanların anlamı yok" vurgusunu bağla.
3. Beş Klasik YBS Rolünün Dönüşümü: İş Analisti, Product Owner/PM (Ulloa vd. 2026 "hesap verebilirlik devredilemez"), Veri/BI Analisti, ERP/Dijital Dönüşüm Danışmanı (Sarferaz 2025; Liu vd. 2026) ve Yazılım/Sistem Analisti (Raymond Fu: demo vs production-ready) rollerinde ne daralıyor, ne evriliyor, ne doğuyor — her biri için tek somut örnek ver.
4. İnsanlar Ne Diyor? (Sahadan Gerçek Sesler — D4): Bu bölüme özel ağırlık ver! Hacker News tartışmalarındaki karşıt sesleri canlı biçimde karşılaştır: (a) "Junior almak 2 yıllık maliyetli lüks" diyen işe alım gerçekçiliği, (b) "YZ işten çıkarmaya bahane ediliyor" ve "YZ aynı hatayı tekrarlar, öğrenmez" diyen kıdemli şüpheciliği, (c) uzaktan çalışmanın yeni mezunların iş birimleriyle gayriresmî öğrenmesini baltalaması, (d) "motive ve temeli bilen genç için tarihin en verimli dönemi" diyen umut sesi ve (e) Türkiye YBS öğrencilerinin "junior enflasyonu / kendini geliştir yorgunluğu / hibrit avantaj" tartışması.
5. Öngörülebilirlik Matrisi: 2026-2031 arasında yüksek güvenle bildiklerimiz (WEF %39 beceri değişimi, ILO görev dönüşümü) ile spekülatif/belirsiz olanları net ayır.
6. Son Sınıf Öğrencisine Somut Eylem Planı: Aishwarya Srinivasan'ın "sertifika koleksiyonculuğu tuzağı" uyarısı, Mayer vd. (2025) "job crafting" (iş şekillendirme) kavramı, mezuniyete kadar 0-6 ay ve ilk 2 iş yılı için teknik + sosyoteknik adımlar.
7. Kapanış: Her bölümde geçen temel istatistik ve yazar/yıl adlarını hatırlatan kısa bir "Sahnede Unutma — 5 Çarpıcı Rakam ve 3 Güçlü Alıntı" özetiyle bitir.

Önemli kural: D3 ön baskıları "ön baskı", D4 topluluk yorumlarını "saha/topluluk sesi" olarak açıkça belirt; hiçbir kaynağı olduğundan daha kesin sunma.
```

---

## Adım 2B: NotebookLM Sunum (Slide Deck) Özel İstemi (8 Kaynakla)

NotebookLM'de **Studio → Sunum (Slide Deck) → Özelleştir** kısmına gir, dili **Türkçe** seç, **8 kaynağın tamamını** (`05-D2-anketler-ve-calisan-ogrenci-algisi.txt` dahil) işaretle ve şu istemi yapıştır:

```text
Yönetim Bilişim Sistemleri (YBS / MIS) son sınıf öğrencilerine verilecek 35-40 dakikalık kariyer konuşması için 16-18 slaytlık, modern, sade, görsel-veri odaklı ve kanıta dayalı bir Türkçe sunum hazırla. Her slaytta en fazla 3-4 kısa madde, büyük vurgulu rakamlar ve alt köşede kaynak etiketi (yazar/kurum + yıl) yer alsın.

Slayt akışı:
1. Kapak: "Yapay Zekâ Çağında YBS Mezunu Olmak (2026–2031): Veri, Saha ve Eylem Planı"
2. İki Aşırı Efsane vs. Gerçek: Felaket tellallığı vs. rahatlık — ikisi de yanlış; görevler dönüşüyor, giriş eşiği yükseliyor.
3. Çelişkili İki Büyük Veri: ABD BLS 2025–2035 büyümesi (Veri Bilimi +%35, Yönetim/İş Analisti +%10, Sistem Analisti +%8) vs. Stanford DEL (Ağu 2026, ön baskı) 22–25 yaş giriş seviyesi istihdamında -%19 darboğaz (işten çıkarma değil, işe alım daralması).
4. Küresel Makro Dönüşüm: WEF 2025 (%86 iş modeli dönüşümü, %39 beceri değişimi, net +78M iş) ve ILO WP140 (küresel %25, yüksek gelirli ülkelerde %34 GenAI maruziyeti; yok oluş değil görev dönüşümü).
5. Büyük Çalışan Anketleri (1/2 — Pew Research 2025, n=5.273): %52 endişeli, %32 daha az fırsat bekliyor, sadece %6 daha fazla fırsat — ama en iyimser iki sektör Bilgi/Teknoloji ve Finans!
6. Büyük Çalışan Anketleri (2/2 — PwC Hopes & Fears 2026, n≈50.000): %64 YZ kullanıyor; %14 "Öncüler" (günlük %51 kullanım, %85 iş güvencesi) vs. %56 "Sıkışan Çoğunluk" (günlük %11 kullanım). %88 yeni beceri uyguladı ama sadece %49 geleceğin becerilerini net biliyor.
7. Tırtıklı Teknoloji Sınırı (Dell'Acqua vd. 2026): İkame edilen görevler daralıyor, tamamlanan (insan yargısı) görevler büyüyor.
8. Kullanım vs. Güven Paradoksu (Stack Overflow 2025 + AWS/TED): %84 kullanım ama %46 güvensizlik; kıdemlilerde yüksek güven sadece %2,6! YBS'nin altın fırsatı: güven, doğrulama ve orkestrasyon.
9. 5 Klasik YBS Rolünün Dönüşüm Tablosu: İş Analisti, Product Owner/PM, Veri/BI Analisti, ERP Danışmanı, Yazılım/Sistem Analisti (Daralan / Evrilen / Yeni Doğan).
10. Derin Bakış — İş Analisti & PM: Olasılıksal ürün yönetimi (Srinivasan 2026) ve ICSE 2026 kuralı: "Hesap verebilirlik insan olmayan aktörlere devredilemez" (Ulloa vd. 2026).
11. Derin Bakış — Veri/BI, ERP ve Sistem: Ajan destekli ERP (Sarferaz 2025; Liu vd. 2026), KOBİ sosyoteknik uyumu (Amanollahnejad vd. 2026) ve "demo vs. üretime hazır sistem" (Raymond Fu TEDx).
12. İnsanlar Ne Diyor? (1/2 — Hacker News 2025–2026 Saha Sesleri): İşe alımcı gerçekçiliği ("junior yetiştirmek 2 yıllık lüks"), kıdemli şüpheciliği ("YZ işten çıkarmaya bahane" / "YZ aynı hatayı tekrarlar, öğrenmez").
13. İnsanlar Ne Diyor? (2/2 — Uzaktan Çalışma Kör Noktası, Umut ve Türkiye YBS Nabzı): Ofiste iş birimleriyle gayriresmî öğrenme; motive genç için tarihin en verimli dönemi; Türkiye'de "junior enflasyonu", "kendini geliştir yorgunluğu" ve YBS'nin hibrit avantajı.
14. 2026–2031 Öngörülebilirlik Matrisi: Yüksek güvenle bildiklerimiz vs. belirsiz/spekülatif alanlar.
15. Tuzak & Mezuniyete Kadar (0–6 Ay) Eylem Planı: Sertifika koleksiyonculuğu tuzağı yerine SQL/Python okuryazarlığı, olasılıksal sistem/RAG/MCP, doğrulama/evals ve 2 çalışan portföy projesi.
16. İlk 2 İş Yılı (0–24 Ay) & Kapanış: Aktif iş şekillendirme (Mayer vd. 2025 job crafting), demo'dan üretime geçiş ve 5 çarpıcı rakam + kapanış mesajı.

Not: Ön baskıları (Stanford DEL, Liu vd., Zahedi) "ön baskı", topluluk yorumlarını "saha sesi (D4)" olarak işaretle; metinleri kalabalık tutma, sahneye uygun vurucu tasarım kullan.
```

---

## Adım 2C: 2. Sesli Özet Özel İstemi — "Büyük Anketler ve İnsanlar Ne Diyor?" (Yeni Eklenen 8. Kaynak İçin)

> **Neden ayrı sesli özet?** İlk sesli özet üretildiğinde **`05-D2-anketler-ve-calisan-ogrenci-algisi.txt`** (Pew Research 2025 `n=5.273` ve PwC Hopes & Fears 2026 `n≈50.000`) henüz defterde yoktu. Aşağıdaki istem, ilk özeti tekrar etmeden doğrudan **çalışan anketleri + saha insan sesleri** eksenine odaklanır.

NotebookLM'de **yalnızca şu 3 kaynağı** işaretle:
1. `05-D2-anketler-ve-calisan-ogrenci-algisi.txt`
2. `03-D4-insanlar-ne-diyor-saha-sesleri.txt`
3. `02-D1-D2-resmi-makro-veriler.txt`

**Studio → Sesli Özet → Özelleştir** (dil: **Türkçe**) kısmına şu istemi yapıştır:

```text
Bu sesli özeti, ilk sesli özetin devamı (Bölüm 2: "Büyük Anketler ve İnsanlar Ne Diyor?") olarak hazırla. İlk özetteki 5 YBS rolünü tekrar etme; tamamen gerçek insanların ve 55 binden fazla çalışanın anketlerde ve sahada söylediklerine odaklan. Dil: akıcı, samimi, kanıta dayalı Türkçe. Süre hedefi: 10-14 dakika.

Akış sırası:
1. Açılış — Duygu Durumu (Pew Research Center, Şubat 2025, n=5.273 ABD çalışanı): Çalışanların %52'si iş yerinde YZ'den endişeli, %33'ü bunalmış, %32'si daha az iş fırsatı bekliyor; sadece %6'sı daha fazla fırsat bekliyor. Ama kritik sürpriz: "daha fazla iş fırsatı" bekleyenlerin en yüksek olduğu iki sektör Bilgi/Teknoloji ve Finans/Bankacılık! YBS öğrencileri için bu ne anlama geliyor?
2. Büyük İş Gücü Ayrışması (PwC Global Workforce Hopes and Fears 2026, n≈50.000 küresel çalışan): Çalışanların %64'ü YZ kullanıyor, günlük kullanım %14'ten %22'ye fırladı. Ama iş gücü ikiye bölündü: %14 "Öncüler" (günlük %51 kullanım, %85 iş güvencesi güveni, terfi/zam istiyor) vs. %56 "Sıkışan Çoğunluk / Engine Room" (günlük sadece %11 kullanım, yönetime güven %33). Ayrıca %88 yeni beceri uygulamak zorunda kaldı ama sadece %49 gelecekte hangi becerilerin gerektiğini net biliyor!
3. Anketler ile Saha Seslerinin Çarpışması (Stack Overflow 2025 + Hacker News 2025-2026): PwC'nin "kullanım arttıkça kör güven azalıyor" bulgusunu Stack Overflow 2025 verisiyle (%84 kullanım ama kıdemlilerde sadece %2,6 yüksek güven) ve Hacker News uygulayıcı yorumlarıyla bağla: (a) "Junior almak 2 yıllık lüks" diyen işe alımcılar, (b) "YZ işten çıkarmaya bahane" ve "YZ aynı hatayı tekrarlar, öğrenmez" diyen kıdemliler, (c) uzaktan çalışmada ofisteki gayriresmî öğrenmenin kaybolması.
4. Kapanış — YBS Son Sınıf Öğrencisine Mesaj: "Mezun olduğunuzda %14'lük Öncüler grubuna mı, yoksa %56'lık sıkışan çoğunluğa mı düşeceksiniz?" sorusuyla bitir; PwC'nin "sadece araç kullanmak yetmez, işi yeniden tasarlamak (rewire work) gerekir" vurgusunu YBS'nin özüne bağla.

Kural: Anket örneklem büyüklüklerini (Pew 5.273; PwC ~50.000) net söyle; Hacker News yorumlarını "D4 saha/topluluk sesi" olarak belirt.
```

---

## Adım 3: NotebookLM Defteriyle Konuşma (Sorgulama ve Derinleştirme İstemleri)

Sesli özeti dinledikten sonra defterin sohbet ekranında şu soruları sorarak konuşmanı keskinleştirebilirsin:

1. **Çelişki Taraması:** *"Yüklenen kaynaklar arasında 'junior istihdamı daralıyor' diyen kanıtlarla (Stanford DEL, Zahedi 2026, HN) 'talep büyüyor' diyen kanıtlar (BLS, WEF) nerede çelişiyor, nerede aslında aynı madalyonun iki yüzünü anlatıyor?"*
2. **Saha Sesi Derinleştirmesi:** *"03-D4-insanlar-ne-diyor-saha-sesleri.md dosyasındaki Hacker News yorumlarını ve YouTube transkriptlerini tarayıp, bir YBS son sınıf öğrencisinin sahnede duyunca 'tam benim hissettiğim şey!' diyeceği en güçlü 5 birebir alıntıyı Türkçe çevirisi ve kaynak linkiyle çıkar."*
3. **Zor Öğrenci Sorularına Hazırlık:** *"Bir YBS 4. sınıf öğrencisi 'Kodlamayı sevmiyorum, YZ zaten kod yazıyor, ben ne yapacağım?' veya 'Bilgisayar mühendisleriyle nasıl rekabet edeceğim?' diye sorarsa, yalnızca bu defterdeki doğrulanmış kaynaklara dayanarak verebileceğim en dürüst ve somut yanıt ne olur?"*
4. **ERP & İş Analizi Odağı:** *"Sadece ERP Danışmanlığı ve İş Analistliği rollerine odaklan: Sarferaz (2025), Liu vd. (2026) ve Amanollahnejad vd. (2026) üzerinden 2026–2031'de bu iki rolde ilk 1 yıl ne yapmam gerektiğini adım adım özetle."*
5. **Konuşma Akışı Denetimi:** *"konusma-akisi.md içindeki her bölümün iddiasını 01, 02 ve 03 numaralı kaynak paketleriyle karşılaştır; kanıtı zayıf kalan veya abartılı duran bir cümle varsa işaretle."*

---

## Adım 4: İşlem Sonrası MiR&D Kayıt Şablonu

NotebookLM'de defteri oluşturup sesli özeti ürettiğinde, `arastirma/yz-kayit.jsonl` dosyasına şu şablonla bir satır ekleyebilirsin (`mird kayit denetle` ile tam uyumludur):

```json
{"no": 23, "tarih": "2026-12-20", "arac": "Gemini Notebook (NotebookLM)", "model": "NotebookLM (Audio Overview + Chat)", "calistiran": "Miraç Menekşe", "amac": "çalışma aracı: YBS 2026-2031 doğrulanmış kaynak paketlerinin (D1-D4) deftere yüklenmesi, Türkçe sesli özet (Audio Overview) üretimi ve sahne konuşması hazırlığı", "istem": ["arastirma/ybs-kariyer-5yil/notebooklm/04-notebooklm-akis-ve-sesli-ozet-istemi.md"], "cikti": ["arastirma/ybs-kariyer-5yil/notebooklm/sesli-ozet-notlari.md"], "insan_karari": "tamamlandı: sesli özet çalışma aracı (D5) olarak dinlendi; tüm sahne atıfları kaynakca.md'deki DOI/URL'lerden doğrulandı", "asama": "calisma-araci", "not": "Sesli özet kaynak değildir (D5); 5 yerel MiR&D dosyası kullanıldı"}
```
