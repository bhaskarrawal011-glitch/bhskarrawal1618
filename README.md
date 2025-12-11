<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Bhaskar Rawal - Portfolio</title>
  <style>
    /* Reset & Base */
    * {margin:0; padding:0; box-sizing:border-box; font-family: Arial, sans-serif;}
    body {background-color:#f5f5f5; color:#333;}

    /* Header */
    header {
      background-color: #4a90e2;
      color: white;
      text-align: center;
      padding: 60px 20px;
    }
    header img {
      width:150px;
      height:150px;
      border-radius:50%;
      margin-bottom:20px;
      object-fit: cover;
    }
    header h1 {
      font-size:2.5rem;
      margin-bottom:10px;
    }
    header p {
      font-size:1.2rem;
      max-width:600px;
      margin: 0 auto;
    }

    /* Section */
    section {
      padding:60px 20px;
      max-width:1000px;
      margin:0 auto;
    }
    h2 {
      font-size:2rem;
      margin-bottom:20px;
      color:#4a90e2;
      text-align:center;
    }

    /* Skills */
    .skills {
      display:flex;
      flex-wrap:wrap;
      justify-content:center;
      gap:20px;
    }
    .skill {
      background:#fff;
      padding:15px 25px;
      border-radius:8px;
      box-shadow:0 2px 8px rgba(0,0,0,0.1);
      font-weight:bold;
    }

    /* Projects */
    .projects {
      display:flex;
      flex-wrap:wrap;
      gap:20px;
      justify-content:center;
    }
    .project {
      background:#fff;
      padding:20px;
      width:280px;
      border-radius:8px;
      box-shadow:0 2px 8px rgba(0,0,0,0.1);
    }
    .project h3 {
      margin-bottom:10px;
      color:#333;
    }
    .project p {
      color:#666;
      font-size:0.95rem;
    }

    /* Footer */
    footer {
      text-align:center;
      padding:40px 20px;
      background:#333;
      color:white;
    }
    footer a {
      color:#4a90e2;
      text-decoration:none;
      margin:0 10px;
    }

    /* Responsive */
    @media(max-width:768px){
      .projects {flex-direction:column; align-items:center;}
      .skills {flex-direction:column; align-items:center;}
    }
  </style>
</head>
<body>

  <!-- Header -->
  <header>
    <img src="https://via.placeholder.com/150" alt="Bhaskar Rawal">
    <h1>Bhaskar Rawal</h1>
    <p>Hello! I am Bhaskar, a passionate developer and designer. I love creating modern websites, animations, and digital experiences. Welcome to my personal portfolio!</p>
  </header>

  <!-- Skills Section -->
  <section id="skills">
    <h2>My Skills</h2>
    <div class="skills">
      <div class="skill">HTML</div>
      <div class="skill">CSS</div>
      <div class="skill">JavaScript</div>
      <div class="skill">Python</div>
      <div class="skill">Graphics Design</div>
      <div class="skill">Guitar Player</div>
    </div>
  </section>

  <!-- Projects Section -->
  <section id="projects">
    <h2>My Projects</h2>
    <div class="projects">
      <div class="project">
        <h3>School Website</h3>
        <p>Designed a responsive website for a local school with HTML, CSS, and JS.</p>
      </div>
      <div class="project">
        <h3>Nepali Animation Game</h3>
        <p>Created a simple Nepali-themed animation game using JavaScript and HTML5 Canvas.</p>
      </div>
      <div class="project">
        <h3>Personal Portfolio</h3>
        <p>My personal portfolio website showcasing skills, projects, and contact info.</p>
      </div>
    </div>
  </section>

  <!-- Footer -->
  <footer>
    <p>Connect with me:</p>
    <a href="#">LinkedIn</a> | 
    <a href="#">GitHub</a> | 
    <a href="#">Email</a>
    <p>&copy; 2025 Bhaskar Rawal</p>
  </footer>

</body>
</html>
