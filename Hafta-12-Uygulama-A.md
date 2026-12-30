# Ruby Uygulama Sınavı: Hafta 12 (A oturumu)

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
> mkdir Hafta12                     # Hafta12 adinda bir klasor olusturmaktadir
> cd Hafta12                        # Hafta12 klasorune girmektedir
> touch main.rb                     # bos bir main.rb dosyasi olusturmaktadir
> code main.rb                      # main.rb dosyasini VS Code editorunde acmaktadir
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "ali:60 veli:40" | ruby main.rb   # girdi programa dogrudan verilmektedir
> ```

---

## Soru: Sınav sonuçları (kayan not / çan)

Bir sınavın sonuçları tek satırda, `ad:puan` biçiminde ve aralarında boşlukla verilmektedir. Her ad bir kez geçmektedir. Program sonuçları önce **ad → puan sözlüğüne** çevirmekte, bütün hesapları bu sözlük üzerinden yapmaktadır. Harf notları sabit sınırlarla değil, **sınıfın ortalamasına göre** belirlenmektedir. Ortalamayı, geçme notunu, her öğrencinin harf notunu ve harf dağılımını yazdırınız.

- **Ortalama** yalnızca **25 ile 85 arasındaki** puanlarla (25 ve 85 dahil) hesaplanmaktadır; çok yüksek ve çok düşük puanlar ortalamayı bozmasın diye dışarıda bırakılmaktadır. Ortalama virgülden sonra 1 basamağa yuvarlanmaktadır. Girdide bu aralıkta en az bir puan bulunmaktadır.
- **Geçme notu** = ortalama − 10, en yakın tam sayıya yuvarlanmış.
- Harf notları ortalamaya (`o`) göre verilmektedir. Bütün öğrenciler, ortalamaya katılmayanlar da, notlandırılmaktadır:

| Harf | Puan aralığı |
| --- | --- |
| `AA` | o + 15 ve üstü |
| `BB` | o + 5 ve üstü, o + 15'ten az |
| `CC` | o − 5 ve üstü, o + 5'ten az |
| `DD` | geçme notu ve üstü, o − 5'ten az |
| `FF` | geçme notundan az |

- Puanı geçme notu ya da üstü olan öğrenci geçmektedir.

**Çıktı biçimi**

- `Ortalama (25-85): <ortalama>`
- `Gecme notu: <geçme notu>`
- Her öğrenci için (girdi sırasıyla): `<ad>: <puan> <harf> gecti` ya da `<ad>: <puan> <harf> kaldi`
- `Harf dagilimi: <harf> <sayı>, ...` (harfler ilk göründükleri sırayla)

**Kurallar**

- Sonuçları `gets.split` ile okuyup `scores_of` ile sözlüğe çeviriniz; sonraki metotlara diziyi değil **sözlüğü** veriniz.
- Ortalamayı ana programda **bir kez** hesaplayınız ve gereken metotlara **parametre olarak** veriniz.
- Dizilerde ve sözlüklerde dolaşmak için derste gösterilen metotları (`each`, `each_value`, `select`, `map`, ...) kullanınız. `while` kullanmayınız.
- Ekrana yalnızca istenen satırları yazdırınız. "Giriniz" gibi bir mesaj yazdırmayınız.
- **Başlangıç kodundaki metotları kullanınız.** Hesaplamalar metotlarda yapılmalı, ana program yalnızca metotları çağırıp sonuçları yazdırmalıdır. Puanlama her metot için ayrı yapılmaktadır.

---

## Başlangıç kodu

Aşağıdaki kodu `main.rb` dosyanıza kopyalayarak başlayınız. Her metodun üstündeki yorum, metodun ne yapması gerektiğini ve örnek değerleri göstermektedir. Metotların içini doldurunuz, ana programı da dosyanın en altına yazınız. Metot adlarını ve parametrelerini değiştirmeyiniz.

> **📄 main.rb**
>
> ```ruby
> # `ad:puan` ogelerinden ad => puan sozlugu dondurmelidir. Puanlar sayi olmalidir.
> # Ornek: scores_of(['ali:85', 'veli:42']) -> { 'ali' => 85, 'veli' => 42 }
> def scores_of(entries)
> end
>
> # Sozlukteki puanlardan yalnizca 25..85 araligindakilerin ortalamasini
> # 1 basamaga yuvarlayarak dondurmelidir.
> # Ornek: trimmed_average({ 'ali' => 85, 'veli' => 42, 'ece' => 100, 'can' => 12 }) -> 63.5
> def trimmed_average(scores)
> end
>
> # Ortalamanin 10 eksigini tam sayiya yuvarlayarak dondurmelidir.
> # Ornek: pass_mark(65.0) -> 55
> #        pass_mark(58.8) -> 49
> def pass_mark(avg)
> end
>
> # Puan ve ortalamaya gore harf notunu dondurmelidir.
> # case/when ile, sinirlari avg ve pass_mark ile hesaplayarak yaziniz.
> # Ornek: letter(80, 65.0) -> 'AA'
> #        letter(70, 65.0) -> 'BB'
> #        letter(60, 65.0) -> 'CC'
> #        letter(55, 65.0) -> 'DD'
> #        letter(54, 65.0) -> 'FF'
> def letter(score, avg)
> end
>
> # Harf => ogrenci sayisi sozlugu dondurmelidir.
> # Bu metot letter metodunu kullanmalidir.
> # Ornek: letter_counts({ 'ali' => 85, 'veli' => 42, 'can' => 80 }, 65.0) -> { 'AA' => 2, 'FF' => 1 }
> def letter_counts(scores, avg)
> end
>
> # Ana program:
> # 1. Sonuclari gets.split ile okuyup scores_of ile sozluge ceviriniz.
> # 2. trimmed_average ile ortalamayi bir kez hesaplayip bir degiskene atayiniz.
> # 3. Ortalamayi ve gecme notunu yazdiriniz.
> # 4. Sozlukte dolasarak her ogrenci icin puan, harf ve gecti/kaldi satirini yazdiriniz.
> # 5. letter_counts ile 'Harf dagilimi' satirini yazdiriniz.
> ```

Ruby, metotları ancak çağrıldıklarında çalıştırmaktadır. Bir metodu bitirdiğinizde onu tek başına deneyebilirsiniz: dosyanın sonuna geçici olarak `p scores_of(['ali:85', 'veli:42'])` gibi bir satır yazıp programı çalıştırınız, çıkan değeri yorumdaki örnekle karşılaştırınız. Deneme satırlarını sonra siliniz.

---

## Bonus: `min`, `max` ve `round`

Bu soruda ondalıklı bölme ve yuvarlama önemlidir. Aşağıdaki tabloda her ifadenin Ruby'deki sonucu verilmiştir. İfadeleri kendiniz denemek için bir `deneme.rb` dosyasına `p 3.7.round` gibi yazıp `ruby deneme.rb` ile çalıştırabilirsiniz.

| Girdi (Ruby ifadesi) | Çıktı | Açıklama |
| --- | --- | --- |
| `3.7.round` | `4` | en yakın tam sayıya yuvarlar |
| `3.2.round` | `3` | aşağı yuvarlanır |
| `58.5.round` | `59` | yarım yukarı yuvarlanır |
| `63.47.round(1)` | `63.5` | virgülden sonra 1 basamak bırakır |
| `(10 / 3.0).round(1)` | `3.3` | 3.333... sayısı 3.3 olur |
| `7 / 2` | `3` | iki tam sayının bölümü tam sayıdır |
| `(7 / 2).round(1)` | `3` | `round` bunu kurtaramaz |
| `(7 / 2.0).round(1)` | `3.5` | biri ondalıklı olunca bölme ondalıklıdır |
| `(7 / 2.to_f).round(1)` | `3.5` | `to_f` ile ondalıklıya çevirme |
| `[72, 85, 64].max` | `85` | dizideki en büyük değer |
| `[72, 85, 64].min` | `64` | dizideki en küçük değer |
| `[105, 100].min` | `100` | "en fazla 100 olsun" |
| `[-3, 0].max` | `0` | "en az 0 olsun" |

---

## Örnekler

> **⌨️ Terminal**
>
> ```bash
> echo "ali:60 veli:40" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> Ortalama (25-85): 50.0
> Gecme notu: 40
> ali: 60 BB gecti
> veli: 40 DD gecti
> Harf dagilimi: BB 1, DD 1
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "ali:85 veli:42 ayse:67 can:73 ece:100 mert:58 ozan:12" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> Ortalama (25-85): 65.0
> Gecme notu: 55
> ali: 85 AA gecti
> veli: 42 FF kaldi
> ayse: 67 CC gecti
> can: 73 BB gecti
> ece: 100 AA gecti
> mert: 58 DD gecti
> ozan: 12 FF kaldi
> Harf dagilimi: AA 2, FF 2, CC 1, BB 1, DD 1
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "deniz:75 ozan:65 ece:54 can:50 mert:56 ada:86 efe:24" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> Ortalama (25-85): 60.0
> Gecme notu: 50
> deniz: 75 AA gecti
> ozan: 65 BB gecti
> ece: 54 DD gecti
> can: 50 DD gecti
> mert: 56 CC gecti
> ada: 86 AA gecti
> efe: 24 FF kaldi
> Harf dagilimi: AA 2, BB 1, DD 2, CC 1, FF 1
> ```

---

## Programınızı kontrol ediniz

- Üçüncü örnekte ortalama 60.0, geçme notu 50'dir: `ada` (86) ve `efe` (24) ortalamaya katılmamaktadır.
- Sınırlar: 75 → `AA`, 65 → `BB`, 56 → `CC`, 54 ve 50 → `DD` olmalıdır.
- Ortalamaya katılmayan öğrenciler de notlandırılmaktadır: `ada: 86 AA gecti`, `efe: 24 FF kaldi`.
- Ortalama `60.0` biçiminde, virgülden sonra 1 basamakla yazılmalıdır; `60` yazıyorsa bölme tam sayı bölmesi olmuştur.
- Harf dağılımında harfler ilk göründükleri sırayla yazılmalıdır: `AA 2, BB 1, DD 2, CC 1, FF 1`.
