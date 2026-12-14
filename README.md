<html lang="nl">
<head>
<me<!DOCTYPE html>
ta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Alblas Gaming</title>
<style>
:root {
  --site-primary: #e52b35;
  --site-secondary: #20232d;
  --site-background: #0c0e13;
  --site-on-primary: #ffffff;
  --site-on-secondary: #f5f6fa;
  --site-on-background: #f5f6fa;
  --site-font-body: Inter, Arial, sans-serif;
  --site-font-heading: Inter, Arial, sans-serif;
  --site-heading-scale: 1;
  --site-spacing-scale: 1;
  --site-radius-scale: 1;
  --site-decoration-opacity: 1;
  color-scheme: light dark;
}
* { box-sizing: border-box; }
body { margin: 0; background: var(--site-background); color: var(--site-on-background); font-family: var(--site-font-body); }
#app { min-height: 100vh; width: 100%; background-color: light-dark(var(--site-background), var(--site-background)); border-radius: 0; }
header { display:flex; align-items:center; justify-content:space-between; padding: calc(20px * var(--site-spacing-scale)) 6%; background: var(--site-secondary); border-bottom:1px solid #343744; position:sticky; top:0; z-index:5; }
.logo { font: 900 calc(24px * var(--site-heading-scale))/1 var(--site-font-heading); letter-spacing:-1px; }
.logo span { color:var(--site-primary); }
nav { display:flex; gap:26px; align-items:center; }
nav a { color:var(--site-on-secondary); text-decoration:none; font-size:14px; opacity:.85; }
nav a:hover { color:var(--site-primary); }
.menu { display:none; background:transparent; color:white; border:1px solid #555; padding:9px 12px; border-radius:8px; }
.hero { padding:78px 7% 66px; background:linear-gradient(115deg,#191d29 0%,#11131b 55%,#35151b 100%); position:relative; overflow:hidden; }
.hero:after { content:'GG'; position:absolute; right:8%; top:-48px; font-size:270px; font-weight:1000; color:var(--site-primary); opacity:.08; pointer-events:none; }
.eyebrow { color:#ff7279; font-size:12px; font-weight:800; letter-spacing:3px; text-transform:uppercase; }
h1 { max-width:650px; font-size:clamp(38px,6vw,68px); line-height:1.02; margin:15px 0; letter-spacing:-3px; }
h1 span { color:var(--site-primary); }
.hero p { max-width:540px; color:#b9bdc9; line-height:1.7; }
.primary-btn, .secondary-btn { border:0; border-radius:calc(9px * var(--site-radius-scale)); padding:13px 19px; font-weight:800; cursor:pointer; margin:12px 8px 0 0; }
.primary-btn { background:var(--site-primary); color:white; }
.secondary-btn { background:#303440; color:white; }
main { padding:38px 6% 70px; }
.section-head { display:flex; align-items:end; justify-content:space-between; gap:18px; margin-bottom:22px; }
h2 { font-size:27px; margin:0; }
.muted { color:#9298a8; font-size:13px; }
.tools { display:flex; gap:10px; flex-wrap:wrap; margin-bottom:23px; }
input, select { background:#191d27; color:#f5f6fa; border:1px solid #343a49; border-radius:9px; padding:12px 14px; font:inherit; outline:none; }
input { flex:1; min-width:190px; }
input:focus, select:focus { border-color:var(--site-primary); }
.filters { display:flex; flex-wrap:wrap; gap:8px; margin-bottom:24px; }
.filter { border:1px solid #353a48; background:#171a23; color:#c8ccda; padding:8px 13px; border-radius:99px; cursor:pointer; }
.filter.active, .filter:hover { background:var(--site-primary); border-color:var(--site-primary); color:white; }
.grid { display:grid; grid-template-columns:repeat(3,minmax(0,1fr)); gap:18px; }
.game { background:#191d27; border:1px solid #2b3040; border-radius:14px; overflow:hidden; transition:.2s; }
.game:hover { transform:translateY(-4px); border-color:#a53a43; }
.art { height:155px; display:flex; align-items:center; justify-content:center; font-size:54px; background:linear-gradient(135deg,#252c3b,#431d27); }
.game:nth-child(2n) .art { background:linear-gradient(135deg,#173b42,#20283d); }
.game:nth-child(3n) .art { background:linear-gradient(135deg,#46351c,#29233d); }
.game-content { padding:16px; }
.game-title { font-weight:850; font-size:17px; }
.game-meta { color:#9ba2b2; font-size:12px; margin:7px 0 14px; }
.game-actions { display:flex; justify-content:space-between; align-items:center; }
.play { background:var(--site-primary); border:0; color:white; border-radius:7px; padding:9px 13px; cursor:pointer; font-weight:800; }
.fav { background:#292e3a; color:white; border:0; border-radius:7px; padding:8px 10px; cursor:pointer; font-size:17px; }
.fav.selected { color:#ff5b67; }
.empty { display:none; padding:35px; text-align:center; color:#aab0bf; background:#191d27; border-radius:12px; }
footer { border-top:1px solid #292e3a; padding:25px 6%; color:#818898; font-size:13px; display:flex; justify-content:space-between; gap:12px; flex-wrap:wrap; }
.modal { display:none; position:fixed; inset:0; z-index:10; background:#000b; align-items:center; justify-content:center; padding:20px; }
.modal.open { display:flex; }
.modal-box { max-width:1100px; width:100%; height:min(86vh,820px); background:#1b202b; border:1px solid #41495a; border-radius:16px; padding:18px; text-align:left; display:flex; flex-direction:column; gap:10px; }
.modal-box:fullscreen { width:100vw; height:100vh; max-width:none; border:0; border-radius:0; padding:14px; background:#090b10; }
.modal-box:fullscreen .game-frame { min-height:0; }
.game-frame { width:100%; flex:1; min-height:300px; border:0; border-radius:10px; background:#090b10; }
.modal-top { display:flex; align-items:center; justify-content:space-between; gap:12px; }
.modal-top h3 { margin:0; font-size:22px; }
.modal-actions { display:flex; gap:8px; align-items:center; flex-wrap:wrap; }
.modal-actions a { color:#ff858c; font-weight:700; font-size:13px; text-decoration:none; }
.modal-actions button { margin:0; }
@media(max-width:600px){ .modal { padding:8px; } .modal-box { height:92vh; padding:10px; } .game-frame { min-height:250px; } }
.modal-box h3 { font-size:25px; margin:8px 0; }
.modal-box p { color:#b6bdcc; line-height:1.6; }
@media(max-width:800px) { .grid { grid-template-columns:repeat(2,minmax(0,1fr)); } nav { display:none; position:absolute; top:65px; left:0; right:0; background:#20232d; padding:18px 6%; flex-direction:column; align-items:flex-start; } nav.open { display:flex; } .menu { display:block; } }
@media(max-width:540px) { .grid { grid-template-columns:1fr; } .hero { padding:55px 7%; } .hero:after { right:-45px; font-size:180px; } .section-head { align-items:flex-start; flex-direction:column; } }


/* Multiplayer party */
.party-section{margin:34px 0 42px;padding:26px;border:1px solid #343a49;border-radius:18px;background:linear-gradient(135deg,#171c29,#21151b)}
.party-section p{color:#b9bdc9;line-height:1.55}.party-controls{display:flex;gap:10px;flex-wrap:wrap;margin:15px 0}
.party-controls input,.party-controls select{flex:1;min-width:150px}.party-status{font-size:13px;color:#aeb6c8;min-height:22px}
.party-game{display:none;margin-top:18px}.party-game.active{display:block}
#partyCanvas{display:block;width:100%;max-width:900px;height:auto;aspect-ratio:16/9;background:#101722;border:1px solid #444b5d;border-radius:12px;touch-action:none}
.party-help{font-size:12px;color:#aeb6c8}.party-code{font-size:25px;font-weight:900;letter-spacing:5px;color:#ff7279}

</style>
</head>
<body>
<div id="app">
<header>
  <div class="logo">ALBLAS<span> GAMING</span></div>
  <nav id="nav"><a href="#home">Home</a><a href="#games">Games</a><a href="#games" id="favNav">Favorieten</a></nav>
<button class="menu" id="menuBtn" aria-label="Menu">☰ Menu</button>
</header>
<section class="hero" id="home">
  <div class="eyebrow">JOUW GAMEPLEK</div>
  <h1>READY. SET.<br><span>GAME ON.</span></h1>
  <p>Kies een categorie, ontdek je volgende avontuur en bewaar je favorieten. Welkom bij Alblas Gaming!</p>
  <button class="primary-btn" onclick="document.querySelector('#games').scrollIntoView({behavior:'smooth'})">ONTDEK GAMES ↓</button>
  <button class="secondary-btn" id="randomBtn">🎲 Verrassingsgame</button>
</section>
<main id="games">
  <div class="section-head"><div><div class="eyebrow">KIES JE VOLGENDE AVONTUUR</div><h2>Gamebibliotheek</h2></div><div class="muted" id="count">107 games</div></div>
  <div class="tools"><input id="search" type="search" placeholder="🔎 Zoek een game..." aria-label="Zoek een game"><select id="sort" aria-label="Sorteren"><option value="default">Standaard sortering</option><option value="az">Naam A-Z</option></select></div>
  <div class="filters" id="filters"><button class="filter active" data-category="Alles">Alles</button><button class="filter" data-category="Minecraft">⛏️ Minecraft</button><button class="filter" data-category="Car games">🏎️ Car games</button><button class="filter" data-category="Shooting games">🎯 Shooting games</button><button class="filter" data-category="GTA games">🚔 GTA games</button><button class="filter" data-category="Obby games">🧗 Obby games</button><button class="filter" data-category="Horror games">👻 Horror games</button><button class="filter" data-category="Roblox">🧱 Roblox</button><button class="filter" data-category="HTML5 Arcade">🕹️ HTML5 Arcade</button><button class="filter" data-category="HTML5 Puzzel">🧩 HTML5 Puzzel</button><button class="filter" data-category="HTML5 Klassiek">🎮 HTML5 Klassiek</button><button class="filter" data-category="HTML5 Actie">🚀 HTML5 Actie</button><button class="filter" data-category="Classroom Center">🎮 Classroom Center</button><button class="filter" data-category="Flash games">🕹️ Flash games</button><button class="filter" data-category="Driving games">🏎️ Driving games</button><button class="filter" data-category="Favorieten">♥ Favorieten</button></div>
  <div class="grid" id="grid"></div><div class="empty" id="empty">Geen games gevonden. Probeer een andere zoekopdracht.</div>
</main>

<section class="party-section" id="multiplayer">
  <div class="section-head"><div><div class="eyebrow">Speel samen</div><h2>Multiplayer party</h2></div><span class="muted">Met partycode</span></div>
  <p>Maak een privéparty aan of doe mee met de code van een vriend. Kies daarna een multiplayer-minigame.</p>
  <div class="party-controls">
    <button class="primary-btn" id="createParty">＋ Party aanmaken</button>
    <input id="joinCode" maxlength="6" inputmode="numeric" placeholder="Partycode (6 cijfers)" aria-label="Partycode">
    <button class="secondary-btn" id="joinParty">Meedoen</button>
  </div>
  <div class="party-status" id="partyStatus" role="status">Niet verbonden. Voor online spelen hebben beide spelers internet nodig.</div>
  <div id="partyLobby" hidden>
    <p>Jouw partycode: <span class="party-code" id="partyCodeLabel">------</span></p>
    <div class="party-controls">
      <select id="partyMode" aria-label="Kies multiplayergame"><option value="race">🏎️ Multiplayer race</option><option value="shooter">🎯 Arena shooter</option></select>
      <button class="primary-btn" id="startPartyGame">Start game</button>
      <button class="secondary-btn" id="leaveParty">Party verlaten</button>
    </div>
    <div class="party-game" id="partyGame">
      <canvas id="partyCanvas" width="900" height="506" aria-label="Multiplayer game"></canvas>
      <p class="party-help" id="partyHelp">Besturing: WASD of pijltjestoetsen. Op mobiel: tik op het canvas om te bewegen.</p>
    </div>
  </div>
</section>

<footer><span>© 2026 Alblas Gaming</span><span>Gemaakt voor gamers 🎮</span></footer>
</div>
<div class="modal" id="modal" role="dialog" aria-modal="true" aria-labelledby="modalTitle"><div class="modal-box">
  <div class="modal-top"><h3 id="modalTitle">Game openen</h3><div class="modal-actions"><a id="openExternal" href="#" target="_blank" rel="noopener">Open in nieuw tabblad ↗</a><button class="secondary-btn" id="fullscreenBtn" type="button">⛶ Fullscreen</button><button class="secondary-btn" id="closeModal">Sluiten ✕</button></div></div>
  <iframe class="game-frame" id="gameFrame" title="Classroom Center gameplayer" allow="fullscreen *; gamepad; autoplay; clipboard-read; clipboard-write" allowfullscreen referrerpolicy="strict-origin-when-cross-origin"></iframe>
</div></div>

<script src="https://unpkg.com/peerjs@1.5.4/dist/peerjs.min.js"></script>
<script>
const games = [
 {name:'Minecraft Pokémon Edition',category:'Minecraft',emoji:'⛏️',desc:'Bouwen • Mijnbouw • Pokémon',url:'games/minecraft/'},
 {name:'GTA',category:'Car games',emoji:'🚔',desc:'Open wereld • Actie',url:'games/gta/'},
 {name:'Mad Pursuit',category:'Car games',emoji:'🚓',desc:'Ontsnap aan de politie • Achtervolging',url:'games/mad-pursuit/'},
 {name:'City Car Driving',category:'Car games',emoji:'🚘',desc:'Rijden • Verkennen'},
 {name:'Target Practice',category:'Shooting games',emoji:'🎯',desc:'Mikken • Uitdaging'},
 {name:'Mega Obby',category:'Obby games',emoji:'🧗',desc:'Springen • Hindernissen'},
 {name:'Haunted House',category:'Horror games',emoji:'👻',desc:'Spanning • Ontsnappen'},
 {name:'Roblox',category:'Roblox',emoji:'🧱',desc:'Ontdek miljoenen ervaringen',url:'games/roblox/'},
 {name:'Snake',category:'HTML5 Klassiek',emoji:'🐍',desc:'Klassieke slang • WASD / pijltjestoetsen',url:'https://mashukui.github.io/web-games/snake/',embed:true},
 {name:'2048',category:'HTML5 Puzzel',emoji:'🔢',desc:'Getallen combineren • Denkspel',url:'https://mashukui.github.io/web-games/2048/',embed:true},
 {name:'Breakout',category:'HTML5 Arcade',emoji:'🧱',desc:'Breek alle blokken • Arcade',url:'https://mashukui.github.io/web-games/breakout/',embed:true},
 {name:'Minesweeper',category:'HTML5 Puzzel',emoji:'💣',desc:'Vind de mijnen • Logica',url:'https://mashukui.github.io/web-games/minesweeper/',embed:true},
 {name:'Memory Match',category:'HTML5 Puzzel',emoji:'🃏',desc:'Zoek alle paren • Geheugenspel',url:'https://mashukui.github.io/web-games/memory-match/',embed:true},
 {name:'Star Defender',category:'HTML5 Actie',emoji:'🚀',desc:'Ruimtegevecht • Ontwijk en schiet',url:'https://mashukui.github.io/web-games/star-defender/',embed:true},
 {name:'Dino Run',category:'HTML5 Arcade',emoji:'🦖',desc:'Ren en spring over obstakels',url:'https://mashukui.github.io/web-games/dino-run/',embed:true},
 {name:'Piano Tap',category:'HTML5 Arcade',emoji:'🎹',desc:'Tik op de juiste tegels',url:'https://mashukui.github.io/web-games/piano-tap/',embed:true},
 {name:'Cross Road',category:'HTML5 Arcade',emoji:'🐸',desc:'Steek de weg veilig over',url:'https://mashukui.github.io/web-games/cross-road/',embed:true},
 {name:'Slide Puzzle',category:'HTML5 Puzzel',emoji:'🧩',desc:'Schuif de tegels op volgorde',url:'https://mashukui.github.io/web-games/slide-puzzle/',embed:true},
 {name:'Fruit Slice',category:'HTML5 Actie',emoji:'🍉',desc:'Snijd fruit • Vermijd bommen',url:'https://mashukui.github.io/web-games/fruit-slice/',embed:true},
 {name:'Bubble Shooter',category:'HTML5 Arcade',emoji:'🫧',desc:'Schiet bubbels en maak combinaties',url:'https://mashukui.github.io/web-games/bubble-shooter/',embed:true},
 {name:'Sudoku',category:'HTML5 Puzzel',emoji:'🔢',desc:'Sudoku • Drie moeilijkheidsgraden',url:'https://mashukui.github.io/web-games/sudoku/',embed:true},
 {name:'Merge Drop',category:'HTML5 Puzzel',emoji:'🍉',desc:'Laat fruit vallen en combineer',url:'https://mashukui.github.io/web-games/merge-drop/',embed:true},
 {name:'Water Sort',category:'HTML5 Puzzel',emoji:'🧪',desc:'Sorteer gekleurde vloeistoffen',url:'https://mashukui.github.io/web-games/water-sort/',embed:true},
 {name:'Slingshot',category:'HTML5 Actie',emoji:'🏹',desc:'Schiet met een katapult',url:'https://mashukui.github.io/web-games/slingshot/',embed:true},
 {name:'Helix Drop',category:'HTML5 Arcade',emoji:'🌀',desc:'Laat de bal door de toren vallen',url:'https://mashukui.github.io/web-games/helix-drop/',embed:true},
 {name:'Gem Match',category:'HTML5 Puzzel',emoji:'💎',desc:'Combineer edelstenen',url:'https://mashukui.github.io/web-games/gem-match/',embed:true},
 {name:'Maze Muncher',category:'HTML5 Arcade',emoji:'👾',desc:'Verzamel punten in het doolhof',url:'https://mashukui.github.io/web-games/maze-muncher/',embed:true},
 {name:'Air Hockey',category:'HTML5 Arcade',emoji:'🏒',desc:'Airhockey tegen de computer',url:'https://mashukui.github.io/web-games/air-hockey/',embed:true},
 {name:'Reversi',category:'HTML5 Klassiek',emoji:'⚪',desc:'Strategisch bordspel tegen AI',url:'https://mashukui.github.io/web-games/reversi/',embed:true},
 {name:'Battleship',category:'HTML5 Klassiek',emoji:'🚢',desc:'Zoek de vijandelijke schepen',url:'https://mashukui.github.io/web-games/battleship/',embed:true},
 {name:'Sokoban',category:'HTML5 Puzzel',emoji:'📦',desc:'Duw dozen naar de doelen',url:'https://mashukui.github.io/web-games/sokoban/',embed:true},
 {name:'Lights Out',category:'HTML5 Puzzel',emoji:'💡',desc:'Zet alle lampjes uit',url:'https://mashukui.github.io/web-games/lights-out/',embed:true},
 {name:'Tower of Hanoi',category:'HTML5 Puzzel',emoji:'🗼',desc:'Verplaats de schijven',url:'https://mashukui.github.io/web-games/hanoi/',embed:true},
 {name:'Pipe Connect',category:'HTML5 Puzzel',emoji:'🔧',desc:'Verbind de leidingen',url:'https://mashukui.github.io/web-games/pipe-connect/',embed:true},
 {name:'Rush Hour',category:'HTML5 Puzzel',emoji:'🚗',desc:'Maak de auto vrij uit de file',url:'https://mashukui.github.io/web-games/rush-hour/',embed:true},
 {name:'Mahjong Link',category:'HTML5 Puzzel',emoji:'🀄',desc:'Zoek gelijke mahjongstenen',url:'https://mashukui.github.io/web-games/mahjong-link/',embed:true},
 {name:'Nonogram',category:'HTML5 Puzzel',emoji:'🎨',desc:'Los de beeldpuzzel op',url:'https://mashukui.github.io/web-games/nonogram/',embed:true},
 {name:'Checkers',category:'HTML5 Klassiek',emoji:'🔵',desc:'Dammen tegen de computer',url:'https://mashukui.github.io/web-games/checkers/',embed:true},
 {name:'Snakes and Ladders',category:'HTML5 Klassiek',emoji:'🎲',desc:'Dobbel en race naar 100',url:'https://mashukui.github.io/web-games/snakes-ladders/',embed:true},
 {name:'Hoop Shot',category:'HTML5 Actie',emoji:'🏀',desc:'Scoor zoveel mogelijk baskets',url:'https://mashukui.github.io/web-games/hoop-shot/',embed:true},
 {name:'Mini Golf',category:'HTML5 Actie',emoji:'⛳',desc:'Speel negen minigolfbanen',url:'https://mashukui.github.io/web-games/mini-golf/',embed:true},
 {name:'Helicopter',category:'HTML5 Arcade',emoji:'🚁',desc:'Vlieg door een smalle grot',url:'https://mashukui.github.io/web-games/helicopter/',embed:true},
 {name:'Balloon Pop',category:'HTML5 Arcade',emoji:'🎈',desc:'Prik ballonnen • Ontwijk bommen',url:'https://mashukui.github.io/web-games/balloon-pop/',embed:true},
 {name:'Simon Says',category:'HTML5 Klassiek',emoji:'🎵',desc:'Onthoud en herhaal de kleuren',url:'https://mashukui.github.io/web-games/simon-says/',embed:true},
 {name:'Gomoku',category:'HTML5 Klassiek',emoji:'⚫',desc:'Vijf op een rij tegen de computer',url:'https://mashukui.github.io/web-games/gomoku/',embed:true},
 {name:'Mancala',category:'HTML5 Klassiek',emoji:'🫘',desc:'Strategisch zadenbordspel',url:'https://mashukui.github.io/web-games/mancala/',embed:true},
 {name:'Bowling',category:'HTML5 Actie',emoji:'🎳',desc:'Gooi strikes en haal 300 punten',url:'https://mashukui.github.io/web-games/bowling/',embed:true},
 {name:'Penalty Kick',category:'HTML5 Actie',emoji:'⚽',desc:"Neem penalty's en versla de keeper",url:'https://mashukui.github.io/web-games/penalty-kick/',embed:true},
 {name:'Hill Climb Racing',category:'Car games',emoji:'🚙',desc:'Offroad rijden en voertuigen upgraden',url:'https://www.drivegame.org/hill-climb-racing',external:true},
 {name:'Rally Point',category:'Car games',emoji:'🏁',desc:'3D rally door sneeuw, woestijn en gravel',url:'https://www.drivegame.org/rally-point',external:true},
 {name:'Top Speed Racing 3D',category:'Car games',emoji:'🏎️',desc:'Supercars, stad en snelheidstests',url:'https://www.drivegame.org/top-speed-racing-3d',external:true},
 {name:'Drag Race!',category:'Car games',emoji:'🚦',desc:'Dragracen en perfect schakelen',url:'https://www.drivegame.org/drag-race',external:true},
 {name:'The Drag Racing Challenge',category:'Car games',emoji:'🏎️',desc:'Kwartmijl-races en upgrades',url:'https://www.drivegame.org/the-drag-racing-challenge',external:true},
 {name:'Super Racing GT: Drag Pro',category:'Car games',emoji:'🏁',desc:"GT-dragstrips en snelle auto's",url:'https://www.drivegame.org/super-racing-gt-drag-pro',external:true},
 {name:'3D Arena Racing',category:'Car games',emoji:'🚘',desc:'3D racearena en stunts',url:'https://www.drivegame.org/3d-arena-racing',external:true},
 {name:'3D Car Simulator',category:'Car games',emoji:'🚗',desc:'Vrij rijden in een 3D-omgeving',url:'https://www.drivegame.org/3d-car-simulator',external:true},
 {name:'3D Monster Truck SkyRoads',category:'Car games',emoji:'🛻',desc:'Monstertrucks en stuntbanen',url:'https://www.drivegame.org/3d-monster-truck-skyroads',external:true},
 {name:'4x4 Drive Offroad',category:'Car games',emoji:'🚙',desc:'4x4 offroad en terreinrijden',url:'https://www.drivegame.org/4x4-drive-offroad',external:true},
 {name:'Burnout Drift: Hilltop',category:'Car games',emoji:'💨',desc:'Driften op bergwegen',url:'https://www.drivegame.org/burnout-drift-hilltop',external:true},
 {name:'Burnout Extreme Drift 2',category:'Car games',emoji:'🏎️',desc:'Driftbanen en score-uitdagingen',url:'https://www.drivegame.org/burnout-extreme-drift-2',external:true},
 {name:'Car Climb Racing',category:'Car games',emoji:'🚗',desc:"Auto's over steile parcoursen sturen",url:'https://www.drivegame.org/car-climb-racing',external:true},
 {name:'Car Drift Racers 2',category:'Car games',emoji:'💨',desc:"Driftwedstrijden en auto's",url:'https://www.drivegame.org/car-drift-racers-2',external:true},
 {name:'Car Parking Multiplayer',category:'Car games',emoji:'🅿️',desc:'Parkeren en manoeuvreren',url:'https://www.drivegame.org/car-parking-multiplayer',external:true},
 {name:'Car Rush',category:'Car games',emoji:'🚘',desc:'Verkeersrace en snelle reflexen',url:'https://www.drivegame.org/car-rush',external:true},
 {name:'Car Simulator Arena',category:'Car games',emoji:'🚗',desc:'Auto-simulator en stuntarena',url:'https://www.drivegame.org/car-simulator-arena',external:true},
 {name:'Cars Simulator',category:'Car games',emoji:'🚙',desc:"Vrij rijden met verschillende auto's",url:'https://www.drivegame.org/cars-simulator',external:true},
 {name:'City Car Driving Stunt Master',category:'Car games',emoji:'🏙️',desc:'Stadsritten en rijstunts',url:'https://www.drivegame.org/city-car-driving-stunt-master',external:true},
 {name:'City Car Driving',category:'Car games',emoji:'🚕',desc:'Stadsverkeer en realistisch rijden',url:'https://www.drivegame.org/city-car-driving',external:true},
 {name:'Hazmob FPS: Online Shooter',category:'Shooting games',emoji:'🎯',desc:'Moderne multiplayer FPS',url:'https://www.crazygames.com/game/hazmob-fps-online-shooter',external:true},
 {name:'Bullet Force',category:'Shooting games',emoji:'🔫',desc:'Tactische FPS met multiplayer en bots',url:'https://www.crazygames.com/game/bullet-force-multiplayer',external:true},
 {name:'BuildNow GG',category:'Shooting games',emoji:'🧱',desc:"Bouwen en schieten in arena's",url:'https://www.crazygames.com/game/buildnow-gg',external:true},
 {name:'SkillWarz',category:'Shooting games',emoji:'🎮',desc:'Snelle arena-FPS',url:'https://www.crazygames.com/game/skillwarz',external:true},
 {name:'Forward Assault Remix',category:'Shooting games',emoji:'🎯',desc:'Tactische team-FPS',url:'https://www.crazygames.com/game/forward-assault',external:true},
 {name:'Fragen',category:'Shooting games',emoji:'🎯',desc:'Competitieve FPS en sniper-modi',url:'https://www.crazygames.com/game/fragen',external:true},
 {name:'BodyCamera Shooter',category:'Shooting games',emoji:'📹',desc:'Singleplayer bodycam-shooter',url:'https://www.crazygames.com/game/bodycamera-shooter',external:true},
 {name:'Shell Shockers',category:'Shooting games',emoji:'🥚',desc:'Multiplayer shooter met eierpersonages',url:'https://www.crazygames.com/game/shellshockersio',external:true},
 {name:'The Battleground',category:'Shooting games',emoji:'🪖',desc:'Battle royale-shooter',url:'https://www.crazygames.com/game/the-battleground',external:true},
 {name:'Redcoats.io',category:'Shooting games',emoji:'⚔️',desc:'Historische multiplayer-shooter',url:'https://www.crazygames.com/game/redcoats-io-rcr',external:true},
 {name:'Gridpunk - 3v3 Battle Royale',category:'Shooting games',emoji:'🤖',desc:'Top-down team-shooter',url:'https://www.crazygames.com/game/gridpunk---3v3-battle-royale',external:true},
 {name:'Kirka.io',category:'Shooting games',emoji:'🟦',desc:'Voxel-FPS en parkour',url:'https://www.crazygames.com/game/kirka-io',external:true},
 {name:'Path of Survivor',category:'Shooting games',emoji:'🧟',desc:'Zombie-survival FPS',url:'https://www.crazygames.com/game/path-of-survivor',external:true},
 {name:'Time Shooter 2',category:'Shooting games',emoji:'⏱️',desc:'Actie-shooter met slow motion',url:'https://www.crazygames.com/game/time-shooter-2',external:true},
 {name:'Chicken Strike',category:'Shooting games',emoji:'🐔',desc:'Third-person actie-shooter',url:'https://www.crazygames.com/game/chicken-strike-hfm',external:true},
 {name:'Assault Bots',category:'Shooting games',emoji:'🤖',desc:'Voertuig- en mechgevechten',url:'https://www.crazygames.com/game/bot-machines',external:true},
 {name:'Western Sniper',category:'Shooting games',emoji:'🤠',desc:'Western-sluipschutterspel',url:'https://www.crazygames.com/game/western-sniper-ygk',external:true},
 {name:'Rooftop Snipers',category:'Shooting games',emoji:'🏙️',desc:'Lokale 2-speler schietduels',url:'https://www.crazygames.com/game/rooftop-snipers',external:true},
 {name:'Kour.io',category:'Shooting games',emoji:'🎯',desc:'Multiplayer FPS met verschillende spelmodi',url:'https://www.crazygames.com/game/kour-io',external:true},
 {name:'War Brokers',category:'Shooting games',emoji:'🚁',desc:'FPS met tanks, helikopters en voertuigen',url:'https://www.crazygames.com/game/war-brokers-io',external:true},
 {name:'Grand Total Anarchy',category:'GTA games',emoji:'🚔',desc:"Open wereld, auto's, missies en politieachtervolgingen",url:'https://nitzan.games/play/grand-total-anarchy',external:true},
 {name:'Gangster Crimes Online 6: Mafia City',category:'GTA games',emoji:'🏙️',desc:"Open stad, auto's en missies",url:'https://www.crazygames.com/game/gangster-crimes-online-6-mafia-city',external:true},
 {name:'Taipei Rush',category:'GTA games',emoji:'🛵',desc:'Verken Taipei te voet en op voertuigen',url:'https://www.taipei-rush.app/',external:true},
 {name:'Grand Theft Tractor',category:'GTA games',emoji:'🚜',desc:'Open wereld met voertuigen en sheriffachtervolgingen',url:'https://redneck.hertzmc.com/',external:true},
 {name:'StreetBound',category:'GTA games',emoji:'🚗',desc:'2D-stad, voertuigen, banen en politie',url:'https://divanshugoyal911.itch.io/street-bound',external:true},
 {name:'Neon Kabuki 2089',category:'GTA games',emoji:'🌃',desc:"Cyberpunkstad, auto's en co-op",url:'https://neonkabuki.com/',external:true},
 {name:'Rivas City',category:'GTA games',emoji:'💥',desc:'Destructible open city en superkrachten',url:'https://roninteon.itch.io/rivascity',external:true},
 {name:'The Simpsons: Hit & Run Recreation',category:'GTA games',emoji:'🚕',desc:'Springfield verkennen en autorijden',url:'https://vheissu.github.io/hit-and-run-web/',external:true},
 {name:'Saltreach Heat',category:'GTA games',emoji:'🚘',desc:'Open stad, missies en politieachtervolgingen',url:'https://whimcade.com/play/game-22453462',external:true},
 {name:'Ravelle Ruckus',category:'GTA games',emoji:'🚓',desc:"Stadssandbox met auto's en politie",url:'https://whimcade.com/play/game-cb265ed1',external:true},
 {name:'Truly Normal Guy',category:'GTA games',emoji:'🚁',desc:"Auto's, motoren en missies in een kuststad",url:'https://agentgames.dev/play/truly-normal-guy',external:true},
 {name:'Neon Bay',category:'GTA games',emoji:'🌆',desc:'Vrij rijden, driften en politieachtervolgingen',url:'https://l1vsun.github.io/NEONBAY/',external:true},
 {name:'Teleoperator',category:'GTA games',emoji:'🚕',desc:'Samen rijden in een nagebouwde stad',url:'https://teleoperator.mindblown.ai/',external:true},
 {name:'Neon Tide',category:'GTA games',emoji:'🌃',desc:'Neonstad, supercars en wanted-level',url:'https://promptpotatogames.itch.io/neon-tide',external:true},
 {name:'London Rush',category:'GTA games',emoji:'🇬🇧',desc:'Rondrijden door een Londense stad',url:'https://www.londonrush.online/',external:true},
 {name:'Mafioso',category:'GTA games',emoji:'🕴️',desc:"Maffiaverhaal met auto's en shootouts",url:'https://www.vibegamesstudio.com/mafioso/',external:true},
 {name:'Saltmirror Shifts',category:'GTA games',emoji:'🚗',desc:"Stadssandbox met auto's en straatactie",url:'https://whimcade.com/play/game-49c998e5',external:true},
 {name:'LIVINGTOWN',category:'GTA games',emoji:'🏙️',desc:'Stadsimulatie met verkeer en hulpdiensten',url:'https://fis4med2.itch.io/livingtown',external:true},
 {name:'FIRESTARTER - LET IT BURN',category:'GTA games',emoji:'🔥',desc:'Destructible stad en politie-escalatie',url:'https://todd-dillerson.itch.io/firestarter-let-it-burn',external:true},
{name:'Battle Race',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Snow Rider',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Levels 67',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Football Bros',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Moto X3M Winter',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Nitro Car Online',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Granny',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Goalkeeper 3D',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Jump or Fall',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Goal Master',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Blox.Party',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Dune & Dash',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Death Run',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Agar 2026',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Steel knife',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Table Tennis Tour',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Granny 3',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'GO Vibes',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Basketball Stars',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Gunspin',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Basket Random',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Ragdoll Freefall',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'NCR',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Men’s Duel',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Ks2 Teams',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Ramp Car',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Extreme Racing',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Gta Simulator',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Real Kart',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Drift Race',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Knife Smash',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Bus Simulator',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Plants vs Zombies',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Asphalt Rush',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Basketball Starts',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Soccer Random',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Volley Random',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Boxing Random',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Basket Bros 27',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Obby Keyboard',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Wave challenges',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'CS 1.6',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Red & Blue 4',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Find the Needle',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Meme: Tash',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Rooftop Run',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'KartZooka.io',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Zomblox',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'World Destroyer',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'CS2: Surf',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Call of Battle',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Tsunami Brainrots',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Diep.io',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Tram Simulator',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Break It All',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Forest Survival',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Snow Rider 2',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'F16 Jet Simulator',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Sound Effects',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'67 Clicker',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Extreme Boat',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Papa\'s Series',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Obby Bots',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Chicken Royale',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Counter-Strike',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Slobe Ball 5',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Ultrakill',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'level 2',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'City Spider',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Drift Hunters - 26',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Mysterious House',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Scary Shawarma Kiosk',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'It\'s Closed',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Buckshot Roulette',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Delivery Mystery',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'The Man from the Window',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'GTA 3',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Stickman Football',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'2048 Snake',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Maggar 2026',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'PAC Man 2027',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'YouTube',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Red vs Blue 2',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Climb Extreme',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Build a Big Army!',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Obby Snowboard',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Pokemon Series',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Unreal Drift',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Archers',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Truk',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Clash',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Diep.io Online',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Escape from Prison',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Cluster Rush',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Zone Survival',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Football Blast',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Monster Truck: Derby',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'CS: Surf',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Plants vs Zombies Fusion Story Mod',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Shrek Escape from the Swamp',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Backrooms Level 2',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Artillery Vs Tanks',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Zero to Millionaire!',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Friday Night Funkin Series',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Only Up!',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Picnic with Granny',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Mr. Dude',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Speed per Click',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Red vs Blue 3',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Race: Online City',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Real Pool 3D',category:'Classroom Center',emoji:'🎮',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Jacksmith',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Thumb Fighter',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'BTD5',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Sprinter Flash',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'City Siege Series',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Hobo 6',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Hobo',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Hobo Prison Brawl',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Hobo 3 Wanted',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Boneless Girl',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Shopping Cart',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Raccoon Racing',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Age of War',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Happy Wheels',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Super Mario 63',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Crazy Penguin Catapult',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Bomb It 4',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Smileys War',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'GunMaster Onslaught',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Crazy Flasher 3',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Thing Thing 4',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Toss the Turtle',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Gun Mayhem 1',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Ownage Burst',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Madness Accelerant',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Intrusion',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Aqua Turret',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Matrix',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Plazma Burst',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'School Principal',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Hold the Line',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Special Mission',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Ricochet Kills',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Gun Mayhem 2',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Alien Hominid',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Warfare 1917',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Territory Stickman War',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'The Last Stand',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Strike Heroes 2',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Commando',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Floor One The Chainsaw',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Flash Sonic',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Overkill Apache',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Samurai Jack',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Punch the Drump',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Acid Bunny',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Swords and Sandals 2',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Achilles',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Tanks',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Avatar Fortress Fight',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Learn to Fly',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Goku',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Miami Shark',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Plumet 2',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Dune Runners',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Stick Badminton',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Browman',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Travolta',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Dragon Devolution',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Peace Cup Shoot',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Tetris',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Gold Miner 2',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Pacman',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Riddle School 2',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Axis Football League',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Stick War',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Bloxorz',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Mortal Kombat',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Pizza Making',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Bethilo Streak',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Zombie Exploder',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Fancy Pants',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Sword',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'The Flood Runner 2',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Hipster Kickball',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Bounzy 2',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Kim vs Abubo',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Cat Fight',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Arcana Fight',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Dog vs Cat',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Dragon Fist 3',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Journey to the Center of Mind',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Electricman 2',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Rage 3',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Dead Samurai',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Stickman Fightman',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Dad\'s Me',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Siegius',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Warfare 1944',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Boxhead 2',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Alias',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'School Flirting',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Black Knight',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'BTD',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Gravity Driver',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Ambulance Rush',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Fireboy and Watergirl',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Mineblock 2D',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Bleach vs Naruto',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Strike Force Kitty',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Batman Coblebot',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Ben 10 Savage',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Cactus McCoy 2',category:'Flash games',emoji:'🕹️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Nitro Car',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Drift Hunters 2026',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'RocketGoal.io',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Monster Truck',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Descent Adventure',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Runaway Racer',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Driven Wild',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'GTA Mods',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'GTO Drift',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Driving Force 3',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Stunt Dirt Bike',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Realistic Car',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Cyberbung Racing',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'ATV Extreme',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'GTA 1',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Wheely',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Drift RU',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Uphill Rush',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Sky Race',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Parking Fury 3',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Rich Cars 3',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Hang On Motorcycle',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Diesel and Death',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'FMX Team',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Deadly Stunts',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Ben 10 Racing',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Bump Battle',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Online Car Arena',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Hover Racer Drive',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Coaster Racer',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Traffic Run',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Dune Buggy',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Slow Roads',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Big Truck 2',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Big Truck Adventures',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Survival Race',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Racing Arena',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Big Truck 3',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Mining Truck',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Mountain Bike',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Truck Devil',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Drag Racer V3',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Zoo Transport',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Parking Fury 2',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Car Parking',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Coal Express',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Drift Simulator',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Escape Road',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Turbo Arena',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Turbo Spirit',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Crazy Crash',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Shapy Runner',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Choo-Choo Charles',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Action Driving',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Stick Annihilation',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Real Car Driving',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Super New Bike',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Steep Descent',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Truck Simulator',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Supercar Duel',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true},
{name:'Drive Online',category:'Driving games',emoji:'🏎️',desc:'Speel via de ingebouwde Classroom Center-gameplayer',url:'https://script.google.com/macros/s/AKfycby7slDCVAIz2uSLyBBWyn9n4cgk1mF6kmXOHBQ-hh5Qdlda7QEqwYtrF82KIL_MBSArMQ/exec',embed:true}
];
let category='Alles', favorites=new Set(), onlyFavorites=false;
const grid=document.getElementById('grid'), search=document.getElementById('search'), empty=document.getElementById('empty');
function render(){
 let list=games.filter(g=>(category==='Alles'||category==='Favorieten'||g.category===category)&&(!onlyFavorites||favorites.has(g.name))&&(category!=='Favorieten'||favorites.has(g.name))&&g.name.toLowerCase().includes(search.value.toLowerCase()));
 if(document.getElementById('sort').value==='az') list.sort((a,b)=>a.name.localeCompare(b.name));
 grid.innerHTML=list.map(g=>`<article class="game"><div class="art" aria-hidden="true">${g.emoji}</div><div class="game-content"><div class="game-title">${g.name}</div><div class="game-meta">${g.category} · ${g.desc}</div><div class="game-actions"><button class="play" data-play="${g.name}">SPEEL NU →</button><button class="fav ${favorites.has(g.name)?'selected':''}" data-fav="${g.name}" aria-label="${favorites.has(g.name)?'Verwijder':'Voeg toe aan'} favorieten">${favorites.has(g.name)?'♥':'♡'}</button></div></div></article>`).join('');
 document.getElementById('count').textContent=`${list.length} ${list.length===1?'game':'games'}`; empty.style.display=list.length?'none':'block';
}
document.getElementById('filters').addEventListener('click',e=>{const b=e.target.closest('button[data-category]');if(!b)return;category=b.dataset.category;onlyFavorites=category==='Favorieten';document.querySelectorAll('.filter').forEach(x=>x.classList.toggle('active',x===b));render();});
search.addEventListener('input',render);document.getElementById('sort').addEventListener('change',render);
grid.addEventListener('click',e=>{const f=e.target.closest('[data-fav]');if(f){const n=f.dataset.fav;favorites.has(n)?favorites.delete(n):favorites.add(n);render();return;}const p=e.target.closest('[data-play]');if(p)openGame(p.dataset.play);});
function openGame(name){
 const game=games.find(g=>g.name===name); if(!game)return;
 document.getElementById('modalTitle').textContent=game.name;
 document.getElementById('gameFrame').src=game.url || 'about:blank';
 const externalLink=document.getElementById('openExternal');
 if(game.url){ externalLink.href=game.url; externalLink.style.display='inline'; }
 else { externalLink.href='#'; externalLink.style.display='none'; }
 document.getElementById('modal').classList.add('open');
}
function closeGameModal(){
 document.getElementById('modal').classList.remove('open');
 document.getElementById('gameFrame').src='about:blank';
}
document.getElementById('closeModal').onclick=closeGameModal;
document.getElementById('fullscreenBtn').onclick=async()=>{
 const target=document.querySelector('.modal-box');
 try { if(!document.fullscreenElement){ await target.requestFullscreen(); } else { await document.exitFullscreen(); } }
 catch(err){ alert('Fullscreen wordt door deze browser of gamehost niet ondersteund.'); }
};
document.addEventListener('fullscreenchange',()=>{document.getElementById('fullscreenBtn').textContent=document.fullscreenElement?'⛶ Venster herstellen':'⛶ Fullscreen';});
document.getElementById('modal').addEventListener('click',e=>{if(e.target.id==='modal')closeGameModal();});
document.addEventListener('keydown',e=>{if(e.key==='Escape')closeGameModal();});
document.getElementById('randomBtn').onclick=()=>openGame(games[Math.floor(Math.random()*games.length)].name);
document.getElementById('favNav').onclick=()=>{category='Favorieten';onlyFavorites=true;document.querySelectorAll('.filter').forEach(x=>x.classList.toggle('active',x.dataset.category==='Favorieten'));render();};
document.getElementById('menuBtn').onclick=()=>document.getElementById('nav').classList.toggle('open');
render();

// Peer-to-peer party minigames. Requires internet access to PeerJS signaling.
const partyStatus=document.getElementById('partyStatus');
const partyLobby=document.getElementById('partyLobby');
const partyCodeLabel=document.getElementById('partyCodeLabel');
const partyGame=document.getElementById('partyGame');
const partyCanvas=document.getElementById('partyCanvas');
const pctx=partyCanvas.getContext('2d');
let partyPeer=null, partyConn=null, partyHost=false, partyCode='', partyMode='race';
let gameRunning=false, gameLoop=null, lastBroadcast=0;
let players=[{x:180,y:250,angle:0,score:0},{x:720,y:250,angle:Math.PI,score:0}];
let localInput={up:false,down:false,left:false,right:false,fire:false};
let shots=[];
function setPartyStatus(t){partyStatus.textContent=t;}
function newCode(){return String(Math.floor(100000+Math.random()*900000));}
function setupPeer(){
 return new Promise((resolve,reject)=>{
  if(typeof Peer==='undefined'){reject(new Error('PeerJS kon niet laden. Controleer je internetverbinding.'));return;}
  const code=newCode(); const peer=new Peer('alblas-'+code);
  peer.on('open',id=>resolve({peer,code:id.slice(-6)}));
  peer.on('connection',conn=>{if(partyConn){conn.close();return;}partyConn=conn;wireConnection();});
  peer.on('error',err=>{reject(err);});
 });
}
function wireConnection(){
 partyConn.on('open',()=>{setPartyStatus('Verbonden met een vriend! Kies een game en start.');partyConn.send({type:'hello'});});
 partyConn.on('data',msg=>{
  if(!msg||typeof msg!=='object')return;
  if(msg.type==='hello'){setPartyStatus('Een vriend is verbonden. Klaar om te spelen!');}
  if(msg.type==='input'&&partyHost){players[1].input=msg.input||{};}
  if(msg.type==='state'&&!partyHost){players=msg.players||players;shots=msg.shots||shots;drawPartyGame();}
  if(msg.type==='start'){partyMode=msg.mode;beginPartyGame();}
 });
 partyConn.on('close',()=>{setPartyStatus('De verbinding met je vriend is verbroken.');stopPartyGame();partyConn=null;});
 partyConn.on('error',()=>setPartyStatus('Verbindingsfout. Probeer opnieuw met een nieuwe partycode.'));
}
document.getElementById('createParty').onclick=async()=>{
 leaveParty(false);setPartyStatus('Party wordt aangemaakt…');
 try{const result=await setupPeer();partyPeer=result.peer;partyHost=true;partyCode=result.code;partyCodeLabel.textContent=partyCode;partyLobby.hidden=false;setPartyStatus('Deel de code met je vriend. Wachten op verbinding…');}
 catch(e){setPartyStatus('Party aanmaken mislukt: '+(e.message||'probeer opnieuw.'));}
};
document.getElementById('joinParty').onclick=()=>{
 const code=document.getElementById('joinCode').value.trim();
 if(!/^\d{6}$/.test(code)){setPartyStatus('Vul een partycode van 6 cijfers in.');return;}
 leaveParty(false);setPartyStatus('Verbinden met party '+code+'…');
 if(typeof Peer==='undefined'){setPartyStatus('PeerJS kon niet laden. Controleer je internetverbinding.');return;}
 partyPeer=new Peer();
 partyPeer.on('open',()=>{partyConn=partyPeer.connect('alblas-'+code,{reliable:true});partyHost=false;partyCode=code;partyCodeLabel.textContent=code;partyLobby.hidden=false;wireConnection();});
 partyPeer.on('error',e=>setPartyStatus('Kan niet verbinden: '+(e.type==='peer-unavailable'?'partycode niet gevonden.':e.message||e.type)));
};
document.getElementById('startPartyGame').onclick=()=>{
 if(!partyHost){setPartyStatus('Alleen de host kan de game starten.');return;}
 if(!partyConn||!partyConn.open){setPartyStatus('Wacht tot een vriend met de party verbonden is.');return;}
 partyMode=document.getElementById('partyMode').value;
 partyConn.send({type:'start',mode:partyMode});beginPartyGame();
};
function beginPartyGame(){
 players=[{x:180,y:250,angle:0,score:0,input:{}},{x:720,y:250,angle:Math.PI,score:0,input:{}}];shots=[];
 partyGame.classList.add('active');gameRunning=true;
 document.getElementById('partyHelp').textContent=partyMode==='race'?'Race: WASD/pijltjes om te sturen en te rijden. Rijd samen in dezelfde arena.':'Shooter: WASD/pijltjes om te bewegen, spatie om te schieten. Raak je tegenstander!';
 if(gameLoop)cancelAnimationFrame(gameLoop);
 tickPartyGame();
}
function stopPartyGame(){gameRunning=false;if(gameLoop)cancelAnimationFrame(gameLoop);partyGame.classList.remove('active');}
function tickPartyGame(){
 if(!gameRunning)return;
 const now=performance.now();
 if(partyHost){
  for(let i=0;i<2;i++){const p=players[i],inp=i===0?localInput:(p.input||{});const speed=partyMode==='race'?3.2:3.8;
   if(partyMode==='race'){if(inp.left)p.angle-=.055;if(inp.right)p.angle+=.055;if(inp.up){p.x+=Math.cos(p.angle)*speed;p.y+=Math.sin(p.angle)*speed;}if(inp.down){p.x-=Math.cos(p.angle)*speed*.65;p.y-=Math.sin(p.angle)*speed*.65;}}
   else {if(inp.left)p.x-=speed;if(inp.right)p.x+=speed;if(inp.up)p.y-=speed;if(inp.down)p.y+=speed;if(inp.fire&&now-(p.lastShot||0)>420){shots.push({x:p.x,y:p.y,vx:i===0?7:-7,owner:i});p.lastShot=now;}}
   p.x=Math.max(24,Math.min(876,p.x));p.y=Math.max(24,Math.min(482,p.y));
  }
  shots=shots.filter(s=>s.x>0&&s.x<900&&s.y>0&&s.y<506);
  shots.forEach(s=>{s.x+=s.vx;const target=players[1-s.owner];if(Math.hypot(s.x-target.x,s.y-target.y)<22){players[s.owner].score++;s.x=-10;}});
  if(partyConn&&partyConn.open&&now-lastBroadcast>45){partyConn.send({type:'state',players,shots});lastBroadcast=now;}
 }
 drawPartyGame();gameLoop=requestAnimationFrame(tickPartyGame);
}
function drawPartyGame(){
 const c=pctx;c.clearRect(0,0,900,506);c.fillStyle='#111827';c.fillRect(0,0,900,506);
 if(partyMode==='race'){
  c.strokeStyle='#657084';c.lineWidth=110;c.strokeRect(110,75,680,356);c.strokeStyle='#e2e8f0';c.lineWidth=3;c.setLineDash([18,16]);c.strokeRect(110,75,680,356);c.setLineDash([]);
  c.fillStyle='#aab4c5';c.font='18px Arial';c.fillText('RACE ARENA',365,253);
 }else{
  c.strokeStyle='#34445c';c.lineWidth=4;for(let x=45;x<900;x+=60){c.beginPath();c.moveTo(x,0);c.lineTo(x,506);c.stroke();}for(let y=45;y<506;y+=60){c.beginPath();c.moveTo(0,y);c.lineTo(900,y);c.stroke();}
 }
 players.forEach((p,i)=>{c.save();c.translate(p.x,p.y);if(partyMode==='race'){c.rotate(p.angle);c.fillStyle=i?'#45b7ff':'#ff4655';c.fillRect(-18,-10,36,20);c.fillStyle='#111';c.fillRect(3,-7,9,14);}else{c.fillStyle=i?'#45b7ff':'#ff4655';c.beginPath();c.arc(0,0,17,0,Math.PI*2);c.fill();c.fillStyle='white';c.fillRect(i?-18:-3,-4,21,8);}c.restore();});
 shots.forEach(s=>{c.fillStyle='#ffd166';c.beginPath();c.arc(s.x,s.y,6,0,Math.PI*2);c.fill();});
 c.fillStyle='white';c.font='bold 20px Arial';c.fillText('Jij: '+players[partyHost?0:1].score,24,32);c.fillText('Tegenstander: '+players[partyHost?1:0].score,24,58);
}
function setKey(key,val){const k=key.toLowerCase();if(['w','arrowup'].includes(k))localInput.up=val;if(['s','arrowdown'].includes(k))localInput.down=val;if(['a','arrowleft'].includes(k))localInput.left=val;if(['d','arrowright'].includes(k))localInput.right=val;if(k===' ')localInput.fire=val;if(!partyHost&&partyConn&&partyConn.open)partyConn.send({type:'input',input:localInput});}
document.addEventListener('keydown',e=>{if(['ArrowUp','ArrowDown','ArrowLeft','ArrowRight',' '].includes(e.key))e.preventDefault();setKey(e.key,true);});
document.addEventListener('keyup',e=>setKey(e.key,false));
partyCanvas.addEventListener('pointerdown',()=>{localInput.fire=true;setKey(' ',true);});
partyCanvas.addEventListener('pointerup',()=>{localInput.fire=false;setKey(' ',false);});
function leaveParty(update=true){
 stopPartyGame();if(partyConn){partyConn.close();partyConn=null;}if(partyPeer){partyPeer.destroy();partyPeer=null;}partyHost=false;partyCode='';partyLobby.hidden=true;setPartyStatus('Party verlaten.');if(!update)partyStatus.textContent='Verbinding wordt voorbereid…';
}
document.getElementById('leaveParty').onclick=()=>leaveParty();
window.addEventListener('beforeunload',()=>{if(partyPeer)partyPeer.destroy();});

</script>
</body>
</html>
