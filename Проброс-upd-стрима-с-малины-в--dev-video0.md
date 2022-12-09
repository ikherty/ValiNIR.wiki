Предварительно нужно установить пакеты:
ground station (далее gs):
модуль ядра для виртуальной камеры:
`sudo apt install v4l2loopback-dkms`
`sudo modprobe v4l2loopback`

gs + rpi:

`sudo apt install gstreamer1.0`

Запуск видеопотока:
rpi:

`libcamera-vid -t 0 -n --inline -o - | gst-launch-1.0 fdsrc fd=0 ! udpsink host=192.168.101.7 port=5000 sync=false`

gs:

`gst-launch-1.0 udpsrc port=5000 ! decodebin ! videoconvert ! v4l2sink device=/dev/video0`

https://www.raspberrypi.com/documentation/computers/camera_software.html#using-gstreamer