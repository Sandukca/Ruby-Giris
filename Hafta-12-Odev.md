# Ruby Çalışma Ödevi: Hafta 12

Bu haftanın konusu **sözlüktür** (Ruby'deki adıyla `Hash`). Şimdiye kadar bilgiler dizilerde tutuldu ve dizi elemanlarına `0, 1, 2...` gibi sayı indisleriyle erişildi. Sözlükte ise bilgiye anlamlı bir **anahtarla** erişilmektedir: `prices['elma']`. Hafta 11'deki metotlarla iş bölümü bu hafta da sürdürülmektedir. Ayrıca çok yollu kararlar için `case/when` yapısı tanıtılmaktadır.

- **Bölüm 2–4**'te sözlük, sözlüklerin metotlara nasıl verildiği ve `case/when` adım adım anlatılmaktadır. Her kutuyu kendiniz yazıp çalıştırınız.
- **Egzersiz 1–3** (kelime sıklığı, optik form, mini stok) adım adım çözülmüştür. Önce şablona bakıp kendiniz çözmeyi deneyiniz, sonra çözümü okuyunuz.
- **Bitirenler için** bölümündeki 5 egzersizde yalnızca şablon ve beklenen çıktı verilmiştir.

Bu bir **çalışma ödevidir**, teslim edilmeyecektir.

**İçindekiler**

- [1. Programları oluşturma](#1-programları-oluşturma)
- [2. Sözlük (Hash) nedir?](#2-sözlük-hash-nedir)
- [3. Sözlük ve metotlar: kapsam](#3-sözlük-ve-metotlar-kapsam)
- [4. case/when ve aralıklar](#4-casewhen-ve-aralıklar)
- [5. Egzersiz 1: Kelime sıklığı (çözümlü)](#5-egzersiz-1-kelime-sıklığı-çözümlü)
- [6. Egzersiz 2: Optik form (çözümlü)](#6-egzersiz-2-optik-form-çözümlü)
- [7. Egzersiz 3: Mini stok (çözümlü)](#7-egzersiz-3-mini-stok-çözümlü)
- [8. Bitirenler için](#8-bitirenler-için)

**Bu sayfadaki kutular**

Sayfadaki her kutunun üstünde, o kutunun nereye yazılacağını gösteren bir başlık bulunmaktadır:

| Kutu başlığı | Ne yapılmalı |
| --- | --- |
| ⌨️ **Terminal** | Komutu terminale yazınız ve Enter'a basınız. |
| 📄 **dosya adı** (örneğin `frekans.rb`) | Kodu VS Code'da o dosyaya yazınız ve **Ctrl + S** ile kaydediniz. Bu kod terminale yazılmaz. |
| 🖥️ **Çıktı** | Programın ekrana yazdığı sonuçtur. Kendi programınızın çıktısıyla karşılaştırınız. |

**Kutulardaki kodda, yorumlarda ve çıktılarda Türkçe karakter (ç, ğ, ı, ö, ş, ü) kullanılmamıştır:** `sözlük` yerine `sozluk`, `boş` yerine `bos` yazılmıştır. Kendi programlarınızda da Türkçe karakter kullanmayınız.

---

## 1. Programları oluşturma

> **⌨️ Terminal**
>
> ```bash
> cd /mnt/c/Users/vagrant/Desktop                                   # okul bilgisayarinda masaustune gitmektedir
> mkdir Hafta12                                                     # Hafta12 adinda bir klasor olusturmaktadir
> cd Hafta12                                                        # Hafta12 klasorune girmektedir
> touch sozluk.rb kapsam.rb durum.rb frekans.rb optik.rb stok.rb    # bos dosyalar olusturmaktadir
> code .                                                            # klasoru VS Code editorunde acmaktadir
> ```

Bölüm 2'deki denemeler `sozluk.rb`, Bölüm 3'teki denemeler `kapsam.rb`, Bölüm 4'teki deneme `durum.rb` dosyasına yazılmaktadır. Her yeni denemede dosyanın eski içeriğini silip yenisini yazınız.

---

## 2. Sözlük (Hash) nedir?

Bir telefon rehberi düşünülsün: bir numara, kaçıncı sırada olduğuna bakılarak değil, kişinin **adıyla** bulunmaktadır. Sözlük de böyle çalışmaktadır. Her kayıt bir **anahtar** (key) ve bir **değerden** (value) oluşmaktadır:

| Anahtar | Değer |
| --- | --- |
| `'elma'` | `12` |
| `'su'` | `5` |
| `'kahve'` | `75` |

### 2.1 Sözlük oluşturma ve okuma

Sözlük süslü parantezlerle `{ }` yazılmaktadır. Her kayıtta anahtar ile değer arasına `=>` konmakta, kayıtlar virgülle ayrılmaktadır. Değer, köşeli parantez içinde anahtar verilerek okunmaktadır:

> **📄 sozluk.rb**
>
> ```ruby
> prices = { 'elma' => 12, 'su' => 5, 'kahve' => 75 }
>
> p prices
> p prices['elma']
> p prices['muz']
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby sozluk.rb
> ```

> **🖥️ Çıktı**
>
> ```
> {"elma"=>12, "su"=>5, "kahve"=>75}
> 12
> nil
> ```

> **Dikkat:** `=>` bir karşılaştırma işleci **değildir**. "Büyük ya da eşit" işleci `>=` olarak yazılmaktadır. Sözlükteki `=>` bir ok gibi okunmalıdır: `'elma' => 12` ifadesi "elma anahtarının karşılığı 12" anlamına gelmektedir.

| Yazım | Anlamı | Nerede kullanılmaktadır? |
| --- | --- | --- |
| `>=` | büyük ya da eşit | karşılaştırmalarda: `count >= 3` |
| `=>` | anahtarın karşılığı | sözlüklerde: `{ 'elma' => 12 }` |
| `->` | "şu sonucu döndürür" | yalnızca bu sayfadaki şablon yorumlarında: `# Ornek: label(1) -> 'bir kez'` |

Sözlükte bulunmayan bir anahtar (`'muz'`) istendiğinde hata verilmemekte, **`nil`** döndürülmektedir. Bu durum Bölüm 2.3'te yeniden ele alınmaktadır.

### 2.2 Yeni kayıt ekleme ve değer değiştirme

Ekleme ile değiştirme aynı biçimde yazılmaktadır: anahtar sözlükte yoksa yeni kayıt **eklenmekte**, varsa değeri **değiştirilmektedir**:

> **📄 sozluk.rb**
>
> ```ruby
> prices = { 'elma' => 12, 'su' => 5, 'kahve' => 75 }
>
> prices['muz'] = 30      # yeni anahtar eklenmektedir
> prices['elma'] = 15     # var olan anahtarin degeri degistirilmektedir
> p prices
> p prices.size
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby sozluk.rb
> ```

> **🖥️ Çıktı**
>
> ```
> {"elma"=>15, "su"=>5, "kahve"=>75, "muz"=>30}
> 4
> ```

`size` metodu sözlükteki kayıt sayısını vermektedir. Aynı anahtar sözlükte iki kez bulunamaz; `prices['elma'] = 15` satırıyla yeni bir `elma` kaydı eklenmemiş, var olanın değeri değiştirilmiştir.

### 2.3 Anahtar var mı? `nil` tuzağı

Bir anahtarın sözlükte olup olmadığı `key?` metoduyla sorulmaktadır. Olmayan anahtarın değeriyle işlem yapılırsa program hata vermektedir:

> **📄 sozluk.rb**
>
> ```ruby
> prices = { 'elma' => 12, 'su' => 5, 'kahve' => 75 }
>
> p prices.key?('su')
> p prices.key?('muz')
> puts prices['muz'] + 1
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby sozluk.rb
> ```

> **🖥️ Çıktı**
>
> ```
> true
> false
> sozluk.rb:5:in `<main>': undefined method `+' for nil:NilClass (NoMethodError)
>
> puts prices['muz'] + 1
>                    ^
> ```

`prices['muz']` değeri `nil` olduğu için `nil + 1` hesaplanmaya çalışılmış ve **`undefined method '+' for nil`** hatası alınmıştır. Bu hata, sözlükle çalışırken en sık karşılaşılan hatadır. Hata mesajında `nil` görüldüğünde, sözlükte bulunmayan bir anahtarın kullanılıp kullanılmadığına bakınız. Bunu önlemek için değer kullanılmadan önce `key?` ile anahtarın varlığı denetlenmelidir.

### 2.4 Anahtarlar, değerler ve dolaşma

`keys` anahtarları, `values` değerleri **dizi** olarak vermektedir. Bu dizilerde Hafta 10'dan bilinen bütün dizi metotları (`sum`, `max`, `sort`...) kullanılabilmektedir. Sözlükte `each` ile dolaşılırken bloğa **iki** değişken verilmektedir: önce anahtar, sonra değer:

> **📄 sozluk.rb**
>
> ```ruby
> prices = { 'elma' => 12, 'su' => 5, 'kahve' => 75 }
>
> p prices.keys
> p prices.values
> p prices.values.sum
>
> prices.each do |name, price|
>   puts "#{name}: #{price} TL"
> end
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby sozluk.rb
> ```

> **🖥️ Çıktı**
>
> ```
> ["elma", "su", "kahve"]
> [12, 5, 75]
> 92
> elma: 12 TL
> su: 5 TL
> kahve: 75 TL
> ```

Kayıtlar sözlüğe eklendikleri sırayla dolaşılmaktadır.

### 2.5 `select`, `sort_by`, `max_by`

Dizilerden bilinen metotlar sözlüklerde de çalışmaktadır. Tek fark, bloğa yine iki değişkenin (anahtar, değer) verilmesidir:

> **📄 sozluk.rb**
>
> ```ruby
> prices = { 'elma' => 12, 'su' => 5, 'kahve' => 75 }
>
> p prices.select { |name, price| price < 20 }
> p prices.sort_by { |name, price| price }
> p prices.max_by { |name, price| price }
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby sozluk.rb
> ```

> **🖥️ Çıktı**
>
> ```
> {"elma"=>12, "su"=>5}
> [["su", 5], ["elma", 12], ["kahve", 75]]
> ["kahve", 75]
> ```

Sonuçların türlerine dikkat ediniz:

| Metot | Ne döndürmektedir? |
| --- | --- |
| `select` | Yine bir **sözlük** (koşula uyan kayıtlar) |
| `sort_by` | `[anahtar, değer]` çiftlerinden oluşan bir **dizi** |
| `max_by` | Tek bir `[anahtar, değer]` **çifti** |

### 2.6 Sözlükle sayma

Sözlüğün en sık kullanıldığı iş **saymaktır**. Anahtar sayılan şey, değer kaç kez görüldüğüdür. Bir öge ilk kez görüldüğünde sayısı önce `0` yapılmakta, sonra her görülüşte `1` artırılmaktadır:

> **📄 sozluk.rb**
>
> ```ruby
> fruits = ['elma', 'armut', 'elma', 'kiraz', 'elma', 'armut']
>
> counts = {}
> fruits.each do |fruit|
>   counts[fruit] = 0 unless counts.key?(fruit)
>   counts[fruit] += 1
> end
> p counts
>
> p fruits.tally
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby sozluk.rb
> ```

> **🖥️ Çıktı**
>
> ```
> {"elma"=>3, "armut"=>2, "kiraz"=>1}
> {"elma"=>3, "armut"=>2, "kiraz"=>1}
> ```

Çalışma adım adım şöyledir:

| Sıradaki meyve | `key?` | Yapılan iş | `counts` |
| --- | --- | --- | --- |
| `elma` | false | 0 yapılıp 1 artırıldı | `{'elma'=>1}` |
| `armut` | false | 0 yapılıp 1 artırıldı | `{'elma'=>1, 'armut'=>1}` |
| `elma` | true | 1 artırıldı | `{'elma'=>2, 'armut'=>1}` |
| `kiraz` | false | 0 yapılıp 1 artırıldı | `{'elma'=>2, 'armut'=>1, 'kiraz'=>1}` |
| `elma` | true | 1 artırıldı | `{'elma'=>3, 'armut'=>1, 'kiraz'=>1}` |
| `armut` | true | 1 artırıldı | `{'elma'=>3, 'armut'=>2, 'kiraz'=>1}` |

Son satırdaki `tally` metodu aynı sayımı tek adımda yapmaktadır. Yine de sayma mantığının elle yazılarak öğrenilmesi gerekmektedir; Egzersiz 1'de önce elle, sonra `tally` ile çözüm gösterilmektedir.

---

## 3. Sözlük ve metotlar: kapsam

Hafta 11'deki 3. kural şuydu: **Metot, ihtiyacı olan her şeyi parametre olarak alır. Ana programdaki değişkenler metodun içinden görülemez.** Metot gövdesi dışarıya kapalı bir kutu gibidir; metodun dış dünyayla bağlantısı yalnızca **parametreleri** ve **dönüş değeri** üzerinden kurulmaktadır. Bu kural sözlükler için de geçerlidir, ancak sözlükler için bilinmesi gereken iki ek nokta bulunmaktadır. Aşağıdaki deneyler `kapsam.rb` dosyasında yapılmaktadır.

### Deney 1: Dışarıdaki sözlük metodun içinden görülmemektedir

> **📄 kapsam.rb**
>
> ```ruby
> prices = { 'elma' => 12, 'su' => 5 }
>
> def price_of(name)
>   prices[name]
> end
>
> p prices['elma']
> p price_of('elma')
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby kapsam.rb
> ```

> **🖥️ Çıktı**
>
> ```
> 12
> kapsam.rb:4:in `price_of': undefined local variable or method `prices' for main:Object (NameError)
>
>   prices[name]
>   ^^^^^^
> Did you mean?  price_of
> 	from kapsam.rb:8:in `<main>'
> ```

Ana programda `p prices['elma']` satırı çalışmış ve `12` yazılmıştır. Metodun içindeki `prices` ise tanınmamış, **`undefined local variable or method 'prices'`** (NameError) hatası alınmıştır. Ana programdaki `prices` değişkeni metodun içine **sızmamaktadır**.

### Deney 2: Çözüm 1, sözlüğü parametre olarak vermek

> **📄 kapsam.rb**
>
> ```ruby
> def price_of(prices, name)
>   prices[name]
> end
>
> prices = { 'elma' => 12, 'su' => 5 }
> p price_of(prices, 'elma')
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby kapsam.rb
> ```

> **🖥️ Çıktı**
>
> ```
> 12
> ```

Sözlük metoda **argüman** olarak verildiğinde metot onu kullanabilmektedir. Metodun içindeki `prices` parametresi ile ana programdaki `prices` değişkeni artık aynı sözlüğü göstermektedir. Program boyunca **değişen** bilgiler (stok, sayaç, sonuç sözlükleri) her zaman bu yolla verilmelidir.

### Deney 3: Çözüm 2, değişmeyen tablo için sabit

> **📄 kapsam.rb**
>
> ```ruby
> PRICES = { 'elma' => 12, 'su' => 5 }
>
> def price_of(name)
>   PRICES[name]
> end
>
> p price_of('elma')
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby kapsam.rb
> ```

> **🖥️ Çıktı**
>
> ```
> 12
> ```

Adı **büyük harfle** başlayan değişkenlere Ruby'de **sabit** (constant) denmektedir. Sabitler dosyanın her yerinden, metotların içinden de görülebilmektedir. Bu yüzden program boyunca **hiç değişmeyecek** tablolar (fiyat listesi, cevap anahtarı, il plaka kodları) dosyanın en üstünde sabit olarak tanımlanabilmektedir. Sabitlerin adı alışkanlık gereği tamamen büyük harfle yazılmaktadır: `PRICES`, `ANSWER_KEYS`.

| Bilgi | Nasıl tanımlanmalı? | Örnek |
| --- | --- | --- |
| Program boyunca değişmeyen tablo | Dosyanın başında **sabit** olarak | `PRICES`, `ANSWER_KEYS` |
| Program çalışırken değişen sözlük | Ana programda tanımlanıp metotlara **parametre** olarak verilerek | `stock`, `counts` |

Ruby'de adı `$` ile başlayan **global değişkenler** de (`$prices`) bulunmaktadır. Programın her yerinden değiştirilebildikleri için bulunması zor hatalara yol açmaktadır; bu derste kullanılmamaktadır.

### Deney 4: Sayı ile sözlük arasındaki fark

Metoda verilen bir sayı metodun içinde değiştirildiğinde ne olduğu, sözlükte ne olduğuyla karşılaştırılsın. Her satırın başındaki ön ek, değerin nerede yazıldığını göstermektedir:

> **📄 kapsam.rb**
>
> ```ruby
> def add_one(number)
>   number += 1
>   print 'metodun icinde: '
>   p number
> end
>
> def add_bottle(stock)
>   stock['su'] += 1
>   print 'metodun icinde: '
>   p stock
> end
>
> count = 5
> add_one(count)
> print 'metottan sonra: '
> p count
>
> stock = { 'su' => 5 }
> add_bottle(stock)
> print 'metottan sonra: '
> p stock
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby kapsam.rb
> ```

> **🖥️ Çıktı**
>
> ```
> metodun icinde: 6
> metottan sonra: 5
> metodun icinde: {"su"=>6}
> metottan sonra: {"su"=>6}
> ```

Parametre, dışarıdaki değerin metodun içindeki **yeni bir adıdır**. Değer kopyalanmamakta, aynı değer iki adla gösterilmektedir. Fark, iki metotta yapılan işten kaynaklanmaktadır:

- `number += 1` aslında `number = number + 1` demektir. `6` diye **yeni bir değer** hesaplanmakta ve metodun içindeki `number` adı artık bu yeni değeri göstermektedir. Dışarıdaki `count` adı hâlâ `5`'i göstermektedir.
- `stock['su'] += 1` ise `stock` adını başka bir şeye bağlamamaktadır. Ana programın da gösterdiği **aynı sözlüğün içi** değiştirilmektedir. Bu yüzden değişiklik metottan sonra dışarıda da görülmektedir.

Bir benzetmeyle: sözlük bir dolap, değişkenler de o dolabın anahtarlarıdır. Metoda dolabın kendisi değil, **ikinci bir anahtarı** verilmektedir. Metot o anahtarla dolabı açıp içine bir şey koyarsa, dışarıdaki anahtarla açan da onu görmektedir.

### Deney 5: Sözlüğe yeniden atamak dışarıyı etkilememektedir

> **📄 kapsam.rb**
>
> ```ruby
> def reset(stock)
>   stock = { 'su' => 0 }
>   print 'metodun icinde: '
>   p stock
> end
>
> stock = { 'su' => 5 }
> reset(stock)
> print 'metottan sonra: '
> p stock
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby kapsam.rb
> ```

> **🖥️ Çıktı**
>
> ```
> metodun icinde: {"su"=>0}
> metottan sonra: {"su"=>5}
> ```

`stock = { 'su' => 0 }` satırında var olan sözlük değiştirilmemiş, **yeni bir sözlük** oluşturulmuş ve metodun içindeki `stock` adı ona bağlanmıştır. Dışarıdaki sözlüğe dokunulmamıştır. Bu durum Deney 4'teki sayı örneğinin aynısıdır.

**Özet:**

| Metodun içinde yapılan | Dışarıdaki değişken |
| --- | --- |
| `number += 1` (sayıya yeni değer) | değişmez |
| `stock = { ... }` (sözlüğe yeni değer) | değişmez |
| `stock['su'] += 1` (sözlüğün içini değiştirmek) | **değişir** |

Kendisine verilen sözlüğün içini değiştiren bir metodun adının sonuna, Ruby alışkanlığı gereği **`!`** konmaktadır. Bu işaret, `sort!` ve `map!` metotlarında olduğu gibi, "dikkat, bu metodun bir yan etkisi var" anlamına gelmektedir. Egzersiz 3'teki `sell!` metodu böyle bir metottur.

---

## 4. case/when ve aralıklar

Bir değer birçok seçenekle karşılaştırılacaksa uzun `if/elsif` zincirleri yerine **`case/when`** kullanılabilmektedir. `case` satırına karşılaştırılacak değer yazılmakta, her `when` satırına bir seçenek yazılmaktadır. Değere uyan ilk `when` çalıştırılmakta, hiçbiri uymazsa `else` çalıştırılmaktadır. `then` ile seçeneğin sonucu aynı satıra yazılabilmektedir.

> **📄 durum.rb**
>
> ```ruby
> def amount(count)
>   case count
>   when 0 then 'yok'
>   when 1..2 then 'az'
>   when 3..9 then 'orta'
>   else 'cok'
>   end
> end
>
> def kind(char)
>   case char
>   when 'a', 'e', 'i', 'o', 'u' then 'sesli'
>   when '-' then 'bos'
>   else 'sessiz'
>   end
> end
>
> [0, 2, 5, 12].each { |count| puts "#{count}: #{amount(count)}" }
> ['e', 'k', '-'].each { |char| puts "#{char}: #{kind(char)}" }
> p (1..3).to_a
> p (1...3).to_a
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby durum.rb
> ```

> **🖥️ Çıktı**
>
> ```
> 0: yok
> 2: az
> 5: orta
> 12: cok
> e: sesli
> k: sessiz
> -: bos
> [1, 2, 3]
> [1, 2]
> ```

- `when 1..2` satırındaki `1..2` bir **aralıktır** (Range). Değerin bu aralıkta olup olmadığı sorulmaktadır.
- `1..3` aralığına 3 **dahildir**, üç noktalı `1...3` aralığına 3 **dahil değildir**. Son iki çıktı satırında bu fark görülmektedir.
- `when 'a', 'e', 'i', 'o', 'u'` satırında virgülle birden fazla seçenek verilmiştir; değer bunlardan **herhangi birine** eşitse bu satır çalıştırılmaktadır.
- `case` bir değer döndürmektedir; metodun son ifadesi olduğu için bu değer metottan döndürülmektedir.

`amount` metodunun `if/elsif` ile yazılmış hâli aşağıdadır. İki sürüm her girdi için aynı sonucu vermektedir; `case/when` sürümü daha kısa ve daha kolay okunmaktadır:

> **📄 durum.rb**
>
> ```ruby
> def amount(count)
>   if count == 0
>     'yok'
>   elsif count >= 1 && count <= 2
>     'az'
>   elsif count >= 3 && count <= 9
>     'orta'
>   else
>     'cok'
>   end
> end
> ```

---

## 5. Egzersiz 1: Kelime sıklığı (çözümlü)

Bir metin satırı okunmaktadır. Program metindeki kelimeleri büyük/küçük harf ve noktalama işaretlerini (`. , ; : ! ?`) gözetmeden saymaktadır. Ardından şunlar yazdırılmaktadır:

- toplam ve farklı kelime sayısı,
- en sık geçen 3 kelime ve her birinin etiketi (`bir kez`, `birkac kez`, `sik`),
- yalnız bir kez geçen kelimeler.

Sayıları eşit olan kelimeler alfabetik sırayla yazdırılmaktadır.

### Beklenen çıktı

> **⌨️ Terminal**
>
> ```bash
> echo "Bir varmis bir yokmus. Evvel zaman icinde, kalbur saman icinde, bir varmis bir yokmus." | ruby frekans.rb
> ```

> **🖥️ Çıktı**
>
> ```
> Kelime sayisi: 14
> Farkli kelime: 8
> En sik 3 kelime:
>   bir: 4 (sik)
>   icinde: 2 (birkac kez)
>   varmis: 2 (birkac kez)
> Bir kez gecenler: evvel, zaman, kalbur, saman
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "Nush ile uslanmayani etmeli tekdir; tekdir ile uslanmayanin hakki kotektir." | ruby frekans.rb
> ```

> **🖥️ Çıktı**
>
> ```
> Kelime sayisi: 10
> Farkli kelime: 8
> En sik 3 kelime:
>   ile: 2 (birkac kez)
>   tekdir: 2 (birkac kez)
>   etmeli: 1 (bir kez)
> Bir kez gecenler: nush, uslanmayani, etmeli, uslanmayanin, hakki, kotektir
> ```

### Şablon

> **📄 frekans.rb**
>
> ```ruby
> # Kelimeyi kucuk harfe cevirip icindeki . , ; : ! ? isaretlerini silerek dondurmelidir.
> # Ornek: clean_word('Bir') -> 'bir'
> #        clean_word('icinde,') -> 'icinde'
> def clean_word(word)
> end
>
> # Metni kelimelere ayirip her kelimeyi clean_word ile temizleyerek dizi olarak dondurmelidir.
> # Ornek: words_of('Bir varmis, bir yokmus.') -> ['bir', 'varmis', 'bir', 'yokmus']
> def words_of(text)
> end
>
> # Kelime dizisinden kelime => kac_kez sozlugu olusturup dondurmelidir.
> # tally kullanilmamali, sozluk elle doldurulmalidir.
> # Ornek: frequencies(['bir', 'varmis', 'bir']) -> { 'bir' => 2, 'varmis' => 1 }
> def frequencies(words)
> end
>
> # Sozlukteki en sik n kelimeyi [kelime, sayi] ciftleri olarak dondurmelidir.
> # Sayilari esit olan kelimeler alfabetik siralanmalidir.
> # Ornek: top({ 'bir' => 4, 'varmis' => 2, 'icinde' => 2 }, 2) -> [['bir', 4], ['icinde', 2]]
> def top(counts, n)
> end
>
> # Yalniz bir kez gecen kelimeleri dizi olarak dondurmelidir.
> # Ornek: singles({ 'bir' => 4, 'zaman' => 1, 'saman' => 1 }) -> ['zaman', 'saman']
> def singles(counts)
> end
>
> # case/when ile sayinin etiketini dondurmelidir: 1 ise 'bir kez', 2-3 ise 'birkac kez', daha coksa 'sik'.
> # Ornek: label(1) -> 'bir kez'
> #        label(3) -> 'birkac kez'
> #        label(4) -> 'sik'
> def label(count)
> end
>
> # Diziyi virgul ve boslukla birlestirip dondurmelidir. Dizi bossa '-' dondurmelidir. (Hafta 11'den tanidik)
> # Ornek: list_text(['zaman', 'saman']) -> 'zaman, saman'
> #        list_text([]) -> '-'
> def list_text(list)
> end
>
> # Ana program:
> # 1. Metni gets ile okuyunuz, words_of ve frequencies ile sozlugu olusturunuz.
> # 2. Toplam kelime sayisini ve farkli kelime sayisini yazdiriniz.
> # 3. En sik 3 kelimeyi etiketleriyle yazdiriniz.
> # 4. Bir kez gecen kelimeleri yazdiriniz.
> ```

### Adım 1: Kelimeleri temizlemek

`Bir` ile `bir`, ya da `icinde,` ile `icinde` aynı kelime sayılmalıdır. Bu yüzden her kelime önce küçük harfe çevrilmekte (`downcase`), sonra içindeki noktalama işaretleri silinmektedir (`delete`). `delete` metoduna verilen dizgideki **her karakter** ayrı ayrı silinmektedir. `words_of` metodu metni `split` ile kelimelere ayırmakta ve `map` ile her kelimeyi `clean_word` metoduna göndermektedir:

> **📄 frekans.rb**
>
> ```ruby
> def clean_word(word)
>   word.downcase.delete('.,;:!?')
> end
>
> def words_of(text)
>   text.split.map { |word| clean_word(word) }
> end
>
> # Gecici deneme satirlari (sonra silinecek):
> p clean_word('Bir')
> p clean_word('icinde,')
> p words_of('Bir varmis, bir yokmus.')
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby frekans.rb
> ```

> **🖥️ Çıktı**
>
> ```
> "bir"
> "icinde"
> ["bir", "varmis", "bir", "yokmus"]
> ```

### Adım 2: Sözlükle saymak

Bu metot Bölüm 2.6'daki sayma kalıbının aynısıdır. Metodun içinde boş bir sözlük oluşturulmakta, doldurulmakta ve son satırda **döndürülmektedir**. Son satırdaki `counts` unutulursa metot sözlüğü değil, `each` ifadesinin sonucunu döndürmektedir (bkz. Sık yapılan hatalar).

> **📄 frekans.rb**
>
> ```ruby
> def frequencies(words)
>   counts = {}
>   words.each do |word|
>     counts[word] = 0 unless counts.key?(word)
>     counts[word] += 1
>   end
>   counts
> end
>
> # Gecici deneme satirlari (sonra silinecek):
> p frequencies(['bir', 'varmis', 'bir'])
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby frekans.rb
> ```

> **🖥️ Çıktı**
>
> ```
> {"bir"=>2, "varmis"=>1}
> ```

### Adım 3: En sık kelimeler ve bir kez geçenler

`sort_by` metodu, bloğun döndürdüğü değere göre **küçükten büyüğe** sıralamaktadır. En sık kelimenin başa gelmesi için sayının eksi işaretlisi (`-count`) kullanılmaktadır: 4 kez geçen bir kelime için `-4`, 2 kez geçen için `-2` bulunmakta ve `-4` daha küçük olduğu için önce gelmektedir.

Bloğun döndürdüğü `[-count, word]` iki elemanlı bir dizidir. Ruby iki diziyi karşılaştırırken önce ilk elemanlara bakmaktadır; ilk elemanlar eşitse ikinci elemanlara geçmektedir. Böylece sayıları eşit olan kelimeler (`icinde` ve `varmis`) alfabetik sıralanmaktadır. Sonuçtan ilk `n` çift `first(n)` ile alınmaktadır.

`singles` metodunda `select` ile sayısı 1 olan kayıtlar seçilmekte (sonuç yine bir sözlüktür), `keys` ile de yalnızca kelimeler alınmaktadır:

> **📄 frekans.rb**
>
> ```ruby
> def top(counts, n)
>   counts.sort_by { |word, count| [-count, word] }.first(n)
> end
>
> def singles(counts)
>   counts.select { |word, count| count == 1 }.keys
> end
>
> # Gecici deneme satirlari (sonra silinecek):
> p top({ 'bir' => 4, 'varmis' => 2, 'icinde' => 2 }, 2)
> p singles({ 'bir' => 4, 'zaman' => 1, 'saman' => 1 })
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby frekans.rb
> ```

> **🖥️ Çıktı**
>
> ```
> [["bir", 4], ["icinde", 2]]
> ["zaman", "saman"]
> ```

### Adım 4: Etiket ve liste metni

`label` metodunda Bölüm 4'teki `case/when` ve aralık kullanılmaktadır. `list_text` metodu Hafta 11'den bilinmektedir:

> **📄 frekans.rb**
>
> ```ruby
> def label(count)
>   case count
>   when 1 then 'bir kez'
>   when 2..3 then 'birkac kez'
>   else 'sik'
>   end
> end
>
> def list_text(list)
>   if list.empty?
>     '-'
>   else
>     list.join(', ')
>   end
> end
>
> # Gecici deneme satirlari (sonra silinecek):
> p label(1)
> p label(3)
> p label(4)
> p list_text([])
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby frekans.rb
> ```

> **🖥️ Çıktı**
>
> ```
> "bir kez"
> "birkac kez"
> "sik"
> "-"
> ```

### Adım 5: Ana program

> **📄 frekans.rb**
>
> ```ruby
> # ANA PROGRAM
> counts = frequencies(words_of(gets))
> puts "Kelime sayisi: #{counts.values.sum}"
> puts "Farkli kelime: #{counts.size}"
> puts 'En sik 3 kelime:'
> top(counts, 3).each do |word, count|
>   puts "  #{word}: #{count} (#{label(count)})"
> end
> puts "Bir kez gecenler: #{list_text(singles(counts))}"
> ```

- `gets` ile okunan metin önce `words_of`, sonra `frequencies` metoduna verilmektedir. Bir metodun sonucu doğrudan başka bir metoda argüman olarak verilebilmektedir.
- Toplam kelime sayısı, sözlükteki bütün sayıların toplamıdır: `counts.values.sum`.
- Farklı kelime sayısı, sözlükteki kayıt sayısıdır: `counts.size`.
- `top` metodu `[kelime, sayi]` çiftlerinden oluşan bir dizi döndürdüğü için `each` bloğuna iki değişken (`word, count`) verilmiştir. Her çift bu iki değişkene açılmaktadır.

### Tam çözüm

> **📄 frekans.rb**
>
> ```ruby
> def clean_word(word)
>   word.downcase.delete('.,;:!?')
> end
>
> def words_of(text)
>   text.split.map { |word| clean_word(word) }
> end
>
> def frequencies(words)
>   counts = {}
>   words.each do |word|
>     counts[word] = 0 unless counts.key?(word)
>     counts[word] += 1
>   end
>   counts
> end
>
> def top(counts, n)
>   counts.sort_by { |word, count| [-count, word] }.first(n)
> end
>
> def singles(counts)
>   counts.select { |word, count| count == 1 }.keys
> end
>
> def label(count)
>   case count
>   when 1 then 'bir kez'
>   when 2..3 then 'birkac kez'
>   else 'sik'
>   end
> end
>
> def list_text(list)
>   if list.empty?
>     '-'
>   else
>     list.join(', ')
>   end
> end
>
> # ANA PROGRAM
> counts = frequencies(words_of(gets))
> puts "Kelime sayisi: #{counts.values.sum}"
> puts "Farkli kelime: #{counts.size}"
> puts 'En sik 3 kelime:'
> top(counts, 3).each do |word, count|
>   puts "  #{word}: #{count} (#{label(count)})"
> end
> puts "Bir kez gecenler: #{list_text(singles(counts))}"
> ```

### `tally` ile kısaltma

Sayma kalıbı anlaşıldıktan sonra `frequencies` metodu Bölüm 2.6'daki `tally` metoduyla tek satıra indirilebilmektedir. Bu sürüm sayfadaki her girdi için aynı çıktıyı vermektedir:

> **📄 frekans.rb**
>
> ```ruby
> def frequencies(words)
>   words.tally
> end
> ```

### İş metotlara nasıl bölündü?

| Metot | Görevi | Girdi → Çıktı |
| --- | --- | --- |
| `clean_word` | tek kelimeyi temizlemek | dizgi → dizgi |
| `words_of` | metni temiz kelimelere ayırmak | dizgi → dizi |
| `frequencies` | kelimeleri saymak | dizi → **sözlük** |
| `top` | en sık n kelimeyi bulmak | sözlük → çift dizisi |
| `singles` | bir kez geçenleri bulmak | sözlük → dizi |
| `label` | sayıya etiket vermek | sayı → dizgi |
| `list_text` | diziyi yazıya çevirmek | dizi → dizgi |

### Sık yapılan hatalar

**1. Sayıyı başlatmadan artırmak**

Bir kelime ilk kez görüldüğünde `counts[word]` değeri `nil` olduğu için `nil + 1` hesaplanamamaktadır. Bölüm 2.3'teki `nil` tuzağının aynısıdır.

> **⌨️ Terminal**
>
> ```bash
> echo "Bir varmis bir yokmus. Evvel zaman icinde, kalbur saman icinde, bir varmis bir yokmus." | ruby frekans.rb
> ```

> **🖥️ Çıktı**
>
> ```
> frekans.rb:12:in `block in frequencies': undefined method `+' for nil:NilClass (NoMethodError)
>
>     counts[word] += 1
>                  ^
> 	from frekans.rb:11:in `each'
> 	from frekans.rb:11:in `frequencies'
> 	from frekans.rb:42:in `<main>'
> ```

**2. Kelimeleri temizlememek**

Program hata vermemektedir ama sonuç yanlıştır: `Bir` ile `bir` ve `icinde,` ile `icinde` farklı kelimeler olarak sayılmıştır. Hata vermeyen yanlışlar ancak çıktı beklenen çıktıyla karşılaştırılarak bulunabilmektedir.

> **⌨️ Terminal**
>
> ```bash
> echo "Bir varmis bir yokmus. Evvel zaman icinde, kalbur saman icinde, bir varmis bir yokmus." | ruby frekans.rb
> ```

> **🖥️ Çıktı**
>
> ```
> Kelime sayisi: 14
> Farkli kelime: 9
> En sik 3 kelime:
>   bir: 3 (birkac kez)
>   icinde,: 2 (birkac kez)
>   varmis: 2 (birkac kez)
> Bir kez gecenler: Bir, Evvel, zaman, kalbur, saman
> ```

**3. Sözlüğü döndürmeyi unutmak**

`frequencies` metodunun son satırındaki `counts` silinmiştir. Metot artık son ifade olan `words.each` sonucunu, yani **kelime dizisini** döndürmektedir. Dizide `values` metodu olmadığı için hata alınmıştır. Hata mesajında beklenen sözlük yerine bir dizinin (`Array`) adı geçmektedir.

> **⌨️ Terminal**
>
> ```bash
> echo "Bir varmis bir yokmus. Evvel zaman icinde, kalbur saman icinde, bir varmis bir yokmus." | ruby frekans.rb
> ```

> **🖥️ Çıktı**
>
> ```
> frekans.rb:43:in `<main>': undefined method `values' for ["bir", "varmis", "bir", "yokmus", "evvel", "zaman", "icinde", "kalbur", "saman", "icinde", "bir", "varmis", "bir", "yokmus"]:Array (NoMethodError)
>
> puts "Kelime sayisi: #{counts.values.sum}"
>                              ^^^^^^^
> Did you mean?  values_at
> ```

---

## 6. Egzersiz 2: Optik form (çözümlü)

10 soruluk bir testin iki kitapçığı (A ve B) bulunmaktadır. Cevap anahtarları dosyanın başında `ANSWER_KEYS` sabitinde tutulmaktadır. Bir satırda kitapçık harfi ve öğrencinin 10 cevabı okunmaktadır; boş bırakılan soru `-` ile gösterilmektedir.

Program şunları yazdırmaktadır:

- doğru, yanlış ve boş sayısı,
- net (4 yanlış 1 doğruyu götürmektedir),
- 100 üzerinden puan ve harf notu,
- yanlış yapılan soruların numaraları.

Kitapçık harfi tanınmıyorsa yalnızca bir uyarı yazdırılmaktadır.

### Beklenen çıktı

> **⌨️ Terminal**
>
> ```bash
> echo "A ABCDA-CDBA" | ruby optik.rb
> ```

> **🖥️ Çıktı**
>
> ```
> dogru: 7
> yanlis: 2
> bos: 1
> Net: 6.5
> Puan: 65 (CC)
> Yanlis sorular: 9, 10
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "B BADCBADCBA" | ruby optik.rb
> ```

> **🖥️ Çıktı**
>
> ```
> dogru: 10
> yanlis: 0
> bos: 0
> Net: 10.0
> Puan: 100 (AA)
> Yanlis sorular: -
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "A DCBA------" | ruby optik.rb
> ```

> **🖥️ Çıktı**
>
> ```
> dogru: 0
> yanlis: 4
> bos: 6
> Net: -1.0
> Puan: 0 (FF)
> Yanlis sorular: 1, 2, 3, 4
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "C ABCD" | ruby optik.rb
> ```

> **🖥️ Çıktı**
>
> ```
> C: boyle bir kitapcik yok
> ```

### Şablon

Şablonun başındaki `ANSWER_KEYS` sabiti hazır verilmektedir:

> **📄 optik.rb**
>
> ```ruby
> ANSWER_KEYS = {
>   'A' => 'ABCDABCDAB',
>   'B' => 'BADCBADCBA'
> }
>
> # Kitapcik harfinin cevap anahtarini ANSWER_KEYS sabitinden dondurmelidir.
> # Ornek: key_of('A') -> 'ABCDABCDAB'
> def key_of(booklet)
> end
>
> # case/when ile tek bir sorunun sonucunu dondurmelidir:
> # cevap '-' ise 'bos', dogru cevaba esitse 'dogru', degilse 'yanlis'.
> # Ornek: result_of('C', 'C') -> 'dogru'
> #        result_of('C', 'A') -> 'yanlis'
> #        result_of('C', '-') -> 'bos'
> def result_of(correct, given)
> end
>
> # Anahtar ile cevaplari zip ile esleyip her sorunun sonucunu dizi olarak dondurmelidir.
> # Ornek: results('ABCD', 'AB-A') -> ['dogru', 'dogru', 'bos', 'yanlis']
> def results(key, answers)
> end
>
> # Sonuc dizisinden 'dogru', 'yanlis', 'bos' sayilarini tutan sozlugu dondurmelidir.
> # Hic gecmeyen sonucun sayisi da 0 olarak bulunmalidir.
> # Ornek: summary(['dogru', 'dogru', 'bos']) -> { 'dogru' => 2, 'yanlis' => 0, 'bos' => 1 }
> def summary(results)
> end
>
> # Neti dondurmelidir: dogru - yanlis / 4 (4 yanlis 1 dogruyu goturmektedir).
> # Ornek: net({ 'dogru' => 7, 'yanlis' => 2, 'bos' => 1 }) -> 6.5
> def net(counts)
> end
>
> # Neti 100 uzerinden puana cevirip yuvarlayarak dondurmelidir. Puan 0'dan kucuk olamaz.
> # Ornek: points(6.5, 10) -> 65
> #        points(-1.0, 10) -> 0
> def points(net_value, total)
> end
>
> # case/when ve araliklarla harf notunu dondurmelidir:
> # 90-100 AA, 75-89 BB, 60-74 CC, 50-59 DD, alti FF.
> # Ornek: grade(65) -> 'CC'
> #        grade(90) -> 'AA'
> #        grade(12) -> 'FF'
> def grade(points)
> end
>
> # Yanlis yapilan sorularin numaralarini (1'den baslayarak) dizi olarak dondurmelidir.
> # Ornek: wrong_questions(['dogru', 'yanlis', 'bos', 'yanlis']) -> [2, 4]
> def wrong_questions(results)
> end
>
> # Diziyi virgul ve boslukla birlestirip dondurmelidir. Dizi bossa '-' dondurmelidir.
> # Ornek: list_text([9, 10]) -> '9, 10'
> #        list_text([]) -> '-'
> def list_text(list)
> end
>
> # Ana program:
> # 1. Kitapcik harfini ve cevaplari gets.split ile okuyunuz.
> # 2. Kitapcik ANSWER_KEYS icinde yoksa uyari yazdiriniz.
> # 3. Varsa sonuclari ve sayilari bulup dogru/yanlis/bos sayilarini yazdiriniz.
> # 4. Neti, puani, harf notunu ve yanlis sorulari yazdiriniz.
> ```

### Adım 1: Cevap anahtarını sabitten almak

Cevap anahtarları program boyunca değişmediği için Bölüm 3, Deney 3'teki gibi **sabit** olarak tanımlanmıştır. Bu sayede `key_of` metodu `ANSWER_KEYS` sabitine parametre almadan erişebilmektedir:

> **📄 optik.rb**
>
> ```ruby
> ANSWER_KEYS = {
>   'A' => 'ABCDABCDAB',
>   'B' => 'BADCBADCBA'
> }
>
> def key_of(booklet)
>   ANSWER_KEYS[booklet]
> end
>
> # Gecici deneme satirlari (sonra silinecek):
> p key_of('A')
> p key_of('B')
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby optik.rb
> ```

> **🖥️ Çıktı**
>
> ```
> "ABCDABCDAB"
> "BADCBADCBA"
> ```

### Adım 2: Tek sorunun sonucu

`when` satırına sabit bir değer yerine bir **değişken** de yazılabilmektedir: `when correct` satırı, cevabın o sorunun doğru cevabına eşit olup olmadığını sormaktadır. Seçeneklerin **sırası önemlidir**: önce boş cevap denetlenmekte, sonra doğruluk, en son da `else` ile yanlışlık.

> **📄 optik.rb**
>
> ```ruby
> def result_of(correct, given)
>   case given
>   when '-' then 'bos'
>   when correct then 'dogru'
>   else 'yanlis'
>   end
> end
>
> # Gecici deneme satirlari (sonra silinecek):
> p result_of('C', 'C')
> p result_of('C', 'A')
> p result_of('C', '-')
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby optik.rb
> ```

> **🖥️ Çıktı**
>
> ```
> "dogru"
> "yanlis"
> "bos"
> ```

### Adım 3: Bütün sorular ve sayım

`chars` metodu dizgiyi karakter dizisine çevirmektedir. `zip` metodu iki diziyi eleman eleman eşleştirip çiftler oluşturmaktadır:

> **📄 optik.rb**
>
> ```ruby
> p 'ABCD'.chars.zip('AB-A'.chars)
> ```

> **🖥️ Çıktı**
>
> ```
> [["A", "A"], ["B", "B"], ["C", "-"], ["D", "A"]]
> ```

`results` metodunda bu çiftler `map` ile dolaşılmakta, her çiftin iki elemanı `correct` ve `given` değişkenlerine açılmakta ve `result_of` metoduna verilmektedir.

`summary` metodunda sayım sözlüğü bu kez **başlangıç değerleriyle** oluşturulmuştur: üç anahtarın üçü de baştan `0` değeriyle konmuştur. Böylece hiç boş bırakılmamış bir formda da `counts['bos']` değeri `nil` değil `0` olmaktadır. Bu yüzden Egzersiz 1'deki `key?` denetimine gerek kalmamıştır.

> **📄 optik.rb**
>
> ```ruby
> def results(key, answers)
>   key.chars.zip(answers.chars).map { |correct, given| result_of(correct, given) }
> end
>
> def summary(results)
>   counts = { 'dogru' => 0, 'yanlis' => 0, 'bos' => 0 }
>   results.each { |result| counts[result] += 1 }
>   counts
> end
>
> # Gecici deneme satirlari (sonra silinecek):
> p results('ABCD', 'AB-A')
> p summary(['dogru', 'dogru', 'bos'])
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby optik.rb
> ```

> **🖥️ Çıktı**
>
> ```
> ["dogru", "dogru", "bos", "yanlis"]
> {"dogru"=>2, "yanlis"=>0, "bos"=>1}
> ```

### Adım 4: Net, puan ve harf notu

- **`net`**: Yanlış sayısı `4.0` ile bölünmektedir. `4` ile bölünseydi tam sayı bölmesi yapılacak ve `2 / 4` sonucu `0` bulunacaktı (bkz. Sık yapılan hatalar).
- **`points`**: Net puana çevrilmekte ve `round` ile yuvarlanmaktadır. Net eksi olabildiği için puan ile `0` bir diziye konmakta ve `max` ile büyüğü alınmaktadır. Böylece puan hiçbir zaman 0'ın altına inmemektedir.
- **`grade`**: Harf notu Bölüm 4'teki gibi aralıklarla belirlenmektedir.

> **📄 optik.rb**
>
> ```ruby
> def net(counts)
>   counts['dogru'] - counts['yanlis'] / 4.0
> end
>
> def points(net_value, total)
>   [(net_value * 100 / total).round, 0].max
> end
>
> def grade(points)
>   case points
>   when 90..100 then 'AA'
>   when 75..89 then 'BB'
>   when 60..74 then 'CC'
>   when 50..59 then 'DD'
>   else 'FF'
>   end
> end
>
> # Gecici deneme satirlari (sonra silinecek):
> p net({ 'dogru' => 7, 'yanlis' => 2, 'bos' => 1 })
> p points(6.5, 10)
> p points(-1.0, 10)
> p grade(65)
> p grade(90)
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby optik.rb
> ```

> **🖥️ Çıktı**
>
> ```
> 6.5
> 65
> 0
> "CC"
> "AA"
> ```

### Adım 5: Yanlış soruların numaraları

`each_with_index` metodu her elemanı **indisiyle** birlikte vermektedir. İndis 0'dan başladığı için soru numarası `index + 1` olarak hesaplanmaktadır. `<<` işleci diziye yeni eleman eklemektedir:

> **📄 optik.rb**
>
> ```ruby
> def wrong_questions(results)
>   numbers = []
>   results.each_with_index do |result, index|
>     numbers << index + 1 if result == 'yanlis'
>   end
>   numbers
> end
>
> def list_text(list)
>   if list.empty?
>     '-'
>   else
>     list.join(', ')
>   end
> end
>
> # Gecici deneme satirlari (sonra silinecek):
> p wrong_questions(['dogru', 'yanlis', 'bos', 'yanlis'])
> p list_text([9, 10])
> p list_text([])
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby optik.rb
> ```

> **🖥️ Çıktı**
>
> ```
> [2, 4]
> "9, 10"
> "-"
> ```

### Adım 6: Ana program

> **📄 optik.rb**
>
> ```ruby
> # ANA PROGRAM
> booklet, answers = gets.split
> if ANSWER_KEYS.key?(booklet)
>   list = results(key_of(booklet), answers)
>   counts = summary(list)
>   counts.each { |result, count| puts "#{result}: #{count}" }
>   net_value = net(counts)
>   score = points(net_value, list.size)
>   puts "Net: #{net_value}"
>   puts "Puan: #{score} (#{grade(score)})"
>   puts "Yanlis sorular: #{list_text(wrong_questions(list))}"
> else
>   puts "#{booklet}: boyle bir kitapcik yok"
> end
> ```

- `booklet, answers = gets.split` satırında `split` sonucundaki iki eleman iki değişkene açılmaktadır.
- Önce kitapçığın sözlükte olup olmadığı `key?` ile denetlenmektedir. Denetlenmeseydi `key_of('C')` metodu `nil` döndürecek ve `nil.chars` satırında hata alınacaktı.
- `counts.each` ile sayım sözlüğü dolaşılmaktadır. Kayıtlar `summary` metodunda yazıldıkları sırayla (`dogru`, `yanlis`, `bos`) yazdırılmaktadır.

### Tam çözüm

> **📄 optik.rb**
>
> ```ruby
> ANSWER_KEYS = {
>   'A' => 'ABCDABCDAB',
>   'B' => 'BADCBADCBA'
> }
>
> def key_of(booklet)
>   ANSWER_KEYS[booklet]
> end
>
> def result_of(correct, given)
>   case given
>   when '-' then 'bos'
>   when correct then 'dogru'
>   else 'yanlis'
>   end
> end
>
> def results(key, answers)
>   key.chars.zip(answers.chars).map { |correct, given| result_of(correct, given) }
> end
>
> def summary(results)
>   counts = { 'dogru' => 0, 'yanlis' => 0, 'bos' => 0 }
>   results.each { |result| counts[result] += 1 }
>   counts
> end
>
> def net(counts)
>   counts['dogru'] - counts['yanlis'] / 4.0
> end
>
> def points(net_value, total)
>   [(net_value * 100 / total).round, 0].max
> end
>
> def grade(points)
>   case points
>   when 90..100 then 'AA'
>   when 75..89 then 'BB'
>   when 60..74 then 'CC'
>   when 50..59 then 'DD'
>   else 'FF'
>   end
> end
>
> def wrong_questions(results)
>   numbers = []
>   results.each_with_index do |result, index|
>     numbers << index + 1 if result == 'yanlis'
>   end
>   numbers
> end
>
> def list_text(list)
>   if list.empty?
>     '-'
>   else
>     list.join(', ')
>   end
> end
>
> # ANA PROGRAM
> booklet, answers = gets.split
> if ANSWER_KEYS.key?(booklet)
>   list = results(key_of(booklet), answers)
>   counts = summary(list)
>   counts.each { |result, count| puts "#{result}: #{count}" }
>   net_value = net(counts)
>   score = points(net_value, list.size)
>   puts "Net: #{net_value}"
>   puts "Puan: #{score} (#{grade(score)})"
>   puts "Yanlis sorular: #{list_text(wrong_questions(list))}"
> else
>   puts "#{booklet}: boyle bir kitapcik yok"
> end
> ```

### İş metotlara nasıl bölündü?

| Metot | Görevi | Girdi → Çıktı |
| --- | --- | --- |
| `key_of` | kitapçığın anahtarını sabitten almak | dizgi → dizgi |
| `result_of` | tek soruyu değerlendirmek (`case/when`) | 2 karakter → dizgi |
| `results` | bütün soruları değerlendirmek (`zip`, `map`) | 2 dizgi → dizi |
| `summary` | sonuçları saymak | dizi → **sözlük** |
| `net` | neti hesaplamak | sözlük → sayı |
| `points` | puanı hesaplamak | sayı → sayı |
| `grade` | harf notunu bulmak (`case/when`, aralık) | sayı → dizgi |
| `wrong_questions` | yanlış soruları bulmak | dizi → dizi |
| `list_text` | diziyi yazıya çevirmek | dizi → dizgi |

### Sık yapılan hatalar

**1. Sayımı `tally` ile yapıp eksik anahtarı unutmak**

`summary` metodu `results.tally` olarak yazılmıştır. Hiç yanlış yapılmamış bir formda `tally` sonucunda `'yanlis'` anahtarı **bulunmamaktadır**. `counts['yanlis']` değeri `nil` olduğu için `nil / 4.0` hesaplanamamıştır. Çıktıda yalnızca `dogru` satırının yazıldığına da dikkat ediniz. Sayım sözlüğü bu yüzden başlangıç değerleriyle oluşturulmuştur.

> **⌨️ Terminal**
>
> ```bash
> echo "B BADCBADCBA" | ruby optik.rb
> ```

> **🖥️ Çıktı**
>
> ```
> dogru: 10
> optik.rb:27:in `net': undefined method `/' for nil:NilClass (NoMethodError)
>
>   counts['dogru'] - counts['yanlis'] / 4.0
>                                      ^
> 	from optik.rb:66:in `<main>'
> ```

**2. Tam sayı bölmesi**

Net `counts['yanlis'] / 4` ile hesaplanmıştır. İki tam sayının bölümü tam sayı olduğu için `2 / 4` sonucu `0` bulunmuş, net `6.5` yerine `7`, puan da `65` yerine `70` çıkmıştır. Program hata vermediği için bu yanlış ancak beklenen çıktıyla karşılaştırılarak görülebilmektedir.

> **⌨️ Terminal**
>
> ```bash
> echo "A ABCDA-CDBA" | ruby optik.rb
> ```

> **🖥️ Çıktı**
>
> ```
> dogru: 7
> yanlis: 2
> bos: 1
> Net: 7
> Puan: 70 (CC)
> Yanlis sorular: 9, 10
> ```

**3. Cevap anahtarlarını küçük harfli değişkende tutmak**

Sabitin adı `answer_keys` olarak küçük harfle yazılmıştır. Küçük harfle başlayan ad bir **yerel değişkendir**; ana programda görülmekte ama `key_of` metodunun içinden görülmemektedir (Bölüm 3, Deney 1).

> **⌨️ Terminal**
>
> ```bash
> echo "A ABCDA-CDBA" | ruby optik.rb
> ```

> **🖥️ Çıktı**
>
> ```
> optik.rb:7:in `key_of': undefined local variable or method `answer_keys' for main:Object (NameError)
>
>   answer_keys[booklet]
>   ^^^^^^^^^^^
> 	from optik.rb:65:in `<main>'
> ```

---

## 7. Egzersiz 3: Mini stok (çözümlü)

Küçük bir dükkânın fiyat listesi `PRICES` sabitinde, stoğu ise ana programdaki `stock` sözlüğünde tutulmaktadır. Fiyatlar program boyunca değişmemekte, stok ise her satışta azalmaktadır. Bir satırda müşterinin sepeti `ad:adet` ögeleri olarak okunmaktadır.

Her öge için şu satırlardan biri yazdırılmaktadır:

- ürün dükkânda yoksa `urun yok`,
- stok yetmiyorsa `stok yetersiz` ve kalan adet,
- yoksa satış satırı (`adet x fiyat = tutar TL`). Satılan ürünün stoğu düşürülmektedir.

En sonda toplam tutar, kalan stok ve adedi 3'ün altına düşen ürünler yazdırılmaktadır. Başlangıç stoğu: elma 10, su 24, kahve 3, peynir 2.

### Beklenen çıktı

> **⌨️ Terminal**
>
> ```bash
> echo "elma:3 su:2 kahve:5 muz:1 peynir:1" | ruby stok.rb
> ```

> **🖥️ Çıktı**
>
> ```
> elma: 3 x 12 = 36 TL
> su: 2 x 5 = 10 TL
> kahve: stok yetersiz (3 adet var)
> muz: urun yok
> peynir: 1 x 110 = 110 TL
> Toplam: 156 TL
> Kalan stok:
>   elma: 7
>   su: 22
>   kahve: 3
>   peynir: 1
> Azalanlar: peynir
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "kahve:3 kahve:1 su:24" | ruby stok.rb
> ```

> **🖥️ Çıktı**
>
> ```
> kahve: 3 x 75 = 225 TL
> kahve: stok yetersiz (0 adet var)
> su: 24 x 5 = 120 TL
> Toplam: 345 TL
> Kalan stok:
>   elma: 10
>   su: 0
>   kahve: 0
>   peynir: 2
> Azalanlar: su, kahve, peynir
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "elma:1" | ruby stok.rb
> ```

> **🖥️ Çıktı**
>
> ```
> elma: 1 x 12 = 12 TL
> Toplam: 12 TL
> Kalan stok:
>   elma: 9
>   su: 24
>   kahve: 3
>   peynir: 2
> Azalanlar: peynir
> ```

### Şablon

> **📄 stok.rb**
>
> ```ruby
> PRICES = { 'elma' => 12, 'su' => 5, 'kahve' => 75, 'peynir' => 110 }
>
> # Bir ad:adet ogesinden urun adini dondurmelidir.
> # Ornek: name_of('elma:3') -> 'elma'
> def name_of(item)
> end
>
> # Bir ad:adet ogesinden adedi sayi olarak dondurmelidir.
> # Ornek: quantity_of('elma:3') -> 3
> def quantity_of(item)
> end
>
> # Urun stok sozlugunde varsa true, yoksa false dondurmelidir.
> # Ornek: known?({ 'elma' => 10 }, 'elma') -> true
> #        known?({ 'elma' => 10 }, 'muz') -> false
> def known?(stock, name)
> end
>
> # Stokta istenen adet kadar urun varsa true dondurmelidir.
> # Ornek: enough?({ 'kahve' => 3 }, 'kahve', 3) -> true
> #        enough?({ 'kahve' => 3 }, 'kahve', 5) -> false
> def enough?(stock, name, quantity)
> end
>
> # Urunun PRICES sabitindeki fiyati ile adedin carpimini dondurmelidir.
> # Ornek: cost('elma', 3) -> 36
> def cost(name, quantity)
> end
>
> # Stok sozlugunde urunun adedini quantity kadar azaltmalidir.
> # Metot verilen sozlugun kendisini degistirmektedir; adindaki ! bunu bildirmektedir.
> # Ornek: sell!({ 'kahve' => 3 }, 'kahve', 1) -> 2
> def sell!(stock, name, quantity)
> end
>
> # Adedi 3'ten az olan urunlerin adlarini dizi olarak dondurmelidir.
> # Ornek: low({ 'elma' => 7, 'kahve' => 0, 'peynir' => 1 }) -> ['kahve', 'peynir']
> def low(stock)
> end
>
> # Diziyi virgul ve boslukla birlestirip dondurmelidir. Dizi bossa '-' dondurmelidir.
> # Ornek: list_text(['peynir']) -> 'peynir'
> #        list_text([]) -> '-'
> def list_text(list)
> end
>
> # Ana program:
> # 1. stock sozlugunu olusturunuz ve toplami 0 yapiniz.
> # 2. Sepeti gets.split ile okuyunuz ve her ogeyi each ile dolasiniz.
> # 3. Urun yoksa 'urun yok', stok yetmiyorsa 'stok yetersiz' yazdiriniz.
> # 4. Yoksa urunu sell! ile satiniz, tutari toplama ekleyip satiri yazdiriniz.
> # 5. Toplami, kalan stogu ve azalan urunleri yazdiriniz.
> ```

### Adım 1: Ögeyi parçalamak

Bu iki metot Hafta 11'deki market fişinden bilinmektedir:

> **📄 stok.rb**
>
> ```ruby
> def name_of(item)
>   item.split(':').first
> end
>
> def quantity_of(item)
>   item.split(':').last.to_i
> end
>
> # Gecici deneme satirlari (sonra silinecek):
> p name_of('elma:3')
> p quantity_of('elma:3')
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby stok.rb
> ```

> **🖥️ Çıktı**
>
> ```
> "elma"
> 3
> ```

### Adım 2: Denetimler

Stok sözlüğü program çalışırken değiştiği için sabit değil, ana programda tanımlanmış bir değişkendir. Bu yüzden onu kullanan her metoda **parametre** olarak verilmektedir (Bölüm 3, Deney 2).

> **📄 stok.rb**
>
> ```ruby
> def known?(stock, name)
>   stock.key?(name)
> end
>
> def enough?(stock, name, quantity)
>   stock[name] >= quantity
> end
>
> # Gecici deneme satirlari (sonra silinecek):
> p known?({ 'elma' => 10 }, 'elma')
> p known?({ 'elma' => 10 }, 'muz')
> p enough?({ 'kahve' => 3 }, 'kahve', 3)
> p enough?({ 'kahve' => 3 }, 'kahve', 5)
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby stok.rb
> ```

> **🖥️ Çıktı**
>
> ```
> true
> false
> true
> false
> ```

### Adım 3: Tutar

Fiyatlar değişmediği için `PRICES` sabitinde tutulmaktadır; `cost` metodu sabite parametre almadan erişmektedir:

> **📄 stok.rb**
>
> ```ruby
> PRICES = { 'elma' => 12, 'su' => 5, 'kahve' => 75, 'peynir' => 110 }
>
> def cost(name, quantity)
>   PRICES[name] * quantity
> end
>
> # Gecici deneme satirlari (sonra silinecek):
> p cost('elma', 3)
> p cost('kahve', 2)
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby stok.rb
> ```

> **🖥️ Çıktı**
>
> ```
> 36
> 150
> ```

### Adım 4: Satış ve yan etki

`sell!` metodu kendisine verilen stok sözlüğünün **içini** değiştirmektedir. Bölüm 3, Deney 4'te görüldüğü gibi bu değişiklik metottan sonra dışarıda da görülmektedir. Metodun adındaki `!` bu yan etkiyi bildirmektedir. Aşağıdaki denemede `p` olmayan satırlar da bulunmaktadır: önce bir sözlük oluşturulmakta, satış yapılmakta, sonra sözlüğün son hâli yazdırılmaktadır:

> **📄 stok.rb**
>
> ```ruby
> def sell!(stock, name, quantity)
>   stock[name] -= quantity
> end
>
> # Gecici deneme satirlari (sonra silinecek):
> stock = { 'kahve' => 3, 'su' => 24 }
> p sell!(stock, 'kahve', 1)
> p stock
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby stok.rb
> ```

> **🖥️ Çıktı**
>
> ```
> 2
> {"kahve"=>2, "su"=>24}
> ```

İlk çıktı satırı `sell!` metodunun dönüş değeridir (kalan adet). İkinci satır, `stock` sözlüğünün metottan sonra gerçekten değiştiğini göstermektedir.

### Adım 5: Azalanlar

> **📄 stok.rb**
>
> ```ruby
> def low(stock)
>   stock.select { |name, count| count < 3 }.keys
> end
>
> def list_text(list)
>   if list.empty?
>     '-'
>   else
>     list.join(', ')
>   end
> end
>
> # Gecici deneme satirlari (sonra silinecek):
> p low({ 'elma' => 7, 'kahve' => 0, 'peynir' => 1 })
> p list_text([])
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby stok.rb
> ```

> **🖥️ Çıktı**
>
> ```
> ["kahve", "peynir"]
> "-"
> ```

### Adım 6: Ana program

> **📄 stok.rb**
>
> ```ruby
> # ANA PROGRAM
> stock = { 'elma' => 10, 'su' => 24, 'kahve' => 3, 'peynir' => 2 }
> total = 0
> gets.split.each do |item|
>   name = name_of(item)
>   quantity = quantity_of(item)
>   if !known?(stock, name)
>     puts "#{name}: urun yok"
>   elsif !enough?(stock, name, quantity)
>     puts "#{name}: stok yetersiz (#{stock[name]} adet var)"
>   else
>     sell!(stock, name, quantity)
>     total += cost(name, quantity)
>     puts "#{name}: #{quantity} x #{PRICES[name]} = #{cost(name, quantity)} TL"
>   end
> end
> puts "Toplam: #{total} TL"
> puts 'Kalan stok:'
> stock.each { |name, count| puts "  #{name}: #{count}" }
> puts "Azalanlar: #{list_text(low(stock))}"
> ```

- `if` ve `elsif` satırlarındaki `!` işareti **değil** anlamındadır: `!known?(stock, name)`, "ürün bilinmiyorsa" diye okunmaktadır. (Metot adının sonundaki `!` ile karıştırmayınız; o yalnızca bir ad alışkanlığıdır.)
- Denetimlerin **sırası önemlidir**: önce ürünün varlığı, sonra stoğun yeterliliği denetlenmektedir. Sıra değiştirilirse sözlükte olmayan ürün için `nil >= 1` hesaplanmaya çalışılmaktadır (bkz. Sık yapılan hatalar).
- `total` değişkeni döngünün **dışında** `0` olarak başlatılmakta, döngünün içinde artırılmaktadır.

### Tam çözüm

> **📄 stok.rb**
>
> ```ruby
> PRICES = { 'elma' => 12, 'su' => 5, 'kahve' => 75, 'peynir' => 110 }
>
> def name_of(item)
>   item.split(':').first
> end
>
> def quantity_of(item)
>   item.split(':').last.to_i
> end
>
> def known?(stock, name)
>   stock.key?(name)
> end
>
> def enough?(stock, name, quantity)
>   stock[name] >= quantity
> end
>
> def cost(name, quantity)
>   PRICES[name] * quantity
> end
>
> def sell!(stock, name, quantity)
>   stock[name] -= quantity
> end
>
> def low(stock)
>   stock.select { |name, count| count < 3 }.keys
> end
>
> def list_text(list)
>   if list.empty?
>     '-'
>   else
>     list.join(', ')
>   end
> end
>
> # ANA PROGRAM
> stock = { 'elma' => 10, 'su' => 24, 'kahve' => 3, 'peynir' => 2 }
> total = 0
> gets.split.each do |item|
>   name = name_of(item)
>   quantity = quantity_of(item)
>   if !known?(stock, name)
>     puts "#{name}: urun yok"
>   elsif !enough?(stock, name, quantity)
>     puts "#{name}: stok yetersiz (#{stock[name]} adet var)"
>   else
>     sell!(stock, name, quantity)
>     total += cost(name, quantity)
>     puts "#{name}: #{quantity} x #{PRICES[name]} = #{cost(name, quantity)} TL"
>   end
> end
> puts "Toplam: #{total} TL"
> puts 'Kalan stok:'
> stock.each { |name, count| puts "  #{name}: #{count}" }
> puts "Azalanlar: #{list_text(low(stock))}"
> ```

### İş metotlara nasıl bölündü?

| Metot | Görevi | Sözlüğe nasıl erişiyor? |
| --- | --- | --- |
| `name_of`, `quantity_of` | ögeyi parçalamak | erişmiyor |
| `known?`, `enough?` | stoğu denetlemek | `stock` **parametresiyle**, yalnız okuyor |
| `cost` | tutarı hesaplamak | `PRICES` **sabitiyle**, yalnız okuyor |
| `sell!` | stoğu düşürmek | `stock` **parametresiyle**, **değiştiriyor** (`!`) |
| `low` | azalanları bulmak | `stock` **parametresiyle**, yalnız okuyor |
| `list_text` | diziyi yazıya çevirmek | erişmiyor |

### Sık yapılan hatalar

**1. Stok sözlüğünü parametre olarak vermemek**

`known?` metodu `stock` parametresi olmadan yazılmıştır. Ana programdaki `stock` değişkeni metodun içinden görülmediği için Bölüm 3, Deney 1'deki hata alınmıştır. Sabitin aksine, yerel değişkenler metodun içine ancak parametreyle girebilmektedir.

> **⌨️ Terminal**
>
> ```bash
> echo "elma:3" | ruby stok.rb
> ```

> **🖥️ Çıktı**
>
> ```
> stok.rb:12:in `known?': undefined local variable or method `stock' for main:Object (NameError)
>
>   stock.key?(name)
>   ^^^^^
> 	from stok.rb:45:in `block in <main>'
> 	from stok.rb:42:in `each'
> 	from stok.rb:42:in `<main>'
> ```

**2. Stoğu ayrı bir değişkende azaltmak**

`sell!` metodunda adet önce `count` değişkenine alınmış ve `count -= quantity` ile azaltılmıştır. Bu satır yalnızca `count` adına yeni bir sayı bağlamaktadır (Bölüm 3, Deney 4); sözlüğün içi değişmemektedir. Program hata vermemekte ama stok hiç azalmamaktadır: 3 kahve satıldıktan sonra 1 kahve daha satılmış, kalan stokta da kahve hâlâ 3 görünmektedir.

> **⌨️ Terminal**
>
> ```bash
> echo "kahve:3 kahve:1 su:24" | ruby stok.rb
> ```

> **🖥️ Çıktı**
>
> ```
> kahve: 3 x 75 = 225 TL
> kahve: 1 x 75 = 75 TL
> su: 24 x 5 = 120 TL
> Toplam: 420 TL
> Kalan stok:
>   elma: 10
>   su: 24
>   kahve: 3
>   peynir: 2
> Azalanlar: peynir
> ```

**3. Denetimlerin sırasını değiştirmek**

Önce `enough?`, sonra `known?` denetlenmiştir. Sözlükte olmayan `muz` için `stock['muz']` değeri `nil` olduğu için `nil >= 1` hesaplanamamıştır. Bir anahtarın değeri kullanılmadan **önce** varlığı denetlenmelidir.

> **⌨️ Terminal**
>
> ```bash
> echo "elma:3 muz:1" | ruby stok.rb
> ```

> **🖥️ Çıktı**
>
> ```
> elma: 3 x 12 = 36 TL
> stok.rb:16:in `enough?': undefined method `>=' for nil:NilClass (NoMethodError)
>
>   stock[name] >= quantity
>               ^^
> 	from stok.rb:45:in `block in <main>'
> 	from stok.rb:42:in `each'
> 	from stok.rb:42:in `<main>'
> ```

---

## 8. Bitirenler için

Bu egzersizlerde yalnızca şablon ve beklenen çıktı verilmiştir. Klasörünüzde `anagram.rb`, `tekil.rb`, `fiyat.rb`, `oy.rb` ve `mors.rb` dosyalarını oluşturunuz.

### 8.1 Anagram grupları

Harfleri aynı olan kelimelere **anagram** denmektedir (`demo`, `dome`, `mode`). Okunan kelimeler anagram gruplarına ayrılmakta ve birden fazla kelimesi olan her grup tek satırda yazdırılmaktadır. Hafta 11'deki `signature` metodu burada sözlüğün **anahtarı** olarak kullanılmaktadır: aynı imzaya sahip kelimeler aynı kaydın dizisine eklenmektedir.

> **📄 anagram.rb**
>
> ```ruby
> # Kelimenin harflerini kucuk harfe cevirip siralayarak tek dizgi olarak dondurmelidir. (Hafta 11'den tanidik)
> # Ornek: signature('Dome') -> 'demo'
> def signature(word)
> end
>
> # imza => [kelimeler] sozlugu dondurmelidir. Ayni imzali kelimeler ayni diziye eklenmelidir.
> # Ornek: groups(['demo', 'none', 'dome']) -> { 'demo' => ['demo', 'dome'], 'enno' => ['none'] }
> def groups(words)
> end
>
> # Sozlukteki dizilerden 1'den fazla kelimesi olanlari dondurmelidir.
> # Ornek: real_groups({ 'demo' => ['demo', 'dome'], 'enno' => ['none'] }) -> [['demo', 'dome']]
> def real_groups(table)
> end
>
> # Ana program:
> # 1. Kelimeleri gets.split ile okuyunuz.
> # 2. Her anagram grubunu tek satirda, kelimeler arasinda birer boslukla yazdiriniz.
> ```

**Beklenen çıktı**

> **⌨️ Terminal**
>
> ```bash
> echo "demo none tied evil dome mode live fowl veil wolf diet vile edit tide flow neon" | ruby anagram.rb
> ```

> **🖥️ Çıktı**
>
> ```
> demo dome mode
> none neon
> tied diet edit tide
> evil live veil vile
> fowl wolf flow
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "elma alem lame kitap amel" | ruby anagram.rb
> ```

> **🖥️ Çıktı**
>
> ```
> elma alem lame amel
> ```

### 8.2 Tekilleştirme

Okunan kelimeler büyük/küçük harf farkı gözetmeden **tekilleştirilmekte** ve birden fazla geçenler ayrıca yazdırılmaktadır. `uniq` metodu kullanılmamalıdır. İpucu: bir sözlükte aynı anahtar iki kez bulunamaz (Bölüm 2.2).

> **📄 tekil.rb**
>
> ```ruby
> # Kelimeleri buyuk/kucuk harf farki gozetmeden tekillestirip, ilk gorulme sirasiyla dondurmelidir.
> # uniq kullanilmamali, bir sozlugun anahtarlarindan yararlanilmalidir.
> # Ornek: unique_words(['elma', 'Elma', 'kiraz']) -> ['elma', 'kiraz']
> def unique_words(words)
> end
>
> # Birden fazla gecen kelimeleri (kucuk harfle) dondurmelidir.
> # Ornek: repeated(['elma', 'Elma', 'kiraz']) -> ['elma']
> def repeated(words)
> end
>
> # Ana program:
> # 1. Kelimeleri gets.split ile okuyunuz.
> # 2. Tekil kelimeleri ve tekrar edenleri yazdiriniz.
> ```

**Beklenen çıktı**

> **⌨️ Terminal**
>
> ```bash
> echo "elma armut Elma kiraz seftali karpuz karpuz kavun seftali ARMUT" | ruby tekil.rb
> ```

> **🖥️ Çıktı**
>
> ```
> Tekil: elma armut kiraz seftali karpuz kavun
> Tekrar edenler: elma armut seftali karpuz
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "bir iki uc" | ruby tekil.rb
> ```

> **🖥️ Çıktı**
>
> ```
> Tekil: bir iki uc
> Tekrar edenler: 
> ```

### 8.3 Fiyat listesi birleştirme

Bir satırda eski ve yeni fiyat listesi `|` işaretiyle ayrılarak okunmaktadır. İki liste **`merge`** metoduyla tek sözlükte birleştirilmektedir. `merge` iki sözlüğü birleştirmekte; iki sözlükte de bulunan anahtarlarda **ikinci** sözlüğün değeri geçerli olmaktadır. Ardından fiyatı değişen ve listeye yeni eklenen ürünler yazdırılmaktadır.

> **📄 fiyat.rb**
>
> ```ruby
> # ad:fiyat ogelerinden olusan metinden ad => fiyat sozlugu dondurmelidir.
> # Ornek: parse_prices('elma:12 su:5') -> { 'elma' => 12, 'su' => 5 }
> def parse_prices(text)
> end
>
> # Iki listede de olup fiyati degisen urunlerin adlarini dondurmelidir.
> # Ornek: changed({ 'su' => 5, 'kahve' => 75 }, { 'su' => 6, 'kahve' => 75 }) -> ['su']
> def changed(old_prices, new_prices)
> end
>
> # Yalniz yeni listede olan urunlerin adlarini dondurmelidir.
> # Ornek: added({ 'su' => 5 }, { 'su' => 6, 'muz' => 30 }) -> ['muz']
> def added(old_prices, new_prices)
> end
>
> # Ana program:
> # 1. Eski ve yeni listeyi gets.split('|') ile okuyunuz.
> # 2. Iki sozlugu merge ile birlestirip her urunu yazdiriniz.
> # 3. Degisen ve yeni urunleri yazdiriniz.
> ```

**Beklenen çıktı**

> **⌨️ Terminal**
>
> ```bash
> echo "elma:12 su:5 kahve:75 | su:6 kahve:75 muz:30" | ruby fiyat.rb
> ```

> **🖥️ Çıktı**
>
> ```
> elma: 12 TL
> su: 6 TL
> kahve: 75 TL
> muz: 30 TL
> Degisenler: su
> Yeniler: muz
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "cay:40 seker:30 | cay:45 seker:35" | ruby fiyat.rb
> ```

> **🖥️ Çıktı**
>
> ```
> cay: 45 TL
> seker: 35 TL
> Degisenler: cay, seker
> Yeniler: 
> ```

### 8.4 Oy sayımı

Bir sınıf temsilcisi seçiminde verilen oylar tek satırda okunmaktadır; en az iki aday bulunmaktadır. Adaylar oylarına göre (eşitler alfabetik) sıralanıp yazdırılmaktadır. Tek kazanan varsa kazananın adı ve birinciyle ikinci arasındaki farkın etiketi (`basa bas`, `rahat`, `ezici`), en yüksek oyu birden fazla aday aldıysa berabere kalanlar yazdırılmaktadır. Sayma kalıbı Egzersiz 1'den, sıralama `top` metodundan bilinmektedir.

> **📄 oy.rb**
>
> ```ruby
> # Oy dizisinden aday => oy_sayisi sozlugunu olusturup dondurmelidir. tally kullanilmamalidir.
> # Ornek: count_votes(['ali', 'veli', 'ali']) -> { 'ali' => 2, 'veli' => 1 }
> def count_votes(votes)
> end
>
> # Adaylari oya gore buyukten kucuge, esitleri alfabetik siralayip [aday, oy] ciftleri olarak dondurmelidir.
> # Ornek: ranking({ 'veli' => 2, 'ali' => 3, 'ayse' => 2 }) -> [['ali', 3], ['ayse', 2], ['veli', 2]]
> def ranking(counts)
> end
>
> # En yuksek oyu alan adaylarin hepsini dizi olarak dondurmelidir.
> # Ornek: winners({ 'ali' => 3, 'veli' => 2 }) -> ['ali']
> #        winners({ 'ali' => 2, 'veli' => 2 }) -> ['ali', 'veli']
> def winners(counts)
> end
>
> # Birinci ile ikinci aday arasindaki oy farkini dondurmelidir.
> # Ornek: margin({ 'ali' => 3, 'veli' => 2, 'ayse' => 1 }) -> 1
> def margin(counts)
> end
>
> # case/when ile farkin etiketini dondurmelidir: 1 ise 'basa bas', 2-3 ise 'rahat', daha coksa 'ezici'.
> # Ornek: margin_label(1) -> 'basa bas'
> #        margin_label(3) -> 'rahat'
> #        margin_label(4) -> 'ezici'
> def margin_label(margin)
> end
>
> # Ana program:
> # 1. Oylari gets.split ile okuyup sozlugu olusturunuz.
> # 2. Adaylari sirali olarak oylariyla yazdiriniz.
> # 3. Tek kazanan varsa adini ve farkin etiketini, yoksa berabere kalanlari yazdiriniz.
> ```

**Beklenen çıktı**

> **⌨️ Terminal**
>
> ```bash
> echo "ali veli ali ayse veli ali" | ruby oy.rb
> ```

> **🖥️ Çıktı**
>
> ```
> ali: 3
> veli: 2
> ayse: 1
> Kazanan: ali (basa bas)
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "ali veli ali veli" | ruby oy.rb
> ```

> **🖥️ Çıktı**
>
> ```
> ali: 2
> veli: 2
> Beraberlik: ali, veli
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "can can can can can ece" | ruby oy.rb
> ```

> **🖥️ Çıktı**
>
> ```
> can: 5
> ece: 1
> Kazanan: can (ezici)
> ```

### 8.5 Mors alfabesi

Harflerin Mors kodları `MORSE` sabitinde verilmektedir. Okunan her kelime Mors koduna çevrilmekte, harf kodları arasına birer boşluk konmaktadır. Tabloda olmayan karakterler (rakam, noktalama) `?` ile gösterilmektedir. Son satırda kodlar yeniden harflere çevrilmektedir. Geri çevirmek için **kod => harf** biçiminde ters bir sözlük gerekmektedir; bu sözlük `reverse_table` metodunda `MORSE` sabiti dolaşılarak oluşturulmaktadır.

> **📄 mors.rb**
>
> ```ruby
> MORSE = {
>   'a' => '.-', 'b' => '-...', 'c' => '-.-.', 'd' => '-..', 'e' => '.',
>   'f' => '..-.', 'g' => '--.', 'h' => '....', 'i' => '..', 'j' => '.---',
>   'k' => '-.-', 'l' => '.-..', 'm' => '--', 'n' => '-.', 'o' => '---',
>   'p' => '.--.', 'q' => '--.-', 'r' => '.-.', 's' => '...', 't' => '-',
>   'u' => '..-', 'v' => '...-', 'w' => '.--', 'x' => '-..-', 'y' => '-.--',
>   'z' => '--..'
> }
>
> # Harfin MORSE sabitindeki kodunu dondurmelidir. Harf tabloda yoksa '?' dondurmelidir.
> # Ornek: encode_char('s') -> '...'
> #        encode_char('!') -> '?'
> def encode_char(char)
> end
>
> # Kelimeyi kucuk harfe cevirip her harfi kodlamali, kodlari aralarinda birer boslukla dondurmelidir.
> # Ornek: encode('Sos') -> '... --- ...'
> def encode(word)
> end
>
> # MORSE sabitini each ile dolasarak kod => harf sozlugunu olusturup dondurmelidir.
> # Ornek: reverse_table['...'] -> 's'
> #        reverse_table['---'] -> 'o'
> def reverse_table
> end
>
> # Bosluklarla ayrilmis kodlari harflere cevirip tek kelime olarak dondurmelidir.
> # Ters tabloda olmayan kod icin '?' konmalidir.
> # Ornek: decode('... --- ...') -> 'sos'
> #        decode('.- ?') -> 'a?'
> def decode(code)
> end
>
> # Ana program:
> # 1. Kelimeleri gets.split ile okuyunuz.
> # 2. Her kelimeyi kodlanmis haliyle yazdiriniz.
> # 3. Kodlari geri cevirip kelimeleri tek satirda yazdiriniz.
> ```

**Beklenen çıktı**

> **⌨️ Terminal**
>
> ```bash
> echo "sos" | ruby mors.rb
> ```

> **🖥️ Çıktı**
>
> ```
> sos: ... --- ...
> Geri cevrilen: sos
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "Merhaba Dunya!" | ruby mors.rb
> ```

> **🖥️ Çıktı**
>
> ```
> Merhaba: -- . .-. .... .- -... .-
> Dunya!: -.. ..- -. -.-- .- ?
> Geri cevrilen: merhaba dunya?
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "ders 2026" | ruby mors.rb
> ```

> **🖥️ Çıktı**
>
> ```
> ders: -.. . .-. ...
> 2026: ? ? ? ?
> Geri cevrilen: ders ????
> ```
