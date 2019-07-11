# SDS - Software Design Specification

## Introduction Document Goals

### Main Product Features & Capabilities

The Orange website has a number of core features:
* 1. Account registration and login
* 2. Profile and account editing
* 3. View users food intake history
* 4. Add food to users intake
* 5. View nutritional contents of food
* 6. Track nutritional content of daily intake against recommended daily intakes or customised daily intakes
* 7. Scan images of food to automatically add it to user intake
* 8. View company details and access professional contacts for dietary help

## UML Modeling
(Each diagram should come with a description section, discussing the various considerations leading to the suggested design)
 
### Deployment Diagrams

Deployment diagram is a structure diagram which shows architecture of the system as deployment (distribution) of software artifacts to deployment targets.

![Deployment Diagram](https://github.com/summerprogram2019/orange/blob/master/docs/img/Deployment%20Diagram.png)

### Class Diagrams

In software engineering, a class diagram in the Unified Modeling Language (UML) is a type of static structure diagram that describes the structure of a system by showing the system's classes, their attributes, operations (or methods), and the relationships among objects.

![Class Diagram](https://github.com/summerprogram2019/orange/blob/master/docs/img/Class%20Diagram.png)

### Behaviour : Sequence and/or State Diagrams

1.Sequence![Sequence](https://github.com/summerprogram2019/orange/blob/master/nancy/UML/addfood.png)

### Persistence

#### Entity Relationship Model

![Entity Relationship Model](https://github.com/summerprogram2019/orange/blob/master/docs/img/erm.jpg) 

#### Relational Mapping

PERSON (Username, FamilyName, GivenName, Address, Phone, Sex, Password, Picture, ProfileID) <br> PROFILE (ProfileID, Height, Weight, NutritionID) <br> FOOD (ID, Name, QRCode, NutritionID) <br> NUTRITION (ID, Calcium, Calories, Fat, SatFat, TransFat, Cholesterol, Sodium, Sugar, Carbs, Fibre, Protein, VitA, VitC, VitE, VitB12, VitB6, Niacin, Thiamin, Phosphorus, Zinc, Magnesium, Folate, Riboflavin) <br> ATEFOOD (ID, Username, Timestamp)

### Wireframes

1.About![About](https://github.com/summerprogram2019/orange/blob/master/docs/img/Wireframe_About.jpg)<br>
2.Addfood![AddFood](https://github.com/summerprogram2019/orange/blob/master/docs/img/Wireframe_AddFood.jpg)<br>
3.Contact![Contact](https://github.com/summerprogram2019/orange/blob/master/docs/img/Wireframe_Contact.jpg)<br>
4.Dashboard![Dashboard](https://github.com/summerprogram2019/orange/blob/master/docs/img/Wireframe_Dashboard.jpg)<br>
5.Homepage![Homepage](https://github.com/summerprogram2019/orange/blob/master/docs/img/Wireframe_Homepage.jpg)<br>
6.Login![Login](https://github.com/summerprogram2019/orange/blob/master/docs/img/Wireframe_Login.jpg)<br>
7.My profile![My profile!](https://github.com/summerprogram2019/orange/blob/master/docs/img/Wireframe_MyProfile.jpg)<br>
8.Sign up![Sign up](https://github.com/summerprogram2019/orange/blob/master/docs/img/Wireframe_SignUp.jpg)<br> 