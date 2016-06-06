Welcome to the django-training wiki!

Day 1:

- 9:00 - 12:00 Django introduction

Rango with django:


```
# Django basics: setting up an app
# Tango with django 1.9
# Test directory

pip install Django>=1.9
django-admin.py startproject tango_with_django_project
cd tango_with_django_project/
# Run development  server and view 
python manage.py runserver
python manage.py startapp rango
vi tango_with_django_project/settings.py  # Add rango to INSTALLED_APPS

# p. 22
# add view 
vi rango/views.py 
# add urls
vi rango/urls.py
```