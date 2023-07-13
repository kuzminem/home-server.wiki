Делаем сервер на Debian 12.

### TFTP-сервер.

```Shell
[sudo] apt install tftpd-hpa
```

Папка: `/srv/tftp/`

### HTTP-сервер (Apache).

```Shell
[sudo] mkdir /var/www/html/images
```

Копируем нужные образы в `/var/www/html/images`, они будут доступны так: `http://192.168.1.23/images/gparted-live-1.5.0-1-amd64.iso`

### Загрузчик.

`grub-mknetdir: ошибка: /usr/lib/grub/i386-pc/modinfo.sh не существует. Укажите --target или --directory.`

```Shell
[sudo] apt install grub-pc-bin
```

```Shell
[sudo] grub-mknetdir \
  --net-directory=/srv/tftp/pxe \
  --directory=/usr/lib/grub/i386-pc \
  --locales ru
```

```Shell
[sudo] grub-mkimage \
  --format=i386-pc-pxe \
  --prefix='(tftp,192.168.1.23)/pxe/boot/grub' \
  --output=/srv/tftp/grub.pxe \
  pxe tftp
```

### Меню (grub.cfg).

```Shell
[sudo] nano /srv/tftp/pxe/boot/grub/grub.cfg
```

```Shell
# menuentry 'Normal boot' {}

# menuentry 'Windows Server 2012 R2' {}

menuentry 'Install Proxmox VE (Console)' --class debian --class gnu-linux --class gnu --class os {
  linux /boot/linux26 ro ramdisk_size=16777216 rw quiet splash=silent proxtui
  initrd /boot/initrd.img
}

menuentry 'GParted' {
  insmod http
  set isofile='/images/gparted-live-1.5.0-1-amd64.iso'
  loopback loop (http,192.168.1.23)$isofile
  linux (loop)/live/vmlinuz boot=live config union=aufs noswap noprompt ip=frommedia toram=filesystem.squashfs findiso=${isofile}
  initrd (loop)/live/initrd.img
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
ip dhcp pool _WEBADMIN bootfile grub.pxe
```
