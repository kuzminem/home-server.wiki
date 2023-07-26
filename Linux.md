### SSH.

Скопировать публичный ключ на сервер: `ssh-copy-id root@192.168.1.20`

### Подключить репозиторий Яндекс.

Отредактировать список репозиториев: `apt edit-sources`.

```Shell
deb http://mirror.yandex.ru/debian bookworm main contrib non-free-firmware
deb http://mirror.yandex.ru/debian bookworm-updates main contrib non-free-firmware
deb http://mirror.yandex.ru/debian-security bookworm-security main contrib non-free-firmware
```

```Shell
apt update
```

### Права на папки.

Посмотреть права: `ls -l /mnt/public`

Смена владельца: `chown -R root:root /mnt/public`

Дать права:
```Shell
chmod -R a-x /mnt/public
chmod -R a+rwX /mnt/public
```
### Ошибка с запуском docker.

Если ругается на apparmor, то

```Shell
apt install apparmor-utils
```
