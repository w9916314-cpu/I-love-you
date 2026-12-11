
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<meta name="theme-color" content="#10001d">
<title>FTAYTA STORE</title>
<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800;900&display=swap" rel="stylesheet">
<style>
:root{--bg:#08020f;--panel:#12091d;--purple:#a000ff;--pink:#ed00ff;--gold:#ffd34d;--green:#00ed78}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:#fff;font-family:Cairo,sans-serif;padding-bottom:100px;overflow-x:hidden}
button,input,textarea,select{font:inherit}
button{cursor:pointer}
.hidden{display:none!important}
#fx{position:fixed;inset:0;z-index:-1;overflow:hidden;background:radial-gradient(ellipse at 50% 0%,#43005e,transparent 55%),#08020f;pointer-events:none}
.glow{position:absolute;width:420px;height:420px;border-radius:50%;filter:blur(100px);opacity:.28;animation:float 10s infinite alternate}
.g1{background:#a000ff;top:-150px;left:-150px}
.g2{background:#4b00ff;top:650px;right:-180px;animation-delay:-4s}
@keyframes float{to{transform:translate(120px,150px) scale(1.3)}}
.spark{position:absolute;width:3px;height:3px;border-radius:50%;background:white;box-shadow:0 0 12px 4px #c000ff;animation:rise linear infinite}
@keyframes rise{from{transform:translateY(110vh);opacity:0}20%{opacity:1}to{transform:translateY(-20px);opacity:0}}
.app{max-width:1050px;margin:auto;padding:10px 13px}
header{height:145px;display:flex;align-items:center;justify-content:center;position:relative;border-bottom:1px solid #8716bd}
.brand{text-align:center}
.brand .crown{font-size:37px;color:var(--gold);filter:drop-shadow(0 0 12px gold)}
.brand h1{font-size:clamp(32px,7vw,55px);margin:0;font-weight:900;font-style:italic;text-shadow:0 0 8px white,0 0 20px #ec00ff,0 0 45px #9900ff;animation:shine 2s infinite alternate}
.brand small{color:var(--gold);letter-spacing:4px;font-weight:900}
@keyframes shine{to{text-shadow:0 0 15px white,0 0 35px #ff00ff,0 0 65px #9700ff}}
.profile{position:absolute;left:0;top:17px;border:1px solid var(--purple);border-radius:30px;padding:7px 10px;font-size:11px;background:#10091c}
.menuTop{position:absolute;right:0;top:20px;background:linear-gradient(140deg,#b000ff,#39005e);border:1px solid #e000ff;border-radius:17px;color:white;width:52px;height:52px;font-size:25px;box-shadow:0 0 20px #9b00ff}
.panel{position:relative;overflow:hidden;background:linear-gradient(145deg,#170d25ed,#090510ed);border:1px solid #8c1bd0;border-radius:20px;padding:16px;margin:13px 0;box-shadow:0 0 18px #8b00ca30,inset 0 0 22px #9a00ff0c}
.panel h2,.panel h3{margin:0 0 13px}
.page{display:none}.page.active{display:block;animation:appear .3s}
@keyframes appear{from{opacity:0;transform:translateY(8px)}to{opacity:1;transform:none}}
.stats{display:grid;grid-template-columns:repeat(2,1fr);gap:10px}
.stat{border:1px solid var(--c);border-radius:17px;text-align:center;padding:16px 7px;background:radial-gradient(ellipse at top,var(--shade),#090510 78%);box-shadow:0 0 15px color-mix(in srgb,var(--c),transparent 45%)}
.stat .ico{font-size:31px}.stat strong{display:block;font-size:27px}.stat small{font-size:12px}
.field{display:flex;flex-direction:column;gap:5px;margin:10px 0}
.field label{font-size:13px;color:#d9c4ee}
.field input,.field textarea,.field select{width:100%;padding:11px;background:#080510;border:1px solid #71329a;color:white;border-radius:10px;outline:none}
.field textarea{min-height:105px}
.row{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.btn{background:linear-gradient(100deg,#9a00ed,#4b007e);border:1px solid #d34aff;color:white;border-radius:11px;padding:10px 15px}
.btn.green{background:linear-gradient(100deg,#00a95b,#005b32);border-color:#00ed78}
.btn.gold{background:linear-gradient(100deg,#a87500,#523400);border-color:var(--gold)}
.btn.red{background:#901744;border-color:#ff4385}
.btn.full{width:100%}
.cards{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:11px}
.product,.payment{border:1px solid #8e1bd0;background:#10091c;border-radius:16px;padding:11px;text-align:center;overflow:hidden}
.product img,.payment img{width:100%;height:125px;object-fit:cover;border-radius:11px;margin-bottom:7px}
.product .emoji{font-size:42px}
.product h3{font-size:16px;margin:5px}
.product p{font-size:12px;color:#bda9ce;min-height:20px}
.price{color:var(--gold);font-size:22px;font-weight:900}
.stock{color:#00ed78;font-size:12px}
.preview{max-width:180px;max-height:140px;object-fit:contain;border:1px solid #a000ff;border-radius:12px;margin:8px 0}
.bottom{position:fixed;bottom:0;left:0;right:0;z-index:40;display:grid;grid-template-columns:repeat(5,1fr);background:#10091cf5;border-top:1px solid #a000ff;box-shadow:0 0 25px #a000ff55;padding:7px 5px calc(8px + env(safe-area-inset-bottom));backdrop-filter:blur(15px)}
.bottom button{background:none;border:0;color:#d5c0e7;padding:4px 1px;font-size:10px}
.bottom button span{display:block;font-size:22px}
.bottom button.active{color:#ed00ff;text-shadow:0 0 12px #d000ff}
.bottom button.active span{filter:drop-shadow(0 0 8px #d000ff)}
.dropdown{position:fixed;bottom:85px;right:12px;left:12px;max-width:500px;margin:auto;z-index:55;background:#13091e;border:1px solid #a000ff;border-radius:18px;padding:12px;box-shadow:0 0 30px #a000ff88}
.dropdown button{width:100%;text-align:right;padding:10px;color:white;background:none;border:0;border-radius:9px}
.dropdown button:hover{background:#520080}
.toast{position:fixed;bottom:95px;left:15px;z-index:100;background:#190a29;border:1px solid #c000ff;border-radius:12px;padding:12px 16px;box-shadow:0 0 20px #9000ff}
.auth{position:fixed;inset:0;z-index:80;background:#08020ff7;display:grid;place-items:center;padding:15px}
.authbox{width:min(420px,100%);padding:22px;border:1px solid #b000ff;border-radius:20px;background:#10091c;box-shadow:0 0 40px #a000ff66}
.authbox h1{text-align:center;text-shadow:0 0 20px #b000ff}
.announcement{display:none;align-items:center;gap:10px;border:2px solid var(--gold);background:#211020;padding:12px;border-radius:16px;margin:12px 0;box-shadow:0 0 18px #ffbf2855}
.announcement.show{display:flex}
.announcement .msg{flex:1}
.announcement b{color:var(--gold)}
.notification{display:flex;gap:12px;padding:12px;border:1px solid #5d237d;background:#10091c;border-radius:14px;margin:9px 0}
.nicon{width:40px;height:40px;border-radius:50%;display:grid;place-items:center;background:#480078;font-size:21px;flex-shrink:0}
.nbody{flex:1}.nbody small{display:block;color:#bda9ce;font-size:11px}
.badge{background:#ed1b37;color:white;border-radius:20px;padding:1px 6px;font-size:10px}
.modal{position:fixed;inset:0;z-index:90;background:#050009ed;display:grid;place-items:center;padding:18px}
.modalbox{width:min(440px,100%);padding:22px;border:1px solid #c000ff;border-radius:22px;background:#13091e;box-shadow:0 0 35px #b000ff88;text-align:center}
.codebox{margin:17px 0;padding:20px 10px;border:2px solid #00ed78;border-radius:15px;background:#001b12;color:#fff;font-size:20px;font-weight:900;letter-spacing:2px;word-break:break-all;box-shadow:0 0 12px #00ed78,0 0 30px #00ed7855}
table{border-collapse:collapse;width:100%;font-size:12px;white-space:nowrap}
th,td{padding:9px 6px;border-bottom:1px solid #342044;text-align:center}
.scroll{overflow:auto}
footer{text-align:center;color:#c6a2df;font-size:12px;padding:20px}
@media(min-width:700px){.stats{grid-template-columns:repeat(4,1fr)}.cards{grid-template-columns:repeat(3,1fr)}}
@media(max-width:380px){.brand h1{font-size:29px}.profile{font-size:9px}.row{grid-template-columns:1fr}.cards{gap:7px}}
</style>
</head>
<body>
<div id="fx"><div class="glow g1"></div><div class="glow g2"></div></div>

<div class="auth" id="auth">
 <div class="authbox">
  <div style="text-align:center;font-size:38px;color:gold">♛</div>
  <h1>FTAYTA STORE</h1>
  <p style="text-align:center;color:#ffd34d;letter-spacing:3px">DIGITAL STORE</p>
  <div id="loginForm">
   <div class="field"><label>اسم المستخدم أو البريد</label><input id="loginName" autocomplete="username"></div>
   <div class="field"><label>كلمة المرور</label><input id="loginPass" type="password" autocomplete="current-password"></div>
   <button class="btn full" onclick="login()">تسجيل الدخول</button>
   <p style="text-align:center;font-size:13px">ليس لديك حساب؟ <a href="#" onclick="showReg();return false" style="color:#e000ff">إنشاء حساب جديد</a></p>
  </div>
  <div id="regForm" class="hidden">
   <div class="field"><label>الاسم</label><input id="regName"></div>
   <div class="field"><label>اسم المستخدم</label><input id="regUser"></div>
   <div class="field"><label>رقم الهاتف</label><input id="regPhone"></div>
   <div class="field"><label>البريد الإلكتروني</label><input id="regEmail" type="email"></div>
   <div class="field"><label>كلمة المرور (6 أحرف على الأقل)</label><input id="regPass" type="password"></div>
   <button class="btn green full" onclick="register()">تأكيد إنشاء حساب جديد</button>
   <p style="text-align:center"><a href="#" onclick="showLogin();return false" style="color:#e000ff">العودة لتسجيل الدخول</a></p>
  </div>
 </div>
</div>

<div class="app hidden" id="app">
<header>
 <button class="menuTop" onclick="toggleMenu()">☰</button>
 <div class="brand"><div class="crown">♛</div><h1>FTAYTA STORE</h1><small>DIGITAL STORE</small></div>
 <div class="profile"><b id="headName">User</b><div style="color:#00ed78">Online 🟢</div></div>
</header>

<div class="announcement" id="announcement">
 <div style="font-size:27px">📢</div><div class="msg"><b id="annTitle"></b><div id="annText"></div></div>
 <button class="btn" onclick="dismissAnn()">×</button>
</div>

<div class="dropdown hidden" id="dropdown">
 <button onclick="go('store')">🛍 المنتجات</button>
 <button onclick="go('shipping')">💳 طرق الشحن</button>
 <button onclick="go('orders')">🧾 طلباتي</button>
 <div id="adminMenu" class="hidden">
  <hr style="border-color:#53206c">
  <button onclick="go('dashboard')">📊 لوحة التحكم</button>
  <button onclick="go('manageProducts')">📦 إضافة وإدارة المنتجات</button>
  <button onclick="go('manageUsers')">👥 المستخدمون</button>
  <button onclick="go('manageMessages')">📢 إرسال رسالة</button>
  <button onclick="go('manageShipping')">💳 إدارة طرق الشحن</button>
  <button onclick="go('manageAdmins')">♛ إضافة أدمن</button>
 </div>
 <button onclick="logout()">⇥ تسجيل الخروج</button>
</div>

<main>
<section class="page active" id="home">
 <div class="panel"><h2>أهلاً بك في FTAYTA STORE ✨</h2><p>متجرك الرقمي في مكان واحد.</p><button class="btn" onclick="go('store')">تصفح المنتجات</button></div>
 <div class="stats">
  <div class="stat" style="--c:#c000ff;--shade:#30004c"><div class="ico">📦</div><strong id="homeProducts">0</strong><small>المنتجات المتاحة</small></div>
  <div class="stat" style="--c:#00ed78;--shade:#00351e"><div class="ico">🛒</div><strong id="homeOrders">0</strong><small>طلباتي</small></div>
 </div>
 <div class="panel"><h3>أحدث المنتجات</h3><div class="cards" id="homeProductList"></div></div>
</section>

<section class="page" id="account">
 <div class="panel"><h2>👤 حسابي</h2>
  <div style="font-size:38px;color:var(--gold)" id="myBalance">$0</div>
  <p>رصيد الحساب</p><p>معرفك الشخصي: <b id="myId" style="color:var(--gold)"></b></p>
  <p>اسم المستخدم: <b id="myUsername"></b></p>
 </div>
</section>

<section class="page" id="notifications">
 <div class="panel"><h2>🔔 الإشعارات <span class="badge" id="notifCount">0</span></h2><div id="notificationList"></div></div>
</section>

<section class="page" id="settings">
 <div class="panel"><h2>⚙ الإعدادات</h2>
  <button class="btn" onclick="toggleSound()">🔊 تشغيل / إيقاف الصوت</button>
  <button class="btn gold" style="margin:5px" onclick="installApp()">تنزيل التطبيق على الهاتف 📲</button>
  <p style="font-size:12px;color:#c7b3d7">يمكنك إضافة المتجر إلى الشاشة الرئيسية ليظهر مثل التطبيقات.</p>
 </div>
</section>

<section class="page" id="store">
 <div class="panel"><h2>🛍 المنتجات المتاحة</h2><div class="cards" id="storeProducts"></div></div>
</section>

<section class="page" id="shipping">
 <div class="panel"><h2>💳 طرق الشحن</h2><div class="cards" id="shippingCards"></div></div>
</section>

<section class="page" id="orders">
 <div class="panel"><h2>🧾 طلباتي</h2><div id="myOrders"></div></div>
</section>

<section class="page" id="dashboard">
 <div class="stats">
  <div class="stat" style="--c:#c000ff;--shade:#30004c"><div class="ico">👥</div><strong id="sUsers">0</strong><small>المستخدمون</small></div>
  <div class="stat" style="--c:#00ed78;--shade:#00351e"><div class="ico">🛒</div><strong id="sOrders">0</strong><small>الطلبات</small></div>
  <div class="stat" style="--c:#168cff;--shade:#001d42"><div class="ico">📦</div><strong id="sProducts">0</strong><small>المنتجات</small></div>
  <div class="stat" style="--c:#ffbd35;--shade:#392000"><div class="ico">💰</div><strong id="sRevenue">$0</strong><small>إجمالي المبيعات</small></div>
 </div>
 <div class="panel"><h3>لوحة تحكم FTAYTA STORE</h3><p>إدارة المتجر والمنتجات والرسائل من هنا.</p></div>
</section>

<section class="page" id="manageProducts">
 <div class="panel"><h2>📦 إضافة منتج جديد</h2>
  <div class="field"><label>اسم المنتج</label><input id="pName"></div>
  <div class="field"><label>وصف المنتج</label><input id="pDesc"></div>
  <div class="row">
   <div class="field"><label>السعر</label><input id="pPrice" type="number" min="0"></div>
   <div class="field"><label>رمز المنتج</label><input id="pIcon" value="🎮"></div>
  </div>
  <div class="field"><label>أكواد المنتج (كل كود في سطر منفصل)</label><textarea id="pCodes" placeholder="CODE-001&#10;CODE-002&#10;CODE-003"></textarea></div>
  <div class="field"><label>صورة المنتج</label><input id="pImage" type="file" accept="image/*" onchange="previewFile(this,'pPreview')"><img id="pPreview" class="preview hidden"></div>
  <button class="btn green full" onclick="addProduct()">＋ حفظ المنتج والأكواد</button>
 </div>
 <div class="panel"><h3>المنتجات الحالية</h3><div class="cards" id="adminProducts"></div></div>
</section>

<section class="page" id="manageUsers">
 <div class="panel"><h2>👥 المستخدمون وإدارة الرصيد</h2><div class="scroll"><table><thead><tr><th>الاسم</th><th>ID</th><th>الرصيد</th><th>إضافة رصيد</th></tr></thead><tbody id="usersTable"></tbody></table></div></div>
</section>

<section class="page" id="manageMessages">
 <div class="panel"><h2>📢 إرسال رسالة وإشعار</h2>
  <div class="field"><label>إرسال إلى</label><select id="messageTarget"><option value="all">جميع المستخدمين</option></select></div>
  <div class="field"><label>عنوان الرسالة</label><input id="messageTitle"></div>
  <div class="field"><label>محتوى الرسالة</label><textarea id="messageText"></textarea></div>
  <div class="field"><label>مدة ظهور الرسالة العامة</label><select id="messageDuration"><option value="5">5 دقائق</option><option value="30">30 دقيقة</option><option value="60">ساعة</option><option value="1440">24 ساعة</option></select></div>
  <button class="btn gold full" onclick="sendMessage()">إرسال الرسالة</button>
 </div>
</section>

<section class="page" id="manageShipping">
 <div class="panel"><h2>💳 إضافة طريقة شحن</h2>
  <div class="field"><label>اسم الطريقة</label><input id="payName"></div>
  <div class="field"><label>الوصف أو التعليمات</label><textarea id="payDesc"></textarea></div>
  <div class="field"><label>صورة الطريقة أو QR</label><input id="payImage" type="file" accept="image/*" onchange="previewFile(this,'payPreview')"><img id="payPreview" class="preview hidden"></div>
  <button class="btn green full" onclick="addPayment()">＋ إضافة طريقة الشحن</button>
  <p style="font-size:12px;color:#c4b1d4">هذه الصفحة تعرض معلومات الشحن فقط ولا تؤكد استلام أي أموال.</p>
 </div>
 <div class="panel"><h3>طرق الشحن الحالية</h3><div id="adminPayments" class="cards"></div></div>
</section>

<section class="page" id="manageAdmins">
 <div class="panel"><h2>♛ إضافة أدمن عن طريق ID</h2>
  <div class="field"><label>ID المستخدم - 10 أرقام</label><input id="newAdminId" maxlength="10" inputmode="numeric"></div>
  <button class="btn gold full" onclick="promoteAdmin()">ترقية إلى أدمن</button>
  <div id="adminsList"></div>
 </div>
</section>
</main>
<footer>♛ FTAYTA STORE</footer>
</div>

<nav class="bottom hidden" id="bottomNav">
 <button id="navHome" onclick="go(current?.role==='admin'?'dashboard':'home',this)"><span>⌂</span><label id="homeLabel">الرئيسية</label></button>
 <button id="navMenu" onclick="toggleMenu()"><span>☰</span>القائمة</button>
 <button id="navNotif" onclick="go('notifications',this)"><span>🔔</span>الإشعارات <i class="badge" id="bottomBadge">0</i></button>
 <button id="navSettings" onclick="go('settings',this)"><span>⚙</span>الإعدادات</button>
 <button id="navAccount" onclick="go('account',this)"><span>👤</span>حسابي</button>
</nav>

<div class="modal hidden" id="purchaseModal">
 <div class="modalbox">
  <div style="font-size:45px">🎉</div>
  <h2 style="color:#00ed78">شكراً لشرائك!</h2>
  <p>تم إتمام طلبك بنجاح. هذا هو الكود الخاص بك:</p>
  <div class="codebox" id="deliveredCode"></div>
  <button class="btn green full" onclick="copyCode()">نسخ الكود</button>
  <button class="btn full" style="margin-top:9px" onclick="closePurchase()">إغلاق</button>
 </div>
</div>

<div class="toast hidden" id="toast"></div>

<script>
const KEY='FTAYTA_STORE_V2';
let db=JSON.parse(localStorage.getItem(KEY)||'null');
let current=null,sound=true,installPrompt=null,lastCode='';

if(!db){
 db={
  users:[{id:'2736589104',name:'Store Admin',username:'admin',email:'admin@ftayta.local',password:'demo123',balance:0,role:'admin'}],
  products:[],payments:[],orders:[],notifications:[],announcements:[]
 };
 save();
}
function save(){localStorage.setItem(KEY,JSON.stringify(db))}
function $(id){return document.getElementById(id)}
function esc(s){return String(s??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]))}
function beep(freq=650){
 if(!sound)return;
 try{
  let c=new AudioContext(),o=c.createOscillator(),g=c.createGain();
  o.connect(g);g.connect(c.destination);o.frequency.value=freq;g.gain.value=.025;o.start();
  g.gain.exponentialRampToValueAtTime(.001,c.currentTime+.2);o.stop(c.currentTime+.2);
 }catch(e){}
}
function toast(t){$('toast').textContent=t;$('toast').classList.remove('hidden');beep();setTimeout(()=>$('toast').classList.add('hidden'),2600)}
function showReg(){$('loginForm').classList.add('hidden');$('regForm').classList.remove('hidden')}
function showLogin(){$('regForm').classList.add('hidden');$('loginForm').classList.remove('hidden')}
function makeId(){
 let ids=new Set(db.users.map(u=>u.id)),id;
 do{id=String(Math.floor(1000000000+Math.random()*9000000000))}while(ids.has(id));
 return id;
}
function register(){
 let name=$('regName').value.trim(),username=$('regUser').value.trim();
 let phone=$('regPhone').value.trim(),email=$('regEmail').value.trim().toLowerCase(),password=$('regPass').value;
 if(!name||!username||!phone||!email||password.length<6)return toast('أكمل البيانات وتأكد من كلمة المرور');
 if(db.users.some(u=>u.email===email||u.username.toLowerCase()===username.toLowerCase()))return toast('اسم المستخدم أو البريد مستخدم بالفعل');
 current={id:makeId(),name,username,phone,email,password,balance:0,role:'user'};
 db.users.push(current);save();enter();
}
function login(){
 let n=$('loginName').value.trim().toLowerCase(),p=$('loginPass').value;
 let u=db.users.find(x=>(x.email.toLowerCase()===n||x.username.toLowerCase()===n)&&x.password===p);
 if(!u)return toast('بيانات الدخول غير صحيحة');
 current=u;enter();
}
function enter(){
 $('auth').classList.add('hidden');$('app').classList.remove('hidden');$('bottomNav').classList.remove('hidden');
 $('headName').textContent=current.name;
 $('adminMenu').classList.toggle('hidden',current.role!=='admin');
 $('homeLabel').textContent=current.role==='admin'?'لوحة التحكم':'الرئيسية';
 go(current.role==='admin'?'dashboard':'home');
}
function logout(){
 current=null;$('app').classList.add('hidden');$('bottomNav').classList.add('hidden');$('auth').classList.remove('hidden');showLogin();
}
function toggleMenu(){$('dropdown').classList.toggle('hidden')}
function go(id,btn){
 if(!current)return;
 let adminPages=['dashboard','manageProducts','manageUsers','manageMessages','manageShipping','manageAdmins'];
 if(current.role!=='admin'&&adminPages.includes(id))return toast('هذه الصفحة للإدارة فقط');
 document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
 $(id).classList.add('active');
 document.querySelectorAll('.bottom button').forEach(b=>b.classList.remove('active'));
 if(btn)btn.classList.add('active');
 if(id==='home'||id==='dashboard')$('navHome').classList.add('active');
 if(id==='notifications')$('navNotif').classList.add('active');
 if(id==='settings')$('navSettings').classList.add('active');
 if(id==='account')$('navAccount').classList.add('active');
 $('dropdown').classList.add('hidden');
 render();
}
function readFile(file){
 return new Promise((resolve,reject)=>{
  if(!file)return resolve('');
  if(file.size>2*1024*1024)return reject(Error('حجم الصورة يجب ألا يتجاوز 2MB'));
  let r=new FileReader();r.onload=()=>resolve(r.result);r.onerror=reject;r.readAsDataURL(file);
 });
}
function previewFile(input,id){
 let f=input.files[0],img=$(id);if(!f){img.classList.add('hidden');return}
 if(f.size>2*1024*1024){input.value='';return toast('حجم الصورة أكبر من 2MB')}
 let r=new FileReader();r.onload=()=>{img.src=r.result;img.classList.remove('hidden')};r.readAsDataURL(f);
}
async function addProduct(){
 let name=$('pName').value.trim(),desc=$('pDesc').value.trim(),price=Number($('pPrice').value);
 let codes=$('pCodes').value.split(/\r?\n/).map(x=>x.trim()).filter(Boolean);
 if(!name||$('pPrice').value===''||price<0||!Number.isFinite(price))return toast('أدخل اسم المنتج والسعر');
 if(!codes.length)return toast('أضف كوداً واحداً على الأقل للمنتج');
 try{
  let image=await readFile($('pImage').files[0]);
  db.products.push({id:Date.now(),name,desc,price,icon:$('pIcon').value||'🎮',image,codes});
  save();
  ['pName','pDesc','pPrice','pCodes','pImage'].forEach(id=>$(id).value='');
  $('pPreview').classList.add('hidden');render();toast('تمت إضافة المنتج والأكواد');
 }catch(e){toast(e.message)}
}
function productCard(p){
 let stock=(p.codes||[]).length;
 return `<div class="product">
 ${p.image?`<img src="${p.image}" alt="صورة المنتج">`:`<div class="emoji">${esc(p.icon)}</div>`}
 <h3>${esc(p.name)}</h3><p>${esc(p.desc)}</p>
 <div class="price">$${p.price}</div>
 <div class="stock">المتاح: ${stock}</div>
 <button class="btn green full" ${stock?'':'disabled'} onclick="buyProduct(${p.id})">${stock?'شراء الآن':'نفد المخزون'}</button>
 </div>`;
}
function buyProduct(id){
 let p=db.products.find(x=>x.id===id);
 if(!p||!p.codes||!p.codes.length)return toast('نفد المخزون');
 if(current.balance<p.price)return toast('رصيدك غير كافٍ لإتمام الشراء');
 if(!confirm('هل تريد تأكيد شراء '+p.name+'؟'))return;
 let code=p.codes.shift();
 current.balance-=p.price;
 let order={id:'FT'+Date.now(),userId:current.id,username:current.username,product:p.name,price:p.price,date:new Date().toLocaleString('ar-EG')};
 db.orders.push(order);
 db.notifications.push({userId:current.id,title:'تم الشراء بنجاح',text:'شكراً لشرائك '+p.name+'. يمكنك مشاهدة الكود في نافذة الطلب.',date:order.date,read:false});
 save();
 lastCode=code;
 $('deliveredCode').textContent=code;
 $('purchaseModal').classList.remove('hidden');
 beep(850);
 render();
}
function copyCode(){
 if(!lastCode)return;
 if(navigator.clipboard&&navigator.clipboard.writeText){
  navigator.clipboard.writeText(lastCode).then(()=>toast('تم نسخ الكود')).catch(()=>fallbackCopy());
 }else fallbackCopy();
}
function fallbackCopy(){
 let t=document.createElement('textarea');t.value=lastCode;document.body.appendChild(t);t.select();
 try{document.execCommand('copy');toast('تم نسخ الكود')}catch(e){toast('انسخ الكود يدوياً')}
 t.remove();
}
function closePurchase(){$('purchaseModal').classList.add('hidden');lastCode=''}
async function addPayment(){
 let name=$('payName').value.trim(),desc=$('payDesc').value.trim();
 if(!name)return toast('اكتب اسم طريقة الشحن');
 try{
  let image=await readFile($('payImage').files[0]);
  db.payments.push({id:Date.now(),name,desc,image});save();
  $('payName').value='';$('payDesc').value='';$('payImage').value='';$('payPreview').classList.add('hidden');
  render();toast('تمت إضافة الطريقة');
 }catch(e){toast(e.message)}
}
function paymentCard(p){
 return `<div class="payment">${p.image?`<img src="${p.image}">`:'<div style="font-size:38px">💳</div>'}<h3>${esc(p.name)}</h3><p>${esc(p.desc)}</p></div>`;
}
function sendMessage(){
 let target=$('messageTarget').value,title=$('messageTitle').value.trim(),text=$('messageText').value.trim();
 if(!title||!text)return toast('اكتب عنوان الرسالة ومحتواها');
 let recipients=target==='all'?db.users.filter(u=>u.role==='user'):[db.users.find(u=>u.id===target)].filter(Boolean);
 recipients.forEach(u=>db.notifications.push({userId:u.id,title,text,date:new Date().toLocaleString('ar-EG'),read:false}));
 if(target==='all')db.announcements.unshift({title,text,expires:Date.now()+Number($('messageDuration').value)*60000});
 save();render();toast('تم إرسال الرسالة');
}
function dismissAnn(){$('announcement').classList.remove('show')}
function promoteAdmin(){
 let id=$('newAdminId').value.trim();
 if(!/^\d{10}$/.test(id))return toast('اكتب ID مكوناً من 10 أرقام');
 let u=db.users.find(x=>x.id===id);
 if(!u)return toast('المستخدم غير موجود');
 u.role='admin';save();render();toast('تمت ترقية المستخدم');
}
function addBalance(id){
 let u=db.users.find(x=>x.id===id);if(!u)return;
 let amount=Number(prompt('أدخل قيمة الرصيد الافتراضي المراد إضافته:'));
 if(!Number.isFinite(amount)||amount<=0)return;
 u.balance+=amount;save();render();toast('تم تحديث الرصيد المحلي');
}
function deleteProduct(id){
 if(!confirm('هل تريد حذف المنتج؟'))return;
 db.products=db.products.filter(p=>p.id!==id);save();render();
}
function deletePayment(id){
 if(!confirm('هل تريد حذف طريقة الشحن؟'))return;
 db.payments=db.payments.filter(p=>p.id!==id);save();render();
}
function toggleSound(){sound=!sound;toast(sound?'تم تشغيل الصوت':'تم إيقاف الصوت')}
function render(){
 if(!current)return;
 let unread=db.notifications.filter(n=>n.userId===current.id&&!n.read).length;
 $('notifCount').textContent=unread;$('bottomBadge').textContent=unread;
 $('bottomBadge').style.display=unread?'inline':'none';
 $('notificationList').innerHTML=db.notifications.filter(n=>n.userId===current.id).slice().reverse().map(n=>
 `<div class="notification"><div class="nicon">✉</div><div class="nbody"><b>${esc(n.title)}</b><div>${esc(n.text)}</div><small>${esc(n.date)}</small></div></div>`
 ).join('')||'<p>لا توجد إشعارات.</p>';
 db.notifications.filter(n=>n.userId===current.id).forEach(n=>n.read=true);save();
 $('storeProducts').innerHTML=db.products.map(productCard).join('')||'<p>لا توجد منتجات حالياً.</p>';
 $('homeProductList').innerHTML=db.products.slice(0,4).map(productCard).join('')||'<p>لا توجد منتجات.</p>';
 $('homeProducts').textContent=db.products.length;
 $('homeOrders').textContent=db.orders.filter(o=>o.userId===current.id).length;
 $('shippingCards').innerHTML=db.payments.map(paymentCard).join('')||'<p>لا توجد طرق شحن.</p>';
 $('myOrders').innerHTML=db.orders.filter(o=>o.userId===current.id).slice().reverse().map(o=>
 `<div class="notification"><div class="nicon">🛒</div><div class="nbody"><b>${esc(o.product)}</b><small>رقم الطلب: ${esc(o.id)} — $${o.price}</small><small>${esc(o.date)}</small></div></div>`
 ).join('')||'<p>لا توجد طلبات حتى الآن.</p>';
 if(current.role==='user'){
  $('myBalance').textContent='$'+current.balance;$('myId').textContent=current.id;$('myUsername').textContent=current.username;
 }
 if(current.role==='admin'){
  $('sUsers').textContent=db.users.filter(u=>u.role==='user').length;
  $('sOrders').textContent=db.orders.length;$('sProducts').textContent=db.products.length;
  $('sRevenue').textContent='$'+db.orders.reduce((a,o)=>a+o.price,0);
  $('adminProducts').innerHTML=db.products.map(p=>
  `<div class="product">${p.image?`<img src="${p.image}">`:`<div class="emoji">${esc(p.icon)}</div>`}
  <h3>${esc(p.name)}</h3><p>الأكواد المتبقية: ${(p.codes||[]).length}</p>
  <button class="btn red full" onclick="deleteProduct(${p.id})">حذف المنتج</button></div>`).join('')||'<p>لا توجد منتجات.</p>';
  $('adminPayments').innerHTML=db.payments.map(p=>
  `<div class="payment">${p.image?`<img src="${p.image}">`:'💳'}<h3>${esc(p.name)}</h3><button class="btn red" onclick="deletePayment(${p.id})">حذف</button></div>`).join('')||'<p>لا توجد طرق.</p>';
  $('usersTable').innerHTML=db.users.map(u=>
  `<tr><td>${esc(u.name)}</td><td>${u.id}</td><td>$${u.balance}</td><td><button class="btn" onclick="addBalance('${u.id}')">إضافة</button></td></tr>`).join('');
  $('messageTarget').innerHTML='<option value="all">جميع المستخدمين</option>'+db.users.filter(u=>u.role==='user').map(u=>`<option value="${u.id}">${esc(u.name)} - ${u.id}</option>`).join('');
  $('adminsList').innerHTML=db.users.filter(u=>u.role==='admin').map(u=>`<div class="notification"><div class="nicon">♛</div><div class="nbody"><b>${esc(u.name)}</b><small>ID: ${u.id}</small></div></div>`).join('');
 }
 let a=db.announcements.find(x=>x.expires>Date.now());
 if(a){$('announcement').classList.add('show');$('annTitle').textContent=a.title;$('annText').textContent=a.text}
 else $('announcement').classList.remove('show');
}
function particles(){
 for(let i=0;i<35;i++){
  let p=document.createElement('i');p.className='spark';
  p.style.left=Math.random()*100+'%';p.style.animationDuration=(8+Math.random()*14)+'s';
  p.style.animationDelay=(-Math.random()*18)+'s';$('fx').appendChild(p);
 }
}
particles();

window.addEventListener('beforeinstallprompt',e=>{
 e.preventDefault();installPrompt=e;
});
async function installApp(){
 if(installPrompt){
  installPrompt.prompt();
  await installPrompt.userChoice;
  installPrompt=null;
  return;
 }
 if(/iphone|ipad|ipod/i.test(navigator.userAgent)){
  alert('لتثبيت FTAYTA STORE على الآيفون:\n1- افتح الموقع في Safari.\n2- اضغط زر المشاركة.\n3- اختر إضافة إلى الشاشة الرئيسية.\n4- اضغط إضافة.');
 }else{
  alert('افتح قائمة المتصفح ⋮ ثم اختر "إضافة إلى الشاشة الرئيسية" أو "تثبيت التطبيق" إذا ظهر الخيار.');
 }
}
setInterval(()=>{
 db.announcements=db.announcements.filter(a=>a.expires>Date.now());
 save();if(current)render();
},20000);
</script>
</body>
</html>
