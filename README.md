<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<title>Cây Hoa Đào</title>
<style>
    body{
        margin:0;
        background:#f4f4f4;
        overflow:hidden;
    }
    canvas{
        display:block;
    }
</style>
</head>
<body>

<canvas id="tree"></canvas>

<script>
const canvas = document.getElementById("tree");
const ctx = canvas.getContext("2d");

function resize(){
    canvas.width = window.innerWidth;
    canvas.height = window.innerHeight;
}
resize();
window.addEventListener("resize", resize);

const rand = (a,b)=> a+Math.random()*(b-a);

let petals = [];

// ===============================
// VẼ THÂN CÂY
// ===============================
function drawTrunk(){
    const cx = canvas.width/2;
    const baseY = canvas.height*0.85;

    ctx.lineCap="round";
    ctx.lineJoin="round";
    ctx.strokeStyle="#5c3b24";
    ctx.lineWidth=26;

    ctx.beginPath();
    ctx.moveTo(cx,baseY);
    ctx.bezierCurveTo(cx-30,baseY-100,
                      cx+40,baseY-220,
                      cx-10,baseY-350);
    ctx.stroke();

    ctx.lineWidth=14;
    ctx.beginPath();
    ctx.moveTo(cx-10,baseY-350);
    ctx.bezierCurveTo(cx-130,baseY-420,
                      cx-180,baseY-480,
                      cx-220,baseY-550);
    ctx.stroke();

    ctx.beginPath();
    ctx.moveTo(cx-10,baseY-350);
    ctx.bezierCurveTo(cx+130,baseY-420,
                      cx+200,baseY-480,
                      cx+240,baseY-550);
    ctx.stroke();
}

// ===============================
// VẼ HOA
// ===============================
function drawFlower(x,y,size){
    const g = ctx.createRadialGradient(x,y,0,x,y,size);
    g.addColorStop(0,"#ffd4ea");
    g.addColorStop(1,"#ff7ab6");
    ctx.fillStyle=g;

    for(let i=0;i<5;i++){
        ctx.beginPath();
        ctx.ellipse(x,y,size,size*0.6,i*Math.PI/2.5,0,Math.PI*2);
        ctx.fill();
    }

    ctx.fillStyle="#ffd166";
    ctx.beginPath();
    ctx.arc(x,y,size*0.2,0,Math.PI*2);
    ctx.fill();
}

// ===============================
// TẠO TÁN HOA DÀY
// ===============================
function generateBlossom(){
    const cx = canvas.width/2;
    const topY = canvas.height*0.5;

    for(let i=0;i<400;i++){
        const angle = Math.random()*Math.PI*2;
        const radius = rand(0,220);
        const x = cx + Math.cos(angle)*radius;
        const y = topY + Math.sin(angle)*radius*0.8;
        drawFlower(x,y,rand(6,10));
    }
}

// ===============================
// CÁNH HOA RƠI
// ===============================
function createPetals(){
    for(let i=0;i<40;i++){
        petals.push({
            x: rand(0,canvas.width),
            y: rand(-canvas.height,0),
            size: rand(3,6),
            speed: rand(0.5,1.5),
            drift: rand(-0.5,0.5)
        });
    }
}

function updatePetals(){
    for(let p of petals){
        p.y+=p.speed;
        p.x+=p.drift;
        if(p.y>canvas.height){
            p.y=rand(-100,0);
            p.x=rand(0,canvas.width);
        }
        drawFlower(p.x,p.y,p.size);
    }
}

// ===============================
// LOOP
// ===============================
createPetals();

function animate(){
    ctx.clearRect(0,0,canvas.width,canvas.height);
    drawTrunk();
    generateBlossom();
    updatePetals();
    requestAnimationFrame(animate);
}

animate();
</script>

</body>
</html>
