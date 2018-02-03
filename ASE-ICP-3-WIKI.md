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


**4) UI (User Interface) will look like below.**


![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-3/Documentation/Nutrition_UI.PNG)

_**5) Validations are done like below,**_

**_a) If Ingredient textbox is empty, a error will be thrown._**

**Code Snippet:**
A null check for input text box and trim and empty check will happen, if any of it fails then error will be shown.



![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-3/Documentation/ingredientempty.PNG)

**Error:**

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-3/Documentation/ingredientemptyerror.PNG)

**_b) If no nutrition details are present, a error will be thrown._**

**Code Snippet:** 
If response data fetched from API call is Null or (Ingredient calories is 0 and Ingredient total weight is 0.0) then 
a html will be formed using angular js sanitize and error will be displayed.



![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-3/Documentation/nutritionEmptyError.PNG)

**Error:**

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-3/Documentation/NutritionDetailsEmpty.PNG)

**_c) If details are present, then data will be shown in a table format like below which will pass the text to Edamam API URL and get the data as JSON._**

**Code Snippet:**
Table is constructed if data is present as shown below.



![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-3/Documentation/edamamTableData.PNG)

**Edamam JSON data:**
Below is JSON data for searched input '1 apple'


![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-3/Documentation/EdamamJSONData.PNG)

**Converting JSON in code:**
Below code is for converting JSON data. For healthLabels, dietLabels which are array of string, are converted into String
using .toString() and then replacing the comma(,) in the array with "and" because to make it clear when watson text to speech api is used to read the text of healthLabels and dietLabels.


![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-3/Documentation/JsonDataConversion.PNG)

**Showing Data in a table format:**

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-3/Documentation/Edamam_Data.PNG)


**_d) The data fetched from above API will be passed to Watson API which will accept a Input variable and play the text on click of "Text to Speech" button._**

**Code Snippet:**
Watson API Url is formed by passing required input text and a "Text to Speech" anchor tag is enabled.
OnClick of this, Watson text to speech API will read text for us.



![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-3/Documentation/WatsonPlaySpeech.PNG)

**Playing Text:**

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-3/Documentation/WatsonPlayingText.PNG)


Github Link: https://github.com/KranthiKumarGangineni/ASE/tree/master/ASE-3
Wiki Link: https://github.com/KranthiKumarGangineni/ASE/wiki/ASE-ICP-3-Wiki

Technical Partner Wiki Link: https://github.com/Yuvesh95/ICP-3/wiki

References: Edamam API, Watson API, W3 Schools ng-bind, Responsive JS(Just for testing)
