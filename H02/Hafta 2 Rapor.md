\- Pixhawk (Donanım): Üstünde gerekli sensörler bulunan ve motorlara sinyal gönderen uçuş kartı.

\- PX4 (Yazılım): Uçuş kartları için açık kaynaklı otopilot yazılımıdır. Sensörlerden gelen verileri işleyerek aracın dengede kalmasını ve istenen yöne gitmesini sağlar.

\- MAVLink (Protokol): Araç ile yer istasyonu veya görev bilgisayarı arasında telemetri ve komutların iletilmesini sağlayan haberleşme protokolüdür.

\- QGroundControl (Yazılım): Bilgisayar üzerinden araca bağlanıp kalibrasyon, görev yükleme , veri takibi gibi görevleri sağlayan yer kontrol arayüzüdür.

\- MAVSDK (Kütüphane): Komutları MAVLinke çevirip iletilmesini sağlayan kütüphane.





|MOD|Ne Yapar|Gerek Konum Bilgisi + Kaynak|
|-|-|-|
|Ardupilot Loiter Mode:|Kumanda çubukları ortadayken aracı bulunduğu noktada ve irtifada sabit tutar. .Kumanda çubukları bırakılınca araç yavaşlayarak durur.|GPS + Pusula + Barometre + IMU gerekli. <br />https://ardupilot.org/copter/docs/loiter-mode.html|
|PX4 Position Mode:|Aynı şekilde çubukları bırakıldığında araç aynı nokta ve yönde sabit durur. Kollar bırakıldığında araç aktif fren yapar.|3B konum bilgisi (Gps şart değil) + Barometre + IMU.<br />https://docs.px4.io/main/en/flight\_modes\_mc/position|





&#x20;- Seçmeli Görev: Normalde çalışan takeoff ve position komutu GPS tam sağlanamamışken otopilot tarafından reddedilir. 

