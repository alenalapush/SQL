# SQL. Практика 10. Задача 4. Решение

```sql
select user_id,
       u.entry_at,
       row_number() over(PARTITION BY user_id order by entry_at desc) as rn_entry_at
from userentry u
order by user_id,
         rn_entry_at
```
