# SQL. Практика 9. Задача 2. Решение

```sql
select
    name,
    complexity,
    rating
from problem
where rating > (select avg(rating) from problem)
order by name
```
