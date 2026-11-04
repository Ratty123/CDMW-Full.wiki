# Crimson Desert Mod Workbench · Dokümantasyon

**Türkçe** · [🌐 Dil](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<a id="contents"></a>

<details>
<summary>İçerik</summary>

**Buradan başlayın**

- [Ana Sayfa](#guide-home)
- [İlk Çalıştırma Kontrol Listesi](#guide-getting-started)
- [Dokümantasyon Dizini](#guide-tools-and-navigation)
- [SSS](#guide-faq)

**Varlıklar**

- [Arşiv Tarayıcısı](#guide-archive-browser)
- [Yeni Öğe Oluştur](#guide-create-new-item)
- [Model Kitaplığı](#guide-model-library)
- [Simge Oluşturucu](#guide-item-icons)

**Oluşturma**

- [Mesh Düzenleyici](#guide-mesh-editor)
- [Yerleştirme ve Animasyonlar](#guide-placement-and-animations)
- [Dokular](#guide-textures)

**Yardımcı Araçlar**

- [Mod yönetimi](#guide-mod-management)
- [Bağımsız öğeler](#guide-independent-item-packages)
- [Çeviriler / Metin Arama](#guide-translations-and-text-search)
- [Format Gezgini / Araştırma](#guide-formats-and-research)

**Yardım**

- [Profil ve Ayarlar](#guide-settings-and-profiles)
- [Sorun Giderme ve Sınırlamalar](#guide-troubleshooting-and-reporting)
- [Hata Kodu Kitaplığı](#guide-error-code-library)
- [Katkıda bulunma](#guide-contributing)

</details>

---

<a id="guide-home"></a>

## Ana Sayfa

[⬇ Download](https://github.com/Ratty123/CDMW-Full/releases) · [Kaynak](https://github.com/Ratty123/CDMW-Full) · [CHANGELOG.md](https://github.com/Ratty123/CDMW-Full/blob/main/CHANGELOG.md)

<a id="start-here"></a>

### Buradan başlayın

[İlk Çalıştırma Kontrol Listesi](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-getting-started) · [Yeni Öğe Oluştur](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-create-new-item) · [Mesh Düzenleyici](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-mesh-editor)

<a id="overview"></a>

### Genel Bakış

| Alan | Araçlar |
| --- | --- |
| Varlıklar | [Yeni Öğe Oluştur](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#new_item_studio), [Arşiv Tarayıcısı](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#archive_browser), [Model Kitaplığı](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#model_library), ve [Simge Oluşturucu](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#icon_creator) |
| Oluşturma | [Mesh Düzenleyici](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#mesh_editor), [Yerleştirme ve Animasyonlar](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#placement_studio), ve [Dokular](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#workflow_overview) |
| Yardımcı Araçlar | [Mod yönetimi](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#mod_management), [Format Gezgini](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#format_explorer), [Çeviriler](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#translation_studio), [Araştırma](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#research), ve [Metin Arama](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#text_search) |

- İlk çalıştırmada, [İlk Çalıştırma Kontrol Listesi](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#first_run_checklist).
- Kompakt Çalışma Alanı ilk çalıştırma düzenidir; kaydedilmiş Kompakt veya Klasik seçimi geçerliliğini korur.

> [!NOTE]
> - Belgeler, açıkladıkları kaynak derlemeyi izler.
> - Yayımlanan sürümler ile geliştirme derlemeleri farklı olabilir; denetimler veya çıktı seçenekleri kurulu sürümünüzden farklıysa sürüm notlarını kontrol edin.

<a id="safety"></a>

### Güvenlik Modeli

- DDS dosyalarının çoğu sıradan resimler değil, veri dokuları olduğundan uygulama tutucudur.
- Donuk, düz, gürültülü veya kanallarla dolu görünen bir doku normaller, maskeler, vektörler, yükseklik veya malzeme tepki verilerini taşıyor olabilir.

- **Doku Politikası** ve otomatik kurallar, riskli teknik haritaları genel görünür PNG/upscale işlemlerinden uzak tutmaya çalışır.
- **Planlayıcı profilleri** ve **planlayıcı yolları** dosya ailesini bildiğinizde bu varsayımları değiştirmek için kullanılan gelişmiş kontrollerdir.
- **Önizleme Politikası** dosya başına ön kontrol görünümüdür. Büyük çalıştırmalardan önce bunu kullanın.
- **Deneme çalıştırması** ve küçük klasör filtrelerini kullanmak, tam çıktı geçişini taahhüt etmeden bir planı doğrulamak için kullanışlıdır.
- Arşiv yaması açık eylem gerektirir ve desteklendiği yerde yedeklemeleri kullanır; ayıklama ve önizleme salt okunurdur.

Bir dosyanın ne olduğundan emin değilseniz, agresif bir iş akışı profili atamadan önce onu Araştırma'da sınıflandırın veya inceleyin.

### Dokümantasyon Dizini

- [İlk Çalıştırma Kontrol Listesi](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-getting-started)
- [Dokümantasyon Dizini](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-tools-and-navigation)
- [Arşiv Tarayıcısı](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-archive-browser)
- [Yeni Öğe Oluştur](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-create-new-item)
- [Mesh Düzenleyici](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-mesh-editor)
- [Dokular](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-textures)
- [Yerleştirme ve Animasyonlar](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-placement-and-animations)
- [Model Kitaplığı](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-model-library)
- [Simge Oluşturucu](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-item-icons)
- [Mod yönetimi](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-mod-management)
- [Bağımsız öğeler](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-independent-item-packages)
- [Çeviriler / Metin Arama](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-translations-and-text-search)
- [Format Gezgini / Araştırma](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-formats-and-research)
- [Profil ve Ayarlar](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-settings-and-profiles)
- [Sorun Giderme ve Sınırlamalar](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-troubleshooting-and-reporting)
- [Hata Kodu Kitaplığı](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-error-code-library)
- [SSS](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-faq)
- [Katkıda bulunma](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-contributing)

[↑ İçerik](#contents)

---

<a id="guide-getting-started"></a>

## İlk Çalıştırma Kontrol Listesi

<a id="first_run_checklist"></a>

1. Şurada: **Ayarlar > Görünüm**, istediğiniz dili, ortak temayı ve Kompakt veya Klasik düzeni seçin. İlk çalıştırmada Kompakt varsayılandır; kaydedilmiş seçim önceliğini korur.
1. Şurada: **Ayarlar > Kurulum**, çalıştırın **Çalışma Alanını Başlat** komutunu çalıştırarak uygulamanın olağan çalışma klasörlerini oluşturmasını sağlayın; ardından paketle gelen ve isteğe bağlı yardımcıların durumunu gözden geçirin.
1. Şurada: **Ayarlar > Yollar > Arşiv Konumları**, ayarlayın **Oyun / Paket** Crimson Desert klasörü veya paket kökü olarak seçin; bunu ilk Arşiv Tarayıcısı taramasından önce yapın.
1. Önce **Arşiv Tarayıcısı** ile salt okunur keşif yapın: tarayın, filtreleyin, önizleyin, Varlık Ailesi bağlantılarını inceleyin ve bir yazma aracı açmadan önce küçük bir örnek çıkarın.
1. Kullanın: [Dokümantasyon Dizini](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-tools-and-navigation) veya bir araç seçmek için arama yapın.
1. Şu bölümde: **Dokular > Çözünürlüğü artır**, ayarlayın **Orijinal DDS kökü**, **PNG kökü**, ve **Çıktı kökü**. Önce şunu kullanın: **Devre dışı** ve ardından yapılandırılmış bir **Real-ESRGAN NCNN** veya **chaiNNer** arka uç kullanın.
1. Önce korumaya dayalı doku politikasını ve otomatik kuralları etkin tutun, planı önizleyin ve kapsamı genişletmeden önce küçük, filtrelenmiş bir grubu test edin.
1. Arşiv yaması ve kurulum işlemlerini bilinçli yazma işlemleri olarak değerlendirin: hedefi, onayı, yedeği ve çıkış modunu gözden geçirin. Normal önizleme, çıkarma ve ayrı dosyalı paket oluşturma işlemleri arşivlere yama uygulamaz.
1. Kurulum kararlı olduğunda şuradan bir uygulama profili dışa aktarın: **Ayarlar > Genel** böylece yollar, tercihler, dil ve düzen birlikte geri yüklenebilir.

Herhangi bir şey başarısız olursa açın [Sorun Giderme ve Sınırlamalar](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#troubleshooting) ve birçok ayarı aynı anda değiştirmeden önce Canlı Günlüğü kontrol edin.

#### Referanslar

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#install)

[↑ İçerik](#contents)

---

<a id="guide-tools-and-navigation"></a>

## Dokümantasyon Dizini

| Ad | Yol |
|---|---|
| [Arşivlere Göz At](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-archive-browser) | Varlıklar > Arşivlere Göz At |
| [Yeni Öğe Oluştur](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-create-new-item) | Varlıklar > Yeni Öğe Oluştur |
| [Model Kitaplığı](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-model-library) | Varlıklar > Model Kitaplığı |
| [Öğe Simgeleri](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-item-icons) | Varlıklar > Öğe Simgeleri |
| [Mesh Düzenleyici](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-mesh-editor) | Oluşturma > Mesh Düzenleyici |
| [Taslaklar ve Modlar](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-mesh-editor) | Oluşturma > **Taslaklar ve Modlar** |
| [Yerleştirme ve Animasyonlar](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-placement-and-animations) | Oluşturma > Yerleştirme ve Animasyonlar |
| [Dokular](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-textures) | Oluşturma > Dokular |
| [Mod yönetimi](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-mod-management) | Yardımcı Araçlar > Mod yönetimi |
| [Dosya Biçimlerini İncele](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-formats-and-research) | Yardımcı Araçlar > Dosya Biçimlerini İncele |
| [Çevirileri Düzenle](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-translations-and-text-search) | Yardımcı Araçlar > Çevirileri **Düzenle** |
| [Varlık Araştırması](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-formats-and-research) | Yardımcı Araçlar > Varlık Araştırması |
| [Dosya Metninde Ara](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-translations-and-text-search) | Yardımcı Araçlar > Dosya Metninde Ara |

### Dokümantasyon Dizini

- [Crimson Desert Mod Workbench · Dokümantasyon](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-home)
- [İlk Çalıştırma Kontrol Listesi](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-getting-started)
- [Arşiv Tarayıcısı](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-archive-browser)
- [Yeni Öğe Oluştur](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-create-new-item)
- [Mesh Düzenleyici](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-mesh-editor)
- [Dokular](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-textures)
- [Yerleştirme ve Animasyonlar](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-placement-and-animations)
- [Model Kitaplığı](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-model-library)
- [Simge Oluşturucu](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-item-icons)
- [Mod yönetimi](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-mod-management)
- [Bağımsız öğeler](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-independent-item-packages)
- [Çeviriler / Metin Arama](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-translations-and-text-search)
- [Format Gezgini / Araştırma](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-formats-and-research)
- [Profil ve Ayarlar](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-settings-and-profiles)
- [Sorun Giderme ve Sınırlamalar](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-troubleshooting-and-reporting)
- [Hata Kodu Kitaplığı](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-error-code-library)
- [SSS](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-faq)
- [Katkıda bulunma](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-contributing)

[↑ İçerik](#contents)

---

<a id="guide-faq"></a>

## SSS

<a id="faq"></a>

##### DDS dönüştürücü yüklemem gerekiyor mu?

- Hayır.
- CDMW paketleri **cd-texture-dx.exe** geri gönderin ve bunu tüm DDS önizleme ve yeniden oluşturma iş akışları için kullanın.

##### Her dokuyu yükseltmeli miyim?

- Hayır.

1. Görünür renk, kullanıcı arayüzü veya yayıcı dokularla başlayın.

- Aileyi tanımadığınız sürece normaller, paketlenmiş maskeler, vektörler, yükseklik haritaları ve yer değiştirme haritaları genellikle öncelikli olarak korunmalıdır.

##### Doku Değiştirici'yi ne zaman kullanmalıyım?

1. Bir defaya mahsus düzenlenen PNG/DDS değişimleri için bunu kullanın.
1. Ayrı dosyalı bir DDS ağacını toplu olarak yeniden oluşturmak veya toplu olarak ölçeklendirmek için Doku İş Akışı'nı kullanın.

##### En güvenli ilk arka uç nedir?

1. Kullanın **Devre dışı** ilk olarak yolları ve DDS yeniden oluşturma davranışını kanıtlamak için.

- Daha sonra ilk olarak doğrudan **Real-ESRGAN NCNN** veya iyi olduğu bilinen **chaiNNer** küçük bir alt kümedeki zincir.

##### Çıktı parlaklığı veya ayrıntı neden değişti?

- Yükseltilmiş modeller ve düzeltme modları luma, kontrast, alfa veya ayrıntıyı değiştirebilir.

1. Orijinalle karşılaştırın, farklı bir modeli test edin, agresif ayarları azaltın veya görünür dokular için Kaynak Eşleştirme düzeltmesini deneyin.

##### Uygulama yaması doğrudan arşivlenebilir mi?

Yalnızca desteklenen iş akışları için.

> [!NOTE]
> Sıradan tarama, önizleme ve çıkartma salt okunurdur; yama eylemleri açık onay gerektirir ve uygulandığı yerde yedekleme/geri yükleme desteğini kullanır.

##### Ayarlar nerede saklanır?

- Yapılandırma dosyası ve önbellek, çalıştırılabilir veya yerel kaynak ödemesinin yanında saklanır.
- Bkz.
- [Ayarlar, Dosyalar ve Bağımlılıklar](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#settings_files).

##### Arama neden konumu bulamıyor?

Özellik adlarını, sekme adlarını, dosya türlerini, alan etiketlerini veya aşağıdaki gibi belirtileri deneyin `yerel DDS`, `Parlaklık`, `normal`, `arşiv`, `profil`veya `moda hazır`.

[↑ İçerik](#contents)

---

<a id="guide-archive-browser"></a>

## Arşiv Tarayıcısı

<details>
<summary>Dokümantasyon Dizini</summary>

- [Arşiv Tarayıcısı](#archive_browser)
- [Arşiv Tarayıcısı Kılavuzları](#archive_guides)
- [Prefab Denetçisi](#prefab_inspector)
- [HKX Fizik Düzenleyicisi](#hkx_physics_editor)

</details>

<a id="archive_browser"></a>

### Arşiv Tarayıcısı

- **Arşiv Tarayıcısı** Crimson Desert paket verileri için uygulama içi inceleme yüzeyidir.
- Arşivlere düz veya ağaç görünümünde göz atabilir, desteklenen birçok formatın önizlemesini doğrudan yapabilir, dosyaları çıkarabilir ve desteklenen iş akışları için oyun arşivlerine yama yapabilir veya onay ve yedekleme desteğiyle moda hazır ayrı dosya çıktıları yazabilir.

> [!WARNING]
> - **İlk tarama notu:** ayarla **Ayarlar > Yollar > Arşiv Konumları > Oyun / Paket** test edin.
> - İsteğe bağlı genel yardımcı dosya indeksleme uzun zaman alabilir çünkü ters doku bağlantıları oluşturmak için birçok malzeme yardımcı dosyasını okur.
> - Etkinleştirirseniz tamamlanmasına izin verin; çalışan sayısı ve önbellek davranışı **Ayarlar > Performans**.

- Oyun klasörü taramalarında .CrimsonModsCache ve bin64/.CrimsonModsCache varsayılan olarak yok sayılır.
- Kaydedilmiş özel dışlama listeleri değişmez.
- Önbelleği elle dışlamak için **Ayarlar** > Yollar > Yok sayılan klasörler bölümüne bin64/.CrimsonModsCache ekleyin, ardından arşivleri yeniden yükleyin veya yenileyin.
- Hiçbir dosya silinmez.

- Tarama başarısız olursa ve arka plan işlemi yolu sağlarsa hata penceresi sorunlu arşivin yolunu gösterir.
- Tanınan bir mod veya yedekleme klasörü için Klasörü dışla ve yenile, klasörü Yok sayılan klasörler listesine kaydeder ve yeni bir tarama başlatır.

> [!NOTE]
> - Dosyalar silinmez.
> - Özgün oyun arşivleri ve bilinmeyen klasörler için bu işlem sunulmaz; Ayrıntılar bölümünü inceleyin ve gerektiğinde kurulumu doğrulayın.

| Alan | Ne işe yarar | Tipik eylemler |
| --- | --- | --- |
| Arşiv Dosyaları | Paket girişlerinin göz atılabilir dizini. | Filtreleyin, sütunları sıralayın, sütunları yeniden boyutlandırın, Düz/Klasörler/Kategoriler arasında geçiş yapın, seçin dosya veya klasörleri açın ve okuyun **Eyalet** etkin mod/orijinal/gölgeli kopya durumu için sütun. |
| Önizleme | Seçilen varlığa hızlı bakış. | Resimleri, renk kodlu metni/XML/HKX özetlerini, ikili özetleri, ses/videoyu, 3D modelleri ve yardımcı dosyadan türetilmiş malzeme bağlamı. |
| Varlık Ailesi | Seçilen varlık için isteğe bağlı bağlantı haritası. | Tıklayın **Varlık Ailesi** dokular, malzeme yardımcı dosyaları, iskeletler, animasyonlar, meta veriler, paketlerden oluşan ilişki listesini yüklemek veya gizlemek için, başlangıç önizleme genişliğini azaltmadan çözünürlük durumu ve kullanım sayıları. |
| Ayrıntılar | Yapılandırılmış meta veriler ve tanılama. | Boyutları, sıkıştırmayı, paket etiketlerini, dizeleri, içe aktarma özetlerini, önizleme teşhislerini ve uyarıları kontrol edin. |
| Öğe Bulucu | Öğe bilgileri, yerelleştirme, simgeler ve arşiv ilişkileriyle desteklenen görsel öğe arama. | Öğe adına/kategorisine göre arama yapın, simgelere göz atın, arşiv girişlerine geri dönün ve çözümlenen öğe varlıklarından bir yerleşim kaynağı seçin. |
| Mesh Eylemleri | İnceleme, dışa aktarma ve doğrudan mesh oluşturma. | Mesh Düzenleyici'de açın, OBJ/FBX ve bağımlılıklarını dışa aktarın, referansları inceleyin ve ilgisiz HKX/yerleştirme iş akışlarını ayrı tutun. |
| Yerleştirme ve Animasyonlar | Ekipman yerleştirme ve animasyon incelemesi. | Ayrılmış çalışma alanını Oluşturma bölümünden açın. HKX fizik dosyaları, Araçlar menüsünden veya dosyanın bağlam menüsünden HKX Fizik Düzenleyicisi'nde açılır. |

- Paket köklerini tarayın ve keşfedilen arşiv dizinini yerel olarak önbelleğe alın.
- Yol, paket, klasör, olası rol, boyut ve önizlenebilirliğe göre filtreleyin, ardından gerektiğinde düz ve ağaç tarama arasında geçiş yapın.
- Kullanın: **Eyalet** DMM gibi mod yöneticilerinin kopyalarını anlamak için sütun: etkin mod satırları orijinalleri geçersiz kılar, gölgeli satırlar mevcut ancak etkin yük değil ve modla eklenen satırların orijinal karşılığı yoktur.
- Desteklenen DDS/resimleri, metin benzeri dosyaları, yapılandırılmış varlıkları önizleyin: `.app_xml`, `.prefabdata_xml`, `.prefab`, `.levelinfo`, `.palevel`, `.roadsector`, `.road`, `.nav`, `.pabc`, `.pabv`, `.pabgb`, `.pabgh`, HKX/Havok özetleri, ses/video ve model öğeleri gibi `.pam`, `.pamlod`, ve `.pac`.
- Seçilen veya filtrelenen içeriği ayrı dosyalı klasörlere çıkarın.
- Kullanın **Öğe Bulucu** bir ad/kategori/simge ham yoldan daha iyi bir başlangıç ​​noktası olduğunda; zırh ve at teçhizatı kategorileri, mümkün olduğunda öğe adlarından, kimliklerden ve oyun meta verilerinden çıkarılır.
- Öğe Bulucu’da Gemiler’i seçerek gemi ekipmanlarını, planlarını ve malzemelerini inceleyin. Her kategoride yalnızca yeni eklenen eşyaları görmek için Yalnızca DLC eşyaları kutusunu işaretleyin; DLC tarafından güncellenen temel oyun eşyaları dahil edilmez. Kategori sayıları kutunun durumuna göre değişir ve bulucuyu yeniden açtığınızda filtre korunur. Temizle düğmesi filtreyi sıfırlar.
- Yuvalara takılabilen Abyss Gear öğelerini Progression / Reward altında Skill veya Stat grubunda bulabilirsiniz. Ekipman yuvası bilgileri bu öğeleri zırh kategorilerine taşımaz.
- Kullanın **Vücut ve Yüz Bulucu** ile yaratıklar ve binekler dahil karakter modellerini ve görünüm çeşitlerini, küçük resimler ve bağımsız etkileşimli önizlemeyle inceleyin.
- Referans verilen model dokularını inceleyin, desteklenen meshleri bağımlılıklarıyla birlikte OBJ/FBX olarak dışa aktarın veya birini doğrudan Mesh Düzenleyici'de açın. Değiştirme/içe aktarma önizlemesi, takas, malzeme düzenleme ve doku aracı aktarımları Arşiv Tarayıcısı mesh eylemleri değildir.
- Kullanın [Yerleştirme ve Animasyonlar](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#placement_studio) desteklenen donanım yerleşimini, soketleri ve animasyon değiştirmelerini incelemek için.
- Kullanın [Prefab Denetçisi](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#prefab_inspector) ile bir prefab'ın nelerden oluştuğunu değiştirip mod olarak kaydedin.
- Burada düzenlemeden DDS girdilerini inceleyin ve çıkarın, desteklenen doku dışı yama işlemleriyle oluşturulan yedekleri geri yükleyin.
- Sesleri değiştirin ve ses bankalarını DMM için ayrı dosyalı modlar olarak düzenleyin: **WAV'ı Ayrı Dosyalı Mod Olarak İçe Aktar** hedef: `.wem`, ve **Gömülü Sesi Ayrı Dosyalı Mod Olarak Değiştir** veya **Ses Bankasını Ayrı Dosyalı Mod Olarak Düzenle** hedef: `.bnk`. Yüklü oyun arşivleri değiştirilmez. Bkz. [Arşiv Tarayıcısı Kılavuzları](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#archive_guides).
- Düzenleme, renk değiştirme, çözünürlük artırma ve değiştirme incelemesi için Dokular’ı kullanın.

- Ekim 2026 DLC’si: dlc/dlc_01 klasörünü dahil etmek için oyun klasörünün tamamını tarayın.
- Göz atma, çıkarma ve Yeni Öğe Oluştur, ana oyunun ve DLC’nin kompakt tablolarını destekler.
- Boş DLC tabloları atlanır; veri içeren eksik tablolar yüklemeyi engellemeye devam eder.
- Yeni Öğe Oluştur, DMM mod klasörleri ve .cdmw öğe paketleri dışa aktarır; güncellemeden sonra diğer mod yöneticileri desteklenmez.
- Arşivleri doğrudan değiştirme ve katman kurulumu kullanılamamaya devam eder.

> [!NOTE]
> Dışa aktarma kontrolleri oyun içi uyumluluğu kanıtlamaz.

Kompakt PAMT uzantı tablosunun bildirilen boyutu tam olarak eşleşiyorsa sondaki sıfır baytı bulunmayabilir.

> [!NOTE]
> Geçersiz tablolar yine reddedilir; arşivlere yazma desteklenmez.

- Öğe Bulucu, bulunan gemi simgelerini ve model bağlantılarını gösterir; simge bulunamazsa harfli kutu korunur.
- Vücut ve Yüz Bulucu, karakter adlarını hem temel oyundan hem de DLC’den okur.

- DLC, çoğu doku, bölüm verisi ve model olmak üzere yaklaşık 13.500 temel dosyanın kendi kopyalarını içerir.
- Arşiv Tarayıcısı, önizlemeler ve düzenleyiciler DLC'nin kopyasını açar; oyunun temel dosya yerine bu kopyayı yüklemesi beklenir.
- Eşya adına göre arama DLC eşyalarını da bulur.
- Doku paketleri yalnızca DLC'de bulunan dokuları da değiştirebilir; böyle bir paket için DLC'nin yüklü olması gerekir.
- Ses girişleri, oyun arşivlerini değiştirmek yerine DMM için ayrı dosyalı bir mod yazan WAV'ı Ayrı Dosyalı **Mod** Olarak İçe Aktar seçeneğini sunar.

DDS önizlemesinde ham baytlar görünüyorsa Ayrıntılar bölümünü açın ve raporunuza dosya yolunu ve Decoded preview failed ile başlayan satırı ekleyin.

> [!NOTE]
> Okunabilir dizeler tek başına kod çözme hatasını belirlemez.

- Hazırlanan arşiv dosyaları ve DDS önizleme önbellekleri, Windows ayarlarını değiştirmeden uzun Windows yollarını destekler.
- Erişim yine de başarısız olursa Ayrıntılar bölümünde işletim sistemi hatası ve yol uzunluğu gösterilir.

- Başarısız önizlemeyi yeniden denemek için DDS girdisini tekrar açın veya Yenile seçeneğini kullanın.
- Yedek olarak gösterilen ham baytlar başarılı önizleme olarak kaydedilmez.

- Her arşiv biçimi düzenlenemez.
- Göz atma ve önizleme desteği, yama desteğinden daha kapsamlıdır; bu nedenle, seçilen giriş için şu anda nelerin mevcut olduğunu görmek için önizlemenin yanındaki görünür eylemleri kullanın.

- Modelin başvurduğu dokular kullanılamıyorsa Önizleme, dokuların kullanılamadığına dair bir uyarıyla modelin geometrisini gösterir.
- Başka bir malzemenin varsayılan dokuları kullanılmaz.

#### GLB / FBX / OBJ dışa aktarma

1. Tek bir PAC, PAM veya PAMLOD modeli için GLB'i dışa aktar... seçeneğini kullanın.

- İskeletli düzenleme için GLB ilk sıradadır; FBX ve OBJ de kullanılabilir.
- GLB, eşlik eden meta verileri ve bulunan dokuları, iskelet ve kemik eşlemesi çözümlendiğinde de ağırlıkları içerir.

1. Gidiş-dönüş düzenleme için eşlik eden dosyaları bir arada tutun.
1. Uyarıları inceleyin: eksik iskelet veya çözümlenmemiş eşleme, çıktıda kullanılabilir ağırlık olmadığı anlamına gelir.

- OBJ yalnızca geometri içerir.

OBJ dışa aktarımı, arayüz dilinden bağımsız olarak çıktı klasörü ve dosya adlarında Çince ve İngilizce dışındaki diğer karakterleri destekler.

1. Ctrl veya Shift ile PAC, PAM veya PAMLOD dosya satırlarını seçin. Klasörler ve diğer dosya türleri hariç tutulur.
1. Dışa Aktar menüsünü açıp Seçilenleri GLB olarak dışa aktar..., Seçilenleri FBX olarak dışa aktar... veya Seçilenleri OBJ olarak dışa aktar... seçeneğini ve ardından çıktı klasörünü seçin.
1. Her model, bulunan başvuru dosyalarıyla birlikte yeni bir klasöre yazılır. Mevcut klasörler korunur. OBJ kaynak koordinatlarını korur. İskelet olmadan dışa aktarmaya izin ver etkin değilse, kullanılabilir iskeleti olmayan PAC modellerinin GLB veya FBX olarak dışa aktarılması başarısız olur.
1. Modeller sırayla dışa aktarılır. İptal, tamamlanan dışa aktarımları korur ve kalan işi durdurur. Model başına sonuçları inceleyin; hataları veya uyarıları paylaşmak için Raporu kopyala seçeneğini kullanın.

<a id="archive_guides"></a>

### Arşiv Tarayıcısı Kılavuzları

#### Paketleri tarayın

1. Paket kökünü şurada ayarlayın **Ayarlar > Yollar > Arşiv Konumları**. Bu, oyun arşiv dosyalarını içeren Crimson Desert klasörü veya paket kökü olmalıdır.
1. Tıklayın **Tara**. Paket dosyaları değişmediyse yinelenen taramalarda önbelleğe alınmış sonucu kullanın.
1. Geniş arama yaparken düz görünümü, klasörleri takip ederken ağaç görünümünü kullanın.

> [!NOTE]
> - **Bir şeyleri hızlı bir şekilde bulma:** öğe adı dizini mevcut olduğunda ana arama yolları, temel adları ve bağlı öğe/yerelleştirme takma adlarını kontrol eder.
> - **Öğe Adı** mevcut olduğunda doğrudan ItemInfo/modele-yerelleştirme karma adını gösterir, aksi takdirde en iyi ilgili model ailesi, simge, doku veya yardımcı dosya adını gösterir.
> - Adın tam mı yoksa türetilmiş mi olduğunu görmek için hücrenin üzerine gelin; Çıkarılan ad, seçilen dosyanın o öğe olduğunun kanıtı değil, gezinme kanıtıdır.

#### Yararlı dosyalar bulun

- Yol parçalarına, pakete, dosya uzantısına, role, boyuta ve önizlenebilirliğe göre filtreleyin.
- İstedikleriniz için dahil etme filtrelerini, gürültülü aileler için hariç tutma filtrelerini kullanın.
- Meshler ve yardımcı dosyalar için tıklayın **Varlık Ailesi** ilgili dokuları, XML'i, malzeme yardımcı dosyalarını, iskeletleri ve meta verileri yalnızca gerektiğinde yüklemek için.
- Kullanın **Öğe Bulucu** arşiv yolu bilinmediğinde ad/ikon/kategori tabanlı arama için.

#### Ters başvuru araması

1. Bir doku, ses, animasyon klibi, karışım alanı, eylem grafiği veya sekans seçin, Varlık Ailesi’ni açın ve yüklenen arşivlerde desteklenen dosyaları aramak için Başvuruları bul’a tıklayın.
1. Doğrulanmış başvuruları, Ada dayalı tahminlerden ayrı inceleyin. Başvuran dosyalar, otomatik dışa aktarma bağımlılığı olmadan Kullanan ve Varlık Ailesi altında görünür.

Doğrulanmış başvurular, açık yolları veya Wwise medya kimliklerini gösterir.

> [!NOTE]
> Kimlik, çalışma anında kullanılan dili veya arşiv geçersiz kılmasını belirlemez.

Tam olay, müzik ve oyun tetikleyici zincirleri yeniden oluşturulmaz.

Ses aramaları önce bankaları ve metin meta verilerini kontrol eder.

> [!NOTE]
> Banka kimlikleri sayısal .wem dosya adlarıyla eşleşir; adlandırılmış sesler için yol veya dosya adı başvurusu gerekir.

- Eylem grafikleri, karışım alanları ve sekanslar klipleri ve alt grafikleri oyunun onları okuduğu klasörlere göre saklar.
- Bu yollar doğrulanmış başvuru sayılır ve bir eylem grafiğinin Varlık Ailesi, grafiğin adlandırdığı klipleri, karışım alanlarını, alt grafikleri ve prefab’ları listeler.

#### Bir eylem grafiğini düzenleme

1. Arşiv Tarayıcısı'nda **Eylem Grafikleri**'ne tıklayın ve **Karaktere Göre Eylem Grafiği Bul...** seçeneğini seçin, bir karakterin silah yuvasını seçin ve **Grafiği Düzenle**'ye tıklayın. Bir eylem grafiğine (.paac) sağ tıklayıp **Eylem Grafiğini Düzenle...** seçeneğini de seçebilirsiniz.
1. Bul penceresi her yuvanın altında o yuvanın grafiğinin içerdiği grafikleri listeler. Hangi grafiğin oynatılacağı kuşanılan silahlara bağlıdır; bu yüzden o teçhizatın yuvasını ve içerdiği grafikleri kontrol edin: Kliff'in çift silahlı bekleme duruşu, SubWeapon grafiğinin içerdiği dualweapon_upper'dan gelir.
1. Animasyonlar sekmesinde bir animasyon seçin. Klibini veya karışım alanını değiştirip **Bu Animasyon İçin Ayarla**'ya tıklayın; aynı klibi oynatan diğer animasyonlar kendininkini korur.
1. **Klip Uzunluğunu Kullan**, animasyonun Klip bitişini Klip alanındaki klibin uzunluğuna ayarlar. **Arşiv Tarayıcısı'nda Göster** o klibi bulur; böylece düzenleyici açıkken onu önizleyebilirsiniz.
1. Seçili klibi hangi diğer grafiklerin oynattığını ve onları hangi karakterlerin kullandığını görmek için **Bu Klibi Oynatan Diğer Grafikler...**'e tıklayın. Oyun grafiği karaktere ve eldeki silaha göre seçer; bu yüzden değişmesi gereken her grafiği işaretleyin ve **İşaretli Grafiklerde Değiştir**'e tıklayın. Dışa aktarırken aynı modda aynı klip değişikliğini alırlar.
1. Zamanlama altındaki Yeni sütununa yeni zamanlama değerleri yazın. Sekmelerin üstündeki grafik hız oranı grafiğin tamamını ölçekler.
1. Kaçınma ve yuvarlanma gibi bazı hareketler karakterin alt gövde grafiğinden oynatılabilir (Kliff için basic_lower). Bir zamanlama değişikliği oyunda görünmüyorsa o grafiği de kontrol edin.
1. Kare olayları altında bir olay seçerek soketini, ekipman parçasını, efektini, prefab'ını veya sekanslayıcısını ya da bir soket olayının modunu ve geçiş süresini değiştirin. Yalnızca bu animasyon veya Bu olayı kullanan her animasyon seçeneğini seçin, ardından **Olay Alanlarını Ayarla**'ya tıklayın.
1. Adlar ve Yollar sekmesinde bir tablo seçin, bir girdi seçin ve grafikteki her kullanımını değiştirmek için **Her Yerde Değiştir**'e tıklayın.
1. **Uygula ve Yeniden Oku**'ya tıklayın. Tablolar ve değişiklik listesi artık düzenlenen grafiğin içeriğini gösterir.
1. **DMM Modunu Dışa Aktar...**'a tıklayın, moda bir ad verin ve **DMM'ye gönder**'e tıklayın; ardından DMM'de etkinleştirip Mount'a tıklayın. **Mod Klasörünü Kaydet...** aynı mod klasörünü başka bir yere yazar.
1. Birden çok grafiği tek bir mod olarak yayımlamak için her grafiği, Bu adlı bir modda zaten bulunan diğer grafikleri koru işaretliyken aynı mod adıyla dışa aktarın. Bir moda daha sonra devam etmek için **Eylem Grafikleri**'ne tıklayın, **Eylem Grafiği Modunu Aç...** seçeneğini seçin ve klasörünü seçin.

Yalnızca yukarıda listelenen alanlar değişebilir.

> [!NOTE]
> - Dallar, koşullar ve kare olaylarının diğer içeriği orijinal haliyle kalır; paylaşılan commonactioninfo tabloları düzenlenemez.
> - CDMW bir klip, karışım alanı veya sekanslayıcı oyunun arşivlerinde yoksa ya da bir soket, parça veya efekt adı grafikte yoksa uyarır; karakterin sahip olmadığı bir soket veya parça hiçbir şey yapmaz.

Yeni bir klip daha uzun veya kısaysa animasyonun başlangıç ve bitiş zamanlarını ayarlayın.

> [!WARNING]
> Klip değişiklikleri (klibi oynatan her grafik değiştirildiğinde), grafik hız oranı ve hız pencereleri oyunda çalıştı; diğer zamanlama değerleri ve olay düzenlemeleri oyunda henüz test edilmedi.

- Varlık Ailesi bir klibin olay meta verilerini, mesafe LOD’unu ve diğer seslendirme dillerindeki kopyalarını Yol düzeni olarak listeler.
- Bir dudak senkronu klibi ile aynı ad ve dildeki seslendirme repliği Replik adı olarak eşleştirilir; iki dosya da birbirini adlandırmaz.
- Wwise ses ayrıntıları codec’i, süreyi, döngü noktalarını ve işaretçileri gösterir.

- Arama salt okunurdur ve iptal edilebilir. 32 MiB üzerindeki dosyalar atlanır; arama, okunan toplam bayt sayısı için sabit bir sınır olmadan, boyutu sınırlı gruplar halinde en fazla 2.000 sonuca kadar sürer.
- Atlanan, okunamayan ve desteklenmeyen dosya sayılarını kontrol edin; eşleşme bulunmaması varlığın kullanılmadığı anlamına gelmez.

#### Oyun tablosu değerlerini düzenleme

1. Arşiv Tarayıcısı'nda bir oyun veri tablosuna (`.staticinfoheader` veya `.staticinfobody`), örneğin inventory veya dropsetinfo, sağ tıklayın ve **Oyun Tablosu Değerlerini Düzenle...** seçeneğini seçin.
1. Bir tablo seçip **Tabloyu yükle**'ye tıklayın, ardından bir satır seçin. Satırları filtrelemek için bir adın veya anahtarın bir kısmını yazın.
1. Bir değer seçin, yeni değeri yazın ve **Değeri ayarla**'ya tıklayın. Değişiklik listesi bu modun tüm tablolardaki her değişikliğini toplar.
1. Moda bir ad verin ve **DMM Modu Yaz…**'a tıklayın, ardından modu DMM'de etkinleştirip Mount'a tıklayın.

- Sunulan değerler şunlardır: ganimet setlerindeki çanta boyutları, düşme şansları ve adetler, bir NPC'nin ekipmanını düşürme şansı, her seviye için deneyim, yetenek seviyeleri ve bekleme süreleri, kelle ödülü artışları, paralı asker sınırları ve oynanış anahtarları.
- Düşme şansları milyonda bir birimindedir: 1.000.000 her seferinde demektir.

> [!NOTE]
> - DLC'nin değiştirdiği satırlar DLC'nin diğer değerlerini korur; yalnızca DLC'de bulunan satırlar ise değiştirilemez, çünkü DMM bir modun DLC tablosu kopyasını kabul etmez.
> - Tablo değişikliklerini yeni bir öğeyle birlikte dağıtmak için Yeni öğe oluştur'un İstatistikler adımındaki **Oyun tablosu değişiklikleri…** seçeneğini kullanın; öğe paketleri (.cdmw) bunları içermez.

Bu değişikliklerin hiçbiri oyunda test edilmedi.

#### Sesleri değiştirme ve ses bankalarını düzenleme

1. Bir sesi değiştirmek için şu dosyaya sağ tıklayın: `.wem` ve şu seçeneği kullanın: **WAV'ı Ayrı Dosyalı Mod Olarak İçe Aktar**, ya da şu dosyaya sağ tıklayın: `.bnk` ve şu seçeneği kullanın: **Gömülü Sesi Ayrı Dosyalı Mod Olarak Değiştir** ve içerdiği seslerden birini seçin.
1. Yeni sesi seçin. Kendi Wwise kurulumunuzla oluşturulmuş bir `.wem` dosyası olduğu gibi kullanılır; diğer sesler, özgün sesin kanallarını ve örnekleme hızını koruyan sıkıştırılmamış PCM'e dönüştürülür ve birkaç kat daha büyük olur.
1. CDMW bu sesi çalan tüm ses bankalarını bulur ve bunları yeni dosyayla birlikte tek bir moda yazar; böylece bankalar yeni boyutu ve biçimi tanımlar. Tüm bankaların ilk taranması bir dakika kadar sürebilir.
1. Bir bankanın kayıtlı değerlerini değiştirmek için şu dosyaya sağ tıklayın: `.bnk` ve şu seçeneği kullanın: **Ses Bankasını Ayrı Dosyalı Mod Olarak Düzenle**. Ses düzeyi, perde, filtreler, gecikmeler, döngü sayıları veya çalma listesi ağırlıklarını **Yeni** sütununda değiştirin; bu özellikleri ekleyin veya kaldırın ya da rastgele bir kapsayıcıya bir ses ekleyin (seslerinden birinin sizin sesinizi çalan bir kopyası) veya birini kaldırın.
1. Dışa aktarma klasörünü seçin, ardından modu DMM'nin mod klasörüne kopyalayın, etkinleştirin ve Mount'a tıklayın.

- Bir bus üzerinde, Volume yalnızca doğrudan o bus'a yönlendirilen sesleri etkiler; BusVolume ise bus'ın kendi ses düzeyidir.
- Müzik, özgün sesin klip uzunluğunu korur: daha uzun bir yeni ses kesilir, daha kısa olanın ardından sessizlik gelir. Tamamlanma iletisi bunu belirtir.
- DMM, bir dil klasöründeki dosyaları (örneğin `sound\windows\english(us)\`) dil varyantı olarak değerlendirir ve yalnızca o dil DMM'de seçiliyken kullanır.

> [!WARNING]
> - **Sınırlar:** CDMW, Wwise Vorbis'i kendisi kodlayamaz.
> - Adlandırılmış bir seslendirme repliği (numara yerine adı olan bir `.wem` dosyası) yalnızca şunu kabul eder: Wwise Vorbis `.wem`, çünkü nasıl çözüleceğine oyun karar verir; böyle bir repliğin değiştirilmesi henüz oyunda test edilmedi, bir kapsayıcıdan ses kaldırılması da öyle.
> - Bir bankanın yalnızca tanınmayan bir önekle akış olarak oynattığı sesler veya oyunun harici kaynakları üzerinden çalınan sesler reddedilir.
> - Değer düzenlemeleri, eklenen özellikler, değiştirilen sesler, PCM ve kapsayıcılara eklenen sesler DMM aracılığıyla oyunda test edildi.

#### İskelete kemik ekleme

1. Bir `.pab` iskeletine sağ tıklayın ve şunu seçin: **Kemik Ekle...**.
1. Yeni kemiklerin bağlanacağı kemiği ağaçta ya da ön ve yan görünümlerde seçin, ardından şuna tıklayın: **Alt Kemik Ekle** veya **Zincir Ekle...** ve her yeni kemiğin ofsetini ayarlayın.
1. Tıklayın **Mod Olarak Kaydet...** ile moda hazır gevşek bir paket yazın ya da **Taslağı Kaydet...** ile daha sonra devam etmek üzere kaydedin.
1. Yeni bir öğe için bunun yerine Yeni Öğe Oluştur'un Rig satırında **Kemik ekle...** seçeneğini seçin; böylece içe aktarılan bir model yeni kemiklere ağırlıklandırılabilir ve öğe bu kemikleri içerir.

> [!WARNING]
> - **Deneysel:** kemik eklenmiş bir iskelet oyunda test edilmedi.
> - Yeni kemiklerin kendi animasyonu veya fiziği yoktur, oyunla gelen kemikler yeniden adlandırılamaz, kaldırılamaz veya yeniden sıralanamaz ve aynı iskelet dosyasını değiştiren başka bir mod eklenen kemikleri geçersiz kılar.

#### Gövde ve yüz bulma

- Taramadan sonra açın **Vücut ve Yüz Bulucu**.

1. Seçin **Gövdeler** veya **Yüzler**, ardından **Benzersiz varlıklar** veya **Görünüm çeşitleri**.

- Ad, kimlik veya yol arayın; bileşen, aile ve çözümleme filtreleriyle sonuçları daraltın.

- **Kullananlar / Bileşenler** paylaşılan meshleri ve görünümleri birbirine bağlar.
- **Tam dosyaları göster** veya **İlgili dosyaları göster** seçimi çıkarma veya dışa aktarma için Arşiv Tarayıcısı'na gönderir.
- Küçük resimler gezinirken yüklenir.

- **Temel görünüm** desteklenen bağlamı uygular; tüm özelleştirmeler yeniden oluşturulmaz.
- **Dokular kullanılamıyor** yalnızca geometri önizlemesini belirtir.
- Gömülü yüzler kendi gövdelerini kullanır; çözümlenemeyen modeller kaynak kanıtlarıyla listelenir.

> [!NOTE]
> Arşivleri yeniledikten sonra bulucuyu yeniden açın.

Önizlemeler ortak bir iskelet kullanıldığında seçilen yüz şeklini korur; şekil ayarı olmayan yüzler özgün geometrilerini korur.

- **FBX olarak dışa aktar…** seçili modelleri, her birine seçili görünümün verdiği yüz şekliyle FBX dosyaları olarak dışa aktarır.

1. Bir çıktı klasörü seçin; sonraki dışa aktarma oradan başlar.

- **Kliff'in Character Creator görünümü…** Khione95'in Character Creator modunun Kliff'e verdiği görünümü parça başına bir FBX (gövde, baş, saç ve sakal) olarak, her birini oyun prefabriğinin verdiği yüz şekliyle dışa aktarır.
- Modun dosyalarını şu konumdan okur: `bin64\CharacterCreator` ve orada da kayıtlı oyunlarınızda da hiçbir şeyi değiştirmez.
- Düğme, mod yüklüyken kullanılabilir; bir çıktı klasörü seçin, sonuç her parçanın dosyalarını listeler.

Boy, baş ölçeği, renkler ve kaydırıcılar bildirilir ancak FBX dosyalarına uygulanmaz.

> [!NOTE]
> - Yalnızca Kliff'in görünümü okunur, çünkü Damiane ve Oongka profilleri oyunda bu karakterlere ulaşmaz.
> - CDMW Character Creator 9.1.16'yı okur ve diğer sürümleri reddeder.

| Hedef | Kullanın | Notlar |
| --- | --- | --- |
| Bir karakter veya öğe modeli bulun | Dosya köküne, klasöre veya oyun içi adına göre arama yapın; **Öğe Adı** mevcut olduğunda sütun. | Araç ipucu, ikinci bir tablo sütununu güvenle harcamadan doğrudan adları ve çıkarımlı gezinme kanıtlarını tanımlar. |
| Hangi kopyanın etkin olduğunu söyleyin | Salt okunur **Eyalet** sütun. | **Aktif mod** şu anda orijinal üzerinden kazanan yedek veridir; **Gölgeli orijinal** veya **Önceliği bastırılan mod** aynı sanal yola sahip başka bir satırın önceliğe sahip olduğu anlamına gelir. |
| Bir model tarafından kullanılan dokuları bulun | Modeli seçip tıklayın **Varlık Ailesi**. | Çözüldü, uygulamanın bir arşiv girişi bulduğu anlamına gelir; kısmi, meta verilerin mevcut olduğu ancak bazı doku kod çözme veya arşiv verilerinin eksik olduğu anlamına gelir. |
| Ekipman yerleşimini gözden geçirin | Açık **Yerleştirme ve Animasyonlar**. | Hedefi ve değiştirmeyi hazırlayın, yerleşimlerini ve animasyonlarını karşılaştırın, ardından dışa aktarmadan önce dosyaların tamamını inceleyin. |
| Malzeme değerlerini bul | Gevşek `.pac_xml`, `.pam_xml`, `.pamlod_xml`veya `.pami` yardımcı dosyalar. | Ek dosyayı ve Varlık Ailesini salt okunur bağlam olarak inceleyin. Mesh Düzenleyici, malzeme bağımlılıkları kayıtlı olan desteklenen parçalar için deneysel **Parıltı**, Yarı Saydamlık ve **Gölgelendirici deneyleri** sunar. |
| Seçilen bir dosyayı anlayın | Açık **Ayrıntılar**. | Ayrıntılar arasında paket, ham/depolanmış boyut, sıkıştırma, önizleme tanılamaları, okunabilirlik bulunur dizeler ve içe aktarma özetleri. |

#### Modlanmış kopyalar ve etkin satırlar

- Orijinal ve modlanmış paketler aynı sanal yolu içerdiğinde, tarayıcı her iki satırı da görünür tutar, böylece tam olarak neyin mevcut olduğunu inceleyebilirsiniz.
- **Aktif mod** ve **Etkin orijinal** o sanal yol için şu anda kazanan satırı işaretler. **Gölgelenmiş** satırlar daha düşük önceliklidir. **Modla eklenen** dosyanın yalnızca mod paketinde mevcut olduğu anlamına gelir.
- Dosyaları çıkarmadan veya değiştirmeden önce bunu kullanın, böylece orijinal oyun verilerine mi yoksa DMM/mod yöneticisi değişimine mi baktığınızı bilirsiniz.

#### Dosya yollarını dışa aktarma

- Dosya içeriğini çıkarmadan TXT veya CSV başvuru listesi kaydetmek için Eylemler > Dosya Yollarını Dışa Aktar... seçeneğini kullanın.
- Tüm dosyalar, Filtrelenmiş sonuçlar, Seçili dosyalar (en fazla 4.096) veya Seçili klasör (alt klasörler dahil) seçeneğini kullanın. Filtreli ve klasör dışa aktarımları son uygulanan aramayı kullanır ve görünür sayfanın dışındaki eşleşen satırları da içerir.
- TXT her satıra arşiv içindeki bir göreli yolu yazar. CSV, filename, package ve source_pamt sütunlarını ekler. Arşiv kopyalarının ayırt edilebilmesi için yinelenen yollar korunur.
- Tüm dosyalar yalnızca yüklenen kataloğu kapsar; yok sayılan klasörler dışarıda kalır. İptal, mevcut hedef dosyayı değiştirmez. Listeye mod yöneticisi kurulum önekleri eklenmez.

#### Çıkartın veya devredin

- Ctrl veya Shift ile herhangi bir türdeki dosyaları seçin, seçili bir satıra sağ tıklayın ve Seçilenleri Çıkart seçeneğini seçin. Farklı biçimler birlikte seçilebilir.
- Yüklenmemiş sayfalar dahil, uygulanan aramanın tüm sonuçlarını çıkarmak için Eylemler menüsünden veya dosyanın sağ tıklama menüsünden Filtrelenenleri Çıkart seçeneğini seçin. Değiştirdiğiniz filtreleri önce Ara ile uygulayın.
- Bir klasöre sağ tıklayın ve eşleşen içeriğini ve alt klasörlerini çıkarmak için Klasörü Dışa Aktar... seçeneğini seçin.
- **Arşiv Konumları** bölümünde Çıkart klasörünü ayarlayın, ardından hedefi ve mevcut dosya seçeneklerini inceleyin. Dosyalar özgün biçimlerini ve klasör yollarını korur; OBJ/FBX dönüştürme ayrı bir işlemdir.
- Tek tek dosya seçimi 4.096 satırla sınırlıdır. Daha büyük kümeler için Filtrelenenleri Çıkart veya Klasörü Dışa Aktar... kullanın.
- Dışa aktarmalar, başarıyı bildirmeden önce her dosyanın diske yazılmasını bekler. **Ayarlar > Performans > Dışa aktarma güvenliği** seçeneğini kapatırsanız çok sayıda dosyanın dışa aktarımı çok daha hızlı olur; böyle bir dışa aktarmanın hemen ardından bir elektrik kesintisi veya sistem çökmesi, dışa aktarılan bazı dosyaları boş veya eksik bırakabilir.
- Gerektiğinde desteklenen DDS/görüntüleri çıkarın, ardından özel doku aracını doğrudan açın. Arşiv Tarayıcısı, doku işlemeyi normal işlem yüzeyinin dışında tutar.

- Arşiv yaması kasıtlı olarak normal taramadan ayrıdır.
- Yama eylemleri yalnızca desteklenen biçimler için görünür ve açık onayın yanı sıra mümkün olduğunda yedekleme/geri yüklemeyi kullanır.
- Ses ise bunun yerine DMM için ayrı dosyalı modlar olarak yazılır.

<a id="prefab_inspector"></a>

### Prefab Denetçisi

- Prefab, bir öğeyi ya da nesneyi oluşturan parçaların listesidir: modeli ve diğer dosyaları, soketleri, efektleri ve her parçanın konumu.
- Prefab Denetçisi bu listeyi gösterir ve değiştirmenizi sağlar.
- Oyunun arşivleri hiçbir zaman değiştirilmez; sonucu bir mod olarak kaydedersiniz.

#### Prefab açma

1. Arşiv Tarayıcısı'nda bir .prefab dosyasına sağ tıklayın ve **Prefab Denetçisini aç...** seçeneğini seçin. İlerleme çubuğu dosyanın okunmasını ve arşivlerin dizinlenmesini gösterir.
1. Düzenleyemediğiniz her şeyi gizlemek için **Yalnızca değiştirebileceğim satırlar** seçeneğini işaretleyin.

Her nesne bir başlıktır; dosyaları, metinleri ve değerleri altında listelenir.

#### Değiştirme

- Yeni bir yol yazmak için bir dosya yoluna çift tıklayın ya da oyundaki aynı türden dosyalar arasından seçmek için **Başka bir dosyayla değiştir...** seçeneğini kullanın. Her uzunluk kabul edilir.
- Değiştirmek için soket adı, etiket ya da takma ad gibi bir metne çift tıklayın. Silmek için satırı boş bırakın.
- Taşımak, döndürmek ya da yeniden ölçeklendirmek için bir yerleşime çift tıklayın. Bir yerleşim listesinin her girdisinin kendi satırı vardır.
- Değiştirmek için bir sayıya, anahtara ya da vektöre çift tıklayın. Renkler gibi yapısı doğrulanmamış değerler gösterilir ama değiştirilemez.
- Bir nesneye sağ tıklayıp **Bu nesneyi çoğalt** ya da **Bu nesneyi kaldır** seçeneğini seçin. Bunlar hemen uygulanır; bu yüzden önce satır değişikliklerini kaydedin ya da geri alın.
- Bir satıra sağ tıklayıp **Bu satırı geri al** seçeneğini seçin ya da baştan başlamak için **Tüm değişiklikleri geri al** düğmesine tıklayın.

#### Kaydetme

1. **Değişiklikleri kaydet...** düğmesine tıklayın, değişiklik listesini ve uyarıları okuyun ve onaylayın.
1. Pencereyi kapatın ve nasıl kaydedileceğini seçin: **Öğe paketi (.cdmw)...** Modlar sayfası için yeni bir öğe paketi yazar, **Öğe paketine ekle...** düzenlemeyi mevcut bir pakete sonraki sürümü olarak ekler ve **Ayrı dosya klasörü...** DMM için bir mod klasörü yazar.

**Öğe paketine ekle...** ile prefab, paketin kendi öğesinin eklediği bir modeli kullanabilir.

Düzenlemeleri yeniden kullanmak için **Prefab Düzenleme JSON'unu Dışa Aktar...** onları bir metin dosyası olarak kaydeder, **Prefab Düzenleme JSON'unu İçe Aktar...** ise böyle bir dosyayı seçili prefab'a uygular ve aynı üç kaydetme yolunu sunar.

> [!WARNING]
> - **Sınırlamalar:** Düzenlenmiş prefab'ların oyunda yüklenmesi test edilmedi.
> - Prefab'ların yaklaşık %0,5'i yalnızca kısmen okunur; bunlarda bir dosya yolu yalnızca tam olarak aynı uzunlukta bir yolla değiştirilebilir ve başka hiçbir şey değiştirilemez.
> - Bir oyun güncellemesi orijinal prefab'ı değiştirirse, düzenleme başka bir modun sürümü üzerinde yapıldıysa ya da bir yol ne oyunun ne de paketin sağladığı bir dosyayı gösteriyorsa öğe paketi yüklenmez. 0.11.0-alpha.31 veya önceki sürümlerde **Bu nesneyi çoğalt** ya da **Bu nesneyi kaldır** ile kaydedilen prefab'lar bozuktur; bu düzenlemeleri oyunun kopyası üzerinden yeniden yapın.

<a id="hkx_physics_editor"></a>

### HKX Fizik Düzenleyicisi

- HKX Fizik Düzenleyicisi bir Havok fizik dosyasını anlaşılır biçimde gösterir ve değişikliklerinizi DMM modu olarak kaydeder.

1. Arşiv Tarayıcısı'nda bir HKX dosyası seçin, ardından Araçlar > Fizik / HKX > HKX Fiziğini Düzenle'yi seçin ya da dosyanın bağlam menüsünü kullanın.

| Sekme | Neleri değiştirebilirsiniz |
| --- | --- |
| Genel Bakış | Dosyanın ne olduğu, kaç eklem ve ad içerdiği ve mod yapma adımları. |
| Eklemler | Her ragdoll veya fizik sistemi ekleminin ne kadar büküldüğü, döndüğü ve salındığı (derece) ve ne kadar sert olduğu. Tüm eklemlerin sertliği tek seferde ölçeklenebilir. |
| Adlar | Gövde, kemik ve eklem adları, her uzunlukta. |
| Çarpışma | Bir eşya veya nesne, aynı türden başka birinin tüm çarpışma dosyasını alabilir. |

#### Ragdoll modu yapın

1. character/bin__/havokphysics klasöründe bir dosya seçin ve düzenleyiciyi açın.
1. Eklemler sekmesinde bir eklem seçin ve değerlerini değiştirin. Özgün değer her birinin yanında gösterilir.
1. DMM Modu Olarak Kaydet'e tıklayın, bir klasör ve ad seçin, ardından modu DMM'de etkinleştirip Mount'a tıklayın.
1. Oyunda deneyin ve her seferinde tek bir şeyi değiştirin.

> [!WARNING]
> - **Sınırlar:** düzenlenen fizik oyunda test edilmedi.
> - Çarpışma şekilleri ölçeklenemez veya tek tek düzenlenemez; gövde, eklem ya da kumaş eklenemez ve hiçbir HKX dosyası kumaş içermez.
> - Yeniden adlandırılmış bir dosya bölümü, iskelet veya kemik bir dosyanın çalışmasını durdurabilir.
> - Kaydetme oyun arşivlerini asla değiştirmez.

#### Referanslar

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/archive_browser/README.md)

[↑ İçerik](#contents)

---

<a id="guide-create-new-item"></a>

## Yeni Öğe Oluştur

<details>
<summary>Dokümantasyon Dizini</summary>

- [Şablon](#new_item_studio-1)
- [Kimlik](#new_item_studio-2)
- [Bir pakete devam et](#new_item_studio-3)
- [Model ve Yerleştirme](#new_item_studio-4)
- [İstatistikler ve Fiyatlar](#new_item_studio-5)
- [Efektler ve avantajlar](#new_item_studio-6)
- [Dağıtım](#new_item_studio-7)
- [Çıktı](#new_item_studio-8)
- [Sorun giderme](#new_item_studio-9)

</details>

<a id="new_item_studio"></a>

**Yeni Öğe Oluştur** desteklenen bir oyun şablonundan yeni bir ekipman veya kullanılabilir öğe oluşturur.

- Ekim 2026 DLC’si: dlc/dlc_01 klasörünü dahil etmek için oyun klasörünün tamamını tarayın.
- Göz atma, çıkarma ve Yeni Öğe Oluştur, ana oyunun ve DLC’nin kompakt tablolarını destekler.
- Boş DLC tabloları atlanır; veri içeren eksik tablolar yüklemeyi engellemeye devam eder.
- Yeni Öğe Oluştur, DMM mod klasörleri ve .cdmw öğe paketleri dışa aktarır; güncellemeden sonra diğer mod yöneticileri desteklenmez.
- Arşivleri doğrudan değiştirme ve katman kurulumu kullanılamamaya devam eder.

> [!NOTE]
> Dışa aktarma kontrolleri oyun içi uyumluluğu kanıtlamaz.

1. **Şablon**: dahili adları, öğe anahtarlarını, ekipman türlerini veya mevcut herhangi bir oyun dili adını arayın. Tablo, mevcut olduğunda İngilizce adları görüntüler.
1. **Kimlik**: tahsis edilen kimlikleri koruyun veya Manuel'i seçin. İngilizce adlar gereklidir; eksik öğe dili girişleri İngilizceye geri döner.
1. **Model ve Yerleştirme**: şablonu saklayın veya glTF, GLB, OBJ, DAE, FBX veya ZIP'yi içe aktarın. FBX'nin yapılandırılmış dönüştürücüye ihtiyacı var. Yerleştirmeyi, malzemeleri, çeşitleri, boyaları ve simgeyi inceleyin.
1. **İstatistikler ve Fiyatlar**: ham oyun değerlerini şablonla karşılaştırın. Gelişmiş istatistik düzenlemeleri deneysel olmaya devam ediyor.
1. **Efektler ve avantajlar**: oynanış avantajlarını görsel efektlerden ayrı olarak seçin. Dört avantaj varsayılan sınırdır; beşten sekize kadar deneysel mod gerektirir. Planlamadan önce aşamalı efekt yerleşimi uygulayın.
1. **Dağıtım**: mağazaları, üretim tariflerini, desteklenen ödül kaynaklarını ve öğe gruplarını inceleyin. Kaydedilen dağıtım yolları son plana dahil edilir.
1. **Çıktı**: **Plan oluştur** salt okunurdur. Bir DMM mod klasörü veya .cdmw öğe paketi dışa aktarın.

Geçerli şablon soketleri korunur.

> [!NOTE]
> Zırh ağırlığı aktarımı için uyumlu bir şablon veya doğrulanmış bir kaynak gövde gerekir; şablon fiziğini kapatın ve **Plan oluştur** uyarılarını inceleyin.

- Her mesh bölümü 65,535 köşeyle sınırlıdır.
- İçe aktarılan modellerin boyaları varsayılan olarak kapalıdır.

Arşiv katmanları, DLC güncellemesiyle uyumsuz oldukları için devre dışı bırakılmıştır.

> [!NOTE]
> Efektler yaklaşık önizlemelerdir ve element hasarı eklemez.

> [!WARNING]
> Modun başarıyla oluşturulması veya oyunun açılması; kayıtlı oyunda eşyanın kuşanılabildiğini, görünümünü, özelliklerini veya davranışını doğrulamaz.

<a id="new_item_studio-1"></a>

### Şablon

1. Aynı ekipman ailesinden bir şablonla başlayın.
1. İlk testte özgün modelini koruyun, bir ad belirleyin, desteklenen bir mağaza yolu seçin ve ayrı bir paket oluşturun.

- Böylece içe aktarılan geometri, malzeme veya efekt eklemeden önce kimliği ve dağıtımı kontrol edersiniz.

<a id="new_item_studio-2"></a>

### Kimlik

1. Oyuncunun göreceği şeyler için görünen adı ve açıklamayı kullanın.

- Otomatik teknik tanımlayıcılar bilinen çakışmaları önler; Manuel gelişmiş bir seçimdir.
- Mod klasörü adını değiştirmek öğenin kimliğini değil, paket üstverisini değiştirir.
- Mevcut bağımsız paketi güncellerken seçili paket kimliği açıkça korunmalıdır.

<a id="new_item_studio-3"></a>

### Bir pakete devam et

- **Taslaklar ve Modlar**, burada yazdığınız her .cdmw öğe paketini listeler.

1. Öğeyi yazıldığı ayarlarla yeniden açmak için orada **Düzenlemeye Devam Et** seçeneğini seçin.

- Planı oluşturun, ardından aynı kimlikle geri yazmak için **Çıktı** adımında Devam ettirilen paketi güncelle seçeneğini seçin.

- Devam ettirilen öğe, paketteki bitmiş modeli yerleşimi ve malzemeleriyle birlikte yazıldığı haliyle korur.
- Yerleşimini, saydamlığını, yüzeyini veya shader ayarlarını değiştirmek için kaynak modeli yeniden içe aktarın.
- Görseli taşınmış özel bir simge, siz başka bir görsel seçene kadar paketin simgesini korur.

<a id="new_item_studio-4"></a>

### Model ve Yerleştirme

1. Modeli, başvurduğu dokularla birlikte içe aktarın.

- FBX, yapılandırılmış Blender yürütülebilir dosyasını kullanır.

1. Her parçayı ve varyantı inceleyin; zırh için uyumlu skin ağırlıkları ve desteklenen bir şablon ya da donör gövde gerekir.

> [!NOTE]
> Bir bölüm 65.535 köşeyi aşamaz.

> [!WARNING]
> Çalışan önizleme tek başına dışa aktarma uyumluluğunu kanıtlamaz.

- Rig'li bir model için içe aktarmadan önce **Sonraki içe aktarımdaki ağırlıklar** seçeneğini belirleyin.
- **Şablondan aktar**, modelin ağırlıklarını şablonunkilerle değiştirir; bu oyunun iskeletine göre ağırlıklandırılmamış bir model için bunu kullanın.

> [!NOTE]
> - Armatürü şablonun iskeletiyle eşleşmezse model oluşturulduğu gibi kullanılır; bu durumda yerleşimini kontrol edin.
> - **İçe aktarılan ağırlıkları koru** ağırlıklarınızı korur, ancak yalnızca şablonun kendi iskeletinde: Rig satırında **Rig'i GLB olarak dışa aktar…** seçeneğini seçin, modelinizi Blender'da bu rig'e göre ağırlıklandırın ve kemiklerini taşımayın, döndürmeyin veya yeniden ölçeklendirmeyin; bir pozu dinlenme pozu olarak da uygulamayın.

Farklı bir rig reddedilir ve mesaj en çok kayan kemiği belirtir.

- Zırh ve giysiler, otomatik döndürme veya ölçekleme olmadan dışa aktarıldıkları gibi yerleştirilir; bu yüzden onları oyunun gövde koordinat sisteminde dik duracak şekilde dışa aktarın.
- **Şablona sığdır** ise modeli ölçekleyip döndürerek ve taşıyarak şablona oturtur; sonuç yerleşim değerlerinde görünür ve **Döndürmeyi sıfırla** döndürmeyi geri alır.

1. **Taşı**, **Döndür** ve **Ölçek** önizleme tutamaçlarını seçer.

- Yerleşim sayı alanları kesin değerler sağlar; **Orantılı ölçek** bir eksen değiştirilirken oranları korur.

1. Referans karakteri, boyutu ve bağlantıyı birkaç açıdan inceleyin.
1. **Plan oluştur** öncesinde **Yerleştirmeyi uygula** seçin ve içe aktarılan modeli veya yerleşimi değiştirdikten sonra yeniden uygulayın.

- Görünüm, seçili model varyantına aittir.

1. Malzemelerini, dokularını, parıltısını, saydamlığını ve simgesini ayrı ayrı inceleyin.

- İçe aktarılan modellerde boyalar başlangıçta kapalıdır.

> [!NOTE]
> - Yumuşak saydamlık ile boyanmış kesikler farklı gölgelendirici koşulları gerektirir; üst üste binen saydam yüzeyler ve desteklenmeyen ışık geçirimi oyunda farklı görünebilir.
> - Oyun yarı saydam parçalarda parıltı göstermez.

1. Planın malzeme uyarılarını inceleyin.

<a id="new_item_studio-5"></a>

### İstatistikler ve Fiyatlar

1. Değiştirmeden önce ham değerleri şablonla karşılaştırın.

- Fiyat ve geliştirme verileri görsel görünümden ayrıdır.

> [!WARNING]
> Gelişmiş istatistikler, ek seviyeler ve bonuslar deneyseldir; düzenleyicinin bir sayıyı kabul etmesi oyunun onu amaçlandığı gibi yorumladığını kanıtlamaz.

- Kademe, Gerekli seviye ve En yüksek dayanıklılık değiştirilene kadar şablondan devralınır.
- **Sıfırla**, devralmayı geri getirir.

> [!WARNING]
> Bunlar ham oyun değerleridir; kullanılamayan düzenler devre dışıdır ve oyun içi etkiler doğrulanmamıştır.

> [!NOTE]
> Geçersiz kılma içermeyen ekipman tarifleri v1 uyumluluğunu korur; genişletilmiş ayarlar ilgili v2 okuyucuyu gerektirir.

- Öğe ayarları; onarım malzemeleri, öğe kuralları, çıkarma ödülleri, kullanım eylemleri, bekleme süreleri, yükler ve tam bit genişliğinde tutarlar ekler.

1. Kaynak seçmeden önce öğe başvurularını yükleyin.

- Boş geçersiz kılmalar şablondan devralır; boş listeler içeriği temizler.

1. Desteklenen envanter kullanım şablonları için **Şablon** bölümünde Kullanılabilir öğeler seçeneğini seçin; bunlar kaynak görünümlerini korur.

> [!NOTE]
> Genişletilmiş ayarlar item.properties sürüm 2 gerektirir.

> [!WARNING]
> Eksik bağımlılıklar ve bilinmeyen düzenler reddedilir; oyun ve kayıt davranışı doğrulanmamıştır.

- İstatistikler ve pasif beceriler, mevcut geliştirme seviyelerinde yenilenme sayaçlarını ve seviyeye bağlı ham parametreleri düzenler.

1. Öğe başvurularını yükleyin, istatistik girdileri ekleyin veya kaldırın ve ekipman pasif becerilerini ve seviyelerini düzenleyin.

- Boş geçersiz kılmalar şablondan devralır; **Sıfırla**, devralmayı geri getirir.
- Pasif beceri listeleri devralınabilir veya açıkça temizlenebilir.

> [!NOTE]
> - Bu ayarlar item.stats sürüm 1 gerektirir.
> - Eksik durum veya beceri başvuruları reddedilir.

> [!WARNING]
> Seviyeye bağlı parametreler ham baytlardır, sabit bonuslar değildir; oyun içindeki anlamları doğrulanmamıştır.

- Envanter ve tüketilebilirler tüketim bayraklarını, ham tür ve etiket kimliklerini, yedek yuvaları ve malzeme uygunluğunu düzenler.
- Listeyi değiştirmek için Geçersiz kıl seçeneğini işaretleyin; işaretli boş liste içeriği siler.
- Kayıtları noktalı virgülle ayırın.
- Yedek yuvalar yuva:koşul, gruplar grup:ham değer kullanır.
- En fazla yığın 18.446.744.073.709.551.615 değerine kadar tam sayıları kesin olarak kabul eder; boş alan devralır.

> [!NOTE]
> - Büyük yığınlar ve envanter değişiklikleri item.inventory sürüm 1 gerektirir.
> - Eksik malzeme veya yedek yuva başvuruları reddedilir.

> [!WARNING]
> Ham kimlikler, numaralandırmalar, grup parametreleri ve oyun/kayıt etkileri doğrulanmamıştır.

- Genişletilmiş öğe tanımı; metin ve bilgi, bağlı öğeler ve paketler, bayraklar, ekipman ve keskinlik, sunum, dünya ve ekonomi alanlarını gruplar.

1. Tanım başvurularını yükleyin, bir alan seçin ve Seçili alanı geçersiz kıl seçeneğini işaretleyin.

- Değeri düzenleyin; girdi eklemek için listeleri, kaldırmak için satırları seçin.
- Devralmak için işareti kaldırın; boş geçersiz kılınmış liste içeriği temizler.

> [!NOTE]
> - İkincil açıklamalar mevcut ikincil açıklamaya sahip bir kaynak öğe gerektirir; boş dil geçersiz kılmaları İngilizceyi veya kaynak metni kullanır.
> - Bu ayarlar item.definition sürüm 1 gerektirir ve önceki paketleri korur.
> - Eksik veya belirsiz başvurular reddedilir.

> [!WARNING]
> Ham seçiciler, para kimlikleri, yönlendirme, yeniden doğma birimleri, oyun ve kayıt etkileri doğrulanmamıştır.

- Ek öğe davranışı; sınıflandırma, bağlantılar, üst veriler, ganimet varsayılanları, sayfalar ve inceleme, envanter olayları, bağlantı, para birimi ve koşullu simge/prefabları kapsar.

1. Davranış başvurularını yükleyin, bir alan seçin ve Seçili alanı geçersiz kıl seçeneğini işaretleyin.

- Değer sütununu düzenleyin; liste girdileri ekleyin veya kaldırın.
- Bölümü etkinleştir isteğe bağlı veri oluşturur; kökünü kaldırmak veriyi temizler.
- Devralmak için işareti kaldırın.

> [!NOTE]
> Bu ayarlar item.behavior sürüm 1 gerektirir.

- İç içe öğe ve kaynak başvuruları denetlenir.

> [!WARNING]
> Ham seçiciler, karmalar, atma ofseti bitleri, para birimleri ve oyun/kayıt etkilerinin anlamı doğrulanmamıştır.

- Mevcut öğe paketini yaz, yeni öğe planı oluşturmadan seçili şablonun mevcut savaş ve öğe ayarlarını dışa aktarır.
- Mevcut öğe kimliğini korur ve yeni öğe kimliği ayırmaz.
- Görünüm, yeni öğe adları ve mağaza yerleşimi normal yeni öğe dışa aktarımını kullanır.

> [!NOTE]
> - Mevcut öğe düzenlemeleri item.overrides sürüm 1 ve eşleşen kaynaklar gerektirir.
> - Uyumlu alanlar birleştirilir; çakışan değiştirmeler ve ödünç kayıtlardaki değişiklikler reddedilir.
> - Mevcut yerelleştirme başvurularını seçin; yeni yerelleştirilmiş metin için yeni öğe gerekir.

Çözümlenmemiş yardımcı veriler ve çalışma zamanı aramaları kaynak bağımlılığı olarak kalır.

<a id="new_item_studio-6"></a>

### Efektler ve avantajlar

1. Efektlere göz atın, kategoriye veya zamansal davranışa göre süzün ve seçili efekti yerleştirilmiş önizlemede inceleyin.
1. Katmanları, yayıcıları ve bağlantı yerleşimini kontrol edip planlamadan önce bekleyen değişiklikleri uygulayın.

- Görsel efektler ile oynanış avantajları ayrıdır.

> [!WARNING]
> Deneysel yüksek sınırı bilinçli olarak denemiyorsanız varsayılan dört avantaj sınırını koruyun.

> [!NOTE]
> Sprite parçacıkları kullanılmayan mesh referanslarını yok sayar; böylece eksik mesh dosyaları onları gizlemez.

- Mesh parçacıkları geometrilerini korur.
- Şerit izleri ve hareketli yayıcı yolları tam olarak simüle edilmez.
- Ana yayıcının parçacık üretim sayısı sıfırsa ona bağlı parçacıklar da üretilmez.
- Torch 4'teki alev gibi sonsuz ömürlü parçacıklar, önizlemede tanımlı ömürlerinin bittiği yerde kalır ve animasyonlarını oynatmaya devam eder; oyunun onları sonrasında nasıl hareket ettirdiği çözülmedi.
- Varsayılan olarak açık olan Döngü, bir kez oynayan efektleri yeniden oynatır.

<a id="new_item_studio-7"></a>

### Dağıtım

1. Oyuncunun öğeyi nasıl elde edeceğini seçin: desteklenen bir mağaza, tarif, ödül veya öğe grubu.
1. Miktarları, fiyatları, malzemeleri ve bağımlılıkları inceleyin.

> [!WARNING]
> Tarif ve ödül düzenlemeleri deneysel kalır.

- Geçerli bir öğe kaydı, çalışan bir dağıtım yolu yoksa normal oyunda hiç erişilebilir olmayabilir.

<a id="new_item_studio-8"></a>

### Çıktı

> [!NOTE]
> **Plan oluştur** salt okunurdur.

1. Dışa aktarmadan önce planlanan dosyaları, uyarıları ve hataları inceleyin.

> [!WARNING]
> - Mod klasörü · DMM, isteğe bağlı ZIP ile DMM (Definitive Mod Manager) için bir mod klasörü yazar.
> - Klasörü DMM'ye ekleyin ve orada bağlayın.

- DMM dışa aktarımları, doku dosyalarını mod arşivine dahil eder.
- DMM dokuları bağlama sırasında kaydettiği için meta/0.pathc dahil edilmez.

**DMM'ye gönder**, aynı modu doğrudan DMM'nin mod klasörüne yazar.

> [!NOTE]
> CDMW bulamazsa ilk seferde DMM.exe dosyasını içeren DMM klasörünü seçin.

Ardından modu DMM'de etkinleştirip Mount'a tıklayın.

1. **Mevcut moda ekle**, seçilen paketi genişletir.
1. Dışa aktarmadan önce dahil edilen eşyaları ve dosyaları inceleyin.

- Öğe paketi · .cdmw, öğenin kimliğini koruyan taşınabilir bir paket yazar.

1. Paketi Mod yönetimindeki Modlar sayfasında ekleyin ve **DMM'ye gönder**'i seçin; DMM onu oyuna yükler.

<a id="new_item_studio-9"></a>

### Sorun giderme

- Oyun veya bir mod arşivleri değiştirdikten sonraki ilk okuma, önbelleğe alınmış arşiv kataloğunu oyunun dizin dosyalarıyla karşılaştırır.
- Yavaş bir sürücüde bu bir dakika kadar sürebilir; sonraki okumalar, arşivler yeniden değişene kadar sonucu yeniden kullanır.

> [!NOTE]
> Eşya kayıtlarını değiştiren bir oyun yamasından sonra ItemInfo yapısı hatası oluşabilir; küçük yamalar her zaman CDMW güncellemesi gerektirmez.

- CDMW ve eşya modu güncellemelerini kontrol edin.
- Hata raporunu kopyala, kaynak tabloyu ve okuma ayrıntılarını içerir.
- Bilinmeyen bir yapı, güncel olmayan bir mod veya bozuk veriler anlamına da gelebilir.

- Bir içe aktarma, dinlenme pozundaki eklem konumlarının oyun rig'iyle eşleşmediğini bildirirse modelin armatürü şablonun iskeleti değildir.
- **Sonraki içe aktarımdaki ağırlıklar** altında **Şablondan aktar**'ı seçin ya da modeli **Rig'i GLB olarak dışa aktar…** ile alınan rig'e göre ağırlıklandırıp yeniden içe aktarın. 0.11.0-alpha.25 öncesi sürümler armatürü yok sayıyordu; bu yüzden o zaman içe aktarılan bir model artık reddedilebilir.

- **Plan oluştur** uygulanmamış değişiklik bildirirse model veya efekt adımına dönüp bunları uygulayın.
- Eksik dokular için içe aktarma bağımlılıklarını inceleyin.
- Kullanılamayan çıktılar için seçili yöneticinin koşullarını okuyun.

> [!NOTE]
> Kurtarmanın önizleme oturumuna bağlı kalmaması için özgün modeli, çalışma dosyalarını, dışa aktarılan paketi ve kurulum kaydını birbirinden ayırın.

#### Referanslar

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/README.md)

[↑ İçerik](#contents)

---

<a id="guide-model-library"></a>

## Model Kitaplığı

<a id="model_library"></a>

- **Model Kitaplığı** , yeniden kullanılabilir model keşfini arşiv incelemesinden ayrı tutar.
- Yapılandırılmış konumları tarayın, mevcut önizlemeyi ve meta verileri inceleyin, ardından **Yeni Öğe Oluştur içinde kullan** çözümlenen modeli yönlendirmeli oluşturma iş akışına aktarmak için.

- **Aynala** ve **Yerel** ile yansı kataloğu ve kendi model klasörleriniz arasında geçiş yapılır. **Kaynaklar** geçerli görünümün katalog ayarlarını veya klasörlerini gösterir; **Filtreler** lisans, oluşturucu, biçim ve sütun filtreleri ekler. Her iki panel de gizlenebilir.
- Kaynak seçmeden önce filtreleri ve önizlemeyi kullanın; kütüphane, gönderilen bir varlığı sessizce üzerine yazmaz.
- İndirme veya içe aktarma gerektiren modeller, Yeni Öğe Oluştur Model adımını açmadan önce çözümlenir.
- Yerleştirme, malzeme incelemesi, çıktı planlaması ve arşivi değiştiren herhangi bir karar Yeni Öğe Oluştur'de kalır.

#### Referanslar

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/model_library/README.md)

[↑ İçerik](#contents)

---

<a id="guide-item-icons"></a>

## Simge Oluşturucu

<a id="icon_creator"></a>

**Simge Oluşturucu** uyumlu bir arşiv hedefi kullanarak kaynak görüntüyü öğe simgesi varlığına dönüştürür.

- Bir resim seçin veya gönderin, uygunluğunu inceleyin ve hedef simgenin boyutlarını ve DDS sözleşmesini kullanın.
- Mevcut bir simge için yedek bir paket oluşturun veya Yeni Öğe Oluştur sonucunu yeni bir ekipman kimliği için kullanın.
- Doku Düzenleyici, düzleştirilmiş sonucu doğrudan **Şuraya Gönder** menüsü.

#### Referanslar

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/item_icons/README.md)

[↑ İçerik](#contents)

---

<a id="guide-mesh-editor"></a>

## Mesh Düzenleyici

<details>
<summary>Dokümantasyon Dizini</summary>

- [Bir mesh aç ve düzenle](#mesh_editor-1)
- [Parçalar](#mesh_editor-2)
- [Değiştirme modeli içe aktarma](#mesh_editor-3)
- [Malzeme deneyleri](#mesh_editor-4)
- [Köşe Parametreleri](#mesh_editor-5)
- [Oluşturulmuş kumaş profilleri](#mesh_editor-6)
- [Saç Araçları (Deneysel)](#mesh_editor-7)
- [Rig ve Ağırlıklar](#mesh_editor-8)
- [Biçimlendirme ve uyarlama](#mesh_editor-9)
- [Mesh Düzenlemeyi Bitir](#mesh_editor-10)
- [Kayıtlı taslaklar ve oluşturulan modlar](#mesh_editor-11)
- [Mesh dosyasını dışa aktar](#mesh_editor-12)
- [Mod Oluştur](#mesh_editor-13)
- [Klavye kısayolları](#mesh_editor-14)

</details>

<a id="mesh_editor"></a>

**Mesh Düzenleyici** Gömülü Rust/D3D12 düzenleyicide desteklenen arşivi veya yerel meshleri açar.

> [!NOTE]
> Eksik veya uyumsuz bir yardımcı, düzenlemeyi engeller ve Yeniden Dene seçeneğini sunar.

<a id="mesh_editor-1"></a>

### Bir mesh aç ve düzenle

- Desteklenen bir PAC, PAM veya PAMLOD için Mesh Düzenleyicide Aç'ı seçin. İçe aktarılan geometri, mevcut **Free Edit** rotasını kullanır.
- Etkin olduklarında seçim, dönüşümler, fırçalar, topoloji, temizleme, normaller, UV'ler, katmanlar ve Morph & Refit araçlarını kullanın. Devre dışı olan her denetim sınırını açıklar.
- **Exact Game Asset**, korumalı kaynak kayıtlarını korur. **Free Edit**, yeni doğrulanmış bir çıktı için desteklenen geometri değişikliklerine izin verir.
- Geometri Katmanları PAC dosyaları için Tam çıktıda da çalışır: Seçimi kopyala ve Yeni Katman Olarak Yapıştır; bitirdiğinizde her kopya geldiği oyun Parçasına yalnızca en yüksek ayrıntı düzeyinde yazılır. Kopya o Parçanın sınırları içinde kalmalıdır; PAM, PAMLOD ve Archive Refit yeni geometri için **Serbest Düzenleme** gerektirir.
- Çıkış, **Mesh Düzenlemeyi Bitir** düğmesinin yanında ve Araçlar'ın en üstünde, bitirmenin izleyeceği yolu gösterir. Exact ile **Free Edit** arasında geçiş yapmak, bir **Free Edit** paket klasörü seçmek veya CDMW'de bir paket açmak için açın.
- Düzenlemeler ve Geri Al/Yinele, **Finish Edit Mesh** doğrulayıp sonucu yayınlayana kadar yalıtılmış bir oturumda kalır. Değiştirilen revizyonu dışa aktarmadan önce doğrulamayı tekrar çalıştırın.

1. Düzenleme yapmadan gezinmek için **Orbit** kullanın: sağ düğmeyle sürüklemek döndürür, orta düğmeyle sürüklemek kaydırır, tekerlek yakınlaştırır veya uzaklaştırır.

- **Fit** tüm mesh’i, **Frame Selected** seçimi kadraja alır.
- **Solid (Textured)** çözümlenmiş malzemeler gerektirir.
- **Solid + Wire**, **X-Ray**, **Normals**, **Bounds** ve **Bones** inceleme görünümleri sunar.

- Çok sayıda malzemeye sahip çok büyük modeller, malzemelerini yalnızca 768 MiB doku sınırına sığdıkları sürece birleştirir.
- Kalan parçalar oyunun düz dokularını gösterir ve durum satırı kaç parçanın basitleştirilmiş malzeme kullandığını belirtir.

<a id="mesh_editor-2"></a>

### Parçalar

1. **Parçalar** bölümünü açarak her iki listenin üstündeki **Parça renkleri** ve **Ada renkleri** seçeneklerini bulun.

- Bu seçenekler Görünüm alanı > Ekran altında da bulunur ve Biçimlendirme ve uyarlama dışında çalışır.
- Eşleşen renk örnekleri parçaları ve adaları tanımlar; normal görünüme dönmek için etkin renk seçeneğini kapatın.

- **Ada renkleri** Düzenleme görünümünde uygulanır; seçimi, uygulanmayı bekleyen uyarlamaları, dokuları ve dışa aktarmayı değiştirmez.
- Yeni yerel geometri, ada verileri güncellenene kadar gri kalır.

- **Üzerine gelince Parçalar’ı aç**, **Parçalar** içindeki renk seçeneklerinin altındadır ve varsayılan olarak kapalıdır.
- Görünür bir yüzeyin üzerine gelindiğinde listeyi açmak için etkinleştirin; kaydedilmiş tercihler korunur.

1. Açık listeler, seçili **Parçalar** veya **Mesh adaları** sekmesini koruyarak eşleşen adları vurgulamaya ve görünür alana kaydırmaya devam eder.

- Seçim ve bekleyen uyarlama ayarları değişmez.

- **Mesh adaları** veya Biçimlendirme ve uyarlama > Mesh adalarını seç içindeki bir ada adının üzerine gelerek görünüm alanında yalnızca o adayı vurgulayın.
- Görünüm alanındaki görünür bir adanın üzerine gelerek açık listelerde adını vurgulayın ve görünür alana kaydırın.

1. İşaretçiyi uzaklaştırınca vurgu kaybolur.

- Seçim ve bekleyen uyarlama ayarları değişmez; gizli geometri gizli kalır.

- Görüntüle, geometriyi yalnızca önizlemede gizler; **Mod** veya **Dahil et** çıktıya dahil etmeyi denetler.

1. Hazırlanan sonucu **Çıktı Önizlemesi** ile inceleyin.

- **Mesh adaları**, bir parça içindeki bağlantısız bileşenlerle çalışır.

> [!NOTE]
> Desteklenmeyen düşük LOD eşlemeleri, hangi üçgenlerin kaybolacağını tahmin etmek yerine dışlamayı engeller.

<a id="mesh_editor-3"></a>

### Değiştirme modeli içe aktarma

1. Arşivdeki tüm mesh'i veya seçili parçaları değiştirmek için **Import Replacement...** kullanın.

- İçe aktarılan her parçayı eşleştirin, ardından özgün malzemeleri ya da içe aktarılan malzeme ve dokuları seçin.

- İçe aktarılan modeller çözümlenmiş boyut ve konumlarını korur.
- **Fit** to Original isteğe bağlıdır; **Reset** Placement içe aktarma konumunu geri yükler.
- **Mod**, görünümdeki gizlemeden bağımsız olarak dışa aktarılacak parçaları belirler.

> [!WARNING]
> - Nötr görünümlü meshler Deneysel uyarısını gösterir; içe aktarma ve moda dahil etme, ek bir etkinleştirme düğmesi olmadan kullanılabilir.
> - Oyundaki konum, ölçek veya animasyon yanlış olabilir.

İçe aktarılan modeller konumlarını korur; dışa aktarım, aktarılan kemik ağırlıklarını kullanarak nötr görüntüleme dönüşümünü tersine çevirir.

> [!NOTE]
> Geçersiz geometri ve eksik bağımlılıklar çıktıyı engellemeye devam eder.

- **Çıktı Önizlemesi** hazırlanan sonucu gösterir.
- Düzenlemeyi bitirin, doğrulayın ve gerekli yardımcı dosyaları eklemek için **Mod Oluştur** kullanın.
- Taslaklar geometriyi, dahil edilen parçaları, malzemeleri ve yerleşimi korur.

Aynı anda uygun bir PAC, PAM veya PAMLOD dosyası değiştirilebilir.

> [!NOTE]
> Önce etkin Morph & Refit bağlarını kaldırın; desteklenmeyen yapılar veya eksik bağımlılıklar **Apply** işlemini engeller.

<a id="mesh_editor-4"></a>

<details>
<summary><strong>Malzeme deneyleri</strong></summary>

1. Denetleyicinin üstündeki **Parçalar** bölümünü açın ve parçaları orada seçin.
1. **Denetleyiciye dön** seçeneğini kullanın, ardından Denetleyici içindeki ayrı başlıkları altında **Parıltı**, Yarı saydamlık veya **Gölgelendirici deneyleri** bölümünü açın.

- **Parçalar** sayfası Denetleyicinin yerini alır, bu yüzden bu bölümler sayfa açıkken gizlidir.
- **Mesh adaları**, **Parçalar** sayfasında ayrı bir sekmedir.
- Desteklenen seçenekler yakalanan kaynak gölgelendiriciye ve malzeme bağımlılıklarına bağlıdır.

> **ℹ️ Bilgi**
>
> Oyun yarı saydam parçalarda parıltı göstermez.

1. **Uygula** düzenlemeyi hazırlar; Geri yükle ve Geri al/Yinele önceki ayarları geri getirir.

- Bitirin, doğrulayın ve malzeme yardımcı dosyalarını eklemek için **Mod Oluştur** seçeneğini kullanın.

- Aynı malzeme kapsayıcısını paylaşan parçaların ayarları eşleşmelidir.
- Başka bir deney seçmeden önce uyumsuz geçersiz kılmaları geri yükleyin.
- Önizlemeler oyun gölgelendiricilerini yaklaşık gösterir; kırılma, aydınlatma ve animasyon oyunda farklı olabilir.

</details>

<a id="mesh_editor-5"></a>

<details>
<summary><strong>Köşe Parametreleri</strong></summary>

1. **Mesh Verileri** > **Köşe Parametreleri** yolunu açın ve köşeleri, kenarları, yüzleri veya parçaları seçin.
1. **Konum**, **UV Koordinatları**, **Normaller** ve **Skin ağırlıkları** değerlerini inceleyin; desteklenen değişiklikleri girin, ardından toplu işlemi tek bir Geri al adımı olarak kaydetmek için **Uygula** seçeneğini kullanın.

- **At**, bekleyen girdileri temizler.

> **ℹ️ Bilgi**
>
> - Düzenleme; biçime, LOD'a, kaynak eşlemesine ve çıktı desteğine bağlıdır.
> - Desteklenmeyen kanallar salt okunur kalır; reddedilen toplu işlem hiçbir köşeyi değiştirmez.
> - UV1 ve köşe renkleri düzenlenemez.
> - Skin ağırlıklarını düzenlemek için desteklenen bir Tam PAC LOD0 düzeni ve çözümlenmiş kemik paleti gerekir; ayrı Rig & Weights aracı gizli kalır.

</details>

<a id="mesh_editor-6"></a>

<details>
<summary><strong>Oluşturulmuş kumaş profilleri</strong></summary>

**Önizleme**

1. **Mesh Verileri** > Kumaş > Oluşturulmuş kumaş profili yolunu açın ve kayıtlı bir varyant seçin.

> **ℹ️ Bilgi**
>
> Profili önizlemede kullan, desteklenen başlangıç değerlerini yükler; önizleme kaydırıcıları modu değiştirmez.

**Düzenle**

- **Mod için profili düzenle** altında ortak atama grubunu ve kaynak profili seçin, ardından geçersiz kılınacak ham değerleri işaretleyin.
- **Profil düzenlemesini uygula** ve **Profil atamasını geri yükle**, Geri Al/Yinele'yi destekler.
- Bitir ve **Mod Oluştur**; kopyalanan profili, kataloğu ve ek dosya atamasını dahil eder.
- Tek bir PAC dışa aktarımı bu yardımcı dosyaları içeremez.

> **ℹ️ Bilgi**
>
> Etkin oyun varyantı kendiliğinden belirlenmez.

> **⚠️ Uyarı**
>
> Profil düzenlemeleri kumaş kılavuzları veya kemik bağları oluşturmaz; önizleme hareketi oyundaki davranışı kanıtlamaz.

</details>

<a id="mesh_editor-7"></a>

<details>
<summary><strong>Saç Araçları (Deneysel)</strong></summary>

> **⚠️ Uyarı**
>
> Kliff, Damiane ve Oongka için saç araçları deneyseldir.

**Oluştur**, boş bir referans saç derisiyle başlar; **Düzenle**, mevcut bir saç stilini yükler.

> **⚠️ Uyarı**
>
> Saç ve hareket oyun içinde test edilmemiştir ve doğru çalışmayabilir.

- **Draw**; **Freehand**, **Straight**, **Arc** ve **Circle** seçeneklerini sunar.

1. Şekli kontrol etmek için **Stroke smoothing**, **Bend**, **Follow scalp** ve **Move reach** kullanın.

- Ctrl, çarpışma etkin kalırken geçici olarak saç derisinden uzakta çizim yapmanızı sağlar.

</details>

<a id="mesh_editor-8"></a>

<details>
<summary><strong>Rig ve Ağırlıklar</strong></summary>

> **ℹ️ Bilgi**
>
> Rig & Weights araç çubuğunda geçici olarak gizlenmiştir.

Uygulaması korunmaktadır.

</details>

<a id="mesh_editor-9"></a>

### Biçimlendirme ve uyarlama

1. Mevcut bir öğe için «**Mesh Düzenleyici'de aç**» ile başlayın.
1. Sürücü vücudu yükleyin veya atayın, giysileri yükleyin, parçalarını seçip bağlayın.
1. Manşetlerde, koltuk altlarında, kemerlerde ve ince süslerde uyumu inceleyin.
1. **Sıfırla** önizlemeyi atar; **Kalıcılaştır** sonucu korur.

- Uyarlama iskeleti veya animasyonu değil, geometriyi değiştirir.

- **Kalıcılaştır**, Biçimlendirme ve uyarlama içindeki son adımdır; dışa aktarma değildir.
- **Kalıcılaştır** işleminden sonra panel sonraki adımları gösterir: sağ üstte **Mesh Düzenlemeyi Bitir** seçeneğini, ardından açılan sayfada **Mod Oluştur** seçeneğini kullanın.
- **Serbest Düzenleme** çıktısında Mesh Düzenlemeyi Bitir paketi kaydeder.

- **Etkin tüm giysileri uyarla**, yeni kurulumları yüzde 100 Sıkılık ile başlatır ve parça ile mesh adaları için açıkça seçilen ayarları korur.
- Kumaş katmanları ayrı kalır; tanınan katı aksesuarlar ve bağlı fiyonklar şekillerini korur.

1. Tanınmayan sert ayrıntılar için Rijit bileşen kullanın.

> [!NOTE]
> - Malzeme adları tek başına sertliği belirlemez.
> - Hariç tutulan yüzeyler uydurmayı etkilemez.

1. **Sıfırla** önizlemeyi atar; **Kalıcılaştır** korur.

- Oyun arşivinden yüklenen giysilerde uyarlama, iskeletlerinden bulunan ve giysilerin yapıldığı vücudu da kullanır.
- Bu vücudu mevcut vücuda taşır ve farkı tüm katmanlara birlikte uygular; böylece bol dökümler, katman sırası ve rijit parçalar korunur.
- Panel kullanılan vücudu gösterir.

1. Yalnızca mevcut vücuda uyarlamak için "**Özgün vücudu kullan**" seçeneğini kapatın.

> [!NOTE]
> Özgün vücut kullanılırken Sıkılık, kumaşın vücuda ne kadar yakın durduğunu değiştirmez.

- Birçok kıyafet altına giyilen giysiler için yer bırakır.
- Özgün vücut kullanılırken Cilde yaklaştır, kıyafetin vücuda olan kendi boşluğunun bu kadarını açıklık değerine kadar kapatır.
- Üstteki katmanlar da birlikte yaklaşır ve vücuttan belirgin şekilde uzakta sarkan kumaş dökümünü korur.
- Varsayılan değer olan %0'da kıyafet yapıldığı gibi kalır.

> [!NOTE]
> Uyarlama özgün vücudu kullanamazsa, **Etkin tüm giysileri uyarla** düğmesinin altındaki satır nedenini belirtir; bu uyarlama yalnızca mevcut vücudu kullanmıştır.

- Bu uyarlama tene yakın kumaşa mevcut vücudun skin ağırlıklarını da verir; böylece kumaş yapıldığı vücutla değil bu vücutla birlikte hareket eder.

> [!NOTE]
> - Kolun yanındaki bir pelerin gibi tenden ayrı sarkması için yapılan kumaş kendi ağırlıklarını korur; her rijit ya da küçük kapalı parça tek bir ağırlık takımı alır, bu yüzden bükülmez.
> - Oyun dosyası yeni ağırlıkları saklayamayan parçalar kendi ağırlıklarını korur ve uyarlama bunları belirtir.

1. Kıyafetin ağırlıklarını korumak için "**Ağırlıkları vücuttan al**" seçeneğini kapatın.

- Sıkılık en yüksek değerdeyken bel kumaşı vücut hatlarını izler ve esnek kemerler kumaşın üzerine oturur.
- Hançerleri ve diğer sert parçaları Rijit bileşen olarak ayarlayın; böylece bükülmeden, oturtulmuş destek yüzeyini izlerler.

- Kumaş gövdeye ve diğer katmanlara uyarlanırken kıvrılmış kenarlar özgün genişliklerini korur.
- Malzemeler arasındaki eşleşen dikişler birleşik kalır.
- **Kalıcılaştır** işleminden önce tüm tarafları kontrol edin; çelişen sabitlemeler güvenli bir uyarlamayı engelleyebilir.

Yeniden oturtma, bilerek keskin bırakılan kenarları yuvarlamadan doku ve malzeme dikişlerinde yumuşak gölgelendirmeyi korur.

> [!NOTE]
> Çokgen eklemez: kaba dış hatlar ve özgün kıvrımlar köşeli kalabilir.

Uyumsuz şekiller için hâlâ elle mesh düzenlemesi gerekebilir.

- Aynı parçadaki küçük kapaklar, ada ayarları eşleştiğinde daha büyük bir rijit aksesuara bağlı kalabilir.
- Farklı ayarlar, vücut bölgeleri veya koruma maskeleri adaları bağımsız tutar.

- Büyük uyarlamalar ve gövde sürgüsü değişiklikleri 90 saniyeye kadar sürebilir.

1. Bake işleminden önce manşetleri, koltuk altlarını, kemerleri ve ince süsleri inceleyin; karmaşık kıvrımlar hâlâ elle düzeltme gerektirebilir.

- Yeniden uyarlamadan önce kötü bir Bake işlemini geri alın veya özgün meshleri yeniden yükleyin.

1. Parçaları uyarlayıp kaldırırken güvenilir sıra şöyledir: uyarlayın, inceleyin, **Kalıcılaştır**, **Mesh Düzenlemeyi Bitir** ve ardından **Sonraki düzenleme turunu başlat** seçeneklerini kullanın.

- İstenmeyen parçaları sonraki turda dışlayıp modu oluşturun.

> [!NOTE]
> Desteklenmeyen topoloji yeniden açıldıktan sonra da desteklenmez.

- Vücut ve giysi çıktıları ayrı orijinal arşiv yollarını korur.

<a id="mesh_editor-10"></a>

### Mesh Düzenlemeyi Bitir

> [!IMPORTANT]
> - Bitir işlemi, doğrulanmış bir revizyonu CDMW'ye kabul eder.
> - Mod klasörü yazmaz ve kaplama kurmaz.
> - Arşiv Tarayıcısı'ndan açılan bir mesh için ayrıca CDMW'yi yeniden başlattıktan sonra devam edebileceğiniz bir taslak kaydeder.
> - **Mod Oluştur**, başka bir düzenleme revizyonu değiştirene kadar bu doğrulamayı yeniden kullanabilir.
> - **Serbest Düzenleme** kendi paket dışa aktarma yolunu kullanır.

- **Geçerli düzenlemeye devam et**, orijinal kaynağı referans alarak kabul edilen çalışma oturumunu sürdürür.

1. **Sonraki düzenleme turunu başlat**, kabul edilen oyun verilerini yeni bir başlangıç durumu olarak yeniden oluşturur.

> [!NOTE]
> **Arşiv Tarayıcısı bölümüne ekle**, geçerli uygulama oturumu için **Düzenlenen sonuçlar** bölümünü hazırlar; bu kayıtlar CDMW yeniden başlatıldığında korunmaz.

<a id="mesh_editor-11"></a>

### Kayıtlı taslaklar ve oluşturulan modlar

- Arşiv Tarayıcısı'ndan açılan bir mesh, «**Mesh Düzenlemeyi Bitir**» seçeneğini her seçtiğinizde bir taslak kaydeder; böylece CDMW'yi kapatıp daha sonra devam edebilirsiniz.
- Düzenleyicide hâlâ açık olan değişiklikler, onları bitirdiğinizde kaydedilir.
- **Mod Oluştur** da düzenleme durumunu modla birlikte saklar.

- Araç listesinden **Taslaklar ve Modlar** aracını açın. Mesh Düzenleyici içindeki veya Arşiv Tarayıcısı içinde bir mesh'in sağ tık menüsündeki «**Önceki Çalışmaya Devam Et...**» seçeneği de onu açar.
- Her satır; ne zaman kaydedildiğini, adını, oyun dosyasını, taslak mı yoksa oluşturulan bir mod mu olduğunu, düzenleme turunu ve mevcut oyun dosyalarıyla eşleşip eşleşmediğini gösterir.
- Bir satır seçip «**Düzenlemeye Devam Et**» seçeneğini seçin. CDMW oyun dosyasını Arşiv Tarayıcısı'nda seçer, ardından kaldırılan parçaları, «Biçimlendirme ve uyarlama» ayarlarını ve uyarlanmış şekli geri yükler.
- Açık taslağı adlandırmak ve projesini seçmek için Mesh Düzenleyici içinde «**Taslağı Adlandır...**» seçeneğini seçin. **Taslaklar ve Modlar** içinde adı, projeyi veya notlarınızı «Ayrıntılar» altında değiştirin, ardından «**Değişiklikleri Kaydet**» seçeneğini seçin.
- İlgili çalışmaları gruplamak için «**Yeni Proje...**» seçeneğini, ardından seçili taslakları ve modları projeye koymak için «**Projeye Taşı...**» seçeneğini seçin. Bir proje silindiğinde taslakları ve modları korunur.
- Orijinali değiştirmeden bir taslağı kopyalayıp bir varyasyon denemek için «**Çoğalt...**» seçeneğini seçin.
- Bir taslağı silmek için «**Sil...**» seçeneğini seçin. Oluşturulan bir modda «**Listeden Kaldır...**» mod klasörünü korur; dosyalarını kendiniz silmek için «**Klasörü Aç**» seçeneğini kullanın.
- Önceki bir sürümle veya başka biri tarafından oluşturulan bir mod için «**Mod Klasörü Ekle...**» seçeneğini seçin. «**Düzenlemeye Devam Et**», modun bitmiş mesh'ini oyunun kendi malzemeleri, iskeleti ve dokularıyla yeni bir düzenleme turu olarak açar.
- Yeni Öğe Oluştur, yazdığı her .cdmw öğe paketini yazıldığı ayarlarla birlikte listeler. Paketi Yeni Öğe Oluştur'da açmak için paketi seçin ve **Düzenlemeye Devam Et** seçeneğini seçin.
- Önceki bir sürümle veya başka biri tarafından yazılmış bir .cdmw için Öğe Paketi Ekle... seçeneğini seçin. Ardından **Düzenlemeye Devam Et**, ayarlarını paketten yeniden oluşturur. Prefab veya doku paketleri gibi başka araçlarla yapılmış paketler listelenir ancak devam ettirilemez.
- Bir öğe paketi için **Listeden Kaldır...** .cdmw dosyasını korur ve yalnızca kayıtlı ayarlarını kaldırır.

- Zaten taslakları olan bir oyun dosyasını açtığınızda CDMW, hiçbir şey yüklemeden önce size sorar.

1. En yeni taslak için «Devam et», oyun dosyasını düzenlemek için «Sıfırdan başla» veya başka bir taslak seçmek için «**Taslak Seç...**» seçeneğini seçin.

- Taslaklarınız her durumda korunur.

- Çalışma kaydedildikten sonra oyun dosyayı değiştirdiyse CDMW, önceki dosyanın kayıtlı kopyasından devam etmeden önce size sorar.
- Geri al/Yinele geçmişi kaydedilmez.
- Kurtarılan eski bir kayıt en son düzenlemeyi içermeyebilir.

<a id="mesh_editor-12"></a>

### Mesh dosyasını dışa aktar

1. **Çıktı** bölümünü açıp Dışa aktar… seçeneğini kullanın.
1. GLB (.glb), FBX (.fbx) veya OBJ (.obj) biçimini ve ardından bir dosya adı seçin.

- İskeletli modelleri düzenlemek için GLB ilk sıradadır; OBJ armatür veya ağırlık içermez.

1. Dışa aktarma, düzenlemeyi bitirmeden mevcut değişiklikleri ve CDMW eşlik dosyalarını kaydeder.
1. Dosyaları bir arada tutun.

- Düzenlenmiş dosyayı eşlik dosyasıyla geri almak için Paketi CDMW’de aç... seçeneğini kullanıp klasörünü seçin.
- Ayrı .gltf dışa aktarımı sunulmaz.

1. Harici düzenleme için dışa aktarılan GLB, FBX veya OBJ'yi CDMW yardımcı dosyalarıyla birlikte tutun.

- Tam dönüş, kararlı köşe ve eklem kimliği gerektirir; topolojiyi değiştiren düzenleyiciler bunu geçersiz kılabilir.
- Blender'da GLB için _CDMW_VERTEX_ID özniteliklerini veya FBX için CDMW_VERTEX_ID UV katmanını koruyun, amaçlanan meshleri ve iskelet sistemini dışa aktarın ve tüm kemik etkilerini dahil edin.

1. Biçime özgü ayarlar için düzenlenebilir alışveriş kılavuzunu izleyin.

<a id="mesh_editor-13"></a>

### Mod Oluştur

- **Mod Oluştur**, DMM (Definitive Mod Manager) için ayrı dosya paketleri yazar.
- Ekim 2026 DLC güncellemesinden sonra diğer mod yöneticileri desteklenmez.

**Mod Oluştur**, gerekli oluşturulmuş yardımcı dosyaları içerir.

> [!NOTE]
> Bu dosyalar birlikte taşınamıyorsa tek mesh dosyası dışa aktarma seçeneği kullanılamayabilir.

- Mevcut çıktı klasörlerinin ve ZIP dosyalarının üzerine yazılmaz.
- Sonuç belirsizse yeni bir hedefle yeniden denemeden önce tamamlanan çıktıyı inceleyin.

- Bir Uyarlamadan sonra **Mod Oluştur**, kıyafetin uyarlandığı vücudu sonraki bir düzenleme geçişinde de dışarıda bırakır; böylece mod yalnızca kıyafeti değiştirir ve diğer vücut modları çalışmaya devam eder.
- Vücutta yaptığınız değişiklikleri de dağıtmak için **Mod Oluştur** penceresinde **Vücudu dahil et** seçeneğini açın.

1. Dışa aktarmayı doğrulamak için gerçekten tamamlanan çıktıyı bağımlılıklarıyla yeniden açıp bilinen bir düzenlemeyi karşılaştırın.

> [!NOTE]
> Özgün arşiv kaydını açmak veya canlı düzenleyiciyi sürdürmek dışa aktarılan baytları geri okumaz.

- Önizleme görünümü ve paket doğrulaması oyun içi testlerden ayrı kalır.

- Mesh Dosyasını Dışa Aktar, yeniden oluşturulan varlığı ayrı olarak yazar.
- Arşiv katmanları, DLC güncellemesiyle uyumsuz oldukları için devre dışı bırakılmıştır.
- DMM arşiv grubu, ağı DMM'nin yola göre sunduğu bir paket klasörüne arşiv grubu olarak yazar; oyuna hiçbir şey yüklenmez. Saç modelleri her zaman bu şekilde, berber seçenekleriyle birlikte oluşturulur.

1. Dokuları düzenlemek için Dokular'ı kullanın; Saç Görünümü'nde ayrıca özel bir DDS düzenleme aktarımı bulunur.
1. Yeni bir ekipman kimliği için Yeni Öğe Oluştur'u, ekipman yerleşimi için Yerleşim & Animasyonlar'ı kullanın.

Mesh Düzenleyici seçilen arayüz dilini izler.

> [!NOTE]
> Araçların kullanılabilirliği yine kaynak biçimine, seçilen LOD'a ve çıktı yoluna bağlıdır.

<a id="mesh_editor-14"></a>

### Klavye kısayolları

- Düzenleyicinin tuşları alması için önce görünüm alanına tıklayın.
- Bir metin alanına yazarken kısayollar bekler ve düğmesi kullanılamayan yerde tuş hiçbir şey yapmaz.

- Araçlar: Q Seç, G **Taşı**, R **Döndür**, S **Ölçek**, Shift+G Tut, Shift+S Yumuşat, I Şişir, P Sıkıştır, Shift+W **Bükme**.
- Seçim: 1, 2 ve 3 Tepe noktası, Kenar ve Yüz seçer. B Dikdörtgen, C Fırça seçer. A tümünü seçer, Alt+A seçimi temizler, Ctrl+I seçimi tersine çevirir ve L bağlantılı öğeleri seçer. Ctrl ile sayısal tuş takımındaki artı veya eksi seçimi büyütür ya da küçültür. Shift+Z Görünür ile **Röntgen** arasında geçiş yapar.
- Eklemek için seçerken Shift'i basılı tutun; Shift+tıklama tek bir öğeyi değiştirir. Çıkarmak için Ctrl'yi basılı tutun. İşlem ayarı değişmez.
- **Görünüm**: F veya sayısal tuş takımındaki nokta seçimi çerçeveler, Home ağı sığdırır. Sayısal tuş takımındaki 1, 3 ve 7 önü, sağı ve üstü gösterir; arkayı, solu ve altı görmek için Ctrl ekleyin.
- Geçmiş: Ctrl+Z geri alır; Ctrl+Shift+Z veya Ctrl+Y yineler. Delete seçimi ya da Saç Araçları'nda seçili saçı kaldırır.
- Esc bir hareketi iptal eder, sonra öndeki kayan paneli kapatır, sonra **Etrafında döndür** moduna döner.

- Bir tuşu değiştirmek için Görünüm alanı'nda veya Saç Araçları'nda Klavye Kısayolları... seçin.
- Bir kısayola tıklayın ve yeni tuşlara basın; Esc iptal eder, Backspace kısayolu kaldırır.
- Zaten kullanılan bir tuş yeni komuta geçer.
- Tümünü **Sıfırla** varsayılanları geri yükler.
- Sayfalar, diğer seçim şekilleri, İşlem seçenekleri ve saç araçları tuşsuz başlar.
- Değişiklikler sonraki oturumlar için saklanır.

#### Referanslar

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/README.md)
- [SHADER_CONTROLS.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/SHADER_CONTROLS.md)

[↑ İçerik](#contents)

---

<a id="guide-placement-and-animations"></a>

## Yerleştirme ve Animasyonlar

<a id="placement_studio"></a>

**Yerleştirme ve Animasyonlar** karakterin silahı nerede taşıdığını ve ona eşlik eden animasyonları değiştirip sonucu DMM için mod olarak kaydeder. 3B görünüm soldadır; sağdaki sekmeler şunlardır: **Konum**, **Animasyonlar**, **Animasyonu düzenle**, **Zırh**, **Modunuz**, **Gelişmiş** ve **Yardım**.

**Silahı gövdede başka bir yere taşıyın**

1. Şunu seçin: **Karakter** ve **Silah** üsttedir. Uygun yuva sizin için seçilir.
1. Açık **Konum**, şurada bir yer seçin: **Taşıma yeri**. Silah kaldırıldığında oraya taşınır ve kendine ait bir bağlantı noktası alır; böylece başka hiçbir şey onunla birlikte hareket etmez.
1. Ayarla **Göster** ile **Kaldır**, zırhı şu sekmede deneyin: **Zırh** sekmesindeki **İç içe geçmeyi denetle**.
1. İsteğe bağlı: **Animasyonlar**, seçin **Başka silahın animasyonlarını kullan…** düğmesine basarak yeni yere uzanan bir çekme animasyonu verin. Bir şey değişmeden önce etkilenecek her dosyayı görüp sonucu izleyebilirsiniz.

**Konum veya açıya ince ayar yapın**

- **Konum > İnce ayar** öğeyi ekrandaki gibi tutan bağlantı noktasını zaten gösterir. Şu düğmeleri kullanın: **Taşı** ve **Adım**, şunu girin: **Açı**, veya şunu seçin: **Taşı**, **Döndür** veya **Eğme** ve görünümde sürükleyin.
- Nokta adının altındaki not, onunla başka nelerin hareket ettiğini söyler. Birkaç yuvanın paylaştığı bağlantı noktası değiştirildikten sonra kaydedilemez, çünkü hepsini hareket ettirir; öğeyi taşımak için şunu kullanın: **Taşıma yeri** bunun yerine.

**Bir animasyonu değiştirin veya yenisini oluşturun**

1. Animasyonu şu sekmede oynatın: **Animasyonlar**, ardından şu sekmeyi açın: **Animasyonu düzenle** ve şu seçeneği kullanın: **Oynayan animasyonu düzenle**. **Bu pozdan yeni animasyon başlat** ise ekrandaki pozdan yeni bir animasyon oluşturur.
1. Şunu seçin: **Kemik**, ya da görünümde eklemine tıklayın, sekmenin üstündeki zaman çizelgesinde oynatma kafasını taşıyın ve **Dön** veya **Taşı** işlemini uygulayın. Her değişiklik, animasyona ek olarak o anda bu kemiğe bir anahtar kare ekler; anahtar kareler arasında kemik birinden diğerine yumuşak geçiş yapar. Bir anahtar kareyi başka bir ana taşımak için zaman çizelgesinde sürükleyin veya kaldırmak için sağ tıklayın.
1. Bir eli veya ayağı konumlandırmak için şu aracı kullanın: **El veya ayakla uzanma**: **Taşı** ile eli veya ayağı taşıyın; kol veya bacak o noktaya ulaşmak için bükülür. **Burada sabitle** eli veya ayağı yerinde tutar; örneğin ayağı yerde veya eli kabzada tutar. Bunu sonlandırmak için şu seçeneği kullanın: **Burada bırak**. Gövde kolun veya bacağın erişebileceğinden daha uzağa giderse uzuv hedef noktaya doğru düzleşir.
1. Değişiklik **Hız** veya animasyonun kullanılan aralığını değiştirin, tersten oynatın, son pozu tutun ya da şu değeri değiştirin: **Katedilen mesafe**, **Sol ve sağı aynala**, ya da örneğin kollar gibi bir vücut bölümünün hareketini şu sekmede seçili animasyondan alın: **Animasyonlar**. Her değişiklik, siz yaptıkça karakterde görünür.
1. **Bunun ardından başka bir animasyon ekleme** şu sekmede seçili animasyonu oynatır: **Animasyonlar** . Seçili animasyon hemen ardından oynatılır. İkisi şu süre boyunca karışır: **Geçiş**, karakter ilk animasyonun bittiği yerden, o anki yönünü koruyarak devam eder.
1. Blender'da canlandırmak için şu seçeneği kullanın: **Blender için dışa aktar…**, .glb dosyasını Blender'a aktarın, eklemleri canlandırın, animasyonla birlikte glTF 2.0 olarak dışa aktarın ve şu seçeneği kullanın: **Blender'dan içe aktar…**. **Kemikler** adlarına göre eşleştirilir.
1. Kontrol et **Yerini aldığı**, burada değiştirilecek oyun animasyonu belirtilir; ardından şu seçeneği kullanın: **Modunuz bölümüne ekle**. Oyun aynı dosyayı istemeye devam eder ve yeni hareketi alır; uzak mesafe (LOD) kopyaları düzenlenmez.

**Modu kaydet**

1. Açık **Modunuz**. Her değişiklik sade bir dille listelenir; dahil etmek istemediklerinizin işaretini kaldırın veya bunları silin.
1. Moda bir ad verip şunu seçin: **Doğrudan DMM'nin mod klasörüne** veya **Seçeceğim bir klasör**, ardından şuna basın: **Mod olarak kaydet**.
1. DMM'de modu işaretleyip Mount düğmesine basın. Modun README.txt dosyası oyunda nelerin denetleneceğini listeler.

> [!WARNING]
> **Gelişmiş** tüm bağlantı noktalarını ve etkiledikleri öğeleri, yeni noktaları, Sürülen kemikler (deneysel: oyun bu dosyaları okumayabilir), Rig davranışı, aksiyon grafiği yeniden hedefleme ve tam dosya değişikliklerini içerir.

> [!WARNING]
> - **Deneysel:** düzenlenmiş ve yeni animasyonlar, Uzanma, Sabitle, birleştirmeler ve yeniden zamanlama ile **Modunuz** üzerinden kaydedilen modlar henüz oyunda test edilmedi.
> - Güvenmeden önce sonucu oyunda kontrol edin.

Sekme her açıldığında oyun dosyası kopyalarını yüklü oyunla karşılaştırır ve güncellemeden sonra yeniler.

> [!NOTE]
> - Güncellemeden önceki değişiklikler kaydedilemez.
> - Bu araçtaki önizlemeler ve denetimler oyun içi davranışı kanıtlamaz; modu oyunda deneyin.

#### Referanslar

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#placement--animations)

[↑ İçerik](#contents)

---

<a id="guide-textures"></a>

## Dokular

<details>
<summary>Dokümantasyon Dizini</summary>

- [Dokular](#workflow_overview)
- [Texture Workflow Kılavuzları](#texture_workflow_guides)
- [Dokular: Düzenle](#texture_editor)
- [Dokular: Değiştir](#replace_assistant)
- [Dokular: Yeniden renklendir](#texture_recolor)
- [İncele ve dışa aktar](#compare_review)
- [İş Akışı Profilleri](#workflow_profiles)
- [Sıralı Kurallar](#workflow_rules)
- [Eşleşen Dosyalar](#workflow_matched_files)
- [DDS Çıktısı ve Hazırlama](#dds_output)
- [Ölçeklendirme ve Arka Uçlar](#upscaling_backends)
- [Planlayıcı Profilleri](#workflow_planner_profiles)
- [Planlayıcı Yolları](#workflow_planner_paths)

</details>

<a id="workflow_overview"></a>

### Dokular

**Dokular** düzenleme, değiştirme, yeniden renklendirme ve büyütme boyunca aynı belgeleri, katmanları, geçmişi, seçimi ve orijinal DDS bağlantılarını korur.

- **Düzenle**: görüntüler ekleyin veya mevcut bir projeyi açın, ardından katmanlı düzenleyiciyi kullanın.
- **Değiştir**: dışarıda düzenlenmiş PNG/DDS dosyalarının klasörünü açın, orijinalleri otomatik eşleştirin ve mod oluşturun. **Klasörü Yeniden Yükle** grubu yeniler; Seçilenleri Kaldır ve Tümünü Temizle her dosyayı düzenlemeden grubu yönetir.
- **Yeniden renklendir**: bir mod klasörü veya ZIP ekleyin, doku ya da desteklenen malzeme rengi hedeflerini seçin ve bir şablonu inceleyin.
- **Çözünürlüğü artır**: yapılandırılmış özgün DDS kökünü tarayın veya geçerli varlıkları kullanın; çıktı yollarını, profilleri, kuralları ve arka ucu yapılandırıp politikayı önizleyin.
- **İncele ve dışa aktar**: düzenlenmiş görüntü dışa aktarımı, değiştirme eşleştirmesi, renk değiştirme paketleri veya yüksek çözünürlüklü çıktı seçin. Belirsiz özgün dosyalar açık eşleştirme gerektirir.

- Toplu işler çıktıları hazırlar ve yalnızca başarıdan sonra yayımlar.
- İptal veya hata önceki çıktıyı korur.
- Bu dışa aktarma yolları kaynak modları ve oyun arşivlerini değiştirmez.

<a id="texture_workflow_guides"></a>

### Texture Workflow Kılavuzları

#### DDS'yi ölçeklendirme olmadan yeniden oluşturun

1. Ayarla **Orijinal DDS kökü**, **PNG kökü**, ve **Çıktı kökü**. Birlikte gelen yerel DDS yardımcısı otomatik seçilir.
1. Arka ucu ayarlayın **Devre dışı**.
1. Düzenlenen PNG dosyalarını altına yerleştirin **PNG kökü** eşleşen göreli yolları kullanma.
1. Kullanın **Tara**, ardından **Önizleme Politikası**, ardından **Başlat**.

#### Doğrudan NCNN yükseltme testi

1. NCNN yürütülebilir dosyasını ve model klasörünü yapılandırın.
1. Yalnızca renkli/kullanıcı arayüzü/yayıcı içerikle başlayın veya test etmek istediğiniz dosyalar için tam yol kuralları atayın.
1. VRAM sınırlıysa mütevazı bir döşeme değeri kullanın. Arka uç başarısız olursa modelleri değiştirmeden önce döşeme boyutunu küçültün.
1. Karşılaştırma'da inceleyin ve ancak bundan sonra filtreyi genişletin.

#### Karma klasör için profilleri kullanma

1. Görünür renk, yalnızca korunan teknik haritalar ve tüm özel DDS çıktı ihtiyaçları için iş akışı profilleri oluşturun veya çoğaltın.
1. Ortak sonek aileleri için üst kısma yakın geniş glob kuralları ekleyin.
1. Kullanın **Eşleşen Dosyalar** alta yakın istisnalar için tam yol kuralları oluşturmak için.
1. Açık **Önizleme Politikası** ve çalıştırmadan önce son eylem sütununu onaylayın.

<a id="texture_editor"></a>

### Dokular: Düzenle

**Dokular > Düzenle** katmanlar, maskeler, seçimler, kanal kilitleri, fırçalar, klonlama/iyileştirme, bulaştırma, keskinleştirme ve yumuşatma sunar.

- Renk değiştirme veya çözünürlük artırmaya geçmek aynı oturumları, geçmişi, özgün DDS dosyalarını ve hedef bağlantılarını korur.

1. Şunu kullanın: **İncele ve dışa aktar** ile DDS, PNG, proje veya değiştirme paketi çıktısı alın.

- Simge Oluşturucu’ya aktarma kullanılabilir kalır.
- Teknik harita kısıtlamaları geçerliliğini korur.

<a id="replace_assistant"></a>

### Dokular: Değiştir

1. Açık **Dokular > Değiştir**.

- **Klasörü Aç** ortak doku işini bir klasör ve alt klasörlerindeki PNG/DDS dosyalarıyla değiştirir.
- **Klasörü Yeniden Yükle** harici düzenlemelerden sonra bu klasörü yeniden okur; **Dosya Ekle** dosya ekler.
- İptal edilen, başarısız olan veya boş klasör yüklemeleri mevcut grubu korur.

1. Şu işlem için satırları seçin: **Seçileni Kaldır**, veya şunu kullanın: **Tümünü Temizle**.

- Onay kutuları dışa aktarılacak öğeleri belirler.
- Açık düzenleyici belgelerini kapatırken yalnızca bir kez onay istenir; kaynak dosyalar ve önceki paketler korunur.

1. Ayar: **Orijinalleri Otomatik Eşleştir**, seçin **Oyun arşivleri** ile yüklü arşivde eşleştirme yapın veya **Yerel DDS klasörü** ve **Klasör seç...** ile klasörde ve alt klasörlerde eşleştirme yapın.

- Tıklayın: **Otomatik Eşleştirme** işlemini asılları ekledikten sonra yeniden çalıştırın.
- **Seçili dosya** satırındaki seçenekler: **Yerel DDS seç...** ve **Arşiv DDS seç...** seçenekleriyle bir değiştirmeye bir asıl dosya atayın.

Eksik veya belirsiz asılları seçin, bir paket profili belirleyin ve sıkıştırılmamış bir değiştirme paketi oluşturun.

> [!NOTE]
> İçe aktarılan dosyalar düzenleyicide açılmaz.

**Düzenleyicide Aç** tek bir dokuyu isteyerek açar ve mevcut düzenlemeleri paket oluşturmak için kullanılabilir kalır.

<a id="texture_recolor"></a>

### Dokular: Yeniden renklendir

- **Dokular > Yeniden renklendir** sıkıştırılmamış bir mod klasörü veya ZIP kabul eder.
- Hedefleri ortak varlık listesinde görünür.

1. Bir şablon ve hedefler seçin, ortak tuvalde renk işlemini önizleyin ve gerektiğinde düzenlenebilir dokuları **Düzenle**’de açın.

- Geçerli belge düzenlemeleri renk değiştirme önizlemelerinde ve dışa aktarımlarında kullanılır.
- Malzeme rengi hedefleri yan dosya kimliklerini korur.

1. Kullanın **İncele ve dışa aktar > Renk değiştirme paketi** ile yönetici profillerini ve çıktıyı seçin.

- Kaynaklar değişmez; başarısız işler önceki çıktıyı korur.

<a id="compare_review"></a>

### İncele ve dışa aktar

**İncele ve dışa aktar** seçili varlıkları ve belgenin geçerli durumunu kullanır.

- **Düzenlenmiş doku**: DDS veya PNG dışa aktarın ya da katmanlı projeyi kaydedin.
- **Değiştirme eşleşmeleri**: klasör içe aktarmak, orijinalleri eşleştirmek ve paket oluşturmak için Değiştir sekmesini açar. Belirsiz eşleşmeleri açıkça seçin.
- **Renk değiştirme paketi**: geçerli renk değiştirme şablonu için bir yönetici profili ve çıktı konumu seçin.
- **Paketin çözünürlüğünü artır**: toplu işlem ilerlemesini ve çıktı ayarlarını inceleyin.

- Ortak tuval özgün ve bölünmüş görünümler sunar.

1. Mod değiştirirken dışa aktarma sonuçları kullanılabilir kalır; başarısız veya iptal edilen toplu işler önceki kullanılabilir çıktıyı korur.

<a id="workflow_profiles"></a>

### İş Akışı Profilleri

<details>
<summary>İş Akışı Profilleri</summary>

- **İş Akışı Profilleri** yeniden kullanılabilir adlandırılmış geçersiz kılma kümeleridir.
- Sıralı kurallara göre atanırlar ve yalnızca doldurduğunuz alanları geçersiz kılarlar.
- Boş alanlar mevcut genel iş akışı ayarlarını devralır.

#### Seçili Profil alanları

- **Ad**: kurallar tablosunda kullanılan görünen ad ve eşleşen dosyalar tablosu.
- **Eylem**: dosyaları eşleştirmek için tek bir eylem modunu zorunlu kılar. `Planlayıcıyı Devralın` planlayıcının karar vermesine izin verir; `Ölçeklendirmeyi Yükselt, Sonra Yeniden Oluştur`, `PNG'den Yeniden Oluşturma`, `Orijinali Koru`, ve `Atla` bu sonucu zorlayın.
- **DDS Formatı / DDS Boyutu / Mipmap'ler**: dosya eşleştirildikten sonra uygulanan isteğe bağlı DDS çıktı geçersiz kılmaları.
- **Doğrudan NCNN Modeli / Ölçek / Döşeme / Ekstra Bağımsız Değişkenler / Sonradan Düzeltme**: isteğe bağlı dosya başına doğrudan NCNN geçersiz kılmaları. Bunlar yalnızca seçilen arka uç doğrudan olduğunda önemlidir **Real-ESRGAN NCNN**.

#### Başlangıç profilleri

- **Başlangıç Rengi / Albedo**: görünür renk stili dokular için toplu ölçek büyütme temel çizgisi.
- **Başlangıç Normali**: normal haritalar için ilk korunan taban çizgisi.
- **Başlangıç Yüksekliği / Yer Değiştirme**: skaler yükseklik/yer değiştirme haritaları için ilk korunan taban çizgisi.
- **Başlangıç Speküler**: ayna benzeri skaler maskeler için ilk koruma taban çizgisi.

- Başlatıcıların evrensel "en iyi" yanıtlar değil, mantıklı varsayılanlar olması amaçlanmıştır.
- Bir dosya ailesinin gerçekten yeniden oluşturma veya doğrudan NCNN'ye aktarılması gerekiyorsa, başlatıcıyı kopyalayın ve daha agresif bir türev yapın.

</details>

<a id="workflow_rules"></a>

### Sıralı Kurallar

<details>
<summary>Sıralı Kurallar</summary>

- **Sıralı Kurallar** isteğe bağlı arka uçlarla yukarıdan aşağıya doğru değerlendirilir **son eşleşme geçerli olur**.
- Tam yol kuralları ve glob kuralları aynı listeyi paylaşır.

#### Seçili Kural alanları

- **Etkin**: devre dışı bırakılan kurallar listede kalır ancak göz ardı edilir.
- **Eşleşme**: `Glob deseni` temel ad veya göreceli yol modelleriyle eşleşir; `Tam Yol` tam bir göreli yolu hedefler.
- **Desen**: eşleşecek genel veya tam göreli yol.
- **İş Akışı Profili**: yukarıdaki yeniden kullanılabilir iş akışı profillerinden birini atar.
- **Anlamsal**: isteğe bağlı manüel anlamsal geçersiz kılma, örneğin `normal:normal` veya `height:displacement`.
- **Planlayıcı Profili**: tercih edilen sıkıştırma, renk alanı ve koruma davranışı gibi planlayıcı varsayımlarını değiştiren isteğe bağlı işleme profilini geçersiz kılma. Bkz. [Planlayıcı Profilleri](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#workflow_planner_profiles).
- **Renk alanı**: isteğe bağlı kural düzeyinde renk alanı geçersiz kılma.
- **Alfa Politikası**: isteğe bağlı kural düzeyinde alfa işlemeyi geçersiz kılma.
- **Planlayıcı Yolu**: planlayıcıya hangi ara rotayı tercih edeceğini söyleyen isteğe bağlı yol geçersiz kılma. Bkz. [Planlayıcı Yolları](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#workflow_planner_paths).

#### Not yazma

- Geniş aile kurallarını en üste, tek seferlik tam yol düzeltmelerini de en alta yakın bir yere yerleştirin.
- Kullanın: [Eşleşen Dosyalar](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#workflow_matched_files) tablo.
- Emin değilseniz, sonucu inceleyin **Önizleme Politikası** çalıştırmadan önce **Başlat**.

</details>

<a id="workflow_matched_files"></a>

### Eşleşen Dosyalar

<details>
<summary>Eşleşen Dosyalar</summary>

**Eşleşen Dosyalar** geçerli iş akışı eşleşme kümesi için canlı bir tablodur: altındaki DDS dosyaları **Orijinal DDS kökü** geçerli klasör/dosya filtresiyle de eşleşenler.

#### Sütunlar

- **Yol**: geçerli Orijinal DDS kökü içindeki göreli yol.
- **Anlamsal**: geçerli çıkarımlı veya geçersiz kılınan semantik tür/alt tür.
- **Kural**: eşleşen son sıralı kural.
- **İş akışı**: varsa, atanan iş akışı profili.
- **DDS Çıktısı**: etkili DDS çıktısı geçersiz kılma özeti.
- **NCNN**: söz konusu dosya için etkili doğrudan NCNN özeti.
- **Eylem**: planlayıcı, kural, profil, arka uç ve güvenlik mantığı birleştirildikten sonra planlanan nihai eylem.

- **Profil Ata** seçili satırlar için yeni tam yol kuralları oluşturur.
- Sıralı kurallar son maçta galibiyetler olduğundan, bu tek seferlik atama kuralları geçerli kural listesinin sonuna eklenir.

</details>

<a id="dds_output"></a>

### DDS Çıktısı ve Hazırlama

<details>
<summary>DDS Çıktısı ve Hazırlama</summary>

> **ℹ️ Bilgi**
>
> **DDS Çıktısı** iş akışı profili almayan dosyalar için genel yeniden oluşturma varsayılanlarını tanımlar geçersiz kıl.

- **Biçim**: orijinal DDS ile eşleştirin veya desteklenen bir yerel DDS biçimini zorunlu kılın.
- **Boyut**: PNG boyutuna, orijinal DDS boyutuna veya özel bir boyuta yeniden oluşturun.
- **Mipmap'ler**: orijinal sayımı koruyun, tam zincir oluşturun, tek bir mip kullanın veya özel bir sayımı zorlayın.
- **DDS aşamalandırma**: ölçeklendirme arka ucuyla etkinleştirildiğinde, uygulama önce eşleşen DDS dosyalarını arka uç çalıştırılmadan önce bir hazırlama PNG köküne dönüştürür.

- İş akışı profilleri bunları dosya başına geçersiz kılabilir.
- Bu nedenle DDS Çıktısı, her zaman nihai sonuç olarak değil, genel varsayılan katman olarak düşünülmelidir.

</details>

<a id="upscaling_backends"></a>

### Ölçeklendirme ve Arka Uçlar

<details>
<summary>Ölçeklendirme ve Arka Uçlar</summary>

Uygulama, **Yükseltme**.

- **Devre dışı**: üst düzey arka uç yok. İş akışı, mevcut PNG girişlerinden DDS'yi hâlâ yeniden oluşturabilir.
- **Real-ESRGAN NCNN**: genel model, ölçek, döşeme, ekstra bağımsız değişkenler, yeniden deneme/geri dönüş davranışı ve isteğe bağlı sonradan düzeltme içeren doğrudan uygulama içi arka uç.
- **chaiNNer**: harici zincir tabanlı arka uç. Zincir gerçekte ne olduğuna dair gerçeğin kaynağı olmaya devam ediyor.

#### Önemli notlar

- Dosya başına doğrudan NCNN geçersiz kılmaları yalnızca seçilen arka uç doğrudan olduğunda uygulanır **Real-ESRGAN NCNN**.
- Otomatik doku kuralları ve planlayıcı davranışı, üst sınıf bir arka uç etkinleştirildiğinde bile hala önemlidir.
- **Çalıştırma Özeti** Geçerli kaynaklar, arka uç, doku ön ayarı ve dışa aktarma davranışı için salt okunur ön kontrol görünümüdür.
- **Önizleme Politikası** Geçerli iş akışı eşleşme seti için dosya başına plan görünümüdür.

</details>

<a id="workflow_planner_profiles"></a>

### Planlayıcı Profilleri

<details>
<summary>Planlayıcı Profilleri</summary>

- **Planlayıcı Profili** planlayıcı tarafından kullanılan düşük düzeyli bir işleme profilidir.
- Tercih edilen doku formatını, renk alanını, alfa politikasını, mip ipucunu, izin verilen yol türlerini ve ilk koruma davranışını etkiler.

- `color_default`: görünür renk dokuları. sRGB uyumlu renk işlemeyi ve renk stili mip işlemini tercih eder.
- `color_cutout_alpha`: alfa kapsamının daha dikkatli korunması gereken yerlerde kesme alfalı görünür dokular.
- `ui_alpha`: alfa ile kullanıcı arayüzü tarzı görünür dokular.
- `normal_bc5`: normal haritalar. Doğrusal, BC5 odaklı, öncelikli koruma.
- `scalar_bc4`: genel tek kanallı skaler/maske verileri. Doğrusal, BC4 odaklı, öncelikli koruma.
- `scalar_high_precision_bc4`: genel görünür PNG yolu yerine yüksek hassasiyetli teknik yolu kullanabilen uygun skaler teknik haritalar.
- `packed_mask_preserve_layout`: paketlenmiş kanal maskeleri ve yanıt haritaları. Kanal kaymasını önlemek için önce koru.
- `premultiplied_alpha_review_required`: manuel olarak incelenmesi gereken önceden çoğaltılmış alfa içeriği.
- `float_or_vector_preserve_only`: kayan nokta, vektör veya yalnızca korunması gereken diğer hassas duyarlı teknik veriler.

Uygulamada, kullanıcıya yönelik toplu davranış için iş akışı profillerini kullanın ve planlayıcı profillerini yalnızca eşleşen bir dosya veya dosya ailesi için planlayıcının teknik varsayımlarını özellikle değiştirmeniz gerektiğinde kullanın.

</details>

<a id="workflow_planner_paths"></a>

### Planlayıcı Yolları

<details>
<summary>Planlayıcı Yolları</summary>

**Planlayıcı Yolu** planlayıcının eşleşen bir dosya için tercih etmesi gereken ara rotayı seçer.

- `visible_color_png_path`: Görünür renk PNG yolu: renk benzeri dokular için genel 8 bitlik ara görüntüler.
- `technical_preserve_path`: Teknik koruma yolu: mevcut iş akışı bu doku için güvenilir sayılmadığından özgün DDS'yi değiştirmeden korur.
- `technical_high_precision_path`: Teknik yüksek hassasiyet yolu: uygun skaler teknik dokularda genel görünür renk yolu yerine yüksek bit derinlikli ara PNG verisi kullanır.

#### Arka uç davranışı

- **Arka uç devre dışı bırakıldı**: görünür renkli yol mevcut PNG girişlerinden yeniden oluşturulur. Yüksek hassasiyetli yol, mevcut olması durumunda geçerli yüksek bit derinliğine sahip PNG verilerinden yeniden oluşturulabilir.
- **Doğrudan Gerçek-ESRGAN NCNN**: görünür renk yolu desteklenir. Yüksek hassasiyetli teknik yol mevcut dilimde desteklenmemektedir, bu nedenle bu yol seçildiğinde davranış kazanımlarını koruyun.
- **chaiNNer**: geçerli dilimde yalnızca görünür renk yoluna güvenilir. Teknik koruma/yüksek hassasiyetli yollar öncelikli olarak korunur.

1. Planlayıcı yolu geçersiz kılmalarını dikkatli bir şekilde kullanın.

- Teknik dokuları zorlamak `visible_color_png_path` kasıtlı olarak daha yüksek riskli bir seçim olarak kabul edilir.

</details>

#### Referanslar

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/texture_workflow/README.md)
- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/replace_assistant/README.md)

[↑ İçerik](#contents)

---

<a id="guide-mod-management"></a>

## Mod yönetimi

<details>
<summary>Dokümantasyon Dizini</summary>

- [Mod yönetimi](#mod_management)
- [Retrofit/Repackage](#mod_package_retrofit)
- [Mod Paketleme ve Çıktı](#mod_packaging)

</details>

<a id="mod_management"></a>

### Mod yönetimi

- DMM (Definitive Mod Manager), CDMW'nin öğelerini oyuna yükler.
- Mod yönetimi .cdmw öğe paketlerinin bir listesini tutar ve bunları tek bir mod olarak DMM'ye gönderir.

1. Modlar'da Öğe paketleri ekle'yi seçin ve .cdmw dosyalarını seçin.
1. Gönderilecek paketleri seçin ya da tümünü göndermek için hiçbirini seçmeyin ve **DMM'ye gönder**'i seçin. İlk seferde, CDMW bulamazsa DMM'nin klasörünü, yani DMM.exe'nin bulunduğu klasörü seçin.
1. DMM'de CDMW items adlı modu etkinleştirin, Mount'a tıklayın ve oyunu DMM'den başlatın.

- .cdmw uzantısı kullanılmaya başlanmadan önce kaydedilen paketler .cditem ile biter.
- Bu paketler yüklenmeye devam eder ve dönüştürme gerektirmez.

- Yeniden göndermek CDMW items'ı değiştirir.

1. Tüm CDMW öğelerinizi bu tek modda tutun: bir DMM modu öğe ve mağaza tablolarının tamamını içerir; bu yüzden böyle iki mod birbirinin öğelerinin yerini alır.

- Her öğe bir gönderimden diğerine kimliğini korur, böylece kayıtlar öğelerini yeniden bulur; CDMW kimlikleri oyun klasöründeki .cdmw klasörüne kaydeder.

Bir oyun güncellemesinden sonra öğeleri yeniden gönderin.

> [!NOTE]
> Uyumsuz bir oyun bağımlılığı nedeniyle reddedilen bir paketin önce Yeni öğe oluştur'da güncellenmesi gerekir.

Öğe veya mağaza tablolarını değiştiren bir DMM modu CDMW'nin öğelerini gizleyebilir.

<a id="mod_package_retrofit"></a>

### Retrofit/Repackage

- Modları mod yöneticileri arasında dönüştürme artık sunulmuyor.
- Ekim 2026 DLC güncellemesinden bu yana CDMW modları yalnızca DMM (Definitive Mod Manager) için yazar; yeni öğeleri ayrıca .cdmw paketleri olarak da yazar.

<a id="mod_packaging"></a>

### Mod Paketleme ve Çıktı

- **Mod Oluştur**, DMM (Definitive Mod Manager) için ayrı dosya paketleri yazar.
- Ekim 2026 DLC güncellemesinden sonra diğer mod yöneticileri desteklenmez.

Uygulama, normal iş akışı çıktısını ve moda hazır paketlemeyi ayrı tutar, böylece sonuçları bir mod yöneticisine yerleştirmeden önce inceleyebilirsiniz.

- **Çıktı kökü** Doku İş Akışı için normal DDS sonuç klasörü altında tarar.
- **Moda hazır dışa aktarma** paket önekiyle birlikte ayrı dosyalı bir ağaç yazar: `manifest.json` ve bu dışa aktarma modu etkinleştirildiğinde isteğe bağlı yönetici meta verilerini onaylayın.
- **Hedef Mod Yöneticileri**: paketler DMM için yazılır. Mesh, doku ve yeni öğe paketlerinin düzenleri ve uyumluluk sınırları farklıdır. Oluşturulan klasör yapısını ve tanım dosyalarını koruyun; başka bir iş akışının üstveri kurallarını kopyalamayın.
- **Doku Değiştirici** düzenlenen dosyadan başladığı ve eşleştirildiği için tek seferlik moda hazır doku çıktısı için genellikle en temiz yoldur. orijinal.
- **Arşiv Tarayıcısı** yama iş akışları, uygulandığı yerde yedekleme/geri yükleme desteğiyle açık ve onaylanmış işlemlerdir. Bunlar sıradan göz atmanın parçası değildir.

Önerilen uygulama: bir inceleme klasörü oluşturun, Karşılaştırma'da veya harici bir görüntüleyicide inceleyin, ardından mod yöneticinizi kopyalayın veya mod için hazır olan son klasöre yönlendirin.

#### Referanslar

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/README.md#output-review-and-mod-management)

[↑ İçerik](#contents)

---

<a id="guide-independent-item-packages"></a>

## Bağımsız öğeler

1. Oyuncunun göreceği şeyler için görünen adı ve açıklamayı kullanın.

- Otomatik teknik tanımlayıcılar bilinen çakışmaları önler; Manuel gelişmiş bir seçimdir.
- Mod klasörü adını değiştirmek öğenin kimliğini değil, paket üstverisini değiştirir.
- Mevcut bağımsız paketi güncellerken seçili paket kimliği açıkça korunmalıdır.

1. **Mevcut moda ekle**, seçilen paketi genişletir.
1. Dışa aktarmadan önce dahil edilen eşyaları ve dosyaları inceleyin.

- Öğe paketi · .cdmw, öğenin kimliğini koruyan taşınabilir bir paket yazar.

1. Paketi Mod yönetimindeki Modlar sayfasında ekleyin ve **DMM'ye gönder**'i seçin; DMM onu oyuna yükler.

#### Referanslar

- [INDEPENDENT_ITEMS.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/INDEPENDENT_ITEMS.md)
- [VIRTUAL_LOADER.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/VIRTUAL_LOADER.md)
- [INDEPENDENT_TEXTURES.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/INDEPENDENT_TEXTURES.md)

[↑ İçerik](#contents)

---

<a id="guide-translations-and-text-search"></a>

## Çeviriler / Metin Arama

<details>
<summary>Dokümantasyon Dizini</summary>

- [Çeviriler](#translation_studio)
- [Metin Arama](#text_search)

</details>

<a id="translation_studio"></a>

### Çeviriler

- **Çeviriler** , aranabilir `.paloc` tablolar.
- Düzenlemeler dışa aktarılana kadar ayrı kalırken, bir çalışma dili ve bir isteğe bağlı referans dili görünümde tutar.

1. Oyun kurulumu olmadan mevcut .paloc dosyalarını açın veya güncel dil tablolarını yüklemek için yapılandırılmış oyun klasörünü kullanın.

- Dışa aktarma, her tablonun özgün arşiv yolunu korur ve başarısız olursa mevcut paketi değiştirmez.

- Bir dil ve isteğe bağlı referans seçin, yükleyin, ardından anahtar kelimeler ve metin arayın veya gruba göre filtreleyin.
- Düzenlemek için Metin sütununa çift tıklayın. Vurgulama, orijinal metin ipuçları, **Satırı geri al**, **Yalnızca düzenlendi**, ve **Tümünü sıfırla** değişiklik kümesini açık tutmak için.
- İsteğe bağlı, kendi ayarlarından erişilebilen, kendi anahtarınızı kullanarak yapılan yapay zeka çevirisi mevcuttur; normal manuel düzenleme için bu gerekli değildir.
- Dışa Aktarma, düzenlenmiş dili seçilen desteklenen yönetici için bir mod olarak yazar. Gönderilen arşiv tablosu normal düzenleme ile değiştirilmez.

<a id="text_search"></a>

### Metin Arama

**Metin Arama** metin benzeri varlıklar arasında arşiv veya dağınık dosya araması içindir, örneğin: `.xml`, `.json`, `.cfg`, `.lua`ve benzer formatlar.

- Önizleme ve söz dizimi renkli eşleşme bağlamıyla arama yapın.
- Arşiv verilerine veya ayrı dosyalı klasörlere karşı çalışın.
- Yol filtresi alanında düz metin yolun herhangi bir yerinde eşleşir. \* veya ? joker karakterleriyle \*.xml dosya adlarıyla, object/\* ise o klasörle her derinlikte eşleşir.
- Normal ifade açıkken ^ ve $ her satırın başını ve sonunu belirtir.
- Klasör yapısını korurken eşleşen sonuçları dışa aktarın.

#### Referanslar

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/text_search/README.md)

[↑ İçerik](#contents)

---

<a id="guide-formats-and-research"></a>

## Format Gezgini / Araştırma

<details>
<summary>Dokümantasyon Dizini</summary>

- [Format Gezgini](#format_explorer)
- [Araştırma](#research)

</details>

<a id="format_explorer"></a>

### Format Gezgini

**Format Gezgini** , bir oyun formatının ne olduğunu, mevcut derlemenin ne kadarını okuyabileceğini veya yazabileceğini ve hangi Workbench aracının desteklenen düzenleme yoluna sahip olduğunu yanıtlar.

- Uzantı ve alana göre arama yapın veya filtreleyin ya da yalnızca şu anda düzenlenebilir olan biçimleri gösterin.
- Bir durum rengini kanıt olarak ele almak yerine, kanıtlarını ve kalan sınırlamalarını okumak için bir satır seçin.
- Araç bağlantıları, doğrudan ait oldukları çalışma alanına yönlendirir. Veriler, proje kod çözme raporuyla aynı yetenek bildiriminden gelir, bu nedenle iki yüzey tek bir doğruluk kaynağını paylaşır.

<a id="research"></a>

### Araştırma

Varlık Araştırması, Arşiv Tarayıcısı'nın geçerli görünümündeki dokuları inceler: setlere nasıl gruplandıklarını, her dokunun türünü, onlara neyin işaret ettiğini ve yeniden oluşturduğunuz dokuların asıllarıyla nasıl karşılaştırıldığını gösterir.

> [!NOTE]
> Yalnızca arşivleri okur, oyun dosyalarını değiştirmez.

1. Arşivleri Arşiv Tarayıcısı'nda yükleyin ve incelemek istediğiniz dosyalara göre filtreleyin.
1. Yardımcı Araçlar altında Varlık Araştırması'nı açın ve **Araştırmayı Yenile**'ye tıklayın. Doku Setleri, Sınıflandırma İncelemesi, Isı haritası ve Doku Analizi yeniden yenileyene kadar bu anlık görüntüyü gösterir; Referanslar geçerli arşivde arama yapar, Kullanıcı Arayüzü Kısıtlamaları ise kendi taramasını kullanır.
1. Sekme satırından bir sayfa seçin. Çoğu sayfada sağdaki Arşiv Dosyaları paneli aynı dosyaları listeler; önizlemek için birini seçin. Sınıflandırma İncelemesi ve Doku Analizi ise orada kendi ayrıntılarını gösterir.

| Sayfa | Ne gösterir | Ne yapmalı |
| --- | --- | --- |
| Doku Setleri | Setlere gruplanmış ilişkili dokular ve her dokuya verilen tür. | Bir set seçin ve dokularını ve yan dosyalarını birlikte çıkarmak için **Seçilen Seti Çıkart**'a tıklayın. |
| Sınıflandırma İncelemesi | Güvenle sınıflandırılamayan dokular; önizleme ve her önerinin gerekçesiyle birlikte. | Bir etiket seçin. Şuraya kaydet altında bu dosyayı, bu ailedeki bilinmeyen dosyaları veya seçilen ailelerdeki bilinmeyen dosyaları seçin. Şuradan kaldır, kaydedilmiş etiketleri yeniden siler. |
| Referanslar | Bir dokuya işaret eden malzemeler, yan dosyalar ve XML dosyaları ya da bir malzemenin kullandığı dokular. | Arşiv Dosyaları'nda **Referansları Bul**'a tıklayın veya bir dosyaya çift tıklayın. Bir arşiv yolu yazıp Çöz'e de tıklayabilirsiniz. |
| Kullanıcı Arayüzü Kısıtlamaları | Ekran boyutu oyunun arayüz XML'indeki bir GetRect kutusuyla sabitlenmiş arayüz dokuları. | **Kullanıcı Arayüzü Doğru Referanslarını Tara**'ya tıklayın. Böyle bir dokuyu tek başına büyütmek onu oyunda büyütmez. |
| Isı haritası | Dokuların yoğunlaştığı yerler; sistem alanı, klasör ve pakete göre sıralanır. | Örnek yolları görmek için imleci bir satırın üzerine getirin. |
| Doku Analizi | Yeniden oluşturduğunuz dokuların mip zincirleri, normal haritaları ve bellek bütçesinin asıllarıyla karşılaştırması. | Dokular'da hem asılların hem de yeniden oluşturduğunuz dokuların DDS klasörlerini ayarlayın, ardından yenileyin. Ayrıntılar için bir satır seçin veya raporu CSV ya da JSON olarak dışa aktarın. |
| Notlar | Arşiv dosyaları, Metin Arama sonuçları veya karşılaştırılan dosyalar için kendi notlarınız ve etiketleriniz. | Bir hedef seçin, notu yazın ve **Notu Kaydet**'e tıklayın. Notlar EXE dosyasının yanında saklanır. |

- Kaydedilen etiketler bu bilgisayarda kalır.
- Sonraki taramalar ve derleme sırasında kullanılan doku ilkeleri bunları yeniden kullanır.

> [!WARNING]
> - Doku türleri ve referanslar dosya adlarından, yollardan ve yan dosyalardan gelir.
> - Bunları incelenecek ipuçları olarak görün, oyunun bir dokuyu nasıl kullandığının kanıtı olarak değil.

#### Referanslar

- [crimson-desert-research.md](https://github.com/Ratty123/CDMW-Full/blob/main/docs/crimson-desert-research.md)
- [archive_content_capabilities.v1.json](https://github.com/Ratty123/CDMW-Full/blob/main/schemas/archive_content_capabilities.v1.json)

[↑ İçerik](#contents)

---

<a id="guide-settings-and-profiles"></a>

## Profil ve Ayarlar

<details>
<summary>Dokümantasyon Dizini</summary>

- [Profil ve Ayarlar](#profile_settings)
- [Pencere ve Düzen](#window_layout)
- [Ayarlar, Dosyalar ve Bağımlılıklar](#settings_files)

</details>

<a id="profile_settings"></a>

### Profil ve Ayarlar

- **Profil > Profili Dışa Aktar** hem iş akışı yapılandırmasını hem de tam ayarların anlık görüntüsünü yazar.
- Geçerli profiller yolları, iş akışı kurallarını/profillerini, mod paketi meta verilerini, geçerli Arşiv Tarayıcısı kontrollerini, görünümü, dili, başlangıç ​​geri yüklemesini, performansı, arşiv önbelleği/dizin oluşturma tercihlerini, 3B önizleme grafik kontrollerini, Doku Değiştirici seçeneklerini, Doku Düzenleyici fırça/araç tercihlerini, güvenlik istemlerini ve kaydedilen pencere geometrisini içerir.

- Uygulama profili, her sekme için ayrı bir profil değil, uygulama çapında tek bir anlık görüntüdür. Tek bir profil dosyasında araca özel tercihler ve ayrık pencere düzeni bulunur.
- **Profili İçe Aktar** önce iş akışı yapılandırmasını geri yükler, ardından yeniden yükler uygulama ayarlarını canlı **Ayarlar**, Doku Değiştirici ve Doku Düzenleyici kontrollerine kaydedin.
- İçe aktarma, ne yapılandırma alanları ne de ayarların anlık görüntüsünü taşıyan bir dosyayı kabul etmek ve kurulumunuzu sessizce varsayılan ayarlara sıfırlamak yerine reddeder. Ayarların anlık görüntüsü boş olan bir profil, saklanan ayarları temizlemek yerine onları olduğu gibi bırakır.
- Profiller açık arşivleri, etkin belgeleri veya sekme başına proje oturumlarını kaydetmez.
- **Tanıları Dışa Aktar** aynı profil yükünün yanı sıra günlükleri, önbellek özetlerini, zincir analizini, mümkün olduğunda kilitlenme bağlamını, yapıştırılmaya hazır bir sorun özetini, README'yi, lisansı ve üçüncü taraf bildirimlerini içerir. Raporlar, siz onları dışa aktarana ve paylaşana kadar yerel kalır.

Ayarların sol listesindeki beş sayfa şunlardır: **Kurulum**, **Genel**, **Yollar**, **Performans**, ve **Görünüm**.

- **Ayarlar / Kurulum** çalışma alanı başlatmayı, harici araç algılamayı ve varlık oluşturma yardımcılarının durumunu içerir.
- **Ayarlar / Genel** arşivleri otomatik yükleme, önbellek tercihi, son sekmeyi geri yükleme, temizleme onayları, tanılama bağlamı, ayrıntılı Arşiv Tarayıcısı günlükleri ve doğrudan profil içe veya dışa aktarmayı birleştirir. Arşiv filtreleri uygulama açıldığında kısıtlamasız başlar.
- **Ayarlar / Yollar** iş akışı köklerini, arşiv konumlarını, oyun veya paket köklerini ve çıkarma köklerini içerir.
- **Ayarlar / Performans** iş yükü ön ayarlarını, arşiv listesi toplu işlemlerini/yerel yardımcı kullanımını, isteğe bağlı DDS ile ilgili dosya indekslemeyi, önizleme önbelleklerini ve Önizleme paketini önbelleğe almayı kontrol eder.
- **Ayarlar / Görünüm** düzeni, paylaşılan temayı, bölme boyutlarının hatırlanmasını, 14 yerleşik uygulama dilinin tümünü ve içe aktarılan özel dil dosyalarını, yazı tiplerini, yoğunluğu, günlük ve önizleme renklerini ve 3B grafik varsayılanlarını yönetir. **Önizleme Ayarları...** mevcut tam önizleme ayarları penceresini açar ve aynı canlı denetimleri ve kayıtlı değerleri yeniden kullanır.

- Dil dışa aktarma, İngilizce anahtarlar ve çevrilmiş değerler içeren bir JSON dosyası yazar.

1. Anahtarları değiştirmeden tutun, yalnızca değerleri düzenleyin ve ardından dosyayı **Ayarlar** / Görünüm'den içe aktarın.

<a id="window_layout"></a>

### Pencere ve Düzen

1. **Ayarlar** > Görünüm > Düzen bölümünde Kompakt veya Klasik seçeneğini seçin, ardından yeniden başlatın.

Varsayılan düzen Kompakt’tır; kaydettiğiniz düzen seçimi korunur.

“Kompakt” düzeninde, topluluk davetini varsayılan tarayıcınızda açmak için kenar çubuğunda “Yardım” üzerindeki Discord’u seçin.

<a id="settings_files"></a>

### Ayarlar, Dosyalar ve Bağımlılıklar

Uygulama, yerel ayarlarını ve arşiv önbelleğini yürütülebilir dosyanın veya yerel kaynak kontrolünün yanında saklar.

- Windows taşınabilir yürütülebilir dosyasının adı CDMW.exe’dir.
- Sürümü Hakkında bölümünden veya Windows dosya özelliklerinden kontrol edebilirsiniz; ayar dosyasının adı CrimsonDesertModWorkbench.cfg olarak kalır.

- **Yapılandırma dosyası**: `CrimsonDesertModWorkbench.cfg`
- **Arşiv önbelleği**: `workspace/cache`
- **README**: `README.md`
- **Lisans**: `LICENSE`
- **Üçüncü taraf bildirimleri**: `THIRD_PARTY_NOTICES.md`

#### Harici gereksinimler

- **cd-texture-dx.exe** DDS önizlemesi, DDS'den PNG'ye dönüştürme, karşılaştırma önizlemesi ve DDS'yi yeniden oluşturma için paketlenir ve gereklidir.
- **Real-ESRGAN NCNN** ve **chaiNNer** isteğe bağlı arka uçlardır.

#### Referanslar

- [Microsoft DirectXTex projesi](https://github.com/microsoft/DirectXTex)
- [chaiNNer indirme sayfası](https://chainner.app/download/)
- [Gerçek-ESRGAN NCNN Vulkan](https://github.com/xinntao/Real-ESRGAN-ncnn-vulkan)
- [Kızıl Çöl Paket Açıcı](https://www.nexusmods.com/crimsondesert/mods/62)

[↑ İçerik](#contents)

---

<a id="guide-troubleshooting-and-reporting"></a>

## Sorun Giderme ve Sınırlamalar

<a id="troubleshooting"></a>

- **Yerel DDS yardımcısı eksik**: DDS önizlemesi ve yeniden oluşturma durağı açık bir yerel arka uç hatası. Şunları kontrol edin: `cd-texture-dx.exe` uygulamanın yanında paketlenmiştir.
- **NCNN modelleri eksik**: doğrudan NCNN, geçerli bir yürütülebilir dosya ve eşleştirme gerektirir `.param` / `.bin` modeller.
- **Eşleşen PNG çıktısı yok**: seçilen arka uç kullanılabilir bir PNG çıktısı üretmiyorsa, DDS yeniden oluşturmanın dönüştürülecek hiçbir şeyi yoktur.
- **Yanlış zincir yolları**: sabit kodlanmış zincir yolları, zincirin yanlış dizinden okunmasına veya yanlış dizine yazılmasına neden olabilir.
- **Parlaklık veya ayrıntı kayması**: çıktıları dikkatlice karşılaştırın, başka bir modeli test edin veya doğrudan NCNN post düzeltmeyi değiştirin.
- **Arşiv önizleme sınırları**: alışılmadık DDS düzenleri ve çok büyük arşiv taramaları hâlâ en iyi çaba gerektiren durumlardır.
- **Teknik dokular**: ilk koruma işlemi normaller, maskeler, paketlenmiş kanallar, vektörler ve diğer hassas duyarlı haritalar için hala daha güvenli varsayılandır.

<a id="dds-raw-preview"></a>

### DDS önizlemesi yerine ham baytlar

`Showing raw stored bytes because the decoded preview path failed.`

- Arşiv Tarayıcısı’nda DDS girdilerinin normal önizleme kod çözümü başarısız olduğunda bu uyarı görünebilir.
- CDMW, kodu çözülmüş görüntü yerine arşivde depolanan baytları gösterir.

> [!NOTE]
> Bu, alternatif gösterime geçildiğini belirten bir uyarıdır; numaralı bir hata kodu değildir ve tek başına DDS dosyasının bozuk olduğunu kanıtlamaz.

1. Seçili girdi için Ayrıntılar’ı açın.
1. İki noktadan sonraki metin dâhil hata satırının tamamını kopyalayın. `Decoded preview failed: ...`
1. Raporunuza arşiv girdisinin tam yolunu, paketi, CDMW sürümünü ve uyarıyı tetikleyen işlemi ekleyin.

Asıl hata arşivin açılması, kısmi DDS’nin yeniden oluşturulması veya yerel DDS yardımcısıyla ilgili olabilir.

> [!NOTE]
> Sonraki adımı bu hataya göre seçin; bu alternatif gösterim uyarısı her duruma uyan tek bir çözüm belirtmez.

`Readable strings from the first 128.0 KB of binary data:`

Bunlar ikili verilerde bulunan yazdırılabilir parçalardır; kod çözme hatası değildir.

> [!NOTE]
> Anlamsız karakter dizileri nedeni belirlemez.

`String scan truncated to keep the preview responsive.`

Önizlemenin yanıt vermeye devam etmesi için tarama ilk 128 KB’den sonra durur.

> [!NOTE]
> Bu, DDS dosyasının kendisinin kesilmiş olduğu anlamına gelmez.

Adlandırılmış hata ve uyarıları şu bölümde arayın: [Hata Kodu Kitaplığı](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#error_code_library).

### Sorun Bildir

- **Sorun Bildir**, kenar çubuğunda Beni Destekle altında ve ayrıca Yardım içinde bulunur.
- Kurulu sürümü, tam işlemi, yeniden üretme adımlarını, beklenen ve gerçekleşen sonucu ve ilgili oyun veya yönetici ayarlarını ekleyin.
- Göndermeden önce tanılama taslağını ve ekran görüntülerini hazırlayıp inceleyin.
- Raporlar ayrı bir özel gelen kutusuna gider; kanıt bağlantılarını gizli tutun.

#### Referanslar

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#privacy-and-support)
- [SECURITY.md](https://github.com/Ratty123/CDMW-Full/blob/main/SECURITY.md)

[↑ İçerik](#contents)

---

<a id="guide-error-code-library"></a>

## Hata Kodu Kitaplığı

<details>
<summary>Dokümantasyon Dizini</summary>

- [Hata Kodu Kitaplığı](#error_code_library)
- [Arşiv hata iletileri](#error_messages_archive)
- [Dosya biçimi hata iletileri](#error_messages_formats)
- [Ağ ve düzenleme hata iletileri](#error_messages_mesh)
- [Malzeme hata iletileri](#error_messages_materials)
- [Doku hata iletileri](#error_messages_textures)
- [Öğe oluşturma hata iletileri](#error_messages_items)
- [Yerleştirme ve animasyon hata iletileri](#error_messages_placement)
- [Paket ve kurtarma hata iletileri](#error_messages_packages)
- [Bağımsız öğe ve yükleyici hata iletileri](#error_messages_independent)
- [Çeviri ve sağlayıcı hata iletileri](#error_messages_translations)
- [Ayar ve başlangıç hata iletileri](#error_messages_settings)
- [Yakalama ve araştırma hata iletileri](#error_messages_capture)
- [Diğer uygulama hata iletileri](#error_messages_other)
- [Windows ve dış araç hataları](#external_errors)

</details>

<a id="error_code_library"></a>

### Hata Kodu Kitaplığı

GitHub bir sayfada gösterilebilecek metin miktarını sınırladığı için tam ileti dizini bu Wiki'nin aşağıdaki dosyalarında saklanır. Dosyalar dizindeki her iletiyi, kaynağını ve çözüm grubunu içerir. JSON dosyası arama araçları ve yapay zekâ yardımcıları içindir.

[Tam ileti dizini (JSON)](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/tr/index.json#sha256=0d3d032a857b069231f10ff29befd5d9c93bf125a072f44d637dc9cffc73563f)

Mesajdaki, canlı günlükteki veya tanı raporundaki tam kodu arayın. Büyük/küçük harf önemlidir. Aynı kod farklı ayrıntılar içerebilir; mesajın tamamını ve tetikleyen işlemi saklayın.

Bu kitaplık, belgelenen kaynak sürümündeki CDMW'nin adlandırılmış hatalarını, doğrulama bulgularını ve tanı kodu ailelerini kapsar. Bazı kayıtlı kodlar ayrılmıştır ve her sürümde görünmeyebilir. Rastgele Windows hatalarına, süreç çıkış numaralarına veya başka mod yöneticisinin hatalarına CDMW anlamı yüklemez.

Aramayı kolaylaştırmak için İngilizce mesajlar dahil tanı metni aynen aktarılır. Süslü parantezler çalışma anında doldurulan değerleri veya bir kod ailesini belirtir. Çevresindeki açıklamalar çevrilmiştir. Kaynak bağlantıları kontrolü yapan bileşeni gösterir; yüklü sürüm şu an çevrimiçi olan kaynaktan farklı olabilir.

Gerçek rapordaki önem düzeyini okuyun: error, fatal ve blocker genellikle işlemi durdurur; warning inceleme ister; info ve başarılı yakalama durumları hata değildir. Eski sonuç, yeni çalışmayı korumak için genellikle atılır. Başarılı bir kontrol görünümü, oyun davranışını veya kayıt uyumluluğunu kanıtlamaz.

Bir yazmayı yeniden denemeden önce hedefi ve kurtarma raporunu inceleyin. Özgün girdiyi ve yedekleri saklayın. Güvenlik reddini aşmayın, kurtarma dosyalarını silmeyin veya kodu gidermek için modları tekrar tekrar kurmayın. Neden belirsizse Sorun Bildir üzerinden kodu, tüm ayrıntıları, CDMW sürümünü, seçilen yöneticiyi ve yeniden oluşturma adımlarını gönderin.

İleti dizini kodsuz hataları, doğrulama retlerini, uyarıları ve yerel/yardımcı tanılarını içerir. Kodun yanında iletinin ayırt edici kısmını da arayın. Süslü parantezler ve yüzde yer tutucuları yol, sayı veya önceki hata gibi çalışma değerlerini temsil eder; yazmanız gereken metin değildir.

Her grup olası nedenleri ve çözüm adımlarını, ardından iletileri ve bunları üreten kaynak dosyalarını verir. Neden bir başlangıç noktasıdır; yalnızca metinle kanıtlanan teşhis değildir. Gerçek hatadaki daha özel talimatı izleyin. Aynı ileti farklı araçlardan gelebilir.

Kaynak denetimi uygulamanın Python kodunu, özellik araçlarını ve projeye ait Rust, C++ ve .NET yardımcılarını içerir. Birim testleri, geliştirme test düzenekleri, üretilmiş dosyalar ve eklenmiş üçüncü taraf kitaplıklar hariçtir. Bir kayıt, kurulu sürümünüzün kullanmadığı isteğe bağlı bir yardımcıya veya korunan yola ait olabilir.

Bazı hatalar yalnızca çalışma sırasında sağlanan bir istisna, işletim sistemi iletisi, sağlayıcı yanıtı veya alt süreç çıktısı içerir. Olası metinleri sonlu bir CDMW listesi oluşturmaz. Dış hata kılavuzu kaynağı belirlemeyi ve teşhis için gerekli ayrıntıları saklamayı açıklar.

- [Arşiv hata iletileri](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#error_messages_archive)
- [Dosya biçimi hata iletileri](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#error_messages_formats)
- [Ağ ve düzenleme hata iletileri](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#error_messages_mesh)
- [Malzeme hata iletileri](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#error_messages_materials)
- [Doku hata iletileri](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#error_messages_textures)
- [Öğe oluşturma hata iletileri](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#error_messages_items)
- [Yerleştirme ve animasyon hata iletileri](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#error_messages_placement)
- [Paket ve kurtarma hata iletileri](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#error_messages_packages)
- [Bağımsız öğe ve yükleyici hata iletileri](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#error_messages_independent)
- [Çeviri ve sağlayıcı hata iletileri](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#error_messages_translations)
- [Ayar ve başlangıç hata iletileri](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#error_messages_settings)
- [Yakalama ve araştırma hata iletileri](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#error_messages_capture)
- [Diğer uygulama hata iletileri](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#error_messages_other)
- [Windows ve dış araç hataları](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#external_errors)

<a id="errors-native_tools"></a>

<details>
<summary><strong>Yerel yardımcı ve özellik araçlarının kimlikleri</strong></summary>

Bu kimlikler yerel yardımcılar, doku işleri ve özellik aracı doğrulamalarından gelir. Numaralandırma adı veya sayısal yerel durum, bildiren bileşeni tanımlar; Windows hata numarası değildir. Nedenler ve çözümler için ilgili iletiyi ve ileti başvuru bölümünü okuyun. Rapor eksikse veya yayımlama başarısızsa yeniden denemeden önce yardımcı çıktısını ve son hedefi kontrol edin.

**`ArchiveError::Cancelled`**

- [İptal edilen işlemler](#errors-recovery-cancelled)
- `operation cancelled`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::CountOverflow`**

- [Kaynak ve biçim sınırları](#errors-recovery-limits)
- `archive table count is not representable`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::DecodedSize`**

- [Geçersiz veya eksik dosya verileri](#errors-recovery-format)
- `decoded entry size mismatch: expected {expected}, actual {actual}`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::EmptyPath`**

- [İşlenecek içerik yok](#errors-recovery-empty)
- `virtual path is empty for entry {0}`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::EntryTooLarge`**

- [Kaynak ve biçim sınırları](#errors-recovery-limits)
- `archive entry exceeds configured limit ({actual} > {limit} bytes)`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::IndexTooLarge`**

- [Kaynak ve biçim sınırları](#errors-recovery-limits)
- `archive index exceeds configured limit ({actual} > {limit} bytes)`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::InvalidArchiveRoot`**

- [Geçersiz değerler veya seçimler](#errors-recovery-input)
- `invalid archive root: {0}`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::InvalidPathOffset`**

- [Geçersiz değerler veya seçimler](#errors-recovery-input)
- `invalid virtual path record at offset {0}`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::InvalidPayloadIndex`**

- [Geçersiz veya eksik dosya verileri](#errors-recovery-format)
- `payload index {payload_index} is outside the PAZ table`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::Io`**

- [Beklenmeyen veya iletilen hatalar](#errors-recovery-internal)
- `I/O error: {0}`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::Lz4`**

- [Beklenmeyen veya iletilen hatalar](#errors-recovery-internal)
- `LZ4 block failed: {0}`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::PartialDds`**

- [Beklenmeyen veya iletilen hatalar](#errors-recovery-internal)
- `Partial DDS reconstruction failed: {0}`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::PathCycle`**

- [Beklenmeyen veya iletilen hatalar](#errors-recovery-internal)
- `virtual path parent cycle at offset {0}`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::PathLimit`**

- [Kaynak ve biçim sınırları](#errors-recovery-limits)
- `virtual path exceeds configured depth or byte limit`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::PayloadRange`**

- [Geçersiz veya eksik dosya verileri](#errors-recovery-format)
- `payload range is outside {path}: offset={offset}, size={size}, file={file_size}`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::SourceChanged`**

- [Değişmiş veya güncelliğini yitirmiş durum](#errors-recovery-stale)
- `source file changed during read: {0}`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::SparseDds`**

- [Geçersiz veya eksik dosya verileri](#errors-recovery-format)
- `Sparse DDS reconstruction failed: {0}`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::TooManyEntries`**

- [Kaynak ve biçim sınırları](#errors-recovery-limits)
- `archive contains {actual} entries, exceeding configured limit {limit}`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::Truncated`**

- [Geçersiz veya eksik dosya verileri](#errors-recovery-format)
- `archive index is truncated while reading {0}`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::UnsupportedCompression`**

- [Desteklenmeyen işlemler](#errors-recovery-unsupported)
- `unsupported archive compression type {0}`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::UnsupportedEncryption`**

- [Desteklenmeyen işlemler](#errors-recovery-unsupported)
- `unsupported archive encryption type {0}`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`CDMW_ARCHIVE_BUFFER_TOO_SMALL`**

- [Kaynak ve biçim sınırları](#errors-recovery-limits)
- `CDMW_ARCHIVE_BUFFER_TOO_SMALL = 5`

**Kaynak**: [`cdmw_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_archive_core/include/cdmw_archive_core.h)

**`CDMW_ARCHIVE_FORMAT_ERROR`**

- [Beklenmeyen veya iletilen hatalar](#errors-recovery-internal)
- `CDMW_ARCHIVE_FORMAT_ERROR = 3`

**Kaynak**: [`cdmw_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_archive_core/include/cdmw_archive_core.h)

**`CDMW_ARCHIVE_INVALID_ARGUMENT`**

- [Geçersiz değerler veya seçimler](#errors-recovery-input)
- `CDMW_ARCHIVE_INVALID_ARGUMENT = 1`

**Kaynak**: [`cdmw_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_archive_core/include/cdmw_archive_core.h)

**`CDMW_ARCHIVE_IO_ERROR`**

- [Beklenmeyen veya iletilen hatalar](#errors-recovery-internal)
- `CDMW_ARCHIVE_IO_ERROR = 2`

**Kaynak**: [`cdmw_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_archive_core/include/cdmw_archive_core.h)

**`CDMW_ARCHIVE_UNSUPPORTED`**

- [Desteklenmeyen işlemler](#errors-recovery-unsupported)
- `CDMW_ARCHIVE_UNSUPPORTED = 4`

**Kaynak**: [`cdmw_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_archive_core/include/cdmw_archive_core.h)

**`CDMW_FULL_ARCHIVE_BUFFER_TOO_SMALL`**

- [Kaynak ve biçim sınırları](#errors-recovery-limits)
- `CDMW_FULL_ARCHIVE_BUFFER_TOO_SMALL = 5`

**Kaynak**: [`cdmw_full_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_full_archive_core/include/cdmw_full_archive_core.h)

**`CDMW_FULL_ARCHIVE_FORMAT_ERROR`**

- [Beklenmeyen veya iletilen hatalar](#errors-recovery-internal)
- `CDMW_FULL_ARCHIVE_FORMAT_ERROR = 3`

**Kaynak**: [`cdmw_full_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_full_archive_core/include/cdmw_full_archive_core.h)

**`CDMW_FULL_ARCHIVE_INVALID_ARGUMENT`**

- [Geçersiz değerler veya seçimler](#errors-recovery-input)
- `CDMW_FULL_ARCHIVE_INVALID_ARGUMENT = 1`

**Kaynak**: [`cdmw_full_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_full_archive_core/include/cdmw_full_archive_core.h)

**`CDMW_FULL_ARCHIVE_IO_ERROR`**

- [Beklenmeyen veya iletilen hatalar](#errors-recovery-internal)
- `CDMW_FULL_ARCHIVE_IO_ERROR = 2`

**Kaynak**: [`cdmw_full_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_full_archive_core/include/cdmw_full_archive_core.h)

**`CDMW_FULL_ARCHIVE_UNSUPPORTED`**

- [Desteklenmeyen işlemler](#errors-recovery-unsupported)
- `CDMW_FULL_ARCHIVE_UNSUPPORTED = 4`

**Kaynak**: [`cdmw_full_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_full_archive_core/include/cdmw_full_archive_core.h)

**`CDMW_MESH_AUTHORITY_REJECTED`**

- [Geçersiz değerler veya seçimler](#errors-recovery-input)
- `CDMW_MESH_AUTHORITY_REJECTED = 2`

**Kaynak**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_BUFFER_TOO_SMALL`**

- [Kaynak ve biçim sınırları](#errors-recovery-limits)
- `CDMW_MESH_INTERACTION_BUFFER_TOO_SMALL = 9`

**Kaynak**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_BUSY`**

- [Kullanımdaki dosyalar](#errors-recovery-locked)
- `CDMW_MESH_INTERACTION_BUSY = 7`

**Kaynak**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_INTERNAL_ERROR`**

- [Beklenmeyen veya iletilen hatalar](#errors-recovery-internal)
- `CDMW_MESH_INTERACTION_INTERNAL_ERROR = 11`

**Kaynak**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_INVALID_ARGUMENT`**

- [Geçersiz değerler veya seçimler](#errors-recovery-input)
- `CDMW_MESH_INTERACTION_INVALID_ARGUMENT = 1`

**Kaynak**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_INVALID_SIZE`**

- [Geçersiz değerler veya seçimler](#errors-recovery-input)
- `CDMW_MESH_INTERACTION_INVALID_SIZE = 2`

**Kaynak**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_INVALID_STATE`**

- [Geçersiz değerler veya seçimler](#errors-recovery-input)
- `CDMW_MESH_INTERACTION_INVALID_STATE = 8`

**Kaynak**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_REJECTED`**

- [Geçersiz değerler veya seçimler](#errors-recovery-input)
- `CDMW_MESH_INTERACTION_REJECTED = 10`

**Kaynak**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_REVISION_MISMATCH`**

- [Değişmiş veya güncelliğini yitirmiş durum](#errors-recovery-stale)
- `CDMW_MESH_INTERACTION_REVISION_MISMATCH = 6`

**Kaynak**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_SESSION_EXISTS`**

- [Beklenmeyen veya iletilen hatalar](#errors-recovery-internal)
- `CDMW_MESH_INTERACTION_SESSION_EXISTS = 5`

**Kaynak**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_SESSION_NOT_FOUND`**

- [Eksik dosyalar veya kaynaklar](#errors-recovery-missing)
- `CDMW_MESH_INTERACTION_SESSION_NOT_FOUND = 4`

**Kaynak**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_UNSUPPORTED_VERSION`**

- [Ayarlar, şemalar ve sürümler](#errors-recovery-configuration)
- `CDMW_MESH_INTERACTION_UNSUPPORTED_VERSION = 3`

**Kaynak**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`EmbeddedWindowError::InvalidParentHandle`**

- [Geçersiz değerler veya seçimler](#errors-recovery-input)
- `embedded parent HWND is invalid`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_win32_embed/src/lib.rs)

**`EmbeddedWindowError::UnexpectedWindowHandle`**

- [Geçersiz değerler veya seçimler](#errors-recovery-input)
- `the created window is not a Win32 window`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_win32_embed/src/lib.rs)

**`EmbeddedWindowError::UnsupportedPlatform`**

- [Desteklenmeyen işlemler](#errors-recovery-unsupported)
- `embedded child windows are supported on Windows only`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_win32_embed/src/lib.rs)

**`EmbeddedWindowError::WindowHandleUnavailable`**

- [Eksik dosyalar veya kaynaklar](#errors-recovery-missing)
- `the created window has no native HWND`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_win32_embed/src/lib.rs)

**`EvidenceError::DestinationExists`**

- [Mevcut veya çakışan çıktı](#errors-recovery-conflict)
- `destination already exists; refusing non-atomic replacement: {0}`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_evidence/src/lib.rs)

**`EvidenceError::InvalidDestination`**

- [İşlenecek içerik yok](#errors-recovery-empty)
- `destination has no usable file name: {0}`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_evidence/src/lib.rs)

**`EvidenceError::Io`**

- [Beklenmeyen veya iletilen hatalar](#errors-recovery-internal)
- `I/O error: {0}`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_evidence/src/lib.rs)

**`EvidenceError::Json`**

- [Beklenmeyen veya iletilen hatalar](#errors-recovery-internal)
- `JSON error: {0}`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_evidence/src/lib.rs)

**`FormatError::EmptyGeometry`**

- [İşlenecek içerik yok](#errors-recovery-empty)
- `no validated renderable geometry was found`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::InvalidHeader`**

- [Geçersiz veya eksik dosya verileri](#errors-recovery-format)
- `mesh header is invalid`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::InvalidIndex`**

- [Kaynak ve biçim sınırları](#errors-recovery-limits)
- `mesh contains an out-of-range triangle index`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::InvalidMagic`**

- [Desteklenmeyen işlemler](#errors-recovery-unsupported)
- `mesh container magic is unsupported`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::InvalidSkeleton`**

- [Geçersiz değerler veya seçimler](#errors-recovery-input)
- `PAB skeleton hierarchy is invalid: {0}`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::NonFiniteGeometry`**

- [Geçersiz veya eksik dosya verileri](#errors-recovery-format)
- `mesh contains non-finite decoded geometry`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::ParDecompression`**

- [Geçersiz veya eksik dosya verileri](#errors-recovery-format)
- `compressed PAR section failed to decompress: {0}`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::ResourceLimit`**

- [Kaynak ve biçim sınırları](#errors-recovery-limits)
- `mesh table exceeds configured resource limits`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::Truncated`**

- [Kaynak ve biçim sınırları](#errors-recovery-limits)
- `{0} input is too small or truncated`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::UnsupportedExtension`**

- [Desteklenmeyen işlemler](#errors-recovery-unsupported)
- `unsupported mesh extension`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::UnsupportedLayout`**

- [Desteklenmeyen işlemler](#errors-recovery-unsupported)
- `unsupported or ambiguous mesh layout: {0}`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`HairError::Cancelled`**

- [İptal edilen işlemler](#errors-recovery-cancelled)
- `Hair preparation cancelled`

**Kaynak**: [`hair.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/hair.rs)

**`HairError::Invalid`**

- [Geçersiz değerler veya seçimler](#errors-recovery-input)
- `Invalid hair authoring state: {0}`

**Kaynak**: [`hair.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/hair.rs)

**`InteractionError::Busy`**

- [Kullanımdaki dosyalar](#errors-recovery-locked)
- `another modal operator already owns pointer input`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_interaction/src/lib.rs)

**`InteractionError::InvalidShape`**

- [Geçersiz değerler veya seçimler](#errors-recovery-input)
- `selection shape contains invalid coordinates`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_interaction/src/lib.rs)

**`InteractionError::InvalidTransition`**

- [Geçersiz değerler veya seçimler](#errors-recovery-input)
- `operator transition is invalid`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_interaction/src/lib.rs)

**`InteractionError::Mesh`**

- [Beklenmeyen veya iletilen hatalar](#errors-recovery-internal)
- `mesh operation failed: {0}`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_interaction/src/lib.rs)

**`InteractionError::ShapeLimit`**

- [Kaynak ve biçim sınırları](#errors-recovery-limits)
- `selection shape exceeds the retained-point limit`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_interaction/src/lib.rs)

**`InteractionError::StaleSnapshot`**

- [Değişmiş veya güncelliğini yitirmiş durum](#errors-recovery-stale)
- `interaction snapshot is stale`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_interaction/src/lib.rs)

**`LoaderError::Busy`**

- [Kullanımdaki dosyalar](#errors-recovery-locked)
- `the bounded loader queue is busy`

**Kaynak**: [`loader.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/loader.rs)

**`LoaderError::Disconnected`**

- [Beklenmeyen veya iletilen hatalar](#errors-recovery-internal)
- `the loader worker is no longer available`

**Kaynak**: [`loader.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/loader.rs)

**`MaterialSidecarError::InvalidEncoding`**

- [Geçersiz veya eksik dosya verileri](#errors-recovery-format)
- `material sidecar is not valid UTF-8`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`MaterialSidecarError::ResourceLimit`**

- [Kaynak ve biçim sınırları](#errors-recovery-limits)
- `material sidecar exceeds the {MATERIAL_SIDECAR_MAX_BYTES}-byte resource limit`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`MeshError::EmptyOperation`**

- [Beklenmeyen veya iletilen hatalar](#errors-recovery-internal)
- `operation has no eligible elements`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/lib.rs)

**`MeshError::InvalidSource`**

- [Geçersiz değerler veya seçimler](#errors-recovery-input)
- `source document contains an invalid vertex or face`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/lib.rs)

**`MeshError::Invariant`**

- [Beklenmeyen veya iletilen hatalar](#errors-recovery-internal)
- `topology invariant failed: {0}`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/lib.rs)

**`MeshError::MissingLod`**

- [Beklenmeyen veya iletilen hatalar](#errors-recovery-internal)
- `source document has no editable LOD`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/lib.rs)

**`MeshError::ResourceLimit`**

- [Kaynak ve biçim sınırları](#errors-recovery-limits)
- `resource limit exceeded`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/lib.rs)

**`MeshError::StaleHandle`**

- [Değişmiş veya güncelliğini yitirmiş durum](#errors-recovery-stale)
- `stale or missing element handle`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/lib.rs)

**`OracleError::Cancelled`**

- [İptal edilen işlemler](#errors-recovery-cancelled)
- `export cancelled`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_oracle/src/lib.rs)

**`OracleError::CountOverflow`**

- [Kaynak ve biçim sınırları](#errors-recovery-limits)
- `resource count is not representable`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_oracle/src/lib.rs)

**`OracleError::DestinationExists`**

- [Mevcut veya çakışan çıktı](#errors-recovery-conflict)
- `output already exists: {0}`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_oracle/src/lib.rs)

**`OracleError::Evidence`**

- [Beklenmeyen veya iletilen hatalar](#errors-recovery-internal)
- `evidence error: {0}`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_oracle/src/lib.rs)

**`OracleError::Io`**

- [Beklenmeyen veya iletilen hatalar](#errors-recovery-internal)
- `I/O error: {0}`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_oracle/src/lib.rs)

**`OracleError::Json`**

- [Beklenmeyen veya iletilen hatalar](#errors-recovery-internal)
- `JSON error: {0}`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_oracle/src/lib.rs)

**`RenderError::Device`**

- [Grafik ve işleme hataları](#errors-recovery-gpu)
- `wgpu device request failed: {0}`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::GpuFault`**

- [Grafik ve işleme hataları](#errors-recovery-gpu)
- `GPU rendering stopped: {0}`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::InvalidOverlay`**

- [Geçersiz değerler veya seçimler](#errors-recovery-input)
- `overlay line geometry is invalid: {0}`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::InvalidSnapshot`**

- [Geçersiz değerler veya seçimler](#errors-recovery-input)
- `draw snapshot material ownership is invalid: {0}`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::NoAdapter`**

- [Grafik ve işleme hataları](#errors-recovery-gpu)
- `no Direct3D 12 adapter is available`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::ResourceLimit`**

- [Grafik ve işleme hataları](#errors-recovery-gpu)
- `draw snapshot exceeds GPU index limits`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::Surface`**

- [Grafik ve işleme hataları](#errors-recovery-gpu)
- `window surface creation failed: {0}`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::SurfaceFormat`**

- [İşlenecek içerik yok](#errors-recovery-empty)
- `window surface has no supported format`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::SurfaceFrame`**

- [Grafik ve işleme hataları](#errors-recovery-gpu)
- `surface frame failed: {0}`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::Texture`**

- [Beklenmeyen veya iletilen hatalar](#errors-recovery-internal)
- `DDS texture upload failed: {0}`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`ReplayError::Interaction`**

- [Beklenmeyen veya iletilen hatalar](#errors-recovery-internal)
- `interaction failed: {0}`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_replay/src/lib.rs)

**`ReplayError::InvalidOrdinal`**

- [Eksik dosyalar veya kaynaklar](#errors-recovery-missing)
- `replay references an element ordinal that does not exist`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_replay/src/lib.rs)

**`ReplayError::Mesh`**

- [Beklenmeyen veya iletilen hatalar](#errors-recovery-internal)
- `mesh operation failed: {0}`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_replay/src/lib.rs)

**`SessionError::InvalidManifest`**

- [Geçersiz değerler veya seçimler](#errors-recovery-input)
- `CDMW session manifest is invalid: {0}`

**Kaynak**: [`cdmw_session.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/cdmw_session.rs)

**`SessionError::InvalidPayload`**

- [Geçersiz veya eksik dosya verileri](#errors-recovery-format)
- `CDMW session payload is invalid: {0}`

**Kaynak**: [`cdmw_session.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/cdmw_session.rs)

**`SessionError::Io`**

- [Beklenmeyen veya iletilen hatalar](#errors-recovery-internal)
- `CDMW session IO failed: {0}`

**Kaynak**: [`cdmw_session.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/cdmw_session.rs)

**`SessionError::Json`**

- [Beklenmeyen veya iletilen hatalar](#errors-recovery-internal)
- `CDMW session JSON failed: {0}`

**Kaynak**: [`cdmw_session.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/cdmw_session.rs)

**`SessionError::Protocol`**

- [Ayarlar, şemalar ve sürümler](#errors-recovery-configuration)
- `CDMW session protocol failed: {0}`

**Kaynak**: [`cdmw_session.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/cdmw_session.rs)

**`TextureError::InvalidDimensions`**

- [Geçersiz değerler veya seçimler](#errors-recovery-input)
- `DDS dimensions or mip count are invalid`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::InvalidHeader`**

- [Geçersiz veya eksik dosya verileri](#errors-recovery-format)
- `DDS magic or header size is invalid`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::InvalidPixelPayload`**

- [Geçersiz veya eksik dosya verileri](#errors-recovery-format)
- `RGBA8 pixel payload length does not match the requested DDS dimensions`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::ResourceLimit`**

- [Kaynak ve biçim sınırları](#errors-recovery-limits)
- `DDS payload exceeds the {DDS_MAX_PAYLOAD_BYTES}-byte resource limit`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::Truncated`**

- [Eksik dosyalar veya kaynaklar](#errors-recovery-missing)
- `DDS header is missing or truncated`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::TruncatedPayload`**

- [Geçersiz veya eksik dosya verileri](#errors-recovery-format)
- `DDS mip payload is truncated`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::UnsupportedDecode`**

- [Desteklenmeyen işlemler](#errors-recovery-unsupported)
- `DDS format is not supported for CPU material composition`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::UnsupportedUpload`**

- [Grafik ve işleme hataları](#errors-recovery-gpu)
- `DDS format or resource kind is not supported for direct 2D GPU upload`

**Kaynak**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`accepted`**

- [Beklenmeyen veya iletilen hatalar](#errors-recovery-internal)

**Kaynak**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`access_denied`**

- [Erişim reddedildi](#errors-recovery-permission)

**Kaynak**: [`path_io.cpp`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_preview_core/src/owners/path_io.cpp)

**`animation_family_mismatch`**

- [Çıktı ve yayımlama hataları](#errors-recovery-write)
- `{operation.operation_id} would write {command.game_path}, which is in the {family} family — not one of this equipment unit's target families ({', '.join(scope.allowed_animation_families)})`
- `{path} belongs to the {family} family, which is not one of the selected equipment unit's target families ({', '.join(sorted(allowed_families))})`

**Kaynak**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`animation_out_of_scope`**

- [Beklenmeyen veya iletilen hatalar](#errors-recovery-internal)
- `{operation.operation_id} would replace {command.game_path}, which its own animation target allowlist does not name`
- `{path} would be replaced but is not in the operation's animation target allowlist`

**Kaynak**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`atomic_publication_failed`**

- [Çıktı ve yayımlama hataları](#errors-recovery-write)

**Kaynak**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py), [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`case_left_behind`**

- [Beklenmeyen veya iletilen hatalar](#errors-recovery-internal)
- `{link.part_name} ({link.role}) stays on its old socket while {unit.primary_part} moves; the two may separate or snap`

**Kaynak**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`case_not_handled`**

- [Beklenmeyen veya iletilen hatalar](#errors-recovery-internal)
- `{unit.primary_part} moves but its {link.role} {link.part_name} was not, and no exception was confirmed`

**Kaynak**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`descriptor_file_out_of_scope`**

- [Çıktı ve yayımlama hataları](#errors-recovery-write)
- `{path} changed but is not a descriptor file the selected operation may write`

**Kaynak**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`descriptor_out_of_scope`**

- [Geçersiz değerler veya seçimler](#errors-recovery-input)
- `{operation.operation_id} changed {command.target}, which its own allowlist does not name ({', '.join(scope.allowed_descriptor_parts) or 'nothing'})`
- `{part} changed but is not part of the selected operation (allowed: {', '.join(sorted(allowed_parts)) or 'none'})`

**Kaynak**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`destination_unrecorded`**

- [Beklenmeyen veya iletilen hatalar](#errors-recovery-internal)
- `This placement operation did not record its destination socket, so the orientation zone check could not run`

**Kaynak**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`donor_risk`**

- [Beklenmeyen veya iletilen hatalar](#errors-recovery-internal)

**Kaynak**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`foreign_command`**

- [Beklenmeyen veya iletilen hatalar](#errors-recovery-internal)
- `{operation.operation_id} carries commands from {', '.join(sorted(stray))}`

**Kaynak**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`invalid_decode_request`**

- [Desteklenmeyen işlemler](#errors-recovery-unsupported)
- `unsupported output pixel type: {output_pixel_type}`

**Kaynak**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`invalid_encode_request`**

- [Geçersiz değerler veya seçimler](#errors-recovery-input)

**Kaynak**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`invalid_path`**

- [Geçersiz değerler veya seçimler](#errors-recovery-input)

**Kaynak**: [`path_io.cpp`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_preview_core/src/owners/path_io.cpp)

**`invalid_png_input`**

- [Geçersiz değerler veya seçimler](#errors-recovery-input)

**Kaynak**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`invalid_report_json`**

- [Geçersiz değerler veya seçimler](#errors-recovery-input)

**Kaynak**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py), [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`io_error`**

- [Beklenmeyen veya iletilen hatalar](#errors-recovery-internal)

**Kaynak**: [`path_io.cpp`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_preview_core/src/owners/path_io.cpp)

**`large_replacement`**

- [Beklenmeyen veya iletilen hatalar](#errors-recovery-internal)
- `{len(changed.animation_paths)} animation files would be replaced`

**Kaynak**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`locked`**

- [Beklenmeyen veya iletilen hatalar](#errors-recovery-internal)

**Kaynak**: [`path_io.cpp`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_preview_core/src/owners/path_io.cpp)

**`missing`**

- [Eksik dosyalar veya kaynaklar](#errors-recovery-missing)

**Kaynak**: [`path_io.cpp`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_preview_core/src/owners/path_io.cpp)

**`missing_input`**

- [Eksik dosyalar veya kaynaklar](#errors-recovery-missing)
- `PNG input does not exist: {request.input_path}`

**Kaynak**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`missing_job_results`**

- [Eksik dosyalar veya kaynaklar](#errors-recovery-missing)
- `native report omitted {len(missing_jobs)} requested job(s)`

**Kaynak**: [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`missing_report`**

- [Eksik dosyalar veya kaynaklar](#errors-recovery-missing)

**Kaynak**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py), [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`missing_report_items`**

- [Eksik dosyalar veya kaynaklar](#errors-recovery-missing)

**Kaynak**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py), [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`model_mismatch`**

- [Geçersiz değerler veya seçimler](#errors-recovery-input)
- `The selected operations belong to different characters: {', '.join(sorted(models))}`
- `{operation.operation_id} is scoped to {operation.scope.model} but its equipment unit belongs to {unit.model}`

**Kaynak**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`native_decode_failed`**

- [Geçersiz veya eksik dosya verileri](#errors-recovery-format)
- `native texture decode item failed`

**Kaynak**: [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`native_helper_missing`**

- [Eksik veya uyumsuz yardımcı programlar](#errors-recovery-helper)

**Kaynak**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`native_item_failed`**

- [Beklenmeyen veya iletilen hatalar](#errors-recovery-internal)

**Kaynak**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`nonzero_returncode`**

- [Beklenmeyen veya iletilen hatalar](#errors-recovery-internal)

**Kaynak**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py), [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`operation_conflict`**

- [Beklenmeyen veya iletilen hatalar](#errors-recovery-internal)

**Kaynak**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`orientation_unreviewed`**

- [Beklenmeyen veya iletilen hatalar](#errors-recovery-internal)
- `The aim for {', '.join(sorted(borrowed_aims))} was borrowed or authored by hand and has not been marked reviewed`

**Kaynak**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`orientation_zone_mismatch`**

- [Geçersiz değerler veya seçimler](#errors-recovery-input)
- `{command.target} hangs on {destination} ({want_zone}) but is aimed by {child}, which belongs to the {have_zone}`

**Kaynak**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`overwrite_rejected`**

- [Mevcut veya çakışan çıktı](#errors-recovery-conflict)
- `output exists and overwrite=false: {request.output_path}`

**Kaynak**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`path_too_long`**

- [Kaynak ve biçim sınırları](#errors-recovery-limits)

**Kaynak**: [`path_io.cpp`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_preview_core/src/owners/path_io.cpp)

**`placement_missing`**

- [Eksik dosyalar veya kaynaklar](#errors-recovery-missing)
- `{operation.operation_id} is a placement operation but records no route change, so nothing would move`

**Kaynak**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`preparation_blocked`**

- [Geçersiz değerler veya seçimler](#errors-recovery-input)
- `The operation contains blocked preparation checks`

**Kaynak**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`preparation_invalid`**

- [Geçersiz değerler veya seçimler](#errors-recovery-input)
- `The operation preparation record is invalid`

**Kaynak**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`preparation_mismatch`**

- [Geçersiz veya eksik dosya verileri](#errors-recovery-format)
- `The operation payload differs from its reviewed preparation`

**Kaynak**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`preparation_source_changed`**

- [Değişmiş veya güncelliğini yitirmiş durum](#errors-recovery-stale)
- `Preparation source changed; refresh and prepare the operation again: {path}`

**Kaynak**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`preview_deferred_by_environment`**

- [Beklenmeyen veya iletilen hatalar](#errors-recovery-internal)

**Kaynak**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`shared_socket_modified`**

- [Beklenmeyen veya iletilen hatalar](#errors-recovery-internal)
- `{socket_name} is used by {', '.join(users)} and was changed in place; clone it and reroute only this operation's rows`

**Kaynak**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`socket_file_out_of_scope`**

- [Çıktı ve yayımlama hataları](#errors-recovery-write)
- `{operation.operation_id} changed {command.game_path}, which its own allowlist does not name`
- `{path} changed but is not a socket file the selected operation may write`

**Kaynak**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`undefined_socket`**

- [Beklenmeyen veya iletilen hatalar](#errors-recovery-internal)
- `{command.target}.{command.field_name} points at {command.text}, which no packaged file defines`

**Kaynak**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`unknown_operation`**

- [Geçersiz değerler veya seçimler](#errors-recovery-input)
- `Operation {oid} is not in the session history, so it cannot be packaged`

**Kaynak**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`unsafe_dds_input`**

- [Beklenmeyen veya iletilen hatalar](#errors-recovery-internal)

**Kaynak**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

</details>

<a id="errors-archive"></a>

<details>
<summary><strong>Arşiv işlemleri</strong></summary>

Kodlar arşiv sürecinden, CDMW bağlantısından veya katalog kurtarmasından gelir. İlgili okuma, sorgu ya da dışa aktarma durur; hata tek başına arşivin bozuk olduğunu göstermez. Bildirilen yol ve aşamayı kontrol edin. Çakışan dosya işlemlerini kapatın, erişim ve boş alanı kontrol edip yeniden deneyin. Oyun veya mod güncellemesinden sonra güncel kaynakları yeniden tarayın. Eksik veya uyumsuz yardımcılar için eksiksiz ve eşleşen CDMW dağıtımını kullanın. Yinelenen çökmeler, protokol hataları ve zaman aşımları için kopyalanmış hata raporu gerekir.

**`backend_incompatible`**

- Arşiv yardımcısı veya kitaplığı bu sürüm ya da mimariyle çalışamıyor. Eşleşen bileşenleri kullanın.

**Kaynak**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`backend_unavailable`**

- `The standalone archive backend is unavailable.`

**Kaynak**: [`controller.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/archive_browser/controller.py), [`filter_workers.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/archive_browser/filter_workers.py), [`scan_lifecycle.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/archive_browser/scan_lifecycle.py)

**`client_shutdown`**

- `Archive backend request stopped during application shutdown.`

**Kaynak**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`dispatch_failed`**

- CDMW arşiv isteğini gönderemedi. İstisnayı inceleyip bağlantı düzeldikten sonra yeniden deneyin.

**Kaynak**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`duplicate_request`**

- `The request id is already active.`

**Kaynak**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`file_sharing`**

- [Kullanımdaki dosyalar](#errors-recovery-locked)

**Kaynak**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`invalid_archive`**

- Yerel okuyucu arşiv biçimini reddetti. Dizin ve veri dosyalarının eşleştiğini kontrol edin; bu kod tek başına bozulmayı kanıtlamaz.

**Kaynak**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`invalid_data`**

- Yardımcı süreç beklenmeyen yapıda veri buldu. Girdiyi saklayıp ayrıntıları rapora ekleyin.

**Kaynak**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`invalid_result`**

- `Archive backend returned an invalid result.`

**Kaynak**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`invalid_stream_payload`**

- `Archive backend returned an invalid {kind} payload.`

**Kaynak**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`item_names_unavailable`**

- Öğe adı kataloğu hazırlanamadı. Bildirilen kaynağı veya dizinleme uyarısını kontrol edip yeniden tarayın.
- `Item-name indexing did not produce an available catalogue.`

**Kaynak**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py), [`remote_finder_warmup.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/archive_browser/remote_finder_warmup.py)

**`operation_timeout`**

- [Zaman aşımları](#errors-recovery-timeout)

**Kaynak**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`permission_denied`**

- [Erişim reddedildi](#errors-recovery-permission)

**Kaynak**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`process_start_failed`**

- `Archive backend process failed to start: {detail}`

**Kaynak**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`protocol_failure`**

- Arşiv süreciyle iletişim geçersiz veya eksikti. Eşleşen bileşenlerle yeniden başlatın ve tekrarlanan hataları bildirin.

**Kaynak**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py), [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`protocol_mismatch`**

- `Unsupported worker protocol version.`

**Kaynak**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`query_recovery_failed`**

- `Archive query could not be retried after worker restart.`
- `Recovered query could not be dispatched.`
- `Recovered query target has an unsupported payload.`

**Kaynak**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`recovery_fingerprint_changed`**

- `Archive sources changed while the worker was restarting; stale queries were not retried.`

**Kaynak**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`recovery_open_failed`**

- `Archive session reopen could not be dispatched.`

**Kaynak**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`recovery_session_missing`**

- `Archive session could not be reopened after worker restart.`

**Kaynak**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`request_stalled`**

- `Archive operation stopped making progress for five minutes.`

**Kaynak**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`source_missing`**

- [Eksik dosyalar veya kaynaklar](#errors-recovery-missing)

**Kaynak**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`stale_generation`**

- `Archive backend request was superseded before dispatch.`
- `Archive backend response was invalidated by a newer UI generation.`

**Kaynak**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`stale_response`**

- `Archive backend response correlation failed.`

**Kaynak**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`startup_timeout`**

- Arşiv yardımcısı başlatma süresi içinde hazır olmadı. Eksik dosyaları, güvenlik engellerini ve tanı günlüğünün sonunu kontrol edin.
- `Archive backend did not become ready within 10 seconds.`

**Kaynak**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`unknown_error`**

- Hatalı bileşen tanınan bir kod sağlamadı. Tam mesajı ve tanı raporunu saklayın.

**Kaynak**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`unsupported_ignored_folders`**

- `The archive backend does not support custom ignored folders. Update or rebuild CDMW before scanning with these exclusions.`

**Kaynak**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`unsupported_operation`**

- [Desteklenmeyen işlemler](#errors-recovery-unsupported)
- `Unsupported worker operation '{request.Operation}'.`

**Kaynak**: [`WorkerRuntime.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerRuntime.cs), [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`worker_crashed`**

- `Archive backend stopped unexpectedly.`
- `The archive worker exited before this operation could start.`
- `Unresponsive archive worker is being stopped.`

**Kaynak**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py), [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`worker_failure`**

- Yardımcı süreçte sınıflandırılmamış bir istisna oluştu. Tanı için tüm istisna ayrıntıları gerekir.
- `Archive backend request failed.`

**Kaynak**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py), [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`worker_missing`**

- Arşiv programı veya gerekli bir kitaplık eksik. Eşleşen bileşenlerle eksiksiz CDMW kurulumunu geri yükleyin.

**Kaynak**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py), [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`write_failed`**

- `Archive backend request could not be written.`

**Kaynak**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

</details>

<a id="errors-mesh_runtime"></a>

<details>
<summary><strong>Ağ Düzenleyicinin çalışması</strong></summary>

Sabit kodlar malzeme iletimini, görünüm değişikliklerini, düzenleme oturumlarını, geri yazmayı ve paket yayımlamayı tanımlar. Eksik dokularda içe aktarılan bağımlılıkları çözün. İşleyici hatasında bitirilmiş taslağı koruyup düzenleyiciyi yeniden açın. Bekleyen düzenlemeleri bekleyin; reddedilen düzenlemeyi geri alın veya son kabul edilen ağa dönün. Başarısız oluşturmayı yinelemeden önce çıktıyı inceleyin. Eski nesil kodları genellikle geçmiş yanıtı atar; mevcut işlem de takılmadıkça müdahale gerekmez.

**`EDIT_FINISH_PENDING_COMMANDS`**

- Bitirme işlemi bekleyen düzenleme komutlarını bekliyor. Bitirmeden önce tamamlanmalarını bekleyin.

**Kaynak**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`EDIT_REQUEST_STALE`**

- Düzenleme yanıtı eski bir isteğe ait ve mevcut ağı değiştiremez.

**Kaynak**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`EDIT_SELECTION_GENERATION_MISMATCH`**

- Seçim farklı bir ağ nesline ait. İstenen geometriyi yeniden seçin.

**Kaynak**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`EDIT_SESSION_RECOVERY_REQUIRED`**

- Düzenleme oturumu güvenli biçimde sürdürülemiyor. Son kabul edilen ağa veya kaydedilmiş taslağa dönün.

**Kaynak**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_COMPILE_FAILED`**

- Malzeme derlemesi başarısız. Derleyici ayrıntılarını inceleyip ilgili malzemeyi yeniden deneyin.

**Kaynak**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_IMPORT_MANIFEST_MISSING`**

- İçe aktarılan dokuların meta verileri eksik. Dokuları çözün veya bildirimleriyle yeniden içe aktarın.

**Kaynak**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_NO_TEXTURE_RESOURCES`**

- Kullanılabilir doku kaynakları çözülemedi. İçe aktarmayı ve doku yollarını kontrol edin.

**Kaynak**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_PUBLICATION_SEND_FAILED`**

- Malzeme güncellemesi işleyiciye ulaşamadı. Düzenleyiciyi yeniden açıp tekrar deneyin.

**Kaynak**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_PUBLICATION_STALE`**

- Bu malzeme sonucunun yerine daha yenisi geldi; eski sonuç yok sayılır.

**Kaynak**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_REQUIRED_TEXTURE_MISSING`**

- Gerekli bir doku kullanılamıyor. Dosyayı geri yükleyin veya bağımlılığı yeniden çözün.

**Kaynak**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_ROLE_ACK_TIMEOUT`**

- İşleyici malzeme güncellemesini zamanında onaylamadı. İlgili malzemeyi yeniden deneyin ve yinelenen zaman aşımlarını bildirin.

**Kaynak**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_ROLE_UPDATE_REJECTED`**

- İşleyici malzeme güncellemesini reddetti. Tekrar denemeden önce reddetme ayrıntısını inceleyin.

**Kaynak**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`PACKAGE_ATOMIC_COMMIT_FAILED`**

- Hazırlanan paket yayımlanamadı. Yeniden denemeden önce hedefi, izinleri ve tam hatayı inceleyin.

**Kaynak**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`PACKAGE_RESOURCE_REFERENCE_MISSING`**

- Paket, bulunmayan bir kaynağa başvuruyor. Yeniden oluşturmadan önce bağımlılığı geri yükleyin.

**Kaynak**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`RENDERER_GENERATION_RETIRED`**

- Yanıt kullanımdan kaldırılmış bir işleyici örneğinden geldiği için yok sayılır.

**Kaynak**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`RENDERER_PROCESS_UNAVAILABLE`**

- İşleyici çalışmıyor veya erişilemiyor. Kabul edilen çalışmayı koruyup düzenleyiciyi yeniden açın.

**Kaynak**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`VIEW_MODE_SEND_FAILED`**

- Görünüm modu isteği işleyiciye ulaşamadı. Düzenleyiciyi yeniden açın.

**Kaynak**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`VIEW_MODE_STALE_UPDATE`**

- Görünüm modu yanıtı önceki bir duruma ait olduğu için yok sayılır.

**Kaynak**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`WRITEBACK_EXACT_WRITER_REQUIRED`**

- Gerekli tam çıktı yazıcısı kullanılamıyor. Desteklenen bir çıktı yolu kullanın; geri yazmayı zorlamayın.

**Kaynak**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`WRITEBACK_OUTPUT_SIGNATURE_MISMATCH`**

- Yeniden oluşturulan çıktı beklenen biçim imzasıyla eşleşmiyor. Durun ve başarısız çıktı kontrolünü bildirin.

**Kaynak**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`WRITEBACK_PROVENANCE_MISSING`**

- Geri yazma düzenlenmiş geometrinin kökenini doğrulayamıyor. Kabul edilen ağa ve eşleşen düzenlenebilir pakete dönün.

**Kaynak**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`WRITEBACK_TOPOLOGY_UNSUPPORTED`**

- Topoloji değişikliği bu çıktı yoluyla güvenli biçimde yazılamaz. Geri alın veya Free Edit kullanın.

**Kaynak**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

</details>

<a id="errors-topology"></a>

<details>
<summary><strong>Topoloji ve köken</strong></summary>

Tam yeniden oluşturma, düzenlenen geometriyle özgün ağ arasında kanıtlanmış ilişki gerektirir. Bu ilişki, desteklenen düzen veya bayt koruma kontrolü başarısız olursa çıktı engellenir. Desteklenmeyen değişikliği geri alın veya özgün düzenlenebilir pakete dönün; tam oyun çıktısı yoksa harici düzenleme paketi için Free Edit kullanın. Köşe kimlikleri uydurmayın ve köken kontrollerini kaldırmayın. Bir PAC bölümü 65.535 köşeyle, desteklenen skinning satırı altı pozitif etkiyle sınırlıdır.

**`TOPOLOGY_BOUNDS_EXCEED_SOURCE`**

- Yeniden oluşturulan geometri kaynak düzenin desteklenen sınırlarını aşıyor.

**Kaynak**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_CONTRACT_UNSUPPORTED`**

- Topoloji sözleşmesinin sürümü veya yapısı desteklenmiyor.
- `Topology {label} {parsed} is negative.`

**Kaynak**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_EMPTY_SUBMESH_UNSUPPORTED`**

- Düzenleme bir alt ağı boş bırakacak; bu yeniden oluşturma yolu bunu yazamıyor.
- `A topology result must keep at least one triangle.`
- `An empty topology result cannot retain triangles.`

**Kaynak**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_FACE_ORIGIN_INVALID`**

- Çıktı yüzünün özgün yüzle geçerli bir eşlemesi yok.
- `Output triangle {position} names pre-operation face {face_index} outside [0, {previous.output_face_count}).`

**Kaynak**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_OPERATION_NOT_REBUILDABLE`**

- Bu topoloji işlemi tam yazıcının desteklediği işlem kümesinin dışındadır.
- `Topology provenance was submitted without an authorized topology change.`

**Kaynak**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py), [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_PAC_INDEX_LIMIT_EXCEEDED`**

- Bölüm PAC köşe veya indis kapasitesini aşıyor.

**Kaynak**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_PROTECTED_BYTES_DIVERGE`**

- Tam yazmanın koruması gereken baytlar beklenmedik biçimde değişti.

**Kaynak**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_PROVENANCE_REQUIRED`**

- Düzenlemenin özgün geometriye ilişkin kullanılabilir köken bilgisi yok.

**Kaynak**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_REVISION_DISCONTINUOUS`**

- Zincirlenmiş topoloji düzenlemeleri kesintisiz bir revizyon geçmişi oluşturmuyor.

**Kaynak**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_SKIN_INFLUENCE_CAPACITY_EXCEEDED`**

- Türetilen köşe, desteklenen satırın saklayabileceğinden fazla kemik etkisi gerektiriyor.

**Kaynak**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_VERTEX_ORIGIN_INVALID`**

- Çıktı köşesinin kaynak indisleri veya karışım ağırlıkları geçersiz.
- `Output vertex {index} has more than one blend derivation.`
- `Output vertex {output_index} copies pre-operation vertex {copy_index} outside [0, {previous_count}).`
- `Output vertex {output_index} has neither a copy source nor a blend derivation.`
- `Output vertex {output_index} is both a copy and a blend derivation.`
- `Topology weight {value} is not a real number.`
- `Topology weight {value} must be finite and strictly positive.`
- `Vertex blend factor {parsed_factor} must lie strictly between 0 and 1.`
- `Vertex blend for output vertex {index} references a pre-operation vertex outside [0, {previous_count}).`
- `Vertex blend must carry index, left, right, and factor; got {len(values)} value(s).`
- `Vertex blend names output vertex {index} outside [0, {output_vertex_count}).`
- `Vertex blend(s) {missing} do not correspond to a derived output vertex.`
- `Vertex origin has no parents.`
- `Vertex origin has {len(raw_parents)} parent(s) but {len(raw_weights)} weight(s).`
- `Vertex origin merged to a non-positive parent weight.`
- `Vertex origin normalization produced a non-positive weight.`
- `Vertex origin parent {parent} is outside the original vertex range [0, {original_vertex_count}).`
- `Vertex origin weights do not sum to a positive total.`
- `Vertex origin weights sum to {math.fsum(normalized)} after normalization.`

**Kaynak**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

</details>

<a id="errors-mesh_validation"></a>

<details>
<summary><strong>Ağ doğrulaması ve içe aktarma</strong></summary>

Bulgular ağ ayrıştırma, içe aktarma incelemesi, işlem doğrulaması ve dışa aktarma kontrollerinden gelir. Engelleyici bulgu ilgili yeniden oluşturmayı durdurur; uyarı ve farklar incelenmelidir. Belirtilen parçayı, yüzü, köşeyi, malzemeyi veya yardımcı dosyayı düzeltip yeniden doğrulayın. Eşleşen özgün dosyaları ve kimlik verilerini saklayın. Uyumsuz değiştirmeyi zorlamak yerine silinen yardımcı dosyaları geri yükleyin veya desteklenen düzenlemeyi kullanın. Değişmemiş geçerli girdi de hata veriyorsa raporda belirtin.

**`BONE_DATA_CHANGED`**

- `A direct topology vertex did not preserve its original bone indices or weights.`
- `Bone indices or weights changed.`
- `Topology output does not carry one skin row per output vertex.`

**Kaynak**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`EMPTY_MESH_ASSET`**

- `MeshAsset has no LODs.`

**Kaynak**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`FALLBACK_SCAN_REBUILD_BLOCKED`**

- `Fallback-scan mesh layouts are preview-only until explicitly overridden.`

**Kaynak**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`INVALID_INDEX_RANGE`**

- `Index buffer references a missing vertex.`

**Kaynak**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`INVALID_VERTEX_POSITION`**

- `Vertex position is NaN, infinite, or malformed.`

**Kaynak**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`LOD_COUNT_CHANGED`**

- `LOD count changed.`

**Kaynak**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`MATERIAL_SLOT_COUNT_CHANGED`**

- `Material slot count changed.`

**Kaynak**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`NORMAL_DATA_MISSING`**

- `Original normals are not preserved.`

**Kaynak**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`RAW_VERTEX_RECORDS_CHANGED`**

- `A derived topology vertex must not carry a synthesized raw record.`
- `A direct topology vertex did not preserve its original raw record.`
- `Original raw vertex records were not preserved.`
- `Topology output does not carry one raw vertex record entry per output vertex.`

**Kaynak**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SOURCE_INDEX_COUNT_CHANGED`**

- `A topology-changed submesh must retain the original source index count.`
- `Submesh source index count changed.`

**Kaynak**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SOURCE_INDEX_MAP_MISSING`**

- `A topology-changed submesh must leave the same-count source index map empty.`
- `Each edited index must map back to an original source index.`

**Kaynak**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SOURCE_VERTEX_MAP_MISSING`**

- `Each edited vertex must map back to an original source vertex.`
- `Topology source vertex map does not match the validated vertex origins.`

**Kaynak**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SOURCE_VERTEX_OFFSET_CHANGED`**

- `A derived topology vertex must report no original record offset.`
- `A direct topology vertex did not preserve its original record offset.`

**Kaynak**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SUBMESH_COUNT_CHANGED`**

- `Submesh count changed.`

**Kaynak**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SUBMESH_INDEX_COUNT_CHANGED`**

- `Submesh index count changed.`

**Kaynak**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SUBMESH_VERTEX_COUNT_CHANGED`**

- `Submesh vertex count changed.`

**Kaynak**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`TANGENT_DATA_MISSING`**

- `Original tangent data is not preserved.`

**Kaynak**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`UNKNOWN_FIELDS_CHANGED`**

- `Unknown submesh fields were not preserved.`

**Kaynak**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`UNKNOWN_SECTIONS_CHANGED`**

- `Unknown binary sections were not preserved.`

**Kaynak**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`UV_DATA_MISSING`**

- `Original UV channel is not preserved.`

**Kaynak**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`VERTEX_STRIDE_CHANGED`**

- `Original vertex stride changed.`

**Kaynak**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`blocked_edit_operation`**

- `Edit operation is blocked by default: {name}.`

**Kaynak**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`bone_weight_row_mismatch`**

- `Bone index and weight row lengths differ.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`bounds_mismatch`**

- `Geometry extends outside stored mesh bounds; update bounds before export.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`capture_file_collected`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`capture_file_timeout`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`degenerate_face`**

- `Face uses the same vertex more than once.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`disallowed_edit_operation`**

- `Edit operation is not allowed by sidecar rules: {name}.`

**Kaynak**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`duplicate_face`**

- `Duplicate triangle found.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`empty_mesh`**

- `Mesh has no parts to export.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`empty_part`**

- `Mesh part has no vertices.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`existing_game_window_running`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`calibrate_crimson_startup.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/calibrate_crimson_startup.py)

**`hair_output`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`mesh_service_rebuild.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_service_rebuild.py)

**`import_failed`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`mesh_pipeline.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/mesh_pipeline.py)

**`inferred_parse_confidence`**

- `Parser confidence is inferred; verify the no-op round-trip before final rebuild.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`invalid_bone_index`**

- `Vertex references an invalid or missing bone.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`invalid_bone_weight`**

- `Vertex has an invalid bone weight.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`invalid_face`**

- `Face is not a valid triangle.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`invalid_face_index`**

- `Face references a missing vertex.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`invalid_operation_submesh`**

- `Edit operation targets a missing submesh.`

**Kaynak**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`invalid_safe_skin_weight_row`**

- `Safe PAC skin-weight rows must contain one to six unique slots from the original palette and finite, nonnegative normalized weights.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`invalid_vertex_position`**

- `Vertex position is missing or non-finite.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`large_scale_bounds`**

- `Mesh bounds are very large; verify scale before export.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`lod_count_changed`**

- `LOD count changed; LOD replacement is blocked by default.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`lod_identity_changed`**

- `LOD identity metadata was not preserved.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`lod_submesh_count_changed`**

- `LOD submesh count changed; topology replacement is blocked by default.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`material_slot_changed`**

- `Material slot changes are blocked by default; preserve the original material unless an explicit safe material operation exists.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`material_slot_count_changed`**

- `Material slot count changed; material replacement is blocked by default.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`material_slot_count_mismatch`**

- `Edited part count differs from original material slot count.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`mesh_edit_dotnet_save_failed`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`tab_dotnet_launch.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/tab_dotnet_launch.py)

**`missing-sidecars`**

- `Material sidecars were not resolved. Import can continue, but texture bindings may be incomplete.`

**Kaynak**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`missing-uvs`**

- `Missing UVs can make textures invisible or incorrect in-game.`

**Kaynak**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`missing_edit_operation`**

- `Edit operation is missing.`

**Kaynak**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`missing_edit_operations`**

- `Imported OBJ sidecar rebuild requires explicit Mesh Editor v2 edit operations.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`missing_material_slot`**

- `Mesh part has no material slot.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`missing_normals`**

- `Normal count does not match vertex count.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`missing_referenced_texture`**

- `Referenced texture is not available: {texture}.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`missing_skeleton_metadata`**

- `Skinned mesh export needs linked skeleton metadata before export.{detail}`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`missing_tangents`**

- `Tangents/bitangents are missing; generate them before final export if the target shader needs them.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`missing_texture_reference`**

- `Mesh part has no referenced texture.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`no_op_roundtrip_not_passed`**

- `No-op round-trip status is {status}; rebuild is blocked.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`no_op_roundtrip_tolerant_differences`**

- `No-op round-trip passed with documented non-identical bytes.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`no_op_roundtrip_unexpected_differences`**

- `No-op round-trip has unexpected byte differences.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`operation_source_map_invalid`**

- `Same-count edit operation source vertex map contains invalid entries.`
- `Topology edit operation source vertex map contains invalid entries.`

**Kaynak**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`operation_source_map_missing`**

- `Safe edit operation requires a source vertex map for every edited vertex.`
- `Topology edit operation requires one source vertex map entry per output vertex.`

**Kaynak**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`operation_vertex_count_mismatch`**

- `Edit operation expected {operation.vertex_count} vertices but {target_description}.`
- `Topology edit operation expected {operation.vertex_count} vertices but submesh has {actual}.`

**Kaynak**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`original-sidecar-baseline-missing`**

- `The tool could not recover the original archive sidecar bindings for one or more selected targets, so binding-level compatibility checks are incomplete.`

**Kaynak**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`paired-pamlod-restored`**

- `Paired PAMLOD rebuild is prepared for {paired_lod_path}.`

**Kaynak**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`part_has_no_faces`**

- `Mesh part has no faces and will not render.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`pasted_copy_not_exact`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`mesh_pac_paste_fold.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/modding/mesh_pac_paste_fold.py)

**`pose_completed`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`pose_failed`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`pose_skipped`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`pose_unknown`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`preserved_unnormalized_bone_weights`**

- `Bone weights are not normalized, but they match the original asset and will be preserved.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`renderdoc_capture_launch_requested`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`replacement_mapping`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`mesh_replacement_output.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_replacement_output.py)

**`replacement_writer`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`mesh_service_rebuild.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_service_rebuild.py)

**`selected-sidecar-no-bindings`**

- `The selected material sidecar file(s) were loaded, but no supported material/texture bindings were detected. Import can continue, but compatibility checks are limited.`

**Kaynak**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`shutdown_failed`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`calibrate_crimson_startup.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/calibrate_crimson_startup.py)

**`shutdown_requested`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`calibrate_crimson_startup.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/calibrate_crimson_startup.py)

**`shutdown_skipped`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`calibrate_crimson_startup.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/calibrate_crimson_startup.py)

**`sidecar-binding-targets-changed`**

- `{len(changed)} sidecar binding locator(s) now point to different texture target(s). This can change how the model shades or make parts render incorrectly.`

**Kaynak**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`sidecar-bindings-added`**

- `{len(added)} extra sidecar binding locator(s) were added compared with the original archive sidecar. This is allowed, but it should be reviewed if the model is expected to remain game-compatible.`

**Kaynak**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`sidecar-bindings-missing`**

- `{len(missing)} original sidecar binding locator(s) are missing from the selected local sidecar set. Missing bindings can leave textures, masks, or support maps unassigned.`

**Kaynak**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`sidecar_material_name_changed`**

- `OBJ sidecar material changed for submesh {submesh_index}: expected {expected_material}, got {actual_material}.`

**Kaynak**: [`mesh_obj_importer.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/modding/mesh_obj_importer.py)

**`sidecar_texture_path_changed`**

- `OBJ sidecar texture changed for submesh {submesh_index}: expected {expected_texture}, got {actual_texture}.`

**Kaynak**: [`mesh_obj_importer.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/modding/mesh_obj_importer.py)

**`sidecar_warning`**

- `Sidecar import warning.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_layout_unproven`**

- `Safe skin-weight replacement requires the proven 40-byte pac_slot_u10x6 layout.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_operation_requires_exact_pac`**

- `Bone indices and weights must match the original asset unless an explicit safe skinning operation exists.`
- `Safe skin-weight replacement is available only for exact PAC LOD 0 output.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_palette_changed`**

- `Safe PAC skin-weight replacement requires the original submesh palette metadata.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_protected_influences_present`**

- `This PAC uses protected extra influence lanes, so its skin weights cannot be edited safely.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_source_map_changed`**

- `Safe PAC skin-weight replacement requires the original one-to-one LOD 0 source map.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_source_offsets_changed`**

- `Safe PAC skin-weight replacement requires every original vertex-record offset.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_topology_changed`**

- `Safe PAC skin-weight replacement requires unchanged vertex and face topology.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skinning_count_mismatch`**

- `An explicit skin-weight edit must retain complete bone index/weight rows.`
- `Bone index/weight rows must match vertex count.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skinning_data_changed`**

- `Bone indices and weights must match the original asset unless an explicit safe skinning operation exists.`
- `Safe skin-weight replacement is available only for exact PAC LOD 0 output.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`source_index_count_changed`**

- `Source index count was not preserved.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`source_vertex_map_invalid`**

- `Changed geometry source vertex map contains invalid entries.`
- `Changed geometry source vertex map disagrees with the validated topology origins.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`source_vertex_map_missing`**

- `Changed geometry requires a source vertex map for every edited vertex.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`source_vertex_offsets_changed`**

- `Source vertex offsets were not preserved.`
- `Topology source vertex offsets disagree with the validated vertex origins.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`submesh-count-drift`**

- `Static replacement changed the parsed output submesh count after mapped or empty draw sections were rebuilt. This is expected when replacing a mesh with a different part layout; review the static mapping summary if parts are missing.`
- `Submesh count changed compared with the original mesh. This can break bindings or make parts invisible.`

**Kaynak**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`submesh_index_count_changed`**

- `Submesh index count changed; topology replacement is blocked by default.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`submesh_vertex_count_changed`**

- `Submesh vertex count changed; topology replacement is blocked by default.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`supplemental-targets-restored`**

- `Recovered {len(mapped)} selected supplemental target path(s).`

**Kaynak**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`tangent_count_mismatch`**

- `Tangent count does not match vertex count.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`texture_reference_changed`**

- `Texture reference changes are blocked by default; preserve the original texture unless an explicit safe material operation exists.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`too_many_bone_influences`**

- `Vertex has more than {influence_limit} bone influences.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`topology_operation_contract_unsupported`**

- `Topology edit operation names an unsupported provenance contract.`

**Kaynak**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`topology_operation_metadata_missing`**

- `Topology edit operation is missing metadata: {', '.join(missing)}.`

**Kaynak**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`topology_operation_provenance_missing`**

- `Topology edit operation requires validated topology provenance on its submesh.`

**Kaynak**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`unknown_fields_changed`**

- `Unknown submesh fields were not preserved.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`unknown_parse_confidence`**

- `Parser confidence is unknown: {confidence}.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`unknown_sections_changed`**

- `Unknown binary sections were not preserved.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`unmapped-sidecar-targets`**

- `{len(unmapped)} selected sidecar file(s) could not be mapped back to archive targets. Examples: {_summarize_import_values(names)}.`

**Kaynak**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`unnormalized_bone_weights`**

- `Vertex bone weights are not normalized.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`unsafe_parse_confidence`**

- `Parser confidence is {confidence}; rebuild is blocked until the layout is exact or inferred.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`unsupported_edit_operation`**

- `Edit operation is not supported for safe rebuild: {name}.`

**Kaynak**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`unsupported_mesh_format`**

- `Unsupported game mesh format for export: {mesh_format or 'unknown'}.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`unsupported_operation_lod`**

- `Only LOD 0 edit operations are supported by the current rebuild path.`

**Kaynak**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`unsupported_pose_action`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`unsupported_{mesh_format}_topology_change`**

- `{mesh_format.upper()} export cannot use this topology change safely yet.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`untracked_edit_channel`**

- `Mesh channel changed without a matching safe edit operation: {channel}.`
- `Mesh submesh count changed without a matching safe edit operation.`

**Kaynak**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`uv_count_mismatch`**

- `UV count does not match vertex count.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`vertex_stride_changed`**

- `Original vertex stride was not preserved.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`zero_scale_bounds`**

- `Mesh bounds are effectively zero-sized.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`{code}_blocks_rebuild`**

- `{message} Rebuild is blocked until the sidecar metadata is restored or an explicit safe material operation exists.`

**Kaynak**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

</details>

<a id="errors-panels"></a>

<details>
<summary><strong>Ağ özetleri ve kurtarma</strong></summary>

Panel güncel özet veya doğrulama sonucu sağlayamıyor. Eski Python görüntüsü güncel yerel ağ gibi sunulmamalıdır. Etkin düzenlemenin bitmesini bekleyin, ağı yeniden seçip raporu yenileyin. Sorun sürerse son kabul edilen taslağı açıp hatayı bildirin. Eksik özet başarılı doğrulama değildir.

**`mesh_editor_ui_state_invariant_failed`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`ui_state_reducer.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/ui_state_reducer.py)

**`native_compare_snapshot_unavailable`**

- `native mesh editor compare summary unavailable; Python mesh state is stale`

**Kaynak**: [`mesh_service_uv.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_service_uv.py)

**`native_skeleton_snapshot_unavailable`**

- `native mesh editor skeleton summary unavailable; Python mesh state is stale`

**Kaynak**: [`mesh_service_rigging.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_service_rigging.py)

**`native_uv_snapshot_unavailable`**

- `native mesh editor UV summary unavailable; Python mesh state is stale`

**Kaynak**: [`mesh_service_uv.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_service_uv.py)

**`native_workspace_snapshot_unavailable`**

- `native mesh editor workspace summary failed; Python mesh state is stale`

**Kaynak**: [`mesh_service_uv.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_service_uv.py)

**`rebuild_cancelled`**

- `Rebuild report cancelled.`

**Kaynak**: [`tab_reports.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/tab_reports.py)

**`rebuild_worker_failed`**

- `Rebuild report failed.`

**Kaynak**: [`tab_reports.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/tab_reports.py)

**`unexpected_{panel_name.value}_summary_failure`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`tab_panel_state.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/tab_panel_state.py)

**`validation_worker_failed`**

- `Validation failed: {message}`

**Kaynak**: [`tab_reports.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/tab_reports.py)

**`{panel_name.value}_provider_unavailable`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`tab_panel_state.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/tab_panel_state.py)

</details>

<a id="errors-new_item"></a>

<details>
<summary><strong>Yeni Öğe Oluştur doğrulaması</strong></summary>

Kodlar öğe tanımından ve düzenleme kurallarından gelir. Belirtilen alan veya adım düzeltilecek yeri gösterir; hatalar planı veya çıktıyı engeller, uyarılar deneysel ya da olağandışı seçimleri açıklar. Aralıkları, kimlikleri ve gerekli adları düzeltin, öğe başvurularını yükleyin, uyumlu kayıtları seçin ve planı yenilemeden önce bekleyen yerleşim veya efektleri uygulayın. Eksik başvuru, şablonun veya oyun verisinin değiştiğini gösterebilir. Ham kimlikleri tahmin etmeyin.

**`authoring.invalid`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`controller.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/controller.py)

**`body_visibility.invalid`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`bonuses.levels`**

- `Choose each enhancement level at most once.`

**Kaynak**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`bonuses.range`**

- `Bonuses require a valid BuffInfo key and signed parameter level.`

**Kaynak**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`buy_price.duplicate`**

- `Level {edit.level} prices item {edit.item_key} twice.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`buy_price.level`**

- `Enchant level {edit.level} is negative.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`buy_price.not_in_template`**

- `Level {edit.level} of {template.internal_name} has no buy price in item {edit.item_key}.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`buy_price.range`**

- `Prices are unsigned 32-bit; {edit.price} is not.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`desc_key.needed`**

- `The template has a description; the clone needs a description key too (leave both keys unset to allocate them together).`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`desc_key.same_as_name`**

- `The description key must differ from the name key.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.emitters.invalid`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.layer.invalid`**

- `Invalid layer name or visibility.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.layers.limit`**

- `An item supports at most 16 effect layers.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.look.color`**

- `The effect look's colour is three components between 0 and 1.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.look.unproven`**

- `A look edits the cloned effect's named colours, brightness, particle scale, spawn counts and lifetimes in place; which of them the game honours is unproven until the first in-game look.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.look.{name}`**

- `The effect look's {name} is a factor between 0.05 and 20 (1 = as shipped).`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.offset`**

- `The effect position is three metre-scale numbers within 5 of the item's origin.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.rotation`**

- `The effect rotation is three Euler degrees about the item's axes (x, then y, then z), each within 180.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.scale`**

- `The effect scale is a factor between 0.01 and 10.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.shape`**

- ``An effect is named `<stem>.<kind>.effect`, with a shipped level, action, gimmick, system or sequencer reference.``

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.unknown`**

- `No shipped effect is named {stem}.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.unproven`**

- `The visual effect is grafted into every compatible prefab the item owns as an EffectComponent. Compatibility is checked structurally; verify the final placement and fit in game.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`enhancement.own_unproven`**

- `Cloned enhancement rows are unproven in game; sharing the template's rows is the verified form.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`enhancement.shared`**

- `The item enhances through the template's own transition rows, which name the template.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`glow.invalid`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`icon.generated_for_template_model`**

- `A generated icon on the template's model will look like the template's icon; that is allowed, but check it is what you want.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`internal_name.empty`**

- `Give the item an internal name.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`internal_name.same_as_template`**

- `The clone needs its own internal name.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`internal_name.shape`**

- `Internal names are ASCII letters, digits and underscores, starting with a letter, at most 64 characters.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`internal_name.taken`**

- `An item named {name} already exists.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_behavior.invalid`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_definition.invalid`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_groups.ignored`**

- `The listed item groups are ignored while the template's groups are selected.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_groups.unknown`**

- `Unknown item group key(s): {', '.join((str(k) for k in unknown))}.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_inventory.invalid`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_key.range`**

- `Item keys are positive 32-bit integers.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_key.taken`**

- `Item key {spec.item_key} is already used.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_property.range`**

- `{name} must be an integer in 0..{maximum}.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_settings.invalid`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_settings.use_model`**

- `Inventory-use templates keep their source appearance; equipment model and effect authoring require an equipment template.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_stats.invalid`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`max_stack.range`**

- `Max stack count is a positive 32-bit integer.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`model_placement_not_applied`**

- `{self.model_import.label} is imported but its placement is not applied yet: step 3, Apply the placement.`

**Kaynak**: [`controller.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/controller.py)

**`names.empty`**

- `The {code} display name is empty; leave the language out to fall back to English.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`names.english_missing`**

- `An English display name is required; other languages default to it.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`names.language_unknown`**

- `{code} is not one of the shipped language tables.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.insert_unsupported`**

- `Adding a stock entry is not available in this build; swap an existing entry instead.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.none`**

- `No shop placement: the item will exist but nothing in the game hands it out.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.old_item_missing`**

- `Choose which stock entry the new item replaces.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.old_item_not_in_store`**

- `{store} does not stock {placement.old_item_name}.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.price`**

- `A placement price is a non-negative 32-bit integer.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.price_ignored`**

- `StoreInfo entries carry no price of their own; the shop prices the item from its buy-price list, so this price is not written.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.price_missing`**

- `No shop price is set. Add one before placing the item in a shop.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.stock_count`**

- `A stock count is 1 or more (0xFFFFFFFF for unlimited).`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.store_missing`**

- `Choose a store.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.store_unknown`**

- `There is no store named {store}.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.swap_not_for_dmm`**

- `DMM can only add stock lines, so a Swap placement cannot be sent to DMM or written as a DMM mod folder. Choose Add to shop for an item that goes to DMM.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`price.duplicate`**

- `Item {edit.item_key} is priced twice.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`price.not_in_template`**

- `{template.internal_name} has no price in item {edit.item_key}.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`price.range`**

- `Prices are unsigned 32-bit; {edit.price} is not.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`recipes.inputs`**

- `Recipe inputs need a supported item or group and a positive quantity.`

**Kaynak**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`recipes.keys`**

- `Choose each valid source recipe once.`

**Kaynak**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`recipes.outputs`**

- `Recipe outputs require valid quantities and enhancement levels.`

**Kaynak**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`rewards.route`**

- `Choose a supported reward consumer, entry and quantity range.`

**Kaynak**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`shader_controls.invalid`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`slots.capacity`**

- `The selected perks need more slots. Increase capacity or explicitly remove perks.`

**Kaynak**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py), [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`slots.experimental`**

- `More than five slots is experimental.`

**Kaynak**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`slots.no_stat_block`**

- `The template's socket boundary has not been decoded.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`slots.range`**

- `Each slot needs an item key and positive unlock amount; values must fit u32.`

**Kaynak**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`slots.too_many`**

- `At most eight socket slots fit the supported row.`

**Kaynak**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`slots.unknown_material`**

- `A socket unlock material is missing from the active item table.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`sockets.no_stat_block`**

- `{template.internal_name}'s stat block did not decode, so its socket items cannot be replaced.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`sockets.not_gear`**

- `Not Abyss Gear socket items (nothing shipped embeds them): {', '.join((str(k) for k in odd))}.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`sockets.range`**

- `Socket items are positive 32-bit item keys.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`sockets.too_many`**

- `At most {MAX_SOCKET_ITEMS} socket items fit the row.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`sockets.unknown_item`**

- `Not item keys: {', '.join((str(k) for k in unknown))}.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`sockets.unproven`**

- `No shipped item carries more than {MAX_SHIPPED_SOCKET_ITEMS} socket items; more is unproven in game.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stat.duplicate`**

- `Level {edit.level} sets stat {edit.status_key} twice.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stat.level`**

- `Enchant level {edit.level} is negative.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stat.not_in_template`**

- `Level {edit.level} of {template.internal_name} has no {edit.status_key} entry; adding stats needs the stat-block rebuild, which this build does not have.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stat.range`**

- `Stat values are signed 32-bit; {edit.value} is not.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stat.unknown_status`**

- `{edit.status_key} is not a StatusInfo key.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stem.same_as_template`**

- `The new model family needs its own stem.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stem.shape`**

- `Model stems are lowercase letters, digits and underscores, at most 64 characters, no path separators.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stem.taken`**

- `Stem {stem} cannot be used: {reason}.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stem.unused`**

- `A stem was given but the item keeps the template's model and icon, so it is not used.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`surface_settings.invalid`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`template.mismatch`**

- `The snapshot describes a different template than the spec names.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`template.missing`**

- `Choose a template item.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`template.no_owned_stems`**

- `{template.internal_name} owns no prefab stems to clone (all of its parts are borrowed).`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`template.no_stat_block`**

- `{template.internal_name}'s stat block did not decode; stats and prices cannot be edited on this template.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`template.not_equipment`**

- `{template.internal_name} has no equip type; only equipment can be cloned into a new item.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`template.placement`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`template.unknown`**

- `Item {template.key} is not in the table.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`translucency.invalid`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`variant.dye`**

- `Dye assignments need exact names and three supported slot indices.`

**Kaynak**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`variant.glow`**

- `Variant glow needs three color components and a supported intensity.`

**Kaynak**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`variant.material`**

- `Choose a supported variant material route.`

**Kaynak**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`variant.placement`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`variant.translucency`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`variant_placement_not_applied`**

- `Apply the imported placement for {state.appearance.model_path} in step 3.`

**Kaynak**: [`controller.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/controller.py)

**`{field_name}.shape`**

- `Localisation keys are short ASCII identifiers.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`{field_name}.taken`**

- `Localisation key {value} already exists.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`{field_name}.unconventional`**

- `The game derives this key from the item key; a different key is carried in the row but the name stays blank in game. Leave it unset to allocate the derived one.`

**Kaynak**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

</details>

<a id="errors-dds"></a>

<details>
<summary><strong>DDS doku incelemesi</strong></summary>

Kontroller doku kullanımı veya dışa aktarımı öncesi DDS başlığını, biçimi, boyutları, mipmap'leri ve veriyi inceler. Ölümcül bulgular güvensiz veriyi reddeder. Özgün dokuyu desteklenen biçimde tam mipmap zinciriyle yeniden aktarın; kesilmiş dosyaları ve boş alanı kontrol edin. Teknik haritaları koruyun. Geçerli veri veya gerekli PATHC kaydı gibi bilgiler biçimi açıklar; bozulma bildirimi değildir.

**`bad_dimensions`**

- `DDS dimensions are invalid: {width}x{height}.`

**Kaynak**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`bad_header_size`**

- `DDS header size is {header_size}, expected 124.`

**Kaynak**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`bad_magic`**

- `DDS magic is missing.`

**Kaynak**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`bad_pixel_format_size`**

- `DDS pixel format size is {pf_size}, expected 32.`

**Kaynak**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`depth_zero`**

- `DDS depth field is 0; preserve the target template/PATHC context for Crimson replacements.`

**Kaynak**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`dx10_header_too_short`**

- `DDS declares a DX10 header, but the 20-byte DX10 payload is missing.`

**Kaynak**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`effective_last4`**

- `Effective Crimson last4 class is 0x{effective_last4}.`

**Kaynak**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`header_too_short`**

- `DDS header is too short: {len(blob)} bytes.`

**Kaynak**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`last4_mismatch`**

- `DDS header last4 is 0x{crimson_last4_header}; expected 0x{effective_last4} for this path/format.`

**Kaynak**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`mip_count_zero`**

- `DDS mip count field is 0; treating it as 1.`

**Kaynak**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`missing_mips`**

- `DDS mip chain has {mip_count} level(s); {expected_mips} would be a full chain for {width}x{height}.`

**Kaynak**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`non_power_of_two_dims`**

- `DDS dimensions are not powers of two: {width}x{height}.`

**Kaynak**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`overlay_patched`**

- `DDS header last4 already matches 0x{effective_last4}.`

**Kaynak**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`payload_size_valid`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`payload_truncated`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`requires_pathc`**

- `DDS format {dds_format or dxgi_format} uses DX10 metadata and should be registered through PATHC/manifest metadata.`

**Kaynak**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`unknown_alpha_layout`**

- `DDS uses an unsupported alpha-only layout: bits={rgb_bit_count}.`

**Kaynak**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`unknown_dxgi_format`**

- `DDS uses an unknown DXGI format id: {dxgi_format}.`

**Kaynak**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`unknown_fourcc`**

- `DDS uses an unknown legacy FOURCC: {pretty_fourcc}.`

**Kaynak**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`unknown_luminance_layout`**

- `DDS uses an unsupported luminance layout: bits={rgb_bit_count}.`

**Kaynak**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`unknown_pixel_format_flags`**

- `DDS uses unsupported pixel format flags: 0x{pf_flags}.`

**Kaynak**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`unknown_rgb_layout`**

- `DDS uses an unsupported RGB layout: bits={rgb_bit_count}.`

**Kaynak**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

</details>

<a id="errors-materials"></a>

<details>
<summary><strong>Malzemeler ve doku bağlantıları</strong></summary>

Tanılar içe aktarılan malzeme incelemesinden, önizleme sentezinden ve paket malzemesi kontrollerinden gelir. Eksik dosyalar, yanlış doku rolleri, desteklenmeyen gölgelendirici özellikleri veya değişmiş yardımcı dosyalar neden olabilir. Doğru dokuları yeniden bağlayın; alfa, renk uzayı, normal haritaları ve paketlenmiş kanalları kontrol edin. Sentez veya yedek yol bilgileri önizleme kararlarını açıklar; oyun modunun bozuk olduğunu kanıtlamaz. Malzemeyi ve dışa aktarılan bağımlılıkları inceleyin; başarılı önizleme oyun uyumluluğu değildir.

**`base_texture_used_as_emissive`**

- `Same DDS is bound to both base/color and emissive parameters; source emissive authority is ambiguous.`

**Kaynak**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`compiler_failed`**

- `{type(exc).__name__}: {exc}`

**Kaynak**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`compiler_fallback`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`compiler_manifest_invalid`**

- `canonical material compiler exceeded the generated-channel limit`
- `canonical material compiler returned an invalid generated-channel list`
- `canonical material compiler returned an invalid submesh list`
- `canonical material compiler returned an invalid submesh row`
- `canonical material compiler returned invalid channel metadata`

**Kaynak**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`compiler_owner_conservation_failed`**

- `generated PAC channels were rejected because their exact material owner was not conserved`

**Kaynak**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`generated_base_luminance_capped`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`generated_channel_encode_failed`**

- `{encode_channel}: {type(exc).__name__}: {exc}`

**Kaynak**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`generated_channel_missing`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`generated_channel_outside_owned_root`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`inspection_failed`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`material_synthesis_budget_exceeded`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`material_synthesis_fallback`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`missing_payload`**

- `DDS payload bytes and source file are unavailable.`

**Kaynak**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`multi_role_texture_binding`**

- `DDS has multiple material binding roles; verify routing is intentional.`

**Kaynak**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`neutral_metal_base_synthesized`**

- `weapon/armor metal had no reliable full base albedo; neutral base seeded from vertex/material/category hints`

**Kaynak**: [`native_preview_material_contract.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/native_preview_material_contract.py)

**`no_reliable_full_base_albedo`**

- `Crimson texturelayer diffuse inputs were retained as masked layer contribution, not whole-surface albedo`

**Kaynak**: [`native_preview_material_contract.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/native_preview_material_contract.py)

**`normal_format_not_bc5`**

- `Normal texture is not BC5; verify tangent-space XY packing and normal Y policy.`

**Kaynak**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`normal_srgb_format`**

- `Normal texture uses an sRGB format; normals should be linear.`

**Kaynak**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`normal_y_policy`**

- `Normal Y policy is recorded for preview/export review.`

**Kaynak**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`normal_y_policy_unconfirmed`**

- `Normal source filename did not declare green_up/directx; verify Y was not flipped incorrectly.`

**Kaynak**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_alpha_from_texture_channel`**

- `Source packed material texture alpha channel carries technical data, not visible opacity.`
- `Source texture alpha channel carries visible opacity evidence.`

**Kaynak**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_alpha_intent_without_opacity_evidence`**

- `Material name/class implies glass or translucent response, but no alpha/opacity source channel was found.`

**Kaynak**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_alpha_without_opacity_texture`**

- `Source material declares alpha but no opacity/alpha texture slot is present.`

**Kaynak**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_base_texture_bound_as_emissive`**

- `Texture name/path looks like a base color texture but is routed through an emissive slot.`

**Kaynak**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_base_texture_bound_as_normal`**

- `Texture name/path looks like a base color texture but is routed through a normal slot.`

**Kaynak**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_emissive_scalar_no_texture`**

- `Source material has emissive scalar/color data but no emissive texture.`

**Kaynak**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_legacy_fixed_function_workflow`**

- `Source material uses legacy fixed-function/scalar channels rather than glTF PBR workflow.`

**Kaynak**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_material_response_texture_bound_as_base`**

- `Texture name/path looks like packed material response data but is routed through a base color slot.`

**Kaynak**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_missing_base_color`**

- `Source material has no base-color texture in the package preview model.`

**Kaynak**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_missing_emissive`**

- `Source material has no emissive texture or scalar hint.`

**Kaynak**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_missing_metalness`**

- `Source material has no metalness texture or scalar hint; preview/export must use defaults or target response.`

**Kaynak**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_missing_roughness`**

- `Source material has no roughness texture or scalar hint; preview/export must use defaults or target response.`

**Kaynak**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_missing_roughness_metalness`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_missing_{channel}`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_packed_a_channel_technical`**

- `Source packed material texture alpha channel carries technical data, not visible opacity.`
- `Source texture alpha channel carries visible opacity evidence.`

**Kaynak**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_spec_gloss_derived_material_channels`**

- `Specular/glossiness source channels will derive roughness/metalness for Crimson material masks.`

**Kaynak**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_spec_gloss_texture_as_base_color`**

- `Specular/gloss texture appears to be used as base color; verify source workflow routing.`

**Kaynak**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_spec_gloss_texture_bound_as_base`**

- `Texture name/path looks like specular-glossiness data but is routed through a base color slot.`

**Kaynak**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_vertex_alpha_opacity`**

- `Source material has vertex alpha opacity data.`

**Kaynak**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_vertex_color_present`**

- `Source material has vertex color data that can tint or replace base color.`

**Kaynak**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`technical_slot_srgb_format`**

- `Technical/material slot uses sRGB format; packed scalar channels should be linear.`

**Kaynak**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`texture_bound_to_visible_and_technical_roles`**

- `Same DDS is bound to visible color/emissive and technical material roles.`

**Kaynak**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`texturelayer_kept_masked`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`native_preview_material_contract.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/native_preview_material_contract.py)

**`uncompressed_channel_order`**

- `Uncompressed DDS channel order detected: {channel_order.upper()}. Verify RGBA/BGRA expectations.`

**Kaynak**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`visible_color_linear_format_review`**

- `Visible color DDS is not marked sRGB; verify intended color space.`

**Kaynak**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`visible_color_technical_format`**

- `Visible color slot uses a scalar/vector technical DDS format.`

**Kaynak**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

</details>

<a id="errors-independent"></a>

<details>
<summary><strong>Bağımsız öğeler ve kayıt kanıtları</strong></summary>

Bunlar deneysel bağımsız öğeler için yalıtım ve kanıt tanılarıdır. Paylaşılan dosyaları, bağımlılıkları veya değişmiş ya da eksik oturum kanıtlarını açıklar; kayıt güvenliğini kanıtlamaz. Tutarlı paket seçimini ve eşleşen makbuzu geri yükleyin, doğrulanmış yedekleri saklayın ve belgelenmiş kurtarma yolunu izleyin. Uyumsuzluğu gizlemek için makbuzu değiştirmeyin veya yalnızca bilgi koduna dayanarak kayıt içinden öğe silmeyin.

**`:bindings`**

- `Retained provider bindings have not changed.`

**Kaynak**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`:environment`**

- `Executable, recorded runtime files, compiler and physical underlay remain the same.`

**Kaynak**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`:other-packages`**

- `Other selected package content and bindings remain the same.`

**Kaynak**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`:provider`**

- `Provider presence follows the intended experiment stage.`

**Kaynak**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`:restored-context`**

- `Restored package content, bindings, source contracts and prepared output match the baseline.`

**Kaynak**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`:same-absent-context`**

- `The prepared absent-provider context stayed the same.`

**Kaynak**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`:selected-files`**

- `Every explicitly selected save file exists in this copy.`

**Kaynak**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`absent-load-input`**

- `The absent-provider load starts with the original selected save bytes.`

**Kaynak**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`absent-load-no-save`**

- `The selected save bytes did not change during the reported load-only case.`

**Kaynak**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`added-proposed-provider`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`virtual_session_receipt.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_session_receipt.py)

**`baseline-provider`**

- `The baseline selects the provider virtually.`

**Kaynak**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`borrowed-contribution-resources`**

- `Decoded contribution references still reach borrowed source resources.`

**Kaynak**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`changed-proposed-context`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`virtual_session_receipt.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_session_receipt.py)

**`changed-proposed-provider`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`virtual_session_receipt.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_session_receipt.py)

**`existing-content-edits`**

- `The package intentionally owns assignments to existing game content.`

**Kaynak**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`missing-proposed-provider`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`virtual_session_receipt.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_session_receipt.py)

**`new-absent-save`**

- `The reported absent-provider save has different selected bytes; this alone does not prove a game write.`

**Kaynak**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`no-new-item`**

- `The package does not define a new inventory item.`

**Kaynak**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`package-dependency`**

- `The contribution depends on other packages with exact installation pins.`

**Kaynak**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`restore-new-save-input`**

- `The restored-provider load starts with the newly written copy, not the original recovery save.`

**Kaynak**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`restore-save-attempt-input`**

- `The restored-provider case retains the attempted-save bytes. A failed or unknown attempt does not establish a committed save.`

**Kaynak**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`restored-load-no-save`**

- `The selected save bytes stayed unchanged during the restored-provider load-only case. Different bytes, including possible autosaves, leave this sequence inconsistent and unverified.`

**Kaynak**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`shared-file-composition`**

- `This backend composes shared game files. Native independent registration and resource discovery are not proven.`

**Kaynak**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`shared-integration`**

- `Acquisition changes add membership to existing shop or item-group records.`

**Kaynak**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`unknown-proposed-context`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`virtual_session_receipt.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_session_receipt.py)

**`unverified-resource-assessment`**

- `No final resource ownership assessment was captured.`

**Kaynak**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`unverified-resource-boundaries`**

- `The resource graph lists unverified boundaries or a partial edge inventory.`

**Kaynak**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

</details>

<a id="errors-capture"></a>

<details>
<summary><strong>Yakalama ve karşılaştırma tanıları</strong></summary>

Bu kimlikler yakalama ve karşılaştırma araçlarından gelir. Bazıları başarıyı, diğerleri erişilemeyen veya referanstan farklı pencere, görüntü ya da karşılaştırmayı bildirir. Hedef pencereyi, odağı, yakalama izinlerini ve eşleşen referans koşullarını kontrol edin. Renk ve parlaklık farkları inceleme ipuçlarıdır; otomatik düzeltme veya oyun doğruluğu kanıtı değildir. Özgün görüntüyü ve tanı ayrıntılarını koruyun.

**`capture_blocked`**

- `Start/load the game, then rerun capture or pass --launch-game when launch is intended.`

**Kaynak**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`client_to_screen_failed`**

- `Could not map game client point to screen.`

**Kaynak**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`comparison_unavailable`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`focus_failed`**

- `Game window did not have focus after prompt interaction.`
- `Game window did not have focus; skipped key {key_label}.`
- `Game window did not have focus; skipped window capture.`
- `Game window did not have focus; skipped {button_key} mouse click.`

**Kaynak**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`game_exe_missing`**

- `Crimson Desert executable is missing: {exe}`

**Kaynak**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`game_launch_failed`**

- `Could not launch Crimson Desert: {exc}`

**Kaynak**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`game_launch_requested`**

- `Launched Crimson Desert process.`

**Kaynak**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`game_window_not_found`**

- `No running Crimson Desert game window was found.`

**Kaynak**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`increase_masked_detail_contrast`**

- `Preview has weaker masked detail contrast than the reference; increase masked detail contrast before brightness hacks.`

**Kaynak**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`increase_masked_gold_strength`**

- `Reference contains gold that preview under-represents; raise masked gold strength or mask contrast.`

**Kaynak**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`increase_masked_green_strength`**

- `Reference contains green that preview under-represents; raise masked green strength or mask visibility.`

**Kaynak**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`increase_masked_silver_strength`**

- `Reference contains silver that preview under-represents; raise masked silver strength or neutral metal base visibility.`

**Kaynak**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`increase_preview_luma_or_source_brightness`**

- `Preview is darker than the reference; raise source brightness slightly or lift the neutral metal base/tone response.`

**Kaynak**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`increase_red_gem_or_emissive_strength`**

- `Reference contains red that preview under-represents; check gem base/emissive color and red channel handling.`

**Kaynak**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`increase_tint_or_mask_saturation`**

- `Preview is less saturated than the reference; increase tint strength or masked green/gold/silver layer visibility.`

**Kaynak**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`key_send_failed`**

- `Could not send key {key_label} to game window.`

**Kaynak**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`key_sent`**

- `Sent key {key_label} to game window.`

**Kaynak**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`lower_roughness_or_raise_reflection`**

- `Preview lacks highlights; lower roughness or raise specular/environment reflection.`

**Kaynak**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`missing_masked_details`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`mouse_click_sent`**

- `Sent {button_key} mouse click to game window.`

**Kaynak**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`mouse_move_failed`**

- `Could not move cursor inside game window.`

**Kaynak**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`raise_roughness_or_reduce_reflection`**

- `Preview has too many highlights; raise roughness or reduce specular/environment reflection.`

**Kaynak**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`reduce_blue_gem_or_check_channel_swizzle`**

- `Preview has more blue than the reference; check gem base/emissive color and possible red/blue channel swizzle.`

**Kaynak**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`reduce_preview_luma_or_source_brightness`**

- `Preview is brighter than the reference; lower source brightness or compress the metal base tone response.`

**Kaynak**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`reduce_tint_or_mask_saturation`**

- `Preview is more saturated than the reference; reduce tint strength or masked layer saturation.`

**Kaynak**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`source_missing`**

- [Eksik dosyalar veya kaynaklar](#errors-recovery-missing)
- `Source mod directory is missing: {source}`

**Kaynak**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`too_bright`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`too_dark`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`too_dull`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`too_glossy`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`too_matte`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`too_saturated`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`unexpected_blue`**

- Ek ayrıntı, başarısız değeri veya bağımlılığı belirtir. Bu bölümün kurtarma yönergelerini izleyin.

**Kaynak**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`unexpected_mod_name`**

- `Refusing to sync anything except TestRunSword.`

**Kaynak**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`unsupported_mouse_button`**

- `Unsupported mouse button: {button}`

**Kaynak**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`unsupported_platform`**

- `In-game window capture is only available on Windows.`
- `Key send is only available on Windows.`
- `Mouse input is only available on Windows.`
- `Window capture is only available on Windows.`
- `Window interaction is only available on Windows.`

**Kaynak**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`window_capture_failed`**

- `Could not capture game window: {exc}`

**Kaynak**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`window_captured`**

- `Captured game client area.`

**Kaynak**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`window_interacted_for_keyboard_prompts`**

- `Focused game window and clicked inside client area.`

**Kaynak**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`window_rect_empty`**

- `Game client bounds were empty.`

**Kaynak**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`window_rect_failed`**

- `Could not read game client bounds.`

**Kaynak**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

</details>

<a id="error_messages_archive"></a>

### Arşiv hata iletileri

[Tam ileti listesini aç](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/tr/archive.txt)

<a id="error_messages_formats"></a>

### Dosya biçimi hata iletileri

[Tam ileti listesini aç](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/tr/formats.txt)

<a id="error_messages_mesh"></a>

### Ağ ve düzenleme hata iletileri

[Tam ileti listesini aç](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/tr/mesh.txt)

<a id="error_messages_materials"></a>

### Malzeme hata iletileri

[Tam ileti listesini aç](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/tr/materials.txt)

<a id="error_messages_textures"></a>

### Doku hata iletileri

[Tam ileti listesini aç](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/tr/textures.txt)

<a id="error_messages_items"></a>

### Öğe oluşturma hata iletileri

[Tam ileti listesini aç](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/tr/items.txt)

<a id="error_messages_placement"></a>

### Yerleştirme ve animasyon hata iletileri

[Tam ileti listesini aç](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/tr/placement.txt)

<a id="error_messages_packages"></a>

### Paket ve kurtarma hata iletileri

[Tam ileti listesini aç](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/tr/packages.txt)

<a id="error_messages_independent"></a>

### Bağımsız öğe ve yükleyici hata iletileri

[Tam ileti listesini aç](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/tr/independent.txt)

<a id="error_messages_translations"></a>

### Çeviri ve sağlayıcı hata iletileri

[Tam ileti listesini aç](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/tr/translations.txt)

<a id="error_messages_settings"></a>

### Ayar ve başlangıç hata iletileri

[Tam ileti listesini aç](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/tr/settings.txt)

<a id="error_messages_capture"></a>

### Yakalama ve araştırma hata iletileri

[Tam ileti listesini aç](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/tr/capture.txt)

<a id="error_messages_other"></a>

### Diğer uygulama hata iletileri

[Tam ileti listesini aç](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/tr/other.txt)

<a id="external_errors"></a>

### Windows ve dış araç hataları

Tam iletiyi, araç adını, işlemi ve hatanın numaralandırma sistemini saklayın. Windows hatası, HTTP durumu, HRESULT, yerel durum ve süreç çıkış kodu farklı sistemlerdir. Aynı ondalık sayı her birinde farklı anlama gelebilir; tek başına çıkış kodu 1 veya 2 belirli bir CDMW hatasını tanımlamaz.

Windows dosya hatalarında 2 veya 3 genellikle eksik dosya ya da yol; 5 erişim reddi; 32 veya 33 paylaşım ya da kilit çakışması; 112 dolu disk; 123 veya 206 geçersiz ya da çok uzun ad anlamındadır. Bildirilen yolu ve işlemi kontrol edin. Bu anlamlar Win32 hata numaraları içindir, herhangi bir süreç çıkış kodu için değil.

Windows yükleyici hataları 126, 127 veya 193 eksik bağımlılığı, eksik giriş noktasını veya uyumsuz yürütülebilir dosyayı gösterebilir. Adı geçen program mevcutken bir bağımlılığı eksik olabilir. Tam ve eşleşen dağıtımı geri yükleyip yardımcının başlangıç ayrıntılarını inceleyin.

NTSTATUS 0xC0000005 erişim ihlalini; 0xC000007B geçersiz ikili dosya biçimini; 0xC0000135 eksik DLL'yi; 0xC0000142 DLL başlatma hatasını belirtir. Günlük, aynı 32 bit değeri işaretli ondalık sayı olarak gösterebilir. Çökme günlüğünü ve sürümü saklayın: bu değerler hata sınıfını belirtir, hatalı dosyayı veya kesin çözümü değil.

NCNN, chaiNNer, Blender, OpenImageIO, ses dönüştürücüleri ve diğer dış araçlar için program sürümünü, komut aşamasını, çıkış durumunu ve standart hata çıktısını saklayın. Seçilen modeli, giriş biçimini, çıktı yolunu ve araca özgü gereksinimleri kontrol edin. CDMW başka bir programın her iletisine evrensel bir anlam veremez.

HTTP veya yapay zekâ sağlayıcısı hatalarında durum ve sağlayıcı hata türünü saklayın. Kimlik doğrulama hataları, istek sınırları, kullanılamayan modeller, bozuk istekler ve sunucu hataları farklı çözümler gerektirir. Sağlayıcının güncel belgelerini ve yeniden deneme talimatlarını izleyin. Kimlik bilgilerini yayımlamayın; tekrarların geçersiz bir isteği düzelteceğini varsaymayın.

Kod veya yararlı ayrıntı gösterilmiyorsa Sorun Bildir'i kullanın ve gözden geçirilmiş tanı raporunu ekleyin. Neye tıkladığınızı, girdi türünü, beklenen sonucu ve değişmemiş özgün dosyanın da başarısız olup olmadığını belirtin. Kod bulunmaması işlemin başarılı olduğu anlamına gelmez.

[Windows sistem hataları başvurusu](https://learn.microsoft.com/en-us/windows/win32/debug/system-error-codes--0-499-) · [Windows NTSTATUS başvurusu](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-erref/596a1078-e883-4972-9bbc-49e60bebca55)

<a id="errors-recovery"></a>

<details>
<summary><strong>İleti çözüm kılavuzu</strong></summary>

<a id="errors-recovery-preview"></a>

#### Ham baytlarla alternatif önizleme

Ayrıntılar’ı açın ve Decoded preview failed satırının tamamını, seçili arşiv yolunu ve paketi kopyalayın. Raporunuza CDMW sürümünü ve işlemi ekleyin. Depolanan baytlardan alınan diziler nedeni belirlemez veya dosyanın bozuk olduğunu kanıtlamaz. 128 KB sınırı dosyaya değil metin taramasına uygulanır. Bir çözüm seçmeden önce asıl hatayı inceleyin.

</details>

<a id="errors-recovery-missing"></a>

<details>
<summary><strong>Eksik dosyalar veya kaynaklar</strong></summary>

Bir kaynak dosya veya klasör artık yok. Yapılandırılmış yolu kontrol edip yeniden tarayın.

</details>

<a id="errors-recovery-helper"></a>

<details>
<summary><strong>Eksik veya uyumsuz yardımcı programlar</strong></summary>

Bir yardımcı program, kitaplık veya gerekli çalışma ortamı eksik, engellenmiş ya da başka bir derlemeye ait. Tam ve eşleşen CDMW dağıtımını kullanın, bildirilen yürütülebilir dosya yolunu kontrol edin. Hata çıktısını saklayın; ilgisiz sitelerden tek tek DLL indirmeyin.

</details>

<a id="errors-recovery-permission"></a>

<details>
<summary><strong>Erişim reddedildi</strong></summary>

İşletim sistemi dosya erişimini reddetti. Klasör izinlerini ve dosya korumasını kontrol edin.

</details>

<a id="errors-recovery-locked"></a>

<details>
<summary><strong>Kullanımdaki dosyalar</strong></summary>

Başka bir süreç dosyayı çakışan biçimde kilitliyor. Diğer işlemi kapatıp yeniden deneyin.

</details>

<a id="errors-recovery-space"></a>

<details>
<summary><strong>Disk alanı ve bellek</strong></summary>

İşlem yeterli disk alanı veya bellek elde edemedi. Çıktı ve geçici sürücüleri kontrol edin, gereksiz işleri kapatıp girdiyi küçültün. Kurtarma dosyalarını koruyun; güvenlik sınırını yükseltmek çözüm değildir.

</details>

<a id="errors-recovery-timeout"></a>

<details>
<summary><strong>Zaman aşımları</strong></summary>

Arka uç işlemi süre sınırını aştı. Son aşamayı inceleyip neden giderilince yeniden deneyin.

</details>

<a id="errors-recovery-cancelled"></a>

<details>
<summary><strong>İptal edilen işlemler</strong></summary>

İşlem iptal edildi veya sahibi kapatıldı. İptal, girdinin bozuk olduğunu kanıtlamaz. Son kabul edilen çalışmayı saklayın ve yeniden denemeden önce çıktı ya da kurtarma raporunu inceleyin.

</details>

<a id="errors-recovery-unsupported"></a>

<details>
<summary><strong>Desteklenmeyen işlemler</strong></summary>

Arka uç istenen işlemi veya girdiyi desteklemiyor. Desteklenen bir yol kullanın.

</details>

<a id="errors-recovery-format"></a>

<details>
<summary><strong>Geçersiz veya eksik dosya verileri</strong></summary>

Okuyucu beklenmeyen başlık, kodlama, düzen veya eksik veri buldu. Dosya türünü ve eşleşen eşlikçi dosyaları doğrulayın; sonra değişmemiş özgün dosyayı deneyin veya desteklenen ayarlarla yeniden dışa aktarın. Ayrıştırma hatası tek başına oyun kurulumunun bozuk olduğunu kanıtlamaz.

</details>

<a id="errors-recovery-input"></a>

<details>
<summary><strong>Geçersiz değerler veya seçimler</strong></summary>

Gerekli değer, seçim veya ilişki aracın kurallarını karşılamıyor. Belirtilen alanı, aralığı, öğeyi veya bağımlılığı düzeltip planı ya da doğrulama raporunu yeniden oluşturun. Kimlikleri tahmin etmek yerine eşleşen kaynak verilerindeki kimlikleri kullanın.

</details>

<a id="errors-recovery-limits"></a>

<details>
<summary><strong>Kaynak ve biçim sınırları</strong></summary>

Girdi boyut, sayı, dizin veya kaynak sınırını aşıyor. Etkilenen seçimi küçültün veya desteklenen parçalar halinde dışa aktarın. Biçim sınırı farklı bir iş akışı gerektirebilir; korumayı kaldırmayın veya kesilmiş sonucu zorlamayın.

</details>

<a id="errors-recovery-empty"></a>

<details>
<summary><strong>İşlenecek içerik yok</strong></summary>

İşlemde kullanılabilir girdi, seçim, eşleşen sonuç veya bekleyen değişiklik yok. Filtreleri ve yolları kontrol edin, gereken verileri yükleyip istediğiniz içeriği seçin. Boş çıktı, dışa aktarma veya kurulumun başarılı olduğunu kanıtlamaz.

</details>

<a id="errors-recovery-conflict"></a>

<details>
<summary><strong>Mevcut veya çakışan çıktı</strong></summary>

Hedef zaten var veya başka bir paket ya da işlemle çakışıyor. İnceleyip ayrı bir çıktı adı seçin veya aracın açık değiştirme akışını kullanın. Uyarıyı gizlemek için bilinmeyen dosyaları silmeyin veya çakışan modları birleştirmeyin.

</details>

<a id="errors-recovery-stale"></a>

<details>
<summary><strong>Değişmiş veya güncelliğini yitirmiş durum</strong></summary>

Kaynak, seçim, revizyon veya sonuç artık etkin işlemle eşleşmiyor. Güncel kaynaktan yenileyip seçimi veya doğrulamayı tekrarlayın. Kabul edilen çalışmayı koruyun; eski yanıt yeni düzenlemelere uygulanmak yerine bilerek yok sayılabilir.

</details>

<a id="errors-recovery-integrity"></a>

<details>
<summary><strong>Bütünlük ve kimlik denetimleri</strong></summary>

Baytlar, özet, imza veya kaynak kimliği beklenen giriş ya da çıktıyla eşleşmiyor. Özgün dosyaları ve hata raporunu saklayın, eşleşen eşlikçi dosyaları geri yükleyin ve tekrarlanan yazmaları durdurun. Uyuşmazlığı gizlemek için bildirim dosyasını veya işlem kaydını değiştirmeyin.

</details>

<a id="errors-recovery-recovery"></a>

<details>
<summary><strong>Güvenlik ve kurtarma retleri</strong></summary>

İşlem yazma, geri alma veya geri yüklemenin güvenli olduğunu doğrulayamıyor. Yedekleri ve işlem kayıtlarını saklayın, kurtarma raporunu inceleyin ve tam olarak o hedef için belgelenen akışı izleyin. Onayı atlamayın veya kurtarma verilerini kaldırmayın.

</details>

<a id="errors-recovery-gpu"></a>

<details>
<summary><strong>Grafik ve işleme hataları</strong></summary>

İşleyici aygıt, yüzey, gölgelendirici veya doku kaynağını oluşturamadı ya da kullanamadı. Kabul edilen çalışmayı saklayın, bildirilen grafik arka ucunu ve desteklenen sürücüyü kontrol edip önizlemeyi yeniden açın. Tekrarlanan aygıt kayıplarını veya çökmeleri yerel günlükle bildirin; boş önizleme varlığın boş olduğunu kanıtlamaz.

</details>

<a id="errors-recovery-network"></a>

<details>
<summary><strong>Ağ bağlantısı ve sağlayıcı hataları</strong></summary>

Uzak hizmete ulaşılamadı veya hizmet başarısız yanıt verdi. Bağlantıyı, yapılandırılan hizmeti ve durumunu kontrol edin; belirtilen bekleme süresinden sonra yeniden deneyin. HTTP durumunu ve yanıt ayrıntılarını saklayın, paylaşmadan önce kimlik bilgilerini çıkarın.

</details>

<a id="errors-recovery-authentication"></a>

<details>
<summary><strong>Kimlik bilgileri, izinler ve kotalar</strong></summary>

Dış hizmet kimlik bilgilerini, erişimi veya kullanım sınırlarını reddetti. Seçilen sağlayıcıyı, hesap izinlerini ve kullanılabilir kotayı kontrol edin. Rapora hiçbir zaman API anahtarı, yetkilendirme başlığı veya özel belirteç eklemeyin.

</details>

<a id="errors-recovery-configuration"></a>

<details>
<summary><strong>Ayarlar, şemalar ve sürümler</strong></summary>

Ayarlar, belge şeması veya protokol bu derlemeyle eşleşmiyor. Uygulama ve yardımcıların eşleşen sürümlerini kullanın, belirtilen ayarı kontrol edin ve desteklenen biçimle yeniden açın veya dışa aktarın. Değiştirmeden önce özgün yapılandırmayı saklayın.

</details>

<a id="errors-recovery-write"></a>

<details>
<summary><strong>Çıktı ve yayımlama hataları</strong></summary>

Çıktıyı yazma, doğrulama veya yayımlama başarısız oldu. Hedefi, boş alanı, izinleri ve tam raporu kontrol edin. Hazırlanmış dosya mutlaka tamamlanmış çıktı değildir; yeniden denemeden, değiştirmeden veya kurmadan önce son yolu doğrulayın.

</details>

<a id="errors-recovery-internal"></a>

<details>
<summary><strong>Beklenmeyen veya iletilen hatalar</strong></summary>

Bileşen durdu veya kesin nedeni eşlik eden ayrıntılarda bulunan bir hata iletti. İşlemi, tam iletiyi, uygulama/yardımcı sürümünü ve yeniden üretilebilir girdiyi kaydedin. Son kabul edilen çalışmayı açın; işlemi zorlamak yerine tekrarlanan hataları bildirin.

</details>

[↑ İçerik](#contents)

---

<a id="guide-contributing"></a>

## Katkıda bulunma

<a id="contributing"></a>

1. Geliştirme gereksinimleri ve raporlama ilkesi için deponun katkı kılavuzunu kullanın.

- Görevi, beklenen sonucu ve yeniden üretilebilir bir örneği açıklayın.

1. Kod değişikliklerini odaklı tutup etkilenen davranışın kontrollerini çalıştırın.

- Kaynak, paketlenmiş uygulama, önizleme ve oyun kontrollerini ayrı bildirin.

1. Yardım veya GitHub Wiki her düzenlendiğinde ikisini de 14 dilin tamamında uyumlu tutun.

- Dışa aktarmadan önce en son yayımlanan Wiki ile ortak belge kaynağını karşılaştırın ve yalnızca GitHub’da yapılan düzeltmeleri Yardım’a ve çevirilerine aktarın.
- Tüm kılavuzları ve tanılama başvurularını yeniden oluşturup denetleyin; izin verilen bir güncellemeden sonra yayımlanan Wiki’yi doğrulayın.
- Mevcut çalıştırılabilir dosyalar, yeniden derlenene kadar derlendikleri sırada içerdikleri Yardım’ı korur.

1. Ayrıntılı biçim bulgularını genel araştırma başvurusunda, kesin sözleşmeleri ilgili özelliğin belgelerinde tutun.

> [!NOTE]
> Katkılara oyun varlıkları, çıkarılmış arşivler, özel tanılama verileri veya derleme çıktıları eklemeyin.

- Güvenlikle ilgili hassas raporlar güvenlik ilkesini izler.

- [Katkıda bulunma](https://github.com/Ratty123/CDMW-Full/blob/main/CONTRIBUTING.md)
- [Kaynaktan derleme](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#build-from-source)
- [Testler](https://github.com/Ratty123/CDMW-Full/blob/main/tests/README.md)
- [Güvenlik](https://github.com/Ratty123/CDMW-Full/blob/main/SECURITY.md)

[↑ İçerik](#contents)

---

CDMW `0.12.0-alpha.2` · `00c35a61ef0c`
