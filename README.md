# Street-racer
a open world racing game

<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">
<title>Open Roads — Racing World</title>
<style>
  * { box-sizing: border-box; }
  body {
    margin: 0; overflow: hidden; background: #101820; color: white;
    font-family: system-ui, Arial, sans-serif; touch-action: none;
  }
  canvas { display: block; width: 100vw; height: 100vh; }
  #hud { position: fixed; inset: 0; pointer-events: none; }
  .panel {
    background: #101820dd; border: 1px solid #ffffff25;
    border-radius: 14px; padding: 12px 15px; backdrop-filter: blur(5px);
  }
  #stats { position: absolute; left: 14px; top: 14px; min-width: 190px; }
  #help { position: absolute; right: 14px; top: 14px; max-width: 250px; text-align: right; }
  #message {
    position: absolute; top: 22%; left: 50%; transform: translateX(-50%);
    text-align: center; font-weight: 700; text-shadow: 0 2px 5px #000;
  }
  #action {
    position: absolute; left: 50%; bottom: 28px; transform: translateX(-50%);
    pointer-events: auto; display: none;
  }
  button {
    border: 0; color: white; font-weight: 800; font-size: 15px;
    background: #ff6b35; border-radius: 12px; padding: 12px 18px;
    cursor: pointer; box-shadow: 0 4px 14px #0006;
  }
  button.secondary { background: #344452; }
  button:disabled { opacity: .45; cursor: not-allowed; }
  #garageBtn {
    position: absolute; right: 14px; bottom: 14px; pointer-events: auto;
    background: #178f79;
  }
  #touch {
    position: fixed; inset: auto 0 12px 0; display: none;
    justify-content: space-between; padding: 0 16px; pointer-events: none;
  }
  .touchgroup { display: flex; gap: 9px; align-items: end; }
  .touchbtn {
    pointer-events: auto; width: 62px; height: 62px; border-radius: 50%;
    background: #16232bd9; border: 2px solid #ffffff55; font-size: 22px;
    display: grid; place-items: center; user-select: none; touch-action: none;
  }
  #overlay {
    position: fixed; inset: 0; z-index: 5; background: #091116eF;
    display: grid; place-items: center; padding: 18px; overflow: auto;
  }
  .modal {
    width: min(760px, 100%); max-height: 94vh; overflow: auto;
    background: #17242d; border: 1px solid #ffffff25; border-radius: 20px;
    padding: 22px; box-shadow: 0 20px 70px #0009;
  }
  h1 { margin: 0 0 6px; font-size: clamp(25px, 5vw, 42px); }
  .sub { color: #b9c8d0; margin: 0 0 18px; }
  .cars { display: grid; grid-template-columns: repeat(auto-fit, minmax(190px, 1fr)); gap: 12px; }
  .carcard {
    background: #22333e; border: 2px solid #ffffff18; border-radius: 15px;
    padding: 15px; min-height: 160px; display: flex; flex-direction: column; gap: 8px;
  }
  .carcard.selected { border-color: #ff6b35; }
  .car-icon { font-size: 34px; }
  .muted { color: #b9c8d0; font-size: 13px; }
  #modalActions { margin-top: 16px; display: flex; gap: 10px; flex-wrap: wrap; }
  #toast {
    position: fixed; z-index: 10; left: 50%; bottom: 110px; transform: translateX(-50%);
    background: #101820ed; padding: 11px 18px; border-radius: 12px;
    display: none; pointer-events: none; text-align: center;
  }
  @media (pointer: coarse) {
    #touch { display: flex; }
    #help { max-width: 170px; font-size: 12px; }
    #stats { font-size: 13px; }
  }
</style>
</head>
<body>
<canvas id="game"></canvas>

<div id="hud">
  <div id="stats" class="panel"></div>
  <div id="help" class="panel">WASD / Arrow keys: drive<br>E: race ya task shuru karo<br>Garage: gaadi kharido</div>
  <div id="message"></div>
  <button id="action" onclick="interact()">ACTION</button>
  <button id="garageBtn" onclick="openGarage()">🚗 Garage</button>
</div>

<div id="touch">
  <div class="touchgroup">
    <div class="touchbtn" data-key="left">◀</div>
    <div class="touchbtn" data-key="right">▶</div>
  </div>
  <div class="touchgroup">
    <div class="touchbtn" data-key="down">▼</div>
    <div class="touchbtn" data-key="up">▲</div>
  </div>
</div>
<div id="toast"></div>

<div id="overlay"></div>

<script>
(() => {
  const canvas = document.getElementById("game");
  const ctx = canvas.getContext("2d");
  const overlay = document.getElementById("overlay");
  const stats = document.getElementById("stats");
  const message = document.getElementById("message");
  const actionBtn = document.getElementById("action");
  let W = 0, H = 0, dpr = 1, last = 0, toastTimer;

  function resize() {
    dpr = Math.min(devicePixelRatio || 1, 2);
    W = innerWidth; H = innerHeight;
    canvas.width = W * dpr; canvas.height = H * dpr;
    ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
  }
  addEventListener("resize", resize); resize();

  const carTypes = [
    { name: "Comet GT", type: "Supercar", color: "#ff4f54", speed: 390, accel: 230, price: 0, icon: "🏎️" },
    { name: "Trail Fox", type: "Off-road", color: "#f4c542", speed: 300, accel: 205, price: 0, icon: "🚙" },
    { name: "City Bolt", type: "Street", color: "#42c9ed", speed: 335, accel: 220, price: 0, icon: "🚘" },
    { name: "Ridge Runner", type: "Off-road", color: "#75d16b", speed: 355, accel: 225, price: 1400, icon: "🚜" },
    { name: "Vortex X", type: "Supercar", color: "#ba83ff", speed: 470, accel: 265, price: 2600, icon: "🏎️" },
    { name: "Sandstorm", type: "Off-road", color: "#ff9d42", speed: 380, accel: 240, price: 2200, icon: "🚙" }
  ];

  const saved = (() => { try { return JSON.parse(localStorage.getItem("openroads-save")) || {}; } catch { return {}; } })();
  const game = {
    money: saved.money ?? 900,
    owned: saved.owned || [0, 1, 2],
    selected: saved.selected ?? 0,
    started: false,
    player: { x: 650, y: 900, angle: 0, speed: 0 },
    held: {},
    currentRace: null,
    completed: saved.completed || [],
    taskDone: saved.taskDone || [],
    nearby: null,
    jump: 0
  };

  function save() {
    localStorage.setItem("openroads-save", JSON.stringify({
      money: game.money, owned: game.owned, selected: game.selected,
      completed: game.completed, taskDone: game.taskDone
    }));
  }
  function toast(text) {
    const el = document.getElementById("toast");
    el.textContent = text; el.style.display = "block";
    clearTimeout(toastTimer); toastTimer = setTimeout(() => el.style.display = "none", 2300);
  }

  const races = [
    { id: "coast", name: "Coastline Sprint", kind: "ROAD RACE", x: 720, y: 900, reward: 500,
      route: [[720,900],[1120,900],[1550,900],[1800,720],[2200,550],[2700,430]] },
    { id: "rally", name: "Pine Valley Rally", kind: "OFF-ROAD", x: 2900, y: 570, reward: 700,
      route: [[2900,570],[2600,680],[2320,900],[2050,1120],[1750,1180],[1450,1030]] },
    { id: "city", name: "Downtown Dash", kind: "ROAD RACE", x: 1800, y: 1700, reward: 600,
      route: [[1800,1700],[2200,1700],[2600,1700],[3000,1700],[3200,1450],[2900,1300]] },
    { id: "hill", name: "Highland Scramble", kind: "OFF-ROAD", x: 550, y: 2050, reward: 800,
      route: [[550,2050],[850,1850],[1150,1650],[1450,1450],[1700,1250],[1950,1100]] }
  ];

  const traps = [
    { id: "trap1", name: "Speed Trap — East Road", x: 1250, y: 900, threshold: 175, reward: 180 },
    { id: "trap2", name: "Speed Trap — Desert Run", x: 2760, y: 420, threshold: 145, reward: 220 },
    { id: "trap3", name: "Speed Trap — City Ring", x: 2600, y: 1700, threshold: 160, reward: 200 }
  ];
  const ramps = [{ x: 940, y: 900 }, { x: 2150, y: 570 }, { x: 1470, y: 1450 }, { x: 3030, y: 1280 }];

  const roads = [
    { pts: [[100,900],[3500,900]], width: 115, color: "#4a5052" },
    { pts: [[1800,100],[1800,2500]], width: 105, color: "#4a5052" },
    { pts: [[100,1700],[3500,1700]], width: 95, color: "#4a5052" },
    { pts: [[300,300],[900,250],[1500,350],[2200,250],[3000,400],[3400,900],[3100,1300],[2500,1400],[1800,1300],[1100,1450],[400,1200],[300,300]], width: 58, color: "#69685f" },
    { pts: [[450,2100],[850,1850],[1150,1650],[1450,1450],[1700,1250],[1950,1100],[2300,900],[2600,680],[2900,570]], width: 38, color: "#8b704d" },
    { pts: [[2900,570],[3100,750],[3000,1050],[2800,1300],[2500,1400]], width: 34, color: "#8b704d" }
  ];

  // Seeded world decoration, so the map stays consistent on every load.
  let seed = 18342;
  function rand() { seed = (seed * 1664525 + 1013904223) >>> 0; return seed / 4294967296; }
  const trees = Array.from({length: 340}, () => ({ x: 120 + rand()*3360, y: 120 + rand()*2360, r: 5 + rand()*9 }));
  const buildings = [];
  for (let x=1500; x<2100; x+=95) for (let y=1450; y<1950; y+=95) {
    if (rand() > .35) buildings.push({ x:x+rand()*25, y:y+rand()*25, w:35+rand()*28, h:32+rand()*34 });
  }

  function dist(a,b) { return Math.hypot(a.x-b.x, a.y-b.y); }
  function car() { return carTypes[game.selected]; }

  function showStart() {
    overlay.style.display = "grid";
    overlay.innerHTML = `
      <div class="modal">
        <h1>🌄 OPEN ROADS</h1>
        <p class="sub">Apni pehli gaadi chuno aur khuli duniya explore karo. Shuruat mein tumhare paas 3 gaadiyan aur $${game.money} hain.</p>
        <div class="cars">
          ${[0,1,2].map(i => `<div class="carcard ${game.selected===i?"selected":""}">
            <div class="car-icon">${carTypes[i].icon}</div>
            <b>${carTypes[i].name}</b><span class="muted">${carTypes[i].type} · Top speed ${Math.round(carTypes[i].speed/4)} km/h</span>
            <button class="${game.selected===i?"":"secondary"}" onclick="selectStarter(${i})">${game.selected===i?"Selected":"Choose car"}</button>
          </div>`).join("")}
        </div>
        <div id="modalActions"><button onclick="startGame()">START DRIVING</button></div>
        <p class="muted">Offline prototype · Progress tumhare browser mein save hoti hai.</p>
      </div>`;
  }
  window.selectStarter = i => { game.selected = i; save(); showStart(); };
  window.startGame = () => {
    game.started = true; overlay.style.display = "none";
    game.player.x = 650; game.player.y = 900; game.player.angle = 0;
    toast("Welcome! Race markers dhoondo aur duniya explore karo.");
  };
  showStart();

  window.openGarage = () => {
    if (!game.started) return;
    overlay.style.display = "grid";
    overlay.innerHTML = `
      <div class="modal">
        <h1>🚗 Garage & Car Shop</h1>
        <p class="sub">Paise races aur tasks se kamao. Tumhare paas <b>$${game.money}</b> hain.</p>
        <div class="cars">
          ${carTypes.map((c,i) => {
            const owned = game.owned.includes(i);
            return `<div class="carcard ${game.selected===i?"selected":""}">
              <div class="car-icon">${c.icon}</div><b>${c.name}</b>
              <span class="muted">${c.type} · Top speed ${Math.round(c.speed/4)} km/h</span>
              <button ${!owned && game.money<c.price?"disabled":""} onclick="buyOrSelect(${i})">
                ${owned ? (game.selected===i?"Currently driving":"Select") : `Buy — $${c.price}`}
              </button>
            </div>`;
          }).join("")}
        </div>
        <div id="modalActions"><button class="secondary" onclick="closeGarage()">Back to world</button></div>
      </div>`;
  };
  window.closeGarage = () => { overlay.style.display = "none"; };
  window.buyOrSelect = i => {
    const c = carTypes[i];
    if (!game.owned.includes(i)) {
      if (game.money < c.price) return;
      game.money -= c.price; game.owned.push(i); toast(`${c.name} kharid li!`);
    }
    game.selected = i; save(); openGarage();
  };

  function drawWorld() {
    const p = game.player;
    ctx.save();
    ctx.translate(W/2-p.x, H/2-p.y);

    // Grass, sand, lake and distant terrain
    ctx.fillStyle = "#66854d"; ctx.fillRect(0,0,3600,2600);
    ctx.fillStyle = "#b39b63";
    ctx.beginPath(); ctx.ellipse(2900,520,720,380,-.2,0,Math.PI*2); ctx.fill();
    ctx.fillStyle = "#397d8a";
    ctx.beginPath(); ctx.ellipse(580,510,310,155,-.15,0,Math.PI*2); ctx.fill();
    ctx.fillStyle = "#6d9856";
    ctx.beginPath(); ctx.ellipse(580,510,275,125,-.15,0,Math.PI*2); ctx.fill();

    // Trees, avoiding the dense city.
    for (const t of trees) {
      if (t.x>1450 && t.x<2150 && t.y>1400 && t.y<2000) continue;
      ctx.fillStyle = "#385f3d";
      ctx.beginPath(); ctx.arc(t.x,t.y,t.r+3,0,Math.PI*2); ctx.fill();
      ctx.fillStyle = "#53824b";
      ctx.beginPath(); ctx.arc(t.x-2,t.y-3,t.r,0,Math.PI*2); ctx.fill();
    }

    // City blocks
    for (const b of buildings) {
      ctx.fillStyle = "#27353a"; ctx.fillRect(b.x+4,b.y+5,b.w,b.h);
      ctx.fillStyle = "#879294"; ctx.fillRect(b.x,b.y,b.w,b.h);
      ctx.fillStyle = "#aab3ae"; ctx.fillRect(b.x+5,b.y+5,b.w-10,5);
    }

    // Roads and center markings
    for (const r of roads) {
      ctx.lineCap = "round"; ctx.lineJoin = "round";
      ctx.strokeStyle = "#343a3b"; ctx.lineWidth = r.width+8;
      ctx.beginPath(); r.pts.forEach((q,i)=>i?ctx.lineTo(q[0],q[1]):ctx.moveTo(q[0],q[1])); ctx.stroke();
      ctx.strokeStyle = r.color; ctx.lineWidth = r.width;
      ctx.beginPath(); r.pts.forEach((q,i)=>i?ctx.lineTo(q[0],q[1]):ctx.moveTo(q[0],q[1])); ctx.stroke();
      if (r.width > 50) {
        ctx.strokeStyle = "#d9c981"; ctx.lineWidth = 2; ctx.setLineDash([18,18]);
        ctx.beginPath(); r.pts.forEach((q,i)=>i?ctx.lineTo(q[0],q[1]):ctx.moveTo(q[0],q[1])); ctx.stroke();
        ctx.setLineDash([]);
      }
    }

    // Ramps
    for (const r of ramps) {
      ctx.save(); ctx.translate(r.x,r.y); ctx.rotate(-.18);
      ctx.fillStyle="#34271b"; ctx.fillRect(-28,-18,56,36);
      ctx.fillStyle="#ffb342"; ctx.beginPath(); ctx.moveTo(-24,15); ctx.lineTo(24,15); ctx.lineTo(14,-14); ctx.lineTo(-14,-14); ctx.closePath(); ctx.fill();
      ctx.restore();
    }

    // Speed traps
    for (const t of traps) {
      ctx.strokeStyle = game.taskDone.includes(t.id) ? "#a4aa" : "#42e6ff";
      ctx.lineWidth = 5; ctx.beginPath(); ctx.arc(t.x,t.y,28,0,Math.PI*2); ctx.stroke();
      ctx.fillStyle = "#eaffff"; ctx.font="bold 13px Arial"; ctx.textAlign="center"; ctx.fillText("⚡",t.x,t.y+5);
    }

    // Race event markers and route checkpoints
    for (const e of races) {
      const done = game.completed.includes(e.id);
      ctx.fillStyle = done ? "#58ce76" : e.kind==="OFF-ROAD" ? "#e4a53c" : "#ff5d4b";
      ctx.beginPath(); ctx.arc(e.x,e.y,25+Math.sin(Date.now()/250)*3,0,Math.PI*2); ctx.fill();
      ctx.fillStyle="#fff"; ctx.font="bold 17px Arial"; ctx.textAlign="center"; ctx.fillText(done?"✓":"🏁",e.x,e.y+6);
      ctx.fillStyle="#fff"; ctx.font="bold 13px Arial"; ctx.fillText(e.name,e.x,e.y-35);
    }
    if (game.currentRace) {
      const target = game.currentRace.event.route[game.currentRace.index];
      if (target) {
        ctx.strokeStyle="#fff"; ctx.lineWidth=5; ctx.beginPath(); ctx.arc(target[0],target[1],30,0,Math.PI*2); ctx.stroke();
      }
    }

    // Player car
    ctx.save(); ctx.translate(p.x,p.y); ctx.rotate(p.angle);
    ctx.fillStyle="#0007"; ctx.fillRect(-22,-12,48,28);
    ctx.fillStyle=car().color; ctx.beginPath();
    ctx.moveTo(27,0); ctx.lineTo(14,-13); ctx.lineTo(-17,-12); ctx.lineTo(-23,-7);
    ctx.lineTo(-23,7); ctx.lineTo(-17,12); ctx.lineTo(14,13); ctx.closePath(); ctx.fill();
    ctx.fillStyle="#c9f3ff"; ctx.fillRect(-7,-9,13,18);
    ctx.fillStyle="#20272a"; ctx.fillRect(-15,-14,9,4); ctx.fillRect(10,-14,9,4);
    ctx.fillRect(-15,10,9,4); ctx.fillRect(10,10,9,4);
    ctx.fillStyle="#fff6a4"; ctx.fillRect(21,-8,4,5); ctx.fillRect(21,3,4,5);
    ctx.restore();

    // World boundary
    ctx.strokeStyle="#d7e2dd"; ctx.lineWidth=8; ctx.strokeRect(5,5,3590,2590);
    ctx.restore();
  }

  function drawMinimap() {
    const mw=145, mh=105, x=W-mw-16, y=H-135;
    ctx.save();
    ctx.fillStyle="#101820dc"; ctx.fillRect(x,y,mw,mh);
    ctx.strokeStyle="#ffffff99"; ctx.strokeRect(x,y,mw,mh);
    for (const r of roads) {
      ctx.strokeStyle=r.color; ctx.lineWidth=Math.max(1,r.width/55);
      ctx.beginPath();
      r.pts.forEach((q,i)=>i?ctx.lineTo(x+q[0]/3600*mw,y+q[1]/2600*mh):ctx.moveTo(x+q[0]/3600*mw,y+q[1]/2600*mh));
      ctx.stroke();
    }
    races.forEach(e=>{
      ctx.fillStyle=e.kind==="OFF-ROAD"?"#ffc34d":"#ff6655";
      ctx.fillRect(x+e.x/3600*mw-2,y+e.y/2600*mh-2,5,5);
    });
    ctx.fillStyle="#fff";
    ctx.beginPath(); ctx.arc(x+game.player.x/3600*mw,y+game.player.y/2600*mh,4,0,Math.PI*2); ctx.fill();
    ctx.restore();
  }

  function nearestEvent() {
    const p=game.player;
    let best=null, bd=Infinity;
    races.forEach(e=>{ const d=dist(p,{x:e.x,y:e.y}); if(d<bd){best={type:"race",item:e};bd=d;} });
    traps.forEach(t=>{ const d=dist(p,t); if(d<bd){best={type:"trap",item:t};bd=d;} });
    return bd<105 ? best : null;
  }

  function interact() {
    if (!game.started) return;
    if (game.currentRace) return;
    const n=nearestEvent();
    if (!n) return;
    if (n.type==="race") {
      if (game.completed.includes(n.item.id)) { toast("Ye race pehle hi complete hai."); return; }
      game.currentRace={event:n.item,index:1,time:0};
      toast(`${n.item.name} shuru! Checkpoint tak jao!`);
    } else {
      const t=n.item;
      if (game.taskDone.includes(t.id)) { toast("Ye speed trap complete hai."); return; }
      if (Math.abs(game.player.speed)<t.threshold) {
        toast(`Speed kam hai! ${Math.round(t.threshold/4)} km/h tak pahunchao.`);
      } else {
        game.money+=t.reward; game.taskDone.push(t.id); save();
        toast(`Speed trap complete! +$${t.reward}`);
      }
    }
  }
  window.interact=interact;

  function update(dt) {
    if (!game.started) return;
    const p=game.player, c=car();
    const forward=game.held.up||game.held.ArrowUp||game.held.w||game.held.W;
    const back=game.held.down||game.held.ArrowDown||game.held.s||game.held.S;
    const left=game.held.left||game.held.ArrowLeft||game.held.a||game.held.A;
    const right=game.held.right||game.held.ArrowRight||game.held.d||game.held.D;

    if (forward) p.speed+=c.accel*dt;
    if (back) p.speed-=c.accel*.8*dt;
    const offroad = !roads.some(r => {
      for(let i=0;i<r.pts.length-1;i++){
        const a=r.pts[i],b=r.pts[i+1], dx=b[0]-a[0],dy=b[1]-a[1];
        const t=Math.max(0,Math.min(1,((p.x-a[0])*dx+(p.y-a[1])*dy)/(dx*dx+dy*dy)));
        if(Math.hypot(p.x-(a[0]+t*dx),p.y-(a[1]+t*dy))<r.width*.55) return true;
      }
      return false;
    });
    const limit=c.speed*(offroad && c.type!=="Off-road" ? .62 : 1);
    p.speed=Math.max(-limit*.45,Math.min(limit,p.speed));
    p.speed*=Math.pow(forward||back? .999 : .965,dt*60);
    if (Math.abs(p.speed)<2) p.speed=0;
    const steer=(right?1:0)-(left?1:0);
    p.angle+=steer*(p.speed>=0?1:-1)*Math.min(1,Math.abs(p.speed)/85)*2.15*dt;
    p.x+=Math.cos(p.angle)*p.speed*dt;
    p.y+=Math.sin(p.angle)*p.speed*dt;
    p.x=Math.max(20,Math.min(3580,p.x)); p.y=Math.max(20,Math.min(2580,p.y));

    // Small ramp boost and jump effect
    for(const r of ramps) if(dist(p,r)<34 && Math.abs(p.speed)>100) {
      p.speed=Math.min(c.speed,p.speed+95); game.jump=.45;
    }
    game.jump=Math.max(0,game.jump-dt);

    // Automatic speed-trap checks while driving through a gate
    for(const t of traps) {
      if(!game.taskDone.includes(t.id) && dist(p,t)<36 && Math.abs(p.speed)>=t.threshold) {
        game.money+=t.reward; game.taskDone.push(t.id); save();
        toast(`${t.name} complete! +$${t.reward}`);
      }
    }

    if (game.currentRace) {
      const r=game.currentRace; r.time+=dt;
      const cp=r.event.route[r.index];
      if(cp && Math.hypot(p.x-cp[0],p.y-cp[1])<75) {
        r.index++;
        if(r.index>=r.event.route.length) {
          game.money+=r.event.reward; game.completed.push(r.event.id);
          game.currentRace=null; save();
          toast(`Race jeet gaye! +$${r.event.reward}`);
        }
      }
    }

    const n=game.currentRace?null:nearestEvent();
    game.nearby=n;
    if(n) {
      const label=n.type==="race" ? `${n.item.name} — ${n.item.kind}` : `${n.item.name} — ${Math.round(n.item.threshold/4)} km/h`;
      message.innerHTML=`${label}<br><small>Shuru karne ke liye E / ACTION dabao</small>`;
      actionBtn