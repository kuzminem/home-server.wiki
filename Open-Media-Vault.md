### Установка.

Устанавливаем в Proxmox. Вариантов два:

1. Качаем [образ](https://sourceforge.net/projects/openmediavault/files/latest/download) и выкладываем в [папку](https://github.com/kuzminem/home-server/wiki/Proxmox#%D0%BF%D0%B0%D0%BF%D0%BA%D0%B8) `/var/lib/vz/template/iso/`
2. Указываем путь к образу `https://sourceforge.net/projects/openmediavault/files/6.0.24` `openmediavault_6.0.24-amd64.iso`

### Подключить репозиторий Яндекс.

Отредактировать список репозиториев: `apt edit-sources` (`nano /etc/apt/sources.list`).

```
deb http://mirror.yandex.ru/debian bullseye main
deb http://mirror.yandex.ru/debian bullseye-updates main
deb http://mirror.yandex.ru/debian-security bullseye-security main
```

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
