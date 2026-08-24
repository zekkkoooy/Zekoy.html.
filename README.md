<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Restaurant Menu | My Portfolio</title>
</head>

<body>

    <!-- HEADER -->
    <header>
        <h1>🍽️ My Restaurant</h1>
        <p>Delicious Food Made With Love</p>

        <nav>
            <a href="#home">Home</a> |
            <a href="#menu">Menu</a> |
            <a href="#about">About</a> |
            <a href="#contact">Contact</a>
        </nav>
    </header>

    <hr>

    <!-- HOME -->
    <section id="home">
        <h2>Welcome to My Restaurant</h2>

        <p>
            Welcome to our restaurant! We serve delicious and affordable
            meals that are perfect for family, friends, and everyone who
            loves good food.
        </p>

        <p>
            Explore our menu and discover your next favorite meal.
        </p>

        <a href="#menu">View Our Menu</a>
    </section>

    <hr>

    <!-- MENU -->
    <section id="menu">
        <h2>Our Menu</h2>

        <!-- MAIN DISHES -->
        <h3>🍔 Main Dishes</h3>

        <table border="1">
            <tr>
                <th>Food</th>
                <th>Description</th>
                <th>Price</th>
            </tr>

            <tr>
                <td>Classic Burger</td>
                <td>Beef patty with cheese, lettuce, and tomato</td>
                <td>₱120</td>
            </tr>

            <tr>
                <td>Chicken Burger</td>
                <td>Crispy chicken with fresh vegetables</td>
                <td>₱130</td>
            </tr>

            <tr>
                <td>Chicken Rice Meal</td>
                <td>Grilled chicken served with steamed rice</td>
                <td>₱150</td>
            </tr>

            <tr>
                <td>Spaghetti</td>
                <td>Classic spaghetti with tomato sauce and cheese</td>
                <td>₱100</td>
            </tr>
        </table>

        <br>

        <!-- SNACKS -->
        <h3>🍟 Snacks</h3>

        <table border="1">
            <tr>
                <th>Snack</th>
                <th>Description</th>
                <th>Price</th>
            </tr>

            <tr>
                <td>French Fries</td>
                <td>Crispy golden fries</td>
                <td>₱70</td>
            </tr>

            <tr>
                <td>Chicken Nuggets</td>
                <td>Crispy chicken nuggets with dip</td>
                <td>₱90</td>
            </tr>

            <tr>
                <td>Onion Rings</td>
                <td>Crispy fried onion rings</td>
                <td>₱80</td>
            </tr>
        </table>

        <br>

        <!-- DRINKS -->
        <h3>🥤 Drinks</h3>

        <table border="1">
            <tr>
                <th>Drink</th>
                <th>Size</th>
                <th>Price</th>
            </tr>

            <tr>
                <td>Iced Tea</td>
                <td>Regular</td>
                <td>₱50</td>
            </tr>

            <tr>
                <td>Soft Drink</td>
                <td>Regular</td>
                <td>₱50</td>
            </tr>

            <tr>
                <td>Lemonade</td>
                <td>Regular</td>
                <td>₱60</td>
            </tr>

            <tr>
                <td>Milkshake</td>
                <td>Large</td>
                <td>₱100</td>
            </tr>
        </table>

        <br>

        <!-- DESSERTS -->
        <h3>🍰 Desserts</h3>

        <table border="1">
            <tr>
                <th>Dessert</th>
                <th>Description</th>
                <th>Price</th>
            </tr>

            <tr>
                <td>Chocolate Cake</td>
                <td>Soft chocolate cake with chocolate topping</td>
                <td>₱90</td>
            </tr>

            <tr>
                <td>Ice Cream</td>
                <td>Two scoops of your favorite flavor</td>
                <td>₱70</td>
            </tr>

            <tr>
                <td>Cheesecake</td>
                <td>Creamy cheesecake with a sweet topping</td>
                <td>₱100</td>
            </tr>
        </table>
    </section>

    <hr>

    <!-- SPECIAL OFFERS -->
    <section>
        <h2>🔥 Special Offers</h2>

        <ul>
            <li>🍔 Burger + Fries + Drink — ₱200</li>
            <li>🍗 Chicken Meal + Drink — ₱180</li>
            <li>🍝 Spaghetti + Drink — ₱140</li>
            <li>🍰 Dessert + Drink — ₱120</li>
        </ul>
    </section>

    <hr>

    <!-- ORDER FORM -->
    <section>
        <h2>📝 Place an Order</h2>

        <form>

            <label for="name">Full Name:</label><br>
            <input type="text" id="name" name="name"
                   placeholder="Enter your name">
            <br><br>

            <label for="food">Choose Your Food:</label><br>

            <select id="food" name="food">
                <option>Classic Burger</option>
                <option>Chicken Burger</option>
                <option>Chicken Rice Meal</option>
                <option>Spaghetti</option>
                <option>French Fries</option>
                <option>Chicken Nuggets</option>
                <option>Ice Cream</option>
            </select>

            <br><br>

            <label for="quantity">Quantity:</label><br>
            <input type="number" id="quantity" name="quantity"
                   min="1" value="1">

            <br><br>

            <label for="notes">Special Requests:</label><br>
            <textarea id="notes" name="notes"
                      rows="4" cols="40"
                      placeholder="Any special requests?"></textarea>

            <br><br>

            <input type="submit" value="Place Order">

        </form>
    </section>

    <hr>

    <!-- ABOUT -->
    <section id="about">
        <h2>About Our Restaurant</h2>

        <p>
            Our restaurant was created with the goal of serving delicious,
            affordable, and satisfying food to our customers.
        </p>

        <p>
            We believe that good food brings people together.
        </p>

        <h3>Why Choose Us?</h3>

        <ul>
            <li>Fresh ingredients</li>
            <li>Affordable prices</li>
            <li>Friendly service</li>
            <li>Wide variety of food</li>
            <li>Comfortable dining experience</li>
        </ul>
    </section>

    <hr>

    <!-- CONTACT -->
    <section id="contact">
        <h2>📞 Contact Us</h2>

        <p><strong>Phone:</strong> 0912-345-6789</p>

        <p><strong>Email:</strong> myrestaurant@example.com</p>

        <p><strong>Address:</strong> Your City, Philippines</p>

        <h3>Opening Hours</h3>

        <table border="1">
            <tr>
                <th>Day</th>
                <th>Opening Hours</th>
            </tr>

            <tr>
                <td>Monday - Friday</td>
                <td>9:00 AM - 9:00 PM</td>
            </tr>

            <tr>
                <td>Saturday</td>
                <td>10:00 AM - 10:00 PM</td>
            </tr>

            <tr>
                <td>Sunday</td>
                <td>10:00 AM - 8:00 PM</td>
            </tr>
        </table>
    </section>

    <hr>

    <!-- FOOTER -->
    <footer>
        <p>
            &copy; 2026 My Restaurant. All Rights Reserved.
        </p>

        <p>
            Created as a portfolio project using HTML.
        </p>
    </footer>

</body>

</html>
