# Crimson Desert Mod Workbench · Dokümantasyon

[⌂ Ana Sayfa](https://github.com/Ratty123/CDMW-Full/wiki/Home-tr) · [☰ Dokümantasyon Dizini](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-tr) · [🌐 Dil](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Home) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Home-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Home-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Home-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Home-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Home-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Home-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Home-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Home-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Home-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hant)

[⬇ İndir](https://github.com/Ratty123/CDMW-Full/releases) · [Kaynak](https://github.com/Ratty123/CDMW-Full) · [CHANGELOG.md](https://github.com/Ratty123/CDMW-Full/blob/main/CHANGELOG.md)

## Buradan başlayın

[İlk Çalıştırma Kontrol Listesi](https://github.com/Ratty123/CDMW-Full/wiki/Getting-Started-tr) · [Yeni Öğe Oluştur](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-tr) · [Mesh Düzenleyici](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-tr)

<a id="overview"></a>

## Genel Bakış

| Alan | Araçlar |
| --- | --- |
| Varlıklar | [Yeni Öğe Oluştur](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-tr#new_item_studio), [Arşiv Tarayıcısı](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-tr#archive_browser), [Model Kitaplığı](https://github.com/Ratty123/CDMW-Full/wiki/Model-Library-tr#model_library), ve [Simge Oluşturucu](https://github.com/Ratty123/CDMW-Full/wiki/Item-Icons-tr#icon_creator) |
| Oluşturma | [Mesh Düzenleyici](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-tr#mesh_editor), [Yerleştirme ve Animasyonlar](https://github.com/Ratty123/CDMW-Full/wiki/Placement-and-Animations-tr#placement_studio), ve [Dokular](https://github.com/Ratty123/CDMW-Full/wiki/Textures-tr#workflow_overview) |
| Yardımcı Araçlar | [Mod yönetimi](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-tr#mod_management) (dahil [Yeniden paketle](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-tr#mod_package_retrofit)), [Format Gezgini](https://github.com/Ratty123/CDMW-Full/wiki/Formats-and-Research-tr#format_explorer), [Çeviriler](https://github.com/Ratty123/CDMW-Full/wiki/Translations-and-Text-Search-tr#translation_studio), [Araştırma](https://github.com/Ratty123/CDMW-Full/wiki/Formats-and-Research-tr#research), ve [Metin Arama](https://github.com/Ratty123/CDMW-Full/wiki/Translations-and-Text-Search-tr#text_search) |

İlk çalıştırmada, [İlk Çalıştırma Kontrol Listesi](https://github.com/Ratty123/CDMW-Full/wiki/Getting-Started-tr#first_run_checklist). Kompakt Çalışma Alanı ilk çalıştırma düzenidir; kaydedilmiş Kompakt veya Klasik seçimi geçerliliğini korur.

> [!NOTE]
> Belgeler, açıkladıkları kaynak derlemeyi izler. Yayımlanan sürümler ile geliştirme derlemeleri farklı olabilir; denetimler veya çıktı seçenekleri kurulu sürümünüzden farklıysa sürüm notlarını kontrol edin.

<a id="safety"></a>

## Güvenlik Modeli

DDS dosyalarının çoğu sıradan resimler değil, veri dokuları olduğundan uygulama tutucudur. Donuk, düz, gürültülü veya kanallarla dolu görünen bir doku normaller, maskeler, vektörler, yükseklik veya malzeme tepki verilerini taşıyor olabilir.

- **Doku Politikası** ve otomatik kurallar, riskli teknik haritaları genel görünür PNG/upscale işlemlerinden uzak tutmaya çalışır.
- **Planlayıcı profilleri** ve **planlayıcı yolları** dosya ailesini bildiğinizde bu varsayımları değiştirmek için kullanılan gelişmiş kontrollerdir.
- **Önizleme Politikası** dosya başına ön kontrol görünümüdür. Büyük çalıştırmalardan önce bunu kullanın.
- **Deneme sürüşü** ve küçük klasör filtrelerini kullanmak, tam çıktı geçişini taahhüt etmeden bir planı doğrulamak için kullanışlıdır.
- Arşiv yaması açık eylem gerektirir ve desteklendiği yerde yedeklemeleri kullanır; ayıklama ve önizleme salt okunurdur.

Bir dosyanın ne olduğundan emin değilseniz, agresif bir iş akışı profili atamadan önce onu Araştırma'da sınıflandırın veya inceleyin.

## Dokümantasyon Dizini

- [İlk Çalıştırma Kontrol Listesi](https://github.com/Ratty123/CDMW-Full/wiki/Getting-Started-tr)
- [Dokümantasyon Dizini](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-tr)
- [Arşiv Tarayıcısı](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-tr)
- [Yeni Öğe Oluştur](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-tr)
- [Mesh Düzenleyici](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-tr)
- [Dokular](https://github.com/Ratty123/CDMW-Full/wiki/Textures-tr)
- [Yerleştirme ve Animasyonlar](https://github.com/Ratty123/CDMW-Full/wiki/Placement-and-Animations-tr)
- [Model Kitaplığı](https://github.com/Ratty123/CDMW-Full/wiki/Model-Library-tr)
- [Simge Oluşturucu](https://github.com/Ratty123/CDMW-Full/wiki/Item-Icons-tr)
- [Mod yönetimi](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-tr)
- [Bağımsız eşyalar](https://github.com/Ratty123/CDMW-Full/wiki/Independent-Item-Packages-tr)
- [Çeviriler / Metin Arama](https://github.com/Ratty123/CDMW-Full/wiki/Translations-and-Text-Search-tr)
- [Format Gezgini / Araştırma](https://github.com/Ratty123/CDMW-Full/wiki/Formats-and-Research-tr)
- [Profil ve Ayarlar](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-tr)
- [Sorun Giderme ve Sınırlamalar](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-tr)
- [SSS](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-tr)
- [Katkıda bulunma](https://github.com/Ratty123/CDMW-Full/wiki/Contributing-tr)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Home) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Home-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Home-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Home-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Home-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Home-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Home-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Home-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Home-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Home-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hant)
