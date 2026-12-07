# Ex.06 Complex Problem: Restaurant Website
## Date:07.12.2026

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
home.html

<html>
<head>
    <title>Pearlcity Restaurant</title>
    <link rel="stylesheet" href="style.css">
</head>

<body>

    <div class="container">

        <nav>
            <a href="#">HOME</a>
            <a href="#menu">MENU</a>
            <a href="#about">ABOUT</a>
            <a href="#contact">CONTACT</a>
        </nav>

        <div class="content">

            <h1>PEARLCITY</h1>
            <h2>RESTAURANT</h2>

            <h3>Authentic Taste of Tamil Nadu!</h3>

            <p class="slogan">
                "Every meal tells a story of tradition and taste."
            </p>

            <p class="description">
                Experience the authentic flavours of South India.
                Enjoy traditional dosa, idli, sambar, meals
                and delicious biryani made with love.
            </p>

            <div class="images">
                <img src="https://images.unsplash.com/photo-1630383249896-424e482df921?w=700"
                alt="South Indian food">

                <img src="https://images.unsplash.com/photo-1552566626-52f8b828add9?w=700"
                alt="Restaurant interior">
            </div>

        </div>

        <footer>
            © PEARLCITY RESTAURANT - All Rights Reserved
        </footer>

    </div>

</body>
</html>

home.css

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
}

.container {
    min-height: 100vh;
    background-image: linear-gradient(
        rgba(0,0,0,0.55),
        rgba(0,0,0,0.55)
    ),
    url("https://images.unsplash.com/photo-1547592180-85f173990554?w=1600");

    background-size: cover;
    background-position: center;
    color: white;
}

/* Navigation bar */

nav {
    background-color: white;
    width: 45%;
    margin-left: auto;
    padding: 20px;
    display: flex;
    justify-content: space-around;
}

nav a {
    color: #800000;
    font-size: 16px;
    font-weight: bold;
}

/* Main content */

.content {
    padding: 25px;
}

h1 {
    font-size: 75px;
    color: #ffd700;
    letter-spacing: 5px;
}

h2 {
    font-size: 45px;
    color: white;
}

h3 {
    font-size: 30px;
    margin-top: 10px;
    color: #ffd700;
}

.slogan {
    text-align: center;
    font-size: 22px;
    font-style: italic;
    margin: 25px;
}

.description {
    text-align: center;
    font-size: 19px;
    margin: 20px;
}

/* Images */

.images {
    display: flex;
    justify-content: space-around;
    margin-top: 30px;
    gap: 30px;
}

.images img {
    width: 45%;
    height: 300px;
    object-fit: cover;
    border: 3px solid white;
}

/* Footer */

footer {
    background-color: white;
    color: black;
    text-align: center;
    padding: 10px;
    margin-top: 30px;
}

menu.html

<html>
<head>
    <title>Pearlcity Restaurant - Menu</title>
    <link rel="stylesheet" href="menu.css">
</head>

<body>

    <div class="container">

        <nav>
            <a href="home.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="home.html#about">ABOUT</a>
            <a href="home.html#contact">CONTACT</a>
        </nav>

        <h1>MENU</h1>

        <div class="menu">

            <div class="food">
                <img src="white rice.jpg">
                <h2>White Rice</h2>
                <p>Rs. 60</p>
            </div>

            <div class="food">
                <img src="parrota.jpg">
                <h2>parotta</h2>
                <p>Rs. 20</p>
            </div>

            <div class="food">
                <img src="chicken biriyani.jpg">
                <h2>Chicken biriyani</h2>
                <p>Rs. 120</p>
            </div>

            <div class="food">
                <img src="mutton biriyani.webp">
                <h2>mutton biriyani</h2>
                <p>Rs. 150</p>
            </div>

            <div class="food">
                <img src="One-Pot-Sambar-1.jpg">
                <h2>sambar</h2>
                <p>Rs. 20</p>
            </div>

           

        </div>

        <footer>
            © PEARLCITY RESTAURANT
        </footer>

    </div>

</body>
</html>

menu.css

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Georgia, serif;
}

/* Background */

.container {
    min-height: 100vh;

    background-image:
    linear-gradient(rgba(0,0,0,0.35),
    rgba(0,0,0,0.35)),
    url("background.jpg");

    background-size: cover;
    background-position: center;
    background-attachment: fixed;

    padding: 15px;
}

/* Navigation */

nav {
    background-color: aliceblue;
    width: 40%;
    margin-left: auto;
    padding: 18px;

    display: flex;
    justify-content: space-around;
}

nav a {
    color: #4b1c1c;
    font-size: 17px;
}

/* Heading */

h1 {
    color: lightcyan;
    font-size: 100px;
    margin-top: 25px;
    margin-bottom: 70px;
    margin-left: 25px;
    letter-spacing: 5px;
}

/* Menu cards */

.menu {
    display: flex;
    gap: 12px;
    padding: 10px 10px 20px;
}

.food {
    background-color: #fff8dc;

    min-width: 180px;
    width: 180px;
    height: 310px;

    text-align: center;
    padding: 15px;

    border-radius: 12px;
}

.food img {
    width: 100%;
    height: 190px;
   
    border-radius: 10px;
}

.food h2 {
    font-size: 19px;
    margin-top: 12px;
    color: #4b1600;
}

.food p {
    margin-top: 15px;
    font-size: 16px;
}

/* Footer */

footer {
    background-color: rgb(219, 11, 11);
    color: black;
    text-align: center;
    padding: 8px;
    margin-top: 100px;
}

contact.html
<html>

<head>
    <title>Pearlcity Restaurant - Contact</title>
    <link rel="stylesheet" href="contact.css">
</head>

<body>

    <div class="container">

        <nav>
            <a href="home.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="#">ADMIN</a>
            <a href="contact.html">CONTACT</a>
        </nav>

        <h1>CONTACT</h1>

        <div class="details">

            <h2>Visit us at:</h2>

            <p>
                Pearlcity Restaurant<br>
                pallivasal street,<br>
                Thoothukudi,<br>
                Tamil Nadu, India.
            </p>

            <h2>Phone:</h2>

            <p>+91 XXXXXXXXXX</p>

            <h2>Email ID:</h2>

            <p>pearlcityrestaurant@gmail.com</p>

            <h2>Opening Hours:</h2>

            <p>
                Monday - Sunday<br>
                7:00 AM - 10:00 PM
            </p>

        </div>

        <footer>
            © PEARLCITY RESTAURANT - All Rights Reserved
        </footer>

    </div>

</body>
</html>

contact.css

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Georgia, serif;
}

/* Background */

.container {
    min-height: 100vh;

    background-image:
    linear-gradient(rgba(0,0,0,0.35),
    rgba(0,0,0,0.35)),
    url("background.jpg");

    background-size: cover;
    background-position: center;

    color: white;
    padding: 15px;
}

/* Navigation */

nav {
    background-color: rgb(185, 44, 8);
    width: 40%;
    margin-left: auto;
    padding: 18px;

    display: flex;
    justify-content: space-around;
}

nav a {
    color: #4b1c1c;
    font-size: 17px;
}

/* Contact Heading */

h1 {
    color: rgb(191, 31, 7);
    font-size: 90px;
    margin-top: 20px;
    margin-left: 25px;
    margin-bottom: 35px;
    letter-spacing: 4px;
}

/* Contact Details */

.details {
    margin-left: 70px;
    margin-top: 20px;
}

.details h2 {
    font-size: 30px;
    margin-top: 35px;
    margin-bottom: 20px;
}

.details p {
    font-size: 17px;
    line-height: 1.5;
}

/* Footer */

footer {
    background-color: gray;
    color: black;
    text-align: center;
    padding: 8px;
    margin-top: 70px;
}

admin.html


<html>

<head>
    <title>Pearlcity Restaurant - Admin</title>
    <link rel="stylesheet" href="admin.css">
</head>

<body>

    <div class="container">

        <nav>
            <a href="home.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="admin.html">ADMIN</a>
            <a href="contact.html">CONTACT</a>
        </nav>

        <h1>ADMINISTRATION TEAM</h1>

        <div class="team">

            <div class="member">
                <img src="doom.jpg">
                <h2>Restaurant Owner</h2>
                <p>Founder & CEO</p>
            </div>

            <div class="member">
                <img src="spiderman weeb.jpg">
                <h2>spiderman</h2>
                <p>General Manager</p>
            </div>

            <div class="member">
                <img src="thor.webp">
                <h2>thor</h2>
                <p>Head Chef</p>
            </div>

            <div class="member">
                <img src="captain.jpg">
                <h2>steve rogers</h2>
                <p>Kitchen Manager</p>
            </div>

            <div class="member">
                <img src="superman.jpg" >
                <h2>superman</h2>
                <p>Billing Manager</p>
            </div>

            <div class="member">
                <img src="batman.jpg">
                <h2>batman</h2>
                <p>Customer Service Manager</p>
            </div>

        </div>

        <footer>
            © PEARLCITY RESTAURANT - All Rights Reserved
        </footer>

    </div>

</body>
</html>

admin.css

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Georgia, serif;
}

/* Background */

.container {
    min-height: 100vh;

    background-image:
    linear-gradient(rgba(0,0,0,0.30),
    rgba(0,0,0,0.30)),
    url("luffy/luffyapp/static/background.jpg");

    background-size: cover;
    background-position: center;
    background-attachment: fixed;

    padding: 15px;
}

/* Navigation */

nav {
    background-color: aliceblue;
    width: 40%;
    margin-left: auto;
    padding: 18px;

    display: flex;
    justify-content: space-around;
}

nav a {
    color: #4b1c1c;
    font-size: 17px;
}

/* Main Heading */

h1 {
    color: lightcyan;
    font-size: 65px;
    margin-top: 25px;
    margin-bottom: 70px;
    margin-left: 20px;
    letter-spacing: 3px;
}

/* Team Cards */

.team {
    display: flex;
    justify-content: space-around;
    gap: 12px;
    padding: 10px;
}

.member {
    background-color: #fff8dc;

    width: 16%;
    min-height: 350px;

    text-align: center;
    padding: 18px 10px;

    border-radius: 12px;
}

.member img {
    width: 180px;
    height: 220px;

    object-fit: cover;
    border-radius: 50%;
}

.member h2 {
    font-size: 19px;
    margin-top: 15px;
    color: #4b1600;
}

.member p {
    font-size: 15px;
    margin-top: 15px;
}

/* Footer */

footer {
    background-color: rgb(134, 31, 31);
    color: black;
    text-align: center;
    padding: 8px;
    margin-top: 50px;
}

/* Mobile View */

@media (max-width: 900px) {
    .team {
        flex-wrap: wrap;
    }

    .member {
        width: 30%;
    }

    h1 {
        font-size: 40px;
    }
}

@media (max-width: 600px) {
    .member {
        width: 90%;
    }

    nav {
        width: 100%;
    }
}


```

## OUTPUT:
![alt text](image.png)
![alt text](image-1.png)
![alt text](image-2.png)
![alt text](image-3.png)

## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
