# SQL. Практика 9. Задача 5. Решение

```sql
select name
from problem
where rating <= (select min(rating) from problem) + 5
order by name
```
