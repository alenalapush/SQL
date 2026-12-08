# SQL. Практика 10. Задача 6. Решение

```sql
select submission_count
from (
    select date_trunc('month', created_at) as month,
           count(*) as submission_count,
           rank() OVER (ORDER BY COUNT(*) DESC) AS rn
    from codesubmit
    group by date_trunc('month', created_at)
) t
where rn = 7
```
