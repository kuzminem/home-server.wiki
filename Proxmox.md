### Установка.

* Качаем образ: [ISO Images](https://www.proxmox.com/en/downloads/category/iso-images-pve).
* Делаем загрузочную флешку: [balenaEtcher](https://www.balena.io/etcher/).

После установки proxmox доступен по SSH и по web-интерфейсу на порту 8006.

Логин root, пароль &mdash; указанный при установке.

### Подключить репозиторий Яндекс.


Отредактировать список репозиториев: `apt edit-sources` (`nano /etc/apt/sources.list`).

```
deb http://mirror.yandex.ru/debian bullseye main
deb http://mirror.yandex.ru/debian bullseye-updates main
deb http://mirror.yandex.ru/debian-security bullseye-security main
```

### Папки.

Datacenter &mdash; proxmox &mdash; local (proxmox) &mdash; ISO Images.

Нужно делать как-то так: `qm importdisk 9000 focal-server-cloudimg-amd64.img local-lvm`

`/var/lib/vz/template/iso/` &mdash; образы гостевых систем.

Копирование образа:

1. Остановить OpenMediaVault.
2. Смонтировать диск: `mount UUID="3b84a32d-e677-4cb8-aa43-fe41c55862b9" /mnt/public`
3. `cp /mnt/public/public/ISO/Linux/Fedora-Workstation-Live-x86_64-38-1.6.iso /var/lib/vz/template/iso/`
4. `umount /mnt/public`
5. Запустить OpenMediaVault.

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
