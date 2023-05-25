# Task source
Tasks taken from the site https://leetcode.com

# Task [#1](https://leetcode.com/problems/combine-two-tables/)

```sql
SELECT p.firstName,
       p.lastName,
       a.city,
       a.state
FROM Person p
LEFT JOIN Address a ON p.personId = a.personId;
```

# Task [#2](https://leetcode.com/problems/second-highest-salary/submissions/)

```sql
SELECT MAX(salary) AS SecondHighestSalary
FROM Employee
WHERE salary <
    (SELECT salary
     FROM Employee
     ORDER BY salary DESC
     LIMIT 1)
LIMIT 1;
```

# Task [#]()

```sql

```

# Task [#]()

```sql

```

# Task [#]()

```sql

```

# Task [#]()

```sql

```

# Task [#]()

```sql

```

# Task [#]()

```sql

```