<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="utf-8"/>
<meta name="viewport" content="width=device-width,initial-scale=1"/>
<title>Avengers Battle — Thanos</title>
<style>
:root { --bg:#0f0f12; --panel:#121216; --muted:#9aa0a6; --accent:#6ef08a; --fg:#eef3ea; }
body{ margin:0; font-family:Inter, Roboto, "Helvetica Neue", Arial; background:var(--bg); color:var(--fg); }
header{ padding:18px 12px; text-align:center; }
main{ max-width:600px; margin:0 auto; padding:12px; }
.panel{ background:var(--panel); border-radius:10px; padding:14px; margin:10px 0; box-shadow:0 4px 18px rgba(0,0,0,0.6); }
h1{ margin:0; font-size:20px; }
.muted{ color:var(--muted); font-size:13px; margin-top:6px; }
#stats{ display:flex; gap:10px; flex-wrap:wrap; margin-bottom:8px; }
.stat{ background:#0d0d0f; border:1px solid #232323; padding:8px 10px; border-radius:8px; font-weight:600; color:var(--fg); }
#story{ white-space:pre-wrap; font-size:15px; line-height:1.4; }
#log{ color:var(--muted); font-size:13px; margin-top:8px; min-height:48px; }
#choices{ display:grid; gap:8px; margin-top:12px; }
button.choice{ background:#141416; color:var(--fg); border:1px solid #2a2a2a; padding:10px 12px; border-radius:8px; text-align:center; cursor:pointer; font-weight:600; }
button.choice:hover{ border-color:var(--accent); color:var(--accent); transform:translateY(-1px); }
footer{ text-align:center; padding:12px 8px; color:var(--muted); font-size:13px; }
</style>
</head>
<body>
<header>
  <h1>Avengers Battle — Stop Thanos</h1>
  <div class="muted">Choisis ton Avenger et prépare-toi à affronter Thanos !</div>
</header>

<main>
  <section class="panel">
    <div id="stats" aria-live="polite"></div>
    <div id="story" class="small"></div>
    <div id="log" class="small"></div>
    <div id="choices"></div>
  </section>

  <section style="text-align:center; margin-top:6px">
    <button id="restart" class="choice" style="max-width:260px;">🔁 Recommencer</button>
  </section>
</main>

<footer>Combat tour par tour — style Pokémon !</footer>

<script>
// ---------- DONNÉES ----------
const HEROES = ["Iron Man","Thor","Black Widow","Captain America","Hulk","Doctor Strange"];
const POWERS = {
  "Iron Man":["Répulseurs","Surcharge d'arc"],
  "Thor":["Mjolnir","Éclair divin"],
  "Black Widow":["Arts martiaux","Infiltration"],
  "Captain America":["Bouclier ricochet","Charge tactique"],
  "Hulk":["Poing destructeur","Rage inarrêtable"],
  "Doctor Strange":["Portail dimensionnel","Sort mystique"]
};
const UNIQUE_POWERS = ["Éclair divin","Infiltration","Portail dimensionnel"];
const WEAPONS = ["Grenade EMP","Bouclier énergétique","Arc plasma","Lance-filet","Épée asgardienne","Neuro-stun"];

// ---------- ÉTAT ----------
let state = {
  phase:"pickHero",
  player:{ hero:null, power:null, weapon:null, pv:30, maxPv:30, usedUniquePowers:{}, _lastAction:null },
  enemy:{ name:"Thanos", pv:50, maxPv:50, rounds:5 },
  round:1,
  log:[]
};

// ---------- UTILITAIRES ----------
const $ = s=>document.querySelector(s);
function setChoices(list){ const c=$("#choices"); c.innerHTML=""; list.forEach(opt=>{ const b=document.createElement("button"); b.className="choice"; b.textContent=opt.label; b.onclick=opt.onClick; c.appendChild(b); }); }
function pushLog(t){ state.log.unshift(t); state.log=state.log.slice(0,6); render(); }
function render(){
  const p=state.player, e=state.enemy, stats=$("#stats"); stats.innerHTML="";
  stats.appendChild(el("div",{class:"stat"},`Héros: ${p.hero??"-"}`));
  stats.appendChild(el("div",{class:"stat"},`Pouvoir: ${p.power??"-"}`));
  stats.appendChild(el("div",{class:"stat"},`Arme: ${p.weapon??"-"}`));
  stats.appendChild(el("div",{class:"stat"},`Tes PV: ${p.pv}/${p.maxPv}`));
  stats.appendChild(el("div",{class:"stat"},`${e.name} PV: ${e.pv}/${e.maxPv}`));
  stats.appendChild(el("div",{class:"stat"},`Round: ${state.round}/${e.rounds}`));
  $("#log").textContent = state.log.join("\n");
}
function el(tag,attrs={},text=""){ const e=document.createElement(tag); for(const k in attrs) e.setAttribute(k,attrs[k]); e.textContent=text; return e; }
function rnd(min,max){ return Math.floor(Math.random()*(max-min+1))+min; }

// ---------- FLOW ----------
function start(){
  state.phase="pickHero";
  state.player={ hero:null, power:null, weapon:null, pv:30, maxPv:30, usedUniquePowers:{}, _lastAction:null };
  state.enemy={ name:"Thanos", pv:50, maxPv:50, rounds:5 };
  state.round=1; state.log=[];
  $("#story").textContent="Choisis ton Avenger !";
  setChoices(HEROES.map(h=>({label:h,onClick:()=>chooseHero(h)})));
  render();
}
function chooseHero(h){
  state.player.hero=h;
  $("#story").textContent=`Héros choisi: ${h}. Choisis un pouvoir :`;
  setChoices(POWERS[h].map(p=>({label:p,onClick:()=>choosePower(p)})));
  render();
}
function choosePower(pw){
  state.player.power=pw;
  $("#story").textContent=`Pouvoir choisi: ${pw}. Choisis une arme :`;
  setChoices(WEAPONS.map(w=>({label:w,onClick:()=>chooseWeapon(w)})));
  render();
}
function chooseWeapon(w){
  state.player.weapon=w;
  $("#story").textContent=`Arme choisie: ${w}. Prépare-toi pour le combat !`;
  setChoices([{label:"⚔️ Commencer le combat", onClick:playerTurn}]);
  render();
}

// ---------- COMBAT ----------
function playerTurn(){
  // Player attaque
  let dmg=rnd(3,7);
  if(state.player._lastAction==="pouvoir" && UNIQUE_POWERS.includes(state.player.power)){
    if(state.player.usedUniquePowers[state.player.power]){
      pushLog(`⚠️ ${state.player.power} déjà utilisé ! attaque normale`);
    } else { dmg+=5; state.player.usedUniquePowers[state.player.power]=true; pushLog(`💥 Pouvoir ${state.player.power} utilisé !`); }
  }
  state.enemy.pv=Math.max(0,state.enemy.pv-dmg);
  pushLog(`✅ Tu infliges ${dmg} PV à Thanos`);
  render();
  setChoices([{label:"▶ Continuer", onClick:enemyTurn}]);
}

function enemyTurn(){
  let dmg=rnd(4,9);
  state.player.pv=Math.max(0,state.player.pv-dmg);
  pushLog(`⚠️ Thanos riposte et inflige ${dmg} PV`);
  render();
  state.round++;
  if(state.enemy.pv<=0){ pushLog("🎉 Tu as vaincu Thanos !"); setChoices([{label:"🔁 Rejouer", onClick:start}]); return; }
  if(state.player.pv<=0){ pushLog("💀 Tu as été vaincu par Thanos..."); setChoices([{label:"🔁 Rejouer", onClick:start}]); return; }
  if(state.round>state.enemy.rounds){ pushLog("⏰ Plus de rounds ! Thanos s'enfuit..."); setChoices([{label:"🔁 Rejouer", onClick:start}]); return; }
  setChoices([{label:"▶ Continuer ton attaque", onClick:playerTurn}]);
}

// ---------- INIT ----------
$("#restart").addEventListener("click",start);
start();
</script>
</body>
</html>
