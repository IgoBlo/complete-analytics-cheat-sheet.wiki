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