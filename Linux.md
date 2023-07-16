### SSH.

Скопировать публичный ключ на сервер: `ssh-copy-id root@192.168.1.20`

### Подключить репозиторий Яндекс.

Отредактировать список репозиториев: `[sudo] apt edit-sources` (`[sudo] nano /etc/apt/sources.list`).

```
deb http://mirror.yandex.ru/debian bookworm main non-free-firmware
deb http://mirror.yandex.ru/debian bookworm-updates main non-free-firmware
deb http://mirror.yandex.ru/debian-security bookworm-security main non-free-firmware
```

Или переписать:

```
echo 'deb http://mirror.yandex.ru/debian bookworm main non-free-firmware
deb http://mirror.yandex.ru/debian bookworm-updates main non-free-firmware
deb http://mirror.yandex.ru/debian-security bookworm-security main non-free-firmware' > /etc/apt/sources.list
```

`[sudo] apt update`

### Права на папки.

Посмотреть права: `ls -l /mnt/public`

Смена владельца: `chown -R root:root /mnt/public`

Дать права:
```
chmod -R a-x /mnt/public
chmod -R a+rwX /mnt/public
```
