#<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>22,000 Times — A Rose Made of Words</title>
<style>
  *{box-sizing:border-box}
  html,body{margin:0;width:100%;height:100%;overflow:hidden;background:#050307;color:#f5e7ef}
  body{font-family:Georgia,"Times New Roman", serif}
  canvas{position:fixed;inset:0;width:100%;height:100%;display:block}
  .caption{position:fixed;left:16px;right:16px;bottom:5.5vh;text-align:center;pointer-events:none;text-shadow:0 2px 16px #000}
  .caption h1{font-size:clamp(22px,3.5vw,42px);font-weight:500;line-height:1.18;margin:0 auto 9px;max-width:900px}
  .caption p{font-size:clamp(13px,1.5vw,17px);letter-spacing:.08em;color:#cdaabb;margin:0}
  .count{position:fixed;top:7vh;left:5vw;color:#f4dbe8;text-shadow:0 0 18px #db5a9b;pointer-events:none}
  .count strong{display:block;font-size:clamp(28px,4vw,48px);font-weight:400}
  .count span{font:12px/1.6 Arial,sans-serif;letter-spacing:.08em;color:#b88ca5}
  .hint{position:fixed;bottom:18px;right:20px;font:10px Arial,sans-serif;letter-spacing:.15em;color:#705568}
  @media(max-height:650px){.caption{bottom:3vh}.count{top:3vh}}
</style>
</head>
<body>
<canvas id="art"></canvas>
<div class="count"><strong id="counter">0</strong><span>times “I love you”<br>120 languages</span></div>
<div class="caption"><h1>i wrote “i love you” 22,000 times<br>at 2am</h1><p>and every word was meant for you.</p></div>
<div class="hint">A ROSE MADE OF WORDS</div>
<script>
(() => {
  const canvas=document.getElementById('art'),ctx=canvas.getContext('2d');
  const counter=document.getElementById('counter');
  const phrases=[
    "I love you","Te amo","Je t’aime","Ich liebe dich","Ti amo","愛してる",
    "사랑해","أحبك","Я тебя люблю","我爱你","Mahal kita","Seni seviyorum",
    "Main tumse pyar karta hoon","আমি তোমাকে ভালোবাসি","Eu te amo",
    "Aishiteru","Kocham cię","Ik hou van jou","Jeg elsker dig","Ya tebya lyublyu",
    "T’estimo","Ani ohev otach","Nakupenda","Ngiyakuthanda","Mi amas vin",
    "Saya cinta padamu","ฉันรักคุณ","Anh yêu em","Kuv hlub koj","Mwen renmen ou"
  ];
  let W=0,H=0,D=1,start=performance.now();
  function resize(){
    D=Math.min(devicePixelRatio||1,2);W=innerWidth;H=innerHeight;
    canvas.width=Math.round(W*D);canvas.height=Math.round(H*D);
    ctx.setTransform(D,0,0,D,0,0);
  }
  addEventListener('resize',resize);resize();

  // Each petal is a tapered, curved shape filled with rows of tiny love messages.
  function petalPath(c,len,w,curve=0){
    c.beginPath();
    c.moveTo(0,0);
    c.bezierCurveTo(-w*.9,-len*.22,-w*.95,-len*.78,curve-w*.12,-len);
    c.bezierCurveTo(curve+w*.9,-len*.83,w*1.05,-len*.28,0,0);
    c.closePath();
  }
  function drawPetal(x,y,len,w,angle,depth,progress,phase){
    ctx.save();ctx.translate(x,y);ctx.rotate(angle);
    const open=Math.min(1,Math.max(0,progress*1.35-depth*.22));
    ctx.scale(.18+open*.82,.45+open*.55);
    const shade=depth===0?`rgba(255,151,198,${.9})`:depth===1?`rgba(208,75,139,.92)`:`rgba(132,35,91,.95)`;
    const grad=ctx.createLinearGradient(-w*.5,-len, w*.55,0);
    grad.addColorStop(0,'#5a173e');grad.addColorStop(.38,shade);grad.addColorStop(1,'#351027');
    petalPath(ctx,len,w,Math.sin(phase)*w*.12);
    ctx.fillStyle=grad;ctx.shadowColor='#d74e91';ctx.shadowBlur=depth===0?15:7;ctx.fill();
    ctx.save();petalPath(ctx,len,w,Math.sin(phase)*w*.12);ctx.clip();
    ctx.shadowBlur=0;
    const rows=Math.max(7,Math.floor(len/9));
    for(let r=0;r<rows;r++){
      const yy=-len+8+r*(len-10)/rows;
      const spread=w*(.12+.82*(r/rows));
      ctx.font=`${Math.max(5,Math.min(9,w/11))}px Georgia`;
      ctx.textAlign='center';
      const phrase=phrases[(r+Math.floor(phase*3))%phrases.length];
      ctx.fillStyle=`rgba(${r%3===0?'255,205,228':'255,164,204'},${.38+((r%4)*.1)})`;
      ctx.fillText((phrase+'  ·  ').repeat(4),0,yy,spread*2.1);
    }
    // fine curved veins
    ctx.strokeStyle='rgba(255,197,224,.18)';ctx.lineWidth=.7;
    for(let v=-2;v<=2;v++){
      ctx.beginPath();ctx.moveTo(0,-3);ctx.quadraticCurveTo(v*w*.28,-len*.55,v*w*.17,-len*.91);ctx.stroke();
    }
    ctx.restore();ctx.restore();
  }
  function draw(now){
    const t=(now-start)/1000,progress=Math.min(1,t/7.5);
    ctx.clearRect(0,0,W,H);
    const bg=ctx.createRadialGradient(W*.5,H*.45,10,W*.5,H*.45,Math.max(W,H)*.72);
    bg.addColorStop(0,'#1c0b19');bg.addColorStop(.48,'#0b060d');bg.addColorStop(1,'#030205');
    ctx.fillStyle=bg;ctx.fillRect(0,0,W,H);

    // drifting glowing dust
    for(let i=0;i<75;i++){
      const px=(i*137.5+t*(4+(i%5))*((i%2)?1:-1)+W*2)%W;
      const py=(i*83.7+Math.sin(t*.35+i)*18+H*.12)%H;
      ctx.fillStyle=`rgba(246,139,190,${.12+.22*(.5+.5*Math.sin(t+i))})`;
      ctx.beginPath();ctx.arc(px,py,(i%3)*.45+.5,0,Math.PI*2);ctx.fill();
    }

    const scale=Math.min(W/760,H/760,1.05);
    const cx=W*.5,cy=H*.46;
    ctx.save();ctx.translate(cx,cy);ctx.scale(scale,scale);
    const spin=Math.sin(t*.34)*.16 + t*.055;
    ctx.rotate(spin);
    // stem
    ctx.save();ctx.rotate(-spin*.6);
    ctx.beginPath();ctx.moveTo(0,75);ctx.bezierCurveTo(16,180,-28,260,-4,365);
    ctx.strokeStyle='#28543a';ctx.lineWidth=8;ctx.stroke();
    ctx.beginPath();ctx.moveTo(0,75);ctx.bezierCurveTo(16,180,-28,260,-4,365);
    ctx.strokeStyle='#6c9a61';ctx.lineWidth=2;ctx.stroke();
    function leaf(x,y,rot,s){
      ctx.save();ctx.translate(x,y);ctx.rotate(rot);ctx.scale(s,s);
      ctx.beginPath();ctx.moveTo(0,0);ctx.bezierCurveTo(55,-42,105,-20,112,2);
      ctx.bezierCurveTo(75,45,28,34,0,0);ctx.fillStyle='#285b3c';ctx.fill();
      ctx.beginPath();ctx.moveTo(0,0);ctx.quadraticCurveTo(55,0,105,2);ctx.strokeStyle='#8bb77a';ctx.lineWidth=1.2;ctx.stroke();ctx.restore();
    }
    leaf(0,210,-.45,.8);leaf(-4,285,3.45,.65);ctx.restore();

    // outer-to-inner layers create the opening rose silhouette
    const layers=[
      {n:11,len:190,w:92,rad:34,depth:2,offset:0},
      {n:9,len:158,w:78,rad:22,depth:1,offset:.2},
      {n:7,len:119,w:63,rad:10,depth:1,offset:.1},
      {n:5,len:82,w:48,rad:0,depth:0,offset:.35}
    ];
    layers.forEach((L,li)=>{
      for(let i=0;i<L.n;i++){
        const a=i*Math.PI*2/L.n+L.offset+t*(.045+li*.009);
        const x=Math.cos(a)*L.rad*(.25+progress*.75);
        const y=Math.sin(a)*L.rad*(.25+progress*.75);
        drawPetal(x,y,L.len,L.w,a+Math.PI/2,L.depth,progress,t+i*.2+li);
      }
    });
    // heart of the flower
    const core=ctx.createRadialGradient(-8,-18,2,0,-10,48);
    core.addColorStop(0,'#ffb6d7');core.addColorStop(.45,'#d94b91');core.addColorStop(1,'#64173f');
    ctx.beginPath();ctx.ellipse(0,-13,34,42,0,0,Math.PI*2);ctx.fillStyle=core;ctx.fill();
    for(let i=0;i<55;i++){
      const a=i*2.399,rr=4+Math.sqrt(i)*4.5;
      ctx.fillStyle=i%2?'#ffd0e4':'#a82e6c';
      ctx.beginPath();ctx.arc(Math.cos(a)*rr, -13+Math.sin(a)*rr*.85,1.1,0,Math.PI*2);ctx.fill();
    }
    ctx.restore();

    const count=Math.min(22000,Math.floor(t/9*22000));
    counter.textContent=count.toLocaleString();
    requestAnimationFrame(draw);
  }
  requestAnimationFrame(draw);
})();
</script>
</body>
</html> My-rose1
[index.html](https://github.com/user-attachments/files/36504172/index.html)
