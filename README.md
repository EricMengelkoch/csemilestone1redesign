<!DOCTYPE html>
<html lang="en"><head><meta charset="UTF-8"><meta name="viewport" content="width=device-width, initial-scale=1">
<title>Gymshark Shopping Redesign Prototype</title>
<style>
:root{--ink:#171717;--muted:#6b7280;--line:#e5e7eb;--paper:#f7f7f5;--lime:#d7ff3f;--red:#b42318;--green:#16794a}
*{box-sizing:border-box}body{margin:0;background:var(--paper);color:var(--ink);font:15px/1.45 Arial,sans-serif}
header{background:#111;color:white;padding:14px 5vw;display:flex;justify-content:space-between;align-items:center;gap:16px}
.logo{font-weight:900;letter-spacing:2px;font-size:22px}.topnote{font-size:12px;color:#c9c9c9}
main{max-width:1100px;margin:28px auto;padding:0 22px}.crumb{color:var(--muted);font-size:12px;margin-bottom:16px}
h1{font-size:30px;line-height:1.1;margin:5px 0 12px}h2{font-size:21px;margin:0 0 12px}
p{margin:7px 0}.muted{color:var(--muted)}.layout{display:grid;grid-template-columns:1.1fr 1fr;gap:28px}
.panel{background:white;border:1px solid var(--line);border-radius:12px;padding:22px}
.hero{background:linear-gradient(135deg,#222,#555);border-radius:12px;min-height:330px;color:white;display:flex;align-items:center;justify-content:center;text-align:center;padding:20px}
.hoodie{width:100%;max-width:350px;height:310px;object-fit:contain;filter:drop-shadow(0 18px 20px #0005)}
.product-art{background:#ececea;border-radius:10px;display:flex;justify-content:center;align-items:center;min-height:370px}
.pill{display:inline-block;border:1px solid var(--line);border-radius:99px;padding:5px 10px;font-size:12px;margin:3px}
.price{font-size:24px;font-weight:800;margin:10px 0}.strike{color:#888;text-decoration:line-through;font-size:15px;font-weight:400;margin-left:7px}
.btn{border:0;background:#111;color:white;padding:13px 18px;border-radius:7px;font-weight:700;cursor:pointer}
.btn.primary{background:var(--lime);color:#111}.btn.ghost{background:white;color:#111;border:1px solid #bbb}.btn:disabled{opacity:.4;cursor:not-allowed}
.row{display:flex;gap:10px;flex-wrap:wrap;align-items:center}.sizes button,.colors button{padding:10px 13px;background:white;border:1px solid #bbb;border-radius:6px;cursor:pointer}
.sizes button.selected,.colors button.selected{border:2px solid #111;background:#f1f1ed;font-weight:800}
.sizes button.unavailable{color:#aaa;text-decoration:line-through;background:#f5f5f5}
label{display:block;font-size:12px;font-weight:700;margin:13px 0 5px}input,select{width:100%;padding:12px;border:1px solid #bbb;border-radius:6px;font:inherit;background:white}
.notice{padding:12px;border-radius:8px;background:#fff4e5;border:1px solid #f3d3a1;color:#754500;margin:12px 0}
.success{background:#eaf7ef;border:1px solid #b7e1c5;color:#145b36}.error{background:#fff0ef;border:1px solid #f0b8b4;color:#8b1e18}
.cards{display:grid;grid-template-columns:repeat(3,1fr);gap:14px}.item{background:white;border:1px solid var(--line);border-radius:10px;padding:14px}
.thumb{height:135px;background:#e7e7e4;border-radius:8px;display:flex;align-items:center;justify-content:center;font-size:46px}
.steps{display:flex;gap:7px;margin:18px 0}.steps span{height:5px;background:#ddd;flex:1;border-radius:5px}.steps span.active{background:#111}
footer{max-width:1100px;margin:25px auto;padding:0 22px 35px;color:#777;font-size:12px}
.hidden{display:none}.summary{border-top:1px solid var(--line);padding-top:12px;margin-top:12px}
@media(max-width:760px){.layout{grid-template-columns:1fr}.cards{grid-template-columns:1fr 1fr}h1{font-size:25px}}
</style></head><body>
<header><div class="logo">GYMSHARK</div><div class="topnote">CSE 463 • HUMAN-CENTERED REDESIGN PROTOTYPE</div><div>Bag <b id="bagCount">0</b></div></header>
<main><div class="crumb" id="crumb">HOME / MEN / HOODIES</div><div class="steps" id="steps"><span class="active"></span><span></span><span></span><span></span></div><div id="app"></div></main>

<script>
const app=document.getElementById('app'); let state='home',size='',color='Black',qty=1,bag=0,problemShown=false;
const product='Crest Oversized Hoodie',price=46;
function art(){return `<div class="product-art"><div style="font-size:110px;filter:grayscale(1)">🧥</div></div>`}
function step(n){document.querySelectorAll('#steps span').forEach((e,i)=>e.classList.toggle('active',i<n))}
function go(s){state=s;render()}
function reset(){state='home';size='';color='Black';qty=1;bag=0;problemShown=false;render()}
function render(){
 document.getElementById('bagCount').textContent=bag;
 const crumb={home:'HOME',listing:'HOME / MEN / HOODIES',product:'HOME / MEN / HOODIES / CREST',error:'PRODUCT / AVAILABILITY',cart:'BAG',checkout:'CHECKOUT',complete:'ORDER COMPLETE'}[state];
 document.getElementById('crumb').textContent=crumb;step(state==='home'?1:state==='listing'?1:state==='product'||state==='error'?2:state==='cart'?3:state==='checkout'?4:4);
 if(state==='home') app.innerHTML=`<div class="hero"><div><div class="pill" style="border-color:#aaa">TRAIN • REST • REPEAT</div><h1 style="font-size:42px">BUILT FOR<br>EVERY REP.</h1><p>Shop training essentials and everyday layers.</p><button class="btn primary" onclick="go('listing')">Shop men's hoodies</button></div></div>`;
 if(state==='listing') app.innerHTML=`<h1>Men's hoodies</h1><p class="muted">Find a comfortable layer for training and rest days.</p><div class="row"><span class="pill">Sort: Recommended</span><span class="pill">Color: Black</span><span class="pill">Price: Under $50</span><span class="pill">Fit: Oversized</span></div><div class="cards" style="margin-top:18px"><div class="item">${art()}<h3>Crest Oversized Hoodie</h3><p>$46 • Black • Oversized</p><button class="btn" onclick="go('product')">View product</button></div><div class="item"><div class="thumb">🧥</div><h3>Power Zip Hoodie</h3><p>$44.80 • Black</p><button class="btn ghost" onclick="go('product')">Compare</button></div><div class="item"><div class="thumb">🧥</div><h3>Crest Hoodie</h3><p>$40 • Black • Slim</p><button class="btn ghost" onclick="go('product')">Compare</button></div></div><p><button class="btn ghost" onclick="go('home')">Back</button></p>`;
 if(state==='product') app.innerHTML=`<div class="layout"><div>${art()}<p class="muted">Product image represented by a neutral apparel placeholder in this prototype.</p></div><div><span class="pill">4.1 ★ • 109 reviews</span><h1>${product}</h1><div class="price">$${price.toFixed(2)}</div><p>Designed for lifting and rest days. Soft brushed-back fleece with an adjustable drawcord hood and kangaroo pocket.</p><p><b>Fit:</b> Oversized</p><p><b>Model:</b> 6'0" wearing Medium</p><p><b>Materials:</b> 80% cotton, 20% polyester</p><label>Color</label><div class="colors"><button class="selected">Black</button></div><label>Choose size</label><div class="sizes"><button onclick="pick('XS')">XS</button><button onclick="pick('S')">S</button><button class="unavailable" onclick="go('error')">M</button><button onclick="pick('L')">L</button><button onclick="pick('XL')">XL</button></div><p class="muted">Medium is intentionally unavailable in this test scenario.</p><div class="notice">Free returns within 30 days. Standard delivery estimate shown at checkout.</div><button class="btn primary" onclick="addToBag()">Add to bag</button> <button class="btn ghost" onclick="go('listing')">Back to results</button><p id="msg" class="muted"></p></div></div>`;
 if(state==='error') app.innerHTML=`<div class="panel"><span class="pill">S4 • RECOVERY STATE</span><h1>Medium is currently unavailable</h1><div class="notice error"><b>We couldn't add this size.</b><br>Your product, color, and budget choices are still saved. Choose another available size to continue.</div><p><b>Saved selection:</b> ${product} • Black • Target size: Medium</p><div class="sizes"><button onclick="pick('S')">Small</button><button onclick="pick('L')">Large</button><button onclick="pick('XL')">XL</button></div><p><button class="btn ghost" onclick="go('product')">Return to product</button></p></div>`;
 if(state==='cart') app.innerHTML=`<h1>Your bag</h1><div class="layout"><div class="panel">${art()}</div><div class="panel"><h2>${product}</h2><p>Color: Black</p><p>Size: <b>${size||'Large'}</b> <button class="btn ghost" onclick="go('product')">Edit</button></p><p>Quantity: ${qty}</p><div class="summary"><p>Subtotal <b style="float:right">$46.00</b></p><p>Estimated shipping <b style="float:right">$5.00</b></p><p><b>Estimated total</b><b style="float:right">$51.00</b></p></div><p class="muted">Shipping is simulated. Taxes are not calculated in this prototype.</p><button class="btn primary" onclick="go('checkout')">Continue to checkout</button> <button class="btn ghost" onclick="go('listing')">Continue shopping</button></div></div>`;
 if(state==='checkout') app.innerHTML=`<h1>Checkout</h1><div class="layout"><div class="panel"><h2>Delivery information</h2><label>Email</label><input id="email" placeholder="alex@example.com"><label>Full name</label><input id="name" placeholder="Alex Morgan"><label>Address</label><input id="address" placeholder="123 Main Street"><div class="row"><div style="flex:1"><label>City</label><input id="city" placeholder="Tempe"></div><div style="flex:1"><label>ZIP code</label><input id="zip" placeholder="85281"></div></div><label>Payment (simulated)</label><input placeholder="4242 4242 4242 4242"><p class="muted">Use fictional information only. No payment is processed.</p><div id="checkoutError"></div><button class="btn primary" onclick="finish()">Place simulated order</button></div><div class="panel"><h2>Order review</h2><p>${product}</p><p>Black • Size ${size||'Large'} • Qty 1</p><div class="summary"><p>Subtotal <b style="float:right">$46.00</b></p><p>Shipping <b style="float:right">$5.00</b></p><p><b>Total</b><b style="float:right">$51.00</b></p></div><button class="btn ghost" onclick="go('cart')">Edit bag</button></div></div>`;
 if(state==='complete') app.innerHTML=`<div class="panel success" style="text-align:center;padding:45px"><div style="font-size:48px">✓</div><h1>Order confirmed</h1><p>Your simulated order <b>#GS-46308</b> is complete.</p><p>${product} • Black • Size ${size||'Large'}</p><p>Total: <b>$51.00</b></p><p class="muted">This is a prototype confirmation. No real order or charge was created.</p><button class="btn" onclick="reset()">Reset prototype</button></div>`;
}
function pick(s){size=s;if(state==='error'){bag=1;go('cart')}else{document.querySelectorAll('.sizes button').forEach(b=>b.classList.remove('selected'));event.target.classList.add('selected');document.getElementById('msg').textContent='Selected size: '+s+'. Select Add to bag to continue.'}}
function addToBag(){if(!size){go('error');return}bag=1;go('cart')}
function finish(){let ok=['email','name','address','city','zip'].every(id=>document.getElementById(id).value.trim());if(!ok){document.getElementById('checkoutError').innerHTML='<div class="notice error">Please complete all delivery fields before placing the order. Your bag and selections are saved.</div>';return}go('complete')}
render();
</script></body></html>
