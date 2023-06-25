### SSH.

Скопировать публичный ключ на сервер: `ssh-copy-id root@192.168.1.20`

### Подключить репозиторий Яндекс.

Отредактировать список репозиториев: `[sudo] apt edit-sources` (`[sudo] nano /etc/apt/sources.list`).

```
deb http://mirror.yandex.ru/debian bookworm main
deb http://mirror.yandex.ru/debian bookworm-updates main
deb http://mirror.yandex.ru/debian-security bookworm-security main
```

Отключаем ругань про "non-free-firmware": `[sudo] nano /etc/apt/apt.conf.d/no-bookworm-firmware.conf`

```
APT::Get::Update::SourceListWarnings::NonFreeFirmware "false";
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

### Управление правами ACL (Access Control List).

Установка: `apt install acl`

Посмотреть права ACL: `getfacl /mnt/public`

Удалить права ACL: `setfacl -b /mnt/public/APP`
