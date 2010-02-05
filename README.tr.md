[English](README.md) | **Türkçe**

# Pidgin için Sohbet Botu

*5 Şubat 2010* · bot, dbus, pidgin, python, qt

---

Öncelerden yavaş yavaş python ile yazmaya başlamış olduğum bir proje olan botu pidgin'e dbus ile entegre etmiştim ve biraz geliştirmiştim, ufak tefek eksikler de olsa python'a yeni başlayanlar için hem dbus açısından hemde OOP açısından kaynak olabilir diye buraya eklemek istedim. Zaten 4-5 aydır sourceforge'da kendi başına duruyo :)

[http://sourceforge.net/projects/purple-bot](http://sourceforge.net/projects/purple-bot)

![bot_1](images/bot_1.png)

Ekran görüntüsü soldaki gibi ve pidgin'de o an çevirimiçi olan kişileri listeleyip onların arasından seçim yapılabilmesini sağlıyor. Altta botun kişi ile arasında geçen diyalogları listeleyen bi pencere var ve sağındaki start-stop butonları ile bot durdurulup başlatılabiliniyor. Kendi zeka düzenleyicisi ile botun zekasını kendinize göre düzenleyip, nelere hangi cevabları verebileceği belirlenebiliyor.

![bot_2](images/bot_2.png)

Bot ile herhangi bir kişi arasında geçen örnek diyaloglar yukarıdaki gibi.

![bot_3](images/bot_3.png)

Zeka düzenleyicisi de bu şekilde, sağdaki + ve - butonları ile ister cevap ister sorgu eklenilip çıkartılabiliyor, en üstteki "!random" sorgusu botun hafızasında geçerli sorgu olmadı zaman devreye girip random olarak altındaki cevaplardan birini veriyor.

Dosyaları ve kodu sourceforge'dan indirebileceğiniz gibi aşağıdaki linkten de indirebilirsiniz.  
`purplebot_v4.zip` (orijinal bağlantı artık çalışmıyor, dosya aranıyor)<!-- purplebot_v4.zip -->

---

*Bu yazı ilk olarak 5 Şubat 2010 tarihinde kişisel blogumda “Pidgin Purple Bot” başlığıyla yayımlandı, buraya sonradan taşındı. İlk commit'in tarihi yazının yayın tarihidir.*
