Делаем сервер на Debian 12.

### TFTP-сервер.

```Shell
[sudo] apt install tftpd-hpa
```

Папка: `/srv/tftp/`

Перезапустить сервер:

```
[sudo] systemctl restart tftpd-hpa
```

### Загрузчик.

```Shell
[sudo] grub-mknetdir \
  --net-directory=/srv/tftp/efi \
  --directory=/usr/lib/grub/x86_64-efi \
  --locales ru
```

```Shell
[sudo] grub-mkimage \
  --format=x86_64-efi \
  --prefix='(tftp,192.168.1.23)/efi/boot/grub' \
  --output=/srv/tftp/grub.efi \
  efinet tftp
```

### Меню (grub.cfg).

```Shell
[sudo] nano /srv/tftp/efi/boot/grub/grub.cfg
```

```Shell
menuentry 'Boot from next volume' {
  exit 1
}

menuentry 'UEFI Firmware Settings' {
  fwsetup
}

menuentry 'Reboot' {
  reboot
}

menuentry 'Shutdown' {
  halt
}
```

### Настройка Keenetic.

[CLI](http://192.168.1.1/a)

```
ip dhcp pool _WEBADMIN next-server 192.168.1.23
ip dhcp pool _WEBADMIN bootfile grub.efi
```

Ноутбук HP грузится, только если Network Boot Protocol <IPv4+IPv6 (UEFI)>
