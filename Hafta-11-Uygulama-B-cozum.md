# Uygulama Sınavı Hafta 11, B oturumu: Otopark ücreti (Çözüm)

Soru metni [Hafta-11-Uygulama-B.md](Hafta-11-Uygulama-B.md) dosyasındadır.

Hafta 11'in konusu **bir programı metotlara bölmektir**. Çalışma ödevi [Hafta-11-Odev.md](Hafta-11-Odev.md) dosyasındadır.

Soru metninde içi boş metotlardan oluşan bir **başlangıç kodu** verilmişti. Aşağıdaki çözümde metot adları ve parametreleri başlangıç koduyla aynıdır.

## Bu soruda kullanılan konular

- **Dizgiyi iki düzeyde parçalamak:** önce `split('-')`, sonra her saate `split(':')`; `to_i`.
- **Metotlara bölmek:** her metodun tek iş yapması, değer döndürmesi; `parked` metodunun üç küçük metodu, `fee` metodunun `long?` metodunu kullanması.
- **`?` ile biten metot ve sınır değeri:** `>` ile 60 hariç.
- **Tam sayı bölmesi:** başlamış ek saat için `(dakika - 1) / 60`.
- **Ana program:** `each` ile satır yazmak, koşullu etiket (`line += ' ek ucret' if ...`), `map` ve `sum` ile toplam.

## Çözüm

> **📄 main.rb**
>
> ```ruby
> def start_of(visit)
>   visit.split('-').first
> end
>
> def end_of(visit)
>   visit.split('-').last
> end
>
> def to_minutes(time)
>   parts = time.split(':')
>   parts.first.to_i * 60 + parts.last.to_i
> end
>
> def parked(visit)
>   to_minutes(end_of(visit)) - to_minutes(start_of(visit))
> end
>
> def long?(minutes)
>   minutes > 60
> end
>
> def fee(minutes)
>   if long?(minutes)
>     20 + (minutes - 1) / 60 * 10
>   else
>     20
>   end
> end
>
> visits = gets.split
> visits.each do |visit|
>   minutes = parked(visit)
>   line = "#{visit}: #{fee(minutes)} TL"
>   line += ' ek ucret' if long?(minutes)
>   puts line
> end
> puts "Toplam: #{visits.map { |visit| fee(parked(visit)) }.sum} TL"
> ```

### İş metotlara nasıl bölündü?

| Metot | Tek işi | Neyi döndürür | Kim kullanır |
| --- | --- | --- | --- |
| `start_of(visit)` | Giriş saatini almak | Dizgi | `parked` |
| `end_of(visit)` | Çıkış saatini almak | Dizgi | `parked` |
| `to_minutes(time)` | Saati dakikaya çevirmek | Sayı | `parked` |
| `parked(visit)` | Kalış süresi | Sayı (dakika) | Ana program |
| `long?(minutes)` | 60 dakikayı aştı mı? | `true` / `false` | `fee`, ana program (etiket) |
| `fee(minutes)` | Ücret | Sayı | Ana program (satır ve toplam) |
| Ana program | Okumak, her öge için satır yazmak, toplam | | |

### Aynı sonucu veren başka çözümler

Aşağıdaki çözümler bütün deneme girdilerinde yukarıdaki çözümle aynı çıktıyı vermektedir (denenmiştir).

- `fee` metodunda yukarı yuvarlamayı `ceil` ile yapmak:

  > **📄 main.rb**
  >
  > ```ruby
  > def fee(minutes)
  >   if long?(minutes)
  >     20 + ((minutes - 60) / 60.0).ceil * 10
  >   else
  >     20
  >   end
  > end
  > ```

- `fee` metodunda `(minutes + 59) / 60` ile başlamış saatleri saymak:

  > **📄 main.rb**
  >
  > ```ruby
  > def fee(minutes)
  >   if long?(minutes)
  >     10 + (minutes + 59) / 60 * 10
  >   else
  >     20
  >   end
  > end
  > ```

- Etiketi `line +=` yerine `if`/`else` ile iki ayrı `puts` satırında yazmak.
- Metot içinde başka bir metodu çağırmak yerine aynı hesabı tekrar yazmak (`parked` içinde `to_minutes` kullanmamak gibi) da aynı çıktıyı vermektedir; ancak bu sorunun amacı metotların birbirini kullanmasıdır.
- Hesabı ana programda yapıp metotları boş bırakmak, çıktı doğru olsa bile sorunun istediği değildir.

## Programınızı deneyebileceğiniz girdiler

| Girdi | Beklenen çıktı |
| --- | --- |
| `08:30-11:10` | 08:30-11:10: 40 TL ek ucret<br>Toplam: 40 TL |
| `08:30-11:10 09:00-09:45 13:00-14:00 14:10-15:11` | 08:30-11:10: 40 TL ek ucret<br>09:00-09:45: 20 TL<br>13:00-14:00: 20 TL<br>14:10-15:11: 30 TL ek ucret<br>Toplam: 110 TL |
| `10:00-11:00 10:00-11:01 10:00-12:00 10:00-12:01` | 10:00-11:00: 20 TL<br>10:00-11:01: 30 TL ek ucret<br>10:00-12:00: 30 TL ek ucret<br>10:00-12:01: 40 TL ek ucret<br>Toplam: 120 TL |
| `07:45-08:30` | 07:45-08:30: 20 TL<br>Toplam: 20 TL |
| `08:00-09:00 08:00-10:30 12:15-13:16 18:00-21:00` | 08:00-09:00: 20 TL<br>08:00-10:30: 40 TL ek ucret<br>12:15-13:16: 30 TL ek ucret<br>18:00-21:00: 40 TL ek ucret<br>Toplam: 130 TL |

## İki deneme daha

Laboratuvarda programları denemek için kullanılan iki girdi daha (biri 1, biri 4 girişli):

**1 girişli**

> **⌨️ Terminal**
>
> ```bash
> echo "07:45-08:30" | ruby main.rb
> ```

> **🖥️ Beklenen çıktı**
>
> ```
> 07:45-08:30: 20 TL
> Toplam: 20 TL
> ```

**4 girişli**

> **⌨️ Terminal**
>
> ```bash
> echo "08:00-09:00 08:00-10:30 12:15-13:16 18:00-21:00" | ruby main.rb
> ```

> **🖥️ Beklenen çıktı**
>
> ```
> 08:00-09:00: 20 TL
> 08:00-10:30: 40 TL ek ucret
> 12:15-13:16: 30 TL ek ucret
> 18:00-21:00: 40 TL ek ucret
> Toplam: 130 TL
> ```

## Sık yapılan hatalar

Aşağıdaki çıktılar, çözümde ilgili satır değiştirilerek elde edilmiştir.

**1. `>` yerine `>=` kullanmak**

`long?` metodunda `minutes >= 60` yazılınca tam 60 dakika kalan araç `ek ucret` etiketi almaktadır.

> **⌨️ Terminal**
>
> ```bash
> echo "10:00-11:00 10:00-11:01" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> 10:00-11:00: 20 TL ek ucret
> 10:00-11:01: 30 TL ek ucret
> Toplam: 50 TL
> ```

Doğru çıktı:

> **🖥️ Çıktı**
>
> ```
> 10:00-11:00: 20 TL
> 10:00-11:01: 30 TL ek ucret
> Toplam: 50 TL
> ```

**2. Başlamış saati `minutes / 60` ile hesaplamak**

`(minutes - 1)` yerine `minutes` kullanılınca tam saatlerde (120, 180 dakika) bir saat fazla ücret alınmaktadır.

> **⌨️ Terminal**
>
> ```bash
> echo "10:00-11:01 10:00-12:00 10:00-12:01" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> 10:00-11:01: 30 TL ek ucret
> 10:00-12:00: 40 TL ek ucret
> 10:00-12:01: 40 TL ek ucret
> Toplam: 110 TL
> ```

Doğru çıktı:

> **🖥️ Çıktı**
>
> ```
> 10:00-11:01: 30 TL ek ucret
> 10:00-12:00: 30 TL ek ucret
> 10:00-12:01: 40 TL ek ucret
> Toplam: 100 TL
> ```

**3. Saati 60 ile çarpmayı unutmak**

`to_minutes` metodunda saat kısmı dakikaya çevrilmeyince süreler yanlış, hatta eksi çıkmaktadır.

> **⌨️ Terminal**
>
> ```bash
> echo "08:30-11:10 09:00-09:45" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> 08:30-11:10: 20 TL
> 09:00-09:45: 20 TL
> Toplam: 40 TL
> ```

Doğru çıktı:

> **🖥️ Çıktı**
>
> ```
> 08:30-11:10: 40 TL ek ucret
> 09:00-09:45: 20 TL
> Toplam: 60 TL
> ```

**4. `split('-')` yerine `split(':')` kullanmak**

`start_of` metodunda ayraç karıştırılınca giriş saati yerine yalnızca saat kısmı alınmaktadır.

> **⌨️ Terminal**
>
> ```bash
> echo "08:30-11:10" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> 08:30-11:10: 50 TL ek ucret
> Toplam: 50 TL
> ```

Doğru çıktı:

> **🖥️ Çıktı**
>
> ```
> 08:30-11:10: 40 TL ek ucret
> Toplam: 40 TL
> ```

