### SSH.

Скопировать публичный ключ на сервер: `ssh-copy-id root@192.168.1.20`

### Подключить репозиторий Яндекс.

Отредактировать список репозиториев: `apt edit-sources`.

```
deb http://mirror.yandex.ru/debian stable main contrib non-free-firmware
deb http://mirror.yandex.ru/debian stable-updates main contrib non-free-firmware
deb http://mirror.yandex.ru/debian-security stable-security main contrib non-free-firmware
```

Или переписать:

```
echo 'deb http://mirror.yandex.ru/debian stable main contrib non-free-firmware
deb http://mirror.yandex.ru/debian stable-updates main contrib non-free-firmware
deb http://mirror.yandex.ru/debian-security stable-security main contrib non-free-firmware' > /etc/apt/sources.list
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
