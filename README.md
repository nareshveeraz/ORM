# Ex02 Django ORM Web Application
## Date: 8/12/26

## AIM
To develop a Django Application to store and retrieve data from a Vehicle Service Database platform using Object Relational Mapping(ORM).

## DESIGN STEPS

### STEP 1:
Clone the problem from GitHub

### STEP 2:
Create a new app in Django project

### STEP 3:
Enter the code for admin.py and models.py

### STEP 4:
Detect changes and create migration files that describe how to modify the database schema

### STEP 5:
Execute the migration files and update the database schema to match your Django models

### STEP 6:
Create a superuser with full access rights to all models and data through the admin interface.

### STEP 7:
Apply the migration files of the created app to the database

### STEP 8:
Execute Django admin using localhost and create details for 10 entries

## PROGRAM
...
models.py

from django.db import models
from django.contrib import admin

class Student_DB(models.Model):
    Student_name = models.CharField(max_length=30)
    roll_no = models.IntegerField(primary_key=True)
    department = models.CharField(max_length=20)
    year = models.IntegerField()
    email = models.CharField(max_length=50)

class Student_DBAdmin(admin.ModelAdmin):
    list_display = ["Student_name", "roll_no", "department",
                    "year", "email"]

admin.py

from django.contrib import admin
from .models import Student_DB, Student_DBAdmin

admin.site.register(Student_DB, Student_DBAdmin)




## OUTPUT

<img width="1672" height="941" alt="Django Admin Student Directory" src="https://github.com/user-attachments/assets/cdf00dbf-65f5-4977-b48c-2983a5762b8c" />





## RESULT
Thus the program for creating vehicle service Database using ORM hss been executed successfully.
