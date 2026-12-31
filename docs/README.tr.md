# RSSrd Parser Studio

[English](../README.md) · [العربية](README.ar.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [فارسی](README.fa.md) · [Français](README.fr.md) · [עברית](README.he.md) · [हिन्दी](README.hi.md) · [Bahasa Indonesia](README.id.md) · [Italiano](README.it.md) · [日本語](README.ja.md)  
[한국어](README.ko.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Português](README.pt.md) · [Русский](README.ru.md) · [ไทย](README.th.md) · **Türkçe** · [Українська](README.uk.md) · [Tiếng Việt](README.vi.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

![RSSrd Parser Studio simgesi](../icons/icon-128.png)

**[RSSrd](https://github.com/ipbatman/RSSrd) için makale çıkarma şablonlarının görsel düzenleyicisi.**

Parser Studio, HTML'yi elle incelemeden belirli kaynakların web sayfalarının işlenmesini yapılandırmaya yardımcı olur. Kullanıcı makale kapsayıcısını seçer, gereksiz blokları işaretler, sonucu kontrol eder ve kuralları JSON olarak dışa aktarır. RSSrd, ilgili sitedeki makalelerin tam metnini yüklerken bu şablonu kullanır.

Uzantı Manifest V3 temelinde Google Chrome ve Microsoft Edge'de çalışır. Ayrı bir sunucu gerekmez.

## Özellikler

- Makale gövdesinin ve hariç tutulacak öğelerin görsel olarak seçilmesi.
- Üst ve alt HTML öğeleri arasında gezinme.
- Üst öğelerin bağlamını dikkate alarak otomatik CSS seçicileri oluşturma.
- Seçicileri elle düzenleme.
- Eşleşme sayısının tanılanması ve bulunan kapsayıcıların içeriğinin önizlenmesi.
- Çok geniş seçicilerin daraltılması.
- Seçilen kapsayıcılarla hariç tutulan ata öğeler arasındaki çakışmaların tespit edilmesi.
- Mevcut DOM'a ve ayrı olarak kaynak HTML'ye göre metin önizlemesi.
- Her alan adı için taslakların yerel olarak kaydedilmesi.
- Şablonların JSON v1 biçiminde içe ve dışa aktarılması.

## Kurulum

**Mevcut sürüm: 0.2.0.**

1. `RSSrd-Parser-Studio-v0.2.0.zip` arşivini ayrı bir klasöre çıkarın. Arşiv yalnızca tarayıcı uzantısını içerir; RSSrd Android uygulamasını içermez.
2. Uzantı yönetim sayfasını açın:
   - Chrome: `chrome://extensions`;
   - Edge: `edge://extensions`.
3. **Geliştirici modu**nu etkinleştirin.
4. **Paketlenmemiş öğe yükle** seçeneğine tıklayın.
5. `manifest.json` dosyasını içeren `parser-studio` klasörünü seçin.
6. Gerekirse RSSrd Parser Studio simgesini tarayıcı araç çubuğuna sabitleyin.

Güncellemek için yüklü uzantının dosyalarını yeni sürümle değiştirin, uzantıyı yeniden yükleme düğmesine basın ve açık web sayfasını yenileyin.

Resmî uzantı mağazasında henüz bir sürüm yayımlanmamıştır.

## Şablon oluşturma

### 1. Bir makale açın

İstediğiniz kaynağın yayın sayfasına gidin ve Parser Studio simgesine tıklayın. Düzenleyici açık sayfanın üzerinde görünür. Simgeye tekrar tıklamak veya kapatma düğmesine basmak düzenleyiciyi devre dışı bırakır.

### 2. Uygulama kapsamını yapılandırın

Şablon adını, alan adlarını ve URL yol desenini belirtin.

| Alan | Örnek | Amaç |
| --- | --- | --- |
| Ad | Smart-Lab | Şablon adı |
| Alan adları | `smart-lab.ru` | Tam ana makine adları |
| Adres deseni | `/blog/news/*` | Kuralın geçerli olduğu site bölümü |

`/*` deseni sitenin tüm yollarını kapsar. Kaynak haberler ve incelemeler için farklı düzenler kullanıyorsa, bu bölümler için ayrı şablon dosyaları oluşturun.

### 3. Makale gövdesini seçin

1. **+ Makale gövdesi** düğmesine tıklayın.
2. İmleci ana metnin üzerine getirip istenen öğeye tıklayın.
3. Gerekirse blok sınırlarını netleştirmek için **↑ Üst öğe** ve **↓ Alt öğe** düğmelerini kullanın.
4. **Ekle** düğmesine tıklayın.

Uzantı bir CSS seçicisi oluşturup “Makale gövdesi” alanına ekler. Birden fazla kapsayıcı seçilebilir; iç içe eşleşmeler metni çoğaltmamalıdır.

### 4. Gereksiz blokları hariç tutun

**− Hariç tutma** düğmesine tıklayın, reklam bloğunu, önerileri, oturum açma formunu veya başka bir gereksiz öğeyi seçin ve **Ekle** düğmesine tıklayın.

Diğer bloklar için işlemi tekrarlayın. CSS seçicilerini her satıra bir tane olacak şekilde elle de girebilirsiniz.

| Seçici | Neyi seçer |
| --- | --- |
| `.advertisement` | advertisement sınıfına sahip öğeler |
| `#login-form` | login-form kimliğine sahip öğe |
| `form[action="/login/"]` | Belirtilen action özniteliğine sahip formlar |
| `div.topic > div.content` | Doğrudan topic içindeki content kapsayıcısı |

Hariç tutmalar seçilen içerik içinde geçerlidir. Hariç tutulan öğe seçilen kapsayıcının atasıysa, düzenleyici RSSrd ile uyumluluk için seçimi daraltmayı önerir.

### 5. Seçicileri kontrol edin

**Seçici kontrolü** bölümünde düzenleyici şunları gösterir:

- her seçicinin eşleşme sayısını;
- bulunan kapsayıcıları ve metinlerinden parçaları;
- dahil edilen ve hariç tutulan kapsayıcıları;
- makale gövdesiyle kesişen hariç tutmaları;
- uyumluluk çakışmalarını.

Bir seçici birden fazla blok bulursa, istediğiniz kapsayıcının yanındaki **Yalnızca bu bloğu tut** düğmesini kullanın. Düzenleyici daha kesin bir seçici bulmaya çalışır.

Ata öğeyi hariç tutma çakışması varsa makale gövdesinin seçicisini daraltın veya **Kapsayıcıyı doğrudan hariç tut** düğmesine tıklayın. Çözülmemiş çakışma varsa dışa aktarma engellenir.

### 6. Sonucu kontrol edin

Sayfanın mevcut DOM'undan çıkarılan metni görmek için **Önizleme** düğmesine tıklayın.

Ardından **Kaynak HTML** düğmesine tıklayın. Uzantı kimlik bilgilerini göndermeden sayfayı yeniden yüklemeye ve JavaScript çalıştırmadan elde edilen HTML üzerinde seçicileri kontrol etmeye çalışır.

Bu özellikle dinamik düzene sahip siteler için önemlidir: bazı öğeler tarayıcıda bulunur ancak RSSrd'nin aldığı HTML'de yer almaz.

Şablonu kaynağın birkaç yayınında kontrol edin. Taslak mevcut alan adı için yerel olarak kaydedilir.

### 7. JSON'u dışa aktarın

**JSON dışa aktar** düğmesine tıklayın. Tarayıcı `smart-lab.ru.rssrd.json` biçiminde bir dosya indirir.

Düzenleyici ata öğeyi hariç tutma çakışması, mevcut sayfada boş sonuç veya önceden kontrol edilen kaynak HTML'de metin eksikliği tespit ederse dışa aktarmayı engeller. Birden fazla sonuç kapsayıcısı varsa uzantı dışa aktarmayı onaylamanızı ister.

Önceden oluşturulmuş bir şablonu değiştirmek için **JSON içe aktar** düğmesine tıklayın ve v1 biçiminde tek bir kural içeren dosyayı seçin.

## Şablonu RSSrd'de uygulama

Kullanıcı şablonlarını destekleyen RSSrd sürümünde:

1. JSON dosyasını Android cihazınıza aktarın.
2. **Ayarlar → Ayrıştırma şablonları** bölümünü açın.
3. **JSON içe aktar** seçeneğini seçin.
4. Dosyayı belirtin ve uygulama sürümünüzde bu işlev varsa makalenin tam metnini yeniden yükleyin.

RSSrd makalenin alan adını ve yolunu şablon kurallarıyla eşleştirir, seçilen kapsayıcıları çıkarır ve hariç tutulan öğeleri kaldırır. Uygun bir kural veya kullanılabilir sonuç yoksa uygulama yerleşik otomatik ayrıştırıcıyı kullanabilir.

> Parser Studio RSSrd'nin yerini almaz ve RSS beslemelerinin kendisini değiştirmez. JSON kullanmak için v1 şablon biçimini destekleyen bir RSSrd sürümü gereklidir. Yeniden ayrıştırma, yedekleme ve şablon yönetimi işlevlerinin kullanılabilirliği Android uygulamasının sürümüne bağlıdır.

## JSON v1 biçimi

Smart-Lab için örnek şablon:

```json
{
  "version": 1,
  "name": "smart-lab.ru",
  "hosts": ["smart-lab.ru"],
  "rules": [
    {
      "path": "/*",
      "body": ["div.topic > div.content"],
      "exclude": [
        "div.lock-card",
        "div.login-popup",
        "#login-form"
      ]
    }
  ]
}
```

| Alan | Tür | Amaç |
| --- | --- | --- |
| `version` | Sayı | Biçim sürümü, şu anda 1 |
| `name` | Dize | Şablon adı |
| `hosts` | Dize dizisi | İzin verilen ana makine adları |
| `rules` | Nesne dizisi | Site bölümleri için kurallar |
| `rules[].path` | Dize | URL yol deseni |
| `rules[].body` | Dize dizisi | İçerik için CSS seçicileri |
| `rules[].exclude` | Dize dizisi | Hariç tutma için CSS seçicileri, boş olabilir |

Alan adları tam olarak eşleşmelidir. Yol desenindeki `*` karakteri herhangi bir karakter dizisine karşılık gelir. URL sorgu parametreleri ve parça tanımlayıcısı desene dahil değildir.

Mevcut düzenleyicide her seferinde bir kural içe ve dışa aktarılabilir. JSON v1 birden fazla kurala izin verir, ancak düzenleyici çok kurallı dosyanın üzerine yazmaz: böyle bir içe aktarmayı veri kaybı olmadan reddeder.

Örnekler:

- [Genel örnek](example.rssrd.json)
- [Smart-Lab şablonu](smart-lab.example.rssrd.json)

## Yaygın sorunların çözümü

### Makalede bir oturum açma formu görünüyor

Smart-Lab sitesinde genel `div.content` seçicisi hem makale gövdesiyle hem de oturum açma bloğuyla eşleşir.

Daha kesin bir seçici kullanın:

```css
div.topic > div.content
```

Tanılama bölümünde iki eşleşmeyi de görebilir ve istenen kapsayıcıyı tutabilirsiniz. Ek `#login-form` hariç tutması yalnızca ilgili blok gerçekten seçilen makale gövdesiyle kesiştiğinde yararlıdır.

### Metin tarayıcıda var ancak RSSrd metni alamıyor

Kaynak HTML'yi kontrol edin. Yayın JavaScript üzerinden yükleniyor veya kimlik doğrulama gerektiriyorsa, RSSrd'nin erişebildiği HTML'nin yapısı tarayıcının DOM'undan farklı olabilir. Şablon JavaScript çalıştırmaz ve kısıtlı içeriğe erişim sağlamaz.

## VirusTotal doğrulaması

31 Aralık 2026 itibarıyla 65 tarama motorunun hiçbiri dosyayı kötü amaçlı olarak işaretlemedi (0/65).

- [VirusTotal – 0/65](https://www.virustotal.com/gui/file/066629a9921b7fe8aa4a0765e6bfcee80e0b8d4db6eca94a51f50489ca7a915a?nocache=1)
- ZIP: `RSSrd-Parser-v0.3.0.zip` · 60.407 bayt
- SHA-256: `066629a9921b7fe8aa4a0765e6bfcee80e0b8d4db6eca94a51f50489ca7a915a`