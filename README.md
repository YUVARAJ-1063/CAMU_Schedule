# Ex08 CAMU Schedule using Bootstrap
## Name: YUVARAJ C
## Ref.no:26012582
## Date:12/12/2026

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
<!DOCTYPE html>
<html>
<head>
    <title>CAMU Schedule</title>
    <meta name="viewport" content="width=device-width, initial-scale=1">

    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">

    <style>
        body {
            background: #f2f5fa;
        }

        h1 {
            text-align: center;
            color: #163b65;
            margin: 25px;
        }

        th {
            background-color: #163b65 !important;
            color: white !important;
            text-align: center;
        }

        td {
            text-align: center;
            vertical-align: middle;
        }

        footer {
            text-align: center;
            margin-top: 30px;
            padding: 15px;
            background: #163b65;
            color: white;
        }
    </style>
</head>

<body>

<div class="container mt-4">

    <h1>CAMU STUDENT SCHEDULE</h1>

    <h4 class="text-center mb-4">Weekly Timetable</h4>

    <div class="table-responsive">
        <table class="table table-bordered table-striped table-hover">

            <thead>
                <tr>
                    <th>Day</th>
                    <th>9:00 - 10:00</th>
                    <th>10:00 - 11:00</th>
                    <th>11:00 - 12:00</th>
                    <th>12:00 - 1:00</th>
                    <th>1:00 - 2:00</th>
                    <th>2:00 - 3:00</th>
                </tr>
            </thead>

            <tbody>
                <tr>
                    <td>Monday</td>
                    <td>Python</td>
                    <td>HTML</td>
                    <td>JavaScript</td>
                    <td rowspan="5" class="table-warning">Lunch Break</td>
                    <td>Bootstrap</td>
                    <td>Lab</td>
                </tr>

                <tr>
                    <td>Tuesday</td>
                    <td>Java</td>
                    <td>Python</td>
                    <td>CSS</td>
                    <td>Lab</td>
                    <td>English</td>
                </tr>

                <tr>
                    <td>Wednesday</td>
                    <td>HTML</td>
                    <td>JavaScript</td>
                    <td>Python</td>
                    <td>Bootstrap</td>
                    <td>Lab</td>
                </tr>

                <tr>
                    <td>Thursday</td>
                    <td>CSS</td>
                    <td>Java</td>
                    <td>Python</td>
                    <td>English</td>
                    <td>Lab</td>
                </tr>

                <tr>
                    <td>Friday</td>
                    <td>Bootstrap</td>
                    <td>HTML</td>
                    <td>JavaScript</td>
                    <td>Python</td>
                    <td>Sports</td>
                </tr>
            </tbody>

        </table>
    </div>

</div>

<footer>
    © 2026 CAMU Schedule | All Rights Reserved
</footer>

</body>
</html>
```
## OUTPUT:
![alt text](<Screenshot 2026-12-13 150848.png>)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
