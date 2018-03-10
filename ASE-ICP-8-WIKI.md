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


_**TASK2: Using Numbers API**_

##                                           Numbers API
***

Numbers API is called using Node JS which will have two input parameters 'month' and 'date' and will show the importance of the date.

Code:

`<body>`
  `<div  ng-controller="NamesCtrl" class="container" ng-app="numbersApp">`
    `<h1 align="absolute" style="text-align: center; color: #1ab188">Search to know the importance of the date and month you passed!</h1>`
	`<div class="form-group">`
    `<label>Enter the month</label>`
    `<input type="text" id="month" placeholder="Enter the month"/>`
  `</div>`
  `<div class="form-group">`
    `<label>Enter the date&nbsp;&nbsp;&nbsp;&nbsp;</label>`
    `<input type="text" id="date" placeholder="Enter the date"/>`
  `</div>`
     `<button class="btn-primary" ng-click="getNumbersInfo()" style="margin-left: 8.0em;">Get Importance of numbers</button>`
	`<br/><br/>`
	`<p class="error" id="fielderror" ng-bind-html="fielderrorhtml" style="color:red;margin-left: 8.0em"></p>`
	`<p id="output" style="display:none;margin-left: 8.0em"><strong>{{output}}</strong></p>`
`</div>`
`</body>`


- Two input Textboxes which will accept month as one input parameter and date as another input parameter.
- A button, on click of this validations and fetching numbers api response will happen.
- A hidden error paragraph tag, this will be set in JS if any of validations failed/error occured.
- A hidden output response, which will be displayed in UI on successful output response.


**Main UI.**

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-8/Documentation/NumbersApiUI.PNG)


**JS code:**


![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-8/Documentation/NumbersJsCode.PNG)

- Basic field validations for empty check are done and error will be thrown if any failed.
- Checking if both the fields are of Integers using Regular Expression and throwing error if any error.
- If response is empty, throwing error for that as well.
- If everything is fine, output paragraph tag is shown along with the output value.

**Fields empty:**

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-8/Documentation/NumbersApiFieldsEmpty.PNG)


**Fields are not Integers:**

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-8/Documentation/NumbersApiInvalidNumbers.PNG)


**Valid Output**

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-8/Documentation/NumbersApiOutput.PNG)


References: https://developer.edamam.com/edamam-docs-recipe-api

https://www.w3schools.com/bootstrap/bootstrap_images.asp


Wiki Link:https://github.com/KranthiKumarGangineni/ASE/wiki/ASE-ICP-8-WIKI

Source Code Link: https://github.com/KranthiKumarGangineni/ASE/tree/master/ASE-8/Source

Team member2 Wiki link: https://github.com/Yuvesh95/ICP-8/wiki/Home