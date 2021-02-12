The main framework use is Django, that is pre-installed with a SQL-lite Data Base (). For the size of the problem we will use this DB, that can be upgrated to someone more scalable in the future.

# Data Base Desing

The design of the database is described in the Image bellow.

![](https://raw.githubusercontent.com/VictorSalasNez/Backend-Test-Salas/dev/imgs/DB.png)

There are X principal tables/models:

* Employee:
  * uuid: primary key for employee
  * name: Name for the employee
  * slack_id: Slack ID of the conversation with the App

* Meal
  * meal_name: name for the name
  * category: category for the meal

* Salad
  * salad_name: name for the salad 

* Dessert
  * dessert_name: Name for the dessert
  * category: category for the dessert

* Lunch
  * meal: meal id 
  * salad: salad id
  * dessert: dessert id
  * category: category for the all lunch

* Menu
  * day: day that the Menu will be served
  * lunchs: list of Lunch id's

* Order
  * day      : day that this has to be served
  * lunch    : lunch id selected
  * employee : employee ID 
  * comment  : comment's for the lunch


# For Improvement

Some of the improvement are:

* Add a Company table to add with their token App.
  * once this is added, add a row to Employee that say which company belongs.