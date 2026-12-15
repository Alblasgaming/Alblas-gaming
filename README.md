<!DOCTYPE html>
<html lang="nl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Stijn unblocked games</title>
<style>
:root{color-scheme:dark;--bg:#090d18;--panel:#111a2b;--panel2:#17243a;--line:#263752;--blue:#36a4ff;--cyan:#51e0df;--text:#f4f7ff;--muted:#9aabc5}
*{box-sizing:border-box}body{margin:0;background:radial-gradient(ellipse at 70% -10%,#15365b 0,transparent 45%),var(--bg);color:var(--text);font:16px/1.5 system-ui,Segoe UI,Arial}
header{padding:26px clamp(18px,5vw,64px) 20px;border-bottom:1px solid var(--line);background:#0b1220dd;position:sticky;top:0;z-index:5;backdrop-filter:blur(14px)}
.brand{display:flex;align-items:center;gap:12px;font-weight:900;font-size:clamp(22px,4vw,34px);letter-spacing:-1px}.logo{width:42px;height:42px;border-radius:12px;background:linear-gradient(135deg,var(--blue),#714bff);display:grid;place-items:center;box-shadow:0 8px 25px #238bff55}
.tag{color:var(--cyan);font-size:12px;font-weight:800;letter-spacing:2px;text-transform:uppercase;margin-top:3px}
nav{display:flex;gap:8px;flex-wrap:wrap;margin-top:20px}.filter{border:1px solid var(--line);background:var(--panel);color:var(--muted);padding:9px 14px;border-radius:999px;cursor:pointer;font-weight:700}.filter.active,.filter:hover{background:var(--blue);border-color:var(--blue);color:#06101e}
main{max-width:1300px;margin:auto;padding:28px clamp(16px,4vw,48px) 60px}.hero{padding:30px;border:1px solid #2a456b;border-radius:22px;background:linear-gradient(110deg,#142c4c,#151a35 70%,#24204c);margin-bottom:26px;display:flex;align-items:center;justify-content:space-between;gap:20px}.hero h1{font-size:clamp(28px,5vw,48px);line-height:1.04;margin:0 0 10px}.hero p{color:#c0d0e7;margin:0;max-width:620px}.hero-icon{font-size:68px;filter:drop-shadow(0 10px 20px #0008)}
.toolbar{display:flex;gap:12px;align-items:center;justify-content:space-between;flex-wrap:wrap;margin:20px 0}.search{flex:1;min-width:220px;max-width:420px;padding:12px 15px;border:1px solid var(--line);border-radius:12px;background:var(--panel);color:var(--text);font:inherit;outline:none}.search:focus{border-color:var(--blue)}.count{color:var(--muted);font-size:14px}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(220px,1fr));gap:16px}.game{overflow:hidden;border:1px solid var(--line);border-radius:17px;background:var(--panel);transition:.18s;display:flex;flex-direction:column;min-height:220px}.game:hover{transform:translateY(-4px);border-color:#468ed3;box-shadow:0 14px 35px #0005}.thumb{height:112px;display:grid;place-items:center;font-size:48px;background:linear-gradient(135deg,var(--c1),var(--c2));position:relative}.pill{position:absolute;top:10px;left:10px;background:#07101dcc;border:1px solid #ffffff33;padding:3px 8px;border-radius:99px;font-size:11px;font-weight:800}.gamebody{padding:14px;display:flex;flex-direction:column;flex:1}.game h3{margin:0 0 5px;font-size:18px}.game p{margin:0 0 14px;color:var(--muted);font-size:13px;flex:1}.actions{display:flex;gap:8px}.play,.visit{border:0;border-radius:9px;padding:9px 11px;font-weight:800;cursor:pointer;text-decoration:none;text-align:center;font-size:13px}.play{background:var(--blue);color:#07101d;flex:1}.visit{background:var(--panel2);color:var(--text);border:1px solid var(--line)}
#player{display:none;margin:0 0 26px;border:1px solid var(--line);border-radius:18px;overflow:hidden;background:#05080f}.playerhead{display:flex;align-items:center;justify-content:space-between;padding:12px 15px;background:var(--panel);gap:10px}.playerhead strong{font-size:15px}.close{background:#263752;border:0;color:white;border-radius:8px;padding:7px 12px;cursor:pointer}.framewrap{height:min(68vh,680px);min-height:320px}.framewrap iframe{width:100%;height:100%;border:0;background:#05080f}.note{font-size:12px;color:var(--muted);padding:9px 14px;border-top:1px solid var(--line)}
footer{text-align:center;color:#71829d;padding:25px;border-top:1px solid var(--line);font-size:13px}
@media(max-width:600px){header{position:static}.hero{padding:22px}.hero-icon{font-size:48px}.grid{grid-template-columns:repeat(2,minmax(0,1fr));gap:10px}.thumb{height:90px}.game{min-height:225px}.game h3{font-size:16px}.actions{flex-direction:column}.framewrap{min-height:260px}}
</style>
</head>
<body>
<header>
 <div class="brand"><div class="logo">🎮</div><div>STIJN UNBLOCKED GAMES<div class="tag">PLAY • EXPLORE • HAVE FUN</div></div></div>
 <nav id="filters"></nav>
</header>
<main>
 <section class="hero"><div><h1>Jouw gameplek.<br>Geen grenzen.</h1><p>Ontdek shooters, racegames, Minecraft, GTA-stijl games en nog veel meer. Kies een game en druk op SPEEL NU.</p></div><div class="hero-icon">⚡</div></section>
 <section id="player"><div class="playerhead"><strong id="playingTitle">Game wordt geladen</strong><button class="close" onclick="closeGame()">✕ Sluiten</button></div><div class="framewrap"><iframe id="gameFrame" title="Gamevenster" allow="fullscreen; autoplay; gamepad; clipboard-read; clipboard-write" allowfullscreen referrerpolicy="no-referrer"></iframe></div><div class="note">Werkt het speelvenster niet? Gebruik dan de knop “Website” om de game op de originele site te openen. Sommige games blokkeren insluiten.</div></section>
 <div class="toolbar"><input class="search" id="search" placeholder="🔎 Zoek een game..." autocomplete="off"><span class="count" id="count"></span></div>
 <section class="grid" id="games"></section>
</main>
<footer>© Stijn unblocked games • Fan-gameportaal. Games en merken blijven eigendom van hun makers.</footer>
<script>
const games=[
{name:"Hazmob FPS",cat:"Shooters",emoji:"🎯",desc:"Online first-person shooter actie.",url:"https://hazmob.com/",colors:["#173c63","#246f91"]},
{name:"GTA 5",cat:"GTA & actie",emoji:"🚘",desc:"GTA-stijl gameportal. Als de game niet werkt, kies Minecraft hieronder.",url:"https://playgta5.com/",colors:["#4a2d21","#9b5128"]},
{name:"Eaglercraft Minecraft",cat:"Minecraft",emoji:"⛏️",desc:"Minecraft in je browser via Eaglercraft.",url:"https://eaglercraft.com/",colors:["#31512c","#7a9d48"]},
{name:"Nitro Car",cat:"Racing",emoji:"🏎️",desc:"Snelle auto's en raceactie.",url:"https://nitro.car/",colors:["#542c77","#b44c9d"]},
{name:"Hihoy Games",cat:"Alle categorieën",emoji:"🕹️",desc:"Ontdek de verschillende gamecategorieën van Hihoy.",url:"https://www.hihoy.com/",colors:["#6a3d25","#b77a38"]},
{name:"Hihoy - Arcade",cat:"Arcade",emoji:"👾",desc:"Arcadegames en snelle uitdagingen.",url:"https://www.hihoy.com/",colors:["#244d68","#328ca1"]},
{name:"Hihoy - Puzzel",cat:"Puzzel",emoji:"🧩",desc:"Denkspellen en puzzels.",url:"https://www.hihoy.com/",colors:["#55427c","#9271c8"]},
{name:"Hihoy - Sport",cat:"Sport",emoji:"⚽",desc:"Sportgames voor tussendoor.",url:"https://www.hihoy.com/",colors:["#245b42","#4b9b68"]},
{name:"Hihoy - Avontuur",cat:"Avontuur",emoji:"🗺️",desc:"Avontuur- en exploratiegames.",url:"https://www.hihoy.com/",colors:["#76502c","#b88b48"]},
{name:"Hihoy - Race",cat:"Racing",emoji:"🏁",desc:"Racegames en voertuigen.",url:"https://www.hihoy.com/",colors:["#56352e","#b65e45"]},
{name:"Hihoy - Actie",cat:"Actie",emoji:"💥",desc:"Actie en uitdagingen.",url:"https://www.hihoy.com/",colors:["#672b39","#b84d60"]},
{name:"Hihoy - Casual",cat:"Casual",emoji:"🌟",desc:"Relaxte games voor elk moment.",url:"https://www.hihoy.com/",colors:["#31526c","#5285aa"]}
];
const categories=["Alles",...new Set(games.map(g=>g.cat))];let active="Alles";
const filters=document.getElementById("filters"),grid=document.getElementById("games"),search=document.getElementById("search");
function drawFilters(){filters.innerHTML=categories.map(c=>`<button class="filter ${c===active?"active":""}" data-cat="${c}">${c}</button>`).join("");filters.querySelectorAll("button").forEach(b=>b.onclick=()=>{active=b.dataset.cat;drawFilters();drawGames()})}
function drawGames(){const q=search.value.toLowerCase();const shown=games.filter(g=>(active==="Alles"||g.cat===active)&&(g.name+" "+g.desc+" "+g.cat).toLowerCase().includes(q));document.getElementById("count").textContent=shown.length+" games";grid.innerHTML=shown.map((g)=>{const i=games.indexOf(g);return `<article class="game"><div class="thumb" style="--c1:${g.colors[0]};--c2:${g.colors[1]}"><span class="pill">${g.cat}</span>${g.emoji}</div><div class="gamebody"><h3>${g.name}</h3><p>${g.desc}</p><div class="actions"><button class="play" onclick="playGame(${i})">▶ SPEEL NU</button><a class="visit" href="${g.url}" target="_blank" rel="noopener">Website ↗</a></div></div></article>`}).join("")||"<p>Geen games gevonden. Probeer een andere zoekterm.</p>"}
function playGame(i){const g=games[i];document.getElementById("playingTitle").textContent=g.name;document.getElementById("gameFrame").src=g.url;document.getElementById("player").style.display="block";document.getElementById("player").scrollIntoView({behavior:"smooth",block:"start"})}
function closeGame(){document.getElementById("gameFrame").src="about:blank";document.getElementById("player").style.display="none"}
search.addEventListener("input",drawGames);drawFilters();drawGames();
</script>
</body></html>
