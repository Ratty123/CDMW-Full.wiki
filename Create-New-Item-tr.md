# Yeni Öğe Oluştur

[⌂ Ana Sayfa](https://github.com/Ratty123/CDMW-Full/wiki/Home-tr) · [☰ Dokümantasyon Dizini](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-tr) · [🌐 Dil](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<details>
<summary>Dokümantasyon Dizini</summary>

- [Şablon](#new_item_studio-1)
- [Kimlik](#new_item_studio-2)
- [Model ve Yerleştirme](#new_item_studio-3)
- [İstatistikler ve Fiyatlar](#new_item_studio-4)
- [Efektler ve avantajlar](#new_item_studio-5)
- [Dağıtım](#new_item_studio-6)
- [Çıkış](#new_item_studio-7)
- [Sorun giderme](#new_item_studio-8)

</details>

<a id="new_item_studio"></a>

**Yeni Öğe Oluştur** gönderilen şablondan ayrı bir ekipman kimliği oluşturur.

1. **Şablon**: dahili adları, öğe anahtarlarını, ekipman türlerini veya mevcut herhangi bir oyun dili adını arayın. Tablo, mevcut olduğunda İngilizce adları görüntüler.
1. **Kimlik**: tahsis edilen kimlikleri koruyun veya Manuel'i seçin. İngilizce adlar gereklidir; eksik öğe dili girişleri İngilizceye geri döner.
1. **Model ve Yerleştirme**: şablonu saklayın veya glTF, GLB, OBJ, DAE, FBX veya ZIP'yi içe aktarın. FBX'nin yapılandırılmış dönüştürücüye ihtiyacı var. Yerleştirmeyi, malzemeleri, çeşitleri, boyaları ve simgeyi inceleyin.
1. **İstatistikler ve Fiyatlar**: ham oyun değerlerini şablonla karşılaştırın. Gelişmiş istatistik düzenlemeleri deneysel olmaya devam ediyor.
1. **Efektler ve avantajlar**: oynanış avantajlarını görsel efektlerden ayrı olarak seçin. Dört avantaj varsayılan sınırdır; beşten sekize kadar deneysel mod gerektirir. Planlamadan önce aşamalı efekt yerleşimi uygulayın.
1. **Dağıtım**: mağazaları, üretim tariflerini, desteklenen ödül kaynaklarını ve eşya gruplarını inceleyin. Kaydedilen dağıtım yolları son plana dahil edilir.
1. **Çıkış**: Plan oluştur salt okunurdur. Bir mod paketi dışa aktarın veya bir katman kurulumunu inceleyip onaylayın. Yeni Öğe Oluştur, oyunun özgün arşivlerine kurulum yapmaz.

Geçerli şablon soketleri korunur. Zırh ağırlığı aktarımı için uyumlu bir şablon veya doğrulanmış bir kaynak gövde gerekir; şablon fiziğini kapatın ve Plan oluştur uyarılarını inceleyin. Her ağ bölümü 65,535 köşeyle sınırlıdır. İçe aktarılan modellerin boyaları varsayılan olarak kapalıdır.

Yüklü katmanlar, seçilen bir CDMW kurulumunu kaldırırken diğerlerini korur. Paylaşılan dosya çakışmaları ve tarif bağımlılıkları kaldırmayı engelleyebilir.

Modları birleştir, uyumlu mod klasörlerinden ayrı bir DMM paketi yazar. Çakışmalar dışa aktarmayı engeller. Kaynak paketlerin yerine birleştirilmiş paketi kullanın.

Oyun güncellemeleri için modları denetle, kaydedilen özgün dosyaları güncel oyunla karşılaştırır. Ayrı bir güncellenmiş DMM paketi yazmadan önce çakışmaları inceleyin; kaynak modlar ve oyun dosyaları değişmeden kalır.

Efektler yaklaşık önizlemelerdir ve element hasarı eklemez. Modun başarıyla oluşturulması veya oyunun açılması; kayıtlı oyunda eşyanın kuşanılabildiğini, görünümünü, özelliklerini veya davranışını doğrulamaz.

<a id="new_item_studio-1"></a>

## Şablon

Aynı ekipman ailesinden bir şablonla başlayın. İlk testte özgün modelini koruyun, bir ad belirleyin, desteklenen bir mağaza yolu seçin ve ayrı bir paket oluşturun. Böylece içe aktarılan geometri, malzeme veya efekt eklemeden önce kimliği ve dağıtımı kontrol edersiniz.

<a id="new_item_studio-2"></a>

## Kimlik

Oyuncunun göreceği şeyler için görünen adı ve açıklamayı kullanın. Otomatik teknik tanımlayıcılar bilinen çakışmaları önler; Manuel gelişmiş bir seçimdir. Mod klasörü adını değiştirmek eşyanın kimliğini değil, paket üstverisini değiştirir. Mevcut bağımsız paketi güncellerken seçili paket kimliği açıkça korunmalıdır.

<a id="new_item_studio-3"></a>

## Model ve Yerleştirme

Modeli, başvurduğu dokularla birlikte içe aktarın. FBX, yapılandırılmış Blender yürütülebilir dosyasını kullanır. Her parçayı ve varyantı inceleyin; zırh için uyumlu deri ağırlıkları ve desteklenen bir şablon ya da donör gövde gerekir. Bir bölüm 65.535 köşeyi aşamaz. Çalışan önizleme tek başına dışa aktarma uyumluluğunu kanıtlamaz.

Taşı, Döndür ve Ölçek önizleme tutamaçlarını seçer. Yerleşim sayı alanları kesin değerler sağlar; Orantılı ölçek bir eksen değiştirilirken oranları korur. Referans karakteri, boyutu ve bağlantıyı birkaç açıdan inceleyin. Plan oluştur öncesinde Yerleştirmeyi uygula seçin ve içe aktarılan modeli veya yerleşimi değiştirdikten sonra yeniden uygulayın.

Görünüm, seçili model varyantına aittir. Malzemelerini, dokularını, parlamasını, saydamlığını ve simgesini ayrı ayrı inceleyin. İçe aktarılan modellerde boyalar başlangıçta kapalıdır. Yumuşak saydamlık ile boyanmış kesikler farklı gölgelendirici koşulları gerektirir; üst üste binen saydam yüzeyler ve desteklenmeyen ışık geçirimi oyunda farklı görünebilir. Planın malzeme uyarılarını inceleyin.

<a id="new_item_studio-4"></a>

## İstatistikler ve Fiyatlar

Değiştirmeden önce ham değerleri şablonla karşılaştırın. Fiyat ve geliştirme verileri görsel görünümden ayrıdır. Gelişmiş istatistikler, ek seviyeler ve bonuslar deneyseldir; düzenleyicinin bir sayıyı kabul etmesi oyunun onu amaçlandığı gibi yorumladığını kanıtlamaz.

Kademe, Gerekli seviye ve Azami dayanıklılık değiştirilene kadar şablondan devralınır. Sıfırla, devralmayı geri yükler. Bunlar ham oyun değerleridir; bilinmeyen yapılar devre dışıdır ve oyun içi etkiler henüz doğrulanmamıştır. Açık değişiklikler .cditem v2 kullanır ve item.properties desteği olan bir okuyucu gerektirir; bu değişikliklerin olmadığı tarifler v1 uyumluluğunu korur.

<a id="new_item_studio-5"></a>

## Efektler ve avantajlar

Efektlere göz atın, kategoriye veya zamansal davranışa göre süzün ve seçili efekti yerleştirilmiş önizlemede inceleyin. Katmanları, yayıcıları ve bağlantı yerleşimini kontrol edip planlamadan önce bekleyen değişiklikleri uygulayın. Görsel efektler ile oynanış avantajları ayrıdır. Deneysel yüksek sınırı bilinçli olarak denemiyorsanız varsayılan dört avantaj sınırını koruyun.

<a id="new_item_studio-6"></a>

## Dağıtım

Oyuncunun eşyayı nasıl elde edeceğini seçin: desteklenen bir mağaza, tarif, ödül veya eşya grubu. Miktarları, fiyatları, malzemeleri ve bağımlılıkları inceleyin. Tarif ve ödül düzenlemeleri deneysel kalır. Geçerli bir eşya kaydı, çalışan bir dağıtım yolu yoksa normal oyunda hiç erişilebilir olmayabilir.

<a id="new_item_studio-7"></a>

## Çıkış

Plan oluştur öncesinde yöneticiyi, hedefi ve varsa temel alınan mevcut modu seçin. Planlanan eklemeleri, bağımlılıkları, uyarıları ve engelleyici hataları okuyun. Bu girdilerin değiştirilmesi planı geçersiz kılar. Plan oluştur salt okunurdur; klasör dışa aktarma, paket yazma ve katman kurma ayrı işlemlerdir.

> [!WARNING]
> Mod klasörü, isteğe bağlı ZIP ile CDUMM, JMM ve derlemeye bağlı DMM çıktısını destekler. DMM güncellenmiş bir yöneticiyle test için yeniden açılmıştır; yeni eşya ve dokuların korunması hâlâ oyun içinde doğrulanmalıdır. Eski derlemeler bu yolu kapatır. Seçmeden önce kurulu sürümleri ve sürüm notlarını kontrol edin.

Mevcut moda ekle, seçilen paketi bilinçli olarak genişletir. Bağlı eşyaları yeni bir moda dahil et, kurulu katmanlardaki desteklenen eşyaları ayrı bir pakete kopyalar. Dahil edilen tüm eşyaları ve arşivleri inceleyin; kaynak paketleri ve birleşik paketi aynı anda etkinleştirmek yerine oluşturulan değiştirme ve geri alma yönergelerini izleyin.

Independent item package bir oyun arşivi değil, taşınabilir bir .cditem oluşturma paketi yazar. Mod yönetimi içine ekleyin, Değişiklikleri uygula işlemini inceleyin ve belgelenmiş deneysel başlatma yolunu kullanın. Fiziksel kurulum ayrı bir gelişmiş işlemdir. Çözülemeyen sahiplik çakışmaları, eksik bağımlılıklar ve desteklenmeyen modüller engelli kalır.

<a id="new_item_studio-8"></a>

## Sorun giderme

Plan oluştur uygulanmamış değişiklik bildirirse model veya efekt adımına dönüp bunları uygulayın. Eksik dokular için içe aktarma bağımlılıklarını inceleyin. Kullanılamayan çıktılar için seçili yöneticinin koşullarını okuyun. Kurtarmanın önizleme oturumuna bağlı kalmaması için özgün modeli, çalışma dosyalarını, dışa aktarılan paketi ve kurulum kaydını birbirinden ayırın.

### Referanslar

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/README.md)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-zh-Hant)
