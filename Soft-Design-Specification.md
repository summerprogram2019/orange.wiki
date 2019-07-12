# SDS - Software Design Specification

## Introduction Document Goals

### Main Product Features & Capabilities

The Orange website has a number of core features:
* Account registration and login
* Profile and account editing
* View users food intake history
* Add food to users intake
* View nutritional contents of food
* Track nutritional content of daily intake against recommended daily intakes or customised daily intakes
* Scan images of food to automatically add it to user intake
* View company details and access professional contacts for dietary help

## UML Modeling
    Use uml StarUML software to draw a series of class diagrams or design drawings,
 and conduct software requirements analysis, so as to facilitate the sequential
 programming and effective teamwork.
 
***

### Deployment Diagrams

Using deployment diagrams, we explicitly describe the physical structure of our software and related hardware. We deployed the first segment on the browser, which combined with the local server. According to the combination of data and background, a series of functions of the software are shown. For example, user login, food nutritional value and so on.
![Deployment Diagram](https://github.com/summerprogram2019/orange/blob/master/docs/img/Deployment%20Diagram.png)

### Class Diagrams

Using class diagrams, we can better understand the programming requirements and which classes need to be provided to support the connection and operation of the software. We have user Class, nutrition Class, food Class and food diary Class.

![Class Diagram](https://github.com/summerprogram2019/orange/blob/master/docs/img/Class%20Diagram.png)

### Behaviour : Sequence and/or State Diagrams

    Sequence diagrams are used to more visually describe the relevant use cases and show the sequence of steps involved when a web site executes a request. For example, if a user wants to add food, they should first enter the page of adding food, click the food they want to add, send a request, and get the request in the background and other relevant interactions in the foreground, server, database and background.

1.Sequence![Sequence](https://github.com/summerprogram2019/orange/blob/master/nancy/UML/addfood.png)

### Persistence

The model below describes the layout and relationship between all database tables. 

#### Entity Relationship Model

![Entity Relationship Model](https://github.com/summerprogram2019/orange/blob/master/docs/img/erm.jpg) 

#### Relational Mapping

PERSON (Username, FamilyName, GivenName, Address, Phone, Sex, Password, Picture, ProfileID) <br> PROFILE (ProfileID, Height, Weight, NutritionID) <br> FOOD (ID, Name, QRCode, NutritionID) <br> NUTRITION (ID, Calcium, Calories, Fat, SatFat, TransFat, Cholesterol, Sodium, Sugar, Carbs, Fibre, Protein, VitA, VitC, VitE, VitB12, VitB6, Niacin, Thiamin, Phosphorus, Zinc, Magnesium, Folate, Riboflavin) <br> ATEFOOD (ID, Username, Timestamp)

### Wireframes

The wireframes below are the first design iteration of the frontend UI layout. <br><br>

1. About![About](https://github.com/summerprogram2019/orange/blob/master/docs/img/Wireframe_About.jpg)<br><br>
2. Addfood![AddFood](https://github.com/summerprogram2019/orange/blob/master/docs/img/Wireframe_AddFood.jpg)<br><br>
3. Contact![Contact](https://github.com/summerprogram2019/orange/blob/master/docs/img/Wireframe_Contact.jpg)<br><br>
4. Dashboard![Dashboard](https://github.com/summerprogram2019/orange/blob/master/docs/img/Wireframe_Dashboard.jpg)<br><br>
5. Homepage![Homepage](https://github.com/summerprogram2019/orange/blob/master/docs/img/Wireframe_Homepage.jpg)<br><br>
6. Login![Login](https://github.com/summerprogram2019/orange/blob/master/docs/img/Wireframe_Login.jpg)<br><br>
7. My profile![My profile!](https://github.com/summerprogram2019/orange/blob/master/docs/img/Wireframe_MyProfile.jpg)<br><br>
8. Sign up![Sign up](https://github.com/summerprogram2019/orange/blob/master/docs/img/Wireframe_SignUp.jpg)<br><br> 