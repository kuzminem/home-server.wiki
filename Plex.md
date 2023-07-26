### Сборка докер-контейнера Plex для [Open Media Vault](https://github.com/kuzminem/home-server/wiki/Open-Media-Vault).

volumes можно посмотреть в Open Media Vault - Storage - Shared Folders.

Файл docker-compose.yml.

```yml
version: "2.1"

services:

  plex:
    image: lscr.io/linuxserver/plex:latest
    container_name: plex
    hostname: plex
    network_mode: host
    restart: unless-stopped
    environment:
      - PUID=1000
      - PGID=1000
      - VERSION=docker
      - TZ=Europe/Moscow
    volumes:
      - /srv/dev-disk-by-uuid-3b84a32d-e677-4cb8-aa43-fe41c55862b9/public/Plex:/mnt/plex
```

В папке с файлом выполнить команду `docker compose create`

### Настройка.

Настройку "при первом запуске" сделать здесь: `http://192.168.1.21:32400/manage`

Библиотеки искать здесь: `/mnt/plex`
