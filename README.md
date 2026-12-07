# portal-wifi
Portal de acesso Wi-Fi gratuito.
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#d71920">
<title>Portal Wi-Fi — Demonstração</title>
<style>
:root{font-family:Arial,Helvetica,sans-serif;color:#202124;background:#f2f3f5}
*{box-sizing:border-box}
body{margin:0;min-height:100vh;display:grid;place-items:center;padding:18px}
.card{width:min(100%,390px);background:#fff;border-radius:20px;overflow:hidden;box-shadow:0 12px 36px #00000018}
.header{background:#d71920;color:white;text-align:center;padding:25px 20px}
.brand{font-size:34px;font-weight:800;letter-spacing:-1px}
.header small{display:block;margin-top:5px;letter-spacing:2px}
main{padding:25px}
h1{font-size:23px;text-align:center;margin:4px 0 8px}
.sub{text-align:center;color:#666;font-size:14px;line-height:1.45;margin:0 0 22px}
label{display:block;font-size:13px;font-weight:700;margin:14px 0 7px}
input{width:100%;padding:14px;border:1px solid #d5d7da;border-radius:10px;font-size:16px}
button{width:100%;border:0;border-radius:10px;padding:15px;background:#d71920;color:white;font-weight:700;font-size:15px;margin-top:18px;cursor:pointer}
button.secondary{background:#30343b}
.notice{font-size:12px;color:#666;line-height:1.5;background:#f7f7f7;padding:12px;border-radius:10px;margin-top:17px}
#status{font-size:14px;text-align:center;margin-top:15px;min-height:20px}
#session{display:none;text-align:center}
.timer{font-size:38px;font-weight:800;margin:18px 0;color:#d71920}
.muted{color:#666;font-size:13px}
footer{text-align:center;color:#777;font-size:11px;padding:0 20px 20px}
</style>
</head>
<body>
<section class="card">
  <header class="header">
    <div class="brand">WI-FI</div>
    <small>PORTAL DE ACESSO</small>
  </header>
  <main>
    <section id="loginView">
      <h1>Bem-vindo!</h1>
      <p class="sub">Entre com seu e-mail e a senha exclusiva deste Wi-Fi.</p>
      <form id="loginForm">
        <label for="email">E-mail</label>
        <input id="email" type="email" autocomplete="username" placeholder="voce@exemplo.com" required>
        <label for="password">Senha do Wi-Fi</label>
        <input id="password" type="password" autocomplete="current-password" minlength="6" placeholder="Mínimo de 6 caracteres" required>
        <button type="submit">ENTRAR</button>
      </form>
      <div id="status" role="status"></div>
      <div class="notice"><strong>Demonstração:</strong> esta página simula a tela e um contador de 30 minutos. Ela não autentica contas reais nem libera a internet. Para isso, precisa ser ligada a um servidor e ao portal cativo do roteador.</div>
    </section>
    <section id="session">
      <h1>Acesso iniciado</h1>
      <p class="sub">Sessão demonstrativa de Wi-Fi</p>
      <div class="timer" id="timer">30:00</div>
      <p class="muted" id="sessionEmail"></p>
      <button class="secondary" id="logout">ENCERRAR DEMONSTRAÇÃO</button>
      <div class="notice">O tempo mostrado é apenas uma simulação local. Fechar ou recarregar esta página não controla o acesso ao roteador.</div>
    </section>
  </main>
  <footer>Portal demonstrativo independente — não é um site oficial da Claro.</footer>
</section>
<script>
const DURATION_SECONDS = 30 * 60;
let interval = null;
let remaining = DURATION_SECONDS;
const $ = id => document.getElementById(id);

function showLogin(message="") {
  clearInterval(interval);
  $("session").style.display = "none";
  $("loginView").style.display = "block";
  $("status").textContent = message;
}
function showSession(email) {
  $("loginView").style.display = "none";
  $("session").style.display = "block";
  $("sessionEmail").textContent = "Conta: " + email;
  remaining = DURATION_SECONDS;
  renderTimer();
  interval = setInterval(() => {
    remaining--;
    renderTimer();
    if (remaining <= 0) {
      clearInterval(interval);
      showLogin("O período demonstrativo de 30 minutos terminou.");
    }
  }, 1000);
}
function renderTimer() {
  const min = Math.floor(remaining / 60).toString().padStart(2,"0");
  const sec = (remaining % 60).toString().padStart(2,"0");
  $("timer").textContent = min + ":" + sec;
}
$("loginForm").addEventListener("submit", event => {
  event.preventDefault();
  const email = $("email").value.trim();
  const password = $("password").value;
  if (!email || password.length < 6) {
    $("status").textContent = "Informe um e-mail válido e uma senha com pelo menos 6 caracteres.";
    return;
  }
  // Simulação visual: não envia nem valida credenciais.
  showSession(email);
});
$("logout").addEventListener("click", () => showLogin("Demonstração encerrada."));
</script>
</body>
</html>
