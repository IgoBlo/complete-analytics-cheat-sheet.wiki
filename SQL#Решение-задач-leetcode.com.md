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
  (SELECT max(salary) AS max_sal,
          departmentId AS di
   FROM Employee
   GROUP BY departmentId)
SELECT d.name AS Department,
       e.name AS Employee,
       e.salary AS Salary
FROM Employee e
JOIN Department d ON e.departmentId = d.id
LEFT JOIN t ON e.Salary = t.max_sal AND d.id = t.di
WHERE t.max_sal IS NOT NULL;
```

# Task [#7 department-top-three-salaries](https://leetcode.com/problems/department-top-three-salaries/)

```sql
SELECT d.name AS Department,
       e.name AS Employee,
       e.salary AS Salary
FROM Employee e
JOIN Department d ON e.departmentId = d.id
WHERE
    (SELECT COUNT(DISTINCT Salary)
     FROM Employee
     WHERE Salary > e.Salary
       AND DepartmentId = d.Id ) < 3
  AND e.DepartmentId = d.Id
ORDER BY d.Id,
         e.Salary DESC;
```

# Task [#8 employee-bonus](https://leetcode.com/problems/employee-bonus/)

```sql
WITH t AS
  (SELECT e.name AS name,
          b.bonus AS bonus
   FROM Employee e
   LEFT JOIN Bonus b ON e.empId = b.empId)
SELECT *
FROM t
WHERE bonus < 1000
  OR bonus IS NULL;
```

# Task [#9 find-customer-referee](https://leetcode.com/problems/find-customer-referee)

```sql
SELECT name
FROM Customer
WHERE referee_id != 2
  OR referee_id IS NULL;
```

# Task [#10 ]()

```sql

```