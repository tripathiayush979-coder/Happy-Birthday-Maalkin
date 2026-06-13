<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For Maalkin ❤️</title>

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial,sans-serif;
}

body{
background:linear-gradient(135deg,#fff0f6,#f3d9fa);
overflow:hidden;
height:100vh;
}

.screen{
display:none;
height:100vh;
width:100%;
justify-content:center;
align-items:center;
flex-direction:column;
text-align:center;
padding:20px;
overflow-y:auto;
}

.active{
display:flex;
}

.card{
background:rgba(255,255,255,0.8);
backdrop-filter:blur(10px);
padding:25px;
border-radius:20px;
max-width:450px;
width:90%;
box-shadow:0 10px 30px rgba(0,0,0,0.1);
}

h1,h2{
color:#d63384;
margin-bottom:15px;
}

p{
margin-bottom:15px;
line-height:1.6;
}

button{
padding:12px 20px;
border:none;
border-radius:30px;
background:#d63384;
color:white;
cursor:pointer;
margin:5px;
font-size:16px;
}

button:hover{
transform:scale(1.05);
}

#runaway{
position:relative;
}

.heart{
position:absolute;
font-size:30px;
cursor:pointer;
}

#heartGame{
position:relative;
width:300px;
height:300px;
border:2px dashed pink;
margin:auto;
}

.typewriter{
white-space:pre-wrap;
font-size:18px;
line-height:1.8;
max-height:55vh;
overflow-y:auto;
padding:10px;
}

.special-bg{
background:linear-gradient(to top,#ffdde1,#ee9ca7);
}

.final-bg{
background:linear-gradient(135deg,#ffe0f7,#ffd6a5);
}

</style>
</head>

<body>

<!-- SCREEN 1 -->
<div class="screen active" id="screen1">
<div class="card">
<h2>Connecting To Birthday Server...</h2>
<p id="loadingText">Searching for Maalkin...</p>
<button onclick="nextScreen(2)">Continue</button>
</div>
</div>

<!-- SCREEN 2 -->
<div class="screen" id="screen2">
<div class="card">
<h2>Identity Verification Required</h2>
<p>Who are you?</p>

<button onclick="wrong('Nice try 😭')">Random Visitor</button>

<button onclick="wrong('We have nothing illegal here 👀')">FBI Agent</button>

<button onclick="wrong('Close... but not quite 🤔')">Birthday Girl</button>

<button onclick="nextScreen(3)">Maalkin ❤️</button>
</div>
</div>

<!-- SCREEN 3 -->
<div class="screen" id="screen3">
<div class="card">
<h2>WARNING ⚠️</h2>

<p>
This website contains:
<br><br>
• Excessive appreciation
<br>
• Bad jokes
<br>
• A concerning amount of effort
</p>

<button onclick="nextScreen(4)">I Accept The Risks</button>
</div>
</div>

<!-- SCREEN 4 -->
<div class="screen" id="screen4">
<div class="card">

<h2>Cuteness Test</h2>

<p>Are you cute?</p>

<button onclick="cuteAnswer()">Yes</button>
<button onclick="cuteAnswer()">Definitely Yes</button>
<button onclick="cuteAnswer()">Extremely Yes</button>

<button id="runaway">I Am Ugly</button>

<div id="cuteResult"></div>

</div>
</div>

<!-- SCREEN 5 -->
<div class="screen" id="screen5">

<div class="card">

<h2>Security Question 🔐</h2>

<p>What day is today?</p>

<button onclick="wrong('Definitely not 😭')">Tax Filing Day</button>

<button onclick="wrong('Pretty sure it is not.')">Random Tuesday</button>

<button onclick="nextScreen(6)">My Birthday 🎂</button>

<button onclick="wrong('Investigation denied.')">FBI Investigation</button>

</div>

</div>

<!-- SCREEN 6 -->

<div class="screen" id="screen6">

<div class="card">

<h2>Collect 3 Hearts ❤️</h2>

<p>Cuteness Verification Required</p>

<div id="heartGame"></div>

<p id="heartCount">0 / 3</p>

</div>

</div>

<!-- SCREEN 7 -->

<div class="screen" id="screen7">

<div class="card">

<h2>Official Survey</h2>

<p>How awesome are you?</p>

<button onclick="survey()">Awesome</button>
<button onclick="survey()">Very Awesome</button>
<button onclick="survey()">Extremely Awesome</button>
<button onclick="survey()">Results May Vary</button>

<div id="surveyResult"></div>

</div>

</div>

<!-- SCREEN 8 -->

<div class="screen" id="screen8">

<div class="card">

<h2>Evidence Board 📋</h2>

<p>
Exhibit A<br>
Makes me smile.
<br><br>

Exhibit B<br>
Exists.
<br><br>

Exhibit C<br>
Still doesn't realise how amazing she is.
<br><br>

Exhibit D<br>
Certified Birthday Girl.
</p>

<button onclick="nextScreen(9)">Continue</button>

</div>

</div>
<!-- SCREEN 9 -->

<div class="screen" id="screen9">

<div class="card">

<h2>🚨 Emergency Alert 🚨</h2>

<p id="alertText">
Birthday Girl detected.
<br><br>
Beauty levels exceeding safe limits.
<br><br>
Containment failed.
</p>

<button onclick="nextScreen(10)">
Continue Before Situation Escalates
</button>

</div>

</div>

<!-- SCREEN 10 -->

<div class="screen" id="screen10">

<div class="card">

<h2>...</h2>

<p id="transitionText"></p>

<button id="giftBtn" style="display:none"
onclick="nextScreen(11)">
Open Gift ❤️
</button>

</div>

</div>

<!-- SCREEN 11 POEM -->

<div class="screen special-bg" id="screen11">

<div class="card" style="max-height:85vh; overflow-y:auto;">

<h2>For You ❤️</h2>

<div id="poemText" class="typewriter"></div>

<button id="poemBtn"
style="display:none"
onclick="nextScreen(12)">
Continue
</button>

</div>

</div>

<!-- SCREEN 12 -->

<div class="screen" id="screen12">

<div class="card">

<h2>And That's Why...</h2>

<p>
And that's why this website exists.
</p>

<button onclick="nextScreen(13)">
One More Thing...
</button>

</div>

</div>

<!-- SCREEN 13 -->

<div class="screen" id="screen13">

<div class="card">

<h2>Happy Birthday ❤️</h2>

<p>

Distance kept me from handing you a gift.

<br><br>

But it couldn't stop me from celebrating you.

<br><br>

Thank you for all the smiles.

<br><br>

Happy Birthday, Maalkin ❤️

</p>

<button onclick="nextScreen(14)">
Something More...
</button>

</div>

</div>

<!-- SCREEN 14 -->

<div class="screen" id="screen14">

<div class="card">

<h2>👀</h2>

<p>

There's still something waiting for you.

<br><br>

This website wasn't the whole gift.

<br><br>

Keep an eye out ❤️

</p>

<button onclick="nextScreen(15)">
Final Message
</button>

</div>

</div>

<!-- SCREEN 15 -->

<div class="screen final-bg" id="screen15">

<div class="card">

<h1 id="secretTitle">
Happy Birthday, Maalkin ❤️
</h1>

<p>

You are now one year older than when we met.

<br><br>

Somehow still short though 😭❤️

</p>

<button onclick="achievementCheck()">
End Transmission
</button>

</div>

</div>

<!-- SECRET MODAL -->

<div id="secretModal"
style="
display:none;
position:fixed;
top:0;
left:0;
width:100%;
height:100%;
background:rgba(0,0,0,0.7);
justify-content:center;
align-items:center;
z-index:999;
">

<div class="card">

<h2>Achievement Unlocked ❤️</h2>

<p>

Congratulations.

<br><br>

You found the Secret Maalkin Achievement ❤️

</p>

<button onclick="closeModal()">
Close
</button>

</div>

</div>

<script>

let currentScreen = 1;

function nextScreen(n){

document
.querySelectorAll('.screen')
.forEach(s=>s.classList.remove('active'));

document
.getElementById('screen'+n)
.classList.add('active');

currentScreen=n;

if(n===10){
startTransition();
}

if(n===11){
startPoem();
}

}

function wrong(msg){
alert(msg);
}

function cuteAnswer(){

document
.getElementById("cuteResult")
.innerHTML=
"<br><b>Correct Answer ✅</b><br><br><button onclick='nextScreen(5)'>Continue</button>";

}

let runaway=document.getElementById("runaway");

runaway.addEventListener("mouseover",()=>{

runaway.style.left=
Math.random()*200-100+"px";

runaway.style.top=
Math.random()*100-50+"px";

});

let hearts=0;

function spawnHeart(){

let game=document.getElementById("heartGame");

let heart=document.createElement("div");

heart.className="heart";

heart.innerHTML="❤️";

heart.style.left=Math.random()*250+"px";
heart.style.top=Math.random()*250+"px";

heart.onclick=function(){

heart.remove();

hearts++;

document.getElementById(
"heartCount"
).innerText=
hearts+" / 3";

if(hearts>=3){

document.getElementById(
"heartCount"
).innerHTML=
"Verification Complete ✅<br><br><button onclick='nextScreen(7)'>Continue</button>";

}
};

game.appendChild(heart);

}

for(let i=0;i<6;i++){
spawnHeart();
}

function survey(){

document
.getElementById("surveyResult")
.innerHTML=
"<br><b>Survey Completed.</b><br>Results: Extremely Awesome 😌<br><br><button onclick='nextScreen(8)'>Continue</button>";

}

let transitionLines=[
"Okay...",
"",
"Enough jokes for a second.",
"",
"I wanted to give you something.",
"",
"But distance can be annoying sometimes.",
"",
"So I made this instead."
];

function startTransition(){

let el=
document.getElementById(
"transitionText"
);

let i=0;

function write(){

if(i<transitionLines.length){

el.innerHTML+=
transitionLines[i]+"<br>";

i++;

setTimeout(write,1000);

}else{

document.getElementById(
"giftBtn"
).style.display="inline-block";

}

}

write();

}

let poem=`The sun asks for no praise at all,
yet paints its light on skies so tall.
It rises softly, calm and bright,
and turns the dark to gentle light.

There’s something rare within its flame,
a quiet power without a name.
It warms the earth, it wakes the day,
and steals the morning’s breath away.

It does not beg for eyes to see,
its beauty lives so naturally.
The world grows softer in its glow,
as if it teaches life to flow.

The stars may fill the endless sky,
like scattered gems placed up on high.
Each shines with beauty of its own,
each casts a light the night has known.

But when the sun begins to rise,
the stars all fade before our eyes.
Not that their beauty disappears,
but sunlight makes it less severe.

And that is what you are to me,
the brightest light I’ll ever see.
For in your presence, all things blur,
and every star grows dimmer there.

The stars still shine, the skies still gleam,
but none can match the sun’s bright beam.
And when your light falls into view,
the world holds nothing else but you.`;

function startPoem(){

let area=
document.getElementById(
"poemText"
);

area.innerHTML="";

let i=0;

function type(){

if(i<poem.length){

area.innerHTML+=poem.charAt(i);

i++;

setTimeout(type,30);

}else{

document.getElementById(
"poemBtn"
).style.display="inline-block";

}

}

type();

}

let secretClicks=0;

document.addEventListener(
"click",
function(e){

if(
e.target &&
e.target.id==="secretTitle"
){

secretClicks++;

if(secretClicks>=5){

document
.getElementById(
"secretModal"
)
.style.display="flex";

}

}

}
);

function closeModal(){

document
.getElementById(
"secretModal"
)
.style.display="none";

}

function achievementCheck(){

alert(
"End Transmission ❤️"
);

}

</script>

</body>
</html>
