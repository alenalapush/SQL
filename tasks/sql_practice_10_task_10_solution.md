# SQL. Практика 10. Задача 10. Решение

```sql
select
    to_char(date_joined, 'YYYY-MM') as year_month,
    sum(score) as sum_score,
    lag(sum(score)) over(order by to_char(date_joined, 'YYYY-MM')) as previous_sum_score,
    sum(score) - lag(sum(score)) over(order by to_char(date_joined, 'YYYY-MM')) as score_difference
from users
group by to_char(date_joined, 'YYYY-MM')
order by year_month
```
