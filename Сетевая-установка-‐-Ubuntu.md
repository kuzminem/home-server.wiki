Debian 12.

HTTP не  получилось `http://192.168.1.23/images/ubuntu-22.04.2-desktop-amd64.iso`

NFS

```
sudo apt install nfs-kernel-server

sudo mkdir --parents /srv/nfs/images
sudo chown -R nobody:nogroup /srv/nfs
sudo nano /etc/exports
```

```
/srv/nfs 192.168.1.0/27(ro,fsid=0,no_subtree_check,all_squash)
```

```Shell
[sudo] grub-mknetdir \
  --net-directory=/srv/tftp/ubuntu \
  --directory=/usr/lib/grub/x86_64-efi \
  --locales ru
```

```Shell
[sudo] grub-mkimage \
  --format=x86_64-efi \
  --prefix='(tftp,192.168.1.23)/ubuntu/boot/grub' \
  --output=/srv/tftp/ubuntu.efi \
  efinet tftp
```

```
sudo nano /srv/tftp/ubuntu/boot/grub/grub.cfg
```

```Shell
menuentry 'Ubuntu 22' {
  insmod efi_gop
  insmod efinet
  insmod ext2
  insmod http
  insmod loopback

  set isofile='/images/ubuntu-22.04.2-desktop-amd64.iso'
  loopback loop (http,192.168.1.23)$isofile
  linux (loop)/casper/vmlinuz boot=casper ip=dhcp iso-scan/filename=$isofile
  initrd (loop)/casper/initrd
}
```

```Shell
ip dhcp pool _WEBADMIN next-server 192.168.1.23
ip dhcp pool _WEBADMIN bootfile ubuntu.efi
```
