# Uygulama Sınavı Hafta 11, A oturumu: Market fişi (Çözüm)

Soru metni [Hafta-11-Uygulama-A.md](Hafta-11-Uygulama-A.md) dosyasındadır.

Hafta 11'in konusu **bir programı metotlara bölmektir**. Çalışma ödevi [Hafta-11-Odev.md](Hafta-11-Odev.md) dosyasındadır.

Soru metninde içi boş metotlardan oluşan bir **başlangıç kodu** verilmişti. Aşağıdaki çözümde metot adları ve parametreleri başlangıç koduyla aynıdır.

## Bu soruda kullanılan konular

- **Dizgiyi parçalamak:** `split(':')` ile üç parçalı ögeyi ayırmak; `first`, `[1]`, `last`; `to_i`.
- **Metotlara bölmek:** her metodun tek iş yapması, değer döndürmesi; `total_of` metodunun `quantity_of` ve `price_of`, `payable` metodunun `discount?` metodunu kullanması.
- **`?` ile biten metot ve sınır değeri:** `>=` ile 100 dahil.
- **Ana program:** `each` ile satır yazmak, koşullu etiket (`line += ' indirim' if ...`), `map` ve `sum` ile toplam.

## Çözüm

> **📄 main.rb**
>
> ```ruby
> def name_of(item)
>   item.split(':').first
> end
>
> def quantity_of(item)
>   item.split(':')[1].to_i
> end
>
> def price_of(item)
>   item.split(':').last.to_i
> end
>
> def total_of(item)
>   quantity_of(item) * price_of(item)
> end
>
> def discount?(total)
>   total >= 100
> end
>
> def payable(total)
>   if discount?(total)
>     total - 10
>   else
>     total
>   end
> end
>
> items = gets.split
> items.each do |item|
>   total = total_of(item)
>   line = "#{name_of(item)}: #{payable(total)} TL"
>   line += ' indirim' if discount?(total)
>   puts line
> end
> puts "Toplam: #{items.map { |item| payable(total_of(item)) }.sum} TL"
> ```

### İş metotlara nasıl bölündü?

| Metot | Tek işi | Neyi döndürür | Kim kullanır |
| --- | --- | --- | --- |
| `name_of(item)` | Ögeden adı almak | Dizgi | Ana program |
| `quantity_of(item)` | Ögeden adedi almak | Sayı | `total_of` |
| `price_of(item)` | Ögeden birim fiyatı almak | Sayı | `total_of` |
| `total_of(item)` | İndirimsiz tutar | Sayı | Ana program |
| `discount?(total)` | İndirim var mı? | `true` / `false` | `payable`, ana program (etiket) |
| `payable(total)` | Ödenecek tutar | Sayı | Ana program (satır ve toplam) |
| Ana program | Okumak, her öge için satır yazmak, toplam | | |

### Aynı sonucu veren başka çözümler

Aşağıdaki çözümler bütün deneme girdilerinde yukarıdaki çözümle aynı çıktıyı vermektedir (denenmiştir).

- `payable` metodunu üçlü operatörle yazmak:

  > **📄 main.rb**
  >
  > ```ruby
  > def payable(total)
  >   discount?(total) ? total - 10 : total
  > end
  > ```

- Toplamı `each` ve bir toplam değişkeniyle bulmak:

  > **📄 main.rb**
  >
  > ```ruby
  > sum = 0
  > items.each { |item| sum += payable(total_of(item)) }
  > puts "Toplam: #{sum} TL"
  > ```

- Etiketi `line +=` yerine `if`/`else` ile iki ayrı `puts` satırında yazmak.
- Metot içinde başka bir metodu çağırmak yerine aynı hesabı tekrar yazmak (`total_of` içinde `quantity_of` kullanmamak gibi) da aynı çıktıyı vermektedir; ancak bu sorunun amacı metotların birbirini kullanmasıdır.
- Hesabı ana programda yapıp metotları boş bırakmak, çıktı doğru olsa bile sorunun istediği değildir.

## Programınızı deneyebileceğiniz girdiler

| Girdi | Beklenen çıktı |
| --- | --- |
| `elma:3:12` | elma: 36 TL<br>Toplam: 36 TL |
| `elma:3:12 kahve:2:75 su:10:5 peynir:1:110` | elma: 36 TL<br>kahve: 140 TL indirim<br>su: 50 TL<br>peynir: 100 TL indirim<br>Toplam: 326 TL |
| `kalem:4:25 kitap:1:99` | kalem: 90 TL indirim<br>kitap: 99 TL<br>Toplam: 189 TL |
| `ekmek:2:15` | ekmek: 30 TL<br>Toplam: 30 TL |
| `cay:4:30 seker:2:45 un:5:20 yag:1:150` | cay: 110 TL indirim<br>seker: 90 TL<br>un: 90 TL indirim<br>yag: 140 TL indirim<br>Toplam: 430 TL |

## İki deneme daha

Laboratuvarda programları denemek için kullanılan iki girdi daha (biri 1, biri 4 girişli):

**1 girişli**

> **⌨️ Terminal**
>
> ```bash
> echo "ekmek:2:15" | ruby main.rb
> ```

> **🖥️ Beklenen çıktı**
>
> ```
> ekmek: 30 TL
> Toplam: 30 TL
> ```

**4 girişli**

> **⌨️ Terminal**
>
> ```bash
> echo "cay:4:30 seker:2:45 un:5:20 yag:1:150" | ruby main.rb
> ```

> **🖥️ Beklenen çıktı**
>
> ```
> cay: 110 TL indirim
> seker: 90 TL
> un: 90 TL indirim
> yag: 140 TL indirim
> Toplam: 430 TL
> ```

## Sık yapılan hatalar

Aşağıdaki çıktılar, çözümde ilgili satır değiştirilerek elde edilmiştir.

**1. `>=` yerine `>` kullanmak**

`discount?` metodunda `total > 100` yazılınca tam 100 TL'lik kalem indirimsiz kalmaktadır.

> **⌨️ Terminal**
>
> ```bash
> echo "kalem:4:25 kitap:1:99" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> kalem: 100 TL
> kitap: 99 TL
> Toplam: 199 TL
> ```

Doğru çıktı:

> **🖥️ Çıktı**
>
> ```
> kalem: 90 TL indirim
> kitap: 99 TL
> Toplam: 189 TL
> ```

**2. Sayıya çevirmeyi unutmak**

`quantity_of` metodunda `to_i` unutulunca adet dizgi kalmaktadır. `'4' * 25` işlemi sayı değil, `'4'` dizgisini 25 kez yan yana yazan bir dizgi vermekte; `discount?` metodundaki `>=` karşılaştırması da hata vermektedir.

> **⌨️ Terminal**
>
> ```bash
> echo "kalem:4:25" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> main.rb:18:in `>=': comparison of String with 100 failed (ArgumentError)
>
>   total >= 100
>            ^^^
> 	from main.rb:18:in `discount?'
> 	from main.rb:22:in `payable'
> 	from main.rb:32:in `block in <main>'
> 	from main.rb:30:in `each'
> 	from main.rb:30:in `<main>'
> ```

Doğru çıktı:

> **🖥️ Çıktı**
>
> ```
> kalem: 90 TL indirim
> Toplam: 90 TL
> ```

**3. Toplamda indirimsiz tutarı kullanmak**

Toplam satırında `payable` çağrılmayıp `total_of` toplanınca indirimler toplama yansımamaktadır.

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
> Toplam: 346 TL
> ```

Doğru çıktı:

> **🖥️ Çıktı**
>
> ```
> elma: 36 TL
> kahve: 140 TL indirim
> su: 50 TL
> peynir: 100 TL indirim
> Toplam: 326 TL
> ```

**4. `payable` metodunda tutarı `puts` ile yazmak**

Metot değer döndürmek yerine `puts` ile yazınca `nil` döndürmektedir: tutar satırın üstünde ayrı bir satırda görünmekte, satırdaki yeri boş kalmakta, toplamda da `nil` toplanamadığı için hata alınmaktadır.

> **⌨️ Terminal**
>
> ```bash
> echo "kahve:2:75" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> 140
> kahve:  TL indirim
> 140
> main.rb:36:in `+': nil can't be coerced into Integer (TypeError)
> 	from main.rb:36:in `sum'
> 	from main.rb:36:in `<main>'
> ```

Doğru çıktı:

> **🖥️ Çıktı**
>
> ```
> kahve: 140 TL indirim
> Toplam: 140 TL
> ```

