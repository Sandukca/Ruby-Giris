# Ruby Çalışma Ödevi: Hafta 10

Bu haftanın konusu **dizgiler ve dizilerdir**. Sayfa üç kısımdan oluşmaktadır:

1. **Ödev:** Barkod doğrulayıcı programın metni ve örnekleri (1–3).
2. **Konu tekrarı:** Ödev için gereken dizgi ve dizi konuları, bol örnekle (4–26). Her konunun sonunda "Kendiniz deneyiniz" soruları vardır.
3. **Ödevin çözümü:** Çözüm, sık yapılan hatalar ve ödevi bitirenler için ek egzersizler (27–30).

Bu bir **çalışma ödevidir**, teslim edilmeyecektir. Önce ödev metnini okuyunuz, sonra konu tekrarı bölümlerini çalışınız ve programı kendiniz yazmaya çalışınız. Çözüme ancak bundan sonra bakmanız tavsiye edilmektedir.

**İçindekiler**

**Ödev**

- [1. Ödev: Barkod Doğrulayıcı](#1-ödev-barkod-doğrulayıcı)
- [2. Programı oluşturma ve çalıştırma](#2-programı-oluşturma-ve-çalıştırma)
- [3. Örnekler](#3-örnekler)

**Konu tekrarı: Dizgiler**

- [4. Dizgi ve dizgi enterpolasyonu](#4-dizgi-ve-dizgi-enterpolasyonu)
- [5. Karakter ve ASCII tablo](#5-karakter-ve-ascii-tablo)
- [6. Temel dizgi metotları](#6-temel-dizgi-metotları)
- [7. Dizgi birleştirme](#7-dizgi-birleştirme)
- [8. Dizgi ile sayı arasında dönüşüm](#8-dizgi-ile-sayı-arasında-dönüşüm)
- [9. Karakterlere indisle erişme](#9-karakterlere-indisle-erişme)
- [10. Örnek programlar](#10-örnek-programlar)
- [11. Kendiniz deneyiniz: dizgiler](#11-kendiniz-deneyiniz-dizgiler)

**Konu tekrarı: Diziler**

- [12. Diziler ve indisler](#12-diziler-ve-indisler)
- [13. Söz dizimi ve değer atama](#13-söz-dizimi-ve-değer-atama)
- [14. Temel metotlar ve negatif indisler](#14-temel-metotlar-ve-negatif-indisler)
- [15. Diziye eleman eklemek](#15-diziye-eleman-eklemek)
- [16. Dizgiden diziye, diziden dizgiye: `split` ve `join`](#16-dizgiden-diziye-diziden-dizgiye-split-ve-join)
- [17. Dizide dolaşmak: `each` ve `each_with_index`](#17-dizide-dolaşmak-each-ve-each_with_index)
- [18. Bloklar](#18-bloklar)
- [19. Seçme: `select`, `reject`, `find`](#19-seçme-select-reject-find)
- [20. Eşleme: `map`](#20-eşleme-map)
- [21. Koleksiyon predikatörleri: `all?`, `any?`, `one?`, `none?`](#21-koleksiyon-predikatörleri-all-any-one-none)
- [22. Sıralama: `sort`, `sort_by`](#22-sıralama-sort-sort_by)
- [23. Ünlemli metotlar](#23-ünlemli-metotlar)
- [24. Kullanıcıdan diziye değer okumak](#24-kullanıcıdan-diziye-değer-okumak)
- [25. Örnek programlar](#25-örnek-programlar)
- [26. Kendiniz deneyiniz: diziler](#26-kendiniz-deneyiniz-diziler)

**Ödevin çözümü**

- [27. Kodlamadan önce düşününüz](#27-kodlamadan-önce-düşününüz)
- [28. Çözüm](#28-çözüm)
- [29. Sık yapılan hatalar](#29-sık-yapılan-hatalar)
- [30. Bitirenler için ek egzersizler](#30-bitirenler-için-ek-egzersizler)

**Bu sayfadaki kutular**

Sayfadaki her kutunun üstünde, o kutunun nereye yazılacağını gösteren bir başlık bulunmaktadır:

| Kutu başlığı | Ne yapılmalı |
| --- | --- |
| ⌨️ **Terminal** | Komutu terminale yazınız ve Enter'a basınız. |
| 📄 **main.rb** | Kodu VS Code'da `main.rb` dosyasına yazınız ve **Ctrl + S** ile kaydediniz. Bu kod terminale yazılmaz. |
| 🖥️ **Çıktı** | Programın ekrana yazdığı sonuçtur. Kendi programınızın çıktısıyla karşılaştırınız. |

**Ruby kodunu yanlışlıkla terminale yapıştırırsanız** terminal Ruby'yi tanımadığı için `command not found` gibi mesajlar vermektedir. Satır başında `>` işareti çıkıp terminal beklerse **Ctrl + C** ile çıkınız. Kodu dosyaya yazıp kaydediniz, sonra terminalde `ruby main.rb` komutunu çalıştırınız.

---

---

## 1. Ödev: Barkod Doğrulayıcı

Marketlerde ürünlerin üzerinde gördüğünüz 13 haneli barkodlara **EAN-13** barkodu denmektedir. Kasadaki okuyucu barkodu yanlış okursa yanlış ürün fişe yazılabilir. Bunu önlemek için barkodun **son hanesi bir kontrol basamağıdır**: ilk 12 haneden hesaplanmaktadır. Okunan barkodun son hanesi hesaplanan kontrol basamağıyla aynı değilse barkod hatalı okunmuştur.

Kullanıcıdan tek satırda, aralarında boşluk olan bir ya da daha fazla barkod okuyan ve her barkodun geçerli olup olmadığını yazan bir Ruby programı yazınız.

Bu bir **çalışma ödevidir**, teslim edilmeyecektir. Çözüm sayfanın ilerisinde verilmiştir. Çözüme bakmadan önce programı kendiniz yazmaya çalışmanız tavsiye edilmektedir.

### Kontrol basamağı nasıl hesaplanır?

1. İlk 12 hane soldan sağa sırayla **1** ve **3** ile çarpılmaktadır: 1. hane 1 ile, 2. hane 3 ile, 3. hane 1 ile, ...
2. Çarpımlar toplanmaktadır.
3. Kontrol basamağı, toplamı bir sonraki 10'un katına tamamlayan sayıdır. Toplam zaten 10'un katıysa kontrol basamağı 0'dır.

`8690504012344` barkodu için:

| Hane | 8 | 6 | 9 | 0 | 5 | 0 | 4 | 0 | 1 | 2 | 3 | 4 | **4** |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Çarpan | 1 | 3 | 1 | 3 | 1 | 3 | 1 | 3 | 1 | 3 | 1 | 3 | |
| Çarpım | 8 | 18 | 9 | 0 | 5 | 0 | 4 | 0 | 1 | 6 | 3 | 12 | |

Toplam: `8 + 18 + 9 + 0 + 5 + 0 + 4 + 0 + 1 + 6 + 3 + 12 = 66`. 66'yı 70'e tamamlayan sayı **4**'tür. Barkodun son hanesi de 4 olduğu için barkod **geçerlidir**.

### Barkodun ülkesi

Barkodun ilk haneleri ürünün kaydedildiği ülkeyi göstermektedir. **868** ya da **869** ile başlayan barkodlar Türkiye'ye aittir.

### Girdi ve çıktı

**Girdi:** Tek satırda, aralarında boşluk olan bir ya da daha fazla barkod.

**Çıktı:** Her barkod için bir satır:

- Barkod 13 haneli değilse ya da içinde rakam olmayan bir karakter varsa: `<barkod>: BİÇİM HATALI`
- Kontrol basamağı doğruysa: `<barkod>: GEÇERLİ (Türkiye)` ya da `<barkod>: GEÇERLİ (yurt dışı)`
- Kontrol basamağı yanlışsa: `<barkod>: HATALI`

En sonda bir özet satırı: `<barkod sayısı> barkoddan <geçerli barkod sayısı> tanesi geçerli`

---

## 2. Programı oluşturma ve çalıştırma

Masaüstünde bir klasör açıp içinde `main.rb` dosyasını oluşturunuz:

> **⌨️ Terminal**
>
> ```bash
> cd /mnt/c/Users/vagrant/Desktop   # okul bilgisayarında masaüstüne gitmektedir
> mkdir Hafta10                     # Hafta10 adında bir klasör oluşturmaktadır
> cd Hafta10                        # Hafta10 klasörüne girmektedir
> touch main.rb                     # boş bir main.rb dosyası oluşturmaktadır
> code main.rb                      # main.rb dosyasını VS Code editöründe açmaktadır
> ```

Programınızı iki şekilde çalıştırabilirsiniz:

> **⌨️ Terminal**
>
> ```bash
> ruby main.rb                              # program, barkodları yazıp Enter'a basmanızı beklemektedir
> echo "8690504012344 5901234123457" | ruby main.rb   # barkodlar programa doğrudan verilmektedir
> ```

`echo` ve `|` ile girdi vermenin ayrıntıları için [Hafta 9, Uyarı](Hafta-9-Odev.md#uyarı-girdiyi-echo-ve--ile-verme) bölümüne bakınız.

Evinizdeki ürünlerin barkodlarıyla da deneyiniz. Barkodun altında yazan 13 rakamı boşluk bırakmadan yazınız.

Konu bölümlerindeki (4–26) örnekleri de aynı `main.rb` dosyasına yazıp (önceki örneği silebilirsiniz) çalıştırınız. Örnekleri yalnızca okumayınız, **yazıp çalıştırınız** ve kodda küçük değişiklikler yaparak sonucun nasıl değiştiğini gözlemleyiniz.

**Birden fazla satır girdi verme:** Bazı programlar birden fazla satır okumaktadır. Bu durumda `echo` yerine `printf` kullanılmaktadır. `printf "5\n3\n0\n"` yazıldığında her `\n` bir Enter tuşu yerine geçmektedir, yani program sırasıyla `5`, `3` ve `0` satırlarını okumaktadır.

**Diziyi ekrana yazdırma:** Bu sayfada diziler çoğunlukla `p` ile yazdırılmaktadır. `p` diziyi köşeli parantezleri ve dizgilerin tırnaklarıyla birlikte göstermektedir. `puts` ise her elemanı ayrı bir satıra yazmaktadır:

> **📄 main.rb**
>
> ```ruby
> a = [3, 5, 9]
> p a
> puts a
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> [3, 5, 9]
> 3
> 5
> 9
> ```

---

## 3. Örnekler

> **⌨️ Terminal**
>
> ```bash
> echo "8690504012344" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> 8690504012344: GEÇERLİ (Türkiye)
> 1 barkoddan 1 tanesi geçerli
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "8690504012340" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> 8690504012340: HATALI
> 1 barkoddan 0 tanesi geçerli
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "8690504012344 5901234123457 8691234567890" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> 8690504012344: GEÇERLİ (Türkiye)
> 5901234123457: GEÇERLİ (yurt dışı)
> 8691234567890: GEÇERLİ (Türkiye)
> 3 barkoddan 3 tanesi geçerli
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "12345 86905040123AB 8680000000013" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> 12345: BİÇİM HATALI
> 86905040123AB: BİÇİM HATALI
> 8680000000013: GEÇERLİ (Türkiye)
> 3 barkoddan 1 tanesi geçerli
> ```

---

## 4. Dizgi ve dizgi enterpolasyonu

Tırnak içine yazılan değere **dizgi** (string) denmektedir. Tek tırnak (`'...'`) ya da çift tırnak (`"..."`) kullanılabilmektedir. Çift tırnakta `#{...}` arasına yazılan ifade değerlendirilmekte ve sonucu dizginin içine yerleştirilmektedir. Buna **dizgi enterpolasyonu** (string interpolation) denmektedir.

> **📄 main.rb**
>
> ```ruby
> who = 'Dünya'
> message = "Merhaba #{who}"         # #{who} yerine değişkenin değeri konmaktadır
> puts message
> puts 'Merhaba #{who}'              # tek tırnakta dizgi olduğu gibi yazılmaktadır
> puts "3 + 4 = #{3 + 4}"            # #{} içine herhangi bir ifade yazılabilmektedir
> puts "Büyük harfle: #{who.upcase}"
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> Merhaba Dünya
> Merhaba #{who}
> 3 + 4 = 7
> Büyük harfle: DÜNYA
> ```

İçinde enterpolasyon olmayan dizgiler için tek tırnak tercih edilmektedir. Bu sayfadaki örneklerde de bu kurala uyulmuştur.

---

## 5. Karakter ve ASCII tablo

Dizgi, her tanesi bir **karakter** olan bir tespihe benzetilebilir. Karakterler harfler, rakamlar, noktalama işaretleri ve boşluk, satır sonu, sekme gibi kontrol karakterleridir. Her karakter bir sayıyla kodlanmaktadır. En bilinen kodlama 7 bitlik **ASCII** tablosudur (ör. `A` → 65, `a` → 97, boşluk → 32). Türkçe karakterler ASCII'de yoktur, bunlar için UTF-8 kullanılmaktadır.

Ruby'de ayrı bir karakter türü yoktur, bir karakter tek karakterlik bir dizgidir. `.ord` bir karakterin kodunu, `.chr` bir kodun karakterini vermektedir:

> **📄 main.rb**
>
> ```ruby
> puts 'a'.ord                       # 97
> puts 'A'.ord                       # 65
> puts ' '.ord                       # boşluk: 32
> puts "\n".ord                      # satır sonu: 10
> puts "\t".ord                      # sekme: 9
> puts 97.chr                        # a
> puts ('a'.ord + 1).chr             # a'dan sonraki karakter: b
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> 97
> 65
> 32
> 10
> 9
> a
> b
> ```

**Özel karakterler:** `"\n"` satır sonu, `"\t"` sekmedir. Bunlar yalnızca **çift tırnak** içinde özel anlam taşımaktadır:

> **📄 main.rb**
>
> ```ruby
> puts "Ad:\tAda\nSoyad:\tLovelace"  # \t sekme, \n yeni satır
> puts 'Ad:\tAda'                    # tek tırnakta \t olduğu gibi yazılmaktadır
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> Ad:	Ada
> Soyad:	Lovelace
> Ad:\tAda
> ```

Boşluk, satır sonu ve sekme karakterlerine genel olarak **beyaz boşluk** (whitespace) denmektedir.

---

## 6. Temel dizgi metotları

Dizgiler birer nesnedir ve `.` ile metotları çağrılmaktadır. Aşağıdaki örneklerde girdi `echo` ile verilmektedir. `gets` okuduğu satırı sondaki satır sonu karakteriyle (`"\n"`) birlikte döndürmektedir.

### 6.1 Uzunluk ve boşluk: `size`, `empty?`

> **📄 main.rb**
>
> ```ruby
> string = gets
> puts string.size                   # satır sonu da sayılmaktadır: 7
> puts string.chomp.size             # satır sonu silindikten sonra: 6
> puts string.empty?                 # boş mu?
> puts ''.empty?
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "Samsun" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> 7
> 6
> false
> true
> ```

`size` yerine `length` da yazılabilmektedir, ikisi aynıdır. Sonu `?` ile biten metotlar (`empty?` gibi) `true` ya da `false` döndürmektedir.

### 6.2 Sondaki ve baştaki karakterler: `chomp`, `chop`, `strip`

> **📄 main.rb**
>
> ```ruby
> string = gets
> p string                           # p, dizgiyi tırnaklarıyla ve özel karakterleriyle göstermektedir
> p string.chomp                     # sondaki satır sonu silinmektedir
> p string.chop                      # sondaki karakter (ne olursa olsun) silinmektedir
> p string.strip                     # baştaki ve sondaki bütün beyaz boşluklar silinmektedir
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "  Ruby  " | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> "  Ruby  \n"
> "  Ruby  "
> "  Ruby  "
> "Ruby"
> ```

Kullanıcıdan dizgi okurken çoğunlukla `gets.chomp` yazılmaktadır. Baştaki ve sondaki boşlukların da silinmesi isteniyorsa `gets.strip` kullanılmaktadır.

### 6.3 Büyük ve küçük harf: `upcase`, `downcase`, `capitalize`

> **📄 main.rb**
>
> ```ruby
> string = gets.chomp
> puts string.upcase                 # hepsi büyük harf
> puts string.downcase               # hepsi küçük harf
> puts string.capitalize             # yalnızca ilk harf büyük, diğerleri küçük
> puts string                        # string değişmemiştir
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "ruby ile Programlama" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> RUBY ILE PROGRAMLAMA
> ruby ile programlama
> Ruby ile programlama
> ruby ile Programlama
> ```

Bu metotlar **yeni bir dizgi döndürmektedir**, `string` değişkeni değişmemektedir.

**`ı` ve `İ` harflerine dikkat:** Ruby, `i` harfini öntanımlı olarak `I`'ya çevirmektedir. Türkçe kurala göre çevirmek için `(:turkic)` yazılmalıdır:

> **📄 main.rb**
>
> ```ruby
> puts 'istanbul'.upcase             # ISTANBUL
> puts 'istanbul'.upcase(:turkic)    # İSTANBUL
> puts 'IŞIK'.downcase               # işik
> puts 'IŞIK'.downcase(:turkic)      # ışık
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> ISTANBUL
> İSTANBUL
> işik
> ışık
> ```

### 6.4 Karakter değiştirme ve silme: `tr`, `delete`, `gsub`

> **📄 main.rb**
>
> ```ruby
> string = gets.chomp
> puts string.tr '_', ' '            # her _ karakteri boşluğa çevrilmektedir
> puts string.delete '_'             # bütün _ karakterleri silinmektedir
> puts string.tr 'aeiou', '*'        # listedeki karakterlerin hepsi * olmaktadır
> puts string.gsub 'not', 'puan'     # "not" parçası "puan" ile değiştirilmektedir
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "ogrenci_not_listesi" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> ogrenci not listesi
> ogrencinotlistesi
> *gr*nc*_n*t_l*st*s*
> ogrenci_puan_listesi
> ```

`tr` ve `delete` **tek tek karakterlerle**, `gsub` ise **dizgi parçalarıyla** çalışmaktadır. Ruby'de bir metoda verilen değerlerin etrafına parantez yazmak zorunlu değildir: `string.tr '_', ' '` ile `string.tr('_', ' ')` aynıdır.

### 6.5 Baş ve son: `start_with?`, `end_with?`, `delete_prefix`, `delete_suffix`

> **📄 main.rb**
>
> ```ruby
> string = gets.chomp
> puts string.start_with? '2021'     # 2021 ile mi başlıyor?
> puts string.end_with? '2021'       # 2021 ile mi bitiyor?
> puts string.end_with? '.rb'
> puts string.delete_prefix '2021_'  # baştaki 2021_ silinmektedir
> puts string.delete_suffix '.rb'    # sondaki .rb silinmektedir
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "2021_proje.rb" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> true
> false
> true
> proje.rb
> 2021_proje
> ```

### 6.6 İçinde geçiyor mu: `include?`

> **📄 main.rb**
>
> ```ruby
> email = gets.chomp
> if email.include? '@'
>   puts 'Geçerli görünüyor'
> else
>   puts 'Geçersiz: @ işareti yok'
> end
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "ali@ornek.com" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> Geçerli görünüyor
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "ali.ornek.com" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> Geçersiz: @ işareti yok
> ```

---

## 7. Dizgi birleştirme

İki dizgi `+` ile birleştirilmektedir. `<<` ise sağdaki dizgiyi soldaki dizginin **sonuna eklemekte**, yani soldaki dizgiyi değiştirmektedir. `*` bir dizgiyi verilen sayı kadar tekrarlamaktadır.

> **📄 main.rb**
>
> ```ruby
> first = 'Cezmi'
> last = 'Seha'
> puts first + ' ' + last            # yeni bir dizgi üretilmektedir, first değişmemektedir
>
> string = ''
> string << 'Cezmi'                  # string'in sonuna eklenmektedir
> string << ' '
> string << 'Seha'
> puts string
>
> puts '-' * 20                      # 20 kez tekrar
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> Cezmi Seha
> Cezmi Seha
> --------------------
> ```

`+` ile bir dizgiye sayı eklenememektedir. Sayı önce `.to_s` ile dizgiye çevrilmeli ya da enterpolasyon kullanılmalıdır:

> **📄 main.rb**
>
> ```ruby
> age = 20
> puts 'Yaşım ' + age.to_s
> puts "Yaşım #{age}"
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> Yaşım 20
> Yaşım 20
> ```

`.to_s` unutulursa program hata vermektedir:

> **📄 main.rb**
>
> ```ruby
> age = 20
> puts 'Yaşım ' + age
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> main.rb:2:in `+': no implicit conversion of Integer into String (TypeError)
> 	from main.rb:2:in `<main>'
> ```

---

## 8. Dizgi ile sayı arasında dönüşüm

`'12'` bir dizgidir, `12` bir tam sayıdır. `gets` her zaman **dizgi** döndürmektedir. Sayı ile işlem yapılacaksa `to_i` (tam sayı) ya da `to_f` (gerçel sayı) ile dönüştürülmelidir.

> **📄 main.rb**
>
> ```ruby
> puts '12' + '3'                    # dizgi birleştirme: 123
> puts 12 + 3                        # toplama: 15
> puts '12'.to_i + 3                 # dizgi tam sayıya çevrilmektedir: 15
> puts '3.75'.to_f * 2               # dizgi gerçel sayıya çevrilmektedir: 7.5
> puts 42.to_s + '!'                 # sayı dizgiye çevrilmektedir
> puts 'abc'.to_i                    # sayı değilse 0
> puts '25 TL'.to_i                  # baştaki sayı alınmaktadır: 25
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> 123
> 15
> 15
> 7.5
> 42!
> 0
> 25
> ```

---

## 9. Karakterlere indisle erişme

Dizgideki her karakterin bir **indisi** (sıra numarası) vardır. İndisler **0'dan** başlamaktadır. Sondan saymak için negatif indisler kullanılmaktadır: `-1` son karakterdir. Son karakterin indisi `size - 1`'dir.

```
 K   a   r   a   d   e   n   i   z
 0   1   2   3   4   5   6   7   8
-9  -8  -7  -6  -5  -4  -3  -2  -1
```

> **📄 main.rb**
>
> ```ruby
> string = 'Karadeniz'
> puts string[0]                     # ilk karakter
> puts string[4]                     # indisi 4 olan karakter
> puts string[-1]                    # son karakter
> puts string[string.size - 1]       # yine son karakter
> puts string[0, 4]                  # 0. indisten başlayarak 4 karakter
> puts string[4, 5]                  # 4. indisten başlayarak 5 karakter
> p string[20]                       # olmayan indis: nil
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> K
> d
> z
> z
> Kara
> deniz
> nil
> ```

Olmayan bir indis istenirse `nil` dönmektedir. `puts nil` boş satır yazdığı için son satırda `p` kullanılmıştır.

Dizgiyi ters çevirmek için `reverse` kullanılmaktadır:

> **📄 main.rb**
>
> ```ruby
> puts 'Karadeniz'.reverse
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> zinedaraK
> ```

---

## 10. Örnek programlar

### 10.1 Palindrom mu?

Tersten okunuşu aynı olan kelimeye palindrom denmektedir (kayak, ses, radar gibi). Büyük-küçük harf farkını yok saymak için önce `downcase` kullanılmaktadır. Metotlar art arda yazılabilmektedir, her metot bir öncekinin sonucuna uygulanmaktadır:

> **📄 main.rb**
>
> ```ruby
> word = gets.chomp.downcase
> if word == word.reverse
>   puts "#{word} bir palindromdur"
> else
>   puts "#{word} bir palindrom değildir"
> end
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "Kayak" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> kayak bir palindromdur
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "Kalem" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> kalem bir palindrom değildir
> ```

### 10.2 Dosya adı

Bir dosya adının uzantısına göre ne tür bir dosya olduğu yazılmaktadır:

> **📄 main.rb**
>
> ```ruby
> file = gets.chomp
> if file.end_with? '.rb'
>   puts "#{file.delete_suffix '.rb'}: Ruby programı"
> elsif file.end_with? '.txt'
>   puts "#{file.delete_suffix '.txt'}: metin dosyası"
> else
>   puts "#{file}: bilinmeyen dosya türü"
> end
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "odev.rb" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> odev: Ruby programı
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "notlar.txt" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> notlar: metin dosyası
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "resim.png" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> resim.png: bilinmeyen dosya türü
> ```

### 10.3 Dizgiyi çerçeveleme

Dizginin uzunluğu kullanılarak çerçevenin genişliği hesaplanmaktadır:

> **📄 main.rb**
>
> ```ruby
> string = gets.chomp
> puts '*' * (string.size + 4)
> puts '* ' + string + ' *'
> puts '*' * (string.size + 4)
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "Programlamaya Giriş" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> ***********************
> * Programlamaya Giriş *
> ***********************
> ```

### 10.4 Alfabe ve ASCII kodları

`ord` ve `chr` ile `a`'dan `e`'ye kadar harfler ve kodları yazılmaktadır:

> **📄 main.rb**
>
> ```ruby
> code = 'a'.ord
> while code <= 'e'.ord
>   puts "#{code.chr} #{code} #{code.chr.upcase} #{code.chr.upcase.ord}"
>   code += 1
> end
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> a 97 A 65
> b 98 B 66
> c 99 C 67
> d 100 D 68
> e 101 E 69
> ```

Büyük harfin kodunun küçük harfin kodundan 32 eksik olduğuna dikkat ediniz.

### 10.5 Kelime basamakları

Hafta 9'daki üçgen fikri dizgilerle de kullanılabilmektedir. `i`. satırda kelimenin ilk `i` karakteri yazılmaktadır:

> **📄 main.rb**
>
> ```ruby
> word = gets.chomp
> i = 1
> while i <= word.size
>   puts word[0, i]
>   i += 1
> end
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "Ruby" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> R
> Ru
> Rub
> Ruby
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "Merhaba" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> M
> Me
> Mer
> Merh
> Merha
> Merhab
> Merhaba
> ```

---

## 11. Kendiniz deneyiniz: dizgiler

Aşağıdaki programları yazınız. Her soruda örnek girdiler ve programınızın vermesi gereken çıktılar verilmiştir.

**1. Değişken adından başlık.** `alt_tire_ile_yazilmis` biçimindeki bir adı, alt tireleri boşluk yapıp yalnızca ilk harfi büyük olacak şekilde yazınız.

> **⌨️ Terminal**
>
> ```bash
> echo "ogrenci_not_ortalamasi" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> Ogrenci not ortalamasi
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "TOPLAM_PUAN" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> Toplam puan
> ```

**2. Sonraki ve önceki karakter.** Girilen tek karakterin ASCII kodunu, kendinden önceki ve sonraki karakteri yazınız.

> **⌨️ Terminal**
>
> ```bash
> echo "b" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> b: 98, önceki: a, sonraki: c
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "M" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> M: 77, önceki: L, sonraki: N
> ```

**3. Büyük harfe çevirme (`upcase` kullanmadan).** Girilen tek küçük harfi, ASCII kodundan 32 çıkararak büyük harfe çeviriniz.

> **⌨️ Terminal**
>
> ```bash
> echo "a" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> A
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "q" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> Q
> ```

**4. Parolayı gizleme.** Girilen parolanın yalnızca ilk ve son karakterini gösteriniz, aradaki karakterlerin yerine `*` yazınız.

> **⌨️ Terminal**
>
> ```bash
> echo "ruby2026" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> r******6
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "abc" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> a*c
> ```

**5. Boşlukları yok sayan palindrom.** Girilen cümlenin, boşluklar silinip küçük harfe çevrildiğinde palindrom olup olmadığını yazınız.

> **⌨️ Terminal**
>
> ```bash
> echo "Ey Edip Adanada pide ye" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> Palindrom
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "Ruby ile programlama" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> Palindrom değil
> ```

**6. Özel karakterle çerçeve.** Önce bir dizgi, sonra çerçevede kullanılacak karakteri okuyunuz ve dizgiyi bu karakterle çerçeveleyiniz.

> **⌨️ Terminal**
>
> ```bash
> printf "Ruby\n#\n" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> ########
> # Ruby #
> ########
> ```

> **⌨️ Terminal**
>
> ```bash
> printf "Merhaba Dünya\n=\n" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> =================
> = Merhaba Dünya =
> =================
> ```

**7. Ters basamaklar.** Kelimeyi her satırda son karakteri silinerek yazınız.

> **⌨️ Terminal**
>
> ```bash
> echo "Ruby" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> Ruby
> Rub
> Ru
> R
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "Merhaba" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> Merhaba
> Merhab
> Merha
> Merh
> Mer
> Me
> M
> ```

---

## 12. Diziler ve indisler

Dizi, birbiriyle ilişkili (bir küme oluşturan) değerleri bir arada tutan veri türüdür. Değerler köşeli parantez içine virgülle ayrılarak yazılmaktadır. Dizideki her değere **eleman** (öge) denmektedir.

Elemanlara tek bir isim (değişken) ve bir **indis** üzerinden erişilmektedir. İlk elemanın indisi **0**'dır ve her elemanda 1 artmaktadır. Bu yüzden son elemanın indisi `dizi uzunluğu - 1`'dir. Olmayan bir indis istenirse `nil` dönmektedir.

> **📄 main.rb**
>
> ```ruby
> days = ['pazartesi', 'salı', 'çarşamba', 'perşembe', 'cuma', 'cumartesi', 'pazar']
> p days[0]
> p days[1]
> p days[6]
> p days[7]                          # 7 elemanlı dizide son indis 6'dır: nil
> p days[100]
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> "pazartesi"
> "salı"
> "pazar"
> nil
> nil
> ```

---

## 13. Söz dizimi ve değer atama

Uzun bir dizi birden fazla satıra yayılabilmektedir. Yalnızca dizgilerden oluşan diziler `%w[...]` ile daha kısa yazılabilmektedir: elemanlar boşluklarla ayrılmakta, tırnak ve virgül yazılmamaktadır.

> **📄 main.rb**
>
> ```ruby
> days = [
>   'pazartesi',
>   'salı',
>   'çarşamba',
> ]
> p days
>
> days = %w[pazartesi salı çarşamba perşembe cuma cumartesi pazar]
> p days
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> ["pazartesi", "salı", "çarşamba"]
> ["pazartesi", "salı", "çarşamba", "perşembe", "cuma", "cumartesi", "pazar"]
> ```

Bir elemanın değerini değiştirmek için o indise değer atanmaktadır:

> **📄 main.rb**
>
> ```ruby
> days = %w[pazartesi salı çarşamba]
> days[0] = 'monday'
> p days
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> ["monday", "salı", "çarşamba"]
> ```

---

## 14. Temel metotlar ve negatif indisler

> **📄 main.rb**
>
> ```ruby
> days = %w[pazartesi salı çarşamba perşembe cuma cumartesi pazar]
> p days.size                        # eleman sayısı (days.length da aynıdır)
> p days.first                       # ilk eleman
> p days.last                        # son eleman
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> 7
> "pazartesi"
> "pazar"
> ```

Diziye sondan erişmek için negatif indisler kullanılmaktadır: `-1` son eleman, `-2` sondan ikinci elemandır.

> **📄 main.rb**
>
> ```ruby
> days = %w[pazartesi salı çarşamba perşembe cuma cumartesi pazar]
> p days[-1]
> p days[-2]
> p days[-7]
> p days[-days.size]                 # ilk eleman
> p days[-8]                         # olmayan indis: nil
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> "pazar"
> "cumartesi"
> "pazartesi"
> "pazartesi"
> nil
> ```

Birkaç yararlı metot daha:

> **📄 main.rb**
>
> ```ruby
> numbers = [4, 8, 15, 16, 23, 42]
> p numbers.include? 15              # 15 dizide var mı?
> p numbers.index 23                 # 23'ün indisi
> p numbers.sum                      # toplam
> p numbers.min                      # en küçük
> p numbers.max                      # en büyük
> p numbers.empty?                   # dizi boş mu?
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> true
> 4
> 108
> 4
> 42
> false
> ```

---

## 15. Diziye eleman eklemek

Dizinin sonuna eleman eklemek çok sık yapılan bir işlemdir ve `<<` ile yapılmaktadır. Çoğunlukla boş bir diziyle (`[]`) başlanıp elemanlar teker teker eklenmektedir:

> **📄 main.rb**
>
> ```ruby
> a = []
> a << 3
> a << 5
> a << 9
> p a
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> [3, 5, 9]
> ```

Başa eleman eklemek için `unshift` kullanılmaktadır. Bu, sona eklemek kadar sık ihtiyaç duyulan bir işlem değildir:

> **📄 main.rb**
>
> ```ruby
> a = []
> a.unshift 3
> a.unshift 5
> a.unshift 9
> p a
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> [9, 5, 3]
> ```

---

## 16. Dizgiden diziye, diziden dizgiye: `split` ve `join`

- `split` bir dizgiden (tekil) bir dizi (çoğul) üretmektedir. Parantez içine bir şey yazılmazsa beyaz boşluklardan bölmektedir.
- `join` bir diziden (çoğul) bir dizgi (tekil) üretmektedir.

> **📄 main.rb**
>
> ```ruby
> name = 'Ahmet Yılmaz'
> names = name.split
> p names
> dashed = names.join('-')
> p dashed
> p 'elma,armut,kiraz'.split(',')    # virgülden bölme
> p 'Ruby'.chars                     # dizgiyi karakterlerine ayırma
> p 'Ruby'.chars.reverse.join        # karakterlere ayır, ters çevir, birleştir
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> ["Ahmet", "Yılmaz"]
> "Ahmet-Yılmaz"
> ["elma", "armut", "kiraz"]
> ["R", "u", "b", "y"]
> "ybuR"
> ```

`split` ile elde edilen elemanlar **dizgidir**. `'5 3 8'.split` sonucu `['5', '3', '8']` dizisidir, `[5, 3, 8]` değildir. Sayıya çevirme 20. bölümde `map` ile gösterilmektedir.

---

## 17. Dizide dolaşmak: `each` ve `each_with_index`

Bir dizinin elemanlarını tek tek işlemek en sık yapılan işlemdir. Bu, şimdiye kadar öğrenilen `while` ile de yapılabilir, ama **Ruby'de dizilerde dolaşmak için `each` ve ilerideki bölümlerde gösterilen metotlar kullanılmaktadır**. `while` ve `until` dizi içermeyen düzensiz döngüler içindir.

> **📄 main.rb**
>
> ```ruby
> days = %w[pazartesi salı çarşamba]
> days.each do |day|
>   puts day
> end
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> pazartesi
> salı
> çarşamba
> ```

`each`, dizinin her elemanı için `do` ile `end` arasındaki kodu bir kez çalıştırmaktadır. Sıradaki eleman her seferinde `|day|` ile adlandırılan değişkene konmaktadır.

Dolaşırken indise de ihtiyaç varsa `each_with_index` kullanılmaktadır:

> **📄 main.rb**
>
> ```ruby
> days = %w[pazartesi salı çarşamba]
> days.each_with_index do |day, i|
>   puts "#{i}: #{day}"
> end
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> 0: pazartesi
> 1: salı
> 2: çarşamba
> ```

Dizgideki karakterlerde dolaşmak için dizgi önce `chars` ile diziye çevrilmektedir:

> **📄 main.rb**
>
> ```ruby
> 'Ruby'.chars.each_with_index do |char, i|
>   puts "#{i}. karakter: #{char}"
> end
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> 0. karakter: R
> 1. karakter: u
> 2. karakter: b
> 3. karakter: y
> ```

---

## 18. Bloklar

`do ... end` arasındaki koda **blok** denmektedir. Blok, bir metoda verilen bir **eylemdir**. Örneğin `3.times` metodu, kendisine verilen bloğu 3 kez çalıştırmaktadır:

> **📄 main.rb**
>
> ```ruby
> 3.times { puts 'Test' }
>
> 3.times do
>   puts 'Test'
> end
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> Test
> Test
> Test
> Test
> Test
> Test
> ```

Bloklar `{ ... }` ya da `do ... end` ile yazılabilmektedir. Tek satırlık bloklarda süslü parantez, birden fazla satırlık bloklarda `do ... end` tercih edilmektedir. Blok parametreleri `|...|` arasına yazılmaktadır.

**`next` ve `break`:** `next` bloğun o turunu bitirip sıradaki elemana geçmekte, `break` dolaşmayı tamamen sonlandırmaktadır:

> **📄 main.rb**
>
> ```ruby
> %w[samsun istanbul izmir adana].each do |city|
>   next if city.include? 'a'        # içinde a olan şehir atlanmaktadır
>   puts city
> end
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> izmir
> ```

> **📄 main.rb**
>
> ```ruby
> %w[samsun istanbul izmir adana].each do |city|
>   break unless city.include? 'a'   # içinde a olmayan ilk şehirde durulmaktadır
>   puts city
> end
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> samsun
> istanbul
> ```

**Blok kapsamı:** Blok içinde tanımlanan bir değişken bloğa özgüdür, blok dışında kullanılamamaktadır. Bloktan dışarıya bir değer taşınacaksa değişken **bloktan önce** tanımlanmalıdır:

> **📄 main.rb**
>
> ```ruby
> cities_with_a = []
> %w[samsun istanbul izmir adana].each do |city|
>   cities_with_a << city if city.include? 'a'
> end
> p cities_with_a
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> ["samsun", "istanbul", "adana"]
> ```

Bu işin daha iyi bir yolu da vardır: bir sonraki bölümdeki `select`.

---

## 19. Seçme: `select`, `reject`, `find`

`select`, bloğun `true` ürettiği elemanlardan **yeni bir dizi** oluşturmaktadır. Yeni dizinin boyutu özgün diziden büyük olamaz.

> **📄 main.rb**
>
> ```ruby
> p [1, 2, 3, 4, 5].select { |num| num.even? }      # çift sayılar
> p [1, 2, 3, 4, 5].reject { |num| num.even? }      # çift olmayanlar
> p [1, 2, 3, 4, 5].find { |num| num.even? }        # koşulu sağlayan ilk eleman
> p %w[samsun istanbul izmir adana].select { |city| city.include? 'a' }
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> [2, 4]
> [1, 3, 5]
> 2
> ["samsun", "istanbul", "adana"]
> ```

`find` her zaman **tek bir değer** döndürmektedir. Koşulu sağlayan eleman yoksa `nil` dönmektedir.

Önceki bölümdeki `each` ile yazılan örnek `select` ile tek satıra inmektedir. Dizilerde seçme yaparken `each` yerine `select` tercih edilmelidir.

---

## 20. Eşleme: `map`

`map`, her elemanı bloktan geçirip sonuçlardan **aynı boyutta yeni bir dizi** oluşturmaktadır:

> **📄 main.rb**
>
> ```ruby
> p [1, 2, 3, 4, 5].map { |num| num ** 2 }          # kareler
> p %w[foo bar].map { |str| str.upcase }
> p %w[5 3 8].map { |str| str.to_i }                # dizgileri tam sayıya çevirme
> p %w[ankara samsun].map { |city| city.capitalize }
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> [1, 4, 9, 16, 25]
> ["FOO", "BAR"]
> [5, 3, 8]
> ["Ankara", "Samsun"]
> ```

Dizilerde eşleme yaparken `each` yerine `map` tercih edilmelidir.

---

## 21. Koleksiyon predikatörleri: `all?`, `any?`, `one?`, `none?`

Dizi hakkında doğru/yanlış sonucu üreten bir soru sorulacaksa bu metotlar kullanılmaktadır:

> **📄 main.rb**
>
> ```ruby
> words = %w[ant bear cat]
> p words.all?  { |word| word.length >= 3 }         # hepsi mi?
> p words.any?  { |word| word.length >= 4 }         # en az biri mi?
> p words.one?  { |word| word.length == 4 }         # yalnızca biri mi?
> p words.none? { |word| word.length == 5 }         # hiçbiri mi?
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> true
> true
> true
> true
> ```

> **📄 main.rb**
>
> ```ruby
> grades = [72, 55, 90, 64]
> if grades.all? { |grade| grade >= 50 }
>   puts 'Herkes geçti'
> else
>   puts 'Kalan var'
> end
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> Herkes geçti
> ```

---

## 22. Sıralama: `sort`, `sort_by`

`sort` aynı boyutta **sıralanmış yeni bir dizi** üretmektedir. Sayılar büyüklüğe, dizgiler alfabeye göre sıralanmaktadır. Büyükten küçüğe sıralamak için önce sıralanıp sonra `reverse` ile ters çevrilmektedir:

> **📄 main.rb**
>
> ```ruby
> a = [42, 8, 15, 4, 23]
> p a.sort                           # küçükten büyüğe
> p a.sort.reverse                   # büyükten küçüğe
> p a.reverse                        # dikkat: sıralamadan yalnızca ters çevirmektedir
> p %w[foo bar baz].sort
> p a                                # a değişmemiştir
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> [4, 8, 15, 23, 42]
> [42, 23, 15, 8, 4]
> [23, 4, 15, 8, 42]
> ["bar", "baz", "foo"]
> [42, 8, 15, 4, 23]
> ```

Sıralama bir özelliğe göre yapılacaksa `sort_by` kullanılmaktadır. Blok, her elemandan karşılaştırılacak değeri üretmektedir:

> **📄 main.rb**
>
> ```ruby
> p %w[apple pear fig].sort_by { |word| word.length }      # uzunluğa göre
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> ["fig", "pear", "apple"]
> ```

`sort` metoduna karşılaştırmayı yapan bir blok da verilebilmektedir. `<=>` ("spaceship") işleci iki değeri karşılaştırıp küçükse `-1`, eşitse `0`, büyükse `1` döndürmektedir:

> **📄 main.rb**
>
> ```ruby
> p 3 <=> 5
> p 5 <=> 5
> p [1, 2, 3, 4, 5].sort { |a, b| b <=> a }         # a ile b yer değiştirince ters sıralama
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> -1
> 0
> [5, 4, 3, 2, 1]
> ```

---

## 23. Ünlemli metotlar

`map`, `sort`, `reverse` gibi metotlar her seferinde **yeni bir dizi** üretmekte, özgün diziyi değiştirmemektedir. Sonuna `!` konan çeşitleri ise diziyi **yerinde** değiştirmektedir:

> **📄 main.rb**
>
> ```ruby
> a = [3, 1, 2]
> b = a.sort
> p a                                # a değişmemiştir
> p b
>
> a.sort!                            # a yerinde sıralanmaktadır
> p a
> a.reverse!
> p a
> a.map! { |i| i * 10 }
> p a
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> [3, 1, 2]
> [1, 2, 3]
> [1, 2, 3]
> [3, 2, 1]
> [30, 20, 10]
> ```

Sondaki `!` "dikkat, bu metodun bir yan etkisi var" anlamına gelmektedir. Burada yan etki, özgün dizinin değişmesidir.

---

## 24. Kullanıcıdan diziye değer okumak

### 24.1 Bütün sayılar tek satırda

`gets.split` satırı boşluklardan bölmektedir, `map` ile her eleman sayıya çevrilmektedir:

> **📄 main.rb**
>
> ```ruby
> numbers = gets.split.map { |str| str.to_i }
> p numbers
> puts "Toplam: #{numbers.sum}"
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "5 3 8 1" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> [5, 3, 8, 1]
> Toplam: 17
> ```

### 24.2 Her satırda bir sayı, 0 girilince bitir

Kaç sayı girileceği belli olmadığı için burada dizi içermeyen düzensiz bir döngü (`while`) kullanılmaktadır. Okunan sayılar `<<` ile diziye eklenmektedir:

> **📄 main.rb**
>
> ```ruby
> numbers = []
> number = gets.to_i
> while number != 0
>   numbers << number
>   number = gets.to_i
> end
> p numbers
> puts "#{numbers.size} sayı girildi, toplamı #{numbers.sum}"
> ```

> **⌨️ Terminal**
>
> ```bash
> printf "12\n7\n30\n5\n0\n" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> [12, 7, 30, 5]
> 4 sayı girildi, toplamı 54
> ```

---

## 25. Örnek programlar

### 25.1 Ortalamanın üstündekiler

Ortalama hesaplanmadan önce bütün sayıların bilinmesi gerekmektedir. Sayılar bu yüzden önce bir dizide saklanmaktadır:

> **📄 main.rb**
>
> ```ruby
> grades = gets.split.map { |str| str.to_i }
> average = grades.sum.to_f / grades.size
> puts "Ortalama: #{average}"
> p grades.select { |grade| grade > average }
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "60 80 45 90 75" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> Ortalama: 70.0
> [80, 90, 75]
> ```

**Dikkat:** İki tam sayı bölündüğünde sonuç da tam sayıdır (`7 / 2` → `3`). Gerçel sonuç için sayılardan biri `to_f` ile gerçel sayıya çevrilmelidir.

### 25.2 Çubuk grafiği

Hafta 9'daki dizgiyi sayıyla çarpma, `each_with_index` ile birlikte kullanılmaktadır:

> **📄 main.rb**
>
> ```ruby
> days = %w[Pzt Sal Çar Per Cum]
> rain = [3, 7, 1, 5, 9]
> days.each_with_index do |day, i|
>   puts "#{day} #{'#' * rain[i]} #{rain[i]}"
> end
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> Pzt ### 3
> Sal ####### 7
> Çar # 1
> Per ##### 5
> Cum ######### 9
> ```

### 25.3 Kelimeler ve uzunlukları

> **📄 main.rb**
>
> ```ruby
> words = gets.split
> words.each do |word|
>   puts "#{word}: #{word.size}"
> end
> puts "En uzun kelime: #{words.sort_by { |word| word.size }.last}"
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "Ruby ile programlamaya giriş" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> Ruby: 4
> ile: 3
> programlamaya: 13
> giriş: 5
> En uzun kelime: programlamaya
> ```

### 25.4 Baş harfler

`split`, `map` ve `join` art arda kullanılmaktadır:

> **📄 main.rb**
>
> ```ruby
> name = gets.chomp
> initials = name.split.map { |word| word[0].upcase(:turkic) }.join
> puts initials
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "mustafa kemal atatürk" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> MKA
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "ada lovelace" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> AL
> ```

### 25.5 Not harfleri

`map` ile her nota bir harf notu eşlenmektedir:

> **📄 main.rb**
>
> ```ruby
> grades = [92, 48, 75, 60]
> letters = grades.map do |grade|
>   if grade >= 85
>     'AA'
>   elsif grade >= 70
>     'BB'
>   elsif grade >= 50
>     'CC'
>   else
>     'FF'
>   end
> end
> p letters
> ```

> **⌨️ Terminal**
>
> ```bash
> ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> ["AA", "FF", "BB", "CC"]
> ```

Bloğun **son satırının değeri** bloğun ürettiği değerdir. Burada `if` hangi koldan geçilirse o koldaki dizgi, `map` için o elemanın karşılığı olmaktadır.

---

## 26. Kendiniz deneyiniz: diziler

Aşağıdaki programları yazınız. Her soruda örnek girdiler ve programınızın vermesi gereken çıktılar verilmiştir. Her iş için en uygun metodu (`each`, `select`, `map`, `all?`, `sort`, ...) seçmeye çalışınız.

**1. Çift ve tek sayılar.** Tek satırda girilen sayıları çiftler ve tekler olarak iki diziye ayırıp yazdırınız.

> **⌨️ Terminal**
>
> ```bash
> echo "4 7 10 3 8" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> [4, 10, 8]
> [7, 3]
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "1 3 5" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> []
> [1, 3, 5]
> ```

**2. Kareler ve küpler.** Tek satırda girilen sayıların karelerini ve küplerini iki ayrı dizi olarak yazdırınız.

> **⌨️ Terminal**
>
> ```bash
> echo "1 2 3 4" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> [1, 4, 9, 16]
> [1, 8, 27, 64]
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "5 10" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> [25, 100]
> [125, 1000]
> ```

**3. Kelimeleri büyütme.** Girilen cümlenin her kelimesinin ilk harfini büyük yapıp cümleyi yeniden yazınız.

> **⌨️ Terminal**
>
> ```bash
> echo "ruby ve programlama" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> Ruby Ve Programlama
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "samsun ondokuz mayıs üniversitesi" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> Samsun Ondokuz Mayıs Üniversitesi
> ```

**4. Geçti mi?** Tek satırda notlar okuyunuz. Herkes 50 ve üzerinde aldıysa `Herkes geçti`, en az bir kişi 90 ve üzerinde aldıysa ayrıca `Yüksek not var` yazınız.

> **⌨️ Terminal**
>
> ```bash
> echo "55 70 92" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> Herkes geçti
> Yüksek not var
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "40 85 95" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> Yüksek not var
> ```

**5. Ters sıralı kelimeler.** Girilen kelimeleri alfabenin tersine göre sıralayıp aralarına virgül koyarak yazınız.

> **⌨️ Terminal**
>
> ```bash
> echo "elma armut kiraz muz" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> muz, kiraz, elma, armut
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "samsun ordu sinop" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> sinop, samsun, ordu
> ```

**6. Kısadan uzuna.** Girilen kelimeleri uzunluklarına göre kısadan uzuna sıralayıp her birini uzunluğuyla birlikte ayrı satıra yazınız.

> **⌨️ Terminal**
>
> ```bash
> echo "programlama ruby ile" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> ile 3
> ruby 4
> programlama 11
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "samsun ordu sinop" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> ordu 4
> sinop 5
> samsun 6
> ```

**7. Kaçıncı sırada?** İlk satırda sayılar, ikinci satırda aranacak bir sayı okuyunuz. Aranan sayının geçtiği bütün sıraları (1'den başlayarak) yazınız. Hiç geçmiyorsa `Yok` yazınız.

> **⌨️ Terminal**
>
> ```bash
> printf "4 8 4 1 4 9\n4\n" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> [1, 3, 5]
> ```

> **⌨️ Terminal**
>
> ```bash
> printf "4 8 4 1 4 9\n7\n" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> Yok
> ```

**8. Yatay çubuk grafiği.** Tek satırda sayılar okuyunuz. Her sayı için sayının kendisini ve o kadar `*` karakterini bir satıra yazınız.

> **⌨️ Terminal**
>
> ```bash
> echo "3 12 7" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> 3 ***
> 12 ************
> 7 *******
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "5 1 10 4" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> 5 *****
> 1 *
> 10 **********
> 4 ****
> ```

---

## 27. Kodlamadan önce düşününüz

Problem birkaç küçük probleme bölünebilmektedir. Her biri derste görülen bir metotla çözülmektedir:

| Alt problem | Kullanılacak metot | Örnek |
| --- | --- | --- |
| Satırdaki barkodları ayırmak | `split` | `'111 222'.split` → `['111', '222']` |
| Barkod 13 haneli mi? | `size` | `'8690504012344'.size` → `13` |
| Bütün karakterler rakam mı? | `chars`, `all?` | `'12a'.chars.all? { \|c\| c >= '0' && c <= '9' }` → `false` |
| Haneleri sayıya çevirmek | `chars`, `map`, `to_i` | `'869'.chars.map { \|c\| c.to_i }` → `[8, 6, 9]` |
| İlk 12 haneyi almak | `first` | `[8, 6, 9, 0].first(2)` → `[8, 6]` |
| Haneyi 1 ya da 3 ile çarpmak | `each_with_index`, `even?` | İndis çiftse 1, tekse 3 |
| Kontrol basamağı | `%` | `66 % 10` → `6`, `10 - 6` → `4` |
| Son hane | `last` | `[8, 6, 9, 4].last` → `4` |
| Türkiye'ye mi ait? | `start_with?` | `'8690...'.start_with?('868', '869')` → `true` |
| Kaç barkod geçerli? | `select`, `size` | Geçerli olanları seç, say |

**İndislere dikkat:** Dizilerde indis **0'dan** başlamaktadır. 1. hanenin indisi 0, 2. hanenin indisi 1'dir. "1. hane 1 ile, 2. hane 3 ile" kuralı bu yüzden "**çift indis 1 ile, tek indis 3 ile**" olmaktadır.

**10'a tamamlama:** Toplam 66 ise `66 % 10` → 6, `10 - 6` → 4'tür. Ama toplam 70 ise `70 % 10` → 0, `10 - 0` → 10 olmaktadır, oysa kontrol basamağı 0 olmalıdır. Bu yüzden sonuç bir kez daha `% 10` ile alınmaktadır: `(10 - toplam % 10) % 10`.

**Metotlara bölmek:** Program, Hafta 5'te görülen `def` ile küçük metotlara bölünürse okunması ve denenmesi kolaylaşmaktadır. Adı `?` ile biten metotlar (`digits?`, `valid?`) derste görüldüğü gibi `true` ya da `false` döndürmektedir.

---

## 28. Çözüm

> **📄 main.rb**
>
> ```ruby
> def digits?(code)
>   code.size == 13 && code.chars.all? { |char| char >= '0' && char <= '9' }
> end
>
> def check_digit(digits)
>   sum = 0
>   digits.first(12).each_with_index do |digit, i|
>     sum += i.even? ? digit : digit * 3
>   end
>   (10 - sum % 10) % 10
> end
>
> def valid?(code)
>   return false unless digits?(code)
>
>   digits = code.chars.map { |char| char.to_i }
>   check_digit(digits) == digits.last
> end
>
> def origin(code)
>   code.start_with?('868', '869') ? 'Türkiye' : 'yurt dışı'
> end
>
> codes = gets.split
> codes.each do |code|
>   if !digits?(code)
>     puts "#{code}: BİÇİM HATALI"
>   elsif valid?(code)
>     puts "#{code}: GEÇERLİ (#{origin(code)})"
>   else
>     puts "#{code}: HATALI"
>   end
> end
> puts "#{codes.size} barkoddan #{codes.select { |code| valid?(code) }.size} tanesi geçerli"
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "8690504012344 8690504012340 5901234123457" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> 8690504012344: GEÇERLİ (Türkiye)
> 8690504012340: HATALI
> 5901234123457: GEÇERLİ (yurt dışı)
> 3 barkoddan 2 tanesi geçerli
> ```

### Çözüm satır satır

| Kod | Açıklama |
| --- | --- |
| `def digits?(code)` | Barkodun biçimini denetlemektedir: 13 karakter olmalı ve **bütün** karakterler rakam olmalıdır (`all?`). Karşılaştırma ASCII kodlarıyla yapılmaktadır: `'0'` ile `'9'` arasındaki karakterler rakamdır. |
| `def check_digit(digits)` | Hane dizisinden kontrol basamağını hesaplamaktadır. |
| `sum = 0` | Toplam, **bloktan önce** tanımlanmaktadır. Blok içinde tanımlansaydı blok dışında kullanılamazdı (blok kapsamı). |
| `digits.first(12).each_with_index do \|digit, i\|` | İlk 12 hane, indisleriyle birlikte dolaşılmaktadır. |
| `sum += i.even? ? digit : digit * 3` | Üçlü operatör: indis çiftse hane olduğu gibi, tekse 3 ile çarpılarak toplama eklenmektedir. |
| `(10 - sum % 10) % 10` | Toplamı 10'un katına tamamlayan sayı. Metodun son satırının değeri metodun dönüş değeridir. |
| `def valid?(code)` | Biçim doğruysa haneleri sayıya çevirip hesaplanan kontrol basamağını son haneyle karşılaştırmaktadır. |
| `return false unless digits?(code)` | Biçim hatalıysa hesap yapılmadan `false` dönülmektedir. |
| `code.chars.map { \|char\| char.to_i }` | `'869...'` dizgisi `[8, 6, 9, ...]` dizisine çevrilmektedir. |
| `check_digit(digits) == digits.last` | Hesaplanan kontrol basamağı ile barkodun son hanesi karşılaştırılmaktadır. |
| `def origin(code)` | `start_with?` birden fazla başlangıç alabilmektedir: `'868'` ya da `'869'` ile başlıyorsa Türkiye. |
| `codes = gets.split` | Satırdaki barkodlar boşluklardan ayrılıp bir diziye konmaktadır. |
| `codes.each do \|code\|` | Her barkod için `if`/`elsif`/`else` ile uygun satır yazılmaktadır. |
| `codes.select { \|code\| valid?(code) }.size` | Geçerli barkodlar seçilip sayılmaktadır. |

### Çözüm nasıl çalışır

`8690504012344` için `check_digit` içindeki değerler:

| `i` | `digit` | `i.even?` | Eklenen | `sum` |
| --- | --- | --- | --- | --- |
| 0 | 8 | true | 8 | 8 |
| 1 | 6 | false | 18 | 26 |
| 2 | 9 | true | 9 | 35 |
| 3 | 0 | false | 0 | 35 |
| 4 | 5 | true | 5 | 40 |
| 5 | 0 | false | 0 | 40 |
| 6 | 4 | true | 4 | 44 |
| 7 | 0 | false | 0 | 44 |
| 8 | 1 | true | 1 | 45 |
| 9 | 2 | false | 6 | 51 |
| 10 | 3 | true | 3 | 54 |
| 11 | 4 | false | 12 | 66 |

`(10 - 66 % 10) % 10` → `(10 - 6) % 10` → `4`. Son hane de 4 olduğu için `valid?` `true` döndürmektedir.

---

## 29. Sık yapılan hatalar

**1. Çarpanları ters vermek.** `sum += i.even? ? digit * 3 : digit` yazıldığında 1. hane 3 ile çarpılmaktadır. İndislerin 0'dan başladığı unutulmuştur:

> **⌨️ Terminal**
>
> ```bash
> echo "8690504012344 5901234123457" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> 8690504012344: HATALI
> 5901234123457: GEÇERLİ (yurt dışı)
> 2 barkoddan 1 tanesi geçerli
> ```

**2. 13 haneyi de toplama katmak.** `digits.first(12)` yerine `digits.each_with_index` yazıldığında kontrol basamağı da hesaba katılmaktadır:

> **⌨️ Terminal**
>
> ```bash
> echo "8690504012344 5901234123457" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> 8690504012344: HATALI
> 5901234123457: HATALI
> 2 barkoddan 0 tanesi geçerli
> ```

**3. Sondaki `% 10`'u unutmak.** `(10 - sum % 10)` yazıldığında toplam 10'un katı olan barkodlarda kontrol basamağı 0 yerine 10 çıkmaktadır. `8691234567890` barkodunda toplam 130'dur:

> **⌨️ Terminal**
>
> ```bash
> echo "8691234567890 8690504012344" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> 8691234567890: HATALI
> 8690504012344: GEÇERLİ (Türkiye)
> 2 barkoddan 1 tanesi geçerli
> ```

**4. Haneleri sayıya çevirmeyi unutmak.** `code.chars` ile elde edilen haneler dizgidir. `'8' * 3` sonucu `24` değil `'888'`'dir (Hafta 9'daki dizgiyi sayıyla çarpma). Toplama yapılmaya çalışıldığında program hata vermektedir:

> **⌨️ Terminal**
>
> ```bash
> echo "8690504012344" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> main.rb:8:in `+': String can't be coerced into Integer (TypeError)
>
>     sum += i.even? ? digit : digit * 3
>            ^^^^^^^^^^^^^^^^^^^^^^^^^^^
> 	from main.rb:8:in `block in check_digit'
> 	from main.rb:7:in `each'
> 	from main.rb:7:in `each_with_index'
> 	from main.rb:7:in `check_digit'
> 	from main.rb:17:in `valid?'
> 	from main.rb:28:in `block in <main>'
> 	from main.rb:25:in `each'
> 	from main.rb:25:in `<main>'
> ```

**5. Kontrol basamağını dizgiyle karşılaştırmak.** `check_digit(digits) == code[-1]` yazıldığında sayı (`4`) dizgiyle (`'4'`) karşılaştırılmaktadır. Sayı ile dizgi hiçbir zaman eşit olmadığı için bütün barkodlar hatalı çıkmaktadır:

> **⌨️ Terminal**
>
> ```bash
> echo "8690504012344 5901234123457" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> 8690504012344: HATALI
> 5901234123457: HATALI
> 2 barkoddan 0 tanesi geçerli
> ```

**6. Barkodları virgülle ayırmak.** Girdide barkodlar boşlukla ayrıldığı halde `gets.split(',')` yazıldığında bütün satır tek bir barkod sayılmaktadır:

> **⌨️ Terminal**
>
> ```bash
> echo "8690504012344 5901234123457" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> 8690504012344 5901234123457: BİÇİM HATALI
> 1 barkoddan 0 tanesi geçerli
> ```

---

## 30. Bitirenler için ek egzersizler

Aşağıdaki programların çözümü verilmemiştir. Barkod ödevindeki metotları (`check_digit`, `valid?`, `origin`) kullanarak yazınız. Programınızın çıktısı verilen çıktıyla aynı olmalıdır.

**1. Adım adım hesap.** Tek bir barkod okuyunuz. İlk 12 hanenin her biri için `hane x çarpan = çarpım` satırını, sonra toplamı ve kontrol basamağını yazınız.

> **⌨️ Terminal**
>
> ```bash
> echo "8690504012344" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> 8 x 1 = 8
> 6 x 3 = 18
> 9 x 1 = 9
> 0 x 3 = 0
> 5 x 1 = 5
> 0 x 3 = 0
> 4 x 1 = 4
> 0 x 3 = 0
> 1 x 1 = 1
> 2 x 3 = 6
> 3 x 1 = 3
> 4 x 3 = 12
> Toplam: 66
> Kontrol basamağı: 4
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "5901234123457" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> 5 x 1 = 5
> 9 x 3 = 27
> 0 x 1 = 0
> 1 x 3 = 3
> 2 x 1 = 2
> 3 x 3 = 9
> 4 x 1 = 4
> 1 x 3 = 3
> 2 x 1 = 2
> 3 x 3 = 9
> 4 x 1 = 4
> 5 x 3 = 15
> Toplam: 83
> Kontrol basamağı: 7
> ```

**2. Ülkeye göre gruplama.** Tek satırda barkodlar okuyunuz. Geçerli barkodları Türkiye ve yurt dışı olarak iki gruba ayırıp her grubu virgülle ayırarak yazınız. Geçersiz barkodları ayrı bir satırda listeleyiniz. Bir grup boşsa `-` yazınız.

> **⌨️ Terminal**
>
> ```bash
> echo "8690504012344 5901234123457 8690504012340 8680000000013" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> Türkiye: 8690504012344, 8680000000013
> Yurt dışı: 5901234123457
> Geçersiz: 8690504012340
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "4006381333931 12345" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> Türkiye: -
> Yurt dışı: 4006381333931
> Geçersiz: 12345
> ```

**3. Market fişi.** Tek satırda `barkod:fiyat` biçiminde ürünler okuyunuz (fiyat tam sayı, TL). Geçerli barkodlu ürünleri fişe yazınız, hatalı barkodlu ürünler için `OKUNAMADI` yazınız. En sonda yalnızca geçerli ürünlerin toplamını yazınız. (İpucu: `'8690504012344:25'.split(':')` → `['8690504012344', '25']`)

> **⌨️ Terminal**
>
> ```bash
> echo "8690504012344:25 5901234123457:40 8690504012340:15" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> 8690504012344 25 TL
> 5901234123457 40 TL
> 8690504012340 OKUNAMADI
> Toplam: 65 TL
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "8680000000013:120 8691234567890:8" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> 8680000000013 120 TL
> 8691234567890 8 TL
> Toplam: 128 TL
> ```
