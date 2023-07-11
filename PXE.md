### 1. Нужен tftp-сервер.

`[sudo] apt install tftpd-hpa`

Папка: `/srv/tftp/`

***

Есть плагин для Open Media Vault.

### 2. Нужен PXE-загрузчик.

```
sudo grub-mknetdir --net-directory=/srv/tftp --locales ru
```

1. BIOS.

```
sudo grub-mkimage \
  --format=i386-pc-pxe \
  --prefix=/boot/grub \
  --output=/srv/tftp/grub.pxe \
  pxe tftp

--prefix='(tftp,192.168.1.23)' \
```

```
ip dhcp pool _WEBADMIN bootfile grub.pxe
```

***

```
[sudo] apt install grub-pc-bin

[sudo] grub-mknetdir \
  --net-directory=/srv/tftp \
  --subdir=/boot/grub \
  --directory=/usr/lib/grub/x86_64-efi \
  --locales ru

[sudo] grub-mkimage \
  --format=x86_64-efi \
  --prefix='(tftp,192.168.1.23)' \
  --output=/srv/tftp/grub.efi \
  efinet tftp

  --format=i386-pc-pxe \
  --config=/srv/tftp/grub.cfg \
  pxe

[sudo] grub-mkconfig \
  --output /srv/tftp/boot/grub/grub.cfg
```

### 3. Меню.

`/srv/tftp/grub.cfg`

```
set default=0
set timeout=60

menuentry 'EFI Firmware System Setup' $menuentry_id_option 'uefi-firmware' {
  fwsetup
}

menuentry 'Reboot' {
  reboot
}

menuentry 'Shutdown' {
  halt
}
```

### 4. Нужно настроить DHCP на Keenetic.

CLI: `http://192.168.1.1/a`

```
ip dhcp pool _WEBADMIN next-server 192.168.1.23
ip dhcp pool _WEBADMIN bootfile debian-installer/amd64/bootnetx64.efi
```

Ноутбук HP грузится только если Network Boot Protocol <IPv4+IPv6 (UEFI)>

***

Теоретически, опции 66 и 67 должны выглядеть так:

```
ip dhcp pool _WEBADMIN option 66 ascii 192.168.1.23
ip dhcp pool _WEBADMIN option 67 ascii debian-installer/amd64/bootnetx64.efi
```

Но ascii Keenetic отдаёт неправильно, с крякозябрами в конце строки. Нужно переводить в hex и добавлять в конце 00.

```
ip dhcp pool _WEBADMIN option 66 hex 3139322e3136382e312e323300
ip dhcp pool _WEBADMIN option 67 hex 64656269616e2d696e7374616c6c65722f616d6436342f626f6f746e65747836342e65666900
```
