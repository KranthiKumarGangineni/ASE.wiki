Professor : Yug Yung Lee

Team Id : 2-1

Name: Kranthi Kumar Gangineni

Mail Id: kgh68@mail.umkc.edu

Class Id : 6

In this ICP, we will be developing a Node JS application which will interact with Mongo DB to ->

a) Insert Data

b) Fetch Data.

***
**1) Configurations**
***

Installed all the required moudules for Mongo DB interaction using below commands,

`npm install mongodb`

`npm install assert`

`npm install body-parser --save`

`npm install cors`

`npm install express --save`


![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-9/Documentation/NpmMongoInstallations.PNG)


_Once above commands are ran in command prompt, 'node_modules' folder will be created along with 'package-lock.json'_


***
**2) Mlab Setup**
***

_SignUp is done with Mlabs and a new Database is created like below:_


![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-9/Documentation/MLabCreatingDB.PNG)


_New Database:_


![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-9/Documentation/MlabNewDB.PNG)


_Created a New Collection:_


![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-9/Documentation/MlabNewCollection.PNG)


_Added a New User for the collection:_


![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-9/Documentation/MlabNewUser.PNG)


***
**3) Mlab Connection Setup (Node JS)**
***

`// Importing MongoClient`
`var mongoClient = require('mongodb').MongoClient;`

`// Importing Assert`
`var assert = require('assert');`

`// Mongo DB Url`
`var url = 'mongodb://kranthi:krithika@ds131139.mlab.com:31139/kranthi_db';`

`//`
`mongoClient.connect(url, function (err,db) {`

    `assert.equal(null, err);`

    `console.log("Successfully Connected to Server");`

    `db.close();`

`})`


Required Modules are Imported and mongoUrl is given which we can get from our mlabs account. Using MongoClient we can be able to connect to the server.

