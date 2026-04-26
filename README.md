[index.html](https://github.com/user-attachments/files/27099245/index.html)
# site-de-anime<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>sites de anime</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<!-- LOADING -->
<div id="loader">
  <div class="spinner"></div>
</div>

<!-- FUNDO -->
<div class="background"></div>

<!-- CONTEÚDO -->
<div class="container hidden">

  <div class="login-box">
    <h1>Bem-vindo</h1>
    <p>Entre no mundo dos caçadores</p>

    <form>
      <div class="input-box">
        <input type="email" required>
        <label>Email</label>
      </div>

      <div class="input-box">
        <input type="password" required>
        <label>Senha</label>
      </div>

      <button type="submit">Entrar</button>
    </form>
  </div>

</div>

<script src="script.js"></script>

</body>
</html>

[style.css](https://github.com/user-attachments/files/27099262/style.css)* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: Arial, sans-serif;
}

body, html {
  height: 100%;
}

/* FUNDO */
.background {
  position: fixed;
  width: 100%;
  height: 100%;
  background: url("./tanjiro.webp") no-repeat center/cover;
  filter: brightness(0.4);
  z-index: -1;
  animation: zoomBg 10s ease-in-out infinite alternate;
}

@keyframes zoomBg {
  from { transform: scale(1); }
  to { transform: scale(1.1); }
}

/* CENTRAL */
.container {
  height: 100%;
  display: flex;
  justify-content: center;
  align-items: center;
  color: white;
}

/* LOGIN BOX */
.login-box {
  background: rgba(0,0,0,0.6);
  padding: 40px;
  border-radius: 15px;
  backdrop-filter: blur(10px);
  text-align: center;
  box-shadow: 0 0 25px rgba(255,0,0,0.3);
  animation: float 3s ease-in-out infinite;
}

@keyframes float {
  0% { transform: translateY(0); }
  50% { transform: translateY(-10px); }
  100% { transform: translateY(0); }
}

.login-box h1 {
  margin-bottom: 10px;
}

.login-box p {
  margin-bottom: 20px;
  color: #ccc;
}

/* INPUTS */
.input-box {
  position: relative;
  margin-bottom: 20px;
}

.input-box input {
  width: 100%;
  padding: 12px;
  background: transparent;
  border: 2px solid #555;
  border-radius: 8px;
  color: white;
  outline: none;
}

.input-box label {
  position: absolute;
  top: 50%;
  left: 10px;
  transform: translateY(-50%);
  color: #aaa;
  pointer-events: none;
  transition: 0.3s;
}

/* ANIMAÇÃO LABEL */
.input-box input:focus + label,
.input-box input:valid + label {
  top: -8px;
  font-size: 12px;
  color: #e63946;
}

/* BOTÃO */
button {
  width: 100%;
  padding: 12px;
  border: none;
  border-radius: 8px;
  background: linear-gradient(45deg, #e63946, #ff4d5a);
  color: white;
  font-size: 16px;
  cursor: pointer;
  transition: 0.3s;
}

button:hover {
  transform: scale(1.05);
  box-shadow: 0 0 15px #e63946;
}
