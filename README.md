# <!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For You 💖</title>
<style>
body {
  margin: 0;
  font-family: 'Poppins', sans-serif;
  background: linear-gradient(135deg, #ff9a9e, #fad0c4);
  color: white;
  text-align: center;
  overflow: hidden;
}
.container {
  height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  padding: 20px;
}
h1 {
  font-size: 1.9rem;
  max-width: 340px;
  line-height: 1.5;
}
button {
  margin: 10px;
  padding: 12px 24px;
  border: none;
  border-radius: 25px;
  background: white;
  color: #ff4d6d;
  font-size: 1rem;
  cursor: pointer;
}
#noBtn {
  position: absolute;
}
img {
  width: 220px;
  height: 280px;
  border-radius: 15px;
  margin-top: 15px;
  display: none;
  box-shadow: 0 10px 25px rgba(0,0,0,0.3);
}
.note {
  margin-top: 12px;
  font-size: 1.2rem;
  max-width: 300px;
  opacity: 0;
  transition: 1s;
}
.note.show {
  opacity: 1;
}
.final {
  display: none;
  font-size: 1.7rem;
}
.glow {
  text-shadow: 0 0 10px #fff, 0 0 20px #ff4d6d;
  animation: glow 2s infinite alternate;
}
@keyframes glow {
  from { text-shadow: 0 0 10px #fff; }
  to { text-shadow: 0 0 25px #ff4d6d; }
}
canvas {
  position: fixed;
  top: 0;
  left: 0;
}
</style>
</head>
<body>

<div class="container" id="main">
  <h1 id="text">hey… wait a second 💭</h1>
  <img id="photo">
  <div class="note" id="note"></div>
  <div>
    <button onclick="next()">okay
