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
from django.db import models

class Product(models.Model): 
    sno = models.IntegerField() 
    
    product_name = models.CharField(max_length=100)
    
    product_type = models.CharField(max_length=100) 
    
    price = models.IntegerField()
    
    year = models.IntegerField()
    

    def __str__(self):
    
        return self.product_name
        
        from django.contrib import admin
        
from .models import Product


admin.site.register(Product)


from django.shortcuts import render

from .models import Product


def home(request):

    products = Product.objects.all()
    
    return render(request, 'amazon/home.html',
    
                  {'products': products})
                  
                  from django.urls import path
                  
from . import views


urlpatterns = [

    path('', views.home, name='home'),
    
]from django.contrib import admin

from django.urls import path, include



urlpatterns = [

    path('admin/', admin.site.urls),
    
    path('', include('amazon.urls')),

    
]

<!DOCTYPE html>

<html>
    
<head>
    
    <title>Amazon - Online Shopping</title>
    
    <style>
        body {
            margin: 0;
            font-family: Arial;
            background: #e3e6e6;
        }
        header {
            background: #131921;
            color: white;
            padding: 18px;
            font-size: 25px;
            font-weight: bold;
        }
        nav {
            background: #232f3e;
            color: white;
            padding: 12px;
        }
        h2 {
            margin: 20px;
        }
        .products {
            display: grid;
            grid-template-columns:
            repeat(auto-fit, minmax(220px, 1fr));
            gap: 20px;
            padding: 20px;
        }
        .product {
            background: white;
            padding: 20px;
            border-radius: 5px;
            text-align: center;
        }
        .product h3 {
            color: #007185;
        }
        .price {
            color: #b12704;
            font-size: 20px;
            font-weight: bold;
        }
    </style>
</head>
<body>

<header>amazon.in</header>

<nav>
    Today's Deals | Customer Service |
    Electronics | Fashion | Home
</nav>

<h2>Welcome to Amazon Shopping</h2>

<div class="products">
    {% for product in products %}
    <div class="product">
        <h3>{{ product.product_name }}</h3>
        <p>Product Type: {{ product.product_type }}</p>
        <p class="price">₹{{ product.price }}</p>
        <p>Year: {{ product.year }}</p>
    </div>
    {% endfor %}
</div>

</body>
</html>
'amazon',
'food',



## OUTPUT
<img width="1917" height="695" alt="Screenshot 2026-12-03 191825" src="https://github.com/user-attachments/assets/c0520d74-c09c-45af-8f98-28d5434fd160" />



## RESULT
Thus the program for creating E-commerce website database using ORM hass been executed successfully
