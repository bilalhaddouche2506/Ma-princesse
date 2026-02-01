<!doctype html>
<html lang="fr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>💘 Question importante</title>

  <style>
    body{
      margin:0;
      min-height:100vh;
      display:flex;
      justify-content:center;
      align-items:center;
      font-family: system-ui, sans-serif;
      background: radial-gradient(circle at top, #ffb6d5, #0b0b12);
      overflow:hidden;
      color:white;
    }

    .card{
      width:min(600px,90vw);
      background: rgba(255,255,255,0.12);
      border: 1px solid rgba(255,255,255,0.25);
      border-radius: 22px;
      padding: 28px;
      text-align:center;
      backdrop-filter: blur(15px);
      box-shadow: 0 20px 60px rgba(0,0,0,0.4);
    }

    h1{
      font-size: clamp(26px,4vw,42px);
      margin-bottom: 10px;
    }

    p{
      color: rgba(255,255,255,0.8);
      margin-bottom: 20px;
    }

    .chips{
      display:flex;
      flex-wrap:wrap;
      justify-content:center;
      gap:10px;
      margin-bottom:20px;
    }

    .chip{
      padding:10px 14px;
      border-radius:999px;
      border:1px solid rgba(255,255,255,0.25);
      background: rgba(255,255,255,0.08);
      font-size:14px;
    }

    .btns{
      position:relative;
      height:140px;
      display:flex;
      justify-content:center;
      align-items:center;
      gap:15px;
    }

    button{
      border:0;
      padding:14px 18px;
      border-radius:16px;
      font-size:18px;
      cursor:pointer;
      font-weight:700;
    }

    #yes{
      background: linear-gradient(135deg,#ff2d7a,#ff77aa);
      color:white;
      box-shadow: 0 12px 30px rgba(255,45,122,0.4);
    }

    #no{
      position:absolute;
      left:60%;
      top:55%;
      transform:translate(-50%,-50%);
      background: rgba(255,255,255,0.12);
      border:1px solid rgba(255,255,255,0.25);
      color:white;
    }

    /* Overlay résultat */
    .overlay{
      position:fixed;
      inset:0;
      background: rgba(0,0,0,0.6);
      display:none;
      justify-content:center;
      align-items:center;
    }

    .overlay.show{
      display:flex;
    }

    .modal{
      background: rgba(15,15,25,0.9);
      padding:28px;
      border-radius:22px;
      text-align:center;
      width:min(520px,92vw);
      border:1px solid rgba(255,255,255,0.2);
    }

    canvas{
      position:fixed;
      inset:0;
      pointer-events:none;
    }
  </style>
</head>

<body>

<canvas id="confetti"></canvas>

<div class="card">
  <h1>Sihem… veux-tu être ma Valentine ? 💘</h1>
  <p>Ma Princesse, j’ai prévu un truc carré 😌</p>

  <div class="chips">
    <div class="chip">✨ Plan : Date surprise + dessert + petit cadeau</div>
    <div class="chip">📍 Restaurant à Paris</div>
  </div>

  <div class="btns" id="zone">
    <button id="yes">Oui 💖</button>
    <button id="no">Non 🙃</button>
  </div>
</div>

<div class="overlay" id="overlay">
  <div class="modal">
    <h1>YEEEES 😭💖</h1>
    <p>Ok c’est officiel Ma Princesse…</p>
    <p>📍 Restaurant à Paris</p>
    <p>✨ Date surprise + dessert + petit cadeau</p>
    <p>Je suis trop heureux 🫶</p>
  </div>
</div>

<script>
  // Bouton Non qui fuit
  const noBtn = document.getElementById("no");
  const zone = document.getElementById("zone");

  function moveNo(){
    const rect = zone.getBoundingClientRect();
    const x = Math.random() * (rect.width - noBtn.offsetWidth);
    const y = Math.random() * (rect.height - noBtn.offsetHeight);
    noBtn.style.left = x + "px";
    noBtn.style.top = y + "px";
    noBtn.style.transform = "translate(0,0)";
  }

  noBtn.addEventListener("mouseenter", moveNo);
  noBtn.addEventListener("touchstart", (e)=>{
    e.preventDefault();
    moveNo();
  });

  // Overlay + Confettis
  const yesBtn = document.getElementById("yes");
  const overlay = document.getElementById("overlay");

  const canvas = document.getElementById("confetti");
  const ctx = canvas.getContext("2d");

  canvas.width = window.innerWidth;
  canvas.height = window.innerHeight;

  let particles = [];

  function spawnConfetti(){
    particles=[];
    for(let i=0;i<180;i++){
      particles.push({
        x: Math.random()*canvas.width,
        y: -20,
        vy: 2+Math.random()*4,
        vx: -2+Math.random()*4,
        r: 3+Math.random()*4
      });
    }
  }

  function animate(){
    ctx.clearRect(0,0,canvas.width,canvas.height);
    particles.forEach(p=>{
      p.x += p.vx;
      p.y += p.vy;
      ctx.fillStyle="white";
      ctx.fillRect(p.x,p.y,p.r*2,p.r);
    });
    requestAnimationFrame(animate);
  }

  yesBtn.addEventListener("click", ()=>{
    overlay.classList.add("show");
    spawnConfetti();
    animate();
  });
</script>

</body>
</html>
