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


***

_**03/07/2019**_

**_Login Activity_**

https://github.com/Learn2Crack/android-login-registration-authentication-server

https://github.com/Learn2Crack/android-login-registration-authentication-client

We will create a method called checkDataEntered() to validate the email and password fields.

 First, we will comprove that the EditText is empty:

        boolean isEmpty(EditText text) {
        CharSequence str = text.getText().toString();
        return TextUtils.isEmpty(str);
    }



***


**_04/07/2019_**

Looking to implement the LoginActivity, I realize that I’m not doing it right, because, I have to do it all in backend.So, I will investigate about Docker.I will put the mongodb database on dockerhub and than create the Node API that contains the IP of the mongoDB database.In the Android Application I will use the POST and GET method.

Docker is a tool designed to make it easier to create, deploy, and run applications by using containers. Containers allow a developer to package up an application with all of the parts it needs, such as libraries and other dependencies, and ship it all out as one package. By doing so, thanks to the container, the developer can rest assured that the application will run on any other Linux machine regardless of any customized settings that machine might have that could differ from the machine used for writing and testing the code.

In a way, Docker is a bit like a virtual machine. But unlike a virtual machine, rather than creating a whole virtual operating system, Docker allows applications to use the same Linux kernel as the system that they're running on and only requires applications be shipped with things not already running on the host computer. This gives a significant performance boost and reduces the size of the application.

And importantly, Docker is open source. This means that anyone can contribute to Docker and extend it to meet their own needs if they need additional features that aren't available out of the box.

**First step: Install Docker**

* First off, let's make sure that we are using a clean system. Run the apt updater.

apt-get update

* Install packages to allow apt to use a repository over HTTPS

    apt-get install apt-transport-https ca-certificates curl software-properties-common


* Add Docker’s official GPG key

    curl -fsSL https://download.docker.com/linux/ubuntu/gpg | apt-key add -

* Use the following command to set up the stable repository.

    add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"

* Install Docker CE
    apt-get update
    apt-get install docker-ce

* If you decide not to run Docker as the root user, you will need to create a non-root user.

    adduser user
    usermod -aG docker user


* Restart the Docker service.
   systemctl restart docker

* Run the Docker hello-world container to test if the installation completed successfully.

    docker run hello-world

* Lastly, enable Docker to run when your system boots.

    systemctl enable docker



Docker Hub - Docker Hub is the world's easiest way to create, manage, and deliver your teams' container applications.

https://www.youtube.com/watch?v=Cv292D_8NN0


https://docs.docker.com/samples/library/mongo/

https://hub.docker.com/r/ageapps/docker-node-mongo

https://medium.com/statuscode/dockerising-a-node-js-and-mongodb-app-d22047e2806f


https://stormpath.com/blog/tutorial-build-rest-api-mobile-apps-using-node-js

https://developer.okta.com/signup/

https://linuxconfig.org/install-atom-on-ubuntu-18-04-bionic-beaver-linux



***

**_05/07/2019_**

Today I create a Test CRUD API, I connect a mongoDB database to it with the mongoose library and now I will connect a simple android application to make simple operations so I can test it before include this on my project.

To create the API I used Node JS, for the mongoDB databases, Robo3T and to test all I use Postman.

https://www.youtube.com/watch?v=4Xq2FUJvE-c

I used this tutotial: https://www.callicoder.com/node-js-express-mongodb-restful-crud-api-tutorial/

We can find it on the next repository:

https://github.com/ClaudiaMihaelaDiosan/GSoc2019---TestNodeAPI---MongoDB--AndroidApp


***

**08/07/2019**

Today I will dedicate to implement the API.

## ENTITIES MODEL


![Untitled Diagram](https://user-images.githubusercontent.com/36296848/60819724-60a86a00-a1a0-11e9-967b-8cf959b1f275.png)


## RESOURCES

/volunteer     
* Register/ Edit profile
* Create helpless profile
* Edit helpless profile
* Delete helpless profile
* Send notification to donor ( email)

/volunteer/notification

/helpless

/donor
* Register / Edit profile
* Delete profile
* List helpless profiles
* View one helpless profile

/admin
* Change server IP

 ## CREATE RESTFUL CRUD (Create, Retrieve, Update, Delete) API with Node.js AND MongoDB

**_Github repository:_**

https://github.com/ClaudiaMihaelaDiosan/node-API-PythonLibraryForRealTimeDataVisualizationGSoC2019/

1. $mkdir node-API-PythonLibraryForRealTimeDataVisualizationGSoC2019
2. $cd node-API-PythonLibraryForRealTimeDataVisualizationGSoC2019
3. npm init - created package.js file 
4. npm install --save express mongoose body-parser nodemon
   * Express is a web framework that we’ll be using for building the REST APIs
   * Body-parser is a module that parses the request (of various content types) and creates a req.body object that we can access in our routes
   * Mongoose is a MongoDB object modeling tool designed to work in an asynchronous environment.
   * Nodemon nodemon will watch the files in the directory in which nodemon was started, and if any files change, nodemon will automatically restart your node application.
5. Create file server.js 

First, We import express and body-parser modules. Express, as you know, is a web framework that we’ll be using for building the REST APIs, and body-parser is a module that parses the request (of various content types) and creates a req.body object that we can access in our routes.
Then, We create an express app, and add two body-parser middlewares using express’s app.use() method. A middleware is a function that has access to the request and response objects. It can execute any code, transform the request object, or return a response.
Then, We define a simple GET route which returns a welcome message to the clients.
Finally, We listen on port 3000 for incoming connections.
Then, we will configuring and connecting to the database by creating a new file database.config.js inside config folder with the following contents:

module.exports = {
    url: 'mongodb://localhost:27017/easy-notes'
}

We’ll now import the above database configuration in server.js and connect to the database using mongoose.

Next, We will define the Donor model by creating a new folder called app inside the root folder of the application, then create another folder called models inside the app folder.Next we have to add the routes for the Notes APIs.

We’ll define the controller file that will contain methods for handling all the CRUD operations. Before defining the controller first we will include the routes in server.js:

// Require Notes routes
require('./app/routes/donor.routes.js')(app);


***

_**09/07/2019**_

Today I dedicated to implement the API. I created the model and controller for the Donor and the functions to can:
* Create and save a donor
* Retrieve a donor by donorId
* Retrieve all donors 
* Delete a donor by donorId

_Tutorials used:_

https://vegibit.com/node-js-mongodb-user-registration/
https://www.youtube.com/watch?v=_EP2qCmLzSE&t=712s

https://www.callicoder.com/node-js-express-mongodb-restful-crud-api-tutorial/
https://stormpath.com/blog/tutorial-build-rest-api-mobile-apps-using-node-js

https://www.npmjs.com/package/stormpath


***

_**10/07/2019**_

Today I created a function to comproved that a donor already exists with an email if you try to created for second time, using the findOne function from mongoose.

Next, I added  a function to can edit and update the username of a donor.
Now, we start with the Volunteer model implementation and we implement the same operations as implemented before for the Donor.
* Create new volunteer.
* Get a volunteer by volunteerId.
* Get all volunteers.
* Delete a volunteer by volunteerId.
* Update a volunteer - edit fields: username and Age


***

_**11/07/2019**_

Today I implemented the Helpless model, including the location with an array format like:
[longitude, latitude] and comproved in the helpless model if there are a profile with the same FirstName, LastName, Birthyear, Birthmonth and Birthyear, than the user can not be created because we consider that already exists.

Created functions: 
* Find a helpless by helplessId
* Function to Retrieve and return all helpless from the database


***
_**12/07/2019**_

Today I changed the Donor model and added two new fields:
* donationType:Food, Clothes,Work, Lodging,Hygiene products 
* helpType: Personally, Through a volunteer

Then, I was investigating about Vue, because I will develop a web Interface to interact with the the backend and see data on the Liquid Galaxy screens without using the Android application. We can see data as number of donors, number of volunteers, number of helpless and location, together with a bubble with helpless information.


***

_**15/07/2019**_

Today I’m implementing the Web Interface for the project, so we can connect the API data with the Liquid Galaxy System.

First, I created the main page with the navigation bar with some pages links like: Home, Citites, Homeless, Statistics and About.

Git repository: https://github.com/ClaudiaMihaelaDiosan/hapis-web-interface-GSoc2019


***


_**16/07/2019**_

Today I was investigating about how to create a multi pages web application using Vue Js.I created the navigation bar, but I used <a href…> and I think that I should use <router-link..> .


_**17/07/2019**_


Today I continued with the investigation about Vue Js,and I made the structure of the application. We will have 5 pages:
* _**Home:**_ this page will include just the name of the app, a short description and the main logos.

* _**Cities:**_ this page will include 3 cities: New York, Lleida and Barcelona. Each of three options will show on the screen the names of the homeless people from that town and on the Liquid Galaxy Screens it will show the location of each of them, together with a bubble with information.

* _**Homeless:**_ this page will include the total numbers of homeless and we can filter them by City, need or Birthyear. We can see them on the Liquid Galaxy Screens too.

* _**Donors:**_ this page will contain all donors from the database and we can filter them by username, city, type of donation or type of help.

* _**Volunteers:**_ this page will contain all volunteers from the database and we can filter them by username, birthyear or city. 

* _**Statistics:**_ this page will include some statistics of the application like total number of homeless, donors and volunteers. How many donors helped personally and how many through a volunteer and what type of help they offered.
































