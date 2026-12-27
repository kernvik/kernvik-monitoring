# Первый запуск

На отдельной лабораторной Linux-VM с актуальным Docker Engine ≥ 28.0.0 и Compose v2 или новее. До 28.0.0 опубликованные на localhost порты могли быть доступны соседям в том же L2-сегменте ([Docker Docs](https://docs.docker.com/engine/network/port-publishing/)). Не используй Bridged и внешний проброс портов. Проверь на своей VM, что порт 3001 свободен и проект monitorbox не занят другой установкой. Из корня проекта:

```bash
docker version
docker compose version
docker compose -f deploy/compose.yaml config &&
docker compose -f deploy/compose.yaml pull &&
docker compose -f deploy/compose.yaml up -d --wait --wait-timeout 180 &&
docker compose -f deploy/compose.yaml ps &&
curl --noproxy "*" --max-time 15 -I http://127.0.0.1:3001/
```

Проверь, что в docker version сервер соответствует минимальной версии. `config` проверяет конфигурацию, `pull` загружает образ по закреплённому тегу версии, `up -d --wait` ждёт готовности контейнера, `ps` показывает его состояние. Ответ 302 с перенаправлением на настройку БД допустим при первом запуске; это проверка HTTP-доступности, не успешной авторизации. При ошибке запуска не продолжай проверку curl, сначала выясни причину. При необходимости запускайте Docker через `sudo` согласно локальной политике доступа.

Откройте `http://127.0.0.1:3001` на хосте. Для удалённого доступа используйте SSH-туннель с доверенной машины: `ssh -N -o ExitOnForwardFailure=yes -L 127.0.0.1:3001:127.0.0.1:3001 user@server` (подставьте свои значения). Сверьте отпечаток SSH-сервера по доверенному каналу, не отключайте проверку ключа хоста. Создайте уникальный пароль администратора. Не публикуйте порт 3001 в Интернет.

Журнал: `docker compose -f deploy/compose.yaml logs --tail 50`. Остановка без удаления данных: `docker compose -f deploy/compose.yaml down`. Не используйте `down -v` на рабочей установке: это удаляет том с данными. Храните том на локальной файловой системе с поддержкой POSIX-блокировок.

Источники: [установка Uptime Kuma](https://github.com/louislam/uptime-kuma/wiki/🔧-How-to-Install), [Docker Hub](https://hub.docker.com/r/louislam/uptime-kuma/tags), [релизы](https://github.com/louislam/uptime-kuma/releases).
