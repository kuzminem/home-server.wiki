Делаем сервер на Debian 12.

### TFTP-сервер.

```
[sudo] apt install tftpd-hpa
```

Папка: `/srv/tftp/`

### HTTP-сервер (Apache).

```
[sudo] mkdir /var/www/html/images
```

Копируем нужные образы в `/var/www/html/images`, они будут доступны так: `http://192.168.1.23/images/gparted-live-1.5.0-1-amd64.iso`

### Загрузчик.

`grub-mknetdir: ошибка: /usr/lib/grub/i386-pc/modinfo.sh не существует. Укажите --target или --directory.`

```
[sudo] apt install grub-pc-bin
```

```
[sudo] grub-mknetdir \
  --net-directory=/srv/tftp/pxe \
  --directory=/usr/lib/grub/i386-pc \
  --locales ru
```

```
[sudo] grub-mkimage \
  --format=i386-pc-pxe \
  --prefix='(tftp,192.168.1.23)/pxe/boot/grub' \
  --output=/srv/tftp/grub.pxe \
  http pxe tftp
```

### Меню (grub.cfg).

```
[sudo] nano /srv/tftp/pxe/boot/grub/grub.cfg
```

```
set default=0
set timeout=60

menuentry 'Normal boot' {

}

menuentry 'Install Fedora Linux (Classic)' --class fedora --class gnu-linux --class gnu --class os {
  linux16 fedora-x86_64/vmlinuz inst.repo=http://dl.fedoraproject.org/pub/fedora/linux/releases/35/Everything/x86_64/os/ inst.stage2=http://dl.fedoraproject.org/pub/fedora/linux/releases/35/Everything/x86_64/os/ ip=dhcp
  initrd16 fedora-x86_64/initrd.img
}

menuentry 'Install Proxmox VE (Console)' --class debian --class gnu-linux --class gnu --class os {
	linux	/boot/linux26 ro ramdisk_size=16777216 rw quiet splash=silent proxtui
	initrd	/boot/initrd.img
}

menuentry 'Proxmox 8' {

}

menuentry 'Windows Server 2012 R2' {

}

menuentry 'GParted' {
  set isofile='http://192.168.1.23/images/gparted-live-1.5.0-1-amd64.iso'
  loopback loop $isofile
  linux (loop)/live/vmlinuz boot=live config union=overlay username=user components noswap noeject vga=788 ip= net.ifnames=0 toram=filesystem.squashfs findiso=$isofile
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
