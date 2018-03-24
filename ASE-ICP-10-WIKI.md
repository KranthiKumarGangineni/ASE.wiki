Professor : Yug Yung Lee

Team Id : 2-1

Name: Kranthi Kumar Gangineni

Mail Id: kgh68@mail.umkc.edu

Class Id : 6

Team-2 project: Smart Shopping

TASK: Using Heroku deploying App related to project


**For this ICP, downloaded Heroku and ran the below set of commands**

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-10/Documentation/HerokuCommands.PNG)


**Once above commands are ran, now it's time to make changes to deploy app to Heroku**

_First, Installing 'express':_


`npm install express --save`


_Second,Creating a ProcFile which will call the JS file like below_

`web: node kranthi.js`


_Third,creating a package.json which will have a 'start'key like below_

`"scripts": {
    "start": "node kranthi.js"
  }`


**Deploying the Application we created for Our Project to Heroku now**


_First, Logging In_


![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-10/Documentation/HerokuLoginCommand.PNG)


_Second, using below commands in order to create a Repo for the application_


`git init`

`git add .`

`git commit -am "ICP10"`

`heroku create`

_By using Heroku create it will create a Git URL where we can use it and push it to upstream_

_NOTE: For Heroku Free version can have only 5 app's to push, If we want more we need to delete existing ones_


_Third, Pushing to Upstream_


![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-10/Documentation/SuccesfulHerokuDeployed.PNG)


**Once Build is Successful, Heroku Web User Profile's Personal App will be like below**

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-10/Documentation/DeployedInHeroku.PNG)


**Once we open the App,& On 'Open in app' click in Heroku below UI will be displayed**

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-10/Documentation/OnOpenInAppClickHeroku.PNG)


**Empty Text & On click of 'Show Recipe Details' button**


![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-10/Documentation/HerokuTextEmpty.PNG)


**On click of 'Show Recipe Details' button and no recipe records found**


![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-10/Documentation/HerokuNoRecipeError.PNG)


**If a valid Input is given**


![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-10/Documentation/HerokuProjectAPI.PNG)


**We can be able to run in local also using the below command**


`heroku local web`

& using the URL --> "localhost:5000"
we can get the same outputs as shown above.

References: https://developer.edamam.com/edamam-docs-recipe-api

Wiki Link: https://github.com/KranthiKumarGangineni/ASE/wiki/ASE-ICP-10-WIKI

Source Code Link: https://github.com/KranthiKumarGangineni/ASE/tree/master/ASE-10/Source

Team member2 Wiki link: https://github.com/Yuvesh95/CS5551-ASE-Part1/wiki/ICP-10
