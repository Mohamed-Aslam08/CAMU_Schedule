# Ex08 CAMU Schedule using Bootstrap
## Date:6.12.2026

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
<html>
    <head>
        <title>student time table</title>
        <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
        <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
        <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
    </head>
    <body>
        
        <h1 align="center"><b>SLOT TIMETABLE-MOHAMED ASLAM N (26007392) </b></h1>
         <table class="table">
           <tr class="bg-primary">
              <th>Time</th>
              <th>Monday</th>
              <th>Tuesday</th>
              <th>wednesday</th>
              <th>Thursday</th>
              <th>Friday</th>
              <th>Saturday</th>
           </tr>

           <tr class="bg-success">
              <td class="bg-success">8:00-9:30 a.m</td>
              <td>CE</td>
              <td>crypto</td>
              <td>CE</td>
              <td>python</td>
              <td>crypto</td>
              <td>calculus</td>
           </tr>

           <tr class="bg-warning">
              <td class="bg-warning">9:45-11:14 a.m</td>
              <td>python</td>
              <td>web</td>
              <td>free slot</td>
              <td>german</td>
              <td>web</td>
              <td>german</td>
           </tr>

           <tr class="bg-danger">
            <td class="bg-danger">11:30-12:15 p.m</td>
            <th colspan="3">Mentor meet </th>
            <td>free slot</td>
            <th colspan="2">Mentor meet</th>
           </tr>

           <tr class="bg-warning">
            <td class="bg-warning">12:15-1:00 p.m</td>
            <th colspan="6">Lunch</th>
           </tr>
            
           <tr class="bg-primary">
               <td class="bg-primary">1:15-2:45 p.m</td>
               <td>web</td>
               <td>free slot</td>
               <td>free slot</td>
               <td>calculus</td>
               <td>free slot</td>
               <td>CDS</td>
           </tr>
           
           <tr class="bg-warning" >
               <td class="bg-warning">3:00-4:30 p.m</td>
               <td>free slot</td>
               <td>python</td>
               <td>free slot</td>
               <td>free slot</td>
               <td>BEEE</td>
               <td>free slot</td>
            </tr>   
            
        </table><br><br>
        
        
         <table class="table table-bordered">
            <tr class="bg-primary">
                <th>S.No</th>
                <th>Subject Code</th>
                <th>Subject Name</th>
            </tr>

            <tr class="bg-success">
                <td>1</td>
                <td>19EN101</td>
                <td>Communicative English (CE)</td>
            </tr>
            
            <tr class="bg-warning">
                <td>2</td>
                <td>19AI301</td>
                <td>Pyrhon Programming (python)</td>
            </tr>

            <tr class="bg-success">
                <td>3</td>
                <td>19AI414</td>
                <td>Fundementals of web application development (web)</td>
            </tr>

            <tr class="bg-warning" >
                <td>4</td>
                <td>19CS547</td>
                <td>Fundementals of cryptocurrency (crypto)</td>
            </tr>

            <tr class="bg-primary">
                <td>5</td>
                <td>19GE626</td>
                <td>German laguage A1 Basic (german)</td>
            </tr>

            <tr class="bg-danger">
                <td>6</td>
                <td>19MA201</td>
                <td>Calculus and Matrix Algebra (calculus)</td>
            </tr>

            <tr class="bg-primary">
                <td>7</td>
                <td>19EE305</td>
                <td>Basic Electrical,Electronic and Measurement Engineering (BEEE)</td>
            </tr>

            <tr class="bg-success">
                <td>8</td>
                <td>19EY708</td>
                <td>Career Development skills (cds)</td>
            </tr>
        </table>    
    </body>
</html>

```


## OUTPUT:
![alt text](image.png)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
