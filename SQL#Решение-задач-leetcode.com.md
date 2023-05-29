# Task source
Tasks taken from the site https://leetcode.com

# Task [#1 combine-two-tables](https://leetcode.com/problems/combine-two-tables)

```sql
SELECT p.firstName,
       p.lastName,
       a.city,
       a.state
FROM Person p
LEFT JOIN Address a ON p.personId = a.personId;
```

# Task [#2 second-highest-salary](https://leetcode.com/problems/second-highest-salary)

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

# Task [#3 employees-earning-more-than-their-managers](https://leetcode.com/problems/employees-earning-more-than-their-managers)

```sql
SELECT ee.name AS Employee
FROM Employee ee
JOIN Employee em ON ee.managerId = em.id
WHERE ee.salary > em.salary;
```

# Task [#4 duplicate-emails](https://leetcode.com/problems/duplicate-emails)

```sql
SELECT distinct(Email)
FROM Person
GROUP BY Email
HAVING count(Email) > 1;
```

# Task [#5 customers-who-never-order](https://leetcode.com/problems/customers-who-never-order)

```sql
WITH t AS
  (SELECT o.id AS ido,
          o.customerId AS cust,
          c.id AS idc,
          c.name AS Customers
   FROM Orders o
   RIGHT JOIN Customers c ON c.id = o.customerId)
SELECT Customers
FROM t
WHERE cust IS NULL;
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