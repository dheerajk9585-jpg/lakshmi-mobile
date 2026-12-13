# lakshmi-mobile
LAKSHMI MOBILE - Online Mini Phone Store | i-18 Pro Mini
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="description" content="LAKSHMI MOBILE - i-18 Pro Mini order enquiry">
<title>LAKSHMI MOBILE | i-18 Pro Mini</title>
<style>
*{box-sizing:border-box}body{margin:0;background:#f2f2f2;color:#171717;font-family:Arial,sans-serif}
.top{background:#111;color:white;text-align:center;padding:9px;font-size:12px;letter-spacing:1px}
header{background:white;padding:17px 20px;border-bottom:1px solid #eee}
.brand{font-size:23px;font-weight:900;letter-spacing:1px}.brand span{color:#bd9419}.sub{font-size:10px;color:#777;letter-spacing:2px}
main{max-width:850px;margin:22px auto;padding:0 14px}.card{background:white;border:1px solid #e7e3d8;border-radius:15px;padding:20px;margin-bottom:16px}
.product{display:grid;grid-template-columns:1fr 1fr;gap:20px;align-items:center}
.photo{height:260px;border-radius:12px;background:linear-gradient(145deg,#eee8dc,#fff);display:grid;place-items:center}
.phone{height:210px;width:120px;border:5px solid #222;border-radius:23px;background:linear-gradient(135deg,#a71931,#28101a);box-shadow:10px 10px 22px #0003;position:relative}
.phone:after{content:'';position:absolute;top:12px;left:40px;width:32px;height:8px;border-radius:8px;background:#111}
.kicker{font-size:11px;color:#98740c;font-weight:bold;letter-spacing:1px}h1{font-size:34px;margin:12px 0}
.price{font-size:34px;font-weight:900;margin:16px 0}.muted{color:#666;font-size:13px;line-height:1.55}
.options{display:grid;grid-template-columns:1fr 1fr;gap:12px}.option{border:2px solid #ddd;border-radius:12px;padding:15px;cursor:pointer}
.option.selected{border-color:#219653;background:#f0fff5}.option strong{display:block;margin:9px 0}.amount{font-size:25px;font-weight:900}.green{color:#148445}
label{display:block;font-size:13px;font-weight:bold;margin:12px 0}
input,textarea{width:100%;padding:13px;border:1px solid #ccc;border-radius:8px;margin-top:6px;font:inherit}
textarea{min-height:75px}.btn{width:100%;padding:15px;background:#171717;color:white;border:0;border-radius:9px;font-weight:bold;font-size:15px;cursor:pointer}
.notice{background:#fff7dc;border:1px solid #ecd78c;border-radius:9px;padding:12px;font-size:12px;line-height:1.5;margin-top:15px}
footer{background:#111;color:#ddd;text-align:center;padding:22px;font-size:12px}footer b{color:#e8bd27}
@media(max-width:620px){.product,.options{grid-template-columns:1fr}.photo{height:230px}h1{font-size:30px}}
</style>
</head>
<body>
<div class="top">LAKSHMI MOBILE · MINI PHONE STORE</div>
<header><div class="brand">LAKSHMI <span>MOBILE</span></div><div class="sub">YOUR MINI PHONE STORE</div></header>
<main>
<section class="card product">
 <div class="photo" aria-label="Illustrative mini phone graphic"><div class="phone"></div></div>
 <div><div class="kicker">FEATURED PRODUCT</div><h1>i-18 Pro Mini</h1>
 <p class="muted">Compact mini phone. Confirm actual specifications, included accessories and warranty from the supplier before selling.</p>
 <div class="price">₹999</div><p class="muted">Delivery charges, if applicable, will be confirmed before dispatch.</p></div>
</section>
<section class="card">
 <h2>Choose payment option</h2>
 <div class="options">
  <label class="option selected" id="onlineCard"><input type="radio" name="pay" value="online" checked><strong>⚡ Full online payment</strong><span class="amount green">₹839</span><p class="muted">Save ₹160 on full online payment.</p></label>
  <label class="option" id="codCard"><input type="radio" name="pay" value="cod"><strong>🚚 Cash on Delivery</strong><span class="amount">₹100 + ₹699</span><p class="muted">Pay ₹100 advance and ₹699 to the delivery person. Total ₹799.</p></label>
 </div>
 <p id="summary" class="muted">Selected: Full online payment ₹839.</p>
</section>
<section class="card">
 <h2>Delivery details</h2><p class="muted">Enter your details and continue to WhatsApp to send your order request. The order is confirmed only after stock, delivery and payment details are checked.</p>
 <form id="order">
  <label>Full name<input id="name" required maxlength="80" autocomplete="name" placeholder="Your full name"></label>
  <label>Mobile number<input id="mobile" required inputmode="numeric" pattern="[0-9]{10}" maxlength="10" autocomplete="tel" placeholder="10-digit mobile number"></label>
  <label>Full address<textarea id="address" required maxlength="350" autocomplete="street-address" placeholder="House, street, area and landmark"></textarea></label>
  <label>PIN code<input id="pin" required inputmode="numeric" pattern="[0-9]{6}" maxlength="6" placeholder="6-digit PIN code"></label>
  <label>City / District<input id="city" required maxlength="80" placeholder="City / District"></label>
  <label>State<input id="state" required maxlength="60" placeholder="State"></label>
  <button class="btn" type="submit">ORDER ON WHATSAPP</button>
 </form>
 <div class="notice"><b>Payment note:</b> This button sends an order request only; it does not collect or verify payment. Do not send advance money until the order and a secure Razorpay payment link are confirmed. Never share OTP, UPI PIN or card PIN.</div>
</section>
<section class="card"><h2>Store information</h2><p class="muted">LAKSHMI MOBILE · Puraini, Madhepura, Bihar, India. Product specifications, stock, delivery charges, serviceable PIN codes, return/refund and warranty terms must be confirmed before accepting payment.</p></section>
</main>
<footer><b>LAKSHMI MOBILE</b><br>Mini Phone Store · India</footer>
<script>
const WA_NUMBER = "917858921857"; // India country code +91, digits only
function updatePayment(){
 const v=document.querySelector('input[name="pay"]:checked').value;
 document.getElementById('onlineCard').classList.toggle('selected',v==='online');
 document.getElementById('codCard').classList.toggle('selected',v==='cod');
 document.getElementById('summary').textContent=v==='online'
  ? 'Selected: Full online payment ₹839 (₹160 discount).'
  : 'Selected: COD — ₹100 advance + ₹699 on delivery = ₹799 total.';
}
document.querySelectorAll('input[name="pay"]').forEach(x=>x.addEventListener('change',updatePayment));
document.getElementById('order').addEventListener('submit',e=>{
 e.preventDefault();
 if(!e.target.reportValidity()) return;
 const payment=document.querySelector('input[name="pay"]:checked').value;
 const paymentText=payment==='online'
  ? 'Full online payment: ₹839 (₹160 discount from ₹999). Please share secure Razorpay payment instructions after confirming stock and delivery.'
  : 'COD: ₹100 advance payment first, then ₹699 at delivery. Total ₹799. Please share secure Razorpay link for the ₹100 advance after confirming stock and delivery.';
 const msg=[
  'LAKSHMI MOBILE - NEW ORDER REQUEST',
  'Product: i-18 Pro Mini',
  'Listed price: ₹999',
  paymentText,
  'Customer name: '+document.getElementById('name').value.trim(),
  'Customer mobile: '+document.getElementById('mobile').value.trim(),
  'Delivery address: '+document.getElementById('address').value.trim(),
  'PIN code: '+document.getElementById('pin').value.trim(),
  'City/District: '+document.getElementById('city').value.trim(),
  'State: '+document.getElementById('state').value.trim(),
  'Please confirm stock, actual product details, delivery availability and final charges.'
 ].join('\n');
 window.open('https://wa.me/'+WA_NUMBER+'?text='+encodeURIComponent(msg),'_blank','noopener');
});
</script>
</body>
</html>
