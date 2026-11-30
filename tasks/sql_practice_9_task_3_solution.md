# SQL. Практика 9. Задача 3. Решение

```sql
select distinct problem_id
from codesubmit
where language_id = any (
    select id
    from language
    where name = 'SQL' or name = 'Python'
)
order by problem_id
```
