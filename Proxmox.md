### Установка.

Качаем [образ](https://www.proxmox.com/en/downloads/category/iso-images-pve), записываем в режиме DD, втыкаем в USB 2.0.

После установки proxmox доступен по SSH и по web-интерфейсу на порту 8006.

Логин root, пароль &mdash; указанный при установке.

### Репозитории.

`apt edit-sources`

```
deb http://mirror.yandex.ru/debian bookworm main contrib non-free-firmware
deb http://mirror.yandex.ru/debian bookworm-updates main contrib non-free-firmware
deb http://mirror.yandex.ru/debian-security bookworm-security main contrib non-free-firmware
deb http://download.proxmox.com/debian/pve bookworm pve-no-subscription
```

### Папки.

Datacenter &mdash; proxmox &mdash; local (proxmox) &mdash; ISO Images.

`/var/lib/vz/template/iso/` &mdash; образы гостевых систем.

Копирование образа:

1. Остановить OpenMediaVault.
2. Смонтировать диск: `mount UUID="3b84a32d-e677-4cb8-aa43-fe41c55862b9" /mnt/public`
3. `cp /mnt/public/public/ISO/Linux/Fedora-Workstation-Live-x86_64-38-1.6.iso /var/lib/vz/template/iso/`
4. `umount /mnt/public`
5. Запустить OpenMediaVault.

### Параметры виртуальных машин.

| Параметр          | UEFI                                 | BIOS                                 |
|-------------------|--------------------------------------|--------------------------------------|
| BIOS              | OVMF (UEFI)                          | Default (SeaBIOS)                    |
| Display           | VirtIO-GPU (virtio,memory=4)         | Standard VGA (std,memory=4)          |
| Machine           | q35                                  | q35                                  |
| SCSI Controller   | VirtIO SCSI single                   | VirtIO SCSI single                   |
| Hard Disk (scsi0) | backup=0,discard=on,iothread=1,ssd=1 | backup=0,discard=on,iothread=1,ssd=1 |
| EFI Disk          | Add                                  | Remove                               |

### Создать машину.

```
qm create 903
-name test-name
-ostype l26
-cdrom local:iso/debian-12.1.0-amd64-DVD-1.iso,media=cdrom,size=3900480K
-machine q35
-bios ovmf
-efidisk0: local-lvm:vm-903-disk-0,efitype=4m,pre-enrolled-keys=1,size=4M
-vga virtio,memory=4
-scsihw virtio-scsi-single
-agent 1
-scsi0 local-lvm:vm-903-disk-1,backup=0,discard=on,iothread=1,size=16G,ssd=1
-sockets 1
-cores 4
-cpu host
-numa 0
-memory 8192
-balloon 4096
-net0 virtio=CE:34:AB:77:B7:D2,bridge=vmbr0,firewall=1
-boot order=ide2;scsi0
-hotplug 0
-tablet 0
```

### Пробросить диск в виртуальную машину.

`ls -l /dev/disk/by-id/`

`qm set 100 -scsi1 /dev/disk/by-id/ata-ST4000DX001-1CE168_Z300ZGBC`

`qm set 200 -scsi1 /dev/disk/by-id/usb-ST320005_42AS_98765432100C-0:0`

### Выключить виртуальную машину.

`qm stop 100`

### Подключить жёсткий диск.

Делаем `lsblk`. Видим, что нам нужен `sdb1`. Делаем `blkid /dev/sdb1`, видим нужный UUID.

Отредактировать список автоматически монтируемых дисков: `nano /etc/fstab`

Пример:
```
UUID=1a192a26-3a0a-4bc6-8b4c-c4c01f8a1208 /mnt/public ext4 nodev,noexec 0 2
```

Смонтировать диски, указанные в fstab: `mount -a`
