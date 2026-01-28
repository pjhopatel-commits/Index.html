<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Joy | Editor Portfolio</title>
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Poppins', sans-serif; }
    body { background: #0f0f0f; color: #fff; overflow-x: hidden; }

    header {
      display: flex;
      justify-content: center;
      gap: 20px;
      padding: 20px;
      position: fixed;
      width: 100%;
      top: 0;
      background: rgba(15,15,15,0.8);
      backdrop-filter: blur(10px);
      z-index: 10;
    }

    header button {
      background: transparent;
      border: 1px solid #fff;
      color: #fff;
      padding: 8px 18px;
      border-radius: 20px;
      cursor: pointer;
      transition: all 0.3s ease;
    }

    header button:hover {
      background: #fff;
      color: #000;
      transform: scale(1.05);
    }

    section {
      min-height: 100vh;
      padding: 120px 10%;
      display: none;
      animation: fadeSlide 0.6s ease;
    }

    section.active { display: block; }

    @keyframes fadeSlide {
      from { opacity: 0; transform: translateY(30px); }
      to { opacity: 1; transform: translateY(0); }
    }

    h1 { font-size: 2.5rem; margin-bottom: 20px; }
    p { font-size: 1.1rem; line-height: 1.7; opacity: 0.9; }

    .video-box {
      margin-top: 20px;
      max-width: 500px;
      border-radius: 20px;
      overflow: hidden;
      box-shadow: 0 0 30px rgba(255,255,255,0.15);
    }

    video { width: 100%; display: block; }

    footer {
      text-align: center;
      padding: 20px;
      font-size: 0.9rem;
      opacity: 0.6;
    }
  </style>
</head>
<body>

  <header>
    <button onclick="showSection('about')">About Us</button>
    <button onclick="showSection('work')">My Work</button>
    <button onclick="showSection('contact')">Contact</button>
  </header>

  <section id="about" class="active">
    <h1>About Me</h1>
    <p>
      I am a passionate video editor who believes that old-school storytelling
      mixed with modern transitions creates magic. Clean cuts, smooth motion,
      cinematic flow and perfect sync with music — that’s my editing style.
      I focus on quality, emotions, and visuals that actually connect with people.
    </p>
  </section>

  <section id="work">
    <h1>My Work</h1>
    <p>Here is a short sample of my editing work 👇</p>
    <div class="video-box">
      <video src="sample.mp4" controls></video>
    </div>
    <p style="margin-top:10px; opacity:0.7;">(Replace sample.mp4 with your own video)</p>
  </section>

  <section id="contact">
    <h1>Contact Me</h1>
    <p>
      Gmail: <b>joy826955@gmail.com</b><br><br>
      Feel free to reach out for collaborations, edits, or creative projects.
    </p>
  </section>

  <footer>
    © 2026 Joy | Editor Portfolio
  </footer>

  <script>
    function showSection(id) {
      document.querySelectorAll('section').forEach(sec => sec.classList.remove('active'));
      document.getElementById(id).classList.add('active');
    }
  </script>

</body>
</html>
