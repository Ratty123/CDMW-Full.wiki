# Mod yönetimi

[⌂ Ana Sayfa](https://github.com/Ratty123/CDMW-Full/wiki/Home-tr) · [☰ Dokümantasyon Dizini](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-tr) · [🌐 Dil](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<details>
<summary>Dokümantasyon Dizini</summary>

- [Mod yönetimi](#mod_management)
- [Retrofit/Repackage](#mod_package_retrofit)
- [Mod Paketleme ve Çıkışı](#mod_packaging)

</details>

<a id="mod_management"></a>

## Mod yönetimi

Açık **Araçlar > Mod Yönetimi** Önce Yeni Öğe Oluştur arşivlerini okumadan veya bir öğe oluşturmadan.

- **Genel Bakış** yükleme durumunu, eksik arşiv klasörlerini ve kısayolları gösterir. **Yüklü modlar** CDMW yüklemelerini model önizlemeleriyle listeler. **Bağımsız eşyalar** deneysel .cditem paketlerini yükler.
- **Yeniden paketle** mod klasörlerini veya ZIP’leri desteklenen bir yönetici için dönüştürür ve sonuçları aynı sayfada gösterir.
- **Modları birleştir** uyumlu mod klasörlerini ayrı bir pakette birleştirir. **Oyun güncellemeleri için modları denetle** kaydedilmiş kaynak verilerini mevcut oyun ile karşılaştırır.
- **Kurtarma** yeniden oluşturma, yeniden uygulama ve baştan başlama işlemlerini sunar; özgün arşivlerdeki değişiklikleri overlay’e taşımadan önce incelemenizi sağlar.
- Kaldırma ve kurtarma, inceleme ve onay gerektirir, ardından mevcut yedekleme ve geri alma iş akışını koruyun. Önizleme oyun arşivlerine yazmaz.

<a id="mod_package_retrofit"></a>

## Retrofit/Repackage

Açık **Yardımcı Araçlar > Mod Yönetimi > Yeniden paketle** mevcut mod klasörlerini veya ZIP’leri desteklenen bir yönetici için inceleyip dönüştürmek için.

- Mevcut modu açın, algılanan dosyaları ve meta verileri inceleyin ve amaçlanan hedef düzeni seçin.
- Yeniden paketlenmiş sonucu, gönderilen oyun arşivlerini değiştirmek yerine ayrı bir çıktı olarak yazın.
- Kurulumdan önce sonucu incelemek için oluşturulan yönetici meta verilerini ve klasör raporunu kullanın.

<a id="mod_packaging"></a>

## Mod Paketleme ve Çıkışı

Uygulama, normal iş akışı çıktısını ve moda hazır paketlemeyi ayrı tutar, böylece sonuçları bir mod yöneticisine yerleştirmeden önce inceleyebilirsiniz.

- **Çıkış kökü** Doku İş Akışı için normal DDS sonuç klasörü altında tarar.
- **Moda hazır dışa aktarma** paket önekiyle birlikte gevşek bir ağaç yazar: `manifest.json` ve bu dışa aktarma modu etkinleştirildiğinde isteğe bağlı yönetici meta verilerini onaylayın.
- **Mod Yöneticilerini Hedefleyin**: paketi üreten aracın desteklediği bir profil seçin. Ağ, doku ve yeni eşya paketlerinin düzenleri ve uyumluluk sınırları farklıdır. Oluşturulan klasör yapısını ve tanım dosyalarını koruyun; başka bir iş akışının üstveri kurallarını kopyalamayın.
- **Doku Değiştirici** düzenlenen dosyadan başladığı ve eşleştirildiği için tek seferlik moda hazır doku çıktısı için genellikle en temiz yoldur. orijinal.
- **Arşiv Tarayıcısı** yama iş akışları, uygulandığı yerde yedekleme/geri yükleme desteğiyle açık ve onaylanmış işlemlerdir. Bunlar sıradan göz atmanın parçası değildir.

Önerilen uygulama: bir inceleme klasörü oluşturun, Karşılaştırma'da veya harici bir görüntüleyicide inceleyin, ardından mod yöneticinizi kopyalayın veya mod için hazır olan son klasöre yönlendirin.

### Referanslar

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/README.md#output-review-and-mod-management)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-zh-Hant)
