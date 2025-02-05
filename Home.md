Welcome to the tarjeta-de-san-Valent-n- wiki!
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>¿Quieres ser mi Valentín?</title>
    <style>
        body {
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            background-color: #ffcccb;
            font-family: Arial, sans-serif;
        }
        .card {
            background: white;
            padding: 20px;
            text-align: center;
            border-radius: 10px;
            box-shadow: 0px 4px 6px rgba(0, 0, 0, 0.1);
        }
        h1 {
            color: #ff4d6d;
        }
        .buttons {
            margin-top: 20px;
        }
        button {
            padding: 10px 20px;
            border: none;
            cursor: pointer;
            font-size: 16px;
            border-radius: 5px;
        }
        .yes {
            background-color: #ff4d6d;
            color: white;
        }
        .no {
            background-color: #ccc;
            color: black;
            position: absolute;
        }
    </style>
</head>
<body>
    <div class="card">
        <h1>¿Quieres ser mi Valentín? ❤️</h1>
        <div class="buttons">
            <button class="yes" onclick="alert('¡Sabía que dirías que sí! ❤️')">Sí, quiero</button>
            <button class="no" onmouseover="moverBoton()">Mmm… depende</button>
        </div>
    </div>
    <script>
        function moverBoton() {
            let boton = document.querySelector('.no');
            let x = Math.random() * (window.innerWidth - 100);
            let y = Math.random() * (window.innerHeight - 50);
            boton.style.left = `${x}px`;
            boton.style.top = `${y}px`;
        }
    </script>
</body>
</html>
