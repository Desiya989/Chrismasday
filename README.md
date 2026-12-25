<!doctype html>
<html lang="th">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>เดินทางผ่านหลุมดำ</title>
<meta name="claude:search" content="แอนิเมชันอวกาศแบบโต้ตอบ กดหลุมดำแล้ววาปไปยังกระจุกดาวต้นคริสต์มาส NGC 2264 และกลุ่มดาวปู กดดาวทั้งห้าดวงเพื่อดูข้อมูลได้">
<link href="https://fonts.googleapis.com/css2?family=Mitr:wght@300;500&display=swap" rel="stylesheet">
<style>
:root{color-scheme:dark}
html,body{margin:0;height:100%;overflow:hidden;background:#03040c;color:#eef1ff;font-family:Mitr,sans-serif;font-weight:300}
canvas{position:fixed;inset:0;width:100%;height:100%;touch-action:none;cursor:pointer}
#msg{position:fixed;left:16px;right:16px;bottom:calc(24px + env(safe-area-inset-bottom,0px));text-align:center;pointer-events:none;text-shadow:0 0 8px #000}
.ui{position:fixed;font:300 15px Mitr,sans-serif;color:#eef1ff;background:#101631e6;border:1px solid #7d8cff66;border-radius:12px}
#next{left:50%;transform:translateX(-50%);bottom:calc(70px + env(safe-area-inset-bottom,0px));padding:10px 22px;white-space:nowrap}
#card{left:16px;right:16px;top:calc(16px + env(safe-area-inset-top,0px));max-width:340px;margin:auto;padding:14px 18px;line-height:1.6;max-height:72%;overflow:auto}
#card.has-photo{max-width:680px}
#card .card-wrap{display:flex;gap:16px;align-items:center}
#card .card-text{flex:1;min-width:0}
#card .card-side-img{flex:0 0 260px;animation:popSide .45s ease-out}
#card .card-side-img img{display:block;width:100%;border-radius:10px;border:1px solid #ffd98a55;box-shadow:0 6px 20px #00000080}
@keyframes popSide{from{opacity:0;transform:translateX(20px) scale(.96)}to{opacity:1;transform:none}}
@media(max-width:580px){#card .card-wrap{flex-direction:column}#card .card-side-img{flex:none;width:100%}}
#card b{font-weight:500;font-size:19px;color:#ffd98a}
#card button{font:inherit;color:inherit;background:none;border:1px solid #7d8cff88;border-radius:8px;padding:4px 14px;cursor:pointer;margin-top:8px}
#card .pick{display:inline-block;margin-top:8px;margin-left:8px;font-size:13px;opacity:.8;cursor:pointer;text-decoration:underline}
#card .pick input{display:none}
[hidden]{display:none}
</style>
</head>
<body>
<canvas id="c" aria-label="ฉากอวกาศ"></canvas>
<div id="msg" aria-live="polite"></div>
<button id="next" class="ui" hidden></button>
<div id="card" class="ui" hidden></div>
<script>
const $=id=>document.getElementById(id),c=$('c');
let g=c.getContext('2d');
let W,H,S,scene='hole',t0=performance.now(),mx=0,my=0,tx=0,ty=0,sel=-1,cam={x:0,y:0,z:1};
const R=Math.random,TAU=7;
function size(){const d=Math.min(devicePixelRatio,2);W=innerWidth;H=innerHeight;S=Math.min(W,H);c.width=W*d;c.height=H*d;g.setTransform(d,0,0,d,0,0)}
onresize=size;size();

const bg=Array.from({length:350},()=>({x:R()*2-1,y:R()*2-1,d:R()}));
const dust=Array.from({length:900},()=>({a:R()*TAU,r:.16+R()**2*.55,v:.3+R(),s:R()*1.8+.4}));
const warp=Array.from({length:700},()=>({x:R()*2-1,y:R()*2-1,z:R()}));
/* ต้นคริสต์มาส: ดาวอายุน้อยเรียงเป็นทรงต้นสน กับก๊าซเรืองแสง */
const tree=Array.from({length:1100},(_,i)=>{const h=R(),tier=(h*5)%1,w=(.08+h*.34)*(.55+tier*.55);
 return{x:(R()*2-1)*w,y:h*.9-.45,s:R()*1.8+.5,p:R()*TAU,c:i%23==0?['#ff7a8a','#ffd36b','#7fd4ff'][i%3]:i%3?'#4fd68a':'#1f9c78'}});
for(let i=0;i<70;i++)tree.push({x:(R()-.5)*.07,y:.45+R()*.12,s:2,p:R()*TAU,c:'#c58a62'});

const stars=[
 {n:'จุดเริ่มต้นของเราสองคน',x:-.05,y:-.9,col:'#ffd98a',t:'การพบกันของคิมและไอรีน เราพบเจอกันในวันที่ 27 กรกฎาคม 2569 ณ ใต้ต้นไม้ใหญ่สุดแมพ ที่จุดพักใจ',d:330},
 {n:'การเปลี่ยนแปลงครั้งที่ 1',x:0,y:-.22,col:'#dfe8ff',t:'จากการคุยเล่นในเกม เปลี่ยนเป็นการโทรคุยกัน การโทรปลุก และอีกหลายเรื่องราวของเราสองคน',d:180},
 {n:'จุดเปลี่ยนที่ 2',x:.02,y:.18,col:'#ffb45e',t:'จุดเปลี่ยนสำคัญ เราเปลี่ยนสถานะเป็นคนคุย เพื่อเรียนรู้ซึ่งกันและกัน',d:130},
 {n:'การปลดล็อก',x:-.5,y:.72,col:'#eef2ff',t:'ปลดล็อกเรื่อง 18+ เกิดจากการที่คิมไปบายเนียร์ แล้วดื่มเหล้าจนเมา หลังจากนั้นในวันที่ 22 พฤศจิกายน 2569 ก็........',d:190},
 {n:'OPEN',x:.7,y:.92,col:'#ff9a4d',t:'ดาวที่สว่างที่สุดในกลุ่มดาวปู เป็นดาวยักษ์สีส้ม',d:300}];
const lines=[[0,1],[1,2],[2,3],[2,4]];
const pos=s=>({x:s.x*S*.36,y:s.y*S*.34});

function dot(x,y,r,col){g.fillStyle=col;g.beginPath();g.arc(x,y,Math.max(0,r),0,TAU);g.fill()}
function glow(x,y,r,col){const k=g.createRadialGradient(x,y,0,x,y,r);k.addColorStop(0,col);k.addColorStop(1,'transparent');g.fillStyle=k;g.fillRect(x-r,y-r,r*2,r*2)}
function sky(k){for(const s of bg){g.globalAlpha=.25+s.d*.6;dot(W/2+s.x*W*.6+mx*s.d*k,H/2+s.y*H*.6+my*s.d*k,s.d*1.4,'#cfd8ff')}g.globalAlpha=1}

const defaultPhoto='file:///C:/Users/USER/OneDrive/รูปภาพ/Screenshots/Screenshot%202026-12-25%20170300.png';
let opened=0,hov=-1,anchor=null,photo=defaultPhoto;try{photo=localStorage.getItem('kimPhoto')||defaultPhoto}catch(e){}
const calm=matchMedia('(prefers-reduced-motion:reduce)').matches;
const land=[[-100,48,24],[-115,62,16],[-90,17,8],[-60,-8,20],[-65,-33,12],[-42,73,11],[18,8,26],[25,-18,16],[10,48,12],[45,27,14],[60,55,26],[100,55,28],[95,32,20],[79,21,11],[102,15,9],[115,-2,7],[134,-25,17],[0,-90,22]];
function hit(e){let best=-1,m=40;stars.forEach((s,i)=>{const p=pos(s),d=Math.hypot((p.x-cam.x)*cam.z+W/2+mx-e.clientX,(p.y-cam.y)*cam.z+H/2+my-e.clientY);if(d<m){m=d;best=i}});return best}
function h3(x,y,z){let h=(Math.imul(x,374761393)+Math.imul(y,668265263)+Math.imul(z,1442695041))|0;h=Math.imul(h^(h>>>13),1274126177);return((h^(h>>>16))>>>0)/4294967296}
function noise(x,y,z){const X=Math.floor(x),Y=Math.floor(y),Z=Math.floor(z),f=v=>v*v*(3-2*v),a=f(x-X),b=f(y-Y),d=f(z-Z),L=(p,q,t)=>p+(q-p)*t,row=(j,k)=>L(h3(X,Y+j,Z+k),h3(X+1,Y+j,Z+k),a);return L(L(row(0,0),row(1,0),b),L(row(0,1),row(1,1),b),d)}
function fbm(x,y,z,o=5){let a=.5,v=0;for(let i=0;i<o;i++){v+=a*noise(x,y,z);x*=2.03;y*=2.03;z*=2.03;a*=.5}return v}
const clamp=v=>v<0?0:v>1?1:v,mix=(a,b,t)=>a.map((v,i)=>v+(b[i]-v)*t);
function canvas(w,h){const e=document.createElement('canvas');e.width=w;e.height=h;return e}
function pix(w,h,fn){const e=canvas(w,h),x=e.getContext('2d'),m=x.createImageData(w,h);for(let j=0;j<h;j++)for(let i=0;i<w;i++){const v=fn(i,j);if(v)m.data.set(v,(j*w+i)*4)}x.putImageData(m,0,0);return e}
function disc(n0,N){return pix(N,N,(i,j)=>{const x=i/N*2-1,y=j/N*2-1,r=Math.hypot(x,y);if(r>1||r<n0)return;const u=(r-n0)/(1-n0),a=Math.atan2(y,x)+u*7,X=Math.cos(a)*3,Y=Math.sin(a)*3,
 q=fbm(X,Y,u*5,4),f=fbm(X*.7+q*2,Y*.7,u*38+q*3,4),b=clamp((f-.34)*3.2);
 let col=mix([255,246,224],[255,150,55],clamp(u*2.6));col=mix(col,[130,60,210],clamp((u-.45)*2.2));col=col.map(v=>v*(.55+b*.7));
 return[...col,255*clamp(u*14)*clamp((1-u)*1.8)*(.18+b*.82)]})}
function spikes(x,y,l,col){g.strokeStyle=col;g.lineWidth=1;g.beginPath();g.moveTo(x-l,y);g.lineTo(x+l,y);g.moveTo(x,y-l);g.lineTo(x,y+l);g.stroke()}
function nebula(){const e=pix(600,600,(i,j)=>{const u=i/125,v=j/125,q=fbm(u,v,0),r=fbm(u+4,v,2),a=fbm(u+q*3,v+r*3,3),d=fbm(u+a*4,v+q*4,5,6),hue=fbm(u*.8+9,v*.8,1),R2=Math.hypot(i-300,j-300)/300,
 fil=(1-Math.abs(fbm(u*2+a*3,v*2+d*2,4)*2-1))**9,dk=clamp((fbm(u*2+r*3,v*2,8,6)-.5)*7),rim=clamp(1-Math.abs(fbm(u*2+r*3,v*2,8,6)-.5)*28);
 let col=mix([15,150,185],[205,50,145],clamp((hue-.35)*4));col=mix(col,[95,60,190],clamp((a-.55)*4));col=mix(col,[255,195,120],clamp((d-.55)*5));col=mix(col,[190,245,255],fil*.75);col=mix(col,[20,6,18],dk*.9);col=mix(col,[255,180,110],rim*.6);
 return[...col,255*clamp((d-.27)*3+fil*.5)*clamp((1-R2)*1.8)]});
 const x=e.getContext('2d');for(let i=0;i<900;i++){const a=R()*600,b=R()*600,r=R()**8*4+.4,col=['#fff','#bfe0ff','#ffd9a8'][i%3];x.fillStyle=col;x.shadowColor=col;x.shadowBlur=r*6;x.beginPath();x.arc(a,b,r,0,TAU);x.fill();if(r>2.8){x.fillRect(a-r*7,b-.5,r*14,1);x.fillRect(a-.5,b-r*7,1,r*14)}}return e}
function treeGas(){const N=520,e=pix(N,N,(i,j)=>{const x=(i/N*2-1)*.65,y=(j/N*2-1)*.65,u=x*6,v=y*6,q=fbm(u,v,1),r=fbm(u+5,v,3),d=fbm(u+q*3,v+r*3,7,6),fil=(1-Math.abs(fbm(u*1.6+q*3,v*1.6,2)*2-1))**8,
 fall=clamp((1-Math.hypot(x/.62,y/.64))*2),cone=clamp(1-Math.abs(x+(q-.5)*.08)/(.015+clamp(y+.42)*.22))*clamp((-.14-y)*6)*clamp((y+.43)*20);
 let col=mix([30,60,150],[170,45,110],clamp((r-.38)*4));col=mix(col,[40,170,140],clamp((q-.5)*4));col=mix(col,[255,170,140],fil*.6);col=mix(col,[14,6,14],clamp(cone*1.5));
 const rim=clamp(1-Math.abs(cone-.12)*9);col=mix(col,[255,200,150],rim*.8);
 return[...col,255*clamp(clamp((d-.3)*2.4+fil*.3)*fall+cone*.8+rim*.35)]});
 const x=e.getContext('2d');for(let i=0;i<1600;i++){x.fillStyle=['#ffffff99','#a8d4ff88','#ffcfa077'][i%3];x.beginPath();x.arc(R()*N,R()*N,R()**5*1.6+.3,0,TAU);x.fill()}return e}
function milky(){return pix(400,400,(i,j)=>{const x=i/200-1,y=j/200-1,q=fbm(x*3,y*3,11),d=fbm(x*4+q*3,y*4+q*3,12,6),band=clamp(1-Math.abs(y+x*.6+(q-.5))*1.4);
 return[...mix([40,70,160],[150,70,150],clamp((q-.4)*4)),210*clamp((d-.36)*2.6)*(.25+band*.75)*clamp((1-Math.hypot(x,y))*2)]})}
function galaxy(){const e=canvas(800,800),x=e.getContext('2d'),P=(a,b,r,col)=>{x.fillStyle=col;x.beginPath();x.arc(a,b,r,0,TAU);x.fill()},soft=(a,b,r,col)=>{const k=x.createRadialGradient(a,b,0,a,b,r);k.addColorStop(0,col);k.addColorStop(1,'transparent');x.fillStyle=k;x.fillRect(a-r,b-r,r*2,r*2)};
 soft(400,400,390,'#5a6cc055');
 const arm=(off,spread)=>{const t=R()**.8,r=30+t*350,a=Math.log(r/30)*2.6+Math.floor(R()*4)*Math.PI/2+off+(R()+R()+R()-1.5)*spread;return[400+Math.cos(a)*r,400+Math.sin(a)*r,t]};
 for(let i=0;i<600;i++){const[a,b]=arm(0,.45);soft(a,b,10+R()*22,'#7f9cff14')}
 for(let i=0;i<14000;i++){const[a,b,t]=arm(0,i%3?.55:1.6);P(a,b,R()**4*1.7+.35,t<.25?'#ffdcae':R()<.2?'#fff':'#9db6ff')}
 for(let i=0;i<900;i++){const[a,b]=arm(-.28,.22);soft(a,b,3+R()*11,'#12060a88')}
 for(let i=0;i<170;i++){const[a,b]=arm(.05,.2);soft(a,b,3+R()*7,'#ff5fa8cc')}
 soft(400,400,120,'#fff1c8ff');soft(400,400,45,'#ffffff');return e}
function planet(k){const N=360;return pix(N,N,(i,j)=>{const x=i/N*2-1,y=j/N*2-1,d=x*x+y*y;if(d>1)return;const z=Math.sqrt(1-d),n=fbm(x*3+k*7,y*3,z*3),f=fbm(x*9,y*9+k,z*9);let col;
 if(k<4){const P=[[[40,70,180],[90,140,240]],[[130,205,215],[180,235,235]],[[170,140,100],[240,218,165]],[[150,95,65],[240,220,190]]][k],w=y+x*.12+(n-.5)*[.25,.08,.1,.3][k],b=fbm(w*[5,3,11,8][k],k,.5,4);col=mix(P[0],P[1],clamp((b-.3)*2.6+(f-.5)*(k==3?1.4:.3)));
  if(k==3){const q=Math.hypot((x-.28+(n-.5)*.15)/.22,(y-.34)/.12);if(q<1)col=mix([175,60,40],[220,140,100],q+f-.5)}
  if(k==0){const q=Math.hypot((x+.2)/.2,(y-.2)/.11);if(q<1)col=mix([20,35,100],col,q);if(f>.62&&n>.5)col=mix(col,[235,240,255],(f-.62)*6)}}
 else{const cr=fbm(x*16,y*16,z*16+k,3),m=k==4;col=mix(m?[120,50,30]:[90,90,95],m?[215,125,70]:[200,198,192],clamp((n-.3)*2.5));col=col.map(v=>v*(.65+f*.7)*(cr>.62?.75:cr<.33?1.2:1));if(m&&y<-.86+(f-.5)*.2)col=[240,238,235]}
 const l=clamp(-x*.55-y*.35+z*.75),sh=.06+l*1.05;return[...col.map(v=>v*sh),255*clamp((1-d)*60)]})}
function earthGen(){const TW=512,TH=256,col=new Uint8ClampedArray(TW*TH*3),cl=new Float32Array(TW*TH),city=new Uint8Array(TW*TH);
 for(let j=0;j<TH;j++)for(let i=0;i<TW;i++){const la=(.5-(j+.5)/TH)*Math.PI,lo=i/TW*2*Math.PI,X=Math.cos(la)*Math.sin(lo),Y=Math.sin(la),Z=Math.cos(la)*Math.cos(lo),id=j*TW+i;
  let m=-30;for(const[a,b,r]of land){const q=Math.sin(la)*Math.sin(b*.01745)+Math.cos(la)*Math.cos(b*.01745)*Math.cos(lo-a*.01745);m=Math.max(m,r-Math.acos(Math.min(1,q))*57.3)}
  m+=(fbm(X*7+3,Y*7,Z*7,6)-.5)*42;const f=fbm(X*12,Y*12+5,Z*12),deg=Math.abs(la*57.3);let v;
  if(m>0){v=mix([30,100,45],[190,160,95],clamp((fbm(X*3,Y*3+9,Z*3)-.42)*5+(deg>15&&deg<32?.45:0)));v=mix(v,[105,90,75],clamp((f-.56)*7));v=v.map(q=>q*(.7+f*.6));city[id]=noise(X*55,Y*55,Z*55)>.72&&noise(X*14,Y*14,Z*14)>.5&&deg<60?1:0}
  else v=mix([8,35,88],[30,120,165],clamp(1+m/7)**2);
  if(deg+(f-.5)*30>70)v=[232,240,248];col.set(v,id*3);
  const w=fbm(X*3,Y*3,Z*3+4);cl[id]=clamp((fbm(X*5+w*3,Y*9+w*3,Z*5,6)-.48)*3.6)}
 const N=360,e=canvas(N,N),x=e.getContext('2d'),m=x.createImageData(N,N),pts=[];
 for(let j=0;j<N;j++)for(let i=0;i<N;i++){const a=i/N*2-1,b=1-j/N*2,d=a*a+b*b;if(d>1)continue;const z=Math.sqrt(1-d),y=b*.96+z*.28,zz=z*.96-b*.28;
  pts.push([(j*N+i)*4,Math.min(TH-1,(.5-Math.asin(clamp((y+1)/2)*2-1)/Math.PI)*TH|0),Math.atan2(a,zz)*TW/(2*Math.PI),clamp((-a*.5+b*.35+z*.75)*1.25),(1-z)**2.5,255*clamp((1-d)*60)])}
 return rot=>{const D=m.data,o=rot*TW/(2*Math.PI);for(const[at,row,lon,l,rim,al]of pts){const t=row*TW+((lon+o)&511),c2=cl[row*TW+((lon+o*1.18)&511)],night=city[t]*clamp(.3-l)*3*(1-c2);
   for(let k=0;k<3;k++){const v=col[t*3+k]*(1-c2)+250*c2;D[at+k]=v*(.04+l)+night*[255,190,90][k]+rim*[60,140,255][k]*(.2+l)}D[at+3]=al}x.putImageData(m,0,0);return e}}
const cache={},make={thai:terrain,prov:provinces,cb:cbTerrain,bs:bsBase,disk:()=>disc(.25,640),halo:()=>disc(.53,500),tnb:treeGas,sky2:milky,neb:nebula,gal:galaxy,earth:earthGen};for(let k=0;k<6;k++)make['p'+k]=()=>planet(k);
const get=k=>cache[k]||(cache[k]=make[k]());
Object.keys(make).forEach((k,i)=>setTimeout(()=>get(k),600+i*250));
function img(e,x,y,r){g.drawImage(e,x-r,y-r,r*2,r*2)}
function rings(x,r,from){g.save();g.translate(x,0);g.rotate(-.25);for(let i=0;i<46;i++){const q=1.3+i*.022;g.strokeStyle=`rgba(${225-(i%5)*14},${205-(i%3)*18},165,${i>27&&i<32?.05:.25+h3(i,1,1)*.6})`;g.lineWidth=r*.022;g.beginPath();g.ellipse(0,0,r*q,r*q*.27,0,from,from+Math.PI);g.stroke()}g.restore()}
function go(s){gt=0;hov=-1;scene=s;t0=performance.now();sel=-1;$('card').hidden=$('next').hidden=true;
 $('msg').textContent={hole:'กดที่หลุมดำเพื่อเริ่มเดินทาง',suck:'',warp:'กำลังวาป…',tree:'กระจุกดาวต้นคริสต์มาส NGC 2264 ห่างจากโลกราว 2,500 ปีแสง',count:'',trip:'',crab:'กลุ่มดาวปู: ชี้ดาวเพื่อซูม กดเพื่อเปิดความทรงจำตามลำดับ'}[s];
 if(s=='tree')setTimeout(()=>{if(scene=='tree'){$('next').textContent='บินไปกลุ่มดาวปู';$('next').hidden=false}},2500)}
$('next').onclick=()=>{if(scene=='tree'){go('crab');cam={x:0,y:0,z:.15}}else{opened=0;go('hole')}};

function select(i){const s=stars[i],k=$('card');
 if(i>opened){$('msg').textContent='ยังล็อกอยู่ ต้องเปิด “'+stars[opened].n+'” ก่อน';return}
 if(i==4){go('count');return}
 sel=i;opened=Math.max(opened,i+1);$('msg').textContent='';
 k.classList.toggle('has-photo',i===0);
 if(i===0){
  k.innerHTML=`<div class="card-wrap"><div class="card-text"><b>${s.n}</b><br>${s.t}<br><button>กลับไปดูทั้งกลุ่ม</button><label class="pick">เปลี่ยนรูป<input type="file" accept="image/*"></label></div><div class="card-side-img"><img alt="รูปของเรา" src="${photo}"></div></div>`;
 }else{
  k.innerHTML=`<b>${s.n}</b><br>${s.t}<br><button>กลับไปดูทั้งกลุ่ม</button>`;
 }
 const f=k.querySelector('input');if(f)f.onchange=()=>{const r=new FileReader();r.onload=()=>{photo=r.result;try{localStorage.setItem('kimPhoto',photo)}catch(e){}if(sel==0)select(0)};if(f.files[0])r.readAsDataURL(f.files[0])};
 k.hidden=false;k.querySelector('button').onclick=()=>{sel=hov=-1;k.hidden=true}}
function move(e){tx=(e.clientX/W-.5)*-60;ty=(e.clientY/H-.5)*-60}
const ready=()=>scene=='crab'&&performance.now()-t0>8000;
c.onpointermove=e=>{move(e);if(!ready()||sel>=0||e.pointerType=='touch')return;
 if(hov>=0){if(Math.hypot(e.clientX-anchor.x,e.clientY-anchor.y)>110)hov=-1}else if(cam.z<1.15){hov=hit(e);anchor={x:e.clientX,y:e.clientY}}};
c.onpointerdown=e=>{move(e);
 if(scene=='hole'){if(Math.hypot(e.clientX-W/2,e.clientY-H/2)<S*.3)go('suck')}
 else if(scene=='trip'){if((performance.now()-t0)/1000>22&&Math.hypot(e.clientX-W/2,e.clientY-H/2)<S*.36)toEarth()}
 else if(ready()){const i=hov>=0?hov:hit(e);if(i>=0)select(i)}};
onkeydown=e=>{const go2=e.key=='Enter'||e.key==' ';if(go2&&scene=='trip'&&(performance.now()-t0)/1000>22){e.preventDefault();toEarth()}else if(go2&&scene=='room'&&(performance.now()-t0)/1000>6.5){e.preventDefault();openGift()}if(scene=='hole'&&(e.key=='Enter'||e.key==' '))go('suck');if(scene=='crab'&&e.key>'0'&&e.key<'6')select(e.key-1)};

/* ===== แก้ข้อความอวยพรได้ตรงนี้ ===== */
const LETTER=[
 'ถึง IREEN ครูปฐมวัย',
 'Merry Christmas Day',
 'ขอบคุณที่เราสองคนได้เจอกัน',
 'และดีใจมากๆ ที่เค้าได้มาเจอมี๊',
 'มี๊เป็นคนที่น่ารักมากๆ และใจดีกับเค้ามากๆ',
 'ในปีนี้มี๊ม่ายด้ายอยู่ตัวคนเดียวแย้วน้า',
 'มี๊มีเค้าและเค้าจะอยู่กับมี๊ในทุกๆ ปีเยยน้า',
 'มีอายัยหรือเรื่องอายัยที่ไม่สบายใจ',
 'คุยกับเค้าได้หมดเยยน้า เค้ารักมี๊ต๋ามากๆ เยย',
 'และจะรักมากขึ้นๆ ในทุกๆ วัน ทุกๆ เดือน และทุกๆ ปี',
 'ขอให้ปีหน้าพบเจอแต่เรื่องดีๆ',
 'และมีแต่สิ่งดีๆ เข้ามาในชีวิต',
 'และจะมีป๊าอยู่ข้างๆ มี๊ต๋าตลอดไปเยย จุ๊บเหม่งน้าา',
 'เค้าจาคอยเป็นกำลังใจและพลังบวกให้กับมี๊ในทุกๆ วัน',
 'รักมี๊ต๋าาน้าา ขอบคุณที่เข้ามาในชีวิตของป๊าน้าา',
 'ป๊าดีใจมากๆ เยย',
 'จาก KIM วิดวะ'
];
let gs=0,spin0=0,gt=0,read=false;
const defaultFrames=[
 'file:///C:/Users/USER/Downloads/S__10403844_0.jpg',
 'file:///C:/Users/USER/Downloads/S__10403845_0.jpg',
 'file:///C:/Users/USER/Downloads/S__10403846_0.jpg',
 'file:///C:/Users/USER/Downloads/S__10403847_0.jpg',
 'file:///C:/Users/USER/Downloads/S__10403848_0.jpg'
];
const pics=[0,1,2,3,4].map(i=>{const m=new Image();try{m.src=localStorage.getItem('kimFrame'+i)||defaultFrames[i]}catch(e){m.src=defaultFrames[i]}return m});
const frames=[[-275,-215,95,115],[-160,-235,95,75],[-45,-230,100,125],[75,-235,85,75],[180,-215,90,110]];
const coast=[[97.8,18.5],[98.9,19.8],[100.1,20.4],[100.5,19.5],[101.2,19.5],[101,17.6],[102.6,18],[104,18.3],[104.8,16.5],[105.6,15.7],[105.2,14.3],[103,14.3],[102.4,13.6],[102.9,11.7],[102.3,12.2],[101.7,12.7],[100.9,12.65],[100.86,12.93],[100.87,13.08],[100.93,13.17],[100.91,13.25],[100.92,13.29],[100.98,13.36],[100.95,13.42],[100.6,13.52],[100,13.4],[100,12.3],[99.2,10.5],[99.9,9.2],[100.4,7.3],[101.5,6.8],[102.1,6.2],[101,5.7],[100.1,6.5],[98.3,8],[98.7,10],[99.6,11.8],[99.1,13.7],[98.2,15.1],[98.9,16.4]];
const ease=v=>{v=clamp(v);return v*v*(3-2*v)};
function box(x,y,w,h,col){g.fillStyle=col;g.fillRect(x,y,w,h)}
function poly(a,col){g.fillStyle=col;g.beginPath();a.forEach(([x,y],i)=>i?g.lineTo(x,y):g.moveTo(x,y));g.fill()}
function text(v,x,y,px,col){g.fillStyle=col||'#fff';g.textAlign='center';g.font=`500 ${px}px Mitr,sans-serif`;g.fillText(v,x,y)}
function line(a,col,w){g.strokeStyle=col;g.lineWidth=w;g.beginPath();a.forEach(([x,y],i)=>i?g.lineTo(x,y):g.moveTo(x,y));g.stroke()}
function terrain(){return pix(360,600,(i,j)=>{const x=i/40,y=j/40,n=fbm(x*1.4,y*1.4,21,6),m=fbm(x*3+n*3,y*3,22,5),lon=97+i/40,lat=20.5-j/40,hill=clamp((lat-16.5)/2+(99.6-lon))+clamp(1-Math.abs(lon-101.4)*2)*clamp((lat-14)/2)*.7;
 let col=mix([50,125,70],[165,170,90],clamp((n-.42)*4));col=mix(col,[24,82,50],clamp(hill));const sh=.72+m*.6+(m-fbm(x*3+n*3-.15,y*3-.15,22,5))*hill*4;return[...col.map(v=>v*sh),255]})}
const rivers=[[[99.9,19.3],[99.5,18.3],[99.1,17.2],[99.6,16.3],[100.1,15.7],[100.4,14.9],[100.5,14.3],[100.5,13.8],[100.6,13.52]],[[100.8,19.4],[100.8,18.3],[100.1,17.6],[100.3,16.8],[100.1,15.7]],[[100.1,20.4],[101.2,19.5],[101,17.6],[102.6,18],[104,18.3],[104.8,16.5],[105.6,15.7]],[[102,15],[103,15.2],[104,15.2],[105.5,15.3]],[[101.8,16.2],[102.8,16.3],[103.8,15.9],[104.6,15.2]]];
const towns=[['เชียงใหม่',98.98,18.79],['เชียงราย',99.83,19.9],['ขอนแก่น',102.83,16.43],['อุบลราชธานี',104.85,15.24],['โคราช',102.1,14.97],['กรุงเทพฯ',100.5,13.75],['ชลบุรี',100.98,13.36],['ศรีราชา',100.93,13.17],['พัทยา',100.88,12.93],['ระยอง',101.28,12.68],['หัวหิน',99.96,12.57],['สุราษฎร์ธานี',99.33,9.14],['ภูเก็ต',98.39,7.88],['หาดใหญ่',100.47,7.01]];
/* จุดกลางจังหวัดโดยประมาณ ใช้แบ่งพื้นที่แบบคร่าว ๆ */
const provs='99.8,19.9 99,18.8 97.9,18.8 99.5,18.3 99,18.3 100.8,18.9 100.2,19.2 100.1,18.1 100.1,17.6 99.1,16.8 99.8,17.2 100.3,16.8 100.3,16.3 101.1,16.4 99.5,16.4 101.7,17.5 102.8,17.4 102.7,17.9 103.6,18.1 104.1,17.2 104.6,17.2 102.8,16.4 103.6,16.1 104.3,16.5 102,15.9 102,15 103,14.9 103.5,14.9 104.3,15 104.9,15.2 100.1,15.7 99.5,15.4 100.1,15.1 100.6,14.8 101,14.5 100.1,14.5 99.3,14.4 101.4,14.1 102.2,13.8 100.5,13.8 101.1,13.6 101.2,13.2 101.3,12.8 102.1,12.8 102.5,12.3 99.6,13.1 99.8,11.9 99.2,10.5 98.7,9.9 99.2,9.1 99.9,8.4 98.5,8.5 98.9,8.1 99.6,7.6 100,7.2 101.3,6.6'.split(' ').map(v=>v.split(',').map(Number));
function provinces(){return pix(450,750,(i,j)=>{const lon=97+i/50+(fbm(i/17,j/17,31,3)-.5)*.5,lat=20.5-j/50+(fbm(i/17,j/17,32,3)-.5)*.5;let a=99,b=99,n=0;provs.forEach(([x,y],k)=>{const d=Math.hypot(x-lon,y-lat);if(d<a){b=a;a=d;n=k}else if(d<b)b=d});
 if(b-a<.025)return[255,245,200,190];return[...[[255,120,120],[255,200,80],[120,220,140],[110,180,255],[200,140,255]][n%5],55]})}
const cbOut=[[100.95,13.42],[100.98,13.36],[100.92,13.29],[100.91,13.25],[100.93,13.17],[100.87,13.08],[100.86,12.93],[100.9,12.65],[101,12.65],[101.06,12.77],[101.2,12.9],[101.42,13],[101.7,13.06],[101.66,13.3],[101.42,13.46],[101.15,13.5]];
const amps=[['เมืองชลบุรี',100.99,13.34],['พานทอง',101.1,13.47],['พนัสนิคม',101.2,13.42],['เกาะจันทร์',101.37,13.39],['บ่อทอง',101.5,13.24],['บ้านบึง',101.14,13.29],['หนองใหญ่',101.34,13.13],['ศรีราชา',101.02,13.14],['บางละมุง',100.98,12.96],['สัตหีบ',100.95,12.72]];
/* ===== แผนที่ชลบุรีแบบละเอียด ===== */
const CB={w:99.3,e:102.9,s:11.4,n:14.8,p:240};
const rough=(a,depth,amp,seed)=>{for(let d=0;d<depth;d++){const o=[];for(let i=0;i<a.length-1;i++){const[x,y]=a[i],[u,v]=a[i+1],len=Math.hypot(u-x,v-y),q=(h3(i,d,seed)-.5)*amp*len;o.push([x,y],[(x+u)/2-(v-y)/(len||1)*q,(y+v)/2+(u-x)/(len||1)*q])}o.push(a[a.length-1]);a=o}return a};
const cbCoast=rough([[99.3,13.52],[100.3,13.5],[100.6,13.52],[100.86,13.5],[100.95,13.47],[100.985,13.4],[100.975,13.36],[100.93,13.34],[100.915,13.285],[100.935,13.23],[100.925,13.17],[100.885,13.09],[100.875,13.06],[100.915,13.01],[100.885,12.97],[100.89,12.93],[100.865,12.9],[100.865,12.84],[100.895,12.76],[100.87,12.69],[100.89,12.62],[100.95,12.64],[101.02,12.69],[101.15,12.66],[101.35,12.64],[101.55,12.62],[101.75,12.66],[102.9,12.45]],4,.45,71);
const cbEdge=rough([[101.75,12.99],[101.72,13.12],[101.66,13.31],[101.5,13.36],[101.42,13.47],[101.24,13.5],[101.1,13.56],[100.95,13.47]],4,.4,73);
const cbIsles=[['เกาะสีชัง',100.81,13.15,.022,.038],['เกาะล้าน',100.78,12.92,.018,.03]];
function cbTerrain(){const{w,e,s,n,p}=CB,hgt=(lon,lat)=>fbm(lon*9,lat*9,41,5)+clamp(1-Math.hypot(lon-101.45,lat-13.05)*2)*.25+clamp(1-Math.hypot(lon-101.02,lat-13.24)*6)*.2;
 const land=pix((e-w)*p|0,(n-s)*p|0,(i,j)=>{const lon=w+i/p,lat=n-j/p,h=hgt(lon,lat),sh=clamp(.9+(h-hgt(lon+.008,lat-.008))*5,.62,1.25),f=fbm(lon*34,lat*34,43,3),hill=clamp((h-.56)*5);
  let col=mix([108,138,78],[150,146,96],clamp((f-.45)*5));col=mix(col,[38,82,52],hill);if(h3(i>>2,j>>2,9)>.82&&hill<.3)col=mix(col,[176,164,112],.45);return[...col.map(v=>v*sh),255]});
 const x=land.getContext('2d'),X=a=>(a-w)*p,Y=b=>(n-b)*p,path=a=>{x.beginPath();a.forEach(([u,v],i)=>i?x.lineTo(X(u),Y(v)):x.moveTo(X(u),Y(v)))};
 const sea=()=>path([...cbCoast,[e,s],[w,s]]);x.lineJoin='round';
 sea();const k=x.createLinearGradient(X(100.4),0,X(101),0);k.addColorStop(0,'#0b3556');k.addColorStop(1,'#175f7c');x.fillStyle=k;x.fill();
 x.save();sea();x.clip();for(const[lw,col]of[[34,'#2a86940f'],[22,'#3aa0a826'],[12,'#55bab450'],[5,'#8fd8c890']]){path(cbCoast);x.lineWidth=lw;x.strokeStyle=col;x.stroke()}x.restore();
 path(cbCoast);x.lineWidth=2;x.strokeStyle='#ead9a6';x.stroke();
 for(const[,a,b,rx,ry]of cbIsles){const r=rough(Array.from({length:10},(_,i)=>[a+Math.cos(i*.698)*rx,b+Math.sin(i*.698)*ry]),3,.5,81);path(r);x.lineWidth=7;x.strokeStyle='#55bab470';x.stroke();x.fillStyle='#4f7a4a';x.fill();x.lineWidth=1.5;x.strokeStyle='#ead9a6';x.stroke()}
 return land}
const boxes=[];let labOn=1;
/* วางป้ายชื่อโดยไม่ให้ทับกัน ถ้าไม่มีที่ว่างจะไม่แสดง */
function label(v,x,y,px,col){g.font=`500 ${px}px Mitr,sans-serif`;const w=g.measureText(v).width+8,h=px+6;
 for(const[dx,dy]of[[0,h],[w/2+7,0],[-w/2-7,0],[0,-h]]){const a=x+dx-w/2,b=y+dy-h/2;
  if(a<4||a+w>W-4||b<4||b+h>H-4||boxes.some(([c,d,e,f])=>a<c+e&&a+w>c&&b<d+f&&b+h>d))continue;
  boxes.push([a,b,w,h]);g.textAlign='center';g.textBaseline='middle';g.lineJoin='round';g.lineWidth=3;g.strokeStyle='#06141ecc';g.strokeText(v,x+dx,y+dy);g.fillStyle=col||'#fff';g.fillText(v,x+dx,y+dy);g.textBaseline='alphabetic';return}}
function chonburi(P,sc,t){const{w,e,s,n}=CB,[x0,y0]=P(w,n),[x1,y1]=P(e,s);g.save();g.lineJoin=g.lineCap='round';
 g.drawImage(get('cb'),x0,y0,x1-x0,y1-y0);
 const prov=[...cbCoast.filter(([a,b])=>b<=13.47&&a>=100.85&&a<=101.0&&b>=12.62),...[[101.02,12.69],[101.15,12.72],[101.3,12.8],[101.5,12.92]],...cbEdge];
 const trace=()=>{g.beginPath();prov.forEach((v,i)=>{const[x,y]=P(...v);i?g.lineTo(x,y):g.moveTo(x,y)});g.closePath()};
 trace();g.rect(W+9,-9,-W-18,H+18);g.fillStyle='#04101c66';g.fill('evenodd');
 trace();g.shadowColor='#ffe27a';g.shadowBlur=10;g.strokeStyle='#ffe27a';g.lineWidth=2;g.stroke();g.shadowBlur=0;
 /* ถนนและรถ */
 [[[100.99,13.55],[101,13.4],[100.99,13.36],[100.945,13.29],[100.95,13.2],[100.94,13.13],[100.92,13.05],[100.915,12.93],[100.925,12.82],[100.93,12.66]],[[101.05,13.52],[101.04,13.36],[101,13.2],[100.975,13.05],[100.955,12.93],[101,12.8]],[[100.99,13.36],[101.11,13.31],[101.28,13.21],[101.55,13.1],[101.8,13.02]],[[100.99,13.36],[101.18,13.45],[101.42,13.41],[101.8,13.45]]].forEach((r,i)=>{const a=r.map(v=>P(...v));line(a,'#20242c',4);line(a,i==1?'#9fdcff':'#f2c46a',1.6);
  for(let m=0;m<3;m++){const u=((t*.07+m/3+i*.17)%1)*(a.length-1),q=u|0,f=u-q;dot(a[q][0]+(a[q+1][0]-a[q][0])*f,a[q][1]+(a[q+1][1]-a[q][1])*f,2.2,'#fff')}});
 /* อ่างเก็บน้ำรูปร่างธรรมชาติ */
 [[101.03,13.215,.022],[101.13,13.07,.018],[101.07,12.84,.016],[101.31,13.29,.014]].forEach(([a,b,r],k)=>{poly(Array.from({length:14},(_,i)=>{const q=r*(.55+h3(i,k,91)*.8);return P(a+Math.cos(i*.45)*q,b+Math.sin(i*.45)*q*.7)}),'#3d9ec4')});
 /* เมือง: กลุ่มอาคารเล็ก ๆ */
 [[100.99,13.36,260],[100.93,13.285,110],[100.945,13.17,150],[100.905,13.08,90],[100.91,12.93,220],[101.13,13.31,50],[101.19,13.45,50]].forEach(([a,b,m],k)=>{for(let i=0;i<m;i++){const r=Math.sqrt(h3(i,k,93))*.045,q=h3(i,k,94)*6.283,[x,y]=P(a+.012+Math.cos(q)*r*.7,b+Math.sin(q)*r);box(x,y,2.2,2.2,['#f4ecd8','#e2b07a','#c9d3da','#ffdf8a'][i%4])}});
 /* ท่าเรือแหลมฉบัง */
 for(let i=0;i<18;i++){const[x,y]=P(100.868+(i%3)*.009,13.095-(i/3|0)*.008);box(x,y,.007*sc,.005*sc,['#e0606a','#4f93d8','#f0c25c','#52b890'][i%4])}
 /* เรือ */
 for(let i=0;i<5;i++){const[x,y]=P(100.55+h3(i,4,4)*.2+Math.sin(t*.2+i)*.015,12.72+i*.15);line([[x,y+4],[x-3,y+20]],'#ffffff45',3);poly([[x,y-7],[x+4,y],[x+3,y+6],[x-3,y+6],[x-4,y]],'#f4f4f4')}
 /* หัวข้อ */
 boxes.length=0;const tw=Math.min(250,W-120);g.fillStyle='#06141ed9';g.beginPath();g.roundRect(W/2-tw/2,24,tw,62,14);g.fill();boxes.push([W/2-tw/2,24,tw,62],[W-72,30,72,70],[0,H-90,W,90]);
 text('จังหวัดชลบุรี',W/2,54,23,'#ffe27a');text('บางแสนอยู่ในอำเภอเมืองชลบุรี',W/2,75,12);
 const mark=(v,a,b,px,col)=>{const[x,y]=P(a,b);if(x<0||x>W||y<0||y>H)return;dot(x,y,3,col||'#fff');label(v,x,y,px,col)};
 const[bx,by]=P(100.915,13.285),u=(t*.7)%1;g.strokeStyle=`rgba(255,110,140,${1-u})`;g.lineWidth=2;g.beginPath();g.arc(bx,by,6+u*26,0,TAU);g.stroke();boxes.push([bx-7,by-7,14,14]);
 dot(bx,by,5,'#ff5f7a');label('บางแสน',bx,by,15,'#ffc2ce');
 mark('เมืองชลบุรี',100.99,13.36,13);mark('พัทยา',100.91,12.93,13);mark('ศรีราชา',100.945,13.17,13);
 for(const[v,a,b]of cbIsles)mark(v,a,b,11,'#e8f6ff');mark('แหลมฉบัง',100.89,13.08,11,'#e8f6ff');mark('สัตหีบ',100.92,12.68,12);
 for(const[v,a,b]of amps.filter(([v])=>!['เมืองชลบุรี','ศรีราชา','สัตหีบ','บางละมุง'].includes(v)))mark(v,a,b,11,'#f1ead2');
 g.restore()}
function thaiMap(P,sc,t){const sea=g.createLinearGradient(0,0,W,H);sea.addColorStop(0,'#0a2c52');sea.addColorStop(1,'#0e5a7c');g.fillStyle=sea;g.fillRect(0,0,W,H);
 g.strokeStyle='#ffffff14';g.lineWidth=1;for(let i=0;i<40;i++){const y=(i*H/40+t*6)%H;g.beginPath();for(let x=0;x<=W;x+=24)g.lineTo(x,y+Math.sin(x/37+i+t)*3);g.stroke()}
 const path=coast.map(v=>P(...v));path.push(path[0]);line(path,'#4fc3d933',16);line(path,'#8fe3e066',7);
 g.save();g.beginPath();path.forEach(([x,y])=>g.lineTo(x,y));g.clip();const[x0,y0]=P(97,20.5);g.drawImage(get('thai'),x0,y0,9*sc,15*sc);{const[x1,y1]=P(97,20.5);g.save();g.globalAlpha*=clamp(2-sc/(S*.3));g.drawImage(get('prov'),x1,y1,9*sc,15*sc);g.restore()}g.restore();line(path,'#f4dfa8',2);
 [[[100.5,13.75],[100.6,14.4],[100.1,15.7],[100.3,16.8],[99.5,18.3],[99,18.8],[99.83,19.9]],[[100.6,14.4],[101,14.6],[102.1,14.97],[102.83,16.43],[102.8,17.4]],[[100.5,13.75],[99.9,13.1],[99.8,11.9],[99.2,10.5],[99.33,9.14],[99.9,8],[100.47,7.01]],[[100.5,13.75],[100.98,13.36],[100.93,13.17],[101.28,12.68],[102.1,12.6]]].forEach((r,i)=>{const a=r.map(v=>P(...v));line(a,'#ffb45e99',1.5);const u=((t*.12+i*.27)%1)*(a.length-1),m=u|0,[x,y]=a[m],[x2,y2]=a[m+1];glow(x+(x2-x)*(u-m),y+(y2-y)*(u-m),9,'#ffffffdd')});
 rivers.forEach(r=>line(r.map(v=>P(...v)),'#67c7f0cc',Math.min(4,1+sc/150)));
 [[98.35,7.9,.12],[100,9.5,.09],[100.03,9.73,.05],[102.35,12.05,.1],[100.8,13.15,.025],[100.93,12.57,.04],[102.55,11.65,.07]].forEach(([a,b,r])=>{const[x,y]=P(a,b);dot(x,y,r*sc+1,'#f4dfa8');dot(x,y,r*sc*.75,'#2f7a4a')});
 boxes.length=0;towns.forEach(([n,a,b],i)=>{const[x,y]=P(a,b),near=Math.abs(a-101)<.5&&Math.abs(b-13.2)<.7;dot(x,y,3,'#fff');if(labOn>0&&(sc<S*.2?i%2==0||i==5:near)){g.save();g.globalAlpha*=labOn;label(n,x,y,12);g.restore()}});
 if(sc>S*.3)for(let i=0;i<600;i++){const lo=100.91+h3(i,1,5)**2*.22,la=12.95+h3(i,2,5)*.55,[x,y]=P(lo+(la>13.36?.04:0),la);dot(x,y,.7+h3(i,3,5),i%3?'#ffd36b':'#fff0c0')}
 const x=W-44,y=70;g.strokeStyle='#fff8';g.lineWidth=1;g.beginPath();g.arc(x,y,22,0,TAU);g.stroke();poly([[x-6,y],[x,y-28],[x+6,y]],'#ff6b6b');poly([[x-6,y],[x,y+28],[x+6,y]],'#fff');text('N',x,y-34,12)}
/* บางแสนมุมสูง: ทะเลอยู่ทางตะวันตก */
function bsBase(){const e=canvas(1000,1000),old=g;g=e.getContext('2d');const shore=y=>390+Math.sin(y/230)*45-(y<250?(250-y)*.7:0),band=(a,b,col)=>{const p=[];for(let y=0;y<=1000;y+=20)p.push([shore(y)+a,y]);for(let y=1000;y>=0;y-=20)p.push([shore(y)+b,y]);poly(p,col)};
 const k=g.createLinearGradient(0,0,450,0);k.addColorStop(0,'#08466e');k.addColorStop(1,'#35b6b0');box(0,0,1000,1000,k);
 band(0,1000,'#3f7d46');for(let i=0;i<2600;i++){const y=R()*1000;dot(shore(y)+90+R()*600,y,2+R()*5,['#2c6438','#569152','#77a35a'][i%3])}
 band(-16,0,'#8fe0d0');band(0,58,'#ecd49a');for(let i=0;i<1500;i++){const y=R()*1000;box(shore(y)+R()*56,y,2,2,'#b9985f')}
 band(62,92,'#4b505c');band(76,78,'#ffe27a');band(120,132,'#8a8d93');band(300,322,'#4b505c');for(let y=150;y<1000;y+=95)box(shore(y)+90,y,620,13,'#8a8d93');
 for(let i=0;i<330;i++){const y=170+R()*820,x=shore(y)+138+R()**1.6*430,w=14+R()*26,h=12+R()*22;box(x+5,y+6,w,h,'#0005');box(x,y,w,h,['#c95a48','#e8e0d0','#4f7fa8','#d99a4e','#9a9fa8'][i%5]);box(x,y+h/2,w,h/2,'#0002');box(x+3,y+3,w-6,2,'#fff6')}
 for(let y=190;y<1000;y+=15){const x=shore(y)+8+R()*18,col=['#ff5f6d','#ffd36b','#3f8fe0','#ff8fc7','#40c090'][R()*5|0];box(x+20,y-2,11,5,'#fff');dot(x+4,y+4,7,'#0003');dot(x,y,7,col);dot(x,y,2,'#fff')}
 const palm=(x,y,r)=>{dot(x+7,y+8,r*.8,'#0004');for(let i=0;i<7;i++){const a=i*.9+x;line([[x,y],[x+Math.cos(a)*r*.6,y+Math.sin(a)*r*.6],[x+Math.cos(a+.25)*r,y+Math.sin(a+.25)*r]],i%2?'#1e7a3c':'#35a04e',4)}dot(x,y,3,'#8a5a2a')};
 for(let y=185;y<1000;y+=31)palm(shore(y)+52,y,15+R()*5);
 /* เขาสามมุก */
 for(let i=0;i<9;i++){g.save();g.translate(510,95);g.scale(1.25,.85);dot(i*3-12,-i*3,150-i*15,['#24502f','#2a5c35','#31693a','#3a7740','#468546','#549250','#649f58','#76ab61','#8ab86c'][i]);g.restore()}
 for(let i=0;i<500;i++){const a=R()*7,r=Math.sqrt(R());dot(510+Math.cos(a)*r*180,95+Math.sin(a)*r*115,3+R()*5,i%2?'#1d4a2c99':'#6fa35599')}
 line([[455,225],[560,180],[470,135],[555,95],[505,65]],'#d8c8a0',5);box(485,45,40,26,'#b3352c');poly([[478,47],[505,22],[532,47]],'#ffd36b');
 /* แหลมแท่น + สะพานปลา */
 for(let i=0;i<120;i++)dot(225+R()*75,190+R()*30-i*.15,4+R()*8,['#8d8478','#a89e8f','#6f675e'][i%3]);
 box(120,690,shore(690)-120,9,'#b08a5c');for(let x=122;x<shore(690);x+=14){box(x,686,3,17,'#6b4a2c')}box(105,676,40,36,'#d9c9a0');
 /* มหาวิทยาลัยบูรพา */
 box(760,420,200,170,'#6aa257');for(const[x,y,w,h]of[[780,440,150,28],[780,480,28,90],[902,480,28,90],[830,500,50,50]]){box(x+5,y+6,w,h,'#0004');box(x,y,w,h,'#e9d9bd');box(x,y,w,8,'#8a8f9c')}
 g=old;return e}
function bangsaen(t){const z=Math.max(W,H)*(1.02+ease((t-12)/6)*.22),ox=(W-z)*.45,oy=(H-z)*.55,u=z/1000,sh=y=>390+Math.sin(y/230)*45-(y<250?(250-y)*.7:0);g.save();g.translate(ox,oy);g.scale(u,u);g.drawImage(get('bs'),0,0);
 for(let n=0;n<4;n++){const off=((t*14+n*22)%88),p=[];for(let y=190;y<=1000;y+=12)p.push([sh(y)-100+off+Math.sin(y/19+n*2+t*2)*4,y]);g.globalAlpha=off/88*.8;line(p,'#fff',2.5)}g.globalAlpha=1;
 for(let i=0;i<6;i++){const x=60+h3(i,1,8)*180+Math.sin(t/2+i)*12,y=260+i*125;line([[x,y],[x-8,y+55]],'#ffffff55',5);poly([[x,y-18],[x+9,y],[x+6,y+14],[x-6,y+14],[x-9,y]],['#fff','#ffd36b','#ff6b6b'][i%3])}
 for(let i=0;i<14;i++){const d=i%2?1:-1,y=180+(((i*71+t*50*d)%820)+820)%820,x=sh(y)+(d>0?65:81);box(x,y,9,18,['#ff5f6d','#fff','#3f8fe0','#ffd36b'][i%4]);box(x+1,y+4,7,5,'#123')}
 [['ทะเลบางแสน',150,480],['หาดบางแสน',sh(560)+30,560],['แหลมแท่น',235,165],['เขาสามมุก',510,140],['ม.บูรพา',860,625]].forEach(([n,x,y],i)=>{if(t>13+i*.35){g.shadowColor='#000';g.shadowBlur=8;text(n,x,y,24);g.shadowBlur=0;dot(x,y-30,5,'#ff5f7a')}});g.restore()}
function zoomScene(t){const say=v=>$('msg').textContent=v;
 if(t<6){sky(.3);const d=(1.763-spin0)%6.283,rot=spin0+(d+6.283*3)*ease(t/3.5),r=S*.34*(1+ease((t-3)/3)**2*7);say('กำลังมุ่งหน้าสู่โลก…');glow(W/2,H/2,r*1.3,'#4a9dffaa');img(get('earth')(rot),W/2,H/2,r)}
 if(t<5)return;
 const T0=t;t=t<10.5?t:t<15.5?10.5:t-5;
 const Z=[[101,13.2,S*.052],[101.13,13.12,Math.min(W/1.38,H/1.35)],[100.93,13.29,S*5]],k=t<8?0:1,u=ease((t-(k?11:8))/2),A=Z[k],B=Z[k+1],sc=A[2]*(B[2]/A[2])**u,w=(1/sc-1/B[2])/(1/A[2]-1/B[2]),cx=B[0]+(A[0]-B[0])*w,cy=B[1]+(A[1]-B[1])*w,P=(a,b)=>[W/2+(a-cx)*sc,H/2-(b-cy)*sc];
 g.globalAlpha=clamp(t-5);
 if(t<13){labOn=clamp((9-t)*2);thaiMap(P,sc,T0);if(t>9){g.globalAlpha=ease(t-9);chonburi(P,sc,T0);g.globalAlpha=1}const n=t<8.6?0:t<11.6?1:2,[x,y]=P(...[[101,14.5],[101.15,13.2],[100.925,13.285]][n]),name=['ประเทศไทย','ชลบุรี','บางแสน'][n];
  if(n==0||(n==2&&t<9)){glow(x,y,30+Math.sin(T0*6)*8,'#ff5f7acc');dot(x,y,6,'#fff');text(name,x,y-24,26)}say(name)}
 if(t>12){g.globalAlpha=clamp(t-12);bangsaen(t);say('บางแสน ชลบุรี')}
 g.globalAlpha=1;
 fxMap(T0);
 if(t>18)box(0,0,W,H,`rgba(0,0,0,${clamp((t-18)/1.5)})`);
 if(t>20)go('room')}
function xmasTree(T,oval){
 /* ต้นคริสต์มาส */
 fxXback(T);
 box(137,160,26,34,'#6b4226');poly([[118,178],[182,178],[172,205],[128,205]],'#a8243a');
 [[175,115,110],[125,100,94],[72,90,78],[20,95,58]].forEach(([y,h,w],n)=>{poly([[150-w,y],[150,y-h],[150+w,y]],n%2?'#1c6e44':'#17593a');for(let i=0;i<170;i++){const v=Math.sqrt(h3(i,n,11)),x=150+(h3(i,n,12)*2-1)*w*v,yy=y-h*(1-v);line([[x,yy],[x+(x-150)*.09,yy+8]],['#2f9158','#0f442b','#56b375'][i%3],1.6)}});
 [[-18,26],[30,45],[82,62],[138,82]].forEach(([y,w])=>{const p=Array.from({length:21},(_,i)=>[150-w+i*w/10,y+Math.sin(i/20*3.1416)*20+i*.6]);line(p,'#ffd36b',3);p.forEach(([x,yy],i)=>i%2&&dot(x,yy,1.5,'#fff'))});
 for(let i=0;i<38;i++){const y=-45+h3(i,3,3)*210,w=(y+80)*.36,x=150+(h3(i,4,3)*2-1)*w,c0=['#ff5f6d','#ffd36b','#7fd4ff','#d98cff'][i%4];if(i%2){dot(x,y,7,c0);dot(x-2,y-2,2,'#fff');box(x-2,y-10,4,4,'#d8ac52')}else{glow(x,y,13,c0+(Math.sin(T*3+i)>0?'cc':'33'));dot(x,y,3,'#fff')}}
 glow(150,-78,38,'#fff3b0');text('★',150,-66,36,'#ffe27a');
 [[45,172,40,32,'#d63b45'],[92,186,34,28,'#2f8f5b'],[196,170,52,40,'#3f6fd1'],[245,188,32,28,'#c252a0']].forEach(([x,y,w,h,c0])=>{box(x,y,w,h,c0);box(x,y,w,7,'#fff3');box(x+w/2-3,y,6,h,'#ffd98a');oval(x+w/2-7,y-4,7,4,'#ffd98a');oval(x+w/2+7,y-4,7,4,'#ffd98a')});
 xfront(T);
}
function room(t,now){const k=Math.min(W/600,H/640),f=calm?1:1+Math.sin(now/90)*.07+Math.sin(now/53)*.05;
 const T=now/1000,HZ=H/2+190*k;
 box(0,0,W,H,'#5d2832');for(let x=0;x<W;x+=44){box(x,0,18,H,'#ffffff09');for(let y=20;y<HZ;y+=52)dot(x+30,y+(x/44%2)*26,2,'#e8b86a44')}
 box(0,HZ-60*k,W,60*k,'#3d1e1c');for(let x=0;x<W;x+=70*k){g.strokeStyle='#c9955e55';g.lineWidth=2;g.strokeRect(x+10*k,HZ-50*k,50*k,38*k)}
 box(0,HZ,W,H-HZ,'#5a3520');for(let i=-14;i<=14;i++)line([[W/2+i*55*k,HZ],[W/2+i*150*k,H]],'#2a150c',2);for(let y=HZ,d=8;y<H;y+=d,d*=1.35)box(0,y,W,1.5,'#2a150c88');box(0,HZ,W,7*k,'#d9b487');
 g.save();g.translate(W/2,H/2);g.scale(k,k);
 const oval=(x,y,a,b,col)=>{g.fillStyle=col;g.beginPath();g.ellipse(x,y,a,b,0,0,TAU);g.fill()};
 /* หน้าต่างหิมะ */
 box(-33,-88,116,146,'#e6cfa6');box(-25,-80,100,130,'#0d1c45');dot(48,-54,13,'#fff3c4');dot(54,-58,11,'#0d1c45');
 for(let i=0;i<50;i++)dot(-24+((h3(i,1,6)*96+Math.sin(T+i)*5+98)%98),-79+((h3(i,2,6)*128+T*(9+i%7*2))%128),.7+h3(i,3,6)*1.3,'#fff');
 oval(5,50,42,13,'#dfe8ff');box(23,-80,4,130,'#e6cfa6');box(-25,-17,100,4,'#e6cfa6');box(-42,-95,134,8,'#b98a3e');
 for(const d of[-1,1]){const x=25+d*58;poly([[x-d*4,-90],[x+d*14,-90],[x+d*18,70],[x-d*2,70],[x+d*8,0]],'#a8243a');box(x-4,-4,16,7,'#ffd36b')}
 /* ไฟราว */
 const wire=x=>-262+Math.abs(Math.sin(x/75))*14;line(Array.from({length:61},(_,i)=>[-300+i*10,wire(-300+i*10)]),'#1d3a24',2);
 for(let i=0;i<30;i++){const x=-295+i*20,c0=['#ff5f6d','#ffd36b','#7fd4ff','#7dff9a'][i%4];glow(x,wire(x)+6,11,c0+(Math.sin(T*3+i*1.7)>0?'bb':'44'));oval(x,wire(x)+6,3,5,c0)}
 frames.forEach(([x,y,w,h],i)=>{line([[x+w/2-20,y],[x+w/2,y-20],[x+w/2+20,y]],'#c99a45',1);box(x-3,y-1,w+14,h+14,'#0005');box(x-9,y-9,w+18,h+18,'#8a5f24');box(x-7,y-7,w+14,h+14,'#d8ac52');box(x-3,y-3,w+6,h+6,'#f6ecd8');
  for(const a of[x-7,x+w+7])for(const b of[y-7,y+h+7])dot(a,b,4,'#ffe6a0');const m=pics[i];
  if(m.complete&&m.naturalWidth){const q=Math.max(w/m.naturalWidth,h/m.naturalHeight);g.drawImage(m,(m.naturalWidth-w/q)/2,(m.naturalHeight-h/q)/2,w/q,h/q,x,y,w,h)}else{box(x,y,w,h,'#25365e');dot(x+w*.75,y+h*.25,7,'#ffd98a');poly([[x,y+h],[x+w*.4,y+h*.5],[x+w*.7,y+h*.8],[x+w,y+h*.6],[x+w,y+h]],'#e9eefc');text('+',x+w/2,y+h/2+8,24)}});
 /* พรม */
 [[175,30,'#8f2636'],[155,25,'#e6c58a'],[145,22,'#1f5a48'],[100,14,'#8f2636']].forEach(([a,b,col])=>oval(-10,235,a,b,col));
 /* เตาผิงอิฐ */
 box(-265,20,230,172,'#5e342a');for(let j=0;j<10;j++)for(let i=-1;i<6;i++){const x=Math.max(-263,-263+i*44+(j%2)*22),w=Math.min(-263+i*44+(j%2)*22+40,-37)-x;if(w>0)box(x,23+j*17,w,14,['#9a5542','#a96049','#8b4a3a','#b06c52'][(h3(i,j,4)*4)|0])}
 box(-280,4,260,14,'#f0dcb6');box(-274,18,248,8,'#b99a70');box(-285,190,270,10,'#8d8791');
 g.fillStyle='#cdb48c';g.beginPath();g.arc(-150,105,70,3.1416,0);g.rect(-220,105,140,85);g.fill();g.fillStyle='#140906';g.beginPath();g.arc(-150,108,60,3.1416,0);g.rect(-210,108,120,82);g.fill();
 glow(-150,160,120*f,'#ff8a2a99');for(const[col,m]of[['#e8471a',1],['#ff9a1f',.72],['#ffe27a',.42]])for(let i=0;i<8;i++){const x=-188+i*11,h=(34+h3(i,1,1)*42)*m*(calm?1:.8+.25*Math.sin(T*9+i*2)),lean=calm?0:Math.sin(T*6+i)*7;g.fillStyle=col;g.beginPath();g.moveTo(x-11,180);g.quadraticCurveTo(x-9,180-h*.5,x+lean,180-h);g.quadraticCurveTo(x+10,180-h*.4,x+11,180);g.fill()}
 line([[-198,186],[-108,174]],'#3b2014',11);line([[-192,174],[-102,186]],'#53301c',11);for(let i=0;i<16;i++){const u=(T*.5+h3(i,1,2))%1;dot(-180+h3(i,2,2)*60+Math.sin(u*9+i)*6,170-u*100,1.6*(1-u),'#ffc860')}
 for(let x=-208;x<-88;x+=17)box(x,160,2,30,'#111');box(-212,160,126,3,'#111');
 [['#d63b45',-245],['#2f8f5b',-215],['#d63b45',-80],['#2f8f5b',-55]].forEach(([c0,x])=>{box(x,24,16,38,c0);oval(x+13,62,16,10,c0);box(x-2,22,20,9,'#fff');for(let y=36;y<60;y+=10)box(x,y,16,3,'#ffffff77')});
 for(let i=0;i<120;i++){const x=-275+i*2.1,y=14+Math.abs(Math.sin(i/19))*14;line([[x,y],[x+h3(i,1,3)*14-7,y+h3(i,2,3)*16-6]],i%2?'#1c6b3e':'#2b8a4f',2);if(i%12==6)dot(x,y+3,4,i%24==6?'#ff5f6d':'#ffd36b')}
 dot(-235,-18,21,'#c99a45');dot(-235,-18,17,'#fff8e8');for(let i=0;i<12;i++)dot(-235+Math.cos(i*.524)*13,-18+Math.sin(i*.524)*13,1,'#333');const d=new Date();for(const[a,l]of[[(d.getHours()%12+d.getMinutes()/60)/12,8],[d.getMinutes()/60,13]])line([[-235,-18],[-235+Math.sin(a*6.283)*l,-18-Math.cos(a*6.283)*l]],'#222',2);
 for(let i=0;i<220;i++){const a=h3(i,1,7)*6.283,r=24+h3(i,2,7)*11,x=-160+Math.cos(a)*r,y=-52+Math.sin(a)*r;line([[x,y],[x-Math.sin(a)*9,y+Math.cos(a)*9]],i%2?'#1c6b3e':'#349a58',2);if(i%18==0)dot(x,y,3.5,'#e63b4a')}poly([[-160,-22],[-178,-8],[-160,-14],[-142,-8]],'#d63b45');
 xmasTree(T,oval);
 /* แมวนอนหน้าเตา */
 const br=calm?0:Math.sin(T*2);oval(-75,222,34,16+br,'#e8a35a');dot(-103,218,13,'#f0b26c');poly([[-115,212],[-112,198],[-104,208]],'#f0b26c');poly([[-100,207],[-92,199],[-91,213]],'#f0b26c');line([[-108,219],[-103,220]],'#4a2a18',1.5);line([[-99,220],[-94,219]],'#4a2a18',1.5);line([[-43,226],[-55,237],[-82,237]],'#d8904a',7);
 g.restore();
 const lit=ease((t-4.5)/1.8),cx=W/2-95*k,cy=H/2-32*k,on=ease((t-1)/2.5);
 if(lit<1){g.globalAlpha=1-lit;const R0=(20+on*230)*k*f,v=g.createRadialGradient(cx,cy,0,cx,cy,R0);v.addColorStop(0,`rgba(0,0,0,${1-on*.9})`);v.addColorStop(1,'#000');box(0,0,W,H,v);g.globalAlpha=1}
 box(cx-8*k,cy+6*k,16*k,30*k,'#f4ead2');if(t>1){const h=(6+on*22)*k*f;glow(cx,cy-h/3,45*k*on*f,'#ffb03a99');g.fillStyle='#ffc44d';g.beginPath();g.ellipse(cx,cy+4*k-h/2,h*.28,h/2,0,0,TAU);g.fill();dot(cx,cy,3*k,'#fff')}
 if(t>6.5&&!gt)$('msg').textContent='กดที่ต้นคริสต์มาส (กดกรอบรูปเพื่อใส่รูป)';
 if(gt)gift(Math.max(0,now-gt)/1000,k)}
const back=v=>{v=clamp(v)-1;return 1+v*v*(2.7*v+1.7)};
function heart(x,y,r,col){g.fillStyle=col;g.beginPath();g.moveTo(x,y+r);g.bezierCurveTo(x-r*2,y-r*.3,x-r*.6,y-r*1.5,x,y-r*.4);g.bezierCurveTo(x+r*.6,y-r*1.5,x+r*2,y-r*.3,x,y+r);g.fill()}
function party(t,x,y){if(t<0)return;for(let i=0;i<110;i++){const a=h3(i,1,41)*6.283,v=90+h3(i,2,41)*260,u=(t+h3(i,3,41)*.3)%3.2,px=x+Math.cos(a)*v*(1-Math.exp(-u*1.6)),py=y+Math.sin(a)*v*(1-Math.exp(-u*1.6))+u*u*45,col=['#ff5f6d','#ffd36b','#7fd4ff','#7dff9a','#ff8fc7'][i%5];
 g.globalAlpha=clamp(3.2-u);if(i%4==0)heart(px,py,6,col);else if(i%4==1)text('★',px,py,14,col);else{g.save();g.translate(px,py);g.rotate(u*6+i);box(-4,-2,8,4*Math.abs(Math.sin(u*8+i))+1,col);g.restore()}}g.globalAlpha=1}
function present(x,y,z,sx,sy,lid,t,face,floor=y){g.save();const air=clamp((floor-y)/(150*z));g.fillStyle=`rgba(0,0,0,${.42-air*.28})`;g.beginPath();g.ellipse(x,floor+2*z,(70-air*22)*z,(10-air*3)*z,0,0,TAU);g.fill();
 g.translate(x,y);g.scale(z*sx,z*sy);
 const grad=(a,b,cols)=>{const k=g.createLinearGradient(a,0,b,0);cols.forEach((c,i)=>k.addColorStop(i/(cols.length-1),c));return k},rr=(a,b,w,h,r,col)=>{g.fillStyle=col;g.beginPath();g.roundRect(a,b,w,h,r);g.fill()};
 const red=['#e8505c','#d2333f','#8f1c2b'],gold=['#b98528','#ffe9a3','#e8b64a','#9c6b1c'];
 rr(-55,-80,110,80,[2,2,7,7],grad(-55,55,red));
 for(let i=0;i<20;i++){const a=-44+(i%5)*22,b=-66+(i/5|0)*18;line([[a-3,b],[a+3,b]],'#ffffff45',1.2);line([[a,b-3],[a,b+3]],'#ffffff45',1.2)}
 rr(-55,-80,110,11,0,'#0004');rr(-55,-7,110,7,[0,0,7,7],'#0003');rr(-11,-80,22,80,0,grad(-11,11,gold));line([[-7,-80],[-7,0]],'#fff8',1);
 if(face){const blink=(t%2.4)<.12;for(const d of[-1,1]){if(blink)line([[d*29-7,-43],[d*29+7,-43]],'#2a1016',3);else{dot(d*29,-44,8,'#2a1016');dot(d*29-2.5,-47,3,'#fff');dot(d*29+2.5,-41,1.4,'#fff')}g.fillStyle='#ffb0c077';g.beginPath();g.ellipse(d*40,-28,8,4.5,0,0,TAU);g.fill()}g.strokeStyle='#2a1016';g.lineWidth=2.6;g.lineCap='round';g.beginPath();g.arc(0,-31,7,.25,2.89);g.stroke()}
 g.translate(lid*90,-80-lid*130);g.rotate(lid*5);rr(-64,-20,128,23,5,grad(-64,64,['#f06a72','#dc3b48','#a32332']));rr(-64,-20,128,4,3,'#ffffff55');rr(-12,-20,24,23,0,grad(-12,12,gold));
 for(const d of[-1,1]){const wob=Math.sin(t*5+d)*1.5;g.save();g.scale(d,1);g.fillStyle=grad(0,44,['#9c6b1c','#ffe9a3','#e0ac3e']);
  g.beginPath();g.moveTo(4,-22);g.lineTo(26,-18);g.lineTo(34,-4);g.lineTo(26,-7);g.lineTo(20,0);g.lineTo(6,-18);g.fill();
  g.beginPath();g.moveTo(2,-24);g.bezierCurveTo(12,-52+wob,48,-48+wob,42,-30+wob);g.bezierCurveTo(38,-18,14,-18,2,-22);g.fill();
  g.fillStyle='#8a5a14aa';g.beginPath();g.moveTo(7,-25);g.bezierCurveTo(16,-40+wob,34,-40+wob,31,-31+wob);g.bezierCurveTo(28,-25,16,-24,7,-24);g.fill();g.restore()}
 rr(-9,-32,18,14,6,grad(-9,9,gold));g.restore()}
function envelope(x,y,w,open){const h=w*.64;box(x-w/2,y-h/2,w,h,'#c9ae80');if(open>.5)poly([[x-w/2,y-h/2],[x,y-h/2-h*.55*(open*2-1)],[x+w/2,y-h/2]],'#d8c095')}
function envFront(x,y,w,open){const h=w*.64;poly([[x-w/2,y-h/2],[x,y+h*.08],[x+w/2,y-h/2],[x+w/2,y+h/2],[x-w/2,y+h/2]],'#f3e2bd');line([[x-w/2,y+h/2],[x,y-h*.02],[x+w/2,y+h/2]],'#c9ae80',2);
 if(open<.5){poly([[x-w/2,y-h/2],[x,y-h/2+h*.62*(1-open*2)],[x+w/2,y-h/2]],'#ead3a6');if(!open){dot(x,y+h*.1,w*.09,'#b3202e');heart(x,y+h*.1,w*.035,'#ffd9dd')}}}
function gift(t,k){const U=Math.min(1.3,Math.min(W,H)/420),cx=W/2,cy=H/2,say=v=>$('msg').textContent=v;
 box(0,0,W,H,`rgba(5,3,14,${.78*(gs?1:clamp(t-1.6))})`);
 if(gs==0){const floor=cy+185*k,z0=k*.7,at=v=>cx+v*k,T=performance.now()/1000;
  const oval=(x,y,a,b,col)=>{g.fillStyle=col;g.beginPath();g.ellipse(x,y,a,b,0,0,TAU);g.fill()};
  let x,y=floor,z=z0,q=0,fl=floor;
  if(t<1){x=at(150+115*ease(t));say('เอ๊ะ… มีใครแอบอยู่')}
  else if(t<2.8){const u=(t-1)/.6,n=u|0,f=u-n;fl=floor+(n+ease(f))*12*k;x=at(265-(n+ease(f))*185/3);y=fl-Math.sin(f*3.1416)*55*k;q=Math.cos(f*6.283)*.14;say('ดึ๋ง… ดึ๋ง…')}
  else{const u=ease(t-2.8),x0=at(80),y0=floor+36*k;x=x0+(cx-x0)*u;fl=y0+(cy+90*U-y0)*u;y=fl-Math.sin(u*3.1416)*180*k;z=z0+(1.5*U-z0)*back(u);
   if(u==1){const bb=Math.abs(Math.sin((t-3.8)*3.5));y-=bb*22;q=.12*(1-bb*3>0?1-bb*3:0);say('กดที่น้องกล่องเลย!')}else say('ฮึบ!')}
  present(x,y,z,1+q,1-q,0,t,true,fl);
  /* ช่วงแอบ: วาดต้นไม้จริงทับอีกรอบ กล่องจึงโผล่ออกมาจากหลังต้น */
  if(t<1){g.save();g.translate(cx,cy);g.scale(k,k);xmasTree(T,oval);g.restore()}}
 else if(gs==1){const shake=t<1.3?Math.sin(t*45)*t*.12:0,pop=ease((t-1.3)/.5),up=back((t-2)/1.4),by=cy+90*U+ease((t-2.8))*H*.16;
  if(pop){g.save();g.translate(cx,by-80*U);g.rotate(t*.4);for(let i=0;i<14;i++){g.rotate(6.283/14);poly([[0,0],[-28*U,-S],[28*U,-S]],`rgba(255,225,140,${.13*pop})`)}g.restore();glow(cx,by-90*U,200*U*pop,'#fff0b0aa')}
  g.save();g.translate(cx,by);g.rotate(shake);present(0,0,1.5*U,1+shake*.3,1-shake*.3,pop,t,t<1.3);g.restore();
  if(t>2){const ey=by-90*U-up*130*U+Math.sin(t*3)*6;envelope(cx,ey,200*U,0);envFront(cx,ey,200*U,0);for(let i=0;i<8;i++){const a=t*1.5+i*.785;text('★',cx+Math.cos(a)*135*U,ey+Math.sin(a)*90*U,14,'#ffe27a')}}
  party(t-1.3,cx,by-90*U);say(t<1.3?'กำลังจะเปิดแล้ว…':t>3.5?'กดเปิดซองจดหมาย':'')}
 else{const open=ease(t/1),out=ease((t-1)/1.2),big=ease((t-2.2)/.9),pw=Math.min(W*.9,390),ph=Math.min(H*.76,pw*1.4),ey=cy+90*U+out*40+big*H;
  envelope(cx,ey,240*U,open);
  const w=200*U+(pw-200*U)*big,h=130*U+(ph-130*U)*big,py=(ey-out*170*U)*(1-big)+(cy-10)*big;
  if(open==1){g.save();g.translate(cx,py);g.rotate(Math.sin(t*1.5)*.012);g.shadowColor='#ffd98a';g.shadowBlur=30;box(-w/2,-h/2,w,h,'#fff8e8');g.shadowBlur=0;
   g.strokeStyle='#b3202e';g.lineWidth=2;g.strokeRect(-w/2+9,-h/2+9,w-18,h-18);g.strokeStyle='#2f8f5b';g.lineWidth=1;g.strokeRect(-w/2+14,-h/2+14,w-28,h-28);
   for(const a of[-1,1])for(const b of[-1,1]){const x=a*(w/2-14),y=b*(h/2-14);for(let i=-2;i<3;i++)line([[x,y],[x-a*26*Math.cos(i*.3+.8),y-b*26*Math.sin(i*.3+.8)]],'#2f8f5b',2);dot(x,y,5,'#d63b45')}
   if(big==1){let n=Math.floor((t-3.1)*28);const lh=h*.82/LETTER.length,fs=Math.min(lh*.58,w/24);LETTER.forEach((l,i)=>{const a=Array.from(l);if(n>0)text(a.slice(0,n).join(''),0,-h*.4+lh*(i+.7),i?fs:fs*1.25,i>1&&i<LETTER.length-1?'#4a2a20':'#b3202e');n-=a.length});
    if(n>0){for(const d of[-1,1])heart(d*w*.3,h*.33,9+Math.sin(t*6)*2,'#e0475a');say('กดอีกครั้งเพื่อเก็บจดหมาย');if($('next').hidden){$('next').textContent='เริ่มใหม่';$('next').hidden=false}}else say('')}
   g.restore()}
  if(big<1)envFront(cx,ey,240*U,open);
  party(t-3,cx,cy-ph*.3);for(let i=0;i<22;i++){const y=H-((t*(30+i%5*12)+h3(i,1,51)*H)%(H+40));g.globalAlpha=.7*big;heart(h3(i,2,51)*W+Math.sin(t+i)*14,y,4+i%4*2,i%2?'#ff8fa3':'#ffd36b')}g.globalAlpha=1}}
function openGift(){const now=performance.now(),a=(now-gt)/1000;
 if(!gt){gt=now;gs=0;$('card').hidden=$('next').hidden=true}
 else if((gs==0&&a>3.8)||(gs==1&&a>3.5)){gs++;gt=now}
 else if(gs==2&&a>3.1){const end=3.2+LETTER.join('').length/28;if(a<end)gt=now-end*1000;else{gt=0;$('next').textContent='เริ่มใหม่';$('next').hidden=false}}}
c.onclick=e=>{if(scene!='room'||(performance.now()-t0)/1000<6.5)return;if(gt){openGift();return}const k=Math.min(W/600,H/640),x=(e.clientX-W/2)/k,y=(e.clientY-H/2)/k;
 const i=frames.findIndex(([a,b,w,h])=>x>a&&x<a+w&&y>b&&y<b+h);
 if(i>=0){const f=document.createElement('input');f.type='file';f.accept='image/*';f.onchange=()=>{const m=new Image(),u=URL.createObjectURL(f.files[0]);m.onload=()=>{const q=Math.min(1,500/Math.max(m.width,m.height)),e2=canvas(m.width*q,m.height*q);e2.getContext('2d').drawImage(m,0,0,e2.width,e2.height);const d=e2.toDataURL('image/jpeg',.8);pics[i].src=d;try{localStorage.setItem('kimFrame'+i,d)}catch(e){}URL.revokeObjectURL(u)};m.src=u};f.click()}
 else if(x>50&&x<250&&y>-100&&y<195)openGift()};
function toEarth(){spin0=1.75+((performance.now()-t0)/1000-22)*.3;go('zoom')}

/* ===== ลูกเล่นเพิ่มมิติ ===== */
const bursts=[];c.addEventListener('pointerdown',e=>{if(scene=='tree'||scene=='crab')bursts.push({x:e.clientX,y:e.clientY,t:performance.now()})});
const add=()=>g.globalCompositeOperation='lighter',norm=()=>g.globalCompositeOperation='source-over';
function fxBursts(now){g.save();g.setTransform(1,0,0,1,0,0);const d=Math.min(devicePixelRatio,2);g.scale(d,d);
 for(const b of bursts){const u=Math.max(0,(now-b.t)/1000);if(u>1.2)continue;g.globalAlpha=1-u/1.2;g.strokeStyle='#bfe0ff';g.lineWidth=1.5;g.beginPath();g.arc(b.x,b.y,u*70,0,TAU);g.stroke();for(let i=0;i<18;i++){const a=i*.349+h3(i,1,61),v=u*(50+h3(i,2,61)*90);dot(b.x+Math.cos(a)*v,b.y+Math.sin(a)*v,2,i%2?'#ffd98a':'#fff')}}
 if(bursts.length>12)bursts.shift();g.restore()}
function fxShoot(t,x0,y0,w,h){for(let n=0;n<3;n++){const p=(t+n*1.7)/3.8,i=p|0,u=(p-i)*4;if(u>1)continue;const x=x0+h3(i,n,71)*w+u*w*.3,y=y0+h3(i,n,72)*h*.6+u*h*.15,k=g.createLinearGradient(x-70,y-35,x,y);k.addColorStop(0,'transparent');k.addColorStop(1,'#fff');g.strokeStyle=k;g.lineWidth=2;g.beginPath();g.moveTo(x-70,y-35);g.lineTo(x,y);g.stroke()}}
/* หลุมดำ: ลำเจ็ตพลังงาน และก้อนก๊าซร้อนโคจร */
function fxJets(now,pull){g.save();g.rotate(-.12+mx*.0025);add();for(const d of[-1,1]){const L=S*(.55+Math.sin(now/300)*.02),k=g.createLinearGradient(0,0,0,d*L);k.addColorStop(0,'#cfe4ffcc');k.addColorStop(.4,'#6a7bff55');k.addColorStop(1,'transparent');g.fillStyle=k;
 for(const w of[.05,.018]){g.beginPath();g.moveTo(-S*.008,0);g.lineTo(-S*w,d*L);g.lineTo(S*w,d*L);g.lineTo(S*.008,0);g.fill()}
 for(let i=0;i<40;i++){const u=(h3(i,d+2,81)+now/1400*(1+pull))%1;g.globalAlpha=1-u;dot(Math.sin(u*14+i)*S*.035*u,d*u*L,1.5,'#dbe8ff')}g.globalAlpha=1}norm();g.restore()}
function fxSpots(now,front,pull){g.save();g.rotate(-.12+mx*.0025);add();for(let i=0;i<9;i++){const r=S*(.19+h3(i,1,82)*.2),sp=(1+pull*3)*.9/Math.pow(r/S*4,1.5),a=now/1000*sp+i*2.4;for(let j=0;j<10;j++){const q=a-j*.07;if((Math.sin(q)>0)!=front)continue;g.globalAlpha=(1-j/10)*.8;const x=Math.cos(q)*r,y=Math.sin(q)*r*.27;if(j)dot(x,y,3*(1-j/10),'#ffb866');else glow(x,y,11,'#fff0c8')}}g.globalAlpha=1;norm();g.restore()}
/* เนบิวลาต้นคริสต์มาส: เมฆหลายชั้น และริบบิ้นดาววนรอบต้นแบบ 3 มิติ */
function fxTreeBack(t,k){add();g.globalAlpha=.3;g.save();g.rotate(t*.015);img(get('neb'),-mx*1.6,-my*1.6,k*.85);g.restore();g.globalAlpha=1;fxRibbon(t,k,false);norm()}
function fxRibbon(t,k,front){for(let i=0;i<260;i++){const h=i/260,a=h*26+t*.7,z=Math.sin(a);if((z>0)!=front)continue;const r=(.05+h*.37)*k;g.globalAlpha=.35+.55*(z+1)/2;dot(Math.cos(a)*r,(h*.9-.45)*k+z*r*.18,1.2+(z+1)*.9,i%9?'#ffe6a8':'#8fe8ff')}g.globalAlpha=1}
function fxTreeFront(t,k){add();fxRibbon(t,k,true);g.globalAlpha=.16;img(get('neb'),mx*2.5+k*.35,my*2.5+k*.3,k*.45);img(get('neb'),mx*2.5-k*.4,my*2.5+k*.05,k*.3);g.globalAlpha=1;fxShoot(t,-W/2,-H/2,W,H);norm()}
/* กลุ่มดาว: ฝุ่นดาวหลายระยะ โครงรูปปู และดาวเคราะห์บริวาร */
function fxDeep(t){add();g.globalAlpha=.22;img(get('neb'),W*.25+mx*.8-cam.x*.1,H*.3+my*.8-cam.y*.1,S*.45);img(get('neb'),W*.8+mx*1.7-cam.x*.25,H*.72+my*1.7-cam.y*.25,S*.4);
 for(let l=1;l<=3;l++)for(let i=0;i<50;i++){const x=((h3(i,l,91)*W+mx*l*2.5-cam.x*l*.15)%W+W)%W,y=((h3(i,l,92)*H+my*l*2.5-cam.y*l*.15)%H+H)%H;g.globalAlpha=.2+l*.18;dot(x,y,l*.55,'#dbe6ff')}g.globalAlpha=1;fxShoot(t,0,0,W,H);norm()}
function fxCrab(t){const a=ease((t-7.8)/2);if(!a)return;const u=S*.36,v=S*.34;g.save();g.globalAlpha=a*(.2+.06*Math.sin(t*1.5));g.strokeStyle='#ff9a8a';g.lineWidth=2/cam.z;g.shadowColor='#ff6a6a';g.shadowBlur=12;
 const q=(p)=>{g.beginPath();g.moveTo(p[0]*u,p[1]*v);g.quadraticCurveTo(p[2]*u,p[3]*v,p[4]*u,p[5]*v);g.stroke()};
 g.beginPath();g.ellipse(0,v*.15,u*.5,v*.42,0,0,TAU);g.stroke();
 for(const d of[-1,1]){const w=Math.sin(t*2+d)*.04;q([d*.3,-.2,d*.8,-.4,d*.55,-.75]);q([d*.55,-.75,d*.75,-1.15,d*(.28+w),-1.08]);q([d*.55,-.75,d*.2,-.75,d*(.25+w),-.98]);
  for(let i=0;i<3;i++)q([d*.48,.1+i*.14,d*(.95-i*.05),.05+i*.25,d*(.9-i*.12),.45+i*.25+w]);dot(d*u*.12,-v*.32,5/cam.z,'#ffd0c0')}g.restore()}
function fxOrbit(t){const i=sel>=0?sel:hov;if(i<0)return;const p=pos(stars[i]);for(let n=0;n<3;n++){const r=20+n*11,a=t*(1.6-n*.4)+n*2;g.strokeStyle='#ffffff33';g.lineWidth=1/cam.z;g.beginPath();g.ellipse(p.x,p.y,r,r*.35,-.3,0,TAU);g.stroke();
 const x=Math.cos(a)*r,y=Math.sin(a)*r*.35,X=p.x+x*.955+y*.296,Y=p.y-x*.296+y*.955;if(Math.sin(a)>0||Math.abs(x)>9)dot(X,Y,(2+n*.5)*(1+Math.sin(a)*.3),['#7fd4ff','#d9a06a','#b7f0c0'][n])}}
/* แผนที่: เมฆลอยพร้อมเงา เครื่องบิน เข็มทิศ และกรอบมองจากอวกาศ */
const cloudTex=col=>pix(256,256,(i,j)=>{const x=i/128-1,y=j/128-1,n=fbm(i/38,j/38,95);return[...col,255*clamp((n-.46)*3.5)*clamp(1-x*x-y*y)]});
make.cl=()=>cloudTex([255,255,255]);make.cs=()=>cloudTex([0,15,35]);
function fxMap(t){if(t<5.5||t>18.5)return;const a=clamp(t-5.5),burst=Math.max(0,1-Math.abs(t-9),1-Math.abs(t-12));
 g.save();for(let i=0;i<7;i++){const r=S*(.2+h3(i,1,96)*.25)*(1+burst*1.5),x=((h3(i,2,96)*W+t*(14+i*5))%(W+r*2))-r+mx*2,y=h3(i,3,96)*H+my*2;g.globalAlpha=a*.22;img(get('cs'),x+28,y+42,r);g.globalAlpha=a*(.35+burst*.5);img(get('cl'),x,y,r)}
 const px=(t-5.5)/12*(W+200)-100,py=H*.72-(t-5.5)*H*.035;g.globalAlpha=a*.9;line([[px-90,py+22],[px-12,py+3]],'#ffffff66',2);poly([[px+14,py-3],[px-12,py-6],[px-8,py+9]],'#fff');poly([[px,py-2],[px-10,py-18],[px-6,py]],'#dfe8ff');poly([[px,py+1],[px-4,py+17],[px-7,py+2]],'#dfe8ff');
 const v=g.createRadialGradient(W/2,H/2,S*.35,W/2,H/2,Math.max(W,H)*.75);v.addColorStop(0,'transparent');v.addColorStop(1,'#020a18dd');g.globalAlpha=a;box(0,0,W,H,v);
 const cx=W-46,cy=70;g.strokeStyle='#ffe7a8';g.lineWidth=1.5;g.beginPath();g.arc(cx,cy,26,0,TAU);g.stroke();poly([[cx,cy-23],[cx+6,cy],[cx-6,cy]],'#ff6a6a');poly([[cx,cy+23],[cx+6,cy],[cx-6,cy]],'#eef');text('N',cx,cy-31,12,'#ffe7a8');
 for(const[x,y,dx,dy]of[[14,14,1,1],[W-14,14,-1,1],[14,H-14,1,-1],[W-14,H-14,-1,-1]])line([[x+dx*30,y],[x,y],[x,y+dy*30]],'#ffe7a8aa',2);g.restore()}
/* ต้นคริสต์มาสในห้อง: รถไฟวนรอบ ริบบิ้นไฟ 3 มิติ แสงเงา และละอองวิบวับ */
function fxTrain(T,front){for(let i=0;i<4;i++){const a=T*.8-i*.27,z=Math.sin(a);if((z>0)!=front)continue;const x=150+Math.cos(a)*135,y=200+z*22,s=.85+z*.15;box(x-13*s,y-13*s,26*s,15*s,i?['#3f6fd1','#2f8f5b','#e8b64a'][i-1]:'#c92f3c');box(x-7*s,y-10*s,6*s,6*s,'#fff3b0');dot(x-7*s,y+3*s,4*s,'#222');dot(x+7*s,y+3*s,4*s,'#222');
 if(!i){box(x+2*s,y-22*s,6*s,9*s,'#222');for(let j=1;j<4;j++){const u=(T+j/3)%1;g.globalAlpha=1-u;dot(x+5-u*14,y-24-u*22,3+u*5,'#fff8');g.globalAlpha=1}}}}
function fxXback(T){g.strokeStyle='#d9b48788';g.lineWidth=3;g.beginPath();g.ellipse(150,204,135,22,0,0,TAU);g.stroke();glow(150,40,190,'#ffcf7033');fxTrain(T,false)}
function xfront(T){for(const[y,h,w]of[[175,115,110],[125,100,94],[72,90,78],[20,95,58]]){poly([[150,y-h],[150+w,y],[150+w*.25,y]],'#00140a44');line([[150,y-h],[150-w,y]],'#9be8a855',2)}
 for(let i=0;i<150;i++){const h=i/150,a=h*24+T*.9,z=Math.sin(a);if(z<0)continue;const x=150+Math.cos(a)*(8+h*102),y=-68+h*236+z*7,col=['#fff1a8','#ff9fb0','#9fe0ff'][(i/5|0)%3];if(i%5==0)glow(x,y,10,col+'99');dot(x,y,1.2+z*1.6,col)}
 for(let i=0;i<14;i++){const y=-25+h3(i,1,97)*180,x=150+(h3(i,2,97)*2-1)*(y+70)*.34,s=Math.sin(T*2+i)*2.5,col=['#d63b45','#e8b64a','#3f6fd1','#c252a0'][i%4];line([[x,y-12],[x+s,y]],'#e8d9a0',1);dot(x+s,y+6,7,col);dot(x+s-2.5,y+3.5,2.2,'#fffc')}
 glow(150,-78,34+Math.sin(T*3)*8,'#fff3b0aa');spikes(150,-78,44+Math.sin(T*3)*10,'#fff3b0bb');
 for(let i=0;i<34;i++){const u=(T*.12+h3(i,1,98))%1;g.globalAlpha=Math.sin(u*3.1416);text('✦',150+(h3(i,2,98)*2-1)*135+Math.sin(T+i)*8,190-u*290,7+h3(i,3,98)*8,'#ffe9a8')}g.globalAlpha=1;fxTrain(T,true)}
function frame(now){const t=Math.max(0,(now-t0)/1000);mx+=(tx-mx)*.06;my+=(ty-my)*.06;
 g.fillStyle=scene=='warp'?'rgba(3,4,12,.35)':'#03040c';g.fillRect(0,0,W,H);g.save();
 if(scene=='hole'||scene=='suck'){
  const pull=scene=='suck'?t:0,zoom=1+Math.max(0,pull-2)**3*3,sh=pull>1&&!matchMedia('(prefers-reduced-motion:reduce)').matches?Math.min(pull-1,2)*7:0;
  sky(.5);g.translate(W/2+(R()-.5)*sh+mx*.3,H/2+(R()-.5)*sh+my*.3);g.scale(zoom,zoom);
  glow(0,0,S*.6,'#ff8a3d33');
  const spin=calm?0:now/1000*(1+pull*2),D=get('disk'),Hl=get('halo');
  const disk=(from,A)=>{g.save();g.rotate(-.12+mx*.0025);g.beginPath();g.rect(-S,from,S*2,S);g.clip();g.scale(1,.27);g.rotate(spin*.35);g.globalAlpha=A;img(D,0,0,S*.62);g.globalCompositeOperation='lighter';g.rotate(spin*.2);g.globalAlpha=A*.45;img(D,0,0,S*.56);g.restore()};
  const halo=(from,sy,A)=>{g.save();g.rotate(-.12+mx*.0025);g.beginPath();g.rect(-S,from,S*2,S);g.clip();g.scale(1,sy);g.rotate(spin*.3);g.globalAlpha=A;img(Hl,0,0,S*.29);g.restore()};
  g.strokeStyle='#cfd8ff';for(let i=0;i<18;i++){const r=S*(.3+h3(i,2,3)*.22),a0=h3(i,4,5)*6.28+spin*.03;g.globalAlpha=.1+h3(i,6,7)*.3;g.lineWidth=1;g.beginPath();g.arc(0,0,r,a0,a0+.08+h3(i,8,9)*.4);g.stroke()}g.globalAlpha=1;
  fxJets(now,pull);halo(-S,1,1);halo(0,.72,.55);disk(-S,1);
  fxSpots(now,false,pull);dot(0,0,S*.14,'#000');
  g.shadowColor='#ff9a45';g.shadowBlur=25;for(const[r,w,col]of[[.143,3,'#fff1d6'],[.149,1,'#ffb060'],[.156,.6,'#ff8a3d88']]){g.strokeStyle=col;g.lineWidth=w;g.beginPath();g.arc(0,0,S*r,0,TAU);g.stroke()}g.shadowBlur=0;
  disk(0,1);fxSpots(now,true,pull);
  g.globalCompositeOperation='lighter';glow(-S*.26,S*.03,S*.2,'#ffb06040');
  for(const p of dust){p.a+=.004*p.v/p.r*(1+pull*3);p.r-=pull*.0022*p.v;if(p.r<.16)p.r=pull>2?.16:.25+R()*.4;
   const x=Math.cos(p.a)*p.r*S,y=Math.sin(p.a)*p.r*S*.27;if(y<0&&Math.hypot(x,y)<S*.15)continue;
   g.strokeStyle=p.r<.28?'#ffe2ae':p.r<.45?'#ff9a45':'#9a6bff';g.lineWidth=p.s*.8;g.beginPath();g.ellipse(0,0,p.r*S,p.r*S*.27,-.12,p.a-.07-pull*.08,p.a);g.stroke()}
  g.globalCompositeOperation='source-over';
  if(pull>3.3){go('warp');for(const p of dust)p.r=.16+R()**2*.55}
 }else if(scene=='warp'){
  for(const p of warp){const z0=p.z;p.z-=.006+Math.min(t,2)*.01;if(p.z<.03){p.z=1;p.x=R()*2-1;p.y=R()*2-1;continue}
   g.strokeStyle=p.x>0?'#bcd4ff':'#d9c2ff';g.lineWidth=(1-p.z)*3;g.beginPath();g.moveTo(W/2+p.x/z0*W*.2,H/2+p.y/z0*H*.2);g.lineTo(W/2+p.x/p.z*W*.2,H/2+p.y/p.z*H*.2);g.stroke()}
  if(t>3.2){g.globalAlpha=Math.min((t-3.2)*2,1);g.fillStyle='#fff';g.fillRect(0,0,W,H)}
  if(t>3.8)go('tree')
 }else if(scene=='tree'){
  sky(.4);const k=(.6+.4*Math.min(t/3,1))*S*.95;g.translate(W/2+mx,H/2+my+Math.sin(t)*8);
  img(get('tnb'),0,0,k*.65);glow(-k*.2,k*.15,k*.6,'#6a2a8a33');glow(k*.2,-k*.05,k*.5,'#14808055');glow(0,k*.2,k*.45,'#2bbf7033');
  fxTreeBack(t,k);
  for(const p of tree){g.globalAlpha=.6+.4*Math.sin(t*2+p.p);dot(p.x*k,p.y*k,p.s,p.c)}
  for(let i=0;i<26;i++){const p=tree[i*41+7],x=p.x*k,y=p.y*k,w=.75+.25*Math.sin(t*1.7+i),col=i%4?'#bfe0ff':'#ffd9a8';g.globalAlpha=w;glow(x,y,13,col+'88');spikes(x,y,7+w*7,col+'aa');dot(x,y,2.2,'#fff')}
  g.globalAlpha=1;glow(0,-k*.47,k*.11,'#fff3b0');spikes(0,-k*.47,k*.09,'#fff3b0aa');dot(0,-k*.47,4,'#fff');fxTreeFront(t,k);fxBursts(now);
  if(t<1){g.setTransform(1,0,0,1,0,0);g.globalAlpha=1-t;g.fillStyle='#fff';g.fillRect(0,0,c.width,c.height)}
 }else if(scene=='zoom'){zoomScene(t)
 }else if(scene=='room'){room(t,now)
 }else if(scene=='count'){
  if(!calm&&t<7)g.translate((R()-.5)*9,(R()-.5)*9);
  const w=t>1&&t<3?['READY.....',1]:t>3.2&&t<5?['SET......',3.2]:t>5.2&&t<7?['GO...',5.2]:null;
  if(w){g.fillStyle='#fff';g.textAlign='center';g.font=`500 ${S*.13}px Mitr,sans-serif`;g.fillText(w[0].slice(0,Math.ceil((t-w[1])/.12)),W/2,H/2)}
  if(t>7){g.globalAlpha=Math.min((t-7)/2,1);g.fillStyle='#fff';g.fillRect(-9,-9,W+18,H+18)}
  if(t>9.2)go('trip')
 }else if(scene=='trip'){
  sky(.3);g.strokeStyle='#bcd4ff66';g.lineWidth=1;const v=t<17?.008:.0005;
  for(const p of warp){const z=p.z;p.z-=v;if(p.z<.05){p.z=1;continue}g.beginPath();g.moveTo(W/2+p.x/z*W*.2,H/2+p.y/z*H*.2);g.lineTo(W/2+p.x/p.z*W*.2,H/2+p.y/p.z*H*.2);g.stroke()}
  const say=x=>$('msg').textContent=x;g.translate(W/2+mx,H/2+my);
  if(t<5){say('จากวันแรกที่เราพบกัน ผ่านความทรงจำของเรา');stars.forEach((s,i)=>{const u=t-i*.8;if(u>0&&u<1.8){const k=u*u,x=(i%2?1:-1)*k*S*.2,y=(i-2)*k*S*.07;glow(x,y,10+k*40,s.col);g.fillStyle='#fff';g.textAlign='center';g.font='300 15px Mitr,sans-serif';g.fillText(s.n,x,y)}})}
  else if(t<8){say('ผ่านเนบิวลา');const u=(t-5)/3;g.globalAlpha=Math.sin(u*Math.PI);const e=get('neb');img(e,0,0,S*(.6+u*.8));g.globalCompositeOperation='lighter';g.rotate(.9+u*.25);img(e,S*u*.3,0,S*(.25+u*u*1.7))}
  else if(t<11){say('ผ่านกาแล็กซี');const u=(t-8)/3;g.globalAlpha=Math.sin(u*Math.PI);g.rotate(-.35);g.scale(1,.55);g.rotate(t*.25);img(get('gal'),0,0,S*(.25+u*u*1.6))}
  else if(t<18.5){const q=(t-11)/1.5,i=Math.floor(q),u=q-i;say('ผ่าน'+['ดาวเนปจูน','ดาวยูเรนัส','ดาวเสาร์','ดาวพฤหัสบดี','ดาวอังคาร'][i]);
   const r=S*.03+u*u*u*S*.3*[.8,.8,1.1,1.5,.7][i],x=(i%2?1:-1)*u*u*W*.6;if(i==2)rings(x,r,Math.PI);glow(x,0,r*1.25,['#4a7fff55','#9ff0ff55','#ffe0a033','#ffc09033','#ff7a4a44'][i]);img(get('p'+i),x,0,r);if(i==2)rings(x,r,0)}
  else{say('จนมาถึงโลก… คิม และ ไอรีน');const r=S*.34*Math.min(1,.08+(t-18.5)/4),a=t*.15;
   if(Math.sin(a)<0)img(get('p5'),Math.cos(a)*r*1.7,Math.sin(a)*r*.5,r*.14);
   glow(0,0,r*1.3,'#4a9dffaa');img(get('earth')(1.75+(t-22)*.3),0,0,r);
   if(Math.sin(a)>=0)img(get('p5'),Math.cos(a)*r*1.7,Math.sin(a)*r*.5,r*.14);
   text('EARTH-071169',0,r+36,Math.max(16,S*.045));if(t>22&&$('next').hidden){say('กดที่โลก');$('next').textContent='เริ่มใหม่';$('next').hidden=false}}
  if(t<1){g.setTransform(1,0,0,1,0,0);g.globalAlpha=1-t;g.fillStyle='#fff';g.fillRect(0,0,c.width,c.height)}
 }else{
  const focus=sel>=0?sel:hov;let f=focus<0?{x:0,y:0,z:1}:{...pos(stars[focus]),z:sel>=0?3:2.6};
  if(sel>=0)f.y+=H*.22/f.z*-1;
  if(t<7.6){const step=(t-1)/1.6,i=Math.max(0,Math.min(3,Math.floor(step))),q=Math.max(0,Math.min(1,step-i)),A=pos(stars[lines[i][0]]),B=pos(stars[lines[i][1]]);f={x:A.x+(B.x-A.x)*q,y:A.y+(B.y-A.y)*q,z:2.6}}
  for(const a of['x','y','z'])cam[a]+=(f[a]-cam[a])*.05;
  sky(1);fxDeep(t);g.translate(W/2+mx,H/2+my);g.scale(cam.z,cam.z);g.translate(-cam.x,-cam.y);
  img(get('sky2'),0,0,S*.75);fxCrab(t);
  for(let i=0;i<260;i++){const n=i<120,r=h3(i,1,9)**(n?1.5:.6),a=h3(i,2,9)*6.283,s0=stars[i%5],c0=n?{x:S*.04,y:-S*.02}:pos(s0),R0=S*(n?.075:.11);g.globalAlpha=.35+.45*Math.abs(Math.sin(t*1.3+i));dot(c0.x+Math.cos(a)*r*R0,c0.y+Math.sin(a)*r*R0,(.4+h3(i,3,9)**4*1.8)/Math.sqrt(cam.z),n?(i%5?'#cfe0ff':'#ffd9a0'):s0.col)}
  g.globalAlpha=1;
  g.strokeStyle='#8fa4ff99';g.lineWidth=1.5/cam.z;
  lines.forEach(([a,b],i)=>{const q=Math.min(Math.max(t-1-i*1.6,0)/1.6,1);if(!q)return;const A=pos(stars[a]),B=pos(stars[b]);g.beginPath();g.moveTo(A.x,A.y);g.lineTo(A.x+(B.x-A.x)*q,A.y+(B.y-A.y)*q);g.stroke();g.strokeStyle='#8fa4ff22';g.lineWidth=7/cam.z;g.stroke();g.strokeStyle='#8fa4ff99';g.lineWidth=1.5/cam.z;
   if(q==1&&!calm){const u=(t*.25+i*.27)%1;glow(A.x+(B.x-A.x)*u,A.y+(B.y-A.y)*u,6/Math.sqrt(cam.z),'#ffffffcc')}});
  stars.forEach((s,i)=>{const p=pos(s),r=7+Math.sin(t*3+i)*1.2;glow(p.x,p.y,r*5,s.col+'55');glow(p.x,p.y,r*2.4,s.col+'cc');spikes(p.x,p.y,r*4.5,s.col+'99');dot(p.x,p.y,r,s.col);dot(p.x,p.y,r*.5,'#fff');
   g.strokeStyle=s.col+'77';g.lineWidth=1/cam.z;for(let n=0;n<2;n++){const a=t*(n?-.5:.7)+i*2+n*3;g.beginPath();g.arc(p.x,p.y,r*(1.9+n*.8),a,a+3.8);g.stroke()}
   g.fillStyle='#eef1ff';g.textAlign='center';g.font=`300 ${13/Math.sqrt(cam.z)}px Mitr,sans-serif`;g.fillText((i>opened?'🔒 ':'')+s.n,p.x,p.y+r+18/cam.z)});fxOrbit(t);fxBursts(now);
  if(t>8&&$('next').hidden&&sel<0){$('next').textContent='เริ่มใหม่';$('next').hidden=false}
  if(sel>=0)$('next').hidden=true
 }
 g.restore();requestAnimationFrame(frame)}
go('hole');requestAnimationFrame(frame);
</script>
</body>
</html>
