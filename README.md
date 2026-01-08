# Happyanniversary-
/anniversary-website
 ├── index.html
 ├── style.css
 ├── script.js
 ├── music.mp3   (your song)
 └── images/
      ├── img1.jpg
      ├── img2.jpg
      └── img3.jpg
      <!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Happy Anniversary ❤️</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>

<!-- Background Music -->
<audio autoplay loop>
  <source src="music.mp3" type="audio/mpeg">
</audio>

<div class="container">
  <h1>Happy Anniversary My Love ❤️</h1>
  <p class="date">04 • 02 • 2021</p>

  <div class="message">
    <p>
      Four years ago, destiny smiled at me…  
      and gave me <span class="highlight">YOU</span>.
    </p>
    <p>
      Every laugh, every fight, every tear,  
      only made our love stronger 💞
    </p>
    <p class="fun">
      I promise to annoy you forever 😄  
      and love you even more 💖
    </p>
  </div>

  <button onclick="showGallery()">Click for Memories 📸</button>

  <div id="gallery" class="hidden">
    <h2>Our Beautiful Moments 💕</h2>
    <div class="photos">
      <img src="images/img1.jpg">
      <img src="images/img2.jpg">
      <img src="images/img3.jpg">
    </div>
  </div>

  <footer>
    <p>Forever Yours ❤️</p>
  </footer>
</div>

<script src="script.js"></script>
body {
  margin: 0;
  font-family: 'Poppins', sans-serif;
  background: linear-gradient(to right, #ff758c, #ff7eb3);
  color: white;
  text-align: center;
}

.container {
  padding: 30px;
}

h1 {
  font-size: 2.5rem;
  animation: fadeIn 2s ease-in;
}

.date {
  font-size: 1.2rem;
  margin-bottom: 20px;
}

.message p {
  font-size: 1.2rem;
  margin: 10px 0;
}

.highlight {
  color: #ffe600;
  font-weight: bold;
}

.fun {
  font-style: italic;
}

button {
  background: white;
  color: #ff4b7d;
  border: none;
  padding: 12px 20px;
  font-size: 1rem;
  border-radius: 25px;
  cursor: pointer;
  margin-top: 20px;
}

button:hover {
  transform: scale(1.05);
}

.hidden {
  display: none;
}

.photos {
  display: flex;
  justify-content: center;
  gap: 15px;
  flex-wrap: wrap;
}

.photos img {
  width: 200px;
  border-radius: 15px;
  box-shadow: 0 5px 15px rgba(0,0,0,0.3);
}

footer {
  margin-top: 40px;
  font-size: 1rem;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}function showGallery() {
  document.getElementById("gallery").classList.remove("hidden");
}
</html>
