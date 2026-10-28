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
| Yardımcı Araçlar | [Mod yönetimi](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#mod_management) (dahil [Yeniden paketle](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#mod_package_retrofit)), [Format Gezgini](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#format_explorer), [Çeviriler](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#translation_studio), [Araştırma](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#research), ve [Metin Arama](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#text_search) |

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
| [Arşivlere Göz At](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-archive-browser) | Varlıklar > Arşivlere Göz **At** |
| [Yeni Öğe Oluştur](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-create-new-item) | Varlıklar > Yeni Öğe **Oluştur** |
| [Model Kitaplığı](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-model-library) | Varlıklar > Model Kitaplığı |
| [Öğe Simgeleri](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-item-icons) | Varlıklar > Öğe Simgeleri |
| [Mesh Düzenleyici](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-mesh-editor) | Oluşturma > Mesh Düzenleyici |
| [Taslaklar ve Modlar](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-mesh-editor) | Oluşturma > **Taslaklar ve Modlar** |
| [Yerleştirme ve Animasyonlar](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-placement-and-animations) | Oluşturma > Yerleştirme ve Animasyonlar |
| [Dokular](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-textures) | Oluşturma > Dokular |
| [Mod yönetimi](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#guide-mod-management) | Yardımcı Araçlar > **Mod** yönetimi |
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
- [Ayarlar, Dosyalar ve Bağımlılıklar](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#profile_settings).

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

</details>

<a id="archive_browser"></a>

### Arşiv Tarayıcısı

- **Arşiv Tarayıcısı** Crimson Desert paket verileri için uygulama içi inceleme yüzeyidir.
- Arşivlere düz veya ağaç görünümünde göz atabilir, desteklenen birçok formatın önizlemesini doğrudan yapabilir, dosyaları çıkarabilir ve desteklenen iş akışları için oyun arşivlerine yama yapabilir veya onay ve yedekleme desteğiyle moda hazır ayrı dosya çıktıları yazabilir.

> [!WARNING]
> - **İlk tarama notu:** ayarla **Ayarlar > Yollar > Arşiv Konumları > Oyun / Paket** test edin.
> - İsteğe bağlı genel yardımcı dosya indeksleme uzun zaman alabilir çünkü ters doku bağlantıları oluşturmak için birçok malzeme yardımcı dosyasını okur.
> - Etkinleştirirseniz tamamlanmasına izin verin; çalışan sayısı ve önbellek davranışı **Ayarlar > Performans**.

| Alan | Ne işe yarar | Tipik eylemler |
| --- | --- | --- |
| Arşiv Dosyaları | Paket girişlerinin göz atılabilir dizini. | Filtreleyin, sütunları sıralayın, sütunları yeniden boyutlandırın, **Düz**/Klasörler/Kategoriler arasında geçiş yapın, seçin dosya veya klasörleri açın ve okuyun **Eyalet** etkin mod/orijinal/gölgeli kopya durumu için sütun. |
| Önizleme | Seçilen varlığa hızlı bakış. | Resimleri, renk kodlu metni/XML/HKX özetlerini, ikili özetleri, ses/videoyu, 3D modelleri ve yardımcı dosyadan türetilmiş malzeme bağlamı. |
| Varlık Ailesi | Seçilen varlık için isteğe bağlı bağlantı haritası. | Tıklayın **Varlık Ailesi** dokular, malzeme yardımcı dosyaları, iskeletler, animasyonlar, meta veriler, paketlerden oluşan ilişki listesini yüklemek veya gizlemek için, başlangıç önizleme genişliğini azaltmadan çözünürlük durumu ve kullanım sayıları. |
| Ayrıntılar | Yapılandırılmış meta veriler ve tanılama. | Boyutları, sıkıştırmayı, paket etiketlerini, dizeleri, içe aktarma özetlerini, önizleme teşhislerini ve uyarıları kontrol edin. |
| Öğe Bulucu | Öğe bilgileri, yerelleştirme, simgeler ve arşiv ilişkileriyle desteklenen görsel öğe arama. | Öğe adına/kategorisine göre arama yapın, simgelere göz atın, arşiv girişlerine geri dönün ve çözümlenen öğe varlıklarından bir yerleşim kaynağı seçin. |
| Mesh Eylemleri | İnceleme, dışa aktarma ve doğrudan mesh oluşturma. | Mesh Düzenleyici'de açın, OBJ/FBX ve bağımlılıklarını dışa aktarın, referansları inceleyin ve ilgisiz HKX/yerleştirme iş akışlarını ayrı tutun. |
| Yerleştirme ve Animasyonlar | Ekipman yerleştirme ve animasyon incelemesi. | Yazma'dan ayrılmış çalışma alanını açın. HKX eylemleri, Araçlar ve dosya bağlamı menülerinde geçici olarak yer almıyor; salt okunur inceleme kullanılabilir durumda kalır. |

- Paket köklerini tarayın ve keşfedilen arşiv dizinini yerel olarak önbelleğe alın.
- Yol, paket, klasör, olası rol, boyut ve önizlenebilirliğe göre filtreleyin, ardından gerektiğinde düz ve ağaç tarama arasında geçiş yapın.
- Kullanın: **Eyalet** DMM gibi mod yöneticilerinin kopyalarını anlamak için sütun: etkin mod satırları orijinalleri geçersiz kılar, gölgeli satırlar mevcut ancak etkin yük değil ve modla eklenen satırların orijinal karşılığı yoktur.
- Desteklenen DDS/resimleri, metin benzeri dosyaları, yapılandırılmış varlıkları önizleyin: `.app_xml`, `.prefabdata_xml`, `.prefab`, `.levelinfo`, `.palevel`, `.roadsector`, `.road`, `.nav`, `.pabc`, `.pabv`, `.pabgb`, `.pabgh`, HKX/Havok özetleri, ses/video ve model öğeleri gibi `.pam`, `.pamlod`, ve `.pac`.
- Seçilen veya filtrelenen içeriği ayrı dosyalı klasörlere çıkarın.
- Kullanın **Öğe Bulucu** bir ad/kategori/simge ham yoldan daha iyi bir başlangıç ​​noktası olduğunda; zırh ve at teçhizatı kategorileri, mümkün olduğunda öğe adlarından, kimliklerden ve oyun meta verilerinden çıkarılır.
- Kullanın **Vücut ve Yüz Bulucu** ile yaratıklar ve binekler dahil karakter modellerini ve görünüm çeşitlerini, küçük resimler ve bağımsız etkileşimli önizlemeyle inceleyin.
- Referans verilen model dokularını inceleyin, desteklenen meshleri bağımlılıklarıyla birlikte OBJ/FBX olarak dışa aktarın veya birini doğrudan Mesh Düzenleyici'de açın. Değiştirme/içe aktarma önizlemesi, takas, malzeme düzenleme ve doku aracı aktarımları Arşiv Tarayıcısı mesh eylemleri değildir.
- Kullanın [Yerleştirme ve Animasyonlar](https://github.com/Ratty123/CDMW-Full/wiki/T%C3%BCrk%C3%A7e#placement_studio) desteklenen donanım yerleşimini, soketleri ve animasyon değiştirmelerini incelemek için.
- Burada düzenlemeden DDS girdilerini inceleyin ve çıkarın, desteklenen ses girdilerini yamalayın ve desteklenen doku dışı yama işlemleriyle oluşturulan yedekleri geri yükleyin.
- Düzenleme, renk değiştirme, çözünürlük artırma ve değiştirme incelemesi için Dokular’ı kullanın.

- Her arşiv biçimi düzenlenemez.
- Göz atma ve önizleme desteği, yama desteğinden daha kapsamlıdır; bu nedenle, seçilen giriş için şu anda nelerin mevcut olduğunu görmek için önizlemenin yanındaki görünür eylemleri kullanın.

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

#### Çıkartın veya devredin

- **Seçileni Dışa Aktar** az sayıda dosya için en güvenli yoldur.
- **Tümünü Dışa Aktar** 'de yaşar veya filtrenin tam olarak beklediğinizle eşleştiğini doğruladıktan sonra filtrelenmiş çıkarma kullanışlıdır.
- Gerektiğinde desteklenen DDS/görüntüleri çıkarın, ardından özel doku aracını doğrudan açın. Arşiv Tarayıcısı, doku işlemeyi normal işlem yüzeyinin dışında tutar.

- Arşiv yaması kasıtlı olarak normal taramadan ayrıdır.
- Yama eylemleri yalnızca desteklenen biçimler için görünür ve açık onayın yanı sıra mümkün olduğunda yedekleme/geri yüklemeyi kullanır.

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
- [Model ve Yerleştirme](#new_item_studio-3)
- [İstatistikler ve Fiyatlar](#new_item_studio-4)
- [Efektler ve avantajlar](#new_item_studio-5)
- [Dağıtım](#new_item_studio-6)
- [Çıktı](#new_item_studio-7)
- [Sorun giderme](#new_item_studio-8)

</details>

<a id="new_item_studio"></a>

**Yeni Öğe Oluştur** desteklenen bir oyun şablonundan yeni bir ekipman veya kullanılabilir öğe oluşturur.

1. **Şablon**: dahili adları, öğe anahtarlarını, ekipman türlerini veya mevcut herhangi bir oyun dili adını arayın. Tablo, mevcut olduğunda İngilizce adları görüntüler.
1. **Kimlik**: tahsis edilen kimlikleri koruyun veya Manuel'i seçin. İngilizce adlar gereklidir; eksik öğe dili girişleri İngilizceye geri döner.
1. **Model ve Yerleştirme**: şablonu saklayın veya glTF, GLB, OBJ, DAE, FBX veya ZIP'yi içe aktarın. FBX'nin yapılandırılmış dönüştürücüye ihtiyacı var. Yerleştirmeyi, malzemeleri, çeşitleri, boyaları ve simgeyi inceleyin.
1. **İstatistikler ve Fiyatlar**: ham oyun değerlerini şablonla karşılaştırın. Gelişmiş istatistik düzenlemeleri deneysel olmaya devam ediyor.
1. **Efektler ve avantajlar**: oynanış avantajlarını görsel efektlerden ayrı olarak seçin. Dört avantaj varsayılan sınırdır; beşten sekize kadar deneysel mod gerektirir. Planlamadan önce aşamalı efekt yerleşimi uygulayın.
1. **Dağıtım**: mağazaları, üretim tariflerini, desteklenen ödül kaynaklarını ve öğe gruplarını inceleyin. Kaydedilen dağıtım yolları son plana dahil edilir.
1. **Çıktı**: **Plan oluştur** salt okunurdur. Bir mod paketi dışa aktarın veya bir kaplama kurulumunu inceleyip onaylayın. Yeni Öğe **Oluştur**, oyunun özgün arşivlerine kurulum yapmaz.

Geçerli şablon soketleri korunur.

> [!NOTE]
> Zırh ağırlığı aktarımı için uyumlu bir şablon veya doğrulanmış bir kaynak gövde gerekir; şablon fiziğini kapatın ve **Plan oluştur** uyarılarını inceleyin.

- Her mesh bölümü 65,535 köşeyle sınırlıdır.
- İçe aktarılan modellerin boyaları varsayılan olarak kapalıdır.

Yüklü kaplamalar, seçilen bir CDMW kurulumunu kaldırırken diğerlerini korur.

> [!NOTE]
> Paylaşılan dosya çakışmaları ve tarif bağımlılıkları kaldırmayı engelleyebilir.

- Modları birleştir, uyumlu mod klasörlerinden ayrı bir DMM paketi yazar.

> [!NOTE]
> Çakışmalar dışa aktarmayı engeller.

1. Kaynak paketlerin yerine birleştirilmiş paketi kullanın.

- Oyun güncellemeleri için modları denetle, kaydedilen özgün dosyaları güncel oyunla karşılaştırır.

1. Ayrı bir güncellenmiş DMM paketi yazmadan önce çakışmaları inceleyin; kaynak modlar ve oyun dosyaları değişmeden kalır.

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
- **Mod klasörü** adını değiştirmek öğenin kimliğini değil, paket üstverisini değiştirir.
- Mevcut bağımsız paketi güncellerken seçili paket kimliği açıkça korunmalıdır.

<a id="new_item_studio-3"></a>

### Model ve Yerleştirme

1. Modeli, başvurduğu dokularla birlikte içe aktarın.

- FBX, yapılandırılmış Blender yürütülebilir dosyasını kullanır.

1. Her parçayı ve varyantı inceleyin; zırh için uyumlu skin ağırlıkları ve desteklenen bir şablon ya da donör gövde gerekir.

> [!NOTE]
> Bir bölüm 65.535 köşeyi aşamaz.

> [!WARNING]
> Çalışan önizleme tek başına dışa aktarma uyumluluğunu kanıtlamaz.

1. **Taşı**, **Döndür** ve **Ölçek** önizleme tutamaçlarını seçer.

- Yerleşim sayı alanları kesin değerler sağlar; **Orantılı ölçek** bir eksen değiştirilirken oranları korur.

1. Referans karakteri, boyutu ve bağlantıyı birkaç açıdan inceleyin.
1. **Plan oluştur** öncesinde **Yerleştirmeyi uygula** seçin ve içe aktarılan modeli veya yerleşimi değiştirdikten sonra yeniden uygulayın.

- **Görünüm**, seçili model varyantına aittir.

1. Malzemelerini, dokularını, parıltısını, saydamlığını ve simgesini ayrı ayrı inceleyin.

- İçe aktarılan modellerde boyalar başlangıçta kapalıdır.

> [!NOTE]
> - Yumuşak saydamlık ile boyanmış kesikler farklı gölgelendirici koşulları gerektirir; üst üste binen saydam yüzeyler ve desteklenmeyen ışık geçirimi oyunda farklı görünebilir.
> - Oyun yarı saydam parçalarda parıltı göstermez.

1. Planın malzeme uyarılarını inceleyin.

<a id="new_item_studio-4"></a>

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
- **Görünüm**, yeni öğe adları ve mağaza yerleşimi normal yeni öğe dışa aktarımını kullanır.

> [!NOTE]
> - Mevcut öğe düzenlemeleri item.overrides sürüm 1 ve eşleşen kaynaklar gerektirir.
> - Uyumlu alanlar birleştirilir; çakışan değiştirmeler ve ödünç kayıtlardaki değişiklikler reddedilir.
> - Mevcut yerelleştirme başvurularını seçin; yeni yerelleştirilmiş metin için yeni öğe gerekir.

Çözümlenmemiş yardımcı veriler ve çalışma zamanı aramaları kaynak bağımlılığı olarak kalır.

<a id="new_item_studio-5"></a>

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

<a id="new_item_studio-6"></a>

### Dağıtım

1. Oyuncunun öğeyi nasıl elde edeceğini seçin: desteklenen bir mağaza, tarif, ödül veya öğe grubu.
1. Miktarları, fiyatları, malzemeleri ve bağımlılıkları inceleyin.

> [!WARNING]
> Tarif ve ödül düzenlemeleri deneysel kalır.

- Geçerli bir öğe kaydı, çalışan bir dağıtım yolu yoksa normal oyunda hiç erişilebilir olmayabilir.

<a id="new_item_studio-7"></a>

### Çıktı

1. Çıkış türünü ve varsa temel alınan mevcut modu seçin, ardından Hedef bölümündeki plan durumunun altında **Plan oluştur** düğmesini seçin.
1. Planlanan eklemeleri, bağımlılıkları, uyarıları ve engelleyici hataları okuyun.

- Öğede, temel alınan mevcut modda veya öğe paketi seçiminde yapılan değişiklikler planı siler ve durum bunun nedenini gösterir.
- Çıkış klasörü, yönetici, mod adı ve kaplama klasörü numarası yazma sırasında uygulanır ve planı korur.

> [!NOTE]
> **Plan oluştur** salt okunurdur; klasör dışa aktarma, paket yazma ve kaplama kurma ayrı işlemlerdir.

> [!WARNING]
> - **Mod klasörü**, isteğe bağlı ZIP ile CDUMM, JMM ve derlemeye bağlı DMM çıktısını destekler.
> - DMM güncellenmiş bir yöneticiyle test için yeniden açılmıştır; yeni öğe ve dokuların korunması hâlâ oyun içinde doğrulanmalıdır.
> - Eski derlemeler bu yolu kapatır.
> - Seçmeden önce kurulu sürümleri ve sürüm notlarını kontrol edin.

1. **Mevcut moda ekle**, seçilen paketi bilinçli olarak genişletir.

- **Bağlı öğeleri yeni bir moda dahil et**, kurulu kaplamalardaki desteklenen öğeleri ayrı bir pakete kopyalar.

1. Dahil edilen tüm öğeleri ve arşivleri inceleyin; kaynak paketleri ve birleşik paketi aynı anda etkinleştirmek yerine oluşturulan değiştirme ve geri alma yönergelerini izleyin.

Bağımsız öğe paketi bir oyun arşivi değil, taşınabilir bir .cditem oluşturma paketi yazar.

> [!WARNING]
> **Mod** yönetimi içine ekleyin, **Değişiklikleri uygula** işlemini inceleyin ve belgelenmiş deneysel başlatma yolunu kullanın.

Fiziksel kurulum ayrı bir gelişmiş işlemdir.

> [!NOTE]
> Çözülemeyen sahiplik çakışmaları, eksik bağımlılıklar ve desteklenmeyen modüller engelli kalır.

> [!WARNING]
> Paylaşılan dosyalarda arşivlere kurulu bağımsız öğeleri tarayın, DMM V3 alan JSON’u (deneysel) seçeneğini açın ve Kurulu öğeleri dışa aktar seçeneğini kullanın.

- Modları birleştir, saklanan anlamsal dışa aktarımlar için aynı seçeneği sunar.
- Bu seçenek başlangıçta kapalıdır.

> [!NOTE]
> Yalnızca mevcut modeller ve simgeler desteklenir; desteklenmeyen değişiklikler reddedilir.

- Yeni mağaza stokları sona eklenir.

1. Asıl kimlikleri, atanmış ID’leri ve bağımlılık kanıtlarını korumak için dahil edilen cdmw-source/cdmw-semantic.cditem dosyasını CDMW ile içe veya yeniden dışa aktarın.

DMM paketini asıl katkıların yerine etkinleştirin.

> [!NOTE]
> DMM bağlama sırasında kaynak karmalarını zorunlu tutmaz: oyun güncellemelerinden sonra yeniden dışa aktarın ve günlüğünü inceleyin.

> [!WARNING]
> DMM bağlama işlemi, oyun davranışı ve kayıt uyumluluğu henüz doğrulanmadı.

<a id="new_item_studio-8"></a>

### Sorun giderme

- Oyun veya bir mod arşivleri değiştirdikten sonraki ilk okuma, önbelleğe alınmış arşiv kataloğunu oyunun dizin dosyalarıyla karşılaştırır.
- Yavaş bir sürücüde bu bir dakika kadar sürebilir; sonraki okumalar, arşivler yeniden değişene kadar sonucu yeniden kullanır.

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
- İndirme veya içe aktarma gerektiren modeller, Yeni Öğe **Oluştur** Model adımını açmadan önce çözümlenir.
- Yerleştirme, malzeme incelemesi, çıktı planlaması ve arşivi değiştiren herhangi bir karar Yeni Öğe **Oluştur**'de kalır.

#### Referanslar

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/model_library/README.md)

[↑ İçerik](#contents)

---

<a id="guide-item-icons"></a>

## Simge Oluşturucu

<a id="icon_creator"></a>

**Simge Oluşturucu** uyumlu bir arşiv hedefi kullanarak kaynak görüntüyü öğe simgesi varlığına dönüştürür.

- Bir resim seçin veya gönderin, uygunluğunu inceleyin ve hedef simgenin boyutlarını ve DDS sözleşmesini kullanın.
- Mevcut bir simge için yedek bir paket oluşturun veya Yeni Öğe **Oluştur** sonucunu yeni bir ekipman kimliği için kullanın.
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

<a id="mesh_editor-2"></a>

### Parçalar

1. **Parçalar** bölümünü açarak her iki listenin üstündeki **Parça renkleri** ve **Ada renkleri** seçeneklerini bulun.

- Bu seçenekler **Görünüm** alanı > Ekran altında da bulunur ve Biçimlendirme ve uyarlama dışında çalışır.
- Eşleşen renk örnekleri parçaları ve adaları tanımlar; normal görünüme dönmek için etkin renk seçeneğini kapatın.

- **Ada renkleri** Düzenleme görünümünde uygulanır; seçimi, uygulanmayı bekleyen uyarlamaları, dokuları ve dışa aktarmayı değiştirmez.
- Yeni yerel geometri, ada verileri güncellenene kadar gri kalır.

- **Üzerine gelince Parçalar’ı aç**, **Parçalar** içindeki renk seçeneklerinin altındadır ve varsayılan olarak kapalıdır.
- Görünür bir yüzeyin üzerine gelindiğinde listeyi açmak için etkinleştirin; kaydedilmiş tercihler korunur.

1. Açık listeler, seçili **Parçalar** veya **Mesh adaları** sekmesini koruyarak eşleşen adları vurgulamaya ve görünür alana kaydırmaya devam eder.

- Seçim ve bekleyen uyarlama ayarları değişmez.

- **Mesh adaları** veya Biçimlendirme ve uyarlama > Mesh adalarını seç içindeki bir ada adının üzerine gelerek görünüm alanında yalnızca o adayı vurgulayın.
- **Görünüm** alanındaki görünür bir adanın üzerine gelerek açık listelerde adını vurgulayın ve görünür alana kaydırın.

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
- **Serbest Düzenleme** çıktısında **Mesh Düzenlemeyi Bitir** paketi kaydeder.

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

1. **Bake** işleminden önce manşetleri, koltuk altlarını, kemerleri ve ince süsleri inceleyin; karmaşık kıvrımlar hâlâ elle düzeltme gerektirebilir.

- Yeniden uyarlamadan önce kötü bir **Bake** işlemini geri alın veya özgün meshleri yeniden yükleyin.

1. Parçaları uyarlayıp kaldırırken güvenilir sıra şöyledir: uyarlayın, inceleyin, **Kalıcılaştır**, **Mesh Düzenlemeyi Bitir** ve ardından **Sonraki düzenleme turunu başlat** seçeneklerini kullanın.

- İstenmeyen parçaları sonraki turda dışlayıp modu oluşturun.

> [!NOTE]
> Desteklenmeyen topoloji yeniden açıldıktan sonra da desteklenmez.

- Vücut ve giysi çıktıları ayrı orijinal arşiv yollarını korur.

<a id="mesh_editor-10"></a>

### Mesh Düzenlemeyi Bitir

> [!IMPORTANT]
> - Bitir işlemi, doğrulanmış bir revizyonu CDMW'ye kabul eder.
> - **Mod klasörü** yazmaz ve kaplama kurmaz.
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

- Zaten taslakları olan bir oyun dosyasını açtığınızda CDMW, hiçbir şey yüklemeden önce size sorar.

1. En yeni taslak için «Devam et», oyun dosyasını düzenlemek için «Sıfırdan başla» veya başka bir taslak seçmek için «**Taslak Seç...**» seçeneğini seçin.

- Taslaklarınız her durumda korunur.

- Çalışma kaydedildikten sonra oyun dosyayı değiştirdiyse CDMW, önceki dosyanın kayıtlı kopyasından devam etmeden önce size sorar.
- Geri al/Yinele geçmişi kaydedilmez.
- Kurtarılan eski bir kayıt en son düzenlemeyi içermeyebilir.

<a id="mesh_editor-12"></a>

### Mesh dosyasını dışa aktar

1. Harici düzenleme için dışa aktarılan GLB, FBX veya OBJ'yi CDMW yardımcı dosyalarıyla birlikte tutun.

- Tam dönüş, kararlı köşe ve eklem kimliği gerektirir; topolojiyi değiştiren düzenleyiciler bunu geçersiz kılabilir.
- Blender'da GLB için _CDMW_VERTEX_ID özniteliklerini veya FBX için CDMW_VERTEX_ID UV katmanını koruyun, amaçlanan meshleri ve iskelet sistemini dışa aktarın ve tüm kemik etkilerini dahil edin.

1. Biçime özgü ayarlar için düzenlenebilir alışveriş kılavuzunu izleyin.

<a id="mesh_editor-13"></a>

### Mod Oluştur

**Mod Oluştur**, gerekli oluşturulmuş yardımcı dosyaları içerir.

> [!NOTE]
> Bu dosyalar birlikte taşınamıyorsa tek mesh dosyası dışa aktarma seçeneği kullanılamayabilir.

- Mevcut çıktı klasörlerinin ve ZIP dosyalarının üzerine yazılmaz.
- Sonuç belirsizse yeni bir hedefle yeniden denemeden önce tamamlanan çıktıyı inceleyin.

- Bir Uyarlamadan sonra **Mod Oluştur**, kıyafetin uyarlandığı vücudu sonraki bir düzenleme geçişinde de dışarıda bırakır; böylece mod yalnızca kıyafeti değiştirir ve diğer vücut modları çalışmaya devam eder.
- Katman olarak kur da vücudu dışarıda bırakır.
- Vücutta yaptığınız değişiklikleri de dağıtmak için **Mod Oluştur** penceresinde **Vücudu dahil et** seçeneğini açın.

1. Dışa aktarmayı doğrulamak için gerçekten tamamlanan çıktıyı bağımlılıklarıyla yeniden açıp bilinen bir düzenlemeyi karşılaştırın.

> [!NOTE]
> Özgün arşiv kaydını açmak veya canlı düzenleyiciyi sürdürmek dışa aktarılan baytları geri okumaz.

- Önizleme görünümü ve paket doğrulaması oyun içi testlerden ayrı kalır.

- Mesh Dosyasını Dışa Aktar, ayrı bir yeniden oluşturulmuş varlık yazıyor. **Mod Oluştur**, ayrı dosyalı bir yönetici paketi veya DMM arşiv grubu paketi yazar.
- Kaplama olarak kur işlemi, inceleme, onay, oyunun kapalı olmasını ve doğrulanmış kurtarma gerektirir. Son Kaplama Kurulumunu Geri Yükle, kaydedilen alındıyı kullanır.

1. Dokuları düzenlemek için Dokular'ı kullanın; Saç Görünümü'nde ayrıca özel bir DDS düzenleme aktarımı bulunur.
1. Yeni bir ekipman kimliği için Yeni Öğe **Oluştur**'u, ekipman yerleşimi için Yerleşim & Animasyonlar'ı kullanın.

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

- Bir tuşu değiştirmek için **Görünüm** alanı'nda veya Saç Araçları'nda Klavye Kısayolları... seçin.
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

**Yerleştirme ve Animasyonlar** , bir silahın veya zırh parçasının nerede durduğunu ve çekme/saklama animasyon yolunun nasıl davrandığını değiştirmek için odaklanmış çalışma alanıdır.

- **Görünüm** penceresindeki hedefi inceleyin, desteklenen yerleştirme değerlerini ayarlayın ve başka bir uyumlu sokete yönlendirin.
- Desteklenmeyen tam animasyon yazımını güvenli olarak sunmadan, desteklenen çizim/saklama animasyon referanslarını yeniden hedefleyin.
- Önizlemeyi hazırla'yı seçin, Öncesini ve Sonrasını karşılaştırın ve Ayrıntıları ve dosyaların tamamını inceleyin. Kontroller Başarılı, Uyarı, Doğrulanmamış ve Engellendi şeklinde ayrım yapar; desteklenmeyen çalışma zamanı davranışı doğrulanmamış olarak kalır.
- Paket, CDUMM, DMM veya JMM için değişiklikleri inceledi; desteklenmeyen grafik değişimleri veya değişken uzunluktaki ikili düzenlemeler sınırlı iş akışının dışında kalmaktadır.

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

1. **Mod** değiştirirken dışa aktarma sonuçları kullanılabilir kalır; başarısız veya iptal edilen toplu işler önceki kullanılabilir çıktıyı korur.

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

1. Açık **Araçlar > Mod Yönetimi** Önce Yeni Öğe **Oluştur** arşivlerini okumadan veya bir öğe oluşturmadan.

- **Genel Bakış** yükleme durumunu, eksik arşiv klasörlerini ve kısayolları gösterir. **Yüklü modlar** CDMW yüklemelerini model önizlemeleriyle listeler. **Bağımsız öğeler** deneysel .cditem paketlerini yükler.
- **Yeniden paketle** mod klasörlerini veya ZIP’leri desteklenen bir yönetici için dönüştürür ve sonuçları aynı sayfada gösterir.
- **Modları birleştir** uyumlu mod klasörlerini ayrı bir pakette birleştirir. **Oyun güncellemeleri için modları denetle** kaydedilmiş kaynak verilerini mevcut oyun ile karşılaştırır.
- **Kurtarma** yeniden oluşturma, yeniden uygulama ve baştan başlama işlemlerini sunar; özgün arşivlerdeki değişiklikleri kaplamaya taşımadan önce incelemenizi sağlar.
- Kaldırma ve kurtarma, inceleme ve onay gerektirir, ardından mevcut yedekleme ve geri alma iş akışını koruyun. Önizleme oyun arşivlerine yazmaz.

<a id="mod_package_retrofit"></a>

### Retrofit/Repackage

1. Açık **Yardımcı Araçlar > Mod Yönetimi > Yeniden paketle** mevcut mod klasörlerini veya ZIP’leri desteklenen bir yönetici için inceleyip dönüştürmek için.

- Mevcut modu açın, algılanan dosyaları ve meta verileri inceleyin ve amaçlanan hedef düzeni seçin.
- Yeniden paketlenmiş sonucu, gönderilen oyun arşivlerini değiştirmek yerine ayrı bir çıktı olarak yazın.
- Kurulumdan önce sonucu incelemek için oluşturulan yönetici meta verilerini ve klasör raporunu kullanın.

<a id="mod_packaging"></a>

### Mod Paketleme ve Çıktı

Uygulama, normal iş akışı çıktısını ve moda hazır paketlemeyi ayrı tutar, böylece sonuçları bir mod yöneticisine yerleştirmeden önce inceleyebilirsiniz.

- **Çıktı kökü** Doku İş Akışı için normal DDS sonuç klasörü altında tarar.
- **Moda hazır dışa aktarma** paket önekiyle birlikte ayrı dosyalı bir ağaç yazar: `manifest.json` ve bu dışa aktarma modu etkinleştirildiğinde isteğe bağlı yönetici meta verilerini onaylayın.
- **Hedef Mod Yöneticileri**: paketi üreten aracın desteklediği bir profil seçin. Mesh, doku ve yeni öğe paketlerinin düzenleri ve uyumluluk sınırları farklıdır. Oluşturulan klasör yapısını ve tanım dosyalarını koruyun; başka bir iş akışının üstveri kurallarını kopyalamayın.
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
- **Mod klasörü** adını değiştirmek öğenin kimliğini değil, paket üstverisini değiştirir.
- Mevcut bağımsız paketi güncellerken seçili paket kimliği açıkça korunmalıdır.

1. **Mevcut moda ekle**, seçilen paketi bilinçli olarak genişletir.

- **Bağlı öğeleri yeni bir moda dahil et**, kurulu kaplamalardaki desteklenen öğeleri ayrı bir pakete kopyalar.

1. Dahil edilen tüm öğeleri ve arşivleri inceleyin; kaynak paketleri ve birleşik paketi aynı anda etkinleştirmek yerine oluşturulan değiştirme ve geri alma yönergelerini izleyin.

Bağımsız öğe paketi bir oyun arşivi değil, taşınabilir bir .cditem oluşturma paketi yazar.

> [!WARNING]
> **Mod** yönetimi içine ekleyin, **Değişiklikleri uygula** işlemini inceleyin ve belgelenmiş deneysel başlatma yolunu kullanın.

Fiziksel kurulum ayrı bir gelişmiş işlemdir.

> [!NOTE]
> Çözülemeyen sahiplik çakışmaları, eksik bağımlılıklar ve desteklenmeyen modüller engelli kalır.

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

**Araştırma** gruplanmış doku aileleri ve meta veri ağırlıklı inceleme için analiz yüzeyidir.

- Gruplandırılmış DDS ailelerini ve bunların çıkarımsal anlamsal rollerini inceleyin.
- Kullanın **Bilinmeyen Çözümleyici** belirsiz sınıflandırmaları incelemek ve atamak için.
- DDS analizini, raporları, referansları ve yerel notları açın.
- Riskli iş akışı geçersiz kılma işlemlerine girişmeden önce planlayıcı/yol/profil özetlerini ve aile düzeyindeki bağlamı inceleyin.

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

1. Anahtarları değiştirmeden tutun, yalnızca değerleri düzenleyin ve ardından dosyayı **Ayarlar** / **Görünüm**'den içe aktarın.

<a id="window_layout"></a>

### Pencere ve Düzen

1. **Ayarlar** > **Görünüm** > Düzen bölümünde Kompakt veya Klasik seçeneğini seçin, ardından yeniden başlatın.

Varsayılan düzen Kompakt’tır; kaydettiğiniz düzen seçimi korunur.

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

<a id="guide-contributing"></a>

## Katkıda bulunma

<a id="contributing"></a>

1. Geliştirme gereksinimleri ve raporlama ilkesi için deponun katkı kılavuzunu kullanın.

- Görevi, beklenen sonucu ve yeniden üretilebilir bir örneği açıklayın.

1. Kod değişikliklerini odaklı tutup etkilenen davranışın kontrollerini çalıştırın.

- Kaynak, paketlenmiş uygulama, önizleme ve oyun kontrollerini ayrı bildirin.

- İş akışları, denetimler, desteklenen çıktılar veya sınırlamalar değiştiğinde GitHub Wiki'yi ve Yardım belgelerini güncelleyin. 14 arayüz dilini uyumlu tutun.
- Ortak belge kaynağı ve çeviri katalogları her iki sürümü besler; yayımlamadan önce Wiki'yi dışa aktarıp kontrol edin.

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

CDMW `0.11.0-alpha.27` · `435a6497b614`
