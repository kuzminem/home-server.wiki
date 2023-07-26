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
