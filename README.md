<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Yumna Stores</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <h1>Yumna Stores</h1>
        <nav>
            <ul>
                <li><a href="#home">Home</a></li>
                <li><a href="#products">Products</a></li>
                <li><a href="#contact">Contact</a></li>
                <li><a href="#cart">Cart (<span id="cart-count">0</span>)</a></li>
            </ul>
        </nav>
    </header>

    <section id="home">
        <h2>Welcome to Yumna Stores!</h2>
        <p>Your one-stop shop for quality products.</p>
    </section>

    <section id="products">
        <h2>Products</h2>
        <div class="product-list" id="product-list">
            <!-- Products will be added here dynamically -->
        </div>
    </section>

    <section id="cart">
        <h2>Your Cart</h2>
        <ul id="cart-items"></ul>
        <p>Total: $<span id="total-price">0</span></p>
    </section>

    <section id="contact">
        <h2>Contact Us</h2>
        <p>Email: support@yumnastores.com</p>
        <p>Phone: +1234567890</p>
    </section>

    <script src="script.js"></script>
</body>
</html>
body {
    font-family: Arial, sans-serif;
    margin: 0;
    padding: 0;
}

header {
    background-color: #2c3e50;
    color: white;
    padding: 20px;
    text-align: center;
}

header nav ul {
    list-style: none;
    padding: 0;
    display: flex;
    justify-content: center;
    gap: 20px;
}

header nav ul li a {
    color: white;
    text-decoration: none;
}

section {
    padding: 40px 20px;
    text-align: center;
}

.product-list {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 20px;
}

.product {
    border: 1px solid #ddd;
    padding: 20px;
    width: 200px;
    border-radius: 10px;
}

.product img {
    width: 100%;
    border-radius: 10px;
}

button {
    padding: 10px 20px;
    margin-top: 10px;
    background-color: #27ae60;
    color: white;
    border: none;
    cursor: pointer;
    border-radius: 5px;
}

button:hover {
    background-color: #2ecc71;
}
const products = [
    { id: 1, name: "Laptop", price: 500, image: "https://via.placeholder.com/200" },
    { id: 2, name: "Smartphone", price: 300, image: "https://via.placeholder.com/200" },
    { id: 3, name: "Headphones", price: 50, image: "https://via.placeholder.com/200" },
    { id: 4, name: "Watch", price: 100, image: "https://via.placeholder.com/200" }
];

let cart = [];

const productList = document.getElementById("product-list");
const cartItems = document.getElementById("cart-items");
const cartCount = document.getElementById("cart-count");
const totalPrice = document.getElementById("total-price");

// Display products
products.forEach(product => {
    const div = document.createElement("div");
    div.classList.add("product");
    div.innerHTML = `
        <img src="${product.image}" alt="${product.name}">
        <h3>${product.name}</h3>
        <p>$${product.price}</p>
        <button onclick="addToCart(${product.id})">Add to Cart</button>
    `;
    productList.appendChild(div);
});

// Add to cart function
function addToCart(id) {
    const product = products.find(p => p.id === id);
    cart.push(product);
    updateCart();
}

// Update cart
function updateCart() {
    cartItems.innerHTML = "";
    let total = 0;
    cart.forEach((item, index) => {
        const li = document.createElement("li");
        li.textContent = `${item.name} - $${item.price}`;
        cartItems.appendChild(li);
        total += item.price;
    });
    cartCount.textContent = cart.length;
    totalPrice.textContent = total;
}

