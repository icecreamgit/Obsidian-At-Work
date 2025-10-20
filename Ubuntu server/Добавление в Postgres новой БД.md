Ниже — «пошагово», чтобы получить ровно такие параметры подключения:  
`host=localhost:5432, database=aboba, user=postgres, password=lqaz`.

> Примечание: пароль **lqaz** очень слабый — оставлю так по ТЗ, но лучше заменить позже.

# 1) Убедиться, что PostgreSQL стоит и запущен

```bash
sudo apt update
sudo apt install -y postgresql
sudo systemctl enable --now postgresql
pg_lsclusters    # увидите что-то вроде: 16 main online port 5432
```

# 2) Явно зафиксировать порт и listen_addresses

(в Ubuntu удобнее через `pg_conftool`)

```bash
sudo pg_conftool 16 main set port 5432
sudo pg_conftool 16 main set listen_addresses 'localhost'
```

# 3) Разрешить парольную аутентификацию с localhost

По умолчанию для `postgres` может стоять `peer`. Добавим правила для TCP на 127.0.0.1/::1.

```bash
# резервная копия
sudo cp /etc/postgresql/16/main/pg_hba.conf /etc/postgresql/16/main/pg_hba.conf.bak

# добавим строки в начало файла (разрешаем пароль по SCRAM с localhost)
sudo bash -c 'cat > /etc/postgresql/16/main/pg_hba.conf <<EOF
# Allow TCP password auth for user postgres from localhost
host    all     postgres    127.0.0.1/32         scram-sha-256
host    all     postgres    ::1/128              scram-sha-256
# default rules (rest may follow)
local   all     all                              peer
host    all     all         127.0.0.1/32         scram-sha-256
host    all     all         ::1/128              scram-sha-256
EOF'
```

> Если в вашем `pg_hba.conf` уже были строки `host ...`, просто убедитесь, что **есть** правило для пользователя `postgres` с localhost и методом `scram-sha-256` (или `md5`).

# 4) Задать пароль роли `postgres`

```bash
sudo -u postgres psql -c "ALTER ROLE postgres WITH PASSWORD '1qaz';"
```

# 5) Создать базу `aboba` под владельцем `postgres`

```bash
sudo -u postgres createdb -O postgres aboba
```

# 6) Перезапустить кластер, чтобы применить конфиги

```bash
sudo systemctl restart postgresql
# или: sudo pg_ctlcluster 16 main restart
```

# 7) Проверка подключения по TCP (именно порт 5432)

```bash
# Явно указываем host, чтобы не использовать unix-сокет
PGPASSWORD='1qaz' psql "host=localhost port=5432 dbname=aboba user=postgres" -c "select current_user, inet_server_addr(), inet_server_port();"
```

Должно вывести пользователя `postgres`, адрес `127.0.0.1` и порт `5432`.

---

## Что получилось в итоге (для приложения)

- **Host**: `localhost`
    
- **Port**: `5432`
    
- **Database**: `aboba`
    
- **Username**: `postgres`
    
- **Password**: `1qaz`
    

Если что-то не пускает — покажи вывод:

```bash
sudo -u postgres psql -c "SHOW config_file; SHOW hba_file; SHOW port; SHOW listen_addresses;"
sudo -u postgres psql -c "SELECT usename, passwd IS NOT NULL FROM pg_shadow WHERE usename='postgres';"
```






# 1) Определи тип файла

```bash
file /tmp/egg-tracker-chik-22-09-2025.bak
# Быстрый взгляд на начало файла
hexdump -C /tmp/egg-tracker-chik-22-09-2025.bak | head
head -n 5 /tmp/egg-tracker-chik-22-09-2025.bak
```

Смотри по выводу `file`:

## Вариант A — это Debian пакет

Если увидишь что-то вроде: `Debian binary package (format 2.0)`  
→ файл просто с неправильным расширением. Переименуй и ставь:

```bash
mv /tmp/egg-tracker-chik-22-09-2025.bak /tmp/egg-tracker-chik-22-09-2025.deb
sudo apt install /tmp/egg-tracker-chik-22-09-2025.deb
```

## Вариант B — это дамп PostgreSQL (правильный «custom»/«tar»)

`file` напишет: `PostgreSQL custom database dump` или `POSIX tar archive` (если формат -Ft)

- Для **custom** (`PGDMP` в хедере):
    
    ```bash
    # создать роль/базу при необходимости
    sudo -u postgres psql -c "CREATE ROLE myuser LOGIN PASSWORD 'strongpass';" || true
    sudo -u postgres createdb -O myuser mydb || true
    
    # восстановление
    sudo -u postgres pg_restore --no-owner --role=myuser -d mydb /tmp/egg-tracker-chik-22-09-2025.bak
    ```
    
- Для **tar**-дампа (`pg_dump -Ft`):
    
    ```bash
    sudo -u postgres pg_restore --no-owner --role=myuser -d mydb /tmp/egg-tracker-chik-22-09-2025.bak
    ```
    

Полезно предварительно посмотреть содержание:

```bash
sudo -u postgres pg_restore -l /tmp/egg-tracker-chik-22-09-2025.bak | head -n 20
```

## Вариант C — это обычный SQL

`file` покажет `ASCII text`/`UTF-8 text`, а первые строки будут начинаться с `--` или `CREATE`.

```bash
sudo -u postgres psql -c "CREATE ROLE myuser LOGIN PASSWORD 'strongpass';" || true
sudo -u postgres createdb -O myuser mydb || true
sudo -u postgres psql -d mydb -f /tmp/egg-tracker-chik-22-09-2025.bak
```

## Вариант D — это архив (zip/tar.gz) с файлами

```bash
mkdir /tmp/egg && bsdtar -xf /tmp/egg-tracker-chik-22-09-2025.bak -C /tmp/egg
find /tmp/egg -maxdepth 2 -type f -name "*.sql" -o -name "*.dump" -o -name "*.backup"
# далее см. варианты B или C
```

## Вариант E — это не PostgreSQL (например, MS SQL .bak)

`file` может указать на MS SQL/NTFS/прочее. Такой .bak к PostgreSQL напрямую не относится — его надо конвертировать/экспортировать в SQL/pgdump в исходной СУБД.

---

### Быстрые проверки после восстановления

```bash
sudo -u postgres psql -c "\l"          # список баз
sudo -u postgres psql -d mydb -c "\dt"  # таблицы
sudo -u postgres psql -d mydb -c "select current_user, version();"
```

Если пришлёшь мне строку `file ...` и/или 3–5 первых байт/строк (без приватных данных), я сразу скажу, какой из вариантов у тебя и дам точную команду.