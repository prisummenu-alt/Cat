# Cat
Supersonic gd
<!DOCTYPE html>
<html>
<head>
<title>New Cat Soundboard</title>
<style>
  body {
    text-align: center;
    font-family: Arial, sans-serif;
    margin-top: 50px;
    background-color: #1a1a1a;
    color: white;
  }
  img {
    width: 300px;
    height: 300px;
    object-fit: cover;
    cursor: pointer;
    border-radius: 20px;
    box-shadow: 0 5px 15px rgba(255,255,255,0.2);
    transition: transform 0.1s ease;
  }
  img:active {
    transform: scale(0.95);
  }
</style>
</head>
<body>

<h2>Tap the new cat!</h2>

<!-- Fresh cat image -->
<img src="https://images.unsplash.com/photo-1514888286974-6c03e2ca1dba" alt="Cute Cat" id="catImg">

<script>
document.getElementById("catImg").addEventListener("click", function() {
  const audioCtx = new (window.AudioContext || window.webkitAudioContext)();
  const now = audioCtx.currentTime;
  const osc = audioCtx.createOscillator();
  const gain = audioCtx.createGain();
  
  osc.type = 'sine';
  osc.frequency.setValueAtTime(400, now);
  osc.frequency.exponentialRampToValueAtTime(800, now + 0.15);
  
  gain.gain.setValueAtTime(0.3, now);
  gain.gain.exponentialRampToValueAtTime(0.001, now + 0.15);
  
  osc.connect(gain);
  gain.connect(audioCtx.destination);
  
  osc.start(now);
  osc.stop(now + 0.15);
});
</script>

</body>
</html>
