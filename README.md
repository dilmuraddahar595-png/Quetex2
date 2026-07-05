<!DOCTYPE html>
<html>
<head>
  <title>My Website</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
  <div class="logo">MySite</div>

  <div class="lang">
    <button onclick="toggleLang()">English 🌍</button>
    <div id="langMenu" class="hidden">
      <a href="#">English</a>
      <a href="#">Urdu</a>
      <a href="#">Hindi</a>
    </div>
  </div>

  <button onclick="toggleMenu()">☰</button>
</header>

<script src="script.js"></script>
</body>
</html>
