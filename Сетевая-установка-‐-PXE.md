### 1. TFTP-сервер.

### 2. Загрузчик.

```
[sudo] grub-mknetdir \
  --net-directory=/srv/tftp/pxe \
  --directory=/usr/lib/grub/i386-pc \
  --locales ru

[sudo] grub-mkimage \
  --format=i386-pc-pxe \
  --prefix='(tftp,192.168.1.23)/pxe/boot/grub' \
  --output=/srv/tftp/grub.pxe \
  pxe tftp
```

### 3. Меню (grub.cfg).

`/srv/tftp/pxe/boot/grub/grub.cfg`

```
set default=0
set timeout=60

menuentry 'Proxmox 8' {

}

menuentry 'Windows Server 2012 R2' {

}

menuentry 'Reboot' {
  reboot
}

menuentry 'Shutdown' {
  halt
}
```

### 4. Настройка Keenetic.

CLI: `http://192.168.1.1/a`

```
ip dhcp pool _WEBADMIN next-server 192.168.1.23
ip dhcp pool _WEBADMIN bootfile grub.pxe
```
