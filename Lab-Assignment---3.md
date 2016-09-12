## ASE Lab Submission -3

**Question :** A mashup application, in web development.

***

## Programming Approach

###Overview :
Designed a web application which would accept a image as a input and would identify the celebrities in the image, It would also display the tweets about the identified celebrities.

Designed consists of 3 view's. 

1. Login view - With Twitter Login Feature.
2. Register View - To register in to the application
3. Home View - To classify the image and to retrieve the tweets. 

It also consists of 2 factory methods.

1. IBMFactory - Consists of services to interact with IBM Watson.
2. TwitterFactory - Consists of services to interact with Twitter.

The Controllers and Factories Used can be found in this image:

> Insert Hierarchy Diagram. 

### Tools or Technologies Used :
+ HTML/CSS
+ AngularJS
+ JSLint
+ Brackets

###Code Explanation

**Connecting to Twitter**

> Insert TwitterOauth Image

The above code is used to perform these following operations

* Gain access token to act on behalf of user account
* Authorize the HTTP requests to send to Twitter’s API
