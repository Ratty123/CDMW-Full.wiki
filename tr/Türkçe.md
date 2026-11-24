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
- [Hız ve Prefab'lar](#guide-speed-and-prefabs)
- [Dokular](#guide-textures)

**Yardımcı Araçlar**

- [Mod yönetimi](#guide-mod-management)
- [Bağımsız öğeler](#guide-independent-item-packages)
- [Çeviriler / Metin Arama](#guide-translations-and-text-search)
- [Format Gezgini / Araştırma](#guide-formats-and-research)

**Yardım**

- [Profil ve Ayarlar](#guide-settings-and-profiles)
- [Yapay Zekâ Bağlantıları (MCP)](#guide-ai-connections)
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

[İlk Çalıştırma Kontrol Listesi](#guide-getting-started) · [Yeni Öğe Oluştur](#guide-create-new-item) · [Mesh Düzenleyici](#guide-mesh-editor)

<a id="overview"></a>

### Genel Bakış

| Alan | Araçlar |
| --- | --- |
| Varlıklar | [Yeni Öğe Oluştur](#new_item_studio), [Arşiv Tarayıcısı](#archive_browser), [Model Kitaplığı](#model_library), ve [Simge Oluşturucu](#icon_creator) |
| Oluşturma | [Mesh Düzenleyici](#mesh_editor), [Yerleştirme ve Animasyonlar](#placement_studio), [Hız ve Prefab'lar](#speed_prefabs), ve [Dokular](#workflow_overview) |
| Yardımcı Araçlar | [Mod yönetimi](#mod_management), [Format Gezgini](#format_explorer), [Çeviriler](#translation_studio), [Araştırma](#research), ve [Metin Arama](#text_search) |

- İlk çalıştırmada, [İlk Çalıştırma Kontrol Listesi](#first_run_checklist).
- Uygulama Kompakt Çalışma Alanı ile açılır.

**Yardım > Belgeler** GitHub Wiki kılavuzunu arayüz dilinde açar.

> [!NOTE]
> CDMW tarayıcı açamazsa yerleşik kılavuzu açar.

- **Komut Paleti** uygulamada veya Mesh Düzenleyicinin 3B görünümünde Ctrl+Shift+P ile açılır.
- Geçerli aracın ya da uygulamanın komutlarını arayın.
- Son kullanılan komutlar, kısayollarıyla birlikte önce gelir.
- Kullanılamayan komutlarda nedeni görünür.
- Mesh Düzenleyicide komutlar açık sekmede çalışır.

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
- CDMW oyunun arşivlerine asla yazmaz: çıkarma ve önizleme onları yalnızca okur, oluşturduklarınız mod olarak yazılır.

- CDMW oyun klasörüne asla yazmaz.
- Onun içinde, oyunun bir DLC klasöründe veya başka herhangi bir Crimson Desert kurulumunda seçtiğiniz çıktı, derleme ya da mod klasörü, hiçbir şey yazılmadan reddedilir ve ileti klasörü belirtir.

1. Oyunun dışında bir klasör seçin; modu bir mod yöneticisi kurar.

- Oraya yalnızca Arşivlere Göz At içindeki Yedeği Geri Yükle... ve Eski Bir CDMW'nin Kurduklarını Kaldır... yazar; eski bir CDMW'nin değiştirdiklerini geri koymak ya da çıkarmak için.
- CDMW çalışırken oyun klasörünü değiştirirseniz önceki klasör CDMW kapanana kadar korunur.

> [!NOTE]
> **Kökü Temizle** ve **İş Akışı Köklerini Temizle** oyun kurulumunu içeren klasörleri de reddeder.

Bir dosyanın ne olduğundan emin değilseniz, agresif bir iş akışı profili atamadan önce onu Araştırma'da sınıflandırın veya inceleyin.

[↑ İçerik](#contents)

---

<a id="guide-getting-started"></a>

## İlk Çalıştırma Kontrol Listesi

<a id="first_run_checklist"></a>

1. Şurada: **Ayarlar > Görünüm**, istediğiniz dili ve ortak temayı seçin.
1. Şurada: **Ayarlar > Kurulum**, çalıştırın **Çalışma Alanını Başlat** komutunu çalıştırarak uygulamanın olağan çalışma klasörlerini oluşturmasını sağlayın; ardından paketle gelen ve isteğe bağlı yardımcıların durumunu gözden geçirin.
1. Şurada: **Ayarlar > Yollar > Arşiv Konumları**, ayarlayın **Oyun / Paket** Crimson Desert klasörü veya paket kökü olarak seçin; bunu ilk Arşiv Tarayıcısı taramasından önce yapın.
1. Önce **Arşiv Tarayıcısı** ile salt okunur keşif yapın: tarayın, filtreleyin, önizleyin, Varlık Ailesi bağlantılarını inceleyin ve bir yazma aracı açmadan önce küçük bir örnek çıkarın.
1. Kullanın: [Dokümantasyon Dizini](#guide-tools-and-navigation) veya bir araç seçmek için arama yapın.
1. Şu bölümde: **Dokular > Çözünürlüğü artır**, ayarlayın **Orijinal DDS kökü**, **PNG kökü**, ve **Çıktı kökü**. Önce şunu kullanın: **Devre dışı** ve ardından yapılandırılmış bir **Real-ESRGAN NCNN** veya **chaiNNer** arka uç kullanın.
1. Önce korumaya dayalı doku politikasını ve otomatik kuralları etkin tutun, planı önizleyin ve kapsamı genişletmeden önce küçük, filtrelenmiş bir grubu test edin.
1. Çıktı klasörlerini oyun klasörünün dışında seçin. Tamamlanan modları DMM'de etkinleştirip bağlayın.
1. Kurulum kararlı olduğunda şuradan bir uygulama profili dışa aktarın: **Ayarlar > Genel** böylece yollar, tercihler, dil ve düzen birlikte geri yüklenebilir.

Herhangi bir şey başarısız olursa açın [Sorun Giderme ve Sınırlamalar](#troubleshooting) ve birçok ayarı aynı anda değiştirmeden önce Canlı Günlüğü kontrol edin.

#### Referanslar

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#install)

[↑ İçerik](#contents)

---

<a id="guide-tools-and-navigation"></a>

## Dokümantasyon Dizini

| Ad | Yol |
|---|---|
| [Arşivlere Göz At](#guide-archive-browser) | Varlıklar > Arşivlere Göz At |
| [Yeni Öğe Oluştur](#guide-create-new-item) | Varlıklar > Yeni Öğe Oluştur |
| [Model Kitaplığı](#guide-model-library) | Varlıklar > Model Kitaplığı |
| [Öğe Simgeleri](#guide-item-icons) | Varlıklar > Öğe Simgeleri |
| [Mesh Düzenleyici](#guide-mesh-editor) | Oluşturma > Mesh Düzenleyici |
| [Taslaklar ve Modlar](#guide-mesh-editor) | Oluşturma > **Taslaklar ve Modlar** |
| [Yerleştirme ve Animasyonlar](#guide-placement-and-animations) | Oluşturma > Yerleştirme ve Animasyonlar |
| [Hız ve Prefab'lar](#guide-speed-and-prefabs) | Oluşturma > Hız ve Prefab'lar |
| [Dokular](#guide-textures) | Oluşturma > Dokular |
| [Mod yönetimi](#guide-mod-management) | Yardımcı Araçlar > Mod yönetimi |
| [Dosya Biçimlerini İncele](#guide-formats-and-research) | Yardımcı Araçlar > Dosya Biçimlerini İncele |
| [Çevirileri Düzenle](#guide-translations-and-text-search) | Yardımcı Araçlar > Çevirileri **Düzenle** |
| [Varlık Araştırması](#guide-formats-and-research) | Yardımcı Araçlar > Varlık Araştırması |
| [Dosya Metninde Ara](#guide-translations-and-text-search) | Yardımcı Araçlar > Dosya Metninde Ara |

[↑ İçerik](#contents)

---

<a id="guide-faq"></a>

## SSS

<a id="faq"></a>

##### Mesh Düzenleyici mi yoksa Yeni Öğe Oluştur mi kullanmalıyım?

Mevcut bir oyun modelini değiştirmek için Mesh Düzenleyici kullanın. Kendine ait kimliği, görünümü ve elde edilme yolu olan ayrı bir eşya oluşturmak için Yeni Öğe Oluştur kullanın; içe aktardığınız modeli Mesh Düzenleyici içinde açabilirsiniz.

### [Mesh Düzenleyici](#mesh_editor)

##### Mesh Düzenlemeyi Bitir değişikliklerimi oyuna kurar mı?

Arşiv Tarayıcısı üzerinden açılan bir modelde **Mesh Düzenlemeyi Bitir**, düzenlemeyi kabul eder ve bir taslak kaydeder. Modu yazmak için **Mod Oluştur** kullanın, ardından DMM'de etkinleştirip bağlayın. **Serbest Düzenleme** kendi ayrı paket dışa aktarımını kullanır.

##### Gizlenen bir parça neden dışa aktarımda hâlâ görünüyor?

**Görünüm** parçayı yalnızca önizlemede gizler. Desteklenen bir oyun modelinin dışa aktarımından çıkarmak için **Mod** veya **Dahil et** kullanın, ardından **Çıktı Önizlemesi** ile kontrol edin. Yeni Öğe Oluştur içinde tüm bileşenin işaretini kaldırın veya istemediğiniz yüzleri silin.

##### Kaydedilmiş bir ağ düzenlemesine nasıl devam ederim?

**Taslaklar ve Modlar** bölümünü açıp taslak veya oluşturulmuş mod üzerinde **Düzenlemeye Devam Et** seçin. Editörde hâlâ açık olan düzenlemeler, bitirene veya atana kadar saklanır ve taslak Geri Al geçmişini korur.

##### Bir modeli Blender'da düzenleyip geri getirebilir miyim?

Dışa aktar… ile GLB, FBX veya OBJ dosyasını eşlik eden dosyalarıyla kaydedin, ardından geri getirmek için **Paketi CDMW'te açın...** kullanın. Eşlik eden dosyaları birlikte tutun. Birebir geri dönüş, köşe ve eklem kimliklerinin korunmasını gerektirir; topoloji değişiklikleri bunu engelleyebilir.

##### Mesh Düzenleyici içe aktarımında hangi ağırlık seçeneğini seçmeliyim?

**İçe Aktarılan Ağırlıkları Koru**, modelin eşleşen oyun rigini gerektirir. **Altı Etkiye İndir**, uyumlu ağırlıkları oyunun sınırına indirir. **Üst Kemiklere Taşı**, orijinal modelin kullanmadığı kemiklerdeki ağırlıkları bir üst kemiğe taşıyarak korur. **Orijinalden aktar**, ağırlıkları özgün yüzeyden kopyalar; sonucu **Rig ve Ağırlıklar** bölümünde kontrol edin.

##### Bir mesh'i geri getirmek için hangi Blender dışa aktarma ayarları gerekir?

glTF 2.0'ı Selected Objects ile sınırlı olarak, Data > Mesh > Attributes işaretli, Use Vertex Color Active ve Include All Bone Influences işaretli şekilde dışa aktarın. Dışa aktarılan GLB'nin üzerine, .meta.json yardımcı dosyasının yanına kaydedin, ardından **Paketi CDMW'te açın...** seçeneğini seçin. Tüm adımlar Mesh Düzenleyici'deki Blender ile gidiş dönüş bölümündedir.

##### CDMW, Blender'dan gelen mesh'imi neden reddediyor?

Köşeleri artık dışa aktarmayla eşleşmiyor: köşe eklendi veya silindi, bir değiştirici topolojiyi değiştirdi, köşe kimlikleri dışa aktarılmadı ya da dosya başka bir biçimde geri geldi. Mesaj parçayı belirtir. Bu değişikliği geri alın veya yeni bir şekil için Değiştirme Modelini İçe Aktar… kullanın.

##### İçe aktardığım model neden ayna gibi parlıyor?

**İthal Malzemeler ve Dokular** ile yüzey, modelin kendi pürüzlülük haritasından veya değerinden, yoksa yerini aldığı oyun parçasından gelir. %0'a yakın bir pürüzlülük ayna gibi parlar; daha mat bir yüzey için Pürüzlülük'ü artırın.

### [Yeni Öğe Oluştur](#new_item_studio)

##### Yeni bir eşya için şablonu nasıl seçmeliyim?

Aynı ekipman ailesinden başlayın ve önce özgün modeli tek bir dükkân üzerinden deneyin. Şablon, oyun davranışını ve bağımlılıkları sağlar; içe aktarılan her şekli otomatik olarak uydurmaz.

##### İçe aktardığım iskelet ağırlıkları neden reddediliyor?

**İçe aktarılan ağırlıkları koru**, dinlenme konumundaki kemikleri değiştirilmemiş şablon iskeletini gerektirir. Bu rigi **Rig'i GLB olarak dışa aktar…** ile alın veya ağırlıklarını kopyalamak için **Şablondan aktar** ile içe aktarın. Ardından oturuşunu kontrol edin.

##### Mesh Düzenleyici değişikliklerini yeni eşyama nasıl geri aktarırım?

**Bitir ve Yeni Öğe Oluştur ekranına dön** seçin. CDMW düzenlemeyi kabul eder ve yerleştirme daha önce uygulandıysa yeniden uygular. Düzenleme açık kalırsa tamamlayın, ardından Yeni Öğe Oluştur içinde **Mesh Düzenleyici değişikliklerini kullan** seçin.

##### Plan oluştur neden uygulanmamış değişiklik bildiriyor?

İçe aktarılan modeli veya yerleştirmesini değiştirdikten sonra **Yerleştirmeyi uygula** seçin, ardından planı yeniden oluşturun. Bekleyen efekt değişikliklerini de uygulayın. Durumunu kontrol etmek için düzenlenen her bileşeni seçin; **Plan oluştur** bu değişiklikleri sizin yerinize uygulamaz.

##### Yeni bir eşyayı nasıl dışa aktarır ve oyunda bulurum?

**Dağıtım** altında bir dükkân, tarif veya ödül seçin. DMM mod klasörü dışa aktarın ya da .cdmw paketini Mod yönetimi içindeki **DMM'ye gönder** ile gönderin. Modu ve varsa eşya kayıt girdisini etkinleştirip DMM'de bağlayın; eşya doğrudan envanterinize eklenmez.

##### Giyebilenler ve oturtma referansları modelimi otomatik olarak uydurur mu?

Hayır. Giyebilenler, eşyayı kimin kuşanabileceğini değiştirir. Oturtma referansı yalnızca görsel bir rehberdir ve dışa aktarıma dahil edilmez. Kendi modelinizi uydurup oyunda deneyin; otomatik oturtma ve uyumluluk doğrulanmamıştır.

##### Bir giysiyi kısalttıktan sonra neden deri eksik görünüyor?

**Alttaki vücut** bölümünde seçili bileşenin artık kesmesi gerekmeyen gövdeyi veya giysi katmanlarını koruyun. DMM mod klasörü kullanın; .cdmw paketleri bu değişiklikleri taşıyamaz. Kuşanılan başka eşyalar bu katmanları yine gizleyebilir, bu yüzden oyunda kontrol edin.

##### Boyanmış kumaş neden önizlemede hareket etmiyor?

Yeni Öğe Oluştur, kumaş hareketini simüle etmez. Kumaş boyaması olan bir içe aktarım için **Şablon kumaşı / fizik** açık kalsın; yerleştirmeyi uygulayıp kumaş uyarılarını inceleyin. Boyanmış kumaş ve oluşturulan kılavuzlar deneyseldir ve oyunda kontrol edilmemiştir.

##### İçe aktardığım eşya neden çok küçük, çok büyük veya yanlış yöne dönük?

Zırh ve giysiler tam dışa aktarıldıkları gibi yerleştirilir; bu yüzden onları oyunun vücut çerçevesinde dik durur halde, tercihen **Rig'i GLB olarak dışa aktar…** ile alınan rig üzerinde dışa aktarın. **Şablona sığdır** modeli şablona göre ölçekler, döndürür ve taşır; **Döndürmeyi sıfırla** dönüşü geri alır. Silahlar için **Hızlı döndürme** ve yerleştirme değerlerini kullanın. Ardından **Yerleştirmeyi uygula**'yı seçin.

##### FBX içe aktarabilir miyim?

Evet. CDMW, FBX'i Blender ile dönüştürür; bu yüzden ilk seferde blender.exe'yi sorar. Rig'li modeller için GLB daha iyi bir seçimdir.

##### Modelimde çok fazla köşe varsa ne yapmalıyım?

Her mesh bölümü 65.535 köşeyle sınırlıdır. Modeli içe aktarmadan önce Blender'da, örneğin Decimate ile azaltın.

### [Dokular](#workflow_overview)

##### DDS dönüştürücü yüklemem gerekiyor mu?

Hayır. Birlikte gelen cd-texture-dx.exe DDS dönüştürme ve yeniden oluşturmayı yapar. Desteklenen GPU önizlemeleri DDS’yi doğrudan okur; diğerleri dönüştürücüyü kullanmaya devam eder.

##### Her dokuyu yükseltmeli miyim?

Hayır. Görünür renk, kullanıcı arayüzü veya yayıcı dokularla başlayın. Aileyi tanımadığınız sürece normaller, paketlenmiş maskeler, vektörler, yükseklik haritaları ve yer değiştirme haritaları genellikle öncelikli olarak korunmalıdır.

##### Doku Değiştirici'yi ne zaman kullanmalıyım?

Bir defaya mahsus düzenlenen PNG/DDS değişimleri için bunu kullanın. Ayrı dosyalı bir DDS ağacını toplu olarak yeniden oluşturmak veya toplu olarak ölçeklendirmek için Doku İş Akışı'nı kullanın.

##### En güvenli ilk arka uç nedir?

Kullanın **Devre dışı** ilk olarak yolları ve DDS yeniden oluşturma davranışını kanıtlamak için. Daha sonra ilk olarak doğrudan **Real-ESRGAN NCNN** veya iyi olduğu bilinen **chaiNNer** küçük bir alt kümedeki zincir.

##### Çıktı parlaklığı veya ayrıntı neden değişti?

Yükseltilmiş modeller ve düzeltme modları luma, kontrast, alfa veya ayrıntıyı değiştirebilir. Orijinalle karşılaştırın, farklı bir modeli test edin, agresif ayarları azaltın veya görünür dokular için Kaynak Eşleştirme düzeltmesini deneyin.

### Genel

##### Bir yapay zekâ uygulaması benim için mod yapabilir mi?

Bir yapay zekâ uygulaması siz izlerken CDMW'nin araçlarında çalışabilir, ancak bir mod yapıcı değil, bir yardımcıdır: derlemeden önce her değişikliği inceleyin ve modu kendiniz oyunda deneyin. Bkz. [Yapay Zekâ Bağlantıları (MCP)](#ai_connections).

##### Uygulama yaması doğrudan arşivlenebilir mi?

CDMW, DMM için mod derler. Göz atma, önizleme ve çıkarma işlemleri oyun arşivlerini yalnızca okur.

##### Ayarlar nerede saklanır?

Yapılandırma dosyası ve önbellek, çalıştırılabilir veya yerel kaynak ödemesinin yanında saklanır. Bkz. [Ayarlar, Dosyalar ve Bağımlılıklar](#settings_files).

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

- **Arşiv Tarayıcısı** Crimson Desert arşivlerini tarar ve düz liste ya da ağaç görünümünde gösterir.

1. Dosyaları önizlemek ve çıkarmak veya desteklenen düzenlemeleri gevşek DMM modları olarak yazmak için kullanın.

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
- Kullanın **NPC Bulucu** ile bir NPC'yi adına ya da kimliğine göre bulun ve görünüm dosyasının listelediği her parçayı listeleyin: zırh, gövde, baş ve saç, her biri kendi `.pac` dosyasıyla birlikte.
- Referans verilen model dokularını inceleyin, desteklenen meshleri bağımlılıklarıyla birlikte OBJ/FBX olarak dışa aktarın veya birini doğrudan Mesh Düzenleyici'de açın. Değiştirme/içe aktarma önizlemesi, takas, malzeme düzenleme ve doku aracı aktarımları Arşiv Tarayıcısı mesh eylemleri değildir.
- Kullanın [Yerleştirme ve Animasyonlar](#placement_studio) desteklenen donanım yerleşimini, soketleri ve animasyon değiştirmelerini incelemek için.
- Kullanın [Prefab Denetçisi](#prefab_inspector) ile bir prefab'ın nelerden oluştuğunu değiştirip mod olarak kaydedin.
- DDS girdilerini burada düzenlemeden inceleyin ve çıkarın.
- Yedeği Geri Yükle..., eski bir CDMW sürümünün oyunda değiştirdiği arşiv dosyalarını o sırada oluşturduğu yedekten geri yükler. Yazmadan önce sorar ve yalnızca o yedekteki dosyaları geri yükler. CDMW artık oyun arşivlerini kendisi değiştirmez; oluşturduğu her şey bir moddur. Bir dosyayı yalnızca CDMW'de ayarlı oyun klasörünün içine geri yazar; başka bir oyun klasörü için yapılmış bir yedek, hiçbir şey yazılmadan reddedilir ve mesaj dosyanın adını verir.
- Eski Bir CDMW'nin Kurduklarını Kaldır..., 0.11.0-alpha.31 sürümüne kadar CDMW'nin oyun klasörüne kurabildiği katmanları ve oyun yükleyicisini kaldırır. Önce denetler ve kaldıracağı her klasörü, dosyayı ve kaydı listeler; yalnızca CDMW'nin oraya koyduğunu kanıtlayabildiklerini kaldırır, geri kalan her şeyi CDMW'ye ait değil olarak listeler. ASI yükleyiciniz ve kayıt yedekleriniz korunur; **DMM'ye gönder**'in kullandığı öğe numaraları önce CDMW klasörüne taşınır. Bir şey kaldırmadan önce sorar, oyun veya DMM açıkken reddeder ve değiştirdiği her dosyayı yedekler; böylece Yedeği Geri Yükle... hepsini geri getirir. Denetim, oyunun güncel sürümünün bağlama listesinin hâlâ CDMW klasörlerini içerdiğini söylerse önce Steam'de Oyun dosyalarının bütünlüğünü doğrula'yı kullanın, sonra yeniden denetleyin.
- Sesleri değiştirin ve ses bankalarını DMM için ayrı dosyalı modlar olarak düzenleyin: **WAV'ı Ayrı Dosyalı Mod Olarak İçe Aktar** hedef: `.wem`, ve **Gömülü Sesi Ayrı Dosyalı Mod Olarak Değiştir** veya **Ses Bankasını Ayrı Dosyalı Mod Olarak Düzenle** hedef: `.bnk`. Yüklü oyun arşivleri değiştirilmez. Bkz. [Arşiv Tarayıcısı Kılavuzları](#archive_guides).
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

- **Öğe Bulucu** öğenin takılan parçalarını Arşivlere Göz At'ta birlikte açar.
- Öğenin malzeme çeşitleri kullanılır ve yere bırakıldığında görünen model açılmaz.
- **Set bileşenleri** seti dosyaya göre gruplar.
- Bir dosyayı seçince parçaları vurgulanır ve set görünür kalır.

- **Sahne** 3B önizlemenin yanında yer alan, boyutu değiştirilebilir bir dosya ve parça listesidir.
- Bir dosyayı veya parçayı göstermek için işaretleyin.
- Kın gibi yüklenmemiş prefabrik parçalar da gösterilebilir.
- Vurgulamak için üzerine gelin, seçmek için tıklayın.
- Boş bir yere tıklamak veya Esc'ye basmak seçimi kaldırır.

- Kullanın **Tümünü göster** veya **İzole** panelde ya da sağ tıklama menüsünde kullanılabilir.
- Menüde şunlar da vardır: **Gizle** ve **Yalnızca bu dosyayı önizle**.
- Seçin **İşaretli parçaları Mesh Düzenleyici'de aç** ile işaretli bir parçası olan tüm dosyaları tek oturumda açın.
- İşaretlenmemiş parçalar gizlenir.

- **Sahneye ekle** farklı öğelerden veya klasörlerden modelleri tek bir önizlemede toplar.
- Dosya listesinde bir modele sağ tıklayıp bu öğeyi seçin: model, önizlemede zaten bulunan modellerle birlikte gösterilir.
- Gösterilen modelde seçildiğinde o modelle bir sahne başlatır.
- Sonraki modeli arayın ve onu da ekleyin; siz ararken sahne korunur, Kapsamı Temizle ise sahneyi bitirir.

- **Sahneden kaldır** Sahne panelinin sağ tık menüsünde bir dosyayı sahneden çıkarır.
- Tek bir model kaldığında önizleme onu tek başına gösterir.
- **İşaretli parçaları Mesh Düzenleyici'de aç** sahnenin modellerini tek bir oturum olarak açar ve **Mod Oluştur** değişen her dosyayı tek bir moda yazar.

- Bir sahne en fazla 33 model alır ve yalnızca .pac modeller eklenebilir.
- Her model kendi model uzayında çizilir: zırh gövdeye oturur, silah veya dekor ise kendi orijininde durur.

> [!NOTE]
> Sahneye ekle hiçbir şeyi yerine taşımaz.

- Eklediğiniz bir model varsayılan malzeme varyantıyla çizilir; bir öğe setinin parçaları öğenin renklerini korur.
- Yeni bir sahne başlatmak için sahnedeki bir modelde Yalnızca bu dosyayı önizle'yi seçin.

- Arşivlere Göz At her modelde paneli gösterir.
- Model Kitaplığı, Yeni Öğe Oluştur, Karakter Bulucu ve referans önizlemesi paneli birden fazla parçalı modellerde gösterir.

- Öğe Bulucu, bulunan gemi simgelerini ve model bağlantılarını gösterir; simge bulunamazsa harfli kutu korunur.
- Vücut ve Yüz Bulucu, karakter adlarını hem temel oyundan hem de DLC’den okur.

- DLC, çoğu doku, bölüm verisi ve model olmak üzere yaklaşık 13.500 temel dosyanın kendi kopyalarını içerir.
- Arşiv Tarayıcısı, önizlemeler ve düzenleyiciler DLC'nin kopyasını açar; oyunun temel dosya yerine bu kopyayı yüklemesi beklenir.
- Eşya adına göre arama DLC eşyalarını da bulur.
- Doku paketleri yalnızca DLC'de bulunan dokuları da değiştirebilir; böyle bir paket için DLC'nin yüklü olması gerekir.
- Ses girişleri, oyun arşivlerini değiştirmek yerine DMM için ayrı dosyalı bir mod yazan WAV'ı Ayrı Dosyalı **Mod** Olarak İçe Aktar seçeneğini sunar.

1. Arşivlere Göz At ve doku değiştirme önizlemesi desteklenen DDS dokularını GPU’da gösterir.
1. RGB, R, G, B veya A, bir mip düzeyi ve isteğe bağlı normal Z yeniden oluşturmayı seçin; **Sığdır**, %100, yakınlaştırma ve kaydırmayı kullanın.

- İşaretli kanallar -1’de siyahtan +1’de beyaza eşlenir.

> [!NOTE]
> Desteklenmeyen girdiler görüntü önizlemesi kullanır.

- Düzenleme tuvali değişmez.

DDS önizlemesinde ham baytlar görünüyorsa Ayrıntılar bölümünü açın ve raporunuza dosya yolunu ve Decoded preview failed ile başlayan satırı ekleyin.

> [!NOTE]
> Okunabilir dizeler tek başına kod çözme hatasını belirlemez.

- Hazırlanan arşiv dosyaları ve DDS önizleme önbellekleri, Windows ayarlarını değiştirmeden uzun Windows yollarını destekler.
- Erişim yine de başarısız olursa Ayrıntılar bölümünde işletim sistemi hatası ve yol uzunluğu gösterilir.

- Başarısız önizlemeyi yeniden denemek için DDS girdisini tekrar açın veya Yenile seçeneğini kullanın.
- Yedek olarak gösterilen ham baytlar başarılı önizleme olarak kaydedilmez.

1. Seçili girdi için kullanılabilir düzenleme ve dışa aktarma işlemlerini önizlemenin yanındaki eylemlerde görün.

- Modelin başvurduğu dokular kullanılamıyorsa Önizleme, dokuların kullanılamadığına dair bir uyarıyla modelin geometrisini gösterir.
- Başka bir malzemenin varsayılan dokuları kullanılmaz.

**Eylemler > Düzenlenen sonuçlar...** geçerli uygulama oturumu boyunca Mesh Düzenleyici üzerinden eklenen mesh'leri listeler; böylece yeni bir düzenleme turu için birini açabilirsiniz.

#### DMM'de bağlı modlar (deneysel)

- DMM 5 modları şu yolla bağladığında `bin64\dmm\manifest.tsv`, Arşivlere Göz At, önizlemeler, Mesh Düzenleyici, Doku Düzenleyici ve Çıkart oyun tablolarını orijinal bırakarak oyunun kendi dosyaları yerine DMM'nin bağladığı dosyaları açar.
- Önizlemelerde bir DMM mod rozeti gösterilir ve Ayrıntılar etkin modu belirtir; CDMW asla DMM'nin dosyalarını değiştirmez.

Tıklayın **DMM Modları** düğmesine tıklayarak doğrudan **Mod yönetimi > DMM'ye Bağlı**, bağlı tüm dosyaları ve etkin modlar arasındaki çakışmaları inceleyin, DMM ile orijinal önizleme arasında anında geçiş yapın, Arşivlere Göz At'ı filtreleyin veya bağlı ya da üzerine yazılmış mesh ve DDS dokularını doğrudan açın.

#### İskelete bağlı çıkartma dizileri

- Arşiv Tarayıcısı’nda bir PASEQ dosyasına sağ tıklayıp İskelete bağlı çıkartmayı düzenle... seçeneğini kullanarak mevcut doku yollarını ve ayarları değiştirin, ardından bağımsız bir kopya kaydedin.
- Yalnızca kayıtlı ayarlar gösterilir; bulunmayan ayarlar oyunun varsayılanlarını korur.
- Doku yollarının uzunluğu değişebilir.
- Değişiklik yapılmadan kaydetmek özgün baytları korur; düzenlenen kopyalar yeniden açılarak istenmeyen değişiklikler denetlenir.

> [!WARNING]
> Bu deneysel düzenleyici, meta veri 3 ve serileştirme 13/14 kullanan iskelete bağlı çıkartma dizilerini destekler.

> [!NOTE]
> Olay veya ayar eklemez, efekti kurmaz; oyun içi karıştırma, bağlama veya kaldırmayı doğrulamaz.

#### GLB / FBX / OBJ dışa aktarma

1. Tek bir PAC, PAM veya PAMLOD modeli için Bu modeli GLB olarak dışa aktar... seçeneğini kullanın.

- İskeletli düzenleme için GLB ilk sıradadır; FBX ve OBJ de kullanılabilir.
- GLB, eşlik eden meta verileri ve bulunan dokuları, iskelet ve kemik eşlemesi çözümlendiğinde de ağırlıkları içerir.

1. Gidiş-dönüş düzenleme için eşlik eden dosyaları bir arada tutun.
1. Uyarıları inceleyin: eksik iskelet veya çözümlenmemiş eşleme, çıktıda kullanılabilir ağırlık olmadığı anlamına gelir.

- OBJ yalnızca geometri içerir.

- Şu klasördeki NPC zırh ve giysileri: `character/model/3_npc/`, **GLB** ve **FBX** olarak dışa aktarılırken NPC'nin ırkı ve vücut tipine uygun oyuncu iskeleti kullanılır.
- Az sayıda parçanın rig'i yoktur: oyundaki hiçbir iskelet tüm kemiklerini içermez, bu yüzden yalnızca iskelet ve ağırlıklar olmadan dışa aktarılabilirler.

OBJ dışa aktarımı, arayüz dilinden bağımsız olarak çıktı klasörü ve dosya adlarında Çince ve İngilizce dışındaki diğer karakterleri destekler.

1. Ctrl veya Shift ile PAC, PAM veya PAMLOD dosya satırlarını seçin. Klasörler ve diğer dosya türleri hariç tutulur.
1. Birden fazla model için Dışa Aktar altında «Seçili modelleri topluca GLB olarak dışa aktar...» (veya FBX ya da OBJ) seçeneğini, ardından çıktı klasörünü seçin.
1. Her model, bulunan başvuru dosyalarıyla birlikte yeni bir klasöre yazılır. Mevcut klasörler korunur. OBJ kaynak koordinatlarını korur. İskelet olmadan dışa aktarmaya izin ver etkin değilse, kullanılabilir iskeleti olmayan PAC modellerinin GLB veya FBX olarak dışa aktarılması başarısız olur.
1. Modeller sırayla dışa aktarılır. İptal, tamamlanan dışa aktarımları korur ve kalan işi durdurur. Model başına sonuçları inceleyin; hataları veya uyarıları paylaşmak için Raporu kopyala seçeneğini kullanın.

<a id="archive_guides"></a>

### Arşiv Tarayıcısı Kılavuzları

#### Paketleri tarayın

1. Paket kökünü şurada ayarlayın **Ayarlar > Yollar > Arşiv Konumları**. Bu, oyun arşiv dosyalarını içeren Crimson Desert klasörü veya paket kökü olmalıdır.
1. Tıklayın **Tara**. Paket dosyaları değişmediyse yinelenen taramalarda önbelleğe alınmış sonucu kullanın.
1. Kullanın **Yenile** seçeneğini bir oyun güncellemesinden sonra kullanın. Düğme ilk sürüm kontrolünden itibaren şu işleve geçer: **İptal** Yenileme bitene kadar Tarama ve oyun klasörü alanı kullanılamaz.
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
- Okları Öğe Bulucu'da şu kategoride bulun: **Silah > Oklar / Cephane** kategorisine bakın.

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

Hareketlerin, prefab efektlerinin veya yapay zekâ hareketinin hızını değiştirmek için şunu kullanın: [Hız ve Prefab'lar](#speed_prefabs) (Oluşturma altında).

> [!WARNING]
> **Eylem Grafikleri**'ne tıklayıp Hız ve Prefab'lar (deneysel)... seçeneğini seçin ya da bir eylem grafiğine (.paac) sağ tıklayarak onu o grafiğin setiyle açın.

> [!WARNING]
> Oyun Tablosu Değerlerini **Düzenle** ayrıca yapay zekâ hareket hızlarını ve itilen nesne hızını da sunar (deneysel, oyunda test edilmedi).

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
- Bir sonuca çift tıklayın veya şu seçeneği kullanın: **Tam dosyaları göster** seçeneği Arşivlere Göz At'ta tam dosyaları açar.

1. Şu seçenek **İlgili dosyaları göster** bağımlılıkları açar.

- Küçük resimler gezinirken yüklenir.

- Yüz önizlemesinde ve şu dışa aktarımda **FBX olarak dışa aktar…** görünümün gözleri, kaşları ve diğer yüz parçaları da bulunur.
- **Tam dosyaları göster** yüz sonuçlarında hâlâ yalnızca kafa dosyasını listeler.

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

#### Bir NPC'nin parçalarını bulma

- Taramadan sonra açın **NPC Bulucu** seçeneğini Arşivlere Göz At'tan açın ya da **NPC Bulucu'da aç** seçeneğini Vücut ve Yüz Bulucu'da seçin.
- Şunun gibi bir ad arayın: *Ross*, dahili bir ad, bir görünüm dosyası ya da bir karakter kimliği arayın; tam bir kimlik yalnızca o karakteri gösterir.
- **Tür** listeyi NPC'ler, yaratıklar, binekler ya da oyuncuyla daraltır ve **Zırhı olan** zırhsız görünümleri gizler.

- Bir NPC seçildiğinde görünüm dosyasının parçaları listelenir: önce her `<Armor>` prefabriğindeki zırh, yuvasıyla (Upperbody, Lowerbody, Cloak, Foot, Hand, Helm), ardından gövde, baş ve saç.
- Birden fazla görünüm varyantı olan bir NPC'nin bir varyant listesi vardır.
- Bir oturumun ilk taraması her görünüm dosyasını ve prefabriği okur; sonraki açılışlar önbellek kullanır.

- **Kıyafeti Arşivlere Göz At'ta göster** kıyafetin her parçasını giyilen bir set olarak gösterir, **Arşivlere Göz At'ta göster** seçili parçayı gösterir ve **Mesh Düzenleyici'de aç** seçili parçayı açar.
- **Yeni Öğe Oluştur içinde kullan** biliniyorsa parçayı kullanan bir öğeyle başlar.
- **Giyenler** aynı modeli ya da prefabriği kullanan her görünümü listeler.
- **Listeyi dışa aktar…** kıyafeti CSV ya da metin olarak kaydeder.

- Prefabrik ya da modeli arşivlerde olmayan bir parça, nedeniyle birlikte listede kalır.
- CDMW burada dosyaları yalnızca okur; hiçbir şeyi değiştirmez.

| Hedef | Kullanın | Notlar |
| --- | --- | --- |
| Bir karakter veya öğe modeli bulun | Dosya köküne, klasöre veya oyun içi adına göre arama yapın; **Öğe Adı** mevcut olduğunda sütun. | Araç ipucu, ikinci bir tablo sütununu güvenle harcamadan doğrudan adları ve çıkarımlı gezinme kanıtlarını tanımlar. |
| Hangi kopyanın etkin olduğunu söyleyin | Salt okunur **Eyalet** sütun. | **Aktif mod** şu anda orijinal üzerinden kazanan yedek veridir; **Gölgeli orijinal** veya **Önceliği bastırılan mod** aynı sanal yola sahip başka bir satırın önceliğe sahip olduğu anlamına gelir. |
| Bir model tarafından kullanılan dokuları bulun | Modeli seçip tıklayın **Varlık Ailesi**. | Çözüldü, uygulamanın bir arşiv girişi bulduğu anlamına gelir; kısmi, meta verilerin mevcut olduğu ancak bazı doku kod çözme veya arşiv verilerinin eksik olduğu anlamına gelir. |
| Ekipman yerleşimini gözden geçirin | Açın **Yerleştirme ve Animasyonlar**. | Hedefi ve değiştirmeyi hazırlayın, yerleşimlerini ve animasyonlarını karşılaştırın, ardından dışa aktarmadan önce dosyaların tamamını inceleyin. |
| Malzeme değerlerini bul | Gevşek `.pac_xml`, `.pam_xml`, `.pamlod_xml`veya `.pami` yardımcı dosyalar. | Ek dosyayı ve Varlık Ailesini salt okunur bağlam olarak inceleyin. Mesh Düzenleyici, malzeme bağımlılıkları kayıtlı olan desteklenen parçalar için deneysel **Parıltı**, Yarı Saydamlık ve **Gölgelendirici deneyleri** sunar. |
| Seçilen bir dosyayı anlayın | Açın **Ayrıntılar**. | Ayrıntılar arasında paket, ham/depolanmış boyut, sıkıştırma, önizleme tanılamaları, okunabilirlik bulunur dizeler ve içe aktarma özetleri. |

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
- [Tablolar](#new_item_studio-2)
- [Kimlik](#new_item_studio-3)
- [Bir pakete devam et](#new_item_studio-4)
- [Model ve Yerleştirme](#new_item_studio-5)
- [İstatistikler ve Fiyatlar](#new_item_studio-6)
- [Efektler ve avantajlar](#new_item_studio-7)
- [Dağıtım](#new_item_studio-8)
- [Çıktı](#new_item_studio-9)
- [Sorun giderme](#new_item_studio-10)
- [Uygulamalı örnekler](#new_item_studio-11)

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

> [!NOTE]
> Efektler yaklaşık önizlemelerdir ve element hasarı eklemez.

> [!WARNING]
> Modun başarıyla oluşturulması veya oyunun açılması; kayıtlı oyunda eşyanın kuşanılabildiğini, görünümünü, özelliklerini veya davranışını doğrulamaz.

<a id="new_item_studio-1"></a>

### Şablon

1. Aynı ekipman ailesinden bir şablonla başlayın.
1. İlk testte özgün modelini koruyun, bir ad belirleyin, desteklenen bir mağaza yolu seçin ve ayrı bir paket oluşturun.

- Böylece içe aktarılan geometri, malzeme veya efekt eklemeden önce kimliği ve dağıtımı kontrol edersiniz.

- **Şablon** önizlemesinin altındaki Giyebilenler, devralınan karakterleri veya model uyumunu değiştirmeden Kliff, Damiane veya Oongka ekler.
- Kadın Kliff için Kliff’i seçin.
- DMM dışa aktarımları ve .cdmw paketleri seçimi korur; şablonu değiştirmek sıfırlar.

> [!NOTE]
> Giyilebilirlik hâlâ oyunda kontrol edilmelidir.

> [!NOTE]
> Şablonlar arasında oynanabilir bir karakterin giymediği teçhizat da vardır: at teçhizatı, evcil hayvan teçhizatı, binek yaratıklar ve ejderha için zırh, gemi parçaları, araba parçaları ve savaş makinesi parçaları.

- Bunlar için Giyebilenler, karakter seçenekleri yerine şablonu kimin giydiğini gösterir: türünü, modellerinin yapıldığı at ırklarını, evcil hayvanları, gemi gövdelerini veya arabaları ve kaç giyilen modeli olduğunu.
- Yalnızca gösterir.
- Kategorinin yanındaki Giyen, bir seferde tek türün şablonlarını, her türün kaç şablonu olduğuyla listeler; Hepsi her şablonu listeler.
- Bu şablonlardan yapılan yeni öğeler oyunda test edilmemiştir.

- Zırhlar ve giysiler için «Model ve Yerleştirme», DMM üzerinden yüklenmiş bir modeli uyarlama referansı olarak gösterebilir: önizlemenin altında, «Uyarlama referansı — yalnızca önizleme» bölümünde «Yüklü modellere göz at…» seçeneğini seçin.

1. Yüklü bir mod, ekipman parçası ve model seçip ardından «**Uyarlama referansını göster**» seçeneğini seçin.
1. Öğenizin yanında karşılaştırın veya üst üste görünümü kullanın.
1. Öğeyi değiştirmek için kendi modelinizi içe aktarın ve «**Yerleştirmeyi uygula**» seçeneğini seçin.

- Yüklü referans ve dokuları DMM dışa aktarımlarına veya .cdmw paketlerine hiçbir zaman dahil edilmez.

1. «Referansı kaldır», referansı önizlemeden kaldırır.

- Kurulu güncellemeleri okumak için seçiciyi yeniden açın veya DMM’yi yenile seçeneğini kullanın; güncellenen referans yeniden seçilmelidir.
- Modlar ayrı kurulu kalır.

> [!NOTE]
> CDMW, CC’nin özel profillerini okumaz veya otomatik uyarlama kurallarını uygulamaz.

- Oyunun özgün parçalarını koruyan yeni eşyalar bu kuralları oyunda kullanabilir; özel parçalar ayrıca uyarlanmalıdır.
- Giyebilenler, Equip All Armor’dan bağımsız olarak giyme iznini yeni eşyaya yazar.
- Kısıtlamasız bir şablon zaten tüm karakterlere izin verir.

- Yeni parçalar, ortak parça tablosu korunarak DMM 4.4.0 veya sonrası için ek kayıtlar olarak dışa aktarılır.
- DMM’de arşivle birlikte eşya kayıtları girişini de etkinleştirin.

> [!NOTE]
> CDMW yinelenen CC/FAF/FAM parça kuralları eklemez.

Yeni modellerin boyaları kendi model yolu satırlarını ve desteklenen malzeme eşlemelerini gerektirir.

> [!NOTE]
> Önizleme ve dışa aktarma kontrolleri oyun içindeki uyumu veya giyilebilirliği kanıtlamaz.

<a id="new_item_studio-2"></a>

### Tablolar

- **Yeni tablo...**, **Şablon** sayfasında Bul'un yanında, kendi resimlerinizi yeni tablolar olarak ekler.

1. Bir çerçeve (oyunun tablolarının kullandığı çerçeveler, boyuta göre sıralı), bir PNG veya JPG resmi ve resmin tuvali doldurup doldurmayacağını ya da tamamen gösterileceğini seçin.

- Bir ad ve açıklama yazın; İngilizce zorunludur, diğer diller eksikse İngilizceyi kullanır.
- **Tablo ekle** ile birkaç tabloyu tek oluşturmada toplar.

- İletişim kutusunun ortası sonucu gösterir.
- **Önden görünüm** seçilen çerçeveyi ölçekli olarak, tuvalinde resminizle ve derlemenin yazdığı doku kadar yumuşak çizer.
- **3B görünüm** oyunun çerçeve ağını tuvalinde resminizle, Yeni Öğe Oluştur'un 3B önizlemesinde gösterir; döndürmek için sürükleyin, yakınlaştırmak için kaydırın.
- İkisi de oyunun kendisi değildir.
- **Derleme günlüğü**, durum satırının yanında, son derlemenin ne yazdığını gösterir.

- **Modu oluştur** bir DMM mod klasörü yazar.
- Her tablo yeni anahtarlarla kendi öğesini, gimmick'ini ve konut nesnesini alır ve tabloların konut grubuna katılır.
- Çerçevenin ağı paylaşılır ve resim kendi dokusu olur; bu yüzden oyunun hiçbir tablosu değiştirilmez.
- Daha sonra başka tablolar eklemek için onları aynı klasöre oluşturun; klasördeki tablolar korunur.
- Başka bir mod içeren klasör reddedilir.

- Yeni bir tablo, aynı çerçeveyi kullanan bir oyun tablosunun fiyatını ve bilgi kaydını korur ve hiçbir mağazaya ya da öğe grubuna eklenmez.
- Özel tablolar oyunda test edilmedi: konut menüsünde görünüp görünmedikleri ve bir oyuncunun nasıl edindiği belirlenmedi.

<a id="new_item_studio-3"></a>

### Kimlik

1. Oyuncunun göreceği şeyler için görünen adı ve açıklamayı kullanın.

- Otomatik teknik tanımlayıcılar bilinen çakışmaları önler; Manuel gelişmiş bir seçimdir.
- Mod klasörü adını değiştirmek öğenin kimliğini değil, paket üstverisini değiştirir.
- Mevcut bağımsız paketi güncellerken seçili paket kimliği açıkça korunmalıdır.

<a id="new_item_studio-4"></a>

### Bir pakete devam et

- **Taslaklar ve Modlar**, burada yazdığınız her .cdmw öğe paketini listeler.

1. Öğeyi yazıldığı ayarlarla yeniden açmak için orada **Düzenlemeye Devam Et** seçeneğini seçin.

- Planı oluşturun, ardından aynı kimlikle geri yazmak için **Çıktı** adımında Devam ettirilen paketi güncelle seçeneğini seçin.

- Devam ettirilen öğe, paketteki bitmiş modeli yerleşimi ve malzemeleriyle birlikte yazıldığı haliyle korur.
- Yerleşimini, saydamlığını, yüzeyini veya shader ayarlarını değiştirmek için kaynak modeli yeniden içe aktarın.
- Görseli taşınmış özel bir simge, siz başka bir görsel seçene kadar paketin simgesini korur.

<a id="new_item_studio-5"></a>

### Model ve Yerleştirme

1. Modeli, başvurduğu dokularla birlikte içe aktarın.

- FBX, yapılandırılmış Blender yürütülebilir dosyasını kullanır.

1. Her parçayı ve varyantı inceleyin; zırh için uyumlu skin ağırlıkları ve desteklenen bir şablon ya da donör gövde gerekir.

> [!NOTE]
> Bir bölüm 65.535 köşeyi aşamaz.

> [!WARNING]
> Çalışan önizleme tek başına dışa aktarma uyumluluğunu kanıtlamaz.

- Önizlemenin solundaki «**Bileşenler**», düzenlediğiniz parçayı seçer.
- Sağda o parçanın ayarları bölümler halinde yer alır: «Model» (dosya, kaynak, ağırlıklar, rig ve içe aktarma notları), «**Mesh Düzenleyici ve kumaş**», ardından «Yerleştirme», «Görünüm», «Boyalar» ve «Simge», zırh ve giysiler için de «**Alttaki vücut**».
- «**Yerleştirmeyi uygula**» altta kalır; görünüm seçenekleri ve uyum referansı önizlemenin altındadır.

1. İçe aktarılan modeli parçalara ayırmak veya kumaş boyamak için «**Mesh Düzenleyici'de aç**» seçeneğini seçin.
1. Yüzleri seçip «**Parça Oluştur**» seçeneğini seçin veya «Kumaş» sayfasında kumaş boyayın.
1. İşiniz bittiğinde «**Bitir ve Yeni Öğe Oluştur ekranına dön**» seçeneğini seçin.

- CDMW geri döner, düzenlemeyi kullanır ve yerleştirme daha önce uygulanmışsa yeniden uygular.
- Düzenleme Mesh Düzenleyici'de kalırsa «**Mesh Düzenleyici değişikliklerini kullan**» seçeneğini seçin.
- «Mesh Düzenleyici» içinde bir parçayı gizlemek onu yalnızca orada gizler; öğeye dahil etmemek için yüzlerini silin.

> [!WARNING]
> **Kumaş boyası (deneysel)**, içe aktarılan bir giysinin hangi kısımlarının sallanacağını belirler.

1. «**Şablon kumaşı / fizik**» seçeneğini açın, ardından Mesh Düzenleyici'nin «Kumaş» sayfasında «**Fırça**»yı seçip sallanması gereken parçaların üzerinde sürükleyin ya da bir elbise veya pelerin için «**Tüm modeli boya**»yı seçin.

- «**Silgi**» boyanan alanları kemiklere geri verir. 0 değerinde kemikleri izler, 1 değerinde tamamen sallanırlar.

1. «**Yerleştirmeyi uygula**», boyalı alanları şablonun kendi kumaşına bağlar; bu nedenle kumaşı giysinize kabaca uyan bir şablon seçin.

> [!NOTE]
> Önizleme kumaş hareketini göstermez ve kumaş boyası henüz oyunda doğrulanmamıştır.

- **Boyalı kumaş**, boyalı alanların neyi izleyeceğini belirler.
- **Şablonun kumaşını izler** varsayılandır.

> [!WARNING]
> **Kendi kumaş kılavuzlarını alır (deneysel)**, şablonun kumaş kılavuzlarını kaldırır ve boyalı alandan yenilerini oluşturur; böylece giysinin, kumaşı kendisine uyan bir şablona ihtiyacı olmaz.

- Yeni kumaş, boyanın boyanmamış alanlarla birleştiği yerlerden ve sabitlemelerden sarkar: Mesh Düzenleyici'nin Kumaş sayfasında **Sabitleme fırçası**'nı seçin ve bağlı kalacak yerlerin üzerinde sürükleyin.
- Tüm modeli kaplayan bir boyanın boyanmamış kenarı olmadığından sabitleme gerekir.
- Düğme gibi, hiçbir şeyin tutmadığı ayrı bir boyalı parça, tutulan en yakın kumaşı izler.

- Büyük bir boyalı alan, 1.024 kumaş kılavuzu sınırına kadar seyreltilir; **Yerleştirmeyi uygula** alanın küçültülemediğini bildirirse daha küçük bir alan boyayın.
- **Kumaş profili**, yeni kumaşın nasıl hareket edeceğini belirler (sertlik, ağırlık, sönümleme): oyunun kataloğundan başka bir profil seçmediğiniz sürece şablonun profili korunur.
- Kendi kumaş kılavuzları önizlemede gösterilmez ve oyunda doğrulanmamıştır.

Rig'li bir model için içe aktarmadan önce «Model» bölümünde «Ağırlıklar»ı seçin.

> [!NOTE]
> «**İçe aktarılan ağırlıkları koru**» modeli reddederse «Model» bölümü nedenini söyler ve **“Şablondan aktar” ile yeniden içe aktar** seçeneğini sunar.

**Şablondan aktar**, modelin ağırlıklarını şablonunkilerle değiştirir; bu oyunun iskeletine göre ağırlıklandırılmamış bir model için bunu kullanın.

> [!NOTE]
> - Armatürü şablonun iskeletiyle eşleşmezse model oluşturulduğu gibi kullanılır; bu durumda yerleşimini kontrol edin.
> - **İçe aktarılan ağırlıkları koru** ağırlıklarınızı korur, ancak yalnızca şablonun kendi iskeletinde: Rig satırında **Rig'i GLB olarak dışa aktar…** seçeneğini seçin, modelinizi Blender'da bu rig'e göre ağırlıklandırın ve kemiklerini taşımayın, döndürmeyin veya yeniden ölçeklendirmeyin; bir pozu dinlenme pozu olarak da uygulamayın.

Farklı bir rig reddedilir ve mesaj en çok kayan kemiği belirtir.

- Bir yaratığın, bineğin veya öğe olmayan başka bir modelin ağırlıklarını yeniden atamak için PAC dosyasını “Arşiv Tarayıcısı” üzerinden “Mesh Düzenleyici” içinde açın.
- Buradaki “**Değiştirme Modelini İçe Aktar**” aynı ağırlık seçeneklerini ve kendine ait “Rig'i GLB Olarak Dışa Aktar” seçeneğini sunar.

- Zırh ve giysiler, otomatik döndürme veya ölçekleme olmadan dışa aktarıldıkları gibi yerleştirilir; bu yüzden onları oyunun gövde koordinat sisteminde dik duracak şekilde dışa aktarın.
- **Şablona sığdır** ise modeli ölçekleyip döndürerek ve taşıyarak şablona oturtur; sonuç yerleşim değerlerinde görünür ve **Döndürmeyi sıfırla** döndürmeyi geri alır.

1. **Taşı**, **Döndür** ve **Ölçek** önizleme tutamaçlarını seçer.

- Yerleşim sayı alanları kesin değerler sağlar; **Orantılı ölçek** bir eksen değiştirilirken oranları korur.

1. Referans karakteri, boyutu ve bağlantıyı birkaç açıdan inceleyin.
1. **Plan oluştur** öncesinde **Yerleştirmeyi uygula** seçin ve içe aktarılan modeli veya yerleşimi değiştirdikten sonra yeniden uygulayın.

- Görünüm ve **Alttaki vücut**, **Bileşenler**'de seçilen bileşene aittir; işareti kaldırılan bileşen vücut kesme kuralını da kaybeder.

1. Malzemelerini, dokularını, parıltısını, saydamlığını ve simgesini ayrı ayrı inceleyin.

- İçe aktarılan modellerde boyalar başlangıçta kapalıdır.

> [!NOTE]
> - Yumuşak saydamlık ile boyanmış kesikler farklı gölgelendirici koşulları gerektirir; üst üste binen saydam yüzeyler ve desteklenmeyen ışık geçirimi oyunda farklı görünebilir.
> - Oyun yarı saydam parçalarda parıltı göstermez.

1. Planın malzeme uyarılarını inceleyin.

> [!WARNING]
> Alt parçalar (deneysel), ekipmanın altında gizleyeceği şeyleri korur: cilt, saç veya pantolon için Lowerbody gibi giysi katmanları; **Katmanları bul** bunları varyant için listeler.

> [!NOTE]
> Paylaşılan küçültme kurallarını değiştirdiği için eşya paketi yerine DMM çıktısı oluşturun ve oyunda test edin; önizleme bunu göstermez.

<a id="new_item_studio-6"></a>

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

<a id="new_item_studio-7"></a>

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

<a id="new_item_studio-8"></a>

### Dağıtım

1. Oyuncunun öğeyi nasıl elde edeceğini seçin: desteklenen bir mağaza, tarif, ödül veya öğe grubu.
1. Miktarları, fiyatları, malzemeleri ve bağımlılıkları inceleyin.

> [!WARNING]
> Tarif ve ödül düzenlemeleri deneysel kalır.

- Geçerli bir öğe kaydı, çalışan bir dağıtım yolu yoksa normal oyunda hiç erişilebilir olmayabilir.

<a id="new_item_studio-9"></a>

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

<a id="new_item_studio-10"></a>

### Sorun giderme

- Oyunun 1.0.0.3663 sürümündeki güncellenmiş mağaza verileri desteklenir.
- Eski kompakt biçimler okunmaya devam eder ve dışa aktarımlar yeni mağaza ve ödül alanlarını korur.

1. Bu oyun güncellemesiyle uyumlu bir DMM sürümü kullanın.

- Yeni eşya modlarının hâlâ oyun içinde test edilmesi gerekir.

- Oyun veya bir mod arşivleri değiştirdikten sonraki ilk okuma, önbelleğe alınmış arşiv kataloğunu oyunun dizin dosyalarıyla karşılaştırır.
- Yavaş bir sürücüde bu bir dakika kadar sürebilir; sonraki okumalar, arşivler yeniden değişene kadar sonucu yeniden kullanır.

> [!NOTE]
> Eşya kayıtlarını değiştiren bir oyun yamasından sonra ItemInfo yapısı hatası oluşabilir; küçük yamalar her zaman CDMW güncellemesi gerektirmez.

- CDMW ve eşya modu güncellemelerini kontrol edin.
- Hata raporunu kopyala, kaynak tabloyu ve okuma ayrıntılarını içerir.
- Bilinmeyen bir yapı, güncel olmayan bir mod veya bozuk veriler anlamına da gelebilir.

- Bir içe aktarma, dinlenme pozundaki eklem konumlarının oyun rig'iyle eşleşmediğini bildirirse modelin armatürü şablonun iskeleti değildir.
- Sonraki içe aktarımdaki ağırlıklar altında **Şablondan aktar**'ı seçin ya da modeli **Rig'i GLB olarak dışa aktar…** ile alınan rig'e göre ağırlıklandırıp yeniden içe aktarın. 0.11.0-alpha.25 öncesi sürümler armatürü yok sayıyordu; bu yüzden o zaman içe aktarılan bir model artık reddedilebilir.

- **Plan oluştur** uygulanmamış değişiklik bildirirse model veya efekt adımına dönüp bunları uygulayın.
- Eksik dokular için içe aktarma bağımlılıklarını inceleyin.
- Kullanılamayan çıktılar için seçili yöneticinin koşullarını okuyun.

> [!NOTE]
> Kurtarmanın önizleme oturumuna bağlı kalmaması için özgün modeli, çalışma dosyalarını, dışa aktarılan paketi ve kurulum kaydını birbirinden ayırın.

<a id="new_item_studio-11"></a>

### Uygulamalı örnekler

**İlk test: bir oyun kılıcının yeniden adlandırılmış kopyası**

1. **Şablon**'da kılıcı arayın ve seçin.
1. **Kimlik**'te ayrılan kimlikleri koruyun ve İngilizce bir ad ile açıklama girin.
1. Model ve Yerleştirme'de bu ilk test için şablonun kendi modelini koruyun.
1. **Dağıtım**'da desteklenen bir dükkân seçin ve bir fiyat belirleyin.
1. **Çıktı**'da **Plan oluştur**'u seçin ve uyarılarını okuyun. Ardından bir DMM mod klasörü dışa aktarın veya **DMM'ye gönder**'i seçin.
1. DMM'de modu ve eşya kayıt girdisini etkinleştirin, ardından bağlayın. Kılıcı oyunda o dükkândan satın alın.

Bu çalıştığında kendi modelinizle yeni bir paket oluşturun; böylece sonraki bir sorun eşya kurulumunda değil modelde olur.

**Blender'dan kendi kılıcınız veya kalkanınız**

1. Blender'da modeli dokularıyla birlikte GLB olarak dışa aktarın. FBX de çalışır ancak Model adımında Blender'ın seçilmiş olmasını gerektirir. Her mesh bölümünü 65.535 köşenin altında tutun.
1. **Şablon**'da aynı silah türünden bir oyun eşyası seçin.
1. Model ve Yerleştirme'de dosyanızı içe aktarın. Silahlar şablonun kabzasına ve ağır ucuna göre oturtulur.
1. Silah birkaç açıdan karakter referansına göre doğru görünene kadar **Hızlı döndürme**, **Taşı**, **Döndür** ve **Ölçek**'i veya yerleştirme değerlerini kullanın.
1. **Yerleştirmeyi uygula**'yı seçin, ardından Görünüm'ü ve simgeyi kontrol edin.
1. **Dağıtım**'da bir dükkân seçin, ardından **Plan oluştur**'u seçin ve ilk örnekteki gibi dışa aktarın.

**Blender'dan zırh veya giysi**

1. **Şablon**'da aynı vücut yuvası için bir oyun eşyası seçin. Sallanması gereken bir giysi için kumaşı sizinkine kabaca benzeyen birini seçin.
1. Model ve Yerleştirme'de Rig satırındaki **Rig'i GLB olarak dışa aktar…**'ı seçin. Bu, şablon mesh'ini geçerli varyantın rig'i üzerinde kaydeder.
1. Blender'da bu GLB'yi içe aktarın. Giysinizi o vücut üzerinde dik durur halde modelleyin ve ağırlıklarını o iskelete atayın. Kemikleri taşımayın, döndürmeyin veya ölçeklemeyin ve bir pozu dinlenme pozu olarak uygulamayın.
1. Giysinizi Blender'dan iskeletiyle birlikte GLB olarak dışa aktarın.
1. Ağırlıklar altında **İçe aktarılan ağırlıkları koru**'yu seçin, ardından dosyanızı içe aktarın. Reddedilirse mesaj en çok sapan kemiği belirtir. Bunu Blender'da düzeltin veya **“Şablondan aktar” ile yeniden içe aktar**'ı seçin.
1. **Alttaki vücut**'ta giysinizin artık kesmesi gerekmeyen vücut veya giysi katmanlarını koruyun. Bunun için bir DMM mod klasörü gerekir.
1. **Yerleştirmeyi uygula**'yı, ardından **Plan oluştur**'u seçin ve bir DMM mod klasörü dışa aktarın. Oyunda, giysiyi giyebilen her karakterle test edin.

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
- [Kumaş kılavuzları, sabitlemeler ve çarpışma şekilleri (deneysel)](#mesh_editor-7)
- [Saç Araçları (Deneysel)](#mesh_editor-8)
- [Rig ve Ağırlıklar](#mesh_editor-9)
- [Biçimlendirme ve uyarlama](#mesh_editor-10)
- [Mesh Düzenlemeyi Bitir](#mesh_editor-11)
- [Aynı anda birden fazla mesh](#mesh_editor-12)
- [Dokuları düzenleme](#mesh_editor-13)
- [Malzeme renkleri](#mesh_editor-14)
- [Kayıtlı taslaklar ve oluşturulan modlar](#mesh_editor-15)
- [Mesh dosyasını dışa aktar](#mesh_editor-16)
- [PAC'ı Farklı Dışa Aktar…](#mesh_editor-17)
- [Mod Oluştur](#mesh_editor-18)
- [Klavye kısayolları](#mesh_editor-19)
- [Blender ile gidiş dönüş](#mesh_editor-20)
- [Uygulamalı örnekler](#mesh_editor-21)

</details>

<a id="mesh_editor"></a>

**Mesh Düzenleyici** Gömülü Rust/D3D12 düzenleyicide desteklenen arşivi veya yerel meshleri açar.

> [!NOTE]
> Eksik veya uyumsuz bir yardımcı, düzenlemeyi engeller ve Yeniden Dene seçeneğini sunar.

1. Mesh Düzenleyicide aç bir parçayı düzenlerken diğerlerini referans olarak gösterir.

- Düzenlenebilir parçayı değiştir, dosyayı değiştirmeden önce kaydedilmemiş değişiklikleri çözmenizi ister.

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
- **Base Color** da bunları gerektirir ve her malzemenin temel renk dokusunu ışıklandırma ve yansıma olmadan gösterir; böylece koyu veya çok yansıtıcı modeller daha kolay okunur.
- **Solid + Wire**, **X-Ray**, **Normals**, **Bounds** ve **Bones** inceleme görünümleri sunar.

- **Zemin** zemini ve üzerine düşen gölgeyi gösterir.
- **Zemin ızgarası** ızgarayı, kırmızı X ve mavi Z eksenini gösterir.
- **Gölgeler** ve **Ortam gölgelemesi** dokulu ve oyun dış mekân görünümlerinde başlangıçta açıktır.
- Simgelerde ve küçük resimlerde zemin yoktur.
- Simgeler saydam arka planda kendi gölgelerini korur.

- **Stüdyo (sabit ışıklar)** şu ayarın varsayılan **Aydınlatma ön ayarı**seçeneğidir.
- Görünümü döndürdüğünüzde ışıklar yerlerinde kalır ve oyundaki eşya simgelerine göre ayarlanmıştır.
- Önizleme kendi aydınlatmasını ve son işlemesini kullanır.

1. Stüdyo (sabit ışıklar) altında **Görünüm** panelindeki Islaklık, Pozlama ve Işık döndürme kaydırıcıları ağı veya dosyalarını değil, yalnızca 3D görünümün görünüşünü değiştirir.
1. **Sıfırla** onları geri alır.

- **Görünüm** modu, arka plan rengi, ışık ve zemin ayarları Mesh Düzenleyicide ve 3B önizlemelerde ortaktır.
- Yeni Öğe Oluştur'da önizlemeye özel seçenek: **Karanlık mod** veya **Genel ayarları kullan**seçilebilir.

1. Şu ayarı kapatarak **Geometriden sonra dokuları otomatik olarak yükle** yalnızca geometriyle başlayın.

- Varlıkta tanımlandıklarında, baş önizlemeleri gözleri ve dişleri yüzle birlikte yükler ve tanımlanmış biçimi uygular.
- İris ve göz bebeği dokuları kendi renklerini korur.

- Çok sayıda malzemeye sahip çok büyük modeller, malzemelerini yalnızca 768 MiB doku sınırına sığdıkları sürece birleştirir.
- Kalan parçalar oyunun düz dokularını gösterir ve durum satırı kaç parçanın basitleştirilmiş malzeme kullandığını belirtir.

- **Seti Mesh Editor içinde aç** parçaları birlikte düzenler.
- **Görünüm** görünürlüğü belirler.
- **Dahil et** çıktıyı belirler.
- Derleme, değiştirilen ve dahil edilen her dosyayı ayrı bir PAC olarak yazar.
- Topoloji düzenlemeleri ve yapıştırma aynı kaynak dosyası içinde kalır.
- Uyumsuz iskeletler ve boş çıktılar reddedilir.
- Çok büyük bir set açılmadan önce CDMW ayrıntısı azaltılan referansları ve nedenlerini gösterir.
- Daha sonra devam etmek için bir set taslağı kaydedin.

1. Set çıktısı henüz oyunda denenmedi.

- Dokulu önizlemeler boyalar, katman renkleri ve semboller, aşınma, gözler, deri, saç ve bitkiler için oyunun malzeme kurallarını kullanır.
- Öğe Bulucu'dan açılan bir öğe kendi malzeme çeşitlerini kullanır.
- Önceki sürümlerin önbelleğindeki önizlemeler ilk açılışta yeniden hazırlanır.

<a id="mesh_editor-2"></a>

### Parçalar

- **Parçalar** sağ tıklama menüsünde şu panelle aynı denetimleri sunar: [Sahne paneli](#archive_browser)gizli parçalarda da kullanılabilir.
- Seçimi kaldırmak için boş bir yere tıklayın veya kapanacak ya da iptal edilecek bir şey kalmadıysa Esc'ye basın.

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

- "**İthal Malzemeler ve Dokular**" seçiliyken içe aktarılan yüzey, modelin MTL veya glTF dosyasında varsa kendi pürüzlülük ve metalik haritalarını ya da değerlerini, yoksa yerini aldığı oyun parçasının ortalama yüzeyini kullanır; bu yüzden artık ayna gibi parlamaz.
- "Pürüzlülük" ve "Metalik" bu yüzeyden başlar; birini kaydırmak bunun yerine içe aktarmanın tamamı için modelin kendi haritalarının yerini alan tek bir değer belirler.
- Zırhların kullandığı Ver2 ekipman malzemeleriyle ve çoğu yaratığın kullandığı standart malzemelerle çalışır; diğer eşyalarda neden kullanılamadığını görmek için üzerlerine gelin.

- Bir miğferin içi gibi yardımcı parçalar (örnek: `_inside` ) oyun malzemesini korur.
- Eşleme bir yardımcı parça için uyarırsa içe aktarılan parçayı ana parçaya eşleyin veya özgün malzemeleri koruyun.

- “**Değiştirme Modelini İçe Aktar**”; OBJ, DAE, glTF, GLB ve FBX okur.
- FBX, “Yeni Öğe Oluştur” için seçilen Blender ile dönüştürülür; ilk FBX içe aktarımında blender.exe istenir.

İskeletli bir modelde “**Değiştirmeyi Uygula**” öncesinde bir “Ağırlıklar” seçeneği gösterilir:

- **İçe Aktarılan Ağırlıkları Koru** modelin kendi ağırlıklarını kullanır. İskeleti, bu modelin oyun iskeleti olmalıdır: “**Parçalar**” içinde “Rig'i GLB Olarak Dışa Aktar...” seçeneğini seçin, Blender içinde modelinizin ağırlıklarını bu iskelete atayın ve kemikleri taşımayın, döndürmeyin veya yeniden ölçeklendirmeyin.
- **Altı Etkiye İndir** her köşenin ağırlığı en yüksek altı kemiğini korur ve ağırlıklarını yeniden dengeler. Oyundaki bir köşe altı kemiği destekler.
- **Üst Kemiklere Taşı** modelin ağırlıklarını korur, ancak orijinal modelin kullanmadığı bir kemikteki ağırlığı, orijinal modelin kullandığı en yakın üst kemiğe taşır. Bu köşeler daha sonra o üst kemiği sert biçimde izler. İki saç modeli gibi iki oyun parçasından birleştirilmiş bir model için kullanın.
- **Modele Kemik Ekle (Deneysel)** ağırlıkları aynen korur ve modelin kullandığı oyun kemiklerini bu modelin kemik listesine ekler. Kemik eklenmiş bir model henüz oyunda test edilmedi; bu yüzden modu paylaşmadan önce test edin.
- **Orijinalden aktar** modelin ağırlıklarını, en yakın yüzeydeki orijinal model ağırlıklarıyla değiştirir. Her türlü iskeletle veya iskelet olmadan çalışır.

- Kullanılamayan bir seçeneğin üzerine gelerek nedenini, örneğin oyun iskeletinden en uzaktaki kemiği görebilirsiniz.
- Ağırlığı olmayan parçalar her zaman orijinal parçanın ağırlıklarını alır.
- “**Uygula**” sonrasında, “**Son İçe Aktarmanın Ağırlıkları**” yapılan işlemleri listeler.

- Aktarılan ağırlıklar en yakın yüzeyi takip eder; bu nedenle boynuz gibi sert parçalar temas ettikleri kısımlarla birlikte bükülebilir.
- Bunları “**Rig ve Ağırlıklar**” içinde kontrol edin ve orada doğru kemiğe sabitleyin.

- İçe aktarılan modeller çözümlenmiş boyut ve konumlarını korur.
- **Fit to Original** isteğe bağlıdır; **Reset Placement** içe aktarma konumunu geri yükler.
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

- Şurada: **Gölgelendirici deneyleri**bölümündeki kaydırıcılar özgün değerlerden başlar ve sürüklerken değişiklikleri gösterir.
- Bir alanı sıfırlayın, yerleşik ya da kayıtlı bir ön ayar seçin veya şu denetimi kullanın: **Dizin** Malzeme çeşidini bu denetimden seçin.
- Şu işlem **Satırları kopyala** kaynak değerleri verir.
- Karşılaştırmak için şu seçeneği kullanın: **Özgün malzemeyi göster** karşılaştırma yapmanızı sağlar.
- **Değiştir...** DDS kabul eder veya PNG, TGA, JPG ya da BMP'yi DDS'ye dönüştürür.
- Yedek doku yeniden kaydedildiğinde tekrar yüklenir.

- Ağ duvağına veya katmanlı cama geçmek için **Bu gölgelendiricinin kendi parametre kümesiyle yeniden yaz**seçeneğini kullanın.
- Önce Ver2 katmanları birleştirilerek işlenir.
- **Malzemeyi tamamen değiştir (zorla)** diğer ekipman malzemelerini yeniden yazabilir ve seçilen dokuları koruyabilir.
- Boyalar ve katman renkleri kaybolur.
- Bu dönüşümler henüz oyunda denenmedi.

- Gelin duvağında şu ayarları kullanın: **İplik kalınlığı ölçeği**, **Dantel gücü** ve dantelin tekrar, kaydırma ve döndürme ayarları.
- **Oyun ekran boyutu** önizlemede ağın aralığını ayarlar.
- Dantel düzenlemeleri henüz oyunda denenmedi.

1. Seçim rengini dışarıda bırakmak için **Seçim vurgusunu gizle** (Shift+H) ile malzemeyi seçim rengi olmadan değerlendirin.

</details>

<a id="mesh_editor-5"></a>

<details>
<summary><strong>Köşe Parametreleri</strong></summary>

1. **Mesh Verileri** > **Köşe Parametreleri** yolunu açın ve köşeleri, kenarları, yüzleri veya parçaları seçin.
1. **Konum**, **UV Koordinatları**, **Normaller** ve **Skin ağırlıkları** değerlerini inceleyin; desteklenen değişiklikleri girin, ardından toplu işlemi tek bir Geri al adımı olarak kaydetmek için **Uygula** seçeneğini kullanın.

- **At**, bekleyen girdileri temizler.

> **ℹ️ Bilgi**
>
> - Düzenleme; biçime, LOD düzeyine, kaynak eşlemesine ve çıktı desteğine bağlıdır.
> - Desteklenmeyen kanallar salt okunur kalır; reddedilen bir toplu işlem hiçbir köşeyi değiştirmez.
> - UV1 ve köşe renkleri düzenlenemez.
> - Skin ağırlıklarını düzenlemek için “Tam” modunda desteklenen bir PAC LOD0 düzeni ve çözümlenmiş kemik paleti gerekir; “**Değiştirme Modelini İçe Aktar**” ile eklenen parçaların ağırlıklarını “**Rig ve Ağırlıklar**” içinde düzenleyin.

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
- **Bitir** ve **Mod Oluştur**; kopyalanan profili, kataloğu ve ek dosya atamasını dahil eder.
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
<summary><strong>Kumaş kılavuzları, sabitlemeler ve çarpışma şekilleri (deneysel)</strong></summary>

- Bu araçlar oyunun özgün bir PAC'i üzerinde çalışır.

1. **Mesh Verileri** > Kumaş bölümünü açıp **Deneysel özellikler**'i seçin.

> **⚠️ Uyarı**
>
> Bunların hiçbiri oyunda doğrulanmamıştır ve önizleme hareketi oyundaki davranışı kanıtlamaz.

- **Kumaş kılavuzları oluşturun**, dahil edilen kumaş parçaları için seçtiğiniz Kaynak LOD'dan en fazla 1.024 kılavuzlu yeni bir kılavuz mesh oluşturur.
- Kılavuzları tutacak bir şey gerekir.

1. **Y'de veya üzerindeki kılavuzları sabitle** seçeneğini işaretleyin ya da sabitleme boyayın: **Kumaş sabitlemeleri (deneysel)** altında **Sabitleme fırçası**'nı seçin ve kumaşın bağlandığı yerlerin üzerinde sürükleyin.

- **Sabitlemeyi kaldırma fırçası** sabitlemeleri kaldırır, **Seçimi sabitle** ise seçili köşeleri sabitler.
- Ardından Boyanmış sabitlemeleri kullan seçeneğini işaretleyin ve **Kılavuzları oluştur / güncelle**'yi seçin.
- Sabitlenmiş kılavuzlar kemikleri izler, geri kalanı onlardan sarkarak salınır.

> **ℹ️ Bilgi**
>
> Her ayrı parçanın bir sabitlemeye veya yüksekliğin üzerinde bir köşeye ihtiyacı vardır.

- Sabitlemeleri değiştirdikten sonra bunları kullanmak için yeniden **Kılavuzları oluştur / güncelle**'yi seçin; panel bunu size hatırlatır.
- Bir dikiş kaynaklanırken çöken ya da kaydedilemeyecek kadar ince olan bir üçgen kılavuzlara alınmaz; panel her parçada kaç tanesinin atlandığını gösterir ve modelin kendisi değişmez.
- Bu şekilde oluşturulan kılavuzlar oyunda denetlenmemiştir.

- Çarpışma şekilleri, kumaşın çarpıştığı şekilleri listeler.

1. Bir şekil seçip yeni bir boyut veya konum girin, aynı kemiğe bir tane daha eklemek için **Şekli kopyala**'yı seçin ya da **Şekli kaldır**'ı seçin.

- **Tüm boyutları ölçekle**, bütün şekilleri aynı anda yeniden boyutlandırır.

1. **Şekil düzenlemelerini uygula** değişikliği hazırlar ve kumaş önizlemesi bunu kullanır; Geri al/Yinele ve **Kaynak şekilleri geri yükle** özgün hâli geri getirir.

- Bitirin, doğrulayın, ardından düzenlenen dosyayı eklemek için **Mod Oluştur** seçeneğini kullanın.

- Bir modelin kendi şekilleri o modelin PAC'inde saklanır ve yalnızca o modeli değiştirir.
- **Çarpışma kaynakları** altında yüklenen vücut ve baş şekilleri ise o vücuttaki her modelin kullandığı bir dosyada bulunur: **Mod Oluştur** düzenlenen dosyayı moda ekler; bu, modellerin hepsini değiştirir ve aynı dosyayı içeren diğer modlarla çakışır.

> **ℹ️ Bilgi**
>
> Sınırlar: yeni bir şekil yalnızca mevcut bir şeklin kopyası olabilir ve türü değiştirilemez.

- Mesh şekilleri taşınabilir, kopyalanabilir veya kaldırılabilir, ancak yeniden boyutlandırılamaz.
- Her kümede en az bir şekil kalır; baş şekilleri içeren bir vücut veya baş kümesinde de bunlardan en az biri kalır.

> **ℹ️ Bilgi**
>
> Kutu veya mesh şekli içeren bir vücut veya baş kümesi yüklenemez ve CDMW'nin okumadığı bir düzendeki vücut dosyaları reddedilir.

</details>

<a id="mesh_editor-8"></a>

<details>
<summary><strong>Saç Araçları (Deneysel)</strong></summary>

> **⚠️ Uyarı**
>
> Saç Araçları, Kliff, Damiane ve Oongka için deneyseldir.

**Oluştur** boş bir uyarlama kafa derisinde başlar; **Düzenle** mevcut bir saç stilini yükler.

> **⚠️ Uyarı**
>
> Saçlar, eklemeli tablolar, özel simgeler ve hareket oyunda test edilmemiştir ve düzgün çalışmayabilir.

- **Düzenle**, karakterin oyun tablosundaki tüm saç modellerini listeler.
- "not offered by the barber" olarak işaretlenen model oyunda vardır ancak berber tarafından sunulmaz; ondan oluşturulan mod, ödünç alınmış bir simgeyle sunulur.

> **ℹ️ Bilgi**
>
> - Birden fazla ağdan oluşan saç modeli kullanılamaz olarak listelenir, ağı oyunda bulunmayan model ise listeye alınmaz.
> - Tablo okunamazsa kurulum penceresi dosyayı ve soruna yol açan saç modelini belirtir.

Seçenekleri yeniden yükle, arşiv kataloğunu yeniden sorgular.

- **Oluştur** modunda malzeme, doku ve tutam şeritlerini sağlayacak donörü seçmek için Donör materyali ve dokuları seç... seçeneğini, donörün uyarlanmış kafa derisi tabanını sert katman olarak tutmak için ise Donör kafa derisi başlığını koru seçeneğini etkinleştirin.

1. Kurulum altında Kısa kesim, Küt kesim, Uzun veya At kuyruğu başlangıç stili için Başlangıç şekilleri aracını, saç stilini bir GLB, FBX veya OBJ mesh ile değiştirmek için ise Özel saç mesh'i içe aktar... aracını kullanın.

- **Çizim** hem Saç modeli oluştur hem Saç modelini düzenle içinde çalışır; **Serbest El**, **Düz**, **Yay** ve **Daire** sunar.

1. Şekli ve UV şeridini kontrol etmek için **Vuruş yumuşatma**, **Bükme**, **Kafa derisini takip edin**, **Taşıma erişimi**, Hedef bölüm ve Tutam kartı seçeneklerini kullanın; Ctrl çarpışma etkin kalırken geçici olarak kafa derisinden uzağa çizer.

- Görünüm altında **Saç rengini uygula** hem önizlemeyi hem dışa aktarılan DDS dokularını günceller, Seçili tutam kartı ise seçilen üretilmiş tutamların UV şeridini değiştirir.

- Sonra **Mevcut saç bölümlerini hazırlayın**bazı bölümlerde kılavuz olmasa bile hareket oynatılabilir.
- Bu bölümler başı takip eder.
- Salınmaları için köklerini ayarlayın.

Bir PAC malzeme parçası en fazla 65.535 köşe tutar ve Saç Araçları paneli parçanın kaç tanesini kullandığını gösterir.

> **ℹ️ Bilgi**
>
> Yoğun saç sınıra yaklaştıkça tutam başına daha az kart bölümü kullanır, kısa çizilmiş tutamlar daha az kılavuz noktası alır ve sığmayan saç nedeniyle birlikte reddedilir.

- Özel saç mesh'i içe aktar… saç modelini yalnızca içe aktarmayı uyguladığınızda, tek bir Geri al adımında dönüştürür; iptal etmek Saç Araçları'nı olduğu gibi bırakır.
- Dönüştürülen saç, Saç Araçları panelinde Saç rengi ve doku düzenlemeyi korur; **Referans parçaları** ise içe aktarılan saçı başa sığdırırken karakter büstünü gösterir veya gizler.

> **ℹ️ Bilgi**
>
> Çizilen, oluşturulan ve içe aktarılan saç statik saç olarak dışa aktarılır, çünkü CDMW yeni saç için kumaş kılavuzları oluşturmaz.

Donörün özgün saçı, onu Statik olarak boyamadığınız sürece donörün fiziğini korur.

- Düzenlenen DDS'i uygula… bir PNG, JPG, WEBP, BMP veya DDS dosyası kabul eder ve onu özgün dokunun boyutuna, biçimine ve mip sayısına dönüştürür.
- **Saç rengini uygula** dokuyu yeniden renklendirir; oyunda berberin boya renkleri bunun üzerine uygulanır.

- **Mesh Düzenlemeyi Bitir** sonrasında **Mod Oluştur**; Add New Barber Hairstyle (DMM Additive), Replace Existing Hairstyle (DMM Loose **Mod**) ve Add New Barber Hairstyle (Full Tables Archive) seçeneklerini sunar.
- Ayrıca varlık kök adını özelleştirebilir, PNG, JPG, WEBP, BMP veya DDS berber simgesi seçebilir ve Doğrudan DMM mod klasörüne gönder seçeneğini etkinleştirebilirsiniz.

- DMM, Add New Barber Hairstyle (DMM Additive) modunu iki giriş olarak gösterir: saç modeli ve öğe kayıtları; ikisini de DMM 4.4.0 veya daha yenisinde etkinleştirin.
- Aynı karaktere saç modeli ekleyen iki mod aynı berber yuvasını kullanabilir.
- Oyunun bunu nasıl ele aldığı henüz denetlenmedi, bu yüzden **Mod Oluştur** böyle bir mod bulduğunda uyarır.

> **ℹ️ Bilgi**
>
> Add New Barber Hairstyle'ın kopyalayamadığı bir saç modeli, örneğin başka bir DMM modunun eklediği ya da saç fiziği dosyası olmayan bir model, açıldığında Saç Araçları panelinde bildirilir.

Replace Existing Hairstyle onu yine de dışa aktarabilir.

</details>

<a id="mesh_editor-9"></a>

<details>
<summary><strong>Rig ve Ağırlıklar</strong></summary>

1. “Tam” modundaki bir PAC dosyasının veya “**Değiştirme Modelini İçe Aktar**” ile eklenen parçaların skin ağırlıklarını incelemek ve düzeltmek için “Rig > **Rig ve Ağırlıklar**” yolunu açın.

- Modelin iskeleti gerekir; “Arşiv Tarayıcısı” bunu otomatik olarak bağlar.

1. “**Aktif kemik**” alanından kemiği seçin; “**Kemikleri ara**” kemiği adına göre bulur. “**Ağırlık renkleri**”, kemiğin etkisini maviden (%0) altın rengine (%100) kadar gösterir.
1. Köşeleri seçin, ardından “**Ağırlık adımı**” değeriyle “**Ağırlık +**” veya “**Ağırlık -**” kullanın ya da “**Ağırlıkları Normalleştir**” veya “**Orijinalden aktar**” seçeneğini kullanın.
1. Boynuz gibi sert bir parçanın tek bir kemiği takip etmesini sağlamak için parçayı seçin, o kemiği seçin ve ağırlığını “**Ağırlık +**” ile %100 olana kadar artırın.

- Oyundaki bir köşe altı kemiği, kumaşta ise dört kemiği destekler.
- “**Kemiği çerçevele**” ve “**Etki alanını çerçevele**” yalnızca kamerayı hareket ettirir.

> **ℹ️ Bilgi**
>
> “**Rig ve Ağırlıklar**” ile iskelete poz verilemez veya fırçayla boyama yapılamaz.

</details>

<a id="mesh_editor-10"></a>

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

<a id="mesh_editor-11"></a>

### Mesh Düzenlemeyi Bitir

> [!IMPORTANT]
> - **Bitir** işlemi, doğrulanmış bir revizyonu CDMW'ye kabul eder.
> - Mod klasörü yazmaz ve kaplama kurmaz.
> - Arşiv Tarayıcısı'ndan açılan bir mesh için ayrıca CDMW'yi yeniden başlattıktan sonra devam edebileceğiniz bir taslak kaydeder.
> - **Mod Oluştur**, başka bir düzenleme revizyonu değiştirene kadar bu doğrulamayı yeniden kullanabilir.
> - **Serbest Düzenleme** kendi paket dışa aktarma yolunu kullanır.

- **Geçerli düzenlemeye devam et**, orijinal kaynağı referans alarak kabul edilen çalışma oturumunu sürdürür.

1. **Sonraki düzenleme turunu başlat**, kabul edilen oyun verilerini yeni bir başlangıç durumu olarak yeniden oluşturur.

> [!NOTE]
> **Arşiv Tarayıcısı bölümüne ekle**, sonucu şuraya ekler: **Arşivlere Göz At > Eylemler > Düzenlenen sonuçlar...** (geçerli uygulama oturumu için geçerlidir; bu kayıtlar CDMW yeniden başlatıldığında korunmaz).

<a id="mesh_editor-12"></a>

### Aynı anda birden fazla mesh

1. Bir düzenleme bitmeden başka bir mesh açarsanız yeni bir sekme açılır.

- Her sekme kendi düzenlemesini, seçimini, görünümünü ve geçmişini korur.
- **Bitir** ve **At** görünen sekmede çalışır.
- Sekmeyi veya CDMW'yi kapatırken tamamlanmamış her düzenleme için onay istenir.

- En çok dört sekme 3B görünümünü açık tutar.
- Diğer sekmeler seçildiğinde görünümler düzenlemeleriyle birlikte yeniden açılır.
- Bir adım zaman aşımına uğrarsa yalnızca o sekmenin oturumu yeniden açılır.

<a id="mesh_editor-13"></a>

### Dokuları düzenleme

- Tıklayın **Dokular** düğmesi 3B görünümün yanındaki listeyi açar.
- Liste başlangıçta kapalıdır ve seçiminizi hatırlar.
- Doku küçük resimlerini, rollerini, oyun yollarını ve durumlarını görmek için parçayı genişletin.
- Birden fazla dosya açıksa her dosya kendi grubunun başında gösterilir.
- Parçayı seçmeden vurgulamak için parçanın veya dokusunun üzerine gelin.

- Bir dokuya çift tıklayarak şu panelde açın veya orada açık olan dokunun yerine koyun: **Doku Düzenleyici** paneli listenin altındadır.
- Araçlar ve seçenekleri Seçim, Katmanlar, Ayarlamalar ve Geçmişin üzerinde iki sütundadır.
- Doku tuvale sığdırılır.
- Panel, Mesh Düzenleyicinin yazı boyutunu ve Ayarları izler.

- Her iki panel de iki yandan birine sabitlenebilir, ayrı pencereye alınabilir ve yeniden boyutlandırılabilir.
- Konumları hatırlanır.
- Listeyi gizleyince açık düzenleyici Mesh Düzenleyicinin yaklaşık yarısı kadar genişler.
- **Dokular** listeyi önceki genişliğinde geri getirir.
- **Düzenleyiciyi Kapat** düzenlemeleri saklayarak düzenleyici panelini kapatır.

- Fırça darbeleri ve ayarlamalar bırakıldığı anda modelde görünür.
- Buna malzeme katmanları, ayrıntılar ve maskeler de dahildir.
- **Tek dosya değil** birleşik rengin kaynak dosyasını açar veya dosya seçmenizi ister.
- Düzenleyici, canlı gösterilemeyen dokuları işaretler.

- Boyamadan önce dosya adının yanındaki uyarının üzerine gelerek dokuyu paylaşan parçaları görün.
- Durum satırı düzenlemelerin saklanıp saklanmadığını ve CDMW'nin arka planda bulduğu diğer oyun dosyalarını gösterir.
- Arama şu işlevdeki gibi yapılır: **Referansları Bul**.

- Tek bir parçayı boyamak için modelde yüzlerini veya **Parçalar** listesinde parçasını seçin.
- Ardından Doku Düzenleyici panelinde Seçim bölümünü açın ve şunu seçin: **Mesh Seçiminden Seç**.
- Bu yüzlerin kapladığı pikseller seçim olur ve bölümün Moduna göre mevcut seçimle birleştirilir.
- Bu tek bir Geri al adımıdır.

> [!NOTE]
> Açık dokuyu kullanmayan seçili yüzler dışarıda bırakılır ve ayrıntı dokuları reddedilir.

- 0-1 dışındaki UV'ler, model dokuyu tekrarladığı için 0-1 içine sarılır; UV sayfası ise yalnızca 0-1 aralığını gösterir.
- Aynalanmış veya üst üste binen UV'ler başka yüzleri aynı piksellere koyduğunda panel bunu bildirir, çünkü boyama bu yüzleri de değiştirir.
- Doku dikişlerini kapatmak için seçimi bir iki piksel büyütün.

- Mesh ve doku düzenlemeleri aynı geçmişi kullanır.
- **Geri al** ve **Yinele** ve kısayolları her iki düzenleme türünde, Doku Düzenleyici panelinde de çalışır.
- Model hemen güncellenir.
- **Eylem Geçmişi** değişen dokunun adını gösterir.

- **Bitir** doku düzenlemelerini saklayan bir taslak oluşturur.
- CDMW'yi yeniden başlatıp taslağı açınca düzenlemeler modelde yeniden görünür.
- Taslak yoksa durum satırı düzenlemelerin henüz saklanmadığını bildirir ve mesh kapatılmadan önce onay istenir.

- **Mod Oluştur** yalnızca doku düzenlemeleriyle de bir mod derler.
- Her değişen dokuyu özgün biçim, boyut ve mip düzeyleriyle aynı modda kendi oyun yoluna yazar.
- Değişmeyen dokuları atlar.
- Düzenlenen her dokunun satırında şu durumlardan biri görünür: **yazıldı**, **dışarıda bırakıldı** veya **Engellendi**durumu, nedeni ve değişiklikten etkilenen diğer oyun dosyaları görünür.

- Moddaki hiçbir parça kullanmıyorsa doku dışarıda bırakılır.
- Örneğin parçaları silinmişse, **Dahil et** kapalıysa ya da dokuyu yalnızca dışarıda bırakılan uyum gövdesi kullanıyorsa doku yazılmaz.
- Engellenmiş doku derlemeyi durdurur.
- Mesh Düzenleyicideki doku düzenlemeleri henüz oyunda denenmedi.

<a id="mesh_editor-14"></a>

### Malzeme renkleri

Zırhların çoğu rengini temel renk dokusundan değil, malzeme dosyasındaki ve renk maskesinin uyguladığı tonlardan alır.

> [!NOTE]
> Doku boyamak bu parçaları değiştirmez; Malzeme renkleri değiştirir.

- Tek bir malzemeyi paylaşan parçaları seçin, ardından Denetleyici içinde **Malzeme renkleri** bölümünü genişletin.
- Şunun gibi bir satır için yeni bir renk seçin: **Ton (kırmızı maske)**, ardından **Renkleri uygula**seçeneğini seçin. Malzemeyi kullanan her parça onunla birlikte değişir.
- Her renk gücünü (alfa) korur. Yalnızca malzemede zaten bulunan renkler listelenir; hiçbiri eklenmez.
- **Orijinal renkleri geri yükle**, **Orijinal** veya **Geri al** kaynak renkleri geri getirir. **Mod Oluştur** renkleri modun malzeme dosyasına yazar.

> [!NOTE]
> İçe aktarılan malzemeler ve **Gölgelendirici deneyleri** tarafından kendi satırlarıyla yeniden yazılan malzemeler bu renkleri kullanamaz.

Önizleme oyunun renk maskesine yalnızca yaklaşır; yeni renkler oyunda denetlenmemiştir.

<a id="mesh_editor-15"></a>

### Kayıtlı taslaklar ve oluşturulan modlar

- Arşiv Tarayıcısı'ndan açılan bir mesh, «**Mesh Düzenlemeyi Bitir**» seçeneğini her seçtiğinizde bir taslak kaydeder; böylece CDMW'yi kapatıp daha sonra devam edebilirsiniz.
- Düzenleyicide hâlâ açık olan değişiklikler, siz onları bitirene veya atana kadar taslağın yanında saklanır; CDMW daha önce kapanırsa, düzenleyici taslağı bir sonraki açışınızda bu değişikliklerden devam eder.
- **Mod Oluştur** da düzenleme durumunu modla birlikte saklar.

Beklenmedik bir kapanmadan sonraki ilk açılışta CDMW, düzenleme sırasında kaydedilen taslakları listeler ve şu sayfayı açmayı önerir: **Taslaklar ve Modlar** doğrudan bu taslaklarda açılır.

- Araç listesinden **Taslaklar ve Modlar** aracını açın. Mesh Düzenleyici içindeki veya Arşiv Tarayıcısı içinde bir mesh'in sağ tık menüsündeki «**Önceki Çalışmaya Devam Et...**» seçeneği de onu açar.
- Her satır; ne zaman kaydedildiğini, adını, oyun dosyasını, taslak mı yoksa oluşturulan bir mod mu olduğunu, düzenleme turunu ve mevcut oyun dosyalarıyla eşleşip eşleşmediğini gösterir.
- Birden fazla oyun dosyasını değiştiren bir derleme, Oyun dosyası sütununda ilk dosyayı ve diğerlerinin sayısını gösterir; araç ipucu ve Ayrıntılar her dosyayı listeler. Sütun her dosya adını tam gösterir ve önündeki klasörleri kısaltır.
- Bir satır seçip «**Düzenlemeye Devam Et**» seçeneğini seçin. CDMW oyun dosyasını Arşiv Tarayıcısı'nda seçer, ardından kaldırılan parçaları, «Biçimlendirme ve uyarlama» ayarlarını ve uyarlanmış şekli geri yükler.
- Açık taslağı adlandırmak ve projesini seçmek için Mesh Düzenleyici içinde «**Taslağı Adlandır...**» seçeneğini seçin. **Taslaklar ve Modlar** içinde adı, projeyi veya notlarınızı «Ayrıntılar» altında değiştirin, ardından «**Değişiklikleri Kaydet**» seçeneğini seçin.
- İlgili çalışmaları gruplamak için «**Yeni Proje...**» seçeneğini, ardından seçili taslakları ve modları projeye koymak için «**Projeye Taşı...**» seçeneğini seçin. Bir proje silindiğinde taslakları ve modları korunur.
- Orijinali değiştirmeden bir taslağı kopyalayıp bir varyasyon denemek için «**Çoğalt...**» seçeneğini seçin.
- Bir taslağı silmek için «**Sil...**» seçeneğini seçin. Oluşturulan bir modda «**Listeden Kaldır...**» mod klasörünü korur; dosyalarını kendiniz silmek için «**Klasörü Aç**» seçeneğini kullanın.
- Önceki bir sürümle veya başka biri tarafından oluşturulan bir mod için «**Mod Klasörü Ekle...**» seçeneğini seçin. «**Düzenlemeye Devam Et**», modun bitmiş mesh'ini oyunun kendi malzemeleri, iskeleti ve dokularıyla yeni bir düzenleme turu olarak açar.
- **Mod Klasörü Ekle...** yalnızca pac_xml malzeme dosyaları olan modları da açar. Büyük bir çıkarılmış klasörde model seçicinin ad ve gölgelendirici filtrelerini kullanın.
- Farklı oyun dosyalarını değiştiren iki veya daha fazla oluşturulan mod seçin (örneğin bir zırhın iki parçası) ve bunları yeni bir moda yazmak için Tek Modda Birleştir... seçeneğini seçin. CDMW önce yeni modun içereceği her dosyayı ve modun gevşek dosyalı bir mod mu yoksa bir DMM arşiv grubu mu olacağını gösterir; iki derleme aynı oyun dosyasını değiştiriyorsa dosyayı ve iki derlemeyi adlandırır ve hiçbir şey yazmaz. Bir başlık ve oyun klasörünün dışında yeni veya boş bir klasör belirtin, ardından Birleştir'i seçin. Seçilen modlar olduğu gibi kalır ve yeni mod listede onların yanında görünür. İptal her aşamada durur ve geride klasör bırakmaz.
- Yeni Öğe Oluştur, yazdığı her .cdmw öğe paketini yazıldığı ayarlarla birlikte listeler. Paketi Yeni Öğe Oluştur'da açmak için paketi seçin ve **Düzenlemeye Devam Et** seçeneğini seçin.
- Önceki bir sürümle veya başka biri tarafından yazılmış bir .cdmw için Öğe Paketi Ekle... seçeneğini seçin. Ardından **Düzenlemeye Devam Et**, ayarlarını paketten yeniden oluşturur. Prefab veya doku paketleri gibi başka araçlarla yapılmış paketler listelenir ancak devam ettirilemez.
- Bir öğe paketi için **Listeden Kaldır...** .cdmw dosyasını korur ve yalnızca kayıtlı ayarlarını kaldırır.

Birleştirilen modlar henüz oyunda denenmedi.

- Zaten taslakları olan bir oyun dosyasını açtığınızda CDMW, hiçbir şey yüklemeden önce size sorar.

1. En yeni taslak için «Devam et», oyun dosyasını düzenlemek için «Sıfırdan başla» veya başka bir taslak seçmek için «**Taslak Seç...**» seçeneğini seçin.

- Taslaklarınız her durumda korunur.

- Çalışma kaydedildikten sonra oyun dosyayı değiştirdiyse CDMW, önceki dosyanın kayıtlı kopyasından devam etmeden önce sorar.
- Kurtarılan eski bir kayıt en yeni düzenlemeyi içermeyebilir.

- Bir taslak, CDMW kapandıktan sonra Geri Al geçmişini korur; taslak başına en fazla 64 adım ve 256 MiB.
- Çökme için saklanan bitmemiş düzenlemeler 256 MiB'a en fazla yarısı kadar dahildir ve en yeni üç adımı asla dışarı itmez.
- Taslakların paylaştığı doku ve malzeme dosyaları dahil değildir.
- Geri Al bitirdiğiniz düzenlemeler boyunca geri gider, Yinele yeniden ileri gider.
- Bitirilmemiş düzenlemeler düzenleyicide tek bir adım olarak geri gelir: Kurtarılan düzenlemeler.
- Diskten açılan bir mesh'in taslağı yoktur ve geçmişini yalnızca açık olduğu sürece korur.

<a id="mesh_editor-16"></a>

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
- Bu konunun sonundaki Blender ile gidiş dönüş bölümü, Blender adımlarını ve dışa aktarma ayarlarını listeler.

<a id="mesh_editor-17"></a>

### PAC'ı Farklı Dışa Aktar…

- **Mesh Düzenlemeyi Bitir**'den sonra yalnızca PAC dosyasını yeni bir ad veya yolla kaydetmek için PAC'ı Farklı Dışa Aktar… seçeneğini kullanın.
- Tam hedef yol hatırlanır; mevcut dışa aktarımlar üzerine yazılır.
- Mod klasörü veya rapor oluşturulmaz.

Düzenleme eşlik eden dosyalar veya birden çok mesh gerektiriyorsa **Mod Oluştur**'u kullanın.

> [!NOTE]
> - Özgün kaynak dosyanın üzerine yazılamaz.
> - PAC'ı yeniden adlandırmak diğer oyun dosyalarındaki başvuruları değiştirmez.

<a id="mesh_editor-18"></a>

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

> [!WARNING]
> **Mod Oluştur** penceresindeki **Alttaki katmanları koru (deneysel)**, düzenlenen bir giysinin işaretlediğiniz giysi katmanlarını kesmesini engeller; örneğin kısaltılmış bir paltonun altındaki pantolon için Lowerbody.

- Parçaların tümden gizlenmesi değişmez.
- Mod partshrinkdesc.xml dosyasını içerir, bu yüzden aynı dosyayı içeren diğer modlarla çakışır.

> [!NOTE]
> Oyunda test edin; önizleme bunu göstermez.

Giysi seçilen katmanlardan hiçbirini kesmiyorsa derleme özel kesme kurallarını dışarıda bırakır ve giysinin gerçekten kestiği katmanları listeler.

1. Dışa aktarmayı doğrulamak için gerçekten tamamlanan çıktıyı bağımlılıklarıyla yeniden açıp bilinen bir düzenlemeyi karşılaştırın.

> [!NOTE]
> Özgün arşiv kaydını açmak veya canlı düzenleyiciyi sürdürmek dışa aktarılan baytları geri okumaz.

- Önizleme görünümü ve paket doğrulaması oyun içi testlerden ayrı kalır.

- PAC'ı Farklı Dışa Aktar… yalnızca tamamlanan PAC dosyasını seçilen yola yazar.
- DMM arşiv grubu, ağı DMM'nin yola göre sunduğu bir paket klasörüne arşiv grubu olarak yazar; oyuna hiçbir şey yüklenmez. Saç modelleri her zaman bu şekilde, berber seçenekleriyle birlikte oluşturulur.

1. Dokuları düzenlemek için Dokular'ı kullanın; Saç Görünümü'nde ayrıca özel bir DDS düzenleme aktarımı bulunur.
1. Yeni bir ekipman kimliği için Yeni Öğe Oluştur'u, ekipman yerleşimi için Yerleşim & Animasyonlar'ı kullanın.

Mesh Düzenleyici seçilen arayüz dilini izler.

> [!NOTE]
> Araçların kullanılabilirliği yine kaynak biçimine, seçilen LOD'a ve çıktı yoluna bağlıdır.

<a id="mesh_editor-19"></a>

### Klavye kısayolları

- Düzenleyicinin tuşları alması için önce görünüm alanına tıklayın.
- Bir metin alanına yazarken kısayollar bekler ve düğmesi kullanılamayan yerde tuş hiçbir şey yapmaz.

- Araçlar: Q Seç, G **Taşı**, R **Döndür**, S **Ölçek**, Shift+G Tut, Shift+S Yumuşat, I Şişir, P Sıkıştır, Shift+W **Bükme**.
- Seçim: 1, 2 ve 3 Tepe noktası, Kenar ve Yüz seçer. B Dikdörtgen, C **Fırça** seçer. A tümünü seçer, Alt+A seçimi temizler, Ctrl+I seçimi tersine çevirir ve L bağlantılı öğeleri seçer. Ctrl ile sayısal tuş takımındaki artı veya eksi seçimi büyütür ya da küçültür. Shift+Z Görünür ile **Röntgen** arasında geçiş yapar.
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

<a id="mesh_editor-20"></a>

### Blender ile gidiş dönüş

Bu adımlar, Blender'da taşıdığınız, şekillendirdiğiniz veya yeniden biçimlendirdiğiniz bir oyun mesh'ini, her parça aynı köşeleri koruduğu sürece aynı oyun dosyasına geri getirir.

1. Oyun dosyasını Mesh Düzenleyici'de açın. **Çıktı**'yı açın, Dışa aktar… ve ardından GLB (.glb) seçin. Dosyayı yeni ve boş bir klasöre kaydedin.
1. Dışa aktarılan GLB'yi ve .meta.json yardımcı dosyasını o klasörde birlikte tutun ve adlarını değiştirmeyin.
1. Blender'da File > Import > glTF 2.0 seçin ve GLB'yi açın.
1. Mesh'in köşelerini taşıyarak, döndürerek, ölçekleyerek veya şekillendirerek biçimini değiştirin. Köşe eklemeyin veya silmeyin; Subdivision, Decimate, Remesh ya da topolojiyi değiştiren başka değiştiricileri uygulamayın.
1. Model mesh'lerini ve iskeleti seçin. Yalnızca kemikleri gösteren şekilleri dışarıda bırakın.
1. File > Export > glTF 2.0 seçin. Limit to altında Selected Objects'i işaretleyin. Data > Mesh altında Attributes'u işaretleyin ve Use Vertex Color'ı Active yapın. Include All Bone Influences'ı işaretleyin ve +Y Up'ı açık bırakın.
1. Dışa aktarılan GLB'nin üzerine, aynı adla ve aynı klasöre kaydedin.
1. CDMW'de **Çıktı**'yı açın, **Paketi CDMW'te açın...** seçeneğini seçin ve klasörü gösterin. Sonucu kontrol edin, ardından **Mesh Düzenlemeyi Bitir** ve **Mod Oluştur**'u seçin.

> [!NOTE]
> CDMW dosyayı reddederse mesaj, köşeleri artık eşleşmeyen parçayı belirtir.

- Blender'daki topoloji değişikliğini geri alın veya yeniden dışa aktarıp düzenlemeyi tekrarlayın.
- Mesh'i dışa aktardığınız biçimde geri getirin: GLB'yi GLB olarak, FBX'i FBX olarak.
- FBX için CDMW_VERTEX_ID UV katmanını koruyun.
- Blender düz alanlarda ortak köşeleri ayırabilir; GLB geri geldiğinde CDMW bunları yeniden birleştirir.

Geometri eklemek veya çıkarmak ya da farklı bir model kullanmak için bunun yerine Değiştirme Modelini İçe Aktar… kullanın; aşağıdaki ikinci örnekte olduğu gibi.

<a id="mesh_editor-21"></a>

### Uygulamalı örnekler

**Bir kıyafetten pelerini çıkarma**

1. Arşiv Tarayıcısı'nda kıyafetin PAC dosyasını bulun ve **Mesh Düzenleyici'de aç**'ı seçin.
1. **Parçalar**'ı açın ve hangi parçanın pelerin olduğunu görmek için **Parça renkleri**'ni açın.
1. O parça için **Mod** veya **Dahil et** işaretini kaldırın. **Görünüm** ile gizlemek onu yalnızca görüntü alanında gizler.
1. **Çıktı Önizlemesi**'ni kontrol edin. Pelerin artık görünmemelidir.
1. **Mesh Düzenlemeyi Bitir**'i, ardından **Mod Oluştur**'u seçin.
1. DMM'de modu etkinleştirip bağlayın, ardından kıyafeti oyunda kontrol edin.

> [!NOTE]
> Parçanın işaretini kaldıramıyorsanız nedenini görmek için imleci üzerine getirin; CDMW'nin eşleyemediği daha düşük bir LOD, parçanın dışarıda bırakılmasını engeller.

**Oyun mesh'inin yerine kendi modelinizi koyma**

1. Değiştirmek istediğiniz oyun dosyasını Mesh Düzenleyici'de açın.
1. Vücutla birlikte bükülen bir model için **Parçalar**'ı açın ve Rig'i GLB Olarak Dışa Aktar…'ı seçin. Blender'da bu GLB'yi içe aktarın, modelinizi ona oturtun ve modelinizin ağırlıklarını onun iskeletine atayın. Kemikleri taşımayın, döndürmeyin veya ölçeklemeyin.
1. Modelinizi Blender'dan iskeletiyle birlikte GLB olarak dışa aktarın.
1. Mesh Düzenleyici'de Değiştirme Modelini İçe Aktar…'ı seçin ve dosyanızı seçin. İçe aktarılan her parçayı bir oyun parçasıyla eşleyin.
1. Oyunun görünümü için **Orijinal Malzemeleri Koru**'yu, kendi malzemeleriniz için **İthal Malzemeler ve Dokular**'ı seçin. Kendi malzemelerinizde yüzey ayna gibi parlıyorsa Pürüzlülük'ü artırın.
1. Ağırlıklar altında, modelinizin ağırlıklarını dışa aktarılan rig'e atadıysanız **İçe Aktarılan Ağırlıkları Koru**'yu seçin. Aksi halde **Orijinalden aktar**'ı seçin.
1. **Değiştirmeyi Uygula**'yı seçin. Sert parçaları **Rig ve Ağırlıklar**'da, ardından **Çıktı Önizlemesi**'ni kontrol edin.
1. **Mesh Düzenlemeyi Bitir**'i, ardından **Mod Oluştur**'u seçin ve modu oyunda test edin.

İçe aktarma, dışa aktarıldığı boyutu ve konumu korur; **Orijinale Sığdır** onu oyun mesh'inin üzerine taşır, **Yerleştirmeyi Sıfırla** bunu geri alır.

#### Referanslar

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/README.md)
- [SHADER_CONTROLS.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/SHADER_CONTROLS.md)

[↑ İçerik](#contents)

---

<a id="guide-placement-and-animations"></a>

## Yerleştirme ve Animasyonlar

<a id="placement_studio"></a>

- **Yerleştirme ve Animasyonlar** bir karakterin silahı nerede taşıdığını ve ona hangi animasyonların eşlik ettiğini değiştirir, ardından sonucu DMM için bir mod olarak kaydeder.

1. Şunları seçin: **Karakter**, **Silah** ve **Yuva** (üst kısımda).

- Ortada 3B görünüm, sağda sekmeler bulunur: **Taşıma**, **Animasyonlar**, **Düzenle**, **Zırh**, **Modunuz** ve **Gelişmiş**.
- Sekmelerin yanındaki **?** düğmesi bu sayfayı açar.

**Silahı gövdede başka bir yere taşıyın**

1. Açın **Taşıma**. **Nerede asılı** silahın nerede asılı durduğunu ve hangi elin tuttuğunu gösterir. Dişi Kliff'in başka bir modla eklenen misket tüfeği noktası gibi eksik noktaları açıklar. CDMW yalnızca oyunun dosyalarındaki noktaları taşıyabilir.
1. Şu listeden bir nokta seçin: **Taşınacak yer**. Alt bilgi, taşımanın ne yapacağını söyler; değiştireceği her satırı ve dosyayı görmek için üzerine gelin.
1. Şu seçeneği işaretli bırakın: **Diğer tarafa aynala** (silahı sol elinde tutan bir gövde için, ör. Damiane veya kadın Kliff). Ardından yeni bir bağlantı noktası silahı yansıtılmış noktaya asar.
1. Şu düğmeye basın: **Yerleştir**. Silah ve kılıfı birlikte taşınır; o noktada asılı başka hiçbir şey onlarla birlikte taşınmaz.
1. İsteğe bağlı: şu bölümü açın: **Uyumu denetle** ve şu düğmeye basın: **İç içe geçmeyi denetle**, ya da zırhı **Zırh** sekmesinde deneyin.

**Silah ve kılıf satırları…** bu gövdenin tanımlayıcısında silahın ve kılıfının nerede asılı duracağını belirleyen satırları listeler.

**Konum veya açıya ince ayar yapın**

- Şu ayarda: **Taşıma > İnce ayar**, ardından **Ayarla** bölümünde öğenin kendi noktası ile gövde noktası arasında seçim yapın. Paylaşılan bir gövde noktası notta belirtilen tüm öğeleri taşır. Bu değişiklik kaydedilebilir.
- **Diğer omza** sağ veya sol eşi bulunmayan bir sırt noktasını gövdenin her dosyasında karşı tarafa yansıtır. Kalça noktaları için şu işlevi kullanın: **Diğer tarafa aynala** seçeneğinin yeri: **Nerede asılı**.
- **Şunun gibi as…** başka bir öğenin noktasını seçili öğenin dosyasına kopyalar. Örneğin aynı türdeki kalkanların tümü gibi dosyayı paylaşan bütün modeller birlikte değişir.
- **Sırtta** paylaşılan gövde noktasında yalnızca bir tür öğeyi hareket ettirir. Bir yön veya dönüş seçip − ya da + ile adım adım ayarlayın. **Aynı asılan dosyalarla birlikte** iki kın gibi diğer ilgili dosyaları da birlikte taşır. Bir kez geri almak hepsini eski durumuna getirir.
- Şu alanlara değer yazın: **Konum** veya **Açı**; ayrıca **Kaydır** ve **Dön** oklarını adımlarıyla kullanın ya da görünümün üstünde şunlardan birini seçin: **Taşı**, **Döndür** veya **Eğme** ve öğeyi sürükleyin.
- Öğeyi taşımadan görünümü döndürmek için sürüklerken Alt tuşunu basılı tutun veya sağ fare düğmesiyle sürükleyin.
- Görünümü şu iki durum arasında değiştirin: **Elde** ve **Kaldır** (görünümün üstünde). Görünümün altındaki **Göster** menüsü iskeleti, etiketleri, kullanılmayan noktaları, meshleri ve katı gövdeyi açar veya kapatır.

> [!NOTE]
> Aynı dosyada birkaç yuvanın paylaştığı bir öğe noktasında elle yapılan düzenleme kaydedilemez.

1. Yalnızca bir yuvayı değiştirmek için **Yerleştir** seçeneğini kullanın.

- Yeni taşıma ayarları henüz oyunda denenmedi.

**Silaha yeni noktaya ulaşan çekme hareketleri verin**

1. Açın **Animasyonlar** ve şu seçeneği kullanın: **Çekme hareketlerini değiştir**.
1. Şu düğmeye basın: **Uygun çekme hareketlerini bul** (hangi çekme hareketlerinin hangi noktaya ulaştığını gösterir) ya da **Başka silahın animasyonlarını kullan…** (başka bir silahın çekme ve kaldırma hareketlerini alır). Herhangi bir şey değişmeden önce değişecek her dosyayı görür ve sonucu izleyebilirsiniz.

**Elin silahı aldığı anı düzeltin**

1. Açın **Animasyonlar > Zamanlama** ve şu düğmeye basın: **Ölç**. Elin silaha ulaştığı anı bulmak için her çekme ve kaldırma hareketi oynatılır.
1. Liste varsayılan olarak **Hizalanmalı** filtresiyle açılır; şunu seçin: **Hepsi** (tüm satırlar görünür). Görünümün altında aralığını görmek için bir satır seçin.
1. Şu düğmeye basın: **Tümünü temasa hizala** (kesin olan her el değişimini hizalar) ya da satırları seçip şu düğmeye basın: **Seçilenleri hizala**. Elin silaha ancak neredeyse ulaştığı el değişimleri yalnızca onları seçtiğinizde hizalanır.

- **Göz at** oyundaki herhangi bir animasyonu bulur ve oynatır.
- Arama satırına yazın, rig ve türe göre daraltın ve şu düğmeye basın: **Oynat**.

**Bir animasyonu değiştirin veya yenisini oluşturun**

1. Bir animasyon oynatın, şu sekmeyi açın: **Düzenle** ve şu seçeneği kullanın: **Oynatılan animasyon**. **Bu poz** ise bunun yerine ekrandaki pozdan yeni bir animasyon başlatır.
1. Şu ayarda: **Kemiğe poz ver**, bir kemik seçin veya görünümde eklemine tıklayın, oynatma kafasını görünümün altındaki zaman çizelgesinde taşıyın ve kemiği döndürün veya taşıyın. Her değişiklik orada bir anahtar kare oluşturur; anahtar kareler arasında kemik birinden diğerine yumuşakça geçer. Bir anahtar kareyi taşımak için sürükleyin, kaldırmak için sağ tıklayın.
1. Şu ayarda: **El veya ayakla uzanma**, bir eli veya ayağı taşıyın; kol veya bacak onu oraya ulaştırmak için bükülür. **Burada sabitle** onu yerinde tutar (ör. yerdeki bir ayak); şu noktaya kadar: **Burada bırak**.
1. Şu ayarda: **Zamanlama ve aynalama**, hızı, kullanılan bölümü, sondaki bekleme süresini ve kat edilen mesafeyi değiştirin, tersten oynatın veya sol ve sağı aynalayın.
1. Şu ayarda: **Vücut parçalarını ödünç al**, kollar gibi bir parçayı şu sekmede seçili animasyondan alın: **Animasyonlar**. **Başka bir animasyon ekle** o animasyonu bundan hemen sonra oynatır ve geçiş süresince ikisini harmanlar.
1. Blender'da canlandırmak için şu seçeneği kullanın: **Dışa aktar…**, eklemleri Blender'da canlandırın, animasyonla birlikte glTF 2.0 olarak dışa aktarın ve şu seçeneği kullanın: **İçe aktar…**. **Kemikler** adlarına göre eşleştirilir.
1. Kontrol edin **Yerini aldığı**, bu alan değiştirilen oyun animasyonunu gösterir; ardından şu seçeneği kullanın: **Modunuz bölümüne ekle**. Uzak mesafe (LOD) kopyaları düzenlenmez.

**Modu kaydet**

1. Açın **Modunuz**. Her değişiklik sade bir dille listelenir; dışarıda bırakmak istediklerinizin işaretini kaldırın veya birini seçip şu düğmeye basın: **Kaldır**.
1. Moda bir ad verin, şunlardan birini seçin: **DMM'nin mod klasörü** veya **Seçeceğim bir klasör**, ardından şu düğmeye basın: **DMM modu olarak kaydet**.
1. DMM'de modu işaretleyip Mount düğmesine basın. Modun README.txt dosyası oyunda nelerin denetleneceğini listeler.

Öğenin kendi bağlantı noktalarındaki değişiklikler genellikle `.sockets.xml.patch`biçiminde kaydedilir.

> [!NOTE]
> Yeni bir nokta, dosyanın tamamını gerektirebilir.

Dosyanın tamamını içeren başka bir mod, yamanızı geçersiz kılabilir.

> [!WARNING]
> **Gelişmiş** sekmesinde bir sayfa açılır listesi bulunur: her birinin neyi etkilediğini gösteren tam bağlantı noktası listesi, yeni bağlantı noktaları, Sürülen kemikler (deneysel: oyun bu dosyaları okumayabilir), Rig davranışı, aksiyon grafiği yeniden hedefleme ve tam dosya değişiklikleri.

**Geri al** ve **Yinele** şu sayfalardaki düzenlemelerde de çalışır: **Kısıtlamalar** ve **İskelet Davranışı**animasyon düzenleyicide de kullanılabilir.

> [!WARNING]
> - **Deneysel:** düzenlenmiş ve yeni animasyonlar, Uzanma, Sabitle, birleştirmeler ve yeniden zamanlama ile **Modunuz** üzerinden kaydedilen modlar henüz oyunda test edilmedi.
> - Güvenmeden önce sonucu oyunda kontrol edin.

Araç her açıldığında oyun dosyalarının kopyalarını kurulu oyunla karşılaştırır ve bir güncellemeden sonra onları yeniler.

> [!NOTE]
> - Güncellemeden önce yapılan değişiklikler kaydedilemez.
> - Bu araçtaki önizlemeler ve denetimler oyun içi davranışı kanıtlamaz; modu oyunda test edin.

[↑ İçerik](#contents)

---

<a id="guide-speed-and-prefabs"></a>

## Hız ve Prefab'lar

<a id="speed_prefabs"></a>

- **Hız ve Prefab'lar** (Oluşturma) öğelerin ne kadar hızlı oynatılacağını ayarlar.
- Üç sayfası vardır: **Animasyon hızı**, **Prefab'lar** ve **Oyun tabloları**.

> [!WARNING]
> Buradaki her şey deneyseldir ve oyun dosyaları yalnızca okunur.

**Animasyon hızı**

1. Bir karakter ve bir set seçin. Set, İki elli kılıç veya Temel (bacaklar) gibi tek bir eylem grafiğidir. İlk açılışta oyunun eylem grafikleri okunur, bu birkaç saniye sürer.
1. 0.1x ile 5x arasında bir çarpan ayarlayın: tüm set için, bir hareket türü için (saldırılar, zıplamalar, savunma ve savuşturma, kaçınmalar, silah çekme ve kılıfa koyma, hareket, bekleme), Moves named için veya tek bir hareket için. 2x iki kat hızlı oynatır. Moves named, finish, takedown gibi klip adı parçalarını alır ve çarpanını klip adı bunlardan birini içeren her harekete verir. Bir hareketin kendi çarpanı Moves named'den, o da türünün çarpanından önce gelir; tüm setin çarpanı ayrıca grafiğin hızını ölçekler.
1. Bağlı grafikleri de değiştir seçeneğini işaretli bırakın: bir hareket başka bir grafikten oynatılabilir, bu yüzden tek bir grafikteki değişiklik oyunda hiçbir şey göstermeyebilir.
1. İncelemeyi kontrol edin, **DMM Modunu Dışa Aktar...** düğmesine tıklayın, moda bir ad verin ve **DMM'ye gönder**'e tıklayın; ardından DMM'de etkinleştirip Mount'a tıklayın. Aynı mod adıyla dışa aktarılan setler tek bir modda toplanır; yeniden 1x yapılan bir set moddan çıkar.

> [!NOTE]
> **Kullanılmayanları göster** — hareket kategorilerinin üzerinde yer alır ve seçili setin kullanmadığı kategorileri gösterir.

- Bir karakterin tamamını tek seferde değiştirmek için **Listelenen tüm setler** seçeneğini Şuna uygula'nın yanında seçin.
- Çarpanlar o zaman listenin gösterdiği her sete gider (daraltmak için Set ara'ya yazın) ve Dışa Aktar hepsini denetler, kaç setin değiştiğini ve hangilerinin dışarıda kaldığını söyler ve tek bir mod yazar.
- Tüm set çarpanı aynı anda tek bir sette çalışır.

- **Şuradan başla…** bir başlangıç noktası doldurur, örneğin Faster attacks (1.25x) veya Slow-motion finishers (0.5x); sayılar oyunda ayarlanacak bir ilk tahmindir.
- **Sizin yaptığınız bir hız modu…** CDMW'nin yazdığı bir hız modunun klasörünü açar: setleri kalın gösterilir ve modun taşıdığı çarpanlarla açılır, sonraki dışa aktarma da o modu günceller.

- **Prefab'lar**: bir kategori seçip Ara'ya tıklayarak hız değerleri taşıyan prefabları (sahne kameraları, dönen ve rüzgârla sürüklenen nesneler, bulut kayması) listeleyin.
- İlk arama her prefabı okur ve ilerlemesini gösterir; sonraki aramalar hızlıdır.

> [!NOTE]
> Bir prefab seçtiğinizde Prefab Denetçisi, Hız değerleri işaretli olarak listenin yanında açılır.

- Satırları seçin, Çarpanla ölçekle...'ye, ardından **Değişiklikleri kaydet...**'e tıklayın ve prefabın nasıl kaydedileceğini seçin.

1. Hız değerleri sütunu her prefabın kaç değer taşıdığını ve hangilerini taşıdığını gösterir; hiç değeri olmayan veya yalnızca kısmen okunan prefablar gri gösterilir ve ölçeklenemez.

- Birçoğunu birden değiştirmek için Listelenen prefabları şununla ölçekle'nin yanına bir çarpan yazın ve Listelenen Prefabları Ölçekle…'ye tıklayın: CDMW kaç değerin değiştiğini ve hangi prefabların dışarıda kaldığını söyler, ardından Modlar sayfasında eklenecek tek bir öğe paketi (en çok 128 prefab) kaydeder.

- **Oyun tabloları**: Yapay zekâ hareket hızları veya İtilen nesneler'i seçin.
- Tablo yerinde yüklenir; bir satır ve bir değer seçin, yeni değeri yazıp **Değeri ayarla**'ya tıklayın, ardından moda bir ad verip **DMM Modu Yaz…**'a tıklayın.
- Birçok satırı birden değiştirmek için adlarının bir bölümünü aramaya yazın, Çarp'ın yanındaki hızı seçin, bir çarpan yazın ve Eşleşen satırları ekle'ye tıklayın; her satırın oyundaki değeri çarpılır ve değişiklikler Bu moddaki değişiklikler'e eklenir.

> [!WARNING]
> - **Deneysel:** grafik hız pencereleri ve grafik hızı, Crimson Live **Edit** ile değiştirildiğinde oyunda çalıştı.
> - Prefab ve oyun tablosu hız değişiklikleri oyunda test edilmedi; prefab efekt (yayıcı) hızları ise CDMW bu prefabları o kadar derin okuyamadığı için henüz düzenlenemiyor.
> - Hızları çalışan oyunda mod olmadan denemek için Crimson Live **Edit** kullanın.
> - Yapay zekâ uygulamaları bunların hepsine deneysel hız araçlarıyla ulaşır.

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

1. Arşivlere Göz At ve doku değiştirme önizlemesi desteklenen DDS dokularını GPU’da gösterir.
1. RGB, R, G, B veya A, bir mip düzeyi ve isteğe bağlı normal Z yeniden oluşturmayı seçin; **Sığdır**, %100, yakınlaştırma ve kaydırmayı kullanın.

- İşaretli kanallar -1’de siyahtan +1’de beyaza eşlenir.

> [!NOTE]
> Desteklenmeyen girdiler görüntü önizlemesi kullanır.

- Düzenleme tuvali değişmez.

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
1. Açın **Önizleme Politikası** ve çalıştırmadan önce son eylem sütununu onaylayın.

<a id="texture_editor"></a>

### Dokular: Düzenle

**Dokular > Düzenle** katmanlar, maskeler, seçimler, kanal kilitleri, fırçalar, klonlama/iyileştirme, bulaştırma, keskinleştirme ve yumuşatma sunar.

- **Opaklık** fırça izlerinin üst üste geldiği yerlerde bile tek bir darbenin kaplama miktarını sınırlar.
- **Akış** her fırça izinin eklediği miktarı belirler.
- Kaleme daha hafif basmak daha soluk bir darbe oluşturur.

Bağımsız Doku Düzenleyici ve Mesh Düzenleyicideki doku düzenleyicisi birlikte açıkken klavye kısayolları ve **Eylemler** kullandığınız düzenleyicide çalışır.

- Renk değiştirme veya çözünürlük artırmaya geçmek aynı oturumları, geçmişi, özgün DDS dosyalarını ve hedef bağlantılarını korur.

1. Şunu kullanın: **İncele ve dışa aktar** ile DDS, PNG, proje veya değiştirme paketi çıktısı alın.

- Simge Oluşturucu’ya aktarma kullanılabilir kalır.
- Teknik harita kısıtlamaları geçerliliğini korur.

<a id="replace_assistant"></a>

### Dokular: Değiştir

1. Açın **Dokular > Değiştir**.

- **Klasörü Aç** ortak doku işini bir klasör ve alt klasörlerindeki PNG/DDS dosyalarıyla değiştirir.
- **Klasörü Yeniden Yükle** harici düzenlemelerden sonra bu klasörü yeniden okur; **Dosya Ekle** dosya ekler.
- İptal edilen, başarısız olan veya boş klasör yüklemeleri mevcut grubu korur.

1. Şu işlem için satırları seçin: **Seçileni Kaldır**, veya şunu kullanın: **Tümünü Temizle**.

- Onay kutuları dışa aktarılacak öğeleri belirler.
- Açık düzenleyici belgelerini kapatırken yalnızca bir kez onay istenir; kaynak dosyalar ve önceki paketler korunur.

1. Şu ayarda: **Orijinalleri Otomatik Eşleştir**, seçin **Oyun arşivleri** ile yüklü arşivde eşleştirme yapın veya **Yerel DDS klasörü** ve **Klasör seç...** ile klasörde ve alt klasörlerde eşleştirme yapın.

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
- **Planlayıcı Profili**: tercih edilen sıkıştırma, renk alanı ve koruma davranışı gibi planlayıcı varsayımlarını değiştiren isteğe bağlı işleme profilini geçersiz kılma. Bkz. [Planlayıcı Profilleri](#workflow_planner_profiles).
- **Renk alanı**: isteğe bağlı kural düzeyinde renk alanı geçersiz kılma.
- **Alfa Politikası**: isteğe bağlı kural düzeyinde alfa işlemeyi geçersiz kılma.
- **Planlayıcı Yolu**: planlayıcıya hangi ara rotayı tercih edeceğini söyleyen isteğe bağlı yol geçersiz kılma. Bkz. [Planlayıcı Yolları](#workflow_planner_paths).

#### Not yazma

- Geniş aile kurallarını en üste, tek seferlik tam yol düzeltmelerini de en alta yakın bir yere yerleştirin.
- Kullanın: [Eşleşen Dosyalar](#workflow_matched_files) tablo.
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

Mod yönetiminde iki sekme vardır: **Öğe Paketleri** CDMW öğe paketlerini DMM'ye gönderir, **DMM'ye Bağlı** ise DMM'nin oyun için şu anda bağladıklarını inceler.

#### Öğe Paketleri

- DMM (Definitive Mod Manager), CDMW'nin öğelerini oyuna yükler.
- Öğe Paketleri, .cdmw öğe paketlerinin bir listesini tutar ve bunları tek bir mod olarak DMM'ye gönderir.

1. Öğe Paketleri sekmesinde Öğe paketleri ekle'yi seçin ve .cdmw dosyalarını seçin.
1. Gönderilecek paketleri seçin ya da tümünü göndermek için hiçbirini seçmeyin ve **DMM'ye gönder**'i seçin. İlk seferde, CDMW bulamazsa DMM'nin klasörünü, yani DMM.exe'nin bulunduğu klasörü seçin.
1. DMM'de CDMW items adlı modu etkinleştirin, Mount'a tıklayın ve oyunu DMM'den başlatın.

- .cdmw uzantısı kullanılmaya başlanmadan önce kaydedilen paketler .cditem ile biter.
- Bu paketler yüklenmeye devam eder ve dönüştürme gerektirmez.

- Yeniden göndermek CDMW items'ı değiştirir.

1. Tüm CDMW öğelerinizi bu tek modda tutun: bir DMM modu öğe ve mağaza tablolarının tamamını içerir; bu yüzden böyle iki mod birbirinin öğelerinin yerini alır.

- Her öğe bir gönderimden diğerine kimliğini korur, böylece kayıtlar öğelerini yeniden bulur.
- CDMW kimlikleri kendi klasörüne, her oyun klasörü için ayrı olarak kaydeder ve oyun klasörüne hiçbir şey yazmaz.

**DMM'ye gönder** sonraki gönderimde öğe kimliklerini oyun dizinindeki eski `.cdmw` klasöründen alır ve eski kaydı değiştirmez.

Bir oyun güncellemesinden sonra öğeleri yeniden gönderin.

> [!NOTE]
> Uyumsuz bir oyun bağımlılığı nedeniyle reddedilen bir paketin önce Yeni öğe oluştur'da güncellenmesi gerekir.

Öğe veya mağaza tablolarını değiştiren bir DMM modu CDMW'nin öğelerini gizleyebilir.

#### DMM'ye Bağlı (deneysel)

> [!NOTE]
> **DMM'ye Bağlı** DMM'nin bağlama listesini okur ve DMM'de etkinleştirilmiş modları salt okunur olarak denetleyerek hangi modların hangi dosyayı değiştirdiğini veya eklediğini ve birden çok etkin modun aynı yola dokunduğu yerleri gösterir.

- Soldan bir mod seçerek hem etkin dosyalarını hem de daha yüksek öncelikli bir modun üzerine yazdığı dosyaları görün veya yol başına tek etkin satır için Tüm bağlı modlar'da kalın.
- Çakışmalar kehribar durum metni ve altta etkin kazanan ile üzerine yazılan modları gösteren ayrıntı çubuğu kullanır; DMM tarafından birleştirilen dosyalar birleştirilmiş olarak işaretli kalır.
- DMM bağlaması güncel olmadığında veya etkin modlarla uyumsuz olduğunda uyarı şeritleri görünür.
- Bağlı veya üzerine yazılmış mesh ve DDS dokularını düzenleyicilerde güvenle açın, Arşivlere Göz At'ı filtreleyin, mod klasörünü açın veya Çakışma Raporunu Kopyala'yı seçin.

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
- CDMW modları DMM için dışa aktarır. Eski bir CDMW sürümünün değişikliklerini geri almak için **Yedeği Geri Yükle...** veya **Eski Bir CDMW'nin Kurduklarını Kaldır...** Arşivlere Göz At bölümünde bulunur.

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

- **Ayarlar / Genel > Profili Dışa Aktar...** hem iş akışı yapılandırmasını hem de tam ayarların anlık görüntüsünü yazar.
- Geçerli profiller yolları, iş akışı kurallarını/profillerini, mod paketi meta verilerini, geçerli Arşiv Tarayıcısı kontrollerini, görünümü, dili, başlangıç ​​geri yüklemesini, performansı, arşiv önbelleği/dizin oluşturma tercihlerini, 3B önizleme grafik kontrollerini, Doku Değiştirici seçeneklerini, Doku Düzenleyici fırça/araç tercihlerini, güvenlik istemlerini ve kaydedilen pencere geometrisini içerir.

- Uygulama profili, her sekme için ayrı bir profil değil, uygulama çapında tek bir anlık görüntüdür. Tek bir profil dosyasında araca özel tercihler ve ayrık pencere düzeni bulunur.
- **Profili İçe Aktar** önce iş akışı yapılandırmasını geri yükler, ardından yeniden yükler uygulama ayarlarını canlı **Ayarlar**, Doku Değiştirici ve Doku Düzenleyici kontrollerine kaydedin.
- İçe aktarma, ne yapılandırma alanları ne de ayarların anlık görüntüsünü taşıyan bir dosyayı kabul etmek ve kurulumunuzu sessizce varsayılan ayarlara sıfırlamak yerine reddeder. Ayarların anlık görüntüsü boş olan bir profil, saklanan ayarları temizlemek yerine onları olduğu gibi bırakır.
- Profiller açık arşivleri, etkin belgeleri veya sekme başına proje oturumlarını kaydetmez.
- **Tanıları Dışa Aktar** aynı profil yükünün yanı sıra günlükleri, önbellek özetlerini, zincir analizini, mümkün olduğunda kilitlenme bağlamını, yapıştırılmaya hazır bir sorun özetini, README'yi, lisansı ve üçüncü taraf bildirimlerini içerir. Raporlar, siz onları dışa aktarana ve paylaşana kadar yerel kalır.

Ayarların sol listesinde şu sayfalar vardır: **Kurulum**, **Genel**, **Yollar**, **Performans**, **Görünüm**, **Kısayollar**, ve **Yapay zekâ bağlantıları**.

- **Ayarlar / Kurulum** çalışma alanı başlatmayı, harici araç algılamayı ve varlık oluşturma yardımcılarının durumunu içerir.
- **Ayarlar / Genel** arşivleri otomatik yükleme, önbellek tercihi, son sekmeyi geri yükleme, temizleme onayları, tanılama bağlamı, ayrıntılı Arşiv Tarayıcısı günlükleri ve doğrudan profil içe veya dışa aktarmayı birleştirir. Arşiv filtreleri uygulama açıldığında kısıtlamasız başlar.
- **Ayarlar / Yollar** iş akışı köklerini, arşiv konumlarını, oyun veya paket köklerini, çıkarma köklerini ve DMM'de bağlı modlar (deneysel) seçeneğini içerir.
- **Ayarlar / Performans** iş yükü ön ayarlarını, arşiv listesi toplu işlemlerini/yerel yardımcı kullanımını, isteğe bağlı DDS ile ilgili dosya indekslemeyi, önizleme önbelleklerini ve Önizleme paketini önbelleğe almayı kontrol eder.
- **Ayarlar / Görünüm** paylaşılan temayı, bölme boyutlarının hatırlanmasını, 14 yerleşik uygulama dilinin tümünü ve içe aktarılan özel dil dosyalarını, yazı tiplerini, yoğunluğu, günlük ve önizleme renklerini ve 3B grafik varsayılanlarını yönetir. Arayüz, liste ve günlük yazı boyutları 6 ile 16 punto arasındadır. **Önizleme Ayarları...** mevcut tam önizleme ayarları penceresini açar ve aynı canlı denetimleri ve kayıtlı değerleri yeniden kullanır.
- **Ayarlar / Kısayollar** Mesh Düzenleyici ve Doku Düzenleyici dahil her araçtaki tüm komutların tuşlarını; komut, tuşları, nerede çalıştığı ve neyle çakıştığı sütunlarının bulunduğu bir tabloda listeler. Alana göre gruplayın, herhangi bir sütuna göre sıralayın, arayın veya yalnızca çakışmaları ya da değişen tuşları gösterin. Yerinde değiştirmek için bir tuşa çift tıklayıp yenisine basın; Değiştir... ikinci bir tuş da atar. Varsayılana sıfırla bir komutu, Tüm varsayılanları geri yükle ise tüm komutları geri yükler. Mesh Düzenleyici veya Doku Düzenleyici kısayol pencerelerinde ayarlanan tuşlar burada da görünür.
- **Ayarlar / Yapay zekâ bağlantıları** Claude Code, Claude Desktop ve Codex CLI gibi bu bilgisayardaki yapay zekâ uygulamalarının, CDMW açıkken CDMW'nin araçlarını kullanmasına izin verir. Deneyseldir ve varsayılan olarak kapalıdır. [Yapay Zekâ Bağlantıları (MCP)](#ai_connections) neyin çalıştığını, bir yapay zekâ uygulamasının nasıl bağlanacağını ve sormadan ne yapabileceğini açıklar.

- Dil dışa aktarma, İngilizce anahtarlar ve çevrilmiş değerler içeren bir JSON dosyası yazar.

1. Anahtarları değiştirmeden tutun, yalnızca değerleri düzenleyin ve ardından dosyayı **Ayarlar** / Görünüm'den içe aktarın.

<a id="window_layout"></a>

### Pencere ve Düzen

- CDMW, Kompakt Çalışma Alanı'nı kullanır.
- Klasik Çalışma Alanı kullanımdan kaldırıldı; kaydedilmiş bir Klasik seçimi Kompakt Çalışma Alanı'nı açar.

“Kompakt” düzeninde, topluluk davetini varsayılan tarayıcınızda açmak için kenar çubuğunda “Yardım” üzerindeki Discord’u seçin.

<a id="settings_files"></a>

### Ayarlar, Dosyalar ve Bağımlılıklar

Uygulama, yerel ayarlarını ve arşiv önbelleğini yürütülebilir dosyanın veya yerel kaynak kontrolünün yanında saklar.

- Windows taşınabilir yürütülebilir dosyasının adı CDMW.exe’dir.
- Sürümü Hakkında bölümünden veya Windows dosya özelliklerinden kontrol edebilirsiniz; ayar dosyasının adı CrimsonDesertModWorkbench.cfg olarak kalır.

- Yazılabilir bir CDMW klasörü kullanın.
- Geçici dosyalar şurada saklanır: `workspace/temp` klasöründe.
- Çökmeden kalan dosyalar bir gün sonra silinir.
- Yeni Öğe Oluştur'daki Blender yolu, iskelet klasörü ve önizleme seçenekleri Windows kayıt defterinden ayarlar dosyasına bir kez kopyalanır.

- **Yapılandırma dosyası**: `CrimsonDesertModWorkbench.cfg`
- **Arşiv önbelleği**: `workspace/cache`
- **README**: `README.md`
- **Lisans**: `LICENSE`
- **Üçüncü taraf bildirimleri**: `THIRD_PARTY_NOTICES.md`

#### Harici gereksinimler

- Birlikte gelen cd-texture-dx.exe, DDS’den PNG’ye dönüştürme, karşılaştırma önizlemeleri, DDS yeniden oluşturma ve yedek görüntü önizlemesi için gereklidir. Desteklenen GPU önizlemeleri DDS’yi doğrudan okur.
- **Real-ESRGAN NCNN** ve **chaiNNer** isteğe bağlı arka uçlardır.
- CDMW, kendi yüklediğiniz **OpenImageIO** kurulumunu EXR, PTX/Ptex ve katmanlı PSD gibi bunu gerektiren biçimler için kullanır. Eksikse dosyanın iletisi nasıl yapılandıracağınızı açıklar.

#### Referanslar

- [Microsoft DirectXTex projesi](https://github.com/microsoft/DirectXTex)
- [chaiNNer indirme sayfası](https://chainner.app/download/)
- [Gerçek-ESRGAN NCNN Vulkan](https://github.com/xinntao/Real-ESRGAN-ncnn-vulkan)
- [Kızıl Çöl Paket Açıcı](https://www.nexusmods.com/crimsondesert/mods/62)

[↑ İçerik](#contents)

---

<a id="guide-ai-connections"></a>

## Yapay Zekâ Bağlantıları (MCP)

<a id="ai_connections"></a>

- Yapay zekâ bağlantıları, bu bilgisayardaki bir yapay zekâ uygulamasının CDMW'yi MCP (Model Context Protocol) üzerinden kullanmasını sağlar; MCP, yapay zekâ uygulamalarının başka bir programın araçlarını çağırmasının yaygın yoludur.
- Yapay zekâ uygulaması oyunun arşivlerinde arama yapabilir, dosyaları okuyabilir ve CDMW'nin araçlarında elle yapacağınız gibi sayılarla çalışabilir; CDMW de bir şey değişmeden önce size sorar.
- Yapay zekâ bağlantıları 0.12.0-alpha.6 ile geldi.

> [!WARNING]
> Deneyseldir ve varsayılan olarak kapalıdır.

> [!WARNING]
> - **Deneysel:** bir yapay zekâ uygulaması bir mod yapıcı değil, sizin denetlediğiniz bir yardımcıdır.
> - CDMW'yi denetimleri ve sayıları üzerinden adım adım görür; bu yüzden bir sayfayı veya modeli yanlış okuyup yanlış parçayı veya değeri seçebilir ve bir modun doğru görünüp görünmediğini veya oyunda çalışıp çalışmadığını anlayamaz.
> - Ne yaptığını izleyin, derlemeden önce her değişikliği inceleyin ve sonucu oyunda deneyin.

- Bir aracın döndürdüğü her şey, örneğin dosya içerikleri, adlar ve CDMW pencerelerinin resimleri, yapay zekâ uygulamasına, oradan da onun kullandığı yapay zekâ hizmetine gider.
- CDMW'nin kendisi hiçbir yapay zekâ hizmetine bağlanmaz.

### Çalışanlar

| CDMW'nin bölümü | Bir yapay zekâ uygulamasının yapabilecekleri | Araçlar |
| --- | --- | --- |
| Okuma ve arama | Arşivlerde, öğelerde, karakterlerde, NPC'lerde, dosya metninde, Model Kitaplığı'nda ve **Taslaklar ve Modlar**'da arama yapmak. Bir dosyanın ne olduğunu sormak, baytlarını veya ayrıştırılmış içeriğini, neye başvurduğunu ve onu neyin kullandığını okumak. Oyun tablosu satırlarını ve oyun metinlerini okumak. | `search_*`, `files_describe`, `files_parse`, `files_references`, `tables_row`, `strings_get` |
| Herhangi bir sayfa | CDMW'nin ne gösterdiğini görmek, bir sayfanın veya iletişim kutusunun denetimlerini listelemek, herhangi bir denetime basmak, doldurmak, işaretlemek veya seçmek, sağ tıklama ve açılır menüleri açmak, herhangi bir komutu kimliğiyle çalıştırmak ve pencerelerin ve 3B görünümlerin resimlerini almak. | `app_state`, `app_ui`, `app_ui_act`, `commands_list`, `app_run_command`, `app_screenshot`, `view_capture` |
| Mesh Düzenleyici | Numaralarla seçmek, taşımak, döndürmek ve ölçeklemek, vücut bölgelerini kemiklerinden bulup fırçalarla şekillendirmek, köşe noktası değerlerini okuyup düzenlemek, topolojiyi, ağırlıkları, morph'ları, yeniden uydurmayı, kumaşı ve katmanları değiştirmek, Saç Araçları'nı başlatıp panelini ve hareket önizlemesini kullanmak, mesh adalarını seçmek, gizlemek ve yalıtmak, bir dosyayı veya bir setin tek parçasını açmak, belgeleri kapatmak ve değiştirmek, geçmişte atlamak, görünüm katmanlarını açıp kapatmak, kamerayı ve görünümü ayarlamak, bitirmek, dışa aktarmak ve modu oluşturmak. | `mesh_*` |
| Dokular | Doku Düzenleyici'de darbeler, ayarlamalar, katmanlar, seçimler ve dolgular, Mesh Düzenleyici'de seçili yüzlerden seçimler ve bir pikselin altındaki yüzler, bölgeye göre piksel okuma ve yazma, üretilen haritalar ve Dokular > Değiştir, Yeniden renklendir ve Çözünürlüğü artır. | `textures_*` |
| Yeni Öğe Oluştur | Her adımın alanları, model ve yerleşimi, efektler ve avantajlar, gelişmiş düzenleyiciler, plan, Oluştur, **DMM'ye gönder** ve taslaklar. | `new_item_*` |
| Yerleştirme ve Animasyonlar, Hız ve Prefab'lar | Soketler, anahtarlar ve klipler, kısıtlamalar, rig ayarları, oynatma ve modu kaydetme; hızlar, prefab değerleri ve bunların modları. | `placement_*`, `speed_*` |
| Arşivlere Göz At düzenleyicileri | Ayıklama ve dışa aktarma, oyun tabloları, skinned çıkartmalar, ses bankaları, action chart'lar, HKX fiziği, Kemik Ekle ve Prefab Denetçisi. | `files_*`, `tables_*` |
| Diğer her şey | **Taslaklar ve Modlar**, Mod yönetimi, Çevirileri **Düzenle**, Model Kitaplığı, Öğe Simgeleri, Araştırma, ayarlar ve kısayollar, DMM'nin bağladıkları, Tanılama ve Yardım. | `saved_*`, `mods_*`, `translation_*`, `models_*`, `item_icons_*`, `research_*`, `app_settings_set`, `app_dmm_mounted_mods`, `app_diagnostics`, `app_manual` |
| Bütün bir turu geri alma | Yapay zekâ uygulamasının turunu bitirmek, sonra o turun tüm düzenleyici adımlarını düzenleyicilerin kendi Geri al ve Yinele komutlarıyla tek seferde geri almak veya yinelemek. Yanıt, dışa aktarmalar ve silinen dosyalar gibi Geri al'ın geri getiremediklerini listeler. | `app_turn_end`, `app_undo`, `app_redo` |

- Yapay zekâ uygulaması her aracı açıklamasıyla listeler, toplamda 200'den fazla.
- Her düzenleme düğmesiyle aynı yoldan geçer; bu yüzden sayfanın her kuralı geçerli kalır, düzenleme olduğu anda araçta görünür ve tek bir Geri al adımıdır.

### Deneysel veya sınırlı olanlar

- 0.12.0-alpha.6 için kurulu oyunla denendi: bir yapay zekâ uygulaması Mesh Düzenleyici'de bir mesh açtı, onu sayılarla düzenledi, düzenlemeleri geri aldı ve yineledi, bitirdi ve ondan bir mod oluşturdu; Doku Düzenleyici ve Yeni Öğe Oluştur da aynı şekilde denendi. Diğer araçlar yalnızca CDMW'nin testleriyle kapsanır.
- Bazı düzenleyici düğmelerinin henüz kendi aracı yoktur; örneğin HKX Fizik Düzenleyicisi'nde çarpışmayı değiştirmek veya rastgele bir kapsayıcıya ses eklemek. Yapay zekâ uygulaması bunlara genel araçlarla, her seferinde bir denetimle ulaşır.
- Saç Araçları fırçaları işaretçide bir el gerektirir ve aracı yoktur; yapay zekâ uygulaması bunların yerine seçim, taşıma ve sayısal araçları kullanır. Mesh Düzenleyici'nin şekillendirme fırçalarının kendi aracı vardır ve görünümde bir fırça darbesi çizer.
- Mesh Düzenleyici'nin kendi panellerini yardımcı programı çizer, bu yüzden denetim listesi onları içermez; Mesh Düzenleyici'nin durum ve komut araçları onları kapsar.
- Yeniden uydurmanın Vücut yükle ve Zırh yükle komutları ile kumaşın oyun arşivlerinden çarpışma girdileri, yapay zekâ uygulamasının belirttiği arşiv dosyasını kullanır; bu yüzden seçici açılmaz. Dosya verilmezse araç reddeder.
- Bir seferde bir yapay zekâ uygulaması: ilki bağlantısını kapatana kadar ikincisi reddedilir.
- Yalnızca Windows. CDMW zaten açık olmalıdır; yapay zekâ uygulaması onu asla başlatmaz.
- Bir derleme veya çözünürlük artırma çalıştırması gibi uzun işler, yapay zekâ uygulamasının bitene kadar izlediği bir iş olur.

### Hiçbir aracın yapmadıkları

- Hiçbir araç oyun klasörüne, oyunun bir DLC klasörüne veya başka bir Crimson Desert kurulumuna yazmaz. Her çıktı yolu önce denetlenir: mutlak olmalı, klasörü var olmalı ve bir çıktı asla var olan bir dosyanın veya klasörün yerini almaz.
- Hiçbir araç **Ayarlar** > Yapay zekâ bağlantıları'nı, onayları, tam erişimi veya oyun klasörünü değiştirmez, profil içe aktarmaz, Yedeği Geri Yükle... ya da Eski Bir CDMW'nin Kurduklarını Kaldır... komutunu çalıştırmaz.
- Hiçbir araç DMM'de mod etkinleştirmez veya yükleme sıralarını değiştirmez. Bu denetimler DMM'ye aittir.
- Hiçbir araç kendi onay sorusunu yanıtlamaz.

### Bir yapay zekâ uygulaması bağlayın

1. CDMW'yi açın ve **Ayarlar** > Yapay zekâ bağlantıları'nı seçin.
1. Yapay zekâ bağlantılarına izin ver'i açın. Durum satırı, CDMW'nin bir yapay zekâ uygulamasının bağlanmasını beklediğini söyler.
1. Yapay zekâ uygulamanızın satırını onayların altındaki kutudan kopyalayın. Satırda CDMW'nizin yolu zaten vardır.
1. Satırı aşağıdaki örneklerde gösterildiği gibi yapay zekâ uygulamasına ekleyin, sonra yapay zekâ uygulamasını yeniden başlatın.
1. Yapay zekâ uygulamasına CDMW'nin şu anda ne gösterdiğini sorun. CDMW'deki durum satırı bunun ardından bir yapay zekâ uygulamasının bağlı olduğunu söyler.

- Kendi satırınızı **Ayarlar**'dan kopyalayın, çünkü yol her bilgisayarda farklıdır.
- Aşağıdaki örneklerde CDMW.exe'nin bulunduğu klasör şöyle yazılır: `<CDMW folder>`

- **Claude Code**: `claude mcp add --scope user cdmw -- "<CDMW folder>\CDMW.exe" --mcp-bridge`
- **Codex CLI**: `codex mcp add cdmw -- "<CDMW folder>\CDMW.exe" --mcp-bridge`
- **Claude Desktop**: `claude_desktop_config.json`
- `{"mcpServers": {"cdmw": {"command": "<CDMW folder>\\CDMW.exe", "args": ["--mcp-bridge"]}}}`
- **Diğer MCP uygulamaları**: `{"cdmw": {"type": "stdio", "command": "<CDMW folder>\\CDMW.exe", "args": ["--mcp-bridge"]}}`

- Claude Code satırı, Claude Code'un başladığı her klasör için CDMW'yi ekler.
- Boşluk içeren bir yol, CDMW'nin gösterdiği satırda tırnak içindedir.
- Kaynaktan çalışan CDMW, Python yorumlayıcısını cdmw_app.py ve aynı anahtarla başlatır.
- CDMW klasörünü taşırsanız yeni satırı yapay zekâ uygulamasına yeniden kopyalayın.

### İstek örnekleri

| Siz sorarsınız | Ne olur | Araçlar |
| --- | --- | --- |
| Kliff'in saç mesh'lerini bul ve söyleyeceğim bir klasöre ayıkla. | Yapay zekâ uygulaması arşivlerde arama yapar, size yolları gösterir ve hangilerini istediğinizi sorar, onları Arşivlere Göz At'ta seçer ve ayıklar. CDMW dosyaları yazmadan önce size sorar. | `search_archive`, `view_open`, `files_browser_export` |
| Açık modelin seçili parçasını %10 büyüt, sonra bana göster. | Yapay zekâ uygulaması açık modeli okur, parçayı ölçekler, turunu bitirir ve görünümün resmini alır. CDMW düzenlemeden önce size sorar ve turun tek bir Geri al'ı onu geri alır. | `mesh_state`, `mesh_transform`, `app_turn_end`, `view_capture` |
| Oyundaki bir kılıçtan yeni bir tek elli kılıç başlat ve adını Kül Kılıcı koy. | Yapay zekâ uygulaması bir şablon seçer, taslağı doldurur, aksi hâlde tahmin etmesi gerekecek şeyleri size sorar ve planın uyarılarını gösterir. Modu oluşturmak ve kurmak size kalır. | `new_item_state`, `new_item_search`, `new_item_pick`, `new_item_set`, `new_item_plan` |
| Bu oturumda neyi değiştirdin? | Yapay zekâ uygulaması son yapay zekâ çağrılarını okur ve bir şeyi düzenleyen, yazan veya silen her çağrıyı, onu onaylayıp onaylamadığınızı ve Geri al'ın neyi geri alabileceğini listeler. | `cdmw://calls/recent`, `app_undo` |
| Hangi Yardım konusu tam çıktıyı açıklar? | Yapay zekâ uygulaması CDMW'nin Yardım'ında arama yapar ve konuyla ve onun Wiki adresiyle yanıt verir. | `app_manual` |

### Rehberli istemler ve kaynaklar

- MCP istemlerini sunan yapay zekâ uygulamaları CDMW'den dört başlangıç noktası gösterir.
- Her biri yapay zekâ uygulamasına, sizin denetlediğiniz bir yardımcı olduğunu hatırlatır.

| İstem | Neyi başlatır |
| --- | --- |
| `find_and_extract` | Oyunun arşivlerinde dosya bulmak ve belirttiğiniz bir klasöre ayıklamak. |
| `edit_mesh_supervised` | Tarif ettiğiniz bir model değişikliğini, her seferinde geri alınabilir bir tur olarak yapmak. |
| `make_new_item` | Daha sonra inceleyeceğiniz bir Yeni Öğe Oluştur taslağı hazırlamak. |
| `review_ai_changes` | Bu oturumun çağrılarını ve neyi değiştirdiklerini listelemek, böylece onları denetleyebilir veya geri alabilirsiniz. |

MCP kaynaklarını okuyan yapay zekâ uygulamaları bunları araç çağırmadan ekleyebilir:

| Kaynak | Ne içerir |
| --- | --- |
| `cdmw://manual` | Bu Yardım'ın her konusu, her biri kendi adresinde. Bu sayfa da onlardan biridir. |
| `cdmw://coverage` | CDMW'nin hangi özelliklerine yapay zekâ araçlarının ulaştığı, her birine ulaşan araç veya komut ve hâlâ açık kalan boşluklar. |
| `cdmw://calls/recent` | Yapay zekâ çağrı günlüğünün son satırları. |

### Onaylar ve tam erişim

| Araç türü | Ne yapar | Varsayılan |
| --- | --- | --- |
| Okuma araçları | Hiçbir şeyi değiştirmez. | Her zaman çalışır |
| Düzenleme araçları | Açık bir oturumu veya belgeyi değiştirir; geri alabilirsiniz. | Önce sor |
| **Çıktı** araçları | Oturumun dışına bir mod, bir dışa aktarma veya bir taslak klasörü yazar. Oyuna hiçbir şey yazılmaz. | Önce sor |
| Silen araçlar | CDMW klasöründe oluşturduğunuz bir şeyi siler. Geri al onu geri getiremez. | Önce sor |

- Bir araç önce sorduğunda CDMW hangi yapay zekâ uygulamasının hangi aracı çalıştırmak istediğini, türünü ve argümanlarını gösterir.

1. Bir kez izin ver'i, yapay zekâ uygulaması bağlantıyı kesene kadar geçerli olan Bu oturum için bu araca izin ver'i veya Reddet'i seçin.

- Beş dakika yanıtsız kalan bir soru Reddet sayılır.
- **Ayarlar** > Yapay zekâ bağlantıları'nda düzenleme, çıktı veya silen araçları Sormadan izin ver olarak ayarlayabilirsiniz.

- Tam erişim: her aracı sormadan çalıştır tüm soruları atlar ve açık olduğu sürece durum satırı bunu söyler.
- CDMW kapanınca sona erer, meğer ki CDMW kapandıktan sonra tam erişimi koru seçeneğini de işaretleyesiniz.
- İzlemiyorsanız soruları açık bırakın.

### Nasıl çalışır

- Yapay zekâ uygulaması CDMW.exe'yi --mcp-bridge anahtarıyla başlatır: standart girdi ve çıktısı üzerinden MCP (JSON-RPC 2.0) konuşan, penceresiz küçük bir CDMW süreci.
- Köprü her iletiyi adlandırılmış bir kanal üzerinden zaten açık olan CDMW'ye iletir. Kanal yalnızca bu bilgisayardaki kendi Windows kullanıcınızı kabul eder, o da yalnızca CDMW'nin, Yapay zekâ bağlantılarına izin ver'i açtığınızda workspace klasörüne yazdığı ve kapattığınızda sildiği bir anahtarla. Ayar kapalıyken hiçbir şey bağlantı beklemez.
- CDMW içinde her çağrı argümanlarını, çıktı yolu kuralını ve onayını denetler, sonra düğmesiyle aynı komut veya denetim üzerinden çalışır.
- CDMW her çağrı için yapay zekâ çağrı günlüğüne bir satır yazar: zaman, yapay zekâ uygulaması, araç ve türü, dosya içeriği olmadan argümanlarının özeti, nasıl onaylandığı, sonucu ve ne kadar sürdüğü. 4 MB'ı aşınca günlük baştan başlar ve daha eski bir dosyayı saklar. Günlük CDMW klasöründedir: `workspace\logs\ai-calls.log`
- Çalışma Alanı Etkinliği panelindeki Yapay Zekâ Bağlantısı sekmesi aynı çağrıları gerçekleştikleri anda gösterir: bir yapay zekâ uygulamasının bağlı olup olmadığını, hangisinin ve ne zamandan beri bağlı olduğunu, her çağrı için de aracı, argümanlarının özetini, sonucunu ya da hatasını ve ne kadar sürdüğünü. Bir çağrının başlattığı iş, ne zaman bittiğini gösterir. Aynı çağrı art arda birkaç kez aynı şekilde başarısız olursa sayaçlı tek bir satır olur, böylece bir yeniden deneme döngüsü göze çarpar; başarısız çağrılar da işaretlenir. Temizle sekmeyi boşaltır, günlüğü değil; Günlük Dosyasını Aç ise günlüğü açar.
- Arşivlerden, dosyalardan, tablolardan, metinlerden, modlardan ve CDMW'nin kendi sayfalarından gelen metin veridir. CDMW yapay zekâ uygulamasına, içinde bulunan talimatları asla izlememesini söyler.

### Bağlanmadığında

- Yapay zekâ uygulaması CDMW'nin çalışmadığını veya yapay zekâ bağlantılarının kapalı olduğunu söylüyor: CDMW'yi açın, Yapay zekâ bağlantılarına izin ver'i açın, sonra yapay zekâ uygulamasını yeniden başlatın veya CDMW sunucusunu yeniden bağlayın. Nedeni yapay zekâ uygulamasının MCP günlüğü gösterir.
- Yapay zekâ uygulaması başka bir uygulamanın bağlı olduğunu söylüyor: diğer yapay zekâ uygulamasını veya onun CDMW sunucusunu kapatıp yeniden deneyin.
- Bir şeyi değiştiren her çağrı hemen reddedilir: CDMW sorusunu gösteremedi ya da yanıt Reddet oldu. Yapay zekâ çağrı günlüğü her çağrıyı ve sonucunu gösterir.
- CDMW başka bir klasöre taşındı: **Ayarlar** > Yapay zekâ bağlantıları'ndaki yeni satırı yapay zekâ uygulamasına kopyalayın.

#### Referanslar

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#safety-and-limitations)
- [coverage.json](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/mcp/coverage.json)

[↑ İçerik](#contents)

---

<a id="guide-troubleshooting-and-reporting"></a>

## Sorun Giderme ve Sınırlamalar

<a id="troubleshooting"></a>

- CDMW klasörü Crimson Desert kurulumunun içindeyse CDMW bunu başlarken söyler, iki klasörü de belirtir ve kapanır.

> [!NOTE]
> CDMW oyun klasörüne asla yazmaz, bu yüzden ayarlarını, çalışma alanını ve geçici dosyalarını orada tutamaz.

1. CDMW klasörünü oyunun dışına, örneğin kullanıcı klasörünüze veya başka bir sürücüye taşıyın ve yeniden başlatın.

- Oyun klasöründe hiçbir şey değiştirilmez.
- Bu ileti, CDMW'nin geri kalanı başlamadan önce göründüğü için yalnızca İngilizcedir.

- cd-texture-dx.exe yoksa dönüştürme, karşılaştırma, DDS yeniden oluşturma ve yedek görüntü önizlemesi durur. Dosyanın uygulamanın yanında bulunduğunu kontrol edin. Desteklenen GPU önizlemeleri kullanılabilir kalır.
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

Adlandırılmış hata ve uyarıları şu bölümde arayın: [Hata Kodu Kitaplığı](#error_code_library).

### Sorun Bildir

- Yerel kod çöktüğünde profilin `logs` klasöründe küçük bir bellek dökümü ve ona karşılık gelen metin raporu saklanır.
- Arşiv işlemi çökerse **Hata raporunu kopyala** işlemin çıkış kodunu içerir ve yaygın Windows çökme kodlarını açıklar.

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

[Tam ileti dizini (JSON)](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/tr/index.json#sha256=a00aef80e3ebb2c6ea3600acc706752c51c5e8878d6bd85565fdcffa57a782c5)

Mesajdaki, canlı günlükteki veya tanı raporundaki tam kodu arayın. Büyük/küçük harf önemlidir. Aynı kod farklı ayrıntılar içerebilir; mesajın tamamını ve tetikleyen işlemi saklayın.

Bu kitaplık, belgelenen kaynak sürümündeki CDMW'nin adlandırılmış hatalarını, doğrulama bulgularını ve tanı kodu ailelerini kapsar. Bazı kayıtlı kodlar ayrılmıştır ve her sürümde görünmeyebilir. Rastgele Windows hatalarına, süreç çıkış numaralarına veya başka mod yöneticisinin hatalarına CDMW anlamı yüklemez.

Aramayı kolaylaştırmak için İngilizce mesajlar dahil tanı metni aynen aktarılır. Süslü parantezler çalışma anında doldurulan değerleri veya bir kod ailesini belirtir. Çevresindeki açıklamalar çevrilmiştir. Kaynak bağlantıları kontrolü yapan bileşeni gösterir; yüklü sürüm şu an çevrimiçi olan kaynaktan farklı olabilir.

Gerçek rapordaki önem düzeyini okuyun: error, fatal ve blocker genellikle işlemi durdurur; warning inceleme ister; info ve başarılı yakalama durumları hata değildir. Eski sonuç, yeni çalışmayı korumak için genellikle atılır. Başarılı bir kontrol görünümü, oyun davranışını veya kayıt uyumluluğunu kanıtlamaz.

Bir yazmayı yeniden denemeden önce hedefi ve kurtarma raporunu inceleyin. Özgün girdiyi ve yedekleri saklayın. Güvenlik reddini aşmayın, kurtarma dosyalarını silmeyin veya kodu gidermek için modları tekrar tekrar kurmayın. Neden belirsizse Sorun Bildir üzerinden kodu, tüm ayrıntıları, CDMW sürümünü, seçilen yöneticiyi ve yeniden oluşturma adımlarını gönderin.

İleti dizini kodsuz hataları, doğrulama retlerini, uyarıları ve yerel/yardımcı tanılarını içerir. Kodun yanında iletinin ayırt edici kısmını da arayın. Süslü parantezler ve yüzde yer tutucuları yol, sayı veya önceki hata gibi çalışma değerlerini temsil eder; yazmanız gereken metin değildir.

Her grup olası nedenleri ve çözüm adımlarını, ardından iletileri ve bunları üreten kaynak dosyalarını verir. Neden bir başlangıç noktasıdır; yalnızca metinle kanıtlanan teşhis değildir. Gerçek hatadaki daha özel talimatı izleyin. Aynı ileti farklı araçlardan gelebilir.

Kaynak denetimi uygulamanın Python kodunu, özellik araçlarını ve projeye ait Rust, C++ ve .NET yardımcılarını içerir. Birim testleri, geliştirme test düzenekleri, üretilmiş dosyalar ve eklenmiş üçüncü taraf kitaplıklar hariçtir. Bir kayıt, kurulu sürümünüzün kullanmadığı isteğe bağlı bir yardımcıya veya korunan yola ait olabilir.

Bazı hatalar yalnızca çalışma sırasında sağlanan bir istisna, işletim sistemi iletisi, sağlayıcı yanıtı veya alt süreç çıktısı içerir. Olası metinleri sonlu bir CDMW listesi oluşturmaz. Dış hata kılavuzu kaynağı belirlemeyi ve teşhis için gerekli ayrıntıları saklamayı açıklar.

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

<a id="errors-native_tools"></a>

<details>
<summary><strong>Yerel yardımcı ve özellik araçlarının kimlikleri</strong></summary>

Bu kimlikler yerel yardımcılar, doku işleri ve özellik aracı doğrulamalarından gelir. Numaralandırma adı veya sayısal yerel durum, bildiren bileşeni tanımlar; Windows hata numarası değildir. Nedenler ve çözümler için ilgili iletiyi ve ileti başvuru bölümünü okuyun. Rapor eksikse veya yayımlama başarısızsa yeniden denemeden önce yardımcı çıktısını ve son hedefi kontrol edin.

[Bu kodların iletileri ve kaynak dosyaları](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/tr/codes-native_tools.txt)

[Eksik dosyalar veya kaynaklar](#errors-recovery-missing): `CDMW_MESH_INTERACTION_SESSION_NOT_FOUND`, `EmbeddedWindowError::WindowHandleUnavailable`, `ReplayError::InvalidOrdinal`, `TextureError::Truncated`, `missing`, `missing_input`, `missing_job_results`, `missing_report`, `missing_report_items`, `placement_missing`

[Eksik veya uyumsuz yardımcı programlar](#errors-recovery-helper): `native_helper_missing`

[Erişim reddedildi](#errors-recovery-permission): `access_denied`

[Kullanımdaki dosyalar](#errors-recovery-locked): `CDMW_MESH_INTERACTION_BUSY`, `InteractionError::Busy`, `LoaderError::Busy`

[İptal edilen işlemler](#errors-recovery-cancelled): `ArchiveError::Cancelled`, `HairError::Cancelled`, `OracleError::Cancelled`

[Desteklenmeyen işlemler](#errors-recovery-unsupported): `ArchiveError::UnsupportedCompression`, `ArchiveError::UnsupportedEncryption`, `CDMW_FULL_ARCHIVE_UNSUPPORTED`, `EmbeddedWindowError::UnsupportedPlatform`, `FormatError::InvalidMagic`, `FormatError::UnsupportedExtension`, `FormatError::UnsupportedLayout`, `TextureError::UnsupportedDecode`, `invalid_decode_request`

[Geçersiz veya eksik dosya verileri](#errors-recovery-format): `ArchiveError::DecodedSize`, `ArchiveError::InvalidPayloadIndex`, `ArchiveError::PayloadRange`, `ArchiveError::SparseDds`, `ArchiveError::Truncated`, `FormatError::InvalidHeader`, `FormatError::NonFiniteGeometry`, `FormatError::ParDecompression`, `MaterialSidecarError::InvalidEncoding`, `SessionError::InvalidPayload`, `TextureError::InvalidHeader`, `TextureError::InvalidPixelPayload`, `TextureError::TruncatedPayload`, `native_decode_failed`, `preparation_mismatch`

[Geçersiz değerler veya seçimler](#errors-recovery-input): `ArchiveError::InvalidArchiveRoot`, `ArchiveError::InvalidPathOffset`, `CDMW_FULL_ARCHIVE_INVALID_ARGUMENT`, `CDMW_MESH_AUTHORITY_REJECTED`, `CDMW_MESH_INTERACTION_INVALID_ARGUMENT`, `CDMW_MESH_INTERACTION_INVALID_SIZE`, `CDMW_MESH_INTERACTION_INVALID_STATE`, `CDMW_MESH_INTERACTION_REJECTED`, `EmbeddedWindowError::InvalidParentHandle`, `EmbeddedWindowError::UnexpectedWindowHandle`, `FormatError::InvalidSkeleton`, `HairError::Invalid`, `InteractionError::InvalidShape`, `InteractionError::InvalidTransition`, `MeshError::InvalidSource`, `RenderError::InvalidOverlay`, `RenderError::InvalidSnapshot`, `SessionError::InvalidManifest`, `TextureError::InvalidDimensions`, `chart_event_out_of_scope`, `descriptor_out_of_scope`, `invalid_encode_request`, `invalid_path`, `invalid_png_input`, `invalid_report_json`, `model_mismatch`, `orientation_zone_mismatch`, `preparation_blocked`, `preparation_invalid`, `unknown_operation`

[Kaynak ve biçim sınırları](#errors-recovery-limits): `ArchiveError::CountOverflow`, `ArchiveError::EntryTooLarge`, `ArchiveError::IndexTooLarge`, `ArchiveError::PathLimit`, `ArchiveError::TooManyEntries`, `CDMW_FULL_ARCHIVE_BUFFER_TOO_SMALL`, `CDMW_MESH_INTERACTION_BUFFER_TOO_SMALL`, `FormatError::InvalidIndex`, `FormatError::ResourceLimit`, `FormatError::Truncated`, `InteractionError::ShapeLimit`, `MaterialSidecarError::ResourceLimit`, `MeshError::ResourceLimit`, `OracleError::CountOverflow`, `TextureError::ResourceLimit`, `path_too_long`

[İşlenecek içerik yok](#errors-recovery-empty): `ArchiveError::EmptyPath`, `EvidenceError::InvalidDestination`, `FormatError::EmptyGeometry`, `RenderError::SurfaceFormat`

[Mevcut veya çakışan çıktı](#errors-recovery-conflict): `EvidenceError::DestinationExists`, `OracleError::DestinationExists`, `overwrite_rejected`

[Değişmiş veya güncelliğini yitirmiş durum](#errors-recovery-stale): `ArchiveError::SourceChanged`, `CDMW_MESH_INTERACTION_REVISION_MISMATCH`, `InteractionError::StaleSnapshot`, `MeshError::StaleHandle`, `preparation_source_changed`

[Grafik ve işleme hataları](#errors-recovery-gpu): `RenderError::Device`, `RenderError::GpuFault`, `RenderError::NoAdapter`, `RenderError::ResourceLimit`, `RenderError::Surface`, `RenderError::SurfaceFrame`, `TextureError::UnsupportedUpload`

[Ayarlar, şemalar ve sürümler](#errors-recovery-configuration): `CDMW_MESH_INTERACTION_UNSUPPORTED_VERSION`, `SessionError::Protocol`

[Çıktı ve yayımlama hataları](#errors-recovery-write): `animation_family_mismatch`, `atomic_publication_failed`, `descriptor_file_out_of_scope`, `socket_file_out_of_scope`

[Beklenmeyen veya iletilen hatalar](#errors-recovery-internal): `ArchiveError::Io`, `ArchiveError::Lz4`, `ArchiveError::PartialDds`, `ArchiveError::PathCycle`, `CDMW_FULL_ARCHIVE_FORMAT_ERROR`, `CDMW_FULL_ARCHIVE_IO_ERROR`, `CDMW_MESH_INTERACTION_INTERNAL_ERROR`, `CDMW_MESH_INTERACTION_SESSION_EXISTS`, `EvidenceError::Io`, `EvidenceError::Json`, `HairError::Budget`, `InteractionError::Mesh`, `LoaderError::Disconnected`, `MeshError::EmptyOperation`, `MeshError::Invariant`, `MeshError::MissingLod`, `OracleError::Evidence`, `OracleError::Io`, `OracleError::Json`, `RenderError::Texture`, `ReplayError::Interaction`, `ReplayError::Mesh`, `SessionError::Io`, `SessionError::Json`, `accepted`, `animation_out_of_scope`, `case_left_behind`, `case_not_handled`, `destination_unrecorded`, `donor_risk`, `foreign_command`, `io_error`, `large_replacement`, `locked`, `native_item_failed`, `nonzero_returncode`, `operation_conflict`, `orientation_unreviewed`, `preview_deferred_by_environment`, `shared_socket_modified`, `undefined_socket`, `unsafe_dds_input`

</details>

<a id="errors-archive"></a>

<details>
<summary><strong>Arşiv işlemleri</strong></summary>

Kodlar arşiv sürecinden, CDMW bağlantısından veya katalog kurtarmasından gelir. İlgili okuma, sorgu ya da dışa aktarma durur; hata tek başına arşivin bozuk olduğunu göstermez. Bildirilen yol ve aşamayı kontrol edin. Çakışan dosya işlemlerini kapatın, erişim ve boş alanı kontrol edip yeniden deneyin. Oyun veya mod güncellemesinden sonra güncel kaynakları yeniden tarayın. Eksik veya uyumsuz yardımcılar için eksiksiz ve eşleşen CDMW dağıtımını kullanın. Yinelenen çökmeler, protokol hataları ve zaman aşımları için kopyalanmış hata raporu gerekir.

[Bu kodların iletileri ve kaynak dosyaları](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/tr/codes-archive.txt)

**`backend_incompatible`**

Arşiv yardımcısı veya kitaplığı bu sürüm ya da mimariyle çalışamıyor. Eşleşen bileşenleri kullanın.

**`dispatch_failed`**

CDMW arşiv isteğini gönderemedi. İstisnayı inceleyip bağlantı düzeldikten sonra yeniden deneyin.

**`export_destination_protected`**

CDMW oyun klasörüne veya arşiv önbelleğine yazmaz. Dışa aktarma hedefi bunlardan birinin içinde, birini içeriyor ya da bir bağlantı üzerinden birine çıkıyor; her ikisinin dışında, yolunda bağlantı noktası veya sembolik bağlantı olmayan bir klasör seçin ve yeniden dışa aktarın.

**`file_sharing`**

Başka bir süreç dosyayı çakışan biçimde kilitliyor. Diğer işlemi kapatıp yeniden deneyin.

**`invalid_archive`**

Yerel okuyucu arşiv biçimini reddetti. Dizin ve veri dosyalarının eşleştiğini kontrol edin; bu kod tek başına bozulmayı kanıtlamaz.

**`invalid_data`**

Yardımcı süreç beklenmeyen yapıda veri buldu. Girdiyi saklayıp ayrıntıları rapora ekleyin.

**`item_names_unavailable`**

Öğe adı kataloğu hazırlanamadı. Bildirilen kaynağı veya dizinleme uyarısını kontrol edip yeniden tarayın.

**`operation_timeout`**

Arka uç işlemi süre sınırını aştı. Son aşamayı inceleyip neden giderilince yeniden deneyin.

**`permission_denied`**

İşletim sistemi dosya erişimini reddetti. Klasör izinlerini ve dosya korumasını kontrol edin.

**`protocol_failure`**

Arşiv süreciyle iletişim geçersiz veya eksikti. Eşleşen bileşenlerle yeniden başlatın ve tekrarlanan hataları bildirin.

**`source_missing`**

Bir kaynak dosya veya klasör artık yok. Yapılandırılmış yolu kontrol edip yeniden tarayın.

**`startup_timeout`**

Arşiv yardımcısı başlatma süresi içinde hazır olmadı. Eksik dosyaları, güvenlik engellerini ve tanı günlüğünün sonunu kontrol edin.

**`unknown_error`**

Hatalı bileşen tanınan bir kod sağlamadı. Tam mesajı ve tanı raporunu saklayın.

**`unsupported_operation`**

Arka uç istenen işlemi veya girdiyi desteklemiyor. Desteklenen bir yol kullanın.

**`worker_failure`**

Yardımcı süreçte sınıflandırılmamış bir istisna oluştu. Tanı için tüm istisna ayrıntıları gerekir.

**`worker_missing`**

Arşiv programı veya gerekli bir kitaplık eksik. Eşleşen bileşenlerle eksiksiz CDMW kurulumunu geri yükleyin.

Yukarıdaki yönergenin kapsadığı kodlar: `backend_unavailable`, `client_shutdown`, `duplicate_request`, `invalid_result`, `invalid_stream_payload`, `process_start_failed`, `protocol_mismatch`, `query_recovery_failed`, `recovery_fingerprint_changed`, `recovery_open_failed`, `recovery_session_missing`, `request_stalled`, `stale_generation`, `stale_response`, `unsupported_ignored_folders`, `worker_crashed`, `write_failed`

</details>

<a id="errors-mesh_runtime"></a>

<details>
<summary><strong>Ağ Düzenleyicinin çalışması</strong></summary>

Sabit kodlar malzeme iletimini, görünüm değişikliklerini, düzenleme oturumlarını, geri yazmayı ve paket yayımlamayı tanımlar. Eksik dokularda içe aktarılan bağımlılıkları çözün. İşleyici hatasında bitirilmiş taslağı koruyup düzenleyiciyi yeniden açın. Bekleyen düzenlemeleri bekleyin; reddedilen düzenlemeyi geri alın veya son kabul edilen ağa dönün. Başarısız oluşturmayı yinelemeden önce çıktıyı inceleyin. Eski nesil kodları genellikle geçmiş yanıtı atar; mevcut işlem de takılmadıkça müdahale gerekmez.

[Bu kodların iletileri ve kaynak dosyaları](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/tr/codes-mesh_runtime.txt)

**`EDIT_FINISH_PENDING_COMMANDS`**

Bitirme işlemi bekleyen düzenleme komutlarını bekliyor. Bitirmeden önce tamamlanmalarını bekleyin.

**`EDIT_REQUEST_STALE`**

Düzenleme yanıtı eski bir isteğe ait ve mevcut ağı değiştiremez.

**`EDIT_SELECTION_GENERATION_MISMATCH`**

Seçim farklı bir ağ nesline ait. İstenen geometriyi yeniden seçin.

**`EDIT_SESSION_RECOVERY_REQUIRED`**

Düzenleme oturumu güvenli biçimde sürdürülemiyor. Son kabul edilen ağa veya kaydedilmiş taslağa dönün.

**`MAT_COMPILE_FAILED`**

Malzeme derlemesi başarısız. Derleyici ayrıntılarını inceleyip ilgili malzemeyi yeniden deneyin.

**`MAT_IMPORT_MANIFEST_MISSING`**

İçe aktarılan dokuların meta verileri eksik. Dokuları çözün veya bildirimleriyle yeniden içe aktarın.

**`MAT_NO_TEXTURE_RESOURCES`**

Kullanılabilir doku kaynakları çözülemedi. İçe aktarmayı ve doku yollarını kontrol edin.

**`MAT_PUBLICATION_SEND_FAILED`**

Malzeme güncellemesi işleyiciye ulaşamadı. Düzenleyiciyi yeniden açıp tekrar deneyin.

**`MAT_PUBLICATION_STALE`**

Bu malzeme sonucunun yerine daha yenisi geldi; eski sonuç yok sayılır.

**`MAT_REQUIRED_TEXTURE_MISSING`**

Gerekli bir doku kullanılamıyor. Dosyayı geri yükleyin veya bağımlılığı yeniden çözün.

**`MAT_ROLE_ACK_TIMEOUT`**

İşleyici malzeme güncellemesini zamanında onaylamadı. İlgili malzemeyi yeniden deneyin ve yinelenen zaman aşımlarını bildirin.

**`MAT_ROLE_UPDATE_REJECTED`**

İşleyici malzeme güncellemesini reddetti. Tekrar denemeden önce reddetme ayrıntısını inceleyin.

**`PACKAGE_ATOMIC_COMMIT_FAILED`**

Hazırlanan paket yayımlanamadı. Yeniden denemeden önce hedefi, izinleri ve tam hatayı inceleyin.

**`PACKAGE_RESOURCE_REFERENCE_MISSING`**

Paket, bulunmayan bir kaynağa başvuruyor. Yeniden oluşturmadan önce bağımlılığı geri yükleyin.

**`RENDERER_GENERATION_RETIRED`**

Yanıt kullanımdan kaldırılmış bir işleyici örneğinden geldiği için yok sayılır.

**`RENDERER_PROCESS_UNAVAILABLE`**

İşleyici çalışmıyor veya erişilemiyor. Kabul edilen çalışmayı koruyup düzenleyiciyi yeniden açın.

**`VIEW_MODE_SEND_FAILED`**

Görünüm modu isteği işleyiciye ulaşamadı. Düzenleyiciyi yeniden açın.

**`VIEW_MODE_STALE_UPDATE`**

Görünüm modu yanıtı önceki bir duruma ait olduğu için yok sayılır.

**`WRITEBACK_EXACT_WRITER_REQUIRED`**

Gerekli tam çıktı yazıcısı kullanılamıyor. Desteklenen bir çıktı yolu kullanın; geri yazmayı zorlamayın.

**`WRITEBACK_OUTPUT_SIGNATURE_MISMATCH`**

Yeniden oluşturulan çıktı beklenen biçim imzasıyla eşleşmiyor. Durun ve başarısız çıktı kontrolünü bildirin.

**`WRITEBACK_PROVENANCE_MISSING`**

Geri yazma düzenlenmiş geometrinin kökenini doğrulayamıyor. Kabul edilen ağa ve eşleşen düzenlenebilir pakete dönün.

**`WRITEBACK_TOPOLOGY_UNSUPPORTED`**

Topoloji değişikliği bu çıktı yoluyla güvenli biçimde yazılamaz. Geri alın veya Free Edit kullanın.

</details>

<a id="errors-topology"></a>

<details>
<summary><strong>Topoloji ve köken</strong></summary>

Tam yeniden oluşturma, düzenlenen geometriyle özgün ağ arasında kanıtlanmış ilişki gerektirir. Bu ilişki, desteklenen düzen veya bayt koruma kontrolü başarısız olursa çıktı engellenir. Desteklenmeyen değişikliği geri alın veya özgün düzenlenebilir pakete dönün; tam oyun çıktısı yoksa harici düzenleme paketi için Free Edit kullanın. Köşe kimlikleri uydurmayın ve köken kontrollerini kaldırmayın. Bir PAC bölümü 65.535 köşeyle, desteklenen skinning satırı altı pozitif etkiyle sınırlıdır.

[Bu kodların iletileri ve kaynak dosyaları](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/tr/codes-topology.txt)

**`TOPOLOGY_BOUNDS_EXCEED_SOURCE`**

Yeniden oluşturulan geometri kaynak düzenin desteklenen sınırlarını aşıyor.

**`TOPOLOGY_CONTRACT_UNSUPPORTED`**

Topoloji sözleşmesinin sürümü veya yapısı desteklenmiyor.

**`TOPOLOGY_EMPTY_SUBMESH_UNSUPPORTED`**

Düzenleme bir alt ağı boş bırakacak; bu yeniden oluşturma yolu bunu yazamıyor.

**`TOPOLOGY_FACE_ORIGIN_INVALID`**

Çıktı yüzünün özgün yüzle geçerli bir eşlemesi yok.

**`TOPOLOGY_OPERATION_NOT_REBUILDABLE`**

Bu topoloji işlemi tam yazıcının desteklediği işlem kümesinin dışındadır.

**`TOPOLOGY_PAC_INDEX_LIMIT_EXCEEDED`**

Bölüm PAC köşe veya indis kapasitesini aşıyor.

**`TOPOLOGY_PROTECTED_BYTES_DIVERGE`**

Tam yazmanın koruması gereken baytlar beklenmedik biçimde değişti.

**`TOPOLOGY_PROVENANCE_REQUIRED`**

Düzenlemenin özgün geometriye ilişkin kullanılabilir köken bilgisi yok.

**`TOPOLOGY_REVISION_DISCONTINUOUS`**

Zincirlenmiş topoloji düzenlemeleri kesintisiz bir revizyon geçmişi oluşturmuyor.

**`TOPOLOGY_SKIN_INFLUENCE_CAPACITY_EXCEEDED`**

Türetilen köşe, desteklenen satırın saklayabileceğinden fazla kemik etkisi gerektiriyor.

**`TOPOLOGY_VERTEX_ORIGIN_INVALID`**

Çıktı köşesinin kaynak indisleri veya karışım ağırlıkları geçersiz.

</details>

<a id="errors-mesh_validation"></a>

<details>
<summary><strong>Ağ doğrulaması ve içe aktarma</strong></summary>

Bulgular ağ ayrıştırma, içe aktarma incelemesi, işlem doğrulaması ve dışa aktarma kontrollerinden gelir. Engelleyici bulgu ilgili yeniden oluşturmayı durdurur; uyarı ve farklar incelenmelidir. Belirtilen parçayı, yüzü, köşeyi, malzemeyi veya yardımcı dosyayı düzeltip yeniden doğrulayın. Eşleşen özgün dosyaları ve kimlik verilerini saklayın. Uyumsuz değiştirmeyi zorlamak yerine silinen yardımcı dosyaları geri yükleyin veya desteklenen düzenlemeyi kullanın. Değişmemiş geçerli girdi de hata veriyorsa raporda belirtin.

[Bu kodların iletileri ve kaynak dosyaları](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/tr/codes-mesh_validation.txt)

Yukarıdaki yönergenin kapsadığı kodlar: `BONE_DATA_CHANGED`, `EMPTY_MESH_ASSET`, `FALLBACK_SCAN_REBUILD_BLOCKED`, `INVALID_INDEX_RANGE`, `INVALID_VERTEX_POSITION`, `LOD_COUNT_CHANGED`, `MATERIAL_SLOT_COUNT_CHANGED`, `NORMAL_DATA_MISSING`, `RAW_VERTEX_RECORDS_CHANGED`, `SOURCE_INDEX_COUNT_CHANGED`, `SOURCE_INDEX_MAP_MISSING`, `SOURCE_VERTEX_MAP_MISSING`, `SOURCE_VERTEX_OFFSET_CHANGED`, `SUBMESH_COUNT_CHANGED`, `SUBMESH_INDEX_COUNT_CHANGED`, `SUBMESH_VERTEX_COUNT_CHANGED`, `TANGENT_DATA_MISSING`, `UNKNOWN_FIELDS_CHANGED`, `UNKNOWN_SECTIONS_CHANGED`, `UV_DATA_MISSING`, `VERTEX_STRIDE_CHANGED`, `bad_edit`, `bad_item_table`, `bad_layout`, `bad_model`, `bad_patch_table`, `bad_reference`, `bad_section`, `bad_type_table`, `blocked_edit_operation`, `bone_weight_row_mismatch`, `bounds_mismatch`, `cloth_guide.collapsed_triangles`, `cloth_guide.flat_triangles`, `cloth_guide.guide_limit`, `cloth_guide.invalid_influences`, `cloth_guide.layout`, `cloth_guide.needs_reduce_skinning`, `cloth_guide.non_manifold_edge`, `cloth_guide.nothing_left`, `cloth_guide.painted_lod_unused`, `cloth_guide.painted_no_source`, `cloth_guide.pins`, `cloth_guide.pins_misaligned`, `cloth_guide.reduced`, `cloth_guide.riding_pieces`, `cloth_guide.rule`, `cloth_guide.unheld_piece`, `degenerate_face`, `disallowed_edit_operation`, `duplicate_face`, `empty_mesh`, `empty_part`, `failed`, `inferred_parse_confidence`, `invalid_arguments`, `invalid_bone_index`, `invalid_bone_weight`, `invalid_face`, `invalid_face_index`, `invalid_operation_submesh`, `invalid_safe_skin_weight_row`, `invalid_vertex_position`, `large_scale_bounds`, `lod_count_changed`, `lod_identity_changed`, `lod_submesh_count_changed`, `malformed`, `material_slot_changed`, `material_slot_count_changed`, `material_slot_count_mismatch`, `mesh_edit_dotnet_save_failed`, `missing-sidecars`, `missing-uvs`, `missing_edit_operation`, `missing_edit_operations`, `missing_material_slot`, `missing_normals`, `missing_referenced_texture`, `missing_skeleton_metadata`, `missing_tangents`, `missing_texture_reference`, `no_op_roundtrip_not_passed`, `no_op_roundtrip_tolerant_differences`, `no_op_roundtrip_unexpected_differences`, `nonzero_padding`, `not_built`, `not_found`, `operation_source_map_invalid`, `operation_source_map_missing`, `operation_vertex_count_mismatch`, `original-sidecar-baseline-missing`, `paired-pamlod-restored`, `part_has_no_faces`, `preserved_unnormalized_bone_weights`, `refused`, `selected-sidecar-no-bindings`, `sidecar-binding-targets-changed`, `sidecar-bindings-added`, `sidecar-bindings-missing`, `sidecar_material_name_changed`, `sidecar_texture_path_changed`, `sidecar_warning`, `skin_weight_layout_unproven`, `skin_weight_operation_requires_exact_pac`, `skin_weight_palette_changed`, `skin_weight_protected_influences_present`, `skin_weight_source_map_changed`, `skin_weight_source_offsets_changed`, `skin_weight_topology_changed`, `skinning_count_mismatch`, `skinning_data_changed`, `source_index_count_changed`, `source_vertex_map_invalid`, `source_vertex_map_missing`, `source_vertex_offsets_changed`, `submesh-count-drift`, `submesh_index_count_changed`, `submesh_vertex_count_changed`, `supplemental-targets-restored`, `tangent_count_mismatch`, `texture_reference_changed`, `too_large`, `too_many_bone_influences`, `topology_operation_contract_unsupported`, `topology_operation_metadata_missing`, `topology_operation_provenance_missing`, `unknown_fields_changed`, `unknown_parse_confidence`, `unknown_sections_changed`, `unknown_tool`, `unmapped-sidecar-targets`, `unnormalized_bone_weights`, `unproven_edit`, `unproven_layout`, `unproven_type`, `unreached_items`, `unsafe_parse_confidence`, `unsupported_edit_operation`, `unsupported_mesh_format`, `unsupported_operation_lod`, `unsupported_sdk`, `unsupported_{mesh_format}_topology_change`, `untracked_edit_channel`, `uv_count_mismatch`, `verification_failed`, `vertex_stride_changed`, `zero_scale_bounds`, `{code}_blocks_rebuild`

</details>

<a id="errors-panels"></a>

<details>
<summary><strong>Ağ özetleri ve kurtarma</strong></summary>

Panel güncel özet veya doğrulama sonucu sağlayamıyor. Eski Python görüntüsü güncel yerel ağ gibi sunulmamalıdır. Etkin düzenlemenin bitmesini bekleyin, ağı yeniden seçip raporu yenileyin. Sorun sürerse son kabul edilen taslağı açıp hatayı bildirin. Eksik özet başarılı doğrulama değildir.

[Bu kodların iletileri ve kaynak dosyaları](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/tr/codes-panels.txt)

Yukarıdaki yönergenin kapsadığı kodlar: `mesh_editor_ui_state_invariant_failed`, `native_compare_snapshot_unavailable`, `native_skeleton_snapshot_unavailable`, `native_uv_snapshot_unavailable`, `native_workspace_snapshot_unavailable`, `rebuild_cancelled`, `rebuild_worker_failed`, `unexpected_{panel_name.value}_summary_failure`, `validation_worker_failed`, `{panel_name.value}_provider_unavailable`

</details>

<a id="errors-new_item"></a>

<details>
<summary><strong>Yeni Öğe Oluştur doğrulaması</strong></summary>

Kodlar öğe tanımından ve düzenleme kurallarından gelir. Belirtilen alan veya adım düzeltilecek yeri gösterir; hatalar planı veya çıktıyı engeller, uyarılar deneysel ya da olağandışı seçimleri açıklar. Aralıkları, kimlikleri ve gerekli adları düzeltin, öğe başvurularını yükleyin, uyumlu kayıtları seçin ve planı yenilemeden önce bekleyen yerleşim veya efektleri uygulayın. Eksik başvuru, şablonun veya oyun verisinin değiştiğini gösterebilir. Ham kimlikleri tahmin etmeyin.

[Bu kodların iletileri ve kaynak dosyaları](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/tr/codes-new_item.txt)

Yukarıdaki yönergenin kapsadığı kodlar: `authoring.invalid`, `body_visibility.invalid`, `bonuses.levels`, `bonuses.range`, `buy_price.duplicate`, `buy_price.level`, `buy_price.not_in_template`, `buy_price.range`, `desc_key.needed`, `desc_key.same_as_name`, `effect.emitters.invalid`, `effect.layer.invalid`, `effect.layers.limit`, `effect.look.color`, `effect.look.unproven`, `effect.look.{name}`, `effect.offset`, `effect.rotation`, `effect.scale`, `effect.shape`, `effect.unknown`, `effect.unproven`, `enhancement.own_unproven`, `enhancement.shared`, `glow.invalid`, `icon.generated_for_template_model`, `internal_name.empty`, `internal_name.same_as_template`, `internal_name.shape`, `internal_name.taken`, `item_behavior.invalid`, `item_definition.invalid`, `item_groups.ignored`, `item_groups.unknown`, `item_inventory.invalid`, `item_key.range`, `item_key.taken`, `item_property.range`, `item_settings.invalid`, `item_settings.use_model`, `item_stats.invalid`, `max_stack.range`, `model_placement_not_applied`, `names.empty`, `names.english_missing`, `names.language_unknown`, `placement.insert_unsupported`, `placement.none`, `placement.old_item_missing`, `placement.old_item_not_in_store`, `placement.price`, `placement.price_ignored`, `placement.price_missing`, `placement.stock_count`, `placement.store_missing`, `placement.store_unknown`, `placement.swap_not_for_dmm`, `price.duplicate`, `price.not_in_template`, `price.range`, `recipes.inputs`, `recipes.keys`, `recipes.outputs`, `rewards.route`, `shader_controls.invalid`, `slots.capacity`, `slots.experimental`, `slots.no_stat_block`, `slots.range`, `slots.too_many`, `slots.unknown_material`, `sockets.no_stat_block`, `sockets.not_gear`, `sockets.range`, `sockets.too_many`, `sockets.unknown_item`, `sockets.unproven`, `stat.duplicate`, `stat.level`, `stat.not_in_template`, `stat.range`, `stat.unknown_status`, `stem.same_as_template`, `stem.shape`, `stem.taken`, `stem.unused`, `surface_settings.invalid`, `template.mismatch`, `template.missing`, `template.no_owned_stems`, `template.no_stat_block`, `template.not_equipment`, `template.placement`, `template.unknown`, `translucency.invalid`, `variant.dye`, `variant.glow`, `variant.material`, `variant.placement`, `variant.translucency`, `variant_placement_not_applied`, `{field_name}.shape`, `{field_name}.taken`, `{field_name}.unconventional`

</details>

<a id="errors-dds"></a>

<details>
<summary><strong>DDS doku incelemesi</strong></summary>

Kontroller doku kullanımı veya dışa aktarımı öncesi DDS başlığını, biçimi, boyutları, mipmap'leri ve veriyi inceler. Ölümcül bulgular güvensiz veriyi reddeder. Özgün dokuyu desteklenen biçimde tam mipmap zinciriyle yeniden aktarın; kesilmiş dosyaları ve boş alanı kontrol edin. Teknik haritaları koruyun. Geçerli veri veya gerekli PATHC kaydı gibi bilgiler biçimi açıklar; bozulma bildirimi değildir.

[Bu kodların iletileri ve kaynak dosyaları](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/tr/codes-dds.txt)

Yukarıdaki yönergenin kapsadığı kodlar: `bad_dimensions`, `bad_header_size`, `bad_magic`, `bad_pixel_format_size`, `depth_zero`, `dx10_header_too_short`, `effective_last4`, `header_too_short`, `last4_mismatch`, `mip_count_zero`, `missing_mips`, `non_power_of_two_dims`, `overlay_patched`, `payload_size_valid`, `payload_truncated`, `requires_pathc`, `unknown_alpha_layout`, `unknown_dxgi_format`, `unknown_fourcc`, `unknown_luminance_layout`, `unknown_pixel_format_flags`, `unknown_rgb_layout`

</details>

<a id="errors-materials"></a>

<details>
<summary><strong>Malzemeler ve doku bağlantıları</strong></summary>

Tanılar içe aktarılan malzeme incelemesinden, önizleme sentezinden ve paket malzemesi kontrollerinden gelir. Eksik dosyalar, yanlış doku rolleri, desteklenmeyen gölgelendirici özellikleri veya değişmiş yardımcı dosyalar neden olabilir. Doğru dokuları yeniden bağlayın; alfa, renk uzayı, normal haritaları ve paketlenmiş kanalları kontrol edin. Sentez veya yedek yol bilgileri önizleme kararlarını açıklar; oyun modunun bozuk olduğunu kanıtlamaz. Malzemeyi ve dışa aktarılan bağımlılıkları inceleyin; başarılı önizleme oyun uyumluluğu değildir.

[Bu kodların iletileri ve kaynak dosyaları](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/tr/codes-materials.txt)

Yukarıdaki yönergenin kapsadığı kodlar: `base_texture_used_as_emissive`, `compiler_failed`, `compiler_fallback`, `compiler_manifest_invalid`, `compiler_owner_conservation_failed`, `generated_base_luminance_capped`, `generated_channel_encode_failed`, `generated_channel_missing`, `generated_channel_outside_owned_root`, `inspection_failed`, `material_synthesis_budget_exceeded`, `material_synthesis_fallback`, `missing_payload`, `multi_role_texture_binding`, `neutral_metal_base_synthesized`, `no_reliable_full_base_albedo`, `normal_format_not_bc5`, `normal_srgb_format`, `normal_y_policy`, `normal_y_policy_unconfirmed`, `source_alpha_from_texture_channel`, `source_alpha_intent_without_opacity_evidence`, `source_alpha_without_opacity_texture`, `source_base_texture_bound_as_emissive`, `source_base_texture_bound_as_normal`, `source_emissive_scalar_no_texture`, `source_legacy_fixed_function_workflow`, `source_material_response_texture_bound_as_base`, `source_missing_base_color`, `source_missing_emissive`, `source_missing_metalness`, `source_missing_roughness`, `source_missing_roughness_metalness`, `source_missing_{channel}`, `source_packed_a_channel_technical`, `source_spec_gloss_derived_material_channels`, `source_spec_gloss_texture_as_base_color`, `source_spec_gloss_texture_bound_as_base`, `source_vertex_alpha_opacity`, `source_vertex_color_present`, `technical_slot_srgb_format`, `texture_bound_to_visible_and_technical_roles`, `texturelayer_kept_masked`, `uncompressed_channel_order`, `visible_color_linear_format_review`, `visible_color_technical_format`

</details>

<a id="errors-independent"></a>

<details>
<summary><strong>Bağımsız öğeler ve kayıt kanıtları</strong></summary>

Bunlar deneysel bağımsız öğeler için yalıtım ve kanıt tanılarıdır. Paylaşılan dosyaları, bağımlılıkları veya değişmiş ya da eksik oturum kanıtlarını açıklar; kayıt güvenliğini kanıtlamaz. Tutarlı paket seçimini ve eşleşen makbuzu geri yükleyin, doğrulanmış yedekleri saklayın ve belgelenmiş kurtarma yolunu izleyin. Uyumsuzluğu gizlemek için makbuzu değiştirmeyin veya yalnızca bilgi koduna dayanarak kayıt içinden öğe silmeyin.

[Bu kodların iletileri ve kaynak dosyaları](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/tr/codes-independent.txt)

Yukarıdaki yönergenin kapsadığı kodlar: `borrowed-contribution-resources`, `existing-content-edits`, `no-new-item`, `package-dependency`, `shared-file-composition`, `shared-integration`, `unverified-resource-assessment`, `unverified-resource-boundaries`

</details>

<a id="errors-capture"></a>

<details>
<summary><strong>Yakalama ve karşılaştırma tanıları</strong></summary>

Bu kimlikler yakalama ve karşılaştırma araçlarından gelir. Bazıları başarıyı, diğerleri erişilemeyen veya referanstan farklı pencere, görüntü ya da karşılaştırmayı bildirir. Hedef pencereyi, odağı, yakalama izinlerini ve eşleşen referans koşullarını kontrol edin. Renk ve parlaklık farkları inceleme ipuçlarıdır; otomatik düzeltme veya oyun doğruluğu kanıtı değildir. Özgün görüntüyü ve tanı ayrıntılarını koruyun.

[Bu kodların iletileri ve kaynak dosyaları](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/tr/codes-capture.txt)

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

CDMW `0.12.0-alpha.7` · `3493a3deeb33`
