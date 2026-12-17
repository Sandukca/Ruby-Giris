# Ruby Çalışma Ödevi: Hafta 11

Bu haftanın konusu **bir programı metotlara bölmektir**. Hafta 10 uygulamasında soruların büyük kısmı çözülebilir durumdaydı. Asıl zorluk, işi verilen metotlara paylaştırmakta yaşandı. Bu sayfadaki egzersizler bu beceriyi çalışmanız için hazırlanmıştır.

- **Egzersiz 1** adım adım çözülmüştür. Önce onu okuyup kendiniz yazınız.
- **Egzersiz 2–5** için yalnızca **şablon** (içi boş metotlar) ve **beklenen çıktılar** verilmiştir. Çözümler verilmemiştir. Metotların içini doldurup programınızın çıktısını beklenen çıktıyla karşılaştırınız.

Bu bir **çalışma ödevidir**, teslim edilmeyecektir. Uygulama sınavlarında da benzer bir şablon verilmekte ve metotların içini doldurmanız istenmektedir.

**İçindekiler**

- [1. Metotlara bölmenin kuralları](#1-metotlara-bölmenin-kuralları)
- [2. Programları oluşturma](#2-programları-oluşturma)
- [3. Egzersiz 1: Not karnesi (çözümlü)](#3-egzersiz-1-not-karnesi-çözümlü)
- [4. Egzersiz 2: Süre toplayıcı](#4-egzersiz-2-süre-toplayıcı)
- [5. Egzersiz 3: Palindrom ve anagram](#5-egzersiz-3-palindrom-ve-anagram)
- [6. Egzersiz 4: Sezar şifresi](#6-egzersiz-4-sezar-şifresi)
- [7. Egzersiz 5: Plaka denetimi](#7-egzersiz-5-plaka-denetimi)

**Bu sayfadaki kutular**

Sayfadaki her kutunun üstünde, o kutunun nereye yazılacağını gösteren bir başlık bulunmaktadır:

| Kutu başlığı | Ne yapılmalı |
| --- | --- |
| ⌨️ **Terminal** | Komutu terminale yazınız ve Enter'a basınız. |
| 📄 **dosya adı** (örneğin `not.rb`) | Kodu VS Code'da o dosyaya yazınız ve **Ctrl + S** ile kaydediniz. Bu kod terminale yazılmaz. |
| 🖥️ **Çıktı** | Programın ekrana yazdığı sonuçtur. Kendi programınızın çıktısıyla karşılaştırınız. |

**Kutulardaki kodda, yorumlarda ve çıktılarda Türkçe karakter (ç, ğ, ı, ö, ş, ü) kullanılmamıştır:** `GEÇTİ` yerine `GECTI`, `ögesinden` yerine `ogesinden` yazılmıştır. Kendi programlarınızda da Türkçe karakter kullanmayınız.

**Ruby kodunu yanlışlıkla terminale yapıştırırsanız** terminal Ruby'yi tanımadığı için `command not found` gibi mesajlar vermektedir. Satır başında `>` işareti çıkıp terminal beklerse **Ctrl + C** ile çıkınız.

---

## 1. Metotlara bölmenin kuralları

1. **Her metot tek bir iş yapar.** Metodun adı o işi söylemelidir: `score_of`, `letter`, `passed?`.
2. **Metot ekrana yazmaz, değer döndürür.** Ruby'de metodun son satırındaki değer kendiliğinden döndürülmektedir. `puts` yalnızca ana programda kullanılmalıdır.
3. **Metot, ihtiyacı olan her şeyi parametre olarak alır.** Ana programdaki değişkenler metodun içinden görülemez.
4. **Adı `?` ile biten metot `true` ya da `false` döndürür:** `passed?(score)`.
5. **Küçük metotlar önce yazılır.** Büyük metotlar küçükleri, ana program da büyükleri kullanır.
6. **Her metot tek başına denenir.** Dosyanın sonuna geçici olarak `p metot_adi(ornek)` yazıp çalıştırınız, sonucu şablondaki örnekle karşılaştırınız.
7. **Ana program kısa kalır:** oku → her öge için metotları çağır → yazdır.

### `puts` ile döndürmek arasındaki fark

2. kural en sık karıştırılan kuraldır. Aşağıdaki iki metot ekranda aynı sayıyı görüyor gibidir, ama yalnızca ikincisi bir değer **döndürmektedir**:

> **📄 deneme.rb**
>
> ```ruby
> def double_and_print(number)
>   puts "metodun icindeki puts -> #{number * 2}"
> end
>
> def double(number)
>   number * 2
> end
>
> first = double_and_print(5)
> second = double(5)
> print 'p first               -> '
> p first
> print 'p second              -> '
> p second
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby deneme.rb
> ```

> **🖥️ Çıktı**
>
> ```
> metodun icindeki puts -> 10
> p first               -> nil
> p second              -> 10
> ```

Her satırın solundaki ön ek, o satırı hangi komutun yazdığını göstermektedir. `print` komutu `puts` gibidir ama satır sonuna geçmediği için ardından gelen `p` aynı satıra yazmaktadır.

`double_and_print(5)` sayıyı ekrana yazmakta (1. satır) ama `nil` döndürmektedir; bu yüzden `first` değişkeninde hiçbir şey yoktur. `double(5)` ise `10` döndürmektedir ve bu değer başka bir metotta, bir karşılaştırmada ya da enterpolasyonda kullanılabilmektedir.

### Şablonla çalışma adımları

1. Soruyu ve beklenen çıktıyı okuyunuz.
2. Şablonu dosyaya kopyalayınız. Hiçbir metodun adını ya da parametresini değiştirmeyiniz.
3. En üstteki (en küçük) metottan başlayınız. Metodun üstündeki yorumu okuyunuz, içini yazınız.
4. Dosyanın sonuna `p` ile deneme satırı yazıp çalıştırınız. Sonuç yorumdaki örnekle aynı mı?
5. Bütün metotlar bitince deneme satırlarını siliniz ve ana programı yazınız.
6. Programı sayfadaki girdilerle çalıştırıp çıktıyı karşılaştırınız.

---

## 2. Programları oluşturma

> **⌨️ Terminal**
>
> ```bash
> cd /mnt/c/Users/vagrant/Desktop                        # okul bilgisayarinda masaustune gitmektedir
> mkdir Hafta11                                           # Hafta11 adinda bir klasor olusturmaktadir
> cd Hafta11                                              # Hafta11 klasorune girmektedir
> touch not.rb sure.rb kelime.rb sezar.rb plaka.rb        # bes bos dosya olusturmaktadir
> code .                                                  # klasoru VS Code editorunde acmaktadir
> ```

Programlar girdiyi `gets` ile okumaktadır. Sayfadaki örneklerde girdi `echo "..." | ruby dosya.rb` biçiminde verilmektedir. Bu kullanımı hatırlamak için [Hafta 9 ödevindeki uyarıya](Hafta-9-Odev.md#uyarı-girdiyi-echo-ve--ile-verme) bakabilirsiniz.

---

## 3. Egzersiz 1: Not karnesi (çözümlü)

Bir dersin notları tek satırda, `ad:not` biçiminde ve aralarında boşlukla verilmektedir. Her öğrenci için notu, harf notunu ve geçip geçmediğini; en sonda da sınıf ortalamasını, geçenlerin sayısını ve en yüksek notu alanı yazdırınız.

| Not | Harf |
| --- | --- |
| 90 ve üstü | AA |
| 75–89 | BB |
| 60–74 | CC |
| 50–59 | DD |
| 50'den az | FF |

50 ve üstü **GECTI**, altı **KALDI** sayılmaktadır. Ortalama virgülden sonra 1 basamakla yazılmaktadır. En yüksek not birden fazla kişideyse ilk girilen yazılmaktadır.

**Beklenen çıktı**

> **⌨️ Terminal**
>
> ```bash
> echo "Ali:85 Ayse:92 Can:40 Deniz:67" | ruby not.rb
> ```

> **🖥️ Çıktı**
>
> ```
> Ali: 85 BB GECTI
> Ayse: 92 AA GECTI
> Can: 40 FF KALDI
> Deniz: 67 CC GECTI
> Ortalama: 71.0
> Gecen: 3/4
> En yuksek: Ayse (92)
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "Ece:50 Mert:49" | ruby not.rb
> ```

> **🖥️ Çıktı**
>
> ```
> Ece: 50 DD GECTI
> Mert: 49 FF KALDI
> Ortalama: 49.5
> Gecen: 1/2
> En yuksek: Ece (50)
> ```

### Şablon

> **📄 not.rb**
>
> ```ruby
> # Bir `ad:not` ogesinden adi dondurmelidir.
> # Ornek: name_of('Ali:85') -> 'Ali'
> def name_of(entry)
> end
>
> # Bir `ad:not` ogesinden notu sayi olarak dondurmelidir.
> # Ornek: score_of('Ali:85') -> 85
> def score_of(entry)
> end
>
> # Notun harf karsiligini dondurmelidir:
> # 90 ve ustu AA, 75 ve ustu BB, 60 ve ustu CC, 50 ve ustu DD, alti FF.
> # Ornek: letter(92) -> 'AA'
> #        letter(67) -> 'CC'
> #        letter(40) -> 'FF'
> def letter(score)
> end
>
> # Not 50 ya da ustuyse true, degilse false dondurmelidir.
> # Ornek: passed?(50) -> true
> #        passed?(49) -> false
> def passed?(score)
> end
>
> # Not dizisinin ortalamasini, virgulden sonra 1 basamakla dondurmelidir.
> # Ornek: average([85, 92, 40, 67]) -> 71.0
> def average(scores)
> end
>
> # Ana program:
> # 1. Ogeleri gets.split ile bir diziye okuyunuz.
> # 2. Her oge icin "Ad: not harf GECTI/KALDI" satirini yazdiriniz.
> # 3. Notlari map ile ayri bir diziye aliniz.
> # 4. Ortalamayi, gecenlerin sayisini ve en yuksek notu alani yazdiriniz.
> ```

### Ruby bir dosyayı nasıl çalıştırır?

Adımlara geçmeden önce Ruby'nin bir dosyayı nasıl çalıştırdığını görmek gerekmektedir. Bunun için `icra.rb` adında ayrı bir dosya oluşturunuz:

> **⌨️ Terminal**
>
> ```bash
> touch icra.rb
> ```

**Deney 1: Yalnızca metot tanımları**

Aşağıdaki dosyada üç metot tanımlıdır. Her metodun ilk satırına, **yalnızca bu deney için**, çalıştığını ekrana yazan bir `puts` eklenmiştir (normalde metotlar ekrana yazmamaktadır).

> **📄 icra.rb**
>
> ```ruby
> def square(number)
>   puts '  -> square calisti'
>   number * number
> end
>
> def double(number)
>   puts '  -> double calisti'
>   number * 2
> end
>
> def half(number)
>   puts '  -> half calisti'
>   number / 2
> end
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby icra.rb
> ```

Terminal hiçbir şey yazmadan yeni komut satırına dönmektedir. Program hata vermeden bitmiştir ama ekrana **hiçbir şey yazmamıştır**. Devam etmeden önce düşününüz: metotların içinde `puts` olduğu hâlde neden hiçbir satır yazılmamıştır?

<details>
<summary><b>Cevabı görmek için tıklayınız</b></summary>

`def ... end` bloğu bir **tanımdır**, bir emir değildir. Ruby dosyayı yukarıdan aşağıya okurken her tanımda yalnızca "`square` adında, `number` parametresi alan bir metot var" bilgisini kaydetmektedir. Metodun içindeki satırlar o anda **çalıştırılmamaktadır**. Dosyada metotları çağıran bir satır olmadığı için hiçbir metot çalışmamış, program da sessizce bitmiştir.

Bir yemek tarifi gibi düşünebilirsiniz: tarifi deftere yazmak yemeği pişirmek demek değildir. Yemek ancak biri "şimdi bunu pişir" dediğinde pişmektedir.

</details>

**Deney 2: Ana programdan iki metodu çağırmak**

Aynı dosyanın **en altına** şu satırları ekleyiniz. Bu satırlar programın **ana programıdır**: hangi metodun, hangi sırayla, hangi değerle çalışacağına bu blok karar vermektedir.

> **📄 icra.rb**
>
> ```ruby
> def square(number)
>   puts '  -> square calisti'
>   number * number
> end
>
> def double(number)
>   puts '  -> double calisti'
>   number * 2
> end
>
> def half(number)
>   puts '  -> half calisti'
>   number / 2
> end
>
> # ---- Ana program: icra buradan baslamaktadir ----
> puts 'Ana program basladi'
> p double(5)
> p square(3)
> puts 'Ana program bitti'
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby icra.rb
> ```

> **🖥️ Çıktı**
>
> ```
> Ana program basladi
>   -> double calisti
> 10
>   -> square calisti
> 9
> Ana program bitti
> ```

Çıktıdan şunlar görülmektedir:

1. Ruby metot tanımlarını geçip **ilk çalıştırılabilir satıra**, `puts 'Ana program basladi'` satırına gelince ekrana yazmaya başlamıştır.
2. `double(5)` çağrısında Ruby `double` metodunun içine girmiş, `10` değerini alıp ana programa geri dönmüş, `p` de bu değeri yazmıştır.
3. `square` metodu `double` metodundan **önce tanımlandığı hâlde sonra çalışmıştır**. Sırayı tanımların yeri değil, ana programdaki çağrıların sırası belirlemektedir.
4. `half` metodu **hiç çalışmamıştır**, çünkü onu çağıran bir satır yoktur.

Bu yüzden çağrılmayan bir metodun içindeki yanlışlık, program çalıştırıldığında fark edilmeyebilmektedir. Aşağıdaki adımlarda her metodu yazdıktan sonra dosyanın sonuna `p` ile **geçici bir çağrı** eklememizin sebebi budur: metodu çalıştırıp sonucunu görmenin tek yolu onu çağırmaktır.

### Adım 1: Ögeyi parçalayan metotlar

`'Ali:85'.split(':')` ifadesi `['Ali', '85']` dizisini vermektedir. Adı bu dizinin ilk, notu son elemanından almak yeterlidir. Not dizgi olarak geldiği için `to_i` ile sayıya çevrilmelidir.

> **📄 not.rb**
>
> ```ruby
> def name_of(entry)
>   entry.split(':').first
> end
>
> def score_of(entry)
>   entry.split(':').last.to_i
> end
>
> # Gecici deneme satirlari (sonra silinecek):
> p name_of('Ali:85')
> p score_of('Ali:85')
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby not.rb
> ```

> **🖥️ Çıktı**
>
> ```
> "Ali"
> 85
> ```

Çıktıda `"Ali"` tırnaklı, `85` tırnaksızdır: birincisi dizgi, ikincisi sayıdır. Tam istediğimiz budur.

### Adım 2: Notla ilgili kararlar

`letter` metodu bir `if`/`elsif` zinciridir. Her daldaki dizgi, metodun son ifadesi olduğu için kendiliğinden döndürülmektedir; `puts` yazılmamaktadır. Koşullar büyükten küçüğe sıralandığı için `score >= 75` dalına yalnızca 90'dan küçük notlar gelmektedir.

> **📄 not.rb**
>
> ```ruby
> def letter(score)
>   if score >= 90
>     'AA'
>   elsif score >= 75
>     'BB'
>   elsif score >= 60
>     'CC'
>   elsif score >= 50
>     'DD'
>   else
>     'FF'
>   end
> end
>
> def passed?(score)
>   score >= 50
> end
>
> # Gecici deneme satirlari (sonra silinecek):
> p letter(92)
> p letter(67)
> p letter(40)
> p passed?(50)
> p passed?(49)
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby not.rb
> ```

> **🖥️ Çıktı**
>
> ```
> "AA"
> "CC"
> "FF"
> true
> false
> ```

### Adım 3: Dizi alan metot

`average` metodu tek bir not değil, **notların dizisini** almaktadır. `sum` tam sayı döndürdüğü için bölmeden önce `to_f` ile ondalıklı sayıya çevrilmektedir, yoksa `284 / 4` işlemi küsuratı atmaktadır.

> **📄 not.rb**
>
> ```ruby
> def average(scores)
>   (scores.sum.to_f / scores.size).round(1)
> end
>
> # Gecici deneme satirlari (sonra silinecek):
> p average([85, 92, 40, 67])
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby not.rb
> ```

> **🖥️ Çıktı**
>
> ```
> 71.0
> ```

### Adım 4: Ana program

Bütün metotlar denendikten sonra deneme satırları silinmekte ve ana program yazılmaktadır. Ana program hiçbir hesap yapmamakta, yalnızca metotları çağırmaktadır. Aşağıdaki çözümde dosyanın iki bölümü ve icranın nasıl ilerlediği yorum satırlarıyla açıklanmıştır. Yorumları kendi dosyanıza yazmanız gerekmemektedir.

> **📄 not.rb**
>
> ```ruby
> # ============================================================
> # 1. BOLUM: METOT TANIMLARI
> # Ruby bu bolumu okurken her def ... end blogunu yalnizca
> # kaydetmektedir. Metotlarin icindeki satirlar burada
> # CALISMAMAKTADIR; ancak 2. bolumde cagrildiklarinda calismaktadir.
> # ============================================================
>
> def name_of(entry)
>   entry.split(':').first
> end
>
> def score_of(entry)
>   entry.split(':').last.to_i
> end
>
> def letter(score)
>   if score >= 90
>     'AA'
>   elsif score >= 75
>     'BB'
>   elsif score >= 60
>     'CC'
>   elsif score >= 50
>     'DD'
>   else
>     'FF'
>   end
> end
>
> def passed?(score)
>   score >= 50
> end
>
> def average(scores)
>   (scores.sum.to_f / scores.size).round(1)
> end
>
> # ============================================================
> # 2. BOLUM: ANA PROGRAM (isi yoneten blok)
> # Programin icrasi buradan baslamaktadir. Ruby satirlari
> # yukaridan asagiya calistirmaktadir. Bir metot cagrisina
> # gelince o metodun icine girmekte, metodun dondurdugu degeri
> # alip kaldigi yere geri donmektedir.
> # ============================================================
>
> # a) Girdiyi oku: 'Ali:85 Can:40' -> ['Ali:85', 'Can:40']
> entries = gets.split
>
> # b) Her oge icin bir satir yazdir
> entries.each do |entry|
>   score = score_of(entry)                         # score_of calisir, sayi doner
>   result = passed?(score) ? 'GECTI' : 'KALDI'     # passed? calisir, true/false doner
>   puts "#{name_of(entry)}: #{score} #{letter(score)} #{result}"
> end
>
> # c) Ozet bilgileri hesapla ve yazdir
> scores = entries.map { |entry| score_of(entry) }
> best = entries.max_by { |entry| score_of(entry) }
> puts "Ortalama: #{average(scores)}"
> puts "Gecen: #{scores.select { |score| passed?(score) }.size}/#{scores.size}"
> puts "En yuksek: #{name_of(best)} (#{score_of(best)})"
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "Ali:85 Ayse:92 Can:40 Deniz:67" | ruby not.rb
> ```

> **🖥️ Çıktı**
>
> ```
> Ali: 85 BB GECTI
> Ayse: 92 AA GECTI
> Can: 40 FF KALDI
> Deniz: 67 CC GECTI
> Ortalama: 71.0
> Gecen: 3/4
> En yuksek: Ayse (92)
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "Ece:50 Mert:49" | ruby not.rb
> ```

> **🖥️ Çıktı**
>
> ```
> Ece: 50 DD GECTI
> Mert: 49 FF KALDI
> Ortalama: 49.5
> Gecen: 1/2
> En yuksek: Ece (50)
> ```

### İş metotlara nasıl bölündü?

| Metot | Tek işi | Neyi döndürür | Kim kullanır |
| --- | --- | --- | --- |
| `name_of(entry)` | Ögeden adı almak | Dizgi | Ana program |
| `score_of(entry)` | Ögeden notu almak | Sayı | Ana program (`map`, `max_by` içinde de) |
| `letter(score)` | Harf notunu bulmak | Dizgi | Ana program |
| `passed?(score)` | Geçti mi? | `true` / `false` | Ana program (`select` içinde de) |
| `average(scores)` | Ortalamayı hesaplamak | Ondalıklı sayı | Ana program |
| Ana program | Okumak, her öge için satır yazmak, özet | | |

### Sık yapılan hatalar

Aşağıdaki çıktılar, çözümde ilgili satır değiştirilerek elde edilmiştir.

**1. Metotta `puts` kullanmak**

`letter` metodunda her dalda `puts 'AA'` gibi yazılırsa harf notu yanlış yerde ekrana yazılmakta, metot da `nil` döndürdüğü için satırda harf notunun yeri boş kalmaktadır.

> **⌨️ Terminal**
>
> ```bash
> echo "Ali:85 Can:40" | ruby not.rb
> ```

> **🖥️ Çıktı**
>
> ```
> BB
> Ali: 85  GECTI
> FF
> Can: 40  KALDI
> Ortalama: 62.5
> Gecen: 1/2
> En yuksek: Ali (85)
> ```

**2. Ana programdaki değişkeni metotta kullanmak**

`average` metodu parametresiz yazılıp içinde ana programdaki `scores` kullanılırsa Ruby bu değişkeni tanımamaktadır. Metot, ihtiyacı olanı parametre olarak almalıdır.

> **⌨️ Terminal**
>
> ```bash
> echo "Ali:85 Can:40" | ruby not.rb
> ```

> **🖥️ Çıktı**
>
> ```
> Ali: 85 BB GECTI
> Can: 40 FF KALDI
> not.rb:28:in `average': undefined local variable or method `scores' for main:Object (NameError)
>
>   (scores.sum.to_f / scores.size).round(1)
>    ^^^^^^
> Did you mean?  score_of
> 	from not.rb:40:in `<main>'
> ```

**3. Sayıya çevirmeyi unutmak**

`score_of` metodunda `to_i` unutulursa not dizgi olarak kalmakta ve `>=` ile sayıyla karşılaştırılamamaktadır.

> **⌨️ Terminal**
>
> ```bash
> echo "Ali:85 Can:40" | ruby not.rb
> ```

> **🖥️ Çıktı**
>
> ```
> not.rb:24:in `>=': comparison of String with 50 failed (ArgumentError)
>
>   score >= 50
>            ^^
> 	from not.rb:24:in `passed?'
> 	from not.rb:34:in `block in <main>'
> 	from not.rb:32:in `each'
> 	from not.rb:32:in `<main>'
> ```

**4. Metodu tanımlamadan önce çağırmak**

Ruby dosyayı yukarıdan aşağıya çalıştırmaktadır ([Ruby bir dosyayı nasıl çalıştırır?](#ruby-bir-dosyayı-nasıl-çalıştırır)). Ana program metotlardan önce yazılırsa, çağrılan metot henüz tanımlanmamış (kaydedilmemiş) olmaktadır. Metotlar dosyanın üstünde, ana program altta olmalıdır.

> **⌨️ Terminal**
>
> ```bash
> echo "Ali:85 Can:40" | ruby not.rb
> ```

> **🖥️ Çıktı**
>
> ```
> not.rb:3:in `block in <main>': undefined method `score_of' for main:Object (NoMethodError)
>
>   score = score_of(entry)
>           ^^^^^^^^
> 	from not.rb:2:in `each'
> 	from not.rb:2:in `<main>'
> ```

---

## 4. Egzersiz 2: Süre toplayıcı

Bir öğrencinin gün içinde ders çalıştığı süreler `saat:dakika` biçiminde, aralarında boşlukla verilmektedir. Her sürenin kaç dakika olduğunu, toplam süreyi `saat:dakika` biçiminde ve en uzun süreyi yazdırınız. Dakika kısmı 10'dan küçükse başına `0` konmaktadır (`4:05`). En uzun süre birden fazlaysa ilk girilen yazılmaktadır.

### Şablon

> **📄 sure.rb**
>
> ```ruby
> # saat:dakika bicimindeki sureyi dakikaya cevirip dondurmelidir.
> # Ornek: to_minutes('1:30') -> 90
> #        to_minutes('0:45') -> 45
> def to_minutes(time)
> end
>
> # Dakikayi saat:dakika biciminde dizgi olarak dondurmelidir.
> # Dakika kismi 10'dan kucukse basina 0 konmalidir.
> # Ornek: to_text(260) -> '4:20'
> #        to_text(65) -> '1:05'
> def to_text(minutes)
> end
>
> # Sure dizisindeki surelerin toplamini dakika olarak dondurmelidir.
> # Ornek: total(['1:30', '0:45', '2:05']) -> 260
> def total(times)
> end
>
> # Ana program:
> # 1. Sureleri gets.split ile bir diziye okuyunuz.
> # 2. Her sure icin "<sure> = <dakika> dakika" satirini yazdiriniz.
> # 3. Toplam sureyi saat:dakika biciminde yazdiriniz.
> # 4. En uzun sureyi yazdiriniz.
> ```

### Beklenen çıktı

> **⌨️ Terminal**
>
> ```bash
> echo "1:30 0:45 2:05" | ruby sure.rb
> ```

> **🖥️ Çıktı**
>
> ```
> 1:30 = 90 dakika
> 0:45 = 45 dakika
> 2:05 = 125 dakika
> Toplam: 4:20
> En uzun: 2:05
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "0:20 0:45 0:40" | ruby sure.rb
> ```

> **🖥️ Çıktı**
>
> ```
> 0:20 = 20 dakika
> 0:45 = 45 dakika
> 0:40 = 40 dakika
> Toplam: 1:45
> En uzun: 0:45
> ```

**İpucu:** `'1:30'.split(':')` ifadesi `['1', '30']` vermektedir. `260 / 60` işlemi `4`, `260 % 60` işlemi `20` sonucunu vermektedir. `total` metodunu yazarken `to_minutes` metodunu kullanınız.

---

## 5. Egzersiz 3: Palindrom ve anagram

Tek satırda kelimeler verilmektedir. Tersten de aynı okunan kelimeleri (**palindrom**) ve **ilk kelimenin anagramlarını**, yani aynı harflerin başka bir sırayla dizilmesiyle oluşan kelimeleri yazdırınız. Büyük/küçük harf farkı gözetilmemektedir. Tek harfli kelimeler palindrom sayılmamaktadır. Bulunamazsa `-` yazılmaktadır. Kelimelerde Türkçe karakter kullanmayınız.

### Şablon

> **📄 kelime.rb**
>
> ```ruby
> # Kelime 1 harften uzunsa ve buyuk/kucuk harf farki gozetmeden
> # tersten de ayni okunuyorsa true, degilse false dondurmelidir.
> # Ornek: palindrome?('Kayak') -> true
> #        palindrome?('elma') -> false
> #        palindrome?('a') -> false
> def palindrome?(word)
> end
>
> # Kelimenin harflerini kucuk harfe cevirip alfabetik siralamali ve
> # tek bir dizgi olarak dondurmelidir.
> # Ornek: signature('elma') -> 'aelm'
> #        signature('Lame') -> 'aelm'
> def signature(word)
> end
>
> # Iki kelimenin harfleri ayniysa (signature esitse) true dondurmelidir.
> # Ayni kelime (buyuk/kucuk harf farki gozetmeden) anagram sayilmamalidir.
> # Ornek: anagram?('elma', 'alem') -> true
> #        anagram?('elma', 'Elma') -> false
> #        anagram?('elma', 'elmas') -> false
> def anagram?(first, second)
> end
>
> # Diziyi virgul ve boslukla birlestirip dondurmelidir. Dizi bossa '-' dondurmelidir.
> # Ornek: list_text(['kayak', 'ses']) -> 'kayak, ses'
> #        list_text([]) -> '-'
> def list_text(words)
> end
>
> # Ana program:
> # 1. Kelimeleri gets.split ile bir diziye okuyunuz.
> # 2. Palindrom olan kelimeleri select ile secip yazdiriniz.
> # 3. Ilk kelimenin anagramlarini select ile secip yazdiriniz.
> ```

### Beklenen çıktı

> **⌨️ Terminal**
>
> ```bash
> echo "elma kayak alem ses amel Elma lame a" | ruby kelime.rb
> ```

> **🖥️ Çıktı**
>
> ```
> Palindromlar: kayak, ses
> elma kelimesinin anagramlari: alem, amel, lame
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "kitap ses" | ruby kelime.rb
> ```

> **🖥️ Çıktı**
>
> ```
> Palindromlar: ses
> kitap kelimesinin anagramlari: -
> ```

**İpucu:** İki kelimenin harfleri sıralanınca aynı dizgi çıkıyorsa bu kelimeler anagramdır: `'elma'` ve `'alem'` için sıralı harfler `'aelm'` olmaktadır. `anagram?` metodunu yazarken `signature` metodunu kullanınız.

---

## 6. Egzersiz 4: Sezar şifresi

Sezar şifresinde her harf alfabede belirli bir sayı kadar ileri kaydırılmaktadır. 3 adım kaydırmada `a` → `d`, `b` → `e`, ..., `x` → `a`, `y` → `b`, `z` → `c` olmaktadır. Girdinin ilk ögesi kaydırma sayısı, geri kalanı kelimelerdir. Metni şifreleyip yazdırınız, ardından şifreli metni **aynı metotla** geri çözüp yazdırınız. Yalnızca küçük harfler (`a`–`z`) kaydırılmaktadır, diğer karakterler olduğu gibi kalmaktadır.

### Şablon

> **📄 sezar.rb**
>
> ```ruby
> # Kucuk harfi (a-z) alfabede shift kadar kaydirip dondurmelidir. z'den sonra a gelir.
> # Karakter kucuk harf degilse oldugu gibi dondurmelidir.
> # Ornek: shift_char('a', 3) -> 'd'
> #        shift_char('y', 3) -> 'b'
> #        shift_char('d', -3) -> 'a'
> #        shift_char('!', 3) -> '!'
> def shift_char(char, shift)
> end
>
> # Kelimenin her karakterini kaydirip sifreli kelimeyi dondurmelidir.
> # Ornek: encrypt_word('merhaba', 3) -> 'phukded'
> def encrypt_word(word, shift)
> end
>
> # Kelime dizisindeki her kelimeyi sifreleyip, aralarinda birer boslukla
> # tek bir dizgi olarak dondurmelidir.
> # Ornek: encrypt(['merhaba', 'dunya'], 3) -> 'phukded gxqbd'
> def encrypt(words, shift)
> end
>
> # Ana program:
> # 1. Girdiyi gets.split ile bir diziye okuyunuz.
> # 2. Ilk oge kaydirma sayisidir (tokens.first.to_i), geri kalanlar kelimelerdir (tokens.last(tokens.size - 1)).
> # 3. Sifreli metni yazdiriniz.
> # 4. Sifreli metni ayni metotla, kaydirma sayisinin eksilisiyle cozup yazdiriniz.
> ```

### Beklenen çıktı

> **⌨️ Terminal**
>
> ```bash
> echo "3 merhaba dunya xyz" | ruby sezar.rb
> ```

> **🖥️ Çıktı**
>
> ```
> Sifreli: phukded gxqbd abc
> Cozulmus: merhaba dunya xyz
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "13 ruby programlama" | ruby sezar.rb
> ```

> **🖥️ Çıktı**
>
> ```
> Sifreli: ehol cebtenzynzn
> Cozulmus: ruby programlama
> ```

**İpucu:** Bir harfin alfabedeki sırası `char.ord - 'a'.ord` ile bulunmaktadır (`'a'` → 0, `'z'` → 25). Sıraya kaydırma eklenip `% 26` alınınca `z`'den sonra başa dönülmektedir. Ruby'de `-1 % 26` sonucu `25` olduğu için geri kaydırma da aynı formülle çalışmaktadır. Sıra `+ 'a'.ord` ve `chr` ile tekrar harfe çevrilmektedir.

---

## 7. Egzersiz 5: Plaka denetimi

Türkiye'deki araç plakaları boşluksuz olarak verilmektedir. Bir plaka şu kurallara uymalıdır:

- İlk iki karakter **il kodudur**: iki rakam, değeri 01–81 arası.
- Ardından **1–3 büyük harf** (`A`–`Z`) gelmektedir.
- En sonda **2–4 rakam** bulunmaktadır. Harfler ile rakamlar birbirine karışmamalıdır.

Geçerli plakaları `55 ABC 123` biçiminde düzenleyerek, geçersizleri `GECERSIZ` olarak yazdırınız. En sonda geçerli plaka sayısını ve bunların kaçının Samsun (55) plakası olduğunu yazdırınız.

### Şablon

> **📄 plaka.rb**
>
> ```ruby
> # Karakter buyuk harf (A-Z) ise true, degilse false dondurmelidir. (Hafta 10'dan tanidik)
> # Ornek: upper?('K') -> true
> #        upper?('k') -> false
> def upper?(char)
> end
>
> # Karakter rakam (0-9) ise true, degilse false dondurmelidir. (Hafta 10'dan tanidik)
> # Ornek: digit?('7') -> true
> def digit?(char)
> end
>
> # Plakanin ilk iki karakteri rakamsa ve 01-81 arasinda bir il koduysa true dondurmelidir.
> # Ornek: city_ok?('55ABC123') -> true
> #        city_ok?('99XY12') -> false
> #        city_ok?('5A') -> false
> def city_ok?(plate)
> end
>
> # Plakanin ilk iki karakterinden sonraki karakterleri dizi olarak dondurmelidir.
> # Ornek: rest_of('55ABC123') -> ['A', 'B', 'C', '1', '2', '3']
> def rest_of(plate)
> end
>
> # Karakter dizisinde 1-3 buyuk harf ve ardindan 2-4 rakam varsa true dondurmelidir.
> # Harfler rakamlardan once gelmeli, araya karismamalidir.
> # Ornek: body_ok?(['A', 'B', 'C', '1', '2', '3']) -> true
> #        body_ok?(['A', 'B', '1', 'C', '2', '3']) -> false
> def body_ok?(rest)
> end
>
> # Plaka hem il kodu hem de harf/rakam kuralina uyuyorsa true dondurmelidir.
> # Ornek: valid_plate?('55ABC123') -> true
> #        valid_plate?('34ab567') -> false
> def valid_plate?(plate)
> end
>
> # Gecerli plakayi il kodu, harfler ve rakamlar arasina birer bosluk koyarak dondurmelidir.
> # Ornek: format_plate('55ABC123') -> '55 ABC 123'
> def format_plate(plate)
> end
>
> # Ana program:
> # 1. Plakalari gets.split ile bir diziye okuyunuz.
> # 2. Her plaka icin "<plaka> -> <duzenli plaka>" ya da "<plaka>: GECERSIZ" satirini yazdiriniz.
> # 3. Gecerli plaka sayisini ve bunlardan kacinin Samsun (55) plakasi oldugunu yazdiriniz.
> ```

### Beklenen çıktı

> **⌨️ Terminal**
>
> ```bash
> echo "55ABC123 06A1234 99XY12 34ab567 55KL09 06AB1C23 34ABCD12" | ruby plaka.rb
> ```

> **🖥️ Çıktı**
>
> ```
> 55ABC123 -> 55 ABC 123
> 06A1234 -> 06 A 1234
> 99XY12: GECERSIZ
> 34ab567: GECERSIZ
> 55KL09 -> 55 KL 09
> 06AB1C23: GECERSIZ
> 34ABCD12: GECERSIZ
> Gecerli: 3/7, Samsun: 2
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "55T1234" | ruby plaka.rb
> ```

> **🖥️ Çıktı**
>
> ```
> 55T1234 -> 55 T 1234
> Gecerli: 1/1, Samsun: 1
> ```

**İpucu:** `body_ok?` metodunda büyük harfleri ve rakamları `select` ile ayrı dizilere ayırınız. Harfler rakamlardan önce ve karışmadan geliyorsa, harflerin ve rakamların `join` ile birleşimi kalan karakterlerin `join` ile birleşimine eşit olmaktadır. Bu egzersiz sayfanın en zor egzersizidir; diğerlerini bitirdikten sonra deneyiniz.
