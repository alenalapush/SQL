# SQL. Практика 10. Задача 2. Решение

```sql
select
    id,
    username,
    dense_rank() over(order by score desc) as dns_rank_score
from users
where score > 100
order by dns_rank_score, id
```
