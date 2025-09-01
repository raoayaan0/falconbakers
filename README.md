<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>FALCON BAKERS</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: 'Poppins', sans-serif;
    }

    body {
      background-color: #fff8f0;
      color: #333;
    }

    header {
      background: #ff6f61;
      color: white;
      padding: 15px 20px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      position: relative;
    }

    header h1 {
      font-size: 24px;
    }

    nav ul {
      list-style: none;
      display: flex;
      gap: 20px;
    }

    nav ul li a {
      color: white;
      text-decoration: none;
      font-weight: bold;
      transition: 0.3s;
    }

    nav ul li a:hover {
      color: #ffe0d6;
    }

    /* Hamburger Menu Button */
    .menu-toggle {
      display: none;
      flex-direction: column;
      cursor: pointer;
    }
    .menu-toggle span {
      width: 25px;
      height: 3px;
      background: white;
      margin: 4px 0;
      transition: 0.3s;
    }

    /* Hero Section */
    .hero {
      background: url('https://images.unsplash.com/photo-1600891964599-f61ba0e24092?ixlib=rb-4.0.3&auto=format&fit=crop&w=1600&q=80') no-repeat center center/cover;
      height: 80vh;
      display: flex;
      align-items: center;
      justify-content: center;
      color: white;
      text-align: center;
      padding: 0 15px;
    }

    .hero h2 {
      font-size: clamp(28px, 6vw, 50px);
      background: rgba(0,0,0,0.5);
      padding: 20px;
      border-radius: 10px;
    }

    /* Products */
    .products {
      padding: 50px 20px;
      text-align: center;
    }

    .products h2 {
      font-size: 32px;
      margin-bottom: 30px;
      color: #ff6f61;
    }

    .product-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
    }

    .product {
      background: white;
      padding: 20px;
      border-radius: 10px;
      box-shadow: 0 4px 6px rgba(0,0,0,0.1);
      transition: transform 0.3s;
    }

    .product:hover {
      transform: scale(1.05);
    }

    .product img {
      width: 100%;
      border-radius: 10px;
    }

    .product h3 {
      margin: 15px 0;
    }

    /* Order Section */
    .order {
      background: #fff0eb;
      padding: 50px 20px;
      text-align: center;
    }

    .order h2 {
      font-size: 32px;
      color: #ff6f61;
      margin-bottom: 20px;
    }

    .order-step {
      max-width: 500px;
      margin: auto;
      background: white;
      padding: 25px;
      border-radius: 12px;
      box-shadow: 0 4px 8px rgba(0,0,0,0.1);
      text-align: left;
    }

    .order-step h3 {
      margin-bottom: 15px;
      color: #ff6f61;
    }

    .order-step label {
      display: block;
      margin-bottom: 8px;
      font-size: 16px;
      font-weight: 500;
    }

    .order-step input {
      width: 100%;
      padding: 10px;
      margin-bottom: 15px;
      border: 1px solid #ddd;
      border-radius: 8px;
      font-size: 15px;
    }

    .order-step button {
      margin-top: 10px;
      width: 48%;
      padding: 12px;
      border: none;
      background: #ff6f61;
      color: white;
      border-radius: 8px;
      cursor: pointer;
      font-size: 16px;
      transition: 0.3s;
    }

    .order-step button:hover {
      background: #e85c50;
    }

    .order-step .btn-row {
      display: flex;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 10px;
    }

    .hidden {
      display: none;
    }

    /* Contact */
    .contact {
      background: #fff0eb;
      padding: 50px 20px;
      text-align: center;
    }

    .contact h2 {
      font-size: 32px;
      color: #ff6f61;
      margin-bottom: 20px;
    }

    form {
      max-width: 500px;
      margin: auto;
      display: flex;
      flex-direction: column;
      gap: 15px;
    }

    form input, form textarea, form button {
      padding: 10px;
      border: 1px solid #ddd;
      border-radius: 8px;
      font-size: 16px;
    }

    form button {
      background: #ff6f61;
      color: white;
      border: none;
      cursor: pointer;
      transition: 0.3s;
    }

    form button:hover {
      background: #e85c50;
    }

    footer {
      background: #333;
      color: white;
      text-align: center;
      padding: 20px;
    }

    /* Responsive Styles */
    @media (max-width: 768px) {
      nav ul {
        display: none;
        flex-direction: column;
        background: #ff6f61;
        position: absolute;
        top: 60px;
        right: 20px;
        width: 200px;
        padding: 15px;
        border-radius: 10px;
      }
      nav ul.active {
        display: flex;
      }
      .menu-toggle {
        display: flex;
      }
    }
  </style>
</head>
<body>

  <!-- Header -->
  <header>
    <h1>FALCON BAKERS</h1>
    <nav>
      <div class="menu-toggle" id="menu-toggle">
        <span></span>
        <span></span>
        <span></span>
      </div>
      <ul id="nav-links">
        <li><a href="#hero">Home</a></li>
        <li><a href="#products">Menu</a></li>
        <li><a href="#order">Order</a></li>
        <li><a href="#contact">Contact</a></li>
      </ul>
    </nav>
  </header>

  <!-- Hero Section -->
  <section class="hero" id="hero">
    <h2>FALCON BAKERS</h2>
  </section>

  <!-- Products Section -->
  <section class="products" id="products">
    <h2>Our Specialties</h2>
    <div class="product-grid">
      <div class="product">
        <img src="https://images.unsplash.com/photo-1565958011703-44f9829ba187?w=600" alt="Cupcake">
        <h3>Chocolate Cupcake</h3>
      </div>
      <div class="product">
        <img src="https://images.unsplash.com/photo-1605475127211-8f6c2b7b1f97?w=600" alt="Bread">
        <h3>Fresh Bread</h3>
      </div>
      <div class="product">
        <img src="https://images.unsplash.com/photo-1622205112760-f0c0c8e2b83f?w=600" alt="Cake">
        <h3>Vanilla Cake</h3>
      </div>
      <div class="product">
        <img src="https://images.unsplash.com/photo-1589301760014-d929f3979dbc?w=600" alt="Croissant">
        <h3>Buttery Croissant</h3>
      </div>
      <div class="product">
        <img src="https://images.unsplash.com/photo-1589301760014-d929f3979dbc?w=600" alt="Croissant">
        <h3>Buttery Croissant</h3>
      </div>
      <div class="product">
        <img src="https://images.unsplash.com/photo-1589301760014-d929f3979dbc?w=600" alt="Croissant">
        <h3>Buttery Croissant</h3>
      </div>
      <div class="product">
        <img src="https://images.unsplash.com/photo-1589301760014-d929f3979dbc?w=600" alt="Croissant">
        <h3>Buttery Croissant</h3>
      </div>
      <div class="product">
        <img src="https://images.unsplash.com/photo-1589301760014-d929f3979dbc?w=600" alt="Croissant">
        <h3>Buttery Croissant</h3>
      </div>
      <div class="product">
        <img src="https://images.unsplash.com/photo-1589301760014-d929f3979dbc?w=600" alt="Croissant">
        <h3>Buttery Croissant</h3>
      </div>
      <div class="product">
        <img src="https://images.unsplash.com/photo-1589301760014-d929f3979dbc?w=600" alt="Croissant">
        <h3>Buttery Croissant</h3>
      </div>
      <div class="product">
        <img src="https://images.unsplash.com/photo-1565958011703-44f9829ba187?w=600" alt="Cupcake">
        <h3>Chocolate Cupcake</h3>
      </div>
      <div class="product">
        <img src="https://images.unsplash.com/photo-1605475127211-8f6c2b7b1f97?w=600" alt="Bread">
        <h3>Fresh Bread</h3>
      </div>
      <div class="product">
        <img src="https://images.unsplash.com/photo-1622205112760-f0c0c8e2b83f?w=600" alt="Cake">
        <h3>Vanilla Cake</h3>
      </div>
      <div class="product">
        <img src="https://images.unsplash.com/photo-1589301760014-d929f3979dbc?w=600" alt="Croissant">
        <h3>Buttery Croissant</h3>
      </div>
      <div class="product">
        <img src="https://images.unsplash.com/photo-1589301760014-d929f3979dbc?w=600" alt="Croissant">
        <h3>Buttery Croissant</h3>
      </div>
    </div>
  </section>

  <!-- Order Section -->
  <section class="order" id="order">
    <h2>Place Your Order</h2>

    <!-- Step 1 -->
    <div id="step1" class="order-step">
      <h3>Customer Info</h3>
      <label>Name:</label>
      <input type="text" id="custName" required>
      <label>Phone#:</label>
      <input type="text" id="custWhatsapp" required>
      <label>Location:</label>
      <input type="text" id="custLocation" required>
      <div class="btn-row">
        <button onclick="goToStep2()">Next</button>
      </div>
    </div>

    <!-- Step 2 -->
    <div id="step2" class="order-step hidden">
      <h3>Select Items</h3>
      <label>Cake (Rs.500)</label>
      <input type="number" id="cakeQty" min="0" value="0">
      <label>Donut (Rs.100)</label>
      <input type="number" id="donutQty" min="0" value="0">
      <label>Cookie (Rs.50)</label>
      <input type="number" id="cookieQty" min="0" value="0">
      <div class="btn-row">
        <button onclick="goToStep1()">Back</button>
        <button onclick="goToStep3()">Next</button>
      </div>
    </div>

    <!-- Step 3 -->
    <div id="step3" class="order-step hidden">
      <h3>Review & Confirm</h3>
      <div id="orderSummary"></div>
      <div class="btn-row">
        <button onclick="goToStep2()">Back</button>
        <button onclick="confirmOrder()">Confirm Order</button>
      </div>
    </div>
  </section>

  <!-- Contact Section -->
  <section class="contact" id="contact">
    <h2>Contact Us</h2>
    <form id="contactForm">
      <input type="text" id="contactName" placeholder="Your Name" required>
      <input type="tel" id="contactWhatsapp" placeholder="Your WhatsApp Number" required>
      <textarea id="contactMessage" rows="5" placeholder="Your Message" required></textarea>
      <button type="submit">Send Message</button>
    </form>
    <p id="formMessage" style="margin-top:15px; font-weight:bold; color:green;"></p>
  </section>

  <!-- Footer -->
  <footer>
    <p>&copy; 2025 Sweet Treats Bakery. All Rights Reserved.</p>
  </footer>

  <!-- JavaScript -->
  <script>
function goToStep1() {
  document.getElementById("step1").classList.remove("hidden");
  document.getElementById("step2").classList.add("hidden");
  document.getElementById("step3").classList.add("hidden");
}

function goToStep2() {
  const name = document.getElementById("custName").value.trim();
  const phone = document.getElementById("custWhatsapp").value.trim();
  const loc = document.getElementById("custLocation").value.trim();
  const phoneRegex = /^\+?\d{10,15}$/; // ? FIXED REGEX

  if (!name || !phone || !loc) {
    alert("Please fill all fields!");
    return;
  }
  if (!phoneRegex.test(phone)) {
    alert("Enter a valid WhatsApp number!");
    return;
  }

  document.getElementById("step1").classList.add("hidden");
  document.getElementById("step2").classList.remove("hidden");
}

function goToStep3() {
  const cake = parseInt(document.getElementById("cakeQty").value) || 0;
  const donut = parseInt(document.getElementById("donutQty").value) || 0;
  const cookie = parseInt(document.getElementById("cookieQty").value) || 0;

  if (cake + donut + cookie === 0) {
    alert("Please select at least one item!");
    return;
  }

  const total = cake * 500 + donut * 100 + cookie * 50;

  const summary = `
    <p><strong>Name:</strong> ${document.getElementById("custName").value}</p>
    <p><strong>WhatsApp:</strong> ${document.getElementById("custWhatsapp").value}</p>
    <p><strong>Location:</strong> ${document.getElementById("custLocation").value}</p>
    <hr>
    <p>Cake: ${cake} × 500 = Rs.${cake * 500}</p>
    <p>Donut: ${donut} × 100 = Rs.${donut * 100}</p>
    <p>Cookie: ${cookie} × 50 = Rs.${cookie * 50}</p>
    <hr>
    <h3>Total Bill: Rs.${total}</h3>
  `;
  document.getElementById("orderSummary").innerHTML = summary;

  document.getElementById("step2").classList.add("hidden");
  document.getElementById("step3").classList.remove("hidden");
}

function confirmOrder() {
  const name = document.getElementById("custName").value.trim();
  const phone = document.getElementById("custWhatsapp").value.trim();
  const loc = document.getElementById("custLocation").value.trim();

  const cake = parseInt(document.getElementById("cakeQty").value) || 0;
  const donut = parseInt(document.getElementById("donutQty").value) || 0;
  const cookie = parseInt(document.getElementById("cookieQty").value) || 0;

  const total = cake * 500 + donut * 100 + cookie * 50;

  let message = "New Order\n";
  message += "Name: " + name + "\n";
  message += "WhatsApp: " + phone + "\n";
  message += "Location: " + loc + "\n";
  message += "------------------------\n";
  if (cake > 0) message += "Cake: " + cake + " × 500 = Rs." + (cake * 500) + "\n";
  if (donut > 0) message += "Donut: " + donut + " × 100 = Rs." + (donut * 100) + "\n";
  if (cookie > 0) message += "Cookie: " + cookie + " × 50 = Rs." + (cookie * 50) + "\n";
  message += "------------------------\n";
  message += "Total Bill: Rs." + total + "\n";
  message += "Thank you for your order!";

  const bakeryNumber = "923370432852";
  const url = "https://wa.me/" + bakeryNumber + "?text=" + encodeURIComponent(message);
  window.open(url, "_blank");

  goToStep1();
}

// ? CONTACT FORM FIXED
document.getElementById("contactForm").addEventListener("submit", function(e){
  e.preventDefault();

  const name = document.getElementById("contactName").value.trim();
  const phone = document.getElementById("contactWhatsapp").value.trim();
  const userMessage = document.getElementById("contactMessage").value.trim();
  const phoneRegex = /^\+?\d{10,15}$/; // ? FIXED REGEX

  if (!name || !phone || !userMessage) {
    alert("Please fill your Name, WhatsApp Number, and Message.");
    return;
  }
  if (!phoneRegex.test(phone)) {
    alert("Enter a valid WhatsApp number (10–15 digits, optional + at start).");
    return;
  }

  const bakeryNumber = "923370432852";
  let message = "Contact Inquiry\n";
  message += "Name: " + name + "\n";
  message += "Customer WhatsApp: " + phone + "\n";
  message += "------------------------\n";
  message += "Message: " + userMessage;

  const waUrl = "https://wa.me/" + bakeryNumber + "?text=" + encodeURIComponent(message);
  window.open(waUrl, "_blank");

  document.getElementById("formMessage").textContent = "Opening WhatsApp...";
  this.reset();
});

// Mobile menu toggle
const menuToggle = document.getElementById("menu-toggle");
const navLinks = document.getElementById("nav-links");

menuToggle.addEventListener("click", () => {
  navLinks.classList.toggle("active");
});
</script>
</body>
</html>
