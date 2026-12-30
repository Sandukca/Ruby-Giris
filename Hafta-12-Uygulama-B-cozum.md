# Uygulama Sınavı Hafta 12, B oturumu: Kütüphane ödünç takibi (Çözüm)

Soru metni [Hafta-12-Uygulama-B.md](Hafta-12-Uygulama-B.md) dosyasındadır.

Hafta 12'nin konuları sözlük (Hash), sabitler ve kapsam, `case/when` konularıdır. Çalışma ödevi [Hafta-12-Odev.md](Hafta-12-Odev.md) dosyasındadır.

Soru metninde içi boş metotlardan oluşan bir **başlangıç kodu** verilmişti. Aşağıdaki çözümde metot adları ve parametreleri başlangıç koduyla aynıdır.

## Bu soruda kullanılan konular

- **Üç parçalı öğeyi ayırmak:** `split(':')` ile `[0]`, `[1]`, `[2]`; `to_i`.
- **Sabit sözlükte arama:** `BOOKS.key?(code)` ve `BOOKS[code]`; sözlükte olmayan kod için `bilinmeyen kitap`.
- **Sabit ve kapsam:** `LIMIT` sabitinin metotların içinden kullanılması; `14` sayısının metotlara elle yazılmaması.
- **Kademeli hesap:** `[late, 7].min * 5 + [late - 7, 0].max * 10` ya da `if`/`else` ile parçalı ceza.
- **`case/when`:** geciken gün sayısına göre `0`, `1..7`, `else`.
- **Sözlükte toplama:** `fines[member] = 0 unless fines.key?(member)` ve `fines[member] += ...`; cezası 0 olan üyenin de sözlüğe girmesi.

## Çözüm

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
> def member_of(entry)
>   entry.split(':')[0]
> end
>
> def title_of(entry)
>   code = entry.split(':')[1]
>   if BOOKS.key?(code)
>     BOOKS[code]
>   else
>     'bilinmeyen kitap'
>   end
> end
>
> def days_of(entry)
>   entry.split(':')[2].to_i
> end
>
> def late_days(days)
>   [days - LIMIT, 0].max
> end
>
> def fine(days)
>   late = late_days(days)
>   [late, 7].min * 5 + [late - 7, 0].max * 10
> end
>
> def status(days)
>   case late_days(days)
>   when 0 then 'zamaninda'
>   when 1..7 then 'gecikmis'
>   else 'cok gecikmis'
>   end
> end
>
> def fines_by_member(entries)
>   fines = {}
>   entries.each do |entry|
>     member = member_of(entry)
>     fines[member] = 0 unless fines.key?(member)
>     fines[member] += fine(days_of(entry))
>   end
>   fines
> end
>
> entries = gets.split
> entries.each do |entry|
>   days = days_of(entry)
>   puts "#{member_of(entry)} - #{title_of(entry)}: #{days} gun, #{status(days)}, #{fine(days)} TL"
> end
> parts = fines_by_member(entries).map { |member, total| "#{member} #{total} TL" }
> puts "Ceza: #{parts.join(', ')}"
> ```

### İş metotlara nasıl bölündü?

| Metot | Tek işi | Neyi döndürür | Kim kullanır |
| --- | --- | --- | --- |
| `member_of(entry)` | Üye adını almak | Dizgi | `fines_by_member`, ana program |
| `title_of(entry)` | Kitap adını sözlükten bulmak | Dizgi | Ana program |
| `days_of(entry)` | Gün sayısını almak | Sayı | `fines_by_member`, ana program |
| `late_days(days)` | Geciken gün | Sayı | `fine`, `status` |
| `fine(days)` | Kademeli ceza | Sayı | `fines_by_member`, ana program |
| `status(days)` | İade durumu | Dizgi | Ana program |
| `fines_by_member(entries)` | Üye başına toplam ceza | Sözlük (üye → TL) | Ana program |
| Ana program | Okumak, her iade için satır, toplam ceza satırı | | |

### Aynı sonucu veren başka çözümler

Aşağıdaki çözümler bütün deneme girdilerinde yukarıdaki çözümle aynı çıktıyı vermektedir (denenmiştir).

- `fine` metodunu `if`/`else` ile yazmak:

  > **📄 main.rb**
  >
  > ```ruby
  >   late = late_days(days)
  >   if late <= 7
  >     late * 5
  >   else
  >     35 + (late - 7) * 10
  >   end
  > ```

- `title_of` içinde `||` ile varsayılan değer vermek:

  > **📄 main.rb**
  >
  > ```ruby
  >   BOOKS[code] || 'bilinmeyen kitap'
  > ```

- `late_days` metodunu `if` ile yazmak:

  > **📄 main.rb**
  >
  > ```ruby
  >   if days > LIMIT
  >     days - LIMIT
  >   else
  >     0
  >   end
  > ```

## Programınızı deneyebileceğiniz girdiler

| Girdi | Beklenen çıktı |
| --- | --- |
| `ali:K1:10` | ali - Sefiller: 10 gun, zamaninda, 0 TL<br>Ceza: ali 0 TL |
| `ali:K1:10 veli:K2:18 ali:K3:30 ayse:K25:5` | ali - Sefiller: 10 gun, zamaninda, 0 TL<br>veli - Calikusu: 18 gun, gecikmis, 20 TL<br>ali - Simyaci: 30 gun, cok gecikmis, 125 TL<br>ayse - bilinmeyen kitap: 5 gun, zamaninda, 0 TL<br>Ceza: ali 125 TL, veli 20 TL, ayse 0 TL |
| `can:K4:14 can:K2:21 ece:K1:22 ece:K3:15` | can - Dune: 14 gun, zamaninda, 0 TL<br>can - Calikusu: 21 gun, gecikmis, 35 TL<br>ece - Sefiller: 22 gun, cok gecikmis, 45 TL<br>ece - Simyaci: 15 gun, gecikmis, 5 TL<br>Ceza: can 35 TL, ece 50 TL |

## İki deneme daha

Laboratuvarda programları denemek için kullanılan iki girdi daha (biri 1, biri 4 girişli):

**1 girişli**

> **⌨️ Terminal**
>
> ```bash
> echo "deniz:K2:20" | ruby main.rb
> ```

> **🖥️ Beklenen çıktı**
>
> ```
> deniz - Calikusu: 20 gun, gecikmis, 30 TL
> Ceza: deniz 30 TL
> ```

**4 girişli**

> **⌨️ Terminal**
>
> ```bash
> echo "ali:K4:14 ali:K1:25 veli:K3:16 can:K30:40" | ruby main.rb
> ```

> **🖥️ Beklenen çıktı**
>
> ```
> ali - Dune: 14 gun, zamaninda, 0 TL
> ali - Sefiller: 25 gun, cok gecikmis, 75 TL
> veli - Simyaci: 16 gun, gecikmis, 10 TL
> can - bilinmeyen kitap: 40 gun, cok gecikmis, 225 TL
> Ceza: ali 75 TL, veli 10 TL, can 225 TL
> ```

## Sık yapılan hatalar

Aşağıdaki çıktılar, çözümde ilgili satır değiştirilerek elde edilmiştir.

**1. Cezayı tek ücretle hesaplamak**

Bütün gecikme günde 5 TL ile çarpılınca 8. günden itibaren günler eksik ücretlendirilmektedir.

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
> ali - Simyaci: 30 gun, cok gecikmis, 80 TL
> ayse - bilinmeyen kitap: 5 gun, zamaninda, 0 TL
> Ceza: ali 80 TL, veli 20 TL, ayse 0 TL
> ```

Doğru çıktı:

> **🖥️ Çıktı**
>
> ```
> ali - Sefiller: 10 gun, zamaninda, 0 TL
> veli - Calikusu: 18 gun, gecikmis, 20 TL
> ali - Simyaci: 30 gun, cok gecikmis, 125 TL
> ayse - bilinmeyen kitap: 5 gun, zamaninda, 0 TL
> Ceza: ali 125 TL, veli 20 TL, ayse 0 TL
> ```

**2. Sayacı başlatmamak**

`fines_by_member` içinde `fines[member] = 0 unless ...` satırı unutulunca sözlükte olmayan üyenin değeri `nil` olmakta ve `+=` hata vermektedir.

> **⌨️ Terminal**
>
> ```bash
> echo "deniz:K2:20" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> deniz - Calikusu: 20 gun, gecikmis, 30 TL
> main.rb:49:in `block in fines_by_member': undefined method `+' for nil:NilClass (NoMethodError)
>
>     fines[member] += fine(days_of(entry))
>                   ^
> 	from main.rb:47:in `each'
> 	from main.rb:47:in `fines_by_member'
> 	from main.rb:60:in `<main>'
> ```

Doğru çıktı:

> **🖥️ Çıktı**
>
> ```
> deniz - Calikusu: 20 gun, gecikmis, 30 TL
> Ceza: deniz 30 TL
> ```

**3. `LIMIT` yerine yerel değişken**

Süre ana programda `limit = 14` gibi bir yerel değişkende tutulunca metotlar bu değişkeni görememektedir (kapsam). Aşağıdaki çıktı, `late_days` içinde `LIMIT` yerine `limit` yazılarak elde edilmiştir.

> **⌨️ Terminal**
>
> ```bash
> echo "deniz:K2:20" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> main.rb:29:in `late_days': undefined local variable or method `limit' for main:Object (NameError)
>
>   [days - limit, 0].max
>           ^^^^^
> 	from main.rb:38:in `status'
> 	from main.rb:59:in `block in <main>'
> 	from main.rb:57:in `each'
> 	from main.rb:57:in `<main>'
> ```

Doğru çıktı:

> **🖥️ Çıktı**
>
> ```
> deniz - Calikusu: 20 gun, gecikmis, 30 TL
> Ceza: deniz 30 TL
> ```

**4. `case` dalında sınırı kaydırmak**

`when 1..7` yerine `when 1...7` yazılınca tam 7 gün geciken kitap `cok gecikmis` sayılmaktadır.

> **⌨️ Terminal**
>
> ```bash
> echo "can:K4:14 can:K2:21 ece:K1:22 ece:K3:15" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> can - Dune: 14 gun, zamaninda, 0 TL
> can - Calikusu: 21 gun, cok gecikmis, 35 TL
> ece - Sefiller: 22 gun, cok gecikmis, 45 TL
> ece - Simyaci: 15 gun, gecikmis, 5 TL
> Ceza: can 35 TL, ece 50 TL
> ```

Doğru çıktı:

> **🖥️ Çıktı**
>
> ```
> can - Dune: 14 gun, zamaninda, 0 TL
> can - Calikusu: 21 gun, gecikmis, 35 TL
> ece - Sefiller: 22 gun, cok gecikmis, 45 TL
> ece - Simyaci: 15 gun, gecikmis, 5 TL
> Ceza: can 35 TL, ece 50 TL
> ```
