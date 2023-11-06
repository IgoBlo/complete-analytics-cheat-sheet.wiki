# Tasks source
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

# Task [#6 department-highest-salary](https://leetcode.com/problems/department-highest-salary)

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

# Task [#7 department-top-three-salaries](https://leetcode.com/problems/department-top-three-salaries)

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

# Task [#8 employee-bonus](https://leetcode.com/problems/employee-bonus)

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

# Task [#10 customer-placing-the-largest-number-of-orders](https://leetcode.com/problems/customer-placing-the-largest-number-of-orders)

```sql
WITH t AS
  (SELECT customer_number,
          count(*) AS cns
   FROM Orders
   GROUP BY customer_number
   ORDER BY cns DESC
   LIMIT 1)
SELECT customer_number
FROM t;
```

# Task [#11 big-countries](https://leetcode.com/problems/big-countries)

```sql
SELECT name,
       population,
       area
FROM World
WHERE area >= 3000000
  OR population >= 25000000;
```

# Task [#12 classes-more-than-5-students](https://leetcode.com/problems/classes-more-than-5-students)

```sql
WITH t AS
  (SELECT CLASS,
          count(*) AS s
   FROM Courses
   GROUP BY CLASS
   HAVING s >= 5)
SELECT CLASS
FROM t;
```

# Task [#13 sales-person](https://leetcode.com/problems/sales-person)

```sql
SELECT name
FROM SalesPerson
WHERE sales_id not in
    (SELECT sales_id
     FROM Company
     NATURAL JOIN Orders
     WHERE name = 'RED')
```

# Task [#14 attention-coders-determine-if-three-sides-form-a-triangle-beats-98-54](https://leetcode.com/problems/triangle-judgement)

```sql
SELECT *,
       IF(x+y>z
          AND y+z>x
          AND z+x>y, "Yes", "No") AS triangle
FROM Triangle
```

# Task [#15 actors-and-directors-who-cooperated-at-least-three-times](https://leetcode.com/problems/actors-and-directors-who-cooperated-at-least-three-times)

```sql
SELECT distinct(actor_id),
       director_id
FROM ActorDirector
GROUP BY actor_id,
         director_id
HAVING count(timestamp) >= 3;
```

# Task [#16 product-sales-analysis-i](https://leetcode.com/problems/product-sales-analysis-i)

```sql
SELECT product_name,
       YEAR,
       price
FROM Sales s
JOIN Product p ON p.product_id = s.product_id
GROUP BY s.sale_id;
```

# Task [#17 not-boring-movies](https://leetcode.com/problems/not-boring-movies)

```sql
SELECT *
FROM Cinema
WHERE description != "boring"
  AND mod(id, 2) != 0
ORDER BY rating DESC;
```

# Task [#18 employees-whose-manager-left-the-company](https://leetcode.com/problems/employees-whose-manager-left-the-company)

```sql
SELECT employee_id
FROM Employees
WHERE manager_id IS NOT NULL
  AND salary < 30000
  AND manager_id not in
    (SELECT employee_id
     FROM Employees)
ORDER BY employee_id;
```

# Task [#19 group-sold-products-by-the-date](https://leetcode.com/problems/group-sold-products-by-the-date)

```sql
SELECT sell_date,
       count(DISTINCT product) AS num_sold,
       GROUP_CONCAT(DISTINCT product
                    ORDER BY product ASC separator ',') AS products
FROM Activities
GROUP BY sell_date
ORDER BY sell_date;
```

# Task [#20 fix-names-in-a-table](https://leetcode.com/problems/fix-names-in-a-table)

```sql
SELECT user_id,
       CONCAT(UPPER(LEFT(name, 1)), LOWER(SUBSTRING(name, 2))) AS name
FROM Users
ORDER BY user_id;
```

# Task [#21 find-followers-count](https://leetcode.com/problems/find-followers-count)

```sql
SELECT user_id,
       count(user_id) AS followers_count
FROM Followers
GROUP BY user_id
ORDER BY user_id ASC;
```