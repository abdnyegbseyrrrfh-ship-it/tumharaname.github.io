<!-- index.html - बस एक फाइल, इसे browser में खोलो -->
<!doctype html>
<html lang="hi">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Meri Pehli Website</title>
  <link rel="stylesheet" href="styles.css" />
</head>
<body>
  <header class="site-header">
    <h1>Mera Naam — Meri Website</h1>
    <p class="tag">Portfolio • Contact • Projects</p>
  </header>

  <main class="content">
    <section class="about">
      <h2>About</h2>
      <p>Yeh ek seedha sa introduction hai. Main web dev seekh raha/rahi hoon aur yeh mera portfolio hai.</p>
    </section>

    <section class="projects">
      <h2>Projects</h2>
      <ul>
        <li>Project A — Short description</li>
        <li>Project B — Short description</li>
      </ul>
    </section>

    <section class="contact">
      <h2>Contact</h2>
      <p>Email: <a href="mailto:you@example.com">you@example.com</a></p>
    </section>
  </main>

  <footer class="site-footer">
    <p>© <span id="year"></span> Mera Naam</p>
  </footer>

  <script>
    document.getElementById('year').textContent = new Date().getFullYear();
  </script>
</body>
</html>
