                             ### Welcome to the ASE ICP2 wiki!
Professor : Yug Yung Lee
Name: Kranthi Kumar Gangineni
Class Id: 6, Lab Id: 2-1

This ICP-2 is having Implementation of a html page which will get Weather details based on City and State Code passed as
input fields. We will be using wunderground API for this implementation.

Code Link: https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-2/Source/weather.html

1) A html file with two input text fields are created using below code.

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-2/Documentation/StateCodeCityTextBox.PNG)

2) The above change in addition to some tags, css will look like below.

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-2/Documentation/MainWeatherUI.PNG)

3) Cascading Style Sheets (CSS) are used like below which have many styling attributes like background color, height, width etc..

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-2/Documentation/StyleSheetsUsed.PNG)

4) There are validations that are present to make sure the user understands what he is missing if he is not getting output. Few validations in code are done like below:

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-2/Documentation/HandlingCityStateErrors.PNG)

5) If no city, state code are given & Show Weather button is clicked:

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-2/Documentation/ErrorWithNoCityState.png)

6) If no city is given & Show weather is clicked:

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-2/Documentation/ErrorWithNoCity.png)

7) If no state code is given & Show weather is clicked:

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-2/Documentation/ErrorWithNoState.png)

8) If no weather records are found for the input values:

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-2/Documentation/IfNoRecordsFound.png)

9) If valid inputs are given it will display weather details with Temperature, Pressure, Humidity, Wind etc..

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-2/Documentation/ValidInput.PNG)


GitHub Link:https://github.com/KranthiKumarGangineni/ASE/tree/master/ASE-2

Wiki Link:https://github.com/KranthiKumarGangineni/ASE/wiki/ASE-ICP-2-WIKI
Technical Partner Wiki Link: https://github.com/Yuvesh95/ICP-2/wiki

References: API Wunderground, W3Schools