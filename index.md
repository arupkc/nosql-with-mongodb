# NoSQL Workshop — Code

Run in order in mongosh (Atlas or local). Replace `...` placeholders with your own values.

## Setup

**Before CRUD**

```javascript
use practice_db
```

**Before Aggregation (run once)**

```javascript
// 1) Clear anything left over from earlier parts
db.pets.drop()
db.customers.drop()
db.orders.drop()

// 2) Pets: 8 pets across 3 species
db.pets.insertMany([
  { name: "Rex",   species: "dog",    age: 3, price: 150, adopted: false },
  { name: "Bella", species: "dog",    age: 5, price: 120, adopted: true  },
  { name: "Max",   species: "dog",    age: 2, price: 180, adopted: false },
  { name: "Milo",  species: "cat",    age: 1, price: 90,  adopted: false },
  { name: "Luna",  species: "cat",    age: 4, price: 80,  adopted: true  },
  { name: "Simba", species: "cat",    age: 2, price: 110, adopted: false },
  { name: "Coco",  species: "parrot", age: 2, price: 200, adopted: false },
  { name: "Kiwi",  species: "parrot", age: 1, price: 160, adopted: true  }
])

// 3) Customers: 5 customers (two share a city on purpose)
db.customers.insertMany([
  { _id: "cust001", name: "Priya", city: "Kolkata" },
  { _id: "cust002", name: "Aman",  city: "Delhi"   },
  { _id: "cust003", name: "Riya",  city: "Mumbai"  },
  { _id: "cust004", name: "Zoya",  city: "Chennai" },
  { _id: "cust005", name: "Kabir", city: "Kolkata" }
])

// 4) Orders: 10 orders. Each item has qty and price; total = sum of qty x price
db.orders.insertMany([
  { _id: "o1",  customerId: "cust001", status: "completed", total: 38,
    items: [ { product: "Mouse", qty: 2, price: 15 }, { product: "Cable", qty: 1, price: 8 } ] },
  { _id: "o2",  customerId: "cust001", status: "completed", total: 25,
    items: [ { product: "Keyboard", qty: 1, price: 25 } ] },
  { _id: "o3",  customerId: "cust002", status: "completed", total: 55,
    items: [ { product: "Headphones", qty: 1, price: 40 }, { product: "Mouse", qty: 1, price: 15 } ] },
  { _id: "o4",  customerId: "cust002", status: "pending",   total: 30,
    items: [ { product: "Webcam", qty: 1, price: 30 } ] },
  { _id: "o5",  customerId: "cust003", status: "completed", total: 39,
    items: [ { product: "Cable", qty: 3, price: 8 }, { product: "Mouse", qty: 1, price: 15 } ] },
  { _id: "o6",  customerId: "cust003", status: "completed", total: 65,
    items: [ { product: "Keyboard", qty: 1, price: 25 }, { product: "Headphones", qty: 1, price: 40 } ] },
  { _id: "o7",  customerId: "cust004", status: "cancelled", total: 60,
    items: [ { product: "Webcam", qty: 2, price: 30 } ] },
  { _id: "o8",  customerId: "cust004", status: "completed", total: 60,
    items: [ { product: "Mouse", qty: 4, price: 15 } ] },
  { _id: "o9",  customerId: "cust005", status: "completed", total: 46,
    items: [ { product: "Webcam", qty: 1, price: 30 }, { product: "Cable", qty: 2, price: 8 } ] },
  { _id: "o10", customerId: "cust001", status: "pending",   total: 40,
    items: [ { product: "Headphones", qty: 1, price: 40 } ] }
])

// 5) Check: you should see 8, 5 and 10
db.pets.countDocuments()
db.customers.countDocuments()
db.orders.countDocuments()
```


## Section 2: Meet MongoDB

**What Does a Document Look Like?**

```javascript
{
  "_id": 101,
  "title": "Dune",
  "author": "Frank Herbert",
  "year": 1965,
  "tags": ["classic", "space"],
  "inStock": true
}
```


## Section 3: Getting Started

**Step 6 — Connect from the Command Line**

```text
$ mongosh "mongodb+srv://cluster0.xxxxx.mongodb.net/" \
    --apiVersion 1 --username student_user

Enter password: **************

Atlas atlas-xxxxx-shard-0 [primary] test>
```


**Step 7 — First Commands**

```javascript
show dbs
// admin, local, sample_mflix, sample_airbnb, ...

use sample_mflix
db.movies.findOne()
// prints one full movie document!
```


**Local Step 2 — Install on macOS or Linux**

```text
// macOS (Homebrew)
brew tap mongodb/brew
brew install mongodb-community
brew services start mongodb-community

// Ubuntu / Debian: first add MongoDB's package source (see the official install guide), then:
sudo apt-get install -y mongodb-org
sudo systemctl start mongod
sudo systemctl status mongod        // should say: active (running)
```


**Local Step 3 — Install the MongoDB Shell (mongosh)**

```text
// Windows: download the .msi from  mongodb.com/try/download/shell  and run it
// macOS:   brew install mongosh
// Ubuntu:  sudo apt-get install -y mongodb-mongosh

// Open a NEW terminal window, then check it worked:
mongosh --version                   // prints a version number = installed!
```


**Local Step 4 — Connect**

```text
// Just type mongosh -- no password and no long URL on a local install
$ mongosh
Connecting to: mongodb://127.0.0.1:27017/?directConnection=true

test>                               // this prompt means you are connected!
```


**Local Step 5 — First Commands**

```javascript
show dbs                // admin, config, local  (a local install has no sample data)

use practice_db
db.pets.insertOne({ name: "Rex", species: "dog", age: 3 })

show dbs                // practice_db now appears -- created the moment you inserted!
db.pets.find()
```


## Section 4: CRUD Superpowers

**Create & Read**

```javascript
db.books.insertOne({ title: "Dune", year: 1965, price: 12, inStock: true })

db.books.insertMany([
  { title: "1984", year: 1949, price: 10, inStock: false },
  { title: "Clean Code", year: 2008, price: 35, inStock: true }
])

db.books.find({ year: { $gt: 2000 } })
db.books.find({ inStock: true, price: { $lt: 20 } })
```


**Assignment — CRUD — Create & Read**

1. Using a new collection db.pets, insert these 3 pets in ONE command: Rex (dog, age 3, price 150), Milo (cat, age 1, price 90), Coco (parrot, age 2, price 200).
2. Write a query to find all pets older than 2 years.
3. Write a query to find all pets that cost less than $150.

**Solution**

```javascript
db.pets.insertMany([
  { name: "Rex", species: "dog", age: 3, price: 150 },
  { name: "Milo", species: "cat", age: 1, price: 90 },
  { name: "Coco", species: "parrot", age: 2, price: 200 }
])

db.pets.find({ age: { $gt: 2 } })       // Rex, Coco
db.pets.find({ price: { $lt: 150 } })   // Milo
```


**More Ways to Filter: $or and $in**

```javascript
// $or -- match ANY of these conditions
db.pets.find({ $or: [ { species: "dog" }, { species: "parrot" } ] })

// $in -- shorthand for matching one field against many values
db.pets.find({ species: { $in: ["dog", "parrot"] } })

// Both return the same result here -- $in is cleaner for one field
```


**Assignment — CRUD — $or and $in**

1. Add one more pet: Luna (cat, age 4, price 80, adopted: true). Add adopted: false to Rex, Milo, and Coco too.
2. Write a query using $in to find every dog OR cat.
3. Write a query using $or to find pets that are either adopted OR cost more than $150.

**Solution**

```javascript
db.pets.updateMany({}, { $set: { adopted: false } })   // quick fix for Rex/Milo/Coco
db.pets.insertOne({ name: "Luna", species: "cat", age: 4, price: 80, adopted: true })

db.pets.find({ species: { $in: ["dog", "cat"] } })   // Rex, Milo, Luna

db.pets.find({ $or: [
  { adopted: true },
  { price: { $gt: 150 } }
] })   // Luna, Coco
```


**Checking Fields & Pattern Matching**

```javascript
// $exists -- does this field exist on the document?
db.pets.find({ vaccinated: { $exists: true } })

// $regex -- text pattern matching (like a mini search)
db.pets.find({ name: { $regex: "^C", $options: "i" } })
// finds names starting with "C", case-insensitive
```


**Assignment — CRUD — $exists and $regex**

1. Write a query that finds pets that do NOT have a vaccinated field yet.
2. Write a query using $regex to find every pet whose name contains the letter "o" (any position).
3. Bonus: combine both conditions in one query using implicit AND.

**Solution**

```javascript
db.pets.find({ vaccinated: { $exists: false } })

db.pets.find({ name: { $regex: "o", $options: "i" } })   // Coco, Milo

db.pets.find({
  vaccinated: { $exists: false },
  name: { $regex: "o", $options: "i" }
})
```


**Update & Delete**

```javascript
db.books.updateOne(
  { title: "1984" },
  { $set: { price: 12 } }
)

db.books.updateMany(
  { inStock: true },
  { $set: { discount: 0.1 } }
)

db.books.deleteOne({ title: "1984" })
db.books.deleteMany({ inStock: false })
```


**Assignment — CRUD — Update & Delete**

1. Update Rex's price to $130.
2. Add vaccinated: true to every cat in ONE command.
3. Delete every pet that costs more than $180.

**Solution**

```javascript
db.pets.updateOne(
  { name: "Rex" }, { $set: { price: 130 } }
)

db.pets.updateMany(
  { species: "cat" }, { $set: { vaccinated: true } }
)

db.pets.deleteMany({ price: { $gt: 180 } })   // removes Coco
```


**More Update Tricks: $inc, $push, $unset**

```javascript
// $inc -- increase (or decrease) a number without reading it first
db.pets.updateOne({ name: "Milo" }, { $inc: { price: 5 } })

// $push -- add one value into an array field
db.pets.updateOne({ name: "Rex" }, { $push: { tags: "friendly" } })

// $unset -- remove a field entirely
db.pets.updateOne({ name: "Luna" }, { $unset: { price: "" } })
```


**Assignment — CRUD — $inc, $push, $unset**

1. Increase every pet's price by $10 using $inc in ONE updateMany command.
2. Add the tag "cuddly" to Milo’s tags array using $push.
3. Remove the adopted field from Coco entirely using $unset.

**Solution**

```javascript
db.pets.updateMany({}, { $inc: { price: 10 } })

db.pets.updateOne({ name: "Milo" }, { $push: { tags: "cuddly" } })

db.pets.updateOne({ name: "Coco" }, { $unset: { adopted: "" } })
```


**Shaping Results: Projections, Sort & Limit**

```javascript
// Projection -- choose which fields come back
db.pets.find({}, { name: 1, price: 1, _id: 0 })

// Sort -- order results (1 = ascending, -1 = descending)
db.pets.find().sort({ price: -1 })

// Limit -- cap how many documents come back
db.pets.find().sort({ price: -1 }).limit(2)
```


**Assignment — CRUD — Projection, Sort & Limit**

1. Write a query returning only name and species for every pet (no _id).
2. Write a query that lists pets sorted by age, youngest first.
3. Write a query that returns just the single oldest pet.

**Solution**

```javascript
db.pets.find({}, { name: 1, species: 1, _id: 0 })

db.pets.find().sort({ age: 1 })

db.pets.find().sort({ age: -1 }).limit(1)
```


## Section 5: Data Modeling

**Embedding vs. Referencing in Code**

```javascript
// EMBED: order items always belong to this one order
db.orders.insertOne({
  customerId: "cust001",
  items: [{ product: "Mouse", qty: 2 }, { product: "Cable", qty: 1 }],
  total: 38
})

// REFERENCE: customer is reused across many orders
db.customers.insertOne({ _id: "cust001", name: "Priya", city: "Kolkata" })
```


**Assignment — Data Modeling**

1. A School Club has a name and description, and many Students as members. A student can join multiple clubs.
2. Would you embed the member list inside the club, or reference students separately?
3. Sketch the document(s) you'd create.

**Solution**

```javascript
db.clubs.insertOne({ _id: "club01", name: "Robotics Club" })

db.students.insertOne({
  _id: "stu01", name: "Aman",
  clubIds: ["club01", "club03"]
})
```


**Assignment — Data Modeling**

1. A Blog Post has a title and body. Popular posts can get thousands of comments over time.
2. Would you embed comments inside the post, or reference them separately?
3. Sketch the document(s) you'd create.

**Solution**

```javascript
db.posts.insertOne({
  _id: "post01", title: "Why I Love MongoDB", body: "..."
})

db.comments.insertOne({
  postId: "post01", author: "Zoya",
  text: "Great post!", date: new Date()
})
```


**Assignment — Data Modeling**

1. A Recipe has a title and 5-10 ingredients that never change independently of the recipe.
2. Would you embed the ingredients inside the recipe, or reference them separately?
3. Sketch the document you'd create.

**Solution**

```javascript
db.recipes.insertOne({
  title: "Veggie Fried Rice",
  ingredients: [
    { item: "rice", amount: "2 cups" },
    { item: "carrot", amount: "1, diced" },
    { item: "soy sauce", amount: "2 tbsp" }
  ]
})
```


**Assignment — Data Modeling**

1. A Movie has a small, fixed cast list (3-5 actors) but also hundreds of user-submitted reviews that keep growing.
2. Would you treat cast and reviews the same way, or differently?
3. Sketch the document(s) you'd create for both.

**Solution**

```javascript
db.movies.insertOne({
  title: "Dune",
  cast: ["Actor A", "Actor B", "Actor C"]   // embedded: small & stable
})

db.reviews.insertOne({
  movieId: "dune01",                        // referenced: unbounded, grows daily
  user: "moviefan22", rating: 5, text: "Loved it!"
})
```


## Section 6: Aggregation

**Aggregation in Action**

```javascript
db.orders.aggregate([
  { $match: { status: "completed" } },
  { $group: {
      _id: "$customerId",
      totalSpent: { $sum: "$total" }
  }},
  { $sort: { totalSpent: -1 } }
])
```


**Assignment — Aggregation**

1. Using your pets collection, write a pipeline that finds the average price for each species.
2. Hint: group by species, use $avg on price.

**Solution**

```javascript
db.pets.aggregate([
  { $group: {
      _id: "$species",
      avgPrice: { $avg: "$price" }
  }}
])
```


**Counting with $sum**

```javascript
// $sum: 1 counts how many documents land in each group
db.pets.aggregate([
  { $match: { adopted: false } },
  { $group: {
      _id: "$species",
      count: { $sum: 1 }
  }}
])
```


**Assignment — Aggregation**

1. Write a pipeline that counts how many pets there are of each species (all pets, not just unadopted).
2. Modify it to count only pets younger than 3.

**Solution**

```javascript
db.pets.aggregate([
  { $group: { _id: "$species", count: { $sum: 1 } } }
])

db.pets.aggregate([
  { $match: { age: { $lt: 3 } } },
  { $group: { _id: "$species", count: { $sum: 1 } } }
])
```


**Top-N Results: $sort + $limit**

```javascript
// Find the single most expensive pet
db.pets.aggregate([
  { $sort: { price: -1 } },
  { $limit: 1 }
])

// Top 3 most expensive pets
db.pets.aggregate([
  { $sort: { price: -1 } },
  { $limit: 3 }
])
```


**Assignment — Aggregation**

1. Write a pipeline that finds the 2 youngest pets.
2. Write a pipeline that finds the single cheapest pet's name and price only (hint: add a $project stage).

**Solution**

```javascript
db.pets.aggregate([
  { $sort: { age: 1 } },
  { $limit: 2 }
])

db.pets.aggregate([
  { $sort: { price: 1 } },
  { $limit: 1 },
  { $project: { name: 1, price: 1, _id: 0 } }
])
```


**Joining Collections: $lookup**

```javascript
// Combine orders with the matching customer's info
db.orders.aggregate([
  { $lookup: {
      from: "customers",
      localField: "customerId",
      foreignField: "_id",
      as: "customerInfo"
  }},
  { $unwind: "$customerInfo" }
])
```


**Assignment — Aggregation**

1. Using your orders and customers collections from Data Modeling, write a pipeline that joins them with $lookup.
2. Add a $project stage that shows only the order total and the customer's name and city.

**Solution**

```javascript
db.orders.aggregate([
  { $lookup: {
      from: "customers", localField: "customerId",
      foreignField: "_id", as: "cust"
  }},
  { $unwind: "$cust" },
  { $project: {
      total: 1,
      name: "$cust.name",
      city: "$cust.city"
  }}
])
```


**Flattening Arrays: $unwind**

```javascript
// Turn each item in an order's array into its own document
db.orders.aggregate([
  { $unwind: "$items" },
  { $group: {
      _id: "$items.product",
      totalQty: { $sum: "$items.qty" }
  }}
])
// -- best-selling product across ALL orders
```


**Assignment — Aggregation**

1. Using your orders collection (with an embedded items array), write a pipeline that shows total quantity sold per product across all orders.
2. Bonus: add a $sort stage so the best-seller appears first.

**Solution**

```javascript
db.orders.aggregate([
  { $unwind: "$items" },
  { $group: {
      _id: "$items.product",
      totalQty: { $sum: "$items.qty" }
  }},
  { $sort: { totalQty: -1 } }
])
```


## Section 7: Indexing

**Creating an Index**

```javascript
db.pets.find({ species: "cat" }).explain("executionStats")
// COLLSCAN -- checks every document

db.pets.createIndex({ species: 1 })

db.pets.find({ species: "cat" }).explain("executionStats")
// IXSCAN -- jumps right to matches!
```


**Assignment — Indexing**

1. Run explain("executionStats") on a query filtering pets by age. What scan type do you see?
2. Create an index on age, then run it again. What changed?
3. Why might indexing EVERY field be a bad idea?

**Solution**

```javascript
Before: COLLSCAN — every document is checked
After db.pets.createIndex({age: 1}): IXSCAN — far fewer documents examined
Every index costs disk space, and every write has to update every index — too many indexes slows down inserts/updates/deletes
```


**Compound Indexes: Two Fields at Once**

```javascript
// An index on TWO fields together
db.pets.createIndex({ species: 1, price: -1 })

// Speeds up queries filtering by species,
// optionally also sorted by price
db.pets.find({ species: "dog" }).sort({ price: -1 })

// Field order in the index matters!
```


**Assignment — Indexing**

1. Create a compound index on species and age together.
2. Run explain("executionStats") on a query filtering by species AND sorting by age — confirm it uses IXSCAN.
3. Discuss: why might the order of fields in a compound index matter?

**Solution**

```javascript
db.pets.createIndex({ species: 1, age: 1 })

db.pets.find({ species: "cat" }).sort({ age: 1 }).explain("executionStats")
// IXSCAN
```


**Managing Indexes**

```javascript
// List every index on a collection
db.pets.getIndexes()

// Remove an index you no longer need
db.pets.dropIndex({ species: 1 })

// Every collection always has a default _id index —
// you never need to create that one yourself
```


**Assignment — Indexing**

1. List all the indexes currently on your pets collection.
2. Drop the compound index you created in the last exercise.
3. Confirm it's gone by listing indexes again.

**Solution**

```javascript
db.pets.getIndexes()

db.pets.dropIndex({ species: 1, age: 1 })

db.pets.getIndexes()   // compound index no longer listed
```


## Section 8: Keep Your Data Safe

**Local Mode: Read-Only User (Path B)**

```javascript
// Local installs start with no users and no login. Create two users first:
use admin
db.createUser({ user: "boss", pwd: passwordPrompt(), roles: [ "root" ] })
use practice_db
db.createUser({ user: "reader", pwd: passwordPrompt(),
               roles: [ { role: "read", db: "practice_db" } ] })

// Then turn authentication ON in the MongoDB config file and restart MongoDB:
//     security:
//       authorization: enabled
// Config file location:
//     Windows: C:\Program Files\MongoDB\Server\<version>\bin\mongod.cfg
//     macOS (Homebrew): mongod.conf in Homebrew's etc folder      Linux: /etc/mongod.conf
```


**Try It: Connect as the Read-Only User**

```javascript
// Atlas:  mongosh "mongodb+srv://cluster0.xxxxx.mongodb.net/" --apiVersion 1 --username reader
// Local:  mongosh "mongodb://localhost:27017/practice_db" --username reader \
//                --authenticationDatabase practice_db

use practice_db
db.pets.find().limit(2)                  // works -- reading is allowed
db.pets.insertOne({ name: "Sneaky" })    // MongoServerError: not authorized
db.pets.updateOne({ name: "Rex" }, { $set: { age: 99 } })   // also blocked
db.pets.deleteMany({})                   // blocked too -- your data is safe!
```


**Assignment — Keep Your Data Safe — Users**

1. Create the read-only user called reader (Atlas: Only read any database. Local: role read on practice_db).
2. Connect to the cluster with mongosh as reader.
3. Try find(), insertOne() and updateOne() on db.pets. Which ones work?
4. Explain in one sentence why a read-only user is safer for a school project website.

**Solution**

```javascript
// find() works; insertOne() and updateOne() fail with MongoServerError: not authorized

db.pets.find()                                     // OK
db.pets.insertOne({ name: "Sneaky" })             // ERROR: not authorized
db.pets.updateOne({ name: "Rex" }, { $set: { age: 99 } })   // ERROR: not authorized

// Why safer: a website that only shows data can never change or delete it,
// even if someone steals its password.
```


**Look Before You Delete**

```javascript
// 1) Test your filter with find() FIRST
db.pets.find({ species: "parrot" })

// 2) Count how many documents will be affected
db.pets.countDocuments({ species: "parrot" })

// 3) Only then delete
db.pets.deleteMany({ species: "parrot" })

// DANGER: an EMPTY filter matches EVERYTHING
// db.pets.deleteMany({})          <-- deletes every pet!

// Safety net: copy the collection before risky changes
db.pets.aggregate([ { $match: {} }, { $out: "pets_backup" } ])
```


**Assignment — Keep Your Data Safe — Safe Deleting**

1. Make a backup copy of pets called pets_backup.
2. Count the dogs older than 4 years, and look at them with find().
3. Delete ONLY the dogs older than 4 years.
4. Check: how do the counts of pets and pets_backup compare now?

**Solution**

```javascript
db.pets.aggregate([ { $match: {} }, { $out: "pets_backup" } ])

db.pets.countDocuments({ species: "dog", age: { $gt: 4 } })
db.pets.find({ species: "dog", age: { $gt: 4 } })
db.pets.deleteMany({ species: "dog", age: { $gt: 4 } })

db.pets.countDocuments()           // now smaller ...
db.pets_backup.countDocuments()    // ... than the backup, so nothing is lost for good
```


## Section 9: Level-Up Toolkit

**Power Up: Arrays with $addToSet and $pull**

```javascript
// Give Rex a list of tricks
db.pets.updateOne({ name: "Rex" }, { $set: { tricks: ["sit", "roll"] } })

// $push always adds -- even if the value is already there
db.pets.updateOne({ name: "Rex" }, { $push: { tricks: "sit" } })      // "sit" is now in twice

// $addToSet adds ONLY if the value is missing (no duplicates)
db.pets.updateOne({ name: "Rex" }, { $addToSet: { tricks: "paw" } })
db.pets.updateOne({ name: "Rex" }, { $addToSet: { tricks: "paw" } })  // nothing changes

// $pull removes EVERY matching value
db.pets.updateOne({ name: "Rex" }, { $pull: { tricks: "sit" } })      // both "sit"s vanish
```


**Assignment — Level-Up — Arrays**

1. Give Milo a tricks list containing "jump" and "spin" using $set.
2. Use $addToSet to add "spin" to Milo again. What happens?
3. Use $addToSet to add "hide" to Milo.
4. Use $pull to remove "jump" from Milo.
5. Show Milo's final document with find().

**Solution**

```javascript
db.pets.updateOne({ name: "Milo" }, { $set: { tricks: ["jump", "spin"] } })
db.pets.updateOne({ name: "Milo" }, { $addToSet: { tricks: "spin" } })   // no change
db.pets.updateOne({ name: "Milo" }, { $addToSet: { tricks: "hide" } })
db.pets.updateOne({ name: "Milo" }, { $pull: { tricks: "jump" } })
db.pets.find({ name: "Milo" })     // tricks: [ "spin", "hide" ]
```


**Searching Inside Arrays**

```javascript
db.films.insertMany([
  { title: "Space Pups", tags: ["fun", "space", "dogs"],
    reviews: [ { user: "Ana", stars: 5 }, { user: "Ben", stars: 2 } ] },
  { title: "Robo Chef", tags: ["fun", "robots"],
    reviews: [ { user: "Cy", stars: 4 }, { user: "Dee", stars: 4 } ] },
  { title: "Deep Sea", tags: ["ocean"], reviews: [ { user: "Eli", stars: 3 } ] }
])

db.films.find({ tags: "space" })                       // array contains "space"  -> Space Pups
db.films.find({ tags: { $all: ["fun", "robots"] } })   // has BOTH tags           -> Robo Chef
db.films.find({ tags: { $size: 1 } })                  // exactly 1 tag           -> Deep Sea
db.films.find({ reviews: { $elemMatch: { user: "Ana", stars: { $gte: 5 } } } })
// $elemMatch: ONE review must match ALL the conditions   -> Space Pups
```


**Assignment — Level-Up — Searching Arrays**

1. Find all films tagged "fun".
2. Find films tagged with BOTH "fun" and "dogs".
3. Find films that have exactly 2 reviews.
4. Find films with a review by "Cy" that gave 4 stars or more (hint: $elemMatch).

**Solution**

```javascript
db.films.find({ tags: "fun" })                        // Space Pups, Robo Chef
db.films.find({ tags: { $all: ["fun", "dogs"] } })    // Space Pups
db.films.find({ reviews: { $size: 2 } })              // Space Pups, Robo Chef
db.films.find({ reviews: { $elemMatch: { user: "Cy", stars: { $gte: 4 } } } })   // Robo Chef
```


**Working with Dates**

```javascript
// Dates are real Date objects -- not text!
db.events.insertMany([
  { name: "Robot Fair", day: new Date("2026-03-10"), seats: 40 },
  { name: "Code Camp",  day: new Date("2026-06-21"), seats: 25 },
  { name: "Game Night", day: new Date("2026-09-05"), seats: 60 }
])

db.events.find({ day: { $gte: new Date("2026-06-01") } })   // Code Camp, Game Night
db.events.find().sort({ day: -1 })                          // newest first
db.events.updateOne({ name: "Game Night" }, { $set: { updatedAt: new Date() } })   // = now
```


**Assignment — Level-Up — Dates**

1. Insert a new event: "Quiz Day" on 2026-04-15 with 30 seats.
2. Find events between 2026-03-01 and 2026-06-30 (hint: $gte together with $lt 2026-07-01).
3. Find only the earliest event (hint: sort ascending, then limit 1).
4. Add a createdAt field with the current time to "Quiz Day".

**Solution**

```javascript
db.events.insertOne({ name: "Quiz Day", day: new Date("2026-04-15"), seats: 30 })
db.events.find({ day: { $gte: new Date("2026-03-01"), $lt: new Date("2026-07-01") } })
//   Robot Fair, Code Camp, Quiz Day
db.events.find().sort({ day: 1 }).limit(1)       // Robot Fair
db.events.updateOne({ name: "Quiz Day" }, { $set: { createdAt: new Date() } })
```


**Rules for Your Data: Schema Validation**

```javascript
// The collection itself says 'no' to bad documents
db.createCollection("students", {
  validator: { $jsonSchema: {
    bsonType: "object",
    required: ["name", "grade"],
    properties: {
      name:  { bsonType: "string" },
      grade: { bsonType: "number", minimum: 1, maximum: 12 }
    }
  } }
})

db.students.insertOne({ name: "Mia", grade: 7 })      // OK
db.students.insertOne({ name: "Leo" })                // ERROR: Document failed validation (no grade)
db.students.insertOne({ name: "Zed", grade: 15 })     // ERROR: grade is above 12
```


**Assignment — Level-Up — Validation**

1. Create a collection called "gadgets" that REQUIRES a title (text) and a price (number, at least 0).
2. Insert a valid gadget: { title: "Robot Arm", price: 25 }.
3. Try to insert a gadget with price -5. What happens?
4. Try to insert a gadget with no title. What happens?

**Solution**

```javascript
db.createCollection("gadgets", {
  validator: { $jsonSchema: {
    bsonType: "object",
    required: ["title", "price"],
    properties: {
      title: { bsonType: "string" },
      price: { bsonType: "number", minimum: 0 }
    }
  } }
})
db.gadgets.insertOne({ title: "Robot Arm", price: 25 })   // OK
db.gadgets.insertOne({ title: "Broken", price: -5 })      // ERROR: Document failed validation
db.gadgets.insertOne({ price: 10 })                       // ERROR: title is required
```


**Search Like a Search Engine: Text Indexes**

```javascript
db.recipes.insertMany([
  { title: "Spicy Noodle Bowl",  steps: "boil noodles, add chili sauce" },
  { title: "Chocolate Pancakes", steps: "mix flour, eggs and chocolate" },
  { title: "Veggie Noodle Soup", steps: "simmer noodles with fresh veggies" }
])

// Step 1: tell MongoDB which fields to search
db.recipes.createIndex({ title: "text", steps: "text" })

// Step 2: search by words
db.recipes.find({ $text: { $search: "noodles" } })      // Spicy Noodle Bowl, Veggie Noodle Soup
db.recipes.find({ $text: { $search: "chocolate" } })    // Chocolate Pancakes
```


**Assignment — Level-Up — Text Search**

1. Create a text index on the title and steps fields of recipes (if you have not already).
2. Find recipes that mention "veggies".
3. Find recipes that mention "eggs".
4. Why did you have to create an index before searching?

**Solution**

```javascript
db.recipes.createIndex({ title: "text", steps: "text" })
db.recipes.find({ $text: { $search: "veggies" } })   // Veggie Noodle Soup
db.recipes.find({ $text: { $search: "eggs" } })      // Chocolate Pancakes

// $text only works when a text index exists -- the index is what makes the search fast.
```


**Bring Your Own Data: Importing a File**

```javascript
mongoimport --uri "<your connection string>" --db myproject \
            --collection items --file items.json --jsonArray
```


**Geo Step 1: Store Places and Add the Index**

```javascript
// coordinates are [longitude, latitude] -- longitude FIRST!
db.places.insertMany([
  { name: "Victoria Memorial", location: { type: "Point", coordinates: [88.3426, 22.5448] } },
  { name: "Howrah Bridge",     location: { type: "Point", coordinates: [88.3468, 22.5851] } },
  { name: "Science City",      location: { type: "Point", coordinates: [88.3965, 22.5400] } },
  { name: "Eco Park",          location: { type: "Point", coordinates: [88.4616, 22.6020] } },
  { name: "Indian Museum",     location: { type: "Point", coordinates: [88.3512, 22.5579] } }
])

// Without this index, $near will refuse to run
db.places.createIndex({ location: "2dsphere" })
```


**Geo Step 2: What Is Near Me?**

```javascript
// You are standing on Park Street: [88.3520, 22.5530]
// Find places within 5 km (5000 metres) -- nearest comes first
db.places.find({
  location: {
    $near: {
      $geometry: { type: "Point", coordinates: [88.3520, 22.5530] },
      $maxDistance: 5000
    }
  }
})

// Result order: Indian Museum, Victoria Memorial, Howrah Bridge, Science City
// Eco Park is more than 5 km away, so it is left out
```


**Assignment — Level-Up — Maps and Places**

1. Insert a new place "Eden Gardens" at [88.3433, 22.5645].
2. Standing at [88.3520, 22.5530], find all places within 2 km (2000 metres).
3. Standing at [88.3450, 22.5700], find ONLY the single closest place (hint: limit).
4. In a GeoJSON point, which number comes first: latitude or longitude?

**Solution**

```javascript
db.places.insertOne({ name: "Eden Gardens", location: { type: "Point", coordinates: [88.3433, 22.5645] } })

db.places.find({ location: { $near: {
  $geometry: { type: "Point", coordinates: [88.3520, 22.5530] },
  $maxDistance: 2000 } } })
// Indian Museum, Victoria Memorial, Eden Gardens

db.places.find({ location: { $near: {
  $geometry: { type: "Point", coordinates: [88.3450, 22.5700] } } } }).limit(1)
// Eden Gardens

// 4) Longitude comes first: [longitude, latitude]
```
