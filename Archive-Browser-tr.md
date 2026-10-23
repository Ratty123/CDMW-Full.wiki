# Arşiv Tarayıcısı

[⌂ Ana Sayfa](https://github.com/Ratty123/CDMW-Full/wiki/Home-tr) · [☰ Dokümantasyon Dizini](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-tr) · [🌐 Dil](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<details>
<summary>Dokümantasyon Dizini</summary>

- [Arşiv Tarayıcısı](#archive_browser)
- [Arşiv Tarayıcı Kılavuzları](#archive_guides)

</details>

<a id="archive_browser"></a>

## Arşiv Tarayıcısı

**Arşiv Tarayıcısı** Crimson Desert paket verileri için uygulama içi inceleme yüzeyidir. Arşivlere düz veya ağaç görünümünde göz atabilir, desteklenen birçok formatın ön izlemesini doğrudan yapabilir, dosyaları çıkarabilir ve desteklenen iş akışları için oyun arşivlerine yama yapabilir veya onay ve yedekleme desteğiyle moda hazır gevşek çıktılar yazabilir.

> [!WARNING]
> **İlk tarama notu:** ayarla **Ayarlar > Yollar > Arşiv Konumları > Oyun / Paket** test edin. İsteğe bağlı genel sepet indeksleme uzun zaman alabilir çünkü ters doku bağlantıları oluşturmak için birçok malzeme sepetini okur. Etkinleştirirseniz tamamlanmasına izin verin; çalışan sayısı ve önbellek davranışı **Ayarlar > Performans**.

| Alan | Ne işe yarar | Tipik eylemler |
| --- | --- | --- |
| Dosyaları Arşivle | Paket girişlerinin göz atılabilir dizini. | Filtreleyin, sütunları sıralayın, sütunları yeniden boyutlandırın, Düz/Klasörler/Kategoriler arasında geçiş yapın, seçin dosya veya klasörleri açın ve okuyun **Eyalet** etkin mod/orijinal/gölgeli kopya durumu için sütun. |
| Önizleme | Seçilen varlığa hızlı bakış. | Resimleri, renk kodlu metni/XML/HKX özetlerini, ikili özetleri, ses/videoyu, 3D modelleri ve sepetten türetilmiş materyal bağlamı. |
| Varlık Ailesi | Seçilen varlık için isteğe bağlı bağlantı haritası. | Tıklayın **Varlık Ailesi** dokular, malzeme sepetleri, iskeletler, animasyonlar, meta veriler, paketlerden oluşan ilişki listesini yüklemek veya gizlemek için, başlangıç önizleme genişliğini azaltmadan çözünürlük durumu ve kullanım sayıları. |
| Ayrıntılar | Yapılandırılmış meta veriler ve tanılama. | Boyutları, sıkıştırmayı, paket etiketlerini, dizeleri, içe aktarma özetlerini, önizleme teşhislerini ve uyarıları kontrol edin. |
| Öğe Bulucu | Öğe bilgileri, yerelleştirme, simgeler ve arşiv ilişkileriyle desteklenen görsel öğe arama. | Öğe adına/kategorisine göre arama yapın, simgelere göz atın, arşiv girişlerine geri dönün ve çözümlenen öğe varlıklarından bir yerleşim kaynağı seçin. |
| Mesh Eylemleri | İnceleme, dışa aktarma ve doğrudan ağ oluşturma. | Mesh Düzenleyici'de açın, OBJ/FBX ve bağımlılıklarını dışa aktarın, referansları inceleyin ve ilgisiz HKX/yerleştirme iş akışlarını ayrı tutun. |
| Yerleştirme ve Animasyonlar | Ekipman yerleştirme ve animasyon incelemesi. | Yazma'dan ayrılmış çalışma alanını açın. HKX eylemleri, Araçlar ve dosya bağlamı menülerinde geçici olarak yer almıyor; salt okunur inceleme kullanılabilir durumda kalır. |

- Paket köklerini tarayın ve keşfedilen arşiv dizinini yerel olarak önbelleğe alın.
- Yol, paket, klasör, olası rol, boyut ve önizlenebilirliğe göre filtreleyin, ardından gerektiğinde düz ve ağaç tarama arasında geçiş yapın.
- Kullanın: **Eyalet** DMM gibi mod yöneticilerinin kopyalarını anlamak için sütun: etkin mod satırları orijinalleri geçersiz kılar, gölgeli satırlar mevcut ancak etkin yük değil ve modla eklenen satırların orijinal karşılığı yoktur.
- Desteklenen DDS/resimleri, metin benzeri dosyaları, yapılandırılmış varlıkları önizleyin: `.app_xml`, `.prefabdata_xml`, `.prefab`, `.levelinfo`, `.palevel`, `.roadsector`, `.road`, `.nav`, `.pabc`, `.pabv`, `.pabgb`, `.pabgh`, HKX/Havok özetleri, ses/video ve model öğeleri gibi `.pam`, `.pamlod`, ve `.pac`.
- Seçilen veya filtrelenen içeriği gevşek klasörlere çıkarın.
- Kullanın **Öğe Bulucu** bir ad/kategori/simge ham yoldan daha iyi bir başlangıç ​​noktası olduğunda; zırh ve at teçhizatı kategorileri, mümkün olduğunda öğe adlarından, kimliklerden ve oyun meta verilerinden çıkarılır.
- Kullanın **Gövde ve Yüz Bulucu** ile yaratıklar ve binekler dahil karakter modellerini ve görünüm çeşitlerini, küçük resimler ve bağımsız etkileşimli önizlemeyle inceleyin.
- Referans verilen model dokularını inceleyin, desteklenen ağları bağımlılıklarıyla birlikte OBJ/FBX olarak dışa aktarın veya birini doğrudan Mesh Düzenleyici'de açın. Değiştirme/içe aktarma önizlemesi, takas, malzeme düzenleme ve doku aracı aktarımları Arşiv Tarayıcısı ağ eylemleri değildir.
- Kullanın [Yerleştirme ve Animasyonlar](https://github.com/Ratty123/CDMW-Full/wiki/Placement-and-Animations-tr#placement_studio) desteklenen donanım yerleşimini, yuvaları ve animasyon değiştirmelerini incelemek için.
- Burada düzenlemeden DDS girdilerini inceleyin ve çıkarın, desteklenen ses girdilerini yamalayın ve desteklenen doku dışı yama işlemleriyle oluşturulan yedekleri geri yükleyin.
- Düzenleme, renk değiştirme, çözünürlük artırma ve değiştirme incelemesi için Dokular’ı kullanın.

Her arşiv biçimi düzenlenemez. Göz atma ve önizleme desteği, yama desteğinden daha kapsamlıdır; bu nedenle, seçilen giriş için şu anda nelerin mevcut olduğunu görmek için önizlemenin yanındaki görünür eylemleri kullanın.

<a id="archive_guides"></a>

## Arşiv Tarayıcı Kılavuzları

### Paketleri tarayın

1. Paket kökünü şurada ayarlayın **Ayarlar > Yollar > Arşiv Konumları**. Bu, oyun arşiv dosyalarını içeren Crimson Desert klasörü veya paket kökü olmalıdır.
1. Tıklayın **Tara**. Paket dosyaları değişmediyse yinelenen taramalarda önbelleğe alınmış sonucu kullanın.
1. Geniş arama yaparken düz görünümü, klasörleri takip ederken ağaç görünümünü kullanın.

> [!NOTE]
> **Bir şeyleri hızlı bir şekilde bulma:** öğe adı dizini mevcut olduğunda ana arama yolları, temel adları ve bağlı öğe/yerelleştirme takma adlarını kontrol eder. **Öğe Adı** mevcut olduğunda doğrudan ItemInfo/modele-yerelleştirme karma adını gösterir, aksi takdirde en iyi ilgili model ailesi, simge, doku veya sepet adını gösterir. Adın tam mı yoksa türetilmiş mi olduğunu görmek için hücrenin üzerine gelin; Çıkarılan ad, seçilen dosyanın o öğe olduğunun kanıtı değil, gezinme kanıtıdır.

### Yararlı dosyalar bulun

- Yol parçalarına, pakete, dosya uzantısına, role, boyuta ve önizlenebilirliğe göre filtreleyin.
- İstedikleriniz için dahil etme filtrelerini, gürültülü aileler için hariç tutma filtrelerini kullanın.
- Kafesler ve sepetler için tıklayın **Varlık Ailesi** ilgili dokuları, XML'i, malzeme sepetlerini, iskeletleri ve meta verileri yalnızca gerektiğinde yüklemek için.
- Kullanın **Öğe Bulucu** arşiv yolu bilinmediğinde ad/ikon/kategori tabanlı arama için.

### Gövde ve yüz bulma

Taramadan sonra açın **Gövde ve Yüz Bulucu**. Seçin **Gövdeler** veya **Yüzler**, ardından **Benzersiz varlıklar** veya **Görünüm çeşitleri**. Ad, kimlik veya yol arayın; bileşen, aile ve çözümleme filtreleriyle sonuçları daraltın.

**Kullananlar / Bileşenler** paylaşılan ağları ve görünümleri birbirine bağlar. **Tam dosyaları göster** veya **İlgili dosyaları göster** seçimi çıkarma veya dışa aktarma için Arşiv Tarayıcısı'na gönderir. Küçük resimler gezinirken yüklenir.

**Temel görünüm** desteklenen bağlamı uygular; tüm özelleştirmeler yeniden oluşturulmaz. **Dokular kullanılamıyor** yalnızca geometri önizlemesini belirtir. Gömülü yüzler kendi gövdelerini kullanır; çözümlenemeyen modeller kaynak kanıtlarıyla listelenir. Arşivleri yeniledikten sonra bulucuyu yeniden açın.

| Hedef | Kullanın | Notlar |
| --- | --- | --- |
| Bir karakter veya öğe modeli bulun | Dosya köküne, klasöre veya oyun içi adına göre arama yapın; **Öğe Adı** mevcut olduğunda sütun. | Araç ipucu, ikinci bir tablo sütununu güvenle harcamadan doğrudan adları ve çıkarımlı gezinme kanıtlarını tanımlar. |
| Hangi kopyanın etkin olduğunu söyleyin | Salt okunur **Eyalet** sütun. | **Aktif mod** şu anda orijinal üzerinden kazanan yedek veridir; **Gölgeli orijinal** veya **Gölgeli mod** aynı sanal yola sahip başka bir satırın önceliğe sahip olduğu anlamına gelir. |
| Bir model tarafından kullanılan dokuları bulun | Modeli seçip tıklayın **Varlık Ailesi**. | Çözüldü, uygulamanın bir arşiv girişi bulduğu anlamına gelir; kısmi, meta verilerin mevcut olduğu ancak bazı doku kod çözme veya arşiv verilerinin eksik olduğu anlamına gelir. |
| Ekipman yerleşimini gözden geçirin | Açık **Yerleştirme ve Animasyonlar**. | Hedefi ve değiştirmeyi hazırlayın, yerleşimlerini ve animasyonlarını karşılaştırın, ardından dışa aktarmadan önce dosyaların tamamını inceleyin. |
| Maddi değerleri bulun | Gevşek `.pac_xml`, `.pam_xml`, `.pamlod_xml`veya `.pami` yardımcı öğeler. | Ek dosyayı ve Varlık Ailesini salt okunur bağlam olarak inceleyin. Mesh Düzenleyici, malzeme bağımlılıkları kayıtlı olan desteklenen parçalar için deneysel Parıltı, Yarı Saydamlık ve Gölgelendirici deneyleri sunar. |
| Seçilen bir dosyayı anlayın | Açık **Ayrıntılar**. | Ayrıntılar arasında paket, ham/depolanmış boyut, sıkıştırma, ön izleme tanılamaları, okunabilirlik bulunur dizeler ve içe aktarma özetleri. |

### Modlanmış kopyalar ve etkin satırlar

- Orijinal ve modlanmış paketler aynı sanal yolu içerdiğinde, tarayıcı her iki satırı da görünür tutar, böylece tam olarak neyin mevcut olduğunu inceleyebilirsiniz.
- **Aktif mod** ve **Etkin orijinal** o sanal yol için şu anda kazanan satırı işaretler. **Gölgelenmiş** satırlar daha düşük önceliklidir. **Mod eklendi** dosyanın yalnızca mod paketinde mevcut olduğu anlamına gelir.
- Dosyaları çıkarmadan veya değiştirmeden önce bunu kullanın, böylece orijinal oyun verilerine mi yoksa DMM/mod yöneticisi değişimine mi baktığınızı bilirsiniz.

### Çıkartın veya devredin

- **Seçileni Dışa Aktar** az sayıda dosya için en güvenli yoldur.
- **Tümünü Dışa Aktar** 'de yaşar veya filtrenin tam olarak beklediğinizle eşleştiğini doğruladıktan sonra filtrelenmiş çıkarma kullanışlıdır.
- Gerektiğinde desteklenen DDS/görüntüleri çıkarın, ardından özel doku aracını doğrudan açın. Arşiv Tarayıcısı, doku işlemeyi normal işlem yüzeyinin dışında tutar.

Arşiv yaması kasıtlı olarak normal taramadan ayrıdır. Yama eylemleri yalnızca desteklenen biçimler için görünür ve açık onayın yanı sıra mümkün olduğunda yedekleme/geri yüklemeyi kullanır.

### Referanslar

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/archive_browser/README.md)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-zh-Hant)
