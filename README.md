# Ex.07 Restaurant Website
## Date:02/12/2026
## Ref no:26012354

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
Publish the website in the given URL.

## PROGRAM:
```
index.html

<!DOCTYPE html>
<html>
<head>
    <title>Foodie's Restaurant</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header>
        <h1>Foodie's Restaurant</h1>
        <p>Delicious Food, Happy Moments!</p>
    </header>

    <nav>
        <a href="#home">Home</a>
        <a href="#menu">Menu</a>
        <a href="#services">Services</a>
        <a href="#contact">Contact</a>
    </nav>

    <section id="home" class="home">
        <h2>Welcome to Foodie's Restaurant</h2>
        <p>Enjoy delicious and fresh food with your family!</p>
        <button onclick="showWelcome()">Explore More</button>
    </section>

    <section id="menu">
        <h2>Our Food Menu</h2>

        <div class="container">
            <div class="food">
                <img src="https://images.unsplash.com/photo-1513104890138-7c749659a591?w=400" alt="Pizza">
                <h3>Pizza</h3>
                <p>Cheesy and delicious pizza.</p>
                <button onclick="orderFood('Pizza')">Order Now</button>
            </div>

            <div class="food">
                <img src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd?w=400" alt="Burger">
                <h3>Burger</h3>
                <p>Fresh and tasty burger.</p>
                <button onclick="orderFood('Burger')">Order Now</button>
            </div>

            <div class="food">
                <img src="https://images.unsplash.com/photo-1551183053-bf91a1d81141?w=400" alt="Pasta">
                <h3>Pasta</h3>
                <p>Delicious Italian pasta.</p>
                <button onclick="orderFood('Pasta')">Order Now</button>
            </div>
        </div>
    </section>

    <section id="services">
        <h2>Our Services</h2>
        <p>Dine-in | Takeaway | Home Delivery</p>
    </section>

    <section id="contact">
        <h2>Contact Us</h2>
        <p>Email: foodies@gmail.com</p>
        <p>Phone: 9876543210</p>
    </section>

    <footer>
        <p>© 2026 Foodie's Restaurant. All Rights Reserved.</p>
    </footer>

    <script src="script.js"></script>
</body>
</html>



scripts.js

function showWelcome() {
    alert("Welcome to Foodie's Restaurant!");
}

function orderFood(item) {
    alert("Thank you! You selected " + item + ".");
}

style.css


body {
    margin: 0;
    font-family: Arial, sans-serif;
    background-color: #fff8f0;
    text-align: center;
}

header {
    background-color: #8b0000;
    color: white;
    padding: 25px;
}

nav {
    background-color: #333;
    padding: 15px;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 20px;
    font-weight: bold;
}

nav a:hover {
    color: orange;
}

section {
    padding: 30px;
}

.home {
    background-color: #ffe4c4;
    padding: 50px;
}

h2 {
    color: #8b0000;
}

.container {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 20px;
}

.food {
    background-color: white;
    width: 220px;
    padding: 15px;
    border-radius: 10px;
    box-shadow: 0 0 10px gray;
}

.food img {
    width: 200px;
    height: 140px;
    object-fit: cover;
    border-radius: 8px;
}

button {
    background-color: #8b0000;
    color: white;
    border: none;
    padding: 10px 20px;
    border-radius: 5px;
    cursor: pointer;
}

button:hover {
    background-color: orange;
}

#services {
    background-color: #ffe4c4;
}

footer {
    background-color: #8b0000;
    color: white;
    padding: 15px;
}



```

## OUTPUT:
<img width="1920" height="1080" alt="Screenshot 2026-12-02 210807" src="https://github.com/user-attachments/assets/59340583-6f04-4016-814a-140bdb5ae0ec" />
<img width="1920" height="1080" alt="Screenshot 2026-12-02 211324" src="https://github.com/user-attachments/assets/629766b9-634e-40fd-93a2-02346743323d" />


## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
