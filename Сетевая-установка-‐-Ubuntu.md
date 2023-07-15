Debian 12.

`http://192.168.1.23/images/ubuntu-22.04.2-desktop-amd64.iso`

```Shell
[sudo] grub-mknetdir \
  --net-directory=/srv/tftp/ubuntu \
  --directory=/usr/lib/grub/x86_64-efi \
  --locales ru
```

```Shell
sudo grub-mkimage \
  --format=x86_64-efi \
  --prefix='(tftp,192.168.1.23)/ubuntu/boot/grub' \
  --output=/srv/tftp/ubuntu.efi \
  efinet tftp
```

```
sudo nano /srv/tftp/ubuntu/boot/grub/grub.cfg
```

```Shell
menuentry "Ubuntu" {
  insmod loopback
  insmod http
  set isofile=/images/ubuntu-22.04.2-desktop-amd64.iso
  loopback loop (http,192.168.1.23)$isofile
  linux (loop)/casper/vmlinuz boot=casper iso-scan/filename=$isofile
  initrd (loop)/casper/initrd
}
```

```Shell
ip dhcp pool _WEBADMIN next-server 192.168.1.23
ip dhcp pool _WEBADMIN bootfile ubuntu.efi
```
