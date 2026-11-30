<!DOCTYPE html>
<html lang="id"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Grocerant 3D: Jalan Keliling</title>
<style>
:root{--card:rgba(255,255,255,.9);--ink:#15331a;--ac:#e8642f;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--card:rgba(16,38,26,.9);--ink:#f1f6e4;--ac:#ff8a57}}
:root[data-theme="dark"]{--card:rgba(16,38,26,.9);--ink:#f1f6e4;--ac:#ff8a57}
html,body{height:100%;margin:0;overflow:hidden;background:#8fd3ff}
*{box-sizing:border-box}
body{position:relative;font:500 14px/1.45 system-ui,-apple-system,"Segoe UI",sans-serif;color:var(--ink);-webkit-user-select:none;user-select:none}
#v{position:absolute;inset:0}#v canvas{display:block;width:100%;height:100%;touch-action:none}
#hud,#info{position:absolute;left:10px;background:var(--card);border-radius:12px;padding:8px 12px;box-shadow:0 2px 0 rgba(0,0,0,.25)}
#hud{top:10px;width:210px}#hud b{display:block}
#pb{height:8px;background:rgba(0,0,0,.15);border-radius:6px;margin-top:5px;overflow:hidden}#pi{display:block;height:100%;width:0;background:var(--ac);transition:width .3s}
#info{top:84px;right:10px;max-width:460px}#info b{display:block;font-size:1rem}
#js{position:absolute;left:16px;bottom:16px;width:120px;height:120px;border-radius:50%;background:rgba(255,255,255,.3);border:3px solid rgba(255,255,255,.7);touch-action:none}
#kn{position:absolute;left:36px;top:36px;width:42px;height:42px;border-radius:50%;background:rgba(255,255,255,.9)}
#bt{position:absolute;right:16px;bottom:16px;display:flex;flex-direction:column;gap:10px}
button{font:700 .95rem system-ui,sans-serif;border:0;border-radius:14px;padding:14px 20px;background:var(--ac);color:#fff;box-shadow:0 3px 0 rgba(0,0,0,.3);touch-action:none}
button:focus-visible{outline:3px solid #fff}
#bl{background:#1d6fd6}#bn,#bg{padding:9px 14px;font-size:.8rem;background:#2f7d4f}[hidden]{display:none}
</style></head><body>
<div id="v"></div>
<div id="hud"><b>Grocerant 3D</b><span id="pr">Area dijelajahi 0/12</span><div id="pb"><i id="pi"></i></div></div>
<div id="info"><b id="it">Selamat datang di Grocerant</b><span id="ix">Jalan dengan WASD atau panah, spasi untuk lompat, E untuk lift. Di ponsel pakai joystick, geser layar untuk memutar kamera.</span></div>
<div id="js"><i id="kn"></i></div>
<div id="bt"><button id="bn">Malam</button><button id="bg">Tur terpandu</button><button id="bl" hidden>Lift</button><button id="bj">Lompat</button></div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
const T=THREE,$=s=>document.querySelector(s),wrap=$("#v");
const R=new T.WebGLRenderer({antialias:true});R.shadowMap.enabled=true;R.shadowMap.type=T.PCFSoftShadowMap;R.setPixelRatio(Math.min(devicePixelRatio,2));wrap.appendChild(R.domElement);
const sc=new T.Scene();const LOW=matchMedia("(pointer:coarse)").matches;
function skyTex(a,b){const c=document.createElement("canvas");c.width=2;c.height=256;const g=c.getContext("2d"),r=g.createLinearGradient(0,0,0,256);r.addColorStop(0,a);r.addColorStop(.7,b);r.addColorStop(1,b);g.fillStyle=r;g.fillRect(0,0,2,256);return new T.CanvasTexture(c)}
const SKD=skyTex("#4f9be8","#cfeaff"),SKN=skyTex("#050b1c","#1c2a4a");sc.background=SKD;sc.fog=new T.Fog(0xcfeaff,60,170);
const cam=new T.PerspectiveCamera(60,1,.1,300);
const hemi=new T.HemisphereLight(0xdfefff,0x7aa860,.75);sc.add(hemi);const sun=new T.DirectionalLight(0xfff3dc,.95);sun.position.set(40,70,30);sun.castShadow=true;sun.shadow.mapSize.set(LOW?1024:2048,LOW?1024:2048);Object.assign(sun.shadow.camera,{left:-75,right:75,top:75,bottom:-75,near:1,far:220});sun.shadow.bias=-.0006;sc.add(sun);
const PL=[[-4,3,0,0xfff0d0],[-2,7,2,0xfff0d0],[0,5,12,0xfff0d0],[25,6,0,0xff66cc]].map(([x,y,z,c])=>{const l=new T.PointLight(c,0,24);l.position.set(x,y,z);sc.add(l);return l});
function size(){const w=wrap.clientWidth,h=wrap.clientHeight;R.setSize(w,h);cam.aspect=w/h;cam.updateProjectionMatrix()}addEventListener("resize",size);size();
const mm={},M=c=>mm[c]||(mm[c]=new T.MeshStandardMaterial({color:c,roughness:.82,metalness:.02}));
const lampM=new T.MeshStandardMaterial({color:0xffffee,emissive:0xfff2c0,emissiveIntensity:.35});
const gl=new T.MeshStandardMaterial({color:0xaee4ff,transparent:true,opacity:.22,roughness:.05,metalness:.3,depthWrite:false});
const C=[[],[]];
function bx(x,y,z,w,h,d,m,lv){const o=new T.Mesh(new T.BoxGeometry(w,h,d),typeof m=="number"?M(m):m);o.position.set(x,y+h/2,z);o.castShadow=m!==gl;o.receiveShadow=true;sc.add(o);if(lv!==undefined)C[lv].push([x-w/2,x+w/2,z-d/2,z+d/2]);return o}
const wl=(x,z,w,d,lv,h)=>bx(x,lv*4,z,w,h||3.6,d,gl,lv);
function lab(t,x,y,z,w,h,bg,fg){const c=document.createElement("canvas");c.width=512;c.height=Math.round(512*h/w);const g=c.getContext("2d");g.fillStyle=bg;g.fillRect(0,0,c.width,c.height);g.fillStyle=fg;g.font="bold "+Math.min(c.height*.55,c.width*.9/(t.length*.58))+"px system-ui,sans-serif";g.textAlign="center";g.textBaseline="middle";g.fillText(t,c.width/2,c.height/2);const m=new T.Mesh(new T.PlaneGeometry(w,h),new T.MeshBasicMaterial({map:new T.CanvasTexture(c)}));m.position.set(x,y,z);sc.add(m);return m}
const sg=(t,x,z)=>{bx(x,0,z,.25,3,.25,0x6b4a2b);lab(t,x,3.5,z+.15,6,1.1,"#2f7d4f","#fff")};
const QM=[1,2,3,4].map(k=>{const c=document.createElement("canvas");c.width=c.height=64;const g=c.getContext("2d");g.fillStyle="#fff";g.fillRect(0,0,64,64);g.fillStyle="#111";for(let i=0;i<8;i++)for(let j=0;j<8;j++)if((i*7+j*13+i*j+k)%3==0||(i<2&&j<2)||(i>5&&j<2)||(i<2&&j>5))g.fillRect(i*8,j*8,8,8);return new T.MeshBasicMaterial({map:new T.CanvasTexture(c),side:T.DoubleSide})});
const QG=new T.PlaneGeometry(1,1);
function qr(x,y,z,s,k){const m=new T.Mesh(QG,QM[(k||0)%4]);m.scale.setScalar(s||1);m.position.set(x,y,z);sc.add(m)}
function qrOld(x,y,z){const c=document.createElement("canvas");c.width=c.height=64;const g=c.getContext("2d");g.fillStyle="#fff";g.fillRect(0,0,64,64);g.fillStyle="#111";for(let i=0;i<8;i++)for(let j=0;j<8;j++)if((i*7+j*13+i*j)%3==0||(i<2&&j<2)||(i>5&&j<2)||(i<2&&j>5))g.fillRect(i*8,j*8,8,8);const m=new T.Mesh(new T.PlaneGeometry(1,1),new T.MeshBasicMaterial({map:new T.CanvasTexture(c)}));m.position.set(x,y,z);sc.add(m)}
/* tanah */
function nz(base,rep,sz,amt){const c=document.createElement("canvas");c.width=c.height=256;const g=c.getContext("2d");g.fillStyle=base;g.fillRect(0,0,256,256);for(let i=0;i<2600;i++){g.fillStyle=i%2?`rgba(0,0,0,${amt})`:`rgba(255,255,255,${amt})`;g.fillRect(Math.random()*256,Math.random()*256,sz,sz)}const t=new T.CanvasTexture(c);t.wrapS=t.wrapT=T.RepeatWrapping;t.repeat.set(rep,rep);t.anisotropy=4;return t}
const gr=new T.Mesh(new T.PlaneGeometry(400,400),new T.MeshStandardMaterial({map:nz("#68b84a",90,3,.08),roughness:1}));gr.rotation.x=-Math.PI/2;gr.position.y=-.02;gr.receiveShadow=true;sc.add(gr);
bx(0,-.3,0,32,.3,20,0xc9c9c9);bx(0,-.3,11.5,32,.3,3,0xd6d6d6);bx(0,-.3,31.5,40,.3,38,new T.MeshStandardMaterial({map:nz("#40464d",14,2,.1),roughness:.95}));bx(25,-.3,0,14,.3,16,0xd8cfae);
/* bangunan */
bx(0,0,0,27.6,.04,17.6,0xefe9d8);bx(0,3.5,0,28,.5,18,0xbfa27a);bx(0,3.97,0,27.6,.05,17.6,0xd8b88a);bx(0,3.5,11.5,28,.5,5,0xbfa27a);bx(0,3.97,11.5,27.6,.05,4.6,0xd8b88a);
for(const lv of[0,1]){wl(0,-9,28,.3,lv);wl(-14,0,.3,18,lv);wl(14,0,.3,18,lv);wl(-8.5,9,11,.3,lv);wl(8.5,9,11,.3,lv)}
wl(0,14,28,.3,1,1.1);wl(-14,11.5,.3,5,1,1.1);wl(14,11.5,.3,5,1,1.1);for(const x of[-13,-5,5,13])bx(x,4,13.8,.3,3.6,.3,0x9b6b3f);bx(0,7.5,13.8,28,.2,.3,0x9b6b3f);bx(0,7.5,11.5,28,.15,.3,0x9b6b3f);
for(const[x,z]of[[-14,9],[-3,9],[3,9],[14,9],[-14,-9],[14,-9],[-14,0],[14,0]]){bx(x,0,z,.5,3.6,.5,0x9b6b3f);bx(x,4,z,.5,3.6,.5,0x9b6b3f)}
bx(0,2.8,9,6.2,.7,.3,0x9b6b3f);lab("FRESH MARKET",0,3.15,9.17,5.6,.6,"#9b6b3f","#fff");bx(-8.5,2.8,9,5,.7,.3,0x9b6b3f);lab("FRESH GROCERY",-8.5,3.15,9.17,4.6,.6,"#9b6b3f","#fff");bx(8.5,2.8,9,5,.7,.3,0x9b6b3f);lab("DAILY GOODS",8.5,3.15,9.17,4.6,.6,"#9b6b3f","#fff");bx(-11,4,9.25,6,3.6,.3,0xb07a45);lab("BISTRO @ THE GROCERANT",7,7.1,9.17,9,.6,"#9b6b3f","#fff");
bx(0,7.6,9,12.4,3.2,.3,0x1f6b3f);lab("GROCERANT",0,9.9,9.17,11.6,1.8,"#1f6b3f","#fff");lab("Seasons on your plate",0,8.3,9.17,11.6,.7,"#1f6b3f","#ffe9a8");
bx(-10,7.6,-4,8,.5,10,0x5aa84a);bx(-11,8.1,-6,1.4,1.4,1.4,0x3fa34d);bx(8,7.6,-4,12,.5,10,0x5aa84a);bx(5,8.1,-2,1.4,1.4,1.4,0x3fa34d);bx(10,8.1,-6,1.4,1.4,1.4,0x3fa34d);
/* supermarket */
const pc=[0xe53935,0x43a047,0xfdd835,0xfb8c00,0x8e24aa,0x66bb6a];
const NM=["Tomat","Selada","Jagung manis","Wortel","Terong","Bayam"],PR=[];
function pd(x,y,z,i){const k=((i%6)+6)%6;bx(x,y,z,.7,.45,.8,pc[k]);qr(x,y+.22,z+.42,.38,i);qr(x,y+.22,z-.42,.38,i);PR.push([x,z,NM[k]+" organik"])}
for(const z of[-4,0,4]){bx(-7,0,z,10,1.6,1.2,0xc9a46c,0);for(let i=0;i<10;i++)pd(-11.5+i,1.6,z,i+z+8)}
bx(-5,0,-8.2,18,1.8,1.2,0xcfe9f5,0);bx(-5,1.8,-8.2,18,.1,1.3,0x4aa3d6);
for(let i=0;i<14;i++)pd(-13.3+i*1.3,1.8,-8.2,i);

bx(7,0,-2,3,.9,1.2,0xb07a45,0);bx(7,0,-4,3,.9,1.2,0xb07a45,0);for(let i=0;i<3;i++){pd(6+i*.9,.9,-2,i);pd(6+i*.9,.9,-4,i+3)}
bx(6,0,5,4,1.1,1,0x8a5a2b,0);bx(7,1.1,5,.6,.5,.5,0x333333);
[["SAYUR ORGANIK",-4],["BUAH SEGAR",0],["TELUR & DAGING",4]].forEach(([t,z])=>lab(t,-7,2.75,z+.7,5,.5,"#2f7d4f","#fff"));
for(const x of[-10,-2,6])for(const z of[-6,-2,2,6])bx(x,3.38,z,2.4,.08,.8,lampM);
for(let i=0;i<4;i++){bx(-1.5+i*.9,.12,7.5,.7,.5,.9,0xb9c0c8);bx(-1.5+i*.9,.62,7.2,.7,.05,.1,0x333333)}
bx(-7,5.7,-7.9,9,.7,1.4,0x8a9099);lab("CHOOSE & COOK: pilih bahan, kami yang masak",-7,6.9,-7.55,8.4,.9,"#2b2b2b","#ffd27a");
/* lift */
for(const lv of[0,1]){bx(11.5,lv*4+.02,-6.5,3,.06,3,0x1d6fd6);lab("LIFT",11.5,lv*4+.1,-6.5,2,1,"#1d6fd6","#fff").rotation.x=-Math.PI/2}
bx(13.7,0,-6.5,.2,8,3.2,gl);
/* restoran */
for(let r=0;r<3;r++)for(let c=0;c<4;c++){const x=-10+c*4.2,z=1+r*3.2;bx(x,4.75,z,1.8,.1,1.8,0xdeb887,1);bx(x,4,z,.3,.75,.3,0x8a5a2b);bx(x,4,z-1.3,.8,.7,.6,pc[(r+c)%6]);bx(x,4,z+1.3,.8,.7,.6,pc[(r+c+2)%6])}
bx(-7,4,-5,10,1.1,1,0xd0d0d0,1);bx(-7,4,-8.2,10,1.8,1.2,0x777f87,1);for(let i=0;i<4;i++)bx(-10+i*2,5.1,-5,.7,.15,.7,0xff5722);
/* luar: green house */
for(const[x,z,w,d]of[[25,-6,10,.2],[25,6,10,.2],[30,0,.2,12],[20,-3.75,.2,4.5],[20,3.75,.2,4.5]])bx(x,0,z,w,12,d,gl,0);
bx(25,12,0,10.4,.2,12.4,gl);for(const[x,z]of[[20,-6],[20,6],[30,-6],[30,6]])bx(x,0,z,.35,12.2,.35,0xffffff);
for(const y of[0,3.8,7.6])for(const z of[-3.5,0,3.5]){bx(25,y,z,7,.4,1.4,0x7a4f2b);for(let i=0;i<7;i++)bx(21.9+i,y+.4,z,.7,.9+i%2*.4,.7,0x43a047)}
for(const z of[-3.5,3.5])for(const x of[21.2,28.8])bx(x,0,z,.2,10.4,.2,0xdddddd);
/* kolam */
bx(25,0,15,12,.05,8,0x3aa6e8);bx(25,.02,15,2.4,.1,8.4,0xb07a45);for(const[x,z,w,d]of[[21.25,10.8,5.1,.5],[28.75,10.8,5.1,.5],[21.25,19.2,5.1,.5],[28.75,19.2,5.1,.5],[18.7,15,.5,8],[31.3,15,.5,8]])bx(x,0,z,w,.5,d,0x9a9a9a,0);
const fish=[0,1,2].map(i=>bx(22+i*3,.06,14+i,.6,.25,.3,0xff8f00));
/* kandang */
for(const[x,z,w,d]of[[-22,-4,8,.2],[-22,4,8,.2],[-26,0,.2,8],[-18,-2.75,.2,2.5],[-18,2.75,.2,2.5]])bx(x,0,z,w,1.2,d,0xa5693a,0);
for(const[x,z]of[[-26,-4],[-26,4],[-18,-4],[-18,4]])bx(x,0,z,.3,3,.3,0x6b4a2b);bx(-22,3,0,9,.25,9,0xb5523a);bx(-24.5,0,2.5,1.4,.8,1,0xe6c34a);
const sh=[0,1,2].map(i=>{const g=new T.Group();const b=new T.Mesh(new T.BoxGeometry(1.1,.8,.7),M(0xffffff));b.position.y=.7;const h=new T.Mesh(new T.BoxGeometry(.4,.4,.4),M(0x333333));h.position.set(.7,.8,0);g.add(b,h);g.position.set(-23+i*1.8,0,-1.5+i*1.4);sc.add(g);return g});
/* kompos dan maggot */
bx(-22,0,10,8,3,5,0x8a6a4a,0);bx(-22,3,10,8.4,.3,5.4,0x5d4632);bx(-17.9,0,10,.12,2.2,1.6,0x2e7d32);
[[-17,7.2],[-17,8.8]].forEach(([x,z],i)=>bx(x,0,z,1.3,1,1,i?0x6d4c2a:0x2e7d32,0));
bx(-17,0,12.2,2,1,1.1,0xdeb887,0);[0xe53935,0x43a047,0xfdd835,0x8e24aa].forEach((c,i)=>bx(-17.6+i*.4,1,12.2,.3,.4,.3,c));lab("HOUSE BRAND",-17,2.2,12.8,2.4,.6,"#fff","#15331a");
/* parkir */

const cc=[0xe74c3c,0x3498db,0xf1c40f,0xecf0f1,0x2ecc71,0x9b59b6,0xe67e22];
let nc=0;for(let r=0;r<6;r++){const z=[18.9,23.3,30.9,35.3,42.9,47.3][r];for(let i=0;i<14;i++)bx(-16.9+i*2.6,.02,z,.1,.02,4.4,0xffffff);for(let i=0;i<13;i++)if((i*7+r*3)%5<2){const x=-15.6+i*2.6;bx(x,.25,z,1.7,.7,3.6,cc[nc++%7],0);bx(x,.95,z-.2,1.5,.55,1.9,0x9fd8ff)}}
/* tanda, pohon, awan */
sg("VERTICAL FARMING",25,8);sg("AQUAPONICS",25,21.5);sg("KANDANG EDUKASI",-22,5.7);sg("KOMPOS & MAGGOT",-22,15);sg("PARKIR 78 SLOT",-15,13.5);
[[-35,-10],[-35,5],[40,-10],[38,14],[-32,27],[34,30],[-5,-20],[10,-19],[-20,-17],[24,-16],[-40,-24],[44,-26]].forEach(([x,z])=>tree(x,z));for(let i=0;i<30;i++){const a=i*2.399,r=62+(i%5)*5;tree(Math.cos(a)*r,Math.sin(a)*r)}
function tree(x,z){const s=.8+((Math.abs(x*7+z*3)|0)%5)/10;const t=new T.Mesh(new T.CylinderGeometry(.25*s,.4*s,3*s,7),M(0x6b4a2b));t.position.set(x,1.5*s,z);t.castShadow=true;sc.add(t);[[0,4,0,2],[.9,3.4,.3,1.5],[-.8,3.5,-.4,1.6]].forEach(([a,b,c,r],i)=>{const l=new T.Mesh(new T.IcosahedronGeometry(r*s,1),M([0x3f9e4a,0x358f42,0x4aa855][i]));l.position.set(x+a*s,b*s+.3,z+c*s);l.castShadow=true;sc.add(l)})}
function lamp(x,z){bx(x,0,z,.15,4.6,.15,0x333840);bx(x,4.5,z,.9,.15,.4,lampM)}
[[-12,12.4],[12,12.4],[-17,16],[17,16],[-17,34],[17,34],[0,50.5],[-17,50],[17,50],[-8,-10.5],[8,-10.5]].forEach(([x,z])=>lamp(x,z));
function bush(x,z){const b=new T.Mesh(new T.IcosahedronGeometry(.8,1),M(0x2f8a3c));b.scale.y=.75;b.position.set(x,.6,z);b.castShadow=true;sc.add(b)}
for(let i=0;i<9;i++){const x=-15+i*3.75;if(Math.abs(x)>5.5){bush(x,10.2);bx(x,1.05,10.2,.18,.18,.18,i%4==1?0xff5a5f:0xffd84a)}}
bx(-6,0,12,2,.5,.6,0x8a5a2b,0);bx(6,0,12,2,.5,.6,0x8a5a2b,0);
const CP=new T.CatmullRomCurve3([[22,0],[17,6],[8,13],[0,13.2],[-9,13],[-16,10.5],[-16,5],[-16,-6],[-10,-13],[0,-14],[12,-13],[18,-7]].map(([x,z])=>new T.Vector3(x,.12,z)),true);
sc.add(new T.Mesh(new T.TubeGeometry(CP,160,.07,6,true),new T.MeshBasicMaterial({color:0xff9b3d})));
const TK=[...Array(10)].map(()=>{const m=new T.Mesh(new T.SphereGeometry(.3,12,8),new T.MeshBasicMaterial({color:0x43a047}));sc.add(m);return m});
sg("1. Panen segar ke rak",11,15);sg("2. Sisa jadi maggot dan kompos",-11,15);sg("3. Kompos dan pakan kembali ke kebun",0,-15.5);
const cl=[0,1,2,3,4].map(i=>{const g=new T.Group();for(let j=0;j<3;j++){const m=new T.Mesh(new T.BoxGeometry(6+j*2,2,4),new T.MeshBasicMaterial({color:0xffffff}));m.position.set(j*3-3,j%2,0);g.add(m)}g.position.set(-70+i*35,30+i%2*6,-30+i*12);sc.add(g);return g});
/* avatar */
const FC=document.createElement("canvas");FC.width=FC.height=64;{const g=FC.getContext("2d");g.fillStyle="#f5cd30";g.fillRect(0,0,64,64);g.fillStyle="#222";g.fillRect(18,22,6,10);g.fillRect(40,22,6,10);g.lineWidth=4;g.strokeStyle="#222";g.beginPath();g.arc(32,34,12,.2,Math.PI-.2);g.stroke()}
const FT=new T.CanvasTexture(FC);
function av(shirt,pants,hat){const g=new T.Group(),a=new T.Group();g.add(a);
const P=(w,h,d,c,x,y)=>{const m=new T.Mesh(new T.BoxGeometry(w,h,d),M(c));m.position.set(x,y,0);a.add(m)};
const lb=(w,h,c,x,y)=>{const p=new T.Group();p.position.set(x,y,0);const m=new T.Mesh(new T.BoxGeometry(w,h,.5),M(c));m.position.y=-h/2;p.add(m);a.add(p);return p};
P(1.1,1.1,.5,shirt,0,1.95);const hm=[0,1,2,3,4,5].map(i=>i==4?new T.MeshBasicMaterial({map:FT}):M(0xf5cd30));
const hd=new T.Mesh(new T.BoxGeometry(.75,.75,.75),hm);hd.position.y=2.9;a.add(hd);if(hat)P(.8,.5,.8,0xffffff,0,3.45);else P(.8,.22,.8,0x3b2a20,0,3.3);
g.l1=lb(.5,1.4,pants,-.28,1.4);g.l2=lb(.5,1.4,pants,.28,1.4);g.a1=lb(.45,1.1,shirt,-.8,2.5);g.a2=lb(.45,1.1,shirt,.8,2.5);
g.scale.setScalar(.45);g.traverse(o=>{o.castShadow=true});sc.add(g);return g}
const me=av(0x1d6fd6,0x2e8b3d,false);
const chefs=[[-9.5,-6.4],[-5,-6.4]].map(([x,z])=>{const c=av(0xffffff,0x333333,true);c.position.set(x,4,z);return c});
const cash=av(0xe8642f,0x333333,false);cash.position.set(7,0,6.4);cash.rotation.y=Math.PI;
const SC=[0xe74c3c,0x9b59b6,0x16a085,0xf39c12,0x2c3e50,0xd35400,0x8e44ad,0x27ae60];
const NP=[[[-1,2],[-13,2],[-13,-2],[-1,-2]],[[0,6],[9,7.5],[10.5,-1],[3,-1],[3,-6.5],[0,-6.5]],[[-14,10.9],[14,10.9],[14,12.9],[-14,12.9]],[[-15,15.2],[15,15.2]],[[14,27.1],[-14,27.1]],[[25,7.5],[25,20.5]]].map((w,i)=>{const a=av(SC[i],0x2b3a55,false);a.position.set(w[0][0],0,w[0][1]);a.w=w;a.k=1;return a});
[[-5.8,1,0],[-5.8,1,1],[-1.6,4.2,0],[2.6,4.2,1],[-10,7.4,0],[2.6,7.4,0]].forEach(([x,z,q],i)=>{const d=av(SC[(i+3)%8],0x37474f,false);d.position.set(x,4.07,z+(q?1.3:-1.3));d.rotation.y=q?Math.PI:0;d.l1.rotation.x=d.l2.rotation.x=-1.5;d.a1.rotation.x=d.a2.rotation.x=-.6});
/* kontrol */
const pl={x:0,y:0,z:16,vy:0,lv:0,rot:Math.PI},IN={x:0,y:0},K={};let yaw=0,tw=null,jr=false,mv=0;
const js=$("#js"),kn=$("#kn");let ja=false;
function jm(e){const r=js.getBoundingClientRect();let dx=e.clientX-(r.left+60),dy=e.clientY-(r.top+60);const l=Math.hypot(dx,dy),m=Math.min(l,40);if(l>0){dx*=m/l;dy*=m/l}kn.style.transform=`translate(${dx}px,${dy}px)`;IN.x=dx/40;IN.y=-dy/40}
js.onpointerdown=e=>{ja=true;js.setPointerCapture(e.pointerId);jm(e)};js.onpointermove=e=>{if(ja)jm(e)};js.onpointerup=js.onpointercancel=()=>{ja=false;kn.style.transform="";IN.x=IN.y=0};
let dr=false,lx=0;const cv=R.domElement;
cv.onpointerdown=e=>{dr=true;lx=e.clientX;cv.setPointerCapture(e.pointerId)};cv.onpointermove=e=>{if(dr){yaw-=(e.clientX-lx)*.006;lx=e.clientX}};cv.onpointerup=cv.onpointercancel=()=>dr=false;
function ride(){if(tw||Math.hypot(pl.x-11.5,pl.z+6.5)>3)return;tw={f:pl.y,to:pl.lv?0:4,t:0}}
addEventListener("keydown",e=>{const k=e.key.length==1?e.key.toLowerCase():e.key;K[k]=true;if(k==" "){jr=true;e.preventDefault()}if(k=="e")ride()});
addEventListener("keyup",e=>{K[e.key.length==1?e.key.toLowerCase():e.key]=false});
$("#bj").onpointerdown=()=>jr=true;$("#bl").onclick=ride;
let night=false;
function setT(n){night=n;sc.background=n?SKN:SKD;sc.fog.color.set(n?0x1c2a4a:0xcfeaff);hemi.intensity=n?.28:.75;sun.intensity=n?.12:.95;sun.color.set(n?0x8fa8ff:0xfff3dc);PL.forEach((l,i)=>l.intensity=n?1.1:(i<3?.45:0));lampM.emissiveIntensity=n?3:.35;$("#bn").textContent=n?"Siang":"Malam"}
$("#bn").onclick=()=>setT(!night);
const H=Math.PI/2,TS=[["gate",0,0,12.5,0],["mart",0,0,2,H],["lift",0,9.2,-6.5,-H],["resto",1,-3.7,5.8,H],["dapur",1,-6,-2.8,H],["teras",1,0,11.5,-H],["gh",0,18.5,0,-H],["kolam",0,25,21,0],["kandang",0,-16.5,0,H],["maggot",0,-16,10,H],["park",0,0,26,0]];
let ti=-1;$("#bg").onclick=()=>{ti=(ti+1)%TS.length;const q=TS[ti];tw=null;pl.lv=q[1];pl.x=q[2];pl.z=q[3];pl.y=q[1]*4;pl.vy=0;yaw=q[4];$("#bg").textContent=`Tur terpandu (${ti+1}/${TS.length})`};
setT(false);
/* zona */
const Zn=[
["gate",0,0,11,3.5,"Pintu masuk","Belanja dan makan dalam satu kunjungan. Buka sampai malam, parkir memadai."],
["park",0,0,31,20,"Parkir pelanggan","Sesuai sketsa: 78 slot parkir outdoor. Di spesifikasi teks tertulis 15 mobil dan 20 motor (300 m²), jadi angkanya perlu diseragamkan."],
["mart",0,-4,0,7,"Lantai 1: Supermarket, 350 m²","Rak display, kasir, chiller, dan fresh produce. Bahan organik dari kebun dan peternakan sendiri. Setiap produk punya QR sendiri: dekati produknya untuk melihat asal-usulnya."],
["qr",0,999,999,1,"Scan QR asal-usul","Tiap bahan punya QR code berisi tanggal panen dan pakan atau pupuknya. Contoh: bayam dipanen hari ini pukul 06.30 dari Green House, 0 km ke rak."],
["lift",2,11.5,-6.5,3,"Lift","Lift penumpang dan barang, 1.000 kg (10–13 orang). Tekan E atau tombol Lift untuk naik atau turun. Basement (gudang, loker karyawan) tidak dimodelkan di tur ini."],
["resto",1,-3,3,7.5,"Lantai 2: Restoran Choose & Cook, 350 m²","Pilih bahan di lantai 1, nikmati di sini. Menu mengikuti anjuran ahli gizi, termasuk untuk pasien kanker."],
["dapur",1,-7,-4,4.5,"Dapur terbuka","Lihat bahan pilihanmu dimasak langsung oleh koki. Ada exhaust supaya asap tidak mengganggu anak dan lansia."],
["teras",1,0,11.5,5,"Teras makan","Makan sambil melihat green house dan kolam dari atas."],
["gh",0,25,0,7,"Green House (pertanian)","Pasokan sayur organik mandiri dan wisata edukasi urban farming. Hasil panen langsung naik ke rak lantai 1."],
["kolam",0,25,15,7,"Kolam perikanan","Perikanan mandiri untuk ikan segar di supermarket dan restoran."],
["kandang",0,-22,0,7,"Kandang edukasi","Peternakan kecil sekaligus tempat anak belajar asal pangan mereka."],
["maggot",0,-22,10,6.5,"Kompos dan maggot/BSF","Sisa makanan restoran dan supermarket diolah menjadi kompos dan pakan maggot, lalu dijual lagi sebagai house brand ke petani, peternak, dan toko tanaman. Letaknya di area samping hanyalah asumsi."]];
const vis=new Set();let cz=null,ck="";
function zone(z){cz=z;if(z){$("#it").textContent=z[5];$("#ix").textContent=z[6];if(!vis.has(z[0])){vis.add(z[0]);$("#pr").textContent=`Area dijelajahi ${vis.size}/${Zn.length}`;$("#pi").style.width=vis.size/Zn.length*100+"%";if(vis.size==Zn.length){$("#it").textContent="Tur selesai!";$("#ix").textContent="Kamu sudah melihat seluruh siklus: kebun, rak, dapur, sisa makanan, lalu kembali jadi pupuk dan pakan."}}}else{$("#it").textContent="Jalan-jalan dulu";$("#ix").textContent="Dekati bangunan, kebun, kandang, kolam, atau unit kompos untuk melihat penjelasannya."}}
/* loop */
function step(dt,t){
let ix=IN.x+((K.d||K.ArrowRight)?1:0)-((K.a||K.ArrowLeft)?1:0),iy=IN.y+((K.w||K.ArrowUp)?1:0)-((K.s||K.ArrowDown)?1:0);const l=Math.hypot(ix,iy);if(l>1){ix/=l;iy/=l}
mv=0;
if(!tw){const mx=-Math.sin(yaw)*iy+Math.cos(yaw)*ix,mz=-Math.cos(yaw)*iy-Math.sin(yaw)*ix;mv=Math.hypot(mx,mz);
if(mv>.05){pl.x+=mx*8*dt;pl.z+=mz*8*dt;let d=Math.atan2(mx,mz)-pl.rot;d=Math.atan2(Math.sin(d),Math.cos(d));pl.rot+=d*Math.min(1,dt*12)}
for(const b of C[pl.lv]){const cx=Math.max(b[0],Math.min(pl.x,b[1])),cz2=Math.max(b[2],Math.min(pl.z,b[3])),dx=pl.x-cx,dz=pl.z-cz2,dd=Math.hypot(dx,dz);
if(dd<.55){if(dd>1e-4){pl.x=cx+dx/dd*.55;pl.z=cz2+dz/dd*.55}else{const o=[pl.x-b[0],b[1]-pl.x,pl.z-b[2],b[3]-pl.z],i=o.indexOf(Math.min(...o));if(i==0)pl.x=b[0]-.55;else if(i==1)pl.x=b[1]+.55;else if(i==2)pl.z=b[2]-.55;else pl.z=b[3]+.55}}}
pl.x=Math.max(-50,Math.min(50,pl.x));pl.z=Math.max(-45,Math.min(60,pl.z));
const gy=pl.lv*4;if(jr&&pl.y<=gy+.01)pl.vy=7.5;jr=false;pl.vy-=28*dt;pl.y+=pl.vy*dt;if(pl.y<=gy){pl.y=gy;pl.vy=0}
}else{tw.t+=dt/1.1;const e=tw.t<1?tw.t*tw.t*(3-2*tw.t):1;pl.y=tw.f+(tw.to-tw.f)*e;if(tw.t>=1){pl.lv=tw.to?1:0;tw=null}}
let bz=null,bs=9;for(const z of Zn){if(z[1]!=2&&z[1]!=pl.lv)continue;const s=Math.hypot(pl.x-z[2],pl.z-z[3])/z[4];if(s<1&&s<bs){bs=s;bz=z}}
let np=-1,nd=2.2;if(pl.lv==0)PR.forEach((p,i)=>{const e=Math.hypot(pl.x-p[0],pl.z-p[1]);if(e<nd){nd=e;np=i}});
const key=np>=0?"p"+np:bz?bz[0]:"";
if(key!=ck){ck=key;if(np>=0)zone(["qr",0,0,0,0,PR[np][2],"Produk ini punya QR sendiri. Scan untuk melihat tanggal panen (hari ini, 06.30), pupuk kompos house brand, dan jarak kebun ke rak: 0 km. Data hanya contoh."]);else zone(bz)}
$("#bl").hidden=!(Math.hypot(pl.x-11.5,pl.z+6.5)<3);
me.position.set(pl.x,pl.y,pl.z);me.rotation.y=pl.rot;
const s=mv>.05?Math.sin(t*12)*.8:0;me.l1.rotation.x=s;me.l2.rotation.x=-s;me.a1.rotation.x=-s;me.a2.rotation.x=s;
chefs.forEach((c,i)=>{c.a1.rotation.x=-.8+Math.sin(t*5+i*2)*.5;c.a2.rotation.x=-.8-Math.sin(t*5+i*2)*.5;c.rotation.y=0});
cash.a1.rotation.x=Math.sin(t*3)*.3;
sh.forEach((g,i)=>{g.position.x=-23+i*1.8+Math.sin(t*.5+i*2)*1.4;g.rotation.y=Math.cos(t*.5+i*2)>0?0:Math.PI});
fish.forEach((f,i)=>{f.position.x=22+i*3+Math.sin(t*.8+i*2)*2.5;f.position.z=14+i+Math.cos(t*.6+i)*1.5});
cl.forEach(c=>{c.position.x+=dt*1.2;if(c.position.x>90)c.position.x=-90});
TK.forEach((m,i)=>{const u=(t*.04+i/TK.length)%1,q=CP.getPoint(u);m.position.set(q.x,.75+Math.sin(t*3+i)*.1,q.z);m.material.color.setHex(u<.3?0x43a047:u<.6?0xff8f00:0x8d6e63)});
NP.forEach((a,i)=>{const w=a.w,q=w[a.k%w.length],dx=q[0]-a.position.x,dz=q[1]-a.position.z,e=Math.hypot(dx,dz);if(e<.3)a.k++;else{a.position.x+=dx/e*1.5*dt;a.position.z+=dz/e*1.5*dt;a.rotation.y=Math.atan2(dx,dz);const s=Math.sin(t*8+i)*.7;a.l1.rotation.x=s;a.l2.rotation.x=-s;a.a1.rotation.x=-s;a.a2.rotation.x=s}});
const d=5,p=.3;cam.position.set(pl.x+Math.sin(yaw)*Math.cos(p)*d,pl.y+1.2+Math.sin(p)*d,pl.z+Math.cos(yaw)*Math.cos(p)*d);cam.lookAt(pl.x,pl.y+1.2,pl.z)}
let last=0;function loop(ts){requestAnimationFrame(loop);const t=ts/1000,dt=Math.min(.05,t-last||.016);last=t;step(dt,t);R.render(sc,cam)}
requestAnimationFrame(loop);
</script></body></html>
