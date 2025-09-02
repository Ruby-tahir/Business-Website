<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Elite Solutions</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: "Poppins", sans-serif;
        }

        body {
            background: #fdfdfd;
            color: #222;
        }

        header {
            background: linear-gradient(90deg, #0d6efd, #6610f2);
            color: #fff;
            padding: 15px 40px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: sticky;
            top: 0;
            z-index: 1000;
        }

        header h1 {
            font-size: 1.9rem;
        }

        nav ul {
            list-style: none;
            display: flex;
            gap: 20px;
        }

        nav ul li a {
            text-decoration: none;
            color: #fff;
            font-weight: 600;
            transition: 0.3s;
        }

        nav ul li a:hover {
            color: #ffdd57;
        }

        .hero {
            height: 90vh;
            background: linear-gradient(rgba(0, 0, 0, .6), rgba(0, 0, 0, .6)), url('https://picsum.photos/1600/900?tech') center/cover no-repeat;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            color: #fff;
            padding: 20px;
        }

        .hero h2 {
            font-size: 3.2rem;
            margin-bottom: 15px;
        }

        .hero p {
            font-size: 1.2rem;
            margin-bottom: 25px;
        }

        .hero button {
            background: #ffdd57;
            color: #000;
            padding: 12px 25px;
            border: none;
            border-radius: 6px;
            font-weight: bold;
            cursor: pointer;
            transition: 0.3s;
        }

        .hero button:hover {
            background: #fff;
            color: #000;
        }

        section {
            max-width: 1200px;
            margin: auto;
            padding: 70px 40px;
        }

        section h2 {
            text-align: center;
            font-size: 2.4rem;
            margin-bottom: 35px;
            color: #0d6efd;
        }

        .about {
            text-align: center;
            line-height: 1.8;
            font-size: 1.1rem;
            max-width: 850px;
            margin: auto;
        }

        .services .cards {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
            gap: 25px;
        }

        .card {
            background: #fff;
            padding: 25px;
            border-radius: 12px;
            box-shadow: 0 5px 12px rgba(0, 0, 0, .1);
            text-align: center;
            transition: 0.3s;
        }

        .card:hover {
            transform: translateY(-8px);
        }

        .card i {
            font-size: 2.2rem;
            color: #0d6efd;
            margin-bottom: 12px;
        }

        .portfolio .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 20px;
        }

        .portfolio img {
            width: 100%;
            border-radius: 10px;
            transition: 0.3s;
        }

        .portfolio img:hover {
            transform: scale(1.05);
        }

        .testimonials {
            background: #f8f9fa;
            border-radius: 12px;
            padding: 40px;
            box-shadow: 0 5px 12px rgba(0, 0, 0, .1);
        }

        .testimonial {
            display: none;
            text-align: center;
            font-style: italic;
            font-size: 1.05rem;
        }

        .testimonial.active {
            display: block;
        }

        .testimonial h4 {
            margin-top: 12px;
            font-size: 1rem;
            color: #6610f2;
        }

        .contact form {
            display: flex;
            flex-direction: column;
            gap: 15px;
            max-width: 600px;
            margin: auto;
        }

        .contact input,
        .contact textarea {
            padding: 12px;
            border: 1px solid #ccc;
            border-radius: 8px;
            font-size: 1rem;
        }

        .contact button {
            background: #0d6efd;
            color: #fff;
            border: none;
            padding: 14px;
            font-size: 1rem;
            font-weight: bold;
            border-radius: 8px;
            cursor: pointer;
        }

        .contact button:hover {
            background: #6610f2;
        }

        footer {
            background: #0d6efd;
            color: #fff;
            text-align: center;
            padding: 25px;
            margin-top: 50px;
        }

        footer p {
            margin: 5px 0;
        }

        footer .social a {
            color: #ffdd57;
            margin: 0 10px;
            font-size: 1.3rem;
            text-decoration: none;
            transition: 0.3s;
        }

        footer .social a:hover {
            color: #fff;
        }
    </style>
    <script src="https://kit.fontawesome.com/2c36e9b7b1.js" crossorigin="anonymous"></script>
</head>

<body>
    <header>
        <h1>Elite Solutions</h1>
        <nav>
            <ul>
                <li><a href="#hero">Home</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#services">Services</a></li>
                <li><a href="#portfolio">Portfolio</a></li>
                <li><a href="#testimonials">Clients</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </nav>
    </header>

    <section class="hero" id="hero">
        <h2>Empowering Your Digital Growth</h2>
        <p>Smart solutions to help your business move forward.</p>
        <button onclick="document.getElementById('contact').scrollIntoView({behavior:'smooth'})">Let’s Talk</button>
    </section>

    <section class="about" id="about">
        <h2>Who We Are</h2>
        <p>
            At Elite Solutions, we craft innovative strategies and build powerful digital platforms
            to help businesses grow. Our dedicated team blends creativity with technology
            to deliver solutions that create real impact.
        </p>
    </section>

    <section class="services" id="services">
        <h2>What We Do</h2>
        <div class="cards">
            <div class="card">
                <i class="fas fa-globe"></i>
                <h3>Website Design</h3>
                <p>Beautiful, mobile-friendly websites tailored to your needs.</p>
            </div>
            <div class="card">
                <i class="fas fa-bullhorn"></i>
                <h3>Marketing</h3>
                <p>Creative digital campaigns to grow your online visibility.</p>
            </div>
            <div class="card">
                <i class="fas fa-chart-line"></i>
                <h3>Business Strategy</h3>
                <p>Smart consulting to scale and optimize your business operations.</p>
            </div>
        </div>
    </section>

    <section class="portfolio" id="portfolio">
        <h2>Our Work</h2>
        <div class="grid">
            <img src="https://picsum.photos/400/250?random=11" alt="Project 1">
            <img src="https://picsum.photos/400/250?random=12" alt="Project 2">
            <img src="https://picsum.photos/400/250?random=13" alt="Project 3">
            <img src="https://picsum.photos/400/250?random=14" alt="Project 4">
        </div>
    </section>

    <section class="testimonials" id="testimonials">
        <h2>Happy Clients</h2>
        <div class="testimonial active">
            "Elite Solutions transformed our online presence. Truly amazing work!"
            <h4>- Maria, Founder</h4>
        </div>
        <div class="testimonial">
            "Professional, responsive, and creative. Highly recommended."
            <h4>- Ahmed, CEO</h4>
        </div>
        <div class="testimonial">
            "Their strategies helped us boost our sales dramatically."
            <h4>- David, Entrepreneur</h4>
        </div>
    </section>

    <section class="contact" id="contact">
        <h2>Get In Touch</h2>
        <form onsubmit="return validateForm()">
            <input type="text" id="name" placeholder="Full Name" required>
            <input type="email" id="email" placeholder="Email Address" required>
            <textarea id="message" rows="5" placeholder="Your Message" required></textarea>
            <button type="submit">Send</button>
        </form>
    </section>

    <footer>
        <p>&copy; 2025 Elite Solutions. All Rights Reserved.</p>
        <div class="social">
            <a href="#"><i class="fab fa-facebook"></i></a>
            <a href="#"><i class="fab fa-twitter"></i></a>
            <a href="#"><i class="fab fa-linkedin"></i></a>
        </div>
    </footer>

    <script>
        let testimonials = document.querySelectorAll(".testimonial");
        let index = 0;
        setInterval(() => {
            testimonials[index].classList.remove("active");
            index = (index + 1) % testimonials.length;
            testimonials[index].classList.add("active");
        }, 4000);

        function validateForm() {
            let name = document.getElementById("name").value.trim();
            let email = document.getElementById("email").value.trim();
            let message = document.getElementById("message").value.trim();
            if (name === "" || email === "" || message === "") {
                alert("Please fill all fields!");
                return false;
            }
            alert("Your message has been sent!");
            return true;
        }
    </script>
</body>

</html>
