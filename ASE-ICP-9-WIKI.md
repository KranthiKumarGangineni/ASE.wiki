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

`    assert.equal(null, err);`

`    console.log("Successfully Connected to Server");`

`    db.close();`

`})`


Required Modules are Imported and mongoUrl is given which we can get from our mlabs account. Using MongoClient we can be able to connect to the server.


***
**4) Inserting Data to MongoDB using NodeJS**
***

Created a JS file to Insert Data: https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-9/Source/Kranthi/MongoInsertData.js 

**Below JSON is used to Insert the Data using 'insertMany',**

[{
        "userId" : 16261473,
        "firstName" : "Kranthi Kumar",
        "lastName": "Gangineni",
        "mobileNumber" : "224-279-1234",
        "city" : "Kansas"
    },
        {
            "userId" : 16261474,
            "firstName" : "Kranthi",
            "lastName": "Gangineni",
            "mobileNumber" : "224-279-1235",
            "city" : "Chicago"
        },{
            "userId" : 16261475,
            "firstName" : "Kumar",
            "lastName": "Gangineni",
            "mobileNumber" : "224-279-1234",
            "city" : "Texas"
        },
        {
            "userId" : 16261476,
            "firstName" : "Chaitanya",
            "lastName": "Gangineni",
            "mobileNumber" : "224-279-1237",
            "city" : "Dallas"
        },
        {
            "userId" : 16261477,
            "firstName" : "Chaitanya Kumar",
            "lastName": "Gangineni",
            "mobileNumber" : "224-279-1234",
            "city" : "Michigan"
        }]


**Code Snippet:**


![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-9/Documentation/InsertDocument.PNG)


- First, we will be creating a Connection First and once connection is Successful, we will be calling the Insert Function to Insert the JSON data to Mongo DB.

- Once Insert is Successful, In Command Prompt we can be able to see a Console Message like below:

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-9/Documentation/NpmInsertDataSuccessful.PNG)


- Inserted Records in Mlab

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-9/Documentation/InsertedRecordsMongo.PNG)


***
**5) Retrieving Data based on mobileNumber**
***


_Connecting the Client and calling Retrieve Function:_

`mongoClient.connect(url, function(err, client) {`
    `assert.equal(null, err);`
    `// Sending Database Name to the Get Functions.`
    `var database = client.db('kranthi_db')`
    `mongoRetrieveByPhoneNumber(database, function() {`
        `client.close();`
    `});`
`});`


_When the Function is called, we will have a Filter on mobileNumber with a hardcoded value:_

`// Retrieving User Details by PhoneNumber`
`var mongoRetrieveByPhoneNumber = function (db,callback) {`
    `var dataRetrieved = db.collection('kranthi_registration_users').find({"mobileNumber":"224-279-1234"});`
    `// Iterating the Retrieved Data`
    `var detail=0;`
    `dataRetrieved.each(function(err,document) {`
        `assert.equal(err,null);`
        `if(document != null)`
        `{`
            `detail = detail+1;`
            `console.log("\nUser Detail "+detail+" for the Searched Mobile Number\n");`
            `console.log("User Id : " + document.userId);`
            `console.log("User First Name : " + document.firstName);`
            `console.log("User Last Name : " + document.lastName);`
            `console.log("User City : " + document.city);`
        `}else{`
            `// If no Documents are present callback()`
            `callback();`
        `}`
    `});`
`}`


_As seen in above code, we will be having a Filter on 'mobileNumber' and the fetched records are looped and printed using console.log like below:_


![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-9/Documentation/MongoRetrievedData.PNG)


Wiki Link: https://github.com/KranthiKumarGangineni/ASE/wiki/ASE-ICP-9-WIKI

Technical Partner Link: https://github.com/Yuvesh95/CS5551-ASE-Part1/wiki/ICP-9