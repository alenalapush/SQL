# SQL. Практика 10. Задача 9. Решение

```sql
select
    user_id,
    page_id,
    entry_at,
    lag(page_id) over(PARTITION BY user_id order by entry_at) as previous_page,
    lead(page_id) over(PARTITION BY user_id order by entry_at) as next_page
from userentry u
order by u.user_id, u.entry_at
```
