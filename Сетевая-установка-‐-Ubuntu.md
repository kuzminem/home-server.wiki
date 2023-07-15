Debian 12.

Качаем образ:

```Shell
wget https://mirror.yandex.ru/ubuntu-releases/22.04.2/ubuntu-22.04.2-desktop-amd64.iso

[sudo] mkdir /mnt/ubuntu-iso
[sudo] mount -o loop /home/eugene/ubuntu-22.04.2-desktop-amd64.iso /srv/tftp/ubuntu

[sudo] grub-mkimage \
  --format=x86_64-efi \
  --prefix='(tftp,192.168.1.23)/ubuntu/boot/grub' \
  --output=/srv/tftp/ubuntu.efi \
  efinet tftp
```

```Shell
ip dhcp pool _WEBADMIN next-server 192.168.1.23
ip dhcp pool _WEBADMIN bootfile ubuntu.efi
```

Gallium 0.4 on AMD ARUBA
