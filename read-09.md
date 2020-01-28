# NoSQL Database

## Sub Documents in Mongoose
Mongoose is a schema driven ORM, which gives us the opportunity to provide structure to our Mongo documents. By default, Mongo (all NoSQL Databases, really) are not structured by default. Mongoose takes some of that pain away from us as developers and allows us to provide some level of rules and validation around our data models.

With the addition of “Sub Documents”, Mongoose gives you the ability to take that a step further and use a schema to describe a deeper part of a data model. This can be useful when a document contains potentially a list of other documents. For example, an online store likely has a collection of products. They probably also have a list of customers, each of which has placed orders which contain one or more products. When modeling the users collection, it would be nice to add orders as an array, and within the orders, and array of items … if you’ve previously modeled an item, you can re-use that schema within the orders section of a customer to keep the shape of that data the same.

## Joining Data/Documents in Mongo
There are definitely other scenarios where you’ll want data to be joined in real time. Take for example, a sports team, where you have a list of teams and a list of players. Generally speaking, players only play on one team at a time. So when modeling a team with a list of players, it would be advantageous to somehow link those two collections together.

Note that noSQL Databases don’t really join, and doing so generally is considered an anti-pattern. Ensure that you’re modeling things in the most logical way for this data store.

* populate() is a method we can use in Mongoose to connect 2 collections
* Method 1: physically joining using a reference to another collection
* Method 2: Virtual Population
* Create a virtual field in a document pointed to a field in another one.
* In pre('find') you do a collection “on the fly” which can be more efficient than storing the relation.
* Pre and Post hooks (middleware)
* Mongoose allows you to inject logic at various points in the lifecycle of a data record.
* User can perform validation, normalization