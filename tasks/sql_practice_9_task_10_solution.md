# SQL. Практика 9. Задача 10. Решение

```sql
select id
from users
where company_id = 7
  and score > all (select score
                   from users
                   where company_id = 6)
order by id
```
