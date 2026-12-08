# SQL. Практика 10. Задача 12. Решение

```sql
select
    to_char(date_joined, 'YYYY-MM'::text) as formatted_date,
    count(*) as monthly_user_count,
    sum(count(*)) over(order by to_char(date_joined, 'YYYY-MM')) as cumulative_cnt
from users
group by to_char(date_joined, 'YYYY-MM')
order by formatted_date
```
