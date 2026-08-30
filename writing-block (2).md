```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1.0">
<title>Hardvex 1.0</title>

<style>
*{box-sizing:border-box}
html,body{margin:0;width:100%;height:100%;overflow:hidden}
body{
font-family:Arial,Helvetica,sans-serif;
color:#eef3f8;
background:#070b10;
transition:.3s;
}
body.wall1{background:radial-gradient(circle at 75% 15%,#40536a,transparent 35%),linear-gradient(135deg,#030507,#111b26)}
body.wall2{background:radial-gradient(circle at 20% 20%,#5a4567,transparent 35%),linear-gradient(135deg,#08050d,#211729)}
body.wall3{background:radial-gradient(circle at 80% 80%,#365b4e,transparent 35%),linear-gradient(135deg,#030907,#122019)}
body.wall4{background:radial-gradient(circle at 50% 10%,#555,transparent 35%),linear-gradient(135deg,#020202,#191919)}

button,input,select{font:inherit}
button{
color:#fff;cursor:pointer;border:1px solid #2c3947;
background:#111923;border-radius:10px;padding:11px 15px;
transition:.15s
}
button:hover{background:#25313e;transform:translateY(-1px)}
button:active{transform:scale(.98)}
button:disabled{opacity:.5;cursor:default;transform:none}
input,select{
color:#fff;background:#080d13;border:1px solid #2b3947;
border-radius:9px;padding:12px;outline:none
}

/* BOOT */
#boot{
position:fixed;inset:0;z-index:99999;
display:flex;align-items:center;justify-content:center;
text-align:center;background:#020406;transition:1s
}
.bootLogo{font-size:clamp(42px,7vw,75px);font-weight:900;letter-spacing:12px}
.bootVersion{margin-top:8px;font-size:11px;letter-spacing:4px;color:#748092}
.bootClock{font-size:clamp(45px,7vw,70px);font-weight:200;margin-top:35px}
.bootDate{color:#7e8998;margin-top:6px}
.bootHint{position:absolute;bottom:35px;color:#697585;font-size:12px}
.bootArrow{font-size:25px;margin-top:7px}

/* DESKTOP */
#desktop{height:100vh;display:flex;flex-direction:column}
.topbar{
height:62px;flex-shrink:0;display:flex;align-items:center;
justify-content:space-between;padding:0 24px;
background:rgba(4,7,11,.84);backdrop-filter:blur(18px);
border-bottom:1px solid #273340
}
.brand{font-weight:900;letter-spacing:5px}
.version{font-size:11px;letter-spacing:2px;color:#768395;margin-left:8px}
.status{font-size:12px;color:#8c98a7}
.statusDot{display:inline-block;width:7px;height:7px;border-radius:50%;background:#d5dee8;margin-right:7px}
.workspace{flex:1;overflow:auto;padding:38px}
.container{width:min(1250px,100%);margin:auto}
.welcome{display:flex;justify-content:space-between;align-items:end;margin-bottom:32px}
.welcome h1{font-size:48px;letter-spacing:-2px;margin:0}
.welcome p{color:#8d99a8;margin-top:8px}
.desktopClock{font-size:40px;font-weight:200}
.section{font-size:11px;letter-spacing:2px;text-transform:uppercase;color:#aeb9c6;margin-bottom:13px}
.apps{display:grid;grid-template-columns:repeat(4,1fr);gap:14px}
.app{
min-height:145px;text-align:left;padding:20px;
background:rgba(10,16,23,.9);border:1px solid #273340;border-radius:16px
}
.app:hover{border-color:#566678;background:#151e28}
.icon{
width:46px;height:46px;display:flex;align-items:center;
justify-content:center;font-size:21px;background:#17212c;
border:1px solid #2c3947;border-radius:12px;margin-bottom:16px
}
.appName{font-weight:700}
.appDesc{font-size:12px;color:#8491a1;margin-top:7px}

/* TASKBAR */
.taskbar{
height:64px;flex-shrink:0;display:flex;align-items:center;
justify-content:center;gap:8px;background:rgba(3,6,10,.93);
backdrop-filter:blur(20px);border-top:1px solid #273340
}
.task{width:44px;height:44px;padding:0;font-size:18px}

/* WINDOWS */
.window{
position:fixed;inset:62px 0 64px;z-index:5000;
display:none;flex-direction:column;background:#080c12
}
.window.active{display:flex}
.windowHeader{
height:60px;flex-shrink:0;display:flex;align-items:center;
gap:12px;padding:0 20px;background:#090d13;
border-bottom:1px solid #273340
}
.windowHeader h2{font-size:16px;margin:0}
.spacer{flex:1}
.windowContent{width:min(1150px,100%);margin:auto;flex:1;overflow:auto;padding:30px}
.card{
background:#0d141c;border:1px solid #273340;border-radius:16px;
padding:23px;margin-bottom:15px
}
.card h1,.card h2,.card h3{margin-top:0}
.muted{color:#8b98a8;line-height:1.55}

/* GAMES */
.gameGrid{display:grid;grid-template-columns:repeat(3,1fr);gap:14px}
.game{
background:#0d141c;border:1px solid #273340;border-radius:15px;
padding:22px;position:relative
}
.gameIcon{font-size:36px;margin-bottom:12px}
.game p{font-size:12px;color:#8794a4;margin:7px 0 0}
.gameActions{display:flex;gap:8px;margin-top:18px;flex-wrap:wrap}
.deleteButton{background:#181216;border-color:#49353d}
.deleteButton:hover{background:#332027}

/* SETTINGS */
.setting{padding:20px 0;border-bottom:1px solid #202a35}
.setting:last-child{border-bottom:0}
.settingTitle{font-weight:700;margin-bottom:6px}
.settingDesc{font-size:12px;color:#8794a4;margin-bottom:14px}
.wallpapers{display:grid;grid-template-columns:repeat(4,1fr);gap:10px}
.wallpaper{height:85px;border-radius:12px;border:2px solid transparent;cursor:pointer}
.wallpaper:hover,.wallpaper.selected{border-color:#e0e7ef}
.w1{background:radial-gradient(circle at 75% 20%,#40536a,transparent 45%),#080c12}
.w2{background:radial-gradient(circle at 20% 20%,#5a4567,transparent 45%),#0b0710}
.w3{background:radial-gradient(circle at 80% 80%,#365b4e,transparent 45%),#050a08}
.w4{background:radial-gradient(circle at 50% 20%,#555,transparent 45%),#030303}

/* FILES */
.fileInput{
width:100%;padding:18px;border:1px dashed #415061;border-radius:12px;
background:#080d13;color:#aeb8c4;margin-top:16px
}
.fileResult{margin-top:14px;padding:16px;border-radius:11px;background:#111923;border:1px solid #2a3745}

/* LOCK */
#lock{
position:fixed;inset:0;z-index:90000;display:none;
align-items:center;justify-content:center;text-align:center;background:#020406
}
#lock.active{display:flex}
.lockBox{width:min(390px,90%)}
.lockLogo{font-size:38px;font-weight:900;letter-spacing:8px}
.lockTime{font-size:52px;font-weight:200;margin:24px 0}
.lockUser{color:#8794a4;margin-bottom:17px}
.pinInput{width:100%;text-align:center;letter-spacing:7px;font-size:20px;margin-bottom:10px}
.error{height:20px;font-size:12px;color:#c7d0da;margin-top:9px}

/* POWER */
#powerScreen{
position:fixed;inset:0;z-index:95000;display:none;
align-items:center;justify-content:center;text-align:center;background:#000
}
#powerScreen.active{display:flex}
.powerLogo{font-size:55px;font-weight:900;letter-spacing:10px}

/* NOTIFICATION */
#notification{
position:fixed;right:20px;bottom:84px;z-index:999999;
padding:13px 17px;background:#151e28;border:1px solid #3b4857;
border-radius:12px;opacity:0;transform:translateY(12px);
pointer-events:none;transition:.25s
}
#notification.show{opacity:1;transform:translateY(0)}

@media(max-width:900px){
.apps{grid-template-columns:repeat(2,1fr)}
.gameGrid{grid-template-columns:repeat(2,1fr)}
}
@media(max-width:600px){
.workspace{padding:20px}
.apps,.gameGrid{grid-template-columns:1fr}
.welcome{display:block}
.desktopClock{margin-top:18px}
.welcome h1{font-size:36px}
.topbar{padding:0 15px}
.status{display:none}
}
</style>
</head>

<body class="wall1">

<div id="boot">
<div>
<div class="bootLogo">HARDVEX</div>
<div class="bootVersion">HARDVEX 1.0</div>
<div class="bootClock" id="bootClock">00:00</div>
<div class="bootDate" id="bootDate"></div>
</div>
<div class="bootHint">
<span data-i18n="bootHint">Scroll or press Enter to start</span>
<div class="bootArrow">↓</div>
</div>
</div>

<div id="desktop">

<header class="topbar">
<div>
<span class="brand">HARDVEX</span>
<span class="version">1.0</span>
</div>
<div class="status">
<span class="statusDot"></span>
<span data-i18n="ready">System Ready</span>
•
<span id="topClock">00:00</span>
</div>
</header>

<main class="workspace">
<div class="container">

<div class="welcome">
<div>
<h1 data-i18n="welcome">Welcome.</h1>
<p data-i18n="subtitle">Hardvex 1.0 — your technology desktop.</p>
</div>
<div class="desktopClock" id="desktopClock">00:00</div>
</div>

<div class="section" data-i18n="applications">Applications</div>

<div class="apps">

<button class="app" onclick="openStore()">
<div class="icon">▦</div>
<div class="appName" data-i18n="store">Hardvex Store</div>
<div class="appDesc" data-i18n="storeDesc">Games and software.</div>
</button>

<button class="app" onclick="openItch()">
<div class="icon">🎮</div>
<div class="appName">itch.io</div>
<div class="appDesc" data-i18n="itchDesc">Real indie games.</div>
</button>

<button class="app" onclick="openBrowser()">
<div class="icon">◉</div>
<div class="appName" data-i18n="browser">Browser</div>
<div class="appDesc" data-i18n="browserDesc">Open the web.</div>
</button>

<button class="app" onclick="openFiles()">
<div class="icon">□</div>
<div class="appName" data-i18n="files">Files</div>
<div class="appDesc" data-i18n="filesDesc">Open local files.</div>
</button>

<button class="app" onclick="openSettings()">
<div class="icon">⚙</div>
<div class="appName" data-i18n="settings">Settings</div>
<div class="appDesc" data-i18n="settingsDesc">Customize Hardvex.</div>
</button>

<button class="app" onclick="openProfile()">
<div class="icon">●</div>
<div class="appName" data-i18n="profile">Profile</div>
<div class="appDesc" data-i18n="profileDesc">Your local profile.</div>
</button>

<button class="app" onclick="openSearch()">
<div class="icon">⌕</div>
<div class="appName" data-i18n="search">Search</div>
<div class="appDesc" data-i18n="searchDesc">Search the web.</div>
</button>

<button class="app" onclick="openPower()">
<div class="icon">⏻</div>
<div class="appName" data-i18n="power">Power</div>
<div class="appDesc" data-i18n="powerDesc">Lock or restart Hardvex.</div>
</button>

</div>

<div class="section" style="margin-top:38px" data-i18n="installed">
Installed Games
</div>

<div id="installedGames" class="gameGrid"></div>

</div>
</main>

<footer class="taskbar">
<button class="task" onclick="openStore()">▦</button>
<button class="task" onclick="openItch()">🎮</button>
<button class="task" onclick="openBrowser()">◉</button>
<button class="task" onclick="openFiles()">□</button>
<button class="task" onclick="openSettings()">⚙</button>
<button class="task" onclick="openProfile()">●</button>
<button class="task" onclick="openSearch()">⌕</button>
<button class="task" onclick="openPower()">⏻</button>
</footer>
</div>

<div id="window" class="window">
<div class="windowHeader">
<button onclick="closeWindow()" data-i18n="back">← Back</button>
<h2 id="windowTitle">Hardvex</h2>
<div class="spacer"></div>
</div>
<div id="windowContent" class="windowContent"></div>
</div>

<div id="notification"></div>

<div id="lock">
<div class="lockBox">
<div class="lockLogo">HARDVEX</div>
<div class="lockTime" id="lockClock">00:00</div>
<div class="lockUser" id="lockUser">User</div>
<input id="pinInput" class="pinInput" type="password" inputmode="numeric" maxlength="6" placeholder="PIN" onkeydown="if(event.key==='Enter')unlock()">
<button onclick="unlock()" data-i18n="unlock">Unlock</button>
<div class="error" id="pinError"></div>
</div>
</div>

<div id="powerScreen">
<div>
<div class="powerLogo">HARDVEX</div>
<div style="color:#667180;margin-top:12px" data-i18n="turnedOff">Hardvex 1.0 is turned off.</div>
<button style="margin-top:25px" onclick="powerOn()" data-i18n="start">Start Hardvex</button>
</div>
</div>

<script>
/* LANGUAGE SYSTEM */

const translations={
en:{
bootHint:"Scroll or press Enter to start",
ready:"System Ready",
welcome:"Welcome.",
subtitle:"Hardvex 1.0 — your technology desktop.",
applications:"Applications",
store:"Hardvex Store",
storeDesc:"Games and software.",
itchDesc:"Real indie games.",
browser:"Browser",
browserDesc:"Open the web.",
files:"Files",
filesDesc:"Open local files.",
settings:"Settings",
settingsDesc:"Customize Hardvex.",
profile:"Profile",
profileDesc:"Your local profile.",
search:"Search",
searchDesc:"Search the web.",
power:"Power",
powerDesc:"Lock or restart Hardvex.",
installed:"Installed Games",
back:"← Back",
unlock:"Unlock",
turnedOff:"Hardvex 1.0 is turned off.",
start:"Start Hardvex"
},
hr:{
bootHint:"Skrolaj ili pritisni Enter za početak",
ready:"Sustav spreman",
welcome:"Dobrodošao.",
subtitle:"Hardvex 1.0 — tvoje tehnološko računalo.",
applications:"Aplikacije",
store:"Hardvex Store",
storeDesc:"Igre i softver.",
itchDesc:"Prave indie igre.",
browser:"Preglednik",
browserDesc:"Otvori internet.",
files:"Datoteke",
filesDesc:"Otvori lokalne datoteke.",
settings:"Postavke",
settingsDesc:"Prilagodi Hardvex.",
profile:"Profil",
profileDesc:"Tvoj lokalni profil.",
search:"Pretraživanje",
searchDesc:"Pretraži internet.",
power:"Napajanje",
powerDesc:"Zaključaj ili ponovno pokreni Hardvex.",
installed:"Instalirane igre",
back:"← Natrag",
unlock:"Otključaj",
turnedOff:"Hardvex 1.0 je isključen.",
start:"Pokreni Hardvex"
},
de:{
bootHint:"Scrolle oder drücke Enter zum Starten",
ready:"System bereit",
welcome:"Willkommen.",
subtitle:"Hardvex 1.0 — dein Technologie-Desktop.",
applications:"Anwendungen",
store:"Hardvex Store",
storeDesc:"Spiele und Software.",
itchDesc:"Echte Indie-Spiele.",
browser:"Browser",
browserDesc:"Das Internet öffnen.",
files:"Dateien",
filesDesc:"Lokale Dateien öffnen.",
settings:"Einstellungen",
settingsDesc:"Hardvex anpassen.",
profile:"Profil",
profileDesc:"Dein lokales Profil.",
search:"Suche",
searchDesc:"Das Internet durchsuchen.",
power:"Power",
powerDesc:"Sperren oder Hardvex neu starten.",
installed:"Installierte Spiele",
back:"← Zurück",
unlock:"Entsperren",
turnedOff:"Hardvex 1.0 ist ausgeschaltet.",
start:"Hardvex starten"
},
fr:{
bootHint:"Faites défiler ou appuyez sur Entrée pour démarrer",
ready:"Système prêt",
welcome:"Bienvenue.",
subtitle:"Hardvex 1.0 — votre bureau technologique.",
applications:"Applications",
store:"Hardvex Store",
storeDesc:"Jeux et logiciels.",
itchDesc:"De vrais jeux indépendants.",
browser:"Navigateur",
browserDesc:"Ouvrir le web.",
files:"Fichiers",
filesDesc:"Ouvrir les fichiers locaux.",
settings:"Paramètres",
settingsDesc:"Personnaliser Hardvex.",
profile:"Profil",
profileDesc:"Votre profil local.",
search:"Recherche",
searchDesc:"Rechercher sur le web.",
power:"Alimentation",
powerDesc:"Verrouiller ou redémarrer Hardvex.",
installed:"Jeux installés",
back:"← Retour",
unlock:"Déverrouiller",
turnedOff:"Hardvex 1.0 est éteint.",
start:"Démarrer Hardvex"
}
};

let currentLanguage=localStorage.getItem("hardvex_language")||"en";

function t(key){
return translations[currentLanguage]?.[key]||translations.en[key]||key;
}

function applyLanguage(){
document.documentElement.lang=currentLanguage;

document.querySelectorAll("[data-i18n]").forEach(el=>{
const key=el.dataset.i18n;
el.textContent=t(key);
});
}

function setLanguage(lang){
currentLanguage=lang;
localStorage.setItem("hardvex_language",lang);
applyLanguage();
notify(
lang==="hr"?"Jezik promijenjen."
:lang==="de"?"Sprache geändert."
:lang==="fr"?"Langue modifiée."
:"Language changed."
);
openSettings();
}

/* AUDIO */

let audioContext=null;

function clickSound(){
try{
if(!audioContext){
audioContext=new(window.AudioContext||window.webkitAudioContext)();
}
if(audioContext.state==="suspended")audioContext.resume();

const osc=audioContext.createOscillator();
const gain=audioContext.createGain();

osc.type="sine";
osc.frequency.value=520;

gain.gain.setValueAtTime(.0001,audioContext.currentTime);
gain.gain.exponentialRampToValueAtTime(.035,audioContext.currentTime+.01);
gain.gain.exponentialRampToValueAtTime(.0001,audioContext.currentTime+.06);

osc.connect(gain);
gain.connect(audioContext.destination);

osc.start();
osc.stop(audioContext.currentTime+.065);
}catch(e){}
}

document.addEventListener("click",e=>{
if(e.target.closest("button"))clickSound();
});

/* CLOCK */

function updateClock(){
const now=new Date();

const time=now.toLocaleTimeString([],{
hour:"2-digit",
minute:"2-digit"
});

const date=now.toLocaleDateString([],{
weekday:"long",
year:"numeric",
month:"long",
day:"numeric"
});

document.getElementById("bootClock").textContent=time;
document.getElementById("topClock").textContent=time;
document.getElementById("desktopClock").textContent=time;
document.getElementById("lockClock").textContent=time;
document.getElementById("bootDate").textContent=date;
}

updateClock();
setInterval(updateClock,1000);

/* BOOT */

let started=false;

function startOS(){
if(started)return;
started=true;

const boot=document.getElementById("boot");
boot.style.transform="translateY(-100%)";
boot.style.opacity="0";

setTimeout(()=>{
boot.style.display="none";
},1000);
}

window.addEventListener("wheel",e=>{
if(e.deltaY>0)startOS();
});

window.addEventListener("keydown",e=>{
if(e.key==="Enter"||e.key==="ArrowDown"||e.key===" "){
startOS();
}
});

/* WINDOWS */

function openWindow(title,content){
document.getElementById("windowTitle").textContent=title;
document.getElementById("windowContent").innerHTML=content;
document.getElementById("window").classList.add("active");
}

function closeWindow(){
document.getElementById("window").classList.remove("active");
}

/* NOTIFICATION */

let notificationTimer;

function notify(text){
const n=document.getElementById("notification");
n.textContent=text;
n.classList.add("show");

clearTimeout(notificationTimer);

notificationTimer=setTimeout(()=>{
n.classList.remove("show");
},2200);
}

/* GAMES */

const storeGames=[
{id:"neon",name:"Neon Rush",icon:"⚡",description:"Reaction game.",type:"neon"},
{id:"memory",name:"Memory Grid",icon:"▦",description:"Match the pairs.",type:"memory"},
{id:"snake",name:"Hardvex Snake",icon:"🐍",description:"Classic Snake.",type:"snake"},
{id:"asteroid",name:"Asteroid Run",icon:"🚀",description:"Avoid asteroids.",type:"asteroid"}
];

function getGames(){
try{
return JSON.parse(localStorage.getItem("hardvex_games")||"[]");
}catch(e){return []}
}

function saveGames(games){
localStorage.setItem("hardvex_games",JSON.stringify(games));
}

function renderGames(){

const el=document.getElementById("installedGames");
const games=getGames();

if(!games.length){
el.innerHTML=`
<div class="game" style="grid-column:1/-1">
<div class="gameIcon">+</div>
<h3>No games installed</h3>
<p>Install a game from Hardvex Store or add an itch.io link.</p>
</div>`;
return;
}

el.innerHTML=games.map(g=>`
<div class="game">
<div class="gameIcon">${g.icon||"🎮"}</div>
<h3>${escapeHTML(g.name)}</h3>
<p>${escapeHTML(g.source||"Hardvex")}</p>
<div class="gameActions">
<button onclick="launchGame('${escapeHTML(g.id)}')">▶ Play</button>
<button class="deleteButton" onclick="deleteGame('${escapeHTML(g.id)}')">🗑 Delete</button>
</div>
</div>
`).join("");
}

function deleteGame(id){
const games=getGames();
const game=games.find(g=>g.id===id);
if(!game)return;

saveGames(games.filter(g=>g.id!==id));
renderGames();
notify(game.name+" removed from Games.");
}

/* STORE */

function openStore(){

const games=getGames();

openWindow(
"Hardvex Store",
`
<div class="card">
<h1>Hardvex Store</h1>
<p class="muted">Free games that actually run inside Hardvex.</p>
</div>

<div class="gameGrid">

${storeGames.map(g=>{
const installed=games.some(x=>x.id===g.id);

return`
<div class="game">
<div class="gameIcon">${g.icon}</div>
<h3>${g.name}</h3>
<p>${g.description}</p>
<button style="margin-top:17px" ${installed?"disabled":""}
onclick="installGame('${g.id}')">
${installed?"Installed":"Install"}
</button>
</div>`;
}).join("")}

</div>
`
);
}

function installGame(id){

const game=storeGames.find(x=>x.id===id);
if(!game)return;

const games=getGames();

if(games.some(x=>x.id===id))return;

games.push({
id:game.id,
name:game.name,
icon:game.icon,
source:"Hardvex Store",
type:game.type
});

saveGames(games);
renderGames();
notify(game.name+" installed.");
openStore();
}

/* ITCH */

function openItch(){

openWindow(
"itch.io",
`
<div class="card">
<h1>itch.io</h1>
<p class="muted">Open the real itch.io website.</p>
<button style="margin-top:20px"
onclick="window.open('https://itch.io/','_blank')">
Open itch.io
</button>
</div>

<div class="card">
<h3>Add an itch.io game to Games</h3>

<input id="itchName" placeholder="Game name"
style="width:100%;margin-top:15px">

<input id="itchURL" placeholder="Game URL"
style="width:100%;margin-top:9px">

<button style="margin-top:12px" onclick="addItchGame()">
Add
</button>
</div>
`
);
}

function addItchGame(){

const name=document.getElementById("itchName").value.trim();
const url=document.getElementById("itchURL").value.trim();

if(!name){
notify("Enter a game name.");
return;
}

if(url){
try{new URL(url)}
catch(e){
notify("Enter a valid URL.");
return;
}
}

const games=getGames();

games.push({
id:"itch-"+Date.now(),
name:name,
icon:"🎮",
source:"itch.io",
type:"itch",
url:url
});

saveGames(games);
renderGames();
notify(name+" added to Games.");
}

/* LAUNCH */

function launchGame(id){

const game=getGames().find(x=>x.id===id);
if(!game)return;

if(["neon","memory","snake","asteroid"].includes(game.type)){
openGame(game.type);
return;
}

if(game.url){
window.open(game.url,"_blank");
return;
}

notify("No launch target.");
}

/* BROWSER */

function openBrowser(){

openWindow(
"Browser",
`
<div class="card">
<h1>Browser</h1>
<p class="muted">Open the web.</p>

<button style="margin-top:20px"
onclick="window.open('https://www.google.com/','_blank')">
Open Google
</button>
</div>
`
);
}

/* FILES */

function openFiles(){

openWindow(
"Files",
`
<div class="card">
<h1>Files</h1>
<p class="muted">Select a real file from your computer.</p>

<input id="realFile" class="fileInput" type="file">

<div id="fileResult"></div>
</div>
`
);

setTimeout(()=>{
document.getElementById("realFile")
.addEventListener("change",handleFile);
},20);
}

function handleFile(e){

const file=e.target.files[0];
if(!file)return;

document.getElementById("fileResult").innerHTML=`
<div class="fileResult">
<h3>${escapeHTML(file.name)}</h3>
<p class="muted">
Size: ${formatBytes(file.size)}
<br>
Type: ${escapeHTML(file.type||"Unknown")}
<br>
Last modified: ${new Date(file.lastModified).toLocaleString()}
</p>
</div>
`;

notify("File loaded.");
}

/* SEARCH */

function openSearch(){

openWindow(
"Search",
`
<div class="card">
<h1>Search</h1>
<p class="muted">Search the web using Google.</p>

<input id="searchInput"
style="width:100%;margin:20px 0 10px"
placeholder="Search..."
onkeydown="if(event.key==='Enter')performSearch()">

<button onclick="performSearch()">Search</button>
</div>
`
);
}

function performSearch(){

const q=document.getElementById("searchInput").value.trim();

if(!q){
notify("Enter something to search.");
return;
}

window.open(
"https://www.google.com/search?q="+encodeURIComponent(q),
"_blank"
);
}

/* SETTINGS */

function openSettings(){

const selected=localStorage.getItem("hardvex_wallpaper")||"wall1";

openWindow(
"Settings",
`
<div class="card">
<h1>Settings</h1>
<p class="muted">Hardvex 1.0</p>
</div>

<div class="card">

<div class="setting">

<div class="settingTitle">Language</div>

<div class="settingDesc">
Choose the Hardvex interface language.
</div>

<select
style="width:100%"
onchange="setLanguage(this.value)"
>
<option value="en" ${currentLanguage==="en"?"selected":""}>English</option>
<option value="hr" ${currentLanguage==="hr"?"selected":""}>Hrvatski</option>
<option value="de" ${currentLanguage==="de"?"selected":""}>Deutsch</option>
<option value="fr" ${currentLanguage==="fr"?"selected":""}>Français</option>
</select>

</div>

<div class="setting">

<div class="settingTitle">Wallpaper</div>

<div class="settingDesc">
Choose your Hardvex desktop background.
</div>

<div class="wallpapers">

<div class="wallpaper w1 ${selected==="wall1"?"selected":""}"
onclick="setWallpaper('wall1')"></div>

<div class="wallpaper w2 ${selected==="wall2"?"selected":""}"
onclick="setWallpaper('wall2')"></div>

<div class="wallpaper w3 ${selected==="wall3"?"selected":""}"
onclick="setWallpaper('wall3')"></div>

<div class="wallpaper w4 ${selected==="wall4"?"selected":""}"
onclick="setWallpaper('wall4')"></div>

</div>
</div>

<div class="setting">

<div class="settingTitle">System</div>

<div class="settingDesc">
Version: Hardvex 1.0
<br>
Sound effects: Enabled
<br>
Local storage: Enabled
</div>

</div>

</div>
`
);
}

function setWallpaper(wallpaper){

document.body.className=wallpaper;

localStorage.setItem("hardvex_wallpaper",wallpaper);

notify("Wallpaper changed.");

openSettings();
}

/* PROFILE */

function getUsername(){
return localStorage.getItem("hardvex_user")||"User";
}

function openProfile(){

const hasPin=!!localStorage.getItem("hardvex_pin");

openWindow(
"Profile",
`
<div class="card">
<h1>${escapeHTML(getUsername())}</h1>
<p class="muted">Your local Hardvex profile.</p>
</div>

<div class="card">

<h3>Username</h3>

<input id="usernameInput"
value="${escapeHTML(getUsername()==="User"?"":getUsername())}"
placeholder="Username"
style="width:100%;margin-top:10px">

<button style="margin-top:12px" onclick="saveProfile()">
Save
</button>

</div>

<div class="card">

<h3>Set PIN</h3>

<p class="muted">
If no PIN exists, leave Current PIN empty.
</p>

<input id="currentPin" type="password"
inputmode="numeric" maxlength="6"
placeholder="Current PIN"
style="width:100%;margin-bottom:9px">

<input id="newPin" type="password"
inputmode="numeric" maxlength="6"
placeholder="New PIN"
style="width:100%">

<button style="margin-top:12px" onclick="savePin()">
Save PIN
</button>

${hasPin?`
<button style="margin-top:12px;margin-left:7px"
onclick="removePin()">
Remove PIN
</button>`:""}

</div>
`
);
}

function saveProfile(){

const value=document.getElementById("usernameInput").value.trim();

if(!value){
notify("Enter a username.");
return;
}

localStorage.setItem("hardvex_user",value);
notify("Saved.");
openProfile();
}

function savePin(){

const current=document.getElementById("currentPin").value;
const newPin=document.getElementById("newPin").value;
const saved=localStorage.getItem("hardvex_pin")||"";

if(saved&&current!==saved){
notify("Incorrect current PIN.");
return;
}

if(!/^\d+$/.test(newPin)||newPin.length<1){
notify("PIN must contain numbers.");
return;
}

localStorage.setItem("hardvex_pin",newPin);
notify("PIN saved.");
openProfile();
}

function removePin(){
localStorage.removeItem("hardvex_pin");
notify("PIN removed.");
openProfile();
}

/* POWER */

function openPower(){

openWindow(
"Power",
`
<div class="card">
<h1>Power</h1>
<p class="muted">Hardvex 1.0</p>

<div style="display:flex;gap:10px;flex-wrap:wrap;margin-top:22px">

<button onclick="lockScreen()">🔒 Lock</button>

<button onclick="restartOS()">↻ Restart Hardvex</button>

<button onclick="shutdownOS()">⏻ Shut Down</button>

</div>
</div>
`
);
}

function restartOS(){

notify("Restarting Hardvex...");

setTimeout(()=>{
location.reload();
},700);
}

function shutdownOS(){

closeWindow();

document.getElementById("powerScreen")
.classList.add("active");
}

function powerOn(){

document.getElementById("powerScreen")
.classList.remove("active");
}

/* LOCK */

function lockScreen(){

closeWindow();

const saved=localStorage.getItem("hardvex_pin");

if(!saved){
notify("No PIN is set. Set one in Profile first.");
return;
}

document.getElementById("lock").classList.add("active");

document.getElementById("lockUser").textContent=getUsername();

document.getElementById("pinInput").value="";
document.getElementById("pinError").textContent="";

setTimeout(()=>{
document.getElementById("pinInput").focus();
},100);
}

function unlock(){

const saved=localStorage.getItem("hardvex_pin");

if(!saved){
document.getElementById("lock").classList.remove("active");
return;
}

const input=document.getElementById("pinInput").value;

if(input===saved){

document.getElementById("lock").classList.remove("active");

}else{

document.getElementById("pinError").textContent="Incorrect PIN.";

}
}

/* MINI GAMES */

let reactionTimer=null;
let snakeTimer=null;
let asteroidTimer=null;

function openGame(type){

if(type==="neon")neonGame();
if(type==="memory")memoryGame();
if(type==="snake")snakeGame();
if(type==="asteroid")asteroidGame();

}

/* NEON */

function neonGame(){

openWindow(
"Neon Rush",
`
<div class="card" style="text-align:center">

<h1>⚡ Neon Rush</h1>

<p class="muted">Click when GO appears.</p>

<button id="reaction"
style="width:100%;height:250px;margin-top:22px;font-size:30px"
onclick="reactionClick()">
WAIT...
</button>

<p id="reactionResult" style="margin-top:15px">
Ready.
</p>

</div>
`
);

setTimeout(reactionStart,800);
}

function reactionStart(){

clearTimeout(reactionTimer);

const b=document.getElementById("reaction");

if(!b)return;

b.dataset.go="false";
b.textContent="WAIT...";

reactionTimer=setTimeout(()=>{

const button=document.getElementById("reaction");

if(!button)return;

button.textContent="GO!";
button.dataset.go="true";

},700+Math.random()*2200);
}

function reactionClick(){

const b=document.getElementById("reaction");

if(!b)return;

if(b.dataset.go!=="true"){

document.getElementById("reactionResult")
.textContent="Too early!";

reactionStart();

return;
}

document.getElementById("reactionResult")
.textContent="Nice reaction!";

reactionStart();
}

/* MEMORY */

let memoryOpened=[];
let memoryPairs=0;

function memoryGame(){

memoryOpened=[];
memoryPairs=0;

let symbols=[
"◆","◆","●","●",
"▲","▲","■","■",
"★","★","✦","✦"
];

symbols.sort(()=>Math.random()-.5);

openWindow(
"Memory Grid",
`
<div class="card" style="text-align:center">

<h1>▦ Memory Grid</h1>

<p class="muted">Match all pairs.</p>

<div id="memoryGrid"
style="
display:grid;
grid-template-columns:repeat(4,1fr);
gap:10px;
max-width:520px;
margin:25px auto
">

${symbols.map(s=>`
<button
data-symbol="${s}"
onclick="memoryClick(this)"
style="height:80px;font-size:25px">
?
</button>
`).join("")}

</div>

<p id="memoryScore">0 / 6</p>

</div>
`
);
}

function memoryClick(card){

if(card.dataset.done||
memoryOpened.includes(card)||
memoryOpened.length>=2)return;

card.textContent=card.dataset.symbol;
memoryOpened.push(card);

if(memoryOpened.length===2){

const a=memoryOpened[0];
const b=memoryOpened[1];

if(a.dataset.symbol===b.dataset.symbol){

a.dataset.done="true";
b.dataset.done="true";

memoryPairs++;

document.getElementById("memoryScore")
.textContent=memoryPairs+" / 6";

memoryOpened=[];

}else{

setTimeout(()=>{
a.textContent="?";
b.textContent="?";
memoryOpened=[];
},600);

}
}
}

/* SNAKE */

function snakeGame(){

openWindow(
"Hardvex Snake",
`
<div class="card" style="text-align:center">

<h1>🐍 Hardvex Snake</h1>

<p class="muted">Use the arrow keys.</p>

<canvas id="snakeCanvas"
width="500"
height="400"
style="
max-width:100%;
border:1px solid #273340;
border-radius:12px;
background:#030507;
margin-top:20px">
</canvas>

<p id="snakeScore">Score: 0</p>

</div>
`
);

startSnake();
}

function startSnake(){

clearInterval(snakeTimer);

const canvas=document.getElementById("snakeCanvas");
const ctx=canvas.getContext("2d");

const size=20;

let snake=[
{x:8,y:10},
{x:7,y:10},
{x:6,y:10}
];

let food={x:15,y:10};

let dx=1;
let dy=0;
let score=0;

function key(e){

if(e.key==="ArrowUp"&&dy!==1){
dx=0;dy=-1;
}

if(e.key==="ArrowDown"&&dy!==-1){
dx=0;dy=1;
}

if(e.key==="ArrowLeft"&&dx!==1){
dx=-1;dy=0;
}

if(e.key==="ArrowRight"&&dx!==-1){
dx=1;dy=0;
}
}

window.addEventListener("keydown",key);

snakeTimer=setInterval(()=>{

const head={
x:snake[0].x+dx,
y:snake[0].y+dy
};

if(
head.x<0||
head.y<0||
head.x>=25||
head.y>=20||
snake.some(p=>p.x===head.x&&p.y===head.y)
){

clearInterval(snakeTimer);

window.removeEventListener("keydown",key);

notify("Snake score: "+score);

return;
}

snake.unshift(head);

if(head.x===food.x&&head.y===food.y){

score++;

document.getElementById("snakeScore")
.textContent="Score: "+score;

food={
x:Math.floor(Math.random()*25),
y:Math.floor(Math.random()*20)
};

}else{
snake.pop();
}

ctx.clearRect(0,0,500,400);

ctx.fillStyle="#dce4ef";

snake.forEach(p=>{
ctx.fillRect(
p.x*size,
p.y*size,
size-2,
size-2
);
});

ctx.fillStyle="#737f90";

ctx.fillRect(
food.x*size,
food.y*size,
size-2,
size-2
);

},110);
}

/* ASTEROIDS */

function asteroidGame(){

openWindow(
"Asteroid Run",
`
<div class="card" style="text-align:center">

<h1>🚀 Asteroid Run</h1>

<p class="muted">Use A/D or arrow keys.</p>

<canvas id="asteroidCanvas"
width="500"
height="500"
style="
max-width:100%;
border:1px solid #273340;
border-radius:12px;
background:#030507;
margin-top:20px">
</canvas>

<p id="asteroidScore">Score: 0</p>

</div>
`
);

startAsteroids();
}

function startAsteroids(){

clearInterval(asteroidTimer);

const canvas=document.getElementById("asteroidCanvas");
const ctx=canvas.getContext("2d");

let player=250;
let rocks=[];
let score=0;

let left=false;
let right=false;

function down(e){

if(e.key==="ArrowLeft"||e.key.toLowerCase()==="a")left=true;

if(e.key==="ArrowRight"||e.key.toLowerCase()==="d")right=true;
}

function up(e){

if(e.key==="ArrowLeft"||e.key.toLowerCase()==="a")left=false;

if(e.key==="ArrowRight"||e.key.toLowerCase()==="d")right=false;
}

window.addEventListener("keydown",down);
window.addEventListener("keyup",up);

asteroidTimer=setInterval(()=>{

if(left)player-=7;
if(right)player+=7;

player=Math.max(20,Math.min(480,player));

if(Math.random()<.04){

rocks.push({
x:Math.random()*470+15,
y:-30,
r:15+Math.random()*20,
speed:3+Math.random()*3
});

}

rocks.forEach(r=>r.y+=r.speed);

rocks=rocks.filter(r=>r.y<540);

for(const r of rocks){

if(
Math.abs(r.x-player)<r.r+18&&
Math.abs(r.y-450)<r.r+18
){

clearInterval(asteroidTimer);

window.removeEventListener("keydown",down);
window.removeEventListener("keyup",up);

notify("Asteroid score: "+score);

return;
}
}

score++;

document.getElementById("asteroidScore")
.textContent="Score: "+score;

ctx.clearRect(0,0,500,500);

ctx.fillStyle="#dce4ef";

ctx.beginPath();
ctx.moveTo(player,420);
ctx.lineTo(player-20,460);
ctx.lineTo(player+20,460);
ctx.closePath();
ctx.fill();

ctx.fillStyle="#737f90";

rocks.forEach(r=>{

ctx.beginPath();
ctx.arc(r.x,r.y,r.r,0,Math.PI*2);
ctx.fill();

});

},30);
}

/* HELPERS */

function escapeHTML(value){

return String(value)
.replaceAll("&","&amp;")
.replaceAll("<","&lt;")
.replaceAll(">","&gt;")
.replaceAll('"',"&quot;")
.replaceAll("'","&#039;");
}

function formatBytes(bytes){

if(bytes===0)return"0 B";

const units=["B","KB","MB","GB"];

const i=Math.floor(
Math.log(bytes)/Math.log(1024)
);

return(
bytes/Math.pow(1024,i)
).toFixed(2)+" "+units[i];
}

/* LOAD */

const savedWallpaper=
localStorage.getItem("hardvex_wallpaper");

if(savedWallpaper){
document.body.className=savedWallpaper;
}

applyLanguage();
renderGames();

</script>
</body>
</html>
```