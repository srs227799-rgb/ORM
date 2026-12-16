# Ex02 Django ORM Web Application
## Date: 10/12/2026

## AIM
To develop a Django application to manage an online food delivery platform like Zomato/Swiggy using Object Relational Mapping (ORM).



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
## models.py
```
from django.db import models

class Customer(models.Model):
    name = models.CharField(max_length=100)
    phone = models.CharField(max_length=15)
    address = models.TextField()

    def __str__(self):
        return self.name


class Restaurant(models.Model):
    name = models.CharField(max_length=100)
    location = models.CharField(max_length=100)

    def __str__(self):
        return self.name


class Food(models.Model):
    name = models.CharField(max_length=100)
    price = models.IntegerField()
    restaurant = models.ForeignKey(Restaurant, on_delete=models.CASCADE)

    def __str__(self):
        return self.name


class Order(models.Model):
    customer = models.ForeignKey(Customer, on_delete=models.CASCADE)
    order_date = models.DateTimeField(auto_now_add=True)
    status = models.CharField(max_length=50, default="Pending")

    def __str__(self):
        return str(self.id)
```
## admin.py
```from django.contrib import admin
from .models import Customer, Restaurant, Food, Order

admin.site.register(Customer)
admin.site.register(Restaurant)
admin.site.register(Food)
admin.site.register(Order)
```



## OUTPUT

<img width="1917" height="915" alt="Screenshot 2026-12-05 144434" src="https://github.com/user-attachments/assets/7615e8d2-f18b-40f8-bf1c-cffcc48caec8" />



## RESULT
Thus the program for creating E-commerce website database using ORM hass been executed successfully
