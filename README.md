<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Be My Valentine 💖</title>

<style>
  body {
    margin: 0;
    font-family: 'Poppins', Arial, sans-serif;
    background: linear-gradient(135deg, #ff758c, #ff7eb3);
    height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    overflow: hidden;
  }

  .card {
    background: white;
    padding: 35px 25px;
    border-radius: 20px;
    text-align: center;
    box-shadow: 0 20px 40px rgba(0,0,0,0.25);
    width: 90%;
    max-width: 400px;
    position: relative;
  }

  h1 {
    margin-bottom: 15px;
    color: #ff4d6d;
  }

  p {
    margin-bottom: 25px;
    font-size: 16px;
  }

  button {
    padding: 12px 26px;
    font-size: 17px;
    border: none;
    border-radius: 30px;
    cursor: pointer;
    margin: 8px;
  }

  #yes {
    background: #ff4d6d;
    color: white;
  }

  #no {
    background: #ddd;
    position: absolute;
  }

  .heart {
    position: fixed;
    bottom: -20px;
    font-size: 20px;
    animation: float 4s linear infinite;
  }

  @keyframes float {
    from {
      transform: translateY(0);
      opacity: 1;
    }
    to {
      transform: translateY(-100vh);
      opacity: 0;
    }
  }
</style>
</head>

<body>

<div class="card" id="card">
  <h1>Will you be my Valentine? 💘</h1>
  <p>Only one answer is correct 😌</p>
  <button id="yes" onclick="yesClicked()">YES 💖</button>
  <button id="no" onmouseover="runAway()">NO 🙃</button>
</div>

<audio id="music">
  <source src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3" type="audio/mpeg">
</audio>

<script>
  let herName = prompt("Hey 👀 What's your name?");
  if (!herName) herName = "My Love";

  function yesClicked() {
    document.getElementById("music").play();

    document.body.innerHTML = `
      <div style="
        height:100vh;
        display:flex;
        justify-content:center;
        align-items:center;
        text-align:center;
        color:white;
        padding:20px;
      ">
        <div>
          <h1>YAYYY 💕</h1>
          <h2>${herName}, you just made me the happiest person 😍</h2>
          <p>Happy Valentine’s Day 💖💐</p>
        </div>
      </div>
    `;

    setInterval(createHeart, 300);
  }

  function runAway() {
    const noBtn = document.getElementById("no");
    const x = Math.random() * 250 - 125;
    const y = Math.random() * 250 - 125;
    noBtn.style.transform = `translate(${x}px, ${y}px)`;
  }

  function createHeart() {
    const heart = document.createElement("div");
    heart.className = "heart";
    heart.innerHTML = "💖";
    heart.style.left = Math.random() * 100 + "vw";
    heart.style.animationDuration = (Math.random() * 2 + 3) + "s";
    document.body.appendChild(heart);

    setTimeout(() => {
      heart.remove();
    }, 4000);
  }
</script>

</body>
</html>
