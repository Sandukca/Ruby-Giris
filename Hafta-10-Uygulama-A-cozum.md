# Uygulama Sınavı Hafta 10, A oturumu: Parola Denetleyicisi (Çözüm)

Soru metni [Hafta-10-Uygulama-A.md](Hafta-10-Uygulama-A.md) dosyasındadır.

Hafta 10'un konusu dizgiler ve dizilerdir. Çalışma ödevi [Hafta-10-Odev.md](Hafta-10-Odev.md) (Barkod Doğrulayıcı) dosyasındadır. Bu soru ödevle aynı konuları ve aynı program iskeletini (okuma → her öge için denetim → nedenli sonuç → özet) kullanmaktadır.

Soru metninde içi boş metotlardan oluşan bir **başlangıç kodu** verilmişti. Aşağıdaki çözümde metot adları ve parametreleri başlangıç koduyla aynıdır.

## Bu soruda kullanılan konular

- **Dizgiden diziye:** `gets.split` ile parolaları, `chars` ile karakterleri diziye çevirmek.
- **Karakter karşılaştırması:** ASCII sırasına göre `char >= 'A' && char <= 'Z'` gibi aralık denetimleri (Hafta 10 sayfası, "Karakter ve ASCII tablo" bölümü).
- **Koleksiyon predikatörleri:** "en az bir" kuralını `any?` ile ifade etmek (`all?` ile karıştırmamak).
- **Diziye eleman ekleme:** Eksik kuralları boş bir diziye `<<` ile toplamak, `if`/`unless` değiştiricileri.
- **Diziden dizgiye:** Eksikleri `join(', ')` ile tek satırda yazmak.
- **Metot tanımlama:** `def`, `?` ile biten metotlar (`upper?`, `strong?`), dizi döndüren metot (`problems`).
- **Seçme ve en büyüğü bulma:** `select` ile güçlü parolalar, `max_by` ile en uzunu; boş dizi durumunu üçlü operatörle ele almak.

## Çözüm

> **📄 main.rb**
>
> ```ruby
> def upper?(char)
>   char >= 'A' && char <= 'Z'
> end
>
> def lower?(char)
>   char >= 'a' && char <= 'z'
> end
>
> def digit?(char)
>   char >= '0' && char <= '9'
> end
>
> def problems(password)
>   chars = password.chars
>   list = []
>   list << 'kısa' if password.size < 8
>   list << 'büyük harf yok' unless chars.any? { |char| upper?(char) }
>   list << 'küçük harf yok' unless chars.any? { |char| lower?(char) }
>   list << 'rakam yok' unless chars.any? { |char| digit?(char) }
>   list
> end
>
> def strong?(password)
>   problems(password).empty?
> end
>
> passwords = gets.split
> passwords.each do |password|
>   if strong?(password)
>     puts "#{password}: GÜÇLÜ"
>   else
>     puts "#{password}: ZAYIF (#{problems(password).join(', ')})"
>   end
> end
>
> strong = passwords.select { |password| strong?(password) }
> puts "#{passwords.size} paroladan #{strong.size} tanesi güçlü"
> longest = strong.empty? ? '-' : strong.max_by { |password| password.size }
> puts "En uzun güçlü parola: #{longest}"
> ```

### İş metotlara nasıl bölündü?

Programın tamamını tek blokta yazmak yerine her metoda **tek bir iş** verilmiştir. Küçük metotlar, büyük metotların içinde kullanılmaktadır:

| Metot | Tek işi | Neyi döndürür | Kim kullanır |
| --- | --- | --- | --- |
| `upper?(char)` | Bir karakter büyük harf mi? | `true` / `false` | `problems` |
| `lower?(char)` | Bir karakter küçük harf mi? | `true` / `false` | `problems` |
| `digit?(char)` | Bir karakter rakam mı? | `true` / `false` | `problems` |
| `problems(password)` | Parolanın eksik kurallarını bulmak | Dizi (`['kısa', ...]` ya da `[]`) | `strong?`, ana program |
| `strong?(password)` | Parola güçlü mü? | `true` / `false` | Ana program (`select` içinde de) |
| Ana program | Okumak, her parola için satır yazmak, özet | | |

Metotların hiçbiri `puts` kullanmamaktadır; hepsi bir değer **döndürmektedir**. Ekrana yazma işi yalnızca ana programdadır. Böylece her metot tek başına denenebilmektedir: `p problems('merhaba')` satırı `["kısa", "büyük harf yok", "rakam yok"]` yazdırmaktadır.

### Çözüm satır satır

| Kod | Açıklama |
| --- | --- |
| `def upper?(char)` ... `def digit?(char)` | Karakterin hangi gruba girdiği ASCII sırasına göre denetlenmektedir. `Ş`, `ç` gibi Türkçe harfler bu aralıklarda olmadığı için sayılmamaktadır. |
| `list = []` | Eksik kurallar için boş bir dizi oluşturulmaktadır. |
| `list << 'kısa' if password.size < 8` | 8'den kısa ise `'kısa'` diziye eklenmektedir. 8 karakterlik parola kısa değildir (`<=` değil `<`). |
| `unless chars.any? { \|char\| upper?(char) }` | "En az bir büyük harf" kuralı `any?` ile denetlenmektedir. Hiç büyük harf yoksa eksik eklenmektedir. |
| `problems(password).empty?` | Eksik yoksa parola güçlüdür. |
| `problems(password).join(', ')` | Eksikler tablo sırasıyla, `, ` ile ayrılarak tek dizgiye çevrilmektedir. |
| `strong = passwords.select { ... }` | Güçlü parolalar ayrı bir diziye seçilmektedir. |
| `strong.empty? ? '-' : strong.max_by { ... }` | `max_by` eşitlikte ilk ögeyi döndürmektedir. Boş dizide `nil` döndüğü için önce `empty?` denetlenmektedir. |

### Çözüm nasıl çalışır

`merhaba` için `problems` metodunda her satırdan sonra `list` dizisi:

| Satır | Koşul | `list` |
| --- | --- | --- |
| `list = []` | | `[]` |
| uzunluk | `7 < 8` → `true` | `['kısa']` |
| büyük harf | `any?` → `false` | `['kısa', 'büyük harf yok']` |
| küçük harf | `any?` → `true` (ilk karakter `m`) | `['kısa', 'büyük harf yok']` |
| rakam | `any?` → `false` | `['kısa', 'büyük harf yok', 'rakam yok']` |

`join(', ')` sonucu `kısa, büyük harf yok, rakam yok` olmakta, satır `merhaba: ZAYIF (kısa, büyük harf yok, rakam yok)` biçiminde yazılmaktadır.

### Aynı sonucu veren başka çözümler

- Karakter denetimini metot tanımlamadan doğrudan blok içinde yazmak (`chars.any? { |c| c >= 'A' && c <= 'Z' }`).
- Eksikleri `list << ...` yerine dört ayrı `if` ile bir dizgiye eklemek, sonra sondaki `, ` karakterlerini `delete_suffix(', ')` ya da `chomp(', ')` ile silmek.
- Dört kuralı bir dizgi dizisi ve `select` ile süzmek, örneğin her kural için `true`/`false` dizisi oluşturup `each_with_index` ile adları seçmek.
- En uzun güçlü parola için `max_by` yerine `each` ile en uzunu tutmak. Eşitlikte ilkinin kalması için `>` kullanılmalıdır (`>=` son geleni seçer).
- Dikkat: `sort_by { |p| p.size }.last` doğru değildir. Eşit uzunluktaki parolalarda ilk girileni vermeyebilmektedir (bkz. sık yapılan hatalar).
- `char =~ /[A-Z]/` ya da `match?` gibi düzenli ifadeler: derste daha sonra işlenmektedir.

## Programınızı deneyebileceğiniz girdiler

| Girdi | Beklenen çıktı | Neyi yoklar |
| --- | --- | --- |
| `Ankara06` | Ankara06: GÜÇLÜ<br>1 paroladan 1 tanesi güçlü<br>En uzun güçlü parola: Ankara06 | Soru metnindeki örnek, tam 8 karakter |
| `merhaba Samsun2026x 12345678 KISA1a` | merhaba: ZAYIF (kısa, büyük harf yok, rakam yok)<br>Samsun2026x: GÜÇLÜ<br>12345678: ZAYIF (büyük harf yok, küçük harf yok)<br>KISA1a: ZAYIF (kısa)<br>4 paroladan 1 tanesi güçlü<br>En uzun güçlü parola: Samsun2026x | Farklı eksik bileşimleri |
| `12345678` | 12345678: ZAYIF (büyük harf yok, küçük harf yok)<br>1 paroladan 0 tanesi güçlü<br>En uzun güçlü parola: - | Yalnızca rakam: `kısa` yazılmamalı |
| `Şifre2026` | Şifre2026: ZAYIF (büyük harf yok)<br>1 paroladan 0 tanesi güçlü<br>En uzun güçlü parola: - | Türkçe büyük harf sayılmaz |
| `Programlama1 RubyDili2026` | Programlama1: GÜÇLÜ<br>RubyDili2026: GÜÇLÜ<br>2 paroladan 2 tanesi güçlü<br>En uzun güçlü parola: Programlama1 | Eşit uzunluk: ilk girilen |
| `a1B abc` | a1B: ZAYIF (kısa)<br>abc: ZAYIF (kısa, büyük harf yok, rakam yok)<br>2 paroladan 0 tanesi güçlü<br>En uzun güçlü parola: - | Hiç güçlü parola yok: `-` |
| `ABCDEFGH abcdefgh` | ABCDEFGH: ZAYIF (küçük harf yok, rakam yok)<br>abcdefgh: ZAYIF (büyük harf yok, rakam yok)<br>2 paroladan 0 tanesi güçlü<br>En uzun güçlü parola: - | Yalnızca harf: iki eksik |

## İki deneme daha

Laboratuvarda programları denemek için kullanılan iki girdi daha (biri 1, biri 4 girişli):

**1 girişli**

> **⌨️ Terminal**
>
> ```bash
> echo "Kod2026x" | ruby main.rb
> ```

> **🖥️ Beklenen çıktı**
>
> ```
> Kod2026x: GÜÇLÜ
> 1 paroladan 1 tanesi güçlü
> En uzun güçlü parola: Kod2026x
> ```

**4 girişli**

> **⌨️ Terminal**
>
> ```bash
> echo "Bilgisayar7 parola PAROLA99 Ruby2026kod" | ruby main.rb
> ```

> **🖥️ Beklenen çıktı**
>
> ```
> Bilgisayar7: GÜÇLÜ
> parola: ZAYIF (kısa, büyük harf yok, rakam yok)
> PAROLA99: ZAYIF (küçük harf yok)
> Ruby2026kod: GÜÇLÜ
> 4 paroladan 2 tanesi güçlü
> En uzun güçlü parola: Bilgisayar7
> ```

## Sık yapılan hatalar

Aşağıdaki çıktılar, çözümde ilgili satır değiştirilerek elde edilmiştir.

**1. `any?` yerine `all?` kullanmak**

`unless chars.all? { |char| upper?(char) }` yazılınca kural "bütün karakterler büyük harf olmalı" anlamına gelmektedir.

> **⌨️ Terminal**
>
> ```bash
> echo "Ankara06" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> Ankara06: ZAYIF (büyük harf yok)
> 1 paroladan 0 tanesi güçlü
> En uzun güçlü parola: -
> ```

Doğru çıktı:

> **🖥️ Çıktı**
>
> ```
> Ankara06: GÜÇLÜ
> 1 paroladan 1 tanesi güçlü
> En uzun güçlü parola: Ankara06
> ```

**2. `<` yerine `<=` kullanmak**

`password.size <= 8` yazılınca tam 8 karakterlik parolalar kısa sayılmaktadır.

> **⌨️ Terminal**
>
> ```bash
> echo "Ankara06" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> Ankara06: ZAYIF (kısa)
> 1 paroladan 0 tanesi güçlü
> En uzun güçlü parola: -
> ```

Doğru çıktı:

> **🖥️ Çıktı**
>
> ```
> Ankara06: GÜÇLÜ
> 1 paroladan 1 tanesi güçlü
> En uzun güçlü parola: Ankara06
> ```

**3. `join` unutmak**

Dizi doğrudan enterpolasyona konunca köşeli parantez ve tırnaklarla yazılmaktadır.

> **⌨️ Terminal**
>
> ```bash
> echo "merhaba" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> merhaba: ZAYIF (["kısa", "büyük harf yok", "rakam yok"])
> 1 paroladan 0 tanesi güçlü
> En uzun güçlü parola: -
> ```

Doğru çıktı:

> **🖥️ Çıktı**
>
> ```
> merhaba: ZAYIF (kısa, büyük harf yok, rakam yok)
> 1 paroladan 0 tanesi güçlü
> En uzun güçlü parola: -
> ```

**4. Büyük harfi `char == char.upcase` ile denetlemek**

Rakamların `upcase` sonucu kendileridir, bu yüzden rakamlar da büyük harf sayılmaktadır.

> **⌨️ Terminal**
>
> ```bash
> echo "12345678" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> 12345678: ZAYIF (küçük harf yok)
> 1 paroladan 0 tanesi güçlü
> En uzun güçlü parola: -
> ```

Doğru çıktı:

> **🖥️ Çıktı**
>
> ```
> 12345678: ZAYIF (büyük harf yok, küçük harf yok)
> 1 paroladan 0 tanesi güçlü
> En uzun güçlü parola: -
> ```

**5. Boş dizide `max_by`**

Güçlü parola yoksa `max_by` `nil` döndürmekte, satırın sonu boş kalmaktadır.

> **⌨️ Terminal**
>
> ```bash
> echo "a1B abc" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> a1B: ZAYIF (kısa)
> abc: ZAYIF (kısa, büyük harf yok, rakam yok)
> 2 paroladan 0 tanesi güçlü
> En uzun güçlü parola: 
> ```

Doğru çıktı:

> **🖥️ Çıktı**
>
> ```
> a1B: ZAYIF (kısa)
> abc: ZAYIF (kısa, büyük harf yok, rakam yok)
> 2 paroladan 0 tanesi güçlü
> En uzun güçlü parola: -
> ```

**6. `list = []` satırını unutmak**

Dizi oluşturulmadan `<<` kullanılınca hata alınmaktadır.

> **⌨️ Terminal**
>
> ```bash
> echo "merhaba" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> main.rb:15:in `problems': undefined local variable or method `list' for main:Object (NameError)
> 	from main.rb:23:in `strong?'
> 	from main.rb:28:in `block in <main>'
> 	from main.rb:27:in `each'
> 	from main.rb:27:in `<main>'
> ```

Doğru çıktı:

> **🖥️ Çıktı**
>
> ```
> merhaba: ZAYIF (kısa, büyük harf yok, rakam yok)
> 1 paroladan 0 tanesi güçlü
> En uzun güçlü parola: -
> ```

**7. En uzun parolayı `sort_by ... .last` ile bulmak**

`sort_by` eşit uzunluktaki ögelerin sırasını korumayı garanti etmemektedir. Bu örnekte ilk girilen yerine ikinci parola yazılmaktadır.

> **⌨️ Terminal**
>
> ```bash
> echo "Programlama1 RubyDili2026" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> Programlama1: GÜÇLÜ
> RubyDili2026: GÜÇLÜ
> 2 paroladan 2 tanesi güçlü
> En uzun güçlü parola: RubyDili2026
> ```

Doğru çıktı:

> **🖥️ Çıktı**
>
> ```
> Programlama1: GÜÇLÜ
> RubyDili2026: GÜÇLÜ
> 2 paroladan 2 tanesi güçlü
> En uzun güçlü parola: Programlama1
> ```
