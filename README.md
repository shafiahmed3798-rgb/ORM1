# Ex02 Django ORM Web Application
# Date:27.11.2026
# AIM
To develop a Django application to store and retrieve data from a bank loan database using Object Relational Mapping(ORM).

# DESIGN STEPS
## STEP 1:
Clone the problem from GitHub

## STEP 2:
Create a new app in Django project

## STEP 3:
Enter the code for admin.py and models.py

## STEP 4:
Execute Django admin and create details for 10 cars

# PROGRAM
```
from django.db import models
from django.contrib import admin

class shafi(models.Model):
    order_no = models.IntegerField()
    name = models.CharField(max_length=20)
    mobile_number = models.IntegerField()
    date = models.DateField()
    delivery_address = models.CharField(max_length=100)
    email = models.EmailField()
    payment_method = models.CharField(max_length=20)

class shafiAdmin(admin.ModelAdmin):
    list_display = ['order_no', 'name', 'mobile_number', 'date', 'delivery_address', 'email', 'payment_method']

```
# OUTPUT

<img width="1920" height="1080" alt="Screenshot (16)" src="https://github.com/user-attachments/assets/de78220f-d34f-4858-a352-6fc4563bdf3c" />

# RESULT
Thus the program for creating a database using ORM hass been executed successfully
