# SQL. Практика 9. Задача 9. Решение

```sql
select id
from users
where company_id = 1
  and score > any (select score
                   from users
                   where company_id = 10)
order by id
```
