Debian 12.

Качаем образ:

```Shell
wget https://mirror.yandex.ru/ubuntu-releases/22.04.2/ubuntu-22.04.2-desktop-amd64.iso

sudo mkdir /mnt/ubuntu-iso
sudo mount -o loop /home/eugene/ubuntu-22.04.2-desktop-amd64.iso /mnt/ubuntu-iso

sudo ln -s /mnt/ubuntu-iso /srv/tftp/ubuntu
```

`/srv/tftp/ubuntu/EFI/boot/bootx64.efi (grubx64.efi)`

```Shell
ip dhcp pool _WEBADMIN next-server 192.168.1.23
ip dhcp pool _WEBADMIN bootfile ubuntu/EFI/boot/bootx64.efi
```
