<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Rádio Clube Web - Janaúba</title>
    <style>
        body, html {
            margin: 0;
            padding: 0;
            height: 100%;
            font-family: sans-serif;
            /* LINK PARA A IMAGEM DE FUNDO QUE GERAMOS */
            background-image: url('fundo.jpg'); 
            background-size: cover;
            background-position: center;
            background-attachment: fixed;
            display: flex;
            justify-content: center;
            align-items: center;
            color: white;
        }

        /* Container do Player Centralizado */
        .player-container {
            background: rgba(0, 0, 0, 0.5); /* Fundo semi-transparente */
            padding: 20px;
            border-radius: 15px;
            text-align: center;
            backdrop-filter: blur(5px); /* Efeito de desfoque */
            border: 1px solid rgba(255,255,255,0.2);
            width: 90%;
            max-width: 400px;
        }

        /* Botão do WhatsApp Flutuante */
        .whatsapp-btn {
            position: fixed;
            bottom: 20px;
            right: 20px;
            background-color: #25D366;
            color: white;
            border-radius: 50%;
            width: 60px;
            height: 60px;
            display: flex;
            justify-content: center;
            align-items: center;
            font-size: 30px;
            box-shadow: 2px 2px 10px rgba(0,0,0,0.3);
            text-decoration: none;
            z-index: 1000;
            transition: transform 0.3s;
        }

        .whatsapp-btn:hover {
            transform: scale(1.1);
        }

        /* Título da Rádio na Página */
        h1 { margin-bottom: 10px; font-size: 1.5em; }
        p { margin-top: 0; opacity: 0.8; }

    </style>
</head>
<body>

    <div class="player-container">
        <h1>Rádio Clube Web</h1>
        <p>Ao Vivo</p>
        
        <audio controls autoplay style="width: 100%;">
            <source src="https://stream.zeno.fm/qdnz8p1tjfavv" type="audio/mpeg">
            Your browser does not support the audio element.
        </audio>
    </div>

    <a href="https://wa.me/5538991749937?text=Olá! Estou ouvindo a Rádio Clube Web." class="whatsapp-btn" target="_blank">
        f
    </a>

</body>
</html>
