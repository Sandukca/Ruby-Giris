# Ruby Uygulama Sınavı: Hafta 12 (B oturumu)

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
> echo "ali:K1:10" | ruby main.rb   # girdi programa dogrudan verilmektedir
> ```

---

## Soru: Kütüphane ödünç takibi

Bir kütüphanenin iade masası, geri getirilen kitapları tek satırda, `uye:kitap_kodu:gun` biçiminde ve aralarında boşlukla vermektedir. `gun`, kitabın üyede kaldığı gün sayısıdır. Kitap adları programın başındaki `BOOKS` sözlüğünde, ödünç süresi `LIMIT` sabitinde (14 gün) tutulmaktadır. Her iadenin durumunu ve cezasını, en sonda da üye başına toplam cezayı yazdırınız.

- **Geciken gün** = gün − LIMIT; kitap zamanında getirildiyse 0'dır.
- Ceza **kademelidir**: gecikmenin **ilk 7 günü** için günde **5 TL**, **8. günden itibaren** her gün için günde **10 TL** alınmaktadır. Örneğin 10 gün geciken kitabın cezası 7 × 5 + 3 × 10 = 65 TL'dir.
- Geciken gün **0** ise `zamaninda`, **1–7** ise `gecikmis`, **7'den fazla** ise `cok gecikmis` yazılmaktadır.
- Kodu sözlükte olmayan kitap için ad yerine `bilinmeyen kitap` yazılmaktadır; ceza yine hesaplanmaktadır.

**Çıktı biçimi**

- Her iade için: `<üye> - <kitap adı>: <gün> gun, <durum>, <ceza> TL`
- `Ceza: <üye> <toplam ceza> TL, ...` (üyeler ilk göründükleri sırayla)

**Kurallar**

- İadeleri `gets.split` ile okuyunuz.
- Kitap adlarını `BOOKS` sözlüğünden, süreyi `LIMIT` sabitinden alınız; `14` sayısını metotların içine yazmayınız.
- Dizilerde ve sözlüklerde dolaşmak için derste gösterilen metotları (`each`, `each_value`, `select`, `map`, ...) kullanınız. `while` kullanmayınız.
- Ekrana yalnızca istenen satırları yazdırınız. "Giriniz" gibi bir mesaj yazdırmayınız.
- **Başlangıç kodundaki metotları kullanınız.** Hesaplamalar metotlarda yapılmalı, ana program yalnızca metotları çağırıp sonuçları yazdırmalıdır. Puanlama her metot için ayrı yapılmaktadır.

---

## Başlangıç kodu

Aşağıdaki kodu `main.rb` dosyanıza kopyalayarak başlayınız. Her metodun üstündeki yorum, metodun ne yapması gerektiğini ve örnek değerleri göstermektedir. Metotların içini doldurunuz, ana programı da dosyanın en altına yazınız. Metot adlarını ve parametrelerini değiştirmeyiniz.

> **📄 main.rb**
>
> ```ruby
> BOOKS = {
>   'K1' => 'Sefiller', 'K2' => 'Calikusu', 'K3' => 'Simyaci', 'K4' => 'Dune',
>   'K5' => 'Sinekli Bakkal', 'K6' => 'Kiralik Konak', 'K7' => 'Araba Sevdasi',
>   'K8' => 'Mai ve Siyah', 'K9' => 'Eylul', 'K10' => 'Yaban', 'K11' => 'Ince Memed',
>   'K12' => 'Huzur', 'K13' => 'Tutunamayanlar', 'K14' => 'Kuyucakli Yusuf',
>   'K15' => 'Aylak Adam', 'K16' => 'Saatleri Ayarlama Enstitusu', 'K17' => 'Yaprak Dokumu',
>   'K18' => 'Felatun Bey ile Rakim Efendi', 'K19' => 'Ask-i Memnu', 'K20' => 'Serguzest'
> }
> LIMIT = 14
>
> # Bir `uye:kod:gun` ogesinden uye adini dondurmelidir.
> # Ornek: member_of('ali:K1:10') -> 'ali'
> def member_of(entry)
> end
>
> # Ogedeki kitap kodunun adini, sozlukte yoksa 'bilinmeyen kitap' dondurmelidir.
> # Ornek: title_of('ali:K1:10') -> 'Sefiller'
> #        title_of('ayse:K25:5') -> 'bilinmeyen kitap'
> def title_of(entry)
> end
>
> # Ogeden gun sayisini sayi olarak dondurmelidir.
> # Ornek: days_of('ali:K1:10') -> 10
> def days_of(entry)
> end
>
> # Geciken gun sayisini dondurmelidir; gecikme yoksa 0.
> # LIMIT sabitini kullanmalidir.
> # Ornek: late_days(10) -> 0
> #        late_days(18) -> 4
> def late_days(days)
> end
>
> # Kademeli gecikme cezasini dondurmelidir.
> # Bu metot late_days metodunu kullanmalidir.
> # Ornek: fine(14) -> 0
> #        fine(21) -> 35
> #        fine(22) -> 45
> #        fine(24) -> 65
> def fine(days)
> end
>
> # Geciken gun sayisina gore 'zamaninda', 'gecikmis' ya da 'cok gecikmis' dondurmelidir.
> # case/when ile yaziniz.
> # Ornek: status(14) -> 'zamaninda'
> #        status(21) -> 'gecikmis'
> #        status(22) -> 'cok gecikmis'
> def status(days)
> end
>
> # Uye => toplam ceza sozlugu dondurmelidir.
> # Cezasi 0 olan uye de sozlukte yer almalidir.
> # Ornek: fines_by_member(['ali:K1:20', 'veli:K2:3', 'ali:K3:16']) -> { 'ali' => 40, 'veli' => 0 }
> def fines_by_member(entries)
> end
>
> # Ana program:
> # 1. Iadeleri gets.split ile bir diziye okuyunuz.
> # 2. Her iade icin uye, kitap, gun, durum ve ceza satirini yazdiriniz.
> # 3. fines_by_member ile 'Ceza' satirini yazdiriniz.
> ```

Ruby, metotları ancak çağrıldıklarında çalıştırmaktadır. Bir metodu bitirdiğinizde onu tek başına deneyebilirsiniz: dosyanın sonuna geçici olarak `p member_of('ali:K1:10')` gibi bir satır yazıp programı çalıştırınız, çıkan değeri yorumdaki örnekle karşılaştırınız. Deneme satırlarını sonra siliniz.

---

## Bonus: `min`, `max` ve `round`

Bu soruda bir değerin alt ya da üst sınırla kırpılması önemlidir. Aşağıdaki tabloda her ifadenin Ruby'deki sonucu verilmiştir. İfadeleri kendiniz denemek için bir `deneme.rb` dosyasına `p [-4, 0].max` gibi yazıp `ruby deneme.rb` ile çalıştırabilirsiniz.

| Girdi (Ruby ifadesi) | Çıktı | Açıklama |
| --- | --- | --- |
| `[12, 5, 8].min` | `5` | dizideki en küçük değer |
| `[12, 5, 8].max` | `12` | dizideki en büyük değer |
| `[-4, 0].max` | `0` | "en az 0 olsun": negatifse 0 |
| `[9, 0].max` | `9` | negatif değilse kendisi |
| `[3, 10].min` | `3` | "en fazla 10 olsun": 10'dan küçükse kendisi |
| `[15, 10].min` | `10` | 10'dan büyükse 10 |
| `[13 - 10, 0].max` | `3` | 13'ün 10'u aşan kısmı |
| `[6 - 10, 0].max` | `0` | 6, 10'u aşmıyor: 0 |
| `12.75.round` | `13` | en yakın tam sayıya yuvarlar |
| `12.75.round(1)` | `12.8` | virgülden sonra 1 basamak bırakır |

---

## Örnekler

> **⌨️ Terminal**
>
> ```bash
> echo "ali:K1:10" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> ali - Sefiller: 10 gun, zamaninda, 0 TL
> Ceza: ali 0 TL
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "ali:K1:10 veli:K2:18 ali:K3:30 ayse:K25:5" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> ali - Sefiller: 10 gun, zamaninda, 0 TL
> veli - Calikusu: 18 gun, gecikmis, 20 TL
> ali - Simyaci: 30 gun, cok gecikmis, 125 TL
> ayse - bilinmeyen kitap: 5 gun, zamaninda, 0 TL
> Ceza: ali 125 TL, veli 20 TL, ayse 0 TL
> ```

> **⌨️ Terminal**
>
> ```bash
> echo "can:K4:14 can:K2:21 ece:K1:22 ece:K3:15" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> can - Dune: 14 gun, zamaninda, 0 TL
> can - Calikusu: 21 gun, gecikmis, 35 TL
> ece - Sefiller: 22 gun, cok gecikmis, 45 TL
> ece - Simyaci: 15 gun, gecikmis, 5 TL
> Ceza: can 35 TL, ece 50 TL
> ```

---

## Programınızı kontrol ediniz

- 14 gün kalan kitap zamanında sayılmalıdır: `can - Dune: 14 gun, zamaninda, 0 TL`.
- Kademeli ceza: 7 gün gecikme 35 TL, 8 gün gecikme 7 × 5 + 1 × 10 = 45 TL'dir.
- 16 gün geciken kitabın cezası 7 × 5 + 9 × 10 = 125 TL'dir.
- Sözlükte olmayan `K25` kodu için `bilinmeyen kitap` yazılmalıdır.
- Cezası 0 olan üye de son satırda yer almalıdır: `ayse 0 TL`.
