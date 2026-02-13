<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8" />
<title>情人节快乐 · 邓涵中 ❤️</title>
<style>
  *{margin:0;padding:0;box-sizing:border-box;}
  body{
    background:#000;
    height:100vh;
    overflow:hidden;
    font-family:Microsoft YaHei,sans-serif;
    display:flex;
    justify-content:center;
    align-items:center;
    flex-direction:column;
  }
  .text{
    position:relative;
    z-index:999;
    text-align:center;
    color:#fff;
  }
  h1{
    font-size:52px;
    color:#ff4d88;
    text-shadow:0 0 15px #ff4d88,0 0 30px #ff4d88;
    margin-bottom:10px;
  }
  p{
    font-size:26px;
    color:#fff;
    text-shadow:0 0 10px #fff;
  }
  /* 爱心样式 */
  .heart{
    position:absolute;
    width:24px;
    height:24px;
    background:#ff4d88;
    transform:rotate(-45deg);
    z-index:1;
  }
  .heart:before,.heart:after{
    content:'';
    width:24px;
    height:24px;
    background:#ff4d88;
    border-radius:50%;
    position:absolute;
  }
  .heart:before{top:-12px;left:0;}
  .heart:after{top:0;left:12px;}
  /* 烟花画布 */
  #fireworks{
    position:fixed;
    top:0;
    left:0;
    width:100%;
    height:100%;
  }
</style>
</head>

<body>
<canvas id="fireworks"></canvas>

<div class="text">
  <h1>邓涵中 ❤️ 情人节快乐</h1>
  <p>愿所有温柔与浪漫，都属于你</p>
</div>

<script>
  // 爱心飘落
  function createHeart(){
    const h=document.createElement('div');
    h.classList.add('heart');
    h.style.left=Math.random()*100+'vw';
    h.style.animation=`fall ${Math.random()*3+3}s linear infinite`;
    document.body.appendChild(h);
    setTimeout(()=>h.remove(),6000);
  }
  setInterval(createHeart,200);

  // 烟花动画
  const canvas=document.getElementById('fireworks');
  const ctx=canvas.getContext('2d');
  canvas.width=window.innerWidth;
  canvas.height=window.innerHeight;

  class Firework{
    constructor(){
      this.x=Math.random()*canvas.width;
      this.y=canvas.height;
      this.sx=Math.random()*3-1.5;
      this.sy=Math.random()*-3-3;
      this.size=2;
      this.color=`hsl(${Math.random()*360},100%,50%)`;
    }
    update(){
      this.sy+=0.05;
      this.x+=this.sx;
      this.y+=this.sy;
    }
    draw(){
      ctx.beginPath();
      ctx.arc(this.x,this.y,this.size,0,Math.PI*2);
      ctx.fillStyle=this.color;
      ctx.fill();
    }
  }

  class Particle{
    constructor(x,y,color){
      this.x=x;this.y=y;
      this.sx=Math.random()*3-1.5;
      this.sy=Math.random()*3-1.5;
      this.size=Math.random()*2+1;
      this.color=color;
      this.alpha=1;
      this.decay=0.01;
    }
    update(){
      this.x+=this.sx;
      this.y+=this.sy;
      this.alpha-=this.decay;
    }
    draw(){
      ctx.save();
      ctx.globalAlpha=this.alpha;
      ctx.beginPath();
      ctx.arc(this.x,this.y,this.size,0,Math.PI*2);
      ctx.fillStyle=this.color;
      ctx.fill();
      ctx.restore();
    }
  }

  let fireworks=[],particles=[];
  function loop(){
    ctx.fillStyle='rgba(0,0,0,0.1)';
    ctx.fillRect(0,0,canvas.width,canvas.height);
    if(Math.random()>0.9) fireworks.push(new Firework());
    fireworks.forEach((f,i)=>{
      f.update();f.draw();
      if(f.sy>=0){
        fireworks.splice(i,1);
        for(let j=0;j<50;j++) particles.push(new Particle(f.x,f.y,f.color));
      }
    });
    particles.forEach((p,i)=>{
      p.update();p.draw();
      if(p.alpha<=0) particles.splice(i,1);
    });
    requestAnimationFrame(loop);
  }
  loop();

  // 爱心动画
  const style=document.createElement('style');
  style.innerHTML=`
    @keyframes fall{
      0%{transform:rotate(-45deg) translateY(0);opacity:1;}
      100%{transform:rotate(-45deg) translateY(100vh);opacity:0;}
    }
  `;
  document.head.appendChild(style);
</script>
</body>
</html>
