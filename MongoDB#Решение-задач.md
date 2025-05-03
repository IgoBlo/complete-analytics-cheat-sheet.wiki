# Collections
* [orders.json](https://github.com/user-attachments/files/20022867/orders.json)
* [posts.json](https://github.com/user-attachments/files/20022868/posts.json)
* [products.json](https://github.com/user-attachments/files/20022870/products.json)
* [users.json](https://github.com/user-attachments/files/20022871/users.json)

# Task #1 Find active users
// Find all active users, return only name, email and balance
```mongodb
db.users.find(
  { isActive: true },
  { name: 1, email: 1, balance: 1, _id: 0 }
)
.pretty()
```
<details><summary>Result</summary>
<p>

```
{
  name: 'Дмитрий Васильев',
  email: 'dmitry@example.com',
  balance: 750.5
}
```
```
{
  name: 'Иван Иванов',
  email: 'ivan@example.com',
  balance: 1500.5
}
```
```
{
  name: 'Елена Кузнецова',
  email: 'elena@example.com',
  balance: 1800.25
}
```
```
{
  name: 'Мария Петрова',
  email: 'maria@example.com',
  balance: 2300.75
}
```
</p>
</details>

# Task #2 Filter electronics over $700
// Find electronic products over $700, sorted by price descending
```mongodb
db.products.find(
  { category: "electronics", price: {$gt: 700}}
)
.sort({price: -1})
.pretty()
```

<details><summary>Result</summary>
<p>

```
{
  _id: ObjectId('5f8d1a3bb54764421b7156e3'),
  name: 'Ноутбук',
  category: 'electronics',
  price: 899.99,
  stock: 15,
  tags: [
    'laptop',
    'computer',
    'tech'
  ],
  details: {
    brand: 'Dell',
    model: 'XPS 15',
    specs: {
      cpu: 'Intel i7',
      ram: '16GB',
      storage: '512GB SSD'
    }
  }
}
```
</p>
</details>

# Task #3 Users with specific skill
// Find users who have JavaScript skill
```mongodb
db.users.find(
  {skills: "JavaScript"},
  {name: 1, skills: 1}
)
.pretty()
```
<details><summary>Result</summary>
<p>

```
{
  _id: ObjectId('5f8d0d55b54764421b7156de'),
  name: 'Иван Иванов',
  skills: [
    'JavaScript',
    'MongoDB',
    'Node.js'
  ]
}
```
```
{
  _id: ObjectId('5f8d0d55b54764421b7156e1'),
  name: 'Елена Кузнецова',
  skills: [
    'JavaScript',
    'React',
    'HTML',
    'CSS'
  ]
}
```
</p>
</details>

# Task #4 Complex conditions
// Find female users OR users with balance > 2000
```mongodb
db.users.find(
  {$or: [
    {gender: "female"}, 
    {balance: {$gt: 2000}}
  ]
})
.pretty()

```
<details><summary>Result</summary>
<p>

```
{
  _id: ObjectId('5f8d0d55b54764421b7156e1'),
  name: 'Елена Кузнецова',
  email: 'elena@example.com',
  age: 40,
  gender: 'female',
  registrationDate: 2020-08-12T09:30:15.000Z,
  preferences: {
    theme: 'light',
    language: 'en'
  },
  isActive: true,
  balance: 1800.25,
  skills: [
    'JavaScript',
    'React',
    'HTML',
    'CSS'
  ]
}
```
```
{
  _id: ObjectId('5f8d0d55b54764421b7156df'),
  name: 'Мария Петрова',
  email: 'maria@example.com',
  age: 32,
  gender: 'female',
  registrationDate: 2020-09-20T11:12:33.000Z,
  preferences: {
    theme: 'light',
    language: 'en'
  },
  isActive: true,
  balance: 2300.75,
  skills: [
    'Python',
    'SQL',
    'Data Analysis'
  ]
}
```
</p>
</details>

# Task #5 Order statistics
// Group orders by status with count and average total
```mongodb
db.orders.aggregate(
  [
    {$group: { 
      _id: "$status", 
      count: {$sum: 1}, 
      avgTotal: {$avg: "$total"}
    } 
}
])
.pretty()
```
<details><summary>Result</summary>
<p>

```
{
  _id: 'completed',
  count: 2,
  avgTotal: 484.98
}
```
```
{
  _id: 'shipped',
  count: 1,
  avgTotal: 749.98
}
```
```
{
  _id: 'processing',
  count: 1,
  avgTotal: 59.97
}
```
</p>
</details>

# Task #6 Orders with user info
// Join orders with user information
```mongodb
db.orders.aggregate([
  {
    $lookup: {
      from: "users",
      localField: "userId",
      foreignField: "_id",
      as: "user"
    }
  },
  { $unwind: "$user" },
  {
    $project: {
      "user.name": 1,
      total: 1,
      status: 1
    }
  }
]).pretty()
```
<details><summary>Result</summary>
<p>

```
{
  _id: ObjectId('5f8d1d2fb54764421b7156ea'),
  total: 749.98,
  status: 'shipped',
  user: {
    name: 'Елена Кузнецова'
  }
}
```
```
{
  _id: ObjectId('5f8d1d2fb54764421b7156e8'),
  total: 939.97,
  status: 'completed',
  user: {
    name: 'Иван Иванов'
  }
}
```
```
{
  _id: ObjectId('5f8d1d2fb54764421b7156eb'),
  total: 59.97,
  status: 'processing',
  user: {
    name: 'Дмитрий Васильев'
  }
}
```
```
{
  _id: ObjectId('5f8d1d2fb54764421b7156e9'),
  total: 29.99,
  status: 'completed',
  user: {
    name: 'Мария Петрова'
  }
}
```
</p>
</details>


# Task #7 Update operations
// Increase balance of active users by 10%
```mongodb
db.users.updateMany(
  { isActive: true },
  { $mul: {balance: 1.1 }}
)
```
<details><summary>Result</summary>
<p>

```
{
  acknowledged: true,
  insertedId: null,
  matchedCount: 4,
  modifiedCount: 4,
  upsertedCount: 0
}
```
</p>
</details>
