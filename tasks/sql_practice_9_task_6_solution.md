# SQL. Практика 9. Задача 6. Решение

```sql
select user_id
from codesubmit
where created_at <= '2022-05-20'
group by user_id
having max(created_at) <= '2022-05-20'::date - interval '30 days'
order by user_id
```
