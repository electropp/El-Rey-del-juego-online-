<!DOCTYPE html>  
<html lang="es">  
<head>  
    <meta charset="UTF-8">  
    <title>Casino Slots v1.0</title>  
    <style>  
        body { background: #1a1a1a; color: white; font-family: sans-serif; text-align: center; }  
        .slot-machine { background: #444; border: 10px solid gold; border-radius: 20px; display: inline-block; padding: 20px; margin-top: 50px; }  
        .reels { display: flex; gap: 10px; margin-bottom: 20px; }  
        .reel { background: white; color: black; font-size: 50px; width: 80px; height: 100px; line-height: 100px; border-radius: 10px; border: 2px solid #000; }  
        button { background: gold; border: none; padding: 15px 30px; font-size: 20px; font-weight: bold; cursor: pointer; border-radius: 5px; }  
        button:active { transform: scale(0.95); }  
        #mensaje { margin-top: 20px; font-size: 1.2em; color: yellow; }  
    </style>  
</head>  
<body>  
  
    <h1>🎰 Mi Primer Casino Online 🎰</h1>  
      
    <div class="slot-machine">  
        <div class="reels">  
            <div id="reel1" class="reel">?</div>  
            <div id="reel2" class="reel">?</div>  
            <div id="reel3" class="reel">?</div>  
        </div>  
        <button onclick="girar()">¡GIRAR!</button>  
    </div>  
  
    <div id="mensaje">Presiona el botón para apostar</div>  
  
    <script>  
        const simbolos = ["🍒", "🍒", "🍒", "🍋", "🍋", "7️⃣"]; // 3 cerezas, 2 limones, 1 siete  
  
        function girar() {  
            document.getElementById('mensaje').innerText = "Girando...";  
              
            // Lógica de aleatoriedad  
            const res1 = simbolos[Math.floor(Math.random() * simbolos.length)];  
            const res2 = simbolos[Math.floor(Math.random() * simbolos.length)];  
            const res3 = simbolos[Math.floor(Math.random() * simbolos.length)];  
  
            // Mostrar resultados  
            document.getElementById('reel1').innerText = res1;  
            document.getElementById('reel2').innerText = res2;  
            document.getElementById('reel3').innerText = res3;  
  
            // Verificar premio  
            if (res1 === res2 && res2 === res3) {  
                if (res1 === "7️⃣") {  
                    document.getElementById('mensaje').innerText = "¡PREMIO MAYOR! 💰💰💰";  
                } else {  
                    document.getElementById('mensaje').innerText = "¡Ganaste un premio! 🍋/🍒";  
                }  
            } else {  
                document.getElementById('mensaje').innerText = "Suerte para la próxima.";  
            }  
        }  
    </script>  
</body>  
</html>  
