# SQL. Практика 10. Задача 3. Решение

```sql
select NTILE(5) over(order by rating desc) as group_problem,
       name,
       rating
from problem
where rating is not null
order by group_problem,
         rating desc,
         name
```
