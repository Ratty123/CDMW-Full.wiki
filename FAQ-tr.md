# SSS

[⌂ Ana Sayfa](https://github.com/Ratty123/CDMW-Full/wiki/Home-tr) · [☰ Dokümantasyon Dizini](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-tr) · [🌐 Dil](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<a id="faq"></a>

**DDS dönüştürücü yüklemem gerekiyor mu?** Hayır. CDMW paketleri **cd-texture-dx.exe** geri gönderin ve bunu tüm DDS önizleme ve yeniden oluşturma iş akışları için kullanın.

**Her dokuyu yükseltmeli miyim?** Hayır. Görünür renk, kullanıcı arayüzü veya yayıcı dokularla başlayın. Aileyi tanımadığınız sürece normaller, paketlenmiş maskeler, vektörler, yükseklik haritaları ve yer değiştirme haritaları genellikle öncelikli olarak korunmalıdır.

**Doku Değiştirici'yi ne zaman kullanmalıyım?** Bir defaya mahsus düzenlenen PNG/DDS değişimleri için bunu kullanın. Gevşek bir DDS ağacını toplu olarak yeniden oluşturmak veya toplu olarak ölçeklendirmek için Doku İş Akışı'nı kullanın.

**En güvenli ilk arka uç nedir?** Kullanın **Devre dışı** ilk olarak yolları ve DDS yeniden oluşturma davranışını kanıtlamak için. Daha sonra ilk olarak doğrudan **Real-ESRGAN NCNN** veya iyi olduğu bilinen **chaiNNer** küçük bir alt kümedeki zincir.

**Çıktı parlaklığı veya ayrıntı neden değişti?** Yükseltilmiş modeller ve düzeltme modları luma, kontrast, alfa veya ayrıntıyı değiştirebilir. Orijinalle karşılaştırın, farklı bir modeli test edin, agresif ayarları azaltın veya görünür dokular için Kaynak Eşleştirme düzeltmesini deneyin.

**Uygulama yaması doğrudan arşivlenebilir mi?** Yalnızca desteklenen iş akışları için. Sıradan tarama, önizleme ve çıkartma salt okunurdur; yama eylemleri açık onay gerektirir ve uygulandığı yerde yedekleme/geri yükleme desteğini kullanır.

**Ayarlar nerede saklanır?** Yapılandırma dosyası ve önbellek, çalıştırılabilir veya yerel kaynak ödemesinin yanında saklanır. Bkz. [Ayarlar, Dosyalar ve Bağımlılıklar](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-tr#profile_settings).

**Arama neden konumu bulamıyor?** Özellik adlarını, sekme adlarını, dosya türlerini, alan etiketlerini veya aşağıdaki gibi belirtileri deneyin `yerel DDS`, `Parlaklık`, `Normal`, `arşiv`, `profil`veya `moda hazır`.

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/FAQ) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-zh-Hant)
