
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Не кликай!</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  background: #000;
  color: white;
  font-family: Arial, sans-serif;
  overflow: hidden;
}

#start {
  height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
  padding: 20px;
}

.warning {
  color: #ff0000;
  font-size: 35px;
  font-weight: bold;
  text-shadow: 0 0 20px red;
}

button {
  background: #b00000;
  color: white;
  border: 2px solid red;
  padding: 20px 40px;
  font-size: 24px;
  border-radius: 8px;
  margin-top: 30px;
}

#scream {
  display: none;
  position: fixed;
  inset: 0;
  background: black;
  justify-content: center;
  align-items: center;
}

#scream img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  animation: shake 0.08s infinite;
}

#scream.active {
  display: flex;
  animation: flash 0.15s 5;
}

@keyframes shake {
  0% { transform: translate(5px,0) scale(1.05); }
  50% { transform: translate(-5px,3px) scale(1.1); }
  100% { transform: translate(0,-3px) scale(1.05); }
}

@keyframes flash {
  0%,100% { filter: brightness(1); }
  50% { filter: brightness(1.8); }
}
</style>
</head>

<body>

<div id="start">
  <div class="warning">НЕ КЛИКАЙ!</div>
  <h2>Ты уверен, что хочешь открыть?</h2>
  <button onclick="scare()">ОТКРЫТЬ</button>
</div>

<div id="scream">
  <img src="face.jpg" alt="Скример">
</div>

<script>
function scare() {
  document.getElementById("start").style.display = "none";
  document.getElementById("scream").classList.add("active");

  const ctx = new (window.AudioContext || window.webkitAudioContext)();

  // Синтезированный резкий хоррор-звук
  const osc = ctx.createOscillator();
  const gain = ctx.createGain();

  osc.type = "sawtooth";
  osc.frequency.setValueAtTime(1100, ctx.currentTime);
  osc.frequency.exponentialRampToValueAtTime(
    130, ctx.currentTime + 1.4
  );

  gain.gain.setValueAtTime(0.001, ctx.currentTime);
  gain.gain.linearRampToValueAtTime(
    0.12, ctx.currentTime + 0.08
  );
  gain.gain.exponentialRampToValueAtTime(
    0.001, ctx.currentTime + 1.4
  );

  osc.connect(gain);
  gain.connect(ctx.destination);

  osc.start();
  osc.stop(ctx.currentTime + 1.4);
}
</script>

</body>
</html>
