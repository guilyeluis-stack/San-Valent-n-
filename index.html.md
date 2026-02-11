#   
<!DOCTYPE html>  
<html lang="es">  
<head>  
  <meta charset="UTF-8">  
  <title>Para Aynara ❤️</title>  
  <style>  
    body {  
      margin: 0;  
      min-height: 100vh;  
      background: linear-gradient(135deg, #ff758c, #ff7eb3);  
      display: flex;  
      justify-content: center;  
      align-items: center;  
      font-family: 'Arial', sans-serif;  
      overflow: hidden;  
    }  
  
    .card {  
      background: white;  
      padding: 20px;  
      border-radius: 25px;  
      text-align: center;  
      box-shadow: 0 15px 40px rgba(0,0,0,0.3);  
      max-width: 420px;  
      width: 90%;  
      animation: pop 1s ease;  
      z-index: 1;  
    }  
  
    .foto {  
      width: 100%;  
      height: 260px;  
      border-radius: 18px;  
      overflow: hidden;  
      margin-bottom: 15px;  
    }  
  
    .foto img {  
      width: 100%;  
      height: 100%;  
      object-fit: cover;  
    }  
  
    h1 {  
      color: #ff4d6d;  
      margin-bottom: 10px;  
    }  
  
    p {  
      font-size: 17px;  
      color: #444;  
      line-height: 1.5;  
    }  
  
    button {  
      margin-top: 15px;  
      padding: 12px 25px;  
      font-size: 16px;  
      border: none;  
      border-radius: 30px;  
      background: #ff4d6d;  
      color: white;  
      cursor: pointer;  
      transition: transform 0.2s, box-shadow 0.2s;  
    }  
  
    button:hover {  
      transform: scale(1.05);  
      box-shadow: 0 5px 15px rgba(0,0,0,0.3);  
    }  
  
    .pregunta {  
      margin-top: 20px;  
      font-size: 20px;  
      color: #ff4d6d;  
      display: none;  
      font-weight: bold;  
    }  
  
    .heart {  
      position: absolute;  
      color: rgba(255, 0, 80, 0.6);  
      font-size: 20px;  
      animation: float 6s infinite ease-in;  
    }  
  
    @keyframes float {  
      from {  
        transform: translateY(100vh);  
        opacity: 1;  
      }  
      to {  
        transform: translateY(-10vh);  
        opacity: 0;  
      }  
    }  
  
    @keyframes pop {  
      0% { transform: scale(0.5); }  
      100% { transform: scale(1); }  
    }  
  </style>  
</head>  
<body>  
  
  <div class="card">  
    <div class="foto">  
      <img src="nosotros.jpg" alt="Nuestra foto ❤️">  
    </div>  
  
    <h1>Feliz San Valentín, Aynara ❤️</h1>  
  
    <p>  
      Esta foto me recuerda lo bien que se siente estar contigo,  
      lo fácil que es sonreír cuando estás a mi lado.  
    </p>  
  
    <p>  
      Gracias por ser mi persona favorita.  
      Te amo más de lo que puedo explicar 💕  
    </p>  
  
    <button onclick="mostrarPregunta()">Haz clic aquí ❤️</button>  
  
    <div class="pregunta" id="pregunta">  
      Aynara… ¿quieres ser mi San Valentín siempre? 💘  
    </div>  
  </div>  
  
  <script>  
    function mostrarPregunta() {  
      document.getElementById("pregunta").style.display = "block";  
    }  
  
    function crearCorazon() {  
      const heart = document.createElement("div");  
      heart.className = "heart";  
      heart.innerHTML = "❤️";  
      heart.style.left = Math.random() * 100 + "vw";  
      heart.style.fontSize = (Math.random() * 20 + 10) + "px";  
      document.body.appendChild(heart);  
  
      setTimeout(() => {  
        heart.remove();  
      }, 6000);  
    }  
  
    setInterval(crearCorazon, 300);  
  </script>  
  
</body>  
</html>  
