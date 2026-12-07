# SQL. Практика 9. Задача 7. Решение

```sql
select id
from users
where id in (select distinct user_id
             from coderun)
order by id
```
