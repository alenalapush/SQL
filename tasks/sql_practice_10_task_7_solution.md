# SQL. Практика 10. Задача 7. Решение

```sql
select DISTINCT
       l.name as language_name,
       first_value(p.name) over(partition by language_id ORDER BY c.created_at) as first_submission,
       last_value(p.name) over(partition by language_id ORDER BY c.created_at ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING) as last_submission
from codesubmit c
join language l
    on l.id = c.language_id
join problem p
    on p.id = c.problem_id
order by language_name
```
