# Ruby Uygulama Sınavı: Hafta 11 (A oturumu)

**Süre:** 1 saat · **Puan:** 100

Programınızı `main.rb` dosyasına yazınız ve terminalden çalıştırınız. Programınızı yalnızca verilen örneklerle değil, kendi seçtiğiniz değerlerle de deneyiniz.

**Bu sayfadaki kutular**

Sayfadaki her kutunun üstünde, o kutunun nereye yazılacağını gösteren bir başlık bulunmaktadır:

| Kutu başlığı | Ne yapılmalı |
| --- | --- |
| ⌨️ **Terminal** | Komutu terminale yazınız ve Enter'a basınız. |
| 📄 **main.rb** | Kodu VS Code'da `main.rb` dosyasına yazınız ve **Ctrl + S** ile kaydediniz. Bu kod terminale yazılmaz. |
| 🖥️ **Çıktı** | Programın ekrana yazdığı sonuçtur. Kendi programınızın çıktısıyla karşılaştırınız. |

Kutulardaki kodda, yorumlarda ve çıktılarda Türkçe karakter kullanılmamıştır. Kendi programınızda da kullanmayınız.

**Ruby kodunu yanlışlıkla terminale yapıştırırsanız** terminal Ruby'yi tanımadığı için `command not found` gibi mesajlar vermektedir. Satır başında `>` işareti çıkıp terminal beklerse **Ctrl + C** ile çıkınız. Kodu dosyaya yazıp kaydediniz, sonra terminalde `ruby main.rb` komutunu çalıştırınız.

---

## Programı oluşturma ve çalıştırma

> **⌨️ Terminal**
>
> ```bash
> cd /mnt/c/Users/vagrant/Desktop   # okul bilgisayarinda masaustune gitmektedir
> mkdir Hafta11                     # Hafta11 adinda bir klasor olusturmaktadir
> cd Hafta11                        # Hafta11 klasorune girmektedir
> touch main.rb                     # bos bir main.rb dosyasi olusturmaktadir
> code main.rb                      # main.rb dosyasini VS Code editorunde acmaktadir
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "elma:3:12" | ruby main.rb   # girdi programa dogrudan verilmektedir
> ```

---

## Soru: Market fişi

Bir marketin kasası, alınan ürünleri tek satırda, `ad:adet:birim fiyat` biçiminde ve aralarında boşlukla vermektedir. Her kalemin ödenecek tutarını ve en sonda fişin toplamını yazdırınız.

- Bir kalemin tutarı = adet × birim fiyat. Bütün fiyatlar tam sayıdır (TL).
- Tutarı **100 TL ya da üstü** olan kaleme **10 TL indirim** yapılmaktadır.

**Çıktı biçimi**

- Her kalem için: `<ad>: <ödenecek tutar> TL`. Kalem indirimliyse satırın sonuna ` indirim` eklenmektedir.
- En sonda: `Toplam: <ödenecek tutarların toplamı> TL`

**Kurallar**

- Kalemleri `gets.split` ile okuyunuz.
- Dizilerde dolaşmak için derste gösterilen metotları (`each`, `select`, `map`, `max_by`, ...) kullanınız. Dizi dolaşmak için `while` kullanmayınız.
- Ekrana yalnızca istenen satırları yazdırınız. "Giriniz" gibi bir mesaj yazdırmayınız.
- **Başlangıç kodundaki metotları kullanınız.** Hesaplamalar metotlarda yapılmalı, ana program yalnızca metotları çağırıp sonuçları yazdırmalıdır. Puanlama her metot için ayrı yapılmaktadır.

---

## Başlangıç kodu

Aşağıdaki kodu `main.rb` dosyanıza kopyalayarak başlayınız. Her metodun üstündeki yorum, metodun ne yapması gerektiğini ve örnek değerleri göstermektedir. Metotların içini doldurunuz, ana programı da dosyanın en altına yazınız. Metot adlarını ve parametrelerini değiştirmeyiniz.

> **📄 main.rb**
>
> ```ruby
> # Bir `ad:adet:fiyat` ogesinden urun adini dondurmelidir.
> # Ornek: name_of('elma:3:12') -> 'elma'
> def name_of(item)
> end
>
> # Ogeden adedi sayi olarak dondurmelidir.
> # Ornek: quantity_of('elma:3:12') -> 3
> def quantity_of(item)
> end
>
> # Ogeden birim fiyati sayi olarak dondurmelidir.
> # Ornek: price_of('elma:3:12') -> 12
> def price_of(item)
> end
>
> # Ogedeki kalemin indirimsiz tutarini (adet x birim fiyat) dondurmelidir.
> # Bu metot quantity_of ve price_of metotlarini kullanmalidir.
> # Ornek: total_of('elma:3:12') -> 36
> #        total_of('kahve:2:75') -> 150
> def total_of(item)
> end
>
> # Tutar 100 ya da ustuyse true, degilse false dondurmelidir.
> # Ornek: discount?(100) -> true
> #        discount?(99) -> false
> def discount?(total)
> end
>
> # Odenecek tutari dondurmelidir: indirim varsa 10 eksigi, yoksa tutarin kendisi.
> # Bu metot discount? metodunu kullanmalidir.
> # Ornek: payable(150) -> 140
> #        payable(36) -> 36
> def payable(total)
> end
>
> # Ana program:
> # 1. Kalemleri gets.split ile bir diziye okuyunuz.
> # 2. Her kalem icin "ad: odenecek tutar TL" satirini yazdiriniz; indirimliyse sonuna " indirim" ekleyiniz.
> # 3. Odenecek tutarlarin toplamini yazdiriniz.
> ```

Ruby, metotları ancak çağrıldıklarında çalıştırmaktadır. Bir metodu bitirdiğinizde onu tek başına deneyebilirsiniz: dosyanın sonuna geçici olarak `p name_of('elma:3:12')` gibi bir satır yazıp programı çalıştırınız, çıkan değeri yorumdaki örnekle karşılaştırınız. Deneme satırlarını sonra siliniz.

---

## Örnekler

> **⌨️ Terminal**
>
> ```bash
> echo "elma:3:12" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> elma: 36 TL
> Toplam: 36 TL
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "elma:3:12 kahve:2:75 su:10:5 peynir:1:110" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> elma: 36 TL
> kahve: 140 TL indirim
> su: 50 TL
> peynir: 100 TL indirim
> Toplam: 326 TL
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "kalem:4:25 kitap:1:99" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> kalem: 90 TL indirim
> kitap: 99 TL
> Toplam: 189 TL
> ```

---

## Programınızı kontrol ediniz

- Tutarı tam 100 TL olan `kalem:4:25` indirimlidir.
- Tutarı 99 TL olan `kitap:1:99` indirimsizdir, sonunda `indirim` yazmamalıdır.
- Satırda indirimsiz tutar değil, **ödenecek** tutar yazılmalıdır: `kahve` için 150 değil 140.
- Toplam ödenecek tutarlarla hesaplanmalıdır: `36 + 140 + 50 + 100 = 326`.
