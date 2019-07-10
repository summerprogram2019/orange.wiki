# SDS - Software Design Specification

## Introduction Document Goals

### Main Product Features & Capabilities

## Related Documentation
- [Risk Management](Project-inception#risk-management)
- [[user manual]]
- [[Soft-Design-Specification]]
- [[SDS-Review-Summary]]

## UML Modeling
(Each diagram should come with a description section, discussing the various considerations leading to the suggested design)
 
### Deployment Diagrams[[Details](https://www.uml-diagrams.org/deployment-diagrams-overview.html)]

Deployment diagram is a structure diagram which shows architecture of the system as deployment (distribution) of software artifacts to deployment targets.

![Deployment Diagram](https://github.com/summerprogram2019/orange/blob/master/docs/img/Deployment%20Diagram.png)

### Class Diagrams[[Details](https://www.visual-paradigm.com/guide/uml-unified-modeling-language/what-is-class-diagram/?tdsourcetag=s_pctim_aiomsg)]

In software engineering, a class diagram in the Unified Modeling Language (UML) is a type of static structure diagram that describes the structure of a system by showing the system's classes, their attributes, operations (or methods), and the relationships among objects.

![Class Diagram](https://github.com/summerprogram2019/orange/blob/master/docs/img/Class%20Diagram.png)

### Behaviour : Sequence and/or State Diagrams

1.Sequence![Sequence](https://github.com/summerprogram2019/orange/blob/master/nancy/UML/addfood.png)

### Persistence

#### Entity Relationship Model

![Entity Relationship Model](https://github.com/summerprogram2019/orange/blob/master/docs/img/erm.jpg) 

#### Relational Mapping

PERSON (Username, FamilyName, GivenName, Address, Phone, Sex, Password, Picture, ProfileID) <br> PROFILE (ProfileID, Height, Weight, NutritionID) <br> FOOD (ID, Name, QRCode, NutritionID) <br> NUTRITION (ID, Calcium, Calories, Fat, SatFat, TransFat, Cholesterol, Sodium, Sugar, Carbs, Fibre, Protein, VitA, VitC, VitE, VitB12, VitB6, Niacin, Thiamin, Phosphorus, Zinc, Magnesium, Folate, Riboflavin) <br> ATEFOOD (ID, Username, Timestamp)

### Wireframes[[ex1](https://github.com/SummerProgram2018/Travolla/wiki/Software-Requirements-Specification#6-user-interface-prototype)]

1.About![About](https://github.com/summerprogram2019/orange/blob/master/docs/img/Wireframe_About.jpg)<br>
2.Addfood![AddFood](https://github.com/summerprogram2019/orange/blob/master/docs/img/Wireframe_AddFood.jpg)<br>
3.Contact![Contact](https://github.com/summerprogram2019/orange/blob/master/docs/img/Wireframe_Contact.jpg)<br>
4.Dashboard![Dashboard](https://github.com/summerprogram2019/orange/blob/master/docs/img/Wireframe_Dashboard.jpg)<br>
5.Homepage![Homepage](https://github.com/summerprogram2019/orange/blob/master/docs/img/Wireframe_Homepage.jpg)<br>
6.Login![Login](https://github.com/summerprogram2019/orange/blob/master/docs/img/Wireframe_Login.jpg)<br>
7.My profile![My profile!](https://github.com/summerprogram2019/orange/blob/master/docs/img/Wireframe_MyProfile.jpg)<br>
8.Sign up![Sign up](https://github.com/summerprogram2019/orange/blob/master/docs/img/Wireframe_SignUp.jpg)<br>
## Related Tools

### Modeling Tools

- [Astah](http://astah.net/tutorial)
- [StarUML](http://staruml.io)

### Prototyping Tools

- [Axure](https://www.axure.com)

 