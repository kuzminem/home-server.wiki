### SSH.

Скопировать публичный ключ на сервер: `ssh-copy-id root@192.168.1.21`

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
