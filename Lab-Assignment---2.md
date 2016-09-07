## ASE Lab Submission -2

**Question :** Create Wire frame and Web application with at least 3 pages.

***

## Programming Approach

###Overview :
Designed a angular single page application with 3 view's. 

1. Login view
2. Register View
3. Home View

It also consists of 2 factory methods.

1. GoogleMaps Factory - Used to perform Ajax calls using Google Maps API.
2. Openweather Factory - Used to perform Ajax calls using OpenWeather API.

The Controllers and Factories Used can be found in this image:

![](https://github.com/darasandeep91/AdvanceSoftwareEngineering/blob/master/Lab-2/Screenshots/Hirarchy.JPG)

### Tools or Technologies Used :
+ HTML/CSS
+ AngularJS
+ JSLint
+ Brackets

###Code Explanation

**AJAX Call to Google Service**

![](https://github.com/darasandeep91/AdvanceSoftwareEngineering/blob/master/Lab-2/Screenshots/GoogleMaps.jpg)

The above code is used to make the call to Google driving service to request for a direction from source to destination.
Once we receive the response for the request it is wired to a call back function which would set the directions on the map.

**AJAX Call to Open Weather Service and Binding results to UI Elements**

![](https://github.com/darasandeep91/AdvanceSoftwareEngineering/blob/master/Lab-2/Screenshots/Weather1.jpg)

![](https://github.com/darasandeep91/AdvanceSoftwareEngineering/blob/master/Lab-2/Screenshots/Weather2.jpg)

The above code is used to perform the Ajax call to Openweather web service API. Once we receive the JSON response from the factory method,the JSON is deserialized and the temperature and other values are dynamically assigned to DOM objects.

**AJAX Call to Google Auto Complete Service**

![](https://github.com/darasandeep91/AdvanceSoftwareEngineering/blob/master/Lab-2/Screenshots/AutoComplete.jpg)

The above code is used to Auto Complete the Source and Destination Address. 
This functionality is achieved by binding the text inputs with results of Google Auto Complete service. 

###Wire Frames

**Login page wire frame**

![](https://github.com/darasandeep91/AdvanceSoftwareEngineering/blob/master/Lab-2/Screenshots/LoginWire.jpg)

**Register page wire frame**

![](https://github.com/darasandeep91/AdvanceSoftwareEngineering/blob/master/Lab-2/Screenshots/Register.jpg)

**Home page wire frame**

![](https://github.com/darasandeep91/AdvanceSoftwareEngineering/blob/master/Lab-2/Screenshots/HomeScreen.jpg)

###Application Screen shots

**Login page**

![]( https://github.com/darasandeep91/AdvanceSoftwareEngineering/blob/master/Lab-2/Screenshots/login.jpg)

**Register page**

![](https://github.com/darasandeep91/AdvanceSoftwareEngineering/blob/master/Lab-2/Screenshots/Register1.jpg)

**Home Page**

![](https://github.com/darasandeep91/AdvanceSoftwareEngineering/blob/master/Lab-2/Screenshots/Home2.jpg)

![](https://github.com/darasandeep91/AdvanceSoftwareEngineering/blob/master/Lab-2/Screenshots/Home1.JPG)

### JS Lint Report

![](https://github.com/darasandeep91/AdvanceSoftwareEngineering/blob/master/Lab-2/Screenshots/Jslint1.jpg)

![](https://github.com/darasandeep91/AdvanceSoftwareEngineering/blob/master/Lab-2/Screenshots/Jslint2.jpg)