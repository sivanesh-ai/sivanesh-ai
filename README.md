<div align="center">

<img src="assets/banner.svg" alt="SIVANESH.S - leveling up" width="100%" />

<br />

<img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git" />
<img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
<!-- Add badges for your own skills here, for example Python:
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
-->

</div>

<br />

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Sivanesh S | Pixel Portfolio</title>
  <meta name="description" content="Retro pixel-art terminal portfolio of Sivanesh S: Docker, Java and Generative AI." />

  <!-- Pixel font from Google Fonts. If you are offline, it falls back to plain monospace. -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Press+Start+2P&display=swap" rel="stylesheet" />

  <style>
    /* ---------- COLORS (change them here if you want) ---------- */
    :root {
      --bg: #0d1117;          /* page panel background */
      --panel: #111821;       /* card background */
      --green: #39ff14;       /* neon green accent */
      --line: rgba(57, 255, 20, 0.35); /* thin green borders */
      --dim: #8b949e;         /* grey text */
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      padding: 24px 12px;
      background: #06090d;
      color: #e6edf3;
      font-family: "Press Start 2P", monospace;
      font-size: 10px;
      line-height: 1.9;
    }

    /* The big outer frame */
    .frame {
      max-width: 800px;
      margin: 0 auto;
      padding: 24px;
      background: var(--bg);
      border: 2px solid var(--line);
      box-shadow: 0 0 28px rgba(57, 255, 20, 0.15);
    }

    .box {
      background: var(--panel);
      border: 1px solid var(--line);
      padding: 18px;
    }

    /* Section titles like "> ABOUT" with a dashed line after them */
    h2 {
      display: flex;
      align-items: center;
      gap: 10px;
      margin: 30px 0 14px;
      font-size: 12px;
      font-weight: normal;
      color: var(--green);
      text-shadow: 0 0 8px rgba(57, 255, 20, 0.6);
    }
    h2::after { content: ""; flex: 1; border-top: 1px dashed var(--line); }

    /* ---------- 1. ABOUT ---------- */
    .about { display: flex; justify-content: space-between; align-items: center; gap: 16px; }
    .tag { color: var(--green); font-size: 9px; }
    .name { font-size: 22px; color: #fff; margin: 8px 0; }
    .bio { color: #c9d1d9; font-size: 9px; }
    .meta { color: var(--dim); font-size: 8px; margin-top: 12px; }

    /* Pixel avatar box. The big "S" is drawn with box-shadow squares (10px each). */
    .avatar {
      position: relative;
      flex: none;
      width: 96px;
      height: 96px;
      background: #050805;
      border: 2px solid #cfd8dc;
    }
    .pixel-s {
      position: absolute;
      left: 33px;
      top: 13px;
      width: 10px;
      height: 10px;
      background: var(--green);
      filter: drop-shadow(0 0 6px var(--green));
      box-shadow:
        10px 0 var(--green), 20px 0 var(--green),
        -10px 10px var(--green), 30px 10px var(--green),
        -10px 20px var(--green),
        0 30px var(--green), 10px 30px var(--green), 20px 30px var(--green),
        30px 40px var(--green),
        -10px 50px var(--green), 30px 50px var(--green),
        0 60px var(--green), 10px 60px var(--green), 20px 60px var(--green);
    }
    /* Want your own picture instead? See the comment in the HTML below. */
    .avatar img { width: 100%; height: 100%; object-fit: cover; image-rendering: pixelated; }

    /* ---------- 2. STATS ROW ---------- */
    .stats { display: grid; grid-template-columns: repeat(4, 1fr); gap: 12px; margin-top: 16px; }
    .stat b { display: block; font-size: 22px; color: #fff; font-weight: normal; }
    .stat span { color: var(--dim); font-size: 8px; }

    /* ---------- 3. PROJECTS ---------- */
    .projects { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; }
    .card { display: flex; gap: 12px; text-decoration: none; color: inherit; transition: box-shadow .2s, border-color .2s; }
    .card:hover { border-color: var(--green); box-shadow: 0 0 14px rgba(57, 255, 20, 0.35); }
    .icon {
      flex: none;
      width: 48px;
      height: 48px;
      border: 1px solid var(--line);
      /* a checkerboard of two colors makes a tiny pixel-art look */
      background: repeating-conic-gradient(var(--c1) 0% 25%, var(--c2) 0% 50%) 0 0 / 16px 16px;
    }
    .card h3 { margin: 0 0 6px; font-size: 9px; font-weight: normal; color: #fff; }
    .card p { margin: 0; font-size: 8px; color: var(--dim); line-height: 1.7; }
    .card .tag { display: block; margin-top: 8px; }

    /* ---------- 4. ACTIVITY HEATMAP ---------- */
    .activity { display: flex; justify-content: space-between; align-items: center; gap: 20px; flex-wrap: wrap; }
    .heat {
      display: grid;
      grid-template-rows: repeat(7, 12px);
      grid-auto-flow: column;
      grid-auto-columns: 12px;
      gap: 3px;
    }
    .cell { background: #161b22; }
    .l1 { background: #0e4429; }
    .l2 { background: #26a641; }
    .l3 { background: var(--green); box-shadow: 0 0 6px var(--green); }
    .numbers div { margin-bottom: 14px; color: var(--dim); font-size: 8px; }
    .numbers b { display: block; margin-top: 4px; font-size: 14px; color: #fff; font-weight: normal; }

    /* ---------- 5. FOOTER ---------- */
    footer { margin-top: 28px; text-align: center; color: var(--dim); font-size: 8px; }
    footer a { color: var(--green); text-decoration: none; }

    /* Phones: stack things in one column */
    @media (max-width: 620px) {
      .stats { grid-template-columns: repeat(2, 1fr); }
      .projects { grid-template-columns: 1fr; }
      .about { flex-direction: column-reverse; align-items: flex-start; }
    }
  </style>
</head>

<body>
  <main class="frame">

    <!-- ================= 1. ABOUT ================= -->
    <h2>&gt; ABOUT</h2>
    <section class="box about">
      <div>
        <!-- EDIT: your name -->
        <div class="name">SIVANESH S</div>
        <!-- EDIT: your bio -->
        <div class="bio">Learner / Builder. Docker, Java and Generative AI.</div>
        <!-- EDIT: followers, repositories, stars -->
        <div class="meta">0 followers &middot; 4 repositories &middot; 0 stars</div>
      </div>

      <div class="avatar" aria-label="Pixel avatar letter S">
        <div class="pixel-s"></div>
        <!-- OPTIONAL: to use your own avatar image, delete the line above and use:
             <img src="avatar.png" alt="Sivanesh S" />
             (save your picture as avatar.png next to index.html) -->
      </div>
    </section>

    <!-- ================= 2. STATS ROW ================= -->
    <section class="box stats" style="margin-top:14px">
      <!-- EDIT: change the numbers whenever they grow -->
      <div class="stat"><b>18</b><span>COMMITS</span></div>
      <div class="stat"><b>4</b><span>PUBLIC REPOS</span></div>
      <div class="stat"><b>0</b><span>STARS</span></div>
      <div class="stat"><b>2</b><span>BEST STREAK</span></div>
    </section>

    <!-- ================= 3. PROJECTS ================= -->
    <h2>&gt; PROJECTS</h2>
    <section class="projects">

      <!-- EDIT: each card = one project. Change href (link), the title, text and tag. -->
      <a class="card box" href="https://github.com/sivanesh-ai" target="_blank" rel="noopener">
        <div class="icon" style="--c1:#7a2a12; --c2:#ff6a3d"></div>
        <div>
          <h3>VST Fitness World</h3>
          <p>Multi-page website concept for a gym in Chennai.</p>
          <span class="tag">&gt; HTML</span>
        </div>
      </a>

      <a class="card box" href="https://github.com/sivanesh-ai" target="_blank" rel="noopener">
        <div class="icon" style="--c1:#0b3a5c; --c2:#3d9bff"></div>
        <div>
          <h3>Pocket Money Saver</h3>
          <p>A project in progress.</p>
          <span class="tag">&gt; Java</span>
        </div>
      </a>

      <a class="card box" href="https://github.com/sivanesh-ai" target="_blank" rel="noopener">
        <div class="icon" style="--c1:#3b1a5c; --c2:#b06bff"></div>
        <div>
          <h3>Gym Overload Tracker</h3>
          <p>A project in progress.</p>
          <span class="tag">&gt; Java</span>
        </div>
      </a>

      <a class="card box" href="https://github.com/sivanesh-ai/Git-Practice" target="_blank" rel="noopener">
        <div class="icon" style="--c1:#2b2f36; --c2:#8b949e"></div>
        <div>
          <h3>Git-Practice</h3>
          <p>My first Git and GitHub assignment.</p>
          <span class="tag">&gt; Git</span>
        </div>
      </a>

    </section>

    <!-- ================= 4. ACTIVITY ================= -->
    <h2>&gt; ACTIVITY</h2>
    <section class="box activity">
      <div class="heat" id="heat" aria-label="Activity heatmap"></div>
      <div class="numbers">
        <!-- EDIT: your streak numbers -->
        <div>CURRENT STREAK<b>1 day</b></div>
        <div>BEST STREAK<b>2 days</b></div>
        <div>THIS YEAR<b>18</b></div>
      </div>
    </section>

    <!-- ================= 5. FOOTER ================= -->
    <footer>
      Pixel Studio - made with <a href="https://github.com/sivanesh-ai">GitHub</a>
    </footer>

  </main>

  <!-- Tiny script that draws the heatmap squares (20 weeks x 7 days = 140 squares). -->
  <script>
    // EDIT: day number (0-139) : brightness (1 = light, 2 = medium, 3 = bright).
    // The last squares are the most recent days.
    var activity = { 112: 1, 119: 2, 126: 1, 132: 2, 133: 3, 138: 1, 139: 3 };

    var heat = document.getElementById("heat");
    for (var i = 0; i < 140; i++) {
      var cell = document.createElement("div");
      cell.className = "cell" + (activity[i] ? " l" + activity[i] : "");
      heat.appendChild(cell);
    }
  </script>
</body>
</html>
