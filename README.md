# Ex08 CAMU Schedule using Bootstrap
## Date:05-12-2026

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
```html

<!DOCTYPE html>
<html>
<head>
    <title>CAMU Schedule</title>
    <meta name="viewport" content="width=device-width, initial-scale=1">

    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css" rel="stylesheet">
</head>

<body class="bg-light">

    <nav class="navbar navbar-dark bg-primary">
        <div class="container">
            <span class="navbar-brand">CAMU Schedule</span>
        </div>
    </nav>

    <div class="container mt-5">

        <h2 class="text-center text-primary">Class Timetable</h2>
        <p class="text-center text-secondary">Thursday Schedule</p>

        <div class="table-responsive">

            <table class="table table-bordered table-striped table-hover text-center">

                <thead class="table-primary">
                    <tr>
                        <th>Slot</th>
                        <th>Time</th>
                        <th>Subject</th>
                    </tr>
                </thead>

                <tbody>
                    <tr>
                        <td>1</td>
                        <td>8:00 AM - 9:30 AM</td>
                        <td>Engineering Design and Modelling</td>
                    </tr>

                    <tr>
                        <td>2</td>
                        <td>9:45 AM - 11:15 AM</td>
                        <td>Python Programming</td>
                    </tr>

                    <tr>
                        <td>3</td>
                        <td>1:15 PM - 2:45 PM</td>
                        <td>Free Slot</td>
                    </tr>

                    <tr>
                        <td>4</td>
                        <td>3:00 PM - 4:30 PM</td>
                        <td>Fundamentals of Web Application Development</td>
                    </tr>
                </tbody>

            </table>

        </div>

        <footer class="bg-primary text-white text-center p-3 mt-4 rounded">
            Designed by Mekana A. | CSE
        </footer>

    </div>

</body>
</html>
```


## OUTPUT:
![CAMU Schedule](camutimetale.png)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
