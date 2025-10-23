

Этим методом подтягиваются все схемы из БД
# Быстрый чек

```bash
# узнать версии/кластеры
pg_lsclusters
# зайти под системным пользователем postgres
sudo -u postgres psql -c "SELECT version();"
```

---

# 1) Дамп одной базы (рекомендуемый формат — custom)

Формат **custom** (`-Fc`) удобен: сжатый, можно выборочно восстанавливать, поддерживает параллельность.

```bash
# весь EggTracker в файл .bak/.dump
sudo -u postgres pg_dump -Fc -d EggTracker -f /tmp/EggTracker_$(date +%F).bak
```

Опции, которые часто полезны:

- `-j $(nproc)` — параллельно (работает для форматов custom/dir при **восстановлении**).
    
- `-Z 9` — максимальная компрессия (чуть дольше, меньше размер).
    
- `-n public` — только схема `public` (или указать другую).
    
- `-T schema.table` — исключить таблицу(ы).
    
- `--no-owner --no-privileges` — не сохранять владельцев/права (удобно переносить на другой сервер).
    
- `-h <host> -p <port> -U <user>` — если дэмон не локальный/не стандартный порт.
    

Пример с компрессией и исключением служебной таблицы:

```bash
sudo -u postgres pg_dump -Fc -Z 6 --no-owner --no-privileges \
  -d EggTracker -f /backups/EggTracker_$(date +%F).bak \
  -T public.flyway_schema_history
```
