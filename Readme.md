# Отчет по проекту курса DBOps

## Подготовка к работе 

```sql
CREATE DATABASE store;

CREATE USER store_user WITH PASSWORD 'store_password';

\c store;

GRANT ALL PRIVILEGES ON DATABASE store TO store_user;

GRANT ALL ON SCHEMA public TO store_user;

ALTER SCHEMA public OWNER TO store_user;

GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO store_user;

GRANT ALL PRIVILEGES ON ALL SEQUENCES IN SCHEMA public TO store_user;

ALTER DEFAULT PRIVILEGES IN SCHEMA public
GRANT ALL ON TABLES TO store_user;

ALTER DEFAULT PRIVILEGES IN SCHEMA public
GRANT ALL ON SEQUENCES TO store_user;
```

## Анализируемый запрос
Запрос собирает статистику по количеству проданных товаров за последние 7 дней для отправленных заказов:

```sql
SELECT o.date_created, SUM(op.quantity)
FROM orders o
JOIN order_product op ON o.id = op.order_id
WHERE o.status = 'shipped'
  AND o.date_created > NOW() - INTERVAL '7 days'
GROUP BY o.date_created;
```

Вывод
```sql
 date_created |  sum   
--------------+--------
 2026-04-06   | 950571
 2026-04-07   | 932033
 2026-04-08   | 931025
 2026-04-09   | 953166
 2026-04-10   | 946320
 2026-04-11   | 949880
 2026-04-12   | 630601
(7 rows)
```

* **Время выполнения до:** `10071.628 ms` (34.6 секунд)


* **Время выполнения после:** `728.559 ms` (5.6 секунд)

### Итог

После добавления индексов время выполнения запроса сократилось примерно с 10000 мс до 730 мс (примерно в 11 раз).

Это произошло за счёт:
- использования индекса по order_product.order_id для ускорения JOIN
- использования композитного индекса по orders(status, date_created) для фильтрации

В результате PostgreSQL перестал выполнять полное сканирование таблиц (Seq Scan) и начал использовать Index Scan.