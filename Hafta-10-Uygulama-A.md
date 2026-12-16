# Ruby Uygulama Sınavı: Hafta 10 (A oturumu)

**Süre:** 50 dakika · **Puan:** 100

Programınızı `main.rb` dosyasına yazınız ve terminalden çalıştırınız. Programınızı yalnızca verilen örneklerle değil, kendi seçtiğiniz değerlerle de deneyiniz.

**Bu sayfadaki kutular**

Sayfadaki her kutunun üstünde, o kutunun nereye yazılacağını gösteren bir başlık bulunmaktadır:

| Kutu başlığı | Ne yapılmalı |
| --- | --- |
| ⌨️ **Terminal** | Komutu terminale yazınız ve Enter'a basınız. |
| 📄 **main.rb** | Kodu VS Code'da `main.rb` dosyasına yazınız ve **Ctrl + S** ile kaydediniz. Bu kod terminale yazılmaz. |
| 🖥️ **Çıktı** | Programın ekrana yazdığı sonuçtur. Kendi programınızın çıktısıyla karşılaştırınız. |

**Ruby kodunu yanlışlıkla terminale yapıştırırsanız** terminal Ruby'yi tanımadığı için `command not found` gibi mesajlar vermektedir. Satır başında `>` işareti çıkıp terminal beklerse **Ctrl + C** ile çıkınız. Kodu dosyaya yazıp kaydediniz, sonra terminalde `ruby main.rb` komutunu çalıştırınız.

---

## Programı oluşturma ve çalıştırma

> **⌨️ Terminal**
>
> ```bash
> cd /mnt/c/Users/vagrant/Desktop   # okul bilgisayarında masaüstüne gitmektedir
> mkdir Hafta10                     # Hafta10 adında bir klasör oluşturmaktadır
> cd Hafta10                        # Hafta10 klasörüne girmektedir
> touch main.rb                     # boş bir main.rb dosyası oluşturmaktadır
> code main.rb                      # main.rb dosyasını VS Code editöründe açmaktadır
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "Ankara06" | ruby main.rb       # girdi programa doğrudan verilmektedir
> ```

---

## Soru: Parola denetleyicisi

Bir web sitesi, kayıt olan kullanıcıların zayıf parola seçmesini engellemek istemektedir. Sizden, verilen parolaları kurallara göre denetleyen bir program yazmanız istenmektedir.

Kullanıcıdan tek satırda, aralarında boşluk olan bir ya da daha fazla **parola** okuyunuz. Her parolayı aşağıdaki dört kurala göre denetleyiniz:

| Sıra | Kural | Kural sağlanmazsa yazılacak |
| --- | --- | --- |
| 1 | En az **8** karakter | `kısa` |
| 2 | En az bir **büyük harf** (`A`–`Z`) | `büyük harf yok` |
| 3 | En az bir **küçük harf** (`a`–`z`) | `küçük harf yok` |
| 4 | En az bir **rakam** (`0`–`9`) | `rakam yok` |

Harf kurallarında yalnızca İngiliz alfabesindeki harfler sayılmaktadır. Örneğin `Ş` büyük harf, `ç` küçük harf kuralını sağlamamaktadır.

**Çıktı biçimi**

- Parola dört kuralı da sağlıyorsa: `<parola>: GÜÇLÜ`
- Sağlamıyorsa: `<parola>: ZAYIF (<eksikler>)`. Eksikler yukarıdaki tablonun sırasıyla, aralarına virgül ve boşluk konarak yazılmaktadır.
- Ardından bir özet satırı: `<parola sayısı> paroladan <güçlü parola sayısı> tanesi güçlü`
- En sonda: `En uzun güçlü parola: <parola>`. Aynı uzunlukta birden fazla güçlü parola varsa **ilk girilen** yazılmaktadır. Hiç güçlü parola yoksa `-` yazılmaktadır.

**Kurallar**

- Parolaları `gets.split` ile okuyunuz.
- Dizilerde dolaşmak için derste gösterilen metotları (`each`, `select`, `any?`, `all?`, `map`, ...) kullanınız. Dizi dolaşmak için `while` kullanmayınız.
- Ekrana yalnızca istenen satırları yazdırınız. "Parolaları giriniz" gibi bir mesaj yazdırmayınız.
- Programınızı denerken **gerçek parolalarınızı kullanmayınız**. Sayfadaki örnekleri ya da uydurduğunuz parolaları kullanınız.

---

## Başlangıç kodu

Aşağıdaki kodu `main.rb` dosyanıza kopyalayarak başlayınız. Her metodun üstündeki yorum, metodun ne yapması gerektiğini ve örnek değerleri göstermektedir. Metotların içini doldurunuz, ana programı da dosyanın en altına yazınız. Metot adlarını ve parametrelerini değiştirmeyiniz.

> **📄 main.rb**
>
> ```ruby
> # Karakter büyük harf (A-Z) ise true, değilse false döndürmelidir.
> # Örnek: upper?('K') → true, upper?('k') → false, upper?('Ş') → false
> def upper?(char)
> end
>
> # Karakter küçük harf (a-z) ise true, değilse false döndürmelidir.
> # Örnek: lower?('k') → true, lower?('7') → false, lower?('ç') → false
> def lower?(char)
> end
>
> # Karakter rakam (0-9) ise true, değilse false döndürmelidir.
> # Örnek: digit?('7') → true, digit?('a') → false
> def digit?(char)
> end
>
> # Parolanın sağlamadığı kuralları, tablodaki sırayla bir dizi olarak döndürmelidir.
> # Bütün kurallar sağlanıyorsa boş dizi döndürmelidir.
> # Örnek: problems('merhaba')  → ['kısa', 'büyük harf yok', 'rakam yok']
> #        problems('Ankara06') → []
> def problems(password)
> end
>
> # Parola dört kuralı da sağlıyorsa true, değilse false döndürmelidir.
> # Örnek: strong?('Ankara06') → true, strong?('merhaba') → false
> def strong?(password)
> end
>
> # Ana program:
> # 1. Parolaları gets.split ile bir diziye okuyunuz.
> # 2. Her parola için GÜÇLÜ ya da ZAYIF (eksikler) satırını yazdırınız.
> # 3. Güçlü parolaları seçip özet satırını yazdırınız.
> # 4. En uzun güçlü parolayı (yoksa -) yazdırınız.
> ```

Bir metodu bitirdiğinizde onu tek başına deneyebilirsiniz. Dosyanın sonuna geçici olarak `p upper?('K')` gibi bir satır yazıp programı çalıştırınız, çıkan değeri yorumdaki örnekle karşılaştırınız. Deneme satırlarını sonra siliniz.

---

## Örnekler

> **⌨️ Terminal**
>
> ```bash
> echo "Ankara06" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> Ankara06: GÜÇLÜ
> 1 paroladan 1 tanesi güçlü
> En uzun güçlü parola: Ankara06
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "merhaba Samsun2026x 12345678 KISA1a" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> merhaba: ZAYIF (kısa, büyük harf yok, rakam yok)
> Samsun2026x: GÜÇLÜ
> 12345678: ZAYIF (büyük harf yok, küçük harf yok)
> KISA1a: ZAYIF (kısa)
> 4 paroladan 1 tanesi güçlü
> En uzun güçlü parola: Samsun2026x
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "Programlama1 RubyDili2026 sifre Şifre2026" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> Programlama1: GÜÇLÜ
> RubyDili2026: GÜÇLÜ
> sifre: ZAYIF (kısa, büyük harf yok, rakam yok)
> Şifre2026: ZAYIF (büyük harf yok)
> 4 paroladan 2 tanesi güçlü
> En uzun güçlü parola: Programlama1
> ```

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
> En uzun güçlü parola: -
> ```

---

## Programınızı kontrol ediniz

- `12345678` sekiz karakterdir, `kısa` yazılmamalıdır. Yalnızca `büyük harf yok, küçük harf yok` yazılmalıdır.
- `Şifre2026` parolasında `Ş` büyük harf sayılmamaktadır, sonuç `ZAYIF (büyük harf yok)` olmalıdır.
- `Programlama1` ile `RubyDili2026` aynı uzunluktadır (12). En uzun güçlü parola olarak önce girilen `Programlama1` yazılmalıdır.
- Hiç güçlü parola yoksa program hata vermemeli, `En uzun güçlü parola: -` yazmalıdır.
