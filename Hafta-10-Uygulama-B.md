# Ruby Uygulama Sınavı: Hafta 10 (B oturumu)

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
> echo "10000000146" | ruby main.rb    # girdi programa doğrudan verilmektedir
> ```

---

## Soru: T.C. Kimlik No doğrulayıcı

Bir kurumun kayıt sistemi, formlara yanlış yazılan kimlik numaralarını kayıttan önce yakalamak istemektedir. T.C. Kimlik numaralarının son iki hanesi, ilk hanelerden hesaplanan **kontrol haneleridir**. Bu sayede yanlış yazılan bir numara çoğu zaman fark edilebilmektedir.

Kullanıcıdan tek satırda, aralarında boşluk olan bir ya da daha fazla **numara** okuyunuz. Her numarayı aşağıdaki kurallara göre denetleyiniz.

**Kurallar**

Numaranın hanelerine soldan sağa `d1`, `d2`, ..., `d11` diyelim.

1. **Biçim:** Numara **11** karakterdir, bütün karakterler rakamdır ve **ilk hane 0 değildir**.
2. **10. hane:** Tek sıradaki hanelerin (`d1, d3, d5, d7, d9`) toplamı 7 ile çarpılmakta, çift sıradaki hanelerin (`d2, d4, d6, d8`) toplamı bundan çıkarılmaktadır. Sonucun 10'a bölümünden kalan `d10` olmalıdır.
3. **11. hane:** İlk 10 hanenin toplamının 10'a bölümünden kalan `d11` olmalıdır.

`10000000146` için:

| Sıra | d1 | d2 | d3 | d4 | d5 | d6 | d7 | d8 | d9 | d10 | d11 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Hane | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 4 | 6 |
| Grup | tek | çift | tek | çift | tek | çift | tek | çift | tek | | |

- Tek sıradakilerin toplamı 1 + 0 + 0 + 0 + 1 = 2, çift sıradakilerin toplamı 0'dır. (2 × 7 − 0) = 14, 14'ün 10'a bölümünden kalan **4**'tür. `d10` 4 olduğu için 10. hane doğrudur.
- İlk 10 hanenin toplamı 1 + 1 + 4 = 6, 6'nın 10'a bölümünden kalan **6**'dır. `d11` 6 olduğu için 11. hane de doğrudur.

**Çıktı biçimi**

- Biçim kuralı sağlanmıyorsa: `<numara>: BİÇİM HATALI`
- 10. hane tutmuyorsa: `<numara>: HATALI (10. hane)`
- 10. hane tutuyor, 11. hane tutmuyorsa: `<numara>: HATALI (11. hane)`
- Hepsi tutuyorsa: `<numara>: GEÇERLİ`
- En sonda bir özet satırı: `<numara sayısı> numaradan <geçerli numara sayısı> tanesi geçerli`

**Kurallar**

- Numaraları `gets.split` ile okuyunuz.
- Dizilerde dolaşmak için derste gösterilen metotları (`each`, `each_with_index`, `select`, `map`, ...) kullanınız. Dizi dolaşmak için `while` kullanmayınız.
- Ekrana yalnızca istenen satırları yazdırınız. "Numaraları giriniz" gibi bir mesaj yazdırmayınız.
- Sayfadaki numaralar algoritmaya uyacak biçimde uydurulmuştur. Programınızı denerken **kendinizin ya da başkasının gerçek kimlik numarasını kullanmayınız**.

---

## Başlangıç kodu

Aşağıdaki kodu `main.rb` dosyanıza kopyalayarak başlayınız. Her metodun üstündeki yorum, metodun ne yapması gerektiğini ve örnek değerleri göstermektedir. Metotların içini doldurunuz, ana programı da dosyanın en altına yazınız. Metot adlarını ve parametrelerini değiştirmeyiniz.

> **📄 main.rb**
>
> ```ruby
> # Numara biçim kuralını sağlıyorsa true, değilse false döndürmelidir:
> # 11 karakter, bütün karakterler rakam ve ilk karakter '0' değil.
> # Örnek: digits?('10000000146') → true, digits?('01234567840') → false,
> #        digits?('1234567895A') → false
> def digits?(id)
> end
>
> # Hane dizisinin ilk 9 elemanından 10. haneyi hesaplayıp döndürmelidir:
> # (tek sıradakilerin toplamı * 7 - çift sıradakilerin toplamı) % 10
> # Örnek: tenth_digit([1, 0, 0, 0, 0, 0, 0, 0, 1, 4, 6]) → 4
> def tenth_digit(digits)
> end
>
> # Hane dizisinin ilk 10 elemanından 11. haneyi hesaplayıp döndürmelidir:
> # (ilk 10 hanenin toplamı) % 10
> # Örnek: eleventh_digit([1, 0, 0, 0, 0, 0, 0, 0, 1, 4, 6]) → 6
> def eleventh_digit(digits)
> end
>
> # Numaranın durumunu dizgi olarak döndürmelidir:
> # 'BİÇİM HATALI', 'HATALI (10. hane)', 'HATALI (11. hane)' ya da 'GEÇERLİ'
> # Önce biçim, sonra 10. hane, en son 11. hane denetlenmelidir.
> # Örnek: status('10000000146') → 'GEÇERLİ'
> #        status('10000000147') → 'HATALI (11. hane)'
> def status(id)
> end
>
> # Ana program:
> # 1. Numaraları gets.split ile bir diziye okuyunuz.
> # 2. Her numara için "<numara>: <durum>" satırını yazdırınız.
> # 3. Geçerli numaraları sayıp özet satırını yazdırınız.
> ```

Bir metodu bitirdiğinizde onu tek başına deneyebilirsiniz. Dosyanın sonuna geçici olarak `p tenth_digit([1, 0, 0, 0, 0, 0, 0, 0, 1, 4, 6])` gibi bir satır yazıp programı çalıştırınız, çıkan değeri yorumdaki örnekle karşılaştırınız. Deneme satırlarını sonra siliniz.

---

## Örnekler

> **⌨️ Terminal**
>
> ```bash
> echo "10000000146" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> 10000000146: GEÇERLİ
> 1 numaradan 1 tanesi geçerli
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "12345678950 10000000147 10000000136" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> 12345678950: GEÇERLİ
> 10000000147: HATALI (11. hane)
> 10000000136: HATALI (10. hane)
> 3 numaradan 1 tanesi geçerli
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "19090909018 01234567840 1234567895A 1234567890" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> 19090909018: GEÇERLİ
> 01234567840: BİÇİM HATALI
> 1234567895A: BİÇİM HATALI
> 1234567890: BİÇİM HATALI
> 4 numaradan 1 tanesi geçerli
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "11111111110 22222222220" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> 11111111110: GEÇERLİ
> 22222222220: GEÇERLİ
> 2 numaradan 2 tanesi geçerli
> ```

---

## Programınızı kontrol ediniz

- `19090909018` numarasında (1 × 7 − 36) sonucu negatiftir. Ruby'de `-29 % 10` sonucu `1` olduğu için numara **geçerli** çıkmalıdır.
- `01234567840` kontrol hanelerine uymaktadır, ama ilk hanesi 0 olduğu için `BİÇİM HATALI` yazılmalıdır.
- Numarada harf varsa (`1234567895A`) program hata vermemeli, `BİÇİM HATALI` yazmalıdır.
- 10. hane yanlışsa 11. haneye bakılmamalı, yalnızca `HATALI (10. hane)` yazılmalıdır.
