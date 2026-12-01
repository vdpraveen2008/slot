# Ex03 Time Table
## Date:01/12/2026

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create a static folder and inert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html.

### STEP 4
Add header row using ```<th>``` tag.

### STEP 5
Add your timetable using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
~~~
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Slot Time Table</title>
<style>
  body {
    font-family: "Times New Roman", serif;
    background: #fff;
    margin: 0;
    padding: 20px;
    text-align: center;
  }
  .logo { display: block; margin: 0 auto; max-width: 100%; width: 460px; height: auto; }
  h1 { font-size: 16px; margin: 20px 0 8px; }
  .wrap { overflow-x: auto; }

  table.slots {
    margin: 0 auto;
    border: 4px solid #1b2a33;
    border-collapse: separate;
    border-spacing: 3px;
    background: #7fd0ee;
    width: 720px;
    max-width: 100%;
  }
  table.slots th {
    background: #f7e12e;
    font-size: 13px;
    padding: 7px;
  }
  table.slots td {
    background: #8fd3f0;
    font-size: 12px;
    font-weight: bold;
    padding: 8px 5px;
    text-align: center;
    text-transform: uppercase;
    height: 44px;
  }
  table.slots td.time {
    background: #f7e12e;
    width: 55px;
  }
  table.slots td.lunch {
    letter-spacing: 6px;
    height: 22px;
    padding: 3px;
  }

  table.subjects {
    margin: 25px auto 0;
    border-collapse: collapse;
    width: 600px;
    max-width: 100%;
    font-size: 13px;
  }
  table.subjects th, table.subjects td {
    border: 1px solid #999;
    padding: 8px;
  }
  table.subjects td:nth-child(3) { text-align: left; }
</style>
</head>
<body>

<img class="logo" alt="Saveetha Engineering College" src="\static\logo.png">  <!-- Add your logo link in src above -->

<h1>SLOT TIME TABLE - PRAVEEN V D (26018957)</h1>

<div class="wrap">
<table class="slots">
  <tr>
    <th>Day/Time</th>
    <th>Monday</th>
    <th>Tuesday</th>
    <th>Wednesday</th>
    <th>Thursday</th>
    <th>Friday</th>
  </tr>
  <tr>
    <td class="time">8-10</td>
    <td>Fundamentals of C Programming</td>
    <td>Communicative English</td>
    <td>Physics for Quantum Computation</td>
    <td>Statistics and Numerical Methods</td>
    <td>Fundamentals of C Programming</td>
  </tr>
  <tr>
    <td class="time">10-12</td>
    <td>Free Slot</td>
    <td>Fundamentals of Web Application Development</td>
    <td>Principles of Chemistry in Engineering</td>
    <td>Free Slot</td>
    <td>Statistics and Numerical Methods</td>
  </tr>
  <tr>
    <td class="time">12-1</td>
    <td class="lunch" colspan="5">LUNCH</td>
  </tr>
  <tr>
    <td class="time">1-3</td>
    <td>Free Slot</td>
    <td>Free Slot</td>
    <td>Communicative English</td>
    <td>Fundamentals of Web Application</td>
    <td>Soft Skills</td>
  </tr>
  <tr>
    <td class="time">3-5</td>
    <td>Statistics and Numerical Methods</td>
    <td>Free Slot</td>
    <td>Fundamentals of Web Application Development</td>
    <td>Physics for Quantum Computation</td>
    <td>Principles of Chemistry in Engineering</td>
  </tr>
</table>
</div>

<table class="subjects">
  <tr>
    <th>S. No.</th>
    <th>Subject Code</th>
    <th>Subject Name</th>
  </tr>
  <tr><td>1.</td><td>19AI414</td><td>Fundamentals of Web Application Development (FWAD)</td></tr>
  <tr><td>2.</td><td>19AI304</td><td>Fundamentals of C Programming (C PROGRAM)</td></tr>
  <tr><td>3.</td><td>19CY205</td><td>Principles of Chemistry in Engineering (CHE)</td></tr>
  <tr><td>4.</td><td>19MA211</td><td>Statistics and Numerical Methods (MAT)</td></tr>
  <tr><td>5.</td><td>19CS301</td><td>Data Structures and Algorithms (DSA)</td></tr>
</table>

</body>
</html>
~~~

## OUTPUT
![](<Screenshot 2026-12-01 192210.png>)

## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
