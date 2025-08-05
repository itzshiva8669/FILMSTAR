# FILMSTAR
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>FILMSTAR</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <h1>🎬 FILMSTAR</h1>
    <p>Watch | Rate | Download</p>
  </header>

  <div class="movie-card">
    <img src="https://m.media-amazon.com/images/I/81xA5dWz88L.jpg" alt="Pathaan Poster">
    <h2>Pathaan</h2>
    <p>⭐ 7.5/10</p>
    <p>A spy thriller starring Shah Rukh Khan.</p>
    <a href="https://www.youtube.com/watch?v=vqu4z34wENw" target="_blank">▶️ Trailer</a>
    <a href="https://drive.google.com/demo" target="_blank">📥 Download</a>
  </div>
</body>
</html>
body {
  margin: 0;
  background: #121212;
  font-family: sans-serif;
  color: white;
  text-align: center;
}

header {
  background-color: #1f1f1f;
  padding: 20px;
  box-shadow: 0 0 10px #000;
}

.movie-card {
  background: #222;
  padding: 15px;
  margin: 20px auto;
  width: 90%;
  max-width: 300px;
  border-radius: 10px;
  box-shadow: 0 0 10px #444;
  transition: transform 0.3s;
}

.movie-card:hover {
  transform: scale(1.03);
  box-shadow: 0 0 15px #f39c12;
}

img {
  width: 100%;
  border-radius: 10px;
}

a {
  color: #00f0ff;
  text-decoration: none;
  display: block;
  margin-top: 10px;
}
