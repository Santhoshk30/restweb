# Ex.05 Complex Problem: Restaurant Website
## Date:02-12-2026

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in Localhost.

## PROGRAM:
```
HOME
<html>
<head>
   
    <title>Pandian Vilas-Home</title>
</head>
<style> 
    body
    {
        background-image: url("Pandian.jpeg");
        background-size: 100% 400px;
        background-repeat: no-repeat;
        background-size: cover;
    }  
.navbar {
    background-color: beige;
    text-align: right;
    padding: 15px;
}
.navbar a {
    color: brown;
    margin: 15px;
}
</style>
<body>
       <div class="navbar">
        <a href="restaurant.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ABOUT US</a>
        <a href="contact.html">CONTACT</a>
    </div>
    <div class="heading">   
    <h1>PANDIAN VILAS</h1>
    <h2>Welcome to Our Restaurant</h2>
    <p>Authenticated Taste| Traditional Flavors </p>
    </div>
    <div class="gallery">
        <div class="interior">
            <img src="interior1.jpeg">
        </div>
        <div class="interior">
            <img src="interior2.jpeg">
        </div>
    </div>  
    <div class="footer">
        &copy; Santhosh K - 26016599
    </div>
</body>
<style>
    .heading
    {
        text-align: left;
        background-color: saddlebrown;
        padding:10px;
        margin-right:65%;
        width: 20%;
        
    }
    h1
    {
        text-align: left;
        color: ivory;;
        font-size: 40px;
        font-family: 'georgia, serif' ;
    }
    h2
    {
        text-align: left;
        color: peachpuff;
        font-size: 30px;
        font-family: 'Trebuchet MS', serif ;
    }
</style>
<style>
    .gallery
    {
        text-align: center;
    }
    .interior{
        background-color: beige;
        width: 300px;
        padding: 15px;
        margin: 20px;
        display: inline-block;
    }
    .interior img{
        width: 300px;
        height: 200px;
    }
</style>
<style>
    body
    {
        margin: 0;
        min-height: 100vh;
        display: flex;
        flex-direction: column;
    }
        .footer
    {
        text-align: center;
        background-color: grey;
        color: black;
        padding: 10px;
        font-size: 14px;
        margin-top: auto;
        width: 100%;
        box-sizing: border-box;
    }
</style>
</html>

MENU
<html>
<head>
    <title>Pandian Vilas-Menu</title>
</head>
<style> 
    body
    {
        background-image: url("Pandian.jpeg");
        background-size: 100% 400px;
        background-repeat: no-repeat;
        background-size: cover;
    }
body {
    background-color: brown;
    font-family: Arial;
}
.navbar {
    background-color: beige;
    text-align: right;
    padding: 15px;
}
.navbar a {
    color: brown;
    margin: 15px;
}
h1 {
    color: gold;
    font-size: 45px;
}
.menu {
    text-align: center;
}
.food {
    background-color: beige;
    width: 160px;
    padding: 10px;
    margin: 10px;
    display: inline-block;
    text-align: center;
}
.food img {
    width: 150px;
    height: 150px;
}
.food h2 {
    color: brown;
}
    {
        margin: 0;
        min-height: 100vh;
        display:flex;
        flex-direction:column;
    }
  .footer
    {
        text-align: center;
        background-color: grey;
        color: black;
        padding: 10px;
        font-size: 14px;
        margin-top: auto;
        width: 100%;
        box-sizing: border-box;
    }
</style>
<body>
    <div class="navbar">
        <a href="restaurant.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ABOUT US</a>
        <a href="contact.html">CONTACT</a>
    </div>
    <h1>OUR MENU</h1>
    <div class="menu">
        <div class="food">
            <img src="chickenbiriyani.jpeg">
            <h2>Chicken Biriyani</h2>
            <p>Rs. 180</p>
        </div>
        <div class="food">
            <img src="parota.jpeg">
            <h2>Parotta</h2>
            <p>Rs. 40</p>
        </div>
        <div class="food">
            <img src="muttonbiriyani.jpeg">
            <h2>Mutton Biriyani</h2>
            <p>Rs. 250</p>
        </div>
        <div class="food">
            <img src="dosa.jpeg">
            <h2>Dosa</h2>
            <p>Rs. 50</p>
        </div>
        <div class="food">
            <img src="idly.jpeg">
            <h2>Idly</h2>
            <p>Rs. 30</p>
        </div>
        <div class="food">
            <img src="pepper.jpeg">
            <h2>Pepper Chicken</h2>
            <p>Rs. 160</p>
        </div>
    </div>
    <div class="footer">
        &copy; Santhosh K - 26016599
    </div>
</body>
</html>

ADMIN

<html>
<head>
    <title>Pandian Vilas - Administration</title>
    <style>
    body
    {
        background-image: url("Pandian.jpeg");
        background-size: 100% 400px;
        background-repeat: no-repeat;
        background-size: cover;
    }
        .navbar {
            background-color: beige;
            text-align: right;
            padding: 15px;
        }
        .navbar a {
            color: brown;
            margin: 15px;
        }
        h1 {
            color: lightblue;
            font-size: 55px;
            margin-left: 25px;
        }
        .team {
            text-align: center;
        }
        .person {
            background-color: beige;
            width: 220px;
            padding: 15px;
            margin: 10px;
            display: inline-block;
            text-align: center;
            border: 2px solid goldenrod;
        }
        .person img {
            width: 180px;
            height: 180px;
            border-radius: 100px;
        }
        .person h2 {
            color: brown;
        }
        .person p {
            color: black;
        }
        .footer {
            background-color: grey;
            text-align: center;
            padding: 10px;
        }
    </style>
</head>
<body>
    <div class="navbar">
        <a href="restaurant.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ABOUT US</a>
        <a href="contact.html">CONTACT</a>
    </div>
    <h1>ADMINISTRATION TEAM</h1>
    <div class="team">
        <div class="person">
            <img src="me.jpeg">
            <h2>Santhosh K</h2>
            <p>owner</p>
        </div>
        <div class="person">
            <img src="messi.jpeg">
            <h2>Lionel Messi</h2>
            <p>Chief Executive Officer</p>
        </div>
        <div class="person">
            <img src="Thala.jpeg">
            <h2>MS Dhoni</h2>
            <p>Operations Manager</p>
        </div>
        <div class="person">
            <img src="chris.jpeg">
            <h2>Chris Hemsworth</h2>
            <p>Managing Director</p>
        </div>
    </div>
    <div class="footer">
        &copy; Santhosh K - 26016599
    </div>
</body>
</html>

CONTACT
<html>
<head>
    <title>Pandian Vilas - Contact</title>
    <style>
        body {
            margin: 0;
            background-image: url("Pandian.jpeg");
            background-size: cover;
            background-repeat: no-repeat;
            font-family: Georgia;
            color: white;
        }
        .navbar {
            background-color: beige;
            text-align: right;
            padding: 15px;
        }
        .navbar a {
            color: brown;
            margin: 15px;
        }
        h1 {
            color: lightblue;
            font-size: 55px;
            margin-left: 30px;
        }
        .contact {
            margin-left: 70px;
            margin-top: 30px;
        }
        .contact h2 {
            color: gold;
            font-size: 25px;
        }
        .contact p {
            color: white;
            font-size: 18px;
        }
        .footer {
            background-color: grey;
            color: black;
            text-align: center;
            padding: 10px;
            margin-top: 50px;
        }
    </style>
</head>
<body>
  <div class="navbar">
        <a href="restaurant.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ABOUT US</a>
        <a href="contact.html">CONTACT</a>
    </div>
    <h1>CONTACT</h1>
    <div class="contact">
        <h2>Visit us at:</h2>
        <p>
            Pandian Vilas<br>
            Kovil veethi,<br>
            Madurai,<br>
            Tamil Nadu, India
        </p>
        <h2>Phone:</h2>
        <p>+91 98765 43210</p>
        <h2>EMAIL ID:</h2>
        <p>pandianvilas@gmail.com</p>
    </div>
    <div class="footer">
        &copy; Santhosh K - 26016599
    </div>
</body>
</html>


## OUTPUT:
![alt text](<sandy/myapp/static/Screenshot (47).png>)
![alt text](<sandy/myapp/static/Screenshot (48).png>)
![alt text](<sandy/myapp/static/Screenshot (49).png>)
![alt text](<sandy/myapp/static/Screenshot (50).png>)

## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
