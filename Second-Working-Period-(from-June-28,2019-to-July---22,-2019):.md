**25/06-19** 

Today I am investigate what type of database can I include in the Android App. For now I think on the possibility of including it with Json.

https://www.androidtutorialpoint.com/networking/json-parsing-tutorial-android/

https://github.com/typicode/json-server

Try json with android:

Install json server: npm install -g json-server
Create a db.json file with some data : gedit db.json  

{
  "posts": [
    { "id": 1, "title": "json-server", "author": "typicode" }
  ],
  "comments": [
    { "id": 1, "body": "some comment", "postId": 1 }
  ],
  "profile": { "name": "typicode" }
}


Start JSON Server: json-server --watch db.json

go to:  go to http://localhost:3000/posts/1


***


**26/06 - 27/06**


**I decided to use MongoDB**

MongoDB is an open-source, document-oriented database. It is classified as NoSQL database, which supports dynamic schemas. Here data is stored in JSON format. MongoDB is made up of collections and documents.
Collection: Group of MongoDB documents. It consists of one or more documents that can have a similar set of properties.
Document: is a set key-value pairs. As mentioned earlier, these documents have a dynamic schema

I will connect my Android App to MongoDB on a remote server.

MongoDB is an open-source, general purpose database.Instead of storing data in rows and columns as a relational database does, MongoDB uses a document data model, and stores a binary form of JSON documents called BSON. Documents contain one or more fields, and each field contains a value of a specific data type, including arrays and binary data. Documents are stored in collections, and collections are stored in databases. It may be helpful to think of documents as roughly equivalent to rows in a relational database; fields as equivalent to columns; and collections as tables. There are no fixed schemas in MongoDB, so documents can vary in structure and can be adapted dynamically.MongoDB provides full index support, including secondary, compound, and geospatial indexes. MongoDB also features a rich query language, atomic update modifiers, text search, the Aggregation Framework for analytics similar to SQL GROUP BY operations, and MapReduce for complex in-place data analysis.Built-in replication with automated failover provides high availability. Auto-sharding enables horizontal scaling for large deployments. MongoDB also provides native, idiomatic drivers for all popular programming languages and frameworks to make development natural.

MongoDB enables you to meet the demands of modern apps with a technology foundation that enables you with:

1.  The document data model – presenting you the best way to work with data.
2.  A distributed systems design – allowing you to intelligently put data where you want it.
3.  A unified experience that gives you the freedom to run anywhere – future-proofing your work and eliminating vendor lock-in. 

https://www.mongodb.com/download-center

Installed mongodb on server: https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/


***


**28/06/19**

## Java driver for MongoDB 

### Introduction

The official MongoDB Java Driver providing both synchronous and asynchronous interaction with MongoDB.
### Features

* BSON Library

A standalone BSON library, with a new Codec infrastructure that you can use to build high-performance encoders and decoders without requiring an intermediate Map instance.

* MongoDB Driver

An updated Java driver that includes the legacy API as well as a new generic MongoCollection interface that complies with a new cross-driver CRUD specification.

* MongoDB Async Driver

A callback-based asynchronous driver. Note that this driver is now deprecated in favor of the Reactive Streams Java Driver

* MongoDB Reactive Streams Java Driver

The official MongoDB Reactive Streams Java Driver, providing asynchronous stream processing with non-blocking back pressure for MongoDB.

Fully implements the Reactive Streams API for providing interop with other reactive streams within the JVM ecosystem.


***


_**01/07/19**_

After investigating Java driver I realize that it only can connect on a database located on localhost, so I have to discard it.

Next option:  build a little API, which accesses the database and delivers the results to the app.

https://carlosazaustre.es/como-crear-una-api-rest-usando-node-js/


First, I will make some tests with MongoDB database, taking into account that I never used it before.So, I will create a MongoDB database, import a file and a collection, so I can realize some CRUD operations.CRUD stands for create, read, update and delete.This termes are the foundation for all interactions with the database.


First: mongoimport --db test --collection restaurants --drop --file  primer-dataset.json


Json file containing all tests:

https://github.com/ClaudiaMihaelaDiosan/GSoc-2019--Python-library-for-real-time-data-visualization/blob/master/crud-operations-mongodbTest.js

