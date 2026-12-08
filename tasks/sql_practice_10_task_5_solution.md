# SQL. Практика 10. Задача 5. Решение

```sql
SELECT company_name,
       username
FROM (
    SELECT c.name AS company_name,
           u.username,
           ROW_NUMBER() OVER (PARTITION BY c.id ORDER BY u.date_joined DESC) AS rn
    FROM company c
    JOIN users u ON u.company_id = c.id
) t
WHERE rn = 1
ORDER BY company_name;
```
