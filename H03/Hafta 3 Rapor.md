\-  Kurulum Yöntemi: WSL2

\-  Nedeni: Windows'ta kullanım kolaylığı ve harici SSD ayırmama.



||    Sürüm|
|-|-|
|Ubuntu|22.04.5 LTS|
|Gazebo|Gazebo Sim, version 8.16.0|
|PX4|v1.18.0-beta1-2012-g8aaeab4299|





\-  Çalıştırılan Son Başlatma Komutu: cd \~/PX4-Autopilot \&\& make px4\_sitl gz\_x500



\-  Karşılaşılan Problem: Yer Kontrol İstasyonu açık olmadığı için 'Preflight Fail: No connection to the GCS' hatası ile take off reddi

\-  Çözümü: Terminalde 'param set-default NAV\_DLL\_ACT 0' GCS zorunluluğu kaldırma

&#x20;

\-  Komut Sırası: 1- wsl  2- cd \~/PX4-Autopilot  3- make px4\_sitl gz\_x500

