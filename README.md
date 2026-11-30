# Ex.05 Design a Website for Server Side Processing
## Date:30-11-2026

## AIM:
 To design a website to calculate the power of a lamp filament in an incandescent bulb in the server side. 


## FORMULA:
P = I<sup>2</sup>R
<br> P --> Power (in watts)
<br> I --> Intensity
<br> R --> Resistance

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Create python programs for views and urls to perform server side processing.

### Step 5:
Create a HTML file to implement form based input and output.

### Step 6:
Publish the website in the given URL.

## PROGRAM :
# Experiment 03: Surface Area of a Right Cylinder

## Python Code

### `views.py`
```python
from django.shortcuts import render

def surfacearea(request):
    context = {}
    context['area'] = "0"
    context['r'] = "0"
    context['h'] = "0"
    
    if request.method == 'POST':
        r = request.POST.get('radius', '0') 
        h = request.POST.get('height', '0') 
        
        area = 2 * 3.14 * int(r) * int(h) + 2 * 3.14 * int(r) * int(r)
        context['area'] = area
        context['r'] = r
        context['h'] = h
    
    return render(request, 'mathapp/math.html', context)
```

### `urls.py`
```python
from django.contrib import admin
from django.urls import path
from mathapp import views

urlpatterns = [
    path('admin/', admin.site.urls),
    path('areaofsurface/', views.surfacearea, name="areaofsurface"),
    path('', views.surfacearea, name="areaofsurfaceroot"),
]
```

## HTML Code (`math.html`)
```html
<!DOCTYPE html>
<html>
<head>
    <title>Area of Surface</title>
</head>
<body>
    <div class="edge">
        <div class="box">
            <h1>Surface area of a Right Cylinder</h1>
            <form method="POST">
                {% csrf_token %}
                Radius: <input type="text" name="radius" value="{{r}}">m<br/>
                Height: <input type="text" name="height" value="{{h}}">m<br/>
                <input type="submit" value="Calculate"><br/>
                Area: <input type="text" name="area" value="{{area}}">m<sup>2</sup><br/>
            </form>
        </div>
    </div>
</body>
</html>
```

## Output Screenshot
![Output Screenshot](screenshot.png)

## SERVER SIDE PROCESSING:
![alt text](image-1.png)

## HOMEPAGE:
![alt text](image.png)

## RESULT:
The program for performing server side processing is completed successfully.
