# Uygulama Sınavı Hafta 10, B oturumu: T.C. Kimlik No Doğrulayıcı (Çözüm)

Soru metni [Hafta-10-Uygulama-B.md](Hafta-10-Uygulama-B.md) dosyasındadır.

Hafta 10'un konusu dizgiler ve dizilerdir. Çalışma ödevi [Hafta-10-Odev.md](Hafta-10-Odev.md) (Barkod Doğrulayıcı) dosyasındadır. Bu soru ödevle aynı konuları ve aynı program iskeletini (okuma → her öge için denetim → nedenli sonuç → özet) kullanmaktadır.

Soru metninde içi boş metotlardan oluşan bir **başlangıç kodu** verilmişti. Aşağıdaki çözümde metot adları ve parametreleri başlangıç koduyla aynıdır.

## Bu soruda kullanılan konular

- **Dizgiden diziye:** `gets.split` ile numaraları, `chars` ve `map` ile haneleri sayı dizisine çevirmek.
- **Biçim denetimi:** `size`, `all?` ve karakter karşılaştırması ile 11 rakam; indisle erişme (`id[0]`) ile ilk hanenin 0 olmaması.
- **İndisli dolaşma:** `each_with_index` ve `even?` ile tek/çift sıradaki haneleri ayrı toplamak. "1. hane" indis 0'dır: tek sıra = çift indis.
- **Blok kapsamı:** Toplam değişkenlerini bloktan önce tanımlamak.
- **Aritmetik:** `* 7`, çıkarma ve `% 10`. Ruby'de negatif sayının `% 10` sonucu 0–9 arasındadır (`-29 % 10` → `1`).
- **Dizi metotları:** `first(9)`, `first(10)`, `sum`, indisle erişme (`digits[9]`).
- **Metot tanımlama ve denetim sırası:** `return ... unless`, `return ... if` ile erken dönüş; `select` ile özet.

## Çözüm

> **📄 main.rb**
>
> ```ruby
> def digits?(id)
>   id.size == 11 && id.chars.all? { |char| char >= '0' && char <= '9' } && id[0] != '0'
> end
>
> def tenth_digit(digits)
>   odd_sum = 0
>   even_sum = 0
>   digits.first(9).each_with_index do |digit, i|
>     if i.even?
>       odd_sum += digit
>     else
>       even_sum += digit
>     end
>   end
>   (odd_sum * 7 - even_sum) % 10
> end
>
> def eleventh_digit(digits)
>   digits.first(10).sum % 10
> end
>
> def status(id)
>   return 'BİÇİM HATALI' unless digits?(id)
>
>   digits = id.chars.map { |char| char.to_i }
>   return 'HATALI (10. hane)' if tenth_digit(digits) != digits[9]
>   return 'HATALI (11. hane)' if eleventh_digit(digits) != digits[10]
>
>   'GEÇERLİ'
> end
>
> ids = gets.split
> ids.each do |id|
>   puts "#{id}: #{status(id)}"
> end
> puts "#{ids.size} numaradan #{ids.select { |id| status(id) == 'GEÇERLİ' }.size} tanesi geçerli"
> ```

### İş metotlara nasıl bölündü?

Programın tamamını tek blokta yazmak yerine her metoda **tek bir iş** verilmiştir. Küçük metotlar, büyük metotların içinde kullanılmaktadır:

| Metot | Tek işi | Neyi döndürür | Kim kullanır |
| --- | --- | --- | --- |
| `digits?(id)` | Biçim doğru mu? (11 rakam, ilk hane 0 değil) | `true` / `false` | `status` |
| `tenth_digit(digits)` | 10. haneyi hesaplamak | Sayı (0–9) | `status` |
| `eleventh_digit(digits)` | 11. haneyi hesaplamak | Sayı (0–9) | `status` |
| `status(id)` | Numaranın durumunu belirlemek | Dizgi (`'GEÇERLİ'`, `'HATALI (10. hane)'`, ...) | Ana program (`select` içinde de) |
| Ana program | Okumak, her numara için satır yazmak, özet | | |

Metotların hiçbiri `puts` kullanmamaktadır; hepsi bir değer **döndürmektedir**. Ekrana yazma işi yalnızca ana programdadır. Böylece her metot tek başına denenebilmektedir: `p tenth_digit([1, 0, 0, 0, 0, 0, 0, 0, 1, 4, 6])` satırı `4` yazdırmaktadır.

### Çözüm satır satır

| Kod | Açıklama |
| --- | --- |
| `def digits?(id)` | 11 karakter, hepsi rakam ve ilk karakter `'0'` değil. `id[0]` dizgi döndürdüğü için `'0'` ile karşılaştırılmaktadır. |
| `digits.first(9).each_with_index do \|digit, i\|` | İlk 9 hane dolaşılmaktadır. 10. hane yalnızca d1–d9'dan hesaplanmaktadır. |
| `if i.even?` | İndis 0, 2, 4, 6, 8 → 1., 3., 5., 7., 9. haneler (tek sıra). |
| `(odd_sum * 7 - even_sum) % 10` | Sonuç negatif olsa bile Ruby'de 0–9 arasında bir kalan elde edilmektedir. |
| `digits.first(10).sum % 10` | 11. hane ilk 10 hanenin toplamından hesaplanmaktadır. |
| `return 'BİÇİM HATALI' unless digits?(id)` | Biçim hatalıysa haneler hiç çevrilmemektedir; harf içeren girdide program çökmemektedir. |
| `return 'HATALI (10. hane)' if ...` | 10. hane yanlışsa 11. haneye bakılmadan dönülmektedir. |
| `ids.select { \|id\| status(id) == 'GEÇERLİ' }.size` | Geçerli numaralar sayılmaktadır. |

### Çözüm nasıl çalışır

`19090909018` için `tenth_digit` içindeki değerler:

| `i` | Sıra | `digit` | `i.even?` | `odd_sum` | `even_sum` |
| --- | --- | --- | --- | --- | --- |
| 0 | d1 | 1 | true | 1 | 0 |
| 1 | d2 | 9 | false | 1 | 9 |
| 2 | d3 | 0 | true | 1 | 9 |
| 3 | d4 | 9 | false | 1 | 18 |
| 4 | d5 | 0 | true | 1 | 18 |
| 5 | d6 | 9 | false | 1 | 27 |
| 6 | d7 | 0 | true | 1 | 27 |
| 7 | d8 | 9 | false | 1 | 36 |
| 8 | d9 | 0 | true | 1 | 36 |

`(1 * 7 - 36) % 10` → `-29 % 10` → `1`. `digits[9]` de 1 olduğu için 10. hane doğrudur. İlk 10 hanenin toplamı 38, `38 % 10` → `8` = `digits[10]`. Numara geçerlidir.

Bu örnek, çıkarma sonucunun negatif olduğu durumu göstermektedir. C, Java gibi dillerde `-29 % 10` sonucu `-9` olmaktadır; Ruby'de `1`'dir. Bu yüzden Ruby'de `+ 10` ya da `abs` gibi ek işlemlere gerek yoktur; eklenirse sonuç bozulabilir.

### Aynı sonucu veren başka çözümler

- Tek ve çift sıra toplamlarını indisle doğrudan yazmak: `digits[0] + digits[2] + digits[4] + digits[6] + digits[8]`. Okunabilir ve doğrudur.
- `each_with_index` yerine `select` ile ayırmak: `digits.first(9).select.with_index { ... }` (derste gösterilmedi).
- 10. ve 11. haneyi hesaplayıp `digits[9]`, `digits[10]` yerine dizgi olarak karşılaştırmak: `tenth_digit(digits).to_s == id[9]`.
- `status` metodu yerine `if`/`elsif`/`else` zinciriyle doğrudan `puts` etmek.
- İlk hane denetimini `id.start_with?('0')` ile yapmak.

## Programınızı deneyebileceğiniz girdiler

| Girdi | Beklenen çıktı | Neyi yoklar |
| --- | --- | --- |
| `10000000146` | 10000000146: GEÇERLİ<br>1 numaradan 1 tanesi geçerli | Soru metnindeki örnek |
| `12345678950 10000000147 10000000136` | 12345678950: GEÇERLİ<br>10000000147: HATALI (11. hane)<br>10000000136: HATALI (10. hane)<br>3 numaradan 1 tanesi geçerli | Geçerli, 11. hane hatalı, 10. hane hatalı |
| `19090909018` | 19090909018: GEÇERLİ<br>1 numaradan 1 tanesi geçerli | Negatif fark: `-29 % 10` |
| `01234567840` | 01234567840: BİÇİM HATALI<br>1 numaradan 0 tanesi geçerli | Kontrol haneleri tutuyor ama ilk hane 0 |
| `1234567895A 1234567890` | 1234567895A: BİÇİM HATALI<br>1234567890: BİÇİM HATALI<br>2 numaradan 0 tanesi geçerli | Harf ve eksik hane: program çökmemeli |
| `11111111110 22222222220` | 11111111110: GEÇERLİ<br>22222222220: GEÇERLİ<br>2 numaradan 2 tanesi geçerli | Birden fazla geçerli numara |

## İki deneme daha

Laboratuvarda programları denemek için kullanılan iki girdi daha (biri 1, biri 4 girişli):

**1 girişli**

> **⌨️ Terminal**
>
> ```bash
> echo "98765432150" | ruby main.rb
> ```

> **🖥️ Beklenen çıktı**
>
> ```
> 98765432150: GEÇERLİ
> 1 numaradan 1 tanesi geçerli
> ```

**4 girişli**

> **⌨️ Terminal**
>
> ```bash
> echo "98765432150 98765432151 98765432140 0987654321" | ruby main.rb
> ```

> **🖥️ Beklenen çıktı**
>
> ```
> 98765432150: GEÇERLİ
> 98765432151: HATALI (11. hane)
> 98765432140: HATALI (10. hane)
> 0987654321: BİÇİM HATALI
> 4 numaradan 1 tanesi geçerli
> ```

## Sık yapılan hatalar

Aşağıdaki çıktılar, çözümde ilgili satır değiştirilerek elde edilmiştir.

**1. Tek ve çift sırayı ters almak**

İndislerin 0'dan başladığı unutulmuş, 1. hane çift sıraya konmuştur.

> **⌨️ Terminal**
>
> ```bash
> echo "10000000146 12345678950" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> 10000000146: HATALI (10. hane)
> 12345678950: GEÇERLİ
> 2 numaradan 1 tanesi geçerli
> ```

Doğru çıktı:

> **🖥️ Çıktı**
>
> ```
> 10000000146: GEÇERLİ
> 12345678950: GEÇERLİ
> 2 numaradan 2 tanesi geçerli
> ```

**2. 10. hane için ilk 9 yerine bütün haneleri dolaşmak**

`first(9)` yazılmayınca d10 ve d11 de toplamlara girmektedir.

> **⌨️ Terminal**
>
> ```bash
> echo "10000000146" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> 10000000146: HATALI (10. hane)
> 1 numaradan 0 tanesi geçerli
> ```

Doğru çıktı:

> **🖥️ Çıktı**
>
> ```
> 10000000146: GEÇERLİ
> 1 numaradan 1 tanesi geçerli
> ```

**3. 11. hane için 11 hanenin hepsini toplamak**

`first(10)` yerine `digits.sum` yazılınca d11 kendi toplamına katılmaktadır.

> **⌨️ Terminal**
>
> ```bash
> echo "10000000146" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> 10000000146: HATALI (11. hane)
> 1 numaradan 0 tanesi geçerli
> ```

Doğru çıktı:

> **🖥️ Çıktı**
>
> ```
> 10000000146: GEÇERLİ
> 1 numaradan 1 tanesi geçerli
> ```

**4. Haneleri sayıya çevirmemek**

Haneler dizgi olarak kaldığı için `0 + '1'` toplaması yapılamamakta, `TypeError` alınmaktadır.

> **⌨️ Terminal**
>
> ```bash
> echo "10000000146" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> main.rb:10:in `+': String can't be coerced into Integer (TypeError)
>
>       odd_sum += digit
>                  ^^^^^
> 	from main.rb:10:in `block in tenth_digit'
> 	from main.rb:8:in `each'
> 	from main.rb:8:in `each_with_index'
> 	from main.rb:8:in `tenth_digit'
> 	from main.rb:26:in `status'
> 	from main.rb:34:in `block in <main>'
> 	from main.rb:33:in `each'
> 	from main.rb:33:in `<main>'
> ```

Doğru çıktı:

> **🖥️ Çıktı**
>
> ```
> 10000000146: GEÇERLİ
> 1 numaradan 1 tanesi geçerli
> ```

**5. Sayıyı dizgiyle karşılaştırmak**

`digits[9]` yerine `id[9]` yazılınca `4 != '4'` her zaman `true` olmaktadır.

> **⌨️ Terminal**
>
> ```bash
> echo "10000000146" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> 10000000146: HATALI (10. hane)
> 1 numaradan 0 tanesi geçerli
> ```

Doğru çıktı:

> **🖥️ Çıktı**
>
> ```
> 10000000146: GEÇERLİ
> 1 numaradan 1 tanesi geçerli
> ```

**6. İlk hane denetimini unutmak**

Kontrol haneleri tutan ama 0 ile başlayan numara geçerli sayılmaktadır.

> **⌨️ Terminal**
>
> ```bash
> echo "01234567840" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> 01234567840: GEÇERLİ
> 1 numaradan 1 tanesi geçerli
> ```

Doğru çıktı:

> **🖥️ Çıktı**
>
> ```
> 01234567840: BİÇİM HATALI
> 1 numaradan 0 tanesi geçerli
> ```
