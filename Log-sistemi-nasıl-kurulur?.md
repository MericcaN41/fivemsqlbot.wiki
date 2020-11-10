* XAMPP'dan **MySQL** --> **Config**'e tıklayarak **my.ini** dosyasını açıyoruz.

![a](https://i.imgur.com/imYEnfx.png)

* Açılan metin belgesine **CTRL + F** tuşlarına basıp **log-bin=mysql-bin** değerini aratıyoruz.
* Çıkan ilk sonucun başında **#** varsa kaldırıyoruz ve 1 alt satırına **binlog_format=row** değerini ekliyoruz. Son hali ekran görüntüsündeki gibi olmalıdır.

![b](https://i.imgur.com/Eke3jJx.png)

* Bu, botun database'i loglamasına izin verecektir.
* Daha sonra discord webhookları oluşturup URL'lerini **config.json**'a girdikten sonra log sistemi hazır olacaktır !