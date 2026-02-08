<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Be My Valentine ❤️</title>

<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:'Poppins',sans-serif;}

body{
  height:100vh;
  background: radial-gradient(circle at top, #ff9ecb, #ff2e63);
  overflow:hidden;
  color:white;
}

/* Floating hearts */
.heart{
  position:absolute;
  color:rgba(255,255,255,0.7);
  animation:float 6s linear infinite;
}
@keyframes float{
  from{transform:translateY(100vh) scale(0.6);opacity:0}
  to{transform:translateY(-10vh) scale(1.2);opacity:1}
}

/* Center content */
.container{
  position:absolute;
  inset:0;
  display:flex;
  flex-direction:column;
  justify-content:center;
  align-items:center;
  text-align:center;
  padding:20px;
  backdrop-filter: blur(2px);
}

h1{
  font-size:clamp(28px,5vw,48px);
  margin-bottom:10px;
}

p{
  font-size:clamp(16px,3.5vw,22px);
  opacity:0.9;
  margin-bottom:30px;
}

/* Button */
button{
  padding:16px 36px;
  font-size:20px;
  border:none;
  border-radius:999px;
  background:#fff;
  color:#ff2e63;
  font-weight:700;
  cursor:pointer;
  box-shadow:0 15px 40px rgba(0,0,0,0.3);
  transition:transform .2s;
}
button:hover{transform:scale(1.1);}

/* Result */
#result{
  display:none;
  animation:fade .6s ease;
}
@keyframes fade{
  from{opacity:0;transform:scale(0.9)}
  to{opacity:1;transform:scale(1)}
}
</style>
</head>

<body>

<!-- Hearts -->
<script>
for(let i=0;i<25;i++){
  let h=document.createElement("div");
  h.className="heart";
  h.innerHTML="❤️";
  h.style.left=Math.random()*100+"vw";
  h.style.fontSize=(16+Math.random()*30)+"px";
  h.style.animationDuration=(4+Math.random()*4)+"s";
  document.body.appendChild(h);
}
</script>

<div class="container">
  <div id="ask">
    <h1>Hey My Love ❤️</h1>
    <p>
      From the moment you came into my life,<br>
      everything started feeling more beautiful ✨<br><br>
      Will you be my Valentine? 💖
    </p>
    <button onclick="yesClicked()">YES 💘</button>
  </div>

  <div id="result">
    <h1>YAYYY 🎉💞</h1>
    <p>
      You just made my heart the happiest ❤️<br>
      I can’t wait to celebrate this Valentine’s with YOU 🌹
    </p>
  </div>
</div>

<!-- Music -->
<audio autoplay loop>
  <source src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3" type="audio/mpeg">
</audio>

<script>
function yesClicked(){
  document.getElementById("ask").style.display="none";
  document.getElementById("result").style.display="block";
}
</script>

</body>
</html>
