# Task source
Tasks taken from the site [https://platform.stratascratch.com](https://platform.stratascratch.com)

# Easy

## Task [ID 10128](https://platform.stratascratch.com/coding/10128-count-the-number-of-movies-that-abigail-breslin-nominated-for-oscar)

```sql
SELECT COUNT(*)
FROM oscar_nominees
WHERE nominee = 'Abigail Breslin';
```

<details><summary>Result</summary>
<p>

|count|
|--|
1

</p>
</details>

## Task [ID 9891](https://platform.stratascratch.com/coding/9891-customer-details?code_type=1)

```sql
SELECT first_name,
       last_name,
       city,
       order_details
FROM customers
LEFT JOIN orders ON customers.id = orders.cust_id
ORDER BY first_name,
         order_details ASC;
```

<details><summary>Result</summary>
<p>

first_name | last_name | city | order_details
-- | -- | -- | --
Emma | Isaac | Miami |  
Eva | Lucas | Arizona | Coat
Eva | Lucas | Arizona | Shirts
Eva | Lucas | Arizona | Slipper
Farida | Joseph | San Francisco | Coat
Farida | Joseph | San Francisco | Shirts
Farida | Joseph | San Francisco | Shoes
Farida | Joseph | San Francisco | Skirt
Frank | Jacob | Miami |  
Henry | Jackson | Miami | Shoes
Jack | Aiden | Arizona |  
Jill | Michael | Austin | Coat
Jill | Michael | Austin | Coat
Jill | Michael | Austin | Coat
Jill | Michael | Austin | Dresses
Jill | Michael | Austin | Shoes
Jill | Michael | Austin | Skirt
Jill | Michael | Austin | Suit
Jill | Michael | Austin | Suit
John | Joseph | San Francisco |  
Justin | Alexander | Denver |  
Liam | Samuel | Miami |  
Lili | Oliver | Los Angeles |  
Mark | Thomas | Arizona |  
Mia | Owen | Miami | Boats
Mia | Owen | Miami | Dresses
Mia | Owen | Miami | Jeans
Mia | Owen | Miami | Shirts
Mia | Owen | Miami | Shirts
Mia | Owen | Miami | Skirt
Mia | Owen | Miami | Slipper
Mona | Adrian | Los Angeles |  
William | Daniel | Denver | Shirts
William | Daniel | Denver | Shoes

</p>
</details>

## Task [ID 10299](https://platform.stratascratch.com/coding/10299-finding-updated-records?code_type=1)

```sql
SELECT distinct(id),
       first_name,
       last_name,
       department_ID,
       MAX(salary)
FROM ms_employee_salary
GROUP BY id,
         first_name,
         last_name,
         department_ID;
```

<details><summary>Result</summary>
<p>

id | first_name | last_name | department_id | max
-- | -- | -- | -- | --
53 | Teresa | Cohen | 1001 | 98860
49 | Amber | Harding | 1002 | 77764
25 | Pamela | Matthews | 1005 | 57944
30 | Stephen | Smith | 1001 | 194791
22 | Brittany | Scott | 1002 | 162537
12 | Joshua | Johnson | 1004 | 123082
51 | Theresa | Everett | 1002 | 31404
68 | Antonio | Carpenter | 1002 | 83684
47 | Kimberly | Dean | 1003 | 71416
65 | Deborah | Martin | 1004 | 67389
33 | Peter | Holt | 1002 | 69945
19 | Michael | Ramsey | 1003 | 63159
31 | Kimberly | Brooks | 1003 | 95327
29 | Jason | Olsen | 1006 | 51937
24 | William | Flores | 1003 | 142674
60 | Charles | Pearson | 1004 | 173317
70 | Karen | Fernandez | 1003 | 101238
17 | Jason | Burnett | 1006 | 42525
26 | Allison | Johnson | 1001 | 128782
6 | Natasha | Swanson | 1005 | 90000
75 | Julia | Ramos | 1006 | 105000
39 | Linda | Clark | 1002 | 186781
59 | Kevin | Robinson | 1005 | 100924
9 | Christy | Mitchell | 1001 | 150000
11 | Kevin | Townsend | 1002 | 166861
4 | Patricia | Powell | 1004 | 170000
38 | Nicole | Lewis | 1001 | 114079
32 | Eric | Zimmerman | 1006 | 83093
66 | Dustin | Bush | 1004 | 47567
73 | William | Preston | 1003 | 155225
40 | Colleen | Carrillo | 1004 | 147723
54 | Wesley | Tucker | 1005 | 90221
57 | Patricia | Harmon | 1005 | 147417
72 | Christine | Frye | 1004 | 137244
3 | Kelly | Rosario | 1002 | 42689
42 | Traci | Williams | 1003 | 180000
15 | Anthony | Valdez | 1001 | 96898
7 | Diane | Gordon | 1002 | 74591
61 | Ryan | Brown | 1003 | 120000
14 | John | Coleman | 1001 | 152434
37 | Philip | Gillespie | 1006 | 36424
20 | Cody | Gonzalez | 1004 | 112809
58 | Edward | Sharp | 1005 | 41077
1 | Todd | Wilson | 1006 | 110000
43 | Joseph | Rogers | 1005 | 22800
69 | Ernest | Peterson | 1005 | 115993
48 | Robert | Lynch | 1004 | 117960
2 | Justin | Simon | 1005 | 130000
36 | Jesus | Ward | 1005 | 36078
23 | Angela | Williams | 1004 | 100875
56 | Rachael | Williams | 1002 | 103585
41 | John | George | 1001 | 21642
21 | Stephen | Berry | 1002 | 123617
35 | John | Ball | 1004 | 47795
52 | Kara | Smith | 1004 | 192838
63 | Richard | Sanford | 1001 | 136083
13 | Julie | Sanchez | 1001 | 210000
34 | Justin | Dunn | 1003 | 67992
28 | Alexis | Beck | 1005 | 12260
55 | Michael | Morris | 1005 | 106799
18 | Jeffrey | Harris | 1002 | 20000
8 | Mercedes | Rodriguez | 1005 | 61048
27 | Anthony | Ball | 1003 | 34386
62 | Dale | Hayes | 1005 | 97662
46 | Joshua | Ewing | 1003 | 73088
64 | Danielle | Williams | 1006 | 120000
71 | Kristine | Casey | 1003 | 67651
50 | Victoria | Wilson | 1002 | 176620
5 | Sherry | Golden | 1002 | 44101
74 | Richard | Cole | 1003 | 180361
16 | Briana | Rivas | 1005 | 151668
44 | Trevor | Carter | 1001 | 38670
45 | Kevin | Duncan | 1003 | 45210
10 | Sean | Crawford | 1006 | 190000
67 | Tyler | Green | 1002 | 111085

</p>
</details>

## Task [ID 9917](https://platform.stratascratch.com/coding/9917-average-salaries?code_type=1)

```sql
WITH t AS
  (SELECT department,
          AVG(salary) AS avg_salary
   FROM employee
   GROUP BY department)
SELECT employee.department,
       first_name,
       salary,
       avg_salary
FROM employee
JOIN t ON t.department = employee.department;
```

<details><summary>Result</summary>
<p>

department | first_name | salary | avg_salary
-- | -- | -- | --
Sales | Max | 1300 | 1336.364
Management | Katty | 150000 | 175000
Management | Richerd | 250000 | 175000
Sales | Jennifer | 1000 | 1336.364
Management | George | 100000 | 175000
Sales | Laila | 1000 | 1336.364
Sales | Sarrah | 2000 | 1336.364
Sales | Suzan | 1300 | 1336.364
Sales | Mandy | 1300 | 1336.364
Sales | Britney | 1200 | 1336.364
Sales | Jack | 1300 | 1336.364
Sales | Ben | 1300 | 1336.364
Sales | Tom | 1200 | 1336.364
Sales | Antoney | 1300 | 1336.364
Sales | Morgan | 1200 | 1336.364
Sales | Molly | 1400 | 1336.364
Sales | Nicky | 1400 | 1336.364
Sales | Monika | 1000 | 1336.364
Sales | Mick | 2200 | 1336.364
Audit | Shandler | 1100 | 950
Audit | Jason | 1000 | 950
Audit | Celine | 1000 | 950
Audit | Michale | 700 | 950
Sales | Adam | 1300 | 1336.364
Sales | Mark | 1200 | 1336.364
Sales | John | 1500 | 1336.364
Management | Allen | 200000 | 175000
Sales | Joe | 1000 | 1336.364
Sales | Henry | 2000 | 1336.364
Sales | Sam | 1000 | 1336.364

</p>
</details>

## Task [ID 9913](https://platform.stratascratch.com/coding/9913-order-details?code_type=1)

```sql
SELECT order_details,
       order_date,
       total_order_cost,
       first_name
FROM customers c
JOIN orders o ON c.id = o.cust_id
WHERE c.first_name in ('Jill',
                       'Eva')
ORDER BY c.id ASC;
```

<details><summary>Result</summary>
<p>

order_details | order_date | total_order_cost | first_name
-- | -- | -- | --
Coat | 2019-02-01 | 25 | Jill
Shoes | 2019-03-10 | 80 | Jill
Dresses | 2019-04-03 | 50 | Jill
Coat | 2019-04-04 | 25 | Jill
Coat | 2019-04-19 | 125 | Jill
Suit | 2019-04-19 | 150 | Jill
Suit | 2019-04-01 | 50 | Jill
Skirt | 2019-04-02 | 30 | Jill
Shirts | 2019-01-11 | 60 | Eva
Slipper | 2019-03-11 | 20 | Eva
Coat | 2019-01-11 | 125 | Eva

</p>
</details>

## Task [ID 10061](https://platform.stratascratch.com/coding/10061-popularity-of-hack?code_type=1)

```sql
SELECT location,
       AVG(popularity)
FROM facebook_employees fe
JOIN facebook_hack_survey fhs ON fe.id = fhs.employee_id
GROUP BY LOCATION;
```

<details><summary>Result</summary>
<p>

location | avg
-- | --
India | 7.5
Switzerland | 1
UK | 4.333
USA | 4.6

</p>
</details>

## Task [ID 10308](https://platform.stratascratch.com/coding/10308-salaries-differences?code_type=1)

```sql
SELECT DISTINCT (
                   (SELECT MAX(salary)
                    FROM db_employee
                    WHERE department_id = '4')-
                   (SELECT MAX(salary)
                    FROM db_employee
                    WHERE department_id = '1')) AS diff
FROM db_employee;
```

<details><summary>Result</summary>
<p>

|diff|
|--|
2400

</p>
</details>

## Task [ID 9622](https://platform.stratascratch.com/coding/9622-number-of-bathrooms-and-bedrooms?code_type=1)

```sql
SELECT city,
       property_type,
       AVG(bathrooms),
       AVG(bedrooms)
FROM airbnb_search_details
GROUP BY city,
         property_type;
```

<details><summary>Result</summary>
<p>

city | property_type | avg | avg
-- | -- | -- | --
Chicago | House | 2 | 3
NYC | Condominium | 1 | 1.333
Boston | Condominium | 2 | 2
SF | Apartment | 1 | 2
SF | House | 1.4 | 1.8
LA | Other | 1 | 1
LA | Villa | 2.067 | 2.533
NYC | Townhouse | 1 | 0
LA | Condominium | 1.5 | 1.5
DC | House | 1 | 1
LA | Apartment | 1.143 | 1.143
LA | Bungalow | 1 | 0
NYC | Apartment | 1.117 | 1.25
Chicago | Condominium | 2 | 2
Chicago | Apartment | 2 | 2
NYC | House | 1.4 | 1.8
LA | House | 1.5 | 1.559
NYC | Loft | 1 | 0.5
LA | Cabin | 3 | 1
LA | Townhouse | 2 | 3
Boston | House | 1 | 1
LA | Loft | 1 | 0
Boston | Apartment | 1 | 1

</p>
</details>

## Task [ID 9924](https://platform.stratascratch.com/coding/9924-find-libraries-who-havent-provided-the-email-address-in-2016-but-their-notice-preference-definition-is-set-to-email?code_type=1)

```sql
SELECT DISTINCT home_library_code
FROM library_usage
WHERE circulation_active_year = 2016
  AND notice_preference_definition = 'email'
  AND provided_email_address = 'FALSE'
```

<details><summary>Result</summary>
<p>

|home_library_code|
|--|
E9
X
P7
R3

</p>
</details>