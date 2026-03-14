# Qr-quest
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>QR QUEST 2.0</title>
<script src="https://cdn.jsdelivr.net/npm/qrcode/build/qrcode.min.js"></script>
<link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&display=swap" rel="stylesheet">
<style>
body{font-family:'Roboto',sans-serif;background:#f5f5f7;color:#111;text-align:center;margin:0;padding:0}
header{padding:20px;font-size:24px;background:#4c6ef5;color:white;box-shadow:0 3px 10px rgba(0,0,0,0.2)}
.points-bar{background:#22c55e;color:white;padding:10px;font-size:16px;display:flex;justify-content:center;gap:15px}
.container{display:flex;flex-wrap:wrap;justify-content:center;gap:20px;padding:20px}
.card{background:white;border-radius:12px;padding:20px;width:350px;box-shadow:0 5px 15px rgba(0,0,0,0.2);text-align:center}
button{background:#4c6ef5;border:none;padding:12px;margin-top:10px;border-radius:10px;color:white;font-weight:700;cursor:pointer;font-size:14px}
input{padding:10px;margin:6px;width:90%;border-radius:8px;border:1px solid #ccc}
canvas{margin-top:15px}
img{max-width:100%;margin-top:10px;border-radius:10px}
ol{text-align:left;padding-left:20px}
.collection-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(100px,1fr));gap:10px;justify-items:center}
.collection-grid img{width:100px;height:100px;object-fit:cover;border-radius:8px;opacity:0.3}
.collection-grid img.found{opacity:1;border:2px solid #22c55e}
</style>
</head>
<body>

<header>🎉 QR QUEST 2.0</header>
<div class="points-bar">
<div id="pointsDisplay">Points: 0</div>
</div>

<div class="container">
<div class="card">
<h3>Scan Reward</h3>
<div id="result">Find a QR code to get points!</div>
<img id="rewardImg">
</div>

<div class="card">
<h3>Leaderboard 🏆</h3>
<ol id="leaderboard"></ol>
</div>

<div class="card admin" id="adminPanel">
<h3>Admin Dashboard</h3>
<p style="font-size:12px">Only the creator uses this</p>
<input id="adminPass" placeholder="Admin Password">
<button onclick="unlockAdmin()">Unlock</button>
<div id="adminControls" class="hidden">
<h4>Create QR Code</h4>
<input id="qrName" type="text" placeholder="Name of QR Code">
<input id="points" type="number" placeholder="Points">
<input id="images" type="text" placeholder="Comma separated image URLs">
<label style="font-size:10px"><input type="checkbox" id="oneuse"> One Time Code</label>
<button onclick="generateQR()">Generate QR</button>
<canvas id="qr"></canvas><br>
<a id="download" download="qr.png">Download QR</a>
<br><br>
<button onclick="resetLeaderboard()">Reset Leaderboard</button>
</div>
</div>

<div class="card">
<h3>Collection</h3>
<div class="collection-grid" id="collection"></div>
</div>
</div>

<script>
const ADMIN_PASSWORD="mysecretadmin";
let usedCodes=JSON.parse(localStorage.getItem("usedCodes")||"[]");
let scores=JSON.parse(localStorage.getItem("scores")||"{}");
let collection=JSON.parse(localStorage.getItem("collection")||"{}");
let totalPoints=0;

function unlockAdmin(){
  if(document.getElementById("adminPass").value===ADMIN_PASSWORD){
    document.getElementById("adminControls").classList.remove("hidden");
  }
}

function generateQR(){
  let name=document.getElementById("qrName").value;
  let points=document.getElementById("points").value;
  let images=document.getElementById("images").value.split(",");
  let one=document.getElementById("oneuse").checked;
  let id=Math.random().toString(36).substring(2,8);
  let data={id,name,points,images,one};
  let url=location.href.split("?")[0]+"?data="+encodeURIComponent(JSON.stringify(data));
  QRCode.toCanvas(document.getElementById("qr"),url);
  setTimeout(()=>{
    document.getElementById("download").href=document.getElementById("qr").toDataURL();
  },300);
}

function checkScan(){
  let params=new URLSearchParams(window.location.search);
  let data=params.get("data");
  if(!data) return;
  let obj=JSON.parse(decodeURIComponent(data));
  if(obj.one && usedCodes.includes(obj.id)){
    result.innerHTML="❌ Code already claimed";
    return;
  }
  let player=prompt("Enter your name");
  scores[player]=(scores[player]||0)+Number(obj.points);
  totalPoints+=Number(obj.points);
  localStorage.setItem("scores",JSON.stringify(scores));
  localStorage.setItem("totalPoints",totalPoints);
  if(obj.one){
    usedCodes.push(obj.id);
    localStorage.setItem("usedCodes",JSON.stringify(usedCodes));
  }
  result.innerHTML=`🎉 You found '${obj.name}' worth ${obj.points} points!`;
  if(obj.images.length>0){
    rewardImg.src=obj.images[0];
  }
  // Add to collection
  if(!collection[obj.id]){
    collection[obj.id]={name:obj.name,image:obj.images[0],found:true};
  } else {
    collection[obj.id].found=true;
  }
  localStorage.setItem("collection",JSON.stringify(collection));
  updateLeaderboard();
  updatePointsBar();
  updateCollection();
}

function updateLeaderboard(){
  let board=document.getElementById("leaderboard");
  board.innerHTML="";
  let arr=Object.entries(scores).sort((a,b)=>b[1]-a[1]);
  arr.forEach(p=>{
    let li=document.createElement("li");
    li.textContent=p[0]+" - "+p[1]+" pts";
    board.appendChild(li);
  });
}

function updatePointsBar(){
  document.getElementById("pointsDisplay").textContent="Points: "+totalPoints;
}

function updateCollection(){
  let grid=document.getElementById("collection");
  grid.innerHTML="";
  Object.values(collection).forEach(item=>{
    let img=document.createElement("img");
    img.src=item.image;
    img.alt=item.name;
    img.title=item.name;
    if(item.found) img.classList.add("found");
    grid.appendChild(img);
  });
}

function resetLeaderboard(){
  if(confirm("Reset leaderboard?")){
    scores={};
    totalPoints=0;
    collection={};
    usedCodes=[];
    localStorage.clear();
    updateLeaderboard();
    updatePointsBar();
    updateCollection();
  }
}

updateLeaderboard();
updatePointsBar();
updateCollection();
checkScan();
</script>

</body>
</html>
