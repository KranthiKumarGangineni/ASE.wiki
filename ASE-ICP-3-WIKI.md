Professor : Yug Yung Lee

Team Id : 2-1
Name: Kranthi Kumar Gangineni
Mail Id: kgh68@mail.umkc.edu
Class Id : 6

**1) Edamam signup is done and keys are generated.**

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-3/Documentation/Edamam_New_Api_Key.PNG)


**2) Watson signup is done and credentials are created for Text to Speech API.**

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-3/Documentation/Watson_Credentials.PNG)

**3) Source code is in below link, which is a mashup application using both edamam api to get Nutrition detail and use the text from this API to pass into Watson API which will give output as a speech.**


https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-3/Source/edamam.html


Respective comments are given in the source code for a better understanding.


**## 4) UI (User Interface) will look like below.**


![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-3/Documentation/Nutrition_UI.PNG)

_**5) Validations are done like below,**_

**_a) If Ingredient textbox is empty, a error will be thrown._**

**Code Snippet:**

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-3/Documentation/ingredientempty.PNG)

**Error:**

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-3/Documentation/ingredientemptyerror.PNG)

**_b) If no nutrition details are present, a error will be thrown._**

**Code Snippet:** 

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-3/Documentation/nutritionEmptyError.PNG)

**Error:**

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-3/Documentation/NutritionDetailsEmpty.PNG)

**_c) If details are present, then data will be shown in a table format like below which will pass the text to Edamam API URL and get the data as JSON._**

**Code Snippet:**

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-3/Documentation/edamamTableData.PNG)

**Edamam JSON data:**

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-3/Documentation/EdamamJSONData.PNG)

**Converting JSON in code:**

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-3/Documentation/JsonDataConversion.PNG)

**Showing Data in a table format:**

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-3/Documentation/Edamam_Data.PNG)


**_d) The data fetched from above API will be passed to Watson API which will accept a Input variable and play the text on click of "Text to Speech" button._**

**Code Snippet:**

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-3/Documentation/WatsonPlaySpeech.PNG)

**Playing Text:**

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-3/Documentation/WatsonPlayingText.PNG)


Github Link: https://github.com/KranthiKumarGangineni/ASE/tree/master/ASE-3
Wiki Link: https://github.com/KranthiKumarGangineni/ASE/wiki/ASE-ICP-3-Wiki

Technical Partner Wiki Link: https://github.com/Yuvesh95/ICP-3/wiki

References: Edamam API, Watson API, W3 Schools ng-bind, Responsive JS(Just for testing)
