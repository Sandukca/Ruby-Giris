# Uygulama Sınavı A Grubu: Yan Yana Tepeler (Çözüm)

Soru metni [Uygulama-A.md](Uygulama-A.md) dosyasındadır.

## Önce cümlelerle yazalım

Şekle iki farklı gözle bakılabilir. İkisi de doğrudur.

**1. bakış: Tepe parçası.** Her tepe `2n` genişliğinde bir alandır. `n = 4` için (boşluklar `░` ile gösterilmiştir):

| Satır (`i`) | Sol boşluk | Yıldız | Sağ boşluk | Bir tepenin parçası | Parça kaç kez |
| --- | --- | --- | --- | --- | --- |
| 1 | 3 | 2 | 3 | `░░░**░░░` | 4 |
| 2 | 2 | 4 | 2 | `░░****░░` | 4 |
| 3 | 1 | 6 | 1 | `░******░` | 4 |
| 4 | 0 | 8 | 0 | `********` | 4 |

Kural: parça = `n − i` boşluk + `2i` yıldız + `n − i` boşluk. Parça `n` kez tekrarlanmaktadır.

**2. bakış: Baştaki boşluk + tekrar eden grup.** İki tepe arasındaki boşluk, bir tepenin sağ boşluğu ile sonraki tepenin sol boşluğunun toplamıdır: `2(n − i)`. Satır şöyle de kurulabilir:

| Satır (`i`) | Baştaki boşluk | Yıldız grubu | Ara boşluk | Grup kaç kez |
| --- | --- | --- | --- | --- |
| 1 | 3 | `**` | 6 | 4 |
| 2 | 2 | `****` | 4 | 4 |
| 3 | 1 | `******` | 2 | 4 |
| 4 | 0 | `********` | 0 | 4 |

Kural: satır = `n − i` boşluk + (`2i` yıldız + `2(n − i)` boşluk) × `n`.

İki bakış ekranda aynı şekli vermektedir. Yalnızca satır sonundaki boşluk sayısı farklıdır (1. bakışta `n − i`, 2. bakışta `2(n − i)`). Soruda satır sonu boşluklarının önemli olmadığı söylendiği için ikisi de doğrudur.

**Adımlar (2. bakış)**

1. `n`'yi oku.
2. `i`'yi 1 yap.
3. `i`, `n`'den büyük değilse devam et, büyükse dur.
4. Satırın başına `n − i` boşluk koy.
5. `2i` yıldız ve `2(n − i)` boşluktan oluşan grubu `n` kez yan yana ekle ve satırı yazdır.
6. `i`'yi 1 artır ve 3. adıma dön.

## Çözüm

> **📄 main.rb**
>
> ```ruby
> n = gets.to_i
> i = 1
> while i <= n
>   puts ' ' * (n - i) + ('*' * (2 * i) + ' ' * (2 * (n - i))) * n
>   i += 1
> end
> ```

6 satırdır. 1. bakışa göre yazılmış, parçası bir değişkene alınmış çözüm de aynı şekli vermektedir:

> **📄 main.rb**
>
> ```ruby
> n = gets.to_i                     # tepe yüksekliği ve tepe sayısı okunmaktadır
> i = 1                             # satır sayacı 1'den başlamaktadır
> while i <= n                      # n satır yazılmaktadır
>   bosluk = ' ' * (n - i)          # tepenin bir yanındaki boşluk
>   tepe = bosluk + '*' * (2 * i) + bosluk   # bir tepenin bu satırdaki parçası
>   puts tepe * n                   # parça n kez yan yana yazılmaktadır
>   i += 1                          # sonraki satıra geçilmektedir
> end
> ```

## Çözüm satır satır

| Kod | Açıklama |
| --- | --- |
| `n = gets.to_i` | Gelen yazı (`"4\n"`) `.to_i` ile tam sayıya (`4`) çevrilmektedir. |
| `i = 1` | Satır sayacıdır. İlk satırda tepe başına 2 yıldız olduğu için 1'den başlamaktadır. |
| `while i <= n` | `i` değeri 1, 2, …, `n` olurken döngü çalışmaktadır. Tam `n` satır yazılmaktadır. |
| `' ' * (n - i)` | Satırın başındaki boşluktur. Satır ilerledikçe azalmakta, son satırda `""` olmaktadır. |
| `'*' * (2 * i)` | Bir tepenin bu satırdaki yıldızlarıdır: 2, 4, 6, … |
| `' ' * (2 * (n - i))` | İki tepe arasındaki boşluktur. Bir tepenin sağ yanı ile sonrakinin sol yanının toplamıdır. |
| `( ... ) * n` | Parantez içindeki grup `n` kez yan yana eklenmektedir. Parantez olmazsa yalnızca ara boşluk çoğalmaktadır. |
| `i += 1` | Sayaç artırılmaktadır. Unutulursa döngü hiç bitmemektedir. |

## Çözüm nasıl çalışır

`echo "3" | ruby main.rb` için değişkenler şöyle değişmektedir:

| `i` | `i <= n` | Baştaki boşluk | Yıldız grubu | Ara boşluk | Yazılan satır |
| --- | --- | --- | --- | --- | --- |
| 1 | doğru | `░░` | `**` | `░░░░` | `░░**░░░░**░░░░**░░░░` |
| 2 | doğru | `░` | `****` | `░░` | `░****░░****░░****░░` |
| 3 | doğru | (boş) | `******` | (boş) | `******************` |
| 4 | yanlış | | | | döngü bitmektedir |

> **🖥️ Çıktı**
>
> ```
>   **    **    **    
>  ****  ****  ****  
> ******************
> ```

### Aynı şekli veren başka çözümler

Aşağıdakiler de aynı şekli vermektedir:

- 1. bakışa göre yazılan, tepe parçasını `n` kez tekrarlayan çözüm (yukarıdaki ikinci çözüm).
- `center` ile: `puts ('*' * (2 * i)).center(2 * n) * n`
- Yıldızları iki yarım üçgen olarak kurmak: `bosluk + '*' * i + '*' * i + bosluk`
- `until i > n` kullanmak ya da sayacı 0'dan başlatıp sınırları buna göre ayarlamak.

İç içe iki `while`, `times`, `each` ya da `for` kullanan çözümler de doğru çıktı verebilir. Ancak soruda **tek bir `while`** istendiği için bu çözümler kurala uymamaktadır.

## Test girdileri

| Girdi | Neyi yoklar |
| --- | --- |
| `1` | En küçük değer: yalnızca `**` |
| `2` | Baştaki ve aradaki boşluğun ilk kez göründüğü durum |
| `4` | Soru metnindeki örnek |
| `7` | Tek sayı, orta büyüklük |
| `12` | İki basamaklı sayı |
| `50` | En büyük değer: son satırda 5000 yıldız |

## Sık yapılan hatalar

Aşağıdaki çıktılar, aksi belirtilmedikçe `n = 4` için hatalı programlar çalıştırılarak elde edilmiştir.

**1. Grubu tekrarlamayı unutmak**

`puts ' ' * (n - i) + '*' * (2 * i)`

Tek bir tepe çizilmektedir.

> **🖥️ Çıktı**
>
> ```
>    **
>   ****
>  ******
> ********
> ```

**2. Parantezi unutmak**

`puts ' ' * (n - i) + '*' * (2 * i) + ' ' * (2 * (n - i)) * n`

`*` işlemi `+` işleminden önce yapıldığı için yalnızca ara boşluk çoğalmaktadır. Görünen sonuç tek bir tepedir.

> **🖥️ Çıktı**
>
> ```
>    **                        
>   ****                
>  ******        
> ********
> ```

**3. Yıldız sayısını `2 * i` yerine `i` almak**

`puts ' ' * (n - i) + ('*' * i + ' ' * (2 * (n - i))) * n`

Tepeler daralmakta ve son satırda yarı genişlikte kalmaktadır.

> **🖥️ Çıktı**
>
> ```
>    *      *      *      *      
>   **    **    **    **    
>  ***  ***  ***  ***  
> ****************
> ```

**4. Baştaki boşluğu unutmak**

`puts ('*' * (2 * i) + ' ' * (2 * (n - i))) * n`

Tepeler sola yaslı yarım üçgenlere dönüşmektedir.

> **🖥️ Çıktı**
>
> ```
> **      **      **      **      
> ****    ****    ****    ****    
> ******  ******  ******  ******  
> ********************************
> ```

**5. Ara boşluğu `2 * (n - i)` yerine `n - i` almak**

`puts ' ' * (n - i) + ('*' * (2 * i) + ' ' * (n - i)) * n`

Tepeler birbirine yaklaşmakta, eşit aralıklı durmamaktadır.

> **🖥️ Çıktı**
>
> ```
>    **   **   **   **   
>   ****  ****  ****  ****  
>  ****** ****** ****** ****** 
> ********************************
> ```

**6. Tekrar sayısını sabit yazmak (`* 4`)**

`puts ' ' * (n - i) + ('*' * (2 * i) + ' ' * (2 * (n - i))) * 4`

`n = 4` için doğru görünmektedir. `n = 3` ile denendiğinde 3 yerine 4 tepe çizilmektedir (aşağıdaki çıktı `n = 3` içindir).

> **🖥️ Çıktı**
>
> ```
>   **    **    **    **    
>  ****  ****  ****  ****  
> ************************
> ```

**7. Sayacı 0'dan başlatmak**

`i = 0`

Başta boş bir satır yazılmaktadır.

> **🖥️ Çıktı**
>
> ```
>                                     
>    **      **      **      **      
>   ****    ****    ****    ****    
>  ******  ******  ******  ******  
> ********************************
> ```

**8. `<=` yerine `<` yazmak**

`while i < n`

Son satır eksik kalmaktadır.

> **🖥️ Çıktı**
>
> ```
>    **      **      **      **      
>   ****    ****    ****    ****    
>  ******  ******  ******  ******  
> ```

**9. `.to_i` unutmak**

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

**10. `i += 1` satırını unutmak**

`i` hep 1 kaldığı için döngü bitmemekte ve ilk satır durmadan yazılmaktadır. Programı **Ctrl + C** ile durdurmak gerekmektedir.

## B grubu ile karşılaştırma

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
