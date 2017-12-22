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

Konfiguracja jądra z zapamiętaniem starej wersji:
`make linux-update-config`
 

informacje o urządzeniach w systemie (device tree):
`/sys/firmware/devicetree/base/soc`
