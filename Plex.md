### Сборка докер-контейнера Plex для [Open Media Vault](https://github.com/kuzminem/home-server/wiki/Open-Media-Vault).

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
      - /srv/dev-disk-by-uuid-1a192a26-3a0a-4bc6-8b4c-c4c01f8a1208/Plex:/mnt/plex
```
В папке с файлом выполнить команду `docker compose create`

### Настройка.

`http://192.168.1.21:32400/manage`

`/mnt/plex`