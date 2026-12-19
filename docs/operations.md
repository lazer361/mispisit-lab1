# Запуск и обслуживание

## Развёртывание

На компьютере должны быть Git и Docker Desktop с командой `docker compose`. Выполните команды из каталога, где будет лежать проект:

```text
git clone -b lab7 https://github.com/lazer361/mispisit-lab1.git
cd mispisit-lab1
docker compose up -d
```

Откройте http://localhost:8080. Проверить состояние контейнеров можно командой `docker compose ps`, журнал приложения — `docker compose logs -f app`. Для обычной остановки выполните `docker compose down`; том базы сохранится.

## Обновление

Перед обновлением сохраните базу командой `docker compose run --rm backup` и скопируйте `backup/app.sql` на другой носитель. Затем получите изменения ветки и запустите опубликованный образ из Compose:

```text
git fetch origin
git checkout lab7
git pull --ff-only origin lab7
docker compose pull app
docker compose up -d
```

Опубликованные теги не перезаписываются. Чтобы вернуться к версии 0.0.6, укажите её тег в `docker-compose.yml`, затем выполните `docker compose pull app` и `docker compose up -d app`.

## Резервная копия и восстановление

Ручная копия PostgreSQL создаётся командой:

```text
docker compose run --rm backup
```

Результат находится в `backup/app.sql`. При повреждении базы остановите приложение, пересоздайте контейнер базы без удаления тома, восстановите копию и запустите сервисы:

```text
docker compose stop app
docker compose down
docker compose up -d db
docker compose run --rm restore
docker compose up -d
```

`restore` читает `backup/app.sql` и применяет SQL-команды из копии. Резервное копирование в проекте запускается вручную; копию нужно отдельно перенести с компьютера, где работает система.

## План восстановления после сбоя

| Сбой | Как заметить | Действия | Оценка времени | Возможная потеря |
|---|---|---|---:|---|
| Приложение не отвечает | Страница не открывается, `docker compose ps` показывает остановленный `app` | Выполнить `docker compose up -d app`, затем проверить `docker compose logs --tail=50 app` | 5 минут | Нет, если база доступна |
| База повреждена | В списке ошибка или `app` сообщает об ошибке подключения | Остановить приложение; выполнить `docker compose down`, `docker compose up -d db`, `docker compose run --rm restore`, `docker compose up -d` | 15 минут | Изменения после последней копии |
| Неудачное обновление | После обновления страница не открывается | Поменять тег приложения на `0.0.6`, выполнить `docker compose pull app` и `docker compose up -d app`; если проблема в базе — восстановить копию | 10 минут | Изменения после последней копии при восстановлении |
| Потерян компьютер с системой | Docker и файлы проекта недоступны | Установить Docker Desktop, клонировать `lab7`, положить внешнюю копию в `backup/app.sql`, запустить `docker compose up -d db`, выполнить `docker compose run --rm restore`, затем `docker compose up -d` | 30 минут | Данные после последней копии, сохранённой отдельно |

Время указано для небольшого учебного набора данных. Копия, оставленная только в папке `backup` на потерянном компьютере, для восстановления не подойдёт.
