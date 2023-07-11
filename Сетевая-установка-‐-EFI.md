### TFTP-сервер (Debian 12).

```
[sudo] apt install tftpd-hpa
```

Папка: `/srv/tftp/`

### Загрузчик.


```
[sudo] grub-mknetdir \
  --net-directory=/srv/tftp/efi \
  --directory=/usr/lib/grub/x86_64-efi \
  --locales ru
```

```
[sudo] grub-mkimage \
  --format=x86_64-efi \
  --prefix='(tftp,192.168.1.23)/efi/boot/grub' \
  --output=/srv/tftp/grub.efi \
  efinet tftp
```

### Меню (grub.cfg).

```
[sudo] nano /srv/tftp/efi/boot/grub/grub.cfg
```

```
menuentry 'UEFI Settings' {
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

CLI: `http://192.168.1.1/a`

```
ip dhcp pool _WEBADMIN next-server 192.168.1.23
ip dhcp pool _WEBADMIN bootfile grub.efi
```

Ноутбук HP грузится, только если Network Boot Protocol <IPv4+IPv6 (UEFI)>
