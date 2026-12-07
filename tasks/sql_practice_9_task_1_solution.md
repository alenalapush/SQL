# SQL. Практика 9. Задача 1. Решение

```sql
select
    username,
    last_name,
    first_name,
    date_joined
from users
where score = (select max(score) from users)
```
