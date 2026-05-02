<!DOCTYPE html><html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Xuleco News: Broadcast Now</title>
  <style>
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: Arial, Helvetica, sans-serif;
      background: radial-gradient(circle at top, #17386f 0%, #071120 50%, #03060b 100%);
      color: white;
      min-height: 100vh;
      overflow-x: hidden;
    }.game {
  width: min(1100px, 96vw);
  margin: 0 auto;
  padding: 18px;
}

.topbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 12px;
  margin-bottom: 16px;
}

.logo {
  display: flex;
  align-items: center;
  gap: 12px;
}

.logo-badge {
  width: 64px;
  height: 64px;
  border-radius: 18px;
  background: linear-gradient(135deg, #ff2b2b, #ffb300);
  display: grid;
  place-items: center;
  font-weight: 900;
  font-size: 24px;
  box-shadow: 0 0 28px rgba(255, 81, 0, .45);
}

h1 { margin: 0; font-size: clamp(24px, 4vw, 42px); line-height: 1; }
.subtitle { color: #b9d7ff; font-size: 14px; margin-top: 6px; }

.clock {
  background: rgba(255,255,255,.1);
  border: 1px solid rgba(255,255,255,.18);
  border-radius: 16px;
  padding: 12px 16px;
  text-align: right;
  min-width: 140px;
}

.screen {
  display: grid;
  grid-template-columns: 1.3fr .7fr;
  gap: 16px;
}

.panel {
  background: rgba(6, 14, 28, .84);
  border: 1px solid rgba(255,255,255,.14);
  border-radius: 22px;
  box-shadow: 0 18px 60px rgba(0,0,0,.35);
  overflow: hidden;
}

.broadcast {
  min-height: 460px;
  position: relative;
  background: linear-gradient(180deg, #12325f, #07101f 64%);
}

.studio-bg {
  position: absolute;
  inset: 0;
  background:
    linear-gradient(90deg, rgba(255,255,255,.05) 1px, transparent 1px),
    linear-gradient(0deg, rgba(255,255,255,.05) 1px, transparent 1px);
  background-size: 60px 60px;
  opacity: .45;
}

.live-tag {
  position: absolute;
  top: 18px;
  left: 18px;
  background: #e91515;
  color: white;
  font-weight: 900;
  padding: 8px 14px;
  border-radius: 999px;
  box-shadow: 0 0 18px rgba(233,21,21,.6);
  animation: pulse 1s infinite alternate;
}

@keyframes pulse { from { transform: scale(1); } to { transform: scale(1.04); } }

.anchor {
  position: absolute;
  left: 50%;
  bottom: 92px;
  transform: translateX(-50%);
  width: 190px;
  height: 240px;
  border-radius: 95px 95px 38px 38px;
  background: linear-gradient(180deg, #f2c28b 0 26%, #202842 26% 100%);
  border: 4px solid rgba(255,255,255,.18);
  display: grid;
  place-items: start center;
  padding-top: 28px;
  box-shadow: 0 22px 35px rgba(0,0,0,.45);
}

.face {
  width: 100px;
  height: 78px;
  background: #ffd09a;
  border-radius: 48% 48% 45% 45%;
  position: relative;
}

.face::before, .face::after {
  content: "";
  position: absolute;
  top: 32px;
  width: 10px;
  height: 10px;
  background: #101010;
  border-radius: 50%;
}
.face::before { left: 26px; }
.face::after { right: 26px; }

.mouth {
  position: absolute;
  left: 50%;
  bottom: 16px;
  transform: translateX(-50%);
  width: 36px;
  height: 10px;
  border-bottom: 4px solid #7a251e;
  border-radius: 50%;
}

.desk {
  position: absolute;
  left: 8%;
  right: 8%;
  bottom: 24px;
  height: 95px;
  background: linear-gradient(180deg, #ffffff, #b7c9e6);
  border-radius: 22px;
  border: 5px solid #1c3b70;
  display: grid;
  place-items: center;
  color: #0a244b;
  font-weight: 900;
  font-size: 28px;
  letter-spacing: 1px;
}

.lower-third {
  position: absolute;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(90deg, #c90000, #ffb000);
  color: white;
  padding: 10px 18px;
  font-weight: 900;
  display: flex;
  justify-content: space-between;
  gap: 12px;
}

.side { padding: 16px; }

.stat {
  margin-bottom: 14px;
}

.stat-row {
  display: flex;
  justify-content: space-between;
  font-weight: 700;
  margin-bottom: 6px;
}

.bar {
  height: 12px;
  border-radius: 999px;
  background: rgba(255,255,255,.15);
  overflow: hidden;
}

.fill {
  height: 100%;
  width: 50%;
  border-radius: inherit;
  background: linear-gradient(90deg, #1ee3ff, #ffe600);
  transition: width .25s ease;
}

.newsroom {
  margin-top: 16px;
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 12px;
}

button {
  border: 0;
  border-radius: 16px;
  padding: 14px 12px;
  color: white;
  font-weight: 900;
  cursor: pointer;
  background: linear-gradient(180deg, #1e78ff, #0d3d92);
  box-shadow: 0 8px 18px rgba(0,0,0,.25);
  transition: transform .12s ease, filter .12s ease;
}

button:hover { transform: translateY(-2px); filter: brightness(1.12); }
button:disabled { opacity: .45; cursor: not-allowed; transform: none; }

.danger { background: linear-gradient(180deg, #ff3434, #8e1010); }
.gold { background: linear-gradient(180deg, #ffb300, #b66a00); }
.green { background: linear-gradient(180deg, #12c979, #087044); }

.event-box {
  margin-top: 16px;
  padding: 16px;
  min-height: 126px;
}

.event-title { color: #ffdd57; font-weight: 900; margin-bottom: 8px; }
.event-text { color: #e7f1ff; line-height: 1.45; }

.ticker {
  margin-top: 16px;
  overflow: hidden;
  border-radius: 16px;
  background: #05080f;
  border: 1px solid rgba(255,255,255,.14);
  white-space: nowrap;
}

.ticker span {
  display: inline-block;
  padding: 12px 0;
  animation: ticker 18s linear infinite;
}

@keyframes ticker {
  from { transform: translateX(100%); }
  to { transform: translateX(-100%); }
}

.start-screen, .end-screen {
  position: fixed;
  inset: 0;
  z-index: 20;
  background: radial-gradient(circle at top, #194b91, #05070d 70%);
  display: grid;
  place-items: center;
  padding: 20px;
}

.start-card, .end-card {
  width: min(720px, 94vw);
  background: rgba(0,0,0,.55);
  border: 1px solid rgba(255,255,255,.18);
  border-radius: 28px;
  padding: 28px;
  text-align: center;
  box-shadow: 0 20px 80px rgba(0,0,0,.55);
}

.start-card h2, .end-card h2 { font-size: clamp(34px, 7vw, 68px); margin: 0 0 10px; }
.start-card p, .end-card p { color: #c9dcff; line-height: 1.5; }

.hidden { display: none; }

@media (max-width: 820px) {
  .screen { grid-template-columns: 1fr; }
  .newsroom { grid-template-columns: 1fr 1fr; }
  .broadcast { min-height: 420px; }
}

  </style>
</head>
<body>
  <div id="start" class="start-screen">
    <div class="start-card">
      <div class="logo-badge" style="margin:0 auto 18px;">XN</div>
      <h2>Xuleco News</h2>
      <h1>Broadcast Now</h1>
      <p>Você é o diretor de transmissão da Xuleco News. Segure a audiência, mantenha a credibilidade e não deixe a energia do estúdio acabar antes do fim do jornal.</p>
      <button class="green" onclick="startGame()">INICIAR TRANSMISSÃO</button>
    </div>
  </div>  <div id="end" class="end-screen hidden">
    <div class="end-card">
      <h2 id="endTitle">Fim da transmissão</h2>
      <p id="endText"></p>
      <button onclick="location.reload()">JOGAR DE NOVO</button>
    </div>
  </div>  <main class="game">
    <header class="topbar">
      <div class="logo">
        <div class="logo-badge">XN</div>
        <div>
          <h1>Xuleco News</h1>
          <div class="subtitle">Broadcast Now • Controle da emissora ao vivo</div>
        </div>
      </div>
      <div class="clock">
        <b id="timer">05:00</b><br />
        <small>tempo no ar</small>
      </div>
    </header><section class="screen">
  <div class="panel broadcast">
    <div class="studio-bg"></div>
    <div class="live-tag">● AO VIVO</div>
    <div class="anchor"><div class="face"><div class="mouth"></div></div></div>
    <div class="desk">XULECO NEWS</div>
    <div class="lower-third">
      <div id="headline">Plantão: transmissão iniciando</div>
      <div>CANAL 100.10</div>
    </div>
  </div>

  <aside class="panel side">
    <div class="stat">
      <div class="stat-row"><span>Audiência</span><span id="audienceTxt">50%</span></div>
      <div class="bar"><div id="audience" class="fill"></div></div>
    </div>
    <div class="stat">
      <div class="stat-row"><span>Credibilidade</span><span id="credTxt">50%</span></div>
      <div class="bar"><div id="cred" class="fill"></div></div>
    </div>
    <div class="stat">
      <div class="stat-row"><span>Energia</span><span id="energyTxt">75%</span></div>
      <div class="bar"><div id="energy" class="fill"></div></div>
    </div>
    <div class="stat">
      <div class="stat-row"><span>Caos no estúdio</span><span id="chaosTxt">20%</span></div>
      <div class="bar"><div id="chaos" class="fill"></div></div>
    </div>
  </aside>
</section>

<section class="newsroom">
  <button onclick="action('breaking')">DAR PLANTÃO</button>
  <button class="gold" onclick="action('verify')">CHECAR FONTES</button>
  <button class="green" onclick="action('interview')">ENTREVISTA AO VIVO</button>
  <button onclick="action('weather')">PREVISÃO DO TEMPO</button>
  <button class="danger" onclick="action('panic')">COBRIR URGÊNCIA</button>
  <button class="gold" onclick="action('calm')">ACALMAR EQUIPE</button>
</section>

<section class="panel event-box">
  <div class="event-title" id="eventTitle">Controle da redação</div>
  <div class="event-text" id="eventText">Escolha ações para manter a transmissão forte até o fim.</div>
</section>

<div class="ticker"><span id="tickerText">Últimas notícias: Xuleco News estreia nova bancada • Operador de câmera derruba café • Público aguarda o plantão especial • </span></div>

  </main>  <script>
    let time = 300;
    let running = false;
    let stats = {
      audience: 50,
      cred: 50,
      energy: 75,
      chaos: 20
    };

    const headlines = [
      'Prefeitura Xulecana anuncia novo parque central',
      'Trânsito intenso perto da Ponte do Bigode',
      'Festival de Pizza começa hoje no centro',
      'Time Aldeões Xulecos vence clássico histórico',
      'Rádio local testa frequência experimental 100.10',
      'Moradores relatam luz misteriosa no Vale do Sonho'
    ];

    function clamp(v) { return Math.max(0, Math.min(100, Math.round(v))); }

    function updateUI() {
      for (const key in stats) stats[key] = clamp(stats[key]);
      document.getElementById('audience').style.width = stats.audience + '%';
      document.getElementById('cred').style.width = stats.cred + '%';
      document.getElementById('energy').style.width = stats.energy + '%';
      document.getElementById('chaos').style.width = stats.chaos + '%';
      document.getElementById('audienceTxt').textContent = stats.audience + '%';
      document.getElementById('credTxt').textContent = stats.cred + '%';
      document.getElementById('energyTxt').textContent = stats.energy + '%';
      document.getElementById('chaosTxt').textContent = stats.chaos + '%';

      const m = String(Math.floor(time / 60)).padStart(2, '0');
      const s = String(time % 60).padStart(2, '0');
      document.getElementById('timer').textContent = `${m}:${s}`;
    }

    function startGame() {
      document.getElementById('start').classList.add('hidden');
      running = true;
      updateUI();
      gameLoop();
      eventLoop();
    }

    function action(type) {
      if (!running) return;
      const eventTitle = document.getElementById('eventTitle');
      const eventText = document.getElementById('eventText');

      if (type === 'breaking') {
        stats.audience += 12; stats.cred -= 4; stats.energy -= 8; stats.chaos += 8;
        setHeadline('PLANTÃO: notícia urgente entra no ar');
        eventTitle.textContent = 'Plantão ativado';
        eventText.textContent = 'A audiência subiu rápido, mas a redação ficou mais caótica. Use checagem para recuperar credibilidade.';
      }

      if (type === 'verify') {
        stats.cred += 13; stats.audience -= 3; stats.energy -= 5; stats.chaos -= 6;
        setHeadline('Fontes confirmadas pela equipe Xuleco News');
        eventTitle.textContent = 'Fontes checadas';
        eventText.textContent = 'A reportagem ficou mais confiável. O público pode achar menos explosivo, mas a credibilidade sobe.';
      }

      if (type === 'interview') {
        stats.audience += 7; stats.cred += 5; stats.energy -= 9; stats.chaos += 4;
        setHeadline('Convidado especial fala ao vivo na bancada');
        eventTitle.textContent = 'Entrevista ao vivo';
        eventText.textContent = 'Boa escolha. A entrevista segurou o público e trouxe informação nova.';
      }

      if (type === 'weather') {
        stats.audience += 3; stats.cred += 4; stats.energy -= 3; stats.chaos -= 3;
        setHeadline('Previsão: chuva forte no bairro Xuleco Norte');
        eventTitle.textContent = 'Previsão do tempo';
        eventText.textContent = 'Quadro seguro e útil. Não explode a audiência, mas estabiliza o jornal.';
      }

      if (type === 'panic') {
        stats.audience += 16; stats.cred -= 10; stats.energy -= 12; stats.chaos += 16;
        setHeadline('URGENTE: redação corre para cobrir novo fato');
        eventTitle.textContent = 'Urgência coberta';
        eventText.textContent = 'Deu pico de audiência, mas a transmissão ficou perigosa. Cuidado com o caos.';
      }

      if (type === 'calm') {
        stats.energy += 10; stats.chaos -= 14; stats.audience -= 2;
        setHeadline('Equipe reorganiza transmissão nos bastidores');
        eventTitle.textContent = 'Equipe acalmada';
        eventText.textContent = 'O controle voltou para a direção. A audiência caiu pouco, mas o estúdio respirou.';
      }

      updateUI();
      checkGameOver();
    }

    function setHeadline(text) {
      document.getElementById('headline').textContent = text;
    }

    function gameLoop() {
      const interval = setInterval(() => {
        if (!running) { clearInterval(interval); return; }
        time--;
        stats.energy -= .45;
        stats.chaos += .12;
        if (stats.cred < 35) stats.audience -= .15;
        if (stats.chaos > 70) stats.energy -= .2;
        updateUI();
        checkGameOver();
        if (time <= 0) endGame(true);
      }, 1000);
    }

    function eventLoop() {
      const interval = setInterval(() => {
        if (!running) { clearInterval(interval); return; }
        const headline = headlines[Math.floor(Math.random() * headlines.length)];
        setHeadline(headline);
        document.getElementById('tickerText').textContent = 'Últimas notícias: ' + headline + ' • Bastidores da redação seguem agitados • Canal 100.10 segue ao vivo • ';
        stats.audience += Math.random() * 6 - 2;
        stats.chaos += Math.random() * 8 - 2;
        updateUI();
      }, 15000);
    }

    function checkGameOver() {
      if (stats.energy <= 0) endGame(false, 'A energia do estúdio acabou. A transmissão caiu antes do encerramento.');
      if (stats.cred <= 0) endGame(false, 'A credibilidade zerou. O público não confiou mais no jornal.');
      if (stats.chaos >= 100) endGame(false, 'O caos tomou conta da redação. A direção perdeu o controle da transmissão.');
      if (stats.audience <= 0) endGame(false, 'A audiência abandonou o canal. A transmissão foi encerrada.');
    }

    function endGame(victory, customText) {
      running = false;
      document.getElementById('end').classList.remove('hidden');
      const score = Math.round(stats.audience + stats.cred + stats.energy - stats.chaos);
      document.getElementById('endTitle').textContent = victory ? 'Transmissão concluída!' : 'Transmissão interrompida';
      document.getElementById('endText').textContent = customText || `Você encerrou o jornal no ar. Pontuação final da emissora: ${score}.`;
    }
  </script></body>
</html>
