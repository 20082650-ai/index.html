# index.html
inspirado en la clasica recopilacion de "DIGITAL ez LG"
html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Digital ez LG - Menú Retro</title>
  <link href="https://googleapis.com" rel="stylesheet">
  <link href="https://unpkg.com" rel="stylesheet" />
  <style>
    body {
      background-color: #050b1a;
      color: #ffffff;
      font-family: 'Press Start 2P', cursive;
      padding: 1.5rem;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      margin: 0;
    }
    .tv-screen {
      max-width: 720px;
      width: 100%;
      background-color: #0b1c47 !important;
      border-color: #ffffff !important;
      box-shadow: 0 0 25px rgba(15, 65, 180, 0.6);
    }
    .header-logo {
      text-align: center;
      color: #ff3b5c;
      text-shadow: 3px 3px #000000;
      margin-bottom: 1rem;
      font-size: 1.6rem;
    }
    .header-logo span {
      color: #ffffff;
      font-size: 0.9em;
    }
    .subtitulo {
      font-size: 0.75rem;
      color: #ffd166;
      text-align: center;
      margin-bottom: 1.5rem;
    }
    .game-list {
      list-style: none;
      padding: 0;
      margin: 0;
    }
    .game-list li {
      margin: 12px 0;
    }
    .game-btn {
      width: 100%;
      text-align: left;
      font-size: 0.85rem;
    }
    .pantalla-estado {
      margin-top: 20px;
      text-align: center;
      background-color: #050b1a !important;
    }
    .controles-ayuda {
      font-size: 0.6rem;
      color: #8d99ae;
      text-align: center;
      margin-top: 15px;
    }
  </style>
</head>
<body>

  <div class="nes-container is-dark with-title tv-screen">
    <p class="title">CH 03 - GAME MODE</p>
    
    <h1 class="header-logo">Digital ez <span>LG</span></h1>
    <p class="subtitulo">SELECT GAME (1-6)</p>

    <ul class="game-list" id="lista-juegos">
      <li><button class="nes-btn is-warning game-btn" onclick="seleccionar(0)">► 01. BLOCK!! BLOCK!!</button></li>
      <li><button class="nes-btn game-btn" onclick="seleccionar(1)">  02. LASER MAN</button></li>
      <li><button class="nes-btn game-btn" onclick="seleccionar(2)">  03. SPACE ROCKET</button></li>
      <li><button class="nes-btn game-btn" onclick="seleccionar(3)">  04. CAR RACING</button></li>
      <li><button class="nes-btn game-btn" onclick="seleccionar(4)">  05. LG CHESS</button></li>
      <li><button class="nes-btn game-btn" onclick="seleccionar(5)">  06. BOMB MAN</button></li>
    </ul>

    <div class="nes-container is-rounded is-dark pantalla-estado">
      <p id="estado" style="font-size: 0.75rem; color: #4cc9f0; margin: 0;">LISTO: BLOCK!! BLOCK!!</p>
    </div>

    <p class="controles-ayuda">USA FLECHAS ARRIBA/ABAJO + ENTER O HAZ CLIC</p>
  </div>

  <script>
    const juegos = [
      "BLOCK!! BLOCK!!",
      "LASER MAN",
      "SPACE ROCKET",
      "CAR RACING",
      "LG CHESS",
      "BOMB MAN"
    ];
    let indiceActual = 0;
    const botones = document.querySelectorAll('.game-btn');
    const textoEstado = document.getElementById('estado');

    function actualizarMenu() {
      botones.forEach((btn, i) => {
        if (i === indiceActual) {
          btn.classList.add('is-warning');
          btn.innerText = `► 0${i + 1}. ${juegos[i]}`;
        } else {
          btn.classList.remove('is-warning');
          btn.innerText = `  0${i + 1}. ${juegos[i]}`;
        }
      });
      textoEstado.innerText = `SELECCIONADO: ${juegos[indiceActual]}`;
    }

    function seleccionar(indice) {
      indiceActual = indice;
      actualizarMenu();
      textoEstado.style.color = "#06d6a0";
      textoEstado.innerText = `CARGANDO ${juegos[indiceActual]}...`;
    }

    document.addEventListener('keydown', (e) => {
      if (e.key === 'ArrowDown') {
        indiceActual = (indiceActual + 1) % juegos.length;
        textoEstado.style.color = "#4cc9f0";
        actualizarMenu();
      } else if (e.key === 'ArrowUp') {
        indiceActual = (indiceActual - 1 + juegos.length) % juegos.length;
        textoEstado.style.color = "#4cc9f0";
        actualizarMenu();
      } else if (e.key === 'Enter') {
        seleccionar(indiceActual);
      }
    });
  </script>

</body>
</html>
