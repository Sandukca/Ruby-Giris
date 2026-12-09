# Ruby Uygulama Sınavı: A Grubu

**Süre:** 75 dakika · **Puan:** 100

Programınızı `main.rb` dosyasına yazınız ve terminalden çalıştırınız. Programınızı yalnızca verilen örneklerle değil, kendi seçtiğiniz değerlerle de deneyiniz.

**Bu sayfadaki kutular**

Sayfadaki her kutunun üstünde, o kutunun nereye yazılacağını gösteren bir başlık bulunmaktadır:

| Kutu başlığı | Ne yapılmalı |
| --- | --- |
| ⌨️ **Terminal** | Komutu terminale yazınız ve Enter'a basınız. |
| 📄 **main.rb** | Kodu VS Code'da `main.rb` dosyasına yazınız ve **Ctrl + S** ile kaydediniz. Bu kod terminale yazılmaz. |
| 🖥️ **Çıktı** | Programın ekrana yazdığı sonuçtur. Kendi programınızın çıktısıyla karşılaştırınız. |

---

## Programı oluşturma ve çalıştırma

Masaüstünde bir klasör açıp içinde `main.rb` dosyasını oluşturunuz:

> **⌨️ Terminal**
>
> ```bash
> cd /mnt/c/Users/vagrant/Desktop   # okul bilgisayarında masaüstüne gitmektedir
> mkdir Hafta8                      # Hafta8 adında bir klasör oluşturmaktadır
> cd Hafta8                         # Hafta8 klasörüne girmektedir
> touch main.rb                     # boş bir main.rb dosyası oluşturmaktadır
> code main.rb                      # main.rb dosyasını VS Code editöründe açmaktadır
> ```

Programınızı iki şekilde çalıştırabilirsiniz:

> **⌨️ Terminal**
>
> ```bash
> ruby main.rb            # program, sayıyı yazıp Enter'a basmanızı beklemektedir
> echo "4" | ruby main.rb # 4 sayısı programa doğrudan verilmektedir
> ```

---

## Soru: Yan yana tepeler

Kullanıcıdan bir tam sayı (`n`) okuyunuz. `*` karakterleriyle çizilmiş, **`n` satır yüksekliğindeki tepeden `n` tanesini yan yana** ekrana yazdırınız.

`n` sayısı hem bir tepenin yüksekliği (satır sayısı) hem de yan yana dizilecek tepe sayısıdır.

**Kurallar**

- Sayıyı `gets.to_i` ile okuyunuz.
- Programda **tek bir `while` döngüsü** kullanınız.
- Ekrana yalnızca şekli yazdırınız. "Bir sayı giriniz" gibi bir mesaj yazdırmayınız.
- Negatif değer girilme ihtimalini düşünmeyiniz. `n` her zaman 1 ile 50 arasında bir tam sayıdır.
- Satır sonundaki boşluklar önemli değildir.

**Şekli tanıyalım**

Her tepe `2 × n` karakter genişliğinde bir alana çizilmektedir. Tepenin `i`. satırında `2 × i` yıldız bulunmaktadır ve yıldızlar alanın tam ortasındadır. Yıldızların solunda ve sağında eşit sayıda boşluk vardır. Aşağıda `n = 4` için boşluklar `░` ile gösterilmiştir:

```
░░░**░░░░░░**░░░░░░**░░░░░░**░░░
░░****░░░░****░░░░****░░░░****░░
░******░░******░░******░░******░
********************************
```

Son satırda tepelerin arasında boşluk kalmadığı için yıldızlar birleşmektedir.

---

## Örnekler

**n = 1**

> **⌨️ Terminal**
>
> ```bash
> echo "1" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
> **
> ```

**n = 2**

> **⌨️ Terminal**
>
> ```bash
> echo "2" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
>  **  **  
> ********
> ```

**n = 3**

> **⌨️ Terminal**
>
> ```bash
> echo "3" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
>   **    **    **    
>  ****  ****  ****  
> ******************
> ```

**n = 4**

> **⌨️ Terminal**
>
> ```bash
> echo "4" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
>    **      **      **      **      
>   ****    ****    ****    ****    
>  ******  ******  ******  ******  
> ********************************
> ```

**n = 5**

> **⌨️ Terminal**
>
> ```bash
> echo "5" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
>     **        **        **        **        **        
>    ****      ****      ****      ****      ****      
>   ******    ******    ******    ******    ******    
>  ********  ********  ********  ********  ********  
> **************************************************
> ```

**n = 7**

> **⌨️ Terminal**
>
> ```bash
> echo "7" | ruby main.rb
> ```

> **🖥️ Çıktı**
>
> ```
>       **            **            **            **            **            **            **            
>      ****          ****          ****          ****          ****          ****          ****          
>     ******        ******        ******        ******        ******        ******        ******        
>    ********      ********      ********      ********      ********      ********      ********      
>   **********    **********    **********    **********    **********    **********    **********    
>  ************  ************  ************  ************  ************  ************  ************  
> **************************************************************************************************
> ```

---

## Programınızı kontrol ediniz

- `n = 1` için yalnızca `**` yazılmalıdır.
- Çıktıda tam olarak `n` satır bulunmalıdır. Başta ya da sonda boş satır olmamalıdır.
- Son satırda `2 × n × n` tane yıldız bulunmalıdır. Örneğin `n = 5` için 50 yıldız.
- Tepelerin sivri uçları (ilk satırdaki `**` grupları) birbirinden eşit uzaklıkta olmalıdır.
- Programınızı en az bir de büyük değerle (örneğin `echo "12" | ruby main.rb`) deneyiniz.
