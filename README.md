<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For Panda Mari Begum ❤️</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;500;700&family=Great+Vibes&display=swap" rel="stylesheet">

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
}

body{
font-family:Poppins,sans-serif;
height:100vh;
overflow:hidden;
display:flex;
justify-content:center;
align-items:center;
background:linear-gradient(-45deg,#ff4e7a,#ff7eb3,#ffd6e0,#ff9ec4);
background-size:400% 400%;
animation:bg 15s ease infinite;
}

@keyframes bg{
0%{background-position:0 50%;}
50%{background-position:100% 50%;}
100%{background-position:0 50%;}
}

.card{
width:90%;
max-width:700px;
background:rgba(255,255,255,.15);
backdrop-filter:blur(15px);
padding:35px;
border-radius:25px;
box-shadow:0 15px 35px rgba(0,0,0,.25);
text-align:center;
color:white;
z-index:10;
}

h1{
font-family:"Great Vibes",cursive;
font-size:56px;
margin-bottom:10px;
}

h2{
font-size:20px;
font-weight:300;
margin-bottom:25px;
}

#text{
font-size:18px;
line-height:1.8;
min-height:180px;
white-space:pre-wrap;
}

button{
margin:10px;
padding:14px 28px;
border:none;
border-radius:30px;
cursor:pointer;
font-size:17px;
transition:.3s;
}

.yes{
background:#fff;
color:#e91e63;
font-weight:bold;
}

.music{
background:#8e44ad;
color:white;
}

button:hover{
transform:scale(1.08);
}

#reply{
margin-top:20px;
font-size:24px;
font-weight:bold;
color:#fffacd;
}

.heart{
position:absolute;
color:#fff;
font-size:22px;
animation:float 8s linear infinite;
}

@keyframes float{
0%{
transform:translateY(110vh);
opacity:1;
}
100%{
transform:translateY(-120vh);
opacity:0;
}
}
</style>
</head>

<body>

<div class="card">

<h1>To My Panda Mari Begum ❤️</h1>

<h2>A Message From Your Husband</h2>

<p id="text"></p>

<button class="music" onclick="window.open('https://pixabay.com/music/search/romantic%20violin/','_blank')">
🎻 Play Romantic Music
</button>

<br>

<button class="yes" onclick="forgive()">
❤️ Will You Forgive Me?
</button>

<div id="reply"></div>

</div>

<script>

const message=`My Dearest Panda Mari Begum ❤️,

I know words alone cannot erase the pain I caused.

I never wanted to hurt the person who means the most to me.

Every moment without your smile feels incomplete.

You are my peace, my happiness, and my greatest blessing.

If I could turn back time, I would fix every mistake I made.

Please believe that my apology comes from the deepest part of my heart.

Thank you for being such an amazing person.

I promise to become a better husband every single day.

No matter what happens...

I will always choose you.

Forever Yours,

❤️ Your Husband`;

let i=0;

function typing(){
if(i<message.length){
document.getElementById("text").innerHTML+=message.charAt(i);
i++;
setTimeout(typing,35);
}
}

typing();

function forgive(){
document.getElementById("reply").innerHTML="🥹 Thank you for giving us another chance. I love you forever ❤️";

for(let j=0;j<120;j++){

let heart=document.createElement("div");
heart.className="heart";
heart.innerHTML="❤️";

heart.style.left=Math.random()*100+"vw";
heart.style.fontSize=(18+Math.random()*35)+"px";
heart.style.animationDuration=(4+Math.random()*4)+"s";

document.body.appendChild(heart);

setTimeout(()=>{
heart.remove();
},8000);

}
}

setInterval(()=>{

let heart=document.createElement("div");

heart.className="heart";
heart.innerHTML="❤️";

heart.style.left=Math.random()*100+"vw";
heart.style.fontSize=(15+Math.random()*25)+"px";

document.body.appendChild(heart);

setTimeout(()=>{
heart.remove();
},8000);

},400);

</script>

</body>
</html>
