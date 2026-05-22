<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Developer Tools Directory</title>
    <fieldset>
        <legend>Developer Tools Directory</legend>
    <style>
        body {
            font-family: 'Times New Roman', Times, serif, sans-serif;
            margin: 0;
            padding: 0;
        }
        .navbar {
            background-color: #37d9f2;
            color: rgb(14, 12, 12);
            display: flex;
            justify-content: space-between;
            padding: 10px 20px;
        }
        .navbar a {
            color: rgb(9, 8, 8);
            text-decoration: none;
            padding: 10px 20px;
        }
        .navbar a:hover {
            background-color: #575757;
            border-radius: 5px;
        }
        .container {
            max-width: 1200px;
            margin: 20px auto;
            padding: 20px;
        }
        .tool {
            border: 1px solid #ccc;
            padding: 15px;
            margin: 10px 0;
            border-radius: 5px;
            background-color: #f9f9f9;
        }
        .rating {
            color: #e7a61a;
        }
        .reviews .star {
            color: #e7a61a;
            cursor: pointer;
        }
        h1, h2 {
            color: #333;
        }
        ul {
            list-style-type: disc;
            margin-left: 20px;
        }
        input {
            width: 100%;
            padding: 10px;
            margin-bottom: 20px;
            border: 1px solid #090909;
            border-radius: 5px;
        }
        @media (max-width: 768px) {
            .navbar {
                flex-direction: column;
                text-align: center;
            }
            .navbar a {
                padding: 10px 0;
            }
        }
    </style>
</head>
<body>
    <nav class="navbar">
        <a href="#home">Home</a>
        <a href="#about VS code">About</a>
        <a href="#services">Services</a>
        <a href="#rating">Rating</a>
    </nav>

    <section id="home" class="container">
        <h1>Welcome to Developer Tools Directory</h1>
        <p>The top-rated IDEs and frameworks.</p>
    </section>

    <section>
        <div class="container">
            <h1>Visual Studio Code (VS Code)</h1>
    <center><img src=""C:\Users\KINZANG THINLEY\Downloads\vs code logo.jpeg""alt="visual studio code(vs code)", style="height: 40mm;"  class="animated"></center>
            <p><strong>Description:</strong> Visual Studio Code (VS Code) is a free lightweight, and powerful source code editor developed by Microsoft. which supports multiple programming languages, extensions, debugging, and version control.</p>
            <div class="section">
                <h2>Installation</h2>
                <h3>How to install VS Code</h3>
                <p>Visit VS Code official website</p>
                <p>Download and install VS Code from the official website:</p>
                <a href="https://code.visualstudio.com/" target="_blank" class="animated-link">Download VS Code</a>
            </div>
            <div class="section">
                <h2>Getting Started</h2>
                <p>To open VS Code,run the following command in your terminal:</p>
            </div>
            <div class="section">
                <h2>Key Features</h2>
                <ul>
                    <li>Lightweight and fast</li>
                    <li>Built-in Git support</li>
                    <li>Extensive extensions marketplace</li>
                    <li>IntelliSense for smart code completion</li>
                    <li>Integrated terminal</li>
                </ul>
            </div>
        </div>
    </section>

    <section id="services" class="container">
        <h2>Services</h2>
        <p>Explore our curated list of development tools and frameworks.</p>
        <input type="text" id="search" placeholder="Search tools...">
        <div class="tool">VS Code</div>
        <div class="tool">Node.js</div>
    </section>

    <section id="rating" class="container">
        <h2>Rating and Reviews</h2>
        <div class="tool">VS Code <span class="rating">★★★★★</span></div>
        <div class="tool">Node.js <span class="rating">★★★★★</span></div>
    </section>

</body>
</html>
