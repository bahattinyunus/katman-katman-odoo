
# Katman Katman Odoo 🚀

Odoo (OpenERP) ekosistemine sıfırdan başlayıp, sistem mimarisine ve iş mantığı katmanlarına derinlemesine inmeyi hedefleyen açık kaynaklı bir öğrenme, uygulama ve eğitim deposudur. 

Bu repo, Odoo'yu sadece "kullanmayı" değil; onun arkasındaki veri modellemesini, iş akışlarını (workflows) ve genişletilebilir modüler yapısını **katman katman** parçalayarak anlamak isteyen geliştiriciler ve sistem mimarları için tasarlanmıştır.

---

## 🗺️ Eğitim ve Yol Haritası

Repo, konseptlerin birbirini beslediği bağımsız katmanlardan oluşmaktadır. Her klasör kendi içinde çalışan kod örnekleri, XML görünümleri ve açıklayıcı dökümanlar barındırır:

### 📁 Katman 1: Temeller & Fonksiyonel Kavrayış (`01_functional_core/`)
*   **Odak:** Odoo'nun hazır modüllerinin mantığını ve entegrasyon şemalarını anlamak.
*   **İçerik:** Satış (Sales), Satınalma (Purchase), Envanter (Inventory) ve Muhasebe (Accounting) modülleri arasındaki veri akış simülasyonları.
*   **Kazanım:** Bir teklifin siparişe, teslimat emrine ve geri dönüşsüz bir faturaya dönüşme sürecinin veri tabanındaki izlerini sürmek.

### 📁 Katman 2: Veri ve ORM Katmanı (`02_data_and_orm/`)
*   **Odak:** Odoo Veri Modelleri (Models), Alanlar (Fields) ve Python ORM yetenekleri.
*   **İçerik:** `models.Model`, `models.TransientModel` ve `models.AbstractModel` farkları. İlişkisel alanlar (`Many2one`, `One2many`, `Many2many`), computed alanlar ve `onchange` fonksiyonları.
*   **Kazanım:** İş mantığını Python tarafında hatasız bir şekilde kurgulamak.

### 📁 Katman 3: Görünüm ve Sunum Katmanı (`03_views_and_ui/`)
*   **Odak:** XML tabanlı kullanıcı arayüzü (UI) bileşenleri ve kalıtım (Inheritance).
*   **İçerik:** Form, Tree, Kanban, Search görünümleri oluşturma. Mevcut Odoo görünümlerini bozmadan XPath ile genişletme (View Inheritance) teknikleri.
*   **Kazanım:** Kullanıcı dostu, dinamik ve esnek ekranlar tasarlamak.

### 📁 Katman 4: Gelişmiş Özellikler & OWL Framework (`04_advanced_and_owl/`)
*   **Odak:** Odoo Web Library (OWL), JavaScript entegrasyonu, API'ler ve optimizasyon.
*   **İçerik:** İş süreçlerini otomatikleştiren Sipariş Yenileme Kuralları (Reordering Rules), otomatik aksiyonlar, harici sistemler için REST API / XML-RPC entegrasyonları ve modern Odoo ön yüz bileşenleri (OWL).
*   **Kazanım:** Odoo'yu sınırlarının ötesine taşımak ve performanslı Edge-entegrasyonlar kurgulamak.

---

## 🛠️ Yerel Kurulum (Geliştirici Ortamı)

Bu depodaki uygulamaları yerel bilgisayarınızda test etmek için aşağıdaki adımları takip edebilirsiniz:

1. **Depoyu Klonlayın:**
```bash
   git clone [https://github.com/kullanici-adi/katman-katman-odoo.git](https://github.com/kullanici-adi/katman-katman-odoo.git)
   cd katman-katman-odoo

```

2. **Gereksinimleri Karşılayın:**

* Python 3.10+
* PostgreSQL (Veritabanı sunucusu olarak)
* Odoo Community / Enterprise Kaynak Kodları (Sürüm: 17.0+ veya 18.0+)

3. **Özel Modülleri Tanımlayın:**
Odoo konfigürasyon dosyanızdaki (`odoo.conf`) `addons_path` parametresine bu repodaki ilgili katman klasörünü ekleyin:

```ini
   addons_path = /path/to/odoo/addons, /path/to/katman-katman-odoo/02_data_and_orm

```

---

## 🤝 Katkıda Bulunma (Contribution)

Bu repo, topluluk odaklı bir öğrenme alanıdır. Mimari tasarımlar, en iyi pratikler (Best Practices) veya Türkçe dokümantasyon geliştirmeleri için katkılarınızı bekliyoruz!

1. Bu projeyi Fork'layın.
2. Yeni bir özellik dalı (Feature Branch) açın: `git checkout -b feature/yeniKatman`
3. Değişikliklerinizi taahhüt edin: `git commit -m 'Ekle: Katman 2 için computed alan örneği'`
4. Dalınızı itin: `git push origin feature/yeniKatman`
5. Bir **Pull Request (PR)** oluşturun.

---

## 📄 Lisans

Bu proje [MIT Lisansı](https://www.google.com/search?q=LICENSE) altında lisanslanmıştır.

```

---

### İlk Adım İçin Öneri
Deponun ana dizin yapısını da şu şekilde kurarsan, `README.md` ile tam bir uyum yakalarsın kanka:

```text
katman-katman-odoo/
│
├── 01_functional_core/      # Dokümanlar, akış şemaları ve senaryolar
├── 02_data_and_orm/         # Özel Python modülleri (Örn: custom_academy_model)
├── 03_views_and_ui/         # XML view ve inheritance örnekleri
├── 04_advanced_and_owl/     # JS, OWL bileşenleri ve API scriptleri
│
├── .gitignore
├── LICENSE
└── README.md

```
ਊ瀼愠楬湧∽散瑮牥㸢 㰠畳㹢敄楳湧戠⁹猼牴湯㹧牁瑡䐠湹浡捩㱳猯牴湯㹧⼼畳㹢㰊瀯ਾ

---

<!-- ARAT-DYNAMICS-BRAND -->
<div align="center">

<h3>Katman Katman Odoo 🚀 — SİSTEM TASARIMI</h3>

<p>
  <i>Disiplinler arası sistem düşüncesi ve ileri teknoloji odağında geliştirilen proje.</i>
</p>

<p>
  <a href="https://github.com/ARAT-DYNAMICS">
    <img src="https://img.shields.io/badge/ARAT_DYNAMICS-ENGINEERING-0B1F3A?style=for-the-badge" alt="Arat Dynamics Engineering" />
  </a>
  <a href="https://github.com/bahattinyunus/katman-katman-odoo#readme">
    <img src="https://img.shields.io/badge/PROJECT%20FOCUS-S%C4%B0STEM%20TASARIMI-C8102E?style=for-the-badge" alt="PROJECT FOCUS: SİSTEM TASARIMI" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/OPEN_SOURCE-ARAT_DYNAMICS-1E293B?style=for-the-badge" alt="Open source by Arat Dynamics" />
  </a>
</p>

<p>
  <strong>Building What Comes Next</strong><br/>
  <sub>Tasarım &amp; Mühendislik: <a href="https://github.com/ARAT-DYNAMICS"><strong>Arat Dynamics</strong></a> &nbsp;·&nbsp; <a href="https://github.com/bahattinyunus"><strong>Bahattin Yunus ÇETİN</strong></a></sub>
</p>

<p>
  <sub><a href="https://github.com/bahattinyunus/katman-katman-odoo#readme">↑ Başa Dön</a></sub>
</p>

</div>
<!-- /ARAT-DYNAMICS-BRAND -->
