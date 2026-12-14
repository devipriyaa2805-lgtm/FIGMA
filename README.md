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

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Eventify - Event Registration</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: Arial, sans-serif;
        }

        body {
            background-color: #f7f4ff;
            color: #252238;
        }

        /* Navigation Bar */
        header {
            background-color: #ffffff;
            height: 65px;
            padding: 0 6%;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            color: #7546e8;
            font-size: 22px;
            font-weight: bold;
        }

        nav a {
            text-decoration: none;
            color: #333333;
            margin-left: 35px;
            font-size: 14px;
        }

        nav a:first-child {
            color: #7546e8;
        }

        nav a:hover {
            color: #7546e8;
        }

        /* Hero Section */
        .hero {
            padding: 85px 6% 35px;
        }

        .hero h1 {
            font-size: 36px;
            font-weight: bold;
            margin-bottom: 15px;
        }

        .hero p {
            font-size: 13px;
            color: #686477;
            line-height: 1.6;
        }

        .hero-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 30px;
            margin-top: 22px;
        }

        .hero-left {
            flex: 1;
        }

        .hero-image {
            flex: 0 0 42%;
        }

        .hero-image img {
            width: 100%;
            height: 235px;
            object-fit: cover;
            border-radius: 15px;
        }

        .btn {
            display: inline-block;
            background-color: #7546e8;
            color: white;
            text-decoration: none;
            border: none;
            border-radius: 7px;
            padding: 12px 27px;
            font-size: 12px;
            font-weight: bold;
            cursor: pointer;
            margin-top: 22px;
        }

        .btn:hover {
            background-color: #5932c4;
        }

        /* Events Section */
        .events-section {
            padding: 0 6% 30px;
        }

        .events-section h2 {
            font-size: 16px;
            color: #171717;
            margin-bottom: 25px;
        }

        .event-container {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 25px;
        }

        .event-card {
            background-color: white;
            padding: 10px;
            border-radius: 5px;
            transition: 0.3s;
        }

        .event-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
        }

        .event-card img {
            width: 100%;
            height: 90px;
            object-fit: cover;
            border-radius: 6px;
        }

        .event-card h3 {
            font-size: 14px;
            margin: 13px 5px;
            color: #252238;
        }

        .event-details {
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 5px;
            flex-wrap: wrap;
        }

        .event-details p {
            font-size: 10px;
            color: #666666;
        }

        .event-details .btn {
            margin: 0;
            padding: 8px 17px;
            font-size: 10px;
        }

        /* Footer */
        footer {
            text-align: center;
            padding: 20px;
            background-color: #ffffff;
            color: #686477;
            font-size: 12px;
        }

        /* Responsive Design */
        @media (max-width: 700px) {
            header {
                flex-direction: column;
                height: auto;
                padding: 20px;
                gap: 15px;
            }

            nav a {
                margin: 0 8px;
            }

            .hero {
                padding: 45px 6% 30px;
            }

            .hero h1 {
                font-size: 28px;
            }

            .hero-content {
                flex-direction: column;
                align-items: flex-start;
            }

            .hero-image {
                width: 100%;
            }

            .event-container {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>

<body>

    <!-- Navigation Bar -->
    <header>
        <div class="logo">Eventify</div>

        <nav>
            <a href="#home">Home</a>
            <a href="#about">About</a>
            <a href="#events">Events</a>
            <a href="#contact">Contact</a>
        </nav>
    </header>

    <!-- Home / Hero Section -->
    <section class="hero" id="home">

        <h1>Discover Amazing Events</h1>

        <p>
            Explore exciting events, connect with people, and create
            unforgettable memories. Find your next experience with Eventify.
        </p>

        <div class="hero-content">

            <div class="hero-left">
                <a href="#events" class="btn">Register Now</a>
            </div>

            <div class="hero-image">
                <img
                    src="https://images.unsplash.com/photo-1521737711867-e3b97375f902?w=800"
                    alt="People participating in a meeting">
            </div>

        </div>
    </section>

    <!-- Events Section -->
    <section class="events-section" id="events">

        <h2>Events</h2>

        <div class="event-container">

            <!-- Event 1 -->
            <div class="event-card">

                <img
                    src="https://images.unsplash.com/photo-1540575467063-178a50c2df87?w=600"
                    alt="Technology conference">

                <h3>Tech Innovation Summit</h3>

                <div class="event-details">
                    <p>15 January 2027 · Chennai</p>
                    <a href="#contact" class="btn">View Details</a>
                </div>

            </div>

            <!-- Event 2 -->
            <div class="event-card">

                <img
                    src="https://images.unsplash.com/photo-1558655146-9f40138edfeb?w=600"
                    alt="Creative design workshop">

                <h3>Creative Design Fest</h3>

                <div class="event-details">
                    <p>20 January 2027 · Chennai</p>
                    <a href="#contact" class="btn">View Details</a>
                </div>

            </div>

            <!-- Event 3 -->
            <div class="event-card">

                <img
                    src="https://images.unsplash.com/photo-1677442136019-21780ecad995?w=600"
                    alt="Artificial intelligence technology">

                <h3>AI &amp; Future Conference</h3>

                <div class="event-details">
                    <p>25 January 2027 · Chennai</p>
                    <a href="#contact" class="btn">View Details</a>
                </div>

            </div>

        </div>
    </section>

    <!-- About Section -->
    <section id="about" style="padding: 25px 6%; text-align:center;">
        <h2>About Eventify</h2>
        <p>Discover events, learn new skills and connect with people.</p>
    </section>

    <!-- Contact Section -->
    <footer id="contact">
        <p>Contact: eventify@example.com</p>
        <p>© 2027 Eventify. All Rights Reserved.</p>
    </footer>

</body>
</html>

## OUTPUT:

<img width="1920" height="891" alt="Screenshot (278)" src="https://github.com/user-attachments/assets/99c22ba6-80b2-4ef8-bef3-544140cfca2f" />

## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
