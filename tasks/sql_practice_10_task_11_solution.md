# SQL. Практика 10. Задача 11. Решение

```sql
select id,
       username,
       score,
       CUME_DIST() OVER (ORDER BY score) AS cume_ds
from users
order by cume_ds DESC, id
```
