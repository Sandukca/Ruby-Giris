# Uygulama Sınavı Hafta 12, A oturumu: Sınav sonuçları (kayan not / çan) (Çözüm)

Soru metni [Hafta-12-Uygulama-A.md](Hafta-12-Uygulama-A.md) dosyasındadır.

Hafta 12'nin konuları sözlük (Hash), sabitler ve kapsam, `case/when` konularıdır. Çalışma ödevi [Hafta-12-Odev.md](Hafta-12-Odev.md) dosyasındadır.

Soru metninde içi boş metotlardan oluşan bir **başlangıç kodu** verilmişti. Aşağıdaki çözümde metot adları ve parametreleri başlangıç koduyla aynıdır.

## Bu soruda kullanılan konular

- **Girdiden sözlük kurmak:** `split(':')` ile ayırıp `scores[ad] = puan` biçiminde ad → puan sözlüğü oluşturmak; puanı `to_i` ile sayıya çevirmek.
- **Sözlükte dolaşmak:** ortalama için `values`, sayım için `each_value`, satırlar için `each do |name, score|`.
- **Süzerek ortalama:** `select` ile 25..85 aralığı, `to_f` ile ondalıklı bölme, `round(1)`.
- **Kapsam:** ortalamanın ana programda bir kez hesaplanıp `letter` ve `letter_counts` metotlarına parametreyle verilmesi.
- **Hesaplanan sınırlarla `case/when`:** `(avg + 5)...(avg + 15)` gibi aralıklar; `..` ile `...` farkı.
- **Sözlükte sayma:** `counts[l] = 0 unless counts.key?(l)` ve `counts[l] += 1`.

## Çözüm

> **📄 main.rb**
>
> ```ruby
> def scores_of(entries)
>   scores = {}
>   entries.each do |entry|
>     parts = entry.split(':')
>     scores[parts[0]] = parts[1].to_i
>   end
>   scores
> end
>
> def trimmed_average(scores)
>   kept = scores.values.select { |score| (25..85).include?(score) }
>   (kept.sum / kept.size.to_f).round(1)
> end
>
> def pass_mark(avg)
>   (avg - 10).round
> end
>
> def letter(score, avg)
>   case score
>   when (avg + 15)..100 then 'AA'
>   when (avg + 5)...(avg + 15) then 'BB'
>   when (avg - 5)...(avg + 5) then 'CC'
>   when pass_mark(avg)...(avg - 5) then 'DD'
>   else 'FF'
>   end
> end
>
> def letter_counts(scores, avg)
>   counts = {}
>   scores.each_value do |score|
>     l = letter(score, avg)
>     counts[l] = 0 unless counts.key?(l)
>     counts[l] += 1
>   end
>   counts
> end
>
> scores = scores_of(gets.split)
> avg = trimmed_average(scores)
> puts "Ortalama (25-85): #{avg}"
> puts "Gecme notu: #{pass_mark(avg)}"
> scores.each do |name, score|
>   state = score >= pass_mark(avg) ? 'gecti' : 'kaldi'
>   puts "#{name}: #{score} #{letter(score, avg)} #{state}"
> end
> parts = letter_counts(scores, avg).map { |l, n| "#{l} #{n}" }
> puts "Harf dagilimi: #{parts.join(', ')}"
> ```

### İş metotlara nasıl bölündü?

| Metot | Tek işi | Neyi döndürür | Kim kullanır |
| --- | --- | --- | --- |
| `scores_of(entries)` | Girdiyi sözlüğe çevirmek | Sözlük (ad → puan) | Ana program |
| `trimmed_average(scores)` | 25..85 arası puanların ortalaması | Ondalıklı sayı | Ana program |
| `pass_mark(avg)` | Geçme notu | Tam sayı | `letter`, ana program |
| `letter(score, avg)` | Harf notu | Dizgi | `letter_counts`, ana program |
| `letter_counts(scores, avg)` | Harf dağılımı | Sözlük (harf → sayı) | Ana program |
| Ana program | Okumak, ortalamayı bir kez hesaplamak, satırları yazmak | | |

### Aynı sonucu veren başka çözümler

Aşağıdaki çözümler bütün deneme girdilerinde yukarıdaki çözümle aynı çıktıyı vermektedir (denenmiştir).

- `scores_of` içinde parçaları `first` ve `last` ile almak:

  > **📄 main.rb**
  >
  > ```ruby
  >     scores[entry.split(':').first] = entry.split(':').last.to_i
  > ```

- `letter_counts` içinde sayacı `if`/`else` ile başlatmak:

  > **📄 main.rb**
  >
  > ```ruby
  >     if counts.key?(l)
  >       counts[l] += 1
  >     else
  >       counts[l] = 1
  >     end
  > ```

- Ortalamayı `values.select` yerine `each_value` ve iki sayaçla bulmak:

  > **📄 main.rb**
  >
  > ```ruby
  >   total = 0
  >   count = 0
  >   scores.each_value do |score|
  >     next unless (25..85).include?(score)
  >     total += score
  >     count += 1
  >   end
  >   (total / count.to_f).round(1)
  > ```

## Programınızı deneyebileceğiniz girdiler

| Girdi | Beklenen çıktı |
| --- | --- |
| `ali:60 veli:40` | Ortalama (25-85): 50.0<br>Gecme notu: 40<br>ali: 60 BB gecti<br>veli: 40 DD gecti<br>Harf dagilimi: BB 1, DD 1 |
| `ali:85 veli:42 ayse:67 can:73 ece:100 mert:58 ozan:12` | Ortalama (25-85): 65.0<br>Gecme notu: 55<br>ali: 85 AA gecti<br>veli: 42 FF kaldi<br>ayse: 67 CC gecti<br>can: 73 BB gecti<br>ece: 100 AA gecti<br>mert: 58 DD gecti<br>ozan: 12 FF kaldi<br>Harf dagilimi: AA 2, FF 2, CC 1, BB 1, DD 1 |
| `deniz:75 ozan:65 ece:54 can:50 mert:56 ada:86 efe:24` | Ortalama (25-85): 60.0<br>Gecme notu: 50<br>deniz: 75 AA gecti<br>ozan: 65 BB gecti<br>ece: 54 DD gecti<br>can: 50 DD gecti<br>mert: 56 CC gecti<br>ada: 86 AA gecti<br>efe: 24 FF kaldi<br>Harf dagilimi: AA 2, BB 1, DD 2, CC 1, FF 1 |

## İki deneme daha

Laboratuvarda programları denemek için kullanılan iki girdi daha (biri 1, biri 4 girişli):

**1 girişli**

> **⌨️ Terminal**
>
> ```bash
> echo "zeynep:70" | ruby main.rb
> ```

> **🖥️ Beklenen çıktı**
>
> ```
> Ortalama (25-85): 70.0
> Gecme notu: 60
> zeynep: 70 CC gecti
> Harf dagilimi: CC 1
> ```

**4 girişli**

> **⌨️ Terminal**
>
> ```bash
> echo "ali:80 veli:70 ayse:50 can:95" | ruby main.rb
> ```

> **🖥️ Beklenen çıktı**
>
> ```
> Ortalama (25-85): 66.7
> Gecme notu: 57
> ali: 80 BB gecti
> veli: 70 CC gecti
> ayse: 50 FF kaldi
> can: 95 AA gecti
> Harf dagilimi: BB 1, CC 1, FF 1, AA 1
> ```

## Sık yapılan hatalar

Aşağıdaki çıktılar, çözümde ilgili satır değiştirilerek elde edilmiştir.

**1. Tam sayı bölmesi**

`trimmed_average` içinde `to_f` unutulunca ortalama tam sayıya inmekte, geçme notu ve sınırlar da kaymaktadır.

> **⌨️ Terminal**
>
> ```bash
> echo "ali:60 veli:41" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> Ortalama (25-85): 50
> Gecme notu: 40
> ali: 60 BB gecti
> veli: 41 DD gecti
> Harf dagilimi: BB 1, DD 1
> ```

Doğru çıktı:

> **🖥️ Çıktı**
>
> ```
> Ortalama (25-85): 50.5
> Gecme notu: 41
> ali: 60 BB gecti
> veli: 41 DD gecti
> Harf dagilimi: BB 1, DD 1
> ```

**2. 25..85 süzmesini unutmak**

Bütün puanlar ortalamaya girince 100 ve 12 ortalamayı 65.0 yerine 62.4 yapmakta, geçme notu 52 olmakta ve `mert` DD yerine CC almaktadır.

> **⌨️ Terminal**
>
> ```bash
> echo "ali:85 veli:42 ayse:67 can:73 ece:100 mert:58 ozan:12" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> Ortalama (25-85): 62.4
> Gecme notu: 52
> ali: 85 AA gecti
> veli: 42 FF kaldi
> ayse: 67 CC gecti
> can: 73 BB gecti
> ece: 100 AA gecti
> mert: 58 CC gecti
> ozan: 12 FF kaldi
> Harf dagilimi: AA 2, FF 2, CC 2, BB 1
> ```

Doğru çıktı:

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

**3. Ortalamayı parametreyle vermemek**

`letter` metodu `avg` parametresi olmadan yazılınca metot ana programdaki `avg` değişkenini görememektedir (kapsam). Hata, `letter` ilk kez çağrıldığında ortaya çıkmaktadır.

> **⌨️ Terminal**
>
> ```bash
> echo "zeynep:70" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> Ortalama (25-85): 70.0
> Gecme notu: 60
> main.rb:21:in `letter': undefined local variable or method `avg' for main:Object (NameError)
>
>   when (avg + 15)..100 then 'AA'
>         ^^^
> 	from main.rb:46:in `block in <main>'
> 	from main.rb:44:in `each'
> 	from main.rb:44:in `<main>'
> ```

Doğru çıktı:

> **🖥️ Çıktı**
>
> ```
> Ortalama (25-85): 70.0
> Gecme notu: 60
> zeynep: 70 CC gecti
> Harf dagilimi: CC 1
> ```

**4. `round` yerine `to_i`**

Geçme notu `(avg - 10).to_i` ile bulununca ondalık kısım atılmakta, ortalama 58.5 iken geçme notu 49 yerine 48 çıkmaktadır.

> **⌨️ Terminal**
>
> ```bash
> echo "ali:60 veli:57" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> Ortalama (25-85): 58.5
> Gecme notu: 48
> ali: 60 CC gecti
> veli: 57 CC gecti
> Harf dagilimi: CC 2
> ```

Doğru çıktı:

> **🖥️ Çıktı**
>
> ```
> Ortalama (25-85): 58.5
> Gecme notu: 49
> ali: 60 CC gecti
> veli: 57 CC gecti
> Harf dagilimi: CC 2
> ```
