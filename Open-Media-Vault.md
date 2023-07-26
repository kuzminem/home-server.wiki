### Установка.

Делаем машину с `SeaBIOS`, потому что для `OVMF (UEFI)` нужен Secure Boot, а у OMV его нет.

[Образ](https://sourceforge.net/projects/openmediavault/files/latest/download).

### Репозитории.

```Shell
apt edit-sources
```

```Shell
deb http://mirror.yandex.ru/debian/ bullseye main
deb http://mirror.yandex.ru/debian/ bullseye-updates main contrib non-free
deb http://mirror.yandex.ru/debian-security bullseye-security main contrib non-free
```

```Shell
nano /etc/apt/sources.list.d/openmediavault-kernel-backports.list
```

```Shell
# deb https://deb.debian.org/debian bullseye-backports main contrib non-free
```

```Shell
apt update
```

### OMV-Extras.

```Shell
wget -O - https://github.com/OpenMediaVault-Plugin-Developers/packages/raw/master/install | bash
```

```Shell
rm openmediavault-omvextrasorg_latest_all6.deb
```

System - omv-extras

[ v ] Docker repo

* Disable backports
* apt clean

### Плагины.

1. Compose
1. MiniDLNA
2. Reset Permissions

Плагины появляются в Services.

### Диск.

```Shell
qm set 121 -scsi1 /dev/disk/by-id/ata-ST4000DX001-1CE168_Z300ZGBC
```

### Создать шару.

Storage - File Systems

Storage - Shared Folders

Services - SMB/CIFS

### Docker.

Services - Compose - Settings - Reinstall Docker
