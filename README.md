# betta-tycoon.html
<!DOCTYPE html>
<html>
<head>
  <title>Betta Tycoon</title>
  <style>
    body { font-family: Arial; background:#0f172a; color:white; text-align:center;}
    button { margin:10px; padding:10px 20px; border:none; border-radius:10px; cursor:pointer;}
    .box { background:#1e293b; padding:20px; border-radius:15px; margin:10px;}
  </style>
</head>
<body>

<h1>🐟 Betta Tycoon</h1>

<button onclick="createFish()">สุ่มปลา</button>
<button onclick="breedFish()">ผสมพันธุ์</button>
<button onclick="battle()">ต่อสู้</button>

<div class="box">
  <h2>ปลาของคุณ</h2>
  <div id="fishList"></div>
</div>

<div class="box">
  <h2>ผลลัพธ์</h2>
  <p id="log"></p>
</div>

<script>
let fishes = [];

function randomStat() {
  return Math.floor(Math.random()*10)+1;
}

function rarityRoll() {
  let r = Math.random();
  if(r < 0.01) return "UR";
  if(r < 0.06) return "SSR";
  if(r < 0.26) return "R";
  return "Un";
}

function createFish() {
  let fish = {
    atk: randomStat(),
    def: randomStat(),
    spd: randomStat(),
    fas: randomStat(),
    rarity: rarityRoll()
  };
  fishes.push(fish);
  render();
  log("🎉 ได้ปลาใหม่!");
}

function breedFish() {
  if(fishes.length < 2) return log("❌ ต้องมีปลา 2 ตัว");

  let f1 = fishes[Math.floor(Math.random()*fishes.length)];
  let f2 = fishes[Math.floor(Math.random()*fishes.length)];

  let child = {
    atk: Math.round((f1.atk + f2.atk)/2 + Math.random()*3),
    def: Math.round((f1.def + f2.def)/2 + Math.random()*3),
    spd: Math.round((f1.spd + f2.spd)/2 + Math.random()*3),
    fas: Math.round((f1.fas + f2.fas)/2 + Math.random()*3),
    rarity: rarityRoll()
  };

  fishes.push(child);
  render();
  log("🧬 ผสมสำเร็จ!");
}

function battle() {
  if(fishes.length < 2) return log("❌ ต้องมีปลา 2 ตัว");

  let a = fishes[Math.floor(Math.random()*fishes.length)];
  let b = fishes[Math.floor(Math.random()*fishes.length)];

  let dmgA = a.atk - b.def + Math.random()*5;
  let dmgB = b.atk - a.def + Math.random()*5;

  if(dmgA > dmgB) log("🏆 ปลา A ชนะ!");
  else log("🏆 ปลา B ชนะ!");
}

function render() {
  let html = "";
  fishes.forEach((f,i)=>{
    html += `<p>#${i+1} | ${f.rarity} | ATK:${f.atk} DEF:${f.def} SPD:${f.spd} FAS:${f.fas}</p>`;
  });
  document.getElementById("fishList").innerHTML = html;
}

function log(msg){
  document.getElementById("log").innerText = msg;
}
</script>

</body>
</html>
