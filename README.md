# Ex08 CAMU Schedule using Bootstrap
## Date:09-12-2026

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
!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Slot Time Table - KHANISHK D N (212226230090)</title>

    <link
        rel="stylesheet"
        href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css"
    >
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
    <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>

    <style>
        body {
            text-align: center;
            padding-bottom: 60px;
        }

        header {
            position: sticky;
            top: 0;
            width: 100%;
            background-color: #04d7eb;
            color: white;
            font-weight: bold;
            text-align: center;
            padding: 15px;
            font-size: 22px;
        }

        img {
            margin: 15px 0;
            max-width: 95%;
            height: auto;
        }

        table {
            margin: auto;
        }

        footer {
            position: fixed;
            bottom: 0;
            left: 0;
            width: 100%;
            background-color: #06cbea;
            color: white;
            text-align: center;
            padding: 10px;
        }
    </style>
</head>

<body>
    <header>SLOT TIME TABLE</header>

    <h2>Saveetha Engineering College</h2>
    <h3>KHANISHK D N (212226230090)</h3>

    <table class="table table-bordered table-hover table-striped">
        <caption><b>CLASS TIME TABLE</b></caption>

        <tr class="bg-success">
            <th>Day/Time</th>
            <th>Monday</th>
            <th>Tuesday</th>
            <th>Wednesday</th>
            <th>Thursday</th>
            <th>Friday</th>
            <th>Saturday</th>
        </tr>

        <tr>
            <th>8 TO 10</th>
            <td>FWAD</td>
            <td>FREE SLOT</td>
            <td>FWAD</td>
            <td>FREE SLOT</td>
            <td>FWAD</td>
            <td>ML</td>
        </tr>

        <tr>
            <th>10 TO 12</th>
            <td>ML</td>
            <td>FWAD</td>
            <td colspan="2">ML</td>
            <td>PYTHON</td>
            <td>FWAD</td>
        </tr>

        <tr class="bg-success">
            <th>12 TO 1</th>
            <td colspan="6" align="center">LUNCH</td>
        </tr>

        <tr>
            <th>1 TO 3</th>
            <td>PYTHON</td>
            <td>PYTHON</td>
            <td>MENTOR</td>
            <td>FREE SLOT</td>
            <td>ML</td>
            <td>PYTHON</td>
        </tr>

        <tr>
            <th>3 TO 5</th>
            <td>FREE SLOT</td>
            <td>FREE SLOT</td>
            <td>FREE SLOT</td>
            <td>PYTHON</td>
            <td>FREE SLOT</td>
            <td>FREE SLOT</td>
        </tr>
    </table>

    <br>

    <h3>SUBJECT</h3>

    <table class="table table-bordered table-striped" style="width: 60%;">
        <tr class="bg-primary">
            <th>S.No</th>
            <th>Subject Code</th>
            <th>Subject Name</th>
        </tr>

        <tr>
            <td>1</td>
            <td>19AI414</td>
            <td>Fundamentals of Web Application Development (FWAD)</td>
        </tr>

        <tr>
            <td>2</td>
            <td>19A1301</td>
            <td>Python Programming</td>
        </tr>

        <tr>
            <td>3</td>
            <td>19AI410</td>
            <td>Introduction to Machine Learning (ML)</td>
        </tr>
    </table>

    <footer>
        Designed by KHANISHK D N - 212226230090
    </footer>
</body>
</html>
```


## OUTPUT:

<img width="1887" height="930" alt="Screenshot 2026-12-09 220202" src="https://github.com/user-attachments/assets/3a219d4c-fd6a-4366-9071-e27915bcb2b5" />



## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
