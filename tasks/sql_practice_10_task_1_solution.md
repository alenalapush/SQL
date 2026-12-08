# SQL. Практика 10. Задача 1. Решение

```sql
select name,
       rating,
       rank() over (order by rating desc) as rank_rating
from problem p
where rating is not NULL
order by rank_rating, name
```
