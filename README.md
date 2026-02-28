<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Plain Layer | Professional 3D Printing</title>

<style>
html { scroll-behavior: smooth; }

body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #f4f4f4;
    color: #333;
}

header {
    background: linear-gradient(135deg, #111, #222);
    color: white;
    padding: 60px 20px;
    text-align: center;
}

nav {
    background: #000;
    padding: 15px;
    text-align: center;
    position: sticky;
    top: 0;
}

nav a {
    color: white;
    margin: 0 20px;
    text-decoration: none;
    font-weight: bold;
}

nav a:hover { color: #00bfff; }

section {
    padding: 80px 20px;
    max-width: 1100px;
    margin: auto;
}

h2 {
    text-align: center;
    margin-bottom: 40px;
}

.card-container {
    display: flex;
    flex-wrap: wrap;
    gap: 25px;
    justify-content: center;
}

.card {
    background: white;
    padding: 25px;
    flex: 1 1 280px;
    border-radius: 12px;
    box-shadow: 0 6px 15px rgba(0,0,0,0.1);
    cursor: pointer;
    transition: 0.3s;
}

.card:hover {
    transform: translateY(-6px);
}

.details {
    display: none;
    margin-top: 15px;
    font-size: 14px;
    color: #555;
}

.button {
    display: inline-block;
    padding: 12px 28px;
    background: #00bfff;
    color: white;
    text-decoration: none;
    border-radius: 8px;
    margin-top: 20px;
}

.button:hover { background: #0099cc; }

.contact {
    text-align: center;
    font-size: 18px;
}

footer {
    background: #111;
    color: white;
    text-align: center;
    padding: 30px;
}
</style>

<script>
function toggleDetails(id) {
    var element = document.getElementById(id);
    if (element.style.display === "block") {
        element.style.display = "none";
    } else {
        element.style.display = "block";
    }
}
</script>

</head>
<body>

<header>
    <h1>Plain Layer</h1>
    <p>Precision 3D Printing • Custom Designs • High Quality Finishes</p>
</header>

<nav>
    <a href="#about">About</a>
    <a href="#services">Services</a>
    <a href="#possibilities">Possibilities</a>
    <a href="#contact">Contact</a>
</nav>

<section id="about">
    <h2>About Plain Layer</h2>
    <p>
        Plain Layer provides high-quality custom 3D printing using the powerful
        <strong>Elegoo Centauri Carbon</strong> printer, capable of producing strong,
        precise and professional-grade prints.
    </p>
</section>

<section id="services">
    <h2>What We Provide (Click For More Info)</h2>

    <div class="card-container">

        <div class="card" onclick="toggleDetails('details1')">
            <h3>Custom Functional Parts</h3>
            <div class="details" id="details1">
                Strong and durable parts designed for real-world use.
                Great for replacements, brackets, mounts, mechanical pieces and more.
            </div>
        </div>

        <div class="card" onclick="toggleDetails('details2')">
            <h3>Rapid Prototyping</h3>
            <div class="details" id="details2">
                Turn your idea into a physical model fast.
                Ideal for inventors, designers and testing new products.
            </div>
        </div>

        <div class="card" onclick="toggleDetails('details3')">
            <h3>Creative & Hobby Prints</h3>
            <div class="details" id="details3">
                Fidget toys, figures, custom decorations,
                personalised gifts and unique designs.
            </div>
        </div>

        <div class="card" onclick="toggleDetails('details4')">
            <h3>Bike Accessories</h3>
            <div class="details" id="details4">
                Custom mounts, GoPro holders, brackets,
                protective covers and cycling components.
            </div>
        </div>

    </div>
</section>

<section id="possibilities">
    <h2>Possibilities With 3D Printing</h2>
    <p>
        3D printing allows almost unlimited creativity and engineering possibilities.
    </p>
    <ul>
        <li>Replacement parts for broken items</li>
        <li>Custom phone stands & mounts</li>
        <li>Drone parts & accessories</li>
        <li>RC and hobby components</li>
        <li>Tool organisers</li>
        <li>Custom gaming accessories</li>
        <li>Prototype inventions</li>
        <li>School projects</li>
        <li>Personalised gifts</li>
        <li>Small production runs</li>
    </ul>
</section>

<section id="contact">
    <h2>Request a Quote</h2>

    <div class="contact">
        <p>Email: 
            <a href="mailto:maxsaunders3108@gmail.com?subject=Plain%20Layer%20Quote%20Request&body=Hi%20Plain%20Layer,%0A%0AI%20would%20like%20to%20print:%0A%0AMaterial:%0ASize:%0AQuantity:%0ADeadline:%0A%0AThank%20you.">
                maxsaunders3108@gmail.com
            </a>
        </p>

        <p>Phone: 
            <a href="tel:+447305235174">
                +44 7305 235174
            </a>
        </p>

        <a class="button" 
        href="mailto:maxsaunders3108@gmail.com?subject=Plain%20Layer%20Quote%20Request&body=Hi%20Plain%20Layer,%0A%0AI%20would%20like%20to%20print:%0A%0AMaterial:%0ASize:%0AQuantity:%0ADeadline:%0A%0AThank%20you.">
        Request a Quote
        </a>
    </div>
</section>

<footer>
    <p>© 2026 Plain Layer | All Rights Reserved</p>
</footer>

</body>
</html>
