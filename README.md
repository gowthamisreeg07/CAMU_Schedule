# Ex08 CAMU Schedule using Bootstrap
## Date:12-12-2026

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
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Student Timetable</title>

    <link rel="stylesheet"
    href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">

    <style>
        body {
            background-color: #c0f7f9;
            font-family: Arial, sans-serif;
        }

        .navbar {
            background-color: #176b70;
            border: none;
            border-radius: 0;
        }

        .navbar-brand {
            color: rgb(226, 217, 217) !important;
            font-weight: bold;
        }

        h2 {
            color: #176b70;
            font-weight: bold;
            font-size: 22px;
        }

        .table {
            background-color: white;
            text-align: center;
        }

        th {
            text-align: center;
            padding: 12px !important;
        }

        td {
            padding: 12px !important;
        }

        .heading {
            background-color: #238b91;
            color: white;
        }

        .time {
            background-color: #d6eeee;
            color: 
            4#0f4c52;
            font-weight: bold;
            text-align: center;
        }

        .free {
            background-color: #ffe1df;
            color: #b23a36;
        }

        .lunch {
            background-color: #d8f0df;
            color: #287443;
            font-weight: bold;
        }

        .heading {
            background-color: #176b70 !important;
            color: white !important;
            font-weight: bold;
            text-align: center;
        }

        footer {
            background-color: #176b70;
            color: white;
            padding: 15px;
            margin-top: 25px;
        }
    </style>
</head>

<body>

    <!-- Navigation Bar -->
    <nav class="navbar navbar-inverse">
        <div class="container-fluid">
            <div class="navbar-header">
                <a class="navbar-brand" href="#">
                    MY COLLEGE TIMETABLE
                </a>
            </div>
        </div>
    </nav>

    <div class="container-fluid">

        <h2 class="text-center">
            WEEKLY TIME TABLE - NANDHINI S (26016907)
        </h2>

        <br>

        <!-- Timetable -->
        <div class="table-responsive">

            <table class="table table-bordered table-striped table-hover">

                <tr class="heading">
                    <th>DAY / TIME</th>
                    <th>MONDAY</th>
                    <th>TUESDAY</th>
                    <th>WEDNESDAY</th>
                    <th>THURSDAY</th>
                    <th>FRIDAY</th>
                    <th>SATURDAY</th>
                </tr>

                <tr>
                    <th class="time">8.00am TO 9.30am</th>
                    <td>FWAD</td>
                    <td>FWAD</td>
                    <td>DE</td>
                    <td>CDS</td>
                    <td>PP</td>
                    <td>DE</td>
                </tr>

                <tr>
                    <th class="time">9.45am TO 11.15am</th>
                    <td>PP</td>
                    <td class="free">FREE SLOT</td>
                    <td class="free">FREE SLOT</td>
                    <td class="free">FREE SLOT</td>
                    <td class="free">FREE SLOT</td>
                    <td>CAL</td>
                </tr>

                <tr>
                    <th class="time">11.30am TO 1.00pm</th>
                    <td colspan="6" class="lunch">
                        LUNCH / ECA-SCOFT-M
                    </td>
                </tr>

                <tr>
                    <th class="time">1.15pm TO 2.45pm</th>
                    <td class="free">FREE SLOT</td>
                    <td>CAL</td>
                    <td class="free">FREE SLOT</td>
                    <td class="free">FREE SLOT</td>
                    <td class="free">FREE SLOT</td>
                    <td>FWAD</td>
                </tr>

                <tr>
                    <th class="time">3.00pm TO 4.30pm</th>
                    <td>CA</td>
                    <td>PP</td>
                    <td>CA</td>
                    <td>BEEE</td>
                    <td class="free">FREE SLOT</td>
                                        <td class="free">FREE SLOT</td>

                </tr>

            </table>

        </div>

        <br>

        <!-- Subject Details -->
        <h2 class="text-center">SUBJECT DETAILS</h2>

        <div class="table-responsive">

            <table class="table table-bordered table-striped table-hover">

                <tr class="heading">
                    <th>S. NO.</th>
                    <th>SUBJECT CODE</th>
                    <th>SUBJECT NAME</th>
                </tr>

                <tr>
                    <td>1</td>
                    <td>19AI414</td>
                    <td>Fundamentals of Web Application Development (FWAD)</td>
                </tr>

                <tr>
                    <td>2</td>
                    <td>19EE302</td>
                    <td>DEGITAL ELECTRONIS(DE)</td>
                </tr>

                <tr>
                    <td>3</td>
                    <td>19MA211</td>
                    <td>CALCULUS AND MATRICES (CAL)</td>
                </tr>

                <tr>
                    <td>4</td>
                    <td>19CS305</td>
                    <td>Computer Architecture (CA)</td>
                </tr>

                <tr>
                    <td>5</td>
                    <td>19AI301</td>
                    <td>Python Programming (PP)</td>
                </tr>

                <tr>
                    <td>6</td>
                    <td>19EY708</td>
                    <td>Career Development Skills (CDS)</td>
                </tr>

                <tr>
                    <td>7</td>
                    <td>19EE408</td>
                    <td>BASIC ELECTRONIS AND ELECTRICAL ENGINEERING(BEEE)</td>
                </tr>

                
            </table>

        </div>

    </div>

    
    <!-- Footer -->
    <footer class="text-center">
        <p>Designed by Nandhini S</p>
        <p>B.Tech Information Technology | 26016907</p>
    </footer>

</body>
</html>

## OUTPUT:
<img width="1917" height="962" alt="image" src="https://github.com/user-attachments/assets/a8655594-0abe-42db-a632-97f007429959" />

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
