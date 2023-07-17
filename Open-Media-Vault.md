### Установка.

Устанавливаем в Proxmox. Вариантов два:

1. Качаем [образ](https://sourceforge.net/projects/openmediavault/files/latest/download) и выкладываем в [папку](https://github.com/kuzminem/home-server/wiki/Proxmox#%D0%BF%D0%B0%D0%BF%D0%BA%D0%B8) `/var/lib/vz/template/iso/`
2. Указываем путь к образу `https://sourceforge.net/projects/openmediavault/files/6.0.24` `openmediavault_6.0.24-amd64.iso`

Машина:

```
boot: order=scsi0
cores: 4
hotplug: 0
machine: q35
memory: 10240
meta: creation-qemu=7.2.0,ctime=1687535462
name: pxe-server
net0: virtio=96:CB:3F:A4:75:96,bridge=vmbr0,firewall=1
numa: 0
ostype: l26
scsi0: local-lvm:vm-202-disk-0,backup=0,discard=on,iothread=1,size=16G,ssd=1
scsihw: virtio-scsi-single
smbios1: uuid=b4817d7d-3006-4512-84eb-c82e332eb5d9
sockets: 1
tablet: 0
vga: std,memory=4
```

[Подключить репозиторий Яндекс](https://github.com/kuzminem/home-server/wiki/Linux#%D0%BF%D0%BE%D0%B4%D0%BA%D0%BB%D1%8E%D1%87%D0%B8%D1%82%D1%8C-%D1%80%D0%B5%D0%BF%D0%BE%D0%B7%D0%B8%D1%82%D0%BE%D1%80%D0%B8%D0%B9-%D1%8F%D0%BD%D0%B4%D0%B5%D0%BA%D1%81).

Закомментить единственную строку в `nano /etc/apt/sources.list.d/openmediavault-kernel-backports.list`

Установить extras: `wget -O - https://github.com/OpenMediaVault-Plugin-Developers/packages/raw/master/install | bash`

Удалить deb-пакет из домашней папки root: `rm openmediavault-omvextrasorg_latest_all6.deb`

System - omv-extras
* Settings - [ ] Backports
* apt clean

Выключить vault.
Удалить cdrom, отредактировать порядок загрузки.
Включить.

### Плагины.
Плагины появляются в Services.
1. MiniDLNA
2. Reset Permissions

Обновиться.

### Создать шару.

Storage - File Systems

Storage - Shared Folders

Services - SMB/CIFS

### Portainer.

System - omv-extras
* Portainer - Install

### Ошибка с запуском docker.

Если ругается на apparmor, то
```
apt install apparmor-utils
```
