<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>8-Ball P2P - Versão Final</title>
    <script src="https://unpkg.com/peerjs@1.5.2/dist/peerjs.min.js"></script>
    <style>
        * { box-sizing: border-box; -webkit-touch-callout: none; -webkit-user-select: none; user-select: none; }
        body { margin: 0; background: #0a2414; color: white; font-family: 'Segoe UI', sans-serif; display: flex; flex-direction: column; align-items: center; height: 100vh; overflow: hidden; touch-action: none; }
        
        #ui { display: flex; justify-content: space-around; align-items: center; width: 100%; height: 60px; background: #1b4d2e; border-bottom: 3px solid #05120a; font-weight: bold; z-index: 5; }
        
        #menu { position: absolute; background: rgba(0,0,0,0.95); padding: 25px; border-radius: 20px; z-index: 100; text-align: center; width: 90%; max-width: 380px; top: 50%; transform: translateY(-50%); border: 2px solid #4caf50; }
        
        .id-container { display: flex; align-items: center; background: #1a1a1a; padding: 5px 10px; border-radius: 10px; margin: 15px 0; border: 1px solid #333; }
        #my-id { flex-grow: 1; font-family: monospace; color: #fbc02d; font-size: 14px; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
        .copy-btn { background: #4caf50; color: white; border: none; padding: 8px 12px; border-radius: 6px; cursor: pointer; font-size: 11px; font-weight: bold; margin-left: 5px; }

        canvas { background: #2e7d32; border: 10px solid #3e2723; border-radius: 20px; box-shadow: inset 0 0 50px rgba(0,0,0,0.6); touch-action: none; max-width: 95vw; max-height: 75vh; }
        
        input { padding: 12px; width: 100%; margin: 10px 0; border-radius: 10px; border: none; font-size: 16px; text-align: center; }
        .main-btn { padding: 14px 20px; background: #fbc02d; border: none; border-radius: 10px; cursor: pointer; font-weight: bold; width: 100%; font-size: 16px; color: #1a1a1a; }
        
        #start-btn { display: none; background: #4caf50; color: white; margin-top: 10px; }
        .active-p { color: #fbc02d; scale: 1.1; transition: 0.3s; }
    </style>
</head>
<body>

<div id="ui">
    <div id="p1-ui">P1 (Host): <span id="s1">0</span></div>
    <div id="turn-msg" style="color:#fbc02d">Aguardando...</div>
    <div id="p2-ui">P2 (Convidado): <span id="s2">0</span></div>
</div>

<div id="menu">
    <h2 style="margin:0 0 10px 0; color:#4caf50;">POOL ONLINE</h2>
    <div class="id-container">
        <span id="my-id">A gerar ID...</span>
        <button class="copy-btn" onclick="copyID()">COPIAR</button>
    </div>
    <input type="text" id="join-id" placeholder="ID do Amigo">
    <button class="main-btn" onclick="connect()">CONECTAR</button>
    <button id="start-btn" class="main-btn" onclick="startGame()">INICIAR PARTIDA</button>
    <p id="status" style="font-size: 12px; color: #888; margin-top: 10px;">Convidado sempre começa.</p>
</div>

<canvas id="game"></canvas>

<script>
const canvas = document.getElementById('game');
const ctx = canvas.getContext('2d');
const peer = new Peer();
let conn, balls = [], holes = [], isHost = false, myPlayerNum = 0;
let currentPlayer = 2, scores = { 1: 0, 2: 0 }, isAiming = false;
let mousePos = { x: 0, y: 0 }, gameStarted = false;
const ballRadius = 10, friction = 0.985;

function copyID() {
    const id = document.getElementById('my-id').innerText;
    navigator.clipboard.writeText(id);
    const btn = document.querySelector('.copy-btn');
    btn.innerText = "OK!";
    setTimeout(() => btn.innerText = "COPIAR", 2000);
}

function resize() {
    canvas.height = Math.min(window.innerHeight - 100, 600);
    canvas.width = canvas.height * 0.55;
    holes = [
        {x:0, y:0}, {x:canvas.width/2, y:0}, {x:canvas.width, y:0},
        {x:0, y:canvas.height}, {x:canvas.width/2, y:canvas.height}, {x:canvas.width, y:canvas.height}
    ];
}
window.addEventListener('resize', resize);
resize();

peer.on('open', id => document.getElementById('my-id').innerText = id);
peer.on('connection', c => {
    conn = c; isHost = true; myPlayerNum = 1;
    document.getElementById('start-btn').style.display = 'block';
    setupComm();
});

function connect() {
    conn = peer.connect(document.getElementById('join-id').value.trim());
    myPlayerNum = 2; setupComm();
}

function setupComm() {
    conn.on('open', () => {
        initTable();
        if(isHost) setInterval(() => { if(gameStarted) sync(); }, 25);
    });
    conn.on('data', data => {
        if(data.type === 'start') { gameStarted = true; document.getElementById('menu').style.display = 'none'; }
        if(data.type === 'sync') { balls = data.balls; currentPlayer = data.currentPlayer; scores = data.scores; }
        if(data.type === 'shoot') applyShoot(data.val);
    });
}

function startGame() {
    gameStarted = true; conn.send({ type: 'start' });
    document.getElementById('menu').style.display = 'none';
}

function sync() { conn.send({ type: 'sync', balls, currentPlayer, scores }); }

function initTable() {
    if(!isHost) return;
    balls = [{ x: canvas.width/2, y: canvas.height * 0.75, dx: 0, dy: 0, color: 'white', id: 0 }];
    let idCount = 1;
    for(let r=0; r<4; r++) {
        for(let c=0; c<=r; c++) {
            balls.push({
                x: (canvas.width/2) + (c*22) - (r*11), y: (canvas.height*0.25) - (r*19),
                dx:0, dy:0, color: idCount===5?'black':(idCount%2===0?'#e53935':'#ffeb3b'), id: idCount++
            });
        }
    }
}

function applyShoot(val) {
    const white = balls.find(b => b.id === 0);
    if(white) { white.dx = val.dx; white.dy = val.dy; }
    currentPlayer = (currentPlayer === 1) ? 2 : 1;
}

function update() {
    ctx.clearRect(0,0,canvas.width,canvas.height);
    ctx.fillStyle = '#05120a';
    holes.forEach(h => { ctx.beginPath(); ctx.arc(h.x, h.y, 22, 0, Math.PI*2); ctx.fill(); });

    let moving = false;
    for(let i = balls.length - 1; i >= 0; i--) {
        let b = balls[i];
        b.x += b.dx; b.y += b.dy;
        b.dx *= friction; b.dy *= friction;
        if(Math.hypot(b.dx, b.dy) < 0.15) { b.dx = 0; b.dy = 0; } else { moving = true; }

        if(b.x < ballRadius || b.x > canvas.width - ballRadius) { b.dx *= -0.7; b.x = b.x < ballRadius ? ballRadius : canvas.width - ballRadius; }
        if(b.y < ballRadius || b.y > canvas.height - ballRadius) { b.dy *= -0.7; b.y = b.y < ballRadius ? ballRadius : canvas.height - ballRadius; }

        holes.forEach(h => {
            if(Math.hypot(b.x - h.x, b.y - h.y) < 22) {
                if(b.id === 0) { b.x = canvas.width/2; b.y = canvas.height*0.75; b.dx=0; b.dy=0; }
                else { balls.splice(i, 1); if(isHost) scores[currentPlayer===1?2:1]++; }
            }
        });

        for(let j=i-1; j>=0; j--) {
            let b2 = balls[j];
            let d = Math.hypot(b2.x - b.x, b2.y - b.y);
            if(d < ballRadius*2) {
                let ang = Math.atan2(b2.y - b.y, b2.x - b.x);
                let over = (ballRadius*2 - d)/2;
                b.x -= Math.cos(ang)*over; b.y -= Math.sin(ang)*over;
                b2.x += Math.cos(ang)*over; b2.y += Math.sin(ang)*over;
                let p = (b.dx * Math.cos(ang) + b.dy * Math.sin(ang) - b2.dx * Math.cos(ang) - b2.dy * Math.sin(ang));
                b.dx -= p * Math.cos(ang); b.dy -= p * Math.sin(ang);
                b2.dx += p * Math.cos(ang); b2.dy += p * Math.sin(ang);
            }
        }
        ctx.beginPath(); ctx.arc(b.x, b.y, ballRadius, 0, Math.PI*2);
        ctx.fillStyle = b.color; ctx.fill();
        ctx.strokeStyle = 'rgba(0,0,0,0.5)'; ctx.stroke();
    }

    const white = balls.find(b => b.id === 0);
    // TRAVA: Só mostra o taco se a bola estiver parada
    if(isAiming && white && !moving) {
        let dist = Math.hypot(white.x - mousePos.x, white.y - mousePos.y);
        let angle = Math.atan2(mousePos.y - white.y, mousePos.x - white.x);
        ctx.beginPath(); ctx.setLineDash([5,5]); ctx.strokeStyle = "white";
        ctx.moveTo(white.x, white.y); ctx.lineTo(white.x - Math.cos(angle)*100, white.y - Math.sin(angle)*100); ctx.stroke();
        ctx.setLineDash([]);
        ctx.save(); ctx.translate(white.x, white.y); ctx.rotate(angle);
        ctx.fillStyle = "#5d4037"; ctx.fillRect(15 + dist*0.1, -3, 120, 6); ctx.restore();
    }

    if(gameStarted) {
        document.getElementById('s1').innerText = scores[1];
        document.getElementById('s2').innerText = scores[2];
        document.getElementById('turn-msg').innerText = "Vez de P" + currentPlayer;
        document.getElementById('p1-ui').className = currentPlayer===1?'active-p':'';
        document.getElementById('p2-ui').className = currentPlayer===2?'active-p':'';
    }
    requestAnimationFrame(update);
}

function handleIn(e) {
    if(!gameStarted || currentPlayer !== myPlayerNum) return;
    const rect = canvas.getBoundingClientRect();
    const x = e.clientX || (e.touches && e.touches[0].clientX);
    const y = e.clientY || (e.touches && e.touches[0].clientY);
    mousePos = { x: x - rect.left, y: y - rect.top };
    if(e.type==='mousedown' || e.type==='touchstart') isAiming = true;
}

function handleOut() {
    if(!isAiming) return;
    const white = balls.find(b => b.id === 0);
    if(white && Math.hypot(white.dx, white.dy) < 0.1) {
        const shot = { dx: (white.x - mousePos.x)*0.18, dy: (white.y - mousePos.y)*0.18 };
        applyShoot(shot);
        if(conn) conn.send({ type: 'shoot', val: shot });
    }
    isAiming = false; // TRAVA IMEDIATA
}

canvas.addEventListener('mousedown', handleIn);
canvas.addEventListener('touchstart', e => { e.preventDefault(); handleIn(e); }, {passive: false});
window.addEventListener('mousemove', handleIn);
window.addEventListener('touchmove', handleIn, {passive: false});
window.addEventListener('mouseup', handleOut);
window.addEventListener('touchend', handleOut);
update();
</script>
</body>
</html>
