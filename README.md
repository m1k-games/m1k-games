<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>M1K GAMES</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#101010;color:white;font-family:Arial,sans-serif}
header{background:#191919;padding:25px 20px;border-bottom:1px solid #59451b}
header h1{color:#e8b943;margin:0;font-size:32px}
header p{color:#999;margin-bottom:0}
main{padding:25px 20px;max-width:700px;margin:auto}
h2{font-size:27px}
.balance,.tile,.panel{background:#1b1b1b;border:1px solid #55421d;border-radius:22px;padding:22px;margin-bottom:18px}
.balance small{color:#e8b943;font-size:19px}
.balance strong{display:block;font-size:42px;margin:15px 0}
.muted{color:#999}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.tile{cursor:pointer;min-height:125px}
.tile h3{font-size:20px;margin:5px 0 12px}
button{background:#e8b943;color:#171717;border:0;border-radius:13px;padding:15px 20px;font-weight:bold;font-size:17px;cursor:pointer}
button:active{transform:scale(.97)}
.coin{font-size:85px;display:block;margin:25px auto;cursor:pointer;background:none;color:white}
.center{text-align:center}
nav{position:sticky;bottom:0;background:#191919;border-top:1px solid #59451b;display:flex;justify-content:space-around;padding:13px 3px;gap:3px}
nav button{background:transparent;color:white;padding:10px 5px;font-size:12px}
nav button.active{color:#e8b943}
.page{display:none}
.page.active{display:block}
.back{background:#333;color:white;margin-bottom:15px}
</style>
</head>
<body>

<header>
<h1>M1K GAMES 🎮</h1>
<p>ТВОЙ МИР РАЗВЛЕЧЕНИЙ</p>
</header>

<main>
<section id="home" class="page active">
<h2>Привет, игрок! 👋</h2>
<div class="balance">
<small>ТВОИ БАЛЛЫ M1K</small>
<strong id="balance">0 M1K</strong>
<span class="muted">Игровые баллы для бесплатных игр</span>
</div>
<div class="grid">
<div class="tile" onclick="showPage('games')">
<h3>🎮 Игры</h3><span class="muted">Играй и набирай баллы</span>
</div>
<div class="tile" onclick="showPage('bonus')">
<h3>🎁 Бонус</h3><span class="muted">Ежедневная награда</span>
</div>
<div class="tile" onclick="showPage('rating')">
<h3>🏆 Рейтинг</h3><span class="muted">Твои результаты</span>
</div>
<div class="tile" onclick="showPage('profile')">
<h3>👤 Профиль</h3><span class="muted">Твоя статистика</span>
</div>
</div>
</section>

<section id="games" class="page center">
<button class="back" onclick="showPage('home')">← Назад</button>
<h2>🎮 Кликер M1K</h2>
<p class="muted">Нажимай на монету и получай игровые баллы!</p>
<div class="panel">
<p>Твой счёт:</p>
<h2 id="gameScore">0</h2>
<button class="coin" onclick="clickCoin()">🪙</button>
<button onclick="resetGame()">Начать заново</button>
</div>
</section>

<section id="bonus" class="page center">
<button class="back" onclick="showPage('home')">← Назад</button>
<h2>🎁 Ежедневный бонус</h2>
<div class="panel">
<p>Забирай 10 игровых баллов каждый день!</p>
<h2>+10 M1K</h2>
<button id="bonusButton" onclick="getBonus()">Получить бонус</button>
<p id="bonusMessage" class="muted"></p>
</div>
</section>

<section id="rating" class="page">
<button class="back" onclick="showPage('home')">← Назад</button>
<h2>🏆 Мой рейтинг</h2>
<div class="panel">
<p>Твои игровые баллы:</p>
<h2 id="ratingScore">0 M1K</h2>
<p class="muted">Пока это личный результат на этом устройстве.</p>
</div>
</section>

<section id="profile" class="page">
<button class="back" onclick="showPage('home')">← Назад</button>
<h2>👤 Мой профиль</h2>
<div class="panel">
<p>Игрок M1K</p>
<h2 id="profileScore">0 M1K</h2>
<p class="muted">Добро пожаловать в M1K GAMES!</p>
</div>
</section>
</main>

<nav>
<button class="active" onclick="showPage('home',this)">🏠 Главная</button>
<button onclick="showPage('games',this)">🎮 Игры</button>
<button onclick="showPage('bonus',this)">🎁 Бонус</button>
<button onclick="showPage('rating',this)">🏆 Рейтинг</button>
<button onclick="showPage('profile',this)">👤 Профиль</button>
</nav>

<script>
let balance = Number(localStorage.getItem('m1k_balance') || 0);
let score = Number(localStorage.getItem('m1k_score') || 0);

function save(){
 localStorage.setItem('m1k_balance',balance);
 localStorage.setItem('m1k_score',score);
 update();
}

function update(){
 document.getElementById('balance').textContent=balance+' M1K';
 document.getElementById('gameScore').textContent=score;
 document.getElementById('ratingScore').textContent=balance+' M1K';
 document.getElementById('profileScore').textContent=balance+' M1K';
}

function showPage(id,btn){
 document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
 document.getElementById(id).classList.add('active');
 document.querySelectorAll('nav button').forEach(b=>b.classList.remove('active'));
 if(btn) btn.classList.add('active');
}

function clickCoin(){
 score++;
 balance++;
 save();
}

function resetGame(){
 score=0;
 save();
}

function getBonus(){
 const today=new Date().toDateString();
 const last=localStorage.getItem('m1k_bonus');
 const message=document.getElementById('bonusMessage');
 if(last===today){
  message.textContent='Ты уже получил бонус сегодня. Возвращайся завтра!';
  return;
 }
 balance+=10;
 localStorage.setItem('m1k_bonus',today);
 save();
 message.textContent='Поздравляем! Ты получил 10 M1K!';
 document.getElementById('bonusButton').disabled=true;
}

if(localStorage.getItem('m1k_bonus')===new Date().toDateString()){
 document.getElementById('bonusButton').disabled=true;
 document.getElementById('bonusMessage').textContent='Бонус уже получен сегодня!';
}
update();
</script>
</body>
</html>
