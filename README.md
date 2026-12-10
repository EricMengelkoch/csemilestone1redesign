<!DOCTYPE html>
<html lang="en"><head><meta charset="UTF-8"><meta name="viewport" content="width=device-width, initial-scale=1">
<title>Gymshark Shopping Redesign Prototype (Revised)</title>
<style>
:root{--ink:#171717;--muted:#6b7280;--line:#e5e7eb;--paper:#f7f7f5;--lime:#d7ff3f;--red:#b42318;--green:#16794a}
*{box-sizing:border-box}body{margin:0;background:var(--paper);color:var(--ink);font:15px/1.45 Arial,sans-serif}
header{background:#111;color:white;padding:14px 5vw;display:flex;justify-content:space-between;align-items:center;gap:16px}
.logo{font-weight:900;letter-spacing:2px;font-size:22px}.topnote{font-size:12px;color:#c9c9c9}
main{max-width:1100px;margin:28px auto;padding:0 22px}.crumb{color:var(--muted);font-size:12px;margin-bottom:16px}
h1{font-size:30px;line-height:1.1;margin:5px 0 12px}h2{font-size:21px;margin:0 0 12px}h3{margin:10px 0 4px}
p{margin:7px 0}.muted{color:var(--muted)}.layout{display:grid;grid-template-columns:1.1fr 1fr;gap:28px}
.panel{background:white;border:1px solid var(--line);border-radius:12px;padding:22px}
.hero{background:linear-gradient(135deg,#222,#555);border-radius:12px;min-height:330px;color:white;display:flex;align-items:center;justify-content:center;text-align:center;padding:20px}
.product-art{background:#ececea;border-radius:10px;display:flex;justify-content:center;align-items:center;min-height:300px}
.thumb{height:150px;background:#e7e7e4;border-radius:8px;display:flex;align-items:center;justify-content:center;font-size:56px;filter:grayscale(1)}
.pill{display:inline-block;border:1px solid var(--line);border-radius:99px;padding:5px 10px;font-size:12px;margin:3px}
.price{font-size:24px;font-weight:800;margin:10px 0}
.btn{border:0;background:#111;color:white;padding:13px 18px;border-radius:7px;font-weight:700;cursor:pointer;font:inherit;font-weight:700}
.btn.primary{background:var(--lime);color:#111}.btn.ghost{background:white;color:#111;border:1px solid #bbb}.btn.small{padding:8px 12px;font-size:13px}
.row{display:flex;gap:10px;flex-wrap:wrap;align-items:center}
.sizes button{padding:10px 13px;background:white;border:1px solid #bbb;border-radius:6px;cursor:pointer;font:inherit;min-width:52px}
.sizes button.selected{border:2px solid #111;background:#f1f1ed;font-weight:800}
.sizes button.unavailable{color:#999;background:#f5f5f5;border-style:dashed}
.sizes button.unavailable small{display:block;font-size:10px}
label{display:block;font-size:12px;font-weight:700;margin:13px 0 5px}input{width:100%;padding:12px;border:1px solid #bbb;border-radius:6px;font:inherit;background:white}
.notice{padding:12px;border-radius:8px;background:#fff4e5;border:1px solid #f3d3a1;color:#754500;margin:12px 0}
.success{background:#eaf7ef;border:1px solid #b7e1c5;color:#145b36}.error{background:#fff0ef;border:1px solid #f0b8b4;color:#8b1e18}
.cards{display:grid;grid-template-columns:repeat(3,1fr);gap:14px}.item{background:white;border:1px solid var(--line);border-radius:10px;padding:14px;display:flex;flex-direction:column;gap:4px}
.stock{font-size:12px;font-weight:700;padding:3px 8px;border-radius:5px;display:inline-block;width:fit-content}
.stock.in{background:#eaf7ef;color:#145b36}.stock.out{background:#fff0ef;color:#8b1e18}
.filterbar{display:flex;gap:10px;align-items:center;flex-wrap:wrap;background:white;border:1px solid var(--line);border-radius:10px;padding:10px 14px}
.toggle{border:1px solid #111;background:white;border-radius:99px;padding:7px 13px;cursor:pointer;font:inherit;font-size:13px;font-weight:700}
.toggle.on{background:#111;color:white}
.fitbox{background:#f4f4f0;border-radius:8px;padding:10px 12px;font-size:13px;margin-top:8px}
.option{border:1px solid var(--line);border-radius:10px;padding:16px;margin-top:14px}
.option h2{font-size:17px}
.steps{display:flex;gap:7px;margin:18px 0}.steps span{height:5px;background:#ddd;flex:1;border-radius:5px}.steps span.active{background:#111}
.hidden{display:none}.summary{border-top:1px solid var(--line);padding-top:12px;margin-top:12px}.summary p{display:flex;justify-content:space-between}
.ok{color:var(--green);font-size:13px}
@media(max-width:760px){.layout{grid-template-columns:1fr}.cards{grid-template-columns:1fr}h1{font-size:25px}}
</style></head><body>
<header><div class="logo">GYMSHARK</div><div class="topnote">CSE 463 • REVISED PROTOTYPE (POST-TEST)</div><div>Bag <b id="bagCount">0</b></div></header>
<main><div class="crumb" id="crumb">HOME</div><div class="steps" id="steps"><span class="active"></span><span></span><span></span><span></span></div><div id="app"></div></main>
<script>
const P={
 co:{name:'Crest Oversized Hoodie',price:46,fit:'Oversized',rating:'4.1 ★ • 109 reviews',model:"6'0\" wearing Medium",mat:'80% cotton, 20% polyester',desc:'Designed for lifting and rest days. Soft brushed-back fleece with an adjustable drawcord hood and kangaroo pocket.',fitTip:'Roomy, dropped-shoulder fit. If you usually wear Medium, Small gives a relaxed oversized look; Large is extra loose.',sizes:{XS:1,S:1,M:0,L:1,XL:1}},
 pz:{name:'Power Zip Hoodie',price:44.80,fit:'Regular',rating:'4.3 ★ • 62 reviews',model:"6'1\" wearing Medium",mat:'60% cotton, 40% polyester',desc:'Full-zip training layer with a lined hood, side pockets and stretch cuffs for warm-ups and travel.',fitTip:'True to size. Choose your usual size.',sizes:{XS:1,S:1,M:1,L:0,XL:1}},
 ch:{name:'Crest Hoodie',price:40,fit:'Slim',rating:'4.0 ★ • 88 reviews',model:"5'11\" wearing Medium",mat:'80% cotton, 20% polyester',desc:'Close-fitting everyday hoodie with a ribbed hem and kangaroo pocket.',fitTip:'Slim fit. If you are between sizes, size up.',sizes:{XS:1,S:1,M:0,L:1,XL:1}}
};
const NAMES={XS:'XS',S:'Small',M:'Medium',L:'Large',XL:'XL'};
const SHIP=5,BUDGET=50,ORDER=['XS','S','M','L','XL'];
let state='home',pid='co',size='',target='',filterM=false,bag=null,msg='';
const money=n=>'$'+n.toFixed(2);
const app=document.getElementById('app');
function go(s){state=s;msg='';render();window.scrollTo(0,0)}
function openP(id){pid=id;size=(bag&&bag.pid===id)?bag.size:'';go('product')}
function reset(){state='home';pid='co';size='';target='';filterM=false;bag=null;msg='';render()}
function step(n){document.querySelectorAll('#steps span').forEach((e,i)=>e.classList.toggle('active',i<n))}
function sizeBtns(p,onAvail){return ORDER.map(s=>p.sizes[s]
  ?`<button class="${size===s?'selected':''}" onclick="${onAvail}('${s}')">${s}</button>`
  :`<button class="unavailable" onclick="tryUnavailable('${s}')" aria-label="${NAMES[s]}, sold out">${s}<small>Sold out</small></button>`).join('')}
function card(id){const p=P[id],m=p.sizes.M;return `<div class="item"><div class="thumb">🧥</div><h3>${p.name}</h3><p>${money(p.price)} • Black • ${p.fit}</p><span class="stock ${m?'in':'out'}">Medium: ${m?'In stock':'Sold out'}</span><p style="margin-top:8px"><button class="btn small" onclick="openP('${id}')">View product</button></p></div>`}
function render(){
 const p=P[pid];
 document.getElementById('bagCount').textContent=bag?1:0;
 document.getElementById('crumb').textContent={home:'HOME',listing:'HOME / MEN / HOODIES',product:'HOME / MEN / HOODIES / '+p.name.toUpperCase(),recover:'HOME / MEN / HOODIES / '+p.name.toUpperCase()+' / SIZE UNAVAILABLE',cart:'BAG',checkout:'CHECKOUT',complete:'ORDER COMPLETE'}[state];
 step({home:1,listing:1,product:2,recover:2,cart:3,checkout:4,complete:4}[state]);
 if(state==='home') app.innerHTML=`<div class="hero"><div><div class="pill" style="border-color:#aaa">TRAIN • REST • REPEAT</div><h1 style="font-size:42px">BUILT FOR<br>EVERY REP.</h1><p>Shop training essentials and everyday layers.</p><button class="btn primary" onclick="go('listing')">Shop men's hoodies</button></div></div>`;
 if(state==='listing'){const ids=Object.keys(P).filter(id=>!filterM||P[id].sizes.M);
  app.innerHTML=`<h1>Men's hoodies</h1><div class="filterbar"><span class="muted" style="font-size:13px">Showing: Black • Under $50</span><span style="flex:1"></span><span style="font-size:13px;font-weight:700">Size</span><button class="toggle ${filterM?'on':''}" aria-pressed="${filterM}" onclick="filterM=!filterM;render()">${filterM?'✓ ':''}Medium in stock</button></div><p class="muted" style="font-size:13px">${ids.length} of 3 hoodies${filterM?' have Medium in stock':''}.</p><div class="cards">${ids.map(card).join('')}</div><p><button class="btn ghost" onclick="go('home')">Back</button></p>`}
 if(state==='product') app.innerHTML=`<div class="layout"><div><div class="product-art"><div style="font-size:110px;filter:grayscale(1)">🧥</div></div><p class="muted">Product image represented by a neutral apparel placeholder in this prototype.</p></div><div><span class="pill">${p.rating}</span><h1>${p.name}</h1><div class="price">${money(p.price)}</div><p>${p.desc}</p><p><b>Materials:</b> ${p.mat}</p><label>Color</label><div class="sizes"><button class="selected">Black</button></div><label>Choose size</label><div class="sizes row">${sizeBtns(p,'pick')}</div><div class="fitbox"><b>Fit: ${p.fit}.</b> ${p.fitTip}<br><span class="muted">Model: ${p.model}</span></div><p id="msg" class="${msg?'notice error':'muted'}" style="${msg?'':'min-height:1em'}">${msg||(size?'Selected: '+NAMES[size]+'.':'')}</p><div class="notice">Free returns within 30 days. Shipping is $5.00, charged separately from the item price.</div><button class="btn primary" onclick="addToBag()">Add to bag</button> <button class="btn ghost" onclick="go('listing')">Back to results</button></div></div>`;
 if(state==='recover'){const alts=Object.keys(P).filter(id=>id!==pid&&P[id].sizes[target]&&P[id].price<BUDGET);
  const avail=ORDER.filter(s=>p.sizes[s]);
  app.innerHTML=`<div class="panel"><h1>${NAMES[target]} is sold out in the ${p.name}</h1><div class="notice error"><b>Nothing was added to your bag.</b> Your product and color (Black) are saved. Choose how you'd like to continue:</div>
  <div class="option"><h2>Option 1 — Keep this hoodie, choose another size</h2><p class="muted">${p.name} • Black • ${money(p.price)}</p><div class="sizes row">${avail.map(s=>`<button onclick="pickAlt('${s}')">${NAMES[s]}</button>`).join('')}</div><div class="fitbox"><b>Fit: ${p.fit}.</b> ${p.fitTip}</div></div>
  <div class="option"><h2>Option 2 — Keep size ${NAMES[target]}, choose a similar hoodie</h2>${alts.length?alts.map(id=>`<div class="row" style="justify-content:space-between;border-top:1px solid var(--line);padding-top:10px;margin-top:10px"><div><b>${P[id].name}</b><br><span class="muted">${money(P[id].price)} • Black • ${P[id].fit} • </span><span class="stock in">${NAMES[target]}: In stock</span></div><div class="row"><button class="btn primary small" onclick="addOther('${id}')">Add ${NAMES[target]} to bag</button><button class="btn ghost small" onclick="openP('${id}')">View details</button></div></div>`).join(''):'<p class="muted">No other black hoodies under $50 have this size in stock.</p>'}</div>
  <p style="margin-top:16px"><button class="btn ghost" onclick="go('product')">Back to product</button> <button class="btn ghost" onclick="go('listing')">Back to results</button></p></div>`}
 if(state==='cart'){const b=P[bag.pid];app.innerHTML=`<h1>Your bag</h1><div class="layout"><div class="panel"><div class="product-art"><div style="font-size:110px;filter:grayscale(1)">🧥</div></div></div><div class="panel"><h2>${b.name}</h2><p>Color: <b>Black</b></p><p>Size: <b>${NAMES[bag.size]}</b> <button class="btn ghost small" onclick="openP('${bag.pid}')">Edit</button></p><p>Quantity: <b>1</b></p><div class="summary"><p><span>Item price</span><b>${money(b.price)}</b></p><p class="ok" style="margin-top:-4px">✓ Item is under $50</p><p><span>Shipping (charged separately)</span><b>${money(SHIP)}</b></p><p><b>Order total</b><b>${money(b.price+SHIP)}</b></p></div><p class="muted">Shipping is simulated. Taxes are not calculated in this prototype.</p><button class="btn primary" onclick="go('checkout')">Continue to checkout</button> <button class="btn ghost" onclick="go('listing')">Continue shopping</button></div></div>`}
 if(state==='checkout'){const b=P[bag.pid];app.innerHTML=`<h1>Checkout</h1><div class="layout"><div class="panel"><h2>Delivery information</h2><label for="email">Email</label><input id="email" placeholder="alex@example.com"><label for="name">Full name</label><input id="name" placeholder="Alex Morgan"><label for="address">Address</label><input id="address" placeholder="123 Main Street"><div class="row"><div style="flex:1"><label for="city">City</label><input id="city" placeholder="Tempe"></div><div style="flex:1"><label for="zip">ZIP code</label><input id="zip" placeholder="85281"></div></div><label for="pay">Payment (simulated)</label><input id="pay" placeholder="4242 4242 4242 4242"><p class="muted">Use fictional information only. No payment is processed.</p><div id="checkoutError"></div><button class="btn primary" onclick="finish()">Place simulated order</button></div><div class="panel"><h2>Order review</h2><p><b>${b.name}</b></p><p>Black • Size ${NAMES[bag.size]} • Qty 1</p><div class="summary"><p><span>Item price</span><b>${money(b.price)}</b></p><p><span>Shipping</span><b>${money(SHIP)}</b></p><p><b>Order total</b><b>${money(b.price+SHIP)}</b></p></div><button class="btn ghost" onclick="go('cart')">Edit bag</button></div></div>`}
 if(state==='complete'){const b=P[bag.pid];app.innerHTML=`<div class="panel success" style="text-align:center;padding:45px"><div style="font-size:48px">✓</div><h1>Order confirmed</h1><p>Your simulated order <b>#GS-46308</b> is complete.</p><p>${b.name} • Black • Size ${NAMES[bag.size]}</p><p>Order total: <b>${money(b.price+SHIP)}</b> (item ${money(b.price)} + shipping ${money(SHIP)})</p><p class="muted">This is a prototype confirmation. No real order or charge was created.</p><button class="btn" onclick="reset()">Reset prototype</button></div>`}
}
function pick(s){size=s;msg='';render()}
function tryUnavailable(s){target=s;go('recover')}
function pickAlt(s){size=s;bag={pid,size:s};go('cart')}
function addOther(id){pid=id;size=target;bag={pid:id,size:target};go('cart')}
function addToBag(){if(!size){msg='Please choose a size before adding to your bag.';render();return}bag={pid,size};go('cart')}
function finish(){const ids=['email','name','address','city','zip'];const missing=ids.filter(id=>!document.getElementById(id).value.trim());if(missing.length){document.getElementById('checkoutError').innerHTML='<div class="notice error">Please complete all delivery fields before placing the order. Your bag and the fields you filled in are saved.</div>';document.getElementById(missing[0]).focus();return}go('complete')}
render();
</script></body></html>
