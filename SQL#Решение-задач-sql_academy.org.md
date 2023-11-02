# Tasks source
Tasks taken from the site [https://sql-academy.org](https://sql-academy.org)

# Схема и таблицы БД "Авиаперелеты"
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
**Дано**
* Вывести имена всех людей, которые есть в базе данных авиакомпаний
* Поля в результирующей таблице: **name**
**Решение задачи №1**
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
**Дано**
* Вывести названия всеx авиакомпаний
* Поля в результирующей таблице: **name**
**Решение задачи №2**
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
**Дано**
* Вывести все рейсы, совершенные из Москвы
* Поля в результирующей таблице:*
**Решение задачи №3**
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
**Дано**
* Вывести имена людей, которые заканчиваются на "man"
* Поля в результирующей таблице: **name**
**Решение задачи №4**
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
**Дано**
* Вывести количество рейсов, совершенных на TU-134
* Поля в результирующей таблице: **count**
**Решение задачи №5**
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
**Дано**
* Какие компании совершали перелеты на Boeing
* Поля в результирующей таблице: **name**
**Решение задачи №6**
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
**Дано**
* Вывести все названия самолётов, на которых можно улететь в Москву (Moscow)
* Поля в результирующей таблице: **plane**

**Решение задачи №7**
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
**Дано**
* В какие города можно улететь из Парижа (Paris) и сколько времени это займёт?
* Поля в результирующей таблице: **town_to**, **flight_time**
**Решение задачи №8**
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
**Дано**
* Какие компании организуют перелеты с Владивостока (Vladivostok)?
* Поля в результирующей таблице: **name**
**Решение задачи №9**
```sql
select distinct name from Company 
    join Trip on Trip.company = Company.id
    where town_from = 'Vladivostok';
```
<details><summary>Результат выполнения №9</summary>
<p>

|name|
|--|
Dale_avia

</p>
</details>

## Задача №10
**Дано**
* 
**Решение задачи №10**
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
**Дано**
* Вывести пассажиров с самым длинным именем
* Поля в результирующей таблице: **name**
**Решение задачи №11**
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
**Дано**
* Вывести id и количество пассажиров для всех прошедших полётов
* Поля в результирующей таблице: **trip**,**count**
**Решение задачи №12**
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
**Дано**
* Вывести имена людей, у которых есть полный тёзка среди пассажиров
* Поля в результирующей таблице: **name**
**Решение задачи №13**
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
**Дано**
* В какие города летал Bruce Willis
* Поля в результирующей таблице: **town_to**
**Решение задачи №14**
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
**Дано**
* Выведите дату и время прилёта пассажира Стив Мартин (Steve Martin) в Лондон (London)
* Поля в результирующей таблице: **time_in**
**Решение задачи №15**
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
**Дано**
* Вывести отсортированный по количеству перелетов (по убыванию) и имени (по возрастанию) список пассажиров, совершивших хотя бы 1 полет.
* Поля в результирующей таблице: **name**, **count**
**Решение задачи №16**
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

# Схема и таблицы БД "Семейные покупки"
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
**Дано**
* Определить, сколько потратил в 2005 году каждый из членов семьи
* Поля в результирующей таблице: **member_name**, **status**, **costs**
**Решение задачи №17**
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
**Дано**
* Узнать, кто старше всех в семьe
* Поля в результирующей таблице: **member_name**
**Решение задачи №18**
```sql
select member_name from FamilyMembers
    order by birthday asc
    limit 1;
```
**Альтернативное решение задачи №18 (с вложенным запросом)**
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
**Дано**
* Определить, кто из членов семьи покупал картошку (potato)
* Поля в результирующей таблице: **status**
**Решение задачи №19**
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
**Дано**
* Сколько и кто из семьи потратил на развлечения (entertainment). Вывести статус в семье, имя, сумму
* Поля в результирующей таблице: **status**, **member_name**, **costs**
**Решение задачи №20**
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
**Дано**
* Определить товары, которые покупали более 1 раза
* Поля в результирующей таблице: **good_name**
**Решение задачи №21**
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
**Дано**
* Найти имена всех матерей (mother)
* Поля в результирующей таблице: **member_name**
**Решение задачи №22**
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
**Дано**
* Найдите самый дорогой деликатес (delicacies) и выведите его стоимость
* Поля в результирующей таблице: **good_name**, **unit_price**
**Решение задачи №23**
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
**Дано**
* Определить кто и сколько потратил в июне 2005
* Поля в результирующей таблице: **member_name**, **costs**
**Решение задачи №24**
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
**Дано**
* Определить, какие товары не покупались в 2005 году
* Поля в результирующей таблице: **good_name**
**Решение задачи №25**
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
**Дано**
* Определить группы товаров, которые не приобретались в 2005 году
* Поля в результирующей таблице: **good_type_name**
**Решение задачи №26**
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
**Дано**
* Узнать, сколько потрачено на каждую из групп товаров в 2005 году. Вывести название группы и сумму
* Поля в результирующей таблице: **good_type_name**, **costs**
**Решение задачи №27**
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
**Дано**
* Сколько рейсов совершили авиакомпании с Ростова (Rostov) в Москву (Moscow) ?
* Поля в результирующей таблице: **count**
**Решение задачи №28**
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
**Дано**
* Выведите _уникальные_ имена пассажиров улетевших в Москву (Moscow) на самолете TU-134
* Поля в результирующей таблице: **name**
**Решение задачи №29**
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
**Дано**
* Выведите нагруженность (число пассажиров) каждого рейса (trip). Результат вывести в отсортированном виде по убыванию нагруженности.
* Поля в результирующей таблице: **trip**, **count**
**Решение задачи №30**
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
**Дано**
* Вывести всех членов семьи с фамилией Quincey.
* Поля в результирующей таблице: *
**Решение задачи №31**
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
**Дано**
* Вывести средний возраст людей (в годах), хранящихся в базе данных. Результат округлите до целого в меньшую сторону.
* Поля в результирующей таблице: **age**
**Решение задачи №32**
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
**Дано**
* Найдите среднюю стоимость икры. В базе данных хранятся данные о покупках красной (red caviar) и черной икры (black caviar).
* Поля в результирующей таблице: **cost**
**Решение задачи №33**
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

# Схема и таблицы БД "Расписание занятий"
![image](https://user-images.githubusercontent.com/33627510/221286060-37d8db33-a47f-40c5-938e-c5488a509f3f.png)

<details><summary>Timepair</summary>
<p>

id | start_pair | end_pair
-- | -- | --
1 | 08:30:00 | 09:15:00
2 | 09:20:00 | 10:05:00
3 | 10:15:00 | 11:00:00
4 | 11:05:00 | 11:50:00
5 | 12:50:00 | 13:35:00
6 | 13:40:00 | 14:25:00
7 | 14:35:00 | 15:20:00
8 | 15:25:00 | 16:10:00

</p>
</details>
<details><summary>Teacher</summary>
<p>

id | first_name | middle_name | last_name
-- | -- | -- | --
1 | Pavel | Petrovich | Romashkin
2 | Vasilij | Antonovich | Kolesnikov
3 | Mariya | Stepanovna | Vaulina
4 | Taisiya | Timurovna | ZHedrinskaya
5 | Marina | Gennadevna | Sosnovskaya
6 | Ekaterina | YAkovlevna | Myasoedova
7 | Liliya | Timurovna | Arakcheeva
8 | Sofya | Dmitrievna | Krauze
9 | Viktoriya | Nikolaevna | Ostrozhskaya
10 | YUrij | Georgievich | Krylov
11 | Andrej | Stanislavovich | Evseev
12 | Bogdan | Romanovich | Moiseev
13 | Aleksandr | Vladimirovich | Sobolev

</p>
</details>
<details><summary>Subject</summary>
<p>

id | name
-- | --
1 | Math
2 | Russian language
3 | Literature
4 | Physics
5 | Chemistry
6 | Geography
7 | History
8 | Biology
9 | English language
10 | Informatics
11 | Physical Culture
12 | Robotics
13 | Technology

</p>
</details>
<details><summary>Class</summary>
<p>

id | name
-- | --
1 | 8 A
2 | 8 B
3 | 9 C
4 | 9 B
5 | 9 A
6 | 10 B
7 | 10 A
8 | 11 B
9 | 11 A

</p>
</details>
<details><summary>Schedule</summary>
<p>

id | date | class | number_pair | teacher | subject | classroom
-- | -- | -- | -- | -- | -- | --
1 | 2019-09-01T00:00:00.000Z | 9 | 1 | 11 | 1 | 47
2 | 2019-09-01T00:00:00.000Z | 9 | 2 | 8 | 2 | 13
3 | 2019-09-01T00:00:00.000Z | 9 | 3 | 4 | 3 | 13
4 | 2019-09-02T00:00:00.000Z | 9 | 1 | 4 | 3 | 13
5 | 2019-09-02T00:00:00.000Z | 9 | 2 | 2 | 4 | 34
6 | 2019-09-02T00:00:00.000Z | 9 | 3 | 6 | 5 | 35
7 | 2019-09-03T00:00:00.000Z | 9 | 1 | 5 | 6 | 36
8 | 2019-09-03T00:00:00.000Z | 9 | 2 | 13 | 7 | 37
9 | 2019-09-03T00:00:00.000Z | 9 | 3 | 6 | 8 | 38
10 | 2019-09-04T00:00:00.000Z | 9 | 1 | 9 | 9 | 39
11 | 2019-09-04T00:00:00.000Z | 9 | 2 | 10 | 10 | 40
12 | 2019-09-04T00:00:00.000Z | 9 | 3 | 3 | 11 | 41
13 | 2019-09-05T00:00:00.000Z | 9 | 1 | 3 | 13 | 43
14 | 2019-09-05T00:00:00.000Z | 9 | 2 | 11 | 1 | 47
15 | 2019-09-05T00:00:00.000Z | 9 | 3 | 5 | 6 | 36
16 | 2019-08-30T00:00:00.000Z | 9 | 1 | 2 | 4 | 34
17 | 2019-08-30T00:00:00.000Z | 9 | 2 | 8 | 2 | 13
18 | 2019-08-30T00:00:00.000Z | 9 | 3 | 6 | 5 | 35
19 | 2019-08-30T00:00:00.000Z | 9 | 4 | 10 | 1 | 47
20 | 2019-09-03T00:00:00.000Z | 9 | 4 | 10 | 10 | 40
21 | 2019-08-30T00:00:00.000Z | 8 | 1 | 7 | 9 | 53
22 | 2019-08-30T00:00:00.000Z | 8 | 2 | 7 | 9 | 53
23 | 2019-08-30T00:00:00.000Z | 8 | 3 | 8 | 2 | 38
24 | 2019-08-30T00:00:00.000Z | 8 | 4 | 11 | 1 | 43
25 | 2019-08-30T00:00:00.000Z | 8 | 5 | 8 | 3 | 39
26 | 2019-09-01T00:00:00.000Z | 8 | 2 | 2 | 4 | 34
27 | 2019-09-01T00:00:00.000Z | 8 | 3 | 6 | 5 | 35
28 | 2019-09-01T00:00:00.000Z | 8 | 4 | 12 | 6 | 36
29 | 2019-09-01T00:00:00.000Z | 8 | 5 | 13 | 7 | 37
30 | 2019-09-02T00:00:00.000Z | 8 | 3 | 6 | 8 | 38
31 | 2019-09-02T00:00:00.000Z | 8 | 4 | 7 | 9 | 53
32 | 2019-09-03T00:00:00.000Z | 8 | 1 | 10 | 10 | 40
33 | 2019-09-03T00:00:00.000Z | 8 | 2 | 7 | 9 | 53
34 | 2019-09-03T00:00:00.000Z | 8 | 3 | 7 | 9 | 53
35 | 2019-09-04T00:00:00.000Z | 8 | 1 | 1 | 11 | 4
36 | 2019-09-04T00:00:00.000Z | 8 | 2 | 1 | 12 | 42
37 | 2019-09-04T00:00:00.000Z | 8 | 3 | 3 | 13 | 43
38 | 2019-09-04T00:00:00.000Z | 8 | 4 | 8 | 2 | 42
39 | 2019-09-04T00:00:00.000Z | 8 | 5 | 11 | 1 | 43
40 | 2019-09-05T00:00:00.000Z | 8 | 2 | 11 | 1 | 43

</p>
</details>
<details><summary>Student_in_class</summary>
<p>

id|	class|	student
--|--|--
67	|9	|1
68	|9	|2
69	|9	|3
57	|9	|4
71	|9	|5
72	|9	|6
73	|9	|7
74	|9	|8
75	|9	|9
76	|9	|10
77	|9	|11
78	|9	|12
79	|9	|13
80	|8	|14
81	|8	|15
82	|8	|16
83	|8	|17
84	|8	|18
85	|8	|19
86	|8	|20
87	|8	|21
88	|8	|22
89	|8	|23
90	|8	|24
91	|7	|25
92	|7	|26
93	|7	|27
94	|7	|28
95	|7	|29
96	|7	|30
97	|7	|31
98	|7	|32
99	|7	|33
100	|7	|34
101	|6	|35
102	|6	|36
103	|6	|37
104	|6	|38
105	|6	|39
106	|6	|40
107	|6	|41
108	|6	|42
109	|6	|43
110	|6	|44
111	|6	|45
112	|5	|46
113	|5	|47
114	|5	|48
115	|5	|49
116	|5	|50
117	|5	|51
118	|5	|52
119	|5	|53
120	|4	|54
121	|4	|55
122	|4	|56
123	|4	|57
124	|4	|58
125	|4	|59
126	|4	|60
127	|4	|61
128	|4	|62
129	|3	|63
130	|3	|64
131	|3	|65
132	|3	|66
133	|3	|67
134	|3	|68
135	|3	|69
136	|3	|70
137	|2	|71
138	|2	|72
139	|2	|73
140	|2	|74
141	|2	|75
142	|2	|76
143	|2	|77
144	|1	|78
145	|1	|79
146	|1	|80
147	|1	|81
148	|1	|82
149	|1	|83
150	|1	|84

</p>
</details>

<details><summary>Student</summary>
<p>

id | first_name | middle_name | last_name | birthday | address
-- | -- | -- | -- | -- | --
1 | Nikolaj | Fedorovich | Sokolov | 2000-10-01T00:00:00.000Z | ul. Pushkina, d. 36, kv. 5
2 | Vyacheslav | Evgenevich | Eliseev | 2000-11-21T00:00:00.000Z | ul. Pushkina, d. 40, kv. 7
3 | Ivan | Antonovich | Efremov | 2000-09-19T00:00:00.000Z | ul. Pushkina, d. 58, kv. 16
4 | Anatolij | Valentinovich | ZHdanov | 2000-07-15T00:00:00.000Z | ul. Pushkina, d. 21, kv. 7
5 | Georgij | Dmitrievich | Noskov | 2000-03-03T00:00:00.000Z | ul. Pushkina, d. 45, kv. 65
6 | Artyom | Borisovich | Sergeev | 2000-01-01T00:00:00.000Z | ul. Pushkina, d. 1, kv. 5
7 | Arina | Fyodorovna | Evseeva | 2000-08-11T00:00:00.000Z | ul. Pushkina, d. 21, kv. 51
8 | Angelina | Aleksandrovna | Voroncova | 2000-05-21T00:00:00.000Z | ul. Pervomajskaya, d. 121, kv. 5
9 | Ekaterina | Alekseevna | Ustinova | 2000-01-04T00:00:00.000Z | ul. Pervomajskaya, d. 45, kv. 2
10 | Raisa | Semyonovna | Lapina | 2000-02-05T00:00:00.000Z | ul. Pervomajskaya, d. 56, kv. 7
11 | Leonid | Nikitich | Ignatov | 2000-12-30T00:00:00.000Z | ul. Pushkina, d. 78, kv. 9
12 | Snezhana | YAkovlevna | Seliverstova | 2000-07-23T00:00:00.000Z | ul. Pushkina, d. 78, kv. 56
13 | Semyon | Vladislavovich | Biryukov | 2000-09-11T00:00:00.000Z | ul. CHernova, d. 54, kv. 67
14 | Georgij | Vyacheslavovich | Baranov | 2001-01-11T00:00:00.000Z | ul. CHernova, d. 56, kv. 89
15 | YUliya | Rostislavovna | Vishnyakova | 2001-12-03T00:00:00.000Z | ul. Kuratova, d. 96, kv. 45
16 | Valentina | Andreevna | Bolshakova | 2001-05-30T00:00:00.000Z | ul. Pervomajskaya, d. 89, kv. 67
17 | Leonid | Romanovich | Kryukov | 2001-06-04T00:00:00.000Z | ul. Zapadnaya, d. 78, kv. 9
18 | Vladislav | Sergeevich | Cvetkov | 2001-04-05T00:00:00.000Z | ul. Karla Marksa, d. 89, kv. 7
19 | Snezhana | Ivanovna | Morozova | 2001-11-06T00:00:00.000Z | ul. Internacionalnaya, d. 7, kv. 9
20 | Lyubov | Maksimovna | Borisova | 2001-07-12T00:00:00.000Z | ul. Kirova, d. 23, kv. 13
21 | Anfisa | Antonovna | Kalashnikova | 2001-01-11T00:00:00.000Z | ul. Oplesnina, d. 4, kv. 4
22 | Anna | Olegovna | Osipova | 2001-04-16T00:00:00.000Z | ul. CHernova, d. 32, kv. 56
23 | Kristina | Fyodorovna | Myasnikova | 2001-02-03T00:00:00.000Z | ul. YUzhnaya, d. 45, kv. 56
24 | Kristina | Glebovna | Smirnova | 2001-03-04T00:00:00.000Z | ul. Markova, d. 78, kv. 67
25 | Boris | Innokentevich | Simonov | 2001-04-05T00:00:00.000Z | ul. Kuratova, d. 89, kv. 78
26 | Dmitrij | Leonidovich | Trofimov | 2001-05-06T00:00:00.000Z | ul. Pushkina, d. 78, kv. 9
27 | YAkov | Leonidovich | Rozhkov | 2001-06-07T00:00:00.000Z | ul. Karla Marksa, d. 45, kv. 7
28 | Fyodor | Rostislavovich | Drozdov | 2001-07-08T00:00:00.000Z | ul. Pervomajskaya, d. 23, kv. 34
29 | Gleb | Antonovich | Strelkov | 2001-08-09T00:00:00.000Z | ul. Zapadnaya, d. 23, kv. 13
30 | Angelina | Aleksandrovna | Lukina | 2001-09-10T00:00:00.000Z | ul. Internacionalnaya, d. 45, kv. 7
31 | Nina | Ilinichna | Odincova | 2001-10-11T00:00:00.000Z | ul. Kuratova, d. 4, kv. 76
32 | Valeriya | Olegovna | Novikova | 2001-11-12T00:00:00.000Z | ul. Kirova, d. 3, kv. 56
33 | Grigorij | Gennadevich | Kapustin | 2001-12-13T00:00:00.000Z | ul. Pervomajskaya, d. 45, kv. 6
34 | Vitalij | Eduardovich | Panfilov | 2001-01-01T00:00:00.000Z | ul. CHernova, d. 34, kv. 87
35 | Svyatoslav | Vyacheslavovich | Tarasov | 2002-01-14T00:00:00.000Z | ul. Pushkina, d. 5, kv. 6
36 | Matvej | L | YAkushev | 2002-02-15T00:00:00.000Z | ul. Zapadnaya, d. 7, kv. 8
37 | Ilya | Stepanovich | Alekseev | 2002-03-16T00:00:00.000Z | ul. Pervomajskaya, d. 9, kv. 12
38 | Lyubov | Vyacheslavovna | Zaharova | 2002-04-17T00:00:00.000Z | ul. CHernova, d. 12, kv. 13
39 | Polina | Kirillovna | Sidorova | 2002-05-18T00:00:00.000Z | ul. Kuratova, d. 13, kv. 14
40 | Elizaveta | Fyodorovna | Samojlova | 2002-06-19T00:00:00.000Z | ul. Karla Marksa, d. 46, kv. 45
41 | YUliya | Daniilovna | Avdeeva | 2002-07-20T00:00:00.000Z | ul. Internacionalnaya, d. 87, kv. 78
42 | Matvej | Gennadevich | Bogdanov | 2002-08-21T00:00:00.000Z | ul. Pervomajskaya, d. 9, kv. 8
43 | Ilya | Egorovich | Filippov | 2002-09-22T00:00:00.000Z | ul. CHernova, d. 100, kv. 90
44 | Denis | Nikitich | Mel | 2002-10-23T00:00:00.000Z | ul. Kirova, d. 123, kv. 45
45 | Svyatoslav | Valentinovich | Muravyov | 2002-11-24T00:00:00.000Z | ul. Pervomajskaya, d. 45, kv. 67
46 | Anna | Denisovna | Kulagina | 2002-12-25T00:00:00.000Z | ul. CHernova, d. 7, kv. 78
47 | ZHanna | Ilinichna | Fokina | 2002-01-26T00:00:00.000Z | ul. Karla Marksa, d. 8, kv. 9
48 | Valeriya | YUrevna | Lapina | 2002-02-27T00:00:00.000Z | ul. Oplesnina, d. 78, kv. 56
49 | Valentina | Andreevna | Sazonova | 2002-03-01T00:00:00.000Z | ul. Zapadnaya, d. 84, kv. 48
50 | Nataliya | Igorevna | Myasnikova | 2002-04-02T00:00:00.000Z | ul. Pushkina, d. 1, kv. 23
51 | Viktoriya | YAroslavovna | Makarova | 2002-05-03T00:00:00.000Z | ul. Kirova, d. 5, kv. 8
52 | Stanislav | Lvovich | Lazarev | 2002-06-04T00:00:00.000Z | ul. Internacionalnaya, d. 6, kv. 9
53 | Gennadij | Denisovich | Ovchinnikov | 2002-07-05T00:00:00.000Z | ul. Kuratova, d. 7, kv. 9
54 | Roman | Nikolaevich | SHilov | 2003-08-06T00:00:00.000Z | ul. Pushkina, d. 56, kv. 80
55 | Timur | Ilich | Subbotin | 2003-09-07T00:00:00.000Z | ul. Zapadnaya, d. 47, kv. 39
56 | Danila | Ivanovich | Osipov | 2003-10-08T00:00:00.000Z | ul. CHernova, d. 78, kv. 69
57 | Arina | Timofeevna | Silina | 2003-11-09T00:00:00.000Z | ul. CHernova, d. 75, kv. 39
58 | Nadezhda | Ilinichna | Zaharova | 2003-12-10T00:00:00.000Z | ul. Internacionalnaya, d. 70, kv. 84
59 | Larisa | Stanislavovna | SHCHerbakova | 2003-01-11T00:00:00.000Z | ul. Pervomajskaya, d. 94, kv. 4
60 | Aleksandra | Andreevna | Belozyorova | 2003-02-12T00:00:00.000Z | ul. Pushkina, d. 3, kv. 21
61 | Natalya | Nikolaevna | Davydova | 2003-03-13T00:00:00.000Z | ul. Zapadnaya, d. 4, kv. 2
62 | Mariya | Valerievna | Fadeeva | 2003-04-14T00:00:00.000Z | ul. CHernova, d. 8, kv. 5
63 | YUrij | Denisovich | Markov | 2003-05-15T00:00:00.000Z | ul. Kuratova, d. 9, kv. 5
64 | Kirill | Vasilevich | SHubin | 2003-06-16T00:00:00.000Z | ul. Zapadnaya, d. 6, kv. 3
65 | Grigorij | Kirillovich | Kolobov | 2003-07-17T00:00:00.000Z | ul. CHernova, d. 9, kv. 34
66 | Semyon | Semyonovich | Trofimov | 2003-08-18T00:00:00.000Z | ul. Karla Marksa, d. 11, kv. 56
67 | Vasilij | Gennadevich | Ustinov | 2003-09-17T00:00:00.000Z | ul. Oplesnina, d. 11, kv. 13
68 | Valentina | YAkovlevna | SHarova | 2003-10-04T00:00:00.000Z | ul. Pervomajskaya, d. 31, kv. 3
69 | Larisa | Timurovna | Savina | 2004-11-05T00:00:00.000Z | ul. Zapadnaya, d. 22, kv. 33
70 | Galina | YAroslavovna | Orekhova | 2004-12-07T00:00:00.000Z | ul. Internacionalnaya, d. 77, kv. 87
71 | Arina | Ivanovna | SHarapova | 2004-01-08T00:00:00.000Z | ul. Kirova, d. 47, kv. 94
72 | Viktoriya | YUrevna | Sergeeva | 2004-02-09T00:00:00.000Z | ul. Kuratova, d. 44, kv. 87
73 | Vasilij | Glebovich | Krasilnikov | 2004-03-15T00:00:00.000Z | ul. Zapadnaya, d. 101, kv. 92
74 | Timur | Filippovich | Rusakov | 2004-04-26T00:00:00.000Z | ul. CHernova, d. 197, kv. 56
75 | Gleb | Timofeevich | Nesterov | 2004-05-05T00:00:00.000Z | ul. Pervomajskaya, d. 91, kv. 71
76 | Denis | Matveevich | Makarov | 2004-05-09T00:00:00.000Z | ul. CHernova, d. 41, kv. 31
77 | Elizaveta | Borisovna | SHilova | 2004-06-14T00:00:00.000Z | ul. Karla Marksa, d. 68, kv. 15
78 | Vera | Lvovna | Evseeva | 2004-07-04T00:00:00.000Z | ul. Pushkina, d. 5, kv. 13
79 | Margarita | Vladislavovna | Kabanova | 2004-08-08T00:00:00.000Z | ul. Kuratova, d. 98, kv. 67
80 | Angelina | Danilovna | Lazareva | 2004-09-04T00:00:00.000Z | ul. Zapadnaya, d. 67, kv. 93
81 | Semyon | Anatolevich | Voronov | 2004-10-05T00:00:00.000Z | ul. Oplesnina, d. 89, kv. 89
82 | Innokentij | Vyacheslavovich | Nekrasov | 2004-01-06T00:00:00.000Z | ul. CHernova, d. 777, kv. 77
83 | Artyom | Viktorovich | Nikitin | 2004-11-07T00:00:00.000Z | ul. Internacionalnaya, d. 666, kv. 7
84 | Egor | Petrovich | Belyakov | 2004-12-08T00:00:00.000Z | ul. Zapadnaya, d. 87, kv. 9

</p>
</details>

## Задача №34
**Дано**
* Сколько всего 10-ых классов
* Поля в результирующей таблице: **count**
**Решение задачи №34**
```sql
select count(*) as count from Class 
    where name like '%10%';
```
<details>
<summary>Результат выполнения №34</summary>
<p>

|count|
|--|
2

</p>
</details>

## Задача №35
**Дано**
* Сколько различных кабинетов школы использовались 2.09.2019 в образовательных целях ?
* Поля в результирующей таблице: **count**
**Решение задачи №35**
```sql
select count(*) as count from Class 
    join Schedule on Schedule.class = Class.id 
    where date = '2019-09-02';
```
<details><summary>Результат выполнения №35</summary>
<p>

|count|
|--|
5

</p>
</details>

## Задача №36
**Дано**
* Выведите информацию об обучающихся живущих на улице Пушкина (ul. Pushkina)?
* Поля в результирующей таблице: *
**Решение задачи №36**
```sql
select * from Student
    where address like '%ul. Pushkina%';
```
<details><summary>Результат выполнения №36</summary>
<p>

id | first_name | middle_name | last_name | birthday | address
-- | -- | -- | -- | -- | --
1 | Nikolaj | Fedorovich | Sokolov | 2000-10-01T00:00:00.000Z | ul. Pushkina, d. 36, kv. 5
2 | Vyacheslav | Evgenevich | Eliseev | 2000-11-21T00:00:00.000Z | ul. Pushkina, d. 40, kv. 7
3 | Ivan | Antonovich | Efremov | 2000-09-19T00:00:00.000Z | ul. Pushkina, d. 58, kv. 16
4 | Anatolij | Valentinovich | ZHdanov | 2000-07-15T00:00:00.000Z | ul. Pushkina, d. 21, kv. 7
5 | Georgij | Dmitrievich | Noskov | 2000-03-03T00:00:00.000Z | ul. Pushkina, d. 45, kv. 65
6 | Artyom | Borisovich | Sergeev | 2000-01-01T00:00:00.000Z | ul. Pushkina, d. 1, kv. 5
7 | Arina | Fyodorovna | Evseeva | 2000-08-11T00:00:00.000Z | ul. Pushkina, d. 21, kv. 51
11 | Leonid | Nikitich | Ignatov | 2000-12-30T00:00:00.000Z | ul. Pushkina, d. 78, kv. 9
12 | Snezhana | YAkovlevna | Seliverstova | 2000-07-23T00:00:00.000Z | ul. Pushkina, d. 78, kv. 56
26 | Dmitrij | Leonidovich | Trofimov | 2001-05-06T00:00:00.000Z | ul. Pushkina, d. 78, kv. 9
35 | Svyatoslav | Vyacheslavovich | Tarasov | 2002-01-14T00:00:00.000Z | ul. Pushkina, d. 5, kv. 6
50 | Nataliya | Igorevna | Myasnikova | 2002-04-02T00:00:00.000Z | ul. Pushkina, d. 1, kv. 23
54 | Roman | Nikolaevich | SHilov | 2003-08-06T00:00:00.000Z | ul. Pushkina, d. 56, kv. 80
60 | Aleksandra | Andreevna | Belozyorova | 2003-02-12T00:00:00.000Z | ul. Pushkina, d. 3, kv. 21
78 | Vera | Lvovna | Evseeva | 2004-07-04T00:00:00.000Z | ul. Pushkina, d. 5, kv. 13

</p>
</details>

## Задача №37
**Дано**
* Сколько лет самому молодому обучающемуся ?
* Поля в результирующей таблице: **year**
**Решение задачи №37**
```sql
select floor(datediff(now(), birthday)/365.25) as year from Student 
    order by year asc 
    limit 1;
```
<details><summary>Результат выполнения №37</summary>
<p>

|year|
|--|
18

</p>
</details>

## Задача №38
**Дано**
* Сколько Анн (Anna) учится в школе ?
* Поля в результирующей таблице: **count**
**Решение задачи №38**
```sql
select count(*) as count from Student
    where first_name like 'Anna';
```
<details><summary>Результат выполнения №38</summary>
<p>

|count|
|--|
2

</p>
</details>

## Задача №39
**Дано**
* Сколько обучающихся в 10 B классе ?
* Поля в результирующей таблице: **count**
**Решение задачи №39**
```sql
select count(*) as count from Student_in_class
    join Class on Class.id = Student_in_class.class
    where Class.name = '10 B';
```
<details><summary>Результат выполнения №39</summary>
<p>

|count|
|--|
11

</p>
</details>

## Задача №40
**Дано**
* Выведите название предметов, которые преподает Ромашкин П.П. (Romashkin P.P.) ?
* Поля в результирующей таблице: **subjects**
**Решение задачи №40**
```sql
select Subject.name as subjects from Subject
    join Schedule on Schedule.subject = Subject.id
    join Teacher on Teacher.id = Schedule.teacher
    where Teacher.last_name = 'Romashkin';
```
<details><summary>Результат выполнения №40</summary>
<p>

|subjects|
|--|
Physical Culture
Robotics

</p>
</details>

## Задача №41
**Дано**
* Во сколько начинается 4-ый учебный предмет по расписанию ?
* Поля в результирующей таблице: **start_pair**
**Решение задачи №41**
```sql
select distinct start_pair from Timepair
    join Schedule on Timepair.id = Schedule.number_pair 
    where number_pair = 4;
```
<details><summary>Результат выполнения №41</summary>
<p>

|start_pair|
|--|
11:05:00

</p>
</details>

## Задача №42
**Дано**
* Сколько времени обучающийся будет находиться в школе, учась со 2-го по 4-ый уч. предмет ?
* Поля в результирующей таблице: **time**
**Решение задачи №42**
```sql
select time
    (
        (
            select end_pair from Timepair 
            where id =4
        )
        -
        (
            select start_pair from Timepair 
            where id =2
        )
    ) as time from Timepair limit 1
```
<details><summary>Результат выполнения №42</summary>
<p>

|time|
|--|
02:30:00

</p>
</details>

## Задача №43
**Дано**
* Выведите фамилии преподавателей, которые ведут физическую культуру (Physical Culture). Отcортируйте преподавателей по фамилии.
* Поля в результирующей таблице: **last_name**
**Решение задачи №43**
```sql
select last_name from Teacher 
    join Schedule on Schedule.teacher = Teacher.id 
    join Subject on Subject.id = Schedule.subject 
    where Subject.name = 'Physical Culture'
    order by last_name asc;
```
<details><summary>Результат выполнения №43</summary>
<p>

|last_name|
|--|
Romashkin
Vaulina

</p>
</details>

## Задача №44
**Дано**
* Найдите максимальный возраст (колич. лет) среди обучающихся 10 классов ?
* Поля в результирующей таблице: **max_year**
**Решение задачи №44**
```sql
select max(round(datediff(now(), Student.birthday)/365.25)) as max_year from Student 
    join Student_in_class on Student.id = Student_in_class.student 
    join Class on Student_in_class.class = Class.id 
    where Class.name like '%10%';
```
<details><summary>Результат выполнения №44</summary>
<p>

|max_year|
|--|
22

</p>
</details>

## Задача №45
**Дано**
* Какой(ие) кабинет(ы) пользуются самым большим спросом?
* Поля в результирующей таблице: **classroom**
**Решение задачи №45**
```sql
select classroom from Schedule
    group by classroom
    having count(classroom) = 
        (
            select count(classroom) from Schedule 
                group by classroom
                order by count(classroom) desc 
                limit 1
        );
```
<details><summary>Результат выполнения №45</summary>
<p>

|classroom|
|--|
43
53

</p>
</details>

## Задача №46
**Дано**
* В каких классах введет занятия преподаватель "Krauze" ?
* Поля в результирующей таблице: **name**
**Решение задачи №46**
```sql
select distinct Class.name from Class 
    join Schedule on Class.id = Schedule.class 
    join Teacher on Schedule.teacher = Teacher.id 
    where Teacher.last_name = 'Krauze';
```
<details><summary>Результат выполнения №46</summary>
<p>

|name|
|--|
11 A
11 B

</p>
</details>

## Задача №47
**Дано**
* Сколько занятий провел Krauze 30 августа 2019 г.?
* Поля в результирующей таблице: **count**
**Решение задачи №47**
```sql
select count(*) as count from Schedule 
    join Teacher on Schedule.teacher = Teacher.id
    where Schedule.date = '2019-08-30' and Teacher.last_name = 'Krauze';
```
<details><summary>Результат выполнения №47</summary>
<p>

|count|
|--|
3

</p>
</details>

## Задача №48
**Дано**
* Выведите заполненность классов в порядке убывания
* Поля в результирующей таблице: **name**, **count**
**Решение задачи №48**
```sql
select distinct Class.name, count(student) as count from Student_in_class
    join Class on Student_in_class.class = Class.id
    group by Class.name 
    order by count desc;
```
<details><summary>Результат выполнения №48</summary>
<p>

name | count
-- | --
11 A | 13
11 B | 11
10 B | 11
10 A | 10
9 B | 9
9 C | 8
9 A | 8
8 B | 7
8 A | 7

</p>
</details>

## Задача №49
**Дано**
* Какой процент обучающихся учится в 10 A классе ?
* Поля в результирующей таблице: **percent**
**Решение задачи №49**
```sql
select distinct
    (
        (
            select count(*) from Student_in_class
                join Class on Class.id = Student_in_class.class
                where Class.name = '10 A'
        )/(
            select count(*) from Student
        ) * 100
    ) as percent from Student_in_class;
```
<details><summary>Результат выполнения №49</summary>
<p>

|percent|
|--|
11.9048

</p>
</details>

## Задача №50
**Дано**
* Какой процент обучающихся родился в 2000 году? Результат округлить до целого в меньшую сторону.
* Поля в результирующей таблице: **percent**
**Решение задачи №50**
```sql
select distinct 
    (
        floor
            (
                (
                    select count(*) from Student 
                    where year(birthday) = '2000'
                ) / (
                        select count(*) from student
                    ) * 100
            )
    ) 
    as percent from Student;
```
<details><summary>Результат выполнения №50</summary>
<p>

|percent|
|--|
15

</p>
</details>

## Задача №51
Снова используется база [с покупками членов семей](https://github.com/IgoBlo/complete-analytics-cheat-sheet/wiki/SQL-%D0%A0%D0%B5%D1%88%D0%B5%D0%BD%D0%B8%D0%B5-%D0%B7%D0%B0%D0%B4%D0%B0%D1%87/_edit#%D1%81%D1%85%D0%B5%D0%BC%D0%B0-%D0%B8-%D1%82%D0%B0%D0%B1%D0%BB%D0%B8%D1%86%D0%B0-%D0%B1%D0%B4)
**Дано**
* Добавьте товар с именем "Cheese" и типом "food" в список товаров (Goods).
* В качестве первичного ключа (good_id) укажите количество записей в таблице + 1.
**Решение задачи №51**
```sql
insert into Goods
values ((select count(*)+1 from Goods as a) ,'Cheese' ,(select good_type_id from GoodTypes where good_type_name='food'));
```
<details><summary>Результат выполнения №51</summary>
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
17 | Cheese | 2

</p>
</details>

## Задача №52
**Дано**
* Добавьте в список типов товаров (GoodTypes) новый тип "auto".
* В качестве первичного ключа (good_type_id) укажите количество записей в таблице + 1.
**Решение задачи №52**
```sql
insert into GoodTypes
values ((select count(*) from GoodTypes as a)+1, 'auto');
```
<details><summary>Результат выполнения №52</summary>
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
9 | auto

</p>
</details>

## Задача №53
**Дано**
* Измените имя "Andie Quincey" на новое "Andie Anthony".
**Решение задачи №53**
```sql
update FamilyMembers
set member_name = 'Andie Anthony'
where member_name = 'Andie Quincey';
```
<details><summary>Результат выполнения №53</summary>
<p>

member_id | status | member_name | birthday
-- | -- | -- | --
1 | father | Headley Quincey | 1960-05-13T00:00:00.000Z
2 | mother | Flavia Quincey | 1963-02-16T00:00:00.000Z
3 | son | Andie Anthony | 1983-06-05T00:00:00.000Z
4 | daughter | Lela Quincey | 1985-06-07T00:00:00.000Z
5 | daughter | Annie Quincey | 1988-04-10T00:00:00.000Z
6 | father | Ernest Forrest | 1961-09-11T00:00:00.000Z
7 | mother | Constance Forrest | 1968-09-06T00:00:00.000Z

</p>
</details>

## Задача №54
**Дано**
* Удалить всех членов семьи с фамилией "Quincey".
**Решение задачи №54**
```sql
delete from FamilyMembers
where member_name like '%Quincey';
```
<details><summary>Результат выполнения №54</summary>
<p>

member_id | status | member_name | birthday
-- | -- | -- | --
6 | father | Ernest Forrest | 1961-09-11T00:00:00.000Z
7 | mother | Constance Forrest | 1968-09-06T00:00:00.000Z

</p>
</details>

## Задача №55
**Дано**
* Удалить компании, совершившие наименьшее количество рейсов.
**Решение задачи №55**
```sql
delete from Company
where id in
    (
        select company from Trip
        group by company
        having count(id) = 
            (
                select min(count) from (select count(id) as count from Trip group by company) as a
            )
    );
```
<details><summary>Результат выполнения №55</summary>
<p>

id | name
-- | --
1 | Don_avia
5 | British_AW

</p>
</details>

## Задача №56
**Дано**
* Удалить все перелеты, совершенные из Москвы (Moscow).
**Решение задачи №56**
```sql
delete from Trip 
where town_from = 'Moscow';
```
<details><summary>Результат выполнения №56</summary>
<p>

id | company | plane | town_from | town_to | time_out | time_in
-- | -- | -- | -- | -- | -- | --
1100 | 4 | Boeing | Rostov | Paris | 1900-01-01T14:30:00.000Z | 1900-01-01T17:50:00.000Z
1101 | 4 | Boeing | Paris | Rostov | 1900-01-01T08:12:00.000Z | 1900-01-01T11:45:00.000Z
1123 | 3 | TU-154 | Rostov | Vladivostok | 1900-01-01T16:20:00.000Z | 1900-01-02T03:40:00.000Z
1124 | 3 | TU-154 | Vladivostok | Rostov | 1900-01-01T09:00:00.000Z | 1900-01-01T19:50:00.000Z
1146 | 2 | IL-86 | Rostov | Moscow | 1900-01-01T17:55:00.000Z | 1900-01-01T20:01:00.000Z
1181 | 1 | TU-134 | Rostov | Moscow | 1900-01-01T06:12:00.000Z | 1900-01-01T08:01:00.000Z
1187 | 1 | TU-134 | Rostov | Moscow | 1900-01-01T15:42:00.000Z | 1900-01-01T17:39:00.000Z
1195 | 1 | TU-154 | Rostov | Moscow | 1900-01-01T23:30:00.000Z | 1900-01-02T01:11:00.000Z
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

## Задача №57
Снова работаем с [базой расписания занятий учеников](https://github.com/IgoBlo/complete-analytics-cheat-sheet/wiki/SQL-%D0%A0%D0%B5%D1%88%D0%B5%D0%BD%D0%B8%D0%B5-%D0%B7%D0%B0%D0%B4%D0%B0%D1%87/_edit#%D1%81%D1%85%D0%B5%D0%BC%D0%B0-%D0%B8-%D1%82%D0%B0%D0%B1%D0%BB%D0%B8%D1%86%D1%8B-%D0%B1%D0%B4-2)
**Дано**
* Перенести расписание всех занятий на 30 мин. вперед.
**Решение задачи №57**
```sql
update Timepair
set start_pair = adddate(start_pair, interval 30 minute),
    end_pair = adddate(end_pair, interval 30 minute);
```
<details><summary>Результат выполнения №57</summary>
<p>

id | start_pair | end_pair
-- | -- | --
1 | 09:00:00 | 09:45:00
2 | 09:50:00 | 10:35:00
3 | 10:45:00 | 11:30:00
4 | 11:35:00 | 12:20:00
5 | 13:20:00 | 14:05:00
6 | 14:10:00 | 14:55:00
7 | 15:05:00 | 15:50:00
8 | 15:55:00 | 16:40:00

</p>
</details>

# Схема и таблицы БД "Бронирование комнат"

![image](https://user-images.githubusercontent.com/33627510/221378533-02e4df0e-9aaa-4044-99a9-36b010da5f85.png)

<details><summary>Users</summary>
<p>

id | name | email | email_verified_at | password | phone_number
-- | -- | -- | -- | -- | --
1 | Bruce Willis | barjam@hotmail.com | 2016-07-05T12:20:49.000Z | o8sdffsmgtswxjvxxl31 | +1 202 555 0128
2 | George Clooney | tellis@me.com | 2016-02-22T00:17:42.000Z | sx8pav3ggtvfwdz1yte7 | +1 202 555 0145
3 | Kevin Costner | metzzo@hotmail.com | 2016-03-26T00:01:52.000Z | l51q47urv4hbqqa5f87g | +1 202 555 0197
4 | Donald Sutherland | ralamosm@verizon.net | 2016-11-03T13:01:34.000Z | pj2625765oehrlpk6lo4 | +1 202 555 0161
5 | Jennifer Lopez | barjam@hotmail.com | 2016-03-02T09:35:57.000Z | c70n1nz39ggc9881ybst | +1 202 555 0145
6 | Ray Liotta | jdhedden@comcast.net | 2017-02-24T04:08:45.000Z | qpnuvi7mndgl1qmxgdl1 | +1 202 555 0166
7 | Samuel L. Jackson | moonlapse@outlook.com | 2018-07-19T11:16:13.000Z | i6yvht95527z3idgqx9y | +1 202 555 0162
8 | Nikole Kidman | okroeger@msn.com | 2016-09-17T14:47:01.000Z | 3bhg1l720u1reugsmbfc | +1 202 555 0146
9 | Alan Rickman | karasik@verizon.net | 2016-10-03T14:47:09.000Z | 86ezqmymrhof0w81x3n9 | +1 202 555 0182
10 | Kurt Russell | gator@live.com | 2016-08-18T22:26:00.000Z | 4wwzx2kpn81410q79ieh | +1 202 555 0134
11 | Harrison Ford | kostas@hotmail.com | 2016-12-05T07:35:14.000Z | u8sxb8byhaajee65n9t2 | +1 202 555 0124
12 | Russell Crowe | glenz@att.net | 2018-01-04T21:20:27.000Z | ywtkc8tns9le6aioalyf | +1 202 555 0171
13 | Steve Martin | nelson@outlook.com | 2016-07-29T04:25:00.000Z | w76yphg3kvzg77ilmxfs | +1 202 555 0138
14 | Michael Caine | dmouse@live.com | 2016-04-24T01:31:46.000Z | 7k6m698ky9de34yc9zrh | +1 202 555 0151
15 | Angelina Jolie | chance@att.net | 2018-06-22T14:07:50.000Z | f403jj1cpkzoiwicn0kz | +1 202 555 0173
16 | Mel Gibson | rohitm@yahoo.ca | 2016-01-02T11:42:58.000Z | hojjtsy7rt0v7we42vlr | +1 202 555 0152
17 | Michael Douglas | timtroyr@hotmail.com | 2016-08-02T12:50:51.000Z | 03ga9r324u8n25ujb5ue | +1 202 555 0106
18 | John Travolta | wainwrig@msn.com | 2016-11-19T12:30:43.000Z | fzjhl0v82o0amalr8649 | +1 202 555 0176
19 | Sylvester Stallone | kohlis@aol.com | 2018-10-04T00:16:57.000Z | b26226km8w1qfzqpi9so | +353 20 910 6141
20 | Tommy Lee Jones | szymansk@live.com | 2018-03-09T11:08:34.000Z | c46s9eodm9k3qiwvju3y | +353 20 912 2322
21 | Catherine Zeta-Jones | flakeg@hotmail.com | 2016-04-02T12:28:19.000Z | izq356fwuzdhc6u1skan | +353 20 911 3955
22 | Antonio Banderas | sassen@verizon.net | 2018-03-23T08:15:47.000Z | wftjnqkjfqi7dj7g6oeo | +353 20 917 9717
23 | Kim Basinger | jaesenj@sbcglobal.net | 2017-09-27T00:28:22.000Z | h60m7wovjopzp9kx4m3m | +353 20 913 3636
24 | Sam Neill | clkao@live.com | 2017-02-05T22:24:13.000Z | 3rpgiccs25fj7apg246s | +353 20 914 1612
25 | Hideo Kojima | admin@sql-academy.org | 2017-03-08T14:15:51.000Z | 97shpolky5vg3b2qn2wu | +7 401 452 0052
26 | ClINT Eastwood | froodian@verizon.net | 2019-02-10T09:43:59.000Z | ogbjpnp7vlzwxu4bj0bs | +7 401 722 0912
27 | Brad Pitt | kewley@optonline.net | 2017-02-11T05:45:15.000Z | 829j2ygocn8btzae49kv | +7 401 741 3797
28 | Johnny Depp | cgarcia@yahoo.ca | 2017-05-26T01:19:06.000Z | qpp6hbnae42cdhmxlk4j | +7 401 195 7363
29 | Pierce Brosnan | treeves@icloud.com | 2019-03-08T01:56:00.000Z | lqiwecclne9rv8woo2go | +7 401 749 3620
30 | Sean Connery | jschauma@icloud.com | 2016-05-21T00:45:17.000Z | lyh4jkdxkvtvulvqi5db | +7 401 511 6783
31 | Bruce Willis | kewley@icloud.com | 2016-12-08T20:18:59.000Z | 0ofa2khvnptiackbssv0 | +375 154 771 3462
32 | Mullah Omar | jgoerzen@me.com | 2019-07-18T06:50:42.000Z | f3ft4fwo7vafvqb0ugk5 | +375 154 802 9505
33 | Vasanta Roberta | roberta@me.com | 2017-08-11T06:43:43.000Z | f3ftsdfsdffvqb0ugk5 | +11 444 812 1315

</p>
</details>

<details><summary>Reservations</summary>
<p>

id | user_id | room_id | start_date | end_date | price | total
-- | -- | -- | -- | -- | -- | --
1 | 1 | 1 | 2018-11-13T12:00:00.000Z | 2018-11-15T12:00:00.000Z | 140 | 280
2 | 2 | 1 | 2018-10-09T12:00:00.000Z | 2018-10-12T12:00:00.000Z | 120 | 360
3 | 12 | 1 | 2018-12-29T12:00:00.000Z | 2019-01-07T12:00:00.000Z | 180 | 1620
4 | 13 | 1 | 2019-02-01T12:00:00.000Z | 2019-02-02T12:00:00.000Z | 145 | 145
5 | 17 | 1 | 2019-02-02T12:00:00.000Z | 2019-02-04T12:00:00.000Z | 149 | 298
6 | 14 | 2 | 2020-03-21T09:00:00.000Z | 2020-03-23T09:00:00.000Z | 225 | 450
7 | 19 | 13 | 2020-03-21T10:00:00.000Z | 2020-04-21T10:00:00.000Z | 89 | 2679
8 | 29 | 16 | 2019-06-14T10:00:00.000Z | 2019-06-24T10:00:00.000Z | 140 | 1400
9 | 32 | 21 | 2019-05-11T10:00:00.000Z | 2019-05-14T10:00:00.000Z | 270 | 810
10 | 13 | 21 | 2019-11-04T10:00:00.000Z | 2019-11-06T10:00:00.000Z | 280 | 560
11 | 9 | 21 | 2020-02-28T10:00:00.000Z | 2020-02-29T10:00:00.000Z | 290 | 290
12 | 7 | 19 | 2020-05-01T10:00:00.000Z | 2020-05-02T10:00:00.000Z | 99 | 99
13 | 15 | 8 | 2020-01-19T12:00:00.000Z | 2020-01-21T12:00:00.000Z | 78 | 156
14 | 13 | 7 | 2019-09-13T10:00:00.000Z | 2019-09-17T10:00:00.000Z | 60 | 240
15 | 12 | 5 | 2020-05-14T10:00:00.000Z | 2020-05-15T10:00:00.000Z | 80 | 80
16 | 10 | 5 | 2020-03-26T10:00:00.000Z | 2020-03-27T10:00:00.000Z | 80 | 80
17 | 11 | 50 | 2019-11-18T11:00:00.000Z | 2019-11-25T11:00:00.000Z | 80 | 560
18 | 27 | 49 | 2019-09-18T11:00:00.000Z | 2019-09-20T11:00:00.000Z | 110 | 220
19 | 28 | 49 | 2020-04-01T11:00:00.000Z | 2020-04-02T11:00:00.000Z | 115 | 115
20 | 1 | 49 | 2020-06-01T10:00:00.000Z | 2020-06-11T10:00:00.000Z | 115 | 1150
21 | 2 | 48 | 2019-11-07T10:00:00.000Z | 2019-11-10T10:00:00.000Z | 110 | 330
22 | 12 | 32 | 2020-01-14T13:00:00.000Z | 2020-01-18T13:00:00.000Z | 52 | 208
23 | 12 | 32 | 2019-09-17T13:00:00.000Z | 2019-09-18T13:00:00.000Z | 52 | 52
24 | 7 | 19 | 2020-01-08T13:00:00.000Z | 2020-01-11T13:00:00.000Z | 99 | 297
25 | 18 | 19 | 2019-11-01T10:00:00.000Z | 2019-11-16T10:00:00.000Z | 99 | 1485
26 | 21 | 17 | 2019-11-03T09:00:00.000Z | 2019-11-05T09:00:00.000Z | 215 | 430
27 | 31 | 25 | 2020-04-20T09:00:00.000Z | 2020-04-22T09:00:00.000Z | 120 | 240
28 | 21 | 14 | 2020-02-08T10:00:00.000Z | 2020-02-12T10:00:00.000Z | 85 | 340
29 | 21 | 39 | 2019-12-08T10:00:00.000Z | 2019-12-09T10:00:00.000Z | 150 | 150
30 | 3 | 38 | 2020-03-20T10:00:00.000Z | 2020-03-23T10:00:00.000Z | 185 | 555

</p>
</details>

<details><summary>Rooms</summary>
<p>

id | home_type | address | has_tv | has_internet | has_kitchen | has_air_con | price | owner_id | latitude | longitude
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
1 | Private room | 11218, Friel Place, New York | 1 | 1 | 1 | 0 | 149 | 1 | 40.6475 | -73.9724
2 | Entire home/apt | 10018, 6th Avenue, New York | 0 | 1 | 1 | 1 | 225 | 1 | 40.7536 | -73.9838
3 | Private room | 10027, West 128th Street, New York | 1 | 0 | 0 | 1 | 150 | 2 | 40.809 | -73.9419
4 | Entire home/apt | 11238, Gates Avenue, New York | 1 | 0 | 0 | 1 | 89 | 2 | 40.6851 | -73.9598
5 | Entire home/apt | 10029, Park Avenue, New York | 0 | 1 | 1 | 1 | 80 | 3 | 40.7985 | -73.944
6 | Entire home/apt | 10016, East 38th Street, New York | 0 | 1 | 0 | 0 | 200 | 3 | 40.7477 | -73.975
7 | Private room | 11216, Lexington Avenue, New York | 0 | 0 | 1 | 1 | 60 | 4 | 40.6869 | -73.956
8 | Private room | 10019, West 53rd Street, New York | 1 | 0 | 0 | 1 | 79 | 14 | 40.7649 | -73.9849
9 | Private room | 10025, West 107th Street, New York | 1 | 0 | 1 | 0 | 79 | 6 | 40.8018 | -73.9672
10 | Entire home/apt | 10002, Rutgers Street, New York | 1 | 0 | 1 | 0 | 150 | 7 | 40.7134 | -73.9904
11 | Entire home/apt | 10025, West 109th Street, New York | 1 | 1 | 0 | 0 | 135 | 8 | 40.8032 | -73.9654
12 | Private room | 10036, West 47th Street, New York | 0 | 0 | 1 | 1 | 85 | 10 | 40.7608 | -73.9887
13 | Private room | 11215, 11th Street, New York | 0 | 0 | 0 | 0 | 89 | 11 | 40.6683 | -73.9878
14 | Private room | 10025, West 106th Street, New York | 0 | 0 | 0 | 1 | 85 | 12 | 40.7983 | -73.9611
15 | Entire home/apt | 10014, Perry Street, New York | 1 | 0 | 0 | 1 | 120 | 13 | 40.7353 | -74.0052
16 | Entire home/apt | 11211, South 4th Street, New York | 0 | 0 | 1 | 0 | 140 | 14 | 40.7084 | -73.9535
17 | Entire home/apt | 11205, Willoughby Avenue, New York | 0 | 0 | 1 | 0 | 215 | 15 | 40.6917 | -73.9718
18 | Private room | 10011, West 21st Street, New York | 1 | 1 | 0 | 1 | 140 | 16 | 40.7419 | -73.995
19 | Entire home/apt | 11216, Bergen Street, New York | 1 | 1 | 1 | 1 | 99 | 17 | 40.6759 | -73.9469
20 | Entire home/apt | 10026-2864, Duke Ellington Circle, New York | 0 | 0 | 0 | 0 | 190 | 18 | 40.7968 | -73.9487
21 | Entire home/apt | 11249, North 8th Street, New York | 1 | 1 | 1 | 1 | 299 | 19 | 40.7184 | -73.9572
22 | Private room | 11217, Saint Marks Avenue, New York | 1 | 0 | 0 | 1 | 130 | 20 | 40.6807 | -73.9771
23 | Private room | 11217, 5th Avenue, New York | 1 | 1 | 1 | 1 | 80 | 21 | 40.6799 | -73.978
24 | Private room | 11217, 5th Avenue, New York | 1 | 1 | 1 | 0 | 110 | 22 | 40.68 | -73.9787
25 | Entire home/apt | 11221, Hancock Street, New York | 1 | 0 | 0 | 0 | 120 | 23 | 40.6837 | -73.9403
26 | Private room | 11218, Terrace Place, New York | 1 | 1 | 0 | 0 | 60 | 24 | 40.656 | -73.9752
27 | Private room | 10034, Seaman Avenue, New York | 1 | 1 | 0 | 0 | 80 | 25 | 40.8675 | -73.9264
28 | Entire home/apt | 10019, West 56th Street, New York | 1 | 1 | 1 | 0 | 150 | 26 | 40.7672 | -73.9853
29 | Private room | 10034, Post Avenue, New York | 1 | 0 | 0 | 0 | 44 | 27 | 40.8648 | -73.9211
30 | Entire home/apt | 10003, East 10th Street, New York | 0 | 1 | 1 | 0 | 180 | 28 | 40.7292 | -73.9854
31 | Private room | 10031, West 140th Street, New York | 0 | 0 | 1 | 1 | 50 | 29 | 40.8224 | -73.951
32 | Private room | 10027, West 126th Street, New York | 0 | 0 | 1 | 1 | 52 | 30 | 40.813 | -73.9547
33 | Private room | 11222, Lombardy Street, New York | 0 | 1 | 0 | 0 | 55 | 31 | 40.7222 | -73.9376
34 | Private room | 10031, West 138th Street, New York | 1 | 0 | 1 | 0 | 50 | 32 | 40.8213 | -73.9532
35 | Private room | 11216, Jefferson Avenue, New York | 1 | 0 | 0 | 0 | 70 | 32 | 40.6831 | -73.9547
36 | Private room | 11215, 10th Street, New York | 1 | 0 | 0 | 1 | 89 | 32 | 40.6687 | -73.9878
37 | Private room | 11221, Lexington Avenue, New York | 0 | 1 | 0 | 0 | 35 | 2 | 40.6888 | -73.9431
38 | Entire home/apt | 11237, Troutman Street, New York | 1 | 0 | 1 | 0 | 85 | 1 | 40.7019 | -73.9275
39 | Private room | 11226, Marlborough Road, New York | 0 | 1 | 0 | 0 | 150 | 25 | 40.637 | -73.9633
40 | Shared room | 10002, East Broadway, New York | 1 | 1 | 1 | 1 | 40 | 25 | 40.714 | -73.9892
41 | Private room | 10009, East 4th Street, New York | 0 | 0 | 0 | 0 | 68 | 25 | 40.7229 | -73.982
42 | Entire home/apt | 11215, 13th Street, New York | 1 | 1 | 1 | 0 | 120 | 25 | 40.6628 | -73.9797
43 | Private room | 11205, Park Avenue, New York | 1 | 0 | 1 | 1 | 120 | 12 | 40.6967 | -73.9758
44 | Private room | 10024, West 87th Street, New York | 0 | 1 | 1 | 0 | 135 | 21 | 40.7901 | -73.9793
45 | Entire home/apt | 10027, West 130th Street, New York | 0 | 1 | 1 | 0 | 150 | 21 | 40.8117 | -73.9448
46 | Entire home/apt | 11225, Ocean Avenue, New York | 0 | 0 | 1 | 1 | 150 | 21 | 40.6594 | -73.9624
47 | Private room | 11101, 21st Street, New York | 1 | 0 | 0 | 1 | 130 | 26 | 40.7477 | -73.9474
48 | Entire home/apt | 11207, Fulton Street, New York | 1 | 1 | 0 | 0 | 110 | 16 | 40.6811 | -73.9559
49 | Entire home/apt | 11221, Throop Avenue, New York | 1 | 1 | 0 | 0 | 115 | 15 | 40.6855 | -73.9409
50 | Private room | 11205, Washington Park, New York | 1 | 0 | 1 | 1 | 80 | 15 | 40.6914 | -73.9738

</p>
</details>

<details><summary>Reviews</summary>
<p>

id | reservation_id | rating
-- | -- | --
1 | 1 | 4
2 | 3 | 5
3 | 4 | 5
4 | 5 | 5
5 | 8 | 4
6 | 9 | 3
7 | 10 | 2
8 | 12 | 2
9 | 13 | 5
10 | 14 | 4
11 | 15 | 3
12 | 16 | 2
13 | 17 | 5
14 | 18 | 4
15 | 19 | 4
16 | 20 | 4
17 | 21 | 5
18 | 25 | 5
19 | 26 | 4
20 | 28 | 1
21 | 29 | 2
22 | 30 | 3

</p>
</details>

## Задача №58
**Дано**
* Добавить отзыв с рейтингом 5 на жилье, находящиеся по адресу "11218, Friel Place, New York", от имени "George Clooney"
* В качестве первичного ключа (id) укажите количество записей в таблице + 1.
* Резервация комнаты, на которую вам нужно оставить отзыв, уже была сделана, нужно лишь ее найти.
**Решение задачи №58**
```sql
insert into Reviews
values ((select count(*) as count from Reviews as a) + 1,(select b.id from Reservations as b
join Users as u on u.id = b.user_id 
where u.name = 'George Clooney' and room_id = 1),5);
```
<details><summary>Результат выполнения №58</summary>
<p>

id | reservation_id | rating
-- | -- | --
1 | 1 | 4
2 | 3 | 5
3 | 4 | 5
4 | 5 | 5
5 | 8 | 4
6 | 9 | 3
7 | 10 | 2
8 | 12 | 2
9 | 13 | 5
10 | 14 | 4
11 | 15 | 3
12 | 16 | 2
13 | 17 | 5
14 | 18 | 4
15 | 19 | 4
16 | 20 | 4
17 | 21 | 5
18 | 25 | 5
19 | 26 | 4
20 | 28 | 1
21 | 29 | 2
22 | 30 | 3
23 | 2 | 5

</p>
</details>

## Задача №59
**Дано**
* Вывести пользователей, указавших Белорусский номер телефона ? Телефонный код Белоруссии +375.
* Поля в результирующей таблице: *
**Решение задачи №59**
```sql
select * from Users
where phone_number like '+375%';
```
<details><summary>Результат выполнения №59</summary>
<p>

id | name | email | email_verified_at | password | phone_number
-- | -- | -- | -- | -- | --
31 | Bruce Willis | kewley@icloud.com | 2016-12-08T20:18:59.000Z | 0ofa2khvnptiackbssv0 | +375 154 771 3462
32 | Mullah Omar | jgoerzen@me.com | 2019-07-18T06:50:42.000Z | f3ft4fwo7vafvqb0ugk5 | +375 154 802 9505

</p>
</details>

## Задача №60
Снова используется [база с расписанием занятий учеников](https://github.com/IgoBlo/complete-analytics-cheat-sheet/wiki/SQL-%D0%A0%D0%B5%D1%88%D0%B5%D0%BD%D0%B8%D0%B5-%D0%B7%D0%B0%D0%B4%D0%B0%D1%87-sql-academy.org/_edit#%D1%81%D1%85%D0%B5%D0%BC%D0%B0-%D0%B8-%D1%82%D0%B0%D0%B1%D0%BB%D0%B8%D1%86%D1%8B-%D0%B1%D0%B4-2) 
**Дано**
* Выведите идентификаторы преподавателей, которые хотя бы один раз за всё время преподавали в каждом из одиннадцатых классов.
* Поля в результирующей таблице: **teacher**
**Решение задачи №60**
```sql
select s.teacher from Schedule as s
    join Class as c on s.class = c.id
    where c.name like '11%'
    group by s.teacher 
    having count(distinct c.name) >1;
```
<details><summary>Результат выполнения №60</summary>
<p>

|teacher|
|--|
2
3
6
8
10
11
13

</p>
</details>

## Задача №61
**Дано**
* Выведите список комнат, которые были зарезервированы в течение 12 недели 2020 года.
* Поля в результирующей таблице: Rooms.*
**Решение задачи №61**
```sql
select distinct Rooms.* from Rooms
	join Reservations as re on re.room_id = Rooms.id
	where week(re.start_date, 1) = 12 and year(re.start_date) = 2020;
```
<details><summary>Результат выполнения №61</summary>
<p>

id | home_type | address | has_tv | has_internet | has_kitchen | has_air_con | price | owner_id | latitude | longitude
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
2 | Entire home/apt | 10018, 6th Avenue, New York | 0 | 1 | 1 | 1 | 225 | 1 | 40.7536 | -73.9838
13 | Private room | 11215, 11th Street, New York | 0 | 0 | 0 | 0 | 89 | 11 | 40.6683 | -73.9878
38 | Entire home/apt | 11237, Troutman Street, New York | 1 | 0 | 1

</p>
</details>

## Задача №62
**Дано**
* Вывести в порядке убывания популярности доменные имена 2-го уровня, используемые пользователями для электронной почты. Полученный результат необходимо дополнительно отсортировать по возрастанию названий доменных имён.
* Поля в результирующей таблице: **domain**, **count**
* Для эл. почты index@gmail.com доменным именем 2-го уровня будет gmail.com.
**Решение задачи №62**
```sql
select substring_index(email, '@', -1) as domain, count(*) as count from Users
group by domain
order by count desc, domain;
```
<details><summary>Результат выполнения №62</summary>
<p>

domain | count
-- | --
hotmail.com | 6
live.com | 4
verizon.net | 4
icloud.com | 3
me.com | 3
att.net | 2
msn.com | 2
outlook.com | 2
yahoo.ca | 2
aol.com | 1
comcast.net | 1
optonline.net | 1
sbcglobal.net | 1
sql-academy.org | 1

</p>
</details>

## Задача №63
Снова работаем с базой расписания учеников
**Дано**
* Выведите отсортированный список (по возрастанию) имен студентов в виде Фамилия.И.О.
* Поля в результирующей таблице: **name**
**Решение задачи №63**
```sql
select concat(last_name,'.',left(first_name,1),'.',left(middle_name,1),'.') as name from Student
order by name;
```
<details><summary>Результат выполнения №63</summary>
<p>

|name|
|--|
Alekseev.I.S.
Avdeeva.Y.D.
Baranov.G.V.
Belozyorova.A.A.
Belyakov.E.P.
Biryukov.S.V.
Bogdanov.M.G.
Bolshakova.V.A.
Borisova.L.M.
Cvetkov.V.S.
Davydova.N.N.
Drozdov.F.R.
Efremov.I.A.
Eliseev.V.E.
Evseeva.A.F.
Evseeva.V.L.
Fadeeva.M.V.
Filippov.I.E.
Fokina.Z.I.
Ignatov.L.N.
Kabanova.M.V.
Kalashnikova.A.A.
Kapustin.G.G.
Kolobov.G.K.
Krasilnikov.V.G.
Kryukov.L.R.
Kulagina.A.D.
Lapina.R.S.
Lapina.V.Y.
Lazarev.S.L.
Lazareva.A.D.
Lukina.A.A.
Makarov.D.M.
Makarova.V.Y.
Markov.Y.D.
Mel.D.N.
Morozova.S.I.
Muravyov.S.V.
Myasnikova.K.F.
Myasnikova.N.I.
Nekrasov.I.V.
Nesterov.G.T.
Nikitin.A.V.
Noskov.G.D.
Novikova.V.O.
Odincova.N.I.
Orekhova.G.Y.
Osipov.D.I.
Osipova.A.O.
Ovchinnikov.G.D.
Panfilov.V.E.
Rozhkov.Y.L.
Rusakov.T.F.
Samojlova.E.F.
Savina.L.T.
Sazonova.V.A.
Seliverstova.S.Y.
Sergeev.A.B.
Sergeeva.V.Y.
SHarapova.A.I.
SHarova.V.Y.
SHCHerbakova.L.S.
SHilov.R.N.
SHilova.E.B.
SHubin.K.V.
Sidorova.P.K.
Silina.A.T.
Simonov.B.I.
Smirnova.K.G.
Sokolov.N.F.
Strelkov.G.A.
Subbotin.T.I.
Tarasov.S.V.
Trofimov.D.L.
Trofimov.S.S.
Ustinov.V.G.
Ustinova.E.A.
Vishnyakova.Y.R.
Voroncova.A.A.
Voronov.S.A.
YAkushev.M.L.
Zaharova.L.V.
Zaharova.N.I.
ZHdanov.A.V.

</p>
</details>

## Задача №64
**Дано**
* Вывести количество бронирований по каждому месяцу каждого года, в которых было хотя бы 1 бронирование. Результат отсортируйте в порядке возрастания даты бронирования.
* Поля в результирующей таблице: **year**, **month**, **amount**
* Используйте конструкцию "as year", "as month" и "as amount" для вывода года и месяца бронирования, количества таких бронирований соответственно.
**Решение задачи №64**
```sql
select year(start_date) as year, month(start_date) as month, count(*) as amount from Reservations
	group by year, month 
	having amount > 0
	order by year, month;
```
<details><summary>Результат выполнения №64</summary>
<p>

year | month | amount
-- | -- | --
2018 | 10 | 1
2018 | 11 | 1
2018 | 12 | 1
2019 | 2 | 2
2019 | 5 | 1
2019 | 6 | 1
2019 | 9 | 3
2019 | 11 | 5
2019 | 12 | 1
2020 | 1 | 3
2020 | 2 | 2
2020 | 3 | 4
2020 | 4 | 2
2020 | 5 | 2
2020 | 6 | 1

</p>
</details>

## Задача №65
**Дано**
* Необходимо вывести рейтинг для комнат, которые хоть раз арендовали, как среднее значение рейтинга отзывов округленное до целого вниз.
* Поля в результирующей таблице: **room_id**, **rating**
* Используйте конструкцию "as rating" для вывода рейтинга.
**Решение задачи №65**
```sql
select res.room_id, floor(avg(re.rating)) as rating from Reservations as res
	join Reviews as re on re.reservation_id=res.id 
	group by res.room_id;
```
<details><summary>Результат выполнения №65</summary>
<p>

room_id | rating
-- | --
1 | 4
16 | 4
21 | 2
19 | 3
8 | 5
7 | 4
5 | 2
50 | 5
49 | 4
48 | 5
17 | 4
14 | 1
39 | 2
38 | 3

</p>
</details>

## Задача №66
**Дано**
* Вывести список комнат со всеми удобствами (наличие ТВ, интернета, кухни и кондиционера), а также общее количество дней и сумму за все дни аренды каждой из таких комнат.
* Поля в результирующей таблице: **home_type**, **address**, **days**, **total_fee**
* Используйте конструкции "as days" и "as total_fee" для вывода количества дней и суммы аренды, соответственно.
* Если комната не сдавалась, то количество дней и сумму вывести как 0.
**Решение задачи №66**
```sql
select
        r.home_type
       ,r.address
       ,coalesce(sum(day(res.end_date)-day(res.start_date)), 0) as days
       ,coalesce(sum(res.total), 0)                             as total_fee
from
         Rooms r
         left join
                Reservations res  
                  on
                           res.room_id = r.id
where
        r.has_tv           != 0
        and r.has_internet != 0
        and r.has_kitchen  != 0
        and r.has_air_con  != 0
group by
        r.address
       ,r.home_type
;
```
<details><summary>Результат выполнения №66</summary>
<p>

home_type | address | days | total_fee
-- | -- | -- | --
Entire home/apt | 11249, North 8th Street, New York | 6 | 1660
Entire home/apt | 11216, Bergen Street, New York | 19 | 1881
Private room | 11217, 5th Avenue, New York | 0 | 0
Shared room | 10002, East Broadway, New York | 0 | 0

</p>
</details>

## Задача №67
**Дано**
* Вывести время отлета и время прилета для каждого перелета в формате "ЧЧ:ММ, ДД.ММ - ЧЧ:ММ, ДД.ММ", где часы и минуты с ведущим нулем, а день и месяц без.
* Поля в результирующей таблице: *flight_time*
**Решение задачи №67**
```sql
select
              concat(date_format(time_out, '%H:%i, %e.%c'), ' - ', date_format(time_in, '%H:%i, %e.%c')) as flight_time
from
       Trip;
```
<details><summary>Результат выполнения №67</summary>
<p>

|flight_time|
|--|
|14:30, 1.1 - 17:50, 1.1|
|08:12, 1.1 - 11:45, 1.1|
|16:20, 1.1 - 03:40, 2.1|
|09:00, 1.1 - 19:50, 1.1|
|09:35, 1.1 - 11:23, 1.1|
|17:55, 1.1 - 20:01, 1.1|
|06:12, 1.1 - 08:01, 1.1|
|12:35, 1.1 - 14:30, 1.1|
|15:42, 1.1 - 17:39, 1.1|
|22:50, 1.1 - 00:48, 2.1|
|23:30, 1.1 - 01:11, 2.1|
|04:00, 1.1 - 05:45, 1.1|
|01:00, 1.1 - 11:00, 1.1|
|12:00, 1.1 - 02:00, 2.1|
|03:00, 1.1 - 13:00, 1.1|
|14:00, 1.1 - 06:00, 2.1|
|09:00, 1.1 - 20:00, 1.1|
|18:00, 1.1 - 08:00, 2.1|
|18:00, 1.1 - 06:00, 2.1|
|22:00, 1.1 - 12:00, 2.1|
|03:00, 1.1 - 04:00, 1.1|
|22:00, 1.1 - 23:00, 1.1|

</p>
</details>

## Задача №68
**Дано**
* Для каждой комнаты, которую снимали как минимум 1 раз, найдите имя человека, снимавшего ее последний раз, и дату, когда он выехал
* Поля в результирующей таблице: *room_id*, *name*, *end_date*
**Решение задачи №68**
```sql
with t as
     (
              select
                       room_id
                     , max(end_date) as end_date
              from
                       Reservations
              group by
                       room_id
              having
                       count(*) > 0
     )
     
select
       res.room_id
     , u.name
     , res.end_date
from
       Reservations as res
       join
              t
              on
                     t.room_id      = res.room_id
                     and t.end_date = res.end_date
       join
              Users as u
              on
                     u.id = res.user_id;
```
<details><summary>Результат выполнения №68</summary>
<p>

room_id | name | end_date
-- | -- | --
1 | Michael Douglas | 2019-02-04T12:00:00.000Z
2 | Michael Caine | 2020-03-23T09:00:00.000Z
13 | Sylvester Stallone | 2020-04-21T10:00:00.000Z
16 | Pierce Brosnan | 2019-06-24T10:00:00.000Z
21 | Alan Rickman | 2020-02-29T10:00:00.000Z
19 | Samuel L. Jackson | 2020-05-02T10:00:00.000Z
8 | Angelina Jolie | 2020-01-21T12:00:00.000Z
7 | Steve Martin | 2019-09-17T10:00:00.000Z
5 | Russell Crowe | 2020-05-15T10:00:00.000Z
50 | Harrison Ford | 2019-11-25T11:00:00.000Z
49 | Bruce Willis | 2020-06-11T10:00:00.000Z
48 | George Clooney | 2019-11-10T10:00:00.000Z
32 | Russell Crowe | 2020-01-18T13:00:00.000Z
17 | Catherine Zeta-Jones | 2019-11-05T09:00:00.000Z
25 | Bruce Willis | 2020-04-22T09:00:00.000Z
14 | Catherine Zeta-Jones | 2020-02-12T10:00:00.000Z
39 | Catherine Zeta-Jones | 2019-12-09T10:00:00.000Z
38 | Kevin Costner | 2020-03-23T10:00:00.000Z

</p>
</details>

## Задача №69
**Дано**
* Вывести идентификаторы всех владельцев комнат, что размещены на сервисе бронирования жилья и сумму, которую они заработали
* Поля в результирующей таблице: *owner_id*, *total_earn*
**Решение задачи №69**
```sql
with t as
  (select distinct owner_id,
                   id
   from Rooms)
select t.owner_id,
       if(sum(total) is null, 0, sum(total)) as total_earn
from t
left join Reservations res on res.room_id = t.id
group by owner_id;
```
<details><summary>Результат выполнения №69</summary>
<p>

owner_id | total_earn
-- | --
1 | 3708
11 | 2679
14 | 1556
19 | 1660
17 | 1881
4 | 240
3 | 160
15 | 2475
16 | 330
30 | 260
23 | 240
12 | 340
25 | 150
2 | 0
6 | 0
7 | 0
8 | 0
10 | 0
13 | 0
18 | 0
20 | 0
21 | 0
22 | 0
24 | 0
26 | 0
27 | 0
28 | 0
29 | 0
31 | 0
32 | 0

</p>
</details>

## Задача №70
**Дано**
* Необходимо категоризовать жилье на economy, comfort, premium по цене соответственно <= 100, 100 < цена < 200, >= 200. В качестве результата вывести таблицу с названием категории и количеством жилья, попадающего в данную категорию
* Поля в результирующей таблице: *category*, *count*
**Решение задачи №70**
```sql
with t as(select 
    case 
        when price <= 100 then 'economy'
        when price >= 200 then 'premium'
        else 'comfort' 
    end category 
from Rooms)

select category, count(*) as 'count' from t 
group by category
order by count desc;
```
<details><summary>Результат выполнения №70</summary>
<p>

category | count
-- | --
economy | 24
comfort | 22
premium | 4

</p>
</details>

## Задача №71
**Дано**
* Найдите какой процент пользователей, зарегистрированных на сервисе бронирования, хоть раз арендовали или сдавали в аренду жилье. Результат округлите до сотых.
* Поля в результирующей таблице: *percent*
* Используйте конструкцию "as percent" для вывода процента активных пользователей. Пример, формата ответ - 65.23
**Решение задачи №71**
```sql
with t as (
             (select user_id
              from Reservations
              group by user_id)
           union
             (select owner_id
              from Reservations res
              join Rooms r on res.room_id = r.id
              group by owner_id))
select round(count(t.user_id) * 100 / count(distinct u.id), 2) as 'percent'
from Users u
left join t on t.user_id = u.id;
```
<details><summary>Результат выполнения №71</summary>
<p>

|percent|
|--|
|75.76|

</p>
</details>