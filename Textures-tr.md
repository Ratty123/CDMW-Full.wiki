# Dokular

[⌂ Ana Sayfa](https://github.com/Ratty123/CDMW-Full/wiki/Home-tr) · [☰ Dokümantasyon Dizini](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-tr) · [🌐 Dil](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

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
- [DDS Çıkışı ve Hazırlama](#dds_output)
- [Ölçeklendirme ve Arka Uçlar](#upscaling_backends)
- [Planlayıcı Profilleri](#workflow_planner_profiles)
- [Planlayıcı Yolları](#workflow_planner_paths)

</details>

<a id="workflow_overview"></a>

## Dokular

**Dokular** düzenleme, değiştirme, yeniden renklendirme ve büyütme boyunca aynı belgeleri, katmanları, geçmişi, seçimi ve orijinal DDS bağlantılarını korur.

- **Düzenle**: görüntüler ekleyin veya mevcut bir projeyi açın, ardından katmanlı düzenleyiciyi kullanın.
- **Değiştir**: dışarıda düzenlenmiş PNG/DDS dosyalarının klasörünü açın, orijinalleri otomatik eşleştirin ve mod oluşturun. Klasörü Yeniden Yükle grubu yeniler; Seçilenleri Kaldır ve Tümünü Temizle her dosyayı düzenlemeden grubu yönetir.
- **Yeniden renklendir**: bir mod klasörü veya ZIP ekleyin, doku ya da desteklenen malzeme rengi hedeflerini seçin ve bir şablonu inceleyin.
- **Çözünürlüğü artır**: yapılandırılmış özgün DDS kökünü tarayın veya geçerli varlıkları kullanın; çıktı yollarını, profilleri, kuralları ve arka ucu yapılandırıp politikayı önizleyin.
- **İncele ve dışa aktar**: düzenlenmiş görüntü dışa aktarımı, değiştirme eşleştirmesi, renk değiştirme paketleri veya yüksek çözünürlüklü çıktı seçin. Belirsiz özgün dosyalar açık eşleştirme gerektirir.

Toplu işler çıktıları hazırlar ve yalnızca başarıdan sonra yayımlar. İptal veya hata önceki çıktıyı korur. Bu dışa aktarma yolları kaynak modları ve oyun arşivlerini değiştirmez.

<a id="texture_workflow_guides"></a>

## Texture Workflow Kılavuzları

### DDS'yi ölçeklendirme olmadan yeniden oluşturun

1. Ayarla **Orijinal DDS kökü**, **PNG kökü**, ve **Çıkış kökü**. Birlikte gelen yerel DDS yardımcısı otomatik seçilir.
1. Arka ucu şu şekilde ayarlayın: **Devre dışı**.
1. Düzenlenen PNG dosyalarını altına yerleştirin **PNG kökü** eşleşen göreli yolları kullanma.
1. Kullanın **Tara**, ardından **Önizleme Politikası**, ardından **Başlat**.

### Doğrudan NCNN yükseltme testi

1. NCNN yürütülebilir dosyasını ve model klasörünü yapılandırın.
1. Yalnızca renkli/kullanıcı arayüzü/yayıcı içerikle başlayın veya test etmek istediğiniz dosyalar için tam yol kuralları atayın.
1. VRAM sınırlıysa mütevazı bir döşeme değeri kullanın. Arka uç başarısız olursa modelleri değiştirmeden önce döşeme boyutunu küçültün.
1. Karşılaştırma'da inceleyin ve ancak bundan sonra filtreyi genişletin.

### Karma klasör için profilleri kullanma

1. Görünür renk, yalnızca korunan teknik haritalar ve tüm özel DDS çıktı ihtiyaçları için iş akışı profilleri oluşturun veya çoğaltın.
1. Ortak sonek aileleri için üst kısma yakın geniş glob kuralları ekleyin.
1. Kullanın **Eşleşen Dosyalar** alta yakın istisnalar için tam yol kuralları oluşturmak için.
1. Açık **Önizleme Politikası** ve çalıştırmadan önce son eylem sütununu onaylayın.

<a id="texture_editor"></a>

## Dokular: Düzenle

**Dokular > Düzenle** katmanlar, maskeler, seçimler, kanal kilitleri, fırçalar, klonlama/iyileştirme, bulaştırma, keskinleştirme ve yumuşatma sunar.

Renk değiştirme veya çözünürlük artırmaya geçmek aynı oturumları, geçmişi, özgün DDS dosyalarını ve hedef bağlantılarını korur. Şunu kullanın: **İncele ve dışa aktar** ile DDS, PNG, proje veya değiştirme paketi çıktısı alın. Simge Oluşturucu’ya aktarma kullanılabilir kalır. Teknik harita kısıtlamaları geçerliliğini korur.

<a id="replace_assistant"></a>

## Dokular: Değiştir

Açık **Dokular > Değiştir**. **Klasörü Aç** ortak doku işini bir klasör ve alt klasörlerindeki PNG/DDS dosyalarıyla değiştirir. **Klasörü Yeniden Yükle** harici düzenlemelerden sonra bu klasörü yeniden okur; **Dosya Ekle** dosya ekler. İptal edilen, başarısız olan veya boş klasör yüklemeleri mevcut grubu korur.

Şu işlem için satırları seçin: **Seçileni Kaldır**, veya şunu kullanın: **Tümünü Temizle**. Onay kutuları dışa aktarılacak öğeleri belirler. Açık düzenleyici belgelerini kapatırken yalnızca bir kez onay istenir; kaynak dosyalar ve önceki paketler korunur.

Ayar: **Otomatik Eşleştirme asılları**, seçin **Oyun arşivleri** ile yüklü arşivde eşleştirme yapın veya **Yerel DDS klasörü** ve **Klasör seç...** ile klasörde ve alt klasörlerde eşleştirme yapın. Tıklayın: **Otomatik Eşleştirme** işlemini asılları ekledikten sonra yeniden çalıştırın. **Seçili dosya** satırındaki seçenekler: **Yerel DDS seç...** ve **Arşiv DDS seç...** seçenekleriyle bir değiştirmeye bir asıl dosya atayın.

Eksik veya belirsiz asılları seçin, bir paket profili belirleyin ve sıkıştırılmamış bir değiştirme paketi oluşturun. İçe aktarılan dosyalar düzenleyicide açılmaz. **Düzenleyicide Aç** tek bir dokuyu isteyerek açar ve mevcut düzenlemeleri paket oluşturmak için kullanılabilir kalır.

<a id="texture_recolor"></a>

## Dokular: Yeniden renklendir

**Dokular > Yeniden renklendir** sıkıştırılmamış bir mod klasörü veya ZIP kabul eder. Hedefleri ortak varlık listesinde görünür.

Bir şablon ve hedefler seçin, ortak tuvalde renk işlemini önizleyin ve gerektiğinde düzenlenebilir dokuları Düzenle’de açın. Geçerli belge düzenlemeleri renk değiştirme önizlemelerinde ve dışa aktarımlarında kullanılır. Malzeme rengi hedefleri yan dosya kimliklerini korur.

Kullanın **İncele ve dışa aktar > Renk değiştirme paketi** ile yönetici profillerini ve çıktıyı seçin. Kaynaklar değişmez; başarısız işler önceki çıktıyı korur.

<a id="compare_review"></a>

## İncele ve dışa aktar

**İncele ve dışa aktar** seçili varlıkları ve belgenin geçerli durumunu kullanır.

- **Düzenlenmiş doku**: DDS veya PNG dışa aktarın ya da katmanlı projeyi kaydedin.
- **Değiştirme eşleşmeleri**: klasör içe aktarmak, orijinalleri eşleştirmek ve paket oluşturmak için Değiştir sekmesini açar. Belirsiz eşleşmeleri açıkça seçin.
- **Renk değiştirme paketi**: geçerli renk değiştirme şablonu için bir yönetici profili ve çıktı konumu seçin.
- **Yükseltilmiş çözünürlük paketi**: toplu işlem ilerlemesini ve çıktı ayarlarını inceleyin.

Ortak tuval özgün ve bölünmüş görünümler sunar. Mod değiştirirken dışa aktarma sonuçları kullanılabilir kalır; başarısız veya iptal edilen toplu işler önceki kullanılabilir çıktıyı korur.

<a id="workflow_profiles"></a>

## İş Akışı Profilleri

<details>
<summary>İş Akışı Profilleri</summary>

**İş Akışı Profilleri** yeniden kullanılabilir adlandırılmış geçersiz kılma kümeleridir. Sıralı kurallara göre atanırlar ve yalnızca doldurduğunuz alanları geçersiz kılarlar. Boş alanlar mevcut genel iş akışı ayarlarını devralır.

### Seçili Profil alanları

- **İsim**: kurallar tablosunda kullanılan görünen ad ve eşleşen dosyalar tablosu.
- **Eylem**: dosyaları eşleştirmek için tek bir eylem modunu zorunlu kılar. `Planlayıcıyı Devralın` planlayıcının karar vermesine izin verir; `Ölçeklendirmeyi Yükselt, Sonra Yeniden Oluştur`, `PNG'den Yeniden Oluşturma`, `Orijinali Koru`, ve `Atla` bu sonucu zorlayın.
- **DDS Formatı / DDS Boyutu / Mipmap'ler**: dosya eşleştirildikten sonra uygulanan isteğe bağlı DDS çıktı geçersiz kılmaları.
- **Doğrudan NCNN Modeli / Ölçek / Döşeme / Ekstra Bağımsız Değişkenler / Sonradan Düzeltme**: isteğe bağlı dosya başına doğrudan NCNN geçersiz kılmaları. Bunlar yalnızca seçilen arka uç doğrudan olduğunda önemlidir **Real-ESRGAN NCNN**.

### Başlangıç profilleri

- **Başlangıç Rengi / Albedo**: görünür renk stili dokular için toplu ölçek büyütme temel çizgisi.
- **Başlangıç Normal**: normal haritalar için ilk korunan taban çizgisi.
- **Başlangıç Yüksekliği / Yer Değiştirme**: skaler yükseklik/yer değiştirme haritaları için ilk korunan taban çizgisi.
- **Başlangıç Speküler**: ayna benzeri skaler maskeler için ilk koruma taban çizgisi.

Başlatıcıların evrensel "en iyi" yanıtlar değil, mantıklı varsayılanlar olması amaçlanmıştır. Bir dosya ailesinin gerçekten yeniden oluşturma veya doğrudan NCNN'ye aktarılması gerekiyorsa, başlatıcıyı kopyalayın ve daha agresif bir türev yapın.

</details>

<a id="workflow_rules"></a>

## Sıralı Kurallar

<details>
<summary>Sıralı Kurallar</summary>

**Sıralı Kurallar** isteğe bağlı arka uçlarla yukarıdan aşağıya doğru değerlendirilir **son maç kazanır**. Tam yol kuralları ve glob kuralları aynı listeyi paylaşır.

### Seçili Kural alanları

- **Etkin**: devre dışı bırakılan kurallar listede kalır ancak göz ardı edilir.
- **Maç**: `Glob deseni` temel ad veya göreceli yol modelleriyle eşleşir; `Tam Yol` tam bir göreli yolu hedefler.
- **Desen**: eşleşecek genel veya tam göreli yol.
- **İş Akışı Profili**: yukarıdaki yeniden kullanılabilir iş akışı profillerinden birini atar.
- **Anlamsal**: isteğe bağlı manüel anlamsal geçersiz kılma, örneğin `normal:normal` veya `height:displacement`.
- **Planlayıcı Profili**: tercih edilen sıkıştırma, renk alanı ve koruma davranışı gibi planlayıcı varsayımlarını değiştiren isteğe bağlı işleme profilini geçersiz kılma. Bkz. [Planlayıcı Profilleri](https://github.com/Ratty123/CDMW-Full/wiki/Textures-tr#workflow_planner_profiles).
- **Renk alanı**: isteğe bağlı kural düzeyinde renk alanı geçersiz kılma.
- **Alfa Politikası**: isteğe bağlı kural düzeyinde alfa işlemeyi geçersiz kılma.
- **Planlayıcı Yolu**: planlayıcıya hangi ara rotayı tercih edeceğini söyleyen isteğe bağlı yol geçersiz kılma. Bkz. [Planlayıcı Yolları](https://github.com/Ratty123/CDMW-Full/wiki/Textures-tr#workflow_planner_paths).

### Not yazma

- Geniş aile kurallarını en üste, tek seferlik tam yol düzeltmelerini de en alta yakın bir yere yerleştirin.
- Kullanın: [Eşleşen Dosyalar](https://github.com/Ratty123/CDMW-Full/wiki/Textures-tr#workflow_matched_files) tablo.
- Emin değilseniz, sonucu inceleyin **Önizleme Politikası** çalıştırmadan önce **Başlat**.

</details>

<a id="workflow_matched_files"></a>

## Eşleşen Dosyalar

<details>
<summary>Eşleşen Dosyalar</summary>

**Eşleşen Dosyalar** geçerli iş akışı eşleşme kümesi için canlı bir tablodur: altındaki DDS dosyaları **Orijinal DDS kökü** geçerli klasör/dosya filtresiyle de eşleşenler.

### Sütunlar

- **Yol**: geçerli Orijinal DDS kökü içindeki göreli yol.
- **Anlamsal**: geçerli çıkarımlı veya geçersiz kılınan semantik tür/alt tür.
- **Kural**: eşleşen son sıralı kural.
- **İş akışı**: varsa, atanan iş akışı profili.
- **DDS Çıkışı**: etkili DDS çıktısı geçersiz kılma özeti.
- **NCNN**: söz konusu dosya için etkili doğrudan NCNN özeti.
- **Eylem**: planlayıcı, kural, profil, arka uç ve güvenlik mantığı birleştirildikten sonra planlanan nihai eylem.

**Profil Ata** seçili satırlar için yeni tam yol kuralları oluşturur. Sıralı kurallar son maçta galibiyetler olduğundan, bu tek seferlik atama kuralları geçerli kural listesinin sonuna eklenir.

</details>

<a id="dds_output"></a>

## DDS Çıkışı ve Hazırlama

<details>
<summary>DDS Çıkışı ve Hazırlama</summary>

**DDS Çıkışı** iş akışı profili almayan dosyalar için genel yeniden oluşturma varsayılanlarını tanımlar geçersiz kıl.

- **Biçim**: orijinal DDS ile eşleştirin veya desteklenen bir yerel DDS biçimini zorunlu kılın.
- **Boyut**: PNG boyutuna, orijinal DDS boyutuna veya özel bir boyuta yeniden oluşturun.
- **Mipmap'ler**: orijinal sayımı koruyun, tam zincir oluşturun, tek bir mip kullanın veya özel bir sayımı zorlayın.
- **DDS aşamalandırma**: ölçeklendirme arka ucuyla etkinleştirildiğinde, uygulama önce eşleşen DDS dosyalarını arka uç çalıştırılmadan önce bir hazırlama PNG köküne dönüştürür.

İş akışı profilleri bunları dosya başına geçersiz kılabilir. Bu nedenle DDS Çıktısı, her zaman nihai sonuç olarak değil, genel varsayılan katman olarak düşünülmelidir.

</details>

<a id="upscaling_backends"></a>

## Ölçeklendirme ve Arka Uçlar

<details>
<summary>Ölçeklendirme ve Arka Uçlar</summary>

Uygulama, **Yükseltme**.

- **Devre dışı**: üst düzey arka uç yok. İş akışı, mevcut PNG girişlerinden DDS'yi hâlâ yeniden oluşturabilir.
- **Real-ESRGAN NCNN**: genel model, ölçek, döşeme, ekstra bağımsız değişkenler, yeniden deneme/geri dönüş davranışı ve isteğe bağlı sonradan düzeltme içeren doğrudan uygulama içi arka uç.
- **chaiNNer**: harici zincir tabanlı arka uç. Zincir gerçekte ne olduğuna dair gerçeğin kaynağı olmaya devam ediyor.

### Önemli notlar

- Dosya başına doğrudan NCNN geçersiz kılmaları yalnızca seçilen arka uç doğrudan olduğunda uygulanır **Real-ESRGAN NCNN**.
- Otomatik doku kuralları ve planlayıcı davranışı, üst sınıf bir arka uç etkinleştirildiğinde bile hala önemlidir.
- **Özeti Çalıştır** Geçerli kaynaklar, arka uç, doku ön ayarı ve dışa aktarma davranışı için salt okunur ön kontrol görünümüdür.
- **Önizleme Politikası** Geçerli iş akışı eşleşme seti için dosya başına plan görünümüdür.

</details>

<a id="workflow_planner_profiles"></a>

## Planlayıcı Profilleri

<details>
<summary>Planlayıcı Profilleri</summary>

**Planlayıcı Profili** planlayıcı tarafından kullanılan düşük düzeyli bir işleme profilidir. Tercih edilen doku formatını, renk alanını, alfa politikasını, mip ipucunu, izin verilen yol türlerini ve ilk koruma davranışını etkiler.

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

## Planlayıcı Yolları

<details>
<summary>Planlayıcı Yolları</summary>

**Planlayıcı Yolu** planlayıcının eşleşen bir dosya için tercih etmesi gereken ara rotayı seçer.

- `visible_color_png_path`: Görünür renk PNG yolu: renk benzeri dokular için genel 8 bitlik ara görüntüler.
- `technical_preserve_path`: Teknik koruma yolu: mevcut iş akışı bu doku için güvenilir sayılmadığından özgün DDS'yi değiştirmeden korur.
- `technical_high_precision_path`: Teknik yüksek hassasiyet yolu: uygun skaler teknik dokularda genel görünür renk yolu yerine yüksek bit derinlikli ara PNG verisi kullanır.

### Arka uç davranışı

- **Arka uç devre dışı bırakıldı**: görünür renkli yol mevcut PNG girişlerinden yeniden oluşturulur. Yüksek hassasiyetli yol, mevcut olması durumunda geçerli yüksek bit derinliğine sahip PNG verilerinden yeniden oluşturulabilir.
- **Doğrudan Gerçek-ESRGAN NCNN**: görünür renk yolu desteklenir. Yüksek hassasiyetli teknik yol mevcut dilimde desteklenmemektedir, bu nedenle bu yol seçildiğinde davranış kazanımlarını koruyun.
- **chaiNNer**: geçerli dilimde yalnızca görünür renk yoluna güvenilir. Teknik koruma/yüksek hassasiyetli yollar öncelikli olarak korunur.

Planlayıcı yolu geçersiz kılmalarını dikkatli bir şekilde kullanın. Teknik dokuları zorlamak `visible_color_png_path` kasıtlı olarak daha yüksek riskli bir seçim olarak kabul edilir.

</details>

### Referanslar

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/texture_workflow/README.md)
- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/replace_assistant/README.md)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Textures) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Textures-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Textures-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Textures-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Textures-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Textures-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Textures-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Textures-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Textures-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Textures-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Textures-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Textures-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Textures-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Textures-zh-Hant)
