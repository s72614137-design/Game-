<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Timber Master: Pro</title>
    <style>
        body { margin: 0; overflow: hidden; background: #2196F3; touch-action: none; font-family: 'Arial Black', sans-serif; user-select: none; }
        canvas { display: block; position: absolute; top: 0; left: 0; z-index: 1; }
        .ui-layer { position: absolute; top: 0; left: 0; width: 100%; height: 100%; z-index: 10; pointer-events: none; }
        .btn { pointer-events: auto; cursor: pointer; transition: 0.1s; border: none; outline: none; box-shadow: 0 4px #ccc; border-radius: 15px; font-family: inherit; }
        .btn:active { transform: scale(0.9); box-shadow: 0 2px #999; }
        .hidden { display: none !important; }

        .lvl-locked { background: #9e9e9e !important; opacity: 0.6; cursor: default !important; pointer-events: none !important; box-shadow: none !important; color: #666 !important; }
        /* Стиль для пройденных уровней */
        .lvl-completed { background: #e0e0e0 !important; opacity: 0.8; cursor: default !important; pointer-events: none !important; color: #4CAF50 !important; }

        .top-bar { position: absolute; top: 15px; left: 20px; display: flex; flex-direction: column; gap: 8px; }
        .stats { color: white; text-shadow: 2px 2px #000; font-size: 18px; }
        .sidebar { position: absolute; left: 15px; top: 50%; transform: translateY(-50%); display: flex; flex-direction: column; gap: 12px; }
        .side-btn { width: 70px; height: 70px; background: white; display: flex; flex-direction: column; align-items: center; justify-content: center; font-size: 10px; }

        #menu-center { position: absolute; top: 50%; left: 50%; transform: translate(-50%, -55%); width: 300px; pointer-events: auto; text-align: center; }
        .levels-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 10px; background: rgba(255,255,255,0.25); padding: 15px; border-radius: 25px; max-height: 250px; overflow-y: auto; backdrop-filter: blur(10px); }
        .lvl-box { width: 60px; height: 65px; background: white; border-radius: 12px; display: flex; flex-direction: column; align-items: center; justify-content: center; font-size: 18px; color: #333; }
        .lvl-box span { font-size: 10px; }
        .lvl-boss { background: #FFD700; border: 2px solid white; color: #8B4513; }
        .lvl-time { border: 2px solid #f44336; }

        .modal { position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%); background: white; border-radius: 30px; padding: 20px; width: 300px; border: 6px solid #2196F3; pointer-events: auto; z-index: 100; }
        .item-row { display: flex; align-items: center; justify-content: space-between; background: #f5f5f5; margin: 8px 0; padding: 10px; border-radius: 12px; }
        .close-btn { width: 100%; margin-top: 10px; padding: 12px; background: #f44336; color: white; border-radius: 15px; font-weight: bold; }

        .game-header { position: absolute; top: 20px; width: 100%; display: flex; flex-direction: column; align-items: center; }
        .task-box { background: white; padding: 8px 25px; border-radius: 20px; font-size: 22px; font-weight: bold; min-width: 80px; text-align: center; }
        .hearts { display: flex; gap: 6px; margin-top: 10px; }
        .heart { width: 24px; fill: #f44336; }
        .lost { opacity: 0.2; }
        #hp-bar-cont { width: 200px; height: 10px; background: #555; border: 2px solid white; margin-top: 5px; border-radius: 5px; overflow: hidden; }
        #hp-fill { width: 100%; height: 100%; background: #ffeb3b; transition: width 0.1s; }
    </style>
</head>
<body>

<canvas id="c"></canvas>

<div id="ui-menu" class="ui-layer">
    <div class="top-bar">
        <button class="btn" style="background:white; padding:8px 12px; font-size: 10px;" onclick="game.toggleLang()" id="lang-btn">LANG: EN</button>
        <div class="stats">BEST: <span id="m-best">0</span><br>🪙 <span id="m-coins">0</span></div>
    </div>
    <div class="sidebar">
        <button class="btn side-btn" onclick="game.openM('m-skins')">🎨<br><span id="t-skins">SKINS</span></button>
        <button class="btn side-btn" onclick="game.openM('m-trails')">🌈<br><span id="t-trails">TRAILS</span></button>
        <button class="btn side-btn" onclick="game.openM('m-settings')">⚙️<br><span id="t-opts">OPTS</span></button>
    </div>
    <div id="menu-center">
        <div id="title-text" style="color:white; font-size:24px; margin-bottom:12px;">LEVELS</div>
        <div class="levels-grid" id="lvl-grid"></div>
    </div>
</div>

<div id="ui-game" class="ui-layer hidden">
    <div class="game-header">
        <div class="task-box" id="task">0/10</div>
        <div id="boss-ui" class="hidden">
            <div id="hp-bar-cont"><div id="hp-fill"></div></div>
        </div>
        <div class="hearts" id="hearts"></div>
    </div>
    <button class="btn" style="position:absolute; top:20px; left:20px; font-size:35px; background:none; box-shadow:none;" onclick="location.reload()">🚪</button>
</div>

<div id="m-skins" class="modal hidden"><h3 id="h-skins">SKINS</h3><div id="skins-list"></div><button class="btn close-btn" onclick="game.closeM()">CLOSE</button></div>
<div id="m-trails" class="modal hidden"><h3 id="h-trails">TRAILS</h3><div id="trails-list"></div><button class="btn close-btn" onclick="game.closeM()">CLOSE</button></div>
<div id="m-settings" class="modal hidden"><h3>SETTINGS</h3><p>Contact us:<br><b>hristianov.kinder@mail.ru</b></p><button class="btn close-btn" onclick="game.closeM()">BACK</button></div>

<script>
    const canvas = document.getElementById('c'), ctx = canvas.getContext('2d');
    let W = window.innerWidth, H = window.innerHeight;
    canvas.width = W; canvas.height = H;

    const game = {
        coins: parseInt(localStorage.getItem('coins')) || 0,
        unlockedLvl: parseInt(localStorage.getItem('unlockedLvl')) || 1,
        best: parseInt(localStorage.getItem('best')) || 0,
        lang: 'EN', state: 'menu', lives: 5, score: 0, curLvl: null, timer: 0, bossHP: 0, maxBossHP: 20,
        logs: [], fragments: [], trail: [],
        activeSkin: 'classic', activeTrail: 'white',
        ownedSkins: JSON.parse(localStorage.getItem('ownedSkins')) || ['classic'],
        ownedTrails: JSON.parse(localStorage.getItem('ownedTrails')) || ['white'],

        skins: [
            {id:'classic', name:'Classic', col:'#8B4513', price:0},
            {id:'holy', name:'Holy White', col:'#FFFFFF', price:500},
            {id:'gold', name:'Golden Oak', col:'#FFD700', price:1500}
        ],
        trails: [{id:'white', col:'white', price:0}, {id:'rainbow', col:'rainbow', price:500}],

        init() {
            const grid = document.getElementById('lvl-grid');
            grid.innerHTML = '';
            for(let i=1; i<=100; i++) {
                const b = document.createElement('div');
                const isBoss = i % 10 === 0, isTime = i % 5 === 0 && !isBoss;
                const isLocked = i > this.unlockedLvl;
                const isCompleted = i < this.unlockedLvl; // Уровень считается пройденным, если он меньше текущего открытого
                
                b.className = `lvl-box btn ${isBoss?'lvl-boss':''} ${isTime?'lvl-time':''} ${isLocked?'lvl-locked':''} ${isCompleted?'lvl-completed':''}`;
                
                // Если пройден - ставим галочку, если закрыт - ничего, если текущий - номер
                if(isCompleted) {
                    b.innerHTML = `✅<span>Lvl ${i}</span>`;
                } else {
                    b.innerHTML = `${i}${isBoss?'<span>BOSS</span>':(isTime?'<span>⏱</span>':'')}`;
                }

                if(!isLocked && !isCompleted) b.onclick = () => this.start(i, isBoss, isTime);
                grid.appendChild(b);
            }
            this.updateUI(); this.renderShops(); this.animate();
        },

        start(n, isBoss, isTime) {
            this.state = 'playing'; this.lives = 5; this.score = 0; this.logs = []; this.fragments = [];
            this.curLvl = { n, isBoss, isTime, target: isBoss ? 1 : (5 + n) };
            this.maxBossHP = 10 + n; this.bossHP = isBoss ? this.maxBossHP : 0;
            this.timer = isTime ? 20 * 60 : 0;
            document.getElementById('ui-menu').classList.add('hidden');
            document.getElementById('ui-game').classList.remove('hidden');
            document.getElementById('boss-ui').classList.toggle('hidden', !isBoss);
            this.updateLives();
        },

        win() {
            let reward = this.curLvl.isBoss ? 15 : (this.curLvl.isTime ? 10 : 2);
            this.addCoins(reward);
            if(this.curLvl.n === this.unlockedLvl && this.unlockedLvl < 100) {
                this.unlockedLvl++; localStorage.setItem('unlockedLvl', this.unlockedLvl);
            }
            if(this.curLvl.n > this.best) { this.best = this.curLvl.n; localStorage.setItem('best', this.best); }
            alert((this.lang === 'RU' ? `УРОВЕНЬ ${this.curLvl.n} ПРОЙДЕН!` : `LEVEL ${this.curLvl.n} COMPLETED!`) + ` +${reward} 🪙`);
            location.reload();
        },

        updateLives() {
            const h = document.getElementById('hearts');
            h.innerHTML = Array(5).fill(0).map((_,i) => `<svg class="heart ${i>=this.lives?'lost':''}" viewBox="0 0 32 32"><path d="M16 28.5L14.1 26.8C7.3 20.6 2.8 16.5 2.8 11.5 2.8 7.4 6 4.2 10.1 4.2 12.4 4.2 14.6 5.3 16 7.1 17.4 5.3 19.6 4.2 21.9 4.2 26 4.2 29.2 7.4 29.2 11.5 29.2 16.5 24.7 20.6 17.9 26.8L16 28.5Z"/></svg>`).join('');
            if(this.lives <= 0) { alert(this.lang === 'RU' ? "КОНЕЦ ИГРЫ" : "GAME OVER"); location.reload(); }
        },

        animate() {
            requestAnimationFrame(() => this.animate());
            ctx.fillStyle = '#2196F3'; ctx.fillRect(0,0,W,H);
            if(this.state === 'playing') {
                const sk = this.skins.find(s => s.id === this.activeSkin);
                if(this.curLvl.isBoss) {
                    if(this.logs.length === 0 && this.bossHP > 0) this.logs.push({x: W/2, y: H+150, vx: 0, vy: -15, angle: 0, s: sk, isBoss: true, wait: 45});
                    document.getElementById('task').innerText = "MEGA BOSS";
                    document.getElementById('hp-fill').style.width = (this.bossHP/this.maxBossHP*100) + "%";
                } else {
                    if(Math.random() < (this.curLvl.isTime ? 0.04 : 0.035)) this.logs.push({x: Math.random()*(W-60)+30, y: H+50, vx: (Math.random()-0.5)*6, vy: -(15+Math.random()*4), angle: 0, s: sk});
                    if(this.curLvl.isTime) { this.timer--; document.getElementById('task').innerText = (this.timer/60).toFixed(1) + "s"; if(this.timer <= 0) this.win(); }
                    else document.getElementById('task').innerText = `${this.score}/${this.curLvl.target}`;
                }
            }
            this.trail.forEach((p, i) => {
                ctx.beginPath(); ctx.strokeStyle = p.c==='rainbow'?`hsl(${Date.now()/5%360},100%,50%)`:p.c;
                ctx.lineWidth = p.w; ctx.lineCap='round'; if(i>0) ctx.moveTo(this.trail[i-1].x, this.trail[i-1].y);
                ctx.lineTo(p.x, p.y); ctx.stroke(); p.w *= 0.85; if(p.w < 1) this.trail.splice(i,1);
            });
            this.logs.forEach((l, i) => {
                if(l.isBoss) { if(l.vy < 0) l.vy += 0.25; else if(l.wait > 0) { l.vy = 0; l.wait--; } else l.vy += 0.3; } else l.vy += 0.4;
                l.x += l.vx; l.y += l.vy; l.angle += 0.02;
                ctx.save(); ctx.translate(l.x, l.y); ctx.rotate(l.angle);
                if(l.isBoss) { ctx.scale(3, 3); ctx.shadowBlur = 20; ctx.shadowColor = '#FFD700'; }
                ctx.fillStyle = l.s.col; ctx.fillRect(-25, -50, 50, 100); ctx.restore();
                if(l.y > H + 200) { this.lives--; this.updateLives(); this.logs.splice(i, 1); }
            });
            this.fragments.forEach((f, i) => {
                f.x += f.vx; f.y += f.vy; f.vy += 0.6; f.angle += f.va;
                ctx.save(); ctx.translate(f.x, f.y); ctx.rotate(f.angle);
                ctx.fillStyle = f.col; ctx.fillRect(-12, -50, 25, 100); ctx.restore();
                if(f.y > H + 100) this.fragments.splice(i,1);
            });
        },

        toggleLang() {
            this.lang = this.lang === 'RU' ? 'EN' : 'RU';
            document.getElementById('lang-btn').innerText = 'LANG: ' + this.lang;
            const isRU = this.lang === 'RU';
            document.getElementById('t-skins').innerText = isRU ? 'СКИНЫ' : 'SKINS';
            document.getElementById('t-trails').innerText = isRU ? 'СЛЕДЫ' : 'TRAILS';
            document.getElementById('t-opts').innerText = isRU ? 'ОПЦИИ' : 'OPTS';
            document.getElementById('h-skins').innerText = isRU ? 'СКИНЫ' : 'SKINS';
            document.getElementById('h-trails').innerText = isRU ? 'СЛЕДЫ' : 'TRAILS';
            document.getElementById('title-text').innerText = isRU ? 'УРОВНИ' : 'LEVELS';
            this.renderShops();
        },

        renderShops() {
            const render = (items, target, type) => {
                document.getElementById(target).innerHTML = items.map(item => `
                <div class="item-row">
                    <div style="width:20px; height:20px; background:${item.col==='rainbow'?'linear-gradient(red,blue)':item.col}; border-radius:4px;"></div>
                    <div style="flex:1; margin-left:10px; font-size:12px;"><b>${item.name}</b><br>${(type==='s'?this.ownedSkins:this.ownedTrails).includes(item.id)? (this.lang==='RU'?'КУПЛЕНО':'OWNED') : item.price+' 🪙'}</div>
                    <button class="btn" style="padding:5px 10px; background:${(this.activeSkin===item.id||this.activeTrail===item.id)?'#4CAF50':'#2196F3'}; color:white;" 
                    onclick="game.buy('${item.id}', ${item.price}, '${type}')">${(this.activeSkin===item.id||this.activeTrail===item.id)? (this.lang==='RU'?'ВЗЯТЬ':'USE') : (this.lang==='RU'?'КУПИТЬ':'BUY')}</button>
                </div>`).join('');
            };
            render(this.skins, 'skins-list', 's'); render(this.trails, 'trails-list', 't');
        },

        buy(id, p, type) {
            const owned = type === 's' ? this.ownedSkins : this.ownedTrails;
            if(owned.includes(id)) { if(type==='s') this.activeSkin=id; else this.activeTrail=id; }
            else if(this.coins >= p) { 
                this.coins-=p; owned.push(id); if(type==='s') this.activeSkin=id; else this.activeTrail=id; 
                localStorage.setItem(type==='s'?'ownedSkins':'ownedTrails', JSON.stringify(owned));
            }
            this.save(); this.renderShops();
        },
        save() { localStorage.setItem('coins', this.coins); this.updateUI(); },
        updateUI() { document.getElementById('m-coins').innerText = this.coins; document.getElementById('m-best').innerText = this.best; },
        addCoins(v) { this.coins += v; this.save(); },
        openM(id) { document.getElementById(id).classList.remove('hidden'); },
        closeM() { document.querySelectorAll('.modal').forEach(m => m.classList.add('hidden')); }
    };

    let lastHit = 0;
    window.addEventListener('pointermove', e => {
        if(game.state !== 'playing') return;
        const trailCol = game.trails.find(t => t.id === game.activeTrail).col;
        game.trail.push({x: e.clientX, y: e.clientY, w: 15, c: trailCol});
        game.logs.forEach((l, i) => {
            const range = l.isBoss ? 120 : 60;
            if(Math.hypot(e.clientX-l.x, e.clientY-l.y) < range) {
                if(l.isBoss) {
                    if(Date.now() - lastHit > 60) {
                        game.bossHP--; lastHit = Date.now();
                        for(let k=0; k<2; k++) game.fragments.push({ x: e.clientX, y: e.clientY, vx: (Math.random()-0.5)*10, vy:-Math.random()*10, angle: 0, va: 0.1, col: l.s.col });
                        if(game.bossHP <= 0) { game.logs.splice(i, 1); game.win(); }
                    }
                } else {
                    for(let side of [-1, 1]) game.fragments.push({ x: l.x, y: l.y, vx: side*(3+Math.random()*5), vy:-5, angle: l.angle, va: side*0.1, col: l.s.col });
                    game.logs.splice(i, 1); if(!game.curLvl.isTime) { game.score++; if(game.score >= game.curLvl.target) game.win(); }
                }
            }
        });
    });
    game.init();
</script>
</body>
</html>

