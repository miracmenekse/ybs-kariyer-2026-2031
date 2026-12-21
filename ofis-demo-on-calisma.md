# ETİYA Ürün Ofisi Demosu — Ön Çalışma ("Eskiden" vs. "Şimdi")

> **Amaç:** NexusOS Agent Ofisi tarzında, iki modlu (*Eskiden* vs. *Şimdi*) interaktif ofis demosu yapmadan önce **ortak ofis yerleşimini**, **sabit rol/karakter kadrosunu** ve **adım adım akış senaryosunu** netleştirmek.

---

## 1. Sabit Ofis Kat Planı (İki Demoda Birebir Aynı 6 Oda)

İzleyici iki demo arasında geçiş yaptığında **hiçbir odanın yeri değişmez**; böylece fark anında görsel olarak okunur:

| Oda No | Oda Tabelası | Konum | İçindeki Sabit Roller |
|---|---|---|---|
| **Oda 1** | **PAZARLAMA & PM ODASI** | Sol Üst | `MKT` (Pazarlama) · `PM` (Product Manager) |
| **Oda 2** | **MİRAÇ · ANALİZ & PO MASASI** | Orta Merkez | `Miraç` (Product Owner) *(Şimdi modunda masada aktif `YZ / MCP`)* |
| **Oda 3** | **UI/UX TASARIM STÜDYOSU** | Sol Alt | `UI/UX` (Tasarımcı) |
| **Oda 4** | **MİMARİ & ONAY ODASI** | Sağ Üst | `Mimar` (Sistem Mimarı) |
| **Oda 5** | **DEVELOPER POD** | Sağ Orta | `Dev 1`, `Dev 2` (Geliştirici Ekibi) |
| **Oda 6** | **CANLI PROJELER** | Sağ Alt | `Proje A`, `Proje B` (Müşteri Proje Ekipleri) |

---

## 2. Sabit Karakter & Renk Kimliği (İki Demoda Aynı Kişiler)

| Rol Kodu | Kimdir? | Rozet Rengi | Demo 1 (Eskiden) | Demo 2 (Şimdi) |
|---|---|---|---|---|
| **`MKT`** | Pazarlama Ekibi | Mor (`#a78bfa`) | PM ile toplanıp RM çıkarır | PM + Projeler + YZ ile RM çıkarır |
| **`PM`** | Product Manager | Mavi (`#38bdf8`) | RM planlar & sıraya koyar | RM çıkarır + Miraç'la teknik isterleri onaylar |
| **`Miraç`** | Product Owner / Analist | Turkuaz (`#00B5CB`) | RM analiz eder, UI/UX'e & Mimara taşır, Dev'e iş böler | YZ ile analiz, teknik tasarım, UI/UX, geliştirme & deploy yapar |
| **`UI/UX`** | UI/UX Designer | Pembe (`#f472b6`) | Design pattern'a uygun ekran tasarlar | Aynı odada (rutin akışta darboğaz yok / karmaşık sistemlere odaklanır) |
| **`Mimar`** | Sistem Mimarı | Turuncu (`#fb923c`) | Uzun ortak teknik tasarım toplantısı yapar | Miraç+YZ çıktılarını inceleyip **onay kapısından** geçirir |
| **`Dev`** | Developer Ekibi | Yeşil (`#34d399`) | İş parçalarını alıp geliştirir | Aynı odada (rutin RM'ler beklemez, çekirdek platforma odaklanır) |
| **`Projeler`** | Canlı Müşteri Projeleri | Açık Gri (`#e2e8f0`) | Sonda çıkan özelliği kullanır | Başta RM'ye girdi verir, sonda deploy edilen özelliği doğrudan alır |
| **`YZ`** | YZ Ajanları / MCP *(Yalnız Şimdi)* | Parlayan Sarı/Cyan (`#fbbf24`) | *Yok* | Oda 1 ve Oda 2'de aktif hızlandırıcı & yürütücü |

---

## 3. İki Demonun Karşılaştırmalı Akış Senaryosu

### Demo 1 — ESKİDEN (Sıralı El Değiştirme / 6 Oda, 5 Handoff)
1. **Oda 1 (`MKT + PM`):** Toplanıp gelecek yılların özelliklerini planlar, sıraya koyar → **`RM Dokümanı`** çıkar.
2. **Oda 1 → Oda 2 (`Miraç`):** RM masaya gelir; Miraç detaylı iş analizini çıkarır.
3. **Oda 2 → Oda 3 (`UI/UX`):** Analiz Designer'a aktarılır; design pattern'a uygun UI/UX çalışması yapılır.
4. **Oda 2+3 → Oda 4 (`Miraç + Mimar`):** Tüm dokümanlarla Mimar toplantısına girilir; işin teknik olarak nasıl yapılacağı tasarlanır.
5. **Oda 4 → Oda 5 (`Dev`):** Teknik tasarım iş parçalarına bölünür, Developer ekibi geliştirir.
6. **Oda 5 → Oda 6 (`Projeler`):** Geliştirilen ürün özellikleri farklı projeleri destekler.

### Demo 2 — ŞİMDİ (YZ-Native, Onay Kapılı & Uçtan Uca)
1. **Oda 1 (`MKT + PM + Projeler + YZ`):** Pazarlama, PM'ler, proje ekipleri ve YZ birlikte çalışıp **`RM`**'leri çıkarır.
2. **Oda 1 → Oda 2 (`Miraç + YZ/Araçlar`):** RM masaya gelir; Miraç YZ ve kendi araçlarıyla ön analizi çıkarır.
3. **Oda 2 ↔ Oda 1 (`Miraç ↔ PM`):** Teknik isterler üzerine konuşulup **onaylaşılır**.
4. **Oda 2 (`Miraç + YZ`):** Kesin analiz + **teknik tasarım + UI/UX çalışması** YZ ile birlikte üretilir.
5. **Oda 2 → Oda 4 (`Mimar` — Onay Kapısı):** Mimar çıktıları (analiz + teknik tasarım + UI/UX) inceleyip **onay verir**.
6. **Oda 2 → Oda 6 (`Miraç + YZ` → Deploy → `Projeler`):** Onay sonrası Miraç YZ ile geliştirmeyi yapıp **deploy eder**; projeler özellikleri doğrudan alıp kullanır.
