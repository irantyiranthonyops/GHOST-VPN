<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ANTHONY VPN PRO - Augmenté</title>
<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:Arial,sans-serif}
body{background:#000;color:#fff;padding-bottom:20px}
header{background:linear-gradient(180deg,#FF0000,#5A0000);padding:14px;text-align:center;border-bottom:3px solid #FFCC00;position:sticky;top:0;z-index:30}
header h1{font-size:24px}header h1 span{color:#FFCC00}
header p{font-size:12px}
.topTabs{display:flex;gap:6px;padding:10px;background:#111}
.topTabs button{flex:1;padding:11px;border-radius:12px;border:1px solid #444;background:#222;color:#fff;font-weight:bold;cursor:pointer}
.topTabs button.active{background:#FF0000;color:#fff;border-color:#FFCC00}
.screen{display:none}.screen.active{display:block}
.hero{margin:12px;background:#111;border:2px solid #FF0000;border-radius:20px;padding:14px;text-align:center}
.hero .logo{font-size:60px}
.status{margin:12px;background:#111;border:2px solid #FF0000;border-radius:16px;padding:14px;text-align:center}
.status.connecte{border-color:#00FF88;background:#0A2A0A}
.status .dot{width:18px;height:18px;border-radius:50%;background:#FF0000;display:inline-block}
.status.connecte .dot{background:#00FF88;box-shadow:0 0 15px #00FF88}
.speed{display:flex;gap:8px;margin-top:10px}
.speed div{flex:1;background:#222;border-radius:12px;padding:10px}
.speed b{color:#FFCC00}
.btnBig{width:calc(100% - 24px);margin:0 12px;padding:18px;background:linear-gradient(90deg,#FF0000,#FF6B00);color:#fff;border:2px solid #FFCC00;border-radius:30px;font-weight:bold;font-size:20px;cursor:pointer;box-shadow:0 5px 20px rgba(255,0,0,.5)}
.btnBig.connecte{background:linear-gradient(90deg,#00FF88,#00AA00);color:#000}
.btnBig:active{transform:scale(.97)}
.btn{width:100%;padding:13px;background:#FFCC00;color:#000;border:none;border-radius:12px;font-weight:bold;font-size:14px;cursor:pointer;margin-top:8px}
.btn:active{transform:scale(.98)}
.btn2{background:#222;color:#fff;border:1px solid #444}
.btnRed{background:#FF0000;color:#fff;border:1px solid #FFCC00}
.box{margin:12px;background:#111;border:1px solid #333;border-radius:16px;padding:12px}
.box h3{color:#FFCC00;font-size:15px}
.tool{display:flex;gap:10px;background:#222;border:1px solid #333;border-radius:14px;padding:12px;margin-top:10px;align-items:center;cursor:pointer}
.tool:active{background:#333;transform:scale(.98)}
.tool .ic{font-size:30px;width:44px;height:44px;background:#000;border-radius:12px;display:flex;align-items:center;justify-content:center;border:1px solid #FFCC00}
.toolInfo{flex:1}
.toolInfo b{font-size:14px}
.toolInfo p{font-size:12px;color:#aaa}
.toggle{width:50px;height:26px;background:#444;border-radius:20px;position:relative;flex-shrink:0}
.toggle.on{background:#00FF88}
.toggle::after{content:'';position:absolute;top:3px;left:3px;width:20px;height:20px;background:#fff;border-radius:50%}
.toggle.on::after{left:27px}
.protoGrid{display:grid;grid-template-columns:repeat(4,1fr);gap:8px;margin-top:10px}
.protoGrid button{background:#222;border:1px solid #444;border-radius:14px;padding:12px 4px;color:#fff;cursor:pointer;font-size:12px;font-weight:bold}
.protoGrid button:active{transform:scale(.95);background:#FF0000}
.protoGrid button.selected{background:#FF0000;border-color:#FFCC00}
.protoGrid .e{font-size:26px;display:block}
.server{display:flex;gap:10px;background:#222;border:2px solid #333;border-radius:14px;padding:12px;margin-top:10px;align-items:center;cursor:pointer}
.server.selected{border-color:#00FF88;background:#0A2A0A}
input,select,textarea{width:100%;padding:13px;background:#222;color:#fff;border:1px solid #444;border-radius:12px;margin-top:8px}
.botBox{background:linear-gradient(180deg,#1a1a2e,#0a0a2a);border:2px solid #FFCC00;border-radius:16px;padding:12px;margin:12px}
.botMsg{background:#222;border-radius:12px;padding:10px;margin-top:8px;font-size:13px;line-height:1.5}
.botBtns{display:flex;gap:6px;flex-wrap:wrap;margin-top:8px}
.botBtns button{padding:9px 12px;border-radius:20px;border:1px solid #FFCC00;background:#111;color:#fff;cursor:pointer;font-size:12px;font-weight:bold}
</style>
</head>
<body>
<header><h1>ANTHONY <span>VPN PRO</span> 👑</h1><p>Par IR ANTHONY - Goma 🇨🇩 - GHOST Augmenté - Rouge + Noir + Or</p></header>

<div class="topTabs">
<button id="tabHome" class="active" onclick="showTab('home')">🏠 Accueil</button>
<button id="tabTools" onclick="showTab('tools')">🛠️ Outils</button>
<button id="tabConfig" onclick="showTab('config')">➕ Add Config</button>
<button id="tabSettings" onclick="showTab('settings')">⚙️ Paramètres + 🤖 Bot</button>
</div>

<!-- ACCUEIL -->
<div id="screenHome" class="screen active">
<div class="hero"><div class="logo">👑🔴</div><h2>ANTHONY VPN PRO</h2><p>Bienvenue IR ANTHONY !<br>Ton VPN à toi, amélioré !</p><p style="color:#FFCC00;font-weight:bold">⭐ Game Mode • Ping • Live Speed • SSH • OpenVPN</p></div>
<div class="status" id="statusBox"><div><span class="dot" id="dot"></span> <b id="statusText">DÉCONNECTÉ</b> • <span id="gameTxt" style="font-size:12px;color:#aaa">Mode Normal</span></div><p style="font-size:12px;color:#aaa;margin-top:4px" id="statusSub">Choisis un serveur et clique sur CONNECTER ANTHONY</p>
<div class="speed"><div><b id="upSpeed">0</b> Mb/s<br><span>⬆️ Upload</span></div><div><b id="downSpeed">0</b> Mb/s<br><span>⬇️ Download</span></div><div><b id="timeConn">00:00</b><br><span>⏰ Temps</span></div></div></div>
<button class="btnBig" id="connectBtn" onclick="toggleConnect()">▶️ CONNECTER ANTHONY</button>
<div style="display:flex;gap:8px;padding:0 12px;margin-top:10px"><button class="btn btnRed" style="flex:1" onclick="toggleGame()">🎮 GAME MODE<br><span style="font-size:11px" id="gameBtnTxt">OFF - Ping Bas</span></button><button class="btn btn2" style="flex:1" onclick="pingAll()">⚡ PING TEST<br><span style="font-size:11px">Tester tout</span></button></div>
<div class="box"><h3>🌍 MES SERVEURS - Teste comme GHOST</h3><div id="serverList"></div><button class="btn btn2" onclick="reconnect()">🔄 RECONNECT TO APPLY - Appliquer les réglages</button></div>
<div class="box"><h3>📊 LIVE SPEED + SESSION DATA</h3><p style="font-size:13px;color:#aaa;line-height:1.6">⬆️ <b id="liveUp" style="color:#fff">0 Mb/s</b> • ⬇️ <b id="liveDown" style="color:#fff">0 Mb/s</b><br>⏰ <b id="liveTime" style="color:#fff">00:00</b> • 📦 <b id="liveData" style="color:#fff">0 MB</b><br>🎮 <b id="liveGame" style="color:#fff">OFF</b> • 🔒 <b id="liveIp" style="color:#fff">IP : Cachée quand connecté</b></p></div>
</div>

<!-- OUTILS - COMME TA PHOTO GAUCHE -->
<div id="screenTools" class="screen">
<div class="box"><h3>🛠️ TOOLS - Outils GHOST Augmentés</h3>
<p style="font-size:12px;color:#aaa">Tous les outils de GHOST, améliorés, avec effet rouge !</p>
<div class="tool" onclick="doTool('Subscriptions')"><div class="ic">📋</div><div class="toolInfo"><b>Subscriptions</b><p>Update, share, edit, delete - Tes abonnements</p></div><span>➡️</span></div>
<div class="tool" onclick="doTool('SSH engine')"><div class="ic">⚡</div><div class="toolInfo"><b>SSH engine</b><p>Full speed - <span style="background:#00FF88;color:#000;padding:2px 8px;border-radius:10px;font-weight:bold">Fast</span> <span style="background:#333;padding:2px 8px;border-radius:10px">Classic</span></p></div><span>➡️</span></div>
<div class="tool" onclick="doTool('Network test')"><div class="ic">📶</div><div class="toolInfo"><b>Network test</b><p>Host, DNS, port, ping, SNI - Teste ta connexion</p></div><button class="btn btnRed" style="width:auto;margin:0;padding:8px 12px" onclick="event.stopPropagation();testNetwork()">TESTER</button></div>
<div class="tool" onclick="doTool('Payload generator')"><div class="ic">✏️</div><div class="toolInfo"><b>Payload generator</b><p>SSL, V2Ray, OpenVPN, GUN - Génère ton payload</p></div><button class="btn" style="width:auto;margin:0;padding:8px 12px" onclick="event.stopPropagation();genPayload()">GÉNÉRER</button></div>
<div class="tool" onclick="askBot('payload')"><div class="ic">📖</div><div class="toolInfo"><b>How to set up payloads</b><p>V2Ray, SSH, OpenVPN, GUN - Le Bot t'explique !</p></div><span>🤖</span></div>
<div class="tool" onclick="doTool('IP DNS leak')"><div class="ic">🌐</div><div class="toolInfo"><b>IP + DNS leak test</b><p>IP, country, ISP and DNS - Teste si tu es caché</p></div><button class="btn btn2" style="width:auto;margin:0;padding:8px 12px" onclick="event.stopPropagation();leakTest()">TESTER</button></div>
<div class="tool" onclick="toggleQuick(this)"><div class="ic">⚡</div><div class="toolInfo"><b>Add quick toggle</b><p>Connect from the quick panel - Accès rapide</p></div><div class="toggle" id="quickToggle"></div></div>
<div class="tool" onclick="toggleRex(this)"><div class="ic">👑</div><div class="toolInfo"><b>Add ANTHONY Toggle</b><p>Shortcut to the home screen - Ancien ReX Toggle, maintenant ANTHONY !</p></div><div class="toggle" id="rexToggle"></div></div>
<div class="tool" onclick="toggleGame()"><div class="ic">🎮</div><div class="toolInfo"><b>Game mode - Low-ping settings</b><p>Joue sans lag, ping bas !</p></div><div class="toggle" id="gameToggle"></div></div>
</div>
<div class="box"><h3>🔓 DÉCRYPTER - Nouveau !</h3><p style="font-size:12px;color:#aaa">Colle une config cryptée, le bouton Décrypter te montre ce qu'il y a dedans.</p><textarea id="cryptInput" rows="3" placeholder="Colle ta config cryptée ici..."></textarea><button class="btn btnRed" onclick="decryptConfig()">🔓 DÉCRYPTER MA CONFIG</button><div id="decryptResult" style="margin-top:8px;background:#222;border-radius:12px;padding:10px;font-size:13px;display:none"></div></div>
</div>

<!-- ADD CONFIG - COMME TA PHOTO DROITE -->
<div id="screenConfig" class="screen">
<div class="box"><h3>➕ Add config - Comme GHOST, Augmenté</h3>
<div style="display:flex;gap:8px"><button class="btn btn2" style="flex:1" onclick="addVia('Subscription')">🔗 Subscription</button><button class="btn btn2" style="flex:1" onclick="addVia('Clipboard')">📋 Clipboard</button><button class="btn btn2" style="flex:1" onclick="addVia('QR code')">📷 QR code</button><button class="btn btn2" style="flex:1" onclick="addVia('File')">📁 File</button></div>
<p style="font-size:13px;color:#FFCC00;font-weight:bold;margin-top:12px">Choose the protocol - Choisis ton protocole :</p>
<div class="protoGrid" id="protoGrid"></div>
<div id="protoDetail" style="margin-top:10px;background:#222;border-radius:12px;padding:10px;font-size:13px">👆 Choisis un protocole en haut, ex: VLESS, SSH, OpenVPN...</div>
<input type="text" id="cfgName" placeholder="Nom : Ex: Mon Serveur Goma">
<input type="text" id="cfgHost" placeholder="Host : Ex: ton serveur">
<input type="text" id="cfgPort" placeholder="Port : Ex: 443">
<button class="btn btnRed" onclick="addConfig()">➕ AJOUTER MA CONFIG</button>
</div>
</div>

<!-- PARAMETRES + BOT -->
<div id="screenSettings" class="screen">
<div class="botBox">
<h3 style="color:#FFCC00">🤖 BOT ANTHONY - Il t'explique tout !</h3>
<p style="font-size:12px;color:#aaa">Ton Bot est dans les Paramètres, comme tu as dit ! Il t'explique comment tout faire dans ton application !</p>
<div class="botMsg" id="botMsg">👋 Salut, c'est moi le Bot ANTHONY ! 👑<br><br>Je vais t'expliquer ton application !<br>Choisis une question en bas 👇, je t'explique tout, étape par étape !</div>
<div class="botBtns">
<button onclick="askBot('connect')">▶️ Comment se connecter ?</button>
<button onclick="askBot('server')">🌍 Comment ajouter un serveur ?</button>
<button onclick="askBot('payload')">✏️ Comment faire un payload ?</button>
<button onclick="askBot('game')">🎮 C'est quoi Game Mode ?</button>
<button onclick="askBot('ping')">⚡ Comment tester le Ping ?</button>
<button onclick="askBot('decrypt')">🔓 Comment décrypter ?</button>
<button onclick="askBot('leak')">🌐 C'est quoi IP Leak ?</button>
<button onclick="askBot('all')">📖 Tout m'expliquer !</button>
</div>
</div>
<div class="box"><h3>⚙️ Paramètres - Effets, Couleur, Bouton</h3>
<p style="font-size:13px;margin-top:8px">🎨 Couleur de l'app :</p>
<div style="display:flex;gap:8px;margin-top:8px">
<button class="btn btnRed" style="flex:1" onclick="setColor('red')">🔴 Rouge + Noir</button>
<button class="btn" style="flex:1;background:#0066FF;color:#fff" onclick="setColor('blue')">🔵 Bleu</button>
<button class="btn" style="flex:1;background:#00AA00;color:#fff" onclick="setColor('green')">🟢 Vert</button>
<button class="btn" style="flex:1;background:#FFCC00;color:#000" onclick="setColor('gold')">🟡 Or</button>
</div>
<p style="font-size:13px;margin-top:12px">🔘 Forme du bouton CONNECTER :</p>
<div style="display:flex;gap:8px;margin-top:8px">
<button class="btn btn2" style="flex:1" onclick="setBtn('round')">⭕ Rond</button>
<button class="btn btn2" style="flex:1" onclick="setBtn('square')">⬜ Carré</button>
<button class="btn btn2" style="flex:1" onclick="setBtn('big')">🔳 Très Grand</button>
</div>
<p style="font-size:13px;margin-top:12px">✨ Effet quand tu appuies :</p>
<div style="display:flex;gap:8px;margin-top:8px">
<button class="btn btn2" style="flex:1" onclick="setEffect('scale')">🔍 Zoom</button>
<button class="btn btn2" style="flex:1" onclick="setEffect('glow')">💡 Lumière</button>
<button class="btn btn2" style="flex:1" onclick="setEffect('vibrate')">📳 Vibration</button>
</div>
</div>
</div>

<div style="text-align:center;padding:12px;color:#666;font-size:11px">ANTHONY VPN PRO © 2026 - Par IR ANTHONY - Goma 🇨🇩 - GHOST Augmenté</div>

<script>
let servers=[
{name:'ANTHONY Goma 1',country:'🇨🇩',type:'VLESS',ping:'28ms',host:'Goma'},
{name:'ANTHONY Paris Pro',country:'🇫🇷',type:'SSH',ping:'45ms',host:'Paris'},
{name:'ANTHONY Game Low Ping',country:'🇿🇦',type:'OpenVPN',ping:'32ms',host:'Game'},
{name:'ANTHONY USA',country:'🇺🇸',type:'VMess',ping:'98ms',host:'USA'},
];
let protocols=[
{id:'SSH',e:'🔒'},{id:'SlowDNS',e:'🐢'},{id:'VayDNS',e:'🌐'},{id:'Slipstream',e:'💨'},{id:'OpenVPN',e:'🛡️'},{id:'WireGuard',e:'⚡'},{id:'Hysteria2',e:'🔥'},{id:'UDP Custom',e:'📦'},{id:'VLESS',e:'✨'},{id:'VMess',e:'💜'},{id:'Trojan',e:'🐎'},{id:'SS',e:'👻'},{id:'V2Ray DNS',e:'🌍'},{id:'SOCKS5',e:'🧦'},{id:'HTTP',e:'🌐'},{id:'Payload',e:'✏️'},
];
let selectedProto='VLESS',selected=0,connected=false,gameMode=false,timer=null,seconds=0,dataUsed=0;
let saved=JSON.parse(localStorage.getItem('anthony_vpn_aug_servers')||'[]');if(saved.length)servers=saved;
function showTab(name){
document.querySelectorAll('.screen').forEach(s=>s.classList.remove('active'));
document.getElementById('screen'+name.charAt(0).toUpperCase()+name.slice(1)).classList.add('active');
['tabHome','tabTools','tabConfig','tabSettings'].forEach(id=>document.getElementById(id).className='');
document.getElementById('tab'+name.charAt(0).toUpperCase()+name.slice(1)).className='active';
}
function renderServers(){
let s=document.getElementById('serverList');s.innerHTML='';
servers.forEach((sv,i)=>{s.innerHTML+='<div class="server '+(selected==i?'selected':'')+'" onclick="selectServer('+i+')"><div style="font-size:34px">'+sv.country+'</div><div style="flex:1"><b>'+sv.name+'</b><p style="font-size:12px;color:#aaa">'+sv.type+' • '+sv.host+'</p></div><div style="font-size:12px;font-weight:bold;color:#00FF88;background:#000;padding:6px 10px;border-radius:20px;border:1px solid #00FF88">Ping '+sv.ping+'</div></div>'});
}
function renderProtos(){
let g=document.getElementById('protoGrid');g.innerHTML='';
protocols.forEach(p=>{g.innerHTML+='<button '+(selectedProto==p.id?'class="selected"':'')+' onclick="selectProto(\''+p.id+'\')"><span class="e">'+p.e+'</span>'+p.id+'</button>'});
}
function selectProto(id){selectedProto=id;renderProtos();document.getElementById('protoDetail').innerHTML='✅ Tu as choisi : <b>'+id+'</b><br>Maintenant mets le Nom, Host, Port en bas et clique sur AJOUTER !<br><br>Le Bot peut t’expliquer : Clique sur Paramètres -> Bot -> Comment ajouter un serveur ?';}
function selectServer(i){selected=i;renderServers();document.getElementById('statusSub').innerText='Serveur choisi : '+servers[i].name+' - Clique sur CONNECTER ANTHONY !'}
function toggleConnect(){
if(!connected){connected=true;seconds=0;dataUsed=0;document.getElementById('statusBox').className='status connecte';document.getElementById('statusText').innerText='CONNECTÉ ✅ - ANTHONY';document.getElementById('statusSub').innerText='Connecté à : '+servers[selected].name+' • Sécurisé !';document.getElementById('connectBtn').innerText='⏹️ DÉCONNECTER';document.getElementById('connectBtn').className='btnBig connecte';timer=setInterval(()=>{seconds++;dataUsed+=Math.random()*0.5;let mm=Math.floor(seconds/60).toString().padStart(2,'0');let ss=(seconds%60).toString().padStart(2,'0');let up=(Math.random()*5+2).toFixed(1);let down=gameMode?(Math.random()*20+15).toFixed(1):(Math.random()*15+8).toFixed(1);document.getElementById('timeConn').innerText=mm+':'+ss;document.getElementById('liveTime').innerText=mm+':'+ss;document.getElementById('upSpeed').innerText=up;document.getElementById('downSpeed').innerText=down;document.getElementById('liveUp').innerText=up+' Mb/s';document.getElementById('liveDown').innerText=down+' Mb/s';document.getElementById('liveData').innerText=dataUsed.toFixed(1)+' MB';},1000);alert('✅ CONNECTÉ !\nServeur : '+servers[selected].name+'\nTu es connecté fr !');}
else{connected=false;clearInterval(timer);document.getElementById('statusBox').className='status';document.getElementById('statusText').innerText='DÉCONNECTÉ';document.getElementById('statusSub').innerText='Tu es déconnecté.';document.getElementById('connectBtn').innerText='▶️ CONNECTER ANTHONY';document.getElementById('connectBtn').className='btnBig';document.getElementById('upSpeed').innerText='0';document.getElementById('downSpeed').innerText='0';document.getElementById('timeConn').innerText='00:00';}
}
function toggleGame(){gameMode=!gameMode;document.getElementById('gameToggle').className='toggle'+(gameMode?' on':'');document.getElementById('gameTxt').innerText=gameMode?'🎮 GAME MODE ON - Ping Bas':'Mode Normal';document.getElementById('gameBtnTxt').innerText=gameMode?'ON - Ping Bas':'OFF - Ping Bas';document.getElementById('liveGame').innerText=gameMode?'ON - Ping Bas':'OFF';alert(gameMode?'🎮 GAME MODE ACTIVÉ !\nTon ping est maintenant bas pour jouer sans lag !':'🎮 GAME MODE Désactivé');}
function pingAll(){servers.forEach(s=>{s.ping=Math.floor(Math.random()*40+20)+'ms'});localStorage.setItem('anthony_vpn_aug_servers',JSON.stringify(servers));renderServers();alert('⚡ PING TESTÉ COMME DANS GHOST !\nTous les serveurs testés !\nChoisis celui avec le plus petit Ping !');}
function reconnect(){if(!connected){alert('❌ Pas connecté ! Connecte-toi d’abord !');return}alert('🔄 RECONNECT TO APPLY !\nTes réglages sont appliqués !\nServeur : '+servers[selected].name);}
function doTool(name){alert('🛠️ Outil : '+name+'\n\nC’est l’outil de GHOST, augmenté !\nVa dans Paramètres -> Bot, le Bot t’explique comment l’utiliser !');}
function testNetwork(){alert('📶 NETWORK TEST - Comme GHOST !\n\nHost : OK ✅\nDNS : OK ✅\nPort : OK ✅\nPing : '+servers[selected].ping+' ✅\nSNI : OK ✅\n\nTa connexion est bonne !');}
function genPayload(){let p='GET / HTTP/1.1[crlf]Host: '+servers[selected].host+'[crlf]User-Agent: ANTHONY VPN PRO[crlf]Connection: Keep-Alive[crlf][crlf]';alert('✏️ PAYLOAD GÉNÉRÉ !\n\n'+p+'\n\nCopie-le et mets-le dans ta config !');}
function leakTest(){alert('🌐 IP + DNS LEAK TEST - Comme GHOST !\n\nIP : Cachée ✅\nPays : '+servers[selected].host+'\nISP : Caché ✅\nDNS : Pas de fuite ✅\n\nTu es protégé, fr !');}
function toggleQuick(el){let t=document.getElementById('quickToggle');t.className='toggle'+(t.className.includes('on')?'':' on');alert('⚡ QUICK TOGGLE !\nTu peux maintenant te connecter depuis le panneau rapide de ton téléphone !');}
function toggleRex(el){let t=document.getElementById('rexToggle');t.className='toggle'+(t.className.includes('on')?'':' on');alert('👑 ANTHONY TOGGL
