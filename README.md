# Ex01 Django ORM Web Application
## Date:

## AIM
To develop a Django application to store and retrieve data from a Car Inventory Database using Object Relational Mapping(ORM).

## ENTITY RELATIONSHIP DIAGRAM



## DESIGN STEPS

### STEP 1:
Clone the problem from GitHub

### STEP 2:
Create a new app in Django project

### STEP 3:
Enter the code for admin.py and models.py

### STEP 4:
Execute Django admin and create details for 10 books

## PROGRAM
```
from django.db import models

# Create your models here.
class Foodorder(models.Model):
    customer_name = models.CharField()
    food_item = models.CharField()
    quantity = models.IntegerField()
    price = models.IntegerField()
    is_delivered =models.BooleanField()
```


## OUTPUT
<img width="1485" height="557" alt="web exp2" src="https://github.com/user-attachments/assets/75fd0e65-e0b0-49f6-9cb1-26f2b1b5b917" />




## RESULT
Thus the program for creating car inventory database database using ORM hass been executed successfully
