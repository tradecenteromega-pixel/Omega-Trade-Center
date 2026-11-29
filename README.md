<!doctype html><html lang="en"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover"><title>Omega Trade Center</title>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@400;600&family=Inter:wght@300;400;600&display=swap" rel="stylesheet">
<style>
:root{--bg:#0b0b0c;--fg:#f3efe6;--mut:#a9a396;--acc:#d9ab4f;--card:#151517;--ln:#2a2a2d;--hero:radial-gradient(ellipse at 70% 20%,#2a2214,#0b0b0c 65%);box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
[data-t=avurudu]{--bg:#1a0d05;--acc:#ff9f1c;--card:#26140a;--ln:#4a2a14;--hero:radial-gradient(ellipse at 70% 20%,#5a2a08,#1a0d05 65%)}
[data-t=xmas]{--bg:#0c1a12;--acc:#e63946;--card:#13261a;--ln:#24402f;--hero:radial-gradient(ellipse at 70% 20%,#4a1218,#0c1a12 65%)}
[data-t=bf]{--bg:#000;--acc:#ffd400;--card:#111;--ln:#333;--hero:radial-gradient(ellipse at 70% 20%,#3a3200,#000 65%)}
[data-t=eid]{--bg:#071a1a;--acc:#3ddc97;--card:#0d2929;--ln:#1c4545;--hero:radial-gradient(ellipse at 70% 20%,#0f4a3a,#071a1a 65%)}
[data-t=sale]{--bg:#12060a;--acc:#ff4d6d;--card:#1f0c13;--ln:#43202b;--hero:radial-gradient(ellipse at 70% 20%,#5a1226,#12060a 65%)}
*{box-sizing:border-box;margin:0}html{scroll-behavior:smooth;height:100%}
body{background:var(--bg);color:var(--fg);font:300 16px/1.6 Inter,system-ui,sans-serif;transition:background .6s}
h1,h2,h3,.serif{font-family:"Cormorant Garamond",Georgia,serif;font-weight:400;letter-spacing:.02em}
a{color:inherit;text-decoration:none}button,input,select,textarea{font:inherit;color:inherit}
.bar{position:fixed;top:0;left:0;right:0;z-index:20;padding-top:env(safe-area-inset-top,0px);background:color-mix(in srgb,var(--bg) 85%,transparent);backdrop-filter:blur(10px);border-bottom:1px solid var(--ln)}
.bar div{max-width:1200px;margin:auto;display:flex;align-items:center;gap:22px;padding:14px 20px}
.logo{font-family:"Cormorant Garamond",serif;font-size:24px;letter-spacing:.3em;color:var(--acc);margin-right:auto;text-transform:uppercase}
.bar a{font-size:12px;letter-spacing:.2em;text-transform:uppercase;color:var(--mut);transition:.3s}.bar a:hover{color:var(--acc)}
.cartb{border:1px solid var(--acc);color:var(--acc);background:none;padding:7px 16px;cursor:pointer;letter-spacing:.15em;font-size:12px;text-transform:uppercase}
.promo{margin-top:56px;background:var(--acc);color:#000;text-align:center;font-size:13px;letter-spacing:.2em;text-transform:uppercase;padding:8px;font-weight:600;display:none}
.hero{min-height:92vh;background:var(--hero);background-color:#000;display:flex;align-items:center;justify-content:center;text-align:center;padding:80px 20px;position:relative;overflow:hidden}.logo{background:linear-gradient(90deg,#8a6a24,#f3d58a,#b8892f);-webkit-background-clip:text;background-clip:text;color:transparent!important}
.hero:before{content:"";position:absolute;width:140%;height:2px;background:linear-gradient(90deg,transparent,var(--acc),transparent);top:50%;animation:sh 6s linear infinite;opacity:.35}
@keyframes sh{0%{transform:translateX(-60%)}100%{transform:translateX(60%)}}
.hero h1{font-size:clamp(44px,9vw,110px);line-height:1;animation:up 1.2s both}.hero p{max-width:560px;margin:22px auto;color:var(--mut);animation:up 1.2s .3s both}
.hero .eb{letter-spacing:.5em;font-size:12px;color:var(--acc);text-transform:uppercase;margin-bottom:24px;animation:up 1.2s both}
@keyframes up{from{opacity:0;transform:translateY(30px)}to{opacity:1;transform:none}}
.btn{display:inline-block;border:1px solid var(--acc);background:var(--acc);color:#000;padding:13px 34px;letter-spacing:.2em;font-size:12px;text-transform:uppercase;cursor:pointer;transition:.3s;animation:up 1.2s .6s both}.btn:hover{background:none;color:var(--acc)}
.btn.o{background:none;color:var(--acc)}.btn.o:hover{background:var(--acc);color:#000}
.mq{overflow:hidden;border-block:1px solid var(--ln);padding:14px 0;white-space:nowrap;color:var(--mut);letter-spacing:.4em;font-size:12px;text-transform:uppercase}
.mq span{display:inline-block;animation:mq 25s linear infinite}@keyframes mq{to{transform:translateX(-50%)}}
section{max-width:1200px;margin:auto;padding:90px 20px}
.hd{text-align:center;margin-bottom:50px}.hd small{color:var(--acc);letter-spacing:.4em;font-size:11px;text-transform:uppercase}.hd h2{font-size:clamp(32px,5vw,54px)}
.cats{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:18px}
.cat{border:1px solid var(--ln);background:var(--card);padding:50px 24px;text-align:center;cursor:pointer;transition:.4s}.cat:hover{border-color:var(--acc);transform:translateY(-6px)}
.cat i{font-style:normal;font-size:46px;display:block;margin-bottom:14px}.cat h3{font-size:26px}.cat p{color:var(--mut);font-size:13px}
.tabs{display:flex;gap:10px;justify-content:center;flex-wrap:wrap;margin-bottom:34px}
.tabs button{background:none;border:1px solid var(--ln);padding:8px 20px;cursor:pointer;font-size:12px;letter-spacing:.15em;text-transform:uppercase;color:var(--mut);transition:.3s}.tabs button.on,.tabs button:hover{border-color:var(--acc);color:var(--acc)}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(240px,1fr));gap:20px}
.pc{background:var(--card);border:1px solid var(--ln);transition:.4s;display:flex;flex-direction:column}.pc:hover{border-color:var(--acc);transform:translateY(-6px)}
.pi{aspect-ratio:1;display:flex;align-items:center;justify-content:center;font-size:72px;background:linear-gradient(135deg,var(--ln),var(--card));overflow:hidden}.pi img{width:100%;height:100%;object-fit:cover;transition:.6s}.pc:hover img{transform:scale(1.07)}
.pb{padding:18px;display:flex;flex-direction:column;gap:6px;flex:1}.pb small{color:var(--acc);letter-spacing:.25em;font-size:10px;text-transform:uppercase}.pb h3{font-size:23px}.pb p{color:var(--mut);font-size:13px;flex:1}
.pr{display:flex;justify-content:space-between;align-items:center;margin-top:8px}.pr b{font-weight:600}.pr button{background:none;border:1px solid var(--acc);color:var(--acc);padding:6px 14px;cursor:pointer;font-size:11px;letter-spacing:.15em;text-transform:uppercase}.pr button:hover{background:var(--acc);color:#000}
.arch{opacity:.85}.arch .pi{filter:grayscale(.6)}.tag{position:absolute;margin:10px;background:#000a;padding:2px 10px;font-size:10px;letter-spacing:.2em;text-transform:uppercase;color:var(--acc)}
.rv{opacity:0;transform:translateY(40px);transition:1s}.rv.in{opacity:1;transform:none}
footer{border-top:1px solid var(--ln);text-align:center;padding:50px 20px;color:var(--mut);font-size:13px}footer .logo{display:block;margin-bottom:10px}
.ov{position:fixed;inset:0;background:#000b;z-index:50;display:none;align-items:center;justify-content:center;padding:16px}.ov.on{display:flex}
.md{background:var(--card);border:1px solid var(--acc);max-width:480px;width:100%;max-height:90vh;overflow:auto;padding:28px;animation:up .5s both}
.md h2{margin-bottom:14px}label{display:block;font-size:11px;letter-spacing:.2em;text-transform:uppercase;color:var(--mut);margin:12px 0 4px}
input,select,textarea{width:100%;background:var(--bg);border:1px solid var(--ln);padding:10px}input:focus,select:focus,textarea:focus{outline:none;border-color:var(--acc)}
.ci{display:flex;justify-content:space-between;gap:10px;padding:8px 0;border-bottom:1px solid var(--ln);font-size:14px}
.ad{max-width:1000px;margin:auto;padding:90px 20px}.ad h2{margin:36px 0 14px;color:var(--acc)}
.th{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:10px}.th button{padding:16px 8px;border:2px solid var(--ln);cursor:pointer;background:var(--card);font-size:13px}.th button.on{border-color:var(--acc)}
.th button i{display:block;height:8px;margin-bottom:8px}
.row{display:flex;gap:10px;align-items:center;justify-content:space-between;padding:10px;border:1px solid var(--ln);margin-bottom:8px;flex-wrap:wrap}.row button{background:none;border:1px solid var(--ln);padding:4px 12px;cursor:pointer}.row button:hover{border-color:var(--acc)}
.f2{display:grid;grid-template-columns:1fr 1fr;gap:0 14px}@media(max-width:640px){.bar a{display:none}.f2{grid-template-columns:1fr}}
</style></head><body>
<div class="bar"><div><a href="#" class="logo">Omega</a><a href="#shop">Collection</a><a href="#previous">Previous</a><a href="#contact">Contact</a><button class="cartb" id="cb">Order (0)</button></div></div>
<div id="store">
<div class="promo" id="promo"></div>
<header class="hero" id="hero"><div><div class="eb">Shop Smart · Live Better</div><h1>OMEGA</h1><div class="serif" style="font-size:clamp(20px,4vw,34px);letter-spacing:.6em;color:var(--acc);margin-top:6px;animation:up 1.2s .2s both">TRADE CENTER</div><p>Home appliances, kitchen electronics, party box entertainment and professional salon ware — delivered to your doorstep.</p><a class="btn" href="#shop">Explore Collection</a></div></header>
<div class="mq"><span>HOME APPLIANCES &nbsp;·&nbsp; KITCHEN ELECTRONICS &nbsp;·&nbsp; PARTY BOX &nbsp;·&nbsp; SALON WARE &nbsp;·&nbsp; HOME DELIVERY &nbsp;·&nbsp; HOME APPLIANCES &nbsp;·&nbsp; KITCHEN ELECTRONICS &nbsp;·&nbsp; PARTY BOX &nbsp;·&nbsp; SALON WARE &nbsp;·&nbsp; HOME DELIVERY &nbsp;·&nbsp;</span></div>
<section><div class="hd rv"><small>Departments</small><h2>Our Collections</h2></div><div class="cats rv" id="cats"></div></section>
<section id="shop"><div class="hd rv"><small>Available now</small><h2>The Collection</h2></div><div class="tabs" id="tabs"></div><div class="grid" id="gr"></div></section>
<section id="previous"><div class="hd rv"><small>Heritage</small><h2>Previous Products</h2></div><div class="grid" id="pg"></div></section>
<section id="contact" style="text-align:center"><div class="hd rv"><small>Order from home</small><h2>Delivered to Your Door</h2></div><p class="rv" style="color:var(--mut);max-width:520px;margin:0 auto 26px">Add items to your order, enter your address, and our team will confirm and deliver to your home.</p><button class="btn o" onclick="openCart()">Place an Order</button><div id="ct" style="margin-top:26px;display:flex;gap:10px 30px;justify-content:center;flex-wrap:wrap;color:var(--acc)"></div></section>
<footer><span class="logo">Omega Trade Center</span>© 2026 Omega Trade Center · All rights reserved · <a href="#admin" style="opacity:.5">Admin</a></footer>
</div>
<div id="admin" class="ad" style="display:none"></div>
<div class="ov" id="ov"><div class="md" id="md"></div></div>
<script type="module">
import{initializeApp}from"https://www.gstatic.com/firebasejs/10.14.1/firebase-app.js";
import{getFirestore,doc,setDoc,addDoc,updateDoc,deleteDoc,collection,onSnapshot,query,orderBy}from"https://www.gstatic.com/firebasejs/10.14.1/firebase-firestore.js";
import{getAuth,signInWithEmailAndPassword,signOut,onAuthStateChanged}from"https://www.gstatic.com/firebasejs/10.14.1/firebase-auth.js";
import{FB}from"./firebase-config.js";
const ON=!FB.apiKey.startsWith("PASTE");let fdb,auth;
if(ON){const a=initializeApp(FB);fdb=getFirestore(a);auth=getAuth(a)}
const CATS={home:["Home Appliances","🏠","Comfort and convenience for every room"],kitchen:["Kitchen Appliances","🍳","Electronics that elevate your cooking"],party:["Party Box","🔊","Sound, lights and celebration gear"],salon:["Salon Wares","💈","Professional tools for beauty and grooming"]};
const THEMES={luxury:["Classic Luxury","#c9a24b"],avurudu:["New Year (Avurudu)","#ff9f1c"],xmas:["Christmas","#e63946"],bf:["Black Friday","#ffd400"],eid:["Eid / Ramadan","#3ddc97"],sale:["Flash Sale","#ff4d6d"]};
const DEF=[["Smart Washing Machine","home",129900,"🧺"],["Inverter Air Conditioner","home",189900,"❄️"],["Digital Air Fryer","kitchen",24900,"🍟"],["Premium Rice Cooker","kitchen",14900,"🍚"],["Party Box Speaker 200W","party",39900,"🔊"],["LED Disco Light Set","party",8900,"🪩"],["Professional Hair Dryer","salon",12900,"💇"],["Salon Styling Chair","salon",54900,"💺"]].map((p,i)=>({id:"d"+i,name:p[0],cat:p[1],price:p[2],emoji:p[3],desc:"Sample product — replace from the Admin page.",status:"current"}));
let P=null,S={theme:"luxury",banner:"",wa:"+94 71 4764863",phone:"+94 714764863",email:"tradecenteromega@gmail.com",addr:"",hero:"",cAcc:"",cBg:"",cFg:""},O=[],cart={},filt="all",db=null,usr=null,canAdmin=false,assets=null;
const $=id=>document.getElementById(id);
function h(t,a,...k){const e=document.createElement(t);for(const x in a||{})x.startsWith("on")?e[x]=a[x]:x=="class"?e.className=a[x]:e.setAttribute(x,a[x]);k.flat().forEach(c=>e.append(c instanceof Node?c:document.createTextNode(c)));return e}
const fmt=n=>"Rs. "+Number(n||0).toLocaleString();
const list=()=>P&&P.length?P:DEF;
function theme(){const r=document.documentElement,st=r.style;r.dataset.t=S.theme||"luxury";
["--acc","--bg","--fg","--card","--ln","--hero"].forEach(v=>st.removeProperty(v));
if(S.cAcc)st.setProperty("--acc",S.cAcc);if(S.cFg)st.setProperty("--fg",S.cFg);
if(S.cBg){st.setProperty("--bg",S.cBg);st.setProperty("--card","color-mix(in srgb,"+S.cBg+" 88%,#fff)");st.setProperty("--ln","color-mix(in srgb,"+S.cBg+" 75%,#fff)");st.setProperty("--hero","radial-gradient(ellipse at 70% 20%,color-mix(in srgb,"+(S.cAcc||"#d9ab4f")+" 25%,"+S.cBg+"),"+S.cBg+" 65%)")}
const hb=$("hero"),ok=/^(data:image\/|https:\/\/|images\/)/.test(S.hero||"");hb.style.backgroundImage=ok?'linear-gradient(#0007,#000b),url("'+S.hero+'")':"";hb.style.backgroundSize=ok?"cover":"";hb.style.backgroundPosition="center";
const p=$("promo");p.style.display=S.banner?"block":"none";p.textContent=S.banner||"";
const wa=(S.wa||"").replace(/\D/g,""),C=[];if(S.phone)C.push(h("a",{href:"tel:"+S.phone.replace(/[^\d+]/g,"")},"Phone: "+S.phone));if(wa)C.push(h("a",{href:"https://wa.me/"+wa,target:"_blank",rel:"noopener"},"WhatsApp: "+S.wa));if(S.email)C.push(h("a",{href:"mailto:"+S.email},"Email: "+S.email));if(S.addr)C.push(h("span",{},S.addr));
$("ct").replaceChildren(...C)}
function card(p,arch){const img=p.img&&/^(https:\/\/|data:image\/|images\/)/.test(p.img)?h("img",{src:p.img,alt:p.name,loading:"lazy"}):p.emoji||CATS[p.cat]?.[1]||"✨";
return h("div",{class:"pc rv"+(arch?" arch":"")},arch?h("span",{class:"tag"},"Previous"):"",h("div",{class:"pi"},img),h("div",{class:"pb"},h("small",{},CATS[p.cat]?.[0]||""),h("h3",{},p.name),h("p",{},p.desc||""),h("div",{class:"pr"},h("b",{},fmt(p.price)),h("button",{onclick:()=>add(p)},arch?"Enquire":"Add"))))}
function shop(){const L=list();$("cats").replaceChildren(...Object.entries(CATS).map(([k,v])=>h("div",{class:"cat",onclick:()=>{filt=k;shop();location.hash="shop"}},h("i",{},v[1]),h("h3",{},v[0]),h("p",{},v[2]))));
$("tabs").replaceChildren(...[["all","All"],...Object.entries(CATS).map(([k,v])=>[k,v[0]])].map(([k,n])=>h("button",{class:filt==k?"on":"",onclick:()=>{filt=k;shop()}},n)));
const cur=L.filter(p=>p.status!="previous"&&(filt=="all"||p.cat==filt)),old=L.filter(p=>p.status=="previous");
$("gr").replaceChildren(...cur.map(p=>card(p)));$("pg").replaceChildren(...(old.length?old.map(p=>card(p,1)):[h("p",{style:"grid-column:1/-1;text-align:center;color:var(--mut)"},"Our previous collection will appear here soon.")]));reveal();cnt()}
function reveal(){const io=new IntersectionObserver(es=>es.forEach(e=>{if(e.isIntersecting){e.target.classList.add("in");io.unobserve(e.target)}}),{threshold:.1});document.querySelectorAll(".rv:not(.in)").forEach(e=>io.observe(e))}
function cnt(){$("cb").textContent="Order ("+Object.values(cart).reduce((a,c)=>a+c.q,0)+")"}
function add(p){cart[p.id]=cart[p.id]||{p,q:0};cart[p.id].q++;cnt();openCart()}
function openCart(){const ids=Object.keys(cart),m=$("md");let tot=0;
const items=ids.map(i=>{const c=cart[i];tot+=c.p.price*c.q;return h("div",{class:"ci"},h("span",{},c.p.name+" × "+c.q),h("span",{},fmt(c.p.price*c.q)),h("button",{style:"background:none;border:0;color:var(--acc);cursor:pointer",onclick:()=>{delete cart[i];cnt();openCart()}},"✕"))});
const f={n:h("input",{placeholder:"Full name"}),t:h("input",{placeholder:"Phone number",type:"tel"}),a:h("textarea",{rows:3,placeholder:"Delivery address"})};
const msg=h("p",{style:"margin-top:12px;color:var(--acc)"});
m.replaceChildren(h("h2",{},"Your Order"),...(items.length?items:[h("p",{style:"color:var(--mut)"},"Your order is empty. Add products from the collection.")]),h("div",{class:"ci"},h("b",{},"Total"),h("b",{},fmt(tot))),h("label",{},"Name"),f.n,h("label",{},"Phone"),f.t,h("label",{},"Delivery address"),f.a,
h("div",{style:"display:flex;gap:10px;margin-top:18px"},h("button",{class:"btn",style:"animation:none",onclick:async()=>{if(!ids.length||!f.n.value||!f.t.value||!f.a.value){msg.textContent="Please add items and fill in all details.";return}
const o={name:f.n.value,phone:f.t.value,addr:f.a.value,items:ids.map(i=>({n:cart[i].p.name,q:cart[i].q,pr:cart[i].p.price})),total:tot,ts:Date.now(),status:"new"};
let saved=false;try{if(ON){await addDoc(collection(fdb,"orders"),o);saved=true}}catch(e){}
const txt="New order from "+o.name+" ("+o.phone+")\n"+o.items.map(x=>x.n+" × "+x.q).join("\n")+"\nTotal: "+fmt(tot)+"\nAddress: "+o.addr;
cart={};cnt();const wa=(S.wa||"").replace(/\D/g,"");
m.replaceChildren(h("h2",{},saved?"Thank you!":"Almost done"),h("p",{},saved?"Your order has been received. We will call you to confirm delivery.":"Please send your order to us on WhatsApp to confirm it."),...(wa?[h("a",{class:"btn",style:"margin-top:16px;animation:none",href:"https://wa.me/"+wa+"?text="+encodeURIComponent(txt),target:"_blank",rel:"noopener"},"Send on WhatsApp")]:[h("p",{style:"margin-top:10px"},"Please call us to confirm: "+(S.phone||""))]),h("button",{class:"btn o",style:"margin:16px 0 0 10px;animation:none",onclick:()=>$("ov").classList.remove("on")},"Close"))}},"Place Order"),h("button",{class:"btn o",style:"animation:none",onclick:()=>$("ov").classList.remove("on")},"Close")),msg);$("ov").classList.add("on")}
$("cb").onclick=openCart;
/* ---------- ADMIN ---------- */
const KEY="omega_draft";
async function sha(s){const b=await crypto.subtle.digest("SHA-256",new TextEncoder().encode(s));return[...new Uint8Array(b)].map(x=>x.toString(16).padStart(2,"0")).join("")}
function save(){try{localStorage.setItem(KEY,JSON.stringify({settings:S,products:P}))}catch(e){}}
function draft(){try{const k=JSON.parse(localStorage.getItem(KEY));if(k){S=k.settings;P=k.products}}catch(e){}}
function small(f,m=700,q=.75){return new Promise(r=>{const i=new Image,u=URL.createObjectURL(f);i.onload=()=>{const s=Math.min(1,m/Math.max(i.width,i.height)),c=document.createElement("canvas");c.width=i.width*s;c.height=i.height*s;c.getContext("2d").drawImage(i,0,0,c.width,c.height);r(c.toDataURL("image/jpeg",q))};i.src=u})}
function adm(){const A=$("admin");
if(!canAdmin){const em=h("input",{type:"email",placeholder:"Admin email"}),pw=h("input",{type:"password",placeholder:"Password"}),m=h("p",{style:"color:var(--acc);margin-top:10px"});
A.replaceChildren(h("h1",{style:"font-size:42px"},"Admin Login"),h("label",{},"Email"),em,h("label",{},"Password"),pw,h("button",{class:"btn",style:"margin-top:16px;animation:none",onclick:async()=>{if(!ON){m.textContent="Firebase is not connected yet.";return}try{await signInWithEmailAndPassword(auth,em.value,pw.value)}catch(e){m.textContent="Login failed: wrong email or password"}}},"Login"),m,h("p",{style:"margin-top:20px"},h("a",{href:"#",style:"color:var(--acc)"},"← Back to website")));return}
const fl={n:h("input"),c:h("select",{},...Object.entries(CATS).map(([k,v])=>h("option",{value:k},v[0]))),p:h("input",{type:"number"}),s:h("select",{},h("option",{value:"current"},"Current collection"),h("option",{value:"previous"},"Previous products")),d:h("textarea",{rows:2}),u:h("input",{placeholder:"https://… or images/name.jpg (optional)"}),f:h("input",{type:"file",accept:"image/*"})};
const setS=p=>{S={...S,...p};theme();adm();if(ON)setDoc(doc(fdb,"settings","site"),S).catch(e=>alert("Save failed: "+e.message))};
const inp=(k,ph)=>{const i=h("input",{placeholder:ph,value:S[k]||""});return h("div",{style:"display:flex;gap:8px;margin-bottom:8px"},i,h("button",{class:"btn o",style:"animation:none;padding:8px 18px",onclick:()=>setS({[k]:i.value})},"Save"))};
const L=P||[],bf=h("input",{type:"file",accept:"image/*"}),col=(k,l,d)=>{const i=h("input",{type:"color",value:S[k]||d,style:"width:70px;height:40px;padding:2px"});i.onchange=()=>setS({[k]:i.value});return h("div",{},h("label",{},l),i)};
A.replaceChildren(h("div",{style:"display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:10px"},h("h1",{style:"font-size:42px"},"Admin Dashboard"),h("span",{},h("a",{href:"#",class:"btn o",style:"animation:none"},"View website")," ",h("button",{class:"btn o",style:"animation:none",onclick:()=>signOut(auth)},"Logout"))),
h("p",{style:"color:var(--mut);margin:14px 0"},"Every change saves instantly to your live website."),
h("h2",{},"Season theme"),h("div",{class:"th"},...Object.entries(THEMES).map(([k,v])=>h("button",{class:S.theme==k?"on":"",onclick:()=>setS({theme:k,cAcc:"",cBg:"",cFg:""})},h("i",{style:"background:"+v[1]}),v[0]))),
h("h2",{},"Colours (any colour you like)"),h("div",{style:"display:flex;gap:24px;flex-wrap:wrap;align-items:flex-end"},col("cAcc","Accent colour","#d9ab4f"),col("cBg","Background","#0b0b0c"),col("cFg","Text colour","#f3efe6"),h("button",{class:"btn o",style:"animation:none",onclick:()=>setS({cAcc:"",cBg:"",cFg:""})},"Reset colours")),
h("h2",{},"Homepage banner image"),h("p",{style:"color:var(--mut);font-size:14px"},"Upload a wide picture (about 1920×900) to show behind the OMEGA title."),bf,h("div",{style:"margin-top:10px"},h("button",{class:"btn",style:"animation:none",onclick:async()=>{if(bf.files[0])setS({hero:await small(bf.files[0],1400,.7)})}},"Upload banner")," ",h("button",{class:"btn o",style:"animation:none",onclick:()=>setS({hero:""})},"Remove banner")),
h("h2",{},"Sale banner & contact"),inp("banner","Banner text, e.g. NEW YEAR SALE — up to 30% off"),inp("wa","WhatsApp number with country code, e.g. 94771234567"),inp("phone","Shop phone"),inp("email","Shop email"),inp("addr","Shop address"),
h("h2",{},"Add product"),h("div",{class:"f2"},h("div",{},h("label",{},"Name"),fl.n),h("div",{},h("label",{},"Category"),fl.c),h("div",{},h("label",{},"Price (Rs.)"),fl.p),h("div",{},h("label",{},"Section"),fl.s)),h("label",{},"Description"),fl.d,h("label",{},"Photo upload"),fl.f,h("label",{},"or photo link / path"),fl.u,
h("button",{class:"btn",style:"margin-top:16px;animation:none",onclick:async()=>{if(!fl.n.value)return alert("Enter a name");let img=fl.u.value;if(fl.f.files[0])img=await small(fl.f.files[0]);try{await addDoc(collection(fdb,"products"),{name:fl.n.value,cat:fl.c.value,price:+fl.p.value||0,status:fl.s.value,desc:fl.d.value,img,ts:Date.now()})}catch(e){alert("Save failed: "+e.message)}}},"Add product"),
h("h2",{},"Products ("+L.length+")"),...(L.length?L.map(p=>h("div",{class:"row"},h("span",{},p.name+" — "+fmt(p.price)+" · "+(p.status=="previous"?"Previous":"Current")),h("span",{},h("button",{onclick:()=>updateDoc(doc(fdb,"products",p.id),{status:p.status=="previous"?"current":"previous"})},"Move to "+(p.status=="previous"?"current":"previous"))," ",h("button",{onclick:()=>{if(confirm("Delete "+p.name+"?"))deleteDoc(doc(fdb,"products",p.id))}},"Delete")))):[h("p",{style:"color:var(--mut)"},"No products yet — the website shows sample items until you add your first one.")]),h("h2",{},"Customer orders ("+O.length+")"),...(O.length?O.map(o=>h("div",{class:"row"},h("span",{},o.name+" · "+o.phone+" · "+fmt(o.total)+" · "+o.items.map(x=>x.n+"×"+x.q).join(", ")+" · "+o.addr),h("button",{onclick:()=>updateDoc(doc(fdb,"orders",o.id),{status:o.status=="done"?"new":"done"})},o.status=="done"?"✓ Done":"Mark done"))):[h("p",{style:"color:var(--mut)"},"No orders yet.")]))}
function route(){const a=location.hash=="#admin";$("store").style.display=a?"none":"";$("admin").style.display=a?"block":"none";if(a)adm();else shop();scrollTo(0,0)}
addEventListener("hashchange",route);
const mergeS=d=>{S={...S,...Object.fromEntries(Object.entries(d||{}).filter(([k,v])=>v!==""))}};
(async()=>{try{const d=await(await fetch("data.json",{cache:"no-store"})).json();mergeS(d.settings);P=d.products&&d.products.length?d.products:null}catch(e){}
theme();route();if(!ON)return;
let uo=null;onAuthStateChanged(auth,u=>{canAdmin=!!u;if(uo){uo();uo=null}if(u)uo=onSnapshot(query(collection(fdb,"orders"),orderBy("ts","desc")),q=>{O=q.docs.map(d=>({id:d.id,...d.data()}));if(location.hash=="#admin")adm()},()=>{});if(location.hash=="#admin")adm()});
onSnapshot(doc(fdb,"settings","site"),d=>{if(d.exists()){S={...S,...d.data()};theme();if(location.hash=="#admin")adm()}},()=>{});
onSnapshot(collection(fdb,"products"),q=>{const a=q.docs.map(d=>({id:d.id,...d.data()})).sort((a,b)=>(b.ts||0)-(a.ts||0));P=a.length?a:null;if(location.hash=="#admin")adm();else shop()},()=>{});
})();
window.openCart=openCart;
</script></body></html>
