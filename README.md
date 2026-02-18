# Ayaz-y-lan-oyun
Eğlenceli oyun create: ayaz eymen
<!DOCTYPE html>
<html>
<body style="background:black;text-align:center;color:white;">

<canvas id="game" width="300" height="300" style="background:#222;"></canvas>

<br><br>

<div>
<button onclick="move('U')" style="font-size:35px;width:100px;height:100px">⬆</button>
</div>
<div>
<button onclick="move('L')" style="font-size:35px;width:100px;height:100px">⬅</button>
<button onclick="move('R')" style="font-size:35px;width:100px;height:100px">➡</button>
</div>
<div>
<button onclick="move('D')" style="font-size:35px;width:100px;height:100px">⬇</button>
</div>

<br>
<button onclick="restart()" style="font-size:22px">🔁 Tekrar Başla</button>

<script>
let c=document.getElementById("game");
let x=c.getContext("2d");

let snake, food, dir, alive;

function start(){
snake=[{x:150,y:150}];
food=rand();
dir="R";
alive=true;
}

function rand(){
return{
x:Math.floor(Math.random()*20)*15,
y:Math.floor(Math.random()*20)*15
};
}

function move(d){
dir=d;
}

function loop(){
if(!alive) return;

x.clearRect(0,0,300,300);

x.fillStyle="red";
x.fillRect(food.x,food.y,15,15);

x.fillStyle="lime";
snake.forEach(p=>x.fillRect(p.x,p.y,15,15));

let h={...snake[0]};

if(dir=="L")h.x-=15;
if(dir=="R")h.x+=15;
if(dir=="U")h.y-=15;
if(dir=="D")h.y+=15;

if(h.x<0||h.y<0||h.x>=300||h.y>=300){
alive=false;
return;
}

if(h.x==food.x && h.y==food.y){
food=rand();
}else snake.pop();

snake.unshift(h);
}

function restart(){
start();
}

start();
setInterval(loop,150);
</script>

</body>
</html>
