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

# Task [#6 department-highest-salary](https://leetcode.com/problems/department-highest-salary/)

```sql
WITH t AS
  (SELECT max(salary) AS max_it
   FROM Employee
   WHERE departmentId = '1'),
     t1 AS
  (SELECT max(salary) AS max_sales
   FROM Employee
   WHERE departmentId = '2')
SELECT d.name AS Department,
       e.name AS Employee,
       e.salary AS Salary
FROM Employee e
JOIN Department d ON e.departmentId = d.id
LEFT JOIN t ON e.Salary = t.max_it
AND e.departmentId = '1'
LEFT JOIN t1 ON e.Salary = t1.max_sales
AND e.departmentId = '2'
WHERE t.max_it IS NOT NULL
  OR t1.max_sales IS NOT NULL;
```

# Task [#]()

```sql

```

# Task [#]()

```sql

```