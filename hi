<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For Naeem 💌</title>
<style>
body {
    margin: 0;
    height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    background: #ffe6f0; /* soft pink background */
    font-family: 'Comic Sans MS', cursive, sans-serif;
    overflow: hidden;
    position: relative;
}

/* Static background hearts */
.heart {
    position: absolute;
    font-size: 20px;
    color: rgba(255,182,193,0.5);
    pointer-events: none; /* clicks pass through */
}

.container {
    text-align: center;
    background: #fff0f8; /* light pink */
    padding: 50px;
    border-radius: 20px;
    box-shadow: 0 8px 20px rgba(0,0,0,0.1);
    width: 360px;
    border: 3px solid #ffb6c1; /* cute pastel border */
}

h1 {
    color: #ff8fa3; /* soft peachy pink, cuter than purple */
    margin-bottom: 15px;
    font-size: 28px;
}

h2 {
    color: #ff85b3; /* soft pink question */
    margin-bottom: 30px;
    font-size: 24px;
}

button {
    padding: 12px 25px;
    font-size: 16px;
    border-radius: 12px;
    border: none;
    cursor: pointer;
    margin: 10px;
    transition: 0.3s ease;
    background-color: #ffb6c1; /* light pink buttons */
    color: #fff;
    box-shadow: 0 5px 15px rgba(255,182,193,0.4);
}

button:hover {
    transform: scale(1.1);
    box-shadow: 0 8px 20px rgba(255,182,193,0.6);
}

.no {
    position: relative; /* moves on hover */
}

#response {
    margin-top: 25px;
    font-size: 20px;
    color: #ff85b3;
    display: none;
    font-weight: bold;
    animation: pop 0.5s ease forwards;
}

@keyframes pop {
    0% { transform: scale(0); opacity: 0; }
    100% { transform: scale(1); opacity: 1; }
}
</style>
</head>

<body>

<div class="container">
    <h1>A Little Question for You, Naeem 💌</h1>
    <h2>Will you be my Valentine? ❤️</h2>
    <button class="yes" onclick="sayYes()">Yes 💖</button>
    <button class="no" id="noBtn">No 💔</button>
    <div id="response">Aww shuttumaniyeee!!💕</div>
</div>

<script>
// Static hearts in background
for(let i = 0; i < 25; i++) {
    let heart = document.createElement("div");
    heart.className = "heart";
    heart.innerHTML = "❤";
    heart.style.left = Math.random() * window.innerWidth + "px";
    heart.style.top = Math.random() * window.innerHeight + "px";
    heart.style.fontSize = (12 + Math.random() * 20) + "px";
    heart.style.opacity = 0.4 + Math.random() * 0.4;
    document.body.appendChild(heart);
}

// Yes button
function sayYes() {
    document.getElementById("response").style.display = "block";
}

// No button moves
const noBtn = document.getElementById("noBtn");
noBtn.addEventListener("mouseover", function() {
    const x = Math.random() * (window.innerWidth - 100);
    const y = Math.random() * (window.innerHeight - 50);
    noBtn.style.position = "absolute";
    noBtn.style.left = x + "px";
    noBtn.style.top = y + "px";
});
</script>

</body>
</html>

