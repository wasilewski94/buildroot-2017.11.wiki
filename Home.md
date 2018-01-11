Welcome to the buildroot_rpi3 wiki!

wgrywanie na kartę sd:
`sudo dd if=output/images/sdcard.img of=/dev/sdb`
należy potem pamiętać o komendzie:
`sudo sync`
Bywa tak, że zapis nie zostaje ukończony po skończeniu pracy komendy dd.

połączenie z buildrootem przez ssh:
zmiana w pliku /etc/ssh/sshd_config:

#PermitRootLogin prohibit-password
PermitRootLogin yes

https://raspberrypi.stackexchange.com/questions/41568/how-to-connect-and-use-ssh-without-a-screen-using-buildroot

kompilacja overlaya w buildroot'cie
/home/krzysztof/buildroot-2017.11/output/host/bin/dtc -@ -I dts -O dtb  dt_kw_adc.dts > dt_kw_adc.dto 

Konfiguracja jądra z zapamiętaniem starej wersji:
`make linux-update-config`
 

informacje o urządzeniach w systemie (device tree):
`/sys/firmware/devicetree/base/soc`

aby dt overlay był kompilowany razem z jądrem i dodany do katalogu /boot/overlays:

http://www.jumpnowtek.com/rpi/Compiling-Raspberry-Pi-Overlays-with-Buildroot.html
 
Eclipse Buildroot Pugin:
https://github.com/mbats/eclipse-buildroot-bundle/wiki/Tutorial-:-How-to-debug-a-remote-application-%3F
 
