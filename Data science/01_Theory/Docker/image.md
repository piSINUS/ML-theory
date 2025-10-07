
## 🐳 Работа с образами (images)

| Команда                         | Описание                                          |
| ------------------------------- | ------------------------------------------------- |
| `docker pull <image>`           | Скачивает образ из Docker Hub                     |
| `docker images`                 | Показывает список загруженных образов             |
| `docker rmi <image>`            | Удаляет образ                                     |
| `docker build -t <name> .`      | Собирает образ из Dockerfile в текущей директории |
| `docker tag <image> <name:tag>` | Присваивает тег образу                            |
Потом объяснить!!! grep -i FROM /root/webapp-rockets/Dockerfile

```sh
$ cd /root/webapp-rockets/
$ pwd
/root/webapp-rockets
```

Теперь запусти команду `docker build` внутри этой директории :-  

```sh
$ docker build -t webapp-rockets . 
```

**ВНИМАНИЕ:** В конце команды мы используем "." (точку) - символ, который обозначает текущую директорию, поэтому нам нужно запускать эту команду из каталога, в котором находится `Dockerfile`.

docker run -d -p 30082:8080 webapp-rockets

docker build -t webapp-rockets:lite . обрезание

После получения имени или id, запусти команду `docker inspect container-name/container-id` и посмотри значения в `Env`.

Запусти команду, чтобы получить поля env из команды проверки: docker inspect <container-name> | grep -A 10 Env


Исправь container-name под свой случай.

Разверни экземпляр базы mysql с помощью образа mysql и назови контейнер mysql-db.


docker run -d -e MYSQL_ROOT_PASSWORD=db_pass123 --name mysql-db mysql

Запусти контейнер с названием `alpine-100mb` из образа `alpine`, ограничив его память 100mb.
docker run -d --name alpine-100mb --memory 100m alpine top


В отличие от памяти, ограничения CPU основаны на доле совместного времени обработки процесса. Таким образом, можно приоритезировать самые важные процессы, а на не критические выделять CPU по остаточному принципу. Есть несколько способов разделить ресурсы, здесь мы воспользовались инструкцией `--cpu-shares`. Ты можешь изучить код в скрипт


docker run -it alpine ip addr show

Сколько теперь сетевых интерфейсов у контейнера (включая `loopback`)?

Первая команда запускала контейнер в обычном режиме изоляции, а вторая в NET-пространстве хоста


В выводе команд наглядно видно, что внутри контейнера существует единственный виртуальный eth-интерфейс (не считая `loopback`), но при отключении NET-изоляции контейнер получает доступ ко всем сетевым устройствам своего докер-хоста.

Запусти команды:  
  
`docker run -it alpine ps aux`  
  
`docker run -it --pid=host alpine ps aux`

Первая команда запускает контейнер в обычном режиме изоляции, а вторая в PID-пространстве хоста

  
В выводе команд наглядно видно, что дерево процессов в контейнере при PID-изоляции подменяется `фейковым` деревом

Запусти команду:  
  
`docker run --net=container:http benhall/curl curl -s localhost`

Контейнеры-отладчики теперь могут использовать пространство имен контейнера `http`. Они окажутся как бы в одной `песочнице`, и новый контейнер сможет обратиться к веб-серверу просто через `localhost`.


В какой директории внутри `/var/lib/docker` хранятся файлы, связанные с контейнером `alpine-3`?

Это доступно в размещении `/var/lib/docker/containers/`.  
  
Эта команда покажет содержимое папки контейнера: `sudo ls /var/lib/docker/containers/$(docker ps -aq --no-trunc --filter name=alpine-3)`

  



Запусти контейнер с `mysql` и дай ему имя `mysql-db` (используй образ `mysql`). Установи ROOT-пароль к базе данных в `db_pass123`

  

Внимание: Запусти это в `detached mode`.

docker run -d --name mysql-db -e MYSQL_ROOT_PASSWORD=db_pass123 mysql

sh get-data.sh



Запусти mysql-контейнер снова, но в этот раз подключи том (`volume`) к контейнеру. В томе данные будут на постоянном хранении по размещению `/opt/data` на хосте.

  

Используй тоже самое имя: `mysql-db` и тот же пароль: `db_pass123`, как и ранее. Mysql хранит данные в `/var/lib/mysql` внутри контейнера.
docker run -v /opt/data:/var/lib/mysql -d --name mysql-db -e MYSQL_ROOT_PASSWORD=db_pass123 mysql

Создай новую сеть с названием `wp-mysql-network`, которая будет использовать сетевой драйвер `bridge`. Назначь ей `172.22.0.0/24` подсеть. Настрой `Gateway 172.22.0.1`.
docker network create --driver bridge --subnet 172.22.0.0/24 --gateway 172.22.0.1 wp-mysql-network





Разверни веб-приложение с названием `webapp`, используй образ `rotorocloud/webapp-mysql`. Опубликуй его на порту `30080` хоста.  
  
Приложение использует две переменные окружения:  
1: `DB_Host` со значением `mysql-db`.  
2: `DB_Password` со значением `db_pass123`.  
Убедись, что прикрепил вновь созданную сеть `wp-mysql-network`.

docker run --network=wp-mysql-network -e DB_Host=mysql-db -e DB_Password=db_pass123 -p 30080:8080 --name webapp -d rotorocloud/webapp-mysql








# Шпаргалка по Docker для ML / Data Science

## 📦 Базовые команды

|Команда|Назначение|
|---|---|
|`docker build -t <имя>:<тег> .`|Собрать образ из Dockerfile|
|`docker run -it <образ>`|Запустить контейнер в интерактивном режиме|
|`docker ps`|Список запущенных контейнеров|
|`docker ps -a`|Все контейнеры (включая остановленные)|
|`docker stop $(docker ps -q)`|Остановить все работающие контейнеры|
|`docker rm $(docker ps -aq)`|Удалить все контейнеры|
|`docker rmi $(docker images -q)`|Удалить все образы|
|`docker images`|Показать все образы|
|`docker exec -it <контейнер> bash`|Подключиться к контейнеру с bash|

## 🛠 Работа с Dockerfile

|   |   |
|---|---|
|Инструкция|Описание|
|`FROM`|Базовый образ (первый слой)|
|`RUN`|Выполнение команды (создаёт новый слой)|
|`COPY`|Копирование файлов в контейнер|
|`ENV`|Задание переменных окружения внутри образа|
|`WORKDIR`|Рабочая директория|
|`CMD`|Команда, которая будет выполнена при запуске контейнера (одна на образ)|
|`ENTRYPOINT`|Команда, которую невозможно переопределить при запуске|
|`EXPOSE`|Документация об открываемом порте|
|`VOLUME`|Указание на монтирование томов|

## 🧱 Слои образа

- Каждый `RUN`, `COPY` и `ADD` создаёт **новый слой**.
    
- Слои кэшируются — это ускоряет пересборку.
    
- Чем меньше слоёв и мусора, тем легче образ.
    

## 🌐 Сеть

|   |   |
|---|---|
|Тип сети|Описание|
|`bridge`|По умолчанию. Общая сеть для контейнеров|
|`host`|Контейнер использует сеть хоста|
|`none`|Без сети (изоляция)|
|`--network <имя>`|Указать конкретную сеть|
|`-p 8000:8000`|Проброс порта: хост:контейнер|

## 🔒 Docker Registry

|   |   |
|---|---|
|Понятие|Описание|
|Docker Hub|Общедоступный реестр образов|
|Private Registry|Собственный сервер хранения образов|
|`docker push`|Отправка образа в реестр|
|`docker pull`|Загрузка образа|
|`docker login`|Авторизация в реестре|

## 🗂 Хранилище

|   |   |
|---|---|
|Тип|Описание|
|`Volume`|Персистентное хранилище (тома)|
|`Bind mount`|Монтирование локальной директории|
|`tmpfs`|Временное хранилище в памяти|
|`-v data:/data`|Пример использования volume|

## ⚙️ Docker Compose

|   |   |
|---|---|
|Элемент YAML|Описание|
|`version`|Версия формата|
|`services`|Контейнеры и их конфигурации|
|`build` / `image`|Сборка или использование готового образа|
|`ports`|Проброс портов|
|`volumes`|Хранилище|
|`networks`|Сети|
|`depends_on`|Зависимости между контейнерами|
|`environment`|Переменные окружения|
|`command`|Замена CMD|
|`entrypoint`|Замена ENTRYPOINT|

## 🧠 Оркестрация

|   |   |
|---|---|
|Инструмент|Назначение|
|`docker compose`|Работа с несколькими контейнерами|
|`Docker Swarm`|Простая встроенная оркестрация от Docker|
|`Kubernetes`|Полноценная система оркестрации (работа с сетью, масштабированием и т.п.)|

---

Хочешь экспорт в PDF или хочешь примеры `docker-compose.yml`?

Давай попробуем развернуть собственный `registry server`.  
Запусти сервер реестра с названием именем, равным `my-registry`, который будет использовать `registry:2`, с портом хоста, установленным в `5000` и политикой рестарта в `always`.  
  
Внимание: внутри образа реджистри-сервер работает на порту `5000`.
docker run -d -p 5000:5000 --restart=always --name=my-registry registry:2

### Вход в реестр

  

```
docker login
```

  

```
docker login localhost:8080
```

  

### Выход из реестра

  

```
docker logout
```

  

```
docker logout localhost:8080
```

  

### Поиск образа

  

```
docker search nginx
```

  

```
docker search nginx -- filter stars=3 --no-trunc busybox
```

  

### Pull (выгрузка из реестра) образа

  

```
docker pull nginx
```

  

```
docker pull eon01/nginx localhost:5000/myadmin/nginx
```

  

### Push (загрузка в реестр) образа

  

```
docker push eon01/nginx
```

  

```
docker push eon01/nginx localhost:5000/myadmin/nginx
```

  

## Первые действия с контейнерами

  

### Создание контейнера

  

```
docker create -t -i eon01/infinite --name infinite
```

  

### Первый запуск контейнера

  

```
docker run -it --name infinite -d eon01/infinite
```

  

### Переименование контейнера

  

```
docker rename infinite infinity
```

  

### Удаление контейнера

  

```
docker rm infinite
```

  

### Обновление контейнера

  

```
docker update --cpu-shares 512 -m 300M infinite
```

  

## Запуск и остановка контейнеров

  

### Запуск остановленного контейнера

  

```
docker start nginx
```

  

### Остановка

  

```
docker stop nginx
```

  

### Перезагрузка

  

```
docker restart nginx
```

  

### Пауза (приостановка всех процессов контейнера)

  

```
docker pause nginx
```

  

### Снятие паузы

  

```
docker unpause nginx
```

  

### Блокировка (до остановки контейнера)

  

```
docker wait nginx
```

  

### Отправка SIGKILL (завершающего сигнала)

  

```
docker kill nginx
```

  

### Отправка другого сигнала

  

```
docker kill -s HUP nginx
```

  

### Подключение к существующему контейнеру

  

```
docker attach nginx
```

  

## Получение информации о контейнерах

  

### Работающие контейнеры

  

```
docker ps
```

  

```
docker ps -a
```

  

### Логи контейнера

  

```
docker logs infinite
```

  

### Информация о контейнере

  

```
docker inspect infinite
```

  

```
docker inspect --format '{{ .NetworkSettings.IPAddress }}' $(docker ps -q)
```

  

### События контейнера

  

```
docker events infinite
```

  

### Публичные порты

  

```
docker port infinite
```

  

### Выполняющиеся процессы

  

```
docker top infinite
```

  

### Использование ресурсов

  

```
docker stats infinite
```

  

### Изменения в файлах или директориях файловой системы контейнера

  

```
docker diff infinite
```

  

## Управление образами

  

### Список образов

  

```
docker images
```

  

### Создание образов

  

```
docker build .
```

  

```
docker build github.com/creack/docker-firefox
```

  

```
docker build - < Dockerfile
```

  

```
docker build - < context.tar.gz
```

  

```
docker build -t eon/infinite .
```

  

```
docker build -f myOtherDockerfile .
```

  

```
curl example.com/remote/Dockerfile | docker build -f - .
```

  

### Удаление образа

  

```
docker rmi nginx
```

  

### Загрузка репозитория в tar (из файла или стандартного ввода)

  

```
docker load < ubuntu.tar.gz
```

  

```
docker load --input ubuntu.tar
```

  

### Сохранение образа в tar-архив

  

```
docker save busybox > ubuntu.tar
```

  

### Просмотр истории образа

  

```
docker history
```

  

### Создание образа из контейнера

  

```
docker commit nginx
```

  

### Тегирование образа

  

```
docker tag nginx eon01/nginx
```

  

### Push (загрузка в реестр) образа

  

```
docker push eon01/nginx
```

  

## Сеть

  

### Создание сети

  

```
docker network create -d overlay MyOverlayNetwork
```

  

```
docker network create -d bridge MyBridgeNetwork
```

  

```
docker network create -d overlay \  --subnet=192.168.0.0/16 \  --subnet=192.170.0.0/16 \  --gateway=192.168.0.100 \  --gateway=192.170.0.100 \  --ip-range=192.168.1.0/24 \  --aux-address="my-router=192.168.1.5" --aux-address="my-switch=192.168.1.6" \  --aux-address="my-printer=192.170.1.5" --aux-address="my-nas=192.170.1.6" \  MyOverlayNetwork
```

  

### Удаление сети

  

```
docker network rm MyOverlayNetwork
```

  

### Список сетей

  

```
docker network ls
```

  

### Получение информации о сети

  

```
docker network inspect MyOverlayNetwork
```

  

### Подключение работающего контейнера к сети

  

```
docker network connect MyOverlayNetwork nginx
```

  

### Подключение контейнера к сети при его запуске

  

```
docker run -it -d --network=MyOverlayNetwork nginx
```

  

### Отключение контейнера от сети

  

```
docker network disconnect MyOverlayNetwork nginx
```

  

## Очистка Docker

  

### Удаление работающего контейнера

  

```
docker rm nginx
```

  

### Удаление контейнера и его тома (volume)

  

```
docker rm -v nginx
```

  

### Удаление всех контейнеров со статусом exited

  

```
docker rm $(docker ps -a -f status=exited -q)
```

  

### Удаление всех остановленных контейнеров

  

```
docker container prune
```

  

```
docker rm `docker ps -a -q`
```

  

### Удаление контейнеров, остановленных более суток назад

  

```
docker container prune --filter "until=24h"
```

  

### Удаление образа

  

```
docker rmi nginx
```

  

### Удаление неиспользуемых (dangling) образов

  

```
docker image prune
```

  

```
docker rmi $(docker images -f dangling=true -q)
```

  

### Удаление неиспользуемых (dangling) образов даже с тегами

  

```
docker image prune -a
```

  

### Удаление всех образов

  

```
docker rmi $(docker images -a -q)
```

  

### Удаление всех образов без тегов

  

```
docker rmi -f $(docker images | grep "^<none>" | awk "{print $3}")
```

  

### Остановка и удаление всех контейнеров

  

```
docker stop $(docker ps -a -q) && docker rm $(docker ps -a -q)
```

  

### Удаление неиспользуемых (dangling) томов

  

```
docker volume prune
```

  

```
docker volume rm $(docker volume ls -f dangling=true -q)
```

  

### Удаление неиспользуемых (dangling) томов по фильтру

  

```
docker volume prune --filter "label!=keep"
```

  

### Удаление неиспользуемых сетей

  

```
docker network prune
```

  

### Удаление всех неиспользуемых объектов

  

```
docker system prune
```

  
По умолчанию для Docker 17.06.1+ тома не удаляются. Чтобы удалились и они тоже:  

```
docker system prune --volumes
```

  

## Docker Swarm

  

### Установка Docker Swarm

  

```
curl -ssl https://get.docker.com | bash
```

  
_**Прим. перев.**: в Docker версий 1.12.0+ ничего дополнительно устанавливать не требуется, т.к. Docker Swarm встроен в Docker Engine в виде специального режима (Swarm mode)._  
  

### Инициализация Swarm

  

```
docker swarm init --advertise-addr 192.168.10.1
```

  

### Подключение рабочего узла (worker) к Swarm

  

```
docker swarm join-token worker
```

  

### Подключение управляющего узла (manager) к Swarm

  

```
docker swarm join-token manager
```

  

### Список сервисов

  

```
docker service ls
```

  

### Список узлов

  

```
docker node ls
```

  

### Создание сервиса

  

```
docker service create --name vote -p 8080:80 instavote/vote
```

  

### Список заданий Swarm

  

```
docker service ps
```

  

### Масштабирование сервиса

  

```
docker service scale vote=3
```

  

### Обновление сервиса

  

```
docker service update --image instavote/vote:movies vote
```

  

```
docker service update --force --update-parallelism 1 --update-delay 30s nginx
```

  

```
docker service update --update-parallelism 5--update-delay 2s --image instavote/vote:indent vote
```

  

```
docker service update --limit-cpu 2 nginx
```

  

```
docker service update --replicas=5 nginx
```