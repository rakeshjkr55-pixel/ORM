# Ex02 Django ORM Web Application
Reg No: 26011138
## Date: 03/12/2026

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
models.py

from django.db import models 

from django.contrib import admin

class amazon_DB (models.Model):

     Product_name=models.CharField(max_length=20)
     
     S_no=models.IntegerField (primary_key=True)
     
     Product_type=models.CharField(max_length=20)
     
     Price=models.CharField(max_length=20)
     
     Year=models.IntegerField()
     
class amazon_DBAdmin(admin.ModelAdmin):

     list_display=["Product_name","S_no","Product_type","Price","Year"]
     

admin.py


from django.contrib import admin

from .models import amazon_DB,amazon_DBAdmin

admin.site.register(amazon_DB,amazon_DBAdmin)



## OUTPUT
<img width="1913" height="975" alt="image" src="https://github.com/user-attachments/assets/2cffafb0-7c22-4527-b890-54af0be2d520" />


## RESULT
Thus the program for creating E-commerce website database using ORM hass been executed successfully
