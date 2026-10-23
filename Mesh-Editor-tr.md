# Mesh Düzenleyici

[⌂ Ana Sayfa](https://github.com/Ratty123/CDMW-Full/wiki/Home-tr) · [☰ Dokümantasyon Dizini](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-tr) · [🌐 Dil](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<details>
<summary>Dokümantasyon Dizini</summary>

- [Bir mesh aç ve düzenle](#mesh_editor-1)
- [Parçalar](#mesh_editor-2)
- [Değiştirme modeli içe aktarma](#mesh_editor-3)
- [Malzeme deneyleri](#mesh_editor-4)
- [Köşe Parametreleri](#mesh_editor-5)
- [Oluşturulmuş kumaş profilleri](#mesh_editor-6)
- [Saç Araçları (Deneysel)](#mesh_editor-7)
- [Donanım ve Ağırlıklar](#mesh_editor-8)
- [Biçimlendirme ve uyarlama](#mesh_editor-9)
- [Mesh Düzenlemeyi Bitir](#mesh_editor-10)
- [Taslaklar](#mesh_editor-11)
- [Mesh dosyasını dışa aktar](#mesh_editor-12)
- [Mod Oluştur](#mesh_editor-13)

</details>

<a id="mesh_editor"></a>

**Mesh Düzenleyici** Gömülü Rust/D3D12 düzenleyicide desteklenen arşivi veya yerel ağları açar. Eksik veya uyumsuz bir yardımcı, düzenlemeyi engeller ve Yeniden Dene seçeneğini sunar.

<a id="mesh_editor-1"></a>

## Bir mesh aç ve düzenle

- Desteklenen bir PAC, PAM veya PAMLOD için Mesh Düzenleyicide Aç'ı seçin. İçe aktarılan geometri, mevcut Free Edit rotasını kullanır.
- Etkin olduklarında seçim, dönüşümler, fırçalar, topoloji, temizleme, normaller, UV'ler, katmanlar ve Morph & Refit araçlarını kullanın. Devre dışı olan her denetim sınırını açıklar.
- Exact Game Asset, korumalı kaynak kayıtlarını korur. Free Edit, yeni doğrulanmış bir çıktı için desteklenen geometri değişikliklerine izin verir.
- Düzenlemeler ve Geri Al/Yinele, Finish Edit Mesh doğrulayıp sonucu yayınlayana kadar yalıtılmış bir oturumda kalır. Değiştirilen revizyonu dışa aktarmadan önce doğrulamayı tekrar çalıştırın.

Düzenleme yapmadan gezinmek için Orbit kullanın: sağ düğmeyle sürüklemek döndürür, orta düğmeyle sürüklemek kaydırır, tekerlek yakınlaştırır veya uzaklaştırır. Fit tüm mesh’i, Frame Selected seçimi kadraja alır. Solid (Textured) çözümlenmiş malzemeler gerektirir. Solid + Wire, X-Ray, Normals, Bounds ve Bones inceleme görünümleri sunar.

<a id="mesh_editor-2"></a>

## Parçalar

Görüntüle, geometriyi yalnızca önizlemede gizler; Mod veya Dahil et çıktıya dahil etmeyi denetler. Hazırlanan sonucu Çıktı Önizlemesi ile inceleyin. Örgü adaları, bir parça içindeki bağlantısız bileşenlerle çalışır. Desteklenmeyen düşük LOD eşlemeleri, hangi üçgenlerin kaybolacağını tahmin etmek yerine dışlamayı engeller.

<a id="mesh_editor-3"></a>

## Değiştirme modeli içe aktarma

Arşivdeki tüm ağı veya seçili parçaları değiştirmek için Import Replacement... kullanın. İçe aktarılan her parçayı eşleştirin, ardından özgün malzemeleri ya da içe aktarılan malzeme ve dokuları seçin.

İçe aktarılan modeller çözümlenmiş boyut ve konumlarını korur. Fit to Original isteğe bağlıdır; Reset Placement içe aktarma konumunu geri yükler. Mod, görünümdeki gizlemeden bağımsız olarak dışa aktarılacak parçaları belirler.

Nötr görünümlü ağlar Deneysel uyarısını gösterir; içe aktarma ve moda dahil etme, ek bir etkinleştirme düğmesi olmadan kullanılabilir. Oyundaki konum, ölçek veya animasyon yanlış olabilir. İçe aktarılan modeller konumlarını korur; dışa aktarım, aktarılan kemik ağırlıklarını kullanarak nötr görüntüleme dönüşümünü tersine çevirir. Geçersiz geometri ve eksik bağımlılıklar çıktıyı engellemeye devam eder.

Output Preview hazırlanan sonucu gösterir. Düzenlemeyi bitirin, doğrulayın ve gerekli eşlik eden dosyaları eklemek için Build Mod kullanın. Taslaklar geometriyi, dahil edilen parçaları, malzemeleri ve yerleşimi korur.

Aynı anda uygun bir PAC, PAM veya PAMLOD dosyası değiştirilebilir. Önce etkin Morph & Refit bağlarını kaldırın; desteklenmeyen yapılar veya eksik bağımlılıklar Apply işlemini engeller.

<a id="mesh_editor-4"></a>

## Malzeme deneyleri

Parçaları seçip Müfettiş içindeki ayrı başlıkları altında Parıltı, Translucency veya Gölgelendirici deneyleri bölümünü açın. Malzeme düzenlerken Parçalar kapalı kalabilir. Örgü adaları, Parçalar içinde başlangıçta kapalıdır. Desteklenen seçenekler yakalanan kaynak gölgelendiriciye ve malzeme bağımlılıklarına bağlıdır. Apply düzenlemeyi hazırlar; Restore ve Undo/Redo önceki ayarları geri getirir. Tamamlayın, doğrulayın ve malzeme yardımcı dosyalarını eklemek için Mod Oluştur kullanın.

Aynı malzeme kapsayıcısını paylaşan parçaların ayarları eşleşmelidir. Başka bir deney seçmeden önce uyumsuz geçersiz kılmaları geri yükleyin. Önizlemeler oyun gölgelendiricilerini yaklaşık gösterir; kırılma, aydınlatma ve animasyon oyunda farklı olabilir.

<a id="mesh_editor-5"></a>

## Köşe Parametreleri

Ağ Verileri > Köşe Parametreleri yolunu açın ve köşe, kenar, yüz veya parçaları seçin. Konum, UV Koordinatları, Normaller ve Kaplama Ağırlıklarını inceleyin; desteklenen değişiklikleri girin, ardından toplu işlemi tek bir Geri Al adımı olarak kaydetmek için Uygula'yı seçin. Vazgeç, bekleyen girdileri temizler.

Düzenleme; biçime, LOD'a, kaynak eşlemesine ve çıktı desteğine bağlıdır. Desteklenmeyen kanallar salt okunur kalır; reddedilen toplu işlem hiçbir köşeyi değiştirmez. UV1 ve köşe renkleri düzenlenemez. Kaplama ağırlıklarını düzenlemek için desteklenen bir Tam PAC LOD0 düzeni ve çözümlenmiş kemik paleti gerekir; ayrı Rig & Weights aracı gizli kalır.

<a id="mesh_editor-6"></a>

## Oluşturulmuş kumaş profilleri

Ağ Verileri > Kumaş > Oluşturulmuş kumaş profili yolunu açın ve kayıtlı bir varyant seçin. Profili önizlemede kullan, desteklenen başlangıç değerlerini yükler; önizleme kaydırıcıları modu değiştirmez.

Mod için profili düzenle altında ortak atama grubunu ve kaynak profili seçin, ardından geçersiz kılınacak ham değerleri işaretleyin. Profil düzenlemesini uygula ve Profil atamasını geri yükle, Geri Al/Yinele'yi destekler. Bitir ve Mod Oluştur; kopyalanan profili, kataloğu ve ek dosya atamasını dahil eder. Tek bir PAC dışa aktarımı bu yardımcı dosyaları içeremez.

Etkin oyun varyantı kendiliğinden belirlenmez. Profil düzenlemeleri kumaş kılavuzları veya kemik bağları oluşturmaz; önizleme hareketi oyundaki davranışı kanıtlamaz.

<a id="mesh_editor-7"></a>

## Saç Araçları (Deneysel)

Kliff, Damiane ve Oongka için saç araçları deneyseldir. Oluştur, boş bir referans saç derisiyle başlar; Düzenle, mevcut bir saç stilini yükler. Saç ve hareket oyun içinde test edilmemiştir ve doğru çalışmayabilir.

Draw; Freehand, Straight, Arc ve Circle seçeneklerini sunar. Şekli kontrol etmek için Stroke smoothing, Bend, Follow scalp ve Move reach kullanın. Ctrl, çarpışma etkin kalırken geçici olarak saç derisinden uzakta çizim yapmanızı sağlar.

<a id="mesh_editor-8"></a>

## Donanım ve Ağırlıklar

Rig & Weights araç çubuğunda geçici olarak gizlenmiştir. Uygulaması korunmaktadır.

<a id="mesh_editor-9"></a>

## Biçimlendirme ve uyarlama

Mevcut bir eşya için Orijinali Değiştir ile başlayın. Sürücü gövdeyi yükleyin veya atayın, giysileri yükleyin, parçalarını seçip bağlayın. Manşetlerde, koltuk altlarında, kemerlerde ve ince süslerde uyumu inceleyin. Sıfırla önizlemeyi bırakır; Fırında pişirmek sonucu korur. Refit iskeleti veya animasyonu değil, geometriyi değiştirir.

Fit to body, bağlı tüm giysileri Surface modunda %100 yoğunlukla ve en az %0.1 açıklıkla önizler. Gövde sürgüsü gerekmez. Reset önizlemeyi atar; Bake korur.

Büyük uyarlamalar ve gövde sürgüsü değişiklikleri 90 saniyeye kadar sürebilir. Bake işleminden önce manşetleri, koltuk altlarını, kemerleri ve ince süsleri inceleyin; karmaşık kıvrımlar hâlâ elle düzeltme gerektirebilir. Yeniden uyarlamadan önce kötü bir Bake işlemini geri alın veya özgün ağları yeniden yükleyin.

Parçaları uydurup kaldırırken güvenilir sıra şöyledir: uydur, incele, Fırında pişirmek, Mesh Düzenlemeyi Bitir, ardından Start next edit pass. İstenmeyen parçaları sonraki geçişte dışlayıp modu oluşturun. Desteklenmeyen topoloji yeniden açıldıktan sonra da desteklenmez. Gövde ve giysi çıktıları ayrı özgün arşiv yollarını korur.

<a id="mesh_editor-10"></a>

## Mesh Düzenlemeyi Bitir

> [!IMPORTANT]
> Finish, doğrulanmış bir revizyonu CDMW'ye kabul eder. Mod klasörü yazmaz, katman kurmaz ve kurtarılabilir bir taslağın kaydedildiğini garanti etmez. Mod Oluştur, başka bir düzenleme revizyonu değiştirene kadar bu doğrulamayı kullanabilir. Ücretsiz Düzenleme kendi paket dışa aktarma yolunu kullanır.

Resume current edit, özgün kaynağı referans alarak kabul edilen çalışma oturumunu sürdürür. Start next edit pass, kabul edilen oyun verilerini yeni bir temel olarak yeniden oluşturur. Add to Archive Browser, geçerli uygulama oturumu için Edited results hazırlar; bu kayıtlar CDMW yeniden başlatıldığında korunmaz.

<a id="mesh_editor-11"></a>

## Taslaklar

Taslak kurtarma, ilişkili bir proje ve eşleşen kaynak verileri gerektirir. Proje tanımını, çalışma alanı bildirimini ve kaydedilmiş nesilleri bir arada tutun. Kaynak uyuşmazlığı kurtarmayı engeller. Eski bir neslin kurtarılması en son düzenlemenin veya dışa aktarılan paketin kurtarıldığını kanıtlamaz.

<a id="mesh_editor-12"></a>

## Mesh dosyasını dışa aktar

Harici düzenleme için dışa aktarılan GLB, FBX veya OBJ'yi CDMW yardımcı dosyalarıyla birlikte tutun. Tam dönüş, kararlı köşe ve eklem kimliği gerektirir; topolojiyi değiştiren düzenleyiciler bunu geçersiz kılabilir. Blender'da GLB için _CDMW_VERTEX_ID özniteliklerini veya FBX için CDMW_VERTEX_ID UV katmanını koruyun, amaçlanan ağları ve iskelet sistemini dışa aktarın ve tüm kemik etkilerini dahil edin. Biçime özgü ayarlar için düzenlenebilir alışveriş kılavuzunu izleyin.

<a id="mesh_editor-13"></a>

## Mod Oluştur

Mod Oluştur, gerekli oluşturulmuş yardımcı dosyaları içerir. Bu dosyalar birlikte taşınamıyorsa tek ağ dosyası dışa aktarma seçeneği kullanılamayabilir. Mevcut çıktı klasörlerinin ve ZIP dosyalarının üzerine yazılmaz. Sonuç belirsizse yeni bir hedefle yeniden denemeden önce tamamlanan çıktıyı inceleyin.

Dışa aktarmayı doğrulamak için gerçekten tamamlanan çıktıyı bağımlılıklarıyla yeniden açıp bilinen bir düzenlemeyi karşılaştırın. Özgün arşiv kaydını açmak veya canlı düzenleyiciyi sürdürmek dışa aktarılan baytları geri okumaz. Önizleme görünümü ve paket doğrulaması oyun içi testlerden ayrı kalır.

- Ağ Dosyasını Dışa Aktar, ayrı bir yeniden oluşturulmuş varlık yazıyor. Build Mod, gevşek bir yönetici paketi veya DMM arşiv grubu paketi yazar.
- Yer Paylaşımı Olarak Yükleme, inceleme, onay, kapalı oyun ve doğrulanmış kurtarma gerektirir. Son Kaplamayı Geri Yükle Kurulumu kaydedilen makbuzu kullanır.

Dokuları düzenlemek için Dokular'ı kullanın; Saç Görünümü'nde ayrıca özel bir DDS düzenleme aktarımı bulunur. Yeni bir ekipman kimliği için Yeni Öğe Oluştur'u, ekipman yerleşimi için Yerleşim & Animasyonlar'ı kullanın.

Mesh Editor seçilen arayüz dilini izler. Araçların kullanılabilirliği yine kaynak biçimine, seçilen LOD'a ve çıktı yoluna bağlıdır.

### Referanslar

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/README.md)
- [SHADER_CONTROLS.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/SHADER_CONTROLS.md)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-zh-Hant)
