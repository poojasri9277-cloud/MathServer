# Ex.05 Design a Website for Server Side Processing
## Date:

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
### '''
## PROGRAM :
### def home(request):
### result = None

### if request.method == "POST":
        ### r = float(request.POST['radius'])
        ### h = float(request.POST['height'])

       ### result = 2 * 3.14 * r * h + 2 * 3.14 * r * r

 ### return render(request, 'mathapp/math.html',
                  ### {'result': result})
### ```


## SERVER SIDE PROCESSING:
<img width="942" height="317" alt="image" src="https://github.com/user-attachments/assets/390da2ea-ed07-40b9-a0ea-c89a4137bc31" />


## HOMEPAGE:
<img width="1045" height="517" alt="image" src="https://github.com/user-attachments/assets/577fb870-52b6-4209-81a7-a32f68678ceb" />



## RESULT:
The program for performing server side processing is completed successfully.
