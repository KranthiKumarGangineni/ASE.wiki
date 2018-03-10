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

**5) OnClick of the button, first a validation will happen to check if field is empty or not**

`var recipeInput = $scope.recipe;`
            `// Hiding Error, Output first`
            `$("#fielderror").hide();`
            `$("#recipes").hide();`
            `// Validations`
            `if (!recipeInput) {`
                `// Throw error to say they should not be empty`
                `$scope.fielderrorhtml = "Input text cannot be empty";`
                `$("#fielderror").show();`
                `return false;`
            `}`


- Checking if the Input text is empty/null/undefined. If it is one of them we will be throwing error.
- Using ng-sanitize to bind the html.

If validation fails,
***

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-8/Documentation/RecipeSearchEmptyField.PNG)


**6) A API call will happen if text field is not empty to fetch the Recipe Details**


`            var recipesoutput = $http.get("https://api.edamam.com/search?q=" + recipeInput + "&app_id=0da1fc3a" +`
                `"&app_key=1e189e176e3f058fab55715279137a81&from=0&to=10&ingr=3");`
            `recipesoutput.success(function (data) {`
                `if (data == null || data.hits == null || data.hits.length == 0) {`
                    `// Throw error to say no records found`
                    `$scope.fielderrorhtml = "No recipe details found for the input text : " + recipeInput;`
                    `$("#fielderror").show();`
                    `return false;`
                `}`
                `$scope.recipeDetails = data.hits;`
                `$("#recipes").show();`


- If data is Null/Json data 'hits' key value is null or it's length is Null error will be thrown.
- If data is present, we will be saving the data.hits into a scope variable 'recipeDetails' which will be used in html.
- Showing the Details using Jquery .show() method.


**If the details are empty, a error message will be shown like below**


![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-8/Documentation/RecipeSearchEmptyRecipeDetails.PNG)


**If details are present, In UI details will be displayed like below**


![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-8/Documentation/RecipeSearchOutput.PNG)


**UI is constructed using Bootstrap and some inline css**
***


`    <div id="recipeDetails" ng-repeat="recipeDet in recipeDetails">`
            `<div class="col-md-4" style="overflow: hidden;height: 100%">`
                `<div class="thumbnail">`
                    `<a href="{{recipeDet.recipe.image}}" target="_blank">`
                        `<img src="{{recipeDet.recipe.image}}" alt="Image" style="width: 100%">`
                    `</a>`
                        `<div class="caption center-block">`
                            `<p style="color: blueviolet"><strong>{{recipeDet.recipe.label}}</strong></p>`
                        `</div>`
                    `<label>Source of the Recipe : </label>`
                    `<a target="_blank" href="{{recipeDet.recipe.url}}">{{recipeDet.recipe.source}}</a>`
                    `<br/>`
                    `<label>Ingredients :</label>`
                    `<ul ng-repeat="ingredient in recipeDet.recipe.ingredientLines">`
                        `<li>{{ingredient}}</li>`
                    `</ul>`
                `</div>`
            `</div>`
        `</div>`


- Using ng-repeat we will be iterating the recipe details.
- Fetching the JSON data and displaying Recipe Image as Thumbnail with the respective image,and name of the Recipe and Source of the Recipe and also 3 ingredients of that Recipe.


**7) Now, building a server.js which will call the html we just now created.**
***

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-8/Documentation/NodeJsCode.PNG)


- We will be importing all the required things using 'require()'.
- We will be creating a server which will listen to port '8080'
- As a response, first we will be reading from the URL to get the pathname, which we will be passing our html file name we created.
- Then, we will be reading the File and display the data in UI.

Running the command, `node kranthi.js` and firing the URL: localhost:8080/recipesearch.html will display the Recipe Search UI content shown above.


