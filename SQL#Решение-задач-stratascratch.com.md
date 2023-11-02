# Tasks source
Tasks taken from the site [https://platform.stratascratch.com](https://platform.stratascratch.com)

# Easy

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

## Task [ID 9653](https://platform.stratascratch.com/coding/9653-count-the-number-of-user-events-performed-by-macbookpro-users?code_type=1)

```sql
SELECT event_name,
       COUNT(event_name)
FROM playbook_events
WHERE device = 'macbook pro'
GROUP BY event_name;
```

<details><summary>Result</summary>
<p>

event_name | count
-- | --
home_page | 8
like_message | 3
login | 3
view_inbox | 3
send_message | 1
search_autocomplete | 3

</p>
</details>

## Task [ID 9663](https://platform.stratascratch.com/coding/9663-find-the-most-profitable-company-in-the-financial-sector-of-the-entire-world-along-with-its-continent?code_type=1)

```sql
SELECT company,
       continent
FROM forbes_global_2010_2014
WHERE sector = 'Financials'
  AND profits =
    (SELECT MAX(profits)
     FROM forbes_global_2010_2014);
```

<details><summary>Result</summary>
<p>

company | continent
-- | --
ICBC | Asia

</p>
</details>

## Task [ID 9688](https://platform.stratascratch.com/coding/9688-churro-activity-date?code_type=1)

```sql
SELECT activity_date,
       pe_description
FROM los_angeles_restaurant_health_inspections
WHERE facility_name = 'STREET CHURROS'
  AND score < 95;
```

<details><summary>Result</summary>
<p>

activity_date | pe_description
-- | --
2017-12-29 | RESTAURANT (0-30) SEATS LOW RISK
2016-12-01 | RESTAURANT (0-30) SEATS LOW RISK
2016-06-16 | RESTAURANT (0-30) SEATS LOW RISK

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

## Task [ID 9972](https://platform.stratascratch.com/coding/9972-find-the-base-pay-for-police-captains?code_type=1)

```sql
SELECT employeename,
       basepay
FROM sf_public_salaries
WHERE jobtitle ilike '%captain%';
```

<details><summary>Result</summary>
<p>

employeename | basepay
-- | --
PATRICIA JACKSON | 99722
TERESA BARRETT | 188328.08
ANNA BROWN | 102571.24
DOUGLAS MCEACHERN | 194566.01
JOHN LOFTUS | 188341.62

</p>
</details>

## Task [ID 9992](https://platform.stratascratch.com/coding/9992-find-artists-that-have-been-on-spotify-the-most-number-of-times?code_type=1)

```sql
SELECT artist,
       COUNT(*)
FROM spotify_worldwide_daily_song_ranking
GROUP BY artist
ORDER BY COUNT DESC;
```

<details><summary>Result</summary>
<p>

artist | count
-- | --
Kendrick Lamar | 9
Ed Sheeran | 5
Migos | 2
Wisin | 2
The Chainsmokers | 2
Matoma | 2
Petit Biscuit | 2
Khalid | 2
Sia | 2
Manuel Turizo | 2
Zara Larsson | 2
Siboy | 1
Haloo Helsinki! | 1
Martin Jensen | 1
Jonas Blue | 1
Sam Smith | 1
Fifth Harmony | 1
Alessia Cara | 1
DJ Snake | 1
Little Mix | 1
Adele | 1
Christina Perri | 1
Katharine McPhee | 1
Noah Cyrus | 1
Sertab Erener | 1
Diva Faune | 1
Jesse McCartney | 1
Murat Boz | 1
XXXTENTACION | 1
Jax Jones | 1
Emma Stone | 1
DJ Khaled | 1
DNCE | 1
Dadju | 1
Post Malone | 1
Martin Garrix | 1
C. Tangana | 1
Ellinoora | 1
Lauv | 1
Girls' Generation | 1
Taylor Swift | 1
Calvin Harris | 1
Passenger | 1
Demi Lovato | 1
Alan Walker | 1
French Montana | 1
Desiigner | 1
Enzo Ortiz | 1
Bruno Mars | 1
Romeo Santos | 1
J-AX | 1
Extreme | 1
G-Eazy | 1
Ofenbach | 1
Jake La Furia | 1
Eartha Kitt | 1
Lartiste | 1
Ariana Grande | 1
Skrillex | 1
Ermal Meta | 1
Piolo Pascual | 1
Still Fresh | 1
Maroon 5 | 1
Sagopa Kajmer | 1
Chris Jeday | 1
Kaaris | 1
Eric Chou | 1
Lil Peep | 1
Selena Gomez | 1
Charlie Puth | 1
Kygo | 1
MYMP | 1
Nicky Jam | 1

</p>
</details>

## Task [ID 10003](https://platform.stratascratch.com/coding/10003-lyft-driver-wages?code_type=1)

```sql
SELECT *
FROM lyft_drivers
WHERE yearly_salary <= 30000
  OR yearly_salary > 70000;
```

<details><summary>Result</summary>
<p>

index | start_date | end_date | yearly_salary
-- | -- | -- | --
10 | 2018-04-25 | 2018-04-28 | 79536
14 | 2015-11-30 | 2018-04-24 | 89270
15 | 2018-05-29 |   | 87766
17 | 2017-05-07 |   | 88828
18 | 2018-11-09 |   | 82993
20 | 2015-04-23 | 2017-01-30 | 71683
22 | 2016-12-25 |   | 85329
23 | 2015-05-11 | 2018-03-29 | 72366
24 | 2018-03-24 | 2019-01-04 | 84812
26 | 2016-05-12 | 2018-10-02 | 88599
27 | 2017-03-26 |   | 85792
29 | 2016-03-30 | 2018-08-10 | 29866
31 | 2016-11-01 |   | 82028
35 | 2018-10-19 | 2018-11-23 | 90920
41 | 2017-06-27 | 2017-12-29 | 90137
47 | 2018-06-12 |   | 76924
49 | 2015-10-06 | 2016-11-27 | 27194
55 | 2016-12-02 |   | 29542
62 | 2017-08-24 | 2019-01-27 | 74691
63 | 2018-07-02 |   | 75327
64 | 2015-08-03 |   | 26376
65 | 2015-04-25 | 2018-01-15 | 29007
68 | 2018-07-22 |   | 88997
71 | 2017-08-03 |   | 85436
72 | 2016-01-09 |   | 72586
73 | 2018-02-14 |   | 85246
75 | 2018-11-04 |   | 91064
76 | 2015-02-08 | 2015-12-15 | 83653
79 | 2016-10-18 |   | 77622
80 | 2017-12-13 | 2018-11-29 | 71852
86 | 2018-03-30 | 2019-03-29 | 70230
89 | 2015-10-18 | 2018-02-03 | 80809
90 | 2017-04-08 |   | 91980
91 | 2015-09-21 | 2018-05-24 | 75975
92 | 2018-12-07 |   | 83824
94 | 2018-06-09 |   | 89381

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

## Task [ID 10087](https://platform.stratascratch.com/coding/10087-find-all-posts-which-were-reacted-to-with-a-heart?code_type=1)

```sql
SELECT DISTINCT post.*
FROM facebook_posts post
JOIN facebook_reactions react ON post.post_id = react.post_id
WHERE reaction = 'heart';
```

<details><summary>Result</summary>
<p>

post_id | poster | post_text | post_keywords | post_date
-- | -- | -- | -- | --
1 | 1 | Lebron James is top class. | [basketball,lebron_james,nba] | 2019-01-02

</p>
</details>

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

## Task [ID 10176](https://platform.stratascratch.com/coding/10176-bikes-last-used?code_type=1)

```sql
SELECT bike_number,
       end_time
FROM dc_bikeshare_q1_2012
WHERE end_time in
    (SELECT MAX(end_time)
     FROM dc_bikeshare_q1_2012
     GROUP BY bike_number);
```

<details><summary>Result</summary>
<p>

bike_number | end_time
-- | --
W00576 | 2012-03-25 10:40:00
W00011 | 2012-03-28 19:11:00
W01215 | 2012-03-12 22:37:00
W00455 | 2012-03-12 20:15:00
W00300 | 2012-02-03 09:16:00
W01352 | 2012-03-30 20:00:00
W00089 | 2012-03-10 16:58:00
W01158 | 2012-02-09 21:45:00
W00653 | 2012-03-29 17:38:00
W01398 | 2012-02-18 09:01:00
W01278 | 2012-03-31 19:28:00
W00356 | 2012-02-22 08:37:00
W00211 | 2012-03-22 17:17:00
W00724 | 2012-01-19 20:45:00
W01006 | 2012-03-31 10:44:00
W00034 | 2012-03-14 17:40:00
W01242 | 2012-03-31 09:24:00
W00688 | 2012-03-23 18:13:00
W01330 | 2012-03-29 15:20:00
W00380 | 2012-01-05 08:34:00
W00932 | 2012-03-16 08:33:00
W01241 | 2012-03-25 14:06:00
W00448 | 2012-03-17 13:40:00
W01296 | 2012-03-14 21:24:00
W00127 | 2012-02-01 08:04:00
W00679 | 2012-02-10 13:09:00
W00345 | 2012-03-14 20:24:00
W01331 | 2012-03-15 19:07:00
W01194 | 2012-03-22 18:30:00
W00191 | 2012-01-08 11:54:00
W01271 | 2012-03-13 07:40:00
W00454 | 2012-02-13 19:00:00
W01023 | 2012-03-20 20:22:00
W00606 | 2012-03-01 18:14:00
W00361 | 2012-03-18 18:33:00
W01213 | 2012-01-01 01:23:00
W00566 | 2012-01-07 21:04:00
W00801 | 2012-03-13 07:15:00
W00573 | 2012-03-23 07:49:00
W01405 | 2012-03-14 07:27:00
W00501 | 2012-03-28 12:54:00
W01336 | 2012-03-22 21:23:00
W00471 | 2012-02-18 15:31:00
W00813 | 2012-02-10 21:46:00
W00506 | 2012-03-12 06:46:00
W01310 | 2012-03-14 23:13:00
W00746 | 2012-03-22 17:05:00
W01284 | 2012-01-17 11:51:00
W00495 | 2012-03-03 14:42:00
W00021 | 2012-02-18 12:29:00
W01309 | 2012-03-06 09:42:00
W00173 | 2012-01-15 20:48:00
W00585 | 2012-02-14 19:20:00
W01048 | 2012-03-31 09:05:00
W00270 | 2012-03-31 12:10:00
W01417 | 2012-02-13 15:24:00
w00644 | 2012-03-26 16:58:00
W01374 | 2012-03-24 11:06:00
W00983 | 2012-01-13 09:12:00
W00412 | 2012-03-02 08:57:00
W00075 | 2012-01-28 16:14:00
W00754 | 2012-01-22 20:24:00
W00092 | 2012-03-12 18:34:00
W00418 | 2012-01-24 11:08:00
W01074 | 2012-01-18 22:23:00
W00926 | 2012-03-21 18:03:00
W00208 | 2012-02-03 19:36:00
W01409 | 2012-02-20 17:13:00
W00763 | 2012-03-15 13:21:00
W00595 | 2012-03-05 07:26:00
W00133 | 2012-01-13 18:05:00
W00888 | 2012-01-10 14:17:00
W01124 | 2012-02-03 19:17:00
W00519 | 2012-02-09 18:02:00
W00395 | 2012-01-24 23:42:00
W01153 | 2012-03-01 18:09:00
W00594 | 2012-01-14 16:27:00
W01307 | 2012-02-08 07:34:00
W01400 | 2012-02-20 08:54:00
W00677 | 2012-03-11 10:21:00
W01155 | 2012-03-21 08:47:00
W00449 | 2012-02-17 19:19:00
W00611 | 2012-03-23 12:24:00
W01226 | 2012-03-23 15:27:00
W01344 | 2012-02-23 00:26:00
W01408 | 2012-03-25 17:03:00
W00426 | 2012-03-21 17:51:00
W00793 | 2012-02-14 14:15:00
W01231 | 2012-03-12 09:02:00
W00497 | 2012-03-21 19:44:00
W00661 | 2012-03-06 12:55:00
W00560 | 2012-03-23 19:40:00
W00590 | 2012-03-28 09:27:00
W01468 | 2012-03-29 21:01:00
W00892 | 2012-01-18 12:18:00
W00522 | 2012-03-27 19:34:00
W00332 | 2012-03-16 11:02:00
W01097 | 2012-03-31 15:37:00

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

# Medium

## Task [ID 9650](https://platform.stratascratch.com/coding/9650-find-the-top-10-ranked-songs-in-2010?code_type=1)

```sql
SELECT group_name,
       song_name,
       year_rank
FROM billboard_top_100_year_end
WHERE YEAR = '2010'
  AND year_rank < 11
GROUP BY group_name,
         song_name,
         year_rank
ORDER BY year_rank;
```

<details><summary>Result</summary>
<p>

group_name | song_name | year_rank
-- | -- | --
KE$HA | TiK ToK | 1
LADY ANTEBELLUM | Need You Now | 2
TRAIN | Hey, Soul Sister | 3
KATY PERRY FEAT. SNOOP DOGG | California Gurls | 4
USHER FEAT. WILL.I.AM | OMG | 5
B.O.B FEAT. HAYLEY WILLIAMS | Airplanes | 6
EMINEM FEAT. RIHANNA | Love The Way You Lie | 7
LADY GAGA | Bad Romance | 8
TAIO CRUZ | Dynamite | 9
TAIO CRUZ FEAT. LUDACRIS | Break Your Heart | 10

</p>
</details>

## Task [ID 9726](https://platform.stratascratch.com/coding/9726-classify-business-type?code_type=1)

```sql
SELECT DISTINCT business_name AS name,
                CASE
                    WHEN business_name ilike '%restaurant%' THEN 'restaurant'
                    WHEN business_name ilike '%school%' THEN 'school'
                    WHEN business_name ilike '%cafe%'
                         OR business_name ilike '%café%'
                         OR business_name ilike '%coffee%' THEN 'cafe'
                    ELSE 'other'
                END AS class
FROM sf_restaurant_health_violations;
```

<details><summary>Result</summary>
<p>

name | class
-- | --
Starbucks | other
TAWAN'S THAI FOOD | other
Burger King 4525 | other
Tacos San Buena | other
BLOWFISH SUSHI | other
Tai Hing Inc. | other
ROYAL GROUND COFFEE | cafe
China Fun Express | other
Home Plate | other
Samiramis Imports | other
Modern Thai Inc. | other
WING HING RESTAURANT | restaurant
Salem Grocery | other
DENMAN MIDDLE SCHOOL | school
Sam Rong Cafe | cafe
Hilton Financial District- Restaurant Seven Fifty | restaurant
Batter Bakery | other
PRESIDIO THEATRE | other
Jay's Cheesesteak | other
Extreme Pizza | other
Events Management @ Legion of Honor | other
Contrada | other
The Castro Republic | other
GOLDEN PRODUCE | other
Subway #36339 | other
Cathead's BBQ | other
The Lord George | other
LOS PANCHOS | other
Golden Wok | other
TSING TAO RESTAURANT | restaurant
Starbucks Coffee Co | cafe
IRVING PIZZA | other
Pho Express | other
Wines of California Wine Bar | other
Pollo Campero | other
Del Popolo LLC | other
Gateway High/Kip Schools | school
Carbon Grill | other
Rock Japanese Cuisine | other
Howard & 6th Street Food Market Inc. | other
Poke Kana | other
Castro Street Chevron | other
Champa Garden | other
Harvest Urban Market | other
ABSINTHE PASTRY | other
STARBUCKS COFFEE CO. #603 | cafe
Earthbar | other
Miller's East Coast Deli | other
Annie's Hot Dogs & Pretzels | other
Let's Be Frank | other
T & L FOOD MARKET | other
Westfield Food Court Scullery | other
Ramzi's Cafe | cafe
Andersen Bakery | other
MONGKOK DIM SUM & RESTAURANT | restaurant
Laguna Café | cafe
Old Siam Thai Restaurant | restaurant
PASITA'S BAKERY | other
T & L Liquor Store Inc. | other
Mixt Greens | other
India Clay Oven Restaurant and Bar | restaurant
Duboce Park Cafe | cafe
Roxanne Cafe | cafe
Dip, LLC | other
Iza Ramen | other
Rotee Express | other
Cafe Insalata | cafe
Azalina's | other
Chez Julien | other
A La Turca | other
Tropisueño | other
Belly Burger | other
Souvla | other
House of Xian Dumpling | other
Pica Pica | other
Hans Coffee Shop | cafe
Seal Rock Inn Restaurant | restaurant
Cadillac Market | other
Crepe and Brioche, Inc. | other
LA VICTORIA BAKERY | other
Park Gyros Castro | other
Straw | other
Tenderloin Market & Deli | other
Prospect | other
Juice Craze | other
Bubble Cafe | cafe
JAVA ON OCEAN | other
Rico Pan | other
AK SUBS | other
Wing Lum Cafe | cafe
PANCHO'S | other
Boos Voni | other
Tacolicious | other
VIP Coffee & Cake Shop | cafe
A Mano | other
Cream | other
7-Eleven, Store 2366-21389F | other
Heritage | other
Rico Pan Bakery | other
Fair Trade Cafe LLC | cafe
Dim Sum Bistro | other
Live Oak School | school
Peet's Coffee & Tea | cafe
Nabe | other
The AA Bakery & Cafe | cafe
Koja Kitchen CA01 | other
City Super | other
California Pizza Kitchen, Inc. | other
Glaze Teriyaki | other
John Chin Elementary School | school
Soo Fong Restaurant | restaurant
Stanford Court Hotel | other
MARTHA & BROS. COFFEE CO | cafe
Yerba Buena Tea Co (formerly Tea Smiths of SF) | other
Brothers Restaurant | restaurant
MV Taurus | other
Marina Meats Inc. | other
JIM'S RESTAURANT | restaurant
Brendas Meat & Three | other
Bayshore Taqueria | other
Roadside Rosy's | other
Coffee Cultures SOMA | cafe
North Point Market | other
MARTIN L. KING MIDDLE SCHOOL | school
Minna SF Group LLC | other
Cabin | other
L & G Vietnamese Sandwich | other
Taco Bell Cantina #31685 | other
DONA TERE'S MARKET | other
Pabu | other
Jersey | other
Ninki Sushi Bar & Restaurant | restaurant
BALBOA HIGH SCHOOL | school
Escape From New York Pizza | other
David's Deli & Bistro | other
Fresca Gardens, Inc | other
ITALIAN AMERICAN SOCIAL CLUB | other
95117 Premium Commissary Room | other
MANIVANH THAI RESTAURANT | restaurant
SAKANA BUNE RESTAURANT | restaurant
Big Fish Little Fish Poke | other
Cecilia's Pizza & Restaurant | restaurant
Clay Oven Indian Cuisine | other
Da Cafe | cafe
Sushi Hon | other
King of Thai Noodle House | other
Little Vietnam Cafe | cafe
IL BORGO | other
Jackson Fillmore Trattoria | other
NORTH BEACH PIZZA | other
S & T Hong Kong Seafood | other
La Quinta Restaurant | restaurant
Maggie Cafe | cafe
Golden Natural Foods | other
Akira Japanese Restaurant | restaurant
Buckhorn Grill | other
Taqueria Dos Charros | other
Wing Lee BBQ Restaurant | restaurant
Man Sung Company | other
Subway 30303 | other
Sutter Pub and Restaurant | restaurant
Pho Huynh Sang | other
HAMANO SUSHI | other
S. F. Gourmet Hot Dog Cart | other
CLEMENT BBQ RESTAURANT | restaurant
MICADO  RESTAURANT | restaurant
Urban Putt | other
AT&T - COMMISARY KITCHEN [145184] | other
West Coast Wine & Cheese | other
Dolores Park Outpost | other
NEW EMMY'S RESTAURANT | restaurant
SRI THAI CUISINE | other
Restaurante Montecristo | restaurant
Great Eastern Restaurant | restaurant
Yummy Sticks | other
Hot Pot Island | other
King of Thai Noodles Cafe | cafe
AT&T Park - Coffee and Ice Cream (5A+5B) | cafe
Jiang Ling Cuisine Restaurant | restaurant
SF BAGEL CO. (KATZ BAGELS) | other
San Francisco Marriott Union Square - Main Kitchen | other
SUBWAY #31419 | other
Roma Pizzeria | other
Lollipot | other
Boss Supermarket | other
Mizutani Sushi Bar | other
Jane the Bakery | other
YUMMA'S MED GRILL | other
The Salvation Army | other
Morning Brew Cafe | cafe
Sharetea | other
Old Blue | other
Elephant Sushi | other
CALIFORNIA PACIFIC MEDICAL CENTER | other
Crepe Cafe | cafe
My Ivy Corp. | other
Tanuki Restaurant | restaurant
Antonelli Brothers Meat, Fish, and Poultry Inc. | other
Cafe Bean | cafe
Ha Nam Ninh Restaurant | restaurant
Project Juice | other
New Regent Cafe | cafe
SENIORE'S PIZZA | other
Cafe Bakery | cafe
PIZZA HUT #758280 | other
Angel Cafe and Deli | cafe
24 Hour Fitness Club, #273 | other
SAFEWAY STORE #964 | other
General Nutrition #302 | other
Cafe Fiore | cafe
Bellissimo Pizza | other
24th and Folsom Eatery | other
Starbucks Coffee | cafe
Rusty's Southern LLC | other
Mi Yucatan | other
CHA-AM RESTAURANT | restaurant
Allstars Cafe Inc | cafe
Veraci Pizza | other
Milkbomb Ice Cream | other
Chowders | other
House of Bagels | other
New Luen Sing Fish Market | other
Dragon Beaux | other
Panuchos | other
SH Dream Inc | other
The Willows | other
Hook a Cook | other
Thai Cottage Restaurant | restaurant
Blue Bottle Coffee | cafe
Golden Kim Tar Restaurant | restaurant
Hong Kong Clay Pot City Restaurant | restaurant
Chinatown Restaurant | restaurant
Bebebar Juice & Sandwich | other
Kuma Sushi + Sake | other
EL POLLO SUPREMO | other
Francisco Middle School | school
SO | other
Tupelo | other
TAQUERIA EL BUEN SABOR | other
Split Bread | other
Pho Luen Fat Bakery & Restaurant | restaurant
Pectopah LLC | other
PEKING WOK RESTAURANT | restaurant
Castagnola's Restaurant | restaurant
Red Jade Restaurant | restaurant
The Grove - Design District | other
Expressions Snack Bar | other
Dragoneats | other
Cafe Broadway | cafe
Toy Boat Dessert Cafe | cafe
Kate O'Brien's | other
SEGAFREDO | other
Hong Kee & Kim | other
The Bindery | other
Surisan | other
J.B.'S PLACE | other
Luke's Local Inc. | other
Flores | other
Southern Comfort Kitchen | other
The Good Life Grocery | other
Keep It, Inc. | other
LA ALTENA | other
Quickly | other
Bursa | other
Washington Bakery & Restaurant | restaurant
In-N-Out Burger | other

</p>
</details>

## Task [ID 9728](https://platform.stratascratch.com/coding/9728-inspections-that-resulted-in-violations?code_type=1)

```sql
SELECT COUNT(*),
       date_part('year', inspection_date) AS date
FROM sf_restaurant_health_violations
WHERE business_name = 'Roxanne Cafe'
  AND violation_id IS NOT NULL
GROUP BY date;
```

<details><summary>Result</summary>
<p>

count | date
-- | --
5 | 2015
2 | 2016
3 | 2018

</p>
</details>

## Task [ID 9781](https://platform.stratascratch.com/coding/9781-find-the-rate-of-processed-tickets-for-each-type?code_type=1)

```sql
SELECT TYPE,
       sum(CASE
               WHEN processed=TRUE THEN 1
               ELSE 0
           END) ::Float / count(*) AS rate
FROM facebook_complaints
GROUP BY TYPE
```

<details><summary>Result</summary>
<p>

type | rate
-- | --
0 | 0.667
1 | 0.667

</p>
</details>

## Task [ID 9782](https://platform.stratascratch.com/coding/9782-customer-revenue-in-march?code_type=1)

```sql
SELECT cust_id,
       sum(total_order_cost) AS total
FROM orders
WHERE EXTRACT('MONTH'
              FROM order_date :: TIMESTAMP) = 3
  AND EXTRACT('YEAR'
              FROM order_date :: TIMESTAMP) = 2019
GROUP BY cust_id
ORDER BY total DESC;
```

<details><summary>Result</summary>
<p>

cust_id | total
-- | --
3 | 210
15 | 150
7 | 80
12 | 20

</p>
</details>

## Task [ID 9894](https://platform.stratascratch.com/coding/9894-employee-and-manager-salaries?code_type=1)

```sql
SELECT emp.first_name,
       emp.salary
FROM employee emp
JOIN employee man ON emp.manager_id = man.id
WHERE emp.salary > man.salary;
```

<details><summary>Result</summary>
<p>

first_name | salary
-- | --
Richerd | 250000

</p>
</details>

## Task [ID 9897](https://platform.stratascratch.com/coding/9897-highest-salary-in-department?code_type=1)

```sql
SELECT first_name,
       department,
       salary
FROM employee
WHERE id in
    (SELECT id
     FROM employee
     WHERE department = 'Audit'
     ORDER BY salary DESC
     LIMIT 1)
  OR id in
    (SELECT id
     FROM employee
     WHERE department = 'Sales'
     ORDER BY salary DESC
     LIMIT 1)
  OR id in
    (SELECT id
     FROM employee
     WHERE department = 'Management'
     ORDER BY salary DESC
     LIMIT 1);
```

<details><summary>Result</summary>
<p>

first_name | department | salary
-- | -- | --
Richerd | Management | 250000
Mick | Sales | 2200
Shandler | Audit | 1100

</p>
</details>

## Task [ID 9905](https://platform.stratascratch.com/coding/9905-highest-target-under-manager?code_type=1)

```sql
SELECT first_name,
       target
FROM salesforce_employees
WHERE manager_id = 13
  AND target =
    (SELECT MAX(target)
     FROM salesforce_employees
     WHERE manager_id = 13);
```

<details><summary>Result</summary>
<p>

first_name | target
-- | --
Nicky | 400
Steve | 400
David | 400

</p>
</details>

## Task [ID 9915](https://platform.stratascratch.com/coding/9915-highest-cost-orders?code_type=1)

```sql
WITH t AS
  (SELECT *
   FROM customers c
   JOIN orders o ON c.id = o.cust_id
   WHERE order_date > '2019-02-01'
     AND order_date < '2019-05-01')
SELECT first_name,
       order_date,
       sum(total_order_cost) AS total
FROM t
GROUP BY first_name,
         order_date
ORDER BY total DESC
LIMIT 1;
```

<details><summary>Result</summary>
<p>

first_name | order_date | total
-- | -- | --
Jill | 2019-04-19 | 275

</p>
</details>

## Task [ID 9942](https://platform.stratascratch.com/coding/9942-largest-olympics?code_type=1)

```sql
SELECT games,
       count(DISTINCT name) atl
FROM olympics_athletes_events
GROUP BY games
ORDER BY atl DESC
LIMIT 1;
```

<details><summary>Result</summary>
<p>

games | atl
-- | --
1924 Summer | 118

</p>
</details>

## Task [ID 9991](https://platform.stratascratch.com/coding/9991-top-ranked-songs?code_type=1)

```sql
SELECT trackname,
       count(*) AS total
FROM spotify_worldwide_daily_song_ranking
WHERE POSITION = 1
GROUP BY trackname
ORDER BY total DESC;
```

<details><summary>Result</summary>
<p>

trackname | total
-- | --
HUMBLE. | 7
Bad and Boujee (feat. Lil Uzi Vert) | 1
Look What You Made Me Do | 1

</p>
</details>

## Task [ID 10026](https://platform.stratascratch.com/coding/10026-find-all-wineries-which-produce-wines-by-possessing-aromas-of-plum-cherry-rose-or-hazelnut?code_type=1)

```sql
SELECT DISTINCT winery
FROM winemag_p1
WHERE lower(description) ~* '(plum|cherry|rose|hazelnut)\y';
```

<details><summary>Result</summary>
<p>

|winery|
|--|
Bella Piazza
Bodega Noemaa de Patagonia
Bodega Norton
Bodegas La Guarda
Boudreaux Cellars
Caligiore
Camlibag
Catalina Sounds
C. Donatiello
Comtesse Therese
Dashwood
Geyser Peak
Goldeneye
Grandes Vinos y Vinedos
Hopler
Il Poggione
La Capilla
La Mannella
Les Belles Collines
Mannina Cellars
Martin Ray
Niebaum-Coppola
Pine Ridge
Roagna
Sullivan
Terra Valentine
Valiano
Vinaria din Vale
Wolffer

</p>
</details>

## Task [ID 10048](https://platform.stratascratch.com/coding/10048-top-businesses-with-most-reviews?code_type=1)

```sql
SELECT name,
       SUM(review_count) AS rev
FROM yelp_business
GROUP BY name
ORDER BY rev DESC
LIMIT 5;
```

<details><summary>Result</summary>
<p>

name | rev
-- | --
Iron Chef | 331
Jacs Dining and Tap House | 197
Grimaldi's Pizzeria | 187
Signs Restaurant | 120
Kassab's | 101

</p>
</details>

## Task [ID 10049](https://platform.stratascratch.com/coding/10049-reviews-of-categories?code_type=1)

```sql
SELECT unnest(STRING_to_array(categories, ';')) AS cat,
       SUM(review_count) total
FROM yelp_business
GROUP BY cat
ORDER BY total DESC;
```

<details><summary>Result</summary>
<p>

cat | total
-- | --
Restaurants | 1703
Food | 508
Pizza | 456
Chinese | 417
Japanese | 350
Gluten-Free | 344
Sushi Bars | 331
American (New) | 242
Italian | 222
Bars | 212
Nightlife | 212
Modern European | 197
Sandwiches | 181
Greek | 176
Shopping | 174
Event Planning & Services | 162
Sports Bars | 151
Health & Medical | 134
Wine & Spirits | 120
American (Traditional) | 120
Vegan | 120
Beer | 120
Canadian (New) | 120
Beauty & Spas | 114
Middle Eastern | 101
Lebanese | 101
Mediterranean | 101
Specialty Food | 96
Venues & Event Spaces | 90
Ice Cream & Frozen Yogurt | 89
Desserts | 87
Buffets | 87
Fast Food | 74
Breakfast & Brunch | 72
Home Services | 65
Doctors | 64
Burgers | 61
Eyewear & Opticians | 60
Optometrists | 60
Asian Fusion | 57
Steakhouses | 56
Professional Services | 55
Ophthalmologists | 52
Local Services | 51
Mexican | 48
Seafood | 46
Dim Sum | 46
Chicken Wings | 46
Hair Salons | 44
Fashion | 43
Nail Salons | 43
Pets | 41
Pet Training | 41
Pet Services | 41
Pet Sitting | 41
Coffee & Tea | 40
French | 40
Internet Service Providers | 35
Utilities | 35
Television Service Providers | 35
Home & Garden | 33
Caterers | 33
Automotive | 32
Pubs | 31
Food Delivery Services | 30
Used | 29
Vintage & Consignment | 29
Thrift Stores | 29
Pet Groomers | 28
Pet Stores | 28
Salad | 27
Personal Chefs | 27
Bagels | 27
Massage | 27
Physical Therapy | 25
Acupuncture | 25
Car Dealers | 25
Cosmetics & Beauty Supply | 24
Hair Extensions | 24
Blow Dry/Out Services | 24
Dry Cleaning & Laundry | 22
Laundry Services | 22
Active Life | 21
Tanning | 20
Halal | 20
Delis | 20
Wholesalers | 20
Skin Care | 20
Kitchen & Bath | 20
Hair Removal | 20
Restaurant Supplies | 20
Spray Tanning | 20
Caribbean | 19
Indian | 19
Sewing & Alterations | 18
Hotels & Travel | 18
Cocktail Bars | 17
Chiropractors | 17
Medical Spas | 17
Libraries | 16
Public Services & Government | 16
Arts & Entertainment | 15
Car Rental | 15
Women's Clothing | 14
Traditional Chinese Medicine | 14
Shaved Ice | 13
Medical Centers | 13
Dog Walkers | 13
Water Stores | 13
Cabinetry | 13
Session Photography | 12
Event Photography | 12
Photographers | 12
Swimwear | 11
Financial Services | 11
Lingerie | 11
Rolfing | 10
Barbeque | 10
Contractors | 9
Bakeries | 8
Naturopathic/Holistic | 8
Cosmetic Dentists | 8
Wine Bars | 8
General Dentistry | 8
Dentists | 8
Real Estate | 8
Vietnamese | 8
Wedding Planning | 8
Fitness & Instruction | 7
Fish & Chips | 7
Laboratory Testing | 7
Pest Control | 7
Furniture Stores | 7
Diagnostic Services | 7
Banks & Credit Unions | 6
Food Trucks | 6
Heating & Air Conditioning/HVAC | 6
Guns & Ammo | 6
Walk-in Clinics | 6
Gun/Rifle Ranges | 6
Home Decor | 6
German | 6
Printing Services | 5
Vape Shops | 5
Electronics | 5
Financial Advising | 5
Property Management | 5
Condominiums | 5
Apartments | 5
Tobacco Shops | 5
Festivals | 5
Notaries | 5
Shipping Centers | 5
Parks | 5
Orthopedists | 4
Trainers | 4
Auto Detailing | 4
Interval Training Gyms | 4
Watch Repair | 4
Furniture Repair | 4
Sports Medicine | 4
Boot Camps | 4
Gyms | 4
Dry Cleaning | 4
Jewelry | 3
Bikes | 3
Home Staging | 3
Interior Design | 3
British | 3
Sporting Goods | 3
Curry Sausage | 3
Men's Clothing | 3
Cafes | 3
Motorcycle Dealers | 3
Schnitzel | 3
Garage Door Services | 3
Metal Fabricators | 3
Hotels | 3
Food Stands | 3
Appliances & Repair | 3
Pilates | 3
Windows Installation | 3
Bike Rentals | 3

</p>
</details>

## Task [ID 10060](https://platform.stratascratch.com/coding/10060-top-cool-votes?code_type=1)

```sql
SELECT business_name,
       review_text
FROM yelp_reviews
WHERE cool =
    (SELECT max(cool)
     FROM yelp_reviews);
```

<details><summary>Result</summary>
<p>

business_name | review_text
-- | --
Roka Akor | I hate to admit it, but it had been a long while since my last visit to Roka Akor. I deserve a hand slap. But last week, I had the perfect excuse to p
Lunardis | This is the nicest grocery store in the city. I actually met my wife at this grocery store while shopping for avocados.

</p>
</details>

## Task [ID 10064](https://platform.stratascratch.com/coding/10064-highest-energy-consumption?code_type=1)

```sql
WITH t AS
  (SELECT *
   FROM fb_eu_energy
   UNION SELECT *
   FROM fb_asia_energy
   UNION SELECT *
   FROM fb_na_energy),
     t1 AS
  (SELECT date, SUM(consumption) AS total
   FROM t
   GROUP BY date)
SELECT *
FROM t1
WHERE total =
    (SELECT MAX(total)
     FROM t1);
```

<details><summary>Result</summary>
<p>

date | total
-- | --
2020-01-06 | 1250
2020-01-07 | 1250

</p>
</details>

## Task [ID 10077](https://platform.stratascratch.com/coding/10077-income-by-title-and-gender?code_type=1)

```sql
WITH t1 AS
  (SELECT worker_ref_id,
          SUM(bonus) AS tb
   FROM sf_bonus
   GROUP BY worker_ref_id),
     t2 AS
  (SELECT *,
          salary + tb AS total
   FROM sf_employee e
   JOIN t1 ON t1.worker_ref_id = e.id)
SELECT sex,
       employee_title,
       AVG(total)
FROM t2
GROUP BY sex,
         employee_title;
```

<details><summary>Result</summary>
<p>

sex | employee_title | avg
-- | -- | --
M | Sales | 4600
F | Manager | 209500
M | Senior Sales | 5350
M | Auditor | 2200

</p>
</details>

## Task [ID 10078](https://platform.stratascratch.com/coding/10078-find-matching-hosts-and-guests-in-a-way-that-they-are-both-of-the-same-gender-and-nationality?code_type=1)

```sql
SELECT DISTINCT h.host_id,
                g.guest_id
FROM airbnb_hosts h
JOIN airbnb_guests g ON h.nationality = g.nationality
AND h.gender = g.gender;
```

<details><summary>Result</summary>
<p>

host_id | guest_id
-- | --
1 | 5
11 | 11
8 | 3
5 | 2
0 | 9
10 | 6
3 | 7
6 | 4
2 | 1
7 | 10
9 | 8
4 | 0

</p>
</details>

## Task [ID 10156](https://platform.stratascratch.com/coding/10156-number-of-units-per-nationality?code_type=1)

```sql
SELECT nationality,
       count(DISTINCT u.unit_id)
FROM airbnb_hosts h
JOIN airbnb_units u ON u.host_id = h.host_id
WHERE age < 30
  AND u.unit_type = 'Apartment'
GROUP BY nationality
ORDER BY COUNT DESC;
```

<details><summary>Result</summary>
<p>

nationality | count
-- | --
USA | 2

</p>
</details>

## Task [ID 10159](https://platform.stratascratch.com/coding/10159-ranking-most-active-guests?code_type=1)

```sql
SELECT id_guest,
       sum(n_messages) AS total_m,
       dense_rank() OVER (
                          ORDER BY sum(n_messages) DESC) AS rank
FROM airbnb_contacts
GROUP BY id_guest
ORDER BY total_m DESC;
```

<details><summary>Result</summary>
<p>

id_guest | total_m | rank
-- | -- | --
882f3764-05cc-436a-b23b-93fea22ea847 | 20 | 1
62d09c95-c3d2-44e6-9081-a3485618227d | 20 | 1
b8831610-31f2-4c58-8ada-63b3601ca476 | 17 | 2
91c2a883-04e3-4bbb-a7bb-620531318ab1 | 17 | 2
6133fb99-2391-4d4b-a077-bae40581f925 | 16 | 3
bdaf2e68-86dd-40d9-a5a1-9cc95ea25d91 | 16 | 3
94139517-e7e9-4afb-8b5d-bb6f306bf751 | 15 | 4
d328a4a0-df5f-4851-a864-a8845b45c1e0 | 15 | 4
9b145027-2723-4c5f-988c-b5118c899912 | 15 | 4
136c10f8-af53-4e5a-a5b3-d9c9c495b166 | 13 | 5
6c541a87-d864-4de8-ae05-70ae57b50976 | 13 | 5
8375dde4-0de9-402c-8833-2127c1504601 | 11 | 6
5dacf820-a573-4ce2-9fd8-0d7ed979b822 | 11 | 6
6a8cf97f-8a77-4b55-b79a-b560bca414a4 | 10 | 7
bd8f3dd6-fecc-479a-a88f-1d0049600e9f | 10 | 7
b2fda15a-89bb-4e6e-ae81-8b21598e2482 | 10 | 7
845e3c1d-6c06-4ef2-ade5-7eecefb56fbe | 9 | 8
5ed478e0-eae9-4537-826a-04ec779c1fd2 | 9 | 8
29ef2346-5fda-45d7-b4ed-eb34967a62b3 | 9 | 8
125242de-91b4-43bd-a926-75ae4b7a9322 | 9 | 8
5c4b64d5-4869-4a02-b36c-c451758559e0 | 8 | 9
ca6a9321-d7f9-42e9-aeb1-5d1832034da0 | 8 | 9
7e309181-e61e-426b-baef-dd031d5660d3 | 8 | 9
25cfc206-89aa-4e63-b2f4-3cbb8631d9fb | 8 | 9
70180687-5888-4946-9578-83ab678cb997 | 8 | 9
d418a1ab-b181-40a7-90fe-7216e40dc354 | 8 | 9
aa9cf5bf-5667-4212-8018-1cb8beee530e | 8 | 9
14f943bb-74e9-458b-be55-203dc7220688 | 8 | 9
67aece73-e112-4e9e-9e05-8a2a94b003b9 | 8 | 9
02f0a750-34da-4268-94e8-f1a371f0460e | 8 | 9
f4602827-8672-4545-8887-43702f8c7ecc | 7 | 10
673af82f-6a4d-4fd5-8485-4459670da9bc | 7 | 10
b6a8b1f9-5b40-4edd-91f3-ee522b0f9e5b | 7 | 10
8af13d02-bd2c-40fd-afd7-e4fe3a6a622e | 6 | 11
fad1a097-a511-4f44-a603-6a271c1f159e | 6 | 11
eaa8118b-aba6-4c25-96cd-c72f01d6b063 | 6 | 11
d61d88ae-7910-4832-8116-aab4603ab3b0 | 5 | 12
bb490ede-8a70-4d61-a2e8-625855a393e2 | 5 | 12
2889fccc-37ab-4a66-8d64-41b31314c7fc | 5 | 12
4ec2c8ec-9325-4b66-a370-820a56fbd1a3 | 5 | 12
d528e24b-7c1f-446f-9bb0-a4ecb77c3acd | 5 | 12
eda96881-7b23-413a-9f6f-b45dc9fe2a5b | 5 | 12
3e6c2466-74fe-44c0-a6f3-dda79755d30a | 5 | 12
8d23aa41-c77c-4bbe-98bc-66abecfefbfe | 5 | 12
176a2fb8-1de3-483a-92a3-34a826a91f5a | 5 | 12
86b39b70-965b-479d-a0b0-719b195acea2 | 5 | 12
72f07b78-99e1-46ac-8452-19dd2053eca3 | 5 | 12
6cbb33d1-6ecc-4f74-8b6a-a43d07d484b6 | 4 | 13
3e6fbc52-3e54-4a74-9ca1-7ce13048aab7 | 4 | 13
70a2c590-f854-4ca6-adf5-03fc081cfddf | 4 | 13
e3cdd90a-8097-4220-9722-2b914d761a84 | 4 | 13
1a66fe1c-fea6-4ec6-96c4-3ea3e0c7815e | 4 | 13
3c3ec192-acd7-4c91-8e82-18cff7d859ec | 4 | 13
0f4ea370-702c-4f08-a00d-98e67c2a3574 | 4 | 13
679d857b-08b8-4748-b703-86735aa42296 | 4 | 13
20418fda-ffb2-46a3-9581-863725497c05 | 4 | 13
a9f7ffb1-4970-492b-b448-4bd9d0fbeef3 | 4 | 13
924f864f-db83-4945-9a65-cf42a657ca68 | 4 | 13
a09bf912-b21d-4859-b194-8512c30695f6 | 4 | 13
b91e6323-bd26-4172-9070-1a4993fdc397 | 4 | 13
a1a53da7-7a33-4693-8568-1d7f2cd32e31 | 4 | 13
f54989cf-459b-409d-be6a-9534a53cc4a9 | 4 | 13
e0d259e6-1b67-4964-a6dc-e8a8c69d3e01 | 4 | 13
a03f86ca-5c44-4e66-8695-71c380cfc48b | 4 | 13
b8285e97-9f11-4aec-bb05-e21f612ee41f | 3 | 14
ffc234be-ca13-4bcb-a472-1c136b800891 | 3 | 14
e8e41881-d3bf-4f1e-b55e-6052eae23ef6 | 3 | 14
598f8459-96f6-4400-8bce-1474757dd589 | 3 | 14
1759c05e-f12a-4eaa-8059-3bcaca443c88 | 3 | 14
9a45a950-b4f7-4f16-abe6-f9286abf2641 | 3 | 14
ebe81cf8-6037-43f2-81d2-fd386f5da74f | 3 | 14
9e5e2865-f257-4d19-9f79-9388ae925ad7 | 3 | 14
2acf0e64-9da0-47c9-b0f9-1eceab379f84 | 3 | 14
c0075f4f-0cb0-489b-9f12-bf1dff573488 | 3 | 14
f1877c99-430e-41e1-818a-713ff82f09da | 3 | 14
eb3500c2-b0b9-4753-8ab3-3fad4d5777f1 | 2 | 15
4995debc-b753-4401-b556-a2bcbb897eba | 2 | 15
e764ddb5-126e-4474-8e4e-4bdc330b51d1 | 2 | 15
37a63847-b09a-4f32-81a5-97cfb8e84c6d | 2 | 15
be8a5e0c-e3fb-4517-a799-e1ed8a05b6e6 | 2 | 15
425aa1ed-82ab-4ecf-b62f-d61e1848706d | 2 | 15
4de8c8ea-728a-467a-aa69-4800e8880c95 | 2 | 15
67c4e87c-8a8f-4da4-a965-b89c9d74666b | 2 | 15
b3e35a8f-5503-4d78-adb8-7693097dfca7 | 2 | 15
0187b377-ad1c-4da4-8a17-568b2c9098f4 | 2 | 15
15eb6f98-98ee-491e-8eeb-b5e2c61bfd8a | 2 | 15
e079182c-7628-4f49-8301-29ff8b4938ec | 2 | 15
996d1871-8986-481b-8bbf-1a1420c68c90 | 2 | 15
0a8e121b-c09c-4de1-abcc-81bce87de29e | 2 | 15
f5ba8f82-682e-4ec9-9c6e-cedc2cd628ca | 2 | 15
7424d151-b449-40e1-9e8f-c258289c581c | 2 | 15
126ed661-fa20-4041-ac16-ec118bbcce3b | 2 | 15
6cb23070-821b-467d-b4d0-af04645a0703 | 2 | 15
18d343e3-0ef0-4bb7-8cd9-b83d3fbbb82f | 2 | 15
ea445eea-3fac-4edd-b1d6-569f57f6abe4 | 1 | 16
b11cd744-101d-409b-9a55-7e151f2e79d5 | 1 | 16

</p>
</details>

## Task [ID 10285](https://platform.stratascratch.com/coding/10285-acceptance-rate-by-date?code_type=1)

```sql

```

<details><summary>Result</summary>
<p>



</p>
</details>

## Task [ID 10322](https://platform.stratascratch.com/coding/10322-finding-user-purchases?code_type=1)

```sql
SELECT distinct(t1.user_id)
FROM amazon_transactions t1
JOIN amazon_transactions t2 ON t1.user_id = t2.user_id
WHERE t1.created_at - t2.created_at BETWEEN 0 AND 7
  AND t1.id != t2.id;
```

<details><summary>Result</summary>
<p>

|user_id|
|--|
117
105
120
100
150
141
122
114
131
112
109
133
111
110
128
129
130
143
103

</p>
</details>

## Task [ID 10352](https://platform.stratascratch.com/coding/10352-users-by-avg-session-time?code_type=1)

```sql
WITH t AS
  (SELECT user_id,
          AVG(EXTRACT(epoch
                      FROM (page_exit - page_load))) AS avg_session_time
   FROM
     (SELECT user_id,
             MAX(CASE
                     WHEN action = 'page_load' THEN timestamp
                 END) AS page_load,
             MIN(CASE
                     WHEN action = 'page_exit' THEN timestamp
                 END) AS page_exit
      FROM facebook_web_log
      GROUP BY user_id,
               DATE_TRUNC('day', timestamp)) sessions
   GROUP BY user_id)
SELECT *
FROM t
WHERE avg_session_time IS NOT NULL;
```

<details><summary>Result</summary>
<p>

user_id | avg_session_time
-- | --
0 | 1883.5
1 | 35

</p>
</details>

## Task [ID 10353](https://platform.stratascratch.com/coding/10353-workers-with-the-highest-salaries?code_type=1)

```sql
SELECT worker_title,
       salary
FROM worker w
JOIN title t ON w.worker_id = t.worker_ref_id
WHERE salary =
    (SELECT salary
     FROM worker
     ORDER BY salary DESC
     LIMIT 1);
```

<details><summary>Result</summary>
<p>

worker_title | salary
-- | --
Asst. Manager | 500000
Manager | 500000

</p>
</details>

## Task [ID 10354](https://platform.stratascratch.com/coding/10354-most-profitable-companies?code_type=1)

```sql
SELECT company,
       SUM(profits) AS prof
FROM forbes_global_2010_2014
GROUP BY company
ORDER BY prof DESC
LIMIT 3;
```

<details><summary>Result</summary>
<p>

company | prof
-- | --
ICBC | 42.7
Gazprom | 39
Apple | 37

</p>
</details>

# Hard

## Task [ID 514](https://platform.stratascratch.com/coding/514-marketing-campaign-success-advanced?code_type=1)

```sql

```

<details><summary>Result</summary>
<p>



</p>
</details>

## Task [ID 9632](https://platform.stratascratch.com/coding/9632-host-popularity-rental-prices?code_type=1)

```sql

```

<details><summary>Result</summary>
<p>



</p>
</details>

## Task [ID 9814](https://platform.stratascratch.com/coding/9814-counting-instances-in-text?code_type=1)

```sql

```

<details><summary>Result</summary>
<p>



</p>
</details>

## Task [ID 10046](https://platform.stratascratch.com/coding/10046-top-5-states-with-5-star-businesses?code_type=1)

```sql

```

<details><summary>Result</summary>
<p>



</p>
</details>

## Task [ID 10284](https://platform.stratascratch.com/coding/10284-popularity-percentage?code_type=1)

```sql

```

<details><summary>Result</summary>
<p>



</p>
</details>

## Task [ID 10300](https://platform.stratascratch.com/coding/10300-premium-vs-freemium?code_type=1)

```sql

```

<details><summary>Result</summary>
<p>



</p>
</details>

## Task [ID 10319](https://platform.stratascratch.com/coding/10319-monthly-percentage-difference?code_type=1)

```sql

```

<details><summary>Result</summary>
<p>



</p>
</details>