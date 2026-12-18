<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>پرتال تخصصی اطلاعات</title>

<style>
@import url('https://fonts.googleapis.com/css2?family=Vazirmatn:wght@400;600;700;900&display=swap');

*{box-sizing:border-box;margin:0;padding:0}

body{
font-family:Vazirmatn,sans-serif;
background:#080d18;
color:#f1f5f9;
min-height:100vh;
padding:18px;
display:flex;
align-items:center;
justify-content:center;
}

.container{width:100%;max-width:650px}

.card{
background:#131d30;
border:1px solid #26354d;
border-radius:16px;
padding:24px;
margin-bottom:18px;
box-shadow:0 12px 35px #0005;
}

.header{
text-align:center;
border-top:4px solid #d5a23b;
}

h1{font-size:23px;margin:12px 0}
h2{font-size:19px;color:#e5bd64;margin-bottom:18px}

.muted{color:#94a3b8;font-size:13px}

.badge{
display:inline-block;
background:#27344b;
color:#e5c16b;
padding:6px 12px;
border-radius:7px;
font-size:11px;
margin-bottom:10px;
}

label{display:block;font-size:13px;margin:14px 0 7px}

input,textarea{
width:100%;
background:#0b1425;
border:1px solid #34445f;
border-radius:9px;
padding:13px;
color:white;
font-family:inherit;
font-size:16px;
outline:none;
}

button{
width:100%;
padding:13px;
border:0;
border-radius:9px;
background:#b88a35;
color:#111827;
font-family:inherit;
font-weight:900;
font-size:15px;
margin-top:16px;
cursor:pointer;
}

button:hover{background:#d6ad58}

.hidden{display:none!important}

.message{
background:#0b1628;
padding:15px;
border-radius:10px;
border-right:3px solid #c69a43;
margin-top:12px;
line-height:2;
overflow-wrap:anywhere;
}

.error{color:#ff7777;font-size:13px;margin-top:12px}

.info{
display:grid;
grid-template-columns:1fr 1fr;
gap:12px;
}

.info div{
background:#0c1628;
border:1px solid #26354d;
padding:14px;
border-radius:9px;
}

.info small{
display:block;
color:#94a3b8;
margin-bottom:7px;
}

.info strong{font-size:14px}

.timer{
font-size:42px;
font-weight:900;
text-align:center;
color:#e5bd64;
margin:22px 0;
direction:ltr;
}

.status{color:#e6bd62;font-size:13px}

footer{
text-align:center;
color:#64748b;
font-size:11px;
margin:20px 0;
}

@media(max-width:420px){
body{padding:12px}
.card{padding:18px}
h1{font-size:20px}
}
</style>
</head>

<body>
<div class="container">

<div class="card header">
<div class="badge">سامانه نمایشی مستقل</div>
<h1>پرتال تخصصی اطلاعات</h1>
<p class="muted">سامانه مدیریت اطلاعات و مکاتبات</p>
</div>

<!-- مرحله اول: ورود -->

<div class="card" id="login">

<h2>ورود به سامانه</h2>

<label>کد ملی / شناسه نمایشی</label>
<input id="national" placeholder="شناسه را وارد کنید">

<label>شماره تلفن همراه</label>
<input id="phone" type="tel" maxlength="11"
placeholder="09197079964">

<button onclick="checkLogin()">ورود به سامانه</button>

<p id="error" class="error"></p>

</div>

<!-- مرحله دوم: انتقال -->

<div class="card hidden" id="welcome">

<div class="badge">خوش آمدید</div>

<h2>مرضیه نادری</h2>

<div class="message">

مرضیه نادری عزیز،

شما به‌عنوان مهمان در حال انتقال به سامانه هستید.

<br>

وضعیت دسترسی: مهمان

<br>
وضعیت اتصال: برقرار

<br>
وضعیت امنیتی: فعال

<br>
زمان مجاز بازدید: ۶ دقیقه

</div>

<div class="timer" id="timer">06:00</div>

<p class="muted" style="text-align:center">
محیط کاربری نمایشی آماده ورود است.
</p>

<button onclick="showPersonnel()">ادامه به مرحله بعد</button>

</div>

<!-- مرحله سوم: کد پرسنلی -->

<div class="card hidden" id="personnel">

<h2>تأیید کد پرسنلی</h2>

<div class="message">
برای ادامه، کد پرسنلی نمایشی خود را وارد کنید.
</div>

<label>کد پرسنلی</label>

<input id="personCode"
type="password"
maxlength="4"
inputmode="numeric"
placeholder="کد چهار رقمی">

<button onclick="checkPersonnel()">تأیید و ادامه</button>

<p id="personError" class="error"></p>

</div>

<!-- مرحله چهارم: داشبورد اولیه -->

<div id="dashboard" class="hidden">

<div class="card">

<div class="badge">اطلاعات پرونده نمایشی</div>

<h2>مشخصات درخواست</h2>

<div class="info">

<div>
<small>شماره پرونده</small>
<strong>DEMO-1405-001</strong>
</div>

<div>
<small>وضعیت</small>
<strong class="status">در حال بررسی</strong>
</div>

<div>
<small>درخواست‌کننده</small>
<strong>مرضیه نادری</strong>
</div>

<div>
<small>نوع درخواست</small>
<strong>ثبت توضیحات</strong>
</div>

</div>

<button onclick="openChat()">ورود به بخش توضیحات</button>

</div>

<div class="card hidden" id="chat">

<h2>بخش توضیحات و مکاتبات</h2>

<p class="muted">
در این قسمت می‌توانید توضیحات خود را ثبت کنید.
</p>

<div id="messages">
<div class="message">
به بخش مکاتبات خوش آمدید.
</div>
</div>

<label>متن توضیحات</label>

<textarea id="text" rows="4"
placeholder="متن خود را وارد کنید..."></textarea>

<button onclick="sendMessage()">ثبت توضیحات</button>

</div>

<button onclick="logout()"
style="background:#26354d;color:white">
خروج از سامانه
</button>

</div>

<footer>
این سامانه یک نمونه مستقل و نمایشی است.
</footer>

</div>

<script>

const allowedPhone = "09197079964";

function hideAll(){
document.getElementById("login").classList.add("hidden");
document.getElementById("welcome").classList.add("hidden");
document.getElementById("personnel").classList.add("hidden");
document.getElementById("dashboard").classList.add("hidden");
}

function checkLogin(){

const phone = document.getElementById("phone").value.trim();

const error = document.getElementById("error");

if(phone !== allowedPhone){
error.innerText = "شماره تلفن واردشده مورد تأیید نیست.";
return;
}

error.innerText = "";

hideAll();

document.getElementById("welcome").classList.remove("hidden");

startTimer();

}

let countdown;

function startTimer(){

clearInterval(countdown);

let seconds = 360;

const timer = document.getElementById("timer");

countdown = setInterval(function(){

let minutes = Math.floor(seconds/60);
let remaining = seconds%60;

timer.innerText =
String(minutes).padStart(2,"0") + ":" +
String(remaining).padStart(2,"0");

seconds--;

if(seconds < 0){
clearInterval(countdown);
timer.innerText = "00:00";
}

},1000);

}

function showPersonnel(){

clearInterval(countdown);

hideAll();

document.getElementById("personnel").classList.remove("hidden");

}

function checkPersonnel(){

const code = document.getElementById("personCode").value;

if(code !== "1111"){

document.getElementById("personError").innerText =
"کد واردشده صحیح نیست.";

return;

}

document.getElementById("personError").innerText = "";

hideAll();

document.getElementById("dashboard").classList.remove("hidden");

}

function openChat(){

document.getElementById("chat").classList.remove("hidden");

document.getElementById("chat").scrollIntoView({
behavior:"smooth"
});

}

function sendMessage(){

const input = document.getElementById("text");

const value = input.value.trim();

if(!value)return;

const message = document.createElement("div");

message.className = "message";

const title = document.createElement("small");

title.innerText = "توضیحات ثبت‌شده";

const body = document.createElement("div");

body.innerText = value;

message.appendChild(title);

message.appendChild(body);

document.getElementById("messages").appendChild(message);

input.value = "";

}

function logout(){

clearInterval(countdown);

hideAll();

document.getElementById("login").classList.remove("hidden");

document.getElementById("phone").value = "";

document.getElementById("national").value = "";

document.getElementById("personCode").value = "";

document.getElementById("text").value = "";

document.getElementById("chat").classList.add("hidden");

document.getElementById("error").innerText = "";

document.getElementById("personError").innerText = "";

}

</script>

</body>
</html>
