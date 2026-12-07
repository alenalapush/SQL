# SQL. Практика 9. Задача 8. Решение

```sql
select id
from users u
where not exists (select 1
                  from coderun c
                  where u.id = c.user_id)
order by id
```
