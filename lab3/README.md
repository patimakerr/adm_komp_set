# Лабораторная работа №3. HA Postgres Cluster
 
## Цель работы
 
Развернуть и настроить высокодоступный кластер PostgreSQL на базе **Patroni**. Координатором (DCS) выступает **ZooKeeper**, балансировщиком — **HAProxy**. Затем проверить репликацию и автоматическое переключение мастера (failover).
 
**Окружение:** Ubuntu 24.04, Docker + Docker Compose v2, PostgreSQL 15, Patroni (venv), ZooKeeper (confluentinc/cp-zookeeper:7.7.1), HAProxy 3.0.
 
---
 
## Часть 1. Поднимаем Postgres
 
### 1.1. Dockerfile
 
Patroni нужен доступ к бинарникам PostgreSQL, поэтому собираем образ, в котором есть и Postgres, и Patroni.
 
```dockerfile
FROM postgres:15
 
RUN apt-get update -y && \
    apt-get install -y netcat-openbsd python3-pip curl python3-psycopg2 python3-venv iputils-ping && \
    rm -rf /var/lib/apt/lists/*
 
# Виртуальное окружение + Patroni
RUN python3 -m venv /opt/patroni-venv && \
    /opt/patroni-venv/bin/pip install --upgrade pip && \
    /opt/patroni-venv/bin/pip install "patroni[zookeeper]" psycopg2-binary
 
# Конфиги двух нод
COPY postgres0.yml /postgres0.yml
COPY postgres1.yml /postgres1.yml
 
ENV PATH="/opt/patroni-venv/bin:$PATH"
 
USER postgres
```
<img width="1000" height="892" alt="Screenshot from 2026-11-29 00-41-11" src="https://github.com/user-attachments/assets/22ca6d63-dd3b-4a2d-9e06-212095c0d844" />

 
### 1.2. docker-compose.yml
 
В compose описаны две ноды Postgres + Patroni (`pg-master`, `pg-slave`), ZooKeeper (`zoo`) и HAProxy (`postgres_entrypoint`, добавлен в части 3).
 
```yaml
services:
  pg-master:
    build: .
    image: localhost/postgres:patroni
    container_name: pg-master
    hostname: pg-master
    restart: always
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      PGDATA: '/var/lib/postgresql/data/pgdata'
    expose:
      - 8008
    ports:
      - 5433:5432
    volumes:
      - pg-master:/var/lib/postgresql/data
    command: patroni /postgres0.yml
    depends_on:
      - zoo
 
  pg-slave:
    build: .
    image: localhost/postgres:patroni
    container_name: pg-slave
    hostname: pg-slave
    restart: always
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      PGDATA: '/var/lib/postgresql/data/pgdata'
    expose:
      - 8008
    ports:
      - 5434:5432
    volumes:
      - pg-slave:/var/lib/postgresql/data
    command: patroni /postgres1.yml
    depends_on:
      - zoo
 
  zoo:
    image: confluentinc/cp-zookeeper:7.7.1
    container_name: zoo
    hostname: zoo
    restart: always
    ports:
      - 2181:2181
    environment:
      ZOOKEEPER_CLIENT_PORT: 2181
      ZOOKEEPER_TICK_TIME: 2000
 
  haproxy:
    image: haproxy:3.0
    container_name: postgres_entrypoint
    restart: always
    ports:
      - 5432:5432
      - 7000:7000
    depends_on:
      - pg-master
      - pg-slave
      - zoo
    volumes:
      - ./haproxy.cfg:/usr/local/etc/haproxy/haproxy.cfg:ro
 
volumes:
  pg-master:
  pg-slave:
```
 
<img width="1000" height="892" alt="Screenshot from 2026-11-29 00-41-43" src="https://github.com/user-attachments/assets/7e9dfa2f-50ff-463b-aec2-a4fae54668d6" />

 
### 1.3. Конфигурация Patroni: postgres0.yml и postgres1.yml
 
`postgres1.yml` отличается от `postgres0.yml` только именем ноды (`postgresql1`), адресами (`pg-slave`), каталогом данных (`postgresql1`) и файлом pgpass (`/tmp/pgpass1`).
 
```yaml
scope: my_cluster
name: postgresql0
 
restapi:
  listen: pg-master:8008
  connect_address: pg-master:8008
 
zookeeper:
  hosts:
    - zoo:2181
 
bootstrap:
  dcs:
    ttl: 30
    loop_wait: 10
    retry_timeout: 10
    maximum_lag_on_failover: 10485760
    primary_start_timeout: 300
    synchronous_mode: true
    postgresql:
      use_pg_rewind: true
      use_slots: true
      parameters:
        wal_level: replica
        hot_standby: "on"
        wal_keep_size: 128MB
        max_wal_senders: 10
        max_replication_slots: 10
        wal_log_hints: "on"
        archive_mode: "always"
        archive_timeout: 1800s
        archive_command: mkdir -p /tmp/wal_archive && test ! -f /tmp/wal_archive/%f && cp %p /tmp/wal_archive/%f
 
postgresql:
  listen: 0.0.0.0:5432
  connect_address: pg-master:5432
  data_dir: /var/lib/postgresql/data/postgresql0
  bin_dir: /usr/lib/postgresql/15/bin
  pgpass: /tmp/pgpass0
  authentication:
    replication:
      username: replicator
      password: rep-pass
    superuser:
      username: postgres
      password: postgres
  parameters:
    unix_socket_directories: '.'
  pg_hba:
    - local all all trust
    - host replication replicator 0.0.0.0/0 md5
    - host all all 0.0.0.0/0 md5
 
watchdog:
  mode: "off"
 
tags:
  nofailover: false
  noloadbalance: false
  clonefrom: false
  nosync: false
```
 
Отличия от методички:
- `wal_keep_segments` заменён на `wal_keep_size`: в PostgreSQL 13+ старый параметр удалён;
- `master_start_timeout` заменён на `primary_start_timeout`: так он называется в актуальных версиях Patroni;
- исправлены отступы YAML, а `pg_hba` перенесён в секцию `postgresql`.
<img width="1000" height="892" alt="Screenshot from 2026-11-29 00-48-42" src="https://github.com/user-attachments/assets/e09cb871-926d-4988-bd88-c4b72e8b59f5" />

 
<img width="1000" height="892" alt="Screenshot from 2026-11-29 00-42-21" src="https://github.com/user-attachments/assets/b9b44a50-eced-4700-b848-eb59949220ef" />

 
### 1.4. Деплой
 
```bash
docker compose up -d --build
docker ps
```
 
Все четыре контейнера запущены и находятся в статусе `Up`:
 
<img width="1917" height="328" alt="Screenshot from 2026-11-29 00-50-04" src="https://github.com/user-attachments/assets/19dcf4b2-ce02-42d4-ba56-ad50a5688253" />

 
ZooKeeper запустился без ошибок и слушает порт 2181:
 
<img width="1917" height="789" alt="Screenshot from 2026-11-29 00-50-38" src="https://github.com/user-attachments/assets/9517583f-d1cb-4026-bdd8-0f02debd4612" />

 
В логах нод видно, что `postgresql0` (pg-master) захватил лок и стал лидером (`the leader with the lock`). `postgresql1` (pg-slave) стал репликой (`a secondary, and following a leader`) и получил статус синхронной реплики (`Assigning synchronous standby status`):
 
<img width="1920" height="1160" alt="Screenshot from 2026-11-29 00-51-03" src="https://github.com/user-attachments/assets/7aece59c-7378-4d26-8fcb-35b0232e0cef" />

 
Состояние кластера через `patronictl`:
 
```bash
docker exec -it pg-master patronictl -c /postgres0.yml list
```
 
<img width="1186" height="221" alt="Screenshot from 2026-11-29 00-51-48" src="https://github.com/user-attachments/assets/89a16863-5ca5-48b6-bc02-70a19cadc306" />

 
Кластер `my_cluster` состоит из двух нод: `pg-master` — **Leader**, `pg-slave` — **Sync Standby** в состоянии `streaming`, лаг 0.
 
---
 
## Часть 2. Проверяем репликацию
 
С хост-машины имена контейнеров не резолвятся, поэтому подключаемся через проброшенные порты:
 
```bash
psql -h localhost -p 5433 -U postgres   # pg-master
psql -h localhost -p 5434 -U postgres   # pg-slave
```
 
### 2.1. Запись на мастер
 
На лидере (pg-master) создаём таблицу и записываем данные:
 
```sql
CREATE TABLE test (id serial PRIMARY KEY, name text);
INSERT INTO test(name) VALUES ('hello'), ('world');
SELECT * FROM test;
```
 
<img width="1015" height="464" alt="Screenshot from 2026-11-29 00-55-39" src="https://github.com/user-attachments/assets/a6aaffe7-85d5-4edc-a303-32c84267daf6" />

 
### 2.2. Чтение с реплики и попытка записи
 
На pg-slave автоматически появилась та же таблица с теми же данными. Попытки `INSERT` и `DROP TABLE` завершаются ошибкой `cannot execute ... in a read-only transaction`: реплика работает только на чтение.
 
<img width="1026" height="749" alt="Screenshot from 2026-11-29 00-56-51" src="https://github.com/user-attachments/assets/adc62b41-dad4-4b58-9e87-2d4681bc8494" />

 
---
 
## Часть 3. Высокая доступность с HAProxy
 
### 3.1. haproxy.cfg
 
```
global
    maxconn 100
 
defaults
    log global
    mode tcp
    retries 3
    timeout client 30m
    timeout connect 4s
    timeout server 30m
    timeout check 5s
 
listen stats
    mode http
    bind *:7000
    stats enable
    stats uri /
 
listen postgres
    bind *:5432
    option httpchk
    http-check expect status 200
    default-server inter 3s fall 3 rise 2 on-marked-down shutdown-sessions
    server postgresql_pg_master_5432 pg-master:5432 maxconn 100 check port 8008
    server postgresql_pg_slave_5432 pg-slave:5432 maxconn 100 check port 8008
```
 
HAProxy каждые 3 секунды отправляет HTTP-запрос на REST API Patroni (порт 8008) каждой ноды. Код 200 возвращает только лидер, поэтому трафик идёт только на мастер.
 
<img width="1000" height="892" alt="Screenshot from 2026-11-29 00-42-58" src="https://github.com/user-attachments/assets/ef61f4a9-cca2-44de-bad7-5cda15465013" />

 
### 3.2. Проверка запуска
 
Логи HAProxy: сразу после старта обе ноды недоступны (Postgres ещё поднимается). Затем `pg_master` переходит в UP (`Layer7 check passed, code: 200`):
 
<img width="969" height="430" alt="Screenshot from 2026-11-29 00-57-40" src="https://github.com/user-attachments/assets/fae9f6bb-b267-4f26-9b0a-8d3fdf8d370d" />

 
Страница статистики `http://localhost:7000`: `postgresql_pg_master_5432` в статусе **UP** (L7OK/200), `postgresql_pg_slave_5432` в статусе **DOWN** (L7STS/503). Это ожидаемое поведение: реплика отвечает кодом 503.
 
<img width="1913" height="526" alt="Screenshot from 2026-11-29 00-58-06" src="https://github.com/user-attachments/assets/519fd7c8-679b-4890-b0fd-547042baafcf" />

 
### 3.3. Подключение через точку входа
 
```bash
psql -h localhost -p 5432 -U postgres
```
 
```sql
SELECT inet_server_addr(), pg_is_in_recovery();
INSERT INTO test(name) VALUES ('via haproxy');
SELECT * FROM test;
```
 
`pg_is_in_recovery = f` показывает, что HAProxy направил подключение на мастер. Запись прошла успешно.
 
<img width="974" height="570" alt="Screenshot from 2026-11-29 00-58-54" src="https://github.com/user-attachments/assets/2363bee2-3ba1-4f73-b788-aa77e42b4027" />

 
---
 
## Задание. Отключение мастера (failover)
 
### 4.1. Остановка мастера
 
Текущий лидер — `pg-master`. Выключаем его:
 
```bash
docker stop pg-master
docker compose logs --tail 30 pg-slave
```
 
В логах pg-slave видно, что теперь он лидер (`I am (postgresql1), the leader with the lock`):
 
<img width="1902" height="919" alt="Screenshot from 2026-11-29 01-08-42" src="https://github.com/user-attachments/assets/e976a88d-acf7-41ae-9fb8-f6e0d3da1439" />

 
```bash
docker exec -it pg-slave patronictl -c /postgres1.yml list
```
 
В кластере осталась одна нода, `pg-slave`, в роли **Leader**. Timeline увеличился с 1 до **2**: это признак того, что реплика была повышена до мастера (promote).
 
<img width="1079" height="163" alt="Screenshot from 2026-11-29 01-09-08" src="https://github.com/user-attachments/assets/86677d68-b76f-4038-bed4-f17ffae4460f" />

 
### 4.2. HAProxy после failover
 
На странице статистики роли поменялись: `pg_master` в статусе **DOWN** (L4TOUT, нода недоступна), `pg_slave` в статусе **UP** (L7OK/200).
 
<img width="1918" height="530" alt="Screenshot from 2026-11-29 01-09-32" src="https://github.com/user-attachments/assets/4411f36d-ebf8-44f1-bb41-e6d0b5ba8008" />

 
### 4.3. Чтение и запись через точку входа
 
```sql
SELECT pg_is_in_recovery();
SELECT * FROM test;
INSERT INTO test(name) VALUES ('after failover');
SELECT * FROM test;
```
 
Подключение по тому же адресу `localhost:5432` работает. Нода не в режиме восстановления (`f`), все старые данные на месте, новая запись прошла успешно.
 
<img width="1017" height="798" alt="Screenshot from 2026-11-29 01-10-21" src="https://github.com/user-attachments/assets/8d30972b-5cbd-41e2-8a0d-55208ddfc75a" />

 
> **Почему у новой строки id = 34, а не 4?** PostgreSQL кэширует значения последовательности (`serial`): он заранее записывает в WAL «пачку» из 32 значений. Новый мастер после promote продолжает нумерацию с конца зарезервированного диапазона, поэтому в id появляется разрыв. Это штатное поведение: последовательности гарантируют уникальность, а не непрерывность.
 
### 4.4. Возвращение старого мастера
 
```bash
docker start pg-master
docker exec -it pg-slave patronictl -c /postgres1.yml list
```
 
`pg-master` автоматически вернулся в кластер, но уже как **Sync Standby** (timeline 2, лаг 0). Лидером остался `pg-slave`.
 
<img width="1185" height="243" alt="Screenshot from 2026-11-29 01-11-34" src="https://github.com/user-attachments/assets/a08c7703-a289-4665-9019-1ed7f85b1293" />

 
На вернувшейся ноде есть строка `after failover`, записанная, пока нода была выключена:
 
```bash
psql -h localhost -p 5433 -U postgres -c "SELECT * FROM test;"
```
 
<img width="1030" height="273" alt="Screenshot from 2026-11-29 01-12-02" src="https://github.com/user-attachments/assets/dfe71754-e8f3-4cac-a8bd-a9821344f382" />

 
### 4.5. Вывод: что произошло
 
Отказоустойчивость сработала: **да**.
 
1. После `docker stop pg-master` лидер перестал продлевать свой лок (leader key) в ZooKeeper.
2. Через `ttl` (30 с) ключ истёк. Patroni на `pg-slave` обнаружил, что лидера нет, и, будучи синхронной репликой с нулевым лагом, захватил лок.
3. Patroni выполнил **promote**: реплика вышла из режима восстановления, начала принимать запись, timeline сменился с 1 на 2.
4. HAProxy при health-check на порт 8008 перестал получать ответ от старого мастера. После 3 неудачных проверок (`fall 3`) он пометил его DOWN, а новый лидер начал отвечать кодом 200 и был помечен UP. Трафик автоматически перешёл на новый мастер.
5. Для клиента адрес подключения (`localhost:5432`) не изменился. Был лишь кратковременный простой на время переключения, данные не потеряны.
6. После `docker start pg-master` Patroni увидел, что лок занят другой нодой, синхронизировал старый мастер с новым (через `pg_rewind`) и подключил его как реплику. Данные, записанные в его отсутствие, нода получила автоматически.
---
 
## Ответы на вопросы
 
**1. Порты 8008 и 5432 вынесены в разные директивы, `expose` и `ports`. В чём разница?**
 
`expose` открывает порт только внутри docker-сети, для других контейнеров. На хост он не пробрасывается. Порт 8008 (REST API Patroni) нужен только HAProxy, который находится в той же сети. `ports` пробрасывает порт контейнера на хост-машину (`5433:5432`), поэтому к Postgres можно подключиться снаружи. Порт из `ports` автоматически становится и exposed.
 
**2. Будет ли при обычном перезапуске compose-проекта заново собран образ? А если отредактировать `postgresX.yml`? А если сам `Dockerfile`? Почему?**
 
Нет, ни в одном из случаев. При `docker compose up` или `restart` Compose видит, что образ `localhost/postgres:patroni` уже существует, и использует его. Изменения в исходниках он не отслеживает. Файлы `postgresX.yml` копируются внутрь образа инструкцией `COPY` на этапе сборки, поэтому их правки, как и правки `Dockerfile`, применятся только после явной пересборки: `docker compose up -d --build` (или `docker compose build`). Альтернатива для конфигов: монтировать их через `volumes`, тогда хватит перезапуска контейнера.
