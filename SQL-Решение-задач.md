# Источник задач
Задачи взяты с [https://sql-academy.org](https://sql-academy.org)

# Схема и таблицы БД
![image](https://user-images.githubusercontent.com/33627510/220900823-7b4c8132-ae6b-4f9c-9d67-629aeb8de407.png)

<details><summary>Company</summary>
<p>

id | name
-- | --
1 | Don_avia
2 | Aeroflot
3 | Dale_avia
4 | air_France
5 | British_AW

</p>
</details>
<details><summary>Trip</summary>
<p>

id | company | plane | town_from | town_to | time_out | time_in
-- | -- | -- | -- | -- | -- | --
1100 | 4 | Boeing | Rostov | Paris | 1900-01-01T14:30:00.000Z | 1900-01-01T17:50:00.000Z
1101 | 4 | Boeing | Paris | Rostov | 1900-01-01T08:12:00.000Z | 1900-01-01T11:45:00.000Z
1123 | 3 | TU-154 | Rostov | Vladivostok | 1900-01-01T16:20:00.000Z | 1900-01-02T03:40:00.000Z
1124 | 3 | TU-154 | Vladivostok | Rostov | 1900-01-01T09:00:00.000Z | 1900-01-01T19:50:00.000Z
1145 | 2 | IL-86 | Moscow | Rostov | 1900-01-01T09:35:00.000Z | 1900-01-01T11:23:00.000Z
1146 | 2 | IL-86 | Rostov | Moscow | 1900-01-01T17:55:00.000Z | 1900-01-01T20:01:00.000Z
1181 | 1 | TU-134 | Rostov | Moscow | 1900-01-01T06:12:00.000Z | 1900-01-01T08:01:00.000Z
1182 | 1 | TU-134 | Moscow | Rostov | 1900-01-01T12:35:00.000Z | 1900-01-01T14:30:00.000Z
1187 | 1 | TU-134 | Rostov | Moscow | 1900-01-01T15:42:00.000Z | 1900-01-01T17:39:00.000Z
1188 | 1 | TU-134 | Moscow | Rostov | 1900-01-01T22:50:00.000Z | 1900-01-02T00:48:00.000Z
1195 | 1 | TU-154 | Rostov | Moscow | 1900-01-01T23:30:00.000Z | 1900-01-02T01:11:00.000Z
1196 | 1 | TU-154 | Moscow | Rostov | 1900-01-01T04:00:00.000Z | 1900-01-01T05:45:00.000Z
7771 | 5 | Boeing | London | Singapore | 1900-01-01T01:00:00.000Z | 1900-01-01T11:00:00.000Z
7772 | 5 | Boeing | Singapore | London | 1900-01-01T12:00:00.000Z | 1900-01-02T02:00:00.000Z
7773 | 5 | Boeing | London | Singapore | 1900-01-01T03:00:00.000Z | 1900-01-01T13:00:00.000Z
7774 | 5 | Boeing | Singapore | London | 1900-01-01T14:00:00.000Z | 1900-01-02T06:00:00.000Z
7775 | 5 | Boeing | London | Singapore | 1900-01-01T09:00:00.000Z | 1900-01-01T20:00:00.000Z
7776 | 5 | Boeing | Singapore | London | 1900-01-01T18:00:00.000Z | 1900-01-02T08:00:00.000Z
7777 | 5 | Boeing | London | Singapore | 1900-01-01T18:00:00.000Z | 1900-01-02T06:00:00.000Z
7778 | 5 | Boeing | Singapore | London | 1900-01-01T22:00:00.000Z | 1900-01-02T12:00:00.000Z
8881 | 5 | Boeing | London | Paris | 1900-01-01T03:00:00.000Z | 1900-01-01T04:00:00.000Z
8882 | 5 | Boeing | Paris | London | 1900-01-01T22:00:00.000Z | 1900-01-01T23:00:00.000Z

</p>
</details>
</details>
<details><summary>Pass_in_trip</summary>
<p>

id | trip | passenger | place
-- | -- | -- | --
1 | 1100 | 1 | 1a
2 | 1123 | 3 | 2a
3 | 1123 | 1 | 4c
4 | 1123 | 6 | 4b
5 | 1124 | 2 | 2d
6 | 1145 | 3 | 2c
7 | 1181 | 1 | 1a
8 | 1181 | 6 | 1b
9 | 1181 | 8 | 3c
10 | 1181 | 5 | 1b
11 | 1182 | 5 | 4b
12 | 1187 | 8 | 3a
13 | 1188 | 8 | 3a
14 | 1182 | 9 | 6d
15 | 1145 | 5 | 1d
16 | 1187 | 10 | 3d
17 | 8882 | 37 | 1a
18 | 7771 | 37 | 1c
19 | 7772 | 37 | 1a
20 | 8881 | 37 | 1d
21 | 7778 | 10 | 2a
22 | 7772 | 10 | 3a
23 | 7771 | 11 | 4a
24 | 7771 | 11 | 1b
25 | 7771 | 11 | 5a
26 | 7772 | 12 | 1d
27 | 7773 | 13 | 2d
28 | 7772 | 13 | 1b
29 | 8882 | 14 | 3d
30 | 7771 | 14 | 4d
31 | 7771 | 14 | 5d
32 | 7772 | 14 | 1c

</p>
</details>
</details>
<details><summary>Passenger</summary>
<p>

id | name
-- | --
1 | Bruce Willis
2 | George Clooney
3 | Kevin Costner
4 | Donald Sutherland
5 | Jennifer Lopez
6 | Ray Liotta
7 | Samuel L. Jackson
8 | Nikole Kidman
9 | Alan Rickman
10 | Kurt Russell
11 | Harrison Ford
12 | Russell Crowe
13 | Steve Martin
14 | Michael Caine
15 | Angelina Jolie
16 | Mel Gibson
17 | Michael Douglas
18 | John Travolta
19 | Sylvester Stallone
20 | Tommy Lee Jones
21 | Catherine Zeta-Jones
22 | Antonio Banderas
23 | Kim Basinger
24 | Sam Neill
25 | Gary Oldman
26 | ClINT Eastwood
27 | Brad Pitt
28 | Johnny Depp
29 | Pierce Brosnan
30 | Sean Connery
31 | Bruce Willis
37 | Mullah Omar

</p>
</details>

## Задача №1
### Дано
* Вывести имена всех людей, которые есть в базе данных авиакомпаний
* Поля в результирующей таблице: **name**
### Решение задачи №1
```sql
select name from passenger;
```

<details><summary>Результат выполнения №1</summary>
<p>

|№ | name |
| --- | --- |
1 | Bruce Willis
2 | George Clooney
3 | Kevin Costner
4 | Donald Sutherland
5 | Jennifer Lopez
6 | Ray Liotta
7 | Samuel L. Jackson
8 | Nikole Kidman
9 | Alan Rickman
10 | Kurt Russell
11 | Harrison Ford
12 | Russell Crowe
13 | Steve Martin
14 | Michael Caine
15 | Angelina Jolie
16 | Mel Gibson
17 | Michael Douglas
18 | John Travolta
19 | Sylvester Stallone
20 | Tommy Lee Jones
21 | Catherine Zeta-Jones
22 | Antonio Banderas
23 | Kim Basinger
24 | Sam Neill
25 | Gary Oldman
26 | ClINT Eastwood
27 | Brad Pitt
28 | Johnny Depp
29 | Pierce Brosnan
30 | Sean Connery
31 | Bruce Willis
32 | Mullah Omar

</p>
</details>

## Задача №2
### Дано
* Вывести названия всеx авиакомпаний
* Поля в результирующей таблице: **name**
### Решение задачи №2
```sql
select name from company;
```

<details><summary>Результат выполнения №2</summary>
<p>

|name|
|--|
Don_avia
Aeroflot
Dale_avia
air_France
British_AW

</p>
</details>

## Задача №3
### Дано
* Вывести все рейсы, совершенные из Москвы
* Поля в результирующей таблице:*
### Решение задачи №3
```sql
select * from Trip
    where town_from = 'Moscow';
```

<details><summary>Результат выполнения №3</summary>
<p>

id | company | plane | town_from | town_to | time_out | time_in
-- | -- | -- | -- | -- | -- | --
1145 | 2 | IL-86 | Moscow | Rostov | 1900-01-01T09:35:00.000Z | 1900-01-01T11:23:00.000Z
1182 | 1 | TU-134 | Moscow | Rostov | 1900-01-01T12:35:00.000Z | 1900-01-01T14:30:00.000Z
1188 | 1 | TU-134 | Moscow | Rostov | 1900-01-01T22:50:00.000Z | 1900-01-02T00:48:00.000Z
1196 | 1 | TU-154 | Moscow | Rostov | 1900-01-01T04:00:00.000Z | 1900-01-01T05:45:00.000Z

</p>
</details>

## Задача №4
### Дано
* Вывести имена людей, которые заканчиваются на "man"
* Поля в результирующей таблице: **name**
### Решение задачи №4
```SQL
select name from Passenger
    where name like '%man';
```
<details><summary>Результат выполнения №4</summary>
<p>

|name|
|--|
Nikole Kidman
Alan Rickman
Gary Oldman

</p>
</details>

## Задача №5
### Дано
* Вывести количество рейсов, совершенных на TU-134
* Поля в результирующей таблице: **count**
### Решение задачи №5
```sql
select count(plane) as count from Trip
    where plane = 'TU-134';
```
<details><summary>Результат выполнения №5</summary>
<p>

|count|
|--|
1 | 4

</p>
</details>

## Задача №6
### Дано
* Какие компании совершали перелеты на Boeing
* Поля в результирующей таблице: **name**
### Решение задачи №6
```sql
select distinct name from Company
    join Trip on Trip.company = Company.id 
    where Trip.plane = 'Boeing';
```
<details><summary>Результат выполнения №6</summary>
<p>

|name|
|--|
air_France
British_AW

</p>
</details>

## Задача №7
### Дано
* Вывести все названия самолётов, на которых можно улететь в Москву (Moscow)
* Поля в результирующей таблице: **plane**

### Решение задачи №7
```sql
select distinct plane from Trip 
    where town_to = 'Moscow';
```
<details><summary>Результат выполнения №7</summary>
<p>

|plane|
|--|
IL-86
TU-134
TU-154

</p>
</details>

## Задача №8
### Дано
* В какие города можно улететь из Парижа (Paris) и сколько времени это займёт?
* Поля в результирующей таблице: **town_to**, **flight_time**
### Решение задачи №8
```sql
select town_to, TIMEDIFF(time_in,time_out) as flight_time from Trip
    where town_from = 'Paris';
```
<details><summary>Результат выполнения №8</summary>
<p>

town_to | flight_time
-- | --
Rostov | 03:33:00
London | 01:00:00

</p>
</details>

## Задача №9
### Дано
* Какие компании организуют перелеты с Владивостока (Vladivostok)?
* Поля в результирующей таблице: **name**
### Решение задачи №9
```sql
select distinct name from Company 
    join Trip on Trip.company = Company.id
    where town_from = 'Vladivostok';
```
<details><summary>Результат выполнения №9</summary>
<p>
<html>
<body>
<!--StartFragment-->

|name|
|--|
Dale_avia

</p>
</details>

## Задача №10
### Дано
* 
### Решение задачи №10
```sql
select * from Trip 
    where time_out between '1900-01-01 10:00:00'  and '1900-01-01 14:00:00';
```
<details><summary>Результат выполнения №10</summary>
<p>

id | company | plane | town_from | town_to | time_out | time_in
-- | -- | -- | -- | -- | -- | --
1182 | 1 | TU-134 | Moscow | Rostov | 1900-01-01T12:35:00.000Z | 1900-01-01T14:30:00.000Z
7772 | 5 | Boeing | Singapore | London | 1900-01-01T12:00:00.000Z | 1900-01-02T02:00:00.000Z
7774 | 5 | Boeing | Singapore | London | 1900-01-01T14:00:00.000Z | 1900-01-02T06:00:00.000Z

</p>
</details>

## Задача №11
### Дано
* Вывести пассажиров с самым длинным именем
* Поля в результирующей таблице: **name**
### Решение задачи №11
```sql
select name from Passenger
    order by LENGTH(name) desc
    limit 1;
```
<details><summary>Результат выполнения №11</summary>
<p>

|name|
|--|
Catherine Zeta-Jones

</p>
</details>

## Задача №12
### Дано
* Вывести id и количество пассажиров для всех прошедших полётов
* Поля в результирующей таблице: **trip**,**count**
### Решение задачи №12
```sql
select Trip.id as trip, count(Passenger.id) as count from Trip
    join Pass_in_trip on Pass_in_trip.trip = Trip.id 
    join Passenger on Passenger.id = Pass_in_trip.passenger
    group by Trip.id; 
```
<details><summary>Результат выполнения №12</summary>
<p>

trip | count
-- | --
1100 | 1
1123 | 3
1124 | 1
1145 | 2
1181 | 4
1182 | 2
1187 | 2
1188 | 1
8882 | 2
7771 | 6
7772 | 5
8881 | 1
7778 | 1
7773 | 1

</p>
</details>

## Задача №13
### Дано
* Вывести имена людей, у которых есть полный тёзка среди пассажиров
* Поля в результирующей таблице: **name**
### Решение задачи №13
```sql
select name from Passenger
    group by name 
    having count(name) > 1;
```
<details><summary>Результат выполнения №13</summary>
<p>

|name|
|--|
Bruce Willis

</p>
</details>

## Задача №14
### Дано
* В какие города летал Bruce Willis
* Поля в результирующей таблице: **town_to**
### Решение задачи №14
```sql
select town_to from Trip
    join Pass_in_trip on Pass_in_trip.trip = Trip.id
    join Passenger on Pass_in_trip.passenger = Passenger.id
    where Passenger.name = 'Bruce Willis';
```
<details><summary>Результат выполнения №14</summary>
<p>

|town_to|
|--|
Paris
Vladivostok
Moscow

</p>
</details>

## Задача №15
### Дано
* Выведите дату и время прилёта пассажира Стив Мартин (Steve Martin) в Лондон (London)
* Поля в результирующей таблице: **time_in**
### Решение задачи №15
```sql
select time_in from Trip 
    join Pass_in_trip on Trip.id = Pass_in_trip.trip 
    join Passenger on Passenger.id = Pass_in_trip.passenger 
    where Passenger.name = 'Steve Martin' and Trip.town_to = 'London';
```
<details><summary>Результат выполнения №15</summary>
<p>

|time_in|
|--|
1900-01-02T02:00:00.000Z

</p>
</details>

## Задача №16
### Дано
* Вывести отсортированный по количеству перелетов (по убыванию) и имени (по возрастанию) список пассажиров, совершивших хотя бы 1 полет.
* Поля в результирующей таблице: **name**, **count**
### Решение задачи №16
```sql
select Passenger.name, count(*) as count from Pass_in_trip
    join Passenger on Passenger.id = Pass_in_trip.passenger
    group by Pass_in_trip.passenger  
    having count(Pass_in_trip.trip) > 0
    order by count(Pass_in_trip.trip) desc, name asc;
```
<details><summary>Результат выполнения №16</summary>
<p>

name | count
-- | --
Michael Caine | 4
Mullah Omar | 4
Bruce Willis | 3
Harrison Ford | 3
Jennifer Lopez | 3
Kurt Russell | 3
Nikole Kidman | 3
Kevin Costner | 2
Ray Liotta | 2
Steve Martin | 2
Alan Rickman | 1
George Clooney | 1
Russell Crowe | 1

</p>
</details>

# Схема и таблица БД
![image](https://user-images.githubusercontent.com/33627510/221130341-f7f338d6-b805-4656-ad0f-21fd87f39940.png)

<details><summary>FamilyMembers</summary>
<p>

member_id | status | member_name | birthday
-- | -- | -- | --
1 | father | Headley Quincey | 1960-05-13T00:00:00.000Z
2 | mother | Flavia Quincey | 1963-02-16T00:00:00.000Z
3 | son | Andie Quincey | 1983-06-05T00:00:00.000Z
4 | daughter | Lela Quincey | 1985-06-07T00:00:00.000Z
5 | daughter | Annie Quincey | 1988-04-10T00:00:00.000Z
6 | father | Ernest Forrest | 1961-09-11T00:00:00.000Z
7 | mother | Constance Forrest | 1968-09-06T00:00:00.000Z

</p>
</details>
<details><summary>Payments</summary>
<p>

payment_id | date | family_member | good | amount | unit_price
-- | -- | -- | -- | -- | --
1 | 2005-02-12T00:00:00.000Z | 1 | 1 | 1 | 2000
2 | 2005-03-23T00:00:00.000Z | 2 | 1 | 1 | 2100
3 | 2005-05-14T00:00:00.000Z | 3 | 4 | 5 | 20
4 | 2005-07-22T00:00:00.000Z | 4 | 5 | 1 | 350
5 | 2005-07-26T00:00:00.000Z | 4 | 7 | 2 | 150
6 | 2005-02-20T00:00:00.000Z | 5 | 6 | 1 | 100
7 | 2005-07-30T00:00:00.000Z | 2 | 6 | 1 | 120
8 | 2005-09-12T00:00:00.000Z | 2 | 16 | 1 | 5500
9 | 2005-09-30T00:00:00.000Z | 5 | 15 | 1 | 230
10 | 2005-10-27T00:00:00.000Z | 5 | 15 | 1 | 230
11 | 2005-11-28T00:00:00.000Z | 5 | 15 | 1 | 250
12 | 2005-12-22T00:00:00.000Z | 5 | 15 | 1 | 250
13 | 2005-08-11T00:00:00.000Z | 3 | 13 | 1 | 2200
14 | 2005-10-23T00:00:00.000Z | 2 | 14 | 1 | 66000
15 | 2005-02-03T00:00:00.000Z | 1 | 9 | 5 | 8
16 | 2005-03-11T00:00:00.000Z | 1 | 9 | 5 | 7
17 | 2005-03-18T00:00:00.000Z | 2 | 9 | 3 | 8
18 | 2005-04-20T00:00:00.000Z | 1 | 9 | 8 | 8
19 | 2005-05-13T00:00:00.000Z | 1 | 9 | 5 | 7
20 | 2005-06-11T00:00:00.000Z | 2 | 9 | 3 | 150
21 | 2006-01-12T00:00:00.000Z | 3 | 10 | 1 | 100
22 | 2006-03-12T00:00:00.000Z | 1 | 5 | 3 | 10
23 | 2005-06-05T00:00:00.000Z | 1 | 8 | 1 | 300
24 | 2005-06-20T00:00:00.000Z | 3 | 6 | 8 | 150

</p>
</details>
<details><summary>Goods</summary>
<p>

good_id | good_name | type
-- | -- | --
1 | apartment fee | 1
2 | phone fee | 1
3 | bread | 2
4 | milk | 2
5 | red caviar | 3
6 | cinema | 4
7 | black caviar | 3
8 | cough tablets | 5
9 | potato | 2
10 | pineapples | 3
11 | television | 8
12 | vacuum cleaner | 8
13 | jacket | 7
14 | fur coat | 7
15 | music school fee | 6
16 | english school fee | 6

</p>
</details>
<details><summary>GoodTypes</summary>
<p>

good_type_id | good_type_name
-- | --
1 | communal payments
2 | food
3 | delicacies
4 | entertainment
5 | treatment
6 | education
7 | clothes
8 | equipment

</p>
</details>

## Задача №17
### Дано
* Определить, сколько потратил в 2005 году каждый из членов семьи
* Поля в результирующей таблице: **member_name**, **status**, **costs**
### Решение задачи №17
```sql
select FamilyMembers.member_name, FamilyMembers.status, SUM(amount*unit_price) as costs from FamilyMembers
    join Payments on Payments.family_member = FamilyMembers.member_id 
    where year(Payments.date) = 2005
    group by member_name, status;
```
<details><summary>Результат выполнения №17</summary>
<p>

member_name | status | costs
-- | -- | --
Headley Quincey | father | 2474
Flavia Quincey | mother | 74194
Andie Quincey | son | 3500
Lela Quincey | daughter | 650
Annie Quincey | daughter | 1060

</p>
</details>

## Задача №18
### Дано
* Узнать, кто старше всех в семьe
* Поля в результирующей таблице: **member_name**
### Решение задачи №18
```sql
select member_name from FamilyMembers
    order by birthday asc
    limit 1;
```
### Альтернативное решение задачи №18 (с вложенным запросом)
```sql
select member_name from FamilyMembers
    where birthday = (select MIN(birthday) from FamilyMembers);
```
<details><summary>Результат выполнения №18</summary>
<p>

|member_name|
|--|
Headley Quincey

</p>
</details>

## Задача №19
### Дано
* Определить, кто из членов семьи покупал картошку (potato)
* Поля в результирующей таблице: **status**
### Решение задачи №19
```sql
select distinct status from FamilyMembers
    join Payments on FamilyMembers.member_id = Payments.family_member 
    join Goods on Payments.good = Goods.good_id 
    where Goods.good_name = 'potato';
```
<details><summary>Результат выполнения №19</summary>
<p>

|status|
|--|
father
mother

</p>
</details>

## Задача №20
### Дано
* Сколько и кто из семьи потратил на развлечения (entertainment). Вывести статус в семье, имя, сумму
* Поля в результирующей таблице: **status**, **member_name**, **costs**
### Решение задачи №20
```sql
select FamilyMembers.status, FamilyMembers.member_name, SUM(Payments.amount*Payments.unit_price) as costs from FamilyMembers
    join Payments on FamilyMembers.member_id = Payments.family_member
    join Goods on Goods.good_id = Payments.good 
    join GoodTypes on Goods.type = GoodTypes.good_type_id 
    where GoodTypes.good_type_name  = 'entertaiment'
    group by FamilyMembers.status, FamilyMembers.member_name;
```
<details><summary>Результат выполнения №20</summary>
<p>



</p>
</details>

## Задача №21
### Дано
* Определить товары, которые покупали более 1 раза
* Поля в результирующей таблице: **good_name**
### Решение задачи №21
```sql
select good_name from Goods 
    join Payments on Goods.good_id  = Payments.good
    group by Payments.good
    having count(Payments.good) > 1;
```
<details><summary>Результат выполнения №21</summary>
<p>

|good_name|
|--|
1 | apartment fee
2 | red caviar
3 | cinema
4 | music school fee
5 | potato

</p>
</details>

## Задача №22
### Дано
* Найти имена всех матерей (mother)
* Поля в результирующей таблице: **member_name**
### Решение задачи №22
```sql
select member_name from FamilyMembers
    where status = 'mother';
```
<details><summary>Результат выполнения №22</summary>
<p>

|member_name|
|--|
Flavia Quincey
Constance Forrest

</p>
</details>

## Задача №23
### Дано
* Найдите самый дорогой деликатес (delicacies) и выведите его стоимость
* Поля в результирующей таблице: **good_name**, **unit_price**
### Решение задачи №23
```sql
select Goods.good_name, Payments.unit_price from Goods
    join Payments on Goods.good_id = Payments.good 
    join GoodTypes on Goods.type = GoodTypes.good_type_id 
    where Payments.unit_price = 
    (
        select max(Payments.unit_price) from Payments 
            join Goods on Goods.good_id = Payments.good
            join GoodTypes on Goods.type = GoodTypes.good_type_id 
            where GoodTypes.good_type_name = 'delicacies'
    );
```
<details><summary>Результат выполнения №23</summary>
<p>

good_name | unit_price
-- | --
red caviar | 350

</p>
</details>

## Задача №24
### Дано
* Определить кто и сколько потратил в июне 2005
* Поля в результирующей таблице: **member_name**, **costs**
### Решение задачи №24
```sql
select FamilyMembers.member_name, SUM(Payments.amount*Payments.unit_price) as costs from FamilyMembers
    join Payments on FamilyMembers.member_id = Payments.family_member 
    where year(Payments.date) = 2005 and month(Payments.date) = 06
    group by member_name;
```
<details><summary>Результат выполнения №24</summary>
<p>

member_name | costs
-- | --
Flavia Quincey | 450
Headley Quincey | 300
Andie Quincey | 1200

</p>
</details>

## Задача №25
### Дано
* Определить, какие товары не покупались в 2005 году
* Поля в результирующей таблице: **good_name**
### Решение задачи №25
```sql
select distinct good_name from Goods 
    where good_id not in 
    (
        select good from Payments where year(date) = 2005
    );
```
<details><summary>Результат выполнения №25</summary>
<p>

|good_name|
|--|
phone fee
bread
pineapples
television
vacuum cleaner

</p>
</details>

## Задача №26
### Дано
* Определить группы товаров, которые не приобретались в 2005 году
* Поля в результирующей таблице: **good_type_name**
### Решение задачи №26
```sql
select good_type_name from GoodTypes
    where good_type_id not in 
    (
        select type from Goods 
            join Payments on Goods.good_id = Payments.good
            where year(Payments.date) = 2005
    );
```
<details><summary>Результат выполнения №26</summary>
<p>

|good_type_name|
|--|
equipment

</p>
</details>

## Задача №27
### Дано
* Узнать, сколько потрачено на каждую из групп товаров в 2005 году. Вывести название группы и сумму
* Поля в результирующей таблице: **good_type_name**, **costs**
### Решение задачи №27
```sql
select GoodTypes.good_type_name, sum(Payments.amount*Payments.unit_price) as costs from GoodTypes
    join Goods on Goods.type = GoodTypes.good_type_id 
    join Payments on Payments.good = Goods.good_id 
    where year(date) = 2005
    group by GoodTypes.good_type_name; 
```
<details><summary>Результат выполнения №27</summary>
<p>

good_type_name | costs
-- | --
communal payments | 4100
food | 748
delicacies | 650
entertainment | 1420
education | 6460
clothes | 68200
treatment | 300

</p>
</details>

## Задача №28
Тут снова используется описанная [https://github.com/IgoBlo/complete-analytics-cheat-sheet/wiki/SQL-%D0%A0%D0%B5%D1%88%D0%B5%D0%BD%D0%B8%D0%B5-%D0%B7%D0%B0%D0%B4%D0%B0%D1%87/_edit#%D1%81%D1%85%D0%B5%D0%BC%D0%B0-%D0%B8-%D1%82%D0%B0%D0%B1%D0%BB%D0%B8%D1%86%D1%8B-%D0%B1%D0%B4](в начале статьи база авиакомпании)
### Дано
* Сколько рейсов совершили авиакомпании с Ростова (Rostov) в Москву (Moscow) ?
* Поля в результирующей таблице: **count**
### Решение задачи №28
```sql
select count(*) as count from Trip
    where town_from = 'Rostov' and town_to = 'Moscow';
```
<details><summary>Результат выполнения №28</summary>
<p>

|count|
|--|
4

</p>
</details>

## Задача №29
### Дано
* Выведите _уникальные_ имена пассажиров улетевших в Москву (Moscow) на самолете TU-134
* Поля в результирующей таблице: **name**
### Решение задачи №29
```sql
select distinct name from Passenger
    join Pass_in_trip on Pass_in_trip.passenger = Passenger.id
    join Trip on Pass_in_trip.trip = Trip.id 
    where Trip.plane = 'TU-134' and Trip.town_to = 'Moscow';
```
<details><summary>Результат выполнения №29</summary>
<p>

|name|
|--|
Bruce Willis
Ray Liotta
Nikole Kidman
Jennifer Lopez
Kurt Russell

</p>
</details>

## Задача №30
### Дано
* Выведите нагруженность (число пассажиров) каждого рейса (trip). Результат вывести в отсортированном виде по убыванию нагруженности.
* Поля в результирующей таблице: **trip**, **count**
### Решение задачи №30
```sql
select trip, count(passenger) as count from Pass_in_trip
    group by trip
    order by count desc;
```
<details><summary>Результат выполнения №30</summary>
<p>

trip | count
-- | --
7771 | 6
7772 | 5
1181 | 4
1123 | 3
1187 | 2
8882 | 2
1145 | 2
1182 | 2
1188 | 1
1100 | 1
1124 | 1
8881 | 1
7778 | 1
7773 | 1

</p>
</details>

## Задача №31
Снова используется [база с семейными покупками ](https://github.com/IgoBlo/complete-analytics-cheat-sheet/wiki/SQL-%D0%A0%D0%B5%D1%88%D0%B5%D0%BD%D0%B8%D0%B5-%D0%B7%D0%B0%D0%B4%D0%B0%D1%87/_edit#%D1%81%D1%85%D0%B5%D0%BC%D0%B0-%D0%B8-%D1%82%D0%B0%D0%B1%D0%BB%D0%B8%D1%86%D0%B0-%D0%B1%D0%B4)
### Дано
* Вывести всех членов семьи с фамилией Quincey.
* Поля в результирующей таблице: *
### Решение задачи №31
```sql
select * from FamilyMembers
    where member_name like '%Quincey%';
```
<details><summary>Результат выполнения №31</summary>
<p>

member_id | status | member_name | birthday
-- | -- | -- | --
1 | father | Headley Quincey | 1960-05-13T00:00:00.000Z
2 | mother | Flavia Quincey | 1963-02-16T00:00:00.000Z
3 | son | Andie Quincey | 1983-06-05T00:00:00.000Z
4 | daughter | Lela Quincey | 1985-06-07T00:00:00.000Z
5 | daughter | Annie Quincey | 1988-04-10T00:00:00.000Z

</p>
</details>

## Задача №32
### Дано
* Вывести средний возраст людей (в годах), хранящихся в базе данных. Результат округлите до целого в меньшую сторону.
* Поля в результирующей таблице: **age**
### Решение задачи №32
```sql
select floor(avg(floor(datediff(now(), birthday)/365.25))) as age from FamilyMembers;
```
<details><summary>Результат выполнения №32</summary>
<p>

|age|
|--|
49

</p>
</details>

## Задача №33
### Дано
* Найдите среднюю стоимость икры. В базе данных хранятся данные о покупках красной (red caviar) и черной икры (black caviar).
* Поля в результирующей таблице: **cost**
### Решение задачи №33
```sql
select avg(unit_price) as cost from Payments
    join Goods on Goods.good_id = Payments.good
    where good_name in ('red caviar','black caviar');
```
<details><summary>Результат выполнения №33</summary>
<p>

|cost|
|--|
170

</p>
</details>

![image](https://user-images.githubusercontent.com/33627510/221286060-37d8db33-a47f-40c5-938e-c5488a509f3f.png)

## Задача №34
### Дано
* 
### Решение задачи №34
```sql

```
<details><summary>Результат выполнения №34</summary>
<p>


</p>
</details>
