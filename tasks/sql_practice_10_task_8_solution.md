# SQL. Практика 10. Задача 8. Решение

```sql
select
    to_char(created_at, 'YYYY-MM') as yyyy_mm,
    count(*) as tasks_solved,
    lag(count(*), 2) over(order by to_char(created_at, 'YYYY-MM')) as tasks_solved_two_months_ago,
    lead(count(*), 2) over(order by to_char(created_at, 'YYYY-MM')) as tasks_solved_two_months_ahead
from codesubmit c
group by to_char(created_at, 'YYYY-MM')
order by yyyy_mm
```
