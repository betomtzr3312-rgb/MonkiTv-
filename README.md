<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>MonkiTv</title>
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background-color: #111827;
      color: white;
    }
    header, footer {
      background: #1f2937;
      padding: 1rem 2rem;
      text-align: center;
    }
    header h1 {
      margin: 0;
      font-size: 2rem;
      color: #facc15;
    }
    nav a {
      margin: 0 15px;
      color: white;
      text-decoration: none;
    }
    nav a:hover {
      color: #facc15;
    }
    section {
      padding: 2rem;
      text-align: center;
    }
    .btn {
      background: #facc15;
      color: black;
      font-weight: bold;
      padding: 10px 20px;
      border: none;
      border-radius: 6px;
      cursor: pointer;
    }
    .btn:hover {
      background: #fde047;
    }
    .grid {
      display: grid;
      gap: 20px;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      margin-top: 1rem;
    }
    .card {
      background: #1f2937;
      padding: 1rem;
      border-radius: 8px;
    }
    .card div {
      background: #374151;
      height: 150px;
      display: flex;
      align-items: center;
      justify-content: center;
      color: #9ca3af;
      border-radius: 6px;
    }
    footer {
      font-size: 0.9rem;
      color: #9ca3af;
    }
    .social a {
      margin: 0 10px;
      color: white;
      font-size: 1.5rem;
    }
    .social a:hover {
      color: #facc15;
    }
  </style>
</head>
<body>
  <!-- Header -->
  <header>
    <h1>MonkiTv</h1>
    <nav>
      <a href="#about">About</a>
      <a href="#videos">Videos</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <!-- Hero -->
  <section>
    <h2 style="font-size:2rem; margin-bottom:10px;">Laugh, Share & Enjoy</h2>
    <p style="max-width:600px; margin:0 auto 20px;">
      Welcome to <strong style="color:#facc15;">MonkiTv</strong>, the home of comedy, fun, and entertainment. 
      Follow us for videos, memes, and laughs made for everyone.
    </p>
    <button class="btn">Watch Now</button>
  </section>

  <!-- About -->
  <section id="about" style="background:#1f2937;">
    <h3 style="color:#facc15; font-size:1.5rem;">About Us</h3>
    <p style="max-width:700px; margin:10px auto;">
      MonkiTv is a digital community created for young people and adults (18–45 years old) 
      who enjoy humor, creativity, and entertainment. Our mission is simple: 
      to make you laugh and brighten your day with every post.
    </p>
  </section>

  <!-- Videos -->
  <section id="videos">
    <h3 style="color:#facc15; font-size:1.5rem;">Latest Videos</h3>
    <div class="grid">
      <div class="card">
        <div>Video Thumbnail 1</div>
        <p>Funny moments #1</p>
      </div>
      <div class="card">
        <div>Video Thumbnail 2</div>
        <p>Funny moments #2</p>
      </div>
      <div class="card">
        <div>Video Thumbnail 3</div>
        <p>Funny moments #3</p>
      </div>
    </div>
  </section>

  <!-- Contact -->
  <section id="contact" style="background:#1f2937;">
    <h3 style="color:#facc15; font-size:1.5rem;">Follow Us</h3>
    <p>Stay connected and don’t miss any laughs:</p>
    <div class="social">
      <a href="#">📘</a>
      <a href="#">▶️</a>
      <a href="#">📸</a>
    </div>
  </section>

  <!-- Footer -->
  <footer>
    © <script>document.write(new Date().getFullYear());</script> MonkiTv. All rights reserved.
  </footer>
</body>
</html>
