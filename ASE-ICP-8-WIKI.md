Professor : Yug Yung Lee

Team Id : 2-1

Name: Kranthi Kumar Gangineni

Mail Id: kgh68@mail.umkc.edu

Class Id : 6

**Team-2 project: Smart Shopping**

_**TASK1: Using WebService related to Project**_

##                                           Edamam Recipe API
***

**1) Generated API keys in edamam [https://developer.edamam.com/admin/applications]**

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-8/Documentation/RecipeSearchAPIKeys.PNG)


_Followed Documentation using below link -->_

https://developer.edamam.com/edamam-docs-recipe-api


**2) Sample JSON response we gonna get from the URL**


![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-8/Documentation/RecipeSearchSampleJsonResponse.PNG)


**3) Now, Built a UI to accept a input parameter from which the API gonna output the recipe details of the input text**


![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-8/Documentation/RecipeSearchMainUI.PNG)


**4) Into code for Building UI as shown above**


`<body style="background-color: antiquewhite">`
`<div ng-app="recipeApp" ng-controller="recipeCtrl" class="container">`
    `<div align="center" >`
    `<h2 style="text-shadow: 1px 1px 2px black, 0 0 25px blue, 0 0 5px darkblue;color: white">Recipe Details</h2>`
    `<br/>`
    `<label style="text-shadow: 2px 2px 3px blueviolet;">Enter text to get Recipe Details : </label>`
    `<input type="text" ng-model="recipe" />`
    `<button class="btn-success" ng-click="getRecipeDetails()"> Show Recipe Details </button>`
    `</div>`


- Using background color as 'antiquewhite'
- A heading with text-shadow
- A text box to which we need to enter the input text to get recipe details.
- A button which will be used to invoke API call on click of it.
- Using Angular Js, Bootstrap to build this UI