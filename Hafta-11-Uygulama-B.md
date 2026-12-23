# Ruby Uygulama Sınavı: Hafta 11 (B oturumu)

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
> echo "08:30-11:10" | ruby main.rb   # girdi programa dogrudan verilmektedir
> ```

---

## Soru: Otopark ücreti

Bir otoparka gelen araçların giriş ve çıkış saatleri tek satırda, `giris-cikis` biçiminde (`08:30-11:10`) ve aralarında boşlukla verilmektedir. Saatler 24 saat biçimindedir ve çıkış her zaman aynı gün içindedir. Her aracın ücretini ve en sonda toplam ücreti yazdırınız.

- **60 dakikaya kadar** (60 dahil) ücret **20 TL**'dir.
- **60 dakikayı aşan** araçlar için 20 TL'ye ek olarak **başlamış her ek saat için 10 TL** eklenmektedir: 61 dakika 30 TL, 120 dakika 30 TL, 121 dakika 40 TL.

**Çıktı biçimi**

- Her araç için: `<giris-cikis>: <ücret> TL`. Araç 60 dakikayı aştıysa satırın sonuna ` ek ucret` eklenmektedir.
- En sonda: `Toplam: <ücretlerin toplamı> TL`

**Kurallar**

- Araçları `gets.split` ile okuyunuz.
- Başlamış ek saat sayısı `(dakika - 1) / 60` ile bulunabilmektedir: 61 → 1, 120 → 1, 121 → 2.
- Dizilerde dolaşmak için derste gösterilen metotları (`each`, `select`, `map`, `max_by`, ...) kullanınız. Dizi dolaşmak için `while` kullanmayınız.
- Ekrana yalnızca istenen satırları yazdırınız. "Giriniz" gibi bir mesaj yazdırmayınız.
- **Başlangıç kodundaki metotları kullanınız.** Hesaplamalar metotlarda yapılmalı, ana program yalnızca metotları çağırıp sonuçları yazdırmalıdır. Puanlama her metot için ayrı yapılmaktadır.

---

## Başlangıç kodu

Aşağıdaki kodu `main.rb` dosyanıza kopyalayarak başlayınız. Her metodun üstündeki yorum, metodun ne yapması gerektiğini ve örnek değerleri göstermektedir. Metotların içini doldurunuz, ana programı da dosyanın en altına yazınız. Metot adlarını ve parametrelerini değiştirmeyiniz.

> **📄 main.rb**
>
> ```ruby
> # Bir `giris-cikis` ogesinden giris saatini dizgi olarak dondurmelidir.
> # Ornek: start_of('08:30-11:10') -> '08:30'
> def start_of(visit)
> end
>
> # Ogeden cikis saatini dizgi olarak dondurmelidir.
> # Ornek: end_of('08:30-11:10') -> '11:10'
> def end_of(visit)
> end
>
> # `saat:dakika` bicimindeki saati gunun basindan itibaren dakikaya cevirmelidir.
> # Ornek: to_minutes('08:30') -> 510
> #        to_minutes('11:10') -> 670
> def to_minutes(time)
> end
>
> # Ogedeki aracin kaldigi sureyi dakika olarak dondurmelidir.
> # Bu metot start_of, end_of ve to_minutes metotlarini kullanmalidir.
> # Ornek: parked('08:30-11:10') -> 160
> def parked(visit)
> end
>
> # Sure 60 dakikadan fazlaysa true, degilse false dondurmelidir.
> # Ornek: long?(61) -> true
> #        long?(60) -> false
> def long?(minutes)
> end
>
> # Ucreti dondurmelidir: sure uzunsa 20 TL + baslamis her ek saat icin 10 TL,
> # degilse 20 TL. Bu metot long? metodunu kullanmalidir.
> # Ornek: fee(45) -> 20
> #        fee(60) -> 20
> #        fee(61) -> 30
> #        fee(120) -> 30
> #        fee(121) -> 40
> def fee(minutes)
> end
>
> # Ana program:
> # 1. Araclari gets.split ile bir diziye okuyunuz.
> # 2. Her arac icin "giris-cikis: ucret TL" satirini yazdiriniz; uzunsa sonuna " ek ucret" ekleyiniz.
> # 3. Ucretlerin toplamini yazdiriniz.
> ```

Ruby, metotları ancak çağrıldıklarında çalıştırmaktadır. Bir metodu bitirdiğinizde onu tek başına deneyebilirsiniz: dosyanın sonuna geçici olarak `p start_of('08:30-11:10')` gibi bir satır yazıp programı çalıştırınız, çıkan değeri yorumdaki örnekle karşılaştırınız. Deneme satırlarını sonra siliniz.

---

## Örnekler

> **⌨️ Terminal**
>
> ```bash
> echo "08:30-11:10" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> 08:30-11:10: 40 TL ek ucret
> Toplam: 40 TL
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "08:30-11:10 09:00-09:45 13:00-14:00 14:10-15:11" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> 08:30-11:10: 40 TL ek ucret
> 09:00-09:45: 20 TL
> 13:00-14:00: 20 TL
> 14:10-15:11: 30 TL ek ucret
> Toplam: 110 TL
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "10:00-11:00 10:00-11:01 10:00-12:00 10:00-12:01" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> 10:00-11:00: 20 TL
> 10:00-11:01: 30 TL ek ucret
> 10:00-12:00: 30 TL ek ucret
> 10:00-12:01: 40 TL ek ucret
> Toplam: 120 TL
> ```

---

## Programınızı kontrol ediniz

- Tam 60 dakika kalan araç (`10:00-11:00`) 20 TL öder ve `ek ucret` yazılmaz.
- 61 dakika kalan araç (`10:00-11:01`) 30 TL öder.
- 120 dakika hâlâ 30 TL, 121 dakika 40 TL'dir.
- Toplam, araçların ücretlerinin toplamıdır: `40 + 20 + 20 + 30 = 110`.
