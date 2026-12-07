# SQL. Практика 9. Задача 4. Решение

```sql
select id
from users
where id = any (
    select c.user_id
    from codesubmit c
    where is_false = 0
    group by c.user_id
    having count(*) > 5
)
order by id
```
