# SQL. Практика 10. Задача 14. Решение

```sql
select
    to_char(date_joined, 'YYYY-MM'::text) as registration_month,
    sum(score) as total_score,
    avg(sum(score)) over(order by to_char(date_joined, 'YYYY-MM') ROWS BETWEEN 1 PRECEDING AND CURRENT ROW) as average_score
from users
group by to_char(date_joined, 'YYYY-MM')
order by registration_month
```
