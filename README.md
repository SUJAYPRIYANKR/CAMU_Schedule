# Ex08 CAMU Schedule using Bootstrap
## Date:8/12/2026

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :
```
table.html

<html>
    <head>
        <title>assignment</title> 
        <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
        <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
        <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
    </head>
    <body>
        <h2>SUJAY PRIYAN K R</h2>
    
        
        <table class="table table-dark table-striped">
            <caption align="center" >TIMETABLE SUJAY PRIYAN K R </caption>
            <tr >
                <th>Day/Time</th>
                <th>MON</th>
                <th>TUE</th>
                <th>WED</th>
                <th>THU</th>
                <th>FRI</th>
            </tr>
            <tr>
                <th >8-10</th>
                <td>FREE</td>
                <td>EDM</td>
                <td>CYBERLAW</td>
                <td>PY</td>
                <td>FREE</td>

            </tr>
            <tr>
                <th >10-12</th>
                <td>PY</td>
                <td>EDM</td>
                <td>MENTOR MEET</td>
                <td>FREE</td>
                <td>FREE</td>
            </tr>
            <tr>
                <th >12-1</th>
                <td>LUNCH</td>
                <TD>LUNCH</TD>
                <TD>LUNCH</TD>
                <TD>LUNCH</TD>
                <TD>LUNCH</TD>
            </tr>
            <tr>
                <th >1-3</th>
                <td>FREE</td>
                <td>CYBERLAW</td>
                <td>FREE</td>
                <td>MATH</td>
                <td>FWAD</td>

            </tr>
            <tr>
                <th >3-5</th>
                <td>CA </td>
                <td>FREE</td>
                <td>MATH</td>
                <td>CA </td>
                <td>BEEE</td>
            </tr>
        </table>
        
    </body>
</html>
```

## OUTPUT:
![alt text](image.png)
![alt text](image-1.png)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
