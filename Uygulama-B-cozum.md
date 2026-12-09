# Uygulama Sınavı B Grubu: Yan Yana Eğik Kareler (Çözüm)

Soru metni [Uygulama-B.md](Uygulama-B.md) dosyasındadır.

## Önce cümlelerle yazalım

`n = 4` için şekil satır satır incelendiğinde (boşluklar `░` ile gösterilmiştir):

| Satır (`i`) | Baştaki boşluk | Bir karenin parçası | Parça kaç kez | Satır |
| --- | --- | --- | --- | --- |
| 1 | `░░░` (3) | `****░` | 4 | `░░░****░****░****░****░` |
| 2 | `░░` (2) | `****░` | 4 | `░░****░****░****░****░` |
| 3 | `░` (1) | `****░` | 4 | `░****░****░****░****░` |
| 4 | (boş) | `****░` | 4 | `****░****░****░****░` |

Tablodan şu kurallar çıkmaktadır:

- Baştaki boşluk sayısı kenardan satır numarası çıkarılarak bulunmaktadır: `n - i`
- Kare parçası her satırda aynıdır: `n` yıldız ve bir boşluk.
- Parça her satırda `n` kez tekrarlanmaktadır.

**Adımlar**

1. `n`'yi oku.
2. `i`'yi 1 yap.
3. `i`, `n`'den büyük değilse devam et, büyükse dur.
4. Satırın başına `n − i` boşluk koy.
5. `n` yıldız ve bir boşluktan oluşan parçayı `n` kez yan yana ekle ve satırı yazdır.
6. `i`'yi 1 artır ve 3. adıma dön.

## Çözüm

> **📄 main.rb**
>
> ```ruby
> n = gets.to_i
> i = 1
> while i <= n
>   puts ' ' * (n - i) + ('*' * n + ' ') * n
>   i += 1
> end
> ```

6 satırdır. Daha okunaklı olması için parçalar değişkenlere de alınabilir:

> **📄 main.rb**
>
> ```ruby
> n = gets.to_i                # kenar uzunluğu ve kare sayısı okunmaktadır
> kare = '*' * n + ' '         # bir karenin bir satırı ve aradaki boşluk
> i = 1                        # satır sayacı 1'den başlamaktadır
> while i <= n                 # n satır yazılmaktadır
>   puts ' ' * (n - i) + kare * n   # baştaki boşluk + n kare parçası
>   i += 1                     # sonraki satıra geçilmektedir
> end
> ```

`kare` her satırda aynı olduğu için döngüden önce bir kez hazırlanabilmektedir.

## Çözüm satır satır

| Kod | Açıklama |
| --- | --- |
| `n = gets.to_i` | Gelen yazı (`"4\n"`) `.to_i` ile tam sayıya (`4`) çevrilmektedir. |
| `i = 1` | Satır sayacıdır. |
| `while i <= n` | `i` değeri 1, 2, …, `n` olurken döngü çalışmaktadır. Tam `n` satır yazılmaktadır. `<` yazılırsa son satır eksik kalmaktadır. |
| `' ' * (n - i)` | Satırın başındaki boşluktur. İlk satırda `n − 1`, son satırda `0` olmaktadır. Satırlar bu yüzden birer karakter sola kaymakta ve kareler sağa eğik görünmektedir. |
| `'*' * n + ' '` | Bir karenin bu satırdaki parçası ve sonraki kareyle arasındaki boşluktur. `i`'ye bağlı değildir. |
| `( ... ) * n` | Parantez içindeki parça `n` kez yan yana eklenmektedir. Parantez olmazsa yalnızca son boşluk çoğalmaktadır. |
| `puts ' ' * (n - i) + ( ... ) * n` | `*` işlemi `+` işleminden önce yapıldığı için baştaki boşluk tekrarlanmamakta, yalnızca parantez içi tekrarlanmaktadır. |
| `i += 1` | Sayaç artırılmaktadır. Unutulursa döngü hiç bitmemektedir. |

## Çözüm nasıl çalışır

`echo "3" | ruby main.rb` için değişkenler şöyle değişmektedir:

| `i` | `i <= n` | `' ' * (n - i)` | `('*' * n + ' ') * n` | Yazılan satır |
| --- | --- | --- | --- | --- |
| 1 | doğru | `░░` | `***░***░***░` | `░░***░***░***░` |
| 2 | doğru | `░` | `***░***░***░` | `░***░***░***░` |
| 3 | doğru | (boş) | `***░***░***░` | `***░***░***░` |
| 4 | yanlış | | | döngü bitmektedir |

> **🖥️ Çıktı**
>
> ```
>   *** *** *** 
>  *** *** *** 
> *** *** *** 
> ```

### Aynı şekli veren başka çözümler

Aşağıdakiler de aynı şekli vermektedir:

- Kare parçasını döngüden önce bir değişkene almak (yukarıdaki ikinci çözüm).
- Boşluğu parçanın başına koymak: `puts ' ' * (n - i) + ('*' * n) + (' ' + '*' * n) * (n - 1)`. Satır sonunda boşluk kalmamaktadır.
- Baştaki boşluğu sayaçla değil, ayrı bir değişkenle tutup her turda bir azaltmak.
- `until i > n` kullanmak ya da sayacı 0'dan başlatıp sınırları buna göre ayarlamak (`' ' * (n - i - 1)`).

İç içe iki `while`, `times`, `each` ya da `for` kullanan çözümler de doğru çıktı verebilir. Ancak soruda **tek bir `while`** istendiği için bu çözümler kurala uymamaktadır.

**Dikkat:** Kareler arasında boşluk bırakmayan çözüm tek bir uzun paralelkenar çizmektedir. Soruda bir boşluk istendiği için bu çözüm yanlıştır (bkz. Sık yapılan hatalar).

## Test girdileri

| Girdi | Neyi yoklar |
| --- | --- |
| `1` | En küçük değer: tek `*`, baştaki boşluk yok |
| `2` | Eğimin ilk kez göründüğü durum |
| `4` | Soru metnindeki örnek |
| `7` | Tek sayı, orta büyüklük |
| `12` | İki basamaklı sayı |
| `50` | En büyük değer: her satırda 2500 yıldız |

## Sık yapılan hatalar

Aşağıdaki çıktılar, aksi belirtilmedikçe `n = 4` için hatalı programlar çalıştırılarak elde edilmiştir.

**1. Baştaki boşluğu unutmak**

`puts ('*' * n + ' ') * n`

Kareler eğilmemekte, dik kareler çizilmektedir.

> **🖥️ Çıktı**
>
> ```
> **** **** **** **** 
> **** **** **** **** 
> **** **** **** **** 
> **** **** **** **** 
> ```

**2. Eğimi ters kurmak (`n - i` yerine `i - 1`)**

`puts ' ' * (i - 1) + ('*' * n + ' ') * n`

Satırlar sağa kaymakta, kareler sola eğik görünmektedir.

> **🖥️ Çıktı**
>
> ```
> **** **** **** **** 
>  **** **** **** **** 
>   **** **** **** **** 
>    **** **** **** **** 
> ```

**3. Baştaki boşluğu da tekrarlamak**

`puts (' ' * (n - i) + '*' * n + ' ') * n`

Boşluk her karenin önüne eklendiği için kareler arasındaki boşluk satırdan satıra değişmekte, kareler bozulmaktadır.

> **🖥️ Çıktı**
>
> ```
>    ****    ****    ****    **** 
>   ****   ****   ****   **** 
>  ****  ****  ****  **** 
> **** **** **** **** 
> ```

**4. Kareler arasındaki boşluğu unutmak**

`puts ' ' * (n - i) + ('*' * n) * n`

Kareler birleşmekte, tek bir uzun paralelkenar çizilmektedir.

> **🖥️ Çıktı**
>
> ```
>    ****************
>   ****************
>  ****************
> ****************
> ```

**5. Parantezi unutmak**

`puts ' ' * (n - i) + '*' * n + ' ' * n`

`*` işlemi `+` işleminden önce yapıldığı için yalnızca son boşluk çoğalmaktadır. Görünen sonuç tek bir eğik karedir.

> **🖥️ Çıktı**
>
> ```
>    ****    
>   ****    
>  ****    
> ****    
> ```

**6. Yıldız sayısını `n` yerine `i` almak**

`puts ' ' * (n - i) + ('*' * i + ' ') * n`

Kare parçası satırdan satıra büyüdüğü için kareler yerine üçgene benzer şekiller çizilmektedir.

> **🖥️ Çıktı**
>
> ```
>    * * * * 
>   ** ** ** ** 
>  *** *** *** *** 
> **** **** **** **** 
> ```

**7. Tekrar sayısını sabit yazmak (`* 4`)**

`puts ' ' * (n - i) + ('*' * n + ' ') * 4`

`n = 4` için doğru görünmektedir. `n = 3` ile denendiğinde 3 yerine 4 kare çizilmektedir (aşağıdaki çıktı `n = 3` içindir).

> **🖥️ Çıktı**
>
> ```
>   *** *** *** *** 
>  *** *** *** *** 
> *** *** *** *** 
> ```

**8. Sayacı 0'dan başlatmak**

`i = 0`

Başta fazladan bir satır yazılmaktadır ve şekil `n + 1` satır olmaktadır.

> **🖥️ Çıktı**
>
> ```
>     **** **** **** **** 
>    **** **** **** **** 
>   **** **** **** **** 
>  **** **** **** **** 
> **** **** **** **** 
> ```

**9. `<=` yerine `<` yazmak**

`while i < n`

Son satır eksik kalmaktadır.

> **🖥️ Çıktı**
>
> ```
>    **** **** **** **** 
>   **** **** **** **** 
>  **** **** **** **** 
> ```

**10. `.to_i` unutmak**

`n = gets`

`n` bir yazı (`"4\n"`) olarak kaldığı için sayıyla karşılaştırılamamaktadır.

> **🖥️ Çıktı**
>
> ```
> main.rb:3:in `<=': comparison of Integer with String failed (ArgumentError)
> 
> while i <= n
>            ^
> 	from main.rb:3:in `<main>'
> ```

**11. `i += 1` satırını unutmak**

`i` hep 1 kaldığı için döngü bitmemekte ve ilk satır durmadan yazılmaktadır. Programı **Ctrl + C** ile durdurmak gerekmektedir.

## A grubu ile karşılaştırma

| Beceri | A: Yan yana tepeler | B: Yan yana eğik kareler |
| --- | --- | --- |
| Girdi | `n` (yükseklik ve tepe sayısı) | `n` (kenar ve kare sayısı) |
| Döngü | Tek `while`, `n` satır | Tek `while`, `n` satır |
| Baştaki boşluk | `n − i` | `n − i` |
| Tekrarlanan parça | `2i` yıldız + `2(n − i)` boşluk (`i`'ye bağlı) | `n` yıldız + 1 boşluk (sabit) |
| Tekrar | Parça `n` kez | Parça `n` kez |
| Parantez tuzağı | Parça paranteze alınmalı, baştaki boşluk dışarıda kalmalı | Parça paranteze alınmalı, baştaki boşluk dışarıda kalmalı |
| Satır başına ifade | 3 çarpma + 1 tekrar | 2 çarpma + 1 tekrar |
| Çözüm uzunluğu | 6 satır | 6 satır |

İki soru aynı kalıbı kullanmaktadır: tek `while`, satır başında `n − i` boşluk ve bir parçanın `n` kez tekrarlanması. Çözümleri de aynı yapıdadır: `' ' * (n - i) + (parça) * n`. Fark tekrarlanan parçadadır. B grubunda parça her satırda aynıdır. A grubunda ise parça satır numarasına bağlıdır ve yıldızların iki katına çıktığını, boşluğun iki tepe arasında `2(n − i)` olduğunu görmek gerekmektedir. Bu yüzden A grubu bir adım daha zordur.
