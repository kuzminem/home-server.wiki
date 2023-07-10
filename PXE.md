### 1. Нужен tftp-сервер.

`[sudo] apt install tftpd-hpa`

Папка: `/srv/tftp/`

***

Есть плагин для Open Media Vault.

### 2. Нужен PXE-загрузчик.

```
[sudo] apt install grub-pc-bin

[sudo] grub-mknetdir --locales ru --net-directory=/srv/tftp

[sudo] grub-mkconfig --output /srv/tftp/boot/grub.cfg

[sudo] grub-mkimage --format=i386-pc-pxe \
    --prefix=/boot/grub \
    --config=/srv/tftp/boot/grub.cfg \
    --output=/srv/tftp/boot/test.boot
```

***

```
wget https://deb.debian.org/debian/dists/bookworm/main/installer-amd64/current/images/netboot/netboot.tar.gz
sudo tar -C /srv/tftp -xzf netboot.tar.gz
```

### 3. Нужно настроить DHCP на Keenetic.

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
