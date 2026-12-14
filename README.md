# EX.NO: 08 Event Registration Web Application
## Date: 10-12-2026

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:

1. index.html


<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Eventify - Home</title>
    <link rel="stylesheet" href="globals.css">
    <link rel="stylesheet" href="style.css">
</head>
<body>

<div class="home-page">

    <header class="navbar">
        <div class="logo">Eventify</div>

        <nav>
            <a class="active" href="#home">Home</a>
            <a href="#events">Events</a>
            <a href="#about">About</a>
            <a href="#contact">Contact</a>
        </nav>
    </header>

    <section class="hero" id="home">
        <div class="hero-content">
            <h1>Discover Amazing Events</h1>

            <p>
                Explore exciting events, connect with people,
                and create unforgettable memories.
                Find your next experience with Eventify.
            </p>

            <a href="#events" class="register-btn">
                Register Now
            </a>
        </div>

        <div class="hero-image">
            <img
                src="https://c.animaapp.com/OHSXI6Gn/img/premium-vector-1683141019260-d3dc2bf5217b-1.png"
                alt="Event illustration">
        </div>
    </section>

    <section class="events" id="events">
        <h2>Events</h2>

        <div class="event-container">

            <div class="event-card">
                <img
                    src="https://c.animaapp.com/OHSXI6Gn/img/image-2@2x.png"
                    alt="Creative Design Fest">

                <h3>Creative Design Fest</h3>

                <p>20 January 2027 · Chennai</p>

                <a href="#contact" class="details-btn">
                    View Details
                </a>
            </div>

            <div class="event-card">
                <img
                    src="https://c.animaapp.com/OHSXI6Gn/img/image-3@2x.png"
                    alt="AI Future Conference">

                <h3>AI &amp; Future Conference</h3>

                <p>25 January 2027 · Chennai</p>

                <a href="#contact" class="details-btn">
                    View Details
                </a>
            </div>

        </div>
    </section>

    <footer id="contact">
        <h3>Eventify</h3>
        <p>Discover. Connect. Experience.</p>
        <p>© 2027 Eventify. All Rights Reserved.</p>
    </footer>

</div>

</body>
</html>

2. style.css


* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Poppins, Arial, sans-serif;
    background: #f8f5ff;
    color: #25213a;
}

.home-page {
    width: 100%;
    min-height: 100vh;
}

/* Navigation */

.navbar {
    height: 85px;
    background: white;
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 0 90px;
}

.logo {
    font-size: 28px;
    font-weight: 700;
    color: #7047eb;
}

nav {
    display: flex;
    gap: 45px;
}

nav a {
    text-decoration: none;
    color: #333;
    font-size: 16px;
}

nav a.active,
nav a:hover {
    color: #7047eb;
}

/* Hero Section */

.hero {
    min-height: 570px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 60px 90px;
}

.hero-content {
    width: 50%;
}

.hero-content h1 {
    font-size: 48px;
    font-weight: 700;
    margin-bottom: 25px;
}

.hero-content p {
    font-size: 18px;
    line-height: 1.8;
    color: #6b6678;
    margin-bottom: 35px;
}

.register-btn {
    display: inline-block;
    background: #7047eb;
    color: white;
    padding: 16px 30px;
    border-radius: 10px;
    text-decoration: none;
    font-weight: 600;
}

.hero-image {
    width: 45%;
}

.hero-image img {
    width: 100%;
    height: auto;
}

/* Events */

.events {
    padding: 45px 90px 70px;
}

.events h2 {
    font-size: 28px;
    margin-bottom: 30px;
}

.event-container {
    display: flex;
    justify-content: space-between;
    gap: 30px;
}

.event-card {
    background: white;
    width: 50%;
    padding: 15px;
    border-radius: 16px;
    box-shadow: 0 5px 20px rgba(0,0,0,0.06);
}

.event-card img {
    width: 100%;
    height: 180px;
    object-fit: cover;
    border-radius: 10px;
}

.event-card h3 {
    font-size: 20px;
    margin: 15px 0;
}

.event-card p {
    color: #777;
    font-size: 14px;
    margin-bottom: 20px;
}

.details-btn {
    display: inline-block;
    background: #7047eb;
    color: white;
    padding: 10px 22px;
    border-radius: 8px;
    text-decoration: none;
    font-size: 14px;
}

/* Footer */

footer {
    background: #25213a;
    color: white;
    text-align: center;
    padding: 35px;
    line-height: 2;
}

footer h3 {
    color: #b8a1ff;
}

/* Responsive */

@media (max-width: 768px) {
    .navbar {
        padding: 20px;
        height: auto;
        flex-wrap: wrap;
        gap: 20px;
    }

    nav {
        gap: 15px;
        flex-wrap: wrap;
    }

    .hero {
        flex-direction: column;
        padding: 40px 25px;
        gap: 30px;
    }

    .hero-content,
    .hero-image {
        width: 100%;
    }

    .hero-content h1 {
        font-size: 36px;
    }

    .events {
        padding: 35px 25px;
    }

    .event-container {
        flex-direction: column;
    }

    .event-card {
        width: 100%;
    }
}

3. globals.css


@import url('https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;600;700&display=swap');

* {
    -webkit-font-smoothing: antialiased;
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
}

body {
    margin: 0;
    min-height: 100%;
}

a {
    text-decoration: none;
}

## OUTPUT:

<img width="1848" height="876" alt="Screenshot (281)" src="https://github.com/user-attachments/assets/09f8add8-375e-4ebc-9070-2d5c9fa4a0a7" />

<img width="1886" height="842" alt="Screenshot (282)" src="https://github.com/user-attachments/assets/e95232f7-9edd-4042-8934-7e814650bda8" />

<img width="1884" height="902" alt="Screenshot (283)" src="https://github.com/user-attachments/assets/f02806a0-5b4b-4668-b18e-83a09aec650d" />

## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
