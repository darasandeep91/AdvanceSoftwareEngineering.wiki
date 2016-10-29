## ASE Lab Submission -9

**Question :**

* Create a Private REST service that is Mashup of at least two public REST services.
* Use this private web service in your web/mobile/hybrid application.

### Programming Approach

###Description

Created a web service which will fetch the details of the Recipe. It will give the Ingredients that belong to the recipe and also the different groceries that are available in the market. 

###Overview 

* Used [Recipe Link](https://api.edamam.com/search?_app_id=d76d6dce&_app_key=7921db5bb483ee6fb7dbf918c3bbab34&q=pizza) to get the details of the reipe and [Ingredients Link](https://api.nutritionix.com/v1_1/search/'olive?results=0%3A5&cal_min=0&cal_max=50000&fields=item_name%2Cbrand_name%2Citem_id%2Cbrand_id&appId=57c8fbd3&appKey=f06cab2acb1fc95e3b46dbb5239b34ac) to fetch grocery items.

* Created a android application which will use the details returned by the api

###Screen Shots

**Function to fetch Recipe Information**
![](https://github.com/darasandeep91/AdvanceSoftwareEngineering/blob/master/Lab-9/ScreenShots/1.JPG)

**Function to create JSON object**
![](https://github.com/darasandeep91/AdvanceSoftwareEngineering/blob/master/Lab-9/ScreenShots/2.JPG)

**Function to fetch Ingredient Information**

![](https://github.com/darasandeep91/AdvanceSoftwareEngineering/blob/master/Lab-9/ScreenShots/3.JPG)

**Package.JSON file**

![](https://github.com/darasandeep91/AdvanceSoftwareEngineering/blob/master/Lab-9/ScreenShots/4.JPG)

**Search for Recipe**

![](https://github.com/darasandeep91/AdvanceSoftwareEngineering/blob/master/Lab-9/ScreenShots/6.png)

**Recipe Details**

![](https://github.com/darasandeep91/AdvanceSoftwareEngineering/blob/master/Lab-9/ScreenShots/5.png)
