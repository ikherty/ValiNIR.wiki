Для запуска видеопотока с дрона нам понадобится RPi Zero W, совместимая камера и флешка для образа.
Шаги для настройки:
1) Скачать _raspbian-stretch-lite_ образ с сайта https://www.raspberrypistarterkits.com/downloads/raspbian/.
2) Прошить образ на флешку RPi Zero W через RPi Imager(win way) или dd(linux way).
3) Поменять конфиг на флешке для подключения RPi к роутеру: 
в файле /etc/wpa_supplicant/wpa_supplicant.conf указать следующее содержимое:

` ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev`

 `update_config=1`

 `country=GB`

 `network={`

     `ssid=<<ИМЯ_ТОЧКИ_ДОСТУПА>>`

     `psk=passwd`

 `}`

4) Вернуть флешку в RPi, подать питание, дождаться загрузки системы и с наземной станции найти IP адрес RPi командой
> nmap -sn 192.168.1.0/24

_(для удобства) поменять хостнейм и пароль для упрощенного подключения по ssh:_
> sudo nano /etc/hosts
> sudo passwd pi

5) Для обмена данными между полетным контроллером и RPi в RPi устанавливается пакет ser2net и в конфигурационном файле _/etc/ser2net.conf_ добавляется строка, определяющая способ общения, в данном случае:
`2000:raw:0:/dev/ttyAMA0:115200 8DATABITS NONE 1STOPBIT`

Для работы с gstreamer необходимо установить следующие пакеты:
`$ sudo apt-get install libx264-dev libjpeg-dev libgstreamer1.0-dev  libgstreamer-plugins-base1.0-dev  libgstreamer-plugins-bad1.0-dev  gstreamer1.0-plugins-ugly gstreamer1.0-tools  gstreamer1.0-gl  gstreamer1.0-gtk3`

6) Для использования rpicamsrc(софт для захвата видеопотока с камеры RPi) необходимо собрать gst-rpicamsrc из репозитория https://github.com/thaytan/gst-rpicamsrc с помощью команд:
> git clone https://github.com/thaytan/gst-rpicamsrc

> cd gst-rpicamsrc

> make

> make install

Также необходимо включить камеру в конфигурации:
`$ raspi-config`
