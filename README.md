<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MKTBTNA - مكتبتنا التعليمية للأطفال</title>
<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;700;800&display=swap" rel="stylesheet">

<style>
body{
margin:0;
font-family:'Cairo',sans-serif;
background:#F5EFE6;
color:#222;
overflow-x:hidden;
}
header{
background:#C8A96A;
color:white;
padding:20px;
text-align:center;
font-size:24px;
font-weight:800;
}
.section{
padding:50px 20px;
max-width:900px;
margin:auto;
}
.hero{
text-align:center;
}
.hero img{
width:100%;
border-radius:20px;
margin-top:20px;
}
h1{
font-size:30px;
animation:fadeDown 1s ease;
}
.btn{
background:#C8A96A;
color:white;
padding:15px 30px;
border:none;
border-radius:12px;
font-size:18px;
cursor:pointer;
margin-top:20px;
transition:.3s;
}
.btn:hover{
background:#A8894F;
}
.packages .card{
background:white;
padding:20px;
border-radius:15px;
margin-bottom:20px;
box-shadow:0 5px 20px rgba(0,0,0,0.08);
cursor:pointer;
transition:.3s;
}
.packages .card:hover{
transform:scale(1.03);
}
.selected{
border:2px solid #C8A96A;
}
.countdown{
display:flex;
justify-content:center;
gap:15px;
margin:20px 0;
}
.countdown div{
background:#222;
color:white;
padding:10px;
border-radius:10px;
}
.faq-item{
border-bottom:1px solid #ddd;
padding:15px 0;
cursor:pointer;
}
.faq-answer{
display:none;
color:#555;
margin-top:10px;
}
.fixed-btn{
position:fixed;
bottom:0;
left:0;
right:0;
background:#A8894F;
color:white;
text-align:center;
padding:15px;
font-size:18px;
cursor:pointer;
}
@keyframes fadeDown{
from{opacity:0;transform:translateY(-30px);}
to{opacity:1;transform:translateY(0);}
}
</style>
</head>

<body>

<header>MKTBTNA - مكتبتنا التعليمية</header>

<section class="section hero">
<h1>خلي طفلك يتحرك ويتفاعل ويتعلم بدل ما يضيع وقته قدام الشاشة</h1>
<img src="https://images.unsplash.com/photo-1607746882042-944635dfe10e" alt="طفل يتعلم">
<button class="btn" onclick="scrollToPackages()">اطلب الآن</button>
</section>

<section class="section packages" id="packages">
<h2>اختر الباقة المناسبة</h2>

<div class="card" onclick="selectPackage(this,'81 فيديو - 99 جنيه')">
<strong>81 فيديو</strong>
<p>99 جنيه</p>
</div>

<div class="card" onclick="selectPackage(this,'126 فيديو - 149 جنيه')">
<strong>126 فيديو</strong>
<p>149 جنيه</p>
</div>

<div class="card" onclick="selectPackage(this,'205 فيديو - 199 جنيه')">
<strong>205 فيديو</strong>
<p>199 جنيه</p>
</div>

<p id="selectedText" style="color:#A8894F;font-weight:bold;"></p>

<div class="countdown">
<div><span id="hours">02</span><br>ساعة</div>
<div><span id="minutes">59</span><br>دقيقة</div>
<div><span id="seconds">30</span><br>ثانية</div>
</div>

</section>

<section class="section">
<h2>كل ما تحتاج معرفته قبل الشراء</h2>

<div class="faq-item" onclick="toggleFaq(this)">
هل تعمل الحلقات على أي موبايل؟
<div class="faq-answer">نعم تعمل على جميع أجهزة الأندرويد والآيفون بسهولة.</div>
</div>

<div class="faq-item" onclick="toggleFaq(this)">
هل يوجد إعلانات؟
<div class="faq-answer">لا، جميع الفيديوهات بدون أي إعلانات مزعجة.</div>
</div>

<div class="faq-item" onclick="toggleFaq(this)">
هل مناسب لكل الأعمار؟
<div class="faq-answer">مناسب للأطفال من 3 إلى 10 سنوات.</div>
</div>

</section>

<div class="fixed-btn" onclick="finishOrder()">
إتمام الطلب والتواصل معنا
</div>

<script>

let chosenPackage="";

function scrollToPackages(){
document.getElementById("packages").scrollIntoView({behavior:"smooth"});
}

function selectPackage(el,text){
document.querySelectorAll(".card").forEach(card=>card.classList.remove("selected"));
el.classList.add("selected");
chosenPackage=text;
document.getElementById("selectedText").innerText="✅ تم اختيار: "+text;
}

function toggleFaq(el){
let ans=el.querySelector(".faq-answer");
ans.style.display=ans.style.display==="block"?"none":"block";
}

function finishOrder(){
if(chosenPackage===""){
alert("من فضلك اختر باقة أولاً ✅");
return;
}
window.location.href="https://www.facebook.com/share/19QUCzV7qG/";
}

let time=9000;
setInterval(()=>{
let h=Math.floor(time/3600);
let m=Math.floor((time%3600)/60);
let s=time%60;
document.getElementById("hours").innerText=h;
document.getElementById("minutes").innerText=m;
document.getElementById("seconds").innerText=s;
if(time>0)time--;
},1000);

</script>

</body>
</html>
